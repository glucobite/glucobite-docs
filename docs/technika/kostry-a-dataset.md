# Vývojářská bezpečnostní pojistka, retry a skriptový dataset

Jedenáct vlastních definic tvoří tři přirozené části. Negativní hledání je omezené na uvedené produkční zdroje; nevylučuje dynamické vyvolání. Žádný app import, dataset, skutečný exportní soubor, účet, klíč, DB či služba nebyly otevřeny ani spuštěny.

## Neutrální vývojářská pojistka

`SAFETY_NEVER_GATED` vyjmenovává osm bezpečnostních a klinických klíčů. `je_bezpecnostni` převede vstup přes atribut `value`, jinak přes `str`, a ověří členství. `over_ze_neni_bezpecnostni` stejný klíč odmítne pomocí `assert`, nebo jej vrátí.

V aktuálním produkčním zdroji nebyl nalezen caller těchto funkcí; volá je statický D11 test, který zde nebyl spuštěn. Modul nic negatuje, nerozhoduje tarif a nemá vazbu na `ENTITLEMENTS_ENFORCED`, protože toto pole ani kostra entitlementů už neexistují. Python `-O` odstraňuje `assert`, takže jde o vývojářskou pojistku, ne optimalizačně nezávislé runtime vynucení.

## Zachovaný retry helper

Factory→decorator→asyncwrapper jsou tři samostatně popsané definice bez nalezeného aktivního calleru. Při invokaci by wrapper sériově opakoval až max_attempts volání po Exception. Mezi neúspěchy čeká backoff*2**attempt; pro výchozí tři pokusy 1 a 2 sekundy. Bez jitteru,deadline nebo idempotence. ÚspěšnýNone je úspěch.

Parametry nejsou validované. Po nulovém/záporném počtu pokusů zůstane last_excNone. Logging i sleep mohou selhat mimo další catch. Opakování opakuje i účinky provedené před výjimkou. BaseException/cancellation se nepřevádí automaticky v další pokus. Existence helperu není provozní garancí providera.

## Skriptový dataset a skutečné vedlejší účinky

build_deid_dataset má jediný nalezený externí executable caller _run v export_deid_dataset.py. Není endpoint. Eligibility podle zdrojového helperu bere nejvyšší consentid pro model_training s granted a odečítá zastavené reconsent účely; builder navíc porovná pseudonym s jednou načteným setem aktivních suppression tombstones. Nevyvozuje se právní platnost souhlasu ani živá hodnota consent_enforced. Builder tento přepínač přímo nečte.

Pseudonym je závislost:HMAC výstup zkrácený na 16hex znaků s prefixem gb-. Zdroj volí encryptionkey,fallbackJWT,pak doslovný fallback; skutečný key nebyl čten. Stabilita propojuje běhy při stejném klíči,rotace může vazbu změnit. To není záruka anonymizace nebo absence kolizí.

| Stream | Vlastní filtr | Výstup a mez |
| --- | --- | --- |
| CGM | uživatel,nesmazané,nekalibrační,nemock | čas,mmol/L,zdroj,q;příznaky kvality se zachovají |
| Inzulin | uživatel,nesmazané,neprime,nemock | čas,IU,typ,nullable uložené carbs;bez nového linku |
| Jídlo | celý katalog uživatele;nesmazané události | porce,text jednotky,carbs ze současného katalogu;bez kataloguNone |
| Rescue | uživatel,nesmazané | gramy,původ,typ,count;None zůstaneNone,0zůstane0;bez přepočtu z kusů |

Všechny řady se pořizují bez časového okna,paginace,dedup a jen pořadím timestamp. Isoformat neprovádí novou UTC normalizaci. Řady i celý dataset jsou vRAM a čtou se sériově bez vlastního jednotného snapshotu; eligibility/suppression se neopakuje během běhu.

U jídel jsou podmínkou kladné cg/dpv/pv a přesná shoda jednotek. Sacharidy se mohou změnit s katalogem. Přenášený portion_unit je string; univerzální komentář o absenci volného textu nelze převzít. Žádný skutečný identifikující obsah nebyl hledán ani exportován.

Builder nakonec volá audit dataset.extracted;přes repository vzniká add+flush. Sám necommituje/nepíše soubor. Skript i bez apply nejprve sestaví dataset;při apply zapíše soubor,registruje artefakt a až pak commituje audit/registr. Dřívější FIND-D3-299 už pokrývá mezeru soubor před commit:nález/důkaz zůstává beze změny a nebyl opakován. Označení „read-only“ nesmí zakrýt auditní účinek ani náklady dry-run.

[Individuální reference](../reference/backend/kostry-a-dataset.md) obsahuje všech jedenáct významů včetně closure rolí.

[Technická příručka](README.md) · [Individuální reference](../reference/backend/kostry-a-dataset.md).
