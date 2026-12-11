# Serverové senzorové relace a očekávaná životnost

Vlastník oblasti: backend a evidence senzorů. Stav: přezkoumaný aktuální pracovní kód 24. 10. 2026, bez nového dokladu nasazení. [Uživatelská cesta](../uzivatel/senzory.md) · [API](../api/operace/sensor_sessions.md) · [Individuální reference a výchozí mapa](../reference/backend/senzorove-relace-zivotnost.md). Nové runtime, SQL, poskytovatelské nebo klinické případy: žádné.

## Co je uložená relace

Server zálohuje klientský záznam nasazení, očekávaného počtu dní, případného ukončení a metadat. Z nich počítá očekávaný konec pro response. Nezjišťuje fyzickou expiraci ani správnost měření hardware. Uživatelské `sensor_sessions` jsou oddělené od cloudových `libre_connections.sensor_*` a od glucose ingest guardu.

Identita je `(user_id,client_session_id)`. ID má na HTTP str délky 1–64, nikoli UUID validátor. Model dovoluje více běžících session i stejné rodiny; router při založení jiné řádky sám neukončuje. [Modelová reference](../reference/backend/modely.md#symbol-db35ed847b0245a9) zachycuje vlastní deklaraci. Čtení migrace 0064 je zdrojový kontext; nedokládá provedenou změnu databáze.

## Skutečné HTTP a mobilní cesty

`main.py:202` registruje router pod `/api/v1`; prefix routeru je `/sensors`. Všechny čtyři endpointy mají autentizovaného current_user a DB session. Jen PUT má deklarovanou souhlasovou gate CARE_ANALYTICS, která se vynucuje pouze podle runtime config flagu; jeho skutečná hodnota nebyla čtena.

| Endpoint | Výsledek a hranice |
|---|---|
| GET `/api/v1/sensors/sessions?limit=20` | Nesmazané session uživatele, started DESC/id DESC, limit 1–100. Zahrnuje ukončené i přeteklé, bez cursoru. |
| GET `/api/v1/sensors/sessions/detected` | Pouze návrh z uložené aktivace Libre a heuristické already_tracked. Žádný provider request nebo insert. |
| PUT `/api/v1/sensors/sessions` | Nejvýše 50 validovaných položek, prázdný list vrací []. Upsert podle client ID, nepřítomné řádky nemaže. |
| DELETE `/api/v1/sensors/sessions/{id}` | Soft delete vlastního řádku; chybějící/cizí/již smazané ID vrací stejně 204. |

Mobilní `SensorSessionsApiClient` tyto cesty opravdu volá. `SensorSessionService.push` zálohuje přes PUT, `pullIfEmpty` přes GET obnovuje jen prázdný lokál a `fetchDetected` čte návrh. `SyncService` volá pullIfEmpty a potom push. Čtené mobilní tělo má vlastní sériovou frontu pro PUT a DELETE a po PUT může zopakovat tombstone smazání změněné za letu. To je ochrana konkrétního calleru, nikoli serverový zámek, verzování nebo obecná dominance tombstone.

## Request a normalizace

Jedna položka vyžaduje client ID, started_at a int expected_duration_days včetně mezí 1–30. Type je nullable volný text<=50, source text<=20 s default manual, serial nullable text<=100, ended nullable datetime a supply_deducted bool s default False. Typ se trim/lower a prázdný se změní na null; neznámý model je povolen. Source po trim/lower ponechá jen manual/auto_llu, jiný text normalizuje na manual.

Vlastní validátory jsou after validátory; základní délka/typ může selhat dříve. Žádný validátor tu neověřuje client ID jako UUID, started v minulosti, ended>=started, skutečné potvrzení auto_llu nebo odečet zásob. Supply flag se pouze kopíruje; server v této route sklad nemění. Chybná položka odmítne request před route, nejde o per-item částečné přijetí.

Router helper nullable `_as_utc` zachová None, naivní hodiny označí UTC bez posunu a aware čas převede do UTC. Výpočetní helper má stejné UTC pravidlo, ale None nebere. Mobilní toWire posílá started/ended jako UTC ISO; fromWire parsuje a převádí do lokálního času. To je statický přenosový kontrakt, žádné měření pásma konkrétního telefonu se neprovedlo.

<a id="calc-sensor-duration-defaults"></a>
## Aplikační defaulty a celé dny

**Technická karta `CALC-SENSOR-DURATION-DEFAULTS`.** Jde o aplikační odpočet, normalizaci nebo heuristiku. Její technický výklad nepotvrzuje specifikaci výrobce, skutečnou aktivitu senzoru či doručení upozornění.

| Typ | Výchozí dny v aktuální mapě |
|---|---:|
| libre2plus, libre3plus | 15 |
| libre3, libre2 | 14 |
| syai_tag, syai | 14 |
| dexcom_one_plus, dexcom_g6, dexcom_g7, dexcom | 10 |
| Neznámý/None | 14 |

Jde o aplikační editovatelné předvolby, nikoli nově ověřené specifikace výrobce nebo důkaz skutečné životnosti senzoru. `default_duration_days` používá přesný normalizovaný klíč; `family_of` naopak předpony libre/dexcom/syai. Oba přesné klíče Syai (`syai_tag` pro model a `syai` pro volbu zdroje) mají vlastní předvolbu 14 dní. Neznámý typ s předponou může patřit do rodiny, ale stále dostat jen obecný fallback délku 14. Tyto softwarové předvolby nepotvrzují skutečnou aktivaci nebo výrobcovu dobu použití.

`clamp_duration_days` dělá `int(round(float(days)))` a omezí výsledek na 1–30. None/TypeError/ValueError znamená fallback 14. Python zaokrouhluje půlky na nejbližší sudé číslo podle [primární dokumentace round](https://docs.python.org/3.14/library/functions.html#round). Nejde o prosté useknutí nebo vždy zaokrouhlení nahoru. Infinity/některé přetečené konverze mohou vyvolat nezachycený OverflowError; tvrzení docstringu „nikdy nevyhodí“ je širší než catch. HTTP PUT má ale před helperem int 1–30 validaci, takže tuto interní mez nelze vydávat za nově reprodukovanou HTTP chybu.

<a id="calc-sensor-expected-lifetime"></a>
## Časový výpočet

**Technická karta `CALC-SENSOR-EXPECTED-LIFETIME`.** Jde o aplikační odpočet, normalizaci nebo heuristiku. Její technický výklad nepotvrzuje specifikaci výrobce, skutečnou aktivitu senzoru či doručení upozornění.

Evaluate nejprve převede started a explicitní now do UTC; bez now čte aktuální UTC hodiny. Délku clampne. Konec je `started + timedelta(days=duration)`, tedy N×86400 sekund, nikoli N kalendářních půlnocí. DST změní lokální zobrazení konce, ne délku UTC intervalu. Žádná další 12hodinová Dexcom grace se nepřičítá; konstanta je jen vysvětlení v modulu.

Pro `r=(ends_at-now).total_seconds()` platí:

| Podmínka | Stav a počty |
|---|---|
| r<=0 | state overdue, remaining_days/hours 0, overdue_days=ceil(-r/86400). Přesně v konci je overdue s 0 dny navíc. |
| 0<r<=2×86400 | state ending, days=floor(r/86400),hours=floor(r/3600),overdue 0. |
| r>2×86400 | state ok se stejným floor počítáním. |

Remaining_hours je celkový počet zbývajících hodin, ne modulo 24 a ne remaining_days×24. Dataclass navíc nese záporné remaining_seconds pro overdue, ale response ho nevydává. Budoucí started se nezakazuje a může dát zbytek větší než nastavená délka; výpočet nemá budoucí timestamp guard. `SensorLifetime.is_overdue` pouze čte state a sám po čase nic nepřepočítává.

`_to_response` pro neukončenou session vrací snapshot evaluate. Pro libovolné nenulové ended_at naopak vrátí state ended, remaining_days/hours/overdue_days 0; evaluate s now=ended_at použije jen k získání očekávaného ends_at. Ends_at se nepřepíše na ruční ended_at. Ani budoucí nebo předčasně nelogické ended_at zde není odmítnuto. Opakovaný GET může změnit odpočet bez DB zápisu; pro více řádků není společné zachycené now.

## Upsert, souběh a tombstones

PUT pro neprázdnou dávku čte všechny vlastní řádky včetně smazaných do mapy client ID. Chybějící vytvoří, nalezený přepíše; vždy nastaví is_deleted=False a společné updated_at=now. Potom provede commit, refresh každého touched řádku a vrátí konverze. Řádek neuvedený v body zůstane beze změny; empty list neprovádí SELECT/commit.

Opakovaný PUT je idempotentní v identitě, nikoli byte-for-byte stejným updated_at. Žádný client updated_at, revision, řádkový lock nebo konfliktové merge pravidlo se neporovnává. Stará klientská kopie může přepsat novější a PUT může oživit tombstone. Dvě souběžné nové identity mohou narazit na unique constraint; route nemá vlastní catch nebo upsert SQL ON CONFLICT.

Duplicitní client ID uvnitř jediného body není zakázáno. Díky mapě se obě položky dotknou téhož objektu, poslední input určí konečný stav a v response mohou být dvě reference s totožným finálním obsahem. Count počítá touched položky, created jen nově vytvořené identity. Commit předchází refresh a response výpočtu, proto pozdější chyba odpovědi neznamená, že zápis neproběhl. Čtená implementace nemá per-item savepoint/rejects.

DELETE řádek neodstraňuje a nemění supply nebo ended; nastaví tombstone a updated_at. Opakované smazání už smazaného ID není nový commit. Změna účtu nemění tenant predikát založený na current_user; případné souběhy více zařízení ale nejsou tímto predikátem časově verzované.

<a id="calc-sensor-detected-match"></a>
## Detekce aktivace Libre

**Technická karta `CALC-SENSOR-DETECTED-MATCH`.** Jde o aplikační odpočet, normalizaci nebo heuristiku. Její technický výklad nepotvrzuje specifikaci výrobce, skutečnou aktivitu senzoru či doručení upozornění.

Detected čte propojení jen podle user_id. Nekontroluje is_active, přítomnost senzoru nebo stáří last_sync, nevolá Abbott a nevytváří session. Bez propojení/aktivace vrátí available False s diagnostickým reason; jinak může nabídnout i starý uložený údaj. `LibreLinkUpPoller` tuto aktivaci/serial plní v jiném toku, který se zde nespouštěl.

Pro already_tracked zkouší všechny nesmazané session, včetně ended. Shodný neprázdný serial stačí bez ohledu na rodinu. Jinak známou jinou rodinu, včetně Syai, přeskočí a pro Libre nebo neznámou rodinu porovná |started-activation|<=12h. Časová větev se zkouší i když obě sériová čísla existují a jsou odlišná; komentář „když sérium chybí“ je užší než tělo. Neznámá rodina může tedy matchnout jako historický fallback. Match není důkaz, že jde o stejný fyzický senzor.

Úspěšný návrh předvyplní `default_duration_days("libre2plus")`, tedy 15, bez odvození konkrétního modelu. Schéma má vlastní default 14, ale úspěšná route ho přepíše. `sensor.w` se nepoužívá jako počet dní. `already_tracked=True` neznamená založenou novou session ani automatické odečtení zásob.

<a id="calc-sensor-notification-instants"></a>
## Připomínky a hranice dokazování

**Technická karta `CALC-SENSOR-NOTIFICATION-INSTANTS`.** Jde o aplikační odpočet, normalizaci nebo heuristiku. Její technický výklad nepotvrzuje specifikaci výrobce, skutečnou aktivitu senzoru či doručení upozornění.

`notification_times` spočte termíny 2 a 1 den před očekávaným koncem a seřadí je lambda podle času. Předstih>=celá délka vynechá, takže délka 1 má prázdný seznam a délka 2 jen jednodenní upozornění. Vrací i termíny v minulosti a nečte now.

V aktivním vlastním backendu nebyl nalezen caller/import tohoto helperu mimo definici. Žádná ze čtyř rout nevydává jeho seznam a helper nic neplánuje nebo neodesílá. Mobilní servis a ReminderService mají vlastní tok; z existence serverového helperu ani stejné konstanty se nevyvozuje doručení, background periodicita nebo parita všech větví mobilu. Čtení mobilu zde dokládá skutečné HTTP volající a konkrétní převody, nikoli nový mobilní semantic scope.

[Přesná reference](../reference/backend/senzorove-relace-zivotnost.md) propojuje výpočet, vlastní validační funkce, upsert a čtení. Termíny připomínek této serverové pomocné funkce nejsou dokladem naplánování nebo doručení mobilního upozornění.
