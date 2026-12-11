# Interní API dohledu: význam a vedlejší účinky

[API](README.md) · [Přesné kontrakty a ID](operace/admin_dashboard.md) · [Příručka dohledu](../dohled/README.md)

Tato kapitola doplňuje význam všech sedmnácti operací routeru `backend/routers/admin_dashboard.py`. Prefix je **`/api/internal/admin-dashboard/v1`**; v tabulce níže je připojen ke každému suffixu. Skutečným klientem je serverová aplikace dohledu a její provozní hlídač. Webový prohlížeč neobdrží servisní klíč a nevolá toto rozhraní přímo jako běžné mobilní API.

## Společný přístup a odpověď

Každá operace vyžaduje současně přihlášeného uživatele backendu s rolí správce a hlavičku `X-Dashboard-Service-Key` shodnou s nakonfigurovaným servisním klíčem. Přihlášení uživatele poskytuje závislost `get_current_user`. Klíč se porovnává konstantním časem prostřednictvím `secrets.compare_digest`. Chybějící či prázdný serverový klíč rozhraní neotevírá.

Neplatný klíč vyvolá **401 `unauthenticated`**; chybějící role **403 `admin_required`**. Chybějící či neplatný uživatelský token může odmítnout už autentizační závislost. Samotný servisní klíč ani samotný JWT správce nestačí. Obě podmínky předcházejí datové službě. Vnořená závislost get_current_user se ale řeší před vlastním tělem servisní brány; kontrola klíče není vnější hranou před resolucí identity. Query hodnoty mimo povolený výčet vedou k **422**. V handleru není implementován vlastní stránkovací token ani volba libovolného uživatele.

Všechny úspěšné operace nastavují `Cache-Control: no-store`. Čtecí endpointy běžně vracejí HTTP 200 a společnou obálku; stav dat se musí číst uvnitř:

```json
{
  "schema_version": "admin-dashboard-api-v1",
  "generated_at": "2026-10-07T00:00:00Z",
  "as_of": "2026-10-07T00:00:00Z",
  "state": "unknown",
  "source_kind": "runtime",
  "freshness": "unknown",
  "data": null
}
```

Příklad je syntetický. `generated_at` je čas vytvoření obálky, `as_of` její rozhodný čas, ne automaticky čas posledního CGM. `data = null` není nula. Jednotlivé sekce mohou mít vlastní stavy a staré časy i pod úspěšnou obálkou. Zdroj může být runtime, ověřený artefakt nebo smíšený. Podrobnosti používání: [Provenance](../dohled/provenance.md).

Služby mnoho chyb převádějí na obálku unknown, ale ne každý možný exception má v každém endpointu vlastní záchyt. Nelze tedy obecně slibovat, že nikdy nevznikne 5xx. Klient dohledu neplatné obálky, síťové chyby a příliš staré rozhodné časy zpracovává podle [společného ovládání](../dohled/ovladani.md).

## Operace a jejich konkrétní význam

Všechny zde uvedené GET mají prázdné tělo. Pokud není uvedeno jinak, nemají query parametry. Úplné typy a stabilní `API-…` identifikátory jsou v propojeném kontraktu.

| Operace pod společným prefixem | Parametry a výsledek | Pravidla a limity |
|---|---|---|
| [GET `/overview`](operace/admin_dashboard.md#api-92f5bf1673d324ec) | Základní systémové karty, počty účtů, soukromí a dostupnost instrumentace. | Čte DB a registr úloh; provádí zápisovou sondu úložiště. „API ok“ je přímo nastavené v sestavení odpovědi. [Výklad](../dohled/prehled.md). |
| [GET `/system`](operace/admin_dashboard.md#api-96c7ce6417214b0a) | Databáze, migrace, úlohy, úložiště, příjem zdrojů a backendové verze. | Celková závažnost zahrnuje tok dat; čerstvá obálka nezaručuje čerstvý každý zdroj. Obsahuje zápisovou sondu. [Výklad](../dohled/system.md). |
| [GET `/system/ingest-health`](operace/admin_dashboard.md#api-4cd76131c029200d) | Počet připojených a čerstvých účtů, procento, medián/p90 stáří po zdrojích. | Doložené připojení má přednost před odhadem z dat za 90d. Čerstvost je přísně pod příslušným prahem. Čitatel, jmenovatel a chybějící časy rozebírá Systém. |
| [GET `/model-a/status`](operace/admin_dashboard.md#api-38a894a34fff9c3c) | Vnořený `model-a-status-v1`, runtime stav, identita modelu, poslední pokus/úspěch, rollback, schválení. | Kontroluje zapnutí, nenastavený MODEL_SHADOW_USER_ID, rollback a přítomnost modelu v tomto pořadí. Nenastaveno→dormant; úspěšná data přidávají reason, který šablona přímo nevypisuje. Dotazy přesto proběhnou s NULL filtrem. `serving_approved=False` v této větvi. [Výklad](../dohled/modely.md). |
| [GET `/model-a/shadow`](operace/admin_dashboard.md#api-c1fe32eb4a3d6692) | `window=24h` výchozí; povoleno 24h/7d/30d. Počty a metriky jednoho stínového účtu včetně důvodů nedostupnosti. | Nejvýše 50 000 řádků. Dostupnost jen způsobilé pokusy, MAE jen páry, m4_verdict=null. [Matematika](../dohled/metriky-modelu.md). |
| [GET `/model-a/shadow-aggregate`](operace/admin_dashboard.md#api-fce061a3fb4a771e) | `window=7d` výchozí; povoleno 24h/7d/30d. Distribuce napříč účty a podskupina rychlých změn. | Nejvýše 200 000 řádků; medián uživatelských MAE, nikoliv prostý průměr všech chyb. Prázdno→not_instrumented; volitelné skrývání→suppressed. |
| [GET `/models`](operace/admin_dashboard.md#api-a24bb30ff76a7edf) | Tři karty A/B/C se zdrojem, bránou, verdiktem a stavem nasazení. | A je runtime; B/C jen přesně povolené manifesty s ověřeným otiskem. Chyba artefaktu není nahrazena novým vývojovým verdiktem. |
| [GET `/accounts-consents`](operace/admin_dashboard.md#api-0856acc427d67c60) | Počty účtů/účelů, vynucování, úplnost textů, starší znění a aktivní integrace bez dokladu. | Agregace aktivních účtů, detekce duplicit→conflict. Časy udělení/odvolání a status se používají v různých podkontrolách. [Výklad](../dohled/ucty-a-souhlasy.md). |
| [GET `/study/summary`](operace/admin_dashboard.md#api-0cbb0dce75dda2ba) | Souhrn účtů vytvořených přes study_invite, denní a kumulativní registrace. | Nejvýše 200 000 účtů, posledních 200 registračních dní. Aktivita 7d=null. Samotný tento handler nekontroluje studijní přepínač; odlišuje se od seznamu pozvánek. |
| [GET `/patients/ops`](operace/admin_dashboard.md#api-4a255896177ac889) | `patient-ops-v1`, pseudonymy, provozní časy, příznaky, důvody a zdroje. | Vypnutá funkce→not_instrumented/disabled. Nejvýše 50 vybraných pacientů. Vnitřní critical se v obálce mapuje na degraded; klient musí číst stav řádku. [Výklad](../dohled/pacienti.md). |
| [GET `/errors/top`](operace/admin_dashboard.md#api-50ecfb4a5e2dfc81) | `window=7d` výchozí; povoleno 7d/30d/60d/90d. Celkové řádky/události, kanály a nejčetnější skupiny. | Nejvýše 10 skupin pro každé členění; události jsou součet occurrence_count. Čítače běžícího serverového sběru mají jiné období. [Výklad](../dohled/chyby.md). |
| [GET `/history/model-a-shadow`](operace/admin_dashboard.md#api-a96a2aabbcd554d6) | `window=7d`, povoleno 7d/30d/60d/90d; `bucket=day` je jediná hodnota. Denní metriky jednoho účtu. | Nejvýše 100 000 řádků a180 bodů. Čas bodu začátek UTC dne; dny bez řádku nevznikají. |
| [GET `/history/ingest`](operace/admin_dashboard.md#api-149288914c5f1439) | `window=7d`, povoleno 7d/30d/60d/90d. Denní počet a poslední čas po zdrojích. | Každý zdroj má vlastní záchyt chyby a nejvýše 180 bodů; zbytek může uspět. Výběr měření a času vložení se liší podle zdroje. |
| [GET `/history/accounts`](operace/admin_dashboard.md#api-3da9069e775dfb4c) | `window=30d` výchozí; povoleno 7d/30d/60d/90d. Rekonstrukce počtů účtů a udělených účelů. | Nejvýše 200 000 účtů,500 000 souhlasových řádků,180 bodů. Používá dnešní aktivní/admin příznak; nejde o neměnný audit minulého stavu. |
| [GET `/history/model-a-shadow-aggregate`](operace/admin_dashboard.md#api-589dd7f490ff2dd8) | `window=7d`, povoleno 7d/30d/60d/90d; pouze `bucket=day`. Denní distribuce overall/rapid_change. | Nejvýše 200 000 řádků a180 bodů. Čas bodu konec UTC dne nebo nyní; odlišuje se od jednouživatelské historie. |
| GET `/foods/not-found` | `top=20`, celé číslo 1–100; dvě tabulky a souhrn evidence. | Bez DB závislosti handleru; výběr z paměti/souboru, stavová obálka. [Návod a limity](../dohled/potraviny.md). |
| [POST `/audit-events`](operace/admin_dashboard.md#api-6a985d8c7f8b618d) | JSON action/section/occurred_at; při úspěchu 204 bez těla. | Vytváří auditní řádek a commit. Není idempotentní; podrobnosti níže. |

Limity výběru řádků bez stránkování nejsou automatickou zárukou úplnosti rozsahu. Některé dotazy před `LIMIT` neudávají pořadí ani příznak zkrácení. U historických metrik čtěte [časová a početní omezení](../dohled/metriky-modelu.md). Jednotky se odvozují od metriky: glykémické chyby mmol/l, pokrytí a dostupnost %, latence ms, stáří s, počty bez jednotky.

## Audit přístupů

Povolené `action` jsou `admin_dashboard.login`, `login_failed`, `logout`, `view` a `access_denied` vždy s uvedeným prefixem. Povolené sekce backendu jsou `overview`, `system`, `models`, `model_a`, `shadow`, `accounts_consents`, `errors`, `patients`, `foods`. Neznámá hodnota a jakékoliv nadbytečné pole vedou k422.

```json
{
  "action": "admin_dashboard.view",
  "section": "patients",
  "occurred_at": "2026-10-07T00:00:00Z"
}
```

`occurred_at` je nullable text, ale současný handler jej při zápisu nepoužívá. Uloží akci, ID přihlášeného správce, typ entity `admin_dashboard_section`, sekci, IP a nejvýše 200 znaků user-agentu. IP přebírá první položku `X-Forwarded-For`, jinak klientskou adresu; důvěryhodnost hlavičky musí zajistit vstupní proxy, tato funkce ji sama neověřuje.

Repository vloží a flushne auditní řádek, potom handler provede commit. Selhání **commitu** vyvolá rollback a503 `source_unavailable`. Vložení/flush probíhá ještě před tímto try blokem, takže jeho výjimka není touto konkrétní větví automaticky převedena na 503. Opakování POST může vytvořit duplicitní událost; API nemá idempotency key. Přijatá 204 znamená dokončený commit tohoto zápisu, nikoliv doložení ostatních přístupů, které se nepodařilo auditovat.

Mezi allowlistem klienta a backendu je doložený nesoulad: klient připouští `study`, kterou backend odmítá, a naopak neobsahuje `errors`, kterou backend přijímá. Zobrazení obou stránek může pokračovat, protože audit v dohledu je best-effort a při neúspěchu pouze varuje do provozního logu. Nelze tedy tvrdit úplný audit všech návštěv. Také audit neúspěšného přihlášení stále vyžaduje platnou servisní a správcovskou identitu; samotná existence povoleného názvu akce nezajišťuje audit každého odmítnutého návštěvníka.

## Opakování, souběh a hranice čtení

GET lze opakovat pro nový pohled; mohou se změnit časy a podkladová data. Jednotlivé agregace čtou několik tabulek a nemají vlastní záruku společného neměnného snímku napříč požadavky. Zápisová kontrola úložiště a provozní logování jsou vedlejší účinky některých čtecích cest. Neprovádí se změna pacientských měření, ale označení „všechny GET zcela bez účinků“ by bylo nepřesné.

Klient dohledu omezuje souběh načítání, používá timeout a při chybě vytváří neznámou obálku. To jsou klientská pravidla, nikoliv serverový limit všech konzumentů. Router sám nepřidává individuální rate-limit, opakování, klientský timeout ani cache výsledků. Společná infrastruktura nasazení může zavést další omezení.

Seznam studijních pozvánek patří do `/api/v1/auth/study/invites`, nikoliv tohoto prefixu, a má jinou podmínku studijního režimu. Přihlášení dohledu používá běžné autentizační cesty. Jejich role vysvětlují [Studie](../dohled/studie.md) a [Ovládání](../dohled/ovladani.md).

**Ověření:** celý aktuální router prošel izolovanou aplikací FastAPI se skutečnou validací parametrů a modelů; 129 kontrol zahrnuje všechny cesty, dvojí bránu, auditní chyby a čtyři helpery obálky/potravin. Autentizace, DB a běžné datové služby byly výslovné náhrady. Nebyl spuštěn hlavní backend, použit skutečný účet ani proveden databázový zápis. Dřívější metrické kontroly jsou samostatná evidence. [Reference 26 symbolů](../reference/dohled/router-a-obalka.md) a [189 kontrol API klienta](../technika/dohled-api-klient.md) vymezují jednotlivé vrstvy.
