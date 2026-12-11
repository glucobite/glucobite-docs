# Konfigurace backendu: načtení, změna a ověření

[Technická příručka](README.md) · [Všechna nastavení](../instalace/konfigurace-backendu.md) · [Reference funkcí](../reference/backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) · [Vydání a dostupnost](../zmeny/vydani.md)

Tato stránka je pro správce backendu. Nastavení backendu určuje chování serverového procesu; zdravotní profil konkrétního člověka je jiný datový model. Popis vychází ze současného zdroje. Kódový default neříká, kterou hodnotu používá konkrétní instalace, a existence nového kódu nedokládá nasazení schránky.

## Odkud hodnota pochází

V používané pydantic-settings 2.2.1 přepisuje konstrukční argument prostředí procesu, to přepisuje dotenv, dále případné soubory tajemství a nakonec platí default. Aplikace určuje `.env` relativně k pracovnímu adresáři a UTF8. Sama neurčuje secrets_dir. Většina aplikačních modulů importuje hotový `config.settings`; při importu se volá cached `get_settings()` a tím konstruktor. Import konfigurace proto může číst prostředí a spouštět validace.

Názvy ENV se porovnávají bez ohledu na velikost písmen a bez prefixu. `DATA_ENCRYPTION_KEY` je explicitní validační alias Python atributu `data_encryption_key_setting`. Getter `data_encryption_key` je odvozená property, nikoli druhá proměnná prostředí. Přímé konstrukční argumenty také respektují validační alias; populate_by_name není zapnuté, takže backing jméno není rovnocennou alternativou aliasu. Prázdný řetězec ze zdroje se výchozím env_ignore_empty=False automaticky nevynechává. `_env_file=None` nevypíná čtení OS prostředí.

Povinné jsou DATABASE_URL a JWT_SECRET_KEY. Ostatní pole mají default; ten ještě nemusí zajišťovat provoz příslušné funkce. Neznámé modelové položky se ignorují. Čísla a booleany převádí Pydantic; Settings nepoužívá strict režim. Komentáře nepřidávají rozsahová pravidla. Pro některé služby existují další samostatně čtené proměnné prostředí; tento seznam je automaticky nepokrývá.

## Postup změny pro správce

1. V [tabulce nastavení](../instalace/konfigurace-backendu.md) najděte přesný ENV název, jednotku a používající funkci. Zjistěte, zda měníte chování služby, veřejnou adresu nebo šifrovací klíč. Změna klíče sama nic nepřešifruje.
2. Určete, odkud konfiguraci skutečného procesu dodává vaše instalace. Úprava dotenv s nižší prioritou nevyhraje nad již zadanou OS proměnnou. Přihlašovací údaje nevkládejte do chybového hlášení ani dokumentace.
3. Upravte vlastní instalační nastavení podle příslušného provozního postupu. Při Compose env_file odlišujte vytvoření nového kontejneru s novými proměnnými od restartu původního kontejneru. Samostatná Compose interpolace hesla DB nezajišťuje automaticky shodné heslo v DATABASE_URL.
4. Nově vytvořený proces načte Settings znovu. Jestliže konstrukce skončí validační chybou, vraťte se ke konkrétnímu poli nebo kombinaci přepínačů a opravte zdrojovou hodnotu. Pro opravu nesnižujte produkční režim a nezveřejňujte plnou URL s heslem. Všechny potřebné konfigurační zdroje musí patřit správné instanci a pracovnímu adresáři.
5. Úspěšné načtení znamená průchod zdejšími kontrolami. Funkční stav služby se ověřuje jejím vlastním doloženým provozním postupem. Přijetí konfigurace samo nedokládá nasazení, dostupnost ani doručení dat.

Tato dokumentační práce žádnou konfiguraci neupravila, model neinstancovala a službu nespustila. Při návratu po neúspěšné změně použijte vlastní předchozí ověřenou konfiguraci dané instance; nenahrazujte chybějící šifrovací klíč novým náhodným řetězcem s očekáváním obnovy starých dat.

`get_settings()` běžně vrací stejný procesový objekt. Zneplatnění cache samo nepřepíše již existující modulový `settings` ani objekty, které si uložily jeho hodnoty. Model nemá validate_assignment=True; pozdější přímé přiřazení atributu tedy automaticky nespouští znovu guardy. Samotná editace `.env` existující instanci nepřepíše.

## Co validátory odmítají

Kontrola slabých tajemství hodnotí JWT s minimem 32 znaků, admin heslo a heslo parsované z DATABASE_URL. Z volitelných klíčů prochází pouze vyjmenované neprázdné STATUS/GARMIN/CREDENTIALS/DATA hodnoty. Při problému znamená production/prod po ořezání a převodu na malá písmena ValueError, ostatní prostředí varování. Chybějící povinné pole a typová chyba mohou selhat všude. Do důvodu se nevkládá samotná hodnota tajemství.

Heuristika hledá prázdno, vybrané podřetězce, známé defaulty a případné minimum délky. Neověřuje entropii ani platný Fernet klíč. ADMIN_DASHBOARD_SERVICE_KEY zde do seznamu weak guardu nepatří. Optional řetězec z bílých znaků se v guardu přeskočí, ale pro vlastnosti s `or` je truthy; může zastínit použitelný fallback a selhat až ve spotřebiteli. URL helper DB hesla nenavazuje databázové spojení a sám nedekóduje percent-encoding hesla.

Druhý guard v každém prostředí odmítá veřejnou registraci bez consent_enforced, veřejnou registraci spolu se study_mode a veřejnou registraci bez email_verification_enabled. První nevyhovující podmínka ukončí kontrolu. SMTP, doručitelnost a vhodnost textu souhlasu tím ověřené nejsou. Nastavení serveru ani komentář o potvrzení soukromí nenahrazují právní posouzení či klinickou validaci.

Pro klíč připojení je priorita CREDENTIALS_ENCRYPTION_KEY → GARMIN_ENCRYPTION_KEY. Datový klíč má prioritu DATA_ENCRYPTION_KEY → vybraný klíč připojení. Obnova zašifrovaných dat vyžaduje původní skutečně použitý klíč. Uložení nového klíče samo nepřešifruje původní hodnoty.

<a id="schranka"></a>

## Přijímací schránka

| Volba | Default | Kde se uplatní | Význam meze |
|---|---|---|---|
| DONATION_DROPBOX_URL | prázdný text | K.adresa_schranky | Prázdná či odmítnutá adresa znamená nenastavenou schránku. |
| DONATION_DROPBOX_TIMEOUT_S | 30 sekund | HTTPX klient senderu | Převod float; nejde o deadline celého vytvoření a odeslání. |
| DONATION_DROPBOX_MAX_BYTES | 26 214 400 bajtů | Kontrola datových bytes před odesláním | Odmítá `len(data) > limit`, nikoli rovnost; není streamujícím limitem paměti. |

Settings má pro adresu pouze typ str. Navazující helper ořízne text, vyžaduje hostname a odmítne neprázdného uživatele/heslo, query či fragment. Připouští https, nebo http s přesným hostem localhost, 127.0.0.1 či ::1; odstraní koncová lomítka. Neověřuje dostupnost hostu, platnost certifikátu ani skutečnou službu na portu. Sender redirecty nepovoluje.

Syntetický příklad je `https://drop.example.invalid`. Prázdno vrátí helperem None a navazující odesílání může skončit `dropbox_not_configured`. URL s přihlašovacími údaji či jinak odmítnutým tvarem se opravuje v nastavení instance, nikoli změnou souhlasu pacienta. Povolené https s hostname není healthcheck, ověření autentizace ani doklad výzkumného převzetí. Tato kontrola není univerzálním validátorem každé části URL: např. pomocník samotný nevyhodnocuje číselnou platnost portu čtením property port.

Číselné dropbox volby nemají v Settings ge/le. Chybu velikosti sender posuzuje až po načtení místního souboru do bytes a při překročení zapisuje package_too_large s HTTP 413. Výchozích 26 214 400 bajtů je 25 MiB; builder má samostatný DONATION_MAX_PACKAGE_BYTES 25 000 000 bajtů. Tyto meze a případné limity přijímače nejsou zaměnitelné. Ani dostatečný limit, DONATION_ENABLED=true a platní příjemci nejsou příslibem odeslání nebo vyzvednutí.

Po nejisté odpovědi se řiďte stavem konkrétního balíčku a [serverovým tokem darování](darovani-dat-backend.md). Tento konfigurační list nedoporučuje vytvořit další balíček jako náhradu nejasného doručení. Stav sent není potvrzením výzkumného převzetí; ruční stažení připraveného balíčku má jiné podmínky než odeslání do schránky.

## Rozsah ověření

Popis se vztahuje k současným 80 nastavovacím polím Settings včetně tří voleb přijímací schránky. Prioritu zdrojů a aliasy určuje používaná pydantic-settings 2.2.1 a Pydantic 2.6.3. Přijetí konfigurace neověřuje účinné hodnoty konkrétní instalace, dostupnost navazujících služeb ani úspěšné předání dat. Provozní stav posuzujte podle příslušné služby a doloženého vydání. [Matice vydání](../zmeny/vydani.md) odděluje zdroj, sestavení, nasazení a instalaci.
