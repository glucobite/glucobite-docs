# Reference doplnění běhových závislostí

[Technické souvislosti](../../technika/brana-behovych-zavislosti.md) · [Příprava bran](priprava-bran.md) · [Provoz](../../provoz/plna-brana.md)

Devět Python funkcí a jeden shellový koordinátor jsou popsané podle aktuálních těl. Parser dokládá jen strukturu; žádný import helperu, pip, Docker ani brána se tímto přezkumem nevykonaly.

<a id="symbol-ac439c8cdac8d9b5"></a>
## _varuj

`SYMBOL-ac439c8cdac8d9b5` · `docker/brana_zavislosti.py:51`

```python
_varuj(text: str) -> None
```

**Účel:** Vypíše vysvětlení neporovnatelného či přeskočeného požadavku.

**Vstupy:** Text zprávy.

**Výstup:** None; jeden řádek na stderr s prefixem brana_zavislosti.

**Postup:** Sestaví f-string a předá print s file=sys.stderr.

**Účinky:** Zapisuje diagnostický proud, nemění seznam požadavků ani návratový kód procesu.

**Chyby a meze:** Výjimka výstupního proudu nemá místní catch; varování samo neznamená nenulový exit.

**Skutečné vazby:** nesplnene při ignorovaných volbách/URL a neznámém porovnání; main při chybných argumentech nebo čtení souboru.

**Čas a souběh:** Synchronní, bez cache, času, sítě a instalace.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-e1122445c2cf4689"></a>
## normalizuj

`SYMBOL-e1122445c2cf4689` · `docker/brana_zavislosti.py:55`

```python
normalizuj(jmeno: str) -> str
```

**Účel:** Sjednotí zápis jména distribuce pro lookup metadat.

**Vstupy:** Řetězec jména balíku.

**Výstup:** Nový řetězec s malými písmeny a sjednocenými oddělovači.

**Postup:** Regex nahradí každý běh znaků -, _ a . jedním -; potom lower.

**Účinky:** Nevykonává import balíku ani instalaci.

**Chyby a meze:** Sama neověřuje platný začátek/konec jména a netrimuje; vstupní regex požadavku má odlišnou roli.

**Skutečné vazby:** nainstalovane a nesplnene; odpovídá popsanému pravidlu normalizace PyPA.

**Čas a souběh:** Deterministická transformace bez vnějšího stavu.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-2c6ce76f160221ac"></a>
## _klic

`SYMBOL-2c6ce76f160221ac` · `docker/brana_zavislosti.py:60`

```python
_klic(verze: str)
```

**Účel:** Převádí rozpoznanou verzi na vlastní porovnávací klíč.

**Vstupy:** Řetězec verze.

**Výstup:** Tuple release/pre/post/dev nebo None, pokud vlastní regex verzi nerozpozná.

**Postup:** Trim a lower; release na int a odříznout koncové nuly do alespoň jedné části. Předverze mají pořadí a/b/rc, samostatný dev je před nimi; post/dev mají vlastní tuple. Lokální přípona se v klíči neuchová.

**Účinky:** Jen paměťový výsledek.

**Chyby a meze:** Nepodporuje epoch N! ani celý standard verzí. Regex má vlastní omezení lokálních přípon; netvrdit úplnou shodu s packaging.Version.

**Skutečné vazby:** splnuje pro všechny větve kromě === a wildcard ==/!=.

**Čas a souběh:** Synchronní bez prostředí; Python tuple určuje skutečné porovnání.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-37a2d7b81919a3c8"></a>
## _rel

`SYMBOL-37a2d7b81919a3c8` · `docker/brana_zavislosti.py:81`

```python
_rel(verze: str) -> list[int] | None
```

**Účel:** Vrátí samotné číselné release segmenty pro prefixové porovnání.

**Vstupy:** Řetězec verze.

**Výstup:** List int v původním počtu segmentů nebo None.

**Postup:** Použije stejný regex jako _klic, ale koncové nulové segmenty zachová.

**Účinky:** Žádné vnější účinky.

**Chyby a meze:** Neznámý formát vrátí None; není parser libovolné distribuční verze.

**Skutečné vazby:** _prefix_shoda a splnuje pro kompatibilní ~=.

**Čas a souběh:** Synchronní; počet segmentů je významný pro šířku prefixu.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-e41411455ad0c6c0"></a>
## _prefix_shoda

`SYMBOL-e41411455ad0c6c0` · `docker/brana_zavislosti.py:86`

```python
_prefix_shoda(nainst: str, vzor: str) -> bool | None
```

**Účel:** Porovná release prefix instalované verze s číselným vzorem.

**Vstupy:** Instalovaná verze a vzor bez koncového .*.

**Výstup:** True/False při rozpoznaných verzích; jinak None.

**Postup:** Získá oba release seznamy, instalovaný doplní nulami do délky vzoru a porovná počáteční segmenty.

**Účinky:** Jen nový seznam a bool.

**Chyby a meze:** Sama neposuzuje pravidla výběru předverzí; prefix není obecná validace balíku.

**Skutečné vazby:** splnuje pro wildcard ==/!= a pro prefixovou část ~=.

**Čas a souběh:** Deterministická aritmetika nad segmenty, bez metadat distribucí.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-5f95d255d1868106"></a>
## splnuje

`SYMBOL-5f95d255d1868106` · `docker/brana_zavislosti.py:95`

```python
splnuje(nainst: str, op: str, cil: str) -> bool | None
```

**Účel:** Vyhodnotí jeden vlastní verzový specifikátor proti jedné instalované verzi.

**Vstupy:** Instalovaná verze, operátor a cílový řetězec.

**Výstup:** Bool nebo None jako neznámý výsledek.

**Postup:** === porovná trimované řetězce. Wildcard ==/!= používá release prefix. Jinak vytvoří klíče; ~= vyžaduje alespoň dva cílové segmenty, spodní mez a prefix bez posledního segmentu. Ostatní operátory použijí porovnání tuple.

**Účinky:** Žádná instalace, import nebo změna prostředí.

**Chyby a meze:** Přímý neznámý operátor může skončit KeyError, produkční _SPEC mu předchází. Nejde o resolver ani úplný PEP 440 kontrakt.

**Skutečné vazby:** nesplnene pro každý čárkou oddělený díl požadavku.

**Čas a souběh:** Synchronní; první nesplněný nebo neznámý díl ukončuje zpracování řádku v calleru.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-882f8004330c8eda"></a>
## nainstalovane

`SYMBOL-882f8004330c8eda` · `docker/brana_zavislosti.py:120`

```python
nainstalovane(cesty: list[str] | None=None) -> dict[str, str]
```

**Účel:** Získá první nalezenou verzi každé distribuce v zadaných cestách.

**Vstupy:** Volitelné cesty; None znamená aktuální sys.path.

**Výstup:** Dict normalizované jméno → verze z distribučních metadat.

**Postup:** importlib.metadata.distributions dostane kopii seznamu cest; položky bez Name přeskočí, setdefault zachová první normalizovanou shodu.

**Účinky:** Čte metadata distribucí, pokud se skutečně vykoná; při dokumentování se nevolala.

**Chyby a meze:** Metadata nejsou důkazem úspěšného importu a funkčnosti modulu. Výjimky provideru metadat nemají místní catch.

**Skutečné vazby:** nesplnene jednou před průchodem požadavků.

**Čas a souběh:** Čerstvý snímek při každém volání, bez cache a bez zamykání prostředí.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-bda4de95556855b9"></a>
## nesplnene

`SYMBOL-bda4de95556855b9` · `docker/brana_zavislosti.py:132`

```python
nesplnene(radky, cesty: list[str] | None=None) -> list[str]
```

**Účel:** Sestaví pořadový seznam požadavků, které tato kontrola nepovažuje za splněné.

**Vstupy:** Řádky requirements a volitelné cesty distribučních metadat.

**Výstup:** List původních očištěných řádků; chybějící nebo neznámé podmínky se neberou jako splněné.

**Postup:** Jednou načte metadata. Odstraní komentář od # na začátku či po whitespace a trim. Prázdné řádky přeskočí; volby a URL varují a ignorují se. Marker za ; ponechá pro výstup, ale při vlastním porovnání jej odřízne. Extras neověřuje. Neznámý řádek nebo chybějící distribuci vrátí; jinak AND všech neprázdných specifikátorů s časným odchodem.

**Účinky:** Může číst distribuční metadata a psát stderr; neinstaluje. Pořadí i opakované řádky zachová.

**Chyby a meze:** Neřeší tranzitivní graf, extras ani pravdivost markerů. Neaktivní marker u chybějící distribuce proto může zůstat nesplněný i po pip kroku, který jej vynechá. Neznámá verze se vrací v seznamu.

**Skutečné vazby:** main tiskne řádky; společná shellová příprava je předává pip a znovu žádá prázdný seznam.

**Čas a souběh:** Snímek metadat vznikne před smyčkou; změny prostředí během ní se znovu nenačtou.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-2210f35d89017259"></a>
## main

`SYMBOL-2210f35d89017259` · `docker/brana_zavislosti.py:173`

```python
main(argv: list[str]) -> int
```

**Účel:** Převede jeden nebo více requirements souborů na seznam chybějících řádků pro shellovou přípravu.

**Vstupy:** argv s názvem programu a alespoň jednou cestou requirements (shell předává `requirements.txt` a `requirements-serving.txt`).

**Výstup:** Int 0 po vypsání seznamu, nebo 2 bez cesty v argumentech či při OSError čtení kteréhokoli souboru.

**Postup:** Ověří len(argv)>=2; načte UTF8 a splitlines všech souborů za sebou; vypíše položky nesplnene, každou jen jednou (množina vypsane), a vrátí 0. __main__ předá int do sys.exit.

**Účinky:** Čtení zadaných souborů, metadata distribucí a stdout/stderr.

**Chyby a meze:** Nenulový seznam není exit chyba. UnicodeDecodeError a jiné než zachycené OSError mohou propagovat. Nic neinstaluje.

**Skutečné vazby:** __main__ této knihovny; docker/_brana-spolecne.sh ji spouští v kopii se stejným prefixem prostředí jako testy.

**Čas a souběh:** Synchronní proces; další kroky a opakovanou kontrolu řídí shell.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

<a id="symbol-ac72f55e438736d1"></a>
## brana_doinstaluj_bezove_zavislosti

`SYMBOL-ac72f55e438736d1` · `docker/_brana-spolecne.sh:152`

```bash
brana_doinstaluj_bezove_zavislosti() {
```

**Účel:** Doplní nesplněné přímé běhové závislosti do dočasné kopie testované aplikace.

**Vstupy:** SRC/SRCB, jméno běžícího kontejneru, jeho Python a requirements.txt i requirements-serving.txt z kopie; prefix brana_env.

**Výstup:** Bez seznamu návrat 0; po doplnění požaduje prázdný nový seznam, jinak explicitní exit 2.

**Postup:** Zkontroluje přítomnost helperu, načte seznam přes docker exec. Při neprázdném seznamu vytvoří požadavkový soubor, pip --target do .brana-zavislosti s --no-deps, zpřístupní práva a vyčistí bytecode. Pak znovu spustí helper se stejným PYTHONPATH.

**Účinky:** Při skutečném běhu zapisuje do kopie, spouští pip a může použít síť. Tato dokumentace helper nevykonala.

**Chyby a meze:** Není samostatný čistý image ani úplný resolver. Pip chyby závisí na set-e calleru. Vývojové balíky nadále instaluje jiný helper do systémového prostředí; tato větev to neodvolá.

**Skutečné vazby:** run-full-gate.sh i run-k2-gate.sh po ověření kopie a před poštovní pojistkou.

**Čas a souběh:** Sériová příprava; dočasná složka zanikne při další obnově kopie. Převzetí staré zelené potvrzenky plné brány ji může celé přeskočit.

[Modul a pravidlo](../../technika/brana-behovych-zavislosti.md#calc-gate-requirement-check).

**Současný kód** (HEAD `b035f4456`): Helper porovnává s kontejnerem oba soubory, které instaluje Dockerfile (`requirements.txt` a `requirements-serving.txt`; Run6, 3. 11. 2026). Chybí-li `requirements-serving.txt` v kopii, skončí STOP s `exit 2`.
