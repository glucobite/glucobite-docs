# Importní obrazovka, výběr souboru a export

[Technika](README.md) · [Uživatelský postup](../uzivatel/import-katalogu.md) · [Formát a validace](mobilni-katalog-format.md) · [Reference 76 symbolů](../reference/mobile/import-obrazovka.md)

MealCatalogImportPage spojuje místní náhled a dvě serverové fáze. Předloha katalogu vzniká na serveru; telefon ji následně stahuje běžnou synchronizací. Tato stránka nevytváří konzumaci, inzulinovou dávku ani fotografii.

Celá stránka a Dart obal výběru mají 76 významových karet. Provedeno 95 izolovaných kontrol vybraných původních metod, původního formátového jádra a parseru výsledku. Síť, DAO, schránka, soubory, sdílení, dialogové rozhodnutí a State měly výslovné náhrady v paměti. Neproběhl Flutter render, skutečný import, export, výběr dokumentu ani sdílení.

## Vstupy a původ

Ruční cesta z menu katalogu začíná úvodem. Nabízí kopírování původního českého promptu, sdílení vzorového assetu, výběr souboru a vložení prostého textu schránky. Samotné kopírování nebo načtení nevolá AI. Text se zpracovává jako data.

Asistent otevírá tutéž stránku s počátečním dokumentem a ZdrojImportu.ai. Init po prvním snímku zavolá lokální validaci. U této varianty úvod obsahuje jen čekání nebo chybu a návrat, nikoli nástroje ručního importu. Bez předaného dokumentu by čekání zůstalo, ale současný volající dokument předává. Změna widgetových argumentů nemá vlastní didUpdateWidget pro znovunačtení.

Ruční soubor i text z externího ChatGPT používají source import. Přímý návrh asistenta používá source ai a jiná pravidla duplicit. Přípona „(odhad)“ v názvu je další textová výstraha, nikoli serverový původ položky.

## Lokální načtení a duplicity

_jidlaZDb čte aktivní předlohy přes mealDao.getAll bez výchozího limitu. Duplicity porovnává proti všem názvům, nesynchronizované zvlášť podle serverId==null. Nulové nebo záporné ID se v této podmínce bere jako přítomné. DAO nemá vlastní filtr userId; oddělení účtů závisí na okolní správě a úklidu místní databáze.

Zpracování zavolá parser, počká na DAO a předá data sestavitNahled. Nové platné položky jsou výchozím výběrem zaškrtnuté. Existující ruční duplicita zůstane nezaškrtnutá, ale lze ji zvolit pro doplnění prázdných polí. Nesynchronizované duplicity a existující položky v AI režimu jsou odmítnuté a nelze je zvolit. Podrobná normalizace a limity jsou v [pravidlech formátu](mobilni-katalog-format.md).

Neexistuje generace načítání: dvě souběžná zpracování mohou skončit v opačném pořadí a starší přepíše novější. Po načtení je pouze mounted. Čtení DB také nezapíná fázi prace, takže uživatelský úvod zůstává dostupný. To bylo ověřeno řízenými Future v paměti. FIND-D3-421.

Zpracování chytá jen ChybaSouboruKatalogu. Selhání DAO, neočekávané čtení schránky nebo jiná výjimka pickeru se propagují bez vlastní hlášky této stránky. Typovaná chyba dokumentu nastaví _chyba, ale nemění fázi a nemaže starší řádky. Obvyklý úvod ji vypíše pod tlačítky.

## Náhled

Náhled ukazuje každý původní řádek, včetně odmítnutých. Název je prostý Text, nejvýše dva řádky s výpustkou. Pod ním je porce a jednotka, případně hmotnost, sacharidy nebo ?, známá energie a makra. Výživová čísla se zobrazují přes cisloVyzivy, nepřevádějí se na 100 g.

Důvody a varování jsou oddělené. Tvrdé odmítnutí zakáže checkbox, měkké varování samo výběr nezruší. Ruční výběr duplicity je žádostí o fill_empty, nikoli o přepsání již vyplněných údajů.

AI náhled přidává výstražný pruh a používá tlačítko Uložit do katalogu. Zrušit vrací k asistentovi. Ruční Zrušit přepne na úvod stejné stránky; úspěšně načtený další dokument pak staré řádky a výběr nahradí. V náhledu není editor hodnot.

## Čtyři fáze a zápis

| Fáze | Chování |
|---|---|
| uvod | Volba vstupu, nebo převzetí AI dokumentu |
| nahled | Kontrola jednotlivých řádků a výběru |
| prace | Kontroluji nebo Importuji; PopScope zakazuje běžný návrat |
| souhrn | Výsledek všech původních řádků, nebo obecná nejistota |

Před prvním požadavkem se jednou kontroluje online stav. Chybějící ConnectivityService předpokládá true; nejde o důkaz dosažitelnosti serveru. Pak pozadavekImportu sestaví nový dokument jen z platně vybraných položek, seznam indexů k doplnění a mapu na původní pořadí. Prázdný výběr skončí bez přenosu.

1. Dry_run odešle vybraný dokument bez zápisu. Pouze created a filled znamenají, že položka může projít.
2. Není-li žádná taková položka, vznikne souhrn z kontroly a zpráva, že se nic nepřidá. Zápis ani sync se nespustí.
3. Pro částečné odmítnutí se fáze vrátí na nahled a otevře dialog důvodů. False nebo null ponechá výběr k úpravě.
4. True nebo úplně úspěšná kontrola odešle stejný původně připravený výběr s dryRun=false. Neodesílá se pouze podmnožina úspěšných řádků: server znovu posoudí všechny.
5. Po odpovědi vznikne souhrn a na pozadí se spustí sync.

Flag dryRun uvnitř odpovědi se nepoužije k ověření, že server odpověděl správnou fází. Počet i indexy řádků také nejsou podmínkou pokračování; souhrnový helper mapuje platné indexy a chybějící výsledek označí unknown. Kontrola není rezervací serverového stavu do dalšího požadavku.

Metoda nemá vlastní zámek opakování. Dvě přímá souběžná vyvolání v nosiči provedla dvě kontroly, dva zápisové pokusy a dva požadavky na sync. UI při prace nahrazuje tlačítko indikátorem, ale to není totéž co ochrana metody. Fyzické dvojí klepnutí nebylo testováno. FIND-D3-423.

## Chyby a nejistý výsledek

| Okamžik a chyba | Reakce stránky |
|---|---|
| Typovaná chyba při dry_run | Návrat do náhledu, lokalizovaná krátká zpráva, bez zápisu |
| Offline nebo server_error při zápisu | Nejistý souhrn bez detailních řádků a pokus o sync |
| Jiná ChybaSouboruKatalogu při zápisu | Návrat do náhledu a zpráva; bez následného sync |
| Jiná výjimka během obou požadavků | Propaguje; fáze může zůstat prace |
| Asynchronní selhání následného sync | Pouze debug zpráva; původní souhrn zůstává |

Neočekávaná typová chyba není jen hypotetická vlastnost náhrad: původní VysledekImportu.zeServeru a VysledekPolozky.zeServeru s textovým indexem vyhodily TypeError, kterou obsluha importu nezachytila. Fáze zůstala prace; podle statického buildu tím zůstává běžný návrat zakázán. Celý widgetový průchod nebyl proveden. FIND-D3-422.

Server_invalid po samotném zápisu vrací náhled bez nejistého souhrnu. Neplatná odpověď ovšem sama neprokazuje, že server před jejím vrácením nic neuložil. Test ověřil reakci klienta na tento kód, nikoli skutečný částečný serverový zápis. FIND-D3-428.

Pokud stránka zanikne po odeslání zápisu, mounted kontrola po odpovědi přeskočí souhrn **i následné spuštění sync**. Požadavek přesto již odešel. Běžný návrat v prace chrání PopScope, nikoli všechny možné změny životního cyklu nebo účtu; reálný takový průchod nebyl vykonán. FIND-D3-425.

## Souhrn a synchronizace

Souhrn obsahuje každý původní řádek: created, filled, skipped_duplicate, not_selected, rejected, rejected_local nebo unknown. Vynechaný serverový výsledek se nesmí vykládat jako úspěch. Nový neznámý status má v UI odmítavou ikonu, ale helper počtů ho nezařadí do žádného běžného počtu.

Hlavička vypisuje vytvořeno, doplněno, přeskočeno a odmítnuto. Počet nevime neukazuje, přestože jej helper počítá; je proto nutné číst i řádky. U filled vypisuje surové technické názvy doplněných polí, například carbs_g.

Při vytvoření nebo doplnění aspoň jedné položky se objeví společná poznámka o synchronizaci a označení „z importu“. Text nerozlišuje AI variantu, jejíž skutečný source zůstává ai. Také neprokazuje dokončené stažení. FIND-D3-424.

PoImportu nebo výchozí SyncService.sync běží bez čekání na stránce. Bez registrované služby výchozí helper tiše skončí. Chyba Future se zapíše jen do debug výstupu. Hotovo pouze zavře stránku; není potvrzením, že katalog telefonu již obsahuje všechny nové předlohy.

## Dart a Android výběr souboru

KanalVyberSouboruJson volá com.glucobite/json_file / pickJson. Přijme null jako zrušení, jinak Map s Uint8List v bytes. Neřetězcový name nahradí prázdným textem. Obal nevlastní URI ani cestu a sám neověřuje příponu nebo velikost.

MissingPluginException a platformní NO_PICKER se mapují na unavailable, TOO_LARGE na too_large. NO_ACTIVITY, BUSY, READ_FAILED a další PlatformException jsou obecná chyba. Jiná výjimka se propaguje. Příponu .json následně ověří obrazovka, velikost a JSON formát samostatný parser.

Nativní část je plně popsána v [průchodu Android pickeru](json-picker-android.md). Původní Kotlin prošel 81 izolovanými kontrolami na JVM s náhradami Androidu a Flutteru. Pending chrání jen čekání na systémovou volbu, nikoli čtení bajtů. Limit přijatého obsahu je 1 MiB; stream může před odmítnutím vydat až o 16 KiB více. Odpojení Activity samo nedokončuje pending. Skutečný telefon a poskytovatel dokumentů zůstávají neověřené.

## Export a vzorový soubor

Export čte serverový katalog, předem nespouští sync místních změn. Zapíše JSON do dočasného glucobite-katalog-YYYY-MM-DD.json podle místního dne a otevře systémové sdílení. Stejný den používá stejnou cestu. Chybí zámek souběhu i vlastní odstranění souboru po sdílení nebo jeho chybě.

Po opuštění vyvolávající stránky může úspěšný export pokračovat až ke sdílení. Export zachytí ScaffoldMessenger před čekáním, ale později nemá mounted kontrolu. RAM ověření prokázalo pokračování volání, nikoli chování zaniklého skutečného Flutter messengeru. FIND-D3-426.

Vzor používá asset assets/katalog/katalog-vzor.json a pevný dočasný název glucobite-katalog-vzor.json. Jeho chyby zobrazí _snack pouze při živé stránce. Ruční opakování může znovu přepsat stejnou cestu. Souborová API byla v ověření nahrazena pamětí.

## Časová platnost a hranice převzetí

Historie dokládá zavedení T2-C v zářijovém balíku B6, následnou opravu čekajícího indikátoru před dialogem, U4-K pro text odpovědi a odhad a U5 pro původ a přímý náhled asistenta. Aktuální volající používají navigaci nad spodní lištou. [Matice vydání](../zmeny/vydani.md) odděluje současný kód, sestavení a doložené používání.

Izolovaná kontrola nepředstavuje schválení klinické správnosti importovaných čísel. Zdroj aplikace, účty, skutečné schránky, soubory, sdílení a databáze nebyly měněny. První neúspěšné běhy ověřovacího nosiče jsou zachovány; opravy se týkaly jen typů prázdných seznamů a interpolace náhrad lokalizací.

## Více bloků ve vloženém textu

Soubor i vložený text používají výchozí povolitViceBloku=false. Po velikostním limitu proto více uzavřených bloků skončí chybou multiple_code_blocks a českým pokynem „Vložte jen odpověď AI (bez celé konverzace).“ Tato větev nevytvoří náhled ani sama nic neimportuje. Člověk musí vybrat správný JSON; výběr prvního bloku v interním parseru odpovědi asistenta není vlastností ručního importu. [Pravidlo a jeho omezení](mobilni-katalog-format.md#vice-bloku-kodu).
