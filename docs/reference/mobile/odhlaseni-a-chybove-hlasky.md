# Příznak odhlášení a společný výklad chyb: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/registrace-reset-hlasky.md) · [Přihlášení](../../uzivatel/prihlaseni.md)

13 symbolů dvou celých služeb. Kód byl vykonán s náhradami prefs/notifikací a DioException; skutečné systémové upozornění ani HTTP nebyly vyvolány.

## Modul `mobile/lib/core/services/vynucene_odhlaseni.dart`

<a id="symbol-48d60c0f5d7de846"></a>

### `VynuceneOdhlaseni`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-48d60c0f5d7de846) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-c8da56ea4a2a0d05"></a>

### `VynuceneOdhlaseni._`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-c8da56ea4a2a0d05) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-c6f5c852816a20fd"></a>

### `VynuceneOdhlaseni.nastalo`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-c6f5c852816a20fd) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-dbb2bc9c4cb84fef"></a>

### `VynuceneOdhlaseni.kdy`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-dbb2bc9c4cb84fef) zahrnuje datum relace a příslušné chybové větve.

<a id="symbol-2544f37da3983898"></a>

### `VynuceneOdhlaseni.vyreseno`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-2544f37da3983898) zahrnuje datum relace a příslušné chybové větve.


## Modul `mobile/lib/core/utils/server_error_message.dart`

<a id="symbol-33ad32cbbcd064d5"></a>
### `serverMessageFrom`

**ID:** `SYMBOL-33ad32cbbcd064d5` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:17`

```dart
String? serverMessageFrom(dynamic data)
```

Vybere čitelnou větu z běžných podob serverové chyby.

**Vstupy, výsledek, účinky a meze:** String ořízne a odmítne HTML náznak či délku>200. U mapy přednost message, text detail, detail.message/reason, první položka detail List msg/message a nakonec error obsahující mezeru. Mapové věty nepodléhají200limitu ani HTML filtru. Neznámé tvary null. Není redaktorem osobních údajů ani důkazem jazykové správnosti.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-eb223f39376855ee"></a>
### `serverMessageFrom.pick`

**ID:** `SYMBOL-eb223f39376855ee` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:24`

```dart
String? pick(dynamic value)
```

Přijme neprázdný oříznutý řetězec kandidátní hlášky.

**Vstupy, výsledek, účinky a meze:** Dynamic String po trim vrátí, prázdné a jiné typy null. Neprovádí filtry délky či HTML; ty má jen vnější větev holého těla.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-ea3658a17eed7efe"></a>
### `consentRequiredPurpose`

**ID:** `SYMBOL-ea3658a17eed7efe` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:67`

```dart
String? consentRequiredPurpose(Object error)
```

Rozpozná u chyby 403 účel chybějícího souhlasu.

**Vstupy, výsledek, účinky a meze:** Jen DioException/status403. Hledá prefix consent_required: v přímém těle, mapových detail/message/error a poté detail.code/message/error. Vrací oříznutý neprázdný zbytek bez allowlistu účelů. Vnořené error.code nepokrývá; jiné tvary null.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-72439dc9129c8f32"></a>
### `consentRequiredPurpose.zKandidata`

**ID:** `SYMBOL-72439dc9129c8f32` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:79`

```dart
String? zKandidata(dynamic value)
```

Vytáhne účel z jednoho textového kandidáta.

**Vstupy, výsledek, účinky a meze:** String po trim musí začínat přesným prefixem consent_required: a obsahovat neprázdný zbytek. Vrátí účel; jiné typy, prefixy a prázdno null.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-6662f3da1fdaac8d"></a>
### `popisChybejicihoSouhlasu`

**ID:** `SYMBOL-6662f3da1fdaac8d` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:106`

```dart
String popisChybejicihoSouhlasu(String purpose)
```

Vysvětlí chybějící souhlas a cestu do Nastavení.

**Vstupy, výsledek, účinky a meze:** Šest známých účelů má české názvy: care_analytics, model_training, labs_docs_processing, third_party_integrations, crash_reports, analytics_diagnostics. Neznámý účel dostane obecnou větu se stejnou cestou. Funkce souhlas neuděluje a samotným textem neověřuje jeho platnost.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-c4375a7881d93471"></a>
### `konfliktniTelo`

**ID:** `SYMBOL-c4375a7881d93471` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:131`

```dart
Map<dynamic, dynamic>? konfliktniTelo(DioException e)
```

Rozbalí první mapu se string code ze známých obalů chybové odpovědi.

**Vstupy, výsledek, účinky a meze:** Pořadí data.error → data.detail → celé data. Samotný helper nekontroluje status 409; to musí udělat volající. Vrací původní mapu bez kopie, při neznámém tvaru null.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-34f5f2d98871646a"></a>
### `popisKonfliktuSouhlasu`

**ID:** `SYMBOL-34f5f2d98871646a` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:158`

```dart
String? popisKonfliktuSouhlasu(Object error)
```

Při 409 vysvětlí chybějící znění nebo nesoulad verze souhlasu.

**Vstupy, výsledek, účinky a meze:** Pro consent_text_missing použije neprázdnou zprava z rozbalené mapy nebo vlastní fallback. Pro text začínající consent_version_invalid ve vstupu/error/detail rozliší substring text_hash_mismatch a stale_or_unknown_version, jinak obecný nesoulad. Revoke_stops_data_collection záměrně neřeší; má vlastní potvrzovací dialog. Jiné statusy/tvary null.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-5ec7f15d4f404b1e"></a>
### `describeApiError`

**ID:** `SYMBOL-5ec7f15d4f404b1e` · **Umístění:** `mobile/lib/core/utils/server_error_message.dart:225`

```dart
String describeApiError(Object error, {required String fallback})
```

Vybere uživatelský popis chyby v pořadí zachovávajícím význam souhlasů.

**Vstupy, výsledek, účinky a meze:** Ne-Dio vrací povinný fallback. Pak chybějící souhlas, konflikt souhlasu, obecná serverová věta, typ transportu a nakonec status 401/403/404/409/413/400/422/429/5xx. Neznámé návraty fallback. Serverová věta má přednost i před typem síťové chyby. Funkce pouze vrací český text, neopakuje požadavek ani nemění relaci.

**Souvislosti:** [Odhlášení a význam chyby](../../technika/registrace-reset-hlasky.md), [relace a úklid](../../technika/prihlaseni-mobilu.md).



**Aktualizace U4, 11. října 2026:** změny zdroje jsou srovnané s předchozím snímkem. Nové izolované kontroly pokrývají vybrané textové a datumové funkce; starší běhy zůstávají důkazem původní revize. Nejde o nové vykonání celých obrazovek. [Souvislosti U4](../../technika/zmeny-u4.md).
