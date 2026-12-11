# Profil a datované zdravotní záznamy

**Výpočtová identita:** `CALC-PROFILE-LATEST-COPY` — Poslední historická hodnota v profilu a její podmíněné vymazání.

[Technika](README.md) · [Návod](../uzivatel/profil-a-mereni.md) · [API](../api/profil-a-mereni.md) · [Reference](../reference/backend/profil-a-mereni.md) · [Laboratoř](laboratore-a-dokumenty.md)

Vlastník: backend a mobil. Dokumentovaný stav: [pracovní strom z 9. října 2026](../zmeny/vydani.md). Tři serverové moduly byly přečteny celé; 115 kontrol vykonalo původní schémata, handlery a SQL nad vymyšlenou databází v paměti. Mobilní volání níže byla přečtena; skutečný telefon se při tvorbě dokumentace neověřoval.

## Aktuální demografické rozšíření backendu

Zdroj z 25. října 2026 přidává dobrovolné pohlaví a stav těhotenství. [Samostatný výklad API, polí a výzkumných bran](profil-demografie-a-validace.md) doplňuje zdejší původní profilový tok. Starších 115 izolovaných kontrol má zachované původní SHA a náhrady závislostí; nová demografie jimi nebyla spuštěna. Zdrojová přítomnost migrace 0106 není doklad nasazení a platnost sestavy dál určuje [matice vydání](../zmeny/vydani.md).

## Tři různé způsoby uložení

Profil drží jednu současnou hodnotu váhy a jednu dvojici HbA1c/datum. Historie hba1c_readings a weight_readings drží datované body s vlastním identifikátorem, klíčem opakování a příznakem smazání. Obecná laboratorní karta používá lab_results a tyto dvě cesty automaticky nesjednocuje. Tlak je samostatná historie blood_pressure_readings a nevytváří kopii v profilu.

PUT tohoto routeru mění profil; globální K9 before_flush může současně přidat historii sledovaných parametrů do stejné serverové transakce. Samotný handler nevytváří datovaný bod váhy nebo HbA1c. Mobilní formulář však kromě PUT může zapsat nový bod do místní historie. Nelze tedy účinky tohoto formuláře odvozovat pouze z jednoho serverového handleru. Všechny serverové dotazy používají aktuálního vlastníka; hodnota id sama neopravňuje k práci s cizím záznamem.

## Jak historie mění profil

Po novém vložení, opravě a smazání HbA1c/váhy server vybere nejnovější nesmazaný bod podle measured_at. Pokud takový bod existuje, zkopíruje jeho hodnotu do profilu, u HbA1c také datum. Může přitom založit chybějící profil. Při shodném čase nejsou předepsána pravidla pořadí podle id.

To se provádí i po vložení staršího bodu. Příklad: v historii je nejnovější váha 80 kg, člověk ručně změní profil na 91 kg a později doplní starší vážení 75 kg. Handler obnoví profil na 80 kg. Jde o implementovanou obnovu kopie posledního historického bodu, nikoli potvrzení, že 80 kg je aktuální fyziologická hodnota. Tento případ prošel izolovaným ověřením.

Po smazání nejnovějšího bodu se převezme předchozí aktivní bod. Když nezůstane žádný, kopie se vymaže pouze při shodě s právě mazaným bodem. U váhy se porovná číslo, u HbA1c číslo a možné datum odběru. Ručně zadaná odlišná hodnota proto zůstane. Při opakovaném smazání bez další aktivní historie se kopie znovu nečistí. Jestliže jiná aktivní historie existuje, i opakované smazání z ní opět přepíše poslední hodnotu.

## Shoda kopie je heuristika

Databáze zde neuchovává identitu původního historického bodu v profilu. Shoda čísla používá math.isclose s abs_tol=0,000001 a výchozí relativní tolerancí 0,000000001. Komentář o přesné shodě tedy neznamená bitově přesné porovnání. Váha nemá další datum.

U HbA1c musí být profilové datum mezi kalendářním dnem okamžiku měření posunutého v UTC o −12 hodin a +14 hodin včetně. Pojistka pro naivní čas jej chápe jako UTC. Například měření 9. října ve 12:00 UTC dovolí profilový 9. i 10. říjen, nikoli 8. nebo 11. říjen. Smyslem je tolerovat původní klientské pásmo, které se nemusí zachovat v databázové reprezentaci. Stejná ručně zadaná hodnota se stejným vhodným datem ale není rozlišitelná od skutečné kopie.

## Uložení z mobilního profilu není jedna transakce

_save nejprve ověří úspěšné dřívější načtení profilu, inicializaci a validaci formuláře. Potom bez společné transakce spustí místní zápis cílových mezí, sekvenci uložení termínu a přeplánování připomínek, cubit.save a zápis datovaných bodů. Na výsledek cubit.save zde před _insertReadings nečeká. Komentář uvnitř lokálního catch proto nelze číst jako důkaz, že PUT už uspěl.

Váha dostane čas nyní a nový UUID jen tehdy, pokud se od poslední místní liší o více než 0,001 kg. HbA1c používá zvolený čas odběru, jinak nyní; duplicitu vyloučí jen shoda čísla do 0,001 a přesná shoda DateTime posledního bodu. Po alespoň jednom místním zápisu se spustí synchronizace. Chyba místního vložení se v tomto pomocníku potlačí. Úspěch profilu tedy sám nepotvrzuje nový historický bod a chyba serveru neruší všechny místní účinky.

ProfileCubit rozlišuje chybu načítání a chybu ukládání. Save nepovolí před prvním úspěšným GET ani během ukládání. Úspěšný GET s null je platně načtený dosud prázdný profil. Pozdější chyba načítání zachová hasLoaded; canSave samotné není úplná kontrola viditelnosti formuláře, tu řeší stránka. copyWith pomocí ?? neumí explicitním null odstranit stará data nebo chybu; úspěšný load/save vytváří nový stav.

## Odeslání historie a opravy

Mobil odesílá nové body s UTC časem a klíčem opakování. ACK potvrzuje přes compare-and-set, aby odpověď starého požadavku nepřepsala mezitím provedenou místní opravu/smazání. Před a po síťovém požadavku kontroluje generaci účtu. PATCH přenáší aktuální pole, DELETE bere serverové 404 jako již odstraněný záznam a pak fyzicky odstraní místní řádek. Přesné okolní řízení fronty vysvětluje dokumentace synchronizace.

Při PATCH mobil odesílá null poznámku a u tlaku také null puls, arm a position. Aktuální server však null přeskakuje a schéma PATCH tlaku arm/position neobsahuje. Lokálně prázdná pole se proto touto cestou nemusejí vyčistit na serveru; v izolovaném serverovém testu null zachovalo původní poznámku i puls. Skutečné UI následného načtení se tímto testem neprokazuje.

Přečtené legacy GET pomocníky volí první interval 365 dní; později 48 hodin před posledním kurzem. Široké okno znovu zvolí, pokud od uloženého kurzu uplynulo více než sedm celých dnů. Protože po úspěšném příjmu uloží aktuální čas, nejde automaticky o týdenní celkovou obnovu při pravidelném častém provozu. Nepřebírat doslova komentář o periodickém full resync. V2 feed je samostatná cesta; z tohoto zjištění nelze odvodit selhání celé synchronizace.

Při upsert podle serverId aktualizuje existující místní bod jen ve stavu synced; rozepsané pending opravy zachová. Chybějící id, neplatný čas či chybějící povinné číslo znamenají přeskočení. Legacy odpověď neobsahuje klíč opakování, a tak nový místní bod dostane náhradní srv-bp/hba1c/weight-id. Feed může dodat původní klíč.

## Historie a důkaz

Oprava HR02 kopie po posledním smazání je doložena diffem f6fcadbb z 26. září 2026 13:08 +02:00. Oprava HR04 výsledné dvojice tlaku patří do 7b61133a z téhož dne 19:24, i když komentář odkazuje na audit 23. září. B1 z 1. října 22:29 (d854fb6e) pojmenoval target_postmeal jako korekční cíl; v těchto serverových polích změnil komentáře, nikoli meze výpočtu.

[Výsledek 115 kontrol](../vyvoj/overeni-dokumentace.md#overeni-profil-mereni) uvádí přesné otisky a náhrady: PostgreSQL JSONB nahrazen JSON, tři SQLite boolean defaulty odpovídajícím 0, synchronní adaptér session a bezúčinkové auth/consent/log závislosti. Registrace 204 má explicitní response_model=None kvůli místní FastAPI; těla handlerů zůstala původní. Termín kontroly se v handleru nezkoušel, protože SQLite odstraňuje pásmo, ale původní vstupní schéma ano. Nebyly testovány reálné HTTP, souběh, PostgreSQL triggery, pacientská data ani klinická vhodnost.

## Úplná mobilní obrazovka a přesnost polí

[Reference celé současné stránky](../reference/mobile/profil-obrazovka.md) nyní doplňuje 84 definic; [nový demografický helper](../reference/mobile/profil-pohlavi-a-tehotenstvi.md) dalších sedm. Celkem 91 individuálních karet zachovává původních 80 identit a odděluje 39 polí/konstant a 57 anonymních rolí, které už jsou mezi definicemi. [Technický tok demografie](profil-mobil-demografie.md) rozlišuje capability, raw kód, display a payload. Historických [58 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-profil-formular) patří původním tělům metod a šesti validačním tělům z 9. října; nebyly přehrány pro nové zdroje. Samotné Flutter widgety a systémové pickery nebyly tímto doplněním spuštěny.

_populateFromData převede ISF a ICR na jedno desetinné místo. _save tato pole vždy posílá; změna 2,34→2,3 a 9,26→9,3 tak byla doložena na původních metodách. Váha/HbA1c se na tomto místě používají přes toString, místní _fmtNum pouze odstraní .0 u celých čísel. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) se všech pět předvyplněných čísel zobrazí v cs a sk s desetinnou čárkou; uložení čárku převede zpět na tečku, takže odeslaná hodnota i popsané zaokrouhlení ISF/ICR zůstávají stejné. Není proto správné připsat stejné zaokrouhlení všem polím. FIND-D3-203 má konkrétní scénář i dopad do návodu.

Validátory ISF/ICR v UI dovolí prázdný text; jejich porovnání mezí také samostatně neodmítne parsovatelné NaN. Původní callbacky byly takto vykonány, ale skutečný síťový přenos NaN se nezkoušel. Server má FiniteFloatModel a výsledek lokální validace se nevydává za přijetí serverem.

Načtení posledních místních bodů probíhá po prvním serverovém loaded a obě čtení jsou sekvenční. Aplikuje se až po obou úspěších a při mounted, bez kontroly následné ruční editace polí nebo porovnání s časem serverového profilu. Zrušení časového pickeru termínu přejde na 9:00; zrušení datového pickeru termín nemění. Historický picker končí včerejškem.

Přijaté osobní pásmo, korekční cíl a hodiny se před předáním widgetům neomezují na jejich užší rozsahy. Změna dolní/horní meze ani reset současně neupravuje existující korekční cíl. API tak může přijmout hodnotu mimo nabídku widgetu; skutečná reakce Flutteru v konkrétním buildu vyžaduje samostatný test. Neprohlašuje se tím ověřený pád telefonu.

Text build o uložení pouze na serveru odporuje vlastním místním zápisům této stránky (FIND-D3-204). Stejný panel dále bezpodmínečně uvádí nesdílení se třetími stranami; současné opt-in F9 může vybrané profilové údaje zahrnout do výzkumného toku podle svých bran. Jde o rozšíření zdrojového kontextu stejného textového nálezu, nikoli důkaz neautorizovaného přenosu nebo skutečně doručeného balíčku. [Přesné návaznosti](profil-mobil-demografie.md#vazba-na-darování).

## Mobilní formulář tlaku

[Celá reference 21 symbolů](../reference/mobile/tlak-formular.md) doplňuje 54 izolovaných kontrol původního validátoru, kategorizace a ukládání. Pořadí první chyby je povinná dvojice → systolický rozsah → diastolický rozsah → vztah sys>dia → puls → délka oříznuté poznámky. Délka je v Dart UTF-16 jednotkách; například 251 dvojjednotkových emoji už překročí limit 500. Serverové délkové ověření řetězce nemá automaticky stejnou jednotku jako Dart.

UUID vznikne jednou při konstrukci stavu. Latch se nastaví synchronně před await insertu a kontrolovaný test druhého stisku vytvořil pouze jeden řádek. Po selhání insertu se latch při mounted uvolní a další pokus zachová klíč. Po úspěchu zůstává latch nastavený, sync běží na pozadí a UI při mounted potvrdí místní úspěch a odejde. To nezastupuje serverové potvrzení.

## Trendy HbA1c a váhy

[Úplná reference](../reference/mobile/trendy-hba1c-vahy.md) popisuje 37 symbolů; [matematická karta](../medicina/trendy-hba1c-vahy.md) výběr, denní osu, rozsahy a zaokrouhlení. Přidávací callback vytváří UUID při každém stisku, nemá latch ani vlastní catch chyby insertu. Kontrolovaná dvojice souběžných vyvolání původního callbacku vytvořila dva místní inserty s rozdílnými klíči (FIND-D3-205); neprovedl se skutečný fyzický dvojí tap ani síťový přenos.

_load nemá catch a _loading vypne až po úspěchu obou dotazů. Test selhání druhého DAO ponechal první načítání ve stavu true a vyvolaná výjimka se šířila volajícímu (FIND-D3-206). Při pozdějším obnovení _loading znovu nezapíná, takže dříve načtený obsah se s touto chybou může lišit od prvního otevření.

## Místní databázová pravidla

[Místní uložení](mereni-mistni-ulozeni.md) doplňuje úplnou šestici DAO/tabulek a 188 kontrol původního SQL v paměti. Vysvětluje viditelnost pending/deleted, limity 500/100, lokální null, ochranu mezitím upraveného záznamu při ACK a návaznost na úklid při přepnutí účtu.
