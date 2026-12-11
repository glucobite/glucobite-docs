# Reference diagnostiky historie a B+

[Reference](../README.md) · [Provozní výklad](../../provoz/diagnostika-historie.md) · [Výpočty nanečisto](../../medicina/rozpad-historicke-davky.md)

Vlastník: správce měření. Zdrojový stav k9.říjnu2026 po M-F3. Všechny čtyři soubory a20jejich pojmenovaných výpočetních částí byly přečteny. SQL zde nebylo nově vykonáno; kontrola 13bloků dokládá shodu návodu a souborů. Původní audit M-F2 uvádí samostatný běh proti syntetickému schématu0102; jeho výsledky nejsou přičteny k novým kontrolám dokumentace.

## Společný obal

Každý soubor nastaví psql pager/null, otevře read-only transakci, vybere uid s největším počtem protokolů a vypíše username. Žádná otázka další kroky nezastaví. Citlivostní soubory navíc převádějí t_apk na timestamptz a zobrazí jeho neprázdnost. Dotazy 10/10b nastavují dni=28;8/8b používají 28 dní jen v příslušných částech. Konec je ROLLBACK. Chyby proměnných, schématu a castů nejsou uvnitř SQL zachyceny. Skripty nemají vlastní autentizaci, síťový přenos ani opravu záznamu.

## SQL-DIAG-8-1 — Pokrytí rozpadu

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8_nanecisto_zaklad.sql, část 1.

**Vstup a výběr:** Nejnovější protokol podle nejvyššího ID pro každé nesmazané jídlo účtu; bez časového okna.

**Výstup, hranice a návaznost:** Počty podle split_source, úspěšných, průměry korekce/IOB/trendu a počet meal_part_u≤0; prázdný původ má vlastní popisek.

## SQL-DIAG-8-2 — Porovnání uložených základů

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8_nanecisto_zaklad.sql, část 2.

**Vstup a výběr:** Návrhy 28 dní s midi_avg_new neprázdným a midi_avg>0, spojené s katalogem.

**Výstup, hranice a návaznost:** Mediány obou uložených základů a jejich rozdílu, min/max rozdílu; GROUP BY jméno, nejvýše 20 řádků; vypisuje část názvu jídla.

## SQL-DIAG-8-3 — Pozorovaný výsledek podle posunu

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8_nanecisto_zaklad.sql, část 3.

**Vstup a výběr:** Stejné návrhy přes nesmazanou dávku do nejnovějšího vyhodnoceného protokolu na návrh.

**Výstup, hranice a návaznost:** Skupiny rozdílu≤−0,5/uvnitř/≥+0,5U; procenta success/tbr/tar IS TRUE považují NULL za false; minima a vrcholy mediánem.

## SQL-DIAG-8-4 — IOB skupiny

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8_nanecisto_zaklad.sql, část 4.

**Vstup a výběr:** Nejnovější nesmazané jídlo a neprázdná meal_part_u; první meal akce, left join katalog.

**Výstup, hranice a návaznost:** Kladné porce přepočtou jídelní složku; medián podle bucket/split_source. Průměr celé rekonstruované dávky není přepočten na porci. Regex porce připouští jen číslice/tečky, ne obecný číselný zápis; více teček může selhat při castu.

## SQL-DIAG-10-1 — Pokrytí B+

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10_atribuce_iob_nanecisto.sql, část 1.

**Vstup a výběr:** 28 dní: návrhy s davka_bplus, rychlé nesmazané neprostřikové dávky s vazbou na jídlo.

**Výstup, hranice a návaznost:** Počty návrhů včetně výzvy k jídlu; jídelní IOB>0,05; dávky a procento s ID návrhu. Prázdný jmenovatel dává NULL, ne0%.

## SQL-DIAG-10-2 — Skupiny B+ a varianta O15

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10_atribuce_iob_nanecisto.sql, část 2.

**Vstup a výběr:** Návrhy 28 dní s davka_bplus; žádný dodatečný filtr druh.

**Výstup, hranice a návaznost:** Rozdíl<0,05U → A; jinak podle podcílového stavu B/C. Pojistka jen podle correction_dose<0. Mediány/maxima a varovný počet rozdílu<−0,05U.

## SQL-DIAG-10-3 — Výsledky po původním návrhu

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10_atribuce_iob_nanecisto.sql, část 3.

**Vstup a výběr:** Návrhy s nesmazanou navázanou dávkou, senzorová CGM0–<4h a volitelný nejnovější vyhodnocený protokol.

**Výstup, hranice a návaznost:** Váhy do dalšího bodu max 15min, poslední 0; součet nízkých minut≥15, čas nad 10 se začátkem<3h, minimum, success jen neprázdný. Bez minima pokrytí; nejde o kauzální účinek B+.

## SQL-DIAG-8b-0 — Rozsah detekované kontaminace

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 0.

**Vstup a výběr:** Nejnovější protokoly celé historie, první vlastní rapid dávka v inkluzivním−90/+240min, striktně false u smazání/prostřiku.

**Výstup, hranice a návaznost:** Před/po podle času jídla a ROLLUP celkem. Kontaminace navrh+návrh korekce; nesoulad navrh+chybějící současné ID návrhu.

## SQL-DIAG-8b-1 — Pokrytí bez kontaminovaných protokolů

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 1.

**Vstup a výběr:** Výběr části 1 původního 8 plus první vlastní dávka a druh návrhu.

**Výstup, hranice a návaznost:** WHERE kontaminace IS NOT TRUE ponechá false iNULL; ostatní agregace jako 8/1.

## SQL-DIAG-8b-2a — Rozsah širšího vyřazení

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 2a.

**Vstup a výběr:** Katalogová ID s alespoň jedním detekovaným protokolem; návrhy 28 dní vhodné pro část 2.

**Výstup, hranice a návaznost:** Počet katalogových jídel, počet návrhů vyloučených jejich ID nebo druhem korekce, původní počet návrhů.

## SQL-DIAG-8b-2 — Uložené základy po vyřazení katalogových jídel

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 2.

**Vstup a výběr:** Jako 8/2, druh IS DISTINCT FROM korekce a meal_id mimo kontaminovaná ID.

**Výstup, hranice a návaznost:** Neprovádí nový výpočet mediánu historie uvnitř snímku; hrubě vyřadí celé katalogové jídlo. Jméno i agregace jako 8/2.

## SQL-DIAG-8b-3 — Výsledky rozdělené instalací

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 3.

**Vstup a výběr:** Výběr původní 8/3 zachován; období podle created_at návrhu proti t_apk.

**Výstup, hranice a návaznost:** Stejné skupiny/ukazatele, navíc období a počet druh=korekce. Neukládá opravu vazby a nefiltruje kontaminaci části 0.

## SQL-DIAG-8b-4b — IOB skupiny bez kontaminovaných protokolů

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část 4b.

**Vstup a výběr:** Část 4 původní 8 s přidáním stejné definice kontaminace jako 8b/1.

**Výstup, hranice a návaznost:** Vyřazuje jednotlivé protokoly podmínkou IS NOT TRUE. Zachová přepočet porce a názvy/pořadí sloupců původní 4 pro porovnání.

## SQL-DIAG-8b-Z — Zpětné zápisy během měření

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz8b_citlivost_u2_4.sql, část Z.

**Vstup a výběr:** Nesmazané jídlo vytvořené na serveru od 2.října14:22+02; created_at−timestamp>24h, bez meze stáří jídla.

**Výstup, hranice a návaznost:** Počty jídel, navázaných rychlých nesmazaných neprostřikových dávek bez časového okna, nejnovějších protokolů a přesných split_source navrh/dopocet. Varianty dopocet_bez_* nejsou součástí počtu dopocet.

## SQL-DIAG-10b-0 — Vazby korekce v dávkách

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část 0.

**Vstup a výběr:** Dávky původní 10/1; rozdělení časem dávky proti t_apk; left join návrhu.

**Výstup, hranice a návaznost:** Počty dávek, všech ID návrhu, ID s druh odlišným od korekce a korekcí. NULL druh se s existujícím ID počítá do odlišného druhu; popisek není důkaz kompletního snímku.

## SQL-DIAG-10b-1 — Dvojí pokrytí

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část 1.

**Vstup a výběr:** Stejný jmenovatel všech relevantních rychlých dávek 28 dní.

**Výstup, hranice a návaznost:** První procento všech ID návrhu, druhé pouze ID s druh IS DISTINCT FROM korekce. Odebrání korekcí nezmenší jmenovatel.

## SQL-DIAG-10b-2a — Korekční návrhy s B+

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část 2a.

**Vstup a výběr:** Návrhy 28 dní s davka_bplus a druh=korekce.

**Výstup, hranice a návaznost:** Počet řádků navíc v původní 10/2; nepřenáší žádné dávky ani záznamy.

## SQL-DIAG-10b-2 — Skupiny bez návrhů korekce

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část 2.

**Vstup a výběr:** Výběr původní 10/2 doplněný druh IS DISTINCT FROM korekce.

**Výstup, hranice a návaznost:** Stejné skupiny, pojistka, mediány/maxima a varovný počet. NULL druh zůstává zahrnutý.

## SQL-DIAG-10b-3 — Výsledky bez korekcí a před/po

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část 3.

**Vstup a výběr:** Výběr původní 10/3 bez druh=korekce; období podle času návrhu.

**Výstup, hranice a návaznost:** Stejné CGM váhy, minimum a úspěch. Hranice instalace nesleduje skutečný čas pozdějšího skenu dávky.

## SQL-DIAG-10b-Z — Zpětná jídla v klouzavém okně

Zdroj: docs/audit-medicinsky-2026-10/sql/dotaz10b_citlivost_u2_4.sql, část Z.

**Vstup a výběr:** Jídlo podle timestamp v posledních 28 dnech; zápis o více než 24h později.

**Výstup, hranice a návaznost:** Počet jídel a rychlých nesmazaných neprostřikových dávek navázaných na ně, přičemž také čas dávky musí být v28dnech. Záměrně jiné okno než 8b/Z.

