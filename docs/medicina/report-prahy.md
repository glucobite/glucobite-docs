# Barvy, cíle a meze interpretace reportu

[Medicínská příručka](README.md) · [Statistiky](statistiky.md) · [Uložené reporty](../technika/report-snimky.md) · [Reference helperů](../reference/backend/report-prahy.md)

**Karta CALC-REPORT-PRAHY.** Aktivní prezentační pravidla serverového reportu, ověřená proti [dokumentovanému snímku a vydání](../zmeny/vydani.md). Vlastník oblasti: reporty a odborný posuzovatel. Technická kontrola 18. října 2026; klinické převzetí této implementace neproběhlo.

Barva je výsledkem konkrétního porovnání. Sama nepotvrzuje správnost všech vstupů, příčinu potíží ani vhodnost léčby. Tato karta popisuje **přiřazení barvy či popisku k již připravenému číslu**. Výběr CGM, časové váhy, mezery a výpočet podílů mají vlastní [statistickou kartu](statistiky.md). Zde se podíly z původních měření znovu nepočítají.

## Dvě rozmezí TIR

**Osobní TIR** říká, jaká část zpracovaných dat patří do rozmezí nastaveného v profilu. **Standardní TIR** používá pevně 3,9–10,0 mmol/L. Stejné měření může patřit do jednoho rozmezí a do druhého už ne; rozdílná procenta tak sama nejsou chybou. Hlavní přehled používá osobní cíl, vedlejší číslo poskytuje společné měřítko. U každého čísla je proto třeba číst také jeho meze.

Poznámka o obou měřítkách se skryje při chybějícím standardním TIR nebo při přesně nulovém počtu CGM čtení. Známé 0 % je jiný stav a může se zobrazit. Neznámý počet čtení sám tuto poznámku neskryje. Helper předpokládá, že producent již ověřil konzistenci metrik.

Funkce `is_standard_tir_range` porovnává **obě** meze s 3,9 a 10,0: absolutní odchylka každé musí být menší než 0,05 mmol/L. Jde o programovou toleranci, nikoli přesnou rovnost rozmezí. Před porovnáním se nezaokrouhluje. Na nominální hranici působí binární reprezentace čísla: 3,85 projde, zatímco 3,95 ne. Sonda nepředstavuje tvrzení, že uživatelské rozhraní běžně nastavuje tyto meze.

Text „obě čísla jsou proto stejná“ se vybírá podle mezí, **nikoli ověřením rovnosti dodaných procent**. Stejnost výpočtu musí zaručit datový producent; tolerance mezí ani samotná poznámka ji nedokazují. Vysvětlivka má neutrální pozadí.

## Přesná pravidla barev

| Místo a vstup | Pravidlo programu | Význam a podmínka |
|---|---|---|
| Standardní TIR, % | ≥ 70 zelená; < 70 žlutá | Jediný práh, žádný další stupeň při 50 %; osobní odlišné rozmezí se proti němu nemá hodnotit |
| CV v historii reportů, % | ≤ 36 zelená; > 36 žlutá | Relativní variabilita již vypočtená z dat; nejde o samostatný alarm |
| Podíl času pod 3,9 mmol/L, % | Červená při ≥ 4; při příznaku senior při ≥ 1 | Číselný cíl je naopak „méně než“ tato hranice |
| Podíl času pod 3,0 mmol/L, % | Červená při ≥ 1 | Procento času není počet jednotlivých epizod |
| Žlutá větev rizikové heatmapy, TAR v % | ≥ 25 a horní mez buňky odpovídá 10,0 s odchylkou < 0,05 | Při jiné osobní horní mezi není podíl automaticky standardním TAR |

Porovnává se **dodané číslo před formátováním v helperu**. Pokud už jej datový producent zaokrouhlil, tato vrstva jeho původní přesnost neobnoví. Například vstup 69,99 % patří do žluté větve, i když následný text s jedním desetinným místem může vypadat jako 70,0 %. Při přesně 70 % vrátí program zelenou a štítek splnění.

Prahy TBR/TAR se čtou ze společné tabulky `SEMAFOR_PRAHY_B207` v `backend/routers/export_report.py`: pod 3,0 → 1 %, pod 3,9 → 4 %, senior pod 3,9 → 1 %, nad 13,9 → 5 %, nad 10,0 → 25 %. Renderer tak pro text a barvu nepoužívá dvě různé kopie. Tato tabulka sama neprovádí kontrolu dostupnosti dat nebo výběr věkové skupiny.

Chybějící podíl `None` vrací v predikátu TBR i žlutého TAR `False`. To znamená **nezapnout tuto varovnou větev**, nikoli potvrdit splnění cíle. Celý renderer musí nedostupnost vyjádřit zvlášť. TIR helper naopak `None` nepřijímá; chybějící standardní TIR v historii dostane „nelze hodnotit“ před jeho voláním. Nulový známý podíl zůstává platným číselným vstupem.

## Co podporují odborné zdroje a co je volba projektu

Konsenzus L4-01 vymezuje standardní pásma a v tabulce 3 pro dospělé T1/T2 uvádí TIR **> 70 %**, TBR pod 3,9 **< 4 %**, pod 3,0 **< 1 %**, TAR nad 10,0 **< 25 %** a nad 13,9 **< 5 %**. Odlišuje starší/vysoce rizikovou skupinu; nedává univerzální individuální cíl každému člověku. [Battelino et al., tabulky 2–3](https://pmc.ncbi.nlm.nih.gov/articles/PMC6973648/).

Novější ADA 2026 v tabulce 6.2 zachovává pro většinu dospělých **> 70 %** a CV **≤ 36 %**, přičemž pro starší osoby se složitějším zdravotním stavem uvádí odlišné cíle. Číselná shoda prahu proto neznamená shodu všech podmínek použití. [ADA 2026, oddíl 6](https://diabetesjournals.org/care/article/49/Supplement_1/S132/163927/6-Glycemic-Goals-Hypoglycemia-and-Hyperglycemic).

**Přesná rovnost 70 % je dokumentovaný rozdíl:** program používá `>=`, uvedené dvě tabulky `>`. V dokumentaci je zachováno skutečné chování softwaru; rozdíl má nález FIND-D3-609 a není vydáván za doslovné převzetí citované nerovnosti. Změna programu ani individuálního léčebného cíle nebyla součástí této práce.

Studie L4-08 hodnotila variabilitu u 376 osob s diabetem; hranice CV 36 % souvisela s častější hypoglykémií nad touto hodnotou, zvláště při inzulinové léčbě. Vybrané metody, výsledky a omezení byly přečteny v autorském accepted manuscriptu; rozsah a meze přezkumu uvádí [bibliografie L4-08](zdroje.md#l4-08). Studie nepředstavuje validaci barev nebo kompletního GlucoBite. [Monnier et al., původní abstrakt](https://pubmed.ncbi.nlm.nih.gov/28039172/).

**Přepnutí TBR při věku ≥ 65 let je pravidlo projektu.** V exportu jej provádí `vekova_skupina`: od 65 let `senior`, do 18 let `pediatrie`, jinak `dospeli`; chybějící věk má větev dospělých. Renderer přebírá skupinu. Samotný helper `cil_pod_3_9_d21` datum narození nečte. Pediatrická větev zde číselně ponechává 4 %; tato karta není odborným schválením dětských cílů.

ADA 2026 v doporučeních 13.7a–c rozlišuje zdravotní, funkční a kognitivní stav staršího člověka. Samotný věk 65 let není ekvivalentem této klasifikace. Výběr individuálního cíle se nedá odvodit pouze z programového příznaku. [ADA 2026, oddíl 13](https://diabetesjournals.org/care/article/49/Supplement_1/S277/163928/13-Older-Adults-Standards-of-Care-in-Diabetes-2026).

Barvy, tolerance 0,05, automatické přepnutí věkem a používání celodenních prahů pro kratší bloky jsou vlastní aplikační volby. Citace čísla sama nevaliduje jejich spojení. Podrobnosti dostupnosti zdrojů a omezeného vyhledání oprav uvádí [bibliografie](zdroje.md).

## Heatmapa průměru není mapa epizod

| Průměr buňky, mmol/L | Barva |
|---|---|
| Chybí | Šedá „bez dat“ |
| < 3,9 | Červená |
| 3,9 až 10,0 včetně obou hranic | Zelená |
| > 10,0 až 13,9 včetně horní hranice | Oranžová |
| > 13,9 | Červená |

Používají se pevné standardní meze, nikoli aktuální osobní cíl. Průměr uvnitř rozmezí může vzniknout i z výrazně kolísajících hodnot. Zelený průměr proto nepotvrzuje nepřítomnost hypoglykemických epizod; tento helper vůbec nepočítá jejich délku nebo četnost. Legenda odkazuje na pásma L4-01, což samo není důkazem klinické vhodnosti každé agregace.

Heatmapa SD má **neutrální světlou až tmavou škálu**: < 0,5; 0,5 až < 1; 1 až < 1,5; 1,5 až < 2; ≥ 2 mmol/L. Přesná rovnost přechází do následujícího tmavšího odstínu. Tmavší znamená větší číselný rozptyl; prahy odstínů nejsou klinické kategorie „bezpečné“ či „rizikové“. Chybějící SD má samostatnou šedou barvu.

## Syntetické příklady a meze

| Vstup | Nezávisle určená větev |
|---|---|
| Standardní TIR 70,0 % | `70 >= 70`, zelená |
| Standardní TIR 69,99 % | Pod prahem, žlutá před formátováním |
| TBR pod 3,9 = 1,0 %, senior | `1 >= 1`, červená |
| Stejný TBR, běžná větev | `1 < 4`, tuto červenou větev nezapne |
| TBR chybí | Predikát False; chybějící údaj se nesmí vydat za nulu |
| TAR 30 % nad osobním cílem 9 mmol/L | Žlutý standardní TAR helper False, protože mez není 10 |
| Průměr 10,0 mmol/L | Zelený interval; 10,001 již oranžový |
| SD 1,5 mmol/L | Čtvrtý, tmavší odstín; bez klinického štítku |

Očekávání jsou přesná pro podmínky větví; tolerance se používá pouze tam, kde ji má samotný algoritmus. Samostatné sondy neplatných vstupů ukázaly, že helpery nejsou úplné validátory. Například NaN může u různých funkcí přepadnout do barevné větve a chybný řetězec může vyvolat výjimku. To není doklad výskytu takových hodnot v běžných pacientských datech. Validaci producenta je nutné hodnotit odděleně.

## Ověření a návaznosti

166 kontrol vykonalo původní pravidla a [renderer uložených snímků](../technika/report-snimky.md), sdílené konstanty a věkový selector. Použilo pouze syntetické hodnoty, skutečný Fernet se smyšleným klíčem v paměti a původní číselné helpery. Citace byly explicitní testovací značky. Nešlo o celý HTML report, databázový průchod, telefon, prohlížeč ani klinickou studii. [Důkaz a meze kontroly](../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

## Stejné barvy v Pythonu a JavaScriptu

Původní webová šablona z těchto konstant vytváří hmColorAvg a hmColorSd; druhá funkce dostává posloupnost podmínek vygenerovanou serverem. Nejde o ručně přepsaný třetí seznam prahů. Porovnání 16 syntetických vstupů včetně každé hranice a chybějící hodnoty prokázalo shodu obou barevných funkcí s Pythonem.

hmBuild(mode) sestaví mřížku 7 dní týdne × 24 hodin. Slovník buněk používá dvojici weekday/hour; pozdější duplicitní klíč by přepsal předchozí položku. U méně než tří záznamů může skrýt vytištěné číslo, **ale barvu vybírá z dodaného průměru/SD i tak**. Prázdná číselná buňka tedy sama neznamená, že nemá barevný podklad. Chybějící dvojice má náhradní null hodnoty a počet 0.

hmSwitch(mode) znovu sestaví tabulku a přepne vzhled tlačítek, legendy a vysvětlení SD. Po načtení skriptu se sestavuje průměr. Bílý text má červený průměr mimo 3,9–13,9 a SD od 1,5 mmol/L; jde o čitelnost, nikoli další zdravotní klasifikaci. Skript není obecný validátor libovolných typů vstupu.

Celá sekce v nadřazené šabloně vyžaduje alespoň 50 obsazených buněk; samotné čtyři JavaScriptové funkce tuto bránu nepočítají. Číselná barva, minimum řádků v buňce a minimum obsazených buněk celé mřížky jsou tři odlišná pravidla. Brána 50 byla přečtena v šabloně, celý _build_html zde nebyl spuštěn.

**49/49 kontrol JavaScriptu** proběhlo v Node VM s výslovným nosičem DOM, přesným původním skriptem a původním generátorem prahů. Zahrnují i přepnutí režimu, 168 buněk, nulu, null, chybějící dvojici, počet 2 a kontrast textu. Jde o kontrolu softwarové shody; ne o skutečný průchod prohlížečem nebo validaci klinického významu heatmapy.

## Od barvy k původním měřením

[Semafory částí dne a malá mapa](report-semafory.md) doplňují výpočet jmenovatelů, pokrytí a skutečné podmínky vykreslení. Malá mapa má jiné časové skupiny a početní vážení než semafory. Při jiné osobní horní mezi zůstává zelený štítek V cíli i bez posouzení vysokých hodnot; konkrétní reprodukci a význam popisuje FIND-D3-612 v této navazující kartě.
