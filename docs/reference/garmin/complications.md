# Reference Garmin: publikování komplikací

[Kontext modulu](../../technika/garmin-complications-g1.md) · [Ciferník](../../uzivatel/garmin-cifernik.md) · [Reference](../README.md)

Osm současných deklarací publikátoru widgetu 1.30.0 má významový výklad. Přidané koncové pole bylo znovu přezkoumané čtením; ostatní funkce jsou lexikálně shodné. Sedm původních Python pojistek bylo dříve provedeno nad zmrazenou 1.29.1 a zde se neopakovalo. Nejde o vykonané Monkey C, doručení nebo nativní odolnost. Sestavení a provoz mají samostatné doklady.

<a id="symbol-fbc185934e29e49c"></a>
## `GlucoBiteComplication`

**ID:** `SYMBOL-fbc185934e29e49c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:43`

```text
module GlucoBiteComplication
```

Publikuje veřejné GB IOB a soukromý rámec GB DATA z úspěšně uložené cache widgetu.

**Vstupy, výstup, stav, účinky a volající:** ID_IOB=0 a ID_DATA=1 zůstaly; frame G1 v 1.30.0 doplňuje pouze čtrnácté koncové pole. Změnila se _data, šest ostatních funkcí má stejné kódové tokeny. publish stále vyžaduje K_FETCHED==předané now a probíhá pouze ze společného background volání; veřejná a soukromá publikace netvoří transakci s potvrzením příjemce. Neprovádí síť, výpočet IOB/bolusu ani nové plánování. Výjimky polyká, absence platformního modulu znamená tichý návrat.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-79778b1501f9a77e"></a>
## `GlucoBiteComplication.publish`

**ID:** `SYMBOL-79778b1501f9a77e` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:62`

```monkeyc
function publish(now as Lang.Number) as Void
```

Po úspěšném uložení nejprve publikuje IOB a poté GB DATA.

**Vstupy, výsledek, účinky a meze:** V jednom try přečte K_FETCHED a vyžaduje Number přesně rovné now; jinak return. Float IOB formátuje na desetinu s čárkou, jiný typ --, a připojí místní čas. Zavolá _send proID 0, odstraní příznak unknown a teprve potom _data(now). Oproti dřívějšímu zdroji je i _data uvnitř společného try: výjimka v předchozí publikaci/mazání nyní zabrání jeho zavolání. Nejde o transakci ani potvrzení doručení obou komplikací. Běžné volání je jen z background po store; při staré cache se nic neposílá.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).

<a id="symbol-5c828f681d4ff0c1"></a>
## `GlucoBiteComplication._data`

**ID:** `SYMBOL-5c828f681d4ff0c1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:94`

```text
function _data(now as Lang.Number) as Void
```

Sestaví G1 a připojí uložený absolutní čas bolusu jako poslední pole.

**Vstupy, výstup, stav, účinky a volající:** Původních 13 polí včetně CSV řady zůstává ve stejném pořadí a se stejným kódováním. Po dokončení grafové trojice přečte K_BOLUS_AT, přidá středník a Number.toString, jinak prázdný řetězec; potom _sendData(t). Čas bolusu se nenásobí 10 a neodvozuje se znovu z iob_measured_ago_s. I při chybějící řadě vzniká koncové oddělené pole. Volá ji publish po časové bráně; vlastní _data časovou bránu nevlastní. Starý Face 0.1 parser četl pouze indexy 0..12, nový 0.2 čte navíc 13. To dokládá aditivní zdrojovou kompatibilitu, nikoli nativní doručení libovolné sestavy nebo podpisu.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-22cd3aa9a375f326"></a>
## `GlucoBiteComplication._x10`

**ID:** `SYMBOL-22cd3aa9a375f326` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:129`

```monkeyc
function _x10(v) as Lang.String
```

Převede podporované číslo na zaokrouhlené textové desetiny.

**Vstupy, výsledek, účinky a meze:** Number nebo Float násobí v aktuálním zdroji literálem 10, pro záporné odečte 0.5 a ostatním přičte 0.5, potom toNumber().toString. Jiný typ vrací prázdný String, nikoli nulu. Jde o škálu stejné zobrazovací jednotky i pro mg/dL, ne o převod×18. Změna z 10.0 na 10 je doložený zdrojový rozdíl kvůli statické pojistce; toto ověření neprokazuje shodu nativního chování při přetečení či nestandardních hodnotách.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).

<a id="symbol-71c54fee1fef6f10"></a>
## `GlucoBiteComplication._str`

**ID:** `SYMBOL-71c54fee1fef6f10` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:137`

```monkeyc
function _str(v) as Lang.String
```

Ponechá pouze skutečný řetězec.

**Vstupy, výsledek, účinky a meze:** Pro Lang.String vrátí vstup beze změny, jinak prázdný String. Používá jednotku a trend v G1, neprovádí escape středníků, překládání ani whitelist podporovaných hodnot. Tento helper má tokenově shodné původní tělo.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).

<a id="symbol-5b3f83111771b165"></a>
## `GlucoBiteComplication.unknown`

**ID:** `SYMBOL-5b3f83111771b165` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:142`

```monkeyc
function unknown() as Void
```

Bez tokenu jednou odešle neznámé IOB a stav odpárování.

**Vstupy, výsledek, účinky a meze:** V try při existujícím cx_unk hned vrací; jinak _send(--), _sendData(G1;X) a uloží příznak 1. Výjimka v prvním či druhém kroku zabrání pozdějším krokům a neuloží potvrzení celku; jde o sekvenci, nikoli atomické doručení. SDK bez podpory může přes helpery projít bez publikace a příznak přesto vznikne. Nevypisuje poslední IOB nebo glykémii za odpárovaná data.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).

<a id="symbol-92d58718cdd0029a"></a>
## `GlucoBiteComplication._send`

**ID:** `SYMBOL-92d58718cdd0029a` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:152`

```monkeyc
function _send(text as Lang.String) as Void
```

Zavolá nativní publikaci veřejné komplikace GB IOB.

**Vstupy, výsledek, účinky a meze:** Pouze při Toybox has Complications volá updateComplication s pevnýmID_IOB a textem v value. Nemá vlastní catch ani potvrzení odběru; volající publish/unknown jej obaluje. Už nevolá univerzální _put. Helper sám nepřidává čas ani neověřuje pozadí.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).

<a id="symbol-011705f7c3afd6ac"></a>
<a id="symbol-987eb077c4c9c0a3"></a>
## `GlucoBiteComplication._sendData`

**ID:** `SYMBOL-987eb077c4c9c0a3` · **Zdroj:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteComplication.mc:159`

```monkeyc
function _sendData(text as Lang.String) as Void
```

Zavolá nativní publikaci soukromé komplikace GB DATA.

**Vstupy, výsledek, účinky a meze:** Pouze při přítomném Complications volá updateComplication s pevnýmID_DATA 1 a dodaným textem. Nahrazuje někdejší obecný _put(id,text); není dovoleno tiše přenést staré ID symbolu na nový název. Nemá vlastní catch, bránu K_FETCHED ani formátovou validaci. Volají _data a unknown ve svých try; deklarace private je v prostředku XML.

**Návaznosti:** [Formát, volající a cache](../../technika/garmin-complications-g1.md) · [Odběratel Face](face.md) · [Původní statické pojistky](../vyvoj/widget-staticke-pojistky.md).
