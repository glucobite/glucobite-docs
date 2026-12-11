# Zdroje dat — model, klient a nápověda

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/wearable-zdroje.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Celých 24 symbolů tří modulů, 71 izolovaných kontrol. [Pravidla zdrojů](../../technika/wearable-zdroje.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md).

## `mobile/lib/data/models/data_source.dart` — celý modul

<a id="symbol-4054f51030776b49"></a>

### `DataSourceIntent`

Identita `SYMBOL-4054f51030776b49`.

```dart
enum DataSourceIntent
```

Výčet deklarovaného záměru use, dontUse a pause s drátovými hodnotami use, dont_use a pause.

**Účinky, chyby a čas:** Nejde o stav připojení, oprávnění ani prioritu výběru denní hodnoty.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-7b48ac3e199bb107"></a>

### `DataSourceIntent.new`

Identita `SYMBOL-7b48ac3e199bb107`.

```dart
const DataSourceIntent(this.wire)
```

Naváže na položku výčtu přesný text wire.

**Účinky, chyby a čas:** Text se používá v částečném PUT; konstruktor nic neukládá.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-e0e556b4b0f84ed2"></a>

### `DataSourceIntent.fromWire`

Identita `SYMBOL-e0e556b4b0f84ed2`.

```dart
/// `null` = uživatel se zatím nevyjádřil (server posílá `null`) NEBO novější
  /// server poslal hodnotu, kterou tahle verze appky nezná. Obojí se v UI
  /// ukazuje jako „nevybráno" — ⛔ nikdy se z toho nedomýšlí `use`.
  static DataSourceIntent? fromWire(Object? raw)
```

Vrátí známý záměr pouze pro přesnou řetězcovou shodu.

**Účinky, chyby a čas:** Null, číslo, neznámý text, velká písmena nebo mezery navíc vrací null. Nevymýšlí use.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-2378432c1f4f4b55"></a>

### `DataSourceState`

Identita `SYMBOL-2378432c1f4f4b55`.

```dart
enum DataSourceState
```

Výčet sedmi známých serverových stavů a bezpečné unknown.

**Účinky, chyby a čas:** Mobil sám nepočítá čerstvost dat; zobrazuje klasifikaci serveru.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-c668eef6a387032c"></a>

### `DataSourceState.fromWire`

Identita `SYMBOL-c668eef6a387032c`.

```dart
static DataSourceState fromWire(Object? raw)
```

Mapuje ok, stale, never_arrived, pending, not_connected, not_used a paused na položky výčtu.

**Účinky, chyby a čas:** Každý jiný vstup včetně null skončí unknown.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-fca1d0e532970e8a"></a>

### `DataSourceReceivingNotice`

Identita `SYMBOL-fca1d0e532970e8a`.

```dart
enum DataSourceReceivingNotice
```

Rozlišuje žádnou informaci, příjem dat při nepoužívání a příjem během pauzy.

**Účinky, chyby a čas:** Je to informativní sdělení; samo nemění záměr ani znovu nezapíná hlídání.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-2c254f97bf395fb2"></a>

### `DataSourceReceivingNotice.forSource`

Identita `SYMBOL-2c254f97bf395fb2`.

```dart
/// ⛔ Blok se kreslí JEN když server výslovně řekl `receiving_anyway=true`
  /// A ZÁROVEŇ appka rozumí záměru (`dont_use` / `pause`). `use` nebo `null`
  /// (nevyjádřil se / neznámá hodnota) ⇒ [none] — nemá smysl říkat „chodí
  /// data, ale máte to vypnuté", když nevíme, že to je vypnuté.
  static DataSourceReceivingNotice forSource(DataSource s)
```

Vrátí whileNotUsed nebo whilePaused jen při receivingAnyway=true a odpovídajícím známém záměru.

**Účinky, chyby a čas:** Při use/null nebo false příznaku vrací none. Proto optimistické Zapnout skryje sdělení bez smazání serverového faktu.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-7ba572adbe67ff17"></a>

### `DataSource`

Identita `SYMBOL-7ba572adbe67ff17`.

```dart
class DataSource
```

Neměnný model jednoho serverového zdroje s klíčem, názvem, záměrem, stavem, připojením, časovými kotvami a nápovědou.

**Účinky, chyby a čas:** Connected je trojstav true/false/null; receivingAnyway je bool s výchozí false. Since označuje počátek připojení, lastDataAt poslední doručená data.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-48182f00e8bb20d4"></a>

### `DataSource.new`

Identita `SYMBOL-48182f00e8bb20d4`.

```dart
const DataSource({
    required this.key,
    required this.label,
    required this.state,
    this.intent,
    this.setBy,
    this.updatedAt,
    this.connected,
    this.since,
    this.lastDataAt,
    this.hint,
    this.hintKey,
    this.receivingAnyway = false,
  })
```

Sestaví model; vyžaduje key, label a state, ostatní metadata mohou chybět.

**Účinky, chyby a čas:** Přímý konstruktor neprovádí trim ani validaci; tu poskytuje fromJson pouze v definovaném rozsahu.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-8749d3aaa7998a06"></a>

### `DataSource.receivingNotice`

Identita `SYMBOL-8749d3aaa7998a06`.

```dart
/// Který text „paradoxu" ukázat (viz [DataSourceReceivingNotice]).
  DataSourceReceivingNotice get receivingNotice
```

Odvodí druh informativního sdělení přes forSource(this).

**Účinky, chyby a čas:** Nemění receivingAnyway ani uložený záměr.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-6ff8443f21974ec2"></a>

### `DataSource._parseDate`

Identita `SYMBOL-6ff8443f21974ec2`.

```dart
/// Server posílá ISO 8601 v UTC; do UI patří místní čas (stejně jako
  /// `GarminDevice._parse` v `garmin_pair_api_client.dart`).
  static DateTime? _parseDate(Object? value)
```

Pro neprázdný text zkusí DateTime.tryParse a převede nalezený okamžik do místního času.

**Účinky, chyby a čas:** Jiný typ, prázdný nebo neparsovatelný vstup vrací null. Text se kontroluje trimem na prázdnost, samotné parsování dostane původní text.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-cfe66f914fc5418a"></a>

### `DataSource.fromJson`

Identita `SYMBOL-cfe66f914fc5418a`.

```dart
/// ⭐ Tolerantní parsování: žádné pole kromě `key` nesmí shodit celý
  /// seznam. Chybějící `label` se nahradí klíčem, ať uživatel aspoň vidí,
  /// o který zdroj jde.
  factory DataSource.fromJson(Map<String, dynamic> json)
```

Ořízne key a neprázdný label; chybějící label nahradí klíčem. Parsuje záměr/stav, tři časy a nepovinné texty.

**Účinky, chyby a čas:** Connected přijme pouze bool, receivingAnyway pouze hodnotu ==true. Hint/hint_key ořízne a prázdné zruší; set_by vezme jen řetězec bez trimu. Neznámé pole ignoruje. Prázdný key sám ještě nevyhazuje.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-e948d4ccab30d286"></a>

### `DataSource.copyWithIntent`

Identita `SYMBOL-e948d4ccab30d286`.

```dart
/// Kopie s jinou volbou — pro optimistický zápis v UI (a jeho vrácení).
  ///
  /// ⭐ `receivingAnyway` se KOPÍRUJE beze změny (je to serverový fakt, appka
  /// ho ani nevymýšlí, ani nemaže). Že po optimistickém „Zapnout" blok
  /// zmizí, zajišťuje [DataSourceReceivingNotice.forSource] — pro `use`
  /// vrací `none` bez ohledu na příznak. 🪤 Kdyby se tu příznak shazoval na
  /// `false`, vrácení po chybě PUT (`_replaceIntent` volá `copyWithIntent`
  /// na už změněné kopii) by blok ztratilo, ačkoli ho server poslal.
  DataSource copyWithIntent(DataSourceIntent? intent)
```

Vrátí kopii s novým záměrem včetně možnosti explicitně nastavit null.

**Účinky, chyby a čas:** Všechna ostatní pole včetně receivingAnyway zachová; při návratu po neúspěšném PUT se tak obnoví i správný informativní blok.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-8874a14ac7ef546f"></a>

### `DataSource.listFromResponse`

Identita `SYMBOL-8874a14ac7ef546f`.

```dart
/// Rozparsuje pole `sources` z odpovědi GET i PUT (mají stejný tvar).
  /// Řádky bez `key` se ZAHODÍ — bez klíče se nedají ani zobrazit, ani
  /// zapsat, a shodit kvůli nim celý seznam by bylo horší.
  static List<DataSource> listFromResponse(Map<String, dynamic>? json)
```

Z pole sources vytvoří seznam modelů v serverovém pořadí.

**Účinky, chyby a čas:** Chybějící nebo ne-list sources vrací prázdno. Přeskakuje položky jiného typu než Map a prázdné klíče. Nededuplikuje a neřadí. Mapy castuje na String klíče; nejde o univerzální validátor libovolných Dart objektů mimo běžný JSON.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

## `mobile/lib/data/remote/data_sources_api_client.dart` — celý modul

<a id="symbol-08fed503e428d573"></a>

### `DataSourcesApiClient`

Identita `SYMBOL-08fed503e428d573`.

```dart
class DataSourcesApiClient
```

Autentizovanému Dio předanému zvenku zadává GET/PUT seznamu zdrojů a vede vedlejší cache záměrů.

**Účinky, chyby a čas:** Pořadí požadavků je statické přes instance v jednom isolate. Síťové chyby předá, chyby zápisu cache potlačí. Neřeší sám autorizaci serveru.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-e88fd15e7a919f9f"></a>

### `DataSourcesApiClient.new`

Identita `SYMBOL-e88fd15e7a919f9f`.

```dart
DataSourcesApiClient({required this.dio})
```

Uloží předaný Dio klient.

**Účinky, chyby a čas:** Nezahájí síť, nenačte cache a nevynuluje společné pořadí požadavků.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-a0f59a305ea3c859"></a>

### `DataSourcesApiClient.fetchDataSources`

Identita `SYMBOL-a0f59a305ea3c859`.

```dart
/// Načte seznam zdrojů. Po úspěchu aktualizuje lokální cache záměrů
  /// ([PrefKeys.dataSourceIntentsCache]) — viz [cacheIntents].
  ///
  /// Hází (DioException apod.) — obrazovka to má ukázat jako „chyba načtení
  /// + Zkusit znovu", ⛔ ne mlčky prázdný seznam (to by vypadalo jako „nemáš
  /// žádné zdroje", což není pravda).
  Future<List<DataSource>> fetchDataSources()
```

Přečte předchozí ID účtu, zvýší pořadí a provede GET /api/v1/data-sources. Rozparsuje sources.

**Účinky, chyby a čas:** Do cache zapisuje pouze pokud od té doby nezačal novější požadavek. Celý rozparsovaný seznam však vždy vrátí volajícímu, i když už je starší nebo cache odmítla jiný účet. Tato ochrana cache proto není kompletní ochrana UI.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-a3143fc956d25709"></a>

### `DataSourcesApiClient.mergeResponseForKeys`

Identita `SYMBOL-a3143fc956d25709`.

```dart
/// ⭐ HUB02: z odpovědi PUT převezme JEN [keys] (odeslané klíče); ostatní
  /// řádky nechá tak, jak jsou v [current] (mohou nést novější, ještě
  /// nepotvrzenou změnu jiného řádku). Pořadí a řádky bere z [current];
  /// řádek z odpovědi, který v [current] chybí, se přidá na konec (server
  /// je registr). Prázdné [current] ⇒ celá odpověď.
  static List<DataSource> mergeResponseForKeys(
    List<DataSource> current,
    List<DataSource> response,
    Set<String> keys,
  )
```

V aktuálním seznamu nahradí odpovědí pouze požadované klíče a zachová pořadí. Nové serverové klíče připojí na konec.

**Účinky, chyby a čas:** Prázdný current vrátí celou response. Neznámé klíče připojuje bez omezení keys; known se uvnitř přidávání nedoplňuje, tedy nededuplikuje nově duplicitní odpověď. Pro existující duplicity v response mapě má poslední shoda přednost.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-db1a7fa7ff174d33"></a>

### `DataSourcesApiClient._ktoJePrihlasen`

Identita `SYMBOL-db1a7fa7ff174d33`.

```dart
/// Id právě přihlášeného účtu, nebo `null` když se nedá zjistit.
  /// ⚠️ ⛔ Nikdy nehází — je to jen podklad pro kontrolu, ⛔ ne brána.
  static Future<int?> _ktoJePrihlasen()
```

Pokusí se získat uložené ID přes novou instanci AccountScope.

**Účinky, chyby a čas:** Případnou výjimku potlačí do null. Výsledek slouží pro kontrolu cache, sám přenos nezakazuje.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-2e203f77f7e1cf85"></a>

### `DataSourcesApiClient.setIntents`

Identita `SYMBOL-2e203f77f7e1cf85`.

```dart
/// Zapíše ZMĚNĚNÉ záměry. [changes] = `{key: intent}` s drátovými hodnotami
  /// (`use` · `dont_use` · `pause`), např. `{'oura': 'pause'}`.
  ///
  /// ⭐ ČÁSTEČNÝ ZÁPIS — posílají se JEN klíče z [changes].
  /// 🪤 ⛔ NIKDY neposílat celý seznam jako blob. Přesně tak už v tomhle
  ///    projektu starší APK přepsalo nastavení, o kterém nevědělo, a resetovalo
  ///    prahy alarmů na defaulty (M3-003). Server tenhle endpoint slučuje po
  ///    klíčích, takže co nepošleme, zůstane, jak je.
  ///
  /// `set_by` se NEPOSÍLÁ — server doplní `user` (jen průvodce posílá
  /// `wizard`, a ten tenhle klient nepoužívá).
  ///
  /// Vrací celý seznam ve STEJNÉM tvaru jako GET (server ho po zápisu vrací
  /// znovu), takže UI může nahradit svůj stav serverovou pravdou. Neznámý
  /// klíč nebo intent → 422, které se propustí volajícímu.
  Future<List<DataSource>> setIntents(Map<String, String> changes)
```

Prázdné changes převede na GET; jinak pošle PUT pouze s dvojicemi key/intent ze změněné mapy.

**Účinky, chyby a čas:** Neposílá set_by. Novější požadavek uloží celou odpověď do cache, předběhnutý starší PUT jen své klíče. Vrací celý rozparsovaný seznam. Stejný klíč z více souběžných volání tato strategie sama neochrání před starší odpovědí; běžné UI blokuje již ukládaný řádek.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-c8a6197897d092a5"></a>

### `DataSourcesApiClient.cacheIntents`

Identita `SYMBOL-c8a6197897d092a5`.

```dart
/// Uloží mapu `{key: intent}` do SharedPreferences.
  ///
  /// ⭐ K ČEMU: background isolát si tím umí odfiltrovat zdroje, které uživatel
  ///    nepoužívá, i BEZ SÍTĚ. Je to DRUHÁ OBRANA, ⛔ ne primární pravda —
  ///    primární pravda je server.
  ///
  /// 🪤 SharedPreferences jsou v tomhle projektu per-PROCES a commitují CELOU
  ///    mapu — zápis z jiného procesu by přepsal sdílený stav. Proto se zapisuje
  ///    JEN TENHLE JEDEN KLÍČ (jako jeden JSON řetězec) a ⛔ nikdy se nesahá na
  ///    žádný jiný klíč ani se nepřepisuje celá mapa.
  ///
  /// Selhání zápisu se jen zaloguje — cache je vedlejší produkt, ⛔ nesmí
  /// shodit úspěšný GET/PUT.
  /// 🔴 AUD-06 (16. 9. 2026) — [ucetPredPozadavkem]: id účtu, kterému ta
  /// odpověď patří.
  ///
  /// ## Co se opravuje
  ///
  /// Zápis do cache probíhal **hned po `await dio.get(...)`** ⛔ bez kontroly,
  /// komu ta odpověď patří. Mezitím se ale uživatel mohl odhlásit a přihlásit
  /// jako někdo jiný ⇒ **pozdní odpověď účtu A přepsala záměry účtu B**.
  /// `WearableIntentCache.clear()` čeká jen na `_inFlight` reload z prefs,
  /// ⛔ ne na běžící HTTP požadavek.
  ///
  /// ⭐⭐ ALARMŮ SE TO NETÝKÁ — kód to garantuje na třech místech
  /// (`wearable_intent_gate.dart`, `pref_keys.dart`, hlavička tohohle
  /// souboru): hypo cesta tenhle klíč ⛔ nikdy nečte. Dopad byla **skrytá
  /// karta Garminu** a potlačená dohledová upozornění.
  ///
  /// ## Kdy se zápis ODMÍTNE
  ///
  /// ⭐ **Jen při PROKÁZANÉ neshodě** — obě id známe a liší se.
  /// ⛔ Když se účet nedá zjistit (před ani po), zapisuje se jako dřív:
  /// ⭐⭐ *Trest patří jen k prokázanému provinění* — a odmítat zápis při
  /// každém zaškobrtnutí prefs by featuru tiše vypnulo.
  ///
  /// ⚠️ [ucetPredPozadavkem] `null` ⇒ kontrola se ⛔ nedělá vůbec (tak volají
  /// testy a starší kód).
  ///
  /// ⭐ HUB02 — [jenKlice]: `null` = celý seznam (jako dřív). Jinak se do
  /// stávající cache promítnou JEN tyhle klíče (záměr `null` = klíč z cache
  /// pryč = „nevyjádřil se"); ostatní zůstanou, jak jsou.
  @visibleForTesting
  static Future<void> cacheIntents(
    List<DataSource> sources, {
    int? ucetPredPozadavkem,
    Set<String>? jenKlice,
  })
```

Uloží JSON mapu záměrů do jediného preference klíče data_source_intents_cache.

**Účinky, chyby a čas:** Při známém předchozím i současném rozdílném ID odmítne zápis; neznámé ID jej neblokuje. Bez jenKlice přepíše celou mapu nenulovými záměry. S jenKlice sloučí pouze odpovídající vrácené řádky, null záměr odstraní klíč. Výjimku čtení nebo zápisu potlačí; bool setString nekontroluje.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-82b20c593c71c08c"></a>

### `DataSourcesApiClient.readCachedIntents`

Identita `SYMBOL-82b20c593c71c08c`.

```dart
/// Přečte cache záměrů (`{key: intent}`), typicky z background isolátu.
  ///
  /// ⚠️ Prázdná mapa znamená „nevíme" (nikdy nestaženo / poškozený JSON),
  ///    ⛔ NE „uživatel nic nepoužívá". Volající, který podle toho filtruje,
  ///    musí při prázdné mapě propustit vše (fail-open) — je to druhá obrana,
  ///    ne brána.
  ///
  /// ⭐ SJEDNOCENO s `WearableIntentCache.parseIntents` (2026-09): hodnota,
  ///    která není známý záměr (`use` · `dont_use` · `pause` dle
  ///    [DataSourceIntent.fromWire]), se u TOHO klíče vynechá = „nevyjádřil
  ///    se"; zbytek mapy se čte dál. Je to tolerantnější (jeden podivný
  ///    záznam nezahodí celou cache) i bezpečnější (filtrovat smí jen
  ///    prokazatelně známé `dont_use`/`pause`, nikdy hodnota, které
  ///    nerozumíme). Detailní zdůvodnění: `WearableIntent.normalize`
  ///    v `presentation/widgets/wearable_intent_gate.dart`.
  static Map<String, String> readCachedIntents(SharedPreferences prefs)
```

Rozparsuje uloženou JSON mapu a ponechá jen neprázdné String klíče a známé přesné záměry.

**Účinky, chyby a čas:** Chybějící/prázdný text, ne-map JSON nebo chyba JSON vrací prázdnou mapu, která znamená nevíme. Prvotní prefs.getString je před try: jeho vlastní výjimku tato metoda nepotlačí. Klíče netrimuje.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

## `mobile/lib/presentation/pages/health/data_source_hint_l10n.dart` — celý modul

<a id="symbol-d21bfc8608c6a655"></a>

### `localizedDataSourceHint`

Identita `SYMBOL-d21bfc8608c6a655`.

```dart
/// Přeložená rada pro [hintKey], nebo `null`, když klíč neznáme.
///
/// Čistá funkce — testovatelná bez widgetů (`AppLocalizationsSk()` apod.).
/// ⛔ Žádný default „něco" — neznámý klíč MUSÍ vrátit `null`, ať volající
/// spadne na serverovou větu a ne na text jiného zdroje.
String? localizedDataSourceHint(AppLocalizations l10n, String? hintKey)
```

Pro tři známé klíče oura_open_app, garmin_check_widget a health_connect_pull_refresh vrátí odpovídající lokalizovanou radu.

**Účinky, chyby a čas:** Neznámý/null klíč vrací null, ne klíč samotný nebo univerzální náhradní radu.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.

<a id="symbol-727533363dde3e86"></a>

### `effectiveDataSourceHint`

Identita `SYMBOL-727533363dde3e86`.

```dart
/// Text, který se uživateli OPRAVDU ukáže: přeložený klíč, jinak serverová
/// věta, jinak `null` (nic nekreslit). Viz hlavička souboru.
String? effectiveDataSourceHint(AppLocalizations l10n, DataSource src)
```

Upřednostní známou neprázdnou lokalizovanou radu, jinak vrátí src.hint.

**Účinky, chyby a čas:** Samotná funkce fallback znovu netrimuje; u modelu z JSON je už normalizovaný. Bez rady vrací null a UI nemá vykreslit tlačítko/prázdný dialog.

**Návaznosti a ověření:** Původní celé tělo bylo součástí dokumentačního ověření se 71 kontrolami modelu, klienta a nápovědy s náhradním Dio/preferences/identitou a symbolickou lokalizací. Nejde o skutečný síťový přenos nebo widget.
