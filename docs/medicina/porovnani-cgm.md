# Porovnání souběžných CGM zdrojů v reportu

[Matematická příručka](README.md) · [Čtení a sdílení reportu](../uzivatel/report-a-sdileni.md) · [Příjem a priorita CGM](../technika/cgm-zdroje-a-kvalita.md) · [Úplná reference](../reference/backend/cgm-porovnani.md)

**ID: `CALC-CGM-COMPARISON`.** Tato aktivní reportová sekce popisuje, jak se lišily hodnoty dvou známých rodin CGM v přibližně stejných okamžicích. Nevybírá zdroj pro další dávku, nemění alarmy a neurčuje, který senzor má správnou hodnotu. Ve vstupu není nezávislé referenční měření. Výsledky jsou popis implementovaných výpočtů, nikoli klinická validace zařízení.

Zdroj A a B určuje pořadí registru, dnes Libre a Dexcom. Rodina zdroje může zahrnovat více názvů `source` i výměnu fyzického senzoru. Výpočet je neseskupuje podle sériového čísla; větu „porovnání dvou senzorů“ v reportu je tedy přesnější číst jako porovnání dvou rodin dat v daném období.

## Kdy se sekce objeví

Server při sestavení reportu volá `build_cgm_source_comparison` s účtem a intervalem reportu. Výpočet má dvě brány:

1. Agregační dotaz musí najít alespoň dvě známé rodiny a společné rozpětí mezi jejich prvním a posledním přijatým bodem alespoň **šest hodin**.
2. Po načtení jednotlivých měření musí vzniknout alespoň **30 spárovaných dvojic** pro některou dvojici rodin.

Při jednom zdroji vrací `available=False, reason=single_source`; při příliš krátkém společném rozpětí `no_overlap`; při malém počtu párů `not_enough_pairs`. Tyto stavy nejsou nulový rozdíl senzorů. Pokud služba vyvolá výjimku, nadřazené sestavení reportu ji zachytí, vrátí pro sekci `reason=error` a zapíše omezení výpočtu do evidence neúplných sekcí.

HTML vykresluje blok pouze tehdy, když `available` je pravdivé a existuje neprázdné `pairs`. Jinak blok chybí. Samotná absence této sekce proto nerozlišuje jediný senzor, nedostatek společných dat a chybu výpočtu. Pro konkrétní příčinu je potřeba výsledek a diagnostika sestavení reportu.

Šestihodinová brána pracuje s **rozpětím**, nikoli s prokázaným nepřetržitým pokrytím. Dva body na začátku a konci dlouhého intervalu ji mohou splnit, ale nesplní následné minimum dvojic. Ani 30 párů rozptýlených do dlouhého období není záruka jeho souvislého měření.

## Výběr vstupů a období

Oba dotazy používají stejný základ:

- příslušný účet;
- čas v polootevřeném intervalu `[začátek, konec)`;
- `is_calibration=False` a `is_deleted=False`;
- známý senzorový alias z registru;
- příznak kvality `NULL` nebo mimo vyloučené `sensor_inactive`, `sensor_expired`, `warmup`, `frozen`.

Samotný `trend_unreliable` i neznámý textový příznak projdou. Ruční a testovací měření mezi známé rodiny nepatří. Preference aktuálního zdroje ani historický výběr jediné rodiny pro běžné CGM metriky se zde neuplatní: služba potřebuje pro porovnání obě řady. To neopravňuje jiný výpočet TIR, GMI nebo AGP k dvojímu započtení souběžných bodů.

První dotaz sdružuje jednotlivé aliasy a získá jejich počet, první a poslední čas. Služba pak aliasy sloučí pod rodinu: počty sečte, začátek vezme nejmenší a konec největší. Společný interval začíná nejpozdnějším začátkem rodiny a končí nejdřívějším posledním bodem rodiny.

Podrobný dotaz načte pouze posledních nejvýše **30 dní tohoto společného intervalu**. Horní hranicí není automaticky konec reportu ani nynějšek; je to zjištěný konec překryvu. Výstup `window_capped_days=30` vznikne jen tehdy, když původní překryv striktně přesahoval 30 dní. Při přesné rovnosti vrátí `None`.

Pravý okraj je v podrobném dotazu vyloučen. Poslední bod kratší řady, který určil konec překryvu, se proto už do detailu nedostane. Například dvě řady po pěti minutách od 00:00 do 06:00 včetně obsahují 73 bodů. Při shodných časech výpočet projde šestihodinovou branou, ale spáruje 72 bodů od 00:00 do 05:55. Tento příklad byl vykonán s původními SQL dotazy na nové databázi v paměti.

Při případném rozšíření registru na tři a více rodin je brána společným průnikem **všech** nalezených rodin. Krátký třetí zdroj tak může potlačit i dlouhé porovnání prvních dvou. Aktuálně jsou vestavěny dvě rodiny; rozšíření registru proto vyžaduje přezkoumat i tuto podmínku, nejen doplnit název zdroje.

## Sestavení dvojic

Čistý výpočet `compare_rows` převede známé zdroje na rodiny, hodnoty na `float`, časy bez pásma chápe jako UTC a řady seřadí podle času. Neznámý zdroj, neplatný objekt času nebo číselný text, který nelze převést, vynechá. Stejné časy nededuplikuje a hodnoty různých fyzických senzorů uvnitř jedné rodiny dále nerozlišuje.

Pro každou dvojici rodin má méně početná řada roli **kotvy**. Při stejné délce je kotvou A. „Řidší zdroj“ zde znamená méně bodů v načtené řadě, nikoli známou nominální kadenci konkrétního přístroje.

Pro každý bod kotvy v časovém pořadí:

1. Binární hledání určí místo vložení jeho času do seřazené druhé řady.
2. Kandidáti jsou pouze čtyři pozice: `index−2`, `index−1`, `index`, `index+1`.
3. Neplatné nebo již použité pozice se přeskočí. Ze zbytku se vybere nejmenší absolutní časová vzdálenost. Při stejné vzdálenosti zůstane dříve procházená, tedy nižší pozice.
4. Pár vznikne, jen pokud vzdálenost nepřesáhne **150 sekund včetně**. Pozice partnera se označí jako použitá a v této dvojici rodin už ji nelze znovu použít.

Nevzniká interpolovaná hodnota. Partner se nikdy nepoužije dvakrát uvnitř jednoho porovnání rodin; při porovnávání více různých dvojic rodin se tato evidence vede pro každou dvojici samostatně.

Algoritmus je postupný a lokální. Nehledá takové přiřazení celé řady, které maximalizuje počet párů. Navíc může vynechat volného partnera v povoleném časovém okně, pokud leží mimo čtyři prohledávané pozice. Ověřený hraniční příklad: pět kotev ve stejném čase a pět partnerů v časech −2, −1, 0, +1 a +2 minuty vytvoří jen čtyři páry, přestože všech pět partnerů splňuje časovou vzdálenost. Tato hranice je relevantní zejména při duplicitách a nepravidelné kadenci.

## Veličiny v odpovědi

Pro každou spárovanou dvojici označme hodnoty `aᵢ`, `bᵢ` v mmol/L, rozdíl `dᵢ = aᵢ − bᵢ` a časovou vzdálenost `gᵢ` v sekundách. Počet párů je `n`. Přestože kotvou může být B, výpočet vždy vrátí rozdíl ve směru **A minus B**.

| Pole | Přesný význam |
|---|---|
| `n_pairs` | Počet použitých párů; nejméně 30 |
| `mean_diff` | Aritmetický průměr `dᵢ`; kladné číslo znamená vyšší hodnoty A |
| `sd_diff` | Výběrová směrodatná odchylka rozdílů: odmocnina ze `Σ(dᵢ−průměr)² / (n−1)` |
| `median_abs_diff` | Medián absolutních rozdílů `abs(dᵢ)` |
| `p90_abs_diff` | Ze seřazených absolutních rozdílů prvek na nulové pozici `round(0,9×(n−1))`, nejvýše `n−1`; bez interpolace |
| `max_abs_diff` | Největší absolutní rozdíl |
| `rel_diff_pct` | Průměr `100×abs(aᵢ−bᵢ)/((aᵢ+bᵢ)/2)` pouze přes páry s kladným jmenovatelem; bez nich `None` |
| `discordant` | Počet párů splňujících `abs(dᵢ) ≥ max(1,7; 0,15×min(aᵢ,bᵢ))` |
| `discordant_pct` | `100×discordant/n` |
| `hypo_disagreement` | Počet párů, kde právě jedna hodnota je striktně pod 3,9 mmol/L |
| `hypo_disagreement_pct` | `100×hypo_disagreement/n` |
| `median_pair_gap_s` | Medián časových vzdáleností, zaokrouhlený na celé sekundy |

Rozdíly, jejich SD a absolutní souhrny se vracejí na dvě desetinná místa; relativní rozdíl a procenta na jedno. Používá se Python `round`, včetně jeho pravidla pro přesnou polovinu. Všechny mezní podmínky rozporu a hypoglykemické neshody se vyhodnocují před zaokrouhlením souhrnů.

`analyzed_from` a `analyzed_to` jsou první a poslední **čas kotvy skutečně spárovaného bodu**. `analyzed_hours` je jejich rozdíl v hodinách na jedno desetinné místo. Není to součet délek párů, aktivní doba senzoru ani statistika časového pokrytí. Například 30 párů po pěti minutách pokrývá rozpětí 145 minut, nikoli 150.

Každá rodina má také souhrn `readings`, `first`, `last`, `span_hours` a `readings_per_day`. Denní četnost je `počet / (vlastní rozpětí v hodinách / 24)` a vypočte se až od skutečného rozpětí alespoň jedné hodiny. Zaokrouhlené `span_hours=1,0` proto ještě neznamená dostupnou denní četnost: skutečných 59 minut se na 1,0 hodiny zaokrouhlí, ale četnost zůstane `None`. Souhrn rodiny zahrnuje všechny její načtené body, nejen ty použité v párech.

Výstup nese také oba štítky, ID kotvy a hustší řady a použité konstanty `threshold_floor_mmol`, `threshold_relative_pct`, `pair_window_s`. Čtenář tak může vysvětlit již vytvořený výstup podle jeho vlastních parametrů.

## Jak číst čísla a zobrazení

Při 30 shodně časovaných párech A=6,0 a B=5,0 mmol/L vychází průměrný rozdíl +1,00, SD 0,00, medián absolutního rozdílu 1,00 a relativní rozdíl `100/5,5 ≈ 18,2 %`. Žádný pár nepřekročí projektovou mez rozporu 1,7 mmol/L. Relativní souhrn tedy není stejná veličina jako procento párů označených za rozpor.

Dvojice 3,8 a 3,9 mmol/L představuje hypoglykemickou neshodu, i když je absolutní rozdíl jen 0,1. Dvojice 3,9 a 4,0 ji nepředstavuje. „Neshoda v hypoglykemii“ je zde porovnání dvou čísel vůči pevné hranici, nikoli počet klinických epizod nebo potvrzení jejich délky.

HTML uvádí průměrný rozdíl a směr „A čte výš“ nebo „B čte výš“, SD, medián s 90. percentilem, podíl rozporů, neshodu pod 3,9 a relativní rozdíl. Rámeček podílu rozporů používá v aktuálním rendereru neutrální barvu. SD je směrodatná odchylka; zobrazené znaménko ± není interval spolehlivosti a označení v závorce „rozptyl“ ve výstupu nemění skutečně počítanou veličinu.

Souhrnný podíl rozporů nelze interpretovat jako podíl celého času s neshodou. Každý spárovaný bod má stejnou váhu a nepravidelně pokryté úseky tak nepřispívají podle své délky. Relativní rozdíl mezi oběma senzory není nezávisle stanovená přesnost proti referenci. Služba nepočítá interval nejistoty těchto výsledků a nevyvozuje, který přístroj je vhodnější.

Prahy 30 párů, šest hodin, 150 sekund a pravidlo rozporu jsou konkrétní implementační volby projektu. Komentář zdrojového kódu vysvětlující jejich původ nenahrazuje odborný důkaz. Čistopis nepřebírá obecný uklidňující soud o „normálním rozdílu senzorů“ ze staršího komentáře.

## Chyby, čistý helper a ověření

Samostatný `compare_rows` neprovádí databázové filtry ani šestihodinovou bránu a může vrátit výsledek již z 30 párů za 145 minut. Nezaručuje ani úplnou odolnost vůči vadnému objektu: chybějící atribut `value` vyvolá `AttributeError`; konečnost čísel neověřuje a syntetická řada `NaN` vyvolala chybu při výpočtu SD. Běžná databázová cesta má vlastní typové a hodnotové smlouvy, ale ty není správné připsat čistému helperu.

Všech 12 symbolů služby má [samostatnou referenci](../reference/backend/cgm-porovnani.md). Provedeno 66 kontrol nad syntetickými vstupy, včetně původního výpočtu, skutečných SQL filtrů a obou dotazů na minimálním testovacím modelu v RAM SQLite. Asynchronní obal byl nahrazen bezprostředním adaptérem a předání do CPU výpočtu sledoval explicitní záznamník. Výsledek dokládá aritmetiku a popsané větve; nový report nad skutečnými pacientskými daty, nové vykreslení PDF/HTML ani klinická validace nebyly provedeny.
