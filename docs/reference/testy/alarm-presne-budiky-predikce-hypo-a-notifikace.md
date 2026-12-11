# Testy alarmů: přesné budíky, predikce hypo a notifikace bez tlačítek

**Vlastník oblasti:** vývoj / testy přesného budíku a smyčky jako pojistky, predikčního upozornění na hypo, převodu a přihlášení LibreLinkUp, syntetického zdroje CGM, hlášení stavu dohledu a notifikací a připomínek bez akčních tlačítek.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `libre_z5_relogin_vypadek_site_2026_10_01_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru na disku | Řádky |
|---|---|---:|
| `mobile/test/core/services/exact_alarm_belt_and_braces_test.dart` | `61a276922422136f5387c6f77deef93738dc0adc5b00b62a026e11266449501c` | 428 |
| `mobile/test/core/services/hypo_prediction_alert_test.dart` | `1e357910f687751c8d14d893c7bff1038af2b2c8cffd76e76e4a96ebb4acae56` | 204 |
| `mobile/test/core/services/libre_link_up_glucose_parser_test.dart` | `8a3e9c682fe4eb3fd09c0f009e6d97bce114b60d40bbe014cfcced78893456ec` | 52 |
| `mobile/test/core/services/libre_z5_relogin_vypadek_site_2026_10_01_test.dart` | `f20ebf321617af427d85d087604af694a1bd039d6f3221decc47676a10a16f17` | 163 |
| `mobile/test/core/services/mock_cgm_service_test.dart` | `d4341e130fc70d1bf077103a87b2334fee29a245fad88d4b52680b1eb165f274` | 237 |
| `mobile/test/core/services/monitor_heartbeat_stale_state_test.dart` | `c2dd1bdcc66f36867361f5e7ad5e37362555250780042cfab3529d38548a23ea` | 376 |
| `mobile/test/core/services/notification_rearm_test.dart` | `5a9a71876f4d1472aefa4117bf91a465c671f2832e9c38725937fe05848912c2` | 768 |
| `mobile/test/core/services/notifikace_bez_tlacitek_2026_09_2x_test.dart` | `421ef351f20c694eb2a0c49f101dcd89d824d215034934653b357efa4e30c63d` | 814 |

Soubor `notifikace_bez_tlacitek_2026_09_2x_test.dart` má na disku konce řádků CRLF; po normalizaci na LF (tvar blobu HEAD) má SHA-256 `a9ea4af1abc4b1571a362eaad2cb6f236c618d71f5316ffe0e434b2d56c6e6df`.

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Přesné budíky](../../technika/presne-budiky.md) · [Denní připomínka: stav](../../technika/denni-pripominka-stav.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md) · [Testy glykémie, statistik a hypo rizika](alarm-glykemie-statistiky-hypo-riziko-a-libre.md) · [Testy nočního vzorce, archivu a souhlasů](alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md) · [Testy výsledku upozornění, Nerušit a prioritního senzoru](alarm-vysledek-upozorneni-dnd-a-prioritni-senzor.md) · [Testy priority zdrojů, relace CGM a cooldownu trendu](alarm-priorita-zdroju-relace-cgm-a-cooldown-trendu.md)

Osm mobilních testových modulů pokrývá přesný budík OS jako primární cestu připomínek se smyčkou na pozadí jako pojistkou (deduplikace, grace okno, souběh instancí, restart telefonu), predikční upozornění na hypo bez vymyšleného čísla a gramáže, převod hodnoty LibreLinkUp na mmol/l, odklad opakovaného přihlášení LibreLinkUp po výpadku sítě, syntetický zdroj CGM a jeho statistiky, hlášení stavu monitoringu a režimu Nerušit do dohledu („nevím“ místo `false`) a notifikace a připomínky bez akčních tlačítek. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 247 evidovaných identit: 131 terminálních test cases, 57 vlastních pomocných definic (třídy na oko s členy, helpery a lokální funkce), 44 registračních kořenů (osm `main`, jejich skupiny a lifecycle `setUp` a `tearDown`) a 15 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (vstup LibreLinkUp v modulu 3 i v mg/dL), rychlost změny v mmol/l za minutu, čas jako pevný okamžik `DateTime` v místním čase nebo skutečné hodiny `DateTime.now()` podle testu, časy tepu v milisekundách epochy. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (predikční upozornění na hypo, hlášení stavu Nerušit a monitoringu do dohledu, doručení připomínky budíkem nebo smyčkou, klepnutí na alarm glykémie) stránka jen popisuje; prahy, grace okno, intervaly tepu, odklady ani gramáž nehodnotí.

- [CALC-ALARM](../../medicina/alarmy.md) — predikční upozornění na hypo (modul 2); žádný test zde alarm nespouští ani nedoručuje.
- [CALC-EXACT-ALARM-CLAIM](../../technika/presne-budiky.md), [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md) a [CALC-EXACT-ALARM-SPEC](../../technika/presne-budiky.md) — nárok na jedno zobrazení, markery nasazení a obsah oznámení (moduly 1, 7 a 8).
- [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md) a [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md) — série budíků denní připomínky dávky, dorovnání doručení, staré příznaky, doručení smyčkou a obsah (moduly 1, 7 a 8). Připomínka dávku neurčuje.
- [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md), [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md) a [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md) — obsah a plán tepu dohledu a stav režimu Nerušit (modul 6).
- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) a [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md) — převod hodnoty LibreLinkUp a opakované přihlášení (moduly 3 a 4).
- [CALC-SYNTHETIC-CGM-WAVE](../../technika/synteticky-cgm-a-sdilene-typy.md), [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md), [CALC-DASH-TREND](../../medicina/zobrazeni-prehledu.md) a [CALC-DASH-TIR](../../medicina/zobrazeni-prehledu.md) — syntetický zdroj CGM, zóny, trend a TIR (modul 5).
- [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md), [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md), [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md), [CALC-BP-REMINDER-ANCHOR-TIME](../../technika/pripominky-zivotni-cyklus.md), [CALC-PEN-STOCK-REMINDER-GATES](../../technika/pripominky-zivotni-cyklus.md) a [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md) — klepnutí na notifikaci, pizza připomínka, připomínka tlaku, náplň a jehla a dluh odečtu (modul 8).

Případy, které kontrolují jen text zdroje, klíč preference, stav rozhodnutí o monitoringu nebo text chyby, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých incidentů a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `exact_alarm_belt_and_braces_test.dart`

**Zdroj:** `mobile/test/core/services/exact_alarm_belt_and_braces_test.dart`

Mobilní modul (N-ALARM, 7. 8. 2026; dokumentační komentář `main`: „opasek i kšandy“) hlídá, že přesný budík OS je primární cesta a smyčka na pozadí pojistka: když budík doručil, smyčka nic nezobrazí; když selhal, doručí smyčka; v grace okně smyčka počká; při souběhu instancí vznikne právě jedna notifikace. Skupina 1 to zkouší na frontě [`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5) ([`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518), [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70)), skupina 2 na denní připomínce dávky [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e), [`InsulinDoseReminderService.dayKey`](../mobile/denni-pripominka-plan.md#symbol-6d28a082e63e4261) a [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b). Marker nasazení čte přes `ExactAlarmScheduler.armedPrefix` a [`ExactAlarmScheduler.isArmedFor`](../mobile/presne-budiky.md#symbol-5ed04e2dffbf7e2d), grace okno přes `ExactAlarmScheduler.fallbackGrace` ([`ExactAlarmScheduler`](../mobile/presne-budiky.md#symbol-02587c311e8d26a4)); hodnotu grace okna test neuvádí. Brána notifikací na oko `_FakeGateway` implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db). `SharedPreferences` jsou v paměti; druhou instanci „jako isolát“ nad týmiž daty dává `secondIsolatePrefs`. Glykémii ani alarm glykémie modul nepoužívá; jde o připomínky (pizza efekt a denní dávka).

### Dohledatelné test cases

<a id="symbol-f765cea890da4f1f"></a>
#### 1. Budík doručil: smyčka nic nezobrazí ani při dalším cyklu

**ID:** `SYMBOL-f765cea890da4f1f` · **Volání:** ř. 49 · **Callback:** `49–74` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `budík doručil → smyčka jen dopíše historii, nic nezobrazí`

**Příprava:** `enqueueOne()` (brána smí plánovat) zařadí položku `id: 30`; `gw.simulateAlarmFired(30)` napodobí vystřelení budíku. Potom [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70) v čase `fireAt` + 30 minut a znovu v `fireAt` + 2 hodiny.

**Požadovaný assert contract:** Po zařazení `gw.scheduled` obsahuje klíč 30 (důvod aserce: budík se nasadil). Po prvním `drain` je `gw.shown` prázdné a `gw.deliveredByAlarm` je `<int>[30]`; po druhém `drain` je `gw.shown` stále prázdné.

**Meze:** Název mluví o dopsání historie; historii test nekontroluje (druhý poziční argument `drain` je `null`, jeho význam se zde nečetl). `deliveredByAlarm` plní sám fake, ne testovaná fronta. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-797331848b8d2884"></a>
#### 2. Bez oprávnění k budíku se marker nezapíše a doručí smyčka

**ID:** `SYMBOL-797331848b8d2884` · **Volání:** ř. 76 · **Callback:** `76–94` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `budík se nenasadil (bez oprávnění) → doručí smyčka`

**Příprava:** `enqueueOne(canSchedule: false)`; potom `drain` v čase `fireAt` + 1 sekunda.

**Požadovaný assert contract:** Klíč `${ExactAlarmScheduler.armedPrefix}30` v prefs je `null` (důvod: bez budíku se marker nesmí zapsat); po `drain` je `gw.shown` `<int>[30]`.

**Meze:** Komentář „BEZ budíku se nečeká ani vteřinu“ test dokládá jen jedním okamžikem 1 s po termínu; srovnání se stavem před opravou nedělá. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-2a34a257918433ca"></a>
#### 3. Budík nasazený, ale nevystřelil: po grace doručí smyčka

**ID:** `SYMBOL-2a34a257918433ca` · **Volání:** ř. 96 · **Callback:** `97–113` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `budík nasazený, ale nevystřelil (OEM) → po grace doručí smyčka`

**Příprava:** `enqueueOne()`; budík zůstává v `gw.scheduled`. `drain` v čase `fireAt` + `ExactAlarmScheduler.fallbackGrace` + 1 sekunda.

**Požadovaný assert contract:** `gw.scheduled` obsahuje 30 a po `drain` je `gw.shown` `<int>[30]` (důvod: ticho je horší než duplikát).

**Meze:** Hodnotu `fallbackGrace` test neuvádí; že čas leží uvnitř nebo za grace oknem, je předpoklad testu. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-505eec58d443a2e1"></a>
#### 4. V grace okně smyčka počká a položka zůstane ve frontě

**ID:** `SYMBOL-505eec58d443a2e1` · **Volání:** ř. 115 · **Callback:** `115–132` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `v grace okně smyčka počká a nechá přednost budíku`

**Příprava:** `enqueueOne()`; `drain` v čase `fireAt` + 30 sekund.

**Požadovaný assert contract:** `gw.shown` je prázdné a text fronty v prefs (`ScheduledNotificationQueue.kQueueKey`) obsahuje `"id":30`.

**Meze:** Hodnotu `fallbackGrace` test neuvádí; že čas leží uvnitř nebo za grace oknem, je předpoklad testu. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-1be5e0bf68cd40cd"></a>
#### 5. Nezjistitelné budíky: smyčka raději doručí (fail-open)

**ID:** `SYMBOL-1be5e0bf68cd40cd` · **Volání:** ř. 134 · **Callback:** `134–147` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `fail-open: nezjistitelné budíky → smyčka raději doručí`

**Příprava:** `enqueueOne()`; `gw.pendingUnknown = true` (komentář: platform channel selhal); `drain` v čase `fireAt` + 30 minut.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]`.

**Meze:** Selhání kanálu napodobuje jen fake: `pendingAlarmIds` vrátí `null`. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-6bd5dc463185f2b1"></a>
#### 6. Souběh instancí prefs: právě jedna notifikace

**ID:** `SYMBOL-6bd5dc463185f2b1` · **Volání:** ř. 149 · **Callback:** `149–168` · **Skupina:** [`main.@group:1`](#symbol-d98c0de94d1790a1) · **Původní název:** `souběh dvou isolatů → právě JEDNA notifikace`

**Příprava:** `enqueueOne(canSchedule: false)` (komentář: bez budíku by fírly budík i smyčka); `prefsA` z `getInstance()`, `prefsB` ze `secondIsolatePrefs()`, `prefsA.reload()` a `prefsB.reload()`; nové brány `gwA` a `gwB`; `Future.wait` s voláním `drain` pro každou instanci v čase `fireAt` + 1 minuta.

**Požadovaný assert contract:** Součet `gwA.shown.length + gwB.shown.length` je 1.

**Meze:** Souběh je simulovaný v jednom isolátu přes `Future.wait`, ne skutečnými isoláty. Která brána notifikaci ukáže, se nekontroluje. Vazba: [CALC-EXACT-ALARM-CLAIM](../../technika/presne-budiky.md).

<a id="symbol-20044d32336c814b"></a>
#### 7. ensureAlarmArmed nasadí budík na dnešek, dokud čas nenastal

**ID:** `SYMBOL-20044d32336c814b` · **Volání:** ř. 185 · **Callback:** `186–203` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `ensureAlarmArmed nasadí budík na dnešek, dokud čas nenastal`

**Příprava:** `enabledPrefs()`; nová `_FakeGateway`; [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) v čase 7. 8. 2026 6:30.

**Požadovaný assert contract:** `gw.scheduled[InsulinDoseReminderService.notifId]` je `at8` (7. 8. 2026 8:00) a [`ExactAlarmScheduler.isArmedFor`](../mobile/presne-budiky.md#symbol-5ed04e2dffbf7e2d) pro `notifId` a `at8.millisecondsSinceEpoch` vrátí `true`.

**Meze:** Následné výskyty série se tu nekontrolují. Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-66fe1c0bbc3e31e9"></a>
#### 8. Po dnešním cinknutí se budík posune na zítřek

**ID:** `SYMBOL-66fe1c0bbc3e31e9` · **Volání:** ř. 205 · **Callback:** `205–221` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `po dnešním cinknutí se budík posune na zítřek`

**Příprava:** `enabledPrefs()`; `kLastFiredDate` = [`InsulinDoseReminderService.dayKey`](../mobile/denni-pripominka-plan.md#symbol-6d28a082e63e4261)(`at8`); `ensureAlarmArmed` v čase `at8` + 5 minut.

**Požadovaný assert contract:** `gw.scheduled[notifId]` je `at8` + 1 den.

**Meze:** Jen primární výskyt. Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-04398797d2528333"></a>
#### 9. Budík doručil: smyčka mlčí, ale den označí za vyřízený a nasadí zítřek

**ID:** `SYMBOL-04398797d2528333` · **Volání:** ř. 223 · **Callback:** `223–249` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `budík doručil → smyčka mlčí, ale den označí za vyřízený`

**Příprava:** `ensureAlarmArmed` v 6:30; `gw.simulateAlarmFired(notifId)`; [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b) v čase `at8` + 30 minut.

**Požadovaný assert contract:** `gw.shown` je prázdné (důvod: žádný duplikát k budíku); `kLastFiredDate` je `dayKey(at8)`; `gw.scheduled[notifId]` je `at8` + 1 den (komentář: rovnou je nasazený budík na zítřek).

**Meze:** Zda se zítřek nasadil voláním smyčky, nebo už předtím, test nerozlišuje; kontroluje stav po volání. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md), [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md).

<a id="symbol-d58a7f9ab4f003ce"></a>
#### 10. Budík selhal: doručí smyčka bez čekání na grace

**ID:** `SYMBOL-d58a7f9ab4f003ce` · **Volání:** ř. 251 · **Callback:** `251–266` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `budík selhal → doručí smyčka (a nečeká na grace)`

**Příprava:** `enabledPrefs()`; `_FakeGateway(canSchedule: false)`; `checkDailyDoseReminderForTest` v čase `at8` + 30 sekund.

**Požadovaný assert contract:** `gw.shown` je `<int>[InsulinDoseReminderService.notifId]` a `kLastFiredDate` je `dayKey(at8)`.

**Meze:** Že 30 s leží uvnitř grace okna, je předpoklad názvu; hodnotu `fallbackGrace` test neuvádí. Bez volání `ensureAlarmArmed`. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-9abbd2b37d76ecdf"></a>
#### 11. Budík nasazený, ale nevystřelil: v grace mlčí, po grace doručí smyčka

**ID:** `SYMBOL-9abbd2b37d76ecdf` · **Volání:** ř. 268 · **Callback:** `268–298` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `budík nasazený, ale nevystřelil → po grace doručí smyčka`

**Příprava:** `ensureAlarmArmed` v 6:30; `checkDailyDoseReminderForTest` v čase `at8` + 1 minuta; potom znovu v čase `at8` + `fallbackGrace` + 1 sekunda.

**Požadovaný assert contract:** Po prvním volání je `gw.shown` prázdné a `kLastFiredDate` je `null`; po druhém je `gw.shown` `<int>[notifId]`.

**Meze:** Hodnotu `fallbackGrace` test neuvádí; že čas leží uvnitř nebo za grace oknem, je předpoklad testu. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md), [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md).

<a id="symbol-eeaab42a085caaa5"></a>
#### 12. Opakované cykly téhož dne cinknou právě jednou

**ID:** `SYMBOL-eeaab42a085caaa5` · **Volání:** ř. 300 · **Callback:** `300–311` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `opakované cykly téhož dne cinknou právě jednou`

**Příprava:** `enabledPrefs()`; `_FakeGateway(canSchedule: false)`; smyčka 5 volání `checkDailyDoseReminderForTest` v časech `at8` + `5 * i` minut.

**Požadovaný assert contract:** `gw.shown.length` je 1.

**Meze:** Kontroluje jen počet zobrazení, ne marker dne. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-5303e00094fcb51d"></a>
#### 13. Souběh instancí prefs: právě jedna připomínka

**ID:** `SYMBOL-5303e00094fcb51d` · **Volání:** ř. 313 · **Callback:** `313–332` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `souběh dvou isolatů → právě JEDNA připomínka`

**Příprava:** `enabledPrefs()`; `prefsA` z `getInstance()`, `prefsB` ze `secondIsolatePrefs()`, `prefsA.reload()` a `prefsB.reload()`; `gwA` a `gwB` s `canSchedule: false`; `Future.wait` s voláním `checkDailyDoseReminderForTest` pro každou instanci v čase `at8` + 1 minuta.

**Požadovaný assert contract:** Součet `gwA.shown.length + gwB.shown.length` je 1.

**Meze:** Souběh v jednom isolátu přes `Future.wait`, ne skutečné isoláty. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-11cab8b9e8142b82"></a>
#### 14. Selhalo-li zobrazení, den se neoznačí a další cyklus to zkusí znovu

**ID:** `SYMBOL-11cab8b9e8142b82` · **Volání:** ř. 334 · **Callback:** `335–357` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `selhalo-li zobrazení, den se NEoznačí a příští cyklus to zkusí znovu`

**Příprava:** `_FakeGateway(canSchedule: false)` s `showThrows = true`; `checkDailyDoseReminderForTest` v čase `at8` + 1 minuta; potom `showThrows = false` a znovu v čase `at8` + 6 minut.

**Požadovaný assert contract:** Po prvním volání je `kLastFiredDate` `null` (důvod: marker se musí vrátit zpět, ticho je horší než duplikát); po druhém je `gw.shown` `<int>[notifId]`.

**Meze:** Test počítá s tím, že první volání výjimku z `show` nepropustí (jinak by případ skončil chybou); výslovně to nekontroluje. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-9db50e9978e2f39b"></a>
#### 15. Vypnutá připomínka nic nezobrazí ani nenaplánuje

**ID:** `SYMBOL-9db50e9978e2f39b` · **Volání:** ř. 359 · **Callback:** `359–370` · **Skupina:** [`main.@group:2`](#symbol-007aae0353da0050) · **Původní název:** `vypnutá připomínka nefíruje nic`

**Příprava:** Prefs jen s `kEnabled = false`; `checkDailyDoseReminderForTest` v čase `at8` + 3 hodiny.

**Požadovaný assert contract:** `gw.shown` i `gw.scheduled` jsou prázdné.

**Meze:** Jen jeden okamžik. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-c6027f2746998520"></a>
#### `main`

**ID:** `SYMBOL-c6027f2746998520` · **Umístění:** `9–372` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 2 skupiny a definuje lokální funkci [`main.secondIsolatePrefs`](#symbol-efdd8602730e8e00); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Dokumentační komentář (ř. 9–16) vyjmenovává hlídané vlastnosti: budík doručil a smyčka mlčí, budík selhal a smyčka doručí, grace okno a souběh isolatů s právě jednou notifikací.

<a id="symbol-463e62a5dc433ca1"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-463e62a5dc433ca1` · **Volání:** ř. 20 · **Umístění:** `20–23` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences` a `SharedPreferences.resetStatic()`.

<a id="symbol-efdd8602730e8e00"></a>
#### `main.secondIsolatePrefs`

**ID:** `SYMBOL-efdd8602730e8e00` · **Umístění:** `27–30` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-c6027f2746998520)

Asynchronní lokální funkce. Dokumentační komentář (ř. 25–26): druhá instance „jako isolát“ nad týmž úložištěm, s vlastní cache a společnými daty jako FGS a hlavní isolát. Kód zavolá `SharedPreferences.resetStatic()` a vrátí novou instanci `getInstance()`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 6, 13).

<a id="symbol-d98c0de94d1790a1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d98c0de94d1790a1` · **Volání:** ř. 32 · **Umístění:** `32–169` · **Role:** registrační kořen

Skupina `ScheduledNotificationQueue — budík × smyčka` registruje 6 případů (č. 1, 2, 3, 4, 5, 6) a definuje lokální funkci [`main.@group:1.enqueueOne`](#symbol-e448158640279fa1). Proměnné skupiny: `late _FakeGateway gw` a `fireAt` = 7. 8. 2026 8:00.

<a id="symbol-e448158640279fa1"></a>
#### `main.@group:1.enqueueOne`

**ID:** `SYMBOL-e448158640279fa1` · **Umístění:** `36–47` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-d98c0de94d1790a1)

Asynchronní lokální funkce skupiny. Vytvoří novou `_FakeGateway` s daným `canSchedule` (výchozí `true`), uloží ji do proměnné skupiny `gw` a přes [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) zařadí položku `id: 30` v čase `fireAt` s titulkem a textem pizza efektu a kanálem `pizza_effect_reminder`. Podle výskytu jména ve zdroji ho používá 6 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-007aae0353da0050"></a>
#### `main.@group:2`

**ID:** `SYMBOL-007aae0353da0050` · **Volání:** ř. 171 · **Umístění:** `171–371` · **Role:** registrační kořen

Skupina `Denní připomínka dávky — budík × smyčka` registruje 9 případů (č. 7, 8, 9, 10, 11, 12, 13, 14, 15) a definuje lokální funkci [`main.@group:2.enabledPrefs`](#symbol-5b06532e8057de2d). Konstanty skupiny: `kEnabled` (klíč zapnutí připomínky) a `at8` = 7. 8. 2026 8:00.

<a id="symbol-5b06532e8057de2d"></a>
#### `main.@group:2.enabledPrefs`

**ID:** `SYMBOL-5b06532e8057de2d` · **Umístění:** `175–183` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-007aae0353da0050)

Asynchronní lokální funkce skupiny: v `SharedPreferences` zapne připomínku dávky a nastaví hodinu 8, minutu 0, jednotky 22 a typ `long` (klíče [`InsulinDoseReminderService`](../mobile/denni-pripominka-stav.md#symbol-83a47f9b3c3f47e3)); vrátí instanci. Podle výskytu jména ve zdroji ho používá 8 z 15 případů modulu (č. 7, 8, 9, 10, 11, 12, 13, 14).

<a id="symbol-9acc293dab964282"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-9acc293dab964282` · **Umístění:** `374–428` · **Role:** třída na oko

Brána notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db). Dokumentační komentář: plugin nejde podědit (privátní konstruktor), proto tento šev existuje. Pole `canSchedule`, `pendingUnknown`, `showThrows`, seznamy `shown`, `shownSpecs` a `deliveredByAlarm` a mapa `scheduled` (ID → čas). Podle výskytu jména ve zdroji ho používá 10 z 15 případů modulu (č. 6, 7, 8, 9, 10, 11, 12, 13, 14, 15); dále helper [`main.@group:1.enqueueOne`](#symbol-e448158640279fa1), registrace [`main.@group:1`](#symbol-d98c0de94d1790a1).

<a id="symbol-5497bbd1a20eb605"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-5497bbd1a20eb605` · **Umístění:** `377` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Pojmenovaný volitelný `canSchedule` (výchozí `true`; dokumentační komentář pole: `false` = `zonedSchedule` selže, například chybí oprávnění na přesné budíky).

<a id="symbol-45efae7e56d64150"></a>
#### `_FakeGateway.simulateAlarmFired`

**ID:** `SYMBOL-45efae7e56d64150` · **Umístění:** `393–398` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Dokumentační komentář: simuluje, že budík OS vystřelil (notifikace se ukázala mimo Dart a zmizela ze seznamu naplánovaných). Kód odebere ID z `scheduled` a přidá ho do `deliveredByAlarm`.

<a id="symbol-7cf81d9c42b34988"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-7cf81d9c42b34988` · **Umístění:** `400–405` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Implementace [`show`](../mobile/presne-budiky.md#symbol-fe4640536936f44a): při `showThrows` vyhodí `StateError`; jinak přidá ID do `shown` a specifikaci do `shownSpecs`.

<a id="symbol-d184a0c341d58611"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-d184a0c341d58611` · **Umístění:** `407–416` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Implementace [`scheduleExact`](../mobile/presne-budiky.md#symbol-dc7506ff791f1e12): při `canSchedule == false` vrátí `false` a nic neuloží; jinak zapíše `scheduled[id] = fireAt` a vrátí `true`. Specifikaci neukládá.

<a id="symbol-d1a1a01547b8948c"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-d1a1a01547b8948c` · **Umístění:** `418–421` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Implementace [`cancel`](../mobile/presne-budiky.md#symbol-f6ae469b0125f7ce): odebere ID z `scheduled`.

<a id="symbol-dca9b2faa9410a42"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-dca9b2faa9410a42` · **Umístění:** `423–427` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-9acc293dab964282)

Implementace [`pendingAlarmIds`](../mobile/presne-budiky.md#symbol-61605efa61b36a64): při `pendingUnknown` vrátí `null` (dokumentační komentář pole: chyba `pendingNotificationRequests()`, fail-open); jinak množinu klíčů `scheduled`.

## Modul 2: `hypo_prediction_alert_test.dart`

**Zdroj:** `mobile/test/core/services/hypo_prediction_alert_test.dart`

Mobilní modul je regresní sada k provoznímu incidentu ze 7. 9. 2026 (podle hlavičky: upozornění při glykémii 10,0 mmol/l s fyzikálně nemožnou predikcí a radou k rychlým sacharidům). Hlavička uvádí hlídané věci: v notifikaci není vymyšlené číslo ani gramáž a poplach se tím nesmí umlčet. Testuje [`HypoPredictionAlert`](../mobile/predikce-hypo-renderer.md#symbol-ae29895b06898f45) přes [`HypoPredictionAlert.build`](../mobile/predikce-hypo-renderer.md#symbol-302290a80171b862) (pole výsledku `shownPrediction`, `rawPrediction`, `carbsGrams`, `suppressReason`, `urgent`, `title`, `body`) a konstantu `HypoPredictionAlert.minPlausibleMmol`. Případy jsou synchronní a čistě výpočetní, bez času a bez notifikace. Modulové konstanty `kHypo = 3.9` a `kCarbsGate = 6.5` podle komentáře (ř. 22–23) odpovídají produkčnímu volání v `background_cgm_service.dart`; to se zde nečetlo. Modulová proměnná `negativeNumber` (regulární výraz pro záporné číslo, bez vlastní identity) slouží případu č. 3. Alarmovou cestu stránka jen popisuje; prahy, podlahu zobrazitelnosti ani gramáž nehodnotí.

### Dohledatelné test cases

<a id="symbol-319e553a0999a92b"></a>
#### 1. Provozní případ: upozornění při 10,0 mmol/l a −0,33 za minutu dál vzniká

**ID:** `SYMBOL-319e553a0999a92b` · **Volání:** ř. 51 · **Callback:** `51–57` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⭐ poplach POŘÁD dorazí — ⛔ neumlčeli jsme ho`

**Příprava:** Volá `build(current: 10, rate: -0.33, iob: 2)`.

**Požadovaný assert contract:** Výsledek není `null` (důvod aserce: prudký pokles je užitečné varování, ruší se jen fabulace).

**Meze:** Obsah upozornění kontrolují další případy skupiny; doručení notifikace se nekontroluje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-39d2dc405b0ec71d"></a>
#### 2. Provozní případ: titulek bez čísla predikce

**ID:** `SYMBOL-39d2dc405b0ec71d` · **Volání:** ř. 59 · **Callback:** `59–64` · **Zmrazený rozsah (historie):** `59–63` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⛔ žádné číslo predikce se neukáže`

**Příprava:** Výsledek skupiny `alert` (ř. 49).

**Požadovaný assert contract:** `shownPrediction` je `null`; `title` neobsahuje `0.1` ani `0,1` a odpovídá výrazu `^[^0-9]*$` (žádná číslice).

**Meze:** Jen titulek; text těla kontrolují případy č. 3 a č. 6. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-605eeb3871b5ba6a"></a>
#### 3. Provozní případ: v titulku ani textu není záporné číslo

**ID:** `SYMBOL-605eeb3871b5ba6a` · **Volání:** ř. 66 · **Callback:** `66–69` · **Zmrazený rozsah (historie):** `65–68` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⛔ nikde v textu není záporné číslo`

**Příprava:** Výsledek skupiny `alert`.

**Požadovaný assert contract:** `title` ani `body` neodpovídají výrazu `negativeNumber` (`-\s*\d`; dokumentační komentář: pomlčka em dash se nechytá).

**Meze:** Výraz chytá jen spojovník s číslicí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-71e2b652750b5c70"></a>
#### 4. Provozní případ: žádná gramáž ani původních 14 g

**ID:** `SYMBOL-71e2b652750b5c70` · **Volání:** ř. 71 · **Callback:** `71–75` · **Zmrazený rozsah (historie):** `70–74` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⛔ žádná gramáž — ani těch původních 14 g`

**Příprava:** Výsledek skupiny `alert`.

**Požadovaný assert contract:** `carbsGrams` je `null`; `body` neobsahuje `14` ani `rychlých sacharidů`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-61ec2d1b8c944a5f"></a>
#### 5. Provozní případ: důvod potlačení je vysoká glykémie

**ID:** `SYMBOL-61ec2d1b8c944a5f` · **Volání:** ř. 77 · **Callback:** `77–79` · **Zmrazený rozsah (historie):** `76–78` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⭐ důvod je vysoká glykémie (10,0 > 6,5), ne nespolehlivý odhad`

**Příprava:** Výsledek skupiny `alert` (aktuální 10,0 nad mezí 6,5).

**Požadovaný assert contract:** `suppressReason` je `high_glucose`.

**Meze:** Že nejde o nespolehlivý odhad, plyne jen z hodnoty důvodu. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-0f4274875d065a86"></a>
#### 6. Provozní případ: naléhavý titulek slovy a naměřená rychlost v textu

**ID:** `SYMBOL-0f4274875d065a86` · **Volání:** ř. 81 · **Callback:** `81–88` · **Zmrazený rozsah (historie):** `80–87` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⭐ titulek varuje slovy a je naléhavý`

**Příprava:** Výsledek skupiny `alert`.

**Požadovaný assert contract:** `urgent` je `true`; `title` obsahuje `prudký pokles`; `body` obsahuje `Aktuálně: 10,0 mmol/L`, `IOB: 2,0 U` a `0,33 mmol/L/min` (komentář: naměřená rychlost smí zaznít, na rozdíl od predikce z ní odvozené).

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-d753e49cafcac446"></a>
#### 7. Provozní případ: surová predikce zůstává v poli rawPrediction

**ID:** `SYMBOL-d753e49cafcac446` · **Volání:** ř. 90 · **Callback:** `90–93` · **Zmrazený rozsah (historie):** `89–92` · **Skupina:** [`main.@group:1`](#symbol-38cb1c131413fbeb) · **Původní název:** `⭐ surová predikce se DÁL loguje (kvůli zpětnému vyhodnocení)`

**Příprava:** Výsledek skupiny `alert`.

**Požadovaný assert contract:** `rawPrediction` je `closeTo(0.1, 0.001)` a `shownPrediction` je `null`.

**Meze:** Název mluví o logování kvůli zpětnému vyhodnocení; logování test nekontroluje, jen hodnotu pole. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-af3fb7c01274323c"></a>
#### 8. Skutečně hrozící hypo: upozornění s číslem i gramáží

**ID:** `SYMBOL-af3fb7c01274323c` · **Volání:** ř. 99 · **Callback:** `99–111` · **Zmrazený rozsah (historie):** `98–108` · **Skupina:** [`main.@group:2`](#symbol-1cf817a581364e75) · **Původní název:** `dorazí i s číslem i s gramáží (jako dřív)`

**Příprava:** Výsledek skupiny `alert` = `build(current: 5.2, rate: -0.05, iob: 1.5)`.

**Požadovaný assert contract:** `shownPrediction` není `null` a je `closeTo(3.7, 0.001)`; `carbsGrams` není `null`; `suppressReason` je `null`; `title` obsahuje zobrazenou predikci na jedno desetinné místo s desetinnou čárkou; `body` obsahuje `rychlých sacharidů`.

**Meze:** Výši gramáže test neuvádí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-dd12846c99336d1f"></a>
#### 9. Mírný pokles: titulek není naléhavý

**ID:** `SYMBOL-dd12846c99336d1f` · **Volání:** ř. 113 · **Callback:** `113–116` · **Zmrazený rozsah (historie):** `110–113` · **Skupina:** [`main.@group:2`](#symbol-1cf817a581364e75) · **Původní název:** `mírný pokles = ⛔ NENÍ „červený" titulek`

**Příprava:** Výsledek skupiny `alert`.

**Požadovaný assert contract:** `urgent` je `false` a `title` obsahuje `CGM klesá`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-55cb533b9e8386cf"></a>
#### 10. Konstanta podlahy zobrazitelnosti je 2,2

**ID:** `SYMBOL-55cb533b9e8386cf` · **Volání:** ř. 120 · **Callback:** `120–122` · **Zmrazený rozsah (historie):** `117–119` · **Skupina:** [`main.@group:3`](#symbol-6b2634d57fa43555) · **Původní název:** `⭐ konstanta je 2,2 — dolní mez Dexcomu i Libre`

**Příprava:** Synchronní čtení konstanty.

**Požadovaný assert contract:** `HypoPredictionAlert.minPlausibleMmol` je `2.2`.

**Meze:** Že jde o dolní mez senzorů Dexcom i Libre, uvádí jen název; test to nedokládá. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-853364d6fa012b68"></a>
#### 11. Predikce nad podlahou: číslo i gramáž se ukážou

**ID:** `SYMBOL-853364d6fa012b68` · **Volání:** ř. 124 · **Callback:** `124–130` · **Zmrazený rozsah (historie):** `121–127` · **Skupina:** [`main.@group:3`](#symbol-6b2634d57fa43555) · **Původní název:** `predikce nad podlahou → číslo SE ukáže`

**Příprava:** `build(current: 6, rate: -0.125)` (komentář: 6.0 − 0.125×30 = 2.25).

**Požadovaný assert contract:** `shownPrediction` a `carbsGrams` nejsou `null`; `urgent` je `true` (důvod: pod 3,0 je titulek červený).

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-fccbe234268a964b"></a>
#### 12. Predikce pod podlahou: bez čísla i gramáže, s výzvou ke změření

**ID:** `SYMBOL-fccbe234268a964b` · **Volání:** ř. 132 · **Callback:** `133–141` · **Zmrazený rozsah (historie):** `130–138` · **Skupina:** [`main.@group:3`](#symbol-6b2634d57fa43555) · **Původní název:** `⛔ predikce pod podlahou → číslo ANI gramáž, i při nízké glykémii`

**Příprava:** `build(current: 6, rate: -0.15)` (komentář: ≈ 1.5; starý kód by z nesmyslného čísla řekl „~8 g“).

**Požadovaný assert contract:** `shownPrediction` a `carbsGrams` jsou `null`; `suppressReason` je `unreliable_prediction`; `urgent` je `true`; `body` obsahuje `Změřte se`.

**Meze:** Aktuální glykémie je jediná hodnota 6; jiné hodnoty se nezkoušejí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-8117638f1c194ce4"></a>
#### 13. Nad mezí rady: číslo se ukáže, gramáž ne

**ID:** `SYMBOL-8117638f1c194ce4` · **Volání:** ř. 145 · **Callback:** `145–152` · **Zmrazený rozsah (historie):** `142–149` · **Skupina:** [`main.@group:4`](#symbol-f1c6ab69fd2fa0a8) · **Původní název:** `⛔ nad mezí: číslo se ukáže, gramáž NE`

**Příprava:** `build(current: 8, rate: -0.15)` (komentář: ≈ 3.5, zobrazitelné, ale 8,0 je nad 6,5).

**Požadovaný assert contract:** `shownPrediction` není `null`; `carbsGrams` je `null`; `suppressReason` je `high_glucose`; `body` obsahuje `6,5 mmol/L`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-ed6a04fe9706a8bc"></a>
#### 14. Mez rady je parametr: vyšší mez vrátí gramáž

**ID:** `SYMBOL-ed6a04fe9706a8bc` · **Volání:** ř. 154 · **Callback:** `154–158` · **Zmrazený rozsah (historie):** `151–155` · **Skupina:** [`main.@group:4`](#symbol-f1c6ab69fd2fa0a8) · **Původní název:** `⭐ mez je UŽIVATELOVA — vyšší práh ⇒ gramáž zase je`

**Příprava:** `build(current: 8, rate: -0.15, carbsGate: 9)`.

**Požadovaný assert contract:** `carbsGrams` není `null` a `suppressReason` je `null`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-8a00022c30b416f9"></a>
#### 15. Přesně na mezi rady se důvod high_glucose nepoužije

**ID:** `SYMBOL-8a00022c30b416f9` · **Volání:** ř. 160 · **Callback:** `160–163` · **Zmrazený rozsah (historie):** `157–160` · **Skupina:** [`main.@group:4`](#symbol-f1c6ab69fd2fa0a8) · **Původní název:** `⭐ hranice je ostrá: přesně na prahu se gramáž JEŠTĚ ukáže`

**Příprava:** `build(current: 6.5, rate: -0.1)`.

**Požadovaný assert contract:** `suppressReason` není `high_glucose`.

**Meze:** Název tvrdí, že se gramáž ještě ukáže; test kontroluje jen důvod potlačení, `carbsGrams` nekontroluje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-359ea8cc5c5fcf34"></a>
#### 16. V zobrazitelném okně predikce vyjde gramáž 5 až 6 g

**ID:** `SYMBOL-359ea8cc5c5fcf34` · **Volání:** ř. 166 · **Callback:** `166–177` · **Zmrazený rozsah (historie):** `163–174` · **Původní název:** `⛔ gramáž už nemůže vyskočit — v zobrazitelném okně vyjde 5–6 g`

**Příprava:** Smyčka `target` od 2.2 po krocích 0.05, dokud `target < kHypo`; v každém kroku `build(current: target + 1.5, rate: -0.05)` (komentář: pokles o 1,5 za 30 min, aktuální hodnota zůstává pod mezí 6,5).

**Požadovaný assert contract:** V každé iteraci `carbsGrams` není `null` a leží v `inInclusiveRange(5, 6)`.

**Meze:** Počet iterací závisí na sčítání desetinných čísel a test ho neuvádí. Komentář o starém stropu `clamp(5, 40)` je historie. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-a07fca1d9238b7f3"></a>
#### 17. Predikce nad mezí hypo: nic se nehlásí

**ID:** `SYMBOL-a07fca1d9238b7f3` · **Volání:** ř. 180 · **Callback:** `180–182` · **Zmrazený rozsah (historie):** `177–179` · **Skupina:** [`main.@group:5`](#symbol-7a14bc251bbc1c48) · **Původní název:** `predikce nad mezí hypoglykémie`

**Příprava:** `build(current: 6, rate: -0.02)`.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-eb656c485bb03288"></a>
#### 18. Stoupající trend: nic se nehlásí

**ID:** `SYMBOL-eb656c485bb03288` · **Volání:** ř. 184 · **Callback:** `184–186` · **Zmrazený rozsah (historie):** `181–183` · **Skupina:** [`main.@group:5`](#symbol-7a14bc251bbc1c48) · **Původní název:** `stoupající trend`

**Příprava:** `build(current: 5, rate: 0.1)`.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-e9173e8b120bf7b5"></a>
#### 19. NaN v aktuální hodnotě nebo v rychlosti: nic se nehlásí

**ID:** `SYMBOL-e9173e8b120bf7b5` · **Volání:** ř. 188 · **Callback:** `188–191` · **Zmrazený rozsah (historie):** `185–188` · **Skupina:** [`main.@group:5`](#symbol-7a14bc251bbc1c48) · **Původní název:** `⭐ rozbitá data (NaN) mlčí — ⛔ nikdy „predikce NaN"`

**Příprava:** `build(current: double.nan, rate: -0.3)` a `build(current: 6, rate: double.nan)`.

**Požadovaný assert contract:** Každý výsledek je `null`.

**Meze:** Nekonečné hodnoty se nezkoušejí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-5221747271f3634e"></a>
#### 20. Mez hypo je parametr: přísnější mez upozornění nevydá

**ID:** `SYMBOL-5221747271f3634e` · **Volání:** ř. 193 · **Callback:** `193–197` · **Zmrazený rozsah (historie):** `190–194` · **Skupina:** [`main.@group:5`](#symbol-7a14bc251bbc1c48) · **Původní název:** `⭐ mez hypo je parametr, ne zadrátované číslo`

**Příprava:** `build(current: 5, rate: -0.05, hypoThreshold: 3)` a totéž s výchozí mezí `kHypo` (komentář: predikce 3,5 při mezi 3,0 už není hypo).

**Požadovaný assert contract:** S mezí 3 je výsledek `null`, s výchozí mezí není `null`.

**Meze:** — Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-e49667bc7626bd35"></a>
#### 21. IOB je v textu, jen když je známé

**ID:** `SYMBOL-e49667bc7626bd35` · **Volání:** ř. 200 · **Callback:** `200–203` · **Zmrazený rozsah (historie):** `197–200` · **Původní název:** `IOB se do textu dostane, jen když ho známe`

**Příprava:** `build(current: 5.2, rate: -0.05, iob: 2.4)` a totéž bez `iob`.

**Požadovaný assert contract:** S IOB `body` obsahuje `IOB`, bez IOB neobsahuje.

**Meze:** Formát čísla IOB se tu nekontroluje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-5a05e7a6b4fad5bc"></a>
#### `build`

**ID:** `SYMBOL-5a05e7a6b4fad5bc` · **Umístění:** `27–40` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): volá [`HypoPredictionAlert.build`](../mobile/predikce-hypo-renderer.md#symbol-302290a80171b862) s `current`, `ratePerMin` = `rate`, volitelným `iob`, `hypoThreshold` (výchozí `kHypo`) a `carbsAdviceMaxMmol` = `carbsGate` (výchozí `kCarbsGate`); vrací `HypoPredictionAlert?`. Podle výskytu jména ve zdroji ho používá 12 z 21 případů modulu (č. 1, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21); dále registrace [`main.@group:1`](#symbol-38cb1c131413fbeb), [`main.@group:2`](#symbol-1cf817a581364e75).

<a id="symbol-0ecfe4b6fa96fd4a"></a>
#### `main`

**ID:** `SYMBOL-0ecfe4b6fa96fd4a` · **Umístění:** `45–204` · **Zmrazený rozsah (historie):** `45–201` · **Role:** registrační kořen

Lokální `void main()` registruje 5 skupin a 2 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-38cb1c131413fbeb"></a>
#### `main.@group:1`

**ID:** `SYMBOL-38cb1c131413fbeb` · **Volání:** ř. 46 · **Umístění:** `46–94` · **Zmrazený rozsah (historie):** `46–93` · **Role:** registrační kořen

Skupina `⛔ provozní případ 7. 9. 2026 (10,0 mmol/L, -0,33/min)` registruje 7 případů (č. 1, 2, 3, 4, 5, 6, 7). Proměnná skupiny `alert` = `build(current: 10, rate: -0.33, iob: 2)!` (ř. 49). Komentář skupiny přepočítává starý kód; jde o historii.

<a id="symbol-1cf817a581364e75"></a>
#### `main.@group:2`

**ID:** `SYMBOL-1cf817a581364e75` · **Volání:** ř. 96 · **Umístění:** `96–117` · **Zmrazený rozsah (historie):** `95–114` · **Role:** registrační kořen

Skupina `⭐ protipól: skutečná hrozící hypo se NESMÍ umlčet` registruje 2 případy (č. 8, 9). Proměnná skupiny `alert` = `build(current: 5.2, rate: -0.05, iob: 1.5)!`.

<a id="symbol-6b2634d57fa43555"></a>
#### `main.@group:3`

**ID:** `SYMBOL-6b2634d57fa43555` · **Volání:** ř. 119 · **Umístění:** `119–142` · **Zmrazený rozsah (historie):** `116–139` · **Role:** registrační kořen

Skupina `podlaha zobrazitelnosti (2,2 mmol/L = dolní mez senzorů)` registruje 3 případy (č. 10, 11, 12).

<a id="symbol-f1c6ab69fd2fa0a8"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f1c6ab69fd2fa0a8` · **Volání:** ř. 144 · **Umístění:** `144–164` · **Zmrazený rozsah (historie):** `141–161` · **Role:** registrační kořen

Skupina `mez pro doporučení sacharidů` registruje 3 případy (č. 13, 14, 15).

<a id="symbol-7a14bc251bbc1c48"></a>
#### `main.@group:5`

**ID:** `SYMBOL-7a14bc251bbc1c48` · **Volání:** ř. 179 · **Umístění:** `179–198` · **Zmrazený rozsah (historie):** `176–195` · **Role:** registrační kořen

Skupina `kdy se NEHLÁSÍ nic` registruje 4 případy (č. 17, 18, 19, 20).

## Modul 3: `libre_link_up_glucose_parser_test.dart`

**Zdroj:** `mobile/test/core/services/libre_link_up_glucose_parser_test.dart`

Mobilní modul testuje [`LibreLinkUpGlucoseParser`](../mobile/libre-linkup-hodnota-a-cas.md#symbol-87d6497a87b3508a) ([`LibreLinkUpGlucoseParser.parse`](../mobile/libre-linkup-hodnota-a-cas.md#symbol-b56b330ad8b5f507)): převod položky odpovědi LibreLinkUp na hodnotu v mmol/l podle pole `GlucoseUnits`. Vstupem jsou mapy jako z JSON, výsledkem objekt s `valueMmol` nebo `null`. Komentář v případu č. 1 (ř. 10–11) uvádí jednu konstantu převodu 18,0 (rozhodnutí majitele 27. 10. 2026; dřív 90.091 = 5 × 18,0182). Mez rozsahu ani seznam podporovaných jednotek test neuvádí. Alarm ani zobrazení modul nepoužívá.

### Dohledatelné test cases

<a id="symbol-9469bd1ef32b1ac1"></a>
#### 1. Účet v mmol/l i účet v mg/dL dají 5,0 mmol/l

**ID:** `SYMBOL-9469bd1ef32b1ac1` · **Volání:** ř. 6 · **Callback:** `6–24` · **Zmrazený rozsah (historie):** `6–22` · **Skupina:** [`main.@group:1`](#symbol-43ca94092c253e37) · **Původní název:** `mg/dL and mmol/L account payloads normalize identically`

**Příprava:** Mapa účtu v mmol/l (`GlucoseUnits` 0, `Value` 5.0, `ValueInMgPerDl` 90.0) a mapa účtu v mg/dL (`GlucoseUnits` 1, `Value` 90.0, `ValueInMgPerDl` 90.0); každá projde [`LibreLinkUpGlucoseParser.parse`](../mobile/libre-linkup-hodnota-a-cas.md#symbol-b56b330ad8b5f507).

**Požadovaný assert contract:** Žádný výsledek není `null` a u každého je `valueMmol` `closeTo(5.0, 0.0001)`.

**Meze:** Komentář (ř. 10–11) říká, že u účtu v mmol/l s číselným mg/dL se počítá mg/dL / 18,0; test to nerozliší, protože `Value` i `ValueInMgPerDl` dávají tutéž hodnotu. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-f9fbd6dd17be5b60"></a>
#### 2. Bez jednotky, bez odpovídajícího pole hodnoty nebo s neznámou jednotkou je výsledek null

**ID:** `SYMBOL-f9fbd6dd17be5b60` · **Volání:** ř. 26 · **Callback:** `26–36` · **Zmrazený rozsah (historie):** `24–34` · **Skupina:** [`main.@group:1`](#symbol-43ca94092c253e37) · **Původní název:** `requires explicit supported units and matching value field`

**Příprava:** Mapy: jen `Value` 5.0; `GlucoseUnits` 1 s `Value` 90 bez `ValueInMgPerDl`; `GlucoseUnits` 9 s `Value` 5.0.

**Požadovaný assert contract:** Každé volání `parse` vrátí `null`.

**Meze:** Že u jednotky 1 chybí odpovídající pole hodnoty, vyplývá z názvu a z mapy bez `ValueInMgPerDl`. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-3e381d55afa629f2"></a>
#### 3. NaN a hodnota mimo rozsah dají null

**ID:** `SYMBOL-3e381d55afa629f2` · **Volání:** ř. 38 · **Callback:** `38–50` · **Zmrazený rozsah (historie):** `36–48` · **Skupina:** [`main.@group:1`](#symbol-43ca94092c253e37) · **Původní název:** `rejects non-finite and out-of-range values`

**Příprava:** Mapy s `GlucoseUnits` 0 a `Value` `double.nan`, resp. 50.0.

**Požadovaný assert contract:** Každé volání vrátí `null`.

**Meze:** Mez rozsahu test neuvádí; 50.0 je jen jedna hodnota, kterou test pokládá za mimo rozsah. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-d90b1900f861fdb3"></a>
#### `main`

**ID:** `SYMBOL-d90b1900f861fdb3` · **Umístění:** `4–52` · **Zmrazený rozsah (historie):** `4–50` · **Role:** registrační kořen

Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-43ca94092c253e37"></a>
#### `main.@group:1`

**ID:** `SYMBOL-43ca94092c253e37` · **Volání:** ř. 5 · **Umístění:** `5–51` · **Zmrazený rozsah (historie):** `5–49` · **Role:** registrační kořen

Skupina `LibreLinkUpGlucoseParser` registruje 3 případy (č. 1, 2, 3).

## Modul 4: `libre_z5_relogin_vypadek_site_2026_10_01_test.dart`

**Zdroj:** `mobile/test/core/services/libre_z5_relogin_vypadek_site_2026_10_01_test.dart`

Mobilní modul (Z-5 pro Libre, rozhodnutí majitele 1. 10. 2026) hlídá, že krátký výpadek sítě při tichém opakovaném přihlášení LibreLinkUp nespustí 10minutový odklad. Podle hlavičky se odklad ruší jen tehdy, když se spojení vůbec nenavázalo (`connectionError` / `connectionTimeout`); když Abbott odpověděl a odmítl (401) nebo nastal timeout po odeslání, odklad zůstává. Testuje [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) ([`debugPollOnce`](../mobile/librelinkup-sluzba.md#symbol-8c0058ec4fafc10b), [`stopPolling`](../mobile/librelinkup-sluzba.md#symbol-a6bf0271cbeaf4c2), [`isLoggedIn`](../mobile/librelinkup-sluzba.md#symbol-051d771df43709ff)) s HTTP adaptérem na oko `_AbbottNaOko`. Čas se nesimuluje, odklad se pozná jen podle počtu pokusů o přihlášení mezi tiky; `connectionTimeout` žádný případ nezkouší. Testovací e-mail, heslo, token, ID uživatele a pacienta se na stránce neopisují. Podle hlavičky proti kódu před opravou padá Z5-L1; Z5-L2 a Z5-L3 jsou pojistky.

### Dohledatelné test cases

<a id="symbol-889a60cbce0073bc"></a>
#### 1. Z5-L1: po výpadku sítě, kdy se spojení nenavázalo, se další tik přihlásí hned

**ID:** `SYMBOL-889a60cbce0073bc` · **Volání:** ř. 109 · **Callback:** `111–130` · **Původní název:** `Z5-L1 ⭐ spojení se nenavázalo ⇒ po návratu sítě se další tik přihlásí HNED (⛔ 10min odklad)`

**Příprava:** `_bezTokenu()`; `abbott.vypadek = DioExceptionType.connectionError`; první [`debugPollOnce`](../mobile/librelinkup-sluzba.md#symbol-8c0058ec4fafc10b); uloží `pokusyLogin`; `vypadek = null` (síť je zpátky, komentář: v aplikaci další tik za 60 s); druhý tik; [`stopPolling`](../mobile/librelinkup-sluzba.md#symbol-a6bf0271cbeaf4c2).

**Požadovaný assert contract:** Po prvním tiku je `isLoggedIn` `false`. Po druhém tiku je `pokusyLogin` větší než uložený počet (důvod aserce: po výpadku sítě se nesmí čekat 10 min, alarm bez dat) a `isLoggedIn` je `true`.

**Meze:** Délku odkladu test neměří, jen to, zda proběhl další pokus. Komentář „Dnes: … SPADNE“ popisuje stav před opravou. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md).

<a id="symbol-ed5cd7ab940f3dd3"></a>
#### 2. Z5-L2: Abbott odpověděl a odmítl (401), odklad zůstává

**ID:** `SYMBOL-ed5cd7ab940f3dd3` · **Volání:** ř. 132 · **Callback:** `134–146` · **Původní název:** `Z5-L2 🪤 Abbott ODPOVĚDĚL a odmítl (401) ⇒ 10min odklad zůstává`

**Příprava:** `_bezTokenu()`; `abbott.odmitnout = true`; tik; uloží `pokusyLogin`; `odmitnout = false`; druhý tik; `stopPolling`.

**Požadovaný assert contract:** `pokusyLogin` se druhým tikem nezměnil (důvod: ochrana limitu Abbottu) a `isLoggedIn` je `false`.

**Meze:** Pojistka; podle hlavičky prochází i před opravou. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md).

<a id="symbol-ec9fa8837a09b8d2"></a>
#### 3. Z5-L3: timeout po odeslání, odklad zůstává

**ID:** `SYMBOL-ec9fa8837a09b8d2` · **Volání:** ř. 148 · **Callback:** `150–162` · **Původní název:** `Z5-L3 🪤 timeout PO odeslání (Abbott mohl pokus započítat) ⇒ 10min odklad zůstává`

**Příprava:** `_bezTokenu()`; `abbott.vypadek = DioExceptionType.receiveTimeout`; tik; uloží `pokusyLogin`; `vypadek = null`; druhý tik; `stopPolling`.

**Požadovaný assert contract:** `pokusyLogin` beze změny a `isLoggedIn` je `false`.

**Meze:** Že `receiveTimeout` znamená timeout po odeslání, uvádí název; adaptér na oko vyhodí výjimku dřív, než by vrátil odpověď. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-33fcaf21e88f6742"></a>
#### `_AbbottNaOko`

**ID:** `SYMBOL-33fcaf21e88f6742` · **Umístění:** `32–91` · **Role:** třída na oko

HTTP adaptér Abbottu na oko (`HttpClientAdapter`). Dokumentační komentář: umí shodit spojení jen u přihlášení. Pole `vypadek` (typ výpadku, `null` = síť jede), `odmitnout` (Abbott odpoví 401) a čítač `pokusyLogin` (i pokusy, které síť nepustila). Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používá ho helper [`_bezTokenu`](#symbol-73216d733ed91ec0).

<a id="symbol-851ee3951df357c9"></a>
#### `_AbbottNaOko.fetch`

**ID:** `SYMBOL-851ee3951df357c9` · **Umístění:** `43–79` · **Role:** člen třídy · **Vlastník:** [`_AbbottNaOko`](#symbol-33fcaf21e88f6742)

Cesta končící `/llu/auth/login`: zvýší `pokusyLogin`; při nastaveném `vypadek` vyhodí `DioException` toho typu; při `odmitnout` vrátí 401 s prázdným objektem; jinak 200 s testovacím tokenem a ID uživatele (neopisují se). Cesta končící `/llu/connections`: 200 s pacientem (ID a jméno se neopisují). Ostatní cesty 404.

<a id="symbol-e7f020074ee60926"></a>
#### `_AbbottNaOko._odpoved`

**ID:** `SYMBOL-e7f020074ee60926` · **Umístění:** `81–87` · **Role:** člen třídy · **Vlastník:** [`_AbbottNaOko`](#symbol-33fcaf21e88f6742)

Vrátí `ResponseBody` s tělem zakódovaným do JSON, daným stavem a hlavičkou `content-type` `application/json`.

<a id="symbol-c0ee6112bb53b91e"></a>
#### `_AbbottNaOko.close`

**ID:** `SYMBOL-c0ee6112bb53b91e` · **Umístění:** `89–90` · **Role:** člen třídy · **Vlastník:** [`_AbbottNaOko`](#symbol-33fcaf21e88f6742)

Nedělá nic.

<a id="symbol-73216d733ed91ec0"></a>
#### `_bezTokenu`

**ID:** `SYMBOL-73216d733ed91ec0` · **Umístění:** `93–100` · **Role:** pomocná definice

Dokumentační komentář: služba bez tokenu (vypršel) s uloženými údaji, takže tik zkusí tichý re-login. Vytvoří `_AbbottNaOko` a službu [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) s `Dio` na EU adresu a tímto adaptérem, nastaví `credentialsProvider` (testovací e-mail a heslo) a vrátí záznam `(svc, abbott)`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-8cb88bc9f56b46c5"></a>
#### `main`

**ID:** `SYMBOL-8cb88bc9f56b46c5` · **Umístění:** `102–163` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 3 případy na nejvyšší úrovni; volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`.

<a id="symbol-da5f04210a022827"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-da5f04210a022827` · **Volání:** ř. 105 · **Umístění:** `105–107` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences`.

## Modul 5: `mock_cgm_service_test.dart`

**Zdroj:** `mobile/test/core/services/mock_cgm_service_test.dart`

Mobilní modul testuje syntetický zdroj CGM [`MockCgmService`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-280dbfd65dfd109c) ([`start`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-42b122d5165c6025), [`stop`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-1e404227550e80ba), [`readings`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-e2b62f50c3b29702), [`currentReading`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-52e5393bea0fc852), [`glucoseStream`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-7f6c72a96e0c4dd6), [`getReadingsForLastHours`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-f80eb67010430f98)) a jeho statické pomocníky [`MockCgmService.calculateTrend`](../mobile/cgm-prehled-helpery.md#symbol-73187e23f6db05d5), [`MockCgmService.calculateTir`](../mobile/cgm-prehled-helpery.md#symbol-0a3abc3cdac10b61), [`MockCgmService.calculateStats`](../mobile/cgm-prehled-helpery.md#symbol-a78f07b8040c7e5a), [`MockCgmService.getZone`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-00e6f97b3e5339b4) a [`MockCgmService.trendArrow`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-8d2ed428147aa346) nad body [`GlucoseReading`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-22ffdf3bf8659ed4) s výsledky [`GlucoseTrend`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-c56af903510c8e36), [`TirResult`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-a36f246b9502c421) a [`GlucoseZone`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-92eada80b4198232). `setUp` vytvoří novou službu a `tearDown` ji uvolní ([`dispose`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-4f0eb3f9b6321c27)). Hodnoty syntetického zdroje nevznikají z měření senzoru (podle reference [`MockCgmService`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-280dbfd65dfd109c)). Body pro trend a statistiky vznikají vůči skutečnému času `DateTime.now()`. Prahy zón, TIR ani trendu stránka nehodnotí; alarm modul nepoužívá.

### Dohledatelné test cases

<a id="symbol-ab484183fdf7eb2d"></a>
#### 1. start() předvyplní historii 181 bodů

**ID:** `SYMBOL-ab484183fdf7eb2d` · **Volání:** ř. 16 · **Callback:** `16–20` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `start() pre-fills 3h of history`

**Příprava:** `service.start()`.

**Požadovaný assert contract:** `readings.length` je 181 (komentář: 180 minut historie + 1 aktuální).

**Meze:** Rozestup bodů se nekontroluje. Vazba: [CALC-SYNTHETIC-CGM-WAVE](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-5fd73956166b1b8c"></a>
#### 2. Body po startu leží v rozsahu 2,0–25,0 mmol/l

**ID:** `SYMBOL-5fd73956166b1b8c` · **Volání:** ř. 22 · **Callback:** `22–28` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `readings are in mmol/L range (2.0–25.0)`

**Příprava:** `service.start()`; cyklus přes `readings`.

**Požadovaný assert contract:** U každého bodu je `value` ≥ 2.0 a ≤ 25.0.

**Meze:** Hodnoty jsou z interního generátoru; rozdělení se nekontroluje. Vazba: [CALC-SYNTHETIC-CGM-WAVE](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-fc87e6cee8a01486"></a>
#### 3. Po startu currentReading není null

**ID:** `SYMBOL-fc87e6cee8a01486` · **Volání:** ř. 30 · **Callback:** `30–33` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `currentReading returns last reading after start`

**Příprava:** `service.start()`.

**Požadovaný assert contract:** `currentReading` není `null`.

**Meze:** Že jde o poslední bod, test nekontroluje. Vazba: bez CALC karty (stav a proud syntetické služby; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-155d4e595a539527"></a>
#### 4. Před startem je currentReading null

**ID:** `SYMBOL-155d4e595a539527` · **Volání:** ř. 35 · **Callback:** `35–37` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `currentReading is null before start`

**Příprava:** Bez volání `start()`.

**Požadovaný assert contract:** `currentReading` je `null`.

**Meze:** — Vazba: bez CALC karty (stav a proud syntetické služby; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-b620ec9ef175ab85"></a>
#### 5. glucoseStream vydá hodnotu větší než 0

**ID:** `SYMBOL-b620ec9ef175ab85` · **Volání:** ř. 39 · **Callback:** `39–48` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `glucoseStream emits readings`

**Příprava:** Asynchronní případ. `service.start()`; `glucoseStream.first` s limitem 2 sekundy a záložní closure `onTimeout`, která vrátí `service.currentReading!`.

**Požadovaný assert contract:** `value` přijatého bodu je větší než 0.

**Meze:** Kvůli záložnímu `onTimeout` případ projde i tehdy, když proud v limitu nic nevydá; vydání bodu proudem tedy test nedokládá (komentář jen předpokládá, že proud vydal první bod). Vazba: bez CALC karty (stav a proud syntetické služby; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-646315d5d2d24a54"></a>
#### 6. Výběr za poslední hodiny: 1 hodina ≤ 3 hodiny, se spodními počty

**ID:** `SYMBOL-646315d5d2d24a54` · **Volání:** ř. 50 · **Callback:** `50–58` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `getReadingsForLastHours filters correctly`

**Příprava:** `service.start()`; `getReadingsForLastHours(1)` a `getReadingsForLastHours(3)`.

**Požadovaný assert contract:** Počet za 1 h ≤ počet za 3 h; za 3 h aspoň 179 (komentář: výběr může vynechat nejstarší bod na hranici); za 1 h aspoň 59.

**Meze:** Horní meze počtů test nekontroluje. Vazba: [CALC-SYNTHETIC-CGM-WAVE](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-373153c1a2e5557e"></a>
#### 7. Druhé start() data nezdvojí

**ID:** `SYMBOL-373153c1a2e5557e` · **Volání:** ř. 60 · **Callback:** `60–65` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `start() is idempotent — calling twice does not double data`

**Příprava:** 2 volání `service.start()`.

**Požadovaný assert contract:** Počet bodů po druhém volání je stejný jako po prvním.

**Meze:** — Vazba: [CALC-SYNTHETIC-CGM-WAVE](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-2dbd0a1f7a5a8d8b"></a>
#### 8. stop() po startu nevyhodí výjimku

**ID:** `SYMBOL-2dbd0a1f7a5a8d8b` · **Volání:** ř. 67 · **Callback:** `67–73` · **Skupina:** [`main.@group:1`](#symbol-00cc9737d09e840f) · **Původní název:** `stop() stops the timer`

**Příprava:** `service.start()` a `service.stop()`.

**Požadovaný assert contract:** `readings` není prázdné.

**Meze:** Název tvrdí, že `stop()` zastaví časovač; podle komentáře test jen ověřuje, že volání nevyhodí výjimku, a jediná aserce se týká neprázdných bodů. Zastavení časovače se nekontroluje. Vazba: bez CALC karty (stav a proud syntetické služby; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-a6f715b070156069"></a>
#### 9. Méně než 3 body: trend unknown

**ID:** `SYMBOL-a6f715b070156069` · **Volání:** ř. 77 · **Callback:** `77–86` · **Skupina:** [`main.@group:2`](#symbol-7c990004b70ff841) · **Původní název:** `returns unknown for fewer than 3 readings`

**Příprava:** 2 body [`GlucoseReading`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-22ffdf3bf8659ed4): před 2 minutami 5.0 a teď 5.5 (`DateTime.now()`).

**Požadovaný assert contract:** `calculateTrend` vrátí `GlucoseTrend.unknown`.

**Meze:** Prázdný seznam ani jediný bod se nezkoušejí. Vazba: [CALC-DASH-TREND](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-031700d346d5a49d"></a>
#### 10. Plochá řada: trend stable

**ID:** `SYMBOL-031700d346d5a49d` · **Volání:** ř. 88 · **Callback:** `88–102` · **Skupina:** [`main.@group:2`](#symbol-7c990004b70ff841) · **Původní název:** `returns stable for flat readings`

**Příprava:** 3 body 6.0 před 2 minutami, před 1 minutou a teď.

**Požadovaný assert contract:** `calculateTrend` vrátí `GlucoseTrend.stable`.

**Meze:** — Vazba: [CALC-DASH-TREND](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-152a57a5c6cffb85"></a>
#### 11. Prudký vzestup: trend risingFast

**ID:** `SYMBOL-152a57a5c6cffb85` · **Volání:** ř. 104 · **Callback:** `104–119` · **Skupina:** [`main.@group:2`](#symbol-7c990004b70ff841) · **Původní název:** `returns risingFast for steep rise`

**Příprava:** 3 body 5.0, 5.3 a 5.6 po minutě.

**Požadovaný assert contract:** `calculateTrend` vrátí `GlucoseTrend.risingFast` (komentář: `rate = 0.6 / 2 = 0.3 mmol/L/min > 0.17`).

**Meze:** Hranici 0.17 test nezkouší; uvádí ji jen komentář. Vazba: [CALC-DASH-TREND](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-59028c2c46256693"></a>
#### 12. Prudký pokles: trend fallingFast

**ID:** `SYMBOL-59028c2c46256693` · **Volání:** ř. 121 · **Callback:** `121–136` · **Skupina:** [`main.@group:2`](#symbol-7c990004b70ff841) · **Původní název:** `returns fallingFast for steep drop`

**Příprava:** 3 body 8.0, 7.5 a 7.0 po minutě.

**Požadovaný assert contract:** `calculateTrend` vrátí `GlucoseTrend.fallingFast` (komentář: `rate = -1.0 / 2 = -0.5 < -0.17`).

**Meze:** Hranici test nezkouší. Vazba: [CALC-DASH-TREND](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-8e368546e523598e"></a>
#### 13. TIR prázdného seznamu: nuly

**ID:** `SYMBOL-8e368546e523598e` · **Volání:** ř. 140 · **Callback:** `140–145` · **Skupina:** [`main.@group:3`](#symbol-fc74833186fb4f40) · **Původní název:** `returns zeros for empty list`

**Příprava:** `calculateTir([])`.

**Požadovaný assert contract:** `inRange`, `belowRange` i `aboveRange` jsou 0.

**Meze:** — Vazba: [CALC-DASH-TIR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-829645768bf90cee"></a>
#### 14. TIR: body uvnitř 3,9–10,0 dají 100 % v rozsahu

**ID:** `SYMBOL-829645768bf90cee` · **Volání:** ř. 147 · **Callback:** `147–157` · **Skupina:** [`main.@group:3`](#symbol-fc74833186fb4f40) · **Původní název:** `100% in range when all values between 3.9 and 10.0`

**Příprava:** 3 body 5.0, 7.0 a 9.0.

**Požadovaný assert contract:** `inRange` je `closeTo(100, 0.1)`, `belowRange` a `aboveRange` jsou `closeTo(0, 0.1)`.

**Meze:** Hranice 3,9 a 10,0 z názvu test nezkouší (body leží uvnitř). Vazba: [CALC-DASH-TIR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-f2878dcbddfad836"></a>
#### 15. TIR: rozdělení pod, v a nad rozsahem

**ID:** `SYMBOL-f2878dcbddfad836` · **Volání:** ř. 159 · **Callback:** `159–169` · **Skupina:** [`main.@group:3`](#symbol-fc74833186fb4f40) · **Původní název:** `correctly splits below/in/above`

**Příprava:** 3 body 3.0, 6.0 a 12.0.

**Požadovaný assert contract:** Každý z podílů `inRange`, `belowRange` a `aboveRange` je `closeTo(33.3, 0.5)`.

**Meze:** — Vazba: [CALC-DASH-TIR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-7bb73d9d94ddb726"></a>
#### 16. TIR s vlastními hranicemi

**ID:** `SYMBOL-7bb73d9d94ddb726` · **Volání:** ř. 171 · **Callback:** `171–179` · **Skupina:** [`main.@group:3`](#symbol-fc74833186fb4f40) · **Původní název:** `custom range boundaries`

**Příprava:** 2 body 5.0 a 6.0; `calculateTir(readings, low: 5.5, high: 10.0)`.

**Požadovaný assert contract:** `belowRange` je `closeTo(50, 0.1)` (komentář: 5.0 je pod 5.5) a `inRange` je `closeTo(50, 0.1)`.

**Meze:** `aboveRange` se nekontroluje. Vazba: [CALC-DASH-TIR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-110e050b980f654e"></a>
#### 17. Statistiky prázdného seznamu: nuly

**ID:** `SYMBOL-110e050b980f654e` · **Volání:** ř. 183 · **Callback:** `183–189` · **Skupina:** [`main.@group:4`](#symbol-33c566e71c837741) · **Původní název:** `returns zeros for empty list`

**Příprava:** `calculateStats([])`.

**Požadovaný assert contract:** `average`, `min`, `max` i `count` jsou 0.

**Meze:** — Vazba: bez CALC karty (průměr, minimum a maximum syntetické statistiky; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-a81a97ddf327f858"></a>
#### 18. Statistiky: průměr, minimum, maximum a počet

**ID:** `SYMBOL-a81a97ddf327f858` · **Volání:** ř. 191 · **Callback:** `191–202` · **Skupina:** [`main.@group:4`](#symbol-33c566e71c837741) · **Původní název:** `correct average, min, max`

**Příprava:** 3 body 4.0, 6.0 a 8.0.

**Požadovaný assert contract:** `average` je `closeTo(6.0, 0.1)`, `min` 4.0, `max` 8.0 a `count` 3.

**Meze:** — Vazba: bez CALC karty (průměr, minimum a maximum syntetické statistiky; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-755c1d77509da2af"></a>
#### 19. Zóna 2,5: criticalLow

**ID:** `SYMBOL-755c1d77509da2af` · **Volání:** ř. 206 · **Callback:** `206–208` · **Skupina:** [`main.@group:5`](#symbol-6ccd543146949d34) · **Původní název:** `critical low < 3.0`

**Příprava:** `getZone(2.5)`.

**Požadovaný assert contract:** Výsledek je `GlucoseZone.criticalLow`.

**Meze:** Hranici z názvu (`< 3.0`) test nezkouší; jen jedna hodnota. Vazba: [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-d618b928bfffbd9e"></a>
#### 20. Zóna 3,5: low

**ID:** `SYMBOL-d618b928bfffbd9e` · **Volání:** ř. 210 · **Callback:** `210–212` · **Skupina:** [`main.@group:5`](#symbol-6ccd543146949d34) · **Původní název:** `low 3.0–3.8`

**Příprava:** `getZone(3.5)`.

**Požadovaný assert contract:** Výsledek je `GlucoseZone.low`.

**Meze:** Hranice 3.0–3.8 z názvu se nezkoušejí. Vazba: [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-6cd9fe0e7e957d68"></a>
#### 21. Zóna 6,0: inRange

**ID:** `SYMBOL-6cd9fe0e7e957d68` · **Volání:** ř. 214 · **Callback:** `214–216` · **Skupina:** [`main.@group:5`](#symbol-6ccd543146949d34) · **Původní název:** `in range 3.9–10.0`

**Příprava:** `getZone(6.0)`.

**Požadovaný assert contract:** Výsledek je `GlucoseZone.inRange`.

**Meze:** Hranice 3.9–10.0 z názvu se nezkoušejí. Vazba: [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-6b2ad843337fa78c"></a>
#### 22. Zóna 12,0: high

**ID:** `SYMBOL-6b2ad843337fa78c` · **Volání:** ř. 218 · **Callback:** `218–220` · **Skupina:** [`main.@group:5`](#symbol-6ccd543146949d34) · **Původní název:** `high 10.1–13.9`

**Příprava:** `getZone(12.0)`.

**Požadovaný assert contract:** Výsledek je `GlucoseZone.high`.

**Meze:** Hranice 10.1–13.9 z názvu se nezkoušejí. Vazba: [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-1c47ef6912a988b3"></a>
#### 23. Zóna 15,0: criticalHigh

**ID:** `SYMBOL-1c47ef6912a988b3` · **Volání:** ř. 222 · **Callback:** `222–224` · **Skupina:** [`main.@group:5`](#symbol-6ccd543146949d34) · **Původní název:** `critical high > 13.9`

**Příprava:** `getZone(15.0)`.

**Požadovaný assert contract:** Výsledek je `GlucoseZone.criticalHigh`.

**Meze:** Hranici z názvu (`> 13.9`) test nezkouší. Vazba: [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md).

<a id="symbol-2f5e3287faec2404"></a>
#### 24. Šipky trendu

**ID:** `SYMBOL-2f5e3287faec2404` · **Volání:** ř. 228 · **Callback:** `228–235` · **Skupina:** [`main.@group:6`](#symbol-75ef2fb5f4545b05) · **Původní název:** `maps all trends to arrows`

**Příprava:** 6 volání [`MockCgmService.trendArrow`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-8d2ed428147aa346).

**Požadovaný assert contract:** `risingFast` → `↑`, `rising` → `↗`, `stable` → `→`, `falling` → `↘`, `fallingFast` → `↓`, `unknown` → `?`.

**Meze:** Že jde o všechny hodnoty výčtu `GlucoseTrend`, uvádí název; výčet se zde nečetl. Vazba: bez CALC karty (převod trendu na šipku; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-6968b3ac3dea528f"></a>
#### `main`

**ID:** `SYMBOL-6968b3ac3dea528f` · **Umístění:** `4–237` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp`, `tearDown` a 6 skupin; volajícím je testovací framework. Proměnná `late MockCgmService service`.

<a id="symbol-d72f7a9556859183"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d72f7a9556859183` · **Volání:** ř. 7 · **Umístění:** `7–9` · **Role:** registrační kořen

Lifecycle před každým případem: nová služba [`MockCgmService`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-280dbfd65dfd109c).

<a id="symbol-00cf0dfcb722e58b"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-00cf0dfcb722e58b` · **Volání:** ř. 11 · **Umístění:** `11–13` · **Role:** registrační kořen

Lifecycle po každém případu: `service.dispose()`.

<a id="symbol-00cc9737d09e840f"></a>
#### `main.@group:1`

**ID:** `SYMBOL-00cc9737d09e840f` · **Volání:** ř. 15 · **Umístění:** `15–74` · **Role:** registrační kořen

Skupina `MockCgmService` registruje 8 případů (č. 1, 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-7c990004b70ff841"></a>
#### `main.@group:2`

**ID:** `SYMBOL-7c990004b70ff841` · **Volání:** ř. 76 · **Umístění:** `76–137` · **Role:** registrační kořen

Skupina `calculateTrend` registruje 4 případy (č. 9, 10, 11, 12).

<a id="symbol-fc74833186fb4f40"></a>
#### `main.@group:3`

**ID:** `SYMBOL-fc74833186fb4f40` · **Volání:** ř. 139 · **Umístění:** `139–180` · **Role:** registrační kořen

Skupina `calculateTir` registruje 4 případy (č. 13, 14, 15, 16).

<a id="symbol-33c566e71c837741"></a>
#### `main.@group:4`

**ID:** `SYMBOL-33c566e71c837741` · **Volání:** ř. 182 · **Umístění:** `182–203` · **Role:** registrační kořen

Skupina `calculateStats` registruje 2 případy (č. 17, 18).

<a id="symbol-6ccd543146949d34"></a>
#### `main.@group:5`

**ID:** `SYMBOL-6ccd543146949d34` · **Volání:** ř. 205 · **Umístění:** `205–225` · **Role:** registrační kořen

Skupina `getZone` registruje 5 případů (č. 19, 20, 21, 22, 23).

<a id="symbol-75ef2fb5f4545b05"></a>
#### `main.@group:6`

**ID:** `SYMBOL-75ef2fb5f4545b05` · **Volání:** ř. 227 · **Umístění:** `227–236` · **Role:** registrační kořen

Skupina `trendArrow` registruje 1 případ (č. 24).

## Modul 6: `monitor_heartbeat_stale_state_test.dart`

**Zdroj:** `mobile/test/core/services/monitor_heartbeat_stale_state_test.dart`

Mobilní modul (nález z provozu 1. 9. 2026) hlídá podle hlavičky pravidlo: co reportér tepu dohledu neumí spolehlivě zjistit, posílá jako „nevím“ (`null`), nikdy jako `false`. Hlavička popisuje příčiny: most do tepu pro režim Nerušit plnil jen start aplikace a tep posílal runtime bránu `isMonitoringOn()` s `?? false`; bez změnové cesty by se server o vypnutí monitoringu nedozvěděl. Testuje [`BackgroundCgmService.hasEnabledDecision`](../mobile/cgm-monitoring-rizeni.md#symbol-c3827f9999f09b82), [`BackgroundCgmService.reportedMonitoringState`](../mobile/cgm-monitoring-rizeni.md#symbol-05a0afe3c93a2b00), [`BackgroundCgmService.isMonitoringOn`](../mobile/cgm-monitoring-rizeni.md#symbol-3bd67b62ba110e13), [`BackgroundCgmService.isDexcomSource`](../mobile/cgm-provozni-stav.md#symbol-e5b454bbc709281f), [`MonitorHeartbeatReporter.buildPayload`](../mobile/monitor-heartbeat-reporter.md#symbol-64f865a3ed8c11ac), [`MonitorHeartbeatReporter.shouldSendNow`](../mobile/monitor-heartbeat-reporter.md#symbol-dc41bc788eb2e557) a [`MonitorHeartbeatReporter.fingerprint`](../mobile/monitor-heartbeat-reporter.md#symbol-42d2efdc7b866c96) nad [`MonitorHeartbeatSnapshot`](../mobile/monitor-heartbeat-reporter.md#symbol-076efb2bbc3c477b), dále [`AlarmDndService.setEnabled`](../mobile/alarm-dnd.md#symbol-825ab30f7897ef8a) a [`AlarmDndService.refresh`](../mobile/alarm-dnd.md#symbol-297c35e73fc44c9f) s nativní stranou na oko ([`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4), výsledek [`AlarmDndStatus`](../mobile/alarm-dnd.md#symbol-472d035e730a533b)) a [`bgMonitorErrorLabel`](../mobile/nastaveni-obrazovka.md#symbol-efc287170effd5dd). `SharedPreferences` jsou v paměti přes `prefsWith`. Server, Home Assistant ani notifikaci žádný případ nepoužívá.

### Dohledatelné test cases

<a id="symbol-ca4b582108617c61"></a>
#### 1. Chybějící klíč monitoringu: ven jde null, ne false

**ID:** `SYMBOL-ca4b582108617c61` · **Volání:** ř. 50 · **Callback:** `50–62` · **Skupina:** [`main.@group:1`](#symbol-9d690fc5a911dfbf) · **Původní název:** `nerozhodnuto (klíč chybí) → do dohledu jde null, NE false`

**Příprava:** `prefsWith` s prázdnou mapou.

**Požadovaný assert contract:** [`BackgroundCgmService.hasEnabledDecision`](../mobile/cgm-monitoring-rizeni.md#symbol-c3827f9999f09b82) je `false`; [`BackgroundCgmService.reportedMonitoringState`](../mobile/cgm-monitoring-rizeni.md#symbol-05a0afe3c93a2b00) je `null` (důvod: chybějící klíč není rozhodnutí uživatele); [`BackgroundCgmService.isMonitoringOn`](../mobile/cgm-monitoring-rizeni.md#symbol-3bd67b62ba110e13) je `false` (komentář: runtime brána si `?? false` nechává, jde jen o to, co se hlásí ven).

**Meze:** Odeslání tepu se nezkouší. Vazba: bez CALC karty (stav rozhodnutí o monitoringu a klíč preference; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-daded6d73c939027"></a>
#### 2. Skutečně vypnutý monitoring se hlásí jako vypnutý

**ID:** `SYMBOL-daded6d73c939027` · **Volání:** ř. 64 · **Callback:** `65–73` · **Skupina:** [`main.@group:1`](#symbol-9d690fc5a911dfbf) · **Původní název:** `⛔ REGRESE: skutečně vypnutý monitoring se pozná jako vypnutý`

**Příprava:** `prefsWith` s `bgcgm_enabled: false`.

**Požadovaný assert contract:** `reportedMonitoringState` je `false` (důvod: to je rozhodnutí uživatele a dohled ho musí vidět).

**Meze:** — Vazba: bez CALC karty (stav rozhodnutí o monitoringu a klíč preference; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-96aa2e788d546c9a"></a>
#### 3. Zapnutý monitoring se hlásí jako zapnutý

**ID:** `SYMBOL-96aa2e788d546c9a` · **Volání:** ř. 75 · **Callback:** `75–78` · **Skupina:** [`main.@group:1`](#symbol-9d690fc5a911dfbf) · **Původní název:** `zapnutý monitoring se hlásí jako zapnutý`

**Příprava:** `prefsWith` s `bgcgm_enabled: true`.

**Požadovaný assert contract:** `reportedMonitoringState` je `true`.

**Meze:** — Vazba: bez CALC karty (stav rozhodnutí o monitoringu a klíč preference; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-60f1c865ff9c75d5"></a>
#### 4. Neznámý stav monitoringu v payloadu chybí, není false

**ID:** `SYMBOL-60f1c865ff9c75d5` · **Volání:** ř. 80 · **Callback:** `80–87` · **Skupina:** [`main.@group:1`](#symbol-9d690fc5a911dfbf) · **Původní název:** `` „nevím" se v payloadu projeví CHYBĚJÍCÍM polem, ne `false` ``

**Příprava:** Synchronní případ. [`MonitorHeartbeatReporter.buildPayload`](../mobile/monitor-heartbeat-reporter.md#symbol-64f865a3ed8c11ac) pro `MonitorHeartbeatSnapshot(monitoringEnabled: null)` s `deviceId: 'itest'`.

**Požadovaný assert contract:** Payload nemá klíč `monitoring_enabled` a jeho hodnota není `false`.

**Meze:** Ostatní pole payloadu se nekontrolují. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-5516905b26321fde"></a>
#### 5. Přepínač i tep čtou klíč bgcgm_enabled

**ID:** `SYMBOL-5516905b26321fde` · **Volání:** ř. 89 · **Callback:** `89–98` · **Skupina:** [`main.@group:1`](#symbol-9d690fc5a911dfbf) · **Původní název:** `přepínač v Nastavení a tep čtou TENTÝŽ klíč`

**Příprava:** `prefsWith` s klíčem `BackgroundCgmService.prefKeyEnabled` = `true`.

**Požadovaný assert contract:** `reportedMonitoringState` je `true` a `prefKeyEnabled` je `bgcgm_enabled`.

**Meze:** Obrazovku Nastavení test nečte; o shodě klíče s přepínačem mluví jen komentář. Vazba: bez CALC karty (shoda klíče preference; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-cfae43aaa0fe7644"></a>
#### 6. Vědomé přepnutí (force) projde i pětiminutovou brzdou

**ID:** `SYMBOL-cfae43aaa0fe7644` · **Volání:** ř. 107 · **Callback:** `107–120` · **Skupina:** [`main.@group:2`](#symbol-b346773cb02de7c9) · **Původní název:** `vědomé přepnutí (force) prorazí i pětiminutovou brzdu`

**Příprava:** Synchronní případ. [`MonitorHeartbeatReporter.shouldSendNow`](../mobile/monitor-heartbeat-reporter.md#symbol-dc41bc788eb2e557) s `force: true`, `nowMs: t0 + 10 * 1000` (komentář: 10 sekund po posledním tepu), `lastSentAtMs: t0`, otisky `fpA` → `fpB`.

**Požadovaný assert contract:** Výsledek je `true`.

**Meze:** Délku brzdy uvádí jen název; interval test nezadává. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-84d0037ae597935e"></a>
#### 7. Bez force zůstávají brzdy změny a stabilního stavu

**ID:** `SYMBOL-84d0037ae597935e` · **Volání:** ř. 122 · **Callback:** `122–135` · **Skupina:** [`main.@group:2`](#symbol-b346773cb02de7c9) · **Původní název:** `⛔ bez force zůstávají brzdy nedotčené (baterie)`

**Příprava:** Synchronní případ s lokální funkcí `at(minutes, fp:)` (`force: false`, čas `t0` + minuty, poslední otisk `fpA`).

**Požadovaný assert contract:** `at(1, fp: fpB)` je `false` (důvod: změna ne častěji než 1× za 5 min); `at(5, fp: fpB)` je `true`; `at(25, fp: fpA)` je `false` (důvod: stabilní stav mlčí do 30 min); `at(30, fp: fpA)` je `true`.

**Meze:** Hranice se zkoušejí jen v těchto bodech. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-cbf12f709543fa38"></a>
#### 8. Otisk stavu se mění se stavem monitoringu

**ID:** `SYMBOL-cbf12f709543fa38` · **Volání:** ř. 137 · **Callback:** `137–149` · **Skupina:** [`main.@group:2`](#symbol-b346773cb02de7c9) · **Původní název:** `otisk se mění, když se změní stav monitoringu`

**Příprava:** Synchronní případ. [`MonitorHeartbeatReporter.fingerprint`](../mobile/monitor-heartbeat-reporter.md#symbol-42d2efdc7b866c96) pro snímek s `monitoringEnabled` `true`, `false` a bez pole.

**Požadovaný assert contract:** Otisk pro `true` se liší od otisku pro `false` a otisk pro `false` od otisku bez pole (důvod: „nevím“ není totéž co „vypnuto“).

**Meze:** Otisk pro `true` a bez pole se neporovnává. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-bb295bedda5d19e7"></a>
#### 9. Zapnutí přepínače Nerušit se do mostu propíše hned

**ID:** `SYMBOL-bb295bedda5d19e7` · **Volání:** ř. 154 · **Callback:** `154–170` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `zapnutí přepínače se do mostu propíše OKAMŽITĚ`

**Příprava:** `prefsWith` s prázdnou mapou; `_FakeDndPlatform(granted: true)`; [`AlarmDndService.setEnabled`](../mobile/alarm-dnd.md#symbol-825ab30f7897ef8a)(`true`); `prefs.reload()`.

**Požadovaný assert contract:** `MonitorHeartbeatReporter.prefDndBypassActive` je `true` (důvod: do 8/2026 tu zůstala hodnota z posledního startu aplikace) a `prefPermDndPolicy` je `true`.

**Meze:** „Okamžitě“ znamená po návratu z `setEnabled`; čas se neměří. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-e32a5ffa12f77246"></a>
#### 10. Vypnutí přepínače se propíše jako doložené false

**ID:** `SYMBOL-e32a5ffa12f77246` · **Volání:** ř. 172 · **Callback:** `172–185` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `` vypnutí přepínače se propíše taky (doložené `false`) ``

**Příprava:** `_FakeDndPlatform(granted: true)`; `setEnabled(true)` a potom `setEnabled(false)`; `reload()`.

**Požadovaný assert contract:** `prefDndBypassActive` je `false` (důvod: uživatel bypass nechce, to je fakt, ne „nevím“).

**Meze:** `prefPermDndPolicy` se tu nekontroluje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-8a5c2110d7ef374f"></a>
#### 11. Nedostupný nativní kanál: do mostu jde „nevím“, ne false

**ID:** `SYMBOL-8a5c2110d7ef374f` · **Volání:** ř. 187 · **Callback:** `189–213` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `` ⛔ nedostupný nativní kanál → do mostu jde „nevím" (klíč chybí), NIKDY `false` ``

**Příprava:** [`AlarmDndService.refresh`](../mobile/alarm-dnd.md#symbol-297c35e73fc44c9f) s `_ThrowingDndPlatform()`; `reload()`.

**Požadovaný assert contract:** Stav `s`: `channelReady` je `false` a `lowChannelId` je `AlarmDndService.legacyLowChannelId` (komentář: fail-safe pro UI a volbu kanálu zůstává); `platformKnown` je `false`; `activeOrUnknown` a `policyGrantedOrUnknown` jsou `null`. V prefs chybí klíče `prefDndBypassActive` (důvod: tvrdit „Nerušit umlčí alarm“ na základě mrtvého kanálu je poplach, který nejde umlčet) i `prefPermDndPolicy`.

**Meze:** Zobrazení alarmu se nekontroluje; jde jen o stav a klíče prefs. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-4c08a2d2d10edc62"></a>
#### 12. Kanál vrátí null: stejné „nevím“ jako při výjimce

**ID:** `SYMBOL-4c08a2d2d10edc62` · **Volání:** ř. 215 · **Callback:** `215–227` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `kanál mlčí (vrátí null) = totéž jako výjimka: „nevím"`

**Příprava:** `refresh` s `_SilentDndPlatform()`; `reload()`.

**Požadovaný assert contract:** `platformKnown` je `false`, `activeOrUnknown` je `null` a klíč `prefDndBypassActive` v prefs chybí.

**Meze:** Na rozdíl od případu č. 11 se `channelReady`, `lowChannelId`, `policyGrantedOrUnknown` ani klíč `prefPermDndPolicy` nekontrolují. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-a4495ddc06fd9d21"></a>
#### 13. Uživatel Nerušit nechce: fakt platí i při mrtvém kanálu

**ID:** `SYMBOL-a4495ddc06fd9d21` · **Volání:** ř. 229 · **Callback:** `229–243` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `⛔ „uživatel to nechce" je fakt i při mrtvém kanálu`

**Příprava:** `prefsWith` s `AlarmDndService.prefEnabled: false`; `refresh` s `_ThrowingDndPlatform()`; `reload()`.

**Požadovaný assert contract:** `activeOrUnknown` je `false` a `prefDndBypassActive` je `false` (komentář: `wanted` se čte z prefs, ne z nativní strany).

**Meze:** — Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-b045c0c91359aadb"></a>
#### 14. Most nepřepíše ostatní oprávnění

**ID:** `SYMBOL-b045c0c91359aadb` · **Volání:** ř. 245 · **Callback:** `245–264` · **Skupina:** [`main.@group:3`](#symbol-19d7ae9893c90791) · **Původní název:** `most nepřepisuje ostatní oprávnění (částečný zápis)`

**Příprava:** `prefsWith` s 3 klíči oprávnění (`prefPermNotifications` a `prefPermBattery` `true`, `prefPermExactAlarms` `false`); `refresh` s `_FakeDndPlatform(granted: true)`; `reload()`.

**Požadovaný assert contract:** Každý z 3 klíčů má po obnovení původní hodnotu.

**Meze:** Klíče mostu Nerušit se tu nekontrolují. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-703c7767a88ed846"></a>
#### 15. Server bez čerstvých dat má vlastní text bez Libre a senzoru

**ID:** `SYMBOL-703c7767a88ed846` · **Volání:** ř. 269 · **Callback:** `270–275` · **Skupina:** [`main.@group:4`](#symbol-98b5d45bf4073f71) · **Původní název:** `server bez čerstvých dat má VLASTNÍ kód, ne „senzor neposílá data"`

**Příprava:** [`bgMonitorErrorLabel`](../mobile/nastaveni-obrazovka.md#symbol-efc287170effd5dd)(`server_no_readings`).

**Požadovaný assert contract:** Text malými písmeny neobsahuje `libre` ani `senzor`; text obsahuje `server`.

**Meze:** Přesné znění textu test neuvádí. Vazba: bez CALC karty (text chyby a rozpoznání zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-67800cae83e0c3b1"></a>
#### 16. Serverové kódy nezmiňují Libre

**ID:** `SYMBOL-67800cae83e0c3b1` · **Volání:** ř. 277 · **Callback:** `277–291` · **Skupina:** [`main.@group:4`](#symbol-98b5d45bf4073f71) · **Původní název:** `serverové kódy nikde nezmiňují Libre`

**Příprava:** Smyčka přes 5 kódů (`server_no_readings`, `server_pull_exception`, `server_http_500`, `push_http_502`, `no_backend_token`).

**Požadovaný assert contract:** U každého kódu text malými písmeny neobsahuje `libre` (důvod: kód je o serverové cestě).

**Meze:** — Vazba: bez CALC karty (text chyby a rozpoznání zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d53df2b15c7f50d8"></a>
#### 17. Libreovské kódy jmenují cestu LibreLinkUp, ne poruchu senzoru

**ID:** `SYMBOL-d53df2b15c7f50d8` · **Volání:** ř. 293 · **Callback:** `293–306` · **Skupina:** [`main.@group:4`](#symbol-98b5d45bf4073f71) · **Původní název:** `libreovské kódy přiznají, že jde o LibreLinkUp cestu`

**Příprava:** Smyčka přes 2 kódy (`llu_no_data`, `no_readings`).

**Požadovaný assert contract:** Text obsahuje `LibreLinkUp` a malými písmeny neobsahuje `senzor neposílá` (důvod: kód nesmí tvrdit poruchu senzoru).

**Meze:** Komentář o dřívějším překladu je historie. Vazba: bez CALC karty (text chyby a rozpoznání zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-72c1f59f6c7e0b5f"></a>
#### 18. Zdroj Dexcom se pozná jen na pozitivní důkaz

**ID:** `SYMBOL-72c1f59f6c7e0b5f` · **Volání:** ř. 308 · **Callback:** `308–316` · **Skupina:** [`main.@group:4`](#symbol-98b5d45bf4073f71) · **Původní název:** `zdroj čtení se pozná jen na POZITIVNÍ důkaz`

**Příprava:** [`BackgroundCgmService.isDexcomSource`](../mobile/cgm-provozni-stav.md#symbol-e5b454bbc709281f) pro `dexcom_g7`, `DEXCOM_ONE_PLUS`, `null`, `server` a `libre_api`.

**Požadovaný assert contract:** Pro `dexcom_g7` a `DEXCOM_ONE_PLUS` `true`; pro `null`, `server` a `libre_api` `false`.

**Meze:** Komentář o zbytkovém zrcadle LLU zdůvodňuje očekávání; zahazování zrcadla se nezkouší. Vazba: bez CALC karty (text chyby a rozpoznání zdroje; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-34c224a45ea0a1ce"></a>
#### `main`

**ID:** `SYMBOL-34c224a45ea0a1ce` · **Umístění:** `35–318` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 4 skupiny a definuje lokální funkci [`main.prefsWith`](#symbol-4859e86012150580); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`.

<a id="symbol-4859e86012150580"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-4859e86012150580` · **Umístění:** `38–42` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-34c224a45ea0a1ce)

Asynchronní lokální funkce: nastaví počáteční hodnoty `SharedPreferences` na danou mapu, zavolá `resetStatic()` a vrátí novou instanci. Podle výskytu jména ve zdroji ho používá 10 z 18 případů modulu (č. 1, 2, 3, 5, 9, 10, 11, 12, 13, 14); dále registrace [`main.@setUp:1`](#symbol-6ec2f2ddd8b0ba17).

<a id="symbol-6ec2f2ddd8b0ba17"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-6ec2f2ddd8b0ba17` · **Volání:** ř. 44 · **Umístění:** `44–46` · **Role:** registrační kořen

Lifecycle před každým případem: `prefsWith` s prázdnou mapou.

<a id="symbol-9d690fc5a911dfbf"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9d690fc5a911dfbf` · **Volání:** ř. 49 · **Umístění:** `49–99` · **Role:** registrační kořen

Skupina `monitoring: „nevím" ≠ „uživatel vypnul"` registruje 5 případů (č. 1, 2, 3, 4, 5).

<a id="symbol-b346773cb02de7c9"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b346773cb02de7c9` · **Volání:** ř. 102 · **Umístění:** `102–150` · **Role:** registrační kořen

Skupina `změnová cesta: přepnutí se pošle BRZY, ne za 30 minut` registruje 3 případy (č. 6, 7, 8). Konstanty skupiny: `t0` (ms epochy) a otisky `fpA` a `fpB`.

<a id="symbol-a5020aebaa697d90"></a>
#### `main.@group:2.@test:2.at`

**ID:** `SYMBOL-a5020aebaa697d90` · **Umístění:** `123–130` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2.@test:2`](#symbol-84d0037ae597935e)

Lokální šipková funkce případu č. 7: [`MonitorHeartbeatReporter.shouldSendNow`](../mobile/monitor-heartbeat-reporter.md#symbol-dc41bc788eb2e557) s `force: false`, `nowMs` = `t0` + zadaný počet minut v ms, `lastSentAtMs: t0`, `lastFingerprint: fpA` a `currentFingerprint` = argument `fp`. Případ ji volá na ř. 131–134.

<a id="symbol-19d7ae9893c90791"></a>
#### `main.@group:3`

**ID:** `SYMBOL-19d7ae9893c90791` · **Volání:** ř. 153 · **Umístění:** `153–265` · **Role:** registrační kořen

Skupina `Nerušit: most do tepu drží krok s přepínačem` registruje 6 případů (č. 9, 10, 11, 12, 13, 14).

<a id="symbol-98b5d45bf4073f71"></a>
#### `main.@group:4`

**ID:** `SYMBOL-98b5d45bf4073f71` · **Volání:** ř. 268 · **Umístění:** `268–317` · **Role:** registrační kořen

Skupina `Dexcom-only uživatel nesmí dostat Libre hlášku` registruje 4 případy (č. 15, 16, 17, 18).

<a id="symbol-4c981cb9663aef63"></a>
#### `_FakeDndPlatform`

**ID:** `SYMBOL-4c981cb9663aef63` · **Umístění:** `320–341` · **Role:** třída na oko

Nativní strana Nerušit na oko, implementuje [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4) (dokumentační komentář: bez Androidu, odpovídá jasně `true`/`false`). Pole `granted` a `created` (výchozí `false`). Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 9, 10, 14).

<a id="symbol-98b5497bf3ebc789"></a>
#### `_FakeDndPlatform.new`

**ID:** `SYMBOL-98b5497bf3ebc789` · **Umístění:** `322` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-4c981cb9663aef63)

Povinný pojmenovaný `granted`.

<a id="symbol-600f76be1a248685"></a>
#### `_FakeDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-600f76be1a248685` · **Umístění:** `327–328` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-4c981cb9663aef63)

Vrátí `granted`.

<a id="symbol-9fe15da5eb435813"></a>
#### `_FakeDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-9fe15da5eb435813` · **Umístění:** `330–331` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-4c981cb9663aef63)

Vrátí `true`.

<a id="symbol-bc24a496f77d3ee6"></a>
#### `_FakeDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-bc24a496f77d3ee6` · **Umístění:** `333–337` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-4c981cb9663aef63)

Při `granted` nastaví `created = true`; vrátí `created`.

<a id="symbol-2ea865530ab241b4"></a>
#### `_FakeDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-2ea865530ab241b4` · **Umístění:** `339–340` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-4c981cb9663aef63)

Vrátí `created`.

<a id="symbol-13e7ac4ec4911535"></a>
#### `_ThrowingDndPlatform`

**ID:** `SYMBOL-13e7ac4ec4911535` · **Umístění:** `343–360` · **Role:** třída na oko

Nativní strana na oko (dokumentační komentář: kanál není k dispozici, chybí plugin nebo background isolát, proto výjimka). Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 11, 13).

<a id="symbol-d02fee8a2e245625"></a>
#### `_ThrowingDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-d02fee8a2e245625` · **Umístění:** `345–347` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-13e7ac4ec4911535)

Vyhodí `StateError` (simulace selhání nativní strany).

<a id="symbol-dad4779fca4364ea"></a>
#### `_ThrowingDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-dad4779fca4364ea` · **Umístění:** `349–351` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-13e7ac4ec4911535)

Vyhodí `StateError` (simulace).

<a id="symbol-f3497430e54deb66"></a>
#### `_ThrowingDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-f3497430e54deb66` · **Umístění:** `353–355` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-13e7ac4ec4911535)

Vyhodí `StateError` (simulace).

<a id="symbol-8262c155b767c41c"></a>
#### `_ThrowingDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-8262c155b767c41c` · **Umístění:** `357–359` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-13e7ac4ec4911535)

Vyhodí `StateError` (simulace).

<a id="symbol-5a51488409cdbb02"></a>
#### `_SilentDndPlatform`

**ID:** `SYMBOL-5a51488409cdbb02` · **Umístění:** `362–376` · **Role:** třída na oko

Nativní strana na oko (dokumentační komentář: kanál odpoví `null`, například starší nativní implementace nebo jiný isolát; nesmí se to překlopit na `false`). Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 12).

<a id="symbol-c52a490c7a392cd5"></a>
#### `_SilentDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-c52a490c7a392cd5` · **Umístění:** `365–366` · **Role:** člen třídy · **Vlastník:** [`_SilentDndPlatform`](#symbol-5a51488409cdbb02)

Vrátí `null`.

<a id="symbol-aab067c990331f00"></a>
#### `_SilentDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-aab067c990331f00` · **Umístění:** `368–369` · **Role:** člen třídy · **Vlastník:** [`_SilentDndPlatform`](#symbol-5a51488409cdbb02)

Vrátí `null`.

<a id="symbol-687f851f306ff622"></a>
#### `_SilentDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-687f851f306ff622` · **Umístění:** `371–372` · **Role:** člen třídy · **Vlastník:** [`_SilentDndPlatform`](#symbol-5a51488409cdbb02)

Vrátí `null`.

<a id="symbol-2b695cb89d3d64ad"></a>
#### `_SilentDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-2b695cb89d3d64ad` · **Umístění:** `374–375` · **Role:** člen třídy · **Vlastník:** [`_SilentDndPlatform`](#symbol-5a51488409cdbb02)

Vrátí `null`.

## Modul 7: `notification_rearm_test.dart`

**Zdroj:** `mobile/test/core/services/notification_rearm_test.dart`

Mobilní modul (N-ALARM2, 24. 8. 2026) hlídá podle hlavičky, že přesný budík se nasadí i bez běhu smyčky na pozadí (v Doze je přiškrcená). Hlavička vyjmenovává vlastnosti, které odpovídají skupinám modulu: nasazení bez smyčky a na týden dopředu, přežití restartu telefonu (fronta a markery v prefs), deduplikace na právě jednu notifikaci a smyčka jako pojistka. Testuje [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e), [`InsulinDoseReminderService.reconcileDeliveredAlarm`](../mobile/denni-pripominka-stav.md#symbol-9f18de6110638e08), [`InsulinDoseReminderService.followUpNotifId`](../mobile/denni-pripominka-plan.md#symbol-fb3356f43114a8c5), [`InsulinDoseReminderService.dayKey`](../mobile/denni-pripominka-plan.md#symbol-6d28a082e63e4261), [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518), [`ScheduledNotificationQueue.reconcileAlarms`](../mobile/fronta-planovanych-oznameni.md#symbol-7484c51c3692b9e4), [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70), [`ExactAlarmScheduler.isArmedFor`](../mobile/presne-budiky.md#symbol-5ed04e2dffbf7e2d), [`ExactAlarmScheduler.armedSeries`](../mobile/presne-budiky.md#symbol-72aa7e09e6540f72) a [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b). Hodnoty `InsulinDoseReminderService.armWindowOccurrences` a `ExactAlarmScheduler.fallbackGrace` test neuvádí; počet následných výskytů zapisuje jen aserce `seriesBefore.length` s hodnotou `6`. Brána na oko `_FakeGateway` (`scheduled` = „AlarmManager“) počítá volání plánování. Glykémii ani alarm glykémie modul nepoužívá.

### Dohledatelné test cases

<a id="symbol-780b0eee7bff898a"></a>
#### 1. Připomínka dávky nasadí celou týdenní sérii bez smyčky

**ID:** `SYMBOL-780b0eee7bff898a` · **Volání:** ř. 45 · **Callback:** `46–84` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `připomínka dávky: 7 výskytů dopředu (týden bez otevření appky)`

**Příprava:** `enabledDosePrefs()` (8:00); [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) v čase 24. 8. 2026 6:30 (komentář: totéž, co dělá start aplikace nebo návrat do popředí, bez `_bgSyncCGM`).

**Požadovaný assert contract:** `gw.scheduled.length` je `armWindowOccurrences` (důvod: primární + 6 následných = celý týden); primární `notifId` je na `DateTime(2026, 8, 24, 8)`; pro `i` od 1 do `armWindowOccurrences` − 1 je [`InsulinDoseReminderService.followUpNotifId`](../mobile/denni-pripominka-plan.md#symbol-fb3356f43114a8c5)(`i`) na `DateTime(2026, 8, 24 + i, 8)`; každé následné ID je ≥ 7000 a různé od `notifId`.

**Meze:** Komentář (ř. 76–77) vyjmenovává obsazená pásma ID a pásmo senzoru zapisuje bez horní meze („6100+ senzor“); aserce požaduje jen ≥ 7000, což do pásma zapsaného jako „6100+“ spadá. Platí kód (FIND-D3-1440). Že série má 7 výskytů, uvádí jen název. Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-bdf89b8bd4952291"></a>
#### 2. Opakované nasazení nedělá žádné volání plánování navíc

**ID:** `SYMBOL-bdf89b8bd4952291` · **Volání:** ř. 86 · **Callback:** `86–97` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `opakované volání nedělá žádný platform call navíc`

**Příprava:** `enabledDosePrefs()`; 3 volání `ensureAlarmArmed` ve stejném čase 24. 8. 2026 6:30.

**Požadovaný assert contract:** `gw.scheduleCalls` po druhém a třetím volání je stejné jako po prvním (důvod: baterie).

**Meze:** — Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-a801df8827cbebd8"></a>
#### 3. Okno se po cinknutí posune o den, ne o celý týden

**ID:** `SYMBOL-a801df8827cbebd8` · **Volání:** ř. 99 · **Callback:** `99–131` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `okno se posouvá po dnech, ne po celém týdnu naráz`

**Příprava:** `ensureAlarmArmed` v 6:30; `kLastFiredDate` = [`InsulinDoseReminderService.dayKey`](../mobile/denni-pripominka-plan.md#symbol-6d28a082e63e4261)(24. 8. 2026) (komentář: den 1 cinkl); `ensureAlarmArmed` v 8:05.

**Požadovaný assert contract:** Primární `notifId` je na `DateTime(2026, 8, 25, 8)`; `gw.scheduled.length` je `armWindowOccurrences` (důvod: pořád týden dopředu); každý nasazený čas je po 24. 8. 2026 8:05.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-c324034a906aea03"></a>
#### 4. Vypnutí připomínky zruší primární i následné budíky

**ID:** `SYMBOL-c324034a906aea03` · **Volání:** ř. 133 · **Callback:** `133–158` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `vypnutí připomínky zruší VŠECHNY budíky včetně následných`

**Příprava:** `ensureAlarmArmed` v 6:30 (`gw.scheduled` není prázdné); `kEnabled = false`; `ensureAlarmArmed` v 6:31.

**Požadovaný assert contract:** `gw.scheduled` je prázdné (důvod: nesmí zbýt visící budík) a [`ExactAlarmScheduler.armedSeries`](../mobile/presne-budiky.md#symbol-72aa7e09e6540f72) pro `notifId` je prázdná.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-80d3dc1b92e3abc7"></a>
#### 5. Fronta: chybějící budík se nasadí před termínem bez smyčky

**ID:** `SYMBOL-80d3dc1b92e3abc7` · **Volání:** ř. 160 · **Callback:** `161–188` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `fronta: chybějící budík se nasadí PŘED termínem, bez smyčky`

**Příprava:** Položka `id: 6102` (konec senzoru) na 24. 8. 2026 20:00 zařazená přes [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) s branou bez oprávnění (`denied.scheduled` je prázdné; komentář: přesné alarmy nebyly povolené); nová brána a [`ScheduledNotificationQueue.reconcileAlarms`](../mobile/fronta-planovanych-oznameni.md#symbol-7484c51c3692b9e4) v 9:00.

**Požadovaný assert contract:** Výsledek je 1; `gw.scheduled[6102]` je `fireAt`; [`ExactAlarmScheduler.isArmedFor`](../mobile/presne-budiky.md#symbol-5ed04e2dffbf7e2d) pro 6102 a `fireAt` vrátí `true`.

**Meze:** Povolení oprávnění uživatelem napodobuje jen nová brána. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-b9868f36547c1c57"></a>
#### 6. Fronta: budík zmizel, reconcile ho vrátí a fronta zůstane

**ID:** `SYMBOL-b9868f36547c1c57` · **Volání:** ř. 190 · **Callback:** `191–220` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `fronta: OEM zabil budík → reconcile ho vrátí (a nesahá na dedup)`

**Příprava:** Položka `id: 30` (pizza) na 20:00 zařazená s branou `gw`; `gw.scheduled.remove(30)` (komentář: Samsung „Sleeping apps“, marker v prefs zůstal); `reconcileAlarms` v 9:00.

**Požadovaný assert contract:** Výsledek je 1 (důvod: mezera se má najít před termínem); `gw.scheduled[30]` je `fireAt`; text fronty obsahuje `"id":30`.

**Meze:** Název zmiňuje dedup; test kontroluje jen, že položka zůstala ve frontě. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-6691ef5b093b5e57"></a>
#### 7. Fronta: co sedí, se znovu nenasazuje

**ID:** `SYMBOL-6691ef5b093b5e57` · **Volání:** ř. 222 · **Callback:** `222–244` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `fronta: co sedí, se znovu nenasazuje (baterie)`

**Příprava:** Položka `id: 42` (tlak) na 25. 8. 2026 8:30; uloží `scheduleCalls` po zařazení; `reconcileAlarms` 24. 8. v 9:00.

**Požadovaný assert contract:** Výsledek je 0 a `scheduleCalls` se nezměnil.

**Meze:** — Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-06551d8e79580be4"></a>
#### 8. Fronta: reconcile nesahá na položky po termínu

**ID:** `SYMBOL-06551d8e79580be4` · **Volání:** ř. 246 · **Callback:** `246–267` · **Skupina:** [`main.@group:1`](#symbol-88e5b06f070c7684) · **Původní název:** `fronta: reconcile NESAHÁ na položky, kterým už nastal čas`

**Příprava:** Brána bez oprávnění; položka `id: 30` na 24. 8. 2026 8:00; `reconcileAlarms` v 9:00 (komentář: termín už minul).

**Požadovaný assert contract:** Výsledek je 0 (důvod: doručení propadlých je práce `drain()`) a `gw.shown` je prázdné.

**Meze:** `drain` se tu nevolá. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-872d5c40774f2db4"></a>
#### 9. Restart: fronta a markery přežijí a budíky se obnoví

**ID:** `SYMBOL-872d5c40774f2db4` · **Volání:** ř. 272 · **Callback:** `272–297` · **Skupina:** [`main.@group:2`](#symbol-8641bd1163c8c953) · **Původní název:** `fronta i markery přežijí a budíky se po startu obnoví`

**Příprava:** Položka `id: 50` (kontrola) na 26. 8. 2026 8:00 zařazená s branou `beforeReboot`; nová prázdná brána `afterReboot` (komentář: nový gateway = prázdný AlarmManager); `reconcileAlarms` 24. 8. v 10:00.

**Požadovaný assert contract:** Výsledek je 1 a `afterReboot.scheduled[50]` je `fireAt`.

**Meze:** Restart napodobuje jen nová brána; prefs zůstávají táž instance. Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-10563aba6c597a51"></a>
#### 10. Restart: připomínka dávky se znovu nasadí na celý týden

**ID:** `SYMBOL-10563aba6c597a51` · **Volání:** ř. 299 · **Callback:** `300–327` · **Skupina:** [`main.@group:2`](#symbol-8641bd1163c8c953) · **Původní název:** `připomínka dávky se po restartu nasadí znovu na celý týden`

**Příprava:** `ensureAlarmArmed` s branou `beforeReboot` v 6:30; potom s branou `afterReboot` v 6:31 a `force: true` (komentář: po restartu to dělá `checkAndReschedule` při startu aplikace).

**Požadovaný assert contract:** `afterReboot.scheduled.length` je `armWindowOccurrences` a primární `notifId` je na `DateTime(2026, 8, 24, 8)`.

**Meze:** `checkAndReschedule` se nevolá; test volá přímo `ensureAlarmArmed`. Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-dc1f10716797cceb"></a>
#### 11. Budík vystřelil, návrat do popředí a smyčka: žádný duplikát

**ID:** `SYMBOL-dc1f10716797cceb` · **Volání:** ř. 332 · **Callback:** `333–378` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `budík vystřelil + návrat do popředí + smyčka = jedna notifikace`

**Příprava:** `ensureAlarmArmed` v 6:30; `simulateAlarmFired(notifId)` (8:00); [`InsulinDoseReminderService.reconcileDeliveredAlarm`](../mobile/denni-pripominka-stav.md#symbol-9f18de6110638e08) v 8:05; `ensureAlarmArmed` v 8:05; [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b) v 9:30.

**Požadovaný assert contract:** Po dorovnání je `kLastFiredDate` `dayKey(24. 8. 2026)` (důvod: stopa „budík doručil“ se musí zapsat do existujícího markeru). Na konci je `gw.shown` prázdné (důvod: žádný duplikát) a primární `notifId` je na `DateTime(2026, 8, 25, 8)` (důvod: zítřek je nasazený).

**Meze:** — Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-81411ff8da81d2ed"></a>
#### 12. Otevření aplikace uvnitř grace okna nevyrobí duplikát

**ID:** `SYMBOL-81411ff8da81d2ed` · **Volání:** ř. 386 · **Callback:** `386–426` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `otevření appky UVNITŘ grace okna NESMÍ vyrobit duplikát`

**Příprava:** `ensureAlarmArmed` v 6:30; `simulateAlarmFired(notifId)`; `ensureAlarmArmed` v 8:01 s `force: true`; `checkDailyDoseReminderForTest` v 8:02 a v 8:06.

**Požadovaný assert contract:** Po nasazení v 8:01 je `kLastFiredDate` `dayKey(24. 8. 2026)` (důvod: dorovnání musí proběhnout dřív, než se marker přepíše); na konci je `gw.shown` prázdné (důvod: duplikát po otevření v grace okně).

**Meze:** Komentář u volání v 8:02 (ř. 412) ho popisuje jako druhé otevření aplikace; kód ale volá `checkDailyDoseReminderForTest`, tedy totéž volání jako v 8:06, které komentář (ř. 418) nazývá běžným cyklem smyčky. Platí kód (FIND-D3-1441). Komentář nad případem (ř. 380–385) o tříminutovém `fallbackGrace` je tvrzení o produkci; hodnota se zde nečetla. Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-039dd2e28d474bbd"></a>
#### 13. Budík nevystřelil: den se neoznačí a smyčka doručí

**ID:** `SYMBOL-039dd2e28d474bbd` · **Volání:** ř. 431 · **Callback:** `431–464` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `budík NEvystřelil → smyčka musí doručit (nic se neumlčí)`

**Příprava:** `ensureAlarmArmed` v 6:30 bez `simulateAlarmFired`; `ensureAlarmArmed` v 8:01 s `force: true`; `checkDailyDoseReminderForTest` v 8:06.

**Požadovaný assert contract:** `kLastFiredDate` není `dayKey(24. 8. 2026)` (důvod: nedoručený budík se nesmí vydávat za doručený); `gw.shown` obsahuje `notifId` (důvod: smyčka je pojistka).

**Meze:** Komentář nad případem (ř. 428–430) zdůvodňuje párový test proti přehnané opravě. Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-f89f75246435c13b"></a>
#### 14. Doručil následný budík série: smyčka mlčí a označí jeho den

**ID:** `SYMBOL-f89f75246435c13b` · **Volání:** ř. 466 · **Callback:** `467–497` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `doručil NÁSLEDNÝ budík ze série → smyčka mlčí (týden bez smyčky)`

**Příprava:** `ensureAlarmArmed` v 6:30; `followUpId` = `followUpNotifId(2)` je na `DateTime(2026, 8, 26, 8)`; `simulateAlarmFired(followUpId)`; `checkDailyDoseReminderForTest` 26. 8. v 9:00 (komentář: smyčka do té doby neběžela).

**Požadovaný assert contract:** `gw.shown` je prázdné (důvod: budík ze série doručil) a `kLastFiredDate` je `dayKey(26. 8. 2026)`.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-f1132f9f5e4df4d9"></a>
#### 15. Reconcile neumlčí připomínku, když budík ještě visí

**ID:** `SYMBOL-f1132f9f5e4df4d9` · **Volání:** ř. 499 · **Callback:** `499–527` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `reconcile NIKDY neumlčí připomínku, když budík ještě visí`

**Příprava:** `ensureAlarmArmed` v 6:30; budík nevystřelil; `reconcileDeliveredAlarm` v 8:30; `checkDailyDoseReminderForTest` v 8:30.

**Požadovaný assert contract:** Po dorovnání je `kLastFiredDate` `null` (důvod: jinak by dnešek propadl); smyčka potom zobrazí `<int>[notifId]`.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-28eceb4264aecea0"></a>
#### 16. Nezjistitelné budíky: reconcile nic neoznačí

**ID:** `SYMBOL-28eceb4264aecea0` · **Volání:** ř. 529 · **Callback:** `530–552` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `fail-open: nezjistitelné budíky → reconcile radši nedělá nic`

**Příprava:** `ensureAlarmArmed` v 6:30; `simulateAlarmFired(notifId)`; `gw.pendingUnknown = true`; `reconcileDeliveredAlarm` v 8:30.

**Požadovaný assert contract:** `kLastFiredDate` je `null` (důvod: pochybnost nesmí vést k umlčení připomínky).

**Meze:** Smyčka se tu nevolá; zda by připomínka přišla podruhé, test nekontroluje. Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md).

<a id="symbol-96e49e6d6a51e9a1"></a>
#### 17. Snooze přes půlnoc doručený budíkem neoznačí den

**ID:** `SYMBOL-96e49e6d6a51e9a1` · **Volání:** ř. 554 · **Callback:** `554–588` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `snooze doručený budíkem NEoznačí den (snooze přes půlnoc)`

**Příprava:** `enabledDosePrefs(hour: 23, minute: 30)`; `kSnoozeUntilMs` = 25. 8. 2026 0:35 (komentář: „Odložit“ ve 23:35); `ensureAlarmArmed` 24. 8. ve 23:35 s `force: true`; `simulateAlarmFired(notifId)`; `reconcileDeliveredAlarm` 25. 8. v 0:45.

**Požadovaný assert contract:** `gw.scheduled[notifId]` je čas odložení; po dorovnání je `kSnoozeUntilMs` `null` (důvod: snooze je vyřízený) a `kLastFiredDate` `null` (důvod: označit 25. 8. by umlčelo připomínku celého dalšího dne).

**Meze:** — Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md).

<a id="symbol-328bffa6cd0582c0"></a>
#### 18. Opakovaný reconcile nic nerozbije

**ID:** `SYMBOL-328bffa6cd0582c0` · **Volání:** ř. 590 · **Callback:** `590–614` · **Skupina:** [`main.@group:3`](#symbol-3607eeb702110c4f) · **Původní název:** `reconcile je idempotentní — dvakrát po sobě nic nerozbije`

**Příprava:** `ensureAlarmArmed` v 6:30; `simulateAlarmFired(notifId)`; 2 volání `reconcileDeliveredAlarm` v 8:30; `checkDailyDoseReminderForTest` v 8:30.

**Požadovaný assert contract:** `gw.shown` je prázdné a `kLastFiredDate` je `dayKey(24. 8. 2026)`.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-18d5a6ed53e89dab"></a>
#### 19. Budíky nejdou nasadit: doručí smyčka

**ID:** `SYMBOL-18d5a6ed53e89dab` · **Volání:** ř. 619 · **Callback:** `619–634` · **Skupina:** [`main.@group:4`](#symbol-9eeff8ca1f096ea2) · **Původní název:** `budíky vůbec nejdou nasadit → doručí smyčka (jako dosud)`

**Příprava:** Brána bez oprávnění; `checkDailyDoseReminderForTest` 24. 8. 2026 v 8:00:30.

**Požadovaný assert contract:** `gw.shown` je `<int>[notifId]` a `kLastFiredDate` je `dayKey(24. 8. 2026)`.

**Meze:** — Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-77d581eb366a771b"></a>
#### 20. Smyčka spotřebuje jen svůj výskyt, zbytek týdne zůstane nasazený

**ID:** `SYMBOL-77d581eb366a771b` · **Volání:** ř. 636 · **Callback:** `637–667` · **Skupina:** [`main.@group:4`](#symbol-9eeff8ca1f096ea2) · **Původní název:** `smyčka spotřebuje jen SVŮJ výskyt, zbytek týdne zůstane nasazený`

**Příprava:** `ensureAlarmArmed` v 6:30; `seriesBefore` = [`ExactAlarmScheduler.armedSeries`](../mobile/presne-budiky.md#symbol-72aa7e09e6540f72) pro `notifId`; `checkDailyDoseReminderForTest` v 8:05 (komentář: budík dnešek nedoručil, po grace doručí smyčka).

**Požadovaný assert contract:** `seriesBefore.length` je 6; `gw.shown` je `<int>[notifId]`; pro `i` od 1 do `armWindowOccurrences` − 1 není `gw.scheduled[followUpNotifId(i)]` `null`.

**Meze:** Že 8:05 leží za grace oknem, je předpoklad komentáře. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md), [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-917029f1d86eeb29"></a>
#### 21. Souběh instancí: právě jedna notifikace

**ID:** `SYMBOL-917029f1d86eeb29` · **Volání:** ř. 669 · **Callback:** `670–690` · **Skupina:** [`main.@group:4`](#symbol-9eeff8ca1f096ea2) · **Původní název:** `souběh smyčky a návratu do popředí → právě JEDNA notifikace`

**Příprava:** `enabledDosePrefs()`; `prefsA`, `resetStatic()`, `prefsB`, `prefsA.reload()` a `prefsB.reload()`; `gwA` a `gwB` bez oprávnění; `Future.wait` s voláním `checkDailyDoseReminderForTest` pro každou instanci v 8:01.

**Požadovaný assert contract:** Součet `gwA.shown.length + gwB.shown.length` je 1.

**Meze:** Název mluví o návratu do popředí; souběžná volání jsou ale `checkDailyDoseReminderForTest` v jednom isolátu. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-884cee7f874dd324"></a>
#### 22. drain doručí propadlou položku bez budíku

**ID:** `SYMBOL-884cee7f874dd324` · **Volání:** ř. 692 · **Callback:** `692–714` · **Skupina:** [`main.@group:4`](#symbol-9eeff8ca1f096ea2) · **Původní název:** `drain pořád doručí propadlou položku, které chybí budík`

**Příprava:** Brána bez oprávnění; položka `id: 30` na 8:00; [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70) v `fireAt` + 1 sekunda.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]`.

**Meze:** — Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-3beed6d86b1c7027"></a>
#### `main`

**ID:** `SYMBOL-3beed6d86b1c7027` · **Umístění:** `9–716` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 4 skupiny a definuje lokální funkci [`main.enabledDosePrefs`](#symbol-ee7f4992b46c8b72); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Dokumentační komentář (ř. 9–21) popisuje opravu N-ALARM2 a hlídané vlastnosti.

<a id="symbol-56cdf7e2a24598fd"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-56cdf7e2a24598fd` · **Volání:** ř. 25 · **Umístění:** `25–28` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences` a `SharedPreferences.resetStatic()`.

<a id="symbol-ee7f4992b46c8b72"></a>
#### `main.enabledDosePrefs`

**ID:** `SYMBOL-ee7f4992b46c8b72` · **Umístění:** `30–41` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-3beed6d86b1c7027)

Asynchronní lokální funkce: zapne připomínku dávky, nastaví hodinu a minutu z pojmenovaných parametrů (výchozí 8 a 0), jednotky 22 a typ `long`; vrátí instanci prefs. Podle výskytu jména ve zdroji ho používá 16 z 22 případů modulu (č. 1, 2, 3, 4, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21).

<a id="symbol-88e5b06f070c7684"></a>
#### `main.@group:1`

**ID:** `SYMBOL-88e5b06f070c7684` · **Volání:** ř. 44 · **Umístění:** `44–268` · **Role:** registrační kořen

Skupina `Budík se nasadí BEZ běhu background smyčky` registruje 8 případů (č. 1, 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-8641bd1163c8c953"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8641bd1163c8c953` · **Volání:** ř. 271 · **Umístění:** `271–328` · **Role:** registrační kořen

Skupina `Nasazení přežije restart telefonu` registruje 2 případy (č. 9, 10).

<a id="symbol-3607eeb702110c4f"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3607eeb702110c4f` · **Volání:** ř. 331 · **Umístění:** `331–615` · **Role:** registrační kořen

Skupina `Dedup pořád doručí PRÁVĚ JEDNU notifikaci` registruje 8 případů (č. 11, 12, 13, 14, 15, 16, 17, 18).

<a id="symbol-9eeff8ca1f096ea2"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9eeff8ca1f096ea2` · **Volání:** ř. 618 · **Umístění:** `618–715` · **Role:** registrační kořen

Skupina `Smyčka zůstává funkční pojistkou` registruje 4 případy (č. 19, 20, 21, 22).

<a id="symbol-a286a8e2bfbb78ed"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-a286a8e2bfbb78ed` · **Umístění:** `718–768` · **Role:** třída na oko

Brána notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db). Dokumentační komentář: plugin nejde podědit (privátní konstruktor), proto tento šev existuje. Komentář dodává, že `scheduled` je „AlarmManager“. Pole `canSchedule`, `pendingUnknown`, `shown`, `scheduled`, `deliveredByAlarm` a čítač `scheduleCalls`; na rozdíl od stejnojmenné třídy v `exact_alarm_belt_and_braces_test.dart` nemá `showThrows` ani `shownSpecs`. Podle výskytu jména ve zdroji ho používá všech 22 případů modulu.

<a id="symbol-6f0693e9aabe64cc"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-6f0693e9aabe64cc` · **Umístění:** `721` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Pojmenovaný volitelný `canSchedule` (výchozí `true`).

<a id="symbol-bcaa76ec7c387206"></a>
#### `_FakeGateway.simulateAlarmFired`

**ID:** `SYMBOL-bcaa76ec7c387206` · **Umístění:** `734–739` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Simuluje vystřelení budíku OS: odebere ID z `scheduled` a přidá ho do `deliveredByAlarm`.

<a id="symbol-a8e3a9a2281e3612"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-a8e3a9a2281e3612` · **Umístění:** `741–744` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Přidá ID do `shown`.

<a id="symbol-d27b7c19196c9574"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-d27b7c19196c9574` · **Umístění:** `746–756` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Zvýší `scheduleCalls` i při neúspěchu; při `canSchedule == false` vrátí `false`; jinak zapíše `scheduled[id] = fireAt` a vrátí `true`.

<a id="symbol-448e86155424ac75"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-448e86155424ac75` · **Umístění:** `758–761` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Odebere ID z `scheduled`.

<a id="symbol-e53832e5e0b8b520"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-e53832e5e0b8b520` · **Umístění:** `763–767` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-a286a8e2bfbb78ed)

Při `pendingUnknown` vrátí `null`; jinak množinu klíčů `scheduled`.

## Modul 8: `notifikace_bez_tlacitek_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/services/notifikace_bez_tlacitek_2026_09_2x_test.dart`

Mobilní modul (V4-A, audit 25. 9. 2026; požadavek majitele K3-4: z notifikací odstranit akční tlačítka, klepnutí má vést na příslušné místo v aplikaci) hlídá notifikace bez akčních tlačítek a navazující připomínky. Hlavička uvádí, že alarmy glykémie (`BackgroundCgmService`) tudy nejdou a nemění se; klepnutí na alarm glykémie zkouší případ č. 13. Pokrývá připomínku dávky ([`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e), [`InsulinDoseReminderService.buildSpec`](../mobile/denni-pripominka-plan.md#symbol-4e78aa3a95cfd88b), [`InsulinDoseReminderService.checkPendingOnStartup`](../mobile/denni-pripominka-stav.md#symbol-7a28d0b1eb6ef5d7), [`InsulinDoseReminderService.uklidStarychPriznaku`](../mobile/denni-pripominka-stav.md#symbol-3f14b3edff25ef0b), [`InsulinDoseReminderService.formatUnits`](../mobile/denni-pripominka-plan.md#symbol-aa79a6f336aa3caa)), náplň a jehlu ([`InsulinCartridgeReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-17366367f1431fda), [`InsulinCartridgeReminderService.checkPendingOnStartup`](../mobile/pripominky-zivotni-cyklus.md#symbol-fa0460d7760c60ec)), frontu ([`ScheduledNotificationQueue.reconcileAlarms`](../mobile/fronta-planovanych-oznameni.md#symbol-7484c51c3692b9e4), [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70)), obsah oznámení ([`NotificationSpec.toDetails`](../mobile/presne-budiky.md#symbol-118419048af3e640)), klepnutí ([`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c), [`handleNotificationTap`](../mobile/oznameni-po-jidle.md#symbol-8c3f75cbf0557847), [`NotificationCenter.consumePendingTap`](../mobile/historie-a-klepnuti.md#symbol-0de668cfd1d56981)), pizza připomínku ([`PizzaEffectReminderService`](../mobile/pizza-pripominky.md#symbol-17ad543c9bf9b5b8)), připomínku tlaku ([`BpReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-307de4986f942340)) a úpravu zbývajícího inzulinu na obrazovce per ([`PenCartridgeSection`](../mobile/inzulinova-pera-stranka.md#symbol-c64c8718052e48b6), [`commitPenEdit`](../mobile/inzulinova-pera-stranka.md#symbol-9c28092d79bfa896)). Mocky `createMockUserSettingsService` a `registerUserSettingsFallbacks` jsou z `test/helpers/mock_user_settings_service.dart`; ten soubor se v tomto balíku nečetl a popis přípravy vychází jen z volání v testu. Případ č. 5 čte soubory `.dart` v `lib/` jako text a případ č. 25 je widgetový (`testWidgets`). Komentáře „dnes …“ v názvech popisují stav před opravou; ten se zde neověřuje.

### Dohledatelné test cases

<a id="symbol-e0e58c4df161e7e5"></a>
#### 1. Připomínka dávky: celá série budíků bez tlačítek a s klepnutím na zápis dávky

**ID:** `SYMBOL-e0e58c4df161e7e5` · **Volání:** ř. 66 · **Callback:** `67–88` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `připomínka dávky: všech 7 nasazených budíků je BEZ tlačítek (dnes „Uložit dávku" + „Odložit")`

**Příprava:** Prefs: `kEnabled` `true`, `kAfter` `auto`; [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) 26. 9. 2026 v 6:30.

**Požadovaný assert contract:** `gw.scheduledSpecs` má délku 7 (`hasLength(7)`); u každé specifikace platí `bezTlacitek` (důvod: K3-4) a [`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) pro její `payload` vrátí `NotifTapTarget.zapisDavky`.

**Meze:** Že 7 je celá série, uvádí jen název; „dnes …“ v názvu popisuje stav před V4-A. Vazba: [CALC-EXACT-ALARM-SPEC](../../technika/presne-budiky.md), [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-1367b35406028145"></a>
#### 2. Režim NFC: ani načtení přes NFC není tlačítko

**ID:** `SYMBOL-1367b35406028145` · **Volání:** ř. 90 · **Callback:** `90–95` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `režim NFC: ani „Načíst přes NFC" není tlačítko`

**Příprava:** Prefs: `kAfter` `nfc`; [`InsulinDoseReminderService.buildSpec`](../mobile/denni-pripominka-plan.md#symbol-4e78aa3a95cfd88b)(`prefs`).

**Požadovaný assert contract:** Specifikace je `bezTlacitek`.

**Meze:** Cíl klepnutí se tu nekontroluje. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md).

<a id="symbol-97cdbcb373f98984"></a>
#### 3. Docházející náplň a výměna jehly: bez tlačítek, kanál a důležitost beze změny

**ID:** `SYMBOL-97cdbcb373f98984` · **Volání:** ř. 97 · **Callback:** `98–151` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `dochází náplň + výměna jehly: BEZ tlačítek, kanál a důležitost beze změny`

**Příprava:** Mock náplně `_MockCartridge` (`averageDoseU(any())` → 0.0); [`InsulinCartridgeReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-17366367f1431fda) s mockem nastavení a branou; pero `P1` (Fiasp, `rapid`, sledování náplně, zbývá 10 U, práh 50 U, sledování jehly, 5 vpichů při maximu 4); [`evaluateAfterDose`](../mobile/pripominky-zivotni-cyklus.md#symbol-22bfaceaacf7eb99) a [`evaluateNeedleAfterDose`](../mobile/pripominky-zivotni-cyklus.md#symbol-10126b129a2fd5b8).

**Požadovaný assert contract:** Specifikace pro [`notifIdFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-30c9544dc5b7d6e3)(`P1`) i [`notifIdForNeedle`](../mobile/pripominky-zivotni-cyklus.md#symbol-3da5441721e7260f)(`P1`) existují a jsou `bezTlacitek`. Náplň: kanál `InsulinCartridgeReminderService.channelId`, `Importance.high`, `Priority.high`, vibrace `true`. Jehla: kanál `needleChannelId`, `Importance.defaultImportance`, vibrace `false` (komentář: beze změny proti dřívějšku). Klepnutí: náplň → `peroNaplin`, jehla → `peroJehla`; [`NotificationCenter.penIdFromPayload`](../mobile/historie-a-klepnuti.md#symbol-b55b19d7873f02fb) pro náplň je `P1`.

**Meze:** Že jde o stav „beze změny“, test nedokládá srovnáním; kontroluje současné hodnoty. Vazba: [CALC-PEN-STOCK-REMINDER-GATES](../../technika/pripominky-zivotni-cyklus.md), [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-325a8211ad8f1437"></a>
#### 4. Položka fronty ze starého buildu s tlačítky se přenasadí bez nich

**ID:** `SYMBOL-325a8211ad8f1437` · **Volání:** ř. 153 · **Callback:** `154–192` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `položka fronty ze STARÉHO buildu (s tlačítky) se přenasadí bez nich`

**Příprava:** Text fronty v prefs: položka `id` 4123 na 27. 9. 2026 19:00 s payloadem `insulin_low` a seznamem `actions` (akce `cartridge_changed`); [`ExactAlarmScheduler.setArmed`](../mobile/presne-budiky.md#symbol-bfc9136ebd72f8ca) pro 4123; brána s `scheduled[4123] = fireAt` (komentář: starý budík visí v OS a marker sedí); [`ScheduledNotificationQueue.reconcileAlarms`](../mobile/fronta-planovanych-oznameni.md#symbol-7484c51c3692b9e4) 26. 9. ve 12:00.

**Požadovaný assert contract:** Výsledek je 1 (důvod: budík s tlačítky se musí přenasadit); `scheduledSpecs[4123]` je `bezTlacitek`; položka fronty (`single`) nemá klíč `actions`.

**Meze:** — Vazba: [CALC-EXACT-ALARM-SERIES](../../technika/presne-budiky.md).

<a id="symbol-d31bd0d33980205b"></a>
#### 5. Zdroj: v lib/ není AndroidNotificationAction

**ID:** `SYMBOL-d31bd0d33980205b` · **Volání:** ř. 194 · **Callback:** `194–203` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `zdroják: nikde v lib/ už není AndroidNotificationAction`

**Příprava:** Synchronní případ. Rekurzivně projde `Directory('lib')` (relativně k pracovní složce testu) a čte soubory `.dart` jako text.

**Požadovaný assert contract:** Seznam souborů, které obsahují `AndroidNotificationAction(`, je prázdný (důvod: K3-4, odstranit všechna tlačítka).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Soubory `lib/` se zde nečetly. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-648128c6c70adb34"></a>
#### 6. NotificationSpec.toDetails: důležitost, vibrace a rozbalitelný text bez akcí

**ID:** `SYMBOL-648128c6c70adb34` · **Volání:** ř. 205 · **Callback:** `206–220` · **Skupina:** [`main.@group:1`](#symbol-045c8f49e42dae32) · **Původní název:** `NotificationSpec.toDetails: kanál / důležitost / vibrace / rozbalitelný text beze změny (alarmová cesta přes budík se nemění)`

**Příprava:** Synchronní případ. [`NotificationSpec`](../mobile/presne-budiky.md#symbol-948894aeee2b8e12) (`title` T, `body` B, kanál `x`, `importance: 'max'`) a [`NotificationSpec.toDetails`](../mobile/presne-budiky.md#symbol-118419048af3e640).

**Požadovaný assert contract:** Android detail: `Importance.max`, `Priority.max`, vibrace `true`, `styleInformation` je `BigTextStyleInformation` a `actions` je `null`.

**Meze:** Alarmovou cestu přes budík test nespouští; kontroluje jen převod jedné specifikace. Vazba: [CALC-EXACT-ALARM-SPEC](../../technika/presne-budiky.md).

<a id="symbol-5f1fc5ebfa4d0c4e"></a>
#### 7. Starý příznak „Uložit dávku“: po startu žádná dávka, jen informace

**ID:** `SYMBOL-5f1fc5ebfa4d0c4e` · **Volání:** ř. 230 · **Callback:** `231–259` · **Skupina:** [`main.@group:2`](#symbol-c00aa5e98838af00) · **Původní název:** `po startu se ŽÁDNÁ dávka nevloží, příznak zmizí a uživatel dostane informaci (DK11)`

**Příprava:** GetIt: `_FakeDoseDao` jako [`InsulinDoseDao`](../mobile/inzulinove-davky-dao.md#symbol-cc9d2f4a5a313e12) a [`AccountScope`](../mobile/ucet-scope.md#symbol-6064875eea134722); prefs `kPendingSave` `true`, `kAfter` `auto`, `kUnits` 10.0, `kType` `long`; [`InsulinDoseReminderService.checkPendingOnStartup`](../mobile/denni-pripominka-stav.md#symbol-7a28d0b1eb6ef5d7) instance s branou na oko.

**Požadovaný assert contract:** `dao.inserts` je 0 (důvod: nikdy tichá dávka z notifikace); výsledek (otevřít NFC) je `false`; `kPendingSave` v prefs chybí; informace pod `notSavedInfoNotifId` existuje (důvod: DK11, nic nezmizí potichu), titulek obsahuje `NEULOŽILA`, je `bezTlacitek` a klepnutí vede na `zapisDavky`.

**Meze:** Komentář skupiny (ř. 225–227) popisuje modelovou situaci a dřívější chování; to se neověřuje. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-0613357c09ffec31"></a>
#### 8. Starý příznak v režimu NFC a staré „Odložit“: úklid a odložení o hodinu

**ID:** `SYMBOL-0613357c09ffec31` · **Volání:** ř. 261 · **Callback:** `262–285` · **Skupina:** [`main.@group:2`](#symbol-c00aa5e98838af00) · **Původní název:** `ani v režimu NFC se neotevírá sken sám od sebe; staré „Odložit" ⇒ připomínka o hodinu později (navíc, nic se neztiší)`

**Příprava:** Prefs `kPendingSave` a `kPendingSnooze` `true`, `kAfter` `nfc`; [`InsulinDoseReminderService.uklidStarychPriznaku`](../mobile/denni-pripominka-stav.md#symbol-3f14b3edff25ef0b) 26. 9. 2026 v 10:15.

**Požadovaný assert contract:** Výsledek je `true`; příznaky `kPendingSave` a `kPendingSnooze` v prefs chybí; `kSnoozeUntilMs` je `now` + 1 hodina v ms epochy.

**Meze:** Že se sken NFC neotevře sám, test přímo nekontroluje (funkce vrací jen `bool`); dovětek „nic se neztiší“ se nekontroluje. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-6592bbfb6054855a"></a>
#### 9. Cíl klepnutí podle druhu notifikace

**ID:** `SYMBOL-6592bbfb6054855a` · **Volání:** ř. 292 · **Callback:** `292–321` · **Skupina:** [`main.@group:3`](#symbol-a9f9f96a09479bf3) · **Původní název:** `cíle podle druhu notifikace`

**Příprava:** Synchronní případ s lokální funkcí `p` (JSON payload); 8 volání [`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c).

**Požadovaný assert contract:** `insulin_dose` → `zapisDavky`; `insulin_dose` s `doseAfter: 'nfc'` → `nfcSken`; `insulin_low` → `peroNaplin`; `insulin_needle` → `peroJehla`; `post_meal`, `rescue_prompt`, `null` a text `nejson` → `null`.

**Meze:** Pizza payload se tu nezkouší; komentář odkazuje na jiný testový soubor, který se zde nečetl. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-76cf36c8fa578e1f"></a>
#### 10. Klíč režimu dávky je týž v centru notifikací i v připomínce

**ID:** `SYMBOL-76cf36c8fa578e1f` · **Volání:** ř. 323 · **Callback:** `323–328` · **Skupina:** [`main.@group:3`](#symbol-a9f9f96a09479bf3) · **Původní název:** `klíč režimu dávky je týž jako v připomínce`

**Příprava:** Synchronní případ.

**Požadovaný assert contract:** `NotificationCenter.kDoseAfterPrefKey` se rovná `InsulinDoseReminderService.kAfter`.

**Meze:** Hodnotu klíče test neuvádí. Vazba: bez CALC karty (shoda klíče preference; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-7d4c9a2ce6dfe854"></a>
#### 11. Staré tlačítko „Uložit dávku“: žádný příznak, jen jednorázové klepnutí na zápis dávky

**ID:** `SYMBOL-7d4c9a2ce6dfe854` · **Volání:** ř. 330 · **Callback:** `331–353` · **Skupina:** [`main.@group:3`](#symbol-a9f9f96a09479bf3) · **Původní název:** `staré tlačítko „Uložit dávku" ⇒ ŽÁDNÝ pending příznak, jen klepnutí ⇒ zápis dávky`

**Příprava:** [`NotificationCenter.payloadFor`](../mobile/historie-a-klepnuti.md#symbol-9c8e2ec486ba3d1a)(`h-1`, druh `insulin_dose`); [`NotificationCenter.record`](../mobile/historie-a-klepnuti.md#symbol-46fdd28872f11bc3) s titulkem a textem připomínky; [`handleNotificationTap`](../mobile/oznameni-po-jidle.md#symbol-8c3f75cbf0557847) s `actionId: 'dose_save'`.

**Požadovaný assert contract:** `kPendingSave` v prefs chybí; [`NotificationCenter.consumePendingTap`](../mobile/historie-a-klepnuti.md#symbol-0de668cfd1d56981) vrátí cíl `zapisDavky` a záznam `h-1`; druhé převzetí je `null` (důvod: klepnutí se spotřebuje jen jednou).

**Meze:** — Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-5f8e52880a52b0a3"></a>
#### 12. Staré „Vyměnil jsem náplň“: nic se nevymění, jen obrazovka per

**ID:** `SYMBOL-5f8e52880a52b0a3` · **Volání:** ř. 355 · **Callback:** `356–372` · **Skupina:** [`main.@group:3`](#symbol-a9f9f96a09479bf3) · **Původní název:** `staré „Vyměnil jsem náplň" ⇒ nic se nevymění, jen obrazovka per`

**Příprava:** Payload `insulin_low` s `penId` `P1`; `handleNotificationTap` s `actionId: 'cartridge_changed'`.

**Požadovaný assert contract:** V prefs není klíč obsahující `pending_action`; převzaté klepnutí má cíl `peroNaplin` a `penId` `P1`.

**Meze:** Že se náplň nevymění, dokládá test jen chybějícím klíčem; službu náplně nevolá. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-483619fa162b90fb"></a>
#### 13. Klepnutí na alarm glykémie dál ukáže plný text

**ID:** `SYMBOL-483619fa162b90fb` · **Volání:** ř. 374 · **Callback:** `374–390` · **Skupina:** [`main.@group:3`](#symbol-a9f9f96a09479bf3) · **Původní název:** `alarm glykémie: klepnutí dál ukáže plný text (beze změny)`

**Příprava:** `payloadFor('h-alarm')` s druhem `cgm_alarm_low`; `record` s titulkem `🔴 3,1` a textem `Nízká glykémie`; `handleNotificationTap(payload)` bez akce.

**Požadovaný assert contract:** Převzaté klepnutí nemá cíl (`null`) a jeho záznam má titulek `🔴 3,1`.

**Meze:** Zobrazení dialogu se nekontroluje; alarm se nespouští ani nedoručuje. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-5894e1779e3cfc33"></a>
#### 14. Starý „Vyměnil jsem náplň“ se neprovede a staré „Odložit“ jehly se zahodí

**ID:** `SYMBOL-5894e1779e3cfc33` · **Volání:** ř. 396 · **Callback:** `397–434` · **Původní název:** `⭐ NEW19: starý „Vyměnil jsem náplň" se NEPROVEDE (náplň se nenuluje), uživatel dostane informaci; staré „Odložit" jehly se zahodí`

**Příprava:** Prefs s legacy příznaky `legacyLowActionPrefix` + `P1` (`changed`) a `legacyNeedleActionPrefix` + `P1` (`snooze_tomorrow`); mock nastavení vrátí pero `P1`; `_MockCartridge`; [`InsulinCartridgeReminderService.checkPendingOnStartup`](../mobile/pripominky-zivotni-cyklus.md#symbol-fa0460d7760c60ec).

**Požadovaný assert contract:** Na mocku náplně nikdy neproběhne [`changeCartridge`](../mobile/napln-a-jehla-jadro.md#symbol-284a3820d5fb0a0c) ani [`changeNeedle`](../mobile/napln-a-jehla-jadro.md#symbol-dbd0af8b86a7ae07) (`verifyNever`); v prefs není klíč s `pending_action`; `insulin_needle_snooze_P1` je `null`; informace pod `infoNaplnNotifId` má titulek s `NEZAPSALA` (komentář: vlastní ID, dřív ji přepsala notifikace „Dochází…“) a klepnutí vede na `peroNaplin`.

**Meze:** Hodnoty předpon legacy klíčů test neuvádí; že obsahují `pending_action`, je předpoklad aserce. Vazba: [CALC-PEN-STOCK-REMINDER-GATES](../../technika/pripominky-zivotni-cyklus.md).

<a id="symbol-5e60f9a6eb5049d5"></a>
#### 15. Změna dávky série z 6 U na 7,5 U přepíše text všech budíků

**ID:** `SYMBOL-5e60f9a6eb5049d5` · **Volání:** ř. 455 · **Callback:** `456–477` · **Skupina:** [`main.@group:4`](#symbol-9522210f3d9fae62) · **Původní název:** `6 U → 7,5 U rychlého: všech 7 budíků má nový text „7,5 U" (dnes 6 z nich zůstane „6 U" a primární ukáže „8 U")`

**Příprava:** `arm6(gw)`; první specifikace má titulek s `6 U pomalého` (komentář B11: číslo je v titulku); `kUnits` 7.5, `kType` `rapid`; `scheduledSpecs.clear()`; `ensureAlarmArmed` v 6:31.

**Požadovaný assert contract:** `scheduledSpecs` má délku 7; každý titulek je `💉 Připomínka: 7,5 U rychlého inzulinu` a text neobsahuje `Aplikuj`.

**Meze:** Závorka názvu popisuje stav před opravou M22. První specifikace je první položka mapy; že jde o primární výskyt, test nekontroluje. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md), [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-db99a1ec21adcdd7"></a>
#### 16. Beze změny se nic znovu neplánuje

**ID:** `SYMBOL-db99a1ec21adcdd7` · **Volání:** ř. 479 · **Callback:** `479–489` · **Skupina:** [`main.@group:4`](#symbol-9522210f3d9fae62) · **Původní název:** `beze změny ⇒ žádné plánování navíc (baterie)`

**Příprava:** `arm6(gw)`; uloží `scheduleCalls`; `ensureAlarmArmed` v 6:40.

**Požadovaný assert contract:** `scheduleCalls` se nezměnil.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-e6350042a4ce475d"></a>
#### 17. Formát jednotek s desetinnou čárkou

**ID:** `SYMBOL-e6350042a4ce475d` · **Volání:** ř. 491 · **Callback:** `491–495` · **Skupina:** [`main.@group:4`](#symbol-9522210f3d9fae62) · **Původní název:** `formát jednotek`

**Příprava:** Synchronní případ. [`InsulinDoseReminderService.formatUnits`](../mobile/denni-pripominka-plan.md#symbol-aa79a6f336aa3caa) pro 7.5, 10 a 7.25.

**Požadovaný assert contract:** Výsledky `7,5`, `10` a `7,25`.

**Meze:** — Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md).

<a id="symbol-bb935861f4cfdf4c"></a>
#### 18. Vypnutí pizza notifikací zruší frontu i budík a vrátí text o zrušení

**ID:** `SYMBOL-bb935861f4cfdf4c` · **Volání:** ř. 523 · **Callback:** `524–546` · **Skupina:** [`main.@group:5`](#symbol-59590f19bcde05be) · **Původní název:** `vypnutí ve 20:00 ⇒ fronta i budík pryč, ve 21:30 nic, appka řekne „Zrušena i dnešní připomínka ve 21:30"`

**Příprava:** `naplanovat()`; prefs `pizza_effect_notifications` `false`; [`PizzaEffectReminderService.onNotificationsDisabled`](../mobile/pizza-pripominky.md#symbol-7c450f611dc2930d); potom `drain` a [`PizzaEffectReminderService.checkPendingOnStartup`](../mobile/pizza-pripominky.md#symbol-d0c094653c2db95a) v čase `fire` + 1 minuta.

**Požadovaný assert contract:** Vrácený čas je `fire`; budík 30 v bráně není; fronta je prázdná; `gw.shown` je prázdné; [`PizzaEffectReminderService.textZrusenePripominky`](../mobile/pizza-pripominky.md#symbol-b5a0a69a0c66adce)(`fire`, `meal`) je `Zrušena i dnešní připomínka ve 21:30.`.

**Meze:** Den je zítřek podle skutečného `DateTime.now()`; čas vypnutí 20:00 z názvu test nesimuluje. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md), [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-5f64190d90f5d539"></a>
#### 19. Pizza preference vypnutá jinudy: budík se zruší a nic nepřijde

**ID:** `SYMBOL-5f64190d90f5d539` · **Volání:** ř. 548 · **Callback:** `549–565` · **Skupina:** [`main.@group:5`](#symbol-59590f19bcde05be) · **Původní název:** `preference vypnutá jinudy (bez zrušení) ⇒ při doručení se znovu zkontroluje a nic nepřijde`

**Příprava:** `naplanovat()`; `pizza_effect_notifications` `false` bez `onNotificationsDisabled`; [`ScheduledNotificationQueue.reconcileAlarms`](../mobile/fronta-planovanych-oznameni.md#symbol-7484c51c3692b9e4) v `fire` − 30 minut (komentář: návrat do popředí, budík se zruší, nepřenasadí); `drain` a `checkPendingOnStartup` v `fire` + 1 minuta.

**Požadovaný assert contract:** Budík 30 v bráně není a `gw.shown` je prázdné.

**Meze:** — Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-ba0ec5a7ffdafe2e"></a>
#### 20. Budík pizza připomínky nese čas plánu a větu, že nejde o aktuální doporučení

**ID:** `SYMBOL-ba0ec5a7ffdafe2e` · **Volání:** ř. 567 · **Callback:** `568–578` · **Skupina:** [`main.@group:5`](#symbol-59590f19bcde05be) · **Původní název:** `⭐ O4 (P8, D007): OS budík nese čas plánu a větu o opožděném doručení (po restartu telefonu ho Android pustí pozdě)`

**Příprava:** `naplanovat()`; text naplánované specifikace 30.

**Požadovaný assert contract:** Text obsahuje `Obvyklá druhá dávka: 4,0 U` (důvod: D007, číslo zůstává), neobsahuje `Doporučeno` a obsahuje `Plán na`, `21:30` a `NEJDE o aktuální doporučení`.

**Meze:** Restart telefonu ani opožděné doručení se nesimuluje; jde jen o text. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-86c0b054edef77de"></a>
#### 21. Po výměně náplně odložené upozornění na docházející náplň nepřijde

**ID:** `SYMBOL-86c0b054edef77de` · **Volání:** ř. 584 · **Callback:** `585–615` · **Původní název:** `⭐ M54: po výměně náplně odložené „Zbývá vám jen 10 U" NEPŘIJDE`

**Příprava:** Brána bez oprávnění; položka s ID [`notifIdFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-30c9544dc5b7d6e3)(`P1`) na 26. 9. 2026 19:00 s textem „Zbývá vám jen 10 U.“; služba náplně s mocky; [`resetForPen`](../mobile/pripominky-zivotni-cyklus.md#symbol-66d6a3bf36f3bf92)(`P1`); `drain` v `fireAt` + 5 minut.

**Požadovaný assert contract:** Ve frontě není položka s tímto ID a `gw.shown` je prázdné.

**Meze:** Stav náplně po resetu se nekontroluje. Vazba: [CALC-PEN-STOCK-REMINDER-GATES](../../technika/pripominky-zivotni-cyklus.md).

<a id="symbol-d2a576687779b1f8"></a>
#### 22. Připomínka tlaku: výpočet termínu

**ID:** `SYMBOL-d2a576687779b1f8` · **Volání:** ř. 624 · **Callback:** `624–641` · **Skupina:** [`main.@group:6`](#symbol-dbcd374a35f278b0) · **Původní název:** `čistý výpočet termínu`

**Příprava:** Synchronní případ s lokální funkcí `next`.

**Požadovaný assert contract:** Bez měření: 23. 9. 2026 7:00 → 23. 9. 8:00; 23. 9. 9:00 → 24. 9. 8:00; 10. 9. 7:00 → 15. 9. 8:00. S posledním měřením 20. 9. 18:00 a teď 23. 9. 7:00 → 4. 10. 8:00.

**Meze:** Komentář skupiny (ř. 619–621) popisuje stav před opravou („dnes 7. 10.“); ten se zde neověřuje. Vazba: [CALC-BP-REMINDER-ANCHOR-TIME](../../technika/pripominky-zivotni-cyklus.md).

<a id="symbol-3d7c6ab84dbc9d2c"></a>
#### 23. Připomínka tlaku: opakované otevírání aplikace termín neposouvá

**ID:** `SYMBOL-3d7c6ab84dbc9d2c` · **Volání:** ř. 643 · **Callback:** `643–674` · **Skupina:** [`main.@group:6`](#symbol-dbcd374a35f278b0) · **Původní název:** `opakované otevírání appky termín neposouvá`

**Příprava:** Prefs připomínky tlaku (zapnuto, interval 14, 8:00, `kEnabledAtMs` = 1. 9. 2026 7:00); [`BpReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-307de4986f942340) s branou a `lastMeasurementLoader`, který vrátí `null`; [`BpReminderService.checkAndReschedule`](../mobile/pripominky-zivotni-cyklus.md#symbol-f6154b2fc431f79c) 23. 9. v 7:00 a v 7:30; `drain` 23. 9. v 8:05; `checkAndReschedule` 24. 9. v 7:00.

**Požadovaný assert contract:** Po prvním volání je `gw.scheduled[BpReminderService.notifId]` 23. 9. 8:00; druhé volání nezvýší `scheduleCalls` (důvod: beze změny nic nepřeplánovat); po doručení a dalším otevření je termín 24. 9. 8:00.

**Meze:** Zobrazení po `drain` se nekontroluje. Vazba: [CALC-BP-REMINDER-ANCHOR-TIME](../../technika/pripominky-zivotni-cyklus.md).

<a id="symbol-3c5255f4887b8ee8"></a>
#### 24. Připomínka tlaku bez měření neříká „před 0 dny“

**ID:** `SYMBOL-3c5255f4887b8ee8` · **Volání:** ř. 676 · **Callback:** `676–689` · **Skupina:** [`main.@group:6`](#symbol-dbcd374a35f278b0) · **Původní název:** `bez měření žádné „před 0 dny"`

**Příprava:** Synchronní případ. [`BpReminderService.bodyFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-d9ea2390d6a8216e) bez posledního měření a s měřením 9. 9. 2026 20:00, obojí pro termín 23. 9. 8:00.

**Požadovaný assert contract:** Text bez měření neobsahuje `0 dny`; text s měřením obsahuje `14 dny`.

**Meze:** Jak se počet dnů zaokrouhluje, test neuvádí. Vazba: [CALC-BP-REMINDER-ANCHOR-TIME](../../technika/pripominky-zivotni-cyklus.md).

<a id="symbol-304b2f1c19e6447b"></a>
#### 25. Úprava zbývajícího inzulinu: po uložení se vynuluje dluh odečtu

**ID:** `SYMBOL-304b2f1c19e6447b` · **Volání:** ř. 697 · **Callback:** `698–757` · **Původní název:** `⭐ O45: „Upravit zbývající" ⇒ po Uložit se vynuluje dluh`

**Příprava:** Widgetový případ. Pero `P1` (Fiasp, `rapid`, plná náplň 300, zbývá 100); koncept [`PenCartridgeEditState`](../mobile/inzulinova-pera-stranka.md#symbol-b20097300cf444b8); `MaterialApp` s českým locale a [`PenCartridgeSection`](../mobile/inzulinova-pera-stranka.md#symbol-c64c8718052e48b6). Klepne na `Upravit zbývající`, do `TextField` v `AlertDialog` zadá `120`, klepne na `OK`. Potom [`commitPenEdit`](../mobile/inzulinova-pera-stranka.md#symbol-9c28092d79bfa896) s původním perem, `cartridgeReplaced` = `draft.nulovatDluhPoUlozeni` a closure `savePen` a `onCartridgeReplaced`.

**Požadovaný assert contract:** Koncept: `remainingU` 120, `replacedInDraft` `false` (důvod: není to výměna náplně), [`nulovatDluhPoUlozeni`](../mobile/inzulinova-pera-stranka.md#symbol-1b9760c2f3972021) `true`. `commitPenEdit` vrátí `true` a seznam vynulovaných per je `<String>['P1']`. Na konci se widget nahradí prázdným `SizedBox`.

**Meze:** Dluh odečtu z komentáře (ř. 693–695) test nemodeluje; `updatedPen` je původní pero se zbývajícími 100 U, ne upravený koncept. Ověřuje se jen, že se zavolá vynulování pro `P1`. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-87de946c9a587980"></a>
#### `main`

**ID:** `SYMBOL-87de946c9a587980` · **Umístění:** `29–758` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp`, `tearDown`, 6 skupin a 3 případy na nejvyšší úrovni a definuje lokální funkce [`main.queue`](#symbol-a19af5ae10eb08e9), [`main.bezTlacitek`](#symbol-4b863cf950ce13e9); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Registrace `setUpAll(registerUserSettingsFallbacks)` (ř. 41) předává funkci z nečteného helperu jako tear-off, nemá proto vlastní identitu.

<a id="symbol-ce10c68bef1a4698"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-ce10c68bef1a4698` · **Volání:** ř. 43 · **Umístění:** `43–46` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences` a `SharedPreferences.resetStatic()`.

<a id="symbol-516fb1f7e57928e8"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-516fb1f7e57928e8` · **Volání:** ř. 48 · **Umístění:** `48–51` · **Role:** registrační kořen

Lifecycle po každém případu (asynchronní): `PizzaEffectReminderService.gatewayOverride = null` a `GetIt.instance.reset()`.

<a id="symbol-a19af5ae10eb08e9"></a>
#### `main.queue`

**ID:** `SYMBOL-a19af5ae10eb08e9` · **Umístění:** `53–57` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-87de946c9a587980)

Lokální funkce: přečte z prefs text fronty (`ScheduledNotificationQueue.kQueueKey`); chybějící nebo prázdný text dá prázdný seznam, jinak dekóduje JSON na seznam map. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 4, 18, 21).

<a id="symbol-4b863cf950ce13e9"></a>
#### `main.bezTlacitek`

**ID:** `SYMBOL-4b863cf950ce13e9` · **Umístění:** `59–60` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-87de946c9a587980)

Lokální šipková funkce: `true`, když Android detail specifikace ([`NotificationSpec.toDetails`](../mobile/presne-budiky.md#symbol-118419048af3e640)) nemá `actions`. Podle výskytu jména ve zdroji ho používá 5 z 25 případů modulu (č. 1, 2, 3, 4, 7).

<a id="symbol-045c8f49e42dae32"></a>
#### `main.@group:1`

**ID:** `SYMBOL-045c8f49e42dae32` · **Volání:** ř. 65 · **Umístění:** `65–221` · **Role:** registrační kořen

Skupina `⭐ NEW19 / K3-4 — žádná notifikace nemá akční tlačítka` registruje 6 případů (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-c00aa5e98838af00"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c00aa5e98838af00` · **Volání:** ř. 229 · **Umístění:** `229–286` · **Role:** registrační kořen

Skupina `⭐ NEW19 / M17 — starý příznak insulin_dose_pending_save` registruje 2 případy (č. 7, 8). Komentář skupiny popisuje modelovou situaci starého příznaku „Uložit dávku“.

<a id="symbol-a9f9f96a09479bf3"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a9f9f96a09479bf3` · **Volání:** ř. 291 · **Umístění:** `291–391` · **Role:** registrační kořen

Skupina `klepnutí na notifikaci ⇒ příslušné místo v appce` registruje 5 případů (č. 9, 10, 11, 12, 13).

<a id="symbol-d6384eec660c187e"></a>
#### `main.@group:3.@test:1.p`

**ID:** `SYMBOL-d6384eec660c187e` · **Umístění:** `293` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3.@test:1`](#symbol-6592bbfb6054855a)

Lokální šipková funkce případu č. 9: zakóduje mapu do JSON (payload). Případ ji volá u každého volání `tapTargetFor` s mapou (ř. 295, 300, 306, 311, 317 a 318).

<a id="symbol-9522210f3d9fae62"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9522210f3d9fae62` · **Volání:** ř. 439 · **Umístění:** `439–496` · **Role:** registrační kořen

Skupina `⭐ M22 — obsah série budíků` registruje 3 případy (č. 15, 16, 17) a definuje lokální funkci [`main.@group:4.arm6`](#symbol-7ea09fd4682afe52).

<a id="symbol-7ea09fd4682afe52"></a>
#### `main.@group:4.arm6`

**ID:** `SYMBOL-7ea09fd4682afe52` · **Umístění:** `440–453` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-9522210f3d9fae62)

Asynchronní lokální funkce skupiny: zapne připomínku dávky, nastaví 8:00, jednotky 6 a typ `long` a s danou branou zavolá [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) 26. 9. 2026 v 6:30; vrátí prefs. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 15, 16).

<a id="symbol-59590f19bcde05be"></a>
#### `main.@group:5`

**ID:** `SYMBOL-59590f19bcde05be` · **Volání:** ř. 503 · **Umístění:** `503–579` · **Role:** registrační kořen

Skupina `⭐ M49 — vypnutí pizza notifikací` registruje 3 případy (č. 18, 19, 20) a definuje lokální funkci [`main.@group:5.naplanovat`](#symbol-3eb1c1a60b0525dc). Proměnné skupiny podle skutečného času: `d` = zítřek, `meal` = zítra 20:00 a `fire` = zítra 21:30.

<a id="symbol-3eb1c1a60b0525dc"></a>
#### `main.@group:5.naplanovat`

**ID:** `SYMBOL-3eb1c1a60b0525dc` · **Umístění:** `508–521` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-59590f19bcde05be)

Asynchronní lokální funkce skupiny: nová `_FakeGateway` jako `PizzaEffectReminderService.gatewayOverride`; [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s `dose: 4.0`, `delayMin: 90`, časem jídla `meal`, `now` o hodinu dřív a jídlem `Pizza`; vlastní aserce `gw.scheduled[30]` = `fire`; vrátí záznam `(gw, prefs)`. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 18, 19, 20).

<a id="symbol-dbcd374a35f278b0"></a>
#### `main.@group:6`

**ID:** `SYMBOL-dbcd374a35f278b0` · **Volání:** ř. 623 · **Umístění:** `623–690` · **Role:** registrační kořen

Skupina `⭐ M63 — připomínka tlaku` registruje 3 případy (č. 22, 23, 24). Komentář skupiny popisuje modelovou situaci připomínky tlaku.

<a id="symbol-b9bb714e2e9cda5c"></a>
#### `main.@group:6.@test:1.next`

**ID:** `SYMBOL-b9bb714e2e9cda5c` · **Umístění:** `625–633` · **Role:** pomocná definice · **Vlastník:** [`main.@group:6.@test:1`](#symbol-d2a576687779b1f8)

Lokální šipková funkce případu č. 22: [`BpReminderService.nextFireAt`](../mobile/pripominky-zivotni-cyklus.md#symbol-a6f8d42ce593adc6) s `enabledAt` 1. 9. 2026 7:00, `intervalDays: 14`, `hour: 8`, `minute: 0` a volitelným posledním měřením. Případ ji volá na ř. 634–639.

<a id="symbol-4a7666c87e263a5c"></a>
#### `_MockCartridge`

**ID:** `SYMBOL-4a7666c87e263a5c` · **Umístění:** `762` · **Role:** třída na oko

Mock (mocktail) rozhraní [`InsulinCartridgeService`](../mobile/napln-a-jehla-jadro.md#symbol-a500064c1f698150) bez vlastních členů. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 3, 14, 21).

<a id="symbol-1ef759438fce45e5"></a>
#### `_FakeDoseDao`

**ID:** `SYMBOL-1ef759438fce45e5` · **Umístění:** `764–773` · **Role:** třída na oko

Mock rozhraní [`InsulinDoseDao`](../mobile/inzulinove-davky-dao.md#symbol-cc9d2f4a5a313e12) (dokumentační komentář: počítá vložené dávky). Pole `inserts`. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 7).

<a id="symbol-dad1f606bec5b5a1"></a>
#### `_FakeDoseDao.insertDose`

**ID:** `SYMBOL-dad1f606bec5b5a1` · **Umístění:** `768–772` · **Role:** člen třídy · **Vlastník:** [`_FakeDoseDao`](#symbol-1ef759438fce45e5)

Přepisuje [`insertDose`](../mobile/inzulinove-davky-dao.md#symbol-62c9ed20b486f1bf): zvýší `inserts` a vrátí jeho novou hodnotu; záznam ignoruje.

<a id="symbol-4b7c87dad5e555d2"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-4b7c87dad5e555d2` · **Umístění:** `775–814` · **Role:** třída na oko

Brána notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db) (dokumentační komentář: podvrh, plugin má privátní konstruktor). Pole `canSchedule`, seznam `shown`, mapy `shownSpecs`, `scheduled` a `scheduledSpecs` a čítač `scheduleCalls`. Podle výskytu jména ve zdroji ho používá 10 z 25 případů modulu (č. 1, 3, 4, 7, 8, 14, 15, 16, 21, 23); dále helpery [`main.@group:4.arm6`](#symbol-7ea09fd4682afe52), [`main.@group:5.naplanovat`](#symbol-3eb1c1a60b0525dc).

<a id="symbol-c7d64e7d2a18af5b"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-c7d64e7d2a18af5b` · **Umístění:** `777` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-4b7c87dad5e555d2)

Pojmenovaný volitelný `canSchedule` (výchozí `true`).

<a id="symbol-8ef81c090f486453"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-8ef81c090f486453` · **Umístění:** `787–791` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-4b7c87dad5e555d2)

Přidá ID do `shown` a specifikaci do `shownSpecs`.

<a id="symbol-75cef723f48d372e"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-75cef723f48d372e` · **Umístění:** `793–804` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-4b7c87dad5e555d2)

Zvýší `scheduleCalls`; při `canSchedule == false` vrátí `false`; jinak zapíše čas do `scheduled` a specifikaci do `scheduledSpecs` a vrátí `true`.

<a id="symbol-adfe70d219ec3f75"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-adfe70d219ec3f75` · **Umístění:** `806–810` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-4b7c87dad5e555d2)

Odebere ID z `scheduled` i `scheduledSpecs`.

<a id="symbol-5fe6bb601e5e209c"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-5fe6bb601e5e209c` · **Umístění:** `812–813` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-4b7c87dad5e555d2)

Vrátí množinu klíčů `scheduled`, nikdy `null`.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-7fe38bb88187ef58"></a>`SYMBOL-7fe38bb88187ef58` · 98 | `_bezTokenu.@callback:1`, přiřazení `credentialsProvider` | [helper `_bezTokenu`](#symbol-73216d733ed91ec0) | Asynchronně vrátí testovací e-mail a heslo (neopisují se). |
| <a id="symbol-c5c3c4eabc2118f5"></a>`SYMBOL-c5c3c4eabc2118f5` · 45 | `main.@group:1.@test:5.@onTimeout:1`, pojmenovaný argument `onTimeout:` | [případ 5.5 `main.@group:1.@test:5`](#symbol-b620ec9ef175ab85) | Vrátí `service.currentReading!`, když proud v limitu nic nevydá. |
| <a id="symbol-88465868a64568ec"></a>`SYMBOL-88465868a64568ec` · 101 | `main.@group:1.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.3 `main.@group:1.@test:3`](#symbol-97cdbcb373f98984) | Ignoruje vstup a asynchronně vrátí `0.0`. |
| <a id="symbol-d1beb20e5704927d"></a>`SYMBOL-d1beb20e5704927d` · 101 | `main.@group:1.@test:3.@when:1`, předpis `when` | [případ 8.3 `main.@group:1.@test:3`](#symbol-97cdbcb373f98984) | Bez vstupů; zachytí volání [`averageDoseU`](../mobile/napln-a-jehla-jadro.md#symbol-989b250885a4424a) na mocku náplně. |
| <a id="symbol-1674fc5c96b2128f"></a>`SYMBOL-1674fc5c96b2128f` · 366 | `main.@group:3.@test:4.@where:1`, predikát `where` | [případ 8.12 `main.@group:3.@test:4`](#symbol-5f8e52880a52b0a3) | Klíč prefs obsahuje `pending_action`. |
| <a id="symbol-94cfe2a21a2c8ed6"></a>`SYMBOL-94cfe2a21a2c8ed6` · 404 | `main.@test:1.@when:1`, předpis `when` | [případ 8.14 `main.@test:1`](#symbol-5894e1779e3cfc33) | Bez vstupů; zachytí volání `settings.getPenConfigs()`. |
| <a id="symbol-a672bc088b4e50e3"></a>`SYMBOL-a672bc088b4e50e3` · 405–407 | `main.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.14 `main.@test:1`](#symbol-5894e1779e3cfc33) | Ignoruje vstup a asynchronně vrátí konstantní seznam s perem `P1` (Fiasp, `rapid`). |
| <a id="symbol-d32f2d1107c85b09"></a>`SYMBOL-d32f2d1107c85b09` · 419 | `main.@test:1.@verifyNever:1`, ověření `verifyNever` | [případ 8.14 `main.@test:1`](#symbol-5894e1779e3cfc33) | Zachytí volání [`changeCartridge`](../mobile/napln-a-jehla-jadro.md#symbol-284a3820d5fb0a0c) na mocku, které nesmělo proběhnout. |
| <a id="symbol-6c51bbe90479268f"></a>`SYMBOL-6c51bbe90479268f` · 420 | `main.@test:1.@verifyNever:2`, ověření `verifyNever` | [případ 8.14 `main.@test:1`](#symbol-5894e1779e3cfc33) | Zachytí volání [`changeNeedle`](../mobile/napln-a-jehla-jadro.md#symbol-dbd0af8b86a7ae07) na mocku, které nesmělo proběhnout. |
| <a id="symbol-129f351bbc1e04fa"></a>`SYMBOL-129f351bbc1e04fa` · 423 | `main.@test:1.@where:1`, predikát `where` | [případ 8.14 `main.@test:1`](#symbol-5894e1779e3cfc33) | Klíč prefs obsahuje `pending_action`. |
| <a id="symbol-d38a1b24d78f04d4"></a>`SYMBOL-d38a1b24d78f04d4` · 607 | `main.@test:2.@where:1`, predikát `where` | [případ 8.21 `main.@test:2`](#symbol-86c0b054edef77de) | Položka fronty má `id` rovné ID upozornění na náplň. |
| <a id="symbol-706ce4eb63ad2a29"></a>`SYMBOL-706ce4eb63ad2a29` · 655 | `main.@group:6.@test:2.@lastMeasurementLoader:1`, pojmenovaný argument `lastMeasurementLoader:` | [případ 8.23 `main.@group:6.@test:2`](#symbol-3d7c6ab84dbc9d2c) | Asynchronně vrátí `null` (žádné měření). |
| <a id="symbol-5f2e6e4fc853d884"></a>`SYMBOL-5f2e6e4fc853d884` · 719 | `main.@testWidgets:1.@onChanged:1`, pojmenovaný argument `onChanged:` | [případ 8.25 `main.@testWidgets:1`](#symbol-304b2f1c19e6447b) | Nedělá nic. |
| <a id="symbol-c1283e5459d71a5a"></a>`SYMBOL-c1283e5459d71a5a` · 747 | `main.@testWidgets:1.@savePen:1`, pojmenovaný argument `savePen:` | [případ 8.25 `main.@testWidgets:1`](#symbol-304b2f1c19e6447b) | Asynchronně nic neuloží; pero ignoruje. |
| <a id="symbol-ebe6a0e54edce645"></a>`SYMBOL-ebe6a0e54edce645` · 748–751 | `main.@testWidgets:1.@onCartridgeReplaced:1`, pojmenovaný argument `onCartridgeReplaced:` | [případ 8.25 `main.@testWidgets:1`](#symbol-304b2f1c19e6447b) | Přidá ID pera do seznamu `vynulovano` a vrátí `true`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „nesmí“ nebo „noc“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Soubory `hypo_prediction_alert_test.dart` a `libre_link_up_glucose_parser_test.dart` mají jiný SHA než zmrazený pin 23. 10.: v prvním přibyly řádky uvnitř dvou případů, ve druhém komentář o konstantě převodu (ř. 10–11, 27. 10. 2026). Čerstvé rozsahy dotčených identit se proto od zmrazených liší a zmrazený rozsah je u nich uveden jako historie. Soubor `notifikace_bez_tlacitek_2026_09_2x_test.dart` má na disku konce řádků CRLF; rozdíl proti blobu HEAD je jen v koncích řádků a obsah se posuzuje po normalizaci. Přiřazení všech existujících identit k případům, pomocným definicím, registraci a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Dart soubory jsem rozebral vlastním statickým výčtem tokenů, ne Dart SDK. Produkční soubory (fronta a přesné budíky, denní připomínka dávky, `BackgroundCgmService`, predikce hypo, LibreLinkUp, syntetický zdroj CGM, reportér tepu, režim Nerušit, Nastavení, centrum notifikací, náplň, jehla, pizza a tlak, obrazovka per) a testový helper `test/helpers/mock_user_settings_service.dart` se zde nečetly; odkazy vedou na přijaté reference produkčního kódu. Hodnoty produkčních konstant (grace okno, počet výskytů série, ID notifikací, intervaly tepu, odklad LibreLinkUp, meze parseru) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
