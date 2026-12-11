# Přidání pera: kroky, import a dokončení

[Uživatelský postup](../uzivatel/inzulin-a-pera.md#přidat-pero) · [Úplná reference 89 definic](../reference/mobile/pridani-pera-pruvodce.md) · [Správa existujících per](../uzivatel/sprava-inzulinovych-per.md) · [Sken a deduplikace](nfc-sken-a-import.md)

`AddPenWizardPage` má pět kroků a dvě odlišné cesty záznamu dávek. Nový sken získává data z driveru; průvodce otevřený po skenu neznámého pera může pouze uložit již předaný seznam. V obou případech mohou být dávky v místní evidenci dříve, než se uloží konfigurace pera. Průvodce není transakcí celého průchodu.

Rozsah tohoto dokumentu je celý aktuální soubor `mobile/lib/presentation/pages/insulin/add_pen_wizard_page.dart`, 1520 řádků, SHA256 `106468bf6e05f380e6031f0efa5f392dedadb50ae98babc9c1ec5224383e5605`. Původní inventura má 91 jednotek: 89 nových vlastních významů a dva dříve přijaté pomocné symboly pro nápovědu prahu. Součástí je 58 callbackových rolí a 32 doplňkových deklarací polí, z toho tři argumenty widgetu a 29 polí stavu. Tyto deklarace nevytvářejí další raw identity.

Byl proveden jediný úzký syntaxový parse bez diagnostik a úplné čtení zdroje. Telefon, NFC, úložiště, účet, SQL, síťové endpointy a aplikace nebyly spuštěny. Metadata ani staticky odvozené příklady nejsou nové aplikační případy. Dosavadní runtime doklady sdílených služeb se nepřehrávají a nepřenášejí na úplný průvodce.

## Vstupy a vlastníci

| Vstup | Skutečný caller a návrat |
|---|---|
| **Menu → Inzulínová pera → Přidat pero** | `InsulinPensPage._openAddPenWizard` otevře `MaterialPageRoute` bez seedů; pouze při výsledku `true` a stále mounted calleru načte nastavení, podtypy a jména rychlých dávek. |
| Nabídka přidání před prvním skenem | `showPenScanSheet` uzavře úvodní dialog a otevře prázdný průvodce. Po `true` a mounted znovu otevře skenovací sheet; samotný průvodce ho v této cestě přímo neotevírá. |
| Úspěšný sken neznámého pera se známými dávkami | Caller kopíruje seznam dávek, předá serial a raw model, zavře sheet a otevře průvodce přes root navigator. Výsledek tohoto `push` dále nevyhodnocuje. |

Stránka per má route `/insulin-pens`; průvodce sám není zvláštní deklarovaná GoRoute. Konstruktor tři nullable argumenty pouze uchová, neověří jejich účet, shodu serialů všech dávek ani původ zařízení. Vlastní `initState` jednou převezme serial/raw model a zavolá heuristiku detekce modelu. Není zde `didUpdateWidget` ani vlastnická generace účtu pro celý asynchronní průchod.

Rozhodnutí o seed UI závisí na **neprázdném** `initialDoses`, nikoli pouze na přítomnosti `initialPenId`. Předaný serial s prázdným seznamem tedy nový sken nevylučuje. `initialModelRaw` je diagnostický vstup; odhad modelu není fyzické ověření podpory.

## Kroky a výchozí stav

1. Název má výchozí text `NovoPen 6`. TextField používá `maxLength: 50`; pokračování vyžaduje neprázdný trimovaný text. NovoPen 6 a Echo Plus jsou volitelné modelové ChoiceChips. Volbu lze zrušit. Výběr jiného modelu přejmenuje jen text přesně odpovídající jednomu ze dvou známých názvů, nikoli libovolné vlastní jméno.
2. Typ začíná prázdný. UI nabízí `rapid`, `long` a `mixed`. Rapid vyžaduje nenulový podtyp; nabídka tohoto průvodce je `fiasp`, `novorapid`, `humalog`, `apidra`, `other`. Samostatný Lyumjev tu není. Přepnutí typu nemaže dřívější podtyp, ale nonrapid import/config ho nepřenáší.
3. Barva začíná `blue`, sdílí `PenColorSelector`. Validace průvodce ověřuje pouze neprázdnost; barva neurčuje typ inzulinu. Vlastní editor a obnova barvy jsou zdokumentované zvlášť.
4. Hlídání náplně začíná zapnuté, texty plná/zbývající/práh jsou `300`/`300`/`50` U. Hlídání jehly začíná vypnuté, text limitu je `4`. Tyto hodnoty nejsou fyzické měření ani medicínská norma.
5. Před prvním pokusem lze zvolit volitelné automatické prostřiky. Výchozí pravidlo je vypnuté. Potom následuje nový sken nebo import seedu a nakonec samostatné dokončení.

Rámec vykresluje pět indikátorů a `AnimatedSwitcher` s 200 ms; klíč těla odpovídá indexu kroku. `_next` a `_back` pouze mění index, nezruší scan výsledek, dávky nebo již uložené značky. `_next` samo validaci nevolá; dostupnost tlačítka **Další** zajišťuje `_canGoNext` při sestavení lišty.

<a id="calc-add-pen-draft-validation"></a>
## CALC-ADD-PEN-DRAFT-VALIDATION: validace kroků

Tato nová lokálně navržená identita je technický kontrakt formuláře, ne nový klinický algoritmus. Odděluje kontrolu tlačítka od pozdějšího parsování při uložení.

| Údaj | Podmínky pro Další při zapnutém hlídání | Skutečný finish |
|---|---|---|
| Plná kapacita | `tryParse`, odmítne null nebo `<= 0` | Čárka se nahradí tečkou; neúspěšné parsování doplní 300 U. |
| Aktuálně zbývá | Odmítne null, `<= 0`, `> full` | Neúspěšné parsování doplní full, potom `clamp(0.0, full)`. |
| Práh | Prázdné dovolí; neprázdné odmítne null nebo `< 0` | Prázdné/neparsovatelné doplní 50 U. Není zde clamp prahem full. |
| Jehla | `int.tryParse`, odmítne null nebo `<= 0` | Neúspěšné parsování doplní 4. Průvodce nemá editorový cap 30. |

Podmínky nejsou ekvivalentem univerzální konečné validace: chybí `isFinite`, vlastní horní meze a při `_finish` se již nevolá `_canGoNext` pro všechny předchozí kroky. Číselná klávesnice sama není omezení přijímaného textu. Při vypnutém hlídání se validace dané skupiny přeskočí; `_finish` však texty kapacity a zůstatku přesto parsuje, i když je do konfigurace uloží jako null. Neslibujeme úspěch všech neobvyklých číselných vstupů.

**Doporučit** volá přijatý `InsulinCartridgeService.recommendThresholdU` pro aktuální typ. Služba počítá vlastní spotřební odhad, nikoli dávku. Kladný výsledek přepíše pole; celé číslo se zobrazí bez desetinné nuly. Nula/nedostupná data pouze nastaví `lowData`, chyba `error`: text zůstává beze změny. Nápověda „ponechán výchozí práh 50 U“ tudíž může popisovat dřívější ručně změněné pole nesprávně. Ruční změna prahu maže starý hint. Doporučovací guard brání opakování téže operace, ale nemá epochu pro pozdější změnu typu nebo kroku.

## Nový NFC pokus

`_startScan` nejprve získává společný `PenScanGate`. Odmítnutí z důvodu běžícího čtení nebo zbývající pauzy nastaví `scanDone=true` a zobrazí lokalizovanou chybu, aniž proběhne read. Zbývající milisekundy pauzy se zaokrouhlí nahoru na sekundy.

Po získání brány se nastaví scanning, vynulují počty, chyba a transfer flag. Lazy vznik driveru a získání settings probíhá před vnitřním `try/finally`; pouze samotné `readDoses` má v tomto finally zaručené `PenScanGate.end()`. Případné selhání získání služby nebo konstrukce před tímto try je proto podmíněnou zdrojovou mezerou úklidu brány, nikoli zde provedeným chybovým testem.

Brána se uvolní po read, **před importem**. Vlastní UI stále používá `_scanning`; není to zámek všech dalších callsite sdíleného importu. Přechodový callback po mounted mění jen text čekání na přenos. Úspěch read také ještě není úspěch místního vložení.

Po read a kontrole mounted se použije raw model a heuristika množství. Echo Plus může přepsat dosavadní odhad; jiný zjištěný model se doplní při původně neznámém modelu. Záznamy bez množství se při scan bez chyby předají do `PenUnknownDoseStore.addFromScan`; UI používá délku původního seznamu, nikoli vrácený počet nových vložení.

- Scan bez chyby se známými dávkami nastaví serial a čeká na společný import. Potom ukáže místní počty a pustí úspěšnou haptiku bez await.
- Scan bez známých dávek, ale s nenulovým penId, je úspěšná identifikační větev s nulou nových/duplicit. Může obsahovat unknown položky.
- Ostatní výsledek ukáže specializovaný text pro `PEN_ENDED`; v současném kódu repozitáře (`1d4fc0e26`, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) potom českou radu pro telefon bez NFC (`NFC_UNAVAILABLE`), vypnuté NFC (`NFC_DISABLED`) a nespuštěnou čtečku (`INIT_ERROR`), jinak text driveru nebo `Pero nenalezeno`. Taková chyba nic neimportuje.
- `PlatformException` (se stejným převodem kódů NFC) a obecný catch ukazují chybu jen pokud je state mounted. Výjimka může přijít také až po některých dřívějších zápisech.

`dispose` při scanning požádá o `cancelScan` bez await a uvolní pět controllerů. Nemá undo vložených dávek ani společný rollback. Seed import při scanning nemusí žádný driver mít.

## Import již předaného seznamu

`_importSeededDoses` u null/prázdného seznamu skončí. Jinak nastaví scanning, vymaže scanError a počty a zavolá stejný import. Neprovádí nový read, společnou read bránu ani haptiku. Nemá vlastní vstupní `_scanning` guard; tlačítko se běžně skryje po rebuild. Retry této větve znovu importuje předané dávky.

<a id="calc-add-pen-import-finish-boundaries"></a>
## CALC-ADD-PEN-IMPORT-FINISH-BOUNDARIES: import a dokončení

Lokálně navržená technická stavová identita popisuje orchestrace průvodce. Sdílené dedup, prostřiky, spotřební odhady a připomínky ponechává jejich již existujícím kartám; jejich případy se sem znovu nezapočítávají.

`_importDosesWithSelectedType` před prvním await sestaví nové `InsulinDose`: zachová množství U, DateTime, source, serial, idempotencyKey a note. Typ, jméno a rapid podtyp přebere z právě vybraného draftu. Rapid jméno je název pera, long používá `Bazální`, jiné typy `Smíšený`. Konstrukce listu je synchronní, ale pozdější zpracování serialu nebo pravidla čte další stav po await.

1. `importPenScanDoses` dostane DAO, typed doses a aktuální userId. Zde není předaný `pendingSuggestionId`. Deduplikace a případné další vazby helperu mají svůj vlastní kontrakt; [paměť pera](../medicina/import-pameti-pera.md) není znovu novou algoritmickou kartou. Pomocný import zapisuje zdroj `novopen6` a před návratem prochází nově vložené dávky přes bezpečný obal zrušení odpovídající [dnešní připomínky dávky](denni-pripominka-stav.md). Jeho pravidla posuzují typ, případně pero a čas; nejde o potvrzení fyzického podání ani zrušení glukózových alarmů. Jde o krok helperu před následným automatickým označením prostřiků v průvodci. Při částečném selhání před koncem importu se tato smyčka nemusí provést; jde o již evidovaný FIND-D3-636.
2. Při zapnutém pravidlu, neprázdném serialu a neprázdných inserted uloží `applyAutoPrimeForFirstImport` pravidlo a potom zavolá přijatý `applyAutoPrimeAfterScan`. Catch vrací prázdný seznam i po možné dřívější dílčí změně. [FIND-D3-276 a FIND-D3-277](prostriky-pera.md) zůstávají staré odlišné meze klasifikace a ochranné značky.
3. Při `newCount>0` se spustí bez await běžný `SyncService.sync` a `IOBTimelineService.triggerFullRecalculation`. Prázdné then callbacky neověřují přijetí jednotlivých dávek. Bool z požadavku přepočtu se ignoruje; HTTP úspěch neznamená ověřené dokončení celého výpočtu.
4. Z inserted vznikne seznam `(amount, timestamp)` pro náplň. Prostřik spotřebu fyzického obsahu z této evidence nevynechá.
5. Při neprázdném serialu a inserted volá průvodce přímo `onNfcDosesImported`, nikoli `applyNfcDeductWithDebt`. Výsledek `debtSettled` řídí watermark; `result.pen` podmiňuje vyhodnocení náplňové a jehlové připomínky. Catch zahrnuje i jejich volání a nastaví `deductOk=false`.
6. Pouze při `deductOk` se z nově vložených časů vezme max epochových milisekund a pokusí se posunout watermark. Settings ho posouvá jen dopředu. Chyba tohoto zápisu je jen zalogovaná.

U skutečně nového, dosud neuloženého serialu může náplňový callee vrátit `penNotFound`. Tato cesta sama nezapisuje dluh a samostatný finish zpětně neodečítá již importované dávky. Nelze z komentáře „příští sken správně odečte“ odvodit všeobecnou záruku obnovy při každé kombinaci. Náplň zadaná v průvodci má být skutečný současný odhad, nikoli domněnka automatického dopočtu celého starého importu.

Jednotlivé zápisy a synchronizace nemají společnou transakci. Dílčí chyba importu může ponechat řádky, takže chybová hláška není důkaz nulového zápisu. Starý nález tohoto helperu a jeho evidence zůstávají kontextem; nebyl proveden nový fault injection.

## Vrácení automatických prostřiků

`undoWholeAutoPrimeImport` zkouší značky postupně a počítá pouze true výsledky callbacku. Každou výjimku zaloguje a pokračuje. Callback `undoAutoPrimeAndResync` po úspěšném lokálním vrácení spouští neawaitovaný sync a časově cílený IOB přepočet.

`_undoAllAutoPrimes` však vrácené číslo ignoruje. Po doběhnutí a mounted nastaví `_autoPrimesUndone=true`, i kdyby se nevrátila žádná značka nebo jen některé. Souhrnná UI věta o vrácení celého označení tedy není potvrzením všech změn. Neodstraní dávky jako takové. Jde o nový místní source-only návrh nálezu, oddělený od dříve přijatého selhání persistované značky reverted.

## Samostatné dokončení konfigurace

`_finish` nastaví `_finishing=true` synchronně. Guard brání souběžnému opětovnému vstupu do této metody; nezamyká pole, křížek, systémový návrat ani všechny importní operace. Navigator, messenger a l10n zachytí před vlastním try. Výjimka při tomto capture proto není pod jeho finally; obecné „always reset“ v komentáři není univerzálním důkazem.

PenId je `_scannedPenId`, pokud není null, jinak `manual-${epochMs}`. Toto interní ID se dál používá jako klíč; seznam per, úprava pera a panel čtení ho v současném kódu repozitáře zobrazují jako „přidáno ručně (bez NFC)“ ([`zobrazitelneIdPera`](../reference/mobile/pero-texty.md#symbol-0976405aafa86839)). `skippedScan` se používá jen v diagnostice: nevynucuje manual ID a nemaže předaný serial. Není tu finální opakovaná validace všech minulých kroků.

Po parsování vzniká `PenConfig`. Náplňová čísla a datum `DateTime.now()` se uloží jen při cartridge tracking. Jehla dostane zapnutí, limit a aktuální datum; `needleInjectionCount` používá modelový default 0. `doseStepU` tento průvodce explicitně nenastavuje. Modelový getter může použít odhad modelu pro implicitní krok. Jde o orientační zaokrouhlení existujícího kontraktu, ne novou dávkovací volbu tohoto formuláře.

`UserSettingsService.addPenConfig` načte seznam, odstraní stávající položku stejného penId, přidá novou a uloží seznam. Název metody tedy neznamená výhradně insert nového serialu. Před případným volitelným hookem pro zálohu je await místního storage zápisu. Chyba hooku nemění místní úspěch; serverový ACK se zde nečeká.

Následuje best effort uložení zapnutého pravidla prostřiků. Pokud je state mounted, nabídne se skladový formulář a jeho dokončení se awaituje. Rapid/long se skladu předávají napřímo; pro mixed/ostatní kód zkouší odhad podle podtypu nebo jména. Komentář slibující vždy null pro mixed není přesný. Parametr unitsPerItem je parsovaná plná kapacita i tehdy, když je hlídání náplně vypnuté.

**Teď ne** či zavření zásobového sheetu neruší již uložené pero. Podrobné chování skladového zápisu a stejného klíče je v [naskladnění](../uzivatel/naskladneni-v-pruvodci.md); není tu duplicitní karta zásob.

Po této await metodě následuje `navigator.pop(true)` bez nové kontroly mounted, current route nebo vlastnictví průchodu. Zachycení Navigatoru před await samo nezaručuje, že se uzavírá stále tato route. Při souběžném odchodu je možná jiná navigační situace. Nejde o zde reprodukovaný telefonní incident.

Až po pop se pro rapid, nenulový podtyp a hodnotu odlišnou od `other` spouští neawaitovaný PUT přes `PenSubtypeApiClient`. Jeho úspěch a chyba se pouze logují. Jméno se URL-enkóduje, tělo nese `insulin_subtype`; neznamená to zálohu celé konfigurace. Chyba vytvoření callee nebo další synchronní chyba uvnitř try může nastat i po místním save/pop. Catch ukazuje snackbar jen při mounted, finally odemyká `_finishing` po vstupu do try. Obecná save error věta nedokládá nulové předchozí účinky.

## Stav tlačítek a co znamená úspěch

| Stav | Dostupnost a přesný význam |
|---|---|
| Kroky 0–3 | **Další** podle aktuální UI validace. **Zpět** při indexu >0 a bez scanning. |
| Krok 4 před pokusem | **Přeskočit sken** při `!scanning && !scanDone`; může uložit konfiguraci bez importu seedu. |
| Krok 4 po pokusu | **Hotovo** při `!scanning && scanDone`, také při error nebo odmítnuté bráně. |
| Křížek | `Navigator.pop(context,false)`, není zakázán při scanning/finishing. False není důkaz, že se dávky ani konfigurace nezapsaly. |
| Načteno / nula / duplikáty | Výsledek místního helperu, ne fyzické podání, server ACK nebo úplný IOB. |
| Vráceno | V této obrazovce souhrnný UI flag bez kontroly počtu úspěšných vrácení. |

Návrat do kroku typu nepřerazítkuje staré vložené dávky. Dokončení nevytváří automatickou opravu importu. Po úspěchu navazující seznam obnoví data jen podle svého konkrétního calleru; po odchodu false nelze z jeho chování odvodit čistý rollback.

## Ručně odvozené příklady a meze důkazu

Následující příklady nebyly vykonány:

- Zapnuté hlídání se zbývající hodnotou 0 U nedovolí Další; pozdější editor stávajícího pera má jiné meze.
- Prázdný práh neblokuje Další a při finish se doplní na 50 U. Ručně napsaných 80 U při nedostatku doporučovacích dat zůstane 80 U, i když hint uvádí výchozích 50 U.
- Předané dávky s initialPenId a neprázdným listem vedou na Uložit dávky, nikoli nový NFC read. Samotné Přeskočit sken je neimportuje.
- Dvě značky a dva false výsledky undo znamenají vrácený počet 0 z helperu, ale současná UI může přesto ukázat souhrnné vrácení.
- Scan error nastavující scanDone může zpřístupnit Hotovo. Neprokazuje úspěch read ani nezměněnou databázi.

Popisky pevných DIA/peak a text Echo Plus podpory jsou současné aplikační texty. Nejsou primární medicínskou nebo výrobcovou autoritou tohoto přezkumu. Pravidla prostřiků, zásobní práh a evidence jehly si zachovávají vlastní heuristické a klinické meze. Nová klinická přijatelnost nebyla tímto přezkumem udělena.

## Doložení a změny

Doklady v interní evidenci dokumentace obsahují přesné zdrojové výřezy s SHA, mapu významů a rolí, všech 32 field kontraktů, tři přesné textové patche současného širšího návodu a oddělené návrhy UI/médií. Git časová osa je historie zdrojového souboru podle commit metadat; není dokladem nasazení ani provedených telefonních kroků. Původní ID, lexikální názvy, raw signatury a UTF-16 offsety se zachovávají. Přesná čistá declaration_signature je doplňková reprezentace.
[Obrazové scénáře přidání pera](../media/pridani-pera-pruvodce.md) jsou připravené k pozdějšímu pořízení; nejsou to hotové snímky.
