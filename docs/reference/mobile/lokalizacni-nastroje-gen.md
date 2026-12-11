# Vlastní generátor lokalizací

[Reference](../README.md) · [Vývojový postup](../../vyvoj/lokalizacni-nastroje.md) · [Původ textů a verzí](../../vyvoj/lokalizace-a-verzove-konstanty.md)

Celý zdroj `mobile/tool/l10n_gen.py` je přečtený. Tato reference popisuje 13 vlastních funkcí včetně pojmenovaných vnořených funkcí. Používá původní inventurní identity; nástroje ani aplikace nebyly při dokumentaci spuštěny. Přesná deklarace níže je oddělena od vysvětlení a obsahuje jen hlavičku funkce.

<a id="symbol-7771ad6795c3028a"></a>
## `load`

**ID:** `SYMBOL-7771ad6795c3028a` · **Zdroj:** `mobile/tool/l10n_gen.py:36–38`

```python
def load(loc):
```

**Účel:** Načte jeden ARB pro generování.

**Vstupy a typy:** loc a pevná složka L10N.

**Výstup:** Dekódovaný JSON s OrderedDict pro objekty.

**Postup:** Otevře app_{loc}.arb v UTF-8 a vrátí json.load s object_pairs_hook.

**Souborové a jiné účinky:** Čtení souboru bez zápisu.

**Chyby a meze:** IO/Unicode/JSON chyby propagují; neověřuje, že vrchol je mapa. Duplicitní klíče se sloučí bez vlastní diagnostiky.

**Volající a návaznosti:** main generátoru pro cs/en/sk.

**Čas a souběh:** Synchronní čtení; generátor nebere společný souborový zámek.

<a id="symbol-688d1f59902309e5"></a>
## `esc_plain`

**ID:** `SYMBOL-688d1f59902309e5` · **Zdroj:** `mobile/tool/l10n_gen.py:42–45`

```python
def esc_plain(text):
```

**Účel:** Připraví prostý text pro jednoduché uvozovky generovaného Dart řetězce.

**Vstupy a typy:** text: řetězec.

**Výstup:** Řetězec s nahrazenými backslash, apostrofem, dvojitou uvozovkou, LF a dolarem.

**Postup:** V pevném pořadí provede pět replace, aby se nově vložené backslash zbytečně neescapovaly znovu.

**Souborové a jiné účinky:** Pouze tvorba textu v paměti.

**Chyby a meze:** Neparsuje ICU quoting a neověřuje všechny řídicí znaky nebo úplnou jazykovou platnost Dartu; neřetězec vyhodí AttributeError.

**Volající a návaznosti:** interp pro uzly text.

**Čas a souběh:** Synchronní čistá transformace bez locale nebo hodin.

<a id="symbol-cb6fb3b353b5dbf1"></a>
## `esc_doc`

**ID:** `SYMBOL-cb6fb3b353b5dbf1` · **Zdroj:** `mobile/tool/l10n_gen.py:48–51`

```python
def esc_doc(text):
```

**Účel:** Připraví text zprávy pro generovaný dokumentační komentář.

**Vstupy a typy:** text: anglická zdrojová zpráva.

**Výstup:** Escapovaný text pro vložení do komentáře.

**Postup:** Nahradí backslash, oba druhy uvozovek a LF; dolar na rozdíl od esc_plain nemění.

**Souborové a jiné účinky:** Pouze paměťový text.

**Chyby a meze:** Není obecný sanitizátor popisu: meta description gen_abstract vkládá přímo a tato funkce jej nezpracovává. Neřetězec selže.

**Volající a návaznosti:** gen_abstract pro citovanou anglickou zprávu.

**Čas a souběh:** Synchronní čistá transformace.

<a id="symbol-daa7aff45ea8eb14"></a>
## `dart_len`

**ID:** `SYMBOL-daa7aff45ea8eb14` · **Zdroj:** `mobile/tool/l10n_gen.py:54–56`

```python
def dart_len(line):
```

**Účel:** Spočítá počet UTF-16 jednotek textového řádku.

**Vstupy a typy:** line: Python str.

**Výstup:** int: polovina délky utf-16-le bajtů.

**Postup:** Encode utf-16-le a len // 2; znaky mimo BMP tak mají dvě jednotky.

**Souborové a jiné účinky:** Alokace dočasných bajtů.

**Chyby a meze:** Není měření zobrazených znaků nebo všech pravidel dart format; osamocený surrogate může při encode vyhodit UnicodeEncodeError. Ostatní šířkové větve stále často používají Python len.

**Volající a návaznosti:** gen_impl pouze při zalamování jednotlivých větví pluralu.

**Čas a souběh:** Synchronní čistý výpočet; žádný formatter nebyl v dokumentaci spuštěn.

<a id="symbol-b416af51a2e950c7"></a>
## `parse_message`

**ID:** `SYMBOL-b416af51a2e950c7` · **Zdroj:** `mobile/tool/l10n_gen.py:63–133`

```python
def parse_message(msg, placeholders, key):
```

**Účel:** Rozebere vlastní podporovanou podmnožinu zprávy na texty, placeholdery a plurály.

**Vstupy a typy:** msg: text; placeholders: mapa známých jmen; key: jméno pro diagnostiku.

**Výstup:** Seznam uzlů (text,str), (ph,name), (plural,name,list případů).

**Postup:** Vytvoří společný pos a dvě vnořené funkce; parse_seq(False) projde celý text a pro { volá parse_arg. Uzly vrátí beze změny pořadí.

**Souborové a jiné účinky:** Pouze paměťový strom; nic neimportuje z aplikace ani nepřekládá Darty.

**Chyby a meze:** Není plný ICU parser: apostrofové quoting a # nezpracovává obecně. Neúplný vstup může skončit IndexError/assert. Chybějící či duplicitní pluralové větve zde neověřuje; podporovaná syntax není důkaz obecné ekvivalence Intl.

**Volající a návaznosti:** gen_impl pro každou zprávu každého jazyka.

**Čas a souběh:** Rekurzivní synchronní parser se společným pos; vnořený plural je po rozebrání odmítnut, neexistuje vlastní limit hloubky/velikosti vstupu.

<a id="symbol-6e11b0027841cb69"></a>
## `parse_message.parse_seq`

**ID:** `SYMBOL-6e11b0027841cb69` · **Zdroj:** `mobile/tool/l10n_gen.py:68–88`

```python
def parse_seq(end_on_brace):
```

**Účel:** Přečte posloupnost textu a argumentů do konce nebo před uzavírací složenou závorku.

**Vstupy a typy:** end_on_brace: bool; zachycené msg, key, pos a parse_arg.

**Výstup:** Seznam uzlů; při end_on_brace ponechá } nespotřebovanou volajícímu.

**Postup:** Hromadí obyčejné znaky do buf, před { je vypustí jako text a přidá parse_arg. } na vnořené úrovni pouze ukončí smyčku, na vrchní vyhodí SystemExit. Na konci vypustí buffer.

**Souborové a jiné účinky:** Posouvá pouze zachycený index pos a tvoří uzly.

**Chyby a meze:** Konec řetězce ve vnořené větvi sám nehlásí jako chybějící }; následný parse_arg může při kontrole indexovat za konec. Speciální quoting nezná.

**Volající a návaznosti:** parse_message na vrchní úrovni a parse_arg pro těla větví pluralu.

**Čas a souběh:** Synchronní vzájemná rekurze s parse_arg; není callback z běhového UI.

<a id="symbol-42098fb02de9530e"></a>
## `parse_message.parse_arg`

**ID:** `SYMBOL-42098fb02de9530e` · **Zdroj:** `mobile/tool/l10n_gen.py:90–130`

```python
def parse_arg():
```

**Účel:** Rozebere jeden placeholder nebo pluralový argument.

**Vstupy a typy:** Zachycený pos na {, msg, metadata a key; při plurálu volá parse_seq(True).

**Výstup:** Uzel ph nebo plural s pořadím pojmenovaných větví.

**Postup:** Po assert přeskočí { a načte jméno regexem. Prostý } vyžaduje metadata. Jinak přijme pouze , plural, a větve =0/=1/=2/zero/one/two/few/many/other; přesná čísla převede na zero/one/two. Každé tělo rozebere, vnitřní plural odmítne, ověří závorku a posune pos.

**Souborové a jiné účinky:** Změna společného indexu a tvorba seznamu případů.

**Chyby a meze:** Některé chyby dávají SystemExit, useknutý vstup IndexError/assert. Nevyžaduje other, unikátní větev ani int typ řídicího placeholderu. Jméno řídicího pluralu zde neověří proti metadatům; provede to až gen_impl. Po =1 a one může vzniknout stejný emitovaný název dvakrát.

**Volající a návaznosti:** parse_seq při znaku {.

**Čas a souběh:** Synchronní parser; pořadí větví ukládá, ale jejich pozdější emitování gen_impl obrací.

<a id="symbol-7959e89bc654d182"></a>
## `interp`

**ID:** `SYMBOL-7959e89bc654d182` · **Zdroj:** `mobile/tool/l10n_gen.py:136–158`

```python
def interp(nodes):
```

**Účel:** Převede textové a parametrické uzly do obsahu Dart interpolovaného řetězce.

**Vstupy a typy:** nodes: text/ph/plural_ref uzly.

**Výstup:** Jeden řetězec bez vnějších uvozovek.

**Postup:** Text escapuje esc_plain. Pro placeholder či plural_ref použije ${name}, pokud další text začíná ASCII písmenem/číslicí/podtržítkem; jinak $name. Přímý plural uzel odmítne AssertionError.

**Souborové a jiné účinky:** Pouze paměťový text.

**Chyby a meze:** Větev next plural_ref and False je nedosažitelná. Samotný interp nekontroluje známá jména ani typy; sousední interpolace a Unicode hranice nejsou úplný Dart lexer.

**Volající a návaznosti:** gen_impl pro těla pluralových větví a pro celý návratový řetězec po nahrazení plural uzlů odkazy.

**Čas a souběh:** Synchronní průchod dopředu, bez jazykového výběru pluralu.

<a id="symbol-57d0447278e35f28"></a>
## `signature_lines`

**ID:** `SYMBOL-57d0447278e35f28` · **Zdroj:** `mobile/tool/l10n_gen.py:162–192`

```python
def signature_lines(name, params, tail):
```

**Účel:** Sestaví a podle vlastních šířkových pravidel zalomí Dart deklaraci metody.

**Vstupy a typy:** name, params: dvojice (jméno,typ) v požadovaném pořadí; tail je například ; nebo mezera a {.

**Výstup:** List[str] jednotlivých řádků s odsazením.

**Postup:** Nejprve zkusí celý String name(params) do WIDTH. Pak zkusí všechny parametry na druhém řádku. Jinak přidává parametry zleva a přetékající další položku přesune s odsazením; poslední uzavírá ) a tail.

**Souborové a jiné účinky:** Pouze konstrukce textu.

**Chyby a meze:** Používá Python len, nikoli dart_len. Velmi dlouhý parametr nebo jméno nemá obecnou garanci limitu 80; neověřuje validitu typů/jmen a není skutečný dart format.

**Volající a návaznosti:** gen_abstract pro abstraktní metody a gen_impl pro implementace s parametry.

**Čas a souběh:** Synchronní deterministická heuristika pro dané vstupy a WIDTH.

<a id="symbol-727ce46b8957a05c"></a>
## `placeholders_of`

**ID:** `SYMBOL-727ce46b8957a05c` · **Zdroj:** `mobile/tool/l10n_gen.py:195–204`

```python
def placeholders_of(meta_entry):
```

**Účel:** Načte podporované placeholderové typy z metadat en.

**Vstupy a typy:** meta_entry: mapa nebo falsy hodnota; placeholders má být mapa jmen na objekty s type.

**Výstup:** OrderedDict jméno → String/int v pořadí vstupu.

**Postup:** Z metadat nebo prázdné mapy projde placeholders; chybějící type chápe jako Object a odmítne. Povolí pouze String/int a u každého placeholder objektu pouze klíč type.

**Souborové a jiné účinky:** Pouze paměťová mapa.

**Chyby a meze:** Nepodporovaný typ nebo další parametr metadata vyvolá SystemExit. Jména samostatně nevaliduje; nesprávný tvar hodnot může dát AttributeError/TypeError. Neověřuje metadata ostatních jazyků; jejich srovnání řeší checker.

**Volající a návaznosti:** gen_abstract a gen_impl vždy s metadaty anglické šablony.

**Čas a souběh:** Synchronní převzetí pořadí; pořadí má vliv na pozice parametrů generované metody.

<a id="symbol-4d758e3062e81ad5"></a>
## `gen_abstract`

**ID:** `SYMBOL-4d758e3062e81ad5` · **Zdroj:** `mobile/tool/l10n_gen.py:207–228`

```python
def gen_abstract(tmpl, header, footer):
```

**Účel:** Sestaví abstraktní AppLocalizations zprávy mezi převzatou hlavičkou a patičkou.

**Vstupy a typy:** tmpl: OrderedDict anglického ARB; header/footer převzaté main ze současného app_localizations.dart.

**Výstup:** Celý obsah abstraktního Dart souboru jako str.

**Postup:** Přeskočí @ klíče; vezme description a placeholders, přidá dokumentační řádky s anglickým textem, potom parametrickou metodu přes signature_lines nebo getter. Odstraní poslední prázdný řádek a připojí footer.

**Souborové a jiné účinky:** Pouze vrací text; na disk zapisuje až main.

**Chyby a meze:** Nepodporovaná metadata propagují SystemExit, neřetězcový text selže v esc_doc. description se vkládá přímo; název klíče zde není validován jako Dart identifikátor. Bez správného header/footer nevzniká samostatně ověřený rámec třídy.

**Volající a návaznosti:** main generátoru před vytvářením jazykových implementací.

**Čas a souběh:** Pořadí anglického objektu určuje pořadí deklarací; bez locale přepočtu a bez formatteru.

<a id="symbol-9efee851866c1b4d"></a>
## `gen_impl`

**ID:** `SYMBOL-9efee851866c1b4d` · **Zdroj:** `mobile/tool/l10n_gen.py:231–295`

```python
def gen_impl(loc, arb, tmpl):
```

**Účel:** Sestaví jazykovou třídu s gettery, metodami a voláními Intl.pluralLogic.

**Vstupy a typy:** loc z cs/en/sk, arb daného jazyka, tmpl en určující klíče a metadata.

**Výstup:** Celý text jednoho app_localizations_{loc}.dart.

**Postup:** Připraví importy a třídu, pro každý textový klíč en vyžádá překlad a rozebere jej. Bez metadat povolí jen text a vytvoří getter. Jinak sestaví podpis; pro každý vrchní plural vytvoří _tempN, větve emituje v opačném pořadí, šířku této větve měří dart_len. Plural uzly nahradí plural_ref a vrátí interpolovaný řetězec.

**Souborové a jiné účinky:** Pouze alokace výsledného zdroje; samotná funkce nezapisuje soubor ani nevolá intl.

**Chyby a meze:** Chybějící klíč, neznámý řídicí placeholder a nepodporované uzly/metadatové typy selžou. Parser neověří povinnou či duplicitní pluralovou větev a String řídicí parametr, takže syntaktický průchod Pythonem není důkaz přeložitelného Dartu. Jazykový výběr provede až pozdější běh intl.

**Volající a návaznosti:** main generátoru pro cs, en, sk; výstupy jsou až následně porovnávány či zapisovány.

**Čas a souběh:** Deterministická tvorba podle pořadí en a větví; samo nevykonává léčebný výpočet ani formátování skutečným Dart formatterem.

<a id="symbol-4d3c9ea068e6d560"></a>
## `main`

**ID:** `SYMBOL-4d3c9ea068e6d560` · **Zdroj:** `mobile/tool/l10n_gen.py:298–332`

```python
def main():
```

**Účel:** Načte ARB, připraví čtyři texty a porovná je nebo postupně zapíše.

**Vstupy a typy:** sys.argv s případným --check; tři ARB, současný app_localizations.dart s doslovnými markery a všechny čtyři stávající Dart soubory.

**Výstup:** Při --check vypíše rozdíly a SystemExit(1), pokud nějaký je; jinak doběhne s implicitním None/exit0. Běžná cesta hlásí zapsané soubory.

**Postup:** Načte tři ARB a porovná textové klíče s en. V současném abstraktním souboru najde první řádek se dvěma mezerami a /// za markerem supportedLocales; header ponechá od úplného začátku souboru až před tento řádek. Footer ponechá od přesného markeru } následovaného dvěma LF a class _AppLocalizationsDelegate až do konce. Před zápisy připraví abstraktní a tři implementační obsahy. Potom každý existující soubor čte, porovnává a pouze při rozdílu buď vypíše ROZDÍL, nebo jej přepíše s LF; vypíše počty.

**Souborové a jiné účinky:** Čte ARB a generované zdroje. --check nezapisuje; běžná cesta přepisuje pouze odlišné čtyři cíle, po jednom.

**Chyby a meze:** IO/Unicode/JSON/Index/metadata/parser chyby nemají obecný catch. Chybějící přesný marker vyvolá ValueError; chybějící cílový soubor nedovytvoří, protože jej nejdříve otevírá ke čtení. Porovnání po textovém čtení není nutně bajtová kontrola konců řádků.

**Volající a návaznosti:** Vlastní __main__, l10n_add přes subprocess bez přepínače a l10n_check přes subprocess s --check. Přečtené CI používá flutter pub get/analyze/test, tyto Python helpery přímo nevolá.

**Čas a souběh:** Všechny výsledné texty připraví před prvním zápisem, ale následná IO fáze není atomická napříč soubory. Změna původních ARB/hlavičky během běhu není uzamčena; žádný rollback ani vlastní timeout.

## Související vlastní nástroje

[Přidávání](lokalizacni-nastroje-add.md) · [Checker](lokalizacni-nastroje-check.md) · [Generátor](lokalizacni-nastroje-gen.md)

## Modulové hodnoty a regexové vazby

Tyto položky jsou související data, nikoli další raw funkce.

| Položka | Přesná deklarace | Význam |
|---|---|---|
| `HERE` | `HERE = os.path.dirname(os.path.abspath(__file__))` | Složka generátoru. |
| `L10N` | `L10N = os.path.normpath(os.path.join(HERE, '..', 'lib', 'l10n'))` | Složka tří ARB a čtyř generovaných souborů. |
| `TEMPLATE` | `TEMPLATE = 'en'` | en určuje pořadí klíčů a metadata podpisů. |
| `LOCALES` | ``LOCALES = ['cs', 'en', 'sk']  # pořadí ze `supportedLocales` (abecedně)`` | cs/en/sk pro načítání a následný pořadový průchod. |
| `LANG_NAMES` | `LANG_NAMES = {'cs': 'Czech', 'en': 'English', 'sk': 'Slovak'}` | Pevná jména Czech/English/Slovak pro komentáře tříd. |
| `WIDTH` | `WIDTH = 80` | 80 jako vlastní práh délky; některé větve používají Python len, jedna dart_len. |
| `IDENT_CHAR` | `IDENT_CHAR = re.compile(r'[A-Za-z0-9_]')` | ASCII písmeno/číslice/podtržítko pro rozhodnutí o ${name} při dalším textu. |
