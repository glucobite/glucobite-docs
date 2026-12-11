# Jak server páruje hodinky Garmin

[Technická dokumentace](README.md) · [Postup pro uživatele](../uzivatel/garmin-parovani.md) · [Widget](../uzivatel/garmin-widget.md) · [API](../api/operace/garmin_ciq.md) · [Reference 37 definic](../reference/backend/garmin-parovani.md)

Párování přiděluje instalaci widgetu přístup ke konkrétnímu účtu GlucoBite. Kód na hodinkách žije pět minut. Telefon nejprve přečte náhled modelu a až po souhlasu uživatele přiřadí kód účtu. Hodinky pak jednorázově vyzvednou svůj přístupový token. Potvrzení v telefonu a vydání tokenu jsou dva různé okamžiky; samo nalezení kódu nic nepřipojí.

## Čtyři kroky současného protokolu

| Krok | Kdo volá | Vstup | Úspěch | Změna na serveru |
|---|---|---|---|---|
| pair-init | Nepřipojený widget | device_id, volitelně device_model | Kód a 300 sekund | Nový řádek bez účtu; předchozí nepotvrzené kódy stejného zařízení se zruší |
| pair-lookup | Telefon s uživatelským JWT | Opsaný code | Model, zbývající sekundy, pairing_id | Jen čtení párovací tabulky; mění se počitadlo limitu pokusů |
| pair-confirm | Telefon po souhlasu | Stejný code a pairing_id | Model, který může být null | Jednorázové přiřazení user_id a claimed_at |
| pair-poll | Widget | Stejný code a device_id | 202 pending, nebo 200 s device_token | Při připraveném párování se řádek smaže a následně vznikne token |

device_id identifikuje instalaci widgetu. Server v těchto schématech nevyžaduje konkrétní prefix ani kryptografický důkaz, že jde o fyzické hodinky. Nový init odmítá rezervované legacy-app. Vložený model je pouze popis: nemusí být známý a úspěch s null je platný. Vlastníkem je ověřený účet telefonu při confirm, nikoli účet odvozený z modelu nebo ID zařízení.

```mermaid
sequenceDiagram
    participant H as Hodinky
    participant S as Server
    participant T as Přihlášený telefon
    H->>S: pair-init(device_id, model)
    S-->>H: code, 300 sekund
    T->>S: pair-lookup(code)
    S-->>T: model, zbývající čas, pairing_id
    Note over T: Uživatel zkontroluje model a potvrdí
    T->>S: pair-confirm(code, pairing_id)
    S-->>T: Potvrzeno pro tento účet
    H->>S: pair-poll(code, device_id)
    S-->>H: device_token, platnost, nápověda účtu
    Note over H: Následuje místní Potvrď účet podle widgetu
```

Na hodinkách pokračuje samostatná uživatelská kontrola účtu. Serverové vydání tokenu samo nedokládá, že ji uživatel dokončil. Zdejší ověření nevykonávalo Connect IQ ani skutečný telefon.

## Život párovacího řádku a časové hranice

Tabulka garmin_pair_codes ukládá hash kódu, volitelného vlastníka, device_id, volitelný model, expires_at a claimed_at. Nový nepotvrzený řádek nemá uživatele ani čas potvrzení. Potvrzení doplní oba údaje. Vyzvednutí pro správné device_id řádek odstraní. Potvrzený řádek se při novém init stejného zařízení automaticky nemaže: pravidlo „jeden kód“ platí pro nepotvrzené řádky, ne pro všechny živé záznamy.

Náhled vyžaduje délku normalizovaného kódu osm znaků, nelegacy řádek a claimed_at null. Počítá int zbývajících sekund a vyžaduje výsledek >0. Poslední necelou sekundu proto náhled již odmítne, i když confirm se správnou dříve získanou spojkou ještě může uspět do přesného expires_at. Confirm a spotřeba odmítají expires_at<=now. Datum bez pásma se interpretuje jako UTC; datum s pásmem se zachová pro běžné časové porovnání.

Úklid při vydání kódu maže expires_at<now, nikoli rovnost. Neprobíhá u každého čtení. Prošlý nepotvrzený řádek tedy může do dalšího vydání zůstat v databázi, ale nezískává tím delší platnost. Neplatný náhled jej nemaže. Poll jiného zařízení nevrací pending a nevyzvedne cizí řádek.

Nové vydání zkusí při IntegrityError celou vložku nejvýše dvakrát, pokaždé s rollbackem. Kód nerozlišuje výlučně kolizi kódu od ostatních integrity chyb. Starší vydání tento retry nemá. Platnost je stanovena na serveru; čas zobrazený klientem nenahrazuje závěrečnou kontrolu.

## Kód, spojka náhledu a přístupový token

Kód má osm znaků z 31znakové abecedy bez 0/O/1/I/L, tedy 31^8 = 852891037441 možností. secrets.choice vybírá každý znak; DB uchovává SHA-256 normalizovaného UTF-8 textu. Hash není solený. Zobrazení vkládá pomlčku po čtvrtém znaku. Normalizace ořízne okraje, převede na velká písmena a odstraní pomlčky, běžné mezery, podtržítka a tabulátory; vnitřní nový řádek neodstraňuje. Helper normalizace sám nekontroluje abecedu.

pairing_id je prvních 32 hex znaků HMAC-SHA256 nad kontextovým prefixem a hashem kódu, s klíčem serverového JWT secret. DB se pro tuto spojku nemění. Je vázaná na kód a serverový klíč, nikoli na účet, čas, relaci nebo skutečné zobrazení dialogu. Confirm ověřuje znalost spojky; správné pořadí dialogů musí dodržet klient. Samotný helper pro prázdný secret použije prázdný klíč — platnost nasazené konfigurace není tímto izolovaným testem potvrzena a skutečný secret nebyl čten.

Přístupový device_token je jiný údaj než krátkodobý kód či pairing_id. Tokenový helper ověří existující aktivní účet, vytvoří nové jti, odvolá předchozí tokeny téhož uživatele/zařízení/typu, podepíše nový token a registruje jej. Nese sub, device_type=garmin_ciq, device_name, device_id a jti. Aktuální platnost je 365 dní; neprodlužuje platnost párovacího kódu. Název neznámého zařízení se nahradí unknown.

Odpověď user_hint má tvar prvního znaku lokální části + ***@ + celé domény. Jde o nápovědu pro kontrolu účtu, nikoli úplnou anonymizaci. Nevalidní vstupy bez použitelné části před/za @ vracejí ***. Token se nemá dostat do screenshotů, podpůrných zpráv nebo veřejných logů.

## Opakování a hranice transakcí

Confirm používá UPDATE podmíněný dosud prázdným claimed_at. Druhé potvrzení, i z jiného účtu, nemůže přepsat dříve potvrzeného vlastníka. Přímý claim_code je nižší helper a neověřuje pairing_id; endpoint proto používá confirm_code. Vykonané kontroly jsou postupné, nikoli stresový test souběhu PostgreSQL.

Poll používá DELETE RETURNING pro odpovídající hash, device_id a potvrzený řádek. **Smazání se commitne před vydáním tokenu.** Teprve potom následuje ověření účtu, odvolání starého přístupu, podpis a registrace nového. Chyba v této druhé části kód nevrátí; další poll už nemá co vyzvednout. Stejná hranice je ve starší cestě pair. Dokumentační nosič doložil smazání při následné chybě podpisové náhrady; nevytvářel skutečný token. Také ztracená odpověď po úspěšném vydání není opakováním stejného kódu obnovitelná. Pro obnovu párování je třeba vyžádat nový kód a projít potvrzení znovu.

Confirm commitne přiřazení před konečnou kontrolou expirace a prošlý nalezený řádek potom smaže druhým commitem. Poll a stará spotřeba rovněž kontrolují expiraci až po commitnutém smazání. Tyto postupy neznamenají platný přístup po expiraci, ale jsou důležité pro interpretaci DB účinků a chyb.

## Omezení pokusů a chyby

| Operace | Uživatelský JWT | Limit podle zdrojového middleware |
|---|---|---|
| pair-init | ne | 6 / 10 minut / IP |
| pair-lookup | ano | 5 / 15 minut / IP |
| pair-confirm | ano | 5 / 15 minut / IP |
| pair-poll | ne | 90 / 5 minut / IP |
| starší pair-code | ano | 10 / minutu / IP |
| starší pair | ne | 5 / 15 minut / IP |

Lookup a confirm navíc sdílejí limit 10 pokusů za 15 minut na uživatele. Jeden běžný průchod spotřebuje dva, chybný lookup jeden. IP počitadla jsou oddělená. Limiter je v paměti procesu: při více workerech není automaticky společným globálním limitem. Hodnoty byly ověřeny ze zdroje; dokumentační nosič nekonal závislosti FastAPI ani skutečné kvóty.

Doménově neplatné kódy obvykle končí 400 s invalid_code; důvody se klientovi nerozepisují na neexistenci/expiraci/jiného vlastníka. Neplatné tělo je 422, překročení limitu 429. Pending je úspěšná odpověď 202 s {"status":"pending"}, ne chyba ani hotový token.

Ověřená výjimka: PairConfirmRequest přijímá i ne-ASCII pairing_id, například č. compare_digest nad dvěma stringy jej odmítne TypeError, kterou handler neobsluhuje. To je doložený rozdíl mezi validačním kontraktem a prováděnou funkcí (FIND-D3-588); nebyl simulován skutečný HTTP server ani jeho finální chybová odpověď. Klientem řádně přenesené pairing_id z lookup je hex a tuto větev nevyvolává.

## Starší kompatibilní cesta a vývoj

Starší pair-code vydává přihlášenému účtu kód na 600 sekund, uložený s device_id legacy-app. Nepotvrzené kódy téhož uživatele předtím ruší. Hodinky ho v pair vymění za přístup a dodají své device_id/model. Tento kód před výměnou není svázaný s konkrétní instalací; oba směry jsou však v databázových podmínkách oddělené a nelze je vzájemně spotřebovat.

Git dokládá starší párování v 8f6eb1ba a nové otočené párování v c103cb56 dne 27. srpna 2026. Migrace 0077 při upgrade i downgrade maže dosavadní párovací kódy a mění strukturu pro device_id/model/claimed_at a volitelného uživatele. Nejde o pokyn tuto migraci znovu spouštět. Aktuální schéma nasazení a verze jsou v [evidenci vydání](../zmeny/vydani.md). Dřívější návrh pair-claim není platný veřejný postup; současný průchod odděluje lookup a confirm.

## Rozsah doložení

Výklad zahrnuje celou službu párování, příslušnou ORM definici, migraci, šest párovacích operací a jejich schémata; 37 nových významových karet. Bylo provedeno 114/114 izolovaných kontrol původních definic nad SQLite v paměti se syntetickými účty. Patří sem normalizace, časy, oddělení směrů, nezapisující lookup, opakované potvrzení, správná identita při poll, jednorázová spotřeba, kolize a chyby po smazání. SQL pro PostgreSQL bylo jen přeloženo, nikoli vykonáno.

Autentizace, limiter, podpis a tokenová persistence byly výslovné náhrady; nebyla ověřena jejich plná integrace. Původní handlery staré cesty create_pair_code a pair_device byly přečteny, samostatně nebyly v tomto nosiči volány; jejich služba spotřeby a společný tokenový helper ano. První dva pokusy selhaly kvůli nosiči (interní socketpair Windows asyncio a doba platnosti náhradního importu); záznamy zůstávají v pracovní evidenci. Do součtů se započítává jen konečných 114 úspěšných kontrol. Aplikace, hodinky, data ani konfigurace se neměnily.

[Klient v hodinkách](garmin-parovani-klient.md) token po poll nejprve odloží k výslovnému potvrzení člověkem. Serverové vydání tokenu samo neaktivuje jwt_token v hodinkách. Klientský unpair ukládá kód odpovědi a nepoužívá odpovědní revoked boolean jako doklad odvolání.
