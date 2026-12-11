# Cyklus na stránce Souhlasy a verze jednotlivých účelů

[Uživatelský postup](../uzivatel/souhlasy-cyklus-a-darovani.md) · [Původní obrazovky](souhlasy-obrazovky.md) · [Serverové souhlasy](souhlasy-server.md) · [Darování](darovani-dat-backend.md)

Aktuální delta zahrnuje celé `consents_page.dart`, mobilní test odvolání a serverový test verzí účelů. Má 77 jednotek: 66 zachovaných mobilních identit a 11 dřívějších Python raw identit s prvním individuálním výkladem. Dalších 30 deklarací a 31 callback rolí jsou doplňkové pohledy na tentýž kód; nejsou dalšími funkcemi. Nový UI, test, HTTP nebo DB běh nevznikl.

## Jeden snapshot a dva druhy ovladačů

Pevný katalog má osm položek. Šest bez `cesta` vytváří SwitchListTile, dvě darovací s `cesta='/donation'` odkazové karty. `_load` jedním snapshotem naplní granted, needsReconsent a stopped. Chybějící granted je v UI false. Repository navíc zrcadlí diagnostický a crash souhlas do místních úložišť, takže načítání není obecně bez vedlejších účinků.

Odkazová karta jen vykreslí stav, otevře společnou route a po návratu při mounted načte snapshot. Nepředává účel jako navigační parametr a nevolá `_toggle`. Globální komentář o vypnutém vynucování v historickém úvodu není ověření současné konfigurace serveru.

Běžný `_toggle` má per-purpose busy a optimistický stav. Při false deleguje potvrzení; při zrušení vrátí previous bez chybové věty. Při výjimce vrátí previous, vyprázdní textovou cache a ukáže serverový důvod či fallback. Neprovádí účetní rollback serveru a úspěch automaticky neobnoví needsReconsent/stopped. `_load` nemá generaci výsledků, proto souběžné refresh požadavky mohou závodit.

## Verze a text nejsou stejný údaj

`_verzeProGrant` zvolí vlastní verzi účelu ze serverového textu, jinak globální verzi serveru a nakonec lokální `kConsentVersion='5.0'`. Cache se načítá líně a `_load` ji sám neruší. Stránka běžných přepínačů ukazuje krátký místní popis, neposílá `textHash` a neprokazuje přečtení plného textu. Reconsent stránka používá předaný skutečný text a jeho vlastní verzi/hash podle svého kontraktu.

Současné darování má text 6, cyklus 5 a globál 5; starší komentář u konstanty proto nelze použít jako jediný zdroj všech verzí. Python fixture `katalog_ucel_6` mění dočasně care_analytics na globál + 1; číslo v jejím názvu není samotným algoritmem. Grantové testy připravují aktivní DB ConsentVersion ručně, odděleně od katalogového textu. Při aktivní DB 6 stará 5 skončí očekávanou 409, bez version server doplní aktivní. Jde o zdrojová očekávání, nikoli provedené výsledky.

## Hranice samostatného odvolání cyklu

<a id="hranice-samostatneho-odvolani-cyklu"></a>

Rezervovaný nález **FIND-D3-848** je podmíněný konkrétní UI cestou: uživatel má aktuální udělený `data_donation_cycle`, který nemá needsReconsent, a chce odvolat jen tento grant při zachování ostatního darování.

- Obě darovací karty otevřou stejnou `/donation` bez volání `ConsentsRepository.revoke('data_donation_cycle')`.
- Editor umí vypnout již zapnutou kategorii `cycle` přes PUT settings; tím ale nevznikne odvolání grantového řádku.
- Celkové odvolání volá backendovou službu pro `DATA_DONATION_PURPOSE`, vypne identitu/darování a případně vytvoří odvolací balíček. Není stejnou operací jako granulární revokace cyklového souhlasu.
- `ReconsentService.check` vybírá jen needsReconsent. I userInitiated obejde místní frekvenční limity, ale neudělá z aktuálního souhlasu čekající položku.

Tato kombinace nedokládá samostatný dosažitelný ovladač granulární revokace pro popsaný stav. Neříká, že chybí obecné backendové `POST /consents/{purpose}/revoke` nebo že jiný klient nemůže toto API použít. U skutečně čekajícího znění existuje jiný reconsent průchod. Nález není totéž co 843 optional-off v novém průvodci: tam jde o vynechané PUT obou false pro kontakt/domácnost, zde o rozdíl kategorie a grantového záznamu.

Novější commitový záměr „aby šel odvolat“ nepřebíjí skutečné tělo. Rozpor je datovaný v pracovní časové ose; nepřepisuje aplikaci a neobsahuje provedený revoke.

## Co mobilní test odvolání skutečně kontroluje

[Jednotlivé karty](../reference/mobile/darovani-dat-testy.md) mají osm scénářů: čtyři widgetové a čtyři běžné. `_Api` a `_Uloziste` jsou náhrady. Připravená revoked odpověď neověřuje skutečný server, čítač smazano neověřuje SecureStorage a přítomné tlačítko sdílení neprokazuje jeho použití.

Změněný `_odvolatPresUi` používá `scrollUntilVisible` s krokem 200 a prvním Scrollable, potom pump a tap. Oproti ensureVisible může najít i položku, kterou líný ListView dosud nepostavil. Šest pump po 20 ms není obecné čekání na libovolnou operaci. Testový scénář sdílení by vytvořil systémový tmp adresář, zapsal bajty 7/8/9 a zaznamenal cestu náhradou sdílení; zde se nic z toho neprovedlo. Injekce testového adresáře a sdílení však nenahrazují předchozí statický `AccountSwitchCleanup.smazExporty(starsiNez: exportyLhuta)`. Ten před downloadem zkouší systémový exportní adresář a mazání starých souborů; jednotlivé i celkové chyby zachytí. Ani tento pokus zde nebyl spuštěn.

Test pojmenovaný mazáním při přepnutí účtu pouze hledá klíč ve statickém seznamu úklidu. Neprovádí skutečné přepnutí nebo výmaz. Pauza kontroluje volání disable a absenci revoke v náhradě, nikoli skutečnou změnu serverového nastavení.

## Co serverový test verzí skutečně kontroluje

[Samostatná reference jedenácti definic](../reference/backend/testy-souhlasu-verze-ucelu.md) zahrnuje šest test_ funkcí a pět fixtures/helperů. Autouse fixture čistí paměť limiteru, uživatelská fixture by prováděla ORM add/flush, login helper testový POST. Samotná absence markeru db neznamená bezpečnou kolekci bez databáze nebo aplikačních importů.

Test texts rozlišuje donation 6 od ostatních současných globálních verzí. Nejde o univerzální test všech budoucích vlastních verzí. Test odmítnutí staré 5 očekává 409 a část textu, ale sám pak nedotazuje neexistenci UserConsent. Test bez version kontroluje odpověď 6, nikoli samostatný DB SELECT. Tři kompatibilní parametry 5.0/5/int 5 nejsou běh historických APK.

Všechna tato očekávání jsou **NOT_EXECUTED**. Původních 74 izolovaných kontrol mobilních řídicích metod zůstává historickým důkazem u svého původního SHA a rozsahu; nebylo přehráno na aktuálních zdrojích ani rozšířeno na Flutter render. Zdroj, build, nasazení a instalaci odděluje [matice vydání](../zmeny/vydani.md).

## Ruční příklady odvozené ze zdroje

<a id="souhlasy-cyklus-neprovedene-priklady"></a>

Všech následujících 30 případů je **NOT_EXECUTED**. Jde o konkrétní syntetické vstupy a očekávání odvozená čtením kódu, nikoli o výsledky testů, stav skutečného účtu nebo zjištění na telefonu. Omezení testových náhrad platí i pro tyto příklady.

| Příklad | Vstup nebo výchozí stav | Očekávání podle zdroje |
|---|---|---|
| 001 | Metadata s key=data_donation_cycle a cesta=/donation. | Nenull cesta vybere odkazovou kartu místo běžného přepínače; vytvoření metadat nevolá API. |
| 002 | Nový State, žádný dokončený snapshot, _loading=true a prázdné mapy. | Tělo zobrazí načítací větev; z prázdné mapy nelze odvodit aktuální serverový grant. |
| 003 | Snapshot: care_analytics granted=true, cycle needsReconsent=true; State zůstane mounted. | Po načtení se naplní mapa grantů a množina potřeb; repository může navíc změnit místní diagnostické preference. |
| 004 | _error má starou chybu; první setState při novém _load. | Nastaví _loading=true a _error=null; staré granted/text cache tímto callbackem nevymaže. |
| 005 | Úspěšný snapshot po await a mounted=true. | Druhý setState uloží snapshotové mapy a stopped a ukončí loading. |
| 006 | getSnapshot vyhodí výjimku a State zůstane mounted. | Chybový setState ukončí loading a uloží obecnou zprávu; neprokazuje nezapsání dřívějšího serverového účinku. |
| 007 | getIt nemá dostupný platný LocaleCubit nebo získání vyhodí výjimku. | Helper zvolí cs; samotný tento výsledek není důkaz skutečné locale textu vráceného serverem. |
| 008 | Cache je dostupná: vlastní verze data_donation=6, globální=5, lokální fallback=5.0. | Vrátí 6. Když vlastní verze chybí, serverová globální 5 má přednost před lokální 5.0. |
| 009 | Běžný účel není busy; předchozí grant=true; uživatel přepne false a potvrzení zruší. | Optimistická hodnota se vrátí na true, busy se uvolní a zrušení není chybový snackbar. |
| 010 | První setState v _toggle(purpose,false), předchozí hodnota true. | Přidá purpose do _busy a optimisticky nastaví grant=false, aniž tím potvrdí serverový revoke. |
| 011 | Potvrzovací helper v _toggle vrátí false. | Odpovídající rollback callback obnoví previous; nepřepisuje serverovou databázi. |
| 012 | Grant/revoke v _toggle vyhodí výjimku po optimistické změně. | Chybový callback obnoví previous; rodič navíc vyprázdní text cache a zobrazí chybu. |
| 013 | finally v _toggle při mounted=true a purpose v _busy. | Callback odstraní účel z busy; pokud State mounted není, rodič odstraní položku bez setState. |
| 014 | Aktuální cyklový grant nemá needsReconsent; userInitiated=true. | Frekvenční omezení se obejde, ale služba tím nevytvoří čekající položku z aktuálního grantu. Null prompt má v UI obecný snackbar. |
| 015 | Serverový stopped záznam obsahuje účel a důvod; stránka jej vykreslí. | Karta ukáže serverový stav a cestu k novému znění; samotná karta nerozhoduje o grantu. |
| 016 | Karta data_donation_cycle má granted=true a cesta=/donation. | Zobrazí odpovídající stav a společný odkaz, bez vlastního tlačítka revoke tohoto grantu. |
| 017 | Uživatel klepne na cyklovou kartu a po navigaci se vrátí; State je mounted. | onTap awaituje pushNamed(/donation) a potom _load; účel neposílá jako parametr. |
| 018 | Běžný, dosud neudělený účel při enforcement=false ve snapshotu. | Panel vysvětlí omezení podle snapshotu. Vykreslení samo neudělí souhlas ani nezmění serverový enforcement. |
| 019 | Serverový účel není jedním ze čtyř klíčů známých _popisUcelu, například data_donation_cycle. | Pomocník vrátí původní klíč; nejde o dynamicky načtený titul právního textu. |
| 020 | Po načtení osm metadat: šest cesta=null a dvě cesta=/donation. | Vytvoří šest běžných přepínačů a dvě odkazové karty; chybějící grant se v ovladači čte jako false. |
| 021 | _introInFlight=false, prefs klíč chybí, context mounted; uživatel dialog zavře klepnutím mimo. | Příznak se nastaví před try, po zavření se uloží prefs true a finally odblokuje; žádný grant nevznikne. |
| 022 | V úvodním dialogu uživatel zvolí otevření Souhlasů. | Callback nejdřív zavře dialog a potom otevře ConsentsPage; neodesílá grant ani potvrzení serverového znění. |
| 023 | Testová položka f9_odvolat je v prvním Scrollable mimo aktuální výřez. | Helper by použil scrollUntilVisible krokem 200, pump/tap a dvě sady šesti pump po 20 ms; výsledek není zaručen pro libovolné UI/latence. |
| 024 | Náhradní revoke vrátí ruční větev s donor/kód/důvod a bez balíčku. | První widgetový scénář požaduje ruční údaje, žádné share tlačítko a smazano=1; žádný skutečný trezor se zde neověřuje. |
| 025 | Náhradní revoke vrátí balíček a počet 3. | Druhý widgetový scénář požaduje text počtu a share tlačítko; na sdílení neťuká a nedokládá doručení. |
| 026 | ID balíčku=9, náhradní download vrátí bajty [7,8,9]; adresar i sdilej jsou injektované. | Scénář by požadoval jeOk, příponu a stejné přečtené bajty. Před injektovaným adresářem stále proběhne pokus statického úklidu systémových exportů. |
| 027 | Statický seznam AccountSwitchCleanup.trezorOsobni a klíč OdvolaciKodUloziste.klic. | Assertion ověřuje pouze členství klíče; neprovádí přepnutí účtu, secure wipe ani ochranu proti pozdnímu zápisu. |
| 028 | Veřejný dočasný katalog má globální verzi 5 a care_analytics původně 5. | Fixture vytvoří dočasnou kopii s care_analytics=6, ostatní verze zachová a monkeypatchne cestu; aktivní DB verze tím nesynchronizuje. |
| 029 | Fixture DB má aktivní care_analytics verze 6, požadavek nese version=5.0. | Zdroj testu požaduje HTTP 409 a substring stale_or_unknown_version; samostatnou absenci UserConsent po odmítnutí nečte. |
| 030 | Fixture DB má aktivní care_analytics verze 6, tělo grant požadavku vynechá version. | Zdroj požaduje odpověď 200 a version=6. Neprovádí vlastní SELECT uloženého UserConsent a nezkouší explicitní null. |
