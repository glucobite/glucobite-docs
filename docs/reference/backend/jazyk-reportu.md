# Jazyk a číselné popisky reportu

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Tato reference pokrývá celý modul i18n (17 symbolů; šest z nich přidala změna N10, nasazená s backendem 1.53.0 1. listopadu 2026 a obsažená i v backendu 1.55.1, nasazeném 12. listopadu 2026; [původní evidence run5](../../zmeny/vydani.md#run5-nenasazeno) je starší, aktuální stavy viz [evidence vydání](../../zmeny/vydani.md)), šest vybraných pomocníků HTML reportu a jednu interpretaci exportu. [Výklad pro vývojáře](../../technika/jazyk-reportu.md) spojuje jazykové vrstvy a jejich hranice. Původní těla prošla 79 izolovanými kontrolami; úplný renderer, síť, PDF a nasazení se tím neověřují.


**Platnost popsaných částí export_report:** celý rozdíl zdroje porovnán 23. října. Přidán již dříve ověřený helper veřejné adresy a jeho jediné volání při sestavení odkazu; zbytek AST shodný. Aktuální otisk má všech 15 dosavadních karet. Soubor obsahuje 264 definic, z nichž 249 stále čeká na vlastní významový výklad. Toto není dokončení celé datové vrstvy reportu. [Rozsah kontroly](../../vyvoj/overeni-dokumentace.md#overeni-export-report-adresa-20261023).

## `backend/utils/i18n.py` — celý modul

<a id="symbol-3a2ffc08d56a8782"></a>

### `normalize_locale`

Identita `SYMBOL-3a2ffc08d56a8782`.

```python
normalize_locale(value: str | None, default: str=DEFAULT_LOCALE) -> str
```

**Současný kontrakt k 6. 11. 2026:** Povinný `value` má deklarovaný typ `str | None`; volitelný `default` má typ `str` a výchozí `DEFAULT_LOCALE`, nyní `cs`. Funkce vybere podporované `cs` či `en` z jazykového tagu nebo čárkou oddělených položek. Při nenalezené volbě vrací předaný `default` beze změny, i když sám není podporovaným jazykem.

**Rozsah této aktualizace:** Současný přezkum se týká pouze `normalize_locale`, nového `jazyk_profilu` a uvedených jazykových dat. Starší přehled 17 symbolů a 79 izolovaných kontrol na této stránce popisuje historický rozsah; nepotvrzuje znovu celou aktuální revizi modulu, reportové API ani dostupnost překladů.

Pro nepravdivý vstup se ihned vrátí `default`. Ostatní vstup převede přes `str(value)`, rozdělí čárkou a každou položku středníkem; části zbaví okolních mezer. Tag převede z podtržítek na pomlčky a na malá písmena. Prázdný tag a přesnou hvězdičku `*` přeskočí. Kvalita začíná na `1.0`; každý parametr začínající po převodu na malá písmena `q=` ji přepíše pomocí `float`. Při `ValueError` se nastaví `0.0`, poslední takový parametr rozhoduje.

Ze základu před první pomlčkou se nyní přes společnou mapu `_JAZYK_PROFILU_ALIASY` převede `sk` na `cs`. To určuje českou jazykovou hodnotu, nikoli dostupnost slovenského překladu. Kandidát se zařadí pouze pro `quality > 0` a podporovaný základ. Vyhraje nejvyšší kvalita, při shodě první původní položka. Tělo kvalitu shora neomezuje na `1` a `default` nevaliduje.

**Účinky, chyby a meze:** Synchronní tělo jen pracuje s lokálními řetězci/kandidáty a čte uvedené modulové hodnoty. Nemění profil ani požadavek. Zachytí pouze `ValueError` při převodu kvality; obecný převod `str(value)` ani chování hodnot mimo deklarovaný typ nemají vlastní ochranu. Tento aktuální přezkum neprovedl aplikaci ani překladač. Neobnovuje celé reportové API nebo ostatní symboly modulu. Změna mapování může ovlivnit i volající s nezměněnými bajty.

<a id="symbol-eb2daf908dd90a85"></a>

### `jazyk_profilu`

Identita `SYMBOL-eb2daf908dd90a85`, samostatný helper v `backend/utils/i18n.py:60–68`.

```python
def jazyk_profilu(value: str | None) -> str | None
```

Převede jednotlivý jazykový tag na podporované `cs` či `en`, jinak vrátí `None`. Neznámý jazyk zde nemá náhradu výchozím `cs`. Pro `None` se ihned vrátí `None`; ostatní hodnotu tělo převede přes `str(value)`, odstraní krajní mezery, převede malá písmena a podtržítka na pomlčky. Použije základ před první pomlčkou, mapu `sk` → `cs` a podporovanou množinu `cs`/`en`.

**Vstup, chyby a účinky:** Jediný povinný parametr je deklarovaný `str | None`; výstup je `str | None`. Funkce nemá vlastní kontrolu runtime typu ani `catch`; hodnoty mimo deklarovaný typ se nepovažují za nově ověřenou podporu. Nejde o parser celé hlavičky `Accept-Language` ani úplnou validaci jazykových značek: například `en-arbitrary-tail` se zkrátí na `en`, ale `en;q=0` se nestane jazykem `en`. Tělo neukládá předvolbu, nepřekládá text ani nevolá síť.

**Ruční příklady — NOT_EXECUTED:** `None` a prázdné mezery → `None`; ` EN_us ` → `en`; `sk-SK` → `cs`; `CZ` a `fr-CA` → `None`. Pro `normalize_locale` dává `sk-SK;q=0.8,en;q=0.5` nyní očekávané `cs`, stejná kladná kvalita zachová první položku a nevalidní kvalita vyřadí jen svůj kandidát. Jde o ručně odvozená očekávání; žádná z obou funkcí nebyla spuštěna.

**Návaznosti a dostupnost:** Jméno helperu ani existence deklarace nedokládají celé zapojení profilového nebo reportového API. Reportové brány a jejich volající mají samostatný rozsah kontroly. Mapa jazykových aliasů je společná data, nikoli další funkce.

<a id="symbol-47eef0129389ab21"></a>

### `resolve_locale`

Identita `SYMBOL-47eef0129389ab21`.

```python
resolve_locale(*, profile: Any=None, request: Any=None, explicit: str | None=None) -> str
```

Zvolí jazyk v pořadí explicitní hodnota, první neprázdný atribut profilu `locale`, `preferred_locale`, `language`, hlavička `accept-language`, čeština. Pracuje s objekty přes getattr, nevyžaduje konkrétní ORM ani FastAPI.

**Účinky, chyby a čas:** Nepodporovaná neprázdná explicitní nebo profilová hodnota se normalizuje na češtinu a další zdroje se už nezkoušejí. Čtení atributů či hlavičky může propagovat chybu jejich implementace. Žádné ukládání preference.

**Návaznosti a ověření:** Ověřeno předbíhání jednotlivých zdrojů včetně profilu s nepodporovaným prvním a platným druhým atributem. Nejde o test skutečného přihlášeného HTTP požadavku.

<a id="symbol-48fa4cc914f5f77d"></a>

### `Translator`

Identita `SYMBOL-48fa4cc914f5f77d`.

```python
Translator()
```

Neměnná datová třída držící normalizovaný jazyk a poskytující volání překladového klíče s pojmenovanými hodnotami. Katalog krátkých zpráv je oddělen od fragmentů celého reportu.

**Účinky, chyby a čas:** Výchozí jazyk je čeština. Zamrazení brání běžnému následnému přiřazení atributu; katalogy zůstávají modulové slovníky. Objekt nemá databázi, cache výsledků ani uživatelský stav.

**Návaznosti a ověření:** Továrna translator vytváří nový objekt. Ověřena normalizace konstrukce a FrozenInstanceError při pokusu o změnu jazyka.

<a id="symbol-347c1d6a2877e4b1"></a>

### `Translator.__post_init__`

Identita `SYMBOL-347c1d6a2877e4b1`.

```python
__post_init__(self) -> None
```

Po vytvoření datové třídy normalizuje `locale` a uloží ho přes object.__setattr__, aby zachoval neměnné veřejné rozhraní.

**Účinky, chyby a čas:** Neznámý jazyk skončí jako čeština; nejde o odmítnutí žádosti ani změnu profilu. Výjimky z vlastní normalizace nejsou zde zachyceny.

**Návaznosti a ověření:** Provedeno při všech syntetických konstrukcích překladače; následné metody se mohou spolehnout na podporovaný klíč katalogu.

<a id="symbol-339d972b3862e474"></a>

### `Translator.__call__`

Identita `SYMBOL-339d972b3862e474`.

```python
__call__(self, key: str, **values: Any) -> str
```

Vyhledá klíč v katalogu svého jazyka a při chybějícím klíči použije český. Nalezenou šablonu formátuje pomocí str.format a předaných pojmenovaných hodnot. Od změny N10, nasazené s backendem 1.53.0 1. listopadu 2026 a obsažené i v backendu 1.55.1, nasazeném 12. listopadu 2026 ([původní evidence run5](../../zmeny/vydani.md#run5-nenasazeno) je starší; aktuální stavy viz [evidence vydání](../../zmeny/vydani.md)), pro jazyk `cs` a klíč s předponou z [`DESETINNA_CARKA_PREFIXY`](#symbol-5c6b82ec0178b978) nejprve obalí každou číselnou hodnotu (float/int, ne bool) do [`_CeskeCislo`](#symbol-e8687c715f7bc8b6), takže čísla v textu dostanou desetinnou čárku. Od změny NAL-4 (`c297cf509`, backend 1.54.0) mezi tyto předpony patří i `report.`, čárku proto dostávají i české texty dat reportu. Text, bool a None předá beze změny.

**Účinky, chyby a čas:** Neznámý klíč v obou katalozích vyvolá KeyError. Chybějící formátovací hodnota rovněž chybuje. Hodnoty automaticky neescapuje pro HTML; volající musí zajistit vhodné použití. Bez vedlejších účinků.

**Návaznosti a ověření:** Ověřeny skutečný klíč zbývajících minut, oba chybové případy a česká záloha na výslovně náhradním malém katalogu. Katalog krátkých zpráv se nepoužívá jako náhrada celé HTML lokalizace. Větev desetinné čárky (31. října) je popsána ze zdroje; dřívější kontroly ji neobsahovaly. Mění jen zápis čísla v textu, ne číselná pole odpovědi; anglický klíč, který chybí a spadne na český katalog, zůstává s tečkou, protože podmínka testuje jazyk překladače.

<a id="symbol-5c6b82ec0178b978"></a>

### `DESETINNA_CARKA_PREFIXY`

Identita `SYMBOL-5c6b82ec0178b978`. Zdroj `backend/utils/i18n.py:117` (komentář 104–116), SHA256 `4a93446e98e522f6c5d49dd5051c0f45c39495a89bfc6fe31ed93754d811d035` (revize `472c9978d`; soubor je shodný s backendem 1.55.1, `d240ba394`, nasazeným 12. 11. 2026).

```python
DESETINNA_CARKA_PREFIXY: tuple[str, ...] = ("korekce.", "bolus.", "report.")
```

Předpony klíčů, u kterých český překlad píše čísla s desetinnou čárkou. Revize `b8523e44` (změna N10) měla jen `korekce.`; doplnění `bolus.` (karta dávky) přišlo v `246f4a2d` po souhlasu majitele. Oba commity jsou v backendu 1.53.0 nasazeném 1. listopadu 2026; [původní evidence run5](../../zmeny/vydani.md#run5-nenasazeno) je starší. Předponu `report.` přidala změna NAL-4 (`c297cf509`, 3. listopadu 2026), nasazená s backendem 1.54.0 4. listopadu 2026. Všechny tři předpony obsahoval i backend 1.55.1, nasazený 12. listopadu 2026 ([evidence vydání](../../zmeny/vydani.md)).

**Účinky, chyby a čas:** Konstanta bez stavu. Porovnává se přes `str.startswith`, takže platí pro všechny klíče `korekce.*`, `bolus.*` a `report.*`, nikoli pro `alert.*` a další. U `report.*` jde hlavně o texty dat reportu, které skládá `export_report.py` přes `_tr`: například vzorce teplotní mapy `{avg:.1f} mmol/L`, souvislost `r={r:.2f}`, malé korekce `{average:.1f} U` nebo interval `{lo:+.2f} až {hi:+.2f}`. Číselnou formátovací specifikaci má 26 českých šablon `report.*`. Hodnotu, zaokrouhlení ani číselná pole odpovědi (například `avg_cgm`) to nemění, mění se jen zápis v textu. Angličtiny se netýká.

**Návaznosti a ověření:** Čte ji jen [`Translator.__call__`](#symbol-339d972b3862e474). Projektové testy [`test_n10_bolus_desetinna_carka_2026_10_31.py`](../testy/backend-casove-pasmo-profilu-health-connect-a-desetinna-carka-davky-a-reportu.md) a N10 část [`test_run5_nal_tz_backend_2026_10_31.py`](../testy/backend-casove-pasmo-profilu-health-connect-a-desetinna-carka-davky-a-reportu.md) a pro předponu `report.` test [`test_run5_nal4_report_carka_2026_11_03.py`](../testy/backend-casove-pasmo-profilu-health-connect-a-desetinna-carka-davky-a-reportu.md) (tři české texty `report.*` s čárkou, anglický s tečkou) jsou tvrzení commitů; dokumentace je nespouštěla.

<a id="symbol-09758c078a954046"></a>

### `_je_desetinne`

Identita `SYMBOL-09758c078a954046`. Zdroj `backend/utils/i18n.py:120`–`122`.

```python
_je_desetinne(value: Any) -> bool
```

Vrátí True pro `float` a `int`, False pro `bool` (i když je v Pythonu podtřídou `int`) a pro všechny ostatní typy včetně textu, `None` a `Decimal`.

**Účinky, chyby a čas:** Čistá funkce bez výjimek. `int` je zahrnut záměrně: šablona `{iob:.1f}` z celého čísla 2 vytvoří „2.0“, a ten se musí také převést na „2,0“.

**Návaznosti a ověření:** Volá ji jen `Translator.__call__` pro každou pojmenovanou hodnotu. Řetězec předformátovaný volajícím (například `f"{x:.1f}"`) se proto nepřevede; tak zůstává tečka v textu N3 korekčního upozornění ([nález](korekcni-upozorneni.md#symbol-15a11abfd721d24b)).

<a id="symbol-e8687c715f7bc8b6"></a>

### `_CeskeCislo`

Identita `SYMBOL-e8687c715f7bc8b6`. Zdroj `backend/utils/i18n.py:125`–`137`.

```python
_CeskeCislo(value: float)
```

Obal čísla pro `str.format` se `__slots__ = ("_v",)`. Při formátování použije přesně tutéž formátovací specifikaci jako původní číslo a teprve ve výsledném textu nahradí každou tečku čárkou.

**Účinky, chyby a čas:** Zaokrouhlení, počet míst i znaménko určuje původní specifikace (`:.1f`, `:+.0f`, `:.2f`). Obal nemá aritmetiku ani atributy čísla: šablona s přístupem k atributu nebo indexu (`{x.real}`) by skončila AttributeError. Specifikace s oddělovačem tisíců (`:,`) by dala nejednoznačný text; v současných českých šablonách `korekce.*`, `bolus.*` a `report.*` taková místa nejsou (kontrola textem katalogu `cs.py` na revizi `472c9978d`).

**Návaznosti a ověření:** Vytváří ho jen `Translator.__call__`; mimo překlad se nepoužívá a do JSON čísel ani logů nevstupuje.

<a id="symbol-5d36ecfadb9bd822"></a>

### `_CeskeCislo.__init__`

Identita `SYMBOL-5d36ecfadb9bd822`. Zdroj `backend/utils/i18n.py:130`–`131`.

```python
__init__(self, value: float) -> None
```

Uloží předané číslo do slotu `_v` beze změny a bez kontroly typu.

**Účinky, chyby a čas:** Bez výjimek a bez kopie hodnoty.

**Návaznosti a ověření:** Volán z `Translator.__call__` jen pro hodnoty, které propustí `_je_desetinne`.

<a id="symbol-3c833f43046fe4f8"></a>

### `_CeskeCislo.__format__`

Identita `SYMBOL-3c833f43046fe4f8`. Zdroj `backend/utils/i18n.py:133`–`134`.

```python
__format__(self, spec: str) -> str
```

Vrátí `format(self._v, spec).replace(".", ",")`. Příklad: hodnota 4.0 se specifikací `.1f` dá „4,0“, hodnota 1.5 se specifikací `.2f` dá „1,50“, hodnota 5 bez specifikace dá „5“.

**Účinky, chyby a čas:** Neplatná specifikace vyvolá stejnou ValueError jako u čísla. Nahrazuje všechny tečky výsledku, ne jen desetinnou.

**Návaznosti a ověření:** Volá ho `str.format` při dosazení `{x:spec}` i `{x}`.

<a id="symbol-4dd8c5041811f38d"></a>

### `_CeskeCislo.__str__`

Identita `SYMBOL-4dd8c5041811f38d`. Zdroj `backend/utils/i18n.py:136`–`137`.

```python
__str__(self) -> str
```

Vrátí `format(self, "")`, tedy výchozí textový tvar čísla s čárkou místo tečky (2.5 → „2,5“).

**Účinky, chyby a čas:** Bez výjimek pro běžná čísla. `repr()` není přepsán; konverze `{x!r}` by vypsala technický tvar objektu, v současných šablonách se nepoužívá.

**Návaznosti a ověření:** Použije se při konverzi `{x!s}` nebo `str(x)`.

<a id="symbol-70cb8f7c672a4b65"></a>

### `translator`

Identita `SYMBOL-70cb8f7c672a4b65`.

```python
translator(locale: str | None=None) -> Translator
```

Zkonstruuje nový Translator z normalizovaného volitelného jazyka. Zjednodušuje volajícím práci s podporovanými jazyky.

**Účinky, chyby a čas:** Normalizaci zopakuje i post-init objektu. Nepoužívá singleton ani sdílený měnitelný uživatelský překladač; nic neukládá.

**Návaznosti a ověření:** Původní továrna vykonána pro anglický regionální tag a navazující zprávy. Překlad zůstává lokální čistou operací.

<a id="symbol-ca52fb9fb1f6038e"></a>

### `medical_text_version`

Identita `SYMBOL-ca52fb9fb1f6038e`.

```python
medical_text_version(locale: str | None=None) -> str
```

Vrátí konstantu MEDICAL_TEXT_VERSION z anglického nebo českého katalogu podle normalizovaného jazyka.

**Účinky, chyby a čas:** Nečte Git, nasazení ani revizi každého textu. Oba aktuální katalogy stále vracejí `2026-07-p05.v1`; stejný identifikátor tedy sám nedokládá totožné pozdější formulace. Nepodporovaný jazyk používá češtinu.

**Návaznosti a ověření:** Použito v meta značce anglického HTML. Ověřeny oba katalogy; skutečnou podobu textu dokládá obsahový otisk a commit, nikoli tato konstanta.

<a id="symbol-014f3bb1c7bac302"></a>

### `_is_word_char`

Identita `SYMBOL-014f3bb1c7bac302`.

```python
_is_word_char(ch: str) -> bool
```

Vrací, zda jediný znak patří mezi Unicode písmena/číslice nebo je podtržítko. Tvoří hranici krátkých překládaných slov.

**Účinky, chyby a čas:** Využívá str.isalnum; interpunkce hranici neblokuje. Funkce očekává řetězec, nevykonává vlastní typovou validaci.

**Návaznosti a ověření:** Ověřeny české písmeno, číslice, podtržítko a pomlčka. Volá ji _replace_fragment při přísných hranicích.

<a id="symbol-f303120b6a652ceb"></a>

### `_replace_fragment`

Identita `SYMBOL-f303120b6a652ceb`.

```python
_replace_fragment(text: str, old: str, new: str, *, guard_start: bool, guard_end: bool, letters_only: bool=False) -> str
```

Nahrazuje doslovný starý fragment novým zleva doprava, bez překryvů. Volitelné ochrany začátku/konce blokují shodu uvnitř slova; letters_only používá jen písmena, základní režim i číslice a podtržítka.

**Účinky, chyby a čas:** Nový text vkládá doslova, takže zpětná lomítka nemají význam regexu. Bez obou ochran deleguje str.replace. Zamítnutou shodu přeskočí o znak; přijatou o její délku. Prázdný starý fragment s ručně zapnutou ochranou není bezpečný vstup, běžný volající takovou kombinaci nevytváří.

**Návaznosti a ověření:** Původním tělem ověřeny hranice, číslo přiléhající k víceslovnému fragmentu, překryv, neexistující shoda a doslovné lomítko. Neposkytuje HTML sanitizaci.

<a id="symbol-01acea5cd700e87b"></a>

### `localize_report_html`

Identita `SYMBOL-01acea5cd700e87b`.

```python
localize_report_html(markup: str, locale: str | None) -> str
```

České HTML vrátí beze změny. Pro angličtinu seřadí společné dvojice zdrojových/cílových fragmentů od nejdelšího a postupně je nahradí s ochranou hranic. Jednoslovné fragmenty používají hranice slov, víceslovné jen písmen.

**Účinky, chyby a čas:** Pracuje s celým řetězcem, včetně atributů HTML, ne s DOM. Shodné dvojice a nepřítomné fragmenty přeskočí. Následně mění dynamické spojení číslo „z“ číslo na „of“, s omezenou podporou sousedních značek. Meta verzi vloží jen za první přesné `<head>`; český průchod ji nevkládá. Žádný zápis ani síť.

**Návaznosti a ověření:** 79 kontrol celého dokumentačního ověření zahrnuje tento původní modul a současné katalogy. Ověřeny nové procentní body, všechny tři noční tvary a šest fragmentů souvislosti, nikoli úplný živý report nebo úplnost všech překladů.

<a id="symbol-d251bdd02c548ca0"></a>

### `localize_report_html.lambda#1`

Identita `SYMBOL-d251bdd02c548ca0`.

```python
lambda pair
```

Řadicí klíč vrací délku českého fragmentu, aby delší fráze měly přednost před kratšími podřetězci.

**Účinky, chyby a čas:** Při stejné délce neurčuje další stabilní věcné pořadí; vstupní dvojice vznikají z průniku množin klíčů. Nemění katalog ani text sám.

**Návaznosti a ověření:** Vykonáno uvnitř skutečné lokalizace. S malým náhradním katalogem ověřena přednost „velky den“ před „den“.

## `backend/routers/report_html.py` — vybrané symboly

<a id="symbol-cadb72cc60dc7acd"></a>

### `_carka_d89`

Identita `SYMBOL-cadb72cc60dc7acd`.

```python
_carka_d89(s: str) -> str
```

V již naformátovaném číselném řetězci nahradí tečky čárkami, pokud aktuální ContextVar určuje češtinu; jinak vrací původní řetězec.

**Účinky, chyby a čas:** Nerozumí číslům ani HTML a nahradí každou tečku. Proto patří na samostatné číslo či číselné rozmezí, nikoli celý dokument nebo CSS. Kontext má výchozí češtinu; obal rendereru ho nastavuje podle jazyka a následně obnoví.

**Návaznosti a ověření:** Původní helper ověřen pro číselné rozmezí; context je v izolaci výslovně dodán. Celý dekorovaný renderer zde neběžel.

<a id="symbol-23cd16add1dc5e0e"></a>

### `_cislo_cz_d73`

Identita `SYMBOL-23cd16add1dc5e0e`.

```python
_cislo_cz_d73(x, des: int=1) -> str
```

Převede vstup na float, naformátuje pevný počet desetinných míst a použije jazykový oddělovač _carka_d89. Přes historické jméno podporuje i anglickou tečku.

**Účinky, chyby a čas:** Nevalidní číslo či specifikace přesnosti mohou vyvolat výjimku. Nemění původní hodnotu, jen text; neprovádí klinické zaokrouhlení dávky. Speciální float hodnoty nejsou filtrovány.

**Návaznosti a ověření:** Ověřeny dvě pevná místa a rozdíly v obou jazycích. R2-a jej nově zapíná u rozdílů TIR/TBR/GMI.

<a id="symbol-a1651e5e1d7556c7"></a>

### `tvar_cz_r17`

Identita `SYMBOL-a1651e5e1d7556c7`.

```python
tvar_cz_r17(n) -> int
```

Z absolutní číselné hodnoty vybere českou skupinu skloňování: 1 pro jedničku, 2 pro celá čísla dvě až čtyři, 5 pro ostatní. Desetinná necelá hodnota a nečíselný vstup mají skupinu 5.

**Účinky, chyby a čas:** TypeError a ValueError při float převodu zachytí. Převod float na int už je mimo try: NaN vyvolá ValueError a nekonečno OverflowError, nikoli záložní skupinu. Záporná čísla používají absolutní hodnotu.

**Návaznosti a ověření:** Ověřeny nula, obě hranice 2–4, zlomek, neplatný vstup, záporná hodnota i nečíselné float okraje. Volá sklonuj_r17 a další reportové texty.

<a id="symbol-eba9abad087ad560"></a>

### `sklonuj_r17`

Identita `SYMBOL-eba9abad087ad560`.

```python
sklonuj_r17(n, tvar_1: str, tvar_2: str, tvar_5: str) -> str
```

Podle výsledku tvar_cz_r17 vybere jeden ze tří předaných textů. Číslo samotné nevypisuje ani nepřepočítává.

**Účinky, chyby a čas:** Přenáší případné chyby tvaru; bez vedlejších účinků. Tvary jsou celé řetězce, mohou obsahovat HTML entity i interpunkci.

**Návaznosti a ověření:** Vykonáno přes tři noční tvary. Další volající používají stejný mechanismus pro roky, příhody či vzorky; tyto jiné sekce se zde kompletně neověřují.

<a id="symbol-b4dfff3b1f906bdd"></a>

### `_noci_r2b`

Identita `SYMBOL-b4dfff3b1f906bdd`.

```python
_noci_r2b(n) -> str
```

Vrátí jednotku nocí se správným českým tvarem, nedělitelnou mezerou a uzavírací závorkou: `&#160;noc)`, `&#160;noci)` nebo `&#160;noc&#237;)`.

**Účinky, chyby a čas:** Nevkládá počet ani otevírací závorku. Pro angličtinu se hotový fragment teprve překládá na night/nights. Používá se jen pro jednotku `noci`; značení d a x zůstává v původních větvích.

**Návaznosti a ověření:** Ověřeny původní funkce a skutečný katalog pro 1, 2 a 14 nocí. Oba čtené volající jsou štítek zdroje sekce a přehled zdrojů dat; skutečný počet určuje jejich vstup, ne tento helper.

<a id="symbol-0dd3f552267502a0"></a>

### `_build_html._diff_delta`

Identita `SYMBOL-0dd3f552267502a0`.

```python
_diff_delta(current, previous, higher_better=True, threshold=0.5, suffix='%', dec=1, cz_cislo=False)
```

Vytvoří HTML rozdílu current minus previous a jeho barvu. Chybějící předchozí hodnota vrací pomlčku; absolutní rozdíl pod prahem vrací „beze změny“. Jinak zobrazí šipku směru a podepsané číslo s předanou jednotkou.

**Účinky, chyby a čas:** Výchozí práh je 0,5 a porovnání je ostré: přesných 0,5 už ukáže číslo. Vyšší/nižší směr má stejnou neutrální barvu; higher_better se nepoužívá k hodnocení. cz_cislo zapíná jazykové formátování. Chybné typy nepřevádí ani nezachycuje.

**Návaznosti a ověření:** Ověřeno původní vnořené tělo vyjmuté přes AST, nikoli celý _build_html. Tři aktivní volající pro TIR/TBR/GMI předávají ` p. b.`; hypa práh 1 bez jednotky, TDD práh 1 s U. Podmínky souměřitelnosti jsou před těmito voláními, viz [výklad](../../technika/jazyk-reportu.md).

## `backend/routers/export_report.py` — vybrané symboly

<a id="symbol-3f75bb190555a555"></a>

### `interpretace_kroky_d32`

Identita `SYMBOL-3f75bb190555a555`.

```python
interpretace_kroky_d32(r: float) -> str
```

Vrátí slovní popis vztahu počtu kroků a průměrné glykémie. Pro r pod −0,3 uvádí nižší glykémii ve dnech s více kroky, pro absolutní r nejvýše 0,3 „Bez významné korelace“, jinak vyšší glykémii.

**Účinky, chyby a čas:** Popis krajních větví výslovně říká, že jde o souvislost v datech uživatele, nikoli příčinu. Funkce sama nepočítá r, neověřuje významnost, interval ani velikost vzorku. NaN přes obě podmínky propadne do větve „vyšší“; validace vstupu musí být dříve.

**Návaznosti a ověření:** Ověřeny obě ostré hranice, kladná i záporná větev, NaN a anglické překlady současného vykání. R2-d mění formulaci, nikoli výpočet korelace. Není to doporučení léčby.


Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.
