# Reference přepočtu gramáže katalogové léčby

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

[Gramáž a její původ](../../medicina/zachranne-sacharidy.md)

Dvě samostatné funkce Pythonu a mobilu mají podobný účel, ale rozdílné guardy. Nejsou registrovány jako přesné aliasy. SyncService._rescueCarbsPayload už má přijatý vlastní význam a zůstává pouze kontextem.

**Rozsah:** 2 jednotlivých původních definic. **Ověření:** pouze úplné čtení uvedených těl a statických návazností,0 nových aplikačních/SQL/device/klinických případů. Staré kontroly se zde nepřehrály ani nezapočítaly.

<a id="symbol-f492b5cb6ddd0a50"></a>
### `resolve_carbs_grams`

**ID:** `SYMBOL-f492b5cb6ddd0a50` · **Druh:** function · **Zdroj:** `backend/services/rescue_carbs.py:256–271`

**Původní inventární signatura:**
```python
resolve_carbs_grams(*, grams_per_unit: Optional[float], count: Optional[float], grams_verified: bool) -> tuple[Optional[float], Optional[str]]
```

**Účel:** Přepočítá katalogovou gramáž pro zadaný počet jednotek a zachová deklarovaný nebo katalogový původ.

**Vstupy:** Keyword-only grams_per_unit g/jednotku neboNone,count jednotek neboNone,grams_verified bool.

**Výstup:** tuple(gramy g,source) nebo(None,None).

**Postup:** Při None v gramáži nebo počtu vrátí obaNone. Jinak round(float(grams_per_unit)*float(count),1); source=declared při pravdivém grams_verified, jinak catalog.

**Vedlejší účinky:** Pouze výpočet tuple, žádný katalogový lookup/uložení.

**Chyby a meze:** Sama neověřuje kladnost/konečnost/typové meze ani pravdivost ověření; nula a záporné číselné vstupy nemají vlastní zákaz. Float převod může vyhodit. Není automaticky ekvivalentní přísnějšímu Dart hasGrams guardu.

**Volající:** backend/routers/rescue.py:_resolve_carbs, pokud dříve nerozhodly explicitní gramy a item is not None; count=amount se předává i při amount=None. Teprve tento helper vrátí pro chybějící count dvojici None/None a caller může pokračovat k legacy fallbacku.

**Čas a souběh:** Synchronní výpočet ze snapshotu katalogu; nepočítá potřebnou léčebnou dávku, COB ani účinek sacharidů.

**Výpočtové kontexty:** `CALC-RESCUE-CARBS`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-fb656a13ade37176"></a>
### `RescueItem.gramsFor`

**ID:** `SYMBOL-fb656a13ade37176` · **Druh:** method · **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:93–97`

**Původní inventární signatura:**
```dart
/// Gramy za [count] kusů (`null`, když gramáž neznáme — NEDOSAZUJEME nulu).
  double? gramsFor(double? count)
```

**Účel:** Vrátí orientační gramy z jedné mobilní katalogové položky a počtu.

**Vstupy:** gramsPerUnit g/jednotku z instance a nullable count jednotek.

**Výstup:** double? g zaokrouhlené formátováním na 1 desetinu;null při chybějící/nekladné gramáži nebo null count.

**Postup:** hasGrams vyžaduje gramsPerUnit!=null a>0. Při !hasGrams/countnull vrátínull; jinak double.parse((gramsPerUnit*count).toStringAsFixed(1)).

**Vedlejší účinky:** Pouze číslo v paměti, nemění katalog ani původ.

**Chyby a meze:** Count0 či záporný nemá zákaz a konečnost obou vstupů se samostatně neověřuje. Výsledek není skutečně změřená gramáž ani doporučení léčby.

**Volající:** RescueItem.sourceFor a rescue_dialog.dart:_saveCount; dialog má další své limity.

**Čas a souběh:** Synchronní; nečte hodiny ani server. GramsVerified ovlivňuje sourceFor, nikoli tento číselný helper.

**Výpočtové kontexty:** `CALC-RESCUE-CARBS`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

[Ostatní backend helpery](rescue-carbs-kontrakty.md) a [mobilní entita](../mobile/rescue-item.md) doplňují celý modulový kontext.
