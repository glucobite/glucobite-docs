# Nativní relace čtení paměti pera NovoPen

[Technická příručka](README.md) · [NFC sken a místní import](nfc-sken-a-import.md) · [Uživatelský postup](../uzivatel/inzulin-a-pera.md#načíst-dávky-přes-nfc) · [Reference jednotlivých definic](../reference/android/novopen-session.md) · [Pravidla dekódování](../medicina/pero-nativni-dekodovani.md)

Přiložení pera zahájí několik různých kroků. Nativní část Androidu komunikuje s pamětí pera a vrátí záznamy. Ovladač ve Flutteru z nich sestaví výsledek skenu. Následný import přiřazuje konfiguraci pera, řeší duplicity a zapisuje do místní databáze. Synchronizace se serverem pokračuje samostatně. Úspěch jednoho kroku proto není potvrzením všech následujících.

Tato kapitola vysvětluje vlastní `NovoPenSession.kt` a jeho spojení s `NovoPenPlugin.kt`. Individuální reference pokrývá všech 68 syntaktických položek session: vedle funkcí také třídy, konstruktory, stavy, gettery a callbacky. Vybrané původní JVM funkce prošly 53 kontrolami s novými syntetickými daty. Úspěšný celý protokolový přenos, Android plugin, fyzické NFC ani konkrétní pero touto sadou ověřeny nebyly.

Pro Android registraci, odpovědi kanálu a rozdíl stop/cleanup navazuje [samostatný výklad pluginu](novopen-android-plugin.md). Jeho 28 definic má vlastní referenci a zůstává ověřených proti kódu; 53 zde uvedených JVM případů se za test pluginu nepovažuje.

## Kdo co vlastní

| Část | Odpovědnost | Hranice výsledku |
|---|---|---|
| `NovoPen6NfcDriver.readDoses` | Volání kanálu, watermarky známých per, zpracování JSON a konfigurace inzulinu | Výsledek driveru ještě není potvrzený databázový import. |
| `NovoPenPlugin` | Reader mode, přiložení tagu, `IsoDep`, událost začátku přenosu a odpověď do Flutteru | Rozlišuje chybu relace a úspěšná pole známých/neznámých velikostí. |
| `NovoPenSession` | Výběr aplikace, asociace, přenos batch, dekódování a ukončení | Vrací `Result` a diagnostiku; neprovádí místní ani serverový import. |
| `DataReader` / `NfcDataReader` | Konkrétní přenos bajtů | V dokumentační sadě jej nahrazuje výslovný RAM provider. |
| Panel a místní služby | Deduplikace, opravy, prostřiky, náplň, připomínky, účet a navazující synchronizace | Popsané v [NFC skenu a importu](nfc-sken-a-import.md). |

GlucoBite používá stavební bloky `nvplib-core` 0.2.0: příkazy a knihovní datové struktury. Vlastní session nahrazuje řízení relace, přenosový obal a parser segmentových záznamů. Není správné vysvětlit současnou cestu pouze jako volání původního knihovního `NvpController`.

Jako technický původ slouží projekt [Nov Open Reader / NvpLib](https://github.com/lcacheux/nov-open-reader). Jeho aktuální README popisuje rozdělení core/NFC, ale příklad závislosti ještě uvádí 0.1.2. Konkrétní zde kontrolovaná binární verze 0.2.0 je proto připnutá vlastním otiskem; README se nepovažuje za důkaz shody všech jejích vnitřních detailů.

## Od přiložení k výsledku

```mermaid
sequenceDiagram
    participant F as Flutter driver
    participant P as Android plugin
    participant R as Vlastní session
    participant T as Transport pera
    F->>P: startNovoPenScan(watermarks)
    P->>P: uložit čekající odpověď a povolit reader mode
    T-->>P: tag objeven
    P-->>F: onNovoPenTransferStarted
    P->>R: run(reader, stopCondition, isCancelled)
    R->>T: SELECT, asociace, konfigurace, MDS, segmenty
    loop další batch
        T-->>R: záznamy včetně neznámé velikosti
        R->>R: připojit batch a rozhodnout o pokračování
        opt pokračovat
            R->>T: potvrdit count všech záznamů
        end
    end
    R->>T: ukončení asociace podle stavu
    R-->>P: Result(data, stats, error)
    P->>P: zavřít IsoDep, uvolnit reader mode
    alt chyba relace
        P-->>F: chyba, bez dávek k importu
    else bez error
        P-->>F: JSON: doses, unknown_doses, read_log
    end
    Note over F,P: Místní import a serverová synchronizace jsou další kroky.
```

Plugin odmítne nový start, pokud už má čekající odpověď nebo běžící relaci. Po objevení tagu nastaví příznak běhu, oznámí začátek přenosu a otevře `IsoDep` s timeoutem 1000 ms. Tato hodnota je timeout jednotlivého `transceive`, nikoli limit celého čtení. Takto jej definuje [Android API `IsoDep.setTimeout`](https://developer.android.com/reference/android/nfc/tech/IsoDep#setTimeout(int)).

Reader mode používá `NFC_A | NFC_V | SKIP_NDEF_CHECK`. Poslední příznak vypíná systémovou NDEF kontrolu tagu; vlastní přenos aplikace je samostatná činnost. Význam příznaku dokládá [Android API `NfcAdapter`](https://developer.android.com/reference/android/nfc/NfcAdapter#FLAG_READER_SKIP_NDEF_CHECK). Čtení pera se nemá zaměňovat s pasivním odchytem NFC v `MainActivity`, jehož callback sám data nečte.

Událost začátku a konečné doručení plugin plánuje přes `runOnUiThread`. Obecné požadavky na vlákna kanálu popisuje [dokumentace Flutter platform channels](https://docs.flutter.dev/platform-integration/platform-channels#channels-and-platform-threading). Pořadí konkrétních operací zde vychází z aktuální implementace GlucoBite.

## Fáze a pořadí přenosu

Session je určena pro jedno čtení. Konstruktor nastaví `sequence=1`, prázdné statistiky a `associated=false`, `closed=false`; opakovaný `run` tutéž instanci automaticky neobnoví.

1. **SELECT:** výběr aplikace, kontejneru a NDEF souboru.
2. **ASSOCIATION:** načtení žádosti `AARQ`, její obálky a potvrzení transportního čtení.
3. **CONFIG:** odeslání odpovědi asociace a převzetí konfigurace.
4. **MDS:** model, série a knihovní relativní čas pera. Hodnota `startTime` není základem nové rekonstrukce epochového času každého záznamu.
5. **SEGMENT_INFO:** seznam segmentů; současný kód vybere jen první položku. Chybějící segment končí `NO_SEGMENT` bez vlastní chyby.
6. **TRANSFER:** opakované přijímání a potvrzování batch.
7. **RELEASE:** případný vlastní pokus o ukončení asociace.
8. **DONE:** závěrečná fáze pouze tehdy, když `error == null`.

Batch se připojí k vnitřnímu seznamu celá, ještě před rozhodnutím o konci. Pro watermark se z ní vytvoří pouze podseznam s `isValid`. Rozhodovací pořadí je podstatné:

| První splněná podmínka | Výsledek |
|---|---|
| `count == 0` | `EMPTY_BATCH`, potvrzení této prázdné batch a obsluha případné žádosti pera o konec. |
| Neprázdný validní podseznam a splněný watermark | `WATERMARK`; přijatá batch zůstává zahrnutá, další se nevyžaduje potvrzením. |
| Požadavek zrušení | `CANCELLED`; později se vytvoří chybový výsledek. |
| Počet batch dosáhl `maxBatches` | `MAX_BATCHES`; výchozí mez je 400. |
| Jinak | Potvrzení celé batch a další pokračování. |

Batch složená jen ze záznamů bez platně známého množství není prázdná batch. Tyto položky se uchovají a samy nespustí watermark. Potvrzovací zpráva obsahuje skutečný `count` všech záznamů, nikoli počet známých dávek.

## Co znamená úspěch a úplnost

`Result.isSuccess` je přesně `error == null`. Není to dodatečný požadavek na `EndReason.COMPLETE`, potvrzené uvolnění asociace nebo určitý počet záznamů.

`NO_SEGMENT`, `NO_EVENT_REPORT` i `MAX_BATCHES` mohou v současném kódu zůstat bez vlastní chyby. Výsledek se proto nemá popisovat jako univerzální důkaz přečtení celé paměti. `COMPLETE` nastává v určených větvích po příznaku posledního záznamu; pozdější databázový import stále nepotvrzuje.

Při chybě hlavní relace se `Result.records` vyprázdní. Diagnostické počty však pocházejí z interně shromážděného seznamu před vyprázdněním výsledku. Nenulový `valid_count` v chybové diagnostice tedy není důkaz importu těchto dávek.

### Konec požadovaný perem

Při `RLRQ` session označí ukončení perem a pokusí se odpovědět `RLRE`. `closed` nastaví před odesláním, aby se ve stejné instanci nepokoušela opakovaně. Výjimku odpovědi pohltí. Při `ABRT` označí přerušení a nic dalšího neodesílá.

Je-li žádost pera o konec přijata po příznaku posledního záznamu, může jít o běžný úplný konec. Předčasná žádost nebo přerušení vede v řídicí smyčce k `PenEndedException` a data se nepředají jako úspěšný importní výsledek.

### Vlastní ukončení

`releaseIfNeeded` koná pouze při otevřené asociaci. Odešle `RLRQ`, rozliší potvrzení `RLRE`, kolizi žádostí a `ABRT`. Po chybě transportu již další pokus nevynucuje. Vždy označí instanci za uzavřenou; původní fázi diagnostiky obnoví.

Marker `release_sent` znamená zaznamenaný pokus. `release_confirmed` znamená rozpoznané potvrzení. Neúspěch tohoto závěrečného kroku sám automaticky nevytvoří `Result.error`. Tyto informace se proto musí číst odděleně.

## Platná velikost, čas a inkrementální hranice

`PenRecord` obsahuje epochový `timeMs`, raw bitové pole množství a příznaky. Platná velikost vyžaduje **přesnou** hodnotu příznaků `0x08000000` a nízkých 16 bitů odlišných od `0xFFFF`. Množství známého záznamu je `(rawUnits & 0xFFFF) / 10.0 U`. Getter `units` sám platnost nekontroluje.

Horních 16 bitů `0xFF00` se vyhodnocuje samostatně. Odlišný exponentový vzor pouze přičte diagnostickou anomálii; při jinak platných příznacích nevyřazuje záznam z platných dávek. Neúplné záznamy plugin vrací v `unknown_doses` bez jednotek. Nejsou to dávky 0 U.

Parser pro každou batch jednou přečte hodiny telefonu a počítá:

```text
timeMs = nowMs − (reportRelativeTimeSeconds − doseRelativeTimeSeconds) × 1000
```

Relativní hodnoty čte jako signed 32bitová čísla a před rozdílem převádí na `Long`. Neořezává budoucí výsledek, netřídí a nededuplikuje. Čas telefonu a výběr okamžiku každé batch jsou součástí výsledku.

Watermark je uložená časová hranice konkrétní série pera. Vlastní podmínka zastaví při libovolném validním záznamu s `timeMs <= watermark − 300000 ms`. Přesná rovnost vyhovuje; pět minut je technický překryv. Bez známé série se čte bez této zkracovací podmínky. Překryv není samostatným klinickým ani univerzálním časovým důkazem. Podrobnosti a nezávislé příklady jsou na [kartě dekódování](../medicina/pero-nativni-dekodovani.md).

## Transport a jeho omezení

Jedna `exchanges` je PHD zpráva, která může vyžadovat více jednotlivých `transceives`. Odpověď se čte po nejvýše 255 bajtech. Prázdná délka vrátí prázdný obsah bez dekódování další obálky.

Transport odstraní poslední dva stavové bajty. Stav odlišný od `0x9000` započítá do `nonOkStatusWords`, ale sám jej nevyhodí jako chybu. Odpověď kratší dva bajty naopak znamená protokolovou výjimku. Zelený nebo nenulový počet přenosů tedy neprokazuje správnost každého záznamu.

Vlastní parser PHD není úplný validátor všech polí NDEF. Například zkrátí deklarovaný obsah na skutečně dostupné bajty. Parser segmentu kontroluje potřebné typy a dostupnost záznamů, ale část deklarovaných délek pouze přeskočí. Přehled těchto hranic patří k referenci; dokumentace mu nepřidává neimplementované kontroly.

## Zrušení a životní cyklus

Běžný `stopNovoPenScan` při aktivní relaci nastaví požadavek zrušení a potvrdí stop volání. Původní čekající start se vyřídí později. Session kontroluje cancel v konkrétních fázích a po batch; není to okamžité přerušení každého blokujícího čtení.

Pokud ještě přenos nezačal, plugin může reader mode uvolnit a původní start dokončit chybou `SCAN_CANCELLED`. Při zániku Android aktivity však `cleanup` přímo vypíná reader mode a zahazuje čekající nativní odpověď. Tuto větev nelze slibovat jako stejné hladké ukončení asociace, jaké zkouší běžné kooperativní zrušení.

Po běžném skončení plugin nejprve zavře `IsoDep`, naplánuje návrat na UI, uvolní aktivní reader mode a zkusí obnovit pasivní odchyt NFC. Až potom doručí výsledek. Obnovení pasivního odchytu není potvrzení importu ani synchronizace.

## Ověření a platnost

Přezkum odpovídá aktuálním otiskům `NovoPenSession.kt` a čtených vazeb k 24. říjnu 2026. Přijatá syntaxe zachovává staré identity deklarací, doplňuje dříve přeskočené funkce a pojmenovává callbacky podle role.

Nových **53/53** případů vykonalo původní, bajtově shodnou JVM session v dokumentačním prostředí. Zahrnují vlastnosti záznamu, jednotky, exponent, watermark, syntetické segmentové APDU, rekonstrukci času, hranice a zkrácení parserů, RAM transportní odpovědi a neúspěšný časný běh asociace. Očekávání byla zadaná z výše popsaných pravidel; číselné převody používají výslovnou toleranci.

Nebyly použity zachycené skutečné dávkové záznamy. Sada neprovádí úspěšnou celou asociaci/přenos, `NovoPenPlugin`, Flutter UI, místní DB, síť, fyzické NFC, změnu nastavení pera ani klinické převzetí. Dřívější kontroly importu a služeb jsou zachované a nezapočítávají se znovu.
