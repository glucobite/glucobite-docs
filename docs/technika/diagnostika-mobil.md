# Ruční diagnostika a dávková telemetrie telefonu

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/diagnostika.md) · [Hlášení pádů](hlaseni-padu.md) · [Serverové úložiště](diagnostika-vymaz.md) · [Souhlasy](souhlasy-mobil.md)

V telefonu existují tři rozdílné cesty diagnostiky. Ruční export vytváří text pro člověka, ErrorTelemetry ukládá a dávkově posílá technické chyby a CrashReporter může při povoleném souhlasu okamžitě odeslat hlášení pádu. Samostatně existují události chování aplikace přes AppEventLogger a běžnou synchronizaci; nejsou touto frontou.

Vlastník: mobilní provoz a podpora. Stav:95karet celých čtyř mobilních modulů a serverového crash routeru;104mobilních a20serverových izolovaných kontrol. Skutečný telefon,provozní účet,HTTP,SMTP,schránka ani sdílení se nepoužily. Dokumentovanou dostupnost určuje [evidence vydání](../zmeny/vydani.md).

| Cesta | Vznik a odeslání | Místní rozsah |
|---|---|---|
| DiagnosticsService + stránka | Debug výstup do paměti; člověk vybere kopírování/export | Posledních 2000 řádků, na obrazovce 500 |
| ErrorTelemetry | Zápis bez sítě; flush vyžaduje souhlasovou cache a token |200 řádků preferenční fronty, dávka 50 |
| CrashReporter | Při lokálním souhlasu zkusí odeslat hned; při chybě čeká ve vlastní frontě |20 zpráv, samostatný pseudonym a filtr |

## Paměťový log a ruční export

Hlavní inicializace přesměruje debugPrint tak, že zprávu vloží do DiagnosticsService a zavolá původní výstup. Zpráva se rozdělí podle nových řádků. První řádek dostane místní čas HH:mm:ss.SSS, pokračování se odsazuje. Text delší než 2000 znaků se ořízne s označením; čas a značka ořezu jsou navíc. Při překročení 2000 řádků odpadne nejstarší.

Buffer obsahuje původní text v paměti. Společný redactTechnical se používá až při čtení výpisu a přípravě vybraných částí exportu. Není to trvalý systémový log Androidu a po novém běhu aplikace nemusí obsahovat dřívější událost. Automatické zobrazení není živý stream; tlačítko Obnovit načte nový snapshot.

Celý souhrn obsahuje místní a UTC čas,sestavení,platformu,stav synchronizace,technické údaje background běhu,stav ErrorTelemetry,NFC log a všechny dostupné řádky bufferu. Čas cyklu služby se v něm výslovně odlišuje od času skutečného CGM měření. Časy jednotlivých oddílů nejsou jeden atomický snímek. Pád čtení jedné oblasti vytvoří její zprávu o nedostupnosti a další oblasti mohou pokračovat.

Logy,NFC a chyby procházejí redakcí. Vybrané technické preference background stavu se vypisují přímo; celý hotový souhrn se ještě jednou globálně nefiltruje. Proto nemá smysl slibovat, že libovolný neočekávaný text nikdy neopustí export. Ruční návod vyžaduje prohlédnutí obsahu před předáním.

Kopírovat předá celý report systémové schránce. Export vytvoří dočasný UTF textový soubor se sekundovým UTC časem v názvu a otevře Share. Obejde 500řádkový limit zobrazení. Busy chrání souběh kopírování/exportu jedné stránky a UI zakáže obnovu; služba sama neblokuje jiné instance. Vytvořený soubor se zde po zrušení sdílení ani chybě nemaže. Po odchodu ze stránky může rozběhnutý export dál zapsat soubor a otevřít sdílení, protože po čekání na report není před těmito kroky kontrola mounted. Návrat Share není potvrzením převzetí příjemcem.

[Reference ruční diagnostiky](../reference/mobile/diagnostika.md) obsahuje všechny 16symboly služby a15symbolů stránky.

## Jak vznikne technická událost

Flutter handler zapisuje source flutter_error/fatal, zóna zone_error/fatal a platform dispatcher vlastní zdroj. HTTP helper má bez explicitní severity error při statusu>=500, jinak warning. Background helper připojí pojmenovaný code. Řetězec manual u obecného recordError není důkaz ručního stisku člověka. Fatal je zde klasifikace volajícího, nikoli nezávislý doklad ukončení procesu.

Record sestaví položku a awaituje zápis do preferencí; síť nevolá. Volající mohou tento Future nečekat. Souhlas při zápisu nekontroluje: místní fronta může vzniknout i ve stavu unknown. Její odeslání řídí až flush. Při chybě se zapíše debug hlášení a výjimka se nepřenese volajícímu.

Položka nese UTC occurred_at, UUID idempotency_key, occurrence_count1,source,severity,druh chyby a volitelné technické rozměry. První řádek druhu je redigován a omezen na 80 znaků, error_code na 60. Detail omezuje message 600,stack 4000,response excerpt600 a context 300. Metoda je uppercase,endpoint ztratí doménu/query/fragment a číselné či dlouhé hex segmenty se nahradí. Přímý screen,source a severity touto redakcí neprocházejí; volající musí dodržet technický kontrakt.

Router běžně nastavuje aktuální obrazovku normalizační funkcí: lowercase,čísla/hex na id,omezené znaky a délka 60. Ani tato funkce nepozná libovolné jméno v textovém segmentu. URL šablona má obdobně limit 120 a nezaručuje odstranění všech textových identifikátorů. Verze aplikace se přidá, jen pokud ji DeviceContext již zná; kategorický kontext zařízení se pak řeší jednou pro dávku.

## Slučování a kapacita fronty

Otisk podobnosti tvoří druh,kód,HTTP status,endpoint,screen a source. Message,stack,severity a HTTP metoda součástí nejsou. Při shodě do 10 minut se zvýší počet původního řádku, ale první čas,detail a UUID zůstávají. Dvě různé hlášky stejného typu se proto mohou spojit; uchovaný detail nemusí popisovat poslední výskyt.

Hledá se odzadu. Příliš starý nebo neparsovatelný čas nalezené shody hledání ukončí. Budoucí uložený čas projde, protože rozdíl není větší než okno. Nová položka nad kapacitu 200 odstraní nejstarší řádky a zvýší dropped. Počet ve healthSnapshot znamená řádky,nikoli všechny sloučené výskyty. Read/modify/write preferencí nemá v tomto modulu atomickou transakci pro všechny isoláty.

## Povolení přenosu, dávky a odklady

Flush nejprve získá instanční zámek a uloží čas pokusu. Potom posuzuje místní souhlas:

- False znamená revoked a odstraní čekající frontu.
- Chybějící nebo nečitelná hodnota,neparsovatelný čas a true starší 45 dnů znamenají unknown: neodesílá se,fronta zůstává.
- True s přijatým časem dovolí další kontroly. Přesně 45 dnů je ještě přípustné; budoucí čas se samostatně neodmítá.

Dále musí uplynout nextAttempt,musí existovat fronta a neprázdný přístupový token. Token se neobnovuje a nepřebírá z obyčejných preferencí. Bez něj tato cesta nic neposílá. DeviceContext je best effort; jeho chyba přenos bez kontextu nezablokuje.

Počáteční seznam se dělí po 50řádcích. Poškozený JSON se do payloadu nepřidá. POST používá samostatného HTTP klienta s12s timeoutem,nikoli Dio s interceptorem této telemetrie. Souhlas se uvnitř dávkové smyčky znovu nečte: změna cache po první dávce nezastaví automaticky druhou dávku již načteného seznamu. Izolovaná kontrola s51řádky tento sled potvrdila. Server má vlastní souhlasovou bránu; tím se však neruší potřeba přesně popsat místní chování.

| Výsledek HTTP | Místní rozhodnutí |
|---|---|
|2xx | Dávka dokončená,její počty lze odečíst. |
|400/422 | Dávka také dokončená k odstranění; vadné položky se nemají posílat donekonečna. |
|403 | Cache se nastaví false s aktuálním časem a fronta se smaže. |
|Jiný kód,výjimka,timeout | Smyčka se zastaví a neodeslaný zbytek zůstane. |

Po přenosu se preference znovu načtou. Potvrzený počet se odečte od nynějšího počtu stejného idempotency_key. Nově přibylé výskyty zůstanou s novým UUID; řádek přidaný mezitím zůstane také. Tím se snižuje ztráta souběžných přírůstků. Validní objekt bez idempotency_key ovšem nemá odečitatelnou identitu a může zůstat i po2xx; běžný builder tento klíč vytváří.

Jakýkoli posun původním seznamem resetuje failures/nextAttempt a nastaví lastSent. To zahrnuje odstraněné 400/422 a čistě poškozenou dávku bez HTTP. Také částečný úspěch první dávky a selhání další vede na reset čítače. Název „Poslední úspěšné odeslání“ v ručním výpisu je proto nutné vykládat jako tento místní údaj,o skutečném přijetí nerozhoduje sám.

Při nulovém posunu přenosového cyklu naroste failures a odklad činí 1,2,4,8,16,32,64,128minut a od devátého neúspěchu 360minut. Nenastavuje samostatný timer. Běžné flushIfDue navíc připustí pokus nejdříve po 15minutách od posledního flush; krátké počáteční odklady tak nejsou přesným harmonogramem nových požadavků. Přímé flush tento 15minutový interval obchází,ale respektuje nextAttempt.

## Souhlas,výmaz a meze důkazu

UpdateConsentCache ukládá stav a čas sekvenčně; false potom smaže frontu. Chyby zachytává,nejde o transakci. Při startu se po zjištění přihlášení nejprve zkusí obnovit souhlasy a potom flush. Selhání obnovy ponechá starou cache; pokud je ještě považovaná za platnou,flush ji může použít. To se nesmí popsat jako povinnost úspěšného živého GET před každým odesláním.

Dodatečné purgeServerSide posílá DELETE s tokenem a12s timeoutem,ale stav odpovědi nekontroluje. Návrat bez výjimky tedy neprokazuje výmaz. Samostatné serverové odstranění historie také není odvoláním souhlasu; podrobnosti obsahuje [diagnostické úložiště](diagnostika-vymaz.md).

104 kontrol vykonalo původní tři služby,společný redakční pomocník a čtyři řídicí metody diagnostické stránky. Byly ověřeny normalizace,kapacity,slučování,odčítání výskytů,HTTP kódy,odklady,zrcadla,částečné chyby,ruční kopírování/export přes paměťové náhrady a odchod ze stránky. Widgetové stromy,OS sdílení,skutečné úložiště a více isolátů nejsou tímto potvrzené. Dalších 20 kontrol se týká [serverového crash handleru](hlaseni-padu.md).

[Příjem diagnostiky a kontext zařízení](diagnostika-prijem.md) podrobně dokládá odpověď HTTP 201 s odmítnutými položkami. Mobilní fronta tuto odpověď považuje za vyřízenou, přestože server nic neuložil; původní serverová odpověď byla ověřena také proti původnímu mobilnímu flush.

[Události používání aplikace](udalosti-aplikace.md) jsou samostatná větev s payloadem, který může nést klinický kontext, a se souhlasem care_analytics. Jejich přenos vyhodnocuje odmítnuté indexy; pravidla technické ErrorTelemetry na něj nelze přenášet.
