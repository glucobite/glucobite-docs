# Výzkumná data modelu A a rekonstrukce IOB

[Vývoj](README.md) · [Výzkumné výpočty](../medicina/model-a-vyzkum.md) · [Artefakty modelu A](model-a-artefakty.md)

Vlastník: výzkum a datové adaptéry. Platnost: [snímek V1](../zmeny/vydani.md). Tato kapitola vysvětluje `public_data.py`, `causal_iob.py` a jejich napojení na `public_backtest.py`. Adaptéry vracejí objekty v paměti, samy nestahují veřejné databáze ani nemění klinická data v serveru.

## Datové objekty a společné předpoklady

`PublicDataset` popisuje konkrétní zdroj/verzi, deklarovanou licenci, adresu, otisk archivu a seznam osob. `PublicSubject` má klíč `dataset_id:subject_id`, časové pásmo, CGM, události rychlého inzulinu, intervaly úplnosti inzulinového záznamu a metadata předpokladů. `InsulinEvent` obsahuje identitu, čas podání, čas dostupnosti, dodané U, druh podání a subtype, výchozí novorapid.

Událost představuje dodané množství. Rychlost U/h se musí před vložením převést na množství za interval. Chybějící záznam mimo potvrzené pokrytí nesmí znamenat nulovou dávku. `CoverageInterval` je uzavřený úsek; pro výpočet k času t musí celý interval `[t−300 min,t]` ležet uvnitř jednoho pokrytí.

Všechny tři adaptéry deklarují dostupnost CGM i inzulinu časem záznamu. Neobsahují měřenou síťovou ani importní prodlevu. Kauzalita následného výpočtu je tedy podmíněna touto konvencí. Pole názvu licence v objektu je metadata adaptéru; není právním přezkumem všech souborů ve zdroji.

## HUPA-UCM

Adapter hledá `*/free_style_sensor/*.csv` a přítomnost souborů `*/*insulin_pump/*.csv` používá k označení pumpových osob. Bez Libre souborů selže. Čte syrové Libre history/scan záznamy, nikoli předzpracovanou glukózovou řadu. Veřejný popis verze 1 uvádí 25 osob s T1D, Libre 2, Fitbit a nejméně 14 dní dat; dataset uvádí CC BY 4.0. [HUPA-UCM, DOI 10.17632/3hbcscwz44.1](https://data.mendeley.com/datasets/3hbcscwz44/1).

Soubor dekóduje jako UTF-8 s případným BOM, při chybě jako cp1252. Najde řádek obsahující `tipo de registro` a zvolí nejčastější oddělovač ze středníku, tabulátoru a čárky. Hlavičky zbaví diakritiky, nadbytečných mezer a velikosti písmen. Přijme pouze typ 0 (historie) nebo 1 (scan), jejich příslušný číselný sloupec a šest podporovaných formátů lokálního času. CGM dělí 18 z mg/dl na mmol/l.

Časy interpretuje v Europe/Madrid; nastavení pásma pomocí `replace(tzinfo=...)` výslovně neodmítá neexistující či dvojznačný čas přechodu letního času. Za senzorovou identitu dosazuje ID osoby, protože skutečný použitelný serial není dostupný. Session proto odvozuje společný kontrakt podle mezer, nikoli podle doložené fyzické výměny senzoru.

Ze souboru `{subject_id}.csv` předzpracované vrstvy čte pouze inzulin. `basal_rate` u pumpových osob interpretuje jako již dodané množství v pětiminutovém intervalu, bez dalšího násobení délkou. Kladné `bolus_volume_delivered` čte všem. U nepumpové osoby bazál vynechá a **nevytvoří úplné IOB pokrytí**. Toto jsou konkrétní interpretační předpoklady adaptéru; samotné jejich zapsání do metadat nedokládá správnost jiného formátu datasetu.

HUPA loader hash archivu uloží, ale rozbalené CSV s jeho členy sám neporovnává. Obsahový otisk zpracovaných hodnot je samostatný důkaz. Neúplná nebo pozměněná rozbalená složka tedy nesmí být prezentována jako byte-for-byte ověřená kopie pouze podle `source_sha256`.

## AZT1D

Loader hledá `CGM Records/Subject */Subject *.csv` a řadí podle číselné části názvu. Standardizuje identitu na `subject-01` apod. Bez souborů vyvolá chybu. Verze 1 veřejného zdroje uvádí 25 osob na automatickém podávání inzulinu, záznamy 6–8 týdnů a CC BY 4.0. Tato populace není sama o sobě validací uživatelů per. [AZT1D, DOI 10.17632/gk9m674wcx.1](https://data.mendeley.com/datasets/gk9m674wcx/1).

`EventDateTime` přijímá dva formáty s vteřinami a interpretuje America/Phoenix. CGM čte ze sloupce `CGM` nebo `Readings (CGM / BGM)`, opět dělí 18. Subtype rychlého inzulinu předpokládá novorapid. `TotalBolusInsulinDelivered>0` se stává bolusovou událostí.

Sloupec `Basal` považuje za rychlost U/h. Množství je **aktuální rychlost × délka předchozího pozorovaného intervalu v hodinách**, pouze je-li kladná a mezera >0 až 10 minut včetně. Událost přičte na konci intervalu; například 2 U/h po 5 minut znamenají 1/6 U. Chybějící bazální pole resetuje předchozí čas, takže po díře nevznikne automatické doplnění dávky. První bod řady také nevytváří bazální dávku.

CSV pořadí se zpracovává při rekonstrukci bazálu tak, jak je v souboru. Teprve výsledné události a CGM se setřídí. Závěrečné seřazení proto neodstraní chybu nesprávně uspořádaného vstupu. Intervaly pokrytí vznikají z časů neprázdných bazálních hodnot s povolenými mezerami nejvýše 10 minut; jde o předpoklad úplnosti z přítomnosti záznamů.

Po parsování loader porovná každé čtené CSV s jednoznačným členem archivu stejné relativní cesty nebo přípony. Prokázaný rozdíl bajtů znamená `ValueError`. Úplná shoda vrací `overeno`, shoda jen části `castecne_overeno`, nezip/chybějící či nejednoznačné členy mohou vést k `nelze_overit`. Neznámo zde běh samo nezastaví. Tato kontrola nevyžaduje, aby byly načteny všechny případné dodatečné soubory z archivu.

## Simglucose

Loader očekává vlastní předem vytvořený `manifest.json` a CSV přímo v adresáři. Ze sloupců `timestamp`, `cgm_mgdl` a `insulin_units` vytvoří CGM a již dodaná inzulinová množství. U neprázdného inzulinového pole zaznamená pokrytí, u kladného dávku. Čas zpracuje ISO parserem a převodem do UTC; naive vstup výslovně nezakáže, takže může záviset na pásmu procesu.

Každé nalezené CSV musí mít shodný hash v `subject_file_sha256`, jinak chyba. Opačným směrem neověřuje, zda každý název uvedený v manifestu má přítomný CSV soubor; prázdný adresář s vhodným manifestem může vrátit dataset bez osob. `dataset_content_sha256` pouze převezme z manifestu. Výstup je označen `simulation_not_clinical_data` a `clinical_evidence=False`.

## Dva různé otisky

| Otisk | Co zahrnuje a proč |
|---|---|
| `fingerprint` | Verzi adaptéru/datasetu, licenci, hash zdrojového archivu, identity osob, počty CGM/inzulinu a intervaly pokrytí. Je součástí seed výběru osob do holdoutu. |
| `content_fingerprint` | Každý zpracovaný CGM bod včetně hodnoty/časů/zdroje/flagů, každou inzulinovou událost, pokrytí a pásmo osoby. Umožňuje odhalit změnu hodnoty při stejných počtech. |

Obsahový otisk respektuje pořadí záznamů uvnitř osoby; pouze osoby řadí podle klíče. Změna pořadí proto může otisk změnit. Kanonické JSON řádky mají UTF-8 a LF, umožňují i reprezentaci NaN/inf pro diagnostiku. Přítomnost otisku neznamená, že tyto hodnoty jsou přijatelné pro klinický výpočet; společný CGM kontrakt je filtruje.

Původní fingerprint se nepřepíná automaticky na nový obsahový: změnil by pořadí osob a rozdělení holdoutu. Při čtení zprávy je třeba rozlišit **stálou identitu splitu** od **otisku skutečně parsovaného obsahu**. Oba ukládat pod správným názvem; jeden nenahrazuje druhý.

## Rekonstrukce IOB

`causal_iob` používá pevnou globální tabulku subtype parametrů z `iob_service`, bez osobního nastavení z aplikace. Pro novorapid je to DIA 300 minut a peak 75 minut; úplná tabulka a samotná exponenciální křivka jsou v [kartě IOB](../medicina/iob.md). Historický název příznaku `causal_biexponential_iob_units` zůstává kompatibilním identifikátorem, ne novým matematickým vzorcem.

Pro každý vzorek nejprve vyhledá jeden pokrývající interval celých předchozích 300 minut. Z událostí vybírá čas podání ostře po t−300 a nejvýše t; dostupnost musí být také nejvýše t. Věk zaokrouhluje na celé sekundy. Budoucí nebo ještě nedostupná událost přispívá nulou, věk nejméně DIA také nulou. Příspěvek je dodané U × zbývající frakce konkrétního subtype. Součet se zaokrouhluje na šest míst.

Výsledek **bez klíče vzorku** znamená nedoložené pokrytí. Výsledek **0 U s klíčem** znamená výpočet na pokrytém intervalu bez zbývajícího příspěvku. Tyto situace jsou pro IOB ablaci odlišné. Funkce předpokládá platné nezáporné události od adaptéru; jejich částku sama znovu nevaliduje.

Frakce mají paměťovou cache 4 096 dvojic subtype/věk_v_sekundách. Změna globálních parametrů za života procesu by cache automaticky nezrušila. Populační rekonstrukce odmítne kolizi sample IDs mezi osobami a vrátí vedle hodnot také počty pokrytí a rozdělení počtu aktivních událostí.

## Návaznosti a rozsah ověření

Adaptéry používají osobní/populační backtest, kalibrační skripty a další výzkumné kontrakty modelů B/C. `build_public_samples` volá pro každou osobu stejný CGM kontrakt a odmítne duplicitní person key nebo sample ID. Výsledky obsahují také počty abstencí a použitelných příznaků, které vysvětlují rozdíl mezi počtem vstupních bodů a počtem trénovacích vzorků.

Dokumentační zkoušky čtou pouze nově vytvořené malé syntetické CSV/ZIP. Ověřují převody, mezery, bazální interval, otisky, odmítnutí změny archivu a rozdíl chybějícího IOB od nuly. Žádná skutečná veřejná ani pacientská řada se při tomto ověření nenačítala a nevznikl nový výzkumný model.

[Úplná reference 40 symbolů adaptérů a IOB](../reference/backend/model-a-data.md) uvádí účinky a chybové větve jednotlivých metod.
