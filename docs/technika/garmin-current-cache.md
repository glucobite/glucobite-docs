# Garmin: uložená odpověď, časy a měřidla

[Datový průchod widgetu](garmin-widget.md) · [Uživatelský widget](../uzivatel/garmin-widget.md) · [GB DATA](garmin-complications-g1.md) · [Reference 32 symbolů](../reference/garmin/current-cache.md)

`GlucoBiteCurrent` spravuje společnou cache v `Application.Storage`. Síť, výpočet IOB a vykreslení vlastní jiné moduly. Popředí, krátký náhled i pozadí sdílejí uložené klíče, ale čas úspěšné odpovědi není čas měření ani potvrzení dokončení celé výměny. Tento výklad odpovídá zdrojům 1.30.1; jejich sestavení a instalaci rozlišuje [evidence vydání](../zmeny/vydani.md).

## Vlastnictví a vstupy

Serverový `build_current_payload` vybere CGM a připraví jednotku, trend, IOB, stáří a statistiky. `GlucoBiteFetcher.onResponse`, `GlucoBiteGlanceNet.onResponse` a background callbacky předávají stav, objekt, zachycenou generaci a místní epochový čas do `store`. Modul hodnotu glykémie mezi mmol/l a mg/dl nepřepočítává. Při přenosu přebírá jednotku serveru, při chybějícím řetězci má náhradu `mmol/L`; neznámý trend má text `unknown`.

Generace `pair_gen` omezuje přijetí odpovědi z předchozího párování. `genOk` s konkrétní generací požaduje rovnost s aktuálně přečtenou hodnotou; chybějící nebo nečitelnou nahrazuje nulou. Vstup `null` přijímá bez porovnání. Tato kompatibilní větev použitá i v syntetickém experimentu není kontrola oprávnění nebo podpisu. Změnu účtu a aktivaci tokenu vlastní [párování](garmin-parovani-server.md).

<a id="casova-brana"></a>
## Kdy se posune čas odpovědi

**Pravidlo `CALC-GARMIN-CURRENT-COMMIT-TIME`** popisuje pořadí zápisů, nikoli databázovou transakci.

| Odpověď | Postup ve `store` | Zachování a meze |
|---|---|---|
| Neplatná generace | Okamžitý návrat | Nepřijme ani nový chybový stav této odpovědi. |
| 200 a Dictionary | `_store200`, devět kritických polí, ověření, potom `K_FETCHED` | Jednotlivé dřívější zápisy se při pozdější chybě nevracejí. |
| 204 | Stav `nodata`, pokus o odstranění glykémie, IOB, stáří dávky, statistik, delty, času bolusu a řady, potom `K_FETCHED` | Mazání není zpětně ověřeno; úspěch transportu není záruka vyčištění každého klíče. |
| 401 | Příznak `needs_pairing` a čas odmítnutí | Jde o potřebu nového párování, ne běžné obnovení sítě. |
| Ostatní chyba | Kód a čas chyby | Poslední hodnoty zůstávají a stárnou. |

Devět kritických polí je glykémie, jednotka, trend, stáří měření, IOB, stáří dávky, serverový příznak zastarání volitelná `delta` a absolutní čas bolusu `cg_bolat`. I chybějící `delta` je kritický zápis: má odstranit starý údaj. Každé pole se zkusí bez předčasného ukončení. `_putIfOk` ověřuje samostatný zápis zpětným čtením; u mazání ověří nepřítomnost. Při jakémkoli neúspěchu se uloží chyba `ERR_STORE` a čas odpovědi se neposune. Nejde o odolnost vůči přerušení napájení nebo souběžným zápisům.

Po úspěšných kritických polích se ukládá stav `ok` a `K_FETCHED`. Teprve potom se doplňují meze, statistiky a grafová řada. Chyba volitelného zápisu tedy může ponechat kombinaci nových hlavních a starších doplňkových údajů s již novým časem odpovědi. `store` výjimku zachytí a vrací Void, nikoli soupis úspěšně uložených klíčů. Tento závěr je statická kontrola pořadí; porucha úložiště se na hodinkách nereprodukovala.

```mermaid
flowchart TD
    A[Odpověď a zachycená generace] --> B{Generace platí?}
    B -->|Ne| X[Bez zápisu]
    B -->|Ano, 200 + objekt| C[Zkusit všech 9 kritických polí]
    C --> D{Všechna ověřena?}
    D -->|Ne| E[ERR_STORE, zachovat starý čas]
    D -->|Ano| F[Stav ok, nový čas odpovědi]
    F --> G[Meze, statistiky, řada]
    G --> H[Prezentace cache a background publikace]
```

## Čtyři odlišné časy

| Údaj | Význam |
|---|---|
| `K_FETCHED` | Místní čas přijaté a podle uvedené větve zpracované odpovědi. |
| `K_MEAS_AGO` | Stáří glykémie při odpovědi v sekundách; po převodu na celé číslo povoleno 0–86400 včetně. Neplatné/chybějící je neznámé. |
| `K_IOB_AGO` | Stáří poslední dávky poslané serverem, nikoli stáří výpočtu IOB. |
| `K_BG_FETCHED` | Měřidlo background callbacku; `noteBackgroundFetch` samo neověřuje kód odpovědi ani úspěch zápisu. |

Příklad významu: nová odpověď se stářím měření 900 s nezmění glykémii na právě změřenou. IOB se vztahuje k času výpočtu a dál samo nepřepočítává; hodnocení stáří zajišťují `GlucoBiteInfo`/`InfoFg`. Tento modul neprovádí vlastní synchronizaci hodin ani klinickou kontrolu hodnoty.

<a id="orez-rady"></a>
## Dvojí ořez grafové řady

**Pravidlo `CALC-GARMIN-SERIES-TAIL`** používá konec vstupního pole. Cache ponechá nejvýše 72 bodů, publikátor GB DATA nejvýše 36. Při vynechání `d` bodů posune začátek o `d × step_s`. Při úplných vstupech tedy poslední bod zachová původní absolutní čas; chybějící bod se nepřepočítává interpolací.

Odvozený příklad, bez vykonání SDK: řada 80 bodů, počátek T, krok 300 s → cache bodů 8–79 a počátek T+2400 s → rámec bodů 44–79 a počátek T+13200 s. Čas posledního bodu je v obou výsledcích T+23700 s. Při prázdném/neplatném poli cache zkusí řadu smazat. Při chybějícím začátku nebo kroku nelze z uložených hodnot spolehlivě odvodit časovou osu a publikátor vypustí grafová pole.

`_storeSeries` neověřuje kladný krok, číselnost všech hodnot, jednotku, pořadí vstupních bodů nebo shodu konce s hlavní glykémií. Nejprve zapíše hodnoty a až potom začátek a krok. Samotný počet bodů proto není důkaz platného grafu. Server umí doplnit `delta` a `series`, pokud je efektivně zapnuté `garmin_cifernik_data`; příslušná větev používá zvolený zdroj a při výjimce oba doplňky nastaví na null. Zdrojový default True není důkaz skutečného prostředí instance ani doručení do hodinek. Chybějící graf proto není nulová glykémie.

<a id="baterie-reference"></a>
## Měřidla spotřeby a referenční baterie

**Pravidlo `CALC-GARMIN-BATTERY-REFERENCE`** sleduje společný stav hodinek, nikoli spotřebu GlucoBite v joulech. `noteBattery` zapíše poslední procento a měření obnoví, pokud dosud nemá referenci nebo nové procento dosáhne alespoň **počáteční reference + 5 procentních bodů**. Neporovnává je s bezprostředně předchozím odečtem.

To zpřesňuje komentář „reset při nabíjení“. Ze zdroje odvozený příklad reference 100 %, následný pokles na 80 % a návrat na 100 % podmínku 105 % nesplní. Nelze proto spoléhat na reset po každém nabití. Pro srovnání vydání začněte nové měření ručně akcí stránky Spotřeba; starší čítače mohou přežít přehrání aplikace. Příklad je logický rozbor podmínky, nikoli zkouška nabíjení fyzických hodinek.

`resetMeters` nastaví referenční procento a čas, poslední procento a šest čítačů na nulu. Záměrně ponechá čas posledního přiloženého current a registrace časovače, protože je používá plánování. Jediný catch připouští částečný reset při selhání úložiště. Počty rádia znamenají zahájené operace rozlišené na background TX/RX a UI, ne všechny skutečně přenesené bajty ani úspěšná spojení. Časovač nebo probuzení také nedokládají dokončený přenos.

## Typové hranice a ověření

`_int` přijímá Number/Float a zkrátí desetinnou část; `_dInt` navíc výslovně Double. `_toFloat` vrací Float nebo převádí Number/Double. `_dBool` připouští Number podle nenulovosti a logické hodnoty. Řetězce s číslem se zde obecně neparsují. `_same` srovnává jen podporované stejné skalární typy; ani dvě `null` touto cestou nejsou shodou. Procenta statistik se zaokrouhlí samostatně, při nekladném vstupu na nulu; funkce sama nespraví součet tří procent ani horní mez 100.

SDK uvádí zkrácení `toNumber` směrem k nule; aritmetika Float má 32 bitovou přesnost. Není to důkaz vlastního provedení převodů nebo chování při přetečení. [Garmin Float](https://developer.garmin.com/connect-iq/api-docs/Toybox/Lang/Float.html), [Garmin Double](https://developer.garmin.com/connect-iq/api-docs/Toybox/Lang/Double.html).

Vlastník: Garmin cache a přenos. Stav: úplné čtení vybraného modulu a volajících, 32 významových karet, ručně odvozené hraniční příklady. Při tvorbě dokumentace nebyl spuštěn Monkey C, SDK překladač, simulátor, síť ani zařízení. Výpočtové karty se nepovažují za klinické ověření. [Reference všech helperů](../reference/garmin/current-cache.md).

Při přechodu 1.29.0→1.29.1 se v tomto souboru změnila pouze konstanta WIDGET_VERSION. Všech 31 pojmenovaných funkcí má tokenově shodné tělo při zachování řetězcových literálů; modulová změna verze je posouzena samostatně. Starší zdrojové důkazy metod tím nejsou vykázané jako nový nativní běh. Odběr/zobrazení řady ve Face má [vlastní kontrakt](garmin-cifernik.md).

<a id="bolus-cache"></a>
## Uložený čas posledního bolusu

[Pravidlo převodu a kritického zápisu](garmin-bolus-hodinky.md#ulozeni) doplňuje deváté kritické pole. Nový 200 průchod ověřuje jeho zápis/mazání; 204 zkouší smazání přes dosavadní tichý `_del` a jeho úspěch neověřuje. Ostatních 29 funkcí má oproti přezkoumané 1.29.1 shodné kódové tokeny. Změna sama neupravuje plánovač hodinek.

[Foreground fetcher](garmin-zivotni-cyklus.md#foreground-current) zachytí před požadavkem generaci a callback nejprve uvolní busy. Čas posledního pokusu a úspěšně uložené current jsou různé údaje.

[Párovací aktivace](garmin-parovani-klient.md#cekani-a-aktivace) zapisuje nový aktivní token před čtyřmi pokusy resetů; resety nejsou společnou transakcí. Generační ochranu current odpovědi nelze rozšířit na všechny párovací callbacky, které vlastní generaci nezachycují.

[Stavová a kreslicí vrstva](garmin-zobrazeni.md) rozlišuje CGM age, stáří přijatého IOB a doseAge. Current cache je podklad; její existence sama neznamená čerstvé nebo viditelné číslo. Krátký náhled má také vlastní podmíněný GET current.
