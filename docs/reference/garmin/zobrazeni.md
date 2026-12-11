# Reference Garminu: stavy a vykreslení

[Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md)

Všech 74 deklarací čtyř primárních souborů: pět modulů/tříd a 69 metod. Každá položka má individuální účel, vstupy, výsledek, účinky, chybové meze a návaznosti. Vyvážený lexer zachoval původní identifikátory, není však compiler AST ani typecheck. Žádný nový Monkey C, zařízení, storage nebo síť nebyly vykonané.

## Soubor `GlucoBiteInfo.mc`

<a id="symbol-bf7dcd0ed91d1c64"></a>
### `GlucoBiteInfo`

**ID:** `SYMBOL-bf7dcd0ed91d1c64` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:61`

```text
module GlucoBiteInfo
```

Převádí uložený current a párovací stopy do čitelného stavu pro náhled a plný widget.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Glance anotovaný modul nevypočítává účinek inzulinu ani nevytváří nové měření. Čte pojmenované Storage klíče, vyhodnocuje stáří a formátuje hodnoty. Má i omezené zápisy diagnostických stop náhledu. Odděluje chybějící, zastaralý a skrytý údaj, dobu od přijetí odpovědi a stáří poslední dávky. Konstanty 900/3600 s jsou projektová pravidla displeje, nikoli klinické potvrzení správnosti.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-268e1e29d909f175"></a>
### `GlucoBiteInfo.snapshot`

**ID:** `SYMBOL-268e1e29d909f175` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:132`

```text
function snapshot(now as Lang.Number) as Lang.Dictionary
```

Sestaví stavovou mapu glykémie, IOB a jejich odlišných časů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup now jsou epochové sekundy. Výchozí mapa má never, mmol/L, unknown trend, null číselné údaje, fresh false a hide true; err z lastError. Uložená String jednotka může být i prázdná. Následuje pořadí: chybějící neprázdný String JWT→notoken, přesné needs_pairing==true→pairing, chybějící číselný fetched→never, stav nodata nebo chybějící numerická glykémie→nodata. Tyto časné návraty nepřidají ani samostatně dostupné IOB. V ok větvi sinceFetch=max(0,now-fetched), CGM age=measuredAgo+sinceFetch, fresh age<=900, hide age>3600. Bez measuredAgo je age null, fresh false a skrytí až sinceFetch>3600. Server stale číselně 1 smí pouze odebrat fresh. Numerické IOB má iobAge=sinceFetch, vlastní stejné hranice a doseAge=doseAgo+sinceFetch, je-li doseAgo číselné. Neověřuje serverovou úplnost dávky ani znovu všechny rozsahy uložených čísel; Current má vlastní vstupní sanitizaci. Nezapisuje storage.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-9edc568985cc3e4d"></a>
### `GlucoBiteInfo.iobLine`

**ID:** `SYMBOL-9edc568985cc3e4d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:275`

```text
function iobLine(snap as Lang.Dictionary, withAge as Lang.Boolean)
            as Lang.Array
```

Převede stav IOB na text a úroveň zobrazení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z mapy přijímá Float/Number/Double iob. Chybějící číslo dává [IOB --,1]. Při iobHide null nebo true dává úroveň 3: s withAge text IOB neaktualni a krátké stáří, jinak IOB ?. Viditelné číslo formátuje na jednu desetinu s j; iobFresh přesně true dává úroveň 0, jinak úroveň 2 a volitelně připojené stáří. Chybějící údaj není nula. Neodvozuje stáří od poslední dávky a neprovádí vlastní přepočet IOB.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-9ac9eea78473052e"></a>
### `GlucoBiteInfo.iobIsConfirmedZero`

**ID:** `SYMBOL-9ac9eea78473052e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:327`

```text
function iobIsConfirmedZero(snap as Lang.Dictionary) as Lang.Boolean
```

Rozhodne, zda krátký náhled může vynechat čerstvé IOB jako zobrazovanou nulu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje numerickou iob, iobHide nenull a nerovné true a iobFresh přesně true. Potom testuje value<0.05; rovnost 0.05 neprojde. Není to přesné value==0 ani absolutní hodnota. Samotný helper nepřidává dolní mez, takže i záporné číslo splní poslední porovnání; tato zdrojová mez není tvrzení, že takový údaj server skutečně poslal. Neznámý, skrytý a zastaralý údaj false. Jde o kompaktnost náhledu, nikoli důkaz nepřítomnosti inzulinu v těle.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-2f166c3a1f0ba313"></a>
### `GlucoBiteInfo.lastFetch`

**ID:** `SYMBOL-2f166c3a1f0ba313` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:351`

```text
function lastFetch() as Lang.Number or Null
```

Vrátí uložený čas přijetí posledního current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů čte K_FETCHED přes _int, tedy Number nebo Float.toNumber a null při chybě. Nejde o čas CGM měření ani o důkaz, že je celá cache transakčně kompletní. Čas používá freshness i glance síťový rozestup.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-afd69dbd0b1aade6"></a>
### `GlucoBiteInfo.noteGlanceDrawn`

**ID:** `SYMBOL-afd69dbd0b1aade6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:384`

```text
function noteGlanceDrawn(now as Lang.Number, ok as Lang.Boolean) as Void
```

Omezí zápisy diagnostiky úspěšnosti kreslení náhledu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává epochové sekundy now a bool ok. Flag je 1/0; zapisuje při změně flagu, chybějícím čase, záporném odstupu nebo odstupu>=300 s. Stejný flag před hranicí nezapíše. Dva zápisy času a flagu jsou v jednom catch, bez readbacku a transakce. Ok znamená, že _draw nevyhodilo, nikoli čerstvou glykémii, kompletní viditelnost nebo síťový úspěch. Úspěch náhradního textu po výjimce zůstává ok=false.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-216ae6e2fe302b47"></a>
### `GlucoBiteInfo.noteGlanceFetchTry`

**ID:** `SYMBOL-216ae6e2fe302b47` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:414`

```text
function noteGlanceFetchTry(now as Lang.Number) as Void
```

Zapíše pokus sítě náhledu ještě před odpovědí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Předané now uloží do K_GFETCH_AT a response code nastaví na 0 v jednom catch. Nula zde znamená stopu pokusu, ne HTTP úspěch. Chyba prvního zápisu může druhý přeskočit, funkce nepředává potvrzení persistence. Tato stopa je podkladem 120s brány dalších pokusů.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-ef70206d48895a5f"></a>
### `GlucoBiteInfo.noteGlanceFetchResult`

**ID:** `SYMBOL-ef70206d48895a5f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:422`

```text
function noteGlanceFetchResult(code as Lang.Number) as Void
```

Pokusí se uložit výsledek síťového requestu náhledu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Předaný Number code ukládá v catch do K_GFETCH_RC. Synchronní send chyba používá lokální -1, callback může předat skutečný HTTP nebo platformní kód. Nezapisuje nový čas pokusu a neověřuje obsah nebo úspěšné uložení current. Chybu storage nepřenáší.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-23c17b353dd17f88"></a>
### `GlucoBiteInfo.lastGlanceFetch`

**ID:** `SYMBOL-23c17b353dd17f88` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:429`

```text
function lastGlanceFetch() as Lang.Number or Null
```

Vrátí čas posledního zaznamenaného síťového pokusu náhledu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte K_GFETCH_AT přes _int. Čas je pokus, nikoli úspěšná odpověď; null může být absence i selhání čtení. Používá GlanceNet.shouldFetch pro ochranný rozestup.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-f5fd204bf6ec0538"></a>
### `GlucoBiteInfo._errCurrent`

**ID:** `SYMBOL-f5fd204bf6ec0538` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:452`

```text
function _errCurrent() as Lang.Boolean
```

Porovná čas chyby current s posledním úspěchem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje číselný kód chyby a její čas, jinak false. Bez fetched vrací true; s ním pouze errAt>fetched. Stejná časová sekunda se za novější chybu nepovažuje. Neprovádí zjištění skutečného serverového stavu a nemá vlastní TTL stáří chyby. Čtečky mohou chybějící/nesprávný typ nebo storage chybu sloučit na null.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-9dde9b27ef3ecde7"></a>
### `GlucoBiteInfo.lastError`

**ID:** `SYMBOL-9dde9b27ef3ecde7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:467`

```text
function lastError() as Lang.Number or Null
```

Vrátí chybový kód pouze tehdy, když ještě nebyl překonaný novějším úspěchem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve _errCurrent, pak znovu přečte K_ERR přes _int. Neopakuje request, nemaže stopu a kód sám neinterpretuje jako klinickou chybu. Jednotlivé reads nejsou společný snapshot transakce.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-8f7246d7a2ce706d"></a>
### `GlucoBiteInfo.lowThreshold`

**ID:** `SYMBOL-8f7246d7a2ce706d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:478`

```text
function lowThreshold(unit as Lang.String) as Lang.Float
```

Vybere dolní mez pro barvení glykémie.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vrátí numerické uložené K_LOW, jinak 70.0 při přesném mg/dL, pro jiné jednotky 3.9. Zde nekonvertuje jednotky, neověřuje pořadí mezí ani osobní klinickou vhodnost. Jde o zobrazovací fallback použité hodnoty ze serveru, nikoli doporučení cíle.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c400da5ff9a552c6"></a>
### `GlucoBiteInfo.highThreshold`

**ID:** `SYMBOL-c400da5ff9a552c6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:484`

```text
function highThreshold(unit as Lang.String) as Lang.Float
```

Vybere horní mez pro barvení glykémie.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vrátí numerické K_HIGH, jinak 180.0 při přesném mg/dL, ostatní 10.0. Neprovádí převod nebo ověření souladu s dolní mezí. Stejné meze může používat grafové pásmo, ne telefonní doručení alarmu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c32f55555ab3f603"></a>
### `GlucoBiteInfo._isMgdl`

**ID:** `SYMBOL-c32f55555ab3f603` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:490`

```text
function _isMgdl(unit as Lang.String or Null) as Lang.Boolean
```

Rozpozná přesně podporovaný řetězec jednotky mg/dL.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nullable String vyžaduje nenull a equals mg/dL s přesným zápisem. Jiný zápis, prázdný text nebo null jsou false. Není to převodník jednotek nebo tolerantní parser.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-811649b7711c989c"></a>
### `GlucoBiteInfo.fmtGlucose`

**ID:** `SYMBOL-811649b7711c989c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:498`

```text
function fmtGlucose(value as Lang.Float or Null, unit as Lang.String or Null)
            as Lang.String
```

Formátuje glykémii podle předané jednotky bez jejího přepočtu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null hodnota vrací --. Pro přesné mg/dL použije Float.toNumber().toString(), tedy převod směrem k nule podle Garmin API, nikoli běžné zaokrouhlení na nejbližší celé číslo. Pro ostatní jednotky fmt1. Očekává již správnou jednotku od serveru; číslo nenásobí ani nedělí převodovým faktorem.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c6b2d180112eef06"></a>
### `GlucoBiteInfo.fmt1`

**ID:** `SYMBOL-c6b2d180112eef06` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:508`

```text
function fmt1(value as Lang.Float) as Lang.String
```

Vytvoří jedno desetinné místo s českou čárkou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Float formátuje %.1f. Najde-li tečku a platné substringy před a za ní, spojí je čárkou; jinak vrátí původní formátovaný text. Není to parser nebo změna interní přesnosti výpočtu, pouze String pro displej. Není zde vlastní catch chyb formátovacího API.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-a8c1c6b53bcaca1b"></a>
### `GlucoBiteInfo.fmtAgoShort`

**ID:** `SYMBOL-a8c1c6b53bcaca1b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:523`

```text
function fmtAgoShort(seconds as Lang.Number or Null) as Lang.String
```

Zkrátí interval sekund na text pro malý displej.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null vrací ?, méně než 60 s včetně záporných hodnot ted, pod 3600 s celočíselné minuty, poté celé hodiny při h<48 a jinak celé dny. Rovnost 60 přejde na minuty, 3600 na hodiny a 48 h na dny. Nevaliduje budoucí čas ani nevytváří kalendářní datum; není to stejný formatter ciferníku.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-2e8dd64906a3693f"></a>
### `GlucoBiteInfo.pairStatus`

**ID:** `SYMBOL-2e8dd64906a3693f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:561`

```text
function pairStatus() as Lang.Dictionary
```

Sestaví zobrazovací mapu párování a viditelné zprávy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte now, Number busy timestamp a kind z Pairing. Busy musí mít age<120 s, ale POLL a UNPAIR jsou quiet a v mapě busy potlačené. Text zprávy bez Number msgAt se nezobrazí; skryje se při age>1800 s, přesná hranice zůstává viditelná a budoucí stopa není odmítnutá. Mapa obsahuje hint/at/msg/busy/pairing/pending/pendHint. Hodnota pairing používá širší isPairing, není totožná s animací busy. Tato metoda je čtenář viditelnosti, odlišný od write-throttle _setMsg.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-1e4a29b870983e53"></a>
### `GlucoBiteInfo.pendingHint`

**ID:** `SYMBOL-1e4a29b870983e53` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:605`

```text
function pendingHint() as Lang.String or Null
```

Vrátí nápovědu účtu pouze při místně použitelném čekajícím tokenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdříve hasPendingToken, při false null. Jinak _str pending hintu z Pairing, který zde vyžaduje neprázdný String. Není kryptografické ověření účtu a nic neaktivuje. Platnost závisí na pending 24h pravidlu a místních hodinách.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-52ba133a3e0bb11a"></a>
### `GlucoBiteInfo._int`

**ID:** `SYMBOL-52ba133a3e0bb11a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:622`

```text
function _int(key as Lang.String) as Lang.Number or Null
```

Přečte číselný klíč storage jako Number.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue má catch na null; Number vrátí přímo, Float převede toNumber, ostatní včetně Double nebo textu vrátí null. Liší se od Pairing._num, který Float nepřijímá. Nepotvrzuje, že číslo má správný časový nebo stavový význam.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-cb27ce3310023a85"></a>
### `GlucoBiteInfo._float`

**ID:** `SYMBOL-cb27ce3310023a85` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:630`

```text
function _float(key as Lang.String) as Lang.Float or Null
```

Přečte číselný klíč storage jako Float.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Chybu čtení převede na null, jinak deleguje _toFloat. Přijímání číselných tříd neznamená sanitizaci rozsahu, znaménka nebo klinické hodnoty. Storage nemění.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-6d8fb9b7a8387232"></a>
### `GlucoBiteInfo._str`

**ID:** `SYMBOL-6d8fb9b7a8387232` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:636`

```text
function _str(key as Lang.String) as Lang.String or Null
```

Přečte libovolný String daného klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Chybu storage a jiné typy převádí na null, String vrací včetně prázdného. Neprovádí trim ani kontrolu jednotky/trendu; právě tím se liší od Pairing._str odmítajícího prázdný String.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-d50f471d145ac02d"></a>
### `GlucoBiteInfo._toFloat`

**ID:** `SYMBOL-d50f471d145ac02d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteInfo.mc:644`

```text
function _toFloat(v) as Lang.Float or Null
```

Převede podporované numerické třídy na Float.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Float vrací, Number a Double převádí toFloat, jiné typy null. Neparsuje text, nepřijímá zde samostatnou Long větev a neověřuje konečnost, nezápornost či fyziologický rozsah. Používají snapshot a IOB formattery.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

## Soubor `GlucoBiteGlanceView.mc`

<a id="symbol-8fcf2d405a7853f7"></a>
### `GlucoBiteGlanceView`

**ID:** `SYMBOL-8fcf2d405a7853f7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:172`

```text
class GlucoBiteGlanceView extends WatchUi.GlanceView
```

Vykresluje omezený náhled widgetu a po pokusu kreslení spouští podmíněné stažení current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dědí WatchUi.GlanceView a má jednu referenci GlanceNet. Je to jiný kontext než plný 19stránkový widget; rozměry dc patří prostoru náhledu. Síťový klient má ENABLED=true, ale brány a platformní spojení mohou request znemožnit. Nepáruje nový kód ani nepotvrzuje účet. Není zde důkaz skutečného běhu či pixelové správnosti na každém modelu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-a7ff9a11d5014ff8"></a>
### `GlucoBiteGlanceView.initialize`

**ID:** `SYMBOL-a7ff9a11d5014ff8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:182`

```text
function initialize()
```

Inicializuje základní GlanceView a prázdnou síťovou referenci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů volá rodičovský initialize a nastaví _net=null. Nevytváří síť nebo current a nečistí uloženou cache. Objekt klienta vznikne až při onUpdate.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-ae58a3ebcf10aaec"></a>
### `GlucoBiteGlanceView.onLayout`

**ID:** `SYMBOL-ae58a3ebcf10aaec` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:187`

```text
function onLayout(dc as Graphics.Dc) as Void
```

Ponechává rozložení krátkého náhledu plně programové.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijme dc a má prázdné tělo; nenahrává resource layout a nevykoná draw nebo request. Skutečná geometrie vzniká v onUpdate/_draw z právě dostupných rozměrů.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-baa372b60d5f5344"></a>
### `GlucoBiteGlanceView.onUpdate`

**ID:** `SYMBOL-baa372b60d5f5344` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:203`

```text
function onUpdate(dc as Graphics.Dc) as Void
```

Oddělí posouzení requestu, vykreslení a následné asynchronní odeslání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte now mimo vnitřní catch. V chráněné části vytvoří _net a vyhodnotí shouldFetch, chyba znamená fetching=false. Pokusí se _draw; ok=true značí pouze návrat bez výjimky. Při chybě zkusí _drawFallback, ale ok zůstává false. Pak zkusí noteGlanceDrawn a teprve nakonec při fetching net.send(now). Na první kresbě proto může být nacitam ještě před skutečným předáním requestu; send výsledek se nepoužije pro ok. Samostatné catch nečiní z celého onUpdate transakci.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-3c5a701aa702ee6c"></a>
### `GlucoBiteGlanceView._drawFallback`

**ID:** `SYMBOL-3c5a701aa702ee6c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:287`

```text
function _drawFallback(dc as Graphics.Dc) as Void
```

Zkusí nahradit selhaný náhled stručnou výzvou k otevření widgetu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve v catch nastaví pozadí a clear. Potom mimo tento catch kreslí oranžový text ! otevri widget s XTINY na levý okraj a svislý střed. Volající onUpdate zachytí i tuto další chybu. Náhradní text není potvrzení čerstvé hodnoty nebo úspěšného párování.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c3e7b4f08df1a061"></a>
### `GlucoBiteGlanceView._draw`

**ID:** `SYMBOL-c3e7b4f08df1a061` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:302–609`.

```text
function _draw(dc as Graphics.Dc, fetching as Lang.Boolean) as Void
```

**Účel:** Rozmístí glykémii, trend, IOB a stavový řádek krátkého náhledu podle skutečných rozměrů karty a vymezených okrajů.

**Vstupy:** dc poskytuje šířku/výšku karty v pixelech a měření písma. fetching říká, zda nadřazený onUpdate plánuje síťový pokus. Metoda čte DeviceSettings.screenShape/partNumber, nový Info.snapshot a jeho stav, hodnoty, jednotku, čerstvost a stáří; metoda jejich matematický výpočet nemění.

**Výsledek:** Void a kresba. V notoken/pairing přejde rovnou do _drawPairing. Číselnou glykémii kreslí jen pro state=ok a !hide, šipku navíc jen fresh. Řetězce IOB --, IOB ? a zastaralá číselná hodnota zůstávají rozlišitelné podle Info.iobLine.

**Postup:** pad=max(3,toNumber(0.05*w)). padR je pro přesně ROUND toNumber(w*0.18), pokud w>=200, jinak toNumber(w*0.16); pro jiné tvary zůstává pad. padE je běžně padR, ale partNumber obsahující B4586 nebo B4587 nastaví toNumber(0.4*w). Pro h>=140 je inset=h/12, jinak 0; title vyžaduje h-2*inset>=3*lineH+8, bottomY=h-inset-lineH a mainH má minimum 8. Glykémie/šipka mají přednost. Nejde-li o confirmedZero, vyzkouší celé IOB a pak text bez první přípony ' j' v téže pravé ploše avail=(w-padE)-(pad+needW+6), s fitFont a následným skutečným měřením šířky. Pokud ani krátké IOB není vpravo, zkusí je vlevo dole místo jednotky nebo nacitam; při součtu šířek IOB+6+pravýtext>rowW použije jen štítek IOB. Nakonec rowEnds zachová pravý text stáří a může ještě zkrátit či odstranit levý text.

**Vedlejší účinky:** Čte snapshot a kreslí do dc. Neodesílá request, nemění token, nepočítá novou dávku/IOB a nezapisuje vlastní frontu. fetching mění jen levý statusový text, který má případné dolní IOB ještě vyšší prioritu nahradit.

**Chyby a meze:** Tvarové okraje nejsou důkaz vejití všech modelů. Samotný fitFont vrací nouzové nejmenší písmo i při nevejití; kód proto dodatečně měří IOB. RowEnds/fitText může při extrémně malé ploše potlačit i štítek IOB, takže komentář o nikdy nezmizelém IOB není bezpodmínečná záruka. Casty, DeviceSettings a grafické volání mohou vyhodit; nadřazený onUpdate pak zkouší fallback. ConfirmedZero je čerstvá neskrytá numerická hodnota<0.05 j, nikoli test přesné nuly nebo absolutní hodnoty.

**Volající a návaznosti:** Volá ji GlucoBiteGlanceView.onUpdate před vlastním síťovým send. Používá Info.snapshot/iobLine/iobIsConfirmedZero, Draw měření/text/šipku a _drawPairing. Přesný Instinct padE je použit pro běžný obsah; párovací helper dostává pouze padR.

**Čas a souběh:** Pro tento snímek bere nový Time.now. Čerstvost CGM, přijatého IOB a stáří bolusu zůstávají různými údaji. Kreslení není potvrzení aktuálního HTTP výsledku, úspěšného pozadí ani pixelového průchodu konkrétních hodinek.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Current cache](../../technika/garmin-current-cache.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-3e0c2c7fbb14fdc3"></a>
### `GlucoBiteGlanceView._drawPairing`

**ID:** `SYMBOL-3e0c2c7fbb14fdc3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:617–663`.

```text
function _drawPairing(dc as Graphics.Dc, w as Lang.Number, pad as Lang.Number,
padR as Lang.Number,
midY as Lang.Number, bottomY as Lang.Number,
smallFont as Graphics.FontType,
state as Lang.String) as Void
```

**Účel:** V nespojeném nebo obnovovaném párovacím stavu náhledu zobrazí konkrétní pokyn k otevření plného widgetu.

**Vstupy:** dc a w jsou kontext a šířka karty; pad je levý okraj, nový padR pravý odstup v pixelech; midY/bottomY jsou svislé souřadnice a smallFont písmo. state je String od nadřazeného _draw. Busy/pending zkouší získat přes Info.pairStatus v catch.

**Výsledek:** Void a pokyn: pending má přednost Potvrd ucet/otevri a potvrd, jinak busy Paruji... bez pravého dolního návodu, pairing Sparovat znovu, výchozí Zadejte kod. Glykémii zde nekreslí.

**Postup:** V catch získá párovací flagy, určí text a barvu, vybere font podle w-pad-padR a výšky 2*(bottomY-midY), vykreslí pokyn a spodní rowEnds se stejnou šířkou. Výslovně dostává padR od _draw; nepoužívá zvláštní Instinct padE.

**Vedlejší účinky:** Jen čte stav a kreslí; nevyžádá kód, nepotvrdí účet, neaktivuje token a neprovádí odpárování. Skutečné akce jsou ve plném widgetu.

**Chyby a meze:** Chyba pairStatus ponechá výchozí false flagy. FitFont s nouzovým XTINY nezaručuje vejití libovolně malé plochy a rowEnds může zkrátit levou stranu. Nepřenášet důkaz z běžného IOB okraje na zvláštní párovací stav či na fyzický Instinct průchod.

**Volající a návaznosti:** Pouze GlucoBiteGlanceView._draw pro state notoken nebo pairing. Párovací datový helper ztišuje běžné POLL/UNPAIR busy; priorita pending vychází z jeho samostatné smlouvy.

**Čas a souběh:** Synchronní kreslení snímku stavu; platnost kódu a čekajícího tokenu počítají jiné helpery. Text sám neprokazuje, že request běží nebo uživatel účet skutečně potvrdil.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Current cache](../../technika/garmin-current-cache.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-fefacc552f5c4d60"></a>
### `GlucoBiteGlanceNet`

**ID:** `SYMBOL-fefacc552f5c4d60` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:719`

```text
class GlucoBiteGlanceNet
```

Spravuje podmíněný asynchronní GET current z náhledu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Třída má ENABLED=true, adresu API `GlucoBitePairing.URL_CURRENT` (od 1.31.0 z vygenerovaného `GlucoBiteServer.mc`, bez vlastní konstanty) a dva 120s rozestupy: od pokusu náhledu a od úspěšného přijetí current. Nese jeden mutovatelný _gen, ne samostatný immutable kontext každého requestu. Neobsahuje vlastní busy flag nebo timeout datového is_sending. Síťové možnosti platformy a úspěch storage nejsou změřené. Veřejná dokumentace uvádí jen API cestu, ne adresu soukromé instalace.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-cc110c1a860092cb"></a>
### `GlucoBiteGlanceNet.initialize`

**ID:** `SYMBOL-cc110c1a860092cb` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:757`

```text
function initialize()
```

Inicializuje dosud nezachycenou generaci síťového klienta.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví _gen=null, nic nestahuje a nemění storage. Generaci přepisuje až send; sdílený objekt je držen hlavní GlanceView.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-7f398fff6c69c453"></a>
### `GlucoBiteGlanceNet.shouldFetch`

**ID:** `SYMBOL-7f398fff6c69c453` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:772`

```text
function shouldFetch(now as Lang.Number) as Lang.Boolean
```

Posoudí časové a stavové brány stažení current z náhledu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup now epochové sekundy. ENABLED musí být true. Blokuje nezáporný odstup <120 s od lastGlanceFetch nebo lastFetch; rovnost a budoucí stopa těmito dvěma branami neblokují. Vyžaduje neprázdný String JWT, needs_pairing nesmí být přesně true, is_sending nesmí být přesně true a Pairing.isBusy musí být false. Čtení storage/Pairing mají catch s tolerantními fallbacky; is_sending zde nemá časové omezení podle last_send_attempt. Neposílá request, nezapisuje nový čas a neověřuje podpis tokenu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-43b2f62269a6062d"></a>
### `GlucoBiteGlanceNet.send`

**ID:** `SYMBOL-43b2f62269a6062d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:832–869`.

```text
function send(now as Lang.Number) as Lang.Boolean
```

**Účel:** Po dokončení kreslení náhledu předá GET current na endpoint sdílený s ostatními widgetovými cestami.

**Vstupy:** now je epochový čas hodinek v sekundách, dodaný onUpdate. Token znovu načte z Application.Storage a vyžaduje neprázdný String. URL_CURRENT je generovaná konstanta modulu Pairing; send sám nečte konfiguraci serveru.

**Výsledek:** Boolean true při bezvýjimečném předání platformnímu API; false bez tokenu nebo při synchronní výjimce request bloku. Není potvrzením doručení či uložení current.

**Postup:** Zkusí přečíst token, bez něj končí. Před request try zachytí Current.generation do _gen a zapíše stopu pokusu; best effort zvýší UI radio čítač. Předá GET na Pairing.URL_CURRENT s null tělem, Bearer, JSON a onResponse. Při synchronní výjimce zaznamená lokální -1 a vrátí false.

**Vedlejší účinky:** Mutuje _gen a může zapsat stopu pokusu/radio čítač; předá request platformě. Samotná data pak až callback zkusí uložit přes společný Current.store.

**Chyby a meze:** Send neopakuje všechny brány shouldFetch ani nezakládá nový busy zámek. Příprava generace a pokusu není pod request catch. Lokální -1 značí synchronní neodeslání;0 ve stopě není úspěšná HTTP odpověď. Ani generovaný endpoint neprokazuje funkční spojení.

**Volající a návaznosti:** GlucoBiteGlanceView.onUpdate po vykreslení a stopě výsledku; předtím používá shouldFetch. Odpověď pokračuje přes GlanceNet.onResponse do stejných cg_* klíčů jako background a foreground Fetcher.

**Čas a souběh:** Brzdy 120 s a sdílené flagy vyhodnocuje shouldFetch dříve; mezi jeho kontrolou a send není atomická transakce. _gen je jedno mutovatelné pole instance. Čas pokusu se nesmí vydávat za čas přijetí nebo nové CGM měření.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Current cache](../../technika/garmin-current-cache.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-2445a947bb69f517"></a>
### `GlucoBiteGlanceNet.onResponse`

**ID:** `SYMBOL-2445a947bb69f517` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteGlanceView.mc:874`

```text
function onResponse(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Předá odpověď do generačně chráněné current cache a požádá o překreslení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve mimo vlastní catch testuje Current.genOk(_gen), nevyhovující generaci vrátí bez výsledkové stopy a překreslení. Potom odděleně zkusí noteGlanceFetchResult, Current.store s aktuálním časem a WatchUi.requestUpdate. Výjimky těchto tří částí se pohltí; samotný raw kód proto nedokládá úspěch storage. _gen je pole sdíleného objektu přepsané při send, nikoli předaný request context; nelze z něj slibovat obecnou ochranu libovolného překryvu requestů. Zde nebyl skutečný souběh vykonán.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

## Soubor `GlucoBiteDraw.mc`

<a id="symbol-154e041961b03a1b"></a>
### `GlucoBiteDraw`

**ID:** `SYMBOL-154e041961b03a1b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:47`

```text
module GlucoBiteDraw
```

Sdílí barvy a malé vykreslovací operace mezi náhledem a otevřeným widgetem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Glance anotovaný modul měří fonty, kreslí trendovou šipku, prioritní řádek a velké číslo s vlastní desetinnou čárkou. Nemá storage nebo síť; mění stav předaného dc. Barvy jsou zobrazovací konvence a nepředstavují telefonní alarm nebo klinický závěr.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-68b182958fd51ca1"></a>
### `GlucoBiteDraw.levelColor`

**ID:** `SYMBOL-68b182958fd51ca1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:76`

```text
function levelColor(level as Lang.Number) as Lang.Number
```

Přiřadí úrovni textové informace předvolenou barvu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number 1→C_DIM, 2→C_HIGH, 3→C_LOW, ostatní→C_TEXT. Používá výsledek iobLine a další texty. Nezkoumá glykémii nebo stáří; nesprávná úroveň se automaticky nepovažuje za chybu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-f36132456f991519"></a>
### `GlucoBiteDraw.pickFont`

**ID:** `SYMBOL-f36132456f991519` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:87`

```text
function pickFont(dc as Graphics.Dc, maxH as Lang.Number,
                      fonts as Lang.Array) as Graphics.FontType
```

Vybere první nabízený font, jehož výška se vejde.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává dc, maxH a uspořádané pole fontů. Zkouší getFontHeight<=maxH a vrátí první vyhovující; pokud nevyhoví žádný, poslední. Neověřuje šířku ani neprázdnost pole a fallback nemusí splnit limit. Grafická chyba se zde nepohlcuje.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-a45d7aae2b52dcca"></a>
### `GlucoBiteDraw.bigNumberFont`

**ID:** `SYMBOL-a45d7aae2b52dcca` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:101`

```text
function bigNumberFont(dc as Graphics.Dc, maxH as Lang.Number) as Graphics.FontType
```

Pro velké číslo nabídne prioritní řadu číslicových a textových fontů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Deleguje pickFont s NUMBER_HOT/MEDIUM/MILD a poté LARGE/MEDIUM/SMALL/TINY/XTINY. Rozhoduje výška maxH; šířka konkrétního čísla se měří jiným helperem a nemusí se na každém dc vejít. Nic neformátuje ani nepřepočítává.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-9ea3e69d99601f5f"></a>
### `GlucoBiteDraw.fitFont`

**ID:** `SYMBOL-9ea3e69d99601f5f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:120`

```text
function fitFont(dc as Graphics.Dc, text as Lang.String,
                     maxW as Lang.Number, maxH as Lang.Number) as Graphics.FontType
```

Vybere textový font podle výšky i skutečné šířky textu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Prochází LARGE až XTINY a vrátí první s výškou<=maxH a šířkou<=maxW. Pokud žádný nevyhoví, přesto XTINY. Nezkracuje text a fallback není záruka vejití; Glance IOB proto následně znovu kontroluje naměřenou šířku.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-019f7f6c49970bdf"></a>
### `GlucoBiteDraw.glucoseColor`

**ID:** `SYMBOL-019f7f6c49970bdf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:144`

```text
function glucoseColor(value as Lang.Float or Null,
                          low as Lang.Float, high as Lang.Float,
                          fresh as Lang.Boolean) as Lang.Number
```

Rozhodne barvu hodnoty podle dostupnosti, čerstvosti a mezí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null→C_MUTED; nečerstvé→C_STALE ještě před porovnáním mezí. Čerstvé value<low→C_LOW, value>high→C_HIGH, včetně přesných mezí→C_IN. Není zde validace pořadí nebo jednotek mezí. Barva neznamená doručení alarmu a stáří bere hotové od volajícího.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-004c14aa4f8480ba"></a>
### `GlucoBiteDraw.trendArrow`

**ID:** `SYMBOL-004c14aa4f8480ba` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:161`

```text
function trendArrow(dc as Graphics.Dc, cx as Lang.Number, cy as Lang.Number,
                        r as Lang.Number, color as Lang.Number,
                        trend as Lang.String or Null) as Void
```

Nakreslí polygon trendu nebo otazník pro výslovně neznámý trend.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro null/unknown vykreslí ? z fit výškového písma. Jinak sedmibodový tvar otáčí koeficienty pro rising_fast/rising/falling/falling_fast a po přepočtu do pixelů fillPolygon. Výchozí c=1,s=0 znamená vodorovně vpravo i pro jiný nerozpoznaný řetězec, nejen stabilní trend. Neodvozuje rychlost změny z bodů; viditelnost šipky řídí caller. Nemá vlastní catch grafických výjimek.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-bad93dde13cd13df"></a>
### `GlucoBiteDraw.fitText`

**ID:** `SYMBOL-bad93dde13cd13df` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:224`

```text
function fitText(dc as Graphics.Dc, text as Lang.String,
                     font as Graphics.FontType, maxW as Lang.Number) as Lang.String
```

Zkrátí levý text do zadané pixelové šířky s jednou tečkou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** MaxW<=0 vrací prázdný text, již vyhovující vrací beze změny. Jinak ubírá od konce po znaku a měří prefix+tečka; vrátí první vyhovující nebo prázdno při neplatném substringu/nevejití. Nemění font, nedává tři tečky a nerespektuje hranice slov. Měření závisí na konkrétním dc/fontu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-fcc2ae84b7d2dea1"></a>
### `GlucoBiteDraw.rowEnds`

**ID:** `SYMBOL-fcc2ae84b7d2dea1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:245`

```text
function rowEnds(dc as Graphics.Dc, x as Lang.Number, w as Lang.Number,
                     y as Lang.Number, font as Graphics.FontType,
                     left as Lang.String, right as Lang.String,
                     leftColor as Lang.Number, rightColor as Lang.Number) as Void
```

Upřednostní pravou hodnotu před levým popisem v jednom řádku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Změří oba texty; při součtu šířek+6>w zkrátí pouze levý pomocí fitText. Neprázdný levý kreslí vlevo, pravý vždy vpravo na x+w. Pravý text nezkracuje ani nezalamuje; pokud sám přesáhne šířku, není zde obecná záruka bez překryvu nebo ořezu. Funkce mění barvu dc a nic nevrací.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-0159e3402b2101d9"></a>
### `GlucoBiteDraw._commaParts`

**ID:** `SYMBOL-0159e3402b2101d9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:282`

```text
function _commaParts(text as Lang.String) as Lang.Array
```

Rozdělí text na části před a za první desetinnou čárkou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez čárky nebo při null substringu vrátí jednoprvkové pole původního textu. Jinak dva Stringy, i prázdné. Nevaliduje, že jde o číslo, a tečka dělení nespouští. Stejný helper používá měření i kreslení velkého čísla.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-3ebba1d071c0f132"></a>
### `GlucoBiteDraw._commaWidth`

**ID:** `SYMBOL-3ebba1d071c0f132` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:321`

```text
function _commaWidth(dc as Graphics.Dc, font as Graphics.FontType) as Lang.Number
```

Spočítá rezervovaný pixelový prostor vlastní čárky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z fontHeight bere toNumber(0.20*height), potom nejméně 3*_commaUnit. Je to geometrie glyphu v aktuálním dc, ne změna desetinné hodnoty. Volající musí stejné měření použít při rozložení i kreslení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-e542ecf8794a7ed5"></a>
### `GlucoBiteDraw._commaUnit`

**ID:** `SYMBOL-e542ecf8794a7ed5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:331`

```text
function _commaUnit(dc as Graphics.Dc, font as Graphics.FontType) as Lang.Number
```

Určí základní tloušťku vlastní čárky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ToNumber(0.055*fontHeight) omezí zdola na 2 pixely. Používá _commaWidth a _drawComma, bez vlastní kontroly dostupnosti fontu nebo vykreslení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c92912b9f3ee8592"></a>
### `GlucoBiteDraw.bigNumberWidth`

**ID:** `SYMBOL-c92912b9f3ee8592` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:338`

```text
function bigNumberWidth(dc as Graphics.Dc, font as Graphics.FontType,
                            text as Lang.String) as Lang.Number
```

Změří velké číslo se stejnou vlastní čárkou, kterou bude kreslit.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez rozdělení čárkou vrátí běžnou šířku textu. Se dvěma částmi sčítá šířku hlavy, vlastní commaWidth a šířku ocasu. Nejde o šířku původního řetězce v nativním fontu a nic nekreslí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-32ba045ff71769c9"></a>
### `GlucoBiteDraw.bigNumber`

**ID:** `SYMBOL-32ba045ff71769c9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:348`

```text
function bigNumber(dc as Graphics.Dc, x as Lang.Number, cy as Lang.Number,
                       font as Graphics.FontType, text as Lang.String,
                       color as Lang.Number) as Void
```

Vykreslí velké číslo a případně nahradí čárku polygonem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví barvu. Bez čárky drawText vlevo/svisle střed. S čárkou kreslí hlavu, _drawComma na x+headWidth a ocas na x+headWidth+commaWidth. Nesnižuje písmo ani neřeší příliš dlouhé číslo; rozložení vlastní caller. Hodnotu z textu neparsuje.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-761bae3333bbfa17"></a>
### `GlucoBiteDraw._drawComma`

**ID:** `SYMBOL-761bae3333bbfa17` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDraw.mc:376`

```text
function _drawComma(dc as Graphics.Dc, x as Lang.Number, cy as Lang.Number,
                        font as Graphics.FontType, color as Lang.Number) as Void
```

Nakreslí desetinnou čárku jako čtyřbodový vyplněný polygon.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Jednotka s z _commaUnit a základna cy+toNumber(0.30*fontHeight) určují body. Kreslí předanou barvou do dc, bez sítě/storage a bez ověření pixelů na zařízení. Řeší dostupnost glyphu, nikoli zaokrouhlení čísla.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

## Soubor `GlucoBiteDrawFg.mc`

<a id="symbol-b10dcccd5a12b0f6"></a>
### `GlucoBiteDrawFg`

**ID:** `SYMBOL-b10dcccd5a12b0f6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:43`

```text
module GlucoBiteDrawFg
```

Dodává plnému widgetu rozložení, texty, značky a malý graf.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Foreground modul sdílí základní Draw, rozpozná a cachuje tvar displeje, počítá odstavce/okraje a kreslí graf z již uložených hodnot. Neprovádí zdravotní výpočet, síť ani storage. Použití skutečných font metrics je zdrojové pravidlo; není zde nová vizuální zkouška všech podporovaných modelů.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-f8509fe056f64237"></a>
### `GlucoBiteDrawFg.textFont`

**ID:** `SYMBOL-f8509fe056f64237` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:45`

```text
function textFont(dc as Graphics.Dc, maxH as Lang.Number) as Graphics.FontType
```

Vybere textové písmo pro maximální výšku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přes Draw.pickFont zkouší LARGE/MEDIUM/SMALL/TINY/XTINY. Řeší jen výšku, ne šířku konkrétní věty; při nevyhovujícím limitu fallback XTINY nemusí vejít. Layout musí prostor řešit zvlášť.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-e331bd0c7a437c31"></a>
### `GlucoBiteDrawFg.basePad`

**ID:** `SYMBOL-e331bd0c7a437c31` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:63`

```text
function basePad(dc as Graphics.Dc) as Lang.Number
```

Spočítá základní vodorovný okraj podle tvaru displeje.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro tvary uznané _isRound bere toNumber(11%šířky), ostatní 6%, nejméně 6 pixelů. Semi-round i semi-octagon patří do první skupiny. Není to úplná ochrana každého řádku u okraje; tomu slouží inset.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-ccbc0ad48609ef9d"></a>
### `GlucoBiteDrawFg.topY`

**ID:** `SYMBOL-ccbc0ad48609ef9d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:106`

```text
function topY(dc as Graphics.Dc) as Lang.Number
```

Určí horní začátek obsahu podle tvaru displeje.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro kulatou skupinu 13%výšky.toNumber, ostatní 4%. Nezapočítává font nebo statusbar mimo předaný dc a nic nekreslí. Vychází z cache tvaru zařízení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-77619afa4e14b6e2"></a>
### `GlucoBiteDrawFg.footerTop`

**ID:** `SYMBOL-77619afa4e14b6e2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:114–124`.

```text
function footerTop(dc as Graphics.Dc, rowH as Lang.Number) as Lang.Number
```

**Účel:** Určí horní souřadnici posledního řádku plného widgetu tak, aby patička používala jiný odstup na vysoké hranaté ploše a na kruhové skupině.

**Vstupy:** dc je kreslicí kontext plného displeje; h jeho výška v pixelech. rowH je výška patičkového řádku v pixelech. _isRound určuje skupinu tvarů podle existujícího helperu; nejde jen o název modelu.

**Výsledek:** Souřadnice y v pixelech: pro !_isRound výraz h-rowH-(h>=400 ? h/32 : 2), jinak toNumber(0.90*h)-rowH. Přesná výška 400 už patří do větve h/32.

**Postup:** Přečte výšku, rozliší skupinu tvaru, pro hranatou větev vybere práh 400 a vrátí příslušný odstup. Kruhová větev zachovává 90% dolní hranici. Není zde tabulka konkrétních hodinek.

**Vedlejší účinky:** Žádné vlastní vykreslení, síť ani zápis; pouze čte dc a vrací číslo. Výsledek použije hlavní onUpdate při umístění patičky a ostatního obsahu.

**Chyby a meze:** Neověřuje kladnou zbývající plochu, výšku fontu nebo kolizi ostatního obsahu. Výraz s dělením zůstává přesně podle Monkey C zdroje; dokumentační ověření neprovádělo nativní vykreslení ani měření pixelů. Helper není určen pro úzký glance kontext.

**Volající a návaznosti:** GlucoBiteWidgetView.onUpdate předává getFontHeight(FONT_XTINY). Na patičku navazují nápovědy akcí plné obrazovky; glance má vlastní rozložení v GlucoBiteGlanceView._draw.

**Čas a souběh:** Synchronní čistý výpočet bez vlastního časového stavu. Změna vychází z rozměrů, takže není obecnou zárukou vzhledu všech modelů či fontů.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Current cache](../../technika/garmin-current-cache.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-b33480fe7416e73b"></a>
### `GlucoBiteDrawFg.checkMark`

**ID:** `SYMBOL-b33480fe7416e73b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:129`

```text
function checkMark(dc as Graphics.Dc, cx as Lang.Number, cy as Lang.Number,
                       r as Lang.Number, color as Lang.Number) as Void
```

Nakreslí značku potvrzení dvěma úsečkami.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává dc/střed/poloměr/barvu; pero 2 při r<6, jinak 3, na konci nastaví 1. Geometrie vede přes cx-r/3,cy+r. Neobnovuje původní šířku pera a při výjimce nemá finally, nejde o potvrzení síťové nebo úložné operace.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-c7a9ac298c01c6d7"></a>
### `GlucoBiteDrawFg.crossMark`

**ID:** `SYMBOL-c7a9ac298c01c6d7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:139`

```text
function crossMark(dc as Graphics.Dc, cx as Lang.Number, cy as Lang.Number,
                       r as Lang.Number, color as Lang.Number) as Void
```

Nakreslí kříž jako vizuální značku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dvě diagonály přes střed s poloměrem r, šířka pera 2 nebo 3 podle r<6, následně 1. Nevrací boolean akce a nemá vlastní catch/finally grafických výjimek.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-0bef3feeca620f70"></a>
### `GlucoBiteDrawFg.warnMark`

**ID:** `SYMBOL-0bef3feeca620f70` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:149`

```text
function warnMark(dc as Graphics.Dc, cx as Lang.Number, cy as Lang.Number,
                      r as Lang.Number, color as Lang.Number) as Void
```

Nakreslí výstražnou značku vykřičníku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví barvu a pero 2, kreslí svislou čáru a malý obdélník tečky, poté pero 1. Značka je UI symbol, není nově vyhodnoceným zdravotním alarmem nebo doručenkou upozornění.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-40e2a0a2feb67b0e"></a>
### `GlucoBiteDrawFg.wrap`

**ID:** `SYMBOL-40e2a0a2feb67b0e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:162`

```text
function wrap(dc as Graphics.Dc, text as Lang.String,
                  font as Graphics.FontType, maxW as Lang.Number) as Lang.Array
```

Zalomí text po mezerách podle naměřené šířky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z _split získá neprázdná slova. Přidává je na aktuální řádek, dokud šířka kandidáta<=maxW; jinak dokončí dosavadní řádek a začne slovem. Samostatné slovo nerozděluje, takže může samo přesáhnout maxW. Nezmenšuje font, původní opakované mezery se ztratí a prázdný text dá prázdné pole.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-8757f4bc7dba6de7"></a>
### `GlucoBiteDrawFg.centeredParagraph`

**ID:** `SYMBOL-8757f4bc7dba6de7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:210`

```text
function centeredParagraph(dc as Graphics.Dc, cx as Lang.Number, y as Lang.Number,
                               text as Lang.String, font as Graphics.FontType,
                               maxW as Lang.Number, color as Lang.Number) as Lang.Number
```

Vykreslí centrovaný odstavec a vrátí souřadnici za ním.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává střed x, počáteční y, text/font/maxW/barvu. Na kulatém dc až třemi průchody zúží box podle wrap počtu řádků a inset; avail má dolní mez 16 a při nezúžení skončí. Pak skutečně zalomí a kreslí řádky po fontHeight, vrací nové y. Nejde o neomezenou konvergenci nebo záruku vejití dlouhého nerozdělitelného slova; catch a clipping vlastní caller/platforma.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-043772b8a368690c"></a>
### `GlucoBiteDrawFg._stripPrefix`

**ID:** `SYMBOL-043772b8a368690c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:250`

```text
function _stripPrefix(text as Lang.String,
                          prefix as Lang.String) as Lang.String
```

Vrátí neprázdný zbytek přesného prefixu nebo prázdný text.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje text delší než prefix, přesný substring shodný s prefixem a dostupný tail. Při nesplnění vrací prázdno, nikoli původní text. Footer jej používá jen pro přesný vyber: prefix; nic neparsuje jako ovládací příkaz.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-d3961b3203be3829"></a>
### `GlucoBiteDrawFg._split`

**ID:** `SYMBOL-d3961b3203be3829` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:263`

```text
function _split(text as Lang.String, sep as Lang.String) as Lang.Array
```

Rozdělí řetězec ručním hledáním oddělovače a vynechá prázdné díly.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Opakuje find/substring, nenull head přidá jen pokud není prázdný, pokračuje tail a na konci neprázdným rest. Chybný substring ukončí smyčku. Aktuální wrap předává mezeru; helper sám nevaliduje neprázdnost libovolného sep. Nejde o obecný robustní parser nebo zachování prázdných polí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-77ebbfdbfaca7b39"></a>
### `GlucoBiteDrawFg.labelValue`

**ID:** `SYMBOL-77ebbfdbfaca7b39` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:281`

```text
function labelValue(dc as Graphics.Dc, x as Lang.Number, w as Lang.Number,
                        y as Lang.Number, font as Graphics.FontType,
                        label as Lang.String, value as Lang.String,
                        labelColor as Lang.Number,
                        valueColor as Lang.Number) as Lang.Number
```

Rozloží popis a hodnotu s předností celé hodnoty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pokud label+6+value vejdou, kreslí jeden řádek a vrací y+fontHeight. Je-li hodnota sama širší než w, nejprve vykreslí label na vlastním řádku a hodnotu wrap po dalších řádcích doprava. Jinak zkusí zkrácený label do volného místa; alespoň 4 znaky ponechá v jednom řádku, kratší použije dvouřádkové řešení. Dlouhé jednotlivé slovo wrap nedělí a ani samotný původní label v dvouřádku nemá fit, proto nejde o absolutní záruku bez ořezu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-8cbd4a975ef2fa5e"></a>
### `GlucoBiteDrawFg.pairCentered`

**ID:** `SYMBOL-8cbd4a975ef2fa5e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:337`

```text
function pairCentered(dc as Graphics.Dc, cx as Lang.Number, y as Lang.Number,
                          font as Graphics.FontType,
                          left as Lang.String, right as Lang.String,
                          leftColor as Lang.Number, rightColor as Lang.Number,
                          maxW as Lang.Number) as Lang.Number
```

Vycentruje popis a pravou hodnotu jako jednu dvojici.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Při nedostatku maxW zkrátí pouze levý text; bez něj centruje samotný pravý. Jinak spočítá celkovou šířku obou+6, levý začátek cx-total/2 a kreslí oba vlevo zarovnané. Vrací výšku řádku, nikoli nové y jako labelValue. Pravý text nemá vlastní zkrácení nebo wrap.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-e38b369c19197aa2"></a>
### `GlucoBiteDrawFg.footerHints`

**ID:** `SYMBOL-e38b369c19197aa2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:369`

```text
function footerHints(dc as Graphics.Dc, x as Lang.Number, w as Lang.Number,
                         y as Lang.Number, action as Lang.String,
                         nav as Lang.String) as Void
```

Rozmístí akci a navigaci na spodní řádek s předností akce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Používá XTINY a dim barvu. Bez akce vykreslí zkrácenou navigaci doprava. Při chybějící navigaci nebo součtu action+12+nav>w dá akci doprostřed; je-li sama dlouhá, zkusí odstranit přesný vyber: prefix pouze pokud zbytek vejde, potom fitText. Při dostatku místa kreslí akci vlevo, navigaci vpravo. Není to skutečná obsluha tlačítka nebo změna routy.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-b80363d7e683d637"></a>
### `GlucoBiteDrawFg.sparkline`

**ID:** `SYMBOL-b80363d7e683d637` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:429`

```text
function sparkline(dc as Graphics.Dc, x as Lang.Number, y as Lang.Number,
                       w as Lang.Number, h as Lang.Number, vals as Lang.Array,
                       low as Lang.Float, high as Lang.Float) as Void
```

Vykreslí malou hodnotovou řadu s cílovým pásmem a mezerami.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá vals, low/high a pixelový obdélník. Bez alespoň dvou prvků, w/h>4 a dvou numerických hodnot nic nekreslí. Rozsah začne low/high a rozšíří číselnými hodnotami, minimální span<=0.0001 nahradí 1, okraje přidá po 8 % původního rozsahu. Kreslí pásmo/meze, potom rovnoměrné indexové x; nejsou to timestampy. Nečíselný prvek přeruší spojnici. Úsek barví podle pravého bodu, pero 2 potom 1. Koncový kruh je jen když poslední prvek zanechal hasPrev=true; barvu samostatně nenastavuje. Neinterpoluje chybějící čas ani z křivky nedopočítá procenta/statistiky.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-7f1d720bcb97a9b4"></a>
### `GlucoBiteDrawFg._pointColor`

**ID:** `SYMBOL-7f1d720bcb97a9b4` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:502`

```text
function _pointColor(v as Lang.Float, low as Lang.Float,
                         high as Lang.Float) as Lang.Number
```

Vybere barvu číselného bodu podle mezí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** v<low červená, v>high oranžová, jinak včetně rovnosti zelená. Na rozdíl od glucoseColor nemá parametr čerstvosti a používá se pro úsek grafu podle jeho pravého bodu. Neověřuje jednotku nebo pořadí mezí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-924244c777d11ef8"></a>
### `GlucoBiteDrawFg._mapY`

**ID:** `SYMBOL-924244c777d11ef8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:509`

```text
function _mapY(v as Lang.Float, minV as Lang.Float, span as Lang.Float,
                   y as Lang.Number, h as Lang.Number) as Lang.Number
```

Převede hodnotu na svislý pixel v grafovém obdélníku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** rel=(v-minV)/span omezí do 0..1, pak y+h-toNumber(rel*h), tedy vyšší hodnota blíž horní hraně. Span nevaliduje; kladný rozsah připravuje sparkline. Nic nekreslí a není to převod glukózových jednotek.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-ec2834ed325bc502"></a>
### `GlucoBiteDrawFg._num`

**ID:** `SYMBOL-ec2834ed325bc502` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:517`

```text
function _num(v) as Lang.Float or Null
```

Převede podporované numerické typy hodnot grafu na Float.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Float přímo, Number/Double přes toFloat, ostatní null. Neparsuje text a nemá nezápornou nebo konečnostní validaci. Null následně přerušuje spojnici a není nula.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-5269ffefaf551e6d"></a>
### `GlucoBiteDrawFg.inset`

**ID:** `SYMBOL-5269ffefaf551e6d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:535`

```text
function inset(dc as Graphics.Dc, y as Lang.Number, rowH as Lang.Number,
                   minPad as Lang.Number) as Lang.Number
```

Spočítá bezpečnější boční odsazení řádku u kulatého okraje.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Hranaté dc vrací minPad. Pro kulatou skupinu r=min(w,h)/2.0, dy je větší absolutní vzdálenost horního a dolního okraje řádku od h/2. Při dy>=r vrací w/2-2; jinak půltětiva _sqrt(r²-dy²), přidá m=max(minPad/2,6), výsledek omezí zdola minPad a shora w/2-4, pak toNumber. Jde o geometrickou aproximaci i pro semi-round/octagon, ne změřené pixely každého modelu. Mimořádně malý dc není obecně zvalidován.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-99e3df0e04789266"></a>
### `GlucoBiteDrawFg._shape`

**ID:** `SYMBOL-99e3df0e04789266` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:598`

```text
function _shape() as Lang.Number
```

Získá a v procesu cachuje číselný tvar displeje.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nenulová _shapeCache se vrací rovnou. Jinak výchozí SCREEN_SHAPE_RECTANGLE, pokus System.getDeviceSettings a kontrola has screenShape; přijme pouze Number, chybu pohltí, výsledek uloží do cache. Nečte storage ani nezjišťuje tvar z poměru rozměrů. Nula je sentinel, ne zaručeně samostatný stav validace.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-eca643e1a56ad125"></a>
### `GlucoBiteDrawFg.shapeName`

**ID:** `SYMBOL-eca643e1a56ad125` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:624`

```text
function shapeName() as Lang.String
```

Převede rozpoznaný tvar na krátký diagnostický název.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ROUND→kulaty, SEMI_ROUND→polokulaty, SEMI_OCTAGON→osmiuhelnik, ostatní hranaty. Nevrací model nebo velikost displeje a nezaručuje vizuální test skutečného zařízení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-e48da9b9f4b8de9a"></a>
### `GlucoBiteDrawFg._isRound`

**ID:** `SYMBOL-e48da9b9f4b8de9a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:632`

```text
function _isRound() as Lang.Boolean
```

Zařadí tři nehranaté tvary do stejné geometrické skupiny.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vrátí true pro ROUND/SEMI_ROUND/SEMI_OCTAGON z _shape. Tato projektová klasifikace spouští vyšší okraje a tětivový inset; neznamená, že všechny tyto obrazovky jsou dokonale kruhové.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

<a id="symbol-40519e9108301c81"></a>
### `GlucoBiteDrawFg._sqrt`

**ID:** `SYMBOL-40519e9108301c81` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDrawFg.mc:641`

```text
function _sqrt(v as Lang.Float) as Lang.Float
```

Aproximuje druhou odmocninu pro geometrii okrajů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Float v<=0 vrátí 0. Jinak začíná x=v a přesně 12krát x=0.5*(x+v/x), poté vrací x. Nemá konvergenční toleranci, nativní Math.sqrt nebo potvrzenou chybu aproximace pro všechny vstupy. Aktuální použití je půltětiva obrazovky, ne medicínský výpočet.

**Ověření:** Individuální čtení původního těla a potřebných vazeb. Zdrojový důkaz bez nového vykonaného Monkey C, pixelového měření, úložiště, sítě nebo hodinek.

**Souvislosti:** [Pravidla displeje](../../technika/garmin-zobrazeni.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Current cache](../../technika/garmin-current-cache.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024).

