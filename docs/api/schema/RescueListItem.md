# Datový kontrakt RescueListItem

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Dědí přesně RescueResponse bez dodatečných polí; jedna položka odpovědi GET list.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| id | Integer | Identifikátor serverové události. |
| timestamp | String v ISO formátu | Čas léčby, nikoli updated_at. |
| unit_type | String nebo null | Uložený popisek jednotky. |
| amount | Number nebo null | Počet jednotek, nula odlišná od neznámého. |
| carbs_grams | Number nebo null | Uložené gramy sacharidů, nikoli doporučená dávka. |
| carbs_source | String nebo null | declared/catalog/estimated podle původu, případně neznámý historický zdroj. |
| carbs_is_estimate | Boolean | False jen při source declared; neznámý původ má True. |
| carb_type | String nebo null | Uložená kategorie cukru. |
| rescue_item_key | String nebo null | Klíč použité vlastní katalogové položky. |
| note | String nebo null | Poznámka události. |
| hypo_event_id | Integer nebo null | Logický příznak 1 při nalezené nízké CGM hodnotě; není FK epizody. |
| paired | Boolean | Odvozeno z přítomnosti hypo_event_id; po změně času může zůstat původní. |
| idempotency_key | String nebo null | Klientská identita této události v rámci účtu. |
| idempotent_replay | Boolean, default false | POST rozpoznal existující identitu a nic nového nezaložil. |
| is_deleted | Boolean, default false | Při replay může být True; řádek se neobnovuje. |

Seznam filtruje is_deleted=False a používá idempotent_replay=False. Prázdný seznam je úspěch. Smazání se přenáší přes samostatný change feed. Časové filtry, limit a nestabilní pořadí shodných timestamp popisuje [operace seznamu](../operace/rescue.md#api-1af54551cf44c5e7).
