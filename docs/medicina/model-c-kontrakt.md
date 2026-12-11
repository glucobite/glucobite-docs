# Model C: dávka a pozorovaná hypoglykémie do čtyř hodin

[Medicínská příručka](README.md) · [Model B — odlišný kontrakt](model-b-kontrakt.md) · [CGM příznaky](model-a.md) · [Datové adaptéry](../vyvoj/model-a-data.md)

ID: `CALC-MODEL-C-DOSE-L2`. Vlastník: výzkum rizika. Platnost: [snímek V1](../zmeny/vydani.md). Tato karta popisuje celý `backend/services/model_c_data_contract.py`. Modul sestavuje výzkumné příklady a dostupnost dat; sám neposílá varování, neurčuje správnou dávku ani neprokazuje, že dávka způsobila následnou hypoglykémii.

## Pozorovaná otázka a vstup

Základní otázka zní: následoval po fyzické dávce v příštích 240 minutách doložený souvislý úsek CGM pod 3,0 mmol/l trvající nejméně 15 minut? Sacharidy nejsou povinným vstupem. `DoseAction` obsahuje identitu osoby/dávky, fyzický čas, deklarovanou dostupnost, U, subtype a dataset. Dataclass sám vstupy nevaliduje.

`ModelCExample` vrací způsobilost a důvod, případný binární label L2, počet potvrzených úseků, předchozí IOB, 18 CGM příznaků, verzi příznaků, počet budoucích měření a příznak další dávky. Nezpůsobilý příklad má label `None`; dostupný negativní příklad má `False`. Nulové riziko z těchto hodnot nelze odvodit.

## Přísná cesta dávky

Čas dávky musí mít časové pásmo a převádí se do UTC. U musí být konečné a kladné; samotná dávka musí být známá nejpozději ve svém čase. CGM při rozhodnutí používá společný kontrakt a úplné příznaky modelu A za předchozích 30 minut.

IOB potřebuje úplný pokrývající interval předchozích 300 minut a počítá jen události ostře mezi t−300 a t. Samotnou aktuální dávku nepřičítá. Používá pevné globální subtype parametry. **Historické `event.available_at` zde nefiltruje**: jde o rekonstrukci podle fyzického podání. To se liší od přísného IOB modelu B, který při pozdním doplnění předchozí dávky abstinuje. Dostupnost právě hodnocené dávky a dostupnost všech starších dávek tedy nejsou kontrolovány totožně.

Budoucí CGM musí zůstat ve stejné session jako kotva. Přísná cesta vybere body včetně času dávky až do +240 min. První i poslední může od hrany chybět nejvýše o polovinu mezerového limitu rodiny zdroje: obvykle 5 min, Libre 8 min. Vnitřní mezera nesmí přesáhnout příslušných 10/16 min. Přestože config obsahuje i `dense_edge_tolerance=3 min`, tato přísná cesta používá uvedenou polovinu mezerového limitu; dense parametr patří jiné funkci.

Další dávka ostře po rozhodnutí až do konce okna včetně nastaví `later_dose_confounder=True`. Příklad zůstává způsobilý, pokud splní ostatní podmínky. Příznak neodděluje automatický a ruční bolus a nic neříká o příčinném podílu jednotlivých dávek.

## Jak vzniká nízký úsek

`detect_low_runs` přijímá stejně dlouhé časové a hodnotové řady. U datetime objektů vyžaduje pásmo; NumPy datetime64 převádí na nanosekundy. Nekonečné hodnoty a NaT vyřadí. Zbývající časy musí být neklesající; sestupné pořadí vyvolá chybu. Shodné timestamps explicitně nededuplikuje.

Úsek se oddělí změnou pod/přes práh nebo mezerou **větší než** maximum. Rovnost prahu 3,0 není nízká. Trvání měří od prvního do posledního skutečně nízkého bodu; do časů mezi normálním a nízkým bodem neinterpoluje.

| Příklad v minutách | Výsledek při limitu mezery 10 min |
|---|---|
| Nízké body 0, 5, 10, 15 | Potvrzený úsek 15 min. |
| Nízké body 0, 5, 20, 25 | Dva krátké úseky, žádný potvrzený. |
| Čtyři hodnoty přesně 3,0 | Žádný nízký úsek. |
| Jediný nízký bod | Délka 0, krátký fragment. |

U každého úseku ukládá minimum, počet bodů, mezery před/za a informaci o zkrácení hranou dat nebo dlouhou mezerou. Krátké úseky s takto nejistou hranou vede navíc v `ambiguous_short_fragments`. Potvrzený úsek může také mít zkrácenou hranu; pokud má sám doložených 15 minut, zůstává potvrzený.

Vyřazení nečíselného bodu samo nevytvoří zvláštní nepřekročitelnou bariéru; rozhoduje délka mezery mezi zbývajícími body. Proto interpretace závisí také na předchozí kvalitativní filtraci vstupu.

## Label musí být dokončen uvnitř okna

Přísný evaluator detekuje úseky pouze z vybraných bodů do +240 min. Za pozitivní vezme potvrzený úsek se začátkem **ostře po dávce**. Úsek již začínající v čase dávky není novou pozitivní událostí tohoto labelu.

Nízké body od +225 do +240 dávají 15 minut a pozitivní label. Pokud začnou +230 a potvrzení by vyžadovalo bod +245, aktuální čtyřhodinový label pozitivní není. Závěr se nesmí dokončit půjčeným měřením za horizontem. Přísný evaluator při jinak plném okně krátký hraniční fragment nepřekládá automaticky na `None`; může vrátit dostupný negativní label. Výstup detektoru krátkých fragmentů má širší diagnostický obsah než samotná binární vlastnost příkladu.

## Odlišný rychlý audit hustých dat

`audit_dense_dose_windows` je vektorový audit s jinými vstupními předpoklady. Přijímá již seřazené a deduplikované časové řady jedné osoby, CGM v **mg/dl**, dávky v U a předem vypočtenou masku pozitivních oken. **Sám masku L2 nevypočítává ani neověřuje její původ.** Není totožnou implementací přísného evaluatoru výše.

Audit vyžaduje konečné kladné dávky. Pro lagy 0–30 po 5 minutách hledá nejbližší CGM v toleranci ±2:30; při shodné vzdálenosti vyhraje dřívější bod. Nezavádí zde dodatečné omezení vybraného bodu na čas nejvýše při dávce. Nultý lag tak může odpovídat měření až po dávce. Syntetický případ s kotvou +2 min byl přijat.

Příznak `iob_ok` v tomto auditu znamená, že od začátku CGM řady uběhlo alespoň 300 minut. Funkce nedostává skutečnou historii inzulinu ani její pokrytí a IOB zde nespočítá. Název chyby `causal_iob_stream_not_fully_covered` proto nesmí být čten jako důkaz samostatného auditu inzulinových událostí.

Budoucí okno potřebuje hrany s tolerancí 3 min a žádnou vnitřní mezeru nad 10 min. Tyto parametry jsou nastavitelné přes config, nemění se automaticky podle senzoru jako v přísné cestě. Dostupnost CGM, session ani konečnost každé CGM hodnoty se zde znovu neověřují; test s NaN hodnotami a správnými časy stále prošel časovou způsobilostí.

Počet `clean_example_count` je průnik uvedených masek. Zadaná pozitivní maska jej rozdělí na pozitivní/negativní, bez pozitivních vrátí poměr negativních k pozitivním `None`. Další dávku do konce okna označí zvlášť, ale z tohoto počtu ji nevyřadí. Počet rozestoupených oken je greedy výběr s rozestupem alespoň 240 min od posledního vybraného. Na rozdíl od spojovaných epizod modelu B přesně dotýkající se okna může počítat samostatně.

Souhrn pozitivních aktuálních CGM pásem používá <3,9; 3,9–<5,5; 5,5–<10 a ≥10. Toto jsou pásma auditu, nikoli nové osobní glykemické cíle. Neplatná hodnota může kvůli absenci číselné filtrace skončit ve výchozí horní skupině; předpoklady předzpracování je třeba doložit u konkrétního volajícího.

## Verze labelu a chráněná historická hodnocení

Aktuální label je `l2-below3-15m-complete-within240-v2`. Historické zmrazené protokoly některých M2/M3 a potvrzovacích skriptů patří starší definici v1. `require_historical_label_lineage` při dnešní odlišné verzi vyvolá `RuntimeError`. Volající skripty jej používají před otevřením těchto dat; nejde o běžnou chybu, kterou má obsluha obejít přepsáním verze.

Starší výsledky proto nesmějí být bez nového přezkoumaného původu vydávány za hodnocení opraveného labelu. Změna definice cíle není jen kosmetická změna názvu. Tato kapitola uvádí dnešní pravidlo; chronologie a historické výsledky zůstávají v pracovní evidenci.

[Reference 55 symbolů modelů B/C](../reference/backend/model-bc-kontrakty.md) propojuje jednotlivé pomocníky se signaturami. Celkem 95 syntetických kontrol ověřuje uvedené hranice, odlišnosti a chyby; trénink rizikového modelu, nové klinické kohorty ani uživatelské varování se tímto během nespouštěly.

Na definici cíle navazuje [výklad 22 a 51 příznaků, klasifikátorů a metrik](model-c-riziko.md). Hustý M1 builder má vlastní filtry a jeho IOB podmínka není totožná s přísným kontraktem výše.

Veřejný [L2 audit modelu B](../vyvoj/model-b-l2-audit.md) používá současný C label v2 pro počet pozitivních dávkových oken a odděluje jej od počtu unikátních epizod.

Kontrakt využívá [vstupní audit C M0](../vyvoj/model-c-m0.md). Ten odlišuje kandidátní dávky, labely a unikátní nízké epizody a vyžaduje, aby celé osobní outcome skončilo ostře před převzatou sealed hranicí minus třicet minut.
