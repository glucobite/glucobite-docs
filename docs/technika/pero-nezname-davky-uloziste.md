# Jak aplikace uchovává neznámou velikost dávky z pera

[Uživatelský postup](../uzivatel/sprava-inzulinovych-per.md#dávky-neznámé-velikosti) · [Všech 24 jednotek úložiště](../reference/mobile/pero-nezname-davky.md) · [Průvodce přidáním pera](pridani-pera-pruvodce.md) · [Varování Přehledu](prehled-dotazy-a-varovani.md#upozornění-na-neúplnou-dávku-a-doplnit)

Záznam pera může obsahovat čas bez známé číselné velikosti. `PenUnknownDoseStore` z něj udržuje místní úkol k rozhodnutí uživatele. Model nemá pole pro jednotky inzulinu a není řádkem `insulin_doses`. Sám nepřidává odhad nebo nulu do IOB, neposílá data na server a neupravuje výpočet dávky.

<a id="souvislosti-a-tok"></a>

## Zapojení úložiště do aplikace

Aktuální router registruje `/insulin-pens`, `/insulin-entry` a `/dashboard`. MainScaffold otevírá společný sken z nabídky akcí i z příslušného notifikačního cíle. Scan sheet a průvodce po vráceném skenu bez scan.error předají neúplné záznamy jako serial/čas. Samotné ukládání úkolů neprovádí NFC a nekontroluje znovu hardwarovou odpověď. Scan sheet přidává tyto úkoly ještě před dalšími větvemi rozpoznání konfigurace pera.

Služba není registrovaný GetIt singleton. Její přímé instance používají sheet, průvodce, karta neznámých dávek, varování Přehledu a ruční zápis. Každá volí explicitní storage, pak aktuální statickou storageOverride, jinak výchozí FlutterSecureStorage. Závislost se zachytí při konstrukci a nesleduje pozdější přepnutí override.

```mermaid
flowchart TD
  A[Sken vrátí čas bez známých U] --> B[addFromScan: načíst zachované úkoly]
  B --> C{Stejné pero a rozdíl nejvýše 90s?}
  C -->|ano| D[alreadyKnown včetně uzavřených]
  C -->|ne| E{Starší než 14 dnů?}
  E -->|ano| F[tooOld, bez nového úkolu]
  E -->|ne| G[Nový open úkol]
  G --> H[Uložit celý upravený seznam]
  H --> I[Karta a varování načtou open]
  I --> J[Doplnit otevře běžný ruční formulář s časem a id]
  J --> K[Samostatně uložit skutečnou dávku]
  K --> L[markResolved mění jen místní úkol]
  I --> M[Nebyla to dávka: markDismissed]
```

Tok rozlišuje zápis dávky a zápis stavu úkolu. Nejde o společnou transakci. Ruční formulář při doplnění dostane čas a id, nikoli naměřenou velikost. Stávající návod vysvětluje jeho výchozí hodnoty a kontrolu historie; tato kapitola z nich nedělá novou doporučenou dávku. V metodě _InsulinEntryPageState._save následuje po místním zápisu a pokusu o markResolved spuštění SyncService.sync() přes unawaited. Ani uzavřený místní úkol, ani návrat jeho Future proto samy nepotvrzují odeslání nebo přijetí dávky na serveru.

## Co znamenají jednotlivé stavy a časy

`open` je přesný text, podle kterého se položka považuje za otevřenou. `resolved` označuje doplnění a `dismissed` vědomé zavření. Model dovoluje i jiný String; ten už není open. `resolvedAt` je společný čas uzavření pro oba známé uzavřené stavy. Samotná přítomnost resolvedAt ještě nemění isOpen.

`timestamp` je čas z pera; `detectedAt` čas zachycení aplikací. Import oba normalizuje/zachytí v UTC. Přímý konstruktor takovou normalizaci neprovádí. JSON ukládá epoch milisekundy a při čtení z nich vzniknou UTC DateTime; přesnější části času a původní zónové označení se tím nezachovají. Chybějící detected se může obnovit z ts, chybějící nebo neřetězcový status z open. Typově chybná základní položka se přeskočí, ale datumová výjimka může zneplatnit celé čtení.

<a id="calc-pen-unknown-scan-dedup"></a>

## Párování a přijetí ze skenu

Technické pravidlo `CALC-PEN-UNKNOWN-SCAN-DEDUP` porovnává stejný přesný serial a absolutní rozdíl timestamp nejvýše 90 sekund včetně. Nezáleží na id nebo statusu. Hledá se ve všech dříve uchovaných položkách a také v nových položkách tohoto importu. Proto se stejná vstupní dvojice v jednom seznamu nezdvojí.

Párování má přednost před věkovým filtrem. Již známý starý záznam je alreadyKnown; teprve nespárovaný čas striktně starší než UTC ref minus 14denní Duration je tooOld. Přesná mez 14 dnů ještě může projít. Nejde o počítání kalendářních půlnocí. V tomto importu není horní kontrola budoucnosti, validace neprázdného serialu ani pevné omezení délky vstupu.

Nová položka má id ve tvaru `serial@epochMs`, status open a detectedAt rovné referenci zachycené před čtením. Jen když vzniklo něco nového, uloží se celý spojený seznam. Vrácené added zachovává pořadí vstupu, zatímco úložná kopie je seřazená od nejnovějšího. Empty vstup i zachycené selhání vrátí stejnou none s nulovými čítači; úspěšnost nelze odvodit jen z tohoto tvaru.

<a id="calc-pen-unknown-retention"></a>

## Co se uchovává a kdy může být záznam znovu nový

Technické pravidlo `CALC-PEN-UNKNOWN-RETENTION` pracuje s kopií listu. Seřadí ji od nejnovějšího času pera a při překročení maxEntries = 300 opakovaně odstraňuje nejstarší neotevřený záznam. Nejsou-li žádné neotevřené, smyčka skončí i nad limitem. Tedy 301 otevřených úkolů může zůstat 301; nejde o tvrdý strop.

Ořez nemaže nejstarší otevřené záznamy a neprovádí zpětný 14denní věkový úklid. Neznámý textový status je neotevřený a může být odstraněný stejně jako resolved/dismissed. Uchovaný uzavřený záznam brání dalšímu importu téže události; po odstranění už taková paměť párování neexistuje. Další sken jej proto za vhodného věku může vytvořit znovu jako open. Výrok „vyřešené se nevzkřísí“ platí proti dosud zachovaným položkám.

## Zobrazení a šestihodinové varování

Karta na stránce per načítá `open()` bez věkového a serial filtru. Sheet může žádat open konkrétního naskenovaného pera. Přehled používá `openWithin(kIobWarningWindow)`; existující pravidlo `CALC-PEN-UNKNOWN-WARNING-WINDOW` tím zůstává jediné a nezakládá se znovu.

Při předané šestihodinové hodnotě projdou open položky všech per mezi ref−6h a ref+5min včetně obou mezí. Stáří se měří podle timestamp, nikoli detectedAt. Metoda sama nemá timer; ref zachytí před await open. Varování načítá při vložení a po povoleném signálu ObnovaPrehledu. Ten reaguje na skutečný pobyt na pozadí a používá společnou 60sekundovou brzdu, nikoli každé inactive/resumed. Karta seznamu per má vlastní načtení a následný reload po svých akcích.

`Doplnit` na varování vybírá nejnovější open položku. Seznam per nabízí akci u jednotlivých položek. Otevření formuláře není uložení; teprve po lokálním vložení nebo nalezení téže idempotentní dávky se volá markResolved. Selhání tohoto odděleného zápisu úkolu nevrací DB dávku. `Nebyla to dávka` mění status na dismissed a provádí následný reload v UI calleru, nikoli přímo ve store metodě.

## Čtení, chyba a souběh

`all` může vrátit prázdný seznam pro chybějící/empty hodnotu, non-list JSON, chybu storage, chybu dekódování nebo výjimku při převodu jedné položky. Nekontroluje pořadí odpovědí a nepřidává příznak chyby. Nepřítomnost viditelného varování sama neprokazuje, že v trezoru nejsou nevyřešené záznamy. Už přijatý `FIND-D3-814` popisuje read-as-empty a následné skrytí varování; nevzniká nový incident.

Stejná chybová smlouva zasahuje zápisy: addFromScan nebo _setStatus mohou po chybném read použít [] jako základ dalšího celého write. Pokud následující write uspěje, může nahradit původně nenačtený obsah novým nebo prázdným seznamem. _setStatus zapisuje i tehdy, když id nenašel. Je to konkrétní podmíněná možnost podle kódu, nikoli zjištěná ztráta skutečných dat.

Více instancí ani operací nemá společný mutex, transakci, compare-and-swap nebo účetní generaci. Dvě read-modify-write akce mohou číst stejný základ a pozdější celý write přepíše změnu druhé. Potlačená výjimka není rollback; návrat Future\<void> z markResolved/markDismissed není samostatné potvrzení úspěchu. Samotné _write výjimky nezachytává, zachycují je jeho vnější callery. Životnost UI tyto již zahájené storage operace neruší.

## Účet a knihovní hranice

Store sám používá jeden klíč `pen_unknown_doses` bez userId nebo účetního prefixu. Přepínací cleanup jej má v seznamu trezorOsobni a při úklidu volá delete; jednotlivé chyby tam loguje a pokračuje. To je samostatná hranice, nikoli účtová ochrana uvnitř modelu nebo store. Nepotvrzuje se tím úspěšné smazání na konkrétním telefonu ani ochrana před rozběhnutým pozdějším zápisem staré instance.

Přečtený lokální kontrakt flutter_secure_storage 9.2.4 deleguje read/write na platformu s options; write po mutaci může volat listenery. Používá se už existující `SOURCE-LOCAL-SECURE-STORAGE-9-2-4`. Nebyl otevřen obsah secure storage a netvrdí se nová upstream verze nebo dostupnost nativního trezoru.

## Rozsah, historie a co není ověřené

Celý vlastní zdroj 282 řádků a jediný celý zaváděcí diff byly přečtené před významy. Commit c66a8438 z 30. 9. 2026 přidal dnešní soubor. Historický komentář o události 29. 9. je provenience záměru, ne zde nově ověřený incident, build nebo instalace. Okolní UI má i změny obnovy z 25. 10.; skutečný kód těchto callerů je zvlášť připnutý. Datum instalace se přebírá jen z [matice vydání](../zmeny/vydani.md), nikoli z názvu commitu.

Nový parser při shodě source SHA neběžel. Všech 24 definic má osm konkrétních významových os a vlastní veřejnou kartu. Čtyři callbacky už jsou uvnitř 24. Dvacet deklarací a 32 parametrů jsou podpůrné položky. Tato práce neprovádí žádné nové klinické posouzení 6 h / 14 d oken a nevydává je za doporučení dávkování.

## Neprovedené modelové situace

Následujících 36 příkladů je pouze ručně odvozených a **NOT_EXECUTED**. Nejsou to nové kontroly aplikace, widgetů, SDK nebo trezoru. Identifikátory, časy a chyby jsou syntetické; žádný uvedený helper nebyl spuštěný.

| Příklad | Syntetické vstupy | Ručně odvozené očekávání | Mez |
|---|---|---|---|
| <a id="pen24-ex-01"></a>**PEN24-EX-01 — PenUnknownDoseStatus** | status=Open místo open | isOpen je false, protože porovnání rozlišuje přesný text. | Konstanty jsou jména; model nemá allowlist. |
| <a id="pen24-ex-02"></a>**PEN24-EX-02 — PenUnknownDose** | model nemá amount a má jen čas pera | Záznam není automaticky 0 U dávkou ani novou položkou insulin_doses. | Převod na skutečnou dávku vykonává jiný formulář po uložení. |
| <a id="pen24-ex-03"></a>**PEN24-EX-03 — PenUnknownDose.new** | constructor status vynechán a resolvedAt vynecháno | Pole status je open a resolvedAt null. | Nevykoná se storage ani datumová validace. |
| <a id="pen24-ex-04"></a>**PEN24-EX-04 — PenUnknownDose.isOpen** | status=open a timestamp starší než 14 dnů | Getter isOpen vrátí true. | Getter sám nemá věkový filtr. |
| <a id="pen24-ex-05"></a>**PEN24-EX-05 — PenUnknownDose.copyWith** | kopie modelu má resolvedAt=A a copyWith(resolvedAt:null) | Původní resolvedAt=A zůstane. | Null zde znamená ponechat, nikoli vymazat. |
| <a id="pen24-ex-06"></a>**PEN24-EX-06 — PenUnknownDose.toJson** | timestamp je synteticky 2026-10-01T12:00:00+02:00 | Mapa ts odpovídá stejnému okamžiku v UTC epoch milisekundách. | Zónové označení a submilisekundová přesnost se neserializují. |
| <a id="pen24-ex-07"></a>**PEN24-EX-07 — PenUnknownDose.fromJson** | raw={id:"DEMO",penSerial:"P-DEMO",ts:1000,detected:"bad"} | Vznikne UTC čas 1000ms; detectedAt použije ts a chybějící status open. | Jde o ruční odvození typových guardů, ne vykonaný parse. |
| <a id="pen24-ex-08"></a>**PEN24-EX-08 — PenUnknownImportResult** | výsledek none po empty records a po zachycené write chybě | Oba případy mají added prázdné a oba čítače 0. | Výsledkový typ příčinu nerozlišuje. |
| <a id="pen24-ex-09"></a>**PEN24-EX-09 — PenUnknownImportResult.new** | new result s added=[A],alreadyKnown=2,tooOld=3 | Objekt zachová předaný List i oba čítače. | Běžný mutable seznam se nekopíruje. |
| <a id="pen24-ex-10"></a>**PEN24-EX-10 — PenUnknownImportResult.total** | added.length=1,alreadyKnown=2,tooOld=3 | Getter total je 6. | Není to počet skutečných inzulinových jednotek. |
| <a id="pen24-ex-11"></a>**PEN24-EX-11 — PenUnknownDoseStore** | dvě oddělené instance začnou stejným zachovaným seznamem | Nemají společný lock a mohou si navzájem přepsat pozdější změnu. | Zdrojová možnost, ne reprodukovaný závod na telefonu. |
| <a id="pen24-ex-12"></a>**PEN24-EX-12 — PenUnknownDoseStore.new** | explicit storage=A a storageOverride=B | Instance zvolí A. | Pozdější změna storageOverride ji nepřepne. |
| <a id="pen24-ex-13"></a>**PEN24-EX-13 — PenUnknownDoseStore.all** | storage obsahuje syntetické JSON {} namísto seznamu | all vrátí[] bez položek. | Stejné prázdno může znamenat i chybu čtení; nic se samo neopraví. |
| <a id="pen24-ex-14"></a>**PEN24-EX-14 — PenUnknownDoseStore.all.@sort:1** | a.timestamp je novější než b.timestamp | Comparator vrátí záporný výsledek a řazení upřednostní a. | Žádný vlastní status nebo age filtr. |
| <a id="pen24-ex-15"></a>**PEN24-EX-15 — PenUnknownDoseStore.open** | open(penSerial:"") a existují serialy"" a"P-DEMO" | Vrátí pouze open položky s přesně prázdným serialem. | Null by znamenalo všechna pera; empty není null. |
| <a id="pen24-ex-16"></a>**PEN24-EX-16 — PenUnknownDoseStore.openWithin** | ref=2026-10-15T12:00Z,window=6h; položky 06:00Z a12:05Z | Obě hraniční open položky projdou. | Jsou to hranice vykreslovacího pravidla, nikoli validace klinického IOB. |
| <a id="pen24-ex-17"></a>**PEN24-EX-17 — PenUnknownDoseStore.addFromScan** | records obsahují dvakrát stejné pero a čas | První neznámý nový záznam je added, druhý se najde i v právě added a je known. | Číselná velikost se nikde nehledá. |
| <a id="pen24-ex-18"></a>**PEN24-EX-18 — PenUnknownDoseStore.addFromScan.@any:1** | d má stejný serial, status=resolved a přesně 90s rozdíl | Any callback vrátí true i pro uzavřený záznam. | Dokud tento záznam zůstává v seznamu. |
| <a id="pen24-ex-19"></a>**PEN24-EX-19 — PenUnknownDoseStore.markResolved** | ruční dávka už byla místně uložena; markResolved(id) write selže | DB dávka se touto metodou nevrací a úkol může zůstat open; Future může přesto skončit bez výjimky. | Samostatné potvrzení stavu není součástí této metody. |
| <a id="pen24-ex-20"></a>**PEN24-EX-20 — PenUnknownDoseStore.markDismissed** | markDismissed(id) uspěje | Položka se uloží s dismissed a časem v resolvedAt; open ji už nevrátí. | Přímo se nemaže a může nadále deduplikovat sken. |
| <a id="pen24-ex-21"></a>**PEN24-EX-21 — PenUnknownDoseStore._setStatus** | list obsahuje dva elementy se stejným id | _setStatus aktualizuje oba; default now se vyhodnocuje u každé shody po read. | Metoda nehledá jen první index. |
| <a id="pen24-ex-22"></a>**PEN24-EX-22 — PenUnknownDoseStore._write** | list má 301 open položek a žádnou uzavřenou | _write uloží všech 301. | 300 není tvrdý limit. |
| <a id="pen24-ex-23"></a>**PEN24-EX-23 — PenUnknownDoseStore._write.@sort:1** | předaná list je nesetříděná | Sort pracuje s kopií; pořadí původního argumentu přímo nemění. | Budoucí storage write je práce rodiče callbacku. |
| <a id="pen24-ex-24"></a>**PEN24-EX-24 — PenUnknownDoseStore._write.@lastIndexWhere:1** | d.status je neznámý řetězec future-state | !d.isOpen je true a rodič ji může vybrat pro ořez. | Výběr není omezený jen na resolved/dismissed. |
| <a id="pen24-ex-25"></a>**PEN24-EX-25 — Stejné pero přesně 90s** | existing timestamp 10:00:00Z, incoming 10:01:30Z, stejný serial | known; hranice je včetně 90s. | Časový rozdíl není timeout NFC. |
| <a id="pen24-ex-26"></a>**PEN24-EX-26 — Za hranicí párování** | existing 10:00:00Z, incoming 10:01:30.001Z a ref blízko těchto časů | Tato dvojice se nespáruje a nespárovaný nový vstup může být added. | V modelovém příkladu nejsou jiné odpovídající položky. |
| <a id="pen24-ex-27"></a>**PEN24-EX-27 — Přesně 14dnů** | ref=2026-10-15T12:00Z; nový timestamp=2026-10-01T12:00Z | Může být added: jen striktně starší než mez je tooOld. | Duration14dnů není počet různých kalendářních dat. |
| <a id="pen24-ex-28"></a>**PEN24-EX-28 — Known předchází tooOld** | Starý vstup má zachovanou shodu stejného pera do 90s | Je alreadyKnown, nikoli tooOld. | Existující položky tento věkový filtr nemaže. |
| <a id="pen24-ex-29"></a>**PEN24-EX-29 — Budoucí záznam** | Nový nespárovaný timestamp je ref+1den | Import jej neodmítne pro budoucnost; openWithin6h jej však nyní vyřadí horní mezí+5min. | Rozdílné operace mají rozdílné podmínky. |
| <a id="pen24-ex-30"></a>**PEN24-EX-30 — Těsně mimo okno** | ref=12:00Z,window=6h; timestamp 05:59:59Z nebo 12:05:01Z | Tyto položky v openWithin nejsou. | Mohou zůstat otevřené v neomezeném open seznamu. |
| <a id="pen24-ex-31"></a>**PEN24-EX-31 — Odstraněné uzavření se znovu nenajde** | 300 open a jeden nejstarší resolved v posledních 14d; ten ořez odstraní; později se znovu naskenuje | Bez jiné shody se původní záznam může vložit znovu jako open. | Záruka nevzkříšení platí jen po dobu uchování uzavřeného záznamu. |
| <a id="pen24-ex-32"></a>**PEN24-EX-32 — Read chyba a následný write** | Read selže a all vrátí[]; pozdější write nového záznamu je úspěšný | Celý klíč se může přepsat jen nově sestaveným seznamem, bez původních nenačtených položek. | Podmíněná source-only možnost, bez otevření trezoru či pozorovaného incidentu. |
| <a id="pen24-ex-33"></a>**PEN24-EX-33 — Jedna položka vyhodí datumovou chybu** | Seznam má validní položku a num ts mimo podporovaný rozsah DateTime | Výjimka z fromJson skončí v catch all; výsledkem může být[] pro celý seznam. | Odlišné od základního typového odmítnutí vracejícího null pro jediný element. |
| <a id="pen24-ex-34"></a>**PEN24-EX-34 — Id nebylo nalezené** | all vrátí seznam bez předaného id | Přesto proběhne _write aktualizované kopie a případný ořez. | Žádná návratová informace o počtu shod. |
| <a id="pen24-ex-35"></a>**PEN24-EX-35 — Read chyba při uzavírání** | all vrátí[] po chybě, _setStatus pak úspěšně uloží prázdný seznam | Úspěšný další write může nahradit původně nenačtený obsah prázdnem. | Zachycená chyba není transakční rollback předchozího/příštího účinku. |
| <a id="pen24-ex-36"></a>**PEN24-EX-36 — Dva read-modify-write řetězce** | A i B přečtou stejný původní stav; A přidá nový úkol a B uzavře starý; B zapíše poslední | Poslední celý write může ztratit nový úkol přidaný A. | Není to změřený souběh, pouze chybějící koordinace ve zdroji. |
