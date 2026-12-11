# Diagnostika segmentů CGM — vývojářská reference

[Reference](../README.md) · [Výběr a pokrytí reportu](../backend/report-cgm-vyber-a-pokryti.md) · [Zdroje a zobrazené dny](../backend/report-zdroje-metadata.md)

**Vlastník oblasti:** vývoj backendu a diagnostiky reportu. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** úplné ruční čtení současného zdroje, `SOURCE_ONLY / NOT_EXECUTED`. Žádný skript, import, test, SQL, report nebo výpočet nad CGM daty zde neběžel.

Skript `backend/scripts/verify_cgm_segments.py` sestavuje syntetické řady časů a označení zdroje. Vlastní pomocníci vybírají body, počítají určité překryvy a zaznamenávají podmínky nad segmenty vrácenými importovaným reportovým resolverem. Další podmínky porovnávají metadata zdrojů a text kompilovaného SQL predikátu. Jde o popis programu a jeho očekávání; není to důkaz správnosti resolveru, skutečného průchodu databází ani klinické platnosti.

| Zdrojový snímek | Úplný rozsah | SHA-256 |
|---|---|---|
| `backend/scripts/verify_cgm_segments.py` | 497 řádků, 24 560 bajtů | `7f5d1146de94c8f7f4a23b2fd9a8baa2a1debef511f438cf2e8908ae82fac240` |

Současné celosouborové bajty se shodují s uloženým descriptorem. Neprokazuje se tím původní zachycení každého inventárního symbolu nebo nová platnost starých testů. Evidenční rozsah je patnáct existujících klíčů: dvanáct funkcí včetně `main`, třída, její konstruktor a LOCAL kontext souboru. Tyto počty nejsou počtem úspěšných testů. Typy vstupů níže jsou ručně popsané požadavky kódu; vlastní deklarace nemají anotace parametrů ani návratu.

<a id="local-pymodule-backend-scripts-verify-cgm-segments-py"></a>
## Soubor a jeho životní cyklus

**Kontext:** `LOCAL:PYMODULE:backend/scripts/verify_cgm_segments.py` · **Rozsah:** 1–497.

Příprava 32–46 mění `sys.path`, používá `os.environ.setdefault` pro `DATABASE_URL` a `JWT_SECRET_KEY`, importuje `routers.export_report` jako `er`, vytvoří `ZoneInfo("Europe/Prague")` a seznam `FAILURES`. Hodnoty připojení, klíčového materiálu a syntetických zdravotních parametrů se zde nezveřejňují. Existující prostředí `setdefault` nepřepíše. Těla importovaných modulů nebyla čtena ani vykonána a nejsou prohlášena za bez účinků.

`main` je zavolán jen pod podmínkou `__name__ == "__main__"`, ale tato podmínka neodděluje přípravu a importy před deklaracemi. Samotný import by tedy mohl mít tyto přípravné účinky. Tento text nedává příkaz ke spuštění a žádný import neprovádí.

### Společná chybová a datová hranice

Body jsou nosiči `source` a `timestamp`, nikoli skutečnými hodnotami glykémie či dávky. Použité názvy zdrojů `libre_api` a `dexcom_g7` jsou softwarové štítky syntetických řad. Parametry ostatních oblastí předávané výrobci metadat zůstávají v tomto výkladu neprůhlednými syntetickými parametry; neprokazují dostupnost inzulinu, dalších zařízení nebo údajů konkrétního člověka.

Vlastní kód nemá obecné zachytávání výjimek. Neplatné typy, chybějící atributy, neporovnatelné časy, formátování, stdout a importovaná volání mohou tok přerušit před souhrnem. Vyhodnocení podmínky předchází volání `check`; pokud samo vyvolá výjimku, nevzniká automaticky položka v `FAILURES`. Kontrolní štítky jsou jen popisy, přesný význam určují níže uvedené predikáty.

<a id="symbol-850d809e03abd8a9"></a>
## `check` — sběr podmínek

**ID:** `SYMBOL-850d809e03abd8a9` · **Umístění:** 49–53 · **Rozhraní:** `check(label, condition, detail="")`.

Vstupem je štítek, již vyhodnocená podmínka a nepovinný detail. Při nepravdivé podmínce připojí štítek do globálního `FAILURES`; vždy se pokusí vytisknout stav se štítkem a případným detailem. Implicitně vrací `None`. Není to booleanový návrat ani `assert` s okamžitým zastavením: další scénáře mohou pokračovat. Pravdivost a tisk se řídí Pythonem, bez vlastní validace a bez zachycení chyb. Volají jej `invariants`, `invariants_kept` a `main`; účinky jsou seznam a stdout.

<a id="symbol-9008323abb9cf9c3"></a>
## `Row` — místní datový nosič

**ID:** `SYMBOL-9008323abb9cf9c3` · **Umístění:** 56–63 · **Rozhraní vytvoření:** `Row(source, timestamp)`.

Měnitelná vlastní třída má sloty `source` a `timestamp`. Nevynucuje jejich typy, zónu ani původ. Používají ji oba generátory syntetických řad; sama neprovádí I/O ani zdravotní výpočet.

<a id="symbol-6913ecc39b989936"></a>
### `Row.__init__`

**ID:** `SYMBOL-6913ecc39b989936` · **Umístění:** 61–63 · **Rozhraní:** `Row.__init__(self, source, timestamp)`.

Přiřadí oba argumenty do slotů a implicitně vrátí `None`. Neprovádí kopírování, kontrolu ani převod do UTC; ten dělají generátory. Chyby konstrukce a přiřazení se propagují. Konstruktor je samostatná existující identita uvnitř již uvedené třídy.

<a id="symbol-a14657c943eba50b"></a>
## `stream` — konec nezahrnutý do řady

**ID:** `SYMBOL-a14657c943eba50b` · **Umístění:** 66–75 · **Rozhraní:** `stream(source, day_from, day_to, step_min, start_local)`.

Od `start_local` odvodí začátek a konec posunem o dny. Dokud je postupný čas menší než konec, přidá `Row` s časem převedeným do UTC a posune čas o krok v minutách. Vrátí nový seznam, konec je vyloučen. Při počátku na konci nebo za ním je seznam prázdný.

Neověřuje kladnost kroku ani použitelnost časových vstupů. Nulový či záporný krok může u neprázdného okna zabránit dokončení. Časové a typové chyby se propagují; žádný takový běh se zde nezkouší. Volá jej `main`, účinky jsou alokace bodů a seznamu.

<a id="symbol-731d85ba27a4e6b9"></a>
## `stream_at` — konec zahrnutý do řady

**ID:** `SYMBOL-731d85ba27a4e6b9` · **Umístění:** 78–85 · **Rozhraní:** `stream_at(source, first_local, last_local, step_min)`.

Přidává body při `ts <= last_local`, tedy včetně posledního okamžiku, pokud na něj krok dopadne. Časy ukládá v UTC a vrací nový seznam. Na rozdíl od `stream` dostává přímo hranice, nikoli posuny ve dnech. Nemá kontrolu kladného kroku, typu nebo zóny; platí obdobná mez nedokončení a propagace chyb. Používají jej poddenní a mezerové skupiny `main`.

<a id="symbol-dd9bdac4d29b8847"></a>
## `segments_from` — delegace resolveru

**ID:** `SYMBOL-dd9bdac4d29b8847` · **Umístění:** 88–90 · **Rozhraní:** `segments_from(rows, period_days)`.

Předá řádky, `TZ` a počet dnů do `er._resolve_cgm_sources` a vrátí dvojici primárního zdroje a segmentů. Výsledek nevaliduje ani neupravuje. Chyby a případné účinky vnější implementace zůstávají mimo vlastní pomocník a mohou se propagovat. Používá jej `main`; tato reference tělo resolveru znovu neposuzuje.

<a id="symbol-7cf5967a0eb98f45"></a>
## `kept_points` — zdrojově odpovídající body

**ID:** `SYMBOL-7cf5967a0eb98f45` · **Umístění:** 93–110 · **Rozhraní:** `kept_points(rows, segments)`.

Pro každý řádek hledá první segment se stejným zdrojem, se zahrnutým začátkem a vyloučeným koncem. `None` u hranice omezení vypíná. Přidá dvojici času a zdroje, přeruší vnitřní smyčku a nakonec vrátí počet a seznam dvojic. Prázdné segmenty zde vedou k prázdnému výsledku; nejde o pravidlo „ponechat vše“.

Pořadí vstupních řádků zůstává zachováno. Více vyhovujících segmentů samo nezpůsobí opakované přidání jednoho řádku, ale již opakované vstupní řádky se neodstraňují. Vstupy se nemění. Neplatné atributy a časová porovnání se nezachytávají. Volá jej `invariants_kept`.

<a id="symbol-0b9cc86985a8f6ee"></a>
## `duplicates` — počet časů s více zdroji

**ID:** `SYMBOL-0b9cc86985a8f6ee` · **Umístění:** 113–118 · **Rozhraní:** `duplicates(kept)`.

Z dvojic času a zdroje sestaví pro každý čas množinu zdrojů. Vrací počet odlišných časových klíčů, jejichž množina obsahuje více než jeden zdroj. Nevrací počet všech duplicitních řádků a nerozpoznává opakování stejného zdroje ve stejném čase. Název pomocníka proto nelze číst jako obecný důkaz deduplikace.

Používá jej `invariants_kept`. Mění pouze místní slovník a množiny. Nehašovatelné klíče nebo zdroje, případně neplatné dvojice, mohou vyvolat nezachycenou chybu.

<a id="symbol-228a53ef17687afc"></a>
## `describe` — text segmentů

**ID:** `SYMBOL-228a53ef17687afc` · **Umístění:** 121–127 · **Rozhraní:** `describe(segments)`.

Vrací spojený diagnostický text zdroje, hranic a počtu bodů. Konečné hranice převádí do `TZ` a formátuje `%Y-%m-%d %H:%M`; neomezené zobrazuje pomocí `-inf` a `+inf`. Prázdný vstup vrací textový štítek prázdných segmentů. Sama netiskne; vrácený text vypisuje `main`.

Neověřuje skutečné pořadí nebo správnost segmentů. Chybějící atributy, chyby převodu času či formátování se propagují. Vstupní segmenty nemění.

<a id="symbol-0c517a9e8057753a"></a>
## `owners_at` — čistě časové vlastnictví

**ID:** `SYMBOL-0c517a9e8057753a` · **Umístění:** 130–139 · **Rozhraní:** `owners_at(ts, segments)`.

Spočítá segmenty, do jejichž polootevřených časových hranic okamžik spadá; `None` příslušnou hranici vypíná. Vrací celé číslo, pro prázdné segmenty nulu. Zdroj řádku ani zdroj segmentu při tomto počítání neporovnává. Chyby atributů a porovnání se propagují. Bez vlastní mutace jej používá `invariants`.

<a id="symbol-43bfe7c504f15ef3"></a>
## `invariants` — konkrétní sada časových kontrol

**ID:** `SYMBOL-43bfe7c504f15ef3` · **Umístění:** 142–164 · **Rozhraní:** `invariants(label, rows, segments)`.

Přes `check` zaznamená čtyři oblasti: neprázdný řetězec navazujících segmentů; neomezený začátek prvního a konec posledního; právě jedno čistě časové vlastnictví pro každý vstupní bod; a výsledek kontroly `invariants_kept`. Řetězení znamená nenulový konec každého segmentu před posledním a rovnost tohoto konce se začátkem následujícího. U jednoho segmentu je vnitřní `all` prázdné; samotné neprázdné pole proto splní tuto část a konce kontroluje až další podmínka.

Vrací počet a dvojice z `invariants_kept`. Nevyžaduje samo rovnost tohoto počtu s počtem vstupních řádků a časové vlastnictví neověřuje shodu zdrojů. Nepravdivé podmínky nezastaví tok, ale pozdější práce s neplatnými daty může vyvolat výjimku dříve než souhrn. Účinky jsou stdout a případné položky `FAILURES`; volá jej `main`.

<a id="symbol-03bdd27d86dffc80"></a>
## `invariants_kept` — vybrané body a různá zdrojová vlastnictví

**ID:** `SYMBOL-03bdd27d86dffc80` · **Umístění:** 167–171 · **Rozhraní:** `invariants_kept(label, rows, segments)`.

Získá počet a dvojice pomocí `kept_points`, přes `duplicates` vyhodnotí počet časů s více zdroji a zaznamená podmínku, že je nula. Vrací původní počet a dvojice, i když se podmínka zaznamenala jako neúspěšná. Samostatně nedokládá zachování všech vstupních bodů ani absenci opakovaných bodů stejného zdroje. Platí chyby obou pomocníků a tisku. Volá jej `invariants`.

<a id="symbol-9e1d2d948b9163a0"></a>
## `sql_of` — text kompilovaného predikátu

**ID:** `SYMBOL-9e1d2d948b9163a0` · **Umístění:** 174–183 · **Rozhraní:** `sql_of(segments, primary)`.

Nastaví importované kontextové proměnné primárního zdroje a segmentů, získá `er._cgm_source_predicate()` a vrátí `str` kompilované klauzule s `literal_binds=True`. Vlastní funkce neprovádí databázový dotaz. Kompilace s doslovnými hodnotami ale není redakcí citlivého obsahu; její skutečný výstup zde nevznikl ani se neotevíral.

Blok `finally` obnovuje nejprve segmentový a potom primární token. Obě nastavení však leží před `try`: selže-li druhé, první se touto větví neobnoví. Selhání prvního obnovení může zabránit druhému. Chyby výroby predikátu, kompilace a obnovy se nezachytávají. Jde o popis místního pořadí, nikoli ověření implementace kontextových proměnných nebo SQL knihovny. Volá jej `main` při textových porovnáních a hledání tokenů.

<a id="symbol-6ab19b828d50be0b"></a>
## `main` — sestavení a souhrn diagnostiky

**ID:** `SYMBOL-6ab19b828d50be0b` · **Umístění:** 186–493 · **Rozhraní:** `main()` bez explicitních argumentů.

Z aktuálního času v `TZ` odvodí místní půlnoc a počátek devadesátidenního období. Na rozdíl od pevné kalendářní kotvy jde při skutečném běhu o čas závislý na hodinách procesu. Nastaví `er._report_tz_var` bez uložení a obnovy tokenu. Následují přesné skupiny níže. Globální `FAILURES` se při dalším přímém volání `main` znovu nevyprázdní.

Pro vícezdrojová metadata dočasně nastavuje dvojici kontextových proměnných a v `finally` je obnovuje; jejich pořadí a meze částečného selhání jsou stejného typu jako u `sql_of`. Jednozdrojovému výrobci metadat předává zdroj a segmenty explicitně. Implementace resolveru, výrobce metadat, predikátu i hodnota importovaného limitu segmentů zůstávají mimo toto čtení.

Na konci vypíše souhrn, vrátí `1` při neprázdném `FAILURES`, jinak `0`. Vnější podmínka na řádcích 496–497 předává návrat do `sys.exit`. Chybějící zachytávání výjimek znamená, že například neplatná struktura segmentů může vyvolat chybu i po předchozím zaznamenání neúspěšné podmínky; tok není automaticky chráněn každým kontrolním štítkem. Účinky zahrnují stdout, místní syntetická data, `FAILURES` a kontextové proměnné. Žádný zde doložený výsledek runtime nevznikl.

### Přesné skupiny a síla jejich predikátů

Všechny skupiny mají stav **NOT_EXECUTED**. Nejsou novými kanonickými identitami ani čtrnácti úspěšnými testy. Konkrétní hodnoty syntetických zdravotních vstupů a provozní hodnoty se do reference nekopírují.

| Skupina a úplný rozsah | Programová očekávání a jejich meze |
|---|---|
| G01 · 193–205 | Jednominutový `libre_api` pro celé okno: jeden neomezený segment, odpovídající primary, vlastní invarianty a zachování počtu bodů. Porovnává rovnost textu SQL s neprázdnými a prázdnými segmenty při stejném primary. |
| G02 · 207–216 | Pětiminutový `dexcom_g7`: jeden segment, primary, invarianty, počet bodů a obdobné rovné SQL texty. |
| G03 · 218–246 | První zdroj do 60. dne, druhý poté: dva segmenty v pořadí zdrojů, neomezené vnější konce, rovná předávací hranice a její shoda s 60. dnem. Počet ponechaných bodů má být celý vstup a větší než výběr jen primárního zdroje. |
| G04 · 248–270 | Překryv zdrojů: invarianty, žádný místní den s více ponechanými zdroji, dva až tři segmenty a první konec nejdříve na 60. dni. Počet zahodených bodů se zde jen tiskne. |
| G05 · 272–279 | Dvě části stejného zdroje oddělené mezerou: jeden segment, invarianty a zachovaný počet skutečně vytvořených bodů. Nepřítomnost bodů v mezeře není doplňování dat. |
| G06 · 281–296 | Čtyřicet dní střídání dostupnosti dvou zdrojů: horní mez tří segmentů i importovaného `_CGM_MAX_SEGMENTS`, pak invarianty. Číselná hodnota importovaného limitu se tímto dokumentem nově nepotvrzuje. |
| G07 · 298–354 | Přesní členové: vícezdrojová metadata 298–335 a jednozdrojová projekce 338–354. Vyžaduje zachování klíčů a primary, vícezdrojový příznak, dva segmenty, požadované segmentové klíče, součet dnů a bodů a šipku ve štítku. Datumové porovnání je jen `to < from`, nikoli důkaz přesně předchozího dne. Jednozdrojová projekce porovnává pět polí, příznak a softwarový štítek; `days` přitom porovnává samo se sebou, takže neověřuje očekávaný počet dnů ani totožnost celého objektu. |
| G08 · 356–361 | Prázdný vstup: primary má být `None`, segmenty prázdné a text výsledného SQL má obsahovat softwarové tokeny `manual` a `mock`. Není to vykonaný dotaz nebo obecná klasifikace všech zdrojů. |
| G09 · 366–401 | Předání uvnitř dne: dva zdroje a segmenty, invarianty, hranice mimo půlnoc ve správném dni a v intervalu po 14:00 nejvýše do 14:05 vůči syntetickému dni přepnutí, zachování bodů. Poměr bodů obou zdrojů v tomto dni se pouze vypisuje. |
| G10 · 403–420 | Dva současné zdroje v jednodenním okně: jeden segment, jediný ponechaný zdroj `libre_api` a počet odpovídající jeho vstupním bodům. |
| G11 · 422–435 | Dvě přesně omezené části stejného zdroje s poddenní mezerou: jeden segment daného zdroje, invarianty, zachování bodů a stejné SQL texty jako bez segmentového omezení. |
| G12 · 437–450 | Stejná poddenní mezera následovaná jiným zdrojem: dva segmenty, předání na 60. dni, invarianty a počet všech vytvořených bodů. |
| G13 · 452–475 | Třídenní překryv při přechodu zdrojů: dva segmenty v pořadí, předání na 63. dni, invarianty, všechny body prvního zdroje, počet odhozených roven překryvovým bodům druhého a ponechaný počet druhého porovnán s výrazem `27 * 288`. Výraz se zde nevykonává jako nový numerický důkaz. |
| G14 · 477–484 | Text SQL pro přechod zdrojů obsahuje ` OR `, obsahuje `>=` a `<`, ale neobsahuje `<=`. Jde o textové hledání, nikoli úplnou strukturální validaci nebo důkaz výsledků dotazu. |

Vícezdrojová metadata kontrolují přítomnost klíčů `source`, `source_label`, `days`, `available` a `unit`; segmenty přítomnost `source`, `source_label`, `from`, `to`, `days` a `points`. Kontrola přítomnosti povoluje další pole. Jednozdrojová projekce výslovně očekává `source` rovné `libre_api`, `source_label` rovné `FreeStyle Libre 2+`, `available` rovné `True` a `unit` rovné `d`; pole `days` bere z téhož výsledku. Jde o softwarové štítky a návratové schéma, nikoli údaj o skutečném senzoru. Hodnoty vytištěné v diagnostice nejsou samy dalšími kontrolami.

## Význam výsledku a vazba na produkční reference

Kód při případném úplném běhu zaznamenává jen dosažené podmínky vůči konkrétním závislostem, hodinám a prostředí. Nula by nebyla nezávislým numerickým orákulem, potvrzením bezpečnosti SQL ani schválením klinické interpretace. V tomto stavu nebyl proveden ani takový běh: doloženo je čtení celého výše otisknutého souboru, všech jeho vlastních pomocníků a hlavního toku. Produkční odkazy v záhlaví mají svůj vlastní datovaný rozsah; tímto dokumentem se jejich těla znovu nepřejímají.
