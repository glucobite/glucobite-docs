# Sdílená paměť síťových výsledků

[Technická příručka](README.md) · [Proaktivní klient](proaktivni-signaly.md) · [Úklid účtu](uklid-uctu.md) · [Reference](../reference/mobile/proaktivni-klient-cache.md)

AsyncTtlCache omezuje opakované síťové GET v jednom mobilním isolate. Stejný klíč může sdílet rozběhnutý Future nebo dokončený výsledek. Nejde o trvalé úložiště na disku a neřídí samo synchronizační frontu. Používají jej klienti Oura, wearables, rescue a proaktivní regenerace.

Vlastník: mobilní datová vrstva. Celá cache a proaktivní klient mají 17 karet a 48 izolovaných kontrol v Dartu. Skutečná těla pracovala s původním Future a typovým systémem, jen čas a importované Dio/AccountScope byly explicitně nahrazeny. [Verze](../zmeny/vydani.md) a navazující moduly mají samostatné důkazy; toto není průchod na telefonu.

## Platnost a opakování

Položka obsahuje Future, čas začátku a generaci účtu. Run přijme klíč, TTL a funkci fetch. Existující položku vrátí jen při shodné generaci a rozdílu now−createdAt přísně menším než TTL. Přesná rovnost TTL již spouští nový požadavek. Čas se měří od spuštění, nikoli od dokončení. Úspěch dobu platnosti neobnoví.

TTL je parametrem **aktuálního volání**, není uložen v položce. Pokud první caller zadal jednu sekundu a další po dvou sekundách zadá deset sekund, druhý může stále přijmout původní výsledek. Volající stejného klíče proto musí sjednotit význam TTL i typ výsledku. Opětovné použití klíče pro jiný generický typ může způsobit TypeError.

Rozběhnuté požadavky se sdílejí pouze během platnosti. Po vypršení TTL může začít druhý fetch, přestože první ještě běží. Cache není absolutní zákaz souběhu. Starý úspěch nepřepíše novější položku. Po chybě se odstraňuje jen entry totožné s položkou příslušného požadavku, takže stará chyba nesmaže nový úspěšný výsledek.

Chybu původního Future obdrží jeho čekatelé a další volání může zkusit fetch znovu. Také synchronní vyvolání chyby funkcí fetch se šíří; nový záznam se v této větvi nevytvoří. Nulové TTL při stejném času záznam nepoužije. Posun systémových hodin zpět může platnost prodloužit, protože rozdíl bude záporný; nejde o monotónní časovač.

## Generace účtu a zrušení platnosti

Při každém run se čte AccountScope.currentGeneration. Nové volání jiné generace nedostane uložený Future předchozího účtu. Toto pravidlo funguje i bez včasného úplného clear a bylo ověřeno včetně rozběhnuté původní odpovědi.

**Již existující čekatel ale není zrušen.** Pokud byl Future vrácen účtu A a později se zvýšila generace, může se tomuto původnímu calleru stále dokončit hodnota A. Cache nepřidává kontrolu generace těsně před následným zápisem do UI či databáze. Ta je odpovědností [scope účtu a jednotlivých volajících](../reference/mobile/ucet-scope.md). Samotný test cache neprokazuje kompletní izolaci každé obrazovky.

Invalidate(key) odstraní jeden záznam; invalidate bez klíče i clear vyprázdní celou mapu. Neruší síťový požadavek, jeho Future ani původního čekatele. Generace a cache jsou statické jen v daném isolate. Background isolate má vlastní paměť, nikoli tutéž mapu jako popředí. Změnu serverové adresy bez změny generace navíc samotný textový klíč nerozlišuje.

## Proaktivní klient a datové stavy

ProactiveAlertsApiClient používá jediný klíč proactive:recovery a TTL 90 sekund. Volá GET /api/v1/alerts/proactive s receive timeoutem šest sekund, převezme recovery_status a ostatní skupiny ignoruje. Autentizaci poskytuje předané Dio. Dva klienti se stejnou generací mají společný klíč i při různých instancích Dio.

Null celé odpovědi, chybějící recovery nebo null recovery se převede na prázdnou mapu: status normal, available=False, čísla null. Tím se banner nezobrazí. Chybný nenulový typ mapy, string místo bool nebo číselný řetězec místo num vyvolá chybu, která se neudržuje jako úspěšná cache. Neznámý textový status se přijme, ale isLow vrátí False.

IsLow vyžaduje available a přesný status low. Parser neuchovává as_of ani stale, takže sám nemůže dodatečně ověřit stáří podkladu. Spoléhá na serverový available a aktuální pravidla služby. Platný serverový výpočet a uměle rozporný JSON jsou odlišné případy; test s low/available=True/stale=True doložil jen to, že mobilní parser pole stale ignoruje.

48 kontrol pokrylo hranici TTL, souběžné sdílení, expiraci rozběhnuté práce, starou chybu po novém výsledku, synchronní/asynchronní chyby, generaci, invalidaci, posun hodin, typový konflikt a stavy klienta. Skutečný transport, životní cyklus účtu a fyzické zobrazení mají samostatnou kontrolu; žádná z těchto zkoušek nepoužila pacientské údaje nebo síť.

[Denní wearables klient](mobilni-denni-data.md) používá klíč podle počtu dnů a TTL 60 sekund. Jeho 44 kontrol zahrnuje propagaci chyb, force, souběh, změnu generace a sdílené upravitelné kolekce.
