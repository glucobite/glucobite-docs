# Od telefonu k uložené technické chybě

[Technická příručka](README.md) · [Diagnostika v telefonu](diagnostika-mobil.md) · [Uložené chyby a výmaz](diagnostika-vymaz.md) · [API](../api/operace/app_errors.md) · [Dohled](../dohled/chyby.md)

Dávková diagnostika pomáhá rozlišit, které chyby se opakují a zda souvisejí s verzí aplikace nebo modelem telefonu. Jeden řádek může zastupovat více výskytů. Nejde o záznam léčby, vyhodnocení zdravotního stavu ani o potvrzení funkčních alarmů.

Vlastník: mobilní a serverová diagnostika. Stav: úplné významové karty čtyř modulů, 108 izolovaných kontrol. Původní serverové modely a router se ověřily přes skutečný FastAPI/Pydantic v paměťovém procesu, bez provozního připojení. Autentizace, souhlas, rate limit, session, repository a dešifrování měly výslovné syntetické náhrady. Zjišťování zařízení běželo s náhradami pluginů. Konkrétní snímek a rozdíl proti nasazení určuje [evidence vydání](../zmeny/vydani.md).

## Celý průchod

```mermaid
sequenceDiagram
    participant Q as Mobilní fronta
    participant C as Kontext zařízení
    participant A as Serverové API
    participant S as Normalizační služba
    participant D as Repository a DB
    Q->>C: resolve společných kategorií
    C-->>Q: aktuální pluginy nebo uložený model
    Q->>A: POST app-errors, token, errors, device
    A->>A: přihlášení, souhlas, limit, schéma
    A->>S: položky a vlastník
    S->>S: normalizace a duplicity uvnitř dávky
    S->>D: šifrování detailu a hromadný INSERT
    alt alespoň jeden nový řádek
      S->>D: commit
      S-->>A: přijaté, duplicitní, odmítnuté
    else zachycené selhání insertu
      S->>D: rollback
      S-->>A: odmítnuté položky
    end
    A-->>Q: HTTP 201 a počty výsledku
    Q->>Q: 2xx označí dávku za vyřízenou
```

**Současný telefon nečte počty v těle odpovědi.** Zachycená chyba databázového zápisu může na serveru vytvořit odpověď 201 s nulou přijatých a se seznamem odmítnutých položek. Mobil pak odečte tuto dávku z fronty a zapíše čas odeslání. Bylo to ověřeno předáním skutečného těla odpovědi původního routeru do původního mobilního flush s paměťovým HTTP klientem. Jde o doloženou mezeru v navazujícím opakování přenosu; úspěšný transport není důkaz uložených záznamů.

Nezachycená chyba commitu nebo rollbacku naproti tomu nevrátí běžné počty. Při nejasném síťovém výsledku chrání opakování stejného klíče databázová idempotence. Ani ta neobnoví položku, kterou telefon již odstranil po odpovědi 201.

## Co telefon o zařízení zjišťuje

DeviceContext používá pevný seznam kategorií. Není zde průchod přes celý objekt pluginu.

| Kategorie | Získání a omezení |
|---|---|
| Platforma | Platform.operatingSystem, nejvýše 16 znaků; náhrada unknown. |
| Verze aplikace | PackageInfo version a build, případně AppBuildInfo.display; nejvýše 30 znaků. |
| Verze OS | Android release/SDK nebo iOS systemVersion; při nedostupném pluginu Platform.operatingSystemVersion, nejvýše 60 znaků. |
| Výrobce | Android manufacturer, v iOS větvi apple; lowercase, nejvýše 40 znaků. |
| Model | Android model nebo iOS utsname.machine, podle potřeby s výrobcem; nejvýše 60 znaků. |
| SDK | Android integer 1–999; nezjištěná hodnota se vynechá. |

Všechny texty procházejí společnou sanitizací. Modul nečte IMEI, sériové číslo, androidId, reklamní ID, hostname, uživatelské jméno telefonu ani identifierForVendor. Existence iOS větve tohoto helperu nepotvrzuje podporované vydání celé aplikace pro iOS.

Verze z PackageInfo má podobu version+build; bez build čísla zůstane version. Debug příznak přidává -dev v úspěšné pluginové větvi. Při chybě pluginu nebo prázdné version se přebírá již sestavené AppBuildInfo.display. Tento fallback je součástí běžícího programu a má přednost před starou verzí z preferencí. Přesnost této konstanty závisí na sestavení; není to nové vzdálené ověření instalace.

## Paměť, preference a čerstvost

1. Pokud už je memo v aktuálním isolátu naplněné, vrátí se jeho kopie bez I/O.
2. Jinak se načtou pluginy. Kontext s modelem se uloží do memo i best-effort preferenční cache.
3. Bez nového modelu se zkusí cache. Musí být parsovatelným objektem s modelem; znovu se filtruje přes compose. Nově zjištěná verze aplikace přepíše starou verzi v navrácené mapě a memo, ale tato větev již změnu nezapíše zpět do preferencí.
4. Bez použitelné cache se vrátí neúplný kontext. Ten se nememoizuje, takže další resolve zkusí pluginy znovu. Getter knownAppVersion proto může stále vracet null, i když neúplný výsledek verzi obsahoval.

Cache nemá čas expirace. Model a OS načtené z ní nejsou samostatným důkazem aktuálnosti. Souběžná první volání nejsou serializována jedním společným Future. Getter cached vrací kopii, takže cizí úprava mapy nezmění memo. ResetForTest zapomene pouze memo, nikoli preferenční cache.

Context se připravuje při startu main, používá se v ErrorTelemetry a background heartbeat a při označení klienta exportu. Automatická technická událost může mít vlastní verzi již při vzniku; společný kontext dávky vzniká až při odesílání. Toto rozlišení umožňuje ponechat starší verzi u chyby čekající přes aktualizaci aplikace. [Úplná reference DeviceContext](../reference/mobile/kontext-zarizeni.md) vysvětluje všech 17 symbolů.

## Validace a normalizace na serveru

Schéma přijímá 1–200 položek, mobil nyní posílá nejvýše 50 na jednu dávku. Čas události musí obsahovat časové pásmo. Chybná struktura jediné položky vrátí 422 pro celé tělo; seznam rejected_items se používá až pro položky, které prošly Pydantic validací a posuzovala je služba. Samotný whitespace v error_kind může projít délkou schématu a skončit jako empty_error_kind až zde.

Source dovoluje flutter_error, zone_error, platform_dispatcher, http, background, isolate a manual. Jiná hodnota, včetně klientem tvrzeného server_log, se stane manual. Severity dovoluje warning/error/fatal, jinak error. HTTP metoda musí být GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS, jinak null. Platforma má vlastní seznam android/ios/web/linux/macos/windows/unknown.

Položka má přednost před společným kontextem u verze aplikace, OS a modelu, pokud její text není prázdný nebo unknown. **Platforma je odlišná:** výchozí unknown je platný člen jejího seznamu a nepřenechá místo hodnotě android z device. Klient, který platform u položky vynechá, proto nemusí převzít známou platformu dávky. Neplatná či prázdná platforma naopak fallback použije. Výrobce a SDK jsou pouze součástí device.

Čas více než dvě hodiny v budoucnosti server nahradí současným UTC časem. Přesně dvě hodiny ještě toleruje. Staré časy neomezuje; stará událost tak nemusí být vidět v aktuálním sedmidenním souhrnu, přestože se do databáze vložila právě nyní.

Endpoint se zkracuje na 120 znaků po odstranění domény, query a fragmentu, normalizaci identifikačních segmentů a ASCII filtru. Číselné segmenty, UUID, dlouhé hex a některé dlouhé smíšené base64url tokeny se stanou {id}. Obrazovka je lowercase slug do 60 znaků a stejné maskování identifikátorů nepoužívá. Filtry jsou konkrétní pravidla, nikoli obecný příslib anonymity jakéhokoli textu.

Druh chyby je krátký identifikátor do 80 znaků. Když text nelze převést na takový identifikátor, použije se skupina unstructured_log nebo unstructured_log.\<screen>. Prázdný druh je odmítnut. Kód chyby má limit 60 a může být null. Odstraněný text z druhu/kódu se spolu s původní zprávou předá detailu, který znovu projde redakcí a omezením.

| Pole detailu | Limit po redakci |
|---|---:|
| message | 600 znaků |
| stack | 4000 znaků |
| response_excerpt | 600 znaků |
| context | 300 znaků |

Jiné klíče se zahodí. Schéma detailu vyžaduje řetězcové hodnoty, ale nemá samo stropy jejich délky; ty uplatní až služba. Celkový rozpočet je 6000 znaků, součet nynějších čtyř stropů je pouze 5500. Není správné vydávat tento rozpočet za limit celého HTTP požadavku. Šifrování detailu nastává až v repository před SQL zápisem.

## Identita dávky a význam počtů

Idempotency_key označuje opakovaný přenos jednoho řádku v rámci vlastníka. První použitelná položka stejného klíče v dávce rezervuje klíč; následující se počítají jako duplicity. Odmítnutá první položka jej nerezervuje. Databázové konflikty doplní další duplicity. accepted_count počítá nově vložené řádky, occurrence_count výskyty zastoupené řádkem; tato čísla se nesmějí zaměnit.

Serverový fingerprint je prvních 32 hex znaků SHA-256 spojení kind|code|status|endpoint|screen. Volitelný scope odděluje serverovou větev. Neobsahuje verzi, device, účet, source, severity ani celý detail. Mobilní slučování fronty používá jiný, nekryptografický klíč včetně source; shodné názvy neznamenají stejnou funkci. Fingerprint není databázovým klíčem idempotence.

## Čtení a odstranění

Summary a recent zůstávají dostupné přihlášenému vlastníkovi i bez současného souhlasu s novým sběrem. Vylučují serverové zdroje také tehdy, pokud serverová událost user_id má. Starší komentář v routeru, že všechny serverové řádky mají user_id NULL, není popisem dnešní implementace.

Souhrn vrací celkové počty zvlášť od limitovaného seznamu skupin. Součet zobrazených skupin proto nemusí odpovídat celkovému počtu. Sample_* jsou samostatná minima sloupců, nemusí patřit jedné události. Device_variants počítá různé známé modely, nikoli počet lidí či fyzických telefonů. Podrobné SQL chování vysvětluje [kapitola úložiště](diagnostika-vymaz.md).

Recent vytvoří odpovědní model z ORM a až v něm dešifruje detail. Nedochází k zápisu dešifrovaného textu zpět do ORM. Nezachycená chyba dešifrování jedné položky zruší celou odpověď; handler nevytvoří částečný seznam s varováním.

DELETE odstraní vlastní mobilní řádky a ve vlastním savepointu zkusí odpojit vlastníka serverových řádků. Chyba odpojení vede k varování a může skončit 204 po úspěšném mobilním výmazu. Operace sama **neodvolává souhlas**, nemaže místní frontu a nevolá dvojí invalidaci cache sběrače používanou ConsentService.revoke. Další události se mohou objevit znovu. Chyba samotného DELETE nebo commitu není v tomto handleru skryta.

## Co bylo ověřeno

DeviceContext prošel 37 scénáři celého původního těla s paměťovými pluginy/preferencemi a původní redakcí. Serverových 67 scénářů ověřilo skutečná schémata, původní službu a registrovaný router v paměťové ASGI aplikaci. Další 4 kontroly přenesly tělo serverového odmítnutí do původního mobilního flush. Nešlo o provozní HTTP, skutečnou autentizaci, zařízení nebo databázi. SQL vrstvě se samostatně věnuje 86 kontrol kapitoly úložiště. [Reference serveru](../reference/backend/diagnostika-prijem.md) pokrývá všech 24 symbolů služby, routeru a modelů.
