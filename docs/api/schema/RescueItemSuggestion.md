# Datový kontrakt RescueItemSuggestion

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Předloha nabídnutá vedle osobního katalogu; nejde o uloženou položku.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| key | String | Identifikátor návrhu; název pole se liší od item_key uložené položky. |
| name | String | Název návrhu. |
| unit_label | String | Navržená jednotka. |
| carb_type | String | Kategorie cukru. |
| grams_per_unit | Number nebo null | Návrh gramáže; null vyžaduje doplnění skutečného údaje. |
| grams_verified | Boolean, default false | Všech sedm současných předloh má false. |
| note | String nebo null | Vysvětlení nebo pobídka k ověření údaje. |

Návrhy se neseedují do databáze při GET. Osobní položka vzniká až uložením. Předvyplněných 5 g je projektová předloha/kompatibilní aproximace, nikoli univerzální gramáž každého výrobku. Číselný údaj i druh cukru je třeba vykládat podle skutečné vlastní položky.
