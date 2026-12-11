# Tok zásob: služby, výzva a přehledy

Celých šest zdrojových souborů má 90 původních definic s individuálním meaning8 a 22 vlastními rolemi callbacků. Přesné původní signatury, samostatné deklarace, řádky, UTF-16 offsety a SHA jsou v evidenci. Neproběhlo spuštění aplikace, prefs, DB, HTTP, NFC, pluginu nebo oznámení.

[Technické souvislosti](../../technika/zasoby-tok.md) · [Hlavní editor zásob](zasoby-stranka.md)

## Zachované konkrétní závislosti

| ID | Definice | Dosavadní karta |
|---|---|---|
| SYMBOL-1cb2021c081ec3c1 | `UserSettingsService.getLanguage` | [Zachovaný význam](mistni-nastaveni.md#symbol-1cb2021c081ec3c1) |
| SYMBOL-cd64037dd2b3b21c | `NotificationCenter.tapTargetFor` | [Zachovaný význam](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) |
| SYMBOL-709df2a90a03e574 | `_normalize_idempotency_key` | [Zachovaný význam](../backend/zasoby.md#symbol-709df2a90a03e574) |
| SYMBOL-9ba7b8bdc9e387e9 | `_apply_supply_operation` | [Zachovaný význam](../backend/zasoby.md#symbol-9ba7b8bdc9e387e9) |
| SYMBOL-90969d5b08c69fa2 | `SupplyCreate` | [Zachovaný význam](../backend/zasoby.md#symbol-90969d5b08c69fa2) |
| SYMBOL-5b8e23ba743693fc | `SupplyUpdate` | [Zachovaný význam](../backend/zasoby.md#symbol-5b8e23ba743693fc) |
| SYMBOL-8b5f5cbe34a3df07 | `SupplyRestock` | [Zachovaný význam](../backend/zasoby.md#symbol-8b5f5cbe34a3df07) |
| SYMBOL-58638b7c76d6de95 | `_to_response` | [Zachovaný význam](../backend/zasoby.md#symbol-58638b7c76d6de95) |
| SYMBOL-d4da30eeeccf9cf2 | `_get_owned` | [Zachovaný význam](../backend/zasoby.md#symbol-d4da30eeeccf9cf2) |
| SYMBOL-5b3106d0dbf1502b | `list_supplies` | [Zachovaný význam](../backend/zasoby.md#symbol-5b3106d0dbf1502b) |
| SYMBOL-1f7cb1bbf21c2b75 | `create_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-1f7cb1bbf21c2b75) |
| SYMBOL-a1f1f47edd95f044 | `update_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-a1f1f47edd95f044) |
| SYMBOL-7b251535dd100c2b | `delete_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-7b251535dd100c2b) |
| SYMBOL-4162c29416621595 | `consume_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-4162c29416621595) |
| SYMBOL-03b66532f4435664 | `restock_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-03b66532f4435664) |
| SYMBOL-1594dd27bb38f85d | `NotificationCenter.newId` | [Zachovaný význam](historie-a-klepnuti.md#symbol-1594dd27bb38f85d) |
| SYMBOL-be42252fa236fe43 | `NotificationCenter.bigText` | [Zachovaný význam](historie-a-klepnuti.md#symbol-be42252fa236fe43) |
| SYMBOL-9c8e2ec486ba3d1a | `NotificationCenter.payloadFor` | [Zachovaný význam](historie-a-klepnuti.md#symbol-9c8e2ec486ba3d1a) |
| SYMBOL-46fdd28872f11bc3 | `NotificationCenter.record` | [Zachovaný význam](historie-a-klepnuti.md#symbol-46fdd28872f11bc3) |
| SYMBOL-0de668cfd1d56981 | `NotificationCenter.consumePendingTap` | [Zachovaný význam](historie-a-klepnuti.md#symbol-0de668cfd1d56981) |
| SYMBOL-cc1e3c4081bf3361 | `_SuppliesPageState._load` | [Zachovaný význam](zasoby-stranka.md#symbol-cc1e3c4081bf3361) |
| SYMBOL-e5f563dcdef6b8b2 | `_SuppliesPageState._consume` | [Zachovaný význam](zasoby-stranka.md#symbol-e5f563dcdef6b8b2) |
| SYMBOL-1d992fbf1b864aba | `_SuppliesPageState._restockOdeslat` | [Zachovaný význam](zasoby-stranka.md#symbol-1d992fbf1b864aba) |
| SYMBOL-3f952ed700df7896 | `_SuppliesPageState._delete` | [Zachovaný význam](zasoby-stranka.md#symbol-3f952ed700df7896) |
| SYMBOL-148b640f8699eaa6 | `_SuppliesPageState._openForm` | [Zachovaný význam](zasoby-stranka.md#symbol-148b640f8699eaa6) |

<a id="symbol-01c1135ec70e54df"></a>

## SupplyMonitorService

`SYMBOL-01c1135ec70e54df` · class · `mobile/lib/core/services/supply_monitor_service.dart` řádky 13–212

```dart
class SupplyMonitorService
```

**Účel:** Vyhodnocuje nízké zásoby z místního zrcadla.

**Vstupy:** Statické prefs klíče, computed is_low, optional notifikační plugin a uložený jazyk.

**Výstup:** Zápis zrcadla, pokus o oznámení s historií a edge flagy.

**Postup:** saveMirror překládá seznam; checkAndNotify vyhodnotí flags a pořadí show→record→setBool; clearFlag a channel helper doplňují tok.

**Vedlejší účinky:** Prefs a případné OS volání přes plugin; žádný čerstvý HTTP fetch ani Drift tabulka.

**Chyby a meze:** Flagy i mirror mají globální klíče bez vlastní identity účtu, TTL nebo atomického cross-isolate guardu. Příznak není skutečné doručení.

**Volající a návaznosti:** SuppliesPage, dashboard, statistická karta a výměna náplně zapisují mirror; BackgroundCgmService kontroluje při startu a v cyklu před CGM early returny.

**Čas a souběh:** Služba sama nezaloží timer ani naplánovaný budík; čerstvost závisí na volání ostatních modulů.

<a id="symbol-5f4d13178a8bacdc"></a>

## SupplyMonitorService._

`SYMBOL-5f4d13178a8bacdc` · constructor · `mobile/lib/core/services/supply_monitor_service.dart` řádky 27–27

```dart
SupplyMonitorService._()
```

**Účel:** Zabrání běžnému vytváření instancí monitoru.

**Vstupy:** Privátní pojmenovaný konstruktor bez parametrů.

**Výstup:** SupplyMonitorService instance pouze uvnitř knihovny, pokud by ji někdo vytvořil.

**Postup:** Prázdný konstruktor; všechny použité operace jsou statické.

**Vedlejší účinky:** Nezakládá kanál, plugin ani prefs.

**Chyby a meze:** Není DI singleton init ani potvrzení notifikačního oprávnění.

**Volající a návaznosti:** V aktuálním aplikačním zdroji žádný caller konstruktoru; ostatní volají statické metody.

**Čas a souběh:** Nevytváří vlastní lifecycle nebo background isolate.

<a id="symbol-f05345a9f65348be"></a>

## SupplyMonitorService.saveMirror

`SYMBOL-f05345a9f65348be` · method · `mobile/lib/core/services/supply_monitor_service.dart` řádky 48–90

```dart
/// Zrcadli computed stav zásob do SharedPreferences. Volá HLAVNÍ isolate
  /// (obrazovka Zásob + dashboard) po úspěšném fetchi ze serveru. `supplies`
  /// = surové odpovědi z /api/v1/supplies (obsahují is_low, days_left, kind,
  /// quantity, label, id).
  static Future<void> saveMirror(List<Map<String, dynamic>> supplies)
```

**Účel:** Uloží serverem spočítaný low stav pro pozdější monitor.

**Vstupy:** List raw map s id/kind/label/is_low/quantity/days_left.

**Výstup:** Future\<void>; JSON entry list a best-effort jazyk v prefs.

**Postup:** Reload prefs; přeskočí null ID; sensor count=round quantity default 0, ostatní count=floor days_left nebo 0; zapíše id/kind/label/is_low/count. Pak samostatně zkusí getLanguage a jeho zápis.

**Vedlejší účinky:** Zápis kMirrorKey a případně kLangKey; žádné oznámení nebo změna edge flagu.

**Chyby a meze:** Raw typy a round/floor mohou hodit před mirror zápisem. Bool výsledky prefs setterů se neověřují. Jazyková chyba zachová případný starší klíč; cs je až fallback čtenáře pro chybějící/nepodporovaný jazyk.

**Volající a návaznosti:** SuppliesPage._load, SuppliesStatsCard._load, dashboard _SupplyStatusCardState._load a pen-refill po opětovném list.

**Čas a souběh:** Celý mirror se nahradí bez freshness timestampu, účtu a CAS. Současné starší GET výsledky mohou přepsat novější zrcadlo.

<a id="symbol-d838d5a1e92f0fd4"></a>

## SupplyMonitorService.checkAndNotify

`SYMBOL-d838d5a1e92f0fd4` · method · `mobile/lib/core/services/supply_monitor_service.dart` řádky 92–184

```dart
/// Vyhodnoť zrcadlo a fírni low-stock notifikace edge-triggerem. Volatelné
  /// z OBOU isolatů (background předá svůj [plugin]). Bez zrcadla = no-op.
  ///
  /// - `is_low` && flag NEnastaven → fírni + nastav flag.
  /// - !`is_low` && flag nastaven → vyresetuj flag (ať příště zase cinkne).
  static Future<void> checkAndNotify({
    FlutterLocalNotificationsPlugin? plugin,
  })
```

**Účel:** Požádá o low-stock oznámení pro řádky bez nastaveného flagu.

**Vstupy:** Optional plugin; mirror JSON a kLangKey/flag prefs.

**Výstup:** Future\<void>; pro eligible řádky pokus show, history record a setBool; ne-low řádkům reset flagu.

**Postup:** Plugin se vybere před try. Reload; null/empty/neparsovatelný/ne-List mirror→return. Vytvoří kanál best-effort, jazyk jen cs/en/sk jinak cs. Non-Map/null ID přeskočí; low s false flagem zvolí trim label/fallback, count, histId a payload kind=supply_low,supply_id; await show(5200+id%100), record, setBool. Ne-low s true flagem remove.

**Vedlejší účinky:** Notifikační platform call, místní historie a prefs flagy; nic nesynchronizuje ze serveru.

**Chyby a meze:** Jedna chyba v outer try ukončí zbytek průchodu a loguje. Record má vlastní catch/3s timeout, takže flag může být nastaven i bez trvalé historie. Bool setterů se ignoruje, oprávnění/doručení neověřuje. ID modulo 100 může sdílet OS ID pro různé zásoby.

**Volající a návaznosti:** BackgroundCgmService start a _bgSyncCGM před větvemi závislými na CGM.

**Čas a souběh:** Bez TTL, generation/account guardu či atomické rezervace flagu mezi isolaty. Empty mirror nevyčistí staré flags. Payload nemá v aktuálním tapTargetFor cíl zásob; při dostupné historii se otevře plný text, nikoli automaticky /supplies.

<a id="symbol-a217d5b156ce4d3f"></a>

## SupplyMonitorService.clearFlag

`SYMBOL-a217d5b156ce4d3f` · method · `mobile/lib/core/services/supply_monitor_service.dart` řádky 186–190

```dart
/// Vyčisti edge-trigger flag pro smazanou zásobu (volá obrazovka po delete).
  static Future<void> clearFlag(int id)
```

**Účel:** Odstraní lokální příznak upozornění smazané zásoby.

**Vstupy:** int id.

**Výstup:** Future\<void>.

**Postup:** Get prefs a remove(prefix+id), bez reload a bez dalšího testu.

**Vedlejší účinky:** Jediný prefs remove.

**Chyby a meze:** Výsledek bool se nekontroluje a chyby se zde nechytají. Nezruší už zobrazenou OS notifikaci ani nevymaže její historii/mirror entry.

**Volající a návaznosti:** SuppliesPage._delete po dokončeném DELETE a před novým _load.

**Čas a souběh:** Žádná izolace účtu nebo koordinace s právě běžícím checkAndNotify.

<a id="symbol-6ade2cc505b7c99f"></a>

## SupplyMonitorService._ensureChannel

`SYMBOL-6ade2cc505b7c99f` · method · `mobile/lib/core/services/supply_monitor_service.dart` řádky 192–211

```dart
/// Idempotentní založení kanálu (defensivní; hlavní registrace je v
  /// [BackgroundCgmService.initialize]).
  static Future<void> _ensureChannel(
    FlutterLocalNotificationsPlugin plugin,
  )
```

**Účel:** Best-effort zajistí Android kanál zásob.

**Vstupy:** FlutterLocalNotificationsPlugin plugin.

**Výstup:** Future\<void>, i když platforma kanál nepodporuje nebo vytvoření selže.

**Postup:** Resolve Android implementation; nullable createNotificationChannel s channelId/name/desc a high importance; catch ignoruje.

**Vedlejší účinky:** Žádost o vytvoření Android kanálu, ne okamžité zobrazení.

**Chyby a meze:** Null Android implementace nebo chyba se potlačí. Nežádá oprávnění a nepotvrzuje aktivní systémové nastavení kanálu.

**Volající a návaznosti:** checkAndNotify po neprázdném použitelném mirror listu.

**Čas a souběh:** Nevytváří scheduler. Opětovné volání kanálu nemění edge flagy ani historii.

<a id="symbol-62a0be5c51c59349"></a>

## SuppliesApiClient

`SYMBOL-62a0be5c51c59349` · class · `mobile/lib/data/remote/supplies_api_client.dart` řádky 6–77

```dart
class SuppliesApiClient
```

**Účel:** Provádí konkrétní REST operace zásob.

**Vstupy:** Povinné Dio a raw mapové requesty/odpovědi.

**Výstup:** Seznam map, jednotlivá mapa nebo void při DELETE.

**Postup:** Základ /api/v1/supplies; list/create/update/delete a dvě skladové operace s optional Idempotency-Key.

**Vedlejší účinky:** Používá předané Dio, neukládá DB/prefs a sám neobnovuje žádné UI.

**Chyby a meze:** Nemá vlastní retry, auth gate, schéma computed polí nebo HTTP catch. Úspěšná serverová změna se může oddělit od následné parse chyby.

**Volající a návaznosti:** SuppliesRepository; injection vytvoří singleton se sdíleným ApiClient.dio.

**Čas a souběh:** Bez cache, časového okna a vlastní kontroly generace účtu.

<a id="symbol-dc155461634ac91c"></a>

## SuppliesApiClient.new

`SYMBOL-dc155461634ac91c` · constructor · `mobile/lib/data/remote/supplies_api_client.dart` řádky 7–7

```dart
SuppliesApiClient({required this.dio})
```

**Účel:** Naváže zásobové endpointy na předané Dio.

**Vstupy:** Required this.dio.

**Výstup:** SuppliesApiClient s final Dio referencí.

**Postup:** Pouhé přiřazení bez registrace interceptorů.

**Vedlejší účinky:** Nevykoná žádný endpoint.

**Chyby a meze:** Konstrukce nepotvrzuje dosažitelnost serveru ani platnost autorizace.

**Volající a návaznosti:** injection.dart s apiClient.dio.

**Čas a souběh:** Synchronní; autorizační změny patří sdílenému klientovi mimo tuto třídu.

<a id="symbol-53f25d8c1ea538aa"></a>

## SuppliesApiClient.list

`SYMBOL-53f25d8c1ea538aa` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 13–22

```dart
/// GET /api/v1/supplies → seznam zásob + computed status (is_low, days_left…).
  Future<List<Map<String, dynamic>>> list()
```

**Účel:** Načte a převede seznam zásob.

**Vstupy:** Bez query parametrů; základní endpoint.

**Výstup:** Future<List<Map<String,dynamic>>>; při ne-List response const [].

**Postup:** Await dio.get\<dynamic>; non-List→[]; whereType\<Map> odstraní jiné položky; každou mapu zkopíruje do String,dynamic a toList zachová pořadí.

**Vedlejší účinky:** GET /api/v1/supplies, bez zápisu zrcadla.

**Chyby a meze:** List tvaru neodpovídajícího smlouvě může vypadat prázdný. Map s nevhodnými klíči může při převodu hodit a zrušit celý výsledek; metoda chybu nechytá.

**Volající a návaznosti:** SuppliesRepository.list.

**Čas a souběh:** Nemá limit nebo sort v klientovi; pořadí přebírá response a každý request je nezávislý.

<a id="symbol-51e3be7628661160"></a>

## SuppliesApiClient.list.@map:1

`SYMBOL-51e3be7628661160` · callback · `mobile/lib/data/remote/supplies_api_client.dart` řádky 20–20

```dart
(e)
```

Stabilní role: `suppliesFlow.api.list.copyMap`.

**Účel:** Zkopíruje jednu ponechanou response mapu.

**Vstupy:** Map e po whereType\<Map>.

**Výstup:** Map<String,dynamic>.from(e).

**Postup:** Převede klíče/hodnoty do deklarované mapové reprezentace bez validace konkrétních fields.

**Vedlejší účinky:** Nová mapa v paměti, žádné další HTTP.

**Chyby a meze:** Ne-String klíč může hodit; fields typu id/kind/days_left tento callback neověřuje.

**Volající a návaznosti:** SuppliesApiClient.list.map.

**Čas a souběh:** Zachovává pořadí kolekce a neprovádí deduplikaci ID.

<a id="symbol-9698326cca58a938"></a>

## SuppliesApiClient.create

`SYMBOL-9698326cca58a938` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 24–28

```dart
/// POST /api/v1/supplies → vytvoř zásobu, vrací vytvořenou (s computed status).
  Future<Map<String, dynamic>> create(Map<String, dynamic> fields)
```

**Účel:** Vytvoří serverový řádek zásoby z fields.

**Vstupy:** Map<String,dynamic> fields beze změny.

**Výstup:** Future mapy response.

**Postup:** POST<Map<String,dynamic>> na základní cestu; nenull assertion data a Map.from.

**Vedlejší účinky:** HTTP create, bez idempotency hlavičky.

**Chyby a meze:** Dio/typ/null chyba se propaguje. Parse selhání neprokazuje, že server řádek nevytvořil.

**Volající a návaznosti:** SuppliesRepository.create.

**Čas a souběh:** Žádný request identity token nebo automatický retry; další create může založit další řádek.

<a id="symbol-0b100b93fc135852"></a>

## SuppliesApiClient.update

`SYMBOL-0b100b93fc135852` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 30–35

```dart
/// PATCH /api/v1/supplies/{id} → partial update, vrací upravenou.
  Future<Map<String, dynamic>> update(int id, Map<String, dynamic> fields)
```

**Účel:** Provede partial update zásoby.

**Vstupy:** int id a mapa fields, včetně explicitních null.

**Výstup:** Future mapy response.

**Postup:** PATCH<Map<String,dynamic>> na /api/v1/supplies/\<id>; Map.from(data!).

**Vedlejší účinky:** HTTP úprava konkrétního řádku; computed status se bere z odpovědi.

**Chyby a meze:** Nevynechává null ani nevaliduje field meze; možné backend NOT NULL odmítnutí nebo parse chyba se neskrývá.

**Volající a návaznosti:** SuppliesRepository.update.

**Čas a souběh:** Bez verze, zámku v klientovi nebo vlastního pořadí souběžných editací.

<a id="symbol-ef35b4391881787e"></a>

## SuppliesApiClient.delete

`SYMBOL-ef35b4391881787e` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 37–40

```dart
/// DELETE /api/v1/supplies/{id}
  Future<void> delete(int id)
```

**Účel:** Smaže zásobu přes endpoint ID.

**Vstupy:** int id.

**Výstup:** Future\<void>.

**Postup:** Await dio.delete\<dynamic>(/api/v1/supplies/\<id>); response tělo ignoruje.

**Vedlejší účinky:** DELETE; žádný OS cancel, flag cleanup nebo nové načtení.

**Chyby a meze:** HTTP chyba se propaguje. Void znamená dokončení volání Dio, nikoli stav pozdějšího mirroru.

**Volající a návaznosti:** SuppliesRepository.delete.

**Čas a souběh:** Bez retry klíče nebo lokálního tombstonu.

<a id="symbol-d9b80be0d0bf4ba3"></a>

## SuppliesApiClient.consume

`SYMBOL-d9b80be0d0bf4ba3` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 42–55

```dart
/// POST /api/v1/supplies/{id}/consume → −1 (výměna senzoru / výměna náplně).
  ///
  /// ⭐ PA-P5 / V4-9 (server HR07, V4-G, migrace 0092): [idempotencyKey] ⇒
  /// hlavička `Idempotency-Key`. Opakování se STEJNÝM klíčem (ztracená
  /// odpověď ⇒ „Zkusit znovu") server neodečte podruhé, vrátí aktuální stav
  /// (`idempotent_replay: true`). Stejný klíč s jinou operací ⇒ 409.
  /// Bez klíče přesně jako dřív; starý server hlavičku ignoruje.
  Future<Map<String, dynamic>> consume(int id, {String? idempotencyKey})
```

**Účel:** Odešle odečet jednoho kusu se zadanou identitou retry.

**Vstupy:** int id a optional idempotencyKey.

**Výstup:** Future<Map<String,dynamic>> s libovolnými vrácenými poli včetně možného replay markeru.

**Postup:** POST\<dynamic> na /\<id>/consume bez vlastního request body; _options nastaví hlavičku, response.data as Map pak Map.from.

**Vedlejší účinky:** Serverová skladová změna nebo serverový replay.

**Chyby a meze:** Neskrývá 409 ani jiné Dio chyby. Špatný response Map může selhat po commitu; klient sám replay marker nevyhodnotí.

**Volající a návaznosti:** SuppliesRepository.consume.

**Čas a souběh:** Garance stejného klíče patří současnému serverovému receipt kontraktu; samotné odeslání hlavičky není důkaz jeho podpory v libovolném nasazeném serveru.

<a id="symbol-2172700bc8ac0f1a"></a>

## SuppliesApiClient.restock

`SYMBOL-2172700bc8ac0f1a` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 57–70

```dart
/// POST /api/v1/supplies/{id}/restock → +amount (Doplnil jsem zásoby).
  /// [idempotencyKey] jako u [consume]; stejný klíč s jiným `amount` ⇒ 409.
  Future<Map<String, dynamic>> restock(
    int id, {
    double amount = 1,
    String? idempotencyKey,
  })
```

**Účel:** Odešle navýšení množství existující zásoby.

**Vstupy:** int id; amount default 1; optional idempotencyKey.

**Výstup:** Future mapy response.

**Postup:** POST\<dynamic> na /\<id>/restock s body amount a _options; response as Map a kopie.

**Vedlejší účinky:** Navýšení skladu nebo replay, bez místního přičítání.

**Chyby a meze:** Nevaliduje amount ani neobsluhuje 409. Stejný serverový klíč s odlišným amount není nový bezpečný retry.

**Volající a návaznosti:** SuppliesRepository.restock.

**Čas a souběh:** Klient neukládá první amount/key, jejich stabilitu zajišťuje konkrétní caller.

<a id="symbol-34daacd38bfe3a09"></a>

## SuppliesApiClient._options

`SYMBOL-34daacd38bfe3a09` · method · `mobile/lib/data/remote/supplies_api_client.dart` řádky 72–76

```dart
static Options? _options(String? idempotencyKey)
```

**Účel:** Podmíní idempotency hlavičku nenull klíčem.

**Vstupy:** String? idempotencyKey.

**Výstup:** null při null, jinak Options s jediným Idempotency-Key.

**Postup:** Přímá null větev; nenull řetězec se netrimuje ani nekrátí.

**Vedlejší účinky:** Vytvoření request options, samotné žádné I/O.

**Chyby a meze:** Prázdný nebo dlouhý nenull klíč přesto odešle; aktuální server jej může normalizovat na žádný klíč.

**Volající a návaznosti:** Klientské consume a restock.

**Čas a souběh:** Bez paměti dříve použitých klíčů nebo přiřazení klíče účtu.

<a id="symbol-52e38aaff6831c4a"></a>

## novyKlicZasob

`SYMBOL-52e38aaff6831c4a` · function · `mobile/lib/data/repositories/supplies_repository.dart` řádky 6–10

```dart
/// PA-P5 / V4-9: nový klíč idempotence JEDNÉ operace se zásobou
/// (`<druh>:<uuid v4>`, ≤ 100 znaků = strop serveru). Vzniká jednou pro
/// ťuknutí / výměnu; „Zkusit znovu" posílá TENTÝŽ klíč ⇒ server při
/// ztracené odpovědi neodečte ani nepřičte podruhé.
String novyKlicZasob(String druh)
```

**Účel:** Vytvoří klíč jedné skladové operace.

**Vstupy:** String druh, u současných callerů consume, restock nebo pen-refill.

**Výstup:** Nový String supply-\<druh>:\<UUID v4>.

**Postup:** Připojí předponu a nezávislé Uuid.v4; neukládá klíč do žádného registru.

**Vedlejší účinky:** Generuje novou náhodnou identitu, neprovádí HTTP.

**Chyby a meze:** Sám nekontroluje délku či povolený druh. Komentář o limitu 100 platí pro zdejší krátké druhy; libovolný dlouhý argument nekrátí. Klíč není potvrzení odečtu.

**Volající a návaznosti:** SuppliesPage consume/restock a InsulinPensPage _deductInsulinSupply. Senzorový odečet má jiný deterministický klíč podle session ID.

**Čas a souběh:** Každé nové volání vytváří novou operaci; stabilitu retry musí zajistit caller uložením a opětovným předáním výsledku.

<a id="symbol-11733c8521b04768"></a>

## SuppliesRepository

`SYMBOL-11733c8521b04768` · class · `mobile/lib/data/repositories/supplies_repository.dart` řádky 12–38

```dart
class SuppliesRepository
```

**Účel:** Poskytuje zásobový kontrakt nad jedním API klientem.

**Vstupy:** Povinný SuppliesApiClient apiClient z DI.

**Výstup:** Future seznamu, vytvořeného/upraveného řádku nebo void při delete.

**Postup:** Šest metod přímo deleguje do API; consume/restock navíc přenášejí nullable klíč a restock množství.

**Vedlejší účinky:** Síťové efekty vznikají v konkrétních klientských metodách; repository nemá cache, DB ani mirror.

**Chyby a meze:** Nevaliduje serverové mapy, neopakuje požadavky a chyby nezachytává. Samo nedoplňuje idempotency klíč.

**Volající a návaznosti:** DI injection a SuppliesPage, SuppliesStatsCard, SuppliesStep, stock prompt, dashboard, výměna náplně a potvrzený senzorový odečet.

**Čas a souběh:** Nemá stream, pořadovou frontu, účetní generaci ani vlastní životnost přihlášení.

<a id="symbol-f4b5da085d2e5247"></a>

## SuppliesRepository.new

`SYMBOL-f4b5da085d2e5247` · constructor · `mobile/lib/data/repositories/supplies_repository.dart` řádky 13–13

```dart
SuppliesRepository({required this.apiClient})
```

**Účel:** Převezme konkrétní API klient pro zásoby.

**Vstupy:** Required this.apiClient.

**Výstup:** SuppliesRepository se zachovanou referencí klienta.

**Postup:** Přímé přiřazení final pole bez další inicializace.

**Vedlejší účinky:** Nevytváří spojení nebo lokální kopii skladu.

**Chyby a meze:** Required nevynucuje ověřené přihlášení ani úspěšný budoucí HTTP požadavek.

**Volající a návaznosti:** injection.dart vytvoří singleton nad SuppliesApiClient sdílejícím ApiClient.dio.

**Čas a souběh:** Synchronní konstrukce; stav účtu řeší sdílená síťová infrastruktura mimo repository.

<a id="symbol-cbb2650cd81b831e"></a>

## SuppliesRepository.list

`SYMBOL-cbb2650cd81b831e` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 17–17

```dart
Future<List<Map<String, dynamic>>> list()
```

**Účel:** Předá čtení všech serverových zásob klientovi.

**Vstupy:** Bez argumentů; uložený apiClient.

**Výstup:** Stejná Future<List<Map<String,dynamic>>> jako apiClient.list().

**Postup:** Přímé delegování bez filtrů nebo přetřídění.

**Vedlejší účinky:** GET v klientovi; repository nezapisuje zrcadlo.

**Chyby a meze:** Chyby se přenesou callerovi. Ne-listový response klient naopak převede na prázdný seznam.

**Volající a návaznosti:** Page, statistická karta, dashboard, krok průvodce a výběr zásoby k odečtu u pera/senzoru.

**Čas a souběh:** Každé volání je nové čtení; bez TTL, cache nebo koordinace souběžných callerů.

<a id="symbol-8fede28d4d944312"></a>

## SuppliesRepository.create

`SYMBOL-8fede28d4d944312` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 19–20

```dart
Future<Map<String, dynamic>> create(Map<String, dynamic> fields)
```

**Účel:** Předá návrh nové zásoby serveru.

**Vstupy:** Map<String,dynamic> fields.

**Výstup:** Future mapy vytvořené zásoby s computed poli.

**Postup:** Volá apiClient.create(fields) beze změny mapy.

**Vedlejší účinky:** POST v klientovi; žádné automatické přičtení ke stávajícímu řádku.

**Chyby a meze:** Nemá idempotency argument, validaci ani catch; parse odpovědi může selhat po serverové změně.

**Volající a návaznosti:** SuppliesPage formulář a _SupplyStockSheetState._submit.

**Čas a souběh:** Každý pokus je samostatný create; caller sám rozhoduje o zavření UI nebo dalším GET.

<a id="symbol-e10baeafc0cb065b"></a>

## SuppliesRepository.update

`SYMBOL-e10baeafc0cb065b` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 22–23

```dart
Future<Map<String, dynamic>> update(int id, Map<String, dynamic> fields)
```

**Účel:** Předá částečnou úpravu jedné zásoby.

**Vstupy:** int id a mapa fields.

**Výstup:** Future mapy upravené zásoby.

**Postup:** Přímo apiClient.update(id,fields), včetně explicitně přítomných null hodnot.

**Vedlejší účinky:** PATCH na server; žádný lokální merge či vynechávání null.

**Chyby a meze:** Nechrání existující FIND-D3-570: null threshold z editoru může dojít do PATCH. Neprovede rollback jiných již úspěšných účinků.

**Volající a návaznosti:** SuppliesPage._openForm při editaci existing mapy.

**Čas a souběh:** Bez verze řádku, compare-and-swap nebo serializace změn.

<a id="symbol-60705ba003af72f2"></a>

## SuppliesRepository.delete

`SYMBOL-60705ba003af72f2` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 25–25

```dart
Future<void> delete(int id)
```

**Účel:** Předá odstranění zásoby podle ID.

**Vstupy:** int id.

**Výstup:** Future\<void> z apiClient.delete.

**Postup:** Přímé delegování; tělo odpovědi se zde nečte.

**Vedlejší účinky:** DELETE na serveru, žádné clearFlag nebo mirror v repository.

**Chyby a meze:** HTTP chyba se propaguje; vyčištění místního flagu musí řešit caller zvlášť.

**Volající a návaznosti:** SuppliesPage._delete.

**Čas a souběh:** Nečeká na obnovu seznamu; dokončení mazaní a pozdější UI obnova jsou různé kroky.

<a id="symbol-71b01d4a87a04bbf"></a>

## SuppliesRepository.consume

`SYMBOL-71b01d4a87a04bbf` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 27–29

```dart
/// PA-P5 / V4-9: [idempotencyKey] viz [SuppliesApiClient.consume].
  Future<Map<String, dynamic>> consume(int id, {String? idempotencyKey})
```

**Účel:** Požádá o odečet jednoho kusu z konkrétní zásoby.

**Vstupy:** int id a optional String? idempotencyKey.

**Výstup:** Future mapy zásoby po odečtu nebo replay.

**Postup:** Předá ID a tentýž nullable klíč do klienta; sám nový nevytvoří.

**Vedlejší účinky:** POST consume, nikoli zápis skutečné dávky nebo automatická detekce výměny.

**Chyby a meze:** Bez klíče není touto vrstvou ochrana retry; nerozlišuje idempotent_replay ani 409.

**Volající a návaznosti:** SuppliesPage._consume, InsulinPensPage._deductInsulinSupply a _odecistSenzorIdempotentne po potvrzení uživatele.

**Čas a souběh:** Receipt je na současném serveru scoped na supply ID a klíč; caller musí při retry zachovat obojí.

<a id="symbol-a97927757722e59e"></a>

## SuppliesRepository.restock

`SYMBOL-a97927757722e59e` · method · `mobile/lib/data/repositories/supplies_repository.dart` řádky 31–37

```dart
/// PA-P5 / V4-9: [idempotencyKey] viz [SuppliesApiClient.restock].
  Future<Map<String, dynamic>> restock(
    int id, {
    double amount = 1,
    String? idempotencyKey,
  })
```

**Účel:** Požádá o doplnění existující zásoby.

**Vstupy:** int id, amount default 1 a optional idempotencyKey.

**Výstup:** Future mapy zásoby po doplnění nebo replay.

**Postup:** Beze změny předá ID, double amount a nullable klíč klientovi.

**Vedlejší účinky:** POST restock; nejde o create nového druhu.

**Chyby a meze:** Nevynucuje kladnost, finite ani serverový strop 10000; 409 nebo parse chyba zůstává callerovi.

**Volající a návaznosti:** SuppliesPage._restockOdeslat.

**Čas a souběh:** Při retry musí caller uchovat také stejné množství; změna amount při témže klíči má jiný serverový kontrakt.

<a id="symbol-074f6d63de8f0348"></a>

## SuppliesStatsCard

`SYMBOL-074f6d63de8f0348` · class · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 24–29

```dart
class SuppliesStatsCard
```

**Účel:** Zobrazí samostatný seznam zásob ve Statistikách.

**Vstupy:** Optional key; data si obstará vlastní State.

**Výstup:** StatefulWidget zásobové karty nebo skrytá plocha po načtení.

**Postup:** createState založí vlastní _load; karta nečte horní statistické období.

**Vedlejší účinky:** Samotný widget neprovádí HTTP, State při init ano.

**Chyby a meze:** Skrytí neodlišuje prázdný sklad, počáteční čekání a chybu GET/mirror.

**Volající a návaznosti:** InsulinStatisticsPage mimo režim Den.

**Čas a souběh:** Vlastní lifecycle; nezávislá na šesti serverových statistických výsledcích i jejich request generation.

<a id="symbol-6387a162cab46434"></a>

## SuppliesStatsCard.new

`SYMBOL-6387a162cab46434` · constructor · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 25–25

```dart
const SuppliesStatsCard({super.key})
```

**Účel:** Vytvoří vstup zásobové karty bez časového filtru.

**Vstupy:** Optional super.key.

**Výstup:** Const SuppliesStatsCard.

**Postup:** Předá key; nemá parametr dní nebo seznamu.

**Vedlejší účinky:** Bez načtení v konstruktoru.

**Chyby a meze:** Konstrukce neslibuje dostupnost DI nebo zásob.

**Volající a návaznosti:** Statistická stránka používá const SuppliesStatsCard().

**Čas a souběh:** Nový State načte až initState, zachovaný State nemá vlastní návratový refresh.

<a id="symbol-3a0a62ae2fef9790"></a>

## SuppliesStatsCard.createState

`SYMBOL-3a0a62ae2fef9790` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 27–28

```dart
@override
  State<SuppliesStatsCard> createState()
```

**Účel:** Vytvoří počáteční stav karty.

**Vstupy:** Widget instance.

**Výstup:** Nový _SuppliesStatsCardState.

**Postup:** Pole supplies=[],loaded=false.

**Vedlejší účinky:** Vznik lokálního UI stavu.

**Chyby a meze:** Nevytváří placeholder error objekt ani serverový snapshot.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Načtení začne následným initState.

<a id="symbol-cc4f9bc97f990eee"></a>

## _SuppliesStatsCardState

`SYMBOL-cc4f9bc97f990eee` · class · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 31–105

```dart
class _SuppliesStatsCardState
```

**Účel:** Drží seznam a jediný příznak dokončeného pokusu karty.

**Vstupy:** supplies const[],loaded=false.

**Výstup:** Skrytá karta nebo všechny vrácené zásoby.

**Postup:** Init načte list a mirror; success při mounted uloží list/loaded, catch jen loaded.

**Vedlejší účinky:** GET a mirror se odehrají v _load.

**Chyby a meze:** Nevede vlastní error/empty stav; bez account generation, timeru nebo pozorování návratu ze /supplies.

**Volající a návaznosti:** SuppliesStatsCard.createState.

**Čas a souběh:** Změna období rodiče sama není parametr widgetu ani zaručené nové načtení.

<a id="symbol-6359d32af2081dd5"></a>

## _SuppliesStatsCardState.initState

`SYMBOL-6359d32af2081dd5` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 35–39

```dart
@override
  void initState()
```

**Účel:** Zahájí jediný automatický fetch této State instance.

**Vstupy:** Počáteční State.

**Výstup:** void.

**Postup:** super.initState a _load bez await.

**Vedlejší účinky:** Spustí GET a mirror.

**Chyby a meze:** Nečekaná chyba _load je zachycená uvnitř jeho try; init nečeká na hotový sklad.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Po dobu čekání build vrací shrink, nikoli vlastní spinner.

<a id="symbol-073bff701eda967a"></a>

## _SuppliesStatsCardState._load

`SYMBOL-073bff701eda967a` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 41–56

```dart
Future<void> _load()
```

**Účel:** Načte seznam pro kartu a monitorové zrcadlo.

**Vstupy:** DI SuppliesRepository a mounted State.

**Výstup:** Future\<void>; při úspěchu list/loaded, při chybě jen loaded.

**Postup:** Await list; await saveMirror; mounted commit. Catch potlačí chybu a při mounted označí loaded.

**Vedlejší účinky:** GET a prefs mirror před mounted kontrolou.

**Chyby a meze:** Mirror chyba může skrýt kartu i po úspěšném GET. Setter bool výsledky mirroru se neověřují. Chyba není odlišena od prázdného skladu.

**Volající a návaznosti:** Pouze initState v tomto modulu.

**Čas a souběh:** Není refresh tlačítko, generation guard ani zrušení I/O při dispose; _load při opakování nevrací loaded na false.

<a id="symbol-425593f4234f4306"></a>

## _SuppliesStatsCardState._load.@setState:1

`SYMBOL-425593f4234f4306` · callback · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 47–50

```dart
()
```

Stabilní role: `suppliesFlow.stats.load.commit`.

**Účel:** Převezme seznam po GET i mirror kroku.

**Vstupy:** Zachycený list a State fields.

**Výstup:** void;supplies=list,loaded=true.

**Postup:** Dvě přiřazení po vnějším mounted guardu.

**Vedlejší účinky:** UI rebuild.

**Chyby a meze:** Neověřuje stáří výsledku, účet nebo jednotlivé mapové fields.

**Volající a návaznosti:** Úspěšná větev _load.

**Čas a souběh:** Commit až po obou await; bez pořadového tokenu.

<a id="symbol-c742b109d970dcb3"></a>

## _SuppliesStatsCardState._load.@setState:2

`SYMBOL-c742b109d970dcb3` · callback · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 54–54

```dart
()
```

Stabilní role: `suppliesFlow.stats.load.finishFailed`.

**Účel:** Ukončí čekání po chybě karty.

**Vstupy:** loaded field.

**Výstup:** true, návrat přiřazení se ignoruje.

**Postup:** Pouze _loaded=true.

**Vedlejší účinky:** UI rebuild.

**Chyby a meze:** Neukládá error text a nemění supplies; v počátečním prázdném stavu karta zmizí.

**Volající a návaznosti:** Catch _load při mounted.

**Čas a souběh:** Neznamená úspěšné načtení nebo potvrzení nulového skladu.

<a id="symbol-385aa9269caa15c6"></a>

## _SuppliesStatsCardState.build

`SYMBOL-385aa9269caa15c6` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 58–104

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí hlavičku a řádky zásob nebo kartu skryje.

**Vstupy:** loaded,supplies,l10n a Theme tokeny.

**Výstup:** Shrink nebo Column s low badge a AppCard.

**Postup:** Při !loaded/empty return; any is_low pro badge; render všech rows s oddělovači; tap celé AppCard na /supplies.

**Vedlejší účinky:** Sestaví UI a navigační callback, sám neodešle mutation.

**Chyby a meze:** Žádný retry/error popisek. Low označení vychází ze serveru, ne aktuálního fyzického skladu nebo glykémie.

**Volající a návaznosti:** Flutter build uvnitř InsulinStatisticsPage.

**Čas a souběh:** Pořadí přebírá server; nefiltruje dle statistického období a nesleduje změny po návratu z editoru.

<a id="symbol-0e83b31987f13bfb"></a>

## _SuppliesStatsCardState.build.@any:1

`SYMBOL-0e83b31987f13bfb` · callback · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 63–63

```dart
(s)
```

Stabilní role: `suppliesFlow.stats.header.anyLow`.

**Účel:** Zjistí, zda aspoň jeden řádek označuje nízký stav.

**Vstupy:** Jedna raw mapa s.

**Výstup:** Bool s[is_low]==true.

**Postup:** Přesná bool rovnost pro predikát any.

**Vedlejší účinky:** Bez I/O a změny mapy.

**Chyby a meze:** Truthy text nebo číslo neuzná; vlastní threshold nepočítá.

**Volající a návaznosti:** Hlavička SuppliesStatsCard.build.

**Čas a souběh:** Short-circuit prvního true, ne počet nízkých zásob.

<a id="symbol-832e356d6ed0a7a4"></a>

## _SuppliesStatsCardState.build.@onTap:1

`SYMBOL-832e356d6ed0a7a4` · callback · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 91–91

```dart
()
```

Stabilní role: `suppliesFlow.stats.openSupplies`.

**Účel:** Otevře úplnou stránku zásob z karty.

**Vstupy:** Zachycený BuildContext.

**Výstup:** Future z context.push, ignorovaná VoidCallback callerem.

**Postup:** Push cesty /supplies bez ID konkrétního řádku.

**Vedlejší účinky:** Navigace do editoru seznamu.

**Chyby a meze:** Výsledek route se neawaituje a nevyvolá zde _load.

**Volající a návaznosti:** AppCard onTap.

**Čas a souběh:** Po návratu zůstává původní State, pokud jej shell zachová.

<a id="symbol-3170fbb3aa4162d1"></a>

## _LowPill

`SYMBOL-3170fbb3aa4162d1` · class · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 107–132

```dart
class _LowPill
```

**Účel:** Zobrazí výrazný štítek nízkých zásob.

**Vstupy:** Required text.

**Výstup:** Stateless badge s červeným tintem.

**Postup:** Build převádí text na uppercase a použije DT.gluLowTint/DT.bad.

**Vedlejší účinky:** Jen widget.

**Chyby a meze:** Štítek nepřepočítává low a neoznačuje klinický stav.

**Volající a návaznosti:** Hlavička statistické karty, pokud anyLow.

**Čas a souběh:** Bez časové obnovy nebo notifikačního flagu.

<a id="symbol-016640b57360988c"></a>

## _LowPill.new

`SYMBOL-016640b57360988c` · constructor · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 109–109

```dart
const _LowPill({required this.text})
```

**Účel:** Převezme text badge Dochází.

**Vstupy:** Required this.text.

**Výstup:** Const _LowPill.

**Postup:** Přiřazení final String bez překladu.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Lokalizaci dodává parent přes l10n.supplyRunningLow.

**Volající a návaznosti:** SuppliesStatsCard.build.

**Čas a souběh:** Synchronní snapshot předaného textu.

<a id="symbol-fddab6d2314bd388"></a>

## _LowPill.build

`SYMBOL-fddab6d2314bd388` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 113–131

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí uppercase badge v pill tvaru.

**Vstupy:** text,DT font/bad/gluLowTint/rPill.

**Výstup:** Container s Text.

**Postup:** Padding8/3, pill border radius, uppercase a výrazný styl.

**Vedlejší účinky:** UI bez akce.

**Chyby a meze:** Nemá vlastní semantics změny stavu, threshold nebo serverový důkaz.

**Volající a návaznosti:** Flutter pro _LowPill.

**Čas a souběh:** Změna vznikne až novým parent build, žádný timer.

<a id="symbol-c75837ab8f738016"></a>

## _SupplyStatRow

`SYMBOL-c75837ab8f738016` · class · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 134–254

```dart
class _SupplyStatRow
```

**Účel:** Převede jednu computed zásobu na dvouřádkový přehled.

**Vstupy:** Required raw data mapa.

**Výstup:** Stateless řádek se jménem, typem a hodnotou výdrže/počtu.

**Postup:** Build vybírá přesný sensor kind, low akcent a různé formátování sensor/insulin.

**Vedlejší účinky:** Pouze render; navigace patří obalové kartě.

**Chyby a meze:** Raw mapa není validovaný model a chybné typy mohou hodit při build.

**Volající a návaznosti:** Statistická karta pro každý serverový řádek.

**Čas a souběh:** Nepřepočítává serverovou spotřebu ani čerstvost výsledku.

<a id="symbol-abe6ef8e441bba7d"></a>

## _SupplyStatRow.new

`SYMBOL-abe6ef8e441bba7d` · constructor · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 137–137

```dart
const _SupplyStatRow({required this.data})
```

**Účel:** Uloží mapu jednoho zásobového řádku pro render.

**Vstupy:** Required this.data.

**Výstup:** Const _SupplyStatRow se stejnou referencí mapy.

**Postup:** Bez kopírování nebo odvození title.

**Vedlejší účinky:** Pouze konstrukce widgetu.

**Chyby a meze:** Required nevynucuje přítomné id/kind/quantity/days_left.

**Volající a návaznosti:** SuppliesStatsCard cyklus řádků.

**Čas a souběh:** Pořadí a data jsou snapshot parent seznamu.

<a id="symbol-237e603b9aa7b546"></a>

## _SupplyStatRow.build

`SYMBOL-237e603b9aa7b546` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 141–238

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Zobrazí množství senzoru nebo výdrž inzulínu s low zvýrazněním.

**Vstupy:** data,l10n a DT tokeny.

**Výstup:** Padding/Row: ikona,label,nullable typ,velká hodnota a malý doplněk.

**Postup:** Sensor jen kind==sensor, trim label fallback; low==true dává bad. Sensor qty default 0 round a days nenull round. Inzulin days nenull floor jinak — + reserveUnknown; známé days a avg>0 přidají _fmtUse. Typ rapid/long přeloží helper.

**Vedlejší účinky:** Jen UI bez odečtu, zobrazení notifikace či lokální TDD agregace.

**Chyby a meze:** Cast/as num a nonfinite hodnoty nejsou chráněné. Neznámé inzulínové dny nejsou nula; při nich se avg řádek neukáže.

**Volající a návaznosti:** Každá _SupplyStatRow v parent build.

**Čas a souběh:** Žádný updatedAt/timer; zobrazené dny jsou přibližné serverové číslo, nikoli datum fyzické expirace.

<a id="symbol-b5dc330da49ae396"></a>

## _SupplyStatRow._fmtUse

`SYMBOL-b5dc330da49ae396` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 240–241

```dart
static String _fmtUse(double v)
```

**Účel:** Formátuje denní inzulínovou spotřebu karty.

**Vstupy:** double v.

**Výstup:** String fixed0 pro v>=10, jinak fixed1.

**Postup:** Použije toStringAsFixed podle hranice 10.

**Vedlejší účinky:** Jen text, nemění serverový průměr.

**Chyby a meze:** Bez locale/finite guardu; rozdílná přesnost je prezentační pravidlo.

**Volající a návaznosti:** Row.build při známých dnech a kladném avg_daily_use.

**Čas a souběh:** Zaokrouhluje finální převzatou hodnotu, ne denní dávky.

<a id="symbol-f677a2ff94145692"></a>

## _SupplyStatRow._insulinTypeLabel

`SYMBOL-f677a2ff94145692` · method · `mobile/lib/presentation/pages/supplies/supplies_stats_card.dart` řádky 243–253

```dart
/// Krátký/dlouhý štítek pro inzulín. null (starý řádek) → nic.
  static String? _insulinTypeLabel(AppLocalizations l10n, String? t)
```

**Účel:** Přeloží přesně známý typ zásoby.

**Vstupy:** AppLocalizations l10n a String? t.

**Výstup:** Rapid/long lokalizovaný text, jinak null.

**Postup:** Switch dvou řetězců bez heuristiky názvu.

**Vedlejší účinky:** Jen text.

**Chyby a meze:** Neznámý typ nezmění na rapid a neodvozuje složení léčiva.

**Volající a návaznosti:** Row.build mimo sensor větev.

**Čas a souběh:** Nemění konfiguraci pera nebo serverový typ.

<a id="symbol-a839359a76aa2ae1"></a>

## guessInsulinTypeFromName

`SYMBOL-a839359a76aa2ae1` · function · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 23–46

```dart
/// Odhad typu inzulínu podle názvu pera/inzulínu (Tresiba/degludec… → 'long',
/// Fiasp/aspart… → 'rapid'). Fallback pro místa BEZ explicitního typu; průvodce
/// perem předává typ napřímo (uživatel ho vybral). Vrací 'rapid' | 'long' |
/// null (neznámý → server fallbackne na celkový avg TDD).
String? guessInsulinTypeFromName(String? name)
```

**Účel:** Odhadne rapid/long podle textového názvu pro caller bez explicitního typu.

**Vstupy:** String? name.

**Výstup:** long,rapid nebo null.

**Postup:** Null→null; lowercase bez trim; nejdřív hledá podřetězce longKeys v pevném pořadí, potom rapidKeys. První shoda celé long skupiny má přednost před rapid skupinou.

**Vedlejší účinky:** Pouze stringové porovnání.

**Chyby a meze:** Není rozpoznání fyzického inzulínu ani ověřený typ léčiva. Neznámý text zůstane null; název s oběma skupinami vrátí long.

**Volající a návaznosti:** AddPenWizard._offerStockForPen jen když uživatelův typ není přesně rapid/long; vstup subtype nebo jméno.

**Čas a souběh:** Deterministická vlastní heuristika, žádný síťový katalog, dávka nebo časový údaj.

<a id="symbol-6434ff37bb19cf56"></a>

## showSupplyStockPrompt

`SYMBOL-6434ff37bb19cf56` · function · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 48–71

```dart
/// Zobraz modal „Naskladnit do zásob". Vrací true, když byla zásoba vytvořena
/// (uživatel zadal množství a potvrdil); jinak false (přeskočil / zavřel /
/// nechal bez množství). Nikdy nevyhazuje — chyby POST hlásí SnackBarem.
Future<bool> showSupplyStockPrompt(
  BuildContext context, {
  required String kind, // 'insulin' | 'sensor'
  String? suggestedLabel,
  String? insulinType, // 'rapid' | 'long' | null — jen insulin
  double? unitsPerItem, // insulin: IU na pero (default 300)
  int? daysPerItem, // sensor: dny na senzor (default 14)
})
```

**Účel:** Otevře sdílený naskladňovací modal a převede nullable route výsledek na bool.

**Vstupy:** BuildContext,required kind,optional suggestedLabel/insulinType/unitsPerItem/daysPerItem.

**Výstup:** Future\<bool>; created výsledek nebo false při null.

**Postup:** Await showModalBottomSheet\<bool> s isScrollControlled=true a builderem _SupplyStockSheet; vrátí created??false.

**Vedlejší účinky:** Modal navigace; HTTP se provádí až uvnitř submit těla.

**Chyby a meze:** Komentář nikdy nevyhazuje není obecný catch wrapperu: chyby modal/context/build nejsou zde chycené. False není univerzální důkaz, že POST neproběhl, pokud byl modal zavřen během již běžícího zápisu.

**Volající a návaznosti:** Skutečně AddPenWizard._offerStockForPen a SuppliesStep addSensor/addInsulin. Současný SensorHub tento modal nevolá, přes komentář v souboru.

**Čas a souběh:** Bez account/request generation nebo vlastního blokování barrier/drag/back; default modal dismiss není přepsaný.

<a id="ui-50c7b71ab99a6303"></a>
**Otevření dialogu `UI-50c7b71ab99a6303`** (`showModalBottomSheet<bool>`, `supply_stock_prompt.dart:59`, vlastník `showSupplyStockPrompt`): Spodní list „Naskladnit do zásob“ (`showModalBottomSheet<bool>`, `isScrollControlled: true`) s widgetem `_SupplyStockSheet`. Předává druh (`insulin` nebo `sensor`), navržený název, typ inzulínu a jednotky nebo dny na kus. Vrací `true` jen tehdy, když se zásoba vytvořila; přeskočení nebo zavření vrátí `false`.

<a id="symbol-7b75e9da942ac36f"></a>

## showSupplyStockPrompt.@builder:1

`SYMBOL-7b75e9da942ac36f` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 62–68

```dart
(_)
```

Stabilní role: `suppliesFlow.stock.modal.build`.

**Účel:** Přenese naskladňovací parametry do widgetu sheetu.

**Vstupy:** Nepoužitý builder context; zachycený kind,label,type,units,days.

**Výstup:** _SupplyStockSheet.

**Postup:** Předá všech pět arguments do konstruktoru beze změny.

**Vedlejší účinky:** Vytvoření widgetu pro modal.

**Chyby a meze:** Neodvozuje typ a nevaliduje dny, množství nebo callerovy názvy.

**Volající a návaznosti:** showModalBottomSheet builder.

**Čas a souběh:** Zachycené vstupy jsou z okamžiku otevření, nikoli živý odběr nastavení.

<a id="symbol-9fec3fdefc553585"></a>

## _SupplyStockSheet

`SYMBOL-9fec3fdefc553585` · class · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 82–99

```dart
class _SupplyStockSheet
```

**Účel:** Poskytne stavový editor nové skladové položky.

**Vstupy:** Required kind a čtyři optional předvolby.

**Výstup:** StatefulWidget se submit přes create.

**Postup:** createState založí čtyři textové controllery, initial fields a busy/error flag.

**Vedlejší účinky:** Samotný widget nic neodesílá.

**Chyby a meze:** Není to editor stávající zásoby, nemá ID ani restock operaci. Unknown kind se při renderu chová jako inzulín.

**Volající a návaznosti:** showSupplyStockPrompt builder.

**Čas a souběh:** Vstupy se zpracují initState; vlastní didUpdateWidget migrace se nezakládá.

<a id="symbol-e76fdad3934ed1c6"></a>

## _SupplyStockSheet.new

`SYMBOL-e76fdad3934ed1c6` · constructor · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 83–89

```dart
const _SupplyStockSheet({
    required this.kind,
    this.suggestedLabel,
    this.insulinType,
    this.unitsPerItem,
    this.daysPerItem,
  })
```

**Účel:** Uloží původní požadavek na nové naskladnění.

**Vstupy:** Required this.kind;nullable suggestedLabel,insulinType,unitsPerItem,daysPerItem.

**Výstup:** Const _SupplyStockSheet.

**Postup:** Přiřadí pět final polí bez vlastní validace.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Nepřevádí sensorType zdroje na model a neověřuje povolené kind/type.

**Volající a návaznosti:** Builder sdíleného modalu.

**Čas a souběh:** Synchronní před vytvořením controllerů a odesláním.

<a id="symbol-f33575dda45554cb"></a>

## _SupplyStockSheet.createState

`SYMBOL-f33575dda45554cb` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 97–98

```dart
@override
  State<_SupplyStockSheet> createState()
```

**Účel:** Vytvoří stav nového skladového sheetu.

**Vstupy:** Widget instance.

**Výstup:** Nový _SupplyStockSheetState.

**Postup:** Založí label,quantity,param a threshold controllery; saving/error false.

**Vedlejší účinky:** UI objekty v paměti.

**Chyby a meze:** Samotná konstrukce negeneruje serverové ID nebo idempotency klíč.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Dispose později uvolní všechny čtyři controllery; rozběhlý POST tím nezruší.

<a id="symbol-6161e7ac886eefb6"></a>

## _SupplyStockSheetState

`SYMBOL-6161e7ac886eefb6` · class · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 101–397

```dart
class _SupplyStockSheetState
```

**Účel:** Drží vstup nové zásoby a průběh jednoho submit pokusu.

**Vstupy:** Čtyři controllery,nullable insulinType,saving=false,showEmptyError=false.

**Výstup:** Sensor nebo insulin formulář s potvrzením a Teď ne.

**Postup:** Init předvyplní label/param/threshold; submit kontroluje kladné qty a postaví create mapu; response vede na pop(true).

**Vedlejší účinky:** UI a repository.create při submit.

**Chyby a meze:** Nemá Form validátory, finite/max guard, idempotency klíč, account generation nebo vlastní reentrance guard. Během saving nejsou všechny fields vypnuté.

**Volající a návaznosti:** _SupplyStockSheet.createState.

**Čas a souběh:** HTTP může dokončit i po zavření modalu; mounted pouze brání pozdějším UI krokům.

<a id="symbol-abb5c9f34272991a"></a>

## _SupplyStockSheetState._isSensor

`SYMBOL-abb5c9f34272991a` · getter · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 111–111

```dart
bool get _isSensor
```

**Účel:** Vybere senzorovou větev sheetu.

**Vstupy:** widget.kind.

**Výstup:** Bool přesně kind==sensor.

**Postup:** Přímá String rovnost.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Jiný řetězec není validován a spadne do inzulínových fields; create server má vlastní Literal validaci.

**Volající a návaznosti:** Init,submit a build.

**Čas a souběh:** Čte aktuální widget, nevytváří odběr skutečného senzoru.

<a id="symbol-38d7706c73585d1e"></a>

## _SupplyStockSheetState.initState

`SYMBOL-38d7706c73585d1e` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 113–125

```dart
@override
  void initState()
```

**Účel:** Předvyplní label a parametry podle druhu a callerových předvoleb.

**Vstupy:** suggestedLabel,daysPerItem,unitsPerItem,insulinType.

**Výstup:** void;controller texty a nullable typ.

**Postup:** Label??empty. Sensor param days??14,threshold 2. Insulin type přesně z widgetu,param _fmt(units??300),threshold 14. Quantity zůstává prázdná.

**Vedlejší účinky:** Jen controller fields, bez GET nebo NFC.

**Chyby a meze:** Nepřebírá defaulty hlavní SuppliesPage: zde jsou jiné label presety a dny. Neodhadne typ automaticky z labelu. Vlastní hodnoty nejsou specifikace výrobce.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Předvolby se aplikují jednou, nejsou pozdním síťovým prefill.

<a id="symbol-cbdc7c6e9f4607cb"></a>

## _SupplyStockSheetState.dispose

`SYMBOL-cbdc7c6e9f4607cb` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 127–134

```dart
@override
  void dispose()
```

**Účel:** Uvolní čtyři textové controllery sheetu.

**Vstupy:** label,quantity,param,threshold controllery.

**Výstup:** void.

**Postup:** Dispose každého, pak super.dispose.

**Vedlejší účinky:** UI cleanup.

**Chyby a meze:** Nezruší již zahájený create request ani nevrátí serverovou změnu.

**Volající a návaznosti:** Flutter lifecycle při zavření sheetu.

**Čas a souběh:** Po HTTP se mounted může stát false; submit pak neprovede pop(true) ani chybový snackbar.

<a id="symbol-79dc5e35f34997a0"></a>

## _SupplyStockSheetState._fmt

`SYMBOL-79dc5e35f34997a0` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 136–137

```dart
static String _fmt(double v)
```

**Účel:** Převede předvyplněný objem na text bez .0 u celého čísla.

**Vstupy:** double v.

**Výstup:** String fixed 0 při rovnosti roundToDouble,jinak toString.

**Postup:** Porovná celé a necelé hodnoty, bez locale transformace.

**Vedlejší účinky:** Jen text controlleru.

**Chyby a meze:** Není strop, finite nebo kladnost validace; jde o jinou funkci než _fmtUse denní spotřeby.

**Volající a návaznosti:** Init inzulínového parametru.

**Čas a souběh:** Nic neukládá a nezaokrouhluje skladovou quantity.

<a id="symbol-9771f7cb95534f04"></a>

## _SupplyStockSheetState._parse

`SYMBOL-9771f7cb95534f04` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 139–140

```dart
double? _parse(TextEditingController c)
```

**Účel:** Převede jeden číselný text sheetu na nullable double.

**Vstupy:** TextEditingController c.

**Výstup:** double? nebo null.

**Postup:** Nahradí čárku tečkou,trim a double.tryParse.

**Vedlejší účinky:** Bez I/O a změny controlleru.

**Chyby a meze:** Není kontrola finite,kladnosti,počtu oddělovačů nebo serverových mezí; znakový formatter je samostatná vrstva.

**Volající a návaznosti:** Submit pro quantity,param,threshold.

**Čas a souběh:** Čte aktuální text při sestavení request mapy.

<a id="symbol-b90b042be49362ab"></a>

## _SupplyStockSheetState._submit

`SYMBOL-b90b042be49362ab` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 142–177

```dart
Future<void> _submit()
```

**Účel:** Pokusí se vytvořit novou zásobu, pokud parsované množství není null a nesplňuje podmínku qty <= 0; samostatnou kontrolu konečnosti nemá.

**Vstupy:** l10n,quantity,label,param,threshold,kind a nullable insulinType.

**Výstup:** Future\<void>; invalid zůstane s chybou, success při mounted pop(true), POST chyba při mounted uvolní busy a snackbar.

**Postup:** L10n a parse qty před try; null/<=0→showEmptyError. Saving=true;fields kind,label trim nebo null,quantity,explicit low_threshold parse. Sensor nullable round days,insulin units/type. Try await repo.create;mounted poptrue. Catch mounted savingfalse + saveError.

**Vedlejší účinky:** POST create a případné zavření modalu; nezapisuje mirror ani přímo nevyvolá low-stock check.

**Chyby a meze:** Nemá vlastní ifsaving,finite/max/label length validaci ani idempotency key. Část parse/map/round je před try. Parse nebo síťová chyba může následovat po serverovém commitu, takže další create není automaticky bezpečné opakování.

**Volající a návaznosti:** Potvrzovací FilledButton při !saving.

**Čas a souběh:** Fields jsou snapshot před await; další editace viditelných TextFields nemění již odeslanou mapu. Zavření během letu nevrací POST a false/null route výsledek nemusí znamenat žádný zápis.

<a id="symbol-4519e6dcc22ef4f0"></a>

## _SupplyStockSheetState._submit.@setState:1

`SYMBOL-4519e6dcc22ef4f0` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 147–147

```dart
()
```

Stabilní role: `suppliesFlow.stock.quantity.reject`.

**Účel:** Ukáže disclaimer chybějícího nebo nekladného množství.

**Vstupy:** showEmptyError field;qty již vyhodnotil parent.

**Výstup:** true.

**Postup:** Pouze _showEmptyError=true.

**Vedlejší účinky:** UI validační řádek.

**Chyby a meze:** Nezaloží nulovou zásobu a nepřepne saving. Neprovádí ostatní validační meze.

**Volající a návaznosti:** Submit qty null/<=0 větev.

**Čas a souběh:** Synchronně před requestem.

<a id="symbol-e057cf832f5e59db"></a>

## _SupplyStockSheetState._submit.@setState:2

`SYMBOL-e057cf832f5e59db` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 150–150

```dart
()
```

Stabilní role: `suppliesFlow.stock.save.begin`.

**Účel:** Označí začátek naskladňovacího pokusu.

**Vstupy:** saving field.

**Výstup:** true.

**Postup:** Pouze _saving=true.

**Vedlejší účinky:** UI disable dvou akčních tlačítek a spinner.

**Chyby a meze:** Neresetuje showEmptyError a nezamyká textová pole nebo modal dismiss.

**Volající a návaznosti:** Submit po kladném qty.

**Čas a souběh:** Před sestavením mapy a před HTTP await; není vlastní atomický reentrance guard.

<a id="symbol-13f05857d14fa6e0"></a>

## _SupplyStockSheetState._submit.@setState:3

`SYMBOL-13f05857d14fa6e0` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 172–172

```dart
()
```

Stabilní role: `suppliesFlow.stock.save.failed`.

**Účel:** Uvolní tlačítka po zachycené chybě create.

**Vstupy:** saving field.

**Výstup:** false.

**Postup:** Pouze _saving=false po mounted guardu.

**Vedlejší účinky:** UI rebuild před saveError snackbar.

**Chyby a meze:** Neprovede rollback nebo ověření, zda server už řádek vytvořil.

**Volající a návaznosti:** Submit catch.

**Čas a souběh:** Žádný finally při zániku State; po dispose se tento callback nevolá.

<a id="symbol-4f0d3fb85c050591"></a>

## _SupplyStockSheetState.build

`SYMBOL-4f0d3fb85c050591` · method · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 179–396

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Sestaví naskladnění se senzorovými presety nebo volbou inzulínového typu.

**Vstupy:** Theme,l10n,viewInsets,controllery,kind,type,saving a error flag.

**Výstup:** Padding+SingleChildScrollView s formulářovými TextField,disclaimerem a dvěma tlačítky.

**Postup:** Sensor má čtyři chip presety;insulin dovolí prázdnou type množinu. Label je volný text,quantity autofocus;tři číselné fields mají digits/comma/dot filtr. Saving vypne Teď ne/Naskladnit,ostatní fields zůstávají aktivní.

**Vedlejší účinky:** Jen UI; submit a cancel jsou samostatné akce.

**Chyby a meze:** Nemá Form.validate nebo vlastní rozsah pro param/threshold. UI údaje jsou vlastní předvolby; nevytváří senzorovou session ani fyzické pero.

**Volající a návaznosti:** Flutter pro modal State.

**Čas a souběh:** ViewInsets přizpůsobí prostor klávesnici; během POST lze dále měnit text,ale již odeslaná mapa je hotová.

<a id="symbol-caaa87ab70e34793"></a>

## _SupplyStockSheetState.build.@map:1

`SYMBOL-caaa87ab70e34793` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 225–235

```dart
(p)
```

Stabilní role: `suppliesFlow.stock.sensorPreset.render`.

**Účel:** Vytvoří chip jednoho pevného senzorového presetu.

**Vstupy:** Record p label/days ze seznamu čtyř presetů;aktuální labelCtrl.

**Výstup:** ChoiceChip.

**Postup:** Selected je přesná rovnost trim label s p.label; onSelected přiřadí preset label a dny.

**Vedlejší účinky:** Jen widget.

**Chyby a meze:** Presety Libre2/3 14d a DexcomG7/G6 10d nejsou tentýž katalog jako SuppliesPage nebo SensorSessionService.

**Volající a návaznosti:** Sensor Wrap.map.

**Čas a souběh:** Pořadí je pevný seznam,žádné načtení aktuálních výrobků.

<a id="symbol-fc1915e7fc0b9455"></a>

## _SupplyStockSheetState.build.@map:1.@onSelected:1

`SYMBOL-fc1915e7fc0b9455` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 230–233

```dart
(_)
```

Stabilní role: `suppliesFlow.stock.sensorPreset.choose`.

**Účel:** Předá klik na senzorový preset do setState.

**Vstupy:** Bool selected se ignoruje;zachycené p.

**Výstup:** void přes setState.

**Postup:** Vždy spustí vnitřní přiřazení label/days, i při false argumentu.

**Vedlejší účinky:** UI a controller změna.

**Chyby a meze:** Nedovolí klikem vymazat preset;quantity/threshold se nemění.

**Volající a návaznosti:** ChoiceChip onSelected.

**Čas a souběh:** Synchronní bez zápisu.

<a id="symbol-1c33e4fb364ec808"></a>

## _SupplyStockSheetState.build.@map:1.@onSelected:1.@setState:1

`SYMBOL-1c33e4fb364ec808` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 230–233

```dart
()
```

Stabilní role: `suppliesFlow.stock.sensorPreset.commit`.

**Účel:** Přenese label a životnost konkrétního presetu.

**Vstupy:** Record p.

**Výstup:** void;labelCtrl.text=p.label,paramCtrl.text=p.days.

**Postup:** Dvě explicitní controller assignment.

**Vedlejší účinky:** Lokální text a rebuild.

**Chyby a meze:** Nepřenáší skutečné modelové měření nebo datum nasazení;nevymaže jiné fields.

**Volající a návaznosti:** Vnitřek preset choose callbacku.

**Čas a souběh:** Okamžitý preview;create až po dalším submit.

<a id="symbol-288c17adb01165fa"></a>

## _SupplyStockSheetState.build.@onSelectionChanged:1

`SYMBOL-288c17adb01165fa` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 265–266

```dart
(s)
```

Stabilní role: `suppliesFlow.stock.insulinType.choose`.

**Účel:** Přenese výběr rapid/long nebo žádný typ.

**Vstupy:** Set\<String> s ze SegmentedButton.

**Výstup:** void přes setState.

**Postup:** Vnitřní callback používá isEmpty?null:s.first.

**Vedlejší účinky:** UI volba.

**Chyby a meze:** Nemá vlastní whitelist nestandardního setu, běžné UI nabízí dva typy a dovolí empty.

**Volající a návaznosti:** Insulin type selector.

**Čas a souběh:** Nevypočítává znovu label nebo plný objem.

<a id="symbol-09547080bd6cca5d"></a>

## _SupplyStockSheetState.build.@onSelectionChanged:1.@setState:1

`SYMBOL-09547080bd6cca5d` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 266–266

```dart
()
```

Stabilní role: `suppliesFlow.stock.insulinType.commit`.

**Účel:** Uloží nullable inzulínový typ ze selektoru.

**Vstupy:** Zachycené s.

**Výstup:** String? přiřazená do insulinType, návrat ignorován.

**Postup:** Prázdná množina→null,jinak první prvek.

**Vedlejší účinky:** State rebuild.

**Chyby a meze:** Null znamená neuvedeno,ne rapid;create jej posílá explicitně.

**Volající a návaznosti:** Vnitřek type choose.

**Čas a souběh:** Žádný serverový zápis nebo změna fyzického pera.

<a id="symbol-f156a706c3b01ee9"></a>

## _SupplyStockSheetState.build.@onChanged:1

`SYMBOL-f156a706c3b01ee9` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 278–278

```dart
(_)
```

Stabilní role: `suppliesFlow.stock.label.changed`.

**Účel:** Vynutí přepočet zvýraznění presetů po změně labelu.

**Vstupy:** Nový String argument se ignoruje;controller již text přijal.

**Výstup:** void přes prázdný setState.

**Postup:** Spustí vnitřní callback bez přiřazení.

**Vedlejší účinky:** UI rebuild podle aktuálního labelCtrl.

**Chyby a meze:** Není automatické guessInsulinTypeFromName ani přepočet param podle ručně psaného labelu.

**Volající a návaznosti:** Label TextField onChanged.

**Čas a souběh:** Běží i při saving,protože field není zakázán.

<a id="symbol-204f7b7cd17f5b46"></a>

## _SupplyStockSheetState.build.@onChanged:1.@setState:1

`SYMBOL-204f7b7cd17f5b46` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 278–278

```dart
()
```

Stabilní role: `suppliesFlow.stock.label.rebuild`.

**Účel:** Označí změnu pro rebuild bez další mutace.

**Vstupy:** Bez použitých hodnot;label controller již změněn TextField.

**Výstup:** void.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** SetState zvenčí naplánuje rebuild.

**Chyby a meze:** Samotný callback nezapíše label do serveru,typu nebo param.

**Volající a návaznosti:** Label changed outer callback.

**Čas a souběh:** Synchronní preview aktualizace chip selected stavu.

<a id="symbol-62944bfe2ac0bf80"></a>

## _SupplyStockSheetState.build.@onChanged:2

`SYMBOL-62944bfe2ac0bf80` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 300–302

```dart
(_)
```

Stabilní role: `suppliesFlow.stock.quantity.changed`.

**Účel:** Po editaci quantity odstraní dřívější disclaimer.

**Vstupy:** Nový text se ignoruje;showEmptyError flag.

**Výstup:** void.

**Postup:** Jen při true flagu zavolá setState s false.

**Vedlejší účinky:** UI chyba zmizí,controller změnil TextField.

**Chyby a meze:** Nevaliduje novou kladnost;prázdné/0 se znovu odmítnou až submit.

**Volající a návaznosti:** Quantity TextField onChanged.

**Čas a souběh:** Bez debouncing nebo requestu;funguje i během saving.

<a id="symbol-9fe5d538cc31ba44"></a>

## _SupplyStockSheetState.build.@onChanged:2.@setState:1

`SYMBOL-9fe5d538cc31ba44` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 301–301

```dart
()
```

Stabilní role: `suppliesFlow.stock.quantity.clearError`.

**Účel:** Vymaže chybový řádek množství po editaci.

**Vstupy:** showEmptyError field.

**Výstup:** false.

**Postup:** Pouze _showEmptyError=false.

**Vedlejší účinky:** UI rebuild.

**Chyby a meze:** Vymazání textu chyby nepotvrzuje platný nový vstup.

**Volající a návaznosti:** Outer quantity changed jen při dosavadním true.

**Čas a souběh:** Synchronní před případným dalším submit.

<a id="symbol-f481e7bb79f265ec"></a>

## _SupplyStockSheetState.build.@callback:1

`SYMBOL-f481e7bb79f265ec` · callback · `mobile/lib/presentation/pages/supplies/supply_stock_prompt.dart` řádky 372–372

```dart
()
```

Stabilní role: `suppliesFlow.stock.cancel`.

**Účel:** Zavře modal výslovnou akcí Teď ne.

**Vstupy:** Context sheetu;callback je sestaven jen při !saving.

**Výstup:** void Navigator.pop(false).

**Postup:** Vrátí false,wrapper jej zachová.

**Vedlejší účinky:** Navigace,žádný create v této akci.

**Chyby a meze:** Toto vypnutí tlačítka během saving není obecný zákaz barrier/drag/back zavření.

**Volající a návaznosti:** OutlinedButton supplyStockNotNow.

**Čas a souběh:** Výsledek false po této nepoužité-save cestě nezakládá sklad;již jinak rozběhlý POST se modal zavřením neruší.

<a id="symbol-b44ecc0549913aab"></a>

## SuppliesStep

`SYMBOL-b44ecc0549913aab` · class · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 12–34

```dart
class SuppliesStep
```

**Účel:** Nabízí přidání skladových zásob v průvodci v2.

**Vstupy:** WizardStep prostředí a vlastní stavové tělo.

**Výstup:** Nepovinný krok supplies.

**Postup:** Build vrátí _SuppliesStepBody; modal znovu používá sdílený stock prompt.

**Vedlejší účinky:** UI a delegované list/create v těle.

**Chyby a meze:** Nejde o nasazení senzoru, výměnu náplně nebo automatický odečet zásoby. Komentář o sensor_hub callerovi neodpovídá dnešnímu hubu.

**Volající a návaznosti:** Skutečný buildWizardV2Steps mezi PenStep a AppointmentStep.

**Čas a souběh:** Default showFor zůstává true; krok nemá vlastní podmíněné mizení nebo navigační gate.

<a id="symbol-ba173a39f985d287"></a>

## SuppliesStep.new

`SYMBOL-ba173a39f985d287` · constructor · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 19–19

```dart
const SuppliesStep()
```

**Účel:** Vytvoří deklaraci zásobového kroku.

**Vstupy:** Žádné argumenty.

**Výstup:** Const SuppliesStep.

**Postup:** Prázdný konstruktor zděděného WizardStep.

**Vedlejší účinky:** Bez datového čtení.

**Chyby a meze:** Nevynucuje existující sklad ani dostupnou službu při konstrukci.

**Volající a návaznosti:** Registry v2.

**Čas a souběh:** Bez vlastního proměnného stavu; ten začne createState těla.

<a id="symbol-5a57a84ea67555df"></a>

## SuppliesStep.id

`SYMBOL-5a57a84ea67555df` · getter · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 21–22

```dart
@override
  String get id
```

**Účel:** Vrátí stabilní identitu kroku zásob.

**Vstupy:** Bez argumentů.

**Výstup:** String supplies.

**Postup:** Konstantní getter.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Není to ID zásoby nebo cesta /supplies.

**Volající a návaznosti:** WizardController progress/lookup a shell.

**Čas a souběh:** Stabilní navigační identita, ne početní index.

<a id="symbol-2332334207efb43c"></a>

## SuppliesStep.optional

`SYMBOL-2332334207efb43c` · getter · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 24–26

```dart
/// Nepovinný — zásoby jsou pohodlí, ne podmínka funkčnosti.
  @override
  bool get optional
```

**Účel:** Umožní dokončení průvodce i bez zásob.

**Vstupy:** Bez argumentů.

**Výstup:** true.

**Postup:** Konstantní getter optional.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Nemění showFor a nepřidává podmínku úspěšného create pro Další.

**Volající a návaznosti:** WizardController firstOptionalIndex/canFinishHere.

**Čas a souběh:** Příznak se čte podle registry pořadí; do kódu přibyl 26.8.2026.

<a id="symbol-dc026494c530ddcb"></a>

## SuppliesStep.title

`SYMBOL-dc026494c530ddcb` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 28–30

```dart
@override
  String title(BuildContext context)
```

**Účel:** Získá titulek Zásoby pro krok.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** wizardV2SuppliesTitle String.

**Postup:** L10n lookup s nenull assert.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Chybějící AppLocalizations nemá vlastní fallback.

**Volající a návaznosti:** WizardStep title interface.

**Čas a souběh:** Synchronní podle jazykového kontextu.

<a id="symbol-119e34d6499e9caf"></a>

## SuppliesStep.build

`SYMBOL-119e34d6499e9caf` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 32–33

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vloží vlastní skladové tělo do průvodce.

**Vstupy:** BuildContext se zde dále nečte.

**Výstup:** Const _SuppliesStepBody.

**Postup:** Přímá konstrukce těla; nečte WizardCubit nebo síť v této metodě.

**Vedlejší účinky:** Widget subtree.

**Chyby a meze:** Úspěch renderu není potvrzení list/create.

**Volající a návaznosti:** WizardV2 shell step.build.

**Čas a souběh:** Shodný runtimeType může zachovat State těla mezi parent rebuildy.

<a id="symbol-96bf0c6923535632"></a>

## _SuppliesStepBody

`SYMBOL-96bf0c6923535632` · class · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 36–41

```dart
class _SuppliesStepBody
```

**Účel:** Zajišťuje lifecycle skladového přehledu průvodce.

**Vstupy:** Bez parametrů.

**Výstup:** StatefulWidget.

**Postup:** createState vytvoří seznam/loading a init první GET.

**Vedlejší účinky:** Samotný widget nic neukládá.

**Chyby a meze:** Nemá parametr sensorType ani reaktivní BlocBuilder; typ se čte až při kliknutí Přidat senzor.

**Volající a návaznosti:** SuppliesStep.build.

**Čas a souběh:** Zachovaný State se nepřenačte jen změnou rodičovského cubitu.

<a id="symbol-6f67c919be9840b8"></a>

## _SuppliesStepBody.new

`SYMBOL-6f67c919be9840b8` · constructor · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 37–37

```dart
const _SuppliesStepBody()
```

**Účel:** Vytvoří zásobové tělo bez vstupního seznamu.

**Vstupy:** Bez argumentů.

**Výstup:** Const _SuppliesStepBody.

**Postup:** Prázdný konstruktor.

**Vedlejší účinky:** Pouze widgetová konstrukce.

**Chyby a meze:** Nemá DI lookup nebo validaci serverového stavu.

**Volající a návaznosti:** SuppliesStep.build.

**Čas a souběh:** Asynchronní načtení začne až initState.

<a id="symbol-655afd5c2923b3e7"></a>

## _SuppliesStepBody.createState

`SYMBOL-655afd5c2923b3e7` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 39–40

```dart
@override
  State<_SuppliesStepBody> createState()
```

**Účel:** Vytvoří stav přehledu zásob průvodce.

**Vstupy:** Widget instance.

**Výstup:** Nový _SuppliesStepBodyState.

**Postup:** Pole items=[] a loading=true.

**Vedlejší účinky:** UI state v paměti.

**Chyby a meze:** Nevytváří placeholder zásobu nebo nový serverový řádek.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Každá nová State instance provede vlastní první _load.

<a id="symbol-0f3cd9ad2b69dad2"></a>

## _SuppliesStepBodyState

`SYMBOL-0f3cd9ad2b69dad2` · class · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 43–173

```dart
class _SuppliesStepBodyState
```

**Účel:** Drží seznam průvodce a obsluhuje dvě nabídky naskladnění.

**Vstupy:** items=[],loading=true; DI repository a WizardCubit dostupné přes context.

**Výstup:** Spinner,empty text nebo seznam s tlačítky.

**Postup:** Load získá list; addSensor/addInsulin otevřou společný prompt a po true provedou list znovu.

**Vedlejší účinky:** HTTP list/create v callees; vlastní mirror se zde nezapisuje.

**Chyby a meze:** Nemá samostatný error stav, serializaci modalů, account generation nebo watching zásob. Chyba počátečního GET může vypadat jako empty.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Přidání senzoru navrhne pro `syai` štítek „Syai Tag“ (pro libre2 „FreeStyle Libre 2“).

**Volající a návaznosti:** _SuppliesStepBody.createState.

**Čas a souběh:** Není timer ani automatický refresh při změně sensorType; hodnotu čte konkrétní click.

<a id="symbol-4e93a2bece3cb5ce"></a>

## _SuppliesStepBodyState.initState

`SYMBOL-4e93a2bece3cb5ce` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 47–51

```dart
@override
  void initState()
```

**Účel:** Načte počáteční zásoby průvodce.

**Vstupy:** Počáteční State.

**Výstup:** void.

**Postup:** super.initState a _load bez await.

**Vedlejší účinky:** Zahájení GET přes DI repository.

**Chyby a meze:** Vlastní _load chyby catchuje a loguje; init nečeká na seznam.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Do dokončení drží loading=true a nezobrazí add tlačítka.

<a id="symbol-8d1e79578a3b785d"></a>

## _SuppliesStepBodyState._load

`SYMBOL-8d1e79578a3b785d` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 53–66

```dart
Future<void> _load()
```

**Účel:** Získá aktuální serverový seznam pro průvodce.

**Vstupy:** SuppliesRepository z DI a mounted State.

**Výstup:** Future\<void>; items/loading nebo pouze loading po chybě.

**Postup:** Try await list; při mounted dvě přiřazení. Catch debugPrint a mounted loading=false.

**Vedlejší účinky:** GET; žádné saveMirror nebo checkAndNotify.

**Chyby a meze:** Ne-listový response [] i selhání mohou vést na stejné empty UI. Catch nevymaže staré items.

**Volající a návaznosti:** Init a po true výsledku obou naskladňovacích modalů.

**Čas a souběh:** Při dalších voláních nenastaví loading=true; bez request/account epoch. Po dispose může I/O pokračovat, commit je guarded.

<a id="symbol-94cbe730bf5d0220"></a>

## _SuppliesStepBodyState._load.@setState:1

`SYMBOL-94cbe730bf5d0220` · callback · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 57–60

```dart
()
```

Stabilní role: `suppliesFlow.wizard.load.commit`.

**Účel:** Převezme seznam zásob a ukončí počáteční čekání.

**Vstupy:** Zachycené items.

**Výstup:** void;_items=items,_loading=false.

**Postup:** Dvě přiřazení po mounted guardu.

**Vedlejší účinky:** UI rebuild.

**Chyby a meze:** Nekontroluje stále stejný účet nebo pořadí odpovědi.

**Volající a návaznosti:** Úspěšná větev _load.

**Čas a souběh:** Bez load epoch, poslední dokončení může vyhrát.

<a id="symbol-8e35ca8f20abba16"></a>

## _SuppliesStepBodyState._load.@setState:2

`SYMBOL-8e35ca8f20abba16` · callback · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 64–64

```dart
()
```

Stabilní role: `suppliesFlow.wizard.load.finishFailed`.

**Účel:** Ukončí spinner po chybě listu průvodce.

**Vstupy:** loading field.

**Výstup:** false.

**Postup:** Pouze _loading=false.

**Vedlejší účinky:** UI rebuild.

**Chyby a meze:** Error text se neukládá; při počátečním [] se vykreslí empty popisek místo vysvětlení selhání.

**Volající a návaznosti:** Catch _load při mounted.

**Čas a souběh:** Nemaže seznam dřívějšího úspěchu.

<a id="symbol-7006dd301f3a3cc6"></a>

## _SuppliesStepBodyState._addSensor

`SYMBOL-7006dd301f3a3cc6` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 68–83

```dart
Future<void> _addSensor()
```

**Účel:** Předá výzvě vlastní senzorové předvolby průvodce.

**Vstupy:** Aktuální WizardCubit.state.sensorType při stisku.

**Výstup:** Future\<void>; případně reload po true.

**Postup:** Přesně libre2→suggestedLabel FreeStyle Libre 2, syai→Syai Tag, jinak null; vždy kind sensor a daysPerItem14. Await prompt; created true→_load.

**Vedlejší účinky:** Modal a jeho případné create, poté GET.

**Chyby a meze:** Dexcom ani konkrétní Libre Plus model zde nedostanou modelový default automaticky. Nemá catch modal erroru nebo busy guard.

**Volající a návaznosti:** Tlačítko wizardV2SuppliesAddSensor.

**Čas a souběh:** Po návratu není nový mounted test před _load I/O; jeho commity hlídají mounted. Volba typu se nečte znovu po await.

<a id="symbol-d107fcef8dcf67b7"></a>

## _SuppliesStepBodyState._addInsulin

`SYMBOL-d107fcef8dcf67b7` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 85–92

```dart
Future<void> _addInsulin()
```

**Účel:** Otevře naskladnění inzulínu z průvodce.

**Vstupy:** Context; bez předaného labelu či insulinType.

**Výstup:** Future\<void>; při true znovu list.

**Postup:** kind insulin,unitsPerItem300; await prompt a created→_load.

**Vedlejší účinky:** Modal a případný POST, potom GET.

**Chyby a meze:** Neodhadne typ podle existujícího pera; prompt může začít bez vybraného typu. Číslo 300 je vlastní UI default.

**Volající a návaznosti:** Druhé tlačítko wizardV2SuppliesInsulin.

**Čas a souběh:** Bez modal busy nebo vlastní kontroly účtu; false výsledek nevykoná reload.

<a id="symbol-afbbf38c27fa9a12"></a>

## _SuppliesStepBodyState._fmtQty

`SYMBOL-afbbf38c27fa9a12` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 94–99

```dart
String _fmtQty(dynamic q)
```

**Účel:** Formátuje raw množství v seznamu průvodce.

**Vstupy:** dynamic q.

**Výstup:** String:celé num fixed 0,jiné num toString,ostatní interpolace nebo -.

**Postup:** Test q is num; rovnost roundToDouble rozhodne o .0; nečíselný vstup se jen zobrazí.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Není numerická validace ani locale formatter; non-num nezakáže a null se liší od 0.

**Volající a návaznosti:** Map callback build pro trailing množství.

**Čas a souběh:** Nemění serverový údaj ani načítací okno.

<a id="symbol-bf59efdab6d12442"></a>

## _SuppliesStepBodyState.build

`SYMBOL-bf59efdab6d12442` · method · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 101–172

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí seznam zásob a dvě přidávací akce.

**Vstupy:** l10n,Theme,loading a items.

**Výstup:** Column s titulkem,edukací,spinnerem nebo seznamem/empty a tlačítky.

**Postup:** Loading větev schová ostatní obsah; jinak empty text nebo items.map a vždy add sensor/insulin.

**Vedlejší účinky:** UI; data se mění až v předaných metodách.

**Chyby a meze:** Nemá samostatný failed text ani row edit/delete, bez low badge a computed výdrže. Raw label cast může hodit.

**Volající a návaznosti:** Flutter pro vlastní tělo průvodce.

**Čas a souběh:** Opakované load nemění loading na true, takže add akce mohou zůstat aktivní během nového GET.

<a id="symbol-c773a2090b73f3e3"></a>

## _SuppliesStepBodyState.build.@map:1

`SYMBOL-c773a2090b73f3e3` · callback · `mobile/lib/presentation/pages/wizard/v2/steps/supplies_step.dart` řádky 132–148

```dart
(it)
```

Stabilní role: `suppliesFlow.wizard.render.item`.

**Účel:** Vykreslí jednu mapu zásoby v průvodci.

**Vstupy:** Raw it a l10n.

**Výstup:** Card/ListTile s ikonou,label a _fmtQty.

**Postup:** Sensor jen přesné kind; label bere String? bez trim, pouze null má generic fallback; quantity formatter pro trailing.

**Vedlejší účinky:** Jen widget, bez navigace nebo mutace.

**Chyby a meze:** Prázdný label zůstává prázdný, na rozdíl od statistické karty. Nevyhodnocuje is_low nebo days_left.

**Volající a návaznosti:** items.map v build.

**Čas a souběh:** Pořadí zachová list response; žádný místní sort nebo filtr druhu.
