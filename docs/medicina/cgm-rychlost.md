# Historická rychlost změny glykémie

[Matematická příručka](README.md) · [Alarmy a predikce](alarmy.md) · [Technické návaznosti](../technika/cgm-rychlost-trendu.md) · [Funkční reference](../reference/mobile/cgm-rychlost.md) · [Šipka přehledu](zobrazeni-prehledu.md)

Tato karta vysvětluje číslo vmmol/l/min používané některými mobilními predikčními, trendovými a korekčními upozorněními. Záporná rychlost znamená pokles dodaných hodnot, kladná růst, nula známou stagnaci. Null znamená, že příslušná větev číslo neurčila; nesmí se automaticky číst jako nula. Samotný historický sklon není předpověď ani doporučení dávky.

Implementace a prahy níže jsou vlastní pravidla GlucoBite. Zdrojem jejich platnosti pro software je konkrétní kód a reprodukované syntetické příklady. Tato karta jim nepřisuzuje klinickou validaci nebo univerzální doporučení. Historické komentáře obsahují výsledky pozorování na jedné datové sadě; zde se nepřebírají jako nezávisle ověřená účinnost ani obecné vlastnosti všech senzorů.

<a id="centroidy-rychlost"></a>
## CALC-CGM-TREND-CENTROIDS: rozdíl průměrů za odstup těžišť

**Vlastník:** mobilní trendRateMmolPerMin. **Vstupy:** stejně dlouhé seznamy časů a hodnot vmmol/l, od nejnovějšího. Funkce sama nevybírá zdroj, neodstraňuje kalibrace, nepřidává věrohodnost ani neověřuje stáří proti dnešku.

| Parametr | Současná hodnota | Přesný význam |
|---|---:|---|
| Dolní mez mediánu roztečí |30 celých sekund| Pod mezí vrací null |
| Hustá série |Medián≤90celých sekund| Skupiny po3bodech |
| Řídká série |Medián>90celých sekund| Skupiny po1bodu |
| Cílový odstup těžišť |5 minut| První kandidát alespoň na hranici |
| Největší odstup těžišť |15 minut| Rovnost projde, vyšší odstup vrací null |
| Odhad hustoty |Nejvýše 5 kladných mezer| Horní prostřední po seřazení, nikoli průměr prostředních |

Pro skupinu velikosti n je průměr hodnot `Ḡ = součet(G)/n` a průměr času `t̄ = součet(epochových milisekund)/n`. Výstup je:

```text
rychlost = (Ḡ_nová − Ḡ_stará) / ((t̄_nová − t̄_stará) / 60 000)
```

Hodnoty mají jednotku mmol/l, dělitel minuty, výsledek mmol/l/min. Výstup se nezaokrouhluje. Nejnovější skupina je pevná; starší okno začíná za ní a posouvá se po jednom bodu. Použije se první dostatečně vzdálené okno, nikoli nejnižší hodnota, poslední možné okno nebo regrese přes všechny body.

**Chybějící výsledek:** nesouhlas délek, méně než dva body, žádná kladná mezera, medián pod 30s, méně než 2n bodů, nenalezený 5min odstup nebo první dostatečný odstup nad 15min vrátí null. Samotných 2n bodů je pouze nutná podmínka. Při pravidelné rozteči60s potřebuje skupina3celkem8bodů, při30s13bodů, při90s7bodů. Nepřepisují se nuly místo neznalosti.

**Modelový příklad:** hodnoty od nejnovější `[5,0;5,1;5,2;5,3;5,4;5,5;5,6;5,7]` po minutě. Nová skupina0–2má průměr 5,1a časové těžiště−1min, starší 5–7průměr5,6a těžiště−6min. Rozdíl−0,5za5min dává−0,10mmol/l/min. Se šesti či sedmi body tatáž hustá metoda ještě vrátí null.

**Meze přesnosti:** rozteče pro hustotu používají celé sekundy a těžiště epochové milisekundy. Funkce tedy nezachovává každou mikrosekundu vstupního DateTime. V kontrolním příkladu přesně pod hranicí 5min může převod jednotlivých epochových časů na milisekundy hranici dorovnat. Prahy se interpretují nad skutečnými mezivýsledky implementace.

**Meze vstupu:** nulové či záporné sousední mezery se nezapočítají do odhadu hustoty, ale celá řada se tím nevaliduje ani nesetřídí. Nekonečná/NaNnebo fyziologicky nesmyslná hodnota tu nemá samostatnou ochranu. Tyto negativní syntetické případy popisují kontrakt pomocníku, ne dosažitelnost všech takových dat přes konkrétní produkční parser.

<a id="alarmova-pojistka"></a>
## CALC-CGM-TREND-ALARM-FALLBACK: starší dvoubodová pojistka

**Vlastník:** trendRateForAlarm. Nejprve volá společnou metodu. Každý nenull výsledek vrací přesně tak, jak přišel, včetně 0. Při null vyžaduje dvě hodnoty a dva časy, vezme první dvojici a vypočítá:

```text
dt = rozdíl prvních časů v celých minutách
při 0 < dt < 30: rychlost = (G_nová − G_stará) / dt
jinak: null
```

Zde se čas záměrně ořezává na celé minuty. Pro tři body po 90s s hodnotami `[5,0;5,3;5,6]` společná metoda nemá dost bodů pro skupiny. Pojistka dělí−0,3jednou minutou a vrátí−0,30mmol/l/min. Podíl přes přesných 90s by byl−0,20; tato větev zachovává uvedený starší postup.59,999s se ořízne na 0a neprojde,29min59s na 29a projde,30min už neprojde.

Při různých celkových délkách může společná metoda vrátit null a tato pojistka přesto použít existující první dvojici. Není obecným validátorem konzistence všech seznamů.

**Rozlišení výsledků:** pro dostatečnou hustou řadu `[5;7;6;6;6;6;6;6]` vyjde průměrování 0. Obal vrátí 0a nepřejde na ostrý rozdíl prvních dvou bodů. Stejně přebírá známý nenulový sklon; pojistka nezaručuje zachování stejných alarmů jako původní samotná dvojice. Podmínky vyvolání a skutečného doručení jsou samostatné [alarmové vrstvy](alarmy.md).

## Co lze z čísla vyvodit

Výsledek popisuje sklon vybrané historie podle uvedeného pravidla. Neurčuje spolehlivost senzoru, aktuální stav bez časového kontextu nebo zaručenou budoucí hodnotu. O tom, zda se použije, rozhoduje výběr senzoru, čerstvost série, přijetí nového času, prahy a stav volajícího. Výpočet šipky na hlavním přehledu je jiná [zobrazovací karta](zobrazeni-prehledu.md).

Syntetické příklady ukazují chování programu a nejsou pokyny k léčbě. Časová a matematická shoda s implementací neprokazuje klinickou účinnost konkrétního prahu, gramáže nebo varování.

## Důkazy a původ pravidla

Původní čtyři Dartdefinice a pět konstant prošly 43numerickými kontrolami ve skutečném samostatném Dart VM. Očekávání vycházejí z nezávislého ručního podílu průměrů/časů a výslovných hranic. Zahrnuté jsou husté/řídké série, neznámé i nulové výsledky, horní medián, první okno, jemné časové hranice, neplatné vstupy a pojistka. Neproběhl Flutter, původní testový balík, fyzický senzor, telefon nebo nová klinická studie.

Primární autoritou pro toto vlastní softwarové pravidlo je aktuální implementace se zachovaným otiskem a vazba na její volající, nikoli převzaté historické komentáře. Odborné posouzení vhodnosti těchto heuristik zůstává oddělenou částí přejímky dokumentace. [Přesný rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-cgm-trend-rychlost-20261023).
