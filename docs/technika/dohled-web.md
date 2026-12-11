# Jak dohled obslouží přihlášení a stránku

[Technika](README.md) · [Ovládání dohledu](../dohled/ovladani.md) · [Úplná reference hlavního webu](../reference/dohled/hlavni-web.md) · [Provozní diagnostika](../provoz/dohled-pristup-a-pripravenost.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [matice vydání](../zmeny/vydani.md). Dohled je samostatný webový adaptér mezi prohlížečem správce a administrátorským API backendu. Udržuje vlastní relaci v paměti a vykresluje HTML. Samotné zobrazení čísel nemění pacientská data; přihlášení, odhlášení a návštěvy stránek ovšem mohou zapisovat audit na backendu.

## Sestavení aplikace

create_app získá konfiguraci, API klienta a volitelného hlídače. Pokud argument není pravdivý, použije příslušnou výchozí továrnu. Vytvoří nové paměťové úložiště relací, bezpečnostní middleware, obsluhu /static a čtrnáct HTTP operací: devět chráněných stránek, health, ready, přihlašovací GET/POST a odhlašovací POST. Vestavěné stránky OpenAPI, Swagger a ReDoc jsou vypnuté.

Běžný import main.py na konci aplikaci skutečně vytváří. Továrna klienta proto už tehdy může číst servisní klíč. Továrna hlídače může číst další povinné i volitelné podklady. Konstrukce klienta ale neověřuje spojení s backendem. Konkrétní nastavení a názvy podkladů uvádí [konfigurace](../instalace/konfigurace-dohledu.md); obsah skutečných tajných souborů do dokumentace nepatří.

## Přihlášení krok za krokem

1. GET /login vygeneruje nový náhodný token pro formulář a vloží jej do HTML i zvláštní cookie. Cookie má Secure, HttpOnly, SameSite=Strict, cestu /login a standardní životnost 600s. JavaScript nemusí číst cookie: formulář svůj token obdrží ve vykresleném HTML.
2. POST nejprve ověří Host a Origin. Host po odstranění portu musí být povolený. Origin musí být povolený, pokud není nepřítomný, prázdný či doslovné null. Tyto výjimky neobcházejí další kontrolu CSRF.
3. Web přijme URL-encoded formulář s nejvýše osmi položkami. Hodnoty musí mít platné UTF-8; duplicitní klíč má poslední hodnotu. Počet položek není velikostní limit těla. Cookie i formulářový CSRF musí být neprázdné a shodné.
4. Email a heslo předá backend.login v pracovním vlákně. Chybějící údaj, chybějící klient a většina očekávaných chyb se zobrazí jako obecné neúspěšné přihlášení se statusem 200. Explicitní admin_required vrací 403. Heslo není součástí následné místní SessionRecord.
5. Po obdržení credentials vytvoří místní relaci a provede sondu /overview. Odpověď unauthenticated nebo admin_required relaci zruší a vrátí 403. Jiná unknown odpověď, například timeout, tento krok sama nezablokuje. Úspěšné přesměrování tedy není důkaz dostupnosti všech dat.
6. Pokusí se o audit přihlášení, nastaví cookie náhodného identifikátoru relace a vrátí 303 na přehled. Session cookie má Secure, HttpOnly, SameSite=Strict, cestu / a standardní max-age28800s. Formulářová cookie se smaže.

Nové otevření přihlašovacího formuláře přepíše jeho cookie; odeslání staršího souběžně otevřeného formuláře proto může skončit csrf_invalid. Tato chyba sama neznamená nesprávné heslo. Konkrétní účet a administrátorskou roli ověřuje backend, web nevede vlastní seznam správců.

## Návštěva chráněné stránky

Web podle cookie vyhledá relaci. Úspěšné get aktualizuje touched_at; kontrola absolutního stáří zůstává vztažena k vytvoření. Bez relace vrátí 303 /login. Pokud je validated_at staré alespoň 2700s, nejprve obnoví přístupový token pomocí backendové refresh cookie. Očekávaná chyba obnovy nebo odmítnutá výměna v úložišti relaci zruší, smaže cookie a vrátí /login?expired=1.

Potom vznikne mapa zdrojů stránky. gather_sources spouští synchronní callbacky přes asyncio.to_thread a místní semafor. Standardní limit je 4, hodnoty pod 1 se zvýší na 1. Každá návštěva má vlastní semafor, takže to není společný limit všech současných uživatelů. Výsledky jsou přiřazeny původním klíčům nezávisle na pořadí dokončení.

Pokud kterákoli obálka hlásí unauthenticated nebo admin_required, zobrazení končí zrušením relace a přihlášením s vysvětlením. Ostatní nedostupné zdroje se předají šabloně jako jejich skutečné stavy. Při nečekané vyhozené výjimce jobu, auditu nebo šablony není v tomto obalu obecný převod na neznámá data. Očekávané síťové chyby standardně zachytává [API klient](dohled-api-klient.md).

Obnova tokenu proběhne před souběhem zdrojů této návštěvy. Dvě současné návštěvy však mohou obě rozhodnout o obnově: úložiště nezamyká celé síťové volání. Deklarované admin_revalidate_seconds není samostatně používaný pětiminutový plánovač kontroly role.

## Mapa zdrojů devíti stránek

Endpointy v tabulce jsou relativní cesty předávané internímu klientovi. Odpovědnost za jejich administrátorské brány popisuje [router backendu](../reference/dohled/router-a-obalka.md).

| Stránka | Načítané zdroje | Historie a další kontext |
|---|---|---|
| Přehled | /overview, /models, /model-a/shadow, /model-a/shadow-aggregate, dvě příslušné historie a srovnání detailního stínu | Aktuální stínové řezy 7d; historie podle volby; srovnání 60d. Celkem 7 čtení. |
| Systém | /system, /system/ingest-health, historie ingest a její srovnání | Historie podle volby, srovnání 60d; lokální potvrzenky, testová brána, verze a nastavení kanálů. |
| Modely | /models, /model-a/status | Bez volby historie a bez tlačítka změny registru. |
| Účty a souhlasy | /accounts-consents, historie účtů a její srovnání | Historie podle volby, srovnání 60d; auditní sekce accounts_consents. |
| Pacienti | Specializované get_patient_ops, dále /system | /system dodává také nejnovější dostupnou APK; lokální kontext verzí. |
| Studie | Specializované get_study_invites a get_study_summary | Cíl náboru z konfigurace, oddělený od samotných obálek. |
| Chyby appky | /errors/top | Zvolené okno historie; prázdnota není automatický důkaz bezchybné aplikace. |
| Potraviny | Specializované get_foods_not_found | Bez volby historie; samostatný [popis stránky](../dohled/potraviny.md). |
| Provenance | /overview | Jiná šablona nad stejným zdrojem jako přehled; auditní sekce overview. |

Volba historie připouští 7d,30d,90d. Chybějící i neznámá hodnota včetně 60d vede na 7d. Pevná srovnávací okna 60d se proto nemají zaměňovat s nabídkou uživatelského filtru.

Systém synchronně získává lokální potvrzenky, noční testovou bránu a kontext verzí ještě při sestavení argumentů routy. Nejsou schované pod semaforem HTTP čtení. Přesunutí jejich cest na pomalé vzdálené úložiště by nebylo neutrální změnou. _backup_files předává pět potvrzenek a tři deníky selhání; noční testová brána je mimo tento společný zdroj hlídače.

## Kontext, audit a čas

Před renderem context odešle admin_dashboard.view a vytvoří request,csrf_token,section,sources,fetched_at,history_window,study_target,dashboard_policy a provoz z config.provoz_context(). Volba historie a cíl studie jsou vyjmuté na nejvyšší úroveň; backup,test_gate,versions a alerting zůstávají uvnitř sources. fetched_at je čas sestavení kontextu dohledu, nikoli náhrada as_of jednotlivých backendových dat.

Nepotvrzený audit vracející False se zaloguje a stránku nezablokuje. Audit zde nemá vlastní trvalou frontu ani retry. Nečekaná vyhozená výjimka je jiná situace a propaguje. Samotná main také nevytváří samostatné události login_failed a access_denied v odmítacích větvích. [Kontrakt klienta](../reference/dohled/api-klient.md) a backendový allowlist se posuzují zvlášť.

seconds_between vypočítává čas target vůči referenci, obvykle razítku snímku. Celé sekundy ořezává směrem k nule. Neplatný text vrací None, ale kombinace platného času s pásmem a bez pásma vyvolá TypeError. Nelze proto slibovat, že každá vadná časová kombinace vždy skončí pomlčkou v šabloně.

## Odhlášení a odpovědní hlavičky

Odhlášení kontroluje místní relaci, původ POST a shodu formulářového CSRF s tokenem relace. Potom provede pokus o audit, zničí místní relaci, smaže cookie a vrátí přihlášení. Pokud audit pouze vrátí False, odhlášení pokračuje. Nečekaná výjimka před destroy naopak může místní zrušení přerušit. Bez nalezené relace web jen přesměruje; cookie výslovně nemaže. Backendové odvolání refresh tokenu tato cesta nevolá. Podrobnosti obsahuje [životní cyklus relace](dohled-relace.md).

Middleware přepisuje hlavičky pro zákaz ukládání do cache, vložení do rámu, odhadování MIME typu, předávání referreru a přístupu ke kameře, mikrofonu a geolokaci. CSP omezuje zdroje a pro skripty dovoluje také cdn.jsdelivr.net. Tyto hlavičky nenastavují skutečný TLS certifikát ani proxy allowlist. Chování konkrétního prohlížeče a celé síťové vrstvy nebylo tímto testem ověřeno.

## Rozsah důkazu

172 izolovaných kontrol spustilo původní těla main se skutečnými FastAPI routami, middleware, relacemi a in-process HTTPS TestClientem. Backend, watcher, tajné podklady a lokální statusové čtečky byly výslovně syntetické. Zvlášť byl ověřen původní _render s malou syntetickou Jinja šablonou; pro stránkové průchody se zaznamenával jejich kontext.

Tento výsledek potvrzuje popsané větve webové obsluhy, nikoli úplný render skutečných šablon, browserové SameSite chování, nasazení, skutečný účet, doručenou notifikaci či klinickou použitelnost. Všechny původní zdroje zůstaly beze změny.
