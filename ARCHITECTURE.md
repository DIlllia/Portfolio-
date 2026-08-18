# Architektura / Architecture

Jedna stránka o tom, jak data tečou a proč jsou hranice vrstev právě tam, kde
jsou. / One page on how the data flows and why the layer boundaries sit where
they do.

## Vrstvy / Layers

```
┌─────────────────────────────────────────────────────────────────┐
│  L0  INGESTION            async workers, per-chain adapters      │
│      basic pass: katalog, cena, dostupnost, pozice v kategorii   │
│      deep pass:  popis, složení, výživové hodnoty, původ         │
│      journal:    scrape_runs — kdo, kdy, kolik, s jakými chybami │
└───────────────────────────────┬─────────────────────────────────┘
                                │  normalizace jednotek, PPU,
                                │  validace GTIN, čištění HTML
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  L1  SOURCE CATALOG       products                               │
│      identita = (store_id, source_product_id)                    │
│      duplicita napříč prodejnami je zde ŽÁDOUCÍ                  │
│      ├── product_eans      jen globálně unikátní kódy            │
│      ├── categories        jmenný prostor na řetězec             │
│      └── price_history     SCD2, 1 otevřený interval / produkt   │
└───────────────────────────────┬─────────────────────────────────┘
                                │  matching kaskáda:
                                │  normalizace → EAN → kandidáti →
                                │  blokery → skóre → prahy
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  L2  GOLDEN CATALOG       master_products (surrogate PK)         │
│      1 entita = 1 reálný produkt + balení                        │
│      ◄─── product_master_links: confidence, match_method,        │
│           review_status (auto / pending / approved / rejected)   │
└───────────────────────────────┬─────────────────────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  L3  SEARCH & OFFERS      full-text + vektorové hledání nad L2,  │
│      výsledek se přes link layer rozbalí na aktuální nabídky L1  │
│      → porovnání cen, rozdělení košíku, graf historie ceny       │
└─────────────────────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
    A["L0 Ingestion<br/>async workers · run journal"] --> B
    B["L1 Source catalog<br/>products · categories · EANs"] --> H
    B --> C{"Matching cascade<br/>EAN → candidates → blockers → score"}
    C -->|"score ≥ high"| D["L2 Golden catalog<br/>master_products"]
    C -->|"mid band"| R["Review queue<br/>pending links"]
    R --> D
    C -->|"below floor"| X["no link"]
    D --> E["L3 Search<br/>full-text + vector"]
    E -->|"expand via links"| F["Current offers per store"]
    H["price_history (SCD2)"] --> G["Price chart · fake-promo detector"]
    F --> G
```

## Rozhodnutí / Decisions

### 1. Surrogate PK na kanonickém produktu

Kanonická entita má vlastní umělý celočíselný klíč. Přirozený klíč (EAN) by
jinak musel být pravdivý, stabilní a povinný — a není ani jedno z toho:
u vážených a čerstvých položek chybí, u některých zdrojů je to interní kód
prodejny, a mění se v čase (nové balení, nový dodavatel). Umělý klíč znamená,
že sloučení nebo rozdělení entity je operace nad daty, ne přepis cizích klíčů
v celé databázi.

*The canonical entity owns a surrogate integer key. A natural key (EAN) would
have to be true, stable and mandatory — and it is none of those.*

### 2. Link layer místo cizího klíče

Vazba zdrojového řádku na kanonický produkt je samostatná tabulka, ne sloupec
`master_id` v `products`. Důvody:

- **Párování je odhad, ne fakt.** Musí u sebe nést `confidence` a metodu
  (přesný kód / značka+název+množství / vektorová podobnost / ruční rozhodnutí).
- **Musí být revidovatelné.** `review_status` posílá nejistá párování do fronty
  pro člověka. Sloupec s cizím klíčem takový mezistav neumí vyjádřit.
- **Musí být přepočítatelné.** Změní-li se váhy nebo prahy, přepíší se vazby —
  zdrojová ani kanonická vrstva se nedotkne.
- **Auditovatelnost.** Historie „proč je tenhle řádek zrovna tady“ je datová,
  ne pohřbená v logu.

*A match is an estimate, not a fact: it needs confidence, a method, a review
state, and it must be recomputable without touching either catalogue.*

### 3. Proč EAN na deduplikaci nestačí

Zjištěno na reálných datech, ne teoreticky:

- **Chybí.** Vážené a čerstvé zboží často žádný čárový kód v datech nemá;
  u jednoho ze zdrojů nemá EAN vůbec nikdo — párovat se dá jen přes
  značku, název a množství.
- **Není globálně unikátní.** GS1 vyhrazuje část prefixů pro interní použití
  obchodu. Takový kód projde kontrolním součtem, ale v každém řetězci znamená
  něco jiného. Do párovací plochy nesmí; odkládá se stranou.
- **Není 1:1.** Skladový artikl typu „hlávkový salát, 1 ks“ pokrývá zboží od
  všech dodavatelů — pod jedním artiklem jich reálně bylo přes deset, všechny
  s platným kontrolním součtem. Pravidlo: položka s abnormálně velkým počtem
  kódů se nesmí párovat automaticky, jde do revize.
- **Sedí, ale produkt je jiný.** Multipack a přebalení občas sdílejí kód
  s jednotkovým balením. Proto je rozpor v množství tvrdý bloker: shoda kódu
  při rozdílném objemu nevede k automatickému sloučení.

Odsud plyne skórování: **vážený součet s přenormováním vah na přítomná pole**,
nikoli součin — chybějící popis nesmí pár ani zabít, ani ho nafouknout.
Množství a jednotka jsou tvrdý bloker. Cena vstupuje jen jako pokuta, nikdy
jako pozitivní důkaz: marže a akce se legitimně liší o desítky procent.

*EAN is missing, not globally unique, not 1:1 with a product, and sometimes
shared across package sizes — so it is one signal in a weighted cascade, not
the identity.*

### 4. SCD2 místo přepisu ceny

`price_history` drží intervaly `valid_from / valid_to`. Změna ceny nebo
dostupnosti uzavře běžící interval a otevře nový; částečný unikátní index
vynucuje právě jeden otevřený interval na produkt — invariant hlídá databáze,
ne aplikace. Ceny se před porovnáním kvantizují na dvě desetinná místa, jinak
plovoucí čárka ze zdroje generuje fantomové změny.

Historie je jediné aktivum, které se nedá dohnat zpětně: každý nesebraný den
je nenávratně ztracený. Proto se sbírá od prvního dne, ještě než na ní stojí
jakákoli funkce.

*Price history is the one asset that cannot be back-filled — every day not
collected is lost for good.*

### 5. Provozní vrstva

- **Forward-only migrace** (downgrade záměrně vyhazuje výjimku) a záložní
  větev databáze před každou migrací i hromadným zápisem.
- **Žurnál běhů** (`scrape_runs`): počty viděných/uložených položek, chyby
  a jejich vzorky, doba běhu, stav `SUCCESS / PARTIAL / FAILED`. Žurnál má
  vlastní transakci — rollback dávky nesmí smazat záznam o tom, že běh
  proběhl.
- **Izolace chyb.** Drift schématu na straně zdroje je normální stav, ne
  havárie: rozbor jedné položky je obalený tak, aby jedna vadná položka
  neshodila běh o patnácti tisících.
- **Kontrakt na hranici DTO.** Sanitizace hodnot proti schématu databáze se
  dělá v jedné vrstvě, ne v každém adaptéru zvlášť; syrová podoba se ukládá
  do JSONB pro pozdější povýšení na sloupec bez opakovaného sběru.
- **Determinismus běhů.** Vstupy se řadí před aplikací limitů, takže dva běhy
  se stejným limitem vezmou stejnou množinu položek a jsou porovnatelné.
