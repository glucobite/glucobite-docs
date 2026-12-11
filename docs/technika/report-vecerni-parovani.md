# Večerní dávka a následná hypo: časové párování

[Technika](README.md) · [Reporty](reporty.md) · [Hypo souvislosti](report-hypo-souvislosti.md) · [Parametry IOB](iob-parametry.md) · [Statistiky nalačno](report-nalacno.md) · [Reference](../reference/backend/report-vecer-nalacno.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023)

Výpočet hledá zaznamenanou večerní dávku, po níž v omezeném čase začala hypo epizoda v pozdním večeru nebo v noci. Je to časová souvislost pro report a denní anotaci. Limit podle DIA není důkaz, že právě tato dávka hypo způsobila, ani měření skutečného inzulinu.

## CALC-REPORT-EVENING-DIA-LIMIT — odkud pochází doba párování

`_limit_parovani_davky_min` používá parametry **platné v čase dávky**. Se skutečnou původní historií EfektivniIobParametry získá tabulku přes k_casu(timestamp), s hotovým dict ji použije přímo. Dávkový timestamp musí být časově porovnatelný; `_utc_aware` označí naive jako UTC, aware objekt ponechá v jeho zóně.

Subtype vybírá v pořadí:

1. Neprázdný `insulin_subtype` přímo u dávky.
2. Mapování pera podle `insulin_name`.
3. Původní detekce subtypu z názvu inzulinu.
4. Legacy Fiasp pojistka.
5. Původní parametrický fallback NovoRapid.

Explicitní neznámý subtyp se už znovu nenahrazuje detekcí z názvu; původní parametrický helper přejde na svůj fallback. Výstup je celočíselné DIA v minutách, nikoli IOB nebo podíl zbylého účinku.

**Chybějící parametry mají zde zvláštní kontrakt:** None výslovně použije reportovou šablonu v1 se 360 minutami. Obecné čisté funkce IOB mají pro None starý kompatibilní kontrakt, například Fiasp 240 minut; tyto dvě cesty se nesmějí zaměnit. Nejde o novou volbu parametrů pro skutečný IOB výpočet, pouze o limit tohoto reportového párování. Původ hodnot a jejich klinické meze popisuje [samostatná metodika](iob-parametry.md).

### Načtení a označení původu

`_nacti_parametry_parovani_b203` čte efektivní parametry účtu a pak mapování názvů per. Vrací trojici parametrů, mapy a zdroje:

| Zdroj | Význam |
|---|---|
| nastaveni | Efektivní objekt nemá příznak bez_nastaveni |
| sablona_bez_nastaveni | Objekt přiznává absenci vlastního řádku a použití šablony |
| vychozi_nedostupne | Načtení parametrů či mapy selhalo; reportové párování použije v1 |

Jakákoli chyba vrátí None, prázdnou mapu a poslední zdroj, s warningem. I když efektivní parametry už přišly, pozdější chyba mapování je v tomto wrapperu zahodí. Při opakovaném názvu pera v odpovědi zůstane poslední řádek; query neurčuje vlastní pořadí.

Hlavní builder předává vzorci **celou trojici včetně zdroje**. Samotný čistý vzorec při neuvedeném zdroji pouze odliší params None versus non-None; nedovozuje bez_nastaveni uvnitř objektu. Původní HTML na zdroj reaguje vysvětlením nedostupných parametrů či chybějícího vlastního nastavení. Neprovádí se změna skutečného nastavení ani automatická oprava dat.

## CALC-REPORT-EVENING-HYPO-PATTERN — jak vznikne pár

### Výběr a čas

Funkce `_detect_evening_bolus_hypo_pattern` bere již vybrané rychlé dávky a hypo slovníky. Argument daily_profiles je kompatibilní a **nepoužívá se** jako podmínka detekce.

Dávka musí mít místní hodinu **18 včetně až 22 bez**. Pro každou takovou dávku se zvlášť získá DIA a dávky se seskupí podle místního kalendářního **data dávky**. Pořadí vstupů zůstává zachováno.

Hypo musí být přiřazená k pozdnímu večeru nebo noci. Pravdivý příznak se přebírá, absent/None příznak se doplní z místní hodiny, výslovné False brání tomuto fallbacku. Při obou pravdivých příznacích vyhrává pozdní večer. Noční okna pocházejí ze společné definice; samotný helper neodvozuje novou hypo epizodu z několika CGM bodů.

Rozdíl skutečných timestampů se převede na minuty a **nejprve zaokrouhlí na celé číslo**. Potom musí splnit:

    0 < zaokrouhlené_minuty_od_dávky <= DIA_této_dávky

Dávka 20:10 a hypo 22:40 dávají 150 minut, dávka 21:05 a hypo dalšího dne 00:55 dávají 230 minut. Není to rozdíl celých hodin. Zaokrouhlení ale patří před hranice: kladných 20 sekund může dát 0 a vypadnout; 360 minut 29 sekund se zaokrouhlí na 360 a ještě vstoupí do šestihodinového limitu.

### Jeden výskyt za den dávky

Za každý dávkový den vyhraje **první dávka v pořadí vstupu**, pro kterou existuje **první vyhovující hypo v pořadí vstupu**. Výpočet nehledá nejbližší pár a sám seznamy neřadí. Nezaručuje proto výsledek nezávislý na pořadí přímých vstupů. Běžný builder má své řazení; helper je sám nenahrazuje.

Více dávek a více hypo téhož dne nedává automaticky více výskytů. `pattern_count` počítá dávkové dny s párem, `warning` je true od dvou takových dnů. `per_day` však může už při jednom výskytu anotovat příslušný denní graf. Dva odlišné významy příznaku a jednotlivé anotace se nemají slít.

Occurrence nese datum dávky, čas/množství bolusu na jednu desetinu U, čas/nadir hypo, zaokrouhlený odstup, noční okno a použitý limit. `pres_pulnoc` se **kopíruje z hypo epizody**; nevypočítává, zda přes půlnoc vede samotný vztah dávka→hypo. Noční hypo po večerní dávce tak nemusí mít tento příznak true, pokud sama epizoda půlnoc nepřekročila.

Minimální a maximální limit v souhrnu zahrnují **všechny vybrané večerní dávky**, i ty bez páru. Bez večerních dávek jsou None. Datum v per_day je datum dávky, nikoli nutně kalendářní datum pozdějšího hypo.

### Výstup, UI a meze

Čistý vzorec neprovádí IO, neukládá události, nepřepočítává IOB a nemění vstupní seznamy. Main následně doplní per_day anotace do denních profilů. Současný podrobný HTML text výslovně říká časovou souvislost, uvádí okno/limit/původ a nepoužívá dávkovou šipku jako důkaz příčiny. Nejsou tu vlastní klinicky validované „dva dny“ nebo laboratorně změřená DIA; jde o parametry a pravidlo projektu.

## Ověření

Společný výsledek této části a [statistik nalačno](report-nalacno.md) má 63 nových případů. Původní subtype helpery, šablona, Radek a celá čistá EfektivniIobParametry historie byly vybrané původní AST závislosti, nikoli simulovaný výpočet DIA. Ověřen je výběr subtype/původu, historický okamžik, chyby wrapperu, skutečné minuty, noční příznaky, hranice a rounding, pořadí, jedno datum a rozsah limitů. Staré dependency karty a případy se znovu nepřičítají.

**Skutečná efektivní DB služba nebyla volána:** její async odpověď byl výslovný RAM provider. Reportový wrapper a jeho query skutečně běžely s SQLAlchemy a PostgreSQL kompilací, odpovědi byly paměťové; žádná SQL query se neprováděla. Přípravný 60/60 výsledek se nepočítá, finálních 63 přidalo konkrétní okrajové kontroly.

Bez skutečných účtů/dat, aplikace/config/modelů/DB/API, integrací/sítě, celého reportu/HTML/PDF, telefonu/browseru, cache/souběhu/nasazení či klinického převzetí. [Evidence a meze](../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).
