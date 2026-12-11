# Jak chyba Health Connect projde do GlucoBite

[Použití Health Connect](../uzivatel/health-connect.md) · [Služba aplikace](health-connect-sluzba.md) · [Údržba knihovny](../vyvoj/health-fork.md) · [Vlastní symboly](../reference/android/health-fork.md)

Vlastník: mobilní a nativní integrace. Platnost: [matice vydání](../zmeny/vydani.md). Popis byl porovnán s celými čtyřmi upravenými Kotlin soubory, Dart mostem a konkrétními volajícími. Nejde o nový build, test na telefonu ani klinickou revizi.

## Úloha knihovny

Knihovna `health` převádí volání Dartu na Android Health Connect. GlucoBite používá místní kopii přes `dependency_overrides`, takže verze v běžném seznamu závislostí sama neurčuje skutečný obsah. Vlastní změny se týkají zachycení nativní chyby, významu chybové odpovědi při čtení a konfigurace sestavení. Nepřidávají zdravotní metriku, dávkovací algoritmus ani záruku dostupnosti alarmů.

```mermaid
sequenceDiagram
    participant S as Služba GlucoBite
    participant D as Převzaté Dart Health
    participant P as Android plugin
    participant H as Health Connect
    S->>D: _readGroup: typy a časové okno
    loop jednotlivé typy skupiny
        D->>P: flutter_health / getData
        P->>H: oprávnění, stránky záznamů
        alt čtení a převod uspějí
            H-->>P: záznamy, případně žádné
            P-->>D: seznam map
        else Throwable uvnitř chráněného těla
            P-->>D: error HEALTH_CONNECT_NATIVE
            D-->>S: výjimka celé skupiny
            Note over S: skupina do failed; její metriky zůstávají neznámé
        end
    end
    Note over S: teprve další služba rozhodne o cache a odeslání
```

Výjimka jednoho typu ve skupině spánku přeruší převzaté postupné čtení skupiny; dříve získané typy této skupiny se nevrátí jako úplný úspěch. Jiné skupiny se v aplikaci čtou odděleně. Při selhání všech šesti skupin vrací denní služba pro dnešek dostupnou cache a pro minulý den `null`. To není nově získané měření. Podrobnosti v [referenci služby](../reference/mobile/health-connect-sluzba.md).

<a id="calc-hc-native-failure-contract"></a>

## Technické pravidlo: seznam, chyba a neznámý údaj

Tato karta popisuje technický kontrakt, nikoli nový klinický výpočet. Navazuje na existující [pravidlo nuly kroků](health-connect-sluzba.md#calc-hc-mobile-step-zero) a [postup doplňování](health-connect-popredi.md#calc-hc-foreground-progress).

| Situace | Nativní výsledek `getData` | Co smí znamenat v aplikaci |
|---|---|---|
| Oprávněný typ, platné čtení bez záznamu | `success([])` | Absence záznamů pro tento dotaz; nula je až výsledek pravidel aplikace. |
| Typ není v mapě povolených typů | `success([])` | Může jít o chybějící oprávnění nebo neznámý typ, nikoli naměřenou nulu. |
| Selže systémový dotaz, další stránka nebo převod uvnitř `try` | `error(HEALTH_CONNECT_NATIVE, zpráva, null)` | Skupina čtení selhala; její odvozené metriky nesmějí vzniknout jen z prázdného náhradního seznamu. |
| Selže zpracování argumentů před `launch` | Není kryto vnitřním `try` | Nelze přislíbit stejnou chybovou cestu. |
| Chyba unikne do handleru scope | Diagnostický log | Handler nezná konkrétní `Result`; není to doručená odpověď Dartu. |

Vstupní `dataTypeKey` je řetězec typu knihovny. `dataUnitKey` je volitelná jednotka pro převod, `startTime` a `endTime` jsou celé milisekundy Unix epoch, `recordingMethodsToFilter` je seznam kódů metod zápisu, které se mají filtrovat. Nativní metoda vyžaduje časové hodnoty a seznam přes `!!`; jejich kontrola i vytvoření `Instant` probíhají před chráněným tělem. Způsob validace intervalu je delegován dále poskytovateli; vlastní fork nepřidává horní rozsah ani početní omezení.

`getData` nejprve zjistí přidělená oprávnění. Pro běžný typ načte první i všechny navazující stránky podle `pageToken` a až potom převádí záznamy. Pro trénink a spánek používá specializované převody; trasa cvičení má vlastní větev s předčasnou odpovědí. Paměť roste se záznamy a převedenými mapami; vlastní limit počtu stránek ani času zde není. Závada pozdější stránky nevrací částečně shromážděný seznam jako úplný úspěch. Tato smlouva neznamená, že všechny pomocné dotazy uvnitř převzaté knihovny mají stejné stránkování nebo stejnou chybovou odpověď.

Prázdný seznam sám nestačí k rozhodnutí o nule. Aplikace uchovává vedle dat také `readFailed` a zvlášť zjištěný přístup READ_STEPS. Jejich společné vyhodnocení brání tomu, aby tep použitý jako svědek aktivity změnil selhání kroků na skutečně naměřenou nulu. Výsledná `null` znamená neznámý údaj, nikoli nulovou aktivitu. Nejde o potvrzení úplnosti dat zdrojových hodinek ani o klinické zhodnocení pohybu.

## Sedm administrativních operací

| Operace | Úspěch v nativní vrstvě | Zachycená chyba | Další převzatý Dart obal |
|---|---|---|---|
| `hasPermissions` | `containsAll` připravených oprávnění | `safeReplyError` | Chyba se předá volajícímu; předem kontroluje délky explicitních seznamů. |
| `isHealthDataHistoryAvailable` | Shoda feature status s dostupností historie | `safeReplyError` | Při chybě vrací `false`. |
| `isHealthDataHistoryAuthorized` | Obsahuje permission historie | `safeReplyError` | Při chybě vrací `false`. |
| `isHealthDataInBackgroundAvailable` | Shoda feature status s dostupností pozadí | `safeReplyError` | Při chybě vrací `false`. |
| `isHealthDataInBackgroundAuthorized` | Obsahuje permission pozadí | `safeReplyError` | Při chybě vrací `false`. |
| `isSkinTemperatureAvailable` | Shoda feature status teploty kůže | `safeReplyError` | Při chybě nebo nedostupném SDK vrací `false`. |
| `revokePermissions` | Okamžité `success(true)` po zahájení korutiny | Pouze log, žádná druhá odpověď | `Future<void>`; nepřevádí okamžitý Boolean na potvrzení dokončeného odebrání. |

Dostupná systémová funkce není udělené oprávnění. Oprávnění není přijaté měření. Přítomné API pro historii, teplotu nebo pozadí neprokazuje, že GlucoBite nabízí jeho samostatnou uživatelskou funkci. Aktuální automatický přenos aplikace je popsaný v [synchronizaci na popředí](health-connect-popredi.md).

## Co přesně přidává ochrana

`safeReplyError` loguje typ chyby, zprávu a stack trace. Potom se pokusí poslat `HEALTH_CONNECT_NATIVE`, text `where: SimpleName: message` a `details=null`. Při selhání samotného `result.error` zapíše varování. **Dvě předchozí logovací operace neleží uvnitř tohoto `try`.** Funkce nevede globální čítač odpovědí a nepřidává opakování. Komentář „nikdy sama nevyhodí“ je širší než hranice jejího `try`.

Plugin předává helperům scope `SupervisorJob() + Dispatchers.Main + glucoBiteCoroutineExceptionHandler`. Záložní handler má pouze chybu a kontext; zapisuje log, neodesílá `Result`, neobnovuje operaci a nestanovuje časový limit. Supervisor odděluje selhání sourozeneckých korutin; tím se však nedokládá fungování ostatních cest aplikace. [Oficiální smlouva SupervisorJob](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-supervisor-job.html) a [CoroutineExceptionHandler](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-exception-handler/) podporují právě tyto hranice, nikoli absolutní ochranu procesu.

`Throwable` zahrnuje také zrušení, pokud vznikne uvnitř chráněného bloku. Vlastní catch je nerozlišuje a znovu je nevyhazuje. Odpojení enginu ruší společný scope; není zde registry všech nevyřízených odpovědí ani jistota, že nově naplánovaný blok již zrušeného scope poběží. Synchronní inicializace, dispatcher a příprava argumentů nejsou obalené tímto handlerem.

`Handler(context.mainLooper).run { … }` v readeru je okamžitě vyhodnocený blok, nikoli zařazení přes `post`. V současné konfiguraci je korutina na `Dispatchers.Main`. Samotné rozhraní [MethodChannel.Result](https://api.flutter.dev/javadoc/io/flutter/plugin/common/MethodChannel.Result.html) dovoluje odpověď z libovolného vlákna a vyžaduje hodnoty podporované kodekem. Žádná z těchto skutečností není ověřením všech životních cyklů a vícenásobných odpovědí.

## Syntetické příklady a meze důkazu

| Příklad | Nezávisle odvozené očekávání |
|---|---|
| Povolené kroky, žádný záznam, žádná chyba | Plugin vrátí `[]`; aplikace musí zvlášť vyhodnotit oprávnění a pravidlo nuly. |
| Kroky selžou, tep se přečte | `_readGroup` označí kroky ve `failed`; tep zůstává použitelný, kroky neznámé. |
| První stránka uspěje, druhá selže | Chybová odpověď celého typu; první stránka se neodešle jako úspěšně úplná. |
| `hasPermissions` požaduje neznámý typ | Příprava seznamu vrátí `null` a metoda odpoví `false` před launch. |
| Systémové odebrání oprávnění později selže | Již odeslané `true` se neopraví; selhání je pouze v logu. |
| Chyba dostupnosti historie | Native error může Dart obal převést na `false`; tento Boolean sám neodliší systémovou chybu od nedostupnosti. |
| Chyba unikne do společného handleru | Vznikne log; čekající Future nemá z tohoto handleru odpověď. |

Příklady jsou **odvozené ze zdrojů a v tomto běhu neprovedené**. Nejsou měřením odolnosti, četnosti chyb, klinické bezpečnosti ani úplnosti přijatých dat. Přesné scénáře v pracovní evidenci zahrnují i chybné argumenty, zrušení, více typů, opakování a chybu doručení odpovědi. Ověření analyzátorem, textovou branou G6, překladem, průchodem telefonem a odborným posouzením jsou samostatné druhy důkazu.
