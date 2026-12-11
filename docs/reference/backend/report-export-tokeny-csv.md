# Reference vydávání, seznamu a odvolání reportových odkazů a CSV

[Reference](../README.md) · [Vydání odkazu](../../technika/report-vydani-odkazu.md) · [CSV kontrakt](../../technika/report-csv-presny-kontrakt.md)

Šestnáct definic tvoří poslední část symbolové reference export_report. DTO, jednorázové potvrzení, stav tokenu a CSV mají odlišné účinky. Běhový důkaz je přímé provedení původních těl s výslovnými paměťovými hranicemi, nikoli nové přihlášení nebo skutečné vydání odkazu.

## Modul `backend/routers/export_report.py`

<a id="symbol-fd0983b74d2b65e4"></a>
### `GenerateReportResponse`

**ID:** `SYMBOL-fd0983b74d2b65e4` · **Umístění:** `backend/routers/export_report.py:11694`

```python
GenerateReportResponse(BaseModel)
```

Vrací nově vydaný přístupový odkaz, cestu s prohlížečovým návodem pro PDF, expiraci, token a ID pro pozdější odvolání.

**Vstupy, výsledek, účinky a meze:** Pydantic DTO vyžaduje report_url, pdf_url, expires_at a token jako řetězce; id má kompatibilní default 0. URL a datum zde nejsou zvláštní validační typy. Producentem je generate_report po commit/refresh. Token v této odpovědi je plný bearer údaj, číselné ID samo report neotevře. pdf_url vede na HTML instrukce tisku, nikoli na vytvořený PDF soubor. Třída sama nemá IO nebo autorizační logiku. Původní DTO provedeno s Pydanticem a syntetickou odpovědí; žádný skutečný odkaz se nevydával.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-4be902a70663a22f"></a>
### `get_unused_sources_with_data`

**ID:** `SYMBOL-4be902a70663a22f` · **Umístění:** `backend/routers/export_report.py:11723`

```python
get_unused_sources_with_data(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Zjistí, zda má exportované období data z wearable zdrojů, které uživatel výslovně nehlídá, aby mobil mohl nabídnout jednorázové vynechání.

**Vstupy, výsledek, účinky a meze:** Async days deklarované 14/7..90, current_user/db. Načte společné reportové meze a ownership; chyba→log, pokus rollback, prázdná odpověď. Projde stabilní registr, přes původní is_watched přeskočí hlídané či neznámé zdroje. U nehlídaného zavolá jeho počítadlo s přesnými mezemi a tz.key, kladný int počet vloží s device_label a intent. Chyba jednoho počítadla→rollback/log/skip, další zdroje pokračují. Nemění trvalé preference ani nic nevydává, report nepočítá. Tento dotaz neposouvá konec o R19 mikrosekundu; chování počítadla je jeho vlastní kontrakt. Původní tělo se vykonalo s RAM ownership/počítadly a původními pravidly registru; SQL/period výběr pouze kompilován na nosičích, bez HTTP/auth/účtu.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-2e1228ecf7a291a9"></a>
### `export_period_payload`

**ID:** `SYMBOL-2e1228ecf7a291a9` · **Umístění:** `backend/routers/export_report.py:11791`

```python
export_period_payload(tz, today_local, period_from, days: int) -> dict
```

Převede reportové hranice do kalendářních dat pro dialog v zóně profilu.

**Vstupy, výsledek, účinky a meze:** Čistý vstup tz, today_local, period_from, days. Vrací days=int(days), timezone z key nebo str(tz), date_from po převodu začátku do zóny a date_to jako včerejší místní datum. Nečte hodiny ani DB a nemění stav. Závisí na již správně určených hranicích, sám je nepřepočítává ani nevaliduje Query rozsah. Volá jej get_export_period. Původní výstup ověřen přes originální obal s profilem v RAM.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-cc4a567a8798f162"></a>
### `get_export_period`

**ID:** `SYMBOL-cc4a567a8798f162` · **Umístění:** `backend/routers/export_report.py:11807`

```python
get_export_period(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí datumové období podle zóny serverového profilu, aby jej mobil nemusel odhadovat ze zóny telefonu.

**Vstupy, výsledek, účinky a meze:** Async days/current_user/db, deklarované 14/7..90. Deleguje _export_period_bounds a export_period_payload, žádný těžký report, token nebo zápis. Chyby těchto delegací sám nezachytává. Původní obal a původní period helper provedly syntetický profilový dotaz; Tokio a neplatná zóna s Prahou ověřeny. Není to živé načtení profilu ani HTTP validace rozsahu.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-08a3b4d6eabc8d3e"></a>
### `_validate_exclude_sources`

**ID:** `SYMBOL-08a3b4d6eabc8d3e` · **Umístění:** `backend/routers/export_report.py:11822`

```python
_validate_exclude_sources(body: 'ExportGenerateBody | None') -> list[str] | None
```

Před vydáním odkazu odmítne neznámé zdroje a vrátí jednorázové vynechání ve stabilním pořadí bez duplicit.

**Vstupy, výsledek, účinky a meze:** Vstup ExportGenerateBody nebo None. Bez těla/seznamu vrací None. Neznámé klíče proti původnímu registru→HTTP 422 s výčtem před DB zápisem. Jinak původní _normalize_excluded_sources, list nebo None. Na rozdíl od tolerantního interního normalizátoru neznámé přání potichu nezahazuje. Čisté čtení registru, bez preference/DB/cache změn. Volá generate_report před potvrzením. Původní helper i normalizátor vykonány s původními klíči, case-sensitive chybou a deduplikací; žádné HTTP rozhraní se nespustilo.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-6fa136bf79071cd8"></a>
### `_potvrzeni_sdileni`

**ID:** `SYMBOL-6fa136bf79071cd8` · **Umístění:** `backend/routers/export_report.py:11842`

```python
_potvrzeni_sdileni(body: 'ExportGenerateBody | None', now: datetime)
```

Rozliší potvrzení konkrétního vydání odkazu, výslovné odmítnutí a chybějící doklad staršího klienta.

**Vstupy, výsledek, účinky a meze:** Vstup volitelné tělo a now. sharing_acknowledged is False→422; is True→vrátí přesně předané now; jinak warning a None, kompatibilně neblokuje. Nezakládá token ani trvalý souhlas, není právní validátor. Pydantic bool ve vstupním schématu může některé běžné hodnoty převádět před tímto porovnáním identity. Caller musí helper zavolat před zápisem, generate_report to dělá. Původní tři větve a absence zápisů při odmítnutí skutečně ověřeny s paměťovým loggerem/DB.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-e30976610966021d"></a>
### `_kdo_potvrdil`

**ID:** `SYMBOL-e30976610966021d` · **Umístění:** `backend/routers/export_report.py:11911`

```python
_kdo_potvrdil(body: 'ExportGenerateBody | None', potvrzeno_v) -> str | None
```

Uloží známé tvrzení klienta o jeho verzi pouze společně se známým potvrzením vydání odkazu.

**Vstupy, výsledek, účinky a meze:** Vstup body a potvrzeno_v. Pokud chybí čas nebo tělo, vrací None. Jen string sharing_ack_client ořízne strip a vrátí neprázdný, ostatní None. Max32 je pravidlo Pydantic vstupního schématu před tímto helperem; po samotném trimu helper další limit nedělá. Nemá IO, nedoplňuje default a neověřuje pravost klienta. Volá generate_report. Původní helper/schema testovaly potvrzení, trim, prázdno a délku před trimem; nejde o kryptografické doložení APK.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-cb100ebd8738962c"></a>
### `generate_report`

**ID:** `SYMBOL-cb100ebd8738962c` · **Umístění:** `backend/routers/export_report.py:11944`

```python
generate_report(days: int=Query(default=14, ge=7, le=90), body: ExportGenerateBody | None=None, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db), request: Request=None)
```

Vydá dočasný bearer token k pozdějšímu sestavení reportu a vrátí plnou URL jen v této odpovědi.

**Vstupy, výsledek, účinky a meze:** Async days/query, volitelné tělo, current_user/db/request. Vezme now, striktně ověří vynechání, potvrzení a verzi klienta před jakýmkoli DB účinkem. Potom DELETE všech tokenů expires_at<now bez owner filtru, vytvoří token_urlsafe(32), SHA256, expiraci podle settings.report_token_ttl_hours (deklarovaný default48h) a ReportToken s účtem/dny/vynecháním/dokladem. Add/commit/refresh ID, teprve pak veřejná báze URL a DTO. Nevytváří HTML, neposílá zprávu příjemci, nemění intent a nemá idempotency klíč či vlastní rollback/catch. Chyba refresh nebo adresy může nastat po commit; opakování požadavku není obnovou stejného tokenu. Původní tělo/DTO/validátory vykonány na syntetickém token markeru, config/base poskytovatelích a RAM DB čítačích, SQL pouze PGcompile. Žádná skutečná DB transakce, random token, přístupový údaj, adresa instance či HTTP auth se nepoužily.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-c69b93dbafc4b357"></a>
### `VydanyOdkaz`

**ID:** `SYMBOL-c69b93dbafc4b357` · **Umístění:** `backend/routers/export_report.py:12037`

```python
VydanyOdkaz(BaseModel)
```

Popisuje stav jednoho dříve vydaného odkazu bez jeho plné URL či tokenu.

**Vstupy, výsledek, účinky a meze:** Pydantic pole id, period_days, created_at, expires_at, stav; revoked_at/last_accessed_at defaultNone, access_count0, excluded_sources[]. Časy i stav jsou řetězce, nikoli zde vynucený enum/datetime. Producent list_report_tokens počítá konkrétní tři stavy; seznam není přehledem příjemců nebo důkazem doručení. Třída nemá IO ani oprávnění a z hashovaného tokenu neobnovuje URL. Původní třída se vykonala s Pydanticem, seznamem a prázdnými hodnotami.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-f9108b700275f76b"></a>
### `VydaneOdkazyResponse`

**ID:** `SYMBOL-f9108b700275f76b` · **Umístění:** `backend/routers/export_report.py:12067`

```python
VydaneOdkazyResponse(BaseModel)
```

Zabalí seznam serverem určených stavů vydaných odkazů do pole odkazy pro mobil.

**Vstupy, výsledek, účinky a meze:** Pydantic pole odkazy:list[VydanyOdkaz] je povinné, může být[]. Neprovádí filtrování, řazení, stránkování ani obnovu URL. Producent list_report_tokens zajistí výběr účtu a limit; caller mobil používá ID k odvolání. Bez účinků, chybný DTO vstup odmítá Pydantic. Původní třída ověřena přes prázdný i naplněný seznam, nikoli živým API.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-e683ede5c856e01c"></a>
### `list_report_tokens`

**ID:** `SYMBOL-e683ede5c856e01c` · **Umístění:** `backend/routers/export_report.py:12073`

```python
list_report_tokens(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí nejvýše sto nejnovějších tokenových stavů vlastního účtu včetně dosud uložených prošlých a odvolaných.

**Vstupy, výsledek, účinky a meze:** Async current_user/db. SELECT owner/created_at DESC/LIMIT100. Každý řádek: revoked_at znám→zneplatnen, jinak expires_at<=now→vyprsel, jinak aktivni. Naivní časy helper _kdy označí UTC, aware offset ponechá. Access count None→0, vyloučené zdroje převede na stringy či[]. URL/token/hash/doklad potvrzení neposílá. Seznam není trvalý archiv: generate globálně uklízí prošlé řádky. Vlastní catch, stránkování nebo zápis nemá. Původní tělo/nestedhelper/DTO vykonány na RAM předvybraných řádcích, SQL owner/order/limit jen zkompilováno; skutečný serverový WHERE/LIMIT se netestoval.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-0d5cd6eb8c208fc9"></a>
### `list_report_tokens._kdy`

**ID:** `SYMBOL-0d5cd6eb8c208fc9` · **Umístění:** `backend/routers/export_report.py:12101`

```python
_kdy(hodnota) -> str | None
```

Sjednotí převod známých časových polí seznamu tokenů do ISO řetězců a zachová neznámé None.

**Vstupy, výsledek, účinky a meze:** Vstup hodnota. None→None; datetime bez tzinfo dostane UTC přes replace, datetime s tzinfo zachová vlastní offset a vrátí isoformat. Nejde o převod všech aware hodnot do UTC ani do profilu. Bez IO/stavu/catch, nevalidní vstup může vyvolat chybu. Closure definuje list_report_tokens a používá pro created/expires/revoked/lastAccess. Původní helper se vykonal uvnitř původního seznamu v None/naivní/aware větvích.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-78f9d421194b8791"></a>
### `RevokeReportTokenResponse`

**ID:** `SYMBOL-78f9d421194b8791` · **Umístění:** `backend/routers/export_report.py:12137`

```python
RevokeReportTokenResponse(BaseModel)
```

Potvrdí ID odvolaného tokenu a uložený čas jeho odvolání.

**Vstupy, výsledek, účinky a meze:** Pydantic požaduje id:int a revoked_at:str. Samotné DTO nepovoluje přístup k reportu ani neprovádí další revokaci; producent revoke_report_token zachová původní čas při opakování. Nemá IO. Původní odpověď ověřena s prvním i opakovaným odvoláním v RAM, bez skutečného tokenu.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-0b2831fcf83ad6b2"></a>
### `revoke_report_token`

**ID:** `SYMBOL-0b2831fcf83ad6b2` · **Umístění:** `backend/routers/export_report.py:12144`

```python
revoke_report_token(token_id: int, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db), request: Request=None)
```

Odvolá vlastní token, zaznamená první odvolání do auditu a vyžádá invalidaci cache účtu i při opakování.

**Vstupy, výsledek, účinky a meze:** Async token_id/current_user/db/request. SELECT současně ID a owner, nenalezen→404. Při revoked_atNone nastaví now, await AuditService.log(report.revoked,ID,period,IP a UA max 500), commit. Již odvolaný řádek ponechá datum a bez nového auditu/commitu. Vždy poté await invalidate_report_cache(account), vrátí DTO. Nemá vlastní catch/rollback; chyba auditu nebo commitu propaguje, chyba cíle invalidace může být až po commit. Nemůže odstranit již uloženou kopii příjemce. Původní tělo provedeno s RAM vybraným řádkem/auditem/commit/invalidation a actualHTTPException/DTO; nezaručuje se tím skutečná transakční atomicita ani filesystem výmaz. Veřejné čtení má samostatné tokenové ověření popsané jinde.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-fc1aa60d487fe6d8"></a>
### `export_cgm_csv`

**ID:** `SYMBOL-fc1aa60d487fe6d8` · **Umístění:** `backend/routers/export_report.py:12189`

```python
export_cgm_csv(days: int=Query(default=14, ge=1, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí CSV všech dotazem vybraných glykemických řádků v klouzavém okně, odděleně od pravidel klinického reportu.

**Současný kontrakt k 6. 11. 2026:** Asynchronní funkce nemá explicitní návratovou anotaci. `days` deklaruje výchozích `14` a meze `1–90`; `current_user` a `db: AsyncSession` jsou závislosti. Po zjištění zóny pro účet nastaví kontext reportu a sestaví začátek `UTC now − days`. Výběr má současně podmínku účtu, `GlucoseReading.is_deleted.is_(False)` a `timestamp >= since`; řadí vzestupně. Horní časovou mez ani další filtr rodiny zdroje, kvality nebo kalibrace toto tělo nepřidává. Deklarace modelu uvádí `is_deleted` jako `Boolean`, `nullable=False`, `server_default="false"`; tím není ověřen stav skutečné databáze nebo migrace.

**Výsledek a meze:** `csv.writer` zapisuje do `StringIO` sloupce `timestamp_utc`, `timestamp_local`, `glucose_mmol` a `source`. Použije původní `timestamp.isoformat()`, místní text s přesností na minuty, výraz `round(r.value, 2)` a náhradu `cgm` jen při chybějícím atributu `source`. Sestaví celý text v paměti a předá jej jako jeden textový kus do `StreamingResponse` s `text/csv` a přílohou. Název souboru používá systémové `datetime.now()`. Tělo nemá vlastní `catch` nebo opakování; neprovádí DB zápis. Tato revize neprovedla SQL, HTTP, export účtu ani klinický výpočet.

**Důkazy podle epoch:** Současná jednotka je nově přečtena celá ze zdroje; nové případy jsou **NOT_EXECUTED**. Historické doklady z 23. 10. 2026 o CSV/response iterátoru v RAM a syntetické SQL kompilaci zůstávají samostatnou starší epochou, nikoli novým během predikátu. Přesná bytová mapa z `ac289446…` do současného souboru sama nepropojuje starší SEM otisk `7893febf…`. Ostatní funkce a celý modul tímto přezkumem nově schváleny nejsou.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

<a id="symbol-12113ff28ade36fd"></a>
### `export_insulin_csv`

**ID:** `SYMBOL-12113ff28ade36fd` · **Umístění:** `backend/routers/export_report.py:12226`

```python
export_insulin_csv(days: int=Query(default=14, ge=1, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí CSV vybraných nesmazaných a neprostřikových dávkových záznamů od klouzavého začátku, bez přepočtu jejich částek.

**Vstupy, výsledek, účinky a meze:** Async days deklarované 14/1..90,current_user/db. Zóna profilu, since=UTCnow−days; SELECT owner/notdeleted/is_primeFalse/timestamp>=since/ASC bez horní meze a bez omezení jen na rapid či TDD typy. Sedm CSV sloupců: UTC/local timestamp, rawamount, insulin_type/name/source/pen_serial. Raw částku nezaokrouhluje; chybějící serial atribut→prázdný string, None writer také vypíše prázdně. Veškerý výsledek v StringIO před jediným StreamingResponse kusem, filename podle systémového data. Vlastní IOzápis/catch/retry nemá. Původní writer/response a SQLcompile ověřeny umělou dávkou 4.125U s čárkou/uvozovkami v názvu; žádný reálný údaj ani soubor se neexportoval.

**Souvislosti:** [Vydání a odvolání](../../technika/report-vydani-odkazu.md) · [CSV data a čas](../../technika/report-csv-presny-kontrakt.md) · [API](../../api/reporty.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).

