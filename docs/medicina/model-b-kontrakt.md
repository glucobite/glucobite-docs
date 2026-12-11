# Model B: pozorované jídlo, dávka a následná CGM

[Medicínská příručka](README.md) · [Běžný návrh dávky](davka.md) · [CGM kontrakt modelu A](model-a.md) · [Datové adaptéry](../vyvoj/model-a-data.md)

ID: `CALC-MODEL-B-OBSERVATIONAL`. Vlastník: výzkum modelů. Platnost: [snímek V1](../zmeny/vydani.md). Tato kapitola popisuje celé moduly `model_b_data_contract.py` a `model_b_m1_baselines.py`; kontextové, simulační a další výzkumné větve se posuzují zvlášť.

## Co lze z trojice zjistit

Kontrakt ověřuje měřitelnost konkrétního pozorování: člověk oznámil sacharidy, dostal určitou dávku a později měl naměřený průběh CGM. Podaná dávka je **historická akce**, nikoli ověřená optimální dávka. Shoda modelu s historickou dávkou nedokazuje, že jiná dávka zlepší glykémii.

`ObservedMealAction` propojuje identitu osoby, jídla a dávky, čas jídla, čas dostupnosti sacharidů, fyzický čas dávky, sacharidy v g a podaný inzulin v U. Nese také původ sacharidů a volitelné rozdělení dávky na jídlo/korekci. Evaluator toto rozdělení dále nepoužívá k novému výpočtu dávky. Párování jídla s dávkou musí doložit datový adaptér; pouhé vytvoření objektu jej neověří.

Výstup `ModelBEpisode` popisuje dostupnost vstupů, původ rekonstrukce, CGM a IOB při dávce, pokrytí budoucího okna, TIR a příznaky následné hypoglykémie či rychlé změny. `eligible=True` znamená, že prošla konkrétní pravidla měřitelnosti. `clean_observational_triple=True` zde znamená pouze absenci dvou níže uvedených rušivých událostí; může být True i u rekonstruovaných dat.

## Časy a základní pravidla

| Parametr | Výchozí hodnota a význam |
|---|---|
| Rozhodovací čas | Fyzický čas pozorované dávky. |
| Historie CGM | 30 minut před dávkou. |
| Historie inzulinu | 300 minut před dávkou. |
| Hlavní outcome | Od jídla +60 do +240 minut včetně. |
| Bezpečnostní okno | Od jídla do +240 minut včetně. |
| Bodové cílové pásmo | 3,9–10 mmol/l, obě meze včetně. |
| Hypo L1 / L2 | Ostře pod 3,9 / 3,0 mmol/l alespoň 15 minut. |
| Rapid | Absolutní OLS sklon alespoň 0,10 mmol/l/min. |
| Přísné pokrytí okna | Nejméně 75 %. |
| Rekonstruované pokrytí | Nejméně 60 %, nejméně 8 skutečných bodů hlavního a 10 bezpečnostního okna. |

Částka dávky a sacharidů musí být konečná a kladná. Sacharidy musejí být deklarovaně dostupné nejpozději při dávce. Kontrakt však sám nestanoví maximální rozdíl mezi časem jídla a dávky ani obecně nevaliduje všechny datetime hodnoty; správné časové pásmo a párování jsou vstupní podmínky. Časové pásmo osoby také určuje pásmo jídla: 04–10 ráno, 10–16 poledne, 16–22 večer, ostatní noc.

## Přísné vstupy a volitelné rekonstrukce

Všechny tři rekonstrukční přepínače jsou v základním `ModelBContractConfig` **False**. Vybrané výzkumné skripty je výslovně zapínají; nejsou to automaticky funkce běžného dávkovacího API.

Přísná CGM cesta použije stejných 18 příznaků jako model A a jeho pravidla skutečně deklarované dostupnosti. Pokud selže a `reconstruct_cgm_from_past_only=True`, alternativní cesta vybírá podle fyzických časů měření nejvýše při dávce. Dostupnost při importu zde znovu nevynucuje. Čerstvost používá mezerový limit rodiny zdroje: standardně 10 minut, Libre 16 minut. Konfliktní souběh senzorů nad povolený rozdíl stále odmítá.

Rekonstrukce vyžaduje alespoň dva skutečné body v 30min historii. Vytvoří sedm bodů na pětiminutové mřížce: přesně pozorovaný bod, lineární interpolaci mezi dvěma fyzicky již minulými body s přípustnou mezerou, nebo přenesení poslední hodnoty vpřed nejvýše o danou mezeru. Budoucí měření za rozhodnutím nepoužije. Dostupnost všech takto vytvořených bodů nastaví na rozhodovací čas. Označení `ai_reconstructed` je interní štítek této deterministické rekonstrukce, ne důkaz použití učícího se modelu.

Příklad rozdílu: při bodech −15 a 0 min a chybějícím bodu −5 min má Dexcom limit 10 min, takže přes 15min mezeru neinterpoluje, ale může přenést hodnotu z −15 o 10 min. Libre s limitem 16 min mezi stejnými body interpoluje. Tato rozdílná větev byla samostatně numericky ověřena.

Přísné IOB vyžaduje jeden úplný pokrývající interval předchozích 300 minut. Události bere ostře před dávkou; samotnou hodnocenou dávku nepřičítá. Pokud dodatečný export prokáže starší podání, které tehdy ještě nebylo dostupné, přísný výsledek je `None`, nikoli podhodnocené IOB. Výpočet používá pevné globální subtype parametry, ne současné osobní nastavení aplikace.

Při `reconstruct_iob_from_delivery_time=True` smí náhradní cesta ignorovat pozdní dostupnost historických událostí a rekonstruovat inzulin z fyzického času podání. Stále potřebuje úplné pokrytí. Úspěch označí `iob_delivery_time` a `ai_reconstructed`. Takový zpětný výsledek není tvrzením, že jej telefon mohl znát v původním okamžiku.

## Pokrytí výsledku a interpolace hran

Obě budoucí okna zůstávají ve stejné senzorové session jako vstupní kotva. Kadence se odhaduje mediánem kladných přípustných mezer. Přísná cesta potřebuje první a poslední bod nejvýše o polovinu kadence od hran a žádnou vnitřní mezeru nad limitem zdroje.

```text
očekávaný počet = floor(délka_okna / kadence) + 1
pokrytí_% = min(100; 100 × počet_skutečných_bodů / očekávaný_počet)
```

Nejde o délkově vážené pokrytí. U přísné cesty se kadence bere z předaného seznamu celé session; u rekonstrukce z lokálního okolí okna rozšířeného o mezerový limit.

Rekonstrukce okna se zkouší až po neúspěchu přísné cesty nebo jejím nedostatečném pokrytí. Potřebuje minimum skutečných bodů a umí pouze doplnit přesné hranice okna interpolací mezi ohraničujícími měřeními s přípustnou mezerou. Nepřemosťuje libovolně dlouhé díry. Počet pro pokrytí nadále počítá jen skutečné body, ale vlastní TIR a detektory následně čtou výslednou cestu **včetně vložených hraničních bodů**.

Například okno +2 až +12 min s původními body po 5 minutách má dva skutečné body +5/+10 a při doplnění hran čtyři body ve výsledné cestě. Očekávaný počet je 3, pokrytí tedy 66,6667 %. Interpolované hranice jeho jmenovatel nezvyšují; bodový TIR však používá čtyři výsledné hodnoty.

## Výsledné ukazatele a rušivé události

TIR je procento výsledných bodů hlavního okna v uzavřeném pásmu 3,9–10. Každý bod má stejnou váhu. Není totožný s [běžným časově váženým TIR](cgm-a-cas.md). Hypo detektor sestavuje souvislé nízké úseky; rovnost prahu není nízká, mezera nad limitem úsek přeruší. Délka je čas posledního nízkého bodu minus prvního, musí být nejméně 15 minut. Neurčuje závažnost vyžadující pomoc.

Rapid detektor prochází kotvy v bezpečnostním okně a z jejich předchozích 30 minut uvnitř této cesty počítá společný OLS sklon. Vrátí True při jediném absolutním překročení včetně prahu. Zde nepoužívá vyšší Libre toleranci pro samotný OLS helper, který vyžaduje sousední mezery nejvýše 10 minut.

Rušivou událostí je další jídlo ostře po aktuálním jídle až do konce outcome včetně nebo další událost typu `bolus` ostře po dávce až do konce outcome. Kontrakt je označí, ale epizodu nemusí vyřadit: může být `eligible=True`, `clean=False`, `reason=available_confounded`. Následný filtr musí výslovně určit, který soubor použije. Bazální dávka není tímto konkrétním testem pozdějšího bolusu.

Počet nezávislých bloků seskupuje po osobách propojené úseky `[feature_window_start,outcome_window_end]`. Překrývající se i přesně dotýkající se epizody tvoří jeden blok; řetězec překryvů se sloučí až do nejpozdějšího konce. Název počtu není důkaz statistické nezávislosti, ale brání prostému započtení každého překrývajícího se jídla jako samostatného časového okna.

## Výzkumná dávková baseline M1

`calculator_like_dose` je offline komparátor inspirovaný vzorcem kalkulačky, bez databáze a osobního profilu. **Není přesnou náhradou aktuální klinické kalkulačky.** Vstupy jsou sacharidy, CGM, sklon, předchozí IOB, ICR a ISF; cílová hodnota výchozí 6,1 mmol/l. Validuje konečnost prvních šesti hodnot a kladné sacharidy/ICR/ISF. Samostatný parametr cíle ve stejné validační sadě není.

Při CGM <3,9 vrátí 0. Jinak:

```text
jídlo = sacharidy / ICR
korekce = (CGM − cíl) / ISF
při poklesu a kladné korekci:
    korekce = min(korekce; max(0; (CGM + sklon×30 − cíl) / ISF))
trend = −0,5 při sklonu <−0,05; +0,5 při >+0,05; jinak 0 U
raw = jídlo + korekce − předchozí_IOB + trend
pokud raw <=0: výsledek = 0
jinak: výsledek = round(max(0,5; min(raw; 2×jídlo; 25)), 1)
```

Pořadí minima a maxima je důležité: dolní hranice 0,5 U může při velmi malých sacharidech převýšit `2×jídlo`. Jde o skutečnou vlastnost této výzkumné baseline. Záporná korekce se obecně neodřízne na nulu a trendové hranice ±0,05 jsou ostré.

Trénovací výběr parametrů prochází ICR 4–30 g/U po 1 a ISF 0,5–6 mmol/l/U po 0,25, celkem 621 kombinací. Minimalizuje MAE vůči historicky podané dávce jen na předaném tréninku; při shodě vybere menší ICR, potom menší ISF. Chybějící historický profil tím nenahrazuje doloženým osobním nastavením.

Další M1 helper fituje ridge s L2=10. Nekonečné/chybějící příznaky imputuje trénovacím mediánem, zcela chybějící sloupec nulou, poté standardizuje. SD nejvýše 1e−9 nahradí 1. Intercept se nepenalizuje. Při singulárním systému zde není záložní least-squares větev. Při predikci se znovu neodhadují mediány ani škály z validačních dat.

Párový bootstrap MAE používá bloky zadané volajícím, výchozí seed 20260720 a 4 000 replikací. Losuje celé bloky s vracením, interval jsou NumPy percentily 2,5/97,5 %. Na rozdíl od modelu A při nulové chybě baseline definuje procentní zlepšení jako **0**, i kdyby kandidát chyboval. Prázdný vstup vrací None metriky; neprázdný s nulovým počtem replikací nyní selže při kvantilu. Tyto odlišné konvence nesmějí zmizet při srovnávání zpráv.

[Reference všech 55 symbolů modelů B/C](../reference/backend/model-bc-kontrakty.md) uvádí jednotlivé návraty, vedlejší účinky a návaznosti. Společných 95 syntetických kontrol potvrzuje uvedené výpočetní a chybové větve; není to nové hodnocení pacientských výsledků.

Vznik vstupních kandidátů popisují [osobní a veřejné adaptéry](../vyvoj/model-b-data.md); volitelných 19 příznaků hodinek a spánku vysvětluje [kontext B](model-b-kontext.md).

Oddělené výzkumné větve popisují [načasování dávky](model-b-timing.md) a [dávkový simulátor](model-b-simulator.md). Oba výsledky zůstávají bez schválení serving a klinického důkazu.

[Průzkumné varianty a bezpečnostní audit](model-b-explorace.md) ponechávají hlavní kontrakt beze změny. [Nutriční prior](model-b-makroziviny.md) tvoří volitelný odhad z názvu, nikoli změřené makroživiny.

[M0 datový audit](../vyvoj/model-b-m0.md) vysvětluje, jak se kontrakt používá ve vývojové části, jak se oddělují rekonstrukce a jaké počty vyžaduje další observační fáze.
