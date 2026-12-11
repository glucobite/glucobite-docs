# Souhrn asistenta a dostupnost výživových údajů v reportu

[Tok reportu](report-jadro-tok.md) · [Souhrnné ukazatele](report-souhrnne-ukazatele.md) · [Jídla a dávky](report-jidla-a-parovani-davek.md) · [Výživové snímky](../medicina/vyziva-snimky.md) · [Reference](../reference/backend/report-jadro-zaklad.md)

Tato část vysvětluje, jak report sčítá uložené návrhy asistenta a jak poznává jídla s dostupnou katalogovou informací o sacharidech. Samotný report znovu nenavrhuje dávku a tento souhrn nevyhodnocuje účinnost asistenta. Výpočty dávky, potvrzení a zpětného výsledku mají vlastní pravidla v příslušných průchodech.

## CALC-REPORT-ASSISTANT-SUMMARY — návrhy a vyhodnotitelná jídla

V rozšířené větvi reportu se načtou dvě oddělené množiny: BolusSuggestion účtu s created_at v `[od,do)` a MealProtocol účtu s outcome_evaluated=True a created_at ve stejném intervalu. U protokolu created_at znamená čas jídla; není to čas pozdějšího vyhodnocení. Návrhy a protokoly se zde nepárují.

| Pole | Význam a jmenovatel |
|---|---|
| total_suggestions | Všechny vybrané návrhy |
| confirmed | Návrhy s actual_dose odlišnou od None; raw 0 je také známá hodnota |
| avg_override | Prostý průměr známých override_amount jen mezi potvrzenými, na jednu desetinu U; bez nich None |
| meals_evaluated | Protokoly se success odlišným od None |
| meals_successful | Pravdivé success mezi vyhodnotitelnými protokoly |
| meals_not_assessable | Vybrané protokoly se success=None |
| meal_success_rate_pct | round(úspěšné / vyhodnotitelné ×100,1), jinak None |
| meal_success_scope | Pevně evaluated_meals_in_period |

Například protokoly True, False, None dávají dvě vyhodnotitelná jídla, jedno úspěšné, jedno neposouditelné a 50%. Dva protokoly se success=None dávají None, nikoli 0% úspěšnosti. I při nulovém počtu návrhů může být některé jiné vyhodnotitelné jídlo úspěšné. Tato aritmetika proto nevyjadřuje procento úspěšných doporučení asistenta.

Návrh s actual_dose=0 se považuje za potvrzený záznam. Pokud má potvrzený návrh známé override_amount=0, nula jde do průměru; pokud není override znám, vynechá se. Nepotvrzený návrh s vyplněným override se do průměru nedostane. Například známé 0 a 2U dávají průměr 1U, zatímco chybějící hodnoty se nedoplňují nulou.

### Zpožděné vstřebávání a důvěra

pizza_meal_count je počet různých pravdivých meal_id mezi návrhy s delayed_absorption=True. Návrhy pro stejnou katalogovou identitu se počítají jednou, nikoli po jednotlivých jídelních událostech. pizza_meal_count_declared obsahuje takové identity, u nichž se v některém vybraném návrhu vyskytne source='declared'. Přítomnost jiného řádku se zdrojem detected pro tutéž identitu tento podmnožinový počet nevyloučí. Číslo proto přesně popisuje přítomnost deklarovaného zdroje; samo nedokazuje, že pro dané jídlo neexistoval žádný další měřený podklad.

confidence_breakdown počítá raw confidence ze všech návrhů. Chybějící nebo prázdná confidence se označí unknown. Jde o distribuci uložených stavů, ne novou pravděpodobnost úspěchu nebo přepočet modelové jistoty.

Údaje o přijaté a pozorované dávce se připojují z původního `_bolus_observed_summary`. Tento reportový blok mu předá celý vybraný seznam návrhů a vloží jeho vrácená pole. V novém běhu bylo ověřeno toto propojení s explicitním poskytovatelem značky; výpočet již dříve přijatého helperu se znovu nevykazoval jako nový test.

### Nedostatek dat a chyba

Bez návrhů a protokolů vznikne známý souhrn s nulovými počty a neznámou úspěšností. Výjimka v souhrnném bloku má jiný výsledek: advanced.bolus_assistant=None a logované varování. Tato větev sama nepřidá položku do degraded_sections. Čtenář proto nemůže pouze z prázdného seznamu degradovaných sekcí usoudit, že byl souhrn asistenta úspěšně vyhodnocen.

## CALC-REPORT-NUTRITION-SOURCES — katalogová metadata

nutrition_sources je dostupnost určitého katalogového podkladu, nikoli součet snědených gramů sacharidů. Celkový počet používá nesmazané MealEvent účtu podle času události v `[od,do)`. Druhý počet připojí současný katalog Meal a vyžaduje:

- známé carbs_grams>0;
- známé default_portion_value>0;
- shodu default_portion_unit s portion_unit konkrétní události.

with_carbs je tento druhý počet. without_carbs=total_meals−with_carbs. carbs_pct je round(with_carbs / total_meals ×100,1), při nulovém počtu jídel 0. Jedno vyhovující ze tří jídel dává 33,3%. Prázdný vstup dává známý objekt se samými nulami.

Pravidlo nepoužívá historický snapshot živin skutečně snědené porce a nedosazuje sem gramy vypočtené při zaznamenání události. Katalogové údaje se mohou od takového snapshotu lišit. Jídlo s platně známou nulou sacharidů podmínku >0 nesplní; tento název proto nelze zobecnit na „všechna jídla se známou výživou“. Bez shody jednotek je záznam také mimo with_carbs, i když katalog obsahuje nějakou sacharidovou hodnotu. [Skutečné porce a denní živiny](../medicina/vyziva-snimky.md) mají odlišný výpočet i význam neznámé hodnoty.

Při výjimce je nutrition_sources=None a zaznamená se degraded sekce nutrition. Nulové počty v existujícím objektu znamenají jiný stav než tento chybový None. Kontrola provedla původní sčítací blok nad výslovnými RAM skaláry a kompilaci podmínek SQL; neprovedla skutečný katalogový JOIN ani načtení dat účtu.

## Rozsah ověření

Tyto souhrny jsou součástí 68 společných kontrol s [hlavními ukazateli](report-souhrnne-ukazatele.md). Prošly například None/0 u potvrzení a override, vyřazení neposouditelného jídla ze jmenovatele, nulové návrhy s úspěšnými protokoly, deduplikace katalogové identity, chybějící confidence a oba odlišné chybové fallbacky. Ověřoval se původní vymezený kód, syntetické předvybrané odpovědi a skutečná SQL kompilace; nikoli účinnost asistenta, pacientská data, celé jádro nebo hotové zobrazení reportu. [Záznam a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023).
