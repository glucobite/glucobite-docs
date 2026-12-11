# Jak dialog ukládá léčbu hypoglykémie

[Reference 63 deklarací](../reference/mobile/dialog-lecby-hypo.md) · [Místní ukládání a ACK](../medicina/lecba-hypo-ukladani.md) · [Gramáž záznamu](../medicina/zachranne-sacharidy.md)

Dialog pořizuje místní záznam léčby. Skutečné nalezené vstupy jsou dashboardové klepnutí a rychlá FAB akce. Dashboardové CGM<3.9 určuje zvýraznění jeho tlačítka; dialog sám tímto prahem nepodmiňuje možnost záznamu. Předané CGM se jen formátuje v titulku, bez vlastního ověření čerstvosti. Komentář o notifikačním triggeru se nepřebírá jako důkaz dalšího současného calleru.

## Katalog, počet a neznámé gramy

State nejprve čte cache katalogu a jeho předvolbu, potom spouští refresh bez čekání. Ve starším APK 1.41.0+55 se výsledek pozdějšího refresh do otevřeného dialogu sám neaplikuje; od změny N5 (současný kód repozitáře i vydané APK 1.44.0+58) jej dialog za podmínek popsaných [níže](#n5-obnova-katalogu) jednou aplikuje. Prázdná nebo neúspěšná cache vede ke dvěma legacy položkám kostky/lzicky s neznámou místní gramáží. Legacy odhad má samostatnou serverovou logiku; tento dialog jej nepočítá.

<a id="n5-obnova-katalogu"></a>

### Obnova katalogu v současném kódu repozitáře

V současném kódu repozitáře (změna N5, commit `1d4fc0e2`; poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58, [evidence vydání](../zmeny/vydani.md#nasazeni-run8-20261106)) dialog po prvním vykreslení spustí bez čekání [`_obnovZeServeru`](../reference/mobile/dialog-lecby-hypo.md#symbol-9859f7e4fe6ff815). Při prázdné cache volá refresh s `force:true`, jinak s běžnou šestihodinovou brzdou; potom znovu čte items a defaultItem. Na síť se nečeká: obecná nabídka i všechna ukládací tlačítka jsou k dispozici hned. Starší APK 1.41.0+55 tuto obnovu do otevřeného dialogu nepromítá.

Když obnova přinese neprázdný seznam a dialog dosud ukazuje obecnou nabídku, nebo se seznam liší od zobrazeného (porovnává se jen itemKey, název a gramáž na jednotku), seznam se jednou vymění. Výběr zůstane na položce se stejným klíčem, jinak přejde na výchozí položku katalogu, jinak na první. Výměna neproběhne, pokud uživatel už vybral položku, otevřel **Jiný počet** nebo **Mimořádně jinou léčbu**, pokud právě běží ukládání, nebo pokud dialog mezitím zanikl. Psaní poznámky ani změna času se za zásah nepočítají. Typ cukru lze volit jen v rozbalené **Mimořádně jiné léčbě**, jejíž otevření už zásahem je.

Dokud telefon vlastní položky nezná (prázdná cache a obnova zatím neodpověděla nebo selhala), ukáže se pod obecnými položkami věta „Vaše položky se zatím nenačetly — nabízím obecné. Záznam funguje i tak.“ Zmizí, jakmile obnova přinese položky nebo server vrátí prázdný katalog. Doběhne-li obnova až po zásahu uživatele, věta zmizí, ale obecná nabídka zůstane. Běží-li v tu chvíli jiná obnova katalogu, tato skončí bez výsledku a věta i obecná nabídka mohou zůstat až do zavření dialogu; další pokus dialog nedělá.

Změna N5 mění jen to, kterou položku dialog předvybere a nabídne. Ukládací cesty, rychlé počty 1–4, meze 100 kusů a 999 g, obecné položky s neznámou místní gramáží a jejich pořadí zůstávají stejné. Jiná vybraná položka ovšem dává jiný záznam: obecná volba ukládá jednotku bez gramů a odhad dopočte server, vlastní položka svou identitu, typ cukru a případně známou gramáž ([pravidla gramáže](../medicina/zachranne-sacharidy.md)). Protože rychlý počet ukládá okamžitě, může výměna těsně před klepnutím změnit, kterou položku záznam ponese. Podle zdroje gramy léčby nevstupují do výpočtu dávky; mobilní kalkulačka z evidence léčby čte jen čas poslední léčby pro informativní upozornění. Volající dialogu (Přehled a rychlá akce +), notifikace ani alarmová služba se touto změnou nemění.

Po výběru položky rychlá tlačítka 1/2/3/4 ukládají ihned. Jsou to předvolby UI, nikoli doporučené množství léčby. Ruční počet prochází společným parserem kladného konečného čísla: přijímá čárku nebo tečku a okolní mezery, ne znaménko/exponent/neúplný oddělovač. Je povolen nejvýše 100 kusů. Server amount připouští i nulu, proto nejde o zcela totožnou vstupní doménu.

`_saveCount` přidává horní mez odvozené gramáže 999g a počtu 100; sám není obecný positive/finite validátor. Běžné callery mu dodávají pevné kladné počty nebo validovaný text. Katalogová položka bez gramáže se přesto může uložit: unit/amount/itemKey zůstávají známé, grams/source jsou null. Kód tedy nevynucuje v této cestě doplnění gramáže před záznamem. U legacy nepředá gramy/source/type/itemKey; server později rozhodne o odhadu.

Alternativní přímé gramy dovolují prázdno jako neznámou hodnotu a0..999g včetně. Nenull hodnota dostane token declared, prázdno source=null. Předává se vybraný typ sacharidu, nikoli katalogová identita nebo počet kusů. Token je evidence zadaného původu, ne nezávislé klinické potvrzení. Samostatné tlačítko prázdného záznamu předá všechna množstevní pole null a může ponechat pouze čas/poznámku, i když jiná cesta má neplatný rozpracovaný vstup.

## Čas a poznámka

Vybraná hodina neobsahuje datum. Při save se z nového DateTime.now a hodiny vytvoří lokální dnešek; pokud je striktně po now+2min, použije se předchozí kalendářní den. Rovnost+2min zůstává dnes. Jde o technickou volbu data, ne klinickou hranici. Konstruktor den−1 není odečet 24hodin, takže normalizuje kalendář. Helper vrací lokální DateTime; `_buildTimestamp` jej pak převádí toUtc. CreatedAtLocal a updatedAtLocal zůstávají novým časem založení, nikoli zpětně vybraným časem léčby.

Jeden poznámkový controller se vykresluje buď v hlavní cestě, nebo v otevřené jiné léčbě; nejsou dvě nezávislé poznámky. TextField má maxLength 200 a save text trimuje, prázdno uloží jako null. Kompatibilní prompt po uzavření původního dialogu stále existuje jako samostatná veřejná funkce, ale aktuální hlavní save už nenabízí SnackBar akci, která by jej volala. Cílené hledání mobile/lib další současný caller prompt nenašlo.

## Místní uložení a skutečný význam potvrzení

`_save` má vlastní busy guard. Před try nastaví příznak a čte l10n i text poznámky; chyba l10n lookupu proto není pokrytá následujícím catch/finally. V try nejprve awaituje DAO insert s AccountScope.userId, UTC časem léčby, nullable poli, pending a created/updated časem. Teprve potom čte connectivity flag a při true zahajuje Sync.sync bez await.

Zelená či oranžová zpráva se volí podle connectivity flagu. Ten odpovídá zjištěnému síťovému typu a před inicializací má výchozí true; není dokladem dosažitelnosti serveru ani úspěšného HTTP ACK. Dialog se nesmí popsat jako čekající na doručení: jeho bool výsledek a potvrzení se vztahují k této místní cestě. Vlastní Sync má oddělené POST/PATCH/DELETE a podmíněné potvrzení snímku.

Chyba po úspěšném insertu například v pozdějším DI/feedback kroku již zapsaný řádek automaticky nevrací. Catch tak může ukázat chybu i po místním zápisu; případný nový pokus není editace téhož localId. To je podmíněná mez zdrojového pořadí, nikoli prokázaný incident. Unawaited Future nemá v tomto těle odchycený výsledek celého syncu. Dispose nezruší zahájený write a vlastní generační guard celé UI operace zde není.

## Souběh a kompatibilní poznámková cesta

Většina ukládacích tlačítek a cancel je při saving vypnutá, ale item/type chipy, rozbalení a časový picker stejný guard nemají. Payload pro insert se sestavuje před prvním DAO await, takže pozdější změna UI automaticky nepřepíše již předaný companion. Časový callback však po await showTimePicker testuje jen nenull picked; mounted guard chybí. Pokud State během čekání zanikne, zdroj sám pozdější setState nechrání. Nepotvrzuje se tím konkrétní produkční pád.

`promptRescueNote` kontroluje overlay context/mounted/l10n před čekáním, potom přijme trimmed neprázdný text a awaituje attach. Po čekání znovu nekontroluje životnost messengeru; i chybový feedback může selhat. Poznámkové okno samo vrací raw String nebo null, neukládá do DB.

`attachRescueNote` čte řádek podle localId a přeskočí pouze chybějící nebo statusdeleted. Pak zvlášť aktualizuje note/updatedAt a stav: serverId!=null znamená pending_update, null ponechá původní syncStatus. Nejde o bezpodmínečné nastavení pending; nenull zahrnuje také 0. Read/write nejsou CAS a helper nemá vlastní trim/délkový guard nebo catch. Následný online trigger nečeká na serverový výsledek.

Komentář, že pending_update bez serverId navždy uvízne, je pro dnešní Sync zastaralý. Současný `_pushRescueEvents` POSTuje každý pending a také pending_update s null serverId; pending_update s nenull jde PATCH. Nové karty tento rozdíl uvádějí přesně. Již přijaté DAO/Sync významy a vykonané případy se nepřidávají znovu.

## Stav ověření

Vlastník oblasti:mobil a evidence léčby. Celý vlastní modul a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,Flutter test,prefs,SQL,HTTP ani zařízení. Popis souběhu je podmíněný rozbor kódu,nikoli potvrzený provozní incident nebo klinické schválení. Doplněk N5 vychází ze statického čtení revize `1d4fc0e2` z 31. 10. 2026; aplikace ani testy se při něm nespouštěly. Projekt ke změně uvádí dva widgetové testy v [`run5_nal_obrazovky_2026_10_31_test.dart`](../reference/testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-dad480883bcf23b2) a v commitu mobilní sadu 3992/0/0; jde o tvrzení projektu.

<a id="calc-rescue-dialog-input"></a>
## Čas a vstupní meze záznamu léčby

**ID `CALC-RESCUE-DIALOG-INPUT`.** Místní nyní, zvolená hodina a minuta; text počtu kusů nebo gramů; načtená položka a poznámka. Počet je bezrozměrný, gramáž v g.

Volba <= nyní + 2 min zůstane dnes; přísně pozdější volba dostane předchozí kalendářní den. Ruční počet musí být konečný, > 0 a <= 100. Známý výsledek počtu nesmí přesáhnout 999 g. Přímé gramy mohou být prázdné (neznámé), nebo konečné od 0 do 999 včetně. Poznámka se ořízne; pole dovoluje 200 znaků.

Rovnost dvou minut je dnes. Prázdné gramy a 0 g jsou rozdílné údaje; počet bez gramáže se může uchovat s null gramy. Jde o statické příklady, bez nového vykonání.

Meze: Technické meze formuláře neurčují doporučenou léčbu. Dokončený místní insert a evidovaný online příznak nejsou potvrzením serveru. Pozdější chyba sama insert nevrací.

V současném kódu repozitáře (N5; je i ve vydaném APK 1.44.0+58, [evidence vydání](../zmeny/vydani.md#nasazeni-run8-20261106)) může být načtená položka po obnově katalogu jednou nahrazena, dokud uživatel v dialogu nezasáhl ([podmínky](#n5-obnova-katalogu)). Časové pravidlo, meze počtu a gramů ani délka poznámky se nemění.
