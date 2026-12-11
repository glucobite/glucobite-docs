# Reference mobilního klienta a odpovědi kalkulačky

[Reference](../README.md) · [Kontrakt a souvislosti](../../technika/kalkulacka-mobilni-kontrakt.md) · [API](../../api/kalkulacka.md)

80 nových karet; zbývajících pět symbolů tohoto souboru je v referenci historie jídla. 158 izolovaných kontrol původního modulu s RAM transportem; žádný skutečný server, účet, telefon nebo klinická validace.

## Modul `mobile/lib/data/remote/bolus_calculator_api_client.dart`

<a id="symbol-6f65802599afb1e1"></a>
### `BolusCalculatorApiClient`

**ID:** `SYMBOL-6f65802599afb1e1` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:19`

```dart
class BolusCalculatorApiClient
```

Síťový vstup mobilní kalkulačky k jídelnímu návrhu, samostatné korekci, historii, přijetí a záznamu odkrytí stropu.

**Vstupy, výsledek, účinky a meze:** Vlastní pouze dodaný Dio a pevný prefix /api/v1/bolus-calculator. Neobsahuje výpočet inzulinu, autentizaci, validaci vstupů ani vlastní frontu či retry. Operace a jednotky rozebírá tabulka kontraktu; chyby přenosu přecházejí volajícímu Cubitu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a3aa98ae230e2810"></a>
### `BolusCalculatorApiClient.new`

**ID:** `SYMBOL-a3aa98ae230e2810` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:21`

```dart
BolusCalculatorApiClient({required this.dio})
```

Přijme sdílené HTTP spojení kalkulačky.

**Vstupy, výsledek, účinky a meze:** Povinný Dio se uloží beze změny. Konstrukce neodesílá požadavek a neověřuje přihlášení; interceptory a základní adresu určuje konfigurace spojení mimo tento modul.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a4ab8fa8320a3cd4"></a>
### `BolusCalculatorApiClient.suggest`

**ID:** `SYMBOL-a4ab8fa8320a3cd4` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:25`

```dart
Future<BolusSuggestionResponse> suggest({
    required int mealId,
    required double portions,
    required double currentCgm,
    required double currentIob,
    required String currentTrend,
    required double currentTrendRate,
    double? carbsGrams, // M280
    DateTime? currentCgmTimestamp, // A1: čas posledního CGM čtení
    bool? cgmFresh, // A1: je poslední CGM čtení čerstvé (≤15 min)?
    // GB-001: "ledger digest" — IOB spočtený JEN z nesynchronizovaných dávek
    // (syncStatus != 'synced') v 5h okně, počet dávek klienta za 5 h a čas
    // nejnovější dávky. Server podle nich fail-closed pozná, že mu možná
    // chybí právě píchnutá (offline) dávka.
    double? clientUnsyncedIob,
    int? clientDoseCount5h,
    DateTime? clientMaxDoseTs,
    // ⭐ B9 / B13: `local_uuid` už zapsaného jídla, ke kterému se dávka
    // počítá ⇒ server ho pro upozornění N1 nebere jako „předchozí jídlo".
    // ⛔ Do výpočtu dávky nevstupuje.
    String? mealEventLocalUuid,
    // ⭐ B6 (NOC-OTAZKY B18): krok výchozího pera rychlého inzulinu (U) pro
    // řádek „Na pero". ⛔ Do výpočtu dávky nevstupuje (zaokrouhlí se jen
    // zobrazení, na serveru). null ⇒ server bere 1,0.
    double? penStepU,
  })
```

Odešle podklady pro jídelní návrh a převede vrácenou odpověď.

**Vstupy, výsledek, účinky a meze:** POST /suggest vždy nese meal_id, portions, current_cgm v mmol/l, current_iob v U, current_trend a rychlost v mmol/l/min. Volitelné sacharidy v g, čas měření, čerstvost, nesynchronizovaný IOB, počet a čas dávek, UUID jídla a krok pera přidá jen při nenull hodnotě; nulu/false/prázdné UUID zachová. Časy převede na UTC ISO. Send i receive timeout 45 s nejsou celkový deadline. data! vyžaduje tělo; parsování nebo síť může vyhodit výjimku. Bez lokálního zápisu; guards zajišťují Cubit a server.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ee2c9aedcfdf1560"></a>
### `BolusCalculatorApiClient.getMealHistory`

**ID:** `SYMBOL-ee2c9aedcfdf1560` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:97`

```dart
Future<MealHistoryResponse> getMealHistory(int mealId)
```

Načte serverový souhrn protokolů jednoho jídla.

**Vstupy, výsledek, účinky a meze:** GET /meal-history/{mealId}; ID vloží do cesty bez kontroly kladnosti. Nenastavuje timeout navíc. Povinné nenull tělo zpracuje MealHistoryResponse; nevrací místní výskyty ani graf. Chyby i null tělo přecházejí volajícímu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e81ceabef9078d59"></a>
### `BolusCalculatorApiClient.confirmSuggestion`

**ID:** `SYMBOL-e81ceabef9078d59` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:105`

```dart
Future<void> confirmSuggestion({
    required int suggestionId,
    required double actualDose,
    int? mealEventId,
    double? currentCgm,
    DateTime? currentCgmTimestamp,
    double? currentIob,
  })
```

Předá přijetí návrhu a aktuální kontrolní vstupy serveru.

**Vstupy, výsledek, účinky a meze:** POST /confirm vždy obsahuje suggestion_id a actual_dose v U; volitelně meal_event_id, glykémii, UTC čas a IOB. Úspěch vrací void a obsah těla nečte. Navzdory staršímu komentáři sám nezaznamenává reálnou injekci; tu řeší oddělený záznam dávky. Neprovádí vlastní revalidaci, retry ani idempotentní klíč. Při síťové chybě nelze jen z výjimky rozhodnout, zda server již přijetí zapsal.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9b06a5e48781ee18"></a>
### `BolusCalculatorApiClient.korekce`

**ID:** `SYMBOL-9b06a5e48781ee18` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:129`

```dart
Future<KorekceOdpoved> korekce({
    required double currentCgm,
    required double currentIob,
    required String currentTrend,
    required double currentTrendRate,
    DateTime? currentCgmTimestamp,
    bool? cgmFresh,
    double? clientUnsyncedIob,
    int? clientDoseCount5h,
    DateTime? clientMaxDoseTs,
    double? penStepU,
  })
```

Vyžádá korekční návrh bez jídla.

**Vstupy, výsledek, účinky a meze:** POST /korekce nese stejné čtyři povinné glykemické/IOB vstupy jako suggest a volitelné časy, čerstvost, souhrn nesynchronizovaných dávek a krok pera. Neposílá jídlo, porci, sacharidy ani UUID jídla. Časy převede UTC; timeout odesílání i přijímání 45 s. Nenull tělo převede KorekceOdpoved. Výpočet a limity nevykonává.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b5aa75eb38159dd1"></a>
### `BolusCalculatorApiClient.stropOdkryt`

**ID:** `SYMBOL-b5aa75eb38159dd1` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:175`

```dart
Future<void> stropOdkryt({required int suggestionId})
```

Ohlásí serveru odkrytí původního čísla před stropem.

**Vstupy, výsledek, účinky a meze:** POST /strop-odkryt posílá pouze suggestion_id a ignoruje tělo úspěšné odpovědi. Sám nemění dávku ani místní příznaky a nededuplikuje volání. První zápis času omezuje server; řízení místního přepínače řeší Cubit. Chybu předá volajícímu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9e8a3bb13197139b"></a>
### `BolusSuggestionResponse`

**ID:** `SYMBOL-9e8a3bb13197139b` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:189`

```dart
class BolusSuggestionResponse
```

Společný datový obal návrhu k jídlu i korekce.

**Vstupy, výsledek, účinky a meze:** Nese číslo a životnost návrhu, blokující příznaky, obě větve historie/gramů, rozpis, limity, podklady ISF, pozdní vzestup, upozornění a texty pera. Jednotky a všechny skupiny polí uvádí technická tabulka. Nezajišťuje vnitřní soulad odpovědi; čistý model není rozhodovací automat bezpečnosti.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cabb212bd979a203"></a>
### `BolusSuggestionResponse.new`

**ID:** `SYMBOL-cabb212bd979a203` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:269`

```dart
const BolusSuggestionResponse({
    this.suggestionId,
    this.suggestedDose,
    required this.confidence,
    this.cgmStale = false,
    this.iobAuthorityUncertain = false,
    this.iobAuthorityReason,
    this.serverLedgerBehind = false,
    this.midiAvg,
    required this.midiCount,
    this.message,
    this.missingInputs = const [],
    required this.warnings,
    this.doseLimited,
    this.breakdown,
    this.history,
    this.delayedAbsorption,
    this.preBolusMin,
    this.eatCarbsInstead = false,
    this.recommendedCarbsG,
    this.eatCarbsReason,
    this.noMoreInsulinNeeded = false,
    this.zeroDoseReason,
    this.primarySource,
    this.midiSuggestion,
    this.icrSuggestion,
    this.generatedAt,
    this.expiresAt,
    this.isfEvidence,
    this.iobStrop,
    this.upozorneniKorekce = const [],
    this.naPero,
    this.historieNabidka,
    this.historieNabidkaPoslana = false,
  })
```

Sestaví odpověď z již typovaných hodnot.

**Vstupy, výsledek, účinky a meze:** Povinné jsou confidence, midiCount a warnings. Chybějící flagy jsou false, seznam missingInputs a upozornění prázdný, ostatní nullable pole neznámá. Konstruktor nekopíruje vnořené mapy/seznamy a nevaliduje dávku ani pořadí časů; const nezaručuje hlubokou neměnnost každého dodaného objektu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6adb6baf5c49f61b"></a>
### `BolusSuggestionResponse.zapornaPotrebaHistorieU`

**ID:** `SYMBOL-6adb6baf5c49f61b` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:305`

```dart
double? get zapornaPotrebaHistorieU
```

Přečte informativní podepsanou potřebu z historické větve.

**Vstupy, výsledek, účinky a meze:** Z midiSuggestion[zaporna_potreba_u] přijme num a převede double, jinak null. Nekontroluje záporné znaménko ani konečnost. Číslo samo nevyvolává výzvu k jídlu a nemění hlavní návrh.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-32bf207bbd4a7503"></a>
### `BolusSuggestionResponse.hasSuggestion`

**ID:** `SYMBOL-32bf207bbd4a7503` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:313`

```dart
bool get hasSuggestion
```

Ověří základní přítomnost použitelného tvaru jídelního návrhu.

**Vstupy, výsledek, účinky a meze:** true vyžaduje nenull suggestedDose, confidence jiné než insufficient, eatCarbsInstead=false a oba nenull časy. Nula projde. Getter nekontroluje suggestionId, expiraci vůči nynějšku, čerstvost, autoritu IOB, znaménko či konečnost. Cubit před ním samostatně vyhodnocuje blokace a při potvrzení expiraci.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-58db6f2aa6fb04a9"></a>
### `BolusSuggestionResponse.isExpired`

**ID:** `SYMBOL-58db6f2aa6fb04a9` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:320`

```dart
bool isExpired([DateTime? now])
```

Porovná konec platnosti s časem potvrzování.

**Vstupy, výsledek, účinky a meze:** Volitelné now nahradí DateTime.now(). Bez expiresAt vrací true; přesně na hranici i po ní rovněž true, protože platí pouze okamžik před expiresAt. generatedAt a ostatní podklady neověřuje. Čisté čtení bez časovače či obnovy návrhu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cf26e86af1cd1d8e"></a>
### `BolusSuggestionResponse.fromJson`

**ID:** `SYMBOL-cf26e86af1cd1d8e` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:323`

```dart
factory BolusSuggestionResponse.fromJson(Map<String, dynamic> json)
```

Převede serverový objekt do mobilního kontraktu včetně starších verzí.

**Vstupy, výsledek, účinky a meze:** Povinné starší údaje doplňuje defaults; podrobné asymetrie typů a fallbacků uvádí technická kapitola. missing_inputs filtruje na String, warnings používá odložený cast. Výslovné cgm_stale=false má přednost před confidence=cgm_stale. reason uloží jako eatCarbsReason vždy a jako zeroDoseReason jen s nulovým příznakem. HistorieNabidkaPoslana rozlišuje nepřítomný klíč od null. Časy používají tryParse. Nesprávné přímé casty či chybná vnořená pole mohou shodit celé parsování.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a4a826bf1bb2fdc9"></a>
### `KorekceStav`

**ID:** `SYMBOL-a4a826bf1bb2fdc9` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:466`

```dart
class KorekceStav
```

Definuje osm známých strojových výsledků korekce bez jídla.

**Vstupy, výsledek, účinky a meze:** Řetězce davka/nula/na_strope tvoří sCislem. Další jsou hypo, smesny_inzulin, nevim_cgm, nevim_iob a nevim_isf. Konstanty dávku neurčují; neznámý stav není číselná odpověď.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-1c54cc4a0e7a1106"></a>
### `KorekceOdpoved`

**ID:** `SYMBOL-1c54cc4a0e7a1106` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:481`

```dart
class KorekceOdpoved
```

Připojí stav a vysvětlení samostatné korekce ke společnému návrhu.

**Vstupy, výsledek, účinky a meze:** navrh je BolusSuggestionResponse z téhož celého JSON, nikoli z podobjektu. Stav, vysvětlení a dvě nullable složky correction_bez_g9/vypocet v U slouží k zobrazení. Vlastní výpočet se zde neprovádí.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f6b4aa8ca6d173a1"></a>
### `KorekceOdpoved.new`

**ID:** `SYMBOL-f6b4aa8ca6d173a1` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:502`

```dart
const KorekceOdpoved({
    required this.navrh,
    required this.stav,
    this.vysvetleni,
    this.korekceBezG9,
    this.vypocet,
  })
```

Sestaví výsledek korekce z modelu návrhu a stavu.

**Vstupy, výsledek, účinky a meze:** Povinný navrh a stav; vysvětlení a číselné složky mohou chybět. Konstruktor nekontroluje soulad stavu s číslem, blokacemi či životností.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4b81a2dc5048098d"></a>
### `KorekceOdpoved.maCislo`

**ID:** `SYMBOL-4b81a2dc5048098d` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:510`

```dart
bool get maCislo
```

Určí, zda je korekční stav jedním ze tří číselných výsledků.

**Vstupy, výsledek, účinky a meze:** true jen pokud stav patří do KorekceStav.sCislem a suggestedDose je nenull. Nevyžaduje hasSuggestion, ID ani časy; nenahrazuje bezpečnostní kontrolu Cubitu. Neznámý stav i známý stav bez čísla vracejí false.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f0981d999bec0694"></a>
### `KorekceOdpoved.fromJson`

**ID:** `SYMBOL-f0981d999bec0694` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:513`

```dart
factory KorekceOdpoved.fromJson(Map<String, dynamic> json)
```

Rozbalí společný návrh a doplňky korekce.

**Vstupy, výsledek, účinky a meze:** Text stavu trimuje; prázdný/neřetězcový/chybějící stav nahradí nevim_isf, neznámý neprázdný zachová. Z mapy breakdown tolerantně čte correction_bez_g9 a vypocet. Přesto špatný typ breakdown může vyhodit TypeError při následném společném BolusSuggestionResponse.fromJson. Výsledná data se nikam nezapisují.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e457366e487eda8d"></a>
### `korekceRozpadText`

**ID:** `SYMBOL-e457366e487eda8d` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:527`

```dart
String korekceRozpadText({
  required double korekce,
  required double iobOdecet,
  required double trend,
  required double celkem,
  required ({String korekce, String aktivni, String trend}) slova,
  KorekceStropyRozpadu? stropy,
  bool ukazatPredStropem = false,
})
```

Sestaví textovou rovnici korekce z předaných složek.

**Vstupy, výsledek, účinky a meze:** Povinné číselné složky v U vypisuje na jedno místo; IOB zobrazuje s abs a odečítacím znakem. Trend ukáže při abs>=0,05. Bez zásahu stropů končí celkem; se stropy přidá G2 a pak absolutní strop a končí vysledek. Mezivýsledek celkem skryje pouze u G2 bez odkrytí. Čísla nesčítá ani nevaliduje jejich vzájemnou shodu. Volající dodá tři slova i texty stropů.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b3218ddc3711971d"></a>
### `KorekceStropyRozpadu`

**ID:** `SYMBOL-b3218ddc3711971d` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:571`

```dart
class KorekceStropyRozpadu
```

Nese podklady pro text zásahů stropů v korekční rovnici.

**Vstupy, výsledek, účinky a meze:** Výsledek v U, příznak G2 a hotové názvy obou stropů; jen zobrazení. Neobsahuje pravidlo výpočtu limitu ani akci odkrytí.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-fa37ea03911caff8"></a>
### `KorekceStropyRozpadu.new`

**ID:** `SYMBOL-fa37ea03911caff8` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:587`

```dart
const KorekceStropyRozpadu({
    required this.vysledek,
    required this.slovoStropAktivni,
    this.stropAktivnihoInzulinu = false,
    this.stropAbsText,
  })
```

Sestaví zobrazovací model stropů.

**Vstupy, výsledek, účinky a meze:** Povinný vysledek a slovoStropAktivni, G2 default false a absolutní text null. Přímo zadaný prázdný absolutní text je stále nenull a považuje se za zásah.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2965ab02c1b3506a"></a>
### `KorekceStropyRozpadu.zasah`

**ID:** `SYMBOL-2965ab02c1b3506a` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:594`

```dart
bool get zasah
```

Ohlásí přítomnost alespoň jednoho zobrazovaného stropu.

**Vstupy, výsledek, účinky a meze:** Vrací stropAktivnihoInzulinu nebo nenull stropAbsText. Nekontroluje číselnou změnu dávky ani neprázdnost textu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0f7e6983877394f1"></a>
### `KorekceStropyRozpadu.zOdpovedi`

**ID:** `SYMBOL-0f7e6983877394f1` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:596`

```dart
static KorekceStropyRozpadu? zOdpovedi(
    BolusSuggestionResponse navrh, {
    required String slovoStropAktivni,
    required String Function(String cap) slovoStropAbs,
  })
```

Vybere z odpovědi G2 a absolutní strop pro text korekce.

**Vstupy, výsledek, účinky a meze:** Bez suggestedDose vrátí null. Projde pouze události kind=cap; G2 pozná i samotnou přítomností iobStrop. Poslední G_abs_cap určí absolutní krok, jeho toU formátuje celočíselně nebo na jedno místo; chybějící číslo předá callbacku jako ?. Pokud není žádný z těchto stropů, null. Jiné stropy či úpravy ignoruje. Výstup stále používá serverovou suggestedDose.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c01bd8e0a2d1d1b8"></a>
### `KorekceStropyRozpadu.zOdpovedi.@where:1`

**ID:** `SYMBOL-c01bd8e0a2d1d1b8` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:606`

```dart
(e)
```

Omezí události textu korekce na stropy.

**Vstupy, výsledek, účinky a meze:** Predikát přijme přesně kind==cap. Shodný název guardrail s kind=adjustment nestačí; nijak nemění vstupní seznam.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-9c3880c9102715fc"></a>
### `KorekceStropyRozpadu.zOdpovedi.@any:1`

**ID:** `SYMBOL-9c3880c9102715fc` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:609`

```dart
(e)
```

Rozpozná G2 mezi již vybranými stropy.

**Vstupy, výsledek, účinky a meze:** Porovnává přesně G2_kombiob_limit a vrací bool. Kladnost snížení a from/to nekontroluje.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4b20a93188620065"></a>
### `NaPeroPole`

**ID:** `SYMBOL-4b20a93188620065` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:636`

```dart
class NaPeroPole
```

Oddělí hotové údaje na pero pro hlavní návrh a obě záložky.

**Vstupy, výsledek, účinky a meze:** Volitelný krokU a nullable navrh/zHistorie/zGramu nejsou alternativní předepsané dávky. Zaokrouhlení provedl server; mobil pouze vybírá odpovídající text.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4ca7b3650febf84f"></a>
### `NaPeroPole.new`

**ID:** `SYMBOL-4ca7b3650febf84f` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:644`

```dart
const NaPeroPole({this.krokU, this.navrh, this.zHistorie, this.zGramu})
```

Uloží čtyři volitelné údaje pera.

**Vstupy, výsledek, účinky a meze:** Bez hodnot vzniká prázdný obal. Neodvozuje chybějící větev z jiné a neověřuje krok či shodu čísel.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-bb7c0d7e17096c40"></a>
### `NaPeroPole.fromJson`

**ID:** `SYMBOL-bb7c0d7e17096c40` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:646`

```dart
factory NaPeroPole.fromJson(Map<String, dynamic> json)
```

Převede pole na_pero.

**Vstupy, výsledek, účinky a meze:** krok_u přijme num; navrh, z_historie a z_gramu samostatně převede NaPero.fromJson. Neplatná větev se stane null bez odstranění ostatních větví. Žádné lokální zaokrouhlení dávky.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c0778c4c281f0a1d"></a>
### `NaPeroPole.proZalozku`

**ID:** `SYMBOL-c0778c4c281f0a1d` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:653`

```dart
NaPero? proZalozku(String? zalozka)
```

Vybere jednu větev textu na pero.

**Vstupy, výsledek, účinky a meze:** midi vrací zHistorie, icr zGramu, null i každý jiný řetězec navrh. U známé větve bez hodnoty nevrací náhradně hlavní návrh; případný fallback doplňuje karta.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0801dd36d3aae6f3"></a>
### `NaPero`

**ID:** `SYMBOL-0801dd36d3aae6f3` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:661`

```dart
class NaPero
```

Popisuje jeden serverem připravený řádek pera.

**Vstupy, výsledek, účinky a meze:** celkemU je přesná dávka, pro kterou text platí; davkaU nullable zobrazení na pero, stav, text, dolu a poznamka vysvětlení. Tento model nezapisuje dávku a neprovádí výpočet kroku.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d5c446d70eef7a5b"></a>
### `NaPero.new`

**ID:** `SYMBOL-d5c446d70eef7a5b` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:679`

```dart
const NaPero({
    required this.celkemU,
    required this.stav,
    required this.text,
    this.davkaU,
    this.dolu = false,
    this.poznamka,
  })
```

Sestaví typovaný řádek pera.

**Vstupy, výsledek, účinky a meze:** Povinné celkemU, stav a text, ostatní nullable, dolu=false. Přímá konstrukce může obejít kontrolu neprázdného textu prováděnou fromJson.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-59ad048f293b13a4"></a>
### `NaPero.fromJson`

**ID:** `SYMBOL-59ad048f293b13a4` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:688`

```dart
static NaPero? fromJson(dynamic json)
```

Odmítne řádek bez jeho základního čísla nebo textu.

**Vstupy, výsledek, účinky a meze:** Přijímá pouze Map<String,dynamic>; vyžaduje num celkem_u a neprázdný trimovaný text. Jinak null. Chybějící/prázdný stav nahradí davka, číslo davka_u a poznámka zůstávají nullable; dolu jen při ==true. Neznámý stav zachová, konečnost či nezápornost neověřuje.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6f9c9086eb29ad77"></a>
### `NaPero.patriK`

**ID:** `SYMBOL-6f9c9086eb29ad77` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:704`

```dart
bool patriK(double zobrazenaDavka)
```

Hlídá vazbu řádku pera na právě ukazované číslo dávky.

**Vstupy, výsledek, účinky a meze:** true pokud abs(zobrazenaDavka-celkemU)<0,05 U a abs(celkemU)>=0,05 U. Potlačuje téměř nulový původní návrh a řádek po změně dávky. Jde o toleranci zobrazení, nikoli zaokrouhlování; double hraniční aritmetika zůstává platná.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-bd25f017636443b5"></a>
### `_cislo`

**ID:** `SYMBOL-bd25f017636443b5` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:716`

```dart
double? _cislo(dynamic v)
```

Tolerantně přijme číselné doplňky odpovědi.

**Vstupy, výsledek, účinky a meze:** num převede na double, jiný typ/null vrátí null. Neparsuje řetězce a nefiltruje záporné, NaN či nekonečné přímé hodnoty. Poslední dvě hodnoty v syntetickém Dart vstupu nedokládají přenos standardním JSON.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-36ec0bdf7e24f811"></a>
### `_text`

**ID:** `SYMBOL-36ec0bdf7e24f811` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:720`

```dart
String? _text(dynamic v)
```

Normalizuje volitelný text pro vysvětlující modely.

**Vstupy, výsledek, účinky a meze:** String trimuje a vrátí jen pokud není prázdný, jiné typy/null vracejí null. Text v přímých konstruktorech touto normalizací neprochází.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f1dd96429a35aae5"></a>
### `formatIsfCs`

**ID:** `SYMBOL-f1dd96429a35aae5` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:723`

```dart
String formatIsfCs(double hodnota)
```

Formátuje ISF pro české náhradní vysvětlení.

**Vstupy, výsledek, účinky a meze:** double vypíše na dvě místa, odstraní právě jednu koncovou nulu a zamění tečku za čárku: 1→1,0; 1,68→1,68. Neověřuje vhodnost hodnoty a nepřepočítává ISF.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e0e2bb55f54ec1c2"></a>
### `nazevBlokuCs`

**ID:** `SYMBOL-e0e2bb55f54ec1c2` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:731`

```dart
String nazevBlokuCs(String? blok)
```

Převede kód denního bloku na český název.

**Vstupy, výsledek, účinky a meze:** rano/vecer získají diakritiku, noc a odpoledne se zachovají. Neznámý řetězec vrací přímo, null jako prázdný text; nezjišťuje aktuální blok z hodin.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-3a01624354aca9ff"></a>
### `IsfEvidence`

**ID:** `SYMBOL-3a01624354aca9ff` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:740`

```dart
class IsfEvidence
```

Uchovává použitý ISF a serverem doložený původ.

**Vstupy, výsledek, účinky a meze:** hodnota v mmol/l na U, zdroj, blok, počet korekcí, důvod a text; samostatně rozpor s ručním ISF a týdenní změna. Model neposuzuje kvalitu důkazu ani znovu nepočítá ISF či prahy.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0ed8673c1a742c9c"></a>
### `IsfEvidence.new`

**ID:** `SYMBOL-0ed8673c1a742c9c` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:759`

```dart
const IsfEvidence({
    this.hodnota,
    this.zdroj,
    this.blok,
    this.pocetKorekci,
    this.duvod,
    this.text,
    this.nesouhlas,
    this.zmenaTydne,
  })
```

Sestaví volitelné vysvětlení ISF.

**Vstupy, výsledek, účinky a meze:** Všechna pole mohou být null. Přímý text je uložen beze změny, včetně prázdného. Bez síťových či úložných účinků.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-40fead53161ba46a"></a>
### `IsfEvidence.fromJson`

**ID:** `SYMBOL-40fead53161ba46a` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:770`

```dart
factory IsfEvidence.fromJson(Map<String, dynamic> json)
```

Načte čísla, texty a vnořené důvody ISF.

**Vstupy, výsledek, účinky a meze:** Čísla používají tolerantní _cislo/_celeCislo (počet se usekne k nule); texty _text. Rozpor a týdenní změnu čte jen ze správně typovaných map. Chybný kontejner ignoruje, vnořené modely mají vlastní podmínky.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a9ab622c424658cf"></a>
### `IsfEvidence.popis`

**ID:** `SYMBOL-a9ab622c424658cf` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:789`

```dart
String? get popis
```

Zvolí serverový text ISF nebo vytvoří českou náhradu.

**Vstupy, výsledek, účinky a meze:** Nenull text má první prioritu. Bez hodnoty vrací větu o chybějícím ISF pouze při zdroj=null a duvod=bez_isf, jinak null. S hodnotou rozlišuje blok, celodenní, ruční a rule_100; jiné zdroje zobrazí jen ISF. Počet korekcí přidává při nenull, i nulový či záporný; nic nekalkuluje.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-884fdbe31bd8fc92"></a>
### `IsfManualNesouhlas`

**ID:** `SYMBOL-884fdbe31bd8fc92` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:817`

```dart
class IsfManualNesouhlas
```

Přenáší serverové zjištění rozdílu ručního a vypočteného ISF.

**Vstupy, výsledek, účinky a meze:** Povinná dvě čísla, nullable procento a počet, flag zobrazení, klíč preference a text. Rozdíl >25 % uvedený v komentáři zde není testován; rozhodnutí dodává server.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f0c34f94bb5809c4"></a>
### `IsfManualNesouhlas.new`

**ID:** `SYMBOL-f0c34f94bb5809c4` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:831`

```dart
const IsfManualNesouhlas({
    required this.rucni,
    required this.vypocteny,
    this.rozdilPct,
    this.pocetKorekci,
    this.zobrazitDialog = false,
    this.nechatKlic = kIsfNechatKlic,
    this.text,
  })
```

Uloží podklady případného dialogu ISF.

**Vstupy, výsledek, účinky a meze:** Vyžaduje rucni a vypocteny. zobrazitDialog=false a nechatKlic=isf_nesouhlas_nechat jsou defaults; ostatní nepovinné. Konstruktor neukazuje dialog ani nezapisuje preferenci.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f48b0de69df5d159"></a>
### `IsfManualNesouhlas.fromJson`

**ID:** `SYMBOL-f48b0de69df5d159` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:841`

```dart
static IsfManualNesouhlas? fromJson(Map<String, dynamic> json)
```

Přijme rozpor jen s oběma číselnými ISF.

**Vstupy, výsledek, účinky a meze:** Nečíselné/chybějící rucni nebo vypocteny znamená null. Ostatní čísla/texty tolerantní, zobrazit_dialog pouze ==true, prázdný klíč nahrazuje konstanta. Neověřuje procentní rozdíl a může přijmout stejná čísla s true.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8e01785afc545243"></a>
### `IsfManualNesouhlas.popis`

**ID:** `SYMBOL-8e01785afc545243` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:857`

```dart
String get popis
```

Vrátí text dialogu o ručním ISF.

**Vstupy, výsledek, účinky a meze:** Nenull serverový text má přednost. Náhrada česky vypíše obě čísla a nepovinný počet korekcí a pojmenuje tři volby smazat/upravit/nechat. Sama žádnou volbu neprovádí.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ddc8667ef2cc6f13"></a>
### `IsfZmenaTydne`

**ID:** `SYMBOL-ddc8667ef2cc6f13` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:869`

```dart
class IsfZmenaTydne
```

Nese informaci o změně ISF proti minulému týdnu.

**Vstupy, výsledek, účinky a meze:** Nullable předchozí a nynější hodnota, procento, blok a text. Nezískává historii a nekontroluje interval týdne ani práh změny.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ef41f9e531cf1fbc"></a>
### `IsfZmenaTydne.new`

**ID:** `SYMBOL-ef41f9e531cf1fbc` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:877`

```dart
const IsfZmenaTydne({
    this.predtim,
    this.ted,
    this.zmenaPct,
    this.blok,
    this.text,
  })
```

Sestaví informativní týdenní změnu.

**Vstupy, výsledek, účinky a meze:** Všechna pole volitelná, žádná validace či účinek na dávku. Přímý neprázdný i prázdný text zůstává zachován.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-74cc0d542c679fb2"></a>
### `IsfZmenaTydne.fromJson`

**ID:** `SYMBOL-74cc0d542c679fb2` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:885`

```dart
factory IsfZmenaTydne.fromJson(Map<String, dynamic> json)
```

Tolerantně převede týdenní změnu.

**Vstupy, výsledek, účinky a meze:** Čísla přes _cislo, blok/text přes _text. I prázdná mapa vytvoří objekt s neznámými údaji; zobrazitelnost určí popis.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c51603b02297ca48"></a>
### `IsfZmenaTydne.popis`

**ID:** `SYMBOL-c51603b02297ca48` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:893`

```dart
String? get popis
```

Sestaví text změny ISF.

**Vstupy, výsledek, účinky a meze:** První priorita nenull text; jinak vyžaduje oba číselné konce. Přidá název bloku a procento zaokrouhlené round na celé, kladné s +. I nulová změna se popíše; nic neověřuje proti prahu 25 %.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-096a8baab7cc9dc7"></a>
### `IobStrop`

**ID:** `SYMBOL-096a8baab7cc9dc7` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:906`

```dart
class IobStrop
```

Přenáší zásah limitu aktivního inzulinu a jeho vysvětlení.

**Vstupy, výsledek, účinky a meze:** IOB, číslo před/po stropu a stropU jsou v U; naStrope rozlišuje nulu ze stropu. Tři texty mají oddělenou roli: běžné varování, odkrytí původního čísla a důvod nuly. Model neposuzuje klinickou opodstatněnost prahu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5fdf78787ba099f5"></a>
### `IobStrop.new`

**ID:** `SYMBOL-5fdf78787ba099f5` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:924`

```dart
const IobStrop({
    this.iob,
    this.davkaBezStropu,
    this.davkaSeStropem,
    this.stropU,
    this.naStrope = false,
    this.text,
    this.reason,
    this.textOdkrytiServer,
  })
```

Sestaví typované údaje omezení IOB.

**Vstupy, výsledek, účinky a meze:** Všechny hodnoty nullable kromě naStrope=false. Neodvozuje nulu z čísel a nehlídá soulad příznaků. Nevytváří žádný záznam o kliknutí.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-0eff2b503b2115da"></a>
### `IobStrop.fromJson`

**ID:** `SYMBOL-0eff2b503b2115da` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:935`

```dart
factory IobStrop.fromJson(Map<String, dynamic> json)
```

Načte strukturu iob_strop.

**Vstupy, výsledek, účinky a meze:** Čísla tolerantně přes _cislo, texty trimuje; na_strope je true pouze pro hodnotu true. Neznámé klíče ignoruje. Správná i prázdná mapa vytvoří objekt, který může jiné helpery chápat jako přítomnost G2.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cb464e53287e12ca"></a>
### `IobStrop.varovani`

**ID:** `SYMBOL-cb464e53287e12ca` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:946`

```dart
String get varovani
```

Poskytne běžné vysvětlení stropu bez původního čísla dávky.

**Vstupy, výsledek, účinky a meze:** Serverový text má přednost. Náhrada podle naStrope uvede 0 U nebo známý konečný strop, doplní známý IOB/stropU a pevnou formulaci o 40 % denní dávky. davkaBezStropu nepoužívá. Text je popis aplikace, nikoli nezávislé klinické potvrzení uvedeného pravidla.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-cb101cf82cc1e402"></a>
### `IobStrop.textOdkryti`

**ID:** `SYMBOL-cb101cf82cc1e402` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:968`

```dart
String? get textOdkryti
```

Poskytne text po vyžádaném odkrytí původního výpočtu.

**Vstupy, výsledek, účinky a meze:** Serverový text má přednost i bez čísel. Bez serverového textu vyžaduje davkaBezStropu; jinak null, tedy bez tlačítka v kartě. Náhrada vypíše původní číslo a ponechanou dávku, u chybějící konečné dávky používá 0. Nevymění předvyplněnou dávku.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7991040e321b9808"></a>
### `IobStrop.duvodNuly`

**ID:** `SYMBOL-7991040e321b9808` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:981`

```dart
String get duvodNuly
```

Vysvětlí nulu odvozenou ze stropu IOB.

**Vstupy, výsledek, účinky a meze:** Nenull reason vrací přímo, jinak kIobNaStropeText. Sám neověřuje naStrope či číselnou nulu; podmínku použití musí zajistit karta.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-431e7d529b1d050f"></a>
### `DoseLimitedInfo`

**ID:** `SYMBOL-431e7d529b1d050f` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:989`

```dart
class DoseLimitedInfo
```

Uchovává audit zásahů a upozornění vztahujících se k hlavnímu návrhu.

**Vstupy, výsledek, účinky a meze:** Odděluje limited (strop), adjusted (úprava), warned (varování bez změny), severity, původní/konečnou dávku v U, zprávu a seznam událostí. O zobrazení boxu rozhoduje severity, nikoli aritmetický rozdíl.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-201628ca58639397"></a>
### `DoseLimitedInfo.new`

**ID:** `SYMBOL-201628ca58639397` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1013`

```dart
const DoseLimitedInfo({
    this.limited = false,
    this.adjusted = false,
    this.warned = false,
    this.severity = 'none',
    this.originalDose,
    this.finalDose,
    this.message,
    this.events = const [],
  })
```

Sestaví audit dávky z typovaných hodnot.

**Vstupy, výsledek, účinky a meze:** Flagy default false, severity=none, události prázdné. Null čísla/zpráva znamenají chybějící podklad. Konstruktor neověřuje vzájemný soulad příznaků a neskládá zprávu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c2af14d2718b7ed8"></a>
### `DoseLimitedInfo.changed`

**ID:** `SYMBOL-c2af14d2718b7ed8` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1024`

```dart
bool get changed
```

Určí způsobilost k zobrazení společného boxu.

**Vstupy, výsledek, účinky a meze:** Vrací severity!=none, tedy i warning bez změny dávky nebo neznámý řetězec. Samotné limited/adjusted/warned při explicitním none nic nezmění. Název getteru proto není důkaz numerické změny.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f38ad5320296f193"></a>
### `DoseLimitedInfo.jenStropAktivnihoInzulinu`

**ID:** `SYMBOL-f38ad5320296f193` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1027`

```dart
bool get jenStropAktivnihoInzulinu
```

Zjistí, zda všechny stropové události patří pouze G2.

**Vstupy, výsledek, účinky a meze:** Vyfiltruje kind=cap, vyžaduje neprázdný výsledek a každou guardrail=G2_kombiob_limit. Jiné úpravy mimo cap výsledek neovlivní. Vstupní události nemění.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-89f3951b9364652a"></a>
### `DoseLimitedInfo.jenStropAktivnihoInzulinu.@where:1`

**ID:** `SYMBOL-89f3951b9364652a` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1030`

```dart
(e)
```

Vybere stropové položky pro klasifikaci jediného typu stropu.

**Vstupy, výsledek, účinky a meze:** Přesná shoda kind=cap; adjustment/floor/warning i neznámé druhy vynechá. Neověřuje hodnoty from/to.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-250112cec4b94700"></a>
### `DoseLimitedInfo.jenStropAktivnihoInzulinu.@every:1`

**ID:** `SYMBOL-250112cec4b94700` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1032`

```dart
(e)
```

Ověří jednotnost vybraných stropů G2.

**Vstupy, výsledek, účinky a meze:** Každé vybrané guardrail musí být přesně G2_kombiob_limit. Prázdný seznam odmítá okolní metoda zvlášť.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c5179c158bb045e7"></a>
### `DoseLimitedInfo.stropAktivnihoInzulinuVRetezu`

**ID:** `SYMBOL-c5179c158bb045e7` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1035`

```dart
bool get stropAktivnihoInzulinuVRetezu
```

Rozpozná G2 i ve směsi několika stropů.

**Vstupy, výsledek, účinky a meze:** any nad událostmi vyžaduje současně kind=cap a název G2. Na rozdíl od jenStropAktivnihoInzulinu nevadí přítomnost G1 nebo absolutního stropu; slouží ke skrytí čísla před řetězem.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6c3a95fd2d1addb5"></a>
### `DoseLimitedInfo.stropAktivnihoInzulinuVRetezu.@any:1`

**ID:** `SYMBOL-6c3a95fd2d1addb5` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1040`

```dart
(e)
```

Označí jednu stropovou událost G2.

**Vstupy, výsledek, účinky a meze:** Přesná dvojice kind a guardrail. Bez kontroly čísel či pořadí; pouze bool pro nadřazený getter.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-649e558226bb6572"></a>
### `DoseLimitedInfo.fromJson`

**ID:** `SYMBOL-649e558226bb6572` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1042`

```dart
factory DoseLimitedInfo.fromJson(Map<String, dynamic> json)
```

Převede audit dávky a doplní historickou závažnost.

**Vstupy, výsledek, účinky a meze:** Flagy strict bool s false default. Když severity chybí/null, limited má přednost na critical, jinak adjusted→notice, jinak none; samotné warned neodvodí warning. Nenull severity zachová přesně. Čísla používají strict num cast, zpráva jen String. Seznam events filtruje na Map<String,dynamic> a převede; chybný typ samotného seznamu či čísel může vyhodit výjimku.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5a64fe7bcc842514"></a>
### `DoseLimitEvent`

**ID:** `SYMBOL-5a64fe7bcc842514` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1065`

```dart
class DoseLimitEvent
```

Jedna pojistka nebo úprava v pořadí zásahů dávky.

**Vstupy, výsledek, účinky a meze:** guardrail identifikuje pravidlo, kind jeho druh, fromU/toU nullable dávky v U. Neprokazuje samo o sobě skutečný numerický zásah a neobsahuje čas.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d7d2c409a0bf46bc"></a>
### `DoseLimitEvent.new`

**ID:** `SYMBOL-d7d2c409a0bf46bc` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1072`

```dart
const DoseLimitEvent({
    required this.guardrail,
    required this.kind,
    this.fromU,
    this.toU,
  })
```

Sestaví jednu typovanou událost zásahu.

**Vstupy, výsledek, účinky a meze:** Povinný název a druh, nullable počáteční/konečné číslo. Neověřuje platnost známého kódu či směr změny, žádné vedlejší účinky.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b13d363e147ce11a"></a>
### `DoseLimitEvent.fromJson`

**ID:** `SYMBOL-b13d363e147ce11a` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1079`

```dart
factory DoseLimitEvent.fromJson(Map<String, dynamic> json)
```

Přečte auditní událost ze serverové mapy.

**Vstupy, výsledek, účinky a meze:** Chybějící/null kódy jsou prázdné řetězce; přítomné musí být String. from_u a to_u musí být num nebo null. Neznámé kódy a záporné hodnoty zachová.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4bef22141d1cca40"></a>
### `BreakdownInfo`

**ID:** `SYMBOL-4bef22141d1cca40` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1087`

```dart
class BreakdownInfo
```

Shromáždí složky rozpisu hlavního návrhu.

**Vstupy, výsledek, účinky a meze:** Jídlo, korekce, IOB a trend v U, aplikované guardrails, cíl mmol/l, ISF a zdroj, rozdělení celkového/přiřazeného/volného IOB a pokusný historický základ. Uchovává čísla serveru, nepočítá nový návrh.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e43983631c41c600"></a>
### `BreakdownInfo.new`

**ID:** `SYMBOL-e43983631c41c600` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1105`

```dart
const BreakdownInfo({
    this.mealDose,
    this.correction,
    this.iobAdjustment,
    this.trendAdjustment,
    this.guardrails = const [],
    this.targetCgm,
    this.isf,
    this.isfSource,
    this.iobTotal,
    this.iobMatched,
    this.iobFree,
    this.historieNovyZaklad,
  })
```

Sestaví rozpis z volitelných složek.

**Vstupy, výsledek, účinky a meze:** Všechna čísla/texty nullable, guardrails prázdný seznam. Nevyplňuje chybějící složky nulou; takovou náhradu případně provede zobrazovací kód.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-345b01b751c72f09"></a>
### `BreakdownInfo.fromJson`

**ID:** `SYMBOL-345b01b751c72f09` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1120`

```dart
factory BreakdownInfo.fromJson(Map<String, dynamic> json)
```

Převede složky serverového rozpisu.

**Vstupy, výsledek, účinky a meze:** Číselné složky strict num→double a nullable String zdroje. guardrails_applied je odložený cast seznamu na String. historie_novy_zaklad přijme jen správně typovanou mapu. Žádná kontrola součtu, limitů nebo vazby k vybrané záložce.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b1982bddc88dae57"></a>
### `HistorieNovyZaklad`

**ID:** `SYMBOL-b1982bddc88dae57` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1142`

```dart
class HistorieNovyZaklad
```

Uchovává pokusný oddělený základ jídla z historie.

**Vstupy, výsledek, účinky a meze:** zakladU za referenční porci, davkaJidloU pro dnešní porci a počty použitých/vyřazených/bez rozpadu. Tento doplněk je informativní; tento model jej nikdy nepromítá do navržené dávky.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-3299b06d59b315bb"></a>
### `HistorieNovyZaklad.new`

**ID:** `SYMBOL-3299b06d59b315bb` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1155`

```dart
const HistorieNovyZaklad({
    this.zakladU,
    this.davkaJidloU,
    this.pocet = 0,
    this.vyrazeno = 0,
    this.bezRozpadu = 0,
  })
```

Sestaví pokusný historický základ.

**Vstupy, výsledek, účinky a meze:** Nullable oba dávkové údaje, počty default 0. Neověřuje vztah součtů ani referenční porci.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b706910466b6408b"></a>
### `HistorieNovyZaklad.fromJson`

**ID:** `SYMBOL-b706910466b6408b` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1163`

```dart
factory HistorieNovyZaklad.fromJson(Map<String, dynamic> json)
```

Přečte pokusná historická čísla.

**Vstupy, výsledek, účinky a meze:** Dávky strict num→double, počty strict num→toInt s 0 default. Desetinný počet usekne k nule; záporný zachová. Není to výpočet mediánu, který proběhl na serveru.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8edc7872aac26155"></a>
### `HistoryInfo`

**ID:** `SYMBOL-8edc7872aac26155` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1173`

```dart
class HistoryInfo
```

Popisuje souhrn historie zanořený v návrhu.

**Vstupy, výsledek, účinky a meze:** Počty všech/úspěšných, průměrný vrchol mmol/l a čas v min, nullable procento úspěchu, procento TAR a vyhodnocené/nelze posoudit. Rozlišuje chybějící úspěšnost od známých 0 %.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6529f0f1c2ad3426"></a>
### `HistoryInfo.new`

**ID:** `SYMBOL-6529f0f1c2ad3426` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1189`

```dart
const HistoryInfo({
    this.totalOccurrences = 0,
    this.successful = 0,
    this.avgPeak,
    this.avgPeakTimeMin,
    this.successRatePct,
    this.tarRatePct = 0,
    this.evaluated,
    this.nelzePosoudit,
  })
```

Sestaví souhrn historie.

**Vstupy, výsledek, účinky a meze:** Počty celkem a úspěch i TAR mají 0 default, ostatní údaje nullable. Konstruktor nezaručuje, že počty navzájem sedí nebo procenta leží 0–100.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2618a65182ae8d5a"></a>
### `HistoryInfo.nevyhodnoceno`

**ID:** `SYMBOL-2618a65182ae8d5a` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1200`

```dart
bool get nevyhodnoceno
```

Brání záměně neznámé úspěšnosti za nulu.

**Vstupy, výsledek, účinky a meze:** true při successRatePct=null nebo známém evaluated<=0. Starší odpověď se známým procentem a evaluated=null se považuje za vyhodnocenou; actual 0 % a evaluated>0 není neznámý výsledek.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-27513bbda470d87f"></a>
### `HistoryInfo.fromJson`

**ID:** `SYMBOL-27513bbda470d87f` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1204`

```dart
factory HistoryInfo.fromJson(Map<String, dynamic> json)
```

Převede souhrn úspěšnosti a glykemických vrcholů.

**Vstupy, výsledek, účinky a meze:** Celkové/úspěšné počty a čas vrcholu strict int; vrchol a TAR num, TAR default 0. success_rate_pct tolerantně _cislo, evaluated/nelze_posoudit tolerantně _celeCislo. Nekontroluje hranice procent ani soulad počtů.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c4a61e7ffd65b34d"></a>
### `MealHistoryResponse`

**ID:** `SYMBOL-c4a61e7ffd65b34d` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1224`

```dart
class MealHistoryResponse
```

Samostatný souhrn historie vrácený GET meal-history.

**Vstupy, výsledek, účinky a meze:** ID jídla, celkové a úspěšné protokoly, nullable úspěšnost a počty vyhodnocených/nelze posoudit. Nemá jednotlivé výskyty, graf, rozpis ani getter nevyhodnoceno z HistoryInfo.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-4272c9fbf1c2ecb1"></a>
### `MealHistoryResponse.new`

**ID:** `SYMBOL-4272c9fbf1c2ecb1` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1234`

```dart
const MealHistoryResponse({
    required this.mealId,
    this.totalProtocols = 0,
    this.successfulCount = 0,
    this.successRatePct,
    this.evaluated,
    this.nelzePosoudit,
  })
```

Sestaví odpověď samostatné historie.

**Vstupy, výsledek, účinky a meze:** Povinný mealId, počty default 0, procento/evaluated/nelzePosoudit nullable. Bez kontrol vzájemného poměru nebo identity požadavku.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-257c282a556e65ab"></a>
### `MealHistoryResponse.fromJson`

**ID:** `SYMBOL-257c282a556e65ab` · **Umístění:** `mobile/lib/data/remote/bolus_calculator_api_client.dart:1243`

```dart
factory MealHistoryResponse.fromJson(Map<String, dynamic> json)
```

Převede samostatnou historickou odpověď.

**Vstupy, výsledek, účinky a meze:** meal_id a celkové/úspěšné počty vyžadují int a mají default 0; procento tolerantně _cislo, další počty _celeCislo. Chybějící procento ponechá null. Neověřuje, že vrácené ID odpovídá dotazu.

**Souvislosti:** [Mobilní kontrakt](../../technika/kalkulacka-mobilni-kontrakt.md) uvádí všechna pole, výchozí hodnoty, čas, chyby a role vrstev. [Serverová kalkulačka](../../api/kalkulacka.md) a [výpočtová karta](../../medicina/davka.md) popisují odlišnou odpovědnost. [Pět dříve popsaných symbolů](historie-jidla.md) vysvětluje HistorieNabidka/_celeCislo. Dostupnost určuje [evidence vydání](../../zmeny/vydani.md).

