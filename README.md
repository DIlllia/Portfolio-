# Grocery Price Intelligence — datová platforma pro české potravinové řetězce

*Česky níže / English below.*

---

## 🇨🇿 Česky

Datový pipeline, který denně sbírá katalogy českých potravinových řetězců,
normalizuje je do jednoho porovnatelného tvaru a udržuje úplnou historii cen.

### Čísla

| | |
|---|---|
| Produktů v databázi | **~120 000** |
| Řetězce / nakonfigurované prodejny | **4 / 62** |
| Kategorie | **~4 000** |
| Tabulky v PostgreSQL (Neon) | **13** |
| Historie cen | **SCD2**, jeden aktivní interval na produkt |
| Unit testy | **100** |

Stack: **Python (async), PostgreSQL, SQLAlchemy, Alembic, pytest.**

Živý pohled do databáze: [portfolio/db_overview.png](portfolio/db_overview.png)
(řádkové počty hlavních tabulek — products, price_history, product_eans).

### Architektura

Data tečou přes čtyři vrstvy a každá z nich má jinou odpovědnost.

**1. Source catalog.** Řádky se ukládají tak, jak je řetězec vydal, včetně
legitimní duplicity — stejná kola existuje v každém řetězci a na každé pobočce
zvlášť, s vlastním popisem, dostupností a cenou. Stabilní identita řádku je
dvojice `(prodejna, ID produktu u zdroje)`. Nic se v této vrstvě neslučuje
a nepřepisuje.

**2. Golden catalog.** Nad zdrojovými řádky stojí deduplikovaný katalog: jedna
kanonická entita na jeden reálný produkt a balení, se sloučeným názvem,
značkou, popisem a složením. Tady se hledá.

**3. Link layer.** Zdrojové řádky a kanonické entity spojuje samostatná
tabulka vazeb — s `confidence`, metodou spárování a stavem revize. Vazba je
data, ne cizí klíč: dá se přepočítat, zpochybnit i poslat člověku ke kontrole,
aniž by se sáhlo na katalog.

**4. Search & offers.** Vyhledávání běží nad menším kanonickým katalogem;
výsledky se přes vazby rozbalí zpět na aktuální nabídky jednotlivých prodejen.
Z toho vzniká porovnání cen a rozdělení nákupního košíku mezi řetězce.

**Historie cen (SCD2).** Cena se nepřepisuje. Změna ceny nebo dostupnosti
uzavře běžící interval (`valid_to = now`) a otevře nový; částečný unikátní
index v databázi hlídá, že aktivní interval je vždy právě jeden. Kolísání
skladového množství se do historie záměrně nezapisuje — znásobilo by objem
a informační hodnotu nepřidá.

### Vybraná technická rozhodnutí

- **Surrogate klíč místo EAN.** EAN není spolehlivá identita: u vážených
  položek chybí, u některých řetězců nese interní kód prodejny a jeden
  skladový artikl může nést desítky čárových kódů různých dodavatelů.
  Kanonický produkt má proto vlastní umělý klíč a EAN je jen atribut.
- **Validace GTIN.** Kontrolní součet mod-10 plus odfiltrování rozsahů, které
  GS1 vyhrazuje pro interní použití obchodu — takové kódy nejsou globálně
  unikátní a pro párování mezi řetězci jsou nepoužitelné. Neplatné kódy se
  nezahazují, odkládají se stranou k pozdější analýze.
- **Deterministické jádro.** Normalizace množství, výpočet ceny za jednotku
  a porovnávání cen jsou čistě deterministické a testované na fixturách,
  bez heuristik závislých na náhodě.
- **Forward-only migrace.** Schéma se mění jen dopředu; před každou migrací
  a hromadným zápisem vzniká záložní větev databáze.
- **Detektor falešných akcí.** Ke každé položce se drží 30denní cenové
  minimum, takže „sleva“, která je ve skutečnosti návratem k běžné ceně, jde
  odhalit už z prvního běhu — bez čekání na vlastní historii.

### Ukázka kódu

Deterministická normalizace balení a ceny za jednotku. Modul je záměrně
nezávislý na konkrétních zdrojích, aby se dal testovat na fixturách; kanonické
jednotky jsou kilogram, litr a kus. Řeší desetinné čárky, jednotky
`mg/g/kg` a `ml/cl/dl/l`, kusy a multipacky typu `6 × 500 ml`. Veškerá
aritmetika běží nad `Decimal`, nikdy nad `float`.

```python
def _decimal(value: object) -> Optional[Decimal]:
    if value is None or isinstance(value, bool):
        return None
    try:
        result = Decimal(str(value).strip().replace(",", "."))
    except (InvalidOperation, ValueError):
        return None
    return result if result > 0 and result.is_finite() else None


@dataclass(frozen=True)
class NormalizedQuantity:
    amount: Decimal
    unit: str
    source: str


def normalize_quantity(amount: object, unit: object, *, source: str = "structured") -> Optional[NormalizedQuantity]:
    """Normalize a structured amount/unit pair; unknown units stay unknown."""
    number = _decimal(amount)
    key = str(unit or "").strip().lower().rstrip(".")
    mapping = _UNITS.get(key)
    if number is None or mapping is None:
        return None
    canonical, factor = mapping
    return NormalizedQuantity(number * factor, canonical, source)


def parse_quantity(text: object) -> Optional[NormalizedQuantity]:
    """Extract a package quantity, including forms such as ``6 x 500 ml``."""
    value = str(text or "")
    match = _MULTIPACK_RE.search(value)
    if match:
        count = _decimal(match.group("count"))
        item = normalize_quantity(match.group("amount"), match.group("unit"), source="text:multipack")
        if count and item:
            return NormalizedQuantity(count * item.amount, item.unit, item.source)

    matches = list(_AMOUNT_RE.finditer(value))
    if not matches:
        return None
    # Packaging is conventionally the last amount in a product title and this
    # avoids selecting values such as a leading model number.
    match = matches[-1]
    return normalize_quantity(match.group("amount"), match.group("unit"), source="text")


def resolve_quantity(amount: object, unit: object, text: object) -> Optional[NormalizedQuantity]:
    """Prefer a complete structured pair and otherwise fall back to text."""
    return normalize_quantity(amount, unit) or parse_quantity(text)


def calculate_price_per_unit(price: object, quantity: Optional[NormalizedQuantity]) -> Optional[Decimal]:
    number = _decimal(price)
    if number is None or quantity is None or quantity.amount <= 0:
        return None
    return (number / quantity.amount).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
```

Podrobněji o vrstvách a rozhodnutích: [ARCHITECTURE.md](ARCHITECTURE.md).

### Zdrojový kód

**Zdrojový kód na vyžádání — rád ukážu na pohovoru.** Repozitář je soukromý;
tato stránka je přehled architektury a rozsahu, ne publikace kódu.

### Hardware portfolio

Mimo software se věnuji i železu — pájení, diagnostika a stavby PC.
Výběr fotek je ve složce [portfolio/](portfolio/):

| | |
|---|---|
| ![PC build](portfolio/IMG_1282.JPG) | ![DC jack](portfolio/IMG_2030.JPG) |
| Stavba PC s AIO vodním chlazením | Výměna DC napájecího konektoru notebooku |
| ![Elektro](portfolio/IMG_0370.JPG) | ![Pájení](portfolio/IMG_0738.JPG) |
| Zapojení stropního svítidla s dálkovým modulem (230 V) | Zapojení LED pásku — zdroj 12 V + přijímač easydim |

---

**Autor:** Illia Driha, 18 let, Praha. Projekt stavím sám ve volném čase —
od návrhu schématu a migrací přes sběr dat až po provozní běhy a testy.

---

## 🇬🇧 English

A data pipeline that collects the catalogues of Czech grocery chains,
normalises them into one comparable shape and keeps a full price history.

### Numbers

| | |
|---|---|
| Products in the database | **~120,000** |
| Chains / configured stores | **4 / 62** |
| Categories | **~4,000** |
| PostgreSQL tables (Neon) | **13** |
| Price history | **SCD2**, exactly one open interval per product |
| Unit tests | **100** |

Stack: **Python (async), PostgreSQL, SQLAlchemy, Alembic, pytest.**

### Architecture

**1. Source catalog.** Rows are stored as the chain published them, including
legitimate repetition — the same cola exists in every chain and every branch,
each with its own description, availability and price. The stable identity of
a row is `(store, source product id)`. Nothing is merged or overwritten here.

**2. Golden catalog.** On top of the source rows sits a deduplicated catalogue:
one canonical entity per real product and package, with a merged name, brand,
description and composition. This is what search runs against.

**3. Link layer.** A separate table maps source rows to canonical entities,
carrying `confidence`, the match method and a review status. The mapping is
data, not a foreign key: it can be recomputed, disputed or routed to a human
without touching either catalogue.

**4. Search & offers.** Search runs over the smaller canonical catalogue;
results are expanded back through the links into the current per-store offers.
That is what produces the price comparison and the split of a shopping basket
across chains.

**Price history (SCD2).** Prices are never overwritten. A price or availability
change closes the open interval (`valid_to = now`) and opens a new one;
a partial unique index in the database guarantees exactly one open interval per
product. Stock-level jitter is deliberately excluded from history — it would
multiply the volume without adding information.

### Selected engineering decisions

- **Surrogate key instead of EAN.** EAN is not a reliable identity: it is
  missing on weighed goods, sometimes carries a store-internal code, and one
  shelf article can carry dozens of barcodes from different suppliers.
  The canonical product therefore owns a surrogate key and EAN is one more
  attribute.
- **GTIN validation.** Mod-10 checksum plus rejection of the ranges GS1
  reserves for in-store internal use — those codes are not globally unique and
  are useless for cross-chain matching. Invalid codes are set aside rather than
  discarded.
- **Deterministic core.** Quantity normalisation, price-per-unit and price
  comparison are fully deterministic and fixture-tested.
- **Forward-only migrations**, with a database backup branch taken before every
  migration and every bulk write.
- **Fake-promotion detector.** A 30-day price minimum is tracked per item, so a
  "discount" that merely returns to the normal price is detectable from the
  first run, before any history has accumulated.

### Source code

**Source code available on request — happy to walk through it in an
interview.** The repository is private; this page describes the architecture
and scope, it is not a code release.

---

**Author:** Illia Driha, 18, Prague. Built solo in my own time — schema design,
migrations, ingestion, operational runs and tests.
