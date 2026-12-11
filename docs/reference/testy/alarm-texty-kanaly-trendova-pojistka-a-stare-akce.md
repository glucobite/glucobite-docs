# Testy alarmů: texty a kanály notifikací, trendová pojistka a staré akce připomínek

**Vlastník oblasti:** vývoj / testy fronty a opožděných notifikací, upozornění po jídle, prahu po jídle a povolení notifikací, připomínek obnovy souhlasu, oddělení testovací notifikace od alarmu, trendové pojistky alarmu, vykání a textů alarmů s názvy kanálů, starých tlačítek notifikací s přepnutím účtu a textu pizza dávky.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru na disku | Řádky |
|---|---|---:|
| `mobile/test/core/services/notifikace_v1_2026_09_25_test.dart` | `913f54be1fea3d7dbf25dbb4764929f3a1a6ffe293c1ad7cf337b22d6d52270a` | 552 |
| `mobile/test/core/services/reconsent_notifikace_test.dart` | `c594b3ca848fec2ef1f024fccb22d4db587fc761404a6ee4ea6aa9f63a0253be` | 196 |
| `mobile/test/core/services/test_notifikace_nelze_zamenit_s_alarmem_test.dart` | `f4dce6fbe7a62ff8d8b28b3e1df083bb6ea9cad279e4161f15cc5f315a209321` | 183 |
| `mobile/test/core/services/trendovy_alarm_se_neztrati_test.dart` | `62bb0873496f13b5316029c71fb6b68869e220580347fa032404c20f6bf27224` | 236 |
| `mobile/test/core/services/u14_e1_notifikace_vykaji_2026_10_18_test.dart` | `19c6dc25293c4b359571bffa10d762f480e7f19bece5cfdf1b23f1ffc77b8207` | 138 |
| `mobile/test/core/services/u14_e2_texty_alarmu_2026_10_18_test.dart` | `dd14a801072ee8b45599f7d795493db0d1eb147021d1c07ceb55627b5ffff388` | 222 |
| `mobile/test/core/services/v4_opravy_notifikace_ucet_2026_09_26_test.dart` | `6eb967a6827843e61ab17cd77974d7b25e489049a3e298020fd18f7c60c067bf` | 538 |
| `mobile/test/core/utils/pizza_notifikace_2026_10_02_test.dart` | `191f332b38c9cad18a0e77527042560fa3ad8477b3f9ad050db13daab04599a8` | 438 |

Soubor `pizza_notifikace_2026_10_02_test.dart` má na disku konce řádků CRLF; po normalizaci na LF (tvar blobu HEAD) má SHA-256 `54ddf857cc754747481cf0e231d4b50b9c9d4ca0a96d608da558b837439bff72`.

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Fronta plánovaných oznámení](../../technika/fronta-planovanych-oznameni.md) · [Pizza připomínky](../../technika/pizza-pripominky.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md) · [Testy glykémie, statistik a hypo rizika](alarm-glykemie-statistiky-hypo-riziko-a-libre.md) · [Testy nočního vzorce, archivu a souhlasů](alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md) · [Testy výsledku upozornění, Nerušit a prioritního senzoru](alarm-vysledek-upozorneni-dnd-a-prioritni-senzor.md) · [Testy priority zdrojů, relace CGM a cooldownu trendu](alarm-priorita-zdroju-relace-cgm-a-cooldown-trendu.md) · [Testy přesných budíků, predikce hypo a notifikací bez tlačítek](alarm-presne-budiky-predikce-hypo-a-notifikace.md)

Osm mobilních testových modulů pokrývá frontu plánovaných notifikací při selhaném zobrazení a opožděně doručený plán druhé pizza dávky, staré upozornění po jídle, neodeslaný práh po jídle a stav systémového povolení notifikací, plán připomínek obnovy souhlasu, oddělení testovací notifikace od ostrého alarmu, trendovou pojistku alarmové rychlosti, vykání v notifikacích, texty alarmů a české názvy kanálů s kontrolou nezměněných podmínek alarmů ve zdroji, stará tlačítka notifikací z dřívější verze a úklid připomínek při přepnutí účtu a text pizza notifikace s vysvětlením druhé dávky. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 226 evidovaných identit: 112 terminálních test cases, 38 vlastních pomocných definic (třídy na oko s členy, helpery a lokální funkce), 41 registračních kořenů (osm `main`, jejich skupiny a lifecycle `setUp` a `tearDown`) a 35 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (v textech notifikací psaná `mmol/L`), rychlost změny v mmol/l za minutu, dávky a aktivní inzulin v jednotkách U, čas jako pevný okamžik `DateTime` v místním čase, v UTC (modul 4) nebo podle skutečných hodin `DateTime.now()` (skupiny s plánem na zítřek), uložené okamžiky v milisekundách epochy. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (trendová rychlost pro alarm, texty a kanály alarmů, podmínky alarmů citované ze zdroje, oddělení testovací notifikace a kanál hypo alarmu) stránka jen popisuje; prahy, okna, cooldown ani meze stáří nehodnotí.

- [CALC-SCHEDULED-QUEUE-DRAIN](../../technika/fronta-planovanych-oznameni.md), [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md) a [CALC-EXACT-ALARM-CLAIM](../../technika/presne-budiky.md) — vybírání fronty, opožděný text a nárok na zobrazení (modul 1).
- [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md), [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md) a [CALC-UI-NOTIFICATIONS-PERMISSION](../../technika/nastaveni-oznameni.md) — stáří upozornění po jídle, neodeslaný práh a stav povolení (modul 1).
- [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md) a [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md) — průměrovaná rychlost a dvoubodová pojistka pro alarm (modul 4).
- [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md) a [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md) — predikce hypo a podmínky alarmů, informace o náhradním zdroji a kanál hypo alarmu (moduly 3, 5 a 6). Žádný test zde alarm nespouští ani nedoručuje.
- [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md), [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md) a [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md) — staré příznaky a tlačítka, série budíků, doručení smyčkou, dluh odečtu a cíl klepnutí (modul 7). Připomínka dávku neurčuje.
- [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md) a [CALC-SECOND-DOSE-MOBILE-EXPLANATION](../../technika/pozdni-vzestup-mobilni-kontrakt.md) — brány textu pizza notifikace a vysvětlení druhé dávky (moduly 1, 5 a 8). Číslo druhé dávky je vstup ze serveru.

Případy, které kontrolují jen text zdroje, plán připomínek obnovy souhlasu, text alarmu, název kanálu nebo úklid účtu, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých auditů, incidentů a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `notifikace_v1_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/notifikace_v1_2026_09_25_test.dart`

Mobilní modul (audit V1-E 25. 9. 2026; dokumentační komentář `main` ř. 16–21) hlídá opravy notifikací: frontu [`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5) při selhaném zobrazení (M23), opožděně doručený plán druhé dávky [`PizzaEffectReminderService`](../mobile/pizza-pripominky.md#symbol-17ad543c9bf9b5b8) (M46 / D007), staré upozornění po jídle v [`NotificationService.buildPostMealAlertText`](../mobile/oznameni-po-jidle.md#symbol-04c6bdd5daa231d4) a [`NotificationService.isPostMealAlertStale`](../mobile/oznameni-po-jidle.md#symbol-58ca79f387b54b9f) (C14 / Q14 A), neodeslaný práh po jídle (M47; [`UserSettingsService.pushPostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-5358475d5152d779), [`UserSettingsService.flushPendingPostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-9d39b10c91e7fae6), [`UserSettingsService.resolvePostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-00548818765296c0)) a stav systémového povolení notifikací [`notificationPermissionUiState`](../mobile/nastaveni-oznameni.md#symbol-a5b15bccc3d92e2f) s dlaždicí [`NotificationPermissionTile`](../mobile/nastaveni-oznameni.md#symbol-de6d4ccfdf2e682a) (M48 / D006). Brána na oko `_FakeGateway` implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db); `SharedPreferences` jsou v paměti. Skupina 2 počítá čas jídla ze skutečných hodin (zítřek 12:00), ostatní skupiny mají pevné okamžiky. Případy č. 18, 19, 20 jsou widgetové (`testWidgets`) s českou lokalizací. Podle dokumentačního komentáře by každý test na kódu před V1-E selhal; to se zde neověřuje.

### Dohledatelné test cases

<a id="symbol-b35ad474d3fc6b17"></a>
#### 1. Selhané zobrazení nechá položku ve frontě a další cyklus ji ukáže právě jednou

**ID:** `SYMBOL-b35ad474d3fc6b17` · **Volání:** ř. 56 · **Callback:** `57–105` · **Skupina:** [`main.@group:1`](#symbol-8840c610460167e4) · **Původní název:** `show hodí ⇒ fronta položku drží, fired marker NENÍ; další drain zobrazí právě 1×`

**Příprava:** `enqueueOne()` s výchozím `canSchedule: false` (brána nemá budík) zařadí položku `id: 30` na `fireAt`; `gw.showThrows = true`. [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70) v čase `fireAt` + 1 minuta, potom s `showThrows = false` v `fireAt` + 6 minut (komentář: další cyklus smyčky za 5 min) a nakonec v `fireAt` + 11 minut.

**Požadovaný assert contract:** Po prvním `drain`: `gw.shown` je prázdné, ID ve frontě (`queue(prefs)`) obsahují 30, klíč `${ScheduledNotificationQueue.kFiredPrefix}30` je `null` (důvod: marker „doručeno“ se píše až po úspěšném `show()`) a nárok `${ExactAlarmScheduler.claimPrefix}sched_30` je `null` (důvod: jinak by příští cyklus mlčel). Po druhém `drain` je `gw.shown` `<int>[30]` a fronta prázdná; po třetím zůstává `gw.shown` `<int>[30]` (zobrazeno právě jednou).

**Meze:** Selhání zobrazení napodobuje jen fake (`StateError`). Obsah notifikace se nekontroluje. Vazba: [CALC-SCHEDULED-QUEUE-DRAIN](../../technika/fronta-planovanych-oznameni.md), [CALC-EXACT-ALARM-CLAIM](../../technika/presne-budiky.md).

<a id="symbol-b24ca445b3f0aab5"></a>
#### 2. Nasazený budík, který nevystřelil: po selhaném zobrazení příští cyklus nemlčí

**ID:** `SYMBOL-b24ca445b3f0aab5` · **Volání:** ř. 107 · **Callback:** `108–133` · **Skupina:** [`main.@group:1`](#symbol-8840c610460167e4) · **Původní název:** `budík nasazený, nevystřelil, show hodí ⇒ příští cyklus NEMLČÍ (zrušený budík se nesmí vyložit jako „doručil budík")`

**Příprava:** `enqueueOne(canSchedule: true)` (brána smí plánovat budík); `gw.showThrows = true`. `afterGrace` = `fireAt` + `ExactAlarmScheduler.fallbackGrace` + 1 sekunda; `drain` v `afterGrace`, potom s `showThrows = false` v `afterGrace` + 5 minut.

**Požadovaný assert contract:** Po prvním `drain` je `gw.shown` prázdné a fronta obsahuje 30; po druhém je `gw.shown` `<int>[30]` (důvod: ticho je horší než duplikát).

**Meze:** Hodnotu `fallbackGrace` test neuvádí. Fake budík nikdy „nevystřelí“; zda `drain` budík mezitím zrušil, test nekontroluje (`gw.scheduled` se neověřuje). Vazba: [CALC-SCHEDULED-QUEUE-DRAIN](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-44708b0e73412661"></a>
#### 3. Plán druhé dávky doručený 3 h po termínu má opožděný text s původním číslem

**ID:** `SYMBOL-44708b0e73412661` · **Volání:** ř. 177 · **Callback:** `178–191` · **Zmrazený rozsah (historie):** `177–190` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `drain 3 h po plánu ⇒ „doručeno opožděně", čas jídla, číslo zachováno`

**Příprava:** `plan()` ([`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s dávkou 4,0 U, odkladem 60 min a jídlem `Pizza Margherita` zítra ve 12:00) přes bránu bez budíku; [`ScheduledNotificationQueue.drain`](../mobile/fronta-planovanych-oznameni.md#symbol-adf0ba95edc93b70) v čase `planned` (13:00) + 3 hodiny.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]` a `expectLateText` nad titulkem a textem jediné zobrazené specifikace projde: text obsahuje „doručeno opožděně“, „NEJDE o aktuální doporučení“, `4,0 U`, název jídla, „v 12:00“ a „13:00“, neobsahuje „Doporučeno“ a titulek neobsahuje „čas na druhou dávku“.

**Meze:** Čas jídla je zítřek podle skutečných hodin; „3 h“ i „13:00“ platí jen relativně k němu. Číslo dávky se nepočítá, 4,0 U je vstup testu. Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-5c34207e814c6788"></a>
#### 4. Bez pevné expirace: plán se doručí i 48 h po termínu, s číslem

**ID:** `SYMBOL-5c34207e814c6788` · **Volání:** ř. 193 · **Callback:** `194–207` · **Zmrazený rozsah (historie):** `193–206` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `⛔ žádná pevná expirace: 48 h po plánu se plán pořád doručí s číslem`

**Příprava:** `plan()`; `drain` v `planned` + 48 hodin.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]` a `expectLateText` nad titulkem a textem jediné zobrazené specifikace projde (stejné podmínky jako v případu č. 3).

**Meze:** Delší odstup test nezkouší; že horní mez neexistuje, dokládá jen tento jeden bod. Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-fd6a2de422aa121b"></a>
#### 5. Doručení 10 min po plánu: běžný text bez označení zpoždění

**ID:** `SYMBOL-fd6a2de422aa121b` · **Volání:** ř. 209 · **Callback:** `210–228` · **Zmrazený rozsah (historie):** `209–227` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `drain 10 min po plánu ⇒ text beze změny (běžné zpoždění smyčky)`

**Příprava:** `plan()`; `drain` v `planned` + 10 minut.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]`; text jediné specifikace obsahuje „Obvyklá druhá dávka: 4,0 U“ (komentář: B8.3 z 2. 10. 2026 místo „Doporučeno“) a neobsahuje „opožděně“.

**Meze:** Mez, od které se text označí jako opožděný, test neuvádí; zkouší jen 10 minut a v případu č. 3 celkem 3 hodiny. Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md), [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-6dcc66fa4265d3a3"></a>
#### 6. Kontrola při startu 3 h po plánu: opožděný text s číslem

**ID:** `SYMBOL-6dcc66fa4265d3a3` · **Volání:** ř. 230 · **Callback:** `231–240` · **Zmrazený rozsah (historie):** `230–239` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `checkPendingOnStartup 3 h po plánu ⇒ opožděný text, číslo zachováno`

**Příprava:** `plan()`; [`PizzaEffectReminderService.checkPendingOnStartup`](../mobile/pizza-pripominky.md#symbol-d0c094653c2db95a) s `now` = `planned` + 3 hodiny, bez `drain`.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]` a `expectLateText` nad titulkem a textem jediné zobrazené specifikace projde.

**Meze:** Prefs se do volání nepředávají; služba si je bere sama (zde nečteno). Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-5fc63edf68610b66"></a>
#### 7. Kontrola při startu 10 min po plánu: běžný text

**ID:** `SYMBOL-5fc63edf68610b66` · **Volání:** ř. 242 · **Callback:** `242–255` · **Zmrazený rozsah (historie):** `241–254` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `checkPendingOnStartup 10 min po plánu ⇒ beze změny`

**Příprava:** `plan()`; `checkPendingOnStartup` s `now` = `planned` + 10 minut.

**Požadovaný assert contract:** `gw.shown` je `<int>[30]` a text jediné specifikace obsahuje „Obvyklá druhá dávka: 4,0 U“.

**Meze:** Na rozdíl od případu č. 5 se nepřítomnost slova „opožděně“ nekontroluje. Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-50d2e5e956a9cc49"></a>
#### 8. Opožděný text plánu bez čísla dávky si číslo nevymyslí

**ID:** `SYMBOL-50d2e5e956a9cc49` · **Volání:** ř. 257 · **Callback:** `257–266` · **Zmrazený rozsah (historie):** `256–265` · **Skupina:** [`main.@group:2`](#symbol-d5addd37e30660a0) · **Původní název:** `plán bez naměřeného čísla ⇒ opožděný text si číslo nevymyslí`

**Příprava:** Synchronní volání [`PizzaEffectReminderService.lateNotificationBody`](../mobile/pizza-pripominky.md#symbol-0fbaf85ec268d966) s `dose: null`, `fireAt: planned` a `mealTime: meal`; brána ani fronta se nepoužijí.

**Požadovaný assert contract:** Text obsahuje „bez naměřeného čísla“ a „doručeno opožděně“ a neobsahuje `" U "` (jednotka obklopená mezerami).

**Meze:** Kontrola `" U "` nezachytí jednotku na konci věty nebo před interpunkcí. Vazba: [CALC-SCHEDULED-QUEUE-LATE](../../technika/fronta-planovanych-oznameni.md).

<a id="symbol-9d096d384dada476"></a>
#### 9. Hypo upozornění po jídle staré 48 h: bez výzvy „Snězte“, jen záznam

**ID:** `SYMBOL-9d096d384dada476` · **Volání:** ř. 275 · **Callback:** `275–290` · **Zmrazený rozsah (historie):** `274–289` · **Skupina:** [`main.@group:3`](#symbol-da3225c25a1416ba) · **Původní název:** `hypo alert 48 h starý ⇒ bez „Snězte", jen záznam`

**Příprava:** [`NotificationService.buildPostMealAlertText`](../mobile/oznameni-po-jidle.md#symbol-04c6bdd5daa231d4) s jídlem `oběd`, úrovní `hypo`, CGM 3,1 mmol/l, dávkou 6,0 U a časem jídla `now` − 48 h; `now` = 25. 9. 2026 9:00.

**Požadovaný assert contract:** `t.isStale` je `true`; text ani titulek neobsahují „Snězte“; text obsahuje „předevčírem“, „3,1“ a „NEJDE o aktuální stav“.

**Meze:** Titulek se kromě nepřítomnosti „Snězte“ nekontroluje. Hodnota 3,1 mmol/l je vstup testu, práh hypo se tu nehodnotí. Vazba: [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md).

<a id="symbol-a3ac8149f10b68a3"></a>
#### 10. Vysoké upozornění po jídle staré 48 h: bez rady ke korekci

**ID:** `SYMBOL-a3ac8149f10b68a3` · **Volání:** ř. 292 · **Callback:** `292–303` · **Zmrazený rozsah (historie):** `291–302` · **Skupina:** [`main.@group:3`](#symbol-da3225c25a1416ba) · **Původní název:** `high alert 48 h starý ⇒ bez „Zvažte korekci"`

**Příprava:** `buildPostMealAlertText` s úrovní `high`, CGM 13,4 mmol/l, bez dávky a s časem jídla `now` − 48 h.

**Požadovaný assert contract:** `t.isStale` je `true`; text neobsahuje „Zvažte korekci“ ani „korekci“.

**Meze:** Ostatní obsah textu ani titulek se nekontrolují. Vazba: [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md).

<a id="symbol-1e553df79bd175d3"></a>
#### 11. Čerstvé hypo upozornění (jídlo před 2 h) zůstává beze změny

**ID:** `SYMBOL-1e553df79bd175d3` · **Volání:** ř. 305 · **Callback:** `305–318` · **Zmrazený rozsah (historie):** `304–316` · **Skupina:** [`main.@group:3`](#symbol-da3225c25a1416ba) · **Původní název:** `čerstvý hypo alert (jídlo před 2 h) ⇒ beze změny`

**Příprava:** Jako případ č. 9, ale s časem jídla `now` − 2 h.

**Požadovaný assert contract:** `t.isStale` je `false`; text se přesně rovná „Dali jste 6,0 U. Snězte záchranné sacharidy.“ (komentář: N10 kolo 3, čárka, text jen česky) a titulek obsahuje „hypo po oběd“.

**Meze:** Titulek se kontroluje jen podřetězcem. Vazba: [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md).

<a id="symbol-ab3c15611fcef890"></a>
#### 12. Hranice stáří: 2 h 45 min + 30 min od jídla

**ID:** `SYMBOL-ab3c15611fcef890` · **Volání:** ř. 320 · **Callback:** `320–336` · **Zmrazený rozsah (historie):** `318–334` · **Skupina:** [`main.@group:3`](#symbol-da3225c25a1416ba) · **Původní název:** `hranice: 2 h 45 min + 30 min od jídla`

**Příprava:** Čas jídla `meal` = `now` − 3 h 15 min. [`NotificationService.isPostMealAlertStale`](../mobile/oznameni-po-jidle.md#symbol-58ca79f387b54b9f) s `now` − 1 minuta a s `now` + 1 minuta.

**Požadovaný assert contract:** Minutu před hranicí vrátí `false`, minutu po ní `true`.

**Meze:** Přesně na hranici test neměří; součet 2 h 45 min + 30 min uvádí jen název a vstup testu, produkční konstanty se zde nečetly. Vazba: [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md).

<a id="symbol-4eb3549b504946fe"></a>
#### 13. Bez času jídla se stáří nezná a upozornění se neztiší

**ID:** `SYMBOL-4eb3549b504946fe` · **Volání:** ř. 338 · **Callback:** `338–347` · **Zmrazený rozsah (historie):** `336–345` · **Skupina:** [`main.@group:3`](#symbol-da3225c25a1416ba) · **Původní název:** `bez času jídla stáří neznáme ⇒ alert se neztiší (DK5)`

**Příprava:** `buildPostMealAlertText` s úrovní `hypo`, CGM 3,1 mmol/l, bez času jídla a bez dávky.

**Požadovaný assert contract:** `t.isStale` je `false` a text obsahuje „Snězte“.

**Meze:** „DK5“ v názvu odkazuje na dřívější rozhodnutí; jeho text se zde nečetl. Vazba: [CALC-POSTMEAL-MOBILE-STALE](../../technika/oznameni-po-jidle.md).

<a id="symbol-8d2031dc8781fa91"></a>
#### 14. Neodeslaný práh po jídle: příznak, opakované odeslání a přednost před serverem

**ID:** `SYMBOL-8d2031dc8781fa91` · **Volání:** ř. 354 · **Callback:** `355–392` · **Zmrazený rozsah (historie):** `353–390` · **Skupina:** [`main.@group:4`](#symbol-8440e77b6f97e86f) · **Původní název:** `PUT selže ⇒ pending; další sync pošle 7,5; loader s pending nevezme serverových 10`

**Příprava:** [`UserSettingsService.pushPostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-5358475d5152d779) s hodnotou 7,5 a odesílačem, který vyhodí `StateError` (offline). Potom [`UserSettingsService.resolvePostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-00548818765296c0) se serverovou hodnotou 10,0; [`UserSettingsService.flushPendingPostMealThreshold`](../mobile/mistni-nastaveni.md#symbol-9d39b10c91e7fae6) s odesílačem, který předaná pole přidá do seznamu `sent`; nakonec `resolvePostMealThreshold` se serverovou hodnotou 9,0.

**Požadovaný assert contract:** `push` vrátí `false`; [`UserSettingsService.isPostMealThresholdPending`](../mobile/mistni-nastaveni.md#symbol-3a74094de1bfe519) je `true` a v prefs pod `postMealThresholdKey` je 7,5. Rozhodnutí se serverem 10,0 vrátí 7,5 (komentář: server hlásí starých 10). `flush` vrátí `true`, `sent` je přesně jedna mapa `{post_meal_threshold: 7.5}` a příznak je pak `false`. Bez příznaku vrátí rozhodnutí serverovou hodnotu 9,0.

**Meze:** Jednotku prahu test neuvádí; hodnoty jsou jen vstupy. Síť napodobuje callback, HTTP se nevolá. Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

<a id="symbol-f46d65c506419180"></a>
#### 15. Bez příznaku se nic neodesílá

**ID:** `SYMBOL-f46d65c506419180` · **Volání:** ř. 394 · **Callback:** `394–405` · **Zmrazený rozsah (historie):** `392–403` · **Skupina:** [`main.@group:4`](#symbol-8440e77b6f97e86f) · **Původní název:** `bez pending se nic neposílá`

**Příprava:** `flushPendingPostMealThreshold` nad prázdnými prefs s odesílačem, který jen zvýší čítač `calls`.

**Požadovaný assert contract:** `flush` vrátí `false` a `calls` je 0.

**Meze:** Zkouší jen stav bez příznaku. Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

<a id="symbol-19d383708dc2214a"></a>
#### 16. Hodnota změněná během odesílání zůstane neodeslaná

**ID:** `SYMBOL-19d383708dc2214a` · **Volání:** ř. 407 · **Callback:** `407–423` · **Zmrazený rozsah (historie):** `405–421` · **Skupina:** [`main.@group:4`](#symbol-8440e77b6f97e86f) · **Původní název:** `novější hodnota zvolená během odesílání zůstane pending`

**Příprava:** `pushPostMealThreshold` s hodnotou 7,5 a odesílačem, který selže; potom `flushPendingPostMealThreshold` s odesílačem, který během odeslání zapíše do prefs 8,0 (komentář: uživatel mezitím posunul slider).

**Požadovaný assert contract:** `isPostMealThresholdPending` je `true` (důvod: 8,0 ještě na serveru není).

**Meze:** Návratová hodnota `flush` ani uložená hodnota se nekontrolují. Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

<a id="symbol-9c6123ad1d8ee2aa"></a>
#### 17. Převod stavu povolení: neznámý stav není „povoleno“

**ID:** `SYMBOL-9c6123ad1d8ee2aa` · **Volání:** ř. 430 · **Callback:** `430–451` · **Zmrazený rozsah (historie):** `428–449` · **Skupina:** [`main.@group:5`](#symbol-e4ee26810bce44d4) · **Původní název:** `mapování stavu; „neznámý" ≠ „povoleno"`

**Příprava:** 5 volání [`notificationPermissionUiState`](../mobile/nastaveni-oznameni.md#symbol-a5b15bccc3d92e2f) se stavy `PermissionStatus` a s `null`.

**Požadovaný assert contract:** `granted` → `NotificationPermissionUiState.granted`, `denied` → `deniedCanAsk`, `permanentlyDenied` a `restricted` → `deniedGoToSettings`, `null` → `unknown` ([`NotificationPermissionUiState`](../mobile/nastaveni-oznameni.md#symbol-efd6ad955be331dd)).

**Meze:** Další hodnoty `PermissionStatus` test nezkouší. Vazba: [CALC-UI-NOTIFICATIONS-PERMISSION](../../technika/nastaveni-oznameni.md).

<a id="symbol-6705e0a72659e638"></a>
#### 18. Systémově zakázané notifikace: řádek zamítnutí a tlačítko „Povolit“

**ID:** `SYMBOL-6705e0a72659e638` · **Volání:** ř. 461 · **Callback:** `462–475` · **Zmrazený rozsah (historie):** `460–473` · **Skupina:** [`main.@group:5`](#symbol-e4ee26810bce44d4) · **Původní název:** `systémově zakázáno ⇒ červený řádek + „Povolit"`

**Příprava:** Widget [`NotificationPermissionTile`](../mobile/nastaveni-oznameni.md#symbol-de6d4ccfdf2e682a) v `host` se `statusReader`, který vrátí `PermissionStatus.denied`; `pumpAndSettle`.

**Požadovaný assert contract:** Právě jeden widget s klíčem `notif-permission-denied`, právě jeden text „Povolit“ a žádný text „Povoleno systémem.“.

**Meze:** Barvu řádku („červený“ v názvu) test nekontroluje. Vazba: [CALC-UI-NOTIFICATIONS-PERMISSION](../../technika/nastaveni-oznameni.md).

<a id="symbol-62ea12d18145dc0e"></a>
#### 19. Nezjistitelný stav: dlaždice „nezjištěno“, nikdy „povoleno“

**ID:** `SYMBOL-62ea12d18145dc0e` · **Volání:** ř. 477 · **Callback:** `478–490` · **Zmrazený rozsah (historie):** `476–488` · **Skupina:** [`main.@group:5`](#symbol-e4ee26810bce44d4) · **Původní název:** `stav nejde zjistit ⇒ „nezjištěno", NIKDY „povoleno"`

**Příprava:** `statusReader` vyhodí `StateError` (platform channel).

**Požadovaný assert contract:** Právě jeden widget s klíčem `notif-permission-unknown` a žádný text „Povoleno systémem.“.

**Meze:** Text „nezjištěno“ z názvu se nehledá; kontroluje se klíč widgetu. Vazba: [CALC-UI-NOTIFICATIONS-PERMISSION](../../technika/nastaveni-oznameni.md).

<a id="symbol-795e9ae953943b21"></a>
#### 20. Návrat aplikace do popředí znovu načte stav povolení

**ID:** `SYMBOL-795e9ae953943b21` · **Volání:** ř. 492 · **Callback:** `492–511` · **Zmrazený rozsah (historie):** `490–509` · **Skupina:** [`main.@group:5`](#symbol-e4ee26810bce44d4) · **Původní název:** `návrat do popředí ⇒ stav se znovu načte`

**Příprava:** Proměnná `status` = `permanentlyDenied`, `statusReader` ji vrací; po prvním `pumpAndSettle` se `status` změní na `granted` a binding projde stavy `inactive` a `resumed`.

**Požadovaný assert contract:** Před změnou je právě jeden text „Otevřít nastavení“; po návratu do popředí právě jeden text „Povoleno systémem.“.

**Meze:** Přechod stavů volá test přímo přes chráněný člen bindingu (komentář `ignore`); skutečný přechod aplikace se nesimuluje. Vazba: [CALC-UI-NOTIFICATIONS-PERMISSION](../../technika/nastaveni-oznameni.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-bf084c518803d8ae"></a>
#### `main`

**ID:** `SYMBOL-bf084c518803d8ae` · **Umístění:** `16–513` · **Zmrazený rozsah (historie):** `16–511` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 5 skupin a definuje lokální funkci [`main.queue`](#symbol-647017c98d0d2a58); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Dokumentační komentář (ř. 16–21) uvádí podklady auditu V1-E.

<a id="symbol-c6565e4806ae8f87"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c6565e4806ae8f87` · **Volání:** ř. 25 · **Umístění:** `25–28` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences` a `SharedPreferences.resetStatic()`.

<a id="symbol-647017c98d0d2a58"></a>
#### `main.queue`

**ID:** `SYMBOL-647017c98d0d2a58` · **Umístění:** `30–34` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-bf084c518803d8ae)

Lokální funkce: přečte text fronty z prefs (`ScheduledNotificationQueue.kQueueKey`); chybějící nebo prázdný text dá prázdný seznam, jinak dekóduje JSON na seznam map. Podle výskytu jména ve zdroji ho používají 2 z 20 případů modulu (č. 1, 2).

<a id="symbol-8840c610460167e4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8840c610460167e4` · **Volání:** ř. 39 · **Umístění:** `39–134` · **Role:** registrační kořen

Skupina `M23 — show() selže ⇒ položka zůstane ve frontě` registruje 2 případy (č. 1, 2) a definuje lokální funkci [`main.@group:1.enqueueOne`](#symbol-bae07dbdb36e65a1). Proměnná skupiny `fireAt` = 25. 9. 2026 3:00 (komentář: noc, telefon zamčený).

<a id="symbol-bae07dbdb36e65a1"></a>
#### `main.@group:1.enqueueOne`

**ID:** `SYMBOL-bae07dbdb36e65a1` · **Umístění:** `42–54` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-8840c610460167e4)

Asynchronní lokální funkce skupiny: vytvoří `_FakeGateway` s daným `canSchedule` (výchozí `false`) a přes [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) zařadí položku `id: 30` na `fireAt` s titulkem „Připomínka“ a kanálem `pizza_effect_reminder`; vrátí bránu. Podle výskytu jména ve zdroji ho používají 2 z 20 případů modulu (č. 1, 2).

<a id="symbol-d5addd37e30660a0"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d5addd37e30660a0` · **Volání:** ř. 139 · **Umístění:** `139–267` · **Zmrazený rozsah (historie):** `139–266` · **Role:** registrační kořen

Skupina `M46 / D007 — opožděně doručený plán druhé dávky` registruje 6 případů (č. 3, 4, 5, 6, 7, 8) a definuje lokální funkce [`main.@group:2.plan`](#symbol-bcd704c1efd26809), [`main.@group:2.expectLateText`](#symbol-6d29558d0b20968c). Proměnné skupiny: `late _FakeGateway gw`, `tomorrow` = skutečný čas + 1 den, `meal` = zítra 12:00 a `planned` = `meal` + 60 min (komentář: 13:00).

<a id="symbol-5729ffb58e017ca2"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-5729ffb58e017ca2` · **Volání:** ř. 145 · **Umístění:** `145–148` · **Role:** registrační kořen

Lifecycle skupiny před každým jejím případem: `gw` = `_FakeGateway(canSchedule: false)` (komentář: bez budíku doručí smyčka) a `PizzaEffectReminderService.gatewayOverride = gw`.

<a id="symbol-e8216c84bccf1777"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-e8216c84bccf1777` · **Volání:** ř. 150 · **Umístění:** `150–152` · **Role:** registrační kořen

Lifecycle skupiny po každém jejím případu: `PizzaEffectReminderService.gatewayOverride = null`.

<a id="symbol-bcd704c1efd26809"></a>
#### `main.@group:2.plan`

**ID:** `SYMBOL-bcd704c1efd26809` · **Umístění:** `154–162` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-d5addd37e30660a0)

Lokální šipková funkce skupiny: [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s `dose: 4.0`, `delayMin: 60`, `mealTime: meal`, `now` = `meal` + 5 min, UUID jídla, porcí 1,0 a názvem `Pizza Margherita`. Podle výskytu jména ve zdroji ho používá 5 z 20 případů modulu (č. 3, 4, 5, 6, 7).

<a id="symbol-6d29558d0b20968c"></a>
#### `main.@group:2.expectLateText`

**ID:** `SYMBOL-6d29558d0b20968c` · **Umístění:** `164–175` · **Zmrazený rozsah (historie):** `164–174` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-d5addd37e30660a0)

Lokální funkce skupiny s vlastními asercemi nad titulkem a textem: text obsahuje „doručeno opožděně“, „NEJDE o aktuální doporučení“, `4,0 U` (důvod D007: číslo plánu zůstává; komentář N10 kolo 2: čárka), `Pizza Margherita`, „v 12:00“ (čas jídla = kotva plánu) a „13:00“ (den a čas plánu) a neobsahuje „Doporučeno“; titulek neobsahuje „čas na druhou dávku“. Podle výskytu jména ve zdroji ho používají 3 z 20 případů modulu (č. 3, 4, 6).

<a id="symbol-da3225c25a1416ba"></a>
#### `main.@group:3`

**ID:** `SYMBOL-da3225c25a1416ba` · **Volání:** ř. 272 · **Umístění:** `272–348` · **Zmrazený rozsah (historie):** `271–346` · **Role:** registrační kořen

Skupina `C14 / Q14 A — staré upozornění po jídle` registruje 5 případů (č. 9, 10, 11, 12, 13). Proměnná skupiny `now` = 25. 9. 2026 9:00.

<a id="symbol-8440e77b6f97e86f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-8440e77b6f97e86f` · **Volání:** ř. 353 · **Umístění:** `353–424` · **Zmrazený rozsah (historie):** `351–422` · **Role:** registrační kořen

Skupina `M47 — práh po jídle: pending + retry, loader nepřepíše` registruje 3 případy (č. 14, 15, 16).

<a id="symbol-e4ee26810bce44d4"></a>
#### `main.@group:5`

**ID:** `SYMBOL-e4ee26810bce44d4` · **Volání:** ř. 429 · **Umístění:** `429–512` · **Zmrazený rozsah (historie):** `427–510` · **Role:** registrační kořen

Skupina `M48 / D006 — stav Permission.notification` registruje 4 případy (č. 17, 18, 19, 20) a definuje lokální funkci [`main.@group:5.host`](#symbol-6f14b68ce45710aa). Komentář skupiny: texty dlaždice jsou v ARB, proto hostitel potřebuje překlady a češtinu.

<a id="symbol-6f14b68ce45710aa"></a>
#### `main.@group:5.host`

**ID:** `SYMBOL-6f14b68ce45710aa` · **Umístění:** `454–459` · **Zmrazený rozsah (historie):** `452–457` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-e4ee26810bce44d4)

Lokální šipková funkce skupiny: `MaterialApp` s lokalizací `cs`, delegáty a podporovanými jazyky `AppLocalizations` a `Scaffold` s daným widgetem. Podle výskytu jména ve zdroji ho používají 3 z 20 případů modulu (č. 18, 19, 20).

<a id="symbol-d92463150ad6800f"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-d92463150ad6800f` · **Umístění:** `515–552` · **Zmrazený rozsah (historie):** `513–550` · **Role:** třída na oko

Brána notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db) (dokumentační komentář: plugin má privátní konstruktor; kopie vzoru z `exact_alarm_belt_and_braces_test.dart`). Pole `canSchedule`, `showThrows`, seznamy `shown` a `shownSpecs` a mapa `scheduled`. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nepoužívá přímo; používají ho helper [`main.@group:1.enqueueOne`](#symbol-bae07dbdb36e65a1), registrace [`main.@group:2`](#symbol-d5addd37e30660a0), [`main.@group:2.@setUp:1`](#symbol-5729ffb58e017ca2).

<a id="symbol-682684d09aba5328"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-682684d09aba5328` · **Umístění:** `518` · **Zmrazený rozsah (historie):** `516` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-d92463150ad6800f)

Pojmenovaný volitelný `canSchedule` (výchozí `true`).

<a id="symbol-524112d7991dff72"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-524112d7991dff72` · **Umístění:** `527–532` · **Zmrazený rozsah (historie):** `525–530` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-d92463150ad6800f)

Implementace [`show`](../mobile/presne-budiky.md#symbol-fe4640536936f44a): při `showThrows` vyhodí `StateError`; jinak přidá ID do `shown` a specifikaci do `shownSpecs`.

<a id="symbol-3eb17ca0b10cd4a1"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-3eb17ca0b10cd4a1` · **Umístění:** `534–543` · **Zmrazený rozsah (historie):** `532–541` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-d92463150ad6800f)

Implementace [`scheduleExact`](../mobile/presne-budiky.md#symbol-dc7506ff791f1e12): při `canSchedule == false` vrátí `false`; jinak zapíše `scheduled[id] = fireAt` a vrátí `true`.

<a id="symbol-059c8237c54d95e9"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-059c8237c54d95e9` · **Umístění:** `545–548` · **Zmrazený rozsah (historie):** `543–546` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-d92463150ad6800f)

Odebere ID ze `scheduled`.

<a id="symbol-de870559328382a0"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-de870559328382a0` · **Umístění:** `550–551` · **Zmrazený rozsah (historie):** `548–549` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-d92463150ad6800f)

Vrátí množinu klíčů `scheduled`, nikdy `null`.

## Modul 2: `reconsent_notifikace_test.dart`

**Zdroj:** `mobile/test/core/services/reconsent_notifikace_test.dart`

Mobilní modul (vznik 19. 9. 2026) testuje čistý výpočet plánu připomínek obnovy souhlasu [`ReconsentNotifikace.naplanuj`](../mobile/souhlasy-pripominky.md#symbol-8ad841a6a9b7a1db) ([`ReconsentNotifikace`](../mobile/souhlasy-pripominky.md#symbol-be3343799c7dcbf9)) bez pluginu a bez prefs, s předaným časem. Vstupem je lhůta [`LhutaObnoveni`](../mobile/souhlasy-data.md#symbol-0e012fde5b23a95e) a názvy účelů, výsledkem seznam [`PlanovanaPripominka`](../mobile/souhlasy-pripominky.md#symbol-a6ba056878181792) s pořadím `poradi`, časem `fireAt`, titulkem a textem. Modulová proměnná `_ted` = 19. 9. 2026 9:00 (bez vlastní identity) je výchozí „teď“. Testy nic neplánují v systému ani nezobrazují; kanál a ID se kontrolují jen jako konstanty. Glykémie ani alarm se modulu netýkají, kromě kontroly, že kanál připomínek není alarmový.

### Dohledatelné test cases

<a id="symbol-5f066e5eda69890d"></a>
#### 1. Vypnutá varianta C: žádná připomínka

**ID:** `SYMBOL-5f066e5eda69890d` · **Volání:** ř. 41 · **Callback:** `41–45` · **Skupina:** [`main.@group:1`](#symbol-6ccf77105fd7e184) · **Původní název:** `🔴 vypnutá varianta C ⇒ ⛔ ŽÁDNÁ notifikace`

**Příprava:** `_plan(_lhuta(zapnuto: false))`.

**Požadovaný assert contract:** Plán je prázdný.

**Meze:** Komentář (ř. 42–43) zdůvodňuje, proč nehrozit zastavením, dokud ho server nedělá; to test neověřuje. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-c7f9c71b9c089cb3"></a>
#### 2. Bez stanovené lhůty žádná připomínka

**ID:** `SYMBOL-c7f9c71b9c089cb3` · **Volání:** ř. 47 · **Callback:** `47–49` · **Skupina:** [`main.@group:1`](#symbol-6ccf77105fd7e184) · **Původní název:** `lhůta není stanovená ⇒ ⛔ nic`

**Příprava:** `_lhuta(lhutaDnu: null)`, ostatní vstupy výchozí.

**Požadovaný assert contract:** Plán je prázdný.

**Meze:** Jen tato jedna kombinace. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-0fc6218b6c6827f2"></a>
#### 3. Žádný účel nečeká na potvrzení: žádná připomínka

**ID:** `SYMBOL-0fc6218b6c6827f2` · **Volání:** ř. 51 · **Callback:** `51–53` · **Skupina:** [`main.@group:1`](#symbol-6ccf77105fd7e184) · **Původní název:** `⛔ nikdo nečeká na potvrzení ⇒ ⛔ nic`

**Příprava:** `_lhuta(zbyva: const {})`.

**Požadovaný assert contract:** Plán je prázdný.

**Meze:** Jen prázdná mapa zbývajících dní. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d2ec752e637414ba"></a>
#### 4. Po lhůtě se nepřipomíná

**ID:** `SYMBOL-d2ec752e637414ba` · **Volání:** ř. 55 · **Callback:** `55–59` · **Skupina:** [`main.@group:1`](#symbol-6ccf77105fd7e184) · **Původní název:** `⛔ už je po lhůtě ⇒ ⛔ NEPŘIPOMÍNAT`

**Příprava:** Zbývá 0 dní (`model_training: 0`).

**Požadovaný assert contract:** Plán je prázdný.

**Meze:** Komentář: zastavení se hlásí jinudy (dialog a trvalý pásek); to se zde nekontroluje. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-3940ad8cd8649d70"></a>
#### 5. Nejvýše 3 připomínky

**ID:** `SYMBOL-3940ad8cd8649d70` · **Volání:** ř. 63 · **Callback:** `63–72` · **Skupina:** [`main.@group:2`](#symbol-7b6372cdb0f58467) · **Původní název:** `⛔ nikdy víc než tři`

**Příprava:** Konstanta `ReconsentNotifikace.maxPripominek`; potom plán pro 6 hodnot zbývajících dní (10, 9, 7, 5, 3 a 1).

**Požadovaný assert contract:** `maxPripominek` je 3 a délka každého plánu je nejvýše 3.

**Meze:** Jiné lhůty než 10 dní ani jiné účely test nezkouší. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-6b9d983503fb7510"></a>
#### 6. Na začátku lhůty vzniknou přesně 3 připomínky

**ID:** `SYMBOL-6b9d983503fb7510` · **Volání:** ř. 74 · **Callback:** `74–78` · **Skupina:** [`main.@group:2`](#symbol-7b6372cdb0f58467) · **Původní název:** `⭐ na začátku lhůty vzniknou právě tři`

**Příprava:** Zbývá 10 dní z výchozí lhůty 10 dní.

**Požadovaný assert contract:** Plán má 3 položky s pořadím `[1, 2, 3]`.

**Meze:** Časy položek se zde nekontrolují. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-1633dfb2c78777b8"></a>
#### 7. Pozdě v lhůtě zbudou jen připomínky, které ještě nenastaly

**ID:** `SYMBOL-1633dfb2c78777b8` · **Volání:** ř. 80 · **Callback:** `80–84` · **Skupina:** [`main.@group:2`](#symbol-7b6372cdb0f58467) · **Původní název:** `⭐ pozdě v lhůtě už jen ty, které nestihly minout`

**Příprava:** Zbývají 3 dny.

**Požadovaný assert contract:** Pořadí položek plánu je `[1, 3]` (komentář: půlka, 5. den, už minula).

**Meze:** Časy položek se nekontrolují. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-76a3fb6dc13598ee"></a>
#### 8. Připomínky jdou v čase po sobě

**ID:** `SYMBOL-76a3fb6dc13598ee` · **Volání:** ř. 88 · **Callback:** `88–94` · **Skupina:** [`main.@group:3`](#symbol-0faf5ab60f2daa2a) · **Původní název:** `⭐ připomínky jdou v čase po sobě`

**Příprava:** Výchozí lhůta (10 dní, zbývá 10).

**Požadovaný assert contract:** Každá další položka má `fireAt` ostře později než předchozí.

**Meze:** Pořadí v seznamu se bere tak, jak ho výpočet vrátí. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-4f9fbec433b43722"></a>
#### 9. Připomínky nechodí v noci: poledne místo 3:15

**ID:** `SYMBOL-4f9fbec433b43722` · **Volání:** ř. 96 · **Callback:** `96–104` · **Skupina:** [`main.@group:3`](#symbol-0faf5ab60f2daa2a) · **Původní název:** `🔴 ⛔ NIKDY v noci — poledne, ⛔ ne 3 ráno`

**Příprava:** Výchozí lhůta, `ted` = 19. 9. 2026 3:15.

**Požadovaný assert contract:** Všechny položky kromě první mají `fireAt.hour` 12.

**Meze:** První položka (`skip(1)`) se nekontroluje, takže název „nikdy v noci“ test pro první připomínku nedokládá. Komentář: noční buzení je vyhrazené glykémii. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-9f896cf7f4d78180"></a>
#### 10. Poslední připomínka padne na poslední den lhůty

**ID:** `SYMBOL-9f896cf7f4d78180` · **Volání:** ř. 106 · **Callback:** `106–113` · **Skupina:** [`main.@group:3`](#symbol-0faf5ab60f2daa2a) · **Původní název:** `⭐ poslední připomínka padne na poslední den lhůty`

**Příprava:** Zbývá 10 dní; vybere se položka s pořadím 3.

**Požadovaný assert contract:** Rozdíl `fireAt` od `_ted` je 10 celých dní.

**Meze:** Komentář (ř. 107–108): zastavení přijde až den poté, protože práh je ostře větší; to test neověřuje. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-9e98ba416026e0ef"></a>
#### 11. Druhá připomínka padne do půlky lhůty

**ID:** `SYMBOL-9e98ba416026e0ef` · **Volání:** ř. 115 · **Callback:** `115–119` · **Skupina:** [`main.@group:3`](#symbol-0faf5ab60f2daa2a) · **Původní název:** `⭐ druhá připomínka padne do půlky lhůty`

**Příprava:** Zbývá 10 dní; položka s pořadím 2.

**Požadovaný assert contract:** Rozdíl `fireAt` od `_ted` je 5 celých dní.

**Meze:** Jen lhůta 10 dní. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d39b49fc013a1589"></a>
#### 12. Kratší serverová lhůta posune i půlku

**ID:** `SYMBOL-d39b49fc013a1589` · **Volání:** ř. 121 · **Callback:** `121–131` · **Skupina:** [`main.@group:3`](#symbol-0faf5ab60f2daa2a) · **Původní název:** `⛔ lhůta se ⛔ nebere natvrdo — kratší lhůta posune i půlku`

**Příprava:** `naplanuj` přímo s lhůtou 4 dny, zbývá 4, a s názvem účelu `Trénink modelu`.

**Požadovaný assert contract:** Položka s pořadím 2 je 2 celé dny po `_ted`.

**Meze:** Komentář: lhůta je serverová a v aplikaci nesmí žít podruhé; test to dokládá jen touto jednou lhůtou. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-24087c0695f546e4"></a>
#### 13. Prostřední a poslední připomínka jmenují, co se pozastaví

**ID:** `SYMBOL-24087c0695f546e4` · **Volání:** ř. 135 · **Callback:** `135–143` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `🔴 prostřední a poslední JMENUJÍ, co se pozastaví`

**Příprava:** Výchozí lhůta s účelem `Trénink modelu (anonymně)`.

**Požadovaný assert contract:** Každá položka s pořadím větším než 1 má v textu „Trénink modelu“.

**Meze:** První připomínka se nekontroluje. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-8c945765c2bc614f"></a>
#### 14. Každá připomínka uklidní ohledně alarmů nebo řekne, že jde vše obnovit

**ID:** `SYMBOL-8c945765c2bc614f` · **Volání:** ř. 145 · **Callback:** `145–158` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `🔴 všechny říkají, že ALARMY BĚŽÍ DÁL`

**Příprava:** Výchozí lhůta.

**Požadovaný assert contract:** U každé položky obsahuje titulek a text převedené na malá písmena „glykémii“ nebo „obnoví“.

**Meze:** Podmínka je disjunkce: připomínka bez zmínky o alarmech, ale se slovem „obnoví“, ji splní. Název tvrdí víc než aserce. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d41eedbe0545271a"></a>
#### 15. Poslední připomínka slibuje, že je poslední

**ID:** `SYMBOL-d41eedbe0545271a` · **Volání:** ř. 160 · **Callback:** `160–165` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `⭐ poslední slibuje, že už otravovat nebudeme`

**Příprava:** Výchozí lhůta; položka s pořadím 3.

**Požadovaný assert contract:** Text převedený na malá písmena obsahuje „poslední“.

**Meze:** Komentář tvrdí, že slib kód drží (strop a značka); to test neověřuje. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-c4a3a26fc97eb61f"></a>
#### 16. Bez názvů účelů se nic nevymýšlí a řekne se obecně

**ID:** `SYMBOL-c4a3a26fc97eb61f` · **Volání:** ř. 167 · **Callback:** `167–175` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `⭐ bez názvů účelů se ⛔ nevymýšlí — řekne se obecně`

**Příprava:** `naplanuj` s prázdným seznamem názvů účelů.

**Požadovaný assert contract:** Položka s pořadím 2 má v textu „některé zpracování“.

**Meze:** Ostatní položky se nekontrolují. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d4f51c609425f934"></a>
#### 17. Kanál připomínek není alarmový

**ID:** `SYMBOL-d4f51c609425f934` · **Volání:** ř. 177 · **Callback:** `177–182` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `⛔ kanál ⛔ NENÍ alarmový`

**Příprava:** Konstanta `ReconsentNotifikace.channelId`.

**Požadovaný assert contract:** Není `glucose_alerts` a rovná se `reconsent_lhuta`.

**Meze:** S jinými kanály se nesrovnává; první aserce je slabší než druhá. Vazba: bez CALC karty (plán připomínek obnovy souhlasu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-b018d81702df94b3"></a>
#### 18. ID připomínek se nesrazí s jinými notifikacemi

**ID:** `SYMBOL-b018d81702df94b3` · **Volání:** ř. 184 · **Callback:** `184–188` · **Skupina:** [`main.@group:4`](#symbol-ad754d54d85c9550) · **Původní název:** `⛔ ID se nesrazí s jinými notifikacemi`

**Příprava:** Konstanta `ReconsentNotifikace.baseNotificationId` a `NotificationIdyKtereUzExistuji.postMeal` z pomocné třídy modulu.

**Požadovaný assert contract:** ID se nerovná `postMeal` a je větší než 7000.

**Meze:** Srovnává se jen s jedním opsaným ID; další ID řady ani ostatní obsazená ID se nekontrolují. Vazba: bez CALC karty (shoda ID notifikací).

### Vlastní pomocné definice a lifecycle

<a id="symbol-745ce66c3110e699"></a>
#### `_lhuta`

**ID:** `SYMBOL-745ce66c3110e699` · **Umístění:** `18–30` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): sestaví [`LhutaObnoveni`](../mobile/souhlasy-data.md#symbol-0e012fde5b23a95e) s volitelnými `zapnuto` (výchozí `true`), `lhutaDnu` (výchozí 10), `zbyva` (výchozí `model_training: 10`) a `zastavitelne` (výchozí `model_training`) a s pevným `nikdyNezastavime` (`care_analytics`, `third_party_integrations`). Podle výskytu jména ve zdroji ho používá 16 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16).

<a id="symbol-29686b343b932fde"></a>
#### `_plan`

**ID:** `SYMBOL-29686b343b932fde` · **Umístění:** `32–37` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): [`ReconsentNotifikace.naplanuj`](../mobile/souhlasy-pripominky.md#symbol-8ad841a6a9b7a1db) s danou lhůtou, časem `ted` (výchozí `_ted`) a názvem účelu `Trénink modelu (anonymně)`; vrací seznam `PlanovanaPripominka`. Podle výskytu jména ve zdroji ho používá 14 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15).

<a id="symbol-395a2c02124fbf4a"></a>
#### `main`

**ID:** `SYMBOL-395a2c02124fbf4a` · **Umístění:** `39–190` · **Role:** registrační kořen

Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-6ccf77105fd7e184"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6ccf77105fd7e184` · **Volání:** ř. 40 · **Umístění:** `40–60` · **Role:** registrační kořen

Skupina `⛔ NEHROZIT NAPRÁZDNO` registruje 4 případy (č. 1, 2, 3, 4).

<a id="symbol-7b6372cdb0f58467"></a>
#### `main.@group:2`

**ID:** `SYMBOL-7b6372cdb0f58467` · **Volání:** ř. 62 · **Umístění:** `62–85` · **Role:** registrační kořen

Skupina `🔇 STROP — tři, a pak už nikdy` registruje 3 případy (č. 5, 6, 7).

<a id="symbol-0faf5ab60f2daa2a"></a>
#### `main.@group:3`

**ID:** `SYMBOL-0faf5ab60f2daa2a` · **Volání:** ř. 87 · **Umístění:** `87–132` · **Role:** registrační kořen

Skupina `⏱️ ČASOVÁNÍ` registruje 5 případů (č. 8, 9, 10, 11, 12).

<a id="symbol-ad754d54d85c9550"></a>
#### `main.@group:4`

**ID:** `SYMBOL-ad754d54d85c9550` · **Volání:** ř. 134 · **Umístění:** `134–189` · **Role:** registrační kořen

Skupina `📝 CO V NICH STOJÍ` registruje 6 případů (č. 13, 14, 15, 16, 17, 18).

<a id="symbol-188601efd6122a6b"></a>
#### `NotificationIdyKtereUzExistuji`

**ID:** `SYMBOL-188601efd6122a6b` · **Umístění:** `192–196` · **Role:** pomocná třída

Pomocná třída modulu (dokumentační komentář: jen pro čitelnost testu, ne produkční kód) se statickou konstantou `postMeal` = 1000. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 18).

<a id="symbol-d28f19054dcd9bb3"></a>
#### `NotificationIdyKtereUzExistuji._`

**ID:** `SYMBOL-d28f19054dcd9bb3` · **Umístění:** `194` · **Role:** člen třídy · **Vlastník:** [`NotificationIdyKtereUzExistuji`](#symbol-188601efd6122a6b)

Privátní konstantní konstruktor bez těla; třída se neinstancuje.

## Modul 3: `test_notifikace_nelze_zamenit_s_alarmem_test.dart`

**Zdroj:** `mobile/test/core/services/test_notifikace_nelze_zamenit_s_alarmem_test.dart`

Mobilní modul (pojistka ze 16. 9. 2026, hlavička ř. 1–26) hlídá, že testovací notifikace [`BackgroundCgmService.sendTestNotification`](../mobile/cgm-tep-sestaveni.md#symbol-49bccc847d1a250b) nesáhne na ostrý alarm: nemá ID shodné s pojistkou [`BackgroundMonitorWatchdog`](../mobile/monitor-watchdog.md#symbol-4b36828bc3f17172) ani s jiným obsazeným ID, nedotkne se dedup značek prahových alarmů, serverového logu, fronty [`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5) ani plánovače [`ExactAlarmScheduler`](../mobile/presne-budiky.md#symbol-02587c311e8d26a4), nepošle se kanálem hypo alarmu a do historie se zapíše jako `test_notification`. Případy č. 1, 5, 6, 7, 8, 9 to kontrolují na textu produkčního souboru `lib/core/services/background_cgm_service.dart` (relativní cesta), který se čte za běhu testu; v tomto balíku se nečetl. Skupina 4 kontroluje [`BackgroundCgmService.reportedCgmSourceConnected`](../mobile/cgm-monitoring-rizeni.md#symbol-b553f65288ca7451): chybějící značka v prefs není důkaz připojeného zdroje CGM. Hlavička vysvětluje, proč měřidlo ořezává komentáře: zdroj zakázané řetězce zmiňuje v komentářích.

### Dohledatelné test cases

<a id="symbol-0e2fe7ac1adb4c0e"></a>
#### 1. Ořez komentářů ze zdroje něco nechal

**ID:** `SYMBOL-0e2fe7ac1adb4c0e` · **Volání:** ř. 67 · **Callback:** `67–74` · **Skupina:** [`main.@group:1`](#symbol-9ebd5a13fc91d803) · **Původní název:** `⭐ ořez komentářů něco NECHAL (jinak by vše prošlo naprázdno)`

**Příprava:** `_telo()` načte produkční soubor a vynechá řádky komentářů.

**Požadovaný assert contract:** Ořezaný text obsahuje `sendTestNotification` a má víc než 10000 znaků.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Mez 10000 znaků je opsaná v testu. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-61c92d34f65b823e"></a>
#### 2. Ořez opravdu maže komentář na samostatném řádku

**ID:** `SYMBOL-61c92d34f65b823e` · **Volání:** ř. 76 · **Callback:** `76–79` · **Skupina:** [`main.@group:1`](#symbol-9ebd5a13fc91d803) · **Původní název:** `⭐ ořez opravdu MAŽE komentáře (negativní kontrola)`

**Příprava:** `_bezKomentaru` nad krátkým textem s řádkem komentáře a řádkem kódu.

**Požadovaný assert contract:** Výsledek neobsahuje text komentáře a obsahuje `kod();`.

**Meze:** Zkouší jen komentář na samostatném řádku; komentář za kódem ani blokový komentář ne (viz helper `_bezKomentaru`, FIND-D3-1510). Vazba: bez CALC karty (kontrola testového helperu).

<a id="symbol-83a339bcc1a5b1b4"></a>
#### 3. ID testovací notifikace se liší od ID pojistky sledování

**ID:** `SYMBOL-83a339bcc1a5b1b4` · **Volání:** ř. 83 · **Callback:** `83–90` · **Skupina:** [`main.@group:2`](#symbol-a39fb715092773c0) · **Původní název:** `⛔ ID 43 patří POJISTCE MRTVÉHO MUŽE — a nikomu jinému`

**Příprava:** Konstanty `BackgroundCgmService.testNotificationId` a `BackgroundMonitorWatchdog.notifId`.

**Požadovaný assert contract:** Nejsou si rovny (důvod: testovací notifikace by jinak přepsala nebo zrušila hlášku, že sledování neběží a alarmy se nevyhodnocují).

**Meze:** Hodnotu 43 uvádí jen název; test ji nekontroluje. Vazba: bez CALC karty (shoda ID notifikací).

<a id="symbol-d1ee2ff3dda3b2c2"></a>
#### 4. ID testovací notifikace není mezi obsazenými ID

**ID:** `SYMBOL-d1ee2ff3dda3b2c2` · **Volání:** ř. 92 · **Callback:** `92–100` · **Skupina:** [`main.@group:2`](#symbol-a39fb715092773c0) · **Původní název:** `⛔ ID se nekryje s žádným ostrým alarmem ani hláškou`

**Příprava:** Pevná množina 20 obsazených ID opsaná v testu (komentář ř. 93–94: hyper 1, hypo 2, ztráta signálu 3 a 41, trendy 4 až 7, dávka a ostatní, FGS 888).

**Požadovaný assert contract:** `testNotificationId` v množině není.

**Meze:** Množina je opis k datu testu; nové obsazené ID mimo ni test nezachytí. Že se stejné ID na Androidu přepisuje, je tvrzení důvodu aserce. Vazba: bez CALC karty (shoda ID notifikací).

<a id="symbol-41659a2cdbb7055e"></a>
#### 5. Tělo testovací notifikace nesahá na dedup značky alarmů

**ID:** `SYMBOL-41659a2cdbb7055e` · **Volání:** ř. 104 · **Callback:** `104–108` · **Skupina:** [`main.@group:3`](#symbol-dcb5e973c83f86a1) · **Původní název:** `⛔ nedotýká se dedup značek prahových alarmů`

**Příprava:** Tělo `sendTestNotification()` vyříznuté `_telSendTest` z ořezaného zdroje.

**Požadovaný assert contract:** Neobsahuje `bgcgm_alarm_shown_`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Tělo končí před dalším odsazeným řádkem se slovem `static` (`\n  static `); volání jiné metody, která značky mění, test nevidí. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-de7c6a6d48b47f5c"></a>
#### 6. Tělo testovací notifikace nezapisuje do serverového logu

**ID:** `SYMBOL-de7c6a6d48b47f5c` · **Volání:** ř. 110 · **Callback:** `110–114` · **Skupina:** [`main.@group:3`](#symbol-dcb5e973c83f86a1) · **Původní název:** `⛔ nezapisuje se do serverového logu notifikací`

**Příprava:** Jako případ č. 5.

**Požadovaný assert contract:** Neobsahuje `_logNotification`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Nepřímé volání přes jinou metodu test nevidí. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-40d0b51a005d4653"></a>
#### 7. Tělo testovací notifikace nesahá na frontu ani plánovač budíků

**ID:** `SYMBOL-40d0b51a005d4653` · **Volání:** ř. 116 · **Callback:** `116–121` · **Skupina:** [`main.@group:3`](#symbol-dcb5e973c83f86a1) · **Původní název:** `⛔ nesahá na frontu budíků ani na plánovač`

**Příprava:** Jako případ č. 5.

**Požadovaný assert contract:** Neobsahuje `ScheduledNotificationQueue` ani `ExactAlarmScheduler` (důvod: zásah do fronty by mohl odzbrojit nasazený budík).

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-73778645d22adad6"></a>
#### 8. Testovací notifikace se neposílá kanálem hypo alarmu

**ID:** `SYMBOL-73778645d22adad6` · **Volání:** ř. 123 · **Callback:** `123–132` · **Skupina:** [`main.@group:3`](#symbol-dcb5e973c83f86a1) · **Původní název:** `🔴🔴 ⛔ NEPOSÍLÁ se kanálem hypo alarmu`

**Příprava:** Jako případ č. 5.

**Požadovaný assert contract:** Neobsahuje `lowAlarmChannelId` ani `_alarmLowChannelId`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Důvod aserce popisuje nevratné založení kanálu `cgm_alarm_low_dnd` systémem Android; to se zde neověřuje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-9ec96694c3829fb4"></a>
#### 9. Testovací notifikace se do historie zapíše jako test, ne jako glykémie

**ID:** `SYMBOL-9ec96694c3829fb4` · **Volání:** ř. 134 · **Callback:** `134–139` · **Skupina:** [`main.@group:3`](#symbol-dcb5e973c83f86a1) · **Původní název:** `⭐ do historie se zapíše jako TEST, ⛔ ne jako glykémie`

**Příprava:** Jako případ č. 5.

**Požadovaný assert contract:** Obsahuje `type: 'test_notification'`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Kontroluje jen přítomnost řetězce v těle, ne místo jeho použití. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-efe26fde07693aea"></a>
#### 10. Doložený nález bez živého zdroje: zdroj nepřipojen

**ID:** `SYMBOL-efe26fde07693aea` · **Volání:** ř. 145 · **Callback:** `145–151` · **Skupina:** [`main.@group:4`](#symbol-49e432feed951d9a) · **Původní název:** `🔴 doložený nález (žádný živý zdroj) ⇒ false`

**Příprava:** Prefs se značkou `PrefKeys.cgmNoLiveSourceAt` = 1756600000000 (ms epochy).

**Požadovaný assert contract:** [`BackgroundCgmService.reportedCgmSourceConnected`](../mobile/cgm-monitoring-rizeni.md#symbol-b553f65288ca7451) vrátí `false`.

**Meze:** Jen tento jeden stav. Vazba: bez CALC karty (hlášení stavu zdroje CGM do dohledu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-2078918b7684f58e"></a>
#### 11. Chybějící značka není důkaz připojení: „nevím“, nikdy „připojeno“

**ID:** `SYMBOL-2078918b7684f58e` · **Volání:** ř. 153 · **Callback:** `154–165` · **Skupina:** [`main.@group:4`](#symbol-49e432feed951d9a) · **Původní název:** `⛔⛔ chybějící značka ⛔ NENÍ důkaz připojení ⇒ null, NIKDY true`

**Příprava:** Prázdné prefs z lifecycle skupiny.

**Požadovaný assert contract:** `reportedCgmSourceConnected` vrátí `null` (důvod: jinak by dohled hlásil připojený zdroj i na čerstvé instalaci).

**Meze:** Důvod aserce popisuje produkční pořadí kontrol (`_detectCgmSourceWarning`); to se zde nečetlo. Vazba: bez CALC karty (hlášení stavu zdroje CGM do dohledu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-b7ceb20f799ca17d"></a>
#### 12. Pro žádný ze zkoušených stavů prefs se nevrátí „připojeno“

**ID:** `SYMBOL-b7ceb20f799ca17d` · **Volání:** ř. 167 · **Callback:** `167–181` · **Skupina:** [`main.@group:4`](#symbol-49e432feed951d9a) · **Původní název:** `⭐ ⛔ NEVRACÍ true za ŽÁDNÉHO stavu prefs`

**Příprava:** 4 stavy prefs: prázdné, `PrefKeys.secureStorageResetAt`, `PrefKeys.cgmNoLiveSourceAt` a `bgcgm_enabled: true`; pro každý nové počáteční hodnoty a `getInstance()`.

**Požadovaný assert contract:** Pro žádný stav nevrátí `true`.

**Meze:** Název mluví o všech stavech prefs, test zkouší jen tyto (komentář: pár realistických kombinací). Vazba: bez CALC karty (hlášení stavu zdroje CGM do dohledu; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-2dc7d94fcb0b58a7"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-2dc7d94fcb0b58a7` · **Umístění:** `36–41` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): rozdělí text na řádky, vynechá řádky, které po odříznutí úvodních mezer začínají `//`, a zbytek spojí. Dokumentační komentář (ř. 36–37) říká, že zahodí komentáře `//` i `///` a že ořez může test leda nechat něco přehlédnout, nikdy obvinit nevinného. **Platí kód** (FIND-D3-1510): komentář za kódem na tomtéž řádku ani blokový komentář `/* */` se neodstraní, takže zakázaný řetězec v takovém komentáři by aserce „neobsahuje“ započítaly. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 2); dále helper [`_telo`](#symbol-1ad44813263ac3e8).

<a id="symbol-1ad44813263ac3e8"></a>
#### `_telo`

**ID:** `SYMBOL-1ad44813263ac3e8` · **Umístění:** `43–50` · **Role:** pomocná definice

Helper nejvyšší úrovně: otevře `lib/core/services/background_cgm_service.dart` (relativně k pracovní složce testu); když soubor neexistuje, zavolá `fail` s hláškou, že test měří něco jiného; jinak vrátí obsah prohnaný `_bezKomentaru`. Podle výskytu jména ve zdroji ho používá 6 z 12 případů modulu (č. 1, 5, 6, 7, 8, 9).

<a id="symbol-7cbabfc66db1f07e"></a>
#### `_telSendTest`

**ID:** `SYMBOL-7cbabfc66db1f07e` · **Umístění:** `52–63` · **Role:** pomocná definice

Helper nejvyšší úrovně (dokumentační komentář: vyřízne tělo `sendTestNotification()`). Najde `static Future<void> sendTestNotification()`; když chybí, zavolá `fail` (přejmenovaná nebo zmizelá metoda chce ruční kontrolu). Vrátí text od pozice o 10 znaků za začátkem hlavičky po první další odsazený řádek se slovem `static` (hledá `\n  static `; dokumentační komentář: začátek další metody), nebo do konce textu. Podle výskytu jména ve zdroji ho používá 5 z 12 případů modulu (č. 5, 6, 7, 8, 9).

<a id="symbol-a7fd02b1461782f7"></a>
#### `main`

**ID:** `SYMBOL-a7fd02b1461782f7` · **Umístění:** `65–183` · **Role:** registrační kořen

Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-9ebd5a13fc91d803"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9ebd5a13fc91d803` · **Volání:** ř. 66 · **Umístění:** `66–80` · **Role:** registrační kořen

Skupina `🪤 pojistka pod tímhle testem` registruje 2 případy (č. 1, 2).

<a id="symbol-a39fb715092773c0"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a39fb715092773c0` · **Volání:** ř. 82 · **Umístění:** `82–101` · **Role:** registrační kořen

Skupina `🔴 ID testovací notifikace se ⛔ nesmí krýt s ostrým alarmem` registruje 2 případy (č. 3, 4).

<a id="symbol-dcb5e973c83f86a1"></a>
#### `main.@group:3`

**ID:** `SYMBOL-dcb5e973c83f86a1` · **Volání:** ř. 103 · **Umístění:** `103–140` · **Role:** registrační kořen

Skupina `🔴 test ⛔ NESAHÁ na vyhodnocování alarmů` registruje 5 případů (č. 5, 6, 7, 8, 9).

<a id="symbol-49e432feed951d9a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-49e432feed951d9a` · **Volání:** ř. 142 · **Umístění:** `142–182` · **Role:** registrační kořen

Skupina `📡 CGM zdroj: „nevíme" ⛔ NENÍ „připojeno"` registruje 3 případy (č. 10, 11, 12).

<a id="symbol-18debabbca784bcc"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-18debabbca784bcc` · **Volání:** ř. 143 · **Umístění:** `143` · **Role:** registrační kořen

Lifecycle skupiny (šipková funkce) před každým jejím případem: prázdné počáteční hodnoty `SharedPreferences`.

## Modul 4: `trendovy_alarm_se_neztrati_test.dart`

**Zdroj:** `mobile/test/core/services/trendovy_alarm_se_neztrati_test.dart`

Mobilní modul (sjednocení výpočtu 22. 9. 2026, hlavička ř. 1–26) hlídá, že trendový alarm (notifikace id 4 až 7) se neztratí, když predikční výpočet [`trendRateMmolPerMin`](../mobile/cgm-rychlost.md#symbol-2d86eb50d4595340) řekne „nevím“ (`null`). Testuje [`trendRateForAlarm`](../mobile/cgm-rychlost.md#symbol-ea995ef2b0fe03d7): podle hlavičky jde o `trendRateMmolPerMin` s pojistkou na starý dvoubodový výpočet, takže množina alarmů je nadmnožinou dřívější. Hlavička cituje simulaci na skutečných datech (`scripts/diagnostika/simulace_trendovych_alarmu.py`, 118 280 bodů za 106 dní); její čísla jsou tvrzení autora testu, ne výsledek této reference. Rychlost je v mmol/l za minutu, řady tvoří helper `_rada` od nejnovějšího bodu, srovnávací kopie starého výpočtu `_staryVypocetProSrovnani` je jen v testu. Práh rychlého poklesu 0,2 mmol/l za minutu (`PrefKeys.defaultRapidFallThreshold`) uvádí komentář; test porovnává rychlost s literálem `-0.2`. Prahy ani simulaci stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-14a6bf8e690fe82d"></a>
#### 1. Helper řady vrací časy od nejnovějšího

**ID:** `SYMBOL-14a6bf8e690fe82d` · **Volání:** ř. 49 · **Callback:** `49–53` · **Skupina:** [`main.@group:1`](#symbol-6a6d0b3b9485180d) · **Původní název:** `⭐ pomocník opravdu vyrábí řadu NEJNOVĚJŠÍ → NEJSTARŠÍ`

**Příprava:** `_rada` s roztečí 60 s a hodnotami 5, 6, 7.

**Požadovaný assert contract:** `t[0]` je po `t[1]` a `t[1]` po `t[2]`.

**Meze:** Pořadí hodnot `v` se nekontroluje; helper je vrací beze změny. Vazba: bez CALC karty (kontrola testového helperu).

<a id="symbol-6e4d85f0da636d31"></a>
#### 2. Serverová cesta se 3 body: predikční výpočet mlčí, alarm rychlost dostane

**ID:** `SYMBOL-6e4d85f0da636d31` · **Volání:** ř. 58 · **Callback:** `60–88` · **Skupina:** [`main.@group:2`](#symbol-6f8a00f1185a05a7) · **Původní název:** `⭐⭐ serverová cesta (limit=3, hustý zdroj): nová metoda mlčí, ALARM PŘESTO DOSTANE RYCHLOST`

**Příprava:** `_rada` se 3 body po 60 s, hodnoty od nejnovějšího 5,0, 5,3, 5,6 mmol/l (komentář: pokles 0,3 mmol/l za minutu; komentář ř. 61: tak vrací body `pullFromServer` u Libre).

**Požadovaný assert contract:** [`trendRateMmolPerMin`](../mobile/cgm-rychlost.md#symbol-2d86eb50d4595340) vrátí `null` (komentář: potřebuje 2 × 3 = 6 bodů); [`trendRateForAlarm`](../mobile/cgm-rychlost.md#symbol-ea995ef2b0fe03d7) vrátí hodnotu, ne `null`, blízkou −0,3 (tolerance `1e-9`), a ta je menší než −0,2.

**Meze:** Literál −0,2 v aserci odpovídá podle komentáře výchozímu prahu rychlého poklesu; skutečný práh z nastavení se nepoužije a alarm se nespouští. Čísla „726 → 7 alarmů“ v důvodu aserce jsou z hlavičkové simulace. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md), [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md).

<a id="symbol-1fa5c41289ff1c45"></a>
#### 3. Šum s roztečí 10 s zůstává tichý i s pojistkou

**ID:** `SYMBOL-1fa5c41289ff1c45` · **Volání:** ř. 90 · **Callback:** `91–105` · **Skupina:** [`main.@group:2`](#symbol-6f8a00f1185a05a7) · **Původní název:** `⭐ vada senzoru (rozteč pod 30 s) zůstává TICHÁ — ⛔ pojistka ji ⛔ nekřísí`

**Příprava:** `_rada` s roztečí 10 s a 8 střídavými hodnotami mezi 5,0 a 6,6 mmol/l.

**Požadovaný assert contract:** `trendRateMmolPerMin` i `trendRateForAlarm` vrátí `null` (důvod: pojistka je proti ztrátě alarmu, ne proti správnému tichu).

**Meze:** Název uvádí rozteč pod 30 s, test zkouší jen 10 s. Komentář cituje 3,13 % rozestupů Libre pod 10 s; to je tvrzení autora testu. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md).

<a id="symbol-28950bb6182a3271"></a>
#### 4. Nadmnožina: kde starý výpočet dá číslo, dá ho i sjednocená cesta

**ID:** `SYMBOL-28950bb6182a3271` · **Volání:** ř. 107 · **Callback:** `109–130` · **Skupina:** [`main.@group:2`](#symbol-6f8a00f1185a05a7) · **Původní název:** `⭐⭐ NADMNOŽINA: kdykoli by dnešní výpočet dal číslo, dá ho i sjednocená cesta`

**Příprava:** Mřížka 7 roztečí (30 až 600 s) × 7 počtů bodů (2 až 12); hodnoty od nejnovějšího `5.0 + i * 0.3`. Pro každou kombinaci se spočte `_staryVypocetProSrovnani`; kombinace, kde vrátí `null`, se přeskočí.

**Požadovaný assert contract:** U zbylých kombinací vrátí `trendRateForAlarm` hodnotu, ne `null`.

**Meze:** Hodnoty rovnoměrně klesají; šum, nerovnoměrné rozteče ani shodu čísel test nezkouší. Komentář „žádná kombinace vstupů nesmí alarm ubrat“ dokládá jen tato mřížka; kolik kombinací se přeskočí, test nehlásí. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md).

<a id="symbol-5fcb15e7a39159c9"></a>
#### 5. Když predikční výpočet ví, alarmová cesta vrací totéž číslo

**ID:** `SYMBOL-5fcb15e7a39159c9` · **Volání:** ř. 134 · **Callback:** `134–152` · **Skupina:** [`main.@group:3`](#symbol-80c4274d7eaed091) · **Původní název:** `⭐⭐ když nová metoda ví, vrací se JEJÍ číslo — ⛔ beze změny`

**Příprava:** `_rada` s 8 body po 60 s, hodnoty od nejnovějšího 5,0 až 5,7 mmol/l po 0,1 (komentář: dost dat na „3 proti 3“).

**Požadovaný assert contract:** `trendRateMmolPerMin` vrátí číslo; `trendRateForAlarm` se mu rovná (`equals`); číslo je blízko −0,1 (tolerance `1e-9`).

**Meze:** Komentář (ř. 148–150) upozorňuje, že na rovnoměrných datech se průměrování a dvoubodový výpočet shodnou; rozdíl by ukázal jen šum. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md).

<a id="symbol-c0e4c69a0d81ca98"></a>
#### 6. Průměrování brání falešnému rychlému poklesu z jednoho ustřeleného bodu

**ID:** `SYMBOL-c0e4c69a0d81ca98` · **Volání:** ř. 154 · **Callback:** `156–192` · **Skupina:** [`main.@group:3`](#symbol-80c4274d7eaed091) · **Původní název:** `🔴🔴 PRŮMĚROVÁNÍ JE TO, CO BRÁNÍ FALEŠNÉMU „⏬ rychlý pokles" z JEDNOHO ustřeleného bodu`

**Příprava:** `_rada` s 8 body po 60 s: rovnoměrný pád 0,1 za minutu, nejnovější bod 4,5 ustřelený o 1,5 mmol/l, starší body 6,1 až 6,7 (komentář: doložený šum Libre z 16. 9.).

**Požadovaný assert contract:** `trendRateForAlarm` vrátí hodnotu blízkou −0,2 (tolerance 0,0001) a výraz `trend < -0.2` je `false` (důvod: šumový bod nesmí vzbudit hláškou rychlého poklesu).

**Meze:** Komentář (ř. 158–163) uvádí, že test vznikl z mutace `kTrendGroupSize` ze 3 na 1 a že skupina 1 by dala −0,4; tu variantu test nespouští. Srovnání je ostré, takže hodnota přesně na prahu alarm nespustí; práh se zde nehodnotí. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md).

<a id="symbol-e2c9f10d8aab7e14"></a>
#### 7. Řídký zdroj (Dexcom, 300 s): nový i starý výpočet se shodují

**ID:** `SYMBOL-e2c9f10d8aab7e14` · **Volání:** ř. 194 · **Callback:** `194–204` · **Skupina:** [`main.@group:3`](#symbol-80c4274d7eaed091) · **Původní název:** `⭐ ŘÍDKÝ zdroj (Dexcom, 300 s): ⛔ nemění se nic`

**Příprava:** `_rada` se 3 body po 300 s, hodnoty od nejnovějšího 5,0, 5,5, 6,0.

**Požadovaný assert contract:** `trendRateForAlarm` je blízko −0,1 (tolerance `1e-9`) a rovná se `_staryVypocetProSrovnani`.

**Meze:** Komentář cituje simulaci na `dexcom_share` (rozdíl do ±4 %); test zkouší jen tuto řadu. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md).

<a id="symbol-17bf3b05100cb392"></a>
#### 8. Pojistka vědomě drží ořez rozteče 90 s na 1 minutu

**ID:** `SYMBOL-17bf3b05100cb392` · **Volání:** ř. 206 · **Callback:** `208–221` · **Skupina:** [`main.@group:3`](#symbol-80c4274d7eaed091) · **Původní název:** `🪤 pojistka drží I TU CHYBU, kterou dnešek má — ⛔ vědomě (rozteč 90 s se dělí 60 s)`

**Příprava:** `_rada` se 3 body po 90 s, hodnoty od nejnovějšího 5,0, 5,3, 5,6.

**Požadovaný assert contract:** `trendRateMmolPerMin` vrátí `null` (komentář: 3 body méně než 6) a `trendRateForAlarm` vrátí hodnotu blízkou −0,3 (tolerance `1e-9`), tedy dělení 1 minutou.

**Meze:** Komentář (ř. 209–212): `Duration.inMinutes` ořezává 90 s na 1 minutu a pojistka to schválně neopravuje; přesné dělení by dalo −0,2. Test tím fixuje dřívější chování, ne správnost rychlosti. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-b475643a2b6776e6"></a>
#### `_rada`

**ID:** `SYMBOL-b475643a2b6776e6` · **Umístění:** `31–45` · **Role:** pomocná definice

Helper nejvyšší úrovně. Dokumentační komentář: řada bodů od nejnovějšího po nejstarší, tak jak ji dostává [`trendRateForAlarm`](../mobile/cgm-rychlost.md#symbol-ea995ef2b0fe03d7) z `_bgSyncCGM`. Vrací záznam `({List<DateTime> t, List<double> v})`: časy od pevného 22. 9. 2026 12:00 UTC zpět po `gapSeconds` sekundách a hodnoty `hodnotyOdNejnovejsi` beze změny. Podle výskytu jména ve zdroji ho používá všech 8 případů modulu.

<a id="symbol-77a73e039d55c8ca"></a>
#### `main`

**ID:** `SYMBOL-77a73e039d55c8ca` · **Umístění:** `47–223` · **Role:** registrační kořen

Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-6a6d0b3b9485180d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6a6d0b3b9485180d` · **Volání:** ř. 48 · **Umístění:** `48–54` · **Role:** registrační kořen

Skupina `🪤 pojistka pod ostatními testy` registruje 1 případ (č. 1).

<a id="symbol-6f8a00f1185a05a7"></a>
#### `main.@group:2`

**ID:** `SYMBOL-6f8a00f1185a05a7` · **Volání:** ř. 56 · **Umístění:** `57–131` · **Role:** registrační kořen

Skupina `🔴 FAIL-SAFE — alarm ⛔ nesmí zmizet, když nová metoda řekne „nevím"` registruje 3 případy (č. 2, 3, 4).

<a id="symbol-80c4274d7eaed091"></a>
#### `main.@group:3`

**ID:** `SYMBOL-80c4274d7eaed091` · **Volání:** ř. 133 · **Umístění:** `133–222` · **Role:** registrační kořen

Skupina `⭐ sjednocení — ⛔ žádný druhý výpočet, který by se rozešel` registruje 4 případy (č. 5, 6, 7, 8).

<a id="symbol-df4450a905e75cc3"></a>
#### `_staryVypocetProSrovnani`

**ID:** `SYMBOL-df4450a905e75cc3` · **Umístění:** `225–236` · **Role:** pomocná definice

Helper nejvyšší úrovně. Dokumentační komentář: dvoubodový výpočet tak, jak vypadal do 22. 9. 2026, jen jako měřítko pro testy (produkční kód ho má jen uvnitř `trendRateForAlarm`). Kód: pro méně než 2 body vrátí `null`; `dtMin` = celé minuty mezi prvním a druhým časem (`inMinutes`, ořez); při `dtMin` nejvýše 0 nebo aspoň 30 vrátí `null`; jinak `(values[0] - values[1]) / dtMin`. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 4, 7).

## Modul 5: `u14_e1_notifikace_vykaji_2026_10_18_test.dart`

**Zdroj:** `mobile/test/core/services/u14_e1_notifikace_vykaji_2026_10_18_test.dart`

Mobilní modul (U14 / E1 A, B9; rozhodnutí majitele 18. 10. 2026) hlídá, že notifikace vykají, bez změny významu a bez nové rady. Modulové konstanty `_soubory` (soubory `lib/`, ze kterých odcházejí notifikace) a `_tykani` (tykavé obraty z U11 B9) nemají vlastní identitu; případ č. 1 čte ty soubory za běhu testu jako text. Ostatní případy volají [`HypoPredictionAlert.build`](../mobile/predikce-hypo-renderer.md#symbol-302290a80171b862), [`BackgroundCgmService.preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212) a [`pizzaNotifikace`](../mobile/pizza-pripominky.md#symbol-1884c23a39437808) a hledají vykající věty. Podle hlavičky by modul před U14 selhal; to se zde neověřuje.

### Dohledatelné test cases

<a id="symbol-fa8be614c77b60d4"></a>
#### 1. V kódu notifikací nezůstal žádný tykavý obrat

**ID:** `SYMBOL-fa8be614c77b60d4` · **Volání:** ř. 77 · **Callback:** `77–84` · **Původní název:** `⛔ žádný tykavý obrat z B9 v kódu notifikací (mimo komentáře)`

**Příprava:** Pro každý z 8 souborů `_soubory` načte text, ořízne ho `_bezKomentaru` a hledá každý z 35 obratů `_tykani` (některé jsou zapsané s Dart escape sekvencí, například `kdy\u017E jsi v`).

**Požadovaný assert contract:** Žádný soubor žádný obrat neobsahuje.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Hledá přesné podřetězce; jiné tvary tykání nezachytí. Název „mimo komentáře“ platí jen pro komentáře na samostatném řádku; komentář za kódem ořez nechá. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-7c7b188ae6d6995b"></a>
#### 2. Predikce hypo vyká ve variantě z vysoké hodnoty i při prudkém poklesu

**ID:** `SYMBOL-7c7b188ae6d6995b` · **Volání:** ř. 86 · **Callback:** `87–105` · **Původní název:** `predikce hypo: „Sledujte vývoj … změřte" / „Změřte se a řiďte se"`

**Příprava:** [`HypoPredictionAlert.build`](../mobile/predikce-hypo-renderer.md#symbol-302290a80171b862) s hodnotou 10 mmol/l, rychlostí −0,33 mmol/l za minutu, IOB 2, prahem hypo 3,9 a mezí rady k sacharidům 6,5; podruhé s hodnotou 6, rychlostí −0,15, bez IOB a se stejnými prahy.

**Požadovaný assert contract:** Text prvního výsledku obsahuje „Sledujte vývoj a v případě potřeby se změřte.“, text druhého „Změřte se a řiďte se svým plánem pro hypoglykémii.“. Operátor `!` předpokládá, že výsledek není `null`.

**Meze:** Prahy 3,9 a 6,5 jsou vstupy testu a stránka je nehodnotí. Titulek a ostatní pole výsledku se nekontrolují. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-bdf230f082545b8d"></a>
#### 3. Informace o záložním senzoru vyká

**ID:** `SYMBOL-bdf230f082545b8d` · **Volání:** ř. 107 · **Callback:** `107–115` · **Původní název:** `záložní senzor: „aplikace vašeho senzoru, nechte je zapnuté"`

**Příprava:** [`BackgroundCgmService.preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212) s preferovaným zdrojem `Dexcom` a aktivním `Libre`.

**Požadovaný assert contract:** Text obsahuje „hlavní alarmy zajišťuje aplikace vašeho senzoru, nechte je zapnuté.“.

**Meze:** Titulek se nekontroluje. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-72275964a866bf8e"></a>
#### 4. Pizza notifikace vyká česky i slovensky

**ID:** `SYMBOL-72275964a866bf8e` · **Volání:** ř. 117 · **Callback:** `117–137` · **Původní název:** `pizza: cs i sk vykají, význam beze změny`

**Příprava:** [`pizzaNotifikace`](../mobile/pizza-pripominky.md#symbol-1884c23a39437808) česky: `ted` 18. 10. 2026 18:10, obvyklá dávka 17, CGM 4,2 z 18:07, osobní maximum 12 s příznakem překročení, průměrná denní dávka 40 s příznakem překročení 40 %; slovensky bez čísla dávky (`obvyklaDavka: null`, `jazyk: sk`).

**Požadovaný assert contract:** Český text obsahuje „Dávku řídíte vy — zvažte odložit o 15–30 min“, „Vyšší než vaše dosavadní druhá dávka“ a „40 % vaší průměrné denní dávky“; slovenský „Rozhodnite podľa glykémie.“.

**Meze:** Výpočet dávky se nekontroluje; čísla jsou vstupy. Které podmínky vedou ke kterým větám, uvádí přijatá technická karta. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-6d47613aaa64f4c1"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-6d47613aaa64f4c1` · **Umístění:** `70–74` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): převede CRLF na LF, vynechá řádky, které po `trimLeft()` začínají `//`, a zbytek spojí. Komentář za kódem ani blokový komentář neodstraní. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 1).

<a id="symbol-3380c3713200dc7a"></a>
#### `main`

**ID:** `SYMBOL-3380c3713200dc7a` · **Umístění:** `76–138` · **Role:** registrační kořen

Lokální `void main()` registruje 4 případy na nejvyšší úrovni; volajícím je testovací framework.

## Modul 6: `u14_e2_texty_alarmu_2026_10_18_test.dart`

**Zdroj:** `mobile/test/core/services/u14_e2_texty_alarmu_2026_10_18_test.dart`

Mobilní modul (U14 / E2 A, B13 a E1 A, B9; rozhodnutí majitele 18. 10. 2026) testuje texty alarmů [`TextyAlarmu`](../mobile/texty-alarmu.md#symbol-02105b5f49a43a66) ([`TextyAlarmu.stoupa`](../mobile/texty-alarmu.md#symbol-15dd6b82c013f4c7), [`TextyAlarmu.klesa`](../mobile/texty-alarmu.md#symbol-87b3c13d112f338b), [`TextyAlarmu.prahovy`](../mobile/texty-alarmu.md#symbol-a9e4565d6a745a31), [`TextyAlarmu.rychlyVzestup`](../mobile/texty-alarmu.md#symbol-0c62a79d5a4159a5), [`TextyAlarmu.rychlyPokles`](../mobile/texty-alarmu.md#symbol-cdc19e3a762adacf), [`TextyAlarmu.zachrannaVyzva`](../mobile/texty-alarmu.md#symbol-fda9d0dc4be1ce7d)) a české názvy kanálů [`NazvyKanalu`](../mobile/texty-alarmu.md#symbol-1ad6e016310fc2dd) ([`NazvyKanalu.nazev`](../mobile/texty-alarmu.md#symbol-951b46f41ec04cb4)). Hlavička uvádí, že se mění jen texty, kdy a jak alarm zazvoní zůstává beze změny; to hlídají případy, které za běhu testu čtou jako text `lib/core/services/background_cgm_service.dart` (helper `_src`), a případ č. 11, který prochází všechny soubory `.dart` v `lib/` mimo `l10n`. Produkční zdroje se v tomto balíku nečetly. Podmínky a prahy alarmů, které případy hledají jako text, stránka cituje, ale nehodnotí.

### Dohledatelné test cases

<a id="symbol-3394830f5c2a6db1"></a>
#### 1. Text stoupající glykémie: práh a hodnota s čárkou

**ID:** `SYMBOL-3394830f5c2a6db1` · **Volání:** ř. 25 · **Callback:** `25–29` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `stoupá: „📈 Glykémie nad 6,5 a stoupá" + „7,8 mmol/L"`

**Příprava:** [`TextyAlarmu.stoupa`](../mobile/texty-alarmu.md#symbol-15dd6b82c013f4c7) s hodnotou 7,8 a prahem 6,5.

**Požadovaný assert contract:** Titulek je přesně „📈 Glykémie nad 6,5 a stoupá“ a text „7,8 mmol/L“.

**Meze:** Kdy se alarm spustí, test nezkouší; jen text. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-87a160d7a17f0962"></a>
#### 2. Text klesající glykémie: práh a hodnota s čárkou

**ID:** `SYMBOL-87a160d7a17f0962` · **Volání:** ř. 31 · **Callback:** `31–35` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `klesá: „📉 Glykémie pod 4,5 a klesá" + „4,2 mmol/L"`

**Příprava:** [`TextyAlarmu.klesa`](../mobile/texty-alarmu.md#symbol-87b3c13d112f338b) s hodnotou 4,2 a prahem 4,5.

**Požadovaný assert contract:** Titulek je přesně „📉 Glykémie pod 4,5 a klesá“ a text „4,2 mmol/L“.

**Meze:** Jen text. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-9658583b21e0b6a5"></a>
#### 3. Prahový alarm píše „(práh X)“ místo starých formulací

**ID:** `SYMBOL-9658583b21e0b6a5` · **Volání:** ř. 37 · **Callback:** `38–50` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `prahový alarm: „(práh X)" místo „(pod práh X)" / „(překročen práh X)"`

**Příprava:** [`TextyAlarmu.prahovy`](../mobile/texty-alarmu.md#symbol-a9e4565d6a745a31) pro nízkou glykémii s hodnotou 4,0 a prahem 4,0 a pro vysokou s hodnotou 13,26 a prahem 10,0.

**Požadovaný assert contract:** Nízká: titulek „⬇️ Nízká glykémie“, text „Aktuální hodnota: 4,0 mmol/L (práh 4,0)“. Vysoká: titulek „⬆️ Vysoká glykémie“, text „Aktuální hodnota: 13,3 mmol/L (práh 10,0)“. Žádný z textů neobsahuje „pod práh“ ani „překročen“.

**Meze:** Zaokrouhlení dokládá jen hodnota 13,26 na 13,3. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-5dba080dde6d723d"></a>
#### 4. Rychlý vzestup a pokles: titulky beze změny, čísla s čárkou

**ID:** `SYMBOL-5dba080dde6d723d` · **Volání:** ř. 52 · **Callback:** `52–59` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `rychlý vzestup / pokles: titulky beze změny, jen čárka`

**Příprava:** [`TextyAlarmu.rychlyVzestup`](../mobile/texty-alarmu.md#symbol-0c62a79d5a4159a5) s hodnotou 9,1 a trendem 0,234; [`TextyAlarmu.rychlyPokles`](../mobile/texty-alarmu.md#symbol-cdc19e3a762adacf) s hodnotou 5,0 a trendem −0,18.

**Požadovaný assert contract:** Titulky „⏫ Rychlý vzestup glykémie“ a „⏬ Rychlý pokles glykémie“; texty „9,1 mmol/L (+0,23/min)“ a „5,0 mmol/L (-0,18/min)“.

**Meze:** Trend 0,234 se v textu zkrátí na 0,23; jednotka trendu je v textu jen `/min`. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-e0cecdc36f390111"></a>
#### 5. Výzva k léčbě vyká a číslo má čárku

**ID:** `SYMBOL-e0cecdc36f390111` · **Volání:** ř. 61 · **Callback:** `61–65` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `E1: výzva k léčbě vyká, číslo s čárkou`

**Příprava:** [`TextyAlarmu.zachrannaVyzva`](../mobile/texty-alarmu.md#symbol-fda9d0dc4be1ce7d) s hodnotou 3,4.

**Požadovaný assert contract:** Titulek „🔴 Glykémie 3,4 mmol/L“, text „Léčíte hypoglykémii? Klikněte a zaznamenejte léčbu 🩹“.

**Meze:** Jen text. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-36577018deaa8bf9"></a>
#### 6. Žádný text alarmu nemá desetinnou tečku

**ID:** `SYMBOL-36577018deaa8bf9` · **Volání:** ř. 67 · **Callback:** `67–81` · **Skupina:** [`main.@group:1`](#symbol-e6de838022da49a7) · **Původní název:** `žádný text alarmu nemá desetinnou TEČKU`

**Příprava:** 7 textů z funkcí výše (prahové s hodnotami 3,2 a 12,1).

**Požadovaný assert contract:** Spojený titulek a text žádného z nich neodpovídá regulárnímu výrazu `\d\.\d`.

**Meze:** Kontroluje jen tyto vstupy. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-c3cdcc79d4f1ca8a"></a>
#### 7. České názvy kanálů podle ID

**ID:** `SYMBOL-c3cdcc79d4f1ca8a` · **Volání:** ř. 85 · **Callback:** `85–92` · **Skupina:** [`main.@group:2`](#symbol-fcae0454e98e224c) · **Původní název:** `názvy podle ID`

**Příprava:** [`NazvyKanalu.nazev`](../mobile/texty-alarmu.md#symbol-951b46f41ec04cb4) pro `cgm_alarm_high`, `cgm_alarm_low`, `cgm_signal_lost`, `cgm_foreground` a `cgm_alarm_low_dnd`.

**Požadovaný assert contract:** Názvy „Vysoká glykémie — alarm“, „Nízká glykémie — alarm“, „Ztráta signálu“ a „Monitorování glykémie“; pro `cgm_alarm_low_dnd` vrátí samo ID (komentář: neznámé ID jako dřív).

**Meze:** Že `cgm_alarm_low_dnd` je pro funkci neznámé, je předpoklad testu. Vazba: bez CALC karty (text alarmu nebo název kanálu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-bbe0054b95e1f1ce"></a>
#### 8. ID kanálů ve zdroji beze změny

**ID:** `SYMBOL-bbe0054b95e1f1ce` · **Volání:** ř. 94 · **Callback:** `94–113` · **Skupina:** [`main.@group:2`](#symbol-fcae0454e98e224c) · **Původní název:** `⛔ ID kanálů ve zdroji beze změny`

**Příprava:** `_src()`; 5 řetězců deklarací ID kanálů a 4 anglických názvů v apostrofech.

**Požadovaný assert contract:** Zdroj obsahuje každou deklaraci (`_foregroundChannelId`, `_alarmHighChannelId`, `_alarmLowChannelId`, `_signalLostChannelId` a `_rescuePromptChannelId` s danými ID) a neobsahuje žádný z anglických názvů (`High Glucose Alarm`, `Low Glucose Alarm`, `Signal Lost`, `CGM Monitoring`).

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-bcfcc1df07eefb6d"></a>
#### 9. Důležitost kanálů v definicích beze změny

**ID:** `SYMBOL-bcfcc1df07eefb6d` · **Volání:** ř. 115 · **Callback:** `115–131` · **Skupina:** [`main.@group:2`](#symbol-fcae0454e98e224c) · **Původní název:** `⛔ důležitost kanálů v definicích beze změny`

**Příprava:** `_src()`; lokální funkce `blok` vyřízne text od názvu kanálu po nejbližší `),`.

**Požadovaný assert contract:** Blok `NazvyKanalu.monitorovaniNazev,` obsahuje `importance: Importance.low`, blok `vysokaNazev,` `Importance.high`, blok `nizkaNazev,` `Importance.max` a blok `ztrataSignaluNazev,` `Importance.defaultImportance`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Blok končí prvním `),`; dřívější vnořená závorka by blok zkrátila. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-fc805bd28cd25fe2"></a>
#### 10. Důležitost při zobrazení se odvozuje z ID jako dřív

**ID:** `SYMBOL-fc805bd28cd25fe2` · **Volání:** ř. 133 · **Callback:** `133–145` · **Skupina:** [`main.@group:2`](#symbol-fcae0454e98e224c) · **Původní název:** `⛔ důležitost při zobrazení (show) se odvozuje z ID jako dřív`

**Příprava:** `_src()`.

**Požadovaný assert contract:** Zdroj obsahuje přesný víceřádkový výraz: `importance` je `Importance.max` pro nízký alarm (`isLowAlarm`), `Importance.high` pro `_alarmHighChannelId`, jinak `Importance.defaultImportance`; a řádek `channelId,` následovaný komentářem `// ⭐ U14 / E2: český NÁZEV`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Shoda je včetně odsazení; přeformátování zdroje by aserci porušilo bez změny chování. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-67bc98680f825267"></a>
#### 11. Množina ID kanálů v celém `lib/` odpovídá stavu commitu 262e54c4

**ID:** `SYMBOL-67bc98680f825267` · **Volání:** ř. 148 · **Callback:** `149–182` · **Původní název:** `⛔ seznam ID kanálů v CELÉM lib/ = stav commitu 262e54c4 (auditor U14)`

**Příprava:** Projde všechny soubory `.dart` pod `lib/` kromě cest obsahujících `/l10n/` a na každý použije 4 regulární výrazy (přiřazení `channelId`, `AndroidNotificationChannel(`, `id:` s předponou `post_meal_` a `AndroidNotificationDetails(`); sbírá první skupinu.

**Požadovaný assert contract:** Nalezená množina se rovná pevné množině 29 ID (komentář: vytaženo stejnými vzory z `git show 262e54c4:mobile/lib/**`; `alarm_low_channel_id` je klíč prefs a vzor ho chytí také).

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Nový kanál aserci poruší; ID zapsané jiným tvarem vzory nenajdou. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-9c528a5d58bb7e4e"></a>
#### 12. Podmínky alarmů a ID notifikací ve zdroji beze změny

**ID:** `SYMBOL-9c528a5d58bb7e4e` · **Volání:** ř. 185 · **Callback:** `185–212` · **Skupina:** [`main.@group:3`](#symbol-2bb3b950a709687b) · **Původní název:** `trend, rychlé změny a prahy: podmínky a ID notifikací`

**Příprava:** `_src()`; 12 řetězců podmínek a konstant a 6 zápisů `id:`.

**Požadovaný assert contract:** Zdroj obsahuje každý řetězec: podmínky rychlého vzestupu a poklesu, trendového vzestupu nad `risingThreshold` a poklesu pod `fallingThreshold`, překročení `highThreshold` a `lowThreshold` oproti předchozí hodnotě, okno `_crossSourceAlarmWindow` 90 s, `_trendAlarmCooldown` 30 min, `id: isLow ? 2 : 1,`, `asAlarmCategory: isLow,`, volbu kanálu `AlarmDndService.lowAlarmChannelId(prefs)` nebo `_alarmHighChannelId` a `if (value < 3.9) {`; dále `id: 4,`, `id: 5,`, `id: 6,`, `id: 7,`, `id: 21,` a `id: 3,`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Kde v souboru řetězec leží a zda je dosažitelný, test nekontroluje. Prahy, okno ani cooldown stránka nehodnotí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-c2d88ff581bb2a49"></a>
#### 13. Staré texty alarmů ve zdroji už nejsou

**ID:** `SYMBOL-c2d88ff581bb2a49` · **Volání:** ř. 214 · **Callback:** `214–220` · **Skupina:** [`main.@group:3`](#symbol-2bb3b950a709687b) · **Původní název:** `staré texty alarmů ve zdroji už nejsou`

**Příprava:** `_src()`.

**Požadovaný assert contract:** Zdroj neobsahuje `'(pod práh'`, `'(překročen práh'`, `'(nad ${risingThreshold` ani `'(pod ${fallingThreshold`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

### Vlastní pomocné definice a lifecycle

<a id="symbol-c96a55f8fb763b06"></a>
#### `_src`

**ID:** `SYMBOL-c96a55f8fb763b06` · **Umístění:** `21` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): přečte soubor z modulové konstanty `_zdroj` (`lib/core/services/background_cgm_service.dart`, bez vlastní identity) a převede CRLF na LF. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 8, 9, 10, 12, 13).

<a id="symbol-f0297ff858e0026f"></a>
#### `main`

**ID:** `SYMBOL-f0297ff858e0026f` · **Umístění:** `23–222` · **Role:** registrační kořen

Lokální `void main()` registruje 3 skupiny a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-e6de838022da49a7"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e6de838022da49a7` · **Volání:** ř. 24 · **Umístění:** `24–82` · **Role:** registrační kořen

Skupina `⭐ E2 — texty (jen to, co uživatel čte)` registruje 6 případů (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-fcae0454e98e224c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-fcae0454e98e224c` · **Volání:** ř. 84 · **Umístění:** `84–146` · **Role:** registrační kořen

Skupina `⭐ E2 — české NÁZVY kanálů, ⛔ ID beze změny` registruje 4 případy (č. 7, 8, 9, 10).

<a id="symbol-e788d3cf0992fc74"></a>
#### `main.@group:2.@test:3.blok`

**ID:** `SYMBOL-e788d3cf0992fc74` · **Umístění:** `117–121` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2.@test:3`](#symbol-bcfcc1df07eefb6d)

Lokální funkce případu č. 9: najde první výskyt názvu v textu zdroje, sama ověří, že index je větší než −1, a vrátí text od něj po první další `),`. Případ ji volá na ř. 123–129.

<a id="symbol-2bb3b950a709687b"></a>
#### `main.@group:3`

**ID:** `SYMBOL-2bb3b950a709687b` · **Volání:** ř. 184 · **Umístění:** `184–221` · **Role:** registrační kořen

Skupina `⛔ E2 — podmínky alarmů beze změny (zdroj)` registruje 2 případy (č. 12, 13).

## Modul 7: `v4_opravy_notifikace_ucet_2026_09_26_test.dart`

**Zdroj:** `mobile/test/core/services/v4_opravy_notifikace_ucet_2026_09_26_test.dart`

Mobilní modul (revize V4, 26. 9. 2026) hlídá opravy notifikací a přepnutí účtu: stisk starého tlačítka z dřívější verze aplikace (nález 1 a 7) vede přes [`handleNotificationTap`](../mobile/oznameni-po-jidle.md#symbol-8c3f75cbf0557847) k informaci místo ticha, staré „Odložit“ z příznaku bez času se o den později nepřevede na připomínku (nález 6), „Upravit zbývající“ beze změny nevynuluje dluh odečtu v [`PenCartridgeEditState`](../mobile/inzulinova-pera-stranka.md#symbol-b20097300cf444b8) (nález 9) a připomínka účtu A nepřijde účtu B při souběhu s isolátem FGS (nález 4 a 11). Hlavička zdůrazňuje, že z notifikace se dávka nikdy nevkládá (DK11) a alarmů glykémie se modul netýká. Brána na oko `_Brana` implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db) s háčky po nasazení a zrušení budíku; `_MockTrezor` je mock `FlutterSecureStorage`. Testované části: [`InsulinDoseReminderService`](../mobile/denni-pripominka-stav.md#symbol-83a47f9b3c3f47e3) ([`InsulinDoseReminderService.uklidStarychPriznaku`](../mobile/denni-pripominka-stav.md#symbol-3f14b3edff25ef0b), [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e)), [`InsulinCartridgeReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-17366367f1431fda) ([`InsulinCartridgeReminderService.uklidStarychAkci`](../mobile/pripominky-zivotni-cyklus.md#symbol-f69a59e111e38ca7), [`InsulinCartridgeReminderService.notifIdFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-30c9544dc5b7d6e3)), [`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c), [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b), [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) a [`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5). Podle hlavičky by každý test na kódu před opravou selhal; to se zde neověřuje.

### Dohledatelné test cases

<a id="symbol-d98fe1c55aaeb52a"></a>
#### 1. Staré „Uložit dávku“: hned informace, že se dávka neuložila, a žádná dávka

**ID:** `SYMBOL-d98fe1c55aaeb52a` · **Volání:** ř. 91 · **Callback:** `93–118` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `⭐ „Uložit dávku" na staré tile (appka se neotevře) ⇒ HNED informace 7010 „NEULOŽILA", ⛔ žádná dávka`

**Příprava:** [`handleNotificationTap`](../mobile/oznameni-po-jidle.md#symbol-8c3f75cbf0557847) s payloadem `kind: insulin_dose`, `histId: h1`, akcí `dose_save`, branou `_Brana()` a časem 26. 9. 2026 20:05.

**Požadovaný assert contract:** Brána ukázala notifikaci na `InsulinDoseReminderService.notSavedInfoNotifId` (důvod DK11: nic nezmizí potichu); titulek obsahuje „NEULOŽILA“ a text „20:05“; [`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) nad jejím payloadem vrátí `NotifTapTarget.zapisDavky` ([`NotifTapTarget`](../mobile/prihlaseni-navaznosti.md#symbol-97cafa5244d32d65)). V prefs není `kStareUlozitMs` (komentář: ukázáno, příznak pryč) ani `kPendingSave` (starý příznak auto-logu dávky nevznikl).

**Meze:** Hodnotu 7010 uvádí jen název; test ji nekontroluje. Že dávka nevznikla, dokládá test jen nepřítomností příznaku `kPendingSave`; deník dávek se nevolá. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md), [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-fd495049fb5a5cbc"></a>
#### 2. Informaci nejde ukázat v pozadí: příznak zůstane a informace přijde při otevření

**ID:** `SYMBOL-fd495049fb5a5cbc` · **Volání:** ř. 120 · **Callback:** `122–146` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `⭐ informaci nejde ukázat hned (background isolate) ⇒ příznak zůstane a informace přijde při dalším otevření appky`

**Příprava:** `handleNotificationTap` s akcí `dose_save` a branou `_Brana(selzeShow: true)`; potom [`InsulinDoseReminderService.uklidStarychPriznaku`](../mobile/denni-pripominka-stav.md#symbol-3f14b3edff25ef0b) s novou branou.

**Požadovaný assert contract:** Po stisku je v prefs `kStareUlozitMs`; úklid vrátí `true`, nová brána ukázala na `notSavedInfoNotifId` titulek s „NEULOŽILA“ a příznak zmizel.

**Meze:** Skutečný background isolát se nesimuluje; selhání zobrazení dává jen fake. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-400ec76e9a0ba42b"></a>
#### 3. Když zobrazení při startu pořád nejde, příznak nezmizí

**ID:** `SYMBOL-400ec76e9a0ba42b` · **Volání:** ř. 148 · **Callback:** `149–159` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `při dalším startu, kdy zobrazení pořád nejde, příznak ⛔ nezmizí`

**Příprava:** Prefs s `kStareUlozitMs` = 1790000000000; `uklidStarychPriznaku` s branou, jejíž `show` selže.

**Požadovaný assert contract:** Příznak `kStareUlozitMs` v prefs zůstane.

**Meze:** Návratová hodnota úklidu se nekontroluje. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-d615ab82e9a849cb"></a>
#### 4. Staré „Odložit“: odklad o 1 h od stisku

**ID:** `SYMBOL-d615ab82e9a849cb` · **Volání:** ř. 161 · **Callback:** `162–177` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `⭐ staré „Odložit" po aktualizaci ⇒ připomínka o 1 h od stisku`

**Příprava:** `handleNotificationTap` s akcí `dose_snooze` v čase stisku 26. 9. 2026 20:05.

**Požadovaný assert contract:** `kSnoozeUntilMs` v prefs je čas stisku + 1 hodina v ms epochy.

**Meze:** Zda se nasadil budík nebo ukázala informace, test nekontroluje. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-1ee51cafa5d2d8ae"></a>
#### 5. Staré „Vyměnil jsem náplň“: informace na vlastním ID a náplň se nenuluje

**ID:** `SYMBOL-1ee51cafa5d2d8ae` · **Volání:** ř. 179 · **Callback:** `181–205` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `⭐ „Vyměnil jsem náplň" na staré tile ⇒ informace „NEZAPSALA" na VLASTNÍM ID (ne „Dochází…"), ⛔ náplň se nenuluje`

**Příprava:** `handleNotificationTap` s payloadem `kind: insulin_low`, `penId: P1` a akcí `cartridge_changed`, bez času.

**Požadovaný assert contract:** Na `InsulinCartridgeReminderService.infoNaplnNotifId` je titulek s „NEZAPSALA“ a `tapTargetFor` jejího payloadu vrátí `NotifTapTarget.peroNaplin`; na [`InsulinCartridgeReminderService.notifIdFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-30c9544dc5b7d6e3) pro `P1` není ukázáno nic; v prefs není žádný klíč s `pending_action` (důvod: starý příznak, ze kterého se dřív nulovala náplň).

**Meze:** Že se náplň nevynulovala, test dokládá jen nepřítomností příznaku; službu náplně nevolá ani nemockuje. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md).

<a id="symbol-42e37a4f094893ff"></a>
#### 6. Staré „Vyměnil jsem jehlu“ v pozadí: informace s názvem pera při otevření

**ID:** `SYMBOL-42e37a4f094893ff` · **Volání:** ř. 207 · **Callback:** `209–236` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `⭐ „Vyměnil jsem jehlu" v pozadí nejde ukázat ⇒ při otevření appky informace s názvem pera`

**Příprava:** `handleNotificationTap` s `kind: insulin_needle`, `penId: P1`, akcí `needle_changed` a branou, jejíž `show` selže; potom [`InsulinCartridgeReminderService.uklidStarychAkci`](../mobile/pripominky-zivotni-cyklus.md#symbol-f69a59e111e38ca7) s novou branou a perem `P1` (`Fiasp`, `rapid`).

**Požadovaný assert contract:** Úklid vrátí 1; na `infoJehlaNotifId` je titulek s „jehly se NEZAPSALA“ a text s názvem pera v uvozovkách (`„Fiasp"`); v prefs nezůstal klíč s předponou `stareVymenaJehlaPrefix`.

**Meze:** Počet 1 odpovídá jen tomuto jednomu příznaku. Vazba: bez CALC karty (starý příznak náplně a jehly; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-f3f3f7df84ed69a6"></a>
#### 7. Staré „Odložit“ u náplně se ignoruje

**ID:** `SYMBOL-f3f3f7df84ed69a6` · **Volání:** ř. 238 · **Callback:** `239–249` · **Skupina:** [`main.@group:1`](#symbol-1b55823cfc27052b) · **Původní název:** `staré „Odložit" u náplně se jen ignoruje (upozornění přijde dřív)`

**Příprava:** `handleNotificationTap` s `kind: insulin_low`, `penId: P1` a akcí `snooze_tomorrow`.

**Požadovaný assert contract:** Brána nic neukázala a `insulin_low_snooze_P1` v prefs je `null`.

**Meze:** Že upozornění přijde dřív (název), test nekontroluje. Vazba: bez CALC karty (starý příznak náplně a jehly; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-01317a95bef3db74"></a>
#### 8. Informace ze starého příznaku náplně jde na vlastní ID

**ID:** `SYMBOL-01317a95bef3db74` · **Volání:** ř. 255 · **Callback:** `255–275` · **Původní název:** `⭐ nález 7: informace ze STARÉHO příznaku jde na vlastní ID`

**Příprava:** Prefs s klíčem `${InsulinCartridgeReminderService.legacyLowActionPrefix}P1` = `changed`; `uklidStarychAkci` s branou, bez per.

**Požadovaný assert contract:** Klíče ukázaných notifikací jsou přesně `[infoNaplnNotifId]` a `infoNaplnNotifId` se liší od `notifIdFor('P1')`.

**Meze:** Komentář (ř. 256–257) popisuje dřívější přepsání informace v `checkPendingOnStartup`; tuto metodu test nevolá. Vazba: bez CALC karty (starý příznak náplně a jehly; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-9cd9e4553462ca86"></a>
#### 9. Staré „Odložit“ zpracované až druhý den: žádná připomínka, jen informace

**ID:** `SYMBOL-9cd9e4553462ca86` · **Volání:** ř. 281 · **Callback:** `283–308` · **Skupina:** [`main.@group:2`](#symbol-bb78de95d03ad89a) · **Původní název:** `⭐ appka otevřena až DRUHÝ DEN v 10:00 (připomínka ve 20:00) ⇒ ⛔ žádná připomínka „aplikuj 10 U", jen informace`

**Příprava:** Prefs: připomínka zapnutá, 20:00, příznak `kPendingSnooze`; `uklidStarychPriznaku` v čase 27. 9. 2026 10:00.

**Požadovaný assert contract:** `kSnoozeUntilMs` je `null`, `kPendingSnooze` zmizel a na `odlozeniNeprevedenoNotifId` je titulek s „NEPŘEVEDLA“.

**Meze:** Hranici, od které se odklad nepřevádí, test neuvádí; zkouší 10:00 druhého dne a v případu č. 10 čas 20:40. Komentář (ř. 284–285) popisuje riziko dřívějšího chování; to se zde nehodnotí. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-824986d358188f0f"></a>
#### 10. Krátce po plánovaném čase (20:40): odklad o 1 h

**ID:** `SYMBOL-824986d358188f0f` · **Volání:** ř. 310 · **Callback:** `311–329` · **Skupina:** [`main.@group:2`](#symbol-bb78de95d03ad89a) · **Původní název:** `krátce po plánovaném čase (20:40) ⇒ odložení o 1 h jako dřív`

**Příprava:** Stejné prefs; úklid v 26. 9. 2026 20:40.

**Požadovaný assert contract:** `kSnoozeUntilMs` je 20:40 + 1 hodina v ms epochy.

**Meze:** Informace ani budík se nekontrolují. Vazba: [CALC-DOSE-REMINDER-LEGACY-ACTIONS](../../technika/denni-pripominka-stav.md).

<a id="symbol-b996d7f9ee60dea5"></a>
#### 11. Potvrzení nezměněných 100 U nevynuluje dluh odečtu

**ID:** `SYMBOL-b996d7f9ee60dea5` · **Volání:** ř. 345 · **Callback:** `347–353` · **Skupina:** [`main.@group:3`](#symbol-47dc917c6774ad16) · **Původní název:** `⭐ OK s nezměněnými 100 U ⇒ dluh se ⛔ nevynuluje (dluh 8 U, sken ho má odečíst ⇒ 92 U, ne 100 U)`

**Příprava:** Pero `pen` ze skupiny; `PenCartridgeEditState(pen)..opravitZbyvajici(100)` ([`opravitZbyvajici`](../mobile/inzulinova-pera-stranka.md#symbol-0e0d0fa481571dbe)).

**Požadovaný assert contract:** `remainingU` je 100 a [`nulovatDluhPoUlozeni`](../mobile/inzulinova-pera-stranka.md#symbol-1b9760c2f3972021) je `false`.

**Meze:** Dluh 8 U a výsledných 92 U z názvu test nemodeluje; kontroluje jen příznak. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md).

<a id="symbol-b7c3a90524d49307"></a>
#### 12. Skutečná korekce 100 → 120 U dluh vynuluje

**ID:** `SYMBOL-b7c3a90524d49307` · **Volání:** ř. 355 · **Callback:** `356–360` · **Skupina:** [`main.@group:3`](#symbol-47dc917c6774ad16) · **Původní název:** `skutečná korekce 100 → 120 U ⇒ dluh se vynuluje (O45 dál platí)`

**Příprava:** `opravitZbyvajici(120)`.

**Požadovaný assert contract:** `remainingU` je 120 a `nulovatDluhPoUlozeni` je `true`.

**Meze:** „O45“ v názvu odkazuje na dřívější rozhodnutí; jeho text se zde nečetl. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md).

<a id="symbol-416ace5a2c6f0d1c"></a>
#### 13. Záporné číslo se ořízne na 0

**ID:** `SYMBOL-416ace5a2c6f0d1c` · **Volání:** ř. 362 · **Callback:** `362–366` · **Skupina:** [`main.@group:3`](#symbol-47dc917c6774ad16) · **Původní název:** `záporné číslo se ořízne na 0 (jako dřív)`

**Příprava:** `opravitZbyvajici(-5)`.

**Požadovaný assert contract:** `remainingU` je 0 a `nulovatDluhPoUlozeni` je `true`.

**Meze:** Jen tato jedna záporná hodnota. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md).

<a id="symbol-0b679360f4c09e88"></a>
#### 14. Úklid účtu během nasazování budíků: na konci nevisí žádný budík účtu A

**ID:** `SYMBOL-0b679360f4c09e88` · **Volání:** ř. 385 · **Callback:** `387–412` · **Skupina:** [`main.@group:4`](#symbol-2488f42ba7344c58) · **Původní název:** `⭐ úklid účtu proběhne PRÁVĚ během nasazování budíků (FGS) ⇒ na konci nevisí žádný budík účtu A`

**Příprava:** `ucetA()`; háček `poNasazeni` při prvním nasazení `InsulinDoseReminderService.notifId` smaže z prefs klíče `insulin_dose_…` a nastaví aktivní účet 2; [`InsulinDoseReminderService.ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) v 26. 9. 2026 12:00.

**Požadovaný assert contract:** Háček proběhl (`uklizeno` je `true`) a `brana.aktivni` je prázdné (důvod: cizí připomínka nesmí viset).

**Meze:** Souběh isolátů je simulovaný háčkem v jednom isolátu. Komentář o budících „4500 + 7001–7006“ popisuje dřívější stav; ID test nekontroluje. Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-b04c9570f2f24b28"></a>
#### 15. Smyčka při vypnuté připomínce zruší visící budíky

**ID:** `SYMBOL-b04c9570f2f24b28` · **Volání:** ř. 414 · **Callback:** `416–439` · **Skupina:** [`main.@group:4`](#symbol-2488f42ba7344c58) · **Původní název:** `⭐ smyčka na pozadí při VYPNUTÉ připomínce zruší budíky, které ještě visí (nasazené v okně přepnutí)`

**Příprava:** `ucetA()`; `ensureAlarmArmed` ve 12:00; potom smazání klíčů `insulin_dose_…` (komentář: markery budíků ne) a [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b) ve 12:05.

**Požadovaný assert contract:** Po nasazení `brana.aktivni` není prázdné, po volání smyčky je prázdné.

**Meze:** Která ID se zrušila, test nekontroluje. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-5e4d03c62074a39e"></a>
#### 16. Bez stopy nasazení smyčka při vypnuté připomínce nic neruší

**ID:** `SYMBOL-5e4d03c62074a39e` · **Volání:** ř. 441 · **Callback:** `442–451` · **Skupina:** [`main.@group:4`](#symbol-2488f42ba7344c58) · **Původní název:** `bez stopy nasazení smyčka při vypnuté připomínce na platformu nesahá`

**Příprava:** Prázdné prefs; `checkDailyDoseReminderForTest` v 26. 9. 2026 12:05.

**Požadovaný assert contract:** `brana.zruseno` je prázdné (důvod: baterie).

**Meze:** Jen prázdné prefs. Vazba: [CALC-CGM-DAILY-REMINDER-DELIVERY](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-4198846c4cd959db"></a>
#### 17. Budík nasazený během úklidu účtu se zruší ještě jednou

**ID:** `SYMBOL-4198846c4cd959db` · **Volání:** ř. 453 · **Callback:** `455–494` · **Skupina:** [`main.@group:4`](#symbol-2488f42ba7344c58) · **Původní název:** `⭐ FGS nasadí budík mezi prvním zrušením a smazáním prefs ⇒ úklid ho zruší ještě jednou`

**Příprava:** `ucetA()`; háček `poZruseni` při prvním zrušení ID 30 (komentář: poslední krok prvního rušení je pizza) vloží do `brana.aktivni` budík `notifId` na 26. 9. 2026 20:00; `_MockTrezor` s `delete` bez účinku; `PizzaEffectReminderService.gatewayOverride = brana` s úklidem v `addTearDown`; [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) s trezorem a branou.

**Požadovaný assert contract:** `fgsNasadil` je `true`, `brana.aktivni` neobsahuje `notifId` a množina zrušených ID je přesně 12 ID: 4500, 7001 až 7007, 42, 50, 51 a 30 (komentář DK5: úklid ruší jen ID připomínek, ne alarmy glykémie).

**Meze:** Které ID patří které připomínce, test neuvádí. Souběh je simulovaný háčkem. Vazba: bez CALC karty (úklid připomínek při přepnutí účtu; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-542867192afe9361"></a>
#### 18. Připomínka konce senzoru účtu A po přepnutí zmizí z fronty

**ID:** `SYMBOL-542867192afe9361` · **Volání:** ř. 496 · **Callback:** `498–536` · **Skupina:** [`main.@group:4`](#symbol-2488f42ba7344c58) · **Původní název:** `⭐ nález 11: připomínka konce senzoru účtu A (fronta 6100+) po přepnutí zmizí`

**Příprava:** `ucetA()`; [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) s ID [`SensorReminderService.notifIdFor`](../mobile/pripominky-zivotni-cyklus.md#symbol-b0cfe3a0dfcd0c6d) pro 1 na 30. 9. 2026 9:00 s kanálem `sensor_expiry`; mock trezoru a `gatewayOverride` jako v případu č. 17; `smazOsobniNastaveni`.

**Požadovaný assert contract:** ID položek fronty (`kQueueKey`; při chybějícím textu prázdný seznam) neobsahují ID senzoru.

**Meze:** Pásmo „6100+“ z názvu se nekontroluje. Vazba: bez CALC karty (úklid připomínek při přepnutí účtu; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-aed4ffca4794c9ae"></a>
#### `_MockTrezor`

**ID:** `SYMBOL-aed4ffca4794c9ae` · **Umístění:** `32` · **Role:** třída na oko

Mock (mocktail) `FlutterSecureStorage` bez vlastních členů. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 17, 18).

<a id="symbol-8ca440b7910506c2"></a>
#### `_Brana`

**ID:** `SYMBOL-8ca440b7910506c2` · **Umístění:** `34–74` · **Role:** třída na oko

Brána na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db). Dokumentační komentář: `selzeShow` = zobrazení nejde (například background isolát bez inicializovaného pluginu), `poZruseni` = háček po `cancel(id)`. Pole `selzeShow` (měnitelné), mapy `shown` (ID → specifikace) a `aktivni` (ID → čas), seznam `zruseno` a háčky `poZruseni` a `poNasazeni` typu `Future<void> Function(int id)?`. Podle výskytu jména ve zdroji ho používá 15 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 14, 15, 16, 17, 18).

<a id="symbol-d121e5653b78ffa7"></a>
#### `_Brana.new`

**ID:** `SYMBOL-d121e5653b78ffa7` · **Umístění:** `37` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-8ca440b7910506c2)

Pojmenovaný volitelný `selzeShow` (výchozí `false`).

<a id="symbol-a7bd848e086d207c"></a>
#### `_Brana.show`

**ID:** `SYMBOL-a7bd848e086d207c` · **Umístění:** `46–50` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-8ca440b7910506c2)

Při `selzeShow` vyhodí `StateError`; jinak uloží specifikaci do `shown[id]`.

<a id="symbol-0a5ee95ab0a6a071"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-0a5ee95ab0a6a071` · **Umístění:** `52–62` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-8ca440b7910506c2)

Zapíše `aktivni[id] = fireAt`, zavolá háček `poNasazeni`, pokud je nastaven, a vrátí `true`.

<a id="symbol-54aac3c1b3ec6ef3"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-54aac3c1b3ec6ef3` · **Umístění:** `64–70` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-8ca440b7910506c2)

Přidá ID do `zruseno`, odebere ho z `aktivni` a zavolá háček `poZruseni`, pokud je nastaven.

<a id="symbol-753fbe6e082457ea"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-753fbe6e082457ea` · **Umístění:** `72–73` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-8ca440b7910506c2)

Vrátí množinu klíčů `aktivni`, nikdy `null`.

<a id="symbol-2f35faa6c56347df"></a>
#### `_payload`

**ID:** `SYMBOL-2f35faa6c56347df` · **Umístění:** `76` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): zakóduje mapu do JSON. Podle výskytu jména ve zdroji ho používá 6 z 18 případů modulu (č. 1, 2, 4, 5, 6, 7).

<a id="symbol-3b45fae7af7e35ad"></a>
#### `main`

**ID:** `SYMBOL-3b45fae7af7e35ad` · **Umístění:** `78–538` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp`, 4 skupiny a 1 případ na nejvyšší úrovni; volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Hlavička modulu nad importy uvádí nálezy revize V4 a příkaz ke spuštění.

<a id="symbol-0c96799ab0981a40"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-0c96799ab0981a40` · **Volání:** ř. 81 · **Umístění:** `81–84` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné počáteční hodnoty `SharedPreferences` a `SharedPreferences.resetStatic()`.

<a id="symbol-1b55823cfc27052b"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1b55823cfc27052b` · **Volání:** ř. 89 · **Umístění:** `90–250` · **Role:** registrační kořen

Skupina `⭐ nález 1: staré tlačítko po aktualizaci ⇒ informace, ⛔ ne ticho` registruje 7 případů (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-bb78de95d03ad89a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-bb78de95d03ad89a` · **Volání:** ř. 280 · **Umístění:** `280–330` · **Role:** registrační kořen

Skupina `nález 6: staré „Odložit" z příznaku bez času` registruje 2 případy (č. 9, 10).

<a id="symbol-47dc917c6774ad16"></a>
#### `main.@group:3`

**ID:** `SYMBOL-47dc917c6774ad16` · **Volání:** ř. 335 · **Umístění:** `335–367` · **Role:** registrační kořen

Skupina `nález 9: dluh odečtu jen při skutečné korekci` registruje 3 případy (č. 11, 12, 13). Konstanta skupiny `pen` = [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823) `P1` (`Fiasp`, `rapid`, sledování zapnuté, náplň 300 U, zbývá 100 U).

<a id="symbol-2488f42ba7344c58"></a>
#### `main.@group:4`

**ID:** `SYMBOL-2488f42ba7344c58` · **Volání:** ř. 372 · **Umístění:** `372–537` · **Role:** registrační kořen

Skupina `⭐ nález 4: připomínka účtu A ⛔ nepřijde účtu B` registruje 5 případů (č. 14, 15, 16, 17, 18) a definuje lokální funkci [`main.@group:4.ucetA`](#symbol-fdcb00d826eaea92).

<a id="symbol-fdcb00d826eaea92"></a>
#### `main.@group:4.ucetA`

**ID:** `SYMBOL-fdcb00d826eaea92` · **Umístění:** `373–383` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-2488f42ba7344c58)

Asynchronní lokální funkce skupiny: nastaví počáteční prefs účtu A (aktivní účet 1 pod `AccountScope.prefKeyActiveAccountUserId` z [`AccountScope`](../mobile/ucet-scope.md#symbol-6064875eea134722), připomínka dávky zapnutá ve 20:00, 10,0 U, typ `long`) a vrátí instanci. Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 14, 15, 17, 18).

## Modul 8: `pizza_notifikace_2026_10_02_test.dart`

**Zdroj:** `mobile/test/core/utils/pizza_notifikace_2026_10_02_test.dart`

Mobilní modul (B8 — pizza dávka, medicínský audit 2026-10, implementace 2. 10. 2026; dokumentační komentář `main` ř. 12–21) testuje text pizza notifikace [`pizzaNotifikace`](../mobile/pizza-pripominky.md#symbol-1884c23a39437808) (čistá funkce), model a vysvětlení druhé dávky [`DelayedAbsorptionInfo.fromJson`](../mobile/pozdni-vzestup-model-klient.md#symbol-5c249a131a9cd3be), [`SecondDoseBasis`](../mobile/pozdni-vzestup-model-klient.md#symbol-ccf00ef36d54683b) a [`SecondDoseExplainer.note`](../mobile/pozdni-vzestup-model-klient.md#symbol-68fd6de7f6338bcf) a službu [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s textem při naplánování (`PizzaTextKontext`) a frontou [`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5). Komentář zdůrazňuje, že žádný test nekontroluje výpočet dávky (číslo je ze serveru); případy kontrolují texty, příznaky a odečet podané dávky v textu. Skupina 3 počítá čas jídla ze skutečných hodin (zítra 18:00), ostatní pevné okamžiky ze 2. 10. 2026.

### Dohledatelné test cases

<a id="symbol-dc0eb5513fb25c16"></a>
#### 1. Titulek s jídlem a časem a „Obvyklá“ místo „Doporučeno“

**ID:** `SYMBOL-dc0eb5513fb25c16` · **Volání:** ř. 29 · **Callback:** `30–42` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `titulek „🍕 Pizza dávka — jídlo (HH:MM)" a „Obvyklá", ne „Doporučeno"`

**Příprava:** [`pizzaNotifikace`](../mobile/pizza-pripominky.md#symbol-1884c23a39437808) s `ted`, jídlem `Pizza Margherita`, časem jídla 18:00, obvyklou dávkou 10,0 a 5 jídly.

**Požadovaný assert contract:** Titulek je přesně „🍕 Pizza dávka — Pizza Margherita (18:00)“; text obsahuje „Obvyklá druhá dávka: 10,0 U (z 5 jídel).“; titulek ani text neobsahují „Doporučeno“.

**Meze:** Číslo dávky je vstup. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-66ed527cc87fae31"></a>
#### 2. Jedno jídlo: „z 1 jídla“

**ID:** `SYMBOL-66ed527cc87fae31` · **Volání:** ř. 44 · **Callback:** `44–47` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `„z 1 jídla" (genitiv jednotného čísla)`

**Příprava:** Obvyklá dávka 2,0 a 1 jídlo.

**Požadovaný assert contract:** Text obsahuje „(z 1 jídla)“.

**Meze:** Jen tvar pro 1. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-bfb8a2dea5beec0c"></a>
#### 3. Dávka podaná po jídle se ukáže, odečte a označí „odečteno“

**ID:** `SYMBOL-bfb8a2dea5beec0c` · **Volání:** ř. 49 · **Callback:** `49–57` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `dávky po první dávce: ukázat, odečíst a napsat „odečteno"`

**Příprava:** Obvyklá dávka 10,0, 3 jídla, po první dávce podáno 4,0.

**Požadovaný assert contract:** Text obsahuje „Po jídle už podáno 4,0 U → zbývá 6,0 U (odečteno).“.

**Meze:** Odečet v textu je rozdíl vstupů; obvyklá dávka ze serveru se nepřepočítává. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-fde246dd0a07413f"></a>
#### 4. Odečet nikdy pod nulu

**ID:** `SYMBOL-fde246dd0a07413f` · **Volání:** ř. 59 · **Callback:** `59–62` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `odečet nikdy pod nulu`

**Příprava:** Obvyklá dávka 3,0, podáno 5,0.

**Požadovaný assert contract:** Text obsahuje „zbývá 0,0 U“.

**Meze:** Jen tento jeden případ. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-88faeb77107673a7"></a>
#### 5. CGM pod 4,5: výrazná poznámka na prvním řádku

**ID:** `SYMBOL-88faeb77107673a7` · **Volání:** ř. 64 · **Callback:** `64–77` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `CGM < 4,5 ⇒ výrazná poznámka jako PRVNÍ řádek`

**Příprava:** Obvyklá dávka 10,0, CGM 4,2 se šipkou `↘` změřené 3 min před `ted`, aktivní inzulin 1,2.

**Požadovaný assert contract:** První řádek textu začíná „⚠️ Glykémie je nízko (4,2).“ a obsahuje „Dávku řídíte vy“; text obsahuje „Teď: CGM 4,2 ↘ (18:07), aktivní inzulin 1,2 U.“.

**Meze:** Mez 4,5 uvádí název; hodnotu přesně na mezi zkouší případ č. 6. Stránka mez nehodnotí. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-6be4948dc07cc719"></a>
#### 6. CGM 4,5 a výš: bez výrazné poznámky

**ID:** `SYMBOL-6be4948dc07cc719` · **Volání:** ř. 79 · **Callback:** `79–87` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `CGM 4,5 a výš ⇒ bez výrazné poznámky (varianta C)`

**Příprava:** CGM 4,5 změřené 3 min před `ted`.

**Požadovaný assert contract:** Text neobsahuje „nízko“.

**Meze:** Hodnoty nad 4,5 test nezkouší. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-2e75d45eaa8767be"></a>
#### 7. Staré CGM: „CGM teď nemám“ a bez poznámky o nízké

**ID:** `SYMBOL-2e75d45eaa8767be` · **Volání:** ř. 89 · **Callback:** `90–99` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `CGM starší 15 min ⇒ „CGM teď nemám (poslední HH:MM)" a ⛔ bez poznámky o nízké`

**Příprava:** CGM 3,9 změřené 40 min před `ted`.

**Požadovaný assert contract:** Text obsahuje „CGM teď nemám (poslední 17:30).“ a neobsahuje „nízko“.

**Meze:** Název uvádí mez 15 min; test zkouší jen stáří 40 min, mez samotnou ne. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-64698f50b42e7910"></a>
#### 8. Text z naplánování to uvádí a nese čas měření

**ID:** `SYMBOL-64698f50b42e7910` · **Volání:** ř. 101 · **Callback:** `102–120` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `B24 záložní varianta: text z naplánování to říká a nese čas měření`

**Příprava:** CGM 6,1 se šipkou `→` 2 min před `ted`, aktivní inzulin 0,8, `zPlanovani: true`.

**Požadovaný assert contract:** Text obsahuje „Při naplánování: CGM 6,1 → (18:08), aktivní inzulin 0,8 U.“ a neobsahuje „Teď:“.

**Meze:** Záložní variantu B24 popisuje jen název. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-218390323f696afc"></a>
#### 9. Bez stavu z naplánování se řádek CGM vynechá

**ID:** `SYMBOL-218390323f696afc` · **Volání:** ř. 122 · **Callback:** `122–130` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `bez stavu z naplánování (starší plán) ⇒ řádek CGM vynechán`

**Příprava:** `zPlanovani: true`, `sCgmRadkem: false`, bez CGM.

**Požadovaný assert contract:** Text neobsahuje „CGM“.

**Meze:** Jen tato kombinace. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-af42928a8900cf5b"></a>
#### 10. Nad osobním maximem a nad 40 % průměrné denní dávky: upozornění, číslo zůstává

**ID:** `SYMBOL-af42928a8900cf5b` · **Volání:** ř. 132 · **Callback:** `132–156` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `nad osobním maximem a nad 40 % TDD ⇒ upozornění, číslo zůstává`

**Příprava:** Obvyklá dávka 17,0, osobní maximum 12,0 s příznakem `nadOsobnimMax`, průměrná denní dávka 40,0 s příznakem `nadTdd40`.

**Požadovaný assert contract:** Text obsahuje „Obvyklá druhá dávka: 17,0 U“, „⚠️ Vyšší než vaše dosavadní druhá dávka u tohoto jídla (max. 12,0 U).“ a „⚠️ 17,0 U je víc než 40 % vaší průměrné denní dávky (40,0 U).“.

**Meze:** Příznaky překročení jsou vstupy testu; srovnání čísel se zde nekontroluje. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-a9185b02bd3d51e4"></a>
#### 11. Bez čísla: vysvětlení a „Rozhodněte podle glykémie.“

**ID:** `SYMBOL-a9185b02bd3d51e4` · **Volání:** ř. 158 · **Callback:** `158–168` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `bez čísla ⇒ vysvětlení + „Rozhodněte podle glykémie." (U14 E1 vykání)`

**Příprava:** `obvyklaDavka: null` a vysvětlení „⚠️ Číslo neukazuji — přepočet vyšel nezvykle vysoko.“.

**Požadovaný assert contract:** Text obsahuje „Číslo neukazuji“ a „Rozhodněte podle glykémie.“ a neobsahuje „Obvyklá druhá dávka“.

**Meze:** Vysvětlení je vstup testu. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-ab5b63bc45a1a38e"></a>
#### 12. Jídlo zapsané zpětně po obvyklém čase: věta o zpětném zápisu

**ID:** `SYMBOL-ab5b63bc45a1a38e` · **Volání:** ř. 170 · **Callback:** `170–185` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `B27: jídlo zapsané zpětně a obvyklý čas uplynul ⇒ věta`

**Příprava:** `ted` i čas zápisu jídla 19:40, čas jídla 18:00, obvyklý čas druhé dávky 19:30.

**Požadovaný assert contract:** Text obsahuje „Jídlo zapsané zpětně — obvyklý čas druhé dávky (19:30) už uplynul, zohledněte to.“.

**Meze:** Mez zpětného zápisu test neuvádí. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-e51278d0d4cd1d1a"></a>
#### 13. Jídlo zapsané včas: bez věty o zpětném zápisu

**ID:** `SYMBOL-e51278d0d4cd1d1a` · **Volání:** ř. 187 · **Callback:** `187–196` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `B27: zapsáno včas ⇒ bez věty o zpětném zápisu`

**Příprava:** `ted` i čas zápisu 18:05, obvyklý čas 19:30.

**Požadovaný assert contract:** Text neobsahuje „zpětně“.

**Meze:** Jen tento okamžik. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-3d83c1a59d2094b3"></a>
#### 14. Angličtina a slovenština

**ID:** `SYMBOL-3d83c1a59d2094b3` · **Volání:** ř. 198 · **Callback:** `198–216` · **Skupina:** [`main.@group:1`](#symbol-41cd67af16c0d827) · **Původní název:** `B36: angličtina a slovenština`

**Příprava:** Anglicky: jídlo `Pizza`, čas 18:00, obvyklá dávka 10,0, 3 jídla; slovensky: obvyklá dávka 10,0, 3 jídla.

**Požadovaný assert contract:** Anglický titulek „🍕 Pizza dose — Pizza (18:00)“ a text s „Usual second dose: 10.0 U (from 3 meals).“; slovenský text s „Obvyklá druhá dávka: 10,0 U (z 3 jedál).“.

**Meze:** Jiné jazyky test nezkouší. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-493ba182a6aced4b"></a>
#### 15. Nová pole ze serveru a základ `aboveUsualMax` jako přepočtený

**ID:** `SYMBOL-493ba182a6aced4b` · **Volání:** ř. 220 · **Callback:** `220–253` · **Skupina:** [`main.@group:2`](#symbol-5cacbdc308b5a8da) · **Původní název:** `nová pole ze serveru + aboveUsualMax je „přepočtené"`

**Příprava:** [`DelayedAbsorptionInfo.fromJson`](../mobile/pozdni-vzestup-model-klient.md#symbol-5c249a131a9cd3be) z mapy: `detected: true`, `avg_second_dose` 17,0, `second_dose_basis` `scaled_above_usual_max`, 4 vzorky, `second_dose_usual_max` 12,0, `second_dose_above_usual_max: true`, `second_dose_tdd_avg` 40,0 a `second_dose_above_tdd40: true`.

**Požadovaný assert contract:** `secondDoseBasis` je `SecondDoseBasis.aboveUsualMax`; [`SecondDoseBasis.isScaled`](../mobile/pozdni-vzestup-model-klient.md#symbol-e13175fff6dcc9c2) vrátí `true`, [`SecondDoseBasis.isHidden`](../mobile/pozdni-vzestup-model-klient.md#symbol-1a90d7f9e91bc8aa) `false`; `secondDoseUsualMax` je 12,0, `secondDoseAboveUsualMax` `true`, `secondDoseTddAvg` 40,0 a `secondDoseAboveTdd40` `true`. [`SecondDoseExplainer.note`](../mobile/pozdni-vzestup-model-klient.md#symbol-68fd6de7f6338bcf) (nenulové) obsahuje „Vyšší než vaše dosavadní druhá dávka u tohoto jídla (max. 12,0 U). Zvažte sám/sama.“ a „17,0 U je víc než 40 % vaší průměrné denní dávky (40,0 U).“.

**Meze:** Čísla jsou vstupy ze serveru; výpočet druhé dávky se nekontroluje. Vazba: [CALC-SECOND-DOSE-MOBILE-EXPLANATION](../../technika/pozdni-vzestup-mobilni-kontrakt.md).

<a id="symbol-f65a583c3231e96b"></a>
#### 16. Starší server bez nových polí: chování jako dřív

**ID:** `SYMBOL-f65a583c3231e96b` · **Volání:** ř. 255 · **Callback:** `255–272` · **Skupina:** [`main.@group:2`](#symbol-5cacbdc308b5a8da) · **Původní název:** `starší server bez nových polí ⇒ chování jako dřív`

**Příprava:** `fromJson` s `detected`, `avg_second_dose` 2,0, `second_dose_basis` `scaled_to_portion` a 3 vzorky.

**Požadovaný assert contract:** `secondDoseUsualMax` je `null`, `secondDoseAboveUsualMax` i `secondDoseAboveTdd40` jsou `false`; `SecondDoseExplainer.note(d)` se rovná [`SecondDoseExplainer.sentence`](../mobile/pozdni-vzestup-model-klient.md#symbol-e019d01294b8a2d2) se základem a počtem vzorků.

**Meze:** Text věty se nekontroluje, jen shoda `note` a `sentence`. Vazba: [CALC-SECOND-DOSE-MOBILE-EXPLANATION](../../technika/pozdni-vzestup-mobilni-kontrakt.md).

<a id="symbol-5bece450ca912af0"></a>
#### 17. Kontext z naplánování: titulek s jídlem, CGM s časem a upozornění v textu fronty

**ID:** `SYMBOL-5bece450ca912af0` · **Volání:** ř. 297 · **Callback:** `298–337` · **Skupina:** [`main.@group:3`](#symbol-bb89bc84df0ce72c) · **Původní název:** `kontext z naplánování ⇒ titulek s jídlem, CGM s časem, upozornění`

**Příprava:** [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s dávkou 17,0, odkladem 90 min, jídlem `Pizza` zítra v 18:00, `now` = jídlo + 5 min a `PizzaTextKontext` (zachyceno + 5 min, 4 vzorky, maximum 12,0 s překročením, průměrná denní dávka 40,0 s překročením, CGM 6,1 `→` z času jídlo + 3 min, aktivní inzulin 0,8, jídlo vytvořené + 5 min).

**Požadovaný assert contract:** Fronta má jedinou položku s `id` 30 a titulkem „🍕 Pizza dávka — Pizza (18:00)“; text obsahuje „Obvyklá druhá dávka: 17,0 U (z 4 jídel).“, „Při naplánování: CGM 6,1 → (18:03), aktivní inzulin 0,8 U.“, „max. 12,0 U“ a „víc než 40 %“ a neobsahuje „Doporučeno“.

**Meze:** Čas jídla je zítřek podle skutečných hodin. Brána budík nasadí, jen když čas leží v budoucnosti; budík se zde nekontroluje. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-bf2c1a8ac5fa9ff7"></a>
#### 18. Nový plán bez kontextu nepřevezme CGM z předchozího jídla

**ID:** `SYMBOL-bf2c1a8ac5fa9ff7` · **Volání:** ř. 339 · **Callback:** `339–360` · **Skupina:** [`main.@group:3`](#symbol-bb89bc84df0ce72c) · **Původní název:** `nový plán bez kontextu nepřevezme CGM z předchozího jídla`

**Příprava:** Plán 2,0 s kontextem CGM 6,1; potom nový plán 2,0 bez kontextu.

**Požadovaný assert contract:** Text jediné položky fronty neobsahuje „6,1“ a `pizza_pending_cgm` v prefs je `null`.

**Meze:** Že fronta má jedinou položku, plyne z `single`; nahrazení položky se zvlášť nekontroluje. Vazba: [CALC-PIZZA-TEXT-GATES](../../technika/pizza-pripominky.md).

<a id="symbol-c0476ed72a946d01"></a>
#### 19. Ostatní ID ve frontě zůstanou při plánu a úpravě jídla beze změny

**ID:** `SYMBOL-c0476ed72a946d01` · **Volání:** ř. 362 · **Callback:** `363–407` · **Skupina:** [`main.@group:3`](#symbol-bb89bc84df0ce72c) · **Původní název:** `⛔ B28: ostatní id ve frontě (42, 11, 22) zůstanou beze změny`

**Příprava:** Do fronty se zařadí položky s ID 42, 11 a 22 (čas jídlo + 2 h + ID minut, vlastní titulek, text a kanál); uloží se jejich JSON a kopie `gw.scheduled`. Potom `scheduleForTest` (4,0, kontext s CGM 4,2) a [`PizzaEffectReminderService.onMealEventEdited`](../mobile/pizza-pripominky.md#symbol-223a30108a233b4d) s novým časem jídla + 10 min.

**Požadovaný assert contract:** Pro ID 42, 11 a 22 je ve frontě právě jedna položka se stejným JSON a stejným budíkem jako předtím; položka s `id` 30 je ve frontě právě jedna.

**Meze:** Obsah položky 30 po úpravě jídla se nekontroluje. Vazba: bez CALC karty (nezměněné cizí položky fronty; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-2a71d37ec3c85deb"></a>
#### `main`

**ID:** `SYMBOL-2a71d37ec3c85deb` · **Umístění:** `12–409` · **Role:** registrační kořen

Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Proměnné `jidlo` = 2. 10. 2026 18:00 a `ted` = 18:10. Dokumentační komentář (ř. 12–21) uvádí podklady (B8.3, B8.4, B24, B27, B28, B36).

<a id="symbol-41cd67af16c0d827"></a>
#### `main.@group:1`

**ID:** `SYMBOL-41cd67af16c0d827` · **Volání:** ř. 28 · **Umístění:** `28–217` · **Role:** registrační kořen

Skupina `B8.3 — pizzaNotifikace (čistá funkce)` registruje 14 případů (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14).

<a id="symbol-5cacbdc308b5a8da"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5cacbdc308b5a8da` · **Volání:** ř. 219 · **Umístění:** `219–273` · **Role:** registrační kořen

Skupina `B8.4 — model a vysvětlení` registruje 2 případy (č. 15, 16).

<a id="symbol-bb89bc84df0ce72c"></a>
#### `main.@group:3`

**ID:** `SYMBOL-bb89bc84df0ce72c` · **Volání:** ř. 275 · **Umístění:** `275–408` · **Role:** registrační kořen

Skupina `B8.3 — služba: text při naplánování, fronta jen id 30` registruje 3 případy (č. 17, 18, 19) a definuje lokální funkci [`main.@group:3.fronta`](#symbol-b8a99372e905f8b5). Proměnné skupiny: `late _FakeGateway gw`, `zitra` = skutečný čas + 1 den a `meal` = zítra 18:00.

<a id="symbol-8fbc7732631c6325"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-8fbc7732631c6325` · **Volání:** ř. 280 · **Umístění:** `280–285` · **Role:** registrační kořen

Lifecycle skupiny před každým jejím případem: prázdné prefs, `resetStatic()` a nová `_FakeGateway` jako `PizzaEffectReminderService.gatewayOverride`.

<a id="symbol-4bc47c096366aae5"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-4bc47c096366aae5` · **Volání:** ř. 287 · **Umístění:** `287–289` · **Role:** registrační kořen

Lifecycle skupiny po každém jejím případu: `PizzaEffectReminderService.gatewayOverride = null`.

<a id="symbol-b8a99372e905f8b5"></a>
#### `main.@group:3.fronta`

**ID:** `SYMBOL-b8a99372e905f8b5` · **Umístění:** `291–295` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-bb89bc84df0ce72c)

Lokální funkce skupiny: přečte text fronty z prefs (`ScheduledNotificationQueue.kQueueKey`); chybějící nebo prázdný text dá prázdný seznam, jinak dekóduje JSON na seznam map. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 17, 18, 19).

<a id="symbol-6fe66a10a6bdb7b6"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-6fe66a10a6bdb7b6` · **Umístění:** `411–438` · **Role:** třída na oko

Brána notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db); bez konstruktoru s parametry. Pole `shown`, `scheduled` a `cancelled`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-bb89bc84df0ce72c), [`main.@group:3.@setUp:1`](#symbol-8fbc7732631c6325).

<a id="symbol-4f6a5c36c7fe3c70"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-4f6a5c36c7fe3c70` · **Umístění:** `416–417` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-6fe66a10a6bdb7b6)

Přidá ID do `shown`; specifikaci neukládá.

<a id="symbol-8a78e8eebf840aef"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-8a78e8eebf840aef` · **Umístění:** `419–428` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-6fe66a10a6bdb7b6)

Když `fireAt` není po skutečném `DateTime.now()`, vrátí `false`; jinak zapíše čas do `scheduled` a vrátí `true`.

<a id="symbol-14fe38eb8f0b4389"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-14fe38eb8f0b4389` · **Umístění:** `430–434` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-6fe66a10a6bdb7b6)

Přidá ID do `cancelled` a odebere ho ze `scheduled`.

<a id="symbol-a31b49bbfe3669b6"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-a31b49bbfe3669b6` · **Umístění:** `436–437` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-6fe66a10a6bdb7b6)

Vrátí množinu klíčů `scheduled`.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-e7eefe1d402e24c5"></a>`SYMBOL-e7eefe1d402e24c5` · 71 | `main.@group:1.@test:1.@map:1`, převod `map` | [případ 1.1 `main.@group:1.@test:1`](#symbol-b35ad474d3fc6b17) | Z položky fronty vrátí její `id`. |
| <a id="symbol-2338ba38c34d025b"></a>`SYMBOL-2338ba38c34d025b` · 123 | `main.@group:1.@test:2.@map:1`, převod `map` | [případ 1.2 `main.@group:1.@test:2`](#symbol-b24ca445b3f0aab5) | Z položky fronty vrátí její `id`. |
| <a id="symbol-b245f4331b413126"></a>`SYMBOL-b245f4331b413126` · 362 | `main.@group:4.@test:1.@pushPostMealThreshold:1`, argument volání `pushPostMealThreshold` | [případ 1.14 `main.@group:4.@test:1`](#symbol-8d2031dc8781fa91) | Odesílač na oko: asynchronně vyhodí `StateError` (offline). |
| <a id="symbol-d8aaaf66822375cd"></a>`SYMBOL-d8aaaf66822375cd` · 377–379 | `main.@group:4.@test:1.@flushPendingPostMealThreshold:1`, argument volání `flushPendingPostMealThreshold` | [případ 1.14 `main.@group:4.@test:1`](#symbol-8d2031dc8781fa91) | Odesílač: přidá předaná pole do seznamu `sent`. |
| <a id="symbol-a08403e90ab87c94"></a>`SYMBOL-a08403e90ab87c94` · 399–401 | `main.@group:4.@test:2.@flushPendingPostMealThreshold:1`, argument volání `flushPendingPostMealThreshold` | [případ 1.15 `main.@group:4.@test:2`](#symbol-f46d65c506419180) | Odesílač: zvýší čítač `calls`. |
| <a id="symbol-078422cf45c18380"></a>`SYMBOL-078422cf45c18380` · 412 | `main.@group:4.@test:3.@pushPostMealThreshold:1`, argument volání `pushPostMealThreshold` | [případ 1.16 `main.@group:4.@test:3`](#symbol-19d383708dc2214a) | Odesílač na oko: asynchronně vyhodí `StateError` (offline). |
| <a id="symbol-786753e5a1d31d4e"></a>`SYMBOL-786753e5a1d31d4e` · 416–419 | `main.@group:4.@test:3.@flushPendingPostMealThreshold:1`, argument volání `flushPendingPostMealThreshold` | [případ 1.16 `main.@group:4.@test:3`](#symbol-19d383708dc2214a) | Odesílač: během odeslání zapíše do prefs pod `postMealThresholdKey` hodnotu 8,0 (komentář: uživatel mezitím posunul slider). |
| <a id="symbol-901cd3c8bfcea865"></a>`SYMBOL-901cd3c8bfcea865` · 466 | `main.@group:5.@testWidgets:1.@statusReader:1`, pojmenovaný argument `statusReader:` | [případ 1.18 `main.@group:5.@testWidgets:1`](#symbol-6705e0a72659e638) | Asynchronně vrátí `PermissionStatus.denied`. |
| <a id="symbol-ff00bdfb69099a37"></a>`SYMBOL-ff00bdfb69099a37` · 482 | `main.@group:5.@testWidgets:2.@statusReader:1`, pojmenovaný argument `statusReader:` | [případ 1.19 `main.@group:5.@testWidgets:2`](#symbol-62ea12d18145dc0e) | Asynchronně vyhodí `StateError`. |
| <a id="symbol-0fa75a057c37d7f6"></a>`SYMBOL-0fa75a057c37d7f6` · 496 | `main.@group:5.@testWidgets:3.@statusReader:1`, pojmenovaný argument `statusReader:` | [případ 1.20 `main.@group:5.@testWidgets:3`](#symbol-795e9ae953943b21) | Asynchronně vrátí aktuální hodnotu proměnné `status`. |
| <a id="symbol-20edfbc221fab70a"></a>`SYMBOL-20edfbc221fab70a` · 77 | `main.@group:2.@test:2.@map:1`, převod `map` | [případ 2.6 `main.@group:2.@test:2`](#symbol-6b9d983503fb7510) | Vrátí `p.poradi`. |
| <a id="symbol-a4ec025ac32e1ce7"></a>`SYMBOL-a4ec025ac32e1ce7` · 83 | `main.@group:2.@test:3.@map:1`, převod `map` | [případ 2.7 `main.@group:2.@test:3`](#symbol-1633dfb2c78777b8) | Vrátí `p.poradi`. |
| <a id="symbol-0f642b9de12b59c6"></a>`SYMBOL-0f642b9de12b59c6` · 110 | `main.@group:3.@test:3.@firstWhere:1`, predikát `firstWhere` | [případ 2.10 `main.@group:3.@test:3`](#symbol-9f896cf7f4d78180) | Položka s `poradi == 3`. |
| <a id="symbol-2e26feb7f2207084"></a>`SYMBOL-2e26feb7f2207084` · 117 | `main.@group:3.@test:4.@firstWhere:1`, predikát `firstWhere` | [případ 2.11 `main.@group:3.@test:4`](#symbol-9e98ba416026e0ef) | Položka s `poradi == 2`. |
| <a id="symbol-108c2f1e485c9ee0"></a>`SYMBOL-108c2f1e485c9ee0` · 129 | `main.@group:3.@test:5.@firstWhere:1`, predikát `firstWhere` | [případ 2.12 `main.@group:3.@test:5`](#symbol-d39b49fc013a1589) | Položka s `poradi == 2`. |
| <a id="symbol-b8438da3e1ef487f"></a>`SYMBOL-b8438da3e1ef487f` · 137 | `main.@group:4.@test:1.@where:1`, predikát `where` | [případ 2.13 `main.@group:4.@test:1`](#symbol-24087c0695f546e4) | Položka s `poradi > 1`. |
| <a id="symbol-eface01c2b70ded3"></a>`SYMBOL-eface01c2b70ded3` · 163 | `main.@group:4.@test:3.@firstWhere:1`, predikát `firstWhere` | [případ 2.15 `main.@group:4.@test:3`](#symbol-d41eedbe0545271a) | Položka s `poradi == 3`. |
| <a id="symbol-6e04aff14bba4433"></a>`SYMBOL-6e04aff14bba4433` · 173 | `main.@group:4.@test:4.@firstWhere:1`, predikát `firstWhere` | [případ 2.16 `main.@group:4.@test:4`](#symbol-c4a3a26fc97eb61f) | Položka s `poradi == 2`. |
| <a id="symbol-e947df32ddec21a5"></a>`SYMBOL-e947df32ddec21a5` · 40 | `_bezKomentaru.@where:1`, predikát `where` | [helper `_bezKomentaru`](#symbol-2dc7d94fcb0b58a7) | Ponechá řádek, jehož text po `trimLeft()` nezačíná `//`. |
| <a id="symbol-052940b138af009e"></a>`SYMBOL-052940b138af009e` · 73 | `_bezKomentaru.@where:1`, predikát `where` | [helper `_bezKomentaru`](#symbol-6d47613aaa64f4c1) | Ponechá řádek, jehož text po `trimLeft()` nezačíná `//`. |
| <a id="symbol-637373b6e6bd169b"></a>`SYMBOL-637373b6e6bd169b` · 174 | `main.@test:1.@where:1`, predikát `where` | [případ 6.11 `main.@test:1`](#symbol-67bc98680f825267) | Ponechá soubory s cestou končící `.dart`. |
| <a id="symbol-f0ab9f681417bea1"></a>`SYMBOL-f0ab9f681417bea1` · 175 | `main.@test:1.@where:2`, predikát `where` | [případ 6.11 `main.@test:1`](#symbol-67bc98680f825267) | Vyřadí soubory, jejichž cesta po náhradě zpětných lomítek obsahuje `/l10n/`. |
| <a id="symbol-18c0bf196a9de251"></a>`SYMBOL-18c0bf196a9de251` · 178 | `main.@test:1.@map:1`, převod `map` | [případ 6.11 `main.@test:1`](#symbol-67bc98680f825267) | Z nálezu regulárního výrazu vezme první skupinu (`m.group(1)!`). |
| <a id="symbol-494d9dc20acb8d9f"></a>`SYMBOL-494d9dc20acb8d9f` · 201 | `main.@group:1.@test:5.@where:1`, predikát `where` | [případ 7.5 `main.@group:1.@test:5`](#symbol-1ee51cafa5d2d8ae) | Klíč prefs obsahuje `pending_action`. |
| <a id="symbol-5f2319d8a8f394ae"></a>`SYMBOL-5f2319d8a8f394ae` · 230–232 | `main.@group:1.@test:6.@where:1`, predikát `where` | [případ 7.6 `main.@group:1.@test:6`](#symbol-42e37a4f094893ff) | Klíč prefs začíná `InsulinCartridgeReminderService.stareVymenaJehlaPrefix`. |
| <a id="symbol-cda388503e3e75ee"></a>`SYMBOL-cda388503e3e75ee` · 394–402 | `main.@group:4.@test:1.@callback:1`, přiřazení `brana.poNasazeni` | [případ 7.14 `main.@group:4.@test:1`](#symbol-0b679360f4c09e88) | Asynchronní háček: když už proběhl nebo ID není `InsulinDoseReminderService.notifId`, nic neudělá; jinak nastaví `uklizeno`, smaže z prefs klíče začínající `insulin_dose_` a nastaví aktivní účet 2 (komentář: hlavní isolát právě smazal prefs účtu A a přihlásil účet B). |
| <a id="symbol-f1b213088edc8475"></a>`SYMBOL-f1b213088edc8475` · 461–469 | `main.@group:4.@test:4.@callback:1`, přiřazení `brana.poZruseni` | [případ 7.17 `main.@group:4.@test:4`](#symbol-4198846c4cd959db) | Asynchronní háček: když už proběhl nebo ID není 30, nic neudělá; jinak nastaví `fgsNasadil` a vloží do `brana.aktivni` budík `notifId` na 26. 9. 2026 20:00 (komentář: isolát FGS se starými prefs ho znovu nasadí). |
| <a id="symbol-50fc5ba2c5485a13"></a>`SYMBOL-50fc5ba2c5485a13` · 471 | `main.@group:4.@test:4.@when:1`, předpis `when` | [případ 7.17 `main.@group:4.@test:4`](#symbol-4198846c4cd959db) | Bez vstupů; zachytí volání `trezor.delete` s libovolným pojmenovaným `key`. |
| <a id="symbol-3cfb8e54c3be38ab"></a>`SYMBOL-3cfb8e54c3be38ab` · 472 | `main.@group:4.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.17 `main.@group:4.@test:4`](#symbol-4198846c4cd959db) | Ignoruje vstup a asynchronně nic nevrátí. |
| <a id="symbol-7ee1bb703c5775ea"></a>`SYMBOL-7ee1bb703c5775ea` · 474–477 | `main.@group:4.@test:4.@addTearDown:1`, úklid `addTearDown` | [případ 7.17 `main.@group:4.@test:4`](#symbol-4198846c4cd959db) | Po případu nastaví `PizzaEffectReminderService.gatewayOverride = null` a zavolá [`AsyncTtlCache.clear`](../mobile/proaktivni-klient-cache.md#symbol-d636b30f7b4108df). |
| <a id="symbol-6f0c686b68a17c67"></a>`SYMBOL-6f0c686b68a17c67` · 513 | `main.@group:4.@test:5.@when:1`, předpis `when` | [případ 7.18 `main.@group:4.@test:5`](#symbol-542867192afe9361) | Bez vstupů; zachytí volání `trezor.delete` s libovolným pojmenovaným `key`. |
| <a id="symbol-75ee500d05b86dd1"></a>`SYMBOL-75ee500d05b86dd1` · 514 | `main.@group:4.@test:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.18 `main.@group:4.@test:5`](#symbol-542867192afe9361) | Ignoruje vstup a asynchronně nic nevrátí. |
| <a id="symbol-27b8504f39ac0db5"></a>`SYMBOL-27b8504f39ac0db5` · 517–520 | `main.@group:4.@test:5.@addTearDown:1`, úklid `addTearDown` | [případ 7.18 `main.@group:4.@test:5`](#symbol-542867192afe9361) | Po případu nastaví `PizzaEffectReminderService.gatewayOverride = null` a zavolá `AsyncTtlCache.clear()`. |
| <a id="symbol-e0729d1dd0b04ce6"></a>`SYMBOL-e0729d1dd0b04ce6` · 402 | `main.@group:3.@test:3.@singleWhere:1`, predikát `singleWhere` | [případ 8.19 `main.@group:3.@test:3`](#symbol-c0476ed72a946d01) | Položka s `id` rovným proměnné cyklu. |
| <a id="symbol-236f66a45c444b69"></a>`SYMBOL-236f66a45c444b69` · 406 | `main.@group:3.@test:3.@where:1`, predikát `where` | [případ 8.19 `main.@group:3.@test:3`](#symbol-c0476ed72a946d01) | Položka s `id == 30`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „nesmí“ nebo „noc“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Soubor `notifikace_v1_2026_09_25_test.dart` má jiný SHA než zmrazený pin 23. 10.: podle rozdílu rozsahů přibyl 1 řádek uvnitř `main.@group:2.expectLateText` a 1 řádek uvnitř případu č. 11 tohoto modulu (na nynějších ř. 167 a 315 jsou komentáře „N10 kolo 2“ a „N10 kolo 3“). Čerstvé rozsahy identit od ř. 164 dál se proto od zmrazených liší a zmrazený rozsah je u nich uveden jako historie. Soubor `pizza_notifikace_2026_10_02_test.dart` má na disku konce řádků CRLF; rozdíl proti blobu HEAD je jen v koncích řádků a obsah se posuzuje po normalizaci. Přiřazení všech existujících identit k případům, pomocným definicím, registraci a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Dart soubory byly rozebrány vlastním statickým výčtem tokenů, ne Dart SDK. Produkční soubory (fronta a přesné budíky, pizza připomínky a text pizza notifikace, `NotificationService`, `UserSettingsService`, stránka notifikací, připomínky obnovy souhlasu, `BackgroundCgmService` včetně výpočtu rychlosti, pojistka sledování, predikce hypo, texty alarmů, denní připomínka dávky, náplň a jehla, centrum notifikací, obrazovka per, úklid účtu, model pozdního vzestupu) se zde nečetly; odkazy vedou na přijaté reference produkčního kódu. Případy, které za běhu testu čtou soubory v `lib/` jako text, popisuje stránka jen podle řetězců v testu; obsah těch souborů se tu neověřoval. Hodnoty produkčních konstant (ID notifikací, grace okno, meze stáří, lhůty) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
