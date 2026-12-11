# Laboratorní hodnoty: jednotky, meze a označení odchylky

**Výpočtová identita:** `CALC-LABS-REF-RANGE` — Červené označení uložené hodnoty mimo přítomné referenční meze.

[Medicínská pravidla](README.md) · [Uživatelský postup](../uzivatel/karta-pacienta.md) · [Uložení a API](../technika/laboratore-a-dokumenty.md)

Karta pacienta zobrazuje zadané laboratorní výsledky a jejich uložené referenční meze. Následující tabulka je přesný výpis výchozích dat aplikace z backend/utils/lab_catalog.py, ověřený 9. října 2026. Nejde o odborně ověřená obecná referenční rozmezí nebo individuální cíle diabetologické léčby. Konkrétní výsledek má používat jednotku a meze uvedené jeho laboratoří; samotný kód aplikace nebere v úvahu metodu, věk ani další klinický kontext.

## Co předvyplní katalog

| Kód a název | Jednotka v kódu | Dolní mez | Horní mez | Skupina | Pole decimals |
|---|---|---:|---:|---|---:|
| hba1c — HbA1c | % | 4 | 5,7 | Diabetes | 1 |
| glucose_fasting — Glykémie nalačno | mmol/L | 3,9 | 5,6 | Diabetes | 1 |
| c_peptide — C-peptid | nmol/L | 0,37 | 1,47 | Diabetes | 2 |
| total_chol — Cholesterol celkový | mmol/L | — | 5 | Lipidy | 2 |
| ldl — LDL cholesterol | mmol/L | — | 3 | Lipidy | 2 |
| hdl — HDL cholesterol | mmol/L | 1 | — | Lipidy | 2 |
| triglycerides — Triglyceridy | mmol/L | — | 1,7 | Lipidy | 2 |
| creatinine — Kreatinin | µmol/L | 62 | 106 | Ledviny | 0 |
| egfr — eGFR | ml/min/1,73m² | 90 | — | Ledviny | 0 |
| acr — Albumin/kreatinin (ACR) | mg/mmol | — | 3 | Ledviny | 1 |
| alt — ALT | µkat/L | 0,1 | 0,73 | Játra | 2 |
| ast — AST | µkat/L | 0,1 | 0,66 | Játra | 2 |
| ggt — GGT | µkat/L | 0,1 | 0,92 | Játra | 2 |
| tsh — TSH | mIU/L | 0,27 | 4,2 | Štítná žláza | 2 |
| ft4 — Volný T4 (fT4) | pmol/L | 12 | 22 | Štítná žláza | 1 |
| vit_d — Vitamin D (25-OH) | nmol/L | 75 | 150 | Ostatní | 0 |

Pomlčka znamená chybějící mez (null), nikoli nulu. Pole decimals patří do katalogového kontraktu; samo nezaručuje zaokrouhlení uloženého výsledku. Server meze automaticky nepřidává. Mobil je převezme do formuláře a uživatel je může změnit nebo vyprázdnit.

## Přesné pravidlo červeného označení

Pro uloženou hodnotu x, dolní mez L a horní mez H platí:

```text
odchylka = (L existuje a x < L) nebo (H existuje a x > H)
```

Rovnost dolní nebo horní mezi se neoznačí jako odchylka. Chybí-li jedna mez, porovnává se pouze druhá. Chybějí-li obě, tato kontrola žádnou odchylku neurčí; neznamená to potvrzení vhodného výsledku. Barva a varovná ikona nejsou samostatný diagnostický algoritmus.

Čistě ilustrační výpočet s vymyšleným markerem: hodnota 5 při mezích 4 a 6 není červená, hodnota 4 také není červená, hodnota 3 je pod dolní mezí. Pravidlo neověřuje jednotku ani pořadí mezí. Backend například dovolí uložit dolní mez 9 a horní 1, takže takový záznam nedává smysluplné referenční rozmezí, i když je technicky přijat.

## Co udělá změna jednotky

Mobil si pamatuje jednotku, ke které byly meze předvyplněné nebo ručně zadané. Porovnání jednotek ořízne okraje, převede písmena na malá a odstraní běžné mezery. Odlišný výsledek obě meze vymaže. Rozdíl pouze ve velikosti písmen či běžných mezerách je nevymaže. Nejde o fyzikální převod ani o obecné sjednocení všech Unicode zápisů jednotek.

Při přepnutí markeru se jednotka i meze společně nahradí hodnotami nového markeru. Číslo výsledku se změnou textu jednotky nepřepočítá. Ruční dopsání mezí je přiřadí právě vyplněné jednotce. API žádnou z těchto vazeb samo nevynucuje; jiný klient musí zajistit konzistenci vstupu.

## Čas a vztah k dalším údajům

Mobilní formulář uloží vybraný kalendářní den jako poledne UTC. Nelze z něj zpětně odvodit skutečný čas odběru. Server vyžaduje čas s pásmem, ale neověřuje, zda je datum v minulosti. Seznam se řadí tímto uloženým časem, nikoli časem přijetí serverem.

Tato laboratorní evidence je samostatná od profilových měření, od CGM a od výpočtu odhadovaného HbA1c/GMI z glukózy. Vložení hodnoty hba1c nepředstavuje automatický přepis všech těchto ukazatelů. Příznak source=doc a propojená příloha nejsou dokladem, že aplikace číselný výsledek ze zprávy automaticky rozpoznala nebo odborně ověřila.

Vlastník výkladu: laboratorní evidence. Serverové schéma a související chování jsou zahrnuty v [izolovaném ověření](../vyvoj/overeni-dokumentace.md#overeni-laboratore); původní výraz barevného porovnání a vybraná těla mobilního formuláře mají také [63 izolovaných kontrol v Dartu](../vyvoj/overeni-dokumentace.md#overeni-laboratore-dart). Odborná přejímka mezí ani skutečný průchod na telefonu nebyly provedeny.

## Zaokrouhlení zobrazení a editace

Zobrazení používá společný _fmtNum s nejvýše dvěma desetinnými místy. Barevné porovnání přitom pracuje s původním číslem před formátováním, takže zdánlivě stejné zaokrouhlené texty mohou mít různý příznak odchylky. Pole decimals katalogu tento helper neřídí.

Stejný helper předvyplňuje editaci. Při uložení bez opětovného dopsání přesnějšího čísla tak z původního 6,1234 vznikne 6,12. Meze se chovají stejně. Tato změna není jen vizuální; formulář odešle zaokrouhlená čísla serveru. Doklad FIND-D3-201 obsahuje konkrétní původní metody a smyšlený příklad. Neplatný nepovinný mezní text se navíc parsuje jako null, což při uložení znamená vymazání dané meze.


## Převzetí do reportu

[Poslední laboratorní hodnoty](../technika/report-laboratorni-souhrny.md) používají první řádek každého markeru v omezeném nejnovějším výběru. Jedna vlastní referenční mez brání doplnění druhé z katalogu. HTML odlišuje laboratorní meze od výchozích mezí aplikace i při stejném datovém flagu. Tato pravidla nepředstavují klinické ověření katalogových mezí.
