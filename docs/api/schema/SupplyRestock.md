# Datový kontrakt SupplyRestock

[API zásob](../operace/supplies.md#api-b48ca93176f5f1bf) · [Kontrakty](README.md)

| Pole | Povinné | Typ a omezení | Význam |
|---|---|---|---|
| amount | ne | Konečné číslo > 0 a ≤ 10000; výchozí 1 | Přidaný počet kusů, nikoli nový celkový stav. |

{} znamená amount=1. Endpoint navíc přijímá chybějící tělo nebo null se stejným významem. Pole amount=null model nepřijímá. Přírůstek smí být zlomkový. FiniteFloatModel odmítá NaN a nekonečno. Endpoint ořízne výsledný celkový počet na 10000; účtenka si přesto uchová požadované amount. Opakování s týmž klíčem a jiným množstvím mimo toleranci 1e-9 vrací 409.
