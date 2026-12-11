# Rozbalení rozpisu dávky

[Technická příručka](README.md) · [Živý vzhled](vzhled-aplikace.md) · [Reference rozpisu](../reference/mobile/rozpis-davky.md) · [Aplikační notifier](../reference/mobile/app-settings-notifier.md) · [Nastavení](../uzivatel/nastaveni.md) · [Vydání](../zmeny/vydani.md)

Volba rozpisu určuje, zda se nově vytvořená karta doporučené dávky otevře s podrobnými řádky. Existují dvě nezávislé hodnoty: uložený výchozí stav telefonu a místní stav konkrétní otevřené karty. Popis odpovídá současnému zdroji; [matice vydání](../zmeny/vydani.md) samostatně rozlišuje kód, sestavení a doloženou instalaci. Nový dokumentační průchod telefonu neproběhl.

## Dvě úrovně volby

| Ovládání | Co mění | Kde se uchovává |
|---|---|---|
| Nastavení → Inzulín a pera → Výpočet dávky: zobrazit rozpis automaticky | Výchozí hodnota pro nově vytvořené stavy karty | SharedPreferences, klíč show_bolus_breakdown; sdílený ValueNotifier |
| Zobrazit výpočet / Skrýt výpočet na kartě | Pouze tuto otevřenou kartu | _RozpisPrepinacState, bez zápisu preferencí |

Výchozí hodnota je false: rozpis je sbalený. _RozpisPrepinacState používá late inicializaci, takže globální boolean přečte při prvním použití, typicky při prvním build. Pozdější změnu globálního notifieru neposlouchá. Překreslení rodiče se zachovaným State místní volbu ponechá; nově vytvořený State ji načte znovu. Samotné zavolání konstruktoru widgetu není záruka nového State.

Tlačítko na kartě se nabízí při přítomném breakdown. Samotný popis použitého ISF bez breakdown již tlačítko nevytváří. Lokalizovaný text a ikona se přepínají podle místního booleanu. Callback nejdřív kontroluje mounted a potom v setState neguje hodnotu. Nemá zápis do prefs nebo API.

## Co zůstává vidět

Podmínka rozbalení obaluje výživový základ, úpravy a shrnutí/rovnici. Mimo ni zůstávají hlavní číslo dávky, údaj Na pero, box stropu aktivního inzulinu, běžný řádek použitého ISF, informace o výrazné týdenní změně ISF a další samostatná upozornění. Řádek ISF stále vyžaduje přítomný popis; sbalení jej však neskrývá. Uvnitř breakdown metody jsou mimo podmínku také řádky bezpečnostních zásahů a předstih podání, pokud je podle jejich původních podmínek co zobrazit.

„Zůstává vidět“ tedy neznamená zobrazení chybějícího údaje nebo neaktivního upozornění. Znamená, že sbalení nepřidává další důvod jejich skrytí. Nový boolean se předává jen vykreslovací vrstvě; tato změna nepřidává vstup do výpočtu návrhu. Kompletní klinická nebo numerická regrese kalkulačky při tvorbě dokumentace provedena nebyla.

Tato stránka vysvětluje ukládání volby a místní rozbalení. Z MealInsightCard jsou zde samostatně referencované tlačítko a dvě stavové třídy. Úplnou referenci zbytku souboru doplňuje [výklad celé karty](karta-navrhu.md).

## Načtení, zápis a chyby

RozpisVypoctuStore.load používá getBool. Chybějící hodnota, nepřijatelný typ nebo výjimka znamenají false. Výjimka se zapíše do technického logu. Metoda vždy nastaví sdílený notifier na výsledek, takže chyba čtení může dřívější true v paměti přepnout na false.

Save nejprve změní sdílenou paměťovou hodnotu a teprve potom získá prefs a volá setBool. Výjimku pohltí a zaloguje. Návratové false ze setBool ignoruje bez logu. UI tedy může ukazovat zapnutou volbu i bez úspěšného uložení; při dalším načtení se použije skutečný uložený stav nebo výchozí false.

Volba je místní pro zařízení. Není součástí serverové zálohy UserSettingsService a AccountSwitchCleanup ji přidává mezi zachované klíče zařízení. Přepnutí uživatele ji samo nesmaže.

## Napojení aplikace

AppSettingsNotifier přijímá RozpisVypoctuStore konstruktorovým parametrem. Getter vrací statický ValueNotifier ze store, setter deleguje save. Nepoužívá obecné notifyListeners, takže nevyvolává oznámení celého tématu.

Při startovním load přichází nové čtení po jazyku, režimu, akcentu a prostřicích. Pokud předchozí část vyhodí nepohlcenou chybu, čtení rozpisu se neprovede. RozpisVypoctuTile používá vlastní ValueListenableBuilder, lokalizovaný SwitchListTile a přímý setter. V Nastavení je za volbou prostřiků a před nastavením IOB.

## Ověření

22 kontrol vykonalo celý store, současný AppSettingsNotifier a přesně obě nové stavové třídy karty s náhradami prefs, notifieru a Flutter State. Čtyři další kontroly původního úklidu doložily klasifikaci nového klíče a zachování obou booleanů při přepnutí účtu. Skutečný trezor, preference, odstranění dat, oznámení nebo vykreslení telefonu nebyly použity.

Při aktualizaci dřívější reference byla tři změněná místa Notifieru a tři místa Nastavení porovnána se zachovaným zdrojem. Pět již popsaných helperů historie v BolusCalculatorApiClient zůstalo textově shodných; změna oslovení ve zbytku souboru není vykázána jako úplná revize celého klienta.

Při doplnění U6-F1 byl znovu přečten celý diff a všech osm již popsaných symbolů karty porovnáno podle AST s předchozí revizí: jejich těla jsou shodná, posunuly se pouze řádky. Nové podmínky zobrazení ISF byly ověřeny ve zdroji, nikoli vykreslením. Dřívějších 22 kontrol se nepočítá podruhé.

Současný zdroj používá obrysový OutlinedButton. Text, šipka a obrys používají onPrimaryContainer; obrys má šířku 1,2, písmo 13 a váhu 700. Smyslem změny je viditelnost na pozadí karty. Skutečný kontrast ani zobrazení na telefonu nebyly dokumentátorem změřeny; komentář kódu s konkrétním poměrem nepřebíráme jako vlastní výsledek. Callback a místní stav zůstávají stejné.

**Vlastník:** mobil / zobrazení dávky. **Stav:** významový výklad a izolované kontroly v uvedeném rozsahu. [Matice vydání](../zmeny/vydani.md) dokládá sestavení a majitelovo hlášení instalace mobilu 1.34.0+48 (20. října 2026); dnes je u majitele od 7. 12. 2026 APK 1.52.0+72, předtím od 3. 12. 2026 1.51.0+71, od 1. 12. 2026 1.50.0+70, od 26. 11. 2026 večer 1.49.1+69, od 26. 11. 2026 ráno 1.49.0+68, od 25. 11. 2026 1.48.2+67, od 20. 11. 2026 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. listopadu 2026 1.46.2+62. Samostatný dokumentační průchod této volby na telefonu neproběhl.

[Úplný datový kontrakt](kalkulacka-mobilni-kontrakt.md) doplňuje význam ISF, auditních událostí, řádku pera a textové rovnice samostatné korekce.

Dokončený [výklad celé karty](karta-navrhu.md) doplňuje všechny ostatní větve a helpery včetně rovnice, záložek, potvrzení a historie. Zdejších osm významových karet zůstává původní samostatnou referencí a nepočítá se znovu.

## Zobrazení malých kroků

Současná karta filtruje členy rovnice přes přesnou mez abs>0,049 U. Změna upravuje viditelnost, nikoli finalDose; nulový řádek aktivního inzulinu zůstává samostatný. Plocha má navíc 2px obrys v akcentu. [Výklad celé současné karty](karta-navrhu.md#male-kroky-rozpisu) uvádí nulové kroky, neshodu součtu a meze syntetických kontrol.
