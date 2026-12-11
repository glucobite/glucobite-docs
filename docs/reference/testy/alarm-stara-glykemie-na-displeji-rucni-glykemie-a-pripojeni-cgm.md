# Testy alarmů: stará glykémie na displeji, ruční glykémie v Deníku a připojení CGM

**Vlastník oblasti:** vývoj / testy oddělení zobrazovacího prahu stáří glykémie od alarmové cesty, prázdného stavu bez slibu hlídání, odstraněné predikční karty, odkazu na zdroje dat, ruční glykémie v Deníku a připojení CGM v průvodci.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru na disku | Řádky |
|---|---|---:|
| `mobile/test/presentation/dashboard/cgm_display_gate_does_not_touch_alarms_test.dart` | `4a3f156e09e25df7a1c601f7745755af4c51b95d75707d903c895f5cba46b523` | 147 |
| `mobile/test/presentation/dashboard/cgm_prediction_card_removed_test.dart` | `daf6f2d1705a4a2ebc95c7e31cb0618f251ae4c41e1fb41c85f493bc2f18e933` | 102 |
| `mobile/test/presentation/dashboard/cgm_too_old_neslibuje_hlidani_test.dart` | `871c3a51191643425eff6cbd80d55f1fb09e65ee8e439d45f861ceeb31d4d2b3` | 149 |
| `mobile/test/presentation/dashboard/cgm_value_too_old_test.dart` | `3efd8a91509f73d4a03415a80baa94063d70a1a856637d4b16452f3e5d39a932` | 259 |
| `mobile/test/presentation/notifications/data_sources_link_tile_test.dart` | `d0d809bfccef669cd4a36f8b695a36b784825dd886ca6c7b4b838f29344b2ad6` | 103 |
| `mobile/test/presentation/u3_rucni_glykemie_denik_2026_10_08_test.dart` | `b7c2e5ac10eb1e767c55bcf1db5645ad240fc37eb2741e6abe5437f7a0c435ae` | 339 |
| `mobile/test/presentation/wizard/wizard_v2_cgm_connect_test.dart` | `6aad19596eaba5a67d76cd57218ba393338c02f47081776f9aba4f7e5af98e33` | 138 |


[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Stáří CGM a zobrazení](../../technika/cgm-relace-start-a-stari.md) · [Deník: rozsahy a načítání](../../medicina/denik-rozsahy-a-nacitani.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md) · [Testy glykémie, statistik a hypo rizika](alarm-glykemie-statistiky-hypo-riziko-a-libre.md) · [Testy nočního vzorce, archivu a souhlasů](alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md) · [Testy výsledku upozornění, Nerušit a prioritního senzoru](alarm-vysledek-upozorneni-dnd-a-prioritni-senzor.md) · [Testy priority zdrojů, relace CGM a cooldownu trendu](alarm-priorita-zdroju-relace-cgm-a-cooldown-trendu.md) · [Testy přesných budíků, predikce hypo a notifikací](alarm-presne-budiky-predikce-hypo-a-notifikace.md)

Sedm mobilních testových modulů pokrývá oddělení zobrazovacího prahu stáří glykémie od alarmové cesty (hodnota, kterou karta nenakreslí, přesto projde vstupní branou alarmů; soubory alarmové cesty zobrazovací bránu neznají), kartu CGM, která hodnotu starší než hodinu nekreslí, prázdný stav, který neslibuje hlídání, odstraněnou kartu predikce, řádek „Zdroje dat“ bez přepínače, ruční glykémii v Deníku a připojení Dexcom a LibreLinkUp uvnitř průvodce. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 88 evidovaných identit: 33 terminálních test cases, 18 vlastních pomocných definic (třídy na oko, helpery a lokální funkce), 24 registračních kořenů (sedm `main`, jejich skupiny a lifecycle `setUp` a `tearDown`) a 13 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (na obrazovce s jednotkou `mmol/L` a desetinnou čárkou české lokalizace), stáří a časy jako `Duration` vůči skutečným hodinám `DateTime.now()` nebo vůči pevnému okamžiku `now` podle testu. Kontrastní poměr barev je bezrozměrný. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (vstupní brána `acceptAlarmReading`, texty souborů alarmové cesty, slib upozornění v prázdném stavu) stránka jen popisuje; prahy alarmů, zobrazovací práh stáří ani toleranci budoucího razítka nehodnotí.

- [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md) — zobrazovací práh stáří hodnoty a neznámé nebo budoucí razítko (moduly 1 a 4).
- [CALC-ALARM](../../medicina/alarmy.md) — vstupní brána alarmové cesty pro čtení, které se nezobrazí (modul 1); žádný test zde alarm nespouští ani nedoručuje.
- [CALC-HISTORY-FEED-STATE](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-feed-state) — viditelné položky Deníku, filtr typu a filtr poznámky u ruční glykémie (modul 6).

Případy, které kontrolují jen text zdrojových nebo překladových souborů, navigaci a texty dlaždice, dotaz DAO, text stavu odeslání, barvy tématu nebo připojovací krok průvodce, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých incidentů a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `cgm_display_gate_does_not_touch_alarms_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/cgm_display_gate_does_not_touch_alarms_test.dart`

Mobilní modul (změna z 10. 9. 2026) hlídá podle hlavičky, že skrytí čísla na obrazovce je změna zobrazení, ne rozhodování: alarmy (hypo, hyper, ztráta signálu) mají dál vyhodnocovat i čtení, které se na obrazovku nedostane. Hlavička to dokládá chováním (případ č. 1: táž hodnota, kterou karta nenakreslí, projde vstupní branou alarmové cesty) a strukturou (skupina „STRUKTURA“: soubory alarmové cesty jméno zobrazovací brány neobsahují). Testuje kartu [`CgmCombinedCard`](../mobile/prehled-cgm-a-graf.md#symbol-227185b0fded7d32) nad [`DashboardState`](../mobile/dashboard-udalosti-a-stav.md#symbol-d3033614a9234f10) ([`DashboardStatus`](../mobile/dashboard-udalosti-a-stav.md#symbol-e6fdfcd44ee5b144), [`GlucoseReading`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-22ffdf3bf8659ed4), [`GlucoseTrend`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-c56af903510c8e36)), vstupní bránu [`BackgroundCgmService.acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be) a jako text soubory alarmové cesty a soubor [`GlucoseDisplayGate`](../mobile/cgm-relace-start-a-stari.md#symbol-75d3ff316ac0c828) (`lib/core/constants/glucose_display_freshness.dart`). Komentář případu č. 1 odkazuje na vlastní kontrolu stáří a ztráty signálu v [`BackgroundCgmService.checkGlucoseAlarm`](../mobile/alarm-prah-a-opakovani.md#symbol-8cb0b93d9815dfe8); ta se zde nečetla ani nespouští. `SharedPreferences` jsou v paměti. Prahy alarmů ani zobrazovací práh stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-884b537a53d1350e"></a>
#### 1. Hodnotu, kterou karta nenakreslí, přesto přijme vstupní brána alarmové cesty

**ID:** `SYMBOL-884b537a53d1350e` · **Volání:** ř. 36 · **Callback:** `38–99` · **Původní název:** `🔴 hodnota, kterou karta ODMÍTNE nakreslit, přesto DOJDE alarmové cestě`

**Příprava:** Razítko `ts` = `DateTime.now()` minus 3 hodiny a hodnota `3.2` (komentář: hypoglykemická hodnota se starým razítkem). Karta [`CgmCombinedCard`](../mobile/prehled-cgm-a-graf.md#symbol-227185b0fded7d32) v `MaterialApp` s lokalitou `cs` nad stavem se `DashboardStatus.loaded`, `GlucoseReading(timestamp: ts, value: value)`, trendem `falling`, zdrojem `libre_api` a `hasAnyData` i `isDataStale` = `true`; `pumpWidget` a `pump`. Potom `SharedPreferences.getInstance()` a volání [`BackgroundCgmService.acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be) pro zdroj `libre_linkup` s razítkem `ts` a pro zdroj `dexcom_share` s razítkem `DateTime.now()`.

**Požadovaný assert contract:** Text `3,2` na obrazovce není (`findsNothing`; důvod: nad hodinu se číslo nekreslí). `acceptAlarmReading` pro `libre_linkup` s razítkem `ts` vrátí `true` (důvod aserce: skrytí čísla nesmí zabránit, aby se čtení dostalo k vyhodnocení prahů). `acceptAlarmReading` pro `dexcom_share` s čerstvým razítkem vrátí také `true` (komentář: brána je podle zdroje).

**Meze:** Případ dokládá jen vstupní bránu `acceptAlarmReading`; prahy, ztrátu signálu ani kontrolu stáří v [`BackgroundCgmService.checkGlucoseAlarm`](../mobile/alarm-prah-a-opakovani.md#symbol-8cb0b93d9815dfe8) nespouští a alarm se nedoručuje. Zdroj karty (`libre_api`) a zdroj brány (`libre_linkup`) se liší; komentář mluví o téže hodnotě, bráně ale test předává jen razítko. Že se číslo nekreslí kvůli stáří, je předpoklad; jinou příčinu případ nevylučuje. Komentář odkazuje na `cgm_alarm_multisource_test.dart`; zde nečteno. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-5772cb300090a77b"></a>
#### 2. Soubor alarmové cesty neobsahuje jméno zobrazovací brány

**ID:** `SYMBOL-5772cb300090a77b` · **Volání:** ř. 120 · **Callback:** `120–132` · **Skupina:** [`main.@group:1`](#symbol-3c92680b5d39c5a6) · **Původní název:** `$path ⛔ nesahá na zobrazovací práh`

**Příprava:** Registrace ve smyčce `for (final path in alarmPath)` vytvoří jeden případ pro každou z 5 cest seznamu skupiny `alarmPath` (`background_cgm_service.dart`, `hypo_prediction_alert.dart`, `background_monitor_watchdog.dart`, `libre_link_up_service.dart` a `dexcom_share_service.dart` v `lib/core/services/`). Případ otevře `File(path)` a přečte text.

**Požadovaný assert contract:** `existsSync()` je `true` (důvod: soubor alarmové cesty zmizel?). Pro každé jméno seznamu `forbidden` (3 jména: `GlucoseDisplayGate`, `glucose_display_freshness`, `kGlucoseDisplayMaxAge`) je `src.contains(needle)` `false` (důvod: zobrazení a rozhodování musí zůstat oddělené).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Hledá se i v komentářích (komentář skupiny: kód i zmínka). Cesta je relativní, takže případ předpokládá běh z adresáře `mobile`. Jiné soubory alarmové cesty než těchto 5 test nehlídá. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-028bbf2b8c9a6ba1"></a>
#### 3. Soubor zobrazovacího prahu jmenuje alarmovou funkci a obsahuje 60

**ID:** `SYMBOL-028bbf2b8c9a6ba1` · **Volání:** ř. 135 · **Callback:** `135–145` · **Skupina:** [`main.@group:1`](#symbol-3c92680b5d39c5a6) · **Původní název:** `⭐ zobrazovací práh sám sebe označuje jako JEN zobrazení`

**Příprava:** Přečte text `lib/core/constants/glucose_display_freshness.dart` (komentář: kdyby někdo soubor zobecnil, tato kotva padne dřív, než se přilepí na alarmy).

**Požadovaný assert contract:** `src.contains('checkGlucoseAlarm')` je `true` (důvod: hlavička musí pojmenovat, kudy jdou alarmy) a `src.contains('60')` je `true` (důvod: práh 60 minut musí být v souboru dohledatelný).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Podřetězec `60` může stát kdekoli v souboru a jméno `checkGlucoseAlarm` také; umístění v hlavičce ani to, že jde o práh v minutách, test nekontroluje. Název („označuje jako JEN zobrazení“) je širší než aserce: slovo o zobrazení se nehledá. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-d8e1844f835f1b5a"></a>
#### `main`

**ID:** `SYMBOL-d8e1844f835f1b5a` · **Umístění:** `29–147` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp`, 1 skupinu a 1 případ na nejvyšší úrovni; volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`.

<a id="symbol-303d3bfc5d31c2a9"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-303d3bfc5d31c2a9` · **Volání:** ř. 32 · **Umístění:** `32–34` · **Role:** registrační kořen

Lifecycle před každým případem: `SharedPreferences.setMockInitialValues` s prázdnou mapou.

<a id="symbol-3c92680b5d39c5a6"></a>
#### `main.@group:1`

**ID:** `SYMBOL-3c92680b5d39c5a6` · **Volání:** ř. 101 · **Umístění:** `101–146` · **Role:** registrační kořen

Skupina `⭐ STRUKTURA: alarmová cesta zobrazovací bránu vůbec nezná` registruje 2 případy (č. 2, 3). Konstanty skupiny: seznam `forbidden` (3 jména zobrazovací brány; komentář: v alarmových souborech se nemají vyskytovat ani v komentáři) a seznam `alarmPath` (5 cest). Případ č. 2 se registruje ve smyčce přes `alarmPath`, takže za běhu vzniká jedna instance na cestu.

## Modul 2: `cgm_prediction_card_removed_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/cgm_prediction_card_removed_test.dart`

Mobilní modul (7. 9. 2026, výslovný pokyn majitele) hlídá, že karta predikce „~X za 30 min“ nad grafem zůstane smazaná. Podle hlavičky se trend počítal ze 2 bodů a výsledek se ořezával `clamp(1.5, 25.0)`, takže při prudkém pádu ukázal místo „mimo rozsah“ uvěřitelné „~1.5 za 30 min“. Zároveň hlídá opak: predikční notifikace „hrozí hypo“ (id 31, [`HypoPredictionAlert`](../mobile/predikce-hypo-renderer.md#symbol-ae29895b06898f45)) je podle hlavičky jiná věc a nesmí zmizet spolu s kartou. Všechny případy čtou jako text `lib/presentation/pages/dashboard/dashboard_page.dart` nebo `lib/core/services/hypo_prediction_alert.dart` (cesty relativní k pracovnímu adresáři); obrazovku ani notifikaci nespouštějí. Komentáře uvádějí rozhodnutí majitele ze 7. 9. a 11. 9. 2026; jde o historii.

### Dohledatelné test cases

<a id="symbol-4e060f7cca17baec"></a>
#### 1. Karta „~X za 30 min“ se na hlavní obrazovku nevrátí

**ID:** `SYMBOL-4e060f7cca17baec` · **Volání:** ř. 23 · **Callback:** `23–38` · **Původní název:** `⛔ karta „~X za 30 min" se nesmí vrátit na hlavní obrazovku`

**Příprava:** Přečte text `dashboard_page.dart` (proměnná `dashboard` z `main`).

**Požadovaný assert contract:** `dashboard.existsSync()` je `true`. Text neobsahuje `class _CgmPredictionText` ani `_CgmPredictionText(` (důvody: widget karty je smazaný a nesmí se na dashboardu instancovat) ani `clamp(1.5, 25.0)` (důvod: ořez predikce vyráběl fabulaci).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Hledané tvary jsou podle komentáře zvolené tak, aby se nekryly s poznámkou o smazání karty, která jméno `_CgmPredictionText` obsahovat smí; `contains` prochází celý text včetně komentářů. Kartu ani obrazovku test nevykresluje. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-3b31066a2f7ae385"></a>
#### 2. Dlaždice „~10 min“ a „~15 min“ ani jejich funkce se nevrátí

**ID:** `SYMBOL-3b31066a2f7ae385` · **Volání:** ř. 40 · **Callback:** `40–65` · **Původní název:** `⛔ dlaždice „~10 min" / „~15 min" se nesmí vrátit`

**Příprava:** Přečte text `dashboard_page.dart`. Komentář cituje další pokyn majitele téhož dne (dlaždice smazat, vrátit až s funkčním Modelem A) a uvádí, že šlo o další podlahu téže veličiny (2,0 zde, 1,5 na kartě, 2,2 v notifikaci).

**Požadovaný assert contract:** Text neobsahuje `label: '~10 min'`, `label: '~15 min'`, `static double _predict(` ani `static Color _predColor(` (důvody: dlaždice krátkodobé predikce je smazaná, extrapolace je pryč i jako funkce, barvení nemá co barvit).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Podle komentáře se hledají tvary, které v komentáři souboru nejsou (`label: …` a hlavička funkce), protože prosté `~10 min` cituje komentář. Hodnoty podlah predikce uvádí jen komentář a nehodnotí se. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-f8883997e47ad5b8"></a>
#### 3. Naměřená rychlost „Δ/min“ zmizela s celým blokem

**ID:** `SYMBOL-f8883997e47ad5b8` · **Volání:** ř. 67 · **Callback:** `67–94` · **Původní název:** `⛔ 11. 9. 2026: pryč i NAMĚŘENÁ rychlost „Δ/min" — celý blok`

**Příprava:** Přečte text `dashboard_page.dart`. Komentář popisuje změnu očekávání: 7. 9. test tvrdil, že naměřená rychlost zůstává, a 11. 9. 2026 majitel rozhodl smazat celý blok, protože ho nepoužívá.

**Požadovaný assert contract:** Text neobsahuje `label: 'Δ/min'`, `static double _calculateRate(`, `class _CompactStatsRow` ani `_CompactStatsRow(` (důvody: dlaždice měla zmizet, výpočet už nemá pro koho počítat, celý blok „Quick stats“ je pryč).

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Odůvodnění rozhodnutí a pravidlo o nečteném prvku jsou historie z komentáře. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

<a id="symbol-afcd264400f55445"></a>
#### 4. Soubor predikční notifikace hypo existuje a obsahuje slovo class

**ID:** `SYMBOL-afcd264400f55445` · **Volání:** ř. 96 · **Callback:** `96–101` · **Původní název:** `⭐ predikční NOTIFIKACE hypo (id 31) zůstává — je to JINÁ věc`

**Příprava:** Bez přípravy; proměnná `hypoAlert` z `main`.

**Požadovaný assert contract:** `hypoAlert.existsSync()` je `true` (důvod: smazání karty se nesmí přelít na alarmovou cestu) a text souboru obsahuje podřetězec `class`.

**Meze:** Název („predikční NOTIFIKACE hypo (id 31) zůstává“) je širší než aserce: ID 31, třídu [`HypoPredictionAlert`](../mobile/predikce-hypo-renderer.md#symbol-ae29895b06898f45) ani doručení notifikace test nekontroluje; stačí existence souboru a slovo `class` kdekoli v textu. Alarmovou cestu případ jen popisuje. Vazba: bez CALC karty (případ kontroluje jen text zdroje).

### Vlastní pomocné definice a lifecycle

<a id="symbol-c50f4a0ea2596028"></a>
#### `main`

**ID:** `SYMBOL-c50f4a0ea2596028` · **Umístění:** `18–102` · **Role:** registrační kořen

Lokální `void main()` registruje 4 případy na nejvyšší úrovni; volajícím je testovací framework. Proměnné `main`: `dashboard` = `File('lib/presentation/pages/dashboard/dashboard_page.dart')` a `hypoAlert` = `File('lib/core/services/hypo_prediction_alert.dart')`; cesty jsou relativní k pracovnímu adresáři.

## Modul 3: `cgm_too_old_neslibuje_hlidani_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/cgm_too_old_neslibuje_hlidani_test.dart`

Mobilní modul (nález majitele 10. 9. 2026) hlídá, co prázdný stav „stará glykémie“ slibuje: věta pod klíčem `cgmTooOldAlarmsNote` nesmí tvrdit, že upozornění běží dál, když nejsou hodnoty k vyhodnocení. Hlavička cituje původní větu „Upozornění na nízkou a vysokou glykémii běží dál.“ a pravidlo, že falešný pocit hlídání je horší než přiznané „nehlídám“; GlucoBite je podle hlavičky doplněk a při chybějících datech nese bezpečnost nativní aplikace senzoru. Modul čte překladové soubory `lib/l10n/app_$locale.arb` pro jazyky `cs`, `en` a `sk` jako JSON přes `_arb` a `_klic`; aplikaci ani obrazovku nespouští. Podle hlavičky technický běh alarmů hlídá `cgm_display_gate_does_not_touch_alarms_test.dart`; vykreslenou českou větu kontroluje `cgm_value_too_old_test.dart`. Produkční použití klíče se zde nečetlo.

### Dohledatelné test cases

<a id="symbol-f8ea249837f468d5"></a>
#### 1. Věta prázdného stavu neslibuje, že upozornění dál fungují

**ID:** `SYMBOL-f8ea249837f468d5` · **Volání:** ř. 88 · **Callback:** `88–102` · **Skupina:** [`main.@group:1`](#symbol-5e18b7c6310c1a28) · **Původní název:** `$jazyk — ⛔ neslibuje, že upozornění dál fungují`

**Příprava:** Registrace ve smyčce `for (final jazyk in jazyky)` vytvoří jeden případ pro každý jazyk seznamu `jazyky`. Hodnota klíče `cgmTooOldAlarmsNote` přes `_klic`, převedená na malá písmena.

**Požadovaný assert contract:** Seznam frází ze seznamu skupiny `zakazane`, které věta obsahuje (`contains`), je prázdný (18 frází v češtině, slovenštině a angličtině, mimo jiné `běží dál`, `hlídáme`, `keep running` a `still monitoring`; důvod: v tu chvíli nejsou hodnoty, které by šlo vyhodnotit).

**Meze:** Kontroluje jen text překladů, ne vykreslení ani alarm. Seznam podle dokumentačního komentáře nepokrývá všechna uklidňující slova; jinou formulaci slibu test nezachytí. Věta se porovnává s celým seznamem, nejen s frázemi svého jazyka. Vazba: bez CALC karty (případ kontroluje jen text překladových souborů).

<a id="symbol-08fd20144c8a3d6a"></a>
#### 2. Věta pošle člověka k aplikaci senzoru

**ID:** `SYMBOL-08fd20144c8a3d6a` · **Volání:** ř. 104 · **Callback:** `104–117` · **Skupina:** [`main.@group:1`](#symbol-5e18b7c6310c1a28) · **Původní název:** `$jazyk — ⭐ pošle člověka k appce senzoru`

**Příprava:** Ve smyčce přes `jazyky` jeden případ na jazyk; hodnota `cgmTooOldAlarmsNote` malými písmeny.

**Požadovaný assert contract:** Věta obsahuje `senzor` nebo `sensor` (důvod: bezpečnost při chybějících datech nese nativní aplikace senzoru).

**Meze:** Stačí výskyt podřetězce; že věta na aplikaci senzoru opravdu odkazuje, test nekontroluje. Vazba: bez CALC karty (případ kontroluje jen text překladových souborů).

<a id="symbol-53fc5382f7bf961f"></a>
#### 3. Věta přizná, že upozornit neumíme

**ID:** `SYMBOL-53fc5382f7bf961f` · **Volání:** ř. 119 · **Callback:** `119–135` · **Skupina:** [`main.@group:1`](#symbol-5e18b7c6310c1a28) · **Původní název:** `$jazyk — ⭐ přizná, že upozornit NEUMÍME`

**Příprava:** Ve smyčce přes `jazyky` jeden případ na jazyk; hodnota `cgmTooOldAlarmsNote` malými písmeny a lokální seznam `zapory`.

**Požadovaný assert contract:** Věta obsahuje aspoň jeden z 6 záporů seznamu `zapory` (`neumíme`, `neumime`, `nevieme`, `cannot`, `can not`, `can't`; důvod: přiznaná mezera brání spolehnout se na ochranu, která neexistuje).

**Meze:** Stačí výskyt podřetězce; zda se zápor týká právě schopnosti upozornit, test nekontroluje. Vazba: bez CALC karty (případ kontroluje jen text překladových souborů).

<a id="symbol-af1d1f54c2e53e4a"></a>
#### 4. Jazyky mají vlastní, navzájem různé věty

**ID:** `SYMBOL-af1d1f54c2e53e4a` · **Volání:** ř. 138 · **Callback:** `138–147` · **Skupina:** [`main.@group:1`](#symbol-5e18b7c6310c1a28) · **Původní název:** `⭐ všechny tři jazyky mají svoji vlastní větu (⛔ žádná kopie)`

**Příprava:** Mapa `vety` z každého jazyka seznamu `jazyky` na hodnotu `cgmTooOldAlarmsNote`; registruje se jednou, mimo smyčku.

**Požadovaný assert contract:** Množina hodnot má velikost 3 (důvod: shodné věty ukazují na kopii).

**Meze:** Nekontroluje, že věta je ve správném jazyce, jen že se hodnoty liší (komentář: levná pojistka proti zkopírované češtině). Vazba: bez CALC karty (případ kontroluje jen text překladových souborů).

### Vlastní pomocné definice a lifecycle

<a id="symbol-77b801ac22a04eeb"></a>
#### `_arb`

**ID:** `SYMBOL-77b801ac22a04eeb` · **Umístění:** `40–55` · **Role:** pomocná definice

Helper nejvyšší úrovně; rozsah začíná dokumentačním komentářem (ř. 40), definice je od ř. 41. Dokumentační komentář: cesta k překladům, aby test běžel z libovolného pracovního adresáře. Od `Directory.current` hledá soubor `lib/l10n/app_$locale.arb` nejvýše v 6 adresářích (aktuální a až 5 nadřazených) a vrátí první existující; v kořeni skončí dřív. Když soubor nenajde, zavolá `fail` (komentář: nedostupný soubor není důkaz, že je vše v pořádku). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`_klic`](#symbol-6f8872ea6b95e50b).

<a id="symbol-6f8872ea6b95e50b"></a>
#### `_klic`

**ID:** `SYMBOL-6f8872ea6b95e50b` · **Umístění:** `57–66` · **Role:** pomocná definice

Helper nejvyšší úrovně: dekóduje JSON souboru z `_arb(locale)` jako mapu, přes `expect` ověří, že hodnota klíče je typu `String` (důvod: klíč chybí nebo není text), a vrátí ji. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-556469b5992c2d9a"></a>
#### `main`

**ID:** `SYMBOL-556469b5992c2d9a` · **Umístění:** `68–149` · **Role:** registrační kořen

Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework. Konstanta `jazyky` = `['cs', 'en', 'sk']`.

<a id="symbol-5e18b7c6310c1a28"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5e18b7c6310c1a28` · **Volání:** ř. 71 · **Umístění:** `71–148` · **Role:** registrační kořen

Skupina `🔴 prázdný stav „stará glykémie" NESMÍ slibovat hlídání` registruje 4 případy (č. 1, 2, 3, 4). Konstanta skupiny `zakazane` (18 frází; dokumentační komentář: přesně tvary, které v textu opravdu byly, a jejich nejbližší příbuzní). Případy č. 1, 2, 3 se registrují ve smyčce přes `jazyky`, takže za běhu vzniká jedna instance na jazyk.

## Modul 4: `cgm_value_too_old_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/cgm_value_too_old_test.dart`

Mobilní modul (incident 10. 9. 2026) hlídá, že hodnota starší než hodinu se na kartě [`CgmCombinedCard`](../mobile/prehled-cgm-a-graf.md#symbol-227185b0fded7d32) nekreslí jako číslo. Podle hlavičky po výpadku Dexcom Share aplikace podle preference zdroje přešla na Libre, které asi 14 dní neměřilo, a na Přehledu svítilo velké zelené `4.7 →`; pravidlo hlavičky zní, že u aplikace pro DM1 nestačí, aby obrazovka neříkala nepravdu, nesmí se dát přehlédnout. Testuje se vykreslená karta (`_host` nad [`DashboardState`](../mobile/dashboard-udalosti-a-stav.md#symbol-d3033614a9234f10) z `_stateWithAge`) a čisté funkce [`GlucoseDisplayGate.isDisplayable`](../mobile/cgm-relace-start-a-stari.md#symbol-d399cf8f9c2c9834) a [`GlucoseDisplayGate.age`](../mobile/cgm-relace-start-a-stari.md#symbol-c572cc0246008cd1) ([`GlucoseDisplayGate`](../mobile/cgm-relace-start-a-stari.md#symbol-75d3ff316ac0c828)). Texty na obrazovce jsou české (vykání). Celou třídu chyby „slib hlídání v prázdném stavu“ ve všech jazycích podle komentáře hlídá `cgm_too_old_neslibuje_hlidani_test.dart`. Zobrazovací práh stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-d984ee46f8a16156"></a>
#### 1. Hodnota stará 59 minut se kreslí

**ID:** `SYMBOL-d984ee46f8a16156` · **Volání:** ř. 66 · **Callback:** `66–78` · **Skupina:** [`main.@group:1`](#symbol-b78cb7ec18aad4c4) · **Původní název:** `59 min stará hodnota SE KRESLÍ`

**Příprava:** `_host(_stateWithAge(value: 4.7, age: 59 min))`, `pumpWidget` a `pump`.

**Požadovaný assert contract:** Text `4,7` je na obrazovce právě jednou (`findsOneWidget`; důvod: 59 min je pod prahem a číslo musí zůstat).

**Meze:** Stáří se počítá od `DateTime.now()` při sestavení stavu; přesnou hranici test na obrazovce nezkouší (vysvětluje komentář před případem č. 3). Šipku trendu nekontroluje. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-8ce8db9dab2d21db"></a>
#### 2. Hodnota stará 61 minut se nekreslí, ani šipka trendu

**ID:** `SYMBOL-8ce8db9dab2d21db` · **Volání:** ř. 80 · **Callback:** `81–107` · **Skupina:** [`main.@group:1`](#symbol-b78cb7ec18aad4c4) · **Původní název:** `61 min stará hodnota ⛔ NENÍ na obrazovce (ani šipka trendu)`

**Příprava:** `_host(_stateWithAge(value: 4.7, age: 61 min))`, `pumpWidget` a `pump`.

**Požadovaný assert contract:** Text `4,7` na obrazovce není (důvod: nad hodinu se číslo nekreslí). Pro každou z 5 šipek seznamu (`→`, `↗`, `↑`, `↘`, `↓`) platí `findsNothing` (důvod: nad prahem ani šipka trendu). Texty `Nemáme aktuální glykémii` a `Zkontrolujte senzor a přihlášení ke službě CGM.` jsou každý právě jednou.

**Meze:** Hledá se přesná shoda textu widgetu; číslo nebo šipku uvnitř delšího textu aserce nezachytí. Jiné šipky než uvedené test nehledá. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-43978ed8202d22ee"></a>
#### 3. Hranice na sekundu: 60:00 se kreslí, 60:01 už ne

**ID:** `SYMBOL-43978ed8202d22ee` · **Volání:** ř. 114 · **Callback:** `114–131` · **Skupina:** [`main.@group:1`](#symbol-b78cb7ec18aad4c4) · **Původní název:** `hranice na vteřinu: 60:00 kreslit, 60:01 už ⛔ ne`

**Příprava:** `now` = 10. 9. 2026 12:00; [`GlucoseDisplayGate.isDisplayable`](../mobile/cgm-relace-start-a-stari.md#symbol-d399cf8f9c2c9834) s razítkem `now` minus 60 min a `now` minus 60 min 1 s, vždy s argumentem `now: now`.

**Požadovaný assert contract:** Pro 60 min vrátí `true` (důvod: práh je „starší než hodinu“, rovných 60 min ještě projde); pro 60 min 1 s vrátí `false`.

**Meze:** Čistá funkce s dosazeným časem; komentář (ř. 109–113) vysvětluje, proč se přesná hranice netestuje na vykreslené obrazovce. Budoucí razítko tento případ nezkouší. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-9ef249f3ca7701a4"></a>
#### 4. Hodnota stará 59 min 30 s se kreslí

**ID:** `SYMBOL-9ef249f3ca7701a4` · **Volání:** ř. 133 · **Callback:** `133–144` · **Skupina:** [`main.@group:1`](#symbol-b78cb7ec18aad4c4) · **Původní název:** `59 min 30 s SE KRESLÍ (těsně pod prahem)`

**Příprava:** `_host(_stateWithAge(value: 8.3, age: 59 min 30 s))`, `pumpWidget` a `pump`.

**Požadovaný assert contract:** Text `8,3` je na obrazovce právě jednou.

**Meze:** Rezerva proti hranici je 30 s; skutečné stáří při vykreslení závisí na hodinách testu. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-70ef9b135ca9171c"></a>
#### 5. Chybějící razítko se nekreslí a jeho stáří je neznámé

**ID:** `SYMBOL-70ef9b135ca9171c` · **Volání:** ř. 148 · **Callback:** `148–160` · **Skupina:** [`main.@group:2`](#symbol-7a33d79732987834) · **Původní název:** `razítko chybí (null) ⇒ ⛔ nekreslit`

**Příprava:** Bez přípravy; volání s `null`.

**Požadovaný assert contract:** `GlucoseDisplayGate.isDisplayable(null)` je `false` (důvod: chybějící údaj nesmí vypadat jako „v pořádku“) a `GlucoseDisplayGate.age(null)` je `null` (důvod: neznámé stáří není nula).

**Meze:** Jen čisté funkce [`GlucoseDisplayGate.isDisplayable`](../mobile/cgm-relace-start-a-stari.md#symbol-d399cf8f9c2c9834) a [`GlucoseDisplayGate.age`](../mobile/cgm-relace-start-a-stari.md#symbol-c572cc0246008cd1), bez obrazovky. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-d02cc343971da681"></a>
#### 6. Razítko daleko v budoucnosti se nekreslí, drobné rozjetí hodin ano

**ID:** `SYMBOL-d02cc343971da681` · **Volání:** ř. 162 · **Callback:** `162–180` · **Skupina:** [`main.@group:2`](#symbol-7a33d79732987834) · **Původní název:** `razítko divoce z budoucnosti (rozbité hodiny) ⇒ ⛔ nekreslit`

**Příprava:** `now` = 10. 9. 2026 12:00; [`GlucoseDisplayGate.isDisplayable`](../mobile/cgm-relace-start-a-stari.md#symbol-d399cf8f9c2c9834) s razítky `now` + 3 h a `now` + 2 min.

**Požadovaný assert contract:** Pro +3 h vrátí `false`; pro +2 min vrátí `true` (komentář: drobné rozjetí hodin telefonu a serveru je běžný provoz a čerstvou hodnotu kvůli němu neschováváme).

**Meze:** Mez tolerance budoucího razítka test neuvádí ani nezkouší na hranici. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-135037c0e8ea0300"></a>
#### 7. Razítko z epochy se nekreslí jako číslo

**ID:** `SYMBOL-135037c0e8ea0300` · **Volání:** ř. 182 · **Callback:** `183–196` · **Skupina:** [`main.@group:2`](#symbol-7a33d79732987834) · **Původní název:** `razítko z epochy (sentinel „nevíme") ⇒ ⛔ žádné číslo`

**Příprava:** `_host(_stateWithAge(value: 5.5, age: Duration.zero, timestamp: DateTime.fromMillisecondsSinceEpoch(0)))`, `pumpWidget` a `pump`.

**Požadovaný assert contract:** Text `5,5` na obrazovce není a text `Nemáme aktuální glykémii` je právě jednou.

**Meze:** Název označuje epochu za sentinel „nevíme“; zda ji karta rozpozná jako sentinel, nebo jen jako velmi staré razítko, test nerozlišuje. Příznak `isDataStale` je zde `false`, protože `age` je `Duration.zero`. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

<a id="symbol-0fd7801878e22d87"></a>
#### 8. Reálný případ z 10. 9. 2026: Libre API, stáří 19987 min, přechod z Dexcomu

**ID:** `SYMBOL-0fd7801878e22d87` · **Volání:** ř. 199 · **Callback:** `201–258` · **Původní název:** `🔴 REÁLNÝ PŘÍPAD 10. 9. 2026: Libre API, 19987 min, fallback z Dexcomu ⇒ řetězec „4.7" NENÍ nikde na obrazovce`

**Příprava:** `_host(_stateWithAge(value: 4.7, age: 19987 min, source: libre_api, fellBack: true, fellBackFrom: Dexcom))` (komentář: asi 13,9 dne), `pumpWidget` a `pump`.

**Požadovaný assert contract:** Text `4,7` na obrazovce není (komentář: to, co majitel viděl na telefonu). Každý z textů je právě jednou: `Nemáme aktuální glykémii`, `Poslední hodnota: před 13 dny · Libre API`, `Číslo neukazujeme — za tu dobu se glykémie mohla úplně změnit.`, `Bez hodnot ze senzoru na nízkou ani vysokou glykémii upozornit neumíme. Spolehněte se na aplikaci senzoru a její alarmy.` a `Dexcom nyní neměří — zobrazená hodnota je z druhého senzoru.`

**Meze:** Platí kód (FIND-D3-1520): název a hlavička modulu mluví o řetězci „4.7“ s desetinnou tečkou, který nikde na obrazovce není; kód hledá jen widget s přesným textem `4,7`. Komentář (ř. 226–245) popisuje dřívější obrácenou úvahu o větě „běží dál“ a její opravu; jde o historii. Alarm se nespouští. Vazba: [CALC-CGM-DISPLAY-FRESHNESS](../../technika/cgm-relace-start-a-stari.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-886e3d0fb4199fd3"></a>
#### `_host`

**ID:** `SYMBOL-886e3d0fb4199fd3` · **Umístění:** `33–39` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce); rozsah začíná dokumentačním komentářem (ř. 33), definice je od ř. 34. Dokumentační komentář: karta zabalená do minimálního `MaterialApp` s lokalizací (projekt vyká, čeština). Vrací `MaterialApp` s lokalitou `cs`, delegáty `AppLocalizations` a `Scaffold` s [`CgmCombinedCard`](../mobile/prehled-cgm-a-graf.md#symbol-227185b0fded7d32) nad předaným stavem. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 4, 7, 8).

<a id="symbol-e58c97101455c028"></a>
#### `_stateWithAge`

**ID:** `SYMBOL-e58c97101455c028` · **Umístění:** `41–62` · **Role:** pomocná definice

Helper nejvyšší úrovně: sestaví [`DashboardState`](../mobile/dashboard-udalosti-a-stav.md#symbol-d3033614a9234f10) se stavem `DashboardStatus.loaded`, hodnotou [`GlucoseReading`](../mobile/synteticky-cgm-a-sdilene-typy.md#symbol-22ffdf3bf8659ed4) s razítkem `timestamp`, nebo `DateTime.now()` minus `age`, trendem `GlucoseTrend.rising` (komentář: schválně nenulový, protože skryté číslo s viditelnou šipkou by pořád tvrdilo „právě teď stoupá“), zdrojem `source` (výchozí `libre_api`), `hasAnyData: true`, `isDataStale` = `age` větší než 15 min a příznaky `cgmPreferenceFellBack` a `cgmPreferenceFellBackFrom`. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 4, 7, 8).

<a id="symbol-22a3687faf880154"></a>
#### `main`

**ID:** `SYMBOL-22a3687faf880154` · **Umístění:** `64–259` · **Role:** registrační kořen

Lokální `void main()` registruje 2 skupiny a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-b78cb7ec18aad4c4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b78cb7ec18aad4c4` · **Volání:** ř. 65 · **Umístění:** `65–145` · **Role:** registrační kořen

Skupina `⭐ práh 60 minut — hranice se testuje z OBOU stran` registruje 4 případy (č. 1, 2, 3, 4). Komentář před případem č. 3 (ř. 109–113) vysvětluje, proč se přesná hranice testuje na čisté funkci.

<a id="symbol-7a33d79732987834"></a>
#### `main.@group:2`

**ID:** `SYMBOL-7a33d79732987834` · **Volání:** ř. 147 · **Umístění:** `147–197` · **Role:** registrační kořen

Skupina `⚠️ FAIL-SAFE: neznámé stáří se chová jako STARÉ` registruje 3 případy (č. 5, 6, 7).

## Modul 5: `data_sources_link_tile_test.dart`

**Zdroj:** `mobile/test/presentation/notifications/data_sources_link_tile_test.dart`

Mobilní modul (M-09, 10. 9. 2026) testuje řádek „Zdroje dat“ na stránce Notifikace, widget [`DataSourcesLinkTile`](../mobile/cgm-relace-start-a-stari.md#symbol-3ab2e4ce280205f7) ([`DataSourcesLinkTile.build`](../mobile/cgm-relace-start-a-stari.md#symbol-8b972a8878e21608)). Podle hlavičky hlídá navigaci do Health hubu (`/health-hub`, táž routa jako z Menu) a to, že řádek nic nepřepíná: pravda o hlídaných zdrojích je `intent` na serveru a druhý přepínač by podle hlavičky znamenal opakování resetu prahů alarmů (M3-003). Testuje se samostatný widget v `MaterialApp.router` s `GoRouter` z `_app`, ne celá `NotificationsPage` (podle hlavičky vyžaduje služby v GetIt a `SettingsCubit`). Prahy alarmů modul nemění ani nehodnotí.

### Dohledatelné test cases

<a id="symbol-0f4970b90e98499d"></a>
#### 1. Routa dlaždice je táž jako z Menu

**ID:** `SYMBOL-0f4970b90e98499d` · **Volání:** ř. 53 · **Callback:** `53–55` · **Původní název:** `routa je táž jako z Menu (/health-hub)`

**Příprava:** Bez vykreslení; `tester` se nepoužívá.

**Požadovaný assert contract:** `DataSourcesLinkTile.route` je `/health-hub`.

**Meze:** Porovnává jen s literálem; routu Menu test nečte. Vazba: bez CALC karty (navigace a texty dlaždice; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d87265a214e918b1"></a>
#### 2. Dlaždice ukazuje titulek, podtitulek a šipku (čeština, vykání)

**ID:** `SYMBOL-d87265a214e918b1` · **Volání:** ř. 57 · **Callback:** `57–70` · **Původní název:** `ukazuje titulek i podtitulek (CS, vykání)`

**Příprava:** `pumpWidget(_app())` (lokalita `cs`) a `pumpAndSettle`.

**Požadovaný assert contract:** Text `Zdroje dat`, podtitulek `Které zdroje hlídáme a upozorňujeme na jejich výpadky, nastavíte v Menu → Zdraví & wearables.` a ikona `Icons.chevron_right` jsou každý právě jednou.

**Meze:** Vykání se kontroluje jen přesnou shodou textu. Vazba: bez CALC karty (navigace a texty dlaždice; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-17d3ea8e3b09e14e"></a>
#### 3. Klepnutí naviguje do Health hubu

**ID:** `SYMBOL-17d3ea8e3b09e14e` · **Volání:** ř. 72 · **Callback:** `72–80` · **Původní název:** `⭐ klepnutí NAVIGUJE do Health hubu`

**Příprava:** `_app()` a `pumpAndSettle`; `tap` na `find.byType(DataSourcesLinkTile)` a znovu `pumpAndSettle`.

**Požadovaný assert contract:** Text `HUB` (stránka na oko pro routu `DataSourcesLinkTile.route`) je právě jednou.

**Meze:** Cíl je zástupná stránka testu, ne skutečná `HealthHubPage`. Vazba: bez CALC karty (navigace a texty dlaždice; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-eb7447a849b0d03c"></a>
#### 4. Dlaždice nic nepřepíná

**ID:** `SYMBOL-eb7447a849b0d03c` · **Volání:** ř. 82 · **Callback:** `83–91` · **Původní název:** `🔴 ⛔ NIC nepřepíná — žádný Switch, žádný SwitchListTile`

**Příprava:** `_app()` a `pumpAndSettle`.

**Požadovaný assert contract:** `Switch`, `SwitchListTile` ani `Checkbox` ve stromu nejsou; `ListTile` je právě jeden.

**Meze:** Kontroluje strom jen této testovací stránky; stránku Notifikace ani `intent` na serveru nespouští. Vazba: bez CALC karty (navigace a texty dlaždice; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-0026524d9169ae77"></a>
#### 5. Anglický a slovenský překlad existuje

**ID:** `SYMBOL-0026524d9169ae77` · **Volání:** ř. 93 · **Callback:** `94–102` · **Původní název:** `EN a SK překlady existují (ne fallback na klíč)`

**Příprava:** `_app(locale: en)` a `pumpAndSettle`; potom `_app(locale: sk)` a `pumpAndSettle`.

**Požadovaný assert contract:** Pro `en` je text `Data sources` právě jednou; pro `sk` je text `Zdroje dát` právě jednou.

**Meze:** Podtitulek v angličtině a slovenštině test nekontroluje. Vazba: bez CALC karty (navigace a texty dlaždice; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-5d9369d910c9b7b4"></a>
#### `_app`

**ID:** `SYMBOL-5d9369d910c9b7b4` · **Umístění:** `20–50` · **Role:** pomocná definice

Helper nejvyšší úrovně: sestaví `GoRouter` s počáteční routou `/notifications` (`Scaffold` se `ListView`, v němž je jediná [`DataSourcesLinkTile`](../mobile/cgm-relace-start-a-stari.md#symbol-3ab2e4ce280205f7)) a routou `DataSourcesLinkTile.route` (stránka na oko s textem `HUB`); vrátí `MaterialApp.router` s lokalitou `locale` (výchozí `cs`) a delegáty `AppLocalizations`. Komentář (ř. 26–33) vysvětluje, proč `const` patří jen na seznam položek a ne na `Scaffold`: soubor by se nepřeložil, testy by mlčky zmizely a povinný blok `flutter test` v `build-apk.ps1` by zastavil build APK. Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 2, 3, 4, 5).

<a id="symbol-cad29eac8b34b00d"></a>
#### `main`

**ID:** `SYMBOL-cad29eac8b34b00d` · **Umístění:** `52–103` · **Role:** registrační kořen

Lokální `void main()` registruje 5 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 6: `u3_rucni_glykemie_denik_2026_10_08_test.dart`

**Zdroj:** `mobile/test/presentation/u3_rucni_glykemie_denik_2026_10_08_test.dart`

Mobilní modul (U3-1, 8. 10. 2026) hlídá ruční glykémii v Deníku, podle hlavičky jen zobrazení. Části A až E hlavičky odpovídají skupinám: A dotaz [`GlucoseReadingDao.getManualByTimeRange`](../mobile/rucni-glykemie-a-texty.md#symbol-be3a5df8cddde828) (jen `source == manual`, nesmazané, bez kalibrací, v rozsahu), B cubit [`RecordHistoryCubit`](../mobile/denik-cubit.md#symbol-f3cc9a22719a25ae) (typ [`RecordType`](../mobile/denik-cubit.md#symbol-4dd807bc8cbcec69) `manualGlucose`, chip a filtr poznámky přes [`RecordHistoryCubit.toggleFilter`](../mobile/denik-cubit.md#symbol-0f3990eeee3aeba1) a [`RecordHistoryCubit.toggleNoteOnly`](../mobile/denik-cubit.md#symbol-5a20bcca1fbaab4f), stav [`RecordHistoryState`](../mobile/denik-cubit.md#symbol-5fba9e2dae74963d)), C skutečná stránka [`RecordHistoryPage`](../mobile/denik-seznam.md#symbol-1b0a6da6252d46bf) nad databází v paměti, D text stavu odeslání [`textRucniGlykemieInfo`](../mobile/rucni-glykemie-a-texty.md#symbol-6c1b070414d865d6) a E tmavý režim dlaždice [`RucniGlykemieDlazdice`](../mobile/rucni-glykemie-a-texty.md#symbol-ad841c64d35d765f). Podle hlavičky (RUN8 B11, 5. 11. 2026) úprava a smazání ruční glykémie už jdou; testuje je [`b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart`](mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-5419e8296cd61b02) (zde nečteno). Databáze je [`AppDatabase`](../mobile/mistni-databaze.md#symbol-48c23745da35dfd4) přes [`AppDatabase.forTesting`](../mobile/mistni-databaze.md#symbol-64c53bee31af1d78) nad `NativeDatabase.memory()`; záznamy vkládá `_vloz` přes [`GlucoseReadingDao.insertReading`](../mobile/glykemie-dao.md#symbol-0f5d2aa48ccbbe71). Helpery `createMockSyncService` (`test/helpers/mock_sync_service.dart`) a `createMockUserSettingsService` (`test/helpers/mock_user_settings_service.dart`) se v tomto balíku nečetly; popis přípravy vychází jen z volání v testu. Věta hlavičky „Dnes spadne“ popisuje stav před implementací (revize `e573b9fe`) a zde se neověřuje. Alarm modul nepoužívá; čtení CGM slouží jen jako záznam, který se v Deníku zobrazit nemá.

### Dohledatelné test cases

<a id="symbol-84355a196b978dbb"></a>
#### 1. DAO vrátí jen ruční, nesmazané hodnoty bez kalibrací v rozsahu

**ID:** `SYMBOL-84355a196b978dbb` · **Volání:** ř. 118 · **Callback:** `120–136` · **Zmrazený rozsah (historie):** `118–134` · **Skupina:** [`main.@group:1`](#symbol-50ddb5c61175b875) · **Původní název:** `dao_vrati_jen_rucni_nesmazane_bez_kalibraci_v_rozsahu_2026_10_08`

**Příprava:** `t` = 8. 10. 2026 12:00. `_vloz` vloží 7 záznamů: `ok` (6.2 v `t`), `ok2` (4.1 v `t` minus 2 h), `smazana` (7.0, smazaná), `kalibrace` (7.5, kalibrace), `mimo` (8.0 v `t` minus 3 dny), `libre` (9.9, zdroj `libre3`) a `dexcom` (9.8, zdroj `dexcom_share`). Potom [`GlucoseReadingDao.getManualByTimeRange`](../mobile/rucni-glykemie-a-texty.md#symbol-be3a5df8cddde828) od `t` minus 1 den do `t` plus 1 h.

**Požadovaný assert contract:** Seznam `localUuid` výsledku je `['ok', 'ok2']` (důvod aserce: nejnovější první; CGM, smazané, kalibrace a mimo rozsah ne).

**Meze:** Záznam přesně na mezi rozsahu ani jiné zdroje než `libre3` a `dexcom_share` test nezkouší. Pořadí plyne z aserce na celý seznam. Vazba: bez CALC karty (dotaz DAO; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-0ec22a0113c5d0b2"></a>
#### 2. Cubit ukáže ruční glykémii a chip ji schová

**ID:** `SYMBOL-0ec22a0113c5d0b2` · **Volání:** ř. 164 · **Callback:** `164–192` · **Zmrazený rozsah (historie):** `162–190` · **Skupina:** [`main.@group:2`](#symbol-ec12906bc1817a50) · **Původní název:** `cubit_ukaze_rucni_glykemii_a_chip_ji_schova_2026_10_08`

**Příprava:** Vloží ruční hodnotu `rucni` (6.2, před 30 min) a CGM `cgm` (9.9, před 20 min, zdroj `libre3`) vůči `DateTime.now()`; `cubit()` a `ustal()` (50 ms). Potom [`RecordHistoryCubit.toggleFilter`](../mobile/denik-cubit.md#symbol-0f3990eeee3aeba1) s `RecordType.manualGlucose` a `ustal()`, znovu `toggleFilter` a `ustal()`, nakonec [`RecordHistoryCubit.toggleNoteOnly`](../mobile/denik-cubit.md#symbol-5a20bcca1fbaab4f) a `ustal()`.

**Požadovaný assert contract:** Na začátku je `showManualGlucose` `true`, položka typu `RecordType.manualGlucose` je právě 1 s `localUuid` `rucni` a všech položek je 1 (důvod: čtení CGM v Deníku ne). Po prvním přepnutí filtru je `showManualGlucose` `false` a `items` je prázdné; po dalším přepnutí je položek opět 1. Po zapnutí filtru poznámky je `items` prázdné (komentář: ruční glykémie poznámku nemá).

**Meze:** Čekání je pevných 50 ms (`ustal`), ne čekání na stav. Mock klienta vrací pro `dio` nové `Dio()`; synchronizace se nekontroluje. Vazba: [CALC-HISTORY-FEED-STATE](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-feed-state).

<a id="symbol-d4ff589aa0c10c4e"></a>
#### 3. Deník ukáže ruční glykémii, ne CGM a ne smazanou hodnotu

**ID:** `SYMBOL-d4ff589aa0c10c4e` · **Volání:** ř. 259 · **Callback:** `260–268` · **Zmrazený rozsah (historie):** `258–266` · **Skupina:** [`main.@group:3`](#symbol-cdc697e1a104ee1a) · **Původní název:** `denik_ukaze_rucni_glykemii_bez_cgm_a_smazane_2026_10_08`

**Příprava:** `otevri(tester)`: stránka [`RecordHistoryPage`](../mobile/denik-seznam.md#symbol-1b0a6da6252d46bf) nad daty ze `setUp` skupiny.

**Požadovaný assert contract:** Texty `6,2 mmol/L` a `ruční měření` jsou každý právě jednou; `9,9 mmol/L` není (důvod: CGM) a `3,3 mmol/L` není (důvod: smazaná); filtrový chip `🧪 Ruční glykémie` je právě jednou.

**Meze:** Přesná shoda textu widgetu. Pořadí v seznamu ani jiné typy záznamů se nekontrolují. Vazba: [CALC-HISTORY-FEED-STATE](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-feed-state).

<a id="symbol-5d152635966fea76"></a>
#### 4. Ťuknutí na ruční glykémii ukáže stav odeslání a nabídku

**ID:** `SYMBOL-5d152635966fea76` · **Volání:** ř. 270 · **Callback:** `271–282` · **Zmrazený rozsah (historie):** `269–277` · **Skupina:** [`main.@group:3`](#symbol-cdc697e1a104ee1a) · **Původní název:** `tuknuti_na_rucni_glykemii_ukaze_stav_a_nabidku_2026_10_08`

**Příprava:** `otevri(tester)`; `tap` na text `6,2 mmol/L`; `pumpni`.

**Požadovaný assert contract:** Text `_kCeka` (modulová konstanta: záznam je uložený v telefonu a čeká na odeslání na server) je právě jednou; prvky s klíči `rucni-glykemie-upravit` a `rucni-glykemie-smazat` jsou každý právě jednou; `AlertDialog` ve stromu není.

**Meze:** Komentář „smazání bez potvrzení ne“ test dokládá jen tím, že po ťuknutí ještě žádný dialog není; úpravu, smazání ani potvrzení nespouští (patří modulu [`b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart`](mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-5419e8296cd61b02), zde nečteno). Vazba: bez CALC karty (text stavu odeslání; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-178b6cd575a17646"></a>
#### 5. Dlouhý stisk na ruční glykémii také nabídne stav a smazání

**ID:** `SYMBOL-178b6cd575a17646` · **Volání:** ř. 284 · **Callback:** `285–292` · **Zmrazený rozsah (historie):** `280–286` · **Skupina:** [`main.@group:3`](#symbol-cdc697e1a104ee1a) · **Původní název:** `dlouhy_stisk_na_rucni_glykemii_take_nabidne_2026_10_08`

**Příprava:** `otevri(tester)`; `longPress` na text `6,2 mmol/L`; `pumpni`.

**Požadovaný assert contract:** Text `_kCeka` je právě jednou a prvek s klíčem `rucni-glykemie-smazat` je právě jednou.

**Meze:** Volbu `rucni-glykemie-upravit` po dlouhém stisku test nekontroluje. Vazba: bez CALC karty (text stavu odeslání; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d91bb02224577073"></a>
#### 6. Text stavu odeslání podle stavu synchronizace

**ID:** `SYMBOL-d91bb02224577073` · **Volání:** ř. 299 · **Callback:** `299–311` · **Zmrazený rozsah (historie):** `293–302` · **Skupina:** [`main.@group:4`](#symbol-e9047efbd22d5f2b) · **Původní název:** `info_text_podle_sync_stavu_2026_10_08`

**Příprava:** [`textRucniGlykemieInfo`](../mobile/rucni-glykemie-a-texty.md#symbol-6c1b070414d865d6) s řádkem `_radek(stav)` a s lokalizací `l10n` ze skupiny pro stavy `synced`, `pending`, `rejected`, `pending_update` a `cosi`.

**Požadovaný assert contract:** `synced` → `Záznam je odeslaný na server.`; `pending` → `_kCeka`; `rejected` → `Server hodnotu odmítl — záznam zůstává jen v telefonu.`; `pending_update` → `Změna je uložená v telefonu a čeká na odeslání na server.`; neznámý `cosi` → `Stav odeslání na server nevíme.` (důvod: neznámý stav netvrdit „odesláno“).

**Meze:** Jiné hodnoty `syncStatus` než uvedené test nezkouší. Vazba: bez CALC karty (text stavu odeslání; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-942c85d0ee45aeae"></a>
#### 7. Dlaždice ruční glykémie bere barvy z tmavého tématu

**ID:** `SYMBOL-942c85d0ee45aeae` · **Volání:** ř. 316 · **Callback:** `317–337` · **Zmrazený rozsah (historie):** `308–328` · **Skupina:** [`main.@group:5`](#symbol-d8ff4b90b38b9f01) · **Původní název:** `dlazdice_rucni_glykemie_cte_barvy_z_tematu_2026_10_08`

**Příprava:** `ThemeData.dark()`; `MaterialApp` s tímto tématem a lokalitou `cs`, uvnitř [`RucniGlykemieDlazdice`](../mobile/rucni-glykemie-a-texty.md#symbol-ad841c64d35d765f) s `reading: _radek('synced')`; `pumpWidget` a `pump`.

**Požadovaný assert contract:** Styl textu `6,2 mmol/L` má barvu `colorScheme.onSurface` a styl textu `ruční měření` barvu `colorScheme.onSurfaceVariant`. `_kontrast(onSurface, surface)` i `_kontrast(onSurfaceVariant, surface)` je nejméně 4.5 (`greaterThanOrEqualTo`).

**Meze:** Kontrast se počítá proti `colorScheme.surface`, ne proti skutečnému pozadí dlaždice; světlé téma test nezkouší. Vazba: bez CALC karty (barvy tématu a kontrast; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-26a748cc0a611533"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-26a748cc0a611533` · **Umístění:** `56` · **Zmrazený rozsah (historie):** `51` · **Role:** třída na oko

Třída na oko: `Mock` implementující [`ApiClient`](../mobile/sitova-vrstva.md#symbol-c781aa91b6ca2af5), bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`main.@group:2.cubit`](#symbol-dfee3847cbbe0808), registrace [`main.@group:3.@setUp:1`](#symbol-c28efedeb35330e1).

<a id="symbol-f2fbd199fd354def"></a>
#### `_vloz`

**ID:** `SYMBOL-f2fbd199fd354def` · **Umístění:** `61–84` · **Zmrazený rozsah (historie):** `59–82` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): přes [`GlucoseReadingDao.insertReading`](../mobile/glykemie-dao.md#symbol-0f5d2aa48ccbbe71) vloží `GlucoseReadingsTableCompanion.insert` s `localUuid`, `userId: 1`, hodnotou, časem `kdy`, zdrojem `zdroj` (výchozí `manual`), `isDeleted` = `smazana` (výchozí `false`), `isCalibration` = `kalibrace` (výchozí `false`), `syncStatus` = `sync` (výchozí `pending`) a `createdAtLocal` i `updatedAtLocal` = `kdy`. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 1, 2); dále registrace [`main.@group:3.@setUp:1`](#symbol-c28efedeb35330e1).

<a id="symbol-754776c95a7ea72b"></a>
#### `_radek`

**ID:** `SYMBOL-754776c95a7ea72b` · **Umístění:** `86–98` · **Zmrazený rozsah (historie):** `84–96` · **Role:** pomocná definice

Helper nejvyšší úrovně (šipková funkce): vrátí `GlucoseReadingRow` s `localId: 1`, `localUuid: r`, hodnotou 6.2, zdrojem `manual`, bez kalibrace a smazání, se zadaným `syncStatus` a časy `DateTime(2026, 10, 8, 8)`. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 6, 7).

<a id="symbol-fcd722af1a13c576"></a>
#### `_kontrast`

**ID:** `SYMBOL-fcd722af1a13c576` · **Umístění:** `100–106` · **Zmrazený rozsah (historie):** `98–104` · **Role:** pomocná definice

Helper nejvyšší úrovně: kontrastní poměr barev `a` a `b` z `computeLuminance()` jako (vyšší + 0.05) / (nižší + 0.05). Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 7).

<a id="symbol-adfbba7d4eda4ca1"></a>
#### `main`

**ID:** `SYMBOL-adfbba7d4eda4ca1` · **Umístění:** `108–339` · **Zmrazený rozsah (historie):** `106–330` · **Role:** registrační kořen

Lokální `void main()` registruje 5 skupin; volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Nastaví `driftRuntimeOptions.dontWarnAboutMultipleDatabases = true`.

<a id="symbol-50ddb5c61175b875"></a>
#### `main.@group:1`

**ID:** `SYMBOL-50ddb5c61175b875` · **Volání:** ř. 113 · **Umístění:** `113–137` · **Zmrazený rozsah (historie):** `111–135` · **Role:** registrační kořen

Skupina `A — DAO getManualByTimeRange` registruje 1 případ (č. 1). Proměnná skupiny `late AppDatabase db`.

<a id="symbol-1c18d73ac9d023bd"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-1c18d73ac9d023bd` · **Volání:** ř. 115 · **Umístění:** `115` · **Zmrazený rozsah (historie):** `113` · **Role:** registrační kořen

Lifecycle před každým případem skupiny: `db` = [`AppDatabase.forTesting`](../mobile/mistni-databaze.md#symbol-64c53bee31af1d78) nad `NativeDatabase.memory()`.

<a id="symbol-e27fabec82af9efa"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-e27fabec82af9efa` · **Volání:** ř. 116 · **Umístění:** `116` · **Zmrazený rozsah (historie):** `114` · **Role:** registrační kořen

Lifecycle po každém případu skupiny: `db.close()`.

<a id="symbol-ec12906bc1817a50"></a>
#### `main.@group:2`

**ID:** `SYMBOL-ec12906bc1817a50` · **Volání:** ř. 140 · **Umístění:** `140–193` · **Zmrazený rozsah (historie):** `138–191` · **Role:** registrační kořen

Skupina `B — cubit` registruje 1 případ (č. 2) a definuje lokální funkce [`main.@group:2.ustal`](#symbol-ec2b51f63ee39f1d), [`main.@group:2.cubit`](#symbol-dfee3847cbbe0808). Proměnná skupiny `late AppDatabase db`.

<a id="symbol-bf80948bd2e32e52"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-bf80948bd2e32e52` · **Volání:** ř. 142 · **Umístění:** `142` · **Zmrazený rozsah (historie):** `140` · **Role:** registrační kořen

Lifecycle před každým případem skupiny: `db` = [`AppDatabase.forTesting`](../mobile/mistni-databaze.md#symbol-64c53bee31af1d78) nad `NativeDatabase.memory()`.

<a id="symbol-571aec6f00bb2c6f"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-571aec6f00bb2c6f` · **Volání:** ř. 143 · **Umístění:** `143` · **Zmrazený rozsah (historie):** `141` · **Role:** registrační kořen

Lifecycle po každém případu skupiny: `db.close()`.

<a id="symbol-ec2b51f63ee39f1d"></a>
#### `main.@group:2.ustal`

**ID:** `SYMBOL-ec2b51f63ee39f1d` · **Umístění:** `145–146` · **Zmrazený rozsah (historie):** `143–144` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-ec12906bc1817a50)

Lokální funkce skupiny (šipková): vrátí `Future.delayed` o 50 ms. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 2).

<a id="symbol-dfee3847cbbe0808"></a>
#### `main.@group:2.cubit`

**ID:** `SYMBOL-dfee3847cbbe0808` · **Umístění:** `148–162` · **Zmrazený rozsah (historie):** `146–160` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-ec12906bc1817a50)

Lokální funkce skupiny: vytvoří `_MockApiClient`, předpisem `when` mu pro `dio` vrací nové `Dio()` a vrátí [`RecordHistoryCubit.new`](../mobile/denik-cubit.md#symbol-56ec297aab3ba700) s DAO inzulinu, jídel, léčby hypo, tlaku, HbA1c, váhy a glykémie z `db`, se `createMockSyncService()` a s tímto klientem. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 2).

<a id="symbol-cdc697e1a104ee1a"></a>
#### `main.@group:3`

**ID:** `SYMBOL-cdc697e1a104ee1a` · **Volání:** ř. 196 · **Umístění:** `196–293` · **Zmrazený rozsah (historie):** `194–287` · **Role:** registrační kořen

Skupina `C — Deník nad databází` registruje 3 případy (č. 3, 4, 5) a definuje lokální funkce [`main.@group:3.pumpni`](#symbol-4c8f2e231d3556b3), [`main.@group:3.otevri`](#symbol-195c4715eec507b6). Proměnná skupiny `late AppDatabase db`.

<a id="symbol-c28efedeb35330e1"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-c28efedeb35330e1` · **Volání:** ř. 199 · **Umístění:** `199–231` · **Zmrazený rozsah (historie):** `197–229` · **Role:** registrační kořen

Asynchronní lifecycle před každým případem skupiny: prázdné `SharedPreferences`; `db` = `AppDatabase.forTesting` nad `DatabaseConnection(NativeDatabase.memory(), closeStreamsSynchronously: true)`; `GetIt.instance.reset()` a registrace singletonů `AppDatabase`, DAO inzulinu, jídel, léčby hypo, tlaku, HbA1c, váhy a glykémie, `SyncService` z `createMockSyncService()`, `_MockApiClient` (pro `dio` vrací `Dio()`) jako [`ApiClient`](../mobile/sitova-vrstva.md#symbol-c781aa91b6ca2af5) a `createMockUserSettingsService()` jako [`UserSettingsService`](../mobile/mistni-nastaveni.md#symbol-9a14c3b6f142674a). Potom `_vloz` záznamů `rucni` (6.2, před 30 min), `cgm` (9.9, před 20 min, zdroj `libre3`) a `smazana` (3.3, před 10 min, smazaná).

<a id="symbol-34cfc803c2f525d0"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-34cfc803c2f525d0` · **Volání:** ř. 233 · **Umístění:** `233–236` · **Zmrazený rozsah (historie):** `231–234` · **Role:** registrační kořen

Asynchronní lifecycle po každém případu skupiny: `GetIt.instance.reset()` a `db.close()`.

<a id="symbol-4c8f2e231d3556b3"></a>
#### `main.@group:3.pumpni`

**ID:** `SYMBOL-4c8f2e231d3556b3` · **Umístění:** `238–242` · **Zmrazený rozsah (historie):** `236–240` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cdc697e1a104ee1a)

Asynchronní lokální funkce skupiny: 10 snímků `pump` po 50 ms. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 4, 5); dále helper [`main.@group:3.otevri`](#symbol-195c4715eec507b6).

<a id="symbol-195c4715eec507b6"></a>
#### `main.@group:3.otevri`

**ID:** `SYMBOL-195c4715eec507b6` · **Umístění:** `244–257` · **Zmrazený rozsah (historie):** `242–255` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cdc697e1a104ee1a)

Asynchronní lokální funkce skupiny: nastaví fyzickou velikost pohledu 1200 × 4000 a `devicePixelRatio` 1.0 (obnovu registruje `addTearDown(tester.view.reset)`), vykreslí `const MaterialApp` s lokalitou `cs` a [`RecordHistoryPage`](../mobile/denik-seznam.md#symbol-1b0a6da6252d46bf) a zavolá `pumpni`. Podle výskytu jména ve zdroji ho používají 3 z 7 případů modulu (č. 3, 4, 5).

<a id="symbol-e9047efbd22d5f2b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-e9047efbd22d5f2b` · **Volání:** ř. 296 · **Umístění:** `296–312` · **Zmrazený rozsah (historie):** `290–303` · **Role:** registrační kořen

Skupina `D — stav odeslání` registruje 1 případ (č. 6). Proměnná skupiny `l10n` = `AppLocalizationsCs()`.

<a id="symbol-d8ff4b90b38b9f01"></a>
#### `main.@group:5`

**ID:** `SYMBOL-d8ff4b90b38b9f01` · **Volání:** ř. 315 · **Umístění:** `315–338` · **Zmrazený rozsah (historie):** `306–329` · **Role:** registrační kořen

Skupina `E — tmavý režim` registruje 1 případ (č. 7).

## Modul 7: `wizard_v2_cgm_connect_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_cgm_connect_test.dart`

Mobilní modul (průvodce v2, P0-1 a P0-3) hlídá podle hlavičky, že se CGM připojuje uvnitř průvodce. Dexcom větev kroku „Připojení senzoru“ vykreslí vestavěnou dlaždici [`DexcomConnectionTile`](../mobile/dexcom-senzor-a-pripojeni.md#symbol-79626b736702c8b9) (tutéž jako v Nastavení); podle hlavičky krok dřív volal `context.push('/sensor-dexcom')` a globální přesměrování vracelo nedokončený průvodce zpět na `/wizard`. Ve stromu testu žádný router není, takže by se podle hlavičky návrat k `push` projevil chybou „no GoRouter found“. Dále hlídá viditelnou nápovědu pro G7 (Share, sledující, Account ID z `uam2.dexcom.com`) a hlášku prázdného formuláře LibreLinkUp (P1-1). Testuje krok `CgmConnectStep` (přijatá reference [Připojení CGM v průvodci](../mobile/pruvodce-pripojeni-cgm.md), bez kotvy symbolu) nad [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) ([`WizardCubit.new`](../mobile/pruvodce-sdileny-cubit.md#symbol-5f1225a8c780ac0e), [`WizardCubit.setSensorType`](../mobile/pruvodce-sdileny-cubit.md#symbol-5b22de6b74103bc6)) se skutečnou [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) a s mocky nastavení. Helper `createMockUserSettingsService` je z `test/helpers/mock_user_settings_service.dart`; ten se v tomto balíku nečetl a popis přípravy vychází jen z volání v testu. Přihlašovací údaje modul nezadává; přihlášení ani alarm se nespouští.

### Dohledatelné test cases

<a id="symbol-ee8b6721c80187b6"></a>
#### 1. Dexcom se připojuje přímo v kroku průvodce, bez navigace ven

**ID:** `SYMBOL-ee8b6721c80187b6` · **Volání:** ř. 87 · **Callback:** `88–117` · **Původní název:** `Dexcom se připojuje PŘÍMO v kroku wizardu (žádná navigace ven)`

**Příprava:** `cubit()`, `setSensorType('dexcom')`, `pumpWidget(host(c))` a `_settle`. Potom `tap` na text `Připojit Dexcom` a `_settle`. Na konci `pumpWidget(SizedBox.shrink())` (komentář: uklidí časovače) a `c.close()`.

**Požadovaný assert contract:** [`DexcomConnectionTile`](../mobile/dexcom-senzor-a-pripojeni.md#symbol-79626b736702c8b9) je ve stromu právě jednou. Po klepnutí je `AlertDialog` právě jednou a dlaždice Dexcom stále právě jednou. `textContaining` s `findRichText: true` najde `sledujícího` i `uam2.dexcom.com` (`findsWidgets`).

**Meze:** Platí kód (FIND-D3-1521): komentář (ř. 100–101) říká, že ve stromu je pořád krok průvodce (nadpis); kód (ř. 103) ověřuje jen dlaždici Dexcom, nadpis kroku nehledá. Přihlašovací údaje se nevyplňují a přihlášení se neodesílá. Vazba: bez CALC karty (připojovací krok průvodce; přijaté reference jsou odkázané v úvodu modulu).

<a id="symbol-17d1cd9808e5b115"></a>
#### 2. Prázdný formulář LibreLinkUp řekne, proč se nic nestalo

**ID:** `SYMBOL-17d1cd9808e5b115` · **Volání:** ř. 119 · **Callback:** `120–137` · **Původní název:** `prázdný LibreLinkUp formulář řekne PROČ se nic nestalo`

**Příprava:** `cubit()`, `setSensorType('libre2')`, `pumpWidget(host(c))` a `_settle`; `tap` na `Přihlásit k LibreLinkUp` bez vyplnění a `pump`. Úklid jako v případu č. 1.

**Požadovaný assert contract:** Text `Vyplňte e-mail i heslo — bez nich se přihlásit nedá.` je právě jednou.

**Meze:** Volání LibreLinkUp se nespouští; že se nic neodeslalo, test nekontroluje. Vazba: bez CALC karty (připojovací krok průvodce; přijaté reference jsou odkázané v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-e4b7dbab496b29f1"></a>
#### `_settle`

**ID:** `SYMBOL-e4b7dbab496b29f1` · **Umístění:** `32–40` · **Role:** pomocná definice

Helper nejvyšší úrovně; rozsah začíná dokumentačním komentářem (ř. 32–35), definice je od ř. 36. Dokumentační komentář: `pumpAndSettle` tu použít nejde, protože živá karta s glykémií točí `CircularProgressIndicator`, dokud hodnota nedorazí, a animace nikdy nedosedne. Kód zavolá `pump()`, potom `pump` o 350 ms a znovu o 350 ms. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-dc3eb55d9d48c50c"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-dc3eb55d9d48c50c` · **Umístění:** `42` · **Role:** pomocná třída

Třída na oko: `Mock` implementující `AppSettingsNotifier`, bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-338dc6512c1a0256), [`main.@setUp:1`](#symbol-b7de41ad8aa4bfbc).

<a id="symbol-341638a4b3fb74b8"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-341638a4b3fb74b8` · **Umístění:** `44` · **Role:** pomocná třída

Třída na oko: `Mock` implementující `ProfileRepository`, bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-338dc6512c1a0256), [`main.@setUp:1`](#symbol-b7de41ad8aa4bfbc).

<a id="symbol-338dc6512c1a0256"></a>
#### `main`

**ID:** `SYMBOL-338dc6512c1a0256` · **Umístění:** `46–138` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp` a 2 případy na nejvyšší úrovni a definuje lokální funkce [`main.cubit`](#symbol-9076403e8b261b0d), [`main.host`](#symbol-9b8cee23c44e1de7); volajícím je testovací framework. Na začátku inicializuje `TestWidgetsFlutterBinding`. Proměnné `main`: `late` mocky `settings`, `notifier` a `profile`.

<a id="symbol-b7de41ad8aa4bfbc"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-b7de41ad8aa4bfbc` · **Volání:** ř. 53 · **Umístění:** `53–62` · **Role:** registrační kořen

Lifecycle před každým případem: prázdné `SharedPreferences`; `settings` = `createMockUserSettingsService()`, nové `notifier` a `profile`; předpisy `notifier.setLocale(any())` → prázdné `Future`, `profile.getProfile()` → `null` a `profile.updateProfile(any())` → prázdná mapa.

<a id="symbol-9076403e8b261b0d"></a>
#### `main.cubit`

**ID:** `SYMBOL-9076403e8b261b0d` · **Umístění:** `64–69` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-338dc6512c1a0256)

Lokální funkce `main` (šipková): vrátí [`WizardCubit.new`](../mobile/pruvodce-sdileny-cubit.md#symbol-5f1225a8c780ac0e) se `settings`, `notifier`, novou [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) a `profile`. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-9b8cee23c44e1de7"></a>
#### `main.host`

**ID:** `SYMBOL-9b8cee23c44e1de7` · **Umístění:** `71–85` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-338dc6512c1a0256)

Lokální funkce `main` (šipková): `MaterialApp` s lokalitou `cs`, `BlocProvider<WizardCubit>.value` s předaným cubitem a `Scaffold` se `SingleChildScrollView`, v němž `Builder` sestaví `const CgmConnectStep().build(context)`. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-1e9ab5d0f003b73b"></a>`SYMBOL-1e9ab5d0f003b73b` · 34–36 | `_app.@builder:1`, pojmenovaný argument `builder:` routy `/notifications` | [helper `_app`](#symbol-5d9369d910c9b7b4) | Ignoruje kontext i stav routy a vrátí `Scaffold` se `ListView`, jehož jedinou položkou je `const DataSourcesLinkTile()`. |
| <a id="symbol-e4174a8a343b8a14"></a>`SYMBOL-e4174a8a343b8a14` · 40 | `_app.@builder:2`, pojmenovaný argument `builder:` routy `DataSourcesLinkTile.route` | [helper `_app`](#symbol-5d9369d910c9b7b4) | Ignoruje kontext i stav routy a vrátí `const Scaffold` s textem `HUB`. |
| <a id="symbol-fe7672c7366518d6"></a>`SYMBOL-fe7672c7366518d6` · 134 | `main.@group:1.@test:1.@map:1`, argument `map` | [případ 6.1 `main.@group:1.@test:1`](#symbol-84355a196b978dbb) | Z položky výsledku vezme `localUuid`. |
| <a id="symbol-ca485ef0bb4253c4"></a>`SYMBOL-ca485ef0bb4253c4` · 150 | `main.@group:2.cubit.@when:1`, předpis `when` | [helper `main.@group:2.cubit`](#symbol-dfee3847cbbe0808) | Bez vstupů; zachytí čtení `api.dio` na mocku klienta. |
| <a id="symbol-fcb0cf1b63f046e6"></a>`SYMBOL-fcb0cf1b63f046e6` · 173 | `main.@group:2.@test:1.@where:1`, predikát `where` | [případ 6.2 `main.@group:2.@test:1`](#symbol-0ec22a0113c5d0b2) | Položka má typ `RecordType.manualGlucose`. |
| <a id="symbol-cffb36a95da3aca3"></a>`SYMBOL-cffb36a95da3aca3` · 219 | `main.@group:3.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:3.@setUp:1`](#symbol-c28efedeb35330e1) | Bez vstupů; zachytí čtení `api.dio` na mocku klienta. |
| <a id="symbol-1fbabd285782c351"></a>`SYMBOL-1fbabd285782c351` · 58 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Bez vstupů; zachytí `notifier.setLocale(any())`. |
| <a id="symbol-06f6fec18ddbd0b0"></a>`SYMBOL-06f6fec18ddbd0b0` · 58 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Ignoruje vstup a asynchronně nic nevrátí. |
| <a id="symbol-e93f06857ea9e095"></a>`SYMBOL-e93f06857ea9e095` · 59 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Bez vstupů; zachytí `profile.getProfile()`. |
| <a id="symbol-df21686f1fba0149"></a>`SYMBOL-df21686f1fba0149` · 59 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Ignoruje vstup a asynchronně vrátí `null`. |
| <a id="symbol-6b1a1a489eaca7eb"></a>`SYMBOL-6b1a1a489eaca7eb` · 60 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Bez vstupů; zachytí `profile.updateProfile(any())`. |
| <a id="symbol-b01a6ba24d269e3b"></a>`SYMBOL-b01a6ba24d269e3b` · 61 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-b7de41ad8aa4bfbc) | Ignoruje vstup a asynchronně vrátí prázdnou mapu `<String, dynamic>{}`. |
| <a id="symbol-d9af04343158ee0f"></a>`SYMBOL-d9af04343158ee0f` · 80 | `main.host.@builder:1`, pojmenovaný argument `builder:` widgetu `Builder` | [helper `main.host`](#symbol-9b8cee23c44e1de7) | S kontextem `Builder` vrátí `const CgmConnectStep().build(context)`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „nesmí“ nebo „noc“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Soubory `cgm_display_gate_does_not_touch_alarms_test.dart`, `cgm_value_too_old_test.dart` a `u3_rucni_glykemie_denik_2026_10_08_test.dart` mají jiný SHA než zmrazený pin 23. 10. U prvních dvou se rozsahy identit nezměnily. U třetího jsou čerstvé rozsahy od `_MockApiClient` dál posunuté o 2 až 9 řádků a zmrazený rozsah je u dotčených identit uveden jako historie. Všech sedm souborů má na disku konce řádků LF. Přiřazení všech existujících identit k případům, pomocným definicím, registraci a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Dart soubory jsem rozebral vlastním statickým výčtem tokenů, ne Dart SDK. Produkční soubory (karta CGM a Přehled, `GlucoseDisplayGate`, `BackgroundCgmService`, predikce hypo, překladové soubory `app_cs.arb`, `app_en.arb` a `app_sk.arb`, dlaždice zdrojů dat, Deník a jeho DAO, průvodce a dlaždice Dexcom) a testové helpery `test/helpers/mock_user_settings_service.dart` a `test/helpers/mock_sync_service.dart` se zde nečetly; odkazy vedou na přijaté reference produkčního kódu. Hodnoty produkčních konstant a textů tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
