# Mobilní profil: demografické volby a ukládací větve

[Uživatelský průchod](../uzivatel/profil-pohlavi-a-tehotenstvi.md) · [Profil a měření](profil-a-mereni.md) · [Celá obrazovka](../reference/mobile/profil-obrazovka.md) · [Demografický widget](../reference/mobile/profil-pohlavi-a-tehotenstvi.md) · [Serverová validace](profil-demografie-a-validace.md)

Primární celek tvoří celých 1 042 řádků `profile_page.dart` a 147 řádků `pohlavi_tehotenstvi.dart`. Všech 91 definic má samostatných osm významových polí. Z toho 84 patří aktuální stránce a sedm pomocnému modulu. Starých 80 identit zůstává zachováno; čtyři nové closure stránky a sedm definic helperu přidávají jedenáct identit. Dalších 39 deklarací polí/konstant a 57 anonymních rolí se nepřičítá jako další funkce.

Současný celek byl přečten staticky. Jediný pasivní syntaktický průchod neimportoval aplikaci a nespouštěl její těla. Historických 58 kontrol vybraných profilových metod a 43 kontrol klienta/repository/Cubitu z 9. října má vlastní původní zdroje a dokumentační náhrady; nejsou novým ověřením aktuální demografie nebo telefonu. Aktuální [stav vydání](../zmeny/vydani.md) rozlišuje další druhy důkazu.

## Dosažení a načtení

Route `/profile` staví `ProfilePage`. Menu, avatar Přehledu, karta kontroly a karta dávky směrují na tuto cestu. ISF dialog může stejný widget otevřít přímým `MaterialPageRoute` nad rozepsanou kartou. Identita účtu má odlišnou route `/account`.

Provider vytváří vlastní `ProfileCubit(repository: getIt<ProfileRepository>())..load()`. Repository pouze předává GET/PUT profilovému klientu. GET může vrátit mapu nebo `null`; obojí je při normálním návratu úspěšné načtení. Cubit nastaví `hasLoaded=true` i pro chybějící profil. První chyba GET má stav `loadError`; stránka před prvním naplněním zobrazí chybovou plochu a retry, nikoli formulář výchozích parametrů k odeslání.

Listener zpracuje `loaded` jen při `!_initialized`. Uvnitř `setState` naplní data a poté příznak nastaví. Další `saved` odpověď formulář znovu nepopuluje. Pozdější samotný `loadError` při již pravdivém `hasLoaded` a `_initialized` není totožný s počáteční chybovou větví.

Po prvním naplnění se bez čekání načte nejnovější místní váha a HbA1c. Oba DAO dotazy jsou sekvenční a výsledek se aplikuje až po obou úspěších a při `mounted`. Chyba druhého dotazu potlačí i použití získané váhy. Přednost místního bodu nemá porovnání stáří se serverovou hodnotou ani kontrolu mezitím rozepsané editace. DAO filtrují `deleted`, řadí čas sestupně a vezmou jeden bod; vlastní `user_id` filtr tu není. Oddělenou primární ochranou je úklid místní DB při přepnutí účtu.

## Capability, raw hodnota a zobrazená volba

| Vrstva | Pohlaví | Těhotenství |
|---|---|---|
| Podpora v rodiči | `data.containsKey('sex')` | `data.containsKey('pregnancy_status')` |
| Uchování hodnoty | Libovolný `String`, jiný typ na `null` | Libovolný `String`, jiný typ na `null` |
| Display whitelist | female, male, other, undisclosed | pregnant, not_pregnant, undisclosed |
| Neznámý display | `initialValue=null`, popisek Neuvedeno | Totéž |
| Změna uživatelem | Předá nullable kód přes `onPohlavi` | Přes `onTehotenstvi` |
| Podmínka payloadu | `_umiPohlavi` | `_umiTehotenstvi` |

Přítomný klíč s `null` tedy podporu zachová. Není to test nenulové hodnoty používaný některými jinými stránkami. GET s celým `null` ale z `_populateFromData` vrátí před nastavením capability. Po prvním založení profilu se při `saved` capability sama neobnoví; je potřeba nová instance a načtení. Z absence voleb nelze samotnou touto UI větví určit verzi serveru.

Display normalizace je pouze místní proměnná widgetu. Nemění rodičovské `_pohlavi`/`_tehotenstvi`. Přečtený Flutter SDK `DropdownButtonFormField.didUpdateWidget` při změně `initialValue` aktualizuje hodnotu svého formulářového State; tato synchronizace sama nedává normalizovaný raw kód rodiči. Přenos neznámého serverového řetězce po uložení bez editace proto zůstává možný. Serverový response model `Optional[str]` může starý řetězec vrátit, zatímco vstupní `Literal` jej při PUT odmítne.

`null` a `undisclosed` jsou různé stavy. První je prázdný údaj, druhý výslovná známá volba Nechci uvést. Obě pole server dovoluje měnit nezávisle, bez trim/lowercase a bez vzájemné podmínky pohlaví a těhotenství. Mobilní omezení mužského profilu proto není obecné pravidlo tohoto API.

## Mužské pohlaví a životnost rozepsaného těhotenství

`nabidnoutTehotenstvi` vrátí false pouze pro přesné `male`. Pro nabídku používá widget whitelistem normalizované pohlaví; `null`, neznámý kód, `other` a `undisclosed` mohou nabídku zobrazit. Bez obou capability vrací `SizedBox.shrink`.

Rodičovský `onPohlavi` mění pouze `_pohlavi`. `_tehotenstvi` při skrytí nepřepíše. Pokud uživatel před uložením změní pohlaví zpět, dřívější hodnota může být opět zobrazena. Až `_save` volá `tehotenstviKOdeslani` nad raw pohlavím; pro přesné `male` tak odešle `pregnancy_status:null`, pokud server tuto položku podporuje. Helper nemění původní proměnnou ani sám nepersistuje.

## Ukládací mapa a neatomické účinky

`_save` je `void`, nejprve vyžaduje `canSave`, `_initialized` a `Form.validate`. `canSave` znamená dřívější úspěšný load a stav odlišný od `saving`. Vytvoří novou mapu hodnot; není to sledování pouze dotčených polí.

| Údaj | Co formulář odešle |
|---|---|
| Váha, výška, HbA1c | Pouze úspěšně parsované číslo; prázdné vynechá. |
| Narození, diagnóza, odběr | Jen nenulové datum jako kalendářní `yyyy-MM-dd`. |
| sex | Podporovaný klíč pošle i s `null`, jinak vynechá. |
| pregnancy_status | Při capability výsledek helperu, tedy i `null`; pro raw male vždy `null`. |
| Termín kontroly | Vždy UTC ISO řetězec nebo `null`, které jej vyčistí. |
| target_low/high | Vždy obě místní hodnoty. |
| target_postmeal | Pouze nenull samostatný cíl, při null se střed do payloadu nedopočítá. |
| isf_manual a icr | Vždy parsed číslo nebo `null` pro odstranění ruční hodnoty. |
| eating_window_start/end | Vždy obě hodiny. |
| carbs_max_g | Validní celé 50–2000, jinak fallback 500; běžné nesmysly již zastaví Form. |

Ještě před dokončením PUT začne místní zápis cílových mezí. Oddělená okamžitě vyvolaná async closure sekvenčně uloží termín a potom přeplánuje připomínky. Na tyto futures vnější metoda nečeká a closure nemá vlastní catch. Následně spustí `Cubit.save(fields)` a bez čekání `_insertReadings`. Jedna chyba nebo zelený snackbar nepotvrzuje společný výsledek všech větví a není zde rollback.

`_insertReadings` vloží váhu pouze při 20–300 kg a rozdílu poslední hodnoty větším než 0.001; časem je nyní. HbA1c 3–20 % používá vybraný přesný čas nebo nyní. Duplicita vyžaduje toleranci hodnoty nejvýše 0.001 i přesnou shodu `DateTime`. Každý nový bod dostane UUID. Jeden catch nad oběma větvemi může po chybě váhy přeskočit HbA1c nebo ponechat již zapsanou váhu. Po alespoň jednom známém zápisu zahájí sync, jehož výsledek i chyba mají prázdné callbacky.

Během `saving` se vypne další submit, ostatní ovládání však není hromadně zamčeno. Pozdější editace nemění již vytvořený payload. Dispose uvolní šest controllerů, ale neruší běžící síťové nebo místní operace. `_insertReadings` po await opět čte aktivní `userId` bez zachycení původní generace. `SyncService` má vlastní generační ochrany pro pozdější běh; ty nedokazují ochranu předchozího vložení bodu profilu. Jde o podmíněnou statickou mez, nikoli nově provedený účetní závod.

## Číselné a datumové meze

Validační rozsahy aplikace nejsou individuálním doporučením léčby. Formulář dovoluje prázdná fyzická/laboratorní pole, ISF 0.5–10 a ICR 0.1–50. Všechna porovnání v místních validátorech sama netvoří univerzální finite guard; server má `FiniteFloatModel`. Chování skutečného přenosu NaN nebylo prováděno.

ISF a ICR se při naplnění převádějí na jednu desetinu a save je odešle znovu i při změně jiného pole. To je stávající FIND-D3-203, nikoli nový algoritmus demografie. `_fmtNum` pro lokální měření má jiné pravidlo: pouze odstraňuje koncové .0 u celého čísla.

Dolní slider má 3.5–5.0 a horní 7.0–15.0, callbacky vyžadují striktní odstup přes 1.0. Server připouští širší hodnoty 2–5 a 5.5–20. Stránka je neclampuje před renderem. Změna mezí nebo reset také nemění starý korekční cíl. Stravovací nabídky obsahují celé hodiny 5–23 oproti serveru 0–24; ani stránka, ani tento request neověřují pořadí dvojice.

Historický picker nabízí 1900 až včerejšek, s výchozím rokem 1990. Před callbackem po await nemá vlastní mounted kontrolu. Kontrola u lékaře má jiný picker: ode dneška do 1. ledna roku o pět vyššího; zrušený čas použije 9:00. U dneška není vynuceno, že čas ještě nenastal. Připomínková služba zařadí jen budoucí okamžiky 14 a dva dny před termínem, jinak příslušnou položku zruší. Zařazení do fronty není důkaz doručené systémové notifikace.

## Vazba na darování

Mobilní save nemá darovací souhlas jako podmínku běžné editace profilu; ani serverový PUT jej nevyžaduje. Samotné vyplnění není grant. Výzkumný export následně čte profil jinou cestou a s vlastními účelovými branami.

`cteni._subjekt` vybírá jen potřebné sloupce `sex`, `height_cm` a `pregnancy_status`. `postav_subjekt` propustí známé pohlaví do základního subjektu včetně `undisclosed`; chybějící/neznámou hodnotu vynechá s důvodem. Tělesná kategorie přidává výšku po 5 cm. Těhotenství je omezeno účinnou cycle kategorií a jejím odděleným souhlasem v okolním exportním toku. Samotný čistý `postav_subjekt` nečte DB souhlasy; dostává již určené kategorie a důvod chybějícího souhlasu. Menstruační řada v tomto toku není sbírána a její absenci popíše důvod.

Věk a délka diabetu mají pásma zmrazená pro identitu dárce, odvozená k referenčnímu začátku dat. Pozdější editace data narození/diagnózy sama tato pásma neobnoví. Přesné datum narození není v tomto subjektovém souboru. [Backend darování](darovani-dat-backend.md) a [formát balíčku](darovani-dat-format.md) popisují zbylé brány, pseudonymitu i transportní meze.

Historický profilový seznam jedenácti sledovaných názvů neobsahuje sex/pregnancy, váhu, výšku, narození nebo HbA1c. Tyto dvě nové demografické volby tedy nejsou automaticky časovou řadou [historie léčebných parametrů](historie-parametru-profilu.md). Datovaná historie váhy a HbA1c má samostatné tabulky a význam.

## Technické pravidlo demografické projekce

`CALC-PROFILE-DEMOGRAPHY-PROJECTION` je místní kandidát technického pravidla, bez klinického výpočtu. Vstupy jsou capability a raw kódy. Display používá whitelist, payload capability a přesné mužské vynucení null. Výstupem není odhad pacienta, nýbrž dvojice zobrazovaných voleb a přenosných hodnot.

Příklad: raw `sex="novy_kod"`, `pregnancy_status="jiny"` a obě capability true znamenají dvě zobrazené možnosti Neuvedeno; bez události volby však save může odeslat stejné dva neznámé řetězce. Serverové Literal je odmítne. Naproti tomu výslovné zvolení Neuvedeno předá rodiči null. Příklad byl ručně odvozen, nebyl vykonán.

## Text o soukromí a zbývající meze

Stávající FIND-D3-204 popisuje rozpor „pouze na serveru“ s místními zápisy. Současný nový kontext přidává stejnému UI textu i bezpodmínečnou větu o nesdílení. Opt-in darování přitom může vybrané profilové údaje zahrnout do výzkumného toku. Rozšíření je přesný zdrojový kontext tohoto nálezu; nezakládá tvrzení o neautorizovaném přenosu, anonymitě, skutečně přijatém balíčku nebo události na účtu.

Přečtené statické testy mají věty pro načítací bránu, chybu PUT, korekční text, skrytí u nepodporovaného serveru, male→null a bezpečné zobrazení neznámého kódu. Test zobrazení neznámé hodnoty sám neověřuje následný profilový payload. Tyto testy zde nebyly spuštěny. Další očekávání a celá časová osa patří do pracovních důkazů, nikoli do aktivního uživatelského průchodu.
