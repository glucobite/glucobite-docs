# Stránka zásob: načtení, operace a formuláře

`SuppliesPage` zobrazuje serverový seznam zásob a nabízí přidání, úpravu, odečet jednoho kusu, doplnění zadaného množství a smazání. Jednotlivé funkce a callbacky vysvětluje [reference](../reference/mobile/zasoby-stranka.md).

## Vstup na stránku a stav načtení

Router sestaví `const SuppliesPage()` pro `/supplies` pod názvem `supplies`. Na tutéž cestu vedou menu, karta nízkých zásob na dashboardu a `SuppliesStatsCard`. Stránka nepřebírá ID ani druh zásoby jako parametr trasy. Stav si při konstrukci získá `SuppliesRepository` z GetIt; chybějící registrace může selhat ještě před `initState`.

`initState` spustí `_load()` bez čekání. Na začátku `_load` synchronně nastaví `loading=true` a vymaže chybu, pak postupně čeká na `repo.list()` a `SupplyMonitorService.saveMirror(list)`. Až poté kontroluje `mounted` a uloží seznam se stavem `loading=false`. Zachycená chyba při živém stavu vyplní `_error` a ukončí spinner. Úvodní `setState` stojí před `try`; volání po zániku stavu tedy tato obsluha nechrání.

| Větev | Co uživatel vidí | Skutečná návaznost |
|---|---|---|
| Načítání | Spinner | Seznam ani chyba se zatím nevykreslují. |
| Chyba | Seznam s chybovým textem a tlačítkem | Tlačítko má text `supplyAdd`, ale volá `_load`, nikoli formulář. |
| Prázdný seznam | `Day1EmptyState` s akcí přidat | Akce otevře nový formulář; prázdný stav je rolovatelný podle kontraktu tohoto widgetu. |
| Neprázdný seznam | Karty zásob | Pořadí přebírá serverové `kind,id`; stránka dál netřídí a nemá stránkovací limit. |

`RefreshIndicator` i dokončené mutace vyvolají další `_load`. Neexistuje vlastní observer, timer, stream ani polling. Současné požadavky nemají čítač generace, rušení, serializaci ani kontrolu účtu. Starší odpověď může přepsat novější. Odchod ze stránky neukončí již zahájené I/O; `mounted` chrání až konkrétní pozdější změny UI. API klient převádí neočekávaný ne-listový GET výsledek na prázdný seznam, takže prázdná větev sama nepotvrzuje skutečný prázdný serverový obsah.

## Serverový výsledek, zrcadlo a oznámení

Úspěšný GET sám nestačí k úspěchu `_load`: před commitem musí bez výjimky doběhnout `saveMirror(list)`. Výjimka z nezachycené části mirroru může zobrazit chybu i po úspěšném serverovém čtení. `saveMirror` však nekontroluje návratové `bool` obou `prefs.setString`; dokončený await tak nepotvrzuje úspěšný výsledek zápisu nebo trvalé uložení. Pokus o JSON zápis a oddělený jazykový krok předcházejí kontrole `mounted`; jazykový krok navíc vlastní výjimku potlačí.

`saveMirror` v monitorovací službě obnoví prefs a ukládá JSON obsahující ID, druh, label, serverové `is_low` a prezentační počet. U senzoru počet zaokrouhlí z množství; u inzulínu vychází z celých dnů výdrže, při neznámé výdrži použije nulu. Jazyk ukládá samostatně s vlastním zachycením chyby. Samotné `saveMirror` žádné oznámení nevyvolává.

Teprve jiná cesta `checkAndNotify` vyhodnocuje flagy, volá zobrazení oznámení, zapisuje historii a nastavuje flag. Dokončení této posloupnosti dokládá pokus a místní záznam, nikoli skutečné zobrazení nebo přečtení operačním systémem. `clearFlag(id)` při mazání odstraní příznak hrany; samo nestahuje již doručené oznámení. Stránka nevyžaduje notifikační oprávnění a nenastavuje scheduler. Tento kontext rozšiřuje vztahy stránky, nepřepisuje dosavadní karty služby ani jejich runtime důkazy.

## Odečet a doplnění se stejným klíčem při opakování

Nový klik na odečet vytvoří klíč pomocí `novyKlicZasob('consume')`: obal obsahuje druh operace a nové UUID v4. `_consume` odešle POST pro jedno ID a poté čeká na `_load`. Při chybě vnější větve nabídne snackbar s opakováním stejného ID a stejného klíče. Další běžný klik má nový klíč a představuje další operaci.

Doplnění nejprve otevře `_RestockDialog` s textem `1`. Potvrzení nahradí čárku tečkou, použije `double.tryParse` a zavře dialog s `double?`, včetně `null` při neparsovatelném textu. Dialog nemá validační řádek. Parent při `null` nebo `<=0` skončí; po kontrole `mounted` vytvoří nový restock klíč a předá množství do `_restockOdeslat`. Opakování drží stejné ID, množství i klíč a dialog znovu neotevírá.

| Krok | Co je zachováno | Co z něj neplyne |
|---|---|---|
| Nový consume/restock | Nový klíč jedné operace | Není to globální zákaz dvojkliku. |
| Retry snackbar | Stejné ID a klíč; u restock také stejné množství | Není nový výběr množství ani obnovená kontrola účtu. |
| POST dokončen | Serverová odpověď se zpracuje klientem | Následující GET nebo mirror může ještě selhat. |
| `_load` zachytí chybu | Page zobrazí vlastní error stav | Tato běžná chyba obnovení se už nemusí propagovat do vnějšího retry mutation. |
| Klik na Retry | Znovu se ověří `mounted`, pak `unawaited(znovu())` | Callback nepřidává busy guard ani obecný catch této Future. |

Současný server `_apply_supply_operation` uzamyká vlastněnou zásobu a hledá receipt podle dvojice `(supply_id,key)`. Stejný klíč se stejnou operací a množstvím vrací aktuální zásobu jako replay bez další změny. Jiná operace nebo rozdíl množství větší než `1e-9` vede na 409. Odečet nepustí množství pod nulu, doplnění omezuje množství na 10000. Receipt a změna patří do jedné transakce; ošetření unikátního konfliktu po rollbacku kontroluje receipt znovu. Odpověď se dopočítává po commitu, takže i chyba odpovědi může nastat po změně. Stránka replay zvlášť nevykresluje. Prázdný externí klíč po `strip()` nebo klíč delší než 100 znaků server normalizuje na `None`, čímž se ochrana klíčem neuplatní; vlastní generovaný UUID obal tuto mez délkou nepřekračuje.

Nejde o evidenci skutečně podané dávky, výměny senzoru ani skenu pera. Karty jen mění množství zásoby.

## Přidání, úprava a smazání

FAB, prázdný stav a edit karty otevřou modal `_SupplyForm`. `null` výsledek znamená bez odeslání. Vrácená mapa vede na create při původním `existing==null`, jinak na update ID z původní mapy; poté následuje nový GET a mirror. V této cestě nejsou idempotency klíče ani kontrola `mounted` bezprostředně po zavření sheetu před requestem a úvodním `_load.setState`. Obecný snackbar proto nerozlišuje odmítnutí serverem od chyby po již provedené změně.

Smazání nemá potvrzovací dialog. Pořadí je `DELETE → clearFlag(id) → _load`. Pozdější chyba odstranění flagu nebo obnovení nevrátí smazaný serverový řádek. Smazání zásoby také nepředstavuje zrušení již zobrazené notifikace.

Položkové closure uvnitř `itemBuilder` zachytí index `i`, avšak při kliknutí čtou aktuální `_supplies[i]`. Nedrží neměnnou kopii ID předané při dřívějším vykreslení. U consume, restock a delete se ID převádí na `int` přímo v položkové closure, takže index nebo cast mohou selhat před vstupem do cílové metody. Edit closure pouze indexuje původní mapu; převod `existing['id'] as int` následuje až v `_openForm` uvnitř jeho `try`, po návratu potvrzených polí ze sheetu. Žádná mutace nemá společné zablokování dalších akcí.

## Předvolby a převzetí kontextu

Níže uvedená čísla a názvy jsou vlastní pravidla UI ve zdroji. Rozbor je nevydává za doporučení léčby ani za ověřenou specifikaci životnosti výrobku.

| Větev | Předvolba | Důležitá mez |
|---|---|---|
| Senzor | Libre 2 Plus: 15 dnů; Dexcom One+: 10 dnů | `_sensorDaysFor` vrátí pro jiný přesný label 14 dnů. |
| Senzorový práh | 2 kusy | Vlastní editovatelný práh zásoby. |
| Inzulín | 300 U v plné náplni, práh 14 dnů, typ `rapid` | Množství kusů začíná prázdným textem. |
| Název rychlého inzulínu | Fiasp, NovoRapid, Humalog, Apidra, Lyumjev, Rychlý inzulín | Nabídka se vybírá podle typu. |
| Název bazálního inzulínu | Tresiba, Lantus, Levemir, Toujeo, Abasaglar, Bazální inzulín | Heuristika názvu není rozpoznání fyzického obsahu pera. |

Při editaci se původní neznámý label senzoru vloží do nabídky na začátek. U inzulínu má přednost platný uložený typ `rapid/long`; jinak se odhaduje bazální typ podle podřetězce známého jména. `_insulinNameOptions` rovněž zachová starý neznámý název jako první položku. Nový volný text pro název zde není, ale starý custom label tedy není automaticky zakázán. `_fmt` vrací prázdný text pro `null`, celé hodnoty bez `.0`, ostatní přes `toString`; neuplatňuje zaokrouhlení na jedno desetinné místo.

Nový senzor získává předvolbu z connection flags: Dexcom jen při `dexcomConnected && !libreLoggedIn`, jinak Libre. `LibreLinkUpService.isLoggedIn` je v tomto konkrétním getteru test přítomnosti tokenu, nikoli aktivní kontakt se senzorem. Dexcom flag je secure hodnota porovnaná s textem `'true'`. Nečtou se skutečné hodnoty účtu ani tokenů; dokumentován je pouze deklarovaný zdrojový kontrakt. Edit senzoru tuto kontextovou větev přeskočí.

Inzulínová větev načte uložené `PenConfig`. U nového formuláře a právě jednoho pera automaticky zavolá `_applyPen`; jinak nabídne výběr. `_applyPen` hledá první odpovídající `penId`, přiřadí `_fromPenId` i při nenalezení a bez nalezeného pera ponechá ostatní dosavadní fields. Přesný typ `long` volí bazální větev s prvním známým jménem v pevném pořadí, ostatní typy rychlou větev se subtype mapou a obecným fallbackem. Objem přebírá z kladného `cartridgeFullU`, nikoli `remainingU`. Neprovádí NFC čtení, přepis konfigurace pera ani odhad zbývající náplně.

Kontextové Future mají jen kontrolu `mounted` a chyby ignorují. Nemají generační kontrolu druhu, ruční volby nebo účtu. Pozdní výsledek může změnit ručně zvolený label či pole po mezitím provedené změně druhu. Změna druhu ponechává množství a přes `??=` může zachovat dřívější label či typ; změna inzulínového typu odstraní název mimo nový pevný seznam, ale nepřenastaví objem ani pen ID. Výběrové callbacky čtou `Set.first` bez vlastní kontroly prázdné množiny.

## Validace a mapa odesílaných polí

Formulář má validátor neprázdného labelu a validátor množství. Ten po náhradě čárky tečkou vyžaduje parsovatelné číslo a `n>=0`, ale nekontroluje `isFinite` ani serverový strop. Parametr životnosti/objemu a práh nemají vlastní validátory. Znakové input formatters dovolují číslice, čárku a tečku; samy neprokazují úplnou číselnou smlouvu.

`_submit` po `Form.validate` vytvoří `label`, `quantity=_parse(...)??0` a `low_threshold=_parse(...)`, i pokud je poslední hodnota `null`. `kind` přidává jen create. Senzor přidá `days_per_item` přes nullable `.round()`, inzulín `units_per_item` a `insulin_type`. `auto_track` zde uživatel nemění a mapa jej neobsahuje. `Navigator.pop(fields)` vrací návrh parentu; není potvrzením serverového zápisu.

Serverové modely deklarují konečné hodnoty: množství 0–10000, objem 1–10000 U, senzorové dny 1–90, práh 0–10000 a kladné doplnění nejvýše 10000. Ne všechny tyto meze jsou vyjádřeny místní validací. Serverový `SupplyUpdate` připouští explicitní `null` u některých fields. Při editaci prázdného nebo neparsovatelného prahu vede aktuální `_submit` konkrétně na `low_threshold:null`; `model_dump(exclude_unset=True)` explicitní null ponechá, zatímco sloupec `UserSupply.low_threshold` má `NOT NULL`. Jde o doloženého mobilního callera dosavadního `FIND-D3-570`, nikoli o nový nález nebo nový SQL případ. Původní status, důkaz a runtime evidence nálezu zůstávají zachovány.

## Co je vypočítané serverem a co jen zobrazené

`_SupplyCard` považuje za senzor pouze přesné `kind=='sensor'`, ostatní hodnoty vykresluje inzulínovou větví. Ořezaný neprázdný label má přednost před obecným názvem. Zvýraznění určuje přesné `is_low==true` ze serveru, nikoli zdejší čerstvý výpočet klinického stavu.

| Hodnota | Zobrazení karty | Význam meze |
|---|---|---|
| Senzorové množství | Chybějící jako 0, jinak `round()` | Nezachovává desetinné kusy v textu. |
| Senzorové `days_left` | Při nenull `round()` | Přibližná výdrž, nikoli datum expirace. |
| Inzulínové `days_left` | Nenull `floor()`, jinak neznámá rezerva | Neznámá výdrž se nezaměňuje za nulu. |
| Inzulínové `avg_daily_use` | Pouze při známých dnech a kladném průměru | `_fmtUse`: od 10 bez desetiny, pod 10 jedna desetina. |
| `insulin_type` | Překlad `rapid/long`, jinak bez typového textu | Card se nepokouší typ odhadovat z labelu. |

Server v `_to_response` počítá senzorové dny z množství a dnů na kus s fallbackem 14, inzulínovou rezervu z množství a plného objemu s fallbackem 300. Průměrná inzulínová spotřeba vychází z příslušné serverové historie dávek a stávajícího pravidla `CALC-SUPPLY-DAYS`; stránka ji z DAO znovu nepočítá. Neznámý průměr může dát `days_left=null` a `is_low=false`, zatímco nulové množství je nízké i bez známé spotřeby. Typové casty raw map a nekonečné hodnoty nejsou v renderu chráněné. Karta nemá vlastní stáří výsledku, timestamp, timer ani informaci o doručení oznámení.

## Texty a ověření

Rámcové texty stránky mají české,anglické a slovenské překlady. Zrušení doplňovacího dialogu používá MaterialLocalizations. Chyba načtení nerozlišuje,který předchozí serverový nebo místní krok již proběhl.

Celá stránka a všechny její individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Přesné deklarace a původní inventární signatury jsou dvě zachované reprezentace stejné identity. Nebyla spuštěna aplikace,server,DB,prefs,NFC,HTTP nebo notifikace. Klinická platnost předvoleb,skutečný transport a telefonní průchod se tím neprokazují.

<a id="calc-supplies-ui-form"></a>
## Předvyplnění a návratová mapa zásobového formuláře

**ID `CALC-SUPPLIES-UI-FORM`.** Druh, název, množství, práh a parametr zásoby; kontext připojení a uložená pera. Senzorové dny, inzulínové U a kusy jsou oddělené jednotky.

Předvolba senzoru je podle přesného názvu 15 nebo 10 dní, jinak 14 dní. Nový kontext volí Dexcom pouze při jeho příznaku připojení a bez přihlášení Libre. Inzulín přebírá kladný plný objem pera, nikoli zbývající. Formulář ověřuje neprázdný název a parsovatelné množství nejméně 0; ostatní serverové číselné meze neopakuje úplně. Mapa obsahuje low_threshold i při null; kind přidá jen při vytváření.

Prázdný editovaný práh je explicitní null, nikoli vynechaná hodnota PATCH. Pozdní kontext může přepsat ruční volbu. Potvrzení formuláře vrací mapu a není potvrzením serveru. Staticky odvozeno; nový případ se nevykonal.

Předvolby nejsou specifikace výrobce ani léčebná doporučení. Serverové potvrzení operace, denní spotřeba a CALC-SUPPLY-DAYS zůstávají oddělené. Bez nového nativního, SQL, HTTP nebo klinického převzetí.

<a id="calc-supplies-ui-status"></a>
## Zobrazení počtu, výdrže a denní spotřeby

**ID `CALC-SUPPLIES-UI-STATUS`.** Serverová mapa s poli kind, quantity, days_left, avg_daily_use, is_low, label a insulin_type.

Přesné kind=sensor zaokrouhlí množství i známé dny pomocí round. Inzulínové dny používají floor a neznámá výdrž zůstává neznámou rezervou. Spotřeba se ukáže jen při známých dnech a kladném průměru; od 10 bez desetinného místa, pod 10 s jedním. Barvu nízké zásoby určuje serverové is_low==true.

Neznámé inzulínové dny nejsou 0. Zaokrouhlený senzorový počet nemusí zobrazit desetinné kusy. Stránka sama nepočítá denní spotřebu nebo výdrž z DAO. Staticky odvozeno; nový případ se nevykonal.

Jde o zobrazení, nikoli nový fyziologický výpočet, doklad čerstvosti nebo doručení notifikace. Bez nového nativního, SQL, HTTP nebo klinického převzetí.

[Samostatný naskladňovací prompt a propojení zásob](zasoby-tok.md) používají jiné vstupní předvolby a create kontrakt; nejsou totožným editorem ani aliasem jeho funkcí.
