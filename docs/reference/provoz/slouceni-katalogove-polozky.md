# Sloučení katalogové položky: zdrojový kontrakt

`backend/scripts/sloucit_tvaroh_34_do_11.py` připravuje náhled, zálohu nebo přesun odkazů mezi dvěma katalogovými položkami a podmíněnou deaktivaci zdroje. Čísla ani název v cestě nejsou v této referenci ověřenými skutečnými identifikátory či položkami. Text není návodem k reálnému sloučení; vysvětluje vlastní programové rozhraní a jeho meze.

**Oblast odpovědnosti:** backend a provozní údržba katalogu; osobní garant zde není určen. **Dokumentovaný stav:** úplná prostá četba dne 6. 11. 2026, 232 řádků, SHA-256 `e39b0e587ffe85e69ddd53990d23286dde55435ef0262eaa1659571f355b2f4e`. **Stav ověření:** source-only, ruční očekávání `NOT_EXECUTED`. Skutečné potraviny, názvy, výživové hodnoty, uživatelé, DB, defaultní ID, marker i adresář zálohy zůstaly neprůhledné. Žádná operace nebyla provedena.

<a id="local-pymodule-backend-scripts-sloucit-tvaroh-34-do-11-py"></a>

## Modul a tok

**Identita:** `LOCAL:PYMODULE:backend/scripts/sloucit_tvaroh_34_do_11.py`, původ `moduly-python.json#/415`, rozsah 1–232. Jde o existující discovery klíč, nikoli novou kanonickou identitu.

Soubor má osm vlastních funkcí. Top-level importuje knihovny, `normalize_text` a přes `sqlalchemy.text` sestaví `_FK_SQL`; samotné vytvoření tohoto objektu není vykonáním dotazu. Implementace normalizace, databázové session, výsledků, transakcí a případných triggerů nebyly čteny. Pod `__main__` na řádcích 231–232 volá `main`.

Přípustné režimy jsou `nanecisto`, `zaloha` a `ostre`. Náhled stále deklaruje čtení položek, katalogu cizích klíčů a počtů odkazů. Záloha zapisuje soubor, ale vlastní větev DB změn neprovede. Ostrý režim zapisuje až po záloze; pozdější dotazy na počty i výpis jsou samostatné kroky a mohou selhat po commitu. Vlastní program nepřepočítává výživové hodnoty; účinky externích DB mechanismů se tímto neposuzují.

<a id="symbol-80ec8b6a3c6d91a0"></a>

## `_zapis_zalohu`

**Umístění / identita:** řádky 61–67, `SYMBOL-80ec8b6a3c6d91a0`. Rozhraní: `_zapis_zalohu(zaloha_dir, obsah: dict) -> str`.

Pravdivý předaný adresář použije přímo, jinak interní neprůhledný default. Vytvoří rodiče přes `mkdir(parents=True, exist_ok=True)` a název JSON odvodí z aktuálního času UTC. Přes `write_text` zapíše `json.dumps` s `ensure_ascii=False`, `indent=1`, `default=str` a UTF-8; vrátí cestu jako `str`.

Záloha obsahuje úplné řádky, tedy může obsahovat soukromé údaje. Helper nemá vlastní redakci, výlučné vytvoření, atomické nahrazení, readback nebo automatickou obnovu. Serializace přes `default=str` také není sama dokladem bezeztrátového obnovení původních typů. Chyby cesty, serializace či zápisu propagují; částečný soubor není vlastním kódem uklizen. Volá jej `proved` před změnami.

<a id="symbol-cea2033ce8a311d2"></a>

## `_odkazy`

**Umístění / identita:** řádky 70–71, `SYMBOL-cea2033ce8a311d2`. Rozhraní: `async _odkazy(session) -> list[tuple[str, str]]`.

Čeká na `_FK_SQL`, převezme `fetchall()` a vrátí dvojice `r.tabulka`, `r.sloupec`. Dotaz používá PostgreSQL katalogy `pg_constraint`, `pg_class`, `pg_attribute`, typ constraintu `f` a cíl `meals::regclass`; atribut vybírá přes `ANY(con.conkey)` a řadí podle tabulky a sloupce.

Vrací názvy bez schématu. Vlastní kód nepřidává deduplikaci, speciální rozklad složeného klíče ani spárování jednotlivého zdrojového sloupce s cílovým sloupcem složeného FK. Nejde o předem potvrzenou mapu skutečné DB. Chyby katalogového dotazu či tvaru řádku propagují; data nemění a commit nevolá. Volá ji `proved`.

<a id="symbol-ef427a8d7364c8df"></a>

## `_pocty`

**Umístění / identita:** řádky 74–80, `SYMBOL-ef427a8d7364c8df`. Rozhraní: `async _pocty(session, fks, meal_id: int) -> dict[str, int]`.

Pro každou dvojici tabulky a sloupce postupně dotazuje `count(*)` s podmínkou sloupce rovného parametru `meal_id`, převezme `scalar_one()` a uloží výsledek pod klíč `tabulka.sloupec`. Hodnota je parametr, identifikátory vkládá do SQL z předaných metadat přímo. Skutečné schéma a jeho vhodnost se zde neověřovaly.

Počty jsou po jednotlivých referenčních sloupcích, ne počet unikátních řádků napříč tabulkami. Opakovaný stejný klíč slovníku přepíše předchozí hodnotu; není zde vlastní clamp, převod výsledku nebo handler. Dotaz či `scalar_one` mohou selhat. Funkce nic nezapisuje a necommituje. `proved` ji volá pro oba vstupy před operací a pro oba znovu až po commitu.

<a id="symbol-f9fc553f6e96a799"></a>

## `_ma_updated_at`

**Umístění / identita:** řádky 83–88, `SYMBOL-f9fc553f6e96a799`. Rozhraní: `async _ma_updated_at(session, tabulka: str) -> bool`.

V `information_schema.columns` zjišťuje existenci `updated_at` v `current_schema()` pro parametrizované jméno tabulky. Vrací `r.scalar() is not None`, nikoli pravdivost skaláru. Nekontroluje schéma jiné než tento výraz a výsledek necachuje; stejnou tabulku může při více FK sloupcích dotazovat opakovaně. Chyby propagují, vlastní schéma nemění. Používá ji zápisová smyčka `proved`.

<a id="symbol-00e1535a197fa9e2"></a>

## `proved`

**Umístění / identita:** řádky 91–184, `SYMBOL-00e1535a197fa9e2`. Ručně popsané rozhraní: `async proved(session, *, rezim: str = "nanecisto", z_id: int = VYCHOZI_Z, do_id: int = VYCHOZI_DO, zaloha_dir=None, vynutit: bool = False) -> dict`. Konstanty ID jsou zde jen názvy, jejich hodnoty nebyly čteny.

### Brány před změnami

Neznámý režim vyvolá `ValueError`. Shodná ID vedou k `SystemExit` ještě před dotazem. Načte oba úplné řádky z `meals` přes `id = ANY(:ids)` a skončí přes `SystemExit`, pokud některý chybí. Vyžaduje rovnost `user_id` a pravdivý stav `is_active` cíle. Rovnost pole uživatele není samostatným ověřením oprávnění.

Jména porovná přes importované `normalize_text`; nerovnost odmítne, pokud není `vynutit=True`. Vynucení obchází pouze tuto kontrolu názvu, nikoli shodu ID, existenci, rovnost uživatele nebo aktivní cíl. Normalizace a chyby jejích vstupů nejsou zde zachyceny.

Potom získá seznam FK, počty odkazů pro zdroj i cíl a případné duplicitní aliasy. Detekce aliasů probíhá jen při výskytu dvojice `meal_aliases`, `meal_id`: vybírá ID aliasů zdroje, k nimž u cíle existuje stejný `alias_normalized`. Nejde o nové normalizování skutečných aliasů nebo o záruku kompletní deduplikace všech polí.

### Návratový slovník a konec bez zápisu

Vrací `rezim`, `z_id`, `do_id`, zdrojové `odkazy`, cílové `pred_do`, počáteční `po_z=None`, `po_do=None`, `zmeneno=0`, `zaloha=None`, seznam `aliasy_duplicitni` a počáteční flagy `z_aktivni`, `z_oblibena`, `do_oblibena`.

Marker vytvoří z neprůhledné šablony voláním `ZNACKA.format(do_id=do_id)`. Větev označená jako čekající deaktivace je pravdivá, pokud je zdroj aktivní **nebo** marker chybí v jeho poznámce. Může tedy následovat i u již neaktivního zdroje kvůli poznámce.

Pracovní odhad k přesunu je součet zdrojových počtů minus počet duplicitních aliasů. Pokud je nejvýše nula a zároveň nic nečeká na deaktivaci, vrátí návrh před zálohou a změnami. Totéž dělá vždy režim `nanecisto`. Nejde o důkaz úplné idempotence vůči libovolnému schématu a souběhu; jde o tuto konkrétní podmínku.

### Záloha a aktualizace

Připraví zálohu se značkou operace, oběma ID a oběma úplnými položkami. Pro každý FK přidá úplné řádky, jejichž odkaz míří na zdroj; klíčem je `tabulka.sloupec`. Cílové nezměněné referenční řádky tato smyčka zvlášť nekopíruje. Soubor zapisuje před vlastními aktualizacemi. Chyba zálohy je zastaví; režim `zaloha` po souboru vrátí výsledek bez vlastního commitu.

V ostré větvi pro každý FK nejprve zjistí dostupnost `updated_at`, potom aktualizuje zdrojovou hodnotu odkazu na cílovou a případně čas. U `meal_aliases.meal_id` vyloučí známé duplicitní aliasy přes podmínku nad jejich ID. Vlastní kód je nemaže ani touto větví nepřevazuje; nemá proto tvrdit, že všechny reference zdroje po operaci zmizí. Do čítače přidává `res.rowcount or 0` bez dalšího omezení.

Čeká-li deaktivace, nastaví zdroji `is_active=false` a `is_favorite=false`. Jestli marker v poznámce chybí, předřadí šablonu s markerem a UTC datem a zkrátí celou poznámku na 1000 znaků; tím může zkrátit starý text. Pokud marker už je přítomen, poznámku znovu nepředřazuje. Aktualizace zdrojové položky nastavuje `updated_at=now()` přímo. V této větvi zvýší pracovní čítač o jedna bez kontroly `rowcount` této poslední aktualizace.

Oblíbenost cíle nepřenáší a vlastní nutriční pole nepřepočítává. Reset oblíbenosti zdroje patří jen větvi čekající deaktivace; nejde o univerzální úklid všech neaktivních položek. Transakční a triggerové účinky skutečné DB nebyly ověřeny.

### Commit, chyby a následné počty

Čeká jednou na `session.commit()`. Teprve pak uloží pracovní čítač do výsledku a znovu dotazuje odkazy zdroje a cíle. Chyba těchto následných dotazů může nastat po již dokončeném commitu; neznamená, že se předchozí změny neprovedly.

Vlastní funkce nemá handler, savepoint po jednotlivých přesunech, retry, explicitní rollback, automatickou obnovu zálohy ani explicitní zamykací dotaz. Neslibuje tím absenci databázových zámků; izolace a cleanup jsou věcí nepřečteného session a backendu. Kontroly počátečního stavu samy nedokládají chování při souběžné změně. Záložní soubor zůstává samostatným účinkem i při pozdějším selhání. Volá ji `_run`.

<a id="symbol-d485ada23c3660f9"></a>

## `_vypis`

**Umístění / identita:** řádky 187–207, `SYMBOL-d485ada23c3660f9`. Rozhraní: `_vypis(v: dict) -> None`.

Tiskne vstupní ID, počáteční aktivitu a oblíbenost, předchozí počty zdroje i cíle, informaci o duplicitních aliasech a případnou cestu zálohy. Je-li `po_z is not None`, tiskne následné počty a pracovní `zmeneno`; prázdný slovník se od `None` liší. Jinak výpis větví podle režimu. Čítač není zárukou počtu unikátních změněných řádků ani reálného úplného sloučení.

Neprovádí vlastní redakci nebo I/O mimo konzoli, DB nemění. Chyby klíčů, formátování a stdout propagují. `_run` jej volá po návratu `proved`, takže může selhat i po commitu a následných dotazech. Skutečné výpisy se v této práci nevytvářely a nečetly.

<a id="symbol-ba816c4ec9f2060a"></a>

## `_run`

**Umístění / identita:** řádky 210–215, `SYMBOL-ba816c4ec9f2060a`. Rozhraní: `async _run(rezim: str, z_id: int, do_id: int, zaloha_dir: str, vynutit: bool) -> None`.

Uvnitř funkce importuje `AsyncSessionLocal`, otevře jediný asynchronní kontext, čeká na `proved` a jeho výsledek předá `_vypis` ještě uvnitř stejné session. Nepřidává vlastní commit, retry nebo handler. Chyby importu, session, operace i výpisu propagují; skutečný cleanup a rollback závisí na nepřečtené implementaci.

<a id="symbol-e827f414e6967fe8"></a>

## `main`

**Umístění / identita:** řádky 218–228, `SYMBOL-e827f414e6967fe8`. Rozhraní: `main() -> None`, procesní argumenty přes `argparse`.

Popis parseru bere z první řádky docstringu přes oddělovač nového řádku; její obsah zůstává skrytý. `--z` a `--do` převádí na `int`, přičemž `--do` používá `dest="do_id"`. Hodnoty zdrojových defaultů ID nejsou uvedeny. `--zaloha`, `--ostre` a `--vynutit` používají `store_true`, `--zaloha-dir` předává cestu s neprůhledným defaultem.

Při současné volbě má `--ostre` přednost před `--zaloha`; jinak se vybere záloha nebo `nanecisto`. Parametry předá do `asyncio.run(_run(...))` v deklarovaném pořadí. Vlastní kontrola kladných ID nebo povoleného kořene adresáře tu není. Parserové chyby a nápovědu deleguje `argparse`, další chyby nemají vlastní záchyt. Dokumentace žádný příkaz ke spuštění nepředkládá.

## Ruční očekávání — NOT_EXECUTED

Vynucený název stále musí projít ostatními branami. Duplicitní alias může zůstat odkazem na zdroj, protože je z vlastního přesunu vyloučen. Chybějící marker může vyvolat změnu poznámky i u neaktivního zdroje; existující marker sám nezaručuje vyčištění oblíbenosti. Chyba výpisu či počítání po commitu není důkaz neprovedeného zápisu. Tyto větve nebyly vykonány nad skutečnými potravinami, DB nebo zálohami.

Celosouborový fyzický hash odpovídá historickému descriptoru. To samo neobnovuje per-ID rawcapture, staré signatury, AST, source_doc nebo runtime výsledky. Existující identity se zachovávají bez nového aliasu, SEM nebo automatického C1 zápočtu.


## Souvislosti

[Přehled referencí](../README.md) · [Katalogové služby](../backend/katalog-sluzby.md) · [Údržba slitého katalogu](udrzba-sliteho-katalogu.md).
