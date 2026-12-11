# Katalogová obrazovka: seznam, tvorba a rozhodování

[Technika](README.md) · [Návod katalogu](../uzivatel/katalog-jidel.md) · [Detail předlohy](detail-jidla.md) · [Reference 91 symbolů](../reference/mobile/katalog-obrazovka.md)

MealsCatalogPage spravuje vlastní předlohy jídel. Nevytváří konzumaci pouhým založením předlohy. Místní seznam, statistické odznaky, fotografie a fronty rozhodnutí používají samostatné zdroje a nemají společný okamžik obnovy.

Celý soubor má 91 významových karet. Sedmdesát kontrol původních helperů, řídicích metod, ukládacího callbacku a avataru proběhlo s výslovnými náhradami UI, databázových volání, sítě, služeb a času. Úplný Flutter render, skutečné mazání, fotografie, účet nebo synchronizace nebyly použity.

## Seznam a ovládání

Horní plus otevře nový formulář. Menu nabízí Import z AI a Exportovat katalog. Tlačítko Zeptat se ChatGPT je viditelné i bez připojeného účtu; vysvětlení nedostupnosti poskytne až stránka asistenta. Import, asistent, veřejné hledání a detail používají společnou navigaci nad spodní lištou.

Seznam kategorií pochází z watchAll kategorií. Výběr všech nastaví null; opětovné klepnutí na vybranou kategorii ji zruší. Filtr seznamu předloh používá watchByCategory nebo watchAll. Skutečné DAO vybírá aktivní položky, řadí podle názvu a bez explicitního argumentu již nemá historický limit 100.

Hledání trimuje dotaz a převádí jej na malá písmena. Pak lokálně hledá substring v názvu rovněž převedeném na malá písmena. Diakritiku neodstraňuje a nevyhledává v poznámkách, makrech ani veřejné databázi. Křížek vymaže hledání, kategorii ponechá.

StreamBuilder používá snapshot.data ?? []. Při absenci dat nerozlišuje načítání od chyby streamu a prázdného seznamu. Prázdný stav má jiný text pro aktivní filtr, ale samotný text nepotvrzuje úspěšné čtení celé databáze. FIND-D3-420.

Řádek ukazuje kulatý avatar, název, porci/jednotku, známé sacharidy na celé gramy a známé kcal. Neznámá čísla se vynechávají. Oblíbenost má hvězdu, import a AI vlastní označení. Klepnutí otevírá detail, podržení potvrzení smazání; kontextové tři tečky v řádku nejsou.

## Nová předloha a číselná pole

Dialog začíná názvem prázdným, množstvím 1, jednotkou ks, neznámými sacharidy a vypnutou oblíbeností. Volitelnou výživu řídí již popsaný [MakraFormular](cisla-a-vyzivovy-formular.md). Bez kategorií ukáže vysvětlení; není tím vytvořeno automatické přiřazení kategorie.

Porce musí být kladné konečné číslo, sacharidy mohou být neznámé nebo známá nula. Obě pole přijímají čárku i tečku. Helper dialogu nemá vlastní horní strop sacharidů. Makra mají oddělené validační meze.

Dostupnost Uložit závisí na platnosti čísel a maker. Prázdný název tlačítko sám nezakazuje; callback po trimu prázdného názvu skončí bez další hlášky. Prázdná jednotka se při zápisu nahradí ks. Vlastní text jednotky není omezen výčtem.

Callback před zápisem znovu ověří porci, sacharidy a makra. Novou položku vloží s source manual, vybranou kategorií, oblíbeností a výživou na výchozí množství. Nevytváří event ani přímo nespustí sync; novou předlohu později zachytí běžná synchronizace katalogu.

## Dostupná editace a zachovaná větev dialogu

Soukromá metoda _showMealDialog přijímá i existující meal. Aktuální veřejná volání této stránky jí však předávají pouze novou položku. Běžná editace vede přes [FoodDetailPage](detail-jidla.md). Uživatelský návod proto nenabízí staré neexistující řádkové menu pro úpravu.

Zachovaná větev dialogu aktualizuje companion přes ulozitUpravuZKatalogu a společný helper ulozitUpravuJidlaKatalogu. Ten provede místní změnu a zařadí úpravu do fronty; při vědomé změně výživy AI předlohy změní source na manual. Zdejší obal nevytváří společnou transakci. Je-li služba registrována, spustí se sync na pozadí. Tyto vlastnosti jsou referencí kódu, nikoli další veřejně dosažitelný postup editace.

## Ukládání a chyby formuláře

Callback nemá příznak probíhajícího ukládání ani vlastní ochranu opakování. Dvě přímá souběžná vyvolání v nosiči obě zavolala insert a obě později požádala o zavření dialogu. To dokládá chybějící ochranu metody, nikoli měření fyzických klepnutí na telefonu. FIND-D3-416.

Databázovou chybu callback nezachytí. Kód tedy neobsahuje vlastní srozumitelnou hlášku pro selhání vložení nebo fronty. Po úspěchu zavře pouze stále živý dialog; jeho dřívější zavření rozběhnuté ukládání nezruší.

Lokální textové kontroléry tohoto dialogu nemají navázané dispose po zavření. Význam pro paměť nebyl měřen. Ostatní kontrolér hledání stránky se při dispose uvolňuje.

## Statistický odznak

Mapa statistik vzniká z GET /api/v1/meals/stats při otevření stránky a po návratu z detailu. Místní seznam hledá odznak podle serverId. Nová nesynchronizovaná předloha proto odznak nemá; samotné vložení předlohy ani událost konce sync tuto mapu znovu nenačte.

| Pole serveru | Mobilní zpracování |
|---|---|
| meal_id | Int; null vynechá položku, jiný typ může shodit celou odpověď |
| occurrence_count | Int nebo default 0 |
| evaluated_count | Num převedené na celé číslo, default 0 |
| success_rate | Num v rozsahu 0–1; jinak neznámé |
| midi_confidence | String, default low |
| avg_midi | Num převedené na double; bez samostatné kontroly konečnosti |
| delayed_absorption | Bool, default false |
| delayed_absorption_source | Volitelný text zdroje |

Ne-mapové položky se vynechají. Duplicity ID řeší poslední položka odpovědi. Jedna typová výjimka zabrání nahrazení celé mapy, chyba se pouze zapíše do debug výstupu. Null tělo zachová starou mapu; prázdný seznam ji vymaže.

Není zde čítač generace: pokud se překryjí dva dotazy, později dokončený starší může přepsat novější mapu. Mounted zabrání zápisu až do zaniklého widgetu. Karta neuvádí čas načtení odznaků ani jejich chybový stav. FIND-D3-415.

High se zobrazuje zeleně jako Spolehlivé, medium oranžově jako Orientační; jiný kód s výskyty jako Nové jídlo, bez výskytů jako Bez dat. Nejde o stupnici kvality etikety veřejných potravin A/B/C.

Úspěšnost používá serverový success_rate × 100 zaokrouhlený na celé procento, pokud je vyhodnoceno > 0. Při chybějícím poměru nebo nulovém počtu je Úsp: nevyhodnoceno. Není znovu odvozována dělením všech výskytů. Průměr se označuje **Ø 1. dávka** a zobrazuje na jedno desetinné místo. [Statistiky katalogu](../medicina/statistiky-katalogu.md) vysvětlují serverový výběr protokolů a proč nejde o aktuální návrh dávky.

Pozdní vzestup má zvláštní text pro declared a both. Jiný zdroj při zapnutém příznaku použije obecný text detekovaného vzestupu. V rozšířeném kontraktu proto nový neznámý kód nemá samostatný stav „nevíme“.

## Obnovení dříve smazané položky

Při prvním vykreslení, návratu aplikace do popředí, změně čekárny a skončení sync stránka zkusí otázky. _askingRestore brání překryvu dvou právě běžících sérií.

Nejprve načte pending ze služby a pro každou položku vyžádá Obnovit nebo Nechat smazané. Zrušení bez volby ukončí pouze tuto sérii a ponechá položky čekat. Žádná trvalá lhůta „dnes už se neptat“ zde není; další událost může otázku otevřít znovu. FIND-D3-417.

Výsledek restore=false ukáže obecnou chybu a pokračuje další položkou. Úspěch nebo keepDeleted dovolí pokračovat. Před i po dialogu je kontrola mounted. Neočekávaná chyba služby se propaguje, finally uvolní zámek. Skutečná služba například může vyhodit při lokálním zápisu mimo svůj HTTP catch; komentář o ignorování všech chyb není absolutní záruka.

Po dokončené sérii, pokud stránka žije a DB je registrována, se řeší [rozdíly telefonu a serveru](synchronizace.md). Zrušená otázka na obnovení tuto navazující sérii prozatím neotevře. Stránka nekontroluje, zda je právě nejvyšší viditelnou route; celý navigační souběh vyžaduje samostatný UI průchod.

## Smazání

Po potvrzení true metoda nejprve čeká na DELETE /api/v1/meals/{serverId}, pokud serverové ID existuje. Přes komentář „fire-and-forget“ je zde skutečné await. Síťovou chybu ignoruje a pokračuje.

Poté čeká na FoodPhotoService.removePhoto a až pak na mealDao.deleteMeal. Poslední operace je **soft delete**: isActive=false. Budoucí synchronizace může znovu zpracovat místní tombstone; tato metoda nevolá mazání historických jídelních událostí.

Chybu fotografie nebo místního DAO už nezachytí. Selhání preferencí při úklidu fotografie tak může zabránit místnímu označení, i když serverový DELETE předtím uspěl. Pořadí bylo ověřeno paměťovými voláními a skutečný zdroj fotografické služby byl přečten. Žádný skutečný soubor se nemazal. FIND-D3-418.

Po potvrzovacím dialogu není další mounted ani účetní generační kontrola. Metoda tak může pokračovat i po zániku stránky; samotné opuštění stránky není zrušení již potvrzeného mazání.

## Fotografie v řádku

Avatar načítá FoodPhotoService.getPhotoPath při vzniku a při změně místního mealId. Po await ověří pouze mounted. Nevymaže starou cestu při změně identity a nehlídá pořadí; starší odpověď může přepsat fotografii nové identity.

Aktualizace fotografie při stejném ID sama nový load nevyvolá. Není zde subscription ani povinně měněný key podle fotografie. Null cestu nahradí ikonou jídla; FileImage nemá vlastní errorBuilder. Předané jméno se do placeholderu nepoužívá. FIND-D3-419.

## Časová platnost

Současné volání detailu, odstranění limitu 100 a otázky obnovení mají zářijovou historii; značka AI a asistent přibyly v U5, celostránková navigace v U6. Příručka používá současný tok a neponechává staré tři tečky nebo automatické tiché rozhodnutí o obnovení. [Matice vydání](../zmeny/vydani.md) vymezuje dostupnost v sestavení a telefonu.

[Služba obnovení a sdílené rozhodování o rozdílech](katalog-rozhodnuti.md) nyní mají vlastní úplný výklad vymezeného rozsahu. Doplněné hranice persistence a dílčích chyb platí i pro zdejší volající stránku.
