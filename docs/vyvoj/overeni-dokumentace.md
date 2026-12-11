# Rozsah doloženého ověření dokumentace

[Vývojářská příručka](README.md) · [Způsob testování](testovani.md) · [Platnost vydání](../zmeny/vydani.md)

Tato stránka zpřístupňuje souhrny důkazů, na které odkazují jednotlivé kapitoly. Zkoušky používají původní vybrané části implementace a syntetická data; u každého balíku je uvedeno, které okolní služby byly nahrazeny. Úspěšný izolovaný výsledek nepředstavuje telefonní, provozní ani klinické převzetí systému.

Nejde o úplný seznam všech kontrol dokumentace. Jsou zde balíky, k nimž příručky potřebují samostatný přenositelný odkaz. Původní strojové výsledky, přesné otisky zdrojů, extrakce funkcí, historie a neúspěšné pokusy zůstávají v interní pracovní evidenci; do tohoto souhrnu se nepřenáší její soubory ani skutečné konfigurační hodnoty. Odkaz na rozsah kontroly OpenAPI či SQL není odkazem na celý surový export.

Počty níže označují ověřovací assertions daného kanonického běhu, ne počet lidí, klinických případů nebo nezávislých testovacích prostředí. Několik kapitol může odkazovat na tentýž běh; tím se jeho počet nezvyšuje. Novější opakování se rovněž nesčítá se svým předchozím pokusem.


<a id="overeni-cgm-hub-rucni"></a>

## Hub CGM a ruční měření

**Výsledek: 18/18 kontrol.** Datum a zdrojový snímek jsou uchovány u původního běhu.



Původní načítání a ukládání, časové výrazy a barevný helper byly vykonány s náhradami stavu, pickerů, DAO, UUID, lokalizace a služeb. Zápis je záznam argumentů v paměti. Celý widget, SQLite, síť, autentizace ani telefon nebyly spuštěny.



<a id="overeni-laboratore"></a>

## Laboratoř na serveru

**Výsledek: 89/89 kontrol.** Běh evidován 2026-10-09.



Původní schémata, katalog, handlery a oba ORM modely pracovaly se smyšlenými uživateli v RAM SQLite se zapnutými cizími klíči. Ověřena je validace, vlastnictví, pořadí, limity, opakování a částečné chyby. Auth, souhlas, audit, IP a souborové úložiště byly nahrazené; HTTP vynucení, PostgreSQL a klinická vhodnost nebyly ověřeny.



<a id="overeni-laboratore-dart"></a>

## Laboratoř v mobilu

**Výsledek: 63/63 kontrol.** Běh evidován 2026-10-09.



Původní klient a repository používaly náhradní Dio a multipart. Vybraná těla formuláře, pomocné výpočty a původní porovnání mezí běžely s řízenými controllery a stavem. Není to skutečný upload, Flutter widget, picker, sdílení ani telefonní průchod.



<a id="overeni-mereni-dao"></a>

## Místní ukládání měření

**Výsledek: 188/188 kontrol.** Datum a zdrojový snímek jsou uchovány u původního běhu.



Celé původní DAO, tři tabulky a navazující generované mapování vykonaly skutečné dotazy Drift 2.31.0 / SQLite 3.45.3 v paměti. Data byla syntetická. Změna řádku mezi snímkem a potvrzením napodobila konflikt; skutečný síťový souběh se nezkoušel. Časové zacházení bylo také porovnáno s historií zdroje. Původní otevření aplikační databáze, šifrování, migrace, telefon a HTTP nebyly spuštěny.



<a id="overeni-o146-prevzate-mereni"></a>

## Zpoždění kotvy modelu A

Převzaté měření; vlastní zkouška neprovedena.



Jde o převzatý zápis majitele ze 15. října 2026, nikoli vlastní test. Obsahuje agregované výsledky za 27. září až 15. října: 5062 řádků predikcí s kotvou dexcom_share, medián zpoždění 2,5 minuty, p 90 4,5 minuty, p 99 5,1 minuty a maximum 37 minut. Nejde o počet unikátních měření nebo účastníků. Dokumentátor nemá nový vlastní SQL běh ani raw výstup. Podíl času 2,5/30 nevyjadřuje změřenou chybu MAE a tento záznam není přejímkou modelu.



<a id="overeni-potraviny-hledani-server"></a>

## Vyhledávání potravin na serveru

**Výsledek: 143/143 kontrol.** Běh evidován 2026-10-15.



Původní AST vyhledávací služby a skutečný ORM model byly spojeny s řízenými odpověďmi databáze, HTTP, nastavení a hodin. SQLAlchemy dotazy byly zkompilované; jejich filtrace, pořadí, kolace, unikátní omezení, commit a rollback nebyly vykonány na PostgreSQL. Použil se umělý seznam synonym a syntetický klíč, nikoli skutečný katalog nebo externí účet.



<a id="overeni-potraviny-nenalezeno"></a>

## Evidence nenalezených potravin

**Výsledek: 112/112 kontrol.** Běh evidován 2026-10-15.



Původní metriky a FastAPI handler pracují ve zkoušce s novými syntetickými soubory uvnitř dokumentace. Ověřeno je počítání, filtrování, interval, obnova, limity a chybové větve; výměna souboru proběhla skutečně, její selhání bylo řízené. OpenAPI vzniklo izolovaným exportem této operace. Nešlo o provozní soubory, více procesů, výpadek při fsync, zálohu celého systému ani prohlížeč dohledu.



<a id="overeni-potraviny-router-zbytek"></a>

## Hledání, detail a seed potravin v API

**Výsledek: 37/37 kontrol.** Běh evidován 2026-10-15.



Původní routery a dekorátory prošly validací skutečného FastAPI v procesu. Služby, SQL výsledky, auth dependency a importer měly výslovné náhrady. Export OpenAPI patří těmto třem trasám. Prokázáno je zapojení dependency, nikoli vnitřní implementace role správce; nebyl importován skutečný dataset ani spuštěna živá služba. Globální middleware celé aplikace nebyl načten.



<a id="overeni-priority-zdroju"></a>

## Priority CGM a wearable zdrojů

**Výsledek: 122/122 kontrol.** Datum a zdrojový snímek jsou uchovány u původního běhu.



Vykonán byl původní výběr zdroje, formátování, synchronizace čekající změny a pravidla dostupnosti s náhradami prostředí. Počet zahrnuje také preference a vybrané UI metody; neznamená 122 klinických scénářů. Neproběhlo získání skutečných měření, doručení oznámení, SQL, síť, Android ani odborné převzetí.



<a id="overeni-profil-dart"></a>

## Klient, repository a stav profilu

**Výsledek: 43/43 kontrol.** Běh evidován 2026-10-09.



Celé původní definice klienta, repository, stavu a Cubitu pracovaly s řízenými odpověďmi Dio a jednoduchým nosičem stavu. Ověřen je i rozpracovaný požadavek na uložení. Nejsou tím prověřeny vnitřnosti Flutter Bloc, formulář, skutečné HTTP, lokální úložiště ani souběh různých účtů.



<a id="overeni-profil-formular"></a>

## Formulář profilu

**Výsledek: 58/58 kontrol.** Běh evidován 2026-10-09.



Původní naplnění formuláře, historie, formátování, save, insert, dispose a šest validátorů byly vykonány v izolaci. Flutter controllery, stav, Cubit, DAO, připomínky a synchronizace mají náhrady. Žádný skutečný picker, grafický strom, telefon, DB nebo klinické posouzení se nepoužilo.



<a id="overeni-profil-mereni"></a>

## Profil, historie měření a tlak na serveru

**Výsledek: 115/115 kontrol.** Běh evidován 2026-10-09.



Celé tři routery, původní schémata a ORM pracovaly v RAM SQLite s vymyšlenými účty a cizími klíči. SQLite nosič nahradil JSONB a tři boolean defaulty; PostgreSQL triggery se nezkoušely. Registrace 204 byla přizpůsobena instalovanému FastAPI, HTTP chování se netestovalo. Handler termínu kontroly nebyl vykonán kvůli ztrátě pásma v SQLite, jeho aware schéma ano. Autorizace, souhlasy, telefon a klinická vhodnost nejsou výsledkem těchto testů.



<a id="overeni-skener-potravin"></a>

## Mobilní skener potravin

**Výsledek: 96/96 kontrol.** Běh evidován 2026-10-15.



Původní helpery čárového kódu, klasifikace odpovědi a vybrané metody skeneru pracovaly s paměťovými nosiči. Pořadí rozpracovaných odpovědí bylo řízené; nešlo o měření fyzického času. Kamera, rozpoznávání obrazu, systémové oprávnění, skutečný Flutter lifecycle, HTTP, DAO ani záznam jídla nebyly spuštěny.



<a id="overeni-tlak-mobil"></a>

## Mobilní formulář tlaku

**Výsledek: 54/54 kontrol.** Běh evidován 2026-10-09.



Původní konstanty, validátor, klasifikátor, přiřazení barvy a názvu, save a dispose byly vykonány s nosiči UI, DAO a synchronizace. Překlady byly symbolické a barvy datové; skutečné vykreslení, kontrast, SQL, telefon ani klinická vhodnost kategorií nebyly ověřeny.



<a id="overeni-trendy-mobil"></a>

## Trendy HbA 1 c a váhy

**Výsledek: 36/36 kontrol.** Běh evidován 2026-10-09.



Původní načítání, callback ukládání a aritmetická část grafu byly vykonány nad syntetickými hodnotami. Ověření zahrnuje jediný bod, meze os, ztrátu subdenního rozlišení, značky při 24/25 bodech a prázdný vstup. Opakované vyvolání callbacku napodobuje dvojitou akci, nikoli přesný fyzický dvojdotyk. Celý Flutter graf, SQL, picker a telefon nebyly spuštěny.



<a id="overeni-u7-1b-sken"></a>

## Serverová cesta čárového kódu

**Výsledek: 32/32 kontrol.** Běh evidován 2026-10-15.



Původní router a společný HTTPException handler byly vykonány přes skutečné FastAPI v paměťovém ASGI transportu. Ověřují se status, chybové tělo, retry_after_s, absence Retry-After, předání kódu a pořadí metrik. Vyhledávání a metriky byly řízené; celý middleware, autentizace, limiter, síť, účet a DB nejsou pokryté. OpenAPI export se vztahuje k izolované trase.



<a id="overeni-uloziste-souboru"></a>

## Dokumentové úložiště

**Výsledek: 46/46 kontrol.** Běh evidován 2026-10-09.



Původní storage, magic kontrola a cesta field_crypto použily skutečný Pillow a Fernet s novým syntetickým klíčem. Čtení, zápisy a mazání se týkaly jen umělých souborů v dokumentaci. Dvě chybové větve měly náhradní dekodér nebo šifrovač. Nešlo o pacientské soubory, skutečnou konfiguraci, Linux filesystem, DB ani produkční zálohu a obnovu.



<a id="overeni-zdroje-klient"></a>

## Model a klient zdrojů

**Výsledek: 71/71 kontrol.** Datum a zdrojový snímek jsou uchovány u původního běhu.



Původní model, API klient a související pomocné chování pracovaly s řízenými odpověďmi Dio a náhradními preferences. Celá obrazovka rozcestníku byla popsána staticky, nikoli vykreslena tímto během. Skutečný účet, síť, Flutter widgety a telefon nebyly použity.



<a id="overeni-zdroje-upozorneni"></a>

## Tichá upozornění zdrojů

**Výsledek: 66/66 kontrol.** Datum a zdrojový snímek jsou uchovány u původního běhu.



Původní pravidla a koordinace byly vykonány s náhradní sítí, preferences, pluginem, historií a lokalizací. Kontroly pokrývají časové meze, limit, již viděnou epizodu, selhání jednotlivých kroků a následný stav. Historický diff sloužil k určení platnosti pravidel, nikoli jako další test. Žádné oznámení neodešlo; OS oprávnění, plánování a telefon zůstávají neověřené.



<a id="overeni-zmeny-u4"></a>

## Texty, datumy a katalog po U 4

**Výsledek: 58/58 kontrol.** Běh evidován 2026-10-11.



Původní vybrané metody a celé katalogové a statistické moduly byly vykonány se syntetickými vstupy v paměti. ARB nosič dosazoval skutečné jednoduché šablony, ale nespouštěl generovaný Flutter lokalizační runtime. Dio chyba byla datový objekt. Úplné UI, import, síť, AI, úložiště, telefon a klinická použitelnost nebyly ověřeny.

<a id="overeni-bolus-pomocne"></a>

## Pomocné výpočty bolusové služby

**Výsledek: 131/131 kontrol, 18. října 2026.** Původních 18 vrchních definic a vnořená dekorátorová obálka, skutečný ContextVar, původní Translator a literály katalogů cs/en. Vstupy byly syntetické. Ověřeny převody porcí a historie, ostré a zaokrouhlené meze CGM, autorita IOB, korekční složky, změnové události, skrytí mezivýsledků v textu i obnovení kontextu po výjimce a uzavření korutiny.

Celé suggest_dose, korekce_dose a confirm_suggestion tímto balíkem vykonány nebyly. Vybrané návaznosti jsou doložené čtením zdroje. Bez sítě, databáze, skutečného účtu, telefonního rozhraní nebo klinického posouzení. Přímé zkoušky neplatných vnitřních dat neprokazují jejich průchod validací HTTP. Číselná evidence normalizuje float na 10 desetinných míst pouze pro porovnání. [Výklad a nález trendové brány](../technika/bolus-pomocne.md).

<a id="overeni-bolus-omezeni-iob"></a>

## Bolus: omezení, IOB, výzva a B+ nanečisto

**Výsledek: 110/110 kontrol, 18. října 2026.** Nově vyloženo 13 definic; původní matematika IOB, atribuce historie, překladač a dříve popsané ISF helpery byly znovu použity. Původní SQL a tři ORM modely byly vykonány v RAM SQLite. JSONB má SQLite variantu, change-sequence dvě nosné kolony bez spouštěčů a rodiče cizích klíčů minimální syntetické tabulky. Zachované ORM objekty nesou aware UTC fixture časy; skutečné PostgreSQL časové a souběžné chování nebylo testováno.

Ověřeny pořadí guardů a rounding, G 2 nula, oddělení varování, gramáž výzvy, zápis a chyby před/po commitu, tenantové/časové filtry IOB, podtypy per, podklady a výsledek B+. První běh 108/109 měl chybné očekávání nenulového IOB těsně před koncem DIA, kdy jej výstup zaokrouhlil na 0. Fixture byla posunuta uvnitř delšího okna a první výsledek zachován. Poté přibyla kontrola pořadí zaokrouhlení G 2. Do součtu vstupuje pouze konečných 110 kontrol.

Bez skutečného účtu, serveru, konfigurace, telefonu nebo klinického posouzení. PostgreSQL SQL byl pouze sestaven. Celé suggest/confirm/korekce tímto balíkem vykonány nebyly. [Výklad](../technika/bolus-omezeni-iob.md).

<a id="overeni-bolus-potvrzeni-korekce"></a>

## Korekce, potvrzení, odkrytí a historie

**Výsledek: 86/86 kontrol, 18. října 2026.** Původní služby, sdílená aritmetika a pět ORM modelů v RAM SQLite. Předány syntetické výsledky výběru ISF/TDD, seznam preferovaných zdrojů a nosič párování dávky. Původní přestavovací wrapper byl zvlášť vykonán s chybou v závislosti a potvrdil její zachycení. Násilně vyhozená výjimka z náhradního rebuild volání je samostatná zkouška transakční hranice, nikoli důkaz běžné chyby skutečného wrapperu.

Kontroly zahrnují všechny hlavní stavy korekce, pořadí bran, ruční override, replay a první observed_dose, vlastnictví, TTL, čerstvost, změny dávek/CGM/IOB, G 10 s budoucími dávkami, quality_flag, odkrytí a 20 položkovou historii. První 80/81 mělo chybné očekávání u IOB 0,301 zaokrouhleného službou na 0,30. První běh zachován, doplněny mezní případy a skutečná ochrana přestavby; započten jen konečný výsledek.

Bez skutečného účtu, sítě, telefonu, PostgreSQL zámků nebo klinického převzetí. Původní handler a schéma byly čtené, HTTP middleware se nevykonával. [Výklad a nálezy](../technika/bolus-potvrzeni-korekce.md).

<a id="overeni-bolus-navrh-jidla"></a>

## Celé tělo návrhu dávky k jídlu

**Výsledek: 98/98 kontrol, 18. října 2026.** Původní suggest_dose a čtyři lokální pomocníci, původní matematika a SQL na pěti ORM modelech v RAM SQLite. Závislosti výběru ISF/ICR/TDD a detektoru pozdní odezvy mají explicitní syntetické výsledky; vlastní výběr těchto parametrů se tím znovu neověřuje. JSONB, change-sequence a minimální rodičovské tabulky jsou popsané náhrady databázového prostředí.

Kontroly pokrývají předvolbu při n=1 až 5, způsobilost a deduplikaci historie, fallback clusteru, limit 30 proti souhrnu 35, porce/G 12, všechny hlavní záporné větve, chybějící ICR, nulu a G 2, stale/nejistý IOB, TDD, souhrny, nanečisto výpočty a chyby ukládání. FIND 600 byl rozšířen z helperu na celý průchod; FIND 601 potvrzen také u jídla. FIND 603 odlišuje null v odpovědi od uložené nuly.

Předběžná přerušení nosiče a výsledky 70/72 a 96/98 jsou zachované: chybějící meal_part_u ve fixture, nesprávné předpoklady názvů odpovědi, stable místo zamýšleného rising a chybné názvy guard kódů v očekávání. Opraven byl jen dokumentační nosič, nikoli aplikace; započten je pouze konečný výsledek. Číselná očekávání vycházejí z explicitních syntetických vstupů a aritmetiky.

Bez skutečných účtů, sítě, produkční databáze, PostgreSQL zámků, telefonního průchodu nebo klinického posouzení. [Technický výklad](../technika/bolus-navrh-jidla.md) · [Rozhodovací karta](../medicina/vyber-navrhu-jidla.md).

<a id="overeni-bolus-router"></a>

## Celý router kalkulačky a schémata

**Výsledek:107/107 kontrol,18. října 2026.** Všech 18 původních definic routeru:7 HTTP operací,4 schémata,2 validátory a 5 pomocníků. Skutečné FastAPI/Pydantic a httpx ASGI transport v paměti. Původní require_admin vykonán nad syntetickým current_user, včetně 403 a povolené role. Převody 409/404/200, dependency 503, meze polí/query, předání kontextu, doplňkové chyby a čítače přepočtu ověřeny.

SQL pouze kompilováno nad minimálními sloupci a výsledky dodány nosičem. Dávkovací služby, detekce preference, jazyk, IOB typ/načtení, Na pero/upozornění/nabídka historie a přestavba/hodnocení byly explicitní náhrady. Jejich vnitřní matematiku dokládají jiné balíky; tento ověřuje obálku HTTP a její ochrany. Umělá chyba převodu pen_dose_u_k_ulozeni mimo try dokládá hranici zachycení, nikoli známou provozní závadu.

První pokus přerušil zákaz socketů při vytváření interní Windows self-pipe. Smyčka se nyní inicializuje před audit hookem; všechny vlastní požadavky pak probíhají pouze v paměti, síť a spouštění procesů jsou zakázané. Meziběh 93/93 je zachován, započten jen konečný 107. Žádné skutečné JWT, účet, síťový backend, DB, telefon, provozní backfill ani odborné převzetí. [Výklad](../technika/bolus-router.md).

<a id="overeni-report-cache"></a>

## Šifrovaná cache reportu a agregovaná revize

**Výsledek:72/72 kontrol,18. října 2026.** Původních 18 funkcí report_html, skutečné Fernet šifrování původními field_crypto helpery s novým jednorázovým klíčem v paměti, skutečné soubory a asyncio.to_thread. Všechny souborové operace včetně smazání byly omezeny na syntetickou strukturu uvnitř dokumentace. Původní agregační SQL běželo v RAM SQLite nad explicitními zkušebními tabulkami, nikoli celou produkční ORM sestavou.

Ověřeno rozlišení identity, horizont/import/null časy, výběr tabulek, vkládání/mazání/aktualizace, šifrované čtení a chyby, přesná expirace 900 s, velikostní větve s výslovně zmenšenými zkušebními limity, dočasný soubor při selhání replace, diagnostická mapa, ETag a cílená/celková invalidace smyšlených souborů. FIND 604 dokládá mez agregací při budoucím max(updated_at), nikoli skutečný klinický incident.

První pokus přerušila jen kompilace literal SQL pro quoted_name/NullType v nosiči; parametrizovaný diagnostický výstup chybu obchází bez změny původního vykonávaného SQL. Žádný skutečný report, upload adresář, pacientská data, klíč či konfigurace se nečetly. Tokenový HTTP průchod, renderer, PostgreSQL a klinická validace neprovedeny. [Výklad a meze](../technika/report-cache.md).

Samostatná kontrola porovnala oba reportové zdrojové soubory se zdrojovou revizí doloženého nasazení backendu 1.40.1: jsou shodné. To opravuje starší texty dokumentace o nedoloženém nasazení v 25; není to nové provozní čtení serveru.

<a id="overeni-report-vstupy"></a>

## Přístup, jazyk, datum a assety reportu

**Výsledek: 63/63 kontrol, 18. října 2026.** Původních 14 definic report_html včetně lokálního formatteru. Původní ReportToken ORM a tokenové SQL vykonány v RAM SQLite s výslovnou JSONB variantou; ostatní User/Profile tabulky jsou minimální nosiče. Skutečné české/anglické katalogy, původní resolver jazyka a safe_zoneinfo. Frozen clock, poskytovatel reportového kontextu a AuditService.log jsou výslovné náhrady.

Ověřeno escapování, formát doby, místní den a letní čas, zónový fallback, obě CDN/místní větve, whitelist a typ/hlavičky assetu, hashová kontrola tokenu včetně přesné expirace, odvolání a odmítnutí legacy plaintextu, jazyk profilu, čítač/auditní detail a rollback při chybě, celé minuty a materializace placeholderů. FIND 605 dokládá pouze TypeError naivní expirace před pozdější UTC pojistkou; žádný takový produkční údaj nebyl čten.

První pokus přerušil chybný __name__ dynamického modulu nosiče při vyhodnocení ORM anotace. Opraveno pouze sestavení nosiče; původní definice beze změny. Započítán jediný konečný výsledek 63 kontrol. Asset handler byl volán přímo s umělým JavaScript souborem v dokumentační složce. Žádné skutečné tokeny, účty, pacientská data, konfigurace, auditní logy, PostgreSQL, CDN, grafový JavaScript, kompletní HTTP průchod ani odborné převzetí. [Výklad](../technika/report-vstupy.md).

<a id="overeni-report-priprava"></a>

## Příprava reportu a veřejné odpovědi

**Výsledek: 125/125 Python kontrol a 31/31 JavaScript kontrol, 18. října 2026.** Původních 19 definic report_html: koordinátor dat/AGP/historie/renderu, lookup, cache lock, background retry/scheduler/cleanup, čekací/chybové HTML a všechny tři veřejné tokenové trasy. Skutečné asyncio korutiny, zámky, callbacky, to_thread, původní public_report_timeout a FastAPI/httpx ASGI v paměti. Původní ReportToken a ReportSnapshot ORM/SQL nad RAM SQLite. Není to PostgreSQL ani souběh více transakcí/procesů.

Datové/AGP/ISF výpočty, těžký renderer, disková cache a její revize, CPU slot/status, audit a rate-limit dependencies byly explicitní náhrady. Zkouška ověřila přenos parametrů, filtry/pořadí 12 snapshotů, výjimky, stejný klíč ve dvou korutinách, limity/úklid procesových map, skutečný timeout, opakování busy, všechny hlavní HTTP větve, audit před 304 a PDF instrukce. Doplňuje FIND 08/09. FIND 606 zachycuje rozdílné Accept podmínky, FIND 607 ponechané aliasové mapování tokenů.

31 samostatných kontrol vykonalo přesný původní _PREPARE_JS ve VM s řízeným DOM, fetch, hodinami a timery. Ověřeno ready/failed, ochrana odchozího refereru, 429, jiné chyby včetně 404, prodlevy a přesná hranice šesti minut. Nejde o skutečný prohlížeč nebo grafový JavaScript. Vlastní síťové požadavky byly zakázané, vše používalo syntetický token a data uvnitř přiděleného prostoru. Skutečné proxy, throttling, pacientské účty, konfigurace, telefon, tisk a klinické převzetí neprovedeny. [Průchod a meze](../technika/report-priprava.md).

<a id="overeni-report-popisky"></a>

## Čísla a významové popisky reportu

**Výsledek: 101/101 kontrol, 18. října 2026.** Původních 23 definic pro jazyk čísel, tabulky, laboratorní příznak, souvislosti hyp, dobu trvání/zotavení, přenos ISF a JSON pro script. Skutečný ContextVar, vnořený dekorátor, reset po výjimce a dvě současná vlákna. Původní normalizátor jazyka, dataclasses ISF a konstanty ISF/AUC, pouze smyšlené hodnoty.

FIND 608 je omezen na volitelný des=0 u _cislo_cz; současné přímé AST hovory používají des=1. Meze limitu seznamu 0/záporné jsou sondy kontraktu; současná přímá volání mají 15/20. Číselné zotaveni_min má v pořadí helperu přednost i při rozporném konec_pozorovan=False; test nevytváří tvrzení o takovém skutečném pacientském vstupu. Kontrola nedokládá obecnou validaci upstream dat.

Bez celého medicínského _build_html, výpočtu ISF/AUC/epizod, databáze, skutečných záznamů, konfigurace, sítě a browseru. Historická těla a přímé volající jsou uloženy odděleně v pracovní evidenci; aktuální příručka popisuje současné zotaveni_min a oba příznaky nepozorovaného konce. [Výklad](../technika/report-popisky.md).

<a id="overeni-report-prahy"></a>

## Prahy, historické metriky a JavaScriptová heatmapa reportu

**166/166 Python a 49/49 JavaScript kontrol, 18. října 2026.** Dvacet původních definic včetně vnitřních funkcí snapshot rendereru; skutečné původní Fernet šifrování/dešifrování s novým klíčem v paměti, sdílené konstanty a věkový selector. Kontroly pokrývají přesné hranice, chybějící data, metodiku, osobní meze, šipky a popisky. Původní JavaScriptové tělo a generátor odstínů byly vykonány v Node VM s náhradním DOM; 16 dvojic vstupů porovnáno s Pythonem, navíc přepnutí režimů a mřížka 168 buněk.

První Python běh měl jediné chybné očekávání nominální desetinné hranice 3,95. Nezávislý rozklad binární odchylky opravil očekávání a přidal protilehlou mez 3,85; aplikace beze změny. První běh zůstal uložen a do celkového součtu se nepřičítá.

FIND 609 zachycuje rozdíl >=70 oproti >70 v obecných citovaných tabulkách. FIND 610 je rozpor úvodní věty s barvou CV. NaN/boolean a chybné typy jsou výslovné sondy hranic helperů, nikoli doložené pacientské incidenty. Odborné zdroje byly přezkoumány samostatně; indexované HTML a PDF oddílu 13 se v jednom znaménku liší, což není prohlášeno za uzavřené.

Bez reálných záznamů, účtů, klíčů, konfigurace, databáze, telefonu, prohlížeče či celého _build_html. Citace je explicitní marker a snímky jednoduché syntetické nosiče. Nejde o klinické převzetí. [Pravidla](../medicina/report-prahy.md) · [Historie reportů](../technika/report-snimky.md).

<a id="overeni-report-klinicke-popisky"></a>

## Klinické popisky a věkové podmínky reportu

**85/85 kontrol, 18. října 2026.** Devět původních helperů pro HbA 1 c, tlak, BMI, PPG, spánek, bazál, ISF a AUC. Navíc vykonány vybrané původní výrazy a podmínky volajícího: pediatrické potlačení vět a čar, současná dostupnost HbA 1 c, výpočet BMI v hlavičce a zaokrouhlení před kategorií. Kontext čísel cs/en a původní konstanty ISF, explicitní testovací značka citace.

Syntetických 76,44 kg/175 cm vede k BMI 24,96, zaokrouhlenému 25,0 a dospělému štítku nadváhy; pediatrická větev štítek skryje. Senior čára HbA 1 c 7,5 se vybírá pevně, bez posuzování zdravotního stavu. Kontrola těchto kroků není klinickým schválením jejich vhodnosti.

Žádná skutečná databáze, profil, lékařský výsledek, telefon nebo celý _build_html. Nevykonán nový odhad ISF ani výběr PPG. Primární LX 5-01 až 04 a L 1-18 přezkoumány v přesně vymezených pasážích, odděleně od testů. [Výklad a omezení](../medicina/report-klinicke-popisky.md).

<a id="overeni-report-souvislosti"></a>

## Souběh dávek, korelace a měřítka reboundu

**137/137 kontrol, 18. října 2026.** Vykonáno 12 původních reportových helperů a 3 původní funkce Pearsonova/Fisherova výpočtu. Navíc vybrané původní AST podmínky insightu/pravidla, procentní buňky a vět spánku/kroků. Syntetické počty a páry; skutečné sdílené konstanty a ContextVar čísel. Nezávislý Fisherův oracle: log/exp v Decimal s přesností 45 číslic, absolutní tolerance 1 e-12. Ortogonální řady dávají nezávisle očekávané r=0,60.

Původní brány potvrdily minimum 20 známých dávek a přísný podíl>20 % pro oba běžné textové závěry. Korelační wrapper spánku/kroků nevynucuje 30 párů; s r=0,99 a n=7 může vykreslit směr. Rebound rozlišuje chybějící klíč, chybějící osobní mez, nulový podíl a příznak shody. Hraniční vadné slovníky nedokládají pozorovaný provozní incident.

Bez SQL, skutečných dávek či CGM, párování klinických událostí, celého rendereru, browseru nebo klinického posouzení. Devět historických revizí a 26 přímých volání uložených v pracovní evidenci. Primární zdroje jsou přezkoumány odděleně od numerických kontrol. [Výklad a příklady](../medicina/report-souvislosti.md).

<a id="overeni-report-dostupnost"></a>

## Dostupnost zdrojů a barvy kvality v reportu

**102/102 kontrol, 18. října 2026.** Čtrnáct původních vnořených funkcí vykonáno ve výslovném okolním prostoru; skutečné čisté registry, datové třídy a mapy priorit, nevolané nosiče I/O/modelových jmen. Vybrané původní přiřazení odznaků, smyčka tabulky zdrojů a náhradní výraz sekce Oury. Bez celé funkce _build_html, databáze, skutečných účtů či zařízení.

FIND 611: původní producent vytvořil vynechaný zdroj, zachoval connected=True a počet 10; původní registry vrátily důvod vynechání. Reportový fragment současně vykreslil správný nadpis a nepřesný dovětek o nepoužívání. Samostatný syntetický HTML fragment je uložen v pracovní evidenci; není skutečnou pacientskou zprávou. Barevné hranice 50/80, tečka při 5, poznámky pod 3/5 a zachování nedostupnosti ověřeny odděleně od klinické interpretace. [Výklad](../technika/report-dostupnost.md).

<a id="overeni-report-semafory"></a>

## Semafory částí dne a malá mapa

**100/100 kontrol, 18. října 2026.** Dvacet původních definic, skutečné glucose_stats váhy, denní okna a kontext časového pásma; vybraná původní přiřazení legendy. Číselná očekávání z oddělené tabulky podmínek a geometrie syntetických časových bodů. Explicitní nosič překladu dnů a citací. Bez SQL, celého rendereru, detekce epizod, plných producentů rizikových bloků, telefonu a klinického ověření.

FIND 612: původní producent vytvořil ze tří bodů 14 mmol/L při osobní mezi 8 podíl 0 % pod 3,9 a 100 % nad 8. Původní agregace i barva přesto zvolily zelenou a skutečná legenda V cíli zůstala. Uložena syntetická HTML reprodukce; nejde o pacientskou zprávu. Osm historických revizí a 40 přímých volání doplňuje omezený běhový důkaz. [Karta a interpretace](../medicina/report-semafory.md).

<a id="overeni-report-grafy"></a>

## Grafy a číselné popisky reportu

**109/109 Python + 10/10 prohlížečových kontrol, 18. října 2026.** Dvacet původních pomocníků rendereru a dvě exportní funkce AGP, skutečné váhy a vážené percentily; celá původní větev miniatury včetně brány dní, legendy a SVG, vybrané zdravotní karty a souřadnice bodového grafu. Pouze syntetická data, bez SQL, celého rendereru, účtů nebo telefonu.

FIND 613: explicitně chybějící slot 12:00 se v SVG překlene spojením 11:30→12:30. FIND 614: číselný Medián 7,1 je průměr slotových mediánů 4 a 13, jejich skutečný medián je 4. Oba jevy potvrdil původní producent, původní celý miniSVG blok a Chrome; snímky desktop/mobil byly vizuálně přečteny. Šest historických revizí / 81 přímých volání. První běh 107/108 zachován: chybný předpoklad testu o odfiltrování řádků oknem byl opraven podle oddělené geometrie obou polovin vah, nikoli změnou aplikace. [Výklad a meze](../technika/report-grafy.md).

<a id="overeni-report-tabulky-prihod"></a>

## Tabulky příhod v reportu

**80/80 kontrol, 18. října 2026.** Dvanáct původních vnořených funkcí, skutečné současné mapy včetně přepsání historických barev, sdílené escapování a formátování délky. Přesné části volajícího ověřily zachování pořadí vybraného konce seznamu TAR příhod, posledních pět dávek a rozbalený zbytek, posledních dvacet TAR epizod a neznámý versus známý prázdný osobní doplněk. Sedm historických revizí a 26 přímých volání. Vstupy byly výhradně připravené syntetické příhody; nešlo o vykonání detektoru epizod, klasifikátoru souvislostí, odhadu IOB, SQL nebo celého reportu. Nový nález aplikace nebyl z tohoto rozsahu odvozen. [Výklad](../technika/report-tabulky-prihod.md).

<a id="overeni-report-souhrnne-panely"></a>

## Souhrnné panely a pořadí reportu

**87/87 kontrol, 18. října 2026.** Dvanáct pojmenovaných helperů, deset původních řadicích callbacků a přesné části volajícího: dostupnost a výběr Wellness, souhrny jídel, MIDI, BVI, úvodní zjištění a body k diskusi. BVI porovnáno s nezávislým desetinným výpočtem výběrového rozptylu. Osm historických revizí, 31 přímých volání a deset současných kontextů callbacků; stará pořadová čísla anonymních funkcí se nepovažují za stabilní identitu mezi revizemi.

První úplný běh 86/87 je zachován: kontrola pořadí hledala písmeno neznámého klíče z uvnitř popisku nízká; pozorování bylo opraveno na celé oddělené položky, očekávané pořadí ani kód aplikace se nezměnily. Ještě před ním chyběl v nosiči původní modulový slovník sacharidů; opraven pouze výběr závislostí nástroje. Žádný test z obou mezikroků se nepřičítá navíc. [Výklad a meze](../technika/report-souhrnne-panely.md).

<a id="overeni-report-renderer"></a>

## Celý renderer a ovládání hotové zprávy

**298/298 integračních a 199/199 prohlížečových kontrol, 18. října 2026.** Původní _build_html s původními čistými integračními asercemi, třemi cílovými rozsahy a dvěma jazyky; navíc původní producent AGP, běžné HTML i for_pdf. Ve Chrome otevřeno 14 syntetickýchstránek, přepnut souhrn a hodinová mapa, pozorován tiskový stav a návrat. Dvě přeskočené varianty nejsou úspěšné kontroly. Zachycení 3309 řádkůPythonu není pokrytí všech větví.

Předchozí úplný běh 288/300 zachován. Chyběly dva čisté testové pozorovatele, dvě explicitní přeskočení byla nejprve nesprávně počítána jako selhání a čtyři kontroly chybně očekávaly escapování připraveného patient_name. Opraven byl kontrolní nástroj podle skutečného kontraktu, nikoliv aplikace; konečný test výslovně dokládá přímé vložení tohoto pole. Před tím opraveno také předání požadovaného období původnímu AGP helperu. Opakované a konstrukční běhy se nepřičítají.

Zdrojová kopie odpovídá doloženému snímku; nové U 12 moduly se do ní nepřimíchaly. Zákaz sítě, procesů, databázových přístupů a zápisů mimo dokumentaci byl součástí izolace. Knihovny prohlížeče byly přesné uložené verze. Fyzický tisk, skutečné PDF, telefonní WebView a klinická vhodnost tím ověřeny nejsou. Přesah sedmi úvodních karet při 390 px je evidovaný nález, nikoliv úspěšný test responzivity. [Výklad](../technika/report-vykresleni-a-ovladani.md).

<a id="overeni-u12-bolus-potraviny"></a>

## U 12: nedostupná předloha a výpadek hledání potravin

**181/181 kontrol routeru kalkulačky a 48/48 kontrol hledání,18. října 2026.** Do souhrnného počtu přibylo pouze 75 nových či změněných asercí kalkulačky a 48 hledání;106 opakovaných kontrol kalkulačky zůstává dokladem opětovného ověření bez dalšího přičtení.

Původní router kalkulačky běžel přesASGI s původními schématy, řízeným účtem a výsledky služeb. Ověřeno předání 0 do výpočtu i historie, vlastnickýSQLfiltr, vždyboolmeal_not_found, zachování čísel poskytnutých službou a připojení původních českých/anglických textů. Skutečný numerický výpočet ani uložení návrhu se v tomto běhu neprováděly; jejich zdroje jsou byteově nezměněné proti předchozímu snímku.

Hledání vykonalo původní router i původní OFF/USDA službu nad připravenými HTTP odpověďmi a řádky v paměti: timeout,429,503,404,nečitelnýJSON, místní částečný nález, prázdná odpověď, vlastnílimit, chyba světového doplňku a úspěšnýUSDAfallback. Bez sítě, skutečnéDB, účtu či provozní metriky. Nové databázové testy v repozitáři nebyly v tomto běhu spuštěny. [Kalkulačka](../technika/bolus-router.md) · [Potraviny](../api/potraviny-hledani.md).

<a id="overeni-u12-souhlasy-start"></a>

## U 12: katalog souhlasů při startu

**55/55 izolovaných kontrol, 18. října 2026.** Původní vybrané definice startovní služby, společného porovnávače, upsertu, verze a hashe běžely s původním ORM modelem, syntetickým JSON a paměťovou náhradou session. Dotazy byly sestavené pomocí SQLAlchemy; databáze ani síť se nepoužily. Testy pozorují volání commit/rollback, nikoliv trvalý zápis nebo PostgreSQL izolaci.

Ověřen soulad, prázdná instalace, zachování starých verzí, opakovaný start, různé nesoulady, vyšší aktivní verze, nečitelný vstup, chyba po commitu, časový limit a vnější zrušení. Při chybějící očekávané verzi a existující vyšší aktivní verzi se nižší doplní a teprve druhé porovnání vrátí nesoulad. Tato hranice je evidovaná; aplikace se neměnila.

Umístění nové větve pod migračním zámkem je ověřeno strukturou zdroje. Deset dalších definic main má nezměněné AST; celý startup, oba CLI vstupy, registrace všech modelů, tisk a mapování návratových kódů byly v tomto běhu pouze přečteny. Žádné účty, provozní souhlasy ani právní posouzení. [Provozní výklad](../provoz/souhlasy-pri-startu.md) · [Reference](../reference/backend/souhlasy-start.md).

<a id="overeni-u12-oura"></a>

## U 12: Oura na serveru a při otevření mobilu

**107/107 serverových a 58/58 mobilních kontrol, 18. října 2026.** Původní Python těla plánovače, hlavní synchronizační funkce a nového handleru běžela s pevnými hodinami, minimálními SQL modely v RAM SQLite a výslovnými náhradami tokenového/HTTP prostředí, subhelperů, transakcí, zámku a čekání. Ověřen rychlý/plný výběr, přesné hranice, slot spotřebovaný i při chybě/zámku, partial s nulami, procesní fresh a souběh nucených volání. Sedm dříve popsaných definic má nezměněné AST a zachované starší důkazy.

Původní Dart zahrnul celý koordinátor popředí, model výsledku a dvě metody klienta. Řízené Dio, GetIt, cache, notifier, čas a generace účtu dovolily ověřit brzdu, 404, chyby typu, souběh i návrat starého výsledku bez obnovy odznaků. Přesné klíče invalidace byly pozorované; skutečné Flutter doručení notifieru nebylo spuštěné. Dashboardové volání a posluchače byly přečtené.

Bez cloudu, skutečného tokenu, databáze projektu, PostgreSQL izolace, autentizačních dependency, mobilního buildu či telefonu. Nejde o nový důkaz klinické kvality skóre ani záruku dodání dat za 30 minut. [Výklad a reference](../technika/oura-synchronizace.md).

<a id="overeni-u12-cgm-texty"></a>

## U 12: pruh a oznámení bez telefonního senzoru

**61/61 + 18/18 kontrol, 18. října 2026.** Původní čisté Dart funkce a formátovač oznámení byly vykonány s pevnými časy; hranice 30 minut a budoucích 5 minut včetně. Původní Dashboard detektor běžel v řízeném přijímači s náhradami prefs, registru, nastavení, oprávnění a monitoringu. Uvnitř používá DateTime.now; jeho scénáře jsou daleko od hranic, které samostatně ověřila čistá funkce.

Reprodukováno překrytí platné značky větší nepřípustně budoucí hodnotou a předčasný návrat informačního pruhu před kontrolou oprávnění a starého monitoringu. Deset starších definic má stejné tokeny i metadata; dvě podoby banneru mají přezkoumanou změnu barev. Anotace třídy a callbacku služby byly zkontrolované v AST. Žádné vykreslení, oznámení, alarm nebo AOT/native běh se neprováděl. [Výklad](../technika/cgm-pruh-a-oznameni.md).

<a id="overeni-u12-rucni-davka"></a>
## Ruční dávka a předání z karty

43/43 kontrol původních vybraných Dart těl karty a předvyplnění plus 33/33 původního ukládání, pending helperů a formátování. Závislosti jsou explicitně paměťové; neproběhlo API, SQLite, Flutter, NFC ani skutečný přechod účtů. Srovnáno 148 nezměněných definic karty, tři změněné a jeden přesun callbacku. Celý formulář má 37 významových karet; vizuální a navazující servisní části zůstávají jen zdrojově přezkoumané. [Výklad a reprodukované meze](../technika/rucni-zapis-davky.md). První kontrolní skript měl syntaktickou chybu volání getteru isNaN a následně čtyři nesoulady typů očekávaného 1 proti 1.0; opraven byl pouze dokumentační nosič a očekávání. První záznamy uchovány, do součtu vstupuje jediný konečný výsledek.

<a id="overeni-u12-foods-mobil"></a>
## Mobilní hledání při nedostupném zdroji

25/25 nových kontrol původního parseru a stavové metody; 56 starších karet sladěno, z toho 48 s nezměněnými tokeny/metadaty a osm významově aktualizovaných. Původní sady se nepřičítají podruhé. RAM náhrady API, cache a konektivity; bez Flutter renderu či skutečného hledání. [Výklad částečných výsledků](../technika/hledani-potravin-mobil.md#nedostupný-vnější-zdroj-a-částečné-výsledky).

<a id="overeni-u12-drobne-ui"></a>
## Volby zařízení, texty a písmo U 12

84/84 kontrol původních helperů s explicitními nosiči: záměr zdroje a řádky průvodce ve třech jazycích, škála písma,32 kombinací rad a české dny. 116 starších karet sladěno po tokenovém porovnání;11 nových karet. Hodnoty lokalizace pocházejí z ARB, nejde o test generovaných delegátů nebo Flutter render. Nastavení před reportem, SafeArea, čip času a tlačítko per pouze zdrojově. [Výklad](../technika/pruvodce-a-stavove-texty.md).

<a id="overeni-u12-verze"></a>
## Matice verzí U 12

20/20 nových izolovaných kontrol včetně pěti původních testů U 12. Všech 16 verzových funkcí má proti dříve přezkoumanému zdroji shodný AST; nově ověřeny konstanty, 125 řádků a rozhodnutí podle oznámeného latest. Šest nových testových karet. Bez sestavení, instalace a živého dohledu. [Přesný rozsah](../technika/dohled-verze.md#rozsah-ověření).

<a id="overeni-u12-zkusebna"></a>
## Změny zkušebny U 12

55/55 izolovaných kontrol původních vybraných funkcí a testových assertions, bez zkušebny, sítě, DB, Dockeru či emulátoru.30 nových karet;107 starších zkontrolováno (98 shodných,6 změněných,3 nahrazené aktuální definicí). Dvě chyby neúplných závislostí dokumentačního nosiče opraveny pouze v nosiči, původní zdroje nezměněny.

<a id="overeni-u12-d2"></a>
## Zpřesnění matice D 2

22/22 kontrol aktuálního pracovního snímku:14 změněných/nových původních testů a osm srovnání deklarací.53 starších karet znovu přiřazeno k aktuálnímu zdroji, jedna nová. Pět starších ok výjimek je výslovně zachováno. [Rozsah a význam](../technika/dohled-verze.md#rozsah-změny-d2). Bez telefonu, buildu či nasazení.

<a id="overeni-u12-d1"></a>
## Oznámení po jídle D 1

37/37 izolovaných kontrol původních těl se syntetickými předvolbami, pluginem a historií; 36 nových karet a osm nezměněných funkcí pozadí znovu přiřazeno k otisku. [Rozsah](../technika/oznameni-po-jidle.md#rozsah-ověření) odděluje vykonané části od statického čtení celé NotificationService, PostMealCheckService a testů D 1. Skutečný Android, zvuk, kanály ani síťový průchod nebyly spuštěny.

## Sladění souhrnu API po U 12

17/17 strukturálních kontrol: úplná množina aktuálních deklarovaných cest porovnána s registrem, dva původní dekorátory a signatury zaregistrovány s dependency signaturami. Souhrn 254 metod/246 operací OpenAPI/230 schémat. [Původ a meze](../api/puvod-kontraktu.md); bez normálního importu main, startupu, DB nebo požadavků.

## Úplná ExportPage — 18. října 2026

Celý soubor má 62 významových karet; dvě dosavadní karty jsou převzaté se stejnými ID. Nových 39 izolovaných kontrol vykonalo vybraná původní Dart těla pro období, expiraci, náhled, generování a CSV. Nosič nahrazuje Flutter stav a vnější služby pamětí; pouze u expirace nahrazuje jeden zdroj hodin. Výsledky neprokazují render, živé API, skutečný trezor, soubory, sdílení ani přepnutí účtu.

První výsledek 38/39 byl způsoben nesprávným typem prázdné mapy v náhradě odpovědi. Po opravě tří testových map bez změny očekávání nebo aplikace prošlo 39/39; první doklad je uchován a nezapočítává se jako další sada. [Výklad výsledků](../technika/export-obrazovka.md) odděluje přímé souběžné volání metod od neprovedené telefonní reprodukce.

## Návaznosti exportu — 20. října 2026

Původní repository vydaných odkazů, modely náhledu, helpery nepoužívaných zdrojů a vybrané metody stránky seznamu prošly 50/50 izolovanými kontrolami. Všechny čtyři soubory mají úplnou referenci 68 definic. Síť, trezor, stav Flutteru a messenger jsou RAM náhrady; showDialog nevyvolává builder. U getteru zbývající doby je výslovně vložený čas.

Sada ověřuje mimo jiné ztrátu souběžného úložného zápisu, přepis mapy po neúspěšném čtení, typové hranice parserů, odloženou chybu List.cast, jednoznačnost include/exclude/cancelled a nejistý výsledek odvolání při ztrátě odpovědi. Krátký vložený timeout se skutečně vykonal nad Future. Skutečný telefon, účet, trezor, sdílení nebo odvolání tokenu v API se nepoužily. [Modulový výklad](../technika/vydane-odkazy.md).

## Současný jazyk reportu — 20. října 2026

43/43 cílených kontrol vykonalo původní nové jazykové helpery, resolver a těla tří veřejných handlerů. Použity jsou původní překladové funkce, doslovné katalogy a vybrané odpovědní helpery. Validátor tokenu, profilový dotaz, cache, renderer, audit, úlohy, zóna a timeoutová hranice mají výslovné RAM náhrady. Trvání timeoutu se neměřilo, síť ani plná aplikace se nespouštěly.

Přezkum obnovil návaznost 203 existujících karet report_html a přidal dvě nové. Srovnání AST prokázalo pět změněných starších definic: čtyři v jazykové cestě a jednu pouze v komentáři vendorovaných souborů. Deset dříve popsaných lambd leží v beze změny zachovaném těle _build_html. Celé hlavní tělo tohoto rendereru tím není převzato. Dřívější provedené sady nejsou započtené znovu. [Výklad](../technika/report-vstupy.md).

<a id="overeni-oura-klient-router"></a>
## Oura: celý klient a router, 22. října 2026

Nových 59/59 mobilních a 52/52 serverových kontrol prošlo na první běh. Původní Dart klient a původní AsyncTtlCache běžely s RAM Dio a AccountScope; všech 16 původních AST těl routeru s pevnými UTC hodinami a paměťovými DB/OAuth/sync závislostmi. Zachováno dvanáct starších identit a jejich důkazy. Nových 54 karet doplnilo celý rozsah 66 definic.

Ověřeny typové převody a precedence, nulové/neznámé hodnoty, kalendářní stáří, sdílení cache, změna generace účtu, jednorázový state a jeho TTL, rollback i jednotlivé endpointové větve. TTL cache počítá stáří od zahájení načtení; její přesná devadesátisekundová hrana nebyla znovu čekáním měřena. Neběžely skutečné auth/consent/ASGI dependencies, PostgreSQL, Oura cloud, telefon nebo klinická validace.

Dřívější 107+58 kontrol sběru a popředí se nepřičítá znovu. Tři úzce přečtené primární stránky Oura vysvětlují metriky; nevalidují vlastní heuristiky. [Technický kontext](../technika/oura-pripojeni-a-klient.md) · [Význam hodnot](../medicina/oura-hodnoty-a-stari.md).

<a id="overeni-kratke-zmeny-20261022"></a>
## Identita sestavy, pozdní vzestup a validační texty — 22. října

Celých 49 stávajících karet tří zdrojů má zachovaná ID a starší důkazy. Přesné porovnání celého textu prokázalo jen dvě změny identity sestavy a přezkoumané textové konstanty; všech 13 funkcí validation_messages má shodné AST. Nová sada má **31/31 kontrol: pět porovnání zdroje/deklarací a 26 vykonaných kontrol**. Z vykonaných je 12 kontrol čistého původního Pythonu, šest textových cest pozdní dávky a osm konstant identity v obou debug režimech.

Dosavadní algoritmické kontroly se neopakovaly ani znovu nepřičítaly. Zápis minulého běhu zůstává historickou evidencí s vazbou na prokázaně nezměněné tělo; neznamená vykonání celého dnešního serveru. Nebyl importován main, neproběhl Flutter build, HTTP, telefonní ani klinické převzetí. Vícechybový dovětek validační zprávy stále tyká. [Validace](../api/validacni-chyby.md) · [Model druhého vzestupu](../technika/pozdni-vzestup-mobilni-kontrakt.md) · [Identita](lokalizace-a-verzove-konstanty.md).

<a id="overeni-dohled-konfigurace-cela"></a>
## Celá konfigurace dohledu — 22. října

Všech 17 definic současného config.py včetně sedmi anonymních továren má popis. Devět polí dataclass čte prostředí; deset proměnných zahrnuje i samostatný modulový adresář tajných podkladů. Původní celý AST bez importů prošel 59/59 kontrolami s reálnou dataclass, ale výhradně RAM getenv a Path. Nečetlo se skutečné prostředí ani tajné soubory.

Prověřeny přednosti, účinnost v čase, prázdné vstupy, bool, numerické meze, chybné kódování a provozní popisky. Sedm starších karet zachovalo ID a historii; deset nových doplnilo celý rozsah. Identita historické alerting lambda#1 zůstává u alerting_enabled, které je nyní ve zdroji čtvrtou lambdou. Ostatní továrny mají jména podle vlastněného pole. Scoped inventární override je platný pouze pro ověřený SHA; zbytek Python inventury zůstává beze změny.

Neběželo main, skutečné mounty, HTTP, kontejner, doručení zpráv, čistá instalace ani posouzení soukromí. Původních 64 kontrol relací/konfigurace se nepřičítá znovu. [Úplná nastavení](../instalace/konfigurace-dohledu.md) · [Reference](../reference/dohled/konfigurace.md).

<a id="overeni-dohled-provozni-deklarace"></a>
## Předání a zobrazení deklarací dohledu — 22. října

Přezkoumány změny main.py, base.html a overview.html; všech 99 dosavadních identit a důkazů zachováno. Celé AST main je po odebrání nového klíče provoz shodné se starou přesně doloženou revizí. Původní async context a provoz_context byly vykonané s paměťovým auditem, konfigurací, hodinami a policy; render používá skutečnou Jinja 2 a původní base/overview/macros i filtry poznámek. Syntetická data nemají skutečné pacienty, tokeny ani podklady soukromí.

**30/30 kontrol** zahrnuje předání kontextu, osm kombinací privacy, chybějící/známou/vlastní patičku a escapování popisku. Tři kontroly porovnávají zdroj či AST, ostatní vykonávají vymezené původní cesty. První příprava nosiče skončila před renderem Přehledu na neregistrovaném note_plain; doplněny původní filtry používané aplikací, očekávání beze změny.

Původní početné sady webu a šablon se neopakovaly ani znovu nezapočítaly. Nevznikl HTTP server, neproběhlo přihlášení, skutečná síťová/odborná kontrola, browser JS, vizuální či přístupnostní převzetí. [Přehled](../technika/dohled-prehled-stranka.md) · [Patička](../technika/dohled-sablony.md) · [Konfigurace](../instalace/konfigurace-dohledu.md).

<a id="overeni-dohled-verze-20261022"></a>
## Současná matice dohledu — 22. října

Všech 16 funkcí versions.py má shodné AST proti přesně doložené revizi. Nových 23/23 kontrol ověřuje aktuální konstanty a změněné matice:48 APK/65 backendů/16 widgetů. Nové APK 1.34 jeok,1.33 a 1.32 older_ok; při latest 1.34 potřebují aktualizaci. Cíl stále dodává backendové latest,nikoli samotná konstanta dohledu.

Původní rozsáhlé sady zůstávají samostatnou evidencí a nejsou přičteny znovu. Celý původní modul AST běžel v izolovaném prostoru se standardními závislostmi; žádné zařízení,server,aktualizace,síť nebo klinické algoritmy se nezkoušely. [Současný výklad](../technika/dohled-verze.md).

<a id="overeni-backend-kontakt-nastaveni"></a>
## Kontakt a provozní nastavení backendu — 22. října

Nových **35 serverových a 37 mobilních kontrol** prošlo. Serverový původní Settings měl reálný Pydantic, ale procesové prostředí bylo výslovně prázdné nebo syntetické, dotenv zdroj vypnutý a koncový singleton neproveden. Žádné skutečné prostředí či tajné hodnoty se nečetly. Vybrané původní privacy/contact/URL funkce běžely se syntetickým nastavením; response model kontaktu má skutečně vytvořené izolované schéma.

Přesné porovnání celé konfigurace dokládá jen pět nových polí, main jen nový kontaktní import/registraci a dohledové služby nový helper, tři zdrojové defaulty a dvě změněná těla. Ostatních 93 stávajících karet má zachované identity a předchozí důkazy; původní sady se nepřičítají znovu. Přibylo 22 karet: tři routeru, osm klienta, devět dlaždice a dva konfigurační helpery.

Mobilní sada použila celý původní klient a přesná těla načtení, setState a mailto callbacku s RAM Dio/GetIt/stavem/launcherem. Jde o skutečné vykonání Dart Uri, nikoli otevření pošty. Zbylé widgetové definice mají statickou kontrolu. Neproběhl Flutter render, skutečné HTTP/auth, DB, aplikace backendu, odeslání zprávy nebo odborné převzetí. Exportní router je jako celek nadále ve frontě; zde je ověřen pouze helper veřejné adresy. [Technický tok](../technika/kontakt-a-provozni-nastaveni.md).

<a id="overeni-serverove-texty-20261022"></a>
## Serverové hlášky: registrace, Libre, jídla a výběr zdrojů — 22. října

Přesné porovnání **devíti celých serverových zdrojů** s předchozími skutečně evidovanými otisky prokázalo pouze vyjmenované textové záměny na vykání. Aktualizováno je 113 existujících karet; jejich identity, předchozí rozsah a doklady jsou zachované. Nové karty ani nové číselné či klinické pravidlo nevznikly.

Nová sada má **29/29 kontrol: devět porovnání celého zdroje a 20 vykonaných kontrol**. Vybraná původní těla ověřila obecnou zprávu veřejné a studijní registrace, vypnutou registraci, chybu více lidí v LibreLinkUp, chyby úložiště a obrázku v obou fotografických cestách, modelový validátor identity jídla, obnovu neaktivní kategorie, osobní sacharidový limit, odpověď importu včetně dry_run a text agregace saturace. Schéma jídla běželo s reálným Pydantic. Služby, úložiště a nastavení měly výslovné syntetické náhrady; původní práce s databází a soubory se nespouštěla.

Přípravu nosiče nejprve zastavila chybějící závislost bleach. Nic se neinstalovalo; sanitizace čistého syntetického názvu je zde výslovnou náhradní závislostí a není předmětem této kontroly. První úplný běh měl 27/29: očekávání dvou odpovědí importu opomnělo již existující obálku format, version, summary.total a filled_fields. Doplněno podle původního schématu; očekávané hlášky ani podmínky se neměnily. Neúspěšné přípravy a původní výsledek jsou uložené a nezapočítávají se navíc.

Předchozí algoritmické sady nebyly znovu spuštěny ani přičteny. Tato sada nepotvrzuje skutečnou registraci účtu, ověření tokenu, spojení s Libre, zápis fotografie, SQL transakci, telefon ani klinickou vhodnost. [Autentizace](../reference/backend/autentizace.md) · [Libre](../reference/backend/libre-server.md) · [Katalogové služby](../reference/backend/katalog-sluzby.md) · [Import](../reference/backend/katalog-import.md) · [Schéma události](../reference/backend/udalosti-jidel-format.md) · [Priorita zdrojů](../reference/backend/priorita-wearables.md).

<a id="overeni-mobilni-texty-20261022"></a>
## Mobilní texty synchronizace a korekce — 22. října

Celé dva zdroje byly přesně porovnány s dříve evidovanými otisky; rozdíl obsahuje pouze vymezené texty vykání. Zachováno je 94 starších karet a jejich důkazy. Přibyly čtyři dosud nepopsané definice tří synchronizačních metod včetně mapovacího callbacku; služba má celkem 229 inventarizovaných definic a její úplná reference tím ještě nevznikla.

Nových **18/18 kontrol prošlo napoprvé**: dvě porovnání celého zdroje, deset vykonaných kontrol synchronizačních hlášek, pořadí a selhání RAM historie a šest větví náhradních textů či přednosti serverové zprávy v korekci. Synchronizační metody běžely s paměťovými DAO, historií a logem. Cubit byl znovu sestaven ze čtyř celých původních současných modulů s výslovnými staršími náhradami okolí a pevnými hodinami; spuštěno bylo pouze šest nových cílených případů.

Neproběhlo nové spuštění původní sady 118 kontrol, skutečné odstranění dat, synchronizace, HTTP, Drift, nativní upozornění ani Flutter. Náhrada výpočtu IOB a selektoru CGM dokládá řízení, nikoli jejich matematiku. [Synchronizace](../technika/synchronizace.md) · [Řízení kalkulačky](../technika/kalkulacka-rizeni.md) · [Nové definice](../reference/mobile/sync-hlasky-a-historie.md).

<a id="overeni-nastaveni-kontakt-celek"></a>
## Celé Nastavení po zapojení kontaktu — 22. října

Nová sada má **14/14 statických kontrol**, nikoli vykonání widgetů: celý zdroj obsahuje jen tři přezkoumané změny importů a nahrazení pevného kontaktního ListTile komponentou KontaktTile. Obě celé jednotky byly zpracované skutečným Dart analyzérem bez diagnostiky. Zbývajících 96 neposunutých deklarací má shodné normalizované AST. Dalších devět obsluh má také shodná těla a účel, ale jiná pořadová jména. Byly spárovány podle těla a rodičovské interakce a zachovaly své původní identity. Podmíněná pravidla inventury platí jen pro přesný otisk souboru.

Původní obsluha pevné adresy byla vyřazena do pracovní historie; nesmí se omylem stát kartou dialogu bolusu, který nyní nese stejné pořadové jméno onTap:4. Současná reference má 108 karet, starý odkaz kontaktu vede na aktuální komponentu. Samotný KontaktTile a klient mají již dříve vykonaných 37 kontrol, které se zde neopakovaly ani znovu nepřičítají. Totéž platí pro starší sadu 68 kontrol Nastavení a systémových dialogů. Neproběhl nový Flutter render, otevření pošty, změna nastavení zařízení ani skutečný síťový přenos. [Obrazovka](../technika/nastaveni-obrazovka.md) · [Úplná reference](../reference/mobile/nastaveni-obrazovka.md) · [Kontakt](../uzivatel/kontakt.md).

<a id="overeni-import-vice-bloku"></a>
## Ruční import více bloků a výjimka asistenta — 22. října

Nová sada má **25/25 kontrol: tři porovnání celých Dart AST a 22 vykonaných případů**. Celé rozdíly formátu, odpovědi asistenta a importní stránky odpovídají výslovně popsaným změnám. Zachováno je 141 dosavadních karet a jejich historie; přibylo pouze pocetBlokuKodu.

Původní čisté moduly formátu, chyb, konstant, SSE a odpovědi asistenta běžely se syntetickým textem. Vybraná původní funkce textChybySouboru používala skutečná česká lokalizační těla v jednoduchém obalu. Testy rozlišují běžný a výslovně povolený vstup, bajty, uzavřené/neuzavřené značky, jazykové štítky, velikost a její přednost, nedekódovatelný první blok, verzi a prázdný návrh asistenta.

Přípravu prvního AST porovnání zastavily konce řádků: Windows zápis nosiče přidal CRLF i dovnitř dosud nezměněného vícerádkového promptu. Očekávaný zdroj nyní výslovně zachovává původní LF, původní nosič i rozdíl jsou uložené. Žádné očekávané pravidlo se kvůli výsledku neměnilo. Starší sady nebyly znovu spuštěny ani přičteny. Neproběhl Flutter, čtení schránky, výběr souboru, HTTP, skutečný model, účet ani import do katalogu. [Návod](../uzivatel/import-katalogu.md) · [Rozdělení vstupů](../technika/mobilni-katalog-format.md#vice-bloku-kodu).

<a id="overeni-hledani-omezovac"></a>
## Vlastní omezení hledání potravin — 22. října

Převzaté jsou čtyři celé změněné zdroje: router, klient/model, vyhledávací stránka a projektové testy OFF. Z 85 předchozích karet zůstává 84 současných identit. Předchozí test požadující jen tři klíče byl nahrazen novým testem opačného smluveného chování; jeho shodná lambda pro vynucení omezovače zachovala původní ID pod novým jménem rodiče a pravidlem přesného SHA. Druhou novou kartou je textNedostupnostiHledani.

Serverová sada má **12/12**: dvě porovnání celého Python kódu AST, čtyři vykonaná původní projektová testová těla a šest dalších cílených případů. Testové importy aplikace a nastavování skutečného prostředí se neprovedly. Původní lookup a procesní limiter pracovaly s RAM výsledky SQL a náhradou HTTP; route běžela bez ASGI a skutečných dependency. Mobilní sada má **21/21**: dvě porovnání celých Dart AST a 19 vykonaných případů původního modelu, klienta, vybraných metod stavu a přesných českých getterů. RAM nahrazuje Dio, cache, State a časovač. Dva výsledky, celkem 33 kontrol, jsou započítané právě jednou; jejich menší dílčí výstupy se navíc nepřičítají.

Příprava serveru na Pythonu 3.14 selhala před testy kvůli nekompatibilitě již instalované SQLAlchemy 2.0.28. Použit byl již dostupný Python 3.12.4 a explicitní cesta ke stávajícím čistě Python balíkům SQLAlchemy a httpx; nic se neinstalovalo ani neměnilo. Tato výjimka runtime je zaznamenaná v původu. Původní neúspěšná příprava se nezapočítává.

Kontroly potvrzují dílčí výsledky po USDA, metriku finálního seznamu, vlastní odmítnutí bez skutečného HTTP, parser důvodu, výběr hlášky, reset i předání důvodu. Zachovávají se prokázané nedostatky souběhu a krátkého dotazu. UI stavové větve jsou porovnané, nikoli vykreslené ve Flutteru. Neproběhl skutečný externí dotaz, DB, úplný pytest projektu, telefon, vytvoření jídla či klinické převzetí. [API](../api/potraviny-hledani.md) · [Mobilní průchod](../technika/hledani-potravin-mobil.md) · [Návod](../uzivatel/hledani-potravin.md).

<a id="overeni-hba1c-iob-souhrny"></a>
## Nejnovější HbA 1 c a neutrální IOB — 22. října

Nových **39/39 kontrol** tvoří dvě porovnání celých Dart AST a 37 vykonaných případů. Celá změna LabsPage odpovídá novému profilu/souhrnu; DashboardPage se liší jen větví barvy IOB a komentářem. Zachováno je 97 dřívějších karet a jejich historie. Přibylo 16 definic: deset celého souhrnného modulu HbA 1 c, profilový loader a pět karty IOB. Samotný rozsáhlý DashboardPage má 239 definic a tímto balíkem není celý významově dokončený.

Původní výběr a formát HbA 1 c zkouší dvě evidence, shody dne, přesné časové shody uvnitř laboratoře, UTC → místní den, nulovou hodnotu, neznámou jednotku a absenci. Původní build souhrnu vykonal syntetické záznamové widgety včetně neznámého profilu. Tři původní načítací metody mají RAM repository, DAO, getIt a State. Getter IOB má deset vstupů na hranicích i mimo běžný rozsah se symbolicky odlišenými tokeny DT.

První příprava nosiče se zastavila ještě před AST a testy, protože banner je v obou záložkách. Očekávané vložení bylo podle celého zdrojového rozdílu zpřesněno pouze na _buildValuesTab; žádné aplikační očekávání se neměnilo. Starší sady 63 kontrol ani jiné IOB kontroly se neopakovaly. Menší runtime výsledek se nezapočítává vedle výsledku 39 znovu. Nebyl použit skutečný DAO, HTTP, soubor, účet, Flutter render, barevné měření ani klinická revize. [Souhrn HbA 1 c](../technika/hba1c-souhrn.md) · [IOB karta](../reference/mobile/iob-prehled-karta.md).

<a id="overeni-bolus-texty-20261023"></a>
## Bolus: vysvětlení nepředaných sacharidů a validační hlášky — 23. října

Převzato **76 dosavadních karet a jedna nová**, tedy všech 59 současných definic bolusové služby a všech 18 definic routeru. Staré identity a doklady zůstaly zachované. Porovnání celého routeru prokázalo jen šest textových náhrad. AST celé služby je shodný s dříve doloženým zdrojem po odebrání jediného nového helperu a dvou volání výběru klíče. Nejde o změnu numerického algoritmu ani automatické doplnění sacharidů.

Nový výsledek má **50/50 kontrol: dvě porovnání zdrojů a 48 vykonaných případů**. Zahrnuje dva klíče × 12 variant hodnot, skutečné cs/en překlady, čtyři celé časné G 7 průchody, čtyři provedení pozdějšího vysvětlujícího bloku se zadaným stavem, shodu běžného číselného návrhu, šest validačních chyb Pydantic, obě nápovědy, dependency 503 a dvě platné hrany množství. Pozdější izolovaný blok sám nedokládá dosažitelnost celé větve úplným HTTP požadavkem.

Použit je již existující Python 3.12.14, SQLAlchemy 2.0.28, FastAPI 0.116.2, Pydantic 2.14.0 a httpx 0.27.0. Původní ORM a SQL pracují pouze v RAM SQLite; upstream parametry a detektor mají přiznané syntetické nosiče. Nespouštěla se aplikace, main, config ani skutečná autentizace, databáze, síť, účet, telefon či klinická kontrola. Starší širší bolusové sady nebyly znovu vykonány ani započítány.

Dvě neúspěšné přípravy jsou uložené: první četla chybně pojmenovaný klíč nosiče iob místo iob_adjustment, druhá odhalila nesprávný __name__ izolovaného modulu pro odložené anotace Pydantic. Opraveny pouze nosiče podle skutečného response a registračního jména; aplikace ani knihovny se neměnily. Započítaný je jednou konečný výsledek. [Technický průchod](../technika/bolus-navrh-jidla.md#chybejici-sacharidy-a-vysvetleni) · [Reference](../reference/backend/bolus-navrh-jidla.md#symbol-68eeff73375c8648) · [Uživatelský význam](../uzivatel/jidlo-a-navrh.md).

<a id="overeni-statistiky-pasma-20261023"></a>
## CGM statistiky: mezilehlá pásma, zaokrouhlení a null — 23. října

Všech 48 existujících karet statistics.py má zachované ID i původní důkazy. AST celého zdroje je shodný s dříve doloženým otiskem po odebrání dvou nových modelových polí a čtyř jejich předání ve dvou návratech. Žádné jiné pravidlo routeru není touto změnou přepsané. Dvě nová pole mají vlastní [výpočetní kartu](../medicina/mezilehla-cgm-pasma.md) a aktualizovaný lidský datový kontrakt; izolovaný JSON Schema modelu je uložené, celé OpenAPI se neexportovalo.

Sada má 33/33 kontrol: jedno celé AST porovnání,30 vykonaných případů a dvě statické kontroly mobilních modelů. Celý původní souhrnný handler a původní matematika ověřily přesné hranice, desetibodovou řadu s pěti osobními mezemi, serializaci null, prázdná data při horním cíli 10/13,9/14, rozdíl před a po zaokrouhlení, časové váhy 10/7,5/12,5 minut, kompatibilní chybějící pole a původní nullable schema. Záměrně dodané profily a řádky nahrazují SQL výběr; arbitráž a reportové pokrytí mají nosiče.

Python 3.12.14, SQLAlchemy 2.0.28, FastAPI 0.116.2 a Pydantic 2.14.0 pocházejí z existujícího prostředí bez instalace. Nebyl importován main/config ani spuštěna aplikace, ASGI, autentizace, síť, skutečná databáze, účet či telefon. Starší rozsáhlejší sady nejsou znovu spuštěné ani přičtené. Klinické převzetí se tím nedokládá.

První dokončený výsledek 32/33 je zachovaný: kontrolní nosič dělil časové váhy 60, přestože původní funkce už vrací minuty. Opraveno jen čtení jednotky nosiče; data, očekávané podíly a aplikace zůstaly stejné. Započítaný je jednou konečný výsledek. FIND-D 3-639 eviduje protichůdný dovětek komentáře „None jen u odpovědi, která pole nezná“; skutečný kód i syntetický průchod vracejí horní null také při tir_high>13,9. Příručka používá doložené chování.


<a id="overeni-export-report-adresa-20261023"></a>
## Reportový odkaz: úplné porovnání změny nadřazeného souboru — 23. října

Jedno statické porovnání AST celého export_report.py prokázalo pouze nový `_verejna_adresa_reportu` a nahrazení dvou řádků přípravy base jeho jediným voláním v generate_report. Ostatní změny jsou komentáře. Helper již má dřívější izolované vykonání v balíku kontaktu a konfigurace; toto vykonání se neopakovalo ani znovu nezapočítává. Samotný generate_report nebyl tímto balíkem nově spuštěn.

Všech 15 dosavadních karet má aktuální otisk se zachováním historie. **249 z 264 definic export_report dosud nemá vlastní dokončený významový výklad**; potvrzení celého rozdílu tuto mezeru nezakrývá. Tato kontrola nevytvořila token, skutečný report, URL požadavek, SQL transakci, PDF ani nové nasazení. Pole pdf_url nadále odkazuje na HTML návod k tisku; změna komentáře není implementací serverového souboru PDF. [Konfigurace kontaktu a adres](../reference/backend/kontakt-a-adresy.md) · [Report pro uživatele](../uzivatel/report-a-sdileni.md).

<a id="overeni-karta-male-kroky-20261023"></a>
## Karta dávky: malé kroky rozpisu a rámeček — 23. října

Všech 157 současných definic MealInsightCard má zachované identity a historii. Celý normalizovaný Dart AST odpovídá předchozímu přesnému otisku po osmi výslovných změnách mezí a přidání 2 px obrysu. Přidání obrysu nevytvořilo novou obsluhu ani neposunulo identitu callbacků.

Sada 31/31 obsahuje jedno celé AST porovnání a 30 vykonaných kontrol původní `_equationLine`, jejích round 1/addStep a `_formatDelta` se záznamovými widgety. Pro každou ze tří složek ověřila devět hodnot kolem±0,049, malou i nulovou hodnotu a±0,05. Dále společné skrytí malých složek, zachovaný krok pojistky a text neshody s finalDose. Žádná očekávání se neupravovala po běhu; výsledek prošel napoprvé. Starší rozsáhlejší sady karty se neopakovaly ani nezapočítávají podruhé.

Podmínky řádků v rozbaleném builderu a rámeček jsou přečtené, nikoli vykreslené ve Flutteru. V původním builderu zůstává řádek Aktivní inzulín nepodmíněný malostí čísla. Nejde o nový průchod potvrzením, backendem, telefonem, skutečnou tématovou barvou/kontrastem nebo klinické převzetí.

FIND-D 3-640: přesná podmínka je abs>0,049, takže přímý nezaokrouhlený vstup±0,0491 vytvoří v rovnici člen±0.0. Vyvrací obecný příslib komentáře pro libovolný vnitřní double, ale sám nedokládá, že jej server skutečně posílá. Aplikace zůstala beze změny. [Výklad a příklady](../technika/karta-navrhu.md#male-kroky-rozpisu) · [Uživatelská karta](../uzivatel/karta-navrhu.md).

<a id="overeni-alarmy-texty-opakovani-20261023"></a>
## Alarmová cesta, opakování nízké glykémie a české texty — 23. října

Sada 66/66 obsahuje deset AST porovnání a 56 vykonaných syntetických případů. Zachováno je 26 dosavadních karet: celý 17 definiční NotificationService a devět dřívějších metod pozadí. Nových 26 karet popisuje všech 17 definic textového katalogu a osm prahových metod s jedním callbackem. BackgroundCgmService má tím 18 ze 132 definic; dalších 114 zůstává mimo hotovou významovou referenci. Není to převzetí celé síťové služby.

Původní Dart vyhodnotil hranice 15 minut a stáří, rovnost prahu, chybějící/duplicitní/budoucí bod, první překročení, trvající low, návrat nad práh, vypnutý low, neopakovaný high, sekvenční dva zdroje, předaný DND kanál/kategorii, běžné a rychlé trendy, rizikovou hodinu, texty/stáří, skutečnou metodu rescue v popředí a selhání pluginu s již uloženým razítkem. Čas byl pevný. Předvolby, plugin, místní historie, DND helper a heartbeat jsou výslovné náhrady; neproběhl Android, zvuk, skutečný senzor, WorkManager, restart, síť, klinická validace ani celý Flutter strom.

Dva scénáře vymezují silné komentářové přísliby: dvě simulované paměti prefs s bariérou po reload mohou obě oznámení předat (FIND-D 3-641). Při budoucím razítku o 16 minut může čistý helper vrátit true, ale následná 90 s deduplikace při stejné hodnotě oznámení potlačí (FIND-D 3-642). Nejde o naměřenou četnost nebo zmeškaný alarm na skutečném zařízení. Příručka neprezentuje reload jako atomický zámek ani helper jako úplnou obnovu při posunu hodin.

První příprava nekompilovala kvůli vynechané public konstantě nosiče; následující kontrolní regex ještě počítal jen s private jmény. Syntetický klíč rizikové hodiny byl před úplným během sladěn na skutečné bg_risky_hours. Aplikace ani knihovny se neměnily. Úspěšných 55 runtime případů je uložený meziběh; po doplnění nejistoty posunu hodin je finálních 56. Započítaný je jednou výsledek 66 včetně statických porovnání, nikoli dílčí výstupy.

[Průchod a reference](../technika/alarmy-prah-a-opakovani.md) · [Uživatelské upozornění](../uzivatel/upozorneni.md). OS pravidlo o oddělení názvu kanálu od jeho uživatelského zvukového nastavení bylo samostatně ověřeno v [Android Developers](https://developer.android.com/develop/ui/compose/notifications/channels); nejde o nový device test.

<a id="overeni-fab-definice-20261023"></a>
## Hlavní rámec a definice akcí pod plus — 23. října

Sada 29/29 obsahuje čtyři porovnání celých Dart AST a 25 vykonaných případů původní factory a vybraných builderů se záznamovými widgety. Samostatně odvozená tabulka všech devíti ID/cílů ověřila zavření před otevřením. Kontroly dále zahrnují skutečné české gettery, stabilní klíče akcí, předaný akcent, logování chybějících definic, prázdné místo přímo v řádku, běžné/1,6 násobné písmo v builderu, oddělenou patičku uživatelem skrytých a čekání uvnitř async Hypo closure.

Zachováno 142 současných dřívějších karet, devět odstraněných inline callbacků převedeno do oddělené historie s funkčními původními kotvami. Přidáno 34 karet:27 MainScaffold,6 factory a 1 predikát chybějící definice. MainScaffold má nyní 31/31, FabAkceSheet 38/38 a factory 6/6; dva dříve dokumentované testové soubory 71+30 definic mají porovnaný aktuální zdroj. Jejich Flutter test runner nebyl znovu spuštěn.

Nový výklad lifecycle/navigace hlavního rámce je source-only. Neprováděl se skutečný časovač, start služby, navigace, pluginy, NFC, RescueDialog, platformní gesta, systémové písmo, čtečka, účet ani klinické převzetí. Záznamové prvky zachycují rozhodnutí původních builderů, nikoli jejich výsledné pixely. Starší 108 případů nabídky se nepočítá podruhé. Skutečný současný projektový test vazeb je v u 15_rizika_drobnosti_2026_10_19_test.dart; staré jméno v komentáři není důkaz chybějící funkce.

Dvě přípravy opravily pouze nosič: regex pro původní typovanou const String routu a explicitní pomocnou závislost setEquals. První úplný 25 případový běh prošel; aplikace ani očekávané cíle se neměnily. [Rámec a závislosti](../technika/hlavni-ramec-a-akce.md) · [Editor](../technika/nabidka-akci.md).


<a id="overeni-dohled-test-starsi-apk-20261023"></a>
## Test kompatibilní starší APK: syntetická fixture — 23. října

Jedno statické porovnání celého AST prokázalo jen nahrazení hledání reálného staršího ok řádku syntetickou verzí 0.9.8 a doplnění jejího monkeypatch záznamu. Všech 37 významových karet zachovalo identitu a původní doklady. Vedle staršího syntetického 0.9.9/older_ok je nyní samostatný 0.9.8/ok. Tato čísla nejsou nově podporované vydané APK.

Původní pytest, conftest, aplikace, hlídač ani skutečná matice za běhu nebyly importovány či vykonány. Nedošlo k poplachu HA, distribuci APK ani provozní změně. Výsledek se počítá jako jedno AST porovnání, nikoli sada úspěšně spuštěných projektových testů. [Reference testu](../reference/testy/poplachy-dohledu.md).


<a id="overeni-provozni-delta-20261023"></a>
## Záloha provozní metriky a potvrzenky zdraví — 23. října

Nových 72 kontrol: záloha 32 (1 porovnání celého shellového kódu a 31 vykonaných podmínek v 7 bězích původního skriptu); kontrola zdraví 40 (1 porovnání tokenů celého zdroje a 39 vykonaných případů/pozorování původních funkcí a přesného oddílu 6 c/7). Nezapočítávají se znovu dřívější 71 zálohových kontrol,48 lokálních kontrol zdraví ani 9 původních testových případů.

Záloha běžela v Git Bash nad syntetickými proudy místo Dockeru. Každé kopírování, přejmenování a mazání adaptéru ověřovalo vyřešený cíl uvnitř svého případu v dokumentaci. Skutečný Bash, gzip, tar a textové nástroje vykonaly původní rozhodování. DIVNE u metriky pokračovalo se 4 ostatními archivy, .done i novou potvrzenkou, bez metriky. DIVNE u modelů/deníku, chyba 125 i s DIVNE, prázdná a neočekávaná sonda skončily chybou bez .done a s původní potvrzenkou. Není to skutečná záloha, obnova, NAS, zkouška linuxových práv ani atomického souběhu.

PowerShell načetl jen definice funkcí a přesný místní oddíl noční sady/certifikátu. Syntetické sekce ověřily 26/27 h,30/31 h, prioritu červené, první řádek se svislítkem, textové zpracování, metadata i přímou expiraci včetně 14 dní. Sběr potvrzenek, SSH, síť, skutečný certifikát, GitHub, cron a konečný procesní exit se nespouštěly. Celé tokenové porovnání doložilo, že mimo dva helpery, dvě sběrné sekce a popsaný oddíl zůstal řídicí kód shodný. V první přípravě nosiče se střetla velikost písmen pomocných proměnných; opravena byla pouze dokumentační příprava a neúplný běh se nepočítá.

Zachováno 37 původních identit a jejich důkazy, přidány 4 karty (2 funkce/2 callbacky). Aktuální původní health-check má 24 vlastních definic. [Záloha](../provoz/aplikacni-zaloha.md) · [kontrola zdraví](../provoz/kontrola-zdravi.md).


<a id="overeni-web-tri-zmeny-20261023"></a>
## Nápady na webu a obal testů/sestavení — 23. října

Nových 25 kontrol:9 nad šablonami/menu a 16 nad web.ps 1. Z toho 16 vykonaných případů/pozorování (2 inicializátory menu,14 případů/pozorování původního switch) a 9 statických porovnání či tvrzení o zdroji. Čtyři z těchto 9 dokládají celé AST/tokeny nebo zachování identity callbacku; ostatní popisují zdrojové vazby. Dřívější 23 událostí menu,13 datových kontrol a původní webové testy se neopakovaly ani znovu nepřičetly.

Astro parser porovnal celé dvě šablony po vyjmutí přesně popsané nové sekce, nahrazené karty a přidaného menu odkazu. Původní datový výraz Obsahu se vykonal v izolovaném VM s oběma stavy podcastu. Ověřené jsou názvy devíti nápadů, kotva/nadpis, text o neexistenci slibu a mailto předmět; ne jejich implementace nebo klinická vhodnost. Bez sestavení, vykreslení Astro, prohlížeče, kontaktování schránky či sítě.

PowerShell porovnal celé tokeny a identitu původního callbacku výpisu staged souborů. Vykonal přesný switch s náhradami npm, Git, S-Pauzou a Konec a s neškodnými package.json pod dokumentací. Ověřil posloupnost hlavní test/build→web 2 test/build→staging, jednotlivé neúspěchy, chybějící zprávu, prázdný staging i zachované odmítnutí zakázaného názvu. Git warning nosič použil Write-Error pod Continue; nešlo o skutečné nativní stderr PS 5.1. Akce build zůstává pouze pro hlavní web. Žádný skutečný npm, Git zápis, proces OneDrive, commit, push či nasazení neproběhly.

Dvanáct původních karet má zachovanou identitu i historii, jedna nová karta popisuje výstup stagingu. Nový dřívější ForEach callback nepřevzal ID původního pozdějšího výpisu. [Návštěvník](../uzivatel/informacni-web.md) · [technický obsah](../technika/web-obsah-podcast-jidlo.md).


<a id="overeni-web2-worker-20261023"></a>
## Samostatný Worker webu 2 — 23. října

29 nových významových karet pokrývá celé čtyři zdrojové moduly.61 nových vykonaných kontrol tvoří 43 původních Node testů zamek/domeny/odber a 18 doplňkových pozorování tokenových hranic, cache, chyb a směrování. Jeden původní test se počítá jednou; jeho vnitřní asserty se nepřičítají zvlášť. Předchozí stejnojmenné testy dosavadního webu nejsou tímto opakováním započtené: zde běží skutečné odlišné importy web 2 a jeho vlastní režimový vstup.

Původní testy a Worker se importovaly přímo. Podpisy používaly nové syntetické RSA klíče v paměti, JWKS a ASSETS byly paměťové odpovědi, Turnstile/Brevo měly injektované fetchFn. Přednačtená pojistka odmítá skutečný global fetch; původní zámkové testy ho nahradily vlastní funkcí povolující jen syntetickou JWKS odpověď. Doplňková sada používá pevný čas a přesně povolený syntetický JWKS. Žádná síť, e-mail, skutečný token či klíč účtu nebyly potřeba.

Ověřeno je odmítnutí chybných podpisů/claims, oba režimy, náhledové zamčení API/robots, vypnutý náhledový odběr, předání live/simulate na náhrady, validace a nejistý výsledek poskytovatele. Doplňkové případy ověřují rovnost tolerance 60 s, překročení o 0,001 s, obnovu cache při 600000 ms, ignorované řetězcové nbf, odmítnuté nečíselné exp, jediné vynucené obnovení kid a cachování aktiv. Existující public Cache-Control se zachoval i v úspěšném syntetickém HTML náhledu; tento podmíněný nález nedokládá skutečnou hlavičku nasazení.

Astro build/render, celá web 2 sada, prohlížeč, Access politika, skutečný Cloudflare runtime, doručení a nasazení se neprováděly. Nález nezměnil aplikaci. [Výklad](../technika/web2-worker.md) · [reference](../reference/web/web2-worker.md).


<a id="overeni-web2-prevzeti-20261023"></a>
## Datové moduly a stránky vydání webu 2, rozšíření důkazů importeru — 23. října

Nových 20 karet pokrývá sedm zdrojů. Jedenáct existujících karet importeru zachovalo identitu i 32 původních RAM kontrol; doplnily se pouze nové doklady. Již známé nálezy 637/638 se znovu nezakládaly.25 vykonaných kontrol tvoří 9 původních testů (5 importer,2 formát vydání,2 formát problémů) a 16 doplňkových pozorování importeru a datových modulů. Pět importovacích testů mělo stejná testová těla podle AST; kopie pouze upřesnila čtecí cesty a před každý rekurzivní úklid ověřila skutečný absolutní cíl uvnitř důkazní složky. Nativní Git pracoval jen v umělých repozitářích pod dokumentací, s oddělenou konfigurací a prázdnými hooks/template; skutečný projekt se neměnil.

Doplňkové případy přímo volaly původní importer na umělém repozitáři a cíli. Prokázaly přijetí HEAD, prázdný výsledek ověřovače při chybějícím/poškozeném/prázdném manifestu, smazání kontrolního souboru vedle syntetického webu podle jeho starého manifestu a neúspěšnou náhradu prázdným tagem až po odstranění původních souborů. Kontrolní mazací cíl byl vyřešen a omezen na přidělenou složku ještě před voláním původní funkce. Žádný cizí či produkční soubor tím nebyl dotčen.

TypeScript datových modulů se zbavil pouze typových anotací pomocí existujícího Node API. V izolovaném VM měly import.meta.glob a JSON import výslovné paměťové nosiče. Ověřené je přepnutí zástupných údajů při přítomnosti obou release souborů, zachované pořadí, neznámá kompatibilita, reakce na neúplný objekt, priorita otevřených problémů, samostatné opravené a chování neznámého stavu. TypeScript typy samy nevalidují importovaná data.

Pět Astro zdrojů prošlo parserem a významovým čtením; jejich šablony nebyly vykreslené. Formátové testy používají zástupné JSON, ne libovolná importovaná data. Nebyla vytvořena skutečná veřejná podmnožina, skutečné vydání či tag aplikace, digitální podpis, odborné schválení, build nebo nasazení. [Technický výklad](../technika/web2-vydani.md).


<a id="overeni-web2-build-20261023"></a>
## Sestavovací vrstva a statická kontrola webu 2 — 23. října

27 nových karet tvoří 26 funkcí/callbacků a jedna hlavní logická jednotka pěti zdrojů. Celkem 43 vykonaných kontrol:26 původních (22 kontrola-dist a 4 bez-inline) a 17 doplňkových. Těla všech 22 kopírovaných testů zůstala shodná podle AST; pouze import a obal rekurzivního úklidu dostaly absolutní cestu a kontrolu vyřešeného cíle pod dokumentací. Čtyři čisté testy přepisu běžely beze změny. TEMP/TMP/TMPDIR zůstaly v důkazní složce.

Doplňkové kontroly vykonaly původní hook na 2 syntetických HTML. Vznikl deduplikovaný JS a společné CSS, následný původní checker vrátil bez chyb a druhý hook zachoval bajty. Sestavovací CLI běželo jako původní ESM s náhradním spawnSync a process, včetně chybových návratů, Windows volby shellu a pořadí dětí. Robots GET mělo odstraněné pouze TypeScript typy a explicitní mode; Astro konfigurace používala recordery třetích integrací a skutečný sitemap filter. Nešlo o jejich reálný build nebo hledací index.

Doplňkový syntetický script src=//third-party.invalid/synthetic.js prošel statickým prefixovým testem. Žádný skript nebyl načten ani vykonán; tato mez kontroly původu není důkaz obejití samostatné CSP Workeru. Nález je veden odděleně a zdroj se neměnil.

Neproběhl skutečný Astro/Starlight/Pagefind build, npx/npm, child proces, skutečný dist, síť, browser či deploy. Čtení mapy cest pro přímé CLI a jeho dvě definice mají pouze zdrojové posouzení; ostatní vykonané části nevydáváme za úplné pokrytí všech větví. [Výklad](../technika/web2-sestaveni.md).


<a id="overeni-web2-navigace-20261023"></a>
## Mapa, průvodce, menu a pojmy webu 2 — 23. října

32 nových karet znamená 28 funkcí/callbacků a 4 logické jednotky jedenácti zdrojů.29 kontrol obsahuje 25 vykonaných případů původních TypeScript modulů a Astro frontmatteru,4 samostatně označená statická tvrzení o šabloně/CSS. Těla vlastních funkcí se nekopírovala do nové implementace; Node odstranil jen typové anotace a frontmatter importní deklarace nahradily explicitní skutečné exporty/aliasy vlastních modulů.

Režim dodal syntetický modul, Astro.props/url měly výslovný objekt a rok patičky pevné hodiny. První příprava opomněla lokální importní aliasy a skončila před zápisem výsledků; opraven byl jen dokumentační nosič. Neúplný běh se nepočítá. Původní mapa se vyhodnotila jako 31 záznamů:4 hotovo,14 navrh,13 pripravuji. To není nezávislé obsahové schválení všech stránek.

Ověřená je přesná versus neznámá cesta, normalizace lišty, drobečky, klasifikace kroků, náhledový/produkční výběr, předchozí/další i syntetická schválená podmnožina. Mutace stavů pro tuto podmnožinu byla jen v RAM, žádný zdroj se nepřepsal. Patička potvrdila filtrování a rok ze sestavení. Pojmy sdílejí objekt s bublinou a neznámé ID vyvolá chybu; slovníček má 15 unikátních ID.

Source-only zůstává skutečné JSX vykreslení menu/průvodce/patičky/drobečků/slovníčku, účinek CSS a přístupnost. Čtyři statická tvrzení označují vazbu aria-describedby, hover/focus pravidla, pevné kotvy shrnutí a zástupný GitHub; nejsou to zkoušky DOM či telefonu. Prázdné veřejné nastavení bylo přečtené, nikoli doplněné. Žádný plný Astro render, Pagefind, prohlížeč, síť či nasazení neproběhly. [Kontext](../technika/web2-navigace.md) · [návod](../uzivatel/web2-pruvodce.md).


<a id="overeni-web2-starlight-20261023"></a>
## Starlight, rámečky a vlastní hledací obsluha — 23. října

20 nových karet zahrnuje 6 funkcí a 14 logických jednotek sedmnácti zdrojů.31 kontrol se skládá z 28 vykonaných případů a 3 statických tvrzení. Původní content loader wrapper používal explicitní základní loader a store, nikoli skutečný Starlight filesystem loader. Vlastní extend schématu běželo se skutečným instalovaným Zod/v 4, ale standardní docsSchema byl recorder; celá standardní kolekce se nevalidovala.

Vykonalo se rozlišení náhled/produkce, propagace základní chyby, vlastní required/enum/array/string pole a jejich konkrétní meze. Arbitrární text kontroly a prázdný ucel prošly svým současným typovým kontraktem. To není důkaz odborného data. Vlastní layout a titulky/rámeček měly původní frontmatter s explicitními Astro props/routes; JSX a komponenty Default/Search se nespouštěly.

Catch-all s původní mapou vrací v současném náhledu[], protože připravované cesty jsou Starlight; syntetická mapa ověřila rootundefined, vnořený parametr a totožnost props. Produkce vždy[]. Celé vlastní hledat.js a tema.js se vykonaly s RAMwindow/constructor/document; potvrdily registraci DOMContentLoaded, předání options, prázdný výsledek bez knihovny a pevné light téma. Skutečný Pagefind index ani dotaz se neprovedly.

Staticky ověřené jsou místní hledací odkazy/noscript, vložení verzového a bezpečnostního rámce a klasifikace 14 zdrojových obsahů (13 prázdnýchkoster/1 navrh). Zdůvodněná skupina koster není výklad chybějícího medicínského obsahu. Žádný skutečný Astro/Starlight build/render, DOM/CSS, zařízení, síť nebo nasazení neproběhly. [Kontext](../technika/web2-starlight.md) · [návod](../uzivatel/web2-navody-a-hledani.md).


<a id="overeni-web2-funkce-20261023"></a>
## Osm oblastí funkcí webu 2 — 23. října

Deset zdrojů má jedenáct funkcí a sedm datových/šablonových jednotek. Prošlo 21 kontrol: 15 vykonaných nad původními TypeScript deklaracemi a vybraným frontmatterem a šest statických tvrzení. Výběr drží přesné názvy a původní objekty; všech šestnáct dlaždic je právě jednou v osmi skupinách. Prázdný výběr vrací [], opakování lokální helper dovolí. Přejmenovaný název a přidaná nezařazená dlaždice selhaly původními pojistkami. Tyto dvě náhrady vstupu existovaly jen v paměti.

Původní frontmatter Dlazdice rozdělil aktuální pole na tři velké a třináct malých. Syntetické hodnoty potvrdily běžnou pravdivost barva, zachování pořadí uvnitř skupin a chybu chybějícího povinného pole. Stránkový frontmatter použil původní najdi a zástupné komponentní tokeny; vlastní JSX callbacky se nevykreslovaly. Staticky byly prověřené kotvy, textové a HTML větve, odkazové mapy, úvod, čtyři pevné vysvětlující sekce a zástupný rámeček bez obrázku.

Nebyly ověřené skutečný Astro build, DOM/CSS, kliknutí, mobil, dostupnost HTTP cíle, předplatné AI, síť, mail či nasazení. Převzetí redakčního textu není potvrzením všech produktových vět, aktuálních obchodních podmínek nebo úplné obnovy dat. [Kontext](../technika/web2-funkce.md) · [postup čtenáře](../uzivatel/web2-prehled-funkci.md).


<a id="overeni-web2-pruvodni-20261023"></a>
## Průvodní stránky a FAQ webu 2 — 23. října

Jedenáct zdrojů má sedm funkcí a osm logických jednotek. Prošlo 20 kontrol: jedenáct vykonaných a devět statických. Původní FAQ obsahuje jedenáct odpovědí, z nich čtyři pro úvod. Otazky bez příznaku ponechají původní pole, příznak vybere čtyři původní objekty v pořadí, prázdné vstupní pole zůstane prázdné. Sekce ověřila odvození nadpisového ID, chybějící/prázdné ID, výchozí příznaky a jejich nevylučování. Tři stránky mají skutečnou mapovou hodnotu navrh; Jak to funguje má čtyři datové karty včetně vnějšího cloudu.

Predikát SCimFunguje byl vyříznut podle původního Astro AST a vykonaný s původními daty a paměťovou rada. Vybral tři nutné, dvě volitelné a žádné pro neznámou hodnotu. Nadřazené mapování/JSX se nespouštělo. Staticky se ověřily native details, textové výrazy, větve Karty, pět rychlých kotev a milníků, odlišení Libre/Dexcom, tři role u jídla, pevné vysvětlivky, význam info/fajfky a zdrojové cíle všech FAQ odkazů.

Nebyl proveden Astro build/render, DOM/CSS, skutečné rozbalení, instalace serveru, sestavení aplikace, upozornění, telefon, síť či nasazení. Návrhový text o veřejném kódu, externích pravidlech, nákladech či zkoušce začátečníkem nebyl převzat jako doložené provozní nebo odborné schválení. [Kontext](../technika/web2-pruvodni.md) · [čtenářský postup](../uzivatel/web2-zacinam-a-faq.md).


<a id="overeni-web2-komunikace-20261023"></a>
## Komunikační a stavové šablony webu 2 — 23. října

Dvanáct celých vlastních šablon bylo čteno a parsováno původním Astro parserem, bez chyb a bez funkčních definic. Každá má vlastní významově popsanou logickou jednotku; nejde o dvanáct nových vykonaných funkcí. Zdroje a relevantní volající mají ověřený SHA proti manifestu. Tento balík nepřidal žádné kanonické aplikační případy.

Zdrojově se rozlišují návrhové bezpečnostní/komunitní/lékařské texty, hotovo metadata soukromí a následných stránek a lokální 404. Soukromí má vlastní webový rozsah a analytickou podmínku PRODUKCE&&ANALYTIKA_TOKEN; aktuální token je prázdný. Hotovo samo nedokládá právní schválení. Potvrzeno/Odhlášeno nečtou query/token a nevolají poskytovatele; přímá návštěva není důkaz operace.404 šablona neurčuje skutečný HTTP status hostingu.

Nevykonal se Astro render/build, DOM/CSS/browser, síť, potvrzení nebo odhlášení adresy, poštovní klient, hostingová 404, právní či klinické posouzení. Pevné výroky se nepřebírají jako obecný datový kontrakt aplikace nebo skutečné zveřejnění repozitáře. [Kontext](../technika/web2-komunikace.md) · [postup čtenáře](../uzivatel/web2-kontakt-a-stavy.md).


<a id="overeni-web2-uvod-20261023"></a>
## Úvod, galerie a klientská obsluha webu 2 — 23. října

Šestnáct zdrojů má 28 funkcí a devět vlastních logických jednotek. Prošlo 24 nových kontrol: 18 vykonaných nad původními deklaracemi/frontmatterem s explicitními process.env, props, import.meta.env/glob v paměti a šest statických tvrzení. Žádné skutečné obrázky nebyly čtené; glob dostal jen syntetické metadatové objekty.

Přesné true/false přepsání formuláře, základní stav, chybějící/prázdný klíč a mezera v klíči doložily současný délkový kontrakt. Režim vyžaduje přesné produkce. Galerie ověřila basename, první příponu v pořadí, absenci a filtrování; pouze jídelní metadata vytvořila 0 obecných/1 jídelní položku. Zdrojová vnější podmínka však vyžaduje obecné. Pro cast=souvislosti navíc aria-labelledby odkazuje na ukazky-h ve vyřazené větvi. Není to skutečně vykreslený incident čtečky nebo veřejného webu.

Tři klientské skripty jsou celé bajtově shodné s přesnými SHA zdrojů v původním vykonaném 54 případovém protokolu. Z něj se navazuje 34 relevantních případů odběru/dialogu/odhalení, bez nového spuštění a započtení. Nová šestá statická kontrola ověřila shodu všech tří souborů; nevydává se za nové vykonání 54 nebo 34 případů. Patnáct dříve popsaných významů bylo znovu posouzeno pro nové volající a doplněno událostmi webu 2.

Celý Astro/JSX render, Image transformace, DOM/CSS, focus/Escape, skutečný prohlížeč, Turnstile/Brevo, e-mail, telefon, fotografie, veřejné URL a nasazení se neprováděly. Historická vývojová čísla ani návrhové veřejné věty nejsou nové provozní nebo klinické důkazy. [Kontext](../technika/web2-uvod.md) · [čtenářský postup](../uzivatel/web2-uvod-a-odber.md).


<a id="overeni-web2-styly-20261023"></a>
## Vlastní styly webu 2 — 23. října

Tři celé vlastní styly a jejich volající byly čtené a parsované PostCSS bez chyby. Úplný seznam 845 pravidel má selektory, deklarace a obalové at-rule, vedle něj media, keyframes a custom properties. Šestnáct významových jednotek je odůvodněných rodinami komponent/kaskády; pravidla mohou mít pozdější přepisy. Nejde o 845 funkcí nebo vykonaných kontrol. Přidáno 0 kanonických aplikačních případů.

Zivy je bajtově shodný s původním kořenovým stylem; customZaklad jej importuje před global, zatímco Starlight config přidává global/starlight. Podmíněné globální pravidlo max 600 px skrývá telefon-popis, přestože ten ve šabloně rozlišuje ilustraci/skutečný snímek. Dřívější reference a příručka byly v místě významu upřesněné bez nového spuštění jejich publisheru. CSS/Markdown fences publisheru a jeden starý Markdown fence byly opravené jen formátově.

Skutečný CSS engine, celý render, prohlížeč, přístupnost, kontrast, zoom, obrázky a telefon nebyly vykonané. Zdrojová nesrovnalost není prohlížečový incident. [Kontext a meze](../technika/web2-styly.md).


<a id="overeni-web2-testy-20261023"></a>
## Testovací helpery a konfigurační případy webu 2 — 23. října

Deset celých původních testovacích zdrojů bylo přečteno a parsováno:164 definic bez parsechyb.23 samostatných helperů/callbacků má jednotlivé významy;141 definic v 83 testovacích případech včetně 58 vnitřních lokálních funkcí tvoří devět výslovných behaviorálních skupin. Všech 141 členů má jednu mapu do skupiny, původní inventář zůstal zachovaný. Součet 32 karet se nevydává za 32 nových runtimefunkcí.

Pět původních nastaveni.test.js případů nově prošlo přímo Node 24.15.0. Pouze četly povolené konfigurace/mapu/content, bez Workeru/build/sítě. TEMP/TMP v dokumentaci, compilecache vypnutá a NODE_OPTIONS odstraněné jen v podprocesu. Výsledek 5 se přidal právě jednou. Úplné zdrojové SHA a TAP jsou uložené.

Předchozí 43 Worker+26 build+9 import/formát=78 případů zůstává jen navázaných, nikoli nově spuštěných nebo přičtených. Současné testsourceSHA odpovídají jejich původním důkazům. Nativní fixture/Git testy dříve používaly zdokumentované omezené kopie s ASTshodnými těly případů, nikoli neomezené originální úklidové/Git helpery. Pro 83 jmen existují konkrétní výsledky, ale nejde o jeden nový společný CI průchod.

Konfigurační regexy a JSONClinefiltr nejsou obecná validace právního schválení, tajných hodnot nebo frontmatteru. Náhrada sítě a RAMJWT nejsou skutečný Access/Brevo/Turnstile. Žádný nový plný build, browser, telefon, skutečné poskytovatelské operace, nasazení či odborné převzetí. [Přehled](testy-web2.md) · [reference a katalog](../reference/web/web2-testy.md).


<a id="overeni-web2-konfigurace-20261023"></a>
## Konfigurace, lock a vlastní CI webu 2 — 23. října

Jedenáct zdrojů má 13 vlastních logických jednotek. Celé konfigurace, dva zástupné JSON a strukturálně lock se 412 záznamy byly přečtené; generovaná data třetích stran mají skupinový důvod. Oba veřejné_headers jsou bajtově shodné. Původní příponový filtr je vynechal, proto se připustily jen 2 přesné veřejné cesty; všech 2157 dřívějších otisků shodných,0 změn/odstranění. Nový manifest má 2159 textů/707929 řádků. Není změna aplikace nebo nový Python/Dartparser.

Předchozí 5 původních configtestů se pouze navazuje, nepřičítá. Nodepožadavek projektu>=22 je doplněný silnějším enginesuloženéhoAstro>=22.12.0, CI má 24. Dva negativní CIkroky akceptují jakýkoli nonzero, bez ověření přesné příčiny. Zástupné verze/data/problémy se nepřebírají jako skutečné vydání. Starší READMEje podpůrný materiál, ne doklad aktuálního mediaobsahu/souhlasu.

Bez nových kanonických aplikačních případů. Neproběhly npmci/audit/build/workflow, Dependabot/PR, síť, změna účetních/tajnýchhodnot, hosting, nasazení nebo odborné převzetí. Hlavičkový soubor není skutečné HTTPměření.


<a id="overeni-web2-zdrojova-uzaverka-20261023"></a>
## Zdrojová uzávěrka reference webu 2 — 23. října

Nový úplný parserový průchod 103 vlastních .astro/.js/.mjs/.ts souborů našel 330 funkčních definic bez parsechyb.189 má jednotlivý význam včetně 23 samostatných testhelperů;141 definic v 83 testovacích případech je výslovně pokrytých devíti zdůvodněnými skupinami. Šest importerových callbacků používá zachované starší událostní identity; nová obecná jména byla připojena přes přesný SHA, jedinečné umístění/signaturu a čtení těla, nikoli přepsáním původních ID. Nezůstala nepřiřazená vlastní funkční definice v tomto vymezeném web 2 scope.

Toto je zdrojové významové pokrytí, ne vykonání 330 funkcí nebo dokončení celé dokumentace GlucoBite. Kódové/šablonové/config/CSSjednotky, testové prostředí a případné runtimeověření mají své přesné meze. Skutečný nový Astroexport, browser, zařízení, poskytovatel, nasazení a klinické převzetí se tím netvrdí. Opakovaná úplná enumerace 2159 textů v 01:01 UTC 23. října nenašla změnu, přidání ani odstranění vůči doplněnému manifestu. QA není další aplikační případ.


<a id="overeni-report-main-20261023"></a>
## Hlavní kompozice lékařského reportu — 23. října

Jedna nová významová karta `_build_html` doplňuje 205 zachovaných Pythonových karet stejného souboru. Celá hlavní Pythonová kompozice, podmínky konečné šablony a návaznost přes run_cpu byly přezkoumané; čtecí projekce zachovává 291 výrazů konečné šablony v AST. Počet výrazů není počet testů. Vlastní vložený grafový JavaScript a producenti exportu mají další samostatný rozsah.

Prošlo **22 nových případů** tří přesných AST úseků původního kódu: 12 variant brány kvality (včetně 10/14 dní, přesných 70/80 % a starého fallbacku), čtyři varianty hranice 50 % pro příznak KPI a šest variant celkového označení včetně přednosti TBR/L 2 před TIR. Jednotlivé interní asserty se nepočítají zvlášť. Vstupy byly syntetické; citace vracely výslovnou značku nosiče a číselná prezentace měla identitní nosič, takže se tyto dvě služby nevydávají za nově otestované.

Původní tělo hlavní funkce je textově i AST shodné s kopií dřívějšího rendererového důkazu. Celý současný modul má také změněné veřejné jazykové větve, proto dřívějších 298 integračních a 199 browser kontrol není nový společný běh a nepřičítá se znovu. Nové případy neimportovaly aplikační main, konfiguraci, DB ani jiné aplikační moduly. Neproběhlo nové celé renderování HTML, prohlížeč, tisk/PDF, telefon, síť nebo nasazení. Žádné klinické převzetí.

Úplná opakovaná enumerace 2 159 povolených textů nezjistila přidaný, odstraněný ani změněný zdroj vůči manifestu; oba HEAD shodné. [Postup a hranice](../technika/report-skladani.md), [dřívější vykreslení](../technika/report-vykresleni-a-ovladani.md).


<a id="overeni-report-grafy-js-20261023"></a>
## Individuální reference grafového JavaScriptu reportu — 23. října

Babel parser zachytil 21 inicializátorů a 92 callbacků v doslovném grafovém JavaScriptu. Každá ze 113 funkcí má samostatnou ručně doplněnou významovou kartu a stabilní název podle cíle/role. Pythonová vložení (57 výskytů) mají v parserovém nosiči výslovné neprůhledné náhrady; číslo 0 v něm není předstíraná hodnota původního prahu. Význam těchto míst se četl také v původní Pythonové kompozici. Všech 206 předchozích Pythonových karet je zachovaných.

Další, 114. jednotkou je původní inline stacking onclick. Čtyři nové případy jej vykonaly v samostatné JavaScriptové VM s minimálním dokumentem/tlačítkem v paměti: skryté→otevřené, otevřené→skryté, prázdný inline display→skryté a chybějící cíl→TypeError. Počet 7 dalších položek je syntetický parametr původního f-string výrazu. Neprovádělo se načítání dat, browserkliknutí nebo odeslání požadavku.

Původní ovládání hodinové mapy a lékařského souhrnu zachovává existující identity a důkazy. Nových 113 grafových funkcí je zdrojově přezkoumaných, nikoli nově celých vykonaných. Nespouštěly se nové Chart.js konfigurace s producenty, prohlížeč, CSS, telefon, tisk/PDF, síť nebo nasazení. Klinické prahy se nově neschvalovaly. Dva zdrojové nesoulady popisu (značky Body Battery a štítek ICR v tooltipu) jsou vedené odděleně bez opravy aplikace. [Kontext](../technika/report-grafy-javascript.md).


<a id="overeni-report-export-cas-20261023"></a>
## Datový čas, číselné popisky a pozorovaná dávka reportu — 23. října

Třináct původních helperů a jeden jejich řadicí callback mají 14 nových významových karet;15 předchozích karet exportního modulu je zachovaných. Prošlo 49 nových samostatných případů přesných ASTtěl: převody časů včetně opakované hodiny, kalendářní intervaly 167/169/336 hodin, normalizace půlnoci, jednotky/znaménka, klíče ponechaného TDDhelperu, neznámá/nulová dávka, jednotlivé zaokrouhlení před počty/průměrem, limit 20 řádků při vyšším celkovém počtu a dva vymezené typové kontrakty.

Překladač byl explicitní JSONnosič klíče a hodnot, hodiny zmrazené jen vpaměti; původní katalogy ani jejich medicínské texty se nově nevykonávaly. Testováno samostatně bez importu celého aplikačního modulu, FastAPI/DB/configsingletonu a bez skutečných zdravotních dat. Dva původní testové soubory sloužily jako přečtené podpůrné zdroje, nikoli nový běh jejich celých modulů. Neověřuje endpointy, cache, souběh a úklid všech kontextů, celéHTML/JS/PDF, telefon, síť nebo nasazení.

V čistopisu životního cyklu byla odstraněna zastaralá kopie tvrzení o nasazení 1.40.1; platnost nyní odkazuje na již aktuální centrální release/jazykovou evidenci. Nejde o nové nasazení ani změnu aplikace. [Výklad](../technika/report-cas-a-podane-davky.md).


<a id="overeni-report-cgm-20261023"></a>
## Reportový CGM výběr, kadence a pokrytí — 23. října

31 nových významových karet zachovává 29 předchozích karet exportního modulu; nyní 60/264 definic. Prošlo 113 nových syntetických případů původních AST těl: dynamické filtry, kvalita, SQL/Python hranice, cadence, segmenty, souběh, náhradní postupy, strop 24 segmentů, časové a řídké pokrytí, duplicity, částečné dny a obě změny letního času. Část původních SQL podmínek byla vykonaná skutečným SQLAlchemy/SQLite výhradně v RAM nad vymyšlenými řádky. Async těla používala výslovný paměťový nosič odpovědi a sekvenční náhradu CPU poskytovatele; nešlo o skutečné DB čtení nebo executor.

Známé meze mají reprodukční příklady: tři nové body krátkého koncového předání chybějí, kvalita vyřazená až po arbitráži může nechat prázdný proud přes dostupný druhý zdroj, chybějící hodiny používají nominální 24 hodinové dny přes skutečně dlouhé DST okno. Prošlé charakterizační případy nepotvrzují žádoucí zachování všech platných dat. Při přípravě dvou DST fixture se opravila délka podpory pravého krajního bodu; první nekanonický výsledek je uchován a do součtů se nepřičítá.

Nebyl importován celý aplikační modul, konfigurace ani DB modely. Podpůrné původní skripty a testy byly čtené v relevantních částech, nikoli nově spuštěné jako celé moduly. Bez skutečných dat, účtů, klíčů, celé aplikace, request souběhu, cache, prohlížeče, PDF, telefonu, sítě, nasazení a klinické revize. Úplná zdrojová enumerace 2159 povolených textů neukázala změnu vůči manifestu. [Výklad](../technika/report-cgm-vyber-a-pokryti.md).


<a id="overeni-report-numerika-bloky-20261023"></a>
## MODD, CONGA a blokoví producenti — 23. října

14 nových definic doplňuje 60 zachovaných exportních karet, nyní 74/264. Prošlo 81 nových syntetických případů původních AST: párování MODD/CONGA včetně nezávislé úplné enumerace partnerů, minimální počet párů, hranice časů, místní bloky, kompatibilní běh, vážené podíly, osobní/standardní TAR, počty epizod nezávislé na barvě a dva kroky věkového vyhodnocení. Časové váhy a denní okna jsou původní implementace; epizodové adaptéry byly výslovné paměťové seznamy. Jejich skutečný celý výpočet tím nově potvrzen není.

První původní volání hypo bloků ponechává výchozí dospělou větev, ale pozdější původní If po získání profilu seniora semafory přehodnotí a příznak doplní. Oba úseky byly vykonané; původní moderní HTML normalizátor konečný záznam zachoval. Počáteční podezření založené jen na prvním volání se vyvrátilo, nález nezaložen a číslo 653 zůstává volné. Předběžných 77 případů před přidáním pozdějšího kroku je uchováno nekanonicky, nepřičítá se.

Nebylo nové spuštění celého builderu, rendereru, původních testových modulů, executor služby, DB, endpointu, souběhu, cache, prohlížeče, telefonu, sítě nebo nasazení. Není nová klinická revize. Úplná enumerace 2 159 povolených zdrojových textů zůstala shodná s manifestem. [Výklad](../technika/report-numerika-a-bloky.md).


<a id="overeni-report-epizody-20261023"></a>
## Převody epizod, zotavení a frekvence reportu — 23. října

11 nových definic zachovává 74 předchozích exportních karet, nyní 85/264. Prošlo 64 nových syntetických případů původních reportových AST těl nad původním celým čistým cgm_epizody a skutečnými časovými vahami. Ověřené jsou výstupy hypo/L 2, řazení, místní a přes-půlnoční příznaky, pozorovaný/nezjištěný konec, přímý dvoubodový sklon, současné i kompatibilní zotavení včetně mutací, pásma/průměry, denní karta a frekvence s hraničními/zaokrouhlenými hodnotami.

Větev detect_hypo_events s alespoň třemi vhodnými předchozími body volá SciPy Savitzky-Golay. SciPy nebyla v dostupných místních runtimes; neinstalovala se a větev se nenahradila předstíraným výsledkem. Výslovný blokující nosič nebyl žádným případem zavolán; tato větev zůstává pouze zdrojově prověřená. Nejde o tvrzení o knihovnách produkčního backendu. Předchozí karty společného jádra/vah/denních oken nejsou znovu započítané.

Žádný import celé aplikace, config singletonu či DB, žádná skutečná data, executor, souběh, endpoint/cache, celé HTML/PDF, browser, telefon, síť, instalace či nasazení. Není klinická revize. Úplná opakovaná enumerace 2159 povolených textů nemá změny. [Výklad](../technika/report-epizody-zotaveni-frekvence.md).


<a id="overeni-report-oura-rano-20261023"></a>
## Oura, snídaně, probuzení a ranní souvislosti — 23. října

17 nových definic zachovává 85 předchozích exportních karet, nyní 102/264. Prošlo 68 nových syntetických případů původních AST těl s původními již popsanými Fisherovými helpery a denními okny. Ověřené jsou páry podle dat, standardní TIR, nuly/None, minimální počty, trend HRV, výběr ranního jídla, hranice probuzení, konkrétní ranní okna, důvody vyřazení, pořadí zaokrouhlení a dostupnost krajních hodnot. Async načítání mělo výslovný RAM nosič odpovědi a skutečnou SQLAlchemy konstrukci/kompilaci dotazu, ne skutečné DB nebo import reálného modelu.

Původní výraz pro společný seznam jídel/záchran/rychlých dávek s žádným jídlem a jedinou dávkou 08:30 předal rannímu helperu konec podúdaje po probuzení 08:00. Výsledek obsahoval jeden den a změnu +1,0. HTML popisek „do prvního jídla“ je doložen zdrojovým literálem, bez nového celého rendereru/browseru. Nález 653; žádná změna aplikace ani doložený provozní případ. Příklady řídkých krajních bodů vymezují současný vstupní kontrakt, nikoli klinickou dostatečnost okna.

Bez celého builderu, endpointu, skutečných účtů/dat, ORM/DB, executor/souběhu/cache, HTML/PDF/prohlížeče, telefonu, Oura sítě, nasazení nebo klinické revize. 2159 povolených zdrojových textů je shodných s manifestem. [Výklad](../technika/report-oura-a-rano.md).


<a id="overeni-report-vzorce-stres-20261023"></a>
## Souhrnné vzorce, hodiny, bazál a stres — 23. října

15 nových definic zachovává 102 předchozích exportních karet, nyní 117/264. Prošlo 74 nových syntetických případů původních AST těl se skutečnými časovými vahami/pokrytím, dosavadními CGM/Fisher helpery, původním Translator a skutečnými literálními katalogovými daty. Tato sada zkoušela český výstup, není odbornou revizí textů. Prověřené jsou hranice a pořadí jedenácti karet, hodinová minima, kruhový čas, datové brány bazálu a nocí, různé sady dnů v ISO týdenní korelaci, denní stresové páry i zkrácený nedostupný objekt bez Garmin dat.

Wearable resolver a query odpovědi byly explicitní paměťové nosiče. SQL se skutečně sestavilo a kompilovalo, nebylo vykonané nad skutečnou DB. Původní úzký rodičovský try při chybě Fable korelací byl vykonaný zvlášť a ponechal prázdný souhrn bez nového záznamu degradace. Časová reprodukce: modelové uzavřené okno [1. 7.,9. 7.) mělo osm dnů; stresová cesta s dolní mezí navíc zahrnula dostatečně pokrytou část 9. 7. a spočítala devět párů. Oba původní dotazy postrádají horní mez. Nález 654, bez opravy aplikace či nově potvrzeného skutečného reportu.

Bez celé aplikace/config/ORM/DB importu, skutečných údajů/účtů/integrací, executor služby, souběhu/cache, celého builderu/HTML/PDF, browseru, telefonu, sítě, nasazení nebo klinického převzetí. 2159 povolených zdrojových textů je shodných s manifestem. [Výklad](../technika/report-vzorce-a-stres.md).


<a id="overeni-report-wellness-20261023"></a>
## Souhrnné a denní Wellness — 23. října

Přidáno pět významových karet, dvě výpočtové karty na jedné nové stránce a technický výklad s referencí. Zachováno 117 předchozích exportních karet; nyní 122/264. Prošlo 82 nových případů původních AST těl s původním GS/CGM výpočtem, úzkým hlavním voláním s výslovným paměťovým stavem zdrojů, rozdělením denních skupin a dostupnostními větvemi rendereru. Počet 82 je společný, nepřičítá se zvlášť ke každé výpočtové kartě.

FIND-D 3-655: dostupné souhrnné skóre 0 nevytvoří box kvůli původní podmínce score>0. Původní inicializace, šedá větev a přeskočená kladná větev byly vykonané; pozitivní podmínka byla zvlášť vyhodnocená, celý kladný box ani celý report se nově nerenderovaly.

FIND-D 3-656: denní pokrytí používá rozdíl místních půlnocí 24 hodin i na DST. Plný jarní 23 hodinový den dal 95,8 %. Stejných 966 minut jarního dne je skutečných 70 %, ale denní skóre má 67,1 % a není dostupné; jiný _dny_s_daty jej započítá. Podzimních 1008 minut je skutečných 67,2 %, ale denní skóre vykáže 70,0 % a je dostupné, zatímco _dny_s_daty den nezapočítá. Jde o syntetické reprodukce původních funkcí, bez opravy aplikace.

Query se sestavily a kompilovaly; jedna sada je skutečně vykonala pouze v SQLite v paměti nad syntetickou UTC fixture s explicitním obnovením UTC a atributovým nosičem výsledků. To nepotvrzuje PostgreSQL driver, typy ani session. Ostatní async odpovědi byly výslovné paměťové nosiče. Nebyla importována aplikace/config/skutečné ORM/DB a nebyly použité skutečné účty, zdravotní údaje, integrace či síť. Neověřoval se celý builder/HTML/PDF, ingest, cache/souběh/executor, telefon, nasazení nebo klinická vhodnost.

Přípravná nekanonická sada 78 případů zachovala první nesprávné očekávání 100 % pro jarní den proti původnímu výsledku 95,8 %. Rozlišení DST doplnilo konečných 82 případů a neznamená změnu aplikace. Chyby přípravy paměťových namespace/cesty SQLAlchemy a SQLite časového nosiče nejsou aplikačními pády a nepřičítají se. Povolená enumerace 2159 zdrojů je shodná s manifestem. [Obě výpočtové karty](../medicina/wellness.md) · [Celý výklad](../technika/report-wellness.md).


<a id="overeni-report-spanek-bb-20261023"></a>
## Spánek a Body Battery v reportu — 23. října

Přidáno 11 významových definic, čtyři výpočtové karty v technické kapitole a dvě nové stránky včetně reference. Zachováno 122 starších exportních karet, nyní 133/264. Prošlo 60 nových syntetických případů původních těl s původním spánkovým resolverem, prioritou a korelačními/CGM/časovými závislostmi. Nejde o 60 případů pro každou kartu zvlášť.

Prověřen je převod starých rozhraní, předávání voleb, lokální okna 06–10, datum probuzení bez +1 dne, minimální počty, zaokrouhlení před Pearsonem, nulový rozptyl starší/moderní korelace, procenta nocí proti poměru součtů a nulová/chybějící fáze. Body Battery pokrývá nulové události proti datové mezeře, známou 0, podíl jen spárovaných epizod, rawhranici 40 před vypsaným zaokrouhlením, dvouhodinové otevřené okno, nepoužitý since a inkluzivní pravou mez hodinové timeline.

FIND-D 3-657: přehled fází a délková korelace použily preferovaný Health Connect, ale hluboký spánek proti stejným ranním vzestupům výchozí Oura. Syntetické hluboké podíly daly Oura r−1 proti preferovanému HC r+0,98. FIND-D 3-658: tři osmihodinové noci s deep 2 hodiny a REM/lightNone prošly původním resolverem a přehled vydal deep 25%,REM 0%,light 0% s dostatkemTrue. Žádná oprava aplikace ani skutečný případ se tím neprokázal.

Rekonstruovala se jen spánková větev původního registru nad explicitními SQLAlchemy sloupci. Popisky byly prezentační nosiče. Scalar resolve_daily v jednom obalovém testu nahradila výslovná RAM služba; nejde o nový běh celé scalar služby. Všechny SQL query se jen sestavily a kompilovaly pro PostgreSQL, odpovědi byly vymyšlené paměťové řádky. Neběžela skutečná DB ani aplikace/config/ORM, celý report/HTML/PDF, prohlížeč, telefon, skutečné účty/data/integrace/síť, ingest/cache/souběh/executor/nasazení nebo klinické převzetí.

První nekanonický výsledek 59/60 měl chybný předpoklad přesného r+1 pro proměnlivý poměr HC hluboké fáze a délky. Správné podíly 25/40/50/57,1429/62,5% proti 0/1/2/3/4 dávají po zaokrouhlení r+0,98. Opravilo se očekávání dokumentačního testu, nikoli aplikace. Přípravná cesta SQLAlchemy/chybějící import původního reportového SQL timezone helperu byly chyby nosiče před registrací. Finálních 60/60 se započítává jednou. [Pravidla a všechny meze](../technika/report-spanek-bb.md).


<a id="overeni-report-wearable-schema-20261023"></a>
## Aktivita, dech, klidový tep a reportová schema — 23. října

Přidáno devět významových definic, čtyři výpočtové karty a tři stránky včetně tabulek všech polí pěti datových tříd a reference. Zachováno 133 předchozích exportních karet, nyní 142/264. Prošlo 58 nových společných případů původních těl, Pydantic tříd a původních souhrnů původu. Počet se nepřičítá zvlášť jednotlivým kartám či modelům.

Případy pokrývají nulu kroků, fallback jen při celé prázdné řadě, dnešní konec resolveru a chybějící horní mez realtime query, lokální CGM agregaci, minima a baseline dechu bez překryvu, nepo sobě jdoucí pozorování, různé stavy počtu SpO 2, primární zdroj tepu a shody, segmenty přes díry, zlom metody, rozlišení přítomnosti, class-only degradaci a původní úzké rodičovské try s fallbackem. Pydantic 2.14.0 ověřil povinné/vnořené typy, konverzi, rozdílNone/nula, oddělení mutable defaultů a chybějící vlastní rozsahovou validaci. Je to verze ověřovacího prostředí, nikoli nové potvrzení serverové verze.

FIND-D 3-659: původní helper zachoval nedostatečnou saturaci při jednom měření, ale současně dostupných pět dechových hodnot nastavilo availableTrue. Úzká původní HTML větev pak upozornění nevypsala; bez dechu totéž měření upozornění vypsalo. V reprodukci byly neutrální barvy a absent text výslovné nosiče, nebyl to celý renderer nebo browser. Aplikace nezměněna.

Scalar resolver, přítomnostní služba, vybrané priority/popisky a datum nyní byly výslovné RAM nosiče. Query se pouze sestavily/kompilovaly pro PostgreSQL, neběžely nad DB. Žádný import aplikace/config/skutečných modelů, skutečná data/účty/integrace/síť, ingest, celý builder/report/HTML/PDF, browser/telefon, cache/souběh/executor/nasazení či klinické převzetí.58/58 prošlo v prvním úplném běhu této sady. [Výpočty a meze](../technika/report-aktivita-dech-tep.md) · [Pole a defaulty](../technika/report-datove-struktury.md).


<a id="overeni-report-heatmap-aktivita-20261023"></a>
## Týdenní vzorce, aktivní dny a víkendy — 23. října

Přidáno 10 významových definic,4 výpočtové karty a 2 stránky. Zachováno 142 předchozích exportních karet,nyní 152/264. Prošlo 64 nových společných případů původních těl s původním producentem mapy a GS/CGM/CS překladovými závislostmi. Staré dependency karty a dřívější testy se znovu nepřičítají.

Prověřeny jsou body proti dnům týdne, count 3, ostré prahy, samostatné/OR sousední hodiny bez půlnočního přechodu, přednosti a shody řazení, limity 5, dvě různé horní meze, interní confidence proti aktuálním neutrálním popiskům, aktivní proti hodnotitelnému dni a jednomu vysokému bodu, nula kroků v relativním průměru, HRpočet+časové rozpětí, primární/opožděná okna a deduplikace dne. Víkendová data pokrývají místní půlnoc, bodové podíly, populačníSD, osobní cíle, CGM datumový jmenovatel TDD a nepoužitý parametr days.

FIND-D 3-660: původní helper s průměrem ze dvou dodaných dnů 0/6000 a parametrem 90 vrací avg_steps_30 d 3000. Původní popiskový AST výraz vytiskne „Průměr kroků 30 d“; hlavní caller předává aktuální reportové páry a days, API dovoluje 7–90/default 14. Číselný formátovač byl výslovný RAM provider, nejde o nové ověření lokalizace či celého HTML. Žádná oprava aplikace ani skutečný případ nebyly provedené.

HR SQL se sestavilo a kompilovalo pro PostgreSQL, ale odpovědi byly agregované řádky v paměti, ne vykonaná query. Aktuální renderové větve se četly; jen úzký popiskový výraz běžel. Neběžela aplikace/config/skutečné modely/DB, skutečné účty/data/integrace/síť, ingest, celý builder/report/HTML/PDF, browser/telefon, cache/souběh/executor/nasazení ani klinické převzetí. Přípravné syntaktické překlepy v nosičích byly opravené před vykonáním dotčeného skriptu a nejsou testovací případy. Předchozí průběžných 63/63 nikdy nebylo registrováno; finálních 64/64 je započítáno jednou. [Čtyři karty a meze](../technika/report-heatmap-aktivita.md).


<a id="overeni-report-jidlo-noc-stacking-20261023"></a>
## Jídelní okna, noční souhrny a datový stacking — 23. října

Přidáno 6 významových definic,4 výpočtové karty a 2 stránky. Zachováno 152 předchozích exportních karet,nyní 158/264. Prošlo 55 nových společných případů původních těl a formátovačů s předpočtenými epizodami a výslovnými RAM poskytovateli fallback detekce/IOB/logování. Dřívější zobrazovací karta stackingu i epizodové jádro zůstaly samostatné, bez nového započtení.

Testy pokryly časové filtry prvních/posledních jídel, nulové okno při jediném jídle, různá noční okna a D 86 proti legacy poli, čistý podklad proti fallbacku, hranici pěti nocí, řazený a lineární CGM průchod, ±30 minut a noční hranice, nulový rozptyl, debug pomocník/typovou chybu chybějícího prvního průměru při výslovně zapnuté diagnostice. Noční karty pokrývají startovní přiřazení, L 2 samostatnost, rapid 1–3 hodiny včetně, duplicitní dávky, naive/aware přeskočení, varování 240 min a seřazení do fallback detektoru. Stacking pokrývá neznámý proti nulovému IOB, zaokrouhlení před prahem, různé jmenovatele, query 20–1 minut, celkové statistiky proti nejstarším 20 a chybuquery.

FIND-D 3-661: pět původních nocí, ale jen čtyři vyčištěné po odstranění jedné noci korekcí způsobily rawfallbackn 5/r 1/count 1. Původní úzký HTML korelační box přesto uvedl vyloučení 2 h po korekci. Šest původních a pět vyčištěných už použilo čistý podklad. Popisná věta byla výslovný RAM textový nosič; nešlo o celý renderer, lokalizaci, browser nebo skutečný report. Bez změny aplikace.

Původní detekční jádro ani SciPy se nově nevykonávaly. Předané epizody a fallback detektory byly označené vstupy. IOB query se pouze sestavily/kompilovaly pro PostgreSQL, žádná skutečná DB či načtení IOB. Debug/structlog byly v paměti, ne skutečné nastavení a logy. Neběžela aplikace/config/skutečné modely, skutečné údaje/účty/integrace/síť, ingest, celý builder/report/HTML/PDF, browser/telefon, cache/souběh/executor/nasazení ani klinické převzetí.55/55 prošlo v prvním úplném běhu. [Čtyři karty a úplná omezení](../technika/report-jidlo-noc-stacking.md).


<a id="overeni-report-rescue-20261023"></a>
## Rescue souhrny, párování a graf zotavení — 23. října

Přidáno 6 významových definic,4 výpočtové karty a 2 stránky. Zachováno 158 předchozích exportních karet,nyní 164/264. Prošlo 66 nových společných syntetických případů původních reportových těl, čisté doménové legacy_grams s původní literální mapou a úzké původní rescue buňky. Doménová funkce a starší důkazy jsou předchozí samostatné karty, nepřičítají se znovu.

Prověřeny jsou uložené gramy proti fallbacku a skutečné 0, declared proti odhadům, rozdílné jmenovatele gramů/kusů, součet po zaokrouhlení, okolní CGM a jídla včetně hranic, časové části dne, nezávislé postdatové minimum a reboundjmenovatel. Párování pokrývá opakované použití jednoho ID, zaokrouhlení před výběrem nejbližšího, ±3 h, asymetrický načítací buffer, mutaci a reset jen části polí, současnou kotvu zotavení, obě gramové cesty, textový počet a podporované gramové záznamy. Scatter pokrývá filtry, zotavení po společné kotvě, volbu celé osy, regresi, konstantní x, přesné skupiny a neexistenci optima.

FIND-D 3-662: tři záznamy po 15 declared gramech s amountNone zůstaly v souhrnu 45 g a párování, ale grafvydal 0 bodů. Schema a konstrukce uložení podporu gramů bez amount dokládají čtením, skutečné API uložení se neprovádělo. FIND-D 3-663: .1 g změnilo 1.5 na 2 kostky a původní buňka vytiskla 2 kostkyvedle 7.5 g; rawamount 1.5 zůstalo. FIND-D 3-664: amount 2 sunit_type tableta bezgramů dostalo v souhrnuodhad 10 g, v párování a původní doménové legacy funkciNone. Vše jen syntetické vstupy, bez opravy aplikace a bez skutečného případu.

Query se sestavily a kompilovaly pro PostgreSQL, žádná skutečná DB či query agregace neběžela. Odpovědi rescue/jídel/CGM byly explicitní RAM řádky. Buňka používala standardní HTML escape a neutrální barevný nosič, ne celý renderer. Žádný import aplikace/config/skutečných modelů, skutečný API zápis/účty/data/integrace/síť, ingest, celý report/HTML/PDF, browser/telefon, cache/souběh/executor/nasazení ani klinické převzetí.

Přípravný nekanonický výsledek 65/66 měl chybný předpoklad skupin zotavení: pěthodinový odstup nepáruje do±3 h, proto správněwith 0/without 20, nikoli 10/None. Opravilo se očekávání, ne kód. Opakovaná příprava a chyba čtecího rozsahu zaEOF se nepřičítají. Finálních 66/66 se započítává jednou. [Čtyři karty a meze](../technika/report-rescue.md).


<a id="overeni-report-tar-rebound-20261023"></a>
## Hyper epizody, rebound a časové lookup — 23. října

Přibylo sedm významových definic, dvě výpočtové karty a dvě stránky. Všech 164 předchozích exportních karet zůstalo přesně zachováno, nyní je popsáno 171/264. Prošlo 78 nových společných syntetických kontrol původních sedmi funkcí, původního čistého CGM jádra a dříve popsaného hypo adaptéru. Závislosti ani jejich staré kontroly nejsou nové položky.

Ověření zahrnuje uzavřené/polootevřené řezy, duplicity, nearest remízu a toleranci, neplatné délky/časy, časově vážené TAR začátky a konce, neúčinné kompatibilní parametry, L 2, dlouhou hyper, noční/večerní okno a půlnoc, obě sady prahů, neznámou osobní mez, následné hranice, naměřenou nulu proti nehodnotitelnosti, společný jmenovatel a možnost opakovaného použití bodu. Původní úzká scale note a předvýpočet HTML byly vykonány s přiznaným neutrálním čárkovým formátovačem a explicitním reportovým pásmem Europe/Prague.

FIND-D 3-665 stojí na původním hypo řetězci: krajní váhy daly trvání 20 minut proti potvrzenému zotavení za 15, rebound použil kotvu 20; epizoda s mezerou a nepozorovaným koncem také mohla být hodnotitelná. FIND-D 3-666: vrchol 10,02 / osobní mez 10,04 daly hlavní 100 %, osobní 0 %, příznak shody true a původní poznámku „obě čísla jsou stejná“. Profilová deklarace pole byla přečtena, nebylo skutečné uložení přes API ani editor profilu. Současný HTML výklad je neutrální; staré rizikové stupně 20/50 se nepřebírají z překonaných komentářů.

Přípravné načtení mělo chybný očekávaný koncový řádek AST fragmentu; opravilo se před případy. První 75/78 příprava používala UTC kontext místo pražského očekávání; archiv není kanonický. Po výslovném nastavení fixture prošlo finálních 78/78, započtených pouze jednou. SciPy větev nebyla volána či nahrazena, kód aplikace se nezměnil.

Čerstvá enumerace všech 2 159 povolených podkladů nezjistila změny. Historie aplikace se posunula na d 2 f 1 af 79 jen přidáním návrhu F 9 o darování dat, nikoli implementací funkce; není to důkaz nasazení. Neběžely celé aplikace/config/modely/DB/SQL/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení nebo klinické převzetí. [Výklady a meze](../technika/report-tar-rebound.md).


<a id="overeni-report-tar-souvislosti-20261023"></a>
## Historický medián a souvislosti hyper epizod — 23. října

Přibyly tři významové definice, dvě výpočtové karty a dvě stránky. Všech 171 předchozích exportních karet zůstalo beze změn; nyní 174/264. Prošlo 77 nových společných syntetických případů původních tří těl a pěti konstant s původním čistým CGM jádrem, časovými helpery a dvěma úzkými textovými funkcemi. Staré závislosti a jejich případy se nezapočítávají.

Případy ověřují seskupení podle události, součet dávek před normalizací, minimum tří cizích jídel, rozdílné porce, neznámé/0/chybné kontrakty, vyloučení vlastního jídla a konce období, staré řádky bez času, neměnnost historie, nejbližší jídlo a 4 h hranici, dávkové ±90 min okno, první dávku, přesné prahy a pořadí kategorií. Dále IOB neznámý proti 0, toleranci a remízu, pizza příznak, extrémy CGM, stresový průměr a okraje, ranní bránu, původní předchozí hypo včetně nepozorovaného konce, in-place změny/kontrakt přepočtu, cache jednou na název a původní escapovaný text.

SQL se skutečně kompilovalo pro PostgreSQL s existujícím SQLAlchemy 2.0.28, neprovádělo se. Paměťové odpovědi a sloupcové nosiče jsou výslovné; nejde o důkaz skutečných DB filtrů/joinů, typů či transakční izolace. Historická query má limit 300 join řádků, ne 300 jídel. Kontext fixture byl Europe/Prague, text používal standardní HTML escape a přiznaný čárkový formátovač, nikoli celý locale/HTML renderer.

Přípravná chyba nadbytečných koncových závorek v testovacím souboru byla opravena před spuštěním případů; aplikace se neměnila. První úplný výsledek 77/77 je jediný kanonický a je započten jednou. Nový nález se zde nevyhlašuje: meze kontraktu a heuristiky jsou popsané bez tvrzení skutečné chyby pacientských záznamů.

Čerstvá enumerace 2 159 zdrojových textů nenašla změny. Nové commity 29 fecb 0 f/77 adae 7 d přidaly plánování a průzkum budoucího darování dat; z toho nevzniká aktivní pipeline, souhlas či nasazení. Časová osa je zachována odděleně. Neběžely aplikace/config/skutečné modely/DB/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení či klinické převzetí. [Obě karty a meze](../technika/report-tar-souvislosti.md).


<a id="overeni-report-phantom-isf-20261023"></a>
## Phantom kandidáti, ISF přenos a denní AUC — 23. října

Doplněno pět významových definic, tři výpočtové karty a tři stránky. Všech 174 předchozích exportních karet zachováno, nyní 179/264. Prošlo 74 nových společných syntetických kontrol původních čtyř top-level funkcí a jednoho nested nearest. Původní pure IsfOdhad/IsfUroven, blok_dne a konstruktor mediánu byly skutečné vybrané závislosti bez importů DB služby; jejich staré karty/případy se nepřičítají.

Kontroly pokrývají phantom linkage, kompatibilní meal_times bez účinku, všechny čtyři větve, přesné nerovnosti a rounding před porovnáním, tolerance/duplicity/tie, jediný následný bod a tři diskrétní post časy. Původní úzký HTML box vykreslil stabilní CGM také z příkladu bez pre-dat (FIND-D 3-667). Původní parent If 10023..10033 ověřil následné přepsání nezjištěné hypo za 3–6 h a známé/None IOB, nikoli celý pozdější fallback či report. Hypotetický korekční podíl zachovává původní jmenovatel.

ISF část vykonala blok/den výběr, minimální použitelnost oproti orientační serializaci, noční report bez dávkového stropu, místní/naive čas, warning chybu, known 0/None, pevné pořadí, raw rozsahy, stav a počty. AUC část ověřila místní půlnoc, zimu/DST včetně dvou opakovaných hodin, chybějící/0/duplicitní vstupy a nezahlazený součet. Širší původní ISF DB odhad ani MealResponse integrace znovu neběžely. HTML má další adv.isf_odhad cestu, takže serializer není sám celý HTML výsledek.

První úplný běh 74/74 je jediný nový kanonický výsledek; bez přípravného runtime selhání či změny aplikace. Logger byl označený paměťový collector, formátování čárky neutrální nosič a citace marker bez tvrzení primární validace. Neběžely app/config/skutečné modely/DB/SQL/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení ani klinické převzetí. Všech 2159 sledovaných textů bylo před přijetím znovu hashově porovnáno, inventáře s identity overrides se nepřepisovaly. [Phantom karta](../technika/report-phantom-jidla.md) · [ISF a denní AUC](../technika/report-isf-auc.md).


<a id="overeni-report-hypo-souvislosti-20261023"></a>
## Hypo souvislosti a M 241 — 23. října

Přibyly čtyři významové definice, dvě výpočtové karty a dvě stránky. Zachováno všech 179 předchozích exportních karet, nyní 183/264. Prošlo 77 nových společných případů původních dvou async těl, nested ISF callbacku a řadicí lambda. Využily původní dynamický CGM filtr, přesnou původní RAPID_TYPES množinu a již dokumentované časové helpery; jejich karty a staré případy se znovu nepřičítají.

Případy dokládají neznámý hlavní IOB versus absent legacy klíč, všechny priority a nerovnosti, počty skutečných dávkových řádků proti nepropojeným U, silnější i slabší tepovou větev, noční a IF podmínky, ISF None/0/chybu a použití 2 h IOB v korekční nerovnosti. Ověřily časové kraje, přesný typový SQL kontrakt, zaokrouhlení, CGM fallback s raw hranicí před round 1, jeho dávkové alternativy/limit 5 bez pořadí, časový count jídel, mutace a zachování jiných kategorií. Původní úzký detail vykreslil známou 0, preferenci korekcí, omezení posledního jídla na 24 h a popis CGM vzestupu.

První úplný 77/77 je jediný kanonický výsledek bez přípravného runtime selhání. Dotazy se kompilovaly pro PostgreSQL s existujícím SQLAlchemy 2.0.28, odpovědi byly explicitní paměťové řádky/skalary, žádná SQL query nebyla provedena. Původní dynamický filtr byl skutečně sestaven, neproběhla nová arbitráž zdrojů nebo DB validace. Explicitní reportové pásmo Europe/Prague a neutrální čárkový nosič nejsou celý locale/HTML renderer.

Nejde o potvrzení kauzality, pravděpodobnosti či klinické populace. Neběžely aplikace/config/skutečné modely/DB/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení nebo klinické převzetí. Před přijetím znovu porovnány všechny 2159 povolené zdrojové texty; identity overrides inventářů zachovány. Nový nález se nevyhlašuje z pouhých přímých neplatných kontraktů. [Karty a meze](../technika/report-hypo-souvislosti.md).


<a id="overeni-report-vecer-nalacno-20261023"></a>
## Večerní DIA párování a denní CGM nalačno — 23. října

Přibylo sedm významových definic, tři výpočtové karty a tři stránky. Všech 183 předchozích exportních karet zachováno, nyní 190/264. Prošlo 63 nových společných případů původních pěti top-level a dvou nested definic. Původní pure IOB subtype helpery, šablona a Radek/EfektivniIobParametry historie byly skutečné vybrané závislosti bez DB importů či výpočtu křivky; jejich staré karty a případy se znovu nepočítají.

Ověřeny subtype priority, historický okamžik, rozdílný reportový v 1/obecný legacy None kontrakt, původ nastavení, chyby parametrického wrapperu, přesné minuty a rounding, noční příznaky/fallback, pořadí a jedno datum, rozsah všech limitů. Fasting část ověřila denní mediány, minimum/různé počty bodů, sample SD/CV s již rounded průměrem, oba IOB režimy, globální a nejbližší hranice, known 0/None, dávkové/jídelní intervaly a raw versus publikovaný práh.

FIND-D 3-668: tři noční body s dávkou 30 min před každým se bez IOB vyřadily, 0 dnů; po přidání jediného vzdáleného IOB uvnitř období se ponechaly, 3 dny / medián 7.0 bez blízké znalosti IOB. Původní úzká karta přesto vypsala „bez jídla a rychlé dávky“. Parametrická efektivní DB služba nebyla vykonaná, byla výslovným async RAM providerem. Původní reportový wrapper/SQLAlchemy query se vykonaly se skutečnou PostgreSQL kompilací a RAM odpověďmi, žádný SQL dotaz se neprováděl.

Přípravný 60/60 výsledek není kanonický; finální 63 přidaly tři konkrétní kontroly subminutového kladného odstupu, raw/tištěného IOB prahu a exactperiodTo proti bufferu. Započteno pouze 63 jednou. U HTML byly zbytek výkladu/barev/čísel výslovné neutrální nosiče a marker místo neprovedené interpretace, ne celý locale či report. Aktuální raw stability pole nebylo vydáváno za současný UI verdikt.

Před přijetím znovu hashově prověřeno všech 2159 povolených textů. Bez změn aplikace, skutečných účtů/dat/integrací/sítě, app/config/skutečných modelů/DB/API, celého reportu/HTML/PDF, telefonu/browseru, cache/souběhu/nasazení nebo klinického převzetí. [Večerní karty](../technika/report-vecerni-parovani.md) · [Nalačno a mez neznámého IOB](../technika/report-nalacno.md).


<a id="overeni-report-korekce-jidla-bloky-20261023"></a>
## Korekce, jídla, PPG a časové bloky — 23. října

Přidáno devět významových definic, čtyři výpočtové karty a tři stránky. Zachováno všech 190 předchozích exportních karet, nyní 199/264. Prošlo 72 nových společných případů původních sedmi top-level a dvou lambda definic, původního čistého CGM jádra a celé pure GS knihovny s whitelisted imports/literálními globály. Použité dependency karty a staré případy se nezapočítávají znovu.

Korekční případy zahrnují jídlo a oba kraje následného okna, ruční/senzorový shodný timestamp, senzorové epizody versus manuální body, skutečné váhy, nezávislý hodnotitelný jmenovatel a překryté použití bodu. Jídla ověřují coverage/query kontrakty, seskupení ID+název, minimum, známé peakové jmenovatele, osobní versus fixní meze, třetiny, top 10 a contribution. PPG ověřuje rounding/None, minimum, původní producer okno a consumer/format/card. Bloky skutečnou GS aritmetiku, místní hodiny/wrap/equalhours, osobní versus fixní meze, celé období vah, fallback a chyby zarovnání.

FIND-D 3-669: původní agregace 2/3 a 1/3 dala 66.7/33.3, ale původní řádek i top box označily počty za celkový čas. FIND-D 3-670: původní úzké producerwindow/peak assignments daly 12 mmol/L ve 150. minutě a PPG tří takových odezev ukázalo stále definici do 2 h. FIND-D 3-671: tři známé peaky se všemi peak_time None daly avgtime 0 a původní HTML 0 min; modelovou nullable definici jsme přečetli, neprovádělo se skutečné uložení. Vše jen syntetické vstupy a původní vymezené části, žádná změna aplikace či skutečný případ.

První úplný 72/72 výsledek je jediný kanonický. SQL se sestavilo a kompilovalo pro PostgreSQL s RAMtuple/skalárními odpověďmi, nikoli provedlo. Producer důkaz je jen 5 původních assignments s explicitně předvybraným CGM, ne celý senzorový/clean/pokryvový proces nebo DB/save/API. Úzké původní row/table/topbox/PPGconsumer/formats/IfExp měly explicitní barevné/escape/threshold/citační nosiče; není to celý locale/HTML/report. Před přijetím hashově znovu porovnáno všech 2159 povolených textů.

Bez app/config/skutečných modelů/DB/API, skutečných účtů/dat/integrací/sítě, telefonu/browseru, celého reportu/HTML/PDF, cache/souběhu/nasazení či klinického převzetí. [Tři reportové karty a nálezy](../technika/report-korekce-a-jidla.md) · [Časové bloky](../technika/report-cgm-casove-bloky.md).


<a id="overeni-report-zdroje-metadata-20261023"></a>
## Zdroje dat a zobrazené dny — 23. října

Přidáno sedm významových definic, jedna karta popisného výpočtu a dvě stránky. Zachováno všech 199 předchozích exportních karet, nyní 206/264. Prošlo 74 společných syntetických kontrol původních pěti top-level a dvou vnořených definic, původních čistých status/summary/prioritních pravidel, úzkého main dotazu a callu a původního tabulkového cyklu.

Ověřeny prefixy a fallback názvů, ořez a výlučné kraje segmentů, převzaté počty bodů, kadence, celkový fallback při vadném segmentu, počítání položek R-1.9 a zachování analytických days/state. Paměťové callbacky prověřily přesnou horní mez minus mikrosekunda, omezení dosavadním počtem, vynechané/neznámé zdroje a selhání count i rollback. Ověření dvanácti řádků zahrnuje registry, legacy aliasy, třístavovou dostupnost, jednotky, počet versus odhad dnů a skutečné vykreslení skrytí či „data chybí“.

FIND-D 3-672 dokládá, že původní stresový dotaz nepodmiňuje počet známou Body Battery a původní main call/builder/HTML z takového počtu zobrazí BB řádek. Explicitní RAM scalar byl 3, SQL se jen kompilovalo pro PostgreSQL; žádný skutečný pacientský výskyt ani DB count se neprokazoval. Nullable modelové sloupce byly pouze přečteny.

Přípravný výsledek 69/69 se nepřičítá. První úplný rozšířený výsledek 74/74 je jediný kanonický. Zdrojové názvy pocházejí z přesných literálů; skutečné registry count callbacky, připojení a modely se nespouštěly. Count/log/rollback a jazykový helper pro noci byly výslovné paměťové nosiče. Bez skutečné DB transakce, app/config/API, účtů/dat/sítě, celého reportu/HTML/PDF, telefonu/prohlížeče, souběhu/cache, nasazení či klinického převzetí. [Definice a meze](../technika/report-zdroje-a-provenience.md).


<a id="overeni-report-vynechani-sestaveni-20261023"></a>
## Vynechání zdrojů a obal sestavení — 23. října

Přidáno jedenáct významových definic a dvě stránky, zachováno všech 206 předchozích exportních karet. Nyní 217/264. Prošlo 48 společných syntetických kontrol původních wrapperů, normalizace, přípravného období/count a celého async manageru včetně vnořeného handleru a lambda callbacku. Nevznikla nová výpočtová karta ani nález.

Použila se skutečná SQLAlchemy registrace/odstranění listenerů na nebindovaných Session bez engine nebo DB. Přes původní data_models_for byly všechny aktuální názvy měřicích modelů převedeny na explicitní syntetická ORM mapování. Ručně vyvolaný event doplnil původní kritéria, SQL se kompilovalo pro PostgreSQL. Ověřeny entity, sloupce, count, distinct místních dat, max a aliasy i absence filtru u ostatních syntetických modelů. Druhá samostatná session filtr nepřevzala; skutečný souběh ani sdílená session se netestovaly.

Původní wrapper předal argumenty a výsledek explicitnímu RAM core, nastavil slovník vynechání po předběžném count a obnovil předchozí contextvar a listener po úspěchu, RuntimeError i CancelledError. Bez sync_session pouze původně varuje a nelze slibovat vynucení. Čas byl explicitně pevný, profilová query pouze kompilovaná s RAM odpovědí. Původní safe timezone a kalendářní aritmetika spolu s třemi původními core assignments potvrdily hranice Praha 167/169 hodin a Tokio; nejde o celý core ani atomický snapshot při změně profilu/času.

První pokus skončil před výsledkem na chybném assertu kontrolního počtu 12 místo 11. Opraven byl pouze nový harness; první úplný 48/48 je jediný kanonický. Před převzetím znovu hashově zkontrolováno 2159 povolených textů. Count/log/rollback/core/cache byly výslovné RAM providery, endpoint jen přímé původní tělo s odstraněným dekorátorem a metadata nosiči Query/Depends. Žádná skutečná DB transakce/filtry/count, přihlášení/HTTP/serializace, celý core/cache/HTML/report, data/účty/síť, telefon/prohlížeč, instalace/nasazení nebo klinické převzetí. [Souvislosti](../technika/report-vynechani-zdroju.md).


<a id="overeni-report-jadro-denni-profily-20261023"></a>
## Denní profil a vstup Wellness — 23. října

Celé hlavní tělo 7986..10605 bylo přečtené, ale není tímto dílem přijaté ani celé spuštěné. Nově přijat jediný callback řazení 9539, jedna výpočtová karta denního profilu a dvě stránky. Zachováno 217 předchozích exportních karet, nyní 218/264; ostatních sedm symbolů hlavního core zůstává pending. Prošlo 30 společných syntetických kontrol původního celého denního while 9513..9610, počátečního n a původního main Wellness callu s původními pureGS/coverage/Wellness/predicate/dailyhypo pomocníky.

FIND-D 3-673: 13 plných dnů po 288 bodech a jeden bod závěrečného dne mají 3745 bodů, 92,9 % pokrytí a 14 dnů s daty. Všechny hodnoty 9 mmol/L, osobní cíl 3,9–8,0 versus standardní 3,9–10,0. Původní daily while přepsal n na 1 a původní main call proto zvolil osobní TIR 0; skutečný původní Wellness helper vydal skóre 40. Přidání stejné hodnoty za 5 min změnilo n na 2 a výběr na standardní TIR 100, skóre 100. Obě varianty splňují původní advanced gate>10 i skutečný coverage helper. Jen query/bucketproducer a kontextová quality/overview data byly explicitní syntetické vstupy; nejde o skutečný pacientský případ či celý core.

Ostatní případy ověřují suspect mezery versus metriky/počty, osobní pásma, predikční odstupy 0<dt≤10, přesné celé minuty a chybějící protějšky, ořez 1,5..25/rounding před chybou, hranici chyby 1, IOB 15min výběr, dávkové body a elapsed-minute x1440 v podzimním místním dni. Malé fixtures přímo zkoušejí smyčku a neprokazují vstup celého reportu přes bránu>10.

Přípravný 29/30 výsledek archivovaný: chyba byla ve fixture zaměňující 1440 min wallclock a 24 uplynulých hodin. Opravena jen fixture, finální 30/30 je jediný kanonický. Samostatná přípravná reprodukce 40/100 ani dřívější dependency případy se nepřičítají. Bez app/config/skutečných modelů/DB/API, dat/účtů/sítě, celého core/cache/HTML/reportu, telefonu/browseru, souběhu/nasazení či klinického převzetí. Jazykový popisek dne byl explicitní nosič. [Denní metriky a omezení](../technika/report-denni-profily.md).


<a id="overeni-report-zdravi-laboratore-20261023"></a>
## Zdravotní řady a laboratorní souhrny — 23. října

Přidáno šest významových definic, čtyři výpočtové karty a tři stránky. Zachováno všech 218 předchozích exportních karet, nyní 224/264. Prošlo 51 společných kontrol původních tří top-level helperů a tří callbacků jádra, původního zdravotního try a latest/candidate laboratorních fragmentů. Wholecore zůstává mimo dílčí přijetí.

Tlakové případy prověřily obě tlakové složky a hranice, roundedmean classification, pulseNone, minimum 4 pro trend, raw>5 proti roundeddelta a liché poloviny. Zdravotní řady provedly původní nestedtrend v původním try, epsilon, BMI ze stejné výšky a společný fallback při druhé chybě query. Laboratoře provedly první marker, původní 16 položkový katalog, jedno-/oboustranné meze, jednotky, přesné hranice, neznámé markery a pořadí. Kandidáti HbA 1 c ověřili IFCCkonverzi/sanity, nejnovější datum před prioritou, delta z displayedvalues a hranici stáří 120/121 včetně záporného dne u budoucího data.

SQL vzniklo ze skutečných helperů, ale modelové symboly byly sloupcové nosiče a provedla se pouze kompilace PostgreSQL. RAM odpovědi neprovádějí WHERE/ORDERBY/join a byly výslovně předvybrané. Čas a degradedappend byly explicitní fixtures, nikoli skutečná transakční obnova. HTML spotřebitelé se pouze přečetli pro současnou prezentaci, nově se nevykreslovali. První úplný 51/51 výsledek prošel a je jediný kanonický. Před převzetím znovu hashově porovnáno 2159 povolených textů. Nový nález nevznikl; další FIND-D3-674.

Bez app/config/skutečných modelů/DB/API, pacientských dat/účtů/sítě, celého maincore/reportu/HTML, telefonu/browseru, cache/souběhu/nasazení či klinického převzetí. Původní katalog dokládá software defaults, ne klinické schválení individuálních mezí. [Zdravotní řady](../technika/report-zdravotni-rady.md) · [Laboratorní výběr a GMI](../technika/report-laboratorni-souhrny.md).


<a id="overeni-report-jadro-davky-jidla-20261023"></a>
## Inline souhrny dávek a jídel — 23. října

Přidány dvě vnořené významové definice, čtyři výpočtové karty a tři stránky. Zachováno 224 předchozích exportních karet, nyní 226/264. Existující karta kategorií dávek získala vazbu na reportového producenta, stejný vzorec nebyl započítán jako nový výpočet. Prošlo 45 společných kontrol původních přesných engagement/IR/ranking/category/timing bloků a obou nestedhelperů. Wholecore zůstává nepřijatý/neprovedený.

Kontroly zahrnují místní kalendářní dny, celoperiodové jmenovatele, 20% ostrý pokles a 7 denní minimum, absence burnout/NFCaliasů, obě IRmetody/pět použitelných dnů/NoneAUC a vlastní query podmínky. Jídelní ranking provedl ±60 min včetně, nejbližší a dřívější shodu, přiřazení jednou, číselnou porci a oddělený explicitní linkedřetězec. Kategorie doložila SQLavgdoseversusdistinctmealcount. Histogram prověřil všech šest košů, známé odstupy a přísný podíl před jídlem. ISFbridge použil explicitní marker provider, vlastní odhad se nově neprováděl.

SQLcarriers používaly explicitní __clause_element__ wrapper kvůli kolizi columnname/name. Původní AST se neměnil. První úplný běh 45 případů měl 38 úspěchů kvůli engagement fixtureUTCmidnight místo actualLocalMidnight, přidanému částečnému dni a prázdné frontě RAM odpovědí. Opravena pouze fixture; finální 45/45 je jediný kanonický. Starší 45/38 ani accepteddependencycases se nepřičítají. Před převzetím znovu hashově zkontrolováno 2159 povolených textů. Žádný nový nález, další FIND-D3-674.

Vykonaly se původní vymezené bloky s původním dailyAUC a sdílenou coverage konstantou 70. SQL pouze PostgreSQLcompile, odpovědi explicitně předvybrané RAMseznamy neprovádějí WHERE/JOIN/ORDER. Bez actualapp/config/models/DB/API, pacientských dat/účtů/sítě, celého core/reportu/HTML, telefonu/browseru, cache/souběhu/nasazení či klinického převzetí. [Záznamy a IR](../technika/report-zaznamy-a-porovnani-inzulinu.md) · [Jídelní přiřazení a histogram](../technika/report-jidla-a-parovani-davek.md).


<a id="overeni-report-jadro-zaklad-20261023"></a>
## Společné jádro a jeho souhrnné bloky — 23. října

Doplněny dvě významové definice a čtyři stránky: tok jádra, společné ukazatele, asistent s výživovými podklady a symbolová reference. Zachováno všech 226 předchozích exportních karet; nyní 228/264. Celé původní tělo jádra bylo přečteno, nikoli spuštěno. Šest nových výpočtových karet popisuje odlišné reportové jmenovatele; existující karty statistických vzorců dostaly vazbu na konkrétního producenta, bez zdvojení vzorců.

Prošlo 68 společných kontrol původních přesných headline/TDD/canonical/missed/quality/assistant/nutrition/profile bloků a bezargumentového CONGA callbacku. Byly použity původní čisté GS, coverage a TDD závislosti, skutečné Pydantic DTO v prostředí 2.14, syntetické SQL nosiče, PostgreSQL kompilace a explicitní předvybrané RAM odpovědi. Původní SQL se neprovedlo v databázi. Observed summary a interpretace TDD/kg měly explicitní poskytovatele značek: ověřuje se propojení, nikoli nová validace těchto helperů. Datum, log, lokalizační ID a záznam degraded jsou výslovné paměťové pomůcky.

První běh 68 případů měl 36 úspěchů kvůli chybějícímu jmennému prostoru odložených Pydantic anotací v izolovaném loaderu a chybnému zavolání bezargumentového callbacku. Opraven pouze dokumentační kontext a volání harnessu. Aplikační zdroj se nezměnil. Příprava není přičtena; jediný kanonický výsledek je druhý běh 68/68. Starší závislosti a jejich testy se znovu nepočítají.

Kontroly doložily nula/jeden CGM bod a výchozí DTO, váhy a duplicitu času, osobní vs standardní pásma, pořadí GMI rounding, TDD dny s daty včetně mixed, kanonickou vazbu dávky, odlišný jmenovatel uložených missed událostí, čtyři/pět faktorů úplnosti, no_basal bez faktoru, None/0 u asistenta a protokolů, katalogová metadata výživy, výročí DM 1 a stáří profilového HbA 1 c. Nešlo o celé jádro, app/config/model import, skutečná data či účet, HTTP/cache/snapshot/trendy, telefon/browser/souběh/nasazení ani klinické převzetí.

Před převzetím porovnány otisky 2159 povolených textů se zdrojovou evidencí. Nový commit přidal průzkum alternativ F 9/Open Humans; byl oddělen do časové osy jako plánovací podklad. Sledovaný aplikační kód se nezměnil a průzkum se nevydává za novou funkci ani schválení sdílení dat. [Tok](../technika/report-jadro-tok.md) · [Ukazatele](../technika/report-souhrnne-ukazatele.md) · [Asistent a výživa](../technika/report-asistent-a-zdroje-vyzivy.md).


<a id="overeni-report-cache-snapshot-20261023"></a>
## Datová cache, snapshot a interní report — 23. října

Přijato devět významových definic, dvě stránky a jedna nová karta CALC-REPORT-SNAPSHOT-PAYLOAD. Zachováno všech 228 předchozích exportních karet; nyní 237/264, zbývá 27. Existující srovnávací karta snímků dostala vazbu na producenta, nikoli duplicitní vzorec. První úplný běh prošel 58/58; dependencycases ani dřívější diskové kontroly nejsou přičteny znovu.

Původní úplná těla řídila serializaci a Pydantic validaci, obnovu skutečných contextvars, výběr payloadu s původním GS, actual asyncio.to_thread a procesové zámky. Zkouška dvou korutin na stejném klíči doložila jeden builder díky opakovanému čtení; různé klíče mohly počítat současně. Kontroly zahrnuly vadný JSON/verzi/DTO, částečný účinek vadného segmentu, lokální datum, TIR a osobní meze, nula vsNone, GMI 9/10/unknown dní, skipCGM 0/1, smazaný účet, oddělené čtecí/zápisové/core chyby a interní pořadí trend/diff/snapshot.

SQL SELECT a UPSERT se kompilovaly pro PostgreSQL na syntetických nosičích. Encrypt_json byl explicitní marker, execute/commit/rollback paměťové čítače. Nebyl načten skutečný klíč, cache, model, konfigurace, data nebo účet a nebyl proveden databázový dotaz či zápis. Normalizace, locale, revize, okno, klíč, read/write, hlavní builder a interní trend/diff/snapshot měly explicitní poskytovatele v příslušných kontrolách; jejich vlastní algoritmy se nově nepřisuzují těmto případům. Model a migrace snímku byly pouze přečteny, potvrdily JSONB a unikátní klíč.

Před převzetím hashově zkontrolováno 2159 povolených textů. Nový commit a 12 ed 529 přidal další F 9 průzkum; právní, platformní a formátová tvrzení se do příručky nepřevzala jako schválená implementace. Nejde o skutečné HTTP/token oprávnění, souborovou cache, těžké jádro/trend, více procesů, nasazení, telefon/browser ani klinické převzetí. [Datová cache a snímek](../technika/report-datova-cache-a-snapshot.md).


<a id="overeni-report-trend-agp-20261023"></a>
## AGP, měsíce a předchozí období — 23. října

Přijato jedenáct definic, tři stránky a dvě výpočtové karty měsíčního a předchozího období. Zachováno všech 237 předchozích exportních karet; nyní 248/264, zbývá 16. Původní AGP karta získala vazbu na producenty, nevznikl duplicitní percentilem výpočet. První 47/47 běh byl úspěšný; následný přezkum doplnil čtyři konkrétní kontroly návratu kontextu po chybě a zrušení, podzimních 745 hodin a tolerance měřítka. Finálních 51/51 je jediný kanonický výsledek, přípravné případy se znovu nepřičítají.

Vykonaly se původní definice včetně vlastního contextmanageru, callbacku a původních AGP/GS/coverage/TDD/arbitrážních/episode závislostí. Případy ověřily přestupný únor, místní měsíce a 743/745 hodinové intervaly, konec 1. března, rozpracovaný měsíc, první a poslední mez,99/100 bodů, GMI 9/10 pokrytých dnů, osobní vsstandardníTIR, kumulativníTBR, dávkové dny s daty a chyby/zrušení s obnovou kontextu. AGP rozlišilo 7/6 různých dnů, float sloty mobilu a 96 slotové mezery reportu. Starší nekompletní volání hranic skutečně vyvolalo ValueError; současný HTMLcaller obě hranice předává.

SQL se pouze kompilovalo a streamové odpovědi byly umělé předvybrané/sorted řádky. Číselné metody používaly původní kód; přesná coverage 69.9/70 brána měla v jednom cíleném případu výslovného poskytovatele. Wrapper rychlé/fallback cesty měl markerový downstream collector, původní collector se ověřil samostatně. Zóna/čas/loadsource měly explicitní RAM poskytovatele. Původní episode cesta nevyužila chybějící SciPy 3+prepoint větev, blocked seznam zůstal prázdný; žádná instalace či falešná náhrada.

Před převzetím znovu porovnáno 2159 povolených zdrojových textů, žádná přidaná/odstraněná/změněná položka. AppHEAD a 12 ed 529 je jen dříve zaevidovaný plánovací F 9 průzkum, nikoli nasazení. Nebyl proveden skutečný DB/HTTP/auth/roční výkonový test, celý report, produkční executor, telefon/browser nebo klinické převzetí. [AGP](../technika/report-agp-okna.md) · [Historie](../technika/report-historicka-obdobi.md).


<a id="overeni-report-export-tokeny-csv-20261023"></a>
## Vydání a odvolání odkazů, seznam a CSV — 23. října

Přidáno 16 definic a tři stránky, bez nového medicínského vzorce. Zachováno 248 předchozích exportních karet, nyní 264/264 symbolů export_report významově pokryto. Tato úplnost jednoho modulu neznamená provedení celého jádra, HTTP, klinických nebo ostatních částí zakázky. První skutečný úplný běh prošel 60/60. Předběžné syntaktické chyby dokumentačního harnessu se zastavily před kontrolami a nepřičítají se. Žádný aplikační zdroj se neměnil.

Původní DTO/helper/endpointová těla a schémata provedla Pydantic validaci, striktní registry a potvrzení, seznamové stavy i skutečný csv.writer a Starlette body iterator v RAM. Ověřeny False před zápisem, True/None, client max 32 před trimem, neznámý zdroj 422, normalizace, UTC/offsety, localperiod, výpadky doplňkového dotazu, commit/refresh pořadí a pozdější chyba adresy, globální strictless úklid, revoked před expired, opakované odvolání bez druhého auditu, UA 500 a rozdílné CSV typy/filtry včetně podzimní nejednoznačnosti.

SQL se pouze kompilovalo na syntetických nosičích. Žádné WHERE/ORDER/LIMIT/DELETE se neprovedlo v databázi. Add/commit/refresh/rollback/audit/cache invalidace byly explicitní paměťové cíle. Token je nefunkční značka, hash skutečný SHA 256 této značky, veřejná báze example.invalid a TTL 48 explicitní poskytovatel. Skutečný účet, klíč, konfigurace, modelová aplikace či cache se nenačetly. Dekorátory a Query/Depends jsou metadata, nejde o nový HTTP/auth/DI test. Migrace, model a config deklarace se jen četly; nevznikl skutečný token, CSV soubor nebo publikace.

Během kontroly přibyl jediný povolený text: návrh struktury webu čekající na rozhodnutí. Byl přečten a doplněn do manifestu jako plánovací podklad; všech 2159 předchozích sourceSHA tehdy zachováno. Při konečné kontrole už následovala změna navigace webu;61 karet z 22 zdrojů čeká na samostatný přezkum. Všechny newebové zdrojové otisky včetně backendu zůstaly shodné. Převzetí tohoto balíku přijímá backendová těla a neprohlašuje změněný web za ověřený. Není nový release, nasazení, právní či klinické převzetí. [Vydání odkazu](../technika/report-vydani-odkazu.md) · [CSV](../technika/report-csv-presny-kontrakt.md).


<a id="overeni-web2-struktura-034-20261023"></a>
## Struktura webu 2 0.34.0 — 23. října

Přezkum řeší změnu proti předchozímu snímku:5 přidaných/6 odstraněných/20 změněných podkladů,61 dotčených významových karet ve 22 zdrojích.48 aktuálních karet bylo znovu posouzených,13 vyřazených přeneseno do interní historie a 16 nových doplněno. Tři přeuspořádané anonymní callbacky mají výslovný alias zachované události; jejich nové pořadové číslo není nová identita. Starých šest importerových aliasů zůstává zachovaných.

Aktuální vlastní Web 2 AST má 334 definic ve 102 kódových souborech bez parsovací chyby.142 definic patří do 84 pojmenovaných testů v devíti výslovných skupinách;192 má individuální významovou referenci včetně 23 testovacích helperů. Skupiny a aliasy byly úplně porovnané, nic nezůstalo bez přiřazení. Statické stránky a CSS rodiny mají navíc vlastní logické jednotky; nejsou přičítané jako běhové funkce.

70 nových případů tvoří 39 navigačních,17 výstupního kontroloru fragmentů a 14 CSS/markup tvrzení. Použitý původní TypeScript pouze ztratil typové anotace; frontmatter dostal výslovné skutečné exporty vlastních modulů a RAM nosiče režimu/props/url. JSON/glob rozhraní má výslovný poskytovatel tří veřejných metadatových souborů/jejich absence, nikoli skutečný Astro glob. Syntetické schválené stavy se měnily pouze v RAM. Statické šablonové případy mají vlastní druh důkazu, nikoli falešný render.

Kontrolor se importoval bez spuštění jeho CLI a četl 17 vymyšlených HTML stromů vytvořených výhradně v přidělené složce, bez mazání. Potvrzené jsou zákaz cizích hlubokých fragmentů, přesné výjimky, vazba na existenci souboru a výslovné mezery kontroly cílových ID. PostCSS parsoval celý aktuální global.css do 319 pravidel;14 tvrzení porovnalo deklarace a výchozí HTML details, nikoli computed styles nebo délku na telefonu. Před/po se ověřily otisky použitých zdrojů.

Původní helpery testů s OS tmpdir/rekurzivním úklidem ani celý původní balík 84 testů zde nebyly spuštěné. Changelogových 84/84 a mobilní výšky nejsou vlastní nová měření. První příprava navigačního nosiče skončila před výsledky kvůli chybějícímu veřejnému JSON poskytovateli; počítá se jen úplný 39/39 výsledek. Dočasná příprava nástrojů není další aplikovaná kontrola.

Návrh struktury, záznam o schválení, skutečné implementované zdroje a hlášený náhled jsou vedené jako oddělené kroky časové osy. Zjištěný rozdíl: návrh předpokládal rozbalené funkční kapitoly na PC, aktuální šablona nemá open pro žádný viewport. Příručka popisuje skutečné zavřené kapitoly; aplikace ani web se kvůli dokumentaci neopravovaly.

Neproběhl plný Astro build/export, obrazové transformace nebo čtení skutečných fotek/zdravotních dat, prohlížeč/telefon, síť, skutečné účty, e-mail, nasazení nebo klinické/právní převzetí. Změna webových textů o předplatném, licenci či veřejném repu není dokladem jejich skutečné dostupnosti. [Navigace](../technika/web2-navigace.md) · [čtenářský postup](../uzivatel/web2-pruvodce.md) · [nová reference](../reference/web/web2-struktura.md).


<a id="overeni-cgm-trend-rychlost-20261023"></a>
## Historická rychlost CGM a alarmová pojistka — 23. října

Čtyři nové významové karty, dvě výpočtové karty a tři podrobné stránky popisují dvě původní top-level funkce a dva vnitřní helpery.18 starších karet téhož servisního souboru zůstalo beze změny. Aktuální významové pokrytí této oblasti je 22/132; celá servisní třída ani velký synchronizační cyklus tím nejsou převzaté.

43/43 nových případů prošlo hned v prvním úplném běhu skutečného samostatného Dart VM. Těla a pět konstant jsou přesné výřezy původního souboru; nevznikla druhá implementace algoritmu. Očekávání odvozují aritmetické průměry a časové podíly nezávisle, s tolerancí 1 e-10. Vstupy jsou pouze umělé DateTime/hodnoty, runtime adresáře a všechny výstupy uvnitř dokumentace. Otisky zdrojů byly před/po zkontrolované.

Potvrzené jsou rozdíly husté/řídké řady, horní medián nejvýše pěti kladných mezer, ignorování nekladných mezer pouze pro odhad hustoty, první vhodné starší okno, nutných šest versus skutečně dostatečných osm minutových bodů, odstupy 5/15 min, celočíselné sekundy a milisekundová těžiště. Alarmový obal přebírá i známou nulu, při null teprve použije první dvojici s celými minutami; zahrnuté jsou 90 s→1 min a přísná 30 min mez. Negativní syntetické vstupy ukazují chybějící obecnou kontrolu seřazení, absolutního stáří, finiteness a fyziologického pásma uvnitř helperů, nikoli dosažitelnost stejných dat přes všechny producenty.

Čtené volající výslovně připravují časovou a zdrojovou řadu pro pozadí, společnou arbitráž popředí a korekční upozornění DashboardBloc; zde jsou pouze zdrojově navázané. Původní dva Flutter testové soubory byly přečtené, nebyly spuštěné nebo přičtené. Historická single-dataset čísla z komentářů nejsou vlastní nová pozorování. Dostupnost nenull rychlosti neprokazuje zachování celé množiny alarmů ani jejich doručení.

Nevykonal se Flutter, skutečná aplikace/třída/plánovač, senzory, soukromé údaje, plugin, síť, telefon, nasazení nebo klinická validace. [Technický kontext](../technika/cgm-rychlost-trendu.md) · [výpočty a příklady](../medicina/cgm-rychlost.md) · [funkce](../reference/mobile/cgm-rychlost.md).


<a id="overeni-cgm-monitoring-rizeni-20261023"></a>
## Řízení monitorování CGM — 23. října

20 nových významových karet pokrývá rozhodovací/hlášené stavy, výchozí zapnutí, start/stop, obnovu, WorkManagerregistraci a get/set prahů a signal-loss.22 starších karet servisního souboru zůstalo beze změny; nyní 42/132 významových definic. Přibyly dvě stránky a sjednocený čistopis existujícího vysvětlení stavů a návodu upozornění; žádná nová výpočtová karta nebo aplikační oprava.

52/52 nových případů prošlo v prvním úplném běhu samostatného Dart VM. Původní 20 metod a 16 konstant bylo vyříznutých podle zachované inventury. RAM shell dodal preference/cache, zaznamenávající nativní a WorkManager hranice, watchdog a nefunkční session značku. _loadBackendAccessToken není původně vykonaný kód v tomto balíku; jde o výslovný poskytovatel a jeho samostatná definice tím není převzatá.

Ověřené jsou odlišnosti nerozhodnuto/false/true, null diagnostika zdroje, reload oproti cached getterům, session a zachování explicitní volby, pořadí startu a spotřebování značek, ignorovaný nativní bool návrat, částečně provedený start/stop, explicitní uživatelské odzbrojení, kanonické/legacy hodnoty včetně 0/false a dva souběžné požadavky startu bez atomického zámku. Dvě zaznamenané žádosti nejsou důkaz dvou nativních služeb nebo duplicitních notifikací.

Skutečný BackgroundMonitorWatchdog své heartbeat/disarm chyby zachytává; dva uměle vyhazující poskytovatelé v testu ukazují pouze strukturu volajícího při porušení tohoto kontraktu. Neoznačují se za reprodukci reálné dosažitelné watchdog výjimky. Nativní poskytovatel pouze zaznamenal argumenty frekvence/politiky/sítě; skutečný plánovač nic nepřijal ani nespustil.

Související Nastavení, autentizační pořadí a account cleanup byly porovnané ve zdroji. Starší tvrzení čistopisu o poslední instalaci 1.31.2 bylo nahrazené už převzatou maticí vydání 1.34.0+48; původní texty zůstávají v interní historii. Tato oprava dokumentace nepřidává nový telefonní test ani tvrzení o všech alarmových scénářích.

Neproběhl Flutter, skutečné preference/secure storage, plugin, plánovač, síť, telefon, alarmové doručení nebo nasazení. Celé initialize/onStart/sync/telemetry zůstávají samostatným nepřevzatým rozsahem. [Řídicí kontrakt](../technika/cgm-monitoring-rizeni.md) · [význam stavů](../technika/stav-monitorovani-na-pozadi.md) · [reference](../reference/mobile/cgm-monitoring-rizeni.md).


<a id="overeni-cgm-prenos-okna-20261023"></a>
## Přenosová okna CGM, serverový parser a potvrzení položek — 23. října

Devět nových významových karet, dvě stránky a jedna provozní rozhodovací karta doplňují přenosovou část. Předchozích 42 karet téhož souboru zůstalo beze změny, nyní 51/132 významových definic. Celá _bgSyncCGM, její další nested funkce nebo celá třída tím nejsou převzaté.

64/64 nových případů prošlo v prvním úplném běhu samostatného Dart VM. Devět definic a šest konstant jsou původní; navíc se vykonal přesný úzký blok 4102–4179 včetně lokálního doPush. V tomto bloku DateTime.now nahradily výslovné pevné hodiny. Původní fetchhelper používá skutečné hodiny pouze pro syntetické zaznamenané URI; přímé URIpřípady mají explicitní now. HTTP Response je lokální typový nosič, klient/prefs/refresh/telemetrie jsou RAM poskytovatelé, nic se skutečně nespojilo se sítí.

Ověřené jsou strict 15 min překryv, hranice HWM 2 min do budoucna/2 h stáří a 1 h plného průchodu, identity seznamu a položek, neplatné časy, monotónní per-call značky a částečné zápisy. Parser potvrzuje UTC/řetězcové fallbacky a základní přeskočení neplatných položek; negativní chybný source/idempotency typ může po částečné mutaci vrátit 0. Takové tělo porušuje současný typed backendový výstup, nejde o pozorování skutečného serveru.

Serverové pomocné větve potvrdily 200/3 URIvarianty, prázdné okno,401/403 obnovu nejvýše jednou pro dané URI, neúspěšný stav, obecnou výjimku, částečně naplněný seznam a vyčištění LLU před fallbackem. Pushblok potvrdil prázdný výběr bezPOST, request kontrakt, jednu obnovu a retry a chybové/úspěšné statusy; neplatné úspěšnéJSONnemění již zapsané značky.

FIND-D 3-675: platná modelová odpověď 201 s accepted 0/duplicate 0/rejected 1/permanenttrue přesto zaznamenala úspěch a posun HWM. Stejný JSON byl podpůrně validovaný přes dvě přesné původní PydanticDTOtřídy z AST, bez importu backendu. Tato validace se nepřičítá jako 65. případ. Nález popisuje potvrzení položek a další odesílání, nikoli reálné pacientské poškození nebo prokázaný zmeškaný alarm. Zdrojová alarmová část v téže větvi předchází filtru; její skutečné doručení se zde netestovalo.

Žádný Flutter, plný synchronizační cyklus, skutečný backend/auth/DB, klientské úložiště, senzor, telefon nebo nasazení nebyly použité. [Datový průchod a karta](../technika/cgm-prenos-a-okna.md) · [reference](../reference/mobile/cgm-prenos-a-okna.md).


<a id="overeni-cgm-alarm-adaptery-20261023"></a>
## Adaptéry alarmových řad CGM a informace o náhradním zdroji — 23. října

Třináct nových významových karet zahrnuje enum a dva vložené callbacky. V prvním úplném samostatném Dart běhu prošlo 68/68 nových případů. Přesná původní těla používají původní čistou logiku priority a registru; persistence má explicitní nepoužitou hranici v RAM. Místní typ HTTP výjimky dokládá klasifikaci, nikoli chování skutečného klienta. Dřívější parser byl jen závislostí nové kombinace, jeho původní případy se neopakují v počtu.

Případy ověřují hrany 15 minut a budoucí tolerance 2 minut, jednotlivé alarmové cíle, známé identity i kompatibilní neznámou řadu, zachování vstupu, tři čerstvé body, vynechání nedostatečné řady a pořadí zdrojů. Chybové případy rozlišují vrácený kód, synchronní/asynchronní výjimku a selhání diagnostického callbacku. Informační akce ověřují show/none/reset, ponechání příznaku při absenci dat, celé minuty a omezení textového počtu na menší z prahu a 15.

FIND-D 3-676: stejná kontraktově platná syntetická kalibrační položka byla přes původní parser a adaptér vybrána jako běžná řada. Kontrolní přímý RowLike s příznakem ji vyřadil. Přesné dvě DTO třídy odpověď připustily; tato podpůrná validace se nepřičítá jako další případ. Obecný serverový seznam kalibrace nefiltruje. Nebyla použita skutečná data ani zjišťována četnost těchto položek.

V servisním souboru je nyní významově popsaných 64/132 definic; předchozích 51 karet zůstalo beze změny. Přibyly tři provozní rozhodovací karty, celkem 193. Celá `_bgSyncCGM`, skutečné načítání, preference, Android notifikace, Flutter, telefon a klinické ověření se nespouštěly. [Datový průchod a karty](../technika/cgm-alarm-adaptery.md) · [reference](../reference/mobile/cgm-alarm-adaptery.md).

<a id="overeni-web2-menu-035-20261023"></a>
## Menu a rozbalování webu 2 0.35.0 — 23. října

Přezkum pokrývá 16 změněných podkladů webu a nový vlastní skript menu. Z 59 dotčených významových karet je 51 znovu posouzených a osm vyřazených; přibylo 16 nových, výsledkem je 67 aktuálních karet tohoto balíku. Čtyři události přípravy a vykreslení skupin dostaly nové pojmenované identity, protože jejich účel se liší od starých samostatných filtrů a odkazů. Dříve zachovaný callback průvodce a šest importerových aliasů zůstávají výslovně přiřazené; celkem jedenáct aliasů. Staré důkazy se nemění.

Parser zaznamenal 342 vlastních AST definic ve 103 kódových souborech bez chyby. Z toho 142 členů původních testových případů náleží do devíti explicitních skupin; 200 definic má individuální významovou referenci. Stále jde o 84 původních kořenových testů a 58 jejich vnitřních funkcí, nikoli nově vykonaných 84 testů. Další vlastní statické šablony a CSS mají logické jednotky mimo tento AST počet.

V prvních úplných bězích prošlo 35/35 případů navigace a původního menu skriptu s RAM prostředím, 14/14 případů původního výstupního kontroloru a 20/20 statických CSS/markup tvrzení. Původní TS používá odstranění typů, frontmatter původní těla s výslovnými režimy/props/url, původní skript menu explicitní model document/listener/query/contains/closest/focus v paměti. Model neprovádí nativní přepínání details, jeho pojmenované skupiny ani skutečné pořadí fokusu prohlížeče.

Potvrzené jsou skupiny a jejich filtrování, první skupina pro sdílenou cestu, patička, samostatné popisy průvodce a rozdíl pevných čísel menu od přečíslování dostupných kroků. Skript potvrzuje zavření mimo, odkazem a Escape i zachování ostatních kláves. Kontrolor má výjimku data-menu pouze pro cizí fragment: soubor se stále ověřuje, ID ne. Regex nevynucuje skutečný atribut či umístění menu, rozpozná i data-menu-other nebo marker v jiném atributu. CSS AST má 378 pravidel; ověřené deklarace sticky, panelů, rozbalení a mřížek nejsou computed styles.

Předchozích 16 webových textů bylo obnoveno přesnými původními otisky z Git a doložených rozdílů konců řádků. Dočasné přípravy zachytily nutnost rekonstrukce izolovaného CR; nejde o aplikované testy či opravy aplikace. Changelogové hlášení 84/84, nasazení náhledu a výšky mobilu nejsou vlastní nové výsledky. Celý Astro build, původní testový balík s OS tmpdir/úklidem, prohlížeč, telefon, síť, e-mail a nasazení se nespouštěly.

Novější rozhodnutí o variantě Zobrazit víc/Skrýt nahrazuje dřívější návrhový předpoklad automaticky rozbalených funkcí na PC. Nález FIND-D3-674 je tím vedený jako nahrazený novým návrhem, nikoli jako klinická vada či vlastní oprava aplikace. [Současný postup](../uzivatel/web2-pruvodce.md) · [technický kontext](../technika/web2-navigace.md) · [nová reference](../reference/web/web2-menu.md).

<a id="overeni-cgm-provozni-stav-20261023"></a>
## Provozní stav CGM a nositelné záměry — 23. října 2026

Přesné vybrané původní Dart funkce a BgMonitorHealth prošly 75/75 nových případů, včetně původního shared parseru a enumu jako závislostí. Ověřeno rozlišení cyklu a měření, monotónní měřicí čas, částečné chyby zápisů, samostatný pokus o telemetrii, zachování chyby při fallbacku, foreground push pouze s timestampem, DTO predikáty a fail-open záměry dvou informativních wearable hlášení. Předvolby/cache, nativní running a telemetrie byly RAM poskytovateli; originální celé pluginy, síť, secure storage, zařízení ani doručení alarmu se nevykonaly. DateTime.now je původní a futuretesty používají minutové rezervy, nikoli přesné runtime ověření rovnosti hranice. [Výklad](../technika/cgm-provozni-stav.md) a [reference 18 definic](../reference/mobile/cgm-provozni-stav.md).

<a id="overeni-cgm-cache-opravneni-20261023"></a>
## Cache oprávnění CGM — 23. října 2026

59/59 nových případů původních osmi metod včetně dvou callbacků ověřilo true/false/neznámo, nezávislé tři sondy, veřejné read/request obaly, startovní DND stav, obnovu runtime/HC bez změny DND, původní pětisekundový HC timeout a částečný zápis. Původní reporterové cache helpery a DND/HC modely jsou podpůrné závislosti. RAM poskytovatelé nahradili skutečný systém oprávnění, GetIt/HC a prefs; žádný dialog, nativní HC, síť, telefon nebo skutečné alarmové doručení se neprováděly. [Výklad](../technika/cgm-cache-opravneni.md), [reference](../reference/mobile/cgm-cache-opravneni.md).

<a id="overeni-cgm-tep-sestaveni-20261023"></a>
## Sestavení tepu a testovací zpráva — 23. října 2026

31/31 nových případů přesných čtyř původních těl včetně tří lokálních helperů ověřilo nullable položky, typovaná metadata, nezávislé časy, alarmové bool bez domyšlených defaultů, cache/reload, force předání, oddělené flush/report ochrany a parametry testovací zprávy. Originální Snapshot a gettery jsou podpůrné. RAM poskytovatelé nahradili skutečný reporter/HTTP, telemetrii, nativní running, zařízení a oznámení. Testy neověřují časové brzdy/single-flight reportéru, skutečné doručení, telefon nebo klinický výsledek. Přípravný nosič před doplněním dvou původních podpůrných metod nekompiloval; tato chyba přípravy nemá aplikační případ ani kanonický výsledek. [Výklad](../technika/cgm-tep-sestaveni.md), [reference](../reference/mobile/cgm-tep-sestaveni.md).

<a id="overeni-monitor-heartbeat-watchdog-20261023"></a>
## Provozní reportér a watchdog —23. října 2026

101/101 nových izolovaných případů původních reportérových a watchdog tříd s arm helperem ověřilo časové brány, otisk, payload/UTC, tokenové a HTTP hranice, původní 8 s timeout, nejnovější force při souběhu, interval 300–86400 s, částečné zápisy a 45/25 min plánování. Oba HTTP klienti, secure storage, prefs a gateway jsou RAM; nepoužila se síť, skutečné tokeny, budíky, telefon nebo skutečná zdravotní data. Šest kontrol přesného Pydantic schématu podporuje kontraktní závěry a nevytváří druhé započtení Dart případů. Dřívější cachePermissions/cacheRuntimePermissions případy se neopakovaly. [Reportér](../technika/monitor-heartbeat-reporter.md), [watchdog](../technika/monitor-watchdog.md) a jejich úplné významové reference mají oddělené meze od klinické či fyzické zkoušky.

<a id="overeni-cgm-pristup-a-llu-20261023"></a>
## Přístup CGM a LLU —23. října 2026

55/55 nových případů přesných čtyř původních metod s podpůrným _readSecure ověřilo hlavičky, rozlišení chyb, secure/legacy migraci, finally výjimky a neověřený bool úklidu, LLU stav odpovědi/region/dva pokusy/částečný token-account zápis a původní 15 s timeout. SHA 256 používá skutečnou zkopírovanou crypto 3.0.7 a nezávislé hashlib očekávání. Všechny efekty jsou RAM bez skutečného trezoru, účtu, sítě nebo telefonu. Zdrojový kontrakt shared_preferences 2.5.5 vysvětluje rozdíl cache/perzistence; fixture neprokazuje skutečný obsah nativní cache po poruše. Abbott časový wrapper má pouze zdrojový přezkum a parser se zde nereplikoval. [Výklad](../technika/cgm-pristup-a-llu.md), [reference](../reference/mobile/cgm-pristup-a-llu.md).


<a id="overeni-cgm-pripominky-a-kontroly-20261023"></a>
## Připomínky a samostatné kontroly CGM —23.10.2026

104/104 nových případů původních 12 vybraných metod s RAM cache/podkladovou mapou a výslovnými hranicemi ověřilo denní čas a odložení,3 minutovou přednost přesného budíku, sérii/histId, nárok a částečné zápisy, rozdíl show a potlačené chyby historie, čtyři nezávislé kroky dorovnání, signal-loss a 30 minutový cooldown, log s původním 8 s timeoutem, mapování tipů a informační kanál. Původní wrapper historie měl nezkrácený 3 s timeout. Osm scheduler helperů a dayKey byly původní podpůrný kód; jejich celá modulová reference tím nevzniká. Produkční cancel/pending převádějí běžné chyby jinak než úmyslně vyhazující strukturální fixture; rozsah je vyznačený. Neproběhl skutečný plán, Android kanál, token, účet, síť, telefon ani klinický test. [Výklad](../technika/cgm-pripominky-a-kontroly.md), [reference](../reference/mobile/cgm-pripominky-a-kontroly.md).


<a id="overeni-cgm-zivotni-cyklus-20261023"></a>
## Životní cyklus CGM — 23.10.2026

66/66 nových případů původního dispatcheru, initialize a _onStart včetně pěti callbacků prošlo s RAM pluginy/službou a ručně vyvolávanými uloženými ticky. Původní isMonitoringOn a NazvyKanalu byly podpůrné. Třída a soukromý konstruktor mají zdrojový přezkum. Ověřeno pořadí kanálů a konfigurace, chybové hranice přípravy, guard při vypnutí versus poruše, 5 min/60 s callbacky, 11 min brána FGS tepu a kontrola zapnutí před reloadem ve WM. Časové případy mají široké odstupy; nejde o přesnou runtime rovnost hranic. Žádný skutečný OS timer, služba, WorkManager job, release build, CGM síť, účet nebo telefon se nespouštěl. [Výklad](../technika/cgm-zivotni-cyklus.md), [reference](../reference/mobile/cgm-zivotni-cyklus.md).


<a id="overeni-cgm-synchronizace-celek-20261023"></a>
## Celá orchestrace CGM — 23.10.2026

81/81 nových případů vykonalo celé původní _bgSyncCGM se všemi vnořenými funkcemi a dvanácti původními podpůrnými helpery. Další 2/2 případy samostatně ověřily vstup druhého průchodu po logickém vypršení 120 s lease, zatímco první čekal na ACK. Nešlo o skutečných 121 s prodlevy nebo nativní souběh. Původní 15 s timeout grafu se nezkracoval a v příslušném scénáři vypršel; původní 8 s ACK nebyl měněn. Síť/secure/prefs a navazující algoritmy měly výslovné RAM hranice; řízený DateTime předával parsování a aritmetiku Dart core a měnil pouze now. Pět nových významových karet a dva připnuté callback aliasy dokončují tento soubor na 132/132 definic. Nejde o celý mobil, zařízení nebo klinickou validaci. První přípravná kompilace doplnila chybějící typ ClientException a dvě původní mapovací metody před úplným během; chyba nebyla změnou aplikace ani dalším započteným runtime případem. [Celý tok](../technika/cgm-synchronizace-celek.md), [navazující upozornění](../technika/cgm-navazujici-upozorneni.md), [reference](../reference/mobile/cgm-synchronizace-celek.md).


<a id="overeni-presne-budiky-20261023"></a>
## Společný plánovač přesných budíků — 23.10.2026

41/41 nových případů původního celého exact_alarm_scheduler.dart s RAM pluginem, UI parametry a předvolbami ověřilo specifikaci, převod a kopii payloadu, chybové výsledky gateway, skutečný UTC převod původní timezone 0.9.4, parsování série a další nárokové hranice. Čtrnáct souborů knihovny včetně licence a metadat je soukromě připnutých otisky; neproběhla instalace ani inicializace databáze pásem. Nové karty pokrývají 35/35 definic; abstraktní smlouvy a uvedené zdrojové obaly se nevydávají za vykonané metody. Předchozích 104 případů denních připomínek dokládá osm podpůrných helperů odkazem a nepřičítá se znovu. Místní zdroj notifikačního pluginu doplňuje význam jeho plánovací cache; skutečný OS budík, Flutter render, zvuk, telefon nebo klinický případ se nezkoušely. [Výklad](../technika/presne-budiky.md), [reference](../reference/mobile/presne-budiky.md).


<a id="overeni-historie-klepnuti-20261023"></a>
## Historie a klepnutí na oznámení — 23.10.2026

77/77 nových izolovaných případů vykonalo původní celý NotificationCenter s výslovnými RAM preferencemi, pluginem, notifierem a stylem. Řízený now umožnil přesnou rovnost 10 min TTL a epochové konstruktory delegovaly do Dart core. Původní 3 s timeout skutečně uplynul; následné dokončení původního zápisu se neodvozuje jen z komentáře. Tři nezávislé RAM cache nad společným úložištěm ukázaly ztrátu dvou souběžných nových řádků ze tří; není to četnost skutečného závodu isolatů. Přibylo 25 významových karet, tři dřívější zůstaly zachované, takže soubor má 28/28 definic. UI volající a úklid účtu byly přečtené ve zdroji; nebyl proveden nový Flutter render, OS notifikace, účet, síť, telefon nebo klinická kontrola. [Výklad](../technika/historie-a-klepnuti.md), [reference](../reference/mobile/historie-a-klepnuti.md).


<a id="overeni-denni-pripominka-plan-20261023"></a>
## Plán a zrušení denní připomínky — 23.10.2026

64/64 nových případů přesných vybraných původních těl pokrylo 21 z 50 definic služby denní připomínky: kalendář, snooze, formátování, texty, snapshot a čisté rozhodnutí o zrušení. Skutečný Dart DateTime v místním Windows pásmu Praha zachoval testovanou hodinu 08:00 přes jarní 23 hodinový i podzimní 25 hodinový den. Budoucí odložení může vytvořit nespořádanou nebo duplicitní sérii; jde o výsledek helperu, nikoli nově pozorované doručení Androidem. RAM preference a nosič specifikace nenahrazují celý stavový modul. Zbývajících 29 definic pokračuje; telefon, DAO, skutečné budíky a klinické použití se nezkoušely. [Výklad](../technika/denni-pripominka-plan.md), [reference](../reference/mobile/denni-pripominka-plan.md), [postup pro uživatele](../uzivatel/denni-pripominka-davky.md).


<a id="overeni-garmin-server-cifernik-20261023"></a>
## Serverová řada a delta ciferníku — 23.10.2026

64 nových případů tvoří 59 kontrol přesných původních modelů/helperů/celého builderu s RAM vnějšími službami a projektovým Pydantic 2.6.3, čtyři kontroly původního repository SQL s SQLAlchemy 2.0.28/SQLite:memory a jeden případ složení vrácených řádků s grafovým helperem. Přípravný běh stejných 59 scénářů s jinou knihovnou se nepřičítá podruhé. Limit 200 napříč dvěma minutovými zdroji prokazatelně zkrátil syntetický graf na 21 vyplněných oken a 15 úvodních null.

Nových pět běhových/modelových definic má reference a 22 definic původní pytest suite má samostatný **zdrojový** přezkum. Jejích 13 testů nebylo spuštěno. Tři původní změněné definice a Settings mají tematickou kontrolu, 53 nezměněných routerových a osm konfiguračních definic mají samostatné porovnání AST. Aktualizace dvou komponent schématu používá skutečný Pydantic/FastAPI bez importu aplikace; starší nedotčené komponenty se neregenerují. [Výklad a omezení](../technika/garmin-cifernik-server.md), [reference](../reference/backend/garmin-cifernik-server.md). Žádné skutečné .env, účet, PostgreSQL, síť, hodinky nebo klinické použití.

Přezkum Face 0.1.0 zahrnuje všech 62 zdrojových definic, čtyři konfigurace a sestavovací skript s pěti funkcemi. Nových 7/7 skutečně vykonalo původní Python tvrzení nad zmrazeným zdrojem widgetu 1.29.1. Nejde o Monkey C runtime, SDK, paměť, callbacky, nativní zobrazení nebo zařízení. Datovaný build a majitelovo hlášení instalace jsou samostatné převzaté doklady; původní 45 běhové/8 konfigurační karty odstraněných sond jsou mimo aktivní inventář.

Nových 29 případů Dexcom časování zahrnuje 8 původních časových testů, 7 hranic výpočtu, 4 původní SQL/složení, 9 celých smyčkových scénářů a 1 kontrolované porovnání vlivu neaktivního účtu. Původní 28 se pro rozšíření neopakovalo. SQLAlchemy 2.0.28/SQLite v paměti a 10 sloupců syntetických nosičů ověřují konkrétní dotazy; cloud, klíče, souhlas, zámek, registry, čas a čekání jsou výslovné RAM efekty. Nejde o skutečné účty, připojení nebo měření provozní četnosti.

Nových 22 případů bolusu zahrnuje čtyři původní testy, osm dalších SQL hranic, osm celých nových větví builderu a dvě modelové/serializační kontroly. Všechna ověřovací tvrzení byla vyhodnocena a výsledek uložen; proces poté skončil chybou při nepovinném zápisu SQL parametrů obsahujících datetime. Interní evidence přiznává nezachovaný SQL trace a doplnění metadat bez nového vykonání testů. Výsledek zůstal beze změny. PostgreSQL, skutečné endpointy, konfigurace, účty nebo zařízení nebyly spuštěné.

Widget 1.30/Face 0.2 doplňuje dva nové helpery, deset přezkoumaných změněných deklarací a 61 lexikálně shodných definic; oba manifesty se liší pouze verzí. Nově porovnáno 12 celých PRG otisků s datovanými prefixy. Tento zdrojový/artefaktový balík nepřidává vykonané aplikační případy a nepřehrává dřívější Python pojistky nad 1.29.1. Majitelovo nové hlášení instalace je oddělený projektový důkaz.

Dohled 1.17.3 doplňuje 3 nové případy: dva původní W-CIF 2 testy/helper a původní widgetový verdikt 1.30.0→unknown. Všech 16 funkcí má shodné AST a celý modul jen dvě změněné konstanty/nový řádek 1.45.0. Starých 5 případů 1.17.2 nebylo znovu prováděno. Nejde o skutečný backend/dohled, šablony, pacientské zprávy nebo hodinky.

<a id="overeni-web2-obsah037-20261023"></a>
## Web 2: obsah 0.35.1 až 0.37

Šest přesných předchozích zdrojů bylo rekonstruováno podle SHA karet. Pět nových Astro zdrojů prošlo skutečným parserem, čtyři callbacky SCim jsou AST shodné; ostatní čtyři soubory nemají vlastní funkce a mají logické karty. PostCSS 378→374 pravidel a 30 změněných skupin je úplně přiřazeno existujícím rodinám 21/5/4.

Nových 13/13 zdrojových kontraktů se dělí na sedm Astro strukturálních a šest CSS deklarací. Žádný dříve přijatý případ se neopakoval; první přípravný guard pro výběr CTA selhal ještě před prvním tvrzením kvůli příliš široké třídě a byl zpřesněn na hero. Původní pokus je zachovaný. Null v JSON poli při CSS kontrole znamená chybějící deklaraci přesného selektoru, ne computed CSS null. Neběžel build/SSR/browser/DOM, obrázky, síť, formulář nebo medicínská, právní či poskytovatelova validace textu. [Výklad a vazby](../technika/web2-obsah037.md).

<a id="overeni-deploy-spolecne-20261023"></a>
## Nasazovací skript a společné SSH helpery

Skutečný PowerShell parser určil hranice 21 funkcí a devíti scriptblock callbacků v přesných starých i aktuálních kopiích. Tokenové porovnání odstranilo komentáře, pozice a konce řádků, zachovalo hodnoty tokenů/řetězců. Dvacet funkcí je shodných, změněný je Get-NecistaPrace; celý deploy se liší jen přidaným varováním dokumentace a celý společný soubor jen příslušnou funkcí. Osmnáct chybných lexikálních identit má výslovný alias na správnou funkci; nejde o přejmenování programu. Výklad 37 položek zahrnuje devět vlastních callbacků a sedm řídicích/vložených logických částí.

Nových **30/30** případů: 14 třídění cest G3, pět hranic dosazování šablony, pět hranic nosiče exitcode, pět rozhodnutí G4 a jeden rozdíl G3 proti dvěma původním postcommit AST řezům. Funkce se vybraly z původního textu bez celého dot-source. Git i zastavení mají výslovné RAM náhrady. Šablona obsahující doslovné $() se nikdy nespustila v shellu. První nepřijatý pokus měl chybný typ očekávané záporné hodnoty v ověřovacím kódu; zachovaný, opravený výsledek se počítá jednou. Předchozí Get-Sekce/G5 případy se neopakovaly.

Přejmenování z výjimky do backendu zůstalo zařazené podle původní cesty. Samostatná postcommit kontrola naopak ponechala novou dokumentaci a RAM zastavení se aktivovalo. Jsou to doložené podmíněné výsledky nad syntetickým výstupem, nikoli pozorované přejmenování, skutečný závod souběžných session nebo chybné nasazení. V těchto izolovaných případech neběžel skutečný Git/SSH/deploy, Bash, kontejner, konfigurace, klíč, záloha, skutečná DB, log, seed, síť nebo zařízení. Mimo ně se historie a konkrétní zdrojové blob pouze četly pomocí Gitu. PowerShell 7 není sám důkaz kompatibility všech větví ve Windows PowerShellu 5.1. [Návod](../provoz/nasazeni-backendu.md) · [reference](../reference/provoz/deploy-ssh.md).

<a id="overeni-zbyla-delta-20261023"></a>
## Zbývající zdrojová delta: otevřený widget, dohledový obal a metadata

Sedm původních manifestových SHA bylo přesně dohledaných v čtených Git blobech, včetně výslovné normalizace CRLF tam, kde byla potřebná. Starý manifest či lexikální inventář nebyl předchozí významovou referencí. Nových 80 individuálních významů pokrývá 67 MC deklarací, šest skutečných PowerShell funkcí, čtyři řídicí části, dvě Python konstanty a jeden ignore soubor; jde o pět nových významově zpracovaných zdrojů. Dva changelogy jsou časové podklady, nikoli zdrojové funkce.

MC používá vyvážený lexer s maskováním komentářů/literálů při hledání hranic a s uchováním hodnot při porovnání. Dvě změněné staré metody a jejich kontejnery, 62 shodných deklarací a jeden nový bolusový helper mají vlastní výklad. Není to Monkey C compiler AST, SDK nebo nativní běh. Skutečný PowerShell parser našel šest funkcí/žádný callback, všechny funkce tokenově shodné; řídicí tělo má nový text dokumentační výjimky. Python build_info se jen parsoval na dva pevné literály, aplikace/config se neimportovaly.

**Nových vykonaných případů je 0.** Dvě rozhodovací karty a jejich ilustrace jsou zdrojový rozbor, nikoli nativně vykonané testy. Všechna dříve přijatá výsledková JSON a celý registr vykonaných ověření zůstávají byte beze změny; žádný Get-NecistaPrace30, Get-Sekce/G5 nebo starší Garmin případ se neopakoval. Neběžel build, simulátor, zařízení, skutečná DB, síť aplikace, SSH, deploy, konfigurace, klíče, logy nebo fotografie. Git se používal pouze pro čtení historie/zdroje.

Zdrojový nález neplatné AppSettings rady je v aktuálně dosažitelné kreslicí větvi; nepředstírá pozorování obrazovky na hodinkách. U bolusu je přesně popsána závislost widgetu na IOB a odlišná fetched brána Face, u statistik stáří odpovědi, u resetu omezené první okno. Starý pending-build text je časově podřízen pozdějším datovaným buildovým a instalačním projektovým záznamům; neodvozuje se vlastní zkouška bolusu/AOD s živými daty.

[Postupy](../uzivatel/garmin-otevreny-widget.md) · [Technické karty](../technika/garmin-otevreny-widget.md) · [Nasazení dohledu](../provoz/nasazeni-dohledu.md) · [Reference](../reference/garmin/otevreny-widget-obrazovka.md).

<a id="overeni-denni-pripominka-stav-20261024"></a>
## Stavové cesty denní připomínky — 24.10.2026

45/45 nových scénářů vykonalo 13 přesných původních stavových metod a tři vnořené callbacky s RAM preferencemi, gateway, historií a DAO poskytovatelem. Původní ExactAlarmScheduler a 16 plánovacích helperů byly podpůrné závislosti; dřívějších 64 ani jiné kanonické případy se nepřehrály či nepřičetly. Konstruktor, bezpečné obaly, skutečné Drift SQL, GetIt, startup a diagnostika zůstávají zdrojové. Původní DAO projekce běžela nad syntetickými řádky; inkluzivní SQL hranice, deleted filtr a pořadí byly čtené ze zdroje, nikoli provedené proti DB.

Nové scénáře rozlišují shodné místní markery od skutečného dotazu na pending, force se známým/neznámým seznamem, dílčí selhání nasazení, změnu účtu během RAM požadavku, doplnění evidence před přepsáním markeru,3min toleranci, nároky, editaci a prostřik, staré save/snooze a chybové informační větve. Poskytovatel historie respektuje skutečný catch NotificationCenter.record; nepředstírá propagovanou chybu z této metody. Nejde o skutečný souběh isolate, native alarm, oprávnění, zařízení, reálné pacientské preference nebo klinické převzetí. [Výklad](../technika/denni-pripominka-stav.md) a [reference 30 položek](../reference/mobile/denni-pripominka-stav.md) uvádějí přesný druh důkazu.

<a id="overeni-fronta-notifikaci-20261024"></a>
## Fronta plánovaných oznámení — 24.10.2026

35/35 nových scénářů vykonalo původní celý scheduled_notification_queue.dart po odstranění importních řádků a navázání výslovných RAM poskytovatelů. Podpůrně se použily původní ExactAlarmScheduler/ArmedOccurrence; starší sady se nepřehrály. Všech 25 definic má významový popis,20 se nově vykonalo. Zdrojové zůstávají odpovědnosti obou tříd, soukromý konstruktor fronty, wasFired a cancel.removeWhere, protože rodič cancel měl v této sadě prázdný seznam.

Preference mají výslovnou RAM cache a oddělený podklad podle přečtené smlouvy skutečné legacy závislosti 2.5.5. Samotná knihovna ani platforma se v nosiči nevykonaly. Podmíněné přepsání nové položky se ověřilo v původním helperu, v celém drain během RAM show a v migračním reconcile; kontrolní reload ji zachoval. Nejde o skutečný cross-isolate souběh, telefonní ztrátu oznámení nebo klinický incident. Obecná vypnutá splatná položka sama nevolá cancel; konkrétní současný pizza přepínač ho však výslovně volá, takže není doložena takto zjednodušená UI vada. [Technický výklad](../technika/fronta-planovanych-oznameni.md) a [reference](../reference/mobile/fronta-planovanych-oznameni.md) rozlišují důkazy.

<a id="overeni-garmin-zivotni-cyklus-20261024"></a>
## Životní cyklus Garmin widgetu — 24.10.2026

41 individuálních významových karet čtyř souborů: WidgetApp 11, Delegate 16, Fetcher 6 a PairPoll 8. Vyvážený deklarativní lexer se skutečnými stringy/komentáři v ochranné masce zachoval všech 41 původních ID; není Monkey C compiler AST nebo typecheck. Přečtené vazby zahrnují hlavní view, Current generaci/časové helpery, Pairing cooldown/callback a počáteční background razítko. Manifest minAPI5.0.0 je autoritou proti neaktuálnímu komentáři 3.2; starý obecný komentář o zákazu glance sítě se nepřevzal.

Nové čtyři pravidlové karty mají pouze zdrojově odvozené ilustrace. API smlouvy byly porovnané s primární dokumentací Garmin Background a Timer; nejde o měření na zařízení, SDK build, vykonaný Monkey C, skutečnou registraci, síť nebo úložiště. Nepřibyl žádný kanonický runtime případ a všechny předchozí výsledky zůstávají beze změny. [Výklad](../technika/garmin-zivotni-cyklus.md) · [Reference 41 položek](../reference/garmin/zivotni-cyklus.md).

<a id="overeni-garmin-parovani-klient-20261024"></a>
## Párovací klient Garmin — 24.10.2026

54 individuálních karet ze dvou souborů: Pairing 43 a PairingFg 11, z toho čtyři kontejnery a 50 metod. Vyvážená lexikální inventura zachovala všech 54 původních ID. Přečtené vazby zahrnují plnou view, potvrzovací delegát, ticker, Diag.unpair, čtyři InfoFg resety, current generaci a serverový router. Podpůrné čtení není převzetím všech ostatních deklarací těchto souborů.

Šest nových pravidlových karet popisuje normalizaci kódu, čekání a aktivaci tokenu, request brány, opravnou kontrolu, identifikátor instalace a četnost zápisu zprávy. Jde o zdrojově odvozené ilustrace; nebyl vykonán Monkey C, nativní build, skutečná storage, síť, token, účet nebo zařízení. Primární Garmin Math API poskytuje kontext pseudonáhodného generátoru, nikoli důkaz kryptografické entropie. Nepřibyl žádný kanonický aplikační případ; předchozí výsledky zůstávají beze změny.

Současně je opraven počet kritických položek v popisu current cache z osmi na devět podle devíti původních volání _putIfOk v _store200. Dřívější odstavcový seznam již uváděl devět správně; upravena je tabulka a diagram. Změna je pouze v dokumentaci a nepřepisuje původní důkazní výsledky. [Výklad](../technika/garmin-parovani-klient.md) · [Reference 54 položek](../reference/garmin/parovani-klient.md).

<a id="overeni-garmin-zobrazeni-20261024"></a>
## Stavy a vykreslení Garminu — 24.10.2026

74 individuálních zdrojových karet čtyř souborů: Info 23, GlanceView/Net 12, Draw 15 a DrawFg 24; pět kontejnerů a 69 metod. Úzký vyvážený lexer zachoval všech 74 původních ID, není Monkey C compiler AST nebo typecheck. Přečteny všechny primární kódové větve a potřební volající i Current/Pairing kontrakty. Podpůrné čtení nepřebírá ostatní dosud nepopsané deklarace.

Dvanáct pravidlových karet zachycuje freshness snapshot, IOB text a vynechání, dvě síťové brány náhledu, diagnostiku kreslení, viditelnost párovací zprávy, barvy, trendový polygon, formát čísel, fonty/čárku, řádkové rozložení, graf a kulatý okraj. Všechny nové příklady jsou odvozené ze zdroje, nikoli vykonané Monkey C nebo změřený obraz. API kontext byl přečten u primárních Garmin GlanceView, Graphics.Dc, Lang.Float a Communications. Neproběhl build, nativní běh, skutečná síť/storage/token/účet/zařízení, měření energie nebo klinické převzetí. Žádné nové kanonické aplikační případy. [Výklad](../technika/garmin-zobrazeni.md) · [Reference](../reference/garmin/zobrazeni.md).

<a id="overeni-garmin-sber-fronta-kurzory-20261024"></a>
## Sběr, fronta a kurzory Garminu — 24.10.2026

35 individuálních zdrojových karet: Cursors 8, Samples 10 a Queue 17, tři moduly a 32 metod. Úzký vyvážený lexer zachoval všech 35 původních ID, není compiler AST nebo typecheck. Přečteny všechny primární kódové větve a konkrétní background volající, InfoFg resety a serverový receive_batch. Toto podpůrné čtení není převzetí všech jejich zbývajících deklarací nebo nový běh backendové sady.

Osm pravidlových karet vykládá kurzory/readFrom, historické okno/iteraci, denní snapshot, paměťovou kapacitu, lokální postup po save, váženou dávku, odebrání po HTTP a recovery stage. Ilustrace jsou odvozené ze zdroje, nikoli vykonaný Monkey C, skutečné senzorové/úložné/síťové operace, OOM nebo měření hodinek. Primární Garmin SensorHistory, ActivityMonitor.Info, UserProfile.Profile a System.Stats byly přečtené pro API kontext. Žádné nové kanonické aplikační případy nebo klinické převzetí. [Výklad](../technika/garmin-sber-fronta-kurzory.md) · [Reference](../reference/garmin/sber-fronta-kurzory.md).

<a id="overeni-garmin-aktivity-pozadi-20261024"></a>
## Aktivity a pozadí Garminu — 24.10.2026

45 individuálních zdrojových karet: Activities 26 a Background 19, dva kontejnery a 43 metod. Úzký vyvážený lexer zachoval všech 45 původních ID, není compiler AST nebo typecheck. Oba primární kódy i konkrétní podpůrné vazby byly přečtené. Devět pravidlových karet odlišuje kadenci skenu, validaci entry, události/podtyp, activity frontu, temporal brány, odklad dávky, batch odpověď, current/ukončení a chybové stopy.

Všechny nové ilustrace jsou zdrojové; neproběhl Monkey C runtime, nativní build, skutečná aktivita/historie/storage/token/síť/zařízení, měření energie nebo klinické převzetí. Primární Garmin UserProfile/UserActivity/iterator, ServiceDelegate a Background upřesňují API kontext. Poznámka o numerickém testu vzdálenosti nahrazuje příliš absolutní starší formulaci, nepředstavuje nové měření rychlosti. Žádné nové kanonické aplikační případy. [Výklad](../technika/garmin-aktivity-pozadi.md) · [Reference](../reference/garmin/aktivity-pozadi.md).

<a id="overeni-garmin-diagnostika-sonda-20261024"></a>
## Diagnostika a sonda Garminu — 24.10.2026

47 individuálních zdrojových karet: Diag 41 a Probe 6, dva moduly a 45 metod. Úzký vyvážený lexer zachoval všech 47 původních ID, není compiler AST nebo typecheck. Celá primární těla a konkrétní WidgetView vazby byly přečtené. Deset pravidlových karet vysvětluje spojení, chyby, prázdné stavy, sondu, přesahy, zdraví aplikace, měřiče, vstupy zařízení a resety.

Doplněno 16 UI vazeb nativních stránek 4–19 a jejich přesné zdrojové ASCII popisky, jeden uživatelský návod a 16 plánovaných mediálních scénářů bez souborů. Nejde o pořízené obrázky nebo nativní průchody. FIND-D3-704 je zdrojový rozpor absolutních UI textů s omezenými diagnostickými podklady; nepozorovala se skutečná ztráta údajů nebo klinická událost. Žádný vykonaný Monkey C, build, sonda, storage, reset, skutečná síť/token/zařízení, měření energie nebo klinické převzetí. Původní kanonické aplikační výsledky se neopakují ani nezvyšují. [Technický výklad](../technika/garmin-diagnostika-sonda.md) · [Návod](../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../media/garmin-diagnostika.md).

<a id="overeni-web-delta-20261024"></a>
## Zdrojový přezkum webu označeného 0.38.0

Obsah 0.38.0 ze čtrnácti přezkoumaných souborů odpovídá dřívějšímu uloženému commitu. Navazující uložený zdroj 0.38.1 zahrnuje sedm dalších změn: čtyři package/lock soubory, shell místního CI a dva vývojové záznamy. Současný kód používá: verzně omezený override, metadata dev/libc a instalaci přes npm10.9.2. [Úplný místní CI postup](../reference/web/lokalni-ci.md) vysvětluje rozdíl mezi archivovaným kódem a současným řídicím skriptem. Nasazení ani nové sestavení webu nebylo při této revizi ověřováno. Přesnou identitu snímku uchovává interní evidence; starší runtime výsledky zůstávají důkazem svých původních snímků.

Aktualizováno bylo 24 stávajících významových záznamů. Šestnáct již evidovaných rozsahů funkcí zůstalo přesně stejných při sjednocení zakončení řádků, osm logických a konfiguračních jednotek má výklad změněného obsahu. Text o ciferníku a výběr jeho dlaždice jsou synchronní. Package/lock konfigurace je popsána samostatně v interním provozním přehledu webu2, který tato dokumentace nepopisuje; přezkum není instalací balíčků ani hodnocením jejich bezpečnosti.

Historické výsledky uváděné changelogem se nestaly novými vykonanými případy. Parsery, build, prohlížeč, screenshoty, hosting a nasazení se kvůli této deltě nespouštěly. Původní testové výsledky platí pouze pro své doložené snímky.
