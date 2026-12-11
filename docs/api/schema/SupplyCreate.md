# Datový kontrakt SupplyCreate

[API zásob](../operace/supplies.md) · [Kontrakty](README.md) · [Výpočet](../../medicina/vydrz-zasob.md)

Vstup vytvoření položky. Povinné jsou kind a quantity; ostatní pole lze vynechat nebo poslat null.

| Pole | Povinné | Typ a omezení | Význam |
|---|---|---|---|
| kind | ano | insulin nebo sensor | Druh skladové položky, určuje jednotku prahu a výpočet. |
| label | ne | string do 100 znaků nebo null | Volitelný lidský štítek; prázdný string schéma nezakazuje. |
| quantity | ano | konečné number, 0–10000 | Počet skladových kusů, i zlomkový; při PATCH absolutní stav. |
| units_per_item | ne | konečné number 1–10000 nebo null | IU inzulinu v jednom kusu; null při výpočtu nahradí 300. |
| days_per_item | ne | integer 1–90 nebo null | Dny na jeden senzor; null při výpočtu nahradí 14. |
| insulin_type | ne | rapid, long nebo null | Volba spotřeby pro inzulin; neurčené používá celkový průměr. |
| low_threshold | ne | konečné number 0–10000 nebo null | Senzor: práh v kusech. Inzulin: práh v odhadovaných dnech. |
| auto_track | ne | boolean nebo null | Uložená volba automatického navazujícího sledování; tento router podle ní sám neodečítá dávky. |

Neuvedený/null low_threshold doplní handler na 2 u senzoru nebo 14 u inzulinu. Auto_track se doplní na True, explicitní False zůstane. Sensor vždy ukládá insulin_type=null; obě kapacity jsou strukturálně dovolené bez podmíněného schématu. Účet přiděluje přihlášení. Uživatel nesmí zaměnit 2 kusy za 2 IU.

FiniteFloatModel odmítá NaN a nekonečno. Nadbytečná pole se standardně ignorují; model není striktní režim všech JSON typů. Platný strukturální vstup neprokazuje fyzický stav skladu. Původní modely a následné databázové důsledky byly ověřeny synteticky.
