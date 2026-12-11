# Garmin: od senzorové historie k potvrzenému přenosu

[Widget pro uživatele](../uzivatel/garmin-widget.md) · [Celý widget](garmin-widget.md) · [Serverový příjem](garmin-ciq-prenos.md) · [Párování](garmin-parovani-klient.md) · [Reference 35 deklarací](../reference/garmin/sber-fronta-kurzory.md)

Hodinky sbírají vzorky do omezené místní fronty. Ze začátku fronty připraví síťovou dávku, ale odeberou ji až ve větvi úspěšného HTTP výsledku. Značka místně nasbíraného postupu a značka převzatá od serveru mají odlišný význam. Žádná z nich sama nepotvrzuje, že jsou zachovaná všechna měření.

Tato kapitola popisuje celé Cursors, Samples a Queue: 35 deklarací. Background a serverový router jsou čtené pro konkrétní vazby, jejich zbývající deklarace se tím automaticky nepřebírají. Všechny nové ilustrace jsou odvozené ze zdroje, nikoli vykonaný Monkey C, skutečný senzor, síť nebo úložiště.

## Vlastníci a tok

```mermaid
flowchart TD
    H["Dostupná historie čtyř senzorových metrik"] --> S["Samples: omezené okno, filtr, až 30 položek/metriku"]
    D["Aktuální denní/profilové údaje"] --> S
    C["Cursors: max místního a serverového postupu"] --> S
    S --> Q["Queue.enqueue: kapacita, ořez, zápis fronty"]
    Q --> L["Pokus posunout místní kurzory"]
    Q --> B["Snapshot prefixu s váženým rozpočtem aktivit"]
    B --> N["Background: POST batch"]
    N --> V["Server: validace, duplicity, zápis, commit"]
    V --> R["Odpověď: counts, rejected, cursor, případně current"]
    R --> A["HTTP 200/201: odebrat pending prefix"]
    R --> C
```

Vzorek se v mezikroku zapisuje jako `[metrika, Unix sekundy, hodnota]`. Pro API se seskupí na `metrika → [[čas, hodnota], …]`. Fronta zachovává pořadí vložení; není globálně seřazená podle timestampu všech metrik. „Začátek fronty“ proto znamená prefix tohoto pořadí, ne nutně nejstarší čas napříč všemi řadami.

<a id="kurzory"></a>
## Místní a serverový kurzor

**CALC-GARMIN-COLLECT-CURSOR-READ** používá pro každou z jedenácti metrik dvě Number značky:

| Značka | Význam |
|---|---|
| cur_ + metrika | Monotonně převzatý serverový postup. |
| lc_ + metrika | Monotonně zapsaný místní nasbíraný postup. |
| sinceFor | Vyšší z obou dostupných značek, nebo jediná dostupná, jinak null. |

Čtečky nepřevádějí Float a při chybě vracejí null. Advance přijme Number a zapisuje pouze vyšší hodnotu; neposouvá zpět. ApplyServerCursor prochází pevný seznam metrik a ostatní klíče ignoruje. Kurzor aktivit má jiného vlastníka.

ReadFrom pro historický filtr nastaví dolní podlahu na now−48 hodin. Bez značky vybere vyšší z této podlahy a now−firstRunWindow. Totéž udělá při značce přísně nad now+300 s; přesná tolerance 300 s se ještě přijme. Ostatní vrátí max(kurzor,podlaha). **Tato oprava nemění uložený kurzor.** V aktuálním background volání je první okno dvě hodiny. Denní sampler nepoužívá readFrom, a proto jeho budoucí značku tato větev neopraví.

Reset kurzorů v otevřeném widgetu zkusí odstranit obě sady. Zápisy/mazání nejsou společná transakce a samotný reset nevrátí serverová data ani nezpřístupní historii, kterou platforma neuchovává. [Přesné foreground resety](garmin-otevreny-widget.md) jsou samostatnou částí ovládání.

<a id="historicke-okno"></a>
## Historie: skutečné časové okno a pořadí

**CALC-GARMIN-COLLECT-HISTORY-WINDOW** nastavuje period jako Time.Duration, nikoli jako počet vzorků. Primární Garmin API odlišuje Duration čas od Number počtu záznamů a upozorňuje, že množství dostupné historie i rozestupy závisí na zařízení: [SensorHistory](https://developer.garmin.com/connect-iq/api-docs/Toybox/SensorHistory.html). U tepu API popisuje historii nejvýše od posledního zapnutí; dvouhodinový požadavek není záruka dvou hodin skutečných dat.

```text
rawSpan = now - from
periodSeconds = clamp(rawSpan + 60, 60, 7200)
order = ORDER_OLDEST_FIRST
accepted sample: timestamp > from, použitelná hodnota
nejvýše 30 přidaných vzorků jedné metriky
```

Sběr se týká heart_rate, stress, body_battery a spo2, vždy jen při dostupném příslušném API. Každé otevření iterátoru má vlastní catch; selhání jedné metriky nemusí ukončit ostatní. Filtr používá přísné `>` a nový místní kurzor se připravuje až v Queue. Starší dostupné položky nad filtrem dostávají přednost před novějšími, ale žádný jednotlivý request nepřesáhne dvě hodiny. Podlaha 48 hodin v Cursors ani serverový limit proto nejsou slib, že widget po dlouhém výpadku přečte celé dva dny.

S_trunc zvýší pouze původní rawSpan nad 7200 s. Není to přesný počet vynechaných měření; přidaná šedesátisekundová rezerva a strop 30 se do tohoto čítače samy nepřekládají. S_iter_n zaznamenává vnější chyby otevření/sběru, ne všechny chyby uvnitř _drain. Ten při výjimce může zahodit dosavadní lokální seznam dané metriky, protože do výstupu jej přiřazuje až po smyčce; chybu potom pohltí. Jde o zdrojovou mez diagnostiky, nikoli zjištěný skutečný výpadek konkrétních hodinek.

<a id="denni-hodnoty"></a>
## Denní součet, aktuální údaj a čas odečtu

**CALC-GARMIN-COLLECT-DAILY-SNAPSHOT** čte hodnoty podmíněně přes has/null/catch. Nevytváří nulu za nepodporovanou nebo nečitelnou metriku.

| Metrika | Předávaná hodnota |
|---|---|
| steps | Právě dostupný denní počet kroků. |
| calories | Denní výdej v kcal. |
| floors | Denní floorsClimbed. |
| distance | Denní distance v cm dělená 100 a převedená na celé metry. |
| active_minutes | activeMinutesDay.total. |
| respiration | Právě dostupná dechová frekvence. |
| resting_heart_rate | averageRestingHeartRate z profilu. |

Garmin popisuje většinu těchto ActivityMonitor údajů jako součty od místní půlnoci zařízení, s výjimkami jednotlivých polí; respirationRate je aktuální hodnota. Pole mohou být null nebo nedostupná: [ActivityMonitor.Info](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityMonitor/Info.html). Průměrný klidový tep z profilu je odvozený z historie, není to ručně nastavené restingHeartRate a při nedostatku podkladu může chybět: [UserProfile.Profile](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile/Profile.html).

Každá přidaná dvojice dostane now jako čas odečtu. _addSingle bez nenull hodnoty nic nepřidá; nula je jinak platná hodnota. Pokud existuje sinceFor, musí odstup dosáhnout 570 s: kratší blokuje, rovnost projde. Nezkoumá, zda se hodnota změnila. Denní součet se nepředělává na přírůstek od předchozího přenosu. Budoucí kurzor zde dává záporný rozdíl a může blokovat; jde o jinou cestu než historický readFrom s tolerancí.

<a id="kapacita"></a>
## Kapacita fronty a paměťový odhad

**CALC-GARMIN-COLLECT-QUEUE-CAP** má nominální horní limit 150 vzorků. Naučená q_cap v rozsahu 30..149 jej sníží, jiný typ nebo hodnota vrátí 150. Enqueue pak může použít ještě nižší pracovní limit podle paměti.

```text
per = 50 bytů, případně odhad 20..200 z načtení alespoň 10 položek
room = (freeBeforeLoad - 1536) / (2 * per)
workingLimit = max(0, min(cap, room))   pokud freeBeforeLoad > 0
```

FreeMemory je podle API v bytech: [System.Stats](https://developer.garmin.com/connect-iq/api-docs/Toybox/System/Stats.html). Odhad a rezerva jsou projektové heuristiky; nejsou zde změřená garantovaná velikost každého vzorku, bezpečná paměť všech modelů ani volné místo storage. Při chybě měření je sentinel -1 a tato větev odhadu se nepoužije.

Enqueue před přidáním rezervuje místo oříznutím prefixu staré fronty, přidá všechny nové položky a znovu ořízne prefix na pracovní limit. Při nedostatku místa tedy mohou být vyřazené i nové položky. Q_dropped se zvyšuje v _cut před následným uložením; není s ním v jedné transakci a pozdější zápis může selhat. Toto počítadlo není potvrzený přenos nebo serverové rejected.

<a id="lokalni-postup"></a>
## Kdy se posune místní postup

**CALC-GARMIN-COLLECT-LOCAL-CURSOR** ukládá frontu před pokusy o lokální kurzory. Při vyhození _save se další posun nedokončí; celkový catch nic nevrací a nemá současný čítač q_enq_err. Po nevyhozeném návratu _save se ale používá maximum timestampů **všech vstupních položek**, včetně těch, které kapacitní ořez případně vyřadil.

Lokální kurzor proto znamená postup tohoto sběrového mechanismu, ne záruku, že jsou všechny předchozí položky stále ve frontě nebo na serveru. Jednotlivé zápisy mohou selhat a chybí společný readback nebo transakce s počítadly. Při přepárování se fronta i oba kurzory zkoušejí vyčistit, zatímco naučený batch_limit se záměrně zachovává jako vlastnost přenosu zařízení. [Pořadí aktivace a jeho meze](garmin-parovani-klient.md#cekani-a-aktivace).

<a id="rozpocet-davky"></a>
## Dávka, zmenšování a váha aktivit

**CALC-GARMIN-COLLECT-BATCH-BUDGET** je samostatný od místní kapacity:

| Pravidlo | Výsledek |
|---|---|
| Platný batch_limit | Number 10..120, jinak výchozí 40. |
| shrink nad minimem | Celočíselná polovina, nejméně 10. |
| shrink již na 10 | Čas floor_hit a zvýšení floor_n; další zmenšení neproběhne. |
| grow | Nejprve zkusí smazat floor_hit/SEND_X, potom přidá 8, nejvýše 120. |
| actBudget | max(1, batchLimit/(2×6)) celočíselně. |
| snapshot vzorků | max(1, batchLimit−6×počet vybraných aktivit). |

Zdrojová ilustrace: limit 40 dává rozpočet až tří aktivit; se třemi aktivitami zůstane pro snapshot nejvýše 22 vzorků. Shrink vede 40→20→10; marker floor se založí až při dalším shrink na minimu, ne už prvním dosažením 10. Grow z 10 vede na 18, nikoli zpět na 20. Tyto příklady nejsou vykonané Monkey C.

Váha šest je pracovní rozpočet, nikoli skutečně změřený počet bajtů JSON nebo BLE. Při přítomném floor markeru background aktivity odloží a zkusí menší vzorkový přenos; samotné floorHit nemaže aktivity. Serverové limity 200 vzorků a 20 aktivit nejsou současný widgetový batch_limit.

<a id="potvrzeni-a-odebrani"></a>
## HTTP výsledek, odmítnutí a odebrání prefixu

**CALC-GARMIN-COLLECT-ACK-CLEAR** připravuje snapshot bez mazání. Background uloží pending_count a při HTTP 200/201 volá clearSent právě s tímto počtem. ClearSent znovu načte frontu, odebere prefix nebo smaže celý klíč, když count dosáhne velikosti. Neověřuje identitu jednotlivých položek a má tichý catch.

Odstraňuje se celá odeslaná část, ne pouze počet accepted řádků. Odpověď může zahrnovat duplicity a rejected; ty se nevracejí automaticky do fronty. Součet číselných odmítnutí má samostatné počítadlo. Značka cursor ze serveru se přebírá jinou cestou a server má vlastní validaci a idempotentní klíč. Úspěšný HTTP výsledek tak není tvrzení „všechny původní vzorky jsou uložené“. [Podrobný serverový kontrakt](garmin-ciq-prenos.md).

Při ztracené odpovědi může fronta zůstat k opakování a server omezí duplicity svým klíčem. To není nekonečné offline uchování: kapacita, paměťová ochrana nebo obnova po přerušení mohou frontu oříznout či vymazat. Přesná pravidla opakování celého cyklu patří background službě.

<a id="obnova-po-preruseni"></a>
## Zbylý stage marker a následný cyklus

**CALC-GARMIN-COLLECT-CRASH-RECOVERY** rozlišuje fáze podle zbylé značky. Normální background ukončení ji zkouší odstranit. Nález značky je stopa nedokončené fáze, nikoli nezávislá diagnóza skutečného OOM.

| Zbylý stav | Činnost crashCheck / návrat pro sběr |
|---|---|
| Bez číselného stage. | 0, běžný sběr. |
| První SEND bez SEND_X. | Nastaví SEND_X a vrátí 0 bez zvýšení OOM počítadla. |
| ACT. | Zvýší diagnostickou stopu a vrátí 2: tento cyklus sbírá vzorky, aktivity přeskočí. |
| Další SEND. | Smaže SEND_X, zkusí shrink, vrátí 0. |
| LOAD nebo FIX. | Zkusí recover s výmazem fronty a q_wiped, vrátí 1: tento sběr přeskočí. |
| Jiná číselná fáze, obvykle velikost fronty. | Zkusí snížení kapacity a ořez, vrátí 1. |

Pro poslední větev recover nastaví c=max(30, stage×2/3), uloží q_cap, zapíše FIX a při potřebě ořízne frontu na c/2; potom zkouší marker smazat. Zdrojově: při stage 150 vyjde kapacita 100 a obnova ponechá nejvýše 50 položek. Přerušení během FIX vede při další obnově k výmazu. Jednotlivé storage kroky a diagnostika nejsou atomické; výjimky jsou zachycené v různých vrstvách, nikoli všechny přímo v getterech.

## Ověření a praktický význam

Celá tři primární těla byla přečtená, stejně jako konkrétní background volající, InfoFg reset a serverový receive_batch. Staré komentáře o bezpodmínečném dohánění nebo odstraněném čítači nejsou autoritou před aktuálními větvemi. Nebyl vykonán nativní build, skutečné čtení historie/storage, síť, zařízení, OOM pokus, měření energie nebo klinické převzetí. Podrobnosti mají [důkazní rozsah](../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024) a [reference všech 35 deklarací](../reference/garmin/sber-fronta-kurzory.md).

[Aktivity a celý background cyklus](garmin-aktivity-pozadi.md) navazují na zdejší vzorkovou frontu. Activity fronta je skutečně seřazená podle startu, zatímco vzorková zachovává pořadí vložení; jejich kurzoři a diagnostické počty se nesmějí zaměnit.
