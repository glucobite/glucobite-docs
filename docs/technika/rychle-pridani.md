# Rychlé přidání jídla: formulář, uložení a nabídka dávky

**Výpočtová identita:** `CALC-QUICK-ADD-CARBS-OFFER` — Sacharidy na zadané množství a možnost otevření dávkové karty.

[Technika](README.md) · [Návod](../uzivatel/rychle-pridani.md) · [Karta návrhu](karta-navrhu.md) · [Reference 110 symbolů](../reference/mobile/rychle-pridani.md)

Rychlé přidání vytváří událost konzumace z katalogové předlohy. Katalogová položka, jídelní událost, serverový návrh a podaná injekce jsou čtyři různé věci. Tento průchod ukládá **jídlo**. Přijaté jednotky inzulinu nevkládá do tabulky skutečných dávek.

Úplná revize zahrnuje sedm souborů: QuickAddPage, QuickAddCubit, QuickAddState, společnou nabídku bolusu, přepočet sacharidů a dvě katalogové entity. Všech 110 symbolů má vlastní významovou kartu. Původní řídicí kód a vybrané metody stránky prošly 100 izolovanými kontrolami. Repository, UI, navigace, služby a hodiny měly výslovné náhrady; úplný Flutter průchod, skutečný účet ani databáze se nepoužily.

## Katalogová předloha a snímek

MealEntity nese místní ID, volitelné serverové ID, jméno, kategorii, výchozí množství a jednotku, oblíbenost a volitelné sacharidy. Další nullable pole kcal, proteinG, fatG, fiberG a portionGrams popisují výživu výchozí porce. Source může být manual, import, barcode nebo food_db podle uložených dat; entita sama hodnotu neomezuje. Null znamená neznámé, nikoli nulu.

MealCategoryEntity přidává normalizovaný název, barvu, ikonu a pořadí kategorie. Její konstruktor normalizaci neprovádí. Obě entity pouze přebírají data a samy nevalidují čísla či časy.

QuickAddSnimek uchová vybrané jídlo, množství, jednotku, čas a poznámku v okamžiku otevření dávkové karty. Díky tomu pozdější potvrzení nepoužije mezitím vybrané jiné jídlo. **Nejde o úplný snímek všech souvisejících dat:** název kategorie se při save dohledá ze živého seznamu a skutečný repository načítá výživový snímek z katalogu až uvnitř transakce.

## Stav a odběry

Při vytvoření stránky se z AccountScope převezme userId a z kontejneru obě repository. Cubit tento účet následně sám nepřehodnocuje; vlastní kontrolu generace účtu nemá.

Výchozí stav má prázdné seznamy, žádný výběr, 1 porci, aktuální čas, prázdnou poznámku a hledání, stav idle. Sledují se jídla a kategorie. Výběr kategorie vypne oblíbené, oblíbené zruší kategorii. Při změně filtru se starý odběr zruší a zapojí nový. Zdejší cancel se nečeká a callback nemá generační kontrolu.

Všechna jídla a kategorie jídla se vyžadují bez limitu; u oblíbených platí default repository 50. Hledání se aplikuje až na získaný seznam. Každé normalizované slovo dotazu musí být částí názvu, bez ohledu na pořadí slov, velikost písmen a podporovanou diakritiku. [Přesná pravidla a meze normalizace](rychle-jidlo.md) odlišují tuto větev od ověřování shody AI.

Výběr jídla nastaví jeho výchozí porci/jednotku a vymaže chybu. **Čas a poznámku ponechá.** Zrušení výběru rovněž nemaže ostatní vstupy. Po dokončeném uložení se čas automaticky nenastaví na nové „teď“. Delší otevření stránky tedy může vést k záznamu se starším časem; uživatelský postup vyžaduje kontrolu času každého jídla.

CopyWith používá callbacky pro nullable vybrané jídlo, kategorii a chybu. Tím odlišuje ponechání od výslovného vymazání. Seznamy se hluboce nekopírují.

## Formulář a čísla

Formulář má hlavičku jídla s křížkem, pole porce, pevně zobrazenou jednotku, čas, poznámku a Uložit. Jednotku zde uživatel nepřepíná. Časový dialog mění pouze hodinu a minutu stejného dne; zahodí sekundy a vytvoří místní DateTime. Pokud by vstup nesl UTC, tento konstruktor pásmo nezachová.

Text porce se načte přes double.toString a hned ověří [sdíleným parserem](cisla-a-vyzivovy-formular.md). Čárka i tečka jsou přípustné. Při neplatném textu zůstane v Cubitu poslední platné číslo, ale UI ukáže chybu a zablokuje Uložit. Při skutečném spuštění _handleSave se text ověří znovu, takže dávka nepoužije toto staré číslo. Příliš malé počáteční číslo může být zapsáno exponentem, který parser nepřijme; to je již FIND-D3-375.

Uložit je zakázané při saving nebo chybě porce. Ostatní pole a křížek nemají stejný zámek. _handleSave ani samotný save neobsahují nezávislou ochranu proti dvěma souběžným vyvoláním. Celý widget je Column bez vlastního scrollování; použitelnost s klávesnicí a velkým písmem vyžaduje samostatný render.

## Přepočet sacharidů

Pro známé katalogové sacharidy C, výchozí množství B a zadané množství P:

~~~text
základ = B > 0,01 ? B : 1
sacharidy pro kalkulačku = C × P / základ
přípustný výsledek: konečný a 0 < výsledek ≤ 500 g
~~~

Pokud C chybí, helper vrátí null hned, i kdyby jiná čísla byla neplatná. Jinak vyžaduje konečnost všech tří vstupů a kontroluje výsledný rozsah. Neověřuje samostatnou kladnost C a P: přímé dva záporné argumenty mohou dát kladný výsledek. Běžný formulář proto samostatně vyžaduje kladnou porci. Helper nic tiše neořezává na 500 g.

| Syntetický vstup | Výsledek |
|---|---|
| 50 g sacharidů na 1 porci, zadáno 0,1 porce | 5 g |
| 30 g sacharidů již pro 150 g jídla, předáno B=P=150 | 30 g, bez dalšího přepočtu |
| Přesně 500 g výsledku | Přijato validačním helperem |
| Více než 500 g nebo známá nula přímo ve scaleru | Výjimka |
| B=0,01, C=10, P=0,1 | Základ se nahradí 1, výsledek 1 g |

Rychlé přidání řeší **katalogové C=0 zvlášť před scalerem**: jídlo uloží a dávku nenabízí, i když má serverové ID. C=null se naopak může spojit se serverovým ID a otevřít historickou větev.

Cesta z veřejné potravinové karty předává již přepočtené sacharidy a B=P=portionG. Tvrzení „poměr vždy jedna“ platí pro běžné B>0,01. Při velmi malém kladném B≤0,01 se použije záložní základ 1 a známé sacharidy se změní ještě jednou. Původní helper s portionG=0,01 a carbsGrams=1 předal 0,01; jde o syntetické rozhraní, nikoli tvrzení o složení skutečné potraviny. FIND-D3-400.

Tato matematika upravuje vstupní gramy. Není výpočtem dávky a její mez 500 g není doporučené množství jídla.

## Kdy se karta nabízí

DecideBolusOffer má následující pořadí:

1. Bez připojení → offline.
2. Rozdíl nyní−čas jídla v celých minutách větší než 60 → tooOld.
3. Kladné serverové ID předlohy nebo známé kladné sacharidy → offer.
4. Jinak → noCarbs.

Helper dostává hasServerId jako bool a sám správnost ID nekontroluje. Samostatně rovněž nekontroluje konečnost sacharidů. Formulář posílá předem ověřené hodnoty.

**60 min 59 s ještě projde**, 61 min už ne. Budoucí čas tato brána nezablokuje. Jde o přesnou implementační hranici, nikoli potvrzení medicínské vhodnosti návrhu pro tento čas. Kartu dále blokují vlastní kontroly glykémie, IOB a serveru. FIND-D3-394.

Výše uvedené pořadí se týká společného rozhodovače. Před ním obě cesty ještě validují vstup; manuální známá nula má vlastní větev. V DB cestě neplatné sacharidy ukážou červenou chybu ještě před offline hláškou. Komentář „offline první“ tedy není úplný popis celé obrazovky.

## Dva různé okamžiky zápisu

~~~mermaid
flowchart TD
  M[Ruční výběr katalogu] --> V[Validace a snímek]
  V -->|nula nebo nenabídnutý návrh| U[Místní zápis jídla]
  V -->|nabídnout| K[Karta návrhu]
  K -->|přijetí nebo pokračovat bez dávky| U
  K -->|zrušit| N[Jídlo zatím nezapsáno]
  D[Potravinová karta DB nebo skeneru] --> Z[Jídlo již zapsáno]
  Z --> R[Návrat do živé rodičovské stránky]
  R --> B[Nabídka dávkové karty]
  B --> X[Přijetí i zrušení ponechá jídlo]
~~~

Manuální větev vytvoří UUID před otevřením karty. Stejné UUID dostane karta, budoucí jídelní záznam i případná připomínka. MealId pro API je serverové ID nebo 0, localMealId pro historii je místní ID. Sacharidy a množství odpovídají textu; karta dostává výchozí jednotku předlohy. Callback onConfirm **ignoruje přijaté U** a pouze spustí save se snímkem. Karta na tuto Future nečeká.

Veřejná potravinová karta už vložila katalog a událost. Její výsledek rodič převezme přes otevritPresCelouObrazovku. Každý nenull návrat obnoví všechny kategorie; jen NutritionCardResult.recorded nabídne dávku. Nemounted rodič končí. V nabídce je vždy serverové ID 0 a localMealId chybí; historie může použít samostatně označené shody názvu. Čas, UUID a informace o vláknině se zachovají. Oba callbacky jsou prázdné, nic znovu neukládají ani nemažou.

U6-1 z 13. října otevírá skener/hledání přes root navigátor nad spodní lištou. Dřívější způsob otevření vnořené stránky proto není současný zdrojový návod. Zda je tato změna již v instalaci, určuje [evidence vydání](../zmeny/vydani.md).

## Místní zápis a jeho hranice

Save ze snímku vytvoří klíč (lokální ID jídla, rok/měsíc/den/hodina/minuta). Konstruktor minuty nepřevádí pásmo; používá komponenty původního DateTime v novém místním DateTime. Klíč se porovná pouze s posledním úspěšně zapsaným klíčem této instance Cubitu.

Potom následuje saving, dohledání názvu kategorie, await repository.addMealEvent, uložení klíče, spuštění sync bez čekání a saved. Prázdná poznámka se mění na null, poznámka tvořená jen mezerami nikoli.

Skutečný MealEventRepositoryImpl uvnitř jedné databázové transakce načítá katalogový snímek živin, vloží událost a přidá create do synchronizační fronty. Následně se pokouší zaznamenat událost používání. Tato transakční hranice je zde **přečtená ze zdroje**, nový běh používá výslovný repository nosič a skutečný Drift nevykonává.

| Situace | Doložené chování |
|---|---|
| Druhé dokončené uložení téhož jídla ve stejné minutě | duplicate i při jiné porci či poznámce |
| Dva save ještě před dokončením prvního | Oba zavolají repository; nemají zámek saving |
| Novější klíč a potom návrat ke staršímu | Starší klíč může projít, pamatuje se jen poslední |
| Uživatel mezitím vybere jiné ID | Původní snímek se uloží, nové jídlo a poznámka zůstanou |
| Uživatel rozepíše stejné ID znovu | Dokončení původního save vymaže výběr i novou poznámku |
| Repository odmítne zápis | Stav error, formulář zůstane; klíč se ještě nenastavil |
| Chybí registrace SyncService po úspěchu repository | Stav error po zapsání a nastavení klíče; opakování může hlásit duplicate |
| Běžná Future sync selže | Zachytí se debug handlerem, místní saved se nevrací zpět |
| Cubit se uzavře během await repository | Ukládání pokračuje, pozdější emit může vyhodit StateError |

Souběh eviduje FIND-D3-395, ztrátu editace stejného ID FIND-D3-396, chybu po místním úspěchu a neúplné UI chyb FIND-D3-397 a dokončení po uzavření FIND-D3-398.

Skutečná SyncService.sync je async a běžně registrovaná při startu. Test synchronně vyhazující náhrady neprokazuje takové chování produkční služby; samostatný test chybějící registrace ověřuje konkrétní možnou hranu volajícího. Ani normální dokončení Future nedokazuje přenos: sync například offline vrací chybový výsledek, který tento callback nevyhodnotí.

## Hlášky a návrat

Listener stránky zobrazuje saved a zvláštní duplicate, potom resetuje status. Ostatní chyby uložené v errorMessage nemají zde vlastní viditelnou větev. Přímé větve nuly, offline či stáří navíc volají save bez await a hned zobrazí text „Jídlo uloženo…“. Tento text může předběhnout výsledek repository. Návod proto vede ke kontrole deníku, zejména po chybě.

Prázdný seznam se rozlišuje podle _isFiltering, které na rozdíl od vyhledávání používá trim. Dotaz tvořený jen mezerami může odfiltrovat jídla, ale současně ukázat text pro prázdný katalog; FIND-D3-399. Jeho existence neprokazuje, že katalog opravdu neobsahuje žádnou položku.

## Časová platnost a ověření

Doložená řada změn: přepočet porce 3fea2eef z 18. dubna; živý rodič nabídky a odstranění limitu všech jídel 4a2222e4 z 23. září; parser, přesná desetinná porce a snímek 5f01a2c3 z 25. září; identita historie 19236b19 a následná názvová skupina f1f205a6 z 7. října; celá obrazovka 3635a854 z 13. října. Poslední zdrojový stav nevydáváme za doloženou instalaci.

První přípravné sestavení nástroje selhalo před spuštěním kvůli interpolaci. První skutečný běh měl 86/98: porovnávač nesprávně odlišoval JSON zápisy 5 a 5.0. Opravilo se pouze porovnání čísel; 98/98 prošlo. Dvě další kontroly vyjasnily chybějící službu a velmi malou DB porci. Kanonický výsledek je **100/100**, předchozí výsledky jsou zachované a nezapočítávají se podruhé.

Celé UI bylo čteno včetně všech callbacků, ale vykreslení, klávesnice, přepnutí účtu, systémová navigace, skutečná síť a klinická vhodnost se při tvorbě dokumentace neověřily.
