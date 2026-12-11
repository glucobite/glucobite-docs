# Reference stránky Potraviny v dohledu

[Reference](../README.md) · [Návod stránky](../../dohled/potraviny.md) · [API klient](../../technika/dohled-api-klient.md)

Vlastník: vývoj dohledu. Platnost podle [matice vydání](../../zmeny/vydani.md). Dvě vybrané funkce main a jejich lambda, pět logických jednotek celé foods.html. 36 kontrol původního HTML vykreslení a vybraných funkcí; celý main ani prohlížeč tím ověřeny nejsou.

## Modul `admin-dashboard/app/main.py`

<a id="symbol-9b50728602c4cb1b"></a>
### `create_app.fetch_foods_not_found`

**ID:** `SYMBOL-9b50728602c4cb1b` · **Umístění:** `admin-dashboard/app/main.py:417`

```python
fetch_foods_not_found(record: SessionRecord) -> dict
```

Načte potravinový přehled přes jeho specializovanou kontrolu.

**Vstupy, výsledek, účinky a meze:** Vstupem je SessionRecord, implicitně backend uzavřený create_app. Pokud klient chybí, vrátí unknown secret_unavailable/dataNone bez sítě. Jinak zavolá backend.get_foods_not_found s access_token relace. Nepoužívá obecné fetch ani další vlastní filtr. Synchronní funkci předává stránka do společného paralelního načítání.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-ad9a73364985170d"></a>
### `create_app.foods`

**ID:** `SYMBOL-ad9a73364985170d` · **Umístění:** `admin-dashboard/app/main.py:875`

```python
foods(request: Request)
```

Obslouží administrátorskou webovou stránku Potraviny.

**Vstupy, výsledek, účinky a meze:** Async GET /foods. Await require_admin; RedirectResponse vrací okamžitě bez načtení přehledu. Pro získaný záznam předá render_section request, record, foods.html, sekci foods a slovník jediného jobu foods. Společná vrstva provede souběh, kontrolu ztracené autentizace, audit a vykreslení; handler sám žádné jídlo neukládá ani neodesílá upozornění. V izolaci byly tyto navazující služby explicitními náhradami.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-ffbb406e0b5fe1bf"></a>
### `create_app.foods.lambda#1`

**ID:** `SYMBOL-ffbb406e0b5fe1bf` · **Umístění:** `admin-dashboard/app/main.py:892`

```python
lambda
```

Odloží načtení potravin do společného mechanismu zdrojů stránky.

**Vstupy, výsledek, účinky a meze:** Bez parametrů, uzavírá record a fetch_foods_not_found. Při zavolání vrátí specializovanou obálku pro token této relace. Sama nevytváří další úlohu ani cache; plánování zajišťuje render_section/gather_sources. Původní lambda byla vykonána v izolované kontrole handleru.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

## Modul `admin-dashboard/app/templates/foods.html`

<a id="symbol-b26960d4880b2e78"></a>
### `layout.title`

**ID:** `SYMBOL-b26960d4880b2e78` · **Umístění:** `admin-dashboard/app/templates/foods.html:1`

```python
extends base.html; imports source_state/empty_state/help_bubble; block title
```

Zařadí stránku do společné navigace a nastaví název záložky.

**Vstupy, výsledek, účinky a meze:** Dědí base.html, používá sdílená makra a název Potraviny · GlucoBite Dohled. Společný základ dodává přihlášenou navigaci, odhlášení, obnovení a zdroje CSS/JS. Šablona je v main vykreslena s HTML autoescape. Při dokumentační kontrole se vykreslil i původní základ; externí skripty a styly se nenačítaly.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-2abfdd14554d0d50"></a>
### `content.heading`

**ID:** `SYMBOL-2abfdd14554d0d50` · **Umístění:** `admin-dashboard/app/templates/foods.html:14`

```python
heading and fixed explanatory paragraph
```

Vysvětlí účel dvou tabulek a význam neodpovědi OFF.

**Vstupy, výsledek, účinky a meze:** Statický nadpis Potraviny: co lidé nenajdou a text o EAN/dotazu, četnosti a dnech. Věta o vysokém podílu jako o limitu OFF je silnější než podklad: stejný čítač může vzniknout timeoutem či jinou chybou. Příručka uvádí tuto mez bez změny textu aplikace.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-406d8e1c5ece2d57"></a>
### `content.source_and_metadata`

**ID:** `SYMBOL-406d8e1c5ece2d57` · **Umístění:** `admin-dashboard/app/templates/foods.html:16`

```python
foods=sources.foods; data/state gate; summary fields
```

Rozhodne, zda zobrazit přehled, a vypíše počátek a souhrnné čítače.

**Vstupy, výsledek, účinky a meze:** Vstup sources.foods; source_state vypíše stav, freshness, as_of a případný error_code. Data None nebo state mimo ok/stale→Přehled se nenačetl a žádná tabulka. Jinak d=foods.data, celkem a nenalezeno_vyskytu s fallback{}; od používá pomlčku při falsy. Čítače testují is not none; Jinja Undefined není None, takže chybějící čítač může vykreslit prázdné místo, nikoli pomlčku. To je doloženo po průchodu skutečným klientem, který nevyžaduje metadata. Stale se záměrně zobrazuje s označením.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-393eb5b64ebd22ed"></a>
### `content.scan_table`

**ID:** `SYMBOL-393eb5b64ebd22ed` · **Umístění:** `admin-dashboard/app/templates/foods.html:23`

```python
d.sken loop; OFF link; empty state
```

Vykreslí uchované nenalezené čárové kódy a jejich četnost.

**Vstupy, výsledek, účinky a meze:** Nadpis top používá délku d.sken. Neprázdný seznam→tabulka foods-sken s EAN,pocet,off_neodpovedel,prvni,posledni. EAN v externí URL se urlencode, text v HTML se escapuje; target_blank a rel noopener noreferrer. Není zde kontrola existence výrobku ani zápis do OFF. Prázdný seznam→Zatím nic se stavem not_started. Pořadí ani počty šablona nepřepočítává; přebírá serverový výřez.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

<a id="symbol-7161e591d64ac9bb"></a>
### `content.search_table`

**ID:** `SYMBOL-7161e591d64ac9bb` · **Umístění:** `admin-dashboard/app/templates/foods.html:29`

```python
d.hledani loop; normalized query; empty state
```

Vykreslí textová hledání bez výsledku odděleně od skenů.

**Vstupy, výsledek, účinky a meze:** Tabulka foods-hledani má dotaz a stejné čtyři početní/denní sloupce. Hodnoty se escapují; syntetický script v textu byl zobrazen jako text. Není zde odkaz, editace ani doplnění potraviny. Prázdný seznam→samostatné Zatím nic, nezávisle na skenech. Nápověda popisuje serverovou normalizaci; samotná šablona text nenormalizuje ani nefiltruje soukromé údaje.

**Souvislosti:** [Čtení nenalezených potravin](../../dohled/potraviny.md), [provozní význam měření](../../provoz/potraviny-nenalezeno.md), [router a obálka](router-a-obalka.md).

**Doplněný přezkum 22. října:** změny celého souboru porovnány s přesnou starší revizí. Nových 30 kontrol ověřuje původní předání provozních deklarací a skutečné Jinja HTML; ostatní původní doklady zůstávají oddělené. [Rozsah a příprava nosiče](../../vyvoj/overeni-dokumentace.md#overeni-dohled-provozni-deklarace).
