# Ověření e-mailu pozvaného člena a výmaz vazeb pozvánek

[Pozvánky domácnosti](domacnost-pozvanky-a-prvni-spravce.md) · [Návod pro člena](../uzivatel/domacnost-a-pozvanky.md) · [Jednotlivé funkce a konstanty](../reference/backend/overeni-emailu.md) · [API autentizace](../api/autentizace.md)

Ověřovací zpráva potvrzuje adresu účtu založeného pozvánkou domácnosti. Výmaz účtu zase odstraňuje jeho vazby z uchovaných pozvánek tak, aby použitý kód nebyl znovu použitelný. Jde o oddělené kroky od přihlášení a zdravotních souhlasů. Dostupnost na konkrétním serveru sleduje [matice vydání](../zmeny/vydani.md); popis kódu sám nepotvrzuje jeho nasazení.

## Co se stane po registraci

Platná pozvánka domácnosti umožní vytvořit vlastní neadministrátorský účet. Nový účet nyní začíná s `email_verified=false`. Služba vytvoří související profil a výchozí data, označí pozvánku za použitou, zapíše audit a teprve potom commitne transakci. Až po commitu naplánuje e-mailovou úlohu. Odpověď registrace zůstává obecná 202 bez přístupového tokenu a bez automatického přihlášení.

Jde o jiný mechanismus než jednorázový registrační kód. Použitá household pozvánka už nemá založit další účet, zatímco e-mailový odkaz potvrzuje vlastnictví adresy již existujícího účtu. Při duplicitní adrese se provede dosavadní neenumerující větev: pomocný hash, audit a commit, ale žádný nový účet, spotřeba kódu ani naplánování ověřovacího e-mailu. Stejná 202 proto nepotvrzuje nové vytvoření účtu nebo odeslání zprávy.

Neověřená adresa není v serverovém přihlášení a ověřování běžného přístupového tokenu důvodem zamítnutí. E-mailový odkaz neuděluje roli správce, zdravotní souhlasy ani přístup k cizím datům. Příznak se vydává v `UserRead` a tedy v odpovědi `GET /api/v1/auth/me`; toto rozšíření serverového kontraktu samo nedokládá novou mobilní ikonu či blokovací obrazovku. Služba již existující účty nepřepisuje na neověřené.

<a id="kdy-se-zprava-skutecne-zkusi-poslat"></a>
## Kdy se zpráva skutečně zkusí poslat

Kontrola postupuje v pevném pořadí. Nejprve požaduje neprázdné `SMTP_HOST`, `SMTP_USER` a `SMTP_PASSWORD`, pak neprázdnou veřejnou základní adresu a nakonec nepřítomnost dvou rozpoznaných pytest proměnných. První nevyhovující podmínka vrací `smtp_not_configured`, `public_base_url_not_configured` nebo `running_under_pytest`. Port má ve sdílené konfiguraci výchozí hodnotu 465; odeslání používá `use_tls=True` a timeout 10 sekund. `SMTP_FROM` při prázdné hodnotě používá SMTP uživatele.

Základní adresa se bere nejprve z `settings.public_base_url`, jinak z hodnoty `PUBLIC_BASE_URL` modulu obnovy hesla, odstraní krajní mezery a koncová lomítka. Tento helper neprovádí kontrolu HTTPS ani dosažitelnosti. Přepínač `EMAIL_VERIFICATION_ENABLED` je v konfiguraci podmínkou povolení obecné veřejné registrace; household služba ani endpoint tento přepínač při svém běhu nečtou. Jeho hodnota není samostatným vypínačem této e-mailové úlohy a nevynucuje ověření před přihlášením.

Předmět zprávy je **GlucoBite — ověření e-mailu / e-mail verification**. Tělo má český a anglický text a odkaz s platností sedm dní. Úspěšný návrat SMTP knihovny znamená dokončený pokus o předání, nikoli potvrzení, že příjemce zprávu dostal nebo přečetl. Chyba uvnitř SMTP `try` vrací `smtp_error`; import maskovacího helperu a předběžná kontrola ale leží před tímto blokem, proto komentář „nikdy nevyhazuje“ není bezpodmínečnou zárukou všech selhání.

Úlohy drží proces v množině `_bezici`; dokončovací callback z ní úlohu odstraní. Není zde trvalá fronta, automatický retry ani vlastní vyzvednutí výjimky dokončené úlohy. Bez běžící asyncio smyčky plánovač zaloguje `no_event_loop`. Restart procesu může rozpracovanou úlohu ztratit. Selhání pošty samo nevrátí již commitnutý účet zpět.

## Co přesně odkaz ověřuje

Odkaz vede na `GET /api/v1/auth/verify-email?token=…`. Token má vlastní tvar `uid.exp.podpis`, není bearer token ani JWT a neposkytuje přihlášení. Přesto jde o citlivé oprávnění k potvrzení adresy a nemá se zveřejňovat. Vlastní nové logovací příkazy jeho text neuvádějí; tím není prokázaná ochrana všech přístupových, proxy nebo prohlížečových záznamů query řetězce.

Podpis je HMAC-SHA256 odvozený ze serverového `jwt_secret_key` oddělenou doménou `glucobite-email-verify-v1`. Podepsaný text zahrnuje celočíselné uid a exp a oříznutou adresu převedenou na malá písmena. Změna normalizované adresy nebo tajemství starý odkaz zneplatní; změna pouze velikosti písmen nebo krajních mezer normalizovanou hodnotu nezmění. Expirace vzniká přičtením 604 800 sekund k času vytvoření.

Před načtením uživatele parser převede uid a exp pomocí `int()` a přijme jen **1 ≤ uid ≤ 2 147 483 647** (`MAX_UID = 2**31 − 1`). Nula, záporné nebo větší uid proto nevyvolá vlastní `db.get(User, uid)` v handleru; nejde o záruku, že neběží DB dependency nebo middleware. Podpis musí mít přesně 64 malých hexadecimálních znaků 0–9/a–f. Tato kontrola ještě nepotvrzuje jeho kryptografickou správnost. Ekvivalentní zápisy přijímané `int()`, například `01` a `+1`, mají stejné číselné uid; podpisový text se sestavuje z celočíselných hodnot.

Parser odmítá `exp < int(now)`, takže přesná rovnost v jednom volání ještě projde. HMAC se porovnává až vůči aktuálnímu uživateli a jeho adrese; `token_plati_pro` při tom parser volá znovu, a mezitím může časová mez uplynout. Pouze úvodní rozdělení a převody uid/exp zachycují `ValueError` a `AttributeError`. Kontrola není bezpodmínečnou zárukou návratu `None` pro libovolný typ tokenu nebo vadný předaný čas.

Otevření odkazu přes GET nejprve ověří způsobilost tokenu a aktivního uživatele. Dosud neověřenému účtu zobrazí formulář s tlačítkem **Potvrdit / Confirm**, ale samo neprovede změnu příznaku, audit ani commit. Až POST stejné cesty po stisku tlačítka znovu validuje token, nastaví `email_verified=true`, vytvoří audit `auth.email_verified` s IP a commitne. Již ověřený platný účet dostane hotovou stránku bez dalšího vlastního zápisu/auditu/commitu. Token nemá uložený příznak spotřeby; jeho pravidla má samostatná tokenová karta. V POST těle není řádkový zámek a souběžná potvrzení nejsou důkazem nejvýše jednoho auditu.

## Co uvidí čtenář v prohlížeči

Formulář používá relativní `action="verify-email?token={token}"`, `method="post"` a `enctype="text/plain"`; token nese query cíle, ne skrytý input. GET hodnotu pro action ořízne, URL-encoduje a HTML-escapuje. Společná obálka má meta no-referrer a noindex, response helper no-store. Popis je zdrojový a nepředstírá provedenou zkoušku prohlížeče nebo CSRF posouzení.

| Stav | Výsledek a další krok |
|---|---|
| Platný GET odkaz dosud neověřeného aktivního účtu | HTML 200 s výzvou a tlačítkem Potvrdit / Confirm. Teprve tlačítko zahájí POST potvrzení; samotné otevření odkazem příznak nezmění. |
| Platný POST po potvrzení nebo platný odkaz již ověřeného účtu | Hotová HTML 200 stránka. Po dokončení ji lze zavřít a podle potřeby znovu načíst účet v aplikaci; nejde o automatické přihlášení. |
| Chybějící, prázdný, vadný nebo prošlý token; neexistující či neaktivní účet; neshodný podpis | HTML 400 s větou „Odkaz k ověření e-mailu je neplatný nebo prošlý. Požádejte správce serveru o nový.“ a anglickým vysvětlením. Nejde o automatické přihlášení. |
| Překročený sdílený limit | HTTP 429 z dependency, nikoli jedna z těchto dvou HTML šablon. Limit používá bucket `pwreset:<IP>` společný s resetem hesla, nejvýše pět přijatých pokusů v klouzavých 60 sekundách procesu. |

Při vynechaném parametru se použije prázdný string a handler vrátí 400; samotné vynechání není 422 pro povinný query parametr. Limit může odmítnout také nový klíč při naplněné kapacitě. V testovacím prostředí je obecný limiter vypnutý; nejde o distribuovaný limit napříč všemi procesy. `_client_ip` čte `X-Real-IP` a jinak klientskou adresu. Bez samostatného prověření skutečné proxy konfigurace nelze tvrdit důvěryhodnost hlavičky v libovolném nasazení.

<a id="poslat-overeni-znovu"></a>
## Poslat ověření znovu

Současný backend má **POST /api/v1/auth/resend-verification** pro vlastní přihlášený aktivní účet a mobil samoobslužnou položku v Účtu a identitě. Opakování registrace se stejnou adresou není náhradou tohoto postupu. Výzva je viditelná jen po skutečném bool email_verified=false z /auth/me; chybějící údaj, nebool nebo chyba čtení se nepovažuje za false.

Endpoint vrací already_verified bez úlohy nebo scheduled po zavolání procesového plánovače. **Scheduled není potvrzení SMTP odeslání ani doručení.** Chybějící SMTP nebo veřejná adresa dává 503 s konkrétním reason; globální HTTP handler jej vydává v kořeni JSON. Endpoint sám necommituje a nemění příznak ověření ani audit potvrzení, který nyní patří platnému POST po stisku tlačítka v prohlížeči.

Limit je password_reset_request_rate_limit: **3 přijaté pokusy / 60 sekund/IP** v bucketu pwreset_req sdíleném s žádostí o reset hesla. Není to 5 / 60 bucket pwreset používaný otevřením ověřovacího či resetovacího odkazu. Procesový stav a důvěryhodnost proxy mají samostatná omezení. Nová žádost nemá vlastní idempotency key a může naplánovat další zprávu; staré platné odkazy sama neodvolává. Před naplánováním zprávy nově proběhne také `verification_resend_account_limit`: účet a zkrácený otisk upravené adresy mají každý limit tří průchodů za hodinu v jednom procesu. První úspěšná kontrola se při odmítnutí druhé nevrací zpět. Jde o přijaté průchody kontrolou, nikoli o počet doručených e-mailů; úzká zdrojová revize limiteru neobnovuje celý tok autentizace.

Panel blokuje tlačítko pouze při vlastním čekání a rozlišuje výsledek, limit, poštu/adresu, spojení, přihlášení, starší server a neznámou odpověď. Zelená věta „poslali“ přebírá pouze scheduled. Věta při chybě spojení „neodešel“ je silnější než transportní důkaz: timeout nevylučuje přijetí serverem. Žádost proto neopakujte v rychlém sledu. Pozdější výsledek SMTP úlohy se do panelu nevrací.

Already_verified vyvolá rodiče, který lokálně schová výzvu a ukáže potvrzení. Po scheduled výzva zůstává. Otevření odkazu v externím okně nespouští nové načtení účtu; může být třeba stránku znovu otevřít. Odchod již zahájený HTTP požadavek sám nezruší. [Návod](../uzivatel/ucet-a-data.md#poslat-overeni-znovu) · [API](../api/autentizace.md#poslat-overeni-znovu) · [Mobilní funkce](../reference/mobile/overeni-emailu.md). Kontrola je zdrojová, bez skutečné pošty nebo telefonu.

<a id="jak-souvisi-vymaz-uctu-s-pozvankami"></a>
## Jak souvisí výmaz účtu s pozvánkami

Při `DataSubjectService.hard_delete` se po mazání registrovaných uživatelských tabulek a před odstraněním `User` provede `anonymizuj_po_vymazu_uctu`. Pozvánky se fyzicky nemažou; čtyři po sobě jdoucí SQL aktualizace odstraňují vybrané přímé vazby a poznámky. Samotný helper necommituje. Patří do společného stávajícího `try` s výmazem uživatele a commitem; při chybě pokračuje stávající obnova přesunutých uploads a rollback. Tím se netvrdí společná transakce všech dalších souborových a vnějších kroků staršího výmazového mechanismu.

1. Pozvánce použité mazaným členem vymaže `used_by_user_id` a poznámku. Dosavadní `used_at` zachová, a pokud chyběl, doplní společný aktuální čas. Proto se použitý kód po odstranění člena neobnoví.
2. U pozvánek vydaných mazaným správcem, které nemají použití ani odvolání, nastaví `revoked_at`. Podmínka nemá kontrolu expirace, takže zahrnuje také prošlé nepoužité pozvánky, přestože klíč výsledku zní `zrusene_aktivni`.
3. Všem pozvánkám vydaným tímto správcem vymaže `created_by` a poznámku.
4. Pozvánkám odvolaným tímto uživatelem vymaže `revoked_by`; tato poslední větev sama nemaže poznámku.

Stavová funkce nyní vrací `used`, pokud je vyplněné buď `used_by_user_id`, **nebo `used_at`**. Až potom vyhodnocuje `revoked`, `expired` a `active`. Řádek tak může zůstat v seznamu jako použitý nebo zrušený bez přímé číselné vazby na smazaného člověka. Nevzniká nový uživatelský štítek „účet smazán“.

Čtyři výsledné počty jsou počty jednotlivých UPDATE; mohou obsahovat stejný řádek vícekrát. Nejsou celkovým počtem unikátních pozvánek ani součástí `deleted` a `total_rows` v odpovědi výmazu. Podmíněný log je uvádí jen při alespoň jedné nenulové hodnotě. Programový název anonymizace neosvědčuje právní anonymitu všech ponechaných dat. Podrobný starší výmazový mechanismus a jeho omezení zůstávají v [příručce vlastních dat](vlastni-data.md) a [individuální referenci](../reference/backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca).
