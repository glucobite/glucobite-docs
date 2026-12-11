# Datový kontrakt RescueItemsPut

[API léčby hypo](../operace/rescue.md) · [Kontrakty](README.md) · [Technika](../../technika/lecba-hypo-server.md)

Obal hromadného upsertu osobního katalogu.

| Pole | Typ, povinnost a omezení | Význam |
|---|---|---|
| items | Povinné pole RescueItemIn, 0–50 prvků | Dodané položky se založí/přepíší; nedodané se nemažou. |

Prázdné items vrátí [] bez DB práce. Prázdný objekt bez items je neplatný. Model nevyžaduje unikátní item_key ani jediný is_default. Poslední označený výchozí klíč vyhrává; opakovaný klíč může být v odpovědi opakován s konečnými hodnotami. Účet dodává autentizace, nikoli pole těla. [Jedna položka](RescueItemIn.md) popisuje významy a defaulty.
