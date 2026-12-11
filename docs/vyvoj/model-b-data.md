# Model B: osobní a veřejné datové vstupy

[Vývoj](README.md) · [Kontrakt B](../medicina/model-b-kontrakt.md) · [Volitelný kontext](../medicina/model-b-kontext.md) · [Reference adaptérů](../reference/backend/model-b-data.md)

Tyto adaptéry připravují offline výzkumné dvojice jídlo–dávka a jejich podklady. Základní měřitelnost následku ověřuje až [kontrakt B](../medicina/model-b-kontrakt.md). Načtená dvojice tedy ještě není platnou trénovací epizodou a už vůbec ne důkazem správné dávky. Platnost odpovídá [snímku V1](../zmeny/vydani.md).

## Osobní export

`model_b_personal_data.load_personal_model_b_export` čte určený adresář a samostatný soubor odhadů sacharidů. Neotevírá DB, nic nesynchronizuje a nevytváří export. Vyžaduje pět souborů:

| Soubor | Obsah a podmínka |
|---|---|
| `model_b_meta.csv` | Právě jeden řádek; `export_schema_version` musí být `model-b-m0-export-v2`. Pásmo přebírá z `timezone`, při chybějící/prázdné hodnotě před ořezem použije Europe/Prague. Samotný loader platnost názvu pásma neověřuje. |
| `m0_glucose_readings.csv` | `reading_id`, `value` v mmol/l, `timestamp`, `created_at`, `source`, `sensor_token`, `is_calibration`, `is_deleted`. Čas dostupnosti je created_at. Následnou kvalitativní filtraci zajišťuje CGM kontrakt. |
| `model_b_meal_events.csv` | Identita události, čas jídla, created_at, updated_at, deleted_at, meal_id, velikost a jednotka porce a katalogové sacharidy, výchozí porce a její jednotka. |
| `model_b_insulin_doses.csv` | Identita, U, čas podání, created_at, zdroj, typ, podtyp, meal_event_id, prostřik a smazání. U této tabulky loader výslovně kontroluje všechny požadované sloupce. |
| `model_b_meal_responses.csv` | Identifikátory uložených odpovědí na jídlo. Převádí je na množinu pro inventuru; hodnoty starých výsledků nepoužívá jako nový cíl epizody. |

Samostatný soubor sacharidů vyžaduje sloupce `meal_id`, `name`, `carbs_grams_estimate`, `confidence`, `note`. Identita musí být neprázdná a jedinečná, odhad konečný a kladný, důvěra `high`, `med` nebo `low`. Neplatný řádek či duplicitní meal_id zastaví načtení. Sloupce name/note musejí existovat, jejich text ale loader při výpočtu nevyužívá. Soubor je povinný i tehdy, kdyby všechny použitelné potraviny měly vlastní katalogové sacharidy.

CSV se čte jako UTF-8 s podporou BOM a s čárkovým oddělovačem. Číselná pole osobního adaptéru přijímají i desetinnou čárku, pokud je pole v CSV správně uzavřené. Základní `_float` může vrátit NaN/nekonečno; konečnost se kontroluje až v konkrétních větvích. Časy musejí mít pásmo. Parser sjednocuje Z a zkrácené offsety, zlomek sekundy ořeže/doplní na šest číslic a převádí do UTC. Chybu neznámého či chybějícího času propouští.

## Výběr podaných dávek a párování

Platná rychlá dávka má konečné kladné U, patří do kanonické množiny rychlých typů, není ze zdroje `mock`, není prostřik a není smazaná. Název typu se převádí na malá písmena, ale neodstraňují se jeho okrajové mezery; typ rapid s okrajovými mezerami se proto nepřijme. Zdroj mock se naopak ořezává. Chybějící podtyp dostane novorapid.

Jídlo musí být nesmazané a mít **právě jednu platnou rychlou dávku s výslovně shodným `meal_event_id`**. Časově blízkou nepřipojenou dávku tento adaptér nehádá. Žádná nebo více připojených dávek jídlo vyřadí z kandidátů. Dávky bez vazby zůstávají ve společném inzulinovém streamu, protože mohou ovlivnit IOB.

Samotný loader nevyžaduje jídlo před dávkou ani maximální časový odstup. Také nevyřazuje kandidáta podle created_at/updated_at jídla. Jde o výslovnou offline rekonstrukci, kterou musí podle účelu dále posoudit hodnoticí protokol.

## Jak vzniknou sacharidy kandidáta

Nejdříve zkusí katalogové sacharidy označené `user_entered`, teprve potom odhad podle meal_id označený `ai_estimate`. Pro obě větve platí stejná úprava porce:

`sacharidy = základní sacharidy × skutečná velikost porce / katalogová výchozí velikost porce`.

Základ i katalogová výchozí porce musejí být konečné a kladné a jednotky se musejí **textově přesně shodovat**. Převod kg↔g ani vlastní odhad jednotek se neprovádí. Velikost skutečné porce tento helper samostatně nevaliduje; záporná porce může dát záporný kandidát, který musí odmítnout následný kontrakt.

Příklad: katalog 20 g sacharidů na 100 g potraviny a událost 200 g vytvoří 40 g sacharidů. Chybí-li katalogové sacharidy a offline odhad je 30 g na tutéž výchozí porci, vznikne 60 g s původem ai_estimate. Výsledek vždy nese zdroj a důvěru; model zde žádný jazykový odhad nově nespouští.

Čas `meal_available_at` se nastaví přímo na **čas dávky**, nikoli na skutečný created_at jídla nebo vznik odhadu. Pole inventury pojmenované `meals_with_point_in_time_known_carbs_and_one_dose` proto v této větvi počítá rekonstruované kandidáty. Název nepředstavuje důkaz tehdejší znalosti sacharidů.

## IOB, identita a otisk osobního balíku

Všechny platné rychlé dávky vytvoří události s fyzickým timestamp a zachovaným created_at jako dostupností. Pokrytí je jeden interval **od první po poslední platnou dávku**, s deklarovaným předpokladem úplné exportované paměti pera. Mezery mezi dávkami se samy neověřují. Začátek prvních 300 minut tím není pokryt pro plný IOB lookback; po poslední dávce se pokrytí automaticky neprodlužuje.

Adaptér má pevnou identitu osobního výzkumného subjektu `personal:user-1` a popis osobního auditního účelu. Neověřuje souhlas jiných účtů ani anonymitu vstupů. Tato jednoosobní cesta se nesmí automaticky vydávat za připravený víceuživatelský export; ten má vlastní pravidla souhlasů a identity.

Výsledek obsahuje subjekt, kandidáty seřazené podle času jídla a identity, časy všech nesmazaných jídel, množinu uložených response ID a diagnostické počty. Otisk hashují verze adaptéru, názvy a bajtové SHA pěti povinných souborů a verze/obsah souboru sacharidů. Otisk neobsahuje volitelné CSV hodinek; ta patří [samostatnému kontextu](../medicina/model-b-kontext.md). Hash je kontrola shody obsahu, nikoli anonymizační technika.

## Veřejné AZT1D dvojice

`model_b_public_data.load_azt1d_meal_actions` nejprve zavolá [základní AZT1D adaptér](model-a-data.md), včetně jeho kontroly CSV vůči archivu. Poté znovu čte CSV osob a připraví přísnější inzulinový stream. Loader čte obsah nalezených osob před vytvořením případného rozdělení na vývoj a holdout; samotný pozdější manifest tedy nedokazuje, že jejich soubory nebyly otevřeny.

Čas jídla a dávky je stejný timestamp stejného řádku. `EventDateTime` má v této větvi přesný formát `YYYY-MM-DD HH:MM:SS`, interpretuje se v America/Phoenix a převádí na UTC. Jídlo znamená **CarbSize ≥5 g**; kandidát navíc potřebuje **TotalBolusInsulinDelivered >0 U**. Předpokládaná dostupnost je tento fyzický čas, protože zdroj nemá oddělený ingest timestamp.

FoodDelivered a CorrectionDelivered jsou volitelně přenesené doplňující částky. Kladná food složka není podmínkou vytvoření kandidáta, hlavní dávkou je celkový dodaný bolus. Jídlo s alespoň 5 g se zapíše do seznamu všech jídel i bez kladného bolusu, aby pozdější jídlo mohlo označit rušivý vliv v outcome okně. Řádky pod 5 g nejsou v této definici jídlem.

## Přísný inzulinový stream AZT1D

| Stav řádku | Zacházení s inzulinem a pokrytím |
|---|---|
| Bazální rychlost v [0,15] U/h a platný nebo prázdný bolus | Může pokračovat interval úplnosti. Nula bazálu je známá nula. |
| Chybějící nebo nečíselný/nekonečný bazál | Přeruší pokrytí. Prázdné pole se nezapočte mezi neplatné neprázdné řádky, ale pokrytí přeruší také. |
| Bazál <0 nebo >15 U/h | Přeruší pokrytí a zvýší diagnostický počet. Hodnota se nepřepočítá domnělou změnou desetinné čárky. |
| Neprázdný nečíselný, nekonečný nebo záporný bolus | Přeruší pokrytí a zvýší počet neplatných bolusů. |
| Kladný konečný bolus při neplatném bazálu | Samotná bolusová událost zůstane zachována; úplnost streamu tím obnovena není. |
| Mezery mezi platnými bazálními řádky >10 min | Předchozí pokrytí se uzavře a začne nové. |

Dodané bazální U se počítají jako **aktuální rychlost × uplynulý čas od předchozího řádku / 60 min**, pouze pro kladný interval nejvýše 10 min. Událost dostane čas aktuálního řádku. Například 2 U/h po pěti minutách dává 1/6 U. Při začátku nového segmentu se zpětná dávka nedopočítá. Výpočet probíhá v pořadí CSV; až události inzulinu se nakonec setřídí. Vstupní chronologii je tedy nutné zajistit před touto cestou.

Limit 15 U/h je vlastní zamrazený filtr datového adaptéru, nikoli obecná doporučená dávkovací mez. Nula inzulinu uvnitř prokázaného intervalu a neznámé pokrytí po poruše jsou rozdílné stavy. Výsledné metadata zachovávají počty chyb po osobách; souhrnná inventura adaptéru samostatně agreguje zejména bazální chyby.

## Audit harmonizovaných polí MetaboNet

`audit_metabonet_meal_fields` čte Parquet přes PyArrow, pro vybrané studie (výchozí DCLP3, DCLP5, IOBP2) počítá řádky, kladné carbs/bolus a neprázdné meal_label. Připojí velikost, hash a celkový počet řádků souboru a projektovou politiku zdroje. Neznámou studii `policy_for` odmítne.

Pole `strict_known_carbs_triple_count=0` a stav `NO_KNOWN_CARBS_IN_HARMONIZED_SOURCE` jsou zde **pevně předepsané**, nikoli odvozené z právě naměřených počtů. V syntetickém Parquet s kladnými sacharidy tak současně vychází kladný carbs count a uvedený nulový strict výsledek. Helper nepáruje jídla ani nově nedokazuje, že gramy v jiném vydání dat chybějí. Pro jinou datovou verzi je potřebné nové posouzení schématu a významu, ne jen přečtení tohoto statusu.

## Zmrazení rolí osob

První `freeze_subject_split` setřídí unikátní osoby podle SHA verze adaptéru, hashe datasetu a identity osoby. Prvních požadovaných osob vyhradí do holdoutu, zbytek do vývoje; obě části musejí zůstat neprázdné. Výsledek popíše role a označí outcomes jako neotevřené. Helper sám čtení dat nezamyká.

Při předání dřívějšího manifestu musí být obě části neprázdné seznamy řetězců bez duplicit a průniku, holdout výslovně `sealed_holdout_outcomes_opened=False`, jeho velikost shodná a sjednocení osob přesně odpovídající aktuální populaci. Jinak funkce odmítne pokračovat. Při shodě role **přebere beze změny**, zachová původní otisk splitu a doplní nový hash zdroje a verzi adaptéru. Změna zdrojového obsahu nesmí sama přelosovat osoby.

Bez předaného manifestu helper stále umí vytvořit první split. Požadavek výslovné inicializace patří výzkumným vstupním skriptům; samotná funkce jej jako argument nemá. Chronologie změn a staré neplatné větve jsou vedeny v pracovní evidenci, nikoli jako alternativní návod.

## Ověření

Společné dokumentační ověření osobních, veřejných a kontextových adaptérů má 100 syntetických kontrol. Zahrnují povinné CSV, párování, zdroj sacharidů, pozdní ingest, přerušení inzulinového pokrytí, skutečný malý ZIP/Parquet, zachování rolí osob a chybové větve. Všechny testovací soubory jsou nově vytvořené umělé příklady. Skutečný osobní export ani veřejná kohorta nebyly čteny. Detaily jednotlivých funkcí uvádí [reference 33 symbolů adaptérů](../reference/backend/model-b-data.md).

Společné role externích studií, CGM-only načtení, časové předpoklady a denní otisky podrobně popisuje [externí adaptér MetaboNet/Shanghai](externi-vyzkumna-data.md).

Nad adaptéry stojí [M0 audit se zachováním rozdělení dat](model-b-m0.md). Ruční osobní CSV se smějí do tohoto postupu načíst až po [kontrole exportní hlavičky](osobni-vyzkumny-export.md).
