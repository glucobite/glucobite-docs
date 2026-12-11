# Garmin: dokončené aktivity a služba na pozadí

[Widget pro uživatele](../uzivatel/garmin-widget.md) · [Sběr/fronta/kurzory](garmin-sber-fronta-kurzory.md) · [Životní cyklus](garmin-zivotni-cyklus.md) · [Párovací klient](garmin-parovani-klient.md) · [Current cache](garmin-current-cache.md) · [Reference 45 deklarací](../reference/garmin/aktivity-pozadi.md)

Služba propojuje několik samostatných vlastníků dat. Samples připraví vzorky, Queue jejich frontu, Activities dokončené sportovní záznamy a Current ukládá odpověď pro displej. Služba rozhodne, který další krok povolit, kdy poslat dávku a zda ještě zkusit samostatný GET current. Dokončení jednoho kroku není automaticky úspěch všech ostatních.

Tato kapitola pokrývá celé Activities a Background: 45 deklarací, modul a třídu se 43 metodami. Všechny nové ilustrace jsou zdrojové, bez nativního běhu, skutečných dat nebo měření. Garmin upozorňuje, že po vstupu ServiceDelegate nemusí být navazující asynchronní operace dokončené, pokud platforma upřednostní jiný proces: [ServiceDelegate](https://developer.garmin.com/connect-iq/api-docs/Toybox/System/ServiceDelegate.html). Registraci časové události proto nelze číst jako garantovaný přenos každých pět minut.

## Dva systémové vstupy

| Vstup | Činnost |
|---|---|
| onTemporalEvent | Založí cyklus, poznamená začátek, sbírá a přes další brány může poslat batch nebo stáhnout current. |
| onActivityCompleted | Založí krátký cyklus, poznamená sport/podtyp a ukončí jej. Sám nečte celou historii ani neodesílá aktivitu. |

Událost dokončení podle API obsahuje sport a podtyp. Plný historický záznam se čte později z UserProfile. Jeho startTime je Moment, duration Duration a distance metry: [UserActivity](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile/UserActivity.html). Nejde o stejnou jednotku vzdálenosti jako denní ActivityMonitor údaj v centimetrech.

<a id="sken-aktivit"></a>
## Kdy se znovu čte historie aktivit

**CALC-GARMIN-ACTIVITY-SCAN-GATE** povolí sken při některé z podmínek:

1. Chybí číselný čas posledního skenu nebo se hodiny posunuly zpět.
2. Uplynulo nejméně 1800 s včetně hranice.
3. Předchozí sken označil odložené položky pomocí scan_more=1.
4. Série skenů s chybějícím startem má hodnotu 1 nebo 2.
5. Nejnovější completion událost má čas přísně větší než poslední sken.

Při stejné sekundě události a skenu poslední podmínka nestačí. Missing-start série je omezená na tři; po třetím takovém skenu sama další okamžitý pokus nepovoluje. Ostatní brány ovšem mohou platit dál. Predikát se vyhodnocuje až při skutečném probuzení služby, není samostatný budík. Chyba čtení větve vede spíše k povolení nového pokusu.

Collect nejprve zkusí poznamenat čas a uloží stage ACT, potom otevře iterátor UserProfile. SDK poskytuje [getUserActivityHistory](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile.html), ale jeho samotná existence nedokládá úplnost 29 dnů na každém zařízení. Projekt nastavuje od serverového kurzoru nebo od now−29 dnů, nejméně tuto 29denní podlahu. Na rozdíl od metrikového readFrom zde není vlastní oprava kurzoru v budoucnosti.

<a id="zaznam-aktivity"></a>
## Co z historické položky vznikne

**CALC-GARMIN-ACTIVITY-ENTRY** sestaví `[start, end, duration, sport, subSport, meters]`. Základní postup je tento:

| Kontrola | Výsledek |
|---|---|
| Chybí použitelný start. | Vynechat a zvýšit příslušné diagnostické stopy. |
| Start je menší nebo roven filtru from. | Již stará/potvrzená položka, nepřidá se. |
| Start je přísně nad now+300 s. | Nepřidá se. Přesná tolerance ještě projde. |
| Délka chybí nebo je mimo 60..86400 s. | Vynechat; přesné krajní délky jsou přípustné. |
| Sport chybí nebo je mimo 0..255. | Použít generický sport 0 a poznamenat fallback. |
| Vzdálenost chybí, není kladná nebo neprojde ochranným testem. | Vynechat vzdálenost, aktivita může zůstat. |

Časový helper přijímá Number/Float/Double nebo objekt s value() vracejícím takové číslo; text neparsuje. Proto umí číst Moment i Duration, ale samotný typový převod není rozsahová validace. End vzniká jako start+duration, další samostatná kontrola end≤now zde není.

U vzdálenosti se používá číselný test `meters / duration > 30` po převodu vzdálenosti na Number. Je to projektová vstupní ochrana a pracuje s konkrétní numerickou aritmetikou; zde se neslibuje nezávisle změřená přesná reálná hranice rychlosti nebo zdravotní význam. Aktivita bez vzdálenosti není nulová vzdálenost.

<a id="udalosti-a-podtyp"></a>
## Jak se doplní podtyp ze systémové události

**CALC-GARMIN-ACTIVITY-EVENT-MATCH** uchovává posledních pět vložených událostí `[sport, subSport, čas převzetí]`. Při skenu ponechá jen správně tvarované tříprvkové pole s číselným časem a stářím menším než šest hodin. Přesná šestihodinová hranice se už vyřadí; budoucí čas nemá vlastní odmítnutí.

Pro aktivitu se hledá první událost stejného sportu, jejíž čas je od vypočteného konce vzdálený nejvýše 300 s. Nehledá se nejbližší ze všech kandidátů. Při shodě se podtyp vezme a událost se z pracovního pole spotřebuje. K tomu dochází ještě před pozdějším rozhodnutím o duplicitě nebo kapacitě fronty, takže spotřeba a uložení nové aktivity nejsou jedna atomická operace.

<a id="fronta-aktivit"></a>
## Seřazená fronta a význam počtů

**CALC-GARMIN-ACTIVITY-QUEUE** prohlédne nejvýše 250 historických položek v jednom skenu. Fronta má nejvýše 20 záznamů a je vzestupně seřazená podle startu. Na rozdíl od vzorkové Queue tedy nejde pouze o pořadí vložení.

Stejný start již ve frontě znamená duplicitu; sport a ostatní pole se při tom neporovnávají ani existující řádek nedoplňují. Při plné frontě se novější položka odloží. Starší může být vložená před ni a poslední položka se odloží, aby přednost měly nejstarší dosud nepotvrzené aktivity. Serverový kurzor se neposune už samotným skenem.

Diagnostické názvy se nesmějí zaměnit:

| Počet | Co skutečně počítá |
|---|---|
| scanned | Prohlédnuté položky iterátoru do daného limitu. |
| new | Start nad from a uvnitř budoucí tolerance, ještě před dokončením validace délky. |
| ok | Základně validované entry, ještě před queue duplicitou nebo odložením. |
| added / seen | Provedená vložení v tomto skenu; některé může později vytlačit starší vložení stejného skenu. |
| deferred | Odložené novější položky včetně vytlačení z plné fronty; nejsou automaticky trvale ztracené. |
| short / missing start / old | Konkrétní vyřazovací větve, nikoli univerzální počet všech chyb. |

Snapshot připraví nejvýše min(budget,20) nejstarších položek a nic neodebere. Vydává src=history a volitelné sub_sport/distance_m. Odebrání prefixu s pending_act_count nastává v pozdější HTTP 200/201 větvi společně s metrikovou dávkou. [Vážený rozpočet a potvrzení](garmin-sber-fronta-kurzory.md#rozpocet-davky) nejsou počet nově zapsaných aktivit na serveru.

<a id="temporal-brany"></a>
## Pořadí časového cyklu a brány odesílání

**CALC-GARMIN-BACKGROUND-TEMPORAL-GATE** začíná lokálními kroky ještě před kontrolou přístupu:

```mermaid
flowchart TD
    T["Systémová časová událost"] --> C["Začátek, baterie, recovery, sběr do front"]
    C --> P{"Párovací request/busy?"}
    P -->|Ano| X["Předat dokončení párování nebo ukončit"]
    P -->|Ne| J["Token, staré is_sending, repair marker"]
    J -->|Repair a kontrola ještě nepovolena| X
    J -->|Povolená opravná kontrola| G["Pouze pokus GET current"]
    J -->|Běžný přístup| S["Vybrat aktivity/vzorky a posoudit odklad"]
    S -->|Dávka k odeslání| B["Pending počty a POST batch"]
    S -->|Prázdno nebo odklad| G
    B --> R["Vyhodnocení odpovědi, případně přiložené current"]
    R -->|Ještě se má zkusit current| G
    R -->|Pokus o current už označen| E["Ukončení cyklu"]
```

Last_bg_run je čas začátku této cesty. Sběr má recovery režimy: skip 1 přeskočí vše, skip 2 pouze aktivity. Poté může background vyzvedávat platný párovací kód, ale nový init bez kódu nezakládá. Opravný marker běžný batch blokuje; jednou za příslušné šestihodinové okno se smí zkusit samostatný kontrolní current.

Příznak is_sending se před blokující kontrolou zkouší uvolnit při odstupu od last_sync **větším než** 240 s nebo od last_send_attempt **nejméně** 240 s. Tyto dvě hranice nejsou stejné. Čtení nemají všeobecnou typovou a výjimkovou ochranu. První tokenová kontrola této velké metody není úplná JWT validace; samostatná current cesta navíc vyžaduje neprázdný String.

<a id="odklad-batch"></a>
## Kdy se malá dávka odloží a co se přesto děje

**CALC-GARMIN-BACKGROUND-DEFER** dovolí odklad pouze bez aktivit, s neprázdným snapshotem vzorků a jeho číselným počtem menším než batch_limit. Dále vyžaduje známý nepředsunutý čas posledního pokusu se stářím pod 540 s, známou last_send_ok a žádnou novější číselnou chybovou stopu. Přesná hranice 540 s odklad nedovoluje.

Zvláštní podmínka se týká přikládaného current v batch odpovědi. Pokud jeho poslední stopa není v budoucnosti a je stará nejvýše 1200 s včetně, odklad se **zakáže**. Fungující cesta s přiloženými údaji tak zůstává v běžném rytmu přenosu. Není to obecný dvacetiminutový zákaz sítě.

Odložený batch neznamená, že se vypne celý cyklus. _endCycle může dál požádat o samostatný current. Počet requestů a spotřeba jsou proto závislé na konkrétní cestě; tento přezkum není nové měření energie nebo BLE spojení.

<a id="batch-odpoved"></a>
## Batch odpověď: fronty, kurzory a přiložené current

**CALC-GARMIN-BACKGROUND-BATCH-RESPONSE** nejprve uvolní is_sending a až potom testuje zachycenou generaci. Pokud generace nevyhoví, ukončí tuto větev. Při HTTP 200/201 má postup tento:

1. Převezme uložené pending počty pro odebrání prefixů obou front a zkusí zvýšit batch_limit.
2. Případná číselná odmítnutí sečte do samostatné diagnostiky; odebrání prefixu se neomezuje jen na accepted.
3. Převezme serverové kurzory a zapíše last_sync.
4. Je-li current Dictionary, zkusí uložit jeho obsah, publikovat complication a poznamenat background/piggyback stopu i currentTried.
5. Poznamená last_send_ok a naváže ukončení se stavem ok.

První úklid nevyžaduje, aby celé tělo bylo mapou. Nejde o transakci front, kurzorů a displeje. Current.store vrací Void a některá storage selhání zapisuje jako vlastní chybu bez vyhození; nevyhozený návrat proto sám nepotvrzuje všechny kritické položky. Příznak currentTried vyjadřuje cestu/pokus, nikoli garantovanou čerstvou cache. [Kritické zápisy current](garmin-current-cache.md#casova-brana) mají samostatná pravidla.

<a id="current-a-ukonceni"></a>
## Samostatný current a ukončení cyklu

**CALC-GARMIN-BACKGROUND-CURRENT-EXIT** používá _currentTried, aby se o následný GET v témže cyklu nepokoušela opakovaně. Flag nastaví už před _fetchCurrent. Ta kontroluje párovací busy, neprázdný tokenový String a repair marker s výjimkou povoleného recheck. Potom zachytí generaci a předá asynchronní GET `/api/v1/garmin-ciq/current`.

Callback nejprve zkusí Current.store s jeho vlastní generační ochranou. Nemá před celou další větví svůj samostatný genOk návrat. Při raw 200/204 ještě poznamená background fetch a publikuje complication. To může nastat i tehdy, když store odmítlo generaci nebo tiše zaznamenalo problém zápisu. Tato stopa je proto něco jiného než úspěšně dokončené všechny kritické zápisy; zde nebyl vykonán skutečný souběh zařízení.

_exit zkouší odstranit stage a nastaví _exited ještě před Background.exit v catch. Další stejné ukončení už API znovu nezkusí. Některé operace, například publikování v current callbacku, jsou mimo místní catch a mohou pozdější krok přeskočit. Samotný diagram tedy není slib bezvýjimečného dokončení. Význam [Background API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Background.html) se posuzuje společně s konkrétními projektovými větvemi.

<a id="chyby-a-casy"></a>
## Chybové větve a co znamenají časy

**CALC-GARMIN-BACKGROUND-ERROR-STATUS** při neúspěšném batch nejprve zkouší zapsat kód a čas. Při -102 zmenší dávku a může dál zkusit current. Při 401 nastaví potřebu párování a čas odmítnutí a ukončí přímo. Také -104/-300/-101 ukončují přímo; ostatní chybové výsledky mohou navázat GET current. Tato tabulka popisuje rozhodnutí klienta, nikoli nově diagnostikovanou příčinu konkrétního výpadku.

| Stopa | Co dokládá ve zdroji |
|---|---|
| last_bg_run | Zahájení temporal cesty, ještě před sběrem a sítí. |
| last_send_attempt | Připravený batch pokus před předáním síťovému API. |
| last_sync | Vstup do větve batch HTTP 200/201. |
| last_send_ok | Překonání přenosové chyby; zapisuje se také při obou null snapshotech bez nového batch. |
| current fetched | Podle vlastních pravidel Current; nelze jej nahradit raw HTTP nebo markerem currentTried. |
| background fetch / attached | Samostatné diagnostické stopy volané v příslušné cestě, s výše popsanými mezemi. |

Oba null snapshoty mohou znamenat i zachycenou chybu jejich přípravy, ne pouze skutečnou prázdnotu. Last_send_ok proto není univerzální síťová doručenka. Výsledný exitStatus navíc může zůstat chybovým stavem batch i po následujícím úspěšném current. Čtení jedné souhrnné značky nevysvětlí celý cyklus.

## Ověření a návaznosti

Celé Activities i Background byly přečtené spolu s konkrétními závislostmi. Odkazy na primární Garmin SDK upřesňují typy a systémový kontext; nejsou novým spuštěním scheduleru nebo důkazem 29denní úplnosti. Neproběhl build, native runtime, skutečné aktivity/historie/storage/token/síť/zařízení, měření energie nebo klinické převzetí. [Důkazní rozsah](../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024) · [Reference všech 45 deklarací](../reference/garmin/aktivity-pozadi.md).

[Čtenář diagnostických stop](garmin-diagnostika-sonda.md) převádí zdejší časy a počty na stránky Spojení/Naposledy/Chyby/Aktivity. Absence zobrazené stopy neznamená ověřené dokončení každé operace.
