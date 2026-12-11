# Konfigurace dohledového centra

[Instalace](README.md) · [Relace dohledu](../technika/dohled-relace.md) · [API klient](../technika/dohled-api-klient.md) · [Reference konfigurace](../reference/dohled/konfigurace.md) · [Přístup a připravenost](../provoz/dohled-pristup-a-pripravenost.md)

Dohled má vlastní `DashboardSettings`, oddělené od konfigurace zdravotního backendu. Kapitola vysvětluje zdroje nastavení, jejich účinnost a použití adres. Veřejný host a tři neutrální výchozí adresy mají vymezenou statickou kontrolu; stav ostatních polí se posuzuje samostatně. Nastavení adres je již implementované; samo nedokládá čistou instalaci na jiném serveru. Platnost a skutečné provozní verze rozlišuje [evidence vydání](../zmeny/vydani.md).

Vlastník: provoz a vývoj dohledu. Stav ověření: statické čtení vymezených konfiguračních hodnot, jejich předání a použití v textech. Skutečné prostředí, tajné hodnoty ani běžící kontejner nebyly při této kontrole čteny.

## Odkud hodnoty pocházejí a kdy začnou platit

`create_app` přijímá instanci nastavení; jinak vytvoří `DashboardSettings`. Výchozí továrny čtou prostředí při konstrukci; doplněné `public_server_host` používá `verejny_host_serveru`. Vlastní argument konstruktoru má před továrnou přednost a její úpravy obejde. Ostatní pole zůstávají pevnými výchozími hodnotami; libovolná stejně pojmenovaná proměnná prostředí je sama nepřepíše.

Instance je frozen: běžné přiřazení atributu se odmítne. Není však validačním schématem. Typové anotace nevynucují typ, kladný timeout ani platnou adresu. V přímém konstruktoru lze například předat prázdný seznam hostů nebo řetězec místo bool. Řetězec `false` předaný přímo příznaku soukromí se při `bool(...)` chová pravdivě; stejný text z prostředí se naopak správně převede na False. Při programovém předávání používejte skutečné deklarované typy.

Změna prostředí nepřepíše existující objekt. Pro běžnou cestu je třeba vytvořit nový proces/aplikaci. **Adresář tajných souborů je zvlášť:** modulová `SECRET_DIR` se vypočítá při načtení modulu, není polem dataclass. Pozdější vytvoření nového `DashboardSettings` jeho cestu samo nezmění.

<a id="úplný-seznam-polí"></a>
## Přehled polí a doplněk veřejného hostu

| Pole | Typ a jednotka | Výchozí hodnota | Význam a použití |
|---|---|---|---|
| `backend_origin` | str; URL | `DASHBOARD_BACKEND_ORIGIN`, jinak interní `http://glucobite:8765` | Základ API klienta. Není veřejnou adresou prohlížeče. |
| `session_cookie` | str; název | `glucobite_admin_session` | Cookie klíče relace pro login, session_for a logout. |
| `login_csrf_cookie` | str; název | `glucobite_login_csrf` | Oddělená cookie přihlašovacího formuláře. |
| `login_csrf_seconds` | int; s | 600 | Max-age přihlašovací CSRF cookie; helper nevede serverový seznam těchto formulářů. |
| `session_idle_seconds` | int; s | 900 | Limit nečinnosti úložiště relací; úspěšný přístup posouvá touched_at. |
| `session_absolute_seconds` | int; s | 28800 | Absolutní doba od založení relace a max-age její cookie. |
| `admin_revalidate_seconds` | int; s | 300 | Deklarované pole bez čtecího použití v přezkoumané aplikaci; není aktivním pětiminutovým plánovačem. |
| `access_refresh_after_seconds` | int; s | 2700 | Práh refresh_if_needed, kontrolovaný při dalším chráněném požadavku. |
| `fetch_concurrency` | int; počet | 4 | Souběh načítání v jednom gather_sources; spotřebitel používá minimum jedna. Není globálním limitem webu. |
| `api_timeout_seconds` | float; s | 4.0 | Timeout transportu klienta, nikoli slíbený celkový čas stránky. |
| `stale_after_seconds` | int; s | 900 | Práh stáří společné obálky; konkrétní metriky mají i vlastní pravidla. |
| `allowed_hosts` | tuple[str]; hosty | `DASHBOARD_ALLOWED_HOSTS`, jinak `localhost, 127.0.0.1` | Kontrola Host u formulářových POST. Prázdný výsledek prostředí obnoví default. |
| `allowed_origins` | tuple[str]; originy | `DASHBOARD_ALLOWED_ORIGINS`, jinak `https://localhost:9443` | Přesná kontrola neprázdného Origin. Prázdný a literal `null` má spotřebitel jako samostatně tolerované větve. |
| `alerting_enabled` | bool | `ALERTING_ENABLED`, jinak True | Povolí sestavování hlídače. Bez klienta a povinných podkladů přesto nemusí vzniknout. |
| `alerting_interval_seconds` | int; s | `ALERTING_INTERVAL_SECONDS`, jinak 300; z prostředí minimum 30 | Interval předaný provoznímu hlídači. |
| `alerting_reminder_hours` | float; h | `ALERTING_REMINDER_HOURS`, jinak 3.0 | Doba opakování předaná hlídači; prázdné prostředí dává 0.0. |
| `public_dashboard_url` | str; URL | `DASHBOARD_PUBLIC_URL`, jinak `https://localhost:9443` | Odkaz do upozornění. Nemění bind adresu FastAPI ani backend_origin. |
| `privacy_review_confirmed` | bool | `DASHBOARD_PRIVACY_REVIEW_CONFIRMED`, jinak False | Nakonfigurované potvrzení pro zobrazení soukromí; samo není odborné posouzení ani kontrola skutečné populace. |
| `ip_allowlist` | str; popis | `DASHBOARD_IP_ALLOWLIST`, jinak prázdný | Deklarace vnějšího omezení IP pro patičku, nikoli konfigurace síťového firewallu. |
| `public_server_host` | str; host pro návody | `DASHBOARD_PUBLIC_SERVER_HOST`, jinak prázdný text | Volitelné veřejné jméno serveru v návodech Studie a záložní nápovědě TLS; není to API origin ani allowlist. |
| `study_recruitment_target` | int; počet | 15 | Cíl předaný stránce Studie, nevynucuje počet registrací. |
| `backup_status_path` | str; cesta | `/data/backup_status.json` | Potvrzení aplikační zálohy pro backup_snapshot. |
| `nas_copy_status_path` | str; cesta | `/data/nas_copy_status.json` | Potvrzení kopie na NAS. |
| `server_backup_status_path` | str; cesta | `/data/server_backup_status.json` | Potvrzení zálohy celého serveru. |
| `nas_copy_failures_path` | str; cesta | `/data/nas_copy_failures.json` | Deník selhání kopie, oddělený od úspěšné potvrzenky. |
| `server_backup_failures_path` | str; cesta | `/data/server_backup_failures.json` | Deník selhání serverové zálohy. |
| `test_gate_status_path` | str; cesta | `/data/test_gate_status.json` | Výsledek plné testovací brány pro stránku Systém. |
| `test_gate_failures_path` | str; cesta | `/data/test_gate_failures.json` | Selhání obalu brány; není totéž co červená sada testů. |
| `cert_status_path` | str; cesta | `/data/cert_status.json` | Potvrzení kontroly certifikátu; konfigurace sama neprovádí TLS sondu. |
| `cleanup_status_path` | str; cesta | `/data/cleanup_status.json` | Potvrzení úklidu. |
| `cleanup_failures_path` | str; cesta | `/data/cleanup_failures.json` | Oddělený deník selhání úklidu. |

Existence cesty ve zdroji nezaručuje existenci souboru, jeho mount do kontejneru ani aktuální úspěch. Čtení a klasifikaci popisují [provozní potvrzenky](../technika/dohled-provozni-potvrzenky.md), [zálohy](../provoz/zalohy.md) a [testovací brána](../provoz/plna-brana.md). Výchozí localhost není veřejnou adresou vašeho serveru.

## Všechny čtené proměnné prostředí

| Proměnná | Zpracování | Hrany a omezení |
|---|---|---|
| `DASHBOARD_BACKEND_ORIGIN` | Oříznutý text, prázdný nebo nepřítomný obnoví default | Žádná validace URL nebo dostupnosti. |
| `DASHBOARD_ALLOWED_HOSTS` | Čárkami oddělené hodnoty s trim; prázdné části se vynechají | Prázdný seznam obnoví default, zachovávají se duplicity a velikost písmen. |
| `DASHBOARD_ALLOWED_ORIGINS` | Stejný seznamový převod | Bez kanonizace schématu, portu a koncového lomítka; shoda spotřebitele je přesná. |
| `DASHBOARD_PUBLIC_URL` | Oříznutý text, prázdný obnoví default | Je to cíl odkazu, ne změna naslouchání serveru. |
| `DASHBOARD_PUBLIC_SERVER_HOST` | Trim whitespace, postupně úvodní https/http bez ohledu na case prefixu, nakonec okrajová lomítka | Prázdný znamená nenastaveno; není DNS/URL/portová validace a přímý konstruktor tento převod obejde. |
| `DASHBOARD_SECRET_DIR` | Oříznutý text převedený na Path | Modulová hodnota při importu; neověří existenci, absolutnost či práva adresáře. |
| `DASHBOARD_PRIVACY_REVIEW_CONFIRMED` | Pravdivé jsou 1/true/yes/on po trim a lower; absence False | Každý jiný text včetně překlepu je False. |
| `DASHBOARD_IP_ALLOWLIST` | Oříznutý text; absence a prázdný znamenají nenastaveno | `lan_vpn` se zobrazí jako aktivní · LAN + VPN; jiné neprázdné označení se zachová. Síť se netestuje. |
| `ALERTING_ENABLED` | Stejný bool převod, ale absence True | Prázdný text a překlep znamenají False bez samostatné chyby. |
| `ALERTING_INTERVAL_SECONDS` | Celé číslo, minimum 30; absence 300 | Prázdný nebo chybný text dá 300; horní mez není. |
| `ALERTING_REMINDER_HOURS` | Float s minimem nula; absence 3.0 | Prázdný text 0.0, chybný 3.0, NaN v tomto max vyjde 0.0; kladné nekonečno není odmítnuto. |

Přehled zachovává původní proměnné a doplňuje veřejný host; samostatný tajný adresář zůstává modulovou hodnotou. Prázdné prostředí nelze obecně vysvětlit jediným pravidlem: u adres vrací default, u bool vypíná a u opakování dává nulu.

## Připravit vlastní adresy bez záměny jejich rolí

1. Určete interní adresu, na níž backend dosáhne **proces dohledu**. Z ní vychází `DASHBOARD_BACKEND_ORIGIN`.
2. Určete veřejnou HTTPS adresu, na níž dohled otevírá prohlížeč. Její hostname bez portu a malými písmeny patří do hostů; úplný origin se schématem a případným portem patří do originů. `unsafe_request_allowed` převádí přijatý Host na malá písmena a odděluje port; dodané hodnoty se tímto parserem samy neupravují.
3. Nastavte odpovídající `DASHBOARD_PUBLIC_URL` pro odkazy v upozorněních. Nepovažujte ji za přepnutí API klienta nebo TLS proxy.
4. Slaďte adresář tajných souborů **uvnitř kontejneru** s cíli jeho mountů. Zdroj a cíl mountů jsou oddělené. Současný redeploy přebírá čtyři vyjmenované adresní proměnné z prostředí nebo ze souboru `dashboard.env`; tři přístupové adresy vyžaduje neprázdné, veřejný host pro návody je volitelný. Změna jediné proměnné v kontejneru bez odpovídajícího mountu tajné soubory nepřestěhuje.
5. Po vytvoření nové aplikace ověřte přihlášení, formulářový požadavek a skutečné načtení dat. `request_not_allowed` může znamenat chybný Host/Origin; opakované heslo jej neřeší. `/ready` dokládá sestaveného klienta, nikoli živou dostupnost backendu.

Syntetický příklad rolí adres:

```text
DASHBOARD_BACKEND_ORIGIN=http://backend.example.invalid:8765
DASHBOARD_ALLOWED_HOSTS=dashboard.example.invalid,localhost
DASHBOARD_ALLOWED_ORIGINS=https://dashboard.example.invalid:9443
DASHBOARD_PUBLIC_URL=https://dashboard.example.invalid:9443
DASHBOARD_PUBLIC_SERVER_HOST=api.example.invalid
DASHBOARD_SECRET_DIR=/run/glucobite-dashboard-secrets
```

Adresy `.invalid` jsou nefunkční příklady. Toto je vstupní konfigurace existujícího modulu, nikoli tvrzení, že současný provozní skript automaticky připravil libovolný cizí server. [Příprava instalace](README.md) rozlišuje doloženou cestu a zbývající závislosti.

## Co znamenají provozní deklarace

`DashboardSettings.provoz_context` předá šablonám pouze `ip_allowlist_label` a `privacy_review_confirmed`. Patička bez popisku zobrazí **nenastaveno** (s ikonou otazníku). Známý klíč `lan_vpn` vytváří text **aktivní · LAN + VPN**, ale funkce nezjišťuje skutečná nginx pravidla. Vlastní text není síťový test.

Potvrzení soukromí se ve stránce Přehled dále kombinuje s backendovým počtem a podklady o potvrzení. False neznamená zákonnou analýzu ani automatické skrytí všech dat; brání tomu, aby se lokální nenastavené potvrzení zobrazovalo jako platné. Současný redeploy skript pro vlastní provoz výslovně předává oba příznaky. Tento zápis není naměřeným stavem běžícího kontejneru a nemá se bez posouzení přenášet do jiné instalace.

<a id="cfg-dash-39559aaa6b04"></a>
## Veřejný host v návodech: odkud se vezme a co dokládá

`DASHBOARD_PUBLIC_SERVER_HOST` je jméno **API serveru pro textové návody**. Nastavujte například `api.example.invalid`; příklad je záměrně nefunkční. Nejde o `DASHBOARD_BACKEND_ORIGIN` pro interního klienta, `DASHBOARD_PUBLIC_URL` pro odkaz do dohledu ani o povolení přístupu v host/origin allowlistu.

Funkce `verejny_host_serveru` provede pouze textové úpravy. Odstraní okolní whitespace, zkusí prefix `https://` a poté `http://` bez ohledu na velikost písmen prefixu a stripne okrajová lomítka. Vlastní host nepřevádí na malá písmena a neodmítá port, cestu ani další znaky. `https://api.example.invalid:9443/cesta/` proto zůstane `api.example.invalid:9443/cesta`. Je to normalizace, nikoli validace použitelné adresy. Do nastavení se hodnota uloží při jeho vytvoření; přímo předaná hodnota převod obejde.

Společný webový kontext předává tuto hodnotu jako `server_host`, při falsey hodnotě jako `None`. **Studie** z pravdivé hodnoty vytvoří `https://` a jméno, jinak vypíše `https://ADRESA-SERVERU-NENASTAVENA`. Příkazy jsou jen zobrazený text a používají `forceescape`; dohled je nespouští a nevydává jimi pozvánku. HTML escapování není zárukou bezpečného shellového argumentu, správné URL nebo dosažitelnosti serveru.

**TLS na Systému používá dvě různé cesty.** Důvodový popisek přes `_host_certifikatu` nejdřív zkusí host z potvrzenky po `str(... or "").strip()` a znakovém filtru `isalnum`, tečka nebo spojovník. Filtr přijme i Unicode, čísla nebo samotnou tečku; nejde o úplný DNS validátor. Při nevyhovujícím hostu sáhne do aktuálního env přes `verejny_host_serveru`, potom použije `<adresa-serveru>`. Env fallback stejným znakovým filtrem neprochází. `_cert_labelled` upraví jen `reason_label`, nikoli původní host ani stav měření.

Nápověda v záhlaví TLS karty naproti tomu bere přímo první truthy `crt.host`, potom `server_host`, nakonec vlastní větu `server (adresa nenastavena — DASHBOARD_PUBLIC_SERVER_HOST)`. Původní host zde není nově normalizovaný helperem, takže se jméno v záhlaví a důvodovém textu může lišit. Šablona používá HTML autoescape. Ani jedna z těchto cest sama neověřuje DNS, certifikát, nasazení nebo dostupnost serveru; stav certifikátu pochází z jiné, časově označené potvrzenky.

**Předání do kontejneru.** `redeploy.sh` bere neprázdnou proměnnou procesu přednostně. Jinak prochází `dashboard.env` vedle secretů a přijímá jen čtyři vyjmenované klíče. Klíči odstraní whitespace, hodnotě okrajový whitespace a jednu okrajovou dvojitou uvozovku z každé strany; nepoužívá `source` ani `eval`. První neprázdná načtená hodnota se zachová, ale první prázdný výskyt ještě umožní pozdější doplnění. Není to obecný parser dotenv ani tvarový validátor hostu. Shell považuje za neprázdnou i hodnotu tvořenou jen whitespace: ta může vyhrát nad souborem, ačkoli ji Python později ořízne na prázdno. Obsah souboru se nerozbaluje jako proměnné ani příkazy. Neprázdné hodnoty předá přes `DASH_ENV_ARGS` do `docker run --env`; chybějící veřejný host jen vypíše varování. Tři přístupové adresy mají samostatný STOP při prázdnotě, nikoli úplnou validaci svého tvaru.

Tento odstavec popisuje kód, který zavedl dohled **1.17.10** nasazený 30. října 2026 ve 12:41. Následující dohled **1.17.11** (20:36) měnil proti 1.17.10 jen verzové konstanty a matici kompatibility. Poslední doložený provoz je dnes dohled **1.18.11** ze Sestavy 1.0.0 (8. 12. 2026 v 07:20, `209cd19a9`; 1.18.7 až 1.18.11 mění proti 1.18.6 jen matici verzí a verzové konstanty; předtím 1.18.10 od 7. 12. ve 20:41, 1.18.9 od 3. 12. ve 13:16, 1.18.8 od 2. 12. v 11:44, 1.18.7 od 2. 12. v 07:36, 1.18.6 od 26. 11. ve 14:14, 1.18.5 od 25. 11. ve 22:56, 1.18.4 od 24. 11. ve 12:05, 1.18.3 od 23. 11. ve 13:35, 1.18.2 od 20. 11. ve 20:10, 1.18.1 od 19. 11. ve 13:50, 1.18.0 od 18. 11. v 09:39, 1.17.19 od 17. 11. ve 20:33, 1.17.18 od 16. 11. ve 20:11 a 1.17.17 od 12. 11. v 07:32). Proti přezkoumanému dohledu 1.17.10 se `redeploy.sh` mezitím změnil (kontrola čitelnosti souborů a `DASHBOARD_NAS_COPY_CARD`, viz [nasazení dohledu](../provoz/nasazeni-dohledu.md)) a popsané funkce tento přezkum znovu neověřoval. Nasazení samo neověřuje skutečné hodnoty prostředí ani stav běžícího kontejneru. [Reference konfigurace](../reference/dohled/konfigurace.md), [kontext webu](../reference/dohled/hlavni-web.md#symbol-9e7a6788cd6c7159) a [TLS pomocníci](../reference/dohled/provozni-potvrzenky.md) zachycují přesné jednotky.

## Tajné soubory

`read_runtime_secret` přijímá přesně šest názvů. Nečte je z běžných proměnných prostředí; hledá soubory v modulové `SECRET_DIR`.

| Název | Příjemce a účel |
|---|---|
| `service-key` | Servisní klíč API klienta pro interní souhrny a audit. |
| `admin-username` | Správní účet provozního hlídače, nikoli automatické přihlášení prohlížeče. |
| `admin-password` | Heslo tohoto účtu hlídače. |
| `ha-webhook-url` | Povinný podklad první oznamovací cesty hlídače. |
| `alert-webhook-secondary-url` | Volitelná adresa druhé oznamovací cesty. |
| `alert-deadman-ping-url` | Volitelná adresa externí hlídky pravidelných pingů. |

Nepovolené jméno se odmítne před čtením cesty. UTF-8 obsah se ořízne; OSError a prázdný výsledek vrátí stejnou `SecretUnavailable(secret_unavailable)`. Neplatné UTF-8 tuto větev nezachytí. Čtečka nemá cache a nic nezapisuje, ale neprovádí vlastní kontrolu vlastníka, oprávnění, symlinků a velikosti. Allowlist názvů sám neřeší bezpečnost úložiště.

Čtečka bez cache neznamená, že každý již vytvořený spotřebitel znovu načte hodnotu. API klient si servisní klíč drží. Obnovování podkladů dlouho běžícího hlídače určuje jeho vlastní implementace. Stavové soubory záloh nejsou v seznamu tajných souborů; mají jiné cesty a účel.

## Ověření a jeho hranice

Veřejný host, jeho normalizace, výpisy a tři uvedené výchozí adresy jsou doložené statickým čtením současného zdroje. Rozsah kontroly ostatního nastavení a jeho spotřebitelů se tím nerozšiřuje. Neběžel kontejner, HTTP, doručení upozornění ani čistá instalace. Odborné posouzení soukromí je samostatný stav. [Doklady a rozsah kontrol](../vyvoj/overeni-dokumentace.md#overeni-dohled-konfigurace-cela).

## Oddělené potvrzení v backendu

Příznak DASHBOARD_PRIVACY_REVIEW_CONFIRMED pouze ovlivňuje zobrazení potvrzení. Samotný backend používá svůj PRIVACY_REVIEW_CONFIRMED_FOR a textová ON/REF. Konkrétní výchozí hodnota a její účinnost patří do samostatné backendové kapitoly; konfigurace dohledu je neurčuje. Backendová hodnota nejvýše nula znamená bez potvrzení a původní limit jeden. False v dohledu tento serverový limit nepřepisuje. [Přesný tok a syntetické příklady](../technika/kontakt-a-provozni-nastaveni.md).
