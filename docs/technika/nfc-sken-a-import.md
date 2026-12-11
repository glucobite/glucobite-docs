# Od otevření skenu k místnímu importu pera

[Technická příručka](README.md) · [Pera a navazující služby](nfc-pera.md) · [Uživatelský postup](../uzivatel/inzulin-a-pera.md#načíst-dávky-přes-nfc) · [Reference skenu](../reference/mobile/pen-sken.md) · [Přesné pravidlo deduplikace](../medicina/import-pameti-pera.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

`pen_scan_helper.dart` řídí skenovací panel, sdílenou bránu čtení, import a předání navazujícím službám. Protokol NFC vlastní nativní ovladač a `NovoPen6NfcDriver`; tento modul nepočítá fyzickou dávku ani neřídí její podání. Celý soubor má 112 významově popsaných definic. Přezkum k 22. říjnu 2026 doplňuje dříve dokončenou kontrolu dvojího zápisu ručně/pero.

Vlastní komunikaci a dekódování rozvádí [nativní relace NovoPen](novopen-nativni-relace.md). Její úspěch znamená `Result.error == null`; ani tento stav sám nepotvrzuje úplnost paměti nebo místní uložení. [Pravidla známé velikosti a času](../medicina/pero-nativni-dekodovani.md) oddělují neúplný záznam od dávky 0 U.

## Vstup a identita pera

`showPenScanSheet` načte místní konfigurace. Bez pera nabídne přidání přes průvodce; po jeho kladném dokončení a kontrole připojeného kontextu znovu otevře sken. Při existujících konfiguracích panel zpočátku obdrží jméno a ID prvního pera. Pokud je kterékoli uložené pero Echo Plus, ukáže také vysvětlení omezeně ověřené podpory.

Driver při čtení zjistí skutečné pero. Neshoda s konfigurací a neprázdné známé dávky přesměrují do průvodce s jeho sérií, modelem a již načtenými záznamy. Tento panel je sám nevloží jako výchozí rychlý inzulin. U rozpoznaného pera se jméno záhlaví aktualizuje podle konfigurace. Samostatný identifikátor v záhlaví však nadále čte původní `widget.penId`; samotné záhlaví proto není úplným dokladem identity nových řádků.

Události bez použitelné velikosti se při bezchybném výsledku uloží do `PenUnknownDoseStore` ještě před touto větví. Nevytvářejí dávky 0 U a neposouvají watermark známých dávek. Otevřený seznam ukazuje nejvýše šest jednotlivých řádků, ačkoli titulek počítá všechny. **Doplnit** otevře ruční zápis s původním časem a ID neúplného záznamu; **Nebyla to dávka** jej označí jako odmítnutý. Tyto akce mají vlastní asynchronní zápis bez busy/chybové obsluhy přímo v tlačítku.

## Brána, časovače a ukončení

`PenScanGate` sdílí v jednom procesu příznak čtení a čas posledního skončení. `tryBegin` odmítne souběžné čtení nebo kladný zbytek pětisekundové pauzy. Přesně po pěti sekundách další čtení povolí. Pauza používá systémové hodiny: jejich posun zpět ji může prodloužit. UI její zbytek zaokrouhluje z mikrosekund nahoru; i jedna mikrosekunda se zobrazí jako jedna sekunda.

Panel má jeden driver po celou svou životnost. Po prvním vykreslení požádá o sken, případně počká na zbývající pauzu. Devadesátisekundový timeout platí pro čekání na přiložení. Po `onTransferStarted` se pokus považuje za přenos a tato obsluha timeoutu jej nezruší. Délka přenosu tak nemá zdejší pevný 90sekundový limit.

Timeout bez přenosu zvýší generaci pokusu, požádá driver o cancel a na již běžící Future čeká nejvýše další tři sekundy. Potom při živém panelu zobrazí chybu a odpočet. Nový pokus po chybě musí vyžádat uživatel. Automatické spuštění po pauze pouze dokončuje již podanou žádost z otevření panelu nebo stisku opakování.

`dispose` ruší oba časovače, zvýší generaci a požádá driver o zrušení bez čekání. V `_startScan` je `PenScanGate.end` ve finally hned po `readDoses`; brána se uvolní **před** následným importem, preferencemi a náplní. Není tedy zámkem celé následné transakce. Generace chrání výsledek NFC, nikoli účet napříč všemi pozdějšími await kroky.

## Pořadí známého importu

```mermaid
sequenceDiagram
    participant U as Panel skenu
    participant N as NFC driver
    participant D as Místní DAO
    participant P as Nastavení a náplň
    participant S as Serverové služby
    U->>N: readDoses a začátek přenosu
    N-->>U: výsledek
    Note over U,N: finally uvolní bránu čtení
    U->>P: neúplné dávky a konfigurace pera
    U->>D: importPenScanDoses
    D-->>U: nová ID, duplikáty, skutečné klíče
    U->>D: automatické prostřiky a případná korekční vazba
    U--)S: sync a IOB bez čekání
    U--)S: případné potvrzení jídelního návrhu
    U->>P: odečet náplně s dluhem, připomínky, watermark, model
    U-->>U: stav panelu nebo snackbar po zavření
    U->>U: případný dotaz na dvojí zápis ručně a perem
```

Nejprve se čte [korekční token](korekce-a-pero.md). Je-li přítomen, obecné jídelní ID se do importu nepředává. Jinak `_peekPendingSuggestionId` přečte ID a čas jídelního návrhu bez spotřebování. Import řadí dávky od nejnovější a toto ID připojí k první nové rychlé dávce.

Po importu se vyhodnotí automatické prostřiky a potom korekční přiřazení. To vybírá jedinou novou vhodnou dávku; její množství se liší od obecného součtu skenu. Pro jídelní potvrzení se sčítají všechny nově vložené rychlé záznamy kromě právě označených nových prostřiků. Tento součet není důkazem jediné skutečné aplikace.

Při alespoň jedné nové dávce se spustí samostatný sync a přepočet IOB. Bez korekčního tokenu se navíc zkusí potvrdit čekající jídelní návrh součtem. Úspěch ani selhání těchto Future se nečeká před dalšími kroky; chyby jdou do logu. Časy pro IOB zahrnují také právě označené prostřiky z dřívějšího skenu, ale jejich doplnění do seznamu samo neobejde podmínku nových dávek této větve.

## Náplň, watermark a model

Pro spotřebu se nově vložené dávky rozdělí podle neprázdné série pera. Započítávají se také prostřiky. Při známé konfiguraci se pro každou sérii z raw známých dávek zkusí `applyNfcDeductWithDebt`; při nevyřešeném dluhu se zapíše maskovaná diagnostika. Vrácené pero potom dostanou připomínky náplně a jehly ve vlastním chráněném bloku. Jejich chyba nevrací již provedené účtování.

Watermark je nejnovější čas **známé velikosti** v raw skenu daného pera. Nastavuje se zvlášť, s vlastní chybovou obsluhou; nepoužívá se jako kritérium, které dávky právě odečíst z náplně. Jeho účelem je urychlení budoucího čtení. Konečná monotónnost patří setteru nastavení.

`updatePenModelAfterScan` čte čerstvé konfigurace až po odečtu. Echo Plus může nahradit dosavadní model; jiná detekce jej vyplní jen při chybějící hodnotě. Neprázdný raw název se uchová, pořadí konfigurací zůstává. Nenalezené pero ani chyba aktualizace nejsou novým neznámým množstvím; helper vrací null a chybu loguje.

## Jídelní token a jeho spotřebování

| Větev | Chování |
|---|---|
| Chybí ID | Peek vrátí null; potvrzení nic neodesílá. |
| Stáří více než 30 minut | Peek jen vrátí null. Potvrzovací helper odstraní oba společné klíče bez HTTP. |
| Přesně 30 minut nebo méně | Zdrojová podmínka připouští potvrzení. Budoucí timestamp také projde. |
| Nekladný součet | Potvrzovací helper skončí a klíče nespotřebuje. |
| API uspěje | Potom se samostatně odstraňuje ID a čas. |
| API vyhodí chybu | Helper ji zaloguje; před odstraněním obvykle zůstávají oba klíče. |

Návrat `false` z odstranění preferencí se neověřuje. Izolované ověření ukázalo dvě síťová volání při opakovaném helperu, když RAM preference po false zachovaly ID a čas. Výjimka druhého odstranění může ponechat už jen timestamp. Jde o oddělené API a preference bez společné transakce, nikoli záruku přesně jednoho potvrzení.

## Úspěch, chyba a částečný výsledek

Po místním importu se orchestrace záměrně neukončí pouze kvůli zavření panelu: další evidenční kroky mají pokračovat. Samotné Flutter aktualizace se chrání `mounted`. Při zavřeném panelu může vzniknout desetisekundový snackbar automatických prostřiků; jeho **Vrátit** zahajuje návrat všech předaných označení samostatně. Callback ignoruje i obyčejný výsledek false a vypisuje jen výjimky do logu.

Import nemá transakci přes všechny vložené dávky. Při výjimce druhého vložení může první řádek zůstat. Závěrečná smyčka připomínek se tehdy vůbec nespustí a volající nedostane souhrnný výsledek pro náplň, IOB a okamžitý sync. Opakování první uložený řádek rozpozná jako duplicitu a nové připomínky volá pouze pro nově vložený zbytek. Tato větev je prokázaná s RAM DAO; dopad na skutečnou náplň a telefon nebyl provozně zkoušen. Z chybové hlášky nelze odvozovat, že v databázi není nic.

Chyby samotného výsledku driveru mají lokalizované větve pro ukončené spojení pera, již běžící čtení, ztrátu tagu, kolečko na nulu a obecnou chybu. Popsaný kód run5 (`1d4fc0e26`, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) před nimi rozliší telefon bez NFC, vypnuté NFC a nespuštěnou čtečku ([texty](../reference/mobile/pero-texty.md#symbol-e7bf6070694e28cf)); při chybějícím či vypnutém NFC nativní start čtení vůbec nezahájí, na 90sekundový limit se nečeká a nic se neimportuje. Výjimka v pozdější orchestrace může naopak zobrazit přímo `e.toString`. Úspěšná vibrace, počet nových dávek a hotový panel nepotvrzují dokončení všech dalších operací.

## Ověření

Nová sada **62/62** vykonala původní bránu, import, pomocné porovnání/formátování a dva jídelní tokenové helpery. Ověřila opakování, jitter, dvě události stejného skenu, přesnou hranu 90 sekund, rezervaci bližšího kandidáta, tombstone, konec po pěti duplikátech, kolizi klíče, částečné vložení a poruchy potvrzení.

Původní model `InsulinDose` byl převzat beze změn. DAO, preference, API a připomínky jsou výslovné RAM náhrady. Generování UUID a variant klíče má syntetickou náhradu: sada kontroluje rozhodování o kolizi, nikoli skutečný hashovací algoritmus driveru. Neproběhlo SQL, NFC, Flutter vykreslení, časování Androidu, síť ani klinické ověření. Dřívější sada dvojího zápisu je zachovaná a není započtená znovu.
