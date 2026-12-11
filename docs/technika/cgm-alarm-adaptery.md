# Jak pozadí vybírá zdroj a řady pro alarmy

[Technická příručka](README.md) · [Volba CGM](../medicina/volba-cgm.md) · [Rychlost trendu](cgm-rychlost-trendu.md) · [Serverový přenos](cgm-prenos-a-okna.md) · [Reference adaptérů](../reference/mobile/cgm-alarm-adaptery.md) · [Návod upozornění](../uzivatel/upozorneni.md)

Jeden cyklus může získat Libre přímo z LibreLinkUp a další měření ze serveru. Před vyhodnocením alarmů musí určit, které řady předá dál. Adaptéry popsané v této kapitole převádějí mapy, rozhodují o doplnění serverových dat, předávají výběr společnému algoritmu a připravují vstupy predikce. Samy nedoručují prahový alarm.

```mermaid
flowchart TD
    L[Výsledek přímého LLU načtení] --> G[Zachycení chyby načtení]
    G -->|chyba| S[Záložní serverový pokus]
    G -->|úspěch| P{Doplnit serverová data?}
    P -->|ano| E[Doplnění alarmExtra]
    P -->|ne| M[Mapy pro společný výběr]
    E --> M
    S --> M
    M --> R[Alarmové cíle podle priority zdrojů]
    R --> A[Samostatné prahy a trend každého cíle]
    R --> F[Samostatný filtr čerstvosti každé řady]
    F --> H[Další podmínky predikce]
    R --> N[Rozhodnutí o informaci náhradního zdroje]
```

Diagram shrnuje čtené návaznosti. Ověření této kapitoly vykonalo vybrané původní adaptéry a jejich čisté závislosti se syntetickými daty; celý cyklus, síť ani telefon se nespouštěly.

<a id="doplnit-server"></a>
## CALC-CGM-ALARM-SERVER-PULL: kdy doplnit server

`shouldPullServerForAlarm` se používá po úspěšném přímém LLU čtení. Jeho vstupem jsou preference, získané mapy a explicitní čas. Jde o provozní rozhodnutí o dalším požadavku:

| Situace | Výsledek |
|---|---|
| Režim Nejnovější | Doplnit server; mohou tam být údaje dalšího senzoru. |
| Konkrétní prioritní zdroj má v předaných datech bod nejvýše 15 minut starý | Nedoplňovat server tímto pomocným krokem. |
| Takový prioritní bod chybí | Doplnit server. |

Přesně 15 minut ještě vyhovuje. Funkce sama nestahuje data a nekontroluje horní mez budoucího času. Její výsledek proto není obecné potvrzení čerstvosti celé řady. Pozdější společný výběr pro alarmy má vlastní toleranci nejvýše dvě minuty do budoucnosti.

V původním cyklu neúspěch dodatečného stažení `alarmExtra` sám nezastavuje výběr ze získaných LLU dat. To je jiné rozhodnutí než úplné selhání přímého načtení a následného záložního serverového pokusu.

## Chyba přímého načtení a změna datové cesty

`guardLluFetch` předá běžný výsledek načítací funkce: `null` při úspěchu nebo její již známý chybový kód. Pouze při zachycené výjimce spustí diagnostický callback. Selhání tohoto callbacku pohltí, aby nezměnilo původní výsledek načtení.

| Typ výjimky | Kód |
|---|---|
| TimeoutException | `llu_timeout` |
| IOException nebo HTTP ClientException | `llu_network` |
| FormatException nebo TypeError | `llu_parse` |
| Ostatní | `llu_exception` |

Na server přepíná až volající přes `fallbackToServer`. Název kódu sám nedokládá příčinu skutečného výpadku konkrétního účtu. Ověření HTTP typu používalo výslovný místní nosič výjimky; skutečný klient ani obnova přihlášení se zde nespouštěly.

## Co předává společnému výběru

`alarmRowsFromReadings` přijme číselnou hodnotu a parsovatelný řetězcový čas, jinak položku přeskočí. Zdroj s nesprávným typem nahradí prázdným řetězcem. Hodnotu převádí na `double`; nepřevádí jednotky, neomezuje fyziologický rozsah a samostatně neodmítá nekonečno či NaN.

`selectAlarmSeries` potom přímo deleguje na společný `CgmSourceSelector.selectForAlarm`. Pravidlo priority je popsané v [kartě volby CGM](../medicina/volba-cgm.md): konkrétní čerstvá priorita předá jeden zdroj; při nenastavené prioritě a více čerstvých známých senzorech vzniknou oddělené alarmové cíle. Řady se neskládají střídáním dvou senzorů. Známá identita se deduplikuje podle epochových milisekund a seřadí od nejnovějšího bodu.

Pokud není žádná známá identita, společný selector může vrátit kompatibilní řadu bez `sourceId`, včetně zbývajících štítků `manual`, `server` nebo `mock`. Přítomnost těchto štítků se proto nesmí popsat jako všeobecné vyloučení ze všech alarmových cest. Další brány a dostupnost dat mají samostatný rozsah.

<a id="kalibracni-priznak"></a>
## Současné omezení kalibračního příznaku

Společný selector umí vyřadit řádek s `isCalibration=true`. Mapový adaptér ale předává jen zdroj, hodnotu a čas a řádku ponechá výchozí `isCalibration=false`. Také dřívější serverový parser do mapy nepřenáší pole `is_calibration`.

Serverový kontrakt seznamu glykémií přitom příznak obsahuje. Jeho obecný seznam filtruje smazané řádky a časové okno, kalibrační řádky sám nevylučuje. Kontrakt příjmu dovoluje příznak uložit. Tato cesta se liší od přísnějšího serverového dotazu pro arbitráž, který kalibrace vyřazuje.

Původní parser, mapový adaptér a původní společný selector v syntetickém průchodu zařadily serverovou položku `dexcom_share`, 3,2 mmol/l, `is_calibration=true` do běžné řady. Tatáž odpověď prošla přesnými současnými třídami DTO. Kontrolní přímé předání `CgmRowLike(isCalibration:true)` ji naopak vyřadilo. Jde o ztrátu příznaku při převodu, evidovanou jako **FIND-D3-676**.

Ověření nedokládá skutečný výskyt takového řádku, konkrétní chování dnešních čteček senzoru ani doručený alarm či klinický dopad. Dokumentace proto rozlišuje schopnost selectoru a skutečně předaná pole. Aplikace se v této zakázce nemění.

<a id="predikcni-cerstvost"></a>
## CALC-CGM-PREDICTION-FRESH-SERIES: čerstvé řady predikce

`freshSeriesForPrediction` pracuje s časem každého bodu. Ponechá jej právě tehdy, když platí obě podmínky:

```text
timestamp ≤ now + 2 minuty
now − timestamp ≤ maxAge
```

Obě rovnosti se přijímají. Nový seznam se seřadí od nejnovějšího; při méně než třech bodech je výsledkem prázdný seznam. `maxAge` v původním cyklu vychází z nastaveného prahu ztráty signálu, výchozích 15 minut. Samotný helper neověřuje rozsah tohoto parametru.

`predictionSeriesForAlarm` provede tento krok samostatně pro každý vybraný alarmový cíl a odstraní prázdné výsledky. Například Libre se třemi čerstvými body a Dexcom se dvěma dají jednu predikční řadu Libre. Nezískají společně pět bodů pro jeden smíšený trend.

Tři body jsou podmínkou této přípravy, nikoli zárukou výsledné predikce. Následuje [výpočet rychlosti](../medicina/cgm-rychlost.md), jeho vlastní rozestupy a další podmínky volajícího. Samotný filtr nepozná nekonečnou hodnotu, neodstraní duplicitní čas ani kalibraci a nerozdělí chybně sestavenou řadu více zdrojů. To musí zajistit předchozí datová cesta. Vstupní seznam nemění, původní objekty bodů zachová.

<a id="informace-zaloha"></a>
## CALC-CGM-PREFERRED-FALLBACK-NOTICE: informace o náhradním zdroji

Jde o tichou informaci na kanálu Zdroje dat. Rozhodovací funkce vrací pouze akci; oznámení vytváří a příznak ukládá až volající, po alarmovém průchodu.

| Stav | Akce |
|---|---|
| Konkrétní priorita, skutečné přepnutí na známý jiný zdroj, jeho poslední bod vyhovuje prahu a informace dosud nebyla ukázána | `show` |
| Stejná situace, informace již byla ukázána | `none` |
| Známý zdroj, ale přepnutí už neplatí nebo zestárla i záloha; informace byla ukázána | `reset` |
| Výběr nemá žádné `sourceId` | `none`; existující příznak se ponechá. |
| Ostatní případy bez dřívější informace | `none` |

Stáří se zde porovnává v celých minutách pomocí `Duration.inMinutes`. Při prahu 15 tak ještě vyhoví 15 minut 59 sekund; od 16 minut už ne. Je to jiné zaokrouhlení než přesná `Duration` u přípravy predikce. Rozhodnutí samo nemá horní budoucí mez; běžný vstup má projít předchozím výběrem.

Volající vede příznak v `bg_alarm_pref_fallback_from` a používá ID notifikace 46. Rozhodovací funkci však předává pouze `shownFrom != null`, tedy informaci o existenci příznaku; samotný helper neporovnává dřívější a nynější prioritní identitu. Úplná absence dat příznak nemaže, aby se informace po návratu zálohy hned neopakovala.

`minutyHlasky` předá do textu menší z nastaveného prahu a 15 minut. Nastavení 5/15/30 tedy vede k textu 5/15/15. Nulu ani záporný vstup tento malý helper neopravuje; uživatelské nastavení má vlastní rozsah. Změna textu nemění pravidlo výběru zdroje ani alarmový práh. `preferredFallbackNotice` pouze dosadí popisky a minuty do současného českého titulku a těla.

Informace o náhradním zdroji neprokazuje, že Android právě doručí všechna upozornění. [Stav monitorování](stav-monitorovani-na-pozadi.md) a [alarmové brány](../medicina/alarmy.md) mají vlastní podmínky.

## Rozsah doložení

Třináct nových definic zahrnuje enum a dva callbacky. Celkem 68/68 nových případů prošlo v prvním úplném běhu samostatného Dart VM s původními těly a původní čistou logikou společného výběru. Dříve převzatý parser se použil jen jako závislost nového průchodu; jeho staré případy se znovu nepočítají. Validace modelové odpovědi dvěma původními DTO je podpůrný důkaz, nikoli další kanonický případ.

Nevykonal se celý `_bgSyncCGM`, skutečné načítání, úložiště, notifikace, Flutter, telefon ani klinické ověření. [Podrobnosti ověření](../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023) a [reference všech třinácti definic](../reference/mobile/cgm-alarm-adaptery.md).
