# Oura: načítací helpery, tokeny a OAuth state

[Reference 26 doplněných definic](../reference/backend/oura-provider-auth.md) · [Doplňující kontext již přijatého orchestrátoru](../reference/backend/oura-sber.md).

Tato stránka doplňuje existující dokumentaci plánovače a hlavního `sync_oura_data`. Rozebírá 13 interních funkcí `oura_sync_service.py`, všech 10 funkcí `oura_auth_service.py` a 3 funkce `oauth_state_service.py`. Současný Oura router má 21 vlastních definic; podepsaný záložní state a jeho DB jednorázovost jsou popsány níže. Původní významy nezměněných funkcí zůstávají zachované. Aktualizace z 29. října je statický přezkum zdroje: žádný SQL, token, cloudový, runtime ani pacientský průchod neproběhl.

## Co skutečně spouští sběr

Backend registruje router pod `/api/v1/oura` a při startu přidá `schedule_wearables_sync`. Aktuální plánovač čeká 30 minut mezi dokončením tiků; každý dvanáctý tik včetně prvního je plný. Není to pevně zaručená kalendářní prodleva 30 minut nebo 6 hodin, protože do intervalu přistupuje délka práce, čekání a případné přeskočení scheduler zámku.

| Caller | Okno a řízení |
|---|---|
| Rychlý tik | `days_back=2`, automatický cooldown 20 minut; jen aktivní účty s aktivním tokenem a bez `needs_reconnect`. |
| Plný tik | `days_back=7`, stejný automatický cooldown; aktivní účty, včetně diagnostiky dlouho prošlých připojení. |
| POST `/oura/sync` | `days_back=3`, `force=True`. |
| POST `/oura/sync-if-stale` | Bez tokenového řádku not_connected; od dokončeného syncu mladšího 20 minut fresh; jinak `days_back=2`, force. Má vlastní catch a rollback. |
| POST `/oura/sync/full` | Výchozí 90 dní; caller používá `min(days,365)` a force. Dolní mez nevaliduje. |

Hlavní orchestrátor má default automatického cooldownu 3600 s, zatímco scheduler výslovně předává 1200 s. `_last_sync_ts` je paměť procesu podle userId; aktualizuje se po commitnutém completed i partial. Výjimka a chyba tokenu jej neaktualizují. Nejde o databázový cursor, mutex nebo čas posledního měření. Restart paměť ztratí a force cooldown obchází. Schedulerový advisory lock není společný zámek s HTTP requesty nebo s obnovou tokenu.

Zóna okna pochází z profilu přes `resolve_user_timezone`, s fallbackem na konfigurované pásmo a Europe/Prague. Denní požadavky dostanou ISO datum od dneška minus days_back do dneška. HR dostane z místních dnů vytvořené UTC hranice: první 00:00:00 a poslední 23:59:59, bez mikrosekundového konce. Zdrojový kód sám negarantuje, zda poskytovatel obě předané hrany interpretuje včetně; nepřekládat days_back na jistý počet vrácených nocí.

<a id="calc-oura-token-validity"></a>
## Autorizační hranice

**Technická karta `CALC-OURA-TOKEN-VALIDITY`.** Následující oddíl určuje vstupy, konkrétní podmínky, účinky, chyby a meze výsledku. Jde o implementační pravidlo s přezkumem zdroje; nový SQL, poskytovatelský ani klinický případ se této kartě nepřičítá.

`get_authorize_url` požaduje `daily heartrate spo2 personal`, response_type=code a state. Používá adresu `https://cloud.ouraring.com/oauth/authorize`. Současná oficiální dokumentace stále uvádí tuto adresu, scopes včetně `spo2` a jednorázové refresh tokeny. Tato informace nepotvrzuje úspěšné přidělení oprávnění konkrétnímu účtu. [Oficiální autentizace Oury](https://cloud.ouraring.com/docs/authentication).

`je_nakonfigurovana` vrátí true jen tehdy, když jsou současně pravdivé `OURA_CLIENT_ID` i `OURA_CLIENT_SECRET`. Neověřuje redirect URI, registraci klienta u Oury, šifrovací klíč ani síť. `/login` a `/login-url` tuto podmínku vynucují dependency a bez ní vracejí 503 s `reason_code=oura_not_configured`. Callback bez konfigurace state nespotřebuje a vrátí HTML 503. Ruční `/sync` a `/sync/full` stejnou kontrolu volají v těle; `sync-if-stale` při existujícím tokenu vrátí datovou chybu `status=error, reason=oura_not_configured`, aby pozadí nepřeklápělo stav na HTTP 503. Status a odpojení zůstávají dostupné.

`exchange_code` odešle formulářový POST s client id, secret, kódem a stejným redirect URI; žádná skutečná konfigurační hodnota nebyla při dokumentování otevřena. Při HTTP chybě vyhodí výjimku. Expiraci vypočítá z `expires_in`, při chybějícím poli použije 86400 s. Ukládá šifrovaný access a případný refresh, aktualizuje scopes a po opakovaném propojení vrací `is_active=True`. Pokud nový refresh chybí, existující řádek si ponechá starý; nový řádek šifruje prázdný text. DB uložení následuje až po externí výměně a nemá atomickou společnou transakci s poskytovatelem.

`_fernet` vyžaduje `settings.cred_encryption_key`; chybějící klíč nemá plaintext fallback. `_encrypt` a `_decrypt` pracují v paměti. `_decrypt` pouze InvalidToken převádí na ValueError a generický log bez obsahu tokenu. Chyby konfigurace, typu nebo dekódování mohou mít jinou podobu. Toto je popis kódu, nikoli kontrola platného klíče nebo zpřístupnění tokenových údajů.

`get_valid_token` nejprve vyhledá uživatelův řádek. Bez řádku nebo při `is_active=False` vrací None. Při expiraci více než 5 minut v budoucnu vrátí dešifrovaný access. Jinak zkusí refresh přes 15s HTTP klienta; jen 200 uloží nové šifrované hodnoty a commitne. Neúspěšná odpověď nebo výjimka uvnitř refresh try vede kNone. První DB dotaz, přímé porovnání expirace a dešifrování ještě platného access jsou mimo tento try a mohou propagovat. Případnou DB chybu obnovy helper sám nerollbackuje.

Předání `None` není v orchestrátoru vždy „nikdy nepřipojeno“. Existuje-li tokenový řádek, vrátí `token_invalid`, i když konkrétní příčinou bylo `is_active=False`. Fast tik takové tokeny předem vyřazuje, plný tik může tento širší chybový důvod zaznamenat. Nedostupnost připojení a odvolaný sběr se tedy na nízké návratové hranici mohou slít.

Přístupový token se pro datové GET přenáší jako Bearer. Data helpery neprovádějí automatický druhý refresh při 401 a nemají Retry-After nebo backoff pro 429. Oficiální chybová dokumentace rozlišuje neplatný token, chybějící scope a omezení četnosti; samotný kód 401 proto nedokazuje právě chybějící SpO2 scope. [Chyby Oura API](https://cloud.ouraring.com/docs/error-handling).

### Co znamená needs_reconnect

Funkce testuje pouze `expires_at < now-6h`. Chybějící token či expirace vracíFalse, rovnost hranice také False. Naivní expiraci označí UTC. Nečte `is_active`, nezkouší token u poskytovatele a nezjišťuje, zda konkrétní refresh už byl spotřebován. Časová hranice je vlastní diagnostická heuristika GlucoBite; komentář „prokazatelně mrtvý“ není důkazem této příčiny.

Příznak používá status Oury, `statistics._oura_token_dead` a filtr rychlého tiku. Plný tik se o obnovu dál pokouší. Jednorázovost refresh tokenu vysvětluje riziko ztráty nové hodnoty po úspěšné externí obnově, ale samotná délka expirace toto selhání neprokazuje. Přítomný tokenový řádek nadále znamená `connected=True`; z něj nelze odvodit úspěšný sběr nebo čerstvé měření.

`disconnect` maže pouze místní tokenový řádek a commitne. Nevolá vzdálené OAuth revoke, nemaže již nasbírané zdravotní řádky, OAuth state ani paměť posledního syncu. Jeho opakování bez tokenu je prázdné. Zastavení dalšího sběru a vymazání historických dat jsou proto odlišné operace.

<a id="calc-oura-oauth-state"></a>
<a id="state-identita-callbacku-a-jednorazove-pouziti"></a>

## State: identita callbacku a jednorázové použití

**Technická karta `CALC-OURA-OAUTH-STATE`.** Následující oddíl určuje vstupy, konkrétní podmínky, účinky, chyby a meze výsledku. Jde o implementační pravidlo s přezkumem zdroje; nový SQL, poskytovatelský ani klinický případ se této kartě nepřičítá.

Callback přijde bez běžného uživatelského JWT; identitu odvodí z dříve vydaného state. `create_state` generuje `secrets.token_urlsafe(32)`, do `oauth_states` ukládá jen SHA-256 hex, provider, userId a expiraci. Default platnosti je 10 minut. Při vydání smaže všechny řádky s expirací přísně před now, napříč providery. TTL není periodický plán fyzického odstranění; nevyužitý prošlý řádek může čekat na další úklid.

`consume_state` prázdný nebo kratší než 32 znaků odmítne bez SQL. Pro ostatní sestaví `DELETE ... WHERE state_hash AND provider RETURNING user_id,expires_at` a commitne. Teprve potom zkontroluje expiraci: `<=now` je neplatné. Nalezený prošlý state je tedy spotřebovaný. Cizí provider nebo neexistující hash žádný odpovídající řádek nesmaže. Jednorázovost je vyjádřena jedním příkazem; skutečný souběh a chování konkrétního DB enginu se zde nevykonávaly.

DB chyba se v těchto helperch nepotlačuje. Router při libovolné chybě vytvoření zkusí rollback a vydá podepsaný fallback ve tvaru `s1.<user_id>.<exp>.<nonce>.<hmac>`. HMAC-SHA256 používá účelově odvozený klíč z `JWT_SECRET_KEY`; zpráva je přesně `s1:user_id:exp:nonce`. Prefix je pevný, userId a exp mají po 1–12 ASCII číslicích, nonce 1–64 znaků base64url a podpis přesně 64 malých hex znaků. Celý tvar ověřuje fullmatch; ne-ASCII číslice, nonce či podpis jsou odmítnuty před `compare_digest`.

`_create_state_signed` nastaví exp na celočíselný UTC timestamp za deset minut a nonce z `token_urlsafe(16)`. Ověření přijímá exp rovný aktuální celé sekundě, odmítá `exp < now` a také čas více než 11 minut v budoucnosti; jedna minuta nad TTL je tolerance hodin. Paměť procesu neuchovává vydané state, ale jen podpisy již spotřebovaných fallbacků do jejich expirace. Platný podpis se do této mapy vloží ještě před pokusem o DB záznam jednorázovosti.

Po paměťovém spotřebování zapisuje `_zapis_spotrebu_podpisu_db` do stejné tabulky `oauth_states` řádek s providerem `oura_signed_used`, userId, expirací a unikátním `state_hash`. Hashuje se řetězec `gb-oura-signed-used:v1:` plus samotný podpis; celý state ani podpis nejsou v DB v plaintextu. Unique index nad `state_hash` chrání proti souběžnému opakování mezi workery. `IntegrityError` — tedy i kolize unikátního hashe nebo porušení FK po smazání uživatele — vede po bezpečném rollbacku k odmítnutí. Jiná chyba DB je výslovně fail-open: po rollbacku se callback přijme jen s procesovou pamětí jako ochranou, takže po restartu nebo na jiném workeru nelze v této poruchové větvi tvrdit globální jednorázovost.

Primární náhodný state v DB a podepsaný fallback jsou odlišné jmenné prostory. Primární větev používá provider `oura` a `DELETE ... RETURNING`; fallbackový záznam spotřeby používá `oura_signed_used` a není platným primárním state. Tabulka má globálně unikátní 64znakový hash, provider délky 32, FK `user_id → users.id ON DELETE CASCADE` a index expirace. Při chybě výměny autorizačního kódu se již spotřebovaný state neobnovuje.

## State v přístupových logách

Aplikační `redact_url_path` nyní považuje query klíč `state` stejně jako `code` za tajný a u známého pěticového tvaru uvicorn access záznamu nahradí obě hodnoty `[REDACTED]`. `_redact_query` však dělí surový query řetězec podle `&` a název klíče pouze ořízne a převede na malá písmena; URL decoding názvu neprovádí. Ochrana známých klíčů proto není obecným tvrzením pro jejich procentně kódované nebo jinak transformované názvy. Filtr se po nastavení logování idempotentně instaluje na uvicorn, hypercorn a gunicorn access loggery i jejich existující handlery.

Nejde o univerzální redakci všech logů. Fallbackový `_SUSPECT_RE` pro neznámý tvar logrecordu uvádí token, code, secret, password, sig/signature a key, ale `state` v něm není. Neznámý záznam obsahující jen `state=...` tedy nemusí být zahozen. Nginx má zvláštní redigované formáty pouze pro `/report/` a `/reset-password`; obecná `/api/` location nemá zvláštní Oura formát a její výchozí access log se zde za bezpečný pro state neprohlašuje. Tato dokumentace rovněž neověřovala externí proxy, CDN nebo sběrače logů.

<a id="calc-oura-provider-accumulation"></a>
## Přesný rozdíl stránkování

**Technická karta `CALC-OURA-PROVIDER-ACCUMULATION`.** Následující oddíl určuje vstupy, konkrétní podmínky, účinky, chyby a meze výsledku. Jde o implementační pravidlo s přezkumem zdroje; nový SQL, poskytovatelský ani klinický případ se této kartě nepřičítá.

| Situace | Denní `_fetch_all_pages` | HR `_sync_heartrate` |
|---|---|---|
| Obvyklý konec | Nepravdivý next_token; vrátí dosud přijaté dict položky. | Nepravdivý next_token; končí po průběžném zpracování stránek. |
| HTTP jiné než 200 | Vrátí přijaté položky a `http_N`. | Vrátí dosavadní count a `http_N`. |
| Neplatný dict/list obal | `invalid_collection` a přijaté starší položky. | Samostatná strukturální kontrola není; může vzniknout výjimka. |
| Opakovaný nebo neřetězcový pravdivý cursor | Vrátí `pagination_token_loop`. | Bez takové kontroly; pokračuje až k jinému konci či stropu. |
| Strop 50 stránek s dalším cursorem | `pagination_limit`, takže orchestrátor může hlásit partial. | Pouze warning a návrat error=None; orchestrátor kvůli tomuto stropu partial nevytvoří. |
| Transportní/JSON výjimka na pozdější stránce | Helper výjimku nechá uniknout, takže nasbíraný seznam callerovi nevrátí. Caller pak chytí chybu kategorie před zpracováním těchto dat. | Starší stránky již zpracoval; catch vrací count dosavadních add a chybu. |

Denní helper z `data` ponechá pouze dict položky a nereaguje samostatnou chybou na vynechané jiné položky. Žádný cursor se po doběhnutí neukládá pro budoucí pokračování. Další sync znovu čte datumové okno. Číselná zarážka nebo dokončený request samy neprokazují úplný backfill.

<a id="calc-oura-sleep-and-legacy"></a>
## Uložení jednotlivých kategorií

**Technická karta `CALC-OURA-SLEEP-AND-LEGACY`.** Následující oddíl určuje vstupy, konkrétní podmínky, účinky, chyby a meze výsledku. Jde o implementační pravidlo s přezkumem zdroje; nový SQL, poskytovatelský ani klinický případ se této kartě nepřičítá.

### Detail spánku

`_sync_sleep` používá jednu ORM instanci pro `(userId,date)` v mapě sdílené s dalšími kroky. Tím odlišuje dosud neflushnutý nový řádek od skutečné absence v DB při `autoflush=False`. Přenáší délky a fáze, bedtime start/end, tep, HRV, teplotní odchylky a raw JSON. Skóre spánku z `sleep.readiness.score` do `score` nezapisuje.

Výběrová podmínka je přesně `type == long_sleep OR duration >= dosavadní duration`. Nevytváří trvalou informaci, že již vybral hlavní spánek. Po menším long_sleep může pozdější delší session znovu přepsat detail; u shodné délky rovněž vyhraje pozdější položka. Tato pořadová logika je skutečnost kódu, nikoli záruka správné klasifikace každé noci.

None hodnoty při aktualizaci existujícího řádku nepřepisují starší pole. Chybějící day položku vynechá, neplatné datum nebo například `readiness=None` může ukončit celou kategorii catch větví. Count spánku se nastaví až na konci jako délka mapy. Při dřívější výjimce může být vrácený count 0, přestože již změnil některé ORM objekty.

### Skóre spánku a historická připravenost

`_sync_daily_sleep` čte top-level score samostatného endpointu, převádí int a kontroluje 0..100. Skóre zapisuje jen do existujícího řádku dne. Bez řádku ani s platným skóre nový sleep řádek nezaloží. Počet těchto přiřazení se do veřejného `results.sleep` nepřidává.

Historická ochrana rozpoznává shodu starého score s raw readiness score, pokud zatím není vyplněna záloha. Pro synchronizaci se navíc vztahuje jen před pevný cutover `2026-09-27T18:37:00Z`; novější created_at zámek vylučuje. Tato historická konstanta je doložena kódem, ne novou kontrolou skutečného nasazení.

Zámek se zjistí před přepsáním raw JSON a původní číslo se uloží do dosud prázdného `score_legacy_readiness`. Sdílený legacy set zabrání přepsání score v nynějším běhu. V příštím běhu nenull záloha rozpoznání odemkne a pravé sleep score se může aktualizovat. Při přímém použití předvyplněné mapy musí caller předat odpovídající legacy set; mapová větev zámek samostatně znovu nekontroluje. Jednorázový historický opravný skript je odlišný caller helperu a nebyl zde spuštěn.

### Připravenost

`_sync_readiness` má vlastní mapu dne, takže stejný den z více stránek nepřidá opakovaně jako nový pending objekt. Existující řádek mění pouze nonNone poli, nový dostane iNone. Score zde nemá kontrolu 0..100, na rozdíl od daily sleep score. Count je počet zpracovaných položek, může tedy několikrát zahrnovat stejný den. Invalidní datum či contributors=None může kategorii ukončit s dosavadním count.

### Tep

HR datum/čas parsuje bez povinné normalizace na UTC a bpm přes int. None nebo 0 přeskočí; záporné nenulové bpm bez jiného guardu přijme. Před add kontroluje DB podle `(userId,timestamp)` a existující bod nepřepisuje. Model má UNIQUE stejné dvojice.

HR nemá vlastní mapu již přidaných bodů nebo explicitní flush. Při `autoflush=False` proto nemusí další SELECT rozpoznat tentýž timestamp přidaný v nynějším běhu. UNIQUE je poslední DB hranice a může selhat až při závěrečném commitu. Toto je podmíněný statický scénář, nikoli spuštěná SQL reprodukce nebo doklad skutečného duplicitního incidentu.

### SpO2

`_sync_spo2` zapisuje průměr na stejnodenní sleep řádek; přednostně použije sdílenou mapu, potom DB. Den bez řádku pouze započte do skipped a varuje. Bere `spo2_percentage.average`, případně skalár, a převádí float bez kontroly 0..100 či konečnosti.

Pokud první fetch vrátí `http_401` bez dat, helper záměrně vrátí `(0,None)` a varuje o scope. Ve veřejném summary proto může být `completed` a `spo2=0` i při odmítnutém SpO2 requestu. Při pozdější 401 s již přijatými daty není tato zvláštní větev splněna: data zpracuje a chybu předá do partial. Význam dokončení není univerzální důkaz dostupnosti každé kategorie.

## Jednotky, null a priorita zdrojů

| Uložená hodnota | Přenos a mez doložení |
|---|---|
| `*_sleep_seconds`, `awake_seconds` | Sekundy podle cílových názvů a přímého mapování zdrojových duration polí; sync nepřevádí na minuty/hodiny. |
| HR `bpm`, average/lowest heart rate | Číselný tep za minutu; integer/float převod podle pole, bez fyziologického rozsahu. |
| `score` | Jednotkové skóre poskytovatele; daily sleep přijímá 0..100, readiness tentýž rozsah nevynucuje. |
| `spo2_average` | Procentní hodnota zdrojového pole, bez přepočtu z 0..1 a bez rozsahové kontroly. |
| `average_hrv`, teplotní odchylky a contributors | Sync neprovádí převod ani nepřidává jednotkovou metadata. Primární V2 field schéma se v tomto běhu nepodařilo textově přečíst; jednotky HRV/teploty se zde nevydávají za nově externě ověřené. |
| Časy a date | Date jde z API day; ISO datetime parser může vrátit naivní čas. Měřicí kotva zvlášť naivní hodnotu označí UTC a vyloučí budoucí. |

`_safe_int` chytá jen ValueError/TypeError; int(float) ořízne, bool převede 1/0 a nekonečno může vyhodit nezachycený OverflowError. `_safe_float` chytá stejné chyby, ale NaN/inf nefiltruje. Neznámá hodnota je None, nikoli obecně 0. U existujících řádků vybrané kategorie None pole ponechávají, takže chybějící nový údaj nemusí vymazat dřívější hodnotu.

Ingest ukládá data do Oura modelů. Neslučuje je se stejnou metrikou Garmin/Health Connect a neprovádí priority mezi zdroji. Přečtený downstream registr má ve výchozím pořadí například pro délku spánku Oura→Garmin→Health Connect; sleep score, HRV a readiness mají v tomto registru jen Oura položku. Explicitní pořadí nebo platná uživatelská preference může zdroje přeuspořádat; ostatní zůstávají jako záloha. Denní resolver vybere první dostupnou hodnotu a nesčítá je. Přednost ve čtení není důkazem, že je konkrétní synchronizovaný údaj vždy dostupný, nový nebo klinicky spolehlivý.

## Commit, chyby a čerstvost

Datové helpery obvykle mutují ORM objekty a vracejí `(count,error)`. Samy necommitují. Orchestrátor se po sekvenčních kategoriích pokusí o společný commit. Některé chyby lze vyjádřit jako partial a uložit ostatní data; DB chyba, která zneplatní session, však nemusí být tímto catch zotavená. Chybějící rollback u subhelperu se nesmí popsat jako záruka úspěšného commitu všech dosavadních kategorií.

Counts nejsou jednotné počty nových řádků: sleep je počet mapových dnů, readiness počet položek, HR počet add, SpO2 počet přiřazení. `latest_oura_measurement_at` po commitu hledá maximum HR timestamp a konce spánku, omezené `<=now`. Počet přepsaných dnů ani nový updated_at tokenu nejsou časem nového měření. Při chybě této best-effort kotvy zůstane nullable údaj; nestává se nulovým stářím.

Všechna zde vysvětlená pravidla mají pouze zdrojový důkaz. Neprováděly se autentizační výměny, čtení skutečných tokenů, DB dotazy, rollback, síťové zátěžové případy, souběhy, cloudový backfill ani odborná validace interpretace metrik. Otevření veřejných oficiálních dokumentačních stránek je samostatné ověření textového kontraktu; není testem uživatelské integrace.


