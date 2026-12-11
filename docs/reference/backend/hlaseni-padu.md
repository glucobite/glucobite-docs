# Serverové přijetí hlášení pádu

[Reference](../README.md) · [Diagnostické cesty](../../technika/diagnostika-mobil.md) · [Hlášení pádu](../../technika/hlaseni-padu.md)

**Datovaná zdrojová delta 5. 11. 2026:** Aktuálně byl dočten handler a dvě logovací/redakční pomocné funkce. Šest dalších přijatých rolí se znovu použilo přes přesnou shodu vlastních regionů s otisky z 29. 10.; jejich těla ani staré vykonané kontroly se neopakovaly. Staré lokátory u těchto šesti karet patří původnímu přezkumu; aktuální rozsahy jsou CrashReportRequest 76–82, CrashReportResponse 85–86, bezi_testy 192–205, smtp_configured 208–215, email_nastaven 218–221, _send_crash_email 224–262. Nejde o nový celý SMTP, mobilní nebo provozní test.

## Jak spolu části souvisejí

Endpoint přijme omezený diagnostický payload i bez povinného přihlášení, vyčistí a zkrátí textová pole a zkusí jej předat provoznímu e-mailu. Je to best-effort kanál: klient dostane bezpečnou odpověď i při chybějící konfiguraci nebo chybě SMTP. V tomto modulu není trvalá fronta ani opakování. Úspěšné HTTP proto není potvrzením doručení.

## Modul `backend/routers/crash_report.py`

<a id="symbol-47954da53de8006d"></a>
### `CrashReportRequest`

**ID:** `SYMBOL-47954da53de8006d` · **Zdroj:** `backend/routers/crash_report.py`, řádky 76–82.

```python
CrashReportRequest(BaseModel)
```

**Účel:** Definuje přijímaný payload hlášení pádu aplikace.

**Vstupy:** Šest řetězců s prázdným výchozím textem: app_version, platform, device, error, stack_trace a extra.

**Výsledek:** Validovaný model pro submit_crash_report.

**Postup:** Pydantic ověří řetězcové typy; model sám nemá Field délkové limity, ořez provede handler.

**Vedlejší účinky:** Model sám data neposílá ani neukládá.

**Chyby a meze:** Validace délky není anonymizace; model může obsahovat osobní nebo zdravotní informace vložené klientem.

**Volající a návaznosti:** Používá jej POST /crash-report.

**Životní cyklus:** Veřejný vstupní kontrakt endpointu; další čistění probíhá až v handleru.

<a id="symbol-d935fdf330b218cc"></a>
### `CrashReportResponse`

**ID:** `SYMBOL-d935fdf330b218cc` · **Zdroj:** `backend/routers/crash_report.py`, řádky 85–86.

```python
CrashReportResponse(BaseModel)
```

**Účel:** Vrací uživatelsky bezpečnou zprávu po přijetí hlášení pádu.

**Vstupy:** Textové pole message z handleru.

**Výsledek:** Jednopoložkový model odpovědi.

**Postup:** Datový model bez vlastní logiky.

**Vedlejší účinky:** Nemá vlastní vedlejší účinky.

**Chyby a meze:** Odpověď 200 může znamenat SMTP odeslání, tichou chybu odeslání nebo konfigurační fallback; sama nepotvrzuje doručení ani archivaci payloadu.

**Volající a návaznosti:** Vrací jej submit_crash_report.

**Životní cyklus:** Veřejný výstupní kontrakt best-effort kanálu hlášení.

<a id="symbol-999a4d104899285c"></a>
### `submit_crash_report`

**ID:** `SYMBOL-999a4d104899285c` · **Aktuální zdroj:** `backend/routers/crash_report.py`, řádky 95–146; vlastní delta čtení 5. 11. 2026.

```python
async def submit_crash_report(body: CrashReportRequest, _rl: None = Depends(crash_report_rate_limit), user=Depends(get_current_user_optional), db: AsyncSession = Depends(get_db)) -> CrashReportResponse:
```

**Účel:** Přijme diagnostiku pádu i bez povinného přihlášení a pokusí se ji předat provoznímu e-mailu.

**Vstupy:** Validovaný CrashReportRequest, rate-limit dependency, volitelně rozpoznaný uživatel a databázová session pro kontrolu souhlasu.

**Výsledek:** CrashReportResponse po dokončení příslušné větve; fallback nebo SMTP received odpověď není doklad doručení. Výjimky před blokem zachycení chyb nakonfigurovaného SMTP se mohou propagovat.

**Postup:** Je-li user přítomen a consent_enforced zapnuté, ověří crash_reports a bez něj vrátí suppressed. Jinak ořízne app_version/platform/device/error/stack_trace/extra na 100/50/100/2000/5000/1000 a předá bleach.clean. Zaloguje metadata verze a platformy. Pokud email_nastaven() není pravdivé, nejprve await _send_crash_email(sanitized), pak _zaloguj_ocistene(sanitized) a vrátí ZPRAVA_BEZ_EMAILU. S konfigurací volá SMTP helper v try/catch a po případném logger.error vrací received. Šest dalších přijatých těl nebylo znovu posuzováno.

**Vedlejší účinky:** Může číst souhlas z DB a delegovat poštovní pokus. Nová logovací větev bez nastaveného e-mailu předává logger.warning app_version/platform, redigovaný error do 500 znaků s collapse_ws=True a stack_trace do 2000 znaků, telemetry=False. To je zdrojový argument loggeru, nikoli důkaz logové trasy, vypnutí všech telemetrií, trvalého archivu nebo doručení.

**Chyby a meze:** Bleach není obecná anonymizace. Chyba souhlasu, první čekání ve větvi bez nastaveného e-mailu nebo redakčního delegovaného helperu vzniká mimo blok zachycení chyb nakonfigurovaného SMTP a může přerušit náhradní zpracování. SMTP catch stále loguje surový str(exc). Není nová fronta, retry nebo univerzální redakční záruka.

**Volající a návaznosti:** Veřejný endpoint POST /crash-report; může jej volat přihlášený i nepřihlášený klient.

**Životní cyklus:** Best-effort požadavek v rámci jedné HTTP obsluhy; po odpovědi zde není doložená pending fronta.

**Ruční případ CRASH-DELTA-01 — NOT_EXECUTED:** Symbolická větev bez nastaveného e-mailu: email_nastaven() je False a první await _send_crash_email vyhodí výjimku. _zaloguj_ocistene a náhradní odpověď se po této výjimce nedosáhnou; audit nic nevolal.

<a id="symbol-0ff1a26216943793"></a>
### `bezi_testy`

**ID:** `SYMBOL-0ff1a26216943793` · **Zdroj:** `backend/routers/crash_report.py`, řádky 192–205.

```python
bezi_testy() -> bool
```

**Účel:** Rozpozná procesní příznaky, podle nichž se má při testech potlačit crash-report SMTP.

**Vstupy:** Nemá parametry; čte proměnné prostředí PYTEST_CURRENT_TEST a PYTEST_VERSION.

**Výsledek:** True, pokud je přítomen alespoň jeden z těchto příznaků.

**Postup:** Vyhodnotí pravdivost dvou environment hodnot a spojí ji logickým or.

**Vedlejší účinky:** Nic neposílá ani nemění.

**Chyby a meze:** Jde o heuristický procesní guard, nikoli kryptograficky nebo frameworkem garantovanou detekci všech testovacích běhů.

**Volající a návaznosti:** Používá jej smtp_configured; email_nastaven jej úmyslně nepoužívá.

**Životní cyklus:** Čte prostředí při každém volání, na rozdíl od modulových SMTP konstant.

<a id="symbol-ef0dec153de8e032"></a>
### `smtp_configured`

**ID:** `SYMBOL-ef0dec153de8e032` · **Zdroj:** `backend/routers/crash_report.py`, řádky 208–215.

```python
smtp_configured() -> bool
```

**Účel:** Rozhodne, zda aktuální obsluha crash reportu smí zkusit SMTP odeslání.

**Vstupy:** Procesní test guard; SMTP_HOST a CRASH_REPORT_EMAIL_TO oříznuté při importu; SMTP_USER a SMTP_PASSWORD načtené bez strip.

**Výsledek:** False při rozpoznaném pytest markeru; jinak True při pravdivosti hostu, uživatele, hesla a příjemce. Whitespace-only user/password zůstávají pravdivé.

**Postup:** Nejprve vrátí False při bezi_testy, jinak logicky spojí povinné hodnoty.

**Vedlejší účinky:** Neověřuje síť, přihlášení, příjemce ani dostupnost SMTP.

**Chyby a meze:** SMTP_FROM není podmínkou, protože odesílatel má fallback na SMTP_USER. True není důkaz budoucího doručení.

**Volající a návaznosti:** Používá jej _send_crash_email. submit_crash_report před prvním voláním helperu používá samostatný email_nastaven bez testovacího guardu.

**Životní cyklus:** Konfigurační hodnoty jsou načteny při importu; testovací proměnné se čtou při volání.

<a id="symbol-d5ade1ccaa947e0b"></a>
### `email_nastaven`

**ID:** `SYMBOL-d5ade1ccaa947e0b` · **Zdroj:** `backend/routers/crash_report.py`, řádky 218–221.

```python
email_nastaven() -> bool
```

**Účel:** Poskytuje verzi konfiguračního příznaku crash e-mailu bez testovacího potlačení pro veřejnou mapu modulů.

**Vstupy:** SMTP_HOST a CRASH_REPORT_EMAIL_TO oříznuté při importu; SMTP_USER a SMTP_PASSWORD načtené bez strip.

**Výsledek:** True při pravdivosti všech čtyř hodnot.

**Postup:** Převede logické and povinných hodnot na bool.

**Vedlejší účinky:** Nic neodesílá a nekontroluje síť.

**Chyby a meze:** Na rozdíl od smtp_configured ignoruje bezi_testy. Whitespace-only user/password jsou pravdivé, true tedy není důkaz použitelné konfigurace ani odeslání.

**Volající a návaznosti:** Dynamicky jej volá version_info._crash_email_nastaveno.

**Životní cyklus:** Procesní konfigurace načtená při importu crash_report modulu.

<a id="symbol-42b9ffded7f51cf3"></a>
### `_send_crash_email`

**ID:** `SYMBOL-42b9ffded7f51cf3` · **Zdroj:** `backend/routers/crash_report.py`, řádky 224–262.

```python
_send_crash_email(report: CrashReportRequest) -> None
```

**Účel:** Sestaví a odešle provozní e-mail z již očištěného crash reportu.

**Vstupy:** CrashReportRequest vytvořený handlerem a modulová SMTP konfigurace včetně cílové adresy.

**Výsledek:** None po návratu SMTP klienta; výjimky se propagují submit_crash_report.

**Postup:** Nejprve znovu použije smtp_configured a při false jen zaloguje a vrátí se. Jinak sestaví plain-text EmailMessage, nastaví From na SMTP_FROM nebo SMTP_USER, To na CRASH_REPORT_EMAIL_TO a odešle přes aiosmtplib s use_tls=True a timeoutem 10.

**Vedlejší účinky:** Navazuje síťové SMTP spojení a předává report externímu poštovnímu systému.

**Chyby a meze:** Nemá retry ani frontu a neověřuje doručení do schránky. Příjemce nemá osobní hard-coded fallback; bez CRASH_REPORT_EMAIL_TO se helper nemá volat. Výjimka se propaguje do submit_crash_report, který ji zaloguje jako nezredigovaný str(exc).

**Volající a návaznosti:** submit_crash_report jej volá jak v no-config větvi kvůli varování, tak v konfigurované větvi kvůli SMTP pokusu; helper sám znovu používá přísnější smtp_configured.

**Životní cyklus:** Helper je awaitovaný přímo v obsluze jednoho reportu; nevytváří trvalou frontu ani pozdější úlohu.

## Aktuální pomocné role logu bez e-mailu (5. 11. 2026)

<a id="symbol-696fa34d86a3fa47"></a>
### `_ocisti_text_padu`

**ID:** `SYMBOL-696fa34d86a3fa47` · **Zdroj:** `backend/routers/crash_report.py`, řádky 164–171.

```python
def _ocisti_text_padu(text: str, max_len: int, *, collapse_ws: bool = False):
```

**Účel:** Odstraní vybrané tokenové vzory a deleguje technickou redakci textu.

**Vstupy:** text: str, max_len: int; keyword-only collapse_ws: bool = False. Anotace není vlastní validací vstupu.

**Výsledek:** Při regex výjimce literal `<redaction-failed>`; jinak návrat sanitize_technical_text(t, max_len, collapse_ws=collapse_ws). Vlastní return anotace chybí; přesný analyzer typ se netvrdí.

**Postup:** Použije `text or ""`. První case-sensitive regex hledá `/report/` a nejméně osm znaků třídy `[A-Za-z0-9_.~%-]`. Výjimka `_assets` platí jen před `/`, `?`, whitespace nebo koncem; již redigovaný prefix se přeskočí. Zachová `/report/` a vloží `<redacted>`. Druhý regex s `IGNORECASE` a hranicemi slov rozpoznává `invite_code`, `invite`, `setup_token`, `kod`, `kód`, `code` a `state`. Jen `code`/`state` vyžadují bezprostředně následující `=`; ostatní mohou mít whitespace a oddělovač `:` nebo `=`. Za oddělovačem je volitelná úvodní uvozovka; hodnota končí před whitespace, jednoduchou/dvojitou uvozovkou, čárkou, středníkem, `}` nebo `&`. Náhrada zachová skupiny názvu a oddělovače a vloží značku; závěrečná uvozovka zůstává mimo tuto lokální náhradu. Pak následuje delegace `sanitize_technical_text` mimo regex `try`. Nejde o obecný parser URL/JSON nebo záruku odstranění všech tajemství.

**Vedlejší účinky:** Vytváří lokální string; sama neloguje, nepíše data a neodesílá poštu.

**Chyby a meze:** Try/catch Exception zahrnuje pouze dva sub výrazy. Pozdější sanitizer call je mimo catch; jeho výjimka se propustí. Další chování max_len/whitespace závisí na accepted helperu, jehož tělo se neobnovovalo.

**Volající a návaznosti:** Aktuální _zaloguj_ocistene pro error/stack_trace.

**Životní cyklus:** Synchronní delegace, bez vlastního async, hodin nebo sdíleného stavu.

**Ruční případ CRASH-DELTA-02 — NOT_EXECUTED:** Symbolický text obsahuje /report/ následovaný tokenem osmi povolených ASCII znaků; žádný skutečný token se neuvádí. První sub zachová /report/ a vloží `<redacted>`; poté následuje druhý sub a delegace. Příklad nebyl spuštěn.

<a id="symbol-5e68e713cbd86e07"></a>
### `_zaloguj_ocistene`

**ID:** `SYMBOL-5e68e713cbd86e07` · **Zdroj:** `backend/routers/crash_report.py`, řádky 174–189.

```python
def _zaloguj_ocistene(report: CrashReportRequest) -> None:
```

**Účel:** Zapíše omezené a vyčištěné části hlášení do warning loggeru při větvi bez nastaveného e-mailu.

**Vstupy:** report: CrashReportRequest. Čte app_version/platform/error/stack_trace, nikoli device/extra.

**Výsledek:** Deklarovaný návrat None; výsledkem zdrojového volání je předání argumentů logger.warning, ne důkaz uloženého či odeslaného záznamu.

**Postup:** Volá logger.warning s eventem crash_report.logged_without_email, app_version a platform beze změny, error=_ocisti_text_padu(...,500,collapse_ws=True), stack_trace=_ocisti_text_padu(...,2000) a telemetry=False.

**Vedlejší účinky:** Deleguje loggeru warning. Neodesílá SMTP a nevytváří vlastní trvalý archiv nebo frontu.

**Chyby a meze:** Nezachycuje chyby atributů, _ocisti_text_padu ani loggeru. Verze/platforma se zde samostatně neredigují; v handleru jde o již oříznuté a bleach-cleaned hodnoty. Telemetry=False není důkaz globálního routingu nebo úplné anonymizace.

**Volající a návaznosti:** Aktuální submit_crash_report v větvi bez nastaveného e-mailu až po předchozím await _send_crash_email.

**Životní cyklus:** Synchronní; argumenty se vyhodnocují před logger call, bez vlastní transakce nebo zámku.

**Ruční případ CRASH-DELTA-03 — NOT_EXECUTED:** Pouze symbolická request instance; žádný skutečný request nebo log nebyl otevřen. Zdroj předá dva vyčištěné texty s limity 500/2000 a telemetry=False; device/extra do tohoto logger call nejdou. Žádná retence/routing se neověřovaly.

## Provozní konfigurace

Reset a crash používají společné `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` a `SMTP_FROM`. Crash navíc vyžaduje `CRASH_REPORT_EMAIL_TO`. V `.env.example` jsou adresy a přihlašovací údaje prázdné; dokumentace nesmí uvádět osobní výchozí adresu ani přednastavený host.


## Deklarace: `backend/routers/crash_report.py`

| Položka | Typ | Výchozí hodnota nebo vztah |
|---|---|---|
| `SMTP_HOST` | str | `'' then strip` |
| `SMTP_PORT` | int | `465` |
| `SMTP_USER` | str | `''` |
| `SMTP_PASSWORD` | str | `''` |
| `SMTP_FROM` | str | `trimmed SMTP_FROM or SMTP_USER` |
| `CRASH_EMAIL_TO` | str | `'' then strip` |
| `ZPRAVA_BEZ_EMAILU` | str | `fixed English operator message` |
| `CrashReportRequest fields` | six str | `''` |
| `CrashReportResponse.message` | str | `required` |

