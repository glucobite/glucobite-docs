# Časové testy reportových skupin a denních popisků

**Vlastník oblasti:** backend / reportové časové testy.  
**Stav ověření:** celý současný modul ručně přečten 6. listopadu 2026; source-only, `NOT_EXECUTED`. Neproběhl pytest, sběr případů, import aplikace, DB, HTTP nebo časový či klinický výpočet.

| Zdroj | Úplný rozsah | SHA-256 |
|---|---|---|
| `backend/tests/test_report_timezone.py` | `1–244`, `12681` bajtů | `0f7b79d136251779b93d6230fd253ccc873bf6a38492d9b1774db40b22908ee4` |

[Reference](../README.md) · [Druhy důkazů](../../vyvoj/testovani.md) · [Grafy reportu](../backend/report-grafy.md) · [Jazyk reportu](../../technika/jazyk-reportu.md)

Modul má **15 testovacích funkcí a deset podpůrných definic**: osm pomocných funkcí či metod a dvě třídy. Samostatná module-discovery položka není další test. Jeden případ je `async`; parametrizace zde není. Počet definic není výsledek sběru nebo běhu.

Všechny časy níže jsou explicitně vytvořené syntetické testové okamžiky. Číselné hodnoty zdravotních řad, TDD, účetní argument a číselné metrické očekávání zůstávají označené symboly jako `V_EXPECT`; nejde o skutečné hodnoty nebo konfigurační defaulty. Při popisu se nepřepočítává klinický algoritmus a pole jako `min_cgm` či `detected` se uvádějí jen jako softwarové klíče asercí. Komentáře a docstringy byly neprůhledné.

<a id="local-pymodule-backend-tests-test-report-timezone-py"></a>
## Modul a rozsah importů

**Existující klíč:** `LOCAL:PYMODULE:backend/tests/test_report_timezone.py`, původ `pracovni/registry/moduly-python.json` → `/821`.

Na úrovni modulu se importují reportové helpery `_agp_block_index`, `_calc_block_stats`, `_calc_fasting_stats`, `_calc_heatmap`, `_calc_night_safety`, `detect_dawn_phenomenon`, `detect_hypo_events`, `to_local` a statistický `_prague_day_str`. Jejich implementace, skutečná data a konfigurace se nečetly. Není zde místní importní skip nebo catch. Vnější import může selhat či mít účinky ještě před fixture; prázdná lokální fixture neprokazuje bezpečnost celého importu.

Neasynchronní testy jsou bez parametrů a explicitního doménového návratu. Asynchronní případ očekává možnost `await`; konfigurace pytest async podpory není tímto zdrojem nově ověřená. Vlastní případy nemají catch pro chyby importovaných helperů. Všechny dále uvedené výsledky jsou pouze **assert contracts, `NOT_EXECUTED`**.

## Hodinová mapa a časové bloky

<a id="symbol-974600bbad75a354"></a>
### 1. Letní buňka mapy

**ID:** `SYMBOL-974600bbad75a354` · `test_heatmap_prague_cell_summer`, `81–88`.

Tři syntetické řádky mají UTC časy 15. července 2026 `23:30`, `23:35`, `23:40`; jejich číselné hodnoty jsou chráněné fixture. Po `_calc_heatmap` musí mít vybraná buňka `(weekday=3, hour=1)` `count=3` a buňka `(weekday=2, hour=23)` `count=0`. Neověřuje každou buňku nebo všechny statistiky mapy.

<a id="symbol-76c66d1d4de04c10"></a>
### 2. Zimní buňka mapy

**ID:** `SYMBOL-76c66d1d4de04c10` · `test_heatmap_prague_cell_winter_dst`, `91–97`.

Dva řádky pro 15. ledna 2026 `23:30` a `23:35 UTC` musí dát `count=2` v `(4, 0)` a `count=0` v `(3, 23)`. Název obsahuje `dst`, ale tento konkrétní vstup je v lednu; nejde o samostatný průchod okamžikem změny času.

<a id="symbol-94ebca3fe8476a75"></a>
### 3. Letní noční a denní blok

**ID:** `SYMBOL-94ebca3fe8476a75` · `test_night_block_uses_prague_hour_summer`, `104–113`.

Pro dva řádky z 15. července `20:30` a `12:00 UTC` volá `_calc_block_stats` s okny `22–6` a `6–22`. Oba výsledky musí mít `reading_count=1`; každý `avg_cgm` se porovnává se svou pevnou chráněnou očekávanou hodnotou z řádků `111` a `113`. Zde se číselné průměry nevyhodnocují ani nevydávají za klinickou mez.

<a id="symbol-5f473dfe76017f75"></a>
### 4. Zimní noční blok

**ID:** `SYMBOL-5f473dfe76017f75` · `test_night_block_uses_prague_hour_winter_dst`, `116–122`.

Dva řádky z 15. ledna `21:30` a `05:30 UTC` se předají do okna `22–6`. Aserce požaduje `reading_count=1` a konkrétní chráněný `avg_cgm`. Nezkouší denní větev nebo všechny přechody mezi hodinami.

<a id="symbol-b6b4baf492789b94"></a>
### 5. Explicitně zvolené večerní okno

**ID:** `SYMBOL-b6b4baf492789b94` · `test_night_safety_prague_window`, `125–135`.

Použije dvě červencové časové fixture `20:30` a `12:00 UTC`, prázdné `rapid_doses` a explicitní softwarový název `denni_okna.POZDNI_VECER`. Očekává konkrétní chráněný `min_cgm`. Druhé volání bez explicitního `okno` musí mít `min_cgm is None`. Hodnota a definice importované konstanty, skutečné dávky nebo význam všech výchozích oken se zde nečetly.

<a id="symbol-b1ac0ba6b27b5ba2"></a>
### 6. Asynchronní výběr času pro statistiku nalačno

**ID:** `SYMBOL-b1ac0ba6b27b5ba2` · `test_fasting_window_uses_prague_hour`, `142–160`.

Vytvoří tři řádky pro 13.–15. červenec `01:30 UTC` a tři další řádky pro stejné dny `04:30 UTC`. Hodnoty řady, účetní argument a `avg_tdd` zůstávají symbolické. `_calc_fasting_stats` dostane `FakeDb` se dvěma prázdnými `FakeResult`, prázdný další seznam a období od 12. července `22:00 UTC` do 16. července `22:00 UTC`.

Po `await` vyžaduje `days_with_fasting_data=3` a dvě pevná chráněná očekávání `median_fasting_cgm` a `avg_fasting_cgm` na řádcích `159–160`. Test neověřuje SQL dotaz, transakci, skutečnou DB nebo oprávnění účtu. Připravené dvě odpovědi omezují dostupnou fake frontu; neexistuje závěrečná aserce, že byly spotřebované právě dvě odpovědi.

## Pětiminutový index a událostní pole

<a id="symbol-f1606c95d3d73957"></a>
### 7. Letní index slotu

**ID:** `SYMBOL-f1606c95d3d73957` · `test_agp_slot_prague_summer`, `167–170`.

Pro `2026-07-15 23:30 UTC` požaduje rovnost `_agp_block_index` s doslovným výrazem `(1*60+30)//5` a nerovnost s `(23*60+30)//5`. Výrazy se zde nepřepočítávaly. Je to test importovaného pětiminutového helperu; neprokazuje aktuální specifikaci celého aktivního AGP reportu.

<a id="symbol-1ab3eb00e9ccc95b"></a>
### 8. Zimní index slotu

**ID:** `SYMBOL-1ab3eb00e9ccc95b` · `test_agp_slot_prague_winter_dst`, `173–175`.

Pro `2026-01-15 23:30 UTC` požaduje rovnost s `(0*60+30)//5`. Není zde druhá nerovnost z letního případu ani samostatné nezávislé ověření časové knihovny.

<a id="symbol-49977a8117ecb851"></a>
### 9. Letní lokální pole detekované události

**ID:** `SYMBOL-49977a8117ecb851` · `test_hypo_event_nocturnal_prague_summer`, `182–192`.

Od `2026-07-15 22:00 UTC` vytvoří pět řádků v pětiminutových odstupech a připojí další v `22:25 UTC`; numerické hodnoty jsou chráněné fixture. Po `detect_hypo_events` vyžaduje jednu událost, `hour=0`, `nocturnal is True` a `start_local="00:00"`. Jde o pole testovacího výsledku, ne posouzení skutečné hypoglykémie nebo prahů detektoru.

<a id="symbol-283a23b349efb735"></a>
### 10. Zimní lokální pole detekované události

**ID:** `SYMBOL-283a23b349efb735` · `test_hypo_event_nocturnal_prague_winter_dst`, `195–203`.

Pět pětiminutových řádků začíná `2026-01-15 23:30 UTC` a další řádek je v `23:55 UTC`. Aserce požadují jednu událost, `hour=0` a `nocturnal is True`. Na rozdíl od letního případu není aserce `start_local`.

<a id="symbol-848166b215630399"></a>
### 11. Dvě časové fixture pro ranní výsledek

**ID:** `SYMBOL-848166b215630399` · `test_dawn_windows_prague_summer`, `210–218`.

Dva řádky z 16. července `00:30` a `03:00 UTC` se předají do `detect_dawn_phenomenon`. Výsledek musí mít dvě pevná chráněná očekávání `baseline` a `dawn_avg` a `detected is True`. Nepřepočítává se jejich rozdíl a nevzniká medicínské nebo léčebné doporučení. Implementace detektoru zůstává mimo rozsah.

## Datumové popisky a vzájemná konzistence

<a id="symbol-cd1d57f4c2e68946"></a>
### 12. Letní datum při rozdílu UTC a místního dne

**ID:** `SYMBOL-cd1d57f4c2e68946` · `test_daily_tir_prague_bucket_summer`, `225–227`.

`_prague_day_str` pro `2026-07-15 23:30 UTC` musí vrátit `2026-07-16`. Karta popisuje tento konkrétní datumový řetězec, nikoli celou denní statistiku TIR.

<a id="symbol-baa673315e4fe669"></a>
### 13. Zimní datum

**ID:** `SYMBOL-baa673315e4fe669` · `test_daily_tir_prague_bucket_winter_dst`, `230–232`.

Pro `2026-01-15 23:30 UTC` musí `_prague_day_str` vrátit `2026-01-16`. Ani tento lednový vstup sám nezkouší okamžik přechodu letního času.

<a id="symbol-4ab59995f24c84ca"></a>
### 14. Polední UTC datum

**ID:** `SYMBOL-4ab59995f24c84ca` · `test_daily_tir_midday_stays_same_day`, `235–236`.

Pro `2026-07-15 12:00 UTC` musí vrátit `2026-07-15`. Jiná pásma, dny a typy vstupu se v tomto případu neověřují.

<a id="symbol-2d270fbbf4ad2d9d"></a>
### 15. Shoda statistického dne s reportovým převodem

**ID:** `SYMBOL-2d270fbbf4ad2d9d` · `test_daily_tir_aligned_with_report_to_local`, `239–244`.

Pro pět explicitních UTC okamžiků vyžaduje vztah `_prague_day_str(ts) == to_local(ts).date().isoformat()`: 15. července `23:30`, 15. ledna `23:30`, 15. července `21:59`, 29. března `00:30` a 25. října `00:30`, vše roku 2026. Jde o shodu dvou importovaných cest, nikoli nezávislý oracle jejich správnosti. Každý okamžik je iterací jedné funkce se stejným ID, ne novým testovým ID.

## Vlastní pomocné definice a náhrady

<a id="symbol-68c15b5177114364"></a>
### `setup_schema`

**ID:** `SYMBOL-68c15b5177114364` · `40–42`, dekorátor `39`.

Session fixture bez parametrů s jediným `yield` bez hodnoty. Dekorátor uvádí pouze `scope="session"`, ne explicitní `autouse`. Vlastní tělo nevytváří DB ani neprovádí úklid. Vnější fixture a konfigurace se nečetly; absence operace v této fixture neprokazuje, že skutečný import aplikace je bez účinků.

<a id="symbol-ca2ba203f993fe4e"></a>
### `_r`

**ID:** `SYMBOL-ca2ba203f993fe4e` · `46–47` · **Rozhraní:** `ts: datetime`, `value: float` → `SimpleNamespace`.

Vytvoří nový objekt se dvěma atributy `timestamp` a `value`. Anotace nejsou runtime validace. Helper nemá IO, normalizaci, vlastní catch nebo úklid; slouží konstrukci řádkových fixture napříč testy. Nejde o ORM model nebo uložení měření.

<a id="symbol-72d6f19ea1b589e8"></a>
### `_utc`

**ID:** `SYMBOL-72d6f19ea1b589e8` · `50–51` · **Rozhraní:** `y, m, d, hh`, volitelné `mm=0` → `datetime`.

Předá složky konstruktoru `datetime` a explicitní `tzinfo=timezone.utc`. Nečte aktuální hodiny a nepřevádí už existující lokální údaj. Nemá vlastní validaci kalendáře nebo catch; chyby konstruktoru propagují. Časy ve všech případech výše pocházejí z těchto explicitních volání, nikoli ze skutečných dat.

<a id="symbol-766361663d5f7861"></a>
### `FakeResult`

**ID:** `SYMBOL-766361663d5f7861` · `54–59`.

Lokální třída výsledku s konstruktorem a metodou `fetchall`, určená pouze pro fake frontu asynchronního případu 6. Neprovádí query a nedeklaruje jiné DB metody. Rozsah náhrady nedokládá kompatibilitu se všemi výsledky skutečného driveru.

<a id="symbol-7fa9f5d532e036f9"></a>
### `FakeResult.__init__`

**ID:** `SYMBOL-7fa9f5d532e036f9` · `55–56` · **Vstup:** `fetchall=None`.

Uloží předaný objekt do `_fetchall`; pouze pro `None` vytvoří nový prázdný seznam. Neprovádí kopii jiného předaného objektu ani jeho typovou validaci. Účinkem je lokální stav instance, bez IO či úklidu.

<a id="symbol-f4b776f833e77a97"></a>
### `FakeResult.fetchall`

**ID:** `SYMBOL-f4b776f833e77a97` · `58–59` · **Rozhraní:** bez dalších parametrů, vrací `list(self._fetchall)`.

Vytváří seznam z uloženého objektu. Nemění vlastní frontu DB a nevytváří záznamy. Neiterovatelný nebo chybující zdroj může selhat při konstrukci seznamu; metoda nemá vlastní catch.

<a id="symbol-ee8e4872aea02970"></a>
### `FakeDb`

**ID:** `SYMBOL-ee8e4872aea02970` · `62–70`.

Třída drží frontu předem připravených výsledků. Má pouze konstruktor a asynchronní `execute`; neobsahuje DB připojení, commit, rollback, dotazový filtr nebo autentizaci. Její životnost je lokální pro testovací instanci, bez otevřeného DB prostředku k zavření.

<a id="symbol-9d82fdf90db36998"></a>
### `FakeDb.__init__`

**ID:** `SYMBOL-9d82fdf90db36998` · `65–66` · **Vstup:** `results`.

Uloží `list(results)` jako `_results`, tedy vlastní seznam s původními odkazy na výsledkové objekty. Není to hluboká kopie. Nemá další validaci, IO nebo catch; chyby vytvoření seznamu propagují.

<a id="symbol-ee1c8bb9a126c151"></a>
### `FakeDb.execute`

**ID:** `SYMBOL-ee1c8bb9a126c151` · `68–70` · **Rozhraní:** `async execute(*args, **kwargs)`.

Argumenty dotazu ignoruje. Po zpracování korutiny nejprve asercí vyžaduje neprázdnou frontu a poté odebere a vrátí první výsledek přes `pop(0)`. Nemá vlastní `await`, síť nebo DB operaci. Každé úspěšné vykonání těla korutiny odebere jeden prvek z lokální fronty; samotné vytvoření korutiny ji nemění. Prázdnou frontu kontroluje aserce před odebráním; její selhání není skutečnou chybou DB. Neověřuje SQL, počty ponechaných výsledků po testu ani transakce.

<a id="symbol-2993f1d46108d9cc"></a>
### `_heatmap_cell`

**ID:** `SYMBOL-2993f1d46108d9cc` · `77–78` · **Rozhraní:** `hm: dict`, `wd: int`, `h: int` → `dict`.

Vrátí první položku `hm["grid"]`, jejíž `weekday` a `hour` odpovídají vstupům. Používají jej jen případy mapy. Není zde fallback, řazení nebo kontrola schématu; chybějící klíče mohou selhat a nenalezená položka vyčerpá `next` bez výchozí hodnoty. Helper sám nepočítá statistiku mapy ani nečte data.

## Identity a meze důkazu

Současný celý soubor odpovídá uloženému deskriptoru `0f7b79…`, `12681` bajtů a `244` řádků. Jeden LOCAL klíč, 25 symbolových ID, jejich přesné cesty, hranice a vlastní class/parent kontext se zachovávají. Není vytvořen alias pouze podle názvu ani nové ID za řádek fixture nebo iteraci. Přesná historická vazba prvního per-ID RAW capture na byte epochu není tímto krokem samostatně doložená; nové čtení se vztahuje k celému současnému testovacímu modulu.

Všechny aserce a chráněná numerická očekávání zůstávají `NOT_EXECUTED`. Příručka neprokazuje výpočetní ani klinickou správnost importovaných detektorů, skutečnou DB, obsah konfigurace, chování všech časových pásem nebo aktuální AGP specifikaci. Implementace importovaných helperů a `denni_okna` nebyly čtené a žádná reálná řada, účet, credential, konfigurace nebo prostředí se neotevřely.
