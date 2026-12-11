# Serverový CGM souhrn, denní TIR a grafové podklady

**Výpočtová identita:** `CALC-STATISTICS-CGM-API` — Serverový souhrn, denní TIR a časové dvojice pro grafy.

[Technika](README.md) · [Statistiky v telefonu](../uzivatel/statistiky.md) · [Vzorce](../medicina/statistiky.md) · [Reference funkcí](../reference/backend/statistiky-cgm-api.md) · [Hodinkové okno](cgm-statistiky-knihovna.md)

**TECH-STATISTICS-CGM-API.** Tato část pokrývá čtyři čtecí operace statistického routeru. Všechny jsou pro přihlášený účet a používají jeho identifikátor z autentizační závislosti. Nezapisují dávku ani jiný zdravotní záznam. Popis se týká současného zdrojového stavu; izolované kontroly níže nevykonávaly autentizační vrstvu ani skutečný HTTP server.

| Cesta pod /api/v1/statistics | Období HTTP | Výstup bez dat |
|---|---|---|
| /cgm-stats | days: výchozí 14, 1–90 | Objekt převážně nul, počet 0 a gmi_stav=malo_dat; horní mezilehlé pásmo je při tir_high>13,9 null, osobní meze zachovány. |
| /daily-tir | days: výchozí 14, 7–90 | Prázdný seznam, chybějící dny se nedoplňují nulou. |
| /iob-cgm-overlay | hours: výchozí 24, 1–168 | Prázdný seznam uložených kladných IOB bodů. |
| /stress-cgm | days: výchozí 7, 1–30 | Prázdný seznam, pokud chybí stres, použitelné CGM nebo páry v toleranci. |

Uvedené meze vynucuje HTTP validace. Přímé volání Python funkce je samo nevynucuje. Problém dotazu nebo výpočtové závislosti není běžným prázdným výsledkem; tyto handlery většinou nechají výjimku obsloužit vyšší vrstvu. Telefon odlišuje chybějící data od neúspěšného načtení.

## Jeden společný CGM výběr

Souhrn, denní graf a párování stresu používají stejný dotaz. Pro účet vyberou source, value a timestamp v intervalu od since do now včetně. Vyloučí ruční a testovací zdroj, kalibrace, smazané řádky a čtyři podezřelé příznaky společného statistického filtru. Samotný trend_unreliable nevyřadí hodnotu. Výběr seřadí měření podle času, ale nevytváří DISTINCT a neslučuje rozporné duplicity.

Při více senzorech se volá reportová arbitráž. Segmenty určují vlastníka pro každý okamžik, takže výměna senzoru během delšího období nemusí zahodit celou starší část. Přesný přechod segmentu už patří novému vlastníkovi. Při jediné rodině zdroje se další arbitráž nepoužije. Výjimka nebo nepoužitelný výsledek vede na náhradní jeden zdroj s nejvyšším počtem řádků, při rovnosti podle názvu. Tato záložní větev nemá vlastní korekci kadence.

Pásmo arbitráže: backend 1.52.0 (nasazený 30. října 2026) předával pomocníkovi arbitráže pevné PRAGUE_TZ, současný kód repozitáře (změna TZ-N4, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) při více zdrojích pásmo pacienta z profilu. Reportová segmentace v2 ale parametr pásma nepoužívá (hranice klade na skutečný čas přepnutí senzoru) a kvalita zdroje se počítá bez pásma. Výběr řádků je proto v obou verzích stejný; změna přidává jen jedno čtení profilu. Denní třídění výsledků používá zónu profilu v obou verzích. V testu byl ověřen předaný argument; reportový algoritmus arbitráže byl nahrazen, takže tato sada neprokazuje velikost rozdílu u konkrétního pacienta v jiné zóně.

## Souhrn: tři různé informace o množství dat

Total_readings je počet vybraných řádků. Podíly pásem, průměr, SD a CV používají [časové váhy](../medicina/cgm-a-cas.md) oříznuté celým posuvným oknem. Pásma TIR, pod osobním cílem a nad osobním cílem respektují profilové meze; standardní hypo hranice a TITR zůstávají pevné. Meze se vracejí i v prázdné odpovědi, aby popisek cíle nebyl odhadnutý.

Sensor_active_percent používá reportový helper pro odhad pokrytí podle kadence a případných zdrojových segmentů. Days_with_data naproti tomu používá časové pokrytí jednotlivých 24hodinových úseků a hranici 70 %. Tyto údaje nejsou jen dvě zaokrouhlení téhož vzorce. Jeden počet měření ani jediné procento aktivity samo neurčuje stav GMI.

GMI se číselně spočítá i při gmi_stav=malo_dat. Omezení jeho prezentace je na čtenáři odpovědi: číslo nesmí použít bez stavu. Přídavná pole days_with_data/gmi_stav mohou u staršího kontraktu chybět; model pro ně připouští None. Prázdný nový výsledek má výslovně nulu kvalifikovaných dnů a malo_dat. Naopak kompatibilní chybějící pole není důkazem kvalitního záznamu.

Průměr a SD se zaokrouhlují na dvě místa, CV, podíly a odhad aktivity na jedno. GMI má vlastní pořadí převodů popsané v matematické kartě. Model odpovědi sám nekontroluje procentní rozsah nebo fyziologickou interpretaci; správnost závisí na celém výběru a výpočtu.

## Mezilehlá pásma a kumulativní hodnoty

TBR1 zahrnuje TBR2. TAR1 zahrnuje TAR2 jen při osobním horním cíli nejvýše 13,9. Nová pole `tbr_3_0_3_9_percent` a `tar_nad_cilem_do_13_9_percent` vyjadřují pouze části mezi hranicemi. Vznikají odčtením nezaokrouhlených podílů, max(0,…) a teprve potom round1. Horní pole je při tir_high>13,9 None i v současné implementaci a také při prázdných datech; není to automatický důkaz starého serveru.

[Úplná karta pásem](../medicina/mezilehla-cgm-pasma.md) uvádí přesné nerovnosti, nulu/null, vážené příklady a rozdíl 0,1 při zaokrouhlení. Současný mobilní model nečte tato dvě nová pole; nelze z aditivní odpovědi odvozovat nově zobrazený ovládací prvek. Původní osobní pruh používá below_target, TIR a TAR1.

## Denní graf: místní den a společné váhy

Data se načtou za posuvné období a potom roztřídí podle místního dne profilu s pražským fallbackem. Naivní čas pomocník chápe jako UTC. Stejný bod 22:05 UTC v letním pražském čase patří už do dalšího dne; při jiném pásmu může zůstat v původním dni.

Časové váhy se spočítají před rozdělením, nad celou řadou. Podpora bodu u půlnoci se tedy nepřepočítává zvlášť pro oba kalendářní dny; celá váha se přiřadí dni jeho timestampu. Denní graf je jiná vrstva než reportová denní okna s vlastním ořezem. Vybraný senzor a základní pásma jsou sdílené, ale bez dalšího srovnání nelze slíbit totožný denní výsledek každého výstupu.

Vrací se pouze dny s řádky, vzestupně. Žádný minimální počet bodů za den se v tomto handleru nevyžaduje. Čtenář proto musí rozlišit jeden bod a dobře pokrytý den. Reading_count je počet bodů dne; není to vážená doba ani počet nezávislých vzorků.

## IOB graf používá uložené dvojice

IOB overlay čte IOBTimeline a vrací jen kladné IOB. Neprovádí nové párování s aktuální tabulkou CGM a neznovuověřuje zde kvalitu původně uloženého měření. IOB i známé CGM zaokrouhlí na dvě místa. Uložené CGM0 se kvůli pravdivostní podmínce přeloží na None.

Dotaz má dolní mez období, ale nemá horní mez now. Syntetický budoucí řádek byl proto ve výstupu zahrnut. To neprokazuje výskyt takového bodu na skutečném serveru; vysvětluje to však rozdíl oproti společnému CGM výběru, který budoucnost vyřazuje. Nuly IOB v tomto grafu chybí záměrně, takže prázdné místo neznamená průběžně vypočtenou nulovou křivku.

## Stresový graf páruje body nově

Zdrojem je GarminRealtimeReading, tedy konkrétní starší tabulka průběžných hodnot. Samotná existence metriky v jiné novější Garmin tabulce ještě nezaručuje bod v tomto grafu. Dotaz vybírá účet, oba časové kraje včetně a neprázdný stres; nula je platný údaj. Bez stresových bodů se další CGM dotaz neprovádí.

Společný CGM výběr odstraní nevyhovující řádky a rozliší zdrojové segmenty. Čistý párovací helper potom každému stresovému času přiřadí nejbližší CGM nejvýše 7,5 minuty daleko. Rovnost tolerance projde. Při stejně vzdáleném starším a novějším bodu vyhraje starší. CGM je defenzivně seřazené, výstup zachová pořadí stresových bodů a jeden CGM může být použit opakovaně.

Duplicitní CGM časy se neslučují: přesně v jejich čase binární hledání vezme první odpovídající hodnotu, těsně po nich může vzít poslední levý bod. To je další důvod, proč kvalitní vstup a deduplikace patří před interpretaci grafu. Výstup používá čas stresu a CGM zaokrouhlené na dvě místa. Helper umí round_ndigits=None pro jiné volající; tento endpoint jej nepoužívá.

Grafový endpoint nepočítá koeficient korelace ani neprokazuje, že stres způsobil změnu glykémie. Časová blízkost je podmínka páru, ne závěr o příčině. Pro technickou složitost platí řazení CGM a binární hledání pro každý stresový bod, tedy O(m log m+n log m); starší lineární zkratka v komentáři není přesný horní odhad.

## Důkaz a návaznost

Třináct symbolů routeru a oba symboly párovací služby mají [úplnou referenci](../reference/backend/statistiky-cgm-api.md). Původní vybrané definice, schémata a SQL byly ověřeny v48 kontrolách nad syntetickými modely a SQLite v paměti. Reportová arbitráž a pokrytí byly řízenými náhradami: ověřeno předání parametrů a použití výsledku, nikoli jejich algoritmy. HTTP limity a autentizační vazby jsou doloženy čtením registrovaných definic, nikoli živým průchodem.

Přípravný běh odhalil chybně umístěné syntetické půlnoční body; vstup byl opraven bez změny aplikace nebo očekávaného pravidla. Finálních 48 kontrol prošlo. Další části statistik, výpočty ISF a nutriční den mají vlastní karty a důkazy. [Návod pro uživatele](../uzivatel/statistiky.md) vysvětluje, jak se tyto výstupy skutečně zobrazují v telefonu.


## Pořadí kvality vůči reportovému výběru

Tento router vyřazuje podezřelé příznaky již v načítacím dotazu před arbitráží. Report načítá podklad arbitráže bez této podmínky a kvalitu vyřadí až ve výsledném výběru. Ani při shodné pomocné funkci proto nejsou vstupy arbitráže vždy shodné. Syntetický souběh minutového frozen zdroje a platného pětiminutového zdroje doložil rozdíl: reportová jednodotazová příprava vybrala první zdroj a následně nula platných řádků; předem kvalitativně vybraný vstup ponechal 24 bodů druhého. Nejde o nový běh celého statistického endpointu. [Přesný výklad](report-cgm-vyber-a-pokryti.md).
