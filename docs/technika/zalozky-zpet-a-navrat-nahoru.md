# Záložky, systémové Zpět a návrat nahoru

[Technický rozcestník](README.md) · [Uživatelský postup](../uzivatel/zalozky-a-tlacitko-zpet.md) · [Směrování aplikace](smerovani-aplikace.md) · [23 individuálních karet](../reference/mobile/navigace-zalozek-a-navrat.md) · [Pole, role a scénáře](../reference/mobile/navigace-zalozek-pole-a-priklady.md)

Současný hlavní rámec používá `MainScaffold._onTabTapped → TabNavigace.onTabTapped` pro spodní lištu a vlastní `BackButtonListener → _handleBack` pro systémové Zpět. `NavratNaZacatek` připojuje kořenový scroll k notifieru. Starší `TabBackHandler` zůstává v souboru, ale ve vymezeném současném `mobile/lib` nemá nalezený přímý konstruktorový caller. Jeho popis je podmíněný kontrakt přítomného kódu, nikoli dnešní provozní cesta.

## Rozsah a vlastnictví

Vlastní soubor `mobile/lib/presentation/widgets/tab_back_handler.dart` má 294 řádků a 23 zachovaných identit: 4 třídy, 3 konstruktory, 11 metod, 1 getter, 1 lokální funkci a 3 literální callbacky. Pět překryvných rolí zahrnuje také lokální visitor a předanou pojmenovanou metodu; nepřičítají se znovu. Třináct polí a 21 parametrů jsou samostatné kontrakty, ne další funkce.

AppRouter, MainScaffold, Menu, Přehled, Deník a ukázkové formuláře jsou přesně vymezené kontexty. Jejich cizí definice se nepřičítají k těmto 23. Zde se také neopakuje výklad celého routeru nebo Menu.

## Přepnutí a reset cílové větve

Pořadí indexů je 0 Přehled, 1 Deník, 2 Statistiky a 3 Menu. Počet čtyř notifierů je místní konstanta, ne dynamický dotaz na router. Pro rozhodnutí se vybírá navigátor **cílového** indexu. Stav odcházející větve zde není univerzálně porovnán ani uložen.

| Podmínka v pořadí vyhodnocení | Navigace | Oznámení a rolování |
|---|---|---|
| Jiný index; cíl Menu/Přehled nevypadá rozpracovaně | `goBranch(index, initialLocation:true)` | Nejdřív změna záložky, po go okamžitý signál nahoru |
| Jiný index; jiný cíl nebo rozpoznané rozpracování | `goBranch(index, initialLocation:false)` | Nejdřív změna záložky; bez zdejšího signálu nahoru |
| Stejný index; navigátor chybí nebo nemůže pop | Reset na initialLocation | Signál s plynule=true, bez změnového oznámení záložky |
| Stejný index; horní route má doNotPop | Zahájení `maybePop` bez await | Formulářový callback může požadavek obsloužit bez popu; bez scroll signálu |
| Stejný index; ostatní rozpoznaná práce | Žádná resetovací akce | Bez změny a scroll signálu |
| Stejný index; zbylý detail | Reset na initialLocation | Okamžitý scroll signál |

`goBranch` má v připnutém go_router 13.2.5 návrat void. `initialLocation:false` obnovuje uložené místo, při první návštěvě využije výchozí lokaci. `initialLocation:true` požaduje výchozí lokaci větve. Nejde o samostatné potvrzení dokončeného layoutu, načtení dat nebo uloženého formuláře.

Vstupní guard není jednotný. `naZacatek(index)` přímo indexuje čtyřpoložkový seznam. `_poslatNaZacatek` naopak rozsah zkontroluje a neplatnou hodnotu ignoruje. `onTabTapped` má jen podmíněný výběr klíče podle délky; záporný index může selhat při indexování keys a index mimo shell později v routeru. Současná lišta předává známé čtyři indexy; není doložen obecný veřejný validátor libovolného čísla.

## Co znamená „vypadá rozpracovaně“

Nejprve `null` nebo `canPop=false` znamená false; kořen se dál neprohlíží. Následuje horní přítomná route: chybějící znamená false, `popDisposition.doNotPop` true, `settings is! Page` true. U `ModalRoute` s dostupným `subtreeContext` rozhodne neprázdný text v některém potomku typu `EditableText`.

Text se trimuje; nezkoumá se rozdíl oproti původnímu stavu a nevynechávají se readOnly či předvyplněná pole. Samotný widget zvoleného kontextu se netestuje, jen jeho potomci. Přepínač, datum nebo jiná upravená netextová hodnota může bez vlastního pop guardu uniknout. Proto tento technický odhad nelze převést na záruku „žádný formulář se nezahodí“.

`horniRoute` používá `popUntil` s konkrétním predikátem, který první route zachytí a ihned vrátí true. V připnutém SDK se true testuje před popem, proto zde neproběhne odstranění route. To není obecná vlastnost každého použití popUntil.

## Signál a skutečný scroll

`_poslatNaZacatek` nejprve nastaví globální `_naposledyPlynule` a pak zvýší čítač dané záložky. Čítač není poloha v pixelech ani historie měření. Getter vrací mutable notifier; libovolná další mutace reference může také oznámit změnu. Existující `SOURCE-FLUTTER-VALUE-NOTIFIER` pokrývá rovnostní kontrakt setteru, zde připnutý `ChangeNotifier` doplňuje synchronní dispatch a reportování výjimek listeneru.

`NavratNaZacatek` registruje při konstrukci metodu listeneru. Menu má `animovat=false` a Přehled `animovat=true`. Pro animaci musí platit zároveň toto pole a aktuální globální plynulost. Jinak se použije okamžitý `jumpTo`. Každá připojená pozice míří na své `minScrollExtent`, nikoli nutně na číselnou nulu. Pozice, která už na minimu je, se přeskočí.

`hasClients` nepotvrzuje `hasContentDimensions`. Pokud pozice ještě nemá rozměry, čtení minScrollExtent může selhat; metoda nemá vlastní catch. Při dispatch přes notifier je výjimka zachycena/reportována ChangeNotifier, nikoli změněna na potvrzení hotového návratu. Bez klientů listener skončí a neplánuje opakování v příštím framu.

`animateTo` se zahájí na požadovaných 300 ms s `Curves.easeOut` a jeho Future se nečeká. Může jej přerušit nová aktivita nebo uživatelský dotyk. `dispose` helperu pouze odebere listener; neruší už zahájenou animaci a nedisponuje cizí controller. Současní callery nejprve odeberou helper, potom vlastní controller.

## Změna záložky a další účinky

`oznamitZmenuZalozky` zvyšuje samostatný notifier ještě před následným goBranch. Posluchači na Přehledu a v Deníku například schovají dočasně ukázané prostřiky; Deník může zahájit vlastní načítání. Navigace a tyto následné operace nejsou jedna transakce. Čítač změny není potvrzení, že router už přepnul obrazovku nebo že datový dotaz skončil.

## Dnešní systémové Zpět

Aktivní `MainScaffold._handleBack` nejprve ověří `canPop` současného branch navigátoru i root navigátoru. Pokud některý dovoluje pop, vrátí false a nechá další rozhodnutí routeru. To není samo o sobě garance, že odchod nezablokuje konkrétní route.

Na kořeni jiné záložky oznámí změnu, zavolá `shell.goBranch(0)` a vrátí true. Defaultní obnova Přehledu je odlišná od resetovacího tapu: neposílá se zde `onTabTapped` ani jeho scroll signál. Na kořeni Přehledu první nebo opožděný stisk uloží `DateTime.now` a zobrazí lokalizovanou výzvu na dvě sekundy. Kratší další rozdíl než dvě sekundy vrací false a požadavek pokračuje routeru/systému; tento aktivní handler přímo nevolá `SystemNavigator.pop`.

Podmínka je přísná nerovnost: přesně 2 s už vede k novému razítku a zprávě. Používá nástěnné hodiny; záporný rozdíl po jejich změně také splní kratší interval. Jde o zdrojovou větev, nikoli pozorovaný incident nebo naměřenou spolehlivost ukončení.

## Přítomný starší obal

`TabBackHandler` by při vložení vytvořil `PopScope(canPop:false)`. Jeho callback při `didPop=true` hned skončí; jiná záložka vede přes `context.go('/dashboard')`. Na jeho Přehledu krátká dvojice stisků zahájí přímo `SystemNavigator.pop` bez await; ostatní případ uloží jeho vlastní statické razítko a zprávu na 2 s.

Toto razítko není `MainScaffold._lastBackPress`. V samotném starším State není reset při dispose nebo při přechodu z jiné záložky. PopScope ani existence této třídy není důkaz, že je dnes obalená každá route. Staré komentáře proto nepřebíjejí skutečné callery.

## Pravidlo, zdroje a hranice ověření

`CALC-MOBILE-TAB-RESET-SCROLL` je kandidát pouze pro technické rozhodovací pravidlo navigace a scroll režimu; `counts_as_new_clinical_algorithm=false`. Vstupy, pořadí větví i limity jsou uvedeny výše. Pravidlo nevyhodnocuje glykémii, dávku nebo bezpečnost léčby.

Primární knihovní podklady tvoří přesně připnuté místní rozsahy Flutter SDK: `navigator.dart:374–392,5510–5600,5648–5664`, `scroll_controller.dart:148–169`, `scroll_position.dart:226–249,884–939`, `scroll_position_with_single_context.dart:174–219`, `change_notifier.dart:413–457,549–564`, `pop_scope.dart:112–146,152–165,176–214`, `system_navigator.dart:41–66`, `routes.dart:2030–2052` a `router.dart:1178–1244`. go_router 13.2.5 má rozsahy `route.dart:1092–1132,1255–1278`. Tato místa dokládají vymezené kontrakty; nejsou tvrzením celého přečtení knihoven nebo nové instalace.

Všechny [konkrétní příklady](../reference/mobile/navigace-zalozek-pole-a-priklady.md#neprovedene-scenare) jsou **NOT_EXECUTED**. Neproběhl import aplikace, DB, skutečné čtení formulářů, test, HTTP, build nebo zařízení. Vlastní pracovní časová osa uchovává celé dříve přečtené tematické diffy; aktivní návod obsahuje jen současný doložený tok.
