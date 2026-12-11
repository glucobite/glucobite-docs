# Vstupní obrazovky CGM: připojení a ruční měření

[Technická příručka](README.md) · [Návod](../uzivatel/senzory.md) · [Úplná reference](../reference/mobile/cgm-hub-a-rucni-mereni.md) · [Příjem glykémie](../api/glucose.md) · [Priority](priority-zdroju.md)

Rozcestník senzorů pracuje s příznaky připojení služeb; formulář ruční glykémie zakládá samostatný bod v místní databázi. Žádná z těchto obrazovek sama neprovádí kompletní ověření doručení CGM ani systémového alarmu.

## Rozcestník senzorů

SensorHubPage je vstup do detailů FreeStyle Libre a Dexcom, sekce priority a SensorSessionHubCard pro životnost. Po inicializaci získá LibreLinkUpService, vyčká UserSettingsService.isDexcomConnected a potom převezme Libre isLoggedIn/isPolling a Dexcom bool. Vlastní příznaky stránky se nepřepočítávají při každém renderu. Po návratu z /sensor-libre či /sensor-dexcom se spustí nové čtení.

| Stav | Podtitulek a význam |
|---|---|
| Načítání | Tři tečky; není zatím výsledek čtení. |
| Libre nepřihlášené | Nepřipojeno, i když by zbytkový příznak pollingu byl true. |
| Libre přihlášené, bez pollingu | Připojeno, bez tvrzení o pravidelném stahování. |
| Libre přihlášené a polling | Připojení a pravidelné stahování podle příznaku služby. |
| Dexcom true/false | Připojeno/Nepřipojeno; hub zde nezobrazuje vlastní stav pollingu ani čas posledního bodu. |

Zelená ikona vychází z připojení. Nepotvrzuje čerstvost glykémie ani stav serverové zálohy. Při prvním selhání čtení Dexcom nemá _loadStatus catch a loading zůstává true (FIND-D3-216). Samostatná chybová karta, tlačítko opakování či časový limit v této metodě nejsou. Návrat z detailu nebo nové otevření spouští další pokus. Kontrola mounted brání aktualizaci zaniklé stránky, není to kontrola generace účtu.

Vložená priorita CGM má vlastní načtení a stav. Starý komentář hubu o tom, že priorita neovlivňuje alarmy, je překonaný současným selektorem a rozhodnutím K2-1/O1. Aktuální výklad je v [kartě výběru CGM](../medicina/volba-cgm.md).

## Ruční hodnota, datum a čas

ManualGlucoseEntryPage začíná hodnotou 5,5 mmol/l a časem vytvoření stavu. Hodnota je předvyplnění. Slider nabízí 1,0 až 25,0 v 240 dílcích, tedy krok 0,1; callback navíc převede hodnotu přes toStringAsFixed(1). Rychlé volby jsou 3,9, 5,0, 5,5, 7,0, 8,0 a 10,0. Čip je vybraný při absolutním rozdílu pod 0,05; klepnutí na vybraný čip hodnotu nevymaže.

Dialog data dostane první datum z now minus 30 dní a poslední z now. Následuje dialog času s dosavadní hodinou/minutou. Teprve oba výsledky vytvoří místní DateTime se sekundami nula. Pokud kterýkoli dialog skončí zrušením či mezitím stránka zanikne, původní čas se nemění. Kombinace v budoucnosti proti novému DateTime.now se odmítne se zprávou. Jde o kontrolu při výběru času; _save ji znovu nevykonává a nemá vlastní validátor hodnoty. Omezení UI se proto nesmí vydávat za úplný datový kontrakt DAO/API.

## Uložení a potvrzení

~~~mermaid
sequenceDiagram
    participant U as Formulář
    participant A as AccountScope
    participant D as Místní DAO
    participant Q as Pozdější synchronizace
    U->>A: aktuální userId
    U->>D: nové UUID, hodnota, čas, manual, pending
    alt DAO dokončí zápis
        D-->>U: dokončeno
        U-->>U: potvrzení a návrat ze stránky
        Q->>D: později načíst čekající řádky
    else DAO vyhodí chybu
        D-->>U: výjimka bez místní obsluhy
    end
~~~

_save získá DAO z GetIt, vytvoří nové UUID a přečte AccountScope.userId. Uloží value, timestamp z formuláře, source=manual, syncStatus=pending a dva zvlášť získané časy createdAtLocal/updatedAtLocal. Nevolá síť ani okamžitý synchronizační příkaz. Hlídání identity náleží širšímu toku účtu; tato metoda nemá vlastní generaci nebo kontrolu přihlášení.

Úspěšné dokončení DAO při mounted zobrazí lokalizované potvrzení, při chybějící lokalizaci české Hodnota uložena, a vrátí se z formuláře. Je-li stránka již zaniklá, zápis se tím neruší, pouze se nezobrazí potvrzení. Výjimka DAO se šíří bez tohoto potvrzení. Dokončený místní zápis není důkaz dokončeného serverového příjmu.

Každé vyvolání _save vytváří nové UUID. Tlačítko ve zdroji nemá stav ukládání ani ochranu dalšího kliknutí; dvě řízená souběžná vyvolání vložila dva odlišné záznamy (FIND-D3-215). Následná synchronizační deduplikace podle konkrétního klíče nemůže být bez dalšího slibována jako ochrana proti dvěma různým UUID téhož ručního úkonu.

Formulář nezavádí editaci nebo odstranění. [Deník](../uzivatel/rucni-glykemie-v-deniku.md) umí ruční hodnotu ukázat včetně stavu odeslání; to je samostatná vlastnost. Zdrojový formulář existoval už před tímto novým zobrazením.

## Barva formuláře

**CALC-MANUAL-GLUCOSE-COLOR.** Vstup je právě zvolená hodnota v mmol/l. Pod 3,9 vrátí červenou; nad 10,0 oranžovou; zbývající uzavřený interval 3,9–10,0 zelenou. Přesná rovnost patří do zelené. Pořadí jsou dvě porovnání a výchozí zelená, bez čtení osobních prahů či dalšího přepočtu.

Tato barva je pravidlo zobrazení formuláře. Nenahrazuje osobní nastavení alarmů, vyhodnocení trendu ani interpretaci konkrétního měření. Syntetické hodnoty 3,8 / 3,9 / 10,0 / 10,1 daly červená / zelená / zelená / oranžová. Nelze z toho odvozovat klinické převzetí prahů pro GlucoBite.

## Stav ověření

Oba celé moduly mají 26 významových karet. [18 kontrol](../vyvoj/overeni-dokumentace.md#overeni-cgm-hub-rucni) vykonalo původní ukládací, časové, barevné a stavové metody s výslovnými náhradami State, pickerů, DAO, UUID, lokalizace a služeb. Zápis znamenal záznam argumentů v testovacím nosiči, nikoli skutečný Drift/SQLite. Vykreslení, navigační gesta, telefonní výběr data a síť ověřeny nebyly.
