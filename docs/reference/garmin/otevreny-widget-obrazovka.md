# Hlavní obrazovka otevřeného widgetu

[Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md)

GlucoBiteWidgetView je jedna view s devatenácti stránkami. Zde je všech 38 deklarací: třída a 37 metod. Od systému přijímá lifecycle, od BehaviorDelegate navigaci a od potvrzovacích delegátů odpovědi; sama drží fetcher, stránku a cache lokální sondy. Kreslení diagnostiky deleguje na Diag. Účel každé metody je oddělený od toho, co skutečně bylo vykonané: toto je zdrojový přezkum a vyvážená lexikální inventura, nikoli nativní AST, build nebo průchod obrazovky.

**Společné parametry kreslení:** dc je kontext zařízení; w/h jsou šířka/výška v px, cx vodorovný střed, pad minimální boční odstup, y aktuální horní pozice, footerY horní hranice patičky a maxW dostupná šířka. Návrat y znamená další svislou pozici v px. Fonty jsou identifikátory Graphics, snapshot/stat slovníky mají význam popsaný v technickém kontextu. Časy now/fetched/bolusAt a stáří jsou sekundy, okna statistik hodiny; procenta a počet měření jsou samostatné údaje. Toto společné značení platí pro níže uvedené signatury.


<a id="symbol-021b7f13cc6c600e"></a>
### `GlucoBiteWidgetView`

**ID:** `SYMBOL-021b7f13cc6c600e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:73`

```text
class GlucoBiteWidgetView extends WatchUi.View
```

Řídí jednu otevřenou obrazovku s devatenácti stránkami widgetu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Třída vlastní jednu instanci foreground Fetcher, číslo stránky a dočasnou cache měřených metrik. Inicializuje se na glykémii; next/prev cyklí 0–18, návrat nejprve přejde na první stránku. Framework volá onShow/onHide/onUpdate, BehaviorDelegate předává výběr a navigaci a tři potvrzovací delegáty změnu účtu/kurzorů. Pro diagnostické stránky deleguje na GlucoBiteDiag, nikoli na další nezávislou view. Kreslí přijaté hodnoty a stav, ne výpočet léčebné dávky; nativní vykreslení a zařízení zde neproběhly.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-aceb2cd252631038"></a>
### `GlucoBiteWidgetView.initialize`

**ID:** `SYMBOL-aceb2cd252631038` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:179`

```text
function initialize()
```

Založí stav nové instance hlavní obrazovky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá View.initialize, vytvoří jediný GlucoBiteFetcher, nastaví PAGE_GLUCOSE a _metrics=null. Vytvoření view samo není potvrzené spárování, úspěšný request nebo provedení všech devatenácti stran. Stejný fetcher se pak předává zobrazení chyb a ručnímu obnovení.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-5ffadd183c3a6666"></a>
### `GlucoBiteWidgetView.onLayout`

**ID:** `SYMBOL-5ffadd183c3a6666` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:191`

```text
function onLayout(dc as Graphics.Dc) as Void
```

Ponechá rozložení na aktuálním kreslení obrazovky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Hook přijímá Graphics.Dc, ale jeho tělo je prázdné. Nemá zápis, návratovou hodnotu nebo síť. Rozměry a rozvržení se určují až v onUpdate a kreslicích helperách; nejde o chybějící další inicializaci dat.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-ad8bdb5d25a67933"></a>
### `GlucoBiteWidgetView.onShow`

**ID:** `SYMBOL-ad8bdb5d25a67933` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:194`

```text
function onShow() as Void
```

Při otevření přednostně řeší potvrzení účtu a potom párování či obnovu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pokud _askPairConfirm otevře dialog, ihned skončí. Jinak v try povolí foreground párování, zkusí tryPair(false) a spustí PairPoll. Výjimku zachytí bez hlášení. Při _pairingBusy už nepokračuje; jinak volá _fetcher.refresh(false). Znamená pokus o práci, ne jistý příchod dat; návrat z dialogu může znovu vyvolat tento lifecycle.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-3189464b2463f051"></a>
### `GlucoBiteWidgetView.onHide`

**ID:** `SYMBOL-3189464b2463f051` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:243`

```text
function onHide() as Void
```

Při skrytí obrazovky se pokusí zastavit foreground párovací poll.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá PairPoll.stop v try/catch. Neruší tím automaticky všechny rozpracované fetchery nebo background službu a nemaže cache, token či frontu. Řešení jejich případných dokončených odpovědí zůstává vlastníkům těchto modulů.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-74f830192fe038cc"></a>
### `GlucoBiteWidgetView.nextPage`

**ID:** `SYMBOL-74f830192fe038cc` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:254`

```text
function nextPage() as Void
```

Přejde na následující stránku ve stejné smyčce.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nastaví (_page+1)%PAGE_COUNT a vyžádá WatchUi.requestUpdate. Při běžném interním stavu tak po stránce 19 následuje 1. Neprovádí samostatnou síťovou obnovu nebo vytvoření další view; data dané strany se čtou při následujícím onUpdate.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-3064e41fb1de4e47"></a>
### `GlucoBiteWidgetView.prevPage`

**ID:** `SYMBOL-3064e41fb1de4e47` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:259`

```text
function prevPage() as Void
```

Přejde na předchozí stránku v devatenáctistránkové smyčce.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Použije (_page+PAGE_COUNT−1)%PAGE_COUNT a requestUpdate, takže z první běžné stránky přejde na poslední. Nemění účet ani síťové nastavení. BehaviorDelegate jej používá pro předchozí stránku podle systémového ovládání zařízení.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-eca81b032b525473"></a>
### `GlucoBiteWidgetView.goBack`

**ID:** `SYMBOL-eca81b032b525473` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:269`

```text
function goBack() as Lang.Boolean
```

Rozliší návrat na první stránku od odchodu z widgetu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Je-li _page jiná než PAGE_GLUCOSE, nastaví ji na první, requestUpdate a true. Na první vrací false bez změny; vlastní GlucoBiteDelegate pak provede popView. Tato metoda sama widget nezavírá a neposílá požadavek.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-85be8576d1a518a9"></a>
### `GlucoBiteWidgetView.activate`

**ID:** `SYMBOL-85be8576d1a518a9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:281`

```text
function activate() as Lang.Boolean
```

Předá výběr akci právě otevřené stránky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Na stranách 1–3 zkusí obnovu; na první má přednost potvrzení účtu. Spojeni otevře potvrzení odpárování, Prenos potvrzení resetu kurzorů. Senzory a obě Denni data zahodí _metrics pro nové měření. Zdravi resetuje evidenci overflow, Spotreba/Radio měřidla; zachycené chyby jsou tiché. Pro jiné strany vrací false, pro obslouženou větev true i když např. refreshNow ve skutečnosti nezačal. Není to obecný ruční upload nebo výpočet inzulínu.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-7b0bb9cd44debf60"></a>
### `GlucoBiteWidgetView.refreshNow`

**ID:** `SYMBOL-7b0bb9cd44debf60` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:368`

```text
function refreshNow() as Lang.Boolean
```

Zkusí ruční obnovu hodnot foreground fetcherem.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Při probíhajícím párování jen vyžádá update a vrátí false. Jinak volá _fetcher.refresh(true), vyžádá update a vrátí právě jeho Boolean started. Návrat true znamená zahájení podle fetcheru, ne úspěšný HTTP výsledek nebo čerstvé CGM.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-49894b4a02bb65bf"></a>
### `GlucoBiteWidgetView._confirmUnpair`

**ID:** `SYMBOL-49894b4a02bb65bf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:379`

```text
function _confirmUnpair() as Void
```

Otevře potvrzení před odpárováním a mazáním lokálních dat.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pushne WatchUi.Confirmation s přesným textem Odparovat hodinky?, GlucoBiteUnpairDelegate(self) a SLIDE_UP. Výjimku UI pohltí, žádný náhradní dialog nebo potvrzení smazání nevrací. Delegát volá unpairNow jen po CONFIRM_YES; samotné otevření této metody nic nemaže.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-fc6c41b6afdff8ee"></a>
### `GlucoBiteWidgetView._confirmResetCursors`

**ID:** `SYMBOL-fc6c41b6afdff8ee` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:393`

```text
function _confirmResetCursors() as Void
```

Otevře samostatné potvrzení nového rozběhu sběru.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Použije text Rozjet sber znovu?, vlastní GlucoBiteResetCursorsDelegate a SLIDE_UP; chybu pohltí. Tato cesta není odpárování. Po výslovném potvrzení delegát volá resetCursorsNow, který ponechá token a fronty; další historické čtení se řídí prvním omezeným oknem kolektoru.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-972a8d6df3a098ce"></a>
### `GlucoBiteWidgetView.resetCursorsNow`

**ID:** `SYMBOL-972a8d6df3a098ce` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:409`

```text
function resetCursorsNow() as Void
```

Pokusí se resetovat kurzory a překreslí aktuální stránku.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá InfoFg.resetCursors v try/catch a pak requestUpdate. Nevolá clearQueue, unpair nebo synchronní upload. Nevrací potvrzení úspěšného smazání; pomocná funkce má vlastní best-effort zachycení. Změna působí na následující čtení historie, ne na již uložené serverové záznamy.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-739ff839d7b784b7"></a>
### `GlucoBiteWidgetView.unpairNow`

**ID:** `SYMBOL-739ff839d7b784b7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:414`

```text
function unpairNow() as Void
```

Předá odpárování diagnostickému vlastníkovi a vrátí view na první stránku.

**Vstupy, výsledek, chyby, účinky a návaznosti:** V try volá GlucoBiteDiag.unpair, zahodí cache metrik, nastaví PAGE_GLUCOSE, zkusí znovu PairPoll.start a requestUpdate. Diag vlastní zahození tokenu, front/kurzorů/current a pokus o serverové odvolání. Obal sám jejich úspěch neměří a při zachycené chybě stejně překreslí, proto samotný přechod na stránku 1 není dokladem všech vedlejších účinků.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-554310e125813891"></a>
### `GlucoBiteWidgetView._pendingConfirm`

**ID:** `SYMBOL-554310e125813891` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:434`

```text
function _pendingConfirm() as Lang.Boolean
```

Zjistí, zda je dostupný odložený token k potvrzení na hodinkách.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Deleguje Pairing.hasPendingToken a při výjimce vrací false. Volají ji párovací kreslení a text akce na první stránce. Nenulový token se zde neaktivuje, nečte se celé heslo ani neprovede souhlas.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-32f0a87e270442f1"></a>
### `GlucoBiteWidgetView._askPairConfirm`

**ID:** `SYMBOL-32f0a87e270442f1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:440`

```text
function _askPairConfirm() as Lang.Boolean
```

Sestaví dialog pro výslovné potvrzení účtu na hodinkách.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nejprve čte hasPendingToken a případný Info.pendingHint; chyba nebo absence pending vrací false. Neprázdný String hint se ukáže, jinak Ucet nelze overit!. Vytvoří dotaz Sparovat s účtem a text o zobrazení jeho glykémie/inzulínu, pushne vlastní PairConfirmDelegate a vrátí true pouze při úspěšném pushView. Chyba UI dává false. Potvrzení/odmítnutí provádí až odpověď delegáta, informace hint sama neověřuje identitu osoby.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-a4e9e9cb30db6849"></a>
### `GlucoBiteWidgetView.pairConfirmed`

**ID:** `SYMBOL-a4e9e9cb30db6849` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:485`

```text
function pairConfirmed() as Void
```

Předá výslovné potvrzení pending tokenu jeho foreground správci.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá PairingFg.confirmPending v try/catch, jeho Boolean však nevyužije. Pak zahodí _metrics, přejde na glykémii a requestUpdate. ConfirmPending může vrátit false při mezitím propadlém tokenu nebo vyhodit chybu, kterou tento obal pohltí. Překreslení proto není samo důkaz aktivace; rozhodující jsou následné skutečné stavy.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-e319d317d264d9af"></a>
### `GlucoBiteWidgetView.pairRejected`

**ID:** `SYMBOL-e319d317d264d9af` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:497`

```text
function pairRejected() as Void
```

Předá odmítnutí účtu a připraví nové zobrazení párování.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Volá PairingFg.rejectPending v try/catch a stejně resetuje cache/stránku a žádá update. Vlastník zahazuje pending token a kód, neprovádí zde totéž serverové odvolání jako odpárování aktivního tokenu. Obal nevrací stav odstranění a nezkouší odmítnutý token sám použít.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-deabe4bd5f5da7ba"></a>
### `GlucoBiteWidgetView._pairingBusy`

**ID:** `SYMBOL-deabe4bd5f5da7ba` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:513`

```text
function _pairingBusy() as Lang.Boolean
```

Přečte společný stav probíhajícího párovacího requestu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací Pairing.isBusy, při chybě false. OnShow a refreshNow podle něj rozhodují, zda se mají pokusit o foreground current obnovu. Je to zjednodušený lokální příznak, ne přímé měření Bluetooth nebo serveru.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-5b7ad59928f5e123"></a>
### `GlucoBiteWidgetView.onUpdate`

**ID:** `SYMBOL-5b7ad59928f5e123` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:519`

```text
function onUpdate(dc as Graphics.Dc) as Void
```

Složí právě vybranou stránku ze snapshotu a diagnostických vlastníků.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z dc získá rozměry, vymaže pozadí, určí hlavičku/patičku a přečte Info.snapshot(Time.now). Za paired zde považuje stavy jiné než notoken/pairing; nejde o samostatný dotaz platnosti tokenu. Nastaví diagnostické číslo 1–19 a podle PAGE_* volá glykémii/párování, dvě statistiky nebo konkrétní Diag stránku. U měřených metrik používá _ensureMetrics. Nakonec vykreslí patičku se skutečnou akcí. Nemá jeden vnější catch kolem všeho kreslení; předpokládá typy snapshotu a chyby helperů se mohou propagovat. Nativní kreslení zde neproběhlo.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-a5061cc583df94d8"></a>
### `GlucoBiteWidgetView._ensureMetrics`

**ID:** `SYMBOL-a5061cc583df94d8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:624`

```text
function _ensureMetrics() as Void
```

Načte měřené diagnostické metriky jen při prázdné cache.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pokud _metrics už není null, končí. Jinak uloží výsledek GlucoBiteProbe.run; chybu převede na _metrics=null. Strany Senzory/Denni data/Denni data2 sdílejí tuto cache, výběr příslušné akce ji zahodí. Nejde o nové serverové stažení nebo o potvrzení, že všechny metriky zařízení podporuje.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-72d62d723abe7bb9"></a>
### `GlucoBiteWidgetView._pageTitle`

**ID:** `SYMBOL-72d62d723abe7bb9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:637`

```text
function _pageTitle(paired as Lang.Boolean) as Lang.String
```

Vybere přesný nadpis pro číslo stránky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Čte uzavřené _page a parametr paired. První stránka je Glykemie nebo Parovani, další vracejí Statistiky, Statistiky 2, Spojeni, Naposledy, Prenos, Ztraty, Chyby, Chyby drive, Senzory, Denni data, Denni data 2, Aktivity, Aktivity 2, Aktivity 3, Zarizeni, Zdravi a Spotreba; výchozí zbytek Radio. Nedokládá obsah jednotlivé diagnostiky a při nekorektním interním indexu stále použije poslední default.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-994c6c18107bb278"></a>
### `GlucoBiteWidgetView._header`

**ID:** `SYMBOL-994c6c18107bb278` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:666`

```text
function _header(dc as Graphics.Dc, w as Lang.Number, cx as Lang.Number,
                     y as Lang.Number, title as Lang.String) as Lang.Number
```

Vykreslí nadpis a pořadí stránky nad oddělovací čarou.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Parametry dc/w/cx/y/title doplňují _page a PAGE_COUNT. Vypočte písmo XTINY, výšku a boční inset, rowEnds umístí titul proti textu n/19, poté nakreslí čáru a vrátí další y o 3 px níže. Nemění data ani stránku; skutečné rozměry závisejí na dc a kreslicích helperách.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-66cd777d5ffdb92f"></a>
### `GlucoBiteWidgetView._drawFooter`

**ID:** `SYMBOL-66cd777d5ffdb92f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:685`

```text
function _drawFooter(dc as Graphics.Dc, pad as Lang.Number,
                         y as Lang.Number, action as Lang.String) as Void
```

Upřednostní v patičce běžící obnovu, současnou chybu nebo navigační rady.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z dc/pad/y/action určí dostupnou šířku s inset. Pokud fetcher busy, zobrazí Aktualizuji... a končí. Jinak na hlavní stránce při Info.lastError ukáže zkrácený errorText. Zbývající případy předá footerHints s action a dalsi>. Chyba neplatná po novém úspěchu se nemá brát z raw lastErrorAny. Patička sama neprovádí opakování requestu.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-60df7d2ca70e188e"></a>
### `GlucoBiteWidgetView._drawGlucose`

**ID:** `SYMBOL-60df7d2ca70e188e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:717`

```text
function _drawGlucose(dc as Graphics.Dc, w as Lang.Number, h as Lang.Number,
                          cx as Lang.Number, pad as Lang.Number,
                          y as Lang.Number, footerY as Lang.Number,
                          snap as Lang.Dictionary) as Void
```

Vykreslí glykémii, stáří, IOB, bolus a případný malý graf.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Ze snapshotu čte unit/state/hide/fresh a hranice pro jednotku. Číslo má jen stateok a nehide, trendovou šipku navíc fresh; jinak -- a odpovídající text nodata/never/stáří. Velké číslo se šipkou se snaží zmenšit nejvýše čtyřikrát faktorem 0,8. Následuje jednotka/stáří, IOB přes iobLine a fitFont, volitelný bolus přes _bolusText a pak series, pouze pokud zůstane více než dvě výšky písma XTINY před patičkou. Graf výšku omezí na 22 % displeje. Bolus používá pevné XTINY bez vlastního fit/wrap a jeho nový řádek zmenšuje prostor grafu. To není důkaz výsledného nativního layoutu na všech modelech.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-cad71af844c2b153"></a>
### `GlucoBiteWidgetView._bolusText`

**ID:** `SYMBOL-cad71af844c2b153` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:864`

```text
function _bolusText(snap as Lang.Dictionary) as Lang.String or Null
```

Převede známý bolusový epochový čas na řádek hlavního widgetu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nejprve požaduje String state přesně ok, jinak null a řádek se nekreslí. IobHide chybějící nebo true dává bolus?; teprve potom čte K_BOLUS_AT. Není-li Lang.Number, vrací bolus--. Rozdíl Time.now−at pod 60 sekund dává bolus ted, pod 60 min bolus pred n min, do 24 h n h zbytek min, dále celé dny. Budoucí epoch také spadne do ted. GetValue zde nemá catch. IobHide nastavuje Info.snapshot na false jen uvnitř větve s existujícím IOB, proto známý bolus při chybějícím IOB stále může dát ?. Jde o sekundový věk synchronizovaného záznamu, ne potvrzení posledního fyzického podání nebo návrh další dávky.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-e00aba381d7b6ad4"></a>
### `GlucoBiteWidgetView._arrowRadius`

**ID:** `SYMBOL-e00aba381d7b6ad4` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:878`

```text
function _arrowRadius(valueH as Lang.Number) as Lang.Number
```

Odvodí velikost trendové šipky od výšky čísla.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z valueH vezme 22% a toNumber, nejméně 6 px. _drawGlucose tím znovu počítá šířku celé skupiny při zmenšování fontu. Neinterpretuje rychlost změny glykémie; směr a kreslení vlastní trendArrow podle snapshot.trend.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-11f8ee03971580a5"></a>
### `GlucoBiteWidgetView._drawStats`

**ID:** `SYMBOL-11f8ee03971580a5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:899`

```text
function _drawStats(dc as Graphics.Dc, w as Lang.Number, h as Lang.Number,
                        cx as Lang.Number, pad as Lang.Number,
                        y as Lang.Number, footerY as Lang.Number,
                        snap as Lang.Dictionary,
                        paired as Lang.Boolean) as Void
```

Vykreslí rozdělení času vůči cíli a případně uložený graf.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Bez paired ukáže Nejdriv sparuj hodinky a skončí; po nečerstvém/null statsAge volá _drawStatsStale a žádná stará procenta nekreslí. Při čerstvé odpovědi stačí některá z below/tir/tar k _drawBands; chybějící položky zůstanou neznámé. Bez pásem rozliší nodata od chybějící serverové statistiky a podle prostoru přidá vysvětlení, že widget nic nedopočítává. Řadu kreslí jen při přítomnosti a místu větším než 12 % výšky; graf maximálně 28 %. Starší komentář, že server řadu vůbec neposílá, není pravidlem této současné větve.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-2d0574272881bb1c"></a>
### `GlucoBiteWidgetView._drawStats2`

**ID:** `SYMBOL-2d0574272881bb1c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:974`

```text
function _drawStats2(dc as Graphics.Dc, w as Lang.Number,
                         cx as Lang.Number, pad as Lang.Number,
                         y as Lang.Number, footerY as Lang.Number,
                         snap as Lang.Dictionary,
                         paired as Lang.Boolean) as Void
```

Vykreslí samostatný podíl pod 3,9, průměr a počet měření.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Má stejné paired a stáří odpovědi brány jako _drawStats. TBR při nenull zobrazí jako Pod 3,9 (hypo) v procentech, nepřičítá jej ke třem pásmům cíle. Průměr formátuje v jednotce snapshotu; jeho vlastní okno přidá do popisku, pokud není shodné s existujícím oknem pásem. Null průměru či počtu píše nedostupne a podle místa doplní důvod nodata nebo chybějící čísla. Řádky předá Diag.drawRows; zde se průměr, počty ani procenta nepočítají.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-d00572ebc356f0cf"></a>
### `GlucoBiteWidgetView._stavBezDatSenzoru`

**ID:** `SYMBOL-d00572ebc356f0cf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1104`

```text
function _stavBezDatSenzoru(snap as Lang.Dictionary) as Lang.Boolean
```

Rozpozná výslovný snapshot stav nodata pro vysvětlující text.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vrací true pouze pokud snap[state] je Lang.String a přesně nodata. Není to test aktivního senzoru nebo poslední úspěšné synchronizace. Statistické kreslení jej používá pro konkrétní důvod chybějících hodnot.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-905871f4f7d719e2"></a>
### `GlucoBiteWidgetView._statsMissingText`

**ID:** `SYMBOL-905871f4f7d719e2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1110`

```text
function _statsMissingText(nodata as Lang.Boolean, other as Lang.String) as Lang.String
```

Vybere přesnější text pro známý stav bez CGM dat.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pro nodata=true vrátí Server nema data ze senzoru., jinak předaný other. Nemění stav nebo statistiky a nedokládá příčinu výpadku senzoru. Volá jej několik míst statistických stránek, aby nerozšiřovala server nemá data na všechny jiné příčiny chybějícího pole.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-990dd923d6b1aac6"></a>
### `GlucoBiteWidgetView._drawStatsStale`

**ID:** `SYMBOL-990dd923d6b1aac6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1126`

```text
function _drawStatsStale(dc as Graphics.Dc, cx as Lang.Number,
                             y as Lang.Number, footerY as Lang.Number,
                             maxW as Lang.Number,
                             age as Lang.Number or Null) as Void
```

Nahradí neaktuální statistická čísla vysvětlením jejich stáří.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vykreslí Statistiky nejsou aktualni. barvou úrovně 2. Pokud zůstane prostor pro dva řádky, null age nabídne Zatim nic nestazeno., jinak text Naposledy stazeno s fmtAgo. Z parametrů dc/cx/y/footerY/maxW rozhoduje jen o textu a místu; data nemaže. Null může pocházet i z chyby čtení, doslovný text tedy není nezávislý důkaz, že nikdy žádná odpověď neproběhla.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-1f269bd4a09938c7"></a>
### `GlucoBiteWidgetView._drawBands`

**ID:** `SYMBOL-1f269bd4a09938c7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1162`

```text
function _drawBands(dc as Graphics.Dc, w as Lang.Number, pad as Lang.Number,
                        y as Lang.Number, st as Lang.Dictionary) as Lang.Number
```

Rozloží tři serverová procenta pod/v/nad cílem do sloupců.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Ze st čte pořadí below/tir/tar a případné windowH. Vypočte třetiny šířky po inset a písmo přibližně 7,5 % výšky; hodnoty formátuje s%, null jako?. Každý text i popisek projde fitText. Po třech sloupcích přidá známé okno za n h a vrátí y. TBR do této trojice nepatří, součet nebo korekci do 100 % na hodinkách neprovádí.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-b968abf89f13364c"></a>
### `GlucoBiteWidgetView._drawPairCode`

**ID:** `SYMBOL-b968abf89f13364c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1241`

```text
function _drawPairCode(dc as Graphics.Dc, w as Lang.Number, h as Lang.Number,
                           cx as Lang.Number, pad as Lang.Number,
                           y as Lang.Number, footerY as Lang.Number,
                           state as Lang.String) as Void
```

Zobrazí právě dostupnou větev párovacího stavu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přečte pairStatus busy, pending, párovací zprávu a code/exp z diagnostických klíčů. Pending má přednost a volá _drawPendingConfirm, busy ukáže Paruji...; známý neprošlý kód předá _drawCodeBlock, jinak Kod vyprsel/Ziskavam kod/Sparuj znovu a zprávu. Kód bez známého exp zde není označen za prošlý. Neodesílá nový request při kreslení. Poslední podmíněná nápověda stále nabízí AppSettings zálohu, ale její aktuální cesta byla odstraněna; jde o evidovaný neplatný text, ne o použitelný náhradní návod.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-7c7fb8bae2e04343"></a>
### `GlucoBiteWidgetView._drawPendingConfirm`

**ID:** `SYMBOL-7c7fb8bae2e04343` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1354`

```text
function _drawPendingConfirm(dc as Graphics.Dc, w as Lang.Number,
                                 h as Lang.Number, cx as Lang.Number,
                                 pad as Lang.Number, y as Lang.Number,
                                 footerY as Lang.Number) as Void
```

Zobrazí, s jakým účtem čeká widget na potvrzení.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Zkusí přečíst pendingHint; neprázdný String ukáže jako účet, jinak Ucet nelze overit! s varovnou barvou. FitFont/FitText drží text v dostupné šířce a podle místa přidá čekání na výběr i vysvětlení neaktivovaného stavu. Neotevírá vlastní dialog, neaktivuje token a neověřuje serverovou identitu osoby; to řeší výběr přes _askPairConfirm a následní vlastníci.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-046969d2db6bc5b9"></a>
### `GlucoBiteWidgetView._drawCodeBlock`

**ID:** `SYMBOL-046969d2db6bc5b9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1407`

```text
function _drawCodeBlock(dc as Graphics.Dc, w as Lang.Number, h as Lang.Number,
                            cx as Lang.Number, pad as Lang.Number,
                            y as Lang.Number, footerY as Lang.Number,
                            code as Lang.String, exp as Lang.Number or Null,
                            now as Lang.Number) as Void
```

Vykreslí párovací kód a zbývající čas do jeho expirace.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z dc/w/h/pad/y/footerY rezervuje tři malé řádky a dělí kód na dva až když jeho šířka ve FONT_MEDIUM překročí místo. Zvolí nejširší řádek podle XTINY, pak fitFont do šířky/výšky a vykreslí všechny části. Známé exp−now omezí na 0, pod 60 sekund mění barvu a text formátuje _fmtCountdown. Podle místa doplní zadání v aplikaci. Neověřuje platnost kódu na serveru; nativní rozměry a fonty zde nebyly měřené.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-5241a812a99666ac"></a>
### `GlucoBiteWidgetView._splitCode`

**ID:** `SYMBOL-5241a812a99666ac` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1481`

```text
function _splitCode(code as Lang.String) as Lang.Array
```

Rozdělí dlouhý kód na nejvýše dva textové řádky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Nejprve hledá první pomlčku a při dvou nenull substringech ji vynechá; jinak dělí délku napůl. Příliš krátký nebo neúspěšně dělitelný vstup vrací jako jediné původní pole. Nekontroluje povolené znaky, délku párovacího protokolu nebo prázdné části; je to jen kreslicí pomocník.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).

<a id="symbol-4c227ccbb564150b"></a>
### `GlucoBiteWidgetView._fmtCountdown`

**ID:** `SYMBOL-4c227ccbb564150b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteWidgetView.mc:1502`

```text
function _fmtCountdown(seconds as Lang.Number) as Lang.String
```

Formátuje zbývající celé sekundy jako minuty a dvoumístný zbytek.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Použije seconds/60 a seconds%60, zbytek pod 10 doplní úvodní 0 a spojí dvojtečkou. Minuty nemají vlastní horní omezení. Sama neclampuje záporný vstup; běžný _drawCodeBlock jej omezí na nulu. Nic neplánuje ani neprodlužuje platnost kódu.

**Druh ověření:** Vlastní výklad po čtení původního těla a volajících. Vyvážený lexer zachoval přesné identifikátory a hodnoty, nejde o nativní překladač ani vykonání. [Kontext a pravidla](../../technika/garmin-otevreny-widget.md).

**Souvislosti:** [Reference](../README.md) · [Postupy v hodinkách](../../uzivatel/garmin-otevreny-widget.md) · [Technické vazby a pravidla](../../technika/garmin-otevreny-widget.md) · [Datová vrstva](otevreny-widget-data.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023).
