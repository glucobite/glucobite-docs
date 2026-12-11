# Diagnostika časového pokrytí CGM — vývojářská reference

[Reference](../README.md) · [Výběr a pokrytí v reportu](../backend/report-cgm-vyber-a-pokryti.md)

**Vlastník oblasti:** vývoj backendu a diagnostiky reportu. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** úplné ruční čtení současného zdroje, `SOURCE_ONLY / NOT_EXECUTED`. Skript, importy, report, databáze ani výpočty zde nebyly spuštěny; žádné níže popsané očekávání není nový výsledek PASS.

Skript `backend/scripts/verify_cgm_coverage.py` vytváří místní řady časových značek s označením zdroje, předává je importovaným pomocníkům reportu a porovnává vybrané hodnoty s podmínkami napsanými ve skriptu. Vlastní `Row` nenese naměřenou glykémii ani dávku. Tato reference popisuje programový kontrakt diagnostiky; neprokazuje správnost importovaných algoritmů, skutečné CGM pokrytí, klinickou platnost ani dostupnost skriptu v produkční cestě.

| Zdrojový snímek | Úplný rozsah | SHA-256 |
|---|---|---|
| `backend/scripts/verify_cgm_coverage.py` | 381 řádků, 17 600 bajtů | `905c89fd8165554c549a40c46fff5b55493a567eb2abd64eb67f1b6041f77db1` |

Celosouborové bajty se shodují s uloženým descriptorovým snímkem. To samo neprokazuje původní zachycení každého inventárního symbolu ani nový běh historických kontrol. Rozsah tvoří osm pomocných funkcí, třída a její konstruktor, plus jeden existující LOCAL záznam souboru: jedenáct evidenčních klíčů není jedenáct testů. Všechny níže popsané vstupní typy jsou slovní popis použití; vlastní deklarace nemají anotace parametrů ani návratu.

## Soubor, vstupy a životní cyklus

<a id="local-pymodule-backend-scripts-verify-cgm-coverage-py"></a>
**Kontext souboru:** `LOCAL:PYMODULE:backend/scripts/verify_cgm_coverage.py` · **Rozsah:** 1–381.

Soubor nemá oddělení scénářů pod podmínkou `__name__`. Příprava, vytvoření syntetických řad, volání kontrol a závěrečné rozhodnutí jsou přímo na úrovni modulu. I běžný import by proto vykonal tento tok; reference jej neimportuje ani nenabízí příkaz ke spuštění.

Příprava na řádcích 33–47 upraví `sys.path`, použije `os.environ.setdefault` pro klíče `DATABASE_URL` a `JWT_SECRET_KEY`, importuje `routers.export_report` jako `er`, vytvoří `ZoneInfo("Europe/Prague")` a seznam `FAILURES`. Hodnoty výchozích připojení nebo klíčového materiálu nejsou zde opisovány. `setdefault` nepřepisuje již existující hodnotu; nelze tedy předpokládat bezpečné prostředí jen z přítomnosti těchto volání. Importovaná těla nebyla čtena ani vykonána a nejsou prohlášena za bez vedlejších účinků.

Vlastní hlavní tok pracuje se syntetickými označeními zdroje `libre_api`, `dexcom_g7`, `medtronic_guardian` a `cgm_x`, s časovými okny a s návratovými mapami. Nečte zde skutečné řady z telefonu nebo databáze. Z přítomnosti importu ale nelze odvodit obecnou záruku absence externích účinků při skutečném spuštění. Náhodná část navíc nastavuje globální stav modulu `random` pevným seedem; není izolovaným generátorem.

### Společná chybová hranice

Vlastní funkce nemají zachytávání výjimek. Neplatné typy, chybějící atributy nebo klíče, chyby času, tisku a importovaných funkcí se mohou propagovat a ukončit tok před souhrnem. Podmínka se vyhodnotí ještě před vstupem do `check`; výjimka při jejím výpočtu proto není automaticky zapsanou neúspěšnou položkou `FAILURES`. Samotné vytištění diagnostiky není potvrzení správnosti výsledku.

<a id="symbol-82a311954e545b24"></a>
## `check` — sběr neúspěšných podmínek

**ID:** `SYMBOL-82a311954e545b24` · **Umístění:** 50–54 · **Rozhraní:** `check(label, condition, detail="")`.

Přijímá štítek, již připravenou podmínku a nepovinný detail. Podle pravdivosti podmínky zvolí diagnostický stav; při nepravdivé podmínce připojí štítek do globálního `FAILURES`. Vypíše stav, štítek a případný detail, pak implicitně vrátí `None`. Není to návrat booleanu ani příkaz `assert`: neúspěch sám okamžitě nezastaví následující scénáře. Pravdivost objektu a formátování detailu se řídí Pythonem, bez vlastní validace.

Volá jej `report` a přímé podmínky hlavních skupin níže. Účinky jsou změna seznamu a stdout; chyby těchto operací se nezachytávají.

<a id="symbol-fa5f112c5524b721"></a>
## `Row` — nosič zdroje a časové značky

**ID:** `SYMBOL-fa5f112c5524b721` · **Umístění:** 57–64 · **Rozhraní vytvoření:** `Row(source, timestamp)`.

Malá vlastní třída s `__slots__` pro `source` a `timestamp`. Instance je měnitelná, nevynucuje typ zdroje, platnost časové značky ani její časovou zónu. Neprovádí výpočet nebo validaci zdravotního údaje. Používá ji `stream` a řídká syntetická řada na úrovni modulu; třída nemá vlastní vstup či výstup ze souboru.

<a id="symbol-f0820226e49b48b3"></a>
### `Row.__init__` — přiřazení dvou atributů

**ID:** `SYMBOL-f0820226e49b48b3` · **Umístění:** 62–64 · **Rozhraní:** `Row.__init__(self, source, timestamp)`.

Uloží předané hodnoty do obou slotů a implicitně vrátí `None`. Nevytváří kopii ani nepřevádí čas do UTC; převod je věcí volajícího. Případné chyby při konstrukci či přiřazení se propagují. Jde o samostatnou existující identitu konstruktoru uvnitř již uvedené třídy, nikoli další scénář.

<a id="symbol-10a37b6c5271c04b"></a>
## `stream` — syntetické časové body

**ID:** `SYMBOL-10a37b6c5271c04b` · **Umístění:** 67–75 · **Rozhraní:** `stream(source, start_local, end_local, step_min)`.

Založí seznam a od počátečního času postupuje o `timedelta(minutes=step_min)`, dokud je čas menší než konec. Každý bod uloží jako `Row` po převodu `astimezone(timezone.utc)`. Vrací seznam, koncový okamžik je vyloučen. Při počátku na konci nebo za ním se smyčka neprovede.

Očekává použitelná data pro časovou aritmetiku, ale nemá vlastní kontrolu kladného kroku ani uvědomělé časové zóny. Nulový nebo záporný krok může u neprázdného okna zabránit postupu ke konci; naivní datetime předává své chování metodě `astimezone`. Tato mez se zde pouze odvozuje ze zdroje, nezkouší se během. Používají jej hlavní pevné i náhodně sestavované scénáře; jeho vlastní účinky jsou alokace seznamu a řádků.

<a id="symbol-e28167d667adb229"></a>
## `window` — hranice syntetického období

**ID:** `SYMBOL-e28167d667adb229` · **Umístění:** 78–81 · **Rozhraní:** `window(days, end_local=None)`.

Zvolí pravdivý předaný konec, jinak pevnou syntetickou kalendářní kotvu s `TZ`. Vrátí dvojici začátku a konce, začátek získá odečtením `timedelta(days=days)`. Čas nezískává ze současných hodin. Neověřuje kladnost délky, typ ani zónu předaného konce; chyby aritmetiky se propagují. Používají jej pevné i náhodné skupiny pro sestavení svého okna, bez vlastního I/O.

<a id="symbol-e3852aa98f229542"></a>
## `owned` — výběr bodů podle segmentů

**ID:** `SYMBOL-e3852aa98f229542` · **Umístění:** 84–99 · **Rozhraní:** `owned(rows, segments)`.

Při nepravdivých segmentech vrátí `list(rows)`, tedy všechny vstupní body. Jinak pro každý řádek prochází segmenty: vyžaduje shodný zdroj, začátek segmentu zahrnuje a konec vylučuje; `None` u příslušné hranice kontrolu vypne. První vyhovující segment přidá řádek a ukončí vnitřní průchod. Výsledkem je nový seznam v pořadí původních řádků. Nepřidá tentýž řádek opakovaně kvůli více segmentům, ale neodstraňuje duplicity již přítomné ve vstupu.

Volá jej `coverage` a přímé jednodenní výběry. Nemění vstupní objekty; chybějící atributy nebo neporovnatelné časové značky se nezachytávají. Prázdný seznam segmentů zde neznamená automaticky prázdný seznam bodů.

<a id="symbol-02a063ec4d5a75f4"></a>
## `coverage` — propojení s reportovým výpočtem

**ID:** `SYMBOL-02a063ec4d5a75f4` · **Umístění:** 102–109 · **Rozhraní:** `coverage(rows, period_from, period_to, days)`.

Zavolá `er._resolve_cgm_sources(rows, TZ, days)` a první výsledek `_primary` dále nepoužije. Segmenty předá vlastnímu `owned`; z viditelných bodů sestaví časové značky a zavolá `er._calculate_cgm_coverage` s délkou, výslovným oknem a segmenty. Vrátí trojici výsledné mapy, segmentů a viditelných řádků. Tento postup používá řádky opakovaně; libovolný jednorázový iterátor nemá dodatečnou záruku použitelnosti.

Funkce je místní obal, nikoli implementace obou importovaných algoritmů. Nevynucuje jejich návratové schéma ani sama neověřuje procento. Chyby se propagují; vnější vedlejší účinky nejsou tímto rozsahem potvrzeny ani vyloučeny. Používají ji pevné i náhodné skupiny.

<a id="symbol-9b12f198a0a9640b"></a>
## `legacy_coverage` — volání bez explicitního okna

**ID:** `SYMBOL-9b12f198a0a9640b` · **Umístění:** 112–114 · **Rozhraní:** `legacy_coverage(rows, days)`.

Předá časové značky a počet dnů přímo `er._calculate_cgm_coverage`, tentokrát bez argumentů `window` a `segments`, a vrátí jeho výsledek. Výjimky nezachytává. Vybrané hlavní skupiny výsledek jen vypisují pro srovnání; tisk starého a nového procenta není kontrola jejich rovnosti a nedokládá kompatibilitu všech variant.

<a id="symbol-33dcd9bdcdff95a3"></a>
## `hours_with_data` — místní procentní referenční odhad

**ID:** `SYMBOL-33dcd9bdcdff95a3` · **Umístění:** 117–140 · **Rozhraní:** `hours_with_data(rows, period_from, period_to, cadence_by_source)`.

Navzdory názvu vrací procento, nikoli počet hodin. Pro každý bod použije kadenci z mapy podle zdroje jako počet pozorování za den a vytvoří interval od bodu do bodu plus `86400 / kadence` sekund. Intervaly seřadí, sloučí překryvy i dotýkající se hranice napříč zdroji a poté ořízne na požadované období. Součet kladných délek vydělí délkou celého období a vynásobí stovkou.

Vstupy musí umožnit časovou aritmetiku a porovnání; chybějící kadence vede k `KeyError`, nulová kadence či nulová délka okna může způsobit dělení nulou. Kladnost ani konečnost kadence nemá vlastní validaci. Výpočet pracuje s místními seznamy, neukládá data. Používá se jako mez pro `report` a pro náhodné porovnání. Samostatně napsaný referenční odhad není důkazem nezávislého matematického nebo klinického orákula; zde nebyl vykonán ani numericky potvrzen.

<a id="symbol-8967b25080a4b1d5"></a>
## `report` — tisk a dvě podmínky

**ID:** `SYMBOL-8967b25080a4b1d5` · **Umístění:** 143–154 · **Rozhraní:** `report(label, cov, segments, expect_pct, tol=1.5, ceiling=None)`.

Vypíše kadence, očekávané počty, pozorovaný počet a počet segmentů. Z mapy používá klíče `cadences`, `expected_per_day`, `expected_readings`, `observed`, `coverage_pct` a `missing_hours`. Přes `check` zaznamená, zda absolutní odchylka procenta od očekávání nepřekročila `tol`. Je-li předána mez `ceiling`, navíc kontroluje procento nejvýše `ceiling + 0.6`. Při `None` druhou kontrolu vynechá. Vrací implicitně `None`.

Chybějící klíče, nepoužitelné číselné hodnoty, chybějící `len(segments)` nebo selhání formátování a tisku mohou zabránit provedení dalších kontrol. Volá se v sedmi pevných skupinách níže; mění stdout a nepřímo `FAILURES`, ne výslednou mapu. Tolerance jsou doslovný programový kontrakt diagnostiky, nikoli léčebné limity.

## Přesné skupiny hlavního toku

Všechny řádky tabulky jsou **source-only / NOT_EXECUTED**. Jde o skupiny příkazů na úrovni modulu, ne nově založené kanonické symboly, pytest případy ani dvanáct úspěšných testů. Jednotlivé porovnávací podmínky jsou programová očekávání, ne ověřené výsledky importovaného výpočtu.

| Skupina a úplný rozsah | Sestavení a skutečné podmínky ve zdroji |
|---|---|
| G01 · 158–166 | Jednominutová řada pro 90 dnů; `report` očekává 100 % a místní mez, přímá kontrola kadencí `[1440]`. Výsledek `legacy_coverage` se pouze vypíše. |
| G02 · 168–176 | Pětiminutová řada pro 90 dnů; očekávání 100 %, mez a kadence `[288]`; legacy výsledek pouze tisk. |
| G03 · 178–190 | Přepnutí jednominutového na pětiminutový zdroj v 60denním okně; očekávání 100 %, kadence `[288, 1440]`, rovnost počtů viditelných a původních řádků; legacy pouze tisk. |
| G04 · 192–205 | Dvě mezery v takto sestaveném 60denním okně; očekávání výrazu `(60 - 7) / 60 * 100` s tolerancí 0,6 procentního bodu, místní mez a odchylka `missing_hours` od `7 * 24` nejvýše čtyři hodiny. Výrazy se zde nepřepočítávají jako nový důkaz. |
| G05 · 207–215 | Patnáctiminutová řada pro 30 dnů; očekávání 100 %, mez a kadence `[96]`; legacy pouze tisk. |
| G06 · 217–227 | Přepnutí jednominutového na patnáctiminutový zdroj v 30 dnech; očekávání 100 %, mez, kadence `[96, 1440]` a zachování počtu řádků po výběru. |
| G07 · 229–235 | Půlminutová řada pro deset dnů; očekávání 100 %, mez a kadence `[2880]`. |
| G08 · 237–260 | Výběr dne obsahujícího předání zdroje a pozdějšího dne. Obě přímé podmínky požadují odchylku procenta od 100 nejvýše 1,5 bodu. Jedna legacy jednodenní hodnota je pouze diagnostický tisk. |
| G09 · 262–294 | Přesní členové: prázdný vstup 263–266 očekává nulu; jediný bod 267–270 méně než 1 %; několik bodů 271–274 kadenci `[288]`; hustá a řídká část 276–287 kontrolují mez 6,3 % ve vybraném dni; mezera 289–294 porovnává procento s výrazem `10 / 14 * 100` při toleranci 0,6. |
| G10 · 296–316 | Segmenty se získají z jednoho okna, poté se použijí pro oddělené pevné syntetické kotvy s parametrem 31 dnů. Kontroluje se 100 % s tolerancí jeden bod a výraz `15 / 31 * 100` s tolerancí dva body. Vlastní kód zde před předáním neověřuje shodu těchto oken; chování importované segmentové politiky zůstává mimo tento rozsah. |
| G11 · 318–334 | Z jedné delší syntetické řady vybere dvě období, 90 a 60 dnů, a pro každé kontroluje odchylku od 100 % nejvýše jeden bod. Nová a legacy data se zároveň vypisují; výpis neprovádí tvrzení o jejich rovnosti. |
| G12 · 339–373 | Třicet seedovaných iterací vybírá období, dva kroky a bloky s mezerami. Prázdné vygenerované řady se přeskočí. U ostatních se zvýší `_bad`, pokud procento překročí místní mez o více než jeden bod. Jediná závěrečná podmínka této skupiny je `_bad == 0`; není to třicet doložených úspěšných běhů. |

Vytváření řad, výběry časových značek a seřazování jsou součástí uvedených skupin. Nezakládají se pro ně nové kanonické identity. Pomocníci mají samostatné karty výše, nejsou vynecháni jen proto, že soubor obsahuje scénáře.

### Konec a význam výsledku

Na řádcích 375–381 se vypíše souhrn. Neprázdné `FAILURES` způsobí výpis štítků a `sys.exit(1)`; při prázdném seznamu tok vypíše závěrečnou zprávu a doběhne bez explicitního `sys.exit(0)`. Nula při skutečném dokončeném spuštění by znamenala jen splnění zde dosažených programových podmínek za daných závislostí a prostředí. Neznamená klinickou platnost, zkoušku skutečného senzoru ani pokrytí všech větví produkčního reportu.

V tomto dokumentovaném stavu žádný takový běh proveden nebyl. Potvrzen je přečtený kontrakt uvedeného souboru; produkční výpočty mají vlastní datované reference a jejich přezkum se tímto textem neobnovuje.
