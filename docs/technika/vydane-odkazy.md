# Vydané odkazy: serverový stav a URL v telefonu

[Technika](README.md) · [Vytvoření reportu](export-obrazovka.md) · [Uživatelský postup](../uzivatel/report-a-sdileni.md#vydané-odkazy) · [Reference 37 definic](../reference/mobile/vydane-odkazy.md)

Seznam vydaných odkazů spojuje dva různé podklady. Server zná záznam tokenu, jeho stav, platnost a evidované přístupy. Telefon může mít samotnou veřejnou adresu, kterou dostal při vydání. Serverový seznam adresu znovu neposkytuje. Chybějící místní URL proto brání dalšímu sdílení z tohoto telefonu, ale nebrání pokusu o zneplatnění vlastního odkazu podle ID.

Kapitola vychází z celých souborů `vydane_odkazy_repository.dart` a `vydane_odkazy_page.dart`, porovnaných se snímkem 20. října 2026. Jejich obsah se od předchozího snímku nezměnil. Vybrané původní metody byly vykonány s náhradami sítě, úložiště a UI v paměti. Skutečný trezor, server, účet ani telefonní dialogy tím nejsou ověřené.

## Cesta dat

```mermaid
sequenceDiagram
    participant U as Uživatel
    participant P as Stránka Vydané odkazy
    participant R as Repository
    participant S as Server API
    participant T as Trezor telefonu
    U->>P: Otevře seznam nebo jej obnoví
    P->>R: nacti()
    R->>S: GET /api/v1/export/tokens
    S-->>R: Metadata a serverový stav
    R->>T: Přečte mapu ID → URL
    alt Úložiště čitelné
        T-->>R: Zapamatovaná URL
    else Chyba nebo nečitelný obsah
        T-->>R: Náhradní prázdná mapa
    end
    R-->>P: Metadata doplněná o dostupná URL
    U->>P: Zneplatnit a potvrdit
    P->>R: zneplatni(id)
    R->>S: POST /tokens/id/revoke
    S-->>R: Odpověď nebo chyba spojení
    P->>R: Po úspěšné odpovědi znovu nacti()
```

Textový průchod: otevření stránky automaticky načte metadata, potom repository čte místní mapu a spojí položky podle řetězcového ID. UI zobrazí seznam bez vlastního filtrování vypršelých položek. Při odvolání nejprve požaduje potvrzení, odešle POST a po úspěšné odpovědi obnoví seznam. Metadata i odvolání používají stejný `Dio` jako přihlášený `ApiClient`; místní mapu server nečte.

## Co repository přijímá

| Údaj | Zpracování v mobilu | Důležitá mez |
|---|---|---|
| `odkazy` | Musí být seznam | Chybějící nebo jiný typ znamená prázdný výsledek bez zvláštní chyby |
| Jedna položka | Musí být mapa s `id` typu `int` | Ostatní se přeskočí; záporné ID se zde neodmítá |
| `period_days`, `access_count` | Celá čísla, jinak 0 | Náhradní nula může skrýt neznámý údaj |
| Časy | Textový převod, `DateTime.tryParse`, místní pásmo | Nečitelné datum je `null`; model sám neověří pořadí časů |
| `stav` | Řetězec `aktivni`, `vyprsel`, `zneplatnen`; ostatní řetězce nebo null jsou neznámé | Číselný či jinak neřetězcový stav vyvolá chybu celého načtení |
| `excluded_sources` | Prvky seznamu se převedou na řetězce | Nevaliduje známé klíče ani nelokalizuje jejich názvy |
| URL | Vyhledání v místní mapě podle ID | Není součástí serverové odpovědi seznamu |

Výsledný seznam je `List.unmodifiable`, ale to není hluboké zmrazení každého vnořeného objektu. Stránka nevytváří vlastní stránkování. Serverový limit a odstraňování starších expirovaných záznamů popisuje [návod](../uzivatel/report-a-sdileni.md#vydané-odkazy); prázdný seznam proto není spolehlivý dlouhodobý výrok „nikdy jste žádný odkaz nevydali“.

Podobně text **Zatím nikdo neotevřel** vychází z `accessCount == 0`. V korektní úplné odpovědi jde o serverem evidovanou nulu. Při chybějícím či nesprávně typovaném poli však parser vyrobí stejnou nulu. Ani platný počet nevyjadřuje počet různých osob nebo potvrzení přečtení lékařem.

## Jak funguje místní mapa URL

`FlutterSecureStorage` používá klíč `report_odkazy_v1`. JSON mapa spojuje ID tokenu s URL. Zápis `zapamatujUrl` odmítne ID nejvýše nula a prázdný řetězec URL, jinak přečte celou mapu, přidá položku a přepíše ji. Výjimku jen oznámí do ladicího výstupu. Samotné vytvoření reportu tím nemá selhat.

Čtení `_nactiUrl` také potlačuje chyby. Null, prázdný obsah, neobjektový JSON nebo výjimka znamenají prázdnou mapu. U platného objektu ponechá jen řetězcové hodnoty, včetně prázdného řetězce. Neověřuje formát URL. To má dva doložené důsledky:

1. Když čtení selže, ale následující zápis nového URL uspěje, nová mapa může obsahovat jen novou položku. Předchozí položky zůstanou serverově evidované, telefon však může ztratit jejich URL.
2. Dva souběžné zápisy nemají vlastní zámek. V řízené RAM zkoušce oba přečetly tutéž původní mapu a poslední zápis přepsal jednu z nových položek.

Jde o doložené chování původní metody nad náhradou úložiště, nikoli zjištěnou událost na konkrétním telefonu. Klíč úložiště neobsahuje ID účtu. Tato kapitola nepřezkoumává celý tok odhlášení a přepnutí účtu, proto z této vlastnosti nevyvozuje zpřístupnění odkazů jinému účtu.

## Stav karty a dostupnost akcí

`VydanyOdkaz.jdeSdilet` vyžaduje serverový stav aktivní a nenull URL. Prázdný řetězec by podmínku také splnil; běžný zápis ho odmítá, čtenář existující mapy však ne. Getter nezkoumá místní hodiny. `jdeZneplatnit` dovoluje aktivní i neznámý stav a nevyžaduje URL.

Zbývající čas se počítá z `expiresAt` vůči hodinám telefonu. Záporný výsledek se omezí na nulu, chybějící datum zůstane neznámé. Karta nemá časovač, který by automaticky obnovoval text nebo stav. Může tedy do dalšího načtení ukazovat serverový stav z dřívější odpovědi. Platnost nového otevření veřejného odkazu posuzuje server.

Formát času seznamu je samostatný od nabídky nově vytvořeného reportu. Používá celé dny od 48 hodin, celé hodiny od jedné hodiny a jinak celé minuty. Ve zdejším zdroji zůstává tvar „2 dní“; český plurál opravený v `ExportPage` tento getter nepoužívá.

## Načtení, obnova a odvolání

Stránka má větve načítání, chyby, prázdného výsledku a seznamu. Při chybě nabídne **Zkusit znovu**. Obal `RefreshIndicator` předává obnovení metodě `_nacti`. Ovládání gesta u krátkého obsahu a na konkrétním telefonu čeká na samostatný průchod.

Odvolání má potvrzovací dialog. Po potvrzení se ID vloží do množiny `_pracuji`, která zakáže akce dané karty. Metoda nepřidává vlastní zámek proti přímému souběžnému volání. Po skončení ID odstraní. Pokud stránka zanikne, `mounted` zabrání pozdějším změnám jejího stavu; již odeslaný POST tím není zrušen.

Je nutné odlišit **výsledek POST odvolání** od **výsledku následného obnovení**. `_nacti` zachytí chybu interně, takže po úspěšné odpovědi POST a chybě GET může stránka zobrazit úspěšné „Odkaz byl zneplatněn.“ a současně chybu seznamu. Tato kombinace neprokazuje úspěšné načtení nového stavu.

Při chybě POST obsahuje náhradní hláška tvrzení „platí dál“. To není jisté, když server změnu přijal, ale odpověď se ztratila. Izolovaná zkouška tento rozdíl ukazuje výslovnou náhradou serveru, která nejprve nastaví odvolání a potom vyhodí chybu spojení. V takové situaci je správným uživatelským postupem obnovit seznam a ověřit stav; samotnou chybu nelze vydávat za potvrzení trvající platnosti.

Odvolání navíc neodstraní příjemci už uložený report. Ani text dialogu o okamžitém zneplatnění nemění serverové omezení již ověřeného rozběhnutého požadavku. [Přístup k reportům a cache](reporty.md) vysvětluje příslušné hranice.

## Ověření a související moduly

Společné dokumentační ověření návazností exportu má 50 úspěšných izolovaných kontrol. Pro tuto dvojici souborů ověřuje stavové gettery, čtení a zápis mapy, parsování seznamu, chyby odvolání, obnovení a odpověď po odchodu. Vnější služby jsou RAM náhrady. Dialogové buildery, akce sdílení, skutečná autentizace, účinky trezoru a telefonní render se nevykonaly.

Význam všech 37 definic včetně callbacků obsahuje [reference](../reference/mobile/vydane-odkazy.md). Přípravu dat před vydáním doplňuje [volba nepoužívaných zdrojů](report-nepouzivane-zdroje.md), náhled [modely reportu](report-nahled-modely.md) a celý uživatelský průchod [report a sdílení](../uzivatel/report-a-sdileni.md).
