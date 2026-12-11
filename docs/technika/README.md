# Technická příručka

- [Tmavý, světlý a systémový režim](volba-rezimu-vzhledu.md) — výběr, zaškrtnutí a rozdíl mezi zavřením a uložením.

- [Ukládání režimu vzhledu](rezim-vzhledu-uloziste.md) — výchozí volba a meze potvrzení zápisu.

- [Oprava a smazání ruční glykémie v historii](rucni-glykemie-historie-editor.md)

- [Serverová oprava a soft delete ruční glykémie](rucni-glykemie-server.md)

- [Místní úklid po smazání účtu](uklid-po-smazani-uctu.md)

- [Ruční glykémie: místní změny a jejich potvrzení](rucni-glykemie-mistni-zmeny.md)

- [M3: diagnostické pokrytí, volba varianty a výstupy](m3-rekalibrace-pomocnici.md)

- [M3: ladění generalizace ve výzkumném skriptu](m3-ladeni-generalizace.md)

- [M3: skládání externích potvrzení a výzkumná brána](m3-slouceni-externich-potvrzeni.md)

- [Diagnostické parametry a Libre seed vstupy](diagnosticke-parametry-a-libre-seed.md)

- [Migrace 0072–0076: deklarace jídla, zdroj předpovědi, OAuth a Garmin](migrace-0072-0076-jidlo-oauth-garmin.md)

- [Migrace 0067–0071: diagnostika, změnové kurzory a rescue](migrace-0067-0071-diagnostika-kurzory-rescue.md)

- [Konfigurace, relace a diagnostika v migracích 0062–0066](migrace-0062-0066.md)

- [Migrace 0057–0061: účty, tréninková evidence, pozvánky a synchronizace](migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md)

[Identita, tokenový backfill a modelové schema](migrace-0052-0056-identita-tokeny-modely.md): deset přesných funkcí, schema i nevratné datové kroky.

- [Nové definice kontroly textu, videa a promptu na webu](web2-nove-testove-registrace.md)

[Auditní pole, profil a pacientské tabulky](migrace-0046-0048-0050-0051.md): deset migračních funkcí, oba směry a hranice vůči runtime službám.

[Převod obrázků serverových návodů](web2-obrazky-server.md): výběr názvů, sekvenční WebP pipeline, prázdný vstup a částečný výstup bez privacy schválení.

[Pořadí a návrat migrací 0041–0045](migrace-0041-0045-tokeny-profil-zasoby-souhlasy.md): tokenová invalidace, profilový termín, zásoby a souhlasový katalog, oba směry změn.

[Skládání diagnostické stránky](debug-state-a-sestaveni.md): propojení stavových polí, vlastních prezentačních podmínek a přijatých obsluh.

[Původ historie měření, markeru průtoku, spojení a diagnostiky 0036–0040](migrace-zdravotnich-mereni-a-diagnostiky-0036-0040.md): seed proti novému měření, schema proti sběru a meze nevratného datového úklidu.

[Chybějící UID před diagnostickým handshake](debug-handshake-chybejici-uid.md): null větev, zachování logu a meze zprávy.

[Přihlašovací tlačítka LibreLinkUp v diagnostice](debug-llu-prihlasovaci-tlacitka.md): podmínky dostupnosti, předané argumenty a hranice delegování.

[Přímé diagnostické akce zařízení a místních dat](debug-prime-pristrojove-akce.md): podmínky dostupnosti, předané argumenty a hranice delegování.

[Jak callbacky mění text průběhu handshake](debug-handshake-stavove-callbacky.md): append proti nahrazení logu, session property a parent mounted brána.

[Co znamená Uložit MAC](debug-rucni-mac.md): dostupnost ručního vstupu, pořadí účinků a rozdíl mezi stavem UI a dokončeným zápisem.

[Jak diagnostická tlačítka předávají NFC a BLE operace](debug-nfc-ble-tlacitka.md): Auto/A0/A8, guided versus Direct Connect, Future a stavové podmínky.

[Co mění diagnostické ovladače oprávnění a zařízení](debug-opravneni-a-mistni-volby.md): hlášky po await, nullable volby a hranice místního stavu.

[Helper Libre3: parser, formátování a placeholder](libre3-key-derivation.md): historická HMAC kompozice a meze experimentálního stavu.

[Diagnostické přihlášení LibreLinkUp a životnost stránky](debug-librelinkup-a-zivotnost.md): vlastní instance služby, persistence, souběh a odhlášení.

[Ukázková data a skutečný start katalogu](vychozi-ukazkovy-katalog.md): data ve zdroji, zakomentované startup volání a hranice databázového zápisu.

[Server–NAS: kopie, šifrování a trezor](server-nas-zalohy.md)

[Jak testovací pomocník SIWC odděluje závislosti](siwc-testovaci-pomocnik.md): paměťový trezor, mock provider, browser a skutečná hranice HTTP.

[Flag překladu, název předvolby a skutečná hodnota](konfigurace-a-klice-predvoleb.md): defaulty, doložené callery, legacy a hranice ukládání.

[Samostatný formulář zájmu o studii](studie-samostatna-registrace.md): dvě API rozhraní, pořadí validace, e-mail a omezení souhlasu a nasazení.

- [Mock NFC pera: generování a ukládání](mock-nfc-pero.md)

[Tělesné údaje: registrovaný placeholder](zastupne-telesne-udaje.md): dosažitelnost oproti hotové funkci, deklarované překlady a hranice integrací.

[Jak průvodce drží stav a proč kopie není uložení](pruvodce-stav-a-rovnost.md): výchozí hodnoty, null/0/false, indexy V1 a datová návaznost V2.

[Prázdný stav, layout a předané akce](prazdny-stav-a-akce.md): caller podmínky, nezávislé akce a scroll obal bez automatické detekce prvního dne.

[Jak se dávky a prostřiky skládají do výpisu](prostriky-ve-vypisu.md): stabilizace omezeného výřezu, počet skrytých a rozdíl mezi nulou a chybějícím součtem.

[LibreLinkUp: normalizace hodnoty a času](libre-linkup-hodnota-a-cas.md): povinné matching pole, finite raw priorita, naivní čas, IANA cache a caller guardy.

[Diagnostické BLE callery a textové NFC podklady](diagnostika-libre-ble-pripojeni.md): start, logové události, průvodcovský fallback a hranice odpojení.

[Debug NFC, Libre 3 a čtení pera](debug-libre3-nfc-a-pero.md): rozdíl obou aktivací, raw výsledky, zobrazení bez importu a cleanup.

[Společné řádky, tlačítka a karty](sdilene-ovladace-a-radky.md): řízený stav, null callbacky, dosažitelnost a hranice prezentační vrstvy.

[Síťový stav, oprávnění a opakované čekání](platformni-pripravenost-a-polling.md): skutečné brány, chybové větve, lifecycle a meze deadline.

[Technické logy a souhrn čtení pera](logy-redakce-a-cteni-pera.md): pořadí redakce, známé vzory, limity délky, allowlist a souběh ukládání.

[Uvítání a stav nastavení průvodce](pruvodce-uvitani-jazyk-a-stav.md): stabilní krok, jazyková volba, třístavový snapshot a hranice podkladových sond.

[CGM: relace, opětovný start a stáří](cgm-relace-start-a-stari.md): oddělení epochy relace, generace účtu, časové brány a skutečného upozorňování.

[Měření glykémie a synchronizační metadata](cgm-a-synchronizacni-schema.md): oddělení doménových pending řádků od obecné fronty, jedinečnost a hranice schématu.

[Syntetické CGM: generátor a sdílené helpers](synteticky-cgm-a-sdilene-typy.md): dosažitelnost, čas, paměť, persistence a přesné pořadí zón.

[IOB rozhraní, načtenost parametrů a informační upozornění](iob-casova-osa-a-upozorneni.md): přijetí přepočtu versus výsledek, neznámé podklady a přesné místní hranice.

[Jídelní klient a štítky dávky](jidlo-klient-a-stitky.md): hranice importu/exportu, denní výživy, doménového čtení a změny označení.

[Místní struktura jídel a kategorií](jidla-kategorie-schema.md): místní a serverové identity, porce, výživa, čas a hranice tabulkových omezení.

[Garmin: starší tokenová obrazovka a čtyři sloty](garmin-token-ui-a-sloty.md): dosažitelnost, kopírování, volby, místní den, stáří a meze barev.

[Sestavení tématu a pevné tokeny](tema-a-design-tokeny.md): účinný tmavý režim, dynamický akcent, pevné role, fontové deklarace a meze zónových barev.

[Kontrakt pera a skutečné NFC cesty](pero-kontrakt-a-nfc-cesty.md): metadata, dávkové DTO a rozdíl mezi továrnou, stubem a přímými UI callery.

[Libre 2 Plus BLE: laboratorní tok](libre2plus-ble-laboratorni-tok.md): raw fragmenty, stav relace, diagnostické transformace a meze úklidu.

[Legenda grafu, TIR a prezentační hodnoty](prehled-ui-legenda-tir-hodnota-stitek.md): zobrazení oproti výpočtu, vysvětlující dialog, hit region, formát a meze barev.

[Události a stav hlavního Přehledu](dashboard-udalosti-a-stav.md): vytvoření objektu, předání obsluze, výchozí hodnoty, sdílené kolekce a přesná pravidla copyWith.

[Cílové rozmezí a trendové prahy v průvodci](pruvodce-cile-a-trendove-prahy.md): zobrazovací a kanonické jednotky, průběžný zápis a návaznost dokončení na alarmové prahy.

[Libre 3 NFC: Dart adaptéry a metadata](libre3-nfc-adaptery-a-metadata.md) vysvětlují mapové odpovědi, starší metadata session a hranice uložených výsledků.

[Libre 3 NFC: Dart orchestrace a odpovědi](libre3-nfc-orchestrace-a-odpovedi.md) vysvětlují návaznost dvou příkazů, timeoutů, CRC informace a skutečného Debug callera.

[Libre 3 BLE: pasivní a multi experiment](libre3-ble-pasivni-multi.md) vysvětluje výběr zařízení, čekání, výsledky a stav po odpojení.

[Libre 3 BLE: životní cyklus laboratorního ovladače](libre3-ble-zivotni-cyklus.md): kde vzniká instance, co znamenají scan/stav a co skutečně uklidí odpojení.

[CGM kontrakty, zdroje a experimentální továrny](cgm-kontrakty-zdroje-registr.md): metadata podpory, proud a vlastní porovnání BLE/API páru.

[Vývojářská diagnostika: počty, synchronizace a surový export](debug-pocty-sync-export.md) — dostupnost jen v debug sestavení, rozdíl časů synchronizace a hranice surového exportu.

[Poslední bolus pod IOB](posledni-bolus-radek.md): odkud přijde čas, kdy je řádek skrytý, jak stárne a co nelze vyvodit z chybějícího záznamu.

[Jak se při startu sestaví sdílené služby telefonu](sestaveni-zavislosti-mobilu.md): pořadí, registrace, dvě síťové cesty, souběžné CGM a meze selhání.

[Current source kontrakt mobilních ochran R‑1 a MD‑2 až MD‑6](mobilni-ochrany-r1-md.md).

[Syai: stav obrazovky, obnova, přepínání a diagnostika](syai-obrazovka.md).

[Syai a podpora serveru](syai-server-podpora.md): rozhodnutí o odesílání, cache podpory, odmítnutí po položkách a meze potvrzení.

[Migrační původ indexů, kontrol po jídle, archivu upozornění a reportových snímků 0031–0035](migrace-indexu-alertu-a-snimku-0031-0035.md): přesný upgrade/downgrade, pozdější modelový stav a hranice source-only důkazu.

[Migrační původ sdílených potravin, korekčních polí a vazeb 0026–0030](migrace-potravin-korekcnich-poli-a-vazeb-0026-0030.md): pg_trgm, nullable cíle/ISF, jednorázový IOB backfill a FK dávka–jídlo, včetně dnešních readerů a mezí návratu.

[Migrační původ sacharidů, Oura, profilu a tlaku 0021–0025](migrace-sacharidu-oura-profilu-a-tlaku-0021-0025.md): struktura, dnešní writery, nullable/defaulty a meze obnovy.

[První migrace serveru 0001–0005](migrace-zaklad-0001-0005.md): původní vytvoření tabulek, omezení, vazby a ztráty při návratu.

[Původní schéma wearables a IOB — migrace 0006–0010](migrace-wearables-a-iob-0006-0010.md): denní data, vzorky, jedinečnost, defaulty a nevratné účinky drop_table.

[Migrační původ výsledků, tokenů, léčby a profilu 0011–0015](migrace-reakci-jidel-reportu-lecby-a-profilu-0011-0015.md): šest tabulek, dnešní zapisovače a meze návratu.

[Migrační původ subtype dávek, per a protokolů 0016–0020](migrace-typu-inzulinu-a-navrhu-0016-0020.md): profilová mezifáze, změna struktury proti datovému přesunu a oddělení návrhu od podání.

[Záložky, systémové Zpět a scroll signály](zalozky-zpet-a-navrat-nahoru.md): aktivní MainScaffold/TabNavigace a nepřipojený starší obal.

[Alternativní průvodce V1 a společný WizardCubit](pruvodce-v1-a-sdilena-data.md): dosažitelnost, jednotky, LLU, průběžné zápisy a rozdíl Hotovo/Přeskočit.

[Časové pásmo telefonu, profilu a čtení Libre](casove-pasmo-telefon-profil.md) propojuje detekci, pásmo z Androidu, potvrzovací cache, návrat do popředí a upozornění na změnu pásma.

[Migrace IOB 0101–0102](migrace-parametru-a-odhadu-iob-0101-0102.md): šablona, zachovávající seed, odhady a meze downgrade.

[Migrace výživových snímků a auditních polí bolusu 0095–0100](migrace-jidla-a-bolusu-0095-0100.md): schéma, zápisy a ztráty při downgrade.

[Migrace korekcí, idempotence, záloh a modelové kotvy](migrace-korekce-idempotence-a-kotvy.md) propojují revize 0090–0094 s konkrétními dnešními službami.

[Původ souhlasu, katalogové fotografie, klient reportu a hlášená dávka](migrace-puvodu-souhlasu-fotek-a-davek.md): migrace 0086–0089 a meze obnovy.

[Migrace hodinek, zdrojů a reportů 0077–0085](migrace-wearables-a-reportu.md): pořadí, existence guardy, ztráty při downgrade a současné modelové vazby.

[Neznámé dávky z pera: uchování, párování a samostatné uzavření](pero-nezname-davky-uloziste.md).

[Oura v mobilní kartě: potvrzení, obnovení stavu a odpojení](oura-pripojeni-v-mobilu.md).

[Místní DB, šifrovací klíč a meze obnovy](mistni-db-klic-a-obnova.md) propojují start, migraci, karanténu, nový soubor a budoucí synchronizaci.

[Model, editor a místní ukládání rozvržení Přehledu](prehled-rozlozeni.md).

[Průvodce — souhlas, připojení a ukládání záměrů nositelností](pruvodce-senzory-a-nositelnosti.md).

[Volba CGM a první zobrazená hodnota](pruvodce-cgm-volba-a-prvni-hodnota.md) rozlišuje výběr zdroje, uložení volby, nabídku vzorků a skutečné časové meze karty.

## Průvodce — profil a kontrolní shrnutí

[Stavové a ukládací kontrakty](pruvodce-profil-a-shrnuti.md) propojují revizní zápis, explicitní null, serverovou validaci, checklist a diagnostický souhlas. Jednotlivé definice mají [vlastní referenci](../reference/mobile/pruvodce-profil.md).

[Rozcestník](../README.md) · [API](../api/README.md) · [Medicínská a matematická pravidla](../medicina/README.md)

Technický výklad propojuje uživatelský scénář s komponentami, které ho uskutečňují. Telefon uchovává místní data a část front; server má vlastní autoritu pro přihlášení, rozhraní a odvozené výsledky. Stav jedné vrstvy není automaticky potvrzením celé cesty.

| Scénář | Modulový výklad | Souvislosti |
|---|---|---|
| Jazyk, procentní body a jednotky reportu | [Jazyk reportu](jazyk-reportu.md) | |
| Důvody čekání a obnovení odesílání | [Fronta a opakování](fronta-a-opakovani.md) | |
| Přijatá korekce a skutečná dávka | [Korekce a pero](korekce-a-pero.md) | |
| Důvod nenabídnuté dávky a místní výskyty jídla | [Historie a nabídka](historie-jidla-a-nabidka.md) | |
| Kontext a výsledek jednoho jídla | [Protokol jídla](protokol-jidla.md) | |
| Oprava odvozené historie jídla | [Přestavba a přehodnocení](prestavba-historie-jidel.md) | |
| CGM: kvalita a aktuální zdroj | [Příjem a výběr CGM](cgm-zdroje-a-kvalita.md) | Příznaky, preference, čerstvost, fallback a rozdíly volajících. |
| Syai: nastavení, živost, záchrana a texty | [Nastavení a textové stavy Syai](syai-nastaveni-a-texty.md) | Dvě zrcadla zapnutí, časové stavy, záchrana/úklid a přesné české zprávy. |
| Syai v telefonu: nativní příjem a lokální fronta | [Broadcast, JSONL, DB a alarmový/push krok](syai-prijem-a-fronta.md) | Příjem není quality guard; reference rozlišuje receiver, parser, dva kurzory a ochranu změny účtu. |
| Syai: heuristické varování | [Odesílatel, podpis, rytmus, stav a upozornění](syai-varovani.md) | Hodnoty se používají dál; nejde o autentizaci ani klinickou validaci. |
| Vazby inzulinové dávky | [Jídlo, návrh a sacharidový snímek](parovani-davek.md) | Oba směry přiřazování, tolerance a obnova po prostřiku. |
| Následky změny dat | [Navazující přepočty](prepocty-po-zmenach.md) | Fronty IOB/jídel/ISF, čekání, zrušení, chyby a restart. |
| Výpočet a časová osa IOB | [Dávky, CGM a přestavba](iob-timeline.md) | Rozpoznání podtypů, časová okna, kotva a současná omezení. |
| Odhad náběhu nanečisto | [Korekce, křivka a interval](iob-nabeh.md) | Samostatný odhad bez změny parametrů, provozní skript a mobilní karta. |
| Nastavení IOB | [Časová platnost a ukládání](iob-parametry.md) | Šablony, historie, validace, audit a mobilní kontrakt. |
| Registry modelů, interní predikce a sběr nanečisto | [Model A](model-a.md) | |
| Uložená data, jejich význam a životní cyklus | [65 tabulek a 900 polí](data/README.md) | |
| Přihlášení, odvolání a ochrana dat | [Bezpečnostní tok](bezpecnost.md) | |
| Komponenty a odpovědnost | [Architektura](architektura.md) a [průchody](pruchody.md) | |
| Mobilní Menu, route callbacky, profilová hlavička a odhlášení | [Menu jako rozcestník](menu-rozcestnik.md) | [Úplná reference](../reference/mobile/menu-rozcestnik.md) |
| Start, migrace, souběh a ukončení | [Životní cyklus serveru](start-serveru.md) | |
| Domácnost, pozvánky a první správce | [Registrace, TTL, role a souběh](domacnost-pozvanky-a-prvni-spravce.md) | Pozvánka zakládá samostatný účet; nejde o sdílení zdravotních dat. |
| Konfigurační zdroje, validace a účinnost změn | [Konfigurace backendu](konfigurace-backendu-priorita.md) | Priority, aliasy, cache a přijímací schránka. |
| NFC dávka, prostřik, náplň a jehla | [Pera a NFC](nfc-pera.md) | |
| Místní změna a její odeslání | [Synchronizace a konflikty](synchronizace.md) | |
| Výpočet zásob a opakování operací | [Zásoby](zasoby.md) | |
| Výběr denních hodnot z různých zařízení | [Zdroje nositelností](wearable-zdroje.md) | |
| Dostupnost a oprávnění Health Connectu | [Nastavení v telefonu](health-connect-nastaveni.md) | Šest skupin, neznámý stav, dialog a návrat ze systému. |
| Hodinky, fronta vzorků a návrat aktuálních hodnot | [Garmin widget](garmin-widget.md) | |
| Náhled, veřejný odkaz, sestavení a odvolání | [Reporty](reporty.md) | |
| Souhlas, nové znění a odpojení zdrojů | [Brány zpracování](souhlasy.md) | |

Rozcestník se doplňuje s postupným dokončováním dalších modulů. Nejde dosud o úplnou referenci všech vlastních symbolů. Stav ověření a dostupnost komponent popisuje [evidence vydání](../zmeny/vydani.md).

[Feed změn](feed-zmen.md) vysvětluje stránkování, transakční hranici, přechod starého kurzoru a mobilní zpracování smazání.

[Samostatný informační web](informacni-web.md) propojuje statické stránky, Worker a odběr novinek.

[Katalog a kategorie](katalog-a-kategorie.md): identity, porce, změny hodnot, import, synchronizace a obnova.


[Výživa a životní cyklus záznamu](vyziva-a-zaznamy.md): snímky, opravy, opakování, odvozené výsledky a denní okno.


[Souborové uložení](soubory-a-fotografie.md): fotografie, zdravotní dokumenty, šifrování a hranice transakcí.


[Laboratoř a dokumenty](laboratore-a-dokumenty.md): validace, vlastníci, transakce, soubory a přímé mobilní požadavky.

- [Profil a datované zdravotní záznamy](profil-a-mereni.md) — kopie posledního měření, mazání, mobilní zápisy a synchronizace.

- [Místní ukládání tlaku, HbA 1 c a váhy](mereni-mistni-ulozeni.md) — stavy, smazání, potvrzení odeslání a oddělení účtů.

- [Tichá upozornění o zdrojích dat](zdroje-upozorneni.md) — epizoda, odklad, opakování a odlišnost evidence od doručení.

- [Priority zdrojů a synchronizace profilu](priority-zdroju.md) — místní volba, offline, souběh a omezení identity.

- [Vstupní obrazovky CGM](cgm-vstupni-obrazovky.md) — příznaky připojení, ruční datum a hodnota, zápis a potvrzení.

- [Záloha a obnova nastavení telefonu](obnova-nastaveni.md)

- [Úklid osobních nastavení při změně účtu](uklid-uctu.md)

- [Přihlášení, relace a odhlášení v telefonu](prihlaseni-mobilu.md)
- [Neodeslané záznamy: sběr, export, import a karanténa](neodeslane-prenos.md) — sedm druhů dat, identita serveru a účtu, trvalá kopie, duplicity, retry a souběh.

- [Síťové požadavky a změna účtu](sitova-vrstva.md)
- [Verze a aktualizační brána](verze-mobilu.md)
- [HTTP diagnostika](http-telemetrie.md)

- [Přihlašovací obrazovka a asynchronní stavy aktualizací](prihlaseni-a-aktualizace-ui.md)

- [Registrace, reset hesla a význam chybových zpráv](registrace-reset-hlasky.md)
- [Mobilní domácnost a pozvánky](mobilni-domacnost-a-pozvanky.md) — deep link, role, API klient, jednorázový dialog a meze oprávnění.

- [Účet, identita a změna hesla](ucet-identita-heslo.md)

- [Místní nastavení, alarmová zrcadla a pomocný stav](mistni-nastaveni.md)
- [Jazyk, akcent a viditelnost prostřiků](vzhled-aplikace.md)
- [Jas a náhledy akcentu](vzorky-akcentu-podle-jasu.md): předané kontexty, sémantické tokeny a rozdíl mezi zavřením listu a zápisem.
- [Světlé varianty akcentu](palety-pro-svetly-vzhled.md): rozdíl mezi pevnými paletami, předaným jasem a skutečně vykreslenou aplikací.

- [Řídicí stav Nastavení a LLU](nastaveni-stav.md)

- [Nerušit, kanály a význam jejich stavů](alarm-dnd.md)

- [Obrazovka Nastavení a systémové dialogy](nastaveni-obrazovka.md)

- [Změny U 4: texty, datum a import katalogu](zmeny-u4.md)

- [Aktivní inzulin v telefonu](iob-mobil.md) — výběr dávek, tabulky, obnova, cache, souběh účtů a rozdíl historických grafů proti serveru.

- [Formulář IOB a karta náběhu](iob-nastaveni-obrazovka.md) — načtení, rozpracovaná editace, potvrzení, chyby a souběh.

- [Označení a vrácení prostřiku](prostriky-pera.md) — podmínky pravidla, jednotlivé zápisy a částečné selhání.
- [Záloha, podtypy a barvy per](pera-zaloha-a-barvy.md) — rozsah obnovy, vlastnictví a souběh.

- [Moje data a účet: mobilní průchod](moje-data-mobil.md) — export, deaktivace, výmaz, potvrzení a meze chybových zpráv.

- [Vlastní data na serveru](vlastni-data.md) — všech 58 položek vlastnického registru, export a transakční hranice výmazu.

- [Katalog U 5-1: původ AI a potvrzení](zmeny-u5-katalog.md) — serverový zdroj, kompatibilita a meze potvrzení.

- [Deník odvolání a tréninkové kopie](denik-odvolani.md) — potlačení, pseudonymy, výmaz, přehrání a skutečné meze obnovy.

- [Souhlasy na serveru](souhlasy-server.md) — text, jazyk, aktivní verze, grant/revoke, lhůta a meze souběhu.

- [Souhlasové brány a dohled](souhlasove-brany.md) — rozdíl odmítnutí, pozorování úloh, deaktivace a neznámého stavu.

- [Diagnostické úložiště, počty a výmaz](diagnostika-vymaz.md) — rozdíl řádků a výskytů, dvoufázový úklid a hranice transakcí.

- [Souhlasy v telefonu a připomínky](souhlasy-mobil.md) — místní zrcadla, verze po účelech, četnost dialogů a samostatný plán notifikací.

- [Obrazovky souhlasů a potvrzování rozhodnutí](souhlasy-obrazovky.md) — rozdíly obou cest udělení, odvolání, stavové dialogy a chyby.

- [Ruční diagnostika a dávková telemetrie telefonu](diagnostika-mobil.md) a [samostatná hlášení pádů](hlaseni-padu.md) — fronty,souhlasy,maskování,přenos a rozdíl přijetí/doručení.

- [Příjem diagnostiky a kontext zařízení](diagnostika-prijem.md) — pluginy a cache telefonu, normalizace, idempotence, odmítnuté položky a význam HTTP 201.

- [Serverová telemetrie od logu k databázi](telemetrie-server.md) — filtry, omezený buffer, vlastník se souhlasem, souběh, zápis a význam provozních počtů.

- [Události používání aplikace](udalosti-aplikace.md) — návrhy a úkony,JSON payload,lokální fronta,care_analytics,potvrzení dávky a dvě retenční hranice.

- [Uchování dat a pravidelný úklid](uchovani-a-uklid.md) — rozdílné časy retence, Garmin souhrny, text oznámení, čtecí audit glykémií a částečný úspěch.

- [Plánovaný sběr Dexcom, Libre, Oura a Garmin](sber-planovane-ulohy.md) — výběr aktivních účtů, intervaly, souhlas, skutečný přísun a meze úspěšného tiku.

- [Pravidelné přepočty, riziko a výsledky jídel](prepocty-monitory.md) — tři odlišné významy úspěchu, IOB fronta a hranice rizikového logu.

- [Serverová kontrola po jídle a proaktivní záznamy](alerty-server.md) — výběr CGM, předání mobilu, potvrzení seen a místní časová okna.

- [Uložení a provoz zpětných výsledků](zpetne-vysledky.md) — souhlas, čítače, transakce, půlhodinové plánování a opakování.

- [Proaktivní signály od serveru k telefonu](proaktivni-signaly.md) — on-demand API, monitor, recovery banner, cache a další časné upozornění.

- [Sdílená paměť síťových výsledků](mobilni-cache.md) — TTL od startu, souběh, chyba a generace účtu; ověřeno v Dartu.

- [Výběr denních hodnot wearables](priorita-wearables.md) — všech 18 metrik, preference, nuly, spánek a původ dat.

- [Připojení, hlídání a dostupnost wearables](registr-wearables.md) — fakt, záměr, reportové stavy, časové hranice, výjimky a jednorázové vynechání.

- [Stav zdroje pro telefon](stavy-zdroju-api.md) — osm stavů, čekání, stáří, nové měření při pauze a ukládání voleb.

- [Denní data wearables v mobilu](mobilni-denni-data.md) — parser, poslední den, původ, minutová cache a souběh načítání.

- [Zobrazení denního přehledu wearables](mobilni-denni-prehled.md) — poslední den, nula/neměřeno, SpO₂, původ, chyba obnovy a souběh.

- [Garmin a Health Connect: modely a stáří](garmin-hc-modely.md) — kompatibilita, čas metrik,11 slotových klíčů a oddělený přenos řady tepu.

- [Zdraví & Aktivita: načítání a grafy](garmin-prehled.md) — HC, poslední Garmin, obnova, historie, časová okna a barvy.

- [Mobilní formát katalogu](mobilni-katalog-format.md) — JSON, validace, tvrdé meze a upozornění, AI duplicity, indexy a souhrn.

- [Potvrzení výživových hodnot od AI](potvrzeni-ai-hodnot.md) — význam původu, skutečná změna živin, dva zápisy a dílčí selhání.

- [Připojení ChatGPT: profil, stavy a chyby](chatgpt-profil-a-stavy.md) — ukládání identity, odhlášení, logovací meze a pevná konfigurace klienta.

- [Přihlášení ChatGPT: průchod a souběh](chatgpt-prihlaseni.md) — authorize, tokenová obnova, odvolání, fronta, nastavení a Cubit.

- [PKCE, návrat prohlížeče a ID token](chatgpt-overeni.md) — podpisy, claims, JWKS cache, callback a jeho skutečné dokončení.

- [Rozbalení rozpisu dávky](rozpis-davky.md) — připravované U 6, místní preference, stav otevřené karty a zachované informace.

- [Asistent: data, fotografie a odpověď](asistent-data-a-odpoved.md) a [místní limit dotazů](asistent-mistni-limit.md) — skutečný obsah požadavku, metadata fotky, modely, stream a validace před náhledem.

- [Služba asistenta](asistent-sluzba.md) — HTTP versus SSE chyby, opakování fotografie, cache modelů, zrušení, časové limity a změna účtu.

- [Připojení ChatGPT a společné prvky obrazovek](chatgpt-obrazovky.md) — stavy, uvítání, odhlášení, správa využití, poměr stran loga a navigace.

- [Celá obrazovka asistenta](asistent-obrazovka.md) — editor a historie, fotografie, opakování, náhled, kvóta a hranice identity účtu.

- [Čísla a výživový formulář](cisla-a-vyzivovy-formular.md) — čárka, nula, neznámá hodnota, meze a textové kontroléry.

- [Mobilní kontrakt pozdního vzestupu](pozdni-vzestup-mobilni-kontrakt.md) — model odpovědi, deklarace, druhá dávka a vysvětlující texty.

- [Detail katalogového jídla](detail-jidla.md) — místní změny a fronta, fotografie, serverová deklarace a historie.

- [Mobilní kontrakt kalkulačky](kalkulacka-mobilni-kontrakt.md) — přenos návrhu, platnost, ISF, stropy, pero a korekční rozpis.

- [Řízení kalkulačky](kalkulacka-rizeni.md) — glykémie, konflikt, trend, stavy a opětovná kontrola před přijetím.

- [Celá karta návrhu dávky](karta-navrhu.md) — stavy, záložky, rozpis, potvrzení, místní historie a meze.

- [Rychlé přidání](rychle-pridani.md) — celý formulář, snímek, přepočet, nabídka, uložení a souběh.

- [Mobilní výživové jádro](vyziva-mobilni-jadro.md) — snímek, neznámé hodnoty, denní součet a rozdíly proti serveru.
- [Klient veřejných potravin](potraviny-mobilni-kontrakt.md) — tři operace, datový model, typy a přepočet ze 100 g.

- [Karta veřejné potraviny](karta-potraviny.md) — přepočet, transakční hranice, návrat výsledku a souběh.

- [Denní karta výživy](karta-vyzivy-dne.md) — volba serveru/telefonu, limity, neznámé údaje a obnova.

- [Katalogová obrazovka](katalog-obrazovka.md) — proudy dat, ukládání, statistiky, obnova a fotografie.

- [Importní obrazovka, výběr a export](import-katalogu-obrazovka.md) — náhled, dva serverové kroky, nejistota a následný sync.

- [Detail konkrétní konzumace](vyskyt-jidla.md) — DAO okna, snímek výživy, fotografie, IOB a markery.

- [Rozhodnutí o obnovení a rozdílech katalogu](katalog-rozhodnuti.md) — dvě čekárny, pět polí, dílčí chyby a souběh.

- [Fotografie v mobilu](fotografie-mobil.md) — čtyři služby, odlišná ID, odesílací fronty, cache, chyby a úklid.

- [Výběr JSON na Androidu](json-picker-android.md) — systémová volba, limit, chyby a životní cyklus.

- [Skener a výběr zdroje potraviny](skener-potravin.md) — server/cache, životní cyklus a meze ověření.

- [Serverové hledání veřejných potravin](potraviny-server.md) — cache, OFF/USDA, pořadí, deduplikace a ukládání.

- [Mobilní hledání potravin](hledani-potravin-mobil.md) — pořadí výsledků, ukládání, souběh a ověření kódu.

- [Cache veřejných potravin v telefonu](cache-potravin.md) — sloupce, skutečný upsert, duplicity, vyhledávání a životnost.

- [BLS: původ, význam a hledání](bls-katalog.md) — živiny, identita, synonyma a meze A/B.

- [Společná příprava testovacích bran](priprava-bran.md) — testovací databáze, balíky, kopie HEAD a hranice pojistek.

- [API klient dohledu](dohled-api-klient.md) — přenos, přihlášení, stáří odpovědí a meze obsahové kontroly.

- [Relace dohledu](dohled-relace.md) — paměť procesu, expirace, obnova a přesný účinek odhlášení.

- [90% interval Modelu A a migrace 0103](model-a-interval-90.md) — výpočet, vnoření, null, uložení a M 4.

- [Hlavní web dohledu](dohled-web.md) — přihlášení, obnova, devět stránek, audit a přesný význam stavů.

- [Verze a kompatibilita dohledu](dohled-verze.md) — matice, požadavek aktualizace, stáří widgetu a omezení verdiktů.

- [Společná pravidla dohledu](dohled-pravidla.md) — CGM skupina, výjimky, Garmin, výsledky upozornění a hranice validace.

- [Provozní hlídač dohledu](dohled-hlidac.md) — úplný cyklus, paměť stavů, retry, podklady a zprávy.

- [Časy, trendy a stav v prohlížeči](dohled-prohlizec.md) — přesné časové řezy, obnova, schránka a hranice souhrnného pruhu.

- [Společné šablony dohledu](dohled-sablony.md) — základ, přihlášení, odznaky, nápovědy a přesné chování chybějících údajů.

- [Grafy, mezery a exporty dohledu](dohled-grafy.md) — všech osm grafů, denní zarovnání, CSV a PNG.

- [Obrazovky modelů a původu odpovědi](dohled-modely-a-puvod.md) — oddělené zdroje, metadata a stavové brány.

- [Stránka Studie](dohled-studie.md) — pozvánky, nezávislý souhrn, cíl a meze chybových textů.

- [Vykreslení stránky Chyby appky](dohled-chyby-stranka.md) — viditelné čítače,12 skupin a prázdné stavy.

- [Vykreslení účtů a souhlasů](dohled-ucty-souhlasy.md) — oddělené důvody, lhůta, přepínač a historie.

- [Vznik hlavního přehledu dohledu](dohled-prehled-stranka.md) — provoz, soukromí, modely a oddělené historie.

- [Vykreslení pacientského dohledu](dohled-pacienti-stranka.md) — neznámé údaje, stavy, watchdog, zdroje a verze.

- [Vykreslení stránky Systém](dohled-system-stranka.md) — oddělené zdroje, provoz, zálohy, TLS a testovací doklady.

- [Serverové jádro dohledu](dohled-server-jadro.md) — soukromí, skládání stavů, čerstvost, databázové sondy a výsledky úloh.

- [Serverové podklady Přehledu a Systému](dohled-server-system.md) — platformní maxima, očekávanost zdrojů, účty, Garmin metriky a účinky storage sondy.

- [Serverový stav a původ modelů](dohled-server-modely.md) — runtime Modelu A, připnuté manifesty a meze souhrnného stavu.

- [Číselné příklady dohledových metrik](dohled-shadow-priklady.md) — globální a uživatelské výsledky, rapid výběr a hranice vstupů.

- [Historické body dohledu](dohled-server-historie.md) — časové značky, rekonstrukce účtů/souhlasů, meze ingestů a pacientská obálka.

- [Serverové souhlasy a studijní souhrn](dohled-server-souhlasy-studie.md) — různé jmenovatele, lhůty, katalog, nábor a meze neznámých stavů.

- [Čerstvost připojených účtů a souhrny chyb](dohled-server-ingest-chyby.md) — jmenovatele, rovnost na prahu, dvě různá Garmin hodnocení a kanály diagnostiky.

- [Garmin: dohledové metriky a odmítnutí](garmin-dohledove-metriky.md) — zařízení, kompatibilní tabulka, časové prahy, souběh a životnost čítače.

- [Provozní potvrzenky dohledu](dohled-provozni-potvrzenky.md) — pořadí bran, deníky selhání, TLS dopočet, režimy ověření a testová brána.

- [Očekávané zdroje pacientů](pacientske-zdroje.md) — souhlas, záměr, kotvy, druhé CGM a odlišná otázka oprávnění Health Connectu.

- [Statistická knihovna a hodinkové okno](cgm-statistiky-knihovna.md) — váhy versus body, datové brány, filtry, cache a smlouvy pomocníků.

- [Serverové CGM souhrny a grafy](statistiky-cgm-api.md) — osobní pásma, kvalifikované dny, denní váhy, uložený IOB a párování stresu.

- [Statistiky jídel a úplnost podkladů](statistiky-jidla-api.md) — odezvy, časování, kategorie dávek a historický přepočet.

- [Podklady upozornění, čerstvost a trend reportů](statistiky-signaly-trendy.md) — čtyři čtecí operace a rozdílné významy stáří a historie.

- [Odezvy jídel a historické přepočty](odezvy-jidel-a-prepocty.md) — ukládání, zachování potvrzení, cílené mazání a výběr dnů.

- [Aktivita a glykémie v reportu](aktivita-glykemie.md) — výběr dat, kontext účtu, chyby a HTML tabulka.

- [Platnost přihlášení na serveru](platnost-prihlaseni-server.md) — dva tokeny, prodlužování relace, roční hranice a neúspěšný zápis.

- [Platnost přihlášení v telefonu](platnost-prihlaseni-mobil.md) — místní datum, žlutý pruh, obnova a čítače odmítnutí.

- [Nabídka akcí a osobní rozvržení](nabidka-akci.md) — normalizace, indexy přesunů, okamžité změny a meze ukládání.

- [Rychlé jídlo: hledání, výživa a zápis](rychle-jidlo.md) — ruční a AI katalog, výskyt, transakce a opakování.

- [Asistent a shoda jídla](asistent-shoda-jidla.md) — předání katalogových názvů, parser a opakování požadavku.

- [Formuláře rychlého jídla](rychle-jidlo-obrazovky.md) — validace, souběhy, zápis a předání kartě.

- [Navigace Jídla s AI](jidlo-s-ai.md) — společný rozhovor, katalogové callbacky, čas a souběhy.

- [U 8: předvýběr a karta](u8-predvyber-a-karta.md) — nové trasy, čas/jídlo a čistě prezentační AI příznak.

- [Web: Obsah, podcast a jídlo](web-obsah-podcast-jidlo.md) — kompozice, média, události a meze veřejného popisu.

- [Serverová evidence léčby hypo](lecba-hypo-server.md) — katalog, události, časové filtry, synchronizace a doložené meze.

- [Adresa serveru a ladicí mobil](adresa-serveru-a-ladici-mobil.md) — kompilační volba, přednost preference, debug identita, HTTP a podpisové hranice.

- [Stav monitorování na pozadí](stav-monitorovani-na-pozadi.md) — služba, pojistka a popředí; aktuální otevřený nález a hranice důkazu.

- [Serverové párování Garminu](garmin-parovani-server.md) — kroky, datový stav, platnost, transakce a opakování.

- [Garmin CIQ: přenos a zobrazení](garmin-ciq-prenos.md) — všechna pole, metriky, intervaly aktivit, transakce, kurzory a 142 kontrol.

- [Garmin: denní souhrny a cloudová kompatibilita](garmin-denni-souhrny.md) — denní výpočty, cache, historie, pokrytí, watermark a limity rozhraní.

- [Libre: serverové připojení a cesta měření](libre-server.md) — volba osoby, tokeny, čas, metadata a význam synchronizace.

- [Bolus: porce, vstupní jistota a hlášky](bolus-pomocne.md) — pomocné výpočty, rozdíl staré CGM a trendu, události omezení.

- [Bolus: omezení, výběr IOB a B+](bolus-omezeni-iob.md) — pořadí guardů, dotazy, informační rozpad a ukládání výzvy.

- [Bolus: korekce, potvrzení a historie](bolus-potvrzeni-korekce.md) — stavy bez čísla, první přijetí, pozdější pozorování a dotazy.

- [Celý serverový návrh k jídlu](bolus-navrh-jidla.md) — historie, dvě větve, záporné potřeby, null/nula a zápis.

- [HTTP vrstva celé kalkulačky](bolus-router.md) — validace, role,503/409/404, doplňky a správní přepočty.

- [Cache reportů](report-cache.md) — klíč, agregovaná revize, šifrované soubory, expirace a invalidace.

- [Přístup, jazyk, čas a knihovny reportu](report-vstupy.md) — ověření tokenu, místní dny, platnost, audit a CDN fallback.

- [Příprava a veřejné odpovědi reportu](report-priprava.md) — fronta, 202/status, souběh, opakování, chyby, ETag a tisk.

- [Čísla a popisky reportu](report-popisky.md) — jazyk, dolní meze epizod, zotavení, omezené tabulky a přenos ISF.

- [Srovnání uložených reportů](report-snimky.md) — metodika, změny osobního cíle, chybějící údaje a neutrální šipky.

- [Dostupnost zdrojů v reportu](report-dostupnost.md) — chybějící, nepoužívaná a jednorázově vynechaná data; odznaky, počty a vysvětlení sekcí.

- [Grafy a číselné popisky reportu](report-grafy.md) — AGP producent a miniatura, pruhy, neutrální šipky, jednotky a limity formátování.

- [Tabulky příhod v reportu](report-tabulky-prihod.md) — minimum v noci, IOB, chybějící konec, záchranné sacharidy a neutrální popis souvislostí.

- [Souhrnné panely reportu](report-souhrnne-panely.md) — Wellness, MIDI, BVI, jídla, ISF a pořadí omezených seznamů.

- [Vykreslení a ovládání reportu](report-vykresleni-a-ovladani.md) — datový model, HTML, lékařský souhrn, tisk, mapa a omezení úzkého displeje.

[Oura: automatický sběr a návrat do aplikace](oura-synchronizace.md) propojuje dvě serverové větve, podmíněný endpoint a obnovu mobilních odznaků.

[Pruh a oznámení o nepřihlášeném senzoru](cgm-pruh-a-oznameni.md) vysvětlují třicetiminutové okno, rozdílné priority a meze tvrzení o alarmech.

- [Ruční dávka od karty po uložení](rucni-zapis-davky.md) — předvyplnění, místní záznam, vazba a meze souběhu.

- [Průvodce, stavové texty a velikost písma](pruvodce-a-stavove-texty.md) — výslovné volby zařízení, rady k reportu, odpojený zdroj a nabídka plus.

- [Od kontroly jídla k oznámení](oznameni-po-jidle.md) — společné kanály, opoždění, rezervace, historie a potvrzení serveru.

- [Obrazovka reportu a sdílení](export-obrazovka.md) — celý tok od náhledu přes potvrzení po odkaz a CSV, chybové stavy a meze souběhu.

- [Serverový stav, URL v telefonu a odvolání](vydane-odkazy.md).

- [Jednorázová volba zdrojů a chování při chybě](report-nepouzivane-zdroje.md).

- [Typování, null hodnoty a sdílené seznamy náhledu](report-nahled-modely.md).

- [Místní glykémie a potvrzení odmítnutí](glykemie-uloziste-a-odmitnuti.md).

- [Ruční dávka a pozdější záznam pera](dvoji-zapis-davky.md).

- [Deník: datový tok a rozdíly editorů](denik-zaznamy.md).

- [Sken pera, import a následné operace](nfc-sken-a-import.md).

- [Převzetí návodů a dat do nového webu](web-prevzeti-dokumentace.md).

- [Oura: připojení, stav, rozhraní a mobilní cache](oura-pripojeni-a-klient.md).

- [Kontakt, veřejné adresy a provozní potvrzení](kontakt-a-provozni-nastaveni.md).

- [Nejnovější HbA 1 c ze dvou evidencí](hba1c-souhrn.md).

- [Prahový alarm a jeho opakování](alarmy-prah-a-opakovani.md) — měření, nízký alarm po 15 minutách, sdílené texty, předání pluginu a meze souběhu.

- [Hlavní rámec a cíle rychlých akcí](hlavni-ramec-a-akce.md) — životní cyklus, Zpět, čekající klepnutí na oznámení a společná factory devíti položek.


[Web 2: zámek, dvě větve a odběr](web2-worker.md) popisuje oddělený Worker; [jeho reference](../reference/web/web2-worker.md) má 50 vlastních funkcí a callbacků šesti modulů včetně zkušebního AI pomocníka `bot.js`. Náhled za zámkem obsluhuje `/api/bot` vždy, produkční větev jen s bindingem AI, který připravená produkční konfigurace má; podle backlogu webu je ale pomocník zatím jen v náhledu za zámkem a produkce webu 2 (Den W) spuštěná není.


[Převzetí dokumentace do webu 2](web2-vydani.md) spojuje zdrojové soubory s vydáními, kompatibilitou a známými problémy.


[Sestavovací řetězec webu 2](web2-sestaveni.md) vysvětluje přepis inline obsahu, statickou kontrolu výstupu, robots a režimové volby.


[Mapa, průvodce a pojmy webu 2](web2-navigace.md) oddělují redakční stav stránek od přístupové brány a skutečně dokončeného návodu.


[Starlight a hledání webu 2](web2-starlight.md) popisují kolekci, stavové a verzové rámečky, vlastní adaptéry a hranice hledacího ověření.


[Přehled funkcí webu 2](web2-funkce.md) popisuje osm oblastí, pojistku úplnosti, dlaždice a rozbalená vysvětlení.


[Průvodní stránky webu 2](web2-pruvodni.md): Co to je, Podporovaná zařízení, Pomoc a jejich společné komponenty; kam přešel obsah zrušené stránky Je to pro mě.


[Bezpečí, soukromí a kontakt webu 2](web2-komunikace.md) oddělují textové šablony od skutečných operací a odborného schválení.


[Úvod, galerie a odběr webu 2](web2-uvod.md): sestavovací výběr, klientské stavy a oddělené důkazy shodných skriptů.


[Styly webu 2](web2-styly.md) popisují kaskádu, menší zobrazení, pohyb a konkrétní meze popisků.


[Jak se skládá úplná zpráva pro lékaře](report-skladani.md): hlavní renderer, rozdílné brány dostupnosti, souhrny, dokončení a návaznosti.


[Grafy a denní karty uvnitř reportu](report-grafy-javascript.md):21 inicializátorů, jednotlivé callbacky, osy a rozbalení dalších příhod.


[Čas a skutečně podané dávky v reportu](report-cas-a-podane-davky.md): kalendářní okna, číselné popisky, přijatá vs. pozorovaná dávka a neznámé podání.


[Výběr CGM zdrojů a pokrytí reportu](report-cgm-vyber-a-pokryti.md): vlastnictví úseků, souběh senzorů, kvalita, očekávané počty, skutečný čas a místní dny.


[Proměnlivost a blokové přehledy reportu](report-numerika-a-bloky.md): párování MODD/CONGA, skládání procent a událostí, pozdější věkové přehodnocení.


[Reportové epizody, zotavení a frekvence](report-epizody-zotaveni-frekvence.md): převody společného jádra, dostupnost konce, aktuální a kompatibilní definice zotavení a minimum dat pro týden měření.


[Oura a ranní souvislosti reportu](report-oura-a-rano.md): datumové párování, trend HRV, způsobilá snídaně, probuzení, ranní okna a jejich meze.


[Souhrnné vzorce, noční bazál a stres](report-vzorce-a-stres.md): výběrové podmínky karet, časové brány, kruhové časy, týdenní páry a horní časová mez stresové cesty.


[Souhrnné a denní Wellness skóre](report-wellness.md): jiné váhy a zdroje, datové brány, platná nula, změna času a navazující denní skupiny.


[Spánek, ranní glykémie a Body Battery](report-spanek-bb.md): čtyři přesné výpočtové karty, obaly centrální priority, odlišné korelace a chybějící fáze.


[Kroky, dech, saturace a klidový tep](report-aktivita-dech-tep.md): čtyři výpočtové karty, dostupnost a nouzové větve. [Hlavní datové struktury](report-datove-struktury.md) vysvětlují každé pole pěti tříd, jednotky a výchozí hodnoty.


[Týdenní vzorce, aktivní dny a víkendy](report-heatmap-aktivita.md): čtyři výpočtové karty, počet dnů týdne místo epizod, pevná okna a bodové skupinové statistiky.


[Jídelní okna, noční souhrny a souběh dávek](report-jidlo-noc-stacking.md): čtyři výpočtové karty, odlišné noční hranice, fallback noční korelace a IOB před dávkou.


[Záchranné sacharidy v reportu](report-rescue.md): čtyři výpočtové karty, gramáž a její původ, různé časové vazby, jmenovatele a meze grafu zotavení.


[Hyper epizody, rebound a časové lookup](report-tar-rebound.md): dvě výpočtové karty, odlišné definice a jmenovatele, skutečná kotva a meze osobních prahů.


[Souvislosti hyper epizod](report-tar-souvislosti.md): obvyklé U na 10 g, cizí jídla v historii, pořadí kategorií, časová okna a meze čtecích dotazů.


[Kandidáti na nezapsaná jídla](report-phantom-jidla.md) a [předání ISF / denní AUC](report-isf-auc.md): rozdílné prahy, neznámá předchozí data, orientační čísla a výběr použitelného odhadu.


[Souvislosti hypo a záložní klasifikace](report-hypo-souvislosti.md): hlavní/legacy IOB, výjimka korekční nerovnosti, silnější/slabší tepová větev a přesné hranice M 241.


[Večerní párování dávky a hypo](report-vecerni-parovani.md) a [statistiky nalačno](report-nalacno.md): historická DIA a původ nastavení, minuty před hranicí, jeden pár za den a neznámý IOB proti dávkové záloze.


[Korekce, žebříček jídel a PPG](report-korekce-a-jidla.md) a [časové CGM bloky](report-cgm-casove-bloky.md): čtyři výpočtové karty, známé jmenovatele, ruční výjimka a doložené meze textů.


[Zdroje dat a význam počtů v reportu](report-zdroje-a-provenience.md): ekvivalent dnů CGM, skutečné jednotky, třístavová dostupnost a uzavřené popisné dny.


[Jednorázové vynechání zdrojů z reportu](report-vynechani-zdroju.md): normalizace, stejné místní období, dočasný ORM filtr a obnovení kontextu po chybě i zrušení.


[Denní profily reportu](report-denni-profily.md): čisté versus kreslené body, časové metriky, IOB a přesná chyba extrapolace; doložená návaznost posledního denního počtu na Wellness.


[Tlak a manuální zdravotní řady reportu](report-zdravotni-rady.md) a [poslední laboratorní hodnoty / GMI](report-laboratorni-souhrny.md): oddělené časové výběry, čtyři přesné výpočtové karty a podmínky prezentace.


[Záznamy a průzkumné porovnání inzulinu](report-zaznamy-a-porovnani-inzulinu.md) a [jednotlivá jídla s dávkami](report-jidla-a-parovani-davek.md): kalendářní počty, skupiny nejméně pěti dnů, dvě metody přiřazení a přesný histogram.


[Společné jádro reportu](report-jadro-tok.md), [souhrnné ukazatele](report-souhrnne-ukazatele.md) a [asistent s výživovými podklady](report-asistent-a-zdroje-vyzivy.md) vysvětlují pořadí výpočtu, rozdílné jmenovatele a částečné výsledky.


[Sdílená datová cache a denní snímek reportu](report-datova-cache-a-snapshot.md): obálka kontextu, dvojí čtení pod procesovým zámkem, oddělené trendy a přesný výběr ukládaných metrik.


[AGP v mobilu a reportu](report-agp-okna.md) a [historická období](report-historicka-obdobi.md) vysvětlují klouzavé a kalendářní meze, návrat senzorového kontextu a samostatné brány GMI.


[Vydání a odvolání odkazu](report-vydani-odkazu.md) a [přesný CSV kontrakt](report-csv-presny-kontrakt.md) popisují jednorázové potvrzení, rozdíl před/po commit a skutečné časové a datové filtry.


[Rychlost CGM pro predikci a trendová upozornění](cgm-rychlost-trendu.md) popisuje sdílený výpočet, přípravu série a vědomě odlišnou alarmovou pojistku.


[Řízení monitorování CGM](cgm-monitoring-rizeni.md) odděluje rozhodnutí, nativní start/stop, obnovu po přihlášení a stav pojistek.


[Serverový přenos a okna CGM](cgm-prenos-a-okna.md) vysvětlují normalizaci, záložní serverové stažení, překryv při odesílání a rozdíl HTTP úspěchu od potvrzení položek.


[Výběr zdroje a řad pro alarmy](cgm-alarm-adaptery.md) propojuje načtení LLU/serveru, společný selector, čerstvost predikce a informaci o záloze.

[Menu, mapování a průvodce webu 2](web2-navigace.md) vysvětlují zdrojovou strukturu 0.35.0 a její dostupnost.

[Garmin cache a časové značky](garmin-current-cache.md) · [GB IOB a GB DATA](garmin-complications-g1.md).

[CGM provozní časy, chyby a záměry nositelných zdrojů](cgm-provozni-stav.md): osmnáct helperů a diagnostické DTO.

[Cache oprávnění CGM](cgm-cache-opravneni.md) — true/false/neznámo, start versus návrat, Health Connect a zachování Nerušit.

[Sestavení provozního tepu a testovací zpráva](cgm-tep-sestaveni.md) — původ jednotlivých polí a rozdíl od skutečného odeslání.

[Provozní reportér](monitor-heartbeat-reporter.md) · [Nezávislá pojistka](monitor-watchdog.md): časové brzdy, souběh, payload,45/25 min a odlišení plánování od čerstvosti.

[Backendový přístup a LLU v pozadí](cgm-pristup-a-llu.md): dvě identity, stará zrcadla, dvě login žádosti a částečné zápisy.

[Připomínky a samostatné kontroly CGM](cgm-pripominky-a-kontroly.md): denní termín, odložení, náhradní doručení, ztráta signálu a hranice logování.

[Životní cyklus monitorování CGM](cgm-zivotni-cyklus.md): inicializace, boot guard, oba ticky a WorkManager.

[Celá synchronizace CGM](cgm-synchronizace-celek.md) a [navazující upozornění](cgm-navazujici-upozorneni.md) propojují přístup, zdroje, alarmy, informační brány a odesílání.

[Společný plánovač oznámení](presne-budiky.md): specifikace, UTC okamžik, chybové výsledky gateway, série a neatomické nároky.

[Historie a klepnutí na oznámení](historie-a-klepnuti.md): uložený text, chyby a souběh, desetiminutové předání, start aplikace a hranice účtu.

[Denní připomínka: plán, obsah a zrušení](denni-pripominka-plan.md) — místní kalendář, odložení, texty, pravidlo dávky a snapshot.

[Serverová řada a delta Garmin ciferníku](garmin-cifernik-server.md): výchozí vypínač, časová okna, jednotky a společný limit dotazu.

[Samostatný GlucoBite Face](garmin-cifernik.md) — odběr G 1, všechny stavy parseru, dvě různá stáří, pevná osa grafu, menu a C 3.

[Dexcom: zarovnání serverového sběru](dexcom-zarovnani.md) — původní výpočet 60–300 s, rozdílný výběr sběru a časování, pomocný dotaz, chyby a 29 izolovaných případů.

[Garmin: čas od posledního bolusu](garmin-posledni-bolus.md) — rozdíl tří časů, výběr pouze rychlého inzulínu, null/0, společný builder a 22 provedených případů.

[Garmin: čas bolusu až na ciferník](garmin-bolus-hodinky.md) — kritický zápis cache, čtrnácté pole G 1, formátování a větší úsporná plocha 0.2; zdrojový přezkum se odděluje od nativního běhu.

[Web 2: pracovní obsah do 0.37](web2-obsah037.md) — úvod, rozhodování, staré kotvy, kaskáda a rozlišení redakční věty od skutečných datových cest aplikace.

[Otevřený Garmin widget](garmin-otevreny-widget.md): vlastnictví dat a view, pořadí dostupnosti bolusu, stáří statistik, fronty a omezené čtení po resetu; dvě vlastní zdrojové rozhodovací karty.

[Denní připomínka po změně dávky a během doručení](denni-pripominka-stav.md): vlastnictví stavu, série, pending, účty a kompatibilní úklid.

[Fronta plánovaných oznámení](fronta-planovanych-oznameni.md): zařazení, obnova, záložní doručení, text zpoždění a meze cache.

[Životní cyklus Garmin widgetu](garmin-zivotni-cyklus.md): systémové registrace, ovládací delegáti, foreground current a párovací ticker.

[Párovací klient hodinek](garmin-parovani-klient.md): čekající a aktivní přístup, místní časové brány, potvrzení účtu, odvolání a identita instalace.

[Stavy a vykreslení Garminu](garmin-zobrazeni.md): tři odlišné časy, IOB a prostor náhledu, podmíněná síť, fonty, graf, barvy a geometrie.

[Sběr, fronta a kurzory Garminu](garmin-sber-fronta-kurzory.md): skutečné časové okno, místní/serverový postup, kapacita, rozpočet dávky a obnova po přerušení.

[Aktivity a služba Garmin na pozadí](garmin-aktivity-pozadi.md): od události přes historii a frontu po dávku, přiložené current, následný GET a ukončení.

[Diagnostika a sonda Garminu](garmin-diagnostika-sonda.md): přesný význam čítačů, časů, barev, technického zdraví a resetů; zdrojová mez absolutních prázdných hlášení.

- [Nativní relace čtení paměti pera NovoPen](novopen-nativni-relace.md) — protokol, známé a neznámé množství, čas, watermark a hranice technického úspěchu.

- [Android most NovoPen](novopen-android-plugin.md) — kanál, pending odpověď, výsledek JSON, běžné zrušení a zánik aktivity.

- [Android aktivita a kanály](android-main-kanaly.md) — Health Connect, sdílení, lifecycle a pasivní NFC.
- [Laboratorní NFC a BLE](libre-laboratorni-nfc.md) — debug cesta, aktivní příkazy a meze raw výpočtu.

- [Navigace průvodce V2](pruvodce-navigace.md) — stabilní ID, kroky, brány, časné dokončení a částečný zápis.
- [Sdílené karty a kontrakt kroku](pruvodce-karty-a-kontrakt.md) — vysvětlení, tri-state oprávnění, callback a rozdíl mezi definicí kroku a uloženými daty.
- [Termín kontroly v průvodci](pruvodce-termin-kontroly.md) — předvyplnění, místní uložení, server a meze připomínek.

- [Datový řadič Deníku](denik-cubit.md) — sedm druhů, období, hledání, účet a souběh.

- [Místní jídelní událost: tabulka a DAO](jidelni-udalosti-uloziste.md) — identita, snapshoty, tombstone, limity, indexy a dva různé způsoby opravy.

- [Jídelní repozitář: smlouva a místní vytvoření](jidelni-repozitar.md) — transakce události a fronty, entita a provozní signál.

- [Místní léčba hypo: data, ACK a smazání](lecba-hypo-uloziste.md) — skutečné paměťové SQL ověření a přesné podmínky helperů.

- [Místní inzulin: výběry, ACK a fronta vazeb](inzulinove-davky-dao.md).
- [Inzulinové schéma: 20 sloupců, identity a migrace](inzulinove-davky-schema.md).

- [Živý stav hlavního Přehledu](dashboard-bloc.md) — odběry, aktuální CGM, statistiky, IOB, pauza a účetní hranice.

- [Oura provider, tokeny a OAuth state](oura-provider-auth.md) — přesné stránkování, chybové návraty a noční výběr.

- [Dexcom Share: připojení, polling a příjem dat](dexcom-share-provider.md) — časová identita, odmítání bodů, šifrování a význam stavů.

- [Senzorové relace a očekávaná životnost](senzorove-relace-zivotnost.md) — odpočet, záloha, tombstone a návrh aktivace.

- [Serverový archiv upozornění](notifikace-archiv-historie.md) — klientské tvrzení, text, dedup a offsetová historie.

- [Životní cyklus připomínek](pripominky-zivotni-cyklus.md) — kontrola u lékaře,tlak,náplň,jehla a šest senzorových slotů.

- [Celý mobilní SyncService](synchronizacni-sluzba.md) — pořadí domén,potvrzení jednotlivých entit,v2 a starší obnovy.

- [Health Connect ingest a časové kontrakty](health-connect-ingest-cas.md) — sloučení dne, přesný UTC dedup a časová okna.
- [Export jídel a audit](export-audit-kontrakty.md) — rozsah,10000řádková stránka, snapshot a transakční meze.

- [Pizza připomínka a její text](pizza-pripominky.md) — jediný plán, snapshot CGM/IOB, úprava porce a různé cesty zrušení.

- [Historie oznámení a její UI](historie-oznameni-ui.md) — tři stavy, textový detail, clear a navigace.

- [Příjem provozního tepu telefonu](provozni-tep-prijem.md).
- [Redakce citlivých částí access URL](redakce-access-url.md).

- [Ověření tepu,času a exportu](overeni-tep-cas-export.md):přesný rozsah 39 izolovaných případů.

- [Vytvoření uživatele a výchozích kategorií](ucet-kategorie-bootstrap.md):rozdíl sestavení,přidání a potvrzení dat účtu.

- [Evidence náplně,jehly a dluhu](napln-a-jehla-jadro.md).

- [Nastavení oznámení a systémové povolení](nastaveni-oznameni.md).

- [Centrální směrování a všech 45 stránek](smerovani-aplikace.md).

- [Záznam léčby hypo](dialog-lecby-hypo.md), [katalog a přenos](katalog-lecby-hypo.md), [plný editor](nastaveni-katalogu-lecby.md), [rychlý editor](pruvodce-katalogem-lecby.md) a [serverový feed](lecba-hypo-http.md).

- [Časová pojistka reportu](verejny-report-timeout.md), [místní hodinová okna](denni-okna.md) a [informativní korekční upozornění](korekcni-upozorneni.md).

- [Statistiky a skutečná okna](inzulinove-statistiky-ui.md), [nápovědy a dlaždice](napoveda-a-statisticke-dlazdice.md), [průvodce životností senzoru](pruvodce-zivotnosti-senzoru.md).

- [Stránka zásob a její operace](zasoby-stranka.md): formuláře,předvolby,retry a oddělené serverové/místní výsledky.

- [Ranní interní zátěž](ranni-zatez.md) a [ukazatele možné nemoci](ukazatele-mozne-nemoci.md): přesné vstupy,baseline,dostupnost a vlastní prahy.

- [Číslování citací a oddíl zdrojů reportu](citace-reportu.md): pořadí,opakování,escapování a hranice bibliografického dokladu.

[Čištění a normalizace textu](textove-cisteni.md): uložení, hledání, mezní větve a odlišné HTML escapování.

[Tok zásob přes API, naskladnění, průvodce, statistickou kartu a monitor](zasoby-tok.md): odlišné předvolby, opakování a hranice oznámení.

[Sportovní taxonomie](sportovni-taxonomie.md), [verze a API pomocníci](verze-a-api-pomocnici.md) a [vývojářská bezpečnostní pojistka, retry a skriptový dataset](kostry-a-dataset.md): přesný rozsah použití a vedlejších účinků.

[Mobilní služba senzorových relací](senzorove-relace-sluzba.md): místní historie, síťová fronta, obnova, účetní hranice, očekávaná životnost a skuteční volající.

[Správa relací senzorů v mobilu](senzorove-relace-ui.md) a [karta přehledu s REST klientem](senzor-prehled-api.md): skutečná ovládání, uložení, obnova, skladový dotaz a viditelnost.

[Úplné klientské sestavovací skripty](klientske-sestavovaci-skripty.md): brány, prostředí, zkrácené otisky, modelové výsledky a rozdíl mezi vytvořením souboru a instalací.

[Verzovací brány sestavení a nasazení](verzovaci-brany.md): dvě textové kontroly, skuteční volající a rozdíl mezi shodou evidence a ověřeným nasazením.

[Health Connect v telefonu](health-connect-sluzba.md): oprávnění, čtení, nula kroků, spánkové sjednocení, cache a oddělené serverové potvrzení.

[Co potvrzuje 37 izolovaných případů deduplikace Health Connectu](health-connect-overeni-dedup.md).

[Health Connect: synchronizace dneška a historie](health-connect-popredi.md) a [mobilní deduplikace](health-connect-deduplikace.md): kadence, postup markeru, časové překryvy a přesná identita okamžiku.

[Telefonní LibreLinkUp](librelinkup-sluzba.md): přihlášení, sledovaný člověk, stream, místní historie, poller a oddělené serverové připojení.

[Stránka inzulinových per](inzulinova-pera-stranka.md): draft, potvrzení, sklad, podtypy a řešení neúplných záznamů.

[Doplnění běhových závislostí brány](brana-behovych-zavislosti.md): vlastní verzová kontrola, dočasná instalace a rozdíl K2/plné sady.

[Detail a připojení Libre](libre-senzor-stranka.md): místní snímek, statistiky všech zdrojů, výběr člověka a oddělené odpojení.

[Dexcom detail a připojení](dexcom-senzor-a-pripojeni.md): místní snímek, dvojí stav spojení, přihlašovací dialog a odpojení.

[Pětikrokové přidání pera](pridani-pera-pruvodce.md): validace, nový sken a předané dávky, dokončení a dílčí účinky.

[Historie parametrů profilu](historie-parametru-profilu.md): vznik záznamu, počáteční doplnění a rozlišení známého nastavení od nezjištěné minulosti.

Darování dat má [společnou mapu](darovani-dat-mapa.md): [backend a API](darovani-dat-backend.md), [příprava a kurzory](darovani-dat-balicky.md), [obsah a formát](darovani-dat-format.md), [mobilní řízení](darovani-dat-mobil-core.md), [obrazovky a dokumenty](darovani-dat-obrazovky-a-dokumenty.md), [přenos](darovani-schrankou.md), [přijímací schránka](darovani-prijimaci-schranka.md) a [údaje o dárci](darovani-udaje-o-darci.md).

[Telefonní kopie staršího Garmin tokenu](garmin-token-telefon.md): migrace úložiště, místní expirace, obnova, odhlášení a rozdíl od současného párování kódem.

- [Místní katalog: DAO, companion pole a hranice změn](jidelni-dao.md).

## Cesta zobrazeného údaje Na pero

[Na pero: výpočet, přenos, vykreslení a ruční zápis](na-pero-cesta-vystupu.md) propojuje krok pera se serverovým pravidlem a vysvětluje rozdíl mezi návrhem, pomocnou uloženou hodnotou a skutečnou dávkou.


[Zdroj glykémie a karanténa na dávkových kartách](davkove-karty-zdroj-a-karantena.md) vysvětluje dohledání popisku, nejednoznačnost, čekání a odlišné stavy bez změny výpočtu dávky.
