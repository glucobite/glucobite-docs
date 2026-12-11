# Kontroly výzkumných dat a hranice jejich použitelnosti

Importer ověřuje syntaktický kontrakt a vlastní technická pravidla kvality. Jeho výstup není klinické posouzení, diagnostika, návrh dávky ani potvrzení, že darovaná data smějí být použita pro libovolný výzkumný účel. Šifrování, pseudonymizace, souhlasový příznak, validní JSON a nenalezení odlehlé hodnoty jsou různé vlastnosti. Žádná z nich sama neprokazuje zbývající vlastnosti.

Tato stránka popisuje tři vlastní neklinické pravidlové karty. Kryptografické primitivy, odvolací proof, schema otisk a protokolový převod 18,0182 mg/dL na 1 mmol/L se znovu nepočítají jako nové algoritmy. Samostatný výzkumný importer i syntetický generátor mají v aktuálním zdroji nadále faktor 18,0182. Běhový backend a mobil používají 18,0; nelze proto prohlásit číselnou paritu těchto větví. Je-li přítomné číselné gb_mmol, výzkumná kontrola je upřednostní před přepočtem ze sgv. Převod není nový zdroj pro léčebné rozhodnutí. Samotné výzkumné nástroje tato dokumentace nepopisuje.

## Syntaktické brány před kontrolou hodnot

Balíček nejprve musí projít age/ZIP a JSON kontraktem, přesnými otisky, příjemcem, deklarovaným účelem a povinným jádrem. Neznámý major nebo schema hash se odmítá. Současná konstrukce validatoru nepředává `format_checker`; ne všechny anotace kalendářních formátů proto představují zde zapnutý sémantický test. Explicitní typy, vzory a vlastní kontroly mají svůj konkrétní rozsah.

Platný manifest neprokazuje, že všechny skutečné události dárce byly zaznamenány, že zdrojové měření je přesné nebo že byl správně použit historický léčebný profil. Chybějící údaj se nedoplňuje nulou. Posunutý kalendář a zachovaný offset nejsou jistota neidentifikovatelnosti; DST může prozradit posun. Název jídla může obsahovat osobní údaj, i když má v DB vlastní sloupec.

<a id="calc-research-plausibility"></a>

## Věrohodnost hodnot pro označení ke kontrole

**Identita pravidla:** `CALC-RESEARCH-PLAUSIBILITY`. **Role:** vlastní QA heuristika v `validace.verohodnost`, volaná příjmem po plánu deduplikace a před potvrzením. Je aktivní pro datové balíčky v tomto importeru, nikoli jako pravidlo alarmů nebo terapie.

| Vstup | Výběr a jednotka | Vlastní hranice |
|---|---|---|
| Glukóza | Číselné `gb_mmol`, jinak číselné `sgv / 18.0182`, výsledek mmol/L | Mimo uzavřený interval 1,1–33,3 → nález. |
| Změna glukózy | Sousední body po seřazení číselného `date` (epoch ms) | Pouze kladný časový rozdíl; absolutní změna > 1,1 mmol/L/min → nález. |
| Inzulín | Číselné `treatments[].insulin`, U | Mimo uzavřený interval 0–100 U → nález. |
| Sacharidy | Číselné `treatments[].carbs`, g | Mimo uzavřený interval 0–2000 g → nález. |

Při obou glukózových polích má `gb_mmol` přednost. Heuristika neověřuje jejich vzájemnou shodu. Pro rychlost se používá:

`dt_min = (t2_ms - t1_ms) / 60000`

`r = abs(g2_mmol - g1_mmol) / dt_min`, pouze pro `dt_min > 0`.

Rovnost hornímu limitu rychlosti je povolena; stejný čas má nulový rozdíl a do rychlosti se nezahrne. Body bez číselné glukózy se přeskočí, bez číselného času nepřispějí do rychlosti. Chybějící inzulín nebo sacharidy nejsou hodnota nula a samy o sobě nevytvoří tyto konkrétní range nálezy. Žádná minimální délka řady, pokrytí senzoru, interpolace nebo klinické časové okno se zde nepožaduje.

Výstupem je seznam počtových důvodů `cgm_mimo_rozsah:N`, `cgm_prilis_rychla_zmena:N`, `davka_mimo_rozsah:N`, `sacharidy_mimo_rozsah:N`. Hodnoty se neopravují, nezaokrouhlují ani nedopočítávají. Nepotvrzený výsledek zůstává `nahled` s nálezy. Potvrzený dar se uloží `ke_kontrole`, pokud je seznam neprázdný; jinak `prijato`. Příkaz `build` vybírá pouze `prijato`. Ke kontrole je tedy odložení výzkumné použitelnosti daného daru, ne odmítnutí obálky a ne automatické vymazání.

Kontrola běží nad celým aktuálním balíčkem, včetně verzí, které může merge ignorovat. Nižší-seq odlehlý dokument proto může označit celý nový dar ke kontrole, i když starší data v `events` nepřepíše. Naopak prázdný seznam nálezů neověřuje úplnost, původ, fyziologii, správnost dávky nebo vhodnost pro konkrétní hypotézu. CLI nemá implementovaný přechod ke kontrole → přijato.

Číselné meze jsou vlastní parametry kódu. V této dokumentaci není doložen primární odborný podklad pro jejich klinické použití a žádná klinická garance se z komentáře o „fyziologii“ neodvozuje. Populace a externí klinická validace této QA heuristiky nejsou doloženy. Testy obsahují syntetický otrávený scénář a ověřovací očekávání, ale při dokumentování nebyly spuštěny.

<a id="calc-research-merge"></a>

## Slučování verzí a výmazové značky

**Identita pravidla:** `CALC-RESEARCH-MERGE`. **Role:** vlastní technické pravidlo identity a pořadí v `deduplikace.naplanuj`; výstupem je plán, nikoli nový zdravotní odhad. Zápis provádí až příjem s potvrzením.

Pro událost s přesným UID `u` a příchozí sekvencí `q` platí pořadí:

1. Pokud tentýž balíček obsahuje výmaz UID `u`, událost se přeskočí a rozhoduje výmazová větev.
2. Uložená tombstone s `seq >= q` událost zablokuje.
3. Bez uložené události vznikne `nove`.
4. Uložené `seq < q` vytvoří `nove_verze`; celé relevantní údaje se nahradí.
5. Uložené `seq > q` vytvoří `ignorovane_starsi`.
6. Při rovnosti seq vznikne `beze_zmeny` bez porovnání obsahu.

Příchozí tombstone se ignoruje, existuje-li novější událost nebo stejná/novější tombstone. Jinak se naplánuje smazání události a uložení výmazové značky. Novější přijatá událost může překonat starší tombstone; její potvrzený zápis ji odstraní.

Denní souhrny používají klíč zdroj/posunuté datum v rámci dárce, profily vlastní UID. V obou větvích se zapisuje nový nebo vyšší seq a stejný/nižší se ignoruje. Nejde o sčítání opakovaných dávek, sacharidů nebo kroků. Neexistuje zde obecný tombstone mechanismus pro všechny tabulky podle jejich názvu.

Identita výmazu je přesná rovnost řetězce UID. Nástroj nerozpoznává, že odlišné HMAC texty mohou pocházet z jedné sensor session. Při exportních variantách `id`, `id:start` a `id:stop` nelze bez společného kontraktu očekávat smazání všech souvisejících událostí. `gb_table` a `deleted_date` se k tomuto propojení nepoužijí.

Mapy vstupují z DB před transakcí. Jednotlivý UPSERT znovu nevynucuje vyšší seq, a pravidlo proto popisuje sekvenční plán, nikoli dokázanou serializovatelnost souběžných importerů. Stejné seq se změněným payloadem není zde rozpor automaticky rozpoznaný porovnáním. Provenance dokládá sedm větví event/tombstone rozhodnutí, nikoli kompletní archiv historických hodnot.

<a id="calc-research-selection"></a>

## Donorové rozdělení a manifest výběru

**Identita pravidla:** `CALC-RESEARCH-SELECTION`. **Role:** vlastní výzkumné organizační pravidlo v `kniha.los_pro_dar` a `zaloz_build`, nikoli validace modelu nebo populace.

První sekvenčně přijatý dar dárce převezme existující los; není-li, vytvoří `r` systémovým náhodným generátorem. Při `r < 0.2` je `zapeceteno`, jinak `vyvoj`. Rovnost 0,2 náleží do vývojové skupiny. Každý další dar má zdědit donorův los. Parametr podílu lze změnit přímým API, ale CLI jej nevystavuje a helper nevynucuje interval 0–1. Náhodné rozdělení samo negarantuje přesně 20 % u konečné skupiny.

Běžný build vybírá dary druhu data, stavu přijato, skupiny vývoj, bez suppression a s dovoleným účelem (výchozí `data_donation`). S neprázdným `--otevrit-zapecetene-pro` místo toho vybírá zapečetěnou skupinu. V transakci zaznamená první `burned_for_hypothesis` a uloží manifest. Výběr však hodnotu burned nefiltruje; existující marker není vynucený jednorázový přístup a další hypotéza sama o sobě nevyvolá odmítnutí.

`build_id = first16hex(SHA256(spec_sha + ':' + los + ':' + join(sorted_donation_ids, ',')))`.

Do tohoto identifikátoru nevstupuje hypotéza, seznam účelů ani týden. Identický vstup může vést k primárnímu klíči již existujícího buildu; neexistuje idempotentní upsert. Řetězec spec není ověřen čtením protokolu. Výstup obsahuje donor a donation ID, ne datový soubor, nezávislou testovací metriku nebo model. Po odvolání se dotčený manifest označí, ale žádný již vzniklý externí výstup se tím sám nesmaže.

Rozdělení se snaží zabránit míchání stejného dárce mezi vývoj a zapečetěnou skupinu. V DB však není unikátní invariant jediného losu per donor a nepokrývá se zde celý návrh výzkumného protokolu, časová validace nebo nezávislá externí validace. Aktuálně sloučené události a seznam darů v manifestu také nejsou automaticky historicky reprodukovatelný dataset. Výzkumnou vhodnost musí posoudit konkrétní protokol a doložený postup.

## Analytické příklady a stav kontroly

Následující očekávání jsou nezávisle slovně a aritmeticky odvozená z popsaných větví. Nejsou výstupy spuštěného importeru ani jeho knihoven.

| Syntetický vstup | Odvození | Očekávání |
|---|---|---|
| CGM 1,1 a 33,3 mmol/L | Oba body leží na uzavřené hranici | Žádný range nález jen kvůli těmto hodnotám. |
| CGM 1,0 mmol/L | 1,0 < 1,1 | Jeden `cgm_mimo_rozsah`. |
| CGM 6 → 17 mmol/L za 10 min | 11 / 10 = 1,1 | Rovnost rychlostnímu limitu, bez nálezu této rychlosti. |
| CGM 6 → 17,1 mmol/L za 10 min | 11,1 / 10 = 1,11 | Jeden nález rychlé změny. |
| Stejný timestamp pro dva body | dt = 0 | Tato dvojice nevstupuje do rychlostního testu. |
| Dávka 100 U a sacharidy 2000 g | Horní hranice jsou uzavřené | Bez příslušného range nálezu; neznamená přijatelnou terapii. |
| Chybějící carbs s `gb_missing` | Není to číslo nula | Není touto heuristikou doplněno ani označeno jako 0 g. |
| Event seq 2 uložen, přichází seq 1 | 2 > 1 | Starší verze se ignoruje. |
| Tombstone seq 2, přichází event seq 2 | 2 >= 2 | Event se zablokuje. |
| Tombstone seq 2, přichází event seq 3 | 2 < 3 | Při potvrzení může novější event tombstone překonat. |
| První donor los s r = 0,2 | Není r < 0,2 | Skupina vývoj. |
| Dar ke kontrole | Build vyžaduje status přijato | Dar se nevybere bez ohledu na los. |

U numerických příkladů jsou uvedeny matematické mezikroky; programová shoda a tolerance konkrétní implementace nebyly změřeny. Metadata kontroly rozlišují statické čtení zdrojů, analytické očekávání, skutečný software test, provozní průchod a odbornou revizi. Poslední tři zde nejsou tímto textem prohlášeny za dokončené.
