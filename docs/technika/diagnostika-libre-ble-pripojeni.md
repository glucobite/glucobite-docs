# Diagnostické BLE callery a textové NFC podklady

[Technická příručka](README.md) · [28 úplných karet](../reference/mobile/diagnostika-libre-ble-pripojeni.md) · [Libre 2 Plus laboratorní tok](libre2plus-ble-laboratorni-tok.md) · [Libre 3 pasivní a multi-receiver tok](libre3-ble-pasivni-multi.md) · [NFC adaptéry a aktivace](libre3-nfc-adaptery-a-metadata.md)

## Kde tato vrstva začíná

Diagnostická stránka nabízí oddělené panely Libre 3 BLE (Multi-Receiver), průvodce novým senzorem Libre 2 Plus a samostatné Libre 2 Plus BLE připojení. Vlastní routa `/debug` povolí stránku jen při `kDebugMode`; jinak přesměruje na `/`. Tato omezená cesta není běžný návod na připojení senzoru v produkčním APK.

Sedm zdejších metod je caller vrstva. Vytváří diagnostické instance, skládá parametry, připojuje log listener, aktualizuje stav obrazovky a na určených místech volá úložiště nastavení. Podkladový driver vlastní Bluetooth komunikaci a platformní adaptér NFC. Callback návratu `true`, zelený text nebo symbol zaškrtnutí neprokazují dostupnou čerstvou glykémii. Nativní protokoly, klíče, pevné ukázkové pakety a klinická správnost se v tomto rozsahu znovu neposuzují.

## Libre 3 multi-receiver: start, stav a odpojení

Tlačítko Connect je v panelu vypnuto při `_isBleRunning`; ve stejné době stránka nabízí Disconnect. Startovací metoda má ještě vlastní počáteční guard. Potom ale awaituje čtení uložené Libre 3 BLE adresy a teprve později nastaví UI running. Dvě souběžná vyvolání před dokončením čtení proto tento jediný guard sám nevylučuje. Při vytvoření nového driveru předá permission a settings service z DI.

Před startem driveru nastaví `Starting...`, vymaže textový výpis a vynuluje počítadlo notifikací. Získaná nullable adresa je `targetAddress`; null není zde přepsáno na pevnou adresu. Vlastní chování podkladového skenování je popsáno u [driveru](../reference/mobile/libre3-ble-pasivni-multi.md). Status callback při `mounted=false` pouze přestane měnit UI. Jinak zkopíruje fázi, počet a aktuální `multiLog`. Pokud `status.error` není null, zruší running; ani prázdný chybový řetězec není null.

Normální návrat startovacího Future obnoví jen text logu. Nevynuluje automaticky `_isBleRunning`, nepotvrzuje měření a neznamená konec všech driverových operací. Není zde catch/finally nebo vlastní timeout. Po prvním await čtení adresy není nová kontrola mounted před startovacím setState; další změny UI již mají svoje konkrétní guardy. Toto je zdrojová smlouva, nikoli pozorovaný pád na telefonu.

Odpojení provede driverovou operaci jen při nenulové instanci. Teprve po úspěšném await a při mounted nastaví `Disconnected`, running=false a log. Při null driveru nic nepřepisuje. Při výjimce z odpojení nemá vlastní chybový stav ani rollback. Celý driver zde nemaže nebo automaticky neuvolňuje.

## Dvě cesty přímého Libre 2 Plus připojení

Obě cesty sdílejí `_l2pBleDriver`, running flag a BLE log, ale mají odlišné guardy a perzistenci. Samostatný Connect Direct má vlastní busy guard i test `mac==null || mac.isEmpty`. Krok 2 průvodce má vlastní test chybějící/prázdné MAC, ale žádný interní busy guard. Jeho tlačítko se povoluje při nenulové MAC a vypnutém running; neprázdnost kontroluje až metoda.

Při chybějící MAC se pouze nastaví zpráva požadující Krok 1. Metoda nekonstruuje nový driver a nemaže všechny staré údaje. Při neprázdném vstupu obě cesty dispose dosavadní instanci a vytvoří novou. Caller nevaliduje formát MAC ani ji netrimuje. Místní průchod guardem proto není potvrzení, že adresu přijme platforma nebo že jde o správný senzor.

Průvodcovská varianta navíc zpracuje nenulové textové patchInfo. Dělí je přesně `split(' ')`, převádí každý token `int.parse(...,radix:16)` a předá seznam setteru driveru. Není zde trim, přeskočení prázdných tokenů, zachycení chyby, omezení délky nebo byte rozsahu. Dvojitá mezera či okrajová mezera může vést k neplatnému prázdnému tokenu. Tato část běží po vytvoření nového driveru a před nastavením connecting UI. Neplatný vstup tedy nemá vlastní převod na čitelný chybový návrat této caller metody.

Po přípravě obě cesty nastaví running, connecting text a prázdný log, přihlásí log stream a awaitují `connectDirect`. Po návratu při mounted přepíší výsledek a historii. Při false vynulují running; při true jej nevynulují, aby panel mohl nabízet odpojení. Samostatná cesta neukládá MAC. Průvodcovská cesta při true nejprve zobrazí úspěšné UI a teprve potom awaituje uložení MAC do settings. Chybu tohoto uložení zde nemá kdo převést na nový stav nebo vrátit zpět.

## Co znamená logový listener

Každá připojovací cesta volá `logStream.listen` s callbackem pro `String`. Argument `entry` ale nepoužívá. Místo něj bere celou `logHistory` z aktuálního měnitelného pole `_l2pBleDriver`. Při připojené instanci nastaví pozitivní Connected text, při `isConnected=false` ponechá předchozí text. Samotná tato větev tedy nemusí odstranit dřívější úspěšný popisek. Průvodcovský listener nemění guide status.

Subscription se zde neukládá a není zde vlastní `onError`, `onDone`, generation token nebo cancellation. Pozdní událost ze staršího streamu a nová instance v poli nemají v této vrstvě explicitní párovací kontrolu. Lifecycle stránky deleguje dispose driveru, ale mounted guard sám nezruší už rozběhnutý Future nebo všechny zdroje událostí. Podkladové dispose se tu znovu nepřezkoumává jako kompletní algoritmus.

## NFC krok: textová interpretace a uložená záloha

Krok 1 nastaví scanning a výzvu ještě před blokem try. Vlastní metoda nemá počáteční scanning guard, blokování má tlačítko. Vytvoří `Libre3NfcScanDriver` a awaituje `gen2ReadAttribute()`. Tento již popsaný adaptér vrací textové logy, včetně chybových textů v některých větvích. Caller nečte samostatné typované `success` nebo DTO senzoru; interpretuje seznam řádků.

Řádek pro UID musí obsahovat přesně `UID:` nebo `uid:` a někde vyhovět regexu dvou hex párů oddělených whitespace nebo dvojtečkou. Potom se nevezme jen regex match, ale celý text za první dvojtečkou s trim. Nejde o úplnou kontrolu délky či struktury UID. Pro patchInfo se testuje case-insensitive obsah `patchinfo` a vezme text za první dvojtečkou bez obdobné hex kontroly. Pokud se první dvojtečka nenajde, substring začne na nule. Pozdější odpovídající řádek může přepsat dřívější.

Když parsování nedá UID, doplní se pomocí `getLibre3SensorUid()`. Jde o uloženou zálohu z jiného pojmenovaného sensorového nastavení, nikoli automatický důkaz, že právě NFC čtení načetlo aktuální Libre 2 Plus. MAC se zde z textu NFC neodvozuje; bere se uložená Libre 2 Plus BLE adresa. Tyto metody samy neprovádějí kontrolu účtu, serveru nebo vazby UID k této adrese.

UI úspěch se řídí pouze `uid!=null`. I prázdný uložený UID je nenulový. Varování o chybějící MAC používá jen `mac==null`, zatímco následná connect metoda odmítá také prázdný řetězec. Nalezené UID proto není totéž co použitelná MAC, dokončené připojení nebo dostupná glykémie. Při UID null se zobrazí nenalezení a první tři logy. Pole guide UID dostane zástupný text, nikoli null.

Souhrnný výpis obsahuje UID, patchInfo, uloženou MAC, UTC ISO čas zpracování a prvních deset řádků. Tento čas není čas vzniku zdravotního měření. Výpis a některé status texty nejsou v těchto callerech maskované; mohou nést identifikátory, i když některé vlastní logy driveru používají maskování. Dokumentace proto pracuje pouze se symbolickými vstupy a nekopíruje skutečné adresy, UID nebo obsah paketů. Zobrazení v diagnostice není automatické oprávnění takový výpis zveřejnit.

Po nastavení UI se odděleně zapisuje nenulové UID a potom nenulové patchInfo. Není to transakce. Selhání druhého zápisu může zanechat první zápis hotový; catch při mounted vypne scanning a zobrazí `NFC chyba`, ale nesmaže všechny dříve zobrazené údaje ani nevrátí první zápis. Zpráva může tedy vzniknout i z persistence, nikoli jen NFC operace. Po await obou čtení settings není další samostatný mounted guard před úspěšným setState.

## Odpojení a offline delegace

Libre 2 Plus odpojení awaituje nullable `_l2pBleDriver?.disconnect()`. Při mounted potom čte `_l2pBleDriver!.logHistory`, což není pro nulovou instanci plně obsloužené. UI běžně nabízí Disconnect podle running flagu; tento zdrojový okraj sám není důkaz konkrétního pádu. Metoda nemaže guide UID, MAC nebo patchInfo a nemá catch/finally.

Test 46B Offline nemá ve svém call-site podmínku připojení. Caller vytvoří driver jen při null, zavolá existující `testAssembleAndDecrypt()` a při mounted zkopíruje log. Nevrací bool schválení dešifrování, neověřuje čerstvé zařízení a neimportuje žádný nový měřený údaj. Obsah pevného ukázkového paketu a podkladové kryptografické algoritmy patří dřívějšímu samostatnému rozsahu. Zde se žádný takový test nespustil.

## Hranice této dokumentace

Každá z [28 jednotlivých karet](../reference/mobile/diagnostika-libre-ble-pripojeni.md) má plný typový kontrakt, vlastní průběh a konkrétní příklad **NOT_EXECUTED**. Ukázky vysvětlují větve a mezní konfigurace ručním čtením zdroje. Nejsou to výsledky BLE/NFC, parseru, nativního dešifrování, widget testu nebo telefonu. Vlastní chyby a nečekané návraty se zde nevydávají za pozorovaný provozní incident a neprovádí se změna aplikace.
