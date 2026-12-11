# Cache reportu: kdy se obsah použije znovu

[Technická příručka](README.md) · [Celý životní cyklus reportu](reporty.md) · [Reference 18 definic](../reference/backend/report-cache.md) · [Čtení reportu](../uzivatel/report-a-sdileni.md)

ID: MOD-REPORT-CACHE. Vlastník: backend reportů. Platnost: [snímek a vydání V1](../zmeny/vydani.md). Hotový report se dočasně ukládá, aby stejné výpočty nemusely probíhat při každém otevření. **Klíč uloženého obsahu není oprávněním k jeho přečtení.** Ověření tokenu probíhá zvlášť. Datová cache, hotové HTML, token a snapshot metrik jsou různé objekty.

Revize uvedená u doloženého nasazení backendu 1.43.0 z 19. října obsahuje byteově stejné soubory report_html.py a export_report.py jako snímek porovnaný 20. října. Schéma cache je gb024-v25 a REPORT_VERSION 2.0. Je to shoda se zdrojovou revizí v evidenci nasazení, nikoli nové přihlášení na server nebo kontrola právě běžícího procesu.

## Co musí souhlasit pro stejný klíč

Klíč obsahuje účet, počet dní, druh html/data, místní den reportového okna, jazyk, verzi šablony 2.0, schéma cache a agregovanou revizi dat. Pokud jsou vynechané zdroje, doplní jejich seřazené názvy. Z toho vznikne SHA256 a prefixu<user_id>-. Seřazení odstraní závislost na pořadí, ale samo neodstraní duplicitní položky. Seznam klíčů se má validovat před tímto helperem.

Token, jeho vytvoření a expirace v identitě nejsou. Různé platné odkazy stejného účtu se shodnými parametry mohou sdílet artefakt. Platnost konkrétního odkazu se dosazuje až při vydání. Místní den brání použití předchozího reportového okna po půlnoci; helper jej získá z časové zóny profilu. Pokud načtení zóny selže, použije UTC den a chybu zaloguje. Není to vrácení poslední známé zóny.

Soubor se ukládá jako upload_dir/<účet>/report-cache/\<digest>.bin. Převod cesty předpokládá důvěryhodný interní klíč od hashovacího helperu; veřejný uživatel neposílá libovolnou cestu souboru. Ukládání pod účtem propojuje cache s životním cyklem účtu, ale jednotlivé druhy úklidu mají přesný rozsah níže.

## Jak vzniká revize dat

Revize není hash každého medicínského údaje. Je to hash agregací přes registrované tabulky, které mají user_id a updated_at. Deset tabulek je výslovně vynecháno: app_event_logs, audit_logs, report_snapshots, report_tokens, notification_logs, dexcom_connections, libre_connections, garmin_connections, oura_tokens a garmin_ciq_agg_state. Nová tabulka se správnými sloupci se zahrne automaticky, pokud není na tomto seznamu. Tabulka bez požadovaných sloupců se nezahrne.

| Část otisku | Úloha |
|---|---|
| Název tabulky | Oddělí jednotlivé agregace |
| max(updated_at) | Zaznamená nové nejvyšší razítko změny |
| count(*) | Zachytí změnu počtu zahrnutých řádků |
| max(id), nebo 0 bez id | Zachytí nové nejvyšší ID |

Časový horizont je aktuální UTC čas zaokrouhlený dolů na 900 sekund. Při existujícím created_at se zahrne řádek, pokud created_at≤horizont, created_at je null, nebo existující timestamp≤horizont. Bez created_at není žádný časový filtr. Nově vložená historická událost se starým timestamp proto může revizi změnit ihned; nový řádek s oběma časy po horizontu zatím ne. Dotaz nepoužívá dolní mez reportového období ani seznam vynechaných zdrojů: i změna mimo právě zobrazené okno může způsobit nové sestavení.

Výsledné řetězce tabulek se seřadí, spojí a hashuje se jejich obsah. Pokud nejsou žádné vhodné tabulky, vrací helper empty. Existují-li vhodné, ale prázdné tabulky, jejich agregované nuly vytvoří běžný hash. Stejná revize tedy není automaticky „žádná data“.

**FIND-D3-604 — mez agregovaného otisku:** syntetická tabulka měla dva řádky, jeden s updated_at v budoucnu. Změna hodnoty druhého řádku a jeho updated_at na současný čas nezměnila maximum, počet ani nejvyšší ID. Výsledná revize zůstala stejná. Kód proto nelze popsat jako záruku detekce úplně každé změny obsahu za všech časových stavů. Test neprokazuje budoucí razítko na skutečném účtu ani konkrétní vydání zastaralého reportu. Praktický význam závisí na původu a disciplíně razítek; TTL a cílená invalidace jsou další samostatné mechanismy.

## Šifrovaný soubor a přesná expirace

Zápis přijímá neprázdný UTF8 text nejvýše 16 MiB. Po šifrování musí být výsledek neprázdný a nejvýše 24 MiB. Limity jsou v bajtech, nikoli počtu znaků. Původní field_crypto používá Fernet s nakonfigurovaným klíčem; dokumentační zkouška použila nový jednorázový klíč pouze v paměti, nikdy skutečnou konfiguraci.

Soubor nejprve vznikne jako .report-*.tmp ve stejném adresáři. Po zápisu se provede flush, fsync souboru a os.replace na cílové jméno. Zbývající temp se při chybě uklízí. Není zde fsync rodičovského adresáře ani distribuovaný zámek mezi procesy. Ověřená chyba replace ponechala původní cíl a odstranila nový temp. Vyšší asynchronní wrapper přesouvá práci do vlákna a zachytává FieldCryptoError, OSError a ValueError; zaloguje chybu a nevrací potvrzení úspěšného uložení.

| Čtený stav | Návrat | Úklid |
|---|---|---|
| Věk souboru přesně 900 s | Obsah, pokud splní ostatní podmínky | Zachován |
| Věk větší než 900 s | None | Smazán |
| Velikost 0 nebo nad 24 MiB | None | Smazán |
| Legacy plaintext bez šifrovacího prefixu | None | Smazán |
| Nečitelný šifrovaný token | None | Zde se automaticky nesmaže |
| Dvojitě šifrovaný nebo neplatný UTF8 obsah | None | Zde se automaticky nesmaže |
| Chybějící soubor/OSError při čtení | None | Podle dosaženého kroku |

Čtení tedy může mazat a není čistou funkcí bez účinků. Prefix sám ještě nedokládá platný šifrovaný obsah; následně se zkouší dešifrování. None znamená cache miss, nikoli prázdný platný report. Sestavení a řízení fronty řeší vyšší vrstva. Budoucí mtime není tímto helperem zvlášť odmítnuto: samotná podmínka věku jej nepovažuje za prošlé.

## Invalidace účtu a pravidelný úklid

Cílená invalidace odstraní všechna*.bin v report-cache daného účtu. Dále odstraní **všechna legacy*.html** ze starého společného adresáře, protože jejich vlastnictví nebylo spolehlivě zakódované. Zachová současné binární soubory jiných účtů a jiné přípony. Počet je počet úspěšných volání unlink(missing_ok=True), takže při souběžném zmizení cíle nemusí odpovídat počtu skutečně existujících souborů v okamžiku mazání.

Pravidelný purge prochází binární soubory všech účtů a maže mtime<now−900s; při rovnosti je zachová. Legacy HTML odstraní bez ohledu na stáří. Nečte jejich medicínský obsah, neověřuje šifrování každého neprošlého souboru a neodstraňuje libovolné temp či jiné přípony. Jednotlivé souborové chyby buď potlačí, nebo zaloguje podle helperu. Z tohoto best-effort průchodu nelze udělat tvrzení o atomickém úplném výmazu všech souborů.

## Diagnostika a HTTP cache prohlížeče

Procesová mapa poslední revize slouží jen k logům. Její marker má účet/počet dní/jazyk, ale nemá všechny rozměry diskového klíče. First_seen znamená dosud neznámý marker, data_changed rozdílný agregovaný otisk a artifact_missing shodu otisku bez nalezeného artefaktu. Poslední důvod nerozliší expiraci, chybu zápisu, jiné okno nebo jinou reprezentaci. Mapa po restartu zmizí; při 512 položkách může vyrůst na 513, další zápis ji před doplněním vyprázdní.

ETag je SHA256 celého právě předávaného HTML včetně již dosazených textů. If-None-Match se porovnává s čárkou oddělenými kandidáty; helper přijme hvězdičku a odstraní velký weak prefixW/. Sám neověřuje token a neodesílá 304. Hlavičky vyžadují private, no-cache, max-age=0, must-revalidate a uvádějí VaryAccept-Language. **Nejde o no-store ani zabránění příjemci uložit kopii.** Šifrovaná serverová cache, browser cache a platnost odkazu jsou tři odlišné věci.

## Důkazy a poslední stav

Dosavadních 72 kontrol vykonalo původní helpery, skutečné Fernet šifrování, syntetické soubory, asyncio.to_thread a původní agregační SQL v RAM SQLite. Všechny souborové zápisy a mazání byly uvnitř přidělené dokumentační složky. Žádný skutečný report, pacientský údaj, účet, klíč ani provozní upload adresář se nečetl. Zkušební tabulky ověřují obecný introspekční algoritmus; nejsou kopií celé produkční DB.

Při přezkumu 20. října byla původní těla cache helperů v report_html porovnána s novým zdrojem a zůstávají beze změny. Nové omezení veřejného jazyka předává češtinu také do cache lookup a sestavení. Obecný klíč nadále obsahuje jazyk; změna příznaku neznamená odstranění tohoto rozměru ani automatický výmaz starších artefaktů.

Zdrojové soubory report_html.py a export_report.py se shodují s revizí uvedenou u nasazení backendu 1.43.0. Jde o porovnání místních zdrojů s Git revizí, nikoli novou inspekci běžícího serveru. Celý medicínský renderer, více produkčních procesů a klinické převzetí touto kontrolou ověřeny nejsou. Historie cache a opravy samotného dokumentačního nosiče zůstávají v pracovní evidenci.


[Obálka společných dat a procesový zámek](report-datova-cache-a-snapshot.md) tvoří další vrstvu nad zde popsaným souborem a revizí. Nových 58 kontrol devíti definic nezdvojuje zdejších 72 kontrol diskových helperů; jejich IO cíle byly v novém běhu výslovně paměťové.
