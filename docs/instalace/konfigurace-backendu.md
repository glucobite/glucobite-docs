# Konfigurace backendu

[Instalace](README.md) · [Architektura](../technika/architektura.md) · [Reference Settings](../reference/backend/zivotni-cyklus.md)

Vlastník: správce backendu. Vydání: [snímek V1](../zmeny/vydani.md). Původní úplná kontrola Settings má vlastní dobový rozsah. Následný omezený doplněk níže aktualizuje STATUS_USER_ID, přidává MODEL_SHADOW_USER_ID a jejich společný validator; neprohlašuje nový úplný přezkum ostatních polí nebo soukromého serveru. Skutečný soukromý `.env` nebyl čten. Tato kapitola zahrnuje model Settings; další přímé proměnné prostředí, konfigurace dohledu, sestavení mobilu a hodinek jsou samostatné oblasti, nikoli automaticky pokryté touto tabulkou.

## Načítání a účinnost

Priorita v používané pydantic-settings 2.2.1 je: konstrukční argumenty → prostředí procesu → `.env` v pracovním adresáři → případné soubory tajemství → kódové defaulty. Aplikace adresář souborových tajemství výchozím nastavením neurčuje. ENV názvy jsou case-insensitive; neznámé modelové položky se ignorují. `_env_file=None` vypíná dotenv, nikoli OS prostředí. Alias `DATA_ENCRYPTION_KEY` zastupuje backing pole `data_encryption_key_setting`; jde o jednu nastavovací položku. Instance se při prvním volání uloží do cache. Změna souboru bez restartu není změnou běžícího procesu. Uváděné výchozí hodnoty jsou z kódu, nikoli z autorovy instalace. Docker navíc má dvě role konfigurace: `env_file` pro proces backendu a interpolaci `${DB_PASSWORD}` při čtení Compose. Heslo v URL a heslo databázového kontejneru se musí shodovat, jejich rozdíl žádný zdejší validator neopraví.

Příklady s `<...>` jsou záměrné zástupné hodnoty, nejsou spustitelné přihlašovací údaje. Doména `example.invalid` je syntetická. Produkční šablona obsahující CHANGE_ME neprojde kontrolou tajemství bez vlastního doplnění. Není vhodné kopírovat přístupové údaje mezi rolí správce, JWT, servisním API, šifrováním a podepisováním APK.

U každé položky je typ, kódový default, povinnost a citlivost, příjemce v popisu, příklad a dopad změny. Všechna pole Settings se obnovují až novou instancí procesu; případné změny klientů či dat nad tento restart jsou popsány výslovně.


## SMTP a odesílání e-mailů

`SMTP_HOST`, `SMTP_USER` a `SMTP_PASSWORD` nemají funkční neprázdný fallback a jsou povinné pro reset i crash e-mail. Host se při importu ořízne, ale user a password nikoli; whitespace-only user/password proto projdou bool bránou, aniž by dokazovaly použitelnou konfiguraci. `SMTP_PORT` má výchozí `465`; nečíselná hodnota selže už při importu modulu. `SMTP_FROM` se ořízne a při prázdnu přebírá `SMTP_USER`. Crash report navíc vyžaduje oříznuté `CRASH_REPORT_EMAIL_TO`; bez něj je e-mailová větev vypnutá. Skutečné hodnoty patří do chráněného prostředí a nebyly v dokumentační revizi čteny.

<a id="cfg-be-environment"></a>

## `ENVIRONMENT`

Identita `CFG-BE-ENVIRONMENT`. Typ `str`; kódový default: `'development'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Volba prostředí pro konfiguraci, registraci interních API dokumentů a validaci tajemství. Swagger/ReDoc se vystaví pouze při přesném development; production/prod po normalizaci zpřísní tajemství. Rate limiter čte ENVIRONMENT samostatně a vypíná se pouze pro přesné test.

Syntetický příklad: `production`.


<a id="cfg-be-debug"></a>

## `DEBUG`

Identita `CFG-BE-DEBUG`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Podrobnost aplikačního logování a SQLAlchemy echo. Zapnutí zvětšuje objem a citlivost výpisů; není vhodnou náhradou cílené diagnostiky.

Syntetický příklad: `false`.


<a id="cfg-be-database-url"></a>

## `DATABASE_URL`

Identita `CFG-BE-DATABASE-URL`. Typ `str`; kódový default: `bez výchozí hodnoty`. Povinnost: povinné při konstrukci Settings. Citlivost: **tajné**.

Spojovací URL async PostgreSQL pro engine a Alembic. Obsahuje přihlašovací údaje. Název hostitele platí v prostředí procesu; localhost v kontejneru není hostitelská DB.

Syntetický příklad: `postgresql+asyncpg://glucobite:<vlastni-heslo>@glucobite_db:5432/glucobite`.


<a id="cfg-be-db-pool-size"></a>

## `DB_POOL_SIZE`

Identita `CFG-BE-DB-POOL-SIZE`. Typ `int`; kódový default: `10`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Počet běžných spojení aplikačního poolu. Změna ovlivní spotřebu DB spojení a souběh; není to počet uživatelů.

Syntetický příklad: `10`.


<a id="cfg-be-db-max-overflow"></a>

## `DB_MAX_OVERFLOW`

Identita `CFG-BE-DB-MAX-OVERFLOW`. Typ `int`; kódový default: `20`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Další spojení nad běžný pool při zatížení. Sčítá se přes procesy/instance; migrace a jiné procesy mohou mít další spojení.

Syntetický příklad: `20`.


<a id="cfg-be-db-pool-recycle"></a>

## `DB_POOL_RECYCLE`

Identita `CFG-BE-DB-POOL-RECYCLE`. Typ `int`; kódový default: `3600`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Stáří spojení v sekundách, po kterém pool při dalším použití obnoví spojení. Nejde o délku databázové transakce.

Syntetický příklad: `3600`.


<a id="cfg-be-jwt-secret-key"></a>

## `JWT_SECRET_KEY`

Identita `CFG-BE-JWT-SECRET-KEY`. Typ `str`; kódový default: `bez výchozí hodnoty`. Povinnost: povinné při konstrukci Settings. Citlivost: **tajné**.

Tajemství pro podepisování a ověřování JWT. Production kontroluje nejméně 32 znaků a vybrané slabé vzory. Změna zneplatní dříve podepsané tokeny; není šifrovacím klíčem uložených připojení.

Syntetický příklad: `<vlastni-nahodne-tajemstvi-nejmene-32-znaku>`.


<a id="cfg-be-jwt-algorithm"></a>

## `JWT_ALGORITHM`

Identita `CFG-BE-JWT-ALGORITHM`. Typ `str`; kódový default: `'HS256'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Algoritmus JWT pro bezpečnostní helpery. Ověřovaný dokumentovaný výchozí algoritmus je HS256; svévolná změna není postup migrace existujících tokenů.

Syntetický příklad: `HS256`.


<a id="cfg-be-access-token-expire-minutes"></a>

## `ACCESS_TOKEN_EXPIRE_MINUTES`

Identita `CFG-BE-ACCESS-TOKEN-EXPIRE-MINUTES`. Typ `int`; kódový default: `60`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Platnost přístupového tokenu v minutách. Kratší doba zvyšuje potřebu obnovy; již vydaný token nese vlastní expiraci.

Syntetický příklad: `60`.


<a id="cfg-be-refresh-token-expire-days"></a>

## `REFRESH_TOKEN_EXPIRE_DAYS`

Identita `CFG-BE-REFRESH-TOKEN-EXPIRE-DAYS`. Typ `int`; kódový default: `30`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Počáteční platnost obnovovací relace a posuvná délka při její obnově, ve dnech. Neobnovuje prošlý či odvolaný token. Při loginu se maximální délka 365 dní nepoužije; při refresh kandidáta omezuje REFRESH_TOKEN_MAX_LIFETIME_DAYS a pravidlo nezkrácení.

Syntetický příklad: `30`.


<a id="cfg-be-refresh-token-max-lifetime-days"></a>

## `REFRESH_TOKEN_MAX_LIFETIME_DAYS`

Identita `CFG-BE-REFRESH-TOKEN-MAX-LIFETIME-DAYS`. Typ `int`; kódový default `365`. Nepovinná netajná provozní volba.

Horní hranice nově vypočteného konce při obnově, ve dnech od vzniku relace. Dosavadní pozdější konec se nezkracuje. Při počátečním loginu se tato položka nepoužije a konfigurace nekontroluje její vztah k REFRESH_TOKEN_EXPIRE_DAYS. [Přesné pravidlo a chyby](../technika/platnost-prihlaseni-server.md).

Syntetický příklad: `365`.

<a id="cfg-be-allowed-origins"></a>

## `ALLOWED_ORIGINS`

Identita `CFG-BE-ALLOWED-ORIGINS`. Typ `list[str]`; kódový default: `['http://localhost:8765']`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

JSON seznam povolených browser originů pro CORS. Nejde o přihlášení ani firewall; mobilní nativní klient nemá stejný browser mechanismus. credentials=True, metody jsou v main pevně vyjmenovány.

Syntetický příklad: `["https://api.example.invalid"]`.


<a id="cfg-be-app-port"></a>

## `APP_PORT`

Identita `CFG-BE-APP-PORT`. Typ `int`; kódový default: `8765`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Číslo hlášené při startu. Docker CMD má port 8765 přímo; tato položka sama nepřepíše Uvicorn ani mapování portů.

Syntetický příklad: `8765`.


<a id="cfg-be-admin-email"></a>

## `ADMIN_EMAIL`

Identita `CFG-BE-ADMIN-EMAIL`. Typ `str`; kódový default: `projektový servisní identifikátor; nastavte vlastní`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **identifikátor nebo kontakt, neveřejný podle kontextu**.

Adresa prvního správce pro seed; heslo resetovacího routeru a SMTP mají navíc vlastní čtení env. Změna po naplnění DB nepřejmenuje existující účet.

Syntetický příklad: `spravce@example.invalid`.


<a id="cfg-be-admin-password"></a>

## `ADMIN_PASSWORD`

Identita `CFG-BE-ADMIN-PASSWORD`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Neprázdné heslo prvního správce se při seedu ukládá jako hash; vybrané známé slabé hodnoty production odmítá, délku hesla ale backend nekontroluje. Instalační pomocník `deploy/glucobite.py` odmítne neprázdné heslo kratší než 12 znaků; když `.env` vyplňujete ručně, zvolte aspoň 12 znaků sami. Prázdná nebo pouze whitespace hodnota je naopak platný režim: seed správce přeskočí a na úplně prázdném serveru se správcem stane první úspěšně registrovaný účet. Současný kód repozitáře (R3-8) k tomu vyžaduje jednorázový [instalační kód](../reference/backend/instalacni-kod.md), který startup vypíše do logu; starší backend bez této změny, například historický 1.52.0, jej nevyžadoval. Nasazení run5 1.53.0 a pozdějšího 1.54.0 už [projektová evidence dokládá](../zmeny/vydani.md); chování své instance určete podle její skutečné verze, nikoli stáří tohoto příkladu. Změna env po vzniku uživatele heslo ani roli existujícího účtu nezmění. První registraci může omezit samostatné [FIRST_ADMIN_EMAIL](#cfg-be-first-admin-email), které ADMIN_EMAIL automaticky nedoplňuje.

Syntetický příklad: `<vlastni-silne-jedinecne-heslo>`.


<a id="cfg-be-first-admin-email"></a>
## `FIRST_ADMIN_EMAIL`

Identita `CFG-BE-FIRST-ADMIN-EMAIL`. Python pole `first_admin_email`, typ `str`, kódový default prázdný text `''`; pole není povinné. Citlivost: identifikátor nebo kontakt, neveřejný podle kontextu.

Volitelně vyhrazuje e-mail první správcovské registrace na úplně prázdném serveru. V současném kódu repozitáře se porovnává až po platném instalačním kódu a heslové policy; na backendu bez R3-8 jde o registraci bez kódu. Hodnotu gate ořízne a porovná po lower-case se zadanou adresou. Neprázdná neshoda vede po auditu a commitu na 403, bez pokračování veřejnou nebo studijní větví. Prázdná či whitespace hodnota rezervaci nevynucuje; při vypnutém seedu a prázdných users může startup zaznamenat `seed.first_admin_unprotected`, ale registraci tím nezablokuje.

`ADMIN_EMAIL` tuto hodnotu nedoplňuje a nadále označuje seed účet při neprázdném `ADMIN_PASSWORD`. Jakmile v users existuje libovolný účet, první-admin cesta se neprovede: pozdější nastavení nikoho nepřejmenuje ani nezmění jeho roli. Porovnání adresy není ověřením vlastnictví schránky a není instalačním tajemstvím; tím je od R3-8 samostatný jednorázový kód z logu, pro který žádná nová proměnná prostředí nevzniká. Deklarace používá str, nikoli EmailStr; samotný nový gate adresu formátově ani doručováním neověřuje.

Syntetický příklad: `spravce@example.invalid`. Účinnost změny vyžaduje načtení odpovídající nové instance konfigurace; editace souboru sama běžící objekt nezmění. [Postup a chyby](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce) · [Přesné porovnání a serverové zprávy](../reference/backend/registracni-brany.md).

<a id="cfg-be-status-api-key"></a>

## `STATUS_API_KEY`

Identita `CFG-BE-STATUS-API-KEY`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Servisní tajemství pro health/ops, poslední jídlo a další explicitně chráněné stavové cesty. Prázdno uzavírá přístup. Držitel může získat i zdravotní obsah posledního jídla.

Syntetický příklad: `<samostatny-stavovy-klic>`.


<a id="cfg-be-admin-dashboard-service-key"></a>

## `ADMIN_DASHBOARD_SERVICE_KEY`

Identita `CFG-BE-ADMIN-DASHBOARD-SERVICE-KEY`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Servisní tajemství interního dohledu; backend navíc požaduje přístupový token správce. Musí souhlasit s konfigurací klienta dohledu. Zdejší validátor slabých tajemství tuto položku nekontroluje.

Syntetický příklad: `<samostatny-klic-dohledu>`.


<a id="cfg-be-admin-dashboard-manifest-dir"></a>

## `ADMIN_DASHBOARD_MANIFEST_DIR`

Identita `CFG-BE-ADMIN-DASHBOARD-MANIFEST-DIR`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Základní adresář provozních/modelových manifestů dohledu. Prázdná hodnota aktivuje výchozí hledání služby. Přesun mění dostupnost evidenčních karet, nikoli automaticky nasazený model.

Syntetický příklad: `/app/docs`.


<a id="cfg-be-admin-ingest-fresh-cgm-sec"></a>

## `ADMIN_INGEST_FRESH_CGM_SEC`

Identita `CFG-BE-ADMIN-INGEST-FRESH-CGM-SEC`. Typ `int`; kódový default: `1800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Práh čerstvosti účtovaného přenosu CGM v sekundách pro dohled. Jeho agregace považuje za čerstvé stáří menší než práh; nevytváří alarm telefonu.

Syntetický příklad: `1800`.


<a id="cfg-be-admin-ingest-fresh-garmin-sec"></a>

## `ADMIN_INGEST_FRESH_GARMIN_SEC`

Identita `CFG-BE-ADMIN-INGEST-FRESH-GARMIN-SEC`. Typ `int`; kódový default: `10800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Práh čerstvosti účtovaného Garmin přenosu v sekundách; část metrik má vlastní pravidla. Nejde o maximální povolené stáří CGM na hodinkách.

Syntetický příklad: `10800`.


<a id="cfg-be-admin-ingest-fresh-daily-sec"></a>

## `ADMIN_INGEST_FRESH_DAILY_SEC`

Identita `CFG-BE-ADMIN-INGEST-FRESH-DAILY-SEC`. Typ `int`; kódový default: `129600`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Čerstvost denních zdrojů v sekundách v účtovaném dohledu. Změna mění semafor provozu, nikoli datum původního měření.

Syntetický příklad: `129600`.


<a id="cfg-be-patient-ops-enabled"></a>

## `PATIENT_OPS_ENABLED`

Identita `CFG-BE-PATIENT-OPS-ENABLED`. Typ `bool`; kódový default: `True`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Zpřístupní sestavení pacientského provozního řezu. False vede k neinstrumentovanému prázdnému výstupu; nevypíná sledování na telefonech.

Syntetický příklad: `true`.


<a id="cfg-be-patient-ops-cgm-gap-warn-sec"></a>

## `PATIENT_OPS_CGM_GAP_WARN_SEC`

Identita `CFG-BE-PATIENT-OPS-CGM-GAP-WARN-SEC`. Typ `int`; kódový default: `1800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Varování dohledu při CGM mezeře od této délky včetně, v sekundách. Pro kritický stav platí samostatné denní/noční prahy.

Syntetický příklad: `1800`.


<a id="cfg-be-patient-ops-cgm-gap-night-crit-sec"></a>

## `PATIENT_OPS_CGM_GAP_NIGHT_CRIT_SEC`

Identita `CFG-BE-PATIENT-OPS-CGM-GAP-NIGHT-CRIT-SEC`. Typ `int`; kódový default: `10800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Kritický provozní práh CGM mezery během nastavené místní noci, v sekundách a včetně hranice.

Syntetický příklad: `10800`.


<a id="cfg-be-patient-ops-cgm-gap-day-crit-sec"></a>

## `PATIENT_OPS_CGM_GAP_DAY_CRIT_SEC`

Identita `CFG-BE-PATIENT-OPS-CGM-GAP-DAY-CRIT-SEC`. Typ `int`; kódový default: `21600`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Kritický provozní práh CGM mezery mimo noc, v sekundách a včetně hranice.

Syntetický příklad: `21600`.


<a id="cfg-be-patient-ops-heartbeat-interval-sec"></a>

## `PATIENT_OPS_HEARTBEAT_INTERVAL_SEC`

Identita `CFG-BE-PATIENT-OPS-HEARTBEAT-INTERVAL-SEC`. Typ `int`; kódový default: `1800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Interval vracený v konfiguraci monitor heartbeat telefonu. Není zárukou doručení v tomto čase; Android a spojení mohou omezit běh.

Syntetický příklad: `1800`.


<a id="cfg-be-patient-ops-heartbeat-warn-sec"></a>

## `PATIENT_OPS_HEARTBEAT_WARN_SEC`

Identita `CFG-BE-PATIENT-OPS-HEARTBEAT-WARN-SEC`. Typ `int`; kódový default: `5400`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Varování při stáří hlášení telefonu od daného počtu sekund. Nelze je zaměnit za stáří glykémie.

Syntetický příklad: `5400`.


<a id="cfg-be-patient-ops-heartbeat-crit-sec"></a>

## `PATIENT_OPS_HEARTBEAT_CRIT_SEC`

Identita `CFG-BE-PATIENT-OPS-HEARTBEAT-CRIT-SEC`. Typ `int`; kódový default: `10800`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Kritický práh stáří heartbeat v sekundách. Změna upravuje provozní hodnocení, ne chování lokálních alarmů.

Syntetický příklad: `10800`.


<a id="cfg-be-patient-ops-night-start-hour"></a>

## `PATIENT_OPS_NIGHT_START_HOUR`

Identita `CFG-BE-PATIENT-OPS-NIGHT-START-HOUR`. Typ `int`; kódový default: `22`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Celá místní hodina začátku nočního kritického režimu. Používá se i pro interval nočního souhrnu, jehož večerní větev má samostatné omezení popsané u pacientů.

Syntetický příklad: `22`.


<a id="cfg-be-patient-ops-night-end-hour"></a>

## `PATIENT_OPS_NIGHT_END_HOUR`

Identita `CFG-BE-PATIENT-OPS-NIGHT-END-HOUR`. Typ `int`; kódový default: `8`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Celá místní hodina konce noci, výlučná pro aktuální noční režim. Časové pásmo se odvozuje pro pacienta.

Syntetický příklad: `8`.


<a id="cfg-be-patient-ops-pseudonym-salt"></a>

## `PATIENT_OPS_PSEUDONYM_SALT`

Identita `CFG-BE-PATIENT-OPS-PSEUDONYM-SALT`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Tajemství pro stabilní HMAC štítky pacientů. Při prázdnu služba volí servisní klíč dohledu, pak pevný fallback. Změna přejmenuje štítky; krátký pseudonym není zárukou anonymity.

Syntetický příklad: `<samostatne-nahodne-tajemstvi-pro-stitky>`.


<a id="cfg-be-patient-ops-service-accounts"></a>

## `PATIENT_OPS_SERVICE_ACCOUNTS`

Identita `CFG-BE-PATIENT-OPS-SERVICE-ACCOUNTS`. Typ `str`; kódový default: prázdný řetězec, tedy žádná servisní adresa (servisní účet pak pozná jen příznak created_via). Povinnost: má default; server s účtem dohledu nastaví vlastní hodnotu. Citlivost: **identifikátor nebo kontakt, neveřejný podle kontextu**.

Čárkami oddělené e-maily, které dohled vyřazuje jako servisní. Filtr doplňuje created_via. Neodstraňuje účty z DB ani jim sám nedává oprávnění.

Syntetický příklad: `dohled@example.invalid`.


<a id="cfg-be-min-supported-app-version"></a>

## `MIN_SUPPORTED_APP_VERSION`

Identita `CFG-BE-MIN-SUPPORTED-APP-VERSION`. Typ `str`; kódový default: `'1.0.0'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Minimální verze zveřejněná version_info pro klientskou bránu. Je součástí kompatibility; nezaměňovat s pouze informativním hodnocením dohledu.

Syntetický příklad: `1.0.0`.


<a id="cfg-be-latest-app-version"></a>

## `LATEST_APP_VERSION`

Identita `CFG-BE-LATEST-APP-VERSION`. Typ `str`; kódový default: `LATEST_APP_VERSION z build_info`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Poslední zveřejňovaná verze mobilu, výchozí z build_info. Ruční přepsání může být v rozporu se skutečně sestaveným APK. V nasazeném backendu 1.56.11 ze Sestavy 1.0.0 (nasazen 8. 12. 2026 v 07:19, revize `209cd19a9`) je výchozí hodnota `1.52.0`; odpovídá APK 1.52.0+72, nainstalovanému u majitele 7. 12. 2026. Stejnou hodnotu měl backend 1.56.10 (nasazen 7. 12. 2026 ve 20:41, revize `902f92c05`, v `backend/` shodná s `d97657590`). Předtím byla v backendu 1.56.9 (nasazen 3. 12. 2026 ve 13:15, revize `c66dc343d`) výchozí hodnota `1.51.0`; odpovídá APK 1.51.0+71, nainstalovanému u majitele 3. 12. 2026. Předtím byla v backendu 1.56.8 (nasazen 2. 12. 2026 v 11:35, revize `1fa2dea9e`) výchozí hodnota `1.50.0`, stejně jako v backendu 1.56.7 (nasazen 2. 12. 2026 v 07:35, revize `2f4f80998`), který ji zavedl; odpovídá APK 1.50.0+70, nainstalovanému u majitele 1. 12. 2026. Předtím byla v backendu 1.56.6 (nasazen 25. 11. 2026 ve 22:36, revize `a2f4d1a74`) výchozí hodnota `1.49.0`; odpovídá APK 1.49.0+68, sestavenému 25. 11. 2026 ve 22:40 z téže revize a podle changelogu nainstalovanému u majitele 26. 11. 2026 ráno. Novější APK 1.49.1+69 (u majitele 26. 11. 2026 večer až 1. 12. 2026) ani APK 1.50.0+70 (u majitele 1.–3. 12. 2026) výchozí hodnotu backendu 1.56.6 neměnily; zůstala `1.49.0`. Předtím byla v backendu 1.56.5 (nasazen 24. 11. 2026 ve 12:04, revize `9322a5967`) výchozí hodnota `1.48.2`; odpovídá APK 1.48.2+67, sestavenému 24. 11. 2026 a podle changelogu nainstalovanému u majitele 25. 11. 2026. Předtím byla v backendu 1.56.4 (nasazen 20. 11. 2026 ve 20:54, revize `54018eb58`) výchozí hodnota `1.48.1`, stejně jako v backendu 1.56.3 (nasazen 20. 11. 2026 v 19:48, revize `121cc5435`); zavedl ji samostatně nenasazený backend 1.56.2. Odpovídá APK 1.48.1+65, sestavenému 20. 11. 2026, které bylo podle changelogu od téhož dne nainstalované u majitele a má stejný kód aplikace jako APK 1.48.0+64. Dříve byla výchozí hodnota v backendu 1.56.1 (nasazen 19. 11. 2026 ve 13:49, revize `e1cd233a8`) `1.48.0`, což odpovídá APK 1.48.0+64, sestavenému a nainstalovanému 19. 11. 2026, v backendu 1.56.0 (nasazen 18. 11. 2026 v 9:33, revize `1dae80729`) `1.47.0`, což odpovídá APK 1.47.0+63, sestavenému 17. 11. 2026 (instalace nahlášena 19. 11. 2026), v backendu 1.55.3 (nasazen 17. 11. 2026) `1.46.2`, v backendu 1.55.2 (nasazen 16. 11. 2026) `1.46.1`, v backendu 1.55.1 (nasazen 12. 11. 2026 v 7:31) `1.46.0` a v backendu 1.55.0 `1.45.0`; `1.46.0` odpovídá APK 1.46.0+60, nainstalovanému u majitele 12. 11. 2026 dopoledne, `1.45.0` přeskočenému APK 1.45.0+59. Předtím bylo nainstalované APK 1.44.0+58.

Syntetický příklad: `<verze-skutecne-pripraveneho-APK>`.


<a id="cfg-be-app-update-url"></a>

## `APP_UPDATE_URL`

Identita `CFG-BE-APP-UPDATE-URL`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Adresa získání aktualizace předávaná klientovi. Prázdno není distribuční kanál; URL má patřit vlastní důvěryhodné distribuci.

Syntetický příklad: `https://download.example.invalid/app.apk`.


<a id="cfg-be-app-update-message"></a>

## `APP_UPDATE_MESSAGE`

Identita `CFG-BE-APP-UPDATE-MESSAGE`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Doprovodná zpráva nabídky aktualizace. Popisuje konkrétní změnu nebo požadavek kompatibility.

Syntetický příklad: `Je připravena ověřená aktualizace.`.


<a id="cfg-be-update-check-enabled"></a>

## `UPDATE_CHECK_ENABLED`

Identita `CFG-BE-UPDATE-CHECK-ENABLED`. Typ `bool`; kódový default: `True` (`backend/config.py`; `.env.example` uvádí zakomentovaný řádek `UPDATE_CHECK_ENABLED=true`). Povinnost: má default. Citlivost: **netajná provozní volba**.

Zapíná kontrolu nové verze serveru. Server nejvýš jednou za 24 h pošle jeden GET na veřejný seznam vydání GitHubu (`api.github.com`), s obecným User-Agentem a bez údajů o instalaci. Výsledek ukáže stránka Systém dohledu a přihlášeným uživatelům proužek v aplikaci; proužek mají APK 1.45.0+59 a 1.46.0+60 (u majitele nainstalované od 12. 11. 2026), předchozí APK 1.44.0+58 ho nemá. `false` znamená žádné spojení ven a stav „kontrola je vypnutá“. Proměnná je v backendu 1.55.0 i v backendu 1.55.1, nasazeném 12. 11. 2026; skutečnou hodnotu v `.env` serveru dokumentace nečetla. [Reference](../reference/backend/obnova-hesla-a-verze-serveru.md#kontrola-nove-verze-serveru).

Syntetický příklad: `false`.


<a id="cfg-be-update-check-repo"></a>

## `UPDATE_CHECK_REPO`

Identita `CFG-BE-UPDATE-CHECK-REPO`. Typ `str`; kódový default: `'glucobite/glucobite'` (stejně ve `.env.example`). Povinnost: má default. Citlivost: **netajná provozní volba**.

Repozitář, jehož poslední vydání se čte. Přijme se jen tvar `vlastnik/repo`; adresa API je pevná a vlastní host nastavit nejde. Jiný tvar vede ke stavu „nemá tvar vlastnik/repo — nekontroluje se“. Porovnání závisí i na `build_info.RELEASE_TAG`, který je v backendu 1.55.0 i v backendu 1.55.1 (nasazen 12. 11. 2026) prázdný; tag ve tvaru vlaku pak hlásí „nelze porovnat“. Prázdný byl i v backendu 1.56.10 (nasazen 7. 12. 2026). Nasazený backend 1.56.11 ze Sestavy 1.0.0 (8. 12. 2026) má `RELEASE_TAG = "sestava-1.0.0"` a porovná ho s tagem posledního vydání ve tvaru `sestava-X.Y.Z`.

Syntetický příklad: `vlastnik/repo`.


<a id="cfg-be-status-user-id"></a>

## `STATUS_USER_ID`

Identita `CFG-BE-STATUS-USER-ID`. Typ `Optional[int]`; kódový default: `None`. Nenastaveno nevybírá účet 1. Citlivost: **identifikátor nebo kontakt, neveřejný podle kontextu**.

Interní ID účtu pro servisní poslední jídlo. Změna mění, čí zdravotní obsah může držitel klíče získat. Při None se až po kontrole neprázdného STATUS_API_KEY vrátí 200 last_meal:null a reason=status_user_not_configured; vyhledání jídla neproběhne. To je jiný případ než nastavené ID bez události (last_meal:null bez tohoto reason). DB dependency/repo mohou existovat i při skipu. Prázdný nebo jen bílý text společný before validator převádí na None, jiné hodnoty předává Optional[int] validaci. Zde se neověřuje kladnost ani existence účtu. [Přesné API](../api/operace/provozni.md#api-d0d9e3bd39f24302).

Syntetický příklad: `<id-vlastniho-testovaciho-uctu>`.


<a id="cfg-be-model-shadow-user-id"></a>

## `MODEL_SHADOW_USER_ID`

Identita `CFG-BE-MODEL-SHADOW-USER-ID`. Typ `Optional[int]`; kódový default `None`. Jde o interní ID cílového účtu pro stínový Model A, jeho recent výpis a jednouživatelské dohledové metriky. ID může být soukromé; není heslem ani oprávněním. Syntetický příklad: `<id-vlastniho-testovaciho-uctu>`.

Prázdný nebo jen bílý text se stejně jako u STATUS_USER_ID převede na None; ostatní hodnoty předá validator dál. Nenastaveno nepoužije účet 1. Samotný resolver vrací int hodnoty bez kontroly kladnosti, existence nebo oprávnění. U obou interních service metod má explicitní user_id přednost, kdykoli není None; tyto metody jej samy nekonvertují. To není rozhraní pro volbu cizího účtu uživatelem aplikace.

Vedle MODEL_SHADOW_ENABLED je pro plánovaný sběr nutné UID odlišné od None. Při enabled + None tik jednou za aktuální procesovou epizodu zaloguje model_shadow.skipped s reason=shadow_user_not_configured a neotevře obě pracovní sessions. Nenastavení nesmaže historii ani nevolá reset rollbacku; ten patří vypnutému flagu. Vnější scheduler přesto mohl získávat zámek přes DB a zaznamenat úspěšný tik s 0.

settings je již vytvořený globální objekt z cachovaného get_settings. Změna env souboru jej sama neobnoví; getter čte atribut tohoto objektu, nikoli znovu getenv. Nastavení ID samo nepotvrzuje modelový artefakt, vstupy, proběhlý sběr či nasazení. STATUS_USER_ID je nezávislé pole pro servisní poslední jídlo. [Tok a precedence](../technika/model-a.md#cilovy-ucet) · [Přístup k recent API](../api/operace/model_shadow.md).


<a id="cfg-be-report-token-ttl-hours"></a>

## `REPORT_TOKEN_TTL_HOURS`

Identita `CFG-BE-REPORT-TOKEN-TTL-HOURS`. Typ `int`; kódový default: `48`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Platnost nově vydávaného odkazu na report v hodinách. Expirace existujícího odkazu je uložená u tokenu.

Syntetický příklad: `48`.


<a id="cfg-be-report-request-timeout-seconds"></a>

## `REPORT_REQUEST_TIMEOUT_SECONDS`

Identita `CFG-BE-REPORT-REQUEST-TIMEOUT-SECONDS`. Typ `int`; kódový default: `240`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Deklarované sekundové nastavení timeoutu reportu. Middleware ve skutečnosti načítá stejnojmenné ENV přímo, jako float s ořezem 1–300 s a fallbackem 240; nejde o čtení tohoto atributu Settings.

Syntetický příklad: `240`.


<a id="cfg-be-storage-backend"></a>

## `STORAGE_BACKEND`

Identita `CFG-BE-STORAGE-BACKEND`. Typ `str`; kódový default: `'local'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Deklarovaná volba local. V prověřených běhových referencích nebyl nalezen přepínač na jiné úložiště; zadání cloudového názvu samo nevytvoří cloudové ukládání.

Syntetický příklad: `local`.


<a id="cfg-be-upload-dir"></a>

## `UPLOAD_DIR`

Identita `CFG-BE-UPLOAD-DIR`. Typ `str`; kódový default: `'/app/data/uploads'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Kořen místních uploadů a souvisejících souborů služeb. Storage health zde skutečně zapisuje. Musí být dostupný uživateli procesu a zahrnutý v záloze.

Syntetický příklad: `/app/data/uploads`.


<a id="cfg-be-enable-photo-upload"></a>

## `ENABLE_PHOTO_UPLOAD`

Identita `CFG-BE-ENABLE-PHOTO-UPLOAD`. Typ `bool`; kódový default: `True`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Brána nahrávání a souvisejících cest fotografií jídel. Při vypnutí příslušné endpointy vracejí 503; nemění automaticky již uložené fotografie.

Syntetický příklad: `true`.


<a id="cfg-be-enable-registration"></a>

## `ENABLE_REGISTRATION`

Identita `CFG-BE-ENABLE-REGISTRATION`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Povoluje veřejnou registraci. Vyžaduje CONSENT_ENFORCED i EMAIL_VERIFICATION_ENABLED a vylučuje STUDY_MODE; jinak konfigurace selže.

Syntetický příklad: `false`.


<a id="cfg-be-email-verification-enabled"></a>

## `EMAIL_VERIFICATION_ENABLED`

Identita `CFG-BE-EMAIL-VERIFICATION-ENABLED`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Konfigurační předpoklad veřejné registrace. Samotné true nezajišťuje SMTP ani doručení ověřovací zprávy. Household e-mailová služba a verify-email endpoint tento flag samy nečtou; nevytváří blokování přihlášení. [Přesné SMTP a PUBLIC_BASE_URL podmínky](../technika/overeni-emailu-a-vymaz-pozvanek.md#kdy-se-zprava-skutecne-zkusi-poslat).

Syntetický příklad: `false`.


<a id="cfg-be-study-mode"></a>

## `STUDY_MODE`

Identita `CFG-BE-STUDY-MODE`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Režim registrace pozvaných účastníků; vylučuje veřejnou registraci. Zpřístupnění administrace pozvánek stále vyžaduje oprávnění.

Syntetický příklad: `false`.


<a id="cfg-be-enable-export"></a>

## `ENABLE_EXPORT`

Identita `CFG-BE-ENABLE-EXPORT`. Typ `bool`; kódový default: `True`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Brána běžného datového exportu v export routeru. False → 403 této cesty; nelze z něj odvodit vypnutí každého reportového a interního exportu.

Syntetický příklad: `true`.


<a id="cfg-be-consent-enforced"></a>

## `CONSENT_ENFORCED`

Identita `CFG-BE-CONSENT-ENFORCED`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Zapíná vynucování souhlasových bran. Je podmínkou veřejné registrace; konkrétní zdroje a zpracování mají vlastní účely a chování.

Syntetický příklad: `false`.


<a id="cfg-be-reconsent-lhuta-dnu"></a>

## `RECONSENT_LHUTA_DNU`

Identita `CFG-BE-RECONSENT-LHUTA-DNU`. Typ `int | None`; kódový default: `10`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Délka lhůty v dnech pro nové přijetí změněného znění. Povolen je i None v modelu. Neznamená expiraci všech historických souhlasů stejným datem.

Syntetický příklad: `10`.


<a id="cfg-be-reconsent-zastavit-po-lhute"></a>

## `RECONSENT_ZASTAVIT_PO_LHUTE`

Identita `CFG-BE-RECONSENT-ZASTAVIT-PO-LHUTE`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Rozhoduje, zda po lhůtě vynucovaného nového souhlasu zastavit příslušné zpracování. Bezpečná šablona má true, kódový default false: jsou to různé výchozí sestavy.

Syntetický příklad: `true`.


<a id="cfg-be-oura-client-id"></a>

## `OURA_CLIENT_ID`

Identita `CFG-BE-OURA-CLIENT-ID`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Identifikace vlastní Oura OAuth aplikace. Není tajným client secret, ale musí odpovídat callbacku a účelu registrace u poskytovatele.

Syntetický příklad: `<id-vlastni-oura-aplikace>`.


<a id="cfg-be-oura-client-secret"></a>

## `OURA_CLIENT_SECRET`

Identita `CFG-BE-OURA-CLIENT-SECRET`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Tajná část připojení Oura OAuth aplikace. Změna vyžaduje soulad s poskytovatelem; není totožná s uloženým tokenem pacienta.

Syntetický příklad: `<tajemstvi-vlastni-oura-aplikace>`.


<a id="cfg-be-oura-redirect-uri"></a>

## `OURA_REDIRECT_URI`

Identita `CFG-BE-OURA-REDIRECT-URI`. Typ `str`; kódový default: `'http://localhost:8321/api/v1/oura/callback'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Přesná callback adresa vlastní Oura aplikace. Kódový localhost:8321 se liší od běžného portu backendu 8765; pro instalaci je nutné explicitně nastavit dosažitelnou URL a registraci u Oura.

Syntetický příklad: `https://api.example.invalid/api/v1/oura/callback`.


<a id="cfg-be-credentials-encryption-key"></a>

## `CREDENTIALS_ENCRYPTION_KEY`

Identita `CFG-BE-CREDENTIALS-ENCRYPTION-KEY`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Fernet klíč chránící uložené přihlašovací údaje/tokeny externích připojení. Má přednost před starším GARMIN_ENCRYPTION_KEY. Uložení nového klíče samo nepřešifruje staré hodnoty.

Syntetický příklad: `<vlastni-platny-Fernet-klic>`.


<a id="cfg-be-garmin-encryption-key"></a>

## `GARMIN_ENCRYPTION_KEY`

Identita `CFG-BE-GARMIN-ENCRYPTION-KEY`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

Starší kompatibilní název klíče pro přihlašovací údaje. Použije se jen při prázdném CREDENTIALS_ENCRYPTION_KEY; nejde o druhé nezávislé šifrování Garminu.

Syntetický příklad: `<puvodni-platny-Fernet-klic-pokud-se-pouziva>`.


<a id="cfg-be-data-encryption-key"></a>

## `DATA_ENCRYPTION_KEY`

Identita `CFG-BE-DATA-ENCRYPTION-KEY`. Typ `str`; kódový default: `prázdný text`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **tajné**.

ENV jméno DATA_ENCRYPTION_KEY. Klíč datových šifrovaných polí; při prázdnu fallback na klíč připojení. Obnova vyžaduje skutečně použitý původní klíč, ne nový náhodný řetězec.

Syntetický příklad: `<samostatny-platny-Fernet-klic>`.


<a id="cfg-be-model-shadow-enabled"></a>

## `MODEL_SHADOW_ENABLED`

Identita `CFG-BE-MODEL-SHADOW-ENABLED`. Typ `bool`; kódový default: `False`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Brána modelu počítajícího nanečisto. Zapnutí samo nezajišťuje modelový artefakt, aktivní slot, použitelné vstupy ani předání výsledku do návrhu dávky.

Syntetický příklad: `false`.


<a id="cfg-be-task-outcome-recording-enabled"></a>

## `TASK_OUTCOME_RECORDING_ENABLED`

Identita `CFG-BE-TASK-OUTCOME-RECORDING-ENABLED`. Typ `bool`; kódový default: `True`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Zapíná procesové čítače hit/miss/unknown. Nezapíná klinické rozhodování, serverovou notifikaci ani doručení uživateli.

Syntetický příklad: `true`.


<a id="cfg-be-off-contact"></a>

## `OFF_CONTACT`

Identita `CFG-BE-OFF-CONTACT`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **identifikátor nebo kontakt, neveřejný podle kontextu**.

Kontaktní identifikace pro Open Food Facts; posílá se v deklaraci klienta poskytovateli. Použijte vlastní kontakt určený k tomuto účelu.

Syntetický příklad: `kontakt@example.invalid`.


<a id="cfg-be-off-user-agent"></a>

## `OFF_USER_AGENT`

Identita `CFG-BE-OFF-USER-AGENT`. Typ `str`; kódový default: `''`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **identifikátor nebo kontakt, neveřejný podle kontextu**.

User-Agent Open Food Facts s vlastní identitou a kontaktem. Změna upraví odchozí identifikaci, nikoli licenci či správnost databáze potravin.

Syntetický příklad: `GlucoBite-vlastni/1.0 (kontakt@example.invalid)`.


<a id="cfg-be-tz"></a>

## `TZ`

Identita `CFG-BE-TZ`. Typ `str`; kódový default: `'Europe/Prague'`. Povinnost: má default; pro konkrétní funkci může být nutné vlastní nastavení. Citlivost: **netajná provozní volba**.

Serverové výchozí časové pásmo. Profil pacienta a některé služby mají vlastní volbu pásma; změna TZ nepřevádí uložené UTC okamžiky na nové měření.

Syntetický příklad: `Europe/Prague`.


## Související hranice

[Souhlasové brány](../technika/souhlasy.md), [provozní stav](../provoz/zdravi-serveru.md), [pacientský dohled](../dohled/pacienti.md), [reporty](../technika/reporty.md) a [IOB](../medicina/iob.md) vysvětlují používající pravidla. Nastavení zdravotních parametrů konkrétního člověka není zaměnitelné se serverovým provozním prahem.

[Logování čte samostatnou skupinu procesních proměnných](../provoz/logy-a-sber-chyb.md), které nejsou poli hlavního Settings: přepínače sběru, interval, kapacitu, souhlasovou cache a souborovou rotaci.

<a id="cfg-be-support-contact-email"></a>
## `SUPPORT_CONTACT_EMAIL`

**Identita:** `CFG-BE-SUPPORT-CONTACT-EMAIL` · **Typ:** `str` · **Kódový default:** prázdný řetězec.

Kontaktní adresa vlastní instance pro přihlášené uživatele. Backend ořízne okolní mezery, ale neověřuje syntaxi. Prázdná hodnota vrátí `email: null`, `reason: "not_configured"` a vysvětlující zprávu. V kódu není osobní výchozí adresa. Změna se projeví až v nové instanci `Settings`.

<a id="cfg-be-privacy-review-confirmed-for"></a>

## `PRIVACY_REVIEW_CONFIRMED_FOR`

**Identita:** `CFG-BE-PRIVACY-REVIEW-CONFIRMED-FOR`. **Typ:** `int`; počet osob. **Kódový default:** 0, tedy bez potvrzení (dohled pak používá základní limit jeden pacient). **Povinnost:** pole má default; server, kde provozovatel potvrzení dal, nastaví vlastní údaj.

Počet skutečných pacientů uvedený v konfigurovaném potvrzení pro dohled. Celé číslo nemá v modelu dolní mez. Helper hodnoty nejvýše nula chápe jako bez potvrzení a vrací základní limit jeden; kladné číslo určuje rozsah.

Syntetický příklad: `0`. Změna se uplatní až v nové instanci Settings; soubor prostředí sám běžící objekt nepřepíše. [Spotřebitel a ověření](../technika/kontakt-a-provozni-nastaveni.md).

<a id="cfg-be-privacy-review-confirmed-on"></a>
## `PRIVACY_REVIEW_CONFIRMED_ON`

**Identita:** `CFG-BE-PRIVACY-REVIEW-CONFIRMED-ON`. **Typ:** `str`. **Kódový default:** prázdný řetězec. **Povinnost:** pole má default; pro vlastní instanci je třeba odpovídající vlastní údaj.

Text data konfigurovaného potvrzení, nikoli čas měření počtu pacientů. Je to str, nikoli kalendářově validované datum. Při kladném FOR se ořízne a prázdný text vrátí jako None; při nekladném FOR se nevydává.

Syntetický příklad: `2001-02-03`. Změna se uplatní až v nové instanci Settings; soubor prostředí sám běžící objekt nepřepíše. [Spotřebitel a ověření](../technika/kontakt-a-provozni-nastaveni.md).

<a id="cfg-be-privacy-review-confirmed-ref"></a>
## `PRIVACY_REVIEW_CONFIRMED_REF`

**Identita:** `CFG-BE-PRIVACY-REVIEW-CONFIRMED-REF`. **Typ:** `str`. **Kódový default:** prázdný řetězec. **Povinnost:** pole má default; pro vlastní instanci je třeba odpovídající vlastní údaj.

Text evidence potvrzení pro zobrazení v dohledu. Neověřuje existenci či obsah rozhodnutí. Helper text ořízne, prázdný vrátí jako None; FOR nejvýše nula potlačí i referenci.

Syntetický příklad: `SYNTHETIC-DECISION-REFERENCE`. Změna se uplatní až v nové instanci Settings; soubor prostředí sám běžící objekt nepřepíše. [Spotřebitel a ověření](../technika/kontakt-a-provozni-nastaveni.md).

<a id="cfg-be-public-base-url"></a>
## `PUBLIC_BASE_URL`

**Typ:** `str` · **Kódový default:** prázdný řetězec.

Neprázdná hodnota dává resetu hesla webový odkaz a reportovému helperu explicitní veřejný základ. Reset ji čte přímo z prostředí do modulové konstanty, report přes `settings.public_base_url`; oba spotřebitelé proto vyžadují znovunačtení procesu/nastavení a nejsou jedním živě sdíleným atributem. Hodnota se používá po oříznutí a odstranění koncových lomítek, ale bez validace a bez automatického vynucení HTTPS. Při prázdnu reset zachová jen `glucobite://` a ruční kód. Report může použít základ requestu; bez requestu vrátí prázdný základ a výsledný odkaz může být relativní.

## Rozsah ověření

Aktuální konfigurační snímek níže rozlišuje deklarovaná pole od skutečných hodnot prostředí. Dřívější vykonané Pydantic kontroly jsou uchované v pracovní evidenci s původním datem, otiskem a rozsahem. Nejsou novým během dnešní konfigurace. [Současné načítání a účinnost](../technika/konfigurace-backendu-priorita.md).

<a id="cfg-be-garmin-cifernik-data"></a>
## `GARMIN_CIFERNIK_DATA`

Identita `CFG-BE-GARMIN-CIFERNIK-DATA`. Typ bool; kódový default **true**. Nepovinná netajná provozní volba, čtená při konstrukci Settings. Účinnost nové konfigurace vyžaduje novou instanci procesu; automatické živé přepnutí se zde neprovádí.

Povoluje doplňkový výpočet delta/series ve společném current pro hodinky. Při false zůstanou doplňky null a druhý tříhodinový CGM dotaz se neprovede. Hlavní glykémii, IOB a existující statistiky tímto vypínačem nelze vypnout. Výslovné provozní vypnutí: `GARMIN_CIFERNIK_DATA=false`. Při použití Docker `env_file` vyžaduje nové načtení proměnné znovuvytvoření kontejneru; samotný restart existujícího kontejneru tuto změnu souboru nepřevezme.

Změna výchozí hodnoty navazuje na projektový záznam instalace widgetu 1.29.0 a ciferníku 0.1.0 u majitele. Datovaný projektový doklad již potvrzuje nasazení backendu 1.44.0 dne 23. října kolem 20:00. Tato kapitola přesto neprokazuje skutečnou hodnotu proměnné konkrétního procesu; soukromé prostředí dokumentace nečetla. [Výpočet, časová okna, limit 200 a podmínky](../technika/garmin-cifernik-server.md) uvádějí podrobný kontrakt; změna nevyžaduje nový databázový sloupec v tomto zdrojovém diffu.


<a id="cfg-be-donation-enabled"></a>

## `DONATION_ENABLED`

Identita `CFG-BE-DONATION-ENABLED`. Typ `bool`; kódový default: `False`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Povoluje darovací větev serveru; default je vypnutý. Dostupnost navíc vyžaduje platné příjemce a šifrovací knihovnu. Od RUN9 (backend 1.55.0) platí fail-closed: i se zapnutým přepínačem a nastavenou schránkou bez platného veřejného klíče příjemce neodejde žádný datový balíček a automat nic nepošle (409 `no_recipients` / `recipients_invalid` / `encryption_unavailable`, [podrobnosti](../technika/darovani-schrankou.md#fail-closed-bez-klice)). Nevypíná všechny stavové či odvolací cesty a není samostatným udělením souhlasu. Samostatné odesílání navíc čte konfiguraci schránky; tento přepínač její dostupnost ani doručení nepotvrzuje.

Syntetický příklad: `false`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno. Skutečnou hodnotu v produkci dokládají jen projektové texty: changelog backendu 1.55.0 („darování zapnuto“) a u 1.55.1 poznámka „darování dál `ok`“.

Vzor `.env.example` má od commitu `59f6a6623` (13. 11. 2026) aktivní řádek `DONATION_ENABLED=true` (dřív zakomentovaný `false`). Komentář vzoru uvádí výchozí stav z 13. 11. 2026: darování je zapnuté a data jdou do výzkumné schránky projektu GlucoBite; kdo darování nabízet nechce, nastaví `false`. Do commitu `e629a258b` (18. 11. 2026) komentář navíc uváděl, že je vzor nastavený stejně jako server autora. Vzor má od téhož commitu aktivní a vyplněné také `DONATION_DROPBOX_URL` (adresa přijímací schránky projektu GlucoBite) a `DONATION_CONTROLLER_EMAIL` (kontakt správce); `DONATION_CONTROLLER_NAME` v tomto commitu zůstal zakomentovaný a prázdný; aktivní a vyplněný (správce darovaných dat) je ve vzoru až od commitu `0373c3a8d` (13. 11. 2026). Hodnoty se zde neuvádějí. Kódové defaulty se nemění. Server, jehož `.env` vznikl z tohoto vzoru (například příkazem [`install`](../reference/provoz/deploy-glucobite.md#symbol-4b3127371d2243a1)), má proto darování zapnuté, dokud ho správce nevypne. Dostupnost dál vyžaduje platné příjemce a šifrovací knihovnu. Stejná dvě pole `DONATION_CONTROLLER_NAME` a `DONATION_CONTROLLER_EMAIL` používají i Zásady ochrany údajů vašeho serveru; s hodnotami ze vzoru v nich proto stojí správce darovaných dat, ne provozovatel serveru ([známý problém V15](../zmeny/zname-problemy.md#zásady-serveru-mohou-ukázat-správce-darovaných-dat-místo-provozovatele-serveru)).


<a id="cfg-be-donation-recipients"></a>

## `DONATION_RECIPIENTS`

Identita `CFG-BE-DONATION-RECIPIENTS`. Typ `str`; kódový default: `""`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Neprázdný text přepíše soubor příjemců. Formát je popisek=veřejný_age_klíč, dvojice se oddělují středníkem. Jeden neplatný příjemce odmítne celou sadu. Patří sem veřejné klíče; změna určuje, kdo přečte nový balíček.

Syntetický příklad: `<popisek>=<verejny-klic-age>`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-recipients-file"></a>

## `DONATION_RECIPIENTS_FILE`

Identita `CFG-BE-DONATION-RECIPIENTS-FILE`. Typ `str`; kódový default: `""`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Cesta ke katalogu veřejných příjemců. Prázdno použije backend/contracts/donation/recipients.json; ten od fáze 2 (`376cadb03`, backend 1.55.0) obsahuje jednoho aktivního příjemce s označením `hlavni` (veřejný klíč age). Kontroluje se verze formátu, aktivní položky, otisky a seznam odvolaných otisků. Neprázdné DONATION_RECIPIENTS má přednost.

Syntetický příklad: `/etc/glucobite/donation-recipients.json`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-outbox-dir"></a>

## `DONATION_OUTBOX_DIR`

Identita `CFG-BE-DONATION-OUTBOX-DIR`. Typ `str`; kódový default: `""`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Kořen odchozích souborů; explicitní cesta se převede na absolutní. Prázdno odvodí donation_outbox jako sourozence upload_dir. Samotný Settings nekontroluje, že explicitní cesta neleží ve veřejně obsluhovaných uploads. Změna nepřestěhuje staré soubory.

Syntetický příklad: `/srv/glucobite/donation_outbox`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-max-packages-per-user"></a>

## `DONATION_MAX_PACKAGES_PER_USER`

Identita `CFG-BE-DONATION-MAX-PACKAGES-PER-USER`. Typ `int`; kódový default: `12`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Cíl rotace hotových datových balíčků vlastníka. Běžná rotace vybírá jen balíčky s downloaded_at, takže nejde o tvrdý strop všech řádků a souborů. Vynucená rotace při globálním nedostatku může odstranit i dosud nestažený hotový balíček.

Syntetický příklad: `12`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-max-package-bytes"></a>

## `DONATION_MAX_PACKAGE_BYTES`

Identita `CFG-BE-DONATION-MAX-PACKAGE-BYTES`. Typ `int`; kódový default: `25_000_000`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Horní velikost zašifrovaných datových bajtů při sestavení. Překročení snižuje limit čtených řádků a opakuje sestavení v omezeném počtu pokusů. Nejde o limit celé paměti, celkové doby či příjmového HTTP souboru. Jednotka jsou bajty.

Syntetický příklad: `25000000`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-max-uncompressed-bytes"></a>

## `DONATION_MAX_UNCOMPRESSED_BYTES`

Identita `CFG-BE-DONATION-MAX-UNCOMPRESSED-BYTES`. Typ `int`; kódový default: `200_000_000`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Horní součet rozbalených obsahů generovaných souborů před zašifrováním. Překročení vede ke stejnému omezenému půlení čtení. Není totožný s velikostí finální age obálky ani limitem paměti všech mezikroků.

Syntetický příklad: `200000000`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-outbox-max-total-bytes"></a>

## `DONATION_OUTBOX_MAX_TOTAL_BYTES`

Identita `CFG-BE-DONATION-OUTBOX-MAX-TOTAL-BYTES`. Typ `int`; kódový default: `2_000_000_000`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Globální diskový strop se porovnává se současným součtem souborů plus novým datovým balíčkem. Překročení vynutí rotaci aktuálního uživatele a opakovanou kontrolu. Nový soubor preview se do přírůstku samostatně nepřičítá; souběh více procesů tento výpočet nezamyká.

Syntetický příklad: `2000000000`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-build-timeout-s"></a>

## `DONATION_BUILD_TIMEOUT_S`

Identita `CFG-BE-DONATION-BUILD-TIMEOUT-S`. Typ `int`; kódový default: `300`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Čas wait_for uvnitř již získaného semaforu, v sekundách. Čekání na semafor je mimo něj. Zrušení čekání nezastaví již běžící práci to_thread; nejde o celkový deadline od přijetí požadavku nebo zastavení diskových následků všech vláken.

Syntetický příklad: `300`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


<a id="cfg-be-donation-min-free-disk-bytes"></a>

## `DONATION_MIN_FREE_DISK_BYTES`

Identita `CFG-BE-DONATION-MIN-FREE-DISK-BYTES`. Typ `int`; kódový default: `2_000_000_000`. Pole není povinné. Settings nemá další vlastní rozsahový validátor pro toto pole.

Po odečtení velikosti právě zapisovaného souboru musí dle disk_usage zůstat alespoň tato rezerva v bajtech. Kontrola probíhá pro každý zápis bez rezervace proti souběžným zápisům. Nezjistitelná kapacita zápis odmítne.

Syntetický příklad: `2000000000`. Účinnost nastavení vyžaduje novou instanci Settings; skutečné soukromé prostředí nebylo čteno.


## Současný konfigurační snímek

Settings má 80 deklarovaných nastavovacích polí; z 13 darovacích položek patří tři schránce. Property, validátory a model_config nejsou další ENV položky. Číselné meze a URL validace ve spotřebitelích se odlišují od samotných typů Settings. latest_app_version je výraz z build_info; hodnotu a důkazy sestavení, nasazení a instalace sleduje jediná [matice vydání](../zmeny/vydani.md). Tento přezkum je source-only: Settings se neinstancoval a skutečné prostředí se nečetlo.

<a id="cfg-be-donation-dropbox-url"></a>

## `DONATION_DROPBOX_URL`

Identita `CFG-BE-DONATION-DROPBOX-URL`; Python pole `donation_dropbox_url`. Typ `str`; kódový default `''`. Nepovinná provozní volba.

Základní adresa přijímací schránky. Prázdný default znamená nenastavenou schránku. Settings přijímá str bez URL validatoru; K.adresa_schranky ořízne text, zakáže neprázdného uživatele/heslo, query a fragment, vyžaduje https nebo http pro přesné localhost/127.0.0.1/::1 a odstraní koncové /. Není healthcheckem, ověřením autentizace ani důkazem doručení.

Syntetický příklad: `https://drop.example.invalid`. Účinnost změny vyžaduje novou instanci konfigurace. [Postup a chyby](../technika/konfigurace-backendu-priorita.md#schranka).

Vzor `.env.example` má od commitu `59f6a6623` (13. 11. 2026) tuto proměnnou aktivní a vyplněnou adresou přijímací schránky projektu GlucoBite (dřív zakomentovanou a prázdnou); adresa se zde neuvádí. Kódový default zůstává prázdný. Vzor je jediný veřejný soubor, ve kterém adresa smí být ([veřejný export](../reference/provoz/verejny-export-run9.md)).

<a id="cfg-be-donation-dropbox-timeout-s"></a>

## `DONATION_DROPBOX_TIMEOUT_S`

Identita `CFG-BE-DONATION-DROPBOX-TIMEOUT-S`; Python pole `donation_dropbox_timeout_s`. Typ `int`; kódový default `30`. Nepovinná provozní volba.

Sekundový timeout předaný HTTPX klientu senderu po převodu float. Výchozí 30; Settings nemá dolní/horní mez. Není celkovým deadlinem vytváření a odesílání balíčku ani potvrzením převzetí; sender nepovoluje redirecty.

Syntetický příklad: `30`. Účinnost změny vyžaduje novou instanci konfigurace. [Postup a chyby](../technika/konfigurace-backendu-priorita.md#schranka).

<a id="cfg-be-donation-dropbox-max-bytes"></a>

## `DONATION_DROPBOX_MAX_BYTES`

Identita `CFG-BE-DONATION-DROPBOX-MAX-BYTES`; Python pole `donation_dropbox_max_bytes`. Typ `int`; kódový default `26214400`. Nepovinná provozní volba.

Horní počet bajtů datového souboru před odesláním do schránky. Výchozí 26 214 400 je 25 MiB, liší se od builder limitu 25 000 000. Sender kontroluje len již načtených bytes > limit, rovnost neodmítá. Překročení zapisuje package_too_large a vrací 413; nejde o streamující ochranu paměti. Settings nemá rozsahový validator.

Syntetický příklad: `26214400`. Účinnost změny vyžaduje novou instanci konfigurace. [Postup a chyby](../technika/konfigurace-backendu-priorita.md#schranka).

