# Inzulinová pera: stránka, drafty a následné operace

[Uživatelský průchod](../uzivatel/sprava-inzulinovych-per.md) · [Reference 149 definic](../reference/mobile/inzulinova-pera-stranka.md) · [Jádro náplně a jehly](napln-a-jehla-jadro.md)

Stránka spravuje místní konfigurace per, orientační zůstatek náplně, jehlový čítač a řešení neúplných dávkových záznamů. Následující popis rozlišuje vlastnictví draftu a jednotlivé následky uložení. Je doložený současným zdrojem a nezávislým přezkumem všech vlastních definic; skutečná aplikace, telefon, NFC, databáze ani účty spuštěny nebyly.

## Vstup a vlastnictví

Menu vede na `/insulin-pens`; stejnou obecnou route používá notifikační cíl náplně/jehly v MainScaffold. Nepředává ID pera a neotevírá přímo editor. InsulinPensPage vytvoří vlastní SettingsCubit s UserSettingsService, AuthRepository, AppSettingsNotifier, LibreLinkUpService a ProfileRepository a zahájí loadSettings. Vnitřní stav připraví PenSubtypeApiClient a nezávisle načte mapu podtypů a nedávná rapid jména z DAO.

SettingsCubit čte při loadSettings řadu nastavení sekvenčně a nakonec emituje nový SettingsState. Stránka má pouze isLoading versus obsah, ne zvláštní error/retry větev. Výchozí SettingsState je loading. Zachycení jednotlivých službových chyb není obecná ochrana tohoto celého načtení.

Seznam konfigurací není seznam „aktivních per“. Klepnutí otevře úpravu; žádný přepínač active ani zápis last_pen_for_type zde není. Vlastní logika přiřazení ruční dávky peru zůstává v již přijatém náplňovém jádru. Pen ID je v editoru jen text, nikoli měnitelný vstup. NFC sken tato stránka přímo nespouští; tlačítka přidání navigují do AddPenWizardPage bez připravených dávek. Při výsledku true začne reload nastavení a zvlášť mapa/jména; null/false tyto kroky nespouštějí.

## Typy a jména

`effectivePenSubtype` bere nenull/neprázdný lokální config.insulinSubtype, jinak serverovou mapu přesně pod config.name. Neprochází historii jiných per; nekontroluje však trim nebo členství podtypu v katalogu. Kandidátní názvy jsou vlastní jméno a nedávná rapid jména: trim, neprázdné, přesná case-sensitive deduplikace v pořadí. DAO vezme nejvýše 500 nesmazaných rapid řádků podle timestampdesc; prime ani syncStatus nefiltruje. Nejde o500 unikátních jmen nebo pevné období.

Editor začíná selectedInsulinName=config.name a podtypem tohoto pera. Uživatel může vědomě vybrat jiné jméno, čímž si vybere také mapovací klíč a jeho současný serverový podtyp. Pole editoru nabízejí rapid/long; smíšené či jiné historické hodnoty zde nemají vlastní segment. Zvolený model má vliv na předvolbu kroku jen při neuloženém explicitním kroku; změna modelu selectedStep automaticky nemaže.

Jednorázový přehled „Sedí typ inzulinu u per?“ používá místní prefs klíč pen_subtype_review_shown_v1. Prvně neprázdný seznam nastaví guard před postframe callbackem. Helper vybere rapid; bez nich skončí, aniž přenastaví guard. Po načtení mapy ukáže dialog, po jeho libovolném ukončení zapíše marker. „Sedí“ typy nevaliduje a nezapisuje; marker není per-account ani per-pen revize.

V seznamu má rapid shortlabel fallback„?“. Kvůli tomuto nenull fallbacku se podmínka subtypeStr==null pro červené zvýraznění rapid textu neuplatní. Kolečko rozlišuje blue a none; ostatní neprázdné barevné kódy vykreslí šedě. To nemění uloženou barvu sdíleného voliče.

`_upsertSubtype` optimisticky nastaví mapu a zkusí PUT dvakrát s2s čekáním po prvním selhání. Úspěch ukáže „Uloženo ✓“, po dvou chybách 6s snackbar; optimistickou mapu nevrací. DELETE aktualizuje místní mapu až po HTTP, ale chybu jen loguje. Obě metody volající spouští bez await, proto chybí společné pořadí vůči dalšímu rename/upsert/delete. API klient encodeComponentuje název a parsuje odpověď PUT; parse může selhat i po serverovém zápisu. Mapovací klíč je jméno, ne penId, a může být sdílený.

## Hlavní uložení

Editor po await čtení prostřiku vytvoří samostatný draft jména, typu, barvy, modelu, kroku a PenCartridgeEditState. AutoPrime chyba čtení použije off, ale uloží se jen změna oproti této počáteční hodnotě. ShowDialog není v async helperu awaitovaný; controller názvu se disponuje přes then po zavření.

| Fáze | Přesná brána | Co není společně potvrzené |
|---|---|---|
| Název | trim neprázdný, jinak dialog pouze zavře | Žádná chyba prázdného názvu ani zápis |
| Snapshot | Explicitní PenConfig ze současných draftů; pro long podtypnull, zachovat modelRaw a selectedStep | Pozdější změny polí tento snapshot nemění |
| Uložení | saving=true; await commitPenEdit(savePen=cubit.updatePenConfig) | Ukládání není transakce všech dalších kroků |
| Dluh | Flag OR výměny a skutečné opravy; await onCartridgeReplacedInUi | Bool cleanup se ignoruje; false i caught výjimka dovolí true výsledek commit |
| Prostřiky | Jen autoPrime!=initial; await samostatné nastavení s catch | Po chybě může být pero už uložené; obecná hláška „nic se nezměnilo“ není atomický důkaz |
| Připomínky | Ze savedPen kontrola remaining<=threshold a needleCount>=max, jinak reset | Future se neawaitují, nedokládá doručení |
| Mapování | Rapid+subtypenenull→upsert, jinak delete; rename může přidat delete starého klíče | Síťové mapování oddělené od konfigurace a jiné po rename |
| Sklad | Pouze replacedInDraft→unawaited odečet 1 | Korekce zůstatku sklad neodečítá; chybějící zásoba je tichý návrat |

Cubit updatePenConfig nejprve addPenConfig nahradí stejné penId ve storage, potom znovu načte seznam a emituje. UserSettingsService zapisuje místně před volitelnými zálohovými hooky; chyby hooku pouze loguje. Úspěch stránky není serverová záloha, potvrzení nastavení IOB nebo provedení skladu.

Saving brána vypne dvě akční tlačítka při rebuild; callback samotný nemá vstupní if(saving)return. Textová pole, segmenty, podsekce, systémovýback a modal barrier tím nejsou obecně vypnuté. Zatímco updatedPen byl zachycen před await, některé pozdější kroky používají stále mutable selectedType/selectedSubtype/selectedInsulinName a cartridge flags. Staticky možná posloupnost: uložit rapid snapshot, během čekání přepnout typ na long, potom následná větev mapování/odečtu pracuje s long. Není to vykonaný nebo fyzicky doložený incident. Návod doporučuje po potvrzení už pole neměnit a čekat.

## Náplň a její průměry

PenCartridgeEditState kopíruje 9 náplňových/jehlových hodnot s výchozím prahem 50U a limitem 4, zatímco full/remaining mohou zůstatnull. Zapnutí hlídání doplní null full 300 a remaining full; vypnutí hodnoty nemaže. Build pro zobrazení doplní full 300, remaining full, threshold 50. Ratio je clamp(remaining/full,0,1), pokudfull>0; barva red<=threshold/2, orange<=threshold, jinakgreen. Není to čidlo ani klinická brána.

Slider má 0..full, divisions full~/10 jenprofull>=10 a změnu roundToDouble; není to vždy přesný 10U krok. Zobrazený sliderclamp sám nezmění uložený threshold. Doporučit nastaví kladnýrecommend bez omezení full; když recommend 0, tlačítko je nedostupné. Doporučení je pouze zásobní odhad.

Tři načtené odhady jsou tři sekvenční službová volání averageDoseU,averageDailyU,recommendThresholdU. Typ se předává z widgetu při každém volání zvlášť, chybí generation guard; změna typu během čekání může smíchat snímky nebo dovolit starší odpovědi přepsat novější. Služba používá inkluzivní posledních 30d a nesmazané neprime řádky daného typu, nikoli konkrétní penId. avgDose=sumU/count; avgDaily=sumU/max(celé dny od půlnoci nejstarší dávky,1); recommendation=round(avgDaily*3). Již přijatá identita je CALC-CARTRIDGE-CONSUMPTION, žádná nová klinická autorita.

UI projekce dávky/dny dělá floor(U/kladnýprůměr), díl bez kladného průměru vynechá. U se tisknou s0desetinnými místy. Compactbadge načítá dailymean jen v initState, nemá didUpdateWidget a může si ponechat starší odhad. Jiné odezvy, barvy, pořadí seznamu a absence ValueKey mohou ovlivnit přiřazení state; skutečný Flutter průchod se nekonal.

Výměna vnitřním číselnýmOK nastaví draft trackingtrue, full=remaining=result, now a flagtrue; zásoby ani náplňový reminder tím přímo nemění. Korekce 0 je povolena, changedAt nemění, clamp je 0..infinity; pokud se aktuální hodnota změní, flagcorrection se nastavítrue. Návrat na původní hodnotu jižtrue flag nesmaže. MainnulovatDluh je OR obouflagů, stock pouze výměna. Číselný dialog předvyplňuje celéU a tryParse zamění čárku, ale nemá finite/upperboundvalidátor. Neplatný text vrátínull jakoCancel; výměna odmítá<=0, korekce<0. Nenormální, nekonečné nebo větší-než-full hodnoty nejsou v této vrstvě spolehlivě ošetřené.

## Skladová identita

Klíč novyKlicZasob('pen-refill') vzniká jednou pro nový odečet. První odpovídající kindinsulin a insulin_type v listu určíid, nikoli podtyp či značka. První shodný řádek s nullid skončí null bez dalšího hledání. Retry opakuje původní klíč a známé id; pouze při ještě nevybraném id může list znovu vybírat. Consume posílá Idempotency-Key a nemá vlastní dodatečné množství. Přijatý backendový kontrakt skladu a jeho předchozí runtime důkazy se tady neopakují.

Po consume se zkusí nový list a monitor mirror; chyba této mezifáze se ignoruje. Popup zobrazuje quantity 0při chybějícím čísle; celé množství 0decimal, jiné 1decimal, plurál se řídíqty.round. Kladné days_left tisknefloor, jinak tečku. Mounted po I/O chrání UI přístup, není záruka viditelnosti popupu nebo rollback serveru. Stockfail ukáže retry; savepera už může být dokončené.

## Jehla a neúplné dávky

Jehlový přepínač při prvním zapnutí bez data nastavínow, ale sám nenuluje count. Minus/plus omezuje ovladače na 1..30; původní mimořádnýlimit předemneclampuje. Oranžová count>=max, defaultmax4 je vlastní připomínková volba, nikoli schválený počet bezpečných použití.

„Jehla vyměněna“ nastaví draft trackingtrue,count 0,now a hned awaituje resetNeedleForPen s catch. Skutečný callee zruší frontu oznámení a smaže last/snooze/pending_action prefs. Následný Cancel hlavního editoru vrací konfigurační draft, ale tuto externí změnu nevrátí. Liší se od náplňové výměny, jejíž zásoby a dluh jsou odložené ažza save.

PenUnknownDosesCard čte open() bez penSerial nebo agefiltru a při prázdnu se skryje. Výchozí store z chybyčtení udělá[]; karta nemá vlastníloading/error. Jméno z prvního penIdmatch, jinakserial; čas toLocal bez roku. Doplnit předá do InsulinEntryPage jen původní čas, ID a tentýž store. Nepředává množství, název nebo typ; rapid/1U default formuláře není známý původní údaj. Ruční save nejprve uloží lokální dávku a potom zvlášť markResolved; neúspěchstatusu není důvod k druhému inzulinovému řádku. Nebyla to dávka volá markDismissed bez potvrzení/undo; store chybuzápisu může skrýt. Otevřené neúplné záznamy nejsou 0U dávky v SQL/IOB. Importní 14d a varovné 6h okno nepatří do filtru této karty.

## Smazání, obnova a hranice autority

Smazat? po potvrzení spustí cubit.removePenConfig bez await a hnedpop. UserSettingsService místní sadu přepíše, zkusí odstranit autoPrime settings a zavolá remote delete hook. Stránka sama nemaže dávky, neúplné záznamy, serverové subtype mapování ani obě připomínky; nenabízíundo a automaticky nevytváří novou aktivní konfiguraci.

PenConfigSyncService je již samostatně zdokumentovaná. Hooky jsou skutečně zapojené v injection. Push/DELETE jsou best-effort, poslední serverová kopie může zůstat; pull jen při zcela prázdném seznamu nemá tlačítko na této stránce. Serverová wiremapa nepřenáší model/modelRaw a autoPrime, explicitní step ano. Místní stav, vlastník sady, záloha, subtype mapa a historie dávkových řádků jsou odlišné identity. Podrobnosti zůstávají v [záloze a barvách](pera-zaloha-a-barvy.md).

Staré DIA240/300 v insulinPensSubtypeInfo je doslovnýaplikační text a nepokrývá všechny současné osobní IOB parametry. Nepřebírá se jako nezávislé klinické doporučení. Ani zmínky „bezpečný default“ v komentářích jádra nebo „ověřená podpora“ v UI nejsou novým klinickým/device důkazem. Nová dokumentace nemění dávkovací algoritmus a nepřičítá se jako test aplikace.

<a id="calc-pen-edit-commit"></a>
## Kontrakt potvrzení změn pera

**CALC-PEN-EDIT-COMMIT.** Výstupem helperu `commitPenEdit` je bool úspěchu místního uložení, nikoli společná potvrzenka všech následků. Nejdříve awaituje `savePen(updatedPen)`. Výjimka znamená `false` a cleanup se nevolá. Po úspěchu a při true příznaku změny náplně awaituje cleanup; jeho `false` i zachycená výjimka se ignorují a návrat je `true`.

Caller před prvním await vytvoří `updatedPen`. Příznak cleanupu je výměna **nebo** skutečná ruční korekce zůstatku; sklad se řeší pouze po výměně. Prostřiky, připomínky, mapování jména a sklad následují jako oddělené kroky. Některé pozdější větve čtou stále měnitelný draft. Není to transakce, zámek celého editoru ani rollback po jeho zavření.

| Ručně odvozená posloupnost | Výsledek |
|---|---|
| `savePen` vyhodí výjimku | `false`; bez cleanupu |
| Save úspěšný; cleanup není požadován | `true`; bez cleanupu |
| Save úspěšný; požadovaný cleanup vrátí `false` | `true`; úspěch cleanupu není potvrzen |
| Save úspěšný; požadovaný cleanup vyhodí zachycenou výjimku | `true`; bez rollbacku save |
| Pouze skutečná korekce zůstatku | Cleanup ano; samostatný skladový odečet ne |

Příklady nejsou vykonané testy. Přesné následky vysvětluje část Hlavní uložení. Dluh náplně má samostatnou již existující [výpočtovou kartu](napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="calc-pen-inventory-display"></a>
## Poměr náplně, barva a orientační výdrž

**CALC-PEN-INVENTORY-DISPLAY.** Jde o vlastní zobrazovací pravidlo nad uloženým odhadem U. Při chybějících hodnotách editor použije plný objem 300 U, zůstatek rovný plnému objemu a práh 50 U. Poměr je při kladném plném objemu `clamp(zůstatek / plný_objem, 0, 1)`, jinak 0. To, že proužek má maximum 1, samo neopravuje uložený číselný zůstatek.

Barva je červená při `zůstatek <= práh/2`, jinak oranžová při `zůstatek <= práh`, jinak zelená. Počet dávek je `floor(U / průměr_U_na_dávku)` a počet dnů `floor(U / průměr_U_na_den)`; každý díl se zobrazí pouze při kladném příslušném průměru. Samotné U se tisknou bez desetinných míst. Podkladové průměry používají již popsané [spotřební pravidlo](napln-a-jehla-jadro.md#calc-cartridge-consumption), nejsou nově počítaným klinickým vzorcem.

| Ručně odvozený vstup | Zobrazení |
|---|---|
| Plný objem 300 U, zůstatek 50 U, práh 50 U | Poměr 1/6, oranžová |
| Stejný objem a práh, zůstatek 25 U | Poměr 1/12, červená |
| Zůstatek 400 U, plný objem 300 U | Poměr 1; číselně stále 400 U |
| U = 50, kladný průměr 6 U/dávku a 9 U/den | Přibližně 8 dávek a 5 dnů |
| Jeden průměr 0 nebo záporný | Odpovídající projekce chybí |

Tabulka je ruční odvození, nikoli běh UI. Průměry se načítají samostatně a badge si může podržet starší hodnotu. Počet jehly se porovnává s uloženým limitem, při chybějícím limitu 4; oranžová znamená dosažení aplikačního limitu. Barva, default ani podíl nejsou měření fyzického obsahu, potvrzení vpichů nebo zdravotní doporučení.
