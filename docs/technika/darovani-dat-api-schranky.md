# Darování dat: serverové rozhraní schránky a dobrovolného kontaktu

[Uživatelský průchod](../uzivatel/darovani-dat.md) · [Serverová příprava](darovani-dat-backend.md) · [Datové modely](../reference/backend/darovani-dat-modely.md) · [API schémata](../reference/backend/darovani-dat-schemata.md) · [Handlery](../reference/backend/darovani-dat-api.md) · [Migrace 0106](../reference/backend/darovani-dat-migrace0106.md)

Server nově rozlišuje přípravu balíčku, jeho předání přijímací schránce a pozdější vyzvednutí výzkumníkem. Zároveň může po samostatné dobrovolné volbě připojit kontaktní e-mail nebo společné označení serverové domácnosti. Tyto možnosti nemění výpočet dávky ani význam původního zdravotního záznamu. E-mail a propojení domácnosti rozšiřují identifikovatelnost předaných dat.

Tato kapitola popisuje současný zdroj navazující na revizi 0105. Schránková změna je doložená commitem a314d299 z 25. října 2026 ve 13:15:07 +01:00 a druhá vlna pásem a výchozího intervalu commitem 0d07488d ve 14:09:01 +01:00. Při nezávislém přezkumu se všechny čtyři primární soubory shodovaly s HEAD; nejde tím o nový doklad nasazení. Poslední datované sestavení, nasazení a instalaci určuje [jediná matice vydání](../zmeny/vydani.md). Přítomnost handleru, nastavená adresa ani odpověď schránky nejsou doklad výzkumného importu či provedení odvolání.

## Co musí klient rozlišit

| Událost | Co znamená | Co ještě nepotvrzuje |
|---|---|---|
| Vytvoření balíčku přijato, HTTP 202 | Vznikl záznam a byla naplánována stavba. | Hotové bajty, odeslání nebo vyzvednutí. |
| Balíček je `ready` | Místní služba jej připravila. | Dostupnou schránku nebo příjem výzkumníkem. |
| Odeslání vrátí `sent` | Služba eviduje přijetí schránkou a zapsala `sent_at`. | Vyzvednutí, import, výzkumný výsledek ani dokončený lokální úklid. |
| Odeslání vrátí `already_sent` | Existuje dřívější místní evidence. | Nový síťový PUT, aktuální dostupnost schránky či opakovaný import. |
| Výmaz ve schránce vrátí `not_found` | Služba interpretuje HTTP 404 jako nenalezený objekt. | Příčinu odpovědi ani nezávislé ověření fyzické absence všech kopií. |
| Odvolání přijato schránkou | Je evidované předání odvolací zprávy. | Její pozdější přečtení a provedení ve výzkumné databázi. |

Stavové časy se neslévají: `created_at`, `ready_at`, `downloaded_at`, `sent_at` a `deleted_at` popisují různé kroky. Neznámý čas zůstává `null`. Zdravotní datum v posunutém balíčku je jiná veličina.

## Rozhraní a dosažení

Všechny následující cesty mají prefix `/api/v1/donation` a vyžadují přihlášeného aktivního uživatele. Vlastníka určuje přihlašovací dependency, nikoli klientem zaslané `user_id`. Cizí nebo neexistující balíček má stejnou 404. Dokumenty nemají feature gate, ale stále vyžadují přihlášení.

| Cesta | Vstup | Úspěšný výsledek | Důležitá omezení |
|---|---|---|---|
| `PUT /settings` | Povinné `categories`, `interval_days` s default 1 a tři nepovinné kontaktní volby. | `DonationSettingsOut` po commitu nastavení. | Není to kontakt-only PATCH; při vynechání intervalu se použije 1. |
| `POST /packages/{package_id}/send` | ID vlastního datového balíčku, bez těla. | `DonationSendOut`, `sent` nebo `already_sent`. | Limit 10 pokusů za 3 600 s na účet; nepřipravuje nový balíček. |
| `POST /revocation/send` | Bez těla, již odvolaná identita. | Souhrn odvolací zprávy a tří čítačů mazání. | Limit 5 pokusů za 3 600 s; nenahrazuje první potvrzené `POST /revoke`. |
| `GET /documents?lang=…` | Nepovinný jazyk do 16 znaků. | Dokumenty se stavem a skutečně vráceným jazykem. | Podporuje cs/en/sk s fallbackem cs; nepoužívá automaticky Accept-Language. |

Limity jsou vlastní technické provozní hodnoty. Konkrétní limiter používá paměť jednoho procesu a restart jej vynuluje; nejde o změřenou distribuovanou kvótu. Při odeslání je kontrola vlastnictví před limitem, obě stojí před send `try`. Nové deklarace jsou doložené zdrojem. Původní uložené OpenAPI se tímto přezkumem nespouští ani nepřepisuje.

## Kontakt, domácnost a přesné vymazání adresy

`contact_opt_in` a `share_household` jsou dvě samostatné volby. Databázový default obou je false. Hlavní souhlas s darováním je další oddělená podmínka. Zapnutí kontaktu bez neprázdné uložené adresy samo nevytvoří kontakt v balíčku. Sdílení domácnosti nevkládá automaticky e-mail.

| Předaný stav do uložení | Výsledek pro současný e-mail |
|---|---|
| Výsledný `contact_opt_in=false` | Služba adresu nastaví na `None`. |
| Výsledný opt-in true a neprázdná validní adresa | Uloží oříznutou adresu. |
| Výsledný opt-in true a prázdný řetězec, včetně samotných mezer | Adresu vymaže na `None`. |
| Výsledný opt-in true a vynechaný e-mail nebo JSON `null` | Dřívější adresu ponechá. |
| Neposlané nebo `null` booleovské volby | Příslušnou předchozí volbu ponechá. |

Router nečte `model_fields_set`, takže vynechaný e-mail a explicitní `null` předá shodně jako `None`. Při vypínání je vhodné neposílat současně neplatný e-mail: pokud jej klient odešle, vstupní validace může požadavek odmítnout ještě před handlerem. Výše uvedený výmaz je službový výsledek přijatého požadavku, nikoli obejití vstupní validace.

Změna voleb se použije až při dalším sestavování. Neodstraňuje kontakt ani společné označení z dříve připraveného nebo doručeného souboru. `meta.json.contact.email` vzniká jen pro připojenou adresu, `manifest.json.household_id` jen pro zapnuté sdílení a úspěšně získaný údaj. Jinak klíč chybí; neexportuje se jako prázdná adresa či falešná nula.

Pomocná tabulka `donation_server` má aplikačně používaný řádek `id=1`. Služba vytváří jeho označení náhodně pomocí `secrets.token_hex(16)`, bez odvození z IP či hostname. Tabulka nemá CHECK na jediný řádek. Stejný identifikátor mohou sdílet všichni opt-in dárci na tomtéž serveru; není to nezávisle ověřené příbuzenství. Při neúspěchu vytvoření může balíček vzniknout bez tohoto klíče.

<a id="calc-f9s-email-input"></a>
## Vlastní technické pravidlo ověření e-mailu

`CALC-F9S-EMAIL-INPUT` je vlastní vstupní kontrola, bez klinického nebo právního významu. Pole je `Optional[str]`, default `None`, se vstupním stropem 320 znaků. Po základní validaci `_over_email` provede strip, propustí `None` a prázdný řetězec a jinak vyžaduje nejvýše 254 znaků a jednoduchý tvar `^[^@\s]+@[^@\s]+\.[^@\s]+$`.

Taková kontrola není úplná RFC validace a neověřuje existenci schránky ani oprávnění ji použít. Například příliš dlouhá místní část může základním regexem projít. Písmena se nepřevádějí na malá. Strop pole se uplatní před běžným after validátorem, takže libovolně dlouhé mezery kolem krátké adresy nejsou dovoleny. Výchozí vynechané hodnoty se bez `validate_default` standardně znovu nevalidují. Použití Field omezení a validátorů popisují [oficiální Pydantic 2.6 Fields](https://pydantic.dev/docs/validation/2.6/concepts/fields/) a [Validators](https://pydantic.dev/docs/validation/2.6/concepts/validators/). Konkrétní chování `None`, vymazání a opt-in je navíc dáno vlastní službou GlucoBite.

Syntetická adresa `kontakt@example.invalid` slouží jen k vysvětlení. Nebyl s ní proveden request ani odeslán e-mail. Přesné ručně odvozené příklady a rozsah kontroly patří do [evidence dokumentace](../vyvoj/overeni-dokumentace.md).

## Výchozí interval a jednorázová pásma

Současný API vstup i výstup používá při vynechání interval 1 den. ORM má rovněž klientský default 1 a nejnovější služba při chybějícím nastavení explicitně vloží/vrátí 1. Databázový server_default je od migrace 0109 (RUN8 B8, 5. 11. 2026) také 1, dřív 7 z migrace 0105; stávající řádky migrace nemění. Existující intervaly 7 nebo 30 se automaticky nepřepisují a povolená množina 1/7/30 se nezměnila. Nový default není slib denního doručení všech dřívějších dárců. Migrace 0106 intervalový default nemění.

Darovací identita nově uchovává dvě nullable textová pásma, JSON důvodů a čas zmrazení. Služba je může vyplnit při zapnutí nebo starší identitě před stavbou. Výpočtová reference je první dostupný neodstraněný den CGM v UTC a jinak aktuální UTC den; není to posunuté datum balíčku. Jakmile je bands_frozen_at nenull, běžná cesta ponechá i uložené neznámé pásmo s důvodem. Pozdější doplnění profilu tedy neznamená automatický přepočet téže identity. Preview pouze čte již zmrazené hodnoty a samo tento stav nevytváří.

Jde o vlastní projektové výzkumné pravidlo, jehož podrobný callee vlastní samostatná oblast. Pole samo nekontroluje slovník, klinickou přijatelnost ani věk uživatele a nemá DB immutable trigger. Nové sloupce darovací identity nejsou datum narození; tato věta se netýká celého profilu/DB. Schéma navíc přidává nullable sex/pregnancy_status do profilu bez enum CHECK, nikoli nový klinický výpočet.

## Odeslání a jeho částečné výsledky

Nové datové odeslání vyžaduje vlastní datový balíček ve stavu ready s názvem a bajty, nastavenou schránku, serverové i uživatelské zapnutí, platný souhlas a aktivní čitelnou identitu. `already_sent` je zvláštní dřívější větev: vrací uloženou evidenci ještě před novým posouzením těchto bran. Znovu nevytváří data.

Příprava souboru, přijetí schránkou, databázové commity a diskový úklid nejsou jedna transakce. Služba před sítí commitne, potom provede PUT a po přijetí zapíše sent. Teprve nakonec žádá smazání místního balíčku a náhledu. Výsledek souborového mazání je bool, který tato odesílací větev nekontroluje. Úspěšná odpověď proto nepotvrzuje, že už na místním disku nezůstaly žádné bajty.

Po přijetí schránkou může selhat síťová odpověď nebo následující SQL zápis. Telefon pak nemá potvrzený výsledek, i když vzdálená kopie existuje. Retry používá stejný odvozený objektový klíč a odpověď 409 s kódem `exists` se bere jako úspěch; sám tento backend v takové odpovědi nově neporovnává obsah objektu.

Zdrojový limit schránkového souboru je 26 214 400 bajtů a timeout 30 s, výchozí URL je prázdná. Skutečná konfigurace zde nebyla čtená. Soubor se načte celý do paměti před kontrolou délky. Při překročení vznikne 413 `package_too_large`; nejde o streamovací limit nebo garanci celkové paměti procesu. Chybějící URL vede na `dropbox_not_configured`, nepřipravený stav na `package_not_ready`, chybějící souhlas a vypnutí mají vlastní důvody.

`OdeslaniChyba` používá `AppError.DONATION_SEND_FAILED`, jehož JSON kód je `donation_send_failed`, se službovým HTTP statusem, zprávou a důvodem. Neočekávaná chyba vede přes rollback na 502/`nevime`. Toto je routerová smlouva; konečnou JSON obálku vytváří společný aplikační handler popsaný v [API](../api/darovani-dat.md). Chyba 429 z limiteru nebo 404 vlastnictví mají samostatnou větev. Žádná z těchto chyb automaticky nevrátí už dokončené vzdálené předání.

`package_preview` a `package_download` nadále vyžadují ready. Záznam sent proto odmítnou 410 i tehdy, když místní úklid souboru selhal. Běžné `DELETE /packages/{id}` se týká lokálního souboru a záznamu; schránkový DELETE ani odvolání souhlasu neprovádí. Sent záznam se jím automaticky nepřepne na deleted.

## Odvolání, mazání schránky a pozdější výzkum

Nejprve proběhne původní potvrzené `POST /revoke`, které odvolává souhlas a identitu. Nový `/revocation/send` pak odesílá odvolací zprávu a zkouší vzdálené mazání. Aktivní identita vede na `not_revoked`; endpoint ji sám potichu neodvolá. Ruční cesta je dostupná i při globálním vypnutí, ale stále potřebuje schránku a pro vytvoření nové odvolací zprávy také použitelné podklady a příjemce.

Mazání datových objektů a odeslání odvolací zprávy mají oddělené výsledky. Tři čítače `drops_deleted`, `drops_not_found`, `drops_failed` jsou počty právě zkoušených akcí. Stav not_found může být důsledek dřívějšího výmazu nebo vyzvednutí; nerozhoduje mezi nimi. Část mazání může být hotová a commitnutá před pozdější chybou uploadu odvolání.

Výzkumník musí předanou odvolací zprávu vyzvednout a zpracovat vlastním postupem. Přijetí schránkou není výmazem výzkumné DB a z naučeného výsledku nelze ze samotné odpovědi API odvodit konkrétní způsob zpětného odstranění. Žádný výzkumný nebo právní účinek se zde neprohlašuje za dokončený bez vlastního dokladu.

## Dokumenty a provozní schéma

Dokumentový endpoint vrací zdrojové texty s `draft`, `approved` nebo `unavailable`. Helper vyžaduje neprázdnou verzi a dokumenty, neprázdná id/title/body a jedinečná ID. Tato kontrola není právní revize. Hodnota approved v JSON sama nedokládá schválení advokátem. Texty verze 0.3.0-2026-11-13 (RUN10 13. 11. 2026) jsou bez označení NÁVRH a bez zástupných „[doplní se]“. Backendy do 1.56.6 včetně je vedly ve stavu `draft`; backend 1.56.7 (`7507213ed`), backend 1.56.9, 1.56.10 i nasazený backend 1.56.11 (8. 12. 2026) vedou tytéž texty se stejnou verzí ve stavu `approved`. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Aplikace stav nezobrazuje jako pruh. Nepřítomný nebo nepoužitelný jazyk může přejít na češtinu; vrácené `lang` popisuje skutečný obsah, ne nutně jazyk telefonu. Text je Markdown, jeho vykreslení vlastní mobil.

Současná migrace 0106 přidává až 11 sloupců a pomocnou tabulku. Při chybějících předchozích tabulkách může příslušné změny přeskočit; již existující sloupec neopravuje na správný typ. Downgrade odstraňuje kontaktní volby, demografické sloupce a evidenci odeslání, nevysílá odvolání ani nevrací předchozí stav schránky. [Všechny čtyři migrační funkce a DDL větve](../reference/backend/darovani-dat-migrace0106.md) mají samostatný popis. Tato kapitola není pokyn migraci spustit.

## Pokrytí a ověření

Celé čtyři současné primární soubory mají 801 řádků a jediný nový pasivní AST 45 pojmenovaných jednotek. Zachovává se 31 původních identit, přibývá 14 místních návrhů. Devět starších těl se změnilo, 22 zůstalo textově shodných; i u nich byly zvlášť posouzené nové callee, stav sent a význam odpovědí. Datový slovník má 159 polí: 119 přijatých znovu ověřených a 40 nových s individuálními osmicemi. Vedle nich stojí šest mapovacích deklarací, čtyři vazby validátorů, 23 konstant a dva sekundární výrazy; nejsou dalšími primárními funkcemi.

Nové kontrakty chování byly stanoveny před sepsáním výkladu. Zdrojové testy se zde neimportovaly ani nespouštěly; nebyl request, DB, migrace, šifrování, schránka ani darovaný balíček. Historie patří do pracovní evidence, poslední doložený provozní stav do [matice vydání](../zmeny/vydani.md). [Individuální pole a vazby](../reference/backend/darovani-dat-schranka-pole.md) doplňují reference jednotlivých modelů a handlerů.
