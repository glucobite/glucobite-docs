# Datový kontrakt RescueResponse

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Veřejný výsledek vytvoření nebo úpravy. Nullable pole mohou být přítomná s null, nejde o nulu ani prázdné řetězce.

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

_to_response převádí databázová Decimal čísla na float a timestamp na ISO text. Odpověď neobsahuje user_id ani updated_at. Replay je současný stav řádku včetně mezitím provedených úprav/smazání, nikoli archiv první odpovědi. Paired není klinické potvrzení příčiny, pouze uložený výsledek časového dotazu. Zdroj declared je uživatelský údaj nebo uživatelem ověřený katalog, nikoli laboratorní jistota.
