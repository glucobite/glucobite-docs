# Oprava staré připravenosti v poli skóre spánku Oura

[Reference](../README.md) · [Oura provider a autorizace](../backend/oura-provider-auth.md) · [Řízení synchronizace Oura](../backend/oura-sber.md)

**Vlastník oblasti:** vývoj / servisní opravy datových polí Oura.

**Stav ověření:** zdrojový výklad k 6. listopadu 2026; příklady `NOT_EXECUTED`.

Skript `backend/scripts/oprava_oura_skore_spanku.py` vybírá kandidáty, u nichž importovaná heuristika považuje uložené skóre za starou připravenost. Pro každého vybraného uživatele zkouší získat denní skóre spánku. Sestaví plán, případně jeho podklady zálohuje a v zápisovém režimu přesune původní skóre do `score_legacy_readiness` a nastaví `score` podle plánu. Neověřuje klinický význam skóre ani skutečný původ každého uloženého čísla.

Přečten je celý současný soubor o 224 řádcích, SHA-256 `f0bf14e18ade59faf2ed0db58f6931c1b176da8b1ee4a1b0cbcef6fc4e1e96b3`: sedm vlastních funkcí a modulový kontext. Skript ani jeho importy nebyly spuštěny. Nebyl čten účet, token, soukromá konfigurace, databáze, zdravotní hodnota, odpověď poskytovatele nebo záloha.

## Režimy a hranice účinků

| Volba | Režim | Vlastní tok při neprázdném plánu |
|---|---|---|
| Bez příznaků | `nanecisto` | Výběr kandidátů a ověření přes výchozí nebo předaný fetch; návrat plánu bez vlastní zálohy, UPDATE a commitu. |
| `--zaloha` | `zaloha` | Stejné ověření, potom uložení JSON podkladů; bez vlastního UPDATE a commitu. |
| `--ostre` | `ostre` | Ověření, záloha, jednotlivé podmíněné UPDATE a společný commit. |
| Oba příznaky | `ostre` | Zápisový příznak má přednost; parser je nezakazuje jako vzájemně výlučné. |

**Náhled není čistě místní operace.** Při kandidátech výchozí fetch volá službu platného tokenu a může kontaktovat vzdálené rozhraní. Přesné účinky získání či obnovy tokenu nebyly v importované implementaci čteny. Přeskočení vlastního UPDATE proto samo nezaručuje, že ostatní volané služby nic nezmění. Zde nic z toho neproběhlo.

`--zaloha-dir` předává textovou cestu; konkrétní pevný default je neprůhledný. Vlastní CLI nemá filtr uživatele, datumové okno, offline režim ani další potvrzovací krok. Tato reference nedoporučuje spustit opravu nad skutečnými daty.

## Dva odlišné výsledky ověřování

| Stav | Význam ve vlastním skriptu |
|---|---|
| Uživatel `nelze_overit` | Fetch vyvolal zachycenou výjimku nebo vrátil pravdivý příznak chyby. Pro tohoto uživatele nevzniknou žádné plánované změny, ani když s chybou přišla částečná mapa skóre. Další uživatel může pokračovat. |
| Den `nezname` | Fetch uživatele nemá chybu, ale pro konkrétní datum v mapě není hodnota nebo je `None`. Plán přesto vznikne; v režimu `ostre` předává jako nové skóre SQL `NULL`. |
| Den `shoda` | Vrácená hodnota se rovná původnímu skóre. Plán se nepřeskakuje: zápis stále může nastavit záložní sloupec a ponechat stejné skóre. |
| Den `prepsat` | Vrácená hodnota není `None` a nerovná se původnímu skóre. Je to softwarové porovnání, nikoli klinický závěr. |

Nulové skóre není `None`. Plán ani textový souhrn nejsou důkazem, že všechny plánované řádky byly skutečně změněny.

<a id="symbol-3a8daf9c202fd475"></a>
## Uložení zálohy: `_zapis_zalohu`

**Identita:** `SYMBOL-3a8daf9c202fd475`. Současné i původně uložené umístění: řádky 60–67. `zaloha_dir` nemá anotaci, `obsah` má anotaci `dict`, deklarovaný návrat je `str`.

Nepravdivou hodnotu adresáře nahradí výchozí konstantou. Vytvoří adresář včetně rodičů s povoleným existujícím adresářem. Název JSON souboru používá pevné označení skriptu a časové razítko z UTC, včetně mikrosekund a označení `Z`. Konkrétní provozní cesta se zde neopisuje.

Serializuje JSON s `ensure_ascii=False`, `indent=1`, `default=str` a kódováním UTF-8. Vrací text cesty. Převod nestandardních hodnot na text není obecná typově vratná záloha a soubor není automatickým obnovovacím postupem.

**Chyby a účinky:** `Path`, vytváření adresáře, serializace a zápis mohou selhat bez vlastního catch. Může zůstat adresář nebo částečný soubor. Není zde dočasný soubor, výlučné vytvoření, atomická výměna, zpětné načtení nebo restore. Volá ji `proved` po plánování pro neprázdné režimy zálohy a zápisu.

<a id="symbol-825cfecbb42ba63e"></a>
## Výchozí ověření u poskytovatele: `_fetch_oura_daily_sleep`

**Identita:** `SYMBOL-825cfecbb42ba63e`. Umístění: řádky 70–95. `session` není anotována, `user_id` má anotaci `int`, `od` a `do` anotaci `date`; návrat není anotován. Podle vlastního těla vrací dvojici mapy přijatých denních hodnot a příznaku chyby.

Uvnitř importuje HTTP klienta a helpery `get_valid_token`, `_fetch_all_pages` a `_safe_int`. Načte token. Při nepravdivém tokenu vrátí prázdnou mapu a softwarový příznak `no_token`, aniž vytvoří HTTP klienta. Chyba samotného získání tokenu zde vlastní catch nemá.

Při tokenu sestaví autorizační rozhraní a parametry `start_date` z `od` a `end_date` z `do` posunutého o jeden den. Používá jejich ISO zápis a klienta s timeoutem 30 sekund. Do importovaného stránkovacího helperu předá identifikátor prostředku `daily_sleep`. Přesná URL, stránkování, význam koncové hranice API a chybový protokol helperu nebyly v jeho implementaci nově čteny.

Z každé vrácené položky získá `day` a výsledek importovaného `_safe_int` pro `score`. Přeskočí chybějící či nepravdivý den, `None` výsledek skóre nebo hodnotu mimo softwarový rozsah 0–100. Tato podmínka je formátovým filtrem zdroje, nikoli klinickým ověřením nebo doporučením. Samotný převod v `_safe_int` zde nebyl nově posouzen.

Datum převádí přes `date.fromisoformat`; `ValueError` přeskočí. Jiné chyby typu nebo tvaru položky se lokálně nechytají. Pozdější přijatá položka téhož data přepíše v mapě dřívější. Vlastní helper navíc nefiltruje vrácené datum podle požadovaného intervalu. Nakonec vrátí mapu spolu s `err`, i kdyby byly přítomny dílčí hodnoty a současně chyba.

**Účinky a chyby:** Výchozí fetch může přistupovat ke službě autorizace a k síti v každém režimu. Kontext HTTP klienta je hranicí jeho úklidu, implementace klienta a služeb však není součástí tohoto čtení. Chyby mimo samotný převod data postupují volajícímu. V `proved` existuje níže popsaný omezený catch kolem volání fetch; samotný helper takové obecné zachycení nemá.

<a id="symbol-4585912e8b2b4b20"></a>
## Výběr kandidátů: `_kandidati`

**Identita:** `SYMBOL-4585912e8b2b4b20`. Umístění: řádky 98–109. `session` není anotována; jde o asynchronní funkci s deklarovaným návratem `list`.

Vybere `OuraDailySleep` s podmínkami `score IS NOT NULL` a `score_legacy_readiness IS NULL`, seřadí podle uživatele a data a nastaví ORM volbu `populate_existing=True`. Získá všechny skalární výsledky a ponechá pouze ty, pro které je pravdivý výsledek importovaného `_is_legacy_readiness_score`.

Tento helper byl v existující provider referenci popsán samostatně. Zde se jeho současná implementace ani správnost heuristiky nově nepotvrzují. Jeho použití není důkazem skutečného historického původu čísla v každém řádku. Výběrová podmínka současně nezakazuje nulové skóre; SQL `NULL` a nula jsou odlišné.

**Chyby a účinky:** Výběr, načtení výsledků i heuristika mohou selhat bez vlastního catch. Není zde limit ani zápis. ORM volba sama neprokazuje jednotný snapshot proti pozdějším změnám. Model, relace a její autoflush nebyly čteny. Volá ji `proved` před seskupením podle uživatele.

<a id="symbol-b3ffec20a03cb7f8"></a>
## Plán, záloha a podmíněný zápis: `proved`

**Identita:** `SYMBOL-b3ffec20a03cb7f8`. Umístění: řádky 112–173. `session` není anotována. Klíčový parametr `rezim` má anotaci `str` a default `nanecisto`, neanotovaný `zaloha_dir` má default `None`, `fetch` má anotaci `Optional[Fetch]` a default `None`. Deklarovaný návrat je `dict`; funkce je asynchronní.

Typový alias `Fetch` je `Callable[[object, int, date, date], Awaitable[tuple[dict, Optional[str]]]]`. Popisuje požadované rozhraní, není runtime validátorem nebo další funkcí. Nepravdivý `fetch` se nahrazuje výchozím helperem; přímý volající může předat jiný fetch, CLI takový parametr nemá.

### Plánování

Neznámý režim vyvolá `ValueError` před výběrem. Po načtení kandidátů vytvoří slovník `rezim`, `kandidatu`, `zmeneno`, `zmeny`, `nelze_overit` a `zaloha`. Počáteční počet změn je nula, seznamy jsou prázdné a cesta zálohy je `None`. Bez kandidátů se vrátí před jakýmkoli fetch nebo zálohou.

Kandidáty seskupí podle uživatele. Pro každou skupinu sekvenčně určí nejnižší a nejvyšší datum a předá je fetch. Catch `Exception` zahrnuje čekání na fetch i rozbalení jeho dvojice; při výjimce použije jen jméno typu chyby. Pravdivý `err` zapíše do seznamu neověřených uživatelů spolu s počtem jejich dnů a skupinu přeskočí. Automatické opakování zde není.

Pro úspěšně ověřenou skupinu hledá hodnotu pro každé datum přes `skore.get`. Vytvoří stav `nezname`, `shoda` nebo `prepsat` a plán obsahující `user_id`, `id`, `date`, `stara`, `nova` a `stav`. Výjimky při určování datumového rozsahu, práci s řádky či `.get` jsou mimo zmíněný catch. Importované modelové typy se tu dodatečně nevalidují. Pro hodnoty z vlastního injektovaného fetch se neopakuje formátový filtr výchozího helperu.

`nanecisto` nebo prázdný seznam plánovaných změn se vrátí bez vlastní zálohy, UPDATE a commitu. To platí i pro zápisový režim, pokud všechny skupiny skončily jako neověřené. Ověření jednotlivých uživatelů je oddělené: chyba jedné skupiny nebrání naplánování jiných, ale chyba mimo lokální fetch catch může zastavit celý tok.

### Obsah zálohy

Pro neprázdný plán v režimu zálohy nebo zápisu znovu načte vybraná ID z `oura_daily_sleep`. Uloží označení skriptu a pět polí každého načteného řádku: `id`, `user_id`, datum jako ISO text, `score` a `readiness_score` získané z `raw_json.readiness.score`.

Není to kopie celého řádku ani celého `raw_json`; záloha neobsahuje všechny související sloupce nebo schéma. Výsledek opětovného čtení může být už jiný než plánovací podklady a počet řádků se zvlášť neporovnává s plánem. Uložení JSON je nutnou podmínkou dalšího vlastního UPDATE, ale není atomicky propojeno s DB a neprokazuje obnovitelnost. `zaloha` po uložení souboru vrací výsledek bez vlastního DML.

### Zápis a souběh

`ostre` projde každý plánovaný řádek, včetně `shoda` a `nezname`. Podmíněný UPDATE vyžaduje stejné `id`, původní `score` rovné plánovanému `stara` a `score_legacy_readiness IS NULL`. Nastaví `score_legacy_readiness` na dosavadní `score` a `score` na předané `nova`.

Při `nezname` tedy skutečně předává SQL `NULL`, nikoli přeskočení řádku. Při `shoda` může zapsat původní hodnotu do záložního sloupce a stejné skóre zpět. Guard zachytí některé souběžné změny skóre nebo záložního sloupce, ale znovu neověřuje uživatele, datum, raw podklady nebo výsledek heuristiky. Změna, která podmínce nevyhoví, může dát nulový počet bez vyřazení z vytištěného plánu.

Sčítá `rowcount or 0`; `None` a nula dávají nulový příspěvek, jiné pravdivé výsledky včetně případného záporného driverového počtu se neopravují. Po celé smyčce jednou čeká na commit, i kdyby jednotlivé UPDATE nezasáhly žádný řádek. Změnový plán a jeho souhrn nejsou počet potvrzených změn.

**Chyby a částečné účinky:** Vlastní catch kolem zálohy, UPDATE nebo commitu není. Při chybě může zůstat záloha a část již provedených příkazů v transakci; modul nemá vlastní rollback ani restore. Přesný výsledek při chybě a chování uzavření session závisí na nepřečtené implementaci. Pozdější chyba tisku nemůže být vydávána za automatické vrácení již úspěšného commitu. Funkci volá `_run`.

<a id="symbol-f0c336c3ecf7f02b"></a>
## Výpis plánu a výsledku: `_vypis`

**Identita:** `SYMBOL-f0c336c3ecf7f02b`. Umístění: řádky 183–203. `v` má anotaci `dict`, deklarovaný návrat je `None`; funkce je synchronní.

Vypíše počet kandidátů, každou plánovanou starou a novou hodnotu, datum, uživatele a popisek stavu. `None` zobrazí jako `NULL`. Potom vypíše neověřené uživatele a chyby, souhrn podle plánovaných stavů, případnou cestu zálohy a v režimu `ostre` počet zasažených řádků.

Popisek `shoda` mluví o pouhém označení zálohou, ale neznamená přeskočení UPDATE záložního sloupce. Popisek `nezname` není totéž co neověřený uživatel. Věta vybízející k opakování je pouze tisk, ne automatický retry nebo ověřený provozní postup.

V nezápisových režimech s plánem tiskne „Nic nezapsáno“ a odkaz na `--ostre`; v režimu zálohy již přitom mohl vzniknout soubor. Chybějící klíč, neznámý stav, formátovací nebo tisková chyba nejsou zachyceny. Výpis může být částečný a může selhat až po úspěšném commitu. Skutečný výpis obsahující osobní či zdravotní údaje nebyl čten.

<a id="symbol-2322df69154c3bb8"></a>
## Relace a delegace: `_run`

**Identita:** `SYMBOL-2322df69154c3bb8`. Umístění: řádky 206–210. `rezim` a `zaloha_dir` mají anotaci `str`, deklarovaný návrat je `None`; funkce je asynchronní.

Uvnitř importuje `AsyncSessionLocal`, otevře jeden asynchronní kontext, předá session do `proved` a výsledek vypíše. Nepřidává vlastní retry, rollback nebo další commit. Kontext je hranicí úklidu, ale implementace relace nebyla čtena ani spuštěna. Výjimka z `proved` zabrání výpisu; chyba výpisu může následovat po zápisu.

<a id="symbol-dc63c3000fb64c3e"></a>
## Parser a vstupní bod: `main`

**Identita:** `SYMBOL-dc63c3000fb64c3e`. Umístění: řádky 213–220. Nemá formální argumenty a deklaruje návrat `None`; vstup přebírá přes `argparse`.

Popis je odvozen z první řádky modulového docstringu, který nebyl použit jako důkaz chování. Definuje dva nezávislé příznaky `store_true` a cestu zálohy. Přednost má `--ostre`, potom `--zaloha`, jinak `nanecisto`. Výsledek předá do `_run` přes `asyncio.run`. Nápovědu a neplatné argumenty řeší parser svým ukončením; další chyby se vlastním mapováním kódů neošetřují. CLI nebyla spuštěna ani pro nápovědu.

<a id="local-pymodule-backend-scripts-oprava-oura-skore-spanku-py"></a>
## Modulová data, importy a důkazní meze

Původní klíč `LOCAL:PYMODULE:backend/scripts/oprava_oura_skore_spanku.py` je modulový kontext, nikoli nová kanonická identita nebo osmá funkce. `Fetch` a mapování tří popisků `_POPIS` jsou související typová a datová deklarace bez nového ID. Původních sedm funkcí zachovává identity a historické umístění oddělené od současného čtení.

Přímé `main` je pod `__main__` na řádcích 223–224. Model `OuraDailySleep`, SQLAlchemy a standardní knihovny se importují mimo tuto podmínku; autorizace, síťové a synchronizační helpery se importují uvnitř funkcí. Z guardu nelze odvozovat bezúčinkovost všech importů. Jejich implementace ani skutečný provider nebyly v této práci nově ověřeny.

## Ruční hranice — `NOT_EXECUTED`

| Situace | Očekávání ze zdroje |
|---|---|
| Žádní kandidáti | Návrat před fetch a zálohou. |
| Chyba ověření jednoho uživatele | Celá jeho skupina bez plánu, další může pokračovat; nejde o případ chybějícího jednoho dne. |
| Úspěšný fetch bez konkrétního dne | Stav `nezname`, při zápisu nové skóre SQL `NULL`. |
| Stejné vrácené a původní skóre | `shoda` může stále nastavit záložní sloupec. |
| Náhled s kandidáty a dostupnou autorizací | Výchozí fetch může použít síť; vlastní UPDATE přeskočen. |
| Selhání po vytvoření zálohy | Soubor není automatický restore ani důkaz vrácení transakce. |
| Oba CLI příznaky | Volí se zápisový režim bez dalšího potvrzení. |

Všechny příklady jsou neprovedené. Žádná skutečná data, služba autorizace, HTTP, SQL, oprava, test ani klinický výpočet nebyly spuštěny. Zaznamenaný zdrojový kontrakt není potvrzením správnosti zdravotního skóre, bezpečnosti zásahu nebo skutečně opravené databáze.
