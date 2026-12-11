# Kontakt, veřejné adresy a provozní potvrzení

[Technická příručka](README.md) · [Kontakt pro uživatele](../uzivatel/kontakt.md) · [Konfigurace backendu](../instalace/konfigurace-backendu.md) · [Konfigurace dohledu](../instalace/konfigurace-dohledu.md) · [API kontaktu](../api/kontakt.md)

Pět nových polí backendového Settings umožňuje oddělit kontakt a veřejnou adresu vlastní instance od dřívějšího pevného nastavení. Tři z nich určují podklady potvrzení soukromí pro dohled. Následující výklad popisuje jejich skutečné spotřebitele; nastavení samo nedokládá síťovou dostupnost, doručení zprávy ani provedené posouzení soukromí.

Vlastník: backend, mobilní Nastavení a dohled. Platnost podle [snímku a vydání](../zmeny/vydani.md). Celý rozdíl Settings, registrace main a serverové dohledové služby je porovnán s přesnými starými otisky. Skutečný soukromý soubor prostředí ani běžící server se při kontrole nečetly.

## Kontakt od konfigurace do poštovní aplikace

Backendový `kontakt_z_konfigurace` ořízne `SUPPORT_CONTACT_EMAIL` a prázdný text převede na `None`; nepoužívá osobní fallback ani `EmailStr`. Autentizovaný endpoint při prázdnu vrátí `email: null`, `reason: "not_configured"` a `message: "Správce serveru nenastavil kontakt."`. Současný mobil však `reason` ani `message` nečte: stav `nenastaven` odvozuje z chybějícího či nepoužitelného `email` a také z HTTP 404; jiné síťové či aplikační chyby převádí na `nedostupny`. Tím se explicitní absence konfigurace nesmí zaměňovat s obecnou nedostupností.

Mobilní klient stále ověřuje použitelný textový `email`, starší HTTP 404 může převést na stav bez kontaktu a jiné chyby na nedostupnost. Dlaždice pouze sestaví `mailto:` a požádá systém o otevření; sama zprávu neodešle. Změna serverového prostředí vyžaduje novou instanci nastavení a následné nové načtení v mobilu.

## Tři hodnoty serverového potvrzení a jeden příznak dohledu

Serverový `_potvrzeni_soukromi` čte již vytvořené Settings. `PRIVACY_REVIEW_CONFIRMED_FOR` převádí na int; TypeError/ValueError nahradí nulou. Při hodnotě nejvýše nula vrátí tři None. Při kladné hodnotě vrátí počet a oříznuté ON/REF, prázdný text jako None. Neověřuje datum, obsah reference ani existenci rozhodnutí.

`privacy_review_limit` má dolní hranici jeden skutečný pacient. Bez výslovného argumentu získá nakonfigurovaný počet z helperu; explicitní None znamená původní hranici. `privacy_review_fields` získá trojici jednou, předá počet do limitu a stavu a vrátí konzistentní metadata. Neznámý počet pacientů zůstává unknown; počet přísně nad limitem je required, rovnost not_required.

| Nastavení | Kdo je čte | Skutečný účinek |
|---|---|---|
| Backend `PRIVACY_REVIEW_CONFIRMED_FOR` | Helper a privacy limit | Určuje nakonfigurovaný rozsah; hodnota nejvýše nula znamená bez potvrzení a limit jeden. |
| Backend `PRIVACY_REVIEW_CONFIRMED_ON` / `_REF` | Stejný helper | Textové podklady vrácené API; žádná kalendářová ani obsahová validace. |
| Dohled `DASHBOARD_PRIVACY_REVIEW_CONFIRMED` | Konfigurace a šablona Přehledu | Dovolí zobrazit backendové potvrzení jako místně povolené. Nemění serverový limit ani review. |

Kódový backendový default FOR=2 zachovává dosavadní vlastní instalaci a její konkrétní záznam. **Není univerzálním potvrzením jiné instance.** Pro instanci bez takového podkladu je zdrojová varianta FOR=0. Výchozí False v dohledu samo hranici backendu nesníží: pouze brání zobrazení nepřevzatého potvrzení. Požadavek required se v šabloně tímto False nevypíná.

Syntetický příklad: server má FOR=0 a vrátí dva skutečné pacienty. Limit je jeden a review required. Při FOR=3 je počet tři ještě not_required a čtyři required. Pokud dohled své potvrzení nemá zapnuté, nevydává samotná backendová metadata za místně potvrzená; serverový počet a požadavek na nové posouzení se tím nemění. Jde o pravidla evidence a zobrazení, nikoli posouzení ochrany konkrétních dat. [Výklad serverového jádra](dohled-server-jadro.md) a [zobrazení Přehledu](dohled-prehled-stranka.md).

<a id="veřejný-základ-nového-reportového-odkazu"></a>

## Veřejný základ resetu a reportu

`PUBLIC_BASE_URL` má dvě odlišná použití. Reset hesla bez něj nevytvoří webový odkaz, ale zachová custom scheme a ruční kód. Reportový helper použije explicitní hodnotu po `strip/rstrip` doslova. Není-li nastavena, může odvodit základ z `request.base_url` a jednoduchou náhradou změnit počáteční `http://` na `https://`. Bez konfigurace i requestu vrací prázdný text a následný odkaz může být relativní. Neexistuje pevná veřejná HTTPS záloha.

Helper adresu nevaliduje, neprovádí HTTP a nemění již vydané odkazy. Pro přenosnou instalaci má provozovatel nastavit vlastní platnou veřejnou adresu a ověřit ji samostatným provozním postupem.

## Ověření a platnost ostatních funkcí

Serverová sada má 35 kontrol. Původní Settings běžely s reálným Pydantic, ale s prázdným či syntetickým prostředím, vypnutým dotenv zdrojem a vynechaným singletonem. Vybrané původní privacy, contact a URL funkce používaly syntetické nastavení. Celé AST konfigurace se liší jen pěti poli; main jen kontaktním importem a registrací; dohledová služba třemi defaulty, jedním novým helperem a dvěma upravenými těly. Předchozí důkazy ostatních těl zůstávají zachované a nejsou znovu započtené.

Mobilních 37 kontrol vykonalo celý původní klient a parsování, původní načtení dlaždice, setState callback a poštovní callback s RAM okolím a skutečným Dart Uri. Ostatní widgetové definice byly zkontrolovány čtením. Neběželo skutečné přihlášení/HTTP, Flutter render, server, DB, mail klient, reportová publikace nebo odborné převzetí. [Podrobná evidence](../vyvoj/overeni-dokumentace.md#overeni-backend-kontakt-nastaveni).
