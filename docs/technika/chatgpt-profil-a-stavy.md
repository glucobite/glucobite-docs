# Připojení ChatGPT: místní profil, stavy a chyby

[Technická příručka](README.md) · [Nastavení](../uzivatel/nastaveni.md) · [Úplná reference datové vrstvy](../reference/mobile/chatgpt-profil-a-stavy.md) · [Úklid účtu](uklid-uctu.md) · [Platnost vydání](../zmeny/vydani.md)

Připojení ChatGPT pro asistenta katalogu má vlastní identitu, přihlašovací údaje a stav. Není to přístupový token účtu GlucoBite. Tato kapitola vysvětluje čtyři celé moduly: SiwcProfil/SiwcUloziste, stavové třídy, důvody chyb/logování a veřejné konstanty protokolu. Samotné OAuth přihlášení, posluchač návratu, ověření podpisu a komunikace asistenta jsou další vrstvy; jejich úplné ověření touto kapitolou provedeno není.

## Tři různé podoby přihlašovacích dat

| Podoba | Obsah | Určení |
|---|---|---|
| SiwcProfil v paměti a JSON | Identita, přístupové údaje, časy, scopes a metadata asistenta | Interní práce přihlašovací služby a zápis do trezoru |
| SiwcStav pro UI | Druh stavu, důvod/kód, případně e-mail, plán a možnost asistenta | Vykreslení Nastavení a asistenta bez tokenů |
| Technický log | Název události, status a omezený chybový kód | Diagnostika průchodu, bez potřeby celé odpovědi |

ToString profilu vypisuje jen dva booleany: zda existuje clientId a zda jsou oba přístupové tokeny nenulové. Naproti tomu toJson obsahuje kompletní profil včetně tokenů a e-mailu. Nejde o dvě zaměnitelné formy pro logování nebo sdílení.

## Co profil uchovává

| Skupina | Pole a význam |
|---|---|
| Místní host a registrace | extAgentHostId identifikuje hosta, clientId vydanou registraci klienta |
| Přihlášená identita | sub, email a plan jako metadata přijatá službou |
| ID token | idToken pro další nápovědu přihlášení; není sám access tokenem API |
| Přístupová dvojice | accessToken a refreshToken |
| Časy | expiresAt a earliestRefreshAt |
| Oprávnění | scopes jako seznam řetězců |
| Důvod odhlášení | odhlasenoDuvod a odhlasenoKod |
| Volby asistenta | model, uvitaniZobrazeno a webSearch |

Profil serializuje verzi 1. Jeho parser ale verzi příchozího JSON nekontroluje. Povinný host musí být neprázdný řetězec; není zde validace UUID ani trim. Volitelné texty jsou null, pokud nejsou řetězcem nebo jsou prázdné. Text složený pouze z mezer se zachová. Neplatný čas skončí jako null, platný se převede na UTC. Časy v JSON mají UTC ISO podobu.

Neznámý název důvodu odhlášení se ignoruje. Ze scopes zůstanou všechny textové prvky, i prázdné a duplicitní. Uvítání je true pouze při JSON boolean true; webSearch má při absenci výchozí nevime. Tyto tolerantní převody nejsou ověřením JWT, platnosti relace nebo aktuálních podmínek poskytovatele.

MaTokeny ověřuje jen nenulové accessToken i refreshToken. Přímý konstruktor se dvěma prázdnými řetězci vrátí true; parser úložiště je naopak převede na null. Přímý konstruktor také nekopíruje scopes do neměnného seznamu. Změna původního předaného seznamu může změnit obsah profilu i kopie, která seznam převzala.

## Kopie a odhlášení

CopyWith používá pro běžná pole pravidlo nový argument nebo stará hodnota. Předání null tedy běžně hodnotu nemaže. Výslovné příznaky smazatEarliestRefreshAt, smazatOdhlaseni a smazatModel mají přednost před novou hodnotou a vymažou příslušná pole. Host zůstává stejný.

BezTokenu vytváří nový profil bez accessToken, refreshToken, expiresAt, earliestRefreshAt a scopes. **Ponechává host, clientId, sub, e-mail, plán a ID token**, rovněž model, uvítání a webSearch. Odhlášení tedy není úplné zapomenutí identity. Důvod a kód odhlášení se vezmou z parametrů; při jejich vynechání jsou null.

Samotný model neprovádí zápis ani vzdálené odvolání. SiwcSluzba volá uložení odhlášené podoby a má samostatnou cestu úplného zapomenutí. Při změně účtu GlucoBite používá [AccountSwitchCleanup](uklid-uctu.md) smazání celého klíče. Konkrétní úspěch síťového odvolání, ochrana souběhu a životní cyklus služby vyžadují samostatný výklad; neplynou z přítomnosti bezTokenu.

## Jeden zabezpečený záznam

SiwcUloziste používá FlutterSecureStorage pod klíčem siwc_profil_v1. Celý JSON zapisuje jedním write, takže kód nerozděluje access a refresh token do dvou samostatných klíčů. Pozorování jediné metody write není důkazem platformní atomicity nebo odolnosti proti výpadku.

| Operace | Úspěšný výsledek | Chyba |
|---|---|---|
| Nacist | Profil, nebo null při chybějícím/prázdném textu | Chyba read → ulozisteNecitelne/cteni; chybný JSON nebo profil → ulozisteNecitelne/json |
| Ulozit | Dokončení write kompletního JSON | Původní chyba serializace či write se šíří |
| Smazat | Dokončení delete jediného klíče | Původní chyba delete se šíří |

Nacist poškozený profil sama nemaže ani neopravuje. Reakci na chybu volí nadřazená služba. Úložiště nemá v názvu klíče ID uživatele GlucoBite, vlastní zámek, síťový požadavek ani následnou kontrolu opětovným čtením. Izolaci účtů a pořadí zápisů musí zajistit volající.

## Stavy obrazovek

SiwcStav je společný uzavřený základ. SiwcNeprihlaseno může obsahovat důvod a znamyUcet: existující registrace klienta není totéž co platné přihlášení. SiwcPrihlasuje označuje probíhající pokus, sám neprokazuje otevření prohlížeče. SiwcPrihlaseno nese asistentPovolen a volitelný e-mail/plán. Stav přihlášeno s asistentPovolen=false je platná možnost modelu; samotná identita nestačí k povolení dotazů.

SiwcChybaStav nese důvod a volitelný kód posledního neúspěchu. Žádná z těchto stavových tříd nemá pole pro access/refresh/ID token. Konstruktor však nedokládá původ nebo správnost metadat; získání a ověření je úlohou služby.

## Důvody a technické logování

Dvacet hodnot SiwcDuvod pokrývá zrušení v ChatGPT nebo aplikaci, vypršení čekání, neotevřený prohlížeč či posluchač, chybějící kód/clientId a jiné clientId, chybu poskytovatele, odmítnutou výměnu, síť a server, neplatný ID token, jiný účet, ukončenou relaci, konfiguraci, nečitelné úložiště, nepřihlášení, chybějící oprávnění a neočekávanou odpověď. Překlad konkrétní věty provádí UI, ne enum.

SiwcLog.bezpecnyKod nejprve odmítne délku nad 64 UTF-16 jednotek celou náhradou kod_prilis_dlouhy. Jinak převede na malá písmena a ponechá pouze písmena a–z, číslice, podtržítko, tečku a pomlčku. Prázdný výsledek je null. Nejde o obecný detektor tajemství; krátký text tvořený povolenými znaky zůstane.

Udalost sanitizuje argument kod, ale název události vloží přímo. Má proto dostávat kontrolovaný technický název. SiwcChyba.toString kód samo nečistí; jeho smlouva očekává bezpečný vstup od volajícího. Nelze tvrdit, že libovolný řetězec vložený do kterékoli z těchto metod je automaticky bezpečný pro log.

## Pevná konfigurace klienta

Kód používá issuer auth.openai.com a pevné cesty authorize, token, revoke a JWKS na tomto hostu. Žádá scopes openid, profile, email, offline_access, resource.invoke a chatgpt.tokens.use.direct; poslední je v tomto klientovi podmínkou povolení asistenta. Resource je api.openai.com/v1. První registrace má clientId dynamic_agent_client a agentNameHint GlucoBite.

Návrat používá HTTP na 127.0.0.1 s cestou /auth/callback a preferovaným portem 1455. RedirectUri pouze interpoluje předané číslo portu, nevaliduje ho ani neotevírá posluchač.

| Konstanta | Nastavená hodnota | Úloha |
|---|---|---|
| Limit přihlášení | 5 minut | Čekání na návrat prohlížeče |
| Tolerance hodin | 60 sekund | Použití v kontrole platnosti tokenu |
| Obnovit před | 5 minut | Předstih obnovy access tokenu |
| Limit požadavku | 30 sekund | Jednotlivý HTTP požadavek |
| Platnost JWKS | 12 hodin | Cache sady ověřovacích klíčů |

Terminální množina chyb obnovy obsahuje invalid_grant, invalid_refresh_token, token_expired, refresh_token_expired, refresh_token_invalidated a refresh_token_reused. Tato kapitola zachycuje definici konstant. Jejich skutečné použití a prioritní větve vlastní přihlašovací služba; samotný seznam konstant nedokládá, že každý chybový stav konkrétní nasazení takto vrátí.

Uvedené hodnoty jsou popisem implementace GlucoBite. Nejde o nezávisle ověřený příslib dostupnosti API, plánů nebo podmínek OpenAI.

## Ověření

Všech 34 symbolů čtyř modulů má samostatné karty. 55 kontrol použilo jejich úplná původní těla, s výměnou Flutter importů/anotace a výslovnými náhradami debugPrint a trezoru v paměti. Kontroly zahrnují parser, kopie, odhlášení, časy, přítomnost tokenů, logovací hranice, čtení/zápis/mazání a chybové rozdíly.

Nepoužil se skutečný účet, token, HTTP endpoint, zabezpečené úložiště telefonu ani kryptografické ověření. Syntetické texty přístupových údajů zůstaly jen v paměťových fixtures dokumentace. Projektový průchod přihlášením majitele je jiný důkaz, zachycený v přehledu vydání.

Navazující [přihlašovací služba a Cubit](chatgpt-prihlaseni.md) mají vlastní úplný výklad a 109 kontrol. Upřesňují skutečné použití konstant, načítání stavu, odvolání, chyby úložiště a meze souběhu.

**Vlastník:** mobil / profil asistenta. **Stav:** 34 symbolů čtyř modulů významově popsáno, 55 izolovaných kontrol; skutečný trezor a zařízení neověřeny. **Vydání:** společná evidence vydání výše.
