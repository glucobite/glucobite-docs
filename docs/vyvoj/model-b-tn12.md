# Model B: TN12, výběr jídel a hypotéza pozdního růstu

[Vývoj](README.md) · [M0](model-b-m0.md) · [Makro experiment](model-b-makro-experiment.md) · [Další kohorty](model-b-dalsi-kohorty.md) · [Reference funkcí](../reference/backend/model-b-nove-kohorty.md)

ID: `WORKFLOW-MODEL-B-TN12`. Platnost podle [snímku V1](../zmeny/vydani.md). Skript `backend/scripts/nightly_model_b_tn12.py` zkoumá, zda zdroj označený v projektu TN12 obsahuje dostatečně úplné trojice jídlo–fyzická dávka–měřený výsledek. Dále popisuje souvislost zaznamenaného tuku s pozdním růstem glukózy. Neučí dávkovací model a nevydává doporučení pacientovi.

Označení „pizza hypotéza“ je název výzkumné otázky. Skript nehledá v názvu jídla pizzu: porovnává skupiny podle číselného pole tuku. Výstup je observační asociace. Ani kladný rozdíl nedokazuje, že změna dávky nebo jejího načasování zlepší průběh.

## Zdroj, jeho identita a meze původu

Výchozí archiv se jmenuje `DirecNet_P_Metabolic_Control_Study.zip`. Skript vyžaduje přesný SHA-256 archivu i `NIGHTLY-MODEL-B-TN12-FROZEN-SPEC.json`; nesoulad vyvolá chybu před propojením výsledků. Samotný JSON specifikace se však neparsuje do výpočtových parametrů. Prahy, výběr jídel i bootstrap jsou implementované přímo v kódu.

Veřejný seznam JAEB spojuje protokol P s výzkumem metabolické kontroly při vzniku diabetu a uvádí období 1. listopadu 2008 až 15. října 2013, NCT00891995. Textové pole specifikace obsahující rok 2005 proto není doložené datování této kohorty. [JAEB: přehled protokolů DirecNet](https://public.jaeb.org/direcnet/stdy/).

Protokol, archiv, výzkumný skript a konkrétní běh mají vlastní data vzniku. Pevné `RUN_DATE = 2026-07-21` v reportu není čas skutečného spuštění. Tato dokumentace ověřila metadata a kód; zdrojový pacientský archiv neotevírala a jeho deklarovaný hash znovu nepočítala.

Ze ZIP se vybírají čtyři přesně pojmenované tabulky:

| Místní název | Tabulka v `DirecNet - P Metabolic Control Study/DataTables/` | Použití |
|---|---|---|
| `meals.txt` | `vwP_PCLMealData.txt` | čas, typ jídla a gramy sacharidů, bílkovin a tuku |
| `insulin.txt` | `vwP_PCLInsulinData.txt` | čas a kladné fyzické bolusy |
| `cgm.txt` | `vwP_PDataCGM.txt` | senzorová měření v mg/dl |
| `roster.txt` | `vwP_PtRoster.txt` | rozbalení a otisk; vlastní analýza ji nečte |

Extraktor zapisuje přes dočasný soubor, provede flush/fsync, ověří délku a nahradí cíl. Existující rozbalený soubor ale **znovu použije, pokud má správnou délku**. Obsah proti členu ZIP v tomto případě neporovnává. Později uložený hash použitého souboru umožňuje zjistit, co se četlo, sám však nedokazuje shodu s archivem. Syntetická záměna tří bajtů za jiné tři bajty zůstala při opakované extrakci zachována.

## Časy, měření a jednotky

CGM se čte po 250 000 řádcích. Chybějící identifikátor osoby, čas či hodnota se vyřadí; číselné hodnoty musí být včetně hran 9–720 mg/dl a čas musí být parsovatelný. Sdílený helper Modelu C ještě odstraní neplatné časy a ne-konečná čísla, setřídí data a při více hodnotách ve stejném čase použije **minimum**. Počet `finite_cgm_rows` je před sloučením duplicit.

Časy jsou převáděny na celočíselné nanosekundy bez samostatně doloženého převodu lokálního pásma studie. Všechny párované tabulky proto musí používat shodnou časovou základnu. Nepracuje se zde s odděleným časem doručení dat. Parsování `NaT` v jednoduchém meal/dose helperu může vrátit minimální int64; úplná kontrola času v této cestě není stejná jako u CGM.

Hodnoty CGM zůstávají uvnitř oken v mg/dl. Rozdíly průměrů a výšky vrcholu se převádějí na mmol/l dělením 18. Hranice TIR je přesně 70–180 mg/dl včetně, nikoli předem zaokrouhlená 3,9–10,0 mmol/l. Dolní meze se proto nemají bez poznámky zaměňovat mezi výpočty.

## Podmínky měřeného čtyřhodinového výsledku

Čas nula je čas jídla. Nejbližší měření před ním nebo přesně v něm musí být nejvýše deset minut staré; slouží jako výchozí glukóza. Ve vlastním okně 0 až +240 minut včetně se požaduje:

| Podmínka | Přesná hranice |
|---|---|
| počet skutečných bodů | nejméně `ceil(0,8 × 49) = 40` |
| první bod | nejpozději v +10 min |
| poslední bod | nejdříve v +230 min |
| největší vnitřní mezera | nejvýše 10 min |
| časné okno +60 až +120 | nejméně 6 bodů, obě hrany včetně |
| pozdní okno +180 až +240 | nejméně 6 bodů, obě hrany včetně |
| okno TIR +60 až +240 | nejméně 18 bodů, obě hrany včetně |

Nic se nedoplňuje interpolací. Čtyřicet bodů bez potřebného rozložení nestačí. Pětiminutová očekávaná řada má 49 bodů včetně obou krajů; požadavek 80 % je odvozený od této pevné řady.

Primárním výsledkem je `průměr CGM [+180,+240] − průměr CGM [+60,+120]`, dělený 18. Například průměry 126 a 90 mg/dl dávají +2 mmol/l. TIR je podíl přijatých bodů v rozsahu, nikoli časově vážený integrál. Vrchol je maximum v celém okně 0–240; při shodě se vezme první výskyt. Excursion je rozdíl vrcholu a výchozí glukózy.

L1 znamená souvislý běh hodnot **pod 70**, L2 **pod 54 mg/dl**, s rozestupy nejvýše deset minut a rozdílem prvního a posledního času alespoň patnáct minut. Přesná rovnost prahu se za nízkou hodnotu nepočítá. Čtyři body po pěti minutách pokrývají patnáct minut; tři jen deset. Běh začínající přesně při jídle se počítá. To je jiná definice než některé labely [C/L2 auditu](model-b-l2-audit.md), které vyžadují nový začátek až po rozhodnutí.

## Jednoznačné jídlo a fyzická dávka

Inzulinový parser ponechává konečné kladné bolusy a řadí je podle času. Parsuje množství v jednotkách, žádnou bazální rychlost z něj neodvozuje. Dva totožné dávkové řádky samostatně neslučuje; součet proto předpokládá správnou zdrojovou tabulku.

Jídlo má identitu `(osoba, čas)`. Shodné opakované řádky se započítají jednou a přebytky se uvedou jako duplicity. Pokud se ve stejném čase liší typ jídla nebo některá makroživina, všechny řádky této identity se vyřadí jako nejednoznačné. Neprovádí se domnělé sčítání fragmentů jídla.

Z dalšího výběru vypadne léčba hypoglykemie označená `hypotx`/`hypo tx`, nekonečné či neplatné sacharidy a sacharidy ≤0. Jiné další jídlo ostře po aktuálním čase a nejpozději v +240 minutách aktuální epizodu vyřadí. Tento překážející záznam může být sám svačinou, léčbou hypoglykemie nebo později odmítnutým jídlem; časový seznam vzniká před jejich konečným filtrováním.

Po splnění CGM okna musí existovat alespoň jeden bolus od −45 do +30 minut včetně. Sečtou se všechny kladné bolusy v tomto intervalu. `prebolus_min = čas jídla − čas prvního bolusu`: kladná hodnota znamená podání před jídlem. Další dávky **po +30 až do +240 včetně** se vedou jako pozdější inzulin a rušivý faktor; epizodu automaticky nevyřazují. Dávka v +30 patří ještě k párovanému bolusu, v +31 již k pozdějšímu.

Přijatá trojice nesmí použít již použitý bolus a její začátek musí ležet ostře za koncem předchozího přijatého outcome téže osoby. Tyto kontroly doplňují odmítnutí dalšího jídla v okně. Nevytvářejí ale randomizovaný experiment ani úplnou rekonstrukci IOB.

## Základní a makroživinová množina nejsou stejné

Aktuální kód může přijmout svačinu a jídlo bez bílkovin či tuku do **základních čistých trojic**. Makroživinová podmnožina teprve vyžaduje typ breakfast/lunch/dinner a obě pole odlišná od None. Ani zde ovšem není podmínkou konečnost tuku a bílkovin: `NaN` může projít a tuk NaN spadne do prostřední skupiny. Nečíselný text v těchto dvou polích může naopak ukončit celý parser chybou.

Zmrazená specifikace žádá konečné všechny tři makroživiny a vyloučení svačin. Popis zde zachycuje skutečné rozdílné chování obou množin; samotná kontrola hashe specifikace jeho shodu nezajišťuje. Počet „macro clean“ tudíž nelze bez další validace vykládat jako počet úplných konečných nutričních měření.

## Tuková asociace a popisná regrese

Nízký tuk je ≤15 g, vysoký ≥35 g. Prostřední skupina do primárního kontrastu nevstupuje. Potřebné jsou obě tukové skupiny a alespoň dvě osoby. Bodový rozdíl je průměr výsledků všech vysokotučných jídel minus průměr všech nízkotučných jídel, tedy s váhou podle počtu jídel.

Bootstrap 5 000krát vybírá osoby s opakováním, vždy se všemi jejich vybranými jídly; seed je 20260721. Výběry bez obou tukových skupin zahodí. Interval tvoří kvantily 2,5 a 97,5 %. Směrová brána projde pouze při dolní mezi ostře nad nulou. Kód **nevyžaduje, aby každá osoba měla obě skupiny**; jde o shlukový bootstrap populačního rozdílu, nikoli automaticky o párovaný rozdíl uvnitř každé osoby. Slovo „paired“ ve specifikaci tuto vlastnost samo nezavádí.

Sekundární OLS regrese potřebuje alespoň třicet řádků s oběma makroživinami odlišnými od None. Vysvětluje stejnou pozdní deltu pomocí tuku/10 g, bílkovin/10 g, sacharidů/10 g, výchozí glukózy v mmol/l, párovaných a pozdějších jednotek inzulinu, konstanty a indikátorů osob kromě první. Vrací koeficient tuku a bílkovin na deset gramů. Nenabízí intervaly spolehlivosti, nezávislou predikční validaci ani kauzální účinek. Ne-konečné hodnoty může odmítnout až numerická knihovna.

## Co otevře M1 a co zůstává uzavřeno

Zdejší brána podpory musí splnit současně čtyři požadavky: nejméně 300 čistých trojic, nejméně 20 osob, nejméně 20 jídel v každé z nízké/vysoké tukové skupiny a nejméně 20 trojic **v každé ze čtyř** časových skupin. Časové skupiny jsou `>15` minut před jídlem, `0 až 15` před, `více než 0 až 15` po a `>15` po. Nula patří do skupiny před/ve chvíli jídla.

Tato brána posuzuje podporu dat. Nezahrnuje kladný tukový signál; ten je reportován odděleně. Při úspěchu vrací `GO_MODEL_B_M1_RETRY`, jinak `STOP_AT_M0_NO_M1_M2_PROMOTION`. Úspěch není schválení produkčního dávkování. `serving_approved` zůstává false a tento skript M1 ani M2 netrénuje. Nejde o univerzální bránu aktuálního [M1 backtestu](model-b-m1.md).

## Výstupy, chyby a ověření

Hlavní funkce vytvoří JSON s analýzou, cestou, velikostí a hashem každé rozbalené tabulky a Markdown shrnutí. Zápisy využívají společný ověřovaný atomický zápis jednotlivého souboru; oba výstupy dohromady nejsou transakce. Vlastní manifest mimo JSON nevzniká. Cesty ingestu se serializují relativně ke kořeni repozitáře, takže libovolná vnější cílová cesta může při reportování selhat.

Chybějící člen ZIP, chybná tabulková struktura, nečíselné nutriční pole či chyba disku se mohou přenést jako výjimka. Hlavičky guardrails v reportu jsou deklarace orchestrátoru; tento skript sám nezavádí nový holdout split. Čísla historického kohortního reportu nejsou výsledkem dokumentačního ověření.

Dokumentační ověření s doplňkovými kohortami má **73 úspěšných syntetických kontrol**: skutečné parsování tabulek, oba úplné analyzátory, časové a číselné hranice, duplicity, lokální extrakci, NumPy bootstrap a malou OLS regresi. Hlavní příkaz a reportové renderery byly přečteny, nebyly spuštěny nad kohortou. Výsledky, vstupy a otisky jsou vedeny v interní evidenci dokumentace; nejde o klinickou validaci.
