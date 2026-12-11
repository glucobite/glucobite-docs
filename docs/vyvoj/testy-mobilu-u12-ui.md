# Mobilní testy U12: hledání, ruční dávka a drobné UI

[Vývoj](README.md) · [Reference 75 definic](../reference/testy/mobil-u12-ui.md) · [Testy mobilních služeb](testy-mobilu-u12-jadro.md)

Tři původní moduly mají 75 vlastních definic. Celé zdroje, fixture, callbacky i tvrzení byly přezkoumány. Původní Flutter sady nebyly při tvorbě dokumentace spuštěny a jejich widgety zde nejsou vydávány za pořízené screenshoty. Izolované ověření aplikačních helperů a postupy pro skutečné UI mají samostatné doklady.

## Hledání potravin

Modelový test požaduje true jen pro pravý JSON bool; testuje také chybějící pole a řetězec true. Tři widgetové scénáře rozlišují prázdný výpadek, běžný prázdný výsledek a seznam s položkou i informací o výpadku. GetIt obsahuje online náhradu sítě, prázdnou cache a fake API, které ignoruje dotaz a limit. Vybraná potravina s čárovým kódem obchází zápis do cache. Testy tedy nepokrývají skutečnou nedostupnost OFF, selhání cache write, offline hledání ani závod dvou odpovědí.

Průchod obrazovkou používá pevné pump kroky po vložení textu místo čekání na úplné ustálení blikajícího kurzoru. [Uživatelský návod](../uzivatel/hledani-potravin.md) a [technické pořadí hledání](../technika/hledani-potravin-mobil.md) popisují i chybové větve mimo tyto scénáře.

## Ruční dávka z karty

Čisté testy helperu pracují s návrhem 1,5U a odpovídajícím řádkem na pero 2U. Bez odpovídajícího řádku vracejí zobrazené číslo; méně než krok, nula a0,04 nenabízejí částku. Tato čísla jsou syntetickými vstupy výběru, nikoli doporučením dávkování.

Widgetový scénář používá in-memory Drift, mock SharedPreferences a mock serverové potvrzení. Otevře kartu testovým tlačítkem, stiskne Zapsat dávku ručně a ověří otevření existujícího formuláře s2U. Současně požaduje callback potvrzení s1,5U, čekající ID návrhu 4242 a žádnou nedávnou dávku v testové DB. **Test končí před stiskem Uložit.** Neověřuje skutečné uložení, zrušení, serverovou transakci nebo NFC. Jiný scénář kontroluje samostatně otevřený formulář s výchozí 1U.

[Výklad ručního zápisu](../technika/rucni-zapis-davky.md) rozlišuje přijetí návrhu, hodnotu na peru, předvyplnění a pozdější skutečný záznam. Tato různá čísla se nesmějí sloučit do tvrzení, že se dávka automaticky uložila.

## Texty, volby zařízení a velké písmo

Případy exportu a Přehledu kombinují přímé helpery a hledání řetězců ve zdroji. Kontrolují vybrané české plurály, diakritiku, jméno záložky a několik textů stáří v cs/en/sk; nedokládají kompletní lokalizaci každé obrazovky. Průvodce a předreportové rady mají příklady none, konkrétního zařízení, počtu per a záměru Garminu. Null stav zachovávající původní radu není důkaz skutečného připojení.

Test druhého tlačítka pera hledá podmínku v200znakovém okolí zdrojového klíče. Test safe area hledá podřetězec v celém MainScaffold. Oba jsou textovými pojistkami, nikoli zkouškou skutečného počtu tlačítek nebo zakrytí systémovým stavovým řádkem.

Dva widgetové testy nabídky akcí nastavují syntetický viewport 400×2000 logických px. Používají titulky T-ID a společný popisek, poté při 100%/200% porovnají souřadnice titulů hypo a tlaku. To ověřuje vybranou orientaci rozložení; nevypovídá samo o čitelnosti všech skutečných textů, ovládání pořadí, všech měřítkách a telefonech. [Návod nabídky](../uzivatel/nabidka-akci.md) zůstává použitelný bez snímků, skutečné převzetí velkého písma má svůj scénář.

## Navazující scénáře pro skutečné rozhraní

Plán médií už obsahuje hledání s výpadkem a částečným výsledkem, formulář po kartě včetně zrušení/Uložit a kombinace voleb zařízení s větším písmem. Ke každému budoucímu snímku je potřeba konkrétní testovací APK, OS, jazyk, téma a měřítko. Použijí se výhradně syntetické účty a údaje; současná nepřítomnost screenshotu není vydávána za dokončený uživatelský průchod.
