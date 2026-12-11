# Výběr JSON dokumentu na Androidu

[Technika](README.md) · [Návod importu](../uzivatel/import-katalogu.md) · [Importní obrazovka](import-katalogu-obrazovka.md) · [Úplná reference 17 částí](../reference/mobile/json-picker-android.md)

Plugin JsonFilePickerPlugin zprostředkuje jednorázové načtení souboru pro import katalogu. Android poskytne dokument, plugin přečte název a bajty a Flutter teprve zkontroluje příponu, formát a položky. Výběrem souboru se nic neimportuje na server a nevytváří se jídlo ani dávka.

Vlastník: mobil / import katalogu. Stav: implementováno v dokumentovaném zdroji; [dostupnost sestav](../zmeny/vydani.md) je vedena samostatně. Celý nezměněný Kotlin modul prošel 81 kontrolami na JVM s paměťovými náhradami Androidu a Flutteru. Skutečný poskytovatel dokumentů, jeho oprávnění, telefon a platformní přenos nebyly vykonány.

## Od tlačítka k náhledu

~~~mermaid
sequenceDiagram
    participant D as Importní stránka / Dart
    participant P as Nativní plugin
    participant A as Android / poskytovatel
    D->>P: pickJson
    P->>A: ACTION_OPEN_DOCUMENT
    A-->>P: výsledek a URI
    Note over P: pending se zde uvolní
    P->>A: zobrazovaný název a stream
    A-->>P: obsah nebo chyba
    P-->>D: name + bytes / null / chyba
    Note over D: přípona, limit, JSON, položky
    D->>D: náhled před odesláním
~~~

MainActivity registruje plugin v configureFlutterEngine. KanalVyberSouboruJson volá pickJson na kanálu com.glucobite/json_file. Odpověď obsahuje name a bytes, bez místní cesty; null znamená zrušení. URI zůstává uvnitř nativní části.

Nabídka používá ACTION_OPEN_DOCUMENT, CATEGORY_OPENABLE, typ */* a MIME nápovědu pro JSON, prostý text a obecný binární obsah. Kód neověřuje příponu ani skutečný obsah. Nenastavuje trvalý přístup, nic do dokumentu nezapisuje a neukládá jeho kopii do katalogu. Dostupné poskytovatele souborů určuje systém telefonu.

## Pořadí chyb a ukončení

| Situace | Odpověď pluginu | Navazující chování Dartu |
|---|---|---|
| Jiná metoda než pickJson | notImplemented | Tento klient ji běžně nevolá |
| Není připojená Activity | NO_ACTIVITY | Obecná chyba výběru |
| Čeká jiný výběr | BUSY | Obecná chyba výběru |
| Spuštění výběru vyhodí Exception | NO_PICKER; pending se uvolní | Výběr není dostupný; náhradou je schránka |
| Zrušení nebo chybějící URI | success(null) | Bez nového dokumentu |
| Výsledek bez aktuální Activity | NO_ACTIVITY | Obecná chyba výběru |
| Více než 1 MiB obsahu | TOO_LARGE | Soubor je příliš velký |
| Selhání čtení názvu či bajtů | READ_FAILED | Obecná chyba výběru |

Activity se kontroluje před BUSY. Cizí requestCode plugin odmítne hodnotou false; vlastní bez čekajícího výsledku spotřebuje hodnotou true. Druhé doručení tedy samo nezavolá původní result podruhé.

Zprávy poskytovatele mohou vstoupit do nativního varování a platformní chyby. Dart je převádí na obecný kód; tato cesta nevytváří sanitizovaný provozní export. Chyby mimo zachycené Exception nemají vlastní zotavení.

## Název, velikost a paměť

Čtení nejprve dotáže pouze DISPLAY_NAME. Chybějící cursor, prázdný cursor či null název vedou na prázdný text. Výjimka v tomto kroku zastaví pokus ještě před otevřením obsahu. OpenInputStream musí vrátit stream; null vede na READ_FAILED. Cursor i otevřený stream se uzavírají pomocí use.

Přesně 1 048 576 bajtů je přijato; 1 048 577 již odmítnuto. Čte se po blocích nejvýše 16 384 bajtů a součet se ověřuje až po jejich přečtení. Nadlimitní blok nevstoupí do výstupního bufferu, ale poskytovatel může vydat až 1 MiB + 16 KiB. Hranice byla ověřena na syntetických streamech; komentář o jediném bajtu navíc není přesný.

Nativní vrstva přijme prázdný obsah i jinou příponu. Až [importní stránka a parser](import-katalogu-obrazovka.md) rozhodnou, zda jde o katalog. Prázdný DISPLAY_NAME může odmítnout jinak platný JSON; náhradní cestou je vložení samotného textu ze schránky.

Limit velikosti souboru není maximem celkové spotřeby paměti: existuje pracovní blok, rostoucí buffer a kopie toByteArray. Smyčka nemá časový limit; při opakovaném read=0 pokračuje.

## Životní cyklus a souběh

Pending chrání pouze čekání na systémovou volbu. OnActivityResult jej smaže **před čtením bajtů**. Během prvního čtení proto lze otevřít druhý výběr a odpovědi mohou doběhnout v jiném pořadí. Importní stránka navíc nemá vlastní generaci načítání; související hranice je popsána v jejím průchodu.

Odpojení Activity odstraní listener a vazbu, ale čekajícímu výsledku nevrátí null ani chybu. Při změně konfigurace se použije stejný úklid a opětovné připojení obnoví listener. Pokud se výsledek již nedoručí, plugin nemá timeout, který čekání dokončí.

Odpojení enginu odstraní handler; samo nevyčistí pending ani Activity listener. Rozběhlé vlákno drží původní Activity a Result. Po čtení tuto Activity požádá o doručení na UI vlákno bez nové kontroly attachmentu. Test prokázal volání i po obou odpojeních; neprokazuje úspěšné doručení zaniklému skutečnému enginu.

## Co ověření dokládá

Kontroly vykonaly původní Kotlin včetně Thread, větvení, byte bufferů a use. Pokryly zrušení, opakování, pořadí chyb, hranici limitu, null metadata, výjimky, uzavření zdrojů, odpojení a souběh. Náhrady zaznamenaly požadavky na Android a držely UI callbacky v řízené frontě.

Nebylo ověřeno vykreslení systémového pickeru, chování Drive či jiného poskytovatele, rekreace Activity na telefonu, platformní kodek ani import na server. Pro ně zůstává stav „průchod čeká“.
