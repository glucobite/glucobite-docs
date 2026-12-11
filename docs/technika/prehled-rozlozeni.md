# Rozvržení Přehledu: model, editor a uložení

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/upravit-prehled.md) · [Model a úložiště — jednotlivé deklarace](../reference/mobile/prehled-rozlozeni-model-a-uloziste.md) · [Editor a callbacky](../reference/mobile/prehled-rozlozeni-editor.md)

`DashboardLayout` popisuje pořadí a uživatelské skrytí karet, `DashboardLayoutStore` jeho živý stav a místní uložení, `DashboardLayoutEditorPage` ovládací obrazovku. Skutečné datové karty nadále sestavuje [DashboardPage](../reference/mobile/prehled-reference.md). Níže uvedená pravidla jsou vlastní pravidla prezentace a uchování nastavení. Nejde o klinické algoritmy ani nový výpočet inzulinu.

## Datový tok a vlastníci

Přehled i editor sdílejí `DashboardLayoutStore.instance`, není-li výslovně injektován jiný store. Dva `ValueNotifier` poskytují rozvržení a čtyřprvkový seznam Garmin klíčů. Přehled naslouchá rozvržení pro sestavení karet a Garmin seznamu pro jeho čtyři hodnoty. Editor má tři oddělené listenable podstromy: rozvržení, korekční texty a Garmin pozice.

Produkční `UserSettingsDashboardLayoutBackend` deleguje na `UserSettingsService`. Klíč `dashboard_layout_v1` obsahuje JSON mapu `v/order/hidden`; `dashboard_garmin_slots_v1` samostatný JSON seznam. Čtení `_safeRead` zachytí chybu secure storage a vrátí `null`. Oba raw settery zapisují přímo a jejich chyby zachytí až store. Žádná z těchto čtyř operací nevolá server.

`ensureLoaded` sdílí dosud běžící `_loading`. `_load` čte nejprve layout a potom Garmin sloty; oba výsledky zveřejní až po dokončení obou čtení a kontrole zachycené generace i `_loaded`. Propagovaná chyba druhého čtení nepublikuje ani první. Výchozí adapter však může chybu sám převést na `null`; potom se mohou úspěšně zveřejnit výchozí hodnoty a `_loaded=true` bez rozlišení absence klíče od nečitelného úložiště.

Každý save nastaví svůj notifier i společné `_loaded=true` před čekáním na zápis. Editace jedné části během počátečního čtení proto může potlačit pozdější zveřejnění obou načtených částí, včetně druhé dosud neupravené preference. Nejde o pozorovaný incident; je to podmíněný důsledek konkrétního gate ve zdroji. Editor nemá vlastní zámek počátečního načítání.

## Pravidlo normalizace uloženého rozvržení

<a id="calc-dash-layout-normalize"></a>

**ID:** CALC-DASH-LAYOUT-NORMALIZE. **Implementace:** `DashboardLayout.decode/fromJson/toJson`, `dashboard_layout_store.dart`. **Zařazení:** vlastní technické pravidlo; bez klinické jednotky a bez klinické validace.

**Účel a vstup:** obnovit mapu nastavení i ze staršího či neúplného JSON. Parametry jsou surový text nebo dekódovaný objekt, pevné `defaultOrder` deseti id a seznam `hidden`.

**Postup a výstup:** ne-Map, prázdný nebo nečitelný JSON vrací výchozí model. Z `order` se ponechají pouze známé řetězce a jejich první výskyty. Potom se chybějící známé karty procházejí ve výchozím pořadí. Každá se vloží za nejbližšího výchozího předchůdce, který už v sestavovaném seznamu je; bez něj na začátek. `hidden` přijme pouze známé přesouvatelné id, duplicity odstraňuje set. Výsledné kolekce jsou unmodifiable.

**Příklad:** seznam začínající `tir, iob, cartridge, sensor, garmin, …` bez `supplies` zůstane začínat `tir`; `supplies` se vloží za `sensor`. Neznámé `foo`, podvržené pevné `cgm` a druhé `iob` se nepřijmou. Chybějící celý order se doplní na výchozí desetici.

**Hranice a návaznosti:** pole `v` se při čtení neověřuje, přesto se při zápisu zapisuje `1`. `toJson.hidden` vypisuje id v pořadí `order`. Normalizace se neukládá sama zpět a nerozliší poškození od chybějící preference. `defaults` neobsahuje žádné skrytí; Garmin a korekční přepínač jsou mimo tento model.

## Pravidlo přesunu a převodu indexů

<a id="calc-dash-layout-move"></a>

**ID:** CALC-DASH-LAYOUT-MOVE. **Implementace:** `DashboardLayout.move` a `_CardsList.build.@onReorderItem`. **Zařazení:** vlastní technický adaptér pořadí, nikoli klinický algoritmus.

**Vstup:** seznam délky `n`, platný původní index `o` a cílový index modelu `q` před odebráním. **Převod modelu:** nejprve `t = q − 1`, pokud `q > o`, jinak `t = q`; poté `t = clamp(t, 0, n−1)`. Při neplatném `o` nebo `t == o` se vrátí tentýž objekt. Jinak se prvek z kopie odebere na `o` a vloží na `t`; hidden zůstane stejný.

Flutter `onReorderItem` předává nový index již po odebrání. Editor jej proto při pohybu dolů zvýší o jedna před voláním modelu. Pro přesun z indexu 1 na výsledný index 4 předá modelu 5 a model jej převede zpět na 4. Přímý `move(1,n)` znamená přesun na konec. Záporný cíl se ořízne na začátek.

**Zdroj kontraktu:** [oficiální Flutter API](https://api.flutter.dev/flutter/material/ReorderableListView/onReorderItem.html) a přečtená implementace veřejného lokálního SDK `widgets/reorderable_list.dart`, `_handleReorderItem` (řádky 1010–1031), spolu s poznámkou k migraci `onReorder` v `material/reorderable_list.dart` (74–89). Tyto rozsahy dokládají adaptér SDK, nikoli instalovanou verzi aplikace na telefonu. Původní `onReorder` a novější `onReorderItem` nemají stejný indexový kontrakt.

**Chyby a použití:** indexy zde nemají zdravotní jednotku. Úspěšná transformace pouze vrací nový model; callback rodiče teprve zahájí místní save bez čekání na jeho dokončení. Přetažení samo nedokládá úspěšný zápis.

## Pravidlo skrytí a návratu při varování

<a id="calc-dash-layout-render"></a>

**ID:** CALC-DASH-LAYOUT-RENDER. **Implementace:** `canHide`, `setHidden`, `renderOf`, `hiddenCount` a jejich datoví volající. **Vstup:** id karty, členství v hidden a pevný warningCapable set. **Výstup:** normal, onlyWhenWarning nebo none.

Neskryté id dostane `normal`. Skryté id v `{iob, cartridge, sensor, supplies}` dostane `onlyWhenWarning`, jiné skryté id `none`. Jen id z deseti `defaultOrder` smí vstoupit do hidden. Čtyři pevné horní identity jsou mimo tuto množinu. Přepínač editoru používá `show = !hidden` a ukládá `hide = !show`.

Skutečné varování nepočítá model: patří konkrétním kartám a jejich načteným datům. Režim neznamená, že se musí zobrazit každá povolená karta. U IOB je konkrétním důvodem návratu neúplná dávka pera; u dalších karet náplň, životnost nebo nízké zásoby. Po návratu se hidden nemění, proto `hiddenCount` stále zahrnuje tuto kartu. Patička jen při počtu nad nulu zpřístupní editor. Poznámka o skryté kartě nemá vlastní akci ani čtecí operaci.

**Příklad:** hidden obsahuje `iob` a `oura`. Výstupy jsou onlyWhenWarning pro IOB a none pro Ouru; hiddenCount je 2 i pokud se IOB právě ukáže. Pevné cgm nelze skrýt přes setHidden ani přes obnovený JSON. To nepřekonává chybovou či bezdatovou větev datového Přehledu.

## Pravidlo čtyř Garmin pozic

<a id="calc-dash-garmin-slots"></a>

**ID:** CALC-DASH-GARMIN-SLOTS. **Implementace:** `decodeGarminSlots`, již samostatně evidovaný `GarminMetricKeys.sanitizeSlots` a editor `_setSlot`. **Zařazení:** složení existujících technických pravidel, žádná nová zdravotní metrika.

**Vstupy a parametry:** seznam klíčů, čtyři pozice a jedenáct známých klíčů. Výchozí seznam je `[heart_rate, body_battery, stress, steps]`. Sanitizace vytvoří tuto kopii a pro každou z prvních čtyř pozic přijme pouze známý String; chybná/chybějící pozice si ponechá svůj výchozí klíč, zbytek vstupu se ignoruje. Výstup má vždy délku 4, ale není deduplikovaný.

Editor kopíruje současný seznam, najde první výskyt zvolené metriky a pokud je na jiné pozici, nahradí jej původní metrikou cílového místa. Potom nastaví zvolenou metriku do cíle a zahájí save. Null je beze změny. Indexy a známé klíče zajišťuje dropdown, samotný helper nemá obecnou validaci indexu.

**Příklad:** z výchozího seznamu volba `steps` pro index 0 vytvoří `[steps, body_battery, stress, heart_rate]`. Naproti tomu sanitizace `[steps, steps]` ponechá dvě položky steps a doplní výchozí zbytek. Volba v editoru není všeobecnou opravou již duplicitního uloženého vektoru.

**Jednotky a hranice:** klíče nemají jednu společnou jednotku: tep bpm, skóre Body Battery/stres, kroky, kcal, patra, minuty, breaths/min, SpO₂ % a vzdálenost m podle modelového kontraktu. Výběr nedopočítává měření a nevolá hodinky. Pomlčku, nulu, stáří a denní součty zobrazuje [datová Garmin karta](../uzivatel/prehled.md).

## Zápisy, reset a přepnutí účtu

Oba save nastaví paměť před await, zachytí chybu zápisu jen do diagnostiky a nevracejí bool potvrzení. Nemají společnou write queue, rollback ani kontrolu účtové generace po await. Dvě rychlé změny proto v obecné implementaci backendu mohou dokončit zápisy v jiném pořadí. Zda k tomu došlo na zařízení, z kódu nelze určit.

`resetToDefaults` postupně čeká na save rozvržení a save Garminu; není atomický. Korekční preference se nemění. `_reset` zachytí messenger a lokalizovaný text před čekáním, poté zobrazí zprávu. Nemá nový mounted gate a oba store zápisy mohou pohltit chybu. Zpráva tedy potvrzuje dokončení pokusů, ne nutně obou perzistentních změn.

`AccountSwitchCleanup` má oba klíče v osobním secure-storage seznamu, maže je jednotlivě s fail-open zachycením a poté resetuje singleton v paměti. `resetInMemory` zvýší generaci a zneplatní publikaci starého `_load`. Sám nemaže úložiště a nezruší již rozběhnuté zápisy. Dokončení dřívějšího zápisu po smazání klíče je proto podmíněná souběhová hranice, nikoli doložený přenos dat mezi konkrétními účty.

Přepínač korekčních textů používá registrovaný `UserSettingsService` s okamžitou změnou notifieru a přímým storage write bez lokálního catch; pokud služba není registrována, editor mění pouze statický notifier. Tato větev má jiný chybový kontrakt než dvě save operace store. Nevypíná glykémické alarmy a nemění výpočet dávky.

## Rozsah ověření

Podklad tvoří celé dva primární soubory (364 a 347 řádků), konkrétní rozsahy settings/cleanup/modelu/datové karty a tři celé zdrojové testové soubory. Testové názvy o restartu, přetažení a resetu popisují kontrakt; jejich přečtení není nově úspěšný běh. Analytická očekávání, časová osa a otisky jsou v pracovních podkladech odděleně. Nebyl otevřen skutečný trezor, účet, databáze ani telefon. [Jednotlivé deklarace](../reference/mobile/prehled-rozlozeni-model-a-uloziste.md) odlišují abstraktní kontrakt, skutečný adapter a každý anonymní callback.
