# Reference stránky Provenance

[Reference](../README.md) · [Návod](../../dohled/provenance.md) · [Technický kontext](../../technika/dohled-modely-a-puvod.md)

Vlastník: vývoj dohledu. Celá původní šablona a vymezené logické jednotky; součást 95 kontrol tří stránek v Jinja. [Platnost](../../zmeny/vydani.md). Bez skutečného prohlížeče nebo účtu.

## Modul `admin-dashboard/app/templates/provenance.html`

<a id="symbol-481e1a96132a52b2"></a>
### `layout`

**ID:** `SYMBOL-481e1a96132a52b2` · **Umístění:** `admin-dashboard/app/templates/provenance.html:1`

```jinja
extends/base/title; heading
```

Otevře čtecí stránku původu a časové relevance odpovědi přehledu.

**Vstupy, výsledek, účinky a meze:** Dědí base a makra source_state/metric_row/local_time. GET /provenance načítá pouze overview, nikoli všechny zdroje ostatních stránek. Nadpis a statický výklad nenahrazují ověření původu každé dílčí hodnoty.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/provenance.md).

<a id="symbol-82d01b14632fff1e"></a>
### `source`

**ID:** `SYMBOL-82d01b14632fff1e` · **Umístění:** `admin-dashboard/app/templates/provenance.html:4`

```jinja
overview source state
```

Zobrazí stav jediné načtené obálky overview.

**Vstupy, výsledek, účinky a meze:** Vstup sources.overview předá source_state s názvem Runtime overview. Vedle stavu ukáže freshness/as_of a případný error_code. Nevolá unavailable; i neznámý zdroj může dále zobrazit metadata.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/provenance.md).

<a id="symbol-67c1650bfe4936ce"></a>
### `metadata`

**ID:** `SYMBOL-67c1650bfe4936ce` · **Umístění:** `admin-dashboard/app/templates/provenance.html:5`

```jinja
six fields always rendered
```

Vypíše šest metadat nezávisle na obsahu data nebo úspěchu zdroje.

**Vstupy, výsledek, účinky a meze:** Bez stavové brány zobrazí schema_version,source_kind,generated_at,as_of,freshness a fetched_at. Tři časy se připraví přes local_time, fetched_at patří webové odpovědi dohledu. Nezobrazuje vnitřek overview.data. Neznámá náhradní obálka tak může mít čerstvé časové údaje a všechny metadatařádky, aniž dorazila použitelná provozní data. Chybějící netime atribut může být prázdný kvůli Undefined makra.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/provenance.md).

<a id="symbol-4b44b3d67a249c19"></a>
### `interpretation`

**ID:** `SYMBOL-4b44b3d67a249c19` · **Umístění:** `admin-dashboard/app/templates/provenance.html:13`

```jinja
static precedence and fail-closed text
```

Vysvětlí deklarované pořadí zdrojů a princip opatrnosti při chybě.

**Vstupy, výsledek, účinky a meze:** Pevný text uvádí runtime,kód,ověřený artefakt,datovaný dokument a deklaraci fail-closed. Neprovádí algoritmus sloučení těchto zdrojů ani samostatný audit. Skutečné větve a meze validace mají API klient a jednotlivé služby; text nelze pokládat za důkaz úplné kontroly všech čísel.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/provenance.md).
