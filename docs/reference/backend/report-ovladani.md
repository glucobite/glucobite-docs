# Ovládání hotového reportu — JavaScript a tiskové styly

[Reference](../README.md) · [Vykreslení reportu](../../technika/report-vykresleni-a-ovladani.md) · [Prahy mapy](../../medicina/report-prahy.md)

Vlastní JavaScript je vložený do šablony _build_html v backend/routers/report_html.py. Následující identity vycházejí z účelu události a názvu funkce, nikoliv z pořadového čísla anonymního callbacku. Knihovna Chart.js má samostatný původ; není autorskou implementací těchto ovládacích funkcí.

## toggleDocSummary()

**ID: UNIT-REPORT-DOC-TOGGLE.** Přepíná viditelnost bloku doctor-summary po stisku doc-toggle-btn. Nemá parametry ani významovou návratovou hodnotu. Chybějící souhrn znamená okamžitý návrat. Prázdný inline display nebo none vede k block, novému popisku a třídě active; jiná hodnota vede k none a původnímu popisku. Tlačítko se očekává společně s blokem, zvláštní ochranu pro jeho nepřítomnost funkce nemá. Neodesílá požadavek a nevytváří odkaz.

### Odložený posun po otevření

**ID: UNIT-REPORT-DOC-SCROLL.** Callback předaný setTimeout v otevírací větvi volá za 50 ms scrollIntoView se smooth a block:start nad již nalezeným souhrnem. Vlastní zachycený DOM prvek, vrací undefined a mění polohu pohledu. Čas je požadovaná prodleva plánovače, ne záruka přesného okamžiku. Otevření je ověřeno v prohlížeči; plynulost pohybu není samostatně měřena.

## printDocSummary()

**ID: UNIT-REPORT-DOC-PRINT.** Vyvolává tiskovou podobu kompaktního souhrnu. Bez souhrnu skončí. Přidá tělu doctor-print-mode, zapamatuje, zda inline display nebyl block, případně souhrn otevře, zavolá window.print a poté obnoví skrytí, pokud jej sama změnila. Nepřepíná text ani třídu hlavního tlačítka. Nevrací soubor a neukládá PDF na server.

Funkce nemá vlastní try/finally pro výjimku window.print; ověřený běžný návrat z volání nelze zaměnit za záruku obnovy při libovolné výjimce prohlížeče. Doklad testuje původní funkci s pozorovatelem namísto skutečného tiskového dialogu.

### Odložený úklid tiskového režimu

**ID: UNIT-REPORT-DOC-PRINT-CLEANUP.** Callback naplánovaný po tiskovém volání za 500 ms odstraní doctor-print-mode z document.body. Nemá vstupy ani návratovou hodnotu. Neodstraňuje souhrn a neprovádí další načtení. Úklid je ověřen pro souhrn původně otevřený i zavřený.

## Inicializace hodinové mapy

**ID: UNIT-REPORT-HM-INIT.** Okamžitě volaná anonymní funkce uzavře pole hmRaw, popisky hmLabels a helpery barev/sestavení. Zveřejní pouze window.hmSwitch a zavolá hmBuild s režimem avg. Blok se do stránky vkládá ve větvi s alespoň 50 zaplněnými buňkami; bez ní je místo přepínače vysvětlení nedostatku dat. Celková kapacita je 7 × 24 = 168 buněk. Podmínka vložení neověřuje dostupnost síťového připojení a nepotřebuje Chart.js.

## hmBuild(mode)

**ID: UNIT-REPORT-HM-BUILD.** Z připravených buněk vytvoří novou HTML tabulku všech sedmi dnů a 24 hodin. Hodnota avg vybírá průměr, jiná hodnota větev SD. Vstupem jsou uzavřená data a jméno režimu, výstupem vedlejší změna innerHTML prvku hmTableWrap; numerické statistiky se zde znovu nepočítají.

Chybějící souřadnice dostane avg_cgm:null, sd_cgm:null a count:0. Výpis čísla potřebuje známou hodnotu a count alespoň 3. Barva a nápověda používají dostupnost čísla nezávisle na této hranici. Hodnoty se vypisují JavaScriptovým toFixed(1); vstupy se předpokládají numerické nebo null, obecná konverze řetězců se nekoná. Table wrapper má overflow-x:auto. Při každém přepnutí se původní tabulka nahradí.

### Indexace buněk

**ID: UNIT-REPORT-HM-INDEX.** Callback hmRaw.forEach ukládá buňku pod klíčem weekday + čárka + hour. Pozdější položka se stejným klíčem přepíše předchozí; hodnoty se nesčítají. Indexace nevynucuje rozsah souřadnic — následná dvojitá smyčka navštíví jen dny 0–6 a hodiny 0–23. Vlastní zdroj dat odpovídá za platné záznamy.

### hmColorAvg(v) a hmColorSd(v)

**ID: UNIT-REPORT-HM-COLORS.** Čisté funkce vracejí CSS barvu pro známé číslo nebo barvu bez dat pro null/undefined. Průměr používá standardní glykémické hranice, nikoliv osobní rozsah pacienta. SD používá samostatné neutrální odstíny a vlastní práh bílého písma. Přesné nerovnosti, jednotky mmol/L a porovnání původního JavaScriptu s Pythonem uvádí [karta prahů](../../medicina/report-prahy.md). Barva není pokyn k dávce.

## window.hmSwitch(mode)

**ID: UNIT-REPORT-HM-SWITCH.** Událost tlačítek nejprve zavolá hmBuild, potom upraví barvy pozadí, písma a rámečků obou tlačítek. Pro avg ukáže průměrovou legendu; pro sd ukáže legendu a výklad SD. Očekává existující tlačítka, obě legendy a vysvětlení. Jiný režim sestaví SD větev, ale obě legendy skryje; veřejné ovládání předává jen avg a sd. Bez návratové hodnoty, bez úložiště a bez síťového požadavku.

## Tiskové styly a běžné tiskové tlačítko

**ID: UNIT-REPORT-PRINT-CSS.** Handler běžného tiskového tlačítka pouze deleguje na window.print. V @media print se skryjí tlačítka, expirace a opakovaná hlavička, omezí velikosti grafů a nastaví pravidla dělení bloků. Bez doctor-print-mode se lékařský souhrn netiskne. S touto třídou se skryjí ostatní přímé děti hlavního kontejneru a souhrn se výslovně zobrazí.

CSS pravidla nezaručují konkrétní počet stran na každém zařízení. Tato dokumentační kontrola neprovedla skutečnou paginaci PDF, fyzický tisk ani porovnání tiskových enginů.

## Vazby a meze ověření

Volajícím všech jednotek je hotové HTML vydané po ověření tokenu. Tlačítka ovládají pouze DOM. Data pro mapu vznikají před rendererem; jejich úplnost a zdravotní význam se posuzují samostatně. Tiskové volání může otevřít systémový dialog, jehož výsledek tato JavaScriptová vrstva nezná.

Ověření: [298 integračních a 199 prohlížečových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-report-renderer), syntetická data. Některé detaily, například zacházení s duplicitní souřadnicí, neplatným režimem a výjimkou tisku, jsou zde doloženy čtením implementace, nikoliv novým samostatným běhovým scénářem. Tato reference nepokrývá všechny callbacky interaktivních grafů ani všechny rozhodovací jednotky hlavní šablony.
