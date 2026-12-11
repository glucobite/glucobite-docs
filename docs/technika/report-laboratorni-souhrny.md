# Poslední laboratorní hodnoty a GMI versus měřený HbA1c

[Reporty](reporty.md) · [Zdravotní řady za období](report-zdravotni-rady.md) · [Laboratorní meze](../medicina/laboratorni-meze.md) · [GMI](../medicina/statistiky.md) · [Reference](../reference/backend/report-zdravi-laboratore.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023)

Report rozlišuje poslední známou hodnotu markeru a vývoj manuální řady ve vybraném období. Laboratorní přehled a zdroj HbA1c pro porovnání s GMI se hledají napříč historií, nikoli pouze mezi začátkem a koncem zprávy. Datum odběru proto patří k základnímu výkladu čísla.

## CALC-REPORT-LABS-LATEST — jeden poslední řádek každého markeru

Hlavní dotaz načte lab_results daného účtu v pořadí taken_at sestupně a při shodě id sestupně, nejvýše 1000 řádků. V paměti se pro každý test_code ponechá první výskyt. Nejde o průměr výsledků, výběr „nejlepší“ hodnoty ani hledání poslední hodnoty se známými mezemi.

Omezení 1000 je společné všem markerům. Pokud je poslední řádek určitého markeru až za tisícem novějších záznamů jiných markerů, tento marker se neobjeví. Nevybírá se místo něj starší řádek. Vlastní výběr nemá reportový časový filtr ani samostatné vyloučení budoucího data.

Referenční meze se určují takto:

| Data na řádku | Použitý zdroj mezí |
|---|---|
| Alespoň jedna vlastní mez existuje | Obě pole se převezmou tak, jak jsou; ref_source=lab |
| Obě meze chybějí a kód i jednotka odpovídají katalogu | Výchozí katalogové meze, ref_source=catalog |
| Obě meze chybějí a katalog/jednotka neodpovídá | Meze a flag zůstanou neznámé |

Jednotky se při kontrole shody ořežou od okolních mezer a porovnají bez velikosti písmen. Neprovádí se zde obecný převod jednotek markerů. Jedna vlastní mez zablokuje doplňování druhé z katalogu; aplikace tak nekombinuje dva rozdílné zdroje mezí v témže řádku.

Flag je low při value<ref_low, jinak high při value>ref_high. Při známé mezi a bez překročení je in; přesně na mezi patří dovnitř. Bez mezí je None. Kód sám nevaliduje vzájemnou logiku mezí, klinické okolnosti ani původ skutečně zapsaných hodnot.

Známé markery získají název a počet desetinných míst z původního katalogu. Neznámý test_code se zachová jako název a zůstane bez katalogových mezí a formátovací přesnosti. Výstup se seřadí podle pořadí katalogu, potom neznámé podle názvu. Datum se formátuje v reportové zóně.

Současný HTML spotřebitel rozlišuje původ meze: barevné zvýraznění hodnot mimo rozsah používá pouze pro ref_source=lab. Katalogové výchozí rozmezí je neutrální a výslovně označené jako výchozí rozmezí aplikace, které laboratoř neuvedla. Samotný datový flag proto neznamená stejnou barevnou prezentaci pro oba zdroje. [Meze a jejich původ](../medicina/laboratorni-meze.md).

## CALC-REPORT-GMI-LAB-HBA1C — jak se vybere měřený HbA1c

Pro porovnání se sestaví kandidáti z těchto zdrojů:

| Zdroj | Kandidát | Přednost při stejném místním datu |
|---|---|---:|
| lab_results | Poslední dostupný marker hba1c z předchozího výběru | 2 |
| hba1c_readings | Poslední nesmazané manuální měření daného účtu | 1 |
| Profil | lab_hba1c a lab_hba1c_date, pokud jsou obě hodnoty známé | 0 |

Vyhrává **nejnovější datum**, teprve při shodě dne uvedená priorita. Novější profilový údaj tedy může porazit starší laboratorní záznam. Nejde o trvalou absolutní preferenci laboratoře ani o sloučení či průměrování různých zdrojů. Manuální latest query také nemá reportový časový filtr.

Laboratorní kandidát s jednotkou obsahující řetězec „mmol“ se převádí původním pravidlem:

`HbA1c_% = round(0.0915 × hodnota +2.15,1)`.

Jinak se laboratorní hodnota považuje za procentní a zaokrouhlí se na jednu desetinu. Tato větev je konkrétní softwarem používané rozpoznání jednotky, nikoli univerzální převodník neznámých jednotek. Pro laboratorního kandidáta se navíc požaduje převedená hodnota 3–20 % včetně. Například 53 mmol/mol dá 7,0 %. Výstup ponechá i původní hodnotu/jednotku a příznak konverze.

U manuálního a profilového kandidáta tento konkrétní úsek novou sanity bránu 3–20 nepřidává; závisí na vstupních kontraktech jejich producentů. Kandidáti používají místní datum odběru a porovnávají pouze datum, nikoli čas uvnitř dne napříč různými zdroji.

## Rozdíl, stáří a zobrazení

Výsledek vznikne, pokud existuje kandidát a datové GMI je kladné. Rozdíl v procentních bodech je:

`delta_pct = round(zobrazené GMI_% − zvolený zaokrouhlený HbA1c_%,1)`.

Datový agreement je good při absolutní deltě ≤ 0,3, jinak gmi_higher či gmi_lower. Aktuální HTML tento verdikt ani jeho barvení nepoužívá; rozdíl prezentuje neutrálním číslem. Rozdíl není automaticky důkaz příčiny ani diagnóza.

Days_since_lab je rozdíl dnešního místního data a data kandidáta. Stale=True až při **více než 120 dnech**, nikoli při přesně 120. Pro budoucí datum vyjde záporný počet a stale=False; tento příznak sám nekontroluje správnost data ani nepotvrzuje skutečnou čerstvost. Tyto meze vysvětlují současný výstup, ne klinickou záruku vhodnosti porovnání.

Vlastní HTML navíc používá samostatnou [bránu zobrazení GMI](../medicina/statistiky.md). Samotné vytvoření gmi_lab_hba1c v datovém builderu proto neznamená, že HTML vždy ukáže číslo GMI či rozdíl. Pokud se GMI v prezentaci nevyhodnotí, může ukázat jen měřený HbA1c a vysvětlení chybějícího porovnání. Starší gmi_hba1c_delta z profilového údaje je samostatný kompatibilní výstup; není totožný s tímto výběrem nejnovějšího kandidáta.

Při chybě celého laboratorního bloku se labs_latest i gmi_lab_hba1c nastaví na None, zaznamená se degraded sekce labs a provede se pokus o rollback. Dokumentační ověření příslušné celé transakční zotavení nespouštělo; jeho testy používají jen původní vymezené části a paměťové odpovědi.

## Ověření

Společný výsledek 51/51 pokrývá také [tlak a zdravotní řady](report-zdravotni-rady.md). Laboratorní případy ověřily první výskyt, referenční meze a shodu jednotek, ostré překročení a přesné hranice, katalogové pořadí i neznámé kódy, převod a sanity bránu HbA1c, data versus priority, rounding rozdílu a hranici stáří 120/121 dnů. Query se kompilovalo pro PostgreSQL včetně účtu, pořadí a limitů; skutečný filtr či řazení DB se neprováděly.

Původní katalogový literál pouze dokládá výchozí údaje softwaru. Ověření výpočtu z něj nedělá klinicky schválené individuální meze. Běžely původní helpery/callbacky a přesné latest/candidate fragmenty, nikoli celý main core nebo HTML. Modely byly sloupcové nosiče, výsledky předvybrané paměťové seznamy a dnešní datum explicitní fixture. Bez skutečných pacientských dat, DB, účtu, API, telefonu, sítě, cache/souběhu, nasazení či klinického převzetí.
