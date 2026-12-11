# Jak číst vydání, kompatibilitu a známé problémy na webu2

[Uživatelská příručka](README.md) · [Informační web](informacni-web.md) · [Doložená vydání aplikace](../zmeny/vydani.md) · [Technické souvislosti](../technika/web2-vydani.md)

Web2 má stránky Vydání, detail jedné verze, Co s čím funguje a Známé problémy. Dřívější podoba těchto stránek ukazovala označené zástupné údaje; čísla z takové ukázky neberte jako doporučení instalovat určitou verzi ani jako skutečný stav své aplikace. Stránky webu nenahrazují přihlášení do mobilu.

Podle kódu webu na revizi `9a19500` (2. 12. 2026) se zástupné údaje na stránkách vydání už neukazují. Sestava 1.0.0 vyšla 8. 12. 2026 a od revize webu `e9c0247` (9. 12. 2026) kód webu přebírá seznam vydání z tagu `sestava-1.0.0`. Stránky Vydání, Co s čím funguje a Používám proto ukazují seznam, tabulku a kartu poslední sestavy a vzniká i stránka jedné sestavy (`/vydani/1.0.0`). Jen kdyby převzatý seznam vydání chyběl nebo byl prázdný, napíšou místo nich větu, že žádná sestava ještě nevyšla a že se tu sama objeví, jakmile vyjde (stránka Co s čím funguje s dodatkem, že tabulka přibude se sestavou). Odstavce níž popisují stránky se sestavou.

## Seznam a detail vydání

Na stránce Vydání vyberte kartu požadované verze. Karta obsahuje datum, verze jednotlivých částí, shrnutí a případné štítky mění výpočty, mění upozornění nebo bezpečnostní. Štítek upozorňuje na charakter změny, sám neříká, že je výpočet klinicky ověřený nebo že jste už aktualizaci nainstalovali.

Detail vypíše verze serveru, aplikace a widgetu, pořadí aktualizace, změny a známé problémy příslušného vydání. Číselné označení a pořadí přebírá z připravených dat. Stránka žádnou část systému neaktualizuje. Text Žádné známé u prázdného seznamu znamená jen nepřítomný záznam v tomto seznamu, nikoli záruku bezchybnosti.

Odkazy vedou zpět na všechna vydání, na kompatibilitu a na samostatný přehled známých problémů. Pro skutečný instalační či migrační postup použijte odpovídající návod platný pro doložené vydání.

## Co s čím funguje

Tabulka odděluje aplikaci v telefonu a widget Garmin. Ukazuje konkrétní verzi, požadované minimum serveru, stav a omezení. Otazník u minima znamená chybějící údaj; není to nula nebo potvrzení libovolného serveru. Neznámá verze se má číst jako nevíme, ne jako automaticky podporovaná.

Web sám nezjišťuje, co máte právě nainstalované, a podle tabulky nevypíná upozornění. Porovnejte skutečná čísla komponent s doloženými údaji a omezeními. Označení Zástupná data znamená, že jde o ukázku této tabulky.

## Známé problémy

Otevřené problémy ukazují komu se věc týká, co se děje a případně jak ji obejít. Oblasti upozornění a výpočtů jsou zvýrazněné a řadí se před ostatní. Obcházka stále patří mezi otevřené problémy; není opravou programu. Odkaz na podrobnosti otevře příslušné hlášení na GitHubu, pokud je číslo uvedené a projekt má odpovídající veřejnou adresu.

Opravené problémy jsou oddělené v rozbalovacím seznamu s verzí opravy. Přítomnost opravy na webu neznamená, že už běží ve vašem telefonu či na serveru. U závady se vždy orientujte také podle verze a konkrétní konfigurace své instalace. Zástupné problémy z náhledu nejsou tvrzením o skutečné vadě vaší instance.

Stránky byly při dokumentování porovnané se zdrojem. Jejich datové funkce mají syntetické zkoušky, ale nebyl proveden nový čtenářský průchod webu2 v prohlížeči ani skutečné vydání jeho obsahu. [Rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).


[Průvodce webem2](web2-pruvodce.md) vysvětluje společné menu a rozdíl mezi polohou v krocích a skutečně splněným postupem.
