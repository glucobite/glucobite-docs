# Kontrola a příprava katalogu souhlasů

[Reference](../README.md) · [Provozní postup a hranice](../../provoz/souhlasy-pri-startu.md) · [Start serveru](../../technika/start-serveru.md)

Úplná významová reference 15 definic ve třech modulech. Původní vybraná těla prošla 55 izolovanými kontrolami nad vymyšleným katalogem a řádky v paměti. Oba CLI vstupy, registrace všech modelů, tiskový helper a převod výstupního kódu mají v tomto běhu pouze statický přezkum. Běžný import skriptů, start backendu ani skutečná databáze se nespouštěly.

## Modul `backend/services/consent_seed_pri_startu.py`

<a id="symbol-3fb239c1ae5902cc"></a>
### `_nacti_json`

**ID:** `SYMBOL-3fb239c1ae5902cc` · **Umístění:** `backend/services/consent_seed_pri_startu.py:48`

```python
_nacti_json() -> Any
```

Načte katalog textů pro kontrolu při startu.

**Vstupy, výsledek, účinky a meze:** Líně převezme _JSON ze společného seed skriptu, přečte UTF-8 a vrátí json.loads bez vlastní validace tvaru. Soubor je backend/consent_texts.json, nikoliv připojený datový adresář. Chybu čtení, dekódování či JSON nechá vzejít volajícímu; zajisti_texty_souhlasu ji převede na stav chyba. Čtení je synchronní a proběhne před asyncio.wait_for, proto samo neleží pod časovým limitem této asynchronní kontroly. Nosič vykonal původní funkci s paměťovým čtecím objektem a syntetickým katalogem.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-e294db01a7e48055"></a>
### `_popis`

**ID:** `SYMBOL-e294db01a7e48055` · **Umístění:** `backend/services/consent_seed_pri_startu.py:54`

```python
_popis(rozdily: list[dict]) -> str
```

Převede rozdíly verzí na čitelný text provozního logu.

**Vstupy, výsledek, účinky a meze:** Pro každý slovník vyžaduje purpose, locale, version a duvod a vytvoří purpose/locale vN:duvod; položky spojí čárkou a mezerou. Vrací string, aby se kontext neztratil při redakci strukturovaných hodnot. Neprovádí I/O ani vyhodnocení závažnosti. Chybějící klíč se neřeší lokálně. Používají jej odmítnutí automatické opravy a záznam po doplnění.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-6a6bdb6512b626e9"></a>
### `_proved`

**ID:** `SYMBOL-6a6bdb6512b626e9` · **Umístění:** `backend/services/consent_seed_pri_startu.py:61`

```python
_proved(session_factory: Callable[[], Any], data: Any) -> str
```

Porovná katalog s databázovými verzemi a podle přesných rozdílů případně doplní řádky.

**Vstupy, výsledek, účinky a meze:** Otevře session_factory jako async context, načte všechny řádky společným nacti_radky a zavolá vyhodnot. Stav ok znamená rollback čtecí transakce a info; stav odlišný od nesoulad znamená rollback, warning a nevime. U nesouladu vyžaduje, aby každý zaznamenaný rozdíl měl důvod neseedovano. Jiný důvod znamená rollback a návrat nesoulad bez seedu. Při splněné podmínce volá původní upsert_texty, commit, nové načtení/vyhodnocení a čtecí rollback. Až potom vrátí naseedovano při ok, jinak nesoulad, a zaloguje počet a stav po kontrole. Prázdný seznam rozdílů by all přijal, ale současný vyhodnot jej nevrací se stavem nesoulad. Chyby předává obálce. Commit před kontrolou nelze odčinit následným čtecím rollbackem; zvláštní případ vyšší aktivní verze je popsán v provozní kapitole.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-6fdb6219fdd76b3e"></a>
### `zajisti_texty_souhlasu`

**ID:** `SYMBOL-6fdb6219fdd76b3e` · **Umístění:** `backend/services/consent_seed_pri_startu.py:100`

```python
zajisti_texty_souhlasu(session_factory: Optional[Callable[[], Any]]=None, *, limit_s: float=LIMIT_S, data: Any=None) -> str
```

Spustí kontrolu a podmíněné doplnění textů při startu s hlášeným výsledkem.

**Vstupy, výsledek, účinky a meze:** Volitelná session_factory bez hodnoty znamená líně načíst AsyncSessionLocal; data=None znamená načíst JSON, jiná hodnota se předá beze změny. Nad _proved použije asyncio.wait_for, default limit_s=15,0 sekund. Vrací ok/naseedovano/nesoulad/nevime nebo při běžné Exception warning a chyba. Timeout je zachycen jako chyba; vnější CancelledError není Exception a propaguje. Nejde o absolutní limit celého startu: synchronní načtení JSON předchází wait_for a rušení je kooperativní. Main.startup ji volá uvnitř migračního zámku po run_seed_if_empty, ještě před spuštěním smyček; výsledek nelze zaměnit za udělený souhlas účtu.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

## Modul `backend/scripts/seed_consent_versions.py`

<a id="symbol-37529aad6b7e450a"></a>
### `_register_all_models`

**ID:** `SYMBOL-37529aad6b7e450a` · **Umístění:** `backend/scripts/seed_consent_versions.py:34`

```python
_register_all_models() -> None
```

Připraví ORM registr pro samostatně spouštěný seed skript.

**Vstupy, výsledek, účinky a meze:** Líně importuje models, projde pkgutil.iter_modules nad jeho __path__ a importuje každý models.name. Funkce nemá vstup ani významový návrat; registrace a případné účinky importů jsou skutečné. Nevybírá jen ConsentVersion. Používá ji CLI main, nikoli přímo startovní obálka. Tato operace nebyla dokumentačním během spuštěna; její reference je ze čtení zdroje.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-241a11a87dac94c1"></a>
### `_text_hash`

**ID:** `SYMBOL-241a11a87dac94c1` · **Umístění:** `backend/scripts/seed_consent_versions.py:41`

```python
_text_hash(title: str, body: str) -> str
```

Vytvoří společný auditní otisk znění souhlasu.

**Vstupy, výsledek, účinky a meze:** Složí title, dvě LF a body, ořízne whitespace na okrajích celku a provede SHA-256 nad UTF-8. Nejde o samostatný trim obou částí ani o tajný hash s pepperem. Vrací hex string. Typ title/body nevaliduje; f-string převede například None a číslo na jejich textovou podobu. Stejný helper používá kontrolní skript i upsert, aby kontrola nezavedla jinou definici otisku. Původní helper porovnán s nezávisle složeným řetězcem.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-59db8a7eee61db2d"></a>
### `upsert_texty`

**ID:** `SYMBOL-59db8a7eee61db2d` · **Umístění:** `backend/scripts/seed_consent_versions.py:49`

```python
upsert_texty(db, data: dict) -> tuple[int, dict[str, int]]
```

V předané session doplní nebo upraví řádky katalogu verzí z připraveného JSON.

**Vstupy, výsledek, účinky a meze:** Pro každý jazyk v data.locales a každý kanonický účel přeskočí chybějící/falsy položku, verzi získá přes verze_ucelu; nečitelnou přeskočí s textem na stdout. Zaznamená použitou verzi, spočítá hash a vybere přesnou trojici purpose/version/locale. Chybějící řádek přidá s is_active=True. Existujícímu řádku s jiným hashem přepíše hash a zapne is_active. Stejný hash nedělá nic, takže případně neaktivní řádek neaktivuje. Vrací počet skutečných add/update a mapu použitých verzí, nikoliv počet všech načtených textů. Neprovádí commit/rollback, nemaže staré verze a nehledá nejvyšší aktivní verzi. Platnost znění ani minimální délku těla zde neověřuje. Samostatné použití může přepsat hash existující verze; automatický startup má předřazenou přísnější podmínku.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-8309b00d3cd9af65"></a>
### `main`

**ID:** `SYMBOL-8309b00d3cd9af65` · **Umístění:** `backend/scripts/seed_consent_versions.py:105`

```python
main() -> int
```

Provede ručně spuštěný seed verzí a vypíše souhrn.

**Vstupy, výsledek, účinky a meze:** Bez parametrů zaregistruje všechny modely, načte JSON, vyžádá locales, počká na DB, otevře AsyncSessionLocal, zavolá společné upsert_texty a commitne. Vypíše počet a použité verze, vrátí 0; běžné chyby nemá vlastní ochranný blok. Modulový vstup převádí návrat na exit přes asyncio.run. Samostatný skript sám nezískává startup_migration_lock a neprovádí předběžné vyhodnot; rozhodnutí o jeho spuštění náleží správci. V tomto dokumentačním běhu nebyl spuštěn ani normálně importován; upsert byl vybrán AST a vykonán výhradně v paměti.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

## Modul `backend/scripts/check_consent_versions.py`

<a id="symbol-9ea7eeac0356c3d1"></a>
### `ocekavane_radky`

**ID:** `SYMBOL-9ea7eeac0356c3d1` · **Umístění:** `backend/scripts/check_consent_versions.py:55`

```python
ocekavane_radky(data: Any) -> tuple[list[dict], list[str]]
```

Odvodí porovnávané verze a otisky ze zdrojového katalogu.

**Vstupy, výsledek, účinky a meze:** Vstup může mít libovolný tvar; vyžaduje dict s dict locales, jinak vrací prázdné očekávání a důvod nevime. Prochází pouze kanonické účely po jednotlivých jazycích. Chybějící/falsy položku přeskočí; chybný slovník či nepřítomné title/body zaznamená jako nevime. Použije společné verze_ucelu a _text_hash, vrací list purpose/locale/version/text_hash a seznam poznámek. Nekontroluje klinickou/právní správnost textu, minimální délku ani obsah zástupných frází. Typy title/body samostatně nevaliduje: při existujících klíčích může projít i null nebo číslo, které hash helper převede na text.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-e28ef6961204d4cf"></a>
### `porovnej`

**ID:** `SYMBOL-e28ef6961204d4cf` · **Umístění:** `backend/scripts/check_consent_versions.py:95`

```python
porovnej(ocekavane: Iterable[dict], radky: Iterable[dict]) -> list[dict]
```

Najde první relevantní důvod nesouladu pro každou očekávanou trojici.

**Vstupy, výsledek, účinky a meze:** Materializuje řádky DB, pro každý očekávaný účel/jazyk hledá první shodnou celočíselnou verzi. Chybí-li, přidá neseedovano a pokračuje rovnou na další očekávání. Jinak postupně kontroluje hash, aktivitu a nakonec vyšší aktivní verze; po první chybě dané trojice pokračuje dál. Hash do rozdílu zkrátí na 12 znaků, vyšší verzi uvede nejvyšší. Přesný chybějící řádek tedy odloží kontrolu vyšší aktivní verze až na další vyhodnocení po doplnění. Duplicity očekává vyřešené databázovým unikátním omezením; neznámé nepožadované řádky samostatně nehlásí.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-80156fc8d739fd4b"></a>
### `nacti_radky`

**ID:** `SYMBOL-80156fc8d739fd4b` · **Umístění:** `backend/scripts/check_consent_versions.py:127`

```python
nacti_radky(spojeni: Any) -> list[dict]
```

Přečte sloupce nutné pro porovnání katalogu verzí.

**Vstupy, výsledek, účinky a meze:** Předaná AsyncSession nebo AsyncConnection vykoná textový SELECT purpose,version,locale,text_hash,is_active FROM consent_versions. Vrací seznam dict z _mapping každého výsledku. Bez filtru účtu, řazení, zápisu či vlastního rollbacku. Účelem je globální katalog textů, nikoliv rozhodnutí uživatelů. Chybu přenechá volajícímu; v dokumentaci dotaz obsluhovaly syntetické řádky bez skutečné databáze.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-e385c17ad19d5504"></a>
### `vyhodnot`

**ID:** `SYMBOL-e385c17ad19d5504` · **Umístění:** `backend/scripts/check_consent_versions.py:137`

```python
vyhodnot(data: Any, radky: Optional[list[dict]]) -> dict
```

Sestaví společný verdikt souladu katalogu a načtených řádků.

**Vstupy, výsledek, účinky a meze:** Připraví očekávané řádky. radky=None znamená nevime, nula zkontrolovaných a poznámku o nečitelných verzích. Jinak zavolá porovnej a při žádném očekávání přidá nevíme-poznámku. Priorita je jakýkoliv rozdíl→nesoulad, jinak poznámky→nevime, jinak ok. Známé rozdíly tedy mohou přebít stav nevime, ale poznámky zůstanou ve výsledku. Vrací status, zkontrolovano, rozdily a nevime; jde o čisté zpracování dodaných dat, nikoliv vlastní čtení souboru či DB.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-954418b275f2decf"></a>
### `kod_pro`

**ID:** `SYMBOL-954418b275f2decf` · **Umístění:** `backend/scripts/check_consent_versions.py:156`

```python
kod_pro(vysledek: dict) -> int
```

Převede verdikt kontroly na návratový kód konzolového nástroje.

**Vstupy, výsledek, účinky a meze:** Povinné status mapuje ok na 0, nesoulad na 1, ostatní hodnoty na 2. Chybějící klíč vyvolá chybu. Tento integer není návratovou hodnotou zajisti_texty_souhlasu, která používá textové stavy. Kód 2 znamená neznámý stav, ne potvrzený soulad.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-e41f6f1a3e2e8b65"></a>
### `vypis`

**ID:** `SYMBOL-e41f6f1a3e2e8b65` · **Umístění:** `backend/scripts/check_consent_versions.py:160`

```python
vypis(vysledek: dict) -> None
```

Vypíše lidský souhrn kontroly a poslední strojově čitelný JSON řádek.

**Vstupy, výsledek, účinky a meze:** Podle status uvede soulad, rozdíly s návrhem ručního příkazu, nebo nevíme. Potom vypíše všechny nevíme-poznámky a json.dumps s ensure_ascii=True. Nezapisuje DB a samotný návrh příkazu nic nespouští. Poslední JSON je rozhraním pro provozní skripty. V tomto novém běhu funkce nebyla volána; popis je ověřen čtením původního těla.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="symbol-4df77bada1f2b434"></a>
### `main`

**ID:** `SYMBOL-4df77bada1f2b434` · **Umístění:** `backend/scripts/check_consent_versions.py:176`

```python
main() -> int
```

Spustí pouze čtecí provozní porovnání verzí souhlasů.

**Vstupy, výsledek, účinky a meze:** Přečte společnou _JSON cestu; chyby souboru, Unicode či JSON zachytí, vypíše nevime a vrátí 2. Potom zkusí AsyncSessionLocal, nacti_radky a rollback; běžná DB chyba ponechá radky=None. Nad výsledkem zavolá vyhodnot, vypis a kod_pro. Nevolá upsert a necommituje. Neošetřené poškození vnitřního tvaru mimo uvedené bloky nemusí mít standardní exit2. CLI může volat deployment/health-check; tento dokumentační běh ho nevykonal ani normálně neimportoval.

**Souvislosti:** [Provozní výklad](../../provoz/souhlasy-pri-startu.md) propojuje výsledek kontroly, zápis a následné porovnání. [Souhlas účtu](../../technika/souhlasy-server.md) je samostatný záznam; příprava textů jej neuděluje. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start) vymezuje syntetické závislosti a části kontrolované pouze čtením.

<a id="souhlasy-testy-modul"></a>
## Testovací modul `scripts/tests/test_check_consent_versions_2026_09_2x.py`

Tento oddíl vysvětluje, co testovací kód požaduje od [kontrolního skriptu](#symbol-e385c17ad19d5504) a jak připravuje podklady. Vychází ze čtení celého testovacího modulu k 8. 11. 2026, v rozsahu 1–172. Testy se při tomto přezkumu nespouštěly, neimportovaly ani nesbíraly testovacím nástrojem. Všechna níže uvedená očekávání jsou podmínky zapsané v kódu, nikoli doložený současný výsledek PASS.

Předchozích 15 karet popisuje tři produkční a kontrolní moduly; tento samostatný oddíl jejich obsah ani historické ověření nemění. Dřívějších 55 izolovaných kontrol z úvodu patří k uvedenému staršímu ověření. Zde bylo ručně rozlišeno 12 deklarací: tři pomocné funkce, osm testovacích funkcí a jedna vnořená asynchronní funkce. Historický katalog má 14 položek, protože navíc zachycuje modul jako celek a místo čtení konfigurace. To nejsou další dva testy ani nově vytvořená ID.

**Modulový vstup, účinky a vazby:** Při načtení souboru se vypočte cesta k backendu podle umístění testu a vloží se na začátek `sys.path`. Už samotný import tedy upravuje hledání dalších modulů. Pomocné funkce následně načítají kontrolní skript a katalog textů; jejich závislosti zde nebyly znovu otevřeny ani spuštěny. Soubor neobsahuje samostatnou hlavní CLI obsluhu. Testovací funkce nepřijímají parametry a po úspěšném dokončení všech příkazů vracejí implicitní `None`; běžná neúspěšná podmínka `assert` vyvolá `AssertionError`. Při vypnutých asercích však tyto podmínky nemusejí být vykonány.

**Základní mez:** Většina případů vytváří řádky v paměti, ale katalog čte ze souboru a kontrolní modul importuje. Poslední test navíc obsahuje skutečnou databázovou přípravu i úklid. Označit celý modul za izolovaný paměťový test nebo za čistě čtecí databázovou operaci by proto bylo nepřesné. Provozní význam souhlasů je popsán v [provozním postupu](../../provoz/souhlasy-pri-startu.md); testy neposuzují právní ani klinickou správnost textů.

<a id="symbol-c0420c5e77758d00"></a>
### Testovací pomocník `_modul`

**Původní ID:** `SYMBOL-c0420c5e77758d00` · **Současný rozsah testovacího zdroje:** 32–36.

Bez parametrů provede lokální import `scripts.check_consent_versions` a vrátí získaný modul. Testy jeho prostřednictvím volají [odvození očekávaných řádků](#symbol-9ea7eeac0356c3d1), [vyhodnocení](#symbol-e385c17ad19d5504), [načtení řádků](#symbol-80156fc8d739fd4b) a [převod návratového kódu](#symbol-954418b275f2decf). Importní chyby i případné chyby inicializace závislostí nechává projít. Ovlivňuje jej již změněná vyhledávací cesta a stav běžícího interpretu; tato reference nepotvrzuje bezúčinnost importu.

<a id="symbol-b1338a39c8feca87"></a>
### Testovací pomocník `_data`

**Původní ID:** `SYMBOL-b1338a39c8feca87` · **Současný rozsah:** 39–40.

Bez parametrů synchronně přečte katalog souhlasů v backendu jako UTF-8 a vrátí výsledek `json.loads`. Nemá vlastní validaci struktury ani náhradní obsah. Chyby souboru, dekódování a JSON předá volajícímu. Skutečný katalog se při tomto přezkumu nečetl. Každé zavolání v testu znamená nové čtení: řádky připravené pomocníkem a pozdější vyhodnocení nemají společný zmrazený snímek, pokud někdo mezitím soubor změní.

<a id="symbol-e8443917897965a1"></a>
### Testovací pomocník `_db_radky_ze_json`

**Původní ID:** `SYMBOL-e8443917897965a1` · **Současný rozsah:** 43–55.

Přebírá kontrolní modul `m` a pojmenované volby pro posun verze a výběr účelu, jehož otisk se má úmyslně poškodit. Nad nově načteným katalogem zavolá `ocekavane_radky`, ověří neprázdné očekávání a vrátí dvojici původního očekávání a nového seznamu slovníků podobných databázovým řádkům. Kopíruje účel a jazyk, upraví verzi podle volby, vybranému účelu dosadí syntetický chybný otisk a všechny připravené řádky označí za aktivní. Sám se k databázi nepřipojuje.

Neprázdnost hlídá aserce; poznámky o nejistotě používá v jejím diagnostickém textu. Chybějící klíče, nepoužitelný typ verze nebo chyba převzaté funkce nejsou lokálně opraveny. Výběr poškození se vztahuje na všechny řádky se shodným účelem; jedinečnost nevynucuje. Bez nalezeného účelu by se žádný otisk nezměnil. Konkrétní katalogové verze, texty ani syntetické otisky zde nejsou provozním vzorem.

<a id="symbol-0e0d6d6051ddc13a"></a>
### `test_1_neseedovana_nova_verze_je_nesoulad`

**Původní ID:** `SYMBOL-0e0d6d6051ddc13a` · **Současný rozsah:** 58–67.

Připraví syntetické řádky se starší verzí a porovná je s nově načteným katalogem. Požaduje `status=nesoulad`, kód `1`, množinu důvodů přesně `neseedovano` a počet rozdílů rovný počtu očekávaných řádků. Tak vyjadřuje, že nově očekávané znění dosud nebylo doplněno. Množina důvodů neporovnává jednotlivé účely a jazyky; samostatná kontrola počtu omezuje celkový počet rozdílů. Importní, čtecí a vyhodnocovací chyby i nesplněné aserce nechává projít.

<a id="symbol-a3ddac84076781b0"></a>
### `test_2_vsechno_sedi`

**Původní ID:** `SYMBOL-a3ddac84076781b0` · **Současný rozsah:** 70–76.

Připraví řádky bez posunu a poškození, potom znovu načte katalog pro vyhodnocení. Požaduje `status=ok`, kód `0` a kladný počet zkontrolovaných položek shodný s očekáváním. Neprovádí samostatné porovnání skutečné databáze ani další explicitní aserci prázdného seznamu rozdílů. Chyby závislostí a nesplněné podmínky předává testovacímu volajícímu.

<a id="symbol-02645104a54d94fc"></a>
### `test_3_jiny_otisk_je_nesoulad`

**Původní ID:** `SYMBOL-02645104a54d94fc` · **Současný rozsah:** 79–85.

Nechá pomocníka nahradit otisk jednoho zvoleného účelu syntetickým chybným otiskem a zavolá vyhodnocení. Požaduje kód `1`, přesný jednoprvkový seznam účelů v rozdílech a důvod `otisk_nesedi` u prvního rozdílu. Stavový text samostatně neověřuje. Aserce seznamu současně závisí na jeho pořadí i délce; chybějící nebo opakovaný vybraný účel může očekávání porušit. Tento případ neověřuje samotnou kryptografickou konstrukci otisku ani platnost textu souhlasu.

<a id="symbol-68d73f21ecd0fe9b"></a>
### `test_4_vyssi_aktivni_verze_v_db_je_nesoulad`

**Původní ID:** `SYMBOL-68d73f21ecd0fe9b` · **Současný rozsah:** 88–96.

Zkopíruje první připravený řádek, zvýší jeho verzi, změní otisk a přidá jej k původnímu seznamu. Vyhodnocení má dát kód `1` a jako první důvod `db_ma_vyssi_aktivni_verzi`. Nevyžaduje přesný počet všech rozdílů ani explicitní stavový text. Závisí na existenci prvního řádku; tu za běžného režimu podporuje aserce pomocníka. Jde o změnu paměťového podkladu, žádný řádek se tímto tělem do databáze nevkládá.

<a id="symbol-ff8eb85b0cb88904"></a>
### `test_4b_neaktivni_radek_je_nesoulad`

**Původní ID:** `SYMBOL-ff8eb85b0cb88904` · **Současný rozsah:** 99–105.

První nový paměťový řádek označí za neaktivní a zavolá vyhodnocení s dalším čtením katalogu. Požaduje kód `1` a první důvod `neaktivni`. Úplný seznam rozdílů ani stavový text samostatně nekontroluje. Mutuje pouze svůj připravený slovník; nedokládá přepnutí příznaku ve skutečné databázi. Prázdný seznam nebo chyby závislostí se zde nezachraňují.

<a id="symbol-8904b6500854552d"></a>
### `test_5_db_necitelna_je_nevime_ne_ok`

**Původní ID:** `SYMBOL-8904b6500854552d` · **Současný rozsah:** 108–115.

Nejprve předá `None` místo databázových řádků: požaduje `status=nevime` a kód `2`. Potom předá prázdný jazykový katalog a prázdné řádky, kde ověřuje kód `2`, nikoli samostatně stavový text. První varianta modeluje nečitelný vstup, skutečný výpadek spojení nevyvolává. První vyhodnocení stále závisí na čtení katalogového souboru. Nejasný výsledek zde nemá být vydán za potvrzený soulad.

<a id="symbol-255a43b8be59c3dc"></a>
### `test_5b_skript_nic_nezapisuje_staticky`

**Původní ID:** `SYMBOL-255a43b8be59c3dc` · **Současný rozsah:** 118–122.

Pokud je spuštěn, přečte text produkčního kontrolního skriptu. Odstraní jen řádky začínající po odříznutí levých mezer komentářovým znakem a ve zbytku hledá pevnou sadu podřetězců souvisejících se zápisem a commitem. Každý z nich má chybět. Kontrola nerozlišuje programový příkaz, řetězec a vložený komentář a nerozšiřuje se do importovaných modulů. Při tomto přezkumu nebyl produkční soubor touto cestou otevřen.

Nález v neprováděném řetězci může podmínku porušit; jiný zápis, odlišná velikost písmen, skládání textu za běhu nebo nepřímá zapisovací metoda mohou uniknout. Souborové a dekódovací chyby se předávají. Tato textová aserce nedokazuje obecnou databázovou bezúčinnost kontrolního skriptu a už vůbec ne bezúčinnost následujícího integračního testu.

<a id="cfg-28b52fe10126dd26"></a>
### Konfigurační brána databázového testu

**Původní ID místa čtení:** `CFG-28b52fe10126dd26` · **Současné čtení a podmínka:** 126–128.

Poslední test čte vyhrazenou proměnnou prostředí s připojením a asercí vyžaduje neprázdnou hodnotu. Chybějící hodnota za běžného režimu znamená chybu aserce, nikoli automatické přeskočení testu. Samotná neprázdnost nepotvrzuje platné připojení ani bezpečný testovací cíl. Zdroj neobsahuje další kontrolu, že adresa míří na databázi vyhrazenou pro test; skutečná hodnota se při dokumentaci nezjišťovala. Historická konfigurační položka neznamená další funkci a její chybějící identifikační pole zůstávají nedoplněná.

<a id="symbol-ccd49b1caa5bc9e0"></a>
### `test_6_proti_skutecnemu_postgresu_cte_a_nezapisuje`

**Původní ID:** `SYMBOL-ccd49b1caa5bc9e0` · **Současný rozsah:** 125–172.

Po konfigurační bráně importuje kontrolní modul, vytvoří podklad se starší verzí, načte potřebné části SQLAlchemy a vygeneruje jméno dočasného schématu. Definuje vnořenou funkci `beh` a spustí ji pomocí `asyncio.run`. Chybné připojení, chybějící ovladač či balíček, nedostatečná oprávnění a chyby databáze se nepřevádějí na úspěch ani automatický skip. Volání `asyncio.run` zde nemá náhradu pro situaci, kdy ve stejném vlákně už běží smyčka událostí.

Po návratu získá přečtené řádky a počet řádků. Požaduje počet rovný připravenému podkladu a po novém čtení katalogu také `status=nesoulad`, kód `1` a počet rozdílů rovný očekávání. Porovnání počtu samo neověřuje neměnnost obsahu řádků, nepřítomnost aktualizací ani stav ostatních tabulek či schémat. Aserce následují až po pokusu o úklid uvnitř `beh`; jejich selhání nevrací dřívější databázové kroky zpět. Žádné připojení ani tento test nebyly pro dokumentaci spuštěny.

<a id="symbol-32edea16871d8e95"></a>
### Vnořená asynchronní funkce `test_6_proti_skutecnemu_postgresu_cte_a_nezapisuje.beh`

**Původní ID:** `SYMBOL-32edea16871d8e95` · **Současný rozsah:** 137–165.

Nepřijímá vlastní parametry; uzavírá připojovací údaj, kontrolní modul, podklad a vygenerované jméno schématu z vnějšího testu. Vytvoří asynchronní engine a pak vstoupí do `try/finally`. V první transakční obálce založí schéma, tabulku katalogových verzí a vloží připravené řádky pomocí vázaných parametrů. Celý test tedy zapisuje svou databázovou přípravu, přestože cílem následného čtení je zkoušet čtecí kontrolní funkci.

Další spojení nastaví vyhledávací schéma, zavolá [nacti_radky](#symbol-80156fc8d739fd4b) a při úspěchu explicitně provede rollback této čtecí transakce. Na jiném spojení pak zjistí počet řádků tabulky s výslovně uvedeným schématem. Úspěšná větev vrací dvojici načtených řádků a počtu. Následný čtecí rollback nevrací předchozí dokončenou přípravu; chování transakčních obálek je závislostí SQLAlchemy a databáze, zde neověřenou spuštěním.

**Úklid a částečný neúspěch:** Blok `finally` po vstupu do `try` zkusí odstranit schéma včetně jeho závislostí a následně uvolnit engine. Chyba už při vytvoření enginu vzniká před tímto blokem. Chyba čtení před explicitním rollbackem tuto konkrétní řádku přeskočí. Selhání zahájení úklidové transakce nebo odstranění schématu může překrýt či zřetězit původní chybu a přeskočit následné uvolnění enginu, které nemá svůj vlastní ochranný `finally`. Vygenerování jména samo nezajišťuje nepřítomnost kolize; zdroj ji neřeší opakovaným pokusem. Úspěšný úklid, izolace skutečného připojení ani nezapisování mimo sledovanou tabulku nejsou tímto čtením potvrzeny.

### Jak číst zdejší doklady

Původní ID v tomto oddílu ukazují na zachovanou historickou evidenci, současné rozsahy na samostatně přečtený testovací zdroj z 8. 11. 2026. Modulová položka je pouze evidence souboru; nevzniká nový kanonický alias. Ručních 50 negativních a hraničních rozborů slouží k popisu očekávání a mezí a má stav `NOT_EXECUTED` se skutečnými výsledky ponechanými prázdnými. Nejde o nový běh starších 55 kontrol ani o potvrzení současné databázové či právní správnosti.
