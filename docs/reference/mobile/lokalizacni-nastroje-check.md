# Kontrola překladů a jejich použití

[Reference](../README.md) · [Vývojový postup](../../vyvoj/lokalizacni-nastroje.md) · [Původ textů a verzí](../../vyvoj/lokalizace-a-verzove-konstanty.md)

Celý zdroj `mobile/tool/l10n_check.py` je přečtený. Tato reference popisuje 9 vlastních funkcí včetně pojmenovaných vnořených funkcí. Používá původní inventurní identity; nástroje ani aplikace nebyly při dokumentaci spuštěny. Přesná deklarace níže je oddělena od vysvětlení a obsahuje jen hlavičku funkce.

<a id="symbol-0af04579d0d71168"></a>
## `err`

**ID:** `SYMBOL-0af04579d0d71168` · **Zdroj:** `mobile/tool/l10n_check.py:39–40`

```python
def err(m):
```

**Účel:** Přidá jednu diagnostickou chybu do sdíleného seznamu.

**Vstupy a typy:** m: zpráva libovolného typu přijatelného pro pozdější print.

**Výstup:** None.

**Postup:** errors.append(m).

**Souborové a jiné účinky:** Mění modulový seznam errors v paměti.

**Chyby a meze:** Žádné vlastní zachycení; text ani typ zprávy neověřuje.

**Volající a návaznosti:** load_arbs, check_arbs a main při nálezu.

**Čas a souběh:** Seznam se zde ani při vstupu main neresetuje; opakované volání v jednom procesu může zdědit staré chyby.

<a id="symbol-3aa1bdcb08235d15"></a>
## `load_arbs`

**ID:** `SYMBOL-3aa1bdcb08235d15` · **Zdroj:** `mobile/tool/l10n_check.py:43–52`

```python
def load_arbs():
```

**Účel:** Načte dostupné jazykové ARB a promění chybu čtení v diagnostiku.

**Vstupy a typy:** Pevné LOCALES cs/en/sk a složka odvozená od umístění skriptu.

**Výstup:** dict locale → dekódovaná hodnota; při chybě jazyka tento záznam nevloží.

**Postup:** Po jazycích otevře UTF-8 soubor a json.load s OrderedDict. Běžnou Exception uloží přes err a pokračuje.

**Souborové a jiné účinky:** Čtení souborů a doplnění errors při chybě.

**Chyby a meze:** Catch nerozliší IO, Unicode nebo JSON selhání. Úspěšné dekódování může vrátit i jiný tvar než objekt; duplicitní JSON klíče už se sloučí a jejich výskyty se nedochovají.

**Volající a návaznosti:** main checkeru; vlastní testovací volání nebylo v tomto běhu provedeno.

**Čas a souběh:** Synchronní čtení po jazycích bez společného snímku a souborového zámku.

<a id="symbol-f271ca69703795e9"></a>
## `check_arbs`

**ID:** `SYMBOL-f271ca69703795e9` · **Zdroj:** `mobile/tool/l10n_check.py:55–84`

```python
def check_arbs(arbs):
```

**Účel:** Porovná textové klíče a placeholderová metadata tří dekódovaných ARB.

**Vstupy a typy:** arbs: mapa se všemi třemi objekty; en je základ. Hodnoty textů a metadata mají odpovídat očekávaným mapám/řetězcům.

**Výstup:** sig: mapa textového klíče → seznam názvů placeholderů v pořadí metadat en; diagnostiky jdou do errors.

**Postup:** Vynechá klíče začínající @, porovná množiny s en a prvních deset rozdílů, následně kontroluje délku seznamu proti set. Pro každý anglický klíč porovná JSON placeholder metadat (sort_keys) cs/sk se šablonou en, ale jen když je cs/sk mají (RUN8 A11: gen-l10n bere metadata jen ze šablony), ověří regexem použité názvy v každém jazyce a vytvoří signaturu z en.

**Souborové a jiné účinky:** Pouze paměťový seznam chyb a návratová mapa; nic nezapisuje na disk.

**Chyby a meze:** Po OrderedDict dekódování kontrola počtu nemůže zjistit původní duplicitní JSON klíče. Neověřuje veškerá @metadata, typy String/int ani nepoužité placeholdery; jiný tvar objektu/metadata či neřetězcový text může vyhodit nezachycenou chybu. Porovnání JSON se sort_keys neporovnává původní pořadí placeholderů mezi jazyky.

**Volající a návaznosti:** main checkeru před průchodem Dart souborů.

**Čas a souběh:** Synchronní analýza dodaného snímku, bez kompilace a bez časové platnosti oproti pozdějším změnám souborů.

<a id="symbol-0fff22c5907d912a"></a>
## `dart_files`

**ID:** `SYMBOL-0fff22c5907d912a` · **Zdroj:** `mobile/tool/l10n_check.py:87–94`

```python
def dart_files():
```

**Účel:** Postupně poskytuje cesty Dart souborů pro statickou kontrolu.

**Vstupy a typy:** ROOT a podstromy lib a test.

**Výstup:** Generátor řetězcových cest končících přesně .dart.

**Postup:** os.walk projde oba podstromy; při kořeni přesně L10N přeskočí jeho soubory, jinak yieldne odpovídající názvy.

**Souborové a jiné účinky:** Čte adresářová metadata.

**Chyby a meze:** continue neodstraňuje podadresáře L10N z os.walk: případné vnořené složky mohou být navštíveny. Přípona je citlivá na velikost písmen a samotný helper neotevírá obsah.

**Volající a návaznosti:** main checkeru pro vlastní kontrolu i druhé sestavení textall.

**Čas a souběh:** Líný synchronní průchod; dva průchody nemusí při souběžné změně souborů vidět stejný seznam.

<a id="symbol-8f340d19397d94df"></a>
## `strip_comments`

**ID:** `SYMBOL-8f340d19397d94df` · **Zdroj:** `mobile/tool/l10n_check.py:97–134`

```python
def strip_comments(src):
```

**Účel:** Nahradí rozpoznané komentáře mezerami a ponechá řetězce pro další heuristiky.

**Vstupy a typy:** src: text Dart souboru.

**Výstup:** Nový text s přibližně zachovanými pozicemi a novými řádky.

**Postup:** Skenuje zleva. // do konce řádku a první /*…*/ nahradí mezerami; u bloků zachová nové řádky. Jednoduché a dvojité řetězce přeskočí s backslash, trojité hledá doslovným find. Ostatní znaky kopíruje.

**Souborové a jiné účinky:** Pouze alokace textu v paměti.

**Chyby a meze:** Není lexer Dartu: neřeší obecně vnořené blokové komentáře, raw řetězce, všechny escapované trojité uvozovky ani interpolovaný kód. Obsah řetězců zůstává a navazující regex jej může zaměnit za kód.

**Volající a návaznosti:** main checkeru před regexy a při tvorbě textall pro osiřelé klíče.

**Čas a souběh:** Synchronní indexový průchod; výsledná pozice je pomůcka diagnostiky, nikoli ověřená parserová mapa.

<a id="symbol-983e0f4db7fa76ad"></a>
## `count_args`

**ID:** `SYMBOL-983e0f4db7fa76ad` · **Zdroj:** `mobile/tool/l10n_check.py:137–170`

```python
def count_args(src, pos):
```

**Účel:** Odhadne počet argumentů v rozpoznaném volání.

**Vstupy a typy:** src a pos s předpokladem src[pos] == (.

**Výstup:** int: počet čárek na hloubce 1 plus poslední neprázdný argument.

**Postup:** Zvyšuje/snižuje jednu hloubku pro tři druhy závorek, přeskočí jednoduchý/dvojitý řetězec s backslash a počítá čárky jen na nejvyšší hloubce; koncová čárka nepřidá prázdný argument.

**Souborové a jiné účinky:** Žádné I/O nebo mutace zdroje.

**Chyby a meze:** Nevynucuje počáteční (, párování konkrétních závorek ani úplné ukončení. Generické úhlové závorky a všechny Dart konstrukce/řetězce nerozpozná; odhad není kontrola typů ani názvů parametrů.

**Volající a návaznosti:** main checkeru při známé lokalizační metodě se závorkou.

**Čas a souběh:** Synchronní průchod od pos do konce rozpoznaného volání nebo zdroje; bez limitu délky.

<a id="symbol-79c47d0f58f9687f"></a>
## `inside_const`

**ID:** `SYMBOL-79c47d0f58f9687f` · **Zdroj:** `mobile/tool/l10n_check.py:176–198`

```python
def inside_const(src, pos):
```

**Účel:** Odhadne, zda lokalizační použití leží v const výrazu.

**Vstupy a typy:** src zbavený rozpoznaných komentářů a pos přístupu k lokalizaci.

**Výstup:** bool.

**Postup:** Projde znaky zpět, počítá uzavřené/otevřené závorky. U nezanořené { hledá const v předchozích nejvýše 40 znacích a hned končí; u ostatních otevření používá CONST_OPEN_RE v nejvýše 120 znacích. Na středníku při nulové hloubce vrátí false.

**Souborové a jiné účinky:** Pouze čtení paměťového textu.

**Chyby a meze:** Nejde o sémantickou const analýzu. Nerozlišuje závorky v řetězcích ani všechny implicitně const kontexty; konečný lookback a návrat u { mohou vést k mylnému nálezu nebo přehlédnutí.

**Volající a návaznosti:** main checkeru pro každý rozpoznaný známý klíč.

**Čas a souběh:** Zpětná synchronní heuristika, ne Dart kompilátor; žádný globální strom výrazů.

<a id="symbol-24c16be14e016395"></a>
## `main`

**ID:** `SYMBOL-24c16be14e016395` · **Zdroj:** `mobile/tool/l10n_check.py:227–326`

```python
def main():
```

**Účel:** Spojí kontroly ARB, generovaného textu a odhadovaného použití lokalizací v Dartu.

**Vstupy a typy:** Modulové cesty, sys.argv s volitelným --with-batches, tři ARB, lib/test a aktuální čtyři generované soubory.

**Výstup:** Vypíše souhrny a přes report ukončí proces 0/1 podle errors.

**Postup:** Načte ARB; při neúplné trojici report a konec. Sestaví sig, volitelně přes setdefault přidá klíče dávek. Spustí l10n_gen.py --check a při nenulovém exit uloží jeho stdout. V každém Dart souboru heuristicky ověří import, známé instance, getter/metodu, počet argumentů a const. Druhým čtením odvodí osiřelé názvy z tečkových přístupů, spočítá doslovné TODO l10n v lib a reportuje.

**Souborové a jiné účinky:** Čte soubory, spouští podproces Python generátoru v jeho kontrolním režimu a mění paměťové diagnostiky. Vlastní checker žádný ARB nebo Dart soubor nezapisuje.

**Chyby a meze:** --with-batches nemění ARB vstup generátoru a neověří konflikt přes setdefault. Import se hledá v raw textu, použití v textu po strip_comments. Regexová proměnná nemusí být skutečně AppLocalizations; jiné způsoby přístupu lze minout. Osiřelé klíče a TODO samy nepřidávají err. stderr neúspěšného generátoru se do diagnostiky nepřipojí. Mnoho IO/typových chyb mimo lokální catch ukončí běžnou výjimkou.

**Současný kód** (HEAD `c11ab06b7`): Neznámý klíč u proměnné, kterou soubor deklaruje i jako jiný typ (`promenne_jinych_typu`), je jen varování. Metoda předaná jako hodnota (tear-off, `je_tear_off`) se nehlásí jako chybějící volání (RUN8 A11).

**Volající a návaznosti:** Vlastní __main__; vývojářské ruční volání. Z přečteného CI nevyplývá přímý krok pro tento Python checker.

**Čas a souběh:** Synchronní souborové průchody a čekání na subprocess bez vlastního timeoutu. errors/warnings se při vstupu nemažou; nejde o atomický snímek celého projektu.

<a id="symbol-55de0b3798132979"></a>
## `report`

**ID:** `SYMBOL-55de0b3798132979` · **Zdroj:** `mobile/tool/l10n_check.py:329–335`

```python
def report():
```

**Účel:** Vypíše shromážděné diagnostiky a zvolí exit procesu.

**Vstupy a typy:** Modulové warnings a errors.

**Výstup:** SystemExit(1), pokud errors neprázdné, jinak SystemExit(0).

**Postup:** Vypíše varování, pak chyby a počet; zavolá sys.exit podle pravdivosti errors.

**Souborové a jiné účinky:** Zápis na stdout a ukončení procesu.

**Chyby a meze:** Varování sama nedávají neúspěšný exit. Současný zdroj warnings nikde neplní; výjimky tisku se zde nechytají.

**Volající a návaznosti:** main checkeru po neúplném načtení i na konci běžného průchodu.

**Čas a souběh:** Okamžité ukončení; nevrací normální souhrnný objekt a seznamy nečistí.

## Související vlastní nástroje

[Přidávání](lokalizacni-nastroje-add.md) · [Checker](lokalizacni-nastroje-check.md) · [Generátor](lokalizacni-nastroje-gen.md)

## Modulové hodnoty a regexové vazby

Tyto položky jsou související data, nikoli další raw funkce.

| Položka | Přesná deklarace | Význam |
|---|---|---|
| `HERE` | `HERE = os.path.dirname(os.path.abspath(__file__))` | Složka helperu. |
| `ROOT` | `ROOT = os.path.normpath(os.path.join(HERE, '..'))` | Složka mobile odvozená od HERE. |
| `L10N` | `L10N = os.path.join(ROOT, 'lib', 'l10n')` | ROOT/lib/l10n pro načtení ARB a přesné přeskočení jeho kořene. |
| `LOCALES` | `LOCALES = ['cs', 'en', 'sk']` | Tři očekávané jazyky cs/en/sk. |
| `IMPORT_RE` | `IMPORT_RE = re.compile(r"import\s+'(package:mobile/l10n/app_localizations\.dart\|[./]*l10n/app_localizations\.dart\|app_localizations\.dart)'")` | Vybrané importové cesty k app_localizations.dart v jednoduchých uvozovkách. |
| `PH_RE` | `PH_RE = re.compile(r'\{\s*([A-Za-z_][A-Za-z0-9_]*)\s*[,}]')` | Stejný omezený vzor použití placeholderů jako v přidávači. |
| `errors` | `errors = []` | Sdílený mutable seznam chyb; main jej nemaže. |
| `warnings` | `warnings = []` | Sdílený seznam pro report; současný zdroj do něj nic nepřidává. |
| `CONST_OPEN_RE` | `CONST_OPEN_RE = re.compile(r'const\s+(?:<[^>]*>\s*)?(?:[A-Z][\w.]*\s*(?:<[^>]*>)?\s*)?$')` | Vzory pro omezený zpětný odhad const, nikoli parser výrazů. |
