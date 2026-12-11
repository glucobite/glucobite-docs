# Garmin: od serverového bolusu k řádku na ciferníku

[Význam údaje na serveru](garmin-posledni-bolus.md) · [Uživatel Face](../uzivatel/garmin-cifernik.md) · [Cache widgetu](garmin-current-cache.md) · [G1](garmin-complications-g1.md) · [Reference Face](../reference/garmin/face.md) · [Vydání](../zmeny/vydani.md)

Widget **1.30.1** a Face **0.2.1** zachovávají zobrazení posledního bolusu známého serveru. Neprovádějí nový výpočet aktivního inzulínu a nevyvozují další dávku. Protokol posledního rychlého inzulínu vyžaduje backend alespoň 1.45.0 a widget alespoň 1.30.0; podpora nového modelu vívoactive 6 je až v sestavách 1.30.1/0.2.1. Widget mění serverový věk v sekundách na uložený okamžik a Face při kreslení formátuje jeho stáří.

Projektová textová evidence uvádí widget **1.30.1** dne 25. října ve **20:33** a Face **0.2.1** ve **20:34**, vždy **7/7 modelů** včetně `vivoactive6`. To dokládá zaznamenané sestavení, nikoli nové nahrání do hodinek. Poslední samostatné hlášení instalace se týká starší dvojice na Venu Sq 2; instalace nové dvojice na vívoactive 6 zatím doložena není. [Společná matice vydání](../zmeny/vydani.md) odděluje tyto důkazy. Žádné nové PRG, klíče, SDK nebo zařízení se při dokumentování nečetly ani nespouštěly.

```mermaid
flowchart LR
    S[Server: věk posledního rapid bolusu] --> C[Widget: _store200]
    C --> K[Cache: absolutní cg_bolat]
    K --> P[Background: GB DATA G1 pole 14]
    P --> D[FaceData.parse: bolusAt]
    D --> F[fmtBolus: stáří a čerstvost odpovědi]
    F --> V[Plná i úsporná plocha]
```

<a id="ulozeni"></a>
## Čas bolusu a podmínka úspěšného uložení

**CALC-GARMIN-BOLUS-EPOCH-CACHE** popisuje transportní časové pravidlo. `_store200` získá `last_bolus_ago_s` přes `_dInt`: přijímá Number nebo převod Float/Double na Number, chybějící či jiný typ dává null. Pro nezáporný věk `bAgo` použije `bAt=((now-bAgo)/60)*60`; jinak chce klíč smazat. `now` je předaný místní čas hodinek, nikoli automaticky `server_time` odpovědi.

V běžné kladné epochové doméně je záměrem celočíselného výrazu zarovnání na začátek minuty. Odvozené stáří tak může být až o 59 s vyšší než před zarovnáním. K tomu se přidává rozdíl časů zařízení/serveru a doba přenosu: tento zdroj je sám nekompenzuje. Údaj proto není přesnými stopkami podání. Typ Number je podle [Garmin API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Lang/Number.html) celé 32 bitové číslo; nativní aritmetika, přetečení a časový posun se v tomto přezkumu nevykonávaly. Zdroj nepřidává vlastní horní mez věku bolusu.

`cg_bolat` je deváté kritické pole. `_putIfOk` potvrzuje zpětným čtením nový čas nebo skutečnou nepřítomnost smazaného údaje. Neúspěch ponechá celkový příznak zápisu false, zapíše `ERR_STORE` a jeho čas a **neposune K_FETCHED**. Ostatní kritické zápisy se přesto zkusí; dříve provedené změny se nevracejí. Tato kontrola není transakce více klíčů ani důkaz odolnosti proti výpadku napájení.

Při **204** se bolus odstraňuje přes dosavadní `_del`, který chyby polyká a mazání zpětně neověřuje, a následně se čas stažení posune. Pokud skutečné čtení nebo mazání klíče selže, zdroj připouští zachovaný starý bolus s novým fetched. To je podmíněná cesta odvozená z kódu, nikoli nativně reprodukovaná porucha Storage. Příručka proto 204 neoznačuje za zaručené vyčištění každého klíče.

<a id="ramec"></a>
## Koncové pole G1 a kompatibilita

Publikátor po dosavadních třinácti polích připojí `;` a uložený Number bolusu, jinak prázdno. Jde o epochové sekundy, **bez násobení deseti**. Stav bez tokenu zůstává krátké `G1;X`. Časové brány publikace a oddělené GB IOB se nemění.

Face 0.2 stále přijímá běžný rámec s alespoň třinácti poli. Má-li index 13, parsuje jej jako bolusAt; nemá-li jej, nastaví bolusAt na null. Tím starší rámec skutečně odstraní dříve známý bolus z RAM. Předchozí Face 0.1 četl pouze indexy 0–12 a další pole ignoroval. Zdroj tedy zachovává aditivní kompatibilitu staršího příjemce, zatímco novější příjemce může se starším widgetem ukázat `bolus --`. Podmínkou čtení soukromé komplikace stále zůstává odpovídající podpis.

<a id="text"></a>
## Text bolusu a jeho čerstvost

**CALC-GARMIN-FACE-BOLUS-TEXT** má dvě odlišné časové otázky: kdy proběhla poslední serverem známá dávka a jak stará je poslední odpověď. `fmtBolus` nejprve posoudí stáří odpovědi přes `iobAge(now)` a `level`.

| Podmínka v pořadí zdroje | Výsledek |
|---|---|
| Fetched chybí nebo je odpověď starší než 60 minut. | `bolus ?`, i kdyby bolusAt byl známý. |
| Odpověď je použitelná, bolusAt chybí. | `bolus --` |
| Známá dávka, celé minuty stáří méně než 1. | `bolus ted` |
| Od 1 do méně než 60 minut. | `bolus N min` |
| Od 60 do méně než 1440 minut. | `bolus H h MM`, minuty se dvěma číslicemi. |
| Od 1440 minut. | `bolus D d` |

Přesně 60 minut stará odpověď je ještě v prostředním stupni použitelnosti. Neznamená to, že bolus musí být mladší než hodinu: dva dny starý serverem známý bolus může mít čerstvě stažený podklad. V plné i úsporné ploše má bolus při čerstvé odpovědi šedou barvu, při starší varovnou. Čerstvost CGM, IOB a serverové znalosti bolusu jsou odlišné.

Odvozené příklady při čerstvé odpovědi: dávka před 135 minutami → `bolus 2 h 15`; přesně před 24 hodinami → `bolus 1 d`. Parser nemá zákaz budoucího bolusAt a formátovač záporný rozdíl zvlášť neořezává; i ten se dostane do větve `ted`. Tyto příklady a tato mez jsou rozbor zdroje, nikoli zde vykonané Monkey C testy.

<a id="aod"></a>
## Větší úsporná plocha a společný textový řádek

**CALC-GARMIN-FACE-AOD-LAYOUT** platí při `_sleep && requiresBurnInProtection`. Ostatní displeje dál používají plnou větev. Obsah se podle minuty posouvá o −3/0/+3 px v obou osách. Čas je kolem 17 % výšky, velká glykémie 38 %, tenký graf začíná 53 % a má výšku 16 %, řádek IOB/bolusu 77 %, stáří 87 %; posun se k těmto svislým pozicím přičítá.

Úsporná větev nyní obsahuje **IOB i bolus**. Dál vynechává deltu, datum a tři horní volitelná pole. Tenký graf nemá cílovou výplň, mřížku, šrafy ani poslední zvýrazněný bod. Velká glykémie v AOD nemá dodatečný cyklus zmenšování fontu plné varianty. Zdrojové rozložení samo neprokazuje čitelnost, spotřebu ani splnění platformního rozpočtu Always-On na všech modelech.

Obě plochy používají `_drawIobRow`: změří součet částí a vybere první font z TINY/XTINY, který nepřesáhne požadovanou šířku. Pokud se nevejde ani poslední, stále jej použije; text nezkrátí, nezalamuje ani neomezuje na maxW. Souřadnice proto nejsou obecnou zárukou, že se libovolný dlouhý řádek vejde do displeje. Nativní šířky fontů nebyly nově měřené.

<a id="dukazy"></a>
## Druh důkazu

Vlastní bolusový tok má zachované individuální reference a původní důkazy. Aktuální modelová změna se týká pěti souborů: dvou manifestů, dvou sestavovacích skriptů a jediného řetězce verze v Current. Nová dvojice deklaruje sedm modelů včetně vivoactive6. Všech 31 metod Current a původních 21 podpůrných funkcí/rolí sestavovacích skriptů zůstalo doslova shodných; jde o 52 zachovaných rozsahů a pět změněných kontextových jednotek bez nových ID.

V tomto přezkumu nevznikl nový vykonaný případ aplikace: nepoužil se SDK, překladač, simulátor, zařízení, podpisový klíč ani nové hashování binárek. Projektová evidence 7/7 modelů není starý Python důkaz 7/7 nad zdrojem 1.29.1 a není ani novou instalací. Starší souborové otisky, simulátorová pozorování a majitelova hlášení zůstávají datovanými pracovními důkazy se svým původním rozsahem.

## Návaznost na otevřený widget

[Hlavní widgetový formátovač](garmin-otevreny-widget.md#pravidlo-bolus-widget) používá vlastní pořadí podmínek a texty. Závisí na iobHide, jehož dostupnost vyžaduje přítomné IOB; Face formátovač zde používá fetched. Přenášené pole se tím nemění, ale použitelný bolusový text nemusí být v obou rozhraních stejný. Jde o zdrojovou vazbu bez nového nativního porovnání obrazovek.
