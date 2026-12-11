# Obrazové scénáře otázek a varování Přehledu

[Přehled](../uzivatel/prehled.md) · [Technické souvislosti](../technika/prehled-dotazy-a-varovani.md)

Následující ukázky jsou **plány, dosud nepořízené**. Žádný z nich nedokládá průchod skutečným telefonem. Pořizovat se mají se syntetickými daty a s uvedením skutečné testované verze.

## Otázka s anonymní dávkou a jídlem

**ID:** `MEDIA-OVERVIEW-PIZZA-QUESTION`. **Plocha:** `UI-PIZZA-QUESTION-CARD`.

Syntetický dotaz, množství/čas/jídlo, tři akce.

Popisek: Nezobrazit vlastní pacientská data; jde o otázku ke zapsané dávce.

## Neúspěšná odpověď

**ID:** `MEDIA-OVERVIEW-PIZZA-ANSWER-ERROR`. **Plocha:** `UI-PIZZA-QUESTION-CARD`.

Před/po busy a chybový SnackBar; dávka zůstává.

Popisek: Timeout nevydávat za jistý serverový rollback.

## Teď ne a návrat otázky

**ID:** `MEDIA-OVERVIEW-PIZZA-DISMISS`. **Plocha:** `UI-PIZZA-QUESTION-CARD`.

Místní odložení, úspěšné zachování vs předem připravená chyba prefs.

Popisek: Nejde o plánovaný alarm ani štítek ne.

## Okamžité volby v detailu

**ID:** `MEDIA-OVERVIEW-PIZZA-DETAIL`. **Plocha:** `UI-PIZZA-LABEL-DETAIL`.

Ano/Ne/Neoznačeno, změna před hlavním Uložit a chybový návrat.

Popisek: Zavření editoru není undo již uloženého štítku.

## Volba před synchronizací

**ID:** `MEDIA-OVERVIEW-PIZZA-NO-SERVER`. **Plocha:** `UI-PIZZA-LABEL-DETAIL`.

Místní dávka bez server ID a vysvětlení.

Popisek: Odlišit od skrytí při prvním GET error.

## Zrušení dnešní připomínky

**ID:** `MEDIA-OVERVIEW-CANCELLED-ROW`. **Plocha:** `UI-DOSE-REMINDER-CANCELLED-ROW`.

Text s anonymní dávkou/časem; změna dne a načtení po pozadí.

Popisek: Řádek není doručenka zrušení všech budíků.

## Varování a Doplnit

**ID:** `MEDIA-OVERVIEW-UNKNOWN-WARNING`. **Plocha:** `UI-PEN-UNKNOWN-IOB-WARNING`.

Syntetický neúplný záznam, text 6h, ruční formulář s časem.

Popisek: Množství a typ nejsou známé z neúplného záznamu.

## Mez čtení a zmizení

**ID:** `MEDIA-OVERVIEW-UNKNOWN-READ-ERROR`. **Plocha:** `UI-PEN-UNKNOWN-IOB-WARNING`.

Předem připravený bezpečný testovací store: nonempty vs default-like[].

Popisek: Scénář je neprovedený a není průkazem skutečné telefonní chyby.

## Opětovné použití existujících plánů

Plán `MEDIA-PENS-UNKNOWN-FILL-DEFAULTS` popisuje předvolby stejného ručního formuláře a `MEDIA-PENS-UNKNOWN-AFTER-FAILED-STATUS` oddělené selhání označení záznamu. Zde se nepřejmenovávají ani nepočítají podruhé; vlastní plán ukazuje dosažení z varování u IOB. [Správa per](sprava-inzulinovych-per.md) obsahuje tyto již popsané scénáře.
