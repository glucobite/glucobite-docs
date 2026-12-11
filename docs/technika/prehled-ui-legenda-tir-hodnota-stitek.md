# Přehled: legenda grafu, pruh TIR a prezentační hodnoty

[Technická příručka](README.md) · [31 úplných referenčních karet](../reference/mobile/prehled-ui-legenda-tir-hodnota-stitek.md) · [Uživatelský Přehled](../uzivatel/prehled.md) · [Obrazovka a obnova](prehled-karty-a-obnova.md) · [Pravidla čísel a grafu](../medicina/zobrazeni-prehledu.md)

## Čtyři malé moduly a hranice jejich práce

Legenda vyhlazování, pruh TIR, velká hodnota glykémie a stavový štítek jsou prezentační součásti. Tato kapitola vlastní jejich celé čtyři soubory a 31 jednotek. Neprovádí novou revizi velkého grafového algoritmu, výpočtu TIR, výběru senzoru nebo alarmů. Hotový nápis, procento nebo barva samy neprokazují aktuální měření ani klinickou správnost.

| Součást | Co dostává | Co sama dělá | Co zajišťuje okolí |
|---|---|---|---|
| `ChartSmoothingLegend` | Hotový text a styl | Popisek, info ikonu a vysvětlující dialog | Zvolený režim a skutečné kreslení křivky |
| `ExpandedHitArea` | Dítě a dvě rozměrové volby | Svisle rozšířený hit region | Dostupné místo rodiče a klikací dítě |
| `TirBar` | Již vypočtená procenta a volby legendy | Poměrové barevné segmenty a text | Původ měření, časové okno a definici metrik |
| `BigGlucoseReadout` | Hodnotu, cíle, texty a případnou barvu | Číselný text, zónovou barvu a symbol | Dostupnost a stáří hodnoty |
| `StatusBadge` | Text, variantu a případnou ikonu | Obecný barevný štítek | Význam předaného stavu a použití na obrazovce |

Privátní renderový obal a `_LegendItem` jsou samostatně popsané skutečné definice. Celkem sedm tříd vlastní 27 polí; sedm explicitních konstruktorů má úplný zdrojový podpis a rozšířený typový kontrakt. Nové callable identity pro samotná pole nevznikají.

## Legenda pod grafem a vysvětlení

V `DashboardPage` se sestaví text **Cíl {low}–{high} · {mode}** z osobních cílů formátovaných `mmolUi` a z `state.cgmSmoothingEnabled`. Režim je **Vyhlazeno** nebo **Surová data**. Stejný flag caller předá grafu, kde se mezi původními body a smoothing helperem rozhoduje mimo legendu. Karta legendy sama nezná pole měření a neprovádí průměrování ani změnu uložených bodů.

`ChartSmoothingLegend.build` vykreslí dodaný text a info ikonu, obalí je `InkWell` a přidá `Semantics(button:true)` s lokalizovaným vysvětlujícím labelem. Tap deleguje `_vysvetlit(context)`. Metoda vezme lokalizaci a vrátí `showDialog<void>` s titulkem **Vyhlazeno / Surová data**, posuvným vysvětlením a tlačítkem **Rozumím**. Klíč tohoto tlačítka v lokalizaci je `infoButtonOk`; skutečný český text je Rozumím. Jeho callback pouze `Navigator.pop(ctx)`, nepřepíná preference a neukládá potvrzení správnosti grafu.

Cílový tap callback má rozhraní `void`; vrácenou `Future<void>` dialogové metody UI nečeká. Nejde o tvrzení o přesném analyzérem odvozeném typu closure. Není zde busy gate, lokální catch nebo blokace opakovaného otevření. Lokalizace a Navigator jsou předpoklady; zdrojový obal není provedenou zkouškou čtečky obrazovky či konkrétního telefonu.

## Rozšíření dotyku bez vyššího grafového řádku

`ExpandedHitArea` je `SingleChildRenderObjectWidget`. Má `minHeight=kMinInteractiveDimension`, `extendBelow=0` a required dítě. V Přehledu se používá `extendBelow:10`; vlevo je legenda dávek a jídel v `IgnorePointer`, vpravo klikací vysvětlení a pod řádkem v témže Column mezera 10.

Privátní `_RenderExpandedHitArea` dědí `RenderProxyBox` a nemá vlastní layout override. Pro rozšířený hit obdélník používá:

```text
extra = max(0.0, minHeight - size.height)
below = min(extendBelow, extra)
above = extra - below
hitRect = Rect.fromLTRB(0, -above, size.width, size.height + below)
```

Při velikosti dítěte 100×20, cílové výšce 48 a přídavku dolů 10 vychází obdélník (0,-18,100,30). To je ručně odvozený příklad, nikoli spuštěné měření layoutu. Původní layout zůstává podle dítěte. Šířka se nerozšiřuje. Argumenty nejsou validovány na konečnost/nezápornost a `below` není obecný clamp od 0; záporné `extendBelow` nelze považovat za ověřený rozměrový režim.

Hit uvnitř původní `size` se předá super beze změny. U vnějšího bodu se nejprve odmítne poloha mimo `hitRect` nebo empty size. Jinak se zachová x a y přesune na střed dítěte, pak se opět deleguje super hit test. Je to změna souřadnice předané do hit testu, nikoli doklad transformace skutečně doručených `PointerEvent`; fyzický tap nebyl vyzkoušen. Dítě musí hit přijmout a rodič musí vůbec dovolit vstup do tohoto regionu. Rozšířený obal tedy není zárukou libovolně dostupné 48 dp plochy, vodorovného rozšíření nebo zachycení dotyku přes `IgnorePointer`.

`updateRenderObject` provede cast na privátní render a přiřadí obě double pole přes settery. Settery samy nevolají `markNeedsLayout` nebo `markNeedsPaint`; geometrie čte aktuální hodnoty při dalším hit testu. Tato lokální práce nemění výšku grafu ani CGM data.

## Pruh TIR je prezentace hotových procent

`TirBar` bere required `inPct`, `lowPct`, `highPct`, dále výšku 14, zapnutou legendu, tři volitelné názvy a nullable `titrPct`. Nepočítá procenta z časové řady, neověřuje coverage a nevynucuje součet 100 nebo interval 0–100.

Bar má data, pokud je alespoň jeden ze tří podílů větší než 0. V pořadí v cíli/pod/nad vykreslí jen kladné segmenty. Každému předá relativní flex `(pct * 10).round().clamp(1,1000)`. Jde o vzájemné rozdělení dostupné šířky, nikoli nové statistické procento. Velmi malý kladný podíl má nejméně flex 1 a velmi velký nejvýše 1000. Popisek však dál používá původní číslo; poškozený součet nebo hodnota nad 100 se tím neopraví.

Pokud žádné ze tří čísel není kladné, bar má neutrální `DT.surface2`. Legenda se při svém zapnutí stále může zobrazit, včetně nulových nebo záporných textů. `showLegend=false` vrátí samotný bar ještě před čtením lokalizace a skryje i případný TITR řádek. Null názvy použijí lokalizační default; prázdný string je skutečný předaný název, nikoli null fallback.

Nullable `titrPct` má vlastní význam: null řádek skryje,0 jej při zapnuté legendě zobrazí. Tečka je vždy neutrální `DT.text3`, bez přepínání podle cílového procenta. Samotný TITR nezapne hlavní `hasData`. Zdroj zde nevypočítává ani neposuzuje klinický cíl TITR.

Formátovač `_fmt` u celočíselné hodnoty použije `toStringAsFixed(0)`, jinak `mmolText` s jednou desetinou a jazykem z `localeName.split('_').first`. Pro české 65.7 tedy očekává text 65,7, pro 66.0 text 66. Znak procenta přidává legenda nebo lokalizovaný TITR text. Nejde o převod mmol/L/mg/dL.

## Dva skuteční callerové TIR

Dashboardový `_TirCard` má vlastní nadřazený `hasData` podle tří výsledných podílů. Pokud není, místo `TirBar` ukáže lokalizované **Bez dat**. Nuly výchozího stavu proto nelze automaticky vydávat za zobrazený platný časový podíl. Při datech předá klientské výsledky z `DashboardState.tir`, včetně `tightRange`.

`tirBarStatistik` na inzulinové statistické stránce naopak předává `CGMStats.tirPercent`, `belowTargetForBar`, `tar1Percent` a samostatný nullable TITR. Také používá jiný popisek dolního pásma. Pruh není důkazem, že oba callerové používají stejný zdroj, výpočet nebo časové vážení. Jejich pravidla mají vlastní přijaté [karty statistik](../medicina/zobrazeni-prehledu.md); zde se pouze dokládají skutečné parametry volání.

## Velké číslo, cílové hranice a barva

`BigGlucoseReadout` dostává canonical double v mmol/L. `mmolUi` jej formátuje na jednu desetinu podle jazyka; `unit` se pouze vypíše vedle. Předání textu mg/dL samo hodnotu nepřepočítá. Dnešní dashboardový caller jednotku nepřepisuje a předává `reading.value` i osobní cíle.

Pokud `color` není předán, použije sdílený `glucoseColor`. Pro konečnou hodnotu a správně seřazené konečné meze platí jeho zónové hranice: pod low je low, nad high je high, rovnost oběma mezím patří inRange. Symbol **▲** se přidává pouze při chybějícím explicitním color a zóně high. Jakýkoli override barvy tento symbol potlačí, i kdyby měl stejnou barvu jako vypočtená zóna.

Nullable `trendText` a `sourceLine` řídí přítomnost samostatných částí. Prázdný string je pořád nenull a nevypíná rozestupy větve. Widget nemá timestamp ani vlastní kontrolu dostupnosti, stáří nebo věrohodnosti čísla. Nadřazená obrazovka při příliš staré hodnotě vybírá jiný panel a v jiné staré větvi předává šedou barvu a trend null. Zelené číslo samo není zkouška živosti měření či klinické správnosti.

## Obecný štítek a jeho dosažitelnost

`StatusBadgeKind` obsahuje good/warn/bad/neutral/info. `StatusBadge` je exportován přes `widgets/ds/ds.dart`. Omezené hledání doslovných instančních volání v `mobile/lib` našlo jeho konstruktor, ale nedoložilo dnešního callera na obrazovce. Je tedy popsaný jako existující reusable součást, nikoli vymyšlená hotová uživatelská funkce nebo nově zrušený kód.

Constructor bere required label, default neutral kind a nullable ikonu. Build volí páry tokenů: good=(gluInTint,good), warn=(gluHighTint,warn), bad=(gluLowTint,bad), neutral=(surface3,text2), info=(infoTint,info). Sestaví pill Container s padding 10/4, volitelnou ikonou a textem. Nemá onTap, datový probe nebo vlastní `Semantics(button:true)`. Varianta good je pouze předaná vizuální volba a neověřuje pravdivost textu.

## Samostatná technická pravidla prezentace

Následující dvě karty dávají vlastní identitu rozhodování tohoto rendereru. Nepřejmenovávají [bodový výpočet CALC-DASH-TIR ani samotné vyhlazování CALC-DASH-SMOOTH](../medicina/zobrazeni-prehledu.md) a neobnovují jejich historické kontroly. Skupina CALC-DASH-COLOR má jiné vymezené členy IOB/Oura/Garmin; není automatickým zastřešením každé zelené barvy. Barvy zde nejsou klinickým stanoviskem.

<a id="calc-ui-tir-presentation"></a>
### CALC-UI-TIR-PRESENTATION: Relativní segmenty a texty hotových TIR procent

**Vstupy:** Tři dodaná double procenta,nullable TITR,showLegend a popisky/lokalizace; vlastní měření není vstupem widgetu.

**Výstup:** Pozitivní segmenty s omezeným flex, raw procentní texty a případný neutrální TITR řádek.

**Vlastní pravidlo:**

```text
hasData je logické OR tří pct>0. Každý kladný segment dostane flex=(pct*10).round().clamp(1,1000). Součet 100 se nevaliduje a clamp nemění vstupní procento. showLegend=false vrátí bar před lokalizací; null label použije default a TITR řádek vyžaduje nenull hodnotu i zapnutou legendu. Celé číslo se formátuje bez desetin, jiné s jednou desetinou podle locale. Kladné nekonečno vyvolá při round UnsupportedError před clamp; NaN>0 je false. Jde o prezentaci hotových procent, nikoli výpočet nebo opravu TIR.
```

Clamping upravuje pouze celočíselný `flex`. Není procentním přepočtem na součet 100 a nemění legendu. Přesné pixely navíc určuje layout a nebyly měřeny. Pro nečíselné hodnoty se odlišují dvě operace: místní primární Dart SDK uvádí u `round()` chybu `UnsupportedError` pro nekonečno/NaN, kdežto `roundToDouble()` nekonečnou/NaN hodnotu vrací beze změny. Do kladné segmentové větve NaN podle relačního kontraktu nevstoupí; odtud nelze zobecnit výsledek textového formátovače nebo tvrdit, že widget nikdy nevyhodí chybu.

**Konkrétní příklady — NOT_EXECUTED:**

| Případ | Vstup | Očekávání z doslovného zdroje |
|---|---|---|
| `CALC-UI-TIR-PRESENTATION-01` | `in/low/high=50/25/25, showLegend=true` | Pozitivní segmenty mají flex 500/250/250 v pořadí in-low-high; label používá původní procenta. |
| `CALC-UI-TIR-PRESENTATION-02` | `in/low/high=50/50/50` | Všechny tři flexy 500, labely 50/50/50 zůstanou; součet 150 není odmítnut nebo přepsán na 100. |
| `CALC-UI-TIR-PRESENTATION-03` | `in=0.01, low=high=0, locale cs` | Kladný segment dostane min flex 1 a ostatní chybějí. Label se zaokrouhlí na 0,0, což je jiná věc než prázdný bar. |
| `CALC-UI-TIR-PRESENTATION-04` | `in=150,low=50,high=0` | In flex je omezen na 1000 a low 500; původní label 150% není tímto clamp opraven. |
| `CALC-UI-TIR-PRESENTATION-05` | `in=0,low=-10,high=0,showLegend=true` | hasData=false a neutrální bar; legenda přesto formátuje -10%, protože nevaliduje raw hodnotu. |
| `CALC-UI-TIR-PRESENTATION-06` | `in=low=high=0,titrPct=0,showLegend=true` | Bar neutrální; TITR 0 se zobrazí neutrálně. Parent dashboardu může mít vlastní Bez dat větev a widget vůbec nevytvořit. |
| `CALC-UI-TIR-PRESENTATION-07` | `showLegend=false,titrPct=50` | Vrátí se bar před lokalizací/legendou; řádek TITR se nezobrazí. |
| `CALC-UI-TIR-PRESENTATION-08` | `in=positiveInfinity,low=high=0` | Kladná větev narazí na double.round nekonečném vstupu a podle přečteného SDK kontraktu vyvolá UnsupportedError ještě před clamp. Není lokální catch. |
| `CALC-UI-TIR-PRESENTATION-09` | `in=NaN,low=high=0` | `NaN>0` je false, takže tento vstup nevytvoří pozitivní segment. Není validací NaN; případný text dál řeší _fmt/formatter, ne round flexu. |

**Stav:** pouze zdrojový výklad a ruční očekávání. Lokální SDK je primární doklad čteného kontraktu, nikoli důkaz konkrétního APK. Nebyl proveden widget, render, algoritmus aplikace, klinické posouzení nebo nový původní test.

<a id="calc-ui-glucose-presentation"></a>
### CALC-UI-GLUCOSE-PRESENTATION: Zónová barva, explicitní override a nadcílový symbol

**Vstupy:** Canonical value mmol/L,low/high cíle,optional Color a již hotové texty. Žádný timestamp nebo dostupnostní flag.

**Výstup:** Formát čísla, barva a podmíněný▲; jednotka je text bez převodu.

**Vlastní pravidlo:**

```text
Explicitní color má přednost. Bez něj glucoseZone testuje nejprve value<low, potom value>high a jinak inRange; glucoseColor mapuje tři zóny na DT.gluLow/DT.gluHigh/DT.gluIn. Symbol▲ je pouze při color==null a zóně high. Při konečné hodnotě a správně seřazených konečných mezích jsou rovnosti uvnitř. Implementace nemá finite/ordering guard: při NaN hodnotě jsou obě porovnání false a zůstane default inRange; totéž platí při obou NaN mezích. Jedna NaN mez vypne jen příslušné porovnání, druhé může zvolit low nebo high. Obrácené meze řídí pořadí if. mmolUi formátuje jednu desetinu, unit je pouze text bez převodu.
```

Podmínka pro ▲ vždy respektuje přítomnost override, nikoli skutečné stáří. Při `NaN` jsou podle přečteného primárního SDK porovnání `<` a `>` nepravdivá; zde proto může zónový helper skončit v `inRange`, aniž ověřil konečné číslo. To je syntetická mez smlouvy, ne doložený výskyt chybných dat na telefonu. Konečné a správně seřazené meze jsou předpoklad běžné interpretace cíle; constructor je sám nevynucuje.

**Konkrétní příklady — NOT_EXECUTED:**

| Případ | Vstup | Očekávání z doslovného zdroje |
|---|---|---|
| `CALC-UI-GLUCOSE-PRESENTATION-01` | `finite value=3.9,low=3.9,high=10.0,color=null` | Rovnost low je inRange, barva DT.gluIn, bez ▲. |
| `CALC-UI-GLUCOSE-PRESENTATION-02` | `finite value=10.0,low=3.9,high=10.0,color=null` | Rovnost high je inRange, bez ▲. |
| `CALC-UI-GLUCOSE-PRESENTATION-03` | `finite value=11,low=3.9,high=10,color=null` | Zóna high, DT.gluHigh a ▲. |
| `CALC-UI-GLUCOSE-PRESENTATION-04` | `value=11,high=10,color=DT.text3` | Override barvy se použije přímo a ▲ je false, bez kontroly skutečného stáří. |
| `CALC-UI-GLUCOSE-PRESENTATION-05` | `value=11,high=10,color=DT.gluHigh` | I stejný token jako zónová high barva je explicitní override a ▲ se nepřidá. |
| `CALC-UI-GLUCOSE-PRESENTATION-06` | `Czech context,value=7.2,unit=mg/dL` | Číslo se formátuje 7,2 a unit je text; žádný převod na mg/dL se neprovede. |
| `CALC-UI-GLUCOSE-PRESENTATION-07` | `value=NaN,finite ordered targets,color=null` | Obě relace v glucoseZone jsou false, helper spadne do inRange a barevné větve DT.gluIn;▲ false. To není potvrzení platného čísla, přesná podoba textu není nově vykonána. |
| `CALC-UI-GLUCOSE-PRESENTATION-08` | `finite value=7,low=10,high=3.9,color=null` | Neplatně seřazené meze nejsou odmítnuty; první podmínka `value<low` vybere low před případným high. |
| `CALC-UI-GLUCOSE-PRESENTATION-09` | `finite value=7,low=NaN,high=NaN,color=null` | Obě porovnání s NaN jsou false a default inRange zůstane. Constructor ani helper tím nevalidují cíle. |

**Stav:** pouze zdrojový výklad a ruční očekávání. Lokální SDK je primární doklad čteného kontraktu, nikoli důkaz konkrétního APK. Nebyl proveden widget, render, algoritmus aplikace, klinické posouzení nebo nový původní test.

## Stav ověření

Všech 31 karet má konkrétní vlastní příklad **NOT_EXECUTED**. Uvedené rozměry, procentní flex a očekávané texty jsou odvozeny z doslovného kódu, nebyl spuštěn widget, render, geometrický test, zařízení, síť, DB nebo algoritmus dávky. Starší úplné přezkumy grafu, TIR, alarmů a celého Přehledu nejsou tímto lokálním rozsahem obnoveny. Úplná přístupnost a chování v konkrétním layoutu vyžadují samostatný doložený průchod.
