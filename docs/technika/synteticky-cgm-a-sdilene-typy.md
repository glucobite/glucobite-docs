# Syntetické CGM: generátor, persistence a sdílené helpers

[Úplná reference 37 jednotek](../reference/mobile/synteticky-cgm-a-sdilene-typy.md) · [Technická příručka](README.md) · [CGM kontrakty a továrny](cgm-kontrakty-zdroje-registr.md) · [Přijaté výpočty Přehledu](../medicina/zobrazeni-prehledu.md)

Dva soubory obsahují tři odlišné vrstvy: společné časované DTO a enumy, pomocné prezentační funkce a vlastní syntetický generátor s driverem. Generátor není skutečný senzor. Použití `GlucoseReading`, `trendArrow` nebo `getZone` v běžné obrazovce samo neznamená spuštění mock zdroje. Tato kapitola vychází z ručně přečtených zdrojů z 5. listopadu 2026. Žádná syntetická řada ani skutečný glukózový vzorek se při práci nevytvořily; aplikace, DB, notifikace a zařízení se nepoužily.

## Registrace není spuštění

DI vytváří singleton `MockCgmService` a následně `MockCgmDriver`, kterému předá DAO i `NotificationService`. Přečtená registrace ale nevolá `startScanning`. Přijatá `SensorRegistry` může vytvářet další wrappery nad předanou službou v mock nebo fallback větvích; tyto constructor cally naopak nepředávají notifikační závislost. Jde o odlišné instance driveru, ne vždy o DI singleton.

`AppConfig.mockCgm` čte compile-time hodnotu `MOCK_CGM`. Konkrétní sestavený flag nebo aktivní běh telefonu zde doložen není. V doslovném hledání pod `mobile/lib` nebylo nalezeno vnější zavolání `startScanning`/`stopScanning` nebo `SensorRegistry.getDriver`, pouze deklarace a implementace. Je to mez zdrojového hledání, nikoli tvrzení o nemožnosti všech dynamických nebo budoucích volání.

Naopak běžný Dashboard vytváří `GlucoseReading` z vybrané DAO hodnoty a používá `getZone` s cíli svého stavu. Šipku využívá také Dexcom UI. Tyto datové a prezentační vazby jsou nezávislé na vytvoření syntetické řady. DTO samo nemá příznak původu; označení source se přidává až v konkrétní datové cestě.

## Co provede služba při hypotetickém startu

Konstruktor připraví prázdnou historii, broadcast controller a `Random(42)`. Přijímá `Random? random`, ale jeho nenulová větev nemá žádné přiřazení nebo jiné použití. Dodaný generátor proto interní `Random` nenahradí. Služba konstrukcí nezačne generovat.

`start` skončí bez změny pouze při nenulovém timeru. Jinak načte nynější čas, přidá 180 minutových historických bodů od tří hodin zpět a jeden současný, tedy 181 nových položek. Starou historii předtím nesmaže. Jen současný bod emituje do controlleru, potom založí periodický timer s intervalem 60 s. Na začátku neprovádí trim.

Po `stop` je timer null, ale list i `Random` stav zůstávají. Další start proto připojí novou sadu ke starému listu; nevzniká automaticky čistá tříhodinová historie. Až další periodic callback přidá bod, provede trim a emituje jej. Výjimka během startu může zanechat částečně změněnou paměť bez vytvořeného timeru.

[Primární kontrakt `Timer.periodic`](https://api.dart.dev/dart-async/Timer/Timer.periodic.html) stanoví opakované callbacky do cancel, přesné rozestupy ale nejsou tvrdá časová garance. [Broadcast controller](https://api.dart.dev/dart-async/StreamController/StreamController.broadcast.html) zde používá výchozí async dispatch a neuchovává replay pro pozdější listenery. Paměťový list a stream nových událostí jsou oddělené věci.

<a id="calc-synthetic-cgm-wave"></a>

## Vlastní syntetický předpis

`CALC-SYNTHETIC-CGM-WAVE` popisuje pouze `_generateReading`. Výstup vzniká z času a interního `Random`, nikoli z měření senzoru:

```text
minutes = ts.millisecondsSinceEpoch / 60000
phase = (minutes % 90) / 90
x = 8 + 4 * sin(2*pi*phase) + (random.nextDouble()*2 - 1) * 0.3
value = double.parse(x.clamp(2.0, 25.0).toStringAsFixed(1))
```

Čas `ts` se uloží beze změny. Jde o sinus s periodou 90 minut, přičteným šumem, clamp a zaokrouhlením na jednu desetinu. Komentářový rozsah vlny není fyziologický nebo přístrojový důkaz. [Oficiální kontrakt `Random`](https://api.dart.dev/dart-math/Random/Random.html) navíc negarantuje stejnou implementaci sekvence mezi verzemi knihovny. Stejný seed sám neurčuje shodné časové fáze a pořadí volání v různých bězích. Všechny zdejší příklady zůstávají symbolické a NOT_EXECUTED.

## Čtení paměti a hranice času

`readings` vrací nový neměnitelný snapshot seznamu, bez DB query. `currentReading` je poslední vložený prvek, nikoli hledání maxima timestampu nebo kontrola stáří. `currentTrend` pouze deleguje interní list již přijatému `calculateTrend`; tento starší algoritmus ani jeho příklady se neopakují.

Trim a výběr mají odlišné okraje:

| Operace | Podmínka | Rovnost cutoff |
| --- | --- | --- |
| `_trimOldReadings` | odstranit při `timestamp.isBefore(now - 3 h)` | bod zůstává |
| `getReadingsForLastHours(hours)` | vybrat při `timestamp.isAfter(now - hours)` | bod je vynechán |

Nejde o limit počtu položek, deduplikaci nebo řazení. Výběr nevaliduje kladnost hours a neprovádí horní kontrolu budoucího timestampu. Trim běží v periodickém callbacku, nikoli při každém getteru nebo startu. Stop data nemaže. `dispose` zavolá stop a začne close controlleru bez await; nemá disposed flag ani možnost controller znovu otevřít. Následný start může narazit na uzavřený controller po již změněné paměti.

## Driver: kdy začne uložení a co může chybět

`startScanning` nejprve zavolá službové start. Při prvním použití instance nastaví `_initialized=true` a teprve potom awaituje `_persistHistory`. Subscription pro live body připojí až po dokončení tohoto čekání. Batch helper vezme snapshot, vytvoří companiony a zavolá přijaté DAO `insertBatch`; neověřuje tím sám samostatně počet fyzicky uložených řádků.

Z toho plynou zdrojové meze, nikoli zde pozorované incidenty:

- Selhání batch může zanechat initialized true, běžící timer a dosud nepřipojený listener. Pozdější start historii automaticky nezkusí znovu podle tohoto flagu.
- Body přidané po snapshotu, ale před listenerem, nemusí tento driver uložit ani batch cestou, ani live cestou. Pozdější odběr nemá replay těchto událostí.
- Stop během čekání na batch nemá generační token. Pozdější continuation startu může znovu připojit listener.
- Více wrapperů může sdílet službu. Zastavení jejího timeru jedním wrapperem se týká téže služby, ne jen jeho vlastní subscription.

`stopScanning` nejprve awaituje cancel, pak nuluje subscription a zastaví službu. Pokud cancel selže, pozdější kroky se nemusí provést. Flag initialized ani historii neresetuje. `activateSensor` ignoruje `Uint8List nfcData` a vrací true bez NFC; jde o mock smlouvu, nikoli fyzickou aktivaci.

## Companion, účet a dokončení `Future`

`_toCompanion` tvoří nový UUID při každém převodu. Přebírá value a timestamp, source nastaví na `mock`, syncStatus na `pending`, calibration/deleted na false a create/update časy na nynější hodiny. Vlastník je pevný mock literál, nikoli lookup současného účtu. Jeho hodnota je ve veřejném výřezu symbolická; přesný původní region má interně samostatný hash. Opakovaný převod stejného bodu tedy nemá stabilní localUuid jen díky totožnému vstupu.

Samotný companion ještě není zápis. `_persistReading` vrací `void` a volá `insertReading` bez await. Pak určí text trendu přes přijatý helper a případně volá `notificationService.checkGlucoseReading`, rovněž bez await. Zahájení DB požadavku není potvrzení jeho dokončení; notifikační cesta může pokračovat před výsledkem DB. Synchronous výjimka může přerušit zbytek callbacku, asynchronní chyba nemá zde catch nebo rollback.

Přečtený notifikační caller má další vlastní pravidla a může delegovat do společného alarmového evaluátoru. Tato kapitola jej nespouští, nepřejímá jeho celý algoritmus ani neprokazuje doručení. Je také rozdíl mezi DI driverem s předanou notifikační službou a factory wrapperem bez ní. Nenalezený vnější start a tyto podmíněné vazby nejsou důkazem skutečného produkčního generování nebo poplachu.

<a id="calc-cgm-zone-order"></a>

## Sdílené rozhodnutí zóny: přesné pořadí

`CALC-CGM-ZONE-ORDER` patří vlastnímu `getZone`, který využívá i běžná prezentační cesta. Není to nový klinický standard. První splněná podmínka vyhraje:

1. `value < 3.0` → `criticalLow`.
2. `value < targetLow` → `low`.
3. `value <= targetHigh` → `inRange`.
4. `value <= 13.9` → `high`.
5. jinak `criticalHigh`.

Defaulty jsou targetLow 3.9 a targetHigh 10.0. Kód neověřuje finite, kladnost nebo vzájemné pořadí cílů. Zejména targetHigh se vyhodnotí před literálem 13.9: hypotetické `value=15, targetHigh=20` vede na inRange dříve, než by došlo na high/criticalHigh. Je to ruční NOT_EXECUTED ukázka precedence, nikoli doporučení cílových hodnot nebo důkaz, že takový profil skutečně existuje. Silnější komentář o bezpodmínečně pevném horním kritickém prahu se proto nemůže převzít místo implementace.

U hypotetického NaN nevyhoví žádné porovnání a projde závěrečný criticalHigh; tento štítek tedy sám neprokazuje platné číselné měření. Ani enum `GlucoseZone` neobsahuje čas, původ, cíle nebo léčebný závěr. Přijaté TIR/TITR, stats a trendové pravidlo mají [vlastní karty](../reference/mobile/cgm-prehled-helpery.md) a [samostatné meze interpretace](../medicina/zobrazeni-prehledu.md); nepřezkoumávají se znovu podle nového názvu stránky.

`trendArrow` a `trendName` jen mapují šest již vytvořených enum hodnot na znak či text. `TirResult` a `QuickStats` zase jen ukládají výsledková pole bez vlastní normalizace. Jejich existence neprokazuje správný součet procent, dostatečné pokrytí nebo klinickou vhodnost. Kompletní typy, účinky a jeden konkrétní NOT_EXECUTED příklad každé z 37 vlastních jednotek jsou v [referenci](../reference/mobile/synteticky-cgm-a-sdilene-typy.md).
