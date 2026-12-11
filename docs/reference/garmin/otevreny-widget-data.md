# Data a údržba otevřeného widgetu

[Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md)

GlucoBiteInfoFg vlastní čtecí a údržbové rozhraní otevřeného widgetu, nikoli samotné síťové získávání dat. Zde je všech 29 deklarací: modul a 28 funkcí. Klíče úložiště vlastní jiné pojmenované moduly; čítače, čas odpovědi, čas dávky a skutečné serverové potvrzení jsou různé údaje. Výklad vychází ze zachyceného zdroje 1.30.0. Žádný Monkey C překladač, nativní úložiště nebo zařízení se nespouštěly.

<a id="symbol-0acfcfc12d6edf58"></a>
### `GlucoBiteInfoFg`

**ID:** `SYMBOL-0acfcfc12d6edf58` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:49`

```text
module GlucoBiteInfoFg
```

Zpřístupňuje uložené údaje a údržbu pro otevřený widget.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Modul nemá vlastní konstruktor ani instanční stav; zdroj nepoužívá anotaci background/glance. Současní volající jsou hlavní view, diagnostika a foreground aktivace párování. Čte klíče vlastněné Current/Info/Queue/Activities/Cursors; změny provádí jen jeho resetové funkce. Čtecí helpery rozlišují typ a při chybě čtení vracejí null, některá počítadla front naopak nulu. Reset je best effort, není transakcí ani potvrzeným smazáním zařízení. Žádná metoda zde nestahuje data nebo nepočítá léčebnou dávku.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-40ea07594f9e832e"></a>
### `GlucoBiteInfoFg.stats`

**ID:** `SYMBOL-40ea07594f9e832e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:61`

```text
function stats() as Lang.Dictionary
```

Vrátí uložené serverové statistiky pro dvě statistické stránky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Bez argumentu vytvoří slovník tir/tar/tbr/below/windowH/avg/avgWindowH/count. Procenta, okna v hodinách a počet čte přes _int, průměr přes _float; jednotku průměru doplňuje snapshot. Každá hodnota může být null nezávisle. Funkce statistiky neodvozuje a sama neřeší stáří; _drawStats a _drawStats2 je před tím kontrolují samostatně.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-82029017aca15f1a"></a>
### `GlucoBiteInfoFg.statsAge`

**ID:** `SYMBOL-82029017aca15f1a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:95`

```text
function statsAge(now as Lang.Number) as Lang.Number or Null
```

Určí stáří odpovědi, ke které patří uložené statistiky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametr now je epochový čas hodinek v sekundách. Z K_FETCHED přes _int přečte čas úspěšné odpovědi; bez něj vrátí null. Jinak now−at a záporný rozdíl omezí na nulu. Nejde o stáří jednotlivých CGM měření nebo začátek statistického okna. Výsledek používají obě statistické stránky pro statsFresh a text posledního stažení.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-4287db06ffa50c75"></a>
### `GlucoBiteInfoFg.statsFresh`

**ID:** `SYMBOL-4287db06ffa50c75` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:107`

```text
function statsFresh(age as Lang.Number or Null) as Lang.Boolean
```

Rozhodne, zda je známé stáří statistické odpovědi v dovoleném intervalu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Null vrací false, jinak porovná age<=GlucoBiteInfo.STALE_AFTER_S, v zachyceném zdroji 15×60 sekund. Sama nekontroluje serverové stale ani stáří měření; záporné age by také prošlo, běžný statsAge je však omezí na nulu. Přesná hranice 900 sekund patří do čerstvé větve. Jde o pravidlo zobrazení, nikoli klinické schválení statistiky.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-d2dfa74635b2d338"></a>
### `GlucoBiteInfoFg.series`

**ID:** `SYMBOL-d2dfa74635b2d338` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:113`

```text
function series() as Lang.Array or Null
```

Vrátí uloženou řadu pro malý graf, pokud má alespoň dva prvky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Čte K_SER_VAL v try/catch. Přijme Lang.Array délky nejméně dva, jinak null; jednotlivé prvky zde nevaliduje a nic nedopočítává. Volají _drawGlucose a _drawStats, které navíc zkoumají volné místo a předají řadu kreslicímu helperu. Chybějící graf tedy nemusí znamenat chybějící jedinou glykémii.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-87439467070a9646"></a>
### `GlucoBiteInfoFg.lastBackgroundFetch`

**ID:** `SYMBOL-87439467070a9646` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:121`

```text
function lastBackgroundFetch() as Lang.Number or Null
```

Přečte čas posledního stažení glykémie z pozadí.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Deleguje _int(K_BG_FETCHED) a vrací epochové sekundy nebo null. Diagnostická stránka Naposledy jej odlišuje od ručního pohledu a obecného fetched. Samotná hodnota neprokazuje současnou dostupnost CGM nebo běh dalšího cyklu; null může znamenat absenci i nečitelný typ či úložiště.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-c9da954c02452723"></a>
### `GlucoBiteInfoFg.lastGlanceDraw`

**ID:** `SYMBOL-c9da954c02452723` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:128`

```text
function lastGlanceDraw() as Lang.Number or Null
```

Přečte uložený čas vykreslení malé karty.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(GlucoBiteInfo.K_GLANCE_AT), epochové sekundy nebo null. Diagnostika Zdravi jej čte společně s lastGlanceOk. Čtení nevyvolá nové kreslení a null sám nerozliší nikdy nevykreslenou kartu od nečitelného úložiště.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-aa30f37e26ff28de"></a>
### `GlucoBiteInfoFg.lastGlanceOk`

**ID:** `SYMBOL-aa30f37e26ff28de` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:134`

```text
function lastGlanceOk() as Lang.Boolean
```

Převede uložený příznak posledního kreslení malé karty na Boolean.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přes _int čte K_GLANCE_OK a true vrátí jen pro známé číslo přesně 1. Null a jiná čísla dávají false. Diagnostika jej musí spojit s časem lastGlanceDraw; false samo neprokazuje konkrétní pád nebo aktuální nedostupnost.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-1c148650ca784203"></a>
### `GlucoBiteInfoFg.lastGlanceFetchCode`

**ID:** `SYMBOL-1c148650ca784203` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:140`

```text
function lastGlanceFetchCode() as Lang.Number or Null
```

Přečte poslední uložený výsledek požadavku malé karty.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Deleguje _int(K_GFETCH_RC) a předá číslo nebo null diagnostice Zdravi. Kódy mají význam určený vlastníkem Current a síťovou cestou glance; helper je nepřekládá na úspěch a neodesílá nový požadavek.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-13da64fa1f71dcac"></a>
### `GlucoBiteInfoFg.radioTx`

**ID:** `SYMBOL-13da64fa1f71dcac` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:148`

```text
function radioTx() as Lang.Number or Null
```

Přečte čítač odesílacích rádiových požadavků.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_RF_TX), počet requestů v měřicím okně. Nejde o bajty, úspěšně uložené vzorky nebo celé minuty rádia. Diagnostika Spotreba/Radio hodnotu používá pro přehled provozu; evidenci a reset okna vlastní Current.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-83474fb5208d99ea"></a>
### `GlucoBiteInfoFg.radioRx`

**ID:** `SYMBOL-83474fb5208d99ea` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:149`

```text
function radioRx() as Lang.Number or Null
```

Přečte čítač samostatných stažení z pozadí.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_RF_RX), počet požadavků background cesty /current. Ruční a glance stažení mají vlastní radioRxUi. Není to počet všech zobrazení glykémie ani všech úspěšných odpovědí; při nečitelném klíči vrací null.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-18af19504e6e4a85"></a>
### `GlucoBiteInfoFg.radioRxUi`

**ID:** `SYMBOL-18af19504e6e4a85` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:150`

```text
function radioRxUi() as Lang.Number or Null
```

Přečte čítač stažení vyžádaných pohledem uživatele.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_RF_RXUI), počet requestů glance a otevřeného widgetu. Diagnostika jej odděluje od pozadí, aby se nesmíchal provoz řízený kadencí s častým otevíráním. Nečte přímo historii Bluetooth ani nezměří spotřebu v mAh.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-58b3f76c8c96e78f"></a>
### `GlucoBiteInfoFg.attachedCount`

**ID:** `SYMBOL-58b3f76c8c96e78f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:151`

```text
function attachedCount() as Lang.Number or Null
```

Přečte počet přiložených odpovědí s glykémií.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_ATT_N). Počítá situace, kdy data current přišla s odpovědí na odesílací dávku, nikoli nové samostatné rádiové okno. Diagnostika jej ukazuje vedle requestů; k jejich součtu se nepřičítá jako další uskutečněný request.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-687f1c63c17656ec"></a>
### `GlucoBiteInfoFg.wakeCount`

**ID:** `SYMBOL-687f1c63c17656ec` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:152`

```text
function wakeCount() as Lang.Number or Null
```

Přečte počet probuzení sběrného cyklu v měřicím okně.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Deleguje _int(K_BG_N). Diagnostika Spotreba může ukázat četnost probuzení, ale samotné číslo neprokazuje úspěšný sběr, přenos nebo čerstvou glykémii při každém probuzení. Klíč a jeho reset vlastní Current.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-1d1b7262f09fe90b"></a>
### `GlucoBiteInfoFg.skipCount`

**ID:** `SYMBOL-1d1b7262f09fe90b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:153`

```text
function skipCount() as Lang.Number or Null
```

Přečte počet cyklů s úmyslně vynechaným odesláním.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_SKIP_N). Jde o čítač rozhodnutí spořicí kadence, ne o počet ztracených zdravotních záznamů. Diagnostika jej čte vedle probuzení a rádia; null znamená nedostupnou evidenci.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-a12824c8676b345f"></a>
### `GlucoBiteInfoFg.batteryNow`

**ID:** `SYMBOL-a12824c8676b345f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:154`

```text
function batteryNow() as Lang.Number or Null
```

Přečte poslední uložené procento baterie.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_BAT_NOW), hodnotu v procentech nebo null. Nevolá System a neprovádí právě teď nové měření; diagnostika dostává uložený stav z Current. Nelze jej zaměnit s referencí začátku měřicího okna.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-274aad3880266024"></a>
### `GlucoBiteInfoFg.batteryRef`

**ID:** `SYMBOL-274aad3880266024` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:155`

```text
function batteryRef() as Lang.Number or Null
```

Přečte referenční procento baterie začátku okna.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Deleguje _int(K_BAT_V). Diagnostika Spotreba jej spojuje s batteryNow a meterSince pro porovnání v jednom okně. Samotný rozdíl neodděluje spotřebu widgetu od ostatního provozu hodinek.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-f0d94fbe8f7c4d2d"></a>
### `GlucoBiteInfoFg.meterSince`

**ID:** `SYMBOL-f0d94fbe8f7c4d2d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:156`

```text
function meterSince() as Lang.Number or Null
```

Přečte čas začátku měřicího okna baterie a čítačů.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_BAT_AT), epochové sekundy nebo null. Diagnostika Spotreba a Radio tak může vztáhnout čítače ke stejnému období. Funkce sama žádné okno nezakládá a čítače nenuluje.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-73c39e80eb7f675e"></a>
### `GlucoBiteInfoFg.lastErrorAny`

**ID:** `SYMBOL-73c39e80eb7f675e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:161`

```text
function lastErrorAny() as Lang.Number or Null
```

Přečte poslední uložený kód current i po pozdějším úspěchu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_ERR) bez filtru aktuálnosti. Diagnostika Chyby drive jej používá společně s lastErrorAt. Pro současnou chybu slouží odlišný GlucoBiteInfo.lastError; nahrazení tímto raw čtením by nerozlišovalo vyřešený stav.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-4ef763340beec603"></a>
### `GlucoBiteInfoFg.lastErrorAt`

**ID:** `SYMBOL-4ef763340beec603` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:168`

```text
function lastErrorAt() as Lang.Number or Null
```

Přečte čas poslední uložené chyby current.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací _int(K_ERR_AT), epochové sekundy nebo null, pro historický řádek spolu s lastErrorAny. Samotný čas bez kódu ani samotný kód bez času nemají úplný význam. Čtení nesmaže chybu a nic znovu nezkouší.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-5a690b511300bfa1"></a>
### `GlucoBiteInfoFg.fmtAgo`

**ID:** `SYMBOL-5a690b511300bfa1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:174`

```text
function fmtAgo(seconds as Lang.Number or Null) as Lang.String
```

Převede relativní stáří na krátký text widgetu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vstup seconds je Lang.Number nebo null v sekundách. Null dává ?, pod 60 sekund ted, pod 3600 text pred n min, potom do méně než 48 hodin pred n h a dále pred n dny. Používá celočíselné dělení hodnot Number, bez kalendářního data a skloňování. Záporný vstup spadá do ted; běžný statsAge jej omezuje. Používají ji hlavní stránka, statistiky a diagnostika.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-8d90e86672194e07"></a>
### `GlucoBiteInfoFg.resetCurrent`

**ID:** `SYMBOL-8d90e86672194e07` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:192`

```text
function resetCurrent() as Void
```

Pokusí se odstranit údaje current patřící předchozímu účtu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Bez argumentů postupně maže glykémii, jednotku, trend, stáří, IOB, deltu, čas bolusu, serverové stale, fetched, stav/chybu/čas, hranice a glance-fetch stopu; pak volá Current._clearStats a _clearSeries. Vše je v jednom try/catch: první výjimka přeruší zbytek této sekvence a nic se nevrátí jako potvrzení. Není readback, transakce nebo rollback. Volají aktivace nového tokenu a diagnostické odpárování; nevyprázdní sama fronty vzorků/aktivit nebo kurzory, ty mají vlastní helpery.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-57b732cad813a51a"></a>
### `GlucoBiteInfoFg.activitiesPending`

**ID:** `SYMBOL-57b732cad813a51a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:231`

```text
function activitiesPending() as Lang.Number
```

Vrátí uložený počet čekajících aktivit.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Čte Activities.QUEUE_KEY a u Lang.Array vrací size. Chybějící hodnota, jiný typ i zachycená výjimka vrací 0. Diagnostika Aktivity tedy čte zjednodušený čítač, jeho nula sama není důkaz bezchybně přečtené prázdné fronty. Neodesílá ani neodstraňuje aktivity.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-89f9d9e162e2c2ab"></a>
### `GlucoBiteInfoFg.resetActivities`

**ID:** `SYMBOL-89f9d9e162e2c2ab` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:246`

```text
function resetActivities() as Void
```

Pokusí se vyčistit frontu a postup sběru aktivit při změně účtu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** V jednom try/catch maže QUEUE_KEY, CURSOR_KEY, EVENTS_KEY, SCAN_AT_KEY, SCAN_MORE_KEY a NOTIME_STREAK_KEY. Tím cílí na čekající aktivity, průběh skenu a sérii bez času; ostatní stav není automaticky smazaný. Chyba některého delete ukončí zbytek bloku bez návratového stavu. Používají _activate a unpair, běžná obnova čtení kurzorů tuto funkci nevolá.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-bedeada11df243c8"></a>
### `GlucoBiteInfoFg.resetCursors`

**ID:** `SYMBOL-bedeada11df243c8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:279`

```text
function resetCursors() as Void
```

Pokusí se odstranit serverové i lokální čtecí kurzory metrik.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pro každý prvek Cursors.METRICS maže PREFIX+metric i LOCAL_PREFIX+metric, vše v jednom try/catch bez readback. Volají aktivace účtu, odpárování a potvrzené Rozjet sber znovu. Nemaže čekající frontu ani token. Další sběr bez kurzoru začíná omezeným prvním oknem; běžné background historické čtení předává dvě hodiny, nikoli celé dostupné dějiny nebo automatické smazání serverových dat.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-2245d30a042ac156"></a>
### `GlucoBiteInfoFg.queuePending`

**ID:** `SYMBOL-2245d30a042ac156` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:292`

```text
function queuePending() as Lang.Number
```

Vrátí počet uložených čekajících vzorků.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Čte Queue.KEY a vrací size pro Lang.Array, jinak 0; výjimka také 0. Diagnostika Prenos dostává počet položek, ne bajtů, počet úspěšně odeslaných vzorků nebo potvrzení prázdné fronty při chybě čtení. Samotný helper nic neposouvá ani neodesílá.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-97085ea8b9d04d7f"></a>
### `GlucoBiteInfoFg.clearQueue`

**ID:** `SYMBOL-97085ea8b9d04d7f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:319`

```text
function clearQueue() as Void
```

Pokusí se odstranit lokální frontu neodeslaných vzorků.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá deleteValue(Queue.KEY) v try/catch a nevrací stav. Aktivace a odpárování tím oddělují účty; samotné Rozjet sber znovu ji nevolá. Neodeslané položky se nezálohují ani tímto neexportují. Adaptivní batch limit a další stav zařízení tato funkce nemaže.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-41d284cd04ce3db7"></a>
### `GlucoBiteInfoFg._int`

**ID:** `SYMBOL-41d284cd04ce3db7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:329`

```text
function _int(key as Lang.String) as Lang.Number or Null
```

Přečte tolerovaný celočíselný typ z úložiště.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametr key je název klíče. Zachytí chybu getValue; přijme Lang.Number, Lang.Float převede toNumber, ostatní typy a chybu vrátí jako null. Double zde nemá zvláštní větev. Nemění úložiště a nevaliduje rozsah nebo jednotku hodnoty; význam určuje konkrétní čtecí obal.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-ce5e745e65862217"></a>
### `GlucoBiteInfoFg._float`

**ID:** `SYMBOL-ce5e745e65862217` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfoFg.mc:337`

```text
function _float(key as Lang.String) as Lang.Float or Null
```

Přečte tolerovaný desetinný typ z úložiště.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Key předá getValue v try/catch. Přijme Lang.Float, Lang.Number a Lang.Double převede toFloat, ostatní typy nebo chybu vrátí null. Nemění data a nevaliduje fyziologický rozsah. Stats jej používá pro uložený průměr, samotný helper nerozhoduje jeho jednotku.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby](../../technika/garmin-otevreny-widget.md) · [Hlavní view](otevreny-widget-obrazovka.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).
