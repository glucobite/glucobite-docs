# Testy darování dat a historie profilu

Tato příručka vysvětluje, jak serverové testy chrání darování dat F9 a historii parametrů K9, jaké prostředí potřebují a kde jejich důkaz končí. Test je naprogramovaná kontrola očekávání. Samotná existence testu ani jeho název neznamenají, že kontrola proběhla nebo že pokrývá všechny možné situace. Při tvorbě této dokumentace byly zdroje čteny staticky; žádný z níže popsaných testů nebyl spuštěn.

Celý blok zahrnuje patnáct souborů, 360 vlastních funkcí, tříd a uzavřených pomocníků a 48 doplňkových deklarací. Rozcestník navíc vede strážce slabých tajemství RUN7-ROT, který s darováním nesouvisí. Počet funkcí není počet případů: parametrizovaná funkce může vytvořit desítky případů, zatímco pomocná třída sama není test. [Podrobný rozcestník](../reference/backend/testy-f9/README.md) vede ke každé jednotlivé definici. Obecný výklad testování je v [příručce testování](testovani.md); chování historie popisuje [technická příručka profilu](../technika/historie-parametru-profilu.md). Při původním přezkumu dvanácti souborů měl změněný výřez pěti souborů 172 jednotek a 104 test_ definic; dalších 141 jednotek sedmi nezměněných zdrojů se tehdy znovu neautorovalo. Moduly RUN9 a G5 mají vlastní pozdější stránky.

## Jak jednotlivé vrstvy spolupracují

Darování má několik samostatných hranic. Výběr dat rozhoduje, které tabulky a sloupce smějí do exportního modelu. Pseudonymizace mění identifikátory a kalendář. Sestavení balíčku převádí uložené hodnoty do souborů, přidá manifest a náhled a vytvoří šifrovanou obálku pro příjemce. API zajišťuje autentizaci, výslovný souhlas, nastavení, stažení a odvolání. Historie K9 uchovává změny vybraných profilových parametrů, aby export nemusel předstírat znalost jejich platnosti v minulosti.

Každá sada zasahuje jinou část této cesty. Úspěch schématu JSON například nedokládá správnost SQL výběru. Stejně tak 404 pro neexistující ID není test skutečného cizího záznamu a přijatá download odpověď není důkaz, že ji člověk předal výzkumníkovi.

| Sada | Co konkrétně kontroluje | Podstatná mez |
|---|---|---|
| [Závislosti brány](../reference/backend/testy-f9/brana-zavislosti-2026-10-24.md) | Falešná instalační metadata, operátory verzí, pořadí cest, CLI a text shell kroků. | Testy shell hlavně čtou; samotný helper nic nestahuje. |
| [Úplnost allowlistu](../reference/backend/testy-f9/f9-allowlist-uplnost-2026-10-23.md) | Rozhodnutí pro vlastněné tabulky, existující sloupce, povinné jádro a omezené importní vzory. | Zákaz vybraných importů není obecný důkaz nemožnosti komunikace. |
| [API darování](../reference/backend/testy-f9/f9-api-darovani-2026-10-23.md) | Stavy 401/409/422/404/410, jednorázové vydání kódu, sestavení, download, souhlas a výmaz. | Část používá skutečnou testovou DB, dočasný outbox a testový šifrovací klíč. |
| [Obsah balíčku](../reference/backend/testy-f9/f9-balicek-2026-10-23.md) | Soubory, JSON schémata, manifest, náhled, sentinel údaje, ZIP a age. | Syntetické řádky procházejí mappery bez DB SELECT. |
| [Vypnutý stav a limity](../reference/backend/testy-f9/f9-dormant-2026-10-23.md) | Dostupnost, příjemce, plánovač, timeout a atomický zápis. | Timeout používá náhradu stavby; aktuální provozní flag nečte. |
| [Ochrana matematiky](../reference/backend/testy-f9/f9-nesaha-na-matematiku-2026-10-23.md) | Sedm SHA-256 a importní textové pojistky. | Nezměněnost souboru není klinické ověření algoritmu. |
| [Pseudonymizace](../reference/backend/testy-f9/f9-pseudonymizace-2026-10-23.md) | Týdenní posun, čas dne, DST, UID a odvolací důkaz. | Posun nezaručuje anonymitu a nepokrývá každé pásmo. |
| [Souhlas F9](../reference/backend/testy-f9/f9-souhlas-darovani-2026-10-23.md) | Účel, pracovní text v6, reconsent, selhání brány a seed. | Kontrola vět není právní revize ani důkaz textu v konkrétní provozní DB. |
| [Schránka, profil a účet](../reference/backend/testy-f9/f9s-schranka-2026-10-25.md) | URL a reason codes, MockTransport, kontakt/domácnost, body/subject, cyklus, profil a shrnutí výmazu. | Část balíčků má falešné age bytes; přímý helper a náhled neprokazují celý grant/export/delivery tok. |
| [Historie K9](../reference/backend/testy-f9/k9-historie-parametru-2026-10-23.md) | ORM zachytávač, intervaly, migrační deklarace, API PUT a backfill. | Statická shoda názvů sloupců neověřuje jejich SQL typy a omezení. |
| [Celá A/B izolace](../reference/backend/testy-f9/multiuser-isolation.md) | Oddělené identity, záznamy, hodinky, dohled, export a nové F9 balíčky. | Vybrané útoky a ruční seznam cest nejsou úplný penetrační test. |
| [Darování naostro bez klíče (RUN9)](../reference/backend/testy-f9/run9-darovani-naostro-2026-11-09.md) | Bez veřejného klíče příjemce se do schránky nic nenahraje ručně ani automatem; jedna celá cesta s vymyšleným klíčem a místní schránkou. | Celá cesta potřebuje `node` a místní schránku, jinak se přeskočí. |
| [Izolace darování v plné bráně G5](../reference/backend/testy-f9/g5-izolace-darovani-2026-11-12.md) | V prostředí sady nezůstala žádná proměnná `DONATION_*` a darování má výchozí hodnoty. | Hlídá jen tři hodnoty nastavení; soubor příjemců ani limity neověřuje. |
| [Texty darování a správce z konfigurace (F0)](../reference/backend/testy-f9/f0-texty-darovani-a-spravce-2026-11-03.md) | Texty dokumentů k darování neobsahují údaje majitele ani označení rozpracovaného textu; správce se dosazuje z konfigurace a bez ní text řekne „nenastaveno“. | Údaje majitele hledá jen v soukromém repozitáři se solí otisků; ve veřejné kopii tato část nic nehlídá. |
| [Starší souhlasová pojistka](../reference/backend/testy-f9/souhlas-slibuje-jen-to-co-kod-dela-2026-09-11.md) | Registr účelů, textové stopy, výjimky scanneru a dvě přesné právní věty. | Výskyt v komentáři může splnit textový test; všechny dnešní položky registru mají True. |

## Nejdříve rozumět společnému testovému prostředí

`backend/tests/conftest.py` se uplatní i tehdy, když konkrétní tělo testu samo nevytváří session. Jeho session fixture `setup_schema` je autouse: připravuje databázi, ukončuje ostatní spojení do ní, provádí `drop_all` a `create_all` a na konci znovu odstraňuje schéma. Výběr `-m 'not db'` sám tuto fixture nevypne. Výraz „bez DB“ ve starším docstringu označuje způsob práce uvnitř testového těla, nikoli příslib bezpečného spuštění celé pytest kolekce bez databáze.

Kontrola testového URL požaduje název databáze `glucobite_test`, schéma začínající PostgreSQL a odmítá query i fragment. Název sám nepotvrzuje, komu server patří nebo zda je bezpečné jeho obsah smazat. Pro případné budoucí spuštění musí správce předem doložit izolovanou, postradatelnou testovou databázi a prostředí bez skutečných účtů a dat. Dokumentační práce tuto přípravu ani spuštění neprovedla.

Příprava přesměruje `DATABASE_URL`, nastaví testový JWT, vypne SMTP údaje, od 12. 11. 2026 odstraní z prostředí všechny proměnné `DONATION_*` ([G5](../reference/backend/testy-f9/g5-izolace-darovani-2026-11-12.md)), nastaví `ENVIRONMENT=test` a dočasné uploads. Některé další položky včetně klíčů šifrování používají `setdefault`; dříve přítomná hodnota tak může zůstat zachována. Dočasné uploads neznamenají automaticky izolaci každé libovolné složky z prostředí. Zejména náhradní test timeoutu stále vstoupí do wrapperu, který může uklízet dočasné soubory outboxu. Není to čistá funkce bez souborových účinků.

Fixture `db` drží testovou session nad transakcí a vnořeným rozsahem, používá `expire_on_commit=False` a provádí závěrečný rollback. ASGI klient směruje požadavky do testové aplikace a nahrazuje její `get_db`. Helper `_SF` v API sadě ani lokální `_Sf` u seeding testu neotevírají nezávislou databázi: vracejí tutéž předanou session a nezavírají ji. Takový test nezměří izolaci dvou skutečně souběžných session stavby balíčku.

Globální fixture vypíná limiter, pokud případ nemá marker `rate_limit_on`. Případ náhledu ho úmyslně má a očekává šest odpovědí 200 a sedmou 429. Izolační soubor má ještě vlastní autouse vypnutí limiteru a před/po čistí CGM cache. Jeho výsledky by proto nebyly testem zapnutých produkčních limitů. Úklid zbylých asynchronních úloh a front má vlastní meze; není zárukou, že se během testu nic nestalo.

## Jak by správce vybíral kontrolu

1. Určí konkrétní změněný kontrakt a přečte kartu příslušného testu včetně fixtures a vedlejších účinků. U změny příjemců patří dohromady konfigurace, dostupnost a testy šifrování; u změny ICR historie nestačí balíčkový JSON test.
2. Připraví a nezávisle ověří postradatelné testové prostředí podle obecné [příručky testování](testovani.md). Přítomnost markeru či slova „bez DB“ tento krok nenahrazuje.
3. Zkontroluje přesný commit, deklarované závislosti a způsob brány. Běhové piny se do kopie doplňují zvláštním krokem; testovací závislosti mají jiný instalační postup.
4. Teprve v autorizovaném izolovaném prostředí zvolí soubor nebo jednotlivý případ. Výběr testu není návod vypnout společné fixtures, přepsat chráněný otisk nebo přeměnit selhání chybějící knihovny na skip.
5. Výsledek uloží s commitem, prostředím, počtem skutečně provedených případů a důvody skip. Nezamění starší záznam v historii za nový výsledek aktuálních zdrojů.

Toto jsou vysvětlené předpoklady budoucího ověření. Nejde o seznam provedených kroků tohoto dokumentačního běhu.

## Závislosti brány a chybějící šifrování

Nová testová sada požadavkového helperu používá falešné adresáře `*.dist-info` s `METADATA` v `tmp_path`. Tím oddělí zkoušku porovnání verzí od balíků nainstalovaných na počítači. Ověřuje mimo jiné 27 kombinací operátorů, pět normalizací názvů, přednost první cesty a zachování markeru při předání požadavku pipu. U CLI případů by se spouštěl nový Python proces; u syntaxe shellu případně `bash -n`. Nic z toho při dokumentování spuštěno nebylo.

Společný shell má rozdílné kroky pro testovací knihovny a chybějící běhové piny. Nová funkce běhových závislostí používá `--target` do `.brana-zavislosti`, `--no-deps` a následnou kontrolu, že helper již nic nevrací. Zákaz `--break-system-packages` v jejím testu se vztahuje na tělo této nové funkce; jiný krok instalace `requirements-dev` tuto volbu používá. Nelze proto tvrdit, že celá brána systémové prostředí vůbec nemění.

Výběr `_bash` preferuje Git Bash, poté použije `shutil.which('bash')`. Přes komentář o nežádoucím WSL fallback sám původ nalezeného programu neodmítá. Test syntaxe může být přeskočen, pokud Bash nalezen není. Samostatná textová pojistka tedy nemá být vydávána za ověřenou kompatibilitu celé brány na každém Windows stroji.

## Obsah balíčku a ochrana hodnot

Fixture `_model` obsahuje syntetické glukózy, jídla, dávky, rescue, senzor, profilové intervaly a volitelné zdroje. Používá skutečné funkce mapování řádků, ale neprovádí SQL výběr. Zkouška úplnosti allowlistu má odlišný účel: kontroluje, že každá vlastněná tabulka dostala rozhodnutí a že povolené sloupce existují v modelech a nepatří do zakázané množiny.

Povinné jádro má šest kategorií: `glucose`, `insulin`, `carbs`, `rescue`, `profile` a `sensors`. Přísná normalizace odmítne jeho vypnutí, tolerantní stavová varianta jej vrátí zapnuté. Volitelné kategorie jsou ve výchozím stavu vypnuté; balíčková fixture `VSE` je zapíná schválně, aby je pokryla.

Chybějící sacharidy zůstávají chybějící s důvodem, místo aby se změnily na nulu. Existujících 37,4 g zůstává 37,4 g. Neznámý začátek historie profilu má `startDate=null` a důvod; chybějící ruční ISF se nedopočítá jako údaj, který byl kdysi uložen. Test tím chrání věrnost exportu, nikoli léčebnou správnost uložených hodnot.

Názvy jídel skutečně patří do `gb_food_name` i náhledu. Test s názvem o „žádném úniku volného textu“ hledá konkrétní sentinel poznámky, sériového čísla a IANA pásma. Zelený výsledek by nedokazoval odstranění všech textových osobních údajů: už název jídla může osobní údaj obsahovat. Nezaměňovat poznámku a název.

JSON validátor kontroluje strukturu a schéma bez předaného `format_checker`. `jsonschema` je stále `importorskip`, zatímco `pyrage` je povinný běžný import. Pořadí a časová metadata ZIP jsou deterministické pro stejné vstupní soubory. Náhodná age obálka má jiný účel a tato kontrola neslibuje její shodné bajty. Odmítnutí cizího klíče se ověřuje širokým očekáváním `Exception`, bez přesného typu.

## API, odvolání a oddělení účtů

API případy pracují s konkrétními odpověďmi. Slovníkový detail routeru globální handler zabalí do `error`; helper `_chyba` proto vyžaduje objekt právě tam. Zapnutí bez explicitního souhlasu má 409, zakázané vypnutí jádra 422 a anonymní vybrané operace 401. Opakovaný enable zachová identitu, ale znovu nevrátí jednorázový kód. To samo netestuje ztrátu první odpovědi a obnovu kódu v mobilu.

Balíčkový API případ vloží pět CGM řádků, postaví soubor s testovým klíčem, zkontroluje hlavičky a dešifrovaný obsah, náhled a následnou nedostupnost po smazání. Druhý balíček má v tomto scénáři nula `entries`; z toho neplyne, že všechny tabulky exportují vždy pouze nová data. Okenní zdroje a profilová historie mají vlastní chování. Download odpověď ani `downloaded_at` nejsou potvrzením doručení člověku nebo výzkumníkovi.

Požadavek na ID 999999 je zkouška neexistujícího balíčku. Skutečný A/B útok je v celém izolačním souboru: B nesmí vidět seznam A, stáhnout, prohlédnout ani smazat jeho ready záznam. Tento případ vkládá metadata s fiktivním jménem souboru a nezkouší vlastníkův úspěšný download skutečného souboru. Obě kontroly se doplňují a nelze je sloučit do silnějšího tvrzení, než co jejich těla dělají.

Výmaz testového účtu v nové F9 sadě kontroluje odstranění dárcovských DB položek a dočasného outboxu. Starší obecný account-delete případ naopak zkouší chybné heslo a nepotvrzený úkon a úspěšný výmaz nedokoná. Počet odstraněných souborů v testové složce není zárukou fyzického výmazu všech kopií, záloh ani dat již předaných příjemci.

## Historie profilu a neznámá minulost

Část K9 používá `Session()` bez enginu a přímo volá `_zachyt`. Sleduje nové objekty v `session.new`, změnu ICR, časové zóny a známé výchozí hodnoty. Historie app settings nyní respektuje povolený seznam klíčů: konkrétní změna jednotky či alarmu se zaznamená, URL a UX údaje z nových případů nikoli. Jde o čekající ORM objekty, ne důkaz skutečného flush. Samostatné API případy doplňují PUT a tvar odpovědi.

Simulovaná chyba diff pomocníka nesmí vyletět ze zachytávače a profilová hodnota zůstane změněná. To nezaručuje přežití každé pozdější DB chyby. K9 kontroluje řetěz 0103→0104→0105 a přímé dědice dvou revizí; nový F9s případ samostatně kontroluje dědice 0105 a deklarace 0106. Nejde o úplný Alembic graf. Test shody sloupců u dárcovských modelů hledá názvy v konkatenaci textů 0105 + 0106, nikoli SQL typy, omezení nebo aplikované schéma.

Backfill test má v docstringu dva profily, ale aktuální tělo vkládá jeden změněný profil. U něj ověřuje `valid_from=None`, důvod neznámé starší historie a známý okamžik od `updated_at`. Přes náhradní `op.get_bind` volá `upgrade` nad již existující testovou tabulkou. Není to kompletní nasazení migrace na prázdnou ani provozní databázi.

## Co znamená pokrytí izolace a souhlasů

Izolační registr porovnává přímé soubory `routers/*.py` se třemi kategoriemi. Mapované jméno musí existovat jako callable v testovém modulu. Kategorie čekající na plný útok má strop dvanáct. Ruční seznam 45 čtecích URL má anonymní fail-closed test. Tato mechanika odhaluje neklasifikovaný nový router, ale sama nezjistí každou novou HTTP operaci ani nezaručí úplný útok na všechna pole.

Pozitivní dohledová admin větev pouze zakazuje 401 a 403. Odpověď 500 by její dvě nerovnosti splnila. Tuto větev tedy popisujeme jako dílčí kontrolu průchodu autorizací, nikoli důkaz zdravého endpointu. Podobně několik testů používá textové sentinely e-mailu či hodnoty; neprovádějí strukturální srovnání každého návratového pole.

Starší souhlasový scanner hledá hodnotu účelu i velká písmena názvu výčtu, včetně komentářů. Výjimku má samotná deklarace účelů. Nečitelný soubor hlídá samostatný test, aby nešlo potichu vyvodit neexistenci výskytu. Aktuální registr má osm hodnot True včetně `data_donation` a `data_donation_cycle`; False parametrizace je prázdná a globální zámek se hned vrací. Nejde o doklad skutečné dnešní konfigurace serveru. Filtr skrytých adresářů platí jen pro přímé děti backendu; následné rekurzivní hledání může projít vnořené skryté adresáře.

Dvě textové pojistky právního podkladu zakazují přesné věty a jsou podmíněné textovými stopami v kódu. Neověřují celý právní dokument. Konkrétní mez je vidět na jeho různých SMTP formulacích: jedna část popírá externí SMTP a jiná uvádí Seznam pro reset, ale zakázaná přesná testová věta je formulována jinak. Jde o statickou textovou nekonzistenci a omezení pojistky; zde se neposuzuje právní platnost ani skutečný SMTP provoz.

## Nové schránkové a demografické scénáře

[Samostatný podrobný průchod](testy-f9-schranka-profil-ucet.md) vysvětluje, jak číst náhrady, připravený fake AGE balíček, současnou verzi souhlasu 6 proti starším fixture literalům 5, modelový denní default proti DB 7 a rozdíl náhledu od skutečného exportu. Všech 104 testových definic změněného výřezu má explicitní stav NEPROVEDENO.

## Ruční ukázky a evidence výsledků

Následující ukázky jsou ručně odvozené, neprovedené příklady čtení kódu:

| Vstup | Očekávání podle zdroje | Co z něj neplyne |
|---|---|---|
| `x~=1.4.2`, instalováno `1.5.0`. | Požadavek zůstane nesplněný. | Úspěšná instalace pipem. |
| Jídlo má sacharidy `None`. | Bez `carbs`, s vysvětlením chybějící hodnoty. | Doporučený nutriční nebo léčebný postup. |
| Dvě události v Praze 25. 10. 2026 v 00:30 a 01:30 UTC. | Lokální 02:30 dvakrát, offsety 120/60 minut a rozdíl 3 600 000 ms. | Anonymita posunuté časové řady. |
| ICR 10→12, source `api_profile`. | Historie uloží starou i novou hodnotu. | Znalost ICR před začátkem dostupné historie. |
| Admin endpoint odpoví 500. | Nerovnosti proti 401/403 samy nepadnou. | Správný obsah endpointu. |
| B zná ID ready balíčku A. | Vybrané cizí operace mají 404. | Pozitivní download A a předání příjemci. |

V pracovním ověření tohoto bloku je 34 takto označených očekávání. Jsou výkladem kontrol, nikoli náhradou jejich vykonání. Výsledky z historických commit message zůstávají historickými tvrzeními těchto záznamů. Aktuální dokumentační běh žádné nové zelené pytest výsledky nevytvořil.

## Platnost popisu

Tato kapitola zahrnuje statickou aktualizaci pěti změněných či nových testových zdrojů ověřených 26. října 2026; zbývajících sedm přijatých zdrojů se shodným SHA zůstává beze změny. Nová kolekce ani aplikační import se nespouštěly. [Přehled vydání](../zmeny/vydani.md) samostatně rozlišuje zdrojový stav, sestavení, nasazení a instalaci; žádný z těchto kroků sám nepotvrzuje provedení aktuálních testů.