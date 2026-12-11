# Odeslání darovaného balíčku, odvolání a dokumenty

[Darování pro uživatele](../uzivatel/darovani-dat.md) · [Výroba balíčků](darovani-dat-balicky.md) · [Formát a šifrování](darovani-dat-format.md) · [Všech 21 deklarací](../reference/backend/darovani-schranka-a-dokumenty.md)

Tato kapitola popisuje odesílací část nové schránkové větve. Telefon komunikuje s přihlášeným backendem; backend pak předává připravený soubor samostatné přijímací službě. Výroba balíčku, přijetí schránkou a převzetí výzkumníkem jsou různé události. Stav `sent` v této cestě dokládá odpověď přijímací služby, sám neprokazuje vyzvednutí, dešifrování nebo import dat.

Podkladem jsou celé zdroje `backend/services/donation_schranka.py` a `backend/services/donation/dokumenty.py`. Dokumentovaný zdrojový stav není potvrzením nasazení; konkrétní vydání, aktivaci a instalaci odlišuje [matice vydání](../zmeny/vydani.md). Při dokumentování nebyl použit skutečný účet, schránka, databáze, tajemství ani síťový přenos aplikace.

## Hranice jednotlivých vrstev

| Vrstva | Co udělá | Co její výsledek sám nedokládá |
|---|---|---|
| Výroba balíčku | Připraví soubor v odchozí složce podle vlastních souhlasových a datových pravidel. | Odeslání ze serveru. |
| `odesli_balicek` | Projde podmínkami pro nový datový přenos, pošle soubor a zaznamená odpověď. | Převzetí výzkumníkem nebo úplné odstranění místního souboru. |
| `_over_prijemce` (od RUN9) | Bez platného veřejného klíče příjemce vyhodí 409 a nic neodejde. | Že klíč patří skutečnému příjemci nebo že schránka balíček přijme. |
| Přijímací služba | Zpracuje vlastní PUT/DELETE a uchovává objekty podle svého protokolu. | Sama odpověď o existenci objektu není porovnáním celého jeho obsahu. |
| Výzkumné vyzvednutí a importer | Mají oddělené přístupy, validace a evidenci přijatých dat. | Jejich dokončení se z tohoto backendového `sent_at` neodvozuje. |
| Odvolání | Zkusí smazat nevyzvednuté objekty a předat odvolací zprávu. | Smazání již převzatých výzkumných kopií bez dalšího zpracování odvolání. |

Vlastní odesílací modul není výrobcem šifrovaného obsahu. Čte soubor připravený exportérem a sám neprovádí jeho dešifrování nebo úplnou validaci šifrované obálky. Přijímací strana má rovněž vlastní hranice; přijetí objektu nelze zaměnit za klinickou, právní či výzkumnou validaci jeho obsahu.

## Datové odeslání po jednotlivých krocích

1. Služba načte `DonationPackage` a zkontroluje vlastníka. Nenalezený nebo cizí balíček vrací řízené odmítnutí 404. Router navíc používá vlastní kontrolu a omezení počtu pokusů.
2. Pokud už jde o datový balíček ve stavu `sent` s nenulovým `sent_at`, vrátí `already_sent` se zachovaným časem. Tato větev už znovu neprochází následujícími kontrolami a nevytváří nový upload.
3. Pro nový upload vyžaduje `kind=data`, stav `ready` a název souboru. Potom ověří nastavenou schránku, globální zapnutí darování, uživatelské zapnutí, souhlas, dostupnou identitu a její aktivní stav.
4. Přečte připravený soubor. Chybějící soubor znamená `package_not_ready`. Počet bytů přísně nad konfigurovaným limitem znamená `package_too_large`; přesná rovnost s limitem ještě projde.
5. Odvodí objektový klíč a otisk mazacího tokenu. Zachytí také jméno místního souboru a před sítí provede DB commit.
6. Odešle PUT na `/v1/drop/{klíč}` s obsahem `application/octet-stream` a hlavičkou `x-gb-delete-hash`.
7. Za přijetí považuje HTTP 201 nebo HTTP 409, jestliže vybraný kód odpovědi přesně zní `exists`. V druhém případě sám neověří shodu uloženého obsahu s právě odesílanými byty.
8. Po takto přijatém výsledku nastaví balíčku `status=sent`, `sent_at` na nynější UTC a vymaže `send_error`. Provede další commit. Potom zkusí smazat místní soubor a příslušný náhled; návratové bool výsledky těchto dvou výmazů nevyhodnotí.

```mermaid
flowchart TD
    A[Vlastní datový balíček] --> B{Sent a čas odeslání?}
    B -->|ano| C[already_sent bez nového PUT]
    B -->|ne| D[Ready, soubor a nové preflight kontroly]
    D --> E[Přečtení souboru a mez velikosti]
    E --> F[Commit před sítí]
    F --> G[PUT do přijímací služby]
    G -->|201 nebo 409 exists| H[Sent a UTC čas, další commit]
    H --> I[Pokus o místní výmaz souboru a náhledu]
    G -->|řízená chyba| J[Rollback a pokus uložit send_error]
    J --> K[Chybu zpracuje API nebo automat]
```

Mezi kontrolou podmínek, síťovým čekáním a pozdějším zápisem `sent` není jedna společná transakce. Po síti se znovu nekontroluje souhlas, aktivita identity nebo současný stav balíčku. Podmíněný překryv s odvoláním nebo výmazem je proto třeba odlišit od obyčejného opakování téhož požadavku. Dokumentace tím netvrdí skutečný incident ani konkrétní pořadí produkčních požadavků.

Projektová továrna session má `expire_on_commit=False`. Opakované `db.get` tedy nelze bez dalšího nazývat vynuceným obnovením řádku. [Kontrakt SQLAlchemy `Session.get`](https://docs.sqlalchemy.org/en/20/orm/session_api.html#sqlalchemy.orm.Session.get) připouští vrácení z identity mapy bez nového SELECT; parametr `populate_existing` by znamenal jiný způsob načtení. Odesílací funkce jej zde nepoužívá.

## Technická karta odvozených klíčů

<a id="calc-donation-dropbox-derivation"></a>

**ID:** CALC-DONATION-DROPBOX-DERIVATION. **Zařazení:** technický protokol, žádný nový klinický nebo kryptografický algoritmus. **Implementace:** `klic_objektu`, `mazaci_token`, `otisk_tokenu`.

Vstupem je tajný HMAC klíč identity a textové `donation_id`. Výstupy mají tuto přesnou podobu:

| Údaj | Přesná tvorba | Použití |
|---|---|---|
| Objektový klíč | HMAC-SHA256 nad UTF-8 `gb-drop-key:` + donation_id, prvních 32 hex znaků. | Cesta datového nebo odvolacího objektu. |
| Mazací token | HMAC-SHA256 nad UTF-8 `gb-drop-delete:` + donation_id, celých 64 hex znaků. | Tajná hlavička pozdějšího DELETE dat. |
| Otisk tokenu | SHA-256 nad UTF-8 textem `token.lower()`, celých 64 hex znaků. | Hlavička při prvním PUT dat; skutečný token se v ní neposílá. |

Otisk se počítá z textové hex reprezentace, nikoli ze syrových bytů předchozího digestu. Dva různé prefixy oddělují účel odvození. Stejný klíč identity a stejné donation_id dovolují znovu odvodit stejný objektový klíč a mazací token. Výběr prefixů a zkrácení objektového klíče jsou vlastní rozhodnutí projektu; obecný [HMAC, RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) není důkazem anonymity celé schránky.

V tomto modulu se odvozený klíč ani token nepřiřazují databázovým polím. Přesto nelze tvrdit, že celá cesta nemá vazbu na uživatele: provozní logy backendu obsahují `user_id` a `package_id`, vnější komunikace má další provozní kontext a obsah balíčku řeší jiná vrstva. Žádné skutečné klíče nebo tokeny nebyly kvůli dokumentaci načteny.

### Logování přenosové adresy

Vlastní logy modulu nepředstavují veškeré logování přenosu. [HTTPX 0.27.0](https://github.com/encode/httpx/blob/0.27.0/httpx/_client.py) po získání odpovědi předává do INFO logu adresu požadavku včetně objektového klíče. Tento konkrétní řádek není důkazem logu každého síťového pokusu, který selhal dříve, než se vrátila odpověď. Projektové nastavení root loggeru INFO tuto větev samo nepotlačuje. Mazací token v hlavičce tento konkrétní log neuvádí. Otevřená podmínka K-F9S-2 se řeší před nastavením adresy schránky; nový doklad nasazení ji neuzavírá. Jde o zdrojově doloženou možnost, nikoli zjištěný produkční únik (FIND-D3-844).


## Technická karta stavů, chyb a opakování

<a id="calc-donation-dropbox-transitions"></a>

**ID:** CALC-DONATION-DROPBOX-TRANSITIONS. **Vstupy:** druh a stav balíčku, souhlasové a konfigurační podmínky, soubor, odpověď schránky a předchozí `send_error`. **Výstup:** návratový stav, řízená chyba a dílčí místní/síťové účinky. **Zařazení:** vlastní stavový kontrakt; bez klinické jednotky nebo validace.

| Situace | Současný výsledek |
|---|---|
| Schránka nemá přijatelnou adresu | Řízený `dropbox_not_configured`; datový přenos se neprovede. |
| Pro nový datový přenos je vypnutý globální nebo osobní přepínač, chybí souhlas či aktivní identita | Konkrétní preflight důvod; nejde o obecný důkaz všech dřívějších přenosů. |
| HTTPX vyhodí `HTTPError` uvnitř chráněné síťové části | `dropbox_unreachable`; odvozená zpráva obsahuje typ chyby, ne celý její text s adresou. |
| Odpověď je 201 | Přijetí tímto helperem bez kontroly těla odpovědi. |
| Odpověď je 409 a kód `exists` | Stejný úspěšný návrat; obsah již existujícího objektu se zde neporovná. |
| Jiný status | `dropbox_rejected`, případně s krátkým kódem schránky. |
| Selže zápis chybového stavu | Pouze log typu chyby; příčina nemusí zůstat uložená v `send_error`. |
| PUT uspěl, pozdější DB commit selže | Účinek vnější schránky se tím automaticky nevrací. |
| `sent` je commitnutý, místní soubor nejde smazat | Návratový bool výmazu se ignoruje; samotný `sent` úplný výmaz nedokládá. |

Kód schránky se čte z `error.code`, jen pokud splní použitý regex. Jinak vznikne `server_error` pro statusy od 500 nebo `http_N` pro ostatní statusy. `kod_pro_zapis` při suffixu skládá `reason_code:kod_schranky` a ořízne text na 48 znaků; `_zapis_chybu` ukládaný text ořízne znovu.

Zachycení `HTTPError` není obecným zachycením každé HTTPX nebo Python výjimky. Například `InvalidURL` je v [oficiální hierarchii HTTPX](https://www.python-httpx.org/exceptions/) oddělená větev. Router má nad odesílací službou další obecný handler a takovou chybu může vrátit jako obecné odmítnutí s důvodem `nevime`. Totéž nelze automaticky připsat každému vnitřnímu helperu.

Klient používá časový limit z konfigurace a automaticky nesleduje redirecty. Numerický [HTTPX timeout](https://www.python-httpx.org/advanced/timeouts/) se vztahuje k síťovým fázím a čekání na data; není jedním pevným stropem délky celé smyčky, všech DELETE a následných DB kroků. Tato kapitola žádný požadavek kvůli ověření nevyslala.

<a id="fail-closed-bez-klice"></a>
## Fail-closed bez veřejného klíče (RUN9)

Od commitu `e93022954` (RUN9-DAR-FAILCLOSED) volá odesílací služba kontrolu `_over_prijemce`. Ta se ptá na dostupnost serveru: bez platného veřejného klíče příjemce (prázdný registr i prázdné `DONATION_RECIPIENTS`, neplatný klíč, otisk nebo formát, chybějící knihovna `pyrage`) vyhodí chybu 409 s kódem `no_recipients`, `recipients_invalid` nebo `encryption_unavailable`. Platí to i se zapnutým `DONATION_ENABLED`, s vyplněnou `DONATION_DROPBOX_URL` a pro starší balíček, který už leží v odchozí složce.

Ruční odeslání (`odesli_balicek`) volá kontrolu po načtení balíčku a po kontrole schránky a přepínače, ale před čtením nastavení dárce, souhlasu a identity a před jakýmkoli HTTP. Docstring i changelog 1.55.0 říkají „před HTTP i DB“; jedno čtení balíčku z databáze ale proběhne dřív (nález `FIND-D3-1000`). Automat (`odesli_cekajici`) kontroluje před otevřením session, takže bez klíče neproběhne ani dotaz do databáze, ani HTTP; do logu zapíše jen `donation_dropbox.auto_skip_server` s kódem důvodu.

Ruční odvolání (`odesli_odvolani`) kontrolu záměrně nevolá, aby smazání dřív odeslaných dat šlo i po odebrání klíče. Bez příjemců ale nevznikne nová odvolací zpráva. Automat bez klíče vynechá i čekající odvolací zprávy; další pokus o jejich odeslání pak spustí až ruční odvolání (nález `FIND-D3-1001`).

Fáze 2 (`376cadb03`): výchozí registr `backend/contracts/donation/recipients.json` obsahuje jednoho aktivního příjemce s označením `hlavni` (veřejný klíč age s otiskem; soukromý klíč v repozitáři není a test to hlídá). Podle zápisu `10e1a847c` záložní druhý klíč zatím chybí.

**Stav:** obojí je ve zdroji backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle `EVIDENCE-NASAZENI-SERVER.md`). Že je darování v produkci zapnuté, uvádí jen `CHANGELOG-BACKEND.md` u verze 1.55.0 („darování zapnuto“) a u 1.55.1 („darování dál `ok`“). `.env` ani server nebyly čteny, takže skutečné nastavení tím doložené není. Podle `docs/BACKLOG.md` (rozhodnutí 10. 11. 2026) darování v nasazení 1.55.0 zůstalo. Právní texty souhlasu s darováním dat majitel 25. 11. 2026 potvrdil jako dořešené. Ve zdroji jsou souhlasy `data_donation` ve verzi 7 a samostatný `data_donation_cycle` ve verzi 6 bez označení návrhu (`backend/consent_texts.json`, commit `4d7f4258e`). Tři dokumenty k darování (souhlas, informace o zpracování osobních údajů, odvolání a vaše práva) mají v `backend/contracts/donation/texts/` verzi `0.3.0-2026-11-13` v češtině, angličtině a slovenštině a aplikace je podle `dokumenty.py` ukazuje bez označení návrhu (commit `f3c66a4dc`); technické pole `status` těchto dokumentů mělo ve zdroji hodnotu `draft`. Oboje obsahuje i backend 1.56.6 (`a2f4d1a74`, nasazen 25. 11. 2026), stejně jako předtím nasazený 1.56.5 (`9322a5967`). Backend 1.56.7 (commit `7507213ed`, nasazen 2. 12. 2026) vede tytéž tři dokumenty ve stavu `approved` a stejně je vrací backend 1.56.9, 1.56.10 i nasazený backend 1.56.11 (8. 12. 2026). Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Texty ani verze `0.3.0-2026-11-13` se tím nemění a souhlasy v `backend/consent_texts.json` také ne. V aplikaci tlačítko „Souhlasím a zapnout darování“ zapne darování jen se zaškrtnutými volbami „Souhlasím s textem výše.“ a „Je mi 18 let nebo víc a daruji jen svá vlastní data.“ a s načteným zněním souhlasu.

## Odvolání a částečné mazání

Ruční `odesli_odvolani` je dostupné i při globálně vypnutém darování. Stále potřebuje nastavenou schránku a nesmí najít právě aktivní identitu. To je konkrétní preflight; věta „odvolání vždy“ neznamená úspěch bez těchto podmínek.

Služba nejprve vybere poslední uživatelský balíček druhu revocation ve stavu ready nebo sent. Pokud žádný nenajde, zkusí jej vytvořit pro nejnovější neaktivní identitu. Výroba může skončit bez balíčku a s důvodem. Potom ještě před uploadem revokační zprávy prochází odeslané datové balíčky všech neaktivních identit tohoto uživatele a zkouší jejich DELETE.

Výsledky mají oddělený význam:

- `deleted`: schránka odpověděla 204 na mazací požadavek.
- `not_found`: schránka odpověděla 404 a helper tuto odpověď interpretuje jako nenalezený objekt. Neprovádí nezávislou kontrolu fyzické absence ani odstranění výzkumných kopií; objekt mohl například již projít další cestou zpracování.
- `failed`: v této cestě se nepodařilo potvrdit odstranění; patří sem také některé nečitelné identity nebo síťové neúspěchy.

Řádky s výsledkem jiným než failed mohou dostat místní stav `deleted_revoked`, důvod revoked a UTC čas smazání. Tyto změny se commitnou před následujícím uploadem odvolání. Pokud pak upload odvolací zprávy selže, předchozí DELETE a commit se nevrátí. Naopak návrat `already_sent` pro dříve odeslané odvolání přijde až po nových mazacích pokusech. V mazací fázi není po SELECT seznamu před jednotlivými DELETE výslovný commit nebo rollback; věta o ukončení transakce před PUT se tedy na veškerou síť této funkce nevztahuje.

```mermaid
flowchart TD
    A[Nastavená schránka a žádná aktivní identita] --> B[Vybrat nebo zkusit vytvořit odvolací balíček]
    B --> C[DELETE odeslaných dat neaktivních identit]
    C --> D[Sečíst deleted, not_found a failed]
    D --> E[Commit místních hotových výmazů]
    E --> F{Odvolací zpráva dostupná?}
    F -->|ne| G[Výsledek mazání a důvod bez zprávy]
    F -->|již sent| H[already_sent a výsledek mazání]
    F -->|ready a čitelná| I[PUT odvolání bez mazacího otisku]
    I -->|přijato| J[Commit sent, pokus o místní výmaz]
    I -->|chyba| K[Chyba nezruší dřívější výmazy]
```

Seznam mazání a vybraná odvolací zpráva nejsou stejnou množinou identit. Samotná služba proto nepředstavuje atomické „smazat všechny kopie všude“. Příjem a následné použití odvolání řeší výzkumník ve vlastních nástrojích; zvláštní vyzvedávací cesta musí doložit vlastní výsledek.

## Automat a význam jeho čítače

`odesli_cekajici` před DB končí nulou, pokud je globální darování vypnuté nebo není nastavená schránka. Od RUN9 končí nulou také bez platného veřejného klíče příjemce, rovněž před DB i HTTP ([fail-closed bez klíče](#fail-closed-bez-klice)). To se liší od ručního odvolání, které globální přepínač nevyžaduje. Pro datové balíčky používá osobní enabled, stav ready a dosud prázdné sent_at. Odvolací řádky vybírá odděleně. V obou sadách připouští jen chybějící send_error nebo konkrétní dočasné důvody: unreachable, rejected:quota_exceeded a rejected:server_error.

Výchozí `limit=3` omezuje každý ze dvou SELECTů zvlášť. Není společným stropem tří HTTP operací: jedna odvolací akce může zahrnout více DELETE. Duplicitní uživatele odvolání se před voláním odstraňují v zachovaném pořadí. Každá akce běží v nové session a její chyba dovoluje pokračovat další položkou.

Datový čítač se zvýší po každém úspěšném návratu odeslání, tedy i při případném `already_sent`. Odvolací čítač roste pouze pro návratový status `sent`. Celé číslo proto není nezávislým měřením nově uložených objektů nebo výzkumných importů.

Monitor nejprve zkouší výrobu způsobilých balíčků a teprve potom odesílání čekajících. První plánovaný pokus má odklad 20 minut od startu; po každé iteraci následuje spánek 3 600 sekund. Délka práce se do skutečných rozestupů přidává. Osobní interval a denní způsobilost rozhoduje jiná část služby; z názvu „automaticky každý den“ nelze vyvozovat přesný čas doručení ani aktuální hodnotu intervalu všech starších účtů.

## Technická karta dokumentů a jazykového fallbacku

<a id="calc-donation-documents-fallback"></a>

**ID:** CALC-DONATION-DOCUMENTS-FALLBACK. **Implementace:** `normalizuj_jazyk`, `_nacti`, `dokumenty`. **Vstup:** jazyk a veřejné JSON podklady v `backend/contracts/donation/texts`. **Výstup:** přijatý dokumentový balík, český fallback nebo unavailable. **Zařazení:** vlastní technické pravidlo, žádná právní nebo klinická validace.

Jazyk se ořízne, převede na malá písmena, podtržítko na pomlčku a ponechá se první subtag. Podporované jsou cs, en a sk; jiný nebo prázdný vstup vede na cs. `EN_us` tedy znamená en. Router navíc omezuje délku jazykového dotazu na 16 znaků před vstupem do helperu.

Načtený JSON musí být mapa se stavem draft nebo approved, neprázdnou řetězcovou version a neprázdným seznamem documents. Každý dokument vyžaduje řetězce id, title a body_markdown, které po trim nejsou prázdné. ID se porovnávají jako přesné původní řetězce; vrácené texty se tímto helperem netrimují a version se kontroluje jinak než body. Další klíče se do výsledného dokumentového objektu nepřebírají.

Požadovaný jazyk se zkouší první, cs druhý; když jde už o cs, podklad se nezkouší duplicitně. Chybný nebo chybějící podklad může přejít na český. Pokud neprojde žádný, výsledek obsahuje `status=unavailable`, `version=null`, prázdné documents a důvod `documents_unavailable`. Není to souhlas uživatele, datový export ani potvrzení právního schválení.

Řetězec approved vyjadřuje stav uložený v podkladu. Samotný loader neověřuje osobu schvalujícího nebo skutečně proběhlou právní revizi. Podklady verze 0.3.0-2026-11-13 (RUN10, 13. 11. 2026) jsou bez označení NÁVRH v názvech a textech; aplikace od RUN10 pruh návrhu nezobrazuje. Backendy do 1.56.6 včetně je vedly ve stavu draft, backend 1.56.7 (`7507213ed`), backend 1.56.9, 1.56.10 i nasazený backend 1.56.11 (8. 12. 2026) ve stavu approved; podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Rovněž neprovádí Markdown sanitizaci; způsob zobrazení vlastní mobilní stránka. Dokumentová API cesta používá přihlášení, ale nevyžaduje zapnuté datové darování.

## Co je doloženo

Popis zahrnuje každou vlastní deklaraci obou zdrojů, 23 sekundárních polí a dvě významné vnořené validační konstrukce. Existující výroba, souhlasy, odchozí úložiště a router jsou návaznosti, jejich funkce se zde znovu nepřičítají. Stavové příklady jsou analytická očekávání bez vykonání aplikace. Kontrola přijetí skutečného souboru, skutečného DELETE, restartu, účtu nebo produkční konfigurace tímto blokem neproběhla.
