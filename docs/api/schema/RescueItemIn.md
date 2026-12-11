# Datový kontrakt RescueItemIn

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Jedna úplná dodaná položka hromadného upsertu. Pouze item_key je povinný.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| item_key | Povinný string 1–64 znaků | Identita v rámci účtu, bez Trim; nezávisí na zobrazovaném názvu. |
| name | String do 80, výchozí prázdný | Vlastní název, při zápisu sanitizovaný. |
| unit_label | String do 20, výchozí ks | Popisek jedné jednotky; po očištění prázdna použije server ks. |
| grams_per_unit | Konečné number >0 až 500 nebo null; výchozí null | Gramy sacharidů v jedné jednotce. Neznámé není nula. |
| carb_type | String do 12, výchozí other | Normalizovaná kategorie cukru; neznámý krátký název → other. |
| grams_verified | Boolean, výchozí false | Uživatel gramáž ověřil; přepočet pak má původ declared. |
| is_default | Boolean, výchozí false | Volba výchozí položky, konflikt více true řeší pořadí požadavku. |
| sort_order | Integer 0–999, výchozí 0 | Pořadí seznamu, druhý klíč je item_key. |
| note | String do 200 nebo null, výchozí null | Očištěná poznámka ke katalogu, nepřenáší se automaticky jako poznámka léčby. |

Vynechaná pole dodané položky se doplní defaulty, tedy mohou přepsat dosavadní hodnoty. Null je přijatelné jen u uvedených nullable polí. Grams_per_unit=0 je neplatné, na rozdíl od amount=0 nebo carbs_grams=0 v samotné události. FiniteFloatModel odmítá NaN a nekonečno. Uživatelské ověření gramáže nenahrazuje laboratorní stanovení. Součin horních mezí katalogu a počtu může přesáhnout rozsah databázového sloupce události; viz technická příručka.
