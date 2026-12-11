# Datový kontrakt SupplyUpdate

[API zásob](../operace/supplies.md) · [Kontrakty](README.md) · [Výpočet](../../medicina/vydrz-zasob.md)

Částečná úprava. Všechna pole lze vynechat; vynechání zachová hodnotu, explicitní null ji přepíše. Kind se neupravuje.

| Pole | Povinné | Typ a omezení | Význam |
|---|---|---|---|
| label | ne | string do 100 znaků nebo null | Volitelný lidský štítek; prázdný string schéma nezakazuje. |
| quantity | ne | konečné number, 0–10000 nebo null | Počet skladových kusů, i zlomkový; při PATCH absolutní stav. |
| units_per_item | ne | konečné number 1–10000 nebo null | IU inzulinu v jednom kusu; null při výpočtu nahradí 300. |
| days_per_item | ne | integer 1–90 nebo null | Dny na jeden senzor; null při výpočtu nahradí 14. |
| insulin_type | ne | rapid, long nebo null | Volba spotřeby pro inzulin; neurčené používá celkový průměr. |
| low_threshold | ne | konečné number 0–10000 nebo null | Senzor: práh v kusech. Inzulin: práh v odhadovaných dnech. |
| auto_track | ne | boolean nebo null | Uložená volba automatického navazujícího sledování; tento router podle ní sám neodečítá dávky. |

Quantity, low_threshold a auto_track přijímají null ve vstupním modelu, ale jejich sloupce jsou NOT NULL. Taková úprava v handleru skončí databázovou chybou; nejde o garantovanou 422. U těchto polí posílejte platnou hodnotu nebo je vynechte. Prázdný objekt je přípustný a přesto mění updated_at. Sensor zde insulin_type neočišťuje. Nastavení kapacity na null znovu aktivuje výpočet s fallbackem.

FiniteFloatModel odmítá NaN a nekonečno. Nadbytečná pole se standardně ignorují; model není striktní režim všech JSON typů. Platný strukturální vstup neprokazuje fyzický stav skladu. Původní modely a následné databázové důsledky byly ověřeny synteticky.
