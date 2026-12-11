# Darování dat v mobilu: modely, HTTP klient a řízení akcí


[Uživatelský postup](../uzivatel/darovani-dat.md) · [Dosavadní mobilní tok](darovani-dat-mobil.md) · [Modely a API](../reference/mobile/darovani-dat-modely-a-api.md) · [Cubit a místní kód](../reference/mobile/darovani-dat-rizeni.md) · [Serverový tok](darovani-dat-backend.md) · [Matice vydání](../zmeny/vydani.md)

Tato kapitola popisuje navazující přesný pracovní snímek z 25. 10. 2026 ve třech souborech: `donation_models.dart`, `donation_api_client.dart` a `darovani_cubit.dart`. Mají dohromady 113 individuálních definic a 110 datových polí. Proti přijatému F9 základu se zachovává 84 identit a přidává 29; proti mezilehlému historickému core107 je navíc šest definic a osm polí. Jediný úspěšný pasivní AST bez diagnostik proběhl nad tímto pracovním snímkem z 25. 10. 2026 (otisky všech tří souborů odpovídají revizi `7b3792015`), ne nad současným kódem repozitáře. V současném kódu repozitáře (revize `bee0ab97b`) jsou `donation_api_client.dart` a `darovani_cubit.dart` se snímkem shodné. V `donation_models.dart` změnil commit `03cdca37c` (5. 11. 2026) jen definici `kDonationDefaultInterval` (+2 řádky); ostatní definice jsou se snímkem textově shodné a ty za ní jsou posunuté o 2 řádky. Předchozí neúspěšný start skončil před čtením zdrojů kvůli chybějícímu manifestovému adaptéru a je uchován; žádný dřívější úspěšný AST se neopakoval. Aplikace ani testy nebyly spuštěné.

Dostupnost na konkrétním telefonu a serveru určuje matice vydání. Komentář klienta „backend ≥ 1.47.0“ označuje zamýšlenou kompatibilitu nové schránkové větve; není dokladem nasazení. Přijaté provozní doklady staršího F9 ani datum Git commitu se tím nepřepisují. Obrazovky, předvýmazový helper a nový test zde slouží jako konkrétní přečtený kontext; jejich navazující individuální výklad je oddělený.

## Kde začíná odpovědnost jednotlivých vrstev

`DonationStatus` a další modely představují obsah jedné odpovědi. Síť samy nevolají. `DonationApiClient` sestaví požadavek přes předané Dio a zpracuje návratová data. `DarovaniCubit` k němu přidá stav načítání, ochranu jedné běžící akce, obnovu přehledu a některé místní účinky, například zápis staženého souboru a sdílení. Samotné potvrzovací dialogy vlastní obrazovky.

V registraci dostávají DonationApiClient a DataSubjectApiClient stejné `apiClient.dio`. To zachovává společnou klientskou infrastrukturu; tato kapitola neposuzuje její celé ověřování účtu znovu. Ani tři popisované soubory však nezachycují jednu neměnnou generaci účtu přes všechny následující asynchronní kroky. Původní související nález o přepnutí účtu zůstává stejnou identitou.

```mermaid
sequenceDiagram
    participant U as Obrazovka
    participant C as DarovaniCubit
    participant A as DonationApiClient
    participant S as Server
    U->>C: zvolená akce
    C->>C: _akce: pracuje=true
    C->>A: konkrétní metoda
    A->>S: HTTP požadavek
    S-->>A: data nebo chyba
    A-->>C: model nebo výjimka
    C->>C: výsledek; pracuje=false
    opt příslušná metoda obnovuje přehled
        C->>A: GET status
        C->>A: GET packages
        C->>C: přítomnost kódu v místním úložišti
    end
    C-->>U: původní výsledek a samostatný stav přehledu
```

## Jak číst tolerantní modely

Tolerantní neznamená, že libovolný vadný vstup vždy skončí bez chyby. `_bool` přijímá pouze skutečný boolean. `_int` odmítne bool, přijme int, zaokrouhlí double a zkusí celočíselný text; nemá vlastní ochranu před `round` nad NaN nebo nekonečnem. `_str` neprovádí trim a vedle neprázdného String přijme také číslo převedené na text. `_date` čte jen text přes `DateTime.tryParse`, bez kontroly stáří nebo požadovaného časového pásma.

`_map` převede klíče mapy na text; jiné vstupy nahradí prázdnou mapou. `_list` vrátí tentýž přijatý seznam, nebo prázdný seznam. Proto prázdný seznam balíčků nebo dokumentů nemusí dokazovat, že server výslovně oznámil nulu položek. `_counts` navíc ponechá jen převoditelné počty a `_bools` jen skutečné booleany voleb.

Modely nemají hlubokou neměnnost všech kolekcí. Final odkaz na předanou mapu nebo seznam není její hluboká kopie. Přímý konstruktor také obchází parsovací náhrady factory: required argument může být například prázdný text, pokud jeho typ dovoluje String.

| Údaj | Co z něj mobil vyvozuje | Co sám tento údaj nedokládá |
|---|---|---|
| `available`, `enabled` | Hlavní větvení stavové obrazovky; při nebool/chybějícím údaji factory použije false. | Živý stav všech služeb nebo potvrzený souhlas. |
| `contactOptIn`, `shareHousehold` | Null skryje příslušnou nepodporovanou volbu; false je známá vypnutá hodnota. | Vytvoření domácnostního identifikátoru nebo skutečný obsah exportu. |
| `dropboxConfigured` | Příznak podpory/nastavení schránky v přijaté odpovědi. | Kontrolu URL, dosažitelnost nebo oprávnění příjemce. |
| `sentAt`, `status` | `jeOdeslan` je nenull čas nebo přesný status `sent`; karta může skrýt další odeslání. | Doručení, otevření nebo import u výzkumníka. |
| `downloadedAt` | Samostatná značka stažení ze serveru. | Úspěšný místní zápis, sdílení nebo přijetí. |
| `lastSentAt` | Datum posledního odeslání uvedené statusem. | Pravidelnost denního plánovače. |
| `DonationSendResult.status` | Jen přesné `already_sent` dává `uzDrive=true`. | Že všechny ostatní hodnoty znamenají `sent`. |
| `DonationRevocationSendResult.revocation` | Nenull model dává `odeslano=true`; chybějící dílčí počty zůstávají null. | Ověření vnořeného statusu, všech fyzických kopií nebo doručení. |
| `DonationDocuments.status` | Jen přesné `approved` potlačí `jeNavrh`. | Nezávislé právní schválení textu. |

Indikátor `odesilaAutomaticky` je výraz `available && enabled && (dropboxConfigured ?? false)`. Nevolá serverový plánovač a sám netestuje denní frekvenci. `maDarovani` zase čte `enabled || identityExists || consentGranted`, přičemž nullable příznaky nahrazuje false; `available` v něm není. Předvýmazový caller pak při záporném výsledku může ještě hledat neodeslaný revokační balíček.

## Kontakt, domácnost a rozdíl mezi null a false

`DonationSettings` nově nese `contactOptIn`, `contactEmail` a `shareHousehold`. `DonationStatus.fromJson` nejprve přečte vnořené settings. Chybějící či nečitelné nové hodnoty může doplnit z kořene odpovědi. Přednost má čitelná nenull settings hodnota. Pomocná metoda `sVolbami` používá `argument ?? dosavadní hodnota`; předáním null proto v této kopii nelze vyčistit dřívější e-mail.

Samostatný HTTP zápis má jinou smlouvu:

| Parametry putSettings | Poslané nové klíče |
|---|---|
| `contactOptIn=null`, případný email | Kontaktní klíče se vynechají; samotný email se neposílá. |
| `contactOptIn=true` | `contact_opt_in=true`, `contact_email` je trim email nebo null. |
| `contactOptIn=false` | `contact_opt_in=false`, `contact_email=null`. |
| `shareHousehold=null` | Klíč domácnosti se vynechá. |
| `shareHousehold=false/true` | Pošle příslušný skutečný boolean. |

Categories a interval_days se v této metodě posílají vždy. Klient sám nevynucuje serverové meze, známé kategorie nebo platnost e-mailu. `jePlatnyEmail` je pouze jednoduchý trim a regex tvaru, bez ověření vlastnictví či doručitelnosti adresy. Připojení kontaktní adresy se nesmí v návodu zaměnit za zaručeně neidentifikovatelný balíček; skutečný exportní allowlist a zacházení s adresou musí doložit serverová vrstva.

Přečtený průvodce volby inicializuje false, ale po GET obnoví dříve uloženou hodnotu, včetně true. Jeho posloupnost je `grant → enable → místní uložení kódu → případný settings PUT`. Chyba posledního kroku nevrací dříve udělený souhlas ani zapnutí. Doplňkový PUT v připnutém průvodci nastane jen při alespoň jedné true volbě. Pokud byly dřívější volby true a člověk obě vypne, tato konkrétní cesta false vůbec nepošle. Pozdější zachycený editor nastavení známé false posílá. Jde o přesný kontext dvou callerů, bez tvrzení skutečného uživatelského incidentu; aktualizaci jejich návodu převezme vlastník obrazovek.

## Cyklus a rozdílné intervalové náhrady

Nové konstanty pojmenují kategorii `cycle`, samostatný účel `data_donation_cycle` a průvodcovský interval jednoho dne. Množina známých volitelných kategorií nyní obsahuje devět položek, seznam známých důvodů 27. Samotné konstanty nezaznamenají souhlas ani neověří nabídku serveru, sběr menstruačních dat nebo běh plánovače.

Modelové `vychoziVyber` zachová dříve uloženou true volbu také pro cycle; současný průvodce ji po načtení znovu vypne a další zapnutí vede přes samostatný text souhlasu. Bez položky účelu v přijatých textech ji ve svém katalogu skryje. Před enable může vedle hlavního souhlasu udělit i tento zvláštní účel; zápisy nejsou jedna transakce. Editor nabídne cycle jen podle již uložené zapnuté volby, aby ji šlo vypnout. Zde jde o přesný caller kontext, celý návod nových obrazovek vzniká samostatně.

`DonationStatus.vychoziInterval` nadále vrátí platný uložený interval 1/7/30, jinak `kDonationDefaultInterval`, od RUN8 B8-M (5. 11. 2026) jeden den, dřív sedm. Používá jej editor. Nový průvodce po GET zachová také platný uložený interval, ale při jeho chybění použije vlastní `kDonationWizardInterval=1`. Před načtením má inicializační hodnotu `kDonationDefaultInterval`, dnes tedy také 1. Obě náhrady mají stejnou hodnotu, jsou to ale dvě samostatné konstanty. Komentář o denním odesílání serveru tuto odlišnost nevysvětluje jako zjištěný runtime stav a není důkazem frekvence skutečného scheduleru.

## Samostatný výsledek odeslání odvolací zprávy

Datový send nadále vrací `DonationSendResult`. Revokační send používá nový `DonationRevocationSendResult` s nullable `revocation`, důvodem chybějící zprávy a třemi nullable počty `dropsDeleted`, `dropsNotFound` a `dropsFailed`. Žádný chybějící počet se nenahradí nulou. `maPocty` je true už při jednom nenull údaji, včetně skutečné nuly; text pak ostatní počty ukáže jako otazníky. Čísla jsou sdělení odpovědi, nikoli místní prověření úplného fyzického úklidu schránky.

Factory má důležité pořadí. Mapové `revocation` parsuje jako vnořený send model. Je-li klíč přítomný s jiným typem nebo null, zpráva zůstane null a kořenový status už nic nezachrání. Pouze při úplně chybějícím klíči může nenull `_str(status)` povolit kompatibilní plochý tvar. Také číselný či whitespace status může této textové podmínce vyhovět. Prázdná mapa `revocation:{}` naopak vytvoří nenull model s neznámými poli.

`odeslano` zkouší jen `revocation != null`. Proto je u prázdné vnořené mapy true; neověří status `sent` ani příjemce. `_akce` může u HTTP návratu bez výjimky vrátit `jeOk=true`, i když vnější DTO má `odeslano=false`. Předvýmazový caller vedle jeOk vyžaduje právě tento getter a jinak nabídne chybu a další pokus. Hlavní karta používá zvláštní text pro odvolání. Tolerantní prázdný či neznámý vnořený model přesto není nezávislým důkazem odeslání; jde o stejný podmíněný zdrojový nález, žádný doložený incident.

`jePripraven` u balíčku zůstává přesné `ready`. Nový `jeKeStazeni` povolí `ready` i `sent`, zatímco `jeOdeslan` připouští nenull `sentAt` nebo `status==sent`. Tento getter pouze zapne nabídku sdílení či náhledu v kartě; nejde o další send ani záruku stažení. V současném serverovém routeru obě čtecí cesty vyžadují ready a stav sent odmítnou HTTP 410. Po úspěšném odeslání služba navíc uklízí místní soubor a náhled. Nabídnutá akce u sent proto může skončit vysvětlenou chybou nedostupného balíčku. Jde o společnou zdrojovou hranici FINDING-DONATION-SENT-DOWNLOAD, bez skutečného pokusu nebo tvrzení o incidentu. Datumová řádka se bez `sentAt` nevypíše, přestože getter vyšel true. Předvýmazový výběr používá vlastní podmínku ready, sentAt null a downloadedAt null; tento výběr nevolá getter jeOdeslan.

## Přesné požadavky a timeouty

Klient má devět pevných kořenů cest. Nad nimi vytváří čtrnáct HTTP operací:

| Metoda | HTTP a cesta | Vlastní tělo či parametr |
|---|---|---|
| getStatus | GET `/api/v1/donation/status` | Bez vlastního těla. |
| putSettings | PUT `/api/v1/donation/settings` | Kategorie, interval a přítomné nové volby. |
| preview | POST `/api/v1/donation/preview` | Jen nenull categories/interval_days. |
| enable | POST `/api/v1/donation/enable` | Kategorie, interval, `adult_and_own_data=true`, verze souhlasu. |
| disable | POST `/api/v1/donation/disable` | Bez vlastního těla. |
| buildPackage | POST `/api/v1/donation/packages` | Bez vlastního těla. |
| listPackages | GET `/api/v1/donation/packages` | Přímý List nebo obálka packages v odpovědi. |
| packagePreview | GET `/api/v1/donation/packages/{id}/preview` | ResponseType.plain. |
| downloadPackage | GET `/api/v1/donation/packages/{id}/download` | ResponseType.bytes. |
| deletePackage | DELETE `/api/v1/donation/packages/{id}` | Bez vlastního potvrzovacího dialogu. |
| revoke | POST `/api/v1/donation/revoke` | `confirm=true`. |
| sendPackage | POST `/api/v1/donation/packages/{id}/send` | ID v cestě, bez vlastního těla. |
| sendRevocation | POST `/api/v1/donation/revocation/send` | Nevybírá konkrétní ID kliknutého balíčku. |
| getDocuments | GET `/api/v1/donation/documents` | Query `lang`; klient jej lokálně nevaliduje. |

Preview nastavuje sendTimeout a receiveTimeout na 30 sekund. Download nastavuje receiveTimeout na tři minuty. Obě send metody nastavují sendTimeout i receiveTimeout na 90 sekund. Ostatní volání přebírají konfiguraci předaného Dio. Tato vrstva nezavádí jeden společný časový limit celé akce včetně následné obnovy, ani vlastní CancelToken, retry nebo offline frontu. Časový wrapper v předvýmazovém calleru je další samostatný mechanismus.

Klient pouze sestavuje HTTP požadavek. Neověřuje lokálně ready stav, vlastnictví nebo kladnost ID u sendPackage. Enable vždy vkládá true do potvrzovacího pole, protože kontrolu checkboxů vlastní caller. Revoke samo nezobrazuje dialog a samo neodesílá zprávu příjemci. Autorizace, souhlas, limity, revokace a skutečné serverové účinky musí mít samostatný serverový důkaz.

## Chyby a kompatibilita rozhraní

`DonationApiChyba.z` zpracuje podporované obálky Dio výjimky. U mapové odpovědi hledá postupně error, detail a kořen. První code/kod a první reason_code se mohou vzít i z různých obálek. Holý text v obálce přijme jako code jen při přísném malém strojovém tvaru; obecný lidský text tím neparsuje. Dio bez response znamená místní důvod spojeni. Ostatní výjimky mají neúplný neznámý popis.

Následné `kodDuvodu` má přesné pořadí:

1. `proStav && statusCode==404` vrátí server_unsupported bez ohledu na další kódy.
2. `noveRozhrani && (404 nebo 405)` vrátí server_unsupported jen tehdy, když chybí code i reasonCode.
3. Přednost má nenull reasonCode.
4. Potom code odlišný od donation_unavailable.
5. Jinak nevime.

Je to klientská klasifikace, nikoli odečet verze serveru. Nový příznak se používá u send akcí a dokumentů. Neznámý nový strojový důvod zůstává textovým kódem pro fallback UI. Původní technická karta chyb se rozšiřuje touto větví; nový duplicitní algoritmus nevzniká.

## Cubit: co chrání pracuje a co se obnovuje

`_akce` okamžitě odmítne pokus při pracuje, bez fronty. Jinak publikuje true, awaituje předanou operaci a vrátí hodnotu nebo mapovaný důvod. Ve finally publikuje false. `_e` brání emit po close; nezruší však již spuštěné HTTP, trezor, soubor nebo share.

Původní pozastavení, tvorba, mazání, sdílení, ukládání nastavení a odvolání obnovují přehled při výsledku jeOk. Nové odesílací metody obnoví přehled po libovolném výsledku _akce, tedy i po chybě nebo odmítnutém souběhu. Null package ID je v odeslatBalicek samostatná dřívější větev bez požadavku a obnovy. Příznak pracuje skončí před navazujícím nacti; další akce se s obnovou může překrýt.

`nacti` vyžaduje status. Jeho chyba přejde do chybové fáze a skončí. Seznam je doplňkový: chyba se zaloguje a použije prázdný seznam. Potom se čte přítomnost místního kódu. Načítání nemá pořadové číslo ani ochranu proti starší odpovědi přepisující novější stav. Původní nález o skryté chybě seznamu zůstává stejnou identitou.

Výsledek `DarovaniVysledek.ok` vzniká z návratu bez výjimky. Datový send DTO nevyžaduje status sent ani platný čas; samostatný revokační DTO má výše popsané vnoření a vlastní getter. Proto může jinak úspěšná, ale neúplná odpověď vyústit v běžnou větu o odeslání. Je to podmíněná zdrojová mez; žádná taková skutečná serverová odpověď zde nebyla odeslána ani pozorována.

## Stažení, místní kód a jejich dílčí účinky

Download vrací bajty a jméno. Neověřuje maximální velikost, úplný hash, šifrování nebo příjemce. Filename z hlavičky sanitizuje, ale sanitizovaný fallback znovu neověří na prázdný text či tečky a nezajišťuje jedinečnost názvu. Samotný klient soubor nezapisuje.

`stahnoutASdilet` nejdřív provede samostatný starší úklid exportů. Pak stáhne bajty, získá adresář, vytvoří jej, zapíše soubor s flush a awaituje sdílecí funkci. Soubor může zůstat i při pozdější chybě pluginu. Výsledek sdílení není potvrzením příjemce. Injektovaný poskytovatel adresáře nemění dřívější samostatné volání úklidu.

Přečtený callee úklidu pracuje v `<temp>/exports`, jen s File položkami. S hodinovou lhůtou maže soubor jen při lastModified přísně před hranicí; rovnost zůstává. Chyby potlačuje a vrací počet úspěšných odstranění. Tato kapitola starý algoritmus ani jeho testy nepřehrává a nevydává komentář o rezervě pro nahrávání za záruku doručení.

`odvolat` po nevyhozeném revoke zkusí smazat místní odvolací kód a obnoví přehled. Nevyhodnocuje revoked==true. Úložiště chybu smazání pouze loguje. Serverový výsledek, místní kopie, případná `.gbrevoke` a pozdější send proto nejsou jedna transakce. Zvlášť je potřeba rozlišit běžný dialog a předvýmazový caller: ten může odvolání provést ještě před následným varováním o účtu a zadáním hesla.

## Ověření a navazující čtení

Samostatné reference obsahují každou definici, čistý prototyp, osm individuálních významů, source SHA a návaznosti. Sedm callback rolí má zachovaných šest starších pojmenování a jednu novou send roli. Typ callbacku vyložený podle callee je výslovně odlišen od unresolved AST podpisu. Každé ze 110 polí má vlastní FIELD kontrakt a nepřičítá se jako funkce.

[Všech 55 ručních příkladů](darovani-dat-mobil-core-priklady.md) jsou zdrojové predikce označené NEPROVEDENO. Starší testové výsledky a canonical důkazy zůstávají u původních zdrojů a běhů; nový testový soubor této změny byl jen přečtený. Nová metadata/link kontrola dokumentačních návrhů není zkouškou mobilní aplikace, serveru, schránky, právního obsahu nebo klinického použití.
