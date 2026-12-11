# Obrazové scénáře: připojení a detail Libre

[Úplný uživatelský postup](../uzivatel/libre-pripojeni.md) · [Technické souvislosti](../technika/libre-senzor-stranka.md) · [Životnost senzoru](../uzivatel/zivotnost-senzoru.md)

Tato stránka připravuje dvanáct konkrétních scénářů pro pořízení v odděleném syntetickém prostředí. Nejsou to hotové snímky ani záznam průchodu telefonem. Soubor, zařízení a verze zůstávají nevyplněné do skutečného pořízení. Každý záznam musí později uvést čas, verzi aplikace, zařízení, zobrazený stav a ověření soukromí.

Použijte pouze smyšlené osoby, účty a hodnoty. Pole nesmí obsahovat skutečné heslo či token a záběr nesmí odkrýt skutečná měření, identitu nebo adresu serveru. Falešné odpovědi a izolované závislosti popsané níže jsou plán; v tomto dokumentačním bloku nebyly spuštěny.

## 1. Nepřipojený detail Libre s připojovací sekcí

Detail bez tokenu a bez vlastního bodu. Zachytit nepřipojené stavy a místní refresh.

Alternativní text: Nepřipojený detail Libre s připojovací sekcí.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 2. Aktivní stahování s nedostupnou aktuální glykémií

Token a timer přítomné; syntetický bod starší než 60 minut; serverový status null. Ukázat, že aktivita neznamená čerstvost.

Alternativní text: Aktivní stahování s nedostupnou aktuální glykémií.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 3. Hraniční stáří hodnoty Libre a panel neaktuálních dat

Připravené syntetické časy: přesně 60 minut, 60 minut + 1 μs, přesně +5 minut a +5 minut + 1 μs. Zachytit číslo nebo panel a skutečný čas buildu.

Alternativní text: Hraniční stáří hodnoty Libre a panel neaktuálních dat.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 4. Osobní pásmo TIR vedle pevných barev poslední hodnoty

Syntetický bod 9 a osobní cíle 4–8. Ukázat zelené aktuální číslo a TIR 0 %, bez klinické interpretace.

Alternativní text: Osobní pásmo TIR vedle pevných barev poslední hodnoty.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 5. Denní statistika Libre s body z více místních zdrojů

Syntetické body Libre 4 a Dexcom 12 v témž místním dni. Odlišit bodové statistiky všech zdrojů od zdroje horního čísla.

Alternativní text: Denní statistika Libre s body z více místních zdrojů.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 6. Kontrola tvaru e-mailu před přihlášením LibreLinkUp

Prázdný formulář, neplatný syntetický text, inline chyba, změna textu bez nového odeslání; bez skutečných údajů.

Alternativní text: Kontrola tvaru e-mailu před přihlášením LibreLinkUp.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 7. Čekání a odlišné chybové odezvy přihlášení

Izolované falešné odpovědi: busy, nenull loginFailed, null po výjimce, accountChanged. Odlišit dosaženou hlášku a chybějící důvod.

Alternativní text: Čekání a odlišné chybové odezvy přihlášení.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 8. Volba syntetického člověka před potvrzením Sledovat

Dvě umělé osoby: předvýběr null, klepnutí na druhou, teprve Sledovat. Nepoužívat zakryté skutečné identity.

Alternativní text: Volba syntetického člověka před potvrzením Sledovat.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 9. Nenalezený člověk, prázdný seznam a zrušení výběru

Syntetický notFound a nová nabídka, poté prázdný seznam a Zrušit. Neoznačovat za vrácení předchozího auth stavu.

Alternativní text: Nenalezený člověk, prázdný seznam a zrušení výběru.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 10. Odlišné výstrahy telefonu a serverové zálohy Libre

Odděleně místní confirmation s Vybrat člověka, místní missing, server patient_missing a server patient_selection_required.

Alternativní text: Odlišné výstrahy telefonu a serverové zálohy Libre.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 11. Serverové odpojení se nezdařilo a nabízí ruční opakování

Izolovaný falešný disconnect s výsledkem server false. Zachytit desetisekundový SnackBar a změnu místního stavu bez skutečného DELETE.

Alternativní text: Serverové odpojení se nezdařilo a nabízí ruční opakování.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

## 12. Ruční opakování serverové části odpojení

Izolovaný falešný retry false: opakovaná akce; další true: Serverová záloha odpojena. Žádný skutečný server.

Alternativní text: Ruční opakování serverové části odpojení.

Stav: připravený scénář, snímek není pořízený. Soubor: neuveden. Verze a zařízení: neuvedeny.

Životnost evidovaného senzoru používá již připravené společné scénáře. Tento seznam je neduplikuje. Případný snímek odpočtu nesmí být označen jako důkaz skutečné funkčnosti či prodloužené životnosti senzoru.
