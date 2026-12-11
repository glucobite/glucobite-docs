# Zásoby: API, naskladnění, monitor a dva přehledy

[Individuální reference všech 90 definic](../reference/mobile/zasoby-tok.md) · [Hlavní editor zásob](zasoby-stranka.md)

Tento celek doplňuje šest úplných zdrojů o 1 142 řádcích: SuppliesRepository, SuppliesApiClient, SupplyMonitorService, SupplyStockPrompt, SuppliesStatsCard a SuppliesStep. Všech 90 původních ID má vlastní meaning8 a všech 22 callbacků má samostatnou stálou roli. Jediný úzký syntax průchod dal 90 definic bez diagnostiky; žádná identita, signatura ani sdílený řádkový callback se neslily. Původní raw signatura zůstává zachovaná vedle přesné deklarace. Neproběhlo spuštění aplikace, DB, prefs, HTTP, Flutter/pluginu, notifikace, NFC nebo zařízení.

## Co se děje v každé vrstvě

| Vrstva | Skutečná odpovědnost | Co dokončení nepotvrzuje |
|---|---|---|
| Repository | Šest přímých delegací do API | Žádný vlastní cache, mirror nebo retry. |
| API klient | GET/POST/PATCH/DELETE a dvě operace consume/restock | Samotný serverový commit může předcházet parse chybě klienta. |
| Stock prompt | Nová zásoba z ručně vyplněného množství a parametrů | Není to restock existujícího řádku, nasazení senzoru ani založení pera. |
| Zásoby v průvodci | GET přehled a otevření stock promptu | Jeho GET nezapisuje mirror a nevyhodnocuje low oznámení. |
| Karta ve Statistikách | Vlastní GET, mirror a přehled všech řádků | Je nezávislá na statistickém období a šesti statistických výsledcích. |
| Monitor | Čtení uloženého mirroru a edge flagů | Neprovádí čerstvý GET; příznak ani historie nejsou potvrzení OS doručení. |

Hlavní SuppliesPage je již samostatně popsaný editor. Tento blok neduplikuje jeho ID ani neztotožňuje rozdílné formulářové předvolby. Stejný backendový výpočet výdrže zůstává v `CALC-SUPPLY-DAYS`; serverová receipt pravidla zůstávají u původních endpointových karet.

## API a přesná identita operace

DI vytváří SuppliesApiClient nad sdíleným `ApiClient.dio` a SuppliesRepository nad tímto klientem. Vlastní třídy neregistrují autentizační interceptory, neukládají účet a nekontrolují generaci přihlášení. Serverové endpointy samy ověřují vlastníka podle current user; tyto dvě vrstvy jeho kontrolu nenahrazují.

| Metoda API | Request | Zpracování odpovědi |
|---|---|---|
| list | GET `/api/v1/supplies` | Non-List vrátí []; non-Map položky zahodí; mapy kopíruje do String,dynamic a zachová pořadí. |
| create | POST `/api/v1/supplies`, fields | Nenull mapa; bez idempotency hlavičky. |
| update | PATCH `/api/v1/supplies/<id>`, fields | Nenull mapa; explicitní null nevypouští. |
| delete | DELETE `/api/v1/supplies/<id>` | Tělo ignoruje, vrací void. |
| consume | POST `/api/v1/supplies/<id>/consume` | Bez vlastního body; optional hlavička; raw mapa včetně případného replay pole. |
| restock | POST `/api/v1/supplies/<id>/restock`, amount | Default amount=1, optional hlavička; raw mapa. |

Klient nemá schéma pro jednotlivé computed fields, retry, serializaci ani catch. Ne-listový GET může vypadat jako prázdný sklad; jiná parse chyba se propaguje. POST mohl na serveru uspět, i když klient později nedokáže odpověď převést na mapu. Serverový commit, HTTP odpověď, klientský parse a nové načtení jsou proto odlišné události.

`novyKlicZasob(druh)` skládá `supply-<druh>:<UUID v4>`. Současní callery používají consume, restock a pen-refill. Funkce nevaliduje libovolný argument ani délku: krátké vlastní druhy se vejdou do serverové meze 100 znaků, ale příliš dlouhý vstup se nekrátí. `_options` rozlišuje pouze null; nenull prázdný či dlouhý text přesto pošle v `Idempotency-Key`.

Současný server normalizuje prázdný/příliš dlouhý klíč na žádný klíč. Pro použitelný klíč má receipt dvojici `(supply_id,key)`: stejná operace a množství vrací replay, jiná operace nebo rozdíl amount větší než `1e-9` znamená 409. Consume ořízne quantity dolů na nulu, restock nahoru na 10000; mutation a receipt mají společnou transakci. Parser ani tato dokumentace žádný endpoint nevykonaly. Rozpoznání hlavičky v libovolné nainstalované starší serverové verzi se z dnešního klienta nevyvozuje.

SuppliesPage uchovává při retry ID/klíč a u restock i amount. Inzulínový caller `_deductInsulinSupply` po výměně náplně uchovává původní supplyId i klíč; po consume zkusí znovu list a mirror, chybu tohoto pomocného zrcadlení ignoruje. Senzorová cesta používá deterministické `sensor-supply:<sessionId>` a teprve po potvrzeném výběru skladu volá consume; její helper považuje i 409 za dokončení. To není obecné pravidlo klienta ani nové globální přejmenování receipt významu. Kontextové staré karty a jejich důkazy zůstávají zachované.

## Stock prompt: vlastní předvolby a vytvoření řádku

Skutečné současné callery `showSupplyStockPrompt` jsou AddPenWizard a SuppliesStep. Komentáře zmiňující přímé volání ze SensorHubu jsou zastaralé: dnešní hub obsahuje kartu životnosti a nabídku potvrzeného odečtu, ne tento naskladňovací modal. AddPenWizard nabízí naskladnění až po místním uložení pera; chybu nabídky zachytí a pero nezruší. Explicitní rapid/long má přednost, teprve jiný typ volá `guessInsulinTypeFromName` nad subtype nebo jménem.

Tato heuristika hledá lowercase podřetězce. Celá skupina bazálních klíčů má přednost před skupinou rychlých; null/neznámý název vrátí null. Stock prompt ji sám automaticky nevolá při psaní labelu. Nejde o identifikaci fyzického obsahu pera nebo klinické ověření názvu.

| Místo | Sensor | Insulin |
|---|---|---|
| Sdílený prompt init | caller days nebo 14; práh 2; label caller nebo prázdný | caller units nebo 300; práh 14; typ jen caller, klidně null |
| Prompt presety | FreeStyle Libre 2 a FreeStyle Libre 3 po 14 dnech, Dexcom G7 a Dexcom G6 po 10 | Žádný katalog konkrétního názvu; label je volný text. |
| SuppliesStep caller | Jen přesné libre2 předvyplní FreeStyle Libre 2; vždy 14 dnů | Jen 300 U, bez předaného typu a názvu. |
| Dříve přijatý hlavní editor | Má vlastní defaulty Libre 2 Plus: 15 dnů a Dexcom One+: 10 dnů a jiný kontext | Vlastní dropdowny a předvyplnění z uložených per. |

Vše jsou vlastní číselné předvolby implementace, nikoli nově ověřená specifikace výrobce nebo doporučení pro konkrétního člověka. Kusy, dny a U na plnou náplň jsou rozdílné jednotky. Quantity začíná prázdným textem a zůstává při volbě presetu zachovaná. Klik na senzorový chip vždy přiřadí label/dny, i když callback dostane false. Nullable inzulínový selector naopak opravdu dovoluje prázdnou množinu.

`_parse` nahradí čárku tečkou a trimuje; vrací nullable double. Tři číselné TextField mají znakový filtr číslic/čárky/tečky, ale nemají vlastní úplné validační meze. Submit odmítne qty==null nebo qty<=0 s textem „Bez zadaného množství nelze zásobu hlídat“. Nemá vlastní isFinite či strop. Label se trimuje a prázdný se odešle jako null; quantity a low_threshold jsou v mapě vždy, parametr sensoru se nullable zaokrouhlí na dny, inzulín odešle units_per_item a nullable insulin_type.

Část parsování a sestavení mapy včetně nullable round je před try. Try kryje repository.create a následující UI návrat. Při úspěšné odpovědi a mounted se modal zavře s true. Catch při mounted nastaví saving=false a snackbar „Nepodařilo se uložit do zásob“. Create nemá idempotency klíč a automatický retry se nevytváří; po chybě po serverovém commitu může nový submit vytvořit další řádek.

Prázdný práh zde není totéž co známý editový `FIND-D3-570`: tento prompt posílá POST a současný create handler pro null low_threshold dosadí kind-specific default. Původní nález je o PATCH explicitního null do NOT NULL sloupce; jeho identita, SQL důkaz a status se zde nemění.

Saving vypíná pouze Teď ne a Naskladnit. Textová pole, volby a defaultní možnost modal zavřít přes barrier/drag/back nejsou tímto flagem obecně blokované. Request mapa je hotová před await, takže pozdější psaní nepromění již odeslaná fields. Zavření během POST jej neruší. Wrapper `created??false` proto není univerzální důkaz, že při false/null nic nevzniklo: request mohl doběhnout po zániku State a už nevrátit true přes route. Komentář „nikdy nevyhazuje“ také není obecný catch kolem showModalBottomSheet nebo jeho buildu.

## Dva přehledy mají jiné stavy a jiné následky

SuppliesStatsCard má vlastní loaded=false a prázdný seznam. Init spustí GET, pak await mirror a až poté mounted commit. Do té doby je skrytá, bez vlastního spinneru. Catch nastaví pouze loaded=true; prázdný seznam, chyba GET i mirror chyba po úspěšném GET tedy mohou skončit stejným skrytím karty. Není zde error/retry text, stream, timer nebo reakce na návrat z /supplies. Klepnutí na celou AppCard cestu pushne bez čekání na návratový výsledek.

Karta vykresluje všechny řádky a jen serverové `is_low==true` řídí badge/akcent. Sensor quantity default 0 round a days round; insulin days floor nebo pomlčka s „Spotřeba inzulínu zatím neznámá“. Kladný avg při známých dnech ukáže denní spotřebu: od 10 fixed 0, pod 10 fixed1. Typ rapid/long má přeložený štítek, jiný typ se neodhaduje. Low barva neoznačuje aktuální glykémii. Raw casty a nonfinite hodnoty nejsou chráněné při renderu.

SuppliesStep je nepovinný krok `supplies` mezi PenStep a AppointmentStep. Default showFor zůstává true. Vlastní body poprvé ukáže spinner; GET success uloží items a loading=false, catch jen loguje a ukončí loading. Při počátečním [] tak chyba může vypadat jako „Zatím žádné zásoby.“ Bez samostatného failed stavu to není potvrzení, že sklad skutečně neexistuje.

Po true z obou promptů provede krok nový GET. Tento GET **nevolá saveMirror**. Stejně tak samotný úspěšný create promptu nevyvolává checkAndNotify. Nová zásoba může být na serveru a v seznamu průvodce, zatímco monitor ještě čte starší zrcadlo; nové zrcadlo musí dodat některý skutečný zapisující caller.

Opakovaný load v průvodci nevrací loading na true a nemá pořadový token nebo busy lock, takže přidávací tlačítka mohou zůstat aktivní. Jeho row renderer label netrimuje a generic název použije jen při null; prázdný label tedy zůstává prázdný, na rozdíl od statistické karty. Quantity formatter zobrazí i nenumerický raw údaj přes interpolaci, null jako pomlčku. Krok nemá row edit/delete nebo vlastní low klasifikaci.

## Mirror, edge flag a skutečné oznámení

Mirror ukládá id/kind/label/is_low/count pod `supply_status_mirror`. Null ID přeskočí, číselné ID převádí toInt. Sensor count je zaokrouhlené množství, ostatní kind používá floor days_left nebo 0 při null. Neznámé inzulínové dny tak v samotném mirror count nemají samostatný nullable stav. Jazyk se pokusí zapsat až po mirroru; jeho chyba nechá případný předchozí klíč. Fallback cs vznikne při čtení, pokud jazyk chybí nebo není přesně cs/en/sk.

SaveMirror nevolá show a nemění edge flag. Zapisují jej hlavní editor zásob, dashboardový low přehled, statistická karta a pen-refill po dodatečném GET. Celý JSON se nahradí bez timestampu, verze nebo account owner. Bool výsledky prefs setterů se nekontrolují; dokončení Future neznamená univerzální durable potvrzení.

| Vstup při kontrole | Následek |
|---|---|
| Žádný/empty/neparsovatelný/ne-List mirror | Return bez oznámení i bez čištění starých flagů. |
| Non-Map položka nebo null ID | Přeskočení položky. |
| is_low=true a flag=true | Přeskočení opakovaného pokusu. |
| is_low=true a flag=false/missing | Label/count, histId/payload; await show, await fail-open record, pokus setBool(true). |
| is_low=false a flag=true | Remove flagu, aby další pozdější low mohlo znovu vyvolat pokus. |
| Výjimka v celém průchodu | Log a konec zbytku seznamu; nejde o per-row catch. |

Flag je `supply_low_notified_<id>`. Kontrola nemá CAS nebo zámek přes isolaty: dva kontroloři mohou oba přečíst false. Nemá ani vlastní účetní guard nebo TTL. Když ID zmizí z mirroru, jeho dřívější flag se samo neodstraní. Samostatné clearFlag po DELETE neprovádí reload, nemaže historii a nezruší již zobrazené OS oznámení.

Oznámení používá Android channel supply_low s high importance/priority a platformové ID `5200+(id%100)`. Různá supply ID se stejným zbytkem proto sdílejí hodnotu OS ID; mapování není jedinečné pro neomezený počet zásob. V této metodě není vlastní permission check ani explicitní Darwin detail. Helper kanálu chyby potlačí; samotné vytvoření kanálu nepotvrzuje jeho systémové nastavení nebo doručení.

Po show následuje NotificationCenter.record s vlastním catch a timeoutem 3 s, poté flag. Záznam může selhat nebo doběhnout později a monitor přesto pokračuje na flag. Historie omezuje počet a délku textu podle svého starého kontraktu. Žádný z těchto kroků nepotvrzuje, že uživatel oznámení viděl nebo přečetl.

Payload má kind=supply_low, supply_id a histId. Současný tapTargetFor tento kind nesměruje na /supplies a channel fallback routuje jen pizza. MainScaffold pro null target ukáže pouze dohledaný plný text historie; bez entry/platného pending údaje nemusí otevřít nic. Samotné supply_id v payloadu tedy není implementovaná navigace do konkrétní zásoby.

BackgroundCgmService kanál registruje a checkAndNotify volá při inicializaci a v background cyklu před následujícími CGM návratovými větvemi. Monitor sám timer ani scheduler nezakládá a neobnovuje serverová data. Výsledek závisí na běhu calleru, uloženém mirroru a systémových podmínkách; žádná z těchto cest zde nebyla vykonána.

## Texty a historie

Aktuálních 37 použitých l10n klíčů je zachyceno v cs/en/sk, celkem 111 hodnot. Channel name/description a modelové presety jsou vlastní hardcoded texty. Český notifikační body zní „Dochází: {label} ({count}). Objednejte novou zásobu.“; závorka sama nerozlišuje jednotku, tu přidává význam count podle druhu.

Celá čtená historie má 16 source/file událostí a 15 uložených celých diffů. Červencové změny zakládají vrstvy a přidávají restock, srpnová změna monitoru přidává histId/bigText/historii a wizard získává optional=true. Zářijové změny doplnily Idempotency-Key do klienta/repository a lokalizaci promptu i karty. Z 30. září je přesné původní „Kolik per / náplní máte navíc v zásobě?“ nahrazeno aktuálním „Kolik náplní (nebo jednorázových per) máte doma navíc — kromě té, kterou máte právě v peru?“ a odpovídajícím label textem. Git ARB blob před/po je uložen odděleně; textová změna se nevydává za novou logiku nebo ověření nasazení.

Nové globální CALC/FIND ID se nerezervují. Návrh pouze nabízí odlišeného create-only člena stávajícího `CALC-SUPPLIES-UI-FORM`; původní editor a jeho důkazy musí zůstat samostatně rozpoznatelné. Všech 25 konkrétních starých kontextových karet se zachovává. Metadata QA, syntax parse ani source čtení nejsou aplikační nebo klinické případy.

<a id="stock-prompt-member"></a>
## Odlišný formulář téhož technického kontraktu

Sdílený naskladňovací prompt a jeho použití v průvodci tvoří samostatně rozlišeného create člena `CALC-SUPPLIES-UI-FORM`. Původní [editorová karta](zasoby-stranka.md#calc-supplies-ui-form) zůstává beze změny. Prompt má doslovnou bránu null nebo qty≤0, bez vlastní kontroly konečnosti; jiné předvolby, volný název a nullable typ. Jde o POST bez klíče opakování, nikoli PATCH hlavního editoru ani doplnění existující položky. Zrušení modalu po zahájení požadavku nepotvrzuje jeho zrušení. Tento dodatek nezakládá nový algoritmus ani klinické ověření.
