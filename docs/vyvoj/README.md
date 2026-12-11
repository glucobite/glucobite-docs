# Orientace ve vývoji a ověřování změn

[Rozcestník](../README.md) · [Architektura](../technika/architektura.md) · [Reference symbolů](../reference/README.md) · [Instalace](../instalace/README.md) · [Ověření a testy](testovani.md) · [Údržba dokumentace](udrzba-dokumentace.md) · [Práva a licence](prava-a-licence.md)

Tato část je určena člověku, který potřebuje najít implementaci a posoudit dopady její změny. Platnost: [zdrojový snímek V1](../zmeny/vydani.md). Popsané příkazy jsou postupy pro oddělené vývojové prostředí. Dokumentační běh neprovedl instalaci závislostí, plnou testovací sadu ani build aplikace; skutečně vykonané výpočetní kontroly mají samostatné výsledky.

Pro čtení a úpravy dokumentace použijte také [ukázku společného formátu](format-dokumentace.md).

## Kde začít podle změny

| Změna | První místo | Navazující kontrola |
|---|---|---|
| Model A a nositelná elektronika | [Experiment](model-a-wearable.md) · [Data](model-a-wearable-data.md) · [Hodnocení](model-a-wearable-hodnoceni.md) | Tři zdroje, dvě cadence, čtyři fáze, původní výsledek a meze reprodukce. |
| Model A robustnost | [Noční diagnostika](model-a-nocni.md) | Persistence, rapid/hypo pokrytí, osoba–den bootstrap a ověření modelového balíku. |
| Model C relativní pořadí | [Relativní review](model-c-relativni.md) | Historie osob, podpora, osobní bootstrapy, výklad a reprodukce. |
| Model C IOBP2 | [Potvrzení z iLet](model-c-iobp2.md) | Oddělení bolusu a bazálu, identita osob, manifest a bajtová reprodukce. |
| Model C CLVer | [Samostatné potvrzení](model-c-clver.md) | Preflight, kvalita CGM, dokončené dávky, roster a omezení celkové brány. |
| Model C PSO1/MiniDose/CTR3/CTR | [Čtyři potvrzovací kohorty](model-c-nove-potvrzeni.md) | Adaptéry, absolutní a popisná brána, chráněná reprodukce. |
| Model C noční PSO3/PSO4 | [Potvrzovací protokol](model-c-nocni-pso.md) | Normalizace ZIP, pevná kalibrace, podpora, klinické srovnání a současná ochrana běhu. |
| Model C vývoj kalibrace | [M3-v2](model-c-m3-v2.md) | Osm kandidátů, přenos mezi čtyřmi studiemi, relativní skóre a hypotéza pro budoucí test. |
| Model C mezi studiemi | [M3](model-c-m3.md) | Historická ochrana, riziková pásma, externí výběr, věkové a léčebné skupiny a audit identit. |
| Model C chráněný test | [M2](model-c-m2.md) | Současná závora historického labelu, finální fit, jednorázový deník a predikční soubory. |
| Model C vývojové hodnocení | [M1](model-c-m1.md), [M1-v2](model-c-m1-v2.md) | Rozdělení osob, 22/51 příznaků, kalibrace, podmínky a výsledkové soubory. |
| Model C vstupní audit | [M0](model-c-m0.md) | Osobní label hranice, per-study podpora, původ dat a meze GO. |
| Model B timing experiment | [Celá orchestrace](model-b-timing-track.md) | Loop scanner, cache, virtuální načasování, aktuální V6 verdikt a reprodukce. |
| Model B dávkový simulátor | [Celý běh](model-b-simulator-track.md) | Virtuální větve, cache, LightGBM, volba politiky, gate a reprodukce. |
| Model B další kohorty | [CLVer a D1NAMO](model-b-dalsi-kohorty.md) | Wizard sacharidy, kalorie, skutečné hranice adaptérů. |
| Model B TN12 | [Trojice a tuková hypotéza](model-b-tn12.md) | Jednoznačná jídla, přísné CGM okno, bootstrap a podpůrná brána. |
| Model B makro experiment | [Výzkumné porovnání](model-b-makro-experiment.md) | Dva cíle, osobní validace, sedm příznaků a zmrazená brána. |
| Model B L2 | [Bezpečnostní datový audit](model-b-l2-audit.md) | Unikátní epizody, dávková okna C, konflikty senzorů a per-study podpora. |
| Model B F1/F2/F3 | [Tři průzkumné fáze](model-b-tri-faze.md) | Vliv dalších jídel/dávek, dostupnost kontextu a popisné asociace. |
| Model B M1 | [Observační srovnání](model-b-m1.md) | Současná podpůrná brána, napodobení dávky, predikce pozorovaného TIR a oddělení validace. |
| Výchozí audit modelu B a osobní export | [M0 a split](model-b-m0.md), [hlavička a souhlas](osobni-vyzkumny-export.md) | Objemové brány, zachování holdoutu, původ exportu a výzkumné artefakty. |
| Externí výzkumné kohorty | [MetaboNet a přímý ShanghaiT1DM](externi-vyzkumna-data.md) | Výběr osob, časová proxy, role zdrojů, otisky a meze kontroly duplicit. |
| Osobní a veřejný datový vstup B | [Adaptéry, sacharidy a holdout](model-b-data.md) | Přesné párování, časové předpoklady, pokrytí inzulinu a zachování rolí osob. |
| Výzkumný datový vstup a rekonstrukce inzulinu | [Adaptéry a IOB](model-a-data.md) | Jednotky, dostupnost, otisky, úplnost a zachování rolí holdoutu. |
| Příprava modelového balíku a offline M4 | [Artefakty modelu A](model-a-artefakty.md) | Původ dat, oddělení rolí vzorků a schválení jsou samostatné kontroly. |
| Obrazovka nebo dialog telefonu | `mobile/lib/presentation`, navigace v `core/router`, překlady v `l10n` | Cubit/stav, služby z `injection.dart`, lokální DAO, chybové a prázdné stavy, zvětšené písmo. |
| Přenos a synchronizace | Mobilní `data/remote`, repositories, lokální DB a sync služby; serverové routery/schemas/repos | Vlastník, cursor, duplicity, změna účtu, tombstone, opakování po výpadku. |
| Výpočet dávky nebo ukazatele | Příslušná karta v [medicínské příručce](../medicina/README.md), pak implementující služba | Jednotky, pořadí pravidel, čerstvost, nastavení účinné v čase, repliky na mobilu/hodinkách/reportu. |
| HTTP operace | [API](../api/README.md), registrace `backend/main.py`, router a jeho dependency | Auth, vlastnictví, souhlasy, smlouva, transakce, chyby, skuteční klienti. |
| Tabulka nebo její význam | `backend/models`, migrace Alembic, dotazy repositories/services | Migrace existujících dat, FK/unikátnost, výmaz účtu, záloha a obnova. |
| Dohled | `admin-dashboard/app`, jeho API klient a šablony | Běžná session, servisní identita, povolené operace, částečný/stárnoucí výsledek. |
| Hodinky | `garmin-widget/GlucoBiteWidget/source`, zdroje a manifest | Paměť, předávání mezi popředím/pozadím, fronta, produktové cíle z manifestu (výchozí sada sedmi, v manifestu 69), skutečný displej. |
| Android/NFC/Health Connect | `mobile/android` a ruční změny `mobile/third_party/health` | Nativní výjimky, oprávnění, callbacky, životnost služby a chování fyzického zařízení. |
| Zálohy a provoz | `scripts`, `docker`, `nginx`, samostatné nasazení dohledu | Skutečné cesty, návratové kódy, zápis potvrzenky, částečné selhání a návrat. |
| Veřejný informační web | Samostatný `Web-GlucoBite` | Vlastní historie a závislosti; není totožný s backendem, dohledem ani starší studijní stránkou. |

Začněte uživatelským scénářem a pokračujte k vlastníku dat. Změna textu v jedné obrazovce neaktualizuje sama odpověď serveru ani veřejný report. Změna backendového schématu se nepropíše automaticky do ručně psaného mobilního modelu. Překlady a stavové varianty jsou součástí smlouvy s člověkem, ne jen kosmetický doplněk.

## Závislosti a generované soubory

Backend má oddělené seznamy běhových, serving, vývojových a výzkumných závislostí. Dockerfile a CI neinstalují nutně stejnou množinu. Pro konkrétní výsledek zaznamenejte skutečně použitý interpreter a vyřešené verze; samotný seznam s některými volnými rozsahy není kompletní reprodukovatelný lock.

Mobilní `pubspec.yaml` odkazuje na `pubspec.lock`, ale `health` je přes `dependency_overrides` přesměrován do vlastního adresáře. Jeho deklarace vyžaduje Dart `^3.12.0` a Flutter `>=3.44.0`, což zpřísňuje obecný rozsah hlavního mobilního balíčku. Úprava jen řádku `health: ^…` nepřepne aplikaci na upstream. [Údržba forku](health-fork.md) popisuje skutečné rozdíly a ověření jejich zachování.

Překlady vznikají z ARB přes `flutter gen-l10n`; generování je povoleno i při `pub get`. Databázové/serializační generované soubory mají vlastní generátory. Ruční logiku opravujte u zdroje generování, nikoli jen v jeho výstupu. V symbolové evidenci je nutné odlišit generovaný kód od ručních mapperů a validátorů, které mohou vypadat podobně, ale mají vlastní význam.

Android sestava ve zdrojích deklaruje compile SDK 36, minimum 26, Java/Kotlin cíl 17, AGP 8.11.1, Kotlin plugin 2.2.20 a wrapper Gradle 8.14. `targetSdk` a NDK se přebírají z použitého Flutteru. Tyto hodnoty popisují dokumentované zdroje; neslibují dostupnost každé kombinace novějších nástrojů.

## Verze a kompatibilita

Mobil udržuje verzi v `pubspec.yaml` a `AppBuildInfo`; jejich shodu kontroluje test. Widget má číslo v manifestu i v `GlucoBiteCurrent.mc`. Backend a dohled mají vlastní verze a matice kompatibility v dohledu. `pyproject.toml` dohledu s metadaty balíčku `0.2.0` není jeho provozní číslo z tabulky vydání.

Při hodnocení změny oddělte identitu zdroje, vytvořený artefakt a nasazený artefakt. Změna verze v souboru ani úspěch jednotkových testů nejsou potvrzením instalace. Výsledek má obsahovat commit/otisk, nástroje, příkazy, jejich návratové kódy, počty skutečně spuštěných a přeskočených testů, otisk sestaveného souboru a konkrétní kontrolu po instalaci.

## Sestavovací obálky projektu

`mobile/build-apk.ps1` je provozní obálka vývojového prostředí autora s bránami a evidencí; ve veřejném repozitáři není. Z veřejného klonu se APK sestavuje podle návodu `docs/navody/apk-sestaveni/NAVOD.md` v repozitáři kódu. Její hlavní posloupnost zahrnuje `pub get`, `gen-l10n`, `analyze`, testy se souběhem 2 a release APK. Výchozí APK je univerzální, `-Arm64` volí užší architekturu. Skript také může uklízet generované adresáře, s `-Clean` ukončovat Java/Dart procesy a mazat build, psát logy, evidenci a historii APK. Není to příkaz vhodný pro čtecí audit zdrojů. Přepínače `-Force`, `-StejneCislo` a `-BezKompatibility` mají různé významy; jeden není univerzální náhradou ostatních kontrol.

Release konfigurace Androidu vyžaduje vlastní podpisové údaje a při jejich absenci vybrané release tasky explicitně odmítne. Debug sestavení má jiný účel a identitu podpisu. `isMinifyEnabled` i `isShrinkResources` jsou v aktuálním zdroji False; přítomnost ProGuard pravidel neprokazuje aktivní zmenšování či obfuskaci.

`garmin-widget/build-widget.ps1` bez parametrů překládá výchozí sadu sedmi modelů, s `-Model` jeden libovolný model z `<iq:products>` manifestu a s `-Vse` všechny modely manifestu (na HEAD `bee0ab97b` jich je 69); oba přepínače zároveň odmítne. Kontroluje verze a zapisuje vlastní evidenci. Stejné volby má `garmin-cifernik/build-cifernik.ps1`. Výstup není automaticky nahrán do hodinek. Vyžaduje podpisovou identitu a SDK; předávání fyzického zařízení a simulátor mají odlišný rozsah ověření. Hlavní GitHub workflow tento build nespouští.

## Run2b: brány sestavení a verze v health-checku

Aktuální APK wrapper vyžaduje po `gen-l10n` Git klon a byte-shodné generované lokalizace. Druhý `diff -w` jen rozlišuje formátovací neshodu od obsahové; obě větve zastavují. Adresa release serveru má absolutní konec regexu, takže koncový LF neprojde. `applicationId` se před buildem porovnává s lokální evidencí a změna bez výslovného bypassu zastaví. Receipt ID se zapisuje až po externím buildu a jeho chyba pouze varuje. Od RUN9-APP-ID (repozitář; přeskočené APK 1.45.0+59 a vydaná APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026) prázdné `GB_APPLICATION_ID` neznamená `com.glucobite.mobile`, ale ID z otisku podpisového klíče, viz [ID aplikace z otisku klíče](../reference/mobile/id-aplikace-a-otisk.md). `scripts/gb.ps1 mobil` navíc po analýze spouští `flutter gen-l10n` a zastaví, pokud přepíše generovaný `mobile/lib/l10n/*.dart` ([RUN9-L10N](../reference/provoz/gb-vyvojarsky-obal.md#run9-l10n)).

Widget G6 po překladu měří jen modely označené `Ok=true`. Známý součet pozadí nad 30 500 B i chybějící/nečitelný údaj nyní blokují před evidencí. Tato brána není úplná validace PRG ani runtime test zařízení.

Health-check zobrazuje krátké commity, ale shodu odvozuje z plných čtyřicetiznakových hashů. Rozdíl i neplatný hash mají stav `nevime`, nikoli problémový exit. Volání porovnání je stále podmíněno přítomností obou krátkých výpisů. Shoda neprokazuje čistý strom nebo nasazený image.

Pro změny těchto oblastí čtěte [APK referenci](../reference/provoz/build-apk-skript.md), [widget referenci](../reference/provoz/build-widget-skript.md) a [health-check](../reference/provoz/kontrola-zdravi.md). Zdrojové testy run2b nejsou samy dokladem vykonání; v tomto dokumentačním běhu nebyl spuštěn žádný skript, test, build, Git dotaz, SSH ani zařízení.

## Dopad změny a předání

Před odevzdáním změny určete dotčené průchody a datové hranice, porovnejte kontrakty všech skutečných klientů a proveďte příslušné kontroly v odděleném prostředí. U numerických změn uveďte nezávisle odvozené očekávání včetně hraničních případů. U oprávnění ověřte i odmítnutou roli a vlastnictví. U migrací doložte stav existujících dat a návrat; prázdné `create_all` není test migrační historie.

Záznam kontroly musí uvést, co bylo opravdu spuštěno a co jen přečteno. Neúspěšný či přeskočený případ ponechte s vysvětlením, neoznačujte celou oblast jako ověřenou podle jedné zelené kontroly. U funkce dostupné jen pod příznakem uveďte jeho hodnotu a proces, ve kterém platil. [Testovací příručka](testovani.md) rozlišuje jednotlivé vrstvy důkazu.

Dokumentaci změňte ve stejné významové vrstvě: scénář, modul, konkrétní API/symbol/pravidlo a související texty. Veřejný dokument neodkazuje na privátní server nebo tajný build klíč. Budoucí publikace zdrojů a volba licence projektu zůstávají samostatnými rozhodnutími; licence závislosti se tím nemění.

Zdrojové kotvy: `.github/workflows/ci.yml`, `backend/pytest.ini`, `backend/tests/conftest.py`, `backend/requirements*.txt`, `admin-dashboard/pyproject.toml`, `mobile/pubspec.yaml`, `mobile/analysis_options.yaml`, Android Gradle soubory a oba PowerShel

- [Provoz celé testovací sady](../provoz/plna-brana.md) — skutečná příprava prostředí, použití dřívějšího výsledku a význam chyb.

- [Regresní testy 90% intervalu](model-a-interval-90-testy.md) — dvanáct testových funkcí, pomocné nosiče a přesné meze důkazu.

- [Lokalizace a verzové konstanty](lokalizace-a-verzove-konstanty.md) — aktuální texty U8/U9/U10, parametry, plurály, generovaný výstup a identita sestavení.

- [Co ověřují testy jídla a přihlášení](testy-jidla-a-prihlaseni.md) — textové kontroly, falešné repozitáře, ASGI, databázové fixtury a meze důkazu.

- [Napojení přihlášení a nabídky plus](napojeni-prihlaseni-a-nabidky.md) — pět osobních klíčů, jejich úklid a společný cookie jar se zrcadlem.

- [Rozsah doloženého ověření dokumentace](overeni-dokumentace.md) — přenositelné souhrny testů a jejich omezení.

- [Co ověřují serverové testy U12](testy-backendu-u12.md) — jídlo, nedostupné potraviny, souhlasy a Oura; rozdíl názvu testu a skutečných tvrzení.

- [Mobilní testy U12: služby a kontrolory](testy-mobilu-u12-jadro.md) — co dokládají regexy, falešný transport, cache a řízený čas.

- [Mobilní UI testy U12](testy-mobilu-u12-ui.md) — rozdíl widgetových náhrad, textových kontrol a skutečných uživatelských scénářů.

- [Co skutečně ověřují starší testy matice](testy-starsi-matice.md) — rozlišení historických metadat, aktuální kompatibility a testových náhrad.

- [Testové scénáře poplachů dohledu](testy-poplachu-dohledu.md) — aktualizace APK, retry, recovery a podmínky potvrzení běhu.

- [Testy záloh, stavů a certifikátů V5](testy-dohledu-v5.md) — přesný rozsah assertů, Node nosiče a neprovedených TLS scénářů.


[Testy a pomocníci webu2](testy-web2.md) rozlišují 83původních případů,23samostatných helperů a skutečně použitá prostředí.

[Stav experimentů vlastního Garmin ciferníku](garmin-cifernik-experiment.md): tři sondy, syntetická data, paměť a hranice vůči hotové funkci.

- [Vývojová NFC obrazovka Androidu](laboratorni-nfc.md) — skutečná dostupnost, ovládání, interpretace logu a zatím neprovedený telefonní průchod.

- [Scénáře historie oznámení](../media/historie-oznameni.md) — seznam, potvrzené mazání a posuvný detail; snímky nejsou pořízené.

[Údržba lokalizace vlastními nástroji](lokalizacni-nastroje.md): přidávání, kontrola, generování a meze souborových zápisů.

[Testy darování dat a historie profilu](testy-darovani-a-historie.md): jednotlivé sady, vlastní pomocníci, fixtures, účinky a meze důkazů.


