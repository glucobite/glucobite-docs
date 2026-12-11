# Reference verzí a kompatibility dohledu

[Reference](../README.md) · [Výklad verzí](../../technika/dohled-verze.md) · [Matice](matice-verzi.md)

53 karet: 16 produkčních funkcí a 37 dříve přijatých definic sedmi testových modulů. Nezávislý přezkum z 28. října se týká pouze čtyř produkčních karet přímo dotčených verzovými konstantami a maticí: backendového, widgetového a dashboardového verdiktu a společného `version_context`. Ostatní karty ani historická ověření testů se nepřepisují podle nového čísla. Přezkum z 28. října vycházel ze zdroje dohledu **1.17.8**; aktuální commitovaný zdroj je dohled **1.18.3** (revize `fef5eabe5`; matice od commitu `f838dd1ad` z 20. 11. 2026, dohled 1.18.3 změnil jen `DASHBOARD_VERSION`; předtím dohled 1.18.2 z `a7885a708`, 1.18.1 od `2de86dc6b` z 19. 11. 2026 a 1.18.0 od `0b98be502` ze 17. 11. 2026), doložený provoz byl od 18. listopadu 09:39 dohled **1.18.0** (revize `d47ce4be4`, mimo `docs/` shodná s `828e9871a`; od 19. listopadu 13:50 byl nasazen dohled **1.18.1** z revize `e1cd233a8`, od 20. listopadu 20:10 dohled **1.18.2** z revize `a7885a708` a od 23. listopadu 13:35 je nasazen dohled **1.18.3** z revize `fef5eabe5`; předtím 1.17.19 z `035b7b1a9` od 17. 11. 20:33, 1.17.18 od 16. 11. 20:11 a 1.17.17 od 12. 11. 07:32) ([evidence vydání](../../zmeny/vydani.md)). Polohy 16 produkčních karet odpovídají revizi `fef5eabe5`; vydání z 16. až 20. 11. 2026 vložila do matice před funkcemi celkem 221 řádků (19. 11. 2026 jich přibylo 40, commity `700456a50` a `f838dd1ad` dalších 62), těla funkcí jsou beze změny. Novější matricové testové moduly od `test_f9_matice_2026_10_23.py` po `test_run9_matice_2026_11_10.py` (dvanáct modulů, 65 definic) popisuje stránka [Testy matice verzí F9 až RUN9](testy-matice-verzi-f9-az-run9.md). Matice je deklarace, nikoli zkouška funkcí, instalace nebo prostředí.

## Modul `admin-dashboard/app/versions.py`

<a id="symbol-4e4edd2d7a794e9e"></a>
### `semver_core`

**ID:** `SYMBOL-4e4edd2d7a794e9e` · **Umístění:** `admin-dashboard/app/versions.py:4539` · **Konec definice:** 4414 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
semver_core(raw: Any) -> Optional[str]
```

**Účel:** Vybere text číselného jádra hlášené verze pro další vyhodnocení.

**Vstupy a jednotky:** raw: Any; běžnou platnou doménou je str. Hodnota může obsahovat okolní mezery, build za + a příponu za pomlčkou.

**Výsledek:** Vrací Optional[str]: zachycené jádro se zachovanými číslicemi a úvodními nulami, nebo None.

**Postup:** V try ověří isinstance(raw, str), odstraní okrajové mezery a použije _SEMVER_CORE.match. Vzor připouští jednu až tři části, každou s jednou až čtyřmi číslicemi, a volitelný zbytek po + nebo -. Vrací group(1); jádro nedoplňuje na tři části.

**Vedlejší účinky:** Nevykonává síť, I/O, import aplikace ani změnu tabulek. Pouze čte předem vytvořený regex.

**Chyby a meze:** Nejde o úplnou validaci standardu SemVer: projdou zkrácené části, úvodní nuly, Unicode číslice a i prázdná přípona po +. Netextový či neshodný údaj a zachycená Exception dávají None; neznámo není potvrzení kompatibility.

**Volající a souvislosti:** app_version_verdict, backend_version_verdict, widget_version_verdict a app_update_verdict; mimo modul také hlídač _apply_app_outdated pro text čísel.

**Čas a souběh:** Synchronní textové zpracování bez hodin, stárnutí hlášení nebo zámku. Build číslo se po výběru jádra již neporovnává.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-a73c61150865b768"></a>
### `_verdict`

**ID:** `SYMBOL-a73c61150865b768` · **Umístění:** `admin-dashboard/app/versions.py:4554` · **Konec definice:** 4429 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
_verdict(kind: str, verdict: str, note: str, *, reported: Optional[str]) -> dict
```

**Účel:** Sestaví jednotnou podobu verdiktu kompatibility pro šablony.

**Vstupy a jednotky:** kind: str, verdict: str a note: str; povinný keyword reported: Optional[str]. Typové anotace samy nevalidují předané hodnoty.

**Výsledek:** Nový dict se sedmi klíči kind, verdict, icon, label, css, note a reported. None v reported zůstává None.

**Postup:** Podle přesného klíče verdict přečte trojici z _VERDICT_STYLE a sestaví nový slovník. Ostatní argumenty přenese bez převodu.

**Vedlejší účinky:** Pouze vytvoří paměťový objekt. Samostatně neescapuje note, nevyhodnocuje zařízení a nic nezobrazuje ani neodesílá.

**Chyby a meze:** Chybí vlastní catch. Klíč mimo čtyři definované styly může vyvolat KeyError. Zelený styl je výsledek volajícího a ruční matice, nikoli zde provedený test.

**Volající a souvislosti:** Kompatibilitní funkce APK, backendu a widgetu, dashboard_version_verdict a obecná položka widgetu ve version_context.

**Čas a souběh:** Synchronní konstrukce bez hodin a bez sdílených zápisů. Stáří nebo čas přenosu musí posoudit jiná funkce.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-05c738ec42fd5962"></a>
### `app_version_verdict`

**ID:** `SYMBOL-05c738ec42fd5962` · **Umístění:** `admin-dashboard/app/versions.py:4569` · **Konec definice:** 4470 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
app_version_verdict(raw: Any) -> dict
```

**Účel:** Vyhledá deklarovanou kompatibilitu jedné nahlášené verze APK.

**Vstupy a jednotky:** raw: Any, obvykle p.app.version z provozního hlášení. Neprázdný str se uloží jako reported včetně okolních mezer.

**Výsledek:** Verdikt kind=app s ikonou, popiskem, CSS a poznámkou. Chybějící, nečitelný nebo nezapsaný údaj vrací unknown.

**Postup:** Nejprve rozliší nepřítomné hlášení, potom semver_core, potom přesný klíč APP_COMPATIBILITY. Nalezený řádek přenese přes _verdict. V matici dohledu 1.18.3 (revize `fef5eabe5`, stejně jako v dohledu 1.18.2 z `a7885a708`) má 1.48.1 ok, 1.48.0 ok s polem `prestava_fungovat` „nic“ a 1.47.0 až 1.32.0 older_ok. V matici dohledu 1.18.1 (od commitu `2de86dc6b`, 19. 11. 2026) má 1.48.0 ok a 1.47.0, 1.46.2 i 1.46.1 older_ok. Od commitu `0b98be502` (17. 11. 2026) je v repozitáři dohled 1.18.0, nasazený 18. 11. 2026 z revize `d47ce4be4`, ve kterém má 1.47.0 ok a 1.46.2 i 1.46.1 older_ok. Dřívější dohled 1.17.19 (od 17. 11. 2026 z `035b7b1a9`) měl 1.46.2 ok a 1.46.1 i 1.46.0 older_ok; předtím nasazený dohled 1.17.18 (`b1d536e58`, od 16. 11. 2026) měl 1.46.1 ok a 1.46.0 older_ok a dohled 1.17.17 (`d240ba394`, od 12. 11. 2026) 1.46.0 ok a 1.45.0 older_ok.

**Vedlejší účinky:** Čte místní statickou tabulku a vytváří slovník. Neinstaluje APK ani nesrovnává skutečnou dvojici telefon–server.

**Chyby a meze:** Nekontroluje věk hlášení, skutečný minimální backend ani obsah nainstalovaného APK. Hledání není číselné: například úvodní nuly mohou vytvořit chybějící klíč. Nemá obecný vnější catch pro poškozenou tabulku nebo neočekávané chování podtřídy vstupu.

**Volající a souvislosti:** Jinja global stejného jména registrovaný v main.py; tabulka a detail Pacienti jej volají odděleně od otázky Nová APK?.

**Čas a souběh:** Bez vlastního času či čtení telefonu. Hlášení může přijít později než instalace; konstanta CURRENT_APP_VERSION zde není náhradou chybějícího hlášení.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-c87d27fbec73f0e6"></a>
### `_semver_tuple`

**ID:** `SYMBOL-c87d27fbec73f0e6` · **Umístění:** `admin-dashboard/app/versions.py:4656` · **Konec definice:** 4524 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
_semver_tuple(core: str) -> tuple[int, ...]
```

**Účel:** Převede vybrané jádro na číselnou trojici pro porovnání pořadí.

**Vstupy a jednotky:** core: str; běžně výstup semver_core. Obsah se rozdělí tečkami a každá část se předá int.

**Výsledek:** tuple[int, ...] o prvních třech částech, při kratším vstupu doplněný nulami. Například 1.2 znamená (1, 2, 0).

**Postup:** Vytvoří seznam int, dokud má méně než tři položky přidává nuly a vrátí tuple(parts[:3]). Části za třetí při přímém delším vstupu zahodí.

**Vedlejší účinky:** Žádná síť, disk ani změna matice. Vytvoří jen vlastní seznam a tuple.

**Chyby a meze:** Přímý chybný text může vyvolat ValueError; pomocník nemá catch ani vlastní mez délky číslic. Normalizace pro pořadí neznamená, že vznikne stejně pojmenovaný klíč matice.

**Volající a souvislosti:** app_update_verdict, který normálně obě jádra nejprve prověří semver_core. Seznamový výraz je interní převod, nikoli zvláštní callback nebo další funkce.

**Čas a souběh:** Synchronní číselné pořadí bez hodin. Nehodnotí datum vydání a neporovnává build číslo ani prerelease význam přípony.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-ec5910d46a57a9dd"></a>
### `_update_verdict`

**ID:** `SYMBOL-ec5910d46a57a9dd` · **Umístění:** `admin-dashboard/app/versions.py:4664` · **Konec definice:** 4541 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
_update_verdict(verdict: str, note: str, *, reported: Optional[str], latest: Optional[str]) -> dict
```

**Účel:** Sestaví výsledek samostatné otázky, zda je potřeba novější APK.

**Vstupy a jednotky:** verdict: str, note: str a povinné keyword reported/latest: Optional[str]. Styly odpovídají _UPDATE_STYLE.

**Výsledek:** Nový dict s devíti klíči kind, verdict, icon, label, css, note, reported, latest a needs_update.

**Postup:** Vybere styl, nastaví kind=app_update a needs_update přesně na verdict == VERDICT_NEEDS_UPDATE. U current, older_fine i unknown je tento bool False.

**Vedlejší účinky:** Pouze paměťový slovník. Samotná konstrukce nevyvolává upozornění, aktualizaci ani blokaci alarmu.

**Chyby a meze:** Neznámý klíč stylu může vyvolat KeyError; vlastní catch není. False u unknown znamená, že tato funkce nerozhodla o potřebě aktualizace, nikoli potvrzení aktuálnosti.

**Volající a souvislosti:** app_update_verdict. Výsledné pole needs_update čte vnější hlídač, který unknown zpracuje zvlášť a nesmí jej považovat za zotavení.

**Čas a souběh:** Bez času, fronty, opakování nebo odesílání. Životní cyklus upozornění patří alerting.py.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-e9131e4be46249d6"></a>
### `app_update_verdict`

**ID:** `SYMBOL-e9131e4be46249d6` · **Umístění:** `admin-dashboard/app/versions.py:4681` · **Konec definice:** 4617 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
app_update_verdict(raw: Any, latest_raw: Any) -> dict
```

**Účel:** Rozhodne otázku Nová APK? z hlášené verze a cíle oznámeného backendem.

**Vstupy a jednotky:** raw a latest_raw: Any; zpravidla p.app.version a data.backend.latest_app_version z obálky /system. Cílem není místní CURRENT_APP_VERSION.

**Výsledek:** Výsledek _update_verdict: current, older_fine, needs_update nebo unknown, s oběma čísly a samostatným bool needs_update.

**Postup:** Nejprve parsuje nejnovější údaj; pak přítomnost a jádro hlášení telefonu. Číselné trojice porovná. Stejné či vyšší jádro vrací current před hledáním tabulky. Jen pro nižší číslo hledá APP_COMPATIBILITY: chybějící řádek unknown, ok znamená older_fine, jakýkoli jiný existující verdikt needs_update.

**Vedlejší účinky:** Čte tabulku a vytváří slovník. Nečte telefon, neprovádí instalaci, nestahuje soubor ani neposílá zprávu do HA.

**Chyby a meze:** Chybějící či nečitelný latest nemá náhradu a dává unknown. Neznámá vyšší verze může být current a současně mít kompatibilitu unknown. ValueError porovnání je zachycen jako is_older=False; obecný catch celého postupu chybí. Poznámka řádku není automatickou zkouškou funkcí.

**Volající a souvislosti:** Jinja global na stránce Pacienti a _apply_app_outdated v alerting.py. Oba používají stejný helper; hlídač u unknown nevloží klíč observed, u ostatních použije needs_update.

**Čas a souběh:** Čas posledního hlášení APK se v této funkci nekontroluje. Výsledek platí pro předané cílové číslo; backend s opožděným latest může dát current i telefonu, jehož jiný kompatibilitní verdikt je varovný.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-e04da69aef57cc34"></a>
### `latest_app_version_from_system`

**ID:** `SYMBOL-e04da69aef57cc34` · **Umístění:** `admin-dashboard/app/versions.py:4757` · **Konec definice:** 4652 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
latest_app_version_from_system(system_envelope: Any) -> Optional[str]
```

**Účel:** Vybere oznámenou nejnovější verzi APK ze systémové obálky.

**Vstupy a jednotky:** system_envelope: Any; očekávaná struktura je dict s data.backend.latest_app_version. Může nést souhrnný state nebo error_code.

**Výsledek:** Optional[str]: původní neprázdný text čísla, bez oříznutí návratové hodnoty a bez validace semveru; jinak None.

**Postup:** Odmítne ne-dict a pravdivý error_code. Zkontroluje dict data a backend a vrátí jen neprázdný str. Samotné state=stale nebo unknown nefiltruje, protože jde o souhrn platformy.

**Vedlejší účinky:** Žádné síťové čtení ani změna obálky. Předanou odpověď pouze prochází v paměti.

**Chyby a meze:** Vlastní Exception vrací None. Přítomný text může mít chybný číselný tvar, který posoudí až app_update_verdict. Ignorování state není obecnou zárukou čerstvosti všech jiných údajů obálky.

**Volající a souvislosti:** Pacienti prostřednictvím Jinja global a _apply_app_outdated před smyčkou. Nepoužívá místní CURRENT_APP_VERSION.

**Čas a souběh:** Nemá vlastní TTL nebo hodiny. Hodnotu nezahazuje jen kvůli zhoršenému stavu jiné části platformy.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-e93d4d6191ebe78e"></a>
### `app_update_url_set_from_system`

**ID:** `SYMBOL-e93d4d6191ebe78e` · **Umístění:** `admin-dashboard/app/versions.py:4792` · **Konec definice:** 4665 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
app_update_url_set_from_system(system_envelope: Any) -> Optional[bool]
```

**Účel:** Přečte, zda backend oznámil nastavenou adresu aktualizace.

**Vstupy a jednotky:** system_envelope: Any; očekává dict → data: dict → backend: dict → app_update_url_set.

**Výsledek:** Optional[bool]: pouze True, False nebo None. Čísla 0/1 ani řetězec true nejsou přijata jako bool.

**Postup:** Projde vnořenými slovníky a použije isinstance(flag, bool). Na rozdíl od latest getteru nekontroluje error_code ani souhrnný state.

**Vedlejší účinky:** Nevrací adresu, nic nestahuje a obálku nemění. Zjišťuje jen příznak pro slovní popis distribuce.

**Chyby a meze:** Chybějící struktura, jiný typ a zachycená Exception dávají None. True nepotvrzuje dostupnost odkazu, platný soubor, úspěšné stažení nebo instalaci. Přímé volání může vrátit bool i z obálky s error_code.

**Volající a souvislosti:** _apply_app_outdated jej volá až po úspěchu přísnějšího latest_app_version_from_system; v této cestě příznak mění pouze text zprávy o distribuci.

**Čas a souběh:** Bez vlastní kontroly času nebo sítě. None a False se v rozhodnutí textu hlídače mohou obě projevit ruční distribucí, jejich datový význam však zůstává odlišný.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-13d98c4ad8088824"></a>
### `backend_version_verdict`

**ID:** `SYMBOL-13d98c4ad8088824` · **Umístění:** `admin-dashboard/app/versions.py:4805` · **Konec definice:** 4698 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
backend_version_verdict(raw: Any) -> dict
```

**Účel:** Vyhledá deklarovaný verdikt jedné verze oznámené backendem.

**Vstupy a jednotky:** raw: Any, ve stránce Systém hodnota data.backend.version. Neprázdný str se zachová jako reported.

**Výsledek:** Verdikt kind=backend. Chybějící údaj nebo neznámé/nečitelné jádro znamenají unknown; známý řádek vrací jeho verdict a note.

**Postup:** Po kontrole přítomnosti zavolá semver_core a vyhledá přesný klíč BACKEND_COMPATIBILITY. Neporovnává číselnou hranici BACKEND_VERSION_EXPECTED. V dohledu 1.18.0 (od `0b98be502`, nasazen 18. 11. 2026 z `d47ce4be4`) přibyl řádek 1.56.0 s ok; matice dřívějšího dohledu 1.17.19 ho neměla. V dohledu 1.18.1 (od `2de86dc6b`, 19. 11. 2026) přibyl řádek 1.56.1 s ok; matice dohledu 1.18.0 ho neměla. Dohled 1.18.2 (`a7885a708`) má navíc řádky 1.56.3 a 1.56.2 s ok a dohled 1.18.3 (`fef5eabe5`; řádek přidal commit `f838dd1ad`) i řádek 1.56.4 s ok. Řádky 1.55.3 a 1.55.2 mají ok stejně jako 1.55.1, 1.55.0, 1.54.2 a 1.54.0; jejich poznámky se přesto liší.

**Vedlejší účinky:** Pouze čtení místní tabulky a vytvoření výsledku. Neprovádí healthcheck, migraci ani deploy.

**Chyby a meze:** Chybový text používá BACKEND_VERSION_EXPECTED (od `f838dd1ad` hodnota 1.56.4, v dohledu 1.18.2 z `a7885a708` hodnota 1.56.3, od `2de86dc6b` hodnota 1.56.1, od `0b98be502` hodnota 1.56.0, stejně v nasazeném dohledu 1.18.0; v dřívějším dohledu 1.17.19 hodnota 1.55.3) ve formulaci o starších buildech, ale tato konstanta není hranicí zavedení hlášení verze. Absence pole sama neurčuje příčinu. Poškozená tabulka nebo neočekávaný typ mimo běžnou smlouvu nemají obecný catch.

**Volající a souvislosti:** Jinja global backend_version_verdict ve stránce Systém. Aktuální poznámky jsou ruční deklarace kompatibility, nikoli nezávislé ověření všech popsaných služeb.

**Čas a souběh:** Neověřuje stáří údaje a neprokazuje, co běží v jiné instanci. Čas nasazení a verze databázové migrace mají samostatné doklady.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-f46cb531c22ac020"></a>
### `widget_version_verdict`

**ID:** `SYMBOL-f46cb531c22ac020` · **Umístění:** `admin-dashboard/app/versions.py:4838` · **Konec definice:** 4757 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
widget_version_verdict(raw: object = None, seen_at: object = None) -> dict
```

**Účel:** Vyhodnotí konkrétní hlášenou verzi widgetu s podmíněnou kontrolou stáří.

**Vstupy a jednotky:** raw: object=None a seen_at: object=None; běžně p.app.widget_version a p.app.widget_version_at. Čte WIDGET_REPORTS_VERSION, mez 48 hodin a WIDGET_COMPATIBILITY.

**Výsledek:** Verdikt kind=widget se známým stylem řádku nebo unknown. Při nečitelném jádru či vypnutém hlášení reported nastaví None.

**Postup:** Po globální bráně parsuje jádro, pak _hours_since. Jen známé stáří striktně větší než 48 h vrátí unknown. Jinak vyhledá přesný řádek; chybějící je unknown. Matice zná 1.31.0, 1.30.1 i 1.30.0 jako ok.

**Vedlejší účinky:** Nevykonává síť ani odečet hodinek a nezapisuje jejich stav. Vytvoří pouze verzový popis.

**Chyby a meze:** Chybějící/nečitelný čas se neodmítne stejně jako doloženě starý: může projít známý ok řádek. Také záporné stáří z budoucího času pokračuje. Neznámá vyšší verze stále nedokazuje poruchu widgetu. Obecný vnější catch navzdory komentáři chybí.

**Volající a souvislosti:** Jinja global v detailu Pacienti; řádek se skryje jen při has_garmin is sameas false. version_context pro Systém jej záměrně nevolá nad neexistujícím pacientem.

**Čas a souběh:** Přesně 48 h patří ještě do větve matice. Čas je odvozen od UTC hodin dohledu; nekontroluje monotónní čas ani nezávislé potvrzení fyzické instalace.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-5c9aa9f88cf9f65a"></a>
### `_hours_since`

**ID:** `SYMBOL-5c9aa9f88cf9f65a` · **Umístění:** `admin-dashboard/app/versions.py:4897` · **Konec definice:** 4775 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
_hours_since(seen_at: object) -> Optional[float]
```

**Účel:** Odvodí stáří ISO časového údaje v hodinách vůči UTC hodinám dohledu.

**Vstupy a jednotky:** seen_at: object; očekává neprázdný str s ISO časem. Nejde o datum prohlížeče ani časovou zónu pacienta.

**Výsledek:** Optional[float] v hodinách: rozdíl datetime.now(timezone.utc) − stamp dělený 3600, nebo None u chybějícího/nečitelného údaje.

**Postup:** Ověří str, ořízne mezery, nahradí Z za +00:00 a zavolá datetime.fromisoformat. Naivnímu času bez pásma přiřadí UTC. Rozdíl převede přes total_seconds().

**Vedlejší účinky:** Čte systémový čas procesu. Neprovádí I/O, synchronizaci hodin ani zápis.

**Chyby a meze:** ValueError parsování vrací None; zachycení neobklopuje celý postup. Budoucí čas dává záporné stáří bez ořezu na nulu. None znamená neznámé stáří, nikoli čerstvost.

**Volající a souvislosti:** widget_version_verdict. Ten porovnává každý známý výsledek (is not None), včetně nuly hodin; neznámé stáří je odlišný případ.

**Čas a souběh:** Při každém volání používá nynější UTC. Nemá injektovaný referenční čas, monotónní hodiny ani vlastní toleranci odchylky zařízení.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-0b247c0ab44f5232"></a>
### `dashboard_version_verdict`

**ID:** `SYMBOL-0b247c0ab44f5232` · **Umístění:** `admin-dashboard/app/versions.py:4915` · **Konec definice:** 4789 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
dashboard_version_verdict() -> dict
```

**Účel:** Vrátí označení vlastní načtené verze dohledu.

**Vstupy a jednotky:** Bez parametrů; čte místní konstantu DASHBOARD_VERSION (v revizi `fef5eabe5` 1.18.3, v `a7885a708` 1.18.2, od commitu `2de86dc6b` 1.18.1, předtím na HEAD `828e9871a` od commitu `0b98be502` 1.18.0; nasazený dohled je od 18. 11. 2026 1.18.0 z `d47ce4be4`, předtím 1.17.19 z `035b7b1a9`, 1.17.18 z `b1d536e58` a 1.17.17 z `d240ba394`) a pevnou poznámku.

**Výsledek:** Verdikt kind=dashboard, verdict=ok, reported = hodnota DASHBOARD_VERSION (v revizi `fef5eabe5` 1.18.3, v `a7885a708` 1.18.2, od `2de86dc6b` 1.18.1; předtím na HEAD `828e9871a` i v nasazeném dohledu 1.18.0; v dřívějším dohledu 1.17.19 hodnota 1.17.19).

**Postup:** Zavolá _verdict s pevnými hodnotami. Žádné porovnání s očekávanou vzdálenou instancí neprovádí.

**Vedlejší účinky:** Pouze paměťový výsledek. Neprovádí HTTP, inventuru kontejnerů nebo nový test proti changelogu.

**Chyby a meze:** Ok označuje vlastní konstantu načteného kódu, nikoli důkaz nasazení tohoto snapshotu při dokumentování. Odkazovaný test je historická/zdrojová závislost, ne zde znovu vykonaný výsledek.

**Volající a souvislosti:** version_context, který výsledek předává do zdrojového kontextu šablon Systém a Pacienti.

**Čas a souběh:** Bez hodin. Datum a přesná identita skutečného nasazení jsou samostatná vrstva společné matice vydání.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-ec565f0411e471f2"></a>
### `_note_str`

**ID:** `SYMBOL-ec565f0411e471f2` · **Umístění:** `admin-dashboard/app/versions.py:4973` · **Konec definice:** 4845 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
_note_str(note: Any) -> str
```

**Účel:** Připraví text pro jednoduché formátování poznámky.

**Vstupy a jednotky:** note: Any; může být str, None nebo jiný objekt s převodem na text.

**Výsledek:** str podle anotace: původní řetězec, prázdný řetězec pro None nebo str(note). Podtřída str může zůstat zachována.

**Postup:** Nejprve vrací isinstance(note, str) beze změny, pak None převádí na prázdno, jinak zkusí str(note); Exception této poslední konverze pohltí.

**Vedlejší účinky:** Běžná statická poznámka nemá I/O. U obecného objektu může str vyvolat jeho vlastní __str__; helper tento cizí kód sám neomezuje.

**Chyby a meze:** Neprovádí escaping, normalizaci ani odstranění označení důvěry. Markup jako podtyp str je zachován; tento helper tedy nelze nazývat sanitizací všech Python objektů.

**Volající a souvislosti:** note_html a note_plain v hlavní větvi i jejich záložním návratu.

**Čas a souběh:** Bez hodin, cache nebo zámku. Chyba převodu vede k prázdnému textu, nikoli k zaznamenané chybové události.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-a8c2ebb59f107463"></a>
### `note_html`

**ID:** `SYMBOL-a8c2ebb59f107463` · **Umístění:** `admin-dashboard/app/versions.py:4985` · **Konec definice:** 4864 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
note_html(note: Any) -> Markup
```

**Účel:** Připraví viditelnou poznámku s omezeným zvýrazněním pro HTML šablonu.

**Vstupy a jednotky:** note: Any; běžná doména je statický obyčejný str z matice. Používá _note_str, MarkupSafe.escape a dva uložené regexy.

**Výsledek:** Markup určený pro obsah elementu: běžný text s vloženými code class=note-code a strong. Není určen do title atributu.

**Postup:** Nejprve _note_str, pak escape a převod na str; následně nahradí páry backticků za code a páry ** za strong. Pořadí je kód před tučným textem, poté Markup(safe).

**Vedlejší účinky:** Vytváří nový řetězec; nic nevykresluje v prohlížeči, nevolá renderer a nemění statickou tabulku.

**Chyby a meze:** Exception hlavní větve vede k Markup(escape(_note_str(note))); tento záložní výraz nemá další catch. U obyčejného str se HTML escapuje, již důvěryhodný Markup však závislost znovu neescapuje. Nejde o univerzální sanitizer ani úplný Markdown parser; nepárové značky zůstávají.

**Volající a souvislosti:** Jinja filtr registrovaný v main.py. Makra version_verdict a version_line jej používají pro viditelný obsah poznámek.

**Čas a souběh:** Synchronní formátování bez času a síťového požadavku. Změna řádku matice se projeví podle kódu načteného procesem, nikoli automatickým načtením souboru zde.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-278f46fc93c18bc1"></a>
### `note_plain`

**ID:** `SYMBOL-278f46fc93c18bc1` · **Umístění:** `admin-dashboard/app/versions.py:5004` · **Konec definice:** 4881 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
note_plain(note: Any) -> str
```

**Účel:** Odstraní dvě podporované párové značky pro prostý text a atributy.

**Vstupy a jednotky:** note: Any z poznámky verdiktu. Nejprve jej zpracuje _note_str.

**Výsledek:** Běžně str bez párových backticků a dvojitých hvězdiček; jejich obsah se ponechá.

**Postup:** Nejprve _NOTE_CODE.sub s pouhou zachycenou skupinou, potom _NOTE_BOLD.sub. Při Exception vrátí _note_str(note).

**Vedlejší účinky:** Jen paměťový text. Neprovádí escaping HTML, neodesílá zprávu a nemění původní poznámku.

**Chyby a meze:** Není odstraňovačem HTML ani celého Markdownu. Nepárové značky zůstanou. Escaping v title zajišťuje vnější Jinja autoescape pro html/xml, nikoli tato funkce sama; při záložním návratu se může zachovat podtyp původního str.

**Volající a souvislosti:** Jinja filtr používaný version_verdict v title. Viditelná poznámka stejného verdiktu používá jiný filtr note_html.

**Čas a souběh:** Synchronní převod bez hodin, cache a zámku. Neprokazuje, jak konkrétní prohlížeč výsledný title zobrazil.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.

<a id="symbol-b457832d7ca8b984"></a>
### `version_context`

**ID:** `SYMBOL-b457832d7ca8b984` · **Umístění:** `admin-dashboard/app/versions.py:5021` · **Konec definice:** 4897 · **Stav:** zdrojově přezkoumáno, nový běh neproveden

```python
version_context() -> dict
```

**Účel:** Připraví obecný kontext verzí pro šablony dohledu.

**Vstupy a jednotky:** Bez parametrů; čte tři aktuální konstanty, CURRENT_WIDGET_VERSION=1.31.0 a pevnou systémovou poznámku widgetu.

**Výsledek:** Nový dict se šesti klíči dashboard_version, dashboard, backend_version_expected, current_app_version, current_widget_version a widget.

**Postup:** Přidá vlastní dashboard_version_verdict a pro widget vytvoří obecný unknown s WIDGET_SYSTEM_NOTE a reported=None. Nevolá widget_version_verdict bez konkrétního hlášení.

**Vedlejší účinky:** Pouze paměťový objekt, žádné skutečné pacientské údaje, síť, načítání prostředí nebo údaje z hodinek.

**Chyby a meze:** Kontext není živou sondou backendu a nemůže určit aktuální widget konkrétního člověka. CURRENT_APP_VERSION zde nenahrazuje latest z /system pro aktualizační sloupec. Přítomnost konstant není dokladem buildu či instalace.

**Volající a souvislosti:** main.py jej předává do render_section pro Systém a Pacienti jako sources.versions; šablony doplňují skutečně oznámená čísla z oddělených obálek.

**Čas a souběh:** Bez hodin nebo expirace. Aktualizace zdrojového souboru sama nevymění již načtený kód jiné běžící instance.

**Návaznosti:** [Pravidla a příklady](../../technika/dohled-verze.md), [145 současných řádků matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md), [Systém](../../dohled/system.md) a [doklady vydání](../../zmeny/vydani.md). Původní ID a historické důkazy jsou zachované.


## Modul `admin-dashboard/tests/test_u7_matice_2026_10_15.py`

<a id="symbol-b8dd2f060fb1edf8"></a>
### `_verze`

**ID:** `SYMBOL-b8dd2f060fb1edf8` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:25`

```python
_verze(t: str) -> tuple[int, ...]
```

Převede jednoduché číslo verze na tuple celých čísel pro testovou dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí text tečkou a provede int každé části. Neodstraňuje suffix, nedoplňuje nuly a není produkční semver parser. Nečíselný vstup vyvolá ValueError; používají jen místní deklarativní testy. Bez I/O.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-de7d881707fd475e"></a>
### `test_apk_1_29_2_je_aktualni_2026_10_15`

**ID:** `SYMBOL-de7d881707fd475e` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:29`

```python
test_apk_1_29_2_je_aktualni_2026_10_15()
```

Hlídá zachování deklarací U 7 po novějších vydáních.

**Vstupy, výsledek, účinky a meze:** Vyžaduje CURRENT_APP_VERSION nejméně 1.29.2, řádek 1.29.2 s ok, older_ok nebo known_issue a neprázdným prestava_fungovat. Note musí mít minimální backend, větev 1.39.0, U 7 a opravy skenu/zásob. Porovnání APK vůči stejné 1.29.2 nemá needs_update. Název testu neznamená, že je 1.29.2 stále nejnovější. Původní asserty vykonány; nejde o skutečný sken. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a0e3d79a5774064b"></a>
### `test_apk_1_29_1_starsi_vydani_rika_co_chybi_2026_10_15`

**ID:** `SYMBOL-a0e3d79a5774064b` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:46`

```python
test_apk_1_29_1_starsi_vydani_rika_co_chybi_2026_10_15()
```

Kontroluje, že matice vysvětluje omezení předchozí APK po U 7.

**Vstupy, výsledek, účinky a meze:** Čte řádek 1.29.1, očekává older_ok nebo known_issue a konkrétní texty k přetížení výrobkové databáze a PA-4, nikoli prestava_fungovat=nic. Poznámka musí doporučit 1.29.2 a zachovat popis U 6-F 2. app_update_verdict1.29.1+40 vůči 1.29.2 musí být needs_update. Neprovádí skutečný scan ani změnu zásob, jen udržuje deklaraci a výsledek verzové funkce. Spuštěno v izolaci, neúspěch by byl AssertionError. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1776e0a5c412bef6"></a>
### `test_apk_starsi_doporuceni_1_29_2_2026_10_15`

**ID:** `SYMBOL-1776e0a5c412bef6` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:59`

```python
test_apk_starsi_doporuceni_1_29_2_2026_10_15()
```

Ověří doporučení nové verze v devíti starších řádcích APK.

**Vstupy, výsledek, účinky a meze:** Pro 1.29.0,1.28.0,1.27.0,1.26.0,1.25.1,1.25.0,1.24.0,1.23.1,1.23.0 požaduje older_ok nebo known_issue a zvýrazněnou 1.29.2 v note. Funkce bez vstupů a zápisů, neověřuje celou historickou kompatibilitu všech těchto APK. Prošla původními asserty; v kanonickém výsledku je započtená jako jedna dokončená testová funkce. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ef3049f51930fa7e"></a>
### `test_backend_1_39_0_u7_2026_10_15`

**ID:** `SYMBOL-ef3049f51930fa7e` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:67`

```python
test_backend_1_39_0_u7_2026_10_15()
```

Hlídá backendový řádek U 7 včetně dodatečné migrace 0103.

**Vstupy, výsledek, účinky a meze:** Vyžaduje BACKEND_VERSION_EXPECTED nejméně 1.39.0, řádek 1.39.0 s ok a zachování deklarace migrace 0103, nullable mezí Modelu A, obou provozních oprav, cache a tehdejších verzí. Předchozí 1.38.1 má zůstat ok. Funkce bez parametrů, při nesouladu AssertionError; původní test vykonán, bez skutečné migrace, HTTP či cache.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3f4ec39e003d7ef0"></a>
### `test_dohled_1_16_0_2026_10_15`

**ID:** `SYMBOL-3f4ec39e003d7ef0` · **Umístění:** `admin-dashboard/tests/test_u7_matice_2026_10_15.py:81`

```python
test_dohled_1_16_0_2026_10_15()
```

Ověří, že deklarovaná verze dohledu není starší než U 7.

**Vstupy, výsledek, účinky a meze:** Jediný assert porovná tuple DASHBOARD_VERSION >= (1,16,0). Nepožaduje přesnou rovnost a neověřuje nasazení. Původní test vykonán bez startu aplikace; vrací None nebo AssertionError.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

## Modul `admin-dashboard/tests/test_u8_matice_2026_10_16.py`

<a id="symbol-8d7740911bce6400"></a>
### `_v`

**ID:** `SYMBOL-8d7740911bce6400` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:31`

```python
_v(text: str) -> tuple[int, ...]
```

Převede jednoduché číslo verze na tuple celých čísel pro testovou dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí text tečkou a provede int každé části. Neodstraňuje suffix, nedoplňuje nuly a není produkční semver parser. Nečíselný vstup vyvolá ValueError; používají jen místní deklarativní testy. Bez I/O.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7d693917170aec9a"></a>
### `test_apk_1_30_0_je_aktualni_2026_10_16`

**ID:** `SYMBOL-7d693917170aec9a` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:35`

```python
test_apk_1_30_0_je_aktualni_2026_10_16()
```

Zachovává deklarace ručního jídla a AI odhadu U 8.

**Vstupy, výsledek, účinky a meze:** Minimálně 1.30.0; pouze při přesné rovnosti požaduje ok/nic. Kontroluje backend 1.36.0, AI původ od 1.38.0, U 8-0 až U 8-3, hledání, povinné potvrzení a update vůči stejnému jádru. Při novější CURRENT_APP_VERSION se test větve ok/nic přeskočí. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-02e54997df26318c"></a>
### `test_apk_1_29_2_starsi_vydani_rika_co_chybi_2026_10_16`

**ID:** `SYMBOL-02e54997df26318c` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:51`

```python
test_apk_1_29_2_starsi_vydani_rika_co_chybi_2026_10_16()
```

Hlídá vysvětlení, co staršímu U 7 chybí z U 8.

**Vstupy, výsledek, účinky a meze:** Řádek 1.29.2 musí být older_ok nebo known_issue a obsahovat jídlo bez katalogu, AI a hledání bez diakritiky. Poznámka má zachovat U 7, oba kódy nedostupnosti výrobků a PA-4, zároveň doporučit 1.30.0. Update proti 1.30.0 musí být needs_update; tato historická cílová hodnota není současné doporučení dokumentace. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5eb10bd2f60bad15"></a>
### `test_apk_1_29_1_zminuje_off_unavailable_2026_10_16`

**ID:** `SYMBOL-5eb10bd2f60bad15` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:67`

```python
test_apk_1_29_1_zminuje_off_unavailable_2026_10_16()
```

Kontroluje oba kódy nedostupnosti výrobkové databáze v omezení starší APK.

**Vstupy, výsledek, účinky a meze:** V prestava_fungovat řádku 1.29.1 hledá off_rate_limited i off_unavailable. Nevolá externí databázi ani nespouští skener. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ae38d9df87df9bbe"></a>
### `test_apk_starsi_doporuceni_1_30_0_2026_10_16`

**ID:** `SYMBOL-ae38d9df87df9bbe` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:73`

```python
test_apk_starsi_doporuceni_1_30_0_2026_10_16()
```

Zachovává historický popis U 8 v deseti starších řádcích.

**Vstupy, výsledek, účinky a meze:** Pro přesně vyjmenované verze 1.29.1 až 1.23.0 očekává older_ok nebo known_issue, zvýrazněnou 1.30.0 a značku (U 8). Netestuje každý mezilehlý semver. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cb6be0466893e557"></a>
### `test_backend_beze_zmeny_1_39_0_2026_10_16`

**ID:** `SYMBOL-cb6be0466893e557` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:82`

```python
test_backend_beze_zmeny_1_39_0_2026_10_16()
```

Ověří zachování backendové deklarace při U 8.

**Vstupy, výsledek, účinky a meze:** Očekávaný backend alespoň 1.39.0 a explicitní ok řádku 1.39.0. Nekontroluje neexistenci pozdější změny backendu. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d54ecdb88d19e843"></a>
### `test_dohled_1_16_1_2026_10_16`

**ID:** `SYMBOL-d54ecdb88d19e843` · **Umístění:** `admin-dashboard/tests/test_u8_matice_2026_10_16.py:87`

```python
test_dohled_1_16_1_2026_10_16()
```

Hlídá dolní mez dohledu pro U 8.

**Vstupy, výsledek, účinky a meze:** Přes helper _v požaduje DASHBOARD_VERSION nejméně 1.16.1. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

## Modul `admin-dashboard/tests/test_u9_matice_2026_10_16.py`

<a id="symbol-3b81d122e0737b83"></a>
### `_v`

**ID:** `SYMBOL-3b81d122e0737b83` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:28`

```python
_v(text: str) -> tuple[int, ...]
```

Převede jednoduché číslo verze na tuple celých čísel pro testovou dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí text tečkou a provede int každé části. Neodstraňuje suffix, nedoplňuje nuly a není produkční semver parser. Nečíselný vstup vyvolá ValueError; používají jen místní deklarativní testy. Bez I/O.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dc104247d8ec7bca"></a>
### `test_backend_1_40_0_klouzava_platnost_2026_10_16`

**ID:** `SYMBOL-dc104247d8ec7bca` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:32`

```python
test_backend_1_40_0_klouzava_platnost_2026_10_16()
```

Hlídá backendovou poznámku prodlužování přihlášení U 9.

**Vstupy, výsledek, účinky a meze:** Očekávaná verze nejméně 1.40.0, řádek ok a texty 0103, bez migrace, 365 dní, bez rotace, refresh_expires_at a tehdejší čísla komponent. Přítomnost těchto slov netestuje skutečný výpočet expirace; jeho přesné meze jsou v samostatném modulu. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2ac12f4767d46807"></a>
### `test_apk_1_31_0_je_aktualni_2026_10_16`

**ID:** `SYMBOL-2ac12f4767d46807` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:42`

```python
test_apk_1_31_0_je_aktualni_2026_10_16()
```

Zachovává vysvětlení varování před expirací a přihlašovací navigace.

**Vstupy, výsledek, účinky a meze:** Minimálně 1.31.0; ok/nic jen při rovnosti. Note musí mít U 9, 14 dní, pruh, notifikaci odhlášení, vazbu U 8 a minima backendu. Porovnání stejné verze nemá needs_update. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dcefc0aef4c9211b"></a>
### `test_apk_1_30_0_nevydano_starsi_2026_10_16`

**ID:** `SYMBOL-dcefc0aef4c9211b` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:56`

```python
test_apk_1_30_0_nevydano_starsi_2026_10_16()
```

Hlídá rozlišení sestavené a nevydané APK 1.30.0.

**Vstupy, výsledek, účinky a meze:** Řádek musí být older_ok nebo known_issue, uvádět nikdy nevydáno a chybějící U 9, zachovat U 8 a zkrácený identifikátor tehdejšího sestavení. Doporučení 1.31.0 a needs_update vůči němu jsou deklarativní kontrolou historie, nikoli novým hashem APK. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cb9048e106ee0fdc"></a>
### `test_apk_starsi_doporuceni_1_31_0_2026_10_16`

**ID:** `SYMBOL-cb9048e106ee0fdc` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:69`

```python
test_apk_starsi_doporuceni_1_31_0_2026_10_16()
```

Zachovává informaci o U 9 v jedenácti starších řádcích.

**Vstupy, výsledek, účinky a meze:** Vyjmenované 1.29.2 až 1.23.0 musí mít older_ok nebo known_issue, zvýrazněnou 1.31.0 a (U 9). Neporovnává každou popsanou funkci. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-01dc2a56ac0e49a5"></a>
### `test_dohled_1_16_2_2026_10_16`

**ID:** `SYMBOL-01dc2a56ac0e49a5` · **Umístění:** `admin-dashboard/tests/test_u9_matice_2026_10_16.py:78`

```python
test_dohled_1_16_2_2026_10_16()
```

Hlídá dolní mez dohledu pro U 9.

**Vstupy, výsledek, účinky a meze:** DASHBOARD_VERSION po převodu _v musí být nejméně 1.16.2. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

## Modul `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py`

<a id="symbol-e2f9bf7e8bffdece"></a>
### `_v`

**ID:** `SYMBOL-e2f9bf7e8bffdece` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:27`

```python
_v(text: str) -> tuple[int, ...]
```

Převede jednoduché číslo verze na tuple celých čísel pro testovou dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí text tečkou a provede int každé části. Neodstraňuje suffix, nedoplňuje nuly a není produkční semver parser. Nečíselný vstup vyvolá ValueError; používají jen místní deklarativní testy. Bez I/O.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-fab844af75013004"></a>
### `test_backend_1_40_1_best_effort_2026_10_16`

**ID:** `SYMBOL-fab844af75013004` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:31`

```python
test_backend_1_40_1_best_effort_2026_10_16()
```

Hlídá poznámku tolerantního prodloužení přihlášení U 9-F 1.

**Vstupy, výsledek, účinky a meze:** Očekávaný backend nejméně 1.40.1 a řádek ok. Note musí mít schéma, bez migrace, best-effort, 200 a absenci tokenu v logu; 1.40.0 zůstává ok. Samotný textový assert nedokazuje chování při výpadku DB. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d4f7eb5c25cf7ec8"></a>
### `test_apk_1_31_1_je_aktualni_2026_10_16`

**ID:** `SYMBOL-d4f7eb5c25cf7ec8` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:42`

```python
test_apk_1_31_1_je_aktualni_2026_10_16()
```

Zachovává deklaraci pravdivého textu ChatGPT a zrcadla cookie.

**Vstupy, výsledek, účinky a meze:** Minimálně 1.31.1; při rovnosti ok/nic. Note musí mít U 9-F 1, názvy katalogu, ChatGPT, zrcadlo a minima backendu. Update vůči stejné verzi nesmí vyžadovat aktualizaci. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e916152baf6094f5"></a>
### `test_apk_1_31_0_starsi_co_chybi_2026_10_16`

**ID:** `SYMBOL-e916152baf6094f5` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:55`

```python
test_apk_1_31_0_starsi_co_chybi_2026_10_16()
```

Hlídá vysvětlení chybějící opravy textu a cookie v APK 1.31.0.

**Vstupy, výsledek, účinky a meze:** Řádek older_ok musí popsat U 9-F 1, názvy jídel a cookie, zachovat pruh U 9 a doporučit 1.31.1. Update proti 1.31.1 má být needs_update. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-af5bdf745e528625"></a>
### `test_apk_starsi_doporuceni_1_31_1_2026_10_16`

**ID:** `SYMBOL-af5bdf745e528625` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:68`

```python
test_apk_starsi_doporuceni_1_31_1_2026_10_16()
```

Zachovává doporučení U 9-F 1 ve dvanácti starších řádcích.

**Vstupy, výsledek, účinky a meze:** Přesně vyjmenované 1.30.0 až 1.23.0: older_ok nebo known_issue, zvýrazněná 1.31.1 a (U 9-F 1). Jde o historický záznam v poznámce. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-32643961bfb086d8"></a>
### `test_dohled_1_16_3_2026_10_16`

**ID:** `SYMBOL-32643961bfb086d8` · **Umístění:** `admin-dashboard/tests/test_u9_f1_matice_2026_10_16.py:77`

```python
test_dohled_1_16_3_2026_10_16()
```

Hlídá dolní mez dohledu pro U 9-F 1.

**Vstupy, výsledek, účinky a meze:** Po převodu _v očekává DASHBOARD_VERSION nejméně 1.16.3. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

## Modul `admin-dashboard/tests/test_u10_matice_2026_10_16.py`

<a id="symbol-d8f134886451078c"></a>
### `_v`

**ID:** `SYMBOL-d8f134886451078c` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:23`

```python
_v(text: str) -> tuple[int, ...]
```

Převede jednoduché číslo verze na tuple celých čísel pro testovou dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí text tečkou a provede int každé části. Neodstraňuje suffix, nedoplňuje nuly a není produkční semver parser. Nečíselný vstup vyvolá ValueError; používají jen místní deklarativní testy. Bez I/O.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8934ba20ca092691"></a>
### `test_apk_1_31_2_je_aktualni_2026_10_16`

**ID:** `SYMBOL-8934ba20ca092691` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:27`

```python
test_apk_1_31_2_je_aktualni_2026_10_16()
```

Hlídá deklaraci upravitelné nabídky U 10.

**Vstupy, výsledek, účinky a meze:** Minimálně 1.31.2; při rovnosti ok/nic. Note obsahuje podržení, ochranu Hypo před skrytím, výchozí obnovu, omezení animací, skrytý počet a backend. Update vůči stejné verzi nemá needs_update. Neprovádí drag/drop ani kontrolu přístupnosti. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f0ed526dc5d35618"></a>
### `test_apk_1_31_1_starsi_chybi_jen_u10_2026_10_16`

**ID:** `SYMBOL-f0ed526dc5d35618` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:41`

```python
test_apk_1_31_1_starsi_chybi_jen_u10_2026_10_16()
```

Kontroluje omezení předchozí APK po přidání vlastní nabídky.

**Vstupy, výsledek, účinky a meze:** Řádek 1.31.1 musí být older_ok nebo known_issue s chybějícím U 10, zachováním funkcí a textu U 9-F 1. Doporučí 1.31.2 a update proti této verzi vrátí needs_update. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9990a70a7dfee37d"></a>
### `test_apk_starsi_doporuceni_1_31_2_2026_10_16`

**ID:** `SYMBOL-9990a70a7dfee37d` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:54`

```python
test_apk_starsi_doporuceni_1_31_2_2026_10_16()
```

Hlídá současné doporučení U 10 a zachování dřívější informace U 9-F 1.

**Vstupy, výsledek, účinky a meze:** Pro třináct vyjmenovaných verzí 1.31.0 až 1.23.0 vyžaduje older_ok nebo known_issue, zvýrazněnou 1.31.2, značku (U 10) a také starší 1.31.1. Text je vrstvenou historií matice; čtenářský čistopis používá současnou cílovou verzi. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení. V aktuální změně D 2 byl původní test znovu vykonán; změnily se přípustné verdikty. Test neověřuje alarmy historického APK.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-65930d23d0fb0586"></a>
### `test_backend_beze_zmeny_1_40_1_2026_10_16`

**ID:** `SYMBOL-65930d23d0fb0586` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:65`

```python
test_backend_beze_zmeny_1_40_1_2026_10_16()
```

Ověří backendovou deklaraci při U 10.

**Vstupy, výsledek, účinky a meze:** Očekávaná verze alespoň 1.40.1 a explicitní ok řádku 1.40.1. Neukládá konfiguraci serveru. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c2b78faa2f7743a2"></a>
### `test_dohled_1_16_4_2026_10_16`

**ID:** `SYMBOL-c2b78faa2f7743a2` · **Umístění:** `admin-dashboard/tests/test_u10_matice_2026_10_16.py:70`

```python
test_dohled_1_16_4_2026_10_16()
```

Hlídá dolní mez dohledu pro U 10.

**Vstupy, výsledek, účinky a meze:** Převod _v a porovnání DASHBOARD_VERSION >= 1.16.4. Původní test byl vykonán přímo; úspěch je návrat bez AssertionError. Kontroluje deklarace a případně verzový helper, nikoli produktové funkce, distribuci nebo živé nasazení.

**Souvislosti:** [Algoritmus a interpretace](../../technika/dohled-verze.md), [131 řádků nasazené matice](matice-verzi.md), [Pacienti](../../dohled/pacienti.md) a [vydání](../../zmeny/vydani.md).

[Nové testy U 12](verze-u12.md) mají samostatných sedm karet včetně D 2; původní produkční funkce byly znovu přiřazeny ke stejnému algoritmu v aktuálním snímku.

**Současný přezkum 22. října:** všech 16 produkčních funkcí má proti přesnému staršímu zdroji stejné AST. Změnily se konstanty a matice. Nových 23 kontrol ověřuje dnešní řádky a výsledky nad nimi; původní sady se nepřičítají znovu. [Aktuální interpretace](../../technika/dohled-verze.md) a [doklady](../../vyvoj/overeni-dokumentace.md#overeni-dohled-verze-20261022).

## Testový modul W-CIF pro nasazenou verzi 1.17.2

Přesná původní těla dvou testů a helperu byla vykonána bez importu aplikace/pytest/conftest. Vedle nich tři případy vykonaly původní widget_version_verdict s aktuálními tabulkami této revize; dohromady 5/5 nových případů, starší běhy se neopakují ani nepřičítají znovu.

<a id="symbol-70eb35e7c96cb51c"></a>
### `_v`

**ID:** `SYMBOL-70eb35e7c96cb51c` · **Umístění:** `admin-dashboard/tests/test_wcif_matice_2026_10_23.py:30`

```python
_v(text: str) -> tuple[int, ...]
```

Převede testové číslo verze na číselnou trojici pro dolní mez.

**Vstupy, výsledek, účinky a meze:** Rozdělí pevný vstup podle teček a pro každou část volá int, vrací tuple. Neodstraňuje build ani přípony, neřeší délku trojice, trim nebo chybný text vlastním catch. Je to pomocník původních testů, nikoli produkční semver_core. Byl skutečně použit oběma vybranými testy nad původními deklaracemi.

**Souvislosti:** [Nasazená matice](matice-verzi.md), [pravidla a neznámý widget](../../technika/dohled-verze.md), [doklady nasazení](../../zmeny/vydani.md).

<a id="symbol-d943808ed5759ef0"></a>
### `test_backend_1_44_0_cifernik_2026_10_23`

**ID:** `SYMBOL-d943808ed5759ef0` · **Umístění:** `admin-dashboard/tests/test_wcif_matice_2026_10_23.py:34`

```python
test_backend_1_44_0_cifernik_2026_10_23()
```

Hlídá očekávaný backend a deklarovanou kompatibilitu řady/delty.

**Vstupy, výsledek, účinky a meze:** Požaduje BACKEND_VERSION_EXPECTED nejméně 1.44.0, řádek 1.44.0 s VERDICT_OK, části poznámky beze změny/series/delta/GARMIN_CIFERNIK_DATA/1.17.2 a zachování ok u 1.43.0. Při vyšší očekávané verzi navíc musí poznámka 1.44.0 uvádět 1.45.0 a poznámka aktuálně očekávaného backendu obsahovat 1.44.0. Při uvedeném přezkumu 25. října byl očekávaný řádek 1.46.0. Na HEAD `b035f4456` je očekávaný backend 1.55.1, nasazený 12. 11. 2026 z `d240ba394`; poznámka jeho řádku uvádí 1.44.0 a poznámka řádku 1.44.0 uvádí 1.45.0, takže podmínky těla data splňují (jen staticky přečteno). Tím se zde nehlásí nový běh tohoto testu. Současné rozšířené tělo bylo pouze staticky přezkoumáno 25. října; starší úspěch patří k tehdejšímu tělu a datům. Textová poznámka a minimální číslo neprokazují skutečný přenos grafu, nezměněnost klinických algoritmů ani přesnou verzi celé další pracovní kopie.

**Souvislosti:** [Nasazená matice](matice-verzi.md), [pravidla a neznámý widget](../../technika/dohled-verze.md), [doklady nasazení](../../zmeny/vydani.md).

<a id="symbol-3425058e70c3d8aa"></a>
### `test_dohled_1_17_2_2026_10_23`

**ID:** `SYMBOL-3425058e70c3d8aa` · **Umístění:** `admin-dashboard/tests/test_wcif_matice_2026_10_23.py:48`

```python
test_dohled_1_17_2_2026_10_23()
```

Hlídá dolní mez deklarované verze dohledu.

**Vstupy, výsledek, účinky a meze:** Původní tělo porovná _v(DASHBOARD_VERSION)>=_v(1.17.2). Prošlo nad 1.17.2 z nasazené revize 66 b 3 fd 5 c. Přijme také vyšší číslo; samo nepotvrzuje konkrétní nasazení, rovnost všech verzových polí ani úplnost novější matice. Původní importapp byl při dokumentačním ověření vynechán, data jsou přesné AST deklarace v explicitním RAM jmenném prostoru.

**Souvislosti:** [Nasazená matice](matice-verzi.md), [pravidla a neznámý widget](../../technika/dohled-verze.md), [doklady nasazení](../../zmeny/vydani.md).

## Původní testy W-CIF2 a nasazená 1.17.3

Dva původní testy a helper byly vykonané přímo nad původními daty bez app/pytest/conftest. Třetí nový případ použil původní widget_version_verdict pro 1.30.0 a vrátil unknown; starších pět případů revize 1.17.2 se neopakovalo.

<a id="symbol-ab982562bda3efd2"></a>
### `_v`

**ID:** `SYMBOL-ab982562bda3efd2` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:26`

```python
_v(text: str) -> tuple[int, ...]
```

Převede pevné testové číslo verze na číselnou n-tici pro porovnání dolní meze.

**Vstupy, výsledek, použití a meze:** Text rozdělí podle teček, každou část předá int a vytvoří tuple. Neprovádí produkční semver_core, neodstraňuje build/přípony a nemá vlastní obsluhu chybného textu. Používají jej obě původní W-CIF2 testová těla; byl proveden nad přesnými deklaracemi nasazeného zdroje bez importu aplikace.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).

<a id="symbol-1e8fae6b3b6f1475"></a>
### `test_backend_1_45_0_bolus_a_dexcom_2026_10_23`

**ID:** `SYMBOL-1e8fae6b3b6f1475` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:30`

```python
test_backend_1_45_0_bolus_a_dexcom_2026_10_23()
```

Hlídá deklaraci očekávaného backendu a nový řádek W-CIF2.

**Vstupy, výsledek, použití a meze:** Vyžaduje BACKEND_VERSION_EXPECTED nejméně 1.45.0, řádek 1.45.0 s VERDICT_OK a v poznámce části beze změny/last_bolus_ago_s/priming/Dexcom/1.17.3. Dále zachování VERDICT_OK pro 1.44.0. Je-li očekávaný backend vyšší než 1.45.0, vyžaduje navíc 1.46.0 v poznámce řádku 1.45.0 a od VR-1 (5. 11. 2026) projde helper `_retez_k_1_45_0`: od aktuálně očekávaného řádku jde po „Obsahuje vše z X“ vždy ke staršímu existujícímu řádku s VERDICT_OK, dokud poznámka nezmíní 1.45.0; přerušený řetěz vyvolá AssertionError. Při uvedeném přezkumu 25. října platila tehdejší podmínka (1.45.0 přímo v poznámce očekávaného řádku) pro očekávanou 1.46.0. Na HEAD `b035f4456` je očekávaný backend 1.55.1, nasazený 12. 11. 2026 z `d240ba394`; poznámka jeho řádku 1.45.0 přímo uvádí, takže řetěz končí hned na něm, a poznámka řádku 1.45.0 uvádí 1.46.0 (jen staticky přečteno). Tento text nepřidává nový běhový výsledek testu. Předchozí tělo s helperem _v bylo vykonané nad tehdejšími AST daty; rozšířené současné tělo bylo pouze staticky přezkoumáno 25. října. Test nekontroluje skutečnou databázi, filtr priming v jiné službě, cloudovou kadenci nebo běžící nasazení; přítomnost těchto slov je smlouva poznámky, ne klinický důkaz.

**Současný kód** (HEAD `b035f4456`; testový soubor shodný s revizí nasazení `d240ba394`; test nebyl spuštěn): Helper `_retez_k_1_45_0(compat, start)` a dva nové testy řetězu (`test_retez_obsahuje_vse_z_vede_k_1_45_0_vr1_2026_11_05`, `test_retez_prerusen_spadne_mutace_vr1_2026_11_05`) jsou v témže souboru; od 13. 11. 2026 mají vlastní karty níže ([`_retez_k_1_45_0`](#symbol-328ff0000e5ac40a), [`test_retez_obsahuje_vse_z_vede_k_1_45_0_vr1_2026_11_05`](#symbol-9b06e6f4b192c4f7), [`test_retez_prerusen_spadne_mutace_vr1_2026_11_05`](#symbol-65324abca5469e59)). Tělo s řetězem bylo 12. 11. 2026 jen staticky přečteno.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).

<a id="symbol-328ff0000e5ac40a"></a>
### `_retez_k_1_45_0`

**ID:** `SYMBOL-328ff0000e5ac40a` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:48`

```python
_retez_k_1_45_0(compat: dict, start: str) -> list[str]
```

Projde v matici backendu řetěz „Obsahuje vše z X“ od zadané verze ke staršímu řádku, který zmiňuje 1.45.0.

**Vstupy, výsledek, použití a meze:** `compat` je slovník řádků matice (klíč je verze, hodnota má `note` a `verdict`), `start` je výchozí verze. Dokud poznámka aktuálního řádku neobsahuje text `1.45.0`, hledá v ní modulovým regulárním výrazem `_OBSAHUJE` větu „Obsahuje vše z x.y.z“. Každý krok musí vést na řádek, který v `compat` existuje, má podle `_v` nižší číslo než aktuální verze a `verdict` rovný `VERDICT_OK`; jinak vyvolá `AssertionError` se zprávou, kde se řetěz přerušil. Vrátí seznam navštívených verzí od `start` po řádek se zmínkou o 1.45.0; zmiňuje-li ji už `start`, má seznam jeden prvek. Chybějící `start` v `compat` skončí `KeyError`, nečíselná část verze `ValueError` z `_v`. Protože každý krok jde ke starší verzi, cyklus nemůže běžet donekonečna. Volá ho [`test_backend_1_45_0_bolus_a_dexcom_2026_10_23`](#symbol-1e8fae6b3b6f1475) (jen když je očekávaný backend vyšší než 1.45.0) a oba testy řetězu níže. Na HEAD je očekávaný backend 1.55.1 a poznámka jeho řádku 1.45.0 přímo uvádí, takže řetěz skutečné matice končí hned na prvním řádku (jen staticky přečteno). Helper kontroluje text poznámek matice, ne skutečnou kompatibilitu nasazených součástí. Při dokumentaci se nespouštěl.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).

<a id="symbol-9b06e6f4b192c4f7"></a>
### `test_retez_obsahuje_vse_z_vede_k_1_45_0_vr1_2026_11_05`

**ID:** `SYMBOL-9b06e6f4b192c4f7` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:66`

```python
test_retez_obsahuje_vse_z_vede_k_1_45_0_vr1_2026_11_05()
```

Hlídá, že skutečná matice backendu má od očekávané verze nepřerušený řetěz k řádku s 1.45.0.

**Vstupy, výsledek, použití a meze:** Zavolá [`_retez_k_1_45_0`](#symbol-328ff0000e5ac40a) nad `BACKEND_COMPATIBILITY` od `BACKEND_VERSION_EXPECTED`. Ověří, že cesta začíná očekávanou verzí a že poznámka posledního řádku cesty obsahuje `1.45.0`. Přerušený řetěz skončí `AssertionError` už v helperu. Test vznikl s VR-1 (5. 11. 2026): poznámka nejnovějšího backendu nemusí 1.45.0 jmenovat přímo, stačí řetěz „Obsahuje vše z X“. Neověřuje nasazení, běžící server ani obsah jednotlivých vydání nad rámec textu poznámek. Test nebyl spuštěn, tělo je jen staticky přečtené.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).

<a id="symbol-65324abca5469e59"></a>
### `test_retez_prerusen_spadne_mutace_vr1_2026_11_05`

**ID:** `SYMBOL-65324abca5469e59` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:72`

```python
test_retez_prerusen_spadne_mutace_vr1_2026_11_05()
```

Mutační test: ověří, že helper řetězu přerušení opravdu odhalí.

**Vstupy, výsledek, použití a meze:** Nejprve sestaví syntetickou matici 1.45.0–1.48.0, ve které vede 1.48.0 → 1.47.0 → 1.46.0 a poznámka 1.46.0 zmiňuje 1.45.0; [`_retez_k_1_45_0`](#symbol-328ff0000e5ac40a) musí vrátit přesně `["1.48.0", "1.47.0", "1.46.0"]`. Potom zkusí čtyři mutace a u každé čeká `AssertionError`: poznámka bez věty „Obsahuje vše z“, odkaz na neexistující řádek 1.46.9, odkaz na novější 1.48.0 a článek řetězu s jiným verdiktem než `VERDICT_OK`. Nakonec zkopíruje skutečnou `BACKEND_COMPATIBILITY`, poznámku řádku `BACKEND_VERSION_EXPECTED` nahradí textem bez odkazu na předchozí verzi a i tady čeká `AssertionError`. Skutečnou matici nemění (pracuje s kopií slovníku). Test nebyl spuštěn, tělo je jen staticky přečtené.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).

<a id="symbol-ac81724a4daeec82"></a>
### `test_dohled_1_17_3_2026_10_23`

**ID:** `SYMBOL-ac81724a4daeec82` · **Umístění:** `admin-dashboard/tests/test_wcif2_matice_2026_10_23.py:102`

```python
test_dohled_1_17_3_2026_10_23()
```

Hlídá dolní mez deklarované verze dohledu pro W-CIF2.

**Vstupy, výsledek, použití a meze:** Přesný původní test porovnává _v(DASHBOARD_VERSION)>=_v("1.17.3"). Prošel nad deklarovanou 1.17.3. Přijme také vyšší číslo a neprokazuje nasazení, doručení alarmu, shodu všech tabulek nebo chování pacientské stránky. Importapp byl vynechán; vazba v je explicitní paměťový jmenný prostor původních deklarací.

**Souvislosti:** [Aktuální matice](matice-verzi.md) · [Výklad](../../technika/dohled-verze.md) · [Doložené vydání](../../zmeny/vydani.md).
