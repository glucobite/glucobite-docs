# Reference Garmin: společná cache current

[Kontext modulu](../../technika/garmin-current-cache.md) · [Reference](../README.md) · [Dokumentované vydání](../../zmeny/vydani.md)

Rozsah: 32 uzlů hlavní cache. Každá karta byla vysvětlena podle konkrétního těla zdroje. Jde o statickou významovou kontrolu; Monkey C ani sestavení, simulátor a zařízení zde nebyly spuštěné. Experimentální kód není uživatelsky podporovanou funkcí.

<a id="symbol-312412739f0577eb"></a>
## `GlucoBiteCurrent`

**ID:** `SYMBOL-312412739f0577eb` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:77–1004`.

```text
module GlucoBiteCurrent
```

**Účel:** Vlastní sdílenou cache current odpovědi a provozní čítače widgetu a poskytuje všem jeho procesům stejný zdrojový řetězec verze.

**Vstupy:** Veřejné metody modulu přijímají odpovědi a provozní události podle vlastních karet. V tomto úzkém přezkumu je změněným vstupem identita WIDGET_VERSION=1.31.0, čtená bez argumentů.

**Výsledek:** Konstanta WIDGET_VERSION vrací řetězec 1.31.0. Diagnostika ji aliasuje a background přidává do widget_version. Samostatně uložené cg_* hodnoty mají vlastní stav a časy; verze není důkaz instalace, podpisu nebo úplnosti cache.

**Postup:** Při načtení anotovaného modulu je k dispozici pevný řetězec verze. Přesné porovnání textu s vymezeným starším snímkem dokládá, že ve zdrojovém souboru se změnil pouze tento literal; ostatní již popsané metody se tím nepovažují za znovu vykonané.

**Vedlejší účinky:** Čtení verze neprovádí IO. Jiná veřejná rozhraní modulu zapisují lokální cache a čítače podle svých samostatných karet; řetězec verze nevyvolává další request, plánovač nebo výpočet inzulinu.

**Chyby a meze:** Shoda verze s manifestem je samostatná sestavovací kontrola. Metody cache mají částečné, neatomické zápisy; K_FETCHED není univerzální potvrzení všech klíčů. Zdrojová 1.31.0 neprokazuje nahrání na hodinky.

**Volající a návaznosti:** GlucoBiteBackground._sendBatch čte WIDGET_VERSION do těla dávky; GlucoBiteDiagView aliasuje tutéž hodnotu a kreslí ji na stránce zařízení. Aktuální hodnoty čtou Info, plný widget, glance a publikátor dat pro Face.

**Čas a souběh:** Konstanta se za běhu nemění. Čas přijetí výpočtu, čas CGM a čas bolusu zůstávají oddělené; samotný bump verze je nesjednocuje. Předchozí důkazy ostatních metod platí se svým původním hashem.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. U modulu je úzký rozsah výslovně oddělen od starších jednotlivých metod. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-current-cache.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md).

<a id="symbol-bf8755848c6d45a8"></a>
## `GlucoBiteCurrent.genOk`

**ID:** `SYMBOL-bf8755848c6d45a8` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:314` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function genOk(gen as Lang.Number or Null) as Lang.Boolean
```

Ověří, zda síťová odpověď ještě patří stejné generaci spárování.

**Vstupy, výsledek, účinky a meze:** Přebírá zachycené gen jako Number nebo null. Null bez další kontroly přijme; jinak přes _int přečte pair_gen, chybějící nebo nečitelné nahradí nulou a porovná přesnou rovnost. Sám generaci nemění. Používá store před jakýmkoli zápisem včetně chyby. Není to ověření uživatele či platnosti tokenu. Měřicí experiment záměrně předává null, běžní klienti mají nést zachycenou generaci.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:848` — `if (!GlucoBiteCurrent.genOk(_gen)) {`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:119` — `if (!GlucoBiteCurrent.genOk(_gen)) {`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:793` — `if (!GlucoBiteCurrent.genOk(_gen)) { return; }`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-3f2663861c4ddd1d"></a>
## `GlucoBiteCurrent.generation`

**ID:** `SYMBOL-3f2663861c4ddd1d` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:323` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function generation() as Lang.Number
```

Přečte generaci, kterou volající připojí k rozpracovanému požadavku.

**Vstupy, výsledek, účinky a meze:** Vrací _int(pair_gen), s náhradou 0. Chybu čtení tedy nelze odlišit od chybějící generace. Používají odesílající cesty před požadavkem; při návratu store porovná generaci znovu. Funkce nezahajuje párování, neukládá účet ani neruší již odeslaný požadavek.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:809` — `_gen = GlucoBiteCurrent.generation();`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1118` — `_gen = GlucoBiteCurrent.generation();`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:83` — `_gen = GlucoBiteCurrent.generation();`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:752` — `_gen = GlucoBiteCurrent.generation();`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-a86d12a984877bf0"></a>
## `GlucoBiteCurrent.store`

**ID:** `SYMBOL-a86d12a984877bf0` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:333`

```text
function store(gen as Lang.Number or Null, responseCode as Lang.Number,
            data, now as Lang.Number) as Void
```

Zpracuje odpověď current při zachování generace, stavu transportu a společné cache.

**Vstupy, výstup, stav, účinky a volající:** Nová změna je v existující větvi 204: vedle glykémie/IOB/statistik/delty/řady zkusí _del(K_BOLUS_AT) ještě před přímým posunem K_FETCHED. _del zachytí chyby a nepotvrzuje úspěšné smazání; 204 tedy nemá stejnou kontrolu bolusového klíče jako _store200. Když čtení nebo mazání klíče selže, může starý bolus zůstat s novým časem stažení; jde o zdrojově odvozenou podmíněnou cestu, ne nativně reprodukovaný stav. Ostatní větve/generační brány mají shodné tokeny; 200 deleguje _store200, 401 eviduje potřebu párování, běžná jiná chyba ponechává dřívější data stárnout. Volají jej klienti a background callback. Ani tento celý průchod neprovádí transakci nad více klíči.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-12eb4db3c3c4ed61"></a>
## `GlucoBiteCurrent._store200`

**ID:** `SYMBOL-12eb4db3c3c4ed61` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:438`

```text
function _store200(d as Lang.Dictionary, now as Lang.Number) as Void
```

Ověří a uloží current včetně kritického času bolusu před posunem společné čerstvosti.

**Vstupy, výstup, stav, účinky a volající:** Původní kritická pole a jejich pořadí zůstávají, po deltě přibyl devátý kritický zápis. _dInt čte last_bolus_ago_s pouze jako Number/Float/Double, reálné typy převádí toNumber; jiný/chybějící typ je null. Pro přítomný nezáporný bAgo stanoví bAt=((now-bAgo)/60)*60, jinak null. Hodinový čas server_time pro tuto korekci nepoužívá a nemá zvláštní horní mez věku bolusu. _putIfOk(K_BOLUS_AT,bAt) ověří přítomnost stejné hodnoty nebo úspěšné smazání. Neúspěch přidá ok=false; všechny další kritické pokusy se dokončí, pak ERR_STORE a jeho čas, bez posunu K_FETCHED. Dílčí starší zápisy se nevracejí. Při úspěchu se K_FETCHED posune a pokračují dosavadní volitelné prahy/statistiky/řada. Volá store; přijímá slovník a místní čas now. Úmyslem minutového zarovnání je méně zápisů při drobných časových rozdílech, nikoli přesnost stopek nebo nová atomická záruka.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-96efa30c2ad31431"></a>
## `GlucoBiteCurrent._storeSeries`

**ID:** `SYMBOL-96efa30c2ad31431` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:561` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _storeSeries(s as Lang.Dictionary) as Void
```

Uloží volitelnou řadu pro graf s omezením počtu bodů.

**Vstupy, výsledek, účinky a meze:** Očekává Dictionary s values jako neprázdným Array, jinak volá _clearSeries. Ponechá nejnovější konec nejvýše 72 položek; při ořezu upraví start o počet vynechaných položek krát step_s, pokud oba údaje přečetl. Hodnoty a případné null kopíruje bez číselné validace či interpolace. Neověřuje kladný krok, jednotky nebo soulad posledního bodu s hlavní glykémií. Nejprve přímo zapisuje pole values, potom start a krok přes _put; chyba se propaguje do volajícího store. Nejde o atomický zápis tří klíčů.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-4dd9efe45fdae2ab"></a>
## `GlucoBiteCurrent._clearStats`

**ID:** `SYMBOL-4dd9efe45fdae2ab` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:590` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _clearStats() as Void
```

Zkusí odstranit všech osm uložených polí statistik.

**Vstupy, výsledek, účinky a meze:** Volá _del pro TIR, TAR, TBR, below, okno, průměr, okno průměru a počet. Používá chybějící/neplatný blok stats a odpověď 204. Jednotlivé chyby mazání helper pohltí a funkce nemá výsledek potvrzující úplné vyčištění. Nemění samotné měření, účet ani serverové statistiky.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:219` — `GlucoBiteCurrent._clearStats();`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-1f755cd84a9accf6"></a>
## `GlucoBiteCurrent._clearSeries`

**ID:** `SYMBOL-1f755cd84a9accf6` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:601` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _clearSeries() as Void
```

Zkusí odstranit hodnoty, začátek a krok uložené řady.

**Vstupy, výsledek, účinky a meze:** Postupně volá _del pro K_SER_VAL, K_SER_START a K_SER_STEP. Používají ji chybějící či prázdná řada i 204; mazání není ověřené ani atomické. Neodstraňuje serverová měření a nevytváří prázdný graf v jiných aplikacích, dokud jej další cesta nepřenese.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:220` — `GlucoBiteCurrent._clearSeries();`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-25407d46a1a88097"></a>
## `GlucoBiteCurrent.noteBackgroundFetch`

**ID:** `SYMBOL-25407d46a1a88097` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:638` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteBackgroundFetch(ts as Lang.Number) as Void
```

Zapíše čas dokončené odpovědi z pozadí do samostatného měřidla.

**Vstupy, výsledek, účinky a meze:** Předaný ts uloží do cg_bg_at v try/catch. Volající background jej používá po odpovědi 200/204; samotný helper žádný status ani čerstvost neověřuje. Tento čas neaktualizuje běžné otevření widgetu. Není shodný s K_FETCHED ani potvrzením úspěchu všech zápisů cache.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:955` — `GlucoBiteCurrent.noteBackgroundFetch(okNow);`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1152` — `try { GlucoBiteCurrent.noteBackgroundFetch(ted); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-4a71ead209811296"></a>
## `GlucoBiteCurrent.noteRadio`

**ID:** `SYMBOL-4a71ead209811296` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:657` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteRadio(upload as Lang.Boolean) as Void
```

Zvýší příslušné počítadlo síťových požadavků pozadí.

**Vstupy, výsledek, účinky a meze:** Boolean upload volí K_RF_TX pro odesílání, jinak K_RF_RX pro stahování. Deleguje na _bumpKey a nic neposílá. Volající má označit pokus před makeWebRequest, takže počet není počtem úspěšných odpovědí. Uživatelské stažení má samostatné noteRadioUi; párovací požadavky tato metoda automaticky nezahrne.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:812` — `try { GlucoBiteCurrent.noteRadio(true); } catch (e) {}`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1119` — `try { GlucoBiteCurrent.noteRadio(false); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-1abcb1de9c38313a"></a>
## `GlucoBiteCurrent.noteRadioUi`

**ID:** `SYMBOL-1abcb1de9c38313a` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:663` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteRadioUi() as Void
```

Zvýší počítadlo stažení vyvolaných uživatelským zobrazením.

**Vstupy, výsledek, účinky a meze:** Deleguje na _bumpKey(K_RF_RXUI). Odděluje otevřený widget/glance od síťových požadavků pozadí. Není dokladem skutečné spotřeby energie konkrétního požadavku ani úspěšného přenosu a sám rádio neotevírá.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:92` — `try { GlucoBiteCurrent.noteRadioUi(); } catch (e) {}`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:763` — `try { GlucoBiteCurrent.noteRadioUi(); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-5c168331cf411cec"></a>
## `GlucoBiteCurrent.noteCurrentAttached`

**ID:** `SYMBOL-5c168331cf411cec` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:673` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteCurrentAttached(now as Lang.Number) as Void
```

Označí přijetí current přiloženého k odpovědi na dávku.

**Vstupy, výsledek, účinky a meze:** Nejprve zkusí uložit now do K_ATT_AT, chybu pohltí; potom nezávisle zvýší K_ATT_N. Čas a počet se proto mohou při chybě rozejít. OnBatchReceive jej volá po návratu store/publish, bez samostatného potvrzení všech zápisů cache. Přes lastAttachedAt čte čas _canDefer: při now >= attAt a stáří nejvýše 20 minut včetně brání odložení odesílané dávky. Neřídí odklad samostatného GET /current. Počet je oddělené diagnostické měřidlo; není měřením skutečné energie ani potvrzením celé cache.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:968` — `GlucoBiteCurrent.noteCurrentAttached(okNow);`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-34006f8a1adaea4f"></a>
## `GlucoBiteCurrent.noteWake`

**ID:** `SYMBOL-34006f8a1adaea4f` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:681` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteWake() as Void
```

Zvýší počítadlo probuzení cyklu pozadí.

**Vstupy, výsledek, účinky a meze:** Deleguje na _bumpKey(K_BG_N). Neprokazuje získání senzoru, odeslání dávky ani dokončení cyklu. Používá ji vstup background služby.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:278` — `try { GlucoBiteCurrent.noteWake(); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-404984bfb37d3788"></a>
## `GlucoBiteCurrent.noteTimerRegistered`

**ID:** `SYMBOL-404984bfb37d3788` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:694` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteTimerRegistered(now as Lang.Number) as Void
```

Uloží čas úspěšné registrace časové události podle volajícího.

**Vstupy, výsledek, účinky a meze:** Přebírá now a zkusí jej uložit do K_REG_AT; chybu pohltí. Samotný helper timer neregistruje ani neověřuje jeho budoucí spuštění. Stav zařízení se záměrně nepočítá jako účetní či měřicí okno; používá jej hlídání registrace i diagnostika.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:212` — `GlucoBiteCurrent.noteTimerRegistered(Time.now().value());`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-4b7eaa15a68a1a57"></a>
## `GlucoBiteCurrent.noteSendSkipped`

**ID:** `SYMBOL-4b7eaa15a68a1a57` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:699` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteSendSkipped() as Void
```

Zvýší počet cyklů, v nichž se záměrně neodeslala dávka.

**Vstupy, výsledek, účinky a meze:** Deleguje na _bumpKey(K_SKIP_N). Označuje rozhodnutí úsporné kadence, nikoli automaticky ztracený vzorek nebo chybu. Neodstraňuje frontu a samo o odložení nerozhoduje.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:548` — `try { GlucoBiteCurrent.noteSendSkipped(); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-5622e48b035b2980"></a>
## `GlucoBiteCurrent.noteBattery`

**ID:** `SYMBOL-5622e48b035b2980` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:717` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function noteBattery(pct as Lang.Number, now as Lang.Number) as Void
```

Uloží poslední procento baterie a rozhodne o resetu měřicího okna.

**Vstupy, výsledek, účinky a meze:** Přebírá pct a now, vlastní rozsah 0–100 nevaliduje. Zapíše bat_now přes _putIf a načte referenční bat_ref_v. Při chybějící referenci resetuje; jinak pouze při pct ≥ reference + 5. Porovnává referenci začátku okna, nikoli předchozí vzorek baterie. Reference 100 tedy při průběhu 100→80→100 sama tuto podmínku znovu nesplní. Nelze metodu popsat jako zaručený reset při každém dobití. Vnější catch chyby pohltí.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:765` — `GlucoBiteCurrent.noteBattery(pct as Lang.Number, now);`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-5d2dae76f34c0e42"></a>
## `GlucoBiteCurrent.resetMeters`

**ID:** `SYMBOL-5d2dae76f34c0e42` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:734` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function resetMeters(pct as Lang.Number, now as Lang.Number) as Void
```

Založí nové diagnostické okno a vynuluje jeho počítadla.

**Vstupy, výsledek, účinky a meze:** V jednom try postupně zapíše referenční procento a čas, poslední baterii a nuly počítadel odesílání, stahování, UI stahování, přiložené hodnoty, probuzení a odložení. Při chybě může zůstat částečný reset. Nemění K_ATT_AT, protože ten ovlivňuje kadenci, ani K_REG_AT, který patří registraci zařízení. Volá automatická větev noteBattery i ruční diagnostická akce. Nejde o obnovení zdravotních dat nebo reset párování.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2281` — `GlucoBiteCurrent.resetMeters(pct, Time.now().value());`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-65d91a35eb2aeded"></a>
## `GlucoBiteCurrent.lastAttachedAt`

**ID:** `SYMBOL-65d91a35eb2aeded` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:762` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function lastAttachedAt() as Lang.Number or Null
```

Vrátí poslední čas přiložené glykémie.

**Vstupy, výsledek, účinky a meze:** Čte K_ATT_AT pomocí _int; výsledek Number nebo null předává řízení kadence i diagnostice. Neobnovuje data a nevyhodnocuje stáří. Tento stav se záměrně nemaže pouhým resetem měřidel.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:698` — `try { attAt = GlucoBiteCurrent.lastAttachedAt(); } catch (e) {}`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-b0d8150d969abc00"></a>
## `GlucoBiteCurrent.lastTimerRegister`

**ID:** `SYMBOL-b0d8150d969abc00` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:766` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function lastTimerRegister() as Lang.Number or Null
```

Vrátí uložený čas registrace timeru.

**Vstupy, výsledek, účinky a meze:** Deleguje na _int(K_REG_AT), při absenci či chybě null. Používají pojistka registrace i diagnostika. Samotná existence času neprokazuje, že se plánovaná událost skutečně spouští.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1939` — `try { regAt = GlucoBiteCurrent.lastTimerRegister(); } catch (e) {}`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:243` — `var stamp = GlucoBiteCurrent.lastTimerRegister();`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-580f4e1a6c9eb136"></a>
## `GlucoBiteCurrent._bumpKey`

**ID:** `SYMBOL-580f4e1a6c9eb136` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:768` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _bumpKey(key as Lang.String) as Void
```

Zvýší celé uložené počítadlo, nebo jej založí hodnotou jedna.

**Vstupy, výsledek, účinky a meze:** Načte klíč, Number zvýší o jedna a pro jiný typ či null použije jedna. Čtení i zápis jsou v jednom try/catch; chyba čtení přeskočí zápis a zůstane potlačená. Neřeší atomický souběh ani přeplnění číselného typu. Volají všechny jednoduché metry.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-381c15788cdb4d9e"></a>
## `GlucoBiteCurrent.secondsOf`

**ID:** `SYMBOL-381c15788cdb4d9e` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:793` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function secondsOf(value) as Lang.Number or Null
```

Vyjme sekundy z čísla nebo objektu s metodou value.

**Vstupy, výsledek, účinky a meze:** Null vrací null, Number předá a Float převede toNumber. Jinak zkusí value(); výjimka nebo nerozpoznaný návrat znamená null. Přijímá vrácené Number/Float, nikoli univerzální libovolný numerický typ. Sám nerozlišuje interval od epochového okamžiku, neověřuje znaménko ani čerstvost; interpretaci musí dodat volající.

**Doložená externí volání:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1941` — `regSecs = GlucoBiteCurrent.secondsOf(`; `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:271` — `var secs = GlucoBiteCurrent.secondsOf(`.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-738654f3fb3c0885"></a>
## `GlucoBiteCurrent._put`

**ID:** `SYMBOL-738654f3fb3c0885` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:816` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _put(key as Lang.String, value) as Void
```

Přímo zapíše hodnotu nebo při null smaže klíč.

**Vstupy, výsledek, účinky a meze:** Neprovádí předchozí porovnání, kontrolní čtení ani vlastní catch. Výjimka Storage se propaguje do volajícího. Používá se zejména pro volitelné části řady, kde nejsou požadované skalární invarianty _putIfOk.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-2e54c349746409b7"></a>
## `GlucoBiteCurrent._putIf`

**ID:** `SYMBOL-2e54c349746409b7` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:845` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _putIf(key as Lang.String, value) as Void
```

Omezí zápisy skalární hodnoty na změnu uloženého obsahu.

**Vstupy, výsledek, účinky a meze:** Pokusí se načíst old; chybu čtení ponechá jako null. Null vstup smaže pouze při nenulovém old. Shodnou skalární hodnotu podle _same přeskočí, jinak zkusí zápis. Chyby zápisu/mazání pohltí, nic nečte zpět a vrací Void. Při chybě čtení a null vstupu může původní hodnotu ponechat. Používá nekritická pole a stavové pomocné zápisy; není potvrzením trvalého uložení.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-3f62e8aeb85eee05"></a>
## `GlucoBiteCurrent._putIfOk`

**ID:** `SYMBOL-3f62e8aeb85eee05` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:879` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _putIfOk(key as Lang.String, value) as Lang.Boolean
```

Zapíše kritickou skalární hodnotu a zkontroluje čtením požadovaný stav.

**Vstupy, výsledek, účinky a meze:** Při chybě počátečního čtení vrátí false. Null uspěje při již chybějícím klíči, jinak po smazání a čtení potvrzujícím null. Shodná nenulová hodnota uspěje bez zápisu; jinak zapíše, přečte a použije _same. Jakákoli zachycená chyba vrací false. Jednotlivý helper nevrací předchozí hodnotu a netvoří transakci přes více klíčů ani záruku po ztrátě napájení. Používá jej _store200 před posunem K_FETCHED.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-75fb095f9db70494"></a>
## `GlucoBiteCurrent._del`

**ID:** `SYMBOL-75fb095f9db70494` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:905` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _del(key as Lang.String) as Void
```

Zkusí smazat existující hodnotu s omezením zbytečných mazání.

**Vstupy, výsledek, účinky a meze:** Při chybě čtení ponechá old=null a vrátí se. Je-li old nenulové, zkusí deleteValue a chybu pohltí. Neověřuje následný stav. Používá čištění statistik, řady a stavů; jeho dokončení není potvrzením odstranění.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-fa2be1d65068783c"></a>
## `GlucoBiteCurrent._same`

**ID:** `SYMBOL-fa2be1d65068783c` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:919` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _same(a, b) as Lang.Boolean
```

Porovná pouze podporované dvojice skalárních typů.

**Vstupy, výsledek, účinky a meze:** Null na kterékoli straně vrací false, včetně dvojice null/null. String porovnává equals, Number a Float rovností vždy uvnitř stejného rozpoznaného typu. Ostatní kombinace, pole a slovníky vrací false; neprovádí hluboké srovnání. Boolean zde nemá vlastní větev, stale se proto převádí na Number. Používají úsporné a ověřené zápisy.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-a4e8e83ddd0fe6d7"></a>
## `GlucoBiteCurrent._int`

**ID:** `SYMBOL-a4e8e83ddd0fe6d7` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:933` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _int(key as Lang.String) as Lang.Number or Null
```

Přečte uložené celé číslo nebo zkrátí Float.

**Vstupy, výsledek, účinky a meze:** Chybu Storage či nerozpoznaný typ převádí na null. Number vrátí, Float zkrátí toNumber směrem k nule podle SDK. Neověřuje znaménko, rozsah nebo to, zda jde o čas či počítadlo; Double nemá vlastní větev.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-bd7dd636222a1239"></a>
## `GlucoBiteCurrent._dFloat`

**ID:** `SYMBOL-bd7dd636222a1239` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:941` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _dFloat(d as Lang.Dictionary, key as Lang.String) as Lang.Float or Null
```

Najde v Dictionary pole a předá jej společnému číselnému převodu.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč vrací null, přítomný předává do _toFloat. Nevaliduje fyziologický rozsah, konečnost ani jednotky. Používá hlavní hodnoty, IOB, prahy, průměr a nově delta; chyba neplatného typu samotného d nemá vlastní catch.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-17993d437fd07a07"></a>
## `GlucoBiteCurrent._dInt`

**ID:** `SYMBOL-17993d437fd07a07` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:946` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _dInt(d as Lang.Dictionary, key as Lang.String) as Lang.Number or Null
```

Převede vybrané pole Dictionary na celé číslo.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč nebo nerozpoznaný typ vrací null. Number ponechá, Float a Double převádí toNumber; převod z desetinné hodnoty nemá být zaměněn za zaokrouhlení na nejbližší celé číslo. Helper sám nehlídá platný interval, datum, kladný krok ani fyziologický význam.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-88168c31a929ed23"></a>
## `GlucoBiteCurrent._dBool`

**ID:** `SYMBOL-88168c31a929ed23` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:967` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _dBool(d as Lang.Dictionary, key as Lang.String) as Lang.Number or Null
```

Převede podporovaný pravdivostní údaj na 1, 0 nebo null.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč a null vrátí null. Number porovná s nulou a vrátí 1/0; potom zkouší doslovné true/false. Nemá samostatný převod řetězce nebo obecného numerického typu. Výstup Number používá ukládání stale, protože _same nemá vlastní větev Boolean. Neznámý údaj se nesmí vykládat jako potvrzené false.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-9afdde33d2de4d76"></a>
## `GlucoBiteCurrent._dPct`

**ID:** `SYMBOL-9afdde33d2de4d76` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:990` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _dPct(d as Lang.Dictionary, key as Lang.String) as Lang.Number or Null
```

Převede procentní údaj na celé číslo pro zobrazení.

**Vstupy, výsledek, účinky a meze:** Získá Float přes _dFloat. Null ponechá, nekladnou hodnotu vrátí jako nulu, kladnou převede výrazem (v + 0.5).toNumber(). Horní mez 100 nekontroluje a nesjednocuje součet více zaokrouhlených pásem. Jde o formátování serverového procenta, nikoli vlastní výpočet času v pásmu.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-41ba9b6492739f70"></a>
## `GlucoBiteCurrent._toFloat`

**ID:** `SYMBOL-41ba9b6492739f70` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCurrent.mc:998` · **Stav:** současný zdroj, bez nového runtime ověření

```monkeyc
function _toFloat(v) as Lang.Float or Null
```

Sjednotí podporované numerické typy na Float.

**Vstupy, výsledek, účinky a meze:** Float vrátí beze změny, Number a Double převede toFloat, ostatní včetně null vrací jako null. Neřeší převod zdravotních jednotek, fyziologickou validaci nebo konečnost čísla. Výsledná přesnost Float se liší od Double; zdroj neprovádí další zaokrouhlení.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../technika/garmin-current-cache.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.
