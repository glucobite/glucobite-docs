# Ověření deduplikace tepu, časových převodů a exportních formátů

Tato stránka vysvětluje, co potvrzuje 39 přijatých izolovaných případů z24.10.2026. [Health Connect a čas](health-connect-ingest-cas.md),[export a audit](export-audit-kontrakty.md) popisují celý tok. [Jednotlivé případy a vstupy](../reference/backend/overeni-tep-cas-export.md) umožňují dohledat konkrétní očekávání.

## Co se vykonávalo

Původní vybraná těla byla převzata beze změny ze tří dokumentovaných zdrojů. Testovací prostředí použilo pouze syntetické body a jídla v paměti,standardní časové a serializační knihovny a pro tři případy pevné syntetické hodiny. Produkční modul,konfigurace,repository,DB,účet a zařízení se nespouštěly. Exportní třída obsahovala pouze dvě původní statické metody bez produkčního konstruktoru. Očekávání byla ručně odvozená a zapečetěná před vykonáním.

Prostředí:CPython3.14.5 na Windows,tzdata2026.2. Důkaz je vázaný na zdrojové otisky dokumentovaného snímku. Vazba případu na pomocnou definici vychází z přímých a navazujících volání;nejde o měření všech vykonaných větví. Celkem 17 definic včetně nosných tříd proto neznamená 17 samostatně otestovaných veřejných funkcí.

## Deduplikace:14 případů

Stejný okamžik s jiným UTC offsetem se sjednotí. Dvě různé sekundy nebo mikrosekundy v jedné minutě zůstávají odlišné. Frekvence pojmenovaného zdroje zahrnuje opakované vstupy;po ní rozhoduje text s rozlišením velikosti písmen a původní index. Pojmenovaný zdroj předchází chybějícímu. None,prázdný text a mezery se normalizují na chybějící zdroj.

Dvě hodnoty 70 a80bpm stejného zdroje a okamžiku vyberou první vstupní hodnotu. Po obrácení pořadí je vítěz jiný. Počítadla porovnávají poražené proti vítězi:dvě poražené70 proti vítězi 80 tvoří dva konflikty. Prázdný vstup má nulové počty;výstup je časově seřazen. Syntetický naive čas a nečíselný tep v příslušných případech vyvolaly ValueError.

To podporuje vybrané větve `CALC-HC-HR-BATCH-PRIORITY`. Nepotvrzuje databázovou unikátnost,DO NOTHING,denní COALESCE merge,source preference uživatele ani skutečnou měřicí přesnost.

## Čas:19 případů

Ověřeny jsou vybrané fallbacky a ořezání názvu zóny,UTC převod offsetu+05:45 a odmítnutí naive času. Kalendářní rozsah končí přesně 23:59:59 s mikrosekundami0;sonda23:59:59.500000 už je za hranicí.

| Pražský den | Počáteční UTC okamžik | Koncový UTC okamžik | Rozdíl v sekundách |
|---|---|---|---|
|15.1.2026|14.1.23:00:00|15.1.22:59:59|86399|
|29.3.2026|28.3.23:00:00|29.3.21:59:59|82799|
|25.10.2026|24.10.22:00:00|25.10.22:59:59|89999|

Rozdíl krajních okamžiků je vždy o sekundu menší než délka příslušného celého dne. Není to tvrzení o SQL intervalu. Samostatný případ ověřuje Káthmándú s UTC+05:45. Obrácený rozsah helper vrací obrácený;nejde o validaci API.

Dva UTC okamžiky při podzimním opakování 02:30 zůstávají při převodu rozlišeny offsetem a fold. Oba textové formáty bez offsetu je však zobrazí stejně. Minutový formát sekundy a mikrosekundy vynechá. Pevné paměťové hodiny ověřují rozdíl kalendářního dne v UTC a Praze.

Vybraných 11 časových případů je přiřazeno ke `CALC-LOCAL-DATE-RANGE-UTC`;ostatní se týkají fallbacku,formátování a hodin. Resolver uživatelské zóny z DB/config ani neexistující lokální půlnoci nebyly vykonány.

## Exportní formáty:6 případů

Prázdný JSON je `[]`;prázdné CSV má všech 14 hlaviček. Nutriční snapshot se kopíruje:None nebo chybějící živina je JSON null nebo prázdná CSV buňka;skutečná nula zůstává nulou. Unicode,čárka,uvozovky a nový řádek se zachovaly při zpětném načtení CSV buněk. Ověřen byl i konec řádku CRLF. ISO timestamp zachoval původní offset+05:45. Chybějící povinný atribut syntetického jídla vyvolal AttributeError v obou metodách.

Případy podporují vybrané větve `CALC-MEAL-EXPORT-NUTRITION-REPRESENTATION`. `CALC-MEAL-EXPORT-PAGE-COUNT` zůstává pouze zdrojově přezkoumaný. Formátování nepotvrzuje výběr všech jídel,stránkování,celkový count,audit,commit,stažení ani vykonání v tabulkovém programu. Klinické převzetí se tímto důkazem netvrdí.
