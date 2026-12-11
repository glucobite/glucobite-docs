# Statistiky jídel, časování bolusu a úplnost podkladů

**Výpočtové identity:** `CALC-BOLUS-TIMING-API` — Agregace minut dávka minus jídlo; `CALC-DATA-QUALITY-API` — Skóre tří podmínek dostupnosti; `CALC-MEAL-DOSE-GROUP-API` — Statistiky jednotlivých dávek podle současné kategorie.

[Technika](README.md) · [Statistiky v telefonu](../uzivatel/statistiky.md) · [Odezva jídla](../medicina/auc-odezva-jidla.md) · [Reference funkcí](../reference/backend/statistiky-jidla-api.md) · [Kontrakt API](../api/operace/statistics.md)

**TECH-STATISTICS-MEALS-API.** Tento modul čte uložené výsledky vyhodnocení jídel a agreguje navázané dávky. Čtecí dotaz sám nepočítá novou odezvu CGM ani nepředepisuje dávku. Všechny operace vycházejí z identity přihlášeného účtu; ostatní klientem předané identifikátory uživatele zde nejsou parametrem.

## Kudy se dostane výsledek do statistik

```mermaid
flowchart LR
  E[Záznam jídla a navázaná dávka] --> A[Výpočet odezvy jídla]
  G[Vybraná řada CGM] --> A
  A --> R[MealResponse a MissedBolusEvent]
  R --> S[Čtení odezvy a časování]
  E --> K[Agregace dávek podle současné kategorie]
  K --> M[Statistiky v telefonu]
  P[Požadavek přepočtu] --> L[Úloha a zámek účtu]
  L --> A
```

Diagram ukazuje různé cesty. Kategorie dávek se čtou přímo z jídel a dávek; nepotřebují existující MealResponse. Naproti tomu souhrn časování počítá jen jídla, pro která uložená odezva existuje. Mobilní karta kategorií proto nemusí mít stejný počet jídel jako tento souhrn. [Výpočet AUC](../medicina/auc-odezva-jidla.md) má vlastní podmínky vhodného vstupu.

| Operace pod `/api/v1/statistics` | Parametry HTTP | Účinek |
|---|---|---|
| GET `/meal-responses` | days 30, 7–90; clean_only=false | Uložené odezvy vybraných jídel. |
| GET `/missed-bolus` | days 14, 7–90 | Uložené nálezy, včetně potvrzených. |
| GET `/bolus-timing` | days 30, 7–90 | Počty a časování z uložených odezev. |
| GET `/data-quality` | days 14, 7–90 | Tři příznaky a jejich procentní souhrn. |
| GET `/meal-dose-stats` | days 30, 7–365 | Rychlé dávky navázané na jídla podle kategorií. |
| POST `/recalculate-meals` | Bez těla a bez volby období. | Zařazení úplného historického přepočtu, HTTP 202. |

Číselné meze v tabulce vynucuje HTTP vrstva. Přímé Python volání je samo nekontroluje. Čtecí operace nemají stránkování ani lokální cache. Opakované čtení samo nezapisuje, ale jeho výsledek se může změnit po synchronizaci, opravě zdrojových záznamů nebo přepočtu. Chyba databázového dotazu není převáděna na platný prázdný seznam.

## Odezva patří k času jídla

MealResponse obsahuje glykémii před jídlem a vrchol v mmol/l, plochu nad výchozí hodnotou v mmol/l·min, čas vrcholu a bolusu v minutách, procento pokrytí CGM a příznak čisté odezvy. Calculated_at uvádí dobu přepočtu. Význam a podmínky vzniku hodnot jsou v matematické kartě; čtecí schéma je znovu nepřepočítává.

Výběr období používá timestamp zdrojového MealEvent. Přepočet včera zaznamenaného jídla nezmění jeho datum a dnešní přepočet starého jídla je nezařadí do posledního týdne. Smazané jídlo je z tohoto výběru vyloučeno. Výsledky jsou od nejnovějšího jídla. Clean_only=true přidá filtr is_clean; neprokazuje samo úplné pokrytí CGM ani správnost všech vstupů. Při běžné hodnotě false se vracejí i nečisté odezvy.

Odvozený záznam se vybírá podle vlastníka MealResponse a navázaného jídla. Dotaz nemá druhou nezávislou podmínku MealEvent.user_id. Konzistenci vazby proto musí zajistit zápis. Syntetický nekonzistentní pár prošel čtecím dotazem; toto ověření neprokazuje možnost takový pár vytvořit prostřednictvím běžného API.

Dolní časová mez je včetně; horní mez now v těchto jídelních dotazech chybí. Syntetický budoucí záznam se proto zahrnul. Nejde o tvrzení, že skutečná data takové záznamy obsahují. Při porovnání s CGM souhrnem, který budoucnost výslovně vyřazuje, je tato odlišnost významná.

## Nález chybějícího bolusu je odvozený záznam

GET missed-bolus vrací záznamy účtu podle vlastního timestampu, od nejnovějšího. Neodstraňuje confirmed=true a nespojuje MealEvent kvůli kontrole smazání. Za odstranění neplatného odvozeného nálezu tedy odpovídá zapisující a přepočítávací služba, ne tento čtecí handler. V testu se vrátil i nález spojený se smazaným syntetickým jídlem.

Confirmed je samostatný příznak záznamu. Tento GET jej nemění. Severity je ve schématu řetězec, nikoli výčet omezený validátorem tohoto modelu. Prázdný seznam znamená, že dotaz nenašel odpovídající uložený nález; nedokládá úplné zaznamenání všech dávek ani nepřítomnost skutečně vynechané dávky.

<a id="report-timing-api-counts"></a>
## Časování: tři počty netvoří rozklad

Časování vzniká jako celé minuty `čas navázané dávky − čas jídla`. Záporná hodnota znamená dávku před jídlem, nula známý nulový odstup a kladná dávku po jídle. Produkující služba používá `int`, tedy zkrácení necelé minuty směrem k nule. Pokud je navázáno více vhodných dávek, vybírá nejbližší. Zdejší agregace čte již uložený výsledek.

Total_meals je počet vybraných odezev, nikoli všech zapsaných jídel. Meals_with_bolus znamená známý bolus_timing_min; hodnota 0 se počítá. Meals_without_bolus znamená chybějící odstup v této sadě, ne důkaz nepodané dávky. Průměr a medián používají pouze známé odstupy a zaokrouhlují na jedno místo. Bez známé hodnoty jsou oba null.

| Název pole | Přesná podmínka v minutách |
|---|---|
| early_bolus_count | t < −5 |
| late_bolus_count | t > 15 |
| optimal_count | −15 ≤ t ≤ 0 |

Například −10 minut se počítá do early i optimal. Hodnoty 1 až 15 minut se nepočítají do žádného z těchto tří polí. Není správné z nich vytvářet koláč se součtem 100 % nebo předpokládat, že jejich součet musí odpovídat meals_with_bolus. Názvy a hranice jsou vlastní klasifikace implementace; dokumentace je nepředkládá jako individuální léčebný cíl.

## Úplnost: skóre tří podmínek

Výpočet používá tři odpovědi ano/ne:

1. Existuje alespoň jeden ISFEstimate daného účtu? Stáří, časový blok, počet vzorků ani spolehlivost se zde nehodnotí.
2. Je počet nesmazaných jídel od dolní časové meze alespoň days/2?
3. Je počet dlouhých dávek long, nesmazaných a bez prostřiků, od stejné meze alespoň days/2?

Výsledek je `round(100 × (I + J + B) / 3, 1)`, kde každé písmeno je 0 nebo 1. Možné hodnoty jsou 0;33,3;66,7;100 %. Nejde o podíl vyplněných polí, pokrytí CGM ani ověření kompletní zdravotní historie. Počítají se řádky, nikoli různé dny. Sedmidenní okno potřebuje alespoň 4 jídla a4 dlouhé dávky; jejich rozložení mezi dny tento výpočet nekontroluje. Budoucí řádky nejsou zvlášť vyřazeny.

Varovné texty jsou pevně přiřazené k nesplněné podmínce. Například hláška o nezaznamenaném bazálním inzulínu může vzniknout i při třech platných dlouhých dávkách za sedm dní, protože neprošly četnostním prahem. Text o chybějícím ISF připisuje absenci nedostatku izolovaných korekcí, ale samotný dotaz skutečný důvod absence nezjišťuje. Při vysvětlování výsledku se proto řiďte doloženou podmínkou, nikoli širším doslovným závěrem hlášky.

Tato karta popisuje konkrétní endpoint data-quality. Jiné pole quality v reportu nebo dohledový stav zdroje může mít jiný výpočet; podobný název není důvod je ztotožnit.

<a id="report-category-source"></a>
## Kategorie: průměr dávky a počet jídel jsou různé veličiny

Výběr začíná u nesmazaných jídel účtu ve zvoleném období. Vezme jen rychlé dávky, které na ně výslovně odkazují přes meal_event_id; smazané dávky a prostřiky vyřadí. Korekce bez vazby na jídlo sem nepatří. Čas dávky není samostatně omezen, takže dávka mimo období se může zahrnout, pokud patří k zahrnutému jídlu. Dotaz dále nekontroluje shodu vlastníka dávky; opírá se o konzistenci uložené vazby.

Kategorie je současný název přes Meal.category_id a MealCategory.name. Historické category_snapshot se v tomto dotazu nepoužívá. Přejmenování nebo přeřazení katalogového jídla tedy může změnit skupinu starší události, i když její uložený snímek zůstane stejný.

Počet jídel je COUNT DISTINCT MealEvent.id. Průměr, minimum a maximum se počítají přes jednotlivé dávky v U. Syntetický příklad: k jednomu jídlu dávky 1 a3 U, k druhému 8 U. Výsledek kategorie je 2 jídla, průměr 4 U, minimum 1 U, maximum 8 U a součet 12 U. Průměr součtů na jídlo by byl 6 U; toto API jej nevrací.

Skupiny se řadí podle nezaokrouhleného průměru sestupně. Při rovnosti nemají další určující klíč. Prázdný nebo NULL název se přepíše na Ostatní až po seskupení. Může proto vzniknout více řádků Ostatní, zejména vedle skutečné takto pojmenované kategorie. Tyto řádky není správné vydávat za již sloučenou jedinou skupinu.

Čísla se zobrazují na jedno desetinné místo. Celkové jednotky sčítají nezaokrouhlené mezisoučty a zaokrouhlí se až nakonec. Dvě syntetické skupiny po 0,14 U se zobrazí po 0,1 U, ale celek je 0,3 U. Prázdný výběr vrátí seznam[] a nuly. Ani průměr ani extrémy nejsou doporučením pro příští jídlo.

## Přepočet: přijetí požadavku a dokončení jsou odlišné stavy

POST recalculate-meals přidá úlohu pro přihlášený účet a vrátí 202 se status=started. Nemá parametr days; vyvolává úplný historický přepočet. Odpověď neposkytuje identifikátor úlohy ani potvrzení nových výsledků. Mobilní stránka Statistiky tuto operaci sama nenabízí jako tlačítko přepočtu.

Úloha nejprve získává zámek daného účtu sdílený se sledovačem přepočtů. Pokud už příslušný přepočet běží, další úloha zapíše přeskočení a skončí. Teprve při získání zámku otevře svou databázovou session a zavolá run_full_historical. Úspěch loguje s počty AUC a nálezů; chybu uvnitř chráněného bloku loguje ve zkrácené podobě a nepropaguje zpět jako výsledek už odeslané 202.

Importy závislostí a úvodní log jsou před try. Jejich selhání tedy místní catch nepokrývá. Handler neobsahuje vlastní opakování ani trvalou frontu. Opakované požadavky mohou vytvořit další úlohy a po skončení prvního výpočtu znovu přepočítat historii; samotný zámek není evidence jednou zpracovaného požadavku.

## Rozsah ověření

61 kontrol vykonalo původní vybrané definice, Pydantic schémata a SQL nad syntetickými ORM modely a SQLite v paměti. Ověřeny časové kraje, filtry, význam null/nuly, překryv kategorií, jmenovatele, zaokrouhlení a orchestrace. Zámek, session factory a služba úplného přepočtu byly řízené náhrady. Autentizace, PostgreSQL runtime, skutečné zdravotní údaje, telefon ani reálné přepočty se nepoužívaly. Přesné funkce a meze jsou dohledatelné v [referenci](../reference/backend/statistiky-jidla-api.md).


[Reportový producent kategorií a odlišný šestikošový histogram](report-jidla-a-parovani-davek.md) používá vlastní uzavřené reportové období. Stejná veličina průměru jednotlivých dávek se nesmí zaměnit s jinými časovými hranicemi nebo jiným rozdělením košů.
