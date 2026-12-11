# Telefonní klient párování Garminu

[Reference](../README.md) · [Uživatelský postup](../../uzivatel/garmin-parovani.md) · [Telefonní stránka](../../technika/garmin-parovani-mobil.md) · [Serverové párování](../../technika/garmin-parovani-server.md)

GarminPairApiClient převádí telefonní akce na čtyři samostatné HTTP požadavky a jejich odpovědi na datové modely. Stránka rozhoduje, kdy uživatel smí pokračovat; klient předává data a chyby. Kód z hodinek, spojka pairing_id, evidovaný device token a místně aktivovaný přístup v hodinkách mají různé role. Telefon tento klient používá pro lookup a confirm, nikoli pro vyzvednutí hodinkového tokenu.

První nalezení kódu ještě neváže účet. Doložená stránka zachytí celý kód, zobrazí model a po výslovném souhlasu předá stejný kód i pairing_id do druhého kroku. Zrušení nevolá confirm. Samotné metody klienta ale dialog, přesnou délku nebo lidský souhlas nekontrolují; za správné pořadí odpovídá volající kód. Lookup navíc spotřebuje serverový limit a má provozní událost, takže tvrzení „nic nemění“ znamená jen nepřiřazení účtu k párovacímu řádku.

| Telefonní metoda | HTTP kontrakt | Co následuje |
|---|---|---|
| lookupPairCode | [POST pair-lookup](../../api/operace/garmin_ciq.md#api-35a24388eb87a438), tělo code po sanitizaci | Model a pairing_id pro potvrzovací dialog; bez místního odpočtu. |
| confirmPairCode | [POST pair-confirm](../../api/operace/garmin_ciq.md#api-3b58522b881b6122), code a beze změny pairing_id | Potvrzená serverová vazba; hodinky vyzvedávají přístup samostatně. |
| listDevices | [GET device-tokens](../../api/operace/auth.md#api-a0a2cc7c212d6754) | Všechny mapovatelné evidované řádky; active filtr má až stránka. |
| revokeDevice | [DELETE device-tokens/{token_id}](../../api/operace/auth.md#api-3857ccb3a0f01ad1) | Volání čeká na odpověď, seznam se obnovuje samostatnou akcí stránky. |

Klient dostává stejnou Dio referenci jako ApiClient přes registraci v injection.dart. Sám nevytváří autentizační hlavičky, neukládá token nebo pairing_id a nevede logovací či telemetrickou větev. To není záruka absence záznamů v celém transportu, interceptoru nebo serveru. Při dokumentování a hlášení potíží používejte pouze syntetické příklady, ne skutečný kód nebo přístupový údaj.

<a id="datovy-kontrakt"></a>
## Pojmenované hodnoty a jejich spotřebitelé

Následující hodnoty jsou skutečné pojmenované literály bez samostatného funkčního těla. Jsou dohledatelné s vlastníkem a spotřebiteli; nevytvářejí další callable definice nebo druhé CALC pravidlo. Ostatní datová pole mají úplný kontrakt v kartách tříd a konstruktorů.

| Hodnota | Vlastník a řádky | Význam | Spotřebitel |
|---|---|---|---|
| kGarminPairAlphabet = ABCDEFGHJKMNPQRSTUVWXYZ23456789 | Top-level, 45 | 31 povolených ASCII znaků. 0/O/1/I/L se neproměňují na podobný znak. | sanitizeGarminPairCode, přes něj formatter pole. |
| kGarminPairCodeLength = 8 | Top-level, 48 | Maximum sanitizace a přesná délka samostatné brány UI. | sanitizeGarminPairCode, stránka _codeComplete. |
| kGarminPairCodeGroup = 4 | Top-level, 51 | Oddělovač se objeví teprve od pátého znaku. | formatGarminPairCode. |
| _kGarminModelLabels | Top-level, 93–121 | 12 produktových a 6 part-number klíčů pro názvy; není to garance kompatibility. | garminModelLabel. |
| GarminPairApiClient._pairBase | Třída klienta, 148 | /api/v1/garmin-ciq. | lookupPairCode, confirmPairCode. |
| GarminPairApiClient._devicesBase | Třída klienta, 149 | /api/v1/auth/device-tokens. | listDevices, revokeDevice. |

Sanitizace vezme prvních osm povolených znaků po převedení na velká písmena. Neúplnost neodmítne sama. Formátovací funkce pouze rozdělí text po čtyřech znacích a sama neodstraňuje znaky ani neomezuje délku. Tyto dvě operace proto mají různé kontrakty. Místní bránu a časové meze již popisuje [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

Mapa modelů převádí známé klíče, jinak ponechá text po trim v původní velikosti písmen. Null a prázdno jsou chybějící popisek; stránka je doprovází výslovným upozorněním. Názvy ani pevný prefix Garmin neověřují vlastníka, pravost hardwaru nebo device_type. Úspěšná hláška preferuje model z confirm odpovědi, s lookupem jej automaticky neporovnává.

## Odpovědní data a částečné výsledky

Lookup drží model, zbývající sekundy a neprůhlednou spojku. Nespouští timer, neověřuje podpis ani nepřevádí zbývající čas na místní deadline. Chybějící HTTP data se v obou POST cestách mapují přes prázdnou mapu; to nevytváří ověřenou platnou odpověď. Nesprávné typy některých polí mohou při castu vyvolat chybu. Pole modelu mají odlišný převod: lookup/confirm je trimují přes společný helper, device řádek String přímo ukládá a trim přichází až při tvorbě názvu.

Seznam zachová pořadí mapových řádků. Nemapové prvky vynechá, vadné hodnoty v mapě však neobchází per-row catch. Prázdný výsledek po null datech není univerzální důkaz, že neexistuje žádný starší přístup. Zobrazení aktivních zařízení používá [stávající CALC-GARMIN-MOBILE-DEVICE-ACTIVE](../../technika/garmin-parovani-mobil.md#device-active): nenull revokace vylučuje, null expirace místně připouští a nenull expirace musí být přísně později než nyní. Rovnost už nevyhoví. Neparsovatelné datum se mapuje na null; to není nově ověřená neomezená serverová platnost.

Odvolání předává serveru ID řádku a ignoruje tělo odpovědi. Klient sám neprovádí rollback, nezavře hodinkový widget a nemaže dříve uložená měření. Při ztracené odpovědi mohl server akci již provést. [Postup obnovení a odpojení](../../uzivatel/garmin-parovani.md) rozlišuje odpověď telefonu, následný seznam a skutečný stav hodinek.

## Jednotlivé definice

<a id="symbol-cb66d56af5819390"></a>
### `sanitizeGarminPairCode`

`String sanitizeGarminPairCode(String raw)`

**ID:** `SYMBOL-cb66d56af5819390` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:64–72`.

**Účel:** Očistí text opsaného párovacího kódu před zobrazením a odesláním.

**Vstupy a výchozí hodnoty:** Povinný String raw; používá abecedu 31 povolených ASCII znaků a maximální délku 8.

**Výstup:** String s nejvýše osmi přijatými znaky, může být kratší nebo prázdný.

**Postup:** Celý vstup převede na velká písmena, prochází split znaků, nepovolené přeskočí a po osmém přijatém znaku skončí. Pomlčky i mezery se odstraní; nevymýšlí náhradní znak za 0/O/1/I/L.

**Stav a vedlejší účinky:** Vytvoří StringBuffer a nový text; nic neukládá, neloguje a neposílá.

**Chyby a meze:** Neověřuje přesnou délku, existenci, expiraci nebo vlastníka kódu. Serverová normalize_code má jiný kontrakt; tento vstupní filtr ji nenahrazuje.

**Volající a souvislosti:** Volají jej obě POST metody a stránkový formatter/_bareCode. Povolení tlačítka vlastní samostatně stránka.

**Životní cyklus a souběh:** Synchronní průchod vstupu; bez cache, hodin a HTTP.

<a id="symbol-ff1d0a8c27f8b0a9"></a>
### `formatGarminPairCode`

`String formatGarminPairCode(String bare)`

**ID:** `SYMBOL-ff1d0a8c27f8b0a9` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:79–83`.

**Účel:** Vloží vizuální oddělovač do podoby kódu v textovém poli.

**Vstupy a výchozí hodnoty:** Povinný String bare; skupina má délku 4. Funkce sama nesanitizuje.

**Výstup:** Do čtyř znaků původní text; od pátého první čtyři, pomlčka a celý zbytek.

**Postup:** Kontroluje délku vůči kGarminPairCodeGroup a skládá dvě substring části. Pomlčku nevkládá už po čtvrtém znaku.

**Stav a vedlejší účinky:** Jen sestavení textu, bez změny controlleru nebo kurzoru.

**Chyby a meze:** Neomezuje délku na osm a nekontroluje abecedu. Nesanitizovaný vstup může mít další pomlčky či nepovolené znaky.

**Volající a souvislosti:** GarminPairCodeInputFormatter nejprve volá sanitize a až potom tento formatter; sám následně staví kurzor na konec.

**Životní cyklus a souběh:** Synchronní formátování při editaci, nikoli serverový hash či validace.

<a id="symbol-17536a607c713fa9"></a>
### `garminModelLabel`

`String? garminModelLabel(String? raw)`

**ID:** `SYMBOL-17536a607c713fa9` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:130–134`.

**Účel:** Připraví rozpoznatelný popisek modelu pro dialog a seznam zařízení.

**Vstupy a výchozí hodnoty:** Nullable String raw a pevná mapa produktových/part-number označení.

**Výstup:** Null pro null nebo text prázdný po trim; známý marketingový název, jinak původní velikost písmen po trim.

**Postup:** Ořeže okrajové bílé znaky. Mapu hledá přes value.toLowerCase(); při nenalezení vrací value, nikoli obecné neznámé zařízení.

**Stav a vedlejší účinky:** Pouze vytvoření popisku, bez identifikace vlastníka či zařízení na síti.

**Chyby a meze:** Mapa není ověřením podpory modelu, hardwaru ani pravosti údaje. Fallback je ořezaný text, ne doslova původní bajty raw.

**Volající a souvislosti:** Lookup.modelLabel, Confirmation.modelLabel a GarminDevice.title. Stránka pro null doplňuje výslovné upozornění.

**Životní cyklus a souběh:** Synchronní čtení konstantní mapy bez aktualizace z internetu.

<a id="symbol-f5ed3929e407b3ce"></a>
### `GarminPairApiClient`

`class GarminPairApiClient`

**ID:** `SYMBOL-f5ed3929e407b3ce` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:143–229`.

**Účel:** Oddělí telefonní HTTP operace párování a správy evidovaných přístupů od UI.

**Vstupy a výchozí hodnoty:** Jedna final reference Dio. Statické route základy jsou /api/v1/garmin-ciq a /api/v1/auth/device-tokens.

**Výstup:** Čtyři Future operace: lookup, confirm, seznam a odvolání; jejich odpovědi mapují zdejší datové modely.

**Postup:** Oba POST odesílají sanitizovaný code, confirm navíc pairing_id. GET mapuje řádky bez aktivního filtru; DELETE předá ID.

**Stav a vedlejší účinky:** Delegované síťové požadavky přes vložený Dio. Třída sama nemá diskovou cache, tokenové úložiště ani vlastní dispose.

**Chyby a meze:** Sama nepřipojuje autentizační hlavičku, nevynucuje dialog, přesnou délku nebo souhlas a nespojuje oba kroky. Chyby transportu/převodu nepohlcuje. Nastavení interceptorů a HTTP chování vlastní předaný Dio.

**Volající a souvislosti:** injection.dart registruje singleton nad apiClient.dio. GarminPairPage používá vloženého klienta nebo GetIt; jde o současné volající vazby, nikoli nové ověření celého DI.

**Životní cyklus a souběh:** Reference žije podle registrace; jednotlivá volání jsou asynchronní bez vlastního cancel tokenu, mutexu, retry či generační ochrany účtu.

<a id="symbol-9f9ce19dca47d706"></a>
### `GarminPairApiClient.new`

`GarminPairApiClient({required this.dio})`

**ID:** `SYMBOL-9f9ce19dca47d706` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:144–144`.

**Účel:** Předá klientovi existující HTTP závislost.

**Vstupy a výchozí hodnoty:** Povinný pojmenovaný dio typu Dio, bez defaultu.

**Výstup:** Nová instance GarminPairApiClient se stejnou referencí Dio.

**Postup:** Konstruktor přiřazuje field formal do final pole; nemá vlastní tělo.

**Stav a vedlejší účinky:** Nekonfiguruje ani neklonuje Dio a neodesílá požadavek.

**Chyby a meze:** Konstrukce neověřuje server, účet nebo přítomnost potřebných interceptorů.

**Volající a souvislosti:** Běžná registrace v injection.dart předává apiClient.dio; stránka může dostat jinou vloženou instanci pro izolované použití.

**Životní cyklus a souběh:** Synchronní konstrukce, bez otevření či uzavření spojení.

<a id="symbol-78827e40a0522b82"></a>
### `GarminPairApiClient.lookupPairCode`

`Future<GarminPairLookup> lookupPairCode(String code) async`

**ID:** `SYMBOL-78827e40a0522b82` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:171–177`.

**Účel:** Vyžádá model a spojku pro následné oddělené potvrzení kódu.

**Vstupy a výchozí hodnoty:** Povinný String code a vložený Dio. Na tělo jde výsledek sanitizeGarminPairCode.

**Výstup:** Future\<GarminPairLookup>; null response.data se mapuje jako prázdná mapa.

**Postup:** POST na /api/v1/garmin-ciq/pair-lookup s JSON code; výsledek předá fromJson. Nevolá confirm.

**Stav a vedlejší účinky:** Jeden vlastní HTTP požadavek. Serverový lookup neváže účet, ale server má samostatný rate limit a provozní log.

**Chyby a meze:** Žádná vlastní délková brána ani catch. Kratší/prázdný výsledek může odejít. Chyby Dio a mapování se předají volajícímu; metoda sama nepřekládá status na českou větu.

**Volající a souvislosti:** Stránka _submit předem kontroluje úplnost a zachytí code do lokální proměnné, potom otevírá dialog. Zrušení brání dalšímu confirm ve stránce, ne uvnitř této metody.

**Životní cyklus a souběh:** Jedno await bez místního odpočtu nebo opakování. Úspěšný lookup neprodlužuje serverovou platnost.

<a id="symbol-03927c02500646ce"></a>
### `GarminPairApiClient.confirmPairCode`

`Future<GarminPairConfirmation> confirmPairCode(String code, String pairingId) async`

**ID:** `SYMBOL-03927c02500646ce` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:196–210`.

**Účel:** Odešle druhý krok, kterým server potvrzuje vazbu párovacího řádku na účet.

**Vstupy a výchozí hodnoty:** Dva povinné String: code a pairingId. Kód sanitizuje, spojku přenáší beze změny, bez trim či vlastní kontroly neprázdnosti.

**Výstup:** Future\<GarminPairConfirmation>; chybějící data odpovědi mapuje přes prázdnou mapu.

**Postup:** POST na /api/v1/garmin-ciq/pair-confirm s code a pairing_id; odpověď zpracuje factory modelu.

**Stav a vedlejší účinky:** Požadavek může změnit serverovou vazbu. Samotný klient nevydává ani neukládá hodinkový token.

**Chyby a meze:** Nemá vlastní catch, rollback, kontrolu lidského souhlasu ani porovnání modelů. Může být zavolán přímo; prázdnou spojku odmítá až serverová validace.

**Volající a souvislosti:** Doložená stránka jej volá pouze po true z dialogu a předává tentýž zachycený code a lookup.pairingId. Širší garance všech budoucích volajících z toho neplyne.

**Životní cyklus a souběh:** Jedno asynchronní volání. Síťová chyba neprokazuje neprovedený serverový commit a potvrzení ještě není vyzvednutí/aktivace v hodinkách.

<a id="symbol-94b8ee706d676d1e"></a>
### `GarminPairApiClient.listDevices`

`Future<List<GarminDevice>> listDevices() async`

**ID:** `SYMBOL-94b8ee706d676d1e` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:216–223`.

**Účel:** Načte evidované přístupy účtu jako modely pro seznam zařízení.

**Vstupy a výchozí hodnoty:** Bez parametrů; používá vložený Dio a route _devicesBase.

**Výstup:** Future nového List\<GarminDevice>, při null data prázdný seznam.

**Postup:** GET /api/v1/auth/device-tokens. whereType ponechá mapové prvky, map callback převádí jejich hodnoty a toList zachová pořadí.

**Stav a vedlejší účinky:** Jeden HTTP GET a vytvoření modelů; nemění dříve uložený UI seznam sám.

**Chyby a meze:** Neodfiltruje odvolané, expirované ani jiný device_type. Nemapové prvky vynechá, ale chybná hodnota uvnitř mapy může shodit mapování celé odpovědi; catch tu není.

**Volající a souvislosti:** Stránka _loadDevices ukládá výsledek nebo zobrazuje chybu. Místní active filtr provádí až _devicesCard přes isActive(now).

**Životní cyklus a souběh:** Bez cache, vlastního zámku a ochrany pořadí současně rozběhnutých GET.

<a id="symbol-180fb7f9967b94d4"></a>
### `GarminPairApiClient.listDevices.@map:1`

`(e) => GarminDevice.fromJson(e.cast<String, dynamic>())`

**ID:** `SYMBOL-180fb7f9967b94d4` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:221–221`.

**Účel:** Převede jeden mapový řádek odpovědi na GarminDevice.

**Vstupy a výchozí hodnoty:** Inferred e je Map<dynamic, dynamic> po whereType; callback uzavírá jen aktuální převod. Nemá default.

**Výstup:** GarminDevice z factory. Celý mapovací výraz je synchronní.

**Postup:** Použije cast<String,dynamic> a předá mapový pohled do fromJson; nevytváří zvláštní opravný seznam klíčů.

**Stav a vedlejší účinky:** Samotný callback nemá síť ani UI mutaci, pouze vznik modelu.

**Chyby a meze:** Cast a typové převody polí mohou vyhodit chybu. Není to per-row best-effort catch ani aktivní filtr.

**Volající a souvislosti:** Předává se do Iterable.map uvnitř listDevices. Kanonické anonymní ID zůstává původní, nevzniká nová pojmenovaná zdrojová metoda.

**Životní cyklus a souběh:** Vyhodnotí se při konzumaci mapovaného iterable pomocí toList, bez await.

<a id="symbol-7ac1049219640b60"></a>
### `GarminPairApiClient.revokeDevice`

`Future<void> revokeDevice(int tokenId) async`

**ID:** `SYMBOL-7ac1049219640b60` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:226–228`.

**Účel:** Požádá o odvolání jednoho evidovaného tokenu.

**Vstupy a výchozí hodnoty:** Povinný int tokenId bez defaultu. Metoda sama nekontroluje kladnost ani vlastníka.

**Výstup:** Future\<void>, tělo odpovědi DELETE nevyhodnocuje.

**Postup:** Await dio.delete\<dynamic> na /api/v1/auth/device-tokens/ plus předané ID.

**Stav a vedlejší účinky:** Jeden síťový požadavek; nemaže historii telefonu ani okamžitě cache hodinek.

**Chyby a meze:** Nemá vlastní catch nebo obnovu seznamu. Transportní chyba nemusí znamenat neprovedené odvolání; oprávnění a commit vlastní server.

**Volající a souvislosti:** Stránka _confirmDisconnect volá po potvrzení uživatelem, poté ukáže zprávu a provede samostatný _loadDevices.

**Životní cyklus a souběh:** Bez vlastní per-device blokace, opakování a polling kontroly; dokončení Future je výsledek zdejšího čekání, nikoli nový end-to-end test.

<a id="symbol-c94b622c24f0f9dc"></a>
### `_deviceModelFromJson`

`String? _deviceModelFromJson(Map<String, dynamic> json)`

**ID:** `SYMBOL-c94b622c24f0f9dc` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:233–237`.

**Účel:** Sdílí čtení volitelného modelu z lookup a confirm odpovědi.

**Vstupy a výchozí hodnoty:** Povinná typovaná mapa, klíč device_model může chybět nebo mít jiný typ.

**Výstup:** Trimovaný neprázdný String, jinak null.

**Postup:** Pouze String projde trim. Jiný typ převede logikou na prázdný text a pak null.

**Stav a vedlejší účinky:** Bez změny vstupní mapy, bez síťového dotazu nebo dohledávání názvu.

**Chyby a meze:** Neověřuje model proti seznamu, nezkouší převést čísla na text a neporovnává dvě odpovědi.

**Volající a souvislosti:** Factory GarminPairLookup.fromJson a GarminPairConfirmation.fromJson. GarminDevice.fromJson má vlastní odlišný přímo castovaný model.

**Životní cyklus a souběh:** Synchronní pomocník bez cache.

<a id="symbol-d9ae0962a12a8d56"></a>
### `GarminPairLookup`

`class GarminPairLookup`

**ID:** `SYMBOL-d9ae0962a12a8d56` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:240–277`.

**Účel:** Drží tři údaje z prvního, ještě nepotvrzujícího telefonního kroku.

**Vstupy a výchozí hodnoty:** Final deviceModel:String?, expiresInSeconds:int a pairingId:String; konstruktor defaultuje null, 0 a prázdný řetězec.

**Výstup:** Model lookup odpovědi a odvozený nullable modelLabel.

**Postup:** Factory čte odpověď; getter odděleně mapuje popisek. Objekt nesleduje běh času ani neprovádí potvrzení.

**Stav a vedlejší účinky:** Pouze paměťové hodnoty, bez vlastní persistence nebo tokenového úložiště.

**Chyby a meze:** Přítomnost objektu ani pairingId neověřuje serverovou platnost nebo souhlas člověka. Hodnota sekund sama není spuštěný odpočet.

**Volající a souvislosti:** lookupPairCode vytváří model; stránka _confirmPairing z něj čte modelLabel a pairingId, zbývající sekundy nepoužívá k místnímu timeoutu.

**Životní cyklus a souběh:** Běžný neměnný datový nosič; po čase se obsah automaticky neaktualizuje.

<a id="symbol-a1b5a2a8281dc0b8"></a>
### `GarminPairLookup.new`

`const GarminPairLookup({this.deviceModel, this.expiresInSeconds = 0, this.pairingId = ''})`

**ID:** `SYMBOL-a1b5a2a8281dc0b8` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:241–245`.

**Účel:** Vytvoří datový nosič lookupu s definovanými výchozími hodnotami.

**Vstupy a výchozí hodnoty:** Volitelné pojmenované deviceModel:String? default null, expiresInSeconds:int default 0, pairingId:String default prázdno.

**Výstup:** Instance GarminPairLookup.

**Postup:** Field formals přiřadí hodnoty, bez těla a kontrol.

**Stav a vedlejší účinky:** Pouze vytvoření objektu; kód ani pairing_id neukládá do externího úložiště.

**Chyby a meze:** Připouští prázdnou spojku, záporné sekundy i chybějící model; není validátor použitelného párování.

**Volající a souvislosti:** Factory fromJson a případné přímé vytvoření modelu; konstanta neznamená serverem potvrzený stav.

**Životní cyklus a souběh:** Synchronní/const možnost, bez hodin a HTTP.

<a id="symbol-560b0f4dec72831c"></a>
### `GarminPairLookup.fromJson`

`factory GarminPairLookup.fromJson(Map<String, dynamic> json)`

**ID:** `SYMBOL-560b0f4dec72831c` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:264–273`.

**Účel:** Převede JSON pole prvního kroku na lokální lookup model.

**Vstupy a výchozí hodnoty:** Povinná mapa s volitelnými device_model, expires_in_seconds a pairing_id.

**Výstup:** GarminPairLookup s trimovaným modelem, celočíselnými sekundami a spojkou.

**Postup:** Model čte helperem. expires_in_seconds castuje jako num? a volá toInt, null dává 0. pairing_id přijme jen String beze změny, jinak prázdno.

**Stav a vedlejší účinky:** Vytvoří objekt, původní mapu nemění.

**Chyby a meze:** Nečíselný nenull údaj sekund vyvolá typovou chybu; není rozsahový clamp. Spojka se nestripuje, neověřuje a neodvozuje z kódu. Žádný catch.

**Volající a souvislosti:** lookupPairCode používá prázdnou mapu při null response.data. Stránka chyby volání překládá samostatně.

**Životní cyklus a souběh:** Synchronní factory; nezakládá timer ani bezpečnou perzistenci spojky.

<a id="symbol-6952d49cef08c055"></a>
### `GarminPairLookup.modelLabel`

`String? get modelLabel => garminModelLabel(deviceModel)`

**ID:** `SYMBOL-6952d49cef08c055` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:276–276`.

**Účel:** Zpřístupní čitelný model pro potvrzovací dialog.

**Vstupy a výchozí hodnoty:** Bez argumentů; čte deviceModel tohoto lookupu.

**Výstup:** Nullable String podle společného garminModelLabel.

**Postup:** Jediná delegace do mapovacího helperu; žádný vlastní fallback nebo stavová změna.

**Stav a vedlejší účinky:** Bez změny deviceModel a bez vyvolání confirm.

**Chyby a meze:** Null znamená chybějící použitelný popisek, ne bezpečně ověřené anonymní zařízení. Nejde o důkaz vlastnictví.

**Volající a souvislosti:** GarminPairPage._confirmPairing jej čte před showDialog a případně doplní upozornění.

**Životní cyklus a souběh:** Synchronní getter bez cache nebo časové expirace.

<a id="symbol-4760bc0c471ace3f"></a>
### `GarminPairConfirmation`

`class GarminPairConfirmation`

**ID:** `SYMBOL-4760bc0c471ace3f` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:280–294`.

**Účel:** Nese volitelný model vrácený druhým telefonním krokem.

**Vstupy a výchozí hodnoty:** Final nullable String deviceModel; konstruktor default null.

**Výstup:** Datový objekt a nullable getter modelLabel. Neobsahuje device token ani ready flag hodinek.

**Postup:** Factory zpracuje model sdíleným helperem, getter pak společnou mapou názvů.

**Stav a vedlejší účinky:** Jen paměťový nosič; sám nepřipojuje ani neodpojuje hodinky.

**Chyby a meze:** Vznik objektu neporovnává lookup model, neověřuje identitu zařízení a není potvrzení aktivace v hodinkách.

**Volající a souvislosti:** confirmPairCode vrací tento objekt. Stránka preferuje jeho modelLabel a při null použije předchozí lookup label; modely neporovnává.

**Životní cyklus a souběh:** Obsah je pevný po vytvoření; není následným pollingem.

<a id="symbol-d67afe1349bfab8e"></a>
### `GarminPairConfirmation.new`

`const GarminPairConfirmation({this.deviceModel})`

**ID:** `SYMBOL-d67afe1349bfab8e` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:281–281`.

**Účel:** Vytvoří nosič modelu z potvrzení.

**Vstupy a výchozí hodnoty:** Volitelný pojmenovaný deviceModel:String? s default null.

**Výstup:** Instance GarminPairConfirmation.

**Postup:** Pouhé přiřazení field formal bez těla.

**Stav a vedlejší účinky:** Nevykonává síťový confirm ani validaci údajů.

**Chyby a meze:** Přímá konstrukce sama není serverová doručenka či důkaz shody modelu.

**Volající a souvislosti:** Factory GarminPairConfirmation.fromJson, případně přímá datová konstrukce.

**Životní cyklus a souběh:** Synchronní/const možnost, bez vlastních zdrojů k uvolnění.

<a id="symbol-1b1a3a6ad8ad59dc"></a>
### `GarminPairConfirmation.fromJson`

`factory GarminPairConfirmation.fromJson(Map<String, dynamic> json)`

**ID:** `SYMBOL-1b1a3a6ad8ad59dc` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:289–290`.

**Účel:** Převede odpovědní model druhého kroku.

**Vstupy a výchozí hodnoty:** Povinná mapa s volitelným klíčem device_model.

**Výstup:** GarminPairConfirmation, model může být null.

**Postup:** Arrow factory deleguje _deviceModelFromJson a předá výsledek konstruktoru.

**Stav a vedlejší účinky:** Jen datová alokace, bez změny mapy nebo klientské preference.

**Chyby a meze:** Ignoruje další odpovědní pole; nečte token, účet či potvrzovací stav a nekontroluje shodu s lookupem.

**Volající a souvislosti:** confirmPairCode ji volá i pro prázdnou náhradní mapu při null response.data.

**Životní cyklus a souběh:** Synchronní převod po dokončení HTTP, bez dalšího čekání.

<a id="symbol-10f4d699f36715ea"></a>
### `GarminPairConfirmation.modelLabel`

`String? get modelLabel => garminModelLabel(deviceModel)`

**ID:** `SYMBOL-10f4d699f36715ea` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:293–293`.

**Účel:** Poskytne čitelný model pro úspěšnou hlášku telefonu.

**Vstupy a výchozí hodnoty:** Bez argumentů; používá deviceModel této confirmation instance.

**Výstup:** Nullable String přes společný mapovací helper.

**Postup:** Jediná delegace do garminModelLabel, shodná s lookup getterem.

**Stav a vedlejší účinky:** Bez persistence a bez porovnání jiných objektů.

**Chyby a meze:** Chybějící popisek není automatické selhání potvrzení a getter sám nezajišťuje fallback na lookup.

**Volající a souvislosti:** Fallback confirmation.modelLabel ?? label provádí až GarminPairPage._confirmPairing.

**Životní cyklus a souběh:** Synchronní getter bez dalšího serverového dotazu.

<a id="symbol-6d7ba6f8e67fb32f"></a>
### `GarminDevice`

`class GarminDevice`

**ID:** `SYMBOL-6d7ba6f8e67fb32f` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:297–359`.

**Účel:** Popíše jeden evidovaný přístup pro zobrazení a případné odvolání.

**Vstupy a výchozí hodnoty:** Final id:int, deviceType:String, nullable deviceModel/deviceId a čtyři nullable DateTime: createdAt,lastSeenAt,revokedAt,expiresAt.

**Výstup:** Datový model s lokálním isActive(now) a českým getterem title.

**Postup:** Factory převádí JSON, _parse čte datum, isActive vyhodnotí revokaci/expiraci a title mapuje model. Nejde o přístupový token.

**Stav a vedlejší účinky:** Jen hodnoty v paměti; nečte hodinky a sám nic neodvolává.

**Chyby a meze:** Neověřuje kryptografickou platnost, správnost ID nebo deviceType. Null po parsování času může změnit místní výsledek, není nově ověřenou serverovou neomezeností.

**Volající a souvislosti:** listDevices vytváří modely. Stránka je filtruje a zobrazuje, před odvoláním předá id do revokeDevice.

**Životní cyklus a souběh:** Údaje jsou snímek odpovědi; bez automatického refresh nebo timeru expirace.

<a id="symbol-a640b9cdda181f4e"></a>
### `GarminDevice.new`

`const GarminDevice({required this.id, required this.deviceType, this.deviceModel, this.deviceId, this.createdAt, this.lastSeenAt, this.revokedAt, this.expiresAt})`

**ID:** `SYMBOL-a640b9cdda181f4e` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:298–307`.

**Účel:** Sestaví jeden datový řádek evidovaného zařízení.

**Vstupy a výchozí hodnoty:** Povinné pojmenované id:int a deviceType:String bez defaultu; ostatní dvě String? a čtyři DateTime? defaultují null.

**Výstup:** Instance GarminDevice se zadanými hodnotami.

**Postup:** Přiřazení field formals bez vlastní normalizace.

**Stav a vedlejší účinky:** Nezakládá serverový záznam a nepřebírá vlastnictví síťového klienta.

**Chyby a meze:** Nevynucuje kladné ID, známý typ, vzájemné pořadí časů nebo neprázdný model.

**Volající a souvislosti:** GarminDevice.fromJson a případné přímé vytvoření. ID je ve volajícím kódu parametrem odvolání.

**Životní cyklus a souběh:** Synchronní/const konstrukce, žádný další životní cyklus.

<a id="symbol-3ab170c89c88b5d0"></a>
### `GarminDevice.fromJson`

`factory GarminDevice.fromJson(Map<String, dynamic> json)`

**ID:** `SYMBOL-3ab170c89c88b5d0` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:325–334`.

**Účel:** Převede řádek device-tokens na lokální model.

**Vstupy a výchozí hodnoty:** Povinná typovaná mapa. id má být num?, řetězcová pole String?; data předává obecnému _parse.

**Výstup:** GarminDevice: chybějící/null id dá 0, device_type dá garmin_ciq, ostatní pole mohou zůstat null.

**Postup:** id převede toInt, řetězce přímo castuje, čtyři časové položky parsuje. Na rozdíl od lookup helperu ukládá deviceModel jako dodaný String bez trim; trim případně udělá až title.

**Stav a vedlejší účinky:** Vytvoření objektu bez změny odpovědní mapy.

**Chyby a meze:** Nesprávný nenull typ id nebo řetězce může vyhodit chybu. Nemá per-row catch, kontrolu kladnosti ani ořezání typu. Neparsovatelné datum skončí null, ne chybovým flagem.

**Volající a souvislosti:** Map callback v listDevices. Další filtrování aktivních řádků je samostatná vrstva stránky.

**Životní cyklus a souběh:** Synchronní factory při konzumaci seznamu, bez I/O.

<a id="symbol-5f1dd3a02b534dce"></a>
### `GarminDevice._parse`

`static DateTime? _parse(dynamic value)`

**ID:** `SYMBOL-5f1dd3a02b534dce` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:337–340`.

**Účel:** Převede volitelný čas odpovědi na místní čas telefonu.

**Vstupy a výchozí hodnoty:** Dynamic value; přijme pouze String neprázdný po trim.

**Výstup:** DateTime převedený toLocal, nebo null při jiném typu, prázdnu či neúspěšném tryParse.

**Postup:** Trim slouží jen kontrole prázdnosti. DateTime.tryParse dostává původní value; úspěšný výsledek se převádí do místní zóny.

**Stav a vedlejší účinky:** Pouze datový převod, bez čtení profilu nebo nastavení časové zóny serveru.

**Chyby a meze:** Nevynucuje explicitní UTC značku a neoznačuje zvlášť chybějící či vadný vstup. Null není nula ani potvrzení neomezené platnosti.

**Volající a souvislosti:** GarminDevice.fromJson pro created_at,last_seen_at,revoked_at,expires_at. Následné časové predikáty musí respektovat nullable výsledek.

**Životní cyklus a souběh:** Synchronní převod jedné hodnoty bez cache a timeru.

<a id="symbol-688769e972f11010"></a>
### `GarminDevice.isActive`

`bool isActive([DateTime? now])`

**ID:** `SYMBOL-688769e972f11010` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:343–348`.

**Účel:** Vybere místně zobrazitelné neodvolané a dosud neexpirované řádky.

**Vstupy a výchozí hodnoty:** Volitelný poziční DateTime? now default null; používá revokedAt a expiresAt instance.

**Výstup:** Bool pro místní filtr, nikoli potvrzení autorizace na serveru.

**Postup:** Jakékoli nenull revokedAt vrací false. Null expiresAt vrací true. Jinak vyžaduje exp.isAfter(now ?? DateTime.now()); rovnost už false.

**Stav a vedlejší účinky:** Čte čas jen pokud je nutné porovnat nenull expiraci, žádné zápisy.

**Chyby a meze:** Nekontroluje deviceType, ID, podpis či skutečný server. Neplatná/parsingem ztracená expirace může dát true; nenull revokace vyloučí i časově budoucí údaj.

**Volající a souvislosti:** GarminPairPage._devicesCard používá where s vloženými hodinami. Stávající CALC-GARMIN-MOBILE-DEVICE-ACTIVE popisuje stejný predikát, nevzniká nový CALC.

**Životní cyklus a souběh:** Vyhodnocení při zavolání, ne automaticky v okamžiku expirace; změna na displeji vyžaduje další build.

<a id="symbol-9e566e8832f2f162"></a>
### `GarminDevice.title`

`String get title`

**ID:** `SYMBOL-9e566e8832f2f162` · **Zdroj:** `mobile/lib/data/remote/garmin_pair_api_client.dart:354–358`.

**Účel:** Vytvoří český popisek zařízení pro řádek i dialog odpojení.

**Vstupy a výchozí hodnoty:** Bez argumentů; nullable deviceModel z instance.

**Výstup:** Garmin plus popisek z mapy, nebo doslovné Hodinky Garmin při null label.

**Postup:** Zavolá garminModelLabel. Neprázdný výsledek předřadí Garmin; jinak použije obecný český fallback.

**Stav a vedlejší účinky:** Pouze text, bez změny modelu, typu nebo přístupu.

**Chyby a meze:** Není lokalizován přes AppLocalizations a neověřuje deviceType. Prefix Garmin není doklad, že řádek skutečně patří podporovaným hodinkám.

**Volající a souvislosti:** GarminPairPage._deviceRow a _confirmDisconnect. Shodný helper názvů používají i oba modely párování.

**Životní cyklus a souběh:** Synchronní getter při sestavení textu, bez nového dohledávání na síti.

## Ručně odvozené příklady

Příklady mají stav **NOT_EXECUTED**. Jde o vysvětlení zdroje, nikoli vykonaný test telefonu nebo serveru.

| Vstup nebo situace | Odvozený místní výsledek |
|---|---|
| Syntetické k7m4-p2xq | Sanitizace K7M4P2XQ, zobrazení K7M4-P2XQ. |
| Pouze 0/O/1/I/L a mezery | Po sanitizaci prázdno, nikoli automaticky opravený platný kód. |
| Čtyři povolené znaky | Formátování ještě nepřidá pomlčku. |
| Přímé formatGarminPairCode s více než osmi znaky | Vloží jednu pomlčku po čtvrtém, zbytek sám nezkrátí. |
| Lookup bez response.data | Model null, sekundy 0, pairingId prázdno; nejde o platný souhlas. |
| expires_in_seconds jako řetězec | Cast num? není textový parser a může vyhodit chybu. |
| Neznámý model s okrajovými mezerami | Fallback zachová text po trim, nikoli neznámé zařízení. |
| Seznam obsahuje číslo vedle mapy | Nemapový prvek se přeskočí. Vadný typ uvnitř mapy má jinou chybovou cestu. |
| revokedAt má libovolnou nenull hodnotu | isActive vrátí false, bez porovnávání času revokace. |
| expiresAt přesně odpovídá now | isActive vrátí false. |
| Datum expirace se nepodařilo parsovat | Null může místně projít jako bez expirace; není to důkaz platnosti serveru. |
| Confirm odpověděl, hodinky ještě neprovedly poll | Telefonní model není důkaz aktivovaného přístupu v hodinkách. |

## Hranice doložení

Celý vlastní mobilní klient a jeho 25 původních identit jsou individuálně popsány. Závislosti se čtou jen pro konkrétní volající, konfiguraci a odpovědní hranice. Starší doklady celé telefonní stránky, serverových případů a hodinkového klienta zůstávají samostatné a nebyly přehrány. Nebyl spuštěn HTTP požadavek, aplikace, Flutter, test, parser/AST, databáze ani zařízení a nevznikl nový snímek. Aktuální kód a skutečně sestavenou či nasazenou verzi rozlišuje [evidence vydání](../../zmeny/vydani.md).
