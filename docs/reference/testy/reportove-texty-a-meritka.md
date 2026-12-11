# Testy textů reportu a poznámky o dvou měřítkách

**Vlastník oblasti:** backend / reportové texty a testy.  
**Stav ověření:** celý současný modul ručně přečten 6. listopadu 2026; source-only, `NOT_EXECUTED`. Neproběhl pytest, sběr případů, import aplikace ani čtení importovaného reportového zdroje nebo skutečných dat.  
**Dokumentovaný stav:** zdrojová četba ze 6. listopadu 2026; modul `test_report_labels.py` je dorovnaný na revizi `aae0f183f` (otisk, velikost a citace řetězců testu s diakritikou po commitu `98361b77b`; polohy definic se nezměnily).

| Zdroj | Rozsah | SHA-256 |
|---|---|---|
| `backend/tests/test_report_labels.py` | `1–167`, `8134` bajtů | `e01717183990822eaafb58c4614ab6379702fcde9f35df178383b7b3dd18d206` |

[Reference](../README.md) · [Druhy testovacích důkazů](../../vyvoj/testovani.md) · [Jazyk reportu](../../technika/jazyk-reportu.md) · [Formátování reportu](../backend/report-popisky.md)

Modul kombinuje tři textové kontroly reportového zdroje a čtyři testovací funkce volající textový helper `build_tir_scale_note`. Obsahuje **sedm testovacích funkcí a čtyři vlastní pomocné definice**, včetně vnořeného `_fold`. Jedna testovací funkce má tři parametrizační dvojice. To představuje devět deklarovaných variant při běžném uplatnění parametrizace, nikoli devět zde sebraných nebo úspěšně provedených testů. Pomocné definice zůstávají oddělené od případů.

Doslovné texty a regexy níže jsou softwarové podmínky asercí, ne nové medicínské meze, klinická doporučení nebo výpočtový oracle. Číselné argumenty volání helperu zůstávají symbolicky označenými testovými vstupy; skutečné pacientské hodnoty, konfigurační defaulty, prostředí a tajemství se nečetly. Komentáře a docstringy byly neprůhledné.

<a id="local-pymodule-backend-tests-test-report-labels-py"></a>
## Modul a příprava

**Existující klíč:** `LOCAL:PYMODULE:backend/tests/test_report_labels.py`, původ `pracovni/registry/moduly-python.json` → `/810`. Modulová položka není další funkcí nebo novým kanonickým ID.

Na úrovni modulu se přímo importuje `routers.report_html`, zkompiluje regulární výraz a přiřadí `_NOTE = report_html_mod.build_tir_scale_note`. Není zde lokální importní guard nebo skip pro `SyntaxError`. Selhání importu či získání atributu může přerušit načtení ještě před testy. Implementace reportu ani helperu nebyla tímto čtením přezkoumána nebo vykonána.

Neparametrizované testovací funkce jsou bez argumentů a bez explicitního návratu; parametrizovaná přijímá `low, high`. Jejich vlastním výsledkem při případném běhu je splnění nebo selhání uvedených asercí. Nemají lokální catch pro chyby importu, IO nebo volaného helperu.

Lokální session fixture `setup_schema` má jen `yield`, sama nic nevytváří v DB ani neuklízí. Ostatní fixture a celý importovaný aplikační kontext zůstávají mimo rozsah. Jméno fixture neprokazuje izolaci skutečného běhu.

## Zdrojové textové kontroly

Tyto případy by při spuštění četly soubor, na který ukazuje `report_html_mod.__file__`. Tato dokumentace jej neotevřela. Přítomnost fragmentu v textu zdroje není důkazem správného vykonání větve nebo vykreslení uživatelského rozhraní.

<a id="symbol-617ab7fb901601cc"></a>
### 1. Použití obou mezí a jejich čtení z připraveného objektu

**ID:** `SYMBOL-617ab7fb901601cc` · **Funkce:** `test_patient_range_variables_are_used` · **Současný rozsah:** `70–78`.

Po načtení zdroje požaduje výskyt všech čtyř doslovných fragmentů: `_cislo_cz_d73(_tir_low_html)`, `_cislo_cz_d73(_tir_high_html)`, `_up_early.get("target_low")` a `_up_early.get("target_high")`. Nevyhodnocuje je a neověřuje skutečný profil, jeho hodnoty nebo pořadí průchodu programem. Kontrola je vůči přejmenování či formátování citlivá a vůči některým neaktivním výskytům slabší.

<a id="symbol-d6644991f5cd57c4"></a>
### 2. Označení pevného intervalu jako mezinárodního měřítka

**ID:** `SYMBOL-d6644991f5cd57c4` · **Funkce:** `test_no_hardcoded_std_range_in_emitted_strings` · **Současný rozsah:** `81–104`.

Případ iteruje přes `_code_lines`, hledá regexový zápis textu intervalu `3,9–10,0` s povolenými variantami tečky/čárky, mezer a oddělovače. Mezi oddělovači jsou `-`, pomlčka, text `&#8211;` a doslovný zápis `\u2013`; u koncové hodnoty je desetinná část `.0` nebo `,0` volitelná. Jde pouze o přesný testovaný textový vzor.

Řádek označí jako problémový jen tehdy, když tento vzor obsahuje, po `_fold` neobsahuje `mezinarodni` a současně v původním řádku není case-sensitive token `STD_TIR`. Aserce požaduje prázdný seznam takových řádků. `_fold` odstraňuje diakritické značky pouze pro hledání povoleného slovního označení, ne před samotnou regexovou shodou intervalu.

Název testu je širší než důkaz: zpracovává zdrojové řádky, nikoli skutečně emitované řetězce. `_code_lines` vynechá jen celé komentářové řádky; docstringy, literály a inline komentáře mohou zůstat. Token `STD_TIR` či slovo v celém řádku mohou větev vyřadit bez posouzení souvislosti. Není zde úplné parsování, data flow nebo rozpoznání všech rozdělených a jinak sestavených popisků.

<a id="symbol-49b6847d3abe169f"></a>
### 3. Textová vazba trendového popisku

**ID:** `SYMBOL-49b6847d3abe169f` · **Funkce:** `test_trend_label_is_built_from_data_not_hardcoded` · **Současný rozsah:** `107–116`.

Zdroj musí obsahovat přesně `trend.get("tir_scale")` a `{_trend_tir_lbl}`. Test nespouští výběr měřítka, nevytváří trend a neověřuje skutečnou hodnotu nebo rendered text. Jde o dva výskyty v celém zdroji.

## Kontrakty textového helperu

Následující čtyři funkce by volaly importovaný `_NOTE` přes klíčové argumenty `tir_patient`, `tir_low`, `tir_high` a `tir_std`. Konkrétní číselné fixture argumenty jsou zde symbolické, nikoli čtení skutečného profilu nebo doporučení nastavení. Všechny výsledky jsou **požadavky asercí, `NOT_EXECUTED`**, nikoli nově zjištěné návraty helperu.

<a id="symbol-49887a3ab07d4a7d"></a>
### 4. Poznámka pro tři varianty mezí

**ID:** `SYMBOL-49887a3ab07d4a7d` · **Funkce:** `test_two_scale_note_is_always_rendered` · **Současná definice:** `130–146`, parametrizace `125–129`.

Tři explicitní dvojice `low, high` na řádcích `126–128` jsou tři varianty stejné funkce a stejného ID. Každá volá `_NOTE` se stejnými dalšími fixture vstupy a požaduje současně:

- pravdivý výsledek `html`;
- fragment `dvou měřítkách`;
- alternativu `64.2 %` nebo `64,2` a samostatný text `71,5 %`;
- oba texty mezí formátované přes jednu desetinnou pozici a nahrazení tečky čárkou;
- `mezinárodní` po prostém `html.lower()` a přesný název `Wellness Score`.

Alternativa `64,2` sama nevyžaduje procentní značku. Vyhledání dvou formátovaných mezí neověřuje jejich vzájemnou polohu, celý intervalový text nebo číselnou správnost výpočtu. Prostý `lower` v této aserci neodstraňuje diakritiku. Výpis požadovaných řetězců je kontrakt testu, ne schválení klinického nebo wellness významu importované implementace.

<a id="symbol-967af357547157bc"></a>
### 5. Zpráva o shodě

**ID:** `SYMBOL-967af357547157bc` · **Funkce:** `test_two_scale_note_says_numbers_match_for_standard_target` · **Současný rozsah:** `149–152`.

Pro jednu explicitní fixture čtveřici požaduje substring `shoduje` ve výsledku `_NOTE`. Samotná aserce neověřuje celou větu, číselnou rovnost nebo všechny způsoby zadání mezí. Názvem deklarovaný „standardní cíl“ se tu nepovyšuje na nový klinický standard.

<a id="symbol-df692bf3e0af4808"></a>
### 6. Zpráva pro nesrovnatelná měřítka

**ID:** `SYMBOL-df692bf3e0af4808` · **Funkce:** `test_two_scale_note_warns_numbers_are_not_comparable` · **Současný rozsah:** `155–159`.

Pro další explicitní fixture volání musí výsledek obsahovat oba fragmenty `nejde o rozpor` a `odečítat`. Neověřuje úplnost vysvětlení, všechny kombinace vstupů nebo medicínskou správnost této formulace.

<a id="symbol-8df24bfc5495f844"></a>
### 7. Jeden případ chybějící standardní hodnoty

**ID:** `SYMBOL-8df24bfc5495f844` · **Funkce:** `test_two_scale_note_empty_only_when_value_missing` · **Současný rozsah:** `162–167`.

Volání s ostatními fixture argumenty a `tir_std=None` musí vrátit prázdný řetězec. Přes slovo `only` v názvu testuje pouze tento konkrétní chybějící vstup. Nedokládá podmínku „právě tehdy“, chování při chybějících dalších položkách nebo libovolných neplatných typech.

## Vlastní pomocné definice

<a id="symbol-9f63e58dc18829eb"></a>
### `setup_schema`

**ID:** `SYMBOL-9f63e58dc18829eb` · **Rozsah:** `46–48`, dekorátor na `45`.

Session fixture bez parametrů s jediným `yield` bez hodnoty. Dekorátor uvádí pouze `scope="session"`, nikoli `autouse`; vnější vyžádání fixture se zde nezkoumalo. Vlastní tělo nemá DB operaci, side effect přípravy ani příkaz po obnovení generatoru. Životní cyklus řídí pytest; ostatní fixture a importované prostředí nejsou přezkoumané.

<a id="symbol-420138d899755a10"></a>
### `_source`

**ID:** `SYMBOL-420138d899755a10` · **Rozsah:** `51–52` · **Rozhraní:** bez parametrů, anotovaný výstup `str`.

Při případném volání čte `Path(report_html_mod.__file__)` přes `read_text(encoding="utf-8")`. Každé volání znovu čte soubor; nemá cache nebo zamknutý společný snapshot. Volají jej zdrojové testy a `_code_lines`. IO, dekódovací nebo atributové chyby zde nejsou zachycené. Tato dokumentace helper nevolala a jeho cílový produkční zdroj nečetla.

<a id="symbol-b710c330a4c75cab"></a>
### `_code_lines`

**ID:** `SYMBOL-b710c330a4c75cab` · **Rozsah:** `61–64` · **Rozhraní:** bez parametrů, anotovaný výstup `list`.

Rozdělí nový výstup `_source` na řádky a ponechá ty, jejichž `lstrip()` nezačíná `#`. Prázdné řádky, docstringy, literály a inline komentáře zvlášť neparsuje. Používá jej kontrola pevného intervalového textu. Samostatné IO nebo zotavení nepřidává; chyby `_source` propagují.

<a id="symbol-6608953926015ae8"></a>
### `test_no_hardcoded_std_range_in_emitted_strings._fold`

**ID:** `SYMBOL-6608953926015ae8` · **Současný rozsah:** `89–94` · **Rozhraní:** `s: str` → `str`.

Vnořený helper převede řetězec na malá písmena, normalizuje do `NFD` a vynechá znaky kategorie `Mn`. Výsledek spojí bez oddělovače. Používá se pouze uvnitř případu 2 pro hledání slova `mezinarodni`. Není to samostatný test case nebo globální normalizátor reportu. Nemá IO, cache, runtime validaci typu nebo vlastní catch; vzniká v rámci volání svého rodičovského testu.

## Identity, zdrojová změna a meze

Současný úplný soubor na revizi `aae0f183f` má `167` řádků, `8134` bajtů a otisk `e01717…`. Ruční četba ze 6. listopadu proběhla nad otiskem `f936ef…` (`8118` bajtů); commit `98361b77b` v něm změnil jen tři řádky asercí na tvary s diakritikou a polohy definic zůstaly. Starší uložený deskriptor uváděl `166` řádků, `7939` bajtů a `b7e0c9…`; starý celek není přenesen jako bajtově shodná epocha. Katalog zachovává každé z jedenácti existujících symbolových ID i jediný LOCAL klíč a u symbolů uvádí historický i současný rozsah odděleně. Vazba současného výkladu používá přesný soubor, definici, vnořeného vlastníka a celý přečtený caller kontext; nevytváří nový alias pouze podle jména.

Původní RAW metadata se nepřepisují a přesná historická vazba prvního per-ID capture na byte epochu tím není doplněná. Nové dokumentační kotvy používají existující identity; nepřidávají funkce nebo ID za parametrizační varianty. Neproběhly testy, import, čtení produkčních implementací, AST/parser, Git, výpočtový oracle, DB, HTTP, skutečné hodnoty nebo provozní kontrola. Karta nedokládá, že dnešní report tyto testové podmínky splní.
