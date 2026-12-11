# Model A: noční diagnostika robustnosti

[Vývoj](README.md) · [Všechny funkce modulu](../reference/backend/model-a-nocni.md) · [Výzkumné vzorky](../medicina/model-a-vyzkum.md) · [Kalibrace intervalů](../medicina/model-a-kalibrace.md)

Tento samostatný výzkumný skript hodnotí zmrazenou predikci CGM na PSO3 a PSO4. Porovnává chybu bodové predikce s jednoduchým předpokladem, že se poslední známá glukóza za následujících 30 minut nezmění. Dále měří, kolik skutečně pozorovaných hodnot leží uvnitř 80% predikčního intervalu. Výsledek má roli `diagnostic_only_no_phase_gate_change`: nepovoluje serving, nemění M3 ani stav shadow modelu a není novou klinickou validací.

Platnost je vymezena [snímkem dokumentace](../zmeny/vydani.md). Implementací je celý `backend/scripts/nightly_model_a_robustness.py`, specifikací `docs/NIGHTLY-MODEL-A-ROBUSTNESS-SPEC.json`. Specifikace i výstup používají pevné datum experimentu; toto datum není automaticky okamžikem nového spuštění. Přesné otisky a časovou osu udržuje pracovní evidence.

## Vstupy a pořadí kontrol

Příkaz přijímá cesty `--spec`, `--registry`, `--report-json` a `--report-md`. Nejdříve porovná SHA specifikace s konstantou, potom SHA obou celých ZIP archivů. Neshodu odmítne ještě před hodnocením. Specifikaci po ověření otisku neparsuje: parametry diagnostiky jsou v kódu.

Výchozí adresář modelu je balík `model-a-azt1d-v13-shadow`. Načítání používá `LightGbmPredictorBundle.from_directory(..., require_serving_approved=False)`, protože jde o výzkum neschváleného modelu. Společný loader kontroluje soubory uvedené v `artifact_sha256` manifestu a přítomnost šesti kvantilových modelů. Samotný diagnostický skript však neporovnává ID vráceného balíku s ID ve zmrazené specifikaci. Do reportu přebírá skutečné `predictor.model_id`. Vlastní cesta k registru proto není důkazem, že byly použity přesně zamýšlené váhy; tuto shodu musí doložit evidence běhu. Podrobnosti loaderu obsahuje [runtime Modelu A](../technika/model-a.md).

Skript vyžaduje bodový model a profil rekalibrace pro následný výpočet pevných mezí. Volá přímo prediktory jednotlivých modelů, nikoli obalovou metodu `predict` balíku. Nepoužívá její kompatibilní fallback pro balíky, které mají jen starší conformal offsets bez profilu. Syntetický vstup s `recalibration_profile=None` skončil chybou typu `TypeError`.

## Jak vznikají vzorky

Čte se `DataTables/cgm.txt` z PSO3 a `DataTables/PSO4CGM.txt` z PSO4. Obě tabulky používají Latin-1, oddělovač `|` a sloupce `DeidentID`, `DataDtTm`, `CGM`. Osoba musí mít neprázdné oříznuté ID; CGM musí být konečné číslo v uzavřeném rozsahu 9 až 720 mg/dl. Převod na mmol/l je dělení 18. Chybějící klíč, neparsovatelné číslo nebo čas se přeskočí bez samostatného počítadla důvodu.

Čas se parsuje `datetime.fromisoformat` a následně se mu **přepíše označení pásma na UTC**. Neprovádí se převod již uvedeného offsetu. Například syntetický čas `12:00+02:00` se stal `12:00Z`, nikoli `10:00Z`. U skutečných archivů se v této dokumentační práci neověřovalo, zda takové offsety obsahují. Naivní časy jsou rovněž interpretovány jako UTC.

Osoby se řadí podle délky ID a pak textově, jejich CGM podle času. Každý záznam dostane identitu studie/osoby/indexu, zdroj studie, vlastní označení senzoru a `available_at=timestamp`. Poté skutečný společný `build_samples` použije CGM kontrakt a 30minutový horizont. Pro vzorky se sestaví [18 CGM příznaků](../medicina/model-a.md); vzorek s nepoužitelným vektorem se vyřadí. Neprovádí se zde interpolace ani nové učení.

Počty mají odlišné významy: `raw_cgm_count` je počet **přijatých** CGM hodnot, ne počet všech řádků archivu. `valid_label_sample_count` počítá vzorky společného builderu a `feature_eligible_sample_count` až vzorky s použitelnými příznaky. Celkový `subject_count` zahrne i osobu bez takového vzorku; tabulka `subject_summaries` ji neobsahuje.

## Bod, kvantily a dvě podoby intervalu

Bodový model zpracuje matici příznaků osoby. Totéž provedou kvantilové modely. Pro každý vzorek se jejich hodnoty seřadí vzestupně a přiřadí se vzestupně seřazeným hladinám; tím se před použitím profilu odstraní křížení kvantilů. Společný helper `fixed_bounds_from_recalibration_profile` dostane kvantily, kotvu z prvního příznaku a sklon z osmého příznaku. Diagnostika vybere jeho 80% meze.

Report rozlišuje:

| Podoba | Dolní a horní mez | Význam |
|---|---|---|
| Raw M3 | `L`, `H` z pevného profilu | Původní interval po aplikaci zmrazené kalibrace. |
| Serving coherent | `min(L, bod)`, `max(H, bod)` | Interval zahrnující nezměněnou bodovou predikci. Nejde o nový kalibrační fit. |

Například při bodu 5, skutečné budoucí hodnotě 5 a raw mezích 3–4 mmol/l raw interval hodnotu nepokrývá. Rozšířený interval 3–5 ji pokrývá. Bodová chyba se tím nemění. Vyšší pokrytí rozšířené varianty proto nelze zaměnit za lepší původní interval. Helper `_add` sám pořadí vstupních mezí nekontroluje; obrácené meze mohou dát zápornou raw šířku. Běžná cesta spoléhá na předchozí tvorbu mezí.

## Panely a metriky

| Panel | Podmínka zařazení |
|---|---|
| `overall` | Každý vzorek s použitelnými příznaky. |
| `rapid` | Existující sklon a jeho absolutní hodnota nejméně 0,10 mmol/l/min. Rovnost patří dovnitř. |
| `hypo` | Skutečná budoucí CGM přísně pod 3,9 mmol/l. Jde o cílovou hodnotu, nikoli aktuální CGM nebo definici L2 pod 3,0. |

Rapid a hypo se mohou překrývat. U každého panelu se sčítají absolutní chyby modelu a persistence, počty pokrytých hodnot a šířky obou intervalů. Pro počet `n>0` platí:

`MAE_model = suma abs(skutečnost − bod) / n`

`MAE_persistence = suma abs(skutečnost − kotva) / n`

`zlepšení_% = 100 × (MAE_persistence − MAE_model) / MAE_persistence`

Zlepšení může být záporné. Při nulové chybě persistence je `None`, protože relativní zlepšení nemá nenulový základ. Pokrytí je procento skutečných hodnot uvnitř mezí včetně obou krajů; průměrná šířka je průměr `horní − dolní` v mmol/l. Výsledky se zaokrouhlují na šest míst. Prázdný panel vrátí pouze `count: 0`, ne nulové chyby nebo nulové pokrytí.

Specifikace uvádí referenční pásmo pokrytí 75–85 %. Skript však nevytváří samostatnou PASS/FAIL podmínku tohoto pásma ani jím nemění žádnou fázi modelu.

## Nejistota výsledku při rychlých změnách

Jen pro rapid vzorky se vytvářejí bloky `studie:osoba:datum_rozhodnutí`. Každý blok obsahuje součet chyby modelu, součet chyby persistence a počet oken. Jsou-li bloky alespoň dva, provede se 2 000 výběrů bloků s opakováním se seedem 20260721. Z jejich součtů se pro každé opakování znovu vypočte procentní zlepšení. Interval nejistoty tvoří kvantily 2,5 % a 97,5 %.

Jde o bootstrap **osoba–den**, nikoli výběr celých osob: dva dny stejné osoby tvoří dva bloky. Zlepšení se počítá ze spojených chyb, ne jako průměr procent jednotlivých bloků. Opakování s nulovou chybou persistence nebo nulovým počtem oken se vynechá; `replicates` uvádí počet použitých opakování. Při méně než dvou blocích je `evaluable=false`. Pokud jsou bloky alespoň dva, ale žádné opakování nemá nenulovou chybu persistence, současný helper nemá ochranu prázdné množiny pro kvantily a skončí chybou. Tato hranice byla prokázána na syntetických datech.

## Výstup, opakovatelnost a ověření dokumentace

JSON obsahuje verzi reportu, pevné datum, roli, SHA specifikace, ID skutečně načteného modelu, oba výsledky a deklarované guardrails: nula tréninků, rekalibrací a sealed-holdout čtení, `serving_approved=false`. Tyto položky vysvětlují roli této implementace; nejsou obecným auditem jiných procesů na počítači.

Markdown ukazuje bodové chyby a **serving-coherent** pokrytí celku, rapid a hypo. Raw metriky i podrobnější počty zůstávají v JSON. U nulové chyby persistence může renderer zobrazit doslovné `None %`; prázdné panely zobrazují pomlčku. JSON a Markdown se zapisují jednotlivě ověřeným atomickým helperem. Tento skript nemá jednorázový ledger, společnou transakci obou souborů, artefaktový manifest ani režim bajtového porovnání reprodukce. Existující cesty lze znovu zapsat.

Dokumentační ověření provedlo 37 kontrol původních helperů a orchestrace. Dva vymyšlené průběhy CGM prošly skutečným kontraktem, tvorbou vzorků, příznaky a pevným profilem: 98 přijatých hodnot poskytlo 74 použitelných oken. Modelové prediktory byly výslovně nahrazeny jednoduchými deterministickými funkcemi; netestovala se přesnost skutečných vah. Pro plný syntetický `main` byl nahrazen loader registru a tři SHA odpovědi. Všechny nové soubory vznikly ve složce dokumentace. Skutečné kohorty, registry vah a produkce se neotevíraly; tento test nedokládá klinickou vhodnost ani nový výsledek PSO studií.
