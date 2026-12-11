# Statistiky v telefonu

[Uživatelská příručka](README.md) · [Přehled](prehled.md) · [Report pro sdílení](report-a-sdileni.md) · [Jak vznikají statistiky](../medicina/statistiky.md)

Statistiky porovnávají zapsané dávky a údaje získané ze serveru. Neslouží k zápisu nové dávky. Jejich hodnoty se mohou lišit od malé karty na hlavním přehledu: používají jiné období a částečně jiné zdroje a metody výpočtu.

**Dostupnost a ověření:** spodní záložka **Statistiky** v přihlášené aplikaci. Návod je ověřen proti kódu a českým textům; průchod na telefonu čeká. Potřebujete zaznamenané události. Načtení nových serverových výsledků vyžaduje spojení se serverem; nové místní záznamy se do nich mohou promítnout až po úspěšné synchronizaci.

Na této stránce výsledky prohlížíte; tlačítko **Uložit** zde není. Přepnutí období, dne nebo otevření nápovědy nemění zaznamenanou dávku ani váš osobní ISF. Pro opravu události použijte deník, pro sdílení samostatný report.

## Otevření a volba období

1. Ve spodní navigaci klepněte na **Statistiky**. Při vytvoření stránky je zvolen **Týden**.
2. Zvolte **Den**, **Týden**, **Měsíc** nebo **3 měsíce**. Delší volby znamenají 7, 30 a 90 dní; nejde o pojmenovaný kalendářní měsíc.
3. Počkejte na načtení. Část dávek se čte z telefonu, ostatní oddíly převážně ze serveru. Mohou proto být dostupné nezávisle.
4. U grafů čtěte i menší popisek období. Graf **IOB × Glykémie** je omezen na posledních 7 dní; **Stres × Glykémie** na posledních 30 dní. Volba 90 dní tato omezení nezvětší.
5. Dole zkontrolujte **Co tu zatím není**. Rozlišuje nedostatek dat a neúspěšné načtení. Pro návrat klepněte na jinou spodní záložku nebo použijte systémové **Zpět**. Stránka nemá vlastní tlačítko **Zavřít**. Systémové **Zpět** z kořene záložky Statistiky vrací na **Přehled**; otevřený detail se nejprve zavře běžným návratem. U viditelných serverových sekcí otevřete vysvětlení klepnutím na kroužek **?** vedle nadpisu.

| Volba nahoře | Co znamená pro tuto stránku |
|---|---|
| **Den** | Výživa jediného vybraného kalendářního dne. Ostatní statistické karty se v tomto režimu skryjí. |
| **Týden** | Volba 7 dní; místní grafy dávek ukazují dokončené dny bez dneška. Serverové CGM, TIR a kategorie jídel mají své poslední sedmidenní okno. |
| **Měsíc** | Volba 30 dní. IOB zůstává nejvýše za posledních 7 dní, stres za nejvýše 30 dní. |
| **3 měsíce** | Volba 90 dní. IOB zůstává nejvýše za 7 dní, stres nejvýše za 30 dní. |

Karta zásob načítá své údaje samostatně. ISF ukazuje uložené odhady bez nového období podle horní volby. Místní dny dávek, serverová časová okna a denní výživa tedy nejsou jeden společný časový snímek. Pro srovnání nejprve zkontrolujte název karty, její období a zdroj údajů.

Rychlé přepínání období je u hlavních dotazů chráněno proti přepsání nového výsledku starší odpovědí. Přesto při novém načítání není každý oddíl okamžitě prázdný: předchozí serverové výsledky mohou zůstat krátce vykreslené, než se nová sada dokončí. Výsledek posuzujte až po ustálení stránky.

## Den: výživa zapsaných jídel

V režimu **Den** se místo ostatních grafů zobrazí karta **Výživa**. Není to jednodenní varianta všech týdenních statistik.

1. Šipkami vedle data přecházejte mezi dny. Do budoucnosti pokračovat nelze.
2. Klepněte na datum, **Dnes** nebo **Včera** u ikony kalendáře; nápověda ovladače zní **Vybrat den v kalendáři**. Otevře se **Vyberte den**. Vyberte datum a potvrďte **OK**. **Zrušit** ponechá původní den. Kalendář nabízí dva kalendářní roky zpět až do dneška; nejde o přesně 730 dnů. Šipka **Předchozí den** není omezena stejnou dvouletou mezí. **Další den** je u dneška neaktivní.
3. Prohlédněte si energii v kcal a sacharidy, bílkoviny, tuky a vlákninu v gramech.
4. Zkontrolujte úplnost: přesná hodnota znamená známý údaj pro všechna zahrnutá jídla; **nejméně** je součet známé části; **nevím** znamená, že příslušné množství chybí všude. Zapsaná nula je známá nula.

Při prvním vytvoření stránky je den nastaven na dnešek. Zobrazení samo o půlnoci den nepřepne. Při návratu ze **Týdne**, **Měsíce** či **3 měsíců** může zůstat dříve vybraný den; vždy jej přečtěte nad kartou.

Karta sčítá uložené údaje konkrétních záznamů jídel. Změna potraviny v katalogu sama nezaručuje zpětnou změnu historického záznamu. Když nejsou zapsaná jídla, zobrazí to samostatnou větou. Neúspěšný dotaz naopak neznamená, že člověk ten den nejedl.

Při jídle dosud bez serverového ID karta rovnou počítá z telefonu. Jinak se pokusí získat serverový souhrn a při chybě použije místní záznamy. Pod místním výsledkem uvádí **Spočítáno z telefonu…**. Rozhodnutí o místní cestě kontroluje chybějící ID, nikoli všechny možné čekající opravy již odeslaných jídel. Místní dotaz má limit 500 záznamů. Den telefonu a časová zóna profilu serveru musí souhlasit, chcete-li porovnávat obě cesty.

Pokud jste při otevřené kartě změnili jídlo nebo dokončili synchronizaci, přepněte šipkou na jiný den a vraťte se. Samotné překreslení stejného dne nové načtení nezaručuje. Karta nemá vlastní tlačítko obnovy.

Hláška **Výživu za tento den se nepodařilo načíst** může vzniknout už při místním čtení; v takovém případě se server nezkusil. Není to potvrzení prázdného dne. Po obnovení zkuste změnu dne a návrat. Přetrvávající potíž řešte přes [diagnostiku](diagnostika.md).

Místní souhrn pracuje nejvýše s 500 nejnovějšími záznamy dne. Při větším počtu jej nepovažujte za celý den, i kdyby všechny zahrnuté údaje byly známé. Označení **nejméně** řeší chybějící živiny zahrnutých záznamů; není obecným upozorněním na všechny možné chybějící události.

Souhrn výživy na této kartě je přehledový výstup; není dalším automatickým členem výpočtu navrhované dávky. Postup zadání porce a záznamu je v [jídle a návrhu](jidlo-a-navrh.md).

## Krátký a dlouhý inzulín

Samostatné oddíly zahrnují místní dávky s označením `rapid` a `long`. Smazané dávky a označené průtoky pera jsou vyřazeny. Jiné typové označení se do těchto dvou grafů samo nepřiřadí. V APK 1.51.0+71 (u majitele 3.–7. 12. 2026) mají oddíly nadpisy **Krátký inzulín** a **Pomalý inzulín** (starší APK psalo **Dlouhý inzulín**) a pod grafy stojí **Dávky označené jako průtok pera jsou z výpočtů vyloučeny.** Nainstalované APK 1.52.0+72 (u majitele od 7. 12. 2026) má stejné nadpisy a píše **Dávky označené jako prostřik jsou z výpočtů vyloučeny.** Vysvětlení pod GMI je v APK 1.51.0+71 i 1.52.0+72 v jazyce aplikace; starší APK ho psalo vždy česky.

Sloupce ukazují součty jednotlivých dokončených dnů. **Dnešek se v těchto sloupcích a souhrnech nepočítá.** Po klepnutí na nenulový sloupec se zobrazí množství v jednotkách. Týden má datum pod každým sloupcem; delší grafy kvůli místu všechny datumové popisky nemají.

**Celkem** sčítá zahrnuté dávky a zobrazuje celé U. **Průměr** zobrazuje hodnotu na jedno desetinné místo v U/den. Dělí nezaokrouhlený součet počtem celých 24hodinových úseků od místní půlnoci nejstaršího zahrnutého dne s dávkou do dnešní místní půlnoci; při nekladném jmenovateli vyjde průměr nulový. Zahrnuje tedy i následné dny bez záznamu, nikoli jen dny s dávkou, a nezačíná vždy prvním dnem zvoleného období. Krátký a dlouhý inzulín mohou mít různé počáteční dny. Při běžných 24hodinových dnech: 12 U předevčírem, nic včera a 6 U dnes znamená 12 U celkem a 6 U/den; dnešních 6 U ještě nepatří do dokončených dnů.

Při změně letního času mají místní dny různou délku. Jmenovatel počítá celé 24hodinové úseky a graf také postupuje po 24 hodinách; nelze proto slíbit univerzální shodu s prostým počtem kalendářních políček. Pokud výsledek porovnáváte s ruční tabulkou, zachovejte přesné období a časovou zónu. Pokud po vyřazení dneška nezůstane žádný datový den, karta místo grafu a souhrnů ukáže **Zatím žádná data o inzulínu**. Ani to není potvrzení skutečně nepodaného inzulínu.

Nula u prázdného dne grafu je chybějící záznam, nikoli důkaz, že inzulín skutečně nebyl podán. Opravy provádějte v [deníku](denik.md). Skladová karta nahoře má vlastní pravidla popsaná v [zásobách](zasoby.md); horní přepínač není zárukou stejného období pro každý skladový údaj.

## Glykémie — přehled a čas v rozmezí

| Prvek | Co číst |
|---|---|
| Průměr, SD | Průměr glykémie a rozptýlení v mmol/l. Metoda serveru je vysvětlena v matematické kartě. |
| CV | Relativní kolísání v procentech; barevná hranice aplikace je 36 % včetně. |
| GMI | Odvozený údaj z CGM. Podle stavu od současného serveru se při méně než 10 dostatečně pokrytých dnech místo čísla zobrazí pomlčka; 10–13 dní má označení orientační. Starší odpověď bez údaje o dostatku dat toto skrytí nezajistí. Nejde o laboratorní odběr. |
| Měření | Počet zahrnutých měření, nikoli počet dnů. |
| Aktivita | Odhad pokrytí podle kadence a vybraných zdrojových úseků; barevná hranice je 70 %. Není to totéž co počet kvalifikovaných dnů pro GMI. |
| Čas v rozmezí | Pod osobním cílem, v osobním cíli a nad osobním cílem. Čtěte číselné meze uvedené u grafu. |
| TITR | Užší pásmo 3,9–7,8 mmol/l, pokud jej server poskytne. Chybějící pole staršího serveru se nedoplňuje nulou. |

Pruh pod osobním cílem není totéž co každá standardní kategorie hypoglykémie. Samostatný řádek o času pod **3,9 mmol/l** používá tuto pevnou hranici; není dalším nepřekrývajícím se dílem pruhu. TITR 3,9–7,8 je opět jiné pásmo. Při porovnání s reportem nebo lékařským cílem zachovejte stejné meze i období.

Barva průměrné glykémie používá pevné zobrazovací meze 3,9 a 10,0 mmol/l: pod 3,9 červenou, od 3,9 do 10,0 včetně zelenou, nad 10,0 žlutou. Nemusí tedy odpovídat vašemu užšímu či jinak nastavenému osobnímu pásmu TIR. CV do 36 % včetně a aktivita od 70 % včetně jsou zelené, opačné strany těchto mezí žluté. Barva není souhrnným hodnocením všech výkyvů.

Čtěte meze u TIR a porovnejte je se svým nastavením. Když chybí celý podklad pro rozmezí, nápověda přizná, že se rozmezí nenačetlo. Když podklad existuje, ale starší odpověď nemá jednu z mezí, aplikace ji doplní hodnotou 3,9 nebo 10,0. Samotný zobrazený rozsah proto ještě nepotvrzuje, že server právě poslal váš osobní cíl.

**TIR trend po dnech** ukazuje denní podíl v cílovém pásmu uvedeném u grafu. Sloupce od 70 % jsou zelené, od 50 do méně než 70 % v současném tématu žluté, pod 50 % červené. Nápověda prostřední barvu nazývá oranžovou; rozhodující je číselná hranice. Kód tím nemění osobní cílovou glykémii.

Nápověda také zmiňuje přerušovanou cílovou čáru 70 %. Současný kód však zadává vodorovnou mřížku po 25 bodech a samostatnou čáru na 70 nevytváří. Podle čtení použité grafové knihovny vznikají vnitřní čáry na 25, 50 a 75, takže se na slíbenou čáru 70 nelze spoléhat. Jde o zjištění ze zdrojů, průchod na telefonu nebyl proveden.

Graf přebírá jen doručené položky za dny. Chybějící den nemusí být den s nulovým TIR a nevloží se za něj automaticky prázdný sloupec. Vodorovné rozestupy proto neposuzujte jako důkaz úplného kalendáře.

## Souběh IOB, stresu a glykémie

**IOB × Glykémie** se zobrazí alespoň při pěti serverových bodech. Zeleně je CGM v mmol/l, přerušovaně IOB v U. Pro kreslení se IOB násobí dvěma, jak říká legenda **IOB (U, ×2)**: výška 6 tedy odpovídá 3 U. Neodečítejte oba průběhy jako veličiny ve stejných jednotkách. Server zde vrací uložené body s kladným IOB, takže graf není dokladem souvislého průběhu celého dne a nuly mohou chybět.

**Stres × Glykémie** potřebuje nejméně deset časově spárovaných bodů Garminu a CGM. Vodorovná osa je skóre stresu 0–100, svislá glykémie v mmol/l. Párování připouští časový rozdíl do 7,5 minuty. Svislý rozsah vykreslení je 2–15 mmol/l; graf proto nepředstavuje úplný přehled extrémů. Samotný tvar bodového grafu neprokazuje příčinu změny glykémie. Stránka nepočítá a nezobrazuje koeficient korelace, přestože jej nápověda zmiňuje. V současném tématu mají pásma stresu 26–50 a 51–75 stejnou žlutou barvu. Čtyři slovní pásma v nápovědě proto neznamenají čtyři různé barvy bodů.

Textové nápovědy jsou popisy v aplikaci. Věty o příčině neklesající glykémie ani uvedené „ideální“ IOB nelze považovat za individuální doporučení odvozené z tohoto grafu. Matematický a důkazní rozbor je oddělen od pouhého zobrazení.

## ISF a dávky podle kategorií jídel

Karta **Citlivost na inzulín (ISF)** ukazuje nejnovější dostupný serverový odhad pro ráno 6–12, odpoledne 12–18, večer 18–24 a noc 0–6. Číslo je v mmol/l na U, vedle něj je text jistoty. Pomlčka s „málo dat“ není nulová citlivost. Horní volba týdne/měsíce zde neurčuje nové výpočtové období: dotaz načítá uložené odhady bez parametru dní. Tato stránka je sama nepřepočítává ani neukládá jako váš ruční parametr.

**Průměrné dávkování dle kategorie jídla** zahrnuje rychlé, nesmazané dávky bez prostřiků, výslovně spojené se záznamem jídla. Nezařazené jídlo patří do **Ostatní**. Korekce bez vazby na jídlo se sem nedostanou. Počet znamená počet různých jídel; průměr/minimum/maximum se však počítají přes jednotlivé dávky. Dvě dávky k jednomu jídlu tedy nejsou před výpočtem průměru sloučeny do jedné. Období se vybírá podle času jídla, nikoli nezávisle podle času každé dávky. Číslo nepředstavuje doporučenou dávku pro příští jídlo stejné kategorie. Kategorie vychází z dnešního zařazení katalogového jídla, takže jeho přeřazení může změnit i skupinu starších záznamů. Více různých skupin bez názvu se může zobrazit jako více řádků Ostatní. Podrobný příklad a zaokrouhlení vysvětlují [statistiky jídel na serveru](../technika/statistiky-jidla-api.md).

## Jak otevřít a zavřít nápovědu

1. Posuňte stránku k viditelnému nadpisu **Glykémie — přehled**, **TIR trend po dnech**, **IOB × Glykémie**, **Stres × Glykémie**, **Citlivost na inzulín (ISF)** nebo **Průměrné dávkování dle kategorie jídla**.
2. Klepněte na kroužek **?** vedle nadpisu. Pro čtečku má ovladač popisek **Vysvětlení: …**. Otevře se dialog vysvětlení dané sekce; delší text lze posouvat.
3. Je-li přítomen zelený rámeček **🎯 Ideální hodnoty:**, jde o současný text aplikace. Nepřevádějte jej automaticky na vlastní cíl nebo dávku.
4. Klepnutím na **Rozumím** dialog zavřete a vrátíte se ke statistikám. Toto tlačítko nic neukládá a nespouští přepočet.

Pokud sekce kvůli chybě nebo nedostatku dat chybí, její tlačítko **?** se také nezobrazuje. Důvod hledejte v části **Co tu zatím není**.

## Chyby, obnovení a ověření výsledku

**Co tu zatím není** uvádí chybějící nebo nenačtené serverové sekce. Po dokončení dotazů rozlišuje prázdný výsledek a neúspěšné načtení; použitelné sekce se zobrazují výše. Při chybě všech šesti serverových částí ukáže společnou zprávu. U grafů IOB a stresu při nedostatku bodů uvádí potřebný i dostupný počet. Již zobrazené místní dávky mohou zůstat použitelné i bez serverových statistik.

| Chybějící sekce | Kdy se její obsah běžně ukáže |
|---|---|
| Glykémie — přehled | Úspěšná odpověď s alespoň jedním měřením. Nula měření není karta plná nul. |
| TIR trend po dnech | Alespoň jedna vrácená denní položka. |
| IOB × Glykémie | Alespoň 5 bodů celkem; neznamená to 5 platných CGM hodnot nebo úplný průběh. |
| Stres × Glykémie | Alespoň 10 spárovaných bodů. |
| Citlivost na inzulín (ISF) | Alespoň jeden serverový odhad. Chybějící jednotlivý časový blok má pomlčku a text málo dat. |
| Průměrné dávkování dle kategorie jídla | Alespoň jedna vrácená kategorie. |

Po dokončení serverového načtení znamená nedostatek dat, že odpověď nesplnila uvedené minimum. Při prvním načítání však může stejné upozornění krátce vycházet jen z výchozího prázdného stavu stránky: místní dávky už jsou načtené a serverové odpovědi ještě nemusely dorazit. **Nenačetlo se** znamená, že výsledek neznáme; není to nula ani potvrzení, že záznamy neexistují. Obsah jedné části nenahrazuje neúspěšnou jinou část. Zásoby a denní výživa mají vlastní načítání a do společné šestice serverových výsledků nepatří.

Na této stránce není samostatné tlačítko přepočtu serverových odhadů ani obnova tahem dolů. Po obnovení spojení klepněte na požadované období znovu; i klepnutí na již aktivní **Týden**, **Měsíc** či **3 měsíce** spustí nové načtení hlavních statistik. Samotné přepnutí na jinou spodní záložku a zpět nemusí načíst data znovu, protože aplikace může zachovat původní stránku. Karta zásob má navíc vlastní načtení.

Pokud zůstává jen načítací kolečko a ovladače se neukážou, nepovažujte to za prázdný výsledek. Kolečko řídí místní načítání dávek; při jeho selhání se nemusí automaticky skrýt, i když serverové části už odpověděly. Ověřte přihlášení, dokončenou [synchronizaci](../technika/synchronizace.md), správný den a časové pásmo. Při trvající chybě použijte [diagnostiku](diagnostika.md). Soukromý přehled určený ke sdílení vytvoříte samostatně v [reportu](report-a-sdileni.md).

Implementační opora: `InsulinStatisticsPage`, `StatisticsService`, modely statistik, `NutritionDayCard`, `InsulinDoseDao.getForStatistics` a registrovaná trasa `insulin-statistics`. [Platnost podkladů](../zmeny/vydani.md).


Přesný význam výživy, částečných součtů a prázdného dne vysvětlují [nutriční snímky](../medicina/vyziva-snimky.md). Oprava katalogového jídla sama nepřepočítává staré uložené dny.

Názvy bloků a spolehlivosti na kartě ISF i samostatná věta pod pruhem TIR používají jazyk aplikace. Výpočty a prahy jsou samostatná pravidla. Dostupnost konkrétního znění vždy porovnejte s aktuální [maticí vydání a instalací](../zmeny/vydani.md).

[Serverový výklad souhrnů a grafů](../technika/statistiky-cgm-api.md) doplňuje 48 syntetických kontrol. Denní TIR přiřazuje časovou váhu k datu měření, IOB graf používá dříve uložené dvojice a stresový graf vyhledává nejbližší vhodné CGM nově. Výsledky proto porovnávejte se stejným obdobím a významem podkladu.

## Pásma pod a nad cílem se mohou překrývat

Při čtení podrobného reportu či exportovaných statistik nepřičítejte k celému podílu pod 3,9 mmol/l ještě podíl pod 3,0: druhý je už v prvním. Podobně není běžný celý podíl nad cílem oddělený od části nad 13,9. Pruh podle osobního cíle má vlastní tři části pod cílem, v cíli a nad cílem.

Server umí navíc poslat podíly mezi hranicemi. Současná mobilní statistika z těchto dvou doplňkových polí nevytváří novou ovládací volbu. Při porovnání hodnot berte v úvahu zaokrouhlení a skutečné osobní meze. [Srozumitelná tabulka významů](../medicina/mezilehla-cgm-pasma.md) odlišuje chybějící hodnotu, prázdná data a nulový podíl.

[Obrazové scénáře tohoto návodu](../media/statistiky-a-zasoby.md) jsou připravené; snímky telefonu zatím chybějí.
