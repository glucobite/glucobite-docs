# Report: přístup, jazyk, čas a knihovny — reference

[Reference](../README.md) · [Vstupy reportu](../../technika/report-vstupy.md)

14 vybraných definic, 63 izolovaných kontrol původního kódu. Tokenové SQL a původní ORM běžely nad smyšlenými daty v RAM SQLite. Jazykové katalogy jsou skutečné, profil a auditní služba mají výslovné nosiče. Celý veřejný report a grafy při tvorbě dokumentace ověřené nejsou.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-57dac1454d37803a"></a>
### `_esc`

**ID:** `SYMBOL-57dac1454d37803a` · **Umístění:** `backend/routers/report_html.py:96`

```python
_esc(value) -> str
```

Připraví hodnotu pro vložení do textu nebo atributu HTML.

**Vstupy, výsledek, účinky a meze:** None převede na prázdný řetězec, jinak str(value) a html.escape s quote=True. Escapuje také oba druhy uvozovek, nikoli jen značky. Volá jej renderer pro názvy a poznámky. Není to sanitizace JavaScriptu, URL či klinického čísla; False se například změní na text False. Bez zápisu a změny vstupu.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-2730dfe0cd8b0f9a"></a>
### `_fmt_limit_parovani_b203`

**ID:** `SYMBOL-2730dfe0cd8b0f9a` · **Umístění:** `backend/routers/report_html.py:109`

```python
_fmt_limit_parovani_b203(od_min, do_min) -> str
```

Vypíše časový limit párování večerních dávek jako hodiny a minuty.

**Vstupy, výsledek, účinky a meze:** Vstupy od_min a do_min jsou minutové meze doby působení. Kterákoli None dává ?. Rovnost formátuje jednu dobu, rozdílné násobky 60 zkrácený rozsah 4-6 h, jinak dva celé popisy. Nevypočítává DIA ani způsobilost párování. Neověřuje kladnost, pořadí či typ mezí; desetinné minuty v pomocné větvi truncuje přes int. Příklady 270/270 → 4 h 30 min a 245/360 → 4 h 5 min - 6 h. Bez vedlejších účinků.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-ba55ab4f78a2e99c"></a>
### `_fmt_limit_parovani_b203._f`

**ID:** `SYMBOL-ba55ab4f78a2e99c` · **Umístění:** `backend/routers/report_html.py:113`

```python
_f(m: int) -> str
```

Převede jednu minutovou dobu na popisek uvnitř formátování rozsahu.

**Vstupy, výsledek, účinky a meze:** Lokální funkce přijímá minuty m, převádí int(m), rozdělí divmod(..., 60) a při nulovém zbytku vrátí pouze hodiny. Jinak přidá minuty. Desetinný vstup ztrácí zlomek minuty; typová anotace sama za běhu nevaliduje. Není veřejné API ani další dávkovací výpočet. Volá ji vnější formatter při stejné hodnotě a necelých hodinách.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-dc1c1c29d1a76c67"></a>
### `_report_zone`

**ID:** `SYMBOL-dc1c1c29d1a76c67` · **Umístění:** `backend/routers/report_html.py:125`

```python
_report_zone()
```

Získá zónu právě sestavovaného reportu ze společného kontextu.

**Vstupy, výsledek, účinky a meze:** Lazy import export_report._report_tz zabraňuje kruhovému importu a sdílí existující ContextVar místo druhého úložiště zóny. Při běžné výjimce importu nebo získání zóny loguje a vrátí safe_zoneinfo(None), tedy Europe/Prague. Nenačítá sám profil z DB a nekontroluje token. Toto ověření vykonalo původní wrapper a původní safe_zoneinfo, ale poskytovatel kontextu byl výslovný nosič. Přenos reálného ContextVar přes renderer tím není samostatně prokázán.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-145f64fffd226cca"></a>
### `_local_day_iso`

**ID:** `SYMBOL-145f64fffd226cca` · **Umístění:** `backend/routers/report_html.py:146`

```python
_local_day_iso(iso_instant: str, offset_days: int=0) -> str
```

Převede UTC okamžik reportového okna na místní kalendářní den čtenáře reportu.

**Vstupy, výsledek, účinky a meze:** Falešný/prázdný vstup vrací prázdný text. ISO parsuje datetime.fromisoformat; ValueError vrací původních prvních deset znaků, bez offset_days. Naivní parsovaný čas chápe jako UTC. Poté převede do _report_zone, přičte offset dní a vrátí date().isoformat(). Offset -1 vyjádří poslední zahrnutý den před exkluzivním koncem. Pravdivý neřetězcový vstup může dát TypeError, který tato funkce nezachytává. Nejde o pouhé oříznutí UTC data; používá hlavička období.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-da5261b9b2b509da"></a>
### `_report_now_local`

**ID:** `SYMBOL-da5261b9b2b509da` · **Umístění:** `backend/routers/report_html.py:179`

```python
_report_now_local() -> datetime
```

Vrátí aktuální aware čas v zóně sestavovaného reportu.

**Vstupy, výsledek, účinky a meze:** Volá datetime.now(_report_zone()). Používají razítko Vygenerováno a vysvětlení dne, který do okna nepatří. Zóna je pravidlová ZoneInfo včetně letního času, nikoli pevný offset nebo naivní čas serveru. Nečte DB, nic neukládá. Samostatně se liší od doby platnosti odkazu, která dostává zónu explicitně po načtení cache.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-80dc7d51fad1a781"></a>
### `missing_vendor_assets`

**ID:** `SYMBOL-80dc7d51fad1a781` · **Umístění:** `backend/routers/report_html.py:232`

```python
missing_vendor_assets() -> list[str]
```

Vyjmenuje knihovny grafů, které chybějí v místním vendor adresáři.

**Vstupy, výsledek, účinky a meze:** Pro oba názvy z _CHART_LIBS ověřuje Path.is_file a vrací chybějící jména v pořadí seznamu. Neověřuje skutečný obsah JavaScriptu, verzi, hash ani spustitelnost. Volá startup diagnostika backendu; samotný chybějící soubor nezabrání rendereru použít záložní CDN. Současný stav živého serveru nebyl čten. Žádný download ani zápis.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-37f5cc57a0c79a87"></a>
### `_chart_lib_script_tags`

**ID:** `SYMBOL-37f5cc57a0c79a87` · **Umístění:** `backend/routers/report_html.py:251`

```python
_chart_lib_script_tags() -> str
```

Sestaví dvě značky script pro grafové knihovny podle dostupnosti souborů.

**Vstupy, výsledek, účinky a meze:** Každou knihovnu posuzuje nezávisle. Existující soubor vede na /report/_assets/<jméno>, chybějící na pevnou CDN URL: Chart.js 4.4.0 nebo annotation 3.0.1. CDN značka má crossorigin=anonymous a referrerpolicy=no-referrer, nemá integrity. Výsledek může kombinovat místní a vzdálenou knihovnu. Funkce soubory nestahuje, pouze vrací řádky HTML. Neprokazuje, že grafy budou vykreslené nebo že aktuální server má knihovny vendorované.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-92a64a8c8377352e"></a>
### `get_report_asset`

**ID:** `SYMBOL-92a64a8c8377352e` · **Umístění:** `backend/routers/report_html.py:266`

```python
get_report_asset(filename: str) -> Response
```

Poskytne jednu povolenou místní knihovnu grafů jako veřejný JavaScript.

**Vstupy, výsledek, účinky a meze:** GET /report/_assets/{filename} přijímá jen chart.umd.js a chartjs-plugin-annotation.min.js. Neznámý název má 404 unknown asset, povolený chybějící soubor 404 s pokynem k vendorování. Při úspěchu načte bytes a vrátí application/javascript s public, max-age=31536000, immutable. Žádný token, profil ani pacientská data. Chyba vlastního read_bytes není zachycena. Přímé opakování znovu čte soubor; klientská cache má roční platnost. Test vykonal handler nad smyšlenou knihovnou, nikoli celou HTTP vrstvu.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-e4c0f2930c0dcc9d"></a>
### `_validate_token`

**ID:** `SYMBOL-e4c0f2930c0dcc9d` · **Umístění:** `backend/routers/report_html.py:281`

```python
_validate_token(token: str, db: AsyncSession, locale: str | None=None) -> ReportToken
```

Ověří přístupový odkaz pomocí hashe, expirace a odvolání.

**Vstupy, výsledek, účinky a meze:** Z přesného UTF8 tokenu spočítá SHA256. Původní SQL hledá ReportToken s odpovídajícím token_hash, expires_at striktně větším než aware UTCnow a revoked_at IS NULL. Přesná expirace už neplatí. Nenalezený řádek vyvolá lokalizované 404, platný vrátí původní ORM záznam včetně vlastníka a období. Legacy plaintextové token pole se nečte. Nevyžaduje přihlášení příjemce, token je bearer oprávnění. Nezapisuje přístup ani neobnovuje expiraci. DB chyba se šíří; syntetické SQL bylo vykonáno v RAM SQLite.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-911dd69d0cce815c"></a>
### `_resolve_report_locale`

**ID:** `SYMBOL-911dd69d0cce815c` · **Umístění:** `backend/routers/report_html.py:328`

```python
_resolve_report_locale(rt: ReportToken, request: Request, db: AsyncSession) -> str
```

Určí jazyk ověřeného reportu; současná brána vrací vždy češtinu.

**Vstupy, výsledek, účinky a meze:** Přijímá ověřený ReportToken, Request a DB. Při aktuálním REPORT_EN_POVOLENO=False vrací cs dříve, než čte kterýkoli z těchto vstupů; nevykoná profilový dotaz. V neaktivní větvi True načte UserProfile podle rt.user_id a předá profil i požadavek původní resolve_locale: profil má přednost, následuje prohlížeč a český fallback. Chyba dotazu se loguje, bez vlastního rollbacku se použije požadavek bez profilu. Jazyk nevytváří oprávnění ani nemění vlastníka. Nová izolovaná zkouška ověřila okamžitý návrat bez přístupu ke vstupům a samostatně neaktivní větev nad RAM profilem. [Dvě navazující funkce](report-jazyk-omezeni.md).

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-b74bec27e1bd15d5"></a>
### `_record_access`

**ID:** `SYMBOL-b74bec27e1bd15d5` · **Umístění:** `backend/routers/report_html.py:348`

```python
_record_access(rt: ReportToken, db: AsyncSession, request: Request | None) -> None
```

Pokusí se uložit čítač otevření odkazu a audit vydání reportu.

**Vstupy, výsledek, účinky a meze:** Nastaví aware UTC last_accessed_at, zvýší (access_count or 0) o jedna, zavolá AuditService.log pro report.viewed a vlastníka tokenu. Detail má period_days a access_count; entity je report_token/id, nikoli obsah reportu. Z Request převezme client.host a User-Agent oříznutý na 500 znaků, bez Request obojí None. Poté commit. Běžná chyba kteréhokoli kroku se loguje, zkusí rollback a potlačí i chybu rollbacku. Návrat None nepotvrzuje uložení. Neprovádí deduplikaci ani atomický SQL inkrement; souběh nebyl vykonán. Celý HTML handler volá audit před rozhodnutím 304, čekací stránka předtím vrací bez něj.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-fbb44983fe096b83"></a>
### `_expiry_strings`

**ID:** `SYMBOL-fbb44983fe096b83` · **Umístění:** `backend/routers/report_html.py:1291`

```python
_expiry_strings(rt: ReportToken, locale: str, tz=None) -> tuple[str, str]
```

Připraví text konce platnosti odkazu a zbývajících celých minut.

**Vstupy, výsledek, účinky a meze:** Přijímá ReportToken, locale a volitelnou explicitní zónu; None znamená Prague fallback. Od expires_at odečte aware UTCnow, sekundy truncuje na int, omezí dole nulou a rozloží na dny/hodiny/minuty. Datum převede do zóny a formátuje dd.mm.yyyy HH:MM ZONE. Texty používají katalog bez zvláštního skloňování, např. 1 hodin, 0 minut. Nula minut neznamená autorizaci prošlého tokenu; tu řeší _validate_token. FIND605: naivní expires_at selže TypeError při odečítání ještě před pozdější zamýšlenou pojistkou replace(tzinfo=UTC). Zkouška neprokazuje, že běžná PostgreSQL cesta dodává naivní čas.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="symbol-f91605109ef5db53"></a>
### `_materialize_report_artifact`

**ID:** `SYMBOL-f91605109ef5db53` · **Umístění:** `backend/routers/report_html.py:1328`

```python
_materialize_report_artifact(artifact: str, rt: ReportToken, locale: str, tz=None) -> str
```

Dosadí platnost konkrétního odkazu do sdíleného HTML artefaktu.

**Vstupy, výsledek, účinky a meze:** Nejprve zavolá _expiry_strings a poté všude nahradí dva pevné placeholdery __GLUCOBITE_REPORT_EXPIRES__ a __GLUCOBITE_REPORT_REMAINING__. Nenastavuje kontext buildu, nepřepočítává medicínské metriky, neukládá cache ani nemění token. Důvodem je sdílení stejného artefaktu různými tokeny. Expiraci vypočítá i tehdy, když placeholdery v textu nejsou. Řetězcová náhrada není DOM parser; její výjimky se šíří vyšší vrstvě.

**Souvislosti:** [Výklad přístupu, času a knihoven](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [API](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).
