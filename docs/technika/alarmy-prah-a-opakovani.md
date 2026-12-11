# Prahový alarm, jeho opakování a text oznámení

**Výpočtová identita:** `CALC-ALARM-LOW-REPEAT` — Opakování nízkého prahového alarmu po nejméně 15 minutách při dalším přípustném měření.

[Technika](README.md) · [Uživatelská upozornění](../uzivatel/upozorneni.md) · [Pravidla a meze](../medicina/alarmy.md) · [Reference cesty](../reference/mobile/alarm-prah-a-opakovani.md) · [Reference textů](../reference/mobile/texty-alarmu.md)

**ID:** MOD-MOBILE-ALARM-TEXT-AND-REPEAT. Vlastník: mobil / alarmová cesta. Platnost: [dokumentovaný snímek](../zmeny/vydani.md), přezkum 23. října. Následující popis rozlišuje vyhodnocení programu, pokus předat oznámení a skutečné upozornění člověka. Izolované ověření neprokazuje zvuk ani dostupnost senzoru na konkrétním Androidu.

## Cesta jednoho měření

```mermaid
flowchart TD
    A[Vybrané CGM měření] --> B[Technický cyklus a heartbeat]
    B --> C{Novější čas zdroje a přípustné stáří?}
    C -- ne --> X[Konec bez prahového posouzení]
    C -- ano --> D[První hodnota nebo překročení prahu]
    D --> E[Samostatná podmínka opakování nízkého alarmu]
    E --> F[Uložení předchozí hodnoty]
    F --> G[Výzva k záznamu léčby, trendy a riziková hodina]
    D --> H[Krátká deduplikace alarmu]
    E --> H
    H --> I[Uložení času pokusu a hodnoty]
    I --> J[Český text a předání pluginu]
    J --> K[Místní historie]
```

Před výpočtem se již musí vybrat zdroj; `checkGlucoseAlarm` preference zdrojů nevyhodnocuje. Zdroj odděluje klíč posledního přijatého měření a předchozí hodnoty. Rozhodnutí má být stejné při volání z popředí nebo pozadí, ale samotné použití stejné metody není důkazem nepřerušeného běhu všech těchto cest.

Časované čtení musí být přísně novější než dřívější čas téhož zdroje a nesmí být v budoucnosti. Duplicita skončí ještě před podmínkou opakování. Následuje max-age brána podle nastavené ztráty signálu s porovnáním v celých minutách. Čas nové brány se uloží už před tímto posouzením. Bez timestampu se hlavní časová brána přeskočí, ale nové opakování nízkého alarmu čas vyžaduje.

## První hodnota, překročení a trvající nízká hodnota

První použitelná hodnota na/pod nízkým nebo na/nad vysokým prahem může vyvolat alarm. Další překročení je pro low předchozí>práh a aktuální≤práh, pro high předchozí<práh a aktuální≥práh. Tyto větve zůstaly zachované.

Navíc je samostatné opakování **nízkého prahového alarmu**. Není to nový timer; posoudí se při dalším přijatém měření. Když nový bod nepřijde nebo neprojde branami, samotné uplynutí 15 minut alarm nevyvolá. Trvale vysoká hodnota nemá tuto opakovací větev. Výzva k záznamu léčby, rychlé/běžné trendy a další upozornění mají vlastní podmínky.

| Podmínka čistého lowAlarmRepeatDue | Přesné chování |
|---|---|
| Čas měření chybí | false |
| Čas je více než 60s v budoucnosti | false; celý časovaný průchod už dříve odmítá každou budoucnost |
| Stáří je více než 15min v milisekundách | false; rovnost 15min projde |
| Předchozí hodnota chybí | false; první hodnotu řeší jiná větev |
| Předchozí nebo současná hodnota je nad prahem | false; rovnost prahu projde |
| Nikdy není uložen kladný čas předchozího oznámení | false |
| Od předchozího pokusu uplynulo nejméně 15min | true |
| Uložený čas je více než 15min v budoucnosti | true jen v tomto helperu; následné brány mohou alarm stále potlačit |

Volající musí mít zapnutý nízký alarm. Před čtením společného posledního času při hodnotě≤prahu provede reload předvoleb. Používá stejný klíč `bgcgm_alarm_shown_low_ts` jako první překročení. Nejde o nové nastavení uživatele; interval i maximální stáří jsou pevně 15 minut.

Příklad se syntetickým prahem 4,0: předchozí 4,6→4,0 vyvolá první alarm. Za 5 minut nové 3,6 ještě nevyvolá opakování. Při novém platném měření 3,6 po 15 minutách již ano. Když po 15 minutách nové platné měření nepřijde, opakování nenastane; samotné uplynutí 15 minut alarm nevyvolá. Po návratu nad práh další pokles může znovu být překročením; jeho posouzení nezávisí na dokončení 15 minut opakování, stále však platí krátké potlačení duplicit.

## Deduplikace a čas pokusu nejsou potvrzení zvuku

`_fireThresholdAlarm` má 90sekundové okno stejného směru společné napříč zdroji. Ve stejném okně skončí, není-li aktuální hodnota horší: low musí být nižší, high vyšší, aby jej tato brána pustila. Zápis posledního času a hodnoty probíhá **před** pokusem o zobrazení. Selhání pluginu tedy může ponechat nové razítko bez historie a bez oznámení. Následující opakování čte právě toto razítko; nelze mu dávat význam „uživatel alarm slyšel“.

Nízký prahový alarm i jeho opakování mají ID2, vybraný nízký kanál včetně podporované volby Nerušit a kategorii alarm. Do historie se jejich typ připíná na cgm_alarm_low, i když fyzický kanál má jiný bypass identifikátor. Vysoký prahový alarm má ID1 a nemá tuto zvláštní kategorii. Kategorie a předaná důležitost jsou vlastnosti požadavku; skutečné chování systému se musí ověřit na zařízení.

### Souběh a posun hodin

Sekvenční volání dvou zdrojů vidí aktualizovaný společný čas a v syntetické kontrole vytvořilo jedno oznámení. **Reload není atomické uzamčení.** Dva průchody se samostatnými pamětmi předvoleb mohou oba přečíst starý stav a oba následně oznámení předat. Kontrola s dvěma simulovanými pamětmi a výslovnou bariérou po načtení vytvořila dva požadavky na stejné ID. To je FIND-D3-641; nedokládá četnost ani zvuk skutečného Androidu, vyvrací však bezpodmínečné tvrzení, že samotný sdílený klíč zaručuje nejvýše jedno souběžné odeslání.

Také true z čisté podmínky při času posledního pokusu více než 15minut v budoucnosti není celkové povolení. Původní 90sekundový filtr používá i záporný rozdíl nyní−poslední a při stejné hodnotě může skončit. Syntetický průchod s budoucím razítkem o16minut měl helper=true, ale žádné nové prahové oznámení (FIND-D3-642). Další cestu mohou navíc zastavit per-source časové značky. Příručka proto neslibuje automatické zotavení všech bran pouhým tímto helperem.

## Texty, stáří a česká čísla

Čistý texty_alarmu.dart neobsahuje podmínky spuštění, časovač ani kanálové oprávnění. Glykémii formátuje na jednu desetinu s čárkou, rychlost na dvě. Titulky běžného růstu/poklesu obsahují skutečně předaný práh; samotný helper neověřuje znaménko nebo čerstvost.

| Místo | Současný význam textu |
|---|---|
| Nízký/vysoký práh | Aktuální hodnota 3,6 mmol/L a v závorce práh 4,0 |
| Běžný růst/pokles | Práh je v titulku, aktuální glykémie v těle |
| Rychlá změna | Navíc podepsaná rychlost v /min, s čárkou |
| Výzva k záznamu léčby | Popředí i pozadí používají stejný český text s vykáním |
| Riziková hodina a kontrola po jídle | Číselná CGM je s čárkou; chybějící CGM se v kontrolním těle vynechá |
| Skóre rizika z pozadí | Při známém cgm_age_min≥5 se přidá celé zaokrouhlené stáří; údaj mění text, nikoli bránu odeslání |

Bez údaje o stáří nebo při hodnotě<5min se dovětek nezobrazí. Jeho nepřítomnost proto nedokládá čerstvost. Pevné věty zůstávají české; tyto sestavovače nevybírají jazyk z aplikace. Textové výroky typu „Toto není lékařský nástroj“ jsou doslovným obsahem oznámení, nikoli regulatorním závěrem této dokumentace.

## Názvy kanálů a Android

Čtyři mapované kanály mají jména Monitorování glykémie, Vysoká glykémie — alarm, Nízká glykémie — alarm a Ztráta signálu. Identifikátory se touto změnou nemění. Neznámý identifikátor má při záložním založení jako jméno sám sebe. NotificationService má také české popisky obecného glucose_alerts a připomínky tlaku.

Android dovoluje dodatečně měnit uživatelský název a popis kanálu. Po založení řídí jeho rušivé a zvukové chování uživatelská nastavení; samotné přejmenování není novým povolením nebo obnovením zvuku. [Android Developers: Create and manage notification channels](https://developer.android.com/develop/ui/compose/notifications/channels), oddíly úvod a Create a notification channel, ověřeno 23. října 2026 (SOURCE-TECH-ANDROID-CHANNELS). Skutečné převzetí přejmenování na již instalovaném telefonu nebylo tímto během provedeno.

## Rozsah převzetí

Nových 66 kontrol tvoří deset porovnání AST dosavadních částí a56 vykonaných syntetických případů. Vykonány byly čisté texty, osm vybraných metod alarmové cesty a skutečná metoda výzvy v popředí s jejím cooldownem. Čas byl pevně zadaný; předvolby, plugin, místní historie, DND helper a heartbeat byly výslovné náhrady. Neproběhl Flutter render, skutečný Android, příjem ze senzoru, WorkManager, procesní restart, skutečná synchronizace předvoleb, zvuk nebo klinické převzetí.

Soubor NotificationService má všech 17 definic porovnaných a zachovává starší důkazy. Texty mají nově 17 karet. Z BackgroundCgmService je s novými devíti kartami popsaných 18 ze 132 definic; start, celá síťová smyčka a dalších 114 definic zůstávají samostatnou prací. [Podrobná evidence](../vyvoj/overeni-dokumentace.md#overeni-alarmy-texty-opakovani-20261023).
