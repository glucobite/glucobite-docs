# Sestavení klientů: APK a Garmin widget

Tato kapitola popisuje skutečný zdrojový postup dvou sestavovacích skriptů. Sestavení vytváří distribuovatelný soubor; samo nepotvrzuje instalaci, doručení dat, chování alarmů ani klinickou správnost. Přezkum je statický. Nebyl proveden nový build, podpis, test aplikace, deploy ani čtení skutečných klíčů nebo výstupních binárek.

Úplné individuální popisy jsou v [referenci APK](../reference/provoz/build-apk-skript.md) a [referenci widgetu](../reference/provoz/build-widget-skript.md). Praktickou přípravu a následnou instalaci rozvádějí [Android](../instalace/android.md) a [Garmin widget](../instalace/garmin-widget.md).

## Změny run2b z 29. října 2026

APK wrapper nově před buildem hlídá `applicationId` proti lokálnímu receipt. Prázdná hodnota znamená `com.glucobite.mobile`; rozdíl je case-sensitive STOP, pokud správce nepoužije přesný `GB_POVOLIT_ZMENU_APPID=1`. První build bez evidence vlastní ID dovolí a chyba post-build zápisu receipt jen varuje. Jde o ochranu lokální identity, nikoli důkaz instalace nebo zachování dat.

K-A7-1 nyní vyžaduje Git klon. Po `gen-l10n` rozliší byte shodu, rozdíl jen ve formátu přes `diff -w`, obsahový rozdíl a chybu Git. Všechny neshody a chyby blokují; `-w` pouze volí srozumitelnější příčinu. Volání jsou Git read-only a používají `--no-optional-locks`. Serverový regex používá absolutní konec `\\z`, takže koncový LF neprojde.

Widget G6 už neznámou hodnotu pouze nevaruje. Po změření všech úspěšných modelů blokuje jak součet nad 30 500 B, tak nenalezenou sekci či chybu čtení. Nadlimitní seznam má při smíšeném stavu přednost. `Force` a `Preinstalace` G6 neobcházejí.

Všechny tyto závěry jsou z úplného statického čtení. Testové soubory byly jen přečteny a žádný build, PowerShell, Git dotaz, PRG čtení, SDK ani zařízení nebyly spuštěny.

## Vstupy, identity a rozsah

APK wrapper používá kořen odvozený od vlastního umístění. Kořen tak závisí na tom, kam repozitář uložíte; každá instalace může mít jiný. Přesné zdrojové otisky jednotlivých přezkumů jsou v pracovní evidenci; změna parametrů a prostředí APK sama neobnovuje starší přezkum všech ostatních bran ani widgetu.

Původní inventura obsahuje 19 a 10 funkcí. Její lexikální kvalifikace u části pomocníků nesprávně vytváří vnoření; přesný PowerShell AST ukazuje všech 29 jako top-level funkce. Původní ID, názvy i signatury zůstávají zachovány, skutečný název a rozsah jsou uvedeny zvlášť. Přidáno je 17 a 6 skutečných výrazů scriptblock s jednotlivými rolemi a dvě logické vstupní identity celých skriptů. Původních 54 významů a 23 rolí zůstává zachováno. Run2b přidává čtyři ručně vymezené logické identity bran, celkem tedy 58 významů; nejde o další deklarované funkce AST.

AST byl jednou přečten enginem PowerShell 7.6.5 s nulou diagnostik. To nepotvrzuje vykonání skriptu ani shodu jeho běhového chování v PowerShellu 5.1. Oba zdroje mají ASCII bajty, a proto se zde číselně shodují offsety Unicode codepointů a UTF16. Přesné regiony, SHA fragmentů a zachované raw objekty jsou v pracovní evidenci.

## APK: pořadí a význam bran

Skript přijímá šest přepínačů `Clean`, `Arm64`, `Force`, `StejneCislo`, `BezKompatibility`, `Tise` a celočíselné `MinFreeGb`, výchozí 6. Parametr nemá kladný rozsah vynucený atributem. Předem neslibuje stejné podmínky na každém počítači. Parametr `SkipOneDrive` již není součástí rozhraní.

| Kontrola | Co zdroj dělá | Možné pokračování a mez |
|---|---|---|
| Windows paměť | Z CIM vypočte volnou a celkovou paměť, zaokrouhlí na jedno desetinné místo. | Pod prahem se může pokračovat po `-Force` nebo explicitní odpovědi začínající a/A/y/Y. Neinteraktivní chyba/prázdno znamená odmítnutí. |
| Snížený práh | Zaznamená, že nižší `MinFreeGb` pustilo stav pod výchozími 6, ale nad zvoleným prahem. | Záměrně odlišuje snížený práh od vědomého průchodu pod aktuálním prahem. Údaj přidá k evidenci. |
| Verze | Porovná `pubspec.yaml` s konstantami `AppBuildInfo` a požaduje příslušný changelog. | Kontroluje textové zdroje verze, ne certifikát nebo obsah instalovaného APK. |
| G4b CO BEZI | Volá `check-co-bezi.py --repo <repo> --jen apk` přes dostupný `python`, případně `py -3`. | Exit 1 i ostatní nenulové hodnoty vedou k řízenému zastavení. Kontrola čte také doložitelné evidenční údaje; zelená sama není živá sonda telefonu. |
| G4c kompatibilita | Volá `check-kompatibilita-apk.py --repo <repo> --verze <x.y.z+N>`, zachytí stdout/stderr a interpretuje `@@PREDCHOZI@@`/`@@CHYBI@@`. | Pouze `-BezKompatibility` tuto bránu přeskočí a přidá viditelnou poznámku. `-Force` ji neobchází. |
| G5 Nevydano | Hledá vybraný blok changelogu a počítá neprázdné odrážky nebo podnadpisy. | `-Force` dovolí pokračovat. Není to obecný parser Markdownu: volný text bez rozpoznaného začátku se nepočítá; konec bloku určuje další příslušný nadpis. |
| G5b stejné číslo | Z poslední řádky přesného `x.y.z+N` porovná krátký zdrojový otisk. | Bez řádky mlčí, shoda pokračuje, změna nebo chybějící otisk zastaví bez `-StejneCislo`. `-Force` nestačí. |
| G6 health fork | Heuristiky textů/cest, požadovaných značek a Kotlin ochranných vzorů vytvářejí varování. | Varování nezastaví build. Po `pub get` následuje další kontrola `pubspec.lock`, která také může přidat varování. |

CIM uvádí příslušné údaje v KiB; dělení konstantou `1MB` zde dává GiB, přesto konzole používá GB. Diagnostická pracovní sada procesů používá bajty/`1MB`, tedy MiB. Horní orientační odhad při zavření jmenovaných aplikací používá jejich `PrivateMemorySize64`, omezí jej obsazenou fyzickou pamětí a není příslibem skutečně uvolněné RAM.

Kompatibilitní pomocník načítá `versions.py` jako text a omezeně vyhodnocuje AST konstant/slovníku; neimportuje webovou aplikaci. Pro předchozí verzi bere nejvyšší číselně nižší semver klíč. Umí větev `VERDICT_OK` s výslovným „nic“, ale i `VERDICT_OLDER_OK`/`VERDICT_KNOWN_ISSUE` s konkrétním popisem. Kontroluje úplnost a rozpory metadat; sám nespouští starou APK proti serveru.

## APK: prostředí a vlastní sestavení

Wrapper OneDrive nevyhledává, nezastavuje ani neobnovuje. `Restore-OneDrive` a callbacky pro sběr příkazových řádků již ve zdroji nejsou. Projekt udržujte mimo obousměrně synchronizované složky a procesy OneDrive neovládejte. `Die` nyní pouze vypíše důvod řízeného zastavení, případné kroky nápravy a ukončí skript kódem 1; není univerzální obsluhou každé neočekávané výjimky.

`-Clean` zastavuje Gradle daemon, ukončuje nalezené procesy `java` a `dart` a maže mobilní `build`. Jeho dosah není omezen jen na procesy vlastněné tímto buildem. Jde o jiný postup než samotný `flutter clean`. Před sestavením se navíc vždy pokouší odstranit konkrétní generované testové a Windows pluginové adresáře; neúspěch tohoto úklidu varuje a může pustit další krok.

Po přechodu do `mobile` následuje tento výlučný tok:

```text
flutter pub get
  → dodatečná kontrola health v pubspec.lock
  → flutter gen-l10n
  → flutter analyze
  → flutter test --concurrency=2
  → JEDNA varianta:
      flutter build apk --release
      NEBO flutter build apk --release --target-platform android-arm64
```

Ve zdroji je šest syntaktických bloků `Step`, protože release má dvě větve. V jednom běžném průchodu se provede pět Flutter příkazů. Konzolový titulek „sest prikazu“ nesmí být interpretován jako šest skutečně vykonaných příkazů.

`Step` během příkazu dočasně nastaví `ErrorActionPreference=Continue` a vrátí předchozí hodnotu ve `finally`. Po příkazu čte `LASTEXITCODE`; při nenulové hodnotě přes `Die` ukončí další kroky. Tímto source přezkumem nebylo simulováno chování chybějícího nástroje, PowerShell výjimky nebo zděděné hodnoty `LASTEXITCODE`; nepřipisuje se proto automaticky všem takovým chybám jednotný native exit kontrakt.

V režimu `-Tise` `Tee-Object` ukládá sloučený stdout/stderr do jednotlivých souborů pod `build/_build-log`. Výpis do konzole propouští rozpoznané vzory. Časové „bezi N s“ může vzniknout pouze při příchodu nerozpoznaného řádku po nejméně 30 sekundách od posledního takového tepu. Není to samostatný časovač ani hlídač úplného ticha. Rozpoznaný řádek příznak času neposouvá. Vlastní blok nemá timeout. Doby jsou rozdíly `Get-Date`, nikoli doložené benchmarky jiného zařízení.

Skript po sobě nevrací celý pracovní adresář ani předchozí hodnotu odstraňovaného `JAVA_TOOL_OPTIONS`. Build a přístup ke klíči probíhají až v externím nástroji. Wrapper nepředává vlastní `GB_API_BASE_URL` přes `--dart-define`; skutečný podpis, server a ABI je třeba posoudit podle výstupu a příslušného projektového předpisu.

<a id="g7-opravneni"></a>
## G7: co porovnává a kdy zastaví

Při slučování manifestů může oprávnění přidat závislost, i když hlavní manifest aplikace takový řádek nemá. G7 proto pracuje s textovým výstupem aapt2 nad hotovým APK. [Reference šesti helperů a navazujících rolí](../reference/provoz/build-apk-skript.md#g7-opravneni) popisuje každou vlastní jednotku. Původní inventární počty výše patří předchozím přezkumům; tento doplněk přidává 14 ručně vymezených jednotek bez nového AST nebo spuštění PowerShellu.

Před buildem se uloží cesta historického APK s nejvyšším +N; při shodě rozhoduje čas změny souboru. Není to výběr posledního schváleného vydání, nejvyššího semver ani shodné architektury. Přípony složek opakovaných buildů jsou přípustné. Výběr nekontroluje podpis, hash a přijetí souboru a po dobu buildu jej nezamyká.

| Stav před/po buildu | Chování |
|---|---|
| Historické APK se nenašlo | Varování, build pokračuje; evidence dostane OPRAVNENI NEOVERENA. Aapt2 se v této větvi ani nehledá. |
| Historie existuje, aapt2 se nenajde | STOP před dlouhým buildem. Hledá se v prvním použitelném SDK z ANDROID_HOME, ANDROID_SDK_ROOT a LOCALAPPDATA/Android/Sdk, v něm nejvyšší parsovatelná build-tools verze. PATH a sdk.dir se nepoužijí. |
| Dump nového nebo starého APK selže | STOP po buildu před novým řádkem evidence. Nenulový exit a výjimka nejsou prázdná zelená sada. |
| Nový dump má nula rozpoznaných řádků | Stejný STOP; samotný Dump helper však může vrátit Ok=true a prázdnou sadu. Starý prázdný seznam při Ok=true nemá samostatný zákaz. |
| Rozpoznané sady se shodují | Výpis shody a počtu; pokračování. |
| Každá změna je v allowlistu pro FullVer | Varování s rozdíly a poznámka do evidence; pokračování. |
| Alespoň jedna změna v allowlistu chybí | STOP s nepovolenými rozdíly. Force tuto větev neobchází. |

Filtr uzná pouze řádky uses-permission, uses-permission-sdk-23 a permission. Stlačí whitespace, sjednotí mezeru za dvojtečkou a zachová ostatní text atributů v jeho pořadí. Odstranění přesně stejných řádků přes List.Contains je case-sensitive, ale PowerShell -match a množinové -notcontains porovnávají standardně case-insensitive. Nejde o byteový ani XML sémantický diff. Package se ignoruje a uses-feature se do porovnání vůbec nedostane. Stejná oprávnění proto neznamenají stejný manifest, stejné funkce zařízení nebo stejný podpis APK.

Allowlist mobile/opravneni-schvalene-zmeny.txt obsahuje verzi, znaménko a řádek. Souhlas majitele a jeho zápis jsou procesní podmínkou: parser neověřuje autora, datum ani povinný komentář. Komentář za # je syntakticky volitelný. Chybějící soubor znamená prázdný seznam povolených změn; neznamená automatické povolení všech změn. Při dřívějším přezkumu tento soubor na očekávané cestě nebyl. V repozitáři existuje od commitu `0893cc431` z 11. 11. 2026 (na HEAD `069fd592f` beze změny) a má dva řádky pro `1.46.0+60`: přidání `android.permission.health.READ_BLOOD_GLUCOSE` a `android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND`. Komentář obou řádků zní jen „SYAI-HC, majitel 11. 11. 2026“; doslovné slovo majitele, které předpokládá komentář funkce `Schvalene-Zmeny-Opravneni`, v něm není. Parser to nepozná, protože komentář nečte. Zda majitel změnu schválil, soubor sám nedokládá. Pokud existující soubor nelze přečíst přes ReadAllLines, tato větev nemá vlastní catch pro jeho chybu; nelze slibovat vždy zachycený, vysvětlený G7 STOP.

G7 postbuild běží po vytvoření APK a po pokusech zapsat lokální origin/applicationId receipt, ale před novou build evidencí a archivací. Die vrací exit1 a nevrací předchozí stav těchto již provedených operací. Vzniklé APK může na disku zůstat; STOP tedy neznamená, že nebyl vytvořen soubor. Nevznikne nová evidenční řádka z tohoto průchodu, starší pravidla G5b pro již existující řádky platí dál.

Dump dočasně používá ErrorActionPreference=Continue a ve finally obnoví původní hodnotu. Stderr se zahodí, výstupní řádky žijí v paměti. Není tu timeout, trvalý soubor s jednotlivými permissions ani společný atomický záznam dumpu a APK SHA. Hash pro evidenci se vypočte až později. Zelený souhrn G7 proto poskytuje jiný důkaz než úplný zachovaný výpis svázaný s konkrétními binárními otisky.

## Dochované doklady 1.42.0+56 a 1.43.0+57

Projekt zrušil první build 1.42.0+56, SHA prefix 6DEB296BA8AF8E47, po hlášení A7e o odvozeném READ_EXTERNAL_STORAGE. Historický kontrolní dokument toto hlášení převypravuje; není to úplný raw dump. Druhý build má podle historie SHA-256 58E13A9D9FDEA820C63A3C1DFF8CE0146EDA93013422C4B9D53406DBD6A3C4E9. Novější changelog k němu uvádí A7e shodu s 1.41.0+55, 29=29 položek a nepřítomnost mikrofonu i čtení/zápisu úložiště. Jde o konkrétní projektové hlášení; položkový výpis v těchto dokladech chybí.

Pro 1.43.0+57 je zachován i skutečný textový build log logs/run6-build-apk-1.43.0-pokus2.txt. Řádek 39 jmenuje vybranou cestu druhého buildu 1.42.0+56 a nástroj; řádek 8069 hlásí G7 shodu 30 položek. Stejný konec logu uvádí nový SHA prefix FCE95927F22C42BB a archivaci 1.43.0+57. Historický README doplňuje celý SHA-256 FCE95927F22C42BBDD910EFC26F10461FE4F104E86B38DCD7EDBB05B12F4B423. Všechny tyto SHA jsou citované projektové údaje, nikoli zde znovu změřené binárky.

Dochovaný log je silnější než plánovaný krok nebo pouhý changelog, ale obsahuje souhrn, nikoli jednotlivé permission řádky a hash starého APK při dumpu. Čísla 29 a 30 nelze bez seznamů a stejné metody sčítání vyložit jako přidané oprávnění. [Mezery FIND-D3-950 a 951](skener-potravin.md#skener-opravneni) se tím automaticky neuzavírají: první patří konkrétnímu staršímu 58E13 APK, druhá funkci camera.any, kterou G7 neporovnává. Tento přezkum žádný build, aapt2, podpis, instalaci ani binární hash neprovedl.

## APK: otisk, evidence a historie

Zdrojový otisk je osm hex znaků, tedy 32bitový prefix z SHA256. Zahrnuje konkrétní jmenované soubory a adresáře `lib`, `assets`, `third_party`, `android`, s řadou build/cache/IDE/konfiguračních/klíčových výjimek. Nejde o úplnou identitu SDK, Javy, klíče nebo samotného wrapperu `build-apk.ps1`. Chybějící vyjmenovaný vstup se může přeskočit. Nečitelný jednotlivý soubor se po druhém pokusu může promítnout jako `ERR`; výsledný otisk přesto nemusí být prázdný. Čítač se sčítá přes předběžné i následné volání.

Otisk se po sestavení počítá znovu. Zdroje nejsou po celou dobu zamčené nebo snímkované, a proto tento postup neprokazuje, že se mezi čteními nezměnily. Pro samotné APK se počítá plný SHA256, z nějž evidence používá prvních 16 hex znaků. Údaj není podpisový certifikát.

`Zapis-Evidenci` vrací bool. Nejvýše pětkrát zkouší UTF8 zápis bez BOM; po každé chybě včetně poslední čeká `400*i` ms, tedy v součtu až 6 s mimo trvání I/O. Neprovádí následné čtení, deduplikaci ani společný zámek pro souběžné buildy. Založení hlavičky a řádky v jednom zápisu omezuje jednu dílčí mezeru, nepřidává transakci mezi zapisovateli.

Archivační cesta pod `APK - history` začíná verzí; při kolizi přidá architekturu a čas na minuty, případně pořadové `_2`, `_3` atd. Samotný výběr volné cesty ji nerezervuje atomicky. Kopie se vytváří bez přepsání a následně porovnává plným hashem. README může obsahovat Git commit, větev a počet změněných **sledovaných** souborů; `Git-Info` záměrně nepočítá untracked soubory a není atomickým potvrzením celého vstupního stromu.

Neúspěšná evidence či chycená chyba historie samy nezruší vytvořené APK. Závěrečný `HOTOVO` navíc vypisuje text o zapsané evidenci i tehdy, když zápis selhal. Praktický závěr proto vyžaduje samostatně ověřit soubor, skutečný řádek evidence a úplnost historie. To je již přijatá mez `FIND-D3-777`; žádný nový incident se tímto přezkumem nedokládá. Globální procesní dosah `Clean` zůstává relevantní. Dřívější část `FIND-D3-782` o obnově OneDrive se na současný wrapper nevztahuje, protože příslušná obsluha byla odstraněna.

## Widget: verze, nasazení a nástroje

Widget přijímá `Model:string`, přepínače `Vse`, `Force` a `Preinstalace` a `Klic:string` (cesta k podpisovému klíči, výchozí `GlucoBiteWidget\developer_key`). Verze manifestu a konstanta `WIDGET_VERSION` musí odpovídat. Soubor changelogu musí existovat i s `-Force`; pouze chybějící nadpis aktuální verze lze tímto přepínačem tolerovat. Nepřipouští obecný Force průchod všemi branami.

G3c vůbec porovnává zdrojové otisky jen tehdy, když první nalezená tabulková řádka pro verzi má v druhé buňce case-sensitive slovo `ANO`. Jde o text evidence nasazení, nikoli živou detekci připojených hodinek. Poslední build řádka pro verzi určuje předchozí hash. Je-li hash shodný, sestavení pokračuje; při odlišnosti nebo chybějícím hashi je potřeba výslovné `-Preinstalace`, které se zapíše do poznámky. Není-li stav podle takto čtené tabulky nasazený, tato brána mlčí.

Widgetový otisk se počítá přes `manifest.xml`, `source` a `resources`. Nezahrnuje `monkey.jungle`, wrapper, podpisový klíč ani SDK. Na rozdíl od APK helper nemá vlastní retry pro jednotlivé hash chyby; v G3c může taková chyba skončit neošetřeně, při závěrečném výpočtu se zachytí a pouze varuje.

Skript ověřuje existenci `developer_key` a porovnává jeho hash s konkrétně pojmenovanými uniklými kopiemi. To neprokazuje shodu se skutečně instalovanou podepisovací identitou ani nepřítomnost jiného úniku. Přezkum neotevřel žádný takový soubor.

Existuje-li JBR Android Studia v pevné cestě, skript jej může přidat před procesní `PATH`; jinak spoléhá na `java` na cestě. Verzi JDK sám netestuje. `monkeyc.bat` vyhledává rekurzivně ve stromu Connect IQ SDK a bere lexikograficky nejvyšší úplnou cestu. Není to výpočet nejnovějšího semver SDK ani záruka konkrétní nainstalované verze.

## Widget: modelové výsledky a paměťové meze

Výchozí pořadí je `fenix847mm`, `venusq2`, `fenix843mm`, `fenix8solar47mm`, `fenix8solar51mm`, `fenix8pro47mm`, `vivoactive6`. Seznam podporovaných modelů skript (brána G1c) čte z prvků `iq:product` v `manifest.xml` po odstranění XML komentářů; prázdný seznam nebo výchozí model mimo něj build zastaví. Explicitní `-Model` vybírá jeden model a jeho členství testuje proti tomuto seznamu z manifestu. Vlastní tabulka popisů hodinek ve skriptu slouží jen pro výpis; model mimo ni se vypíše svým ID. Přepínač `-Vse` sestaví všechny modely z manifestu, první vždy `fenix847mm`; spolu s `-Model` build zastaví.

V adresáři widgetu se pro model volá:

```text
monkeyc.bat -o bin/GlucoBiteWidget-<model>.prg -f monkey.jungle -y developer_key -d <model>
```

Tento zápis ukazuje strukturu zdrojového volání, nikoli již provedený podpis. Před každou kompilací skript odstraňuje starý cílový PRG; neúspěšné odstranění zastaví. Návrat překladače 0 bez nového očekávaného souboru se převede na chybu. První implicitně sestavovaný model při nenulovém výsledku volá `Die` a další modely se nespustí. Pozdější model nebo model vybraný explicitně se označí `Ok=false`, smyčka a evidence mohou pokračovat, ale společný závěr pak vrátí `exit 1` bez zeleného `HOTOVO`. Úspěšná větev čte délku a hash nového souboru. Zkrácený hash má 12 hex znaků a kB je zaokrouhlený počet KiB.

Po smyčce `Uklid` odstraní procesní `JAVA_TOOL_OPTIONS`, ale předchozí hodnotu neobnoví. Skript sám tuto proměnnou v tomto zdroji nenastavuje na `-Xmx3g`. Pracovní adresář zůstává změněný; není zde celkový vnější `finally` pro každou neočekávanou výjimku.

G3b a G6 jsou dvě různé paměťové kontroly; pouze G3b zůstává neblokujícím varováním:

| Kontrola | Skutečná veličina | Co z ní nelze odvodit |
|---|---|---|
| G3b | Počet neprázdných řádků nezačínajících `//` v textově vybraných background modulech plus AppBase. Baseline 2 272, tolerance 150; varování při rozdílu >150. | Nejde o úplné odfiltrování komentářů, velikost binárky ani měření haldy. |
| G6 | Čtení big-endian polí kódu a dat ve vybrané sekci PRG `0xD000D00D`; po změření všech úspěšných modelů STOP při součtu >30 500 B i při neznámém výsledku. | Není měřením runtime peak ani zárukou stability background služby; selhané modely G6 neměří. |

`Cti-BE32` skládá čtyři bajty na `long` vahami `2^24`, `2^16`, `2^8`, `1`; vlastní bounds kontrolu nemá. G6 čte pole pouze při podmínce nejméně 20 dostupných bajtů od aktuální pozice, rozpoznané značce a zachytává chyby celého čtení. Neprovádí úplnou validaci PRG formátu; chybějící sekce i chyba čtení se sbírají jako `NEVIM` a po smyčce blokují před evidencí. Hodnota `Ok` na modelovém výsledku se tím nepřepisuje.

Evidence se zapisuje před konečným souhrnem a při částečném modelovém výsledku může obsahovat `NEUPLNE`. Následující větev ale vypíše červenou chybu a vrátí `exit 1`; zelené `HOTOVO` a kopírovací pokyny vzniknou jen při úspěchu celé požadované sady. Skript žádný soubor na hodinky nekopíruje. Dřívější mez `FIND-D3-778` o zeleném částečném konci a starém PRG je aktuálním G4 zdrojem překonaná, nikoli stále platný kontrakt. `FIND-D3-847` dál popisuje zastaralou poznámku `vsech sest`: text nemění skutečný dynamický poměr výsledků. Projektový doklad 25. října pro widget 1.30.1 uvádí sedm modelů a 7/7.

## Volající, CI a další ověření

Skutečný volající APK je větev `apk` v `scripts/gb.ps1` přes `SpustObal`. Obal nepředává klientské parametry, zachytí všechny proudy do výstupního souboru, přečte `LASTEXITCODE` a tiskne výběr koncových stavových řádků. Ani obal nepřidává ověření instalace. Příkaz `gb.ps1 push` je samostatná odmítnutá větev: před původními Git operacemi vrací 2; podrobnosti a dopad na logy uvádí [reference obalu](../reference/provoz/gb-flutter-testy.md#odmitnuty-prikaz-push). Příkazy klientů vytištěné v `scripts/deploy-backend.ps1` jsou další ruční pokyny, nejsou voláním buildů.

Aktuální `.github/workflows/ci.yml` má vlastní mobilní `pub get`, `analyze` a `test`. Nevolá tento Windows wrapper, neprovádí jeho APK archivaci a neobsahuje zde doložený widget build. CI používá plovoucí Flutter `stable`; tento údaj není uzamčením místního SDK ani novým výsledkem CI.

Před distribucí se stále samostatně řeší správný model/ABI, podpisová identita, skutečně nová binárka a její hash, evidence, instalace a kontroly na cílovém zařízení. Přijatý `FIND-D3-779` vysvětluje základ relativní cesty `storeFile` v Gradle. Výsledek tohoto textového přezkumu neposouvá žádný z těchto kroků do stavu „vykonáno“.
<a id="otisk-zdroju"></a>
## Zkrácený otisk vybraných zdrojů

**ID `CALC-CLIENT-BUILD-SOURCE-FINGERPRINT`.** Otisky počítají SHA-256 nad seřazenými řádky normalizovaná cesta + hash souboru a ponechají prvních osm hex znaků (32 bitů). APK a widget jsou odlišené členy: jiné vstupní stromy, výjimky, práce s nečitelnými soubory i kontext chyb. Nezahrnují celý SDK, podpis ani wrapper; widget nezahrnuje monkey.jungle. Zdroje nejsou atomicky zmrazené.

Při již daném plném digestu s prefixem A1B2C3D4 je uložený krátký otisk A1B2C3D4; shodný krátký otisk není důkazem shodného celého vstupu. APK jednotlivou hash chybu po retry může nahradit ERR a stále vrátit neprázdný otisk; widget má pro tutéž chybu jinou vnější obsluhu. Bez předchozí evidenční řádky APK G5b mlčí, chybějící porovnávací hash v existující řádce znamená nevíme.

Zdrojový přezkum a ruční příklady; bez vykonaného buildu, kontrolní brány, souborového otisku produktu, procesu, CIM, PRG nebo zařízení.

<a id="pameti-brana"></a>
## Převod a brána volné paměti sestavení

**ID `CALC-APK-BUILD-RAM-GATE`.** CIM FreePhysicalMemory/TotalVisibleMemorySize v KiB se dělí 1MB a zaokrouhlí na jedno desetinné místo: číselný výsledek je GiB, konzole jej nazývá GB. freeGb se porovnává s celočíselným MinFreeGb, výchozích 6 bez ValidateRange. Pod prahem lze pokračovat Force nebo souhlasnou odpovědí. Odhad uvolnitelné paměti bere sumu PrivateMemorySize64 vybraných procesů v GiB a omezí ji již obsazenou fyzickou pamětí; nezaručuje reálné uvolnění.

Při již zaokrouhleném freeGb=6 a prahu 6 podprahová větev nevznikne;5,9 ji otevře. Force dovolí pokračovat s poznámkou; bez Force prázdná nebo chybová odpověď znamená zastavení, odpověď začínající a/A/y/Y pokračování. Všechny příklady jsou ručně odvozené ze zdroje, nebyly vykonány proti CIM ani procesům.

Zdrojový přezkum a ruční příklady; bez vykonaného buildu, kontrolní brány, souborového otisku produktu, procesu, CIM, PRG nebo zařízení.

<a id="pameti-widget"></a>
<a id="dvě-varovné-heuristiky-paměti-widgetu"></a>

## Dvě kontroly paměti widgetu

**ID `CALC-WIDGET-BUILD-MEMORY-HEURISTICS`.** G3b počítá textové neprázdné řádky nezačínající // ve vybraných modulech; varuje při count−2272>150. G6 čte big-endian pole sekce 0xD000D00D a po celém průchodu blokuje při bgCode+bgData>30500 B i při neznámém výsledku. Výběr a meze nevalidují celý formát PRG. Ani jedno není runtime peak ani klinický výstup; pouze G6 je v tomto wrapperu blokující.

Počet 2422 má rozdíl 150 a nevyvolá tuto G3b výstrahu;2423 ano. Součet 30500 B G6 propustí; 30501 B sbírá pro STOP. Nenalezená sekce či chyba čtení vede k neznámému údaji a následnému STOP, nikoli ověřené nule. Ruční zdrojové příklady nejsou nově vykonané testy nebo měření.

Zdrojový přezkum a ruční příklady; bez vykonaného buildu, kontrolní brány, souborového otisku produktu, procesu, CIM, PRG nebo zařízení.


