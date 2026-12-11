# Model B: dávkové pokusy ve virtuálním pacientovi

[Výpočty](README.md) · [Kontrakt B](model-b-kontrakt.md) · [Timing](model-b-timing.md) · [Reference funkcí](../reference/backend/model-b-timing-simulator.md)

ID: `CALC-MODEL-B-SIMULATOR`. Implementace: celý `backend/services/model_b_simulator.py`, verze `model-b-simulator-v2`, podle [snímku V1](../zmeny/vydani.md). Modul poskytuje definice scénářů, srovnávací dávku, výběr simulátorového cíle a vyhodnocení. Sám fyziologickou simulaci nespouští a nemá DB, registr modelů ani API. **Ani splnění všech jeho bran neznamená schválení pro uživatelské dávkování.**

Smyslem simulátoru je porovnat různé akce ze společného modelového stavu. Ve skutečných pozorovacích datech známe následek právě podané dávky; následek jiné dávky pro tutéž situaci chybí. Ve virtuálním modelu lze vytvořit alternativní větve. Takový výsledek je předklinický a závisí na předpokladech simulátoru.

## Pacienti, role a scénáře

Katalog obsahuje 30 identit: adolescent, adult a child, vždy #001 až #010. V každé věkové skupině patří #001–006 do train, #007–008 do tune a #009–010 do confirm. Celkem jde o 18 trénovacích, 6 ladicích a 6 potvrzovacích osob. Role nezávisí na výsledku simulace. Samotný `subject_role` však pouze parsuje číselnou příponu; nekontroluje členství v katalogu, věkovou skupinu ani kladnost čísla. Jeho výsledek mimo tento katalog nelze považovat za ověření identity.

Každý scénář začíná 480 minut před cílovým jídlem. Níže jsou pevné umělé časy UTC, nikoli skutečné pacientské události:

| Scénář | Cílové jídlo | Sacharidy | Předchozí jídlo a jeho dávkový faktor |
|---|---|---:|---|
| `breakfast_no_iob` | 5. 1. 2026 08:00 UTC | 55 g | Žádné. |
| `midday_prior_3h` | 6. 1. 2026 12:00 UTC | 70 g | 180 min před cílem, 30 g, 0,3 × srovnávací dávka. |
| `evening_prior_2h` | 7. 1. 2026 18:00 UTC | 45 g | 120 min před cílem, 35 g, faktor 0,3. |
| `night_prior_4h` | 8. 1. 2026 23:00 UTC | 90 g | 240 min před cílem, 70 g, faktor 0,4. |

Protokol zamýšlí následující čtyři hodiny bez dalšího jídla nebo korekce. Datový typ sám toto chování fyziologického enginu nevynucuje. Reprodukovatelný seed je číslo z prvních osmi hexadecimálních znaků SHA-256 řetězce verze, pacienta a scénáře; změna verze nebo identity mění seed.

## Srovnávací kalkulačka

`calculator_like_rule_dose` je výzkumná pravidlová aproximace, nikoli prokázaná totožnost s [produkční kalkulačkou](davka.md). Má sacharidy g, CGM mg/dl, sklon mmol/l/min, kauzální IOB U, ICR g/U a ISF mg/dl/U. Výchozí cíl je 110 mg/dl. Šest hlavních vstupů musí být konečných, sacharidy, ICR a ISF kladné. Samostatnou validaci parametru cíle tělo nemá. CGM ostře pod 70 mg/dl vede na nulovou dávku; 70 mg/dl není přesně 3,9 mmol/l při dělení 18.

Označme sacharidovou část `M = g / ICR` a korekci `K = (CGM − cíl) / ISF`. Při klesajícím trendu a kladné korekci se K omezí podle lineární předpovědi za 30 min: nejvýše kladná část `(CGM + 18 × sklon × 30 − cíl) / ISF`. Trendová úprava je +0,5 U při sklonu >0,05, −0,5 U při sklonu <−0,05 a jinak nula. Hrany ±0,05 patří do neutrálního pásma.

Neomezený výsledek je `M + K − IOB + trend`. Při výsledku ≤0 se vrací nula. Jinak se použije horní limit min(2 × M, 25 U), potom dolní mez 0,5 U a nakonec zaokrouhlení na jedno desetinné místo. Pořadí je důležité: dolní mez může převýšit dvojnásobek velmi malé sacharidové dávky. Například 30 g, ICR 10, CGM 70 mg/dl, cíl 110, ISF 36, nulový IOB a nulový trend dávají 1,9 U. Jde o kontrolní příklad implementace, nikoli doporučení léčby.

## Příznaky a alternativní dávky

Vektor má 22 hodnot: sacharidy, kauzální IOB, všech 18 [CGM příznaků modelu A](model-a.md) a sinus/kosinus denního času. Časový úhel je `2π × (hodina × 60 + minuta) / 1440`. Sekundy se ignorují. Funkce použije hodinu předaného datetime a sama nepřevádí časové pásmo; název local_time tedy vyžaduje správný čas od volajícího. Nesprávný počet 18 CGM hodnot nebo nekonečná výsledná hodnota vyvolá chybu.

Povolené dávkové násobky jsou 0,5; 0,75; 0,9; 1; 1,15; 1,3 a 1,5. Jednička je srovnávací pravidlo. Faktor 4 je samostatný zátěžový pokus, nikoli kandidát doporučované politiky. Převod spojité predikce na katalog vybere nejbližší faktor, při shodě menší. Helper nevaliduje konečnost spojitého vstupu samostatně.

## „Oracle“ je cíl vytvořený ze známých budoucích výsledků simulace

Pro všech sedm katalogových faktorů musí existovat outcome. Nejprve se hledají větve bez L1 i L2. Pokud nejsou, vybírá se z celého katalogu; funkce nevrátí automaticky abstenci. Kandidáty řadí podle těchto priorit, první rozhodující rozdíl vítězí:

1. Bez L2.
2. Bez L1.
3. Vyšší TIR.
4. Vyšší minimum CGM.
5. Faktor bližší 1.
6. Menší faktor.

Tento cíl používá budoucnost vytvořenou simulátorem. Není dostupným online příznakem pro skutečného pacienta a nesmí se zaměnit za klinický důkaz správné dávky. Zátěžový faktor 4 se nevkládá do výběru ani tehdy, když je ve vstupní mapě přítomen. Pokud jsou všechny větve rizikové, výsledkem je jen relativně nejlépe řazená riziková větev.

Výsledek jedné větve se vyhledává textovým klíčem faktoru na dvě desetinná místa, například `1.00`. Chybějící větev vyvolá KeyError, nesprávný typ výsledku TypeError. Samotná vyhledávací funkce katalog faktorů neomezuje; omezení přísluší nadřazenému postupu.

## Párované rozdíly a potvrzovací brána

Pro každou epizodu se odečte výsledek faktoru 1 od vybraného faktoru. TIR se odečítá v procentních bodech. Rozdíl příznaku L1/L2 je −100, 0 nebo +100 procentních bodů na jednu epizodu. −100 zde znamená odstranění této události v jednom umělém páru, nikoli odhad populačního snížení rizika o sto procent.

Bootstrap nejprve zprůměruje rozdíly epizod u každého virtuálního pacienta, potom stejnoměrně průměruje pacienty. Potřebuje alespoň dva. Výchozích 5 000 resamplování s opakováním používá seed 20260718; 2,5. a 97,5. percentil tvoří interval. Větší počet jídel jednoho pacienta nezvyšuje jeho konečnou váhu. Výstup uvádí počet pacientských bloků, seed a opakování.

Kladný výzkumný verdikt vyžaduje **současně všech šest podmínek**:

| Podmínka | Hranice, včetně rovnosti |
|---|---|
| Potvrzovací osoby | alespoň 6 |
| Potvrzovací epizody | alespoň 20 |
| Dolní 95% mez zlepšení TIR | alespoň +2 procentní body |
| Horní 95% mez změny L1 | nejvýše +1 procentní bod |
| Horní 95% mez změny L2 | nejvýše +0,5 procentního bodu |
| L2 epizody zátěžové větve | alespoň 10 |

Zátěžová podmínka ověřuje, že experiment vůbec vyvolal dostatečný počet negativních kontrol; není žádoucím výsledkem běžné politiky. Limity jsou projektové předklinické brány, nikoli obecné zdravotnické standardy.

Úspěch vrací `PROMISING_PRECLINICAL_APPROACH`, neúspěch `NOT_PROMISING_OR_INCONCLUSIVE_PRECLINICAL`. V obou případech zůstává `clinical_evidence=False` a `serving_approved=False`. Funkce porovnává dodané hodnoty; samostatně neověřuje správnost výpočtu intervalů, správné oddělení pacientských rolí ani obsah externích reportů. Tyto vlastnosti musí zajistit orchestrátor a jeho důkazy.

## Ověření

Společných 102 syntetických kontrol s timing modulem pokrylo katalog, role, scénáře, seed, dávkové hrany, příznaky, faktory, řazení oracle, párování a všech šest bran. Příklady používaly nově vytvořené hodnoty bez pacientských souborů. Nebyl spuštěn simglucose, skutečný trénink ani potvrzovací kohorta. [Reference funkcí](../reference/backend/model-b-timing-simulator.md) popisuje každý vlastní symbol včetně řadicích callbacků.

Navazující [úplný popis orchestrace](../vyvoj/model-b-simulator-track.md) vysvětluje vznik větví, obnovování cache, dva modely, výběr politiky a omezení reprodukčních tvrzení. Jeho samostatných 60 kontrol zahrnuje skutečné malé LightGBM fity nad vymyšlenou tabulkou; fyziologie se ani v tomto ověření nespouštěla.
