# Datový kontrakt UnpairResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `status` | ano | string | Běžně unpaired, i když nebyl nalezen evidovaný token k odvolání; schéma není enum. |
| `revoked` | ne | boolean; výchozí `false` | Zda tokenová služba skutečně odvolala evidované jti; false není samo o sobě síťová chyba. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/unpair`](../operace/garmin_ciq.md#api-78515a204f28fab9)

## Chování při použití

Potvrdí požadavek na odvolání vlastního přístupu hodinek. Povinný status string (běžně unpaired; není enum), revoked boolean s defaultFalse. False může znamenat nepřítomnost registrovaného jti či již neexistující aktivní řádek, nikoli automaticky síťové selhání. Není zárukou odvolání historického tokenu bez evidence.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).
