# Pravidla alarmů a prediktivních upozornění

[Matematická příručka](README.md) · [Návod upozornění](../uzivatel/upozorneni.md) · [Tok CGM](../technika/pruchody.md)

**ID oblasti:** `CALC-ALARM`. **Produktový stav:** aktivní podmíněné mobilní cesty, navazující serverové podklady. **Důkaz:** rozbor implementace; tato karta neprokazuje klinickou účinnost ani skutečné doručení na zařízení. Pravidla a výchozí prahy jsou chováním GlucoBite. Nejsou zde odvozována jako univerzální léčebné doporučení z obecné literatury.

## Výběr a přijetí měření

`BackgroundCgmService._bgSyncCGM` vybírá dostupné série a jejich prioritu. Alarmová větev používá `selectAlarmSeries`; následně `checkGlucoseAlarm(value, trendMmolPerMin, readingTimestamp, sourceId)`. Vstupní glykémie je v mmol/L a rychlost v mmol/L/min. Čas měření se nesmí nahradit časem stažení staré série.

Je-li čas měření zadán, musí být nejvýše „teď“ a přísně novější než poslední přijatý čas daného zdroje. Stejný nebo starší čas se odmítne. Přijatý čas se uloží ještě před kontrolou stáří. Pokud stáří v celých minutách přesahuje nastavený interval ztráty signálu, prahové a trendové posouzení se už neprovede. Důsledek: technický záznam cyklu může být aktuální, i když tento průchod nevyhodnotil čerstvou glykémii.

Kompatibilní volání bez času tuto bránu neprovádí; takové volání nelze použít jako důkaz čerstvosti. Produkční cesty musí předávat čas skutečného měření. Identita zdroje odděluje stav pro poslední měření a předchozí hodnotu; existuje i starší společný fallback.

## Prahové a trendové pravidlo v pořadí

1. Vyhodnotí se první hodnota nebo překročení vysokého a nízkého prahu. Rovnost se počítá jako dosažení prahu. Bez předchozí hodnoty stačí samotná hodnota na/nad vysokým nebo na/pod nízkým prahem.
2. `_fireThresholdAlarm` při každém příslušném volání posuzuje 90sekundové potlačení stejného směru, není-li hodnota horší. Low je horší nižší a high vyšší. Čas pokusu se zapisuje před pluginem a neprokazuje doručení.
3. Samostatně se posoudí opakování trvajícího nízkého prahu nejdříve po 15 minutách, s předchozí i současnou hodnotou≤prahu a měřením nejvýše 15 minut starým. Potřebuje nový bod propuštěný předchozími branami a platný čas posledního pokusu. Vysoký práh tuto větev nemá. Před čtením společného času při zapnutém low a hodnotě≤prahu se provede reload předvoleb; nejde o atomický zámek.
4. Uloží se předchozí hodnota zdroje. Při value<3,9 se může zobrazit samostatná výzva zaznamenat léčbu, nejvýše po 60 minutách podle vlastního časového klíče.
5. Je-li znám číselný trend, rychlý růst nastává pro rate>rapidRiseThreshold a rychlý pokles pro rate<−rapidFallThreshold. Tyto dvě větve jsou if/else if.
6. Běžný růst vyžaduje value>risingThreshold a0<rate≤rapidRiseThreshold; má 30minutový cooldown. Běžný pokles vyžaduje value<fallingThreshold a−rapidFallThreshold≤rate<0; současná větev cooldown helper nevolá.
7. Proaktivní pravidlo může při rate<−0,02, aktuální místní hodině v uloženém seznamu a fallingThreshold<value≤fallingThreshold+1,5 vytvořit jemné upozornění; má vlastní 30minutovou mez.

Nové opakování není nezávisle naplánovaná notifikace. Chybějící, duplicitní či neaktuální data mohou jeho posouzení zastavit. [Podrobná karta opakování](../technika/alarmy-prah-a-opakovani.md) uvádí přesné milisekundové hrany, rozdíl čistého helperu od celého průchodu a doložené meze souběhu/posunu hodin. Toto pravidlo je vlastní volba GlucoBite bez nově doložené klinické účinnosti.

Výchozí nízký/vysoký práh je 3,9/10,0 mmol/L, běžný růst/pokles 6,5/4,5 mmol/L a obě rychlosti 0,20 mmol/L/min. Konkrétní uživatelská hodnota v předvolbách má přednost. Starší klíče mají fallback jen v určených větvích; nelze libovolně zaměňovat všechna dřívější nastavení.

## Ztráta dat a nezávislá pojistka běhu

Minutový `_checkAlarms` posuzuje poslední známý čas měření. Při stáří větším než nastavená mez (výchozí 15 minut) vzniká upozornění na ztrátu signálu s opakováním nejvýše po 30 minutách. Čas v budoucnosti se pro tuto větev považuje za neplatný/stárnoucí údaj. Pokud žádné měření dosud neexistovalo, větev s posledním časem nula tento alarm nevydá.

`BackgroundMonitorWatchdog` naplánuje oznámení na aktuální čas +45 minut. Při dalším heartbeat ho nepřesouvá, pokud zbývá více než 25 minut; jinak se pokusí znovu naplánovat +45 minut. Úspěch plánování se uloží, neúspěch odstraní záznam naplánovaného času. `armWatchdogOnDelivery` vyžaduje zapnuté monitorování a neprázdný seznam, nikoli nové samostatné klinické posouzení každé položky. Proto se stav pojistky nesmí interpretovat jako důkaz čerstvé bezchybné alarmové série.

Při vypnutí monitorování se pojistka ruší. Naplánování používá absolutní čas a Android `exactAllowWhileIdle`; budoucí doručení zůstává závislé na oprávnění a systému.

## Lineární předpověď na 30 minut

`HypoPredictionAlert.build` počítá `raw = current + 30 × ratePerMin`. Pokud `raw` není menší než zadaný práh hypo, nevrátí upozornění. Pozadí před voláním vyžaduje použitelnou sérii, nejméně tři body, záporný trend a dostatečnou posloupnost poklesů. Podmínka IOB v této cestě připouští neznámé IOB nebo IOB alespoň 1 U; neznámý údaj tedy není totožný se známou nulou. Vnější cesta omezuje opakování na 30 minut.

| Podmínka rendereru | Výsledek |
|---|---|
| `raw ≥ 2.2` mmol/L | Číselný odhad se smí zobrazit |
| `raw < 2.2` | Číslo odhadu se skryje, text popisuje prudký pokles |
| `current > carbsAdviceMaxMmol` | Gramáž se potlačí důvodem `high_glucose` |
| Jinak `raw < 2.2` | Gramáž se potlačí důvodem `unreliable_prediction` |
| Ani jedna překážka | Gramy = celé zaokrouhlení `(hypoThreshold - raw) / 0.3`, omezené na 5–40 g |
| `raw < 3.0` nebo skrytý odhad | Naléhavější varianta textu |

Hranice 2,2 mmol/L je pevná projektová mez rendereru. Dokumentace ji neoznačuje za obecnou mez měřitelnosti všech senzorů, i když současný text upozornění používá takovou formulaci. Koeficient 0,3, lineární pokračování trendu i omezení gramáže jsou vlastní heuristiky; tato karta jim nepřipisuje klinickou validaci.

**Syntetické příklady:** při 5,0 mmol/L, trendu −0,05 a prahu 3,9 vychází odhad 3,5 mmol/L. Je-li povolená rada při aktuální hodnotě 5,0, surový výpočet gramů je 1,33, zaokrouhlí se na 1 a spodní mez z něj udělá 5 g. Při 5,0 a −0,10 vychází 2,0: číslo i gramy se skryjí. Při 7,0 a nulovém trendu nevznikne prediktivní upozornění. Jde o příklady chování softwaru, nikoli pokyny k léčbě.

## Další serverové a plánované podklady

Pozadí získává skóre rizika z `/statistics/hypo-risk`; při skóre alespoň 70 může odeslat zprávu s 30minutovým odstupem. Noční vzorec se načítá večer mezi 18. a 22. místní hodinou; vyžaduje serverový příznak a nejméně dva případy, s vlastním denním omezením. Samotné přepínače nedokládají dostupnost serveru ani dat potřebných k výpočtu.

Kontrola po jídle má deduplikaci podle ID události sdílenou mezi popředím a pozadím. Rezervace probíhá před pokusem o zobrazení. Mobilní renderer považuje zprávu za starou po `mealTimestamp + 2 h 45 min + 30 min`. Starou zprávu zobrazí tiše a bez aktuálního pokynu jíst nebo korigovat. Chybí-li čas jídla, renderer vrací stav „není stará“; nelze z toho odvozovat prokázanou čerstvost. Přesný serverový výběr událostí patří ke kartě jídla a následného vyhodnocení.

## Hranice důkazu

Zobrazení volá systémový plugin a až potom zapisuje místní historii. Android může zvuk potlačit podle kanálu či režimu. Předchozí kroky mohou mít už uložený deduplikační čas, takže jeden neúspěšný pokus nelze obecně považovat za bezpečně opakovatelnou operaci bez vedlejšího účinku.

Potřebné kontroly zahrnují rovnost prahů, opakovaný/pozdní/budoucí čas, souběh zdrojů, vypnutí oprávnění, restart, vypršení relace, výpadek sítě, potlačení číselné predikce a chování při dlouhé mezeře. Skutečné device testy nejsou nahrazeny statickým rozborem. Vnitřní rozpory textů a větví jsou vedeny v registru nálezů; aplikační chování se při dokumentování nemění.

## Serverové předvyhodnocení jídla a proaktivní okna

Samostatná [karta serverových pravidel](../technika/alerty-server.md) zachycuje CALC-POSTMEAL-SERVER-CHECK a CALC-PROACTIVE-SCHEDULE-WINDOWS: okno jídla 90–150 minut, nejvýše dvacetiminutové stáří vybraného CGM, klasifikaci před zaokrouhlením a místní večerní okna proaktivního monitoru. Výběr CGM této kontroly neobsahuje stejné filtry jako jiné výpočty. Proaktivní monitor zapisuje notification_log; tento zápis sám neprokazuje zobrazení telefonem. Jde o doložená pravidla implementace, bez doložené klinické validace těchto konkrétních prahů a oken.

[Zpětné hodnocení upozornění](zpetne-vysledky.md) vysvětluje pozdější hit/miss/na. Tento výsledek neřídí okamžité zobrazení a sám neprokazuje doručení. Nedostatečně pokryté okno se nemá automaticky číst jako planý poplach.

[Rizikové hodiny](proaktivni-signaly.md) jsou sestaveny z četností nízkých CGM řádků. Telefon je může použít pro další časné upozornění při klesání. Přesné podmínky, cache a odlišnost pásma profilu a zařízení popisuje [mobilní návaznost](../technika/proaktivni-signaly.md).

[Serverové rizikové skóre a noční vzorec](rizikove-skore-a-nocni-vzorec.md) mají samostatný úplný rozbor. Low0 může vzniknout i bez vstupů a noční vzorec počítá dny s jednotlivým nízkým bodem, nikoli epizody s minimálním trváním. Podkladové API samo oznámení neposílá.

[Přesné mobilní pravidlo kontroly po jídle](../technika/oznameni-po-jidle.md) uvádí ostrou hranici 3 h 15 min od času jídla, chybějící čas, rozdílné texty a omezení opakování. Text high používá pevné číslo 10 bez nového porovnání CGM; tento renderer není novým klinickým výpočtem.

## Současné texty a stáří dat

Sdílený textový modul formátuje mmol/l na jednu desetinu a rychlost na dvě s českou čárkou. Pro skóre rizika z pozadí přidá při známém cgm_age_min≥5 údaj o stáří, aniž by tím změnil rozhodovací podmínku odeslání. Chybějící dovětek není důkaz čerstvosti. [Texty a jejich odpovědnost](../reference/mobile/texty-alarmu.md) jsou oddělené od klinického významu skóre.


[Přesný vstup rychlosti](cgm-rychlost.md) odděluje společný sklon od alarmové pojistky. Dostupnost rychlosti sama není důkaz čerstvosti ani doručení upozornění.

[Úplný technický rozbor nezávislé pojistky](../technika/monitor-watchdog.md) doplňuje význam 45/25min, částečné zápisy a doloženou hranici neprázdného seznamu. Nejde o nové klinické schválení.


## Připomínka není záznam podání

[Denní připomínka a její náhradní doručení](../technika/cgm-pripominky-a-kontroly.md#denni-pravidlo) používají místní kalendář, odložení a technické markery. Nemění samy podanou dávku. Absence ID budíku v pending seznamu vede v kódu k doplnění historie, ale neprokazuje pohled, zvuk nebo injekci. Také kontrola ztráty signálu [zapisuje čas pokusu před show](../technika/cgm-pripominky-a-kontroly.md#ztrata-signalu); výjimka zobrazení tento cooldown nevrací. Intervaly a chybové hranice jsou provozním pravidlem aplikace, nikoli dokladem klinické spolehlivosti.

[Úplné mobilní brány skóre, predikce a nočního dotazu](../technika/cgm-navazujici-upozorneni.md) uvádějí také neznámé IOB, pevný predikční práh 3,9, rozdíl query markeru a vydaného upozornění a vztah jednotlivých catch. Jde o implementaci, nikoli novou klinickou validaci.

[Individuální renderer predikce hypo](../reference/mobile/predikce-hypo-renderer.md) vysvětluje číselnou i bezčíselnou větev. Samotná konstrukce textu nepotvrzuje spuštění alarmové cesty ani doručení.
