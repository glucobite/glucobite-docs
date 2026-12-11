# Datový kontrakt RescueLogRequest

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Tělo nového záznamu. JSON objekt je povinný, všechna jeho pole lze vynechat nebo poslat null.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| timestamp | Nepovinné aware datetime nebo null | Čas léčby s časovým pásmem, nikoli čas synchronizace. |
| item_key | Nepovinný string do 64 znaků nebo null | Klíč vlastní katalogové položky; neznámý není chybou 404. |
| amount | Nepovinné konečné number 0–100 nebo null | Počet jednotek; není to automaticky gramáž. |
| unit_type | Nepovinný string do 100 znaků nebo null | Popisek, po očištění nejvýše 20 znaků; může být vlastní. |
| carbs_grams | Nepovinné konečné number 0–999 nebo null | Přímo deklarované gramy; včetně nuly, přednost před katalogem. |
| carb_type | Nepovinný string do 12 znaků nebo null | Kategorie glucose/sucrose/mixed/other; krátký neznámý název se normalizuje na other při zpracování. |
| note | Nepovinný string do 200 znaků nebo null | Poznámka, při zápisu očištěná od HTML. |
| idempotency_key | Nepovinné; vlastní normalizace před typovou validací | String po Trim dlouhý 1–100 znaků rozpoznává stejnou událost u účtu. Ostatní hodnoty se převedou na null. |

{} znamená čas nyní a neznámé množství. Chybějící nebo null timestamp rovněž použije nyní. Ostatní null neposkytují vstup pro výpočet. Klíč se hledá před katalogem i párováním: replay vrací současný řádek bez porovnání nového těla, včetně smazaného stavu. Dlouhý klíč není 422, ale ztráta ochrany proti duplicitě. To neplatí obecně pro ostatní délky nebo čísla: ty se validují, NaN/nekonečno se odmítají. Nadbytečná pole se standardně ignorují. Gramy jsou evidence, nikoli doporučené množství léčby.
