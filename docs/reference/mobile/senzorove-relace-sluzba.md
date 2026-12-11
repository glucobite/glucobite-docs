# SensorSessionService a mobilní modely relací

Zdrojově ověřená reference z 24. 10. 2026. Všech 73 původních definic; 15 stabilních callback rolí. Aplikace ani síť se nespouštěly. [Technický tok](../../technika/senzorove-relace-sluzba.md).

Zdroj `mobile/lib/core/services/sensor_session_service.dart`, SHA-256 `b7a5b8c159b3734625b6b9234cd0ff37496ea1ef69a72dbf15ca402883d00f02`; celý soubor má 1 257 řádků. Původní raw ID a signatury se zachovávají, přesné UTF-16 spany jsou v podkladech.

**Současný kód repozitáře (RUN5-NAL N3 a N21, commit `1d4fc0e2`, 31. 10. 2026):** soubor tehdy měl 1 310 řádků a SHA-256 `d2bc609cf4249fd3d543c4d930d867bdaa70ea2233060d388ca4a2616075acec`. Karty `SensorSessionService`, `getAll`, nová `_zahodCiziSeznam`, `toJson`, `fromJson` a `fromJson.parseTs` popisují tuto revizi; řádky ostatních karet zůstávají u revize uvedené výše. Soubor potom změnily ještě Run6 `5b19dbe70` a N-4 `fdae7ee38` (3. 11. 2026). Na HEAD má 1 396 řádků a SHA-256 (LF) `a3bf6215813f8a964591c27f75548346ece04835c285d2c83ab5d12112fa0172`; řádky karet označené (HEAD) se vztahují k němu. Vydané APK 1.41.0+55 (`e79978bc`) změny N3 a N21 neobsahuje; commit `1d4fc0e2` je předkem vydaného APK 1.42.0+56 (u majitele nainstalovaného 1. 11. 2026) i APK 1.46.2+62, nainstalované u majitele 17. 11. 2026 ([evidence vydání](../../zmeny/vydani.md#run5-nenasazeno)).

<a id="symbol-9e525ab17a57b588"></a>
## SensorSessionService

`SYMBOL-9e525ab17a57b588` · `class` · řádky 13–1212 (HEAD).

```dart
class SensorSessionService
```

**Účel:** Spravuje evidenci relací senzorů, místní seznam, serverovou zálohu a odhad odpočtu.

**Vstupy:** Volitelný SensorSessionsApiClient a AccountScope; data SensorSession.

**Výstup:** Instance pro čtení, změny, synchronizaci a čisté převody.

**Postup:** Místní JSON je zdroj UI; vlastník seznamu je pod `ownerKey` (`sensor_sessions_owner_user_id`, veřejné od N3 kvůli úklidu přepnutí účtu) a getAll seznam jiného účtu zahodí. PUT/DELETE mají jednu instanční frontu; pull obnovuje do prázdna. Místní model ukládá časy od N21 jako UTC okamžik.

**Vedlejší účinky:** Preferences, revision a HTTP; sama neodečítá zásoby, neplánuje notifikace ani nenaviguje.

**Chyby a meze:** Čtení a síťové chyby většinou tlumí; _save může vyhodit. Odhad neověřuje fyzický senzor.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `sensor_session_service.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): N-4 (3. 11. 2026) přidává trvalou značku neodeslané změny `unsentKey` (`sensor_sessions_unsent_v1`, hodnota je čas v µs). Zapisuje ji `_save(…, neodeslano: true)` z `_start` a `updateSession`, a to dřív než seznam. Maže ji úspěšný PUT téhož účtu, pokud se značka mezitím nezměnila, push s prázdným seznamem, zahození cizího seznamu, vědomé zahození neodeslaných záznamů (`AppDatabase.zahodNeodeslane`) a úklid přepnutí účtu (`AccountSwitchCleanup.prefsOsobni`). `AppDatabase.pocetNeodeslanych` ji počítá jako `senzory`, takže neodeslaná změna senzoru blokuje přepnutí účtu nebo serveru. Backoff prázdného pullu platí jen pro tutéž generaci účtu (`_lastEmptyPullGenerace`). Pomocné `_znackaNeodeslane`, `_odepisNeodeslane` a `maNeodeslane` zatím nemají vlastní identitu. Commit `8f1f03814` (APK 1.47.0+63, sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) mění ve třídě jen `labelFor`: obecný název „Senzor“ může přijít z předané lokalizace. Třída proto v repozitáři končí na řádku 1212; v APK 1.46.2+62 nainstalovaném 17. 11. 2026 na řádku 1210.

**Volající a souvislosti:** Singleton z injection.dart používají hub, dashboard, Libre/Dexcom detail, wizard a SyncService.

**Čas, účty a souběh:** Seznam/owner jsou globální klíče, ale getAll je od N3 zahodí, když se vlastník liší od uloženého id účtu (bez porovnání serveru). Tombstones mají účetní suffix. Fronta nekryje jiné instance/isolate a ne všechny větve mají generation guard. Do glukózových alarmů, výběru zdroje ani zobrazované glykémie třída nevstupuje.

<a id="symbol-9d325c793929e15b"></a>
## SensorSessionService.new

`SYMBOL-9d325c793929e15b` · `constructor` · řádky 44–48.

```dart
SensorSessionService({
    SensorSessionsApiClient? api,
    AccountScope? accountScope,
  })  : _api = api,
        _accountScope = accountScope
```

**Účel:** Vytvoří službu se síťovým klientem a identitou účtu.

**Vstupy:** Nullable api a accountScope bez výchozí instance.

**Výstup:** Nová SensorSessionService.

**Postup:** Přiřadí _api a _accountScope; ostatní pole mají deklarované výchozí hodnoty.

**Vedlejší účinky:** Nečte preferences ani nespustí HTTP/sync.

**Chyby a meze:** Bez API později vypne síť; bez scope propustí owner kontrolu.

**Volající a souvislosti:** injection.dart:705–711 předává sdílené závislosti.

**Čas, účty a souběh:** Každá instance má vlastní frontu, throttle a in-flight příznaky.

<a id="symbol-47acc3baac83ca20"></a>
## SensorSessionService._serialne

`SYMBOL-47acc3baac83ca20` · `method` · řádky 123–132.

```dart
/// Zařadí [prace] na konec sériové fronty. Chyba jedné práce ⛔ nezasekne
  /// frontu (další práce běží dál).
  Future<T> _serialne<T>(Future<T> Function() prace)
```

**Účel:** Zařadí jednu práci za dřívější síťovou práci a zachová její výsledek.

**Vstupy:** Future\<T> Function() prace a aktuální _retez.

**Výstup:** Původní Future\<T> výsledku práce.

**Postup:** _retez.then(prace); kopie výsledku s prázdným success/error handlerem je nový _retez.

**Vedlejší účinky:** Posune konec instanční fronty.

**Chyby a meze:** Chyba zůstane na vráceném Future, ale nový konec fronty ji pohltí.

**Volající a souvislosti:** push a odeslatCekajiciSmazani; bezZamku těla frontu znovu nezamykají.

**Čas, účty a souběh:** FIFO jedné instance; nekryje místní _start/update/delete/pull ani jiný isolate.

<a id="symbol-2e63cbd135a439e9"></a>
## SensorSessionService._serialne.@then:1

`SYMBOL-2e63cbd135a439e9` · `callback` · řádky 126–126.

```dart
(_)
```

Stabilní role: `sensor-session.queue.execute-work`.

**Účel:** Spustí práci po předchozím konci fronty.

**Vstupy:** Ignorovaný předchozí void výsledek a zachycené prace.

**Výstup:** Future\<T> z prace().

**Postup:** Vrátí prace() bez změny argumentů.

**Vedlejší účinky:** Provádí až dodané tělo práce.

**Chyby a meze:** Throw nebo neúspěšný Future se přenesou na vysledek.

**Volající a souvislosti:** První then v _serialne.

**Čas, účty a souběh:** Až po předchozí normalizované frontě.

<a id="symbol-7b37f7ef9b23d6b0"></a>
## SensorSessionService._serialne.@then:2

`SYMBOL-7b37f7ef9b23d6b0` · `callback` · řádky 128–128.

```dart
(_)
```

Stabilní role: `sensor-session.queue.complete-success`.

**Účel:** Normalizuje úspěch práce na void konec fronty.

**Vstupy:** Ignorovaný úspěšný výsledek.

**Výstup:** void.

**Postup:** Prázdné tělo nepředává hodnotu dalšímu queue článku.

**Vedlejší účinky:** Žádný zápis modelů ani HTTP.

**Chyby a meze:** Chybu řeší sousední onError.

**Volající a souvislosti:** vysledek.then\<void> v _serialne.

**Čas, účty a souběh:** Původní Future\<T> stále nese hodnotu pro volajícího.

<a id="symbol-4ecbb5f1a2fd14a6"></a>
## SensorSessionService._serialne.@onError:1

`SYMBOL-4ecbb5f1a2fd14a6` · `callback` · řádky 129–129.

```dart
(Object e, StackTrace st)
```

Stabilní role: `sensor-session.queue.recover-tail`.

**Účel:** Odblokuje frontu po selhání práce.

**Vstupy:** Object e,StackTrace st,oba ignorované.

**Výstup:** void úspěšného náhradního konce.

**Postup:** Prázdný onError nepřehodí chybu do nového _retez.

**Vedlejší účinky:** Neloguje ani neopakuje práci.

**Chyby a meze:** Chyba původního vysledek vráceného volajícímu zůstává.

**Volající a souvislosti:** Error handler v _serialne.

**Čas, účty a souběh:** Další práce pokračuje i po chybě předchůdce.

<a id="symbol-61083d511fa45432"></a>
## SensorSessionService.getAll

`SYMBOL-61083d511fa45432` · `method` · řádky 135–155 (HEAD).

```dart
/// Všechny lokálně známé session (nejnovější první).
  Future<List<SensorSession>> getAll()
```

**Účel:** Načte všechny místní relace přihlášeného účtu pro zobrazení a změny.

**Vstupy:** Globální storageKey sensor_sessions_v1, ownerKey a AccountScope.

**Výstup:** Seznam od nejnovějšího startedAt; const[] při cizím vlastníkovi, chybě i chybném JSON.

**Postup:** getInstance→reload→[`_zahodCiziSeznam`](#symbol-32f0e2c28167914b) (true⇒const[])→getString→decodeList.

**Vedlejší účinky:** Obnoví cache preferences. Při cizím vlastníkovi smaže seznam i vlastníka, vynuluje backoff prázdné obnovy a zvýší revision; HTTP nevolá.

**Chyby a meze:** Catch loguje read error a vrací []; chybný JSON také znamená []. Pojistka sama nevyhazuje a při chybě seznam ponechá.

**Volající a souvislosti:** getActive,_start,updateSession,deleteSession,push,pull,dedup — všechny tedy procházejí pojistkou.

**Čas, účty a souběh:** Porovnává jen číselné id účtu, bez serveru a generation; čtení není transakce s následným zápisem.

<a id="symbol-873b8ab08845f441"></a>
## SensorSessionService.getActive

`SYMBOL-873b8ab08845f441` · `method` · řádky 157–168.

```dart
/// VŠECHNY běžící session (bez `endedAt`), nejnovější první.
  ///
  /// ⚠️ SOUBĚŽNÉ SENZORY: od 8/2026 smí běžet víc senzorů zároveň (Libre +
  /// Dexcom vedle sebe). Karta na dashboardu, karta v hubu i připomínky proto
  /// pracují s tímhle SEZNAMEM — kdyby braly jen [getCurrent], druhý senzor by
  /// tiše zmizel a jeho výměnu by uživatel prošvihl.
  ///
  /// Vrací i session PO expiraci — přetečení se nesmí schovat (viz docstring).
  Future<List<SensorSession>> getActive()
```

**Účel:** Vybere všechny neukončené relace včetně přeteklých.

**Vstupy:** Seznam z getAll.

**Výstup:** Nový list endedAt==null ve stávajícím pořadí.

**Postup:** where kontroluje pouze endedAt, nikoli evaluate nebo CGM.

**Vedlejší účinky:** Čtení přes getAll.

**Chyby a meze:** Čtecí chyba se projeví jako prázdná sada.

**Volající a souvislosti:** Hub,dashboard,wizard,getCurrent,activeForFamily,připomínky.

**Čas, účty a souběh:** Expirace aktivitu neukončuje; souběžné relace zůstávají.

<a id="symbol-8aed2451bf6237ce"></a>
## SensorSessionService.getActive.@where:1

`SYMBOL-8aed2451bf6237ce` · `callback` · řádky 167–167.

```dart
(s)
```

Stabilní role: `sensor-session.active.keep-unended`.

**Účel:** Ponechá relaci bez zaznamenaného konce.

**Vstupy:** SensorSession s.

**Výstup:** bool s.endedAt==null.

**Postup:** Nehodnotí délku,typ,stáří ani účet.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** Typovaný predikát nemá dynamic cast.

**Volající a souvislosti:** where v getActive.

**Čas, účty a souběh:** Po odhadovaném konci stále projde, dokud endedAt není zadané.

<a id="symbol-2dd0b58da28affa0"></a>
## SensorSessionService.getCurrent

`SYMBOL-2dd0b58da28affa0` · `method` · řádky 170–179.

```dart
/// Aktuálně běžící session (bez `endedAt`), nebo null když žádná není.
  ///
  /// ⚠️ Když běží víc senzorů, vrací **jen ten nejnovější**. Nové volající
  /// pište proti [getActive] — tahle metoda tu zůstává kvůli zpětné
  /// kompatibilitě a pro místa, kde opravdu stačí „nějaký běžící" (např.
  /// prefill dialogu).
  Future<SensorSession?> getCurrent()
```

**Účel:** Vrátí nejnovější neukončenou relaci pro obecné předvyplnění.

**Vstupy:** Výsledek getActive.

**Výstup:** První relace nebo null.

**Postup:** isEmpty?null:first po await.

**Vedlejší účinky:** Čtení místního seznamu.

**Chyby a meze:** Prázdno a read failure nerozlišuje.

**Volající a souvislosti:** Wizard při neurčené rodině; cílené detaily volají activeForFamily.

**Čas, účty a souběh:** Ostatní souběžné relace výsledek neobsahuje; pořadí dědí ze startu.

<a id="symbol-44c2d1d92d27aeba"></a>
## SensorSessionService.activeForFamily

`SYMBOL-44c2d1d92d27aeba` · `method` · řádky 181–203.

```dart
/// Běžící session patřící ke ZDROJI [family] ('libre' | 'dexcom').
  ///
  /// Pořadí hledání (vyhrává první nález):
  ///   1. session, jejíž [familyOf] se shoduje,
  ///   2. session s NEURČENÝM typem (`sensorType == null` nebo neznámý) —
  ///      to jsou starší záznamy z doby, kdy se model senzoru neukládal, a
  ///      je to skoro jistě týž senzor.
  ///
  /// ⚠️ Bod 2 je pojistka zpětné kompatibility: bez něj by uživatel s jednou
  /// „netypovanou" session přestal být pro Libre detekci vidět a appka by mu
  /// založila DRUHÝ senzor místo výměny toho jednoho.
  ///
  /// null = běží jen senzory JINÉ známé rodiny (nebo nic).
  Future<SensorSession?> activeForFamily(String family)
```

**Účel:** Najde aktivní relaci rodiny s legacy fallbackem.

**Vstupy:** Přesný String family a getActive.

**Výstup:** První shodná rodina, jinak první neurčená, jinak null.

**Postup:** Dvě smyčky dávají přesné familyOf shodě přednost před libovolným null typem.

**Vedlejší účinky:** Pouze čtení; nic neukončí.

**Chyby a meze:** family sama nenormalizuje; neznámý model může být fallback.

**Volající a souvislosti:** Libre/Dexcom detail,LLU potvrzení,SensorLifetimeStep.

**Čas, účty a souběh:** Obě hledání nad jedním snapshotem bez ověření živosti.

<a id="symbol-c4278987c91d9449"></a>
## SensorSessionService._save

`SYMBOL-c4278987c91d9449` · `method` · řádky 205–234.

```dart
/// Zapiš celý seznam (ořízne na [maxStoredSessions], seřadí nejnovější první).
  Future<void> _save(
    List<SensorSession> sessions, {
    bool neodeslano = false,
  })
```

**Účel:** Uloží seřazený místní seznam a oznámí změnu UI.

**Vstupy:** List sessions, `neodeslano` (výchozí false) a limit historie 20.

**Výstup:** Future\<void> po zápisu,owner pokusu a revision++.

**Postup:** Kopie→descending sort→při >20 trim→reload→při `neodeslano` a nastaveném API nejdřív `unsentKey` = čas v µs→JSON→setString→_setOwner→revision.

**Vedlejší účinky:** Přepíše globální seznam a případně owner; ValueNotifier upozorní posluchače.

**Chyby a meze:** Setter bool ignoruje; výjimky získání/zápisu/JSON propagují, _setOwner chyby tlumí.

**Volající a souvislosti:** _start,updateSession,deleteSession,pullIfEmpty.

**Čas, účty a souběh:** Bez fronty/CAS; souběžné read-modify-write se mohou přepsat. Revision není serverový ACK ani důkaz durability.

<a id="symbol-f09a971831f25e30"></a>
## SensorSessionService._save.@sort:1

`SYMBOL-f09a971831f25e30` · `callback` · řádky 214–214.

```dart
(a, b)
```

Stabilní role: `sensor-session.save.sort-newest-first`.

**Účel:** Seřadí kopii od nejnovějšího nasazení.

**Vstupy:** Relace a,b.

**Výstup:** Int b.startedAt.compareTo(a.startedAt).

**Postup:** Obrácený časový komparátor bez id.

**Vedlejší účinky:** Mění pořadí kopie.

**Chyby a meze:** Shodný start vrací 0 bez stabilního tie pořadí.

**Volající a souvislosti:** sort ve _save.

**Čas, účty a souběh:** Určuje prioritu historie při ořezu.

<a id="symbol-0de7787081a69af6"></a>
## SensorSessionService._save.@map:1

`SYMBOL-0de7787081a69af6` · `callback` · řádky 230–230.

```dart
(s)
```

Stabilní role: `sensor-session.save.encode-local-row`.

**Účel:** Převede zachovanou relaci do místního JSON.

**Vstupy:** SensorSession s z trimmed.

**Výstup:** Map s.toJson().

**Postup:** Deleguje camelCase serializaci.

**Vedlejší účinky:** Bez HTTP a skladu.

**Chyby a meze:** Serializační chyba může ukončit _save před zápisem.

**Volající a souvislosti:** trimmed.map ve _save.

**Čas, účty a souběh:** Pro serverový UTC tvar existuje odlišné toWire.

<a id="symbol-081b43f1451120ed"></a>
## SensorSessionService._trimKeepingActive

`SYMBOL-081b43f1451120ed` · `method` · řádky 266–283.

```dart
/// Ořez historie, který NIKDY nezahodí běžící session.
  ///
  /// ⚠️ Naivní `sublist(0, 20)` (podle času nasazení) by u dvou souběžných
  /// senzorů uměl vyhodit ten druhý: přeteklý senzor nasazený před dvěma
  /// měsíci je „starý" a stačí 20 novějších záznamů, aby vypadl. Uživateli by
  /// pak zmizela karta i připomínka výměny — přesně to, co tahle funkce má
  /// znemožnit. Běžící mají absolutní přednost, zbytek místa dostane nejnovější
  /// historie.
  static List<SensorSession> _trimKeepingActive(List<SensorSession> sorted)
```

**Účel:** Omezí historii se zachováním všech aktivních relací.

**Vstupy:** Sestupně seřazený sorted.

**Výstup:** Nový seřazený list aktivních plus vybraná historie.

**Postup:** active/ended; room=20-active.length; při room>0 ended.take(room); sort.

**Vedlejší účinky:** Vstup nemění, odříznutou historii na serveru nemaže.

**Chyby a meze:** Více než 20 aktivních překročí celkový limit 20.

**Volající a souvislosti:** _save při délce>20.

**Čas, účty a souběh:** Aktivní mají přednost i velmi staré; tie start nemá id řazení.

<a id="symbol-a96717338470cf77"></a>
## SensorSessionService._trimKeepingActive.@where:1

`SYMBOL-a96717338470cf77` · `callback` · řádky 275–275.

```dart
(s)
```

Stabilní role: `sensor-session.trim.keep-active`.

**Účel:** Vybere aktivní relace chráněné před ořezem.

**Vstupy:** Relace s.

**Výstup:** bool endedAt==null.

**Postup:** Oddělí active bez evaluate.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Expirace nevyřazuje.

**Volající a souvislosti:** První where v trim.

**Čas, účty a souběh:** Pořadí převezme ze vstupu před finálním sortem.

<a id="symbol-df15b6321494e88e"></a>
## SensorSessionService._trimKeepingActive.@where:2

`SYMBOL-df15b6321494e88e` · `callback` · řádky 276–276.

```dart
(s)
```

Stabilní role: `sensor-session.trim.select-ended-history`.

**Účel:** Vybere ukončenou historii pro zbývající místo.

**Vstupy:** Relace s.

**Výstup:** bool endedAt!=null.

**Postup:** Oddělí ended, počet omezí až take(room).

**Vedlejší účinky:** Bez serverového tombstone.

**Chyby a meze:** Neověřuje endedAt proti startu.

**Volající a souvislosti:** Druhý where v trim.

**Čas, účty a souběh:** Nejnovější historie má přednost díky pořadí vstupu.

<a id="symbol-2436c947edd49081"></a>
## SensorSessionService._trimKeepingActive.@sort:1

`SYMBOL-2436c947edd49081` · `callback` · řádky 281–281.

```dart
(a, b)
```

Stabilní role: `sensor-session.trim.sort-retained-newest`.

**Účel:** Spojí zachovaná data do časového pořadí.

**Vstupy:** Relace a,b.

**Výstup:** Descending start compare int.

**Postup:** b.startedAt.compareTo(a.startedAt).

**Vedlejší účinky:** Seřadí nový kept list.

**Chyby a meze:** Rovné starty bez id tie-break.

**Volající a souvislosti:** Finální sort trim.

**Čas, účty a souběh:** Přednost aktivních určuje zachování, nikoli zvláštní pořadí výsledku.

<a id="symbol-a0fbc0a2260615d9"></a>
## SensorSessionService.replaceSensor

`SYMBOL-a0fbc0a2260615d9` · `method` · řádky 285–312.

```dart
/// Zaznamenej výměnu senzoru: ukonči běžící session a založ novou.
  ///
  /// [startedAt] smí být i v minulosti — uživatel často klikne až později
  /// („jeden nikdy neví, kdy to budu chtít zadávat"). Vrací novou session.
  ///
  /// [replacesSessionId] = id senzoru, který se vyměňuje. **null = ukončí se
  /// VŠECHNY běžící** (přesně chování před souběžnými senzory — proto je to
  /// výchozí hodnota a starší volající se nemusí měnit). Když běží dva senzory,
  /// UI vždycky předá konkrétní id, aby výměna Libre neukončila Dexcom.
  ///
  /// ⚠️ Zásoby tahle metoda NEODEČÍTÁ. To dělá až UI po POTVRZENÍ uživatelem.
  Future<SensorSession> replaceSensor({
    required DateTime startedAt,
    required int durationDays,
    String? sensorType,
    String source = 'manual',
    String? sensorSerial,
    String? replacesSessionId,
  })
```

**Účel:** Zaznamená výměnu a ukončí vybrané běžící relace.

**Vstupy:** start,duration; optional typ,serial,source manual,replacesSessionId.

**Výstup:** Future nové relace.

**Postup:** _start endActive:true; null cílové id znamená všechny aktivní.

**Vedlejší účinky:** Místní zápis a forced push přes _start; bez skladu/scheduleru.

**Chyby a meze:** Místní chyba propaguje; návrat nečeká na HTTP ACK.

**Volající a souvislosti:** Dialog výměny a LLU potvrzení předávají konkrétní id.

**Čas, účty a souběh:** Starý konec nebude před jeho startem; budoucnost sama nezakazuje.

<a id="symbol-34cd805e47d7e12a"></a>
## SensorSessionService.addSensor

`SYMBOL-34cd805e47d7e12a` · `method` · řádky 314–335.

```dart
/// Přidej DALŠÍ souběžně běžící senzor — **nic neukončuje**.
  ///
  /// Pro případ „k běžícímu Libre si nasazuju ještě Dexcom". Každý senzor si
  /// pak žije vlastní životností, má vlastní odpočet i vlastní připomínku.
  ///
  /// ⚠️ Zásoby tahle metoda NEODEČÍTÁ (stejně jako [replaceSensor]).
  Future<SensorSession> addSensor({
    required DateTime startedAt,
    required int durationDays,
    String? sensorType,
    String source = 'manual',
    String? sensorSerial,
  })
```

**Účel:** Přidá souběžnou relaci bez ukončení ostatních.

**Vstupy:** start,duration; nullable typ/serial,source manual.

**Výstup:** Future nové relace.

**Postup:** _start endActive:false,replacesSessionId:null.

**Vedlejší účinky:** Nový místní seznam a forced push; bez odečtu/připomínky.

**Chyby a meze:** _save může vyhodit; návrat není serverové potvrzení.

**Volající a souvislosti:** Wizard,Přidat další,LLU bez staré Libre relace.

**Čas, účty a souběh:** Bez dedupu; každý _start vytvoří nové UUID.

<a id="symbol-93b7e8b58f72ef4a"></a>
## SensorSessionService._start

`SYMBOL-93b7e8b58f72ef4a` · `method` · řádky 337–373.

```dart
Future<SensorSession> _start({
    required DateTime startedAt,
    required int durationDays,
    required String? sensorType,
    required String source,
    required String? sensorSerial,
    required bool endActive,
    required String? replacesSessionId,
  })
```

**Účel:** Provede společný místní zápis přidání nebo výměny.

**Vstupy:** Nová data,endActive a nullable cílové id.

**Výstup:** Nová relace po await _save.

**Postup:** Snapshot; vybraný aktivní konec=max(starý start,nový start); UUID,clamp 1–30,source jen exactauto_llu jinakmanual; save created+rest s `neodeslano: true` (N-4).

**Vedlejší účinky:** Přepíše seznam/owner/revision a potom unawaited forced push.

**Chyby a meze:** _save chyby propagují; getAll může při poruše dát[]. Typ/serial/future start nevaliduje.

**Volající a souvislosti:** replaceSensor a addSensor.

**Čas, účty a souběh:** Místní změna není v queue/CAS; souběžný snapshot lze přepsat. Bez čekání na PUT,sklad či plán.

<a id="symbol-dbeff064ad229419"></a>
## SensorSessionService.updateSession

`SYMBOL-dbeff064ad229419` · `method` · řádky 375–399.

```dart
/// Uprav existující session (čas nasazení / délka / typ). Nemění identitu.
  Future<SensorSession?> updateSession(
    String id, {
    DateTime? startedAt,
    int? durationDays,
    String? sensorType,
    bool? supplyDeducted,
    DateTime? endedAt,
  })
```

**Účel:** Upraví první nalezenou relaci se stejnou identitou.

**Vstupy:** id,nullable start/duration/type/supplyDeducted/end.

**Výstup:** Upravená relace nebo null při nenalezení.

**Postup:** indexWhere→copyWith,neprázdnou duration clamp→save list s `neodeslano: true` (N-4)→unawaited forced push.

**Vedlejší účinky:** Místní seznam/owner/revision; příznak supplyDeducted není odečet.

**Chyby a meze:** _save chyby propagují; copyWith null neumí vymazat typ/konec.

**Volající a souvislosti:** Dialog úpravy a askSensorSupplyDeduction po consume.

**Čas, účty a souběh:** Bez CAS/generation; návrat není potvrzení serveru ani skladu.

<a id="symbol-edbe2d92177d6221"></a>
## SensorSessionService.updateSession.@indexWhere:1

`SYMBOL-edbe2d92177d6221` · `callback` · řádky 385–385.

```dart
(s)
```

Stabilní role: `sensor-session.update.match-id`.

**Účel:** Najde první cílové id.

**Vstupy:** Relace s a zachycený id.

**Výstup:** bool s.id==id.

**Postup:** Přesné porovnání bez trim.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Duplicity neodmítá.

**Volající a souvislosti:** indexWhere v updateSession.

**Čas, účty a souběh:** Jeden načtený snapshot.

<a id="symbol-2cd715b3d9d7ac64"></a>
## SensorSessionService.deleteSession

`SYMBOL-2cd715b3d9d7ac64` · `method` · řádky 401–420.

```dart
/// Smaž session (uživatel ji zadal omylem). Lokálně i na serveru (tombstone).
  ///
  /// HR05 (audit 2026-09-23): komentář sliboval tombstone, kód ho neměl —
  /// offline smazání poslední session se jen `debugPrint`-lo a příští
  /// [pullIfEmpty] (prázdný lokál!) ji ze serveru vrátil zpátky. Teď se id
  /// NEJDŘÍV zapíše do trvalého seznamu čekajících smazání, pak se smaže
  /// lokálně; DELETE se opakuje v každém syncu, dokud server nepotvrdí, a pull
  /// tombstonované session nikdy neobnoví.
  Future<void> deleteSession(String id)
```

**Účel:** Smaže místní relaci a pokusí se zařadit serverové smazání.

**Vstupy:** id a snapshot getAll.

**Výstup:** Future\<void>; nenalezené id ihned return.

**Postup:** Filtr všech shod; s API+owner přidá tombstone a id do PUT setu; save rest; unawaited flush.

**Vedlejší účinky:** Seznam,tombstone,revision a následný DELETE; scheduler sama neruší.

**Chyby a meze:** _addTombstone chyby tlumí a setter bool není ACK; _save může vyhodit.

**Volající a souvislosti:** Ve vlastním aktuálním mobile/lib nebylo nalezeno volání mimo deklaraci; jde o veřejný dostupný helper, nikoli doložený současný UI krok.

**Čas, účty a souběh:** Místní změna není ve frontě; set zaznamená smazání během PUT pro opětovné odstranění.

<a id="symbol-76693f938ce192c1"></a>
## SensorSessionService.deleteSession.@where:1

`SYMBOL-76693f938ce192c1` · `callback` · řádky 411–411.

```dart
(s)
```

Stabilní role: `sensor-session.delete.exclude-id`.

**Účel:** Ponechá ostatní relace.

**Vstupy:** Relace s a id.

**Výstup:** bool s.id!=id.

**Postup:** Vyřadí všechny shody včetně případných duplicit.

**Vedlejší účinky:** Vytvoří rest bez mutace modelu.

**Chyby a meze:** Bez validace formátu id.

**Volající a souvislosti:** where v deleteSession.

**Čas, účty a souběh:** Filtr jednoho snapshotu nezahrne souběžnou novou změnu.

<a id="symbol-c3ccc6ba551b798f"></a>
## SensorSessionService._tombstoneKey

`SYMBOL-c3ccc6ba551b798f` · `method` · řádky 423–431.

```dart
Future<String> _tombstoneKey()
```

**Účel:** Odvodí název fronty smazání podle uloženého účtu.

**Vstupy:** Volitelný AccountScope.getStoredAccountUserId.

**Výstup:** sensor_sessions_tombstones_v1_\<id>,nebo suffix nezname.

**Postup:** Čtení uid; výjimka→null; prefix+suffix.

**Vedlejší účinky:** Pouze možné čtení identity přes scope.

**Chyby a meze:** Chybu tlumí; bez scope/uid sdílí klíč nezname.

**Volající a souvislosti:** cekajiciSmazani a _writeTombstones.

**Čas, účty a souběh:** Klíč se odvozuje znovu pro každé volání, bez capture celé transakce či generation guardu.

<a id="symbol-33f87677a71d7a57"></a>
## SensorSessionService.cekajiciSmazani

`SYMBOL-33f87677a71d7a57` · `method` · řádky 433–448.

```dart
/// Id session smazaných lokálně, jejichž DELETE server ještě nepotvrdil
  /// (aktuální účet).
  Future<Set<String>> cekajiciSmazani()
```

**Účel:** Načte množinu čekajících serverových smazání.

**Vstupy:** Preferences a aktuální _tombstoneKey.

**Výstup:** Set\<String>,při nepřítomnosti/chybě{}.

**Postup:** reload→getString→JSON list→whereType\<String>().toSet().

**Vedlejší účinky:** Reload cache; bez síťového mazání.

**Chyby a meze:** NeList/prázdno/catch→{}; nonString ignoruje,prázdné stringy neodmítá.

**Volající a souvislosti:** _addTombstone,flush,pullIfEmpty.

**Čas, účty a souběh:** Prázdná množina není důkaz dřívějšího trvalého zápisu; účet se určuje při čtení.

<a id="symbol-7ce156ef3bd76bbe"></a>
## SensorSessionService._writeTombstones

`SYMBOL-7ce156ef3bd76bbe` · `method` · řádky 450–458.

```dart
Future<void> _writeTombstones(Set<String> ids)
```

**Účel:** Přepíše nebo odstraní místní frontu smazání.

**Vstupy:** Set\<String> ids.

**Výstup:** Future\<void> po remove/setString.

**Postup:** getInstance bez reload; nový key; prázdné remove,jinak JSON lexikograficky seřazených id.

**Vedlejší účinky:** Mění jeden preference klíč.

**Chyby a meze:** Výjimky propagují,bool setteru ignoruje.

**Volající a souvislosti:** _addTombstone a vnitřní flush.

**Čas, účty a souběh:** Bez CAS; klíč není zachovaný z předchozího čtení. Současná přidání/změna účtu nejsou atomicky chráněny.

<a id="symbol-52c65d02e94ac6b1"></a>
## SensorSessionService._addTombstone

`SYMBOL-52c65d02e94ac6b1` · `method` · řádky 460–467.

```dart
Future<void> _addTombstone(String id)
```

**Účel:** Pokusí se přidat čekající id bez blokace UI výjimkou.

**Vstupy:** String id.

**Výstup:** Future\<void> bez výsledku úspěchu.

**Postup:** Načte set; pouze při ids.add true zapíše.

**Vedlejší účinky:** Možný zápis fronty,známé id znovu nezapisuje.

**Chyby a meze:** Catch loguje a pohltí chybu; setter bool není zkontrolován.

**Volající a souvislosti:** deleteSession a post-PUT oprava.

**Čas, účty a souběh:** Read-modify-write místního přidávání nemá zámek proti dalším instancím ani změně účtu.

<a id="symbol-3d3995371fa634d0"></a>
## SensorSessionService.odeslatCekajiciSmazani

`SYMBOL-3d3995371fa634d0` · `method` · řádky 469–479.

```dart
/// Pošli všechna čekající smazání. Potvrzené (2xx, i 404 = už není) se ze
  /// seznamu odeberou; výpadek je nechá na příští sync. Vrací počet
  /// potvrzených. Nikdy nevyhazuje.
  ///
  /// ⭐ NEW-MOB-03: běží v sériové frontě ZA případným rozběhnutým PUT
  /// (DELETE nikdy nepředběhne zálohu, která by session oživila).
  Future<int> odeslatCekajiciSmazani()
```

**Účel:** Zařadí flush za případný PUT této instance.

**Vstupy:** Volitelný _api.

**Výstup:** Future\<int> potvrzených id; bez API0.

**Postup:** api null→value(0); jinak _serialne callback volá vnitřní flush.

**Vedlejší účinky:** Možné DELETE a přepsání fronty.

**Chyby a meze:** Běžné chyby tlumí vnitřní tělo; fronta zachová jeho výsledek.

**Volající a souvislosti:** deleteSession,push při busy,pullIfEmpty.

**Čas, účty a souběh:** Capture účtu/generace zde není; pořadí se týká jediné instance.

<a id="symbol-981e1486273e26ee"></a>
## SensorSessionService.odeslatCekajiciSmazani.@_serialne:1

`SYMBOL-981e1486273e26ee` · `callback` · řádky 478–478.

```dart
()
```

Stabilní role: `sensor-session.delete.flush-queued`.

**Účel:** Spustí vnitřní flush v queue.

**Vstupy:** Zachycený nenulový API klient.

**Výstup:** Future\<int> z bezZamku těla.

**Postup:** Přímá delegace bez druhého zamčení.

**Vedlejší účinky:** DELETE a preferences řeší volané tělo.

**Chyby a meze:** Bez vlastního catch/retry.

**Volající a souvislosti:** _serialne v odeslatCekajiciSmazani.

**Čas, účty a souběh:** Uvnitř již zamčeného push se používá přímé tělo,aby fronta nečekala sama na sebe.

<a id="symbol-8fb5409c593932eb"></a>
## SensorSessionService._odeslatCekajiciSmazaniBezZamku

`SYMBOL-8fb5409c593932eb` · `method` · řádky 481–517.

```dart
/// Tělo [odeslatCekajiciSmazani] — ⛔ volat jen UVNITŘ sériové fronty
  /// (z [push] bez druhého zamčení, jinak by se fronta zablokovala sama
  /// na sebe).
  Future<int> _odeslatCekajiciSmazaniBezZamku(
    SensorSessionsApiClient api,
  )
```

**Účel:** Odešle čekající id a odstraní potvrzená z fronty.

**Vstupy:** API a aktuální tombstone sada.

**Výstup:** Int potvrzeno až po zápisu zbytku.

**Postup:** Sekvenční await delete; úspěch/Dio404→hotovo; znovu načte set,removeAll(hotovo),zapíše.

**Vedlejší účinky:** HTTP DELETE a preference zápis.

**Chyby a meze:** Jednotlivé chyby nechají id čekat; outer catch loguje. Při throw finálního zápisu vrátí 0 i po DELETE; false bool neodhalí.

**Volající a souvislosti:** Queue obal flush a _pushBezZamku před/po PUT.

**Čas, účty a souběh:** Bez vlastního lock/owner/generation guardu. Reload pomůže zachovat nová id,ale neřeší celý souběh či změnu účtu.

<a id="symbol-5bc44d131b8725d3"></a>
## SensorSessionService.push

`SYMBOL-5bc44d131b8725d3` · `method` · řádky 520–540.

```dart
/// Pošli lokální sadu session na server. [force] = ignoruj throttle.
  ///
  /// ⭐ NEW-MOB-03: celé tělo (čekající smazání + PUT + kontrola po PUT) běží
  /// v JEDNÉ sériové frontě s [odeslatCekajiciSmazani]. Už rozběhnutá /
  /// zařazená záloha ⇒ druhá se nezakládá (jako dřív), jen se ZA ni zařadí
  /// odeslání čekajících smazání.
  Future<void> push({bool force = false})
```

**Účel:** Spustí instanční zálohu nebo pouze zařadí smazání.

**Vstupy:** force defaultfalse,_api,_pushInFlight.

**Výstup:** Future\<void>,nikoli počet ACK.

**Postup:** Bez API return; busy→await flush+return; jinak busy true,queue tělo,finally false.

**Vedlejší účinky:** Příznak a síťové tělo ve frontě.

**Chyby a meze:** Vnitřní tělo chyby tlumí; finally uvolní busy při selhání.

**Volající a souvislosti:** _start/update unawaited force:true;SyncService force:false.

**Čas, účty a souběh:** Druhá změna během PUT nezařadí novou sadu PUT, jen flush DELETE. K dalšímu pokusu o odeslání aktuálnějšího místního stavu je potřeba nové spuštění push; jeho úspěch tato větev nezaručuje.

<a id="symbol-581c5d4603ef3108"></a>
## SensorSessionService.push.@_serialne:1

`SYMBOL-581c5d4603ef3108` · `callback` · řádky 536–536.

```dart
()
```

Stabilní role: `sensor-session.push.execute-queued`.

**Účel:** Spustí záložní tělo v rezervovaném queue článku.

**Vstupy:** api a force.

**Výstup:** Future\<void> _pushBezZamku.

**Postup:** Předá parametry beze změny.

**Vedlejší účinky:** Síť a tombstones provádí volané tělo.

**Chyby a meze:** Bez vlastního catch/retry.

**Volající a souvislosti:** _serialne po _pushInFlight=true.

**Čas, účty a souběh:** Throttle se posoudí při skutečném provádění až za předchozí prací.

<a id="symbol-6ea132c0d18f9b1b"></a>
## SensorSessionService._pushBezZamku

`SYMBOL-6ea132c0d18f9b1b` · `method` · řádky 542–606.

```dart
/// Tělo [push] — ⛔ volat jen uvnitř sériové fronty.
  Future<void> _pushBezZamku(
    SensorSessionsApiClient api, {
    required bool force,
  })
```

**Účel:** Odešle snapshot a opraví id smazaná během PUT.

**Vstupy:** api,force,local owner,lastPush a _smazanoBehemPut.

**Výstup:** Future\<void>;response řádky se nepoužijí.

**Postup:** Nejprve flush i při throttlu; přečte značku `unsentKey` (N-4); bez force, bez značky a <5min return; prázdný seznam značku odepíše a return; cizí owner return. Capture generation+set; PUT toWire; finally clear set; úspěch lastPush=now a při stejné generaci odepíše značku, jen pokud se mezitím nezměnila; průnik smazaných+odeslaných znovu tombstone+flush jen current generation+owner.

**Vedlejší účinky:** PUT zálohy,DELETE před/případně po,lastPush a in-flight set.

**Chyby a meze:** Catch loguje. Selhání PUT/parse přeskočí lastPush i post-PUT větev,přesto mohl server commitnout.

**Volající a souvislosti:** Pouze queue callback push.

**Čas, účty a souběh:** Generation podmiňuje dodatečné smazání,neruší request a nechrání všechny lokální kroky. Vlastní fronta není meziprocesová.

<a id="symbol-56584ee8ac3b0365"></a>
## SensorSessionService._pushBezZamku.@map:1

`SYMBOL-56584ee8ac3b0365` · `callback` · řádky 591–591.

```dart
(x)
```

Stabilní role: `sensor-session.push.collect-sent-ids`.

**Účel:** Vytvoří identity skutečného PUT snapshotu.

**Vstupy:** SensorSession x ze sessions.

**Výstup:** String x.id pro toSet.

**Postup:** Extrahuje id; průnik určí opětovné smazání.

**Vedlejší účinky:** Bez nového HTTP.

**Chyby a meze:** Duplicity sloučí následný set.

**Volající a souvislosti:** sessions.map po úspěšném putAll.

**Čas, účty a souběh:** Nečte nový lokál; vztahuje se ke konkrétnímu PUT.

<a id="symbol-a8209438c0ee06b1"></a>
## SensorSessionService.pullIfEmpty

`SYMBOL-a8209438c0ee06b1` · `method` · řádky 609–656.

```dart
/// Obnova na novém telefonu: stáhni session ze serveru, ale **JEN když
  /// lokálně žádná není**. Vrací počet obnovených (0 = nic se nedělo).
  ///
  /// Lokál je zdroj pravdy (uživatel zadává výměnu i offline) → serverová
  /// kopie NIKDY nepřepíše existující lokální stav.
  Future<int> pullIfEmpty({bool force = false})
```

**Účel:** Obnoví serverové relace po dvou prázdných místních čteních.

**Vstupy:** force defaultfalse,API,lastEmptyPull,tombstone snapshot.

**Výstup:** Počet parsovaných obnovených relací,jinak 0.

**Postup:** Local check→flush→čekající id→<6h backoff téže generace účtu→GET limit 20→fromWire bez tombstones→recheck→_save. Jen prázdné rows nastaví backoff (čas a generaci účtu).

**Vedlejší účinky:** GET,možné DELETE,local seznam/owner/revision.

**Chyby a meze:** Catch0; jeden cast může zrušit celou obnovu; chyba getAll vypadá jako prázdno.

**Volající a souvislosti:** SyncService před push;při restored>0 caller plánuje všechny aktivní.

**Čas, účty a souběh:** Pull není celý v queue ani generation guarded; recheck není atomický se _save,tombstones po GET znovu nefiltruje. Count může předcházet trimu.

<a id="symbol-871115b877c1d5fc"></a>
## SensorSessionService.isActivationTracked

`SYMBOL-871115b877c1d5fc` · `method` · řádky 664–694.

```dart
/// Má už uživatel session pro tuhle aktivaci? (dedup automatické detekce)
  ///
  /// Shoda podle SÉRIA (spolehlivé), a když sérium chybí, podle blízkosti času.
  /// Fail-safe směr = raději „už mám" (neptáme se) než dvojitá session.
  ///
  /// [family] omezí shodu PODLE ČASU jen na senzory téhož zdroje (+ ty bez
  /// určeného typu). ⚠️ Bez toho by u souběžných senzorů stačilo nasadit
  /// Dexcom pár hodin před Librem a detekce Libre by se navždy odmlčela
  /// („to už mám") — sérium se přitom neshoduje. Sériové číslo shodu dělá
  /// vždycky, bez ohledu na [family].
  Future<bool> isActivationTracked({
    String? sensorSerial,
    required DateTime activatedAt,
    String? family,
  })
```

**Účel:** Heuristicky porovná návrh aktivace s místní evidencí.

**Vstupy:** Nullable sensorSerial,required activatedAt,optional přesná family.

**Výstup:** bool první shody,jinakfalse.

**Postup:** Všechny i ended: exactneprázdné sérium true; přeskoč jinou známou family; abs(start-activation)<=12h true.

**Vedlejší účinky:** Pouze getAll;nic nezaloží.

**Chyby a meze:** Různá neprázdná sériová čísla stále mohou projít časem. Read failure přes[] znamenáfalse.

**Volající a souvislosti:** Lokální LLU fallback s family:libre;server má samostatný dedup.

**Čas, účty a souběh:** Bez aktivního/čerstvého filtru. 12h je aplikační tolerance,ne fyzická identifikace.

<a id="symbol-5092366407af837d"></a>
## SensorSessionService.fetchDetected

`SYMBOL-5092366407af837d` · `method` · řádky 696–721.

```dart
/// NÁVRH automatické detekce z LibreLinkUp (server jen čte, co poller
  /// zapsal — nic nezakládá). Vrací null, když není co nabízet nebo když
  /// dotaz selhal (offline).
  Future<DetectedSensor?> fetchDetected()
```

**Účel:** Načte serverový návrh Libre aktivace bez založení relace.

**Vstupy:** API a response available/activated_at.

**Výstup:** DetectedSensor nebo null.

**Postup:** available==true;String datum tryParse.toLocal;serial String?,already exacttrue,num days.toInt jinak 14.

**Vedlejší účinky:** GET detected;bez místního zápisu/skladu.

**Chyby a meze:** Catchnull i při HTTP/cast chybě;days zde ještě neclampuje.

**Volající a souvislosti:** Hub _load;null dovolí lokální fallback,alreadyTracked filtruje caller.

**Čas, účty a souběh:** Bez generation,stáří a vlastního dedupu. Návrh nepotvrzuje současné měření.

<a id="symbol-ec3d5815cdf6e729"></a>
## SensorSessionService._ownsLocalSessions

`SYMBOL-ec3d5815cdf6e729` · `method` · řádky 724–741.

```dart
Future<bool> _ownsLocalSessions()
```

**Účel:** Porovná owner globálního seznamu s identitou pro PUT.

**Vstupy:** AccountScope a preference owner int.

**Výstup:** bool;absence scope/id i chyba true.

**Postup:** Scope/current null true;owner null zkusí uložit current a true;jinak owner==current.

**Vedlejší účinky:** Legacy owner může zapsat.

**Chyby a meze:** Fail-open catchtrue;setInt bool neověřuje.

**Volající a souvislosti:** deleteSession před tombstone;push před PUT a dodatečným DELETE.

**Čas, účty a souběh:** Bez reload/generation snapshotu. getAll ani pull tuto kontrolu nevolají; getAll má od N3 vlastní pojistku [`_zahodCiziSeznam`](#symbol-32f0e2c28167914b).

<a id="symbol-32f0e2c28167914b"></a>
## SensorSessionService._zahodCiziSeznam

`SYMBOL-32f0e2c28167914b` · `method` · řádky 743–768 (HEAD).

```dart
Future<bool> _zahodCiziSeznam(SharedPreferences prefs)
```

**Účel:** Pojistka přepnutí účtu (N3): zahodí místní seznam relací, který patří jinému účtu než přihlášenému.

**Vstupy:** Preferences po reload od volajícího; AccountScope.

**Výstup:** `Future<bool>`: true = seznam patřil jinému účtu a byl zahozen; jinak false.

**Postup:** Scope null→false; vlastník null→false; current=getStoredAccountUserId; current null nebo shodný→false; jinak remove storageKey, ownerKey a `unsentKey` (N-4), `_lastEmptyPull=null`, log, revision++ a true.

**Vedlejší účinky:** Smaže místní seznam, vlastníka a značku neodeslané změny. Tombstony, serverovou kopii, naplánované připomínky ani zásoby nemění.

**Chyby a meze:** Celé tělo v try; výjimka vrací false a seznam zůstane (fail-open). Bool z remove nevyhodnocuje.

**Volající a souvislosti:** Pouze getAll, a tím všechny operace nad místním seznamem.

**Čas, účty a souběh:** Bez generation. Porovnává jen číselné id; stejné id na jiném serveru nepozná, to řeší úklid přepnutí. Po běžném úklidu vlastník už chybí, takže tato větev nenastane a backoff singletonu se nenuluje.

<a id="symbol-58f3a2166ac61594"></a>
## SensorSessionService._setOwner

`SYMBOL-58f3a2166ac61594` · `method` · řádky 770–779.

```dart
Future<void> _setOwner()
```

**Účel:** Pokusí se označit ukládaný seznam právě uloženým účtem.

**Vstupy:** AccountScope?.getStoredAccountUserId.

**Výstup:** Future\<void> bez potvrzení durability.

**Postup:** Null return,jinak setInt owner.

**Vedlejší účinky:** Může přepsat předchozího ownera.

**Chyby a meze:** Catch loguje;setter bool ignoruje.

**Volající a souvislosti:** _save po zápisu seznamu,před revision.

**Čas, účty a souběh:** Seznam/owner odděleně,bez transakce/generation;řádky vlastní účet nenesou.

<a id="symbol-a70615e4c12bc4e4"></a>
## SensorSessionService.labelFor

`SYMBOL-a70615e4c12bc4e4` · `method` · řádky 820–827.

```dart
/// Název modelu pro zobrazení; neznámý/null → obecné „Senzor"
  /// (ARB `sensorGenericLabel`; bez [l10n] česky).
  static String labelFor(String? sensorType, {AppLocalizations? l10n})
```

**Účel:** Převede známý model na centrální název.

**Vstupy:** Nullable sensorType a volitelné AppLocalizations l10n.

**Výstup:** Název z modelLabels, jinak obecný název: s předaným l10n lokalizovaný `sensorGenericLabel`, bez něj české „Senzor“. Volitelné l10n má APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 vrací obecný název vždy česky.

**Postup:** trim/lowercase;null/prázdno/neznámé fallback.

**Vedlejší účinky:** Bez I/O; lokalizaci sama nehledá, jen čte předané l10n.

**Chyby a meze:** Rodinný prefix nestačí pro konkrétní label.

**Volající a souvislosti:** sensorPresetLabel,katalog dialogu,SensorReminderService.

**Čas, účty a souběh:** Statický katalog není ověření výrobku ani živosti.

<a id="symbol-c6f0387f8dfc5748"></a>
## SensorSessionService.knownFamilies

`SYMBOL-c6f0387f8dfc5748` · `getter` · řádky 860–862.

```dart
/// Všechny známé rodiny senzorů (pořadí = pořadí v [familyPrefixes]).
  static List<String> get knownFamilies
```

**Účel:** Vydá rodiny rozpoznávané tabulkou.

**Vstupy:** familyPrefixes v pořadí libre, dexcom, syai.

**Výstup:** Nový fixed-length list String.

**Postup:** keys.toList(growable:false).

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Pevná délka není nezměnitelnost prvků,kopie však mapu nemění.

**Volající a souvislosti:** Ve mobile/lib nenalezen vlastní běžný caller mimo deklaraci.

**Čas, účty a souběh:** Pořadí tabulky není priorita CGM zdrojů.

<a id="symbol-8ec92775b08d0757"></a>
## SensorSessionService._familyForKey

`SYMBOL-8ec92775b08d0757` · `method` · řádky 864–875.

```dart
/// Společné jádro [familyOf] i [familyOfSourceId] — jedno pravidlo, jedna
  /// normalizace (trim + lowercase), jedna výjimka (`'none'` = „žádný senzor").
  static String? _familyForKey(String? raw)
```

**Účel:** Sdílí klasifikaci modelu i source id do rodiny.

**Vstupy:** Nullable raw.

**Výstup:** libre, dexcom, syai nebo null. Předpona syai pokrývá model syai_tag i ID zdroje syai; nejde o ověření fyzického čidla.

**Postup:** trim/lowercase;null/prázdno/none null;první odpovídající startsWith prefix.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a meze:** Neznámé null;prefix nevyžaduje přesný katalogový model.

**Volající a souvislosti:** familyOf a familyOfSourceId.

**Čas, účty a souběh:** Při překryvu rozhodne pořadí mapy,nikoli čerstvost dat.

<a id="symbol-d52ae9fe3b10da97"></a>
## SensorSessionService.familyOf

`SYMBOL-d52ae9fe3b10da97` · `method` · řádky 877–882.

```dart
/// ZDROJ senzoru podle MODELU: 'libre' | 'dexcom' | null (neurčeno/neznámý).
  ///
  /// Souběžné senzory se rozlišují právě takhle — je to totéž dělení jako
  /// u zdrojů glykémie (`libre_api` vs `dexcom_share`), takže „vyměnil jsem
  /// Libre" umí ukončit jen Libre a Dexcomu se ani nedotkne.
  static String? familyOf(String? sensorType)
```

**Účel:** Určí rodinu uloženého typu relace.

**Vstupy:** Nullable sensorType.

**Výstup:** Rodina libre, dexcom či syai, jinak null; přímo z _familyForKey. Starší komentář v uvedené signatuře vypisuje jen Libre/Dexcom, ale aktuální sdílený katalog zahrnuje i předponu syai.

**Postup:** Přímá delegace normalizaci.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Neznámé není automaticky libre.

**Volající a souvislosti:** activeForFamily,dedup,superseded,wizard,prefill.

**Čas, účty a souběh:** Metadata nejsou důkaz aktuálního měření.

<a id="symbol-30a680d060340a00"></a>
## SensorSessionService.familyOfSourceId

`SYMBOL-30a680d060340a00` · `method` · řádky 884–890.

```dart
/// Rodina pro ID zdroje z `CgmSourceRegistry.catalog` (`'libre_linkup'`,
  /// `'dexcom_share'`) — most mezi ZAZNAMENANOU session a REÁLNĚ DORAZIVŠÍMI
  /// daty.
  ///
  /// Zůstává to samostatná funkce (jiný vstup, jiný význam), ale pravidlo
  /// sdílí s [familyOf] — viz [familyPrefixes].
  static String? familyOfSourceId(String? sourceId)
```

**Účel:** Určí rodinu identifikátoru zdroje glukózy.

**Vstupy:** Nullable sourceId.

**Výstup:** Rodina libre, dexcom či syai, jinak null; přímo z _familyForKey. Starší komentář v uvedené signatuře vypisuje jen Libre/Dexcom, ale aktuální sdílený katalog zahrnuje i předponu syai.

**Postup:** Stejná normalizace,jiný význam vstupu než model.

**Vedlejší účinky:** Nečte hodnoty a nemění prioritu.

**Chyby a meze:** Neznámá předpona null se nepřidá do liveFamilies.

**Volající a souvislosti:** liveSensorFamilies po candidates.

**Čas, účty a souběh:** Tříhodinové okno řeší caller,nikoli tato funkce;není 15min freshness gate.

<a id="symbol-78cd246830b3e8c6"></a>
## SensorSessionService.isSupersededByLiveSensor

`SYMBOL-78cd246830b3e8c6` · `method` · řádky 905–959.

```dart
/// Je připomínka „možná jste zapomněl(a) zaznamenat výměnu" u [session]
  /// BEZPŘEDMĚTNÁ, protože uživateli měří jiný senzor?
  ///
  /// ## Proč to vzniklo (provoz 8/2026)
  /// Majitel má zaznamenaný Libre i Dexcom. Libre přestal používat, jeho session
  /// přetekla — a dashboard ho vyzýval, ať zaznamená výměnu senzoru, který
  /// nemá. Hláška odváděla pozornost od Dexcomu, který mu doopravdy běží.
  ///
  /// ## Pravidlo
  /// Připomínka na zapomenutou výměnu dává smysl **jen tehdy, když uživatel
  /// nemá jiný živý senzor**. Když jeden dojede a druhý měří, je to normální
  /// stav, ne opomenutí.
  ///
  /// ## SYMETRIE — pravidlo NEZNÁ „Libre" ani „Dexcom"
  /// Konkrétní podnět byl „dojel Libre, měří Dexcom", ale ve výpočtu není ani
  /// jedno jméno: porovnává se rodina session ([familyOf]) proti množině
  /// [liveFamilies]. Funguje to tedy **oběma směry i pro N rodin** —
  /// dojel Dexcom a měří Libre, dojely dva a měří třetí, atd. Nový CGM zdroj
  /// spadne do stejné logiky, jakmile je v [familyPrefixes] (a v
  /// `CgmSourceRegistry.catalog`); dokud tam není, jeho data se za „živá"
  /// nepočítají — což je fail-safe směr: připomínka spíš zůstane, než aby
  /// zmizela.
  ///
  /// ## „Aktivní senzor" = POZITIVNÍ DETEKCE
  /// [liveFamilies] jsou rodiny, ze kterých REÁLNĚ DORAZILA nedávná hodnota
  /// (viz [liveDataMaxAge]) — ne „má nastavenou životnost a neuplynula".
  /// Zaznamenaná session je ručně udržovaný údaj: může existovat pro senzor,
  /// který dávno nikdo nenosí. Kdyby stačila evidence, ztlumili bychom
  /// připomínku na základě téhož papíru, o kterém se ptáme, jestli platí.
  /// (`docs/KB-PRAVIDLO-pozitivni-detekce-2026-07-30.md`.)
  ///
  /// ## Kdy připomínka NAOPAK zůstane
  ///   * **Nic neměří** → uživatel nemá živý zdroj. Ztlumit připomínku právě
  ///     tady by bylo přesně naopak, než je správně; navíc na to má appka
  ///     samostatné ČERVENÉ varování (`CgmSourceRegistry` → banner + notifikace),
  ///     kterého se tenhle výpočet nedotýká.
  ///   * **Měří senzor TÉŽE rodiny** → Libre session přetekla, ale Libre data
  ///     pořád chodí = fyzicky se vyměnilo a jen se to nezaznamenalo. To je
  ///     učebnicový případ, na který ta věta je.
  ///
  /// Session s NEURČENÝM typem (`sensorType == null`, starší záznamy) rodinu
  /// nemá → vlastní rodinu potvrdit nejde a rozhoduje pravidlo „někdo jiný
  /// měří". Je to směr k méně šumu a nic bezpečnostního tím nemlčí.
  static bool isSupersededByLiveSensor(
    SensorSession session, {
    required Set<String> liveFamilies,
    DateTime? now,
  })
```

Značky z komentářů kódu jsou v citacích vynechané.

**Účel:** Posoudí zmírnění výzvy u přeteklé evidence díky jiné živé rodině.

**Vstupy:** Session,liveFamilies,optional now.

**Výstup:** True při overdue a neprázdné sadě živých rodin, pokud vlastní rodina není známá nebo v sadě chybí.

**Postup:** evaluate.isOverdue;prázdné false;own v live false;jinaktrue.

**Vedlejší účinky:** Nemění SensorState/relaci;caller mění větu nebo filtruje řádek.

**Chyby a meze:** Důvěřuje množině;nečte CGM. Neznámý typ s libovolnou live rodinou true.

**Volající a souvislosti:** Dashboard filtr,hub/detail text;SensorReminderService tuto gate nepoužívá.

**Čas, účty a souběh:** Caller tvoří live z3h/limit500. Vlastní UI heuristika není alarmová bezpečnostní podmínka.

<a id="symbol-bb4c29c9e4936175"></a>
## SensorSessionService.defaultDurationFor

`SYMBOL-bb4c29c9e4936175` · `method` · řádky 1002–1009.

```dart
/// Výchozí délka pro [sensorType]; neznámý/null → [fallbackDurationDays].
  static int defaultDurationFor(String? sensorType)
```

**Účel:** Vybere vlastní výchozí délku modelu.

**Vstupy:** Nullable sensorType.

**Výstup:** Libre 2 Plus / Libre 3 Plus 15 dní; Libre 3 a zdroj libre2 14 dní; modely Dexcom i zdroj dexcom 10 dní; syai_tag i zdroj syai 14 dní; neznámý typ 14 dní. Jsou to softwarové výchozí hodnoty, nikoli výrobní nebo klinické schválení životnosti.

**Postup:** trim/lowercase lookup s fallback 14.

**Vedlejší účinky:** Čistý lookup.

**Chyby a meze:** Samotné libre není v mapě a vrací 14;wizard preset ho převádí odlišně.

**Volající a souvislosti:** Wizard,katalog,LLU fallback,LluSensorInfo.modelLifetimeDays.

**Čas, účty a souběh:** Aplikační předvolby nejsou výrobní/klinické potvrzení.

<a id="symbol-4fd2f542e9c10826"></a>
## SensorSessionService.clampDuration

`SYMBOL-4fd2f542e9c10826` · `method` · řádky 1011–1018.

```dart
/// Uživatelský vstup → bezpečné číslo v <min, max>. Nikdy nevrátí 0
  /// (0 = „senzor skončil v okamžiku nasazení").
  static int clampDuration(int? days)
```

**Účel:** Omezí celočíselnou délku pro výpočet a ukládání.

**Vstupy:** Nullable int days.

**Výstup:** Int1..30 včetně mezí;null 14.

**Postup:** Null fallback;<1→1;>30→30;jinakponechá.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nemá float parser/round;num.toInt deserializérů je zvlášť a může selhat.

**Volající a souvislosti:** _start,update,evaluate,převody,UI,reminder.

**Čas, účty a souběh:** Vlastní aplikační mez neomezuje datum nasazení.

<a id="symbol-28114776bee72f53"></a>
## SensorSessionService.presetForWizardSensorType

`SYMBOL-28114776bee72f53` · `method` · řádky 1020–1043.

```dart
/// Mapování `sensor_type` z wizardu ('libre2'|'dexcom'|'none') na
  /// předvybraný MODEL senzoru v dialogu výměny.
  ///
  /// ⚠️ Bere i KONKRÉTNÍ model (`dexcom_g7`, `libre2plus`, …). Wizard dnes
  /// ukládá jen volbu zdroje, ale stejná hodnota k nám chodí i z poslední
  /// session a ze serveru — a když jsme ji dřív neuměli přečíst, spadlo se na
  /// fallback 14 dní, tedy na LIBRE životnost pro DEXCOM uživatele.
  /// Neznámý/`none`/prázdný → null (volající nechá fallback).
  static String? presetForWizardSensorType(String? wizardType)
```

**Účel:** Převede zdroj nebo model na předvýběr dialogu.

**Vstupy:** Nullable wizardType.

**Výstup:** libre/libre2 → libre2plus; dexcom → dexcom_one_plus; syai → syai_tag; známý model → jeho klíč; jinak null. Zdroj Syai z průvodce tak může předvybrat model Syai Tag v dialogu výměny. Samotný krok životnosti průvodce používá defaultDurationFor(syai), nikoli toto mapování.

**Postup:** Normalizace;none/prázdno reject;switch;containsKey duration katalogu.

**Vedlejší účinky:** Bez uložení.

**Chyby a meze:** Neznámý model null,nikoli vymyšlený fallback model.

**Volající a souvislosti:** Dialog _initPreset z relace a nastavení.

**Čas, účty a souběh:** libre2 preset 15 není defaultDurationFor(libre2)==14;výsledek určuje caller.

<a id="symbol-410b22228058fc59"></a>
## SensorSessionService.evaluate

`SYMBOL-410b22228058fc59` · `method` · řádky 1045–1082.

```dart
/// Vyhodnoť stav senzoru. Zaokrouhlování je ZÁMĚRNĚ konzervativní:
  /// zbývající dny dolů (radši řekni „1 den" než „2"), překročení nahoru.
  ///
  /// ⚠️ ČAS SE POČÍTÁ ABSOLUTNĚ (N × 24 h), ne po kalendářních dnech.
  /// Senzor doopravdy umírá po odběhnutém počtu hodin, ne o půlnoci — takže
  /// `startedAt.add(Duration(days: n))` je fyzikálně správně. Důsledek na
  /// přechodu letního času: senzor nasazený 20. 10. v 00:30 SELČ skončí
  /// 29. 10. ve 23:30 SEČ, tedy o kalendářní den dřív, než vyjde „20 + 10".
  /// Nepřepisujeme to na kalendářní počítání schválně — to by na podzim
  /// slíbilo hodinu navíc, kterou senzor nemá. Proto se konec VŽDY ukazuje
  /// i s hodinou ([endsText]).
  static SensorLifetime evaluate(SensorSession session, {DateTime? now})
```

**Účel:** Spočítá očekávaný konec a stav od zaznamenaného startu.

**Vstupy:** Session a now,jinak hodiny telefonu.

**Výstup:** SensorLifetime se signed remaining,floor dny,ceil překročení.

**Postup:** clamp;start+Duration(days);remaining=end-now;<=0 overdue,v přesném konci 0 dní navíc;jinak<=2×24h ending,ostatníok.

**Vedlejší účinky:** Bez ukončení relace,zápisu či alarmu.

**Chyby a meze:** Ignoruje endedAt a nevaliduje future start;extrémní DateTime/Duration může vyhodit.

**Volající a souvislosti:** Hub,dashboard,detaily,wizard,reminder,superseded.

**Čas, účty a souběh:** N×24h/mikrosekundy,ne kalendářní půlnoci;DST posune místní hodinu. Není fyzická expirace.

<a id="symbol-15167a792ed93523"></a>
## SensorSessionService.statusText

`SYMBOL-15167a792ed93523` · `method` · řádky 1090–1127.

```dart
/// Text odpočtu („kolik zbývá"). VŠECHNY karty používají tenhle.
  ///
  /// Nikdy neukáže záporný odpočet — přetečení přizná nejistotu
  /// (`docs/KB-PRAVIDLO-pozitivni-detekce-2026-07-30.md`).
  ///
  /// [supersededByLiveSensor] = uživateli měří JINÝ senzor (viz
  /// [isSupersededByLiveSensor]). Pak se u přeteklé session vypíše jen KONSTATOVÁNÍ
  /// stavu — vyzývat k zaznamenání výměny senzoru, který člověk přestal používat,
  /// je výzva k akci, která nedává smysl. Na dashboardu se takový řádek rovnou
  /// neukazuje; tenhle text je pro obrazovku Senzory, kde s ním jde něco udělat.
  ///
  /// [l10n] = texty z ARB (`sensorSession…`). Volá se jen z UI s contextem
  /// (`sensorStatusText` v `sensor_session_card.dart`); notifikace ho nepoužívá.
  static String statusText(
    AppLocalizations l10n,
    SensorLifetime life, {
    bool supersededByLiveSensor = false,
  })
```

**Účel:** Vytvoří jednotný lokalizovaný odpočet.

**Vstupy:** AppLocalizations,SensorLifetime,superseded defaultfalse.

**Výstup:** String sensorSession ARB.

**Postup:** Overdue2texty;jinak floorhodiny:<1 běhemhodiny,<24 hodiny;days<3 přesné dny/dny+hodiny;jinakdny.

**Vedlejší účinky:** Pouze formátování;bez nové evaluace.

**Chyby a meze:** Důvěřuje souladu state/remaining/days,model jej nevaliduje.

**Volající a souvislosti:** sensorStatusText wrapper v UI;nikoli text připomínky.

**Čas, účty a souběh:** Snapshot sám nestárne;superseded mění jen overdue větu,nikoli barvu.

<a id="symbol-e3ab7a12bd750aae"></a>
## SensorSessionService.endsText

`SYMBOL-e3ab7a12bd750aae` · `method` · řádky 1129–1148.

```dart
/// Text s PŘESNÝM koncem životnosti („končí 16. 8. v 21:30").
  ///
  /// ⚠️ VŽDY VČETNĚ HODINY. Dokud karta ukazovala jen datum („končí 16. 8."),
  /// svádělo to k počítání po kalendářních dnech — a proti odpočtu v celých
  /// 24h blocích to vycházelo o den jinak. Datum + hodina obě čísla smíří:
  /// „zbývá 1 den a 22 h, končí 16. 8. v 21:30" už si neodporuje.
  ///
  /// [l10n] = texty z ARB (`sensorSessionEndedAt` / `sensorSessionEndsAt`).
  static String endsText(
    SensorLifetime life, {
    required AppLocalizations l10n,
  })
```

**Účel:** Vytvoří lokalizovaný přesný konec v místním čase.

**Vstupy:** SensorLifetime a required l10n.

**Výstup:** sensorSessionEndedAt nebo EndsAt string.

**Postup:** endsAt.toLocal;HH:mm pad 2;den,měsíc,čas podle isOverdue.

**Vedlejší účinky:** Čisté formátování.

**Chyby a meze:** Rok do volání nepředává;ended/ends je state,nikoli endedAt relace.

**Volající a souvislosti:** sensorEndsText a wizard preview.

**Čas, účty a souběh:** Lokální zóna zařízení,nikoli zvláštní pacientská timezone.

<a id="symbol-fa4ac9f64e6b9a21"></a>
## SensorSessionService.decodeList

`SYMBOL-fa4ac9f64e6b9a21` · `method` · řádky 1151–1170.

```dart
@visibleForTesting
  static List<SensorSession> decodeList(String? raw)
```

**Účel:** Bez pádu převede místní JSON list na seřazené modely.

**Vstupy:** Nullable raw.

**Výstup:** List modelů,jinakconst[].

**Postup:** Prázdno/neList[];nonMap skip;Map.from→fromJson;null skip;descending sort.

**Vedlejší účinky:** Jen debugPrint catch,preferences neopravuje.

**Chyby a meze:** Jeden chybný cast může přes outer catch zahodit i předchozí validní řádky.

**Volající a souvislosti:** getAll;visibleForTesting zde není vykonaný test.

**Čas, účty a souběh:** Bez ořezu/owner filtru;ořez až při _save.

<a id="symbol-3b4014f63f19aea6"></a>
## SensorSessionService.decodeList.@sort:1

`SYMBOL-3b4014f63f19aea6` · `callback` · řádky 1163–1163.

```dart
(a, b)
```

Stabilní role: `sensor-session.decode.sort-newest-first`.

**Účel:** Seřadí úspěšně dekódované relace.

**Vstupy:** Modely a,b.

**Výstup:** Descending start compare.

**Postup:** b.startedAt.compareTo(a.startedAt).

**Vedlejší účinky:** Mění list out.

**Chyby a meze:** Chyba patří outer decodeList catch.

**Volající a souvislosti:** out.sort v decodeList.

**Čas, účty a souběh:** Rovné starty bez stabilního id pořadí.

<a id="symbol-b0cb89d7729529b4"></a>
## SensorSessionService.toWire

`SYMBOL-b0cb89d7729529b4` · `method` · řádky 1172–1184.

```dart
/// SensorSession → serverový snake_case tvar. Časy v **UTC** (naivní lokální
  /// ISO by se po přenosu rozjelo o offset).
  @visibleForTesting
  static Map<String, dynamic> toWire(SensorSession s)
```

**Účel:** Převede relaci do snake_case vstupu PUT.

**Vstupy:** SensorSession s.

**Výstup:** Mapa 8 klíčů client_session_id,started_at,expected_duration_days,sensor_type,source,sensor_serial,ended_at,supply_deducted.

**Postup:** Datum toUtc ISO;duration clamp;ostatní přímo.

**Vedlejší účinky:** Bez HTTP a mutace.

**Chyby a meze:** Id/source/typ nevaliduje;časový převod může propagovat chybu.

**Volající a souvislosti:** _pushBezZamku sessions.map(toWire).

**Čas, účty a souběh:** Wire UTC se liší od local JSON;odvozené serverové časy/state se neposílají.

<a id="symbol-7bcbc863999c87b7"></a>
## SensorSessionService.fromWire

`SYMBOL-7bcbc863999c87b7` · `method` · řádky 1186–1211.

```dart
/// Serverový tvar → SensorSession. null = nepoužitelný řádek.
  @visibleForTesting
  static SensorSession? fromWire(Map<String, dynamic> j)
```

**Účel:** Převede serverový řádek bez serverového odpočtu.

**Vstupy:** Snake_case mapa j.

**Výstup:** Session nebo null pro prázdné id/neplatný start.

**Postup:** Trim id;String start tryParse.toLocal;num days.toInt clamp;source exactauto_llu jinakmanual;optional end;booldefaultfalse.

**Vedlejší účinky:** Bez zápisu;state/ends_at/remaining/updated_at ignoruje.

**Chyby a meze:** Vlastní catch nemá;chybný cast/nonfinite.toInt vyhodí a pull pak vrátí 0.

**Volající a souvislosti:** pullIfEmpty.

**Čas, účty a souběh:** Offset převede do local;ISO bez offsetu Dart interpretuje lokálně.

<a id="symbol-483f9d86098c6035"></a>
## SensorSessionService.fromWire.parseTs

`SYMBOL-483f9d86098c6035` · `function` · řádky 1195–1198.

```dart
DateTime? parseTs(Object? v)
```

**Účel:** Převede optional serverový konec do local.

**Vstupy:** Object? v.

**Výstup:** DateTime? nebo null.

**Postup:** NeString/prázdno null;jinak tryParse?.toLocal.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Neplatný čas null,pak může relace působit aktivní.

**Volající a souvislosti:** fromWire pro ended_at.

**Čas, účty a souběh:** Na rozdíl od local parseru má explicitní toLocal.

<a id="symbol-1c61ace10792b684"></a>
## SensorState

`SYMBOL-1c61ace10792b684` · `enum` · řádky 1214–1224.

```dart
enum SensorState
```

**Účel:** Vyjmenuje tři mobilní stavy odhadu.

**Vstupy:** ok,ending,overdue.

**Výstup:** Enum bez varianty ended.

**Postup:** evaluate:>2d ok,(0,2d] ending,<=0 overdue.

**Vedlejší účinky:** Sám nezapíná alarm/barvu.

**Chyby a meze:** Fyzický stav i endedAt jsou samostatné.

**Volající a souvislosti:** Lifetime,getter,barvy,needsAttention.

**Čas, účty a souběh:** Serverový ended se ve fromWire ignoruje;archivní filtr používá endedAt.

<a id="symbol-8a5a014f8c7bab97"></a>
## SensorLifetime

`SYMBOL-8a5a014f8c7bab97` · `class` · řádky 1226–1277.

```dart
class SensorLifetime
```

**Účel:** Nese neměnný snapshot odpočtu.

**Vstupy:** endsAt,remaining,remainingDays,overdueDays,state.

**Výstup:** Model s isOverdue a progress podíly.

**Postup:** Uchová hodnoty,běžně vzniká evaluate.

**Vedlejší účinky:** Bez timeru/I/O.

**Chyby a meze:** Konzistenci polí nekontroluje.

**Volající a souvislosti:** evaluate→UI/texty/superseded.

**Čas, účty a souběh:** Nový čas vyžaduje nové evaluate,rebuild sám pouze použije existující snapshot pokud není přepočten.

<a id="symbol-7c4c11ed8994cadf"></a>
## SensorLifetime.new

`SYMBOL-7c4c11ed8994cadf` · `constructor` · řádky 1229–1235.

```dart
const SensorLifetime({
    required this.endsAt,
    required this.remaining,
    required this.remainingDays,
    required this.overdueDays,
    required this.state,
  })
```

**Účel:** Sestaví výsledek odpočtu.

**Vstupy:** Pět required polí.

**Výstup:** Const SensorLifetime.

**Postup:** Přímé final přiřazení.

**Vedlejší účinky:** Nečte hodiny.

**Chyby a meze:** Bez assert/validace rozporných čísel.

**Volající a souvislosti:** Obě větve evaluate.

**Čas, účty a souběh:** Reference now není samostatné pole,je obsažena v remaining.

<a id="symbol-6d3bb9c9a95b17a6"></a>
## SensorLifetime.isOverdue

`SYMBOL-6d3bb9c9a95b17a6` · `getter` · řádky 1250–1250.

```dart
bool get isOverdue
```

**Účel:** Přečte stavový příznak po životnosti.

**Vstupy:** Uložené state.

**Výstup:** bool state==overdue.

**Postup:** Enum rovnost.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Rozporný snapshot neopravuje.

**Volající a souvislosti:** statusText,endsText,superseded.

**Čas, účty a souběh:** Nečte hodiny ani remaining.

<a id="symbol-b792ee4034b47a8e"></a>
## SensorLifetime.remainingFraction

`SYMBOL-b792ee4034b47a8e` · `method` · řádky 1252–1263.

```dart
/// Podíl ZBÝVAJÍCÍ životnosti 0..1 — **tohle patří do progress ukazatele.**
  ///
  /// 2026-08-26: ukazatel senzoru se dřív PLNIL, jak senzor stárnul, takže
  /// „plno" znamenalo „konec". Ukazatel náplně pera přitom ubývá, jak inzulínu
  /// ubývá — a to je ta správná intuice: **plno = mám hodně, prázdno = došlo.**
  /// Dvě nádrže vedle sebe na jednom dashboardu nesmí číst opačně; uživatel
  /// nemá při pohledu na baňku přemýšlet, která je která.
  ///
  /// [progress] (uplynulá část) zůstává — je to legitimní veličina a počítá
  /// s ní test. Do UI ale patří tenhle.
  double remainingFraction(int durationDays)
```

**Účel:** Vrátí ubývající část pro plnost ukazatele.

**Vstupy:** durationDays a vlastní remaining.

**Výstup:** Double1-progress,běžně 0..1.

**Postup:** Odečte progress od 1.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a meze:** Dědí clamp/obranné větve progress.

**Volající a souvislosti:** Hub,TrackedSensorLifetime,dashboard.

**Čas, účty a souběh:** Před future startem 1,po konci 0;nejde o měření fyzické kapacity.

<a id="symbol-a5599fd542f69148"></a>
## SensorLifetime.progress

`SYMBOL-a5599fd542f69148` · `method` · řádky 1265–1276.

```dart
/// Podíl UPLYNULÉ životnosti 0..1.
  ///
  /// ⚠️ Do progress ukazatele NE — viz [remainingFraction].
  double progress(int durationDays)
```

**Účel:** Spočítá uplynulý podíl očekávané délky.

**Vstupy:** durationDays a signed remaining.

**Výstup:** Double0..1.

**Postup:** Clamp days,total micros;total<=0→1;used=total-remaining;NaN→1;ratio clamp.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Obranné total/NaN větve zůstávají,přesto běžný clamp dává kladný total.

**Volající a souvislosti:** remainingFraction,pro plnost UI jeho doplněk.

**Čas, účty a souběh:** Bez nového now;při overdue 1,při příliš dlouhém remaining 0.

<a id="symbol-273adba8ec9dc02f"></a>
## SensorSession

`SYMBOL-273adba8ec9dc02f` · `class` · řádky 1279–1380.

```dart
class SensorSession
```

**Účel:** Nese identitu relace a příznak odpočtu zásoby.

**Vstupy:** id,start,duration,optional typ/serial/end,source,supplyDeducted.

**Výstup:** Immutable model s kopírováním a local JSON; `toJson` ukládá `startedAt` a `endedAt` jako UTC okamžik (N21), `fromJson` je převádí do místního času.

**Postup:** Final pole;změna tvoří nový model se stejným id.

**Vedlejší účinky:** Sám nezaloží HTTP ani neodečte sklad.

**Chyby a meze:** Přímý konstruktor neověřuje id/délku/čas.

**Volající a souvislosti:** Služba,UI,reminder,převody.

**Čas, účty a souběh:** Active závisí jen na endedAt,nikoli živých datech.

<a id="symbol-abf591d3a44723fc"></a>
## SensorSession.new

`SYMBOL-abf591d3a44723fc` · `constructor` · řádky 1282–1291.

```dart
const SensorSession({
    required this.id,
    required this.startedAt,
    required this.durationDays,
    this.sensorType,
    this.source = 'manual',
    this.sensorSerial,
    this.endedAt,
    this.supplyDeducted = false,
  })
```

**Účel:** Sestaví záznam relace.

**Vstupy:** Required id/start/duration;source manual,supplyDeducted false,ostatnínullable.

**Výstup:** Const SensorSession.

**Postup:** Přímé final přiřazení.

**Vedlejší účinky:** Bez UUID,uložení či sítě;UUID tvoří _start.

**Chyby a meze:** Povolí prázdné id/libovolnou délku/konec před startem.

**Volající a souvislosti:** _start,copyWith,fromJson,fromWire.

**Čas, účty a souběh:** Žádná normalizace data/typu;hodnoty dodává caller.

<a id="symbol-8c37540d127c2899"></a>
## SensorSession.isActive

`SYMBOL-8c37540d127c2899` · `getter` · řádky 1318–1318.

```dart
bool get isActive
```

**Účel:** Rozliší neukončenou relaci.

**Vstupy:** Nullable endedAt.

**Výstup:** bool endedAt==null.

**Postup:** Jedno porovnání.

**Vedlejší účinky:** Nic neukončí.

**Chyby a meze:** I po odhadu konce true;neplatný parsed konec může být null.

**Volající a souvislosti:** Reminder rescheduleAll a seznamové kontroly.

**Čas, účty a souběh:** Bez now/freshness;active není živý CGM.

<a id="symbol-08ba74560a074c6e"></a>
## SensorSession.copyWith

`SYMBOL-08ba74560a074c6e` · `method` · řádky 1320–1338.

```dart
SensorSession copyWith({
    DateTime? startedAt,
    int? durationDays,
    String? sensorType,
    String? source,
    String? sensorSerial,
    DateTime? endedAt,
    bool? supplyDeducted,
  })
```

**Účel:** Sestaví kopii stejné identity.

**Vstupy:** Nullable náhrady start/duration/type/source/serial/end/supplyDeducted.

**Výstup:** Nová relace se stejným id.

**Postup:** Parametr??původní pole;false se zachová.

**Vedlejší účinky:** Původní model ani úložiště nemění.

**Chyby a meze:** Null znamená ponechat,nelze vymazat type/serial/end;nevaliduje délku/source.

**Volající a souvislosti:** _start ukončení a updateSession.

**Čas, účty a souběh:** Bez clocku/generation;kopie neřeší souběžný zápis seznamu.

<a id="symbol-2c310eafe1f86e1b"></a>
## SensorSession.toJson

`SYMBOL-2c310eafe1f86e1b` · `method` · řádky 1345–1354 (HEAD).

```dart
Map<String, dynamic> toJson()
```

**Účel:** Převede relaci do místního camelCase tvaru.

**Vstupy:** Pole modelu.

**Výstup:** Map id,startedAt,durationDays,sensorType,source,sensorSerial,endedAt,supplyDeducted.

**Postup:** startedAt a endedAt přes toUtc().toIso8601String() (se „Z“, N21);ostatní přímo.

**Vedlejší účinky:** Bez zápisu;save obstará JSON a prefs.

**Chyby a meze:** Nevaliduje ani neclampuje.

**Volající a souvislosti:** Map callback _save.

**Čas, účty a souběh:** Ukládá okamžik nezávislý na pásmu telefonu; tvar před N21 byl místní čas bez posunu, který se po změně pásma „zamrazil“.

<a id="symbol-9216ddc81ec848af"></a>
## SensorSession.fromJson

`SYMBOL-9216ddc81ec848af` · `method` · řádky 1356–1379 (HEAD).

```dart
static SensorSession? fromJson(Map<String, dynamic> j)
```

**Účel:** Převede místní JSON mapu na model.

**Vstupy:** CamelCase mapa.

**Výstup:** Session nebo null při prázdném id/neplatném startu.

**Postup:** Trim id;start tryParse a toLocal (N21);num days.toInt clamp;source exactauto_llu jinakmanual;end parser;boolfalse.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Cast a toInt nemají vlastní catch;decodeList pak může zrušit celý list.

**Volající a souvislosti:** decodeList pro Map položky.

**Čas, účty a souběh:** Okamžik se „Z“ převede do místního času; tvar bez posunu (před N21) Dart čte jako místní čas a toLocal ho nemění. endedAt před startem neodmítá.

<a id="symbol-4473f52cbdf900be"></a>
## SensorSession.fromJson.parseTs

`SYMBOL-4473f52cbdf900be` · `function` · řádky 1362–1365 (HEAD).

```dart
DateTime? parseTs(Object? v)
```

**Účel:** Převede optional místní konec.

**Vstupy:** Object? z endedAt.

**Výstup:** DateTime? nebo null.

**Postup:** NeString/prázdno null,jinak tryParse a toLocal (N21).

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Neplatný string null.

**Volající a souvislosti:** Pouze fromJson.

**Čas, účty a souběh:** Hodnota se „Z“ je okamžik; starší naivní ISO se dál interpretuje lokálně.

<a id="symbol-3526b5c6ab3d925d"></a>
## DetectedSensor

`SYMBOL-3526b5c6ab3d925d` · `class` · řádky 1382–1398.

```dart
class DetectedSensor
```

**Účel:** Nese návrh aktivace pro rozhodnutí UI.

**Vstupy:** activatedAt,optional serial,alreadyTracked,suggestedDurationDays.

**Výstup:** Immutable návrh bez session id.

**Postup:** Jen final pole;add/replace řeší hub.

**Vedlejší účinky:** Nic nezaloží,neodečte,neplánuje.

**Chyby a meze:** Nevynucuje čerstvost/délku/soulad dedupu.

**Volající a souvislosti:** fetchDetected a lokální LLU fallback;potvrzení _acceptDetected.

**Čas, účty a souběh:** Snapshot není důkaz současného fyzického nasazení.

<a id="symbol-c3d1f33d4ef2bb61"></a>
## DetectedSensor.new

`SYMBOL-c3d1f33d4ef2bb61` · `constructor` · řádky 1385–1390.

```dart
const DetectedSensor({
    required this.activatedAt,
    this.sensorSerial,
    this.alreadyTracked = false,
    this.suggestedDurationDays = SensorSessionService.fallbackDurationDays,
  })
```

**Účel:** Sestaví návrh s výchozími metadaty.

**Vstupy:** Required activatedAt;serial nullable,alreadyTracked false,suggested days 14.

**Výstup:** Const DetectedSensor.

**Postup:** Přímé přiřazení 4 hodnot.

**Vedlejší účinky:** Bez UUID/preferences/HTTP.

**Chyby a meze:** Délku ani datum nevaliduje;clamp až při případném _start.

**Volající a souvislosti:** Server fetchDetected a lokální fallback obvykle 15d.

**Čas, účty a souběh:** 14 je aplikační fallback,nikoli zjištěná hardware životnost.

## Zachované existující kontexty

Tyto karty nejsou nové významy a jejich evidence se nemění.

| ID | Definice | Původní karta |
|---|---|---|
| `SYMBOL-77aec6ef85aa58a1` | `AccountScope.currentGeneration` | [Kontext](ucet-scope.md) |
| `SYMBOL-4b866e8ee37e122a` | `AccountScope.isCurrent` | [Kontext](ucet-scope.md) |
| `SYMBOL-03c3f599ea02f684` | `AccountScope.getStoredAccountUserId` | [Kontext](ucet-scope.md) |
| `SYMBOL-a05be9545cc4ea04` | `family_of` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-d5f921d8a7fc7989` | `default_duration_days` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-8b2fda03c16fe3f7` | `clamp_duration_days` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-bcf47ad4cde2eb7f` | `evaluate` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-db96a64aa918a8be` | `notification_times` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-cd49a2e85fcf68b2` | `_to_response` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-be4bf80a3e44857c` | `list_sensor_sessions` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-01d0c3af77592702` | `detected_sensor` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-24cd088eeb43300b` | `upsert_sensor_sessions` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-34a8c00e7ca8e889` | `delete_sensor_session` | [Kontext](../backend/senzorove-relace-zivotnost.md) |
| `SYMBOL-b0cfe3a0dfcd0c6d` | `SensorReminderService.notifIdFor` | [Kontext](pripominky-zivotni-cyklus.md) |
| `SYMBOL-8101adc8fb96094b` | `SensorReminderService.rescheduleAll` | [Kontext](pripominky-zivotni-cyklus.md) |
| `SYMBOL-c2a9c70cbb0a2e6e` | `SensorReminderService.cancelAll` | [Kontext](pripominky-zivotni-cyklus.md) |
| `SYMBOL-289c4cbba4daccf3` | `_SensorLifetimeBodyState._load` | [Kontext](pruvodce-zivotnosti-senzoru.md) |
| `SYMBOL-110d974ff5731c34` | `_SensorLifetimeBodyState._save` | [Kontext](pruvodce-zivotnosti-senzoru.md) |
