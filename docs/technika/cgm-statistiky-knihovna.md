# Společná statistická knihovna a přehled za posledních 24 hodin

**Výpočtová identita:** `CALC-CGM-WATCH-WINDOW` — Bodový přehled posuvného okna pro hodinky.

[Technika](README.md) · [Vzorce statistik](../medicina/statistiky.md) · [Čas a pokrytí](../medicina/cgm-a-cas.md) · [Widget](../uzivatel/garmin-widget.md) · [Reference knihovny](../reference/backend/glykemicka-knihovna.md) · [Reference okna](../reference/backend/hodinkove-statistiky.md)

**TECH-CGM-STATISTICS-LIBRARY.** Vlastník: backend, statistický report a Garmin. Společná knihovna sjednocuje definice pásem, převody a základní výpočty. Výsledek přesto není automaticky stejný na všech obrazovkách: rozhodují vstupní okno, filtry, volba senzoru, časové váhy a datové brány. Tato kapitola doplňuje matematickou příručku o skutečné smlouvy volání a o cestu na hodinky.

## Která část rozhoduje o čem

| Vrstva | Odpovědnost |
|---|---|
| Příjem a kvalita CGM | Uložení měření a příznaku kvality; statistické vyloučení má vlastní pravidlo. |
| Dotaz volající služby | Účet, období, smazání, kalibrace a výběr vhodných zdrojů. |
| Společná knihovna glucose_stats | Podíly pásem, časová podpora, průměr/SD/CV, GMI, rizikové transformace a obecné percentily. |
| Report a hlavní statistické API | Volba zdrojových segmentů, časové váhy, kalendářní či posuvné dny a brány dostupnosti konkrétních výstupů. |
| cgm_window_stats | Jediný zdroj za posuvné okno, minimum 12 hodnot, bodové podíly a krátká cache. |
| Garmin router a widget | Přenos a vykreslení výsledku, převod jednotky a zobrazení jeho stáří. |

Knihovna nemá databázi ani síť a většina helperů nevaliduje celý fyziologický či typový rozsah. Vyšší vrstva proto nesmí zaměnit nízkoúrovňovou nulu za ověřenou absenci problému. Prázdná pásma a průměr vracejí nuly, zatímco hodinková služba při nedostatku dat vrací None.

## Přesná cesta hodinkového přehledu

Garmin current nejprve získá aktuální údaj CGM. Je-li k dispozici, zkusí před výpočtem IOB sestavit statistiky. Výjimku statistické služby zachytí, zapíše varování a ponechá chybějící statistický blok; samotný aktuální údaj tím nemá zmizet. Zkouška této kapitoly ověřovala původní službu a četla tuto návaznost routeru, nespouštěla skutečný endpoint ani hodinky.

Služba používá posledních 24 hodin od předaného now. Jde o posuvné okno, nikoli dnešek od půlnoci. SQL zahrnuje oba časové kraje včetně. Vylučuje manual a mock, kalibrace, smazané řádky a budoucnost. Sdílený kvalitativní filtr vyřadí sensor_inactive, sensor_expired, warmup a frozen. Neoznačené historické řádky, trend_unreliable i neznámé jiné názvy příznaku projdou, protože filtr je seznamem vyloučení. Dotaz čte source, timestamp a value; sám nedělá DISTINCT ani řazení.

Pokud je celkem méně než 12 řádků, vrátí None. Při více zdrojích zavolá reportovou arbitráž a vezme její celkový primary, ale nepoužije jednotlivé časové segmenty. Celé okno tak zastupuje jeden zdroj. Když arbitráž selže nebo neposkytne vítěze, vyhraje zdroj s nejvyšším počtem řádků; při rovnosti lexikograficky vyšší název. Náhradní větev sama nekoriguje různou kadenci senzorů.

Po výběru zdroje se vynechají hodnoty None a znovu vyžaduje nejméně 12. Dvacet řádků různých senzorů tedy nemusí stačit, pokud vybraný zdroj má jen pět. Není však vyžadováno, aby 12 řádků pokrývalo různé časy nebo celou hodinu. Minimum je projektová zobrazovací brána, nikoli potvrzení dostatečné dlouhodobé statistiky. Klinický konsenzus uvádí pro standardizované CGM posouzení záznam 14 dní a přibližně 70 % dostupných dat; tím nevaliduje zdejší minimum 12 bodů. [Battelino a kol., 2019, tabulka 2](https://diabetesjournals.org/care/article/42/8/1593/36184/Clinical-Targets-for-Continuous-Glucose).

## Podíl měření a podíl času mohou být různé

Hodinková služba předává společným funkcím samotné hodnoty bez vah. Každé měření má stejnou váhu. Report a hlavní statistická cesta předávají časové váhy. Sdílejí definice pásem, ale při nepravidelném vzorkování nemají stejný jmenovatel.

Příklad: hodnoty 3, 3, 6 a 6 mmol/L v minutách 0, 1, 60 a 65. Bodově jsou dvě ze čtyř v cíli, tedy 50 %. Aktuální časové pravidlo dává prvním dvěma bodům dohromady 9 minut a druhým dvěma 15 minut, tedy 62,5 % v cíli. Oba výsledky vznikají ze stejného pásma 3,9–10,0; rozdíl je ve vážení. Porovnání hodinek s reportem musí navíc sjednotit okno a vybrané zdroje.

Osobní rozklad tvoří below + tir + tar. Pevné klinické tbr pod 3,9 je další údaj. Při cíli začínajícím na 3,5 je hodnota 3,7 zároveň v osobním cíli i pod 3,9; není správné tyto dvě kategorie sčítat jako oddělené díly. Při obrácených osobních mezích se překrývají i below a tar. resolve_targets je sám neuspořádá a při přímém předání 10/4 může rozklad dát 200 %. Ověření této interní větve nedokládá, že ji nabídne běžná profilová obrazovka.

Procenta se zaokrouhlují na jednu desetinu a průměr na dvě. Výsledek WindowStats je neměnný. Diagnostická vlastnost bands_sum_to_100 má deklarovanou toleranci 0,1 bodu, ale pro 33,3 + 33,3 + 33,3 vyjde strojová odchylka 0,10000000000000853 a vrátí False. V aktuálním runtime routeru se tato vlastnost nepoužívá pro přenos ani jako brána: samotná trojice zůstává ve výsledku. Nejde tedy o důkaz ztraceného přehledu na hodinkách.

## Co drží serverová mezipaměť

Cache je v paměti jednoho procesu, má životnost 60 sekund a nejvýše 512 klíčů. Klíč tvoří účet, obě osobní meze a přesná délka okna v sekundách. Změna cíle proto dostane jinou položku. Ukládá se i None, takže opakovaný dotaz člověka bez dat nemusí ihned znovu číst databázi.

Klíč neobsahuje now, časové pásmo ani parametr min_readings. Dvě programová volání se stejným klíčem proto mohou krátce vrátit tentýž objekt i pro jiné datum snímku nebo přísnější minimum. Běžný endpoint používá jednotné výchozí minimum a aktuální čas; pro historické výpočty nebo porovnávání parametrů se musí použít use_cache=False. Při přesné rovnosti konce platnosti s monotónními hodinami již položka neplatí.

Po vložení nového vzorku se tato cache automaticky neinvaliduje v této službě. Po dobu platnosti může vrátit předchozí počet i procenta. Při naplnění nejprve vyřadí propadlé položky, a pokud je stále plná, vyprázdní celou. Není to LRU. Nemá ani per-key koordinaci souběžných výpočtů, takže dva současné chybějící požadavky mohou udělat stejný dotaz. clear_cache působí jen v aktuálním procesu a není doloženo jeho automatické volání při ingestu.

Serverových 60 sekund je jiná lhůta než [widgetové stáří stažených statistik](../uzivatel/garmin-widget.md). Obnovení displeje samo nezaručuje okamžitý nový databázový výpočet. V odpovědi se musí zachovat délka okna, počet měření a jednotka průměru. Volající router převádí mmol/L na požadovanou zobrazovací jednotku; procenta se nepřevádějí.

## Předpoklady časových vah a pokrytí

Body musí být před voláním vahy_casem a pokryti_casem vybrané do požadovaného okna. Argument okno omezuje jednotlivé strany podpory, ale sám nezahodí cizí bod. Jediný čas 100 minut před desetiminutovým oknem stále dostane podporu 7,5 minuty na jedné straně. Z toho plyne, že obecný komentář o automatickém ořezu na sjednocení uvnitř okna není platný pro libovolné nefiltrované vstupy.

Dny_s_daty_okna předvýběr provádí: pro každý úsek vybere [začátek,konec) a teprve pak počítá pokrytí. Proto se pravý kraj do nezapočte. Částečný nejstarší úsek může přidat celý kvalifikovaný den, například deset minut plně doložených jedním bodem uprostřed. Tento počet není obecně počet celých kalendářních dnů nosení senzoru.

Po změně R5 se součet statistických vah liší od samostatného pokrytí u výpadků. Váhy směrem do mezery nad 16 minut používají bližší nebo typický půlodstup; pokrytí ponechává omezení na 7,5 minuty. Matematická karta uvádí oba algoritmy odděleně. Rovnoměrná vnitřní řada dává stejné váhy, ale vnější body bez ořezu mají vlastní podporu, takže ani zde nelze bez podmínek slíbit totožnost bodového a časového výsledku.

## Typové a hraniční smlouvy knihovny

Pásma a průměr sdílejí převod hodnot/vah, který při různé délce vyhodí ValueError. Dále se jejich cesty liší: pásma při kladném celkovém součtu zachovají i jednotlivé záporné váhy, zatímco průměr je vyřadí. Do běžných výpočtů proto mají vstupovat konečné nezáporné časové váhy. Syntetické váhy −1 a 2 vytvořily u pásem −100 % pod cílem a 200 % v cíli; jde o meze pomocníku, ne běžné hodnoty generované časovým algoritmem.

Průměr při úplné absenci kladných vah používá bodový fallback. U opakovaně čitelných listů funguje, ale jednorázové generátory už mohou být prvním průchodem vyčerpané a druhé čtení vrátí nuly. Vážený percentil naproti tomu bez kladných vah vrací None. Navíc používá zip bez kontroly stejné délky, takže nadbytek hodnot či vah tiše zkrátí.

Nevážený percentil očekává p v rozsahu 0–100, ale neověřuje ho a některé hodnoty mimo rozsah vyhodí IndexError. Vážený percentil krajní p saturuje. Obecná CONGA očekává kladný horizont a dostatek párů pro výběrovou SD; změna min_pairs na 1 může dovolit cestu, na které statistics.stdev vyhodí. Tyto programové parametry nejsou uživatelským léčebným nastavením.

LBGI/HBGI a ADRR vynechají nekladné hodnoty, ale velmi malá kladná hodnota mimo aplikační fyziologický rozsah může rozbít reálnou logaritmickou transformaci. Pro ověření jsme použili pouze syntetický vstup. Statistická knihovna neprovádí úplnou validaci každého cizího datového souboru.

## Obecné helpery a aktivní report

Obecná CONGA v knihovně hledá nejbližší bod k přesnému časovému cíli. Reportová varianta používá jiné párování. Obecné AGP má výchozí pětiminutové bloky a minimum dva body, které mohou pocházet i ze stejného dne. Aktivní report používá patnáctiminutové vážené sloty a samostatné brány počtu dnů. Tyto cesty popisuje [matematická karta](../medicina/statistiky.md); samotné shodné označení AGP nebo CONGA není dostatečnou specifikací.

GMI dostupnost a jeho hodnota jsou také oddělené funkce. Počet dnů None zachovává kompatibilní stav ok, ačkoli sám kvalitu nedokazuje. Zaokrouhlení procent před převodem na mmol/mol je projektové pořadí zobrazení. Původ regresní rovnice je doložen samostatně v bibliografii; shoda softwarového příkladu není novou klinickou validací. [Karta GMI a ostatních ukazatelů](../medicina/statistiky.md).

## Pevné hodnoty a jejich účinnost

Tyto hodnoty jsou přímo v Python kódu, nejsou uživatelskými přepínači prostředí. Změna vyžaduje změnu kódu a načtení nové verze procesu. Parametry jednotlivých funkcí mohou část pravidel přepsat; takové volání musí zachovat uvedené předpoklady.

| Klíč | Hodnota / jednotka | Použití |
|---|---|---|
| MGDL_PER_MMOL | 18.0 | Sdílený převod backendu; GMI a rizikové transformace používají tento faktor. |
| GMI_DNY_PLNE / GMI_DNY_MIN | 14 / 10 dnů | Stav dostupnosti GMI. |
| TAR_STD_THRESHOLD / TAR2_THRESHOLD | 10.0 / 13.9 mmol/L | Pevné standardní hyperglykemické hranice. |
| VAHA_POLOMER_MIN | 7.5 min | Maximální podpora na stranu bodu. |
| VYPADEK_MIN | 16 min | Výpadková větev vah; rovnost ještě není výpadek. |
| RIDKA_DATA_OD_MIN | 10 min | Řídká část pokrytí; rovnost už je řídká. |
| NEJISTOTA_TIR_TABULKA | 90→2.0,60→2.5,30→3.5,14→5.1,7→7.2 | Dny→procentní body; rozsah odborné interpretace v bibliografii. |
| NEJISTOTA_TBR_14_DNI | 2.0 procentní body | Samostatná tabulková hodnota TBR, nikoli univerzální nejistota všech podílů. |
| DEFAULT_WINDOW | 24 hodin | Posuvná hodinková statistika. |
| MIN_READINGS | 12 hodnot | Kontrola před a po volbě zdroje. |
| DEFAULT_TIR_LOW / DEFAULT_TIR_HIGH | 3.9 / 10.0 mmol/L | Náhrada nepravdivých profilových mezí. |
| NON_SENSOR_SOURCES | manual,mock | Výslovně vyloučené názvy ze statistického SQL. |
| CACHE_TTL_S / CACHE_MAX_ENTRIES | 60 s / 512 položek | Mezipaměť jednoho procesu. |
| _cache | zpočátku prázdná mapa | Provozní lokální stav, nikoli trvalá konfigurace. |

## Časová osa a důkaz

Commitové doklady B18, B21 a B19 z 2. 10. 2026 pokrývají nové standardní pásmo, časové váhy a dostupnost GMI. R5 je v historii zaznamenáno 2. 10. ve 22:45 s místním offsetem +02:00, zatímco jeho komentář uvádí 3. 10. Čistopis vychází z nynějšího kódu; datum komentáře není vydáváno za doklad nasazení. Stav vydání je veden v [evidenci verzí](../zmeny/vydani.md).

Dne 16. 10. bylo provedeno 165 izolovaných kontrol tehdejších dvou celých modulů. Tento výsledek není novým vykonáním současné varianty s faktorem 18,0. Aktuální konstantu, dva převodní helpery a vymezené návaznosti potvrdila statická revize 29. 10.; GMI i rizikové transformace používají změněný převod, proto jejich stará numerická očekávání nelze automaticky přenést. Původní SQL běželo pouze na syntetickém SQLite v paměti. Reportová arbitráž byla řízená náhrada; její vlastní algoritmus při tvorbě dokumentace nebyl vykonán. První běh zachytil rozpor desetinné tolerance, zachovaný jako samostatný doklad; finální výsledek popisuje současné chování bez opravy aplikace. Neproběhl průchod skutečnými hodinkami, produkčními daty ani odborné převzetí výpočtů.


[Reportový výběr zdrojů a dostupnosti](report-cgm-vyber-a-pokryti.md) navazuje 31 kartami. Odlišuje časové procento od řadicího skóre zdroje a nominálních chybějících hodin; vymezuje pořadí kvality a krátké předání senzoru.
