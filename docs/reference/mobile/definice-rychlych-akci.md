# Definice devíti rychlých akcí

[Reference](../README.md) · [Nabídka plus](../../technika/nabidka-akci.md) · [Společný rámec](../../technika/hlavni-ramec-a-akce.md)

Všech šest zdrojových definic fab_akce_definice.dart. Devět produktových akcí není devět samostatných route helperů: sedm cest používá různé instance stejné closure. Původní factory a callbacky byly vykonány se záznamovými cíli, bez skutečné navigace, léčby či NFC.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale akce Pero v nabídce plus používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere akce barvy z tématu (commity `09eb222ff`). Fialová barva a podklad mají tokeny `SemanticColors.fabPero` a `fabPeroPozadi` se stejnou hodnotou, v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## Modul `mobile/lib/presentation/widgets/fab_akce_definice.dart`

<a id="symbol-4b61c9697e6d9677"></a>
### `FabAkceCile`

**ID:** `SYMBOL-4b61c9697e6d9677` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:24`

```dart
class FabAkceCile
```

Udržuje sedm cílových tras běžných rychlých akcí.

**Vstupy, výsledek, účinky a meze:** Abstract final třída má jen konstanty: tlak /blood-pressure, glykemie /manual-glucose, inzulin /insulin-entry, korekce /korekce, jidlo /quick-add a dvě aliasované routy /meal-ai a /meal-manual. Není samotným routerem a neověřuje oprávnění. Skutečné definice tras vlastní app_router.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

<a id="symbol-a5be35065827b657"></a>
### `fabAkceDefinice`

**ID:** `SYMBOL-a5be35065827b657` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:35`

```dart
List<FabAkceDef> fabAkceDefinice({
  required AppLocalizations l10n,
  required AccentPalette accent,
  required VoidCallback zavriList,
  required Future<void> Function() otevriHypo,
  required Future<void> Function() otevriPero,
  required void Function(String trasa) otevriTrasu,
  GbColors barvy = GbColors.dark,
})
```

Sestaví všech devět rychlých akcí a přiřadí jim vzhled i cílovou obsluhu.

**Vstupy, výsledek, účinky a meze:** Required l10n,akcent,zavriList,asyncotevriHypo/otevriPero a otevriTrasu. Vrací nový List\<FabAkceDef> ve výchozím pořadí Hypo,Tlak,Glykémie,Inzulín,Korekce,Pero,Jídlo,Jídlo sAI,Jídlo bez katalogu. Přebírá skutečné texty z l10n, pro Glykémii dodaný akcent; klíče Korekce/AI/ručního jídla zachovává. Vytvoření seznamu nic neotevírá. Zavření a cíl proběhnou až při onTap; bez ukládání, sítě a změny výpočtu. Vrácený seznam není označen neměnitelným. Nepovinný parametr `barvy` (výchozí `GbColors.dark`) určuje barvy dlaždic z tématu; dlaždice Pero má vlastní barvu `SemanticColors.fabPero`.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

<a id="symbol-0afd975fc64ea10d"></a>
### `fabAkceDefinice.trasa`

**ID:** `SYMBOL-0afd975fc64ea10d` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:50`

```dart
VoidCallback trasa(String cil)
```

Vytvoří sdílenou obsluhu pro jednu z cest.

**Vstupy, výsledek, účinky a meze:** Dostává cil a zachytává callbacky factory. Vrací nový VoidCallback, nic neotevře při jeho tvorbě. Jedna definice helperu obsluhuje sedm různých runtime instancí, nikoli sedm vlastních zdrojových funkcí.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

<a id="symbol-49bfa4cac25ac3aa"></a>
### `fabAkceDefinice.trasa.@callback:1`

**ID:** `SYMBOL-49bfa4cac25ac3aa` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:50`

```dart
()
```

Při klepnutí nejprve zavře list a potom předá pevný cíl rodiči.

**Vstupy, výsledek, účinky a meze:** Synchronous void zavolá zavriList a pak otevriTrasu(cil). Nečeká na dokončení routy, protože přijímá void callback; skutečný caller ji spouští unawaited. Výjimku zavření neobaluje, takže po ní již cíl neotevře. Původní closure byla vykonána pro všech sedm cest se záznamem pořadí.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

<a id="symbol-aab51f4b69c36dcf"></a>
### `fabAkceDefinice.@onTap:1`

**ID:** `SYMBOL-aab51f4b69c36dcf` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:64`

```dart
()
```

Zavře nabídku a vyčká na dodanou akci rychlé pomoci.

**Vstupy, výsledek, účinky a meze:** Async closure zavriList, potom await otevriHypo. Vrací Future přes VoidCallback rozhraní; běžný widget na ni nečeká. Při vytváření definice léčbu nezapisuje a data CGM nevyrábí. Syntetická čekající akce prokázala pořadí a čekání uvnitř closure; skutečný dialog nebyl otevřen.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

<a id="symbol-3e30322026159e3c"></a>
### `fabAkceDefinice.@onTap:2`

**ID:** `SYMBOL-3e30322026159e3c` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_definice.dart:118`

```dart
()
```

Zavře nabídku a vyčká na dodanou akci pera.

**Vstupy, výsledek, účinky a meze:** Async closure zavriList a await otevriPero, bez vlastní obnovy/náhrady chyby. Otevření skutečného NFC skenu je odpovědností calleru. Syntetická akce zaznamenala close→pen bez komunikace se zařízením.

**Souvislosti:** [Mapování akce a cíle](../../technika/hlavni-ramec-a-akce.md) zachovává stabilní ID dlaždic, pořadí close→target a oddělení vzhledu od otevření cíle. [Pořadí a chybějící definice](../../technika/nabidka-akci.md) spravuje jiná vrstva.

