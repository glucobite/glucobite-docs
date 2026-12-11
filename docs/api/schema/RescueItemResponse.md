# Datový kontrakt RescueItemResponse

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Výsledek jedné uložené položky; GET jej vkládá do items, PUT do seznamu dotčených řádků.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| item_key | String | Klíč vlastní položky. |
| name | String | Název nebo prázdný text. |
| unit_label | String | Uložený popisek, při prázdnu ks. |
| grams_per_unit | Number nebo null | Uložené gramy na jednotku; null je neznámé. |
| carb_type | String | Uložená kategorie, při prázdnu other. |
| grams_verified | Boolean | Značka uživatelského ověření. |
| is_default | Boolean | Výchozí položka. |
| sort_order | Integer | Pořadí, při prázdnu 0. |
| note | String nebo null | Poznámka ke katalogu. |
| updated_at | Datetime nebo null | Poslední uložená změna. |

Neobsahuje interní číselné ID, user_id, created_at ani is_deleted. GET vrací jen aktivní řádky. PUT může obnovit smazanou položku. Převod fallbacků nic nezapisuje a samotné čtení katalogu nemění snímky v minulých událostech.
