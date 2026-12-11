# Backend Dexcom Share: připojení, polling a příjem dat

Vlastník oblasti: backend a integrace CGM. Stav: přezkum oblasti z 24. 10. 2026, změněná normalizace jednotlivých čtení doplněna podle kódu 29. 10. 2026; bez nového ověření nasazení. [Uživatelská cesta](../uzivatel/senzory.md) · [API](../api/operace/dexcom.md) · [23 individuálních definic](../reference/backend/dexcom-share-provider.md). Přezkum kódu nenahrazuje přihlášení k poskytovateli, databázový průchod ani ověření na telefonu.

## Aktivní tok a hranice odpovědnosti

FastAPI registruje router pod `/api/v1/dexcom`. POST `/connect` ověří credentials jedním knihovním fetchem a uloží jejich oddělené Fernet ciphertexty. DELETE `/disconnect` deaktivuje propojení a ciphertexty vyprázdní. GET `/status` přímo čte propojení bez dešifrování nebo provider requestu.

`main` spouští již dokumentovaný `tasks.dexcom_sync` loop. Ten vybere aktivní uživatele s aktivním propojením a volá `DexcomShareService.sync_from_db`. Služba načte a dešifruje údaje, přes `asyncio.to_thread` vytvoří synchronního klienta a načte body, normalizuje je, připojí kvalitu a předá `GlucoseService.create_batch`. Vlastní služba nemá globální klient, cursor, per-user plánovač, provider session cache ani generační ochranu. [Samostatný přijatý přezkum časování](dexcom-zarovnani.md) zůstává odděleně zachováno.

Jde o vlastní obal knihovny pro Share follower rozhraní. Nevstupuje přímo do senzoru, neprovádí BLE a není implementací oficiálního vývojářského OAuth API Dexcom. Veřejnou dokumentaci správce knihovny zde používáme pro provenance; žádné přihlášení, provider volání nebo instalovaný balíček nebyl spuštěn.

## Veřejné endpointy

| Endpoint | Vstup a výstup | Podstatná hranice |
|---|---|---|
| POST `/api/v1/dexcom/connect` | username/password str délky 1–255, region regex `us|ous|jp`, default ous; response connected/message | Auth a podmíněná gate `third_party_integrations`. Fetch úspěch stačí i bez jediného bodu. ValueError s BAD_CREDENTIALS →401, jiný ValueError →502. |
| DELETE `/api/v1/dexcom/disconnect` | Bez body, 204 i bez řádku | Nemá consent gate, stále ale má `_service` a tím požadavek na neprázdný a platný Fernet klíč. |
| GET `/api/v1/dexcom/status` | connected + nullable region/last_sync text | Nemá key/service dependency. connected znamená pouze aktivní lokální řádek. |

Schémata nemají vlastní validator nebo trim; délka credentials proto není ověření jejich obsahu. Status response má plain Optional[str] pro region i last_sync, nikoli validátor enumu/ISO nebo stáří. Runtime hodnotu `consent_enforced` jsme nezjišťovali; gate závisí na její hodnotě. Veřejný request a interní přímé volání service mají rozdílné validační hranice.

## Klíč, heslo, region a session

Skutečná společná property je `settings.cred_encryption_key`. Staré komentáře o `DEXCOM_ENCRYPTION_KEY` či `DEXCOM_SHARE_USERNAME/PASSWORD` nejsou současný způsob, jímž router a task údaje získávají. Hodnoty konfigurace a tajné údaje se nečetly. `_get_encryption_key` testuje jen neprázdnost; formát ověří až Fernet konstruktor.

Connect nejprve dělá ve threadu login+fetch (60 minut, max 1). Po jeho úspěchu šifruje a upsertuje propojení s active=True. Heslo se nehashuje: aplikace potřebuje dešifrovatelný údaj pro další knihovní klienty. Reconnect nepřepisuje last_sync_at. Vlastní logy provider chyb používají název typu a technický kontext, ne hodnoty credentials.

UUID tvar username se předává jako `account_id`, jinak jako `username`; není zde trim ani rozpoznání emailu/telefonu. První pokus předá `region`, TypeError zkusí legacy `ous`, další TypeError positional argumenty. Legacy bool rozlišuje pouze US/ostatní, tedy ne samostatné JP. Poslední varianta navíc ztrácí Account ID keyword. TypeError catch může zachytit i chybu uvnitř konstruktoru, nikoli jen neznámou signaturu.

Každý `_fetch_readings` vytváří nového klienta. Aktuální [primární dokumentace pydexcom](https://gagebenne.github.io/pydexcom/pydexcom.html) ukazuje konstrukci HTTP session a jediné opakování čtení po SessionError. Vlastní wrapper další retry ani timeout nenastavuje. `backend/requirements.txt` má pouze `pydexcom>=0.5.0`; aktuální publikovaný zdroj nelze ztotožnit s neověřenou instalovanou verzí. [Knihovní regiony](https://gagebenne.github.io/pydexcom/pydexcom/const.html) potvrzují rozlišení us/ous/jp v současném upstreamu, nikoli funkčnost legacy větví na serveru.

<a id="calc-dexcom-epoch-identity"></a>
## Čas, jednotky a identita

**Technická karta `CALC-DEXCOM-EPOCH-IDENTITY`: Časová a sekundová identita.** Následující podmínky popisují chování softwaru; nejde o hranice klinické přesnosti senzoru nebo klinické doporučení.

`_reading_epoch_s(dt)` provádí přesně `int(dt.timestamp())`. Aware vstup respektuje pásmo; naivní vstup podle [Python 3.14 datetime kontraktu](https://docs.python.org/3.14/library/datetime.html#datetime.datetime.timestamp) znamená systémový lokální čas. Helper nepovažuje libovolný naivní vstup automaticky za UTC. Následující `datetime.fromtimestamp(epoch_s,tz=UTC)` vytvoří aware UTC. Zlomky sekund se odříznou; stejná epocha je součástí klíče.

Ve vlastním modulu zůstává rozpor: úvod tvrdí naive UTC a odkazuje na neexistující `_to_utc`, helper docstring předpokládá naive lokální WT round-trip. Aktuální [publikovaný kód pydexcom](https://gagebenne.github.io/pydexcom/pydexcom.html) však parsuje DT s explicitním offsetem a vystavuje aware datetime. Žádná z komentářových verzí proto není doloženou univerzální vlastností instalovaného upstreamu. Tyto hranice jsou popsány jako source/provenance, bez reálného časového měření.

Normalizace dává přednost raw mg/dL: nejprve atributu `value`, a jen je-li None, atributu `mg_dl`. Přítomný raw převede jako `float(raw) / MGDL_PER_MMOL`; sdílená konstanta z `services.glucose_stats` je 18.0. Tato větev neprovádí round. Pouze pokud oba raw atributy chybějí, použije `round(float(mmol_l),2)`. Neplatný přítomný raw se nezachraňuje jiným atributem nebo knihovním mmol_l. Raw metadata se později ukládají jako `int(raw)`; nejsou dalším podkladem přepočtu zpět z mmol/L.

Položky bez datetime nebo bez obou číselných podkladů (raw i mmol_l) se přeskočí. Samotná absence mmol_l nevadí, pokud je raw přítomný a projde konverzí. Hodnota až po zvolené konverzi, tedy raw/18 nebo fallback round 2, musí být včetně mezí 0.5–40 mmol/L. Čas striktně nad jednou zachycené now+5 minut se přeskočí; obecný GlucoseReadingItem dovoluje 15 minut, tedy wrapper je přísnější. FiniteFloatModel odmítá NaN/Infinity při modelové validaci. Pro stará data tu není explicitní dolní časový filtr. Výjimky TypeError/ValueError/OSError z první konverze se přeskočí, OverflowError není v tomto catch. Široké schema try nekryje getter položky, iterátor nebo trend helper.

Serverový `idempotency_key` je `dexcom_{epoch_s}`, source je `dexcom_share`, is_calibration=False. Mobilní čtený insert vytváří `localUuid=dexcom_${it.epochSeconds}` a sync push ho odesílá jako idempotency_key. Shoda formátu je staticky doložena, shoda hodnot skutečného měření napříč oběma upstream parsery se zde netestovala. Kolize stejné sekundové identity spojuje body v rámci user; body s rozdílným klíčem se takto nesloučí.

<a id="calc-dexcom-normalization-guards"></a>
## Dedup, kvalita a transakce

**Technická karta `CALC-DEXCOM-NORMALIZATION-GUARDS`: Normalizace, odmítnutí a význam kotvy.** Přítomný raw mg/dL se vydělí 18.0 bez round; pouze při jeho absenci se knihovní mmol/L zaokrouhlí na dvě místa. Potom se zkontroluje rozsah 0,5–40 včetně mezí a čas nejvýše jednou zachycené now + pět minut. Následuje `int(raw)` v konstrukčním bloku a finite validace DTO, teprve potom trend metadata a příjem popsaný níže. Nejde o hranice klinické přesnosti senzoru nebo klinické doporučení.

Následující příklady jsou odvozené ručním čtením větví, nikoli nově spuštěné testy. Předpokládají platné razítko a ostatní atributy:

| Vstupní atributy | Výsledek zvolené větve |
|---|---|
| value=180, mmol_l=9.9 | 180/18 = 10 mmol/L, raw_value=180; knihovní hodnota se nepoužije. |
| value=None, mg_dl=180, mmol_l=9.9 | Stejný převod na 10 mmol/L. |
| value="bad", mg_dl=180, mmol_l=10 | Přeskočení při float; žádný fallback. |
| value="180.0", mmol_l=10 | Float převod uspěje, ale pozdější int textu selže; bod se přeskočí v konstrukčním catch. |
| oba raw=None, mmol_l=5.556 | Pouze záložní větev dává 5.56 mmol/L a raw_value=None. |
| raw=9 / raw=720 / raw=721 | 0.5 a 40 projdou numerickou mezí; 721/18 je nad 40 a neprojde. |

Numerické meze se posuzují po zvolené konverzi. Záložní mmol_l=0.496 se round 2 změní na 0.5 a touto mezí projde, zatímco raw=8.928 dává 0.496 a mezí neprojde. To popisuje programové pořadí operací. NaN samotná porovnání s mezemi nezastaví. Pokud pochází ze záložní mmol_l větve, odmítne jej finite DTO; při raw NaN může bod dříve odmítnout int(raw) před konstrukcí DTO. Žádný příklad neprokazuje klinickou správnost nebo skutečný výsledek provideru.

`GlucoseService.create_batch` hledá podle user_id+idempotency_key, včetně tombstones. Existující řádek je duplicate; tento ingest ho neoživí. Nenulový nový quality flag může doplnit dosud null flag u duplicity, nevymaže ho. Nový bod se zapisuje v item savepointu, per-item selhání se vrátí jako rejected. Přijme-li něco nebo doplní flags, batch sám commitne a případně vytvoří audit.

Před batch se volá registr `dexcom_share` s `SensorState.unknown()`, tedy vlastní cesta nedokládá aktivaci, expiraci nebo warmup konkrétního senzoru. Trend metadata a heuristika kvality slouží k označení, nikoli filtrování či prokázání biologické platnosti měření. `evaluate` zachová pořadí a délku; při vyhodnocení chyby wrapper pokračuje bez flags. Samotný lookup guardu je mimo tento catch. Klinická správnost ani kvalita konkrétního senzoru nebyla ověřována.

Neprázdný normalizovaný batch následně nastaví last_sync_at na aktuální serverový čas a commitne znovu. Proto data a tato kotva nejsou nutně jediná atomická operace: druhý commit může selhat po úspěšném zápisu bodů. Bez validních normalizovaných položek se kotva neposouvá. Samé duplicity nebo odmítnuté body ji naopak při neprázdném vstupu posunout mohou.

`fetched` je počet normalizovaných položek, nikoli počet upstream raw objektů. `flagged` je počet nenulových vstupních flags, nikoli počet nově uložených nebo nově označených řádků. Stav `ok` může mít rejected>0 a accepted=0. Prázdná větev nemá stejné klíče jako neprázdná. connected, `_last_run`, last_sync_at a čas měření jsou čtyři rozdílné informace.

## Chyby a opakování

| Fáze | Přesné chování vlastního kódu |
|---|---|
| Connect fetch | Název typu obsahující Account/Argument/Credential/Session → BAD_CREDENTIALS; ostatní →DEXCOM_UNAVAILABLE. Další encrypt/DB chyby leží mimo tento fetch catch. |
| Decrypt v sync | ValueError →error/decrypt_failed; bez deaktivace nebo mazání propojení. |
| Polling fetch | Typová síťová větev a jméno SessionError →transient. INVALID_JSON →transient. Jiný přítomný enum kromě UNEXPECTED →trvalá větev před HTTP statusem. Jinak status 429/500/502/503/504 →transient. |
| Výsledek fetch error | Vždy dict status=error, reason=jméno typu. Transient mění warning/telemetry=False oproti ERROR; návrat nedává transient/http_status. |
| Jiné chyby sync | Konverze mimo item catch, create_batch či závěrečný commit mohou uniknout do _sync_user catch. |

Stejné jméno SessionError má při connect jinou klasifikaci než při pollingu. Upstream status helper čte nejvýše pět výjimek přes cause-or-context, response.status_code nebo textový regex. Nevypisuje celé upstream tělo. Klasifikace není garance, že další pokus uspěje. Vlastní kód nečte Retry-After a nemá exponenciální backoff; opakování zajišťuje další scheduler tik.

Výchozí okno je 1440 minut/max288, bez cursoru a bez dělení delšího backfillu. [Současná knihovní dokumentace](https://gagebenne.github.io/pydexcom/pydexcom.html) omezuje argumenty na stejné maximum; vlastní komentář o 24h historii se zde nepovyšuje na závazek výrobce nebo dosaženou úplnost dat.

## Background, priorita a cleanup

Aktuální kontextový scheduler má spánek 60–300 sekund s heuristickou rezervou 45 sekund po očekávaných 300 sekundách od čtení. Filtr aktivního účtu a propojení leží před service. Advisory lock omezuje souběh scheduler instancí, ale nezamyká HTTP reconnect/disconnect a v-flight provider thread. Service po fetchi neověřuje znovu is_active ani generaci; možnost závodu je statická hranice, nikoli doložená provozní událost.

Ingest nepoužívá zdrojovou preferenci k zastavení ukládání Dexcomu. Tu uplatňuje až sdílený `cgm_source_priority`: aktuální výběr podle latest/prefer s fallbackem při stáří preferovaného nad 15 minut; alarmová funkce navíc omezuje čerstvost a v default latest režimu při nejméně dvou čerstvých zdrojích vrací nejnižší hodnotu. Nejde o potvrzení, že každá obrazovka či alarmový caller tuto cestu ve všech větvích používá; zde je doložen přečtený modul.

HTTP DELETE zachová řádek i data, vyprázdní ciphertexty a nevolá provider revoke/logout. Odvolání souhlasu deaktivuje propojení ve společné revoke transakci a ciphertexty ponechá. Deaktivovaný účet scheduler přeskočí. Žádná z těchto operací zde nezaručuje zastavení už rozběhnutého requestu. Vlastní obal po fetchi explicitně nezavírá knihovní klienta; životnost a cleanup interní session nelze bez skutečné verze a runtime z tohoto faktu dále odvodit.

[Přesná reference](../reference/backend/dexcom-share-provider.md) rozlišuje vlastní helpery, veřejné handlerové větve a deklarativní schémata. [Časování dalších tiků](dexcom-zarovnani.md) má samostatné dřívější důkazy; nové pomocné funkce je automaticky nepřebírají.
