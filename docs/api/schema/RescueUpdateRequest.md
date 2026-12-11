# Datový kontrakt RescueUpdateRequest

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Částečná úprava aktivního vlastního záznamu. Všechna pole lze vynechat nebo poslat null, avšak null zde znamená nechat beze změny.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| timestamp | Nepovinné aware datetime nebo null | Čas léčby s časovým pásmem, nikoli čas synchronizace. |
| item_key | Nepovinný string do 64 znaků nebo null | Klíč vlastní katalogové položky; neznámý není chybou 404. |
| amount | Nepovinné konečné number 0–100 nebo null | Počet jednotek; není to automaticky gramáž. |
| unit_type | Nepovinný string do 100 znaků nebo null | Popisek, po očištění nejvýše 20 znaků; může být vlastní. |
| carbs_grams | Nepovinné konečné number 0–999 nebo null | Přímo deklarované gramy; včetně nuly, přednost před katalogem. |
| carb_type | Nepovinný string do 12 znaků nebo null | Kategorie glucose/sucrose/mixed/other; krátký neznámý název se normalizuje na other při zpracování. |
| note | Nepovinný string do 200 znaků nebo null | Poznámka, při zápisu očištěná od HTML. |

Čas musí mít pásmo. Prázdný objekt je přípustný a přesto změní updated_at. Prázdná poznámka se uloží, null starou poznámku ponechá. Přepočet gramů spouští non-null amount, item_key, carbs_grams nebo carb_type; samotná jednotka, čas nebo poznámka nikoli. Při přepočtu se staré přímé gramy automaticky nepoužijí. Změna položky sama nemění původní jednotku, pokud ji klient nedodá. Null neumí vymazat staré číselné hodnoty. Hypo párování se po změně času neobnovuje. Idempotency_key není součástí modelu; nadbytečné pole se standardně ignoruje.
