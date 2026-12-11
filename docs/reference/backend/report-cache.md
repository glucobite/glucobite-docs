# Cache reportu: identita, otisk, šifrované soubory a HTTP — reference

[Reference](../README.md) · [Životní cyklus cache](../../technika/report-cache.md)

18 vybraných definic report_html,72 izolovaných kontrol původního kódu. Skutečná kryptografie, soubory a vlákna použily pouze smyšlený report a klíč v přidělené dokumentační složce. Agregační SQL běželo v RAM SQLite nad zkušebními tabulkami. Další části velkého rendereru zůstávají samostatnou prací.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-60ee24e11ed2b781"></a>
### `_report_cache_key`

**ID:** `SYMBOL-60ee24e11ed2b781` · **Umístění:** `backend/routers/report_html.py:555`

```python
_report_cache_key(user_id: int, period_days: int, locale: str, data_revision: str, window_key: str, kind: str='html', excluded=None) -> str
```

Odvodí společný klíč artefaktu ze vstupů, které určují obsah a podobu reportu.

**Vstupy, výsledek, účinky a meze:** Vstupy: účet, délka období ve dnech, jazyk, datová revize, místní den okna, druh html/data a volitelné vynechané zdroje. Z řetězce identity včetně REPORT_VERSION=2.0 a schématu gb024-v26 (od backendu 1.56.3, commit `98361b77b`, 20. 11. 2026, kvůli textům s diakritikou; dřív gb024-v25) vypočte SHA256 a předřadí u<user_id>-. Neobsahuje token ani jeho expiraci. Neprázdné excluded převádí na stringy a řadí, bez odstranění duplicit; None a prázdný seznam zachovají původní identitu. Neověřuje zde platnost jazyka/zdrojů, nevytváří soubor. Používají čtení, sestavení a fronta reportu i datová cache; token je samostatné přístupové oprávnění.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-0d41d0476a4585ef"></a>
### `_report_window_key`

**ID:** `SYMBOL-0d41d0476a4585ef` · **Umístění:** `backend/routers/report_html.py:594`

```python
_report_window_key(user_id: int, db: AsyncSession) -> str
```

Určí místní kalendářní den účtu pro oddělení cache po půlnoci.

**Vstupy, výsledek, účinky a meze:** Asynchronně načte UserProfile.timezone podle user_id, předá safe_zoneinfo a vrátí ISOdatum nyní v této zóně. Běžnou chybu čtení loguje a použije UTC den. Nevrací předchozí cache klíč. Místní den není timestamp tokenu ani jeho platnost; stejný token může další den získat jiné reportové okno. SQL má při dokumentačním ověření explicitní nosič, převod skutečnou ZoneInfo a frozen clock.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-18c766243f42ea91"></a>
### `_report_cache_path`

**ID:** `SYMBOL-18c766243f42ea91` · **Umístění:** `backend/routers/report_html.py:616`

```python
_report_cache_path(cache_key: str) -> Path
```

Převede interní klíč cache na cestu pod adresářem konkrétního účtu.

**Vstupy, výsledek, účinky a meze:** Rozdělí na první pomlčce, odstraní prefixu z uživatelské části, převede účet na int a sestaví upload_dir/\<id>/report-cache/\<digest>.bin. Nevytváří adresáře ani nevaliduje syntaxi digestu; předpokládá klíč z _report_cache_key, nikoli libovolnou cestu od veřejného klienta. Chybné rozdělení či integer může vyvolat ValueError. Používá čtecí/zápisový wrapper. Testy pracovaly pouze v syntetickém upload_dir uvnitř dokumentace.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-7351b30261849d68"></a>
### `_revision_horizon`

**ID:** `SYMBOL-7351b30261849d68` · **Umístění:** `backend/routers/report_html.py:687`

```python
_revision_horizon(now: datetime | None=None) -> datetime
```

Zaokrouhlí čas dolů na čtvrthodinovou UTC hranici datového otisku.

**Vstupy, výsledek, účinky a meze:** Volitelný datetime, jinak aware UTCnow; převede do UTC, timestamp na int, odečte zbytek po 900 sekundách a vrátí aware datetime. Kvantum je programová konstanta. Přesná hranice zůstane stejná. Naive vstup přebírá standardní astimezone interpretaci procesu; běžný volající předává aware nyní. Nejde o počátek reportového období ani TTL jednotlivého tokenu.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-a3ac1b4fc4de981f"></a>
### `_revision_time_filter`

**ID:** `SYMBOL-a3ac1b4fc4de981f` · **Umístění:** `backend/routers/report_html.py:695`

```python
_revision_time_filter(table, horizon: datetime)
```

Sestaví SQL podmínku, které řádky již patří do otisku při daném horizontu.

**Vstupy, výsledek, účinky a meze:** Dostává SQLAlchemy tabulku a aware horizon. Bez created_at vrací None, tedy žádný časový filtr. Jinak OR(created_at≤horizon, created_atISNULL) a při existujícím timestamp také timestamp≤horizon. Historický import tak může vstoupit ihned i s novým created_at. Null creation je záměrně zahrnut. Dolní časovou mez neurčuje; žádné SQL samo nevykonává. Volá _report_data_revision pro každou vhodnou tabulku.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-8fe8c6964746c926"></a>
### `_report_data_revision`

**ID:** `SYMBOL-8fe8c6964746c926` · **Umístění:** `backend/routers/report_html.py:718`

```python
_report_data_revision(user_id: int, db: AsyncSession) -> str
```

Spočítá agregovaný otisk dat účtu pro rozhodování o opětovném použití reportu.

**Vstupy, výsledek, účinky a meze:** Lazy import export_report zajistí registraci modelů. Z Base.metadata vybere tabulky s user_id a updated_at mimo 10 explicitních výjimek. Pro účet a časový filtr sestaví UNIONALL agregací názvu tabulky, max(updated_at), count(*) a max(id) nebo 0 bez id. Řádky převede na text tbl:cnt:mid:ISOmax, seřadí a hashuje SHA256. Bez vhodných tabulek/výsledků vrací empty; prázdné vhodné tabulky však tvoří agregované řádky a hash. Dotaz nemá dolní mez podle období ani filtr vynechaných zdrojů. Není to hash obsahu každého řádku: aktualizace pod již existujícím budoucím maximem může zachovat všechny agregace (FIND604). Chyba DB/serializace se šíří; žádný zápis.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-16a02951f181e7d0"></a>
### `_read_cache_sync`

**ID:** `SYMBOL-16a02951f181e7d0` · **Umístění:** `backend/routers/report_html.py:795`

```python
_read_cache_sync(path: Path) -> str | None
```

Přečte čerstvý šifrovaný artefakt a odmítne neplatný či nečitelný soubor.

**Vstupy, výsledek, účinky a meze:** Dostává důvěryhodnou Path. Mtime starší než 900 s, velikost≤0 nebo>24MiB a chybějící šifrovací prefix vedou k unlink a None. Přesných 900s ještě platí. Přečte bytes, původním decrypt_bytes dešifruje a odmítne None nebo stále šifrovaný výsledek; potom dekóduje UTF8. FileNotFoundError/OSError/UnicodeError vrací None. Poškozený šifrovaný, dvojitě šifrovaný či neplatný UTF8 soubor se tímto kódem automaticky nesmaže; může zůstat do expirace/přepsání. Samotný prefix není důkaz platné kryptografie. Vedlejším účinkem může být mazání, nejde o čistou čtecí funkci.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-b73a27946b4624d6"></a>
### `_read_cached_artifact`

**ID:** `SYMBOL-b73a27946b4624d6` · **Umístění:** `backend/routers/report_html.py:817`

```python
_read_cached_artifact(cache_key: str) -> str | None
```

Přečte artefakt mimo hlavní asynchronní smyčku.

**Vstupy, výsledek, účinky a meze:** Z cache_key odvodí _report_cache_path a přes asyncio.to_thread zavolá _read_cache_sync. Vrací string nebo None podle helperu; může tím také odstranit odmítnutý soubor. Nevytváří zámek, neověřuje token a nepřidává vlastní zachytávání chyb. Chybný interní klíč může selhat ještě před vláknem. Původní wrapper byl vykonán se skutečným to_thread a syntetickým souborem.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-60117c126ef5d185"></a>
### `_write_cache_sync`

**ID:** `SYMBOL-60117c126ef5d185` · **Umístění:** `backend/routers/report_html.py:821`

```python
_write_cache_sync(path: Path, artifact: str) -> None
```

Zašifruje text a uloží jej přes dočasný soubor s atomickým nahrazením cíle.

**Vstupy, výsledek, účinky a meze:** Artifact převede do UTF8, vyžaduje 1 až 16MiB včetně; po encrypt_bytes také 1 až 24MiB šifrovaného obsahu. Vytvoří rodiče, NamedTemporaryFile ve stejném adresáři s prefixem.report- a suffixem.tmp, zapíše, flushne, fsyncne a os.replace na cíl. Finally odstraní zbývající temp, přičemž chybu cleanupu potlačí. Chyba šifrování, mkdir, zápisu či replace se šíří. Atomické nahrazení souboru není distribuovaný zámek ani potvrzení fsync adresáře. Test prokázal zachování starého cíle a odstranění temp při umělé chybě replace, původní Fernet se syntetickým klíčem.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-f062dcff8192a568"></a>
### `_write_cached_artifact`

**ID:** `SYMBOL-f062dcff8192a568` · **Umístění:** `backend/routers/report_html.py:849`

```python
_write_cached_artifact(cache_key: str, artifact: str) -> None
```

Provede zápis cache ve vlákně a ošetří jeho běžné selhání jako ztracenou optimalizaci.

**Vstupy, výsledek, účinky a meze:** Asynchronně volá _write_cache_sync pro odvozenou cestu. Zachytí FieldCryptoError, OSError a ValueError, zaloguje report.cache_write_failed s cílovým adresářem a velikostí UTF8 artefaktu, vrátí None. Návrat není bool úspěchu. Nezaručuje tedy, že data jsou po návratu skutečně v cache; report má být dál dostupný z právě vytvořeného obsahu. Výjimky jiného typu tato hranice nepokrývá. Platnost tokenu a rozhodnutí vůbec zapisovat řeší vyšší vrstva.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-0d78a6e1b37fcae0"></a>
### `_revision_marker`

**ID:** `SYMBOL-0d78a6e1b37fcae0` · **Umístění:** `backend/routers/report_html.py:872`

```python
_revision_marker(user_id: int, period_days: int, locale: str) -> str
```

Vytvoří krátký klíč pouze pro diagnostiku poslední viděné revize.

**Vstupy, výsledek, účinky a meze:** String user_id:period_days:locale, bez datového okna, excluded či druhu artefaktu. Nejde o diskový cache_key a nesmí se pro něj použít. Žádné vedlejší účinky. Používají _note_revision a _log_cache_miss.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-dbe108e5123b7b84"></a>
### `_note_revision`

**ID:** `SYMBOL-dbe108e5123b7b84` · **Umístění:** `backend/routers/report_html.py:876`

```python
_note_revision(user_id: int, period_days: int, locale: str, revision: str) -> None
```

Zapamatuje poslední datovou revizi pro vysvětlení cache miss.

**Vstupy, výsledek, účinky a meze:** Mutuje procesovou mapu _LAST_SEEN_REVISION podle diagnostického markeru. Při délce>512 ji před novým zápisem celou vymaže; při přesných 512 ještě přidá 513. položku, další volání pak může mapu vyprázdnit. Neinvaliduje soubory ani nemění rozhodnutí HIT/MISS. Restart mapu ztrácí. Bez distribuované koordinace či TTL záznamů; jde pouze o logovací pomůcku.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-514a3ac90efef611"></a>
### `_log_cache_miss`

**ID:** `SYMBOL-514a3ac90efef611` · **Umístění:** `backend/routers/report_html.py:883`

```python
_log_cache_miss(user_id: int, period_days: int, locale: str, revision: str) -> None
```

Zapíše vysvětlení nepoužití artefaktu podle poslední známé revize.

**Vstupy, výsledek, účinky a meze:** Bez markeru first_seen, jiný řetězec revize data_changed, shodný artifact_missing. Logger dostane period_days, locale, reason a prvních 12 znaků současné/předchozí revize. Mapu neaktualizuje ani soubor neprověřuje. Artifact_missing nerozlišuje expiraci, chybu zápisu, jiný druh/okno či jinou příčinu chybějícího artefaktu, protože marker tyto rozměry neobsahuje. Diagnostika není úplná kauzální analýza ani důkaz správného výpočtu.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-2711892a4f9a398e"></a>
### `_invalidate_report_cache_sync`

**ID:** `SYMBOL-2711892a4f9a398e` · **Umístění:** `backend/routers/report_html.py:914`

```python
_invalidate_report_cache_sync(user_id: int) -> int
```

Odstraní soubory cache účtu a všechny staré sdílené plaintextové HTML artefakty.

**Vstupy, výsledek, účinky a meze:** Převede user_id na int, v upload_dir/\<id>/report-cache maže *.bin bez prefixuu\<id>-. Poté v legacy upload_dir/report-cache maže všechna*.html, protože stará cesta neumí spolehlivě určit vlastníka. Počítá úspěšné unlink(missing_ok=True); při souběžném zmizení souboru tak může započítat i již neexistující cíl. Jednotlivé a vnější OSError loguje, pokračuje a vrátí počet; jiné typy chyb nepokrývá. Neodstraňuje aktuální cache jiných účtů, jejich temp či jiné přípony. Volají revokace/úklid a wrapper; test pouze syntetická struktura.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-bd31a9df07142203"></a>
### `invalidate_report_cache`

**ID:** `SYMBOL-bd31a9df07142203` · **Umístění:** `backend/routers/report_html.py:942`

```python
invalidate_report_cache(user_id: int) -> int
```

Přesune cílenou invalidaci cache účtu do pracovního vlákna.

**Vstupy, výsledek, účinky a meze:** Asynchronně volá _invalidate_report_cache_sync přes asyncio.to_thread a vrací jeho počet. Nepřidává zámek nebo další transakci. Mazání se může týkat také všech legacy HTML podle pravidla helperu; název neznamená, že je rozsah omezen výhradně jedním adresářem. Skutečný provozní úklid nebyl dokumentátorem proveden.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-1220c718f8aa0dd3"></a>
### `_purge_expired_report_cache_sync`

**ID:** `SYMBOL-1220c718f8aa0dd3` · **Umístění:** `backend/routers/report_html.py:947`

```python
_purge_expired_report_cache_sync() -> None
```

Projde cache všech účtů a smaže prošlé binární i všechny legacy HTML soubory.

**Vstupy, výsledek, účinky a meze:** Používá cutoff=UTCnow−900s a glob*/report-cache/*.bin. Maže pouze mtime<cutoff, při rovnosti zachová. Chyby stat/unlink jednotlivých souborů ignoruje; vnějšíOSError loguje. Legacyreport-cache/*.html maže bez ohledu na stáří. Vrací None, žádný souhrnný počet. Neposuzuje kryptografii ani prázdnost binárního souboru a neuklízí temp přípony; to jsou jiné části lifecycle. Testy použily pouze dva smyšlené účty uvnitř dokumentace.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-18e003719a9bbea8"></a>
### `_report_response_headers`

**ID:** `SYMBOL-18e003719a9bbea8` · **Umístění:** `backend/routers/report_html.py:1336`

```python
_report_response_headers(markup: str, locale: str, cache_status: str) -> dict[str, str]
```

Odvodí HTTP cache hlavičky z již vydávaného HTML.

**Vstupy, výsledek, účinky a meze:** Z celého markup.encodeUTF8 vytvoříSHA256 a silný ETag v uvozovkách. Vrací Cache-Control private,no-cache,max-age=0,must-revalidate, VaryAccept-Language, Content-Language, X-Report-Cache a nosniff. Locale a cache_status jen přebírá. Hlavičky nezabraňují příjemci uložit kopii, nejsou no-store a nejsou autorizací tokenu. ETag se vztahuje k předanému textu, tedy i k případně již dosazené platnosti odkazu.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).

<a id="symbol-bc7e1d848f548e7c"></a>
### `_etag_matches`

**ID:** `SYMBOL-bc7e1d848f548e7c` · **Umístění:** `backend/routers/report_html.py:1350`

```python
_etag_matches(request: Request, etag: str) -> bool
```

Porovná If-None-Match s ETag připravené reprezentace.

**Vstupy, výsledek, účinky a meze:** Z hlavičky oddělí kandidáty čárkou, trimne mezery, přijme hvězdičku nebo přesnou shodu po odstranění velkého prefixuW/. Maléw/ se neodstraňuje. Chybějící hlavička je neshoda. Neprovádí plný HTTP parser entity-tagů, nekontroluje token a sama nevrací 304; volající musí nejprve rozhodnout o oprávnění a sestavení reprezentace. Syntetické Request objekty ověřily seznam, wildcard a weak prefix.

**Souvislosti:** [Cache a její limity](../../technika/report-cache.md), [celý report](../../technika/reporty.md), [API reportů](../../api/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache).
