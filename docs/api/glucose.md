# Glykémie: příjem po položkách a čtení historie

[API rozcestník](README.md) · [Exportovaný kontrakt](operace/glucose.md) · [Senzory](../uzivatel/senzory.md) · [Kvalita a priorita CGM](../technika/cgm-zdroje-a-kvalita.md) · [Reference produkčních symbolů a B-3 evidence](../reference/backend/glucose-ingest.md)

Rozhraní `/api/v1/glucose/readings/` slouží k odeslání naměřených hodnot a k načtení jejich časově omezeného seznamu. Pro opravu nebo smazání již existujícího ručního měření jsou samostatné [operace PATCH a DELETE](#rucni-mutace). Neprovádí samo klinickou interpretaci, volbu prioritního senzoru ani výpočet dávky. Záznam přijatý do historie tedy není automaticky bodem použitým pro aktuální zobrazení nebo alarm.

POST a GET používají identitu přihlášeného uživatele z přístupového tokenu. Účet se nepřebírá z těla požadavku. Router je skutečně registrovaný s prefixem `/api/v1`; koncové lomítko je součástí deklarovaných cest. Přístup navazuje na [autentizaci](autentizace.md).

## POST `/api/v1/glucose/readings/`

**ID operace: `API-f93800cd98a42bb2`.** Přijímá JSON s polem `readings` o **1 až 1440 položkách**. Tvar vnější dávky kontroluje HTTP validace. Chybějící pole, prázdný seznam nebo překročený počet znamenají chybu požadavku 422.

Každá položka uvnitř se potom validuje samostatně. Vadný záznam se objeví v `rejected_items`; ostatní záznamy mohou pokračovat. Úspěšně obsloužená dávka vrací **201**, i když obsahuje jednotlivá odmítnutí. Samotný status 201 proto neznamená, že všechny položky byly uloženy.

POST má navíc závislost na souhlasu `care_analytics`. Při `consent_enforced=False`, což je výchozí hodnota mechanismu, tato závislost neblokuje. Při zapnutém vynucování vyžaduje udělený souhlas a jinak vrací 403 s `consent_required:care_analytics`. Souhlas nenahrazuje přihlášení. Čtení GET v tomto routeru nemá stejnou souhlasovou závislost; z toho nelze odvozovat obecná pravidla jiných endpointů.

### Pole jedné položky

| Pole | Význam a validace |
|---|---|
| `value` | Povinné konečné číslo v mmol/L, od 0,5 do 40,0 včetně |
| `timestamp` | Povinný čas měření s pásmem; nejvýše 15 minut v budoucnosti vůči času serveru |
| `source` | Povinný text délky 1–50 pro mobilní příjem; následně musí patřit mezi známé zdroje |
| `idempotency_key` | Povinný text délky 1–36, stabilní identita záznamu v rámci účtu |
| `sensor_serial` | Volitelný text nejvýše 100 znaků; bez hodnoty `null` |
| `raw_value` | Volitelné celé číslo, u CGM typicky původní hodnota v mg/dL; toto schéma nepřidává vlastní kladnou mez |
| `is_calibration` | Příznak kalibračního záznamu, výchozí `false` |

Časové pravidlo znamená `timestamp ≤ now + 15 minut`; přesná rovnost projde. Samostatná dolní mez stáří zde není. Používejte ISO 8601 s `Z` nebo výslovným offsetem; čas bez zóny model odmítne. Hodnoty `NaN` a ±nekonečno neprojdou společným `FiniteFloatModel`. Parser není přepnutý do striktního režimu: například číselný text může převést na číslo a boolean v poli `value` v ověřeném prostředí převedl na 1,0. Korektní klient má posílat řádná čísla a tento převod nevyužívat.

Známé vstupní zdroje jsou `libre_api`, `manual`, `libre2`, `libre3`, `dexcom_g7`, `mock`, `libre_ble`, `dexcom_share` a `syai_app`. Názvy jsou přesné; nepřevádějí se na malá písmena. Tento seznam je smlouva příjmu, ne seznam všech běžně dostupných integrací. Například přítomnost `mock` ve vstupní smlouvě neznamená jeho použití v běžné CGM statistice. Odstraněný most Juggluco není známý zdroj příjmu.

`syai_app` označuje měření Syai předaná telefonem. Syai nemá serverový cloudový poller. Aktuální serverová služba však po validaci mobilní dávky vybírá právě zdroje bez serverového polleru, načte omezený kontext stejného účtu a aliasu a může pro nové Syai body vypočítat `frozen`.

Mobilní `GlucoseReadingIngestItem` dovolí nejprve obecný text zdroje, aby ho služba mohla odmítnout jako jednu položku s `unknown_source`. Serveroví poskytovatelé sestavují přísnější `GlucoseReadingItem` s výčtem povolených názvů. Pole `quality_flag` klientský model nemá; jeho přidání do JSON není klientským příkazem. B-3 příznak vzniká výhradně serverovým výpočtem po validaci platných položek. Stejně tak příchozí `is_deleted` nepředstavuje příkaz ke smazání.

### Výsledek a odmítnutí

Odpověď obsahuje počty nových a již známých položek a seznam odmítnutých indexů. Index je **od nuly do původního odeslaného pole**, nikoli pořadí mezi platnými položkami. Po předběžné validaci se tato vazba výslovně zachovává a výstup odmítnutí je podle indexu seřazený.

| Pole odpovědi | Význam |
|---|---|
| `accepted_count` | Nově vytvořené záznamy |
| `duplicate_count` | Záznamy s již existujícím klíčem tohoto účtu |
| `rejected_items` | `index`, lidský `reason`, volitelný strojový `code`, boolean `permanent` |
| `rejected_unknown_source_count` | Počet odmítnutí s kódem `unknown_source` |
| `rejected_invalid_count` | Počet odmítnutí `out_of_range`, `future_timestamp` nebo `invalid_item` |

Poslední dvě počítadla jsou podmnožiny odmítnutí. Klient je nesčítá znovu s `rejected_items`. Při úspěšném zpracování platí `accepted + duplicate + počet odmítnutých = počet odeslaných`.

| Kód | Výklad a opakování |
|---|---|
| `out_of_range` | Porušení číselné meze; trvalé odmítnutí dané podoby záznamu |
| `future_timestamp` | Čas je za povolenou mezí příjmu; trvalé až při vzdálenosti striktně větší než 24 hodin od nynějška |
| `invalid_item` | Jiná validační chyba, například chybějící pole, čas bez pásma, neplatný typ nebo nekonečné číslo; trvalé odmítnutí |
| `unknown_source` | Text zdroje prošel strukturou, ale služba jej nezná; trvalé odmítnutí |
| `null` | Obecná zachycená chyba uložení; výchozí `permanent=false` |

Při několika validačních chybách stačí jedna trvalá chyba pro `permanent=true`. Kódem se stane první chyba odlišná od budoucího času; pouze pokud jsou všechny chyby budoucí časy, zůstane `future_timestamp`. Do `reason` validační vrstvy patří názvy polí a chybové zprávy, nejvýše 300 znaků. Obecná chyba ukládání používá jinou cestu, `str(exc)`, a toto omezení délky se na ni nevztahuje.

`permanent=false` není záruka, že příští pokus uspěje. Rozlišuje doporučený režim čekající fronty od položky, kterou nemá smysl stále posílat ve stejné podobě. Přesně 24 hodin do budoucnosti je stále přechodné odmítnutí, i když přijetí CGM dovoluje jen 15 minut; jde o dvě odlišné hranice.

### Opakování, transakce a souběh

Identitou je dvojice **účet + `idempotency_key`**. Uživatelé mohou použít stejný klíč nezávisle. Již existující klíč vrátí duplicitu i tehdy, když klient pošle jinou hodnotu nebo čas. Tento endpoint existující měření takto neopraví. Ani opětovné odeslání klíče smazaného řádku ho neoživí; vyhledání identity zahrnuje i smazané záznamy.

Nový záznam vzniká uvnitř savepointu jednotlivé položky. Repository provede add, flush a refresh, ale samo necommitne. Zachycená chyba vytvoření může odmítnout tuto položku a nechat pokračovat další. Nad službou zůstává společná transakce; nejedná se o samostatný finální commit každé položky.

Pokud vznikl alespoň jeden nový záznam, služba před závěrečným commitem vytvoří souhrnný audit `glucose.batch_created` s počty nových záznamů a duplicit. Commit provede také tehdy, když pouze doplnila příznak kvality u duplicity. Bez nového záznamu a bez takového doplnění vlastní commit neprovádí. Chyba auditu nebo závěrečného commitu se nezmění na obyčejné dílčí odmítnutí: může ukončit celý požadavek chybou bez řádné souhrnné odpovědi.

Jedinečnost klíče chrání databázové omezení. Při souběhu dvou nových požadavků může jeden narazit na chybu zápisu po tom, co předchozí čtecí kontrola ještě duplicitu nenašla. Služba nemá samostatný obal, který by každou takovou chybu ihned převedl na `duplicate_count`; po opakování se již existující řádek běžně rozpozná. Skutečný paralelní PostgreSQL scénář nebyl v dokumentačním testu spuštěn.

Seznam `quality_flags` dodává pouze serverová logika. Pro mobilní dávku jej B-3 vypočítá jen pro rodiny bez vlastního serverového polleru, dnes Syai; Libre a Dexcom se v této větvi znovu nehodnotí. U duplicity se nový příznak přidá pouze k původně neoznačenému řádku. Již uložený příznak se nemaže ani nenahrazuje. Podrobný význam a omezení této výjimky idempotence jsou v [kapitole kvality](../technika/cgm-zdroje-a-kvalita.md).

### Syntetický příklad

Čas příkladu je pevný, nejde o výzvu odeslat skutečná měření. Vůči serverovému „nyní“ 7. října 2026 ve 12:00 UTC:

```json
{
  "readings": [
    {"value": 6.2, "timestamp": "2026-10-07T11:59:00Z", "source": "libre_api", "idempotency_key": "synthetic-a"},
    {"value": 50.0, "timestamp": "2026-10-07T11:59:00Z", "source": "libre_api", "idempotency_key": "synthetic-b"},
    {"value": 6.2, "timestamp": "2026-10-07T11:59:00Z", "source": "libre_api", "idempotency_key": "synthetic-a"}
  ]
}
```

Na prázdném účtu vznikne jeden nový řádek, jeden duplicitní a odmítnutí indexu 1 s kódem `out_of_range`, `permanent=true`. Odpověď má `accepted_count=1`, `duplicate_count=1`, `rejected_invalid_count=1`, `rejected_unknown_source_count=0`. Přesný text `reason` je diagnostický; klient má rozhodovat podle indexu, kódu a příznaku, nikoli parsovat anglickou větu validátoru.

## GET `/api/v1/glucose/readings/`

**ID operace: `API-d61a55eada92b8bf`.** Vrací 200 s `items`, `next_cursor` a `server_time`.

| Parametr | Pravidlo |
|---|---|
| `since` | Volitelný ISO čas; dotaz bere body striktně pozdější než tento čas |
| `limit` | Celé číslo 1–1440, výchozí 1440 |
| `newest_first` | Výchozí `false`: vzestupně od nejstarších; `true`: sestupně od nejnovějších |

Dotaz omezuje účet a vylučuje smazané záznamy. Neprovádí výběr preferovaného zdroje, filtr kvality, vyloučení kalibrací nebo ručních měření ani vlastní horní časovou mez. Historický neznámý text `source` může být součástí odpovědi, protože čtecí schéma používá obecný řetězec. To je jiný účel než [výběr aktuálního senzoru](../technika/cgm-zdroje-a-kvalita.md).

Každá položka odpovědi má `id`, `value` v mmol/L, `timestamp`, `source`, nullable `sensor_serial` a `raw_value`, `is_calibration`, `idempotency_key`, `created_at`, `updated_at` a `is_deleted`. Pole `quality_flag` tento model nevystavuje. Chybějící serial/raw nejsou nula. Časy v odpovědi musí být opatřené pásmem; `server_time` je čas sestavení odpovědi na serveru, nikoli čas posledního měření.

**`next_cursor` je vždy `null`.** Název modelu `CursorResponse` a obecný popis „cursor-based pagination“ nevytvářejí implementovaný neprůhledný pokračovací kurzor. API nemá parametr pro tento kurzor ani stabilní druhý řadicí klíč. Pokud se stránka usekne uvnitř skupiny stejných časů a klient příště použije `since=poslední_timestamp`, zbývající body se stejným časem přeskočí. Tento scénář byl ověřen původním dotazem.

Čtení s `newest_first=true` je vhodné pro omezené nejnovější okno; neprokazuje stažení celé historie. Počet 1440 také automaticky neznamená celý den, protože závisí na kadenci a počtu zdrojů. Opakované GET nemění data, ale při souběžném příjmu nemusí vrátit tutéž sadu; nejde o neměnný snapshot.

Pro synchronizační změny včetně smazání má repository jinou metodu `list_changes`, která deleguje na sdílený feed podle pořadí zápisu a vodoznaku transakcí. Její parametry `after_change_txid`, `after_change_seq` a `watermark` nejsou parametry této GET operace. Tyto mechanismy nelze zaměňovat.

## Návaznost v telefonu

Přečtená mobilní metoda `_pushGlucoseReadings` posílá jako klíč místní `localUuid` a zachovává raw hodnotu i kalibrační příznak. Ze seznamu čekajících dat vylučuje historické nepodporované zdroje. Přečtený DAO pro tuto cestu vybírá nejvýše 500 nesmazaných čekajících položek, od nejstaršího místního vytvoření. Po odpovědi porovnává počty a indexy; u částečného odmítnutí označí přijaté jako synchronizované, trvalé chyby jako vyžadující pozornost a přechodné ponechá čekat. Při nesouladu počtů zachová čekající položky pro opakování. To je klientská logika, nikoli serverový příkaz ke smazání odmítnuté hodnoty.

Přečtená `_pullGlucoseReadings` požaduje `newest_first=true` a limit 1440. Časové okno odvozuje od posledního příjmu s překryvem nebo od delšího období pro obnovu; samotný limit ale zůstává. Není správné vykládat zmínku o 90 dnech v komentáři jako zaručené stažení všech jejich měření touto jednou odpovědí.

Serverová záloha alarmové služby v telefonu skládá jiné dvě adresy: nejprve nejnovější body za posledních 20 minut s limitem 200, potom záložní požadavek nejnovějších tří bodů bez `since`. Následně má vlastní výběr a kontrolu stáří. Vrácený seznam proto ještě není rozhodnutí, zda má zaznít alarm.

## Ověření a současná platnost

Šest původních serverových souborů bylo přečteno celé v dřívějším dokumentačním ověření. Jeho **76 kontrol** patří stavu před B-3. Aktuální B-3 revize znovu staticky přečetla celý guard, službu, repository a dvě nové testové deklarace; nové testy nebyly spuštěny.

Historický SQL běh používal minimální RAM SQLite model a nevztahuje se na nový B-3 dotaz. V aktuální revizi neběžel import, test, DB/SQL, HTTP, PostgreSQL souběh ani telefonní průchod. Přítomnost testů a jejich assertions proto není potvrzením úspěšného běhu.

Pro úplné přenášení změn a smazání mezi zařízeními slouží [společný V2 feed](sync.md), jehož dvoudílná pozice se liší od časového seznamu této kapitoly.

## B-3: serverový kontext pro Syai z telefonu

Po položkové validaci pracuje B-3 jen s platnými modely. Pro Syai dotáže stejný účet a alias v okně od nejstaršího bodu dávky minus 90 minut do nejnovějšího bodu, nejvýše 3000 řádků. Stejné idempotency klíče jako dávka z kontextu odstraní. Dotaz dnes nefiltruje `is_deleted` ani `is_calibration`.

Guard dostane kontext i dávku, ale vrátí příznaky pouze pro nové položky. Nic nezahazuje. Při jakékoli výjimce pomocné větve se příjem pokusí pokračovat bez nových příznaků. Hodnota nejvýše 4,0 mmol/L se závěrečným fail-open pravidlem neoznačí. To není potvrzení správnosti hodnoty, spolehlivosti senzoru ani klinické vhodnosti prahu.



Pro další telefonní rodiny musí být vedle absence serverového polleru nastavené i kladné frozen meze. Limit 3000 před vyřazením duplicit může zkrátit použitelný kontext; pomocná větev nemá vlastní timeout. Podrobné podmínky a priority pravidel jsou ve společné kapitole kvality.

<a id="rucni-mutace"></a>
## Oprava a smazání ručního měření

`PATCH /api/v1/glucose/readings/manual/{klic}` mění hodnotu nebo čas ručního záznamu v přihlášeném účtu. `DELETE` na stejné cestě vytvoří tombstone; již smazaný ruční řádek může znovu vrátit 204. Tyto operace nemění zdroj automatického měření a nenahrazují běžný příjem dávky. Klíč je `idempotency_key` délky 1–36; nepředává se ID jiného účtu v JSON.

PATCH používá model `ManualGlucoseUpdate` a vrací `GlucoseReadingRead`. DELETE vrací 204 bez těla. Přesné podmínky 403/404/409, validace null, auditní pořadí a selhání po commitu vysvětluje [samostatná technická kapitola](../technika/rucni-glykemie-server.md) a [individuální reference](../reference/backend/rucni-glykemie-uprava-smazani.md). Jde o doložené zdrojové trasy, nikoli o nově vykonaný HTTP či DB test.
