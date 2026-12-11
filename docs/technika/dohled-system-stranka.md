# Jak vzniká stránka Systém

[Technická příručka](README.md) · [Návod správce](../dohled/system.md) · [Reference šablony](../reference/dohled/system-stranka.md) · [Pravidla dohledu](dohled-pravidla.md)

Systém spojuje odpovědi backendu s místními stavovými záznamy dohledu. Čerstvý backend, dokončená kopie zálohy, platnost certifikátu a výsledek testů jsou samostatné důkazy. Stránka je pouze zobrazuje. Vlastník kapitoly je vývoj a provoz dohledu; [platnost vydání](../zmeny/vydani.md) odlišuje kód, nasazení a skutečně provedené ověření.

## Zdroje a základní služby

Route načítá system, ingest_health, ingest_history a ingest_comparison. Poslední odpověď je 60denní a současná šablona ji nepoužívá; vlastní trendový panel tu není. K nim přidává lokální alerting, backup, test_gate a versions. Souhrnná metadata nahoře patří system, nikoli automaticky všem dalším panelům.

Při pravdivých system.data se ukážou čtyři karty DB, migrací, plánovaných úloh a úložiště. Chybějící item.state se ale zpracuje dvěma různými cestami: hodnota bude unknown, odznak převezme celkový stav odpovědi. Při system.state=ok proto může chybějící komponenta ukázat **unknown vedle zeleného odznaku**. Potvrzeno přímým renderem neúplné syntetické odpovědi; není tím doložen výskyt v produkci. V takové situaci rozhodně nepovažujte komponentu za ověřenou jen podle barvy.

Většina dalších panelů zůstane i bez system.data. Prázdné platformní ingest vytvoří unknown sondu; místní záznamy záloh a testů se zobrazují samostatně. Prázdná mapa však není univerzální náhrada úplného statusu: numerické formátování některých chybějících klíčů může skončit UndefinedError. Očekávané None má vlastní zobrazovací větev.

## Úspěšnost upozornění

Policy.outcome_summary zpracuje součty jednotlivých smyček. Measured řádek ukáže trefné, plané a neznámé případy, potom podíl trefných mezi rozhodnutými na jedno desetinné místo. Neznámé se do jmenovatele nepočítají. Bez rozhodnutých údajů není výsledek 0%. Součet u neměřené smyčky se výslovně přizná; nepřítomnéoutcome a přítomné prázdné výsledky mají odlišné texty.

Řádky mají neutrální stav a nebarví platformu. Statické vysvětlení o pozdějším hodnocení není dokladem skutečného doručení konkrétního alarmu ani klinickou validací těchto metrik. Výpočet, meze vstupů a souvislost s backendovou pamětí popisují [pravidla dohledu](dohled-pravidla.md).

## Tok zdrojů a agregovaná čerstvost

Platformní sonda říká, kdy něco přiteklo alespoň od jednoho účtu. Odpověď na otázku konkrétního člověka patří na [Pacienty](../dohled/pacienti.md). CGM se zpracuje jako skupina podle policy. Když jedna rodina teče a druhá je záložním výpadkem, druhý řádek je neutrální a vysvětluje pokračující glykémii. Dočasné výjimky jsou vypsané s důvodem; z textu staré poznámky nelze dovodit, že už výjimka skončila.

Not_configured a neinstrumentovaný zdroj mají neutrální řádky, včetně varianty připojený, ale nikdy nic nedodal. None stáří u jiného stavu přizná selhání sondy. Pod dvě hodiny se vypisují minuty zaokrouhlené formátem na celé číslo, od dvou hodin hodiny na desetinu. U nepoužívaného zdroje od dvou dnů celé dny. Toto zaokrouhlování se liší od zkracování délek na stránce Pacienti.

Garmin může přidat per-metrické stáří a počítadlo odmítnutých vzorků. Detail metrik se neukáže při unknown/not_configured, odmítnuté vzorky pouze při not_configured. Proto při neznámé čerstvosti může zůstat čítač odmítání čitelný. Detail používá vlastní značky, nikoli globální status-badge. Časy since/last_rejected_at jsou přímé texty a nejsou zpracovány local_time.

Agregované ingest_health má jiný účel: počty připojených účtů, podíl čerstvých, medián a p90 stáří. Potlačení má přednost před vykreslením; ok s neprázdnými sources vytvoří řádky. V nich se nejdřív řeší suppressed a not_configured, potom záložní CGM podle platformní sondy, teprve potom unknown a velikost skupiny. Odpovědi tak mohou mít rozdílné stáří a přednost skupinového pravidla musí být čitelná.

Jedna osoba má vlastní popisek. U ostatních se zobrazí počet, procento a medián, p90 zůstává v nápovědě. Odznak preferuje pipeline_state před stavem položky: provozní čerstvost a dostupnost agregátu nejsou totéž. Stale ingest_health s daty nevytvoří řádky ani vlastní stavové sdělení; panel nemá source_state. Prázdný panel tedy není nula připojených účtů.

## Hlídač a zálohy

Alerting zobrazuje armed/off/misconfigured a pravdivost čitelné konfigurace vedlejšího kanálu a vnější pojistky. Neověřuje doručení webhooku ani život konkrétní úlohy. Podrobnosti poskytuje [serverový hlídač](dohled-hlidac.md).

NAS karta uznává popis mechanismu pouze pro push. U jiného řetězce neprohlásí alternativní mechanismus za podporovaný. Poslední dokončení a stav jsou oddělené: starý úspěch zůstává důležitý i při nové poruše. Stáří zobrazuje na desetinu hodiny s dodaným prahem; stav sama znovu nepočítá.

Při push doplní velikosti DB/uploadů/modelového registru, stáří zdrojové zálohy, cíl a počet kopírovaných/přeskočených souborů. Nula je známá hodnota, None neznámá. Zkopírováno0 nemusí být chyba, pokud byl existující výsledek ověřen a přeskočen. Šablona archivy sama neotevírá. Důvod stale a jiný unknown mají odlišné nápovědy, ale jejich statické příkazy jsou postup pro konkrétní instalaci, ne automaticky zjištěná příčina.

Primární záloha je samostatný řádek. Archiv celého serveru je další panel: převzaté dokončení, stáří, šifrování a ověření, obsah volumes, varování tar, cíl, retence a vyloučené adresáře. Text NENÍ ZAŠIFROVÁNO v dílčím řádku sám nepřepočítává celkový odznak; ten přichází ze čtečky statusu. Ani zelená karta neprokazuje obnovu databáze nebo celého stroje. Potřebné heslo mimo stroj a zkouška obnovy se nedají nahradit vykresleným textem o ověřeném archivu.

## Certifikát, úklid a testovací sada

Certifikát preferuje days_left_extrapolated při jakékoli hodnotě kroměNone, včetně 0. Takový údaj výslovně označí DOPOČET a doplní původní měření. Jinak vypíše days_left. Datum expirace a issuer jsou přímé hodnoty; žádný TLSdotaz ani nové ověření CA se v šabloně neprovádí. Historická nápověda jmenující konkrétní host a vydavatele není obecnou specifikací vlastní instalace.

Úklid ukazuje stáří potvrzenky a dokončení. Pokud stav neníok a důvod nenífailing, přidá vysvětlení, že chybějící doklad nemusí znamenat neprovedenou práci. Texty na stránce nic nemažou. Časy dokončení úklidu a testů jsou zde prosté hodnoty, zatímco dokončení záloh používá local_time.

Testovací panel odděluje stav dokladu od verdiktu posledního běhu. Zelena vyžaduje přesné booleanTrue/False; číselná 1 neznamenáTrue. Nulový počet prošlých zůstane 0, chybějící dílčí počty mají otazník. Commit se zkrátí na 12 znaků, délka na minuty a zbytek sekund. Vypíše se nejvýše 25 názvů neúspěšných testů a počet dalších. Starý zelený běh může být čitelný vedle neznámého aktuálního stavu.

Doporučení hledat mount nebo cron jsou nápovědou, nikoli výsledkem nezávislé diagnostiky. Samotná absence statusu nedokládá, že úloha nikdy neběžela. Návštěva stránky žádnou sadu, zálohu, obnovu ani úklid nespouští.

## Verze a historický graf

Backendová verze pochází z data.backend, vlastní dohled a očekávané verze z lokální matice. Zdejší current_app_version je konstanta dohledu; údaj na stránce Pacienti může pocházet z backendu. Alembic head není číslo vydání aplikace. Widgetový obecný řádek nenahrazuje per-pacientské hlášení.

Historický graf používá jen ok s neprázdnou řadou. Unknown/None mají chybový text, stale či suppressed s body spadnou do Zatím žádná historie ingestů. Ani tento text tedy neprokazuje nulové body. [Grafický skript](dohled-grafy.md) má vlastní práci s chybějícími dny a hodnotami; statický text šablony není zárukou každého datového vstupu.

## Důkazy a meze

Třicet jednotek celé vykonávané šablony má významovou referenci a126 kontrol původní Jinja s původními policy/versions funkcemi. Časy, stavy, velikosti a testovací jména jsou syntetické. Žádné skutečné statusy, účty, konfigurace, logy, soubory záloh, klíče ani síť nebyly použity.

Pracovní HTML obsahuje statické interní hosty a cesty ze zdroje; před veřejným obrázkem nebo exportem musí projít sanitizací. Vykreslení není zkouška obnovy, doručení ani klinické/právní převzetí. Browserové pixely nebyly tímto během ověřeny.
