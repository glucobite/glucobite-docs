# Staticky čtené testy obnovy Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Testový modul definuje izolované notifier, widget a strukturní scénáře. V dokumentačním běhu se pouze čte; skutečné výsledky původního vývoje patří samostatně datované evidenci.

## Jednotky

<a id="symbol-3d92801aa265b0db"></a>
### `main`

**ID:** `SYMBOL-3d92801aa265b0db`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:28`.

```dart
void main()
```

**Účel:** Registruje izolované testy obnovy Přehledu.

**Vstupy:** Flutter test binding, syntetický čas a testové dependency override.

**Výstup:** void po registraci skupin/testů.

**Postup:** Připraví setup/teardown, helpers a skupiny notifier/widget/struktura.

**Účinky:** Při skutečném budoucím spuštění by používal mock prefs a fake klienty.

**Chyby a meze:** V tomto dokumentačním běhu pouze staticky přečteno, test nebyl vykonán.

**Volající a návaznosti:** Flutter test runner při explicitním oprávněném spuštění.

**Životní cyklus a souběh:** Není to průchod celého Dashboardu, telefonu ani produkčního serveru.

<a id="symbol-8cfa6d8cbeac514c"></a>
### `main.@setUp:1`

**ID:** `SYMBOL-8cfa6d8cbeac514c`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:33`.

```dart
()
```

**Účel:** Nastaví izolovaný stav před každým testem obnovy.

**Vstupy:** Lokální proměnná ted a singleton ObnovaPrehledu.

**Výstup:** void.

**Postup:** Vrátí ted na 25.10.2026 08:00, vloží clock, nastaví prázdné mock prefs a resetStatic.

**Účinky:** Pouze testový stav a mock preference při skutečném test běhu.

**Chyby a meze:** Reset singletonu neodhlásí uniklé odběratele; cleanup widgetů je samostatný.

**Volající a návaznosti:** setUp callback v main.

**Životní cyklus a souběh:** Příprava byla přečtena, nikoli spuštěna dokumentátorem.

<a id="symbol-3da5729068708f2a"></a>
### `main.@setUp:1.@hodiny:1`

**ID:** `SYMBOL-3da5729068708f2a`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:35`.

```dart
()
```

**Účel:** Dodá singletonu ovladatelné testové hodiny.

**Vstupy:** Zachycená proměnná ted.

**Výstup:** DateTime aktuální testová hodnota.

**Postup:** Vrátí ted.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nečte systémové hodiny ani časové pásmo serveru.

**Volající a návaznosti:** nastavProTest.hodiny v setUp.

**Životní cyklus a souběh:** Closure vidí pozdější změny ted během testu.

<a id="symbol-998bed5baafb11b6"></a>
### `main.@tearDown:1`

**ID:** `SYMBOL-998bed5baafb11b6`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:40`.

```dart
()
```

**Účel:** Vrátí hodiny singletonu do běžného režimu po testu.

**Vstupy:** ObnovaPrehledu.instance.

**Výstup:** void.

**Postup:** Zavolá nastavProTest bez hodin.

**Účinky:** Reset testových časových příznaků.

**Chyby a meze:** Neověřuje sama počet odběratelů.

**Volající a návaznosti:** tearDown v main.

**Životní cyklus a souběh:** Vykonává se až test runnerem, zde jen popsáno.

<a id="symbol-0ab635e94c2f2212"></a>
### `main.zivotniCyklus`

**ID:** `SYMBOL-0ab635e94c2f2212`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:47`.

```dart
Future<void> zivotniCyklus(WidgetTester tester, List<String> stavy)
```

**Účel:** Pošle testovanému frameworku sekvenci lifecycle zpráv.

**Vstupy:** WidgetTester a List\<String> stavy.

**Výstup:** Future\<void>.

**Postup:** Pro každý stav await handlePlatformMessage flutter/lifecycle, StringCodec; poté dvě pump.

**Účinky:** Testové platformové zprávy a vykreslení.

**Chyby a meze:** Dvě pump nejsou obecný důkaz ustálení všech síťových operací; pumpAndSettle se nepoužije.

**Volající a návaznosti:** navratZPozadi a dialogový widget test.

**Životní cyklus a souběh:** Sekvence se posílá postupně; bez skutečného telefonu.

<a id="symbol-3a77d7d6672d15fb"></a>
### `main.zivotniCyklus.@handlePlatformMessage:1`

**ID:** `SYMBOL-3a77d7d6672d15fb`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:52`.

```dart
(_)
```

**Účel:** Přijme odpověď testové lifecycle zprávy bez další akce.

**Vstupy:** Ignorovaná odpověď platform message.

**Výstup:** void.

**Postup:** Prázdné tělo.

**Účinky:** Žádný účinek.

**Chyby a meze:** Neprovádí validaci odpovědi frameworku.

**Volající a návaznosti:** handlePlatformMessage reply callback helperu.

**Životní cyklus a souběh:** Pouze testovací adaptér API.

<a id="symbol-2dd9edac4364fb60"></a>
### `main.navratZPozadi`

**ID:** `SYMBOL-2dd9edac4364fb60`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:61`.

```dart
Future<void> navratZPozadi(
    WidgetTester tester, {
    Duration pauza = const Duration(minutes: 5),
  })
```

**Účel:** Simuluje časový odstup a návrat z pozadí.

**Vstupy:** WidgetTester a pauza Duration default 5min.

**Výstup:** Future\<void>.

**Postup:** Posune ted o pauza a pošle paused, resumed přes helper.

**Účinky:** Změna fake času a testové lifecycle zprávy.

**Chyby a meze:** Nepozastaví skutečný proces na danou dobu a neprovede serverovou synchronizaci.

**Volající a návaznosti:** Sedm widgetových scénářů.

**Životní cyklus a souběh:** Jednotlivé testy mohou zadat 20s,2 min,45 min nebo 10h.

<a id="symbol-d1fffd1eb87b2160"></a>
### `main.app`

**ID:** `SYMBOL-d1fffd1eb87b2160`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:72`.

```dart
Widget app(Widget child)
```

**Účel:** Zabalí izolovanou kartu do českého testového prostředí.

**Vstupy:** Widget child.

**Výstup:** MaterialApp s českými lokalizacemi a scrollovatelným Scaffoldem.

**Postup:** Nastaví locale cs, delegates/supportedLocales a child do SingleChildScrollView.

**Účinky:** Testové UI sestavení.

**Chyby a meze:** Neobsahuje plný router, DashboardBloc ani všechny služby aplikace.

**Volající a návaznosti:** Widgetové testy náplně, připomínky, pizza a dispose.

**Životní cyklus a souběh:** Slouží k izolaci karet, ne end-to-end testu.

<a id="symbol-2cc0f1d2e07900af"></a>
### `main.@group:1`

**ID:** `SYMBOL-2cc0f1d2e07900af`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:79`.

```dart
()
```

**Účel:** Seskupí čtyři testy notifieru obnovy.

**Vstupy:** Test framework.

**Výstup:** void po registraci případů.

**Postup:** Registruje brzdu, hodiny dozadu, inactive a detached.

**Účinky:** Žádné produkční účinky.

**Chyby a meze:** Skupina nebyla v dokumentování spuštěna.

**Volající a návaznosti:** group:1 v main.

**Životní cyklus a souběh:** Oddělené malé ObnovaPrehledu instance od singleton widgetových testů.

<a id="symbol-7f67b39ae6e420e6"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-7f67b39ae6e420e6`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:80`.

```dart
()
```

**Účel:** Specifikuje brzdu od počátečního načtení i vydaného signálu.

**Vstupy:** Fake t, nový notifier a počítadlo signálů.

**Výstup:** Očekávání false v10s, true v61s, false v66s a jeden signál.

**Postup:** ZaznamenejNacteni, posuny 10+51+5 s a tři obnovPoNavratu.

**Účinky:** Jen izolované testové proměnné.

**Chyby a meze:** Přesnou hranu 60s tento případ přímo nezkouší; zde jen statické čtení očekávání.

**Volající a návaznosti:** Test brzda_60_s v první skupině.

**Životní cyklus a souběh:** Hodiny nejsou skutečné čekání.

<a id="symbol-a28656de53353b04"></a>
### `main.@group:1.@test:1.@hodiny:1`

**ID:** `SYMBOL-a28656de53353b04`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:82`.

```dart
()
```

**Účel:** Dodá hodinám brzdového testu měnitelný čas.

**Vstupy:** Zachycené t.

**Výstup:** DateTime t.

**Postup:** Přímý návrat proměnné.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neověřuje správnost systémového času.

**Volající a návaznosti:** ObnovaPrehledu konstruktor v testu brzdy.

**Životní cyklus a souběh:** T se během scénáře posouvá ručně.

<a id="symbol-d11c97ef500a597f"></a>
### `main.@group:1.@test:1.@addListener:1`

**ID:** `SYMBOL-d11c97ef500a597f`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:84`.

```dart
()
```

**Účel:** Spočítá vydané signály brzdového testu.

**Vstupy:** Zachycené int signaly.

**Výstup:** Původní hodnota postincrement, kterou VoidCallback nevyužije.

**Postup:** signaly++.

**Účinky:** Změna testového počítadla.

**Chyby a meze:** Není to počet úspěšných fetchů karet.

**Volající a návaznosti:** signal.addListener v testu brzdy.

**Životní cyklus a souběh:** Listener je synchronní při změně ValueNotifier.

<a id="symbol-dc45e12607d4a1d8"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-dc45e12607d4a1d8`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:96`.

```dart
()
```

**Účel:** Specifikuje obejití brzdy po posunu hodin dozadu.

**Vstupy:** Fake t a nový notifier po zaznamenejNacteni.

**Výstup:** Očekává obnovPoNavratu=true po t-1 h.

**Postup:** Inicializuje čas, posune jej zpět a ověří návratovou hodnotu.

**Účinky:** Jen testový notifier.

**Chyby a meze:** Neprokazuje chování DST nebo reálného nastavování hodin telefonu.

**Volající a návaznosti:** Druhý test notifier skupiny.

**Životní cyklus a souběh:** Pouze staticky vyhodnocený testový záměr, bez běhu.

<a id="symbol-7dc2cae14872023e"></a>
### `main.@group:1.@test:2.@hodiny:1`

**ID:** `SYMBOL-7dc2cae14872023e`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:98`.

```dart
()
```

**Účel:** Poskytne proměnné hodiny pro test posunu dozadu.

**Vstupy:** Zachycené t.

**Výstup:** DateTime.

**Postup:** Vrátí t.

**Účinky:** Bez vedlejších účinků.

**Chyby a meze:** Nečte Android ani NTP.

**Volající a návaznosti:** Konstruktor notifieru druhého testu.

**Životní cyklus a souběh:** Po odečtení hodiny closure vrací novou hodnotu.

<a id="symbol-23f7ed40dc7ca538"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-23f7ed40dc7ca538`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:103`.

```dart
()
```

**Účel:** Specifikuje rozdíl dialogového a skutečného návratu.

**Vstupy:** Nový notifier, fake čas a počítadlo.

**Výstup:** Očekává 0 po inactive/resumed a1 po inactive/hidden/paused/resumed.

**Postup:** Posune 5min, předá dvě odlišné sekvence a porovná signaly.

**Účinky:** Změna izolovaného notifieru a počítadla.

**Chyby a meze:** Platí jen pro tento notifier, nikoli všechny resumed činnosti rodičovského Dashboardu.

**Volající a návaznosti:** Třetí test první skupiny.

**Životní cyklus a souběh:** Přímé volání metod, bez platform messengeru a sítě.

<a id="symbol-aec788aa7efe2408"></a>
### `main.@group:1.@test:3.@hodiny:1`

**ID:** `SYMBOL-aec788aa7efe2408`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:105`.

```dart
()
```

**Účel:** Dodá čas pro test dialogu proti pozadí.

**Vstupy:** Zachycené t.

**Výstup:** DateTime t.

**Postup:** Přímý návrat.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neřeší skutečné zpoždění fetchů.

**Volající a návaznosti:** Konstruktor ObnovaPrehledu v inactive testu.

**Životní cyklus a souběh:** Umožňuje ruční posun 5min.

<a id="symbol-9e527973f023121f"></a>
### `main.@group:1.@test:3.@addListener:1`

**ID:** `SYMBOL-9e527973f023121f`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:107`.

```dart
()
```

**Účel:** Eviduje signály pro rozlišení skutečného pozadí.

**Vstupy:** Lokální signaly.

**Výstup:** Nevyužitá původní int hodnota po postincrement.

**Postup:** signaly++.

**Účinky:** Testové počítadlo.

**Chyby a meze:** Nevyjadřuje počet síťových požadavků celého Dashboardu.

**Volající a návaznosti:** signal listener v inactive testu.

**Životní cyklus a souběh:** Přímá synchronní reakce na notifier.

<a id="symbol-d632f28706053925"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-d632f28706053925`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:125`.

```dart
()
```

**Účel:** Specifikuje obnovu po detached návratu.

**Vstupy:** Notifier s pevným syntetickým časem a počítadlo.

**Výstup:** Očekává jeden signál po detached/resumed.

**Postup:** Připojí listener a předá oba stavy.

**Účinky:** Izolovaný testový stav.

**Chyby a meze:** Komentář o Android Activity není test skutečného ukončení Activity.

**Volající a návaznosti:** Čtvrtý test notifier skupiny.

**Životní cyklus a souběh:** Statické očekávání bylo přečteno, nevykonáno.

<a id="symbol-7435617971637661"></a>
### `main.@group:1.@test:4.@hodiny:1`

**ID:** `SYMBOL-7435617971637661`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:128`.

```dart
()
```

**Účel:** Dodá pevný čas testu detached.

**Vstupy:** Bez parametrů.

**Výstup:** DateTime 25. 10. 2026 09:00.

**Postup:** Vytvoří stejnou lokální hodnotu při každém volání.

**Účinky:** Jen alokace.

**Chyby a meze:** Neprokazuje práci s časovou zónou ani změnou letního času.

**Volající a návaznosti:** Konstruktor notifieru detached testu.

**Životní cyklus a souběh:** Notifier před scénářem nemá zaznamenaný poslední čas.

<a id="symbol-1c6ca7b80798d17a"></a>
### `main.@group:1.@test:4.@addListener:1`

**ID:** `SYMBOL-1c6ca7b80798d17a`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:130`.

```dart
()
```

**Účel:** Spočítá detached signály.

**Vstupy:** Zachycené signaly.

**Výstup:** Nevyužitá původní hodnota postincrement.

**Postup:** signaly++.

**Účinky:** Testový čítač.

**Chyby a meze:** Nejde o potvrzené dokončení obnovy dat.

**Volající a návaznosti:** Listener detached testu.

**Životní cyklus a souběh:** Synchronní s vydáním signálu.

<a id="symbol-d557f9aaaef0114c"></a>
### `main.@group:2`

**ID:** `SYMBOL-d557f9aaaef0114c`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:138`.

```dart
()
```

**Účel:** Seskupí izolované widgetové scénáře obnovy karet.

**Vstupy:** Test framework a místní helpery.

**Výstup:** void po registraci sedmi testWidgets.

**Postup:** Registruje náplně, brzdu, dialog, chybu, připomínku, pizza a dispose.

**Účinky:** Při běhu jen testové UI a override data.

**Chyby a meze:** Nepokrývá vykreslení všech 11 karet v jedné aplikaci.

**Volající a návaznosti:** group:2 v main.

**Životní cyklus a souběh:** Žádný z případů nebyl v tomto dokumentačním běhu spuštěn.

<a id="symbol-1ba3f86dc5a49603"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-1ba3f86dc5a49603`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:140`.

```dart
(tester)
```

**Účel:** Specifikuje nové množství náplně po návratu.

**Vstupy:** WidgetTester, fake loadPens,200→188 U.

**Výstup:** Očekává 2volání a188 U místo 200 U po 5min.

**Postup:** Pump izolované karty, změna zbyva, navratZPozadi a textové assertions.

**Účinky:** Testová cache a UI.

**Chyby a meze:** Nezapisuje skutečnou dávku; změnu zůstatku simuluje přímo proměnnou.

**Volající a návaznosti:** První testWidgets náplně.

**Životní cyklus a souběh:** Kontroluje zobrazení a počet loader volání, nikoli serverové účetnictví.

<a id="symbol-2c41388c2cb12796"></a>
### `main.@group:2.@testWidgets:1.@loadPens:1`

**ID:** `SYMBOL-2c41388c2cb12796`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:146`.

```dart
()
```

**Účel:** Vrátí měnitelnou syntetickou náplň a počítá načtení.

**Vstupy:** Zachycené zbyva a volani.

**Výstup:** Future<List\<PenConfig>> s jedním _pero(zbyva).

**Postup:** Zvýší volani a vrátí seznam.

**Účinky:** Pouze testové počítadlo.

**Chyby a meze:** Nemá síť ani skutečné UserSettingsService úložiště.

**Volající a návaznosti:** loadPens override prvního widget testu.

**Životní cyklus a souběh:** Každé nové volání čte aktuální zbyva.

<a id="symbol-e6f2e22794bc7d5a"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-e6f2e22794bc7d5a`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:168`.

```dart
(tester)
```

**Účel:** Specifikuje odmítnutí rychlého návratu a následné povolení.

**Vstupy:** WidgetTester a počítaný fake loader.

**Výstup:** Očekává 1volání po 20s a2 po dalších 2min.

**Postup:** Pump karty, návrat 20s, pak návrat 2min a asserts.

**Účinky:** Testové UI a čas.

**Chyby a meze:** Nezkouší přesnou 60s hranici.

**Volající a návaznosti:** Druhý widget test.

**Životní cyklus a souběh:** Používá singleton a initState zaznamenání času.

<a id="symbol-73c3de5a8271eb01"></a>
### `main.@group:2.@testWidgets:2.@loadPens:1`

**ID:** `SYMBOL-73c3de5a8271eb01`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:173`.

```dart
()
```

**Účel:** Poskytne stálou náplň pro test rychlých návratů.

**Vstupy:** Zachycené volani.

**Výstup:** Future seznam jednoho pera 200U.

**Postup:** Inkrement počtu a _pero(200).

**Účinky:** Testový čítač.

**Chyby a meze:** Data nejsou z NFC ani API.

**Volající a návaznosti:** loadPens druhého widget testu.

**Životní cyklus a souběh:** Mění se jen počet fetchů, nikoli obsah náplně.

<a id="symbol-b472fbf2d34db188"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-b472fbf2d34db188`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:191`.

```dart
(tester)
```

**Účel:** Specifikuje, že dialog sám neobnoví izolovanou náplň.

**Vstupy:** WidgetTester, loader a fake čas+5 min.

**Výstup:** Očekává stále 1 volání po inactive/resumed.

**Postup:** Pump náplně, posun času, platform lifecycle helper a assertion.

**Účinky:** Testové lifecycle zprávy.

**Chyby a meze:** Nelze tím zobecnit zákaz veškeré sítě rodičovského Dashboardu po dialogu.

**Volající a návaznosti:** Třetí widget test.

**Životní cyklus a souběh:** Vykreslena je jen CartridgeStatusCard, nikoli celá stránka.

<a id="symbol-277f98303ac1107d"></a>
### `main.@group:2.@testWidgets:3.@loadPens:1`

**ID:** `SYMBOL-277f98303ac1107d`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:196`.

```dart
()
```

**Účel:** Dodá náplň a čítač pro dialogový test.

**Vstupy:** Zachycené volani.

**Výstup:** Future seznam pera 200U.

**Postup:** Zvýší volani a vrátí syntetický PenConfig.

**Účinky:** Testové počítadlo.

**Chyby a meze:** Nevytváří skutečnou konfiguraci pera.

**Volající a návaznosti:** loadPens třetího widget testu.

**Životní cyklus a souběh:** Stejný obsah dovoluje rozlišit jen počet obnovení.

<a id="symbol-bc3060ffaa094fea"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-bc3060ffaa094fea`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:215`.

```dart
(tester)
```

**Účel:** Specifikuje zachování poslední náplně při chybě obnovy.

**Vstupy:** WidgetTester, fake loader a přepínatelný chyba flag.

**Výstup:** Očekává 150 U před i po selhaném návratovém fetch.

**Postup:** Nejprve úspěšný pump, pak chyba=true a návrat z pozadí.

**Účinky:** Testový UI stav a vyvolaná syntetická výjimka.

**Chyby a meze:** Neověřuje chování všech ostatních loaderů ani skutečné selhání disku.

**Volající a návaznosti:** Čtvrtý widget test.

**Životní cyklus a souběh:** Pouze staticky přečtený důkazní scénář, ne nový testový výsledek.

<a id="symbol-a22f166c3d1a3121"></a>
### `main.@group:2.@testWidgets:4.@loadPens:1`

**ID:** `SYMBOL-a22f166c3d1a3121`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:220`.

```dart
()
```

**Účel:** Simuluje úspěšné načtení nebo chybu náplně.

**Vstupy:** Zachycené chyba bool.

**Výstup:** Future seznam pera 150U, nebo Exception úložiště nedostupné.

**Postup:** Pokud chyba vyhodí, jinak vrátí _pero(150).

**Účinky:** Jen syntetická testová výjimka.

**Chyby a meze:** Nepřistupuje ke skutečnému úložišti.

**Volající a návaznosti:** loadPens testu zachování dat.

**Životní cyklus a souběh:** Chyba nastane až při dalším volání po přepnutí flagu.

<a id="symbol-0f410a23ee6ec01e"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-0f410a23ee6ec01e`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:241`.

```dart
(tester)
```

**Účel:** Specifikuje novou zrušenou připomínku a její zmizení další den.

**Vstupy:** Mock prefs, WidgetTester a fake ted 21:00.

**Výstup:** Očekává text dávky10U21:30/připomínky22:00 po 45min a prázdno po dalších 10h.

**Postup:** Nastaví mock reminder, long typ; pump řádku; zapíše syntetické zrušení; dva návraty a text/key asserts.

**Účinky:** Zápisy pouze mock prefs při skutečném test běhu.

**Chyby a meze:** Nevyvolává skutečnou notifikaci ani skutečný inzulinový záznam.

**Volající a návaznosti:** Pátý widget test.

**Životní cyklus a souběh:** Kalendářní rollover je testovaný scénář; DST přechod tím není samostatně ověřen.

<a id="symbol-f2e3375164551ad8"></a>
### `main.@group:2.@testWidgets:5.@nyni:1`

**ID:** `SYMBOL-f2e3375164551ad8`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:250`.

```dart
()
```

**Účel:** Dodá ovladatelný čas řádku zrušené připomínky.

**Vstupy:** Zachycené ted.

**Výstup:** DateTime.

**Postup:** Přímý návrat proměnné.

**Účinky:** Bez zápisu.

**Chyby a meze:** Neobnovuje připomínku sama.

**Volající a návaznosti:** nyni callback PripominkaDavkyZrusenaRadek v testu.

**Životní cyklus a souběh:** Vidí následné posuny 45min a10h.

<a id="symbol-e7b2973e1a2498ed"></a>
### `main.@group:2.@testWidgets:6`

**ID:** `SYMBOL-e7b2973e1a2498ed`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:289`.

```dart
(tester)
```

**Účel:** Specifikuje nový pizza dotaz po návratu.

**Vstupy:** WidgetTester a _FakePizzaClient override.

**Výstup:** Očekává dotazu 1→2 a objevení karty po doplnění syntetické položky.

**Postup:** Nastaví override, naplánuje úklid, pump prázdna, přidá PizzaDotaz a simuluje návrat.

**Účinky:** Jen fake klient a UI.

**Chyby a meze:** Neprovádí označení skutečné dávky ani skutečné HTTP.

**Volající a návaznosti:** Šestý widget test.

**Životní cyklus a souběh:** Ověřovaný scénář se týká fetch/viditelnosti, ne klasifikace druhé dávky serverem.

<a id="symbol-45dc0c81bf1f2c92"></a>
### `main.@group:2.@testWidgets:6.@addTearDown:1`

**ID:** `SYMBOL-45dc0c81bf1f2c92`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:292`.

```dart
()
```

**Účel:** Odstraní testový pizza override po scénáři.

**Vstupy:** Statické PizzaDavkaDotazKarta.clientOverride.

**Výstup:** Přiřazovací výraz null, ignorovaný runnerem.

**Postup:** Nastaví clientOverride=null.

**Účinky:** Testový statický stav.

**Chyby a meze:** Neodpojuje skutečný účet nebo API klient jiné aplikace.

**Volající a návaznosti:** addTearDown v pizza widget testu.

**Životní cyklus a souběh:** Úklid nastane i při selhání testu podle test frameworku.

<a id="symbol-6d49485fad4bd3dc"></a>
### `main.@group:2.@testWidgets:7`

**ID:** `SYMBOL-6d49485fad4bd3dc`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:316`.

```dart
(tester)
```

**Účel:** Specifikuje odhlášení karty po odstranění widgetu.

**Vstupy:** WidgetTester a singleton subscriber count.

**Výstup:** Očekává počet 1 po náplni a0 po nahrazení SizedBox.

**Postup:** Pump CartridgeStatusCard, přečte count, replace a další count.

**Účinky:** Testový widget lifecycle.

**Chyby a meze:** Čítač není kontrola všech možných úniků všech 11 karet.

**Volající a návaznosti:** Sedmý widget test.

**Životní cyklus a souběh:** Kontroluje konkrétní mixin dispose jedné izolované karty.

<a id="symbol-fba934922b71869f"></a>
### `main.@group:2.@testWidgets:7.@loadPens:1`

**ID:** `SYMBOL-fba934922b71869f`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:320`.

```dart
()
```

**Účel:** Dodá statické pero pro test odhlášení.

**Vstupy:** Bez vlastních parametrů.

**Výstup:** Future seznam pera 200U.

**Postup:** Vrátí _pero(200).

**Účinky:** Jen syntetická data.

**Chyby a meze:** Nemá počítadlo ani síťové účinky.

**Volající a návaznosti:** loadPens override dispose testu.

**Životní cyklus a souběh:** Obsah je vedlejší vůči cíli kontroly počtu odběratelů.

<a id="symbol-a1298e8f1cb48a05"></a>
### `main.@group:3`

**ID:** `SYMBOL-a1298e8f1cb48a05`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:336`.

```dart
()
```

**Účel:** Seskupí zdrojové kontroly napojení karet a hranice obnovy.

**Vstupy:** Test framework a bezpečné soubory zdrojového stromu.

**Výstup:** void po registraci dvou testů.

**Postup:** Definuje zdroj/maMixin a registruje wiring a string exclusion případy.

**Účinky:** Při budoucím test běhu čte zdrojové soubory.

**Chyby a meze:** Nejde o úplnou analýzu call graphu ani vykonání alarmů.

**Volající a návaznosti:** group:3 v main.

**Životní cyklus a souběh:** Relativní cesty předpokládají pracovní adresář mobile.

<a id="symbol-67500d633c1623db"></a>
### `main.@group:3.zdroj`

**ID:** `SYMBOL-67500d633c1623db`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:337`.

```dart
String zdroj(String cesta)
```

**Účel:** Přečte zdrojový text pro strukturní test.

**Vstupy:** String cesta relativní k pracovnímu adresáři test runneru.

**Výstup:** String File(cesta).readAsStringSync().

**Postup:** Synchronní čtení UTF textu přes Dart File.

**Účinky:** Jen čtení zdroje.

**Chyby a meze:** IO chyby nejsou místně zachyceny a test by selhal.

**Volající a návaznosti:** maMixin wiring test a alarm string exclusion test.

**Životní cyklus a souběh:** Helper nebyl dokumentátorem vykonán.

<a id="symbol-aad818c0baf92e15"></a>
### `main.@group:3.maMixin`

**ID:** `SYMBOL-aad818c0baf92e15`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:340`.

```dart
void maMixin(String src, String trida)
```

**Účel:** Ověří výskyt mixinu v deklaraci konkrétní třídy.

**Vstupy:** Zdrojový text src a název trida.

**Výstup:** void s testovými expect.

**Postup:** Najde regex class+jméno+wordboundary, vezme text do první { a hledá ObnovaPrehleduMixin.

**Účinky:** Jen testové assertions.

**Chyby a meze:** Kontrola hlavičky neověřuje těla hooků, síť ani úspěšnou obnovu.

**Volající a návaznosti:** Wiring test sedmi Dashboard a čtyř externích stavů.

**Životní cyklus a souběh:** Jde o textovou kontrolu, nikoli nový Dart parser.

<a id="symbol-85099abedd3625b1"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-85099abedd3625b1`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:353`.

```dart
()
```

**Účel:** Specifikuje přítomnost mixinu ve všech vyjmenovaných kartách.

**Vstupy:** Čtyři druhy zdrojů a seznam 11 stavových tříd.

**Výstup:** Očekává hlavičky s ObnovaPrehleduMixin.

**Postup:** Čte celý Dashboard a7stavů, potom sensor, pizza, připomínku, penunknown a maMixin.

**Účinky:** Jen čtení source a asserts při test běhu.

**Chyby a meze:** Přítomnost mixinu sama nedokládá správné volání konkrétního loaderu.

**Volající a návaznosti:** První strukturní test.

**Životní cyklus a souběh:** Čtyři externí source jsou pouze kontext této oblasti 323 jednotek.

<a id="symbol-01f2e7319b8019cb"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-01f2e7319b8019cb`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:384`.

```dart
()
```

**Účel:** Specifikuje nepřítomnost názvu obnovovacího modulu ve dvou službách.

**Vstupy:** BackgroundCgmService a InsulinDoseReminderService source text.

**Výstup:** Očekává not contains('obnova_prehledu').

**Postup:** Projde dvě cesty a porovná text.

**Účinky:** Jen statické čtení zdrojů při test běhu.

**Chyby a meze:** Není to průkaz všech transitivních závislostí ani klinické bezpečnosti.

**Volající a návaznosti:** Druhý strukturní test.

**Životní cyklus a souběh:** Tvrzení omezeno na konkrétní string a dva soubory.

<a id="symbol-4ff19a45052fbf32"></a>
### `_pero`

**ID:** `SYMBOL-4ff19a45052fbf32`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:399`.

```dart
PenConfig _pero(double zbyva)
```

**Účel:** Vytvoří syntetické sledované pero pro widgetové testy.

**Vstupy:** double zbyva U.

**Výstup:** PenConfig SN-1, Rychlé, rapid, trackingtrue, full 300, threshold 20.

**Postup:** Předá konstantní vlastnosti a zbyva do konfigurace.

**Účinky:** Jen testová alokace.

**Chyby a meze:** Není to skutečný serial ani ověřený fyzický stav pera.

**Volající a návaznosti:** Všechny loadPens override nového testu.

**Životní cyklus a souběh:** Množství lze měnit bez skutečného dávkového odečtu.

<a id="symbol-a2d6892aa8689112"></a>
### `_FakePizzaClient`

**ID:** `SYMBOL-a2d6892aa8689112`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:409`.

```dart
class _FakePizzaClient extends PizzaLabelApiClient
```

**Účel:** Nahrazuje pizza API lokálním testovým seznamem.

**Vstupy:** polozky a čítač dotazu.

**Výstup:** _FakePizzaClient odvozený od PizzaLabelApiClient.

**Postup:** Překryje dotazy, label a nastav bez síťových operací.

**Účinky:** Pouze lokální stav testu.

**Chyby a meze:** Založení Dio v parent konstruktoru neznamená skutečný request těchto override metod.

**Volající a návaznosti:** Pizza widget test.

**Životní cyklus a souběh:** Pouze testová dependency, ne produkční cesta.

<a id="symbol-2e240d8338d907a8"></a>
### `_FakePizzaClient.new`

**ID:** `SYMBOL-2e240d8338d907a8`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:410`.

```dart
_FakePizzaClient() : super(dio: Dio())
```

**Účel:** Inicializuje fake klienta s nevolaným transportem.

**Vstupy:** Bez parametrů.

**Výstup:** _FakePizzaClient s Dio pro základní konstruktor.

**Postup:** super(dio:Dio()).

**Účinky:** Alokace klienta.

**Chyby a meze:** Neotevírá spojení jen samotnou konstrukcí.

**Volající a návaznosti:** Pizza widget test.

**Životní cyklus a souběh:** Override metody používají lokální data.

<a id="symbol-e5dbae3b966881fb"></a>
### `_FakePizzaClient.dotazy`

**ID:** `SYMBOL-e5dbae3b966881fb`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:416`.

```dart
Future<List<PizzaDotaz>> dotazy({Duration? timeout})
```

**Účel:** Vrátí aktuální syntetické pizza dotazy a zvýší počítadlo.

**Vstupy:** Nullable timeout přijatý kvůli shodě API, nepoužitý.

**Výstup:** Future<List\<PizzaDotaz>> polozky.

**Postup:** dotazu++ a return polozky.

**Účinky:** Testový čítač.

**Chyby a meze:** Timeout se nevynucuje a data se nekopírují.

**Volající a návaznosti:** Pizza karta přes testový clientOverride.

**Životní cyklus a souběh:** Další volání vidí změněný seznam polozky.

<a id="symbol-b359d05c079883ca"></a>
### `_FakePizzaClient.label`

**ID:** `SYMBOL-b359d05c079883ca`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:422`.

```dart
Future<String?> label(int serverDoseId)
```

**Účel:** Simuluje chybějící označení pizza dávky.

**Vstupy:** int serverDoseId, zde ignorovaný.

**Výstup:** Future<String?> dokončená s null.

**Postup:** Async arrow vrátí null.

**Účinky:** Bez zápisu a sítě.

**Chyby a meze:** Neprovádí skutečné dohledání dávky.

**Volající a návaznosti:** Případný label lookup testované pizza karty.

**Životní cyklus a souběh:** Jen fake kontrakt testu obnovy.

<a id="symbol-71a67700102fb4eb"></a>
### `_FakePizzaClient.nastav`

**ID:** `SYMBOL-71a67700102fb4eb`. **Zdroj:** `mobile/test/presentation/dashboard/obnova_prehledu_po_navratu_2026_10_25_test.dart:425`.

```dart
Future<void> nastav(int serverDoseId, String? label)
```

**Účel:** Přijme změnu pizza labelu bez skutečného uložení.

**Vstupy:** serverDoseId a nullable label, oba ignorované.

**Výstup:** Future\<void> úspěšně dokončená.

**Postup:** Prázdné async tělo.

**Účinky:** Žádná perzistence ani HTTP.

**Chyby a meze:** Úspěch fake není důkaz funkčního serverového označení.

**Volající a návaznosti:** Případná interakce pizza karty v test prostředí.

**Životní cyklus a souběh:** Test obnovy tuto metodu nepotřebuje k zápisu reálných dat.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `_FakePizzaClient.polozky`

**Typ:** `List<PizzaDotaz>`. **Deklarovaný inicializátor:** `const <PizzaDotaz>[]`.

Syntetické pizza dotazy vracené fake klientem.

Mutable testový seznam defaultconstprázdný; widget test jej později nahradí jedním objektem, bez HTTP.

### `_FakePizzaClient.dotazu`

**Typ:** `int`. **Deklarovaný inicializátor:** `0`.

Počet volání fake dotazy.

Mutable testový int default 0; inkrement každého dotazy, nejde o skutečnou telemetrii.
