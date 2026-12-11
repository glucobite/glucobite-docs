# Úplnost allowlistu darování

Úplnost rozhodnutí pro vlastněné tabulky, hranice sloupců a dvě odlišné statické pojistky importů chrání výběr dat. Testy používají skutečnou deklaraci KATEGORIE a metadata modelů.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_f9_allowlist_uplnost_2026_10_23.py` byl přečten ve stavu SHA-256 `fea66b5d453ee771abc0dda1fbb84179f5acafa21a0966b6b4313eded446f00e`. Rozsahy a prototypy níže odpovídají tomuto snímku z 25. 10. 2026. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 10 vlastních definic a 3 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

_vsechny_modely by při skutečném testu importovalo každý modelový modul a jeho registrační účinky; dokumentace je neimportovala. Import scan zahrnuje omezené AST tvary, append-only scanner omezené regex tvary. Nejde o obecnou síťovou izolaci nebo databázové oprávnění.

## Přehled definic

- [_vsechny_modely](#symbol-symbol-0790f200f6fbf17b) — Registruje všechny objevené modelové moduly pro kontrolu ORM metadat.
- [test_kazda_vlastnena_tabulka_ma_rozhodnuti_2026_10_23](#symbol-symbol-a30eb077bcafe898) — Specifikuje úplnost rozhodnutí o exportu vlastněných tabulek.
- [test_povolene_sloupce_existuji_a_nejsou_zakazane_2026_10_23](#symbol-symbol-8a58d1aebf45800c) — Specifikuje shodu exportního allowlistu s ORM sloupci.
- [test_tabulka_neni_zaroven_v_kategorii_i_v_nikdy_2026_10_23](#symbol-symbol-fd03f0555d5aac75) — Specifikuje vyloučení rozporu povoleného a zakázaného exportu.
- [test_jadro_povinne_a_volitelne_vychozi_vypnute_2026_10_23](#symbol-symbol-aa28881c273c1964) — Specifikuje povinné jádro a výchozí vypnutí volitelných kategorií.
- [test_nazvy_jidel_jdou_poznamky_ne_2026_10_23](#symbol-symbol-a4937fae2c2b808f) — Specifikuje současnou variantu přenosu názvů jídel.
- [test_kategorie_jidel_jen_vychozi_jinak_other_2026_10_23](#symbol-symbol-8c3518657227c85d) — Specifikuje převod názvů kategorií na omezené kódy.
- [test_h4_exporter_nic_neodesila_2026_10_23](#symbol-symbol-e3ad9aeb3b214268) — Specifikuje nepřítomnost zakázaných importních jmen v exportéru.
- [test_h3_h1_exporter_neimportuje_davku_ani_alarmy_2026_10_23](#symbol-symbol-b06050d53bbaea1f) — Specifikuje textovou hranici importů dávky, IOB a alarmů.
- [test_k9_historie_je_append_only_2026_10_23](#symbol-symbol-413fc2b1902c1544) — Specifikuje omezený statický zákaz přepisování historie v běhových zdrojích.

## Deklarace a nastavení modulu

### BACKEND

Řádky 26–26; FIELD-F9-TEST-006. Typ: Path ke kořeni backendu.

```python
BACKEND = Path(__file__).resolve().parents[1]
```

**Hodnota a původ:** parents[1] od příslušného souboru

**Úloha:** Čtení kódu, modelů, migrací nebo consent textu pro tuto konkrétní sadu.

**Meze:** Samostatná konstanta tohoto modulu; stejný název v jiném modulu nemá stejnou identitu.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### ZAKAZANE_SLOUPCE

Řádky 29–34; FIELD-F9-TEST-007. Typ: set názvů zakázaných polí.

```python
ZAKAZANE_SLOUPCE = {
    "note", "photo_path", "insulin_name", "sensor_serial", "pen_serial", "idempotency_key",
    "device_id", "oura_id", "raw_json", "data_sources", "title", "body", "extra",
    "first_name", "last_name", "address", "birth_date", "client_session_id",
    "kontext_aktivity", "linked_insulin_event_ids", "hashed_password", "email",
}
```

**Hodnota a původ:** 22 názvů v přesné uložené deklaraci

**Úloha:** Porovnání každého allowlist sloupce s touto množinou.

**Meze:** Povoluje meal_name_snapshot; zákaz poznámek nelze rozšířit na všechny názvy jídel.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### ZAKAZANE_IMPORTY

Řádky 93–94; FIELD-F9-TEST-008. Typ: set modulových prefixů.

```python
ZAKAZANE_IMPORTY = {"httpx", "requests", "smtplib", "aiohttp", "urllib.request",
                    "aiosmtplib", "http.client", "socket", "ftplib"}
```

**Hodnota a původ:** httpx, requests, smtplib, aiohttp, urllib.request, aiosmtplib, http.client, socket, ftplib

**Úloha:** AST Import/ImportFrom kontrola donation zdrojů při případném testu.

**Meze:** Nezachytí každou dynamickou komunikaci ani obecný přenos dat.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-0790f200f6fbf17b"></a>
<a id="symbol-symbol-0790f200f6fbf17b"></a>

### _vsechny_modely

`SYMBOL-0790f200f6fbf17b` · řádky 37–39 · nová deterministická raw identita.

```python
def _vsechny_modely():
```

**Účel:** Registruje všechny objevené modelové moduly pro kontrolu ORM metadat.

**Vstupy a předpoklady:** Balíček models a jeho __path__; importlib a pkgutil.

**Výstup:** None; vedlejším výsledkem jsou registry SQLAlchemy.

**Postup a rozhodování:** Pro každý iter_modules výsledek zavolá importlib.import_module models.<jméno>.

**Vedlejší účinky:** Při skutečném běhu vykoná module-level kód modelů a může registrovat ORM event hooky.

**Chyby a meze:** Importní a registrační chyby propagují; nejde o pouhé pasivní čtení textu.

**Volající a návaznosti:** test_povolene_sloupce_existuji_a_nejsou_zakazane.

**Životní cyklus:** Na procesové modelové metadatové sadě; při dokumentování se tento registrující helper nevolal.

Otisk přesného uloženého zdrojového segmentu: `80abfe3d0711b6fd4926fe38a7ddacd81a7ddcd10d6290e896c02f8d6e949130`.

<a id="symbol-a30eb077bcafe898"></a>
<a id="symbol-symbol-a30eb077bcafe898"></a>

### test_kazda_vlastnena_tabulka_ma_rozhodnuti_2026_10_23

`SYMBOL-a30eb077bcafe898` · řádky 42–47 · nová deterministická raw identita.

```python
def test_kazda_vlastnena_tabulka_ma_rozhodnuti_2026_10_23():
```

**Účel:** Specifikuje úplnost rozhodnutí o exportu vlastněných tabulek.

**Vstupy a předpoklady:** OWNED_TABLES, K.ROZHODNUTO a K.NIKDY_NEEXPORTOVAT.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Seřadí chybějící klíče a požaduje prázdný seznam; všechny důvody nikdy musí mít strip neprázdný.

**Vedlejší účinky:** Vlastní tělo čte načtené registry.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepotvrzuje, že odůvodnění je věcně správné nebo že SQL vždy dodrží allowlist.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `8401f2a0acf3da3f034dd5d9608cf613d68920a5a01c6344ff132e85335d10d5`.

<a id="symbol-8a58d1aebf45800c"></a>
<a id="symbol-symbol-8a58d1aebf45800c"></a>

### test_povolene_sloupce_existuji_a_nejsou_zakazane_2026_10_23

`SYMBOL-8a58d1aebf45800c` · řádky 50–58 · nová deterministická raw identita.

```python
def test_povolene_sloupce_existuji_a_nejsou_zakazane_2026_10_23():
```

**Účel:** Specifikuje shodu exportního allowlistu s ORM sloupci.

**Vstupy a předpoklady:** KATEGORIE, ZAKAZANE_SLOUPCE a Base.metadata po _vsechny_modely.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Projde každou kategorii/tabulku/sloupec, požaduje existenci a nepřítomnost zakázaného jména.

**Vedlejší účinky:** Importuje všechny modely a čte ORM metadata; vlastní tělo neprovádí DB SELECT.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nedokládá přesný schema stav konkrétní migrované DB ani citlivost všech obsahů povolených polí.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `0dccb1331930f03b83f1aaf1a20d8a375ed347020f1209435b97d62486d7658a`.

<a id="symbol-fd03f0555d5aac75"></a>
<a id="symbol-symbol-fd03f0555d5aac75"></a>

### test_tabulka_neni_zaroven_v_kategorii_i_v_nikdy_2026_10_23

`SYMBOL-fd03f0555d5aac75` · řádky 61–63 · nová deterministická raw identita.

```python
def test_tabulka_neni_zaroven_v_kategorii_i_v_nikdy_2026_10_23():
```

**Účel:** Specifikuje vyloučení rozporu povoleného a zakázaného exportu.

**Vstupy a předpoklady:** KATEGORIE a NIKDY_NEEXPORTOVAT.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Sjednotí tabulky kategorií a požaduje prázdný průnik s nikdy.

**Vedlejší účinky:** Pouze množiny v paměti.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nekontroluje kolizi dvou kategorií pro tutéž tabulku; macros a carbs mohou záměrně sdílet tabulku.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `a44f4d7b583782a9251613fe102ff8f7941f815d0af595d998bd64220803e969`.

<a id="symbol-aa28881c273c1964"></a>
<a id="symbol-symbol-aa28881c273c1964"></a>

### test_jadro_povinne_a_volitelne_vychozi_vypnute_2026_10_23

`SYMBOL-aa28881c273c1964` · řádky 66–74 · nová deterministická raw identita.

```python
def test_jadro_povinne_a_volitelne_vychozi_vypnute_2026_10_23():
```

**Účel:** Specifikuje povinné jádro a výchozí vypnutí volitelných kategorií.

**Vstupy a předpoklady:** Šest klíčů JADRO, katalog a normalizuj_kategorie.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Požaduje shodné jádro a bool default právě pro něj, strict false glucose vyhodí JadroNelzeVypnout, tolerantní jej ponechá True, neznámý klíč vyhodí ValueError.

**Vedlejší účinky:** Volá čistou normalizaci nad syntetickými slovníky.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje skutečné uložené nastavení účtu nebo stav mobilního přepínače.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `4b452ff7384e1d833a56bef409482828f3a6425a5cee92b2e9210c6495cf9929`.

<a id="symbol-a4937fae2c2b808f"></a>
<a id="symbol-symbol-a4937fae2c2b808f"></a>

### test_nazvy_jidel_jdou_poznamky_ne_2026_10_23

`SYMBOL-a4937fae2c2b808f` · řádky 77–82 · nová deterministická raw identita.

```python
def test_nazvy_jidel_jdou_poznamky_ne_2026_10_23():
```

**Účel:** Specifikuje současnou variantu přenosu názvů jídel.

**Vstupy a předpoklady:** Carbs allowlist a NAZVY_JIDEL_OBSAZENY.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vyžaduje meal_name_snapshot, příznak True a absenci note ve všech meal_events allowlistech.

**Vedlejší účinky:** Pouze čte deklarace.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neznamená odstranění každého volného textu: název jídla se naopak má přenášet.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `d1de65b97f64cd14a1eada57bd894b7a8d187ca9d01b9604ffc33a81306b3d5e`.

<a id="symbol-8c3518657227c85d"></a>
<a id="symbol-symbol-8c3518657227c85d"></a>

### test_kategorie_jidel_jen_vychozi_jinak_other_2026_10_23

`SYMBOL-8c3518657227c85d` · řádky 85–90 · nová deterministická raw identita.

```python
def test_kategorie_jidel_jen_vychozi_jinak_other_2026_10_23():
```

**Účel:** Specifikuje převod názvů kategorií na omezené kódy.

**Vstupy a předpoklady:** Pět vstupů včetně diakritiky, whitespace, vlastního jména a None.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Očekává breakfast, lunch, quick_carbs a dvakrát other.

**Vedlejší účinky:** Pouze volání textového helperu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje všechny jazyky nebo každý možný vlastní název.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `fe0a52dbd8b3c63a32d55473c3ea287d475ce1f1b1b1e4e4dd2a946fa0c3afaf`.

<a id="symbol-e3ad9aeb3b214268"></a>
<a id="symbol-symbol-e3ad9aeb3b214268"></a>

### test_h4_exporter_nic_neodesila_2026_10_23

`SYMBOL-e3ad9aeb3b214268` · řádky 97–110 · nová deterministická raw identita.

```python
def test_h4_exporter_nic_neodesila_2026_10_23():
```

**Účel:** Specifikuje nepřítomnost zakázaných importních jmen v exportéru.

**Vstupy a předpoklady:** Všechny Python zdroje services/donation a ZAKAZANE_IMPORTY.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Při skutečném testu ast.parse/ast.walk sbírá Import a ImportFrom moduly i aliasy a zakáže shodu nebo podmodul.

**Vedlejší účinky:** Čtení a AST rozbor zdrojů by nastal až při testu; při dokumentování se tento parser nespouštěl.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Importní allowlist není obecný důkaz nepřítomnosti dynamických importů, nepřímé sítě nebo [varovné slovo] volání.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `69f21cb2ebca997001047c4454b752d75df3033cb6a1419053969b4c4f9ae84f`.

<a id="symbol-b06050d53bbaea1f"></a>
<a id="symbol-symbol-b06050d53bbaea1f"></a>

### test_h3_h1_exporter_neimportuje_davku_ani_alarmy_2026_10_23

`SYMBOL-b06050d53bbaea1f` · řádky 113–119 · nová deterministická raw identita.

```python
def test_h3_h1_exporter_neimportuje_davku_ani_alarmy_2026_10_23():
```

**Účel:** Specifikuje textovou hranici importů dávky, IOB a alarmů.

**Vstupy a předpoklady:** Šest zakázaných modulových fragmentů a exportní Python texty.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Regex od začátku řádku hledá from/import a jméno; každá shoda je assertion.

**Vedlejší účinky:** Pouze zdrojové čtení a regex.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nejde o úplný dependency graf ani ověření alarmového chování.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `f3dbecbd6ad07fb5dad4574fd71b99da4a998a0b4cadd28ecb2e1958aa508990`.

<a id="symbol-413fc2b1902c1544"></a>
<a id="symbol-symbol-413fc2b1902c1544"></a>

### test_k9_historie_je_append_only_2026_10_23

`SYMBOL-413fc2b1902c1544` · řádky 122–133 · nová deterministická raw identita.

```python
def test_k9_historie_je_append_only_2026_10_23():
```

**Účel:** Specifikuje omezený statický zákaz přepisování historie v běhových zdrojích.

**Vstupy a předpoklady:** Backend Python soubory mimo tests, migrace, .venv a skryté cesty.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Regex hledá update/delete s UserProfileHistory nebo textovým názvem tabulky a SQL UPDATE/DELETE FROM; seznam nálezů musí být prázdný.

**Vedlejší účinky:** Čte text zdrojů errors=ignore.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepředstavuje DB oprávnění/trigger zákaz a nezachytí všechny dynamické nebo aliasované zápisy; účetní výmaz je samostatná dovolena cesta.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `658e8ea30e6d4abc0293df67abb121c5f98af0e284779b0b104181bf34c751c2`.
