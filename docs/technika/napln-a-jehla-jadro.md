# Evidence náplně a jehly: odečet, dluh a spotřební průměry

`InsulinCartridgeService` udržuje odhad zůstatku pera a počitadlo jehly z předaných záznamů. Neměří skutečný objem a neprovádí podání inzulínu. Hlídání nízkého zůstatku a oznámení je samostatný [životní cyklus připomínek](pripominky-zivotni-cyklus.md); toto jádro vrací snapshot, který teprve caller může předat připomínce.

[Jednotlivé definice](../reference/mobile/napln-a-jehla-jadro.md) · [NFC orchestrátor a dedup](nfc-sken-a-import.md) · [DAO dávek](inzulinove-davky-dao.md) · [Záloha per](pera-zaloha-a-barvy.md) · [Úklid účtu](uklid-uctu.md)

## Stav a rozsah ověření

Vlastník oblasti: mobil, evidence per. Celý modul a všech 34 individuálních významů prošlo zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Patnáct callbacků má vlastní stálou roli. Existující závislosti a jejich původní důkazy zůstávají zachované.

Jde o zdrojový rozbor;žádný původní Dart helper,Flutter test,NFC,DB,secure storage,prefs,síť nebo zařízení se nevykonávaly. Přečtený testový zdroj není spuštěný test. Výklad popisuje účetní odhad záznamů,nikoli skutečné podání nebo změřený objem pera.

## Kde jsou data a jaké mají hranice

Konfigurace `PenConfig` a mapa `pen_pending_deduct` jsou v secure storage přes `UserSettingsService`. `getPenConfigs` vrací při prázdnu či chybě JSON prázdný list; jeho `_safeRead` zachytává chybu storage a vrací null. Také mapa dluhů používá safe read a při chybném JSON vrátí prázdnou mapu. Vnější catch ve službě proto neodhalí všechny neúspěšné read jako výjimku. Zápisy konfigurace a mapy jsou samostatné kroky, nikoli transakce.

Poslední ručně vybrané pero je jiný údaj: obyčejný SharedPreferences klíč `last_pen_for_$type`. Čtení nemá reload, účetní suffix ani validaci existence ID; zápis ignoruje bool výsledek `setString`. Vlastní služba žádný účet nebo generaci nepřijímá. Vnější úklid výslovně obsahuje `pen_configs` a `pen_pending_deduct`; přesné hledání `last_pen_for_` v jeho zdroji shodu nenašlo. Z toho se neodvozuje nový reprodukovaný mezikonto incident.

Konfigurační zápis po lokálním dokončení zavolá optional `onPenConfigsChanged`. Injection ho připojuje na `PenConfigSyncService.onLocalChange`, které může po třísekundovém debounce spustit zálohu. Jádro samo HTTP klienta nemá; lokální změna tedy může mít nepřímou síťovou návaznost, ale návrat jeho Future nečeká na úspěch zálohy. Její vlastní owner guard a generační meze patří původní kartě sync služby.

| Konstanta | Skutečné použití |
|---|---|
| `defaultCartridgeU = 300.0` | Fallback plného/zbývajícího objemu a základ stropu dluhu |
| `defaultThresholdU = 50.0` | Výchozí práh v UI a připomínkách; zde se automaticky neukládá |
| `maxPendingDeductU = 300.0` | Horní mez až pro obnovovaný dluh po nevyřízeném NFC výsledku |
| `recommendReserveDays = 3` | Násobek orientační denní spotřeby pro návrh zásobního prahu |
| `defaultNeedleMaxInjections = 4` | Fallback počtu vpichů používaný navazujícími UI/připomínkami |
| `Duration(days: 30)` | Trvání statistického dotazu do minulosti |

Jde o vlastní implementační defaulty a heuristiky. Komentář nazývající čtyři vpichy bezpečným defaultem se nepřebírá jako odborný důkaz. Tato dokumentace nevyhodnocuje vhodnost opakovaného použití jehly nebo velikosti dávky.

## Ručně zaznamenaná dávka

`onDoseRecorded` nejprve odmítne `amountU <= 0` a prázdný list per. Neprázdné explicitní `penSerial` hledá přesnou první shodou ID. V této větvi nefiltruje typ inzulínu a při chybějícím ID nepřechází na ruční fallback. Bez serial vybere jen pera stejného `insulinType` s aktivním hlídáním náplně **nebo** jehly. Jeden kandidát vyhraje; mezi více kandidáty se hledá ID z `last_pen_for_$type`, jinak první podle pořadí konfigurací.

Zapnutá náplň má výchozí `cur = remaining ?? full ?? 300` a `next = clamp(cur - amountU, 0, +∞)`. Zapnutá jehla má `base = resetNeedle ? 0 : dosavadní count`, potom `base + 1`; při resetu se nastaví `needleChangedAt = DateTime.now()`. Metoda nepřijímá timestamp dávky nebo příznak priming. Neodmítá tedy starší dávku před výměnou a sama nerozlišuje prostřik; co se jí kladného předá, započítá podle hlídání. Není zde `isFinite` kontrola.

Poté `_replacePen` **znovu** načte celý list a nahradí první ID snapshotem updated. Pokud pero mezitím zmizí, helper tiše skončí a vnější metoda přesto může vrátit updated. Pokud mezitím někdo upravil jiné pole téhož pera, starý snapshot ho může přepsat. U ručního výběru teprve poté následuje zápis posledního ID do prefs; výjimka může přijít po již dokončeném uložení zůstatku. Metoda nemá catch nebo vlastní dedup.

Aktivním callerem je `InsulinEntry._deductCartridge`, s `penSerial:null` a přepínačem nové jehly. Při nenull updated vyhodnotí náplň a jehlu samostatnou připomínkovou službou. Když target chybí a uživatel označil novou jehlu, UI může vybrat první pero s hlídáním jehly a zavolat samostatné `changeNeedle`. To nastaví count **0**, kdežto reset uvnitř zaznamenané dávky skončí na **1**. Jde o odlišné cesty v konkrétním calleru.

## Základní NFC odečet a význam výsledku

`onNfcDosesImported` nepřijímá DAO identity, pouze serial a list `(amount, timestamp)` plus `carryUnits=0`. Novost záznamů a dedup musí zajistit caller. Opakované předání téhož listu může odečíst znovu. Metoda nečte watermark a neukládá nové dávky do DB.

| Výsledek | Přesný význam v současném těle | `debtSettled` |
|---|---|---|
| `penNotFound` | Prázdné serial nebo konfigurace se nenašla | false |
| `nothingToDeduct` | Bez doses i kladného carry; nebo zapnutá náplň bez kladného způsobilého součtu | true |
| `trackingOff` | Náplň se nehlídá; jehla přesto může být zapnutá a změněná | true |
| `applied` | Náplň měla kladný součet a metoda dokončila konfigurační zápis | true |
| `failed` | Catch obálky převedl výjimku základního odečtu | false |

Počáteční prázdný-work test probíhá před lookup pera: bez doses/carry tedy vrátí `nothingToDeduct` i bez potvrzení existence konfigurace. Pokud obě hlídání běžet nemají, vrací `trackingOff` před zápisem. Jinak jsou dvě nezávislá síta:

- Náplň začíná součtem kladného carry. Z dávek přidá jen `amount > 0`, které nejsou `isBefore(cartridgeChangedAt)`. Přesná rovnost s časem výměny se započte. Carry nemá čas a tento filtr obchází. Výsledný zůstatek se omezuje od nuly; horní mez není full.
- Jehla počítá kladné dávky, které nejsou před `needleChangedAt`. Přičítá počet řádků, nikoli jejich jednotky. Carry nepřidává vpich a nezískává nový timestamp.

Změní-li se jen jehla, `result.pen` může být nenull, `outcome=trackingOff` a `deductedUnits=0`. Při změně se nejprve awaituje `setPenConfigs` a teprve potom vrací pen. Bez změny je pen null. `deductedUnits` je původní kladný součet před clampem: z cur 3 U a sum 10 U plyne next 0 U, ale result udává 10 U, nikoli naměřený úbytek 3 U. Je to účetní položka, ne fyzický senzor spotřeby. Základní metoda chyby nepolyká a sama hodnotu failed nevyrábí.

## Obálka dluhu: pořadí a částečné výsledky

Běžný sken používá `applyNfcDeductWithDebt`. Načte `owed`; při zachycené výjimce zůstane 0. `sumInserted` je součet kladných částek bez časového filtru. Pokud je vstupní list prázdný a owed nekladné, skončí bez odečtu jako `nothingToDeduct`.

Dnešní pořadí je přesně:

1. Při owed > 0 zkusit `setPenPendingDeduct(serial, 0)`.
2. Teprve po jeho úspěšném await přiřadit `carried = owed`. Při chybě zůstane carried 0 a původní dluh se do současného odečtu nepředá.
3. Zavolat základní odečet s novými doses a carried. Výjimku převést na `failed`.
4. Jen při `!result.debtSettled` zkusit obnovu `clamp(owed + sumInserted, 0, 300)`. Použije se celé původní owed, ať se přednulování podařilo nebo ne. Při next > 0 se zapíše mapa; chyba tohoto zápisu se pouze loguje.
5. Vrátit result základního odečtu/failed bez nového ověření mapy dluhu.

Nyní se při settled výsledku dluh **po odečtu znovu nenuluje**. Když přednulování selhalo, ale nové dávky se zpracovaly, původní dluh může zůstat do příště i při `debtSettled == true`. Getter je pouze OR tří enum hodnot a neznamená zaručenou nulu v úložišti. Když přednulování uspěje a pozdější odečet selže, obnova se o návrat dluhu pokusí; její selhání je však jen logované. Přerušení procesu mezi úspěšným clear a dokončením dalšího kroku může mít ztrátové okno. Pořadí samostatných zápisů neposkytuje atomickou exactly-once smlouvu.

Ani mapa dluhů mezi pery nemá vlastní lock: settings čte celou mapu a zapisuje novou. Čtení chyby do prázdna a současné operace mohou měnit výsledek, který kód nemůže ověřit enumem. Horní mez 300 U omezuje pouze nově ukládaný obnovovaný next; samotný kladný owed/carry základní odečet tímto stropem znovu neclampuje. Připomínky jsou mimo debt try: jejich chyba proto sama nevede do větve obnovy dluhu.

## Skuteční NFC callery

V běžném `PenScanHelper` se `imported.inserted` rozdělí podle neprázdného penSerial včetně prostřiků. Při `serialMatchedConfig == true` se pro série z raw známých dávek volá wrapper se skutečně nově vloženým podlistem; ten může být prázdný, což umožní vyřídit starý dluh. Vrácené pen jde do dvou připomínkových vyhodnocení v odděleném try. Watermark se následně zkouší uložit zvlášť z nejnovějšího raw času známé velikosti. Jeho účelem je rychlost dalšího NFC čtení, nikoli rozhodnutí, které vložené dávky právě odečíst.

`AddPenWizard` naproti tomu vytváří `newCartridgeDoses` z vlastního `imported.inserted` a volá **přímo** `onNfcDosesImported` bez carry, jen když má neprázdné serial i nový list. Nezpracovává zde starý dluh wrapperem. Po výsledku může vyhodnotit připomínky; společný catch nastaví `deductOk=false` i když selže až připomínka po uloženém odečtu. Watermark se zkouší posunout jen při deductOk. Starší komentář o watermarku proto není náhradou dnešního dedup mechanismu v běžném skenu. Tato dokumentace z těchto rozdílů nevydává nový vykonaný dvojí odečet za prokázaný případ.

## Výměna, ruční korekce a důsledky mimo jádro

`changeCartridge` vybere první pero, zvolí fullU ?? uložené full ?? 300 a nastaví full i remaining, now a tracking=true. FullU neclampuje ani neověřuje konečnost. Po úspěšném uložení se zvlášť pokusí vymazat starý dluh, jehož carry jinak obchází časový filtr. Chyba debt clear je jen log a returned updated neprokazuje nulový dluh. V současných vnějších voláních `mobile/lib` nebyla přímá aktivní invokace tohoto helperu nalezena; komentář o notifikační akci zachycuje historickou vazbu.

Současná obrazovka per ukládá vlastní draft přes `commitPenEdit`. Po úspěšném `savePen` při příznaku `cartridge.nulovatDluhPoUlozeni` zavolá tear-off `onCartridgeReplacedInUi`; příznak zahrnuje výměnu i ruční korekci zůstatku. Helper pouze zkusí dluh 0 a vrátí true/false. `commitPenEdit` návratový bool callbacku ignoruje a po úspěšném save vrátí true i při false helperu. Není to společná doručenka obou zápisů. Stock consume a připomínky řeší UI dál; služba je tímto helperem neprovede. Prázdné ID zde vlastní guard nemá a setter settings je může přijmout jako no-op.

`changeNeedle` nastaví count 0, now a needleTrackingEnabled=true. Nemění max vpichů, náplň nebo dluh. `correctRemaining` pouze clampuje remaining od nuly do +∞ a nechává datum výměny i zapnutí hlídání; samo dluh nečistí. Přímý aktivní caller correctRemaining rovněž nalezen nebyl. UI korekce vlastním draftem má navazující úklid dluhu, proto se tyto dvě veřejné cesty nesmějí zaměnit. Žádná z nich sama neruší systémové oznámení.

## Spotřební statistiky a návrh zásobního prahu

Oba průměry volají `InsulinDoseDao.getForStatistics(from: now−Duration(days:30), to: now)`. DAO má inkluzivní hranice, filtr `isDeleted == false`, `isPrime == false` a sort timestamp sestupně. Služba navíc filtruje přesný `insulinType`; nemá penSerial, takže výsledek může spojit více per stejného typu. Prostřik fyzicky snižuje náplň a počítá vpich, ale do těchto průměrů přes DAO nevstupuje.

`averageDoseU` je total / počet typed řádků, 0 pro prázdno. `averageDailyU` vezme minimum timestampů, z jeho year/month/day vytvoří **místní** půlnoc a dělí total číslem `max(now.difference(půlnoc).inDays, 1)`. Dělitel není pevně 30 a není počet kalendářních dnů s dávkou. InDays je celé trvání v dnech od vytvořené lokální půlnoci; explicitní profilová zóna se nepoužije. Jediná dávka stačí pro výpočet a není další minimální velikost vzorku, kladnostní nebo konečnostní validace amount.

`recommendThresholdU` vrací 0 při avg <= 0, jinak `(avg * 3).roundToDouble()`. Je to orientační zásobní práh, který se automaticky neukládá, neomezuje plným objemem a není návrhem inzulínové dávky. PenCartridgeSection používá průměry pro projekci přibližných dnů/dávek; průvodce nabídne kladný návrh prahu do pole, při nule ponechá vlastní default/hint. Tyto UI kroky mají vlastní životní cyklus.

Každá metoda získá vlastní now a samostatný DAO snapshot. UI `_loadStats` volá averageDoseU, averageDailyU a recommendThresholdU postupně; poslední z nich daily načte znovu. Trojice tedy nejsou jeden atomický statistický snímek. Chyby DAO se ve službě nechytají, řeší je caller. Není zde scheduler průběžného přepočítávání nebo stream.

<a id="calc-cartridge-accounting"></a>
### Účetní odečet náplně a počítadlo jehly

**ID `CALC-CARTRIDGE-ACCOUNTING`.** Vstupy a jednotky: Částka v U,typ/ID pera,časové kotvy náplně a jehly,kladné dávky a carry v U. Jehla počítá počet řádků,nikoli U.

Přesný předpis:`remaining=max(current-sumEligibleU,0);needleCount+=count(positive rows not before own needle anchor);carry contributes U but no injection`. Jednotlivé větve,pořadí a caller rozdíly vysvětlují výše uvedené oddíly.

Příklady: Při current 3U a způsobilém součtu 10U je remaining 0U,deductedUnits10U. Dávka přesně na kotvě se přijme;starší řádek se pro příslušné síto vynechá. Bez serial může ruční cesta vybrat první vhodné pero;prázdno/nekladný vstup má individuální návrat. Všechny jsou staticky odvozené;nový runtime případ neproběhl.

Meze: Vykázané odečtené jednotky jsou součet před omezením zůstatku,nikoli změřený úbytek objemu. Ruční a NFC filtry se liší. Chybí vlastní deduplikace a kontrola konečnosti;výsledek nedokládá fyzické podání. Jde o vlastní technické pravidlo v dokumentovaném kódu;odborné schválení nebo klinická výkonnost se netvrdí.

<a id="calc-cartridge-debt-state"></a>
### Přechody neodečtených jednotek

**ID `CALC-CARTRIDGE-DEBT-STATE`.** Vstupy a jednotky: Uložené owed a součet kladných nově vložených částek v U,výsledek preclear,základního odečtu a případné obnovy.

Přesný předpis:`owed>0:await clear;only on success carried=owed;apply(doses,carried);if not settled restore clamp(owed+positiveInsertedU,0,300)`. Jednotlivé větve,pořadí a caller rozdíly vysvětlují výše uvedené oddíly.

Příklady: Owed5U+nové2U po úspěšném clear předají carry 5U. Pokud clear selže,carry zůstane 0;nový applied může stále vrátit debtSettledtrue při starém dluhu v úložišti. Při nevyřízeném součtu 350U se obnova omezuje na 300U;také její zápis může selhat. Všechny jsou staticky odvozené;nový runtime případ neproběhl.

Meze: Hodnota enumu není zpětné čtení úložiště;vymazání,odečet a obnova jsou samostatné zápisy. Přenesený dluh nemá čas ani počet vpichů. Vynucené chyby a právě jedno provedení nebyly vykonáním ověřeny. Jde o vlastní technické pravidlo v dokumentovaném kódu;odborné schválení nebo klinická výkonnost se netvrdí.

<a id="calc-cartridge-consumption"></a>
### Spotřební průměry a orientační zásobní práh

**ID `CALC-CARTRIDGE-CONSUMPTION`.** Vstupy a jednotky: Nesmazané neprime dávky daného typu v inkluzivním okně now−Duration30d až now,jednotky U,nejstarší timestamp a místní půlnoc.

Přesný předpis:`meanDose=sumU/count;meanDaily=sumU/max(now.difference(localMidnightOfEarliest).inDays,1);stockHint=avgDaily<=0?0:round(avgDaily*3)`. Jednotlivé větve,pořadí a caller rozdíly vysvětlují výše uvedené oddíly.

Příklady: Prázdný seznam vrátí průměr 0. Součet 20U ve dvou typed řádcích znamená průměr dávky 10U. Při denním děliteli2 vyjde 10U/den a zásobní hint 30U. Dělitel není pevně 30 a nespočítává pouze dny s dávkou. Všechny jsou staticky odvozené;nový runtime případ neproběhl.

Meze: Jednotlivé metody mají samostatný aktuální čas a databázový snímek. Místní datumové části nejsou výslovným pásmem z profilu. Návrh zásobního prahu je vlastní logistický odhad,není doporučením dávky inzulinu. Jde o vlastní technické pravidlo v dokumentovaném kódu;odborné schválení nebo klinická výkonnost se netvrdí.
