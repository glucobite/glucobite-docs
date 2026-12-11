# Vlastní server v mobilu: adresa, přihlášení a bezpečný přechod

[Technická příručka](README.md) · [Síťová vrstva](sitova-vrstva.md) · [Přihlášení v mobilu](prihlaseni-mobilu.md) · [Uživatelské přihlášení](../uzivatel/prihlaseni.md)

Mobil má v aktuálním zdroji jeden řídicí bod pro server: `ServerConfig`. Uložený normalizovaný origin používá přihlašování, hlavní API klient, samostatný autentizační klient, přenosy mimo Dio i služba na pozadí. Server lze změnit na přihlašovací obrazovce, tedy v odhlášeném stavu; Nastavení ho jen zobrazuje a upozorňuje na chybějící adresu pro pozadí.

Kapitola popisuje zdrojový stav ověřený 29. října 2026; jeho vztah k sestavené a instalované verzi uvádí [evidence vydání](../zmeny/vydani.md). Jde o statickou revizi: aplikace, testy, síť, databáze, build ani zařízení nebyly spuštěny.

## Zdroj pravdy a start aplikace

`ServerConfig.nacti()` se v `configureDependencies()` volá po načtení `AccountScope`, ale před vytvořením obou Dio klientů a před automatickým přihlášením. Pořadí je podstatné: síť i lokální identita účtu musí vidět stejný origin.

Adresa se určí takto:

1. uložený `server_config_origin`, při jednorázové migraci případně starší zrcadlo `bg_backend_url`;
2. pokud uložená adresa chybí, buildová hodnota `GB_API_BASE_URL`;
3. jinak `null` — aplikace výslovně neví, kam patří a nepoužije natvrdo zapsaný cizí server.

Migrace ze starší aplikace doplňuje pouze chybějící klíče a marker `server_config_migrace_v1`; sama nemaže data ani neodhlašuje. V izolátu bez známého účtu migraci neprovede a do prvního otevření hlavní aplikace zachová staré buildové chování. Jakmile marker existuje, chybějící `bg_backend_url` už nesmí tiše spadnout na buildový server.

| Klíč | Význam |
|---|---|
| `server_config_origin` | origin hlavního izolátu |
| `bg_backend_url` | zrcadlo pro izolát a odesílání mimo Dio |
| `bg_account_key` | `origin|userId`, nebo po změně serveru do přihlášení `origin|` |
| `active_account_server` | server, ke kterému patří uložené `active_account_user_id` |
| `server_config_migrace_v1` | marker migrace verze aplikace; úklid účtu ho nemaže |

### Poškozené preference a částečný zápis

Migrace není transakce všech předvoleb. Hlavní `server_config_origin` doplní jen při skutečné hodnotě `null`; existující neplatný nebo prázdný řetězec sama nepřepíše. I s platným buildovým fallbackem tak hlavní paměť po následném načtení může zůstat bez originu, zatímco zrcadlo pro pozadí už bylo doplněno. Při chybě načtení hlavní metoda v catch použije buildovou adresu v paměti, ale vrátí stav `bezAdresy`. Výsledný stav je nutné posuzovat podle konkrétních klíčů a UI, ne pouze podle návratové hodnoty migrace. Tato mez byla ověřena čtením pořadí zápisů; skutečné předvolby telefonu se neotevíraly.

## Přijímaná adresa

`normalizujOrigin` přijímá pouze kořen `http://host[:port]` nebo `https://host[:port]`. Odstraní okrajové mezery a koncová lomítka, převede schéma a host na malá písmena a odstraní výchozí port 80/443. Odmítne cestu, dotaz, fragment, přihlašovací údaje v URL, chybějící host a jiné schéma.

Pro uživatelskou volbu v release je povolen pouze HTTPS origin, který není `localhost`, `127.0.0.1` ani `10.0.2.2`. Ladicí větev pole navíc povoluje přesně `http://10.0.2.2:18765`; obecné debug sestavení může mít jinou buildovou adresu, ale pole ji neumí libovolně nově zvolit.

Release skript čte `GB_API_BASE_URL` z necommitovaného `glucobite.config.json`, vyžaduje `https://host[:port]`, odmítá místní hosty a při změně otisku proti minulému buildu požaduje výslovné povolení. Tento audit soukromý konfigurační soubor nečetl a build nespustil.

## Živé zapojení klientů

`ApiClient.create` i samostatné `authDio` začínají s `ServerConfig.baseUrlProDio` a registrují se přes `ServerConfig.pripojDio`. `_nastavVPameti` při změně originu přepíše `dio.options.baseUrl` všem připojeným klientům a vyšle `ValueNotifier`.

Služba na pozadí nepoužívá vlastní fallback: čte `ServerConfig.adresaProIzolat`. Crash reporter, telemetrie chyb a heartbeat používají `ServerConfig.adresaProOdeslani`. Prázdný `baseUrlProDio` znamená „server neznámý“, nikoli náhradní produkční adresu.

## Změna serveru na přihlašovací obrazovce

`ServerPole` je přímo součástí `LoginPage`. Při uložení běží toto pořadí:

1. normalizovat a zkontrolovat povolený origin;
2. při shodě se současným originem skončit beze změny;
3. ještě před sítí spočítat neodeslané záznamy; nejistota má blokovat;
4. ověřit nový server jednorázovým `GET /api/v1/version-info`; odpověď musí obsahovat řetězec `min_supported_version`;
5. až po úspěchu zapsat origin i zrcadlo izolátu, přepnout Dio klienty a uložit oznámené moduly serveru.

Pokud zadaná adresa po normalizaci odpovídá současnému originu, změna skončí jako `bezeZmeny` ještě před počítáním neodeslaných záznamů a před síťovým ověřením. Tento krok nemění účet; jiný účet na stejném serveru se řeší až přihlášením.

Nedostupná adresa a odpověď, která nevypadá jako GlucoBite, jsou dva různé výsledky. Moduly jsou aditivní: starší server bez `modules` zůstává ve stavu „neznámo“. Odkaz registrace vyžaduje buildový příznak a není zobrazen, když server výslovně vrátí `registration: false`.

## Identita účtu a okamžik úklidu

Lokální identita není jen číselné serverové ID. Je to dvojice **normalizovaný origin + `userId` z claimu `sub`**. Stejné číslo na jiném serveru je jiná identita.

Samotné uložení nové adresy nemaže zdravotní data. Do `bg_account_key` zapíše stav `novy-origin|` bez přihlášeného účtu. Teprve úspěšný login porovná nový `sub` s uloženým ID a nový origin s `active_account_server`.

Před uložením access tokenu jiného účtu nebo serveru `_odmitnoutKvuliNeodeslanym` zkontroluje neodeslané položky. Při blokaci ručního přihlášení se nový access token neuloží, kód se best-effort pokusí vymazat cookie jar, zvýší generaci relace a vyhodí `NeodeslaneZaznamyException`; reconcile ani následný sync nezačnou. Biometrická cesta používá stejné přihlášení. Automatická obnova používá stejnou datovou pojistku, ale při blokaci pouze vrátí `false`: nový token neuloží a reconcile nespustí, cookie jar však v této větvi nemaže.

Kompatibilitní meze jsou záměrně mírnější: chybějící uložené ID znamená první běh izolace a bez wipu pouze uloží aktuální ID; chybějící uložený nebo cílový server sám změnu serveru neprokazuje. Jiné ID na stejném známém serveru je přepnutí účtu, ale nedostane volbu karantény určenou jen pro jiný server.

Pojistka není bezvýhradně fail-closed. Nečitelný JWT, chybějící `AccountScope` nebo chybějící `AppDatabase` vrátí z `_odmitnoutKvuliNeodeslanym` `null` a přihlášení pokračuje. Také `_reconcileAccount` při nečitelném JWT nebo chybějícím `AccountScope` úklid přeskočí. Produkční `configureDependencies()` všechny tři závislosti zapojuje; větve jsou ale výslovné fail-open meze zdroje, ne důkaz blokace.

Když nic neblokuje a jde o jinou identitu, `_reconcileAccount` zastaví account-bound pollery a vyčistí lokální zdravotní data, frontu synchronizace, kurzory, místní fotografie, CGM přihlašovací údaje, osobní nastavení a další cache předchozího účtu. Následně uloží nové ID, `active_account_server` a `bg_account_key = origin|id`.

## Co blokuje změnu serveru nebo účtu

Jediným souhrnným počítadlem je `AppDatabase.pocetNeodeslanych`.

| Zdroj | Blokuje | Poznámka |
|---|---:|---|
| sedm zdravotních tabulek | ano | stavy `pending`, `pending_update`, `deleted` |
| `sync_queue` | ano | všechny typy, včetně neznámého |
| dvě fronty fotek jídel | ano | poškozený/nečitelný stav se nepovažuje za nulu |
| souborová fronta Syai | ano | před přepnutím se zkusí převést na pending glykémie v DB |
| `app_event_logs` | ne | diagnostika se ukáže a při zahození odstraní, sama přechod neblokuje |

Jakmile kontrola zná identitu a má databázi, selhání souhrnného počítání vytvoří syntetickou blokující čekající operaci, takže toto „nevíme“ není nula. Stejně se blokuje neúspěšný převod Syai, pokud jej následný počet nedoloží. Existují však dvě odlišné fail-open meze: auth pojistka bez čitelného JWT, `AccountScope` nebo `AppDatabase` kontrolu přeskočí a widget `ServerPole` bez registrované databáze vrátí prázdný počet. V produkčním startu je databáze i scope registrována před UI, ale veřejný popis nesmí tyto větve zaměnit za fail-closed počítání.

## Soubor, karanténa a zahození nejsou totéž

Přenositelných je jen sedm druhů nových `pending` zdravotních záznamů bez serverového ID. Neodeslané opravy a smazání starších záznamů, fotografie a ostatní operace fronty se nepřenášejí. Syai položky se nejprve zkusí převést do DB.

- **Uložit do souboru:** aplikace vytvoří trvalou kopii přenositelných položek, zpětně ji přečte a ověří. Teprve dalším vědomým „uvolněním“ odstraní živé neodeslané položky; nepřenositelné zůstanou jen jako uvedené počty a z telefonu se při uvolnění zahodí. Pokud mezitím něco přibylo, uvolnění se zastaví. Soubor lze později importovat v Nastavení.
- **Odeslat až na nový server:** jen při změně serveru, ne při jiném účtu na stejném serveru. Přenositelné položky se nejprve zapíší a ověří v místní karanténě; pak se živé neodeslané vyčistí, včetně nepřenosných položek, na které dialog upozornil. Karanténa se sama neodesílá, není v grafu ani IOB a první účet přihlášený na cílovém serveru si ji před nabídkou přenosu přiřadí. Import vyžaduje náhled a potvrzení `MOJE`. Odmítnutí nebo nepotvrzený náhled nic nemaže, ale všechny řádky označí `odmitnuto`; nabídka přenosu se už neopakuje a zbývá export nebo zahození. Chyba načtení či nabídky po přihlášení login nezruší a karanténa zůstane.

## Co je vidět v Nastavení

Nastavení ukazuje aktuální origin, ale nenabízí jeho přímou změnu: odkazuje na odhlášení a přihlašovací obrazovku. Když je origin neznámý nebo pozadí uložilo `no_server_configured`, zobrazí upozornění, že Libre alarmy mohou dál běžet, ale data se na server neodesílají. Vedle je import uložených neodeslaných dat a případný pruh karantény. První čtení pruhu má [třísekundovou prezentační mez](mobilni-ochrany-r1-md.md#md-5-trisekundovy-stav-neznamy): timeout ukáže „nevíme“ a neruší Future; bez dostupné DB se timer nezaloží, takže skrytý pruh sám nedokládá nulu.

## Hranice ověření

Staticky byly přečteny current soubory `ServerConfig`, obě části pole Server, DI, oba Dio callery, login, Nastavení, identita účtu a vymezené části počítání/exportu/karantény. Celý přibližně 1400řádkový přenosový modul nebyl znovu významově auditován; čteny byly jen jeho modely, sběr a přesun do karantény. Testy byly použity pouze jako statická evidence názvů a zapojení, nikoli spuštěny. Neběžel Flutter/Dart, AST, parser, databáze, SQL, HTTP, build, deploy ani zařízení.

Úplná reference tří modulů: [konfigurace a migrace](../reference/mobile/server-config.md), [rozhodnutí o změně](../reference/mobile/server-pole-logika.md) a [widget s potvrzovacími akcemi](../reference/mobile/server-pole.md).
