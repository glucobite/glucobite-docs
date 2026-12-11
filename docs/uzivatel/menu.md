# Menu: kde najdete profil, zařízení, data a nastavení

[Uživatelská příručka](README.md) · [Technický výklad](../technika/menu-rozcestnik.md) · [Úplná reference](../reference/mobile/menu-rozcestnik.md)

Menu je čtvrtá karta ve spodní liště přihlášené aplikace. Slouží jako rozcestník; jednotlivé řádky otevírají samostatné obrazovky.

## Otevření Menu

1. Ve spodní liště klepněte na **Menu**.
2. Pokud už jste na kořeni Menu a seznam je posunutý níže, další klepnutí na **Menu** jej vrátí nahoru.
3. Tlačítko Zpět na kořeni Menu vede na přehled.

Má-li větev Menu rozpracovanou podstránku, aplikace ji při návratu může zachovat nebo ponechat její vlastní kontrolu odchodu. Není zaručeno, že každé klepnutí zahodí formulář a otevře kořen Menu. Nepřihlášený účet nebo nedokončený úvodní průvodce může router přesměrovat na přihlášení či průvodce místo Menu.

<a id="horni-ikona-nastaveni"></a>
## Horní ikona Nastavení

Pro Nastavení můžete klepnout na **ozubené kolo v pravé části horní lišty Menu**. Ikona má popisek Nastavení a otevře tutéž stránku jako řádek **Nastavení** v části **Aplikace**. Dosavadní řádek zůstává; kvůli této zkratce se z Menu nic neodstraňuje. Horní lišta není součástí rolovaného seznamu.

Po otevření pokračujte podle [návodu Nastavení](nastaveni.md#otevreni-a-rolovani-nastaveni). Přechod pouze otevře stránku, sám nezmění žádnou volbu ani neodhlásí účet. [Podmínky rozložení a důkazní meze](../technika/menu-rozcestnik.md#ns1-horni-nastaveni-a-spodni-rezerva) nejsou novým ověřením na telefonu.

## Profilová hlavička

Horní karta otevírá [Účet a data](ucet-a-data.md), kde spravujete identitu a heslo. Není to totéž jako řádek **Pacientský profil**, který vede ke zdravotním a cílovým údajům.

Nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71; [doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) ukáže v hlavičce **Jméno a příjmení** vyplněné na stránce účtu. Když jméno vyplněné není nebo se profil nenačte (například bez připojení, kdy to může trvat několik sekund), použije stejně jako starší verze 1.41.0+55 část e-mailu před `@`, pokud jsou pro biometrické přihlášení bezpečně uložené údaje. Starší verze 1.41.0+55 jméno z účtu nepoužívá. Bez těchto údajů se zobrazí ikona osoby a text **Můj profil**. Změna jména na stránce účtu se do této odvozené hlavičky nemusí po pouhém návratu ihned promítnout. Pro kontrolu identity otevřete účet; samotné odvozené jméno není jeho serverovým ověřením.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

## Zdraví

| Řádek | Co otevře | Podrobný návod |
|---|---|---|
| **Pacientský profil** | Váha, výška, cíle a HbA1c | [Profil a měření](profil-a-mereni.md) |
| **Senzor** | Centrum senzorů Libre, Dexcom a Syai | [Senzory](senzory.md) |
| **Inzulínová pera** | Správa podporovaných per | [Správa inzulínových per](sprava-inzulinovych-per.md) |
| **Zásoby** | Inzulín, senzory a jejich stav | [Zásoby](zasoby.md) |
| **Čím léčím hypoglykémii** | Vlastní katalog rychlých sacharidů | [Katalog léčby hypoglykémie](katalog-lecby-hypo.md) |
| **Karta pacienta** | Krevní výsledky a dokumenty od lékaře | [Karta pacienta](karta-pacienta.md) |
| **Zdraví & wearables** | Zdroje jako Oura, Garmin a Health Connect | [Zdraví a zdroje](zdravi-a-zdroje.md) |

## Záznamy & data

| Řádek | Co otevře | Podrobný návod |
|---|---|---|
| **Katalog jídel** | Vlastní databáze jídel | [Katalog jídel](katalog-jidel.md) |
| **Upozornění** | Nastavení alarmů, trendů a predikcí | [Nastavení oznámení](nastaveni-oznameni.md) |
| **Historie upozornění** | Přehled toho, co aplikace poslala | [Historie oznámení](historie-oznameni.md) |
| **Export pro lékaře** | Příprava reportu TIR/AGP a sdílení | [Report a sdílení](report-a-sdileni.md) |
| **Darovat data pro výzkum** | Od vydaného APK 1.46.1+61, tedy i v 1.46.2+62 nainstalovaném 17. 11. 2026; ve starším APK 1.46.0+60 a dřívějších jen přes **Nastavení › Soukromí** (viz pod tabulkou). Stav darování a průvodce jeho zapnutím; dobrovolné, jen s vaším souhlasem | [Darování dat pro výzkum](darovani-dat.md) |

Řádek **Darovat data pro výzkum** přibyl v Menu úpravou aplikace z 13. 11. 2026, kterou obsahuje i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71). Starší sestavení, včetně APK 1.46.0+60, ho v Menu ještě nemají; tam darování otevřete přes **Nastavení › Soukromí**. Tento odkaz v Nastavení zůstává i v novější verzi.

## Aplikace

- **Nastavení** otevře jednotky, vzhled a soukromí. Více v [Nastavení](nastaveni.md).
- **Odhlásit se** nejprve zobrazí potvrzení. Přesný rozsah zastavení synchronizací, lokálního úklidu a zachovaných údajů popisuje [Účet a data](ucet-a-data.md). Potvrzení není důkaz, že server odpověděl; aplikace se snaží dokončit lokální odhlášení i při vybraném síťovém selhání.

Ve spodní části seznamu je text `GlucoBite · …` s verzí sestavení. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) končí seznam nad plovoucím tlačítkem **+**, takže pod ním žádný řádek neleží. Ve starší verzi 1.41.0+55 může v klidové poloze pod **+** ležet řádek (podle výšky telefonu třeba **Katalog jídel**) a klepnutí do tohoto místa otevře Rychlou akci; nejdřív seznam posuňte. Debug sestavení může mít příponu `-dev`; číslo v dokumentaci nemusí odpovídat právě instalované aplikaci.

## Když řádek neotevře očekávanou stránku

- Ověřte, že jste přihlášeni a dokončili úvodní průvodce.
- Počkejte na dokončení právě probíhající navigace a klepněte jen jednou; Menu nemá vlastní ochranu proti rychlému dvojkliku.
- U cílové funkce pokračujte podle jejího návodu výše. Samotná přítomnost řádku v Menu nepotvrzuje dostupnost zařízení, oprávnění, účtu třetí strany ani dat.

## Co bylo ověřeno

Názvy a směrování jsou ověřené proti zdrojovému kódu a české lokalizaci. Uživatelské kroky nebyly v tomto balíčku provedeny na zařízení (`NOT_EXECUTED`); nevznikly nové screenshoty.
