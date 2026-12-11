# Vydání odkazu, jednorázová volba zdrojů a odvolání

[Životní cyklus reportu](reporty.md) · [Návod v aplikaci](../uzivatel/report-a-sdileni.md) · [API kontrakt](../api/reporty.md) · [Veřejné čtení](report-vstupy.md) · [CSV](report-csv-presny-kontrakt.md) · [Reference](../reference/backend/report-export-tokeny-csv.md)

Vydání odkazu vytvoří přístupový token pro budoucí otevření zprávy. Samo ještě nepočítá HTML report, nezahajuje tisk PDF ani neodesílá nic lékaři. Držitel platné URL ji může otevřít bez vlastního přihlášení. Číselné ID tokenu slouží k jeho správě; samo URL nenahrazuje.

## Období a dotaz na nepoužívané zdroje

Před exportem může mobil získat období ze serveru. get_export_period používá stejný helper hranic jako report: zóna profilu, dnešní místní půlnoc a požadované uzavřené dny. Vrací první zahrnuté datum a včerejší poslední datum. Cestování s jinou zónou telefonu tak samo nepřepočítá dialog na jinou sadu dnů. Chybějící nebo neplatná zóna má bezpečný fallback podle helperu; původní syntetická zkouška potvrdila Tokio i návrat k Praze.

Doplňkový get_unused_sources_with_data zjišťuje, zda v období existují data ze zdrojů, které uživatel nehlídá. Přítomnost dat není totéž co záměr zařízení používat. Registr přes is_watched vyřadí hlídané i neznámé zdroje, pro ostatní se zavolá jejich počítadlo dnů. Vrací jen kladné počty s názvem registru, klíčem a intent. Tento levný dotaz report nevytváří a trvalý záměr nemění.

Chyba načtení období či záměrů vede k prázdnému seznamu po pokusu o rollback. Chyba počítadla jednoho zdroje jej vynechá a pokračuje dalšími. Prázdný seznam tedy může znamenat, že není na co se ptát, i zachycené selhání. Nezaručuje, že v databázi nejsou žádná taková data. Dotaz předává počítadlu přesný period_to; neuplatňuje zde zvláštní posun konce o mikrosekundu používaný některými zobrazovanými počty R19.

## Vstup, který platí pro jeden token

Volitelné tělo ExportGenerateBody nese exclude_sources, sharing_acknowledged a sharing_ack_client. Počet dnů zůstává query parametrem. Neznámá budoucí pole těla schéma ignoruje; **neznámý klíč požadovaného zdroje je 422**. Vynechání se validuje proti registru a normalizuje do jeho stabilního pořadí bez duplicit. Chybějící tělo či prázdný seznam znamená None, tedy žádné vynechání. Tato volba se uloží na konkrétní token, nikoli jako další trvalá preference účtu.

Potvrzení konkrétního úkonu má tři doložené softwarové stavy:

| Vstup po validaci schématu | Chování vydání |
|---|---|
| False | HTTP 422 ještě před jakýmkoli tokenovým zápisem či úklidem |
| True | Uloží se aktuální čas potvrzení |
| None nebo chybějící tělo | Kompatibilně pokračuje, čas zůstane NULL a vznikne varování v logu |

NULL nepředstavuje potvrzený ani prokazatelně odmítnutý úkon. Nemá se z něj dodatečně vyrábět doklad. Pydantic vstup je běžný bool, takže před helperem může převést například textové false na False. Jde o popis programu; není to samostatné právní posouzení souhlasu či správnosti zpřístupnění.

Verze klienta se ukládá jen s časem potvrzení. Pole má nejvýše 32 znaků **před oříznutím okrajových mezer**; neprázdný oříznutý text se převezme, chybějící a prázdný zůstane None. Verze je tvrzením klienta. Server tím neověřuje kryptograficky APK ani skutečné znění obrazovky, kterou člověk viděl.

## Pořadí vydání a možné částečné úspěchy

Po určení now proběhnou validace vynechání, potvrzení a klienta. Potom se odstraní uložené tokeny s expires_at<now. Tento úklid nemá filtr právě přihlášeného vlastníka; je společný pro tabulku. Token přesně na hranici expirace ještě tento striktní úklid neodstraní, ale veřejné ověření jej už nepovažuje za platný.

Nový token vzniká přes token_urlsafe(32), do řádku jde jeho SHA-256 otisk. Uloží se účet, počet dnů, expirace, jednorázové vynechání a dostupný doklad potvrzení. Deklarovaný TTL je 48 hodin a je konfigurovatelný. Následuje commit a refresh ID. Teprve pak se sestaví veřejná báze a odpověď s report_url,pdf_url,expires_at,token,id.

Plný token se v této operaci vrací jen v odpovědi při vytvoření; seznam stavů jej později neobnoví. PDF URL vede na HTML návod tisku z prohlížeče, nikoli na automaticky vytvořený PDF soubor. Telefon má vlastní [uložení vydaného odkazu](../uzivatel/report-a-sdileni.md).

Funkce nemá klíč idempotence. Chyba refresh nebo sestavení adresy může nastat až po commit. Chybějící odpověď tedy sama neprokazuje, že token nevznikl, a zopakování není vyzvednutím téhož řádku. Později je možné podle ID zkontrolovat a odvolat vydaný stav; token z hashované databáze zpět sestavit nelze. [Přesné chybové větve](../reference/backend/report-export-tokeny-csv.md).

## Seznam a přednost stavů

list_report_tokens vybírá vlastní účet, nejnovější created_at a LIMIT 100. Zahrnuje dosud uložené prošlé i zneplatněné tokeny. Není to neomezený ani trvalý archiv: při jiném vydání mohou prošlé řádky zmizet zmíněným úklidem. Z každého řádku se vrací stav a metadata, nikoli plná URL, token, hash nebo doklad potvrzení.

Známé revoked_at má přednost a stav je zneplatnen, i když už odkaz také vypršel. Jinak expires_at≤now znamená vyprsel; až budoucí expirace je aktivni. Neznámý access_count se přeloží na 0, chybějící poslední přístup zůstává None. Počet přístupů je technická telemetrie; neprokazuje, komu byl odkaz doručen nebo kdo jej přečetl.

Naivní časové hodnoty seznamový helper označí UTC. U již aware datetime zachová původní offset; nevynucuje jejich další převod do profilu nebo UTC. Typy v odpovědi jsou ISO řetězce. Obecné response DTO má stav jako string; konkrétní tři stavy počítá producent.

## Odvolání a opakování

revoke_report_token vyžaduje shodu ID i vlastníka v dotazu; nenalezení vrací 404. Při prvním odvolání nastaví čas, přidá audit report.revoked s ID a délkou období, IP a nejvýše 500 znaky user-agentu a provede commit. Při opakování zachová původní čas, nevytvoří nový audit ani další commit.

Obě úspěšné větve potom vyžádají invalidaci cache účtu. Odvolaný token již veřejná validace nepřijímá, ale jsou zde různé fáze: funkce nemá vlastní catch nebo rollback, chyba auditu může předcházet commit a chyba cíle invalidace může nastat po něm. Samotné paměťové testy neprokazují skutečnou atomickou DB transakci nebo úplný výmaz úložiště. [Veřejný přístup a souběh](report-vstupy.md) navíc vysvětlují odpověď, která už začala před odvoláním. Kopie uložené příjemcem nejsou odvoláním smazány.

## Co dokládá nový důkaz

Společných 60 kontrol s CSV provedlo původních 16 definic a skutečné Pydantic response/schema typy. SQL se kompilovalo pro PostgreSQL; add/commit/refresh/rollback/audit a invalidace byly paměťové cíle. Použil se nefunkční tokenový marker, example.invalid a explicitní TTL poskytovatel, nikoli skutečný účet, přístupový údaj nebo konfigurace. Migrace a deklarace modelu byly jen čteny. Nebylo provedeno HTTP přihlášení, vydání skutečné URL, nasazení ani právní či klinické přezkoumání. [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-export-tokeny-csv-20261023).
