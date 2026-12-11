# Výmaz účtu a dříve darovaná data

[Vlastní data](vlastni-data.md) · [API účtu](../api/vlastni-data.md) · [Uživatelský postup](../uzivatel/ucet-a-data.md) · [Úklid koše](../provoz/vymaz-a-kos.md) · [Individuální reference](../reference/backend/vlastni-data.md) · [Platnost vydání](../zmeny/vydani.md)

Tato kapitola vysvětluje serverovou část ukončení účtu a její vztah k darování dat. Osobní export, deaktivace, výmaz účtu, odvolání darování a potlačení tréninkového použití mají různé účinky. Nový čtenář je potřebuje rozlišit, aby například nepovažoval úspěšné odstranění účtu za potvrzení, že zmizela každá dříve předaná výzkumná kopie.

Popsané doplnění přinesl backend **1.47.0** a současný zdroj **1.52.0** ho dál obsahuje. Datovaný projektový záznam uvádí nasazení verze 1.47.0 se schématem **0106** dne 25. října 2026 v **15:44**; neprokazuje samostatně zapnutí darování nebo úspěšné vzdálené odvolání. [Matice vydání](../zmeny/vydani.md) rozlišuje nasazení od těchto dalších podmínek. Dokumentátor neprovedl výmaz, dotaz na účet, aplikaci ani její testy.

## Co jednotlivé operace dělají

| Operace | Účinek | Samostatná hranice |
|---|---|---|
| Osobní export | Vytvoří vlastní ZIP nebo JSON s výslovně určenými daty. | Nemění souhlasy a neposílá výzkumný darovací balíček. |
| Deaktivace | Nastaví neaktivní účet a odvolá refresh relace, data ponechá. | Neprovede výmaz ani odvolání darování. |
| Výmaz účtu | Maže registrované SQL řádky a účet, uklízí osobní uploads a místní darovací outbox. | Nevolá HTTP DELETE přijímací schránky ani automaticky neodesílá odvolací balíček. |
| Odvolání darování | Má vlastní souhlasovou a přenosovou cestu. | Je samostatnou operací před výmazem; přenos nebo import může mít vlastní výsledek. |
| Potlačení tréninku | Zapíše potlačení pod serverovým pseudonymem a řeší de-id artefakty. | Serverový HMAC pseudonym se liší od náhodné F9 identity dárce. |

Mobil nabízí posouzení darování před vlastním DELETE. Tato nabídka není povinnou serverovou dependency: výmaz může následovat i bez dokončeného odvolání. Server tedy nemůže z pouhého přijetí DELETE odvodit, že člověk již odvolání úspěšně předal příjemci.

<a id="calc-data-subject-donation-state"></a>
## Tři nové údaje v odpovědi

Helper `_stav_darovani_pred_vymazem` načte místní identity dárce ještě před jejich odstraněním. Aktivní znamená přesně `state == "active"`. Pokud aktivní identity existují, spočítá jen jejich balíčky s `kind == "data"` a `status == "sent"`, které zároveň patří témuž účtu.

| Pole | Význam | Co z něj nelze odvodit |
|---|---|---|
| `had_donation` | `false`: není žádný řádek identity; `true`: alespoň jeden existuje; `null`: stav se nepodařilo zjistit. | Není to kontrola všech dříve stažených nebo importovaných dat. |
| `donation_revoked` | Při existujících identitách `true`, pokud žádná není aktivní; jinak `false`. Bez identity nebo při chybě `null`. | `true` nepotvrzuje dokončený HTTP DELETE, přijetí odvolací zprávy ani odstranění z odvozených kopií. |
| `donation_sent_not_revoked` | Počet místních datových balíčků ve stavu sent u aktivních identit. Bez aktivních identit 0; při neověření `null`. | Není to počet skutečných objektů schránky, počet importů, všech historických odeslání nebo souborů na disku. |

Hodnota `null` znamená neznámý stav. Nesmí se prezentovat jako `false` nebo potvrzená nula. Identita bez aktivního stavu může mít historické balíčky; helper je v čítači aktivních identit nezahrnuje. Naopak místní `sent` není nové živé ověření vzdáleného objektu.

Dotazy běží v `begin_nested()` jako SAVEPOINT. Zachycená běžná výjimka vede k logu `account.donation_state_unknown` a třem `null`, aby informační kontrola běžně neblokovala výmaz. Tuto snahu nelze změnit v absolutní záruku „nikdy nevyhodí“: samotný logger má své chybové chování a vytvoření SAVEPOINT může flushnout čekající změny vnější session. Není to čistý bezúčinkový výpočet ani univerzální oprava již porušené transakce.

## Pořadí serverového výmazu

1. Router ověří přihlášení a vstupní model. `confirm=false` odmítne ještě před heslovým ověřením. Současné heslo musí projít samostatnou reautentizací.
2. Služba zachytí účet a darovací indikátory. Potom spočítá delete-enabled tabulky; jde o předběžné počty.
3. Připraví audit `account.deleted`. Identifikátory emailu a jména mají SHA-256, ale audit může zachovat numerické ID a další kontext. Není automaticky anonymní.
4. Vytvoří serverový tréninkový pseudonym, zapíše potlačení a zavolá odstranění de-id artefaktů. Některé artefaktové soubory mohou zmizet již nyní, před SQL commitem.
5. Osobní uploads se pokusí přejmenovat do koše. Při OS chybě odloží jejich mazání z původního místa až po commit.
6. V pořadí registru odstraní 61 delete-enabled skupin a nakonec řádek User. Úspěšný commit potvrzuje tuto SQL část.
7. Při `BaseException` v SQL mazání nebo commitu nejprve zkusí vrátit přesunuté uploads a potom rollback. Návrat nepřepíše již existující původní složku a může selhat.
8. Po commitu uklidí uploads a samostatně místní darovací outbox. Pro nedokončené uploads zkusí nový přesun nebo značku `.odlozeno`; jejich počty jsou odlišné od darovacího úklidu.
9. Zapíše vnější deník odvolání a následné logy. Návratový bool zápisu deníku metoda nevyužije k odvolání již provedeného SQL výmazu. Vrátí výsledný slovník.

Jedna SQL transakce není společnou transakcí všech souborů. Rollback neobnoví již odstraněné de-id artefaktové soubory. Postcommit chyba nebo ztracená odpověď také sama neznamená, že účet zůstal zachován. Tyto meze jsou důležité pro interpretaci výsledku a samostatné [provozní dočištění](../provoz/vymaz-a-kos.md).

## Co skutečně dostane klient

`AccountDeleteResponse` výslovně předává původní `status`, `user_id`, `total_rows`, `files_deleted`, `deleted`, `files_cleanup_pending` a tři nové darovací indikátory. Celkem má devět polí. `deleted` je mapa předběžně spočtených registrovaných řádků; `total_rows` je jejich součet, bez User a všech nevyjádřených kaskád.

Následující interní údaje zůstávají mimo veřejnou odpověď: `files_cleanup_scheduled`, `training_suppressed`, `artifacts_purged`, `donation_files_deleted` a `donation_files_pending`. Nová trojice tedy neopravuje dosavadní neúplné předání souborového výsledku (FIND-D3-792). Nulové `files_cleanup_pending` se vztahuje k osobním uploads; nezaručuje nulový darovací zbytek.

Současný mobilní `AccountDeleteResult` navíc převádí pouze `total_rows` a `files_deleted`. Ostatní serverové hodnoty tím nezmizí z API, ale tato mobilní výsledková cesta je neinterpretuje. Předchozí nabídka odvolání používá samostatné zjištění stavu a balíčků, nikoli zpětnou rekonstrukci z odpovědi DELETE.

## Export a následné uklízení

Osobní export a výzkumné darování mají odlišné formáty. Osobní export zahrnuje 56 tabulkových skupin a výslovnou sekci účtu; neobsahuje tajnou darovací identitu ani archivní soubory outboxu. ZIP přiloží dosažitelné osobní přílohy. JSON obsahuje jen jejich metadata. `files_complete` je přesně prázdnost seznamu neověřitelných položek a samo nepotvrzuje dešifrování nebo atomický snímek všech dat.

Dočasný exportní soubor vzniká před auditem. Chyby sestavení mají svůj cleanup, ale následné `_log_export` a commit jsou mimo tento try. Při jejich selhání může hotový soubor zůstat, aniž by router vůbec vytvořil FileResponse. Samotná připojená BackgroundTask je pozdější pokus o unlink; nepotvrzuje klientské uložení a není trvalou frontou úklidu. Starlette 0.47.2 po běžném dokončení FileResponse spouští background úkol, ale časné návraty 400/416 při vadném nebo nevyhovujícím Range a výjimky při přípravě či přenosu mohou tento bod minout. Volání není chráněno všeobecným finally; background cleanup tedy není zárukou úklidu při každém ukončení. Viz [oficiální FileResponse 0.47.2](https://github.com/encode/starlette/blob/0.47.2/starlette/responses.py#L339-L377) a [BackgroundTask](https://github.com/encode/starlette/blob/0.47.2/starlette/background.py#L17-L29). Dočasné exporty nepatří do koše smazaných účtů a `uklid_kose` je obecně neprohledává.

## Platnost a ověření

Aktuální dva celé zdroje mají 49 individuálních definic; 44 z 48 předchozích těl je po výslovné normalizaci konců řádků doslovně shodných. Mění se kontejner služby, její `hard_delete`, odpovědní model a DELETE handler; nový je stavový helper. Neměnná těla byla znovu posouzena i v nových návaznostech. Úplné osmiosé popisy, skutečné signatury a rozsahy jsou v [referenci](../reference/backend/vlastni-data.md).

Starší vykonané důkazy jsou historické a mají vlastní zdrojové otisky i syntetické náhrady. Nových 40 ručně odvozených scénářů je **NEPROVEDENO**; neprokazují funkční výmaz produkčního účtu, doručení odvolání, správnou instalaci ani úplné odstranění záloh. Časová osa zdrojů a vydání se vede odděleně od aplikačních výsledků.

<a id="uctova-data-neprovedene-priklady"></a>
## Neprovedené příklady k účtovým datům

Všech následujících 40 případů je **NEPROVEDENO (NOT_EXECUTED)**. Očekávání jsou ručně odvozena ze zdroje; nejde o výsledky testu, serverové odpovědi nebo skutečný výmaz. Vstupy jsou pouze smyšlené. Čísla odpovídají zachovaným pracovním příkladům.

| Č. | Situace a smyšlený vstup | Očekávání odvozené ze zdroje | Stav |
|---|---|---|---|
| 1 | **Bez identity** — Prázdný výsledek SELECT identit. | had_donation=False, donation_revoked=None, donation_sent_not_revoked=0. | NEPROVEDENO |
| 2 | **Pouze odvolaná identita** — Jeden řádek identity ve stavu revoked. | True/True/0; bez dotazu COUNT aktivních balíčků. Není to potvrzení vzdáleného DELETE. | NEPROVEDENO |
| 3 | **Aktivní dárce bez sent** — Aktivní identita, žádný datový balíček ve stavu sent. | True/False/0; nula neprokazuje nepřítomnost historických importů. | NEPROVEDENO |
| 4 | **Smíšené identity** — Jedna aktivní, jedna odvolaná; po jednom data/sent balíčku každé. | True/False/1; do COUNT patří jen aktivní identita. | NEPROVEDENO |
| 5 | **Odvolací zpráva sent** — Aktivní identita a pouze sent balíček jiného kind než data. | Čítač 0, protože filtr vyžaduje kind=data. | NEPROVEDENO |
| 6 | **Místní downloaded** — Aktivní identita a data balíček ve stavu downloaded, nikoli sent. | Čítač 0; sent je přesná podmínka, ne obecné datum stažení. | NEPROVEDENO |
| 7 | **Stav nelze číst** — Běžná SQL nebo SAVEPOINT výjimka a fungující logger. | Tři None a account.donation_state_unknown; nevydávat je za False/0. | NEPROVEDENO |
| 8 | **Pending změny session** — Před begin_nested jsou neflushnuté změny. | SAVEPOINT může začít flushnutím; samotný helper není čistý bezúčinkový predikát. | NEPROVEDENO |
| 9 | **Chyba loggeru** — Výjimka dotazu a současně selhání logger.error. | Vnořená ochrana loggeru neexistuje; komentář nikdy nevyhodí není absolutní kontrakt. | NEPROVEDENO |
| 10 | **Souběžné odvolání** — Aktivní stav v prvním SELECT, později jiný proces odvolá identitu. | Odpověď je dřívější místní snímek, nikoli atomický síťový souhlasový stav. | NEPROVEDENO |
| 11 | **Potvrzení false** — Strukturálně platné heslo, confirm=False. | Handler vrátí 400 před require_password_reauth a hard_delete. | NEPROVEDENO |
| 12 | **Prázdné heslo** — confirm=True, password prázdný řetězec. | Model min_length=1 odmítne 422 před handlerem. | NEPROVEDENO |
| 13 | **Heslo z mezer** — confirm=True, password obsahuje mezery. | Strukturální délka projde; platnost musí rozhodnout verify_password_async. | NEPROVEDENO |
| 14 | **Nesprávné heslo** — Neprázdné heslo, ověřovač vrátí neshodu, audit funguje. | Audit account.delete_denied s reauth_failed a commit, potom 401; žádný hard_delete. | NEPROVEDENO |
| 15 | **Limiter** — Šestý pokus ze stejného IP v 60 s ve stejném procesu při zapnutém limiteru. | Společný limiter může odmítnout 429; není to globální limit přes všechny workery. | NEPROVEDENO |
| 16 | **Počty proti kaskádám** — Counts dvou skupin 3 a 2; další změny User/FK mimo tyto counts. | total_rows=5; není celkovým počtem fyzických změn všech souvisejících řádků. | NEPROVEDENO |
| 17 | **Uploads pending** — Služba vrátí files_cleanup_pending=2. | Router předá 2, mobilní výsledkový model jej však nečte. | NEPROVEDENO |
| 18 | **Darovací pending** — Uploads pending 0, donation_files_pending 1. | Veřejné pending zůstane 0 a darovací 1 se nepředá; dosavadní FIND-D3-792 trvá. | NEPROVEDENO |
| 19 | **Neověřená trojice** — Služba vrátí všechny tři darovací hodnoty None. | Router je zachová jako JSON null; nenahrazuje je False/0. | NEPROVEDENO |
| 20 | **Výmaz bez odvolání** — Aktivní identita a sent data, mobilní odvolání neproběhlo. | Serverový výmaz není podmíněný dokončením odvolání a sám nevolá HTTP DELETE schránky. | NEPROVEDENO |
| 21 | **Chyba SQL delete po rename** — Uploads jsou v koši, SQL DELETE vyhodí BaseException. | Pokus o návrat uploads před db.rollback; původní výjimka se šíří. | NEPROVEDENO |
| 22 | **Konflikt návratu** — V původní cestě mezitím existuje složka. | _vrat_z_kose ji nepřepíše; koš může zůstat u živého účtu. | NEPROVEDENO |
| 23 | **Artefakt před commitem** — purge odstraní de-id soubor, pozdější SQL výmaz selže. | SQL rollback fyzický artefakt neobnoví; koš uploads má jinou hranici. | NEPROVEDENO |
| 24 | **Outbox po commitu** — SQL commit uspěl a odvození/úklid outboxu běžně selže. | Helper vrátí 0,1 a log; databázový výmaz nelze tímto pending vrátit. | NEPROVEDENO |
| 25 | **Deník vrátí false** — Po commitu zapis_udalost vrátí False. | hard_delete návratový bool netestuje; neznamená rollback účtu. | NEPROVEDENO |
| 26 | **Chybějící soubor při remove** — Soubor zmizí před os.remove. | FileNotFoundError se nepřičítá k doloženě nově odstraněným souborům. | NEPROVEDENO |
| 27 | **Neověřitelný strom** — Stat kořene hlásí jinou OS chybu než nepřítomnost. | Vrátí 0,1; pending je nejméně jedna neověřená položka. | NEPROVEDENO |
| 28 | **Čerstvý koš** — Rozpoznaná položka má stáří 23 h 59 min. | Ponechá ji; výchozí min_stari je 24 h. | NEPROVEDENO |
| 29 | **Hranice 24 h** — Rozpoznaná položka má přesně 24 h a účet v DB není. | Podmínka stáří ji již dovolí zpracovat. | NEPROVEDENO |
| 30 | **Živý účet** — Rozpoznaná stará položka patří ID přítomnému v DB. | Ponechá ji a hlásí; automaticky ji nemaže ani nevrací. | NEPROVEDENO |
| 31 | **DB úklidu nedostupná** — SELECT živých ID selže před smyčkou mazání. | Výjimka propadne před mazáním kandidátů. | NEPROVEDENO |
| 32 | **Neznámý název** — Koš obsahuje jméno mimo obě podporované šablony. | Ponechá jej a zvýší ponechano_nerozpoznane. | NEPROVEDENO |
| 33 | **SHA prázdného řetězce** — value je prázdný text, nikoli None. | Běžný hex SHA-256 prázdných UTF-8 bajtů, nikoli None. | NEPROVEDENO |
| 34 | **Neznámý scope** — OwnedTable.scope má jiný text než via_meals/via_supplies. | Použije se přímý model.user_id == uid; neexistuje explicitní ValueError pro neznámý scope. | NEPROVEDENO |
| 35 | **Redakce uvnitř JSON** — Sloupec payload obsahuje citlivě pojmenovaný klíč, ale název sloupce není vzor. | Predikát podle názvu sloupce vnořený klíč sám neprohledá. | NEPROVEDENO |
| 36 | **JSON bez obsahu příloh** — Metadata jsou čitelná, obsah otevřít nelze. | JSON kontroluje metadata, takže samotné files_complete=True nepotvrzuje otevření obsahu. | NEPROVEDENO |
| 37 | **Čtecí chyba ZIP přílohy** — open/read jednoho souboru vyhodí PermissionError. | Příloha se nezapíše, chyba jde do files_unverifiable; dostupný export může pokračovat. | NEPROVEDENO |
| 38 | **Audit po sestavení selže** — Temp export je dokončen, _log_export/commit vyhodí chybu. | Výjimka už není v build cleanup try a FileResponse ještě nevznikla; temp může zůstat. | NEPROVEDENO |
| 39 | **Deaktivace není výmaz** — Účet se deaktivuje úspěšně. | Data a integrační přístupy zůstanou; odvolají se refresh relace, nejde o odvolání darování. | NEPROVEDENO |
| 40 | **Verze osobního exportu** — Manifest vytvořen aktuálním zdrojem s APP_VERSION 1.0.0. | Hodnota 1.0.0 není verze nasazeného backendu ani poslední APK. | NEPROVEDENO |
