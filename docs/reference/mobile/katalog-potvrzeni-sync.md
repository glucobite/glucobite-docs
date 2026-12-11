# Reference fronty potvrzení původu AI a katalogového payloadu

[Reference](../README.md) · [Původ a potvrzení](../../technika/zmeny-u5-katalog.md) · [Fronta](../../technika/fronta-a-opakovani.md)

Šest karet: tři celé vybrané metody SyncService včetně tří callbacků. Zbývající velký SyncService tím není úplně pokryt. 16 kontrol používá původní těla a výslovné paměťové náhrady dotazu/fronty/modelu. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/data/remote/sync_service.dart`

<a id="symbol-4103e69eea33ba0c"></a>
### `SyncService.zaraditUpravuJidlaKatalogu`

**ID:** `SYMBOL-4103e69eea33ba0c` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1698`

```dart
static Future<void> zaraditUpravuJidlaKatalogu(
    AppDatabase db,
    int localMealId, {
    bool potvrzeniAi = false,
  })
```

Nahradí frontu úpravy jednoho místního jídla a zachová neodeslané potvrzení původu AI.

**Vstupy, výsledek, účinky a meze:** V db.transaction zjistí existenci libovolné meal položky se stejným lokálním ID a operací update_ai_potvrzeno, včetně trvale odmítnuté. Smaže meal i meal_rozdil pro stejné ID a vloží jednu operaci: potvrzení, pokud je nový příznak true nebo existovalo staré potvrzení; jinak update. ID jídla ani jeho existenci zde nevaliduje. Chyby DAO se šíří.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

<a id="symbol-3ef7c858a3ed15dd"></a>
### `SyncService.zaraditUpravuJidlaKatalogu.@transaction:1`

**ID:** `SYMBOL-3ef7c858a3ed15dd` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1714`

```dart
()
```

Provede čtení starého potvrzení a výměnu obou domén fronty v transakčním callbacku.

**Vstupy, výsledek, účinky a meze:** Pořadí čtení → delete meal → delete meal_rozdil → enqueue zachovává informaci o potvrzení před odstraněním. Skutečný rollback vlastní Drift, použitý nosič SQL transakci neověřuje.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

<a id="symbol-9dc58c6a0c15b58a"></a>
### `SyncService.zaraditUpravuJidlaKatalogu.@transaction:1.@where:1`

**ID:** `SYMBOL-9dc58c6a0c15b58a` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1717`

```dart
(t)
```

Omezí hledání předchozího potvrzení na stejnou položku katalogu.

**Vstupy, výsledek, účinky a meze:** AND tří rovností: entityType meal, entityLocalUuid z localMealId a operation update_ai_potvrzeno. Neomezuje pokusy ani dead-letter; jiná doména/ID potvrzení nepřenese.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

<a id="symbol-73445ddfb4e3cc11"></a>
### `SyncService.upravaJidlaKataloguPayload`

**ID:** `SYMBOL-73445ddfb4e3cc11` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1746`

```dart
static Map<String, dynamic> upravaJidlaKataloguPayload(
    MealsTableData m, {
    int? kategorieNaServeru,
    bool potvrzeniAi = false,
  })
```

Připraví tělo PUT katalogové položky včetně výslovného potvrzení člověkem.

**Vstupy, výsledek, účinky a meze:** Trim názvu/jednotky; název posílá od 2 UTF-16 jednotek, porci v 0,01–2000, neprázdnou jednotku, sacharidy null nebo >=0, kategorii pouze předané serverové ID a vždy is_favorite. Makra deleguje s explicitními null. Jen potvrzeniAi přidá source:manual. Tato metoda není úplnou serverovou validací; samotné sacharidy nekontroluje na konečnost nebo horní mez.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

<a id="symbol-d16fa11eef873a8c"></a>
### `SyncService.makraJidlaProServer`

**ID:** `SYMBOL-d16fa11eef873a8c` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1797`

```dart
static Map<String, dynamic> makraJidlaProServer(
    MealsTableData m, {
    required bool vcetneNeznamych,
  })
```

Vybere přenositelné makroživiny a hmotnost porce do API mapy.

**Vstupy, výsledek, účinky a meze:** Kcal do 5000, bílkoviny/tuky/vláknina do 2000 včetně nuly; hmotnost v (0,5000]. NaN a hodnoty mimo rozsah vynechá; null se přidává jen při vcetneNeznamych. Neověřuje vztahy součtu maker k porci ani sacharidy.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

<a id="symbol-8e2946ba9956ae59"></a>
### `SyncService.makraJidlaProServer.@forEach:1`

**ID:** `SYMBOL-8e2946ba9956ae59` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1813`

```dart
(klic, h)
```

Zpracuje jednu číselnou hodnotu a její mez do payloadu.

**Vstupy, výsledek, účinky a meze:** Null přidá nebo přeskočí podle režimu; u nenull ověří NaN, horní a příslušnou spodní mez. Nepřijaté pole se vynechá, nenahrazuje nulou.

**Souvislosti:** Puvod_ai_jidla předává potvrzení po místním zápisu, vybrané metody jej uchovají do operace fronty. _pushUpravyJidelKatalogu z operace odvodí příznak a pošle PUT. [Technický výklad](../../technika/zmeny-u5-katalog.md) rozlišuje zápis v telefonu, frontu a serverové potvrzení; úplná síťová metoda má při tvorbě dokumentace zatím jen přečtenou návaznost.

**Platnost dotčeného zdroje:** `mobile/lib/data/remote/sync_service.dart` — celý rozdíl ověřen 22. října 2026. Mění se pouze vymezené texty vykání, pravidla zůstávají shodná. Předchozí rozsah ověření se zachovává. [Nové cílené kontroly](../../vyvoj/overeni-dokumentace.md#overeni-mobilni-texty-20261022).
