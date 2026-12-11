# Reference implementace

- [Volba režimu vzhledu](mobile/appearance-mode-tile.md) — deset zdrojových UI smluv.

- [Úložiště režimu vzhledu](mobile/appearance-store.md) — enum, místní klíč, čtení a zápis.

- [Ruční glykémie v historii: nabídka a editor](mobile/rucni-glykemie-historie-editor.md)

- [Ruční glykémie: serverová úprava a smazání](backend/rucni-glykemie-uprava-smazani.md)

- [Obnova hesla správcem a kontrola nové verze serveru](backend/obnova-hesla-a-verze-serveru.md) — skript `reset_heslo.py`, služba kontroly vydání a endpoint `server-update`.

- [Úklid po smazání účtu: datový souhrn a dialogy](mobile/uklid-po-smazani-uctu-dialogy.md)

- [Ruční glykémie: místní úpravy a potvrzení DAO](mobile/rucni-glykemie-dao-zmeny.md)

- [M3: pomocníci, orchestrace a výstupy rekalibrace](backend/m3-rekalibrace-pomocnici.md)

- [M3: ladění generalizace — osm rozhraní](backend/m3-ladeni-generalizace.md)

- [M3: sloučení externích potvrzení — osm výzkumných funkcí](backend/m3-slouceni-externich-potvrzeni.md)

- [LibreConnection: pomocný seed a ověření výběru pacienta](provoz/libre-connection-seed.md)

- [Diagnostika připravenosti dat pro trénování](provoz/analyza-pripravenosti-trenovani.md) — čtyři vlastní funkce a celý modul; agregované vazby, pevné interpretační věty a chybové hranice bez provedené diagnostiky.

- [Migrace 0072–0076: deklarace jídla, zdroj předpovědi, OAuth a Garmin](backend/migrace-0072-0076-jidlo-oauth-garmin.md)

- [Oprava HTML entit v názvech a popiscích](provoz/oprava-amp-nazvu.md) — náhled, záloha, sedm vlastních funkcí a chybové hranice bez provedené údržby.

- [Migrace 0067–0071: diagnostika, změnové kurzory a rescue](backend/migrace-0067-0071-diagnostika-kurzory-rescue.md)

- [Benchmark sestavení dlouhého reportu](provoz/benchmark-reportu-90-dni.md) — příprava, generátor zátěže, měřicí helpery a jejich meze; bez provedeného benchmarku.

- [Migrace 0062–0066: konfigurace, relace a diagnostika](backend/migrace-0062-0066.md)

- [Porovnání denních hranic časových zón](provoz/mereni-posunu-dennich-hranic.md) — CSV, denní skupiny, časové převody a tři callbacky; bez provedeného měření.

- [Migrace 0057–0061: účty, tréninková evidence, pozvánky a synchronizace](backend/migrace-ucty-trenink-pozvanky-sync-0057-0061.md)

- [M3/MetaboNet: sloučení screeningu a potvrzovacího výstupu](provoz/m3-metabonet-screening-confirmatory-merge.md) — čtyři vlastní funkce, brány, audit a artefakty; bez provedené evaluace.

[Migrace 0052–0056](backend/migrace-0052-0056-identita-tokeny-modely.md): deset přesných funkcí, schema i nevratné datové kroky.

- [Sloučení katalogové položky: zdrojový kontrakt](provoz/slouceni-katalogove-polozky.md) — osm vlastních funkcí, odkazy, záloha a chybové hranice; bez provedeného sloučení.

- [Nové definice kontroly textu, videa a promptu na webu](web/web2-nove-testove-registrace.md)

[Migrace 0046/0047/0048/0050/0051](backend/migrace-0046-0048-0050-0051.md): deset migračních funkcí, oba směry a hranice vůči runtime službám.

[Obrázková utilita serverových návodů](web/web2-obrazky-server.md): jeden anonymní filtr a nevolatelný vstup ES modulu, osm datových deklarací a přesné meze výsledku.

[Pevný obrázkový podklad webu](web/og-obrazek.md): celý `og-obrazek.py`, dva vlastní helpery, fonty, rozvržení a dva výstupní cíle; bez vykreslení.

[Migrace 0041–0045](backend/migrace-0041-0045-tokeny-profil-zasoby-souhlasy.md): tokenová invalidace, profilový termín, zásoby a souhlasový katalog, oba směry změn.

[Diagnostika: stav a sestavení obrazovky](mobile/debug-state-a-sestaveni.md): propojení stavových polí, vlastních prezentačních podmínek a přijatých obsluh.

[Migrace 0036–0040: historie měření, průtok, Dexcom, diagnostika a globální úklid ISF](backend/migrace-zdravi-prutok-dexcom-logovani-0036-0040.md): deset funkcí a všech 43 sloupcových deklarací.

[Chybějící UID před diagnostickým handshake](mobile/debug-handshake-chybejici-uid.md): dvě synchronní obsluhy obecné výzvy k NFC skenu.

[Přihlašovací tlačítka LibreLinkUp v diagnostice](mobile/debug-llu-prihlasovaci-tlacitka.md): 2 přesné UI callery s odděleným targetem a deklarací helperu.

[Přímé diagnostické akce zařízení a místních dat](mobile/debug-prime-pristrojove-akce.md): 4 přesné UI callery s odděleným targetem a deklarací helperu.

[Handshake: šest stavových callbacků](mobile/debug-handshake-stavove-callbacky.md): chyby, průběh a projekce statusu/logu bez obnovy kryptografického algoritmu.

[Ruční MAC v diagnostice](mobile/debug-rucni-mac.md): dvě obsluhy uložení, délková brána, změna stavu a neawaitovaný zápis.

[Diagnostická tlačítka NFC a BLE](mobile/debug-nfc-ble-tlacitka.md): šestnáct přesných callbacků, argumenty a odlišné UI brány bez obnovy algoritmů.

[Diagnostika: oprávnění a místní volby](mobile/debug-opravneni-a-mistni-volby.md): devět callbacků notifikací, permission žádostí a dropdownů.

[Libre3: statické deklarace a historické odvození klíče](mobile/libre3-key-derivation.md): sedm doplněných kontraktů, 28 seskupených deklarací a přesný reuse parseru UID.

[Diagnostická stránka: LibreLinkUp a životnost](mobile/debug-librelinkup-a-zivotnost.md): 16 kontraktů přihlášení, obnovy údajů, streamů a úklidu.

[Statický ukázkový katalog SeedData](mobile/vychozi-ukazkovy-katalog.md): dvě vlastní jednotky, dvě konstantní kolekce a samostatný konzument.

[Funkce záloh serveru a NAS](provoz/server-nas-zalohy.md)

[Testovací pomocník SIWC](testy/siwc-testovaci-pomocnik.md): všech 31 kontraktů, typed callbacky, 22 polí a výslovné chránění fixture hodnot.

[Dvě importní rozhraní a hledání lokalizací](vyvoj/modulove-exporty-a-hledani-lokalizaci.md): tři přesné modulové karty, reexporty a plný kontrakt top-level CLI; bez importu nebo čtení dat.

[Konfigurace aplikace a názvy předvoleb](mobile/konfigurace-a-klice-predvoleb.md): tři deklarace, sedm bool polí a všech 67 konstant bez záměny názvu za uloženou hodnotu.

[Samostatná registrace zájmu o studii](web/studie-samostatna-registrace.md): 17 funkcí a callbacků, dynamické JS kontrakty a hranice e-mailového předání.

- [Syntetické NFC pero a místní zápis](mobile/mock-nfc-pero.md)

[Zástupná stránka stresu, kroků a spánku](mobile/zastupne-telesne-udaje.md): čtyři kontrakty, titulek, neinteraktivní seznam a skutečné router vstupy.

[Stav průvodce: data, kopie a rovnost](mobile/pruvodce-stav-a-rovnost.md): všech devět deklarací, 14 polí, 11 konstant a odlišení paměti od ukládání.

[Prázdný stav obrazovky a akce](mobile/prazdny-stav-a-akce.md): pět úplných smluv, devět polí, nullable tlačítka a šest skutečných callerů.

[Prostřiky a přiřazené dávky ve výpisu](mobile/prostriky-ve-vypisu.md): devět úplných kontraktů, nullable součet, limity výřezu a dočasná viditelnost.

[LibreLinkUp: hodnota, jednotka a čas](mobile/libre-linkup-hodnota-a-cas.md): devět úplných kontraktů, DTO pole, číselné větve a přesný výklad timestampu.

[Diagnostické připojení Libre 2 Plus a Libre 3](mobile/diagnostika-libre-ble-pripojeni.md): 28 caller a callback kontraktů, nullable podklady, UI stav a oddělené uložení.

[Debug: Libre 3, NFC a pero](mobile/debug-libre3-nfc-a-pero.md): 36 kontraktů, typed callbacky, stavové efekty a fyzické mazání po potvrzení.

[Sdílené ovládací prvky a řádky](mobile/sdilene-ovladace-a-radky.md): 23 úplných kontraktů, výchozí hodnoty, callbacky a rozdíl mezi vzhledem a akcí.

[Platformní připravenost a polling](mobile/platformni-pripravenost-a-polling.md): 16 úplných kontraktů, transportní bool, oprávnění a typed callbacky.

[Redakce technického textu a log čtení pera](mobile/logy-redakce-a-cteni-pera.md): 18 úplných kontraktů, regex callbacky, preferences a meze maskování.

[Uvítání, jazyk a podklady checklistu](mobile/pruvodce-uvitani-jazyk-a-stav.md): 18 aktivních jednotek, přesné typy a jedna výslovně historická inventární identita.

[CGM: relace, start a stáří údaje](mobile/cgm-relace-start-a-stari.md): 22 úplných kontraktů, epochy, rozhodnutí startu a vysvětlení zobrazení.

[Místní schéma glykémie a synchronizační fronty](mobile/cgm-a-synchronizacni-schema.md): všech 26 deklarací, identity, čas, nullable metadata a skutečné výchozí hodnoty.

[Syntetické CGM a sdílené datové typy](mobile/synteticky-cgm-a-sdilene-typy.md): 37 jednotek, stream, životní cyklus, companiony a oddělené běžné prezentační helpers.

[IOB časová osa a informační upozornění](mobile/iob-casova-osa-a-upozorneni.md): všech 29 rozhraní, datových objektů, poznámek a lokálních podmínek s konkrétními příklady.

[Jídelní klient, repository a štítky dávky](mobile/jidlo-klient-a-stitky.md): 26 individuálních kontraktů, DTO parsery, návratové typy a odlišné chybové větve.

[Místní schéma jídel a kategorií](mobile/jidla-kategorie-schema.md): všechny tabulkové deklarace, nullable údaje, výchozí hodnoty a odlišení katalogu od událostí.

[Garmin: kompatibilní token UI a sloty Přehledu](mobile/garmin-token-ui-a-sloty.md): 35 jednotek, typované callbacky, nullable stav a chybějící hodnoty.

[Téma aplikace a design tokeny](mobile/tema-a-design-tokeny.md): všech 21 jednotek, 54 vlastněných konstant, šest stavových resolverů a typografické helpery.

[Kontrakt pera: typy, dávka a adaptéry](mobile/pero-kontrakt-typy-adaptery.md): úplné smlouvy 18 jednotek, DTO a rozdíl mezi stubem a NFC delegováním.

[Libre 2 Plus BLE: fragmenty a laboratorní diagnostika](mobile/libre2plus-ble-fragmenty-a-lab.md): 37 jednotek, stavová pole a typované callbacky.

[Legenda grafu, TIR, velká glykémie a stavový štítek](mobile/prehled-ui-legenda-tir-hodnota-stitek.md): 31 úplných karet čtyř malých UI modulů včetně hit regionu a přesných callerů.

[Události a stav hlavního Přehledu](mobile/dashboard-udalosti-a-stav.md): 37 úplných karet datových kontraktů, všechna pole, nullable kopírování a konkrétní příklady.

[Cílové rozmezí a trendové prahy v průvodci](mobile/pruvodce-cile-a-trendove-prahy.md): 25 úplných karet obou kroků, převodů, posuvníků a obnovy.

[Libre 3 NFC: adaptéry a metadata](mobile/libre3-nfc-adaptery-a-metadata.md) propojují Dart kontrakty s odděleně popsanými nativními operacemi a výsledkovými modely.

[Libre 3 NFC: orchestrace a odpovědi](mobile/libre3-nfc-orchestrace-a-odpovedi.md) doplňují zbylé aktivační toky, parser, lokální helpery a kompozitní mapu driveru.

[Libre 3 BLE: pasivní a multi průchody](mobile/libre3-ble-pasivni-multi.md) doplňuje samostatný základní tok o úplné experimentální větve a jejich callbacky.

[Libre 3 BLE: základní tok, stav a odpojení](mobile/libre3-ble-zakladni-tok.md): laboratorní discovery, snapshoty a meze úklidu; samostatně od cloudového CGM.

[Všech 32 CGM kontraktů, zdrojových deklarací a továren](mobile/cgm-kontrakty-zdroje-registr.md): abstraktní smlouvy, DTO a meze implementace.

[Vývojářská diagnostika: počty, synchronizace a surový export](mobile/debug-pocty-sync-export.md) — 24 vlastních jednotek s konkrétními ručními příklady; omezený okruh velké debug stránky.

[Poslední bolus pod IOB](mobile/posledni-bolus-radek.md): celý místní časový řádek, jeho stavy a omezený DAO výběr.

[Korekční upozornění: box a skrytí rad](mobile/korekcni-upozorneni-box.md) — texty, podmínky viditelnosti a samostatné funkce i callbacky.

[Sestavení závislostí mobilu](mobile/sestaveni-zavislosti.md): všech třináct vlastních funkcí a callbacků a úplná tabulka ručních registrací.

[gb.ps1: vyhodnocení Flutter testů a nulových počtů](provoz/gb-flutter-testy.md) — jedna současná funkce a její caller, statický přezkum bez spuštění testů.
[gb.ps1: celý vývojářský obal a jeho helpery](provoz/gb-vyvojarsky-obal.md) — volby příkazů, souběh, ticho logů, návraty, kontrola generovaných lokalizací (RUN9-L10N) a dvě historické nepřítomné deklarace bez spuštění.
[Veřejný export: hlídky RUN9](provoz/verejny-export-run9.md) — allowlist, náhrady, tripwire T20 a T27, darovací adresa mimo export, ruční kontrola snímků návodů T22 (13. 11. 2026) a schválené cesty T26 (18. 11. 2026).

[Mobilní R‑1 a MD‑2 až MD‑6: 27 změněných nebo chybějících symbolů](mobile/mobilni-ochrany-r1-md.md).

[Syai: úplná reference obrazovky a ovládací karty — 39 jednotek](mobile/syai-obrazovka.md).

[Podpora příjmu Syai na serveru](mobile/syai-server-podpora.md): všech deset jednotek, tři stavy odpovědi, cache a přesné meze potvrzení.

[Migrace 0031–0035 — deset funkcí, 22 polí a devět constraints/indexů](backend/migrace-indexy-alerty-snimky-0031-0035.md).

[Migrace 0026–0030 — deset funkcí, úplné schéma, extension a SQL backfill](backend/migrace-potraviny-korekce-vazby-0026-0030.md).

[Migrace 0021–0025 — deset funkcí a úplný katalog schématu](backend/migrace-sacharidy-oura-profil-tlak-0021-0025.md).

[První migrace 0001–0005: všech deset funkcí](backend/migrace-zaklad-0001-0005.md) a [134 polí, omezení a příklady](backend/migrace-zaklad-schema-0001-0005.md).

[Migrace wearables a IOB 0006–0010 — 10 funkcí a úplný katalog schématu](backend/migrace-wearables-iob-0006-0010.md).

[Migrace 0011–0015 — všech deset funkcí a úplný katalog schématu](backend/migrace-vysledku-a-profilu-0011-0015.md).

[Migrace 0016–0020 — všech deset funkcí, sloupcové deklarace a přesné DDL pořadí](backend/migrace-typ-inzulinu-protokoly-0016-0020.md).

[Navigace záložek — 24 identit](mobile/navigace-zalozek-a-navrat.md) · [Pole, role a neprovedené scénáře](mobile/navigace-zalozek-pole-a-priklady.md).

[Menu mobilu — všech 34 deklarací, parametry a role](mobile/menu-rozcestnik.md).

[Starší WizardPage — 84 identit](mobile/pruvodce-starsi-stranka.md) · [Sdílený WizardCubit — 25 identit](mobile/pruvodce-sdileny-cubit.md) · [Pole, role a neprovedené scénáře](mobile/pruvodce-v1-pole-a-callbacky.md).

[Synchronizace časového pásma: všech 39 jednotek a dialog změny pásma](mobile/synchronizace-casoveho-pasma.md).

[Start mobilní aplikace](mobile/start-aplikace.md): pořadí inicializace, první synchronizace a čtrnáct samostatných funkcí či callbacků; původní callback příchozího odkazu má zachovanou vlastní referenci.

[Jednotky a desetinný oddělovač v mobilu](mobile/jednotky-a-desetinna-carka.md): čtyři funkce a vnořený callback; samostatně konstanta převodu.

[Migrace parametrů a odhadů IOB 0101–0102: všech šest funkcí a schéma](backend/migrace-iob-0101-0102.md).

[Migrace jídel a bolusu 0095–0100: 20 funkcí a pole](backend/migrace-jidla-bolus-0095-0100.md).

[Migrace 0090–0094: 17 funkcí, schéma a parametry](backend/migrace-korekce-idempotence-0090-0094.md).

[Migrace původu údajů 0086–0089: všech 12 funkcí a čtyři schémová pole](backend/migrace-puvod-0086-0089.md).

[Migrace wearables 0077–0085: všech 23 funkcí, pole, defaulty a návrat schématu](backend/migrace-wearables-0077-0085.md).

[NovoPen NFC driver, konfigurace a identita dávek](mobile/novopen-nfc-driver.md): 36 deklarací a callbacků, dvě konstanty kroku, vstupní formáty a hranice následného importu.

[Texty pera: ruční ID a chyby NFC](mobile/pero-texty.md): čtyři definice `pero_texty.dart` v současném kódu repozitáře (nevydáno).

[Úložiště neznámých dávek z pera: všech 24 definic](mobile/pero-nezname-davky.md).

[Oura připojovací obsah: všech 38 jednotek, 14 polí a 9 parametrů](mobile/oura-pripojovaci-dlazdice.md).

[Místní DB — 36 jednotek](mobile/mistni-databaze.md) · [klíč — 21](mobile/databazovy-klic.md) · [karanténa — 13](mobile/databazova-karantena.md) · [obnova storage — 5](mobile/obnova-zabezpeceneho-uloziste.md).
[Neodeslané záznamy: úplná reference 138 symbolů](mobile/neodeslane-prenos.md) · [technický průchod](../technika/neodeslane-prenos.md).

[Rozvržení Přehledu: 40 deklarací modelu/úložiště](mobile/prehled-rozlozeni-model-a-uloziste.md) · [32 deklarací editoru a callbacků](mobile/prehled-rozlozeni-editor.md).

[Průvodce — připojení CGM](mobile/pruvodce-pripojeni-cgm.md) · [volby nositelností](mobile/pruvodce-nositelnosti.md).

[Volba CGM a první zobrazená hodnota](mobile/pruvodce-cgm-volba-a-prvni-hodnota.md): úplné karty obou UI modulů, callbacků, persistence a výběru vzorku.

## Průvodce — profil a shrnutí

[Profil: všech 67 definic](mobile/pruvodce-profil.md) · [Shrnutí: všech 42 definic](mobile/pruvodce-shrnuti.md) · [33 polí a 39 callback rolí](mobile/pruvodce-profil-shrnuti-pole.md). Původní ID a úspěšná AST zůstávají zachované, nový běh aplikace se netvrdí.

[Vlastní nativní změny health](android/health-fork.md) · [Původ a zachované identity převzaté knihovny](android/health-upstream.md).

[Hlavní rozcestník](../README.md) · [Technická příručka](../technika/README.md) · [API](../api/README.md)

Reference navazuje na uživatelské scénáře. Popisuje odpovědnost modulů, konkrétní metody, jejich vstupy, výstupy, chyby a volající. Identifikátor `SYMBOL-…` propojuje popis s inventářem daného zdrojového snímku; číslo řádku se nepovažuje za trvalou identitu.

| Modul | Scénář | Reference |
|---|---|---|
| Celý mobilní Přehled a obnova karet | [Čtení, obnova a chyby](../uzivatel/prehled-obnova-a-karty.md) | [323 jednotek, pole a kontext](mobile/prehled-reference.md) |
| Formát a hromadný import katalogu | [Návod](../uzivatel/import-katalogu.md) | [24 symbolů schémat](backend/katalog-format.md), [7 symbolů importu/exportu](backend/katalog-import.md) |
| Diagnostika historie a B+ | [Účel, okna a interpretace](../provoz/diagnostika-historie.md) | [4 SQL soubory a 20 výpočetních částí](backend/diagnostika-historie.md) |
| Informační web a odběr | [Návod](../uzivatel/informacni-web.md), [API](../api/web-odber.md) | [31 běhových funkcí](web/informacni-web.md), [21 funkcí šablon a kontroly](web/sablony-a-kontrola.md), [43 testů a helperů](web/testy.md), [7 funkcí správních skriptů](web/provozni-skripty.md), [konfigurace a soubory](web/konfigurace-a-soubory.md) |
| Ruční glykémie a nové popisky | [Deník](../uzivatel/rucni-glykemie-v-deniku.md) | [16 vybraných mobilních symbolů](mobile/rucni-glykemie-a-texty.md) |
| Příjem jídla po smazání předlohy | [Synchronizace](../api/sync.md) | [3 vybrané symboly příjmu](backend/prijem-jidel.md) |
| Doplnění rozpadu historických dávek | [Provozní výklad](../provoz/doplneni-rozpadu.md) | [9 symbolů skriptu](backend/skript-rozpadu.md) |
| Jazyk a číselné popisky reportu | [Jednotky a překlady](../technika/jazyk-reportu.md) | [18 symbolů](backend/jazyk-reportu.md) |
| Inicializátor jazykového balíčku | [Dvouřádkový modul](backend/jazykovy-balicek-inicializator.md) | Jeden LOCAL modul s docstringem, bez vlastních callable |
| Místní fronta, nové odeslání a jeho vysvětlení | [Technický průchod](../technika/fronta-a-opakovani.md) | [57 symbolů fronty/služby](mobile/fronta-synchronizace.md), [56 symbolů UI](mobile/sync-pozornost.md) |
| Korekce a čekající dávka z pera | [Párování](../technika/korekce-a-pero.md) | [64 symbolů obou mobilních modulů](mobile/korekce.md) |
| Důvod nabídky a totožnost historie | [Technický výklad](../technika/historie-jidla-a-nabidka.md) | [4 serverové funkce](backend/historie-nabidky.md), [16 mobilních symbolů](mobile/historie-jidla.md) |
| Rozpad historické dávky | [Matematika a současné použití](../medicina/rozpad-historicke-davky.md) | [10 čistých pomocníků](backend/rozpad-historie.md) |
| Protokoly jídel a druhý vzestup | [Vznik a stav protokolu](../technika/protokol-jidla.md) | [62 symbolů](backend/protokoly-jidel.md) |
| Úplná přestavba historie | [Provozní postup a hranice](../provoz/prestavba-historie-jidel.md) | [26 symbolů skriptu](backend/skript-prestavby.md) |
| Přestavba historie jídel | [Výběr, reset, chyby a týdenní úloha](../technika/prestavba-historie-jidel.md) | [29 symbolů obou modulů](backend/prestavba-jidel.md) |
| Příjem a správa inzulinu | [Osm API operací](../api/insulin.md) a [označení druhé dávky](../uzivatel/pizza-oznaceni.md) | [31 symbolů čtyř modulů](backend/insulin.md) |
| Synchronizace a změnový feed | [Čtyři API operace](../api/sync.md) a [princip přenosu](../technika/feed-zmen.md) | [46 symbolů v pěti souborech](backend/sync.md) |
| Příjem a historie glykémie | [Výklad obou operací](../api/glucose.md) | [33 symbolů v šesti souborech](backend/glucose-ingest.md) |
| Reportové porovnání CGM | [Výklad](../medicina/porovnani-cgm.md) | [12 symbolů](backend/cgm-porovnani.md) |
| Kvalita a priorita CGM | [Výklad](../technika/cgm-zdroje-a-kvalita.md) | [48 symbolů](backend/cgm-zdroje.md) |
| Domácnost, pozvánky a první správce | [Technický průchod](../technika/domacnost-pozvanky-a-prvni-spravce.md), [API](../api/domacnost.md), [provoz](../provoz/prvni-spravce-a-pozvanky.md) | [30 nových symbolů](backend/domacnost-pozvanky.md) · [instalační kód prvního správce](backend/instalacni-kod.md) |
| Syai: nastavení, živost, záchrana a texty | [Výklad](../technika/syai-nastaveni-a-texty.md) | [24 symbolů nastavení](mobile/syai-nastaveni.md) · [2 textové symboly](mobile/syai-texty.md) |
| Syai v telefonu: broadcast, souborová fronta a místní přenos | [Technický průchod](../technika/syai-prijem-a-fronta.md) | [15 karet Android receiveru, v repozitáři 17](android/syai-broadcast-prijem.md), [27 karet čtení z Health Connect (od APK 1.46.0+60), v repozitáři 57](android/syai-health-connect.md), [62 karet mobilní fronty a přenosu](mobile/syai-fronta-a-prenos.md) |
| Syai: heuristické ověření a informativní varování | [Technický průchod](../technika/syai-varovani.md) | [Úplná reference 16 symbolů](mobile/syai-varovani.md) |
| Párování dávek | [Výklad](../technika/parovani-davek.md) | [16 symbolů](backend/parovani-davek.md) |
| Přehled před ručním převázáním | [Jídla, dávky a volní kandidáti](provoz/prehled-jidel-a-davek-pro-prevazani.md) | Čtyři funkce a modul; filtry, časové okno, kategorie a pouze čtecí tok bez běhu |
| Doplnění snapshotu sacharidů u dávky | [Zdrojový provozní kontrakt](provoz/backfill-snapshotu-jidla.md) | Dvě funkce a modul; dry-run, časové podmínky, počítadla a commit/rollback bez běhu |
| Invalidace výsledků | [Výklad](../technika/prepocty-po-zmenach.md) | [30 symbolů](backend/invalidace.md) |
| Ruční převázání jídel a dávek | [Zdrojový kontrakt pevného plánu](provoz/rucni-prevazani-jidel-a-davek.md) | Tři funkce, vnořený klíč a modul; odlišné filtry MOVE/LINK, dry-run a commit bez běhu |
| Router IOB | [Výklad šesti operací](../api/iob.md) | [19 symbolů](backend/iob-api.md) |
| Výpočet IOB | [Výklad](../technika/iob-timeline.md) | [15 symbolů](backend/iob-timeline.md) |
| Náběh IOB nanečisto | [Výklad](../technika/iob-nabeh.md) | [39 symbolů](backend/iob-nabeh.md) |
| Parametry IOB | [Výklad](../technika/iob-parametry.md) | [33 symbolů](backend/iob-parametry.md) |
| Model A-v 2 wearable ablace | [Výklad](../vyvoj/model-a-wearable.md) | [68 symbolů](backend/model-a-wearable.md) |
| Model A robustnost | [Výklad](../vyvoj/model-a-nocni.md) | [11 symbolů](backend/model-a-nocni.md) |
| Model C relativní pořadí | [Výklad](../vyvoj/model-c-relativni.md) | [17 symbolů](backend/model-c-relativni.md) |
| Model C IOBP 2 | [Výklad](../vyvoj/model-c-iobp2.md) | [15 symbolů](backend/model-c-iobp2.md) |
| Model C CLVer | [Výklad](../vyvoj/model-c-clver.md) | [13 symbolů](backend/model-c-clver.md) |
| Model C čtyři potvrzovací kohorty | [Výklad](../vyvoj/model-c-nove-potvrzeni.md) | [17 symbolů](backend/model-c-nove-potvrzeni.md) |
| Model C noční PSO 3/PSO 4 | [Výklad](../vyvoj/model-c-nocni-pso.md) | [12 symbolů](backend/model-c-nocni-pso.md) |
| Model C kalibrační výzkum | [Výklad](../vyvoj/model-c-m3-v2.md) | [33 symbolů](backend/model-c-m3-v2.md) |
| Model C M 3 | [Výklad](../vyvoj/model-c-m3.md) | [26 symbolů](backend/model-c-m3.md) |
| Model C M 2 | [Výklad](../vyvoj/model-c-m2.md) | [17 symbolů](backend/model-c-m2.md) |
| Model C M 1 a M 1-v 2 | [Výklad](../vyvoj/model-c-m1.md) | [29 symbolů](backend/model-c-m1.md) |
| Model C M 0 | [Výklad](../vyvoj/model-c-m0.md) | [8 symbolů](backend/model-c-m0.md) |
| Model B timing experiment | [Výklad](../vyvoj/model-b-timing-track.md) | [43 symbolů](backend/model-b-timing-track.md) |
| Model B dávkový simulátor | [Výklad](../vyvoj/model-b-simulator-track.md) | [24 symbolů](backend/model-b-simulator-track.md) |
| Model B TN 12/CLVer/D 1 NAMO | [Výklad](../vyvoj/model-b-tn12.md) | [16 symbolů](backend/model-b-nove-kohorty.md) |
| Model B makro experiment | [Výklad](../vyvoj/model-b-makro-experiment.md) | [20 symbolů](backend/model-b-makro-experiment.md) |
| Model B L 2 audit | [Výklad](../vyvoj/model-b-l2-audit.md) | [36 symbolů](backend/model-b-l2-audit.md) |
| Model B F 1/F 2/F 3 | [Výklad](../vyvoj/model-b-tri-faze.md) | [36 symbolů](backend/model-b-tri-faze.md) |
| Model B M 1 | [Výklad](../vyvoj/model-b-m1.md) | [20 symbolů](backend/model-b-m1.md) |
| M 0 orchestrace a exportní hlavička | [M 0](../vyvoj/model-b-m0.md), [export](../vyvoj/osobni-vyzkumny-export.md) | [30 symbolů](backend/model-b-m0.md) |
| Externí CGM adaptér | [MetaboNet a ShanghaiT 1 DM](../vyvoj/externi-vyzkumna-data.md) | [22 symbolů](backend/metabonet.md) |
| Makroživiny, audit nízkých úseků a v 2 B | [Odhad živin](../medicina/model-b-makroziviny.md), [průzkumné varianty](../medicina/model-b-explorace.md) | [39 symbolů](backend/model-b-explorace.md) |
| Timing a simulátor B | [Načasování](../medicina/model-b-timing.md), [simulace](../medicina/model-b-simulator.md) | [31 symbolů](backend/model-b-timing-simulator.md) |
| Volitelný kontext B | [Výpočty a čas](../medicina/model-b-kontext.md) | [28 symbolů](backend/model-b-kontext.md) |
| Osobní a veřejné adaptéry B | [Výklad](../vyvoj/model-b-data.md) | [33 symbolů](backend/model-b-data.md) |
| Rizikové příznaky a klasifikátory C | [Výklad a výpočty](../medicina/model-c-riziko.md) | [27 symbolů](backend/model-c-riziko.md) |
| Kontrakty B/C a observační baseline B | [Model B](../medicina/model-b-kontrakt.md), [model C](../medicina/model-c-kontrakt.md) | [55 symbolů](backend/model-bc-kontrakty.md) |
| Veřejné datové adaptéry a výzkumné IOB | [Výklad](../vyvoj/model-a-data.md) | [40 symbolů](backend/model-a-data.md) |
| Kvantily a kalibrace modelu A | [Výklad](../medicina/model-a-kalibrace.md) | [31 symbolů](backend/model-a-kalibrace.md) |
| Výzkumné vzorky a populační backtest | [Výklad](../medicina/model-a-vyzkum.md) | [73 symbolů](backend/model-a-vyzkum.md) |
| Offline M 4 a tvorba balíku modelu A | [Výklad](../medicina/model-a-hodnoceni.md) a [vývoj](../vyvoj/model-a-artefakty.md) | [34 vlastních symbolů](backend/model-a-hodnoceni.md) |
| Model A, kontrakt CGM, příznaky a shadow | [Modelová karta](../medicina/model-a.md) a [běhový tok](../technika/model-a.md) | [110 vlastních symbolů](backend/model-a.md) |
| Všechny ORM modely a jejich pomocné funkce | [Datový model](../technika/data/README.md) | [86 vlastních symbolů](backend/modely.md) |
| Odhad ISF, výběr, ICR a TDD | [Matematická karta](../medicina/isf.md) | [50 symbolů odhadu a navazujících funkcí](backend/isf.md) |
| Hesla, šifrování, limity a autentizace | [Přístup a ochrana dat](../technika/bezpecnost.md) | [44 bezpečnostních symbolů](backend/bezpecnost-zaklad.md) a [74 symbolů autentizace/resetu/pozvánek](backend/autentizace.md) |
| Start, nastavení, DB, seed, zámky, úlohy a storage health | [Životní cyklus serveru](../technika/start-serveru.md) | [Všech 68 symbolů devíti modulů](backend/zivotni-cyklus.md) |
| Hranice čtyř backendových modulů | [Krátká reference bez běhu](backend/hranice-balicku-a-cors.md) | `cors.py` (od 17. 11. 2026 smazaný) a tři prázdné `__init__.py`, čtyři LOCAL položky, žádné vlastní funkce |
| Fronta a průběh tvorby reportu | [Vydání reportového odkazu](../uzivatel/report-a-sdileni.md) | [Report jobs — všechny symboly modulu](backend/report-jobs.md) |
| Mobilní HTTP klient a modely statistik | [Prohlížení statistik](../uzivatel/statistiky.md) | [Statistická služba a modely — oba celé soubory](mobile/statistiky-klient.md) |
| Vyhodnocení provozu pacientů | [Pacienti v dohledu](../dohled/pacienti.md) | [Všech 24 symbolů patient_ops_service](backend/dohled-pacientu.md) |

Tento index se během zpracování rozšiřuje. Počet aktivních významových karet se vede v datované interní evidenci; tento rozšiřovaný index není deklarací úplnosti celé implementace. Samostatná interní evidence udržuje jmenovatel inventáře, důkazy kontroly a dosud nepopsané části.

- [Služby katalogu a kategorií](backend/katalog-sluzby.md) — 20 vlastních symbolů.
- [Ukládání katalogu a kategorií](backend/katalog-uloziste.md) — 23 vlastních symbolů.
- [HTTP katalogu a kategorií](backend/katalog-routery.md) — 26 vlastních symbolů.

- [Výživa události a souhrn dne](backend/vyziva-snimky.md) — sedm čistých helperů a tři symboly denního API.
- [Schémata záznamu jídla](backend/udalosti-jidel-format.md) — osm symbolů včetně časových validátorů.
- [Služba záznamů jídel](backend/udalosti-jidel-sluzba.md) — čtrnáct symbolů včetně přestaveb.
- [SQL záznamů jídel](backend/udalosti-jidel-sql.md) — dvanáct symbolů včetně odvozených dat.
- [HTTP záznamů jídel](backend/udalosti-jidel-api.md) — jedenáct symbolů a devět operací.

- [Úložiště fotografií a dokumentů](backend/uloziste-souboru.md) — 19 vlastních symbolů včetně rozpoznání hlaviček.


[Laboratoř a dokumenty — server](backend/laboratore.md): úplný výklad 23 symbolů routeru a katalogu.


[Laboratorní klient a repository](mobile/laboratore-klient.md) a [celá Karta pacienta](mobile/laboratore-obrazovka.md): 116 mobilních symbolů, včetně validátorů a lokálních callbacků.

- [Serverový profil a měření](backend/profil-a-mereni.md) — 43 symbolů; [mobilní klient a stav profilu](mobile/profil-klient-a-stav.md) — 17 symbolů.

- [Celá obrazovka pacientského profilu](mobile/profil-obrazovka.md) — 80 symbolů a 58 izolovaných kontrol vybraných metod.

- [Formulář krevního tlaku](mobile/tlak-formular.md) — všech 21 symbolů a 54 izolovaných kontrol validace, barev a ukládání.

- [Trendy HbA 1 c a váhy](mobile/trendy-hba1c-vahy.md) — 37 symbolů a 36 kontrol přípravy grafu, načítání a přidávání.

- [Místní historie měření: DAO a tabulky](mobile/mereni-dao-a-tabulky.md) — všech 142 symbolů šesti modulů.

- [Aktivní účet a generace relace](mobile/ucet-scope.md) — cache identity, perzistence a ochrana asynchronních operací.

- [Zdroje dat: model, klient a rady](mobile/zdroje-klient.md) — 24 symbolů a 71 kontrol.
- [Zdraví & wearables: celý rozcestník](mobile/zdravi-hub.md) — 64 symbolů včetně načtení, dialogů a změn voleb.

- [Cache záměrů a předání kartám](mobile/zdroje-cache-a-karty.md) — 29 symbolů a 44 izolovaných kontrol.
- [Tichá upozornění zdrojů](mobile/zdroje-upozorneni.md) — 32 symbolů a 66 kontrol původních pravidel.

- [Mobilní výběr CGM](mobile/priority-cgm.md), [synchronizace a identita](mobile/priority-sync-a-identita.md), [katalog metrik](mobile/priority-katalog.md) a [obrazovka priorit](mobile/priority-ui.md) — 147 symbolů sedmi celých modulů.

- [Celá obrazovka priority CGM](mobile/priority-cgm-obrazovka.md) — 20 symbolů a 13 kontrol asynchronního načítání a změny.

- [Rozcestník senzorů a formulář ruční glykémie](mobile/cgm-hub-a-rucni-mereni.md) — 26 symbolů a 18 izolovaných kontrol.

- [Obnova nastavení a banner v telefonu: 50 symbolů](mobile/obnova-nastaveni.md)
- [Serverové uložení nastavení: 8 symbolů](backend/app-settings.md)

- [Úklid účtu: všech 12 symbolů](mobile/uklid-uctu.md)

- [Mobilní přihlášení: 48 symbolů sedmi modulů](mobile/prihlaseni.md)

- [Síťová vrstva a generace požadavků](mobile/sitova-vrstva.md)
- [Verze a aktualizační brána](mobile/verze-a-aktualizace.md)
- [HTTP diagnostika a konflikty](mobile/http-telemetrie.md)

- [Celá přihlašovací obrazovka](mobile/prihlaseni-obrazovka.md) — 50 symbolů.
- [Kořen aplikace a tři aktualizační prvky](mobile/aktualizace-obrazovky.md) — 52 symbolů.

- [Registrace a reset hesla](mobile/registrace-a-reset.md) — aktuální household rozšíření zachovává staré karty a přidává 14 nových identit.
- [Mobilní domácnost a pozvánky](mobile/domacnost-a-pozvanky.md) — 56 nových jednotek deep linku, klienta a správcovské stránky.
- [Vynucené odhlášení a výklad chyb](mobile/odhlaseni-a-chybove-hlasky.md) — 13 symbolů.

- [Účtový klient a celá obrazovka identity](mobile/ucet-identita-heslo.md) — 41 symbolů.

- [Místní nastavení a pomocný stav](mobile/mistni-nastaveni.md)
- [Nastavení automatického prostřiku](mobile/nastaveni-prostriku.md)
- [Živý vzhled a jeho ovladače](mobile/vzhled-a-notifier.md)
- [Náhledy akcentu podle jasu](mobile/vzorky-akcentu-podle-jasu.md): pět změněných UI smluv a typy builderů.
- [Světlé varianty palet](mobile/palety-pro-svetly-vzhled.md): čtyři zdrojové role, typy, konstanty a volba podle jasu.

- [SettingsCubit a SettingsState](mobile/nastaveni-stav.md)

- [Nerušit a alarmový kanál: Dart a Kotlin](mobile/alarm-dnd.md)

- [Celá obrazovka Nastavení](mobile/nastaveni-obrazovka.md)
- [Přesné budíky a potvrzení odhlášení](mobile/nastaveni-systemove-dialogy.md)

- [Změny U 4: datum, texty a importní helpery](mobile/u4-texty-a-import.md)

- [Mobilní IOB: výpočet a parametry](mobile/iob-vypocet-parametry.md) — 29 symbolů.
- [Mobilní IOB: cache a API klienti](mobile/iob-klienti-cache.md) — 52 symbolů.

- [Celá obrazovka parametrů IOB](mobile/iob-nastaveni-obrazovka.md) — 62 symbolů.
- [Informační karta náběhu](mobile/iob-nabeh-karta.md) — 5 symbolů.

- [Automatické prostřiky a ovladač](mobile/pera-prostriky.md) — 21 symbolů.
- [Záloha konfigurací per](mobile/pera-zaloha.md) — 21 symbolů.
- [Mapování podtypu pera](mobile/pera-podtyp-klient.md) — 10 symbolů.
- [Barva pera](mobile/pera-barvy.md) — 15 symbolů.

- [Server per: konfigurace a podtypy](backend/pera-konfigurace-a-podtypy.md) — úplná reference 16 symbolů.

- [Moje data: klient](mobile/moje-data-klient.md) a [celá obrazovka a dialogy](mobile/moje-data-obrazovka.md) — všech 71 symbolů a 77 izolovaných kontrol.

- [Vlastní data: serverová služba a router](backend/vlastni-data.md) — všech 43 symbolů.

- [Potlačení a artefakty](backend/training-suppression.md), [deník a pseudonymy](backend/denik-odvolani.md), [CLI deníku a datasetu](backend/denik-a-dataset-cli.md) — 24 symbolů, 87 izolovaných kontrol.

- [Katalog souhlasů](backend/souhlasy-katalog.md), [služba a repository](backend/souhlasy-sluzba.md), [lhůta](backend/souhlasy-lhuta.md), [router](backend/souhlasy-router.md) — 57 symbolů v šesti modulech.

- [Souhlasové brány](backend/souhlasy-brany.md), [deaktivace integrací](backend/souhlasy-integrace.md), [obnovení a agregace dohledu](backend/souhlasy-obnoveni.md) — dalších 18 symbolů, 62 izolovaných kontrol.

- [Diagnostické úložiště a výmaz](backend/diagnostika-vymaz.md) — 17 symbolů modelu, repository a odvolávacího úklidu; 86 izolovaných kontrol.

- Mobilní souhlasy: [klient, modely a repository](mobile/souhlasy-data.md), [obnova rozhodnutí](mobile/souhlasy-obnoveni.md), [připomínky](mobile/souhlasy-pripominky.md) — úplných 78 symbolů pěti modulů, 101 kontrol.

- Mobilní UI souhlasů: [správa a celé znění](mobile/souhlasy-obrazovky.md), [odvolání a dopady](mobile/souhlasy-odvolani.md), [pozastavení](mobile/souhlasy-pozastaveni.md) — 99 karet pěti celých modulů, 74 kontrol vybraných metod.

- Diagnostika: [dávkové chyby](mobile/telemetrie-chyb.md), [mobilní pády](mobile/hlaseni-padu.md), [ruční služba a UI](mobile/diagnostika.md), [server hlášení pádů](backend/hlaseni-padu.md) —95 karet,124 izolovaných kontrol.

- [Kontext zařízení](mobile/kontext-zarizeni.md) a [příjem diagnostiky na serveru](backend/diagnostika-prijem.md) — 41 úplných karet, 108 izolovaných kontrol a vazba na čtyři API operace.

- [Serverový sběrač chyb](backend/serverovy-sber-chyb.md) a [logování a redakce](backend/logovani-a-redakce.md) —58 úplných karet a 92 izolovaných kontrol.
- [Čtení uložených aplikačních chyb](provoz/cteni-ulozene-chyby.md) — dvě vlastní funkce a modulový kontext; časový výběr, dešifrovací rozhraní, výpis a meze redakce, source-only bez čtení skutečných logů.

- Události používání: [mobilní logger/DAO/tabulka](mobile/udalosti-aplikace.md) a [server/repository/kontrakty/migrace 0049](backend/udalosti-aplikace.md) —46 nových karet a 67 izolovaných kontrol.

- [Pravidelný úklid a jeho spouštěč](backend/uklid-dat.md) — 11 funkcí Pythonu, 4 funkce Bash a 133 izolovaných kontrol.

- [Plánovaný sběr integrací](backend/sber-planovane-ulohy.md) — 16 karet a 112 kontrol, včetně hranic hlášení a skutečných SQL filtrů aktivních účtů.

- [Monitory přepočtů a výsledků](backend/prepocty-monitory.md) — deset karet a 69 kontrol, samostatné služby a agregace chyb až po všech účtech.

- [Serverové alerty](backend/alerty-server.md) — 16 karet dvou monitorů a tří API operací; 91 izolovaných kontrol.

- [Zpětné výsledky upozornění a dávky](backend/zpetne-vysledky.md) — 24 karet a 130 izolovaných kontrol původních modulů.

- [Proaktivní služba a API](backend/proaktivni-signaly.md) — 31 karet a 93 izolovaných kontrol, přesné meze SQL důkazu.

- [Proaktivní mobilní klient a cache](mobile/proaktivni-klient-cache.md) — 17 karet a 48 kontrol, včetně callbacků a změny generace.

- [Denní resolver wearables a API](backend/priorita-wearables.md) — 21 karet a 73 kontrol nad původní službou, modelem a routerem.

- [Registr wearables](backend/registr-wearables.md) — všech 57 funkcí/datových typů/callbacků a 77 kontrol; přesné meze databázového důkazu.

- [Serverové stavy zdrojů a API](backend/stavy-zdroju-api.md) — 11 karet,55 kontrol a úplný kontrakt GET/PUT.

- [Mobilní modely a klient denních wearables](mobile/denni-wearables.md) — 23 karet dvou úplných modulů, 44 izolovaných kontrol.

- [Zobrazení denních wearables](mobile/denni-prehled-wearables.md) — celý modul, 53 karet; 48 kontrol view-modelu a načítání, render pouze staticky.

- [Modely Garminu a Health Connectu](mobile/garmin-hc-modely.md) —29 karet,69 kontrol, oba celé moduly.

- [Stránka Zdraví & Aktivita](mobile/garmin-prehled.md) — 70 karet celého modulu, 63 izolovaných kontrol řízení a přípravy grafů.

- [Mobilní formát katalogu](mobile/katalog-format.md) — všech 52 symbolů; 98 kontrol čistého Dartu.

- [Potvrzení AI a katalogový payload](mobile/katalog-potvrzeni-sync.md) — šest vybraných symbolů synchronizace; 16 původních kontrol s paměťovými náhradami.

- [Místní potvrzení původu AI](mobile/puvod-ai-jidla.md) — pět funkcí, 35 původních kontrol.

- [Profil a stavy ChatGPT](mobile/chatgpt-profil-a-stavy.md) — 34 karet čtyř modulů, 55 izolovaných kontrol.

- [Přihlašovací služba ChatGPT a Cubit](mobile/chatgpt-prihlaseni.md) — 56 karet, 109 izolovaných kontrol.

- [Ověřovací moduly ChatGPT](mobile/chatgpt-overeni.md) — 41 karet, 81 kontrol s reálnou kryptografickou knihovnou a syntetickými klíči.

- [Aplikační notifier](mobile/app-settings-notifier.md) a [rozpis dávky](mobile/rozpis-davky.md) — živá nastavení, store, dlaždice a přesně vymezený výsek karty.

- [Datoví pomocníci asistenta](mobile/asistent-format-limit.md) — 90 karet sedmi celých aktuálních modulů, 158 izolovaných kontrol; síťové řízení a UI mají samostatnou revizi.

- [Služba asistenta katalogu](mobile/asistent-sluzba.md) — celý modul, 41 karet a 116 izolovaných kontrol řízení.

- [Připojení ChatGPT, logo a navigace](mobile/chatgpt-ui.md) — 43 karet tří celých modulů a 50 izolovaných kontrol.

- [Obrazovka asistenta](mobile/asistent-obrazovka.md) — 66 karet celého modulu, 71 kontrol řídicích metod s výslovnými náhradami prostředí.

- [Čísla a výživová pole](mobile/cisla-vyzivovy-formular.md) — 25 karet dvou celých modulů, 69 kontrol.

- [Model a klient pozdního vzestupu](mobile/pozdni-vzestup-model-klient.md) — 39 karet, 84 izolovaných kontrol.

- [Celý detail katalogového jídla](mobile/detail-jidla.md) — 100 karet, 74 kontrol řídicích metod a 19 serverových validačních kontrol.

- [Registrovaný legacy detail výskytu s CGM a IOB](mobile/detail-vyskytu-jidla-cgm-iob.md) — všech 45 zdrojových jednotek stránky, staticky a bez spuštění.

- [Repository osobního katalogu jídel](mobile/katalog-jidel-repository.md) — všech 16 zdrojových jednotek včetně mapovacích a transakčního callbacku, staticky a bez DB.

- [Klient a odpověď kalkulačky](mobile/kalkulacka-mobilni-kontrakt.md) — 80 nových karet, 158 izolovaných kontrol; celý soubor má s historií 85 karet.

- [Řízení mobilní kalkulačky](mobile/kalkulacka-rizeni.md) — všech 55 symbolů Cubitu a stavů,118 izolovaných kontrol.

- [Celá karta návrhu dávky](mobile/karta-navrhu.md) — 140 nových karet, osm dřívějších v rozpisu; celý soubor a 83 nových kontrol.

- [Dialog nesouladu ručního ISF](mobile/isf-nesouhlas-dialog.md) — všech 27 jednotek dialogu nad kartou návrhu; volby Smazat ruční, Upravit a Nechat.

- [Rychlé přidání](mobile/rychle-pridani.md) — 110 symbolů sedmi celých souborů a 100 izolovaných kontrol.

- [Mobilní výživové jádro](mobile/vyziva-jadro.md) — všech 45 symbolů.
- [Veřejné potraviny: klient a modely](mobile/potraviny-klient.md) — všech 16 symbolů.

- [Karta veřejné potraviny](mobile/karta-potraviny.md) — všech 37 symbolů a 62 izolovaných kontrol.

- [Denní karta výživy](mobile/karta-vyzivy-dne.md) — všech 20 symbolů a 46 izolovaných kontrol.

- [Obrazovka katalogu](mobile/katalog-obrazovka.md) — všech 91 symbolů a 70 izolovaných kontrol.

- [Importní stránka a Dart výběr JSON](mobile/import-obrazovka.md) — všech 76 symbolů a 95 izolovaných kontrol.

- [Detail výskytu jídla](mobile/vyskyt-jidla.md) — všech 66 symbolů a 76 kontrol původní logiky a datových úseků.

- [Obnovení a rozdíly katalogu](mobile/katalog-rozhodnuti.md) — 55 karet služby, dialogu a vybraných sync helperů.

- [Mobilní fotografie](mobile/fotografie.md) — všech 68 symbolů čtyřslužeb,160 izolovaných kontrol.

- [Nativní JSON picker](mobile/json-picker-android.md) — 17 částí Kotlinu a 81 kontrol na JVM.

- [SQL diagnostika O 146](backend/o146-diagnostika.md) — transakční obálka a pět agregací, staticky ověřeno.

- [Odhlášení U 7](backend/odhlaseni.md) — čtyři změněné/nové symboly,111 izolovaných kontrol.

- [Skener potravin a helper 503](mobile/skener-potravin.md) —21 karet a 88 izolovaných kontrol.

- [Agregace nenalezených potravin](backend/potraviny-nenalezeno.md) —19 symbolů a 112 izolovaných kontrol.

- [HTTP obsluha skenu U 7-1 b](backend/potraviny-sken.md) —32 kontrol původního handleru a tvaru chyby.

- [Vyhledávání potravin a zbývající routery](backend/potraviny-hledani.md) —26 karet,143 kontrol služby a 37 kontrol routerů.

- [Mobilní hledání potravin](mobile/hledani-potravin.md) — všech 38 symbolů, 75 kontrol vybraných původních těl.

- [Místní cache potravin](mobile/cache-potravin.md) — 30 symbolů, 55 kontrol skutečného Drift/SQLite se syntetickými daty.

- [Základní import veřejných potravin](backend/seed-potravin.md) — run_seed, 33 kontrol v oddělené paměťové databázi.
- [Označení slitého OFF katalogu k novému stažení](provoz/udrzba-sliteho-katalogu.md) — pět vlastních helperů a celý modul; náhled, záloha, zápis a meze obnovy bez provedené údržby.

- [BLS: načítání, generátor a importer](backend/bls-katalog.md) — všech 18 funkcí, 107 izolovaných kontrol.

- [Aplikační záloha](provoz/zalohy-aplikace.md) — pět funkcí a dvanáct logických úseků, 71 izolovaných kontrol.
- [Export datového dossieru](provoz/export-dossier.md) — oba vlastní helpery a celý shellový tok; přehled, jedenáct CSV, archivace a meze částečného selhání bez provedeného exportu.
- [Dodatečné šifrování uložených blobů](provoz/dosifrovani-ulozenych-blobu.md) — pět funkcí, režimy, databázové dávky, souborové zápisy a hranice částečného dokončení; pouze zdrojová reference bez běhu.

- [Plná a noční testovací brána](provoz/plna-brana.md) — 25 karet včetně vložené podmínky G 5, 72 izolovaných kontrol.

- [Příprava testovacích bran](provoz/priprava-bran.md) — osm helperů a dvě vstupní jednotky, 41 izolovaných kontrol.

- [API klient dohledu](dohled/api-klient.md) — všech 28 symbolů s izolovaným ověřením.

- [Router dohledu a vybrané helpery obálky](dohled/router-a-obalka.md) — 22 + 4 symboly, 129 izolovaných kontrol.

- [Stránka Potraviny v dohledu](dohled/potraviny-stranka.md) — tři vybrané webové symboly a pět jednotek šablony, ověřené syntetickým vykreslením.

- [Relace a konfigurace dohledu](dohled/relace-a-konfigurace.md) — úplná reference 16 symbolů.
- [Interaktivní založení nebo změna správce dohledu](provoz/zalozeni-spravce-dohledu.md) — dvě funkce a modulový životní cyklus, vstupní kontroly, změna existujícího účtu a meze potvrzení; bez běhu.

- [Přenos 90% intervalu Modelu A](backend/model-a-interval-90.md) — změněné funkce a celá migrace 0103.

- [Hlavní web dohledu](dohled/hlavni-web.md) — 68 symbolů; spolu se třemi kartami Potraviny úplné main.py.

- [Verzová pravidla dohledu](dohled/verze.md) — 16 funkcí a pět testů U 7; [117 řádků současné matice](dohled/matice-verzi.md).
- [Inicializátor balíčku aplikace dohledu](dohled/balicek-app-inicializator.md) — jeden pětiřádkový LOCAL modul, docstring a komentáře, bez vlastních callable.

- [Politika dohledu](dohled/pravidla.md) — celý modul, 19 symbolů a 102 izolovaných kontrol.

- [Provozní hlídač dohledu](dohled/hlidac.md) — celý alerting.py, 48 symbolů a 178 izolovaných kontrol.

- [Ovládání a trendy dohledu v prohlížeči](dohled/browser.md) — celý dashboard.js,34 symbolů a 97 izolovaných kontrol.

- [Společné šablony dohledu](dohled/spolecne-sablony.md) —22 jednotek a 121 kontrol původního Jinja vykreslení.

- [Grafy a exporty dohledu](dohled/grafy.md) —32 symbolů a 95 izolovaných kontrol konfigurace a CSV.

- Obsahové šablony dohledu: [Modely](dohled/models-stranka.md), [Provenance](dohled/provenance-stranka.md), [Studie](dohled/study-stranka.md) —21 jednotek/95 kontrol Jinja.

- [Stránka Chyby appky](dohled/errors-stranka.md) —12 jednotek a 63 kontrol původní šablony.

- [Stránka Účty a souhlasy](dohled/accounts-stranka.md) —16 jednotek a 94 původních Jinja kontrol.

- [Šablona Přehled](dohled/overview-stranka.md) — 20 logických jednotek a 108 původních Jinja kontrol.

- [Šablona Pacienti](dohled/patients-stranka.md) —25 jednotek včetně 5 maker a 116 Jinja kontrol.

- [Šablona Systém](dohled/system-stranka.md) —30 jednotek a 126 kontrol původního Jinja.

- [Serverové jádro dohledu](dohled/server-jadro.md) — 14 funkcí a 103 izolovaných kontrol.

- [Serverové sestavení Přehledu a Systému](dohled/server-system.md) — 15 symbolů a 57 izolovaných kontrol.

- [Serverové modelové karty](dohled/server-modely.md) — 8 funkcí a 56 kontrol včetně shody čtyř manifestů.

- [Serverové shadow metriky](dohled/server-shadow-metriky.md) — 8 funkcí a 79 číselných a stavových kontrol.

- [Serverové historie a agregáty](dohled/server-historie.md) — 13 symbolů a 63 izolovaných kontrol.

- [Serverové souhlasy a studie](dohled/server-souhlasy-studie.md) — 7 funkcí a 51 izolovaných kontrol.

- [Serverová čerstvost účtů a agregace chyb](dohled/server-ingest-chyby.md) — poslední čtyři symboly hlavní dohledové služby.

- [Garmin: čerstvost a odmítnutí](backend/garmin-dohledove-metriky.md) — 22 symbolů dvou celých pomocných modulů.

- [Čteče provozních potvrzenek](dohled/provozni-potvrzenky.md) — oba celé moduly, 19 symbolů a 140 izolovaných kontrol.

- [Reference testů intervalu Modelu A](backend/model-a-interval-90-testy.md) — 35 symbolů, statická kontrola bez nového běhu sady.

- [Pacientské zdroje](backend/pacientske-zdroje.md) — celý modul, 20 symbolů a 211 izolovaných kontrol.

- [Glykemická knihovna](backend/glykemicka-knihovna.md) a [hodinkové statistiky](backend/hodinkove-statistiky.md) — 34 symbolů, 165 izolovaných kontrol.

- [Jádro CGM epizod](backend/cgm-epizody.md) — 16 symbolů a 59 kontrol začátku, návratu, mezer, úrovní a prodloužení.

- [Statistické CGM API a stresový pomocník](backend/statistiky-cgm-api.md) — 15 symbolů a 48 izolovaných kontrol.

- [Statistiky jídel v API](backend/statistiky-jidla-api.md) — 14 symbolů a 61 izolovaných kontrol.

- [Statistiky: signály a trendy](backend/statistiky-signaly-trendy.md) — posledních 15 symbolů statistického routeru a 126 izolovaných kontrol.

- [Meal AUC a přepočty](backend/meal-auc.md) — celý modul 14 symbolů a 83 izolovaných kontrol.

- [České validační pomocníky](backend/validacni-hlasky.md) — celý modul 13 symbolů a 86 izolovaných kontrol.

- [Aktivita a glykémie](backend/aktivita-glykemie.md) — celá služba 22 symbolů, dva HTML helpery a 135 kontrol.

- [Platnost serverového přihlášení](backend/platnost-prihlaseni.md) — login, posuvná obnova, cookie, schéma a chyby zápisu.

- [Mobilní platnost přihlášení](mobile/platnost-prihlaseni.md) — datum, cookie fallback, trezor a oznámení odmítnuté obnovy.

- [Žlutý pruh platnosti přihlášení](mobile/prihlaseni-pruh.md) — načítání, životní cyklus a návrat z formuláře.
- [Vazby přihlášení a úklidu](mobile/prihlaseni-navaznosti.md) — router, oznámení, červené varování a změna účtu.

- [Nabídka plus: model, editor a akce](mobile/nabidka-akci.md) — dva úplné moduly a hlavní otevírací metoda se všemi callbacky.

- [Jádro rychlého jídla](mobile/rychle-jidlo-jadro.md) — úplné hledání, výživové pomocníky, writer a QuickAddState; importní ID.

- [Asistent: názvy a shoda](mobile/asistent-shoda-jidla.md) — aktuální změny požadavku, výsledku a služby.

- [Rychlé jídlo: úplné formuláře a předání](mobile/rychle-jidlo-obrazovky.md) — ruční zadání, kontrola AI a společná karta.

- [Celý tok Jídlo s AI](mobile/jidlo-s-ai.md) —25 karet; [AsistentPage](mobile/asistent-obrazovka.md) aktualizována na 69 karet U 8.

- [U 8: vstupy a karta](mobile/u8-predvyber-a-karta.md) —14 aktualizovaných či nových karet,25 izolovaných kontrol.

- [Web: současná nabídka a šablony](web/obsah-podcast-jidlo.md) — 15 karet, 23 událostních a 13 zdrojových kontrol.

- [Verze dohledu a jejich testy](dohled/verze.md) — 47 původních karet a [sedm karet U 12/D 2](dohled/verze-u12.md), 139 původních, 20 U 12 a 22 D 2 kontrol, matice 125 deklarovaných verzí.

- [Testy matice verzí F9 až RUN9](dohled/testy-matice-verzi-f9-az-run9.md) — 65 karet dvanácti testových modulů matice verzí od F9 po RUN9.

- [Testy bez údajů majitele a vykání](dohled/testy-bez-udaju-majitele-a-vykani.md) — 44 karet sedmi modulů: osolené otisky údajů majitele, testy dohledu bez údajů jedné instalace a vykání čtenáři.

- [Testy stavů, popisků a kontroly verze serveru](dohled/testy-stavu-popisku-a-verze-serveru.md) — 27 karet pěti modulů: Syai ve skupině CGM, popisky serverových událostí, stav `misconfigured` Modelu A, stránka Modely bez modelu a řádek kontroly verze serveru.

- [Provozní health-check](provoz/kontrola-zdravi.md) — 30 karet a 15 logických oblastí; 48 izolovaných kontrol a devět původních testů.

- [ID aplikace z otisku podpisového klíče](mobile/id-aplikace-a-otisk.md) — Groovy pravidlo ID, nativní kanál identity, řádek v O aplikaci a `assetlinks.json`.

- [Identita sestavení mobilu](mobile/identita-sestaveni.md) — AppBuildInfo; [70 dotčených lokalizačních klíčů](../vyvoj/lokalizace-a-verzove-konstanty.md) má skupinový důkaz a 219 kontrol generovaných výstupů.

- [Server zásob](backend/zasoby.md) — všech 19 definic, modely vstupů, průměry, vlastnictví, účtenky a chybové větve.

- [Serverové testy U 8/U 9](testy/backend-u8-u9.md) — kontrakt jídla, prodloužení, chyby uložení a DB fixtury; významový přezkum oddělený od běhu.
- [Časové testy reportových skupin a denních popisků](testy/report-casove-skupiny-a-datumy.md) — 15 testovacích funkcí a deset podpůrných definic; syntetické časy, fake DB a meze očekávání bez běhu.
- [Textové kontrakty reportu B25](testy/report-b25-textove-kontrakty.md) — 27 testovacích funkcí, vlastní helpery a české/anglické lexikální aserce; ruční kontrakty bez běhu.
- [Diagnostika reportových výpočtů a offloadu](testy/report-offload-diagnostika.md) — celý modul, vlastní DTO a helpery, osm konkrétních callbacků, sondy event loopu a přesné meze výkonnostního verdiktu; bez běhu a zdravotního oracle.
- [Testy textů reportu a poznámky o dvou měřítkách](testy/reportove-texty-a-meritka.md) — sedm testovacích funkcí, čtyři helper/fixture definice a přesné meze zdrojových kontrol; bez běhu.
- [Časová pásma a hlavička reportu](testy/report-casova-pasma-a-hlavicka.md) — 13 testovacích funkcí, sedm helper/fixture funkcí a vnořená třída; přesné aserce a meze bez spuštění.

- [Mobilní testy jádra jídla](testy/mobil-jidlo-jadro.md) —82 definic v pěti modulech, přesná očekávání a meze syntetických náhrad.

- [Mobilní testy přihlášení](testy/mobil-prihlaseni.md) —70 definic,cookie jar,zrcadlo,notifikační náhrady a widget pruhu; zdokumentovaná mez retry adapteru.
- [Repozitář přihlášení, úložiště a úklid cache](testy/auth-repozitar-uloziste-cache.md) — tři moduly, 27 test cases, vlastní helpery a přesný rozsah assercí; bez nového běhu.
- [Testy IOB: model, mobilní kalkulátor a DB parametry](testy/iob-model-a-parametry.md) — tři moduly, 33 test cases, 13 vlastních helperů a 54 identit; golden hodnoty s jednotkou a vazbou na CALC, bez běhu.
- [Testy IOB: parametry, přepočet, atribuce, strop G2 a mobil](testy/iob-parametry-prepocet-atribuce.md) — osm modulů, 91 test cases, 72 vlastních helperů a 198 identit; parametry a přepočet IOB, atribuce, strop G2 a mobilní karty, bez běhu.
- [Testy dávky: golden sada bolusové kalkulačky](testy/davka-bolus-golden.md) — jeden modul, 161 test cases, 31 vlastních helperů a 199 identit; golden hodnoty s jednotkou a vazbou na CALC, bez běhu.
- [Testy dávky: korekce, chybějící dávka a reportové texty inzulinu a jídel](testy/davka-korekce-a-reportove-kontrakty.md) — osm modulů, 81 test cases, 50 vlastních helperů a 139 identit; korekce 0 U, vysvětlení chybějící dávky a reportové texty inzulinu a jídel, bez běhu.
- [Testy dávky: kalkulačka korekce, ISF, historie jídla a záznamy](testy/davka-korekce-isf-historie-a-zaznamy.md) — osm modulů, 110 test cases, 44 vlastních helperů a 165 identit; korekce bez jídla, korekční cíl, ISF z čistých korekcí, historie jídla, texty D8-4 a API dávek a jídel, bez běhu.
- [Testy dávky: na pero, náběh inzulinu, opravy dávek a jídla](testy/davka-na-pero-nabeh-opravy-a-jidla.md) — osm modulů, 87 test cases, 59 vlastních helperů a 155 identit; na pero, náběh inzulinu nanečisto, oprava dávek z fronty a párování, přepočet AUC jídla, korekce bez trendu, maximum druhé dávky a API katalogu jídel, bez běhu.
- [Testy dávky: záchranné sacharidy, rozpad, stropy a druhá dávka](testy/davka-zachrana-rozpad-strop-a-druha-davka.md) — osm modulů, 122 test cases, 111 vlastních helperů a 253 identit; záchranné sacharidy v gramech, rozpad historické dávky, druhá dávka a porce, stropy 30 U, 40 % TDD a G2, smazaná položka jídla, texty karty dávky, upozornění při korekci a historie jídla O50 až O54, bez běhu.
- [Testy dávky: relace pera NovoPen, dluh náplně a připomínky dávky](testy/davka-pero-napln-a-pripominky.md) — osm mobilních modulů (3 Kotlin, 5 Flutter), 57 test cases, 37 vlastních helperů a 141 identit; relace pera NovoPen proti nvplib, dluh náplně pera, retry prahu po jídle a zrušení a vrácení připomínky dávky, bez běhu.
- [Testy dávky: korekční upozornění, karta kalkulačky a historie jídel](testy/davka-korekcni-upozorneni-kalkulacka-a-historie-jidel.md) — osm mobilních modulů Flutteru, 57 test cases, 42 vlastních helperů a 196 identit; korekční upozornění N1 až N3, kalkulačka bez dávky a upozornění na léčbu hypoglykemie, převod sacharidů, obnova jídla po 409, DAO jídelních událostí a historie jídla podle ID a názvu, bez běhu.
- [Testy dávky: párování korekce s perem, kalkulačka korekce, vstupy kalkulačky a karta rozpisu](testy/davka-korekce-parovani-kalkulacka-vstupy-a-karta-rozpisu.md) — osm mobilních modulů, 86 test cases, 65 vlastních helperů a 262 identit; výpočet dávky nehodnocen, bez běhu.
- [Testy dávky: korekční cíl, řádek na pero, strop, nula a čtení pera](testy/davka-cil-na-pero-strop-nula-a-cteni-pera.md) — osm mobilních modulů Flutteru, 70 test cases, 45 vlastních helperů a 252 identit; korekční cíl, řádek na pero a krok pera, přesná nula, pizza dotaz, období Statistiky, strop aktivního inzulinu, vykání karty a čtení NFC pera s dávkami neznámé velikosti, bez běhu.
- [Testy dávky: dvojí zápis z pera, rady ke korekci a nabídka dávky po skenu](testy/davka-dvoji-zapis-pera-rady-korekce-a-nabidka-po-skenu.md) — tři mobilní moduly Flutteru, 44 test cases, 15 vlastních helperů a 95 identit; možný dvojí zápis ruční dávky a pera, rady ke korekci a tlačítko Korekce na Přehledu a nabídka dávky po skenu nebo hledání potraviny, bez běhu.
- [Testy alarmů a CGM: hlídání skupiny, úspěšnost, data, epizody a guard](testy/alarm-cgm-hlidani-data-a-epizody.md) — osm modulů, 92 test cases, 45 vlastních helperů a 149 identit; prahy a golden hodnoty s jednotkou a vazbou na CALC, bez běhu.
- [Testy alarmů a CGM: priorita a porovnání zdrojů, texty reportu a Dexcom poller](testy/alarm-cgm-priorita-report-a-dexcom.md) — osm modulů, 117 test cases, 52 vlastních helperů a 186 identit; výběr pro alarm popsán, prahy nehodnoceny, bez běhu.
- [Testy alarmů a glykémií: příjem a uchování, statistiky CGM, hypo epizody, hypo-risk a Libre poller](testy/alarm-glykemie-statistiky-hypo-riziko-a-libre.md) — osm modulů, 88 test cases, 38 vlastních helperů a 141 identit; výběr hodnoty pro hypo-risk a alarm popsán, prahy nehodnoceny, bez běhu.
- [Testy alarmů: noční vzorec hypoglykémie, archiv notifikací, souhlasy, párování stresu a zdroje CGM](testy/alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md) — osm modulů, 53 test cases, 22 vlastních helperů a 88 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy alarmů: výsledek upozornění, režim Nerušit, prioritní senzor a relace CGM](testy/alarm-vysledek-upozorneni-dnd-a-prioritni-senzor.md) — tři serverové a pět mobilních modulů, 137 test cases, 72 vlastních helperů a 267 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy alarmů: priorita zdrojů CGM, relace při změně účtu a cooldown trendu](testy/alarm-priorita-zdroju-relace-cgm-a-cooldown-trendu.md) — osm mobilních modulů, 98 test cases, 49 vlastních helperů a 218 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy alarmů: přesné budíky, predikce hypo a notifikace bez tlačítek](testy/alarm-presne-budiky-predikce-hypo-a-notifikace.md) — osm mobilních modulů, 131 test cases, 57 vlastních helperů a 247 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy alarmů: texty a kanály notifikací, trendová pojistka a staré akce připomínek](testy/alarm-texty-kanaly-trendova-pojistka-a-stare-akce.md) — osm mobilních modulů, 112 test cases, 38 vlastních helperů a 226 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy alarmů: stará glykémie na displeji, ruční glykémie v Deníku a připojení CGM](testy/alarm-stara-glykemie-na-displeji-rucni-glykemie-a-pripojeni-cgm.md) — sedm mobilních modulů, 33 test cases, 18 vlastních helperů a 88 identit; alarmová cesta popsána, prahy nehodnoceny, bez běhu.
- [Testy soukromí: přihlášení, export dat a hlášení pádu](testy/soukromi-prihlaseni-export-a-hlaseni-padu.md) — osm modulů, 94 test cases, 48 vlastních helperů a 167 identit; přihlášení, tokeny zařízení, export dat, vynechání zdrojů a hlášení pádu, bez běhu.
- [Testy soukromí: souhlasy, mazání, OAuth a metriky reportu](testy/soukromi-souhlasy-oauth-a-metriky-reportu.md) — osm modulů, 152 test cases, 78 vlastních helperů a 269 identit; odvolání souhlasu, mazání souborů, hlavička osobního exportu, OAuth state a metriky reportu, bez běhu.
- [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](testy/soukromi-report-cache-predstranka-a-pravdivost.md) — osm modulů, 153 test cases, 103 vlastních pomocných definic a 320 identit; cache a předstránka veřejného reportu, fronta generování, anglická verze, klidový tep a pravdivé texty reportu, bez běhu.
- [Testy soukromí: období, kvalita CGM, rebound, snímky a texty reportu](testy/soukromi-report-obdobi-kvalita-rebound-snimky-a-texty.md) — osm modulů, 112 test cases, 52 vlastních helperů a 179 identit; období při změně času, filtr kvality CGM, Post-hypo Rebound Rate, snímky metrik a texty reportu, bez běhu.
- [Testy soukromí: export vlastních dat, odhlášení, izolace uploadů a výpočty reportu](testy/soukromi-export-odhlaseni-uploady-a-vypocty-reportu.md) — osm modulů, 69 test cases, 57 vlastních pomocných definic a 151 identit; export vlastních dat s nečitelnými soubory, odhlášení s prošlým tokenem, izolace uploadů v testech, revize soukromí na dohledu, escapování a čeština reportu, vendorované knihovny a výpočty reportu, bez běhu.
- [Testy soukromí: hesla v archivních dokumentech, odhlášení, ID token, noční token, wearables v reportu, verze widgetu a replay smazané záchrany](testy/soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md) — osm modulů, 97 test cases, 65 vlastních pomocných definic a 212 identit; hesla v archivních dokumentech a `.gitignore` zvuků alarmu, úklid záměrů wearables při odhlášení, vynucené odhlášení, ID token SIWC, noční chybějící token, tři stavy wearables v reportu, verze widgetu a replay smazané záchrany, bez běhu.
- [Testy soukromí: přepnutí a generace účtu, provozní tep, smazání senzoru, registrace, minimum hesla, období reportu a potvrzení sdílení](testy/soukromi-prepnuti-uctu-tep-registrace-a-potvrzeni-sdileni.md) — osm mobilních modulů, 67 test cases, 35 vlastních pomocných definic a 230 identit; úklid nastavení a trezoru po přepnutí účtu, generace účtu a stažení nastavení, automatické přihlášení, provozní tep, smazání senzoru za zálohou, registrace a předvyplnění e-mailu, minimum hesla, období reportu a verze u potvrzení sdílení, bez běhu.
- [Testy soukromí: potvrzení sdílení v těle požadavku na odkaz a textové kontroly platnosti a zneplatnění](testy/soukromi-potvrzeni-sdileni-telo-odkazu-a-platnost.md) — jeden mobilní modul, 11 test cases, jedna vlastní pomocná definice a 19 identit; potvrzení sdílení v těle požadavku na veřejný odkaz, otázka na nepoužívané zdroje a textové kontroly platnosti, zneplatnění a uložení URL odkazu, bez běhu.

- [Testy obrazovek jídla a nabídky plus](testy/mobil-jidlo-a-nabidka-widgety.md) —101 definic, přesná očekávání, náhrady navigace a zápisu, animace a meze důkazu.

- [Serverová evidence léčby hypo](backend/lecba-hypo.md) — všech 26 definic, katalog, gramáž, párování, opakování a změny.

- [Serverové párování Garminu](backend/garmin-parovani.md) — všech 19 definic služby a 18 vybraných definic routeru.

- [Garmin CIQ: přenos a zobrazení](backend/garmin-ciq-prenos.md) — zbývajících 39 definic routeru včetně callbacků.

- [Garmin: denní souhrny](backend/garmin-denni-souhrny.md) — všech 52 definic služby/routeru/schémat.

- [Libre: serverový poller, router a schémata](backend/libre-server.md) — všech 47 definic ve vzájemných souvislostech.

- [Bolus: 19 pomocných definic](backend/bolus-pomocne.md) — vymezená část služby; porce, čerstvost, korekce, kontext a lokalizované vysvětlení.

- [Bolus: dalších 13 definic omezení a IOB](backend/bolus-omezeni-iob.md) — vlastní SQL, B+ a transakční hranice.

- [Bolus: korekce a životní cyklus návrhu](backend/bolus-potvrzeni-korekce.md) — pět definic, 86 izolovaných kontrol.
- [Doplnění vazeb a výsledků návrhů](provoz/backfill-vysledku-navrhu.md) — čtyři řídicí funkce, vnořený časový klíč, filtry a transakční meze backfillu; zdrojový popis bez běhu.

- [Řídicí průchod návrhu k jídlu](backend/bolus-navrh-jidla.md) — posledních pět definic bolusové služby; společně již všech 58.

- [Router kalkulačky a lokální schémata](backend/bolus-router.md) — všech 18 definic,107 izolovaných ASGI/Pydantic kontrol.

- [Cache a HTTP hlavičky reportu](backend/report-cache.md) —18 definic,72 původních kontrol se syntetickými soubory a SQL.

- [Vstupy a přístup k reportu](backend/report-vstupy.md) — 14 definic, 63 izolovaných kontrol s původním tokenovým SQL a překlady.

- [Koordinace a veřejné reportové handlery](backend/report-priprava.md) — 19 definic, 125 ASGI/asyncio/SQL kontrol a 31 kontrol původního polling skriptu.

- [Formátování a adaptéry reportu](backend/report-popisky.md) — 23 definic, 101 původních kontrol včetně souběžného jazykového kontextu.

- [Prahy a trend reportu](backend/report-prahy.md) — 20 významových definic, 166 Python a 49 JavaScript kontrol.

- [Klinické popisky reportu](backend/report-klinicke-popisky.md) —9 definic,85 kontrol původních helperů a podmínek pro pediatrii.

- [Souvislosti v reportu](backend/report-souvislosti.md) — 15 definic pro stacking, Pearsonův/Fisherův výpočet, slovní interpretaci a rebound.

- [Dostupnost zdrojů v reportu](backend/report-dostupnost.md) — 14 vnořených helperů, skutečný registr a vybrané podmínky volajícího.

- [Semafory a mapy reportu](backend/report-semafory.md) — 20 původních definic, časové váhy, věk, kompatibilita a slovní výstupy.

- [Grafy a číselné popisky reportu](backend/report-grafy.md) — 22 definic, původní AGP a vykreslení SVG.
- [Příprava místních grafových prostředků reportu](provoz/report-vendor-assets.md) — dva deklarované JS assety, jeden vlastní helper, otisky a meze chybového úklidu; bez stahování.

- [Tabulky příhod v reportu](backend/report-tabulky-prihod.md) — 12 funkcí řádků a buněk s rozlišením neznámé hodnoty a nuly.

- [Souhrnné panely reportu](backend/report-souhrnne-panely.md) — 12 helperů a 10 callbacků s konkrétní rolí při výběru a řazení.

- [JavaScript ovládání reportu](backend/report-ovladani.md) — otevření souhrnu, tiskový režim, inicializace a přepínání hodinové mapy.

[Kontrola a příprava textů souhlasů](backend/souhlasy-start.md): 15 definic společného porovnávače, upsertu, startovní služby a obou konzolových vstupů; [provozní postup](../provoz/souhlasy-pri-startu.md) rozlišuje automatické doplnění a ruční opravu.

Oura má [14 serverových karet](backend/oura-sber.md) plánovače, řídicí funkce a podmíněného endpointu a [17 mobilních karet](mobile/oura-popredi.md) koordinátoru, výsledku a vybraných metod klienta.

[Devět karet textů o senzoru a jejich volajících](mobile/cgm-pruh-a-oznameni.md) propojuje Dashboard, uložené příznaky a oznámení 41.

- [Ruční formulář dávky a předání z karty](mobile/rucni-zapis-davky.md) — úplný formulář a změněné metody karty.

- [Stavové texty a poslední krok průvodce](mobile/stavove-texty-a-pruvodce.md) — sedm definic kroku a čtyři rozhodovací helpery.

- [Oznámení po jídle a NotificationService](mobile/oznameni-po-jidle.md) — 28 karet kanálů, zobrazování, načítání a obsluh klepnutí; [osm definic testů D 1](mobile/oznameni-po-jidle-testy.md).

- [Serverové testy U 12](testy/backend-u12.md) — 122 karet pěti modulů, včetně vlastních testových helperů; statický přezkum bez nového běhu.
- [Serverové testy: společný conftest, ADRR, telemetrie chyb, audity, AUC jídel a report B20](testy/backend-conftest-telemetrie-audity-auc-a-report-b20.md) — deset modulů, 132 test cases, 108 vlastních pomocných definic a 263 identit; společné fixture sady a čtení `TEST_DATABASE_URL`, ADRR, telemetrie chyb bez citlivých údajů, AUC a pokrytí jídel, bezpečnostní a regresní opravy auditu a report B20 (noc, vysoká glykémie, zotavení, semafory), bez běhu.
- [Testy backendu: události pod 3,0, text nemoci, úlohy na pozadí, Health Connect, diagnostika, Oura, výmaz souborů a verze](testy/backend-udalosti-pod-3-nemoc-ulohy-hc-oura-vymaz-a-verze.md) — deset modulů, 63 test cases, 67 vlastních pomocných definic a 141 identit (a 6 nových symbolů mimo C1); události pod 3,0 v reportu, text možné nemoci, úlohy na pozadí a zámky, dodělávka parametrů IOB, volitelný Health Connect v dohledu, odjmenování diagnostiky, záloha skóre Oura, výmaz souborů účtu a verze backendu, bez běhu.
- [Testy backendu: hesla, B+ nanečisto, brána sady, úklid, sekrety, conftest, souhlasy a zotavení](testy/backend-hesla-bplus-brana-uklid-sekrety-souhlasy-a-zotaveni.md) — deset modulů, 115 test cases, 103 vlastních pomocných definic a 228 identit; bcrypt mimo smyčku, B+ nanečisto, brána na celou sadu, úklid, slabé sekrety, pojistky conftestu, souhlasy, souhlas s diagnostikou a jedna definice zotavení, bez běhu.
- [Testy backendu: ověření e-mailu tlačítkem, limit opakovaného odeslání, úklid omezovače a obnova hesla správcem](testy/backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md) — šest modulů ze 3. až 9. 11. 2026, 34 test cases, 42 definic; ověření e-mailu až tlačítkem a konfigurace nginx pro ně, neplatný odkaz s velkým uid, opětovné poslání odkazu s limitem podle účtu, úklid omezovače podle okna klíče a obnova hesla jednorázovým kódem od správce, bez běhu.
- [Testy backendu: prahy hypoglykémie, věk 65+, stacking, zotavení a popis dat v reportu](testy/backend-report-prahy-stacking-zotaveni-a-popis-dat.md) — deset modulů, 65 test cases, 43 vlastních helperů a 118 identit; prahy pod 3,9 a pod 3,0, věk 65+, stacking, doba zotavení, trend metrik a popis dat s citacemi, bez běhu.
- [Testy reportu D3–D6: stacking, citace, věkové rozpětí, banner, heatmapa a fakta textů](testy/backend-report-d3-d6-stacking-citace-banner-a-fakta.md) — deset modulů, 63 test cases, 29 vlastních pomocných definic a 102 identit; stacking při neznámém aktivním inzulinu, neutrální barvy, citace L4-27, sekce kroků, věkové rozpětí, úklid katalogů, banner a heatmapa hypoglykémie, fakta a rozporné věty reportu a pravidlo souběžných session, bez běhu.
- [Testy backendu: report bez rad k dávce, neutrální barvy a citace zdrojů](testy/backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md) — deset modulů, 116 test cases, 44 vlastních pomocných definic a 170 identit; report pro lékaře bez rad k dávce a příčin, mazání doporučení bez zdroje, strážní grep tištěných textů, neutrální barvy karet, interních skóre a trendů, registr zdrojů a citace, bez běhu.
- [Testy backendu: věty a prahy reportu D8, záměr u wearable zdrojů, de-identifikace a ruční pizza efekt](testy/backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md) — deset modulů, 239 test cases, 88 vlastních pomocných definic, 12 vnořených lambd a 349 identit; věty, prahy, cíle a desetinná tečka reportu D8, záměr u wearable zdrojů a překlad rady, de-identifikovaný dataset, ruční pizza efekt bez vlivu na návrh dávky a diagnostické SQL, bez běhu.
- [Testy backendu: dohled bez falešné zelené, diagnostické skripty, chybový log, fotky katalogu a aktivity Garminu](testy/backend-dohled-bez-falesne-zelene-diagnostika-chybovy-log-fotky-a-aktivity-garmin.md) — devět modulů, 181 test cases, 115 vlastních pomocných definic, 7 lambd a 312 identit; dohled bez falešné zelené (příjem dat, tři stavy wearables, úlohy, Nerušit „nevíme“), diagnostické skripty a benchmark, chybový log jako měřidlo, fotky katalogu, Garmin Connect a aktivity z Garmin widgetu, bez běhu; `test_entitlements.py` smazaný v HEAD (zastaralé identity).
- [Testy backendu: Garmin – zóna dne, statistiky hodinek, párování a dohled](testy/backend-garmin-zona-dne-statistiky-hodinek-parovani-a-dohled.md) — deset modulů, 209 test cases, 134 vlastních pomocných definic a 360 identit; zóna pacienta v denní agregaci a úklidu Garminu, rollup a klidový tep, `/current` v odpovědi na dávku, statistiky 24 h pro hodinky, čerstvost a odmítnuté vzorky v dohledu, otočené párování, odpárování a nula kroků, bez běhu.
- [Testy backendu: Garmin widget, oprávnění Health Connect, meze vstupů, integrace, výběr ISF, katalog potravin a lhůta souhlasu](testy/backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md) — deset modulů, 228 test cases, 144 vlastních pomocných definic a 392 identit; párovací kód, revokace a dávkový příjem Garmin widgetu, třístavové oprávnění Health Connect, deduplikace tepu, meze vstupů, integrace Oura, Garmin a Health Connect, výběr ISF a strop IOB v návrhu dávky, katalog potravin, doklad verze u potvrzení sdílení a lhůta souhlasu, bez běhu.
- [Testy backendu: výběr člověka v LibreLinkUp, logy, migrace a výzkumné moduly modelů A a B](testy/backend-llu-vyber-cloveka-logy-migrace-a-vyzkum-modelu.md) — deset modulů, 79 test cases, 35 vlastních pomocných definic a 125 identit; výběr sledovaného člověka u LibreLinkUp, jediný zdroj výjimek ze sběru chyb, souborový log s rotací, migrace Alembic na vlastní databázi a výzkumné moduly modelů A a B (M0 audit, kalibrace M3, MetaboNet, hodnocení M4, ablace nositelné elektroniky, observační kontrakt), bez běhu.
- [Testy backendu: výzkum Modelu B a C – baseline, makra, L2 audit, simulátor, časování, kontext a holdouty](testy/backend-model-b-c-baseline-makra-simulator-casovani-kontext-a-holdouty.md) — deset modulů, 70 test cases, 26 vlastních pomocných definic a 121 identit; výzkum Modelů B a C: baseline M1, makro prior, L2 audit, simulátor, časování, kontext v2, opravy V6-B, kontrakt Modelu C, holdout M2 a M3, bez běhu.
- [Testy backendu: výzkum Model C, kostra a stín Model A, historie jídel a ISF a noční nálezy reportu](testy/backend-model-c-vyzkum-model-a-stin-historie-isf-a-noc-rep.md) — deset modulů, 105 test cases, 94 vlastních pomocných definic a 224 identit; výzkum rizika a kalibrace Model C, kostra a stín Model A s čárou po zdrojích, přepočty historie jídel a ISF (N1) a noční nálezy reportu NOC-REP-05, 07, 08 a 09, bez běhu.
- [Testy backendu: noční okno dohledu, barvy reportu, pizza efekt, souhlasy, zdroje pacienta a B+](testy/backend-dohled-zona-barvy-reportu-pizza-souhlasy-zdroje-a-bplus.md) — deset modulů, 165 test cases, 144 vlastních pomocných definic a 321 identit; noční okno dohledu v zóně pacienta, barvy reportu O-1, pizza efekt z čisté křivky, obnovení souhlasu, očekávané zdroje pacienta, odpojení zamykaných zdrojů, kontakt pro Open Food Facts, B+ nanečisto, texty G4/G2 a 40 % TDD a metodika snapshotů, bez běhu.
- [Testy backendu: Oura, registr tabulek, dávky po položkách, dohled pacientů, CONGA, pizza a BLS](testy/backend-oura-registr-tabulek-polozky-davek-dohled-pacientu-conga-pizza-a-bls.md) — deset modulů, 152 test cases, 95 vlastních pomocných definic a 263 identit; SpO2 z Oury a OAuth `state`, registr tabulek a tombstone, glykémie a dávky po položkách, per-pacientský dohled, CONGA a okno jídla, druhá dávka a kontext porce, potraviny BLS, bez běhu.
- [Testy backendu: potraviny, anonymizace dohledu, přesná nula, přestavba historie, provoz a veřejná data](testy/backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md) — deset modulů, 147 test cases, 128 vlastních pomocných definic a 313 identit; potraviny BLS a OFF, anonymizace dohledu, přepínač C3, přesná nula, přestavba historie, kopie HbA1c, prostřik, provoz V5-C a veřejná data Modelu A, bez běhu.
- [Testy backendu: report pro lékaře R-1 – „z toho“, šipka TIR, věty při nálezu, korelace, názvy, žargon, rady, tisíce, počítadla a sanity renderu](testy/backend-report-r1-z-toho-sipka-tir-korelace-zargon-tisice-a-sanity.md) — deset modulů, 119 test cases, 61 vlastních pomocných definic a 192 identit; report pro lékaře R-1: „z toho“, šipka TIR, věty při nálezu, korelace, názvy, žargon, rady, tisíce, počítadla a sanity renderu R-1.T, bez běhu.
- [Testy backendu: drobnosti reportu R2, váhy u výpadku, řetěz stropů, jeden worker, registrace, repozitáře a příčiny TAR a hypa](testy/backend-report-r2-vahy-vypadku-stropy-worker-registrace-repozitare-a-priciny.md) — deset modulů, 76 test cases, 27 vlastních pomocných definic a 117 identit; drobnosti reportu R2, časové váhy u výpadku CGM, ruční zdroj náběhu, řetěz stropů bez čísla, kotva jednoho workeru, registrace a ověření e-mailu, repozitáře, hraniční vstupy T2-B a párování souvislostí TAR a hypa, bez běhu.
- [Testy backendu: texty reportu, desetinná čárka, formát čísel, jazyk profilu a verze formátu darování](testy/backend-report-texty-desetinna-carka-format-jazyk-profilu-a-verze-darovani.md) — osm modulů z 27. 10. až 5. 11. 2026, 73 test cases, 55 definic; desetinná čárka v českém a tečka v anglickém reportu, tisíce, štítky a nadpisy, barva odznaku, texty proti zlatým souborům, jazyk profilu „sk“ a verze formátu darování, bez běhu.
- [Testy backendu: vypínání plánovačů, sdílení ven, životnost senzorů, serverová telemetrie, služby, vydané odkazy, skutečně podáno a jazyk souhlasu](testy/backend-planovace-sdileni-senzory-telemetrie-sluzby-odkazy-podano-a-jazyk-souhlasu.md) — deset modulů, 199 test cases, 103 vlastních pomocných definic a 324 identit; vypínání plánovačů, brána a seznam sdílených odkazů, životnost senzorů, serverová telemetrie chyb, služby jídel a auditu, skutečně podaná dávka a katalog a jazyk souhlasů, bez běhu.
- [Testy backendu: vykání v souhlasech, filtry statistik, úložiště, studijní režim, synchronizace a nejnovější APK](testy/backend-souhlasy-vykani-statistiky-uloziste-studie-sync-kurzor-a-system-apk.md) — deset modulů, 65 test cases, 37 vlastních pomocných definic a 117 identit; vykání v souhlasech, filtry statistik, úložiště, studijní režim, souhrn studie, synchronizace, kurzor change-feedu a nejnovější APK, bez běhu.
- [Testy backendu: první správce – instalační kód, prázdné heslo správce, jazyk vět, slovenština jako čeština a migrace bez jména](testy/backend-prvni-spravce-instalacni-kod-prazdne-heslo-jazyk-vet-a-migrace-bez-jmena.md) — šest modulů z 29. 10. až 5. 11. 2026, 46 test cases, 71 definic; instalační kód prvního správce bez databáze i přes endpoint, prázdné heslo správce, věty odmítnutí česky, anglicky a slovensky, slovenština jako čeština a migrace 0101 bez jména, bez běhu.
- [Testy backendu: metriky Garmin, makra katalogu, pošta v testech, text souhlasu, časové zóny, pásma TIR, obal chyby a U14](testy/backend-garmin-metriky-makra-katalogu-posta-text-souhlasu-casove-zony-tir-pasma-obal-chyby-a-u14.md) — deset modulů, 143 test cases, 56 vlastních pomocných definic a 212 identit; metriky Garmin, makra a import katalogu, pošta v testech, text souhlasu v5, časové zóny, pásma TIR, obal chyby a U14, bez běhu.
- [Testy backendu: vykání hlášek, důvod nenabídnutí historie, původ AI v katalogu, dohled potravin, odhlášení, omezovač OFF, úklid koše a redakce tajemství v URL](testy/backend-vykani-hlasek-nabidka-historie-puvod-ai-omezovac-off-a-redakce-url.md) — deset modulů, 90 test cases, 111 vlastních pomocných definic a 220 identit; vykání hlášek, důvod nenabídnutí historie, původ AI, dohled potravin, odhlášení, omezovač OFF, úklid koše a redakce tajemství v URL, bez běhu.
- [Testy backendu: kategorie nového účtu a opravy V1-Z až V4 – backfill výsledků, výběr pacienta LibreLinkUp, přepočet IOB, prostřik, duplicitní protokoly, noční ISF, strop G2, trend reportu, Oura a pizza efekt](testy/backend-den-1-a-opravy-v1z-az-v4-protokoly-isf-oura-pizza.md) — deset modulů, 100 test cases, 118 vlastních pomocných definic a 243 identit; den 1 nového účtu a koordinace a opravy V1-Z až V4: backfill výsledků, LibreLinkUp, přepočet IOB, prostřik, duplicitní protokoly, noční ISF, strop G2, trend reportu, Oura a pizza efekt, bez běhu.
- [Testy backendu: koš a výmaz účtu, neznámý zdroj glykémie, zbytky V5, label v2, verze souhlasu, VINT N2, výsledek smyček, výzkum V6-C a rollup wearables](testy/backend-kos-neznamy-zdroj-label-v2-verze-souhlasu-vint-shadow-a-rollup.md) — deset modulů, 123 test cases, 149 vlastních pomocných definic a 324 identit; koš a výmaz účtu, neznámý zdroj glykémie, zbytky V5, label v2, verze souhlasu, VINT N2, výsledek smyček, výzkum V6-C a rollup wearables, bez běhu.
- [Testy backendu: ruční glykémie – úprava, smazání, vyloučení z výpočtů a audit](testy/backend-rucni-glykemie-uprava-smazani-vylouceni-z-vypoctu-a-audit.md) — čtyři moduly z 5. a 6. 11. 2026, 29 test cases, 39 definic; úprava a měkké smazání s auditem, vyloučení smazané hodnoty z exportu, párování léčby hypa a výpočtů (jen popis) a audit při smazání účtu, bez běhu.
- [Testy backendu: konfigurace bez údajů majitele, podepsaný state Oura, Oura bez nastavení a darování](testy/backend-konfigurace-bez-udaju-majitele-oura-state-a-darovani.md) — devět modulů z 27. 10. až 5. 11. 2026, 81 test cases, 77 definic; vzorový `.env.example`, výchozí hodnoty bez údajů majitele, účty výzkumného exportu z konfigurace, interval a věková pásma darování, jedna konstanta převodu jednotek (jen popis), podepsaný `state` Oura, Oura bez nastavení, strážce češtiny reportu a diagnostika spojení v conftestu, bez běhu.
- [Testy backendu: domácnost a pozvánky, sdílení a opravy z 29. 10. a 3. 11. 2026](testy/backend-domacnost-pozvanky-sdileni-a-opravy-uzavrenych-dnu.md) — pět modulů z 28. 10. až 3. 11. 2026, 94 test cases, 117 definic; první správce, pozvánky domácnosti, ověření e-mailu a výmaz člena, opravy access logu, hlášení pádů, `state` Oura a formátu čísel reportu, uzavřené dny v reportu a TDD, Dexcom Share a čtečka Modelu B (dávky a IOB jen popis), bez běhu.
- [Testy backendu: priorita a čerstvost wearables, individuální 100 %, wellness, fronta a statistiky widgetu, verze widgetu a idempotence záchrany](testy/backend-wearables-priorita-cerstvost-wellness-widget-fronta-v4i-verze-a-zachrana.md) — deset modulů, 148 test cases, 92 vlastních pomocných definic a 252 identit; priorita a čerstvost wearables, individuální 100 %, wellness, fronta a statistiky widgetu, verze widgetu a idempotence záchrany, bez běhu.
- [Testy backendu: Syai, version-info, kontrola nové verze a aktualizace serveru](testy/backend-syai-version-info-kontrola-nove-verze-a-aktualizace-serveru.md) — sedm modulů z 26. 10. až 10. 11. 2026, 77 test cases, 114 definic; kontrakt zdroje Syai, příjem z telefonu, Syai v dohledu a na kartě příjmu dat, moduly ve version-info a kontrola nové verze serveru pro všechny členy domácnosti, bez běhu.
- [Testy backendu: Garmin – widget, sestavení hodinek a metriky historie](testy/backend-garmin-widget-sestaveni-hodinek-a-metriky-historie.md) — pět modulů z 26. až 29. 10. 2026, 49 test cases, 53 definic; filtr metriky v historii, adresa serveru z konfigurace, glance a patička na různých displejích, matice hodinek a brány skriptů sestavení, bez běhu.
- [Testy backendu: zamrzlé „dnes“, zastavení po lhůtě souhlasu, zdravotní záznamy a životní cyklus dat](testy/backend-zamrzle-dnes-zastaveni-po-lhute-zdravotni-zaznamy-a-zivotni-cyklus-dat.md) — čtyři moduly, 66 test cases, 46 vlastních pomocných definic a 118 identit; zamrzlé „dnes“, zastavení po lhůtě souhlasu (C3), zdravotní záznamy V4-G a životní cyklus dat V5-B, bez běhu.
- [Testy backendu: zásady ochrany dat ze serveru a limity připojení Oura](testy/backend-zasady-ze-serveru-a-oura-oauth-limity.md) — dva moduly ze 17. 11. 2026, 29 definic; v nasazeném backendu 1.56.0 (od 18. 11. 2026).
- [Testy backendu: logy bez celého e-mailu, URL schránky, traceback uvicornu a hlášení pádů](testy/backend-logy-bez-celeho-emailu-url-schranky-traceback-uvicornu-a-hlaseni-padu.md) — pět modulů z 27. 10. až 3. 11. 2026, 17 test cases, 29 definic; maskovaný e-mail v logu přihlášení a resetu hesla, ztlumené knihovny HTTP u schránky darování, traceback uvicornu bez e-mailu a čistička hlášení pádů, bez běhu.
- [Testy backendu: pojistka bezpečnostních funkcí, otisky slabých tajemství a strážních testů a stín Modelu A](testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md) — pět modulů z 26. 10. až 4. 11. 2026, 50 test cases, 36 definic; seznam bezpečnostních funkcí, které nejdou zamknout, smazaná kostra oprávnění, slabá tajemství konfigurace a údaje majitele jen jako osolené otisky, abstence a pojistka stínu Modelu A a stav `misconfigured` pro dohled (alarmy a předpovědi jen popis), bez běhu.
- [Testy backendu: časové pásmo profilu, Health Connect a desetinná čárka v textech dávky a reportu](testy/backend-casove-pasmo-profilu-health-connect-a-desetinna-carka-davky-a-reportu.md) — čtyři moduly z 31. 10. až 4. 11. 2026, 52 test cases, 62 definic; pásmo z profilu pacienta pro hranici dne, úsek ISF, průměr TDD, historii jídla, Statistiky a přehled wearables kolem změny času, jméno v reportu, prázdný den Health Connect a desetinná čárka v textech dávky, korekce a reportu (dávky a ISF jen popis), bez běhu.

- [Mobilní testy U 12: služby a kontrolory](testy/mobil-u12-jadro.md) —76 definic pragmy, CGM textů, Oury a opoždění po jídle; statický přezkum.

- [Mobilní UI testy U 12](testy/mobil-u12-ui.md) —75 definic hledání, ruční dávky, textů a rozložení; staticky, bez nového Flutter běhu.
- [Testy mobilu: statistiky GMI a TITR, banner recovery, text nemoci a AI asistent katalogu s fotkou](testy/mobil-statistiky-recovery-nemoc-a-ai-asistent-katalogu.md) — deset mobilních modulů (devět testových a sdílený pomocník), 91 test cases, 44 vlastních pomocných definic a 219 identit; statistiky GMI, CV a TITR, banner nízké recovery a text nemoci bez rady k dávce, AI asistent katalogu přes Responses API (tělo požadavku, SSE, chyby HTTP, místní limit, zrušení, redakce logu) a fotky v asistentovi (formáty, převod, velikost), bez běhu.
- [Testy mobilu: dočasná fotka asistenta, přihlášení ChatGPT, vestavěné písmo, verze sestavení, import katalogu jídel a výživa dne](testy/mobil-docasna-fotka-prihlaseni-chatgpt-pismo-verze-katalog-a-vyziva-dne.md) — deset mobilních modulů, 118 test cases, 23 vlastních pomocných definic a 265 identit; úklid dočasné fotky asistenta, místní posluchač, PKCE, přihlášení, obnova a odvolání ChatGPT, redakce tajemství v logu, vestavěné písmo, verze sestavení, import katalogu jídel a prompt pro AI, nutriční snímek a výživa dne, bez běhu.
- [Testy mobilu: opakovaný dotaz, hlášky chyb serveru, obnova prahů, varování o verzi, hlavičky LLU, pojistka monitoringu, odesílání podle značky a zdroje dat](testy/mobil-polling-hlasky-chyb-obnova-prahu-verze-llu-pojistka-hwm-a-zdroje-dat.md) — deset mobilních modulů, 128 test cases, 20 vlastních pomocných definic a 244 identit; opakovaný dotaz, hlášky chyb serveru, obnova prahů a brzda zálohy, varování o verzi, hlavičky LLU, pojistka monitoringu, výběr bodů k odeslání, umlčení hlášek nositelných zdrojů, kanál a rozpor zdrojů dat, bez běhu.
- [Testy mobilu: neodeslané záznamy, synchronizace a síťová vrstva](testy/mobil-neodeslane-zaznamy-synchronizace-a-sit.md) — sedmnáct mobilních modulů z března až listopadu 2026, 184 test cases, 310 definic; export, import a karanténa neodeslaných záznamů, pojistka při změně serveru nebo účtu, obnova přihlášení bez odhlášení kvůli síti a bez přepisu cizího účtu, úklid bezpečného úložiště, synchronizace a feed změn, duplikáty HTTP 409, párování Garminu, Oura, souhlasy, lhůta obnovení a vydané odkazy, bez běhu.
- [Testy mobilu: místní databáze, migrace a modely dat](testy/mobil-mistni-databaze-migrace-a-modely-dat.md) — třináct mobilních modulů z března až listopadu 2026, 145 test cases, 208 definic; základní DAO, migrace schématu bez ztráty dat, odložení nečitelné databáze a třicetidenní lhůta, statistiky CGM a popisek rozmezí, zdroje dat, opožděné vstřebávání, nositelná zařízení, verze souhlasu po účelech, fronta synchronizace a výchozí interval darování, bez běhu.
- [Testy mobilu: kontext zařízení, redakce telemetrie, Health Connect, odstranění Juggluco a životnost senzoru z LibreLinkUp](testy/mobil-kontext-zarizeni-redakce-health-connect-juggluco-a-zivotnost-libre.md) — deset mobilních modulů, 141 test cases, 33 vlastních pomocných definic a 289 identit; kontext zařízení a redakce telemetrie, Health Connect (souběh a pojistka, nula kroků, selhané čtení, spánek, deduplikace, přenos v popředí, oprávnění), odstranění mostu Juggluco a životnost senzoru z LibreLinkUpu, bez běhu.
- [Testy mobilu: zrušené klíče nastavení, souhlasy a záloha, pizza připomínka, pollery a LibreLinkUp, přepnutí účtu a rychlost glykémie](testy/mobil-mrtve-klice-souhlasy-pizza-pollery-llu-prepnuti-uctu-a-rychlost.md) — šest mobilních modulů, 113 test cases, 80 vlastních pomocných definic a 357 identit; záloha nastavení bez zrušených klíčů, offline priority zdrojů, obnova nastavení, vynucený provozní tep, souhlas s hlášením pádů a pravidla zálohy, pizza připomínka po změně jídla, pollery Libre a Dexcom s prioritou a výběrem člověka v LibreLinkUp, úklid po přepnutí účtu a historie záznamů a rychlost změny glykémie, bez běhu.
- [Mobilní testy: souběžné senzory a odpočet, rozvržení přehledu, telemetrie a karanténa, klíč databáze, opakování nízkého alarmu, nastavení a priorita CGM](testy/mobil-soubezne-senzory-odpocet-rozvrzeni-prehledu-karantena-klic-db-opakovani-nizke-a-priorita-cgm.md) — devět mobilních modulů, 160 test cases, 73 vlastních pomocných definic a 387 identit; souběžné senzory a odpočet, rozvržení přehledu, telemetrie a karanténa, klíč databáze, opakování nízkého alarmu, nastavení, pizza připomínka, ranní predikce a priorita CGM, bez běhu.
- [Testy mobilu: zbytky V5-Z1, hláška o záloze CGM, akcent a kontrast, souběh testů přehledu, fotky katalogu, metriky Garmin a mock synchronizace](testy/mobil-zbytky-v5-zaloha-cgm-akcent-kontrast-soubeh-prehledu-fotky-katalogu-a-garmin-metriky.md) — deset mobilních modulů (devět testových a sdílený mock synchronizace), 87 test cases, 59 vlastních pomocných definic a 298 identit; polling LLU po startu, „Zkusit znovu“ po chybě přihlášení, slot klíče DB, úklid při přepnutí účtu a katalog léčby hypa, úklid exportů, prázdné dny Health Connect a fronta synchronizace, hláška o čerstvé záloze CGM, akcentní barva a kontrast WCAG, souběh testů přehledu, synchronizace fotek katalogu a stáří metrik Garmin, bez běhu.
- [Testy mobilu: atrapa nastavení, překlepy a vykání v lokalizacích, obrazovka Moje data a oznámení nové verze](testy/mobil-atrapa-nastaveni-preklepy-a-vykani-lokalizaci-moje-data-a-nova-verze.md) — pět mobilních modulů, 53 test cases, 26 vlastních pomocných definic a 396 identit; sdílená atrapa uživatelského nastavení, překlepy, tvary počtů a vykání v lokalizacích, jazykové verze obrazovky Moje data s pojistkou smazání účtu a oznámení nové verze (brána, odstup po zavření, proužek a řádek v Nastavení), bez běhu.
- [Testy mobilu: lidské názvy účelů darování](testy/mobil-nazvy-ucelu-darovani.md) — jeden modul z 16. 11. 2026, 1 test case a 1 registrační kořen; hlídá, že účely darování mají v mapě `kNazvyUcelu` lidský název.
- [Testy mobilu: prostřiky ve výpisech, kalendář statistik, záložky nahoru, zdroj BLS, čitelnost v tmavém režimu, souhlasy a hláška o fotkách při odhlášení](testy/mobil-prostriky-kalendar-zalozky-bls-citelnost-a-souhlasy.md) — deset mobilních modulů, 79 test cases, 62 vlastních pomocných definic a 222 identit; věta o fotkách při odhlášení, prostřiky a dávky k jídlu ve výpisech, kalendář Statistik, návrat záložek nahoru, zdroj BLS, kontrast varování na kartě dávky a obrazovky souhlasů (dialog odvolání, dopad, chyba 403, věta serveru, lhůta a pásek), bez běhu.
- [Testy mobilu: odvolání a obnova souhlasů, souhlas s propojením v průvodci a přehled (bloc, graf bez prostřiku, legenda vyhlazení, Garmin sloty)](testy/mobil-odvolani-a-obnova-souhlasu-souhlas-v-pruvodci-a-prehled-bloc-graf-legenda-garmin.md) — deset mobilních modulů, 58 test cases, 45 vlastních pomocných definic a 283 identit; odvolání souhlasu (rozpoznání odmítnutí, potvrzení zastavení sběru, jediná cesta v UI, věta pro člověka), obnova souhlasů, souhlas s propojením v průvodci, stav přehledu v blocu, graf bez prostřiku, legenda vyhlazení s plochou dotyku a Garmin sloty, bez běhu.
- [Testy mobilu: editor přehledu, výzva priority senzoru, přehled V4, prázdné stavy, SnackBar, Garmin, Health Connect a rady ke zdrojům](testy/mobil-prehled-editor-vyzva-priority-prazdne-stavy-garmin-a-rady-zdroju.md) — deset mobilních modulů, 90 test cases, 55 vlastních pomocných definic a 308 identit; editor a rozložení přehledu, skrytá karta náplně, výzva a načtení priority CGM, prostřik a popisky grafu, ranní predikce z Oury, prázdné stavy prvního dne, akce SnackBaru, karta a párování Garmin, obrazovka Health Connect a rady ke zdrojům dat, bez běhu.
- [Testy mobilu: zdravotní hub, důvody nenabídnutí historie, ISF na kartě návrhu, katalog s AI a import, karta potraviny, maska e-mailu LibreLinkUp a odhlášení](testy/mobil-hub-zdravi-duvody-historie-isf-karta-katalog-ai-import-potraviny-maska-llu-a-odhlaseni.md) — deset mobilních modulů, 132 test cases, 65 vlastních pomocných definic a 345 identit; rozcestník zdraví, důvody nenabídnutí historie, ISF, strop a trend na kartě návrhu, potvrzení hodnot od AI a import katalogu, vyhledání a karta potraviny, maska e-mailu LibreLinkUp a potvrzení odhlášení, bez běhu.
- [Testy mobilu: karta dávky a rozpis, zásoby a LibreLinkUp, profil a pera, nositelnosti, rychlé přidání, léčba hypoglykémie a moje data](testy/mobil-karta-davky-rozpis-zasoby-profil-pera-nositelnosti-rychle-pridani-hypo-a-moje-data.md) — devět mobilních modulů, 99 test cases, 78 vlastních pomocných definic a 386 identit; karta návrhu dávky (nový základ z historie, pojistky před stropem aktivního inzulinu, upozornění 40 %, sbalitelný rozpis), klíč idempotence zásob a formulář LibreLinkUp, profil, průvodce, pera a náplně, průvodce nositelností a zdroje dat, rychlé přidání, záznam léčby hypoglykémie a Moje data, bez běhu.
- [Testy mobilu: nastavení a akcent, výživa dne, zásoby, navigace záložek, texty doplňku a kanál alarmu, omezovač hledání a HbA1c](testy/mobil-nastaveni-akcent-vyziva-dne-zasoby-navigace-zalozek-texty-doplnku-omezovac-hledani-a-hba1c.md) — deset mobilních modulů, 54 test cases, 58 vlastních pomocných definic a 260 identit; cubit Nastavení s voláními blocTest, volba akcentu a barva záložky a karty Garmin, karta Výživa a rozsah Den, odchod ze Zásob během operace a text naskladnění, návrat záložek spodní lišty, texty doplňku a bez BLE, ztlumený kanál alarmu, omezovač hledání potravin a nejnovější HbA1c, bez běhu.
- [Testy mobilu: kontakt, riziko hypo a odmítnuté glykémie, rychlé akce, texty podle jazyka, téma, asistent ChatGPT, FAB a zásoba pera](testy/mobil-kontakt-odmitnute-glykemie-rychle-akce-texty-jazyka-tema-asistent-chatgpt-fab-a-zasoba-pera.md) — deset mobilních modulů, 101 test cases, 85 vlastních pomocných definic a 308 identit; kontakt ze serveru, riziko hypo a odmítnuté glykémie, rovnice pod dávkou a import katalogu, rychlé akce a texty notifikací, texty, data a vykání podle jazyka, čitelnost tématu, asistent ChatGPT s fotkou, FAB nad klávesnicí a podstránkami a zásoba pro odečet náplně, bez běhu.
- [Testy mobilu: sken potravin, prostřik a sken pera, denní přehled a záměr wearables, priorita zdrojů a průvodce](testy/mobil-sken-potravin-prostrik-a-sken-pera-wearables-a-pruvodce.md) — devět mobilních modulů, 113 test cases, 44 vlastních pomocných definic a 386 identit; přetížení databáze výrobků při skenu, automatický prostřik pera (pravidlo, import, IOB, odeslání, nastavení a widget), klíče a import skenu pera s rušením čtení, denní přehled a záměr wearables, priorita zdrojů a průvodce (popisek pera, cubit, verze souhlasu), bez běhu.
- [Testy mobilu: průvodce v2 – Nerušit, dřívější dokončení, brána ICR, první hodnota, navigace, oprávnění, profil, obnova postupu, léčba hypo a shrnutí](testy/mobil-pruvodce-v2-nerusit-dokonceni-brana-icr-prvni-hodnota-postup-a-shrnuti.md) — deset mobilních modulů, 73 test cases, 53 vlastních pomocných definic a 250 identit; krok Nerušit a most pro dohled, dřívější dokončení, brána ICR, první hodnota CGM, navigace a systémové Zpět, oprávnění, ICR v profilu, obnova postupu podle id, léčba hypo a shrnutí, bez běhu.
- [Testy mobilu: průvodce, zdravotní záznamy, přesné budíky, registrace, statistiky a oprávnění pro provozní tep](testy/mobil-pruvodce-zdravotni-zaznamy-budiky-statistiky-a-opravneni-tepu.md) — deset mobilních modulů, 99 test cases, 47 vlastních pomocných definic a 271 identit; prahy trendu a hodinky v průvodci, zdravotní záznamy (léčba hypa, tlak, laboratoř, senzor, zásoby), přesné budíky, zvací kód, stavy sekcí statistik a cache oprávnění pro provozní tep, bez běhu.
- [Testy mobilu: start aplikace, tep po dokončení průvodce a časové pásmo po návratu do popředí](testy/mobil-start-aplikace-tep-po-dokonceni-pruvodce-a-casove-pasmo-po-navratu.md) — tři mobilní moduly, 19 test cases, 8 vlastních pomocných definic a 60 identit; vykreslení aplikace při startu, okamžitý tep po dokončení průvodce a časové pásmo profilu po návratu do popředí (brzda, potvrzení serverem, zrcadlo pro Libre, detekce a textové kontroly napojení), bez běhu.
- [Testy mobilu: světlý režim, kontrast a barvy z tématu](testy/mobil-svetly-rezim-kontrast-a-barvy-z-tematu.md) — jedenáct mobilních modulů z 5. a 10. 11. 2026, 161 test cases, 116 definic; světlé a tmavé téma a volba vzhledu, kontrast dvojic barev podle WCAG v obou režimech, stavebnice a snímky, štítek spolehlivosti na kartě dávky, barvy glykémie a Deníku z tématu a strážci barev zapsaných natvrdo, bez běhu.
- [Testy mobilu: upozornění na změnu časového pásma a pásmo z Androidu](testy/mobil-casove-pasmo-upozorneni-zmeny-a-pasmo-z-androidu.md) — tři mobilní moduly z 31. 10. a 3. 11. 2026, 23 test cases, 35 definic; upozornění a dialog změny časového pásma, posun hodin kolem změn času, jméno pásma z Androidu a místní pásmo knihovny `timezone`, bez běhu.
- [Testy mobilu: proužek nové verze serveru a aplikace a věta o správci serveru](testy/mobil-prouzek-nove-verze-serveru-a-veta-o-spravci.md) — čtyři mobilní moduly z 27. 10., 3. 11. a 10. 11. 2026, 23 test cases, 23 definic; proužek nové verze aplikace nad `Navigator`, proužek nového vydání serveru pro všechny uživatele a věta o správci serveru bez jména majitele, bez běhu.
- [Testy mobilu: adresa a konfigurace serveru, převod jednotek, jazyk profilu a kontrola po vlně](testy/mobil-adresa-serveru-prevod-jednotek-jazyk-a-kontrola-po-vlne.md) — pět mobilních modulů z 27. 10. až 5. 11. 2026, 32 test cases, 48 definic; normalizace a jeden zdroj adresy serveru, migrace ze starší verze a zrcadlo pro pozadí, moduly serveru, jedna konstanta převodu jednotek, jazyk profilu a kontrola po vlně, bez běhu.
- [Testy mobilu: obrazovky účtu, přihlášení, Nastavení, Přehledu, exportu a karet dávky](testy/mobil-obrazovky-ucet-prihlaseni-nastaveni-prehled-a-karty-davky.md) — dvacet jedna mobilních modulů z 27. 10. až 10. 11. 2026, 193 test cases, 284 definic; ověření e-mailu, QR adresy serveru, kód obnovy hesla, pozvánky domácnosti, smazání účtu, Nastavení a Menu, Přehled, dosah odkazu na report, nahlášení problému, karty dávky a desetinná čárka, bez běhu.
- [Testy mobilu: texty aplikace sladěné s webem](testy/mobil-texty-aplikace-podle-webu.md) — jeden mobilní modul z 19. 11. 2026, 8 test cases, 12 definic; slovo „upozornění“ a „alarm“, widget GlucoBite v párování Garmin, popisky obrazovky Upozornění z lokalizace, nezměněné klíče předvoleb, text Syai a smazané nastavení odkladu, bez běhu.
- [Testy mobilu: fronta oprav dávek, úpravy jídel offline, katalog, odeslání znovu, přepnutí účtu a záchrana při synchronizaci](testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md) — jedenáct mobilních modulů z 25. 9. až 8. 10. 2026, 163 test cases, 236 definic; fronta oprav a smazání dávek, úpravy jídel a katalogu offline, nula a „nevím“ u sacharidů, odesílání po položkách, snímek maker, odeslání znovu, přepnutí účtu a souběh u záznamů léčby hypa, bez běhu.
- [Testy mobilu: barvy z tématu, úprava ruční glykémie, metadata darování, skener, texty obrazovek, ID aplikace a návrat nad kartou dávky](testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md) — jedenáct mobilních modulů z 25. 10. až 13. 11. 2026, 131 test cases, 230 definic; barvy natvrdo, úprava a smazání ruční glykémie, metadata darování, skener ZXing, texty obrazovek, ochrany po kontrole vlny, ID aplikace, návrat nad kartou dávky a oprávnění manifestu, bez běhu.
- [Testy mobilu: zásady ze serveru, texty z ARB, kontrast ikony pera a obnova stránky Syai](testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md) — čtyři moduly ze 17. 11. 2026, 35 test cases, 49 definic.
- [Testy mobilu: Syai – fronta měření, alarm do minuty, Health Connect a pojistky](testy/mobil-syai-fronta-mereni-alarm-health-connect-a-pojistky.md) — osmnáct mobilních modulů z 26. 10. až 11. 11. 2026, 141 test cases, 222 definic; souborová fronta s kurzorem a kontrakt přijímače v Kotlinu, Health Connect, zápis do místní databáze, krok na pozadí a alarm do minuty, upozornění „Syai neposílá“, ověření odesílatele, žádná ztráta měření při výpadku serveru a přepnutí účtu, karta zapnutí a vstup kalkulačky, bez běhu.
- [Testy mobilu: senzory CGM – Dexcom na pozadí, druhý senzor, přepnutí senzoru a účtu a zkouška alarmu](testy/mobil-senzory-cgm-dexcom-na-pozadi-prepnuti-senzoru-a-zkouska-alarmu.md) — osm mobilních modulů z 26. 10. až 10. 11. 2026, 88 test cases, 153 definic; Dexcom Share přímo na pozadí s odkladem a izolací účtů, diagnostika Dexcomu a plán cesty CGM, druhý senzor ze serveru, senzory po přepnutí účtu, brána tokenu služby na pozadí a zkouška alarmu nízké glykémie, bez běhu.
- [Testy mobilu: rod na tlačítkách a informace o nezapsané výměně](testy/mobil-rod-na-tlacitkach-a-informace-o-nezapsane-vymene.md) — jeden modul z 5. 11. 2026, 2 test cases, 4 definice; rod na tlačítkách a v hláškách mimo překlady a neutrální informace o nezapsané výměně náplně nebo jehly, bez běhu.

- [Starší testy matice verzí](testy/starsi-matice.md) — 88 karet patnácti celých modulů; význam historických názvů a současných očekávání.

- [Testy poplachů dohledu](testy/poplachy-dohledu.md) — 67 karet včetně řízených hodin, klientů a odesílačů.

- [Testy dohledu V 5](testy/dohled-v5.md) — 76 definic záloh, testovací brány, stavů, souhlasů, TLS a verzí.
- [Testy dohledu: sdílený conftest, živý smoke, hlídač poplachů – pořadí, zálohy, kanály, chyby a stav –, kontrakt API klienta a TLS certifikát](testy/dohled-conftest-smoke-hlidac-poradi-zalohy-kanaly-chyby-stav-api-klient-a-certifikat.md) — deset modulů, 100 test cases, 83 vlastních pomocných definic a 194 identit; sdílený conftest a atrapa backendu, ruční smoke produkce, hlídač poplachů (pořadí, zálohy, kanály, chyby a stav), kontrakt API klienta a TLS certifikát, bez běhu.
- [Testy dohledu: zdravotní blok fixtury, matice verzí D1–D8, „nevíme“ v nálezech, dohled nelže zeleně a ztracená záloha CGM](testy/dohled-fixtura-system-matice-d1-d8-nevime-nelze-lhat-zelene-a-ztracena-zaloha-cgm.md) — deset modulů, 51 test cases, 19 vlastních pomocných definic a 81 identit; dohled: zdravotní blok fixtury `/system`, matice verzí D1–D8, „nevíme“ v nálezech, dohled nelže zeleně a ztracená záloha CGM, bez běhu.
- [Testy dohledu: Garmin po metrikách a odmítnuté vzorky, oprávnění HC, kopie na NAS a pravdivý poplach, noční sada, not_started, očekávané zdroje, per-pacientský dohled a stáří chyb](testy/dohled-garmin-metriky-hc-opravneni-kopie-nas-nocni-sada-zdroje-pacientu-a-stari-chyb.md) — deset modulů, 166 test cases, 65 vlastních pomocných definic a 251 identit; dohled: Garmin po metrikách a odmítnuté vzorky, oprávnění HC, kopie na NAS a pravdivý poplach, noční sada, not_started, očekávané zdroje, per-pacientský dohled a stáří chyb, bez běhu.
- [Testy dohledu: poznámky verzí, sundaný práh a anonymizace, příručky 40 a 51, matice R-1, mounty secretů, sběr bez souhlasu, sekce webu, záloha serveru a obnova relace](testy/dohled-poznamky-verzi-prah-a-anonymizace-prirucky-sber-bez-souhlasu-sekce-zaloha-serveru-a-relace.md) — deset modulů, 149 test cases, 66 vlastních pomocných definic a 228 identit; dohled: poznámky matice verzí, sundaný práh a anonymizace, příručky 40 a 51, matice R-1, mounty secretů, sběr bez souhlasu, sekce webu, záloha celého serveru a obnova relace, bez běhu.
- [Testy dohledu: souhlasy bez znění, potvrzenky záloh, T1-D, konfigurace U14, matice U14 a U15, potraviny, karta NAS, selhaný úklid a verze](testy/dohled-souhlasy-potvrzenky-zaloh-konfigurace-matice-u14-u15-potraviny-uklid-a-verze.md) — deset modulů, 112 test cases, 29 vlastních pomocných definic a 159 identit; souhlasy bez znění, pravdivé potvrzenky záloh a úklidu, T1-D, konfigurace U14, matice U14 a U15, potraviny, karta NAS a verze, bez běhu.
- [Testy dohledu: známá závada verzí, nepřipojené wearables, selhaná záloha na NAS a ztracená záloha CGM](testy/dohled-znama-zavada-verzi-nepripojene-wearables-selhana-a-ztracena-zaloha.md) — čtyři moduly, 46 test cases, 22 vlastních pomocných definic a 72 identit; známá závada verzí, nepřipojený zdroj wearables, „záloha selhala N×“ a ztracená záloha CGM bez odznaku, bez běhu.
- [Testy nálezů z auditu serveru ve VM: hlídač dohledu a kontrola doctor](testy/vm-nalezy-hlidac-dohledu-a-doctor.md) — dva moduly ze 17. 11. 2026, 45 definic.
- [Testy oprav serveru z 19. 11. 2026: nedosažitelný backend v dohledu, parametry kontroly zdraví a datum metodiky reportu](testy/opravy-serveru-20261119-nedosazitelny-backend-health-check-a-datum-metodiky.md) — tři moduly z 19. 11. 2026, 25 definic.
- [Testy a soubory vydání serveru z 20. a 23. 11. 2026: diakritika zprávy, nginx, návrat po aktualizaci a vydání sestavy](testy/opravy-serveru-20261120-diakritika-zpravy-nginx-navrat-a-vydani-sestavy.md) — sedm modulů z 20. a 23. 11. 2026, 94 definic, a soubory vydání sestavy.
- [Testy skriptů: záloha serveru, stahování a trezor na NASu, deník selhání, brány CO BĚŽÍ a kompatibility APK, pojistka push a hlášky bez dohadu](testy/skripty-zalohy-nas-trezor-brany-co-bezi-kompatibilita-a-hlasky.md) — deset shellových modulů, 63 vlastních pomocných definic, 79 oddílů bez vlastních ID a 63 identit; zálohy serveru, stahování a trezor na NASu, deník selhání, brány CO BĚŽÍ a kompatibility APK, pojistka push a hlášky bez dohadu, bez běhu.
- [Testy skriptů: zámky, změřený cíl, useknutá záloha, provoz N4 a V5-A, historie APK a U15/U7](testy/skripty-zamky-useknuta-zaloha-provoz-n4-v5a-historie-apk-u15-u7.md) — deset modulů, 24 test cases, 58 vlastních pomocných definic a 85 identit; skripty: zámky záloh, změřený cíl, useknutá záloha a NAS, nálezy N4 a V5-A, historie APK, brána paměti, noční sada a certifikát, divný tvar a měření potravin v záloze, bez běhu.
- [Testy skriptů: zámek plné brány a vlastník deníků selhání po deployi](testy/skripty-zamek-plne-brany-a-vlastnik-deniku-po-deployi.md) — dva bashové moduly a 7 vlastních pomocných funkcí; zámek plné brány proti souběhu s nočním během a vrácení vlastníka potvrzenek a deníků selhání po deployi, bez běhu.
- [Testy skriptů: gitleaks, push bez dokumentace, hlídač CI a veřejné návody](testy/skripty-gitleaks-push-hlidac-ci-a-verejne-navody.md) — devět modulů z 24. 10. až 18. 11. 2026, 49 test cases, 65 definic; gitleaks ruční i nad exportem, push bez dokumentace a nových souborů, hlídač CI s diakritikou v cestách, dokumenty bez uživatelských jmen, veřejné návody bez serveru autora a pojistky návodu výměny klíčů, bez běhu.
- [Testy skriptů: sestavení hodinek skriptem sestav-hodinky.ps1](testy/skripty-sestaveni-hodinek-skriptem-sestav-hodinky.md) — jeden modul z 30. 10. až 5. 11. 2026, 19 test cases, 27 definic; kódy kroků, vlastní klíč a ID, tvar a zakrytí adresy, paměť pozadí, diagnostika bez tajemství a návod, bez běhu.
- [Testy skriptů v shellu a PowerShellu: odmítnutí push, skripty bez OneDrive, záloha na NAS a brána závislostí](testy/skripty-shell-powershell-push-onedrive-zaloha-nas-a-brana-zavislosti.md) — pět skriptů z 24. 10. až 3. 11. 2026, 20 pojmenovaných funkcí; odmítnutí push, skripty bez OneDrive, záloha, předání a převzetí přes NAS a dočasné doplnění závislostí v bráně, bez běhu.
- [Testy skriptů: ID aplikace hodinek z konfigurace a jeho uložení](testy/skripty-id-aplikace-hodinek-z-konfigurace-a-jeho-ulozeni.md) — dva moduly z 30. 10. a 3. 11. 2026, 56 test cases, 41 definic; ID aplikace widgetu a ciferníku z konfigurace, zástupné ID a jeho uložení, bez běhu.
- [Testy skriptů: stěhování serveru, pojistky rozbalení a secrety dohledu](testy/skripty-stehovani-serveru-pojistky-rozbaleni-a-secrety-dohledu.md) — šest modulů ze 3. až 5. 11. 2026, 34 test cases, 33 definic; zákaz produkční obnovy, heslo a šifrování balíku, pojistné výpisy databáze, nešifrované pojistky a místo secretů dohledu, bez běhu.
- [Testy skriptů: nasazení backendu a dohledu, compose, redeploy, nginx a umask](testy/skripty-nasazeni-backendu-a-dohledu-compose-redeploy-nginx-a-umask.md) — dvanáct modulů z 28. 10. až 10. 11. 2026, 109 test cases a 3 parametrizace podle souborů, 116 definic; návrat bez databáze, `--env-file` u compose, `dashboard.env` při nasazení dohledu, vzor `deploy/`, jmenovité vyloučení hlášky, brána obsahu dohledu, port mimo 443, plný hash, log ověření e-mailu a umask, bez běhu.
- [Testy skriptů: sestavení APK, oprávnění a aapt2, rozpad změn a gen-l10n](testy/skripty-sestaveni-apk-opravneni-aapt2-rozpad-zmen-a-gen-l10n.md) — šest modulů z 29. 10. až 9. 11. 2026, 46 test cases, 57 definic; `aapt2` podle `sdk.dir`, brána oprávnění APK, rozpad změn mimo commit, APK = commit jen podle `mobile/`, komentář v `build_info.py` a kontrola `flutter gen-l10n`, bez běhu.
- [Testy skriptů: kontrola zdraví, shoda hostu a commitu a brána CO BĚŽÍ](testy/skripty-kontrola-zdravi-shoda-hostu-a-commitu-a-brana-co-bezi.md) — pět modulů z 29. 10. až 18. 11. 2026, 41 test cases, 32 definic; standardní vstup u docker exec, shoda hostitele e-mailu a App Linku, plný hash commitu a falešná zastavení a zápis instalace v bráně CO BĚŽÍ, bez běhu.
- [Testy skriptů: ID aplikace z otisku podpisového klíče a brány skriptu build-apk.ps1](testy/skripty-id-aplikace-z-otisku-klice-a-brany-build-apk.md) — tři moduly z 29. 10. až 11. 11. 2026, 40 test cases, 36 definic; ID aplikace z otisku podpisového klíče se skutečným Gradlem, stráž ID autora a úklid výjimky po buildu, brána změny ID, kontrola generované lokalizace a přesná adresa serveru ve skriptu sestavení APK, bez běhu.
- [Testy skriptů: odpojené nasazení přes ssh, zámek nasazení, umask po git pull a otisk v evidenci](testy/skripty-odpojene-nasazeni-zamek-umask-a-otisk-v-evidenci.md) — čtyři moduly z 5. až 9. 11. 2026, 37 test cases, 37 definic; odpojený běh nasazení, který přežije pád ssh, dočtení výsledku, zámek proti souběžnému nasazení s kódem 96, `umask 022` a práva po `git pull`, strážce čitelnosti v redeploy a poslední otisk v evidenci, bez běhu.

- [ExportPage: náhled, dialogy, sdílení a animace](mobile/export-obrazovka.md) — všech 62 definic, z nich 60 nových a dvě převzaté se stejnými ID.

- [Mobilní export: serverový stav, URL v telefonu a odvolání](mobile/vydane-odkazy.md).

- [Mobilní export: jednorázová volba zdrojů a chování při chybě](mobile/report-nepouzivane-zdroje.md).

- [Mobilní export: typování, null hodnoty a sdílené seznamy náhledu](mobile/report-nahled-modely.md).

- [Omezení veřejného reportu na češtinu](backend/report-jazyk-omezeni.md).

- [Místní glykémie — všechny dotazy a změny](mobile/glykemie-dao.md).

- [Potvrzení odmítnutých glykémií](mobile/odmitnute-glykemie.md).

- [Kontrola dvojího zápisu dávky](mobile/dvoji-zapis-davky.md).

- [Celá stránka Deníku: 208 definic](mobile/denik.md).

- [Celá obsluha čtení pera: 112 definic](mobile/pen-sken.md).

- [Převzetí dokumentace webu z určené revize](web/prevzeti-dokumentace.md).

- [Celý klient Oura: 50 definic](mobile/oura-klient.md) a [současný celý router: 21 definic](backend/oura-router.md).

- [Celá konfigurace dohledu: nastavení prostředí a provozní deklarace](dohled/konfigurace.md).

- [Kontakt, klient a veřejné adresy](backend/kontakt-a-adresy.md) · [Mobilní kontakt a dlaždice](mobile/kontakt.md).

- [Zásady ochrany osobních údajů ze serveru: endpoint, služba a texty](backend/zasady-ochrany-dat-ze-serveru.md) · [Mobilní klient a dialog zásad](mobile/zasady-ochrany-dat.md) · [Překlady pro texty mimo widgety a pro notifikace](mobile/texty-mimo-widgety.md).

- [Hlášky synchronizace a historie smazané léčby](mobile/sync-hlasky-a-historie.md).

- [Souhrn HbA 1 c](mobile/nejnovejsi-hba1c.md) · [IOB na Přehledu](mobile/iob-prehled-karta.md).

- [Prahová alarmová cesta](mobile/alarm-prah-a-opakovani.md) a [texty alarmů](mobile/texty-alarmu.md) — devět vybraných definic pozadí a všech 17 definic textového katalogu.

- [Hlavní rámec aplikace](mobile/hlavni-ramec.md) a [definice rychlých akcí](mobile/definice-rychlych-akci.md) — současné MainScaffold 31 a factory 6 definic; lifecycle nově source-only.


[Worker webu 2](web/web2-worker.md): všech 50 vlastních funkcí a callbacků šesti modulů – směrování, Access zámku, odpovědí, odběru a zkušebního AI pomocníka (`bot.js`). Kontext: [průchod požadavku](../technika/web2-worker.md).


[Fórum webu 2](web/web2-forum.md): 113 vlastních funkcí a objektů sedmi modulů `web2/worker/forum/` – rozcestník, přihlášení, databáze D1, pravidla, hlídač příspěvků, upozornění e-mailem a stránky fóra.


[Pomocník, znalosti a testy fóra webu 2](web/web2-pomocnik-a-testy-fora.md): 41 karet vlastních funkcí a testů čtyř souborů – prohlížečový pomocník `pomocnik.js`, sestavení znalostí `bot-znalosti.mjs` a testy `bot.test.js` a `forum.test.js`; tři stránky Astro fóra a pomocníka vlastní funkce nemají.


[Data a stránky vydání webu 2](web/web2-vydani.md): všech 20 funkcí/callbacků sedmi nových souborů s [kontextem datového toku](../technika/web2-vydani.md).


[Sestavovací vrstva webu 2](web/web2-sestaveni.md): 26 funkcí/callbacků a 1 hlavní logická jednotka s [technickým kontextem](../technika/web2-sestaveni.md).


[Navigace a pojmy webu 2](web/web2-navigace.md):28 funkcí/callbacků a 4 logické jednotky s [mapou stránek](../technika/web2-navigace.md).


[Obsah a hledání webu 2](web/web2-starlight.md):6 funkcí+14 logických jednotek se [zdůvodněným skupinovým záznamem koster](../technika/web2-starlight.md).


[Přehled funkcí webu 2](web/web2-funkce.md): jedenáct funkcí a sedm datových/šablonových jednotek.


[Průvodní stránky webu 2](web/web2-pruvodni.md): sedm funkcí a osm logických jednotek jedenácti zdrojů.


[Komunikační a stavové šablony webu 2](web/web2-komunikace.md): dvanáct vlastních logických jednotek se zdrojovým přezkumem.


[Úvod, galerie a klientské skripty webu 2](web/web2-uvod.md):28 funkcí a devět logických jednotek.


[Vlastní CSSwebu 2](web/web2-styly.md):16 logických rodin, úplné zdrojové parserové pokrytí bez browserového tvrzení.


[Testovací pomocníci webu 2](web/web2-testy.md):23 jednotlivých helperů/callbacků a devět výslovných skupin 83 případů.

- [Testy webu a studie: pomocníci odběru novinek, zámku náhledu, převzetí dokumentace, kontroly výstupu a přihlášky do studie](testy/web-pomocnici-testu-odberu-zamku-prevzeti-kontroly-dist-a-prihlasky-do-studie.md) — šest modulů, 6 pomocných definic a 6 identit; pět pomocných definic webu vedle přijatých karet téže definice a helper přihlášky do studie se sedmi dosud neevidovanými případy jako novými symboly mimo C1; bez běhu.


[Konfigurace a vlastní CI webu 2](web/web2-konfigurace.md):13 logických jednotek včetně odůvodněného záznamu generovaného locku.


[Hlavní sestavení lékařské zprávy](backend/report-skladani.md): význam `_build_html`, vstupy, výsledek, účinky a vazby na dříve popsané helpery.

[Formátování čísel serverového reportu](backend/report-format-cisel.md): česká desetinná čárka, technická anglická větev, meze validace a oddělení viditelného textu od SVG/JavaScriptu.


[Vložený JavaScript grafů reportu](backend/report-grafy-javascript.md):113 jednotlivých grafových funkcí a jeden inline handler.


[Čas, formátování a skutečně podaná dávka reportu](backend/report-cas-a-podane-davky.md):14 definic v datové části exportu.


[CGM výběr a pokrytí reportu](backend/report-cgm-vyber-a-pokryti.md):31 definic od filtrů přes segmentaci po datové brány.

[Diagnostika časového pokrytí CGM](testy/cgm-pokryti-diagnostika.md): osm helperů, datový typ s konstruktorem a dvanáct přesných skupin celého diagnostického modulu; source-only, bez běhu a klinického orákula.


[MODD, CONGA a sestavení bloků](backend/report-numerika-a-bloky.md):14 definic, včetně rozhodovacích a řadicích callbacků.


[Reportové epizody, zotavení a frekvence](backend/report-epizody-zotaveni-frekvence.md):11 definic včetně převodů L 2 a kompatibilních callbacků.


[Oura, snídaně, probuzení a ranní vzestup](backend/report-oura-a-rano.md):17 definic včetně časových a hodnotových callbacků.


[Vzorce, hodinová okna, bazál a stres](backend/report-vzorce-a-stres.md):15 definic včetně vnitřních korelačních a řadicích helperů.


[Souhrnné a denní Wellness](backend/report-wellness.md): pět jednotlivých definic včetně stavové a bodové vnitřní funkce.


[Spánkové a Body Battery reportové funkce](backend/report-spanek-bb.md): jedenáct definic včetně kompatibilních obalů a dvou vnitřních aritmetických helperů.


[Aktivita, dech, tep a reportová schema](backend/report-wearable-schema.md): devět definic, jejich vstupy, výstupy, chyby a vazby.


[Týdenní vzorce a aktivní/víkendové dny](backend/report-heatmap-aktivita.md): deset definic včetně vnitřních početních a řadicích helperů.


[Jídelní okna, noc a stacking](backend/report-jidlo-noc-stacking.md): šest jednotlivých definic včetně diagnostického a řadicích helperů.


[Rescue souhrn, párování a scatter](backend/report-rescue.md): šest jednotlivých definic, změny epizod v paměti a rozdílné převody množství.


[Hyper epizody, následný vzestup a lookup](backend/report-tar-rebound.md): sedm definic včetně hranic časových řezů, neznámých hodnot a chyb kontraktu.


[Medián a klasifikace hyper souvislostí](backend/report-tar-souvislosti.md): tři definice, vyloučení vlastního jídla, mutace epizod a čtecí prefetch.


[Phantom detektor, ISF a denní AUC](backend/report-phantom-isf-auc.md): pět definic včetně vnořeného nearest výběru a přesných kontraktů přenosu.


[Hypo kontext a M 241 fallback](backend/report-hypo-souvislosti.md): čtyři definice, čtecí query, mutace epizod a meze příčinného výkladu.


[Večerní DIA / nalačno](backend/report-vecer-nalacno.md): sedm definic, parametrický wrapper, denní páry, nejbližší IOB a dvouhodinový časový lookup.


[Korekce / jídla / PPG / CGM bloky](backend/report-korekce-jidla-bloky.md): devět definic včetně obou řadicích callbacků a sdílené coverage brány.


[Zdroje a zobrazené dny reportu](backend/report-zdroje-metadata.md): sedm definic včetně vnořených sestavovačů, CGM segmentů a R-1.9.

[Diagnostika segmentů CGM](testy/cgm-segmenty-diagnostika.md): celý modul, patnáct existujících evidenčních klíčů, vlastní helpery a čtrnáct přesných skupin; časové podmínky, metadata a SQL text bez běhu.


[Obal sestavení reportu a vynechání](backend/report-vynechani-sestaveni.md): jedenáct definic včetně metod manageru, listeneru a jeho callbacku.


[Řazení denních bodů reportu](backend/report-denni-profily.md): jedna callbacková karta s charakterizací celé denní smyčky; celé hlavní jádro zůstává samostatným otevřeným rozsahem.


[Zdravotní řady a laboratoře reportu](backend/report-zdravi-laboratore.md): šest definic včetně společných periodových query, souhrnu tlaku a tří callbacků hlavního jádra.


[ISF pro událost a dávkový řetězec reportu](backend/report-jadro-davky-jidla.md): dvě vnořené definice s vazbou na původní odhad a explicitní dávkové propojení.


[Společné jádro reportu a trojice CONGA](backend/report-jadro-zaklad.md): úplné významové čtení toku, omezený důkaz původních souhrnných bloků a samostatný callback.


[Datová cache a snapshot reportu](backend/report-cache-snapshot.md): devět původních definic s rozlišením řízení, čistého kontextu, SQL a externích cílů.


[AGP a historické období reportu](backend/report-trend-agp.md): jedenáct definic včetně třídy okenní arbitráže a CPU callbacku.


[Exportní odkazy a CSV](backend/report-export-tokeny-csv.md): posledních šestnáct definic export_report. Všech 264 symbolů modulu má významovou referenci; druh a rozsah běhového důkazu je nadále oddělený.


[Nové stránky a události webu 2](web/web2-struktura.md) doplňují stávající reference po přestavbě 0.34.0: Co to je, Je to pro mě (od 19. 11. 2026 zrušená, karty jsou vyřazené jednotky), Už používám, Pomoc a sdílené milníky.


[Výpočet rychlosti CGM](mobile/cgm-rychlost.md): společná čistá funkce, dva lokální průměry a alarmový obal.


[Řízení monitorování CGM](mobile/cgm-monitoring-rizeni.md) dokumentuje 20 původních metod a jejich chybové/kompatibilní větve.


[Přenosová okna a značky CGM](mobile/cgm-prenos-a-okna.md): devět funkcí a návaznost parseru, pullu, fallbacku a POST.


[Adaptéry alarmových řad CGM](mobile/cgm-alarm-adaptery.md): třináct definic včetně enumu a callbacků, převod map a čerstvost.

[Skupiny menu webu 2](web/web2-menu.md): šestnáct nových událostí a helperů po přestavbě 0.35.0, s výslovnými stabilními identitami.

Garmin: [32 uzlů current](garmin/current-cache.md), [8 uzlů komplikací](garmin/complications.md), [45 uzlů vývojových sond](garmin/cifernik-sondy.md), [11 konfiguračních jednotek](garmin/konfigurace-cifernik.md).

[18 mobilních definic provozního stavu CGM](mobile/cgm-provozni-stav.md) — rozdíl času měření a cyklu, záznam chyb, nositelné záměry.

[10 definic cache oprávnění CGM](mobile/cgm-cache-opravneni.md) včetně pojmenovaných událostí dokončení a timeoutu HC.

[Sedm definic sestavení tepu a testovací notifikace](mobile/cgm-tep-sestaveni.md).

[23 definic provozního reportéru](mobile/monitor-heartbeat-reporter.md) a [pět uzlů watchdogu s arm helperem](mobile/monitor-watchdog.md).

[Pět definic přístupu CGM a LLU](mobile/cgm-pristup-a-llu.md).

[Dvanáct definic připomínek a samostatných kontrol CGM](mobile/cgm-pripominky-a-kontroly.md).

[Deset definic životního cyklu CGM](mobile/cgm-zivotni-cyklus.md) včetně pěti pojmenovaných událostí.

[Pět definic celé synchronizace CGM](mobile/cgm-synchronizace-celek.md) doplňuje výklad všech 132 inventarizovaných definic background_cgm_service.dart. Počet není důkaz klinické správnosti ani dokončení celého mobilu.

[Všech 35 definic společného plánovače](mobile/presne-budiky.md), s odděleným zdrojovým a runtime druhem důkazu.

[Zbývajících 25 definic historie a předání klepnutí](mobile/historie-a-klepnuti.md) doplňuje celý modul na 28 karet s odkazy na tři dřívější definice.

[21 plánovacích a rozhodovacích definic denní připomínky](mobile/denni-pripominka-plan.md); stavová část služby pokračuje.

[Pět definic serverové řady/delty a 22 definic původních testů](backend/garmin-cifernik-server.md); původní pytest suite je pouze zdrojově přezkoumaná.

[GlucoBite Face — všech 64 definic](garmin/face.md) · [Sestavovací skript a konfigurace —10 jednotek](garmin/sestaveni-face.md) · [Sedm původních statických pojistek a šest helperů](vyvoj/widget-staticke-pojistky.md). Odstraněné sondy jsou výslovně vyřazené; původní kotvy zůstávají kvůli dohledatelnosti.

[Veřejný skript sestav-hodinky.ps1 — 31 karet](garmin/sestav-hodinky.md): hlavní tok a 30 funkcí skriptu, který z kopie projektu přeloží widget i ciferník pro jeden model vlastním podpisovým klíčem a s vlastními ID aplikací.

[Verze a kompatibilita dohledu](dohled/verze.md) zahrnuje původní W-CIF i W-CIF 2 testové definice; [matice nasazené 1.17.3](dohled/matice-verzi.md) rozlišuje 131 deklarovaných řádků od skutečného nasazení a chybějících widgetových řádků 1.29/1.30.

[Dva nové časové helpery Dexcomu a devět původních časových testových definic](backend/dexcom-zarovnani.md) navazují na [tři základní vstupy úlohy](backend/sber-planovane-ulohy.md).

[Původní bolusové testy Garminu](backend/garmin-bolus-testy.md) vysvětlují zbývajících sedm definic společného W-CIF 2 testového souboru; [časové testy Dexcomu](backend/dexcom-zarovnani.md) vysvětlují ostatních devět.

[Aktuální obsah webu 2](../technika/web2-obsah037.md) znovu prověřuje 16 dosavadních karet šesti souborů. Čtyři callbacky SCim mají shodné AST a výslovně pojmenované role; šablony a CSS mají vlastní nový výklad bez zaměnění za runtime aplikace.

[Nasazení backendu a společná SSH vrstva](provoz/deploy-ssh.md): 21 funkcí, devět callbacků, šest řídicích částí a G5. Výklad všech 37 položek, 35 karet v kapitole a dvě související reference; source-only části jsou odlišené od 30 nových vybraných kontrol.

[Ochrana odesílacího rsync přenosu](provoz/nasazeni-a-pull-guard.md): dvě shellové funkce a celý řídicí tok, odmítnutí, návrat přenosu a meze zápisu potvrzení; source-only bez běhu.

[Pomocník vlastního serveru `deploy/glucobite.py` a testy P2](provoz/deploy-glucobite.md): sedm příkazů (`install`, `doctor`, `dohled-klic`, `assetlinks`, `reset-heslo`, `backup`, `update`), všech 41 definic pomocníka, 23 definic testů P2 a přehled obsahu složky `deploy/`.

Navazující reference složky `deploy/`: [skripty stěhování](provoz/deploy-stehovani.md) – 6 definic dvou programů Python, které skripty předávají kontejneru backendu; [provozní testy Run7 a RUN8](provoz/deploy-testy-provoz.md) – 65 definic sedmi modulů; [testy RUN9 pomocníka, obnovy a záloh](provoz/deploy-testy-run9.md) – 61 definic čtyř modulů; [testy veřejných návodů a podkladů webu](provoz/deploy-testy-navody.md) – 47 definic deseti modulů.

[Otevřený widget — data](garmin/otevreny-widget-data.md) a [hlavní view](garmin/otevreny-widget-obrazovka.md) pokrývají všech 67 deklarací dvou modulů. [Nasazovací obal dohledu](provoz/nasazeni-dohledu.md) má šest funkcí a čtyři řídicí části; [metadata verze a ignorování](provoz/verze-a-ignorovani.md) dvě konstanty a jednu konfigurační jednotku. Druhy důkazů zůstávají samostatné.

[Zbývajících 29 definic denní připomínky a recordtyp](mobile/denni-pripominka-stav.md), s rozlišením 16 nově vykonaných definic a zdrojových částí.

[Všech 25 definic fronty oznámení](mobile/fronta-planovanych-oznameni.md), se 35 novými RAM scénáři a samostatně vymezenými zdrojovými typy/helpery.

[Všech 41 deklarací životního cyklu widgetu](garmin/zivotni-cyklus.md), výhradně se zdrojovým/API důkazem; žádné nové nativní případy.

[Všech 54 deklarací párovacího klienta](garmin/parovani-klient.md), včetně request tříd a jejich návratových i chybových větví. Ověření je výhradně zdrojové.

[Všech 74 deklarací stavové a kreslicí vrstvy Garminu](garmin/zobrazeni.md): Info, GlanceView/Net, Draw a DrawFg. Individuální zdrojový výklad bez nových nativních případů.

[Všech 35 deklarací Garmin Cursors/Samples/Queue](garmin/sber-fronta-kurzory.md), se samostatnými významy a zdrojovými mezemi. Žádné nové nativní případy.

[Všech 45 deklarací Activities/Background](garmin/aktivity-pozadi.md), se samostatnými vstupy, účinky a chybovými i časovými mezemi. Zdrojový přezkum bez nových nativních případů.

[Všech 47 deklarací Diag/Probe](garmin/diagnostika-sonda.md) s individuálním významem a vazbami. Tím je pokrytý i poslední dříve zbývající blok deklarací Monkey C, jehož celková shoda se ověřuje samostatně.

## Vlastní nativní relace pera

- [NovoPen session: všechny definice](android/novopen-session.md).
- [Přesný výsledek 53 syntetických JVM kontrol](android/novopen-kontroly.md).

- [NovoPen Android plugin: všechny definice](android/novopen-plugin.md).

- [MainActivity a Libre2Auth: všech 75 definic](android/main-activity.md).
- [MainActivity: 87 izolovaných kontrol](android/main-kontroly.md).

- [Průvodce V2: všech 52 navigačních definic](mobile/pruvodce-navigace.md).
- [Průvodce: všech 26 definic společných karet a kontraktu kroku](mobile/pruvodce-karty-a-kontrakt.md).
- [Průvodce V2: všech 21 definic termínu kontroly](mobile/pruvodce-termin-kontroly.md).

- [Všech 34 definic datového řadiče Deníku](mobile/denik-cubit.md).

- [Všech 54 definic jídelního DAO a tabulky](mobile/jidelni-udalosti-dao.md).

- [Všech 17 definic jídelního repozitáře a entity](mobile/jidelni-repozitar.md).

- [Všech 51 definic DAO a tabulky léčby hypo](mobile/lecba-hypo-dao.md).

- [Všech 124 definic inzulinového DAO](mobile/inzulinove-davky-dao.md) a [22 definic schématu](mobile/inzulinove-davky-schema.md).

- [67 nově doplněných definic DashboardBloc](mobile/dashboard-bloc.md), vedle tří již samostatně popsaných helperů.

- [25 dalších definic Oura provideru a autentizace](backend/oura-provider-auth.md); původní orchestrátor zůstává ve své již přijaté referenci.
- [Oprava staré připravenosti ve skóre spánku Oura](provoz/oprava-oura-skore.md) — sedm vlastních funkcí a celý modul; ověřování, plán, záloha a podmíněný zápis bez provedené opravy.

- [23 vlastních definic Dexcom Share](backend/dexcom-share-provider.md) — provider, veřejné handlery a schémata.

- [21 serverových definic senzorových relací](backend/senzorove-relace-zivotnost.md) včetně validátorů a časové sort role.

- [Devět vlastních definic archivu upozornění](backend/notifikace-archiv-historie.md).

- [36 vlastních definic připomínek](mobile/pripominky-zivotni-cyklus.md), včetně starých tlačítek a samostatných stavových bran.

- [186 dalších vlastních definic SyncService](mobile/synchronizacni-sluzba.md);43 dosavadních karet zůstává na původních místech.

- [Health Connect a časové helpery:26 definic](backend/health-connect-ingest-cas.md).
- [Export a audit:21 definic](backend/export-audit-kontrakty.md).

- [Všech 75 definic pizza připomínky a textů](mobile/pizza-pripominky.md).

- [Historie a detail oznámení:29 definic](mobile/historie-oznameni-ui.md).

- [Příjem provozního tepu:7definic](backend/provozni-tep-prijem.md).
- [Redakce access URL:7definic](backend/redakce-access-url.md).

- [Na pero:hlavní funkce](backend/na-pero-helper.md) a [helpery celého modulu](backend/na-pero-kontrakty.md).
- [Přepočet gramáže léčby](backend/rescue-gramaz-helpery.md),[backend kontrakty](backend/rescue-carbs-kontrakty.md) a [RescueItem](mobile/rescue-item.md).
- [Výpočty a renderery Přehledu](mobile/cgm-prehled-helpery.md).
- [Renderer predikce hypo](mobile/predikce-hypo-renderer.md).

- [Izolované případy tepu,času a exportu](backend/overeni-tep-cas-export.md).

- [UserRepository a výchozí kategorie](backend/ucet-kategorie-bootstrap.md).

- [Jádro náplně a jehly](mobile/napln-a-jehla-jadro.md):34individuálních definic.

- [115 definic stránky Upozornění](mobile/nastaveni-oznameni.md).

- [AppRouter:46individuálních definic a4zachované autority](mobile/smerovani-aplikace.md).

- [Dialog léčby](mobile/dialog-lecby-hypo.md), [katalog](mobile/katalog-lecby-hypo.md), [HTTP feed](mobile/lecba-hypo-http.md), [nastavení](mobile/nastaveni-katalogu-lecby.md) a [průvodce](mobile/pruvodce-katalogem-lecby.md): každá vlastní definice má samostatný výklad.

- [Timeout veřejného reportu](backend/verejny-report-timeout.md), [hodinová okna](backend/denni-okna.md) a [korekční upozornění](backend/korekcni-upozorneni.md): samostatné kontrakty každé vlastní funkce.

- [Statistiky](mobile/inzulinove-statistiky-ui.md), [InfoButton/StatTile](mobile/napoveda-a-statisticke-dlazdice.md) a [krok životnosti senzoru](mobile/pruvodce-zivotnosti-senzoru.md): individuální definice a jejich návaznosti.

- [Individuální definice stránky zásob](mobile/zasoby-stranka.md),včetně každé události formulářů a seznamu.

- [Čtyři funkce ranní zátěže](backend/ranni-zatez.md) a [tři funkce informativní nemoci](backend/ukazatele-mozne-nemoci.md).

- [Čtyři definice citačního formatteru](backend/citace-reportu.md),včetně vlastní role náhrady markerů.

[Čtyři serverové textové funkce](backend/textove-cisteni.md): každá má vlastní účel, vstupy, výstup, algoritmus, vedlejší účinky, chyby, callery a časový kontrakt.

[90 definic propojeného toku zásob](mobile/zasoby-tok.md): API, repository, naskladnění, průvodce, statistická karta a monitor s22stabilními callback rolemi.

[Sportovní názvy](backend/sportovni-taxonomie.md), [verze a společné API](backend/verze-a-api-pomocnici.md), [vývojářská bezpečnostní pojistka, retry a dataset](backend/kostry-a-dataset.md): 22 individuálních definic včetně tří aktuálních symbolů neutrální bezpečnostní brány.

[73 definic mobilní senzorové služby](mobile/senzorove-relace-sluzba.md): jednotlivé vstupy, výsledky, souběh a hranice chyb.

[74 definic správy senzorových relací](mobile/senzorove-relace-ui.md) a [22 definic přehledu a transportu](mobile/senzor-prehled-api.md); tři původní časové helpery mají zachované vlastní důkazy.

[Skript APK](provoz/build-apk-skript.md) a [skript Garmin widgetu](provoz/build-widget-skript.md): 29 původních funkcí, 23 vložených rolí a dva logické vstupy, jednotlivě s přesným významem.

[Veřejný skript sestav-apk.ps1 — 5 karet](provoz/sestav-apk.md): hlavní tok a čtyři funkce výpisu skriptu, který spustí `flutter pub get` a `flutter build apk` veřejného postupu a ukazuje průběh sestavení v procentech.

[Tabulková brána CO BĚŽÍ](provoz/brana-co-bezi.md) a [brána kompatibility APK](provoz/brana-kompatibility-apk.md): všech 29 vlastních definic, textové heuristiky a návratové stavy.

[Nasazovací shell backendu](provoz/nasazovaci-shell-backendu.md): oba současné helpery a celý řídicí tok; záloha, brána shody, Compose, oprávnění a návrat pouze kódu. Zdrojový kontrakt bez provedeného nasazení.

[Oprava vlastníka a režimu datových složek](provoz/oprava-prav-datovych-slozek.md): celý shell, jediný vlastní helper, paměťový záznam vlastníků a hranice částečné obnovy; source-only bez změny skutečných práv.

[37 izolovaných případů mobilní deduplikace](mobile/health-connect-overeni-dedup.md).

[Health Connect na popředí](mobile/health-connect-popredi.md) a [čisté pomocníky deduplikace](mobile/health-connect-deduplikace.md).

[Místní CI informačního webu: vlastní funkce, callback a celé řídicí toky](web/lokalni-ci.md).

[LibreLinkUp v telefonu](mobile/librelinkup-sluzba.md): úplné významy služby, výběru člověka, výsledků a foreground alarmového adaptéru.

[Správa inzulinových per](mobile/inzulinova-pera-stranka.md):149individuálníchdefinic a74událostníchrolí.

[Kontrola běhových požadavků](provoz/brana-behovych-zavislosti.md): devět Python helperů a společný shellový koordinátor.

[Stránka senzoru Libre](mobile/libre-senzor-stranka.md): úplná reference všech vlastních definic a ovladačů připojení.

[Dexcom detail a připojovací dlaždice](mobile/dexcom-senzor-a-pripojeni.md): úplné významy vlastních definic, polí a callbacků.

[Přímé Dexcom Share na pozadí](mobile/dexcom-prime-pozadi.md): 36 vlastních jednotek, sdílený odklad a hranice alarmové cesty.

[Průvodce přidáním pera](mobile/pridani-pera-pruvodce.md): úplná reference 89 vlastních definic a 32 doplňkových polí.

[Historie parametrů K9](backend/historie-parametru-profilu.md): čtrnáct vlastních definic a devatenáct datových kontraktů.

- [35 definic otázky k pizza dávce a detailové volby](mobile/pizza-dotaz-a-volba.md).
- [12 definic řádku zrušené připomínky](mobile/pripominka-zrusena-radek.md).
- [11 definic upozornění na neúplnou dávku](mobile/pen-neznama-davka-varovani.md).

## Darování dat a výzkumný importer

Backend: [modely](backend/darovani-dat-modely.md), [API schémata](backend/darovani-dat-schemata.md), [handlery](backend/darovani-dat-api.md), [monitor a migrace](backend/darovani-dat-monitor-migrace.md), [identita a souhlas](backend/darovani-dat-identita-a-souhlas.md), [čtení](backend/darovani-dat-cteni.md), [formát](backend/darovani-dat-format.md), [služby](backend/darovani-dat-sluzby.md).

Mobil: [modely a API](mobile/darovani-dat-modely-a-api.md), [řízení](mobile/darovani-dat-rizeni.md), [stránka](mobile/darovani-dat-stranka.md), [průvodce](mobile/darovani-dat-pruvodce.md), [komponenty](mobile/darovani-dat-komponenty.md), [vazby](mobile/darovani-dat-vazby.md), [testové zdroje](mobile/darovani-dat-testy.md).

[Karta nabídky darování na Přehledu](mobile/prehled-darovani-karta.md): 31 karet widgetu „Chcete pomoci výzkumu diabetu?“ a jeho dvou testů. Nabídka je od vydaného APK 1.46.1+61 uvnitř karty glykémie a od APK 1.46.2+62 (`6e7f910f1`) pod ní; umístění hlídá test `darovani_karta_mimo_hero_2026_11_16_test.dart`.

Přenos a nová pole: [schránka a dokumenty serveru](backend/darovani-schranka-a-dokumenty.md), [údaje a účely](backend/darovani-udaje-a-ucely.md), [migrace 0106](backend/darovani-dat-migrace0106.md), [pole schémat](backend/darovani-dat-schranka-pole.md), [mobilní dokumenty](mobile/darovani-dat-dokumenty.md), [Worker](schranka/worker.md) a [jeho testové náhrady](schranka/testy-a-falesne-r2.md). Úplné rozdělení čtenářů a podrobných kapitol uvádí [mapa darování](../technika/darovani-dat-mapa.md).

Lokalizační nástroje: [přidávání](mobile/lokalizacni-nastroje-add.md), [kontrola](mobile/lokalizacni-nastroje-check.md), [generátor](mobile/lokalizacni-nastroje-gen.md). Úplný postup je ve [vývojářské příručce](../vyvoj/lokalizacni-nastroje.md).

[Backendové testy F9/K9 a izolace účtů](backend/testy-f9/README.md):367 individuálních definic,51 deklarací a souvislosti s vývojovým průvodcem.

[Telefonní párovací HTTP klient a jeho 25 definic](mobile/garmin-parovani-api-klient.md) popisuje kód, dva kroky potvrzení, odpovědní modely a správu zařízení; doklad je zdrojový.

[Starší telefonní Garmin token](mobile/garmin-token-telefon.md): všech 11 definic služby, sedm polí a přesné účinky migrace/obnovy/úklidu.

- [Všech 48 jednotek DAO katalogu jídel a kategorií](mobile/jidelni-dao.md) — včetně predikátů a řazení, odlišně od DAO konkrétních jídelních událostí.

Vlastní server v mobilu: [konfigurace, migrace a identita](mobile/server-config.md), [rozhodovací logika změny](mobile/server-pole-logika.md), [widget, akce a potvrzení](mobile/server-pole.md) — 75 symbolů tří modulů.


[Zdroj glykémie a karanténa na dávkových kartách](mobile/davkove-karty-zdroj-a-karantena.md) vysvětluje dohledání popisku, nejednoznačnost, čekání a odlišné stavy bez změny výpočtu dávky.
