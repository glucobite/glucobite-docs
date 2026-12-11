# CSV export glykémie a inzulinu: přesný obsah a čas

[API reportů](../api/reporty.md) · [Vydání odkazu](report-vydani-odkazu.md) · [Hlavní report](report-jadro-tok.md) · [Reference](../reference/backend/report-export-tokeny-csv.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023)

CSV je textový výpis záznamů účtu. Nepoužívá totožný výběr jako HTML report a není ani jeho uloženým snímkem. Proto se počty a součty nemusejí shodovat s metrikami zprávy, i když uživatel zvolí stejný počet dnů. Přesná cesta API a oprávnění jsou v [referenci operací](../api/reporty.md).

## Výběr a časové okno

Obě operace deklarují days ve výchozí hodnotě 14 a rozsahu 1–90. Nejprve zjistí zónu uživatele. Začátek je aktuální UTC čas minus days×24 hodin; podmínka je timestamp≥since a řazení vzestupně. **Horní časová mez chybí.** Nejde o výběr uzavřených místních dnů od půlnoci a samotný dotaz nevylučuje budoucí datované záznamy.

K 6. 11. 2026 má CGM export v dotazu účet, tento začátek a podmínku `GlucoseReading.is_deleted.is_(False)`. Nepřidává senzorovou arbitráž, filtr rodiny zdroje, `quality_flag` ani `is_calibration` z hlavní klinické cesty. Tato aktualizace je doložena čtením současného zdroje, nikoli novým provedením SQL nebo exportu. Inzulinový export navíc vyžaduje nesmazanou a neprostřikovou dávku, ale neomezuje typ jen na rychlý inzulin nebo množinu TDD typů. Obě operace tak mají svůj vlastní význam výpisu.

Rozdíl časových oken je již evidovaný a zohledněný v příručce. Nové kontrolní případy znovu charakterizovaly původní SQL a formátování; neprokazují skutečný budoucí nebo neplatný záznam na účtu.

## Sloupce CGM

| Sloupec | Přesný význam |
|---|---|
| timestamp_utc | Původní timestamp.isoformat(); funkce jej sama nepřevádí do jiné zóny |
| timestamp_local | Převod to_local v zóně profilu, formát YYYY-MM-DD HH:MM bez offsetu |
| glucose_mmol | round(value,2), mmol/L |
| source | Hodnota atributu source; jen pokud atribut chybí, dosadí cgm |

Prázdný vstup stále vrací hlavičku. Chybějící atribut source a známý atribut s None se liší: první vytvoří cgm, druhý csv.writer vypíše jako prázdné pole. Hodnota 8,126 mmol/L se vypíše 8.13; čísla používají běžné textové formátování CSV, nikoli českou desetinnou čárku z HTML zprávy.

Název timestamp_utc není další převodní operací: při předaném aware timestamp s jiným offsetem se tento offset v ISO sloupci zachová. Naivní čas zůstane v tomto prvním sloupci bez offsetu. Význam normálního databázového časového kontraktu je proto třeba odlišit od toho, co samotný writer vynucuje.

## Sloupce inzulinu

Pořadí je timestamp_utc,timestamp_local,amount_units,insulin_type,insulin_name,source,pen_serial. Časová pravidla jsou stejná. amount_units je raw dávková hodnota v U, bez nového zaokrouhlení writerem. Umělá 4,125 U tak zůstala 4.125, i když jiné souhrny reportu používají jednu desetinu.

Chybějící pen_serial atribut se nahradí prázdným řetězcem. None v buňce CSV writer také převede na prázdné pole. Názvy s čárkami, uvozovkami nebo diakritikou standardní csv.writer správně ohraničí a zdvojí jejich uvozovky; při zpětném načtení je lze získat jako původní text. Zde se nesestavuje seznam per ani nepotvrzuje původ nebo podání každé dávky.

## Letní čas a nejednoznačný místní text

Pražské 02:30 dne 25. října 2026 nastane dvakrát. Umělé UTC okamžiky 00:30 a 01:30 se v lokálním sloupci oba vypíšou jako 2026-10-25 02:30, protože neobsahuje offset. Jejich ISO sloupce jsou různé. Pro rozlišení pořadí a okamžiku proto používejte oba časové údaje, nikoli jen místní text.

Jméno souboru používá datum systémového datetime.now() bez profilu a délku období, například GlucoBite_CGM_2026-10-23_14d.csv nebo GlucoBite_Insulin_2026-10-23_14d.csv. Datum ve jméně je datum vytvoření pojmenování; nepopisuje přesně poslední den analytického okna ani neprovádí další změnu dat uvnitř.

## Odpověď, paměť a chyby

Funkce nejprve načte všechny vybrané řádky a v StringIO sestaví celý text. StreamingResponse pak dostane iterátor s **jediným celým řetězcem**, text/csv a attachment Content-Disposition. Název odpovědi neznamená, že se databázové řádky načítají či posílají po malých dávkách. Pro rozsah řádků není vedle days uveden další početní limit v těchto tělech.

Prázdný soubor s hlavičkou je platný známý výsledek bez řádků. Chyba dotazu, zóny nebo formátování zde nemá vlastní catch, a není proto automaticky přeložena na úspěšnou prázdnou odpověď. Serverový postup nic nezapisuje do tabulek a sám nevytváří diskový soubor v uživatelově počítači; uložení přebírá klient odpovědi.

## Ověření a meze

Společných 60 kontrol s [vydáváním odkazu](report-vydani-odkazu.md) vykonalo původní csv.writer/StringIO a skutečný Starlette StreamingResponse body iterator v paměti. Prověřeny hlavičky, prázdno, pořadí sloupců, zaokrouhlení CGM na dvě desetinná místa a nezaokrouhlenou částku inzulinu, None/absent atribut, Unicode/uvozovky/čárka, offsety, podzimní čas a SQL podmínky. Databáze se neotevřela a WHERE/ORDER se neprovedly; řádky byly výslovné syntetické odpovědi. Nevznikl export skutečného účtu, diskový CSV soubor, HTTP přenos, import do tabulkového editoru ani klinické ověření. [Rozsah a výsledek](../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).
