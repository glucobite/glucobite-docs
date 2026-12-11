# Mobilní karta evidence senzorových relací

Přípravný zdrojový návrh z24.10.2026:74nových individuálních významů,27callback rolí. Dvě původní časové funkce a jejich runtime evidence se nemění. [Technický tok](../../technika/senzorove-relace-ui.md).

Celý zdroj `mobile/lib/presentation/pages/cgm/sensor_session_card.dart` má 1126řádků,SHA `ab63ec63c88840281bcb0e589bda857de776eac64c480767e67b434c172ac376`. Původních 76ID/signatur/spanů zůstává; vlastní declaration pole odděluje dokumentaci a anotace od skutečného začátku deklarace. Aplikace se nespouštěla.

<a id="symbol-c383312384f73646"></a>
## sensorPresetLabel

`SYMBOL-c383312384f73646` · `function` · řádky 65–69.

```dart
/// Název modelu senzoru. ⚠️ Katalog názvů bydlí v
/// [SensorSessionService.modelLabels] — tady je jen průchozí alias, aby se
/// karta a text připomínky nemohly rozejít (připomínka o UI katalogu neví,
/// běží i z background isolatu).
String sensorPresetLabel(String? key)
```

**Účel:** Předá model centrálnímu katalogu názvů.

**Vstupy:** Nullable key.

**Výstup:** String služby labelFor.

**Postup:** Přímá delegace na katalog názvů služby, nikoli hledání mezi pěti UI presety. syai_tag se zobrazí jako Syai Tag a syai jako Syai.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Unknown/null→české Senzor.

**Volající a souvislosti:** Hub,detail,dashboard.

**Čas, účty a souběh:** Statický lookup nepotvrzuje fyzický typ.

<a id="symbol-3ff57f91f4801f13"></a>
## sensorDurationHelperText

`SYMBOL-3ff57f91f4801f13` · `function` · řádky 71–74.

```dart
/// Nápověda k poli „Životnost (dní)" — skládá se z [kSensorPresets], ať
/// nezůstane viset na staré hodnotě, když se katalog změní.
String sensorDurationHelperText()
```

**Účel:** Sestaví nápovědu životnosti z nabízeného katalogu.

**Vstupy:** Pět kSensorPresets z centrálních názvů a dnů: Libre 2 Plus, Libre 3, Dexcom ONE+, Dexcom G7 a Syai Tag. Syai Tag nese softwarový výchozí údaj 14 dní.

**Výstup:** Řetězec label+days oddělený ·.

**Postup:** Map a join v pořadí presetů.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Jednotku dní nelokalizuje;jen názvy a čísla.

**Volající a souvislosti:** Pole životnosti v modalu.

**Čas, účty a souběh:** Vlastní aplikační hodnoty,ne výrobní potvrzení.

<a id="symbol-ffed369a1be350d1"></a>
## sensorDurationHelperText.@map:1

`SYMBOL-ffed369a1be350d1` · `callback` · řádky 74–74.

```dart
(p)
```

Stabilní role: `sensor-card.helper.format-preset`.

**Účel:** Formátuje jeden model v nápovědě.

**Vstupy:** Preset p.

**Výstup:** Label+mezera+days.

**Postup:** Interpolace dvou polí.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Typovaný record bez parsování.

**Volající a souvislosti:** Map helper textu.

**Čas, účty a souběh:** Pořadí určí seznam.

<a id="symbol-b74c73a11f29e36d"></a>
## SensorSessionHubCard

`SYMBOL-b74c73a11f29e36d` · `class` · řádky 77–89.

```dart
class SensorSessionHubCard
```

**Účel:** Zpřístupní evidenci životnosti v senzorovém hubu.

**Vstupy:** Optional key.

**Výstup:** StatefulWidget.

**Postup:** Vlastní State načítá seznam,návrh a živé rodiny.

**Vedlejší účinky:** Lifecycle spustí čtení a listener.

**Chyby a meze:** Samostatné delete/end tlačítko ve skutečném UI není.

**Volající a souvislosti:** SensorHubPage sekce sensorLifetime.

**Čas, účty a souběh:** Evidence je oddělená od připojení CGM.

<a id="symbol-f1701ef11a26697f"></a>
## SensorSessionHubCard.new

`SYMBOL-f1701ef11a26697f` · `constructor` · řádky 85–85.

```dart
const SensorSessionHubCard({super.key})
```

**Účel:** Sestaví vstup hub karty.

**Vstupy:** Optional key.

**Výstup:** Const widget.

**Postup:** Předá key rodiči.

**Vedlejší účinky:** Bez čtení dat.

**Chyby a meze:** Žádná vlastní validace.

**Volající a souvislosti:** Const instance v SensorHubPage.

**Čas, účty a souběh:** Služba se hledá až při load.

<a id="symbol-ab2205c59a9f7188"></a>
## SensorSessionHubCard.createState

`SYMBOL-ab2205c59a9f7188` · `method` · řádky 87–88.

```dart
@override
  State<SensorSessionHubCard> createState()
```

**Účel:** Vytvoří místní stav karty.

**Vstupy:** Widget instance.

**Výstup:** Nový _SensorSessionHubCardState.

**Postup:** Vrátí novou instanci.

**Vedlejší účinky:** Zatím bez listeneru.

**Chyby a meze:** DI je až ve State.

**Volající a souvislosti:** Flutter lifecycle.

**Čas, účty a souběh:** Každé nové připojení začíná prázdným snapshotem.

<a id="symbol-4533b5bb2fe18a0e"></a>
## _SensorSessionHubCardState

`SYMBOL-4533b5bb2fe18a0e` · `class` · řádky 91–424.

```dart
class _SensorSessionHubCardState
```

**Účel:** Drží aktivní seznam,živé rodiny a návrh aktivace.

**Vstupy:** Služba,LLU info a live helper.

**Výstup:** Loading/prázdno/řádky/návrh.

**Postup:** Init+revision načítají;build skládá UI akce.

**Vedlejší účinky:** Čtení dat a případné potvrzené zápisy.

**Chyby a meze:** Chybu jen skryje ukončením loading;bez epoch a busy pro návrh.

**Volající a souvislosti:** State hub karty.

**Čas, účty a souběh:** Překryté load mohou commitnout starší snapshot;mounted není ochrana pořadí/účtu.

<a id="symbol-7f673a21276c25ca"></a>
## _SensorSessionHubCardState.initState

`SYMBOL-7f673a21276c25ca` · `method` · řádky 102–107.

```dart
@override
  void initState()
```

**Účel:** Přihlásí listener a spustí první načtení.

**Vstupy:** State a revision notifier.

**Výstup:** void.

**Postup:** super→addListener→_load bez await.

**Vedlejší účinky:** Subscription a async load.

**Chyby a meze:** Load chyby tlumí.

**Volající a souvislosti:** Flutter init.

**Čas, účty a souběh:** Bez periodického timeru.

<a id="symbol-8154e11bbd39b50e"></a>
## _SensorSessionHubCardState.dispose

`SYMBOL-8154e11bbd39b50e` · `method` · řádky 109–113.

```dart
@override
  void dispose()
```

**Účel:** Odhlásí listener zaniklé karty.

**Vstupy:** State.

**Výstup:** void.

**Postup:** removeListener→super.

**Vedlejší účinky:** Zruší subscription.

**Chyby a meze:** Běžící load/HTTP nezruší.

**Volající a souvislosti:** Flutter dispose.

**Čas, účty a souběh:** Pozdější mounted guard chrání jen UI.

<a id="symbol-b2cfa20ae4b4a017"></a>
## _SensorSessionHubCardState._onRevision

`SYMBOL-b2cfa20ae4b4a017` · `method` · řádky 115–117.

```dart
void _onRevision()
```

**Účel:** Obnoví snapshot po revizi evidence.

**Vstupy:** Událost notifieru.

**Výstup:** void.

**Postup:** Mounted→_load bez await.

**Vedlejší účinky:** Další čtení a GET návrhu.

**Chyby a meze:** Bez debounce nebo dalšího catch.

**Volající a souvislosti:** Listener z init.

**Čas, účty a souběh:** Více revizí může spustit souběžná načtení.

<a id="symbol-f827275fff25fa37"></a>
## _SensorSessionHubCardState._load

`SYMBOL-f827275fff25fa37` · `method` · řádky 119–141.

```dart
Future<void> _load()
```

**Účel:** Načte aktivní seznam,živé rodiny a návrh.

**Vstupy:** DI služba a dosavadní State.

**Výstup:** Future\<void> a případný commit UI.

**Postup:** getActive→liveFamilies→server detected;null dovolí local fallback;mounted→commit,tracked návrh schová.

**Vedlejší účinky:** Prefs/DAO a GET návrhu;setState.

**Chyby a meze:** Catch pouze loadingfalse,stará data ponechá;fetchDetected chybu mění na null.

**Volající a souvislosti:** Init,revision,openSheet,acceptDetected.

**Čas, účty a souběh:** Opakování nezapíná spinner;bez epoch/generation,pozdní starý load může přepsat nový.

<a id="symbol-dc79f70a52f20e6c"></a>
## _SensorSessionHubCardState._load.@setState:1

`SYMBOL-dc79f70a52f20e6c` · `callback` · řádky 131–137.

```dart
()
```

Stabilní role: `sensor-card.hub.load.commit-snapshot`.

**Účel:** Zveřejní načtený snapshot.

**Vstupy:** Sessions,live,detected.

**Výstup:** void.

**Postup:** Přiřadí pole;tracked nebo chybějící návrh null;loadingfalse.

**Vedlejší účinky:** Rebuild.

**Chyby a meze:** Neověřuje znovu revision/účet.

**Volající a souvislosti:** Úspěšný load po mounted.

**Čas, účty a souběh:** Čtené zdroje nejsou společná transakce.

<a id="symbol-1f276ad0249d73d8"></a>
## _SensorSessionHubCardState._load.@setState:2

`SYMBOL-1f276ad0249d73d8` · `callback` · řádky 139–139.

```dart
()
```

Stabilní role: `sensor-card.hub.load.finish-error`.

**Účel:** Skryje spinner po chybě.

**Vstupy:** Dosavadní State.

**Výstup:** void.

**Postup:** Pouze loadingfalse.

**Vedlejší účinky:** Rebuild bez error textu.

**Chyby a meze:** Nevynuluje starý snapshot.

**Volající a souvislosti:** Catch load po mounted.

**Čas, účty a souběh:** První chyba může vypadat jako prázdná evidence.

<a id="symbol-631cb6cfb8e181e0"></a>
## _SensorSessionHubCardState._localLluCandidate

`SYMBOL-631cb6cfb8e181e0` · `method` · řádky 143–172.

```dart
/// Fallback detekce z TELEFONNÍ LLU cesty ([LibreLinkUpService.sensorInfo]),
  /// když server o Libre connection neví. Stejná data (`sensor.sn` + `sensor.a`
  /// z `/llu/connections`), jen jiný zdroj. Pole `sensor.w` se ZÁMĚRNĚ nebere
  /// jako životnost — mobil ho pozoroval jako 60 (= minuty warm-upu, ne dny).
  Future<DetectedSensor?> _localLluCandidate(SensorSessionService svc)
```

**Účel:** Odvodí návrh z již dostupného telefonního LLU info.

**Vstupy:** Svc a LibreLinkUpService.sensorInfo.

**Výstup:** DetectedSensor nebo null.

**Postup:** Info+activated required;prázdný serial null;local dedup family libre;defaultDurationFor(libre2plus).

**Vedlejší účinky:** Čte info/místní relace;provider API sama nevolá.

**Chyby a meze:** Catchnull,bez kontroly stáří.

**Volající a souvislosti:** Load jen při null server návrhu.

**Čas, účty a souběh:** 15 dní je vlastní default,ne sensor.w ani fyzická validace.

<a id="symbol-3e55662b31e87cdc"></a>
## _SensorSessionHubCardState._openSheet

`SYMBOL-3e55662b31e87cdc` · `method` · řádky 174–189.

```dart
Future<void> _openSheet({
    SensorSession? existing,
    SensorSession? replaces,
    bool addAnother = false,
  })
```

**Účel:** Otevře modal a po nové relaci nabídne zásoby.

**Vstupy:** Existing,replaces,addAnotherfalse.

**Výstup:** Future\<void>.

**Postup:** Await sheet;mounted;created!=null askDeduction;mounted load.

**Vedlejší účinky:** Modal,možný skladový dialog/POST.

**Chyby a meze:** Bez vlastního catch propagovaných chyb.

**Volající a souvislosti:** Prázdná výměna,add a řádkové akce.

**Čas, účty a souběh:** Edit/cancel null neptá spotřebu;zavření během save ale není důkaz nezapsání.

<a id="symbol-2aaf9a168513de48"></a>
## _SensorSessionHubCardState._acceptDetected

`SYMBOL-2aaf9a168513de48` · `method` · řádky 191–220.

```dart
Future<void> _acceptDetected()
```

**Účel:** Potvrdí zobrazený Libre návrh do místní evidence.

**Vstupy:** Detected snapshot a DI služba.

**Výstup:** Future\<void>;null návrh no-op.

**Postup:** ActiveForFamily libre→cílený replace nebo add s libre2plus/auto_llu;reschedule;mounted askStock→load.

**Vedlejší účinky:** Local save/forced push,plány a volitelný consume.

**Chyby a meze:** Bez vlastního catch,busy nebo nového dedupu.

**Volající a souvislosti:** Použít u návrhu.

**Čas, účty a souběh:** Více kliknutí může zpracovat stejný snapshot;návrh fyzicky neověřuje.

<a id="symbol-dc3cd19c54cc67cc"></a>
## _SensorSessionHubCardState.build

`SYMBOL-dc3cd19c54cc67cc` · `method` · řádky 222–339.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí první načítání,evidenci a návrh.

**Vstupy:** Context,State,l10n.

**Výstup:** AppCard.

**Postup:** Loading48px;prázdno intro+výměna;jinak všechny řádky+add;návrh Teď ne/Použít.

**Vedlejší účinky:** Akce až na kliknutí.

**Chyby a meze:** L10n! předpokládána;delete tlačítko tu není.

**Volající a souvislosti:** Flutter rebuild.

**Čas, účty a souběh:** Hub live řádky neschovává;odmítnutý návrh se může při load vrátit.

<a id="symbol-8c6c612c2906022e"></a>
## _SensorSessionHubCardState.build.@onPressed:1

`SYMBOL-8c6c612c2906022e` · `callback` · řádky 253–253.

```dart
()
```

Stabilní role: `sensor-card.hub.open-first-change`.

**Účel:** Otevře první výměnu z prázdné karty.

**Vstupy:** Bez argumentu.

**Výstup:** Future\<void>.

**Postup:** _openSheet bez režimových dat.

**Vedlejší účinky:** Modal.

**Chyby a meze:** Chyby dle _openSheet.

**Volající a souvislosti:** Prázdné Vyměněn teď.

**Čas, účty a souběh:** Default služba ukončí všechny aktivní;UI vychází ze staršího prázdného snapshotu.

<a id="symbol-afbb5213600c0e68"></a>
## _SensorSessionHubCardState.build.@onPressed:2

`SYMBOL-afbb5213600c0e68` · `callback` · řádky 279–279.

```dart
()
```

Stabilní role: `sensor-card.hub.open-additional`.

**Účel:** Otevře přidání dalšího senzoru.

**Vstupy:** Bez argumentu.

**Výstup:** Future\<void>.

**Postup:** _openSheet(addAnother:true).

**Vedlejší účinky:** Modal přidání.

**Chyby a meze:** Bez dalšího ověření evidence.

**Volající a souvislosti:** Přidat další senzor.

**Čas, účty a souběh:** Add služba nic neukončuje.

<a id="symbol-47bff129dd340e4d"></a>
## _SensorSessionHubCardState.build.@onPressed:3

`SYMBOL-47bff129dd340e4d` · `callback` · řádky 316–316.

```dart
()
```

Stabilní role: `sensor-card.hub.dismiss-detected`.

**Účel:** Schová právě zobrazený návrh.

**Vstupy:** State.

**Výstup:** void.

**Postup:** SetState s clear návrhu.

**Vedlejší účinky:** Rebuild bez perzistence.

**Chyby a meze:** Žádné serverové odmítnutí.

**Volající a souvislosti:** Teď ne.

**Čas, účty a souběh:** Load může nabídnout stejný návrh znovu.

<a id="symbol-f9d3d5be0c7a3263"></a>
## _SensorSessionHubCardState.build.@onPressed:3.@setState:1

`SYMBOL-f9d3d5be0c7a3263` · `callback` · řádky 316–316.

```dart
()
```

Stabilní role: `sensor-card.hub.clear-detected-state`.

**Účel:** Vymaže lokální návrh.

**Vstupy:** Pole detected.

**Výstup:** Null přiřazení.

**Postup:** _detected=null.

**Vedlejší účinky:** Jedno UI pole.

**Chyby a meze:** Nemění aktivaci/session.

**Volající a souvislosti:** Vnořený setState Teď ne.

**Čas, účty a souběh:** Jen tento State/snapshot.

<a id="symbol-b75c86b1af704df3"></a>
## _SensorSessionHubCardState._sensorBlock

`SYMBOL-b75c86b1af704df3` · `method` · řádky 341–423.

```dart
/// Blok JEDNOHO běžícího senzoru: stav + odpočet + vlastní tlačítka.
  ///
  /// ⚠️ „Vyměněn teď" tady vždycky ukončí **jen tenhle** senzor
  /// ([SensorSession.id] jde do `replacesSessionId`). Dokud existoval jediný
  /// senzor, ukončovaly se „všechny běžící", což je při dvou souběžných tichá
  /// ztráta toho druhého i jeho připomínky.
  Widget _sensorBlock(AppLocalizations l10n, SensorSession session)
```

**Účel:** Ukáže jednu relaci s odpočtem a cílenými akcemi.

**Vstupy:** L10n a session.

**Výstup:** Column název/stav/start/délka/konec/progress.

**Postup:** Evaluate,superseded,color;auto_llu ikona;replace/edit předá tuto relaci.

**Vedlejší účinky:** Kliknutí otevírá sheet.

**Chyby a meze:** Odhad podle evidence,ne fyzického měření.

**Volající a souvislosti:** Build pro všechny aktivní.

**Čas, účty a souběh:** Bez timeru;superseded jen věta,nikoli barva/viditelnost hub řádku.

<a id="symbol-19f14de6bdbda7ea"></a>
## _SensorSessionHubCardState._sensorBlock.@onPressed:1

`SYMBOL-19f14de6bdbda7ea` · `callback` · řádky 409–409.

```dart
()
```

Stabilní role: `sensor-card.row.replace-specific`.

**Účel:** Otevře cílenou výměnu relace.

**Vstupy:** Session.

**Výstup:** Future\<void>.

**Postup:** _openSheet(replaces:session).

**Vedlejší účinky:** Modal s cílovým id.

**Chyby a meze:** Nevolá deleteSession.

**Volající a souvislosti:** Vyměněn teď v řádku.

**Čas, účty a souběh:** Ostatní aktivní cílená výměna neukončí.

<a id="symbol-d0ef2399c1be80f6"></a>
## _SensorSessionHubCardState._sensorBlock.@onPressed:2

`SYMBOL-d0ef2399c1be80f6` · `callback` · řádky 416–416.

```dart
()
```

Stabilní role: `sensor-card.row.edit-specific`.

**Účel:** Otevře úpravu relace.

**Vstupy:** Session.

**Výstup:** Future\<void>.

**Postup:** _openSheet(existing:session).

**Vedlejší účinky:** Edit modal.

**Chyby a meze:** Nevytvoří novou spotřebu.

**Volající a souvislosti:** Upravit v řádku.

**Čas, účty a souběh:** Edit vrací null,bez nového skladového dotazu.

<a id="symbol-7fe7cc5713e41626"></a>
## _stateColor

`SYMBOL-7fe7cc5713e41626` · `function` · řádky 427–434.

```dart
Color _stateColor(BuildContext context, SensorState state)
```

**Účel:** Převede odhadovaný stav na barvu.

**Vstupy:** BuildContext (paleta tématu `context.gb`) a SensorState.

**Výstup:** `gb.good` pro ok, `gb.warn` pro ending/overdue (barvy z tématu).

**Postup:** Exhaustive switch.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Overdue barva není červený glukózový alarm.

**Volající a souvislosti:** Hub a detailový widget.

**Čas, účty a souběh:** Superseded barvu nemění.

<a id="symbol-c96d344126866413"></a>
## sensorStatusText

`SYMBOL-c96d344126866413` · `function` · řádky 436–448.

```dart
/// Text stavu senzoru. ⚠️ Formulace i výpočet bydlí v
/// [SensorSessionService.statusText] — tady je jen průchozí alias, ať se
/// nedají rozejít (dřív měl detail Libre vlastní, jiný odpočet).
String sensorStatusText(
  AppLocalizations l10n,
  SensorLifetime life, {
  bool supersededByLiveSensor = false,
})
```

**Účel:** Předá odpočet společnému lokalizovanému formátovači.

**Vstupy:** L10n,life,supersededfalse.

**Výstup:** String služby statusText.

**Postup:** Delegace všech parametrů.

**Vedlejší účinky:** Bez nové evaluace.

**Chyby a meze:** Důvěřuje lifetime snapshotu.

**Volající a souvislosti:** Hub,detail,dashboard.

**Čas, účty a souběh:** Nepřidává timer.

<a id="symbol-c72b6ab910717c2f"></a>
## liveSensorFamilies

`SYMBOL-c72b6ab910717c2f` · `function` · řádky 450–499.

```dart
/// Které RODINY senzorů (`'libre'` / `'dexcom'`) uživateli PRÁVĚ TEĎ měří?
///
/// ⭐ POZITIVNÍ DETEKCE: „aktivní senzor" = **dorazila z něj nedávná hodnota**
/// ([SensorSessionService.liveDataMaxAge]), ne „má zaznamenanou životnost, která
/// ještě neuplynula". Evidence lže — senzor může mít platnou session a přitom
/// ležet v šuplíku; hodnota v databázi je důkaz, že čidlo doopravdy měří.
/// (`docs/KB-PRAVIDLO-pozitivni-detekce-2026-07-30.md`.)
///
/// Nejnovější čtení per zdroj se počítá `CgmSourceSelector.candidates` — týmž
/// kódem jako arbitráž „která hodnota je ta aktuální", takže se seznam zdrojů
/// nemůže rozejít s registrem (ruční zadání a kalibrace se odfiltrují samy).
///
/// ⛔ S ALARMY ANI S VÝBĚREM ZOBRAZENÉ GLYKÉMIE TOHLE NIC NEDĚLÁ. Slouží jen
/// k rozhodnutí, jestli má smysl připomínat zapomenutou výměnu senzoru.
///
/// Fail-safe: jakákoli chyba → prázdná množina = „nevíme o žádném živém
/// senzoru" = připomínky se chovají jako dřív (radši šum než mlčení).
Future<Set<String>> liveSensorFamilies()
```

**Účel:** Odvodí rodiny nedávných registrovaných CGM kandidátů.

**Vstupy:** DAO,lookback 3h,limit 500.

**Výstup:** Set String,absence/chyba→{}.

**Postup:** DAO rows → adaptér → candidates; čas now až po await; kandidát starší než 3 hodiny se přeskočí; rozpoznaná rodina se přidá. Aktuální registr kandidátů zahrnuje Syai (syai_app → zdroj syai), které familyOfSourceId zařadí do rodiny syai vedle libre a dexcom. Starší komentář ve zdrojové ukázce vypisuje jen Libre/Dexcom; vykonávané pravidlo používá rozšiřitelný registr a rodiny.

**Vedlejší účinky:** Pouze deklarovaný lokální SELECT,bez změny alarmu/priority.

**Chyby a meze:** Catch{};bez finite/future/physical validace. DAO nemá upper-now filtr.

**Volající a souvislosti:** Hub,dashboard,Libre/Dexcom detail.

**Čas, účty a souběh:** Vlastní 3h heuristika,ne15min freshness. Tento helper/dotaz nemá user/generation filtr.

<a id="symbol-bbb375fed4ff69b7"></a>
## liveSensorFamilies.@map:1

`SYMBOL-bbb375fed4ff69b7` · `callback` · řádky 481–486.

```dart
(r)
```

Stabilní role: `sensor-card.live.adapt-cgm-row`.

**Účel:** Adaptuje DAO řádek pro selektor.

**Vstupy:** Row source,value,timestamp,isCalibration.

**Výstup:** CgmRowLike.

**Postup:** Předá čtyři pole.

**Vedlejší účinky:** Bez zápisu/zóny konverze.

**Chyby a meze:** Nepřidává validaci.

**Volající a souvislosti:** Rows.map v live helperu.

**Čas, účty a souběh:** Newest per-source a kalibrace řeší candidates.

<a id="symbol-2e57b51903d4b538"></a>
## sensorEndsText

`SYMBOL-2e57b51903d4b538` · `function` · řádky 501–503.

```dart
/// Text s přesným koncem životnosti — viz [SensorSessionService.endsText].
String sensorEndsText(AppLocalizations l10n, SensorLifetime life)
```

**Účel:** Předá přesný konec centrálnímu formátovači.

**Vstupy:** L10n,life.

**Výstup:** String služby endsText.

**Postup:** Delegace named l10n.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nemění konec relace.

**Volající a souvislosti:** Hub,detail,dashboard.

**Čas, účty a souběh:** Převod do local a HH:mm řeší služba.

<a id="symbol-f81e4abd0d1febee"></a>
## TrackedSensorLifetime

`SYMBOL-f81e4abd0d1febee` · `class` · řádky 505–565.

```dart
class TrackedSensorLifetime
```

**Účel:** Zobrazí odpočet jedné evidované relace v detailu.

**Vstupy:** Session,liveFamilies default{}.

**Výstup:** StatelessWidget.

**Postup:** Build vyhodnotí odpočet a superseded větu.

**Vedlejší účinky:** Bez zápisu/listeneru.

**Chyby a meze:** Live množinu sama neobnovuje.

**Volající a souvislosti:** Libre/Dexcom detail.

**Čas, účty a souběh:** Bez timeru;obnova závisí na callerovi.

<a id="symbol-ea0365dce4d88c5b"></a>
## TrackedSensorLifetime.new

`SYMBOL-ea0365dce4d88c5b` · `constructor` · řádky 521–525.

```dart
const TrackedSensorLifetime({
    required this.session,
    this.liveFamilies = const <String>{},
    super.key,
  })
```

**Účel:** Sestaví detailový ukazatel.

**Vstupy:** Required session,optional live/key.

**Výstup:** Const widget.

**Postup:** Přímé final přiřazení.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Prázdná live sada ponechá overdue výzvu.

**Volající a souvislosti:** Dva senzorové detaily.

**Čas, účty a souběh:** Nezachytí vlastní now.

<a id="symbol-a6a6c411b68d5b96"></a>
## TrackedSensorLifetime.build

`SYMBOL-a6a6c411b68d5b96` · `method` · řádky 530–564.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí ubývající plnost a text stavu/konce.

**Vstupy:** Context,session,live.

**Výstup:** Column progress+text.

**Postup:** Evaluate,superseded,color;remainingFraction;status+ends.

**Vedlejší účinky:** Pouze render.

**Chyby a meze:** L10n! předpokládána;barva není klinický stav.

**Volající a souvislosti:** Flutter build detailu.

**Čas, účty a souběh:** Superseded nemění overdue barvu.

<a id="symbol-a1fd6b2b3cefb0c1"></a>
## _rescheduleReminders

`SYMBOL-a1fd6b2b3cefb0c1` · `function` · řádky 581–594.

```dart
/// Přeplánuj připomínky podle AKTUÁLNÍHO stavu úložiště.
///
/// ⚠️ Vždycky se přeplánovává CELÁ sada běžících senzorů, ne jen ten právě
/// změněný. `SensorReminderService.rescheduleAll` nejdřív vyčistí celé pásmo
/// ID, takže poslat mu jen jeden senzor by tomu druhému připomínku zrušilo.
Future<void> _rescheduleReminders()
```

**Účel:** Přeplánuje celou sadu aktivních relací.

**Vstupy:** DI reminder a sessions.

**Výstup:** Future\<void>.

**Postup:** Bez reminderu return;getActive→rescheduleAll.

**Vedlejší účinky:** Rušení plánů a queue nové přes službu.

**Chyby a meze:** Catch vše pohltí;save může vypadat úspěšně bez plánu.

**Volající a souvislosti:** AcceptDetected a submit.

**Čas, účty a souběh:** Použije aktuální uloženou sadu,ne jeden model. Plán není doručení.

<a id="symbol-a070f0be654750e0"></a>
## showSensorChangeSheet

`SYMBOL-a070f0be654750e0` · `function` · řádky 597–625.

```dart
/// Modal pro zadání výměny senzoru.
///
/// Režimy (vzájemně se vylučují):
///   * [existing] != null → **úprava** existující session (nezakládá novou),
///   * [addAnother] = true → **přidání DALŠÍHO** souběžného senzoru; nic se
///     neukončuje,
///   * [replaces] != null → **výměna konkrétního** senzoru (ukončí se jen on),
///   * nic z toho → výměna jako dřív (ukončí VŠECHNY běžící). Tohle je
///     výchozí chování kvůli zpětné kompatibilitě; volá se, jen když žádný
///     senzor neběží.
///
/// Vrací **nově založenou session** (→ volající se MÁ zeptat na odečet ze
/// zásob přes [askSensorSupplyDeduction]), nebo null při úpravě/zrušení.
Future<SensorSession?> showSensorChangeSheet(
  BuildContext context, {
  SensorSession? existing,
  SensorSession? replaces,
  bool addAnother = false,
})
```

**Účel:** Otevře modal a vrátí jen novou relaci.

**Vstupy:** Context,existing/replaces nullable,addAnotherfalse.

**Výstup:** Future<Session?>.

**Postup:** ScrollControlled bottomsheet s předanými režimy.

**Vedlejší účinky:** Route,bez přímého zápisu.

**Chyby a meze:** Konfliktní režimy se assertem neodmítají;edit v submit vyhraje.

**Volající a souvislosti:** Hub openSheet.

**Čas, účty a souběh:** Barrier/drag/back zde nejsou blokovány;null při zavření během save neprokazuje absenci zápisu.

<a id="ui-57e11cfc81544559"></a>
**Otevření dialogu `UI-57e11cfc81544559`** (`showModalBottomSheet<SensorSession>`, `sensor_session_card.dart:616`, vlastník `showSensorChangeSheet`): Spodní list výměny nebo úpravy senzoru (`showModalBottomSheet<SensorSession>`, `isScrollControlled: true`) s widgetem `_SensorChangeSheet`. Předává `existing`, `replaces` a `addAnother`. Vrátí nově založenou relaci, po které se má volající zeptat na odečet ze zásob; při úpravě nebo zrušení vrátí `null`.

<a id="symbol-04fc10f57b43d8ed"></a>
## showSensorChangeSheet.@builder:1

`SYMBOL-04fc10f57b43d8ed` · `callback` · řádky 619–623.

```dart
(_)
```

Stabilní role: `sensor-card.sheet.build-content`.

**Účel:** Sestaví obsah změnového modalu.

**Vstupy:** Ignorovaný builder context a tři režimy.

**Výstup:** _SensorChangeSheet.

**Postup:** Předá existing,replaces,addAnother.

**Vedlejší účinky:** Vytvoření widgetu.

**Chyby a meze:** Bez validace kombinace.

**Volající a souvislosti:** Modal builder.

**Čas, účty a souběh:** Snapshot polí vznikne až ve State.

<a id="symbol-f3ffa150865f363a"></a>
## _SensorChangeSheet

`SYMBOL-f3ffa150865f363a` · `class` · řádky 627–644.

```dart
class _SensorChangeSheet
```

**Účel:** Nese režim editace/výměny/přidání.

**Vstupy:** Existing,replaces,addAnother.

**Výstup:** StatefulWidget.

**Postup:** Předá hodnoty vlastnímu State.

**Vedlejší účinky:** Sama nic neukládá.

**Chyby a meze:** Vzájemná výlučnost z komentáře není vynucena.

**Volající a souvislosti:** Sheet builder.

**Čas, účty a souběh:** Režimový snapshot se s revision automaticky neobnoví.

<a id="symbol-120cb27df3af33ed"></a>
## _SensorChangeSheet.new

`SYMBOL-120cb27df3af33ed` · `constructor` · řádky 628–632.

```dart
const _SensorChangeSheet({
    this.existing,
    this.replaces,
    this.addAnother = false,
  })
```

**Účel:** Uloží parametry režimu.

**Vstupy:** Nullable existing/replaces,addAnotherfalse.

**Výstup:** Const widget.

**Postup:** Final přiřazení.

**Vedlejší účinky:** Bez DI/prefs.

**Chyby a meze:** Žádný assert nevyloučí edit+add.

**Volající a souvislosti:** Builder.

**Čas, účty a souběh:** Nemá vlastní key ani načítání.

<a id="symbol-701201a5a95c833c"></a>
## _SensorChangeSheet.createState

`SYMBOL-701201a5a95c833c` · `method` · řádky 642–643.

```dart
@override
  State<_SensorChangeSheet> createState()
```

**Účel:** Vytvoří stav formuláře.

**Vstupy:** Widget.

**Výstup:** _SensorChangeSheetState.

**Postup:** Nová instance.

**Vedlejší účinky:** Controller ještě nevzniká.

**Chyby a meze:** DI až lifecycle/submit.

**Volající a souvislosti:** Flutter lifecycle.

**Čas, účty a souběh:** Každý modal má vlastní flags.

<a id="symbol-e9cf29b4bd94fec5"></a>
## _SensorChangeSheetState

`SYMBOL-e9cf29b4bd94fec5` · `class` · řádky 646–968.

```dart
class _SensorChangeSheetState
```

**Účel:** Spravuje datum,délku,model a ukládání modalu.

**Vstupy:** Widget režim,služby,vstupy.

**Výstup:** Třírežimový formulář.

**Postup:** Init/prefill,pickery,parse+clamp,update/add/replace.

**Vedlejší účinky:** Místní evidence,scheduler,pop;sklad až rodič.

**Chyby a meze:** Bez Form validátoru;část DI/l10n před try;čipy/pole aktivní během saving.

**Volající a souvislosti:** Sheet State.

**Čas, účty a souběh:** Prefill má mounted/edited flags,dispose controller;save nezruší.

<a id="symbol-a1871b4004f88b91"></a>
## _SensorChangeSheetState._isEdit

`SYMBOL-a1871b4004f88b91` · `getter` · řádky 654–654.

```dart
bool get _isEdit
```

**Účel:** Určí přednostní edit režim.

**Vstupy:** widget.existing.

**Výstup:** Bool existing!=null.

**Postup:** Null kontrola.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Neřeší současné addAnother.

**Volající a souvislosti:** Build a submit; initState kontroluje widget.existing přímo.

**Čas, účty a souběh:** Nekontroluje živě existenci id při save.

<a id="symbol-98d9e4caea352d23"></a>
## _SensorChangeSheetState._isAdd

`SYMBOL-98d9e4caea352d23` · `getter` · řádky 655–655.

```dart
bool get _isAdd
```

**Účel:** Přečte režim dalšího senzoru.

**Vstupy:** widget.addAnother.

**Výstup:** Bool.

**Postup:** Přímý getter.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Může být true zároveň s edit.

**Volající a souvislosti:** Prefill,build,ne-edit submit.

**Čas, účty a souběh:** Submit dává edit přednost.

<a id="symbol-87036345b35ceb9a"></a>
## _SensorChangeSheetState.initState

`SYMBOL-87036345b35ceb9a` · `method` · řádky 657–669.

```dart
@override
  void initState()
```

**Účel:** Připraví datum,typ a text délky.

**Vstupy:** Optional existing.

**Výstup:** void.

**Postup:** Start existing??now;key existingtype;controller duration??14;bez existing spustí prefill.

**Vedlejší účinky:** Controller a async čtení prefillu.

**Chyby a meze:** Původní text délky zde neclampuje.

**Volající a souvislosti:** Flutter init.

**Čas, účty a souběh:** Nová výměna má now,ne start nahrazovaného senzoru.

<a id="symbol-3007b148f513d081"></a>
## _SensorChangeSheetState._prefillNew

`SYMBOL-3007b148f513d081` · `method` · řádky 671–744.

```dart
/// Předvyplnění NOVÉ výměny. Pořadí zdrojů — vyhrává první, který něco ví:
  ///
  ///   1. **poslední zaznamenaná session** — nejlepší odhad („člověk používá
  ///      pořád stejný senzor") a jediný zdroj, který přežije ztrátu
  ///      `sensor_type` z wizardu (nastavení se na nový telefon nemusí
  ///      přenést),
  ///   2. `sensor_type` z wizardu ('libre2' → Libre 2 Plus, 'dexcom' → ONE+),
  ///   3. nic → v poli zůstane fallback 14 dní.
  ///
  /// ⚠️ Bod 1 je oprava konkrétní pasti: uživatel Dexcomu, který krok CGM ve
  /// wizardu neprošel (nebo se mu `sensor_type` nesynchronizoval a spadl na
  /// výchozí 'none'), dostal předvyplněných **14 dní — tedy LIBRE životnost
  /// pro DEXCOM senzor**, o čtyři dny delší, než senzor vydrží.
  ///
  /// Uživatelův vlastní zásah do pole má vždycky přednost ([_userEditedDays]).
  ///   0. **senzor, který se vyměňuje** ([_SensorChangeSheet.replaces]) —
  ///      u dvou souběžných je to jediný spolehlivý zdroj; „poslední session"
  ///      by při výměně Dexcomu klidně nabídla Libre,
  ///   0b. **přidávám další senzor** → model rodiny, která ZROVNA NEBĚŽÍ
  ///      (k běžícímu Libre se skoro jistě přidává Dexcom, ne druhé Libre).
  Future<void> _prefillNew()
```

**Účel:** Vybere nový model bez přepsání vědomého zásahu.

**Vstupy:** Replaces typ,aktivní/historie,nastavení,flags.

**Výstup:** Future\<void> s možným UI commitem.

**Postup:** Target model→při add první preset neběžící rodiny→nejnovější rozpoznaná historie→wizard→bez změny. Commit mounted,key,!prefilled,!editedDays.

**Vedlejší účinky:** Čtení relací/nastavení,setState/controller.

**Chyby a meze:** Chyby zdrojů tlumí;bere modelový default,ne dřívější vlastní délku.

**Volající a souvislosti:** Init jen bez existing.

**Čas, účty a souběh:** Čip nastaví prefilled,psaní editedDays. Bez account epoch.

<a id="symbol-1e4b9f60fc748925"></a>
## _SensorChangeSheetState._prefillNew.@setState:1

`SYMBOL-1e4b9f60fc748925` · `callback` · řádky 739–743.

```dart
()
```

Stabilní role: `sensor-card.sheet.prefill.commit`.

**Účel:** Zapíše vybraný předvýběr.

**Vstupy:** Známý key.

**Výstup:** void.

**Postup:** Prefilledtrue,key,controller defaultDurationFor.

**Vedlejší účinky:** UI/controller.

**Chyby a meze:** Kontroly před callbackem.

**Volající a souvislosti:** Finální prefill.

**Čas, účty a souběh:** Programový controller.text není user onChanged.

<a id="symbol-223df4f47fd4c17d"></a>
## _SensorChangeSheetState.dispose

`SYMBOL-223df4f47fd4c17d` · `method` · řádky 746–750.

```dart
@override
  void dispose()
```

**Účel:** Uvolní textový controller.

**Vstupy:** Days controller.

**Výstup:** void.

**Postup:** Dispose controller→super.

**Vedlejší účinky:** Uvolnění listenerů.

**Chyby a meze:** Nezruší prefill/save.

**Volající a souvislosti:** Flutter dispose.

**Čas, účty a souběh:** Mounted chrání pozdější UI,ne probíhající zápis.

<a id="symbol-e0362257a754ecb5"></a>
## _SensorChangeSheetState._pickDateTime

`SYMBOL-e0362257a754ecb5` · `method` · řádky 752–781.

```dart
Future<void> _pickDateTime()
```

**Účel:** Vybere start bez budoucnosti s podporou staré evidence.

**Vstupy:** StartedAt a now.

**Výstup:** Future\<void>.

**Postup:** Datum now-60d rozšíří o starší start;initial maxnow;date cancel return;time cancel stará hodina;nové now clamp.

**Vedlejší účinky:** Dva dialogy a změna startu.

**Chyby a meze:** Bez catch picker chyb;mounted po await.

**Volající a souvislosti:** Nasazen tlačítko,disabled saving.

**Čas, účty a souběh:** Zrušený čas stále přijme nové datum se starou hodinou;date cancel nic nemění.

<a id="ui-01f3a0cb75318abb"></a>
**Otevření dialogu `UI-01f3a0cb75318abb`** (`showDatePicker`, `sensor_session_card.dart:761`, vlastník `_SensorChangeSheetState._pickDateTime`): První krok výběru začátku senzoru: `showDatePicker` od 60 dní zpět (nebo od staršího uloženého začátku) do dneška, výchozí den je uložený začátek, nejvýš dnešek. Zrušení data skončí bez změny.

<a id="ui-fb263409ba7cfba5"></a>
**Otevření dialogu `UI-fb263409ba7cfba5`** (`showTimePicker`, `sensor_session_card.dart:768`, vlastník `_SensorChangeSheetState._pickDateTime`): Druhý krok: `showTimePicker` s výchozím časem uloženého začátku. Zrušení času ponechá původní hodinu a minutu; složený okamžik z budoucnosti se ořízne na teď a uloží jen do rozpracovaného listu.

<a id="symbol-0ca16b34751a96ff"></a>
## _SensorChangeSheetState._pickDateTime.@setState:1

`SYMBOL-0ca16b34751a96ff` · `callback` · řádky 776–780.

```dart
()
```

Stabilní role: `sensor-card.sheet.date.commit-clamped`.

**Účel:** Uloží start s korekcí budoucnosti.

**Vstupy:** Picked místní DateTime.

**Výstup:** void.

**Postup:** Picked>nové now→další now,jinak picked.

**Vedlejší účinky:** Preview rebuild.

**Chyby a meze:** Bez zápisu služby.

**Volající a souvislosti:** Finální picker callback.

**Čas, účty a souběh:** Now není stará hodnota před dialogy.

<a id="symbol-a3679b5731f58c4a"></a>
## _SensorChangeSheetState._days

`SYMBOL-a3679b5731f58c4a` · `getter` · řádky 783–786.

```dart
int get _days
```

**Účel:** Převede text na použitou délku odhadu.

**Vstupy:** Controller text.

**Výstup:** Int1..30;parsefail14.

**Postup:** Trim→int.tryParse→clamp.

**Vedlejší účinky:** Text controlleru nepřepisuje.

**Chyby a meze:** Prázdné/nevalidní/overflow tiše 14;0→1,velké→30.

**Volající a souvislosti:** Preview a submit.

**Čas, účty a souběh:** Číslo v poli se může lišit od použitého clampu.

<a id="symbol-3ac5855ada9aa27c"></a>
## _SensorChangeSheetState._submit

`SYMBOL-3ac5855ada9aa27c` · `method` · řádky 788–838.

```dart
Future<void> _submit()
```

**Účel:** Uloží edit nebo novou relaci a uzavře modal po pokusu o plán.

**Vstupy:** Pole formuláře,DI,l10n.

**Výstup:** Future\<void>;popnull pro edit,popcreated pro novou.

**Postup:** Savingtrue;edit update→reschedule→pop;jinak add/replace→reschedule→popcreated.

**Vedlejší účinky:** Local save/forced push,plány,route.

**Chyby a meze:** L10n/getIt před try;catch mounted→savingfalse+SaveFailed. Update null neřeší.

**Volající a souvislosti:** Režimové ukládací tlačítko.

**Čas, účty a souběh:** Bez server ACK;modal může být jinak zavřen;bez vstupního if saving guardu.

<a id="symbol-3b0c7b2350d05adc"></a>
## _SensorChangeSheetState._submit.@setState:1

`SYMBOL-3b0c7b2350d05adc` · `callback` · řádky 790–790.

```dart
()
```

Stabilní role: `sensor-card.sheet.save.begin`.

**Účel:** Přepne formulář do saving vzhledu.

**Vstupy:** State.

**Výstup:** void.

**Postup:** Savingtrue.

**Vedlejší účinky:** Disable datum/cancel/submit,spinner.

**Chyby a meze:** Čipy a pole zůstávají aktivní.

**Volající a souvislosti:** Začátek submit.

**Čas, účty a souběh:** Před DI/try;nejde o zámek služby.

<a id="symbol-f7803383fe4a506b"></a>
## _SensorChangeSheetState._submit.@setState:2

`SYMBOL-f7803383fe4a506b` · `callback` · řádky 833–833.

```dart
()
```

Stabilní role: `sensor-card.sheet.save.recover-error`.

**Účel:** Obnoví ovládání po zachycené chybě.

**Vstupy:** State.

**Výstup:** void.

**Postup:** Savingfalse.

**Vedlejší účinky:** Rebuild před zprávou.

**Chyby a meze:** Nerollbackuje dřívější efekty.

**Volající a souvislosti:** Catch při mounted.

**Čas, účty a souběh:** Chyba neprokazuje absenci provedeného zápisu.

<a id="symbol-0c0a6e1cf6d97024"></a>
## _SensorChangeSheetState.build

`SYMBOL-0c0a6e1cf6d97024` · `method` · řádky 840–967.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí formulář a aktuální odhad konce.

**Vstupy:** Context,režim,controller,flags.

**Výstup:** Padding/scroll Column.

**Postup:** Titulek edit>add>change;čipy;datumdisabled saving;digitsOnly;preview;cancel/submitdisabled saving.

**Vedlejší účinky:** Akce delegují callbackům.

**Chyby a meze:** Bez Form error;čip přepíše i ručně zadané dny.

**Volající a souvislosti:** Flutter rebuild modalu.

**Čas, účty a souběh:** Pole/čipy jsou aktivní během save;již předané argumenty tím nezmění.

<a id="symbol-e91a86811fe45de8"></a>
## _SensorChangeSheetState.build.@map:1

`SYMBOL-e91a86811fe45de8` · `callback` · řádky 887–899.

```dart
(p)
```

Stabilní role: `sensor-card.sheet.build-preset-chip`.

**Účel:** Vytvoří modelový čip.

**Vstupy:** Preset p.

**Výstup:** ChoiceChip.

**Postup:** Label,selected key equality,onSelected.

**Vedlejší účinky:** Jen render.

**Chyby a meze:** UI nabízí pět presetů, nikoli celou centrální mapu. Volba Syai Tag předvyplní 14 dní; následný uživatelský přepis je nadále možný.

**Volající a souvislosti:** Wrap map.

**Čas, účty a souběh:** Pořadí Libre 2 Plus, Libre 3, ONE+, G7, Syai Tag. Výběr čipu přepíše počet dní a nastaví _prefilled, takže tento výběr nemá později přepsat asynchronní předvyplnění.

<a id="symbol-d2652e80afde74d3"></a>
## _SensorChangeSheetState.build.@map:1.@onSelected:1

`SYMBOL-d2652e80afde74d3` · `callback` · řádky 891–897.

```dart
(_)
```

Stabilní role: `sensor-card.sheet.select-preset`.

**Účel:** Zvolí model i při pokusu odznačit čip.

**Vstupy:** Ignorovaný bool,p.

**Výstup:** void.

**Postup:** SetState pro p.

**Vedlejší účinky:** Změna formuláře.

**Chyby a meze:** False není zrušení modelu.

**Volající a souvislosti:** Chip onSelected.

**Čas, účty a souběh:** Není disabled během save.

<a id="symbol-64e3a960c5200cb3"></a>
## _SensorChangeSheetState.build.@map:1.@onSelected:1.@setState:1

`SYMBOL-64e3a960c5200cb3` · `callback` · řádky 891–897.

```dart
()
```

Stabilní role: `sensor-card.sheet.preset.commit-fields`.

**Účel:** Zapíše model a katalogovou délku.

**Vstupy:** p.key,p.days.

**Výstup:** void.

**Postup:** Key,controller.text,prefilledtrue.

**Vedlejší účinky:** Přepíše text,zablokuje pozdní prefill.

**Chyby a meze:** EditedDays zde nechrání ruční hodnotu před vědomým čipem.

**Volající a souvislosti:** Vnořený chip callback.

**Čas, účty a souběh:** Nemění zpětně již běžící zápis.

<a id="symbol-e65f64706edce8c5"></a>
## _SensorChangeSheetState.build.@onChanged:1

`SYMBOL-e65f64706edce8c5` · `callback` · řádky 921–921.

```dart
(_)
```

Stabilní role: `sensor-card.sheet.days.user-edited`.

**Účel:** Označí ruční psaní délky a obnoví preview.

**Vstupy:** Nový text ignorován,controller už jej má.

**Výstup:** void.

**Postup:** SetState editedDays.

**Vedlejší účinky:** Preview rebuild.

**Chyby a meze:** Nevaliduje číslo.

**Volající a souvislosti:** TextField onChanged.

**Čas, účty a souběh:** Brání doběhlému automatickému prefillu.

<a id="symbol-fc0d9b52b44f516c"></a>
## _SensorChangeSheetState.build.@onChanged:1.@setState:1

`SYMBOL-fc0d9b52b44f516c` · `callback` · řádky 921–921.

```dart
()
```

Stabilní role: `sensor-card.sheet.days.mark-edit-guard`.

**Účel:** Zamkne automatický prefill po psaní.

**Vstupy:** EditedDays flag.

**Výstup:** void.

**Postup:** True přiřazení.

**Vedlejší účinky:** Flag a rebuild.

**Chyby a meze:** Neblokuje pozdější výběr čipu.

**Volající a souvislosti:** Vnořený text callback.

**Čas, účty a souběh:** Zůstane true do zániku State.

<a id="symbol-69f0207348acc22b"></a>
## _SensorChangeSheetState.build.@callback:1

`SYMBOL-69f0207348acc22b` · `callback` · řádky 937–937.

```dart
()
```

Stabilní role: `sensor-card.sheet.cancel-button`.

**Účel:** Zruší modal tlačítkem.

**Vstupy:** Context.

**Výstup:** void.

**Postup:** Navigator.pop bez výsledku.

**Vedlejší účinky:** Route null.

**Chyby a meze:** Při saving tlačítko disabled,barrier/back tím blokované nejsou.

**Volající a souvislosti:** Zrušit.

**Čas, účty a souběh:** Bez služby a bez rollback běžícího save.

<a id="symbol-de24b16089b6c522"></a>
## klicOdectuSenzoru

`SYMBOL-de24b16089b6c522` · `function` · řádky 971–978.

```dart
/// HR07 (audit 2026-09-23): klíč idempotence odečtu senzoru ze zásob.
///
/// Odvozený z id session (výměny) ⇒ je „uložený před požadavkem" už tím, že
/// session existuje, a každé opakování u TÉŽE výměny pošle stejný klíč.
/// Server (`POST /supplies/{id}/consume`, hlavička `Idempotency-Key`, migrace
/// 0092) pak při ztracené odpovědi neodečte podruhé. Starý server hlavičku
/// ignoruje ⇒ chování jako dřív.
String klicOdectuSenzoru(String sessionId)
```

**Účel:** Odvodí opakovatelný klíč odečtu relace.

**Vstupy:** SessionId.

**Výstup:** sensor-supply:\<sessionId>.

**Postup:** Interpolace prefix+id.

**Vedlejší účinky:** Bez zápisu/UUID.

**Chyby a meze:** Délku/prázdno nevaliduje;server normalizuje zvlášť.

**Volající a souvislosti:** Consume helper.

**Čas, účty a souběh:** Stejné id stejný key;receipt je ale navíc pro konkrétní supplyId.

<a id="symbol-d8214bd6b3bfdf8c"></a>
## _odecistSenzorIdempotentne

`SYMBOL-d8214bd6b3bfdf8c` · `function` · řádky 980–996.

```dart
/// HR07: odečet 1 ks s hlavičkou `Idempotency-Key`. Projde, když server
/// odečet provedl TEĎ nebo už dřív (replay / 409 = klíč už použit); jinak
/// vyhodí (volající ukáže „nepovedlo se" a nechá `supplyDeducted` false).
///
/// PA-P5 / V4-9: přes [SuppliesRepository.consume] s klíčem (dřív přímo
/// přes `Dio`, protože klient hlavičku neuměl — záznam V4-G „Předat").
Future<void> _odecistSenzorIdempotentne(int supplyId, String sessionId)
```

**Účel:** Pokusí se odečíst 1 kus se stabilním klíčem.

**Vstupy:** SupplyId,sessionId.

**Výstup:** Future\<void>.

**Postup:** Await repository.consume;každý Dio 409 pohltí,jiný Dio rethrow.

**Vedlejší účinky:** POST/receipt může commitnout.

**Chyby a meze:** 409 interpretace širší než server:replay2xx,409 jiná operation/amount. Normální zdejší caller je vždy consume 1;odlišný receipt sám nevytváří.

**Volající a souvislosti:** Ask po potvrzení dialogu.

**Čas, účty a souběh:** Podmíněná hranice kontraktu,ne pozorovaná nebo prokázaná běžná chyba spotřeby;serverkey scoped supplyId.

<a id="symbol-465fa0931fc1707f"></a>
## askSensorSupplyDeduction

`SYMBOL-465fa0931fc1707f` · `function` · řádky 998–1051.

```dart
/// Zeptej se, jestli odečíst 1 senzor ze zásob. **Nikdy neodečítá sám.**
///
/// Fail-safe: cokoli jiného než explicitní klepnutí na „Odečíst" = NEODEČÍST
/// (raději zásoba navíc než falešně prázdný sklad). Když uživatel odečet
/// potvrdí, poznamenáme si to do session, aby se u téže výměny neptalo znovu.
///
/// Nikdy nevyhazuje — chyby jen SnackBarem.
Future<void> askSensorSupplyDeduction(
  BuildContext context,
  SensorSession session,
)
```

**Účel:** Nabídne zásobu a po výběru odečte a nastaví příznak.

**Vstupy:** Context,session snapshot.

**Výstup:** Future\<void>,bez výsledku odečtu.

**Postup:** Flagtrue return;l10n;GET/filter sensorqty>0;mounted dialog;chosenid→consume→updateflag→SnackBar.

**Vedlejší účinky:** GET/POST,localflag/forcedpush,dialog a zprávy.

**Chyby a meze:** GET/filter catchsilent;save catchfailed. L10n,showDialog,id cast jsou mimo tyto catch,tedy nikdy nevyhodí není obecná garance. Update null neřeší.

**Volající a souvislosti:** OpenSheet jen pro nově vrácenou relaci a acceptDetected.

**Čas, účty a souběh:** Bez epoch/busy a nového flag checku po await. Commit/flag/SnackBar oddělené;GET nepíše mirror.

<a id="symbol-d869a4900ca5f915"></a>
## askSensorSupplyDeduction.@where:1

`SYMBOL-d869a4900ca5f915` · `callback` · řádky 1016–1018.

```dart
(s)
```

Stabilní role: `sensor-card.stock.filter-positive-sensor`.

**Účel:** Vybere kladné senzorové zásoby.

**Vstupy:** Raw mapa.

**Výstup:** Kind sensor a qty>0 bool.

**Postup:** String? kind,num? quantity.toDouble default 0.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Cast chyba zruší celý filtr přes catch;0.1může projít a v labelu round 0.

**Volající a souvislosti:** Where po GET.

**Čas, účty a souběh:** Pořadí serveru;žádné automatické párování modelu.

<a id="symbol-4e33ddd58e6cb887"></a>
## askSensorSupplyDeduction.@builder:1

`SYMBOL-4e33ddd58e6cb887` · `callback` · řádky 1027–1027.

```dart
(ctx)
```

Stabilní role: `sensor-card.stock.build-confirmation`.

**Účel:** Sestaví potvrzení konkrétní zásoby.

**Vstupy:** Ignorovaný ctx,snapshot list.

**Výstup:** _SupplyDeductDialog.

**Postup:** Předá supplies.

**Vedlejší účinky:** Widget dialogu.

**Chyby a meze:** Pozdější render cast může být mimo GET catch.

**Volající a souvislosti:** ShowDialog builder.

**Čas, účty a souběh:** List se automaticky neobnovuje.

<a id="symbol-3064b4951138c0d1"></a>
## _SupplyDeductDialog

`SYMBOL-3064b4951138c0d1` · `class` · řádky 1053–1060.

```dart
class _SupplyDeductDialog
```

**Účel:** Nese nabídku pro vědomý výběr zásoby.

**Vstupy:** Required list map.

**Výstup:** StatefulWidget.

**Postup:** State uchová index.

**Vedlejší účinky:** Sama consume nevolá.

**Chyby a meze:** Mapy dynamic bez schématu.

**Volající a souvislosti:** Ask builder.

**Čas, účty a souběh:** Vrací mapu,teprve rodič po pop odečte.

<a id="symbol-36ed3d042647c8c1"></a>
## _SupplyDeductDialog.new

`SYMBOL-36ed3d042647c8c1` · `constructor` · řádky 1054–1054.

```dart
const _SupplyDeductDialog({required this.supplies})
```

**Účel:** Uloží seznam zásob.

**Vstupy:** Supplies.

**Výstup:** Const widget.

**Postup:** Final reference listu.

**Vedlejší účinky:** Bez sítě.

**Chyby a meze:** Nekopíruje ani nevaliduje položky.

**Volající a souvislosti:** Dialog builder.

**Čas, účty a souběh:** Bez streamu/invalidace.

<a id="symbol-75006816d019c77e"></a>
## _SupplyDeductDialog.createState

`SYMBOL-75006816d019c77e` · `method` · řádky 1058–1059.

```dart
@override
  State<_SupplyDeductDialog> createState()
```

**Účel:** Vytvoří stav výběru.

**Vstupy:** Widget.

**Výstup:** _SupplyDeductDialogState.

**Postup:** Nová instance.

**Vedlejší účinky:** Bez odečtu.

**Chyby a meze:** Mapy zde nevaliduje.

**Volající a souvislosti:** Flutter lifecycle.

**Čas, účty a souběh:** Předvýběr až init.

<a id="symbol-0d5c5242643d50c9"></a>
## _SupplyDeductDialogState

`SYMBOL-0d5c5242643d50c9` · `class` · řádky 1062–1126.

```dart
class _SupplyDeductDialogState
```

**Účel:** Spravuje index vybrané zásoby.

**Vstupy:** Supplies,nullable index.

**Výstup:** Potvrzovací dialog.

**Postup:** Jediná položka předvýběr 0,více bez výběru;Odečíst vrací mapu.

**Vedlejší účinky:** UI/navigace.

**Chyby a meze:** Dynamic render může vyhodit;POST až rodič,nemá vlastní busy.

**Volající a souvislosti:** Dialog State.

**Čas, účty a souběh:** Výběr negarantuje dostupnost v okamžiku serverlocku.

<a id="symbol-bda9578b336dbda9"></a>
## _SupplyDeductDialogState.initState

`SYMBOL-bda9578b336dbda9` · `method` · řádky 1065–1071.

```dart
@override
  void initState()
```

**Účel:** Předvybere jedinou položku.

**Vstupy:** Supplies.length.

**Výstup:** void.

**Postup:** Super;při length 1 index 0.

**Vedlejší účinky:** Počáteční volba.

**Chyby a meze:** Více položek null,prázdno obvykle odfiltruje caller.

**Volající a souvislosti:** Flutter init.

**Čas, účty a souběh:** Předvýběr ještě není souhlas.

<a id="symbol-4ffaafcd9e59a038"></a>
## _SupplyDeductDialogState._label

`SYMBOL-4ffaafcd9e59a038` · `method` · řádky 1073–1078.

```dart
String _label(AppLocalizations l10n, Map<String, dynamic> s)
```

**Účel:** Formátuje název a počet kusů.

**Vstupy:** L10n,raw mapa.

**Výstup:** SensorCardSupplyStock string.

**Postup:** Trim label;numqty.toDouble default0.round;prázdný název supplySensor.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** String/num cast a nonfinite.round mohou vyhodit bez catch.

**Volající a souvislosti:** ListTile title.

**Čas, účty a souběh:** Zaokrouhlený snapshot,ne aktuální skladový lock.

<a id="symbol-da281e2a33ad8ceb"></a>
## _SupplyDeductDialogState.build

`SYMBOL-da281e2a33ad8ceb` · `method` · řádky 1080–1125.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Oddělí odmítnutí od potvrzeného výběru zásoby.

**Vstupy:** Context,supplies,index.

**Výstup:** AlertDialog.

**Postup:** Title/body,list s radioikonou;Ne díky popnull;Odečíst disabled bez indexu,jinak popmap.

**Vedlejší účinky:** Index nebo route akce.

**Chyby a meze:** Vlastní obsah nemá scroll,při dlouhém listu může přesáhnout místo.

**Volající a souvislosti:** Flutter dialog rebuild.

**Čas, účty a souběh:** Consume není v renderu;barrier/back defaultnull.

<a id="symbol-308cca96d8a3c4e6"></a>
## _SupplyDeductDialogState.build.@onTap:1

`SYMBOL-308cca96d8a3c4e6` · `callback` · řádky 1107–1107.

```dart
()
```

Stabilní role: `sensor-card.stock.select-row`.

**Účel:** Vybere řádek zásoby.

**Vstupy:** i.

**Výstup:** void.

**Postup:** SetState index.

**Vedlejší účinky:** UI výběr.

**Chyby a meze:** Bez serverového ověření.

**Volající a souvislosti:** ListTile tap.

**Čas, účty a souběh:** Nemaže/neodečítá.

<a id="symbol-122a384ffa366761"></a>
## _SupplyDeductDialogState.build.@onTap:1.@setState:1

`SYMBOL-122a384ffa366761` · `callback` · řádky 1107–1107.

```dart
()
```

Stabilní role: `sensor-card.stock.commit-selection`.

**Účel:** Zapíše index volby.

**Vstupy:** i.

**Výstup:** Int přiřazení.

**Postup:** SelectedIndex=i.

**Vedlejší účinky:** Rebuild ikony/tlačítka.

**Chyby a meze:** Index ve snapshotu.

**Volající a souvislosti:** Vnořený tap callback.

**Čas, účty a souběh:** Volba není potvrzení.

<a id="symbol-735e307d51c0b7be"></a>
## _SupplyDeductDialogState.build.@onPressed:1

`SYMBOL-735e307d51c0b7be` · `callback` · řádky 1113–1113.

```dart
()
```

Stabilní role: `sensor-card.stock.decline`.

**Účel:** Odmítne odečet tlačítkem.

**Vstupy:** Context.

**Výstup:** void.

**Postup:** Pop bez mapy.

**Vedlejší účinky:** Route null.

**Chyby a meze:** Repository nevolá.

**Volající a souvislosti:** Ne,díky.

**Čas, účty a souběh:** SupplyDeducted flag nepřidá.

<a id="symbol-5f168d699dda5913"></a>
## _SupplyDeductDialogState.build.@callback:1

`SYMBOL-5f168d699dda5913` · `callback` · řádky 1119–1120.

```dart
()
```

Stabilní role: `sensor-card.stock.confirm-selected`.

**Účel:** Potvrdí zásobu návratem mapy.

**Vstupy:** Nenulový index a supplies.

**Výstup:** Void;route result map.

**Postup:** Navigator.pop vybrané mapy.

**Vedlejší účinky:** Zavře dialog;POST až await caller.

**Chyby a meze:** Předpokládá platný index;null index tlačítko vypne.

**Volající a souvislosti:** Odečíst 1.

**Čas, účty a souběh:** Serverový výsledek ještě neexistuje.

## Původní zachované definice a kontexty

Žádná z těchto karet není nový význam.

| ID | Definice | Původní karta |
|---|---|---|
| `SYMBOL-19c686ee26f535c9` | `textDatumCasuSenzoru` | [Kontext](u4-texty-a-import.md) |
| `SYMBOL-db39aa747f104e9b` | `textDatumCasuSenzoru.two` | [Kontext](u4-texty-a-import.md) |
| `SYMBOL-af6bab7edc59b554` | `CgmSourceSelector.candidates` | [Kontext](priority-cgm.md) |
| `SYMBOL-b6e1fbae49bce9aa` | `CgmSourceRegistry.forSourceValue` | [Kontext](priority-sync-a-identita.md) |
| `SYMBOL-759edaa5da6f64c6` | `UserSettingsService.getSensorType` | [Kontext](mistni-nastaveni.md) |
| `SYMBOL-5a215a89472c8121` | `GlucoseReadingDao.getRecentForArbitration` | [Kontext](glykemie-dao.md) |
| `SYMBOL-8101adc8fb96094b` | `SensorReminderService.rescheduleAll` | [Kontext](pripominky-zivotni-cyklus.md) |
| `SYMBOL-53f25d8c1ea538aa` | `SuppliesApiClient.list` | [Kontext](zasoby-tok.md) |
| `SYMBOL-d9b80be0d0bf4ba3` | `SuppliesApiClient.consume` | [Kontext](zasoby-tok.md) |
| `SYMBOL-cbb2650cd81b831e` | `SuppliesRepository.list` | [Kontext](zasoby-tok.md) |
| `SYMBOL-71b01d4a87a04bbf` | `SuppliesRepository.consume` | [Kontext](zasoby-tok.md) |
