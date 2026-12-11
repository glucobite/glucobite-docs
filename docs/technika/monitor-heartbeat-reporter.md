# Provozní tep: payload, časová brána a souběh

[Sestavení snímku v CGM](cgm-tep-sestaveni.md) · [Cache oprávnění](cgm-cache-opravneni.md) · [Pojistka na pozadí](monitor-watchdog.md) · [23 karet reportéru](../reference/mobile/monitor-heartbeat-reporter.md) · [API kontrakt](../api/operace/monitor_heartbeat.md)

MonitorHeartbeatReporter převezme neměnný provozní snímek a rozhodne, zda zkusí jeho odeslání. Nemá vlastní periodický budík. Volá jej dosažený konec CGM synchronizace nebo vědomá změna v Nastavení. Přenosový pokus, úspěšný HTTP stav a skutečné doručení alarmu jsou různé události.

<a id="casova-brana"></a>
## Kdy se tep smí odeslat

**Pravidlo `CALC-MONITOR-HEARTBEAT-SCHEDULE`** porovnává čas posledního úspěšného pokusu a otisk stavu. Výchozí plný interval je 1800 s, změnový 300 s.

| Situace | Rozhodnutí čistého helperu |
|---|---|
| Čas posledního úspěchu chybí | Povolit první pokus. |
| `now − lastSent < 0` | Povolit při přestavení hodin zpět. |
| Uplynul alespoň plný interval | Povolit, i když se stav nezměnil. |
| Stav se změnil a uplynul alespoň změnový interval | Povolit dřívější pokus. |
| Jinak | Zatím přeskočit. |

Rovnost časové hranici prochází. Skutečné odesílání omezuje plný interval z cache serveru na **300–86400 s**. JSON int se nejprve uloží i mimo tento rozsah a teprve následující pokus jej omezí. Server tak může výchozích 30 min zkrátit až na 5 min i prodloužit; komentář o pouhém prodloužení je užší než implementace. Samotné čisté shouldSend vlastní parametry neclampuje.

Force=true obejde tuto časovou podmínku. Neověřuje, že žádost pochází od člověka, a neobejde potřebu přístupového tokenu, sestavení nebo HTTP. Neexistuje příslib úspěšného tepu právě v intervalu: volající musí vůbec běžet a povolený pokus může selhat.

## Otisk zachycuje stavové změny

Fingerprint je spojení 17 hodnot oddělovačem `|`: monitoring, running, šest oprávnění, tři alarmové přepínače, CGM source/connected, dva kódy chyby, verze aplikace a čas posledního vystřelení watchdogu. Časy cyklu/měření/push, čítače, metadata OS a čas plánované pojistky jej nemění. Jinak by každé nové razítko vynucovalo změnovou cestu.

Nejde o kryptografický hash ani jednoznačné kódování libovolného textu. Neuniknutý oddělovač v sousedních textových polích může vytvořit shodný řetězec pro odlišné vstupy. Izolovaná zkouška to doložila na umělých `x|y`/`z` a `x`/`y|z`. Nejde o pozorovaný incident běžných producentů technických kódů. Otisk proto nedokládá shodu všech dat a není bezpečnostním podpisem.

## Jedno odesílání uvnitř isolatu

Pokud právě běží odesílání, obyčejná další žádost se přeskočí. Vynucená žádost uloží jeden odložený snímek; novější jej nahradí. Vlastník po prvním pokusu vyprázdní nejnovější force a teprve poté dokončí sdílený completer. Čekající žádost A tedy může skončit po pokusu B, aniž se A samostatně poslala.

```mermaid
sequenceDiagram
    participant C as Volající
    participant R as Reportér v jednom isolatu
    participant S as Jeden odložený force slot
    participant H as HTTP hranice
    C->>R: První snímek
    R->>H: Jeden pokus
    C->>R: Vynucená změna A
    R->>S: Uchovat A
    C->>R: Vynucená změna B
    R->>S: Nahradit A za B
    H-->>R: Výsledek prvního pokusu
    S-->>R: Nejnovější B
    R->>H: Pokus B bez časové brzdy
    H-->>R: Výsledek B
    R-->>C: Dokončení čekání, bez potvrzenky každého snímku
```

Finally uvolní příznak a čekající future i při neúspěchu. Vrácené Void není důkaz přijetí. Statika je vlastní jednomu isolatu; FGS a WorkManager tím nejsou atomicky zamčené navzájem. SharedPreferences a čtení předchozího času nejsou distribuovanou transakcí. Odložený slot nepřežije ukončení isolatu, nemá zachycený token a při skutečném pokusu se přístup čte znovu. Úklid a pořadí při změně účtu vlastní [samostatná vrstva](uklid-uctu.md).

<a id="payload"></a>
## Co payload skutečně dovoluje

**Pravidlo `CALC-MONITOR-HEARTBEAT-PAYLOAD`** má nejvýše 32 vyjmenovaných položek: device_id/sent_at a 30 známých polí snímku. Null se vynechá, false/0 a prázdný text zůstanou. Časy se převedou na UTC ISO s `Z`. Není zde vlastní pole pro glykémii, dávku, IOB nebo číselný práh.

Tato struktura omezuje názvy položek; nedělá sémantickou redakci textu. Přesný serverový model odmítl dodané extra pole glykémie, chybný device_id a čas bez zóny. Současně přijal umělý krátký text `synthetic:glucose=7.4` jako last_error_code a celočíselný JSON float 4.0 převedl na int čítač. Absence float anotací proto sama nedokazuje zákaz všech číselných informací či libovolného zdravotního obsahu v řetězci. Zkouška nedokládá skutečný únik, použití reálných údajů ani jejich uložení službou; ověřovala syntetický kontrakt bez serveru a databáze.

Snapshot nevaliduje všechny délky a rozsahy backendu. DeviceId vrátí libovolný existující řetězec délky alespoň 4; regex a délku 4–64 navíc posuzuje server. Při chybějícím/krátkém ID klient vytvoří `i` + mikročas a identityHashCode v základu 36 a uloží je. Jde o identitu instalace bez čtení IMEI/Android ID, nikoli kryptografický UUID nebo prokázanou celosvětovou jedinečnost.

Čas cache oprávnění se do tohoto payloadu nepřidává. Nový sent_at proto neznamená právě provedený dotaz na systémová oprávnění. Neznámý údaj, čerstvá síť a aktuální stav platformy zůstávají tři různé otázky.

## Pokus, úspěch a následné zápisy

Jeden pokus nejprve vyhodnotí časovou bránu, pak čte token. Běžná secure větev vezme neprázdný access_token; sama neobnovuje session ani nemigruje legacy. Debug provider je výslovná testová výjimka, nikoli produkční náhradní přihlášení. Null token skončí bez HTTP.

Klient odešle JSON s Bearer na `/api/v1/monitor-heartbeat`. HTTP Future má původní timeout 8s. To neomezuje celé čekání na prefs/token nebo všechny odložené pokusy. Libovolný stav 200–299 zapíše postupně čas úspěchu, otisk a použitelný int interval z odpovědi. Klient úplný obsah Ack nevaliduje; i nečitelný text při HTTP 200 posune značky. U ostatního stavu nebo chyby zůstanou předchozí úspěšné značky, ale identifikátor instalace už mohl vzniknout.

Zápisy nejsou atomické: po uložení času může selhat otisk a neprovést se interval. Ani nová časová značka proto sama nepotvrzuje kompletní místní stav. Serverové uložení, autentizace a datová transakce mají vlastní [API kontrakt](../api/operace/monitor_heartbeat.md); tento mobilní klient nepředstavuje nově vykonaný backend.

## Cache pomocníci

| Metoda | Měněné položky |
|---|---|
| cachePermissions při startu | Notification/battery/exact a dva DND údaje. |
| cacheRuntimePermissions při návratu | Notification/battery/exact a HC; zachová DND. |
| cacheDndState | Pouze DND policy/aktivní bypass. |
| cacheHealthConnectState | Pouze HC permission. |

Každá cesta na konci zkusí společný čas cache. `_put` při null klíč odstraní a při bool zapíše i false; bool návrat preference nevyhodnocuje. Jediný catch nad postupnými zápisy může zanechat smíšené údaje. Podrobná [UI vazba a pětisekundové čekání HC](cgm-cache-opravneni.md) zůstávají odlišné od reportérového HTTP timeoutu.

## Důkazy a časová osa

Současná odložená force větev je v commitu 26.9.; komentář ji váže na audit 23.9. HC pole přibylo v commitu 22.9. Tyto události nejsou nová instalace. Příručka popisuje dnešní implementaci; [vydání](../zmeny/vydani.md) má samostatné důkazy.

Celý původní kód reportérových tříd a watchdogu s jedním CGM arm helperem prošel 101 novými izolovanými případy. Skutečně se ověřilo původní osmivteřinové čekání, řízený souběh posledního force, hranice časů, payload a odpovědi s umělými daty. Předvolby, oba HTTP klienti, secure storage a gateway jsou RAM poskytovatelé. Šest samostatných kontraktních kontrol původního Pydantic schématu je podpůrná evidence a nepřičítá se znovu. Dříve převzaté permission případy se neopakovaly. Žádná síť, účet, trezor, OS budík, telefon nebo klinická validace se neprováděly. [Podrobný rozsah](../vyvoj/overeni-dokumentace.md#overeni-monitor-heartbeat-watchdog-20261023).

Vlastník: mobilní provozní přenos. Zdrojový přezkum 23.10.2026. [Reference 23 definic](../reference/mobile/monitor-heartbeat-reporter.md).
