# Opožděný vzestup a údaj o druhé dávce

[Medicínská příručka](README.md) · [Hodnocení jídla](hodnoceni-jidla.md) · [Označení dávky uživatelem](../uzivatel/pizza-oznaceni.md) · [Reference](../reference/backend/protokoly-jidel.md)

Karta `CALC-MEAL-SECOND-DOSE` vysvětluje detekci označovanou v aplikaci jako pizza efekt a výpočet údaje o historické druhé dávce. Karta `CALC-MEAL-DECLARATION` popisuje následné sladění s ruční deklarací katalogového jídla. Tyto dvě vrstvy mají odlišné vstupy: z protokolů pochází naměřená historie a počet jednotek, z ruční deklarace přítomnost jevu a čas připomínky.

Stav produktu: aktivní serverová funkce s volitelným ručním zadáním. Výklad níže popisuje vlastní heuristiky kódu, jejich omezení a syntetické příklady. Nepředstavuje klinické schválení uvedených prahů nebo návod k podání vypočteného množství.

## Z jaké historie se vychází

Detektor bere nejvýše 20 nejnovějších vyhodnocených protokolů stejného účtu a katalogového `meal_id`, bez sdíleného bolusu. U duplicit jídelní události ponechá jen protokol s nejvyšším ID, nezávisle na úspěšnosti staršího řádku. `success=True` není podmínkou vstupního výběru. Vyhodnocený neúspěch nebo „nelze posoudit“ proto není automaticky vyřazen z obou detekčních cest.

Při méně než třech protokolech vrací `insufficient_data`, nezjištěný jev a prázdné hodnoty druhé dávky. Při alespoň třech prochází dvě cesty:

| Cesta | Z čeho se rozhoduje |
|---|---|
| Druhý vzestup křivky | Reálné CGM jednoho vybraného zdroje, dostatek dat, tvar křivky a rušivé události |
| Druhé dávky v historii | Akce inzulinu, jejich vazby, první dávka, štítky a další jídla |

Aktivní cesta z dávek nevyžaduje průchod starou CGM bránou. Záznam s doloženou druhou dávkou tak může přispět i bez použitelné křivky. Proměnná označovaná ve starších komentářích jako „večer“ neznamená filtr na večerní denní dobu: tento dotaz žádný takový filtr nemá.

Jmenovatel je celkový počet vybraných protokolů. Položka přeskočená kvůli chybějící vazbě nebo chybějícím datům z něj automaticky nezmizí. To je podstatné při čtení četnosti.

## První a druhá dávka

Způsobilý bolus není prostřik a není označen jako dávka k jinému jídlu (`other_meal`). Vlastní, nepřiřazená i stará akce bez značky mohou pro tuto klasifikaci vyhovět. To je odlišné od historie **první dávky**, která vyžaduje vlastní vazbu `this_meal`.

První dávka je nejdřívější způsobilý bolus v intervalu −30 až +360 minut vůči jídlu. Jediný pozdní bolus ve 47. minutě je tedy první dávkou. Druhou je jiný způsobilý bolus striktně po 30. minutě, pokud nemá `pizza_label='ne'`. Bez nalezené první dávky není ani druhá.

Pomocník druhých dávek zachovává pořadí akcí a sám nezavádí další horní mez jejich času. Běžný builder ale ukládá bolusové akce jen od −90 do +240 minut. Rozhraní otázky „Byla to pizza dávka?“ hledá dávky až do šesti hodin; jeho širší okno samo neznamená, že každá taková dávka vstoupí do běžně sestavené čtyřhodinové historie detektoru.

Z jednoho protokolu se do průměru vezme pouze první nalezená druhá dávka. Pokud se mezi +30 minutami a touto dávkou plus 15 minut nachází jiné nesmazané jídlo, záznam se pro dávkovou cestu přeskočí. Úspěšnost se vykáže samostatným počtem `protocols_successful_with_second`; pro samotné započtení druhé dávky není vyžadována.

## Druhý vzestup CGM

Aktivní křivka používá stejné filtry kvality, výběr jednoho zdroje a datovou bránu jako [hodnocení jídla](hodnoceni-jidla.md). Oproti přímému hodnotiteli zde dotaz výslovně končí nejpozději v `now`. Výchozí glykémie je bod vybraného zdroje poblíž jídla, jinak uložené `cgm_before`, jinak 6,0.

Algoritmus tvaru:

1. Najde nejvyšší hodnotu mezi 0 a 90 minutami.
2. V následujících nejvýše 60 minutách po tomto vrcholu najde minimum.
3. Minimum musí být striktně pod výchozí hodnotou plus 1,0 mmol/l.
4. Po tomto minimu najde další maximum. Za druhý vzestup považuje rozdíl striktně větší než 1,5 mmol/l.

Hodnoty používají minutové offsety zaokrouhlené při tvorbě křivky. Při stejných extrémech vyhrává první položka ve vstupním pořadí.

Další jídlo nebo nesmazaná dávka bez prostřiku mezi +30 a +180 minutami může vzestup potlačit. Dávkový dotaz v této konkrétní kontrole neomezuje `insulin_type` na `rapid`. Výjimku tvoří přítomnost akce, kterou starší pomocník rozpozná jako pozdní bolus nepatřící jinému jídlu. Tento pomocník nevyžaduje první dávku a nečte odpověď `pizza_label`. Nelze tedy přenášet všechna pravidla klasifikace druhé dávky beze změny do potlačení rušivé křivky.

## Četnost a čas připomínky

Jev je zjištěn, pokud alespoň polovina všech vybraných protokolů má druhý vzestup **nebo** alespoň polovina má druhou dávku. U tří protokolů jsou potřeba dva. Četnost ve výstupu je větší z obou počtů dělená celkovým počtem; nejde o velikost sjednocení obou skupin.

Výchozí čas připomínky má toto pořadí:

1. Pokud existují druhé dávky, medián jejich časů, zaokrouhlený na minuty, bez odečtu předstihu.
2. Jinak medián časů druhého vrcholu minus 15 minut.
3. V obou větvích nejméně 15 minut; při chybějícím podkladu `None`.

Název `avg_second_delay_min` tak označuje medián času, zatímco velikost druhé dávky níže používá aritmetický průměr. Stav `no_pattern` může stále obsahovat dílčí dávku nebo čas z menšího počtu protokolů. Samotná přítomnost čísla proto není totožná s `detected=True` a připomínku musí řídit výsledný stav.

## Přepočet množství na porci

Vstupy jsou zarovnané dvojice pozorované druhé dávky `dᵢ` v U a absolutní porce `pᵢ`, katalogová referenční porce `P` a násobitel požadované porce `m`. Reference i násobitel musí pocházet ze stejného základu jako výpočet první dávky. Hodnota `portions` uvnitř protokolu představuje absolutní `portion_value`, nikoli nutně počet porcí o velikosti jedna.

```text
za_katalogovou_porciᵢ = dᵢ × P / pᵢ
průměr_za_porci = round(mean(za_katalogovou_porciᵢ), 2)
škálované_číslo = round(průměr_za_porci × m, 1)
```

Před přepočtem se určí naměřené poměry `pᵢ/P`. Požadovaný násobitel smí ležet od poloviny nejmenšího do dvojnásobku největšího naměřeného poměru, obě meze včetně. Mimo tento pás se číslo skryje; neořezává se na hranici pásu.

Škálovaná hodnota větší než 30 U se skryje, přesně 30 U ještě projde. Hodnota menší než 0,1 U se po zaokrouhlení skryje. Tyto meze jsou ochrany zobrazení implementace, nikoli tvrzení o vhodné individuální dávce.

Osobní maximum je **největší skutečně zaznamenaná surová druhá dávka** z použitých vzorků, zaokrouhlená na jedno desetinné místo. Není to maximum přepočtené na nynější porci. Překročení tohoto maxima číslo nesnižuje ani neskryje: vrací `scaled_above_usual_max` a příznak upozornění.

Syntetický příklad: 8, 10 a 9 U při stejné jednotkové porci dávají průměr 9 U. Při násobiteli 2 vyjde 18 U, které se ještě vejde do pásu porcí i absolutní meze. Protože je více než dosavadních 10 U, výstup obsahuje upozornění na překročení osobního maxima. Jde o ilustraci chování kódu, nikoli doporučení takovou dávku podat.

## Chybějící porce a důvody skrytí

| `second_dose_basis` | Význam |
|---|---|
| `scaled_to_portion` | Úplný přepočet s platnými porcemi |
| `scaled_above_usual_max` | Přepočet nad nejvyšší použitou surovou dávkou; číslo zůstává |
| `unscaled_no_portion_context` | Volající nemá platný násobitel, například detail katalogu |
| `unscaled_no_catalog_portion` | Chybí platná referenční porce |
| `unscaled_missing_protocol_portions` | Chybí platná porce alespoň jednoho vzorku nebo nesedí délky polí |
| `unscaled_error` | Výpočet narazil na chybu; použije se dostupný záložní průměr |
| `hidden_out_of_measured_range` | Násobitel je mimo povolený pás naměřených porcí |
| `hidden_above_absolute_max` | Číslo je nad 30 U |
| `hidden_below_minimum` | Škálované zaokrouhlené číslo je pod 0,1 U |

Chybějící porce se pro druhou dávku nedosazuje automaticky jako jedna katalogová porce. Větve bez přepočtu vracejí zaokrouhlený průměr surových dávek a také kontrolují absolutní maximum. Dolní mez 0,1 je výslovnou součástí škálované větve; nelze ji dokumentovat jako dodatečný univerzální filtr každého libovolného historického vstupu. Bez druhých dávek zůstávají hodnoty prázdné a počet vzorků nula.

## Upozornění nad 40 % TDD

Pokud je známá kladná konečná průměrná denní dávka, pomocník spočítá `round(TDD × 0,4, 1)`. Vydané číslo striktně nad touto již zaokrouhlenou mezí označí `second_dose_above_tdd40=True`. Samotné číslo druhé dávky nezmění. Při chybějící či neplatné TDD jsou informace o průměru a mezi `None` a příznak vypnutý.

Tento informační doplněk je samostatný wrapper. Detektor jej automaticky ve všech voláních nepřidává; příslušná volající místa kalkulačky a detailu katalogu jej doplňují z vlastního kontextu.

## Ruční deklarace má tři stavy

`DeclaredSecondRise.has_second_rise` může být `True`, `False` nebo `None`. `False` je vědomé popření, `None` znamená, že se uživatel nevyjádřil. Ruční čas se pro již uložená data ořezává do 20–300 minut. Zdroj uložené deklarace je `declared` nebo přijaté `detected`; `both` je až závěr porovnání.

| Výsledek porovnání | Co se stane |
|---|---|
| `unknown` | Bez ručního vyjádření a bez zjištěného jevu |
| `detected_only` | Platí naměřená přítomnost a čas |
| `declared_only` | Platí ruční zadání; měření dosud nemá dost protokolů pro opačný závěr |
| `agreement` | Shoda přítomnosti; u dvou kladných časů rozdíl nejvýše 20 minut |
| `conflict_timing` | Obě strany říkají ano, ale časy se liší o více než 20 minut; ruční čas dál platí |
| `conflict_presence` | Dostatečně doložené měření a ruční zadání se liší v přítomnosti; ruční hodnota dál platí |

Pokud obě strany říkají ano, ale jeden čas chybí, kód vrací `agreement`; neznamená to prokázanou časovou shodu. Ruční ne a měřené ne se také označí jako shoda, i když má měření málo protokolů. Doloženost negativního měření se zvlášť zkoumá ve větvi, kde se přítomnost rozchází.

Rozpor se znovu nepředkládá, pokud se jeho aktuální naměřený klíč rovná už uloženému `reviewed_delay_min`. Klíčem je konkrétní naměřený čas, −1 pro nezjištěný jev a −2 pro zjištěný jev bez času. I posun klíče o minutu může znovu vyžádat rozhodnutí; tolerance 20 minut slouží porovnání ručního a měřeného času, nikoli této paměti dřívějšího rozhodnutí.

Počet jednotek se vždy přebírá z měření. Ruční ne může vypnout výsledný jev a připomínku, ale samotné pole s naměřeným počtem jednotek může ve slovníku zůstat. Klient proto musí respektovat výsledné `detected` a kontext, ne jen testovat přítomnost čísla. Výstup uchovává i oddělené části `declared`, `measured`, `transparency` a původ `second_dose_source`.

<a id="odborny-kontext"></a>
## Odborný kontext

Systematický přehled [Bell et al., 2015](https://diabetesjournals.org/care/article/38/6/1008/37384/Impact-of-Fat-Protein-and-Glycemic-Index-on) uvádí vliv složení jídla a nejednotné výsledky strategií dávkování. V dokumentaci byl ověřen pouze abstrakt; přesný rozsah má [L3-04](zdroje.md#l3-04).

Tato obecná souvislost neposkytuje ověření konkrétního detektoru GlucoBite, jeho četností, časových oken, přepočtu historického množství ani připomínky. Tyto části výše zůstávají označené jako vlastní implementační pravidla. Novější literatura není důvodem potichu změnit popis běžícího algoritmu.

## Doložení

Původní výpočty, srovnávání, helpery deklarace i hlavní větve detektoru jsou zahrnuty v dokumentačním ověření se 182 syntetickými kontrolami. Databázové řádky a okolní IOB, rozpad dávky, konfigurace a transakční účinky byly výslovné náhrady. Nejde o výsledek na pacientské kohortě. Implementační prahy této karty jsou vlastní pravidla GlucoBite; obecná [bibliografie](zdroje.md) nemá být zaměňována za jejich individuální klinickou validaci.

Navazující [mobilní kontrakt](../technika/pozdni-vzestup-mobilni-kontrakt.md) rozlišuje serverový výpočet od převodu odpovědi a skládání vysvětlení. Klientské texty samy prahy znovu nepočítají.

Ruční zadání a vyřešení rozporu vede krok za krokem [návod detailu katalogového jídla](../uzivatel/detail-jidla.md). Odlišuje přímo uloženou serverovou deklaraci od místní úpravy názvu či živin.

[Mobilní plánování a text pizza připomínky](../technika/pizza-pripominky.md) mají vlastní časové a zobrazovací brány. Serverový výpočet čísla, přijetí odpovědi do plánu a snapshotový text jsou oddělené smlouvy; formatter sám 40% TDD bránu nepřepočítává.
