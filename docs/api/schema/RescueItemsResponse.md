# Datový kontrakt RescueItemsResponse

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Odpověď GET osobního katalogu se dvěma samostatnými kolekcemi.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| items | Povinné pole RescueItemResponse | Aktivní vlastní položky v pořadí sort_order/item_key. |
| suggestions | Povinné pole RescueItemSuggestion | Sedm předloh, které nejsou automaticky uložené. |

Obě pole jsou pole i při prázdném výsledku. Prázdné items není chyba ani potvrzení, že uživatel nic k léčbě nepoužívá; pouze nemá aktivní záznam v tomto katalogu. [Položka](RescueItemResponse.md) a [návrh](RescueItemSuggestion.md) mají odlišné klíče i životní cyklus.
