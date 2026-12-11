# Model A: co měří průběžné vyhodnocení M4

[Model A — výpočet](model-a.md) · [Dohledové metriky](../dohled/metriky-modelu.md) · [Technický běh](../technika/model-a.md)

ID: `CALC-MODEL-A-M4`. Vlastník: výzkum modelů. Platnost: [snímek V1](../zmeny/vydani.md), implementace `model-a-m4-progress-v2` v `backend/services/model_a_m4_evaluation.py`. Tato karta popisuje přesně současný hodnoticí program. Výzkumný požadavek nebo schválené budoucí zpřísnění není totéž co jeho vykonávaná podmínka.

## Účel a výsledek

Program čte kopii CSV exportu shadow záznamů, sestaví párové porovnání modelu s persistencí a popíše dostupnost, intervaly a podporu dat. **Vždy vrací `m4_verdict=NOT_EVALUATED` a `serving_approved=False`.** Ani stav `READY_FOR_FROZEN_M4_EVALUATION` není úspěšná M4 nebo oprávnění ukázat predikci uživateli.

Persistence znamená prostý odhad „budoucí hodnota bude stejná jako hodnota při rozhodnutí“. Pro férové porovnání musí oba odhady mít tentýž pozorovaný cíl. Modelová chyba na všech jeho řádcích a chyba persistence na jiné množině nejsou párové srovnání.

## Poslední doložený stav k 15. říjnu 2026

Převzatý agregovaný report už má pro celý použitý Dexcom řez splněná počtová minima, ale schéma bez 90% intervalu není úplné a závěr zůstává **nepostupovat ze stínu**. Formální pole je stále NOT_EVALUATED, nikoli PASS nebo FAIL. Užší soubor pouze s kotvou ještě počtová minima nesplňuje. Nová zpráva je převzatý projektový podklad, ne vlastní dokumentační kontrola. Skutečné CSV nebylo v dokumentačním běhu čteno ani znovu vyhodnoceno.

## Vstupní export a jeho omezení

Povinné sloupce jsou `user_id`, `decision_at`, `target_at`, `predicted_value`, `interval_low`, `interval_high`, `status`, `reason`, `latency_ms`, `actual_cgm`. Volitelně se čtou identita modelu/kontraktu, `sensor_source`, `decision_cgm`, 90% interval a `actual_filled_at`. Bez `decision_cgm` nevznikne pár pro bodové porovnání, i když jsou predikce i skutečnost známé.

CSV loader přijímá UTF-8 s BOM i bez něj, standardní čárkový oddělovač a desetinnou čárku uvnitř správně citovaného pole. Čas musí mít pásmo; `Z`, `+02` a `+0200` se normalizují, zlomky sekund se upraví na mikrosekundy. Prázdné nepovinné číslo a nekonečné číslo se mění na `None`; nečíselný neprázdný text vyvolá chybu. Nevytváří se náhradní nula.

Loader seskupuje duplicity podle **uživatele a času rozhodnutí**, bez zdroje. Po převodu zcela shodné řádky sloučí; jinak vyvolá `conflicting duplicate shadow row`. To je užší klíč než současná databáze `(user, decision_at, sensor_source)`: export dvou zdrojů ve stejném čase může být z hlediska DB platný a přesto jej loader odmítne. Pro zpracování je nutné vymezit soubor dat; tiché smazání jednoho zdroje není součástí této implementace.

Program používá `decision_cgm` dodané exportérem. Neověřuje zde, zda odpovídá skutečné uložené kotvě modelu, době dostupnosti nebo nezměněnému zdrojovému měření. Deklarovaný exportní postup jej připojuje podle spouštěcího zdroje, který se může lišit od `anchor_source`. Označení metriky jako kauzální proto vyžaduje také ověření původu tohoto pole.

## Párová množina a rychlá změna

Pár vznikne jen pro stav `ok` nebo `available` po oříznutí a převodu na malá písmena, s neprázdnou predikcí, skutečností a `decision_cgm`. Persistence je přesně `decision_cgm`. Model se pro vyhodnocení znovu nespouští.

Pro každého uživatele a `sensor_source` se sestaví časová řada `decision_cgm`. Hodnoty více řádků téhož času se použijí jen při shodě do `1e−9`. Sklon při rozhodnutí vychází z posledních 30 minut, alespoň tří bodů a rozpětí alespoň **15 minut**. Neobsahuje samostatný limit mezery mezi sousedy. To se liší od vstupního sklonu modelu, který vyžaduje rozpětí 10 minut a mezery nejvýše 10 minut.

Rapid znamená absolutní sklon **alespoň 0,10 mmol/l/min**. `hypo_observed` znamená pozorovaný cíl **pod 3,9 mmol/l**; rovnost 3,9 do této skupiny nepatří. Jde o řez podle budoucího pozorování, nikoli podle tehdejší CGM nebo predikované hodnoty.

## Chyba modelu a interval spolehlivosti srovnání

```text
MAE_model = průměr(abs(predikce_modelu − pozorované_CGM))
MAE_persistence = průměr(abs(CGM_při_rozhodnutí − pozorované_CGM))
zlepšení_% = 100 × (MAE_persistence − MAE_model) / MAE_persistence
```

MAE má jednotku mmol/l. Kladné zlepšení znamená menší průměrnou chybu modelu na stejných párech, záporné větší. Při nulové MAE persistence je procentní zlepšení `None`, ne nekonečné zlepšení nebo nula. Výstupní bodové hodnoty se zaokrouhlují na čtyři desetinná místa; výpočty předtím používají nezaokrouhlené chyby.

Bootstrap losuje s vracením celé bloky **uživatel + zdroj senzoru + UTC datum rozhodnutí**. Počet losovaných bloků v replikaci je původní počet bloků; všechny jejich páry si zachovají svou četnost. Replikace s nulovou celkovou chybou persistence se vynechá. Alespoň dva bloky a kladný počet opakování jsou nutné k neprázdnému intervalu. Seed je odvozen z verze programu a vstupního SHA/označení řezu.

Meze tvoří lineárně interpolované percentily 2,5 a 97,5 % platných replikací. Výchozí příkazový nástroj žádá 5 000 replikací. Tyto dvě meze jsou intervalem nejistoty **srovnání MAE**, nikoli intervalem budoucí CGM kolem jednotlivé predikce. Stejný pacient měřený dvěma senzory má v současném programu dva bloky; název „session-day“ nezaručuje jejich biologickou nezávislost.

Text pole `frozen_rapid_gate` uvádí dolní mez tohoto intervalu alespoň +10 %. Průběžný program však tuto větu nepřekládá do konečného M4 PASS/FAIL. Vypočtené metriky, stav podpory a rozhodnutí o bráně zůstávají odlišné.

## Pokrytí a vnitřní konzistence intervalu

Pokrytí je počet skutečností uvnitř uzavřeného intervalu dělený počtem párů s neprázdnými a správně uspořádanými mezemi. Přesná rovnost dolní nebo horní mezi se počítá jako zásah. Překřížený interval se samostatně sečte a vynechá ze jmenovatele. Bez platného intervalu je procento `None`.

| Veličina | Přesný význam |
|---|---|
| 80% coverage | Pozorované pokrytí; v programu přijaté pásmo včetně 75–85 %. |
| 90% coverage | Pozorované pokrytí; přijaté pásmo včetně 85–95 %. |
| Miscoverage | Doplněk pokrytí do 100 %, ze stejného jmenovatele. |
| Point inside interval | Bodová predikce leží mezi vlastními uloženými 80% mezemi; není to totéž jako zahrnutí skutečnosti. |
| Width | Horní minus dolní mez v mmol/l; průměr, minimum a maximum uspořádaných intervalů. |
| Lower/upper offset | Bod minus dolní, resp. horní minus bod; může být záporný při bodu mimo interval. |
| Center offset | Bod minus střed intervalu, se znaménkem. |

Pokrytí se vrací pro všechny páry, rapid a `hypo_observed`, vždy samostatně pro 80/90 %. Pásma jsou vlastní přijímací kritéria protokolu; nejsou klinickým cílem konkrétního člověka. Současný zdroj U7-9 a schéma 0103 umožňují uložit také 90% meze, pokud je model skutečně dodá a projdou kontrolou vnoření. Staré řádky zůstávají bez nich; zdroj není důkaz provedení migrace na serveru. [Přenos a validace](../technika/model-a-interval-90.md). Přítomnost 90% sloupců v externím CSV sama neprokazuje jejich správný původ; jejich absence nesmí být nahrazena kopírováním 80% intervalu.

## Jak se počítá podpora dat

Program vyžaduje současně alespoň **500** rozestoupených 60min oken, **20** rapid bloků a **20** skupin označených jako hypo epizody:

- Okna se počítají samostatně pro uživatele a zdroj. Vezme se první párové rozhodnutí a další nejdříve 60 minut po posledním **vybraném**. Dva zdroje stejného člověka mohou počítat tutéž hodinu dvakrát.
- Rapid bloky jsou počet různých výše popsaných klíčů uživatel/zdroj/UTC den s alespoň jedním rapid párem.
- „Hypo epizody“ jsou skupiny časů cílů pod 3,9. Nová se přičte při mezeře alespoň 60 minut od **předchozího nízkého bodu**, i když předchozí bod sám novou skupinu nezaložil. Tento helper nekontroluje trvání pod prahem 15 minut, časové pokrytí ani klinickou závažnost. Jeho počet proto nelze vydávat za počet epizod z [ostatní epizodové statistiky](epizody.md).

Schéma navíc potřebuje neprázdné `decision_cgm`, alespoň jeden pár, nějaký 80% i 90% interval a konzistentní uloženou trojici bod/80%meze. Až splnění podpory i těchto podmínek dává stav připravenosti k dalšímu zmrazenému hodnocení. Ani tento stav sám nekontroluje všechny zdroje kauzality nebo klinické cíle.

## Provozní procenta mají jiné jmenovatele

`attempt_output_availability_pct` dělí dostupné predikce všemi exportovanými řádky. `eligible_availability_pct` dělí dostupné výsledky jen způsobilými pokusy podle společného filtru. `abstain_rate_pct` je zde doplněk celkové výstupní dostupnosti, takže zahrnuje i runtime chyby a zastavené pokusy, nikoli jen legitimní kontraktovou abstenci.

Filtr způsobilosti porovnává přesný celý `reason`. Uložený důvod `required_cgm_lags_unavailable|label:…` se proto nemusí vyřadit stejně jako původní důvod bez doplněného tagu. Také status `available` normalizuje property řádku, zatímco společný filtr způsobilosti neprovádí převod velikosti písmen. Úplný význam souhrnu závisí na podobě vstupního exportu; program tyto rozdíly automaticky neopravuje.

p95 latence používá jen konečné dostupné latence způsobilých řádků a pořadí `ceil(0,95×n)`. Vyhodnocené překročení 250 ms či pokles dostupnosti pod 95 % se vrací jako diagnostické pole; tento offline program nic nezastaví.

## Příklady a rozsah důkazu

Při predikcích 7 a 8, pozorováních 6 a 6 a persistenci 8 a 8 je MAE modelu 1,5, persistence 2 a zlepšení 25 %. Jeden blok nestačí na bootstrap interval, i kdyby měl tisíce sousedních měření. Při čtyřech platných intervalech a třech zásazích je coverage 75 % a miscoverage 25 %; další řádek bez intervalu jmenovatel nezvýší.

V dokumentační kontrole lze ověřit aritmetiku, načítání syntetického CSV, hrany a deterministicitu. Nelze tím potvrdit skutečnou podporu aktuálního modelu, populační přenositelnost ani odborné schválení. Starší souhrny modelových výsledků nejsou aktuálním M4 verdiktem. Nové formální hodnocení musí mít předem určený protokol a doložený vstupní snímek.

[Diagnostika příchodu kotvy O146](../provoz/zpozdeni-kotvy-modelu-a.md) odděluje zpoždění dostupnosti od inferenční latence. Agreguje řádky predikcí a sama nepřepočítává hodnocení na skutečný čas dostupnosti.

K15.10. je doložené [rozhodnutí O146](../provoz/zpozdeni-kotvy-modelu-a.md): ponechat čas měření a přiznat typické zpoždění příchodu 2,5min na dosavadních datech Dexcom Share. Tato časová proporce sama nevyjadřuje zkreslení MAE. Převzaté měření neposkytuje formální M4 verdikt.
