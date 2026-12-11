# Reference přímého rescue HTTP rozhraní

[Technický kontrakt](../../technika/lecba-hypo-http.md) · [Sdílená cache](proaktivni-klient-cache.md)

Celý 136řádkový modul:12původních deklarací,2třídy,3konstruktory,4metody,1lokální funkce a2callbacky. Původní signatury zůstávají v JSON, zobrazený prototyp pouze vynechává komentáře/anotace. Source-only,0nových app/SQL/klinických případů; cache 9dřívějších významů se nepřidává znovu.

<a id="symbol-65cfbcfce1954590"></a>

## `RescueService`

**ID:** `SYMBOL-65cfbcfce1954590` · **Druh:** `class` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:7–104` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
class RescueService
```

**Účel:** Poskytuje přímé HTTP CRUD a cachované čtení léčby ve starším podmnožinovém transportním tvaru.

**Vstupy:** Injected Dio; čas, nullable unitType/amount/note nebo serverové id.

**Výstup:** RescueResponse nebo seznam; DELETE void. Model má pouze 7 polí, bez novější gramáže/source/tombstone/idempotence polí.

**Postup:** POST/PATCH/DELETE deleguje přímo na endpoint; list používá AsyncTtlCache30s a parsuje každý řádek. Klinický výpočet ani místní DAO zápis neprovádí.

**Vedlejší účinky:** HTTP; POST loguje celé response.data přes dev.log; list mění sdílenou cache v callee.

**Chyby a meze:** Nemá vlastní catch/validaci/timeout/CAS/generační guard ani invalidaci list cache po změně. Komentář NIKDY gramy neznamená typovou validaci textu unitType. Zdejší API model není celé současné rescue serverové schéma.

**Návaznosti:** Aktuální nalezený app caller je dashboard._loadRescueEvents:3165–3177. UI dialog zapisuje lokálně přesDAO/Sync; cílené hledání nenašlo produkční volání log/update/delete tohoto wrapperu.

**Čas a souběh:** List sdílí cache podle textového key v jednom isolate/generaci, ne podle instance Dio. Původní čekatel není samotnou cache po změně generace zrušen.

<a id="symbol-e4b1ede6ab75336f"></a>

## `RescueService.new`

**ID:** `SYMBOL-e4b1ede6ab75336f` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:18–18` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
RescueService({required Dio dio}) : _dio = dio
```

**Účel:** Připojí dodané Dio k přímému rescue HTTP rozhraní.

**Vstupy:** Required Dio dio.

**Výstup:** Nový RescueService s final _dio.

**Postup:** Inicializační přiřazení, bez dalších operací.

**Vedlejší účinky:** Jen konstrukce bez HTTP.

**Chyby a meze:** Samo nenastaví autentizaci, baseURL, timeout ani lokální úložiště.

**Návaznosti:** Dashboard3167 vytváří ad-hoc instanci se sdíleným getIt\<ApiClient>().dio.

**Čas a souběh:** Cache je statická v jiném helperu; nová instance ji nevynuluje.

<a id="symbol-82bd8ef5ce161c3a"></a>

## `RescueService.logRescue`

**ID:** `SYMBOL-82bd8ef5ce161c3a` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:20–46` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
Future<RescueResponse> logRescue({
    DateTime? timestamp,
    String? unitType,
    double? amount,
    String? note,
  })
```

**Účel:** Odešle přímý POST staršího tvaru léčby bez místního offline zápisu.

**Vstupy:** Nullable DateTime timestamp, String unitType, double amount, String note; amount podle jednotky dodané callerem.

**Výstup:** Future\<RescueResponse> po parsování nenull response.data.

**Postup:** Do mapy přidá jen nenull timestamp/unit/amount; note jen nenull a neprázdnou. Timestamp serializuje toIso8601String bez toUtc. POST /api/v1/rescue/log, log response.data, fromJson.

**Vedlejší účinky:** HTTP POST a dev.log celé odpovědi; žádná DAO/fronta/idempotencykey v tomto těle.

**Chyby a meze:** ChybyHTTP/nullassert/casty propadnou; chybějící timestamp sám nedosadí now, pouze jej nepošle. Nevaliduje rozsahy/finite/délku note ani unit tokeny; whitespace note je neprázdná. Neinvaliduje cache.

**Návaznosti:** Cílené mobile/lib invocation hledání nenašlo aktuální UI volání; rescue_dialog má jiný lokální zápis.

**Čas a souběh:** Bez vlastní persistované identity požadavku nebo celkové časové mezery; timeouty řídí předané Dio.

<a id="symbol-bcf5f5e93470eb59"></a>

## `RescueService.listRescue`

**ID:** `SYMBOL-bcf5f5e93470eb59` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:48–77` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
Future<List<RescueResponse>> listRescue({
    DateTime? startDate,
    DateTime? endDate,
  })
```

**Účel:** Vrátí sdílené cachované nebo nově načtené serverové události pro volitelné období.

**Vstupy:** Nullable startDate/endDate; předané Dio a statická AsyncTtlCache.

**Výstup:** Future<List\<RescueResponse>>; sdílený Future pro stejný key v platném cache záznamu.

**Postup:** Složí rescue:list:bucket(start):bucket(end), předá run TTL30s a fetch callback. Fetch vytvoří ISO query bez UTC normalizace a GET/list parsování.

**Vedlejší účinky:** HTTP pouze při cache miss; jinak práce se sdíleným Future/listem.

**Chyby a meze:** Bucket není jednoznačné kódování všech dat; záměrné ignorování sekund i nechtěné konkatenace jsou odlišné meze. Key neobsahuje Dio/server/účet; generaci posuzuje callee. Chyba kteréhokoli řádku odmítne celý Future. CRUD neinvaliduje cache.

**Návaznosti:** Dashboard3169 pro období now−3dny až now, s catch/mounted na návratu; jiné přímé app callery nebyly cíleně nalezeny.

**Čas a souběh:** TTL měří callee od vytvoření záznamu, přísně<30s; po expiraci může běžet nový request i vedle starého. Změna generace zabrání novému reuse, neukončuje původní Future čekatele.

<a id="symbol-cd4d421a0f8a6962"></a>

## `RescueService.listRescue.bucket`

**ID:** `SYMBOL-cd4d421a0f8a6962` · **Druh:** `function` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:57–59` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
String bucket(DateTime? d)
```

**Účel:** Vytvoří textovou část cache klíče z nullable data s minutovou přesností polí.

**Vstupy:** DateTime? d.

**Výstup:** Pomlčka pro null; jinak konkatenace UTCyear a ostatních původních month/day/hour/minute bez oddělovačů či paddingu.

**Postup:** Pouze year bere d.toUtc().year; ostatní pole z d. Sekundy/milisekundy/pásmo do klíče nedává.

**Vedlejší účinky:** Pouze String, bez změny času nebo HTTP.

**Chyby a meze:** Není normalizovaný ISO/minute epoch klíč. Různá platná data mohou dát stejnou konkatenaci; UTC rok se navíc může lišit od původních kalendářních polí. Nelze to popsat jako jednoznačné zaokrouhlení celého času na UTCminuty.

**Návaznosti:** listRescue pro startDate i endDate.

**Čas a souběh:** Synchronní lokální funkce, není callback nebo samostatná aplikační událost.

<a id="symbol-96d9f23c30adbb3b"></a>

## `RescueService.listRescue.@run:1`

**ID:** `SYMBOL-96d9f23c30adbb3b` · **Druh:** `callback` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:62–76` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
()
```

**Role callbacku:** `rescue.http.fetchList`.

**Účel:** Provádí skutečný GET a parsování pouze při rozhodnutí cache spustit fetch.

**Vstupy:** Uzavřené nullable startDate/endDate a _dio.

**Výstup:** Future<List\<RescueResponse>> z celé odpovědi.

**Postup:** Sestaví String query ISO pro přítomné hranice; prázdná mapa=>null params. await GET<List\<dynamic>> /api/v1/rescue/list; response.data as List, map fromJson, toList.

**Vedlejší účinky:** HTTP GET a alokace výsledků; cache jej uloží samostatně.

**Chyby a meze:** Nemá catch/null fallback/paginaci ani include_deleted argument. Nesprávná data/mapa/typ v jednom řádku selže pro celou odpověď. Odpověď neověří proti generačnímu snapshotu zde.

**Návaznosti:** AsyncTtlCache.run jako fetch closure.

**Čas a souběh:** ISO query zachovává formu dodaného DateTime; není odvozena z bucketu a může se lišit i při stejném key.

<a id="symbol-ae02d552e358c614"></a>

## `RescueService.listRescue.@run:1.@map:1`

**ID:** `SYMBOL-ae02d552e358c614` · **Druh:** `callback` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:74–74` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
(e)
```

**Role callbacku:** `rescue.http.parseListRow`.

**Účel:** Převede jeden řádek GET seznamu na starší RescueResponse.

**Vstupy:** dynamic e, očekávaná Map<String,dynamic>.

**Výstup:** RescueResponse.fromJson(e as Map<String,dynamic>).

**Postup:** Explicitní cast mapy a factory; bez filtrů.

**Vedlejší účinky:** Pouze datová konstrukce.

**Chyby a meze:** Non-map nebo špatné typy propadnou a zruší celý fetch; neprovádí per-row fallback.

**Návaznosti:** Map v list fetch callbacku.

**Čas a souběh:** Synchronní callback během materializace celé odpovědi.

<a id="symbol-676fe1aad3e2b2d9"></a>

## `RescueService.updateRescue`

**ID:** `SYMBOL-676fe1aad3e2b2d9` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:79–98` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
Future<RescueResponse> updateRescue({
    required int id,
    DateTime? timestamp,
    String? unitType,
    double? amount,
    String? note,
  })
```

**Účel:** Odešle částečný PATCH rescue události podle serverového id.

**Vstupy:** Required int id; nullable timestamp/unitType/amount/note.

**Výstup:** Future\<RescueResponse> z nenull mapové odpovědi.

**Postup:** Přidá jen nenull pole; note přidá i při prázdném String. PATCH /api/v1/rescue/$id; fromJson(response.data!).

**Vedlejší účinky:** HTTP PATCH, bez místníhoDAO/sync intentu a bez cache invalidace.

**Chyby a meze:** Null pole znamená neodeslat, nelze jím explicitně vymazat hodnotu. Nekontroluje id>0/délky/finite/typ jednotky. Čas nevolá toUtc; HTTP/null/cast chyby propadnou.

**Návaznosti:** Veřejný přímý API vstup; nalezené cubit.updateRescue v deníku je jiná metoda, není důkaz tohoto wrapper calleru.

**Čas a souběh:** Bez CAS/snapshotu/generačního guardu; cached list může do vypršení zobrazovat dřívější odpověď.

<a id="symbol-edc968fb9e6a4039"></a>

## `RescueService.deleteRescue`

**ID:** `SYMBOL-edc968fb9e6a4039` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:100–103` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
Future<void> deleteRescue(int id)
```

**Účel:** Odešle přímý serverový DELETE podle id.

**Vstupy:** int id.

**Výstup:** Future\<void> po _dio.delete.

**Postup:** Interpoluje /api/v1/rescue/$id a awaituje delete; odpověď dál neparsuje.

**Vedlejší účinky:** HTTP DELETE, bez místní tombstone/fronty a bez cache invalidace.

**Chyby a meze:** Nevaliduje kladnost id ani nechytá chyby. Není totéž jako deníkový cubit.deleteRescue(localId), který má odlišnou lokální cestu.

**Návaznosti:** Cílené invocation hledání nenašlo aktuální produkční volání tohoto wrapperu.

**Čas a souběh:** Čas/retry/persistenci řídí jiné vrstvy dodaného Dio/callera, tento helper je nezajišťuje.

<a id="symbol-644f67cda0db9e81"></a>

## `RescueResponse`

**ID:** `SYMBOL-644f67cda0db9e81` · **Druh:** `class` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:106–136` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
class RescueResponse
```

**Účel:** Nese sedm starších polí serverové léčby pro přímý rescue klient a feed.

**Vstupy:** id int, timestamp String, unitType String?,amount double?,note String?,hypoEventId int?,paired bool.

**Výstup:** Immutable final pole a JSON factory.

**Postup:** Konstruktor přímo přiřadí; factory castujeid/čas/text a převádí amount num.toDouble, pairednull=>false.

**Vedlejší účinky:** Pouze paměťové hodnoty.

**Chyby a meze:** Neobsahuje carbs_grams,carbs_source,carb_type,rescue_item_key,idempotency_key,is_deleted ani další současná pole. Timestamp je text, nikoli parsovaný/ověřený okamžik. Tato podmnožina nedokládá plnou současnou rescue doménu.

**Návaznosti:** RescueService CRUD/list a dashboardový rescue feed; lokálníDAO řádky mají samostatný bohatší model.

**Čas a souběh:** Nemá aktualizační epochu, účetní generaci nebo vlastní freshness.

<a id="symbol-8603dc747635945b"></a>

## `RescueResponse.new`

**ID:** `SYMBOL-8603dc747635945b` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:115–123` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
const RescueResponse({
    required this.id,
    required this.timestamp,
    this.unitType,
    this.amount,
    this.note,
    this.hypoEventId,
    required this.paired,
  })
```

**Účel:** Vytvoří starší response hodnotu bez validace obsahu.

**Vstupy:** Required id,timestamp,paired; nullable unitType/amount/note/hypoEventId defaultnull.

**Výstup:** Const RescueResponse se 7final poli.

**Postup:** Pouhé this přiřazení.

**Vedlejší účinky:** Jen konstrukce, bez IO.

**Chyby a meze:** Nevyžaduje kladnéid, platný čas, známou jednotku ani finite množství. Paired je metadata calleru, ne klinické potvrzení souvislosti.

**Návaznosti:** RescueResponse.fromJson a případné přímo vytvářené hodnoty.

**Čas a souběh:** Immutable instance bez hodin nebo zámku.

<a id="symbol-ca2ebfce16fb69d3"></a>

## `RescueResponse.fromJson`

**ID:** `SYMBOL-ca2ebfce16fb69d3` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/core/services/rescue_service.dart:125–135` · **SHA256:** `eff1b8050bb9da9564b427169bfc171c58b7229b3298145f012d305887832fe1`.

```dart
factory RescueResponse.fromJson(Map<String, dynamic> json)
```

**Účel:** Převede známou podmnožinu mapy odpovědi na transportní hodnotu.

**Vstupy:** Map<String,dynamic> json, povinné správně typované id/timestamp.

**Výstup:** RescueResponse nebo typová výjimka.

**Postup:** id as int a timestamp as String; nullable String unit_type/note, num? amount.toDouble, hypo_event_id int?, paired bool? nebo false. Ostatní klíče ignoruje.

**Vedlejší účinky:** Pouze nový objekt.

**Chyby a meze:** Chybějící id/čas nebo nesprávné typy neřeší fallbackem. Datum neparsuje, gramy/source/tombstone nezachová a finite neověřuje. Chybějící paired defaultfalse není doklad, že server výslovně odmítl spárování.

**Návaznosti:** POST/PATCH a každý řádek GET fetch.

**Čas a souběh:** Synchronní dekódování bez přístupu k aktuálnímu účtu, času nebo DAO.
