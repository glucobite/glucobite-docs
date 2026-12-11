# Reference času, formátování a skutečně podané dávky reportu

[Reference](../README.md) · [Modulový kontext](../../technika/report-cas-a-podane-davky.md) · [Reporty](../../technika/reporty.md)

Čtrnáct jednotlivých definic: třináct helperů a jeden řadicí callback. Původní těla vykonaná v izolovaném AST nosiči, překladač a hodiny výslovně nahrazené v paměti. Ponechaná interpretace TDD/kg není aktivní klinický návod HTML reportu.

## Modul `backend/routers/export_report.py`

<a id="symbol-f477dd1bb7d3c5de"></a>
### `to_local`

**ID:** `SYMBOL-f477dd1bb7d3c5de` · **Umístění:** `backend/routers/export_report.py:24`

```python
to_local(dt: datetime) -> datetime
```

Převede předaný okamžik do časové zóny aktuálního reportu.

**Vstupy, výsledek, účinky a meze:** None vrátí None, ačkoli anotace uvádí datetime. Naivní datetime výslovně označí UTC, ne místním časem procesu, a potom použije astimezone(_report_tz_var.get()). Časový údaj nemění na uloženém objektu. Čte ContextVar, sama jej nenastavuje a neresetuje. Volají časové popisky, denní/časové výpočty a exporty; předání chybného typu může selhat. Výchozí zóna kontextu je Europe/Prague, konkrétní entrypoint ji může nahradit profilem.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-c720ed9e38eb7761"></a>
### `fmt_time`

**ID:** `SYMBOL-c720ed9e38eb7761` · **Umístění:** `backend/routers/export_report.py:37`

```python
fmt_time(dt: datetime) -> str
```

Zobrazí okamžik jako hodiny a minuty v zóně reportu.

**Vstupy, výsledek, účinky a meze:** None dá pomlčku; jinak deleguje to_local a strftime HH:MM. Vstup je okamžik, výstup řetězec bez data, sekund a číselného offsetu. Dva podzimní okamžiky se stejnou místní hodinou mohou mít shodný text. Nemění zónu ani data; slouží časům příhod a dávek. Kontrakt převodu a chyby dědí z to_local.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-229fadbfd0312a24"></a>
### `fmt_datetime`

**ID:** `SYMBOL-229fadbfd0312a24` · **Umístění:** `backend/routers/export_report.py:44`

```python
fmt_datetime(dt: datetime) -> str
```

Doplní místní den a měsíc k časovému popisku reportu.

**Vstupy, výsledek, účinky a meze:** None dá pomlčku; jinak to_local a strftime DD.MM HH:MM. Výsledek nemá rok ani offset, není jednoznačný archivní timestamp ani ISO datum. Nemění vstup a neřeší příslušnost k období; tu určuje producent. Používají podrobné řádky událostí.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-6a15f028036d2be6"></a>
### `prague_period_start`

**ID:** `SYMBOL-6a15f028036d2be6` · **Umístění:** `backend/routers/export_report.py:59`

```python
prague_period_start(period_to_local: datetime, days: int) -> datetime
```

Najde UTC začátek požadovaného počtu místních kalendářních dní.

**Vstupy, výsledek, účinky a meze:** Přes název není vázaná na Prahu: odečte timedelta(days=days) od předaného lokálního datetime, nastaví místní půlnoc a teprve potom astimezone(UTC). Předpokládá vědomě zadaný aware ZoneInfo vstup. Sedm kalendářních dnů přes místní změnu času může znamenat 167 nebo 169 UTC hodin; nejde vždy o days×24. Days nevaliduje a nevrací konec období. Naivní vstup by se při astimezone opřel o zónu procesu, proto není rovnocenný podporovanému kontraktu. Volají hlavní jádro, _export_period_bounds a porovnání předchozího období.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-d0180574e148ee4b"></a>
### `tdd_kg_interp`

**ID:** `SYMBOL-d0180574e148ee4b` · **Umístění:** `backend/routers/export_report.py:80`

```python
tdd_kg_interp(tdd_kg: float) -> str
```

Vrátí ponechaný kompatibilní textový klíč pro TDD na kilogram.

**Vstupy, výsledek, účinky a meze:** Při tdd_kg<0,5 volí low, při <=0,7 normal, jinak high; vrací výsledek _tr. Jednotka vstupu je U/kg/den. Není validátor fyziologických hodnot ani klinicky schválené doporučení. Jádro stále plní advanced.user_profile.tdd_per_kg_interp, ale současný HTML renderer toto staré pole nečte a používá vlastní doložený popis. Starý normativní komentář se nepřebírá do aktuálního návodu; NaN v porovnáních může skončit v high. Zde ověřen výběr klíče, ne původní katalogový medicínský text.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-58925685cf5619ac"></a>
### `_tr`

**ID:** `SYMBOL-58925685cf5619ac` · **Umístění:** `backend/routers/export_report.py:295`

```python
_tr(key: str, **values) -> str
```

Předá reportový textový klíč překladači jazyka aktuálního výpočtu.

**Vstupy, výsledek, účinky a meze:** Čte _report_locale_var, zavolá translator(locale) a jeho výsledek s key a hodnotami values. Sama klíče nenormalizuje, neescapuje a neřeší fallback nebo chybu chybějícího klíče; ty vlastní překladač. Není veřejnou volbou jazyka HTML reportu. V testu měl překladač výslovný nosič a ověřilo se předání kontextu a hodnot, nikoli nové vykonání katalogů.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-3fec45acea43fdee"></a>
### `_fmt_units`

**ID:** `SYMBOL-3fec45acea43fdee` · **Umístění:** `backend/routers/export_report.py:300`

```python
_fmt_units(value: float, *, locale: str) -> str
```

Zkrátí desetinný zápis připravené inzulinové dávky.

**Vstupy, výsledek, účinky a meze:** Float(value) zaokrouhlí Python round na jedno místo, vypíše jedno místo a odstraní koncové nuly/tečku. Text -0 změní na 0. Locale začínající cs bez ohledu na velikost písmen použije čárku, jinak tečku; výslovné None není platná locale a selže. Vrací číslo bez jednotky U, kterou přidává text volajícího. Neomezuje dávku, nezaokrouhluje léčebný návrh a není finite validátorem. Používá _bolus_observed_summary a formatter rozdílu.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-fa5f202ccad43a30"></a>
### `_mmol_d85`

**ID:** `SYMBOL-fa5f202ccad43a30` · **Umístění:** `backend/routers/export_report.py:308`

```python
_mmol_d85(value: float) -> str
```

Vypíše glykemickou hodnotu či mez vždy na jedno desetinné místo.

**Vstupy, výsledek, účinky a meze:** Převede float(value), naformátuje .1f a při kontextovém jazyce začínajícím cs nahradí tečku čárkou. Nepravdivý jazyk kontextu použije cs. Známé 4 tak vytiskne 4,0 nebo 4.0; na rozdíl od _fmt_units neodstraňuje desetinnou nulu. Jednotku mmol/L připojuje okolní text. Nemění výpočet prahu a nevaliduje konečnost; používají texty reportových vzorců.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-be7b1e1d7f685f76"></a>
### `_fmt_units_delta`

**ID:** `SYMBOL-be7b1e1d7f685f76` · **Umístění:** `backend/routers/export_report.py:316`

```python
_fmt_units_delta(delta: float, *, locale: str) -> str
```

Vypíše rozdíl podané a přijaté dávky s výslovným znaménkem.

**Vstupy, výsledek, účinky a meze:** Převede float a nejprve round na jedno místo. Zaokrouhlená nula včetně malé záporné hodnoty dá ±0; kladná má +, záporná znak minus U+2212 a absolutní hodnotu přes _fmt_units. Vrací číslo bez jednotky. Například -0,5 vypíše −0,5 v cs. Neprovádí korekci dávky ani posouzení významnosti; malý nenulový rozdíl může být zobrazenou nulou.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-b2652f035351dad6"></a>
### `_bolus_observed_summary`

**ID:** `SYMBOL-b2652f035351dad6` · **Umístění:** `backend/routers/export_report.py:329`

```python
_bolus_observed_summary(rows, *, locale: str | None=None) -> dict
```

Shrne přijaté návrhy s doloženým množstvím skutečně podaného inzulinu.

**Vstupy, výsledek, účinky a meze:** Rows jsou řádky návrhů s actual_dose (přijato), observed_dose (pozorováno/podáno) a created_at. Nepřítomné/neznámé actual vyloučí, neznámé observed mezi přijatými započte do observed_missing_count. Známé nuly jsou platné. Rozdíl observed−actual zaokrouhlí každému řádku na 1 místo; počet odlišných i průměr vychází z těchto zaokrouhlených rozdílů. Průměr není override přijaté−navržené dávky. Počty a průměr používají všechny způsobilé řádky, seznam jen nejnovějších 20, známá created_at před neznámou, shody stabilně. Items nesou ISO datum nebo None, dvě dávky, rozdíl a překládaný text. Neprovádí párování návrhu s perem ani DB dotaz; volá se z _build_report_data_core při sestavení bolus_assistant. Smíšené naivní/aware časy při řazení mohou selhat. Jazyk argumentem má přednost před kontextem; prázdná volba použije kontext/cs. Vrací nový slovník, řádky nemění.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-77fa9c3976ed240f"></a>
### `_bolus_observed_summary.lambda#1`

**ID:** `SYMBOL-77fa9c3976ed240f` · **Umístění:** `backend/routers/export_report.py:347`

```python
lambda b
```

Určí řazení záznamů skutečně podané dávky podle času vytvoření návrhu.

**Vstupy, výsledek, účinky a meze:** Key callback dostává řádek b a vrací dvojici (created_at is not None, created_at). Rodič sorted(reverse=True) řadí známé nejnovější časy před neznámými, potom ořízne seznam na 20. Při rovnosti Python zachová původní pořadí. Callback nepracuje s časem pozorované dávky a sám nic neořezává. Created_at musí být porovnatelný; nelze libovolně míchat aware a naive datetime.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-79806e5eb149d134"></a>
### `_report_tz`

**ID:** `SYMBOL-79806e5eb149d134` · **Umístění:** `backend/routers/export_report.py:376`

```python
_report_tz() -> ZoneInfo
```

Vrátí objekt aktuální časové zóny reportového kontextu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrátí _report_tz_var.get(); sám profil nečte, zónu neověřuje a nemění kontext. Default při jeho vytvoření je REPORT_TZ. Používají lokální den, okna a další výpočty. Odpovědnost za nastavení konkrétního uživatele má entrypoint; přímý test defaultu není doklad všech jeho cest.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-c89cf8df34f46cb3"></a>
### `_report_tz_sql`

**ID:** `SYMBOL-c89cf8df34f46cb3` · **Umístění:** `backend/routers/export_report.py:381`

```python
_report_tz_sql() -> str
```

Vrátí název aktuální reportové zóny pro databázové výrazy.

**Vstupy, výsledek, účinky a meze:** Vrací přímo _report_tz_var.get().key, obvykle IANA řetězec. Sám neprovede SQL ani nový dotaz. Potřebuje objekt s key, tedy ne libovolný pevný datetime.timezone offset. Volají SQL výběry s func.timezone; funkce neobsahuje autorizaci účtu.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

<a id="symbol-ff973f80470e4fcf"></a>
### `_local_today_report`

**ID:** `SYMBOL-ff973f80470e4fcf` · **Umístění:** `backend/routers/export_report.py:387`

```python
_local_today_report() -> date
```

Zjistí nynější kalendářní den v zóně reportu.

**Vstupy, výsledek, účinky a meze:** Volá datetime.now(_report_tz()).date(). Čte hodiny a ContextVar, nikoli datum procesu přes date.today. Výsledek se používá pro věk, roky DM1, stáří laboratorního odběru a snapshotový den. Neurčuje sám celé reportové období ani nenastavuje zónu. Ve zdejším ověření měl clock výslovně zmrazený nosič, takže shoda dat neprokazuje čtení živého serverového času.

**Souvislosti:** [Čas, dávky a jednotky](../../technika/report-cas-a-podane-davky.md), [jazyk](../../technika/jazyk-reportu.md), [sestavení stránky](../../technika/report-skladani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-export-cas-20261023).

