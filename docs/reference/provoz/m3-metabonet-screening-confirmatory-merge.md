# M3/MetaboNet: skript sloučení screeningového a potvrzovacího výstupu

`backend/scripts/m3_metabonet_merge.py` skládá již připravené screeningové a potvrzovací reporty, obnovuje jejich softwarové brány, přes importované čtečky získává podklady pro audit duplicit a připravuje výsledné artefakty. Tato reference není výsledek hodnocení modelu, nový průchod daty, léčebný oracle ani oprávnění další fáze.

**Oblast odpovědnosti:** backend a výzkumná evidence M3; osobní garant zde není určen. **Dokumentovaný stav:** úplná prostá četba dne 6. 11. 2026, 360 řádků, SHA-256 `3c82c211a7f5e010548b50778e461d314a3bccf1a4243a74dac32f2643beda85`. **Stav ověření:** source-only, ruční větve `NOT_EXECUTED`. Žádný vstupní report, manifest, Parquet, CSV, skutečná kohorta nebo modelová implementace se neotevíraly. Číselné výchozí prahy, privátní cesty, komentáře a docstringy zůstaly neprůhledné.

<a id="local-pymodule-backend-scripts-m3-metabonet-merge-py"></a>

## Modul a návaznosti

**Identita:** `LOCAL:PYMODULE:backend/scripts/m3_metabonet_merge.py`, původ `moduly-python.json#/379`, rozsah 1–360. LOCAL je existující discovery klíč, nikoli nová kanonická identita.

Modul má čtyři vlastní synchronní funkce. Importuje pomocné renderery a audit z `scripts.m3_metabonet_external`, souborové helpery z `services.artifact_io` a datové čtečky s fingerprinty z `services.metabonet_external`. Jejich implementace nebyly součástí této četby; názvy helperů nepředstavují nové schválení ML, souborové atomické garance nebo správnosti identity osob.

Existující [reference sloučení externích potvrzení](../backend/m3-slouceni-externich-potvrzeni.md) popisuje jiný skript `m3_hypo_generalization_merge.py`. Je kontextem výzkumné evidence, nikoli dokladem celého současného souboru nebo náhradou jeho vlastního kontraktu.

Pod `__name__ == "__main__"` na řádcích 359–360 volá `main` a předává jeho návrat do `SystemExit`. Top-level importy předcházejí i parserové nápovědě; jejich vedlejší účinky se zde nevyhodnocovaly. Vlastní kód nemá DB/HTTP nebo trénovací příkaz, ale `compose` není čisté skládání čtyř JSON objektů: deklaruje také čtení externích dat přes závislosti.

<a id="symbol-ab707c5f8aed57e5"></a>

## `_sha`

**Umístění / identita:** řádky 43–44, `SYMBOL-ab707c5f8aed57e5`. Rozhraní: `_sha(payload: bytes) -> str`.

Vrátí prefix `sha256:` a hexadecimální SHA-256 předaných bajtů. Nečte soubor, nepřekóduje text ani nepřidá konec řádku. Chyby nepodporovaného vstupu propagují. Volají ji `compose` pro čtyři původní payloady a `main` pro serializované artefakty.

Nejde o podpis, autentizaci původu ani ověření věcného obsahu. Formát importovaného `sha256_hex` je samostatná závislost; tato četba jej nepřepisuje. Aplikační helper ani syntetický hashový příklad zde nebyly spuštěny.

<a id="symbol-b9019416c15368c1"></a>

## `_refresh_dataset_gate`

**Umístění / identita:** řádky 47–81, `SYMBOL-b9019416c15368c1`. Rozhraní: `_refresh_dataset_gate(result: dict) -> None`.

Přepočítává dvě pole předaného slovníku na místě. Nejprve získá `contributing_subject_count`. Stav podpory považuje za ověřený pouze při rovnosti `subject_support_gate.support_version` s importovanou `SUBJECT_SUPPORT_VERSION`, celočíselném počtu mimo `bool` a podmínce `0 <= count <= selected_subject_count`. Potom porovná tento počet se symbolickým prahem `MINIMUM_CONFIRMATORY_SUBJECTS`; jeho číselnou hodnotu tato reference neuvádí ani neschvaluje.

Pole `subject_support_gate` nahradí novým objektem s verzí podpory nebo štítkem `legacy-unverified`, minimem, oběma počty a výsledkem `passed`. Původní další položky tohoto objektu tím nezachovává. `external_dataset_passed` nastaví jako `bool` souběhu:

- úspěšné brány podpory;
- pravdivého `point_gate.passed`;
- pravdivých položek `primary_80pct_passed`, `secondary_50pct_reasonable` a `secondary_90pct_reasonable` v `calibration_gate`;
- nulových `non_crossing_violations` a `interval_nesting_violations`.

Tyto názvy jsou softwarová pole vstupního reportu, ne nové klinické standardy. Funkce nepočítá predikce, kalibraci ani intervaly znovu. U ostatních flagů používá pravdivost, ne samostatnou kontrolu typu `bool`. Nekontroluje kompletní schéma všech vstupů; chybějící klíče, neobjektové hodnoty nebo nevhodné typy mohou vyvolat neodchycenou chybu. Nemá vlastní I/O; volá ji `compose` pro všechny výsledky studií.

<a id="symbol-16c1010d4cba546e"></a>

## `compose`

**Umístění / identita:** řádky 84–255, `SYMBOL-16c1010d4cba546e`. Rozhraní: `compose(*, external_data_root: Path, screening_json: Path, screening_manifest: Path, confirmatory_json: Path, confirmatory_manifest: Path) -> tuple[dict, dict, bytes, bytes, bytes, bytes]`.

Všechny vstupy jsou pojmenované a bez defaultů této funkce. Návrat obsahuje report, manifest a čtyři původní bajtové payloady v pořadí screening JSON, screening manifest, potvrzovací JSON, potvrzovací manifest. Tyto bajty nejsou znovu vytvořeným JSON; `main` je později ukládá pro provenienci.

### Vstupní kontroly

Načte všechny čtyři soubory přes `read_bytes` a dekóduje JSON. Vlastní `AssertionError` vyvolá, pokud:

1. klíče `confirmatory.study_results` nejsou přesně `DCLP3` a `ShanghaiT1DM-direct`;
2. neshodují se `source_inventory.file_sha256` obou reportů;
3. se neshodují celé objekty `frozen_recalibration_profile`;
4. se neshodují celé objekty `frozen_azt1d_bundle`.

Jde o konkrétní porovnání polí, nikoli obecnou validaci reportů nebo nezávislé ověření jejich autorství. Zvláštní porovnání obsahu obou vstupních manifestů se zvolenými subjekty reportů zde není. Souborové, JSON a další typové chyby nejsou vlastními handlery zachyceny.

### Report a brány

Hluboce kopíruje screeningový report, nastaví deklarovanou verzi reportu a nahradí **pouze `DCLP3`** výsledkem z potvrzovacího reportu. Výsledek `ShanghaiT1DM-direct` z potvrzovacího reportu touto cestou nekopíruje; ostatní výsledky zůstávají ze screeningu.

Každému výsledku zavolá `_refresh_dataset_gate`. Seznam prošlých je pak seřazený seznam všech položek `study_results` s pravdivým `external_dataset_passed`; samotný výběr seznamu není filtrován jen na jméno potvrzovací studie. Do `m3_gate` vloží aktualizované údaje včetně minima, seznamu, `real_external_passed=bool(passing)` a verdiktu `GO` nebo `NO_GO`. `m4_m5_authorized` výslovně nastaví na `False`. To jsou hodnoty výsledného výzkumného reportu, nikoli nové oprávnění provozu nebo léčby.

Přepíše také dispoziční texty pro `DCLP5`, `Flair`, `IOBP2`, `Loop` a `DCLP3`. Jejich chráněná próza není zde použita jako algoritmický důkaz. Nový `evaluation_design` obsahuje verzi sloučení, potvrzovací studii, vybraný počet, seznam čtyř screeningových studií, zdrojově konfigurované počty a otisky všech čtyř původních payloadů. Samotné zapsání těchto metadat nedokládá nové načtení skutečné kohorty v této práci.

### Externí podklady a audit duplicit

Pod `external_data_root` sestaví zdrojově určenou cestu k Parquet a volá `inventory_metabonet`. Jeho `file_sha256` se musí rovnat `report.source_inventory.file_sha256`, jinak vyvolá `AssertionError`. Poté pro každou seřazenou studii kromě `ShanghaiT1DM-direct` volá `load_metabonet_study` s příslušnými `selected_subject_ids` a inventurním SHA, rozšíří seznam přes `subject_day_fingerprints`, uvolní lokální dataset a volá `gc.collect()`.

Shanghai načte zvlášť z další zdrojové cesty a zpracuje fingerprinty stejným předaným parametrem `minimum_points`; jeho hodnotu ani skutečné záznamy tato reference neuvádí. Seznam fingerprintů hromadí v paměti. Čtyři původní payloady a hluboké kopie rovněž zůstávají přítomné; jednotlivé `del` a `gc.collect()` nejsou důkazem konkrétního maxima RAM.

Výsledek `_cross_study_duplicates(fingerprints)` uloží do `cross_study_identity_audit`. **Tato operace přichází až po přepočtu datasetových bran a `m3_gate`; vlastní kód potom jejich přepočet znovu nevolá.** Brány tedy nelze v dokumentaci vydávat za nově přehodnocené po tomto auditu. Věcný význam importovaného auditu a případný vztah k identitě osob nejsou novou součástí této kontroly.

### Manifest a dva druhy otisku

Manifest hluboce kopíruje ze screeningového vstupu. Nastaví deklarovanou verzi, nahradí jen `external_selections.DCLP3` z potvrzovacího manifestu, přidá komponentní otisky a invarianty pro minimum, potvrzovací studii a `exploratory_screen_used_for_m3_pass=False`. Tento textový invariant sám nepřidává jiný filtr do výběru `passing` výše.

Odstraní staré `manifest_content_sha256`, poté vlastní obsahový otisk počítá přes `json.dumps(sort_keys=True, separators=(",", ":"))`, výchozí `ensure_ascii`, UTF-8 a bez dodatečného LF. Prefixovaný výsledek vloží do manifestu a do `report.external_manifest_sha256`. Odstraní starý `report.manifest_artifact_sha256` a vrátí šestici. Vlastní kód `compose` nezapisuje výstupní artefakty, ale jeho čtečky mohou při případném běhu provádět rozsáhlé I/O.

Souborový otisk finální serializace manifestu vzniká až v `main` přes importované `canonical_json`. Nelze jej zaměnit s obsahovým otiskem, který byl spočten bez vlastního hashového pole. Implementace kanonizace nebyla touto četbou znovu ověřena.

<a id="symbol-1841d3e0801d5bcd"></a>

## `main`

**Umístění / identita:** řádky 258–356, `SYMBOL-1841d3e0801d5bcd`. Rozhraní: `main() -> int`, procesní argumenty přes `argparse`.

Povinné vstupy typu `Path` jsou `--external-data-root`, `--screening-json`, `--screening-manifest`, `--confirmatory-json` a `--confirmatory-manifest`. Výstupní volby `--report-json`, `--report-md`, `--manifest`, `--calibration-svg` a `--preserved-input-root` také používají `Path`; jejich zdrojové defaulty odvozené od `REPO_ROOT` zůstávají neprůhledné.

Po parseru volá `compose`. Pak nejprve provede čtyři samostatná volání `verified_atomic_write` pro původní vstupní bajty v adresáři zachovaných vstupů. Teprve po nich připravuje finální payloady:

1. `canonical_json(manifest)`;
2. odkaz `report.manifest_artifact_sha256` přes `_sha` těchto bajtů;
3. `canonical_json(report)` a oba souborové otisky;
4. Markdown přes `_markdown(report, json_sha, manifest_sha)` a UTF-8;
5. SVG přes `_svg(report)`.

Následují čtyři další oddělené zápisy v pořadí manifest, JSON report, Markdown a SVG. Na závěr tiskne JSON souhrn s verdiktem, seznamem studií a importovanými `sha256_hex` otisky; používá `sort_keys=True` a vrací `0`. I obsahový verdikt `NO_GO` tedy při dokončení toku neznamená jiný procesní návratový kód.

Název `verified_atomic_write` není důkazem transakce celého balíku osmi volání. Vlastní kód nemá rollback, úklid prefixu nebo celobalíkový commit. Selhání renderování může nastat už po zachování vstupů; selhání pozdějšího zápisu může zanechat předchozí artefakty. Vlastní skript nekontroluje vzájemnou odlišnost výstupních cest; konkrétní účinek při kolizi závisí i na nepřečteném writeru. Parserové, souborové, hashové, datové a další chyby propagují bez vlastního handleru.

## Ruční očekávání — NOT_EXECUTED

Boolean není přípustný celočíselný počet podpory. Neshoda jednoho ze čtyř explicitních vstupních vztahů zastaví skládání, chybějící jiný klíč může selhat samostatně. Kopie potvrzovacího výsledku se týká jen DCLP3. Nový audit duplicit nepředchází již obnoveným branám. Pozdější výstupní chyba může ponechat prefix zachovaných vstupů a artefaktů. Žádný případ nebyl proveden ani přepočítán jako výzkumný, léčebný nebo bezpečnostní oracle.

Fyzický hash současného souboru odpovídá historickému descriptoru. To samo neobnovuje per-ID rawcapture, staré signatury, AST, source_doc nebo runtime výsledky. Tento návrh zachovává existující identity a nezakládá nový alias, SEM záznam ani automatický C1 zápočet.
