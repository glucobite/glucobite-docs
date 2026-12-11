# Model A: odhad budoucí glykémie a jeho meze

[Medicínská příručka](README.md) · [Technický běh modelu](../technika/model-a.md) · [Dohled nad modely](../dohled/modely.md) · [CGM a čas](cgm-a-cas.md)

ID: `CALC-MODEL-A`, `CALC-MODEL-A-KONTRAKT`, `CALC-MODEL-A-INTERVAL`. Vlastník: výzkum modelů a backend. Platnost: [snímek V1](../zmeny/vydani.md). Tato karta popisuje vykonávaný kontrakt vstupů, příznaků a predikce. Nejde o doporučení dávky ani o odborně schválené varování.

## Co je výstup a kdo jej dostává

Model A odhaduje **hodnotu CGM za 30 minut v mmol/l**. Vrací bodový odhad a dolní/horní mez nominálního 80% intervalu, nebo výslovný stav nedostupnosti s důvodem. Interval vyjadřuje konstrukci a kalibraci modelu; označení „80 %“ samo nezaručuje 80% pokrytí u každého člověka, senzoru nebo podskupiny.

Aktuální serverová cesta je sběr nanečisto (*shadow*): výsledek se zapisuje do vlastní tabulky, později se doplní pozorované CGM a provoz sleduje dohled. Plánovač používá pevně určený účet, výchozí příznak `MODEL_SHADOW_ENABLED` je vypnutý. Skutečnou aktivitu konkrétního serveru musí doložit jeho běhový stav. Číslo není připojeno do mobilního návrhu dávky, IOB ani alarmové cesty. Přítomnost funkce `infer` a souborů modelu není schválení uživatelského použití.

## Výběr a příprava měření

Kontrakt `cgm-contract-v2` přijímá identifikátor, hodnotu, čas měření, zdroj, volitelnou identitu senzoru, příznak kalibrace/výmazu a čas dostupnosti. Časy musí být s pásmem a převádějí se do UTC. Hodnota musí být konečné číslo včetně hranic **0,5–40,0 mmol/l**. Vyřazení probíhá v pořadí: smazaný záznam, `manual`, `mock`, kalibrace, prázdný zdroj, neplatná hodnota, neplatný čas. Tato technická mez nenahrazuje posouzení kvality senzoru.

Zdroj se ořízne a převede na malá písmena. Rodina začínající `libre` je Libre, začínající `dexcom` Dexcom, ostatní zůstávají vlastním názvem. Chybějící sériové číslo používá společný klíč `<unknown>`. U dvou neidentifikovaných senzorů stejného zdroje tak nelze jen tímto polem zaručit jejich oddělení.

Duplicity se hledají podle přesného zdroje, klíče senzoru a času měření. Při shodě hodnot po zaokrouhlení na devět desetinných míst zůstane řádek s lexikograficky nejmenším textovým ID; ostatní dostanou `duplicate_exact`. Rozporná skupina se vyřadí celá jako `duplicate_conflict`. Výběr shodné duplicity neupřednostňuje nejdřívější čas dostupnosti.

Session je souvislá řada stejného zdroje a senzoru. Nová vznikne při mezeře **větší než 30 minut**; přesně 30 minut ji nerozdělí. ID session odvozuje kontrakt z jejího počátku. Proto se při doplnění dřívější historie může změnit; při doplnění reality se kotva znovu hledá podle uložené identity, nikoli jen podle starého ID session.

V okamžiku rozhodnutí `t` se berou body v uzavřeném okně `[t − 10 min, t]`, které mají `available_at ≤ t`. Obecně šířku určuje minimum nastavené čerstvosti a okna souběhu. Z každé session zůstane nejnovější dostupný bod. Žádný kandidát znamená `no_fresh_available_candidate`. Jeden se použije. U více kandidátů rozdíl maximum minus minimum **větší než 1,0 mmol/l** znamená `concurrent_sensor_conflict`; při rozdílu přesně 1,0 se pokračuje s nejčerstvějším. Shody deterministicky rozhodnou další časové a textové klíče. Není zde uživatelská priorita zdrojů z jiných statistik.

## Osmnáct vstupních příznaků

Použije se jen historie vybrané session od `t − 30 min` do času kotvy včetně, bez bodu z budoucnosti nebo s pozdějším deklarovaným časem dostupnosti. Jídlo, dávka, IOB, pohyb a spánek nejsou součástí tohoto vektoru.

| Pořadí | Příznak | Přesný význam |
|---|---|---|
| 1–7 | CGM lag 0, 5, 10, 15, 20, 25 a 30 minut | Nula je hodnota vybrané kotvy. Pro ostatní lagy se hledá nejbližší bod k `t − lag`, nejvýše ±2 min 30 s; při shodné vzdálenosti vyhraje pozdější měření a pak textové ID. Neinterpoluje se. |
| 8 | `ols_slope_30m` | Sklon nejmenších čtverců z časů v minutách, jednotka mmol/l/min. Alespoň 3 body, rozpětí alespoň 10 min, mezery nejvýše 10 min a kladný časový rozptyl. |
| 9–13 | Průměr, směrodatná odchylka, minimum, maximum, rozpětí | Ze všech bodů historie; směrodatná odchylka je populační, dělí se počtem bodů. Body mají stejnou váhu, nikoli délku reprezentovaného času. |
| 14 | `delta_5m` | Lag 0 minus lag 5, v mmol/l. |
| 15 | `delta_15m` | Lag 0 minus lag 15, v mmol/l. |
| 16 | `acceleration_proxy_5m` | `(lag0 − lag5) − (lag5 − lag10)`, v mmol/l; není přepočtena na druhou časovou derivaci. |
| 17 | `history_point_count` | Počet bodů, převedený na float. |
| 18 | `history_max_gap_minutes` | Největší mezera sousedních časů v minutách, při prázdném seznamu mezer 0. |

Sklon má vztah `b = Σ((x − průměr(x)) × (g − průměr(g))) / Σ((x − průměr(x))²)`. Chybějící lag nebo sklon vyústí v nedostupnost, nikoli ve vymyšlenou hodnotu. Stáří kotvy může znamenat, že lag 0 není měření přesně v `t`. Počet bodů a mezery závisí na kadenci senzoru; sedm pětiminutových a 31 minutových bodů není pro tento vektor stejná reprezentace.

## Bod, kvantily a interval

Načítaný balík obsahuje bodový LightGBM a šest kvantilových modelů pro 0,05; 0,10; 0,25; 0,75; 0,90; 0,95. Výsledky kvantilů se numericky seřadí a přiřadí vzestupným kvantilům, aby se nekřížily. To nemění samostatný bodový odhad. LightGBM je metoda stromového učení; její původní publikace dokládá algoritmus, nikoli účinnost GlucoBite při rozhodování o léčbě. [Ke a kol., 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html).

Při existenci rekalibračního profilu má přednost profil; jinak se vyžaduje konformní posun `qhat_mmol` pro 80 %. Bez obou podkladů funkce vyvolá chybu. Jednodušší větev je `dolní = q0,10 − qhat`, `horní = q0,90 + qhat`. Hodnota posunu je součástí konkrétního artefaktu, nikoli univerzální konstanta.

Profil počítá intervaly 50, 80 a 90 %. Pásmo je podle metody buď globální, podle aktuální CGM (`<3,9`, `>10,0`, jinak střed), nebo `falling_low`, pokud **kotva <5,5 nebo sklon <−0,05**. Přesné rovnosti se do těchto ostrých větví nezařadí. U asymetrické metody se samostatně odečítá `lower_qhat` a přičítá `upper_qhat`; chybějící pásmový profil používá symetrický náhradní profil.

Metoda `normalized_local_difficulty` násobí symetrický posun škálou:

```text
šířka_raw = max(0,1; horní_raw − dolní_raw)
škála = max(0,25;
    šířka_raw + 0,75 × max(0; 5,5 − kotva)
              + 5,0 × max(0; −sklon))
```

Ostatní symetrické metody mají škálu 1. Tyto konstanty a kombinace jsou součástí vlastní modelové metodiky, ne obecné dávkovací pravidlo. Následně se překřížený interval stáhne na svůj střed a intervaly se rozšíří tak, aby 80% obsahoval 50% a 90% obsahoval 80%. Serving používá 80% interval pro zahrnutí bodu a kontrolu šířky. Zdroj U7-9 navíc předá dostupné 90% meze, pokud obsahují výsledný 80% interval; jinak je zahodí. [Přesné pořadí, null a uložení](../technika/model-a-interval-90.md).

## Kdy se číslo odmítne

Po načtení příznaků musí být bod i obě meze konečné. Pak se odmítne dolní mez větší než horní. Následně se interval minimálně rozšíří, aby obsahoval nezměněný bod: `dolní = min(dolní, bod)`, `horní = max(horní, bod)`. **Teprve potom** se kontroluje maximální šířka, výchozí **5,0 mmol/l**. Přesně 5,0 projde; větší šířka znamená `prediction_interval_too_wide` a všechna tři čísla zůstanou prázdná.

Služba neomezuje bod ani interval na fyziologický rozsah 0,5–40,0 používaný u vstupních měření. Konečný odhad mimo tento rozsah může projít, pokud splní ostatní podmínky. Kontrola maximální šířky v konstruktoru vyžaduje hodnotu `>0` jen porovnáním s nulou; nekonečno nebo NaN tím nejsou samostatně odmítnuty. Správná běhová konfigurace musí být doložena zvlášť.

Na hranici zápisu shadow se znovu ověřuje existence konečného bodu i intervalu, pořadí mezí a zahrnutí bodu. Neznámý stav se přeloží na nedostupnost a jeho čísla se odstraní. Timeout nebo výjimka modelu také vytvoří nedostupný výsledek, bez náhradní lineární predikce.

## Jak vzniká pozorovaný výsledek

Label je měření **stejné session jako uložená kotva** nejblíže `t + 30 min`, nejvýše ±2 min 30 s a striktně po `t`. Při stejné vzdálenosti se volí dřívější čas a potom textové ID. Nejde o interpolovanou skutečnou krevní glykémii: je to pozorované CGM.

Cesta od kotvy k labelu nesmí mít sousední mezeru větší než 10 minut; u rodiny Libre se pro label povoluje 16 minut. To je jiný limit než 10 minut pro výpočet vstupního sklonu. Chybějící kotva, nenalezený cíl, změněná identita nebo příliš velká mezera znamená chybějící label. Zdroj se při dodatečném doplnění znovu nevybírá z nově příchozích kandidátů.

**Důležitá mez kauzality:** běhový převod DB do kontraktu používá `available_at = timestamp`, tedy čas měření. Skutečný čas příjmu se později ukládá do `anchor_available_at` jako maximum času měření a `created_at`, ale nevrací se do vstupního výběru této predikce. Výsledek proto není důkaz, že všechna použitá data byla ve skutečném okamžiku rozhodnutí dostupná. Zpožděný příjem zkracuje skutečný předstih vůči cíli; rozlišení časů nelze odstranit přejmenováním sloupce.

## Syntetické příklady

| Situace | Nezávislé očekávání |
|---|---|
| Sedm bodů po 5 min, hodnoty 7 až 10 po 0,5 | Lagy `(10;9,5;9;8,5;8;7,5;7)`, sklon 0,1, průměr 8,5, populační SD 1, rozpětí 3, Δ5 0,5, Δ15 1,5, akcelerace 0, počet 7, max. mezera 5. |
| Dva současné kandidáty 6 a 7 | Rozdíl 1 projde; 6 a 7,01 znamená abstenci. |
| Bod 9 a interval 5–8 | Před kontrolou šířky se interval změní na 5–9, bod zůstane 9. |
| Bod 11 a interval 5–8, limit 5 | Rozšíření na 5–11 vytvoří šířku 6, výsledek se odmítne. |
| Chybí lag 30 min nebo je čerstvý zdroj v konfliktu | Stav nedostupnosti; žádný náhradní odhad. |
| Label je přesně 32 min 30 s po rozhodnutí | Časová tolerance jej ještě připouští, ale stále musí projít session a mezery. |

Kontrola těchto větví používá syntetické řady a náhradní prediktor se známým výstupem. Nejde o přetrénování modelu ani test jeho váhových artefaktů na pacientech. Přesná evidence vykonaných kontrol se vede odděleně od popisu matematického očekávání.

## Co podklady nedokládají

AZT1D popisuje 25 osob s T1D na systémech automatického podávání inzulinu, s CGM a záznamy pumpy po dobu 6–8 týdnů. To vymezuje populaci tohoto zdroje; není to automatické ověření predikce pro uživatele per nebo pro všechny senzory. [Primární popis datasetu AZT1D](https://arxiv.org/abs/2506.14789).

Výzkumný protokol, historické souhrny metrik, skutečný běhový artefakt a klinický přínos jsou čtyři různé důkazy. Aktuální sběr nanečisto nemění dávku a nepotvrzuje, že model bezpečně předpovídá hypoglykémii. Zvláštní revizi potřebují různé kadence, data při nízké glykémii, zpoždění příjmu, závislé časové vzorky a přenos mezi typy terapie. Podrobné vyhodnocení výzkumných bran a reprodukce jejich výsledků se evidují samostatně; tato karta je nenahrazuje.

[Reference 107 symbolů kontraktu, výpočtu a sběru](../reference/backend/model-a.md) uvádí konkrétní signatury, účinky a volající.

Navazuje [přesný výklad M4 metrik](../medicina/model-a-hodnoceni.md) a [tvorba artefaktů](../vyvoj/model-a-artefakty.md).

Další souvislosti: [výzkumné vzorky a baseline](model-a-vyzkum.md), [fit kalibrace](model-a-kalibrace.md) a [datové adaptéry](../vyvoj/model-a-data.md).
