# Reference Garminu: životní cyklus, ovládání a foreground obnova

[Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md)

Všech 41 deklarací čtyř vybraných souborů, včetně tříd a modulu. Každá má samostatný významový popis. Vyvážený lexer zachoval původní identifikátory; nejde o nativní compiler AST, build ani 41 vykonaných případů. Časové veličiny jsou u konkrétních pravidel odlišené na epochové sekundy, intervalové sekundy, milisekundy a počet tiků.

## Soubor `GlucoBiteWidgetApp.mc`

<a id="symbol-9cf4117247314366"></a>
### `GlucoBiteWidgetApp`

**ID:** `SYMBOL-9cf4117247314366` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:9`

```text
class GlucoBiteWidgetApp extends Application.AppBase
```

Propojuje systémový životní cyklus widgetu s hlavní obrazovkou, kartou a background delegátem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Třída dědí Application.AppBase. Vrací samostatné objekty pro plnou view/delegát, glance a background službu. Drží pravidla registrace 300 s timeru, watchdog 1800 s a omezení zápisu registrační stopy aktivity 86400 s; vlastní zdravotní cache je v Current a párovací stav v Pairing. OnStart nastaví callback a zkusí registrace, ale sám nespouští párovací request. OnStop je prázdný; foreground ticker zastavuje view při skrytí. Manifest ji jmenuje entry widgetu s minApi5.0.0. Konkrétní plánování a spuštění systémem tím není potvrzeno.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-c98e2335e4527f47"></a>
### `GlucoBiteWidgetApp.initialize`

**ID:** `SYMBOL-c98e2335e4527f47` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:11`

```text
function initialize()
```

Inicializuje základní AppBase bez dalších vlastních účinků.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů volá AppBase.initialize. Nemá návratový zdravotní údaj, vlastní zápis, síť nebo párování. Volá jej vytvoření instance systémem; ve zdrojovém přezkumu se nepovažuje za nový nativní start.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-c61525f7333c91f5"></a>
### `GlucoBiteWidgetApp.onStart`

**ID:** `SYMBOL-c61525f7333c91f5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:16`

```text
function onStart(state as Dictionary?) as Void
```

Připraví dokončovací callback párování a registraci background událostí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Parametr state Dictionary? se v těle nepoužívá. SetDoneCallback(method(:onPairingDone)) je v catch, jeho selhání tedy samo start nezastaví. Následné _ensureTimerRegistered je mimo tento catch a má vlastní chybové hranice. Není zde aktivní vložení ručního tokenu ani staré AppSettings párování, jen komentáře. Tato metoda může běžet i při životním cyklu karty; skutečné foreground párování odemyká plná view. Nevydává dokončený účet nebo úspěšný sběr.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-2c1415a092df7df9"></a>
### `GlucoBiteWidgetApp.onPairingDone`

**ID:** `SYMBOL-2c1415a092df7df9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:77`

```text
function onPairingDone() as Void
```

Po dokončovací události zkusí obnovit registrace a překreslit rozhraní.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentu nejprve _ensureTimerRegistered, teprve potom requestUpdate v try/catch. Callback nezaručuje úspěšné přihlášení; může se volat po různém výsledku foreground requestu. Výjimka v první části přeskočí pozdější požadavek kreslení, který má catch pouze kolem sebe. Pairing.notifyDone zachytává vyhození z callbacku. Nespouští nový léčebný výpočet.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-131e3f5e3387939c"></a>
### `GlucoBiteWidgetApp.onStop`

**ID:** `SYMBOL-131e3f5e3387939c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:82`

```text
function onStop(state as Dictionary?) as Void
```

Nechá vlastní ukončení widgetu bez dalšího úklidu v této metodě.

**Vstupy, výsledek, účinky, chyby a návaznosti:** State Dictionary? ignoruje a tělo je prázdné. Nevolá deleteTemporalEvent ani neodpojuje účet, neruší všechny požadavky a neposkytuje potvrzení background běhu. Zastavení foreground tickeru vlastní GlucoBiteWidgetView.onHide; tyto různé lifecycle kroky se nesmějí zaměňovat.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-0218c13103582c7d"></a>
### `GlucoBiteWidgetApp.getInitialView`

**ID:** `SYMBOL-0218c13103582c7d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:87`

```text
function getInitialView() as [WatchUi.Views] or [WatchUi.Views, WatchUi.InputDelegates]
```

Vytvoří plnou hlavní view a jejího navigačního delegáta nad stejnou instancí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez vstupních argumentů vytvoří new GlucoBiteWidgetView, předá ji new GlucoBiteDelegate a vrátí dvojici. Tím se nepřepíná na samostatnou diagnostickou aplikaci; devatenáct stránek vlastní view. Samotná konstrukce není potvrzení dat, připojení nebo fyzického zobrazení. Výjimky vytvoření nejsou v lokálním catch.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-03fe0ce6c756bf02"></a>
### `GlucoBiteWidgetApp.getGlanceView`

**ID:** `SYMBOL-03fe0ce6c756bf02` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:111`

```text
function getGlanceView()
```

Vrátí samostatnou malou kartu widgetu pro systémový seznam.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrátí seznam s novou GlucoBiteGlanceView. Ve zdroji nemá explicitní návratovou anotaci a nepředává navigační delegate hlavní view. Nevypočítává glykémii ani zde sama neprovádí síť. Vlastní glance obnovovací cesta je samostatná; staré obecné komentáře o zákazu sítě nebo minAPI 3.2 nejsou autoritou proti aktuální implementaci/manifestu 5.0.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-37f009959f78a4f0"></a>
### `GlucoBiteWidgetApp.getServiceDelegate`

**ID:** `SYMBOL-37f009959f78a4f0` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:117`

```text
function getServiceDelegate() as [System.ServiceDelegate]
```

Předá systému background delegáta a předtím zkusí udržet registrace.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů volá _ensureTimerRegistered a vrací seznam s novým GlucoBiteBackground. Nevyvolá přímo onTemporalEvent ani nepotvrzuje, kdy jej OS spustí. Případná chyba registračního helperu může zabránit vytvoření/návratu; vnější catch zde není. Nevrací foreground view nebo UI ticker.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-1059384ef3147812"></a>
### `GlucoBiteWidgetApp._ensureTimerRegistered`

**ID:** `SYMBOL-1059384ef3147812` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:188`

```text
function _ensureTimerRegistered() as Void
```

Při tokenové nebo párovací práci udržuje temporal a activity registraci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve čte jwt_token mimo catch a uzná pouze neprázdný String, bez ověření JWT platnosti. IsPairing má vlastní catch s výchozím false. Bez tokenu i párování nic neregistruje ani dosavadní timer nemaže. Jinak podle _timerNeedsRegister požádá o Duration 300 s; úspěšné API volání následně předá noteTimerRegistered. Current helper chybu zápisu stopy sám pohltí, takže stopa není spolehlivá doručenka OS. Po této větvi zkusí ještě aktivitu. Catch kryje temporal registraci, nikoli první Storage.getValue nebo každý další pomocný krok. Žádný důkaz sběru, síťového doručení či spárované identity.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-41b37d9a8ccce7b7"></a>
### `GlucoBiteWidgetApp._timerNeedsRegister`

**ID:** `SYMBOL-41b37d9a8ccce7b7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:226`

```text
function _timerNeedsRegister() as Lang.Boolean
```

Rozhodne, zda má aplikace zkusit obnovit temporal registraci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů čte now epochseconds. Přednost má Number last_bg_run, jinak Number lastTimerRegister. Neznámá stopa, now před stopou, stáří přísně nad 1800 s nebo chyba vracejí true. Přesně 1800 s ještě pokračuje ke kontrole API. GetTemporalEventRegisteredTime převede přes Current.secondsOf; pouze normalizovaná hodnota 300s dává false. Null/jiná hodnota/výjimka dávají true. Nevyžaduje přímo typ Duration a nic sama neregistruje. Last_bg_run značí vstup do background cyklu před jeho dokončením, nikoli úspěšně získaná či odeslaná data. Watchdog je projektová podmínka, ne garantovaná přesnost systému.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-e155b4f5743c2944"></a>
### `GlucoBiteWidgetApp._ensureActivityEventRegistered`

**ID:** `SYMBOL-e155b4f5743c2944` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetApp.mc:323`

```text
function _ensureActivityEventRegistered() as Void
```

Opakuje registraci dokončení aktivity a omezuje četnost zápisu její diagnostické stopy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** API registerForActivityCompletedEvent volá při každém vstupu do try. Teprve po něm čte nynější čas a act_reg_ok. Number stopu při nezáporném odstupu menším 86400 s nepřepisuje; přesná hranice nebo budoucí/nečitelná stopa vede k zápisu nynější epochy. Nejde o jeden zápis za kalendářní den. Jakákoli chyba v try vede na deleteValue(act_reg_ok), ale toto mazání už nemá další catch a může vyhodit. Chybějící stopa může souviset i s úložištěm, ne jen neexistující API registrací. Neprokazuje přijetí konkrétní sportovní aktivity.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

## Soubor `GlucoBiteDelegate.mc`

<a id="symbol-e49d268b551103fe"></a>
### `GlucoBiteDelegate`

**ID:** `SYMBOL-e49d268b551103fe` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:53`

```text
class GlucoBiteDelegate extends WatchUi.BehaviorDelegate
```

Převádí obecné ovládací události systému na akce hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** BehaviorDelegate drží odkaz na konkrétní GlucoBiteWidgetView. Další/předchozí stránka, výběr, menu a návrat mají vlastní malé metody. Nevlastní síť, párovací token, čítače stránek ani texty; změny dělá view. True návrat zpravidla znamená obslouženou událost, nikoli úspěšné stažení nebo zápis.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-de917d899037a44c"></a>
### `GlucoBiteDelegate.initialize`

**ID:** `SYMBOL-de917d899037a44c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:57`

```text
function initialize(view as GlucoBiteWidgetView)
```

Naváže navigační delegát na předanou hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** View GlucoBiteWidgetView je povinná reference. Volá BehaviorDelegate.initialize a uloží _view bez kopie. Neověřuje čerstvost dat, nedělá síť nebo údržbu. Vytváří jej getInitialView nad stejnou instancí, kterou vrací systému.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-4fe67fe599b55a62"></a>
### `GlucoBiteDelegate.onNextPage`

**ID:** `SYMBOL-4fe67fe599b55a62` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:62`

```text
function onNextPage() as Lang.Boolean
```

Předá událost další stránky hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů volá _view.nextPage a vrací true. Číslování/modulo i requestUpdate vlastní view, zde není další fetch. Výjimka view se bez lokálního catch propaguje. Ovládací událost není důkaz úspěšného vykreslení.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-236f937e6b652ffa"></a>
### `GlucoBiteDelegate.onPreviousPage`

**ID:** `SYMBOL-236f937e6b652ffa` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:67`

```text
function onPreviousPage() as Lang.Boolean
```

Předá událost předchozí stránky hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů volá _view.prevPage a vrací true. Změnu stavu a kreslení provádí view; tato metoda nesestavuje nový seznam stránek a nic neukládá na server. Bez vlastního catch.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-51c8fca1e8bacdf7"></a>
### `GlucoBiteDelegate.onSelect`

**ID:** `SYMBOL-51c8fca1e8bacdf7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:74`

```text
function onSelect() as Lang.Boolean
```

Předá výběr právě zobrazené stránce a zachová její výsledek obsluhy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrátí _view.activate(). Ta podle stránky obnovuje údaje, ukazuje potvrzení nebo provádí příslušnou diagnostickou akci. Boolean není potvrzení provedené sítě či mazání; pouze výsledek delegované obsluhy. Fyzická kombinace tlačítek závisí na zařízení, zde se nestanovuje.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-e7525acf273f69de"></a>
### `GlucoBiteDelegate.onMenu`

**ID:** `SYMBOL-e7525acf273f69de` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:81`

```text
function onMenu() as Lang.Boolean
```

Použije menu událost jako stejnou akci stránky jako výběr.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrátí _view.activate, nikoli samostatné systémové menu. Účel akce ukazuje patička konkrétní stránky. Nedělá vlastní diagnostiku nebo další request a má stejné chyby/návratovou smlouvu jako activate.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-1563dda1160bfcc9"></a>
### `GlucoBiteDelegate.onBack`

**ID:** `SYMBOL-1563dda1160bfcc9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:86`

```text
function onBack() as Lang.Boolean
```

Nejprve vrátí hlavní stránku, a teprve z ní zavře view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá _view.goBack. Při true událost končí; při false zavolá WatchUi.popView(SLIDE_DOWN). V obou větvích vrací true. Neodpojuje hodinky, nemaže cache ani neregistruje timer. Zastavení tickeru se váže na lifecycle onHide, ne na samotný tento návratový boolean. PopView nemá místní catch.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-07361f41704b79a2"></a>
### `GlucoBiteUnpairDelegate`

**ID:** `SYMBOL-07361f41704b79a2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:104`

```text
class GlucoBiteUnpairDelegate extends WatchUi.ConfirmationDelegate
```

Potvrdí výslovný souhlas s odpárováním hodinek.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ConfirmationDelegate drží původní view a zpracovává odpověď samostatného dialogu. Neprovádí sám storage/server operaci; vlastní ji metoda view unpairNow. Jiná odpověď než CONFIRM_YES nepředá žádnou odpárovací akci.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-8ccd35b33fa78705"></a>
### `GlucoBiteUnpairDelegate.initialize`

**ID:** `SYMBOL-8ccd35b33fa78705` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:108`

```text
function initialize(view as GlucoBiteWidgetView)
```

Naváže potvrzovací delegát na view příslušné akce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Povinný view argument uloží referencí po ConfirmationDelegate.initialize. Neotvírá dialog, nevyjadřuje souhlas a nevolá unpairNow. Vytváří jej hlavní view při žádosti o příslušné potvrzení.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-f66480abed724955"></a>
### `GlucoBiteUnpairDelegate.onResponse`

**ID:** `SYMBOL-f66480abed724955` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:113`

```text
function onResponse(response)
```

Předá potvrzené ano akci unpairNow v hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá response systému; jen přesné WatchUi.CONFIRM_YES volá _view.unpairNow(). Jiná odpověď než CONFIRM_YES nepředá žádnou odpárovací akci. Vždy pak vrací true jako obsluhu dialogu, nikoli potvrzení dokončeného úkonu. Chyba podřízené view se bez lokálního catch může propagovat.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-32434c664788f3cd"></a>
### `GlucoBiteResetCursorsDelegate`

**ID:** `SYMBOL-32434c664788f3cd` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:131`

```text
class GlucoBiteResetCursorsDelegate extends WatchUi.ConfirmationDelegate
```

Potvrdí výslovný souhlas s resetem sběrných kurzorů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ConfirmationDelegate drží původní view a zpracovává odpověď samostatného dialogu. Neprovádí sám storage/server operaci; vlastní ji metoda view resetCursorsNow. Jiná odpověď než CONFIRM_YES neprovede reset. Tato akce není odpárování ani odstranění celé fronty.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-b9a9816957599b3a"></a>
### `GlucoBiteResetCursorsDelegate.initialize`

**ID:** `SYMBOL-b9a9816957599b3a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:135`

```text
function initialize(view as GlucoBiteWidgetView)
```

Naváže potvrzovací delegát na view příslušné akce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Povinný view argument uloží referencí po ConfirmationDelegate.initialize. Neotvírá dialog, nevyjadřuje souhlas a nevolá resetCursorsNow. Vytváří jej hlavní view při žádosti o příslušné potvrzení.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-25d735dbc72f4aa6"></a>
### `GlucoBiteResetCursorsDelegate.onResponse`

**ID:** `SYMBOL-25d735dbc72f4aa6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:140`

```text
function onResponse(response)
```

Předá potvrzené ano akci resetCursorsNow v hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá response systému; jen přesné WatchUi.CONFIRM_YES volá _view.resetCursorsNow(). Jiná odpověď než CONFIRM_YES neprovede reset. Tato akce není odpárování ani odstranění celé fronty. Vždy pak vrací true jako obsluhu dialogu, nikoli potvrzení dokončeného úkonu. Chyba podřízené view se bez lokálního catch může propagovat.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-695e5c4ba29ad1c2"></a>
### `GlucoBitePairConfirmDelegate`

**ID:** `SYMBOL-695e5c4ba29ad1c2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:172`

```text
class GlucoBitePairConfirmDelegate extends WatchUi.ConfirmationDelegate
```

Rozlišuje potvrzení zamýšleného účtu od odmítnutí čekajícího párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ConfirmationDelegate vlastní referenci na view a slouží pro dialog maskovaného účtu. Na rozdíl od resetového/odpárovacího delegáta předává i nekladnou odpověď: vše kromě přesného ano je pairRejected. Samotné zobrazení nebo zavření dialogu není aktivace tokenu; skutečné zápisy vlastní PairingFg přes view.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-088355ff2456c841"></a>
### `GlucoBitePairConfirmDelegate.initialize`

**ID:** `SYMBOL-088355ff2456c841` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:176`

```text
function initialize(view as GlucoBiteWidgetView)
```

Naváže odpověď na účetní potvrzení k původní hlavní view.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Povinnou GlucoBiteWidgetView uloží po ConfirmationDelegate.initialize. Neprovádí síť, nečte účet ani token a nesestavuje text identity. Vytváří jej _askPairConfirm v hlavní view.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-f70c1bf12aed3168"></a>
### `GlucoBitePairConfirmDelegate.onResponse`

**ID:** `SYMBOL-f70c1bf12aed3168` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDelegate.mc:181`

```text
function onResponse(response)
```

Pošle přesné ano na potvrzení účtu a ostatní odpovědi na odmítnutí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Response==CONFIRM_YES volá pairConfirmed, jinak pairRejected; potom vrátí true. Neověřuje znovu maskovaný účet, časovou platnost tokenu nebo úspěch zápisu. Tyto podmínky řeší navazující vrstva. Neobsahuje vlastní catch. Je důležité odlišit toto odmítnutí od nekladné odpovědi resetu, která pouze nic nespustí.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

## Soubor `GlucoBiteFetcher.mc`

<a id="symbol-bd0e87d48708ef70"></a>
### `GlucoBiteFetcher`

**ID:** `SYMBOL-bd0e87d48708ef70` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:19`

```text
class GlucoBiteFetcher
```

Udržuje jeden foreground požadavek na current a omezuje jeho opakování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Instance vlastní _busy, _lastAttempt v epochových sekundách a zachycenou generaci párování. Vytváří ji hlavní view a sdílí pro své obnovovací akce. URL je kompilovaná konstanta klienta `GlucoBitePairing.URL_CURRENT` (od 1.31.0 z vygenerovaného `GlucoBiteServer.mc`) pro GET /api/v1/garmin-ciq/current, nikoli samostatné UI nastavení. Nelze z konstrukce odvodit dostupnost backendu. Výsledná cache patří Current; fetcher sám nepočítá IOB nebo dávku a nemá vlastní timeout pro trvale chybějící callback.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-f2015adead0c958a"></a>
### `GlucoBiteFetcher.initialize`

**ID:** `SYMBOL-f2015adead0c958a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:39`

```text
function initialize()
```

Vynuluje stav nové foreground obnovy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů nastaví _busy=false, _lastAttempt=null a _gen=null. Nečte aktuální token ani starou cache, nic nemaže a nezahajuje síť. Opětovné vytvoření instance začíná s vlastní novou lokální historií pokusů; nejde o sdílený globální cooldown všech procesů.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-60d1dfd652007fb0"></a>
### `GlucoBiteFetcher.isBusy`

**ID:** `SYMBOL-60d1dfd652007fb0` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:45`

```text
function isBusy() as Lang.Boolean
```

Vrátí místní příznak rozpracovaného foreground požadavku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrací _busy. Neptá se Communications, serveru ani Bluetooth a neobsahuje stáří či watchdog. Používá jej view pro patičku a omezení další obnovy. False neznamená úspěšně uložená nová data a true není doklad živého přenosu.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-d85fac0b521cd613"></a>
### `GlucoBiteFetcher.refresh`

**ID:** `SYMBOL-d85fac0b521cd613` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:53–111`.

```text
function refresh(manual as Lang.Boolean) as Lang.Boolean
```

**Účel:** Při splněných místních podmínkách předá popředí widgetu GET current na adresu vloženou při sestavení.

**Vstupy:** manual je boolean: true volí minimální odstup 10 s, false 60 s. Metoda čte _busy, _lastAttempt, Time.now, neprázdný token z úložiště a Pairing.awaitingRepair; adresu bere z Pairing.URL_CURRENT.

**Výsledek:** Boolean true znamená bezvýjimečné předání makeWebRequest, nikoli doložené doručení, přijatou odpověď nebo uložení. False znamená místní blokování nebo synchronní výjimku request bloku.

**Postup:** Zastaví při busy, při now-lastAttempt menším než zvolená mez, bez neprázdného String tokenu nebo při awaitingRepair. Nastaví busy a lastAttempt, zachytí generaci a v request try zvýší UI radio čítač a předá GET na generované Pairing.URL_CURRENT s null tělem, Bearer, JSON a onResponse.

**Vedlejší účinky:** Mutuje _busy/_lastAttempt/_gen a zkouší čítač UI rádia; platformě předá požadavek. Při synchronní chybě vrátí busy=false, ale zaznamenaný lastAttempt ponechá. Odpověď až onResponse ukládá přes Current.store.

**Chyby a meze:** Tokenové čtení má vlastní catch; awaitingRepair a zachycení generace leží mimo request try a mohou mít jiné výjimky. Neexistuje vlastní timeout zablokovaného _busy. Ruční požadavek nepřekračuje autorizaci ani neobchází repair stav.

**Volající a návaznosti:** Sdílený Fetcher používá hlavní plná view a diagnostika. Glance jej nevolá a používá vlastní GlanceNet. Obě current cesty teď čtou tentýž generovaný URL_CURRENT, ne své bývalé lokální URL literály.

**Čas a souběh:** Přesná rovnost 10/60 s projde; záporný rozdíl po změně hodin je stále menší než limit a blokuje. _busy platí pro tuto instanci; generation chrání pozdější callback podle samostatné onResponse karty.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-zivotni-cyklus.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-3b6692ef3fc7358e"></a>
### `GlucoBiteFetcher.onResponse`

**ID:** `SYMBOL-3b6692ef3fc7358e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:115`

```text
function onResponse(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Uvolní foreground požadavek a přijme pouze odpověď pro zachycenou generaci párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá číselný responseCode a Dictionary/String/null data. Nejdříve _busy=false. Pokud Current.genOk(_gen) nevyhoví, jen požádá o překreslení a nic neuloží. Jinak předá Current.store generaci, kód, data a aktuální epochseconds a potom requestUpdate. Interpretaci 200/204/chyb vlastní Current. Funkce nevaliduje fyzickou dávku a její requestUpdate nemá lokální catch; samotná odpověď nemusí znamenat čerstvé měření.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-f253a9ca404030e5"></a>
### `GlucoBiteFetcher.errorText`

**ID:** `SYMBOL-f253a9ca404030e5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteFetcher.mc:130`

```text
function errorText(code as Lang.Number or Null) as Lang.String
```

Převede kód současné current chyby na krátký text widgetu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nullable Number: null/200/204 dává prázdný text, ERR_STORE informaci o neuložení,401 token neplatí,403 přístup,404 chybějící funkci,429 četnost a>=500 serverový problém. Záporné -104/-300/-101/-400 mají vlastní texty; jiný záporný Sit:code, ostatní Chyba code. Text je mapa klienta, ne nová síťová diagnóza nebo důkaz příčiny konkrétního výpadku. Nic nezapisuje, nevyvolá párování a neobsahuje vlastní retry.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

## Soubor `GlucoBitePairPoll.mc`

<a id="symbol-7a087a1f3e2c4b99"></a>
### `GlucoBitePairPoll`

**ID:** `SYMBOL-7a087a1f3e2c4b99` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:26`

```text
module GlucoBitePairPoll
```

Drží foreground ticker jen po dobu potřebného párovacího průchodu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Modul bez background anotace vlastní nullable _ticker. Startuje jej plná view při onShow nebo po odpárování, zastavuje onHide nebo ticker sám. TICK_MS = 1000 je časovač odpočtu/obsluhy, nikoli HTTP interval. Aktivní párování a cooldown vlastní Pairing. Nespouští se jako samostatná služba ani z App.onStart; z této struktury neplyne obecný zákaz jiné glance síťové cesty.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-75b667646e0e0297"></a>
### `GlucoBitePairPoll.start`

**ID:** `SYMBOL-75b667646e0e0297` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:41`

```text
function start() as Void
```

Pokusí se založit jediný ticker, pokud ještě párovací stav vyžaduje práci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Existující _ticker hned ponechá. Pending token určený k potvrzení hned vrací bez nového timeru. Jinak needed=isPairing nebo absence tokenu; chyba čtení v této části nastaví false. Při needed vytvoří nový GlucoBitePairTicker a uchová ho jen po kladném start. Konstrukce/start mají catch, nic nevrací. Nepotvrzuje aktivaci účtu ani okamžitý síťový request a nenahrazuje background párovací cestu.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-9aa5679149ec5ba5"></a>
### `GlucoBitePairPoll.stop`

**ID:** `SYMBOL-9aa5679149ec5ba5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:69`

```text
function stop() as Void
```

Odpojí uložený ticker a zkusí zastavit jeho timer.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů nejprve přesune _ticker do lokální reference a modulovou hodnotu nastaví null. Prázdný stav hned vrací; jinak t.stop v catch. Neodpojuje účet, neruší background temporal událost ani čekající request Pairing. Vynulování reference není potvrzení nativního zastavení.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-93e0fa7ce28a6243"></a>
### `GlucoBitePairTicker`

**ID:** `SYMBOL-93e0fa7ce28a6243` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:80`

```text
class GlucoBitePairTicker
```

Spravuje timer callback a vlastní čítač pro omezení překreslování při párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Třída vlastní _timer a _tick; IDLE_REDRAW_TICKS = 5 odlišuje platný kód s odpočtem od neodpočítávaného čekání. Timer API dostává method(:onTick) na instanci. Modul PairPoll ji drží, aby trvala po dobu potřebné práce. Síťové podmínky neimplementuje znovu a nedefinuje přesné skutečné systémové načasování.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-460e616c897f2812"></a>
### `GlucoBitePairTicker.initialize`

**ID:** `SYMBOL-460e616c897f2812` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:103`

```text
function initialize()
```

Vytvoří prázdný timer a nulový čítač tiků.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů nastaví _timer=null a _tick=0. Nic neregistruje u OS, nesahá na token a nečte čas. Volá vytvoření nové instance z PairPoll.start.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-d39ba43b15c33a37"></a>
### `GlucoBitePairTicker.start`

**ID:** `SYMBOL-d39ba43b15c33a37` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:109`

```text
function start() as Lang.Boolean
```

Požádá o opakovaný 1000 ms timer navázaný na onTick.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vytvoří Timer.Timer a start(method(:onTick),TICK_MS,true). Teprve po bezvýjimečném volání uloží _timer a vrátí true. Catch nastaví null a vrátí false. Neobsahuje vlastní guard pro opakované přímé volání na téže instanci; běžný volající deduplikuje v modulu PairPoll. True není měření skutečné sekundové přesnosti nebo úspěchu párování.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-3c71a267c81fcb93"></a>
### `GlucoBitePairTicker.stop`

**ID:** `SYMBOL-3c71a267c81fcb93` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:121`

```text
function stop() as Void
```

Zkusí zastavit konkrétní foreground časovač.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve odpojí _timer do null, bez reference vrátí, jinak stop v catch. Nemění _tick ani modulovou referenci; běžná obsluha volá PairPoll.stop, která řeší obě vrstvy. Bez výsledku potvrzujícího OS stav, bez nativního měření.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

<a id="symbol-78b025f68137df45"></a>
### `GlucoBitePairTicker.onTick`

**ID:** `SYMBOL-78b025f68137df45` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairPoll.mc:136`

```text
function onTick() as Void
```

Posune párovací pokus a podle aktuálního stavu požádá o překreslení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pending token vede na PairPoll.stop, requestUpdate a return, protože čeká na uživatele. Jinak pairing=isPairing nebo absence tokenu, chyba je false; při false také stop a závěrečné překreslení. Při práci zavolá tryPair(false) v catch, potom zvýší _tick. Z liveCode(now) zjistí odpočet; chyba zde naopak upřednostní překreslení. S platným kódem žádá update po každém obslouženém tiku, jinak při násobku 5. Zjištění je až po tryPair. Každý tick není síťový request a pět tiků není přesně změřených 5 s; vlastní cooldown a dostupnost rozhoduje Pairing. Nic nepotvrdí za uživatele.

**Ověření:** Individuální čtení původního těla a potřebných volajících/závislostí, vyvážená lexikální inventura a API kontext. Žádný nový Monkey C/runtime nebo nativní průchod.

**Souvislosti:** [Modul a pravidla](../../technika/garmin-zivotni-cyklus.md) · [Ovládání](../../uzivatel/garmin-otevreny-widget.md) · [Párování](../../uzivatel/garmin-parovani.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024).

