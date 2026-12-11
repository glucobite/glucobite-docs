# Provoz přípravy darovacích balíčků

[Technický tok](../technika/darovani-dat-balicky.md) · [Datový formát](../technika/darovani-dat-format.md) · [API](../api/darovani-dat.md) · [Vydání](../zmeny/vydani.md)

Tato příručka slouží správci backendu. Popisuje podmínky a kontroly vyplývající z implementace, které má správce provést v odděleném testovacím prostředí. V dokumentačním běhu nebyl měněn server, spouštěna migrace, čteno skutečné prostředí ani vytvářen skutečný balíček. Uživatelský postup zapnutí a sdílení je v [příručce darování](../uzivatel/darovani-dat.md).

## Nejdříve určit platnou sestavu

Zdrojová rozšíření F9-S a F9-M přidávají schránku, dokumenty, kontakt, společné označení, údaje o dárci a formát 1.1.0. Počítají s rozšířením migračního stavu na 0106. Samotný commit, číslo verze ve zdroji nebo migrační soubor nejsou dokladem nasazení. Poslední datované doklady o sestavení, nasazení a instalaci telefonu zachovává [evidence vydání](../zmeny/vydani.md); příručka z nich neskládá nedoloženou jednotnou sestavu.

Před provozní změnou správce odděleně zaznamená verzi kontejneru, skutečný migrační head, verzi klienta, přijatelný schema fingerprint příjemce a schválený seznam veřejných příjemců. Zdrojový donation_enabled=False neříká, jak je nastavené skutečné nasazení. Vzor `.env.example` má od commitu `59f6a6623` (13. 11. 2026) darování zapnuté a vyplněnou adresu přijímací schránky projektu i kontakt správce ([konfigurace](../instalace/konfigurace-backendu.md#cfg-be-donation-enabled)); ani to o skutečném nasazení nic nedokládá. Kontrola schématu ani stažení živých souborů nebyly v této dokumentační práci provedeny. Migrace, zálohy a standardní aktualizace navazují na [backend darování](../technika/darovani-dat-backend.md).

<a id="konfigurace-a-ucinnost"></a>
## Konfigurace a účinnost

| Klíč | Zdrojový default a jednotka | Praktická vazba |
|---|---|---|
| `donation_enabled` | False | Serverová možnost nové přípravy; odvolání má samostatnou cestu i při vypnutí. |
| `donation_recipients` | Prázdný text | Neprázdná hodnota přebíjí soubor; položky label=age1… oddělené středníky. |
| `donation_recipients_file` | Prázdný text | Pak se použije projektový contracts/donation/recipients.json; jinak zvolený veřejný seznam. |
| `donation_dropbox_url` | Prázdný text | Samostatná adresa přijímací schránky; prázdná znamená bez této odesílací cesty. Syntakticky přijatá adresa není test dostupnosti. |
| `donation_outbox_dir` | Prázdný text | Pak sourozenec upload_dir, `donation_outbox`. Explicitní cestu kód nekontroluje proti vnoření do upload_dir. |
| `donation_max_packages_per_user` | 12 | Běžná rotace odstraňuje pouze označené stažené datové balíčky; jde o měkký limit. |
| `donation_max_package_bytes` | 25 000 000 B | Kontrola hotových šifrovaných bajtů, po alokaci. |
| `donation_max_uncompressed_bytes` | 200 000 000 B | Součet nekomprimovaných členů, před ZIP/age. |
| `donation_outbox_max_total_bytes` | 2 000 000 000 B | Kontrola celého outboxu plus šifrovaný soubor; dodatečný plaintext preview není v přírůstku předem zahrnutý. |
| `donation_build_timeout_s` | 300 s | Řízená stavba po získání semaforu; ne celé čekání v pořadí. |
| `donation_min_free_disk_bytes` | 2 000 000 000 B | Rezerva kontrolovaná před zápisem každého jednotlivého souboru. |

Jde o procesní settings. Zdroj zde nezavádí živé administrační API pro jejich změnu ani nezaručuje přenačtení běžícího procesu. Skutečné hodnoty a postup restartu je třeba doložit podle konkrétního nasazení; soukromé hodnoty nepatří do veřejné dokumentace.

Příjemci v souboru musí mít `format_version: 1`. Berou se aktivní položky, odpovídající fingerprint nesmí být v seznamu revoked. Jeden neplatný aktivní příjemce odmítne celý výběr. Env větev tento souborový seznam revoked nepoužívá. Duplicitní příjemce se zde obecně neodstraňují. Krátký fingerprint v telefonu je identifikační pomůcka, nikoli sám o sobě ověřená totožnost výzkumníka.

## Připravit úložiště a ochranu klíčů

Správce má prokázat, že outbox leží mimo veřejně obsluhované uploady a že jej může číst pouze oprávněná služba/správa. Výchozí odvozená cesta je sourozenec upload_dir, ale explicitní nastavení tuto vlastnost nevynucuje. Implementace sama nepřidává chmod ani samostatnou kontrolu všech filesystem odkazů.

V outboxu jsou vedle `.gbdonation` také **nešifrované `.preview.txt`**. Obsahují pseudonymní vzorky včetně možných názvů jídel, subjektové mapy a případného opt-in kontaktního e-mailu. Pevné textové tvrzení náhledu o vyloučeném e-mailu není kontrolou skutečných bajtů. Soubory `.tmp`, náhledy, odvolací archivy i osiřelé soubory se započítávají do celkové velikosti. Pouhý pohled na počet ready řádků proto neříká, kolik disk skutečně zabírá.

Příjemcův privátní age klíč není vstupem exporteru. Server používá veřejné příjemce; jejich soukromé klíče musí spravovat příjemce. Jiný význam má serverový obalový `DATA_ENCRYPTION_KEY`, kterým sdílený field_crypto chrání tajemství identity v databázi. Ztráta nebo výměna bez zachování dešifrovatelnosti může znepřístupnit HMAC klíč, posun i odvolací kód. Tyto služby neimplementují obecný postup bezpečné rotace všech starších obalů. Žádné skutečné klíče, kódy nebo jejich ukázky se při diagnostice nevypisují.

## Otevřené podmínky aktivace schránky

Nasazení backendu není potvrzením dokončené aktivace výzkumné schránky. Projektový zápis při nasazení 1.47.0 uvádí darování vypnuté a adresu schránky nenastavenou. Aktuální stav konkrétní instance tento dokument nově neměří.

Před nastavením `DONATION_DROPBOX_URL` zůstává otevřená podmínka K-F9S-2: ochrana přenosové adresy v logovací cestě, popsaná v [technickém kontraktu](../technika/darovani-schrankou.md#logování-přenosové-adresy). Před zapnutím je také třeba uzavřít rozhodnutí o retenci odvolání K-F9S-4 v [provozu schránky](prijimaci-schranka.md). Tyto konkrétní projektové podmínky se nesmějí označit za vyřešené pouze podle čísla backendu, úspěšného buildu nebo existence právního návrhu. Zde se žádná konfigurace nemění.

## Ověření před zapnutím v odděleném prostředí

1. Zvolit schválenou sestavu a veřejný seznam příjemců. Ověřit, že příjemce umí rozlišit formát/verzi a odvolací podklad; samotný label tuto schopnost nedokládá.
2. Ověřit potřebnou souvislou řadu migrací včetně 0106 standardním postupem daného prostředí. Deklarované sloupce a serverový default intervalu nejsou totéž jako výchozí hodnota nového service/API nastavení. Historické backfill časy mají popsané meze, nejsou úplným návratem minulých změn.
3. Ověřit dostupnost připnuté šifrovací závislosti. Projekt uvádí pyrage 1.4.0; přečtené upstream API není důkaz její instalace v kontejneru.
4. Ověřit umístění, oprávnění, volné místo a zálohovací režim outboxu i databázového obalu tajemství. Záloha DB a souborů musí mít vysvětlenou společnou časovou hranici.
5. Se syntetickým účtem v povoleném prostředí projít obecný i zvláštní cycle souhlas, zapnutí a zmrazení pásem, jednorázový kód, předběžný i skutečný náhled, body údaje, kontakt, domácnost a přípravu. Samostatně ověřit download/sdílení, ruční a automatické odeslání do schránky a odvolání. Přijetí HTTP PUT, výzkumné vyzvednutí, import a výmaz mají vlastní důkazy.
6. Zvlášť ověřit necelou poslední SQL dávku, hustý překryv, výmaz start/stop senzoru a souběh odvolání. Dokumentační běh tyto situace neprovedl; jsou známé zdrojové závislosti dalšího provozního převzetí.

## Plánovač a pozorování stavu

Monitor poprvé čeká dvacet minut. Následující hodinové čekání začíná po dokončení práce, nejde tedy o garantovaný běh přesně na celé hodiny. Zapnutá větev má DB advisory lock pro tick; vypnutá větev databázi ani tento zámek neotvírá. Builder má navíc semafor aktuální event loop. Tyto ochrany nezamykají jako celek ruční požadavky, ostatní procesy, změny nastavení a odvolání.

Tick nejprve zpracuje nejvýše tři splatné uživatele pro stavbu a poté zavolá automatického odesílatele. Sender má vlastní limit výběru; nejde o druhou část stejného čítače tří exportů. Monitorův počet processed počítá úspěšně postavené balíčky R_OK, nikoli počet potvrzených uploadů. Přesný výběr a opakování odesílání popisuje [služba schránky](../technika/darovani-schrankou.md).

Splatnost vybírá enabled a next_due_at <= now. Při zaznamenaném failed a stále enabled se další pokus posune o jednu hodinu; některá časná odmítnutí před založením balíčku termín nemění. Po úspěchu je příští stavba ready čas + uložený interval. Nový service řádek i výstup pro chybějící settings mají explicitně jeden den. Platně uložené starší intervaly 7 nebo 30 dnů se tím automaticky nepřepisují. DB serverový default je od migrace 0109 (5. 11. 2026) také 1, dřív 7; API/service výchozí 1 a mobilní výběr intervalu jsou různé vrstvy.

Stavové dropbox_configured je výsledek kontroly syntaxe URL, nikoli síťové dosažitelnosti, konfigurace R2 nebo schopnosti příjemce dešifrovat. last_sent_at je MAX sent_at všech datových záznamů daného uživatele, i když jejich stav později změnila jiná operace. last_package může ukazovat také odvolací balíček. Podmíněné next_send_after přebírá termín příští stavby, nezaručuje přesný čas uploadu.

Kontrola adresy používá strip a urlsplit: povoluje HTTPS nebo HTTP pro lokální localhost/127.0.0.1/::1, vyžaduje host a odmítá neprázdné userinfo, query a fragment. Není plnou kontrolou kořenové cesty, portu nebo dosažitelnosti. Správa konkrétní přijímací služby navazuje na její [provozní příručku](prijimaci-schranka.md).

| Důvod | Co zdroj rozlišuje | Navazující kontrola správce |
|---|---|---|
| `server_disabled` | Procesní příznak. | Doložit zamýšlenou konfiguraci a sestavu. |
| `no_recipients`, `recipients_invalid` | Prázdný nebo neplatný veřejný výběr. | Zjistit použitou větev env/soubor, formát, aktivní a revoked položky; nevypsat tajné prostředí. |
| `encryption_unavailable` | API knihovny není dostupné. | Ověřit instalovanou závislost ve zvoleném prostředí. |
| `consent_missing`, `user_disabled`, `revoked`, `no_identity` | Odlišné podmínky konkrétního uživatele. | Nespravovat je vynuceným zapnutím nebo náhradním tajemstvím; číst stavové souvislosti. |
| `identity_secret_unreadable` | Tajemství neprošlo dešifrováním/strukturou. | Prověřit dostupnost správného obalu a obnovy; automatická náhradní identita není opravou. |
| `disk_low`, `outbox_unwritable` | Rezerva/strop nebo obecná chyba zápisu. | Doložit místo a oprávnění, porovnat DB s outboxem; nepředpokládat, že vše bylo uklizeno. |
| `too_large` | Šest pokusů nesplnilo limity. | Prověřit objem kategorií a kurzorový nález; neslibovat automatické úplné rozdělení. |
| `timeout`, `nevime` | Vypršel limit nebo obecná chyba. | Prověřit dílčí stav a pozdní dokončení threadu; nevydávat retry za bezpodmínečně idempotentní. |
| `rotace` | Místní odstranění hotového datového balíčku. | Rozlišit soubor/DB/příjemcovu již předanou kopii. |

## Přerušení, obnova a úklid

Jednotlivý soubor se zapisuje přes `.tmp`, flush/fsync souboru a `os.replace`. Není to společná transakce dvou souborů a databáze; rodičovský adresář nemá vlastní fsync. Builder má dílčí kompenzační mazání, ne obecný distribuovaný rollback. Výmaz může vrátit False, být zalogovaný a část callerů přesto přepne databázový stav.

Před opakováním po pádu porovnat konkrétní package ID, building/ready/failed, názvy souborů, jejich hashe a uložený kurzor. Zde není doložen automatický startup opravář všech building řádků a finálních osiřelých souborů. Cleanup wrapperu odstraňuje `.tmp` po zachycené chybě, nikoli všechny finální soubory a nikoli jako univerzální finally každého úspěšného návratu. Souběžný thread může doběhnout později.

Obnova musí chránit zejména vazbu identity, jejího tajemství, sekvence, kurzoru a souborových metadat. Vrácení pouze databáze nebo pouze souborů k jinému okamžiku může vytvořit nesoulad. Případné nápravné operace je třeba navrhnout a provést v povoleném testovacím prostředí; tato dokumentace nedodává příkaz, který by bez posouzení mazal skutečné soubory.

## Pozastavení a odvolání

Pozastavení ponechá identitu a připravené kopie; další běh se běžně odmítne na enabled. Již rozběhnutý export není touto operací atomicky zrušen. Odvolání nejprve trvale odvolá souhlas ve sdílené službě, až potom řeší další místní změny a případný `.gbrevoke`. Pozdější chyba proto může nastat po platném odvolání souhlasu. Opakování bez aktivní identity může vrátit no_identity a již nevrátit starý kód.

Revokační archiv používá veřejné příjemce a běžnou minimální diskovou rezervu, ale nejde přes semafor/timeout/velikostní retry datového builderu. Sdílený helper vyrob_odvolaci_balicek soubor zapíše a DB řádek add/flushne, ale vlastní commit neprovádí; pozdější neúspěch může zanechat soubor bez potvrzeného řádku. Jeho ready neznamená, že jej kdokoli dostal. Vnější DELETE dříve odeslaných objektů a odeslání revokační zprávy zajišťuje [samostatný sender](../technika/darovani-schrankou.md), ne samotný builder. Ani odstranění objektu ze schránky nepotvrzuje výmaz již vyzvednutých kopií u výzkumníka. Pro výmaz u příjemce je nutné jeho vlastní zpracování a navazující důkaz.

## Navazující práce výzkumného příjemce

Převzetí souboru, náhled, potvrzení, odvolání a evidenci výběru dělá příjemce ve vlastních výzkumných nástrojích, které tato dokumentace nepopisuje. Exporterový stav ready ani downloaded_at tyto příjemcovy kroky nepotvrzují.
