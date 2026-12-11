# Nastavení aplikace

[Uživatelská příručka](README.md) · [První spuštění](prvni-spusteni.md) · [Přehled](prehled.md) · [Účet a data](ucet-a-data.md)

Nastavení propojuje vzhled, zobrazení glykémie, pera, běh na pozadí a soukromí. Přepínače zpravidla působí hned; neexistuje jedno závěrečné tlačítko pro uložení celé stránky. Část preferencí se synchronizuje se serverem, ale systémová oprávnění Androidu a všechny místní volby se tím automaticky nepřenášejí na další telefon.

<a id="otevreni-a-rolovani-nastaveni"></a>
## Otevření a rolování Nastavení

Ve spodní liště otevřete **Menu**. Nastavení najdete buď přes ikonu ozubeného kola v pravé části horní lišty, nebo přes dosavadní řádek **Nastavení** v části **Aplikace**. Obě cesty vedou na stejnou stránku; horní ikona nenahrazuje žádnou položku seznamu.

V seznamu Nastavení pokračujte rolováním k požadované části. Pod posledními položkami je v současném zdroji přidaná rezerva nad plovoucím **+**; volný prostor není chybějící volba. Potlačení efektu roztažení platí pro tento seznam, nikoli automaticky pro všechny panely aplikace. Plus zůstává samostatným ovládáním rychlých akcí. [Přesný rozsah a ověření rozložení](../technika/nastaveni-obrazovka.md#ns1-seznam-a-spodni-odsazeni) odlišuje zdrojovou úpravu od průchodu na telefonu; dostupnost v sestavení shrnuje [evidence vydání](../zmeny/vydani.md).

## Obnova po instalaci nebo přepnutí účtu

Řádek obnovy rozlišuje neověřené nastavení, chybu stahování a položky, které se nepodařilo uložit do zabezpečeného úložiště. Tlačítko **Zkusit teď** provede další pokus. [Postup a význam stavů](obnova-nastaveni.md) vysvětluje také omezený rozsah obnovy; záloha na serveru není kopie všech voleb telefonu.

## Zobrazení

| Volba | Postup a účinek |
|---|---|
| Jazyk | Vyberte **Čeština**, **English** nebo **Slovenčina**. Výchozí místní jazyk bez uložené volby je čeština. Změna přestaví lokalizované části rozhraní; některé pomocné texty jsou stále přímo napsané v kódu. |
| Vzhled | Otevřete **Vzhled → Barva zvýraznění** a vyberte **Měděná (výchozí)**, **Levandulová**, **Modrá**, **Tyrkysová** nebo **Růžová**. Výběr se použije ihned. Akcent nemění význam zdravotních barev. |
| Tmavý / světlý režim | V části **Profil** otevřete tuto samostatnou volbu a vyberte **Tmavý (výchozí)**, **Světlý** nebo **Podle systému telefonu**. Zaškrtnutí ukazuje aktuální volbu v aplikaci, ne potvrzení trvalého zápisu. |
| Upravit přehled | Přesune nebo skryje karty a zvolí čtyři údaje Garminu. Podrobný [návod editoru](prehled.md). Toto rozložení se ukládá místně a čistí se při změně účtu. |
| Jednotky | Volba **mmol/L** nebo **mg/dL** ukládá preferenci zobrazení. Základní glykémie systému je v mmol/l. Některé plochy v současné implementaci nadále výslovně používají mmol/l, včetně hlavního grafu; řiďte se uvedenou jednotkou konkrétního pole. Změna preference není pokyn přepsat uložené měření na jiné číslo. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) je pod volbou věta **Platí jen pro zadání cílů a prahů. Glykémie se jinde zobrazuje v mmol/L (v průvodci ve zvolené jednotce — cíle i první hodnota ze senzoru).** Stejnou větu ukazuje volba jednotky v průvodci. |
| Vyhlazovat CGM křivku | Výchozí zapnuto. Mění kreslení grafu přehledu, nikoli uložené body nebo dávku. [Přesný filtr](../medicina/zobrazeni-prehledu.md). |
| Výchozí rozsah grafu | Vyberte **3 h, 12 h nebo 24 h**. Bez uložené preference jsou výchozí 3 h. Stejnou hodnotu aktualizuje změna období na přehledu. |

## Změna vzhledu krok za krokem

Předpoklad: aplikace je otevřená a máte přístup do **Menu → Nastavení**. Samotný akcent se mění místně bez kontaktu se serverem.

1. Klepněte na **Vzhled**; pod řádkem vidíte současnou barvu zvýraznění.
2. V panelu **Barva zvýraznění** zvolte požadovaný název. Panel se zavře a zvýraznění se změní.
3. Pro kontrolu znovu otevřete **Vzhled**: vybraná položka má zaškrtnutí. Změna v otevřené aplikaci ještě sama nepotvrzuje zachování po dalším spuštění.
4. Pro návrat vyberte **Měděná (výchozí)**. Zavření panelu bez výběru ponechá současnou volbu.

Akcent a viditelnost prostřiků se ukládají na telefonu. Přepnutí účtu je zachová; nový telefon bez místní volby použije měděnou a skryté prostřiky. Serverová obnova je nepřenese. Při selhání místního uložení se volba může po dalším spuštění vrátit a tato cesta nemusí zobrazit chybový dialog.

### Tmavý / světlý režim

1. V **Menu → Nastavení** najděte část **Profil** a otevřete **Tmavý / světlý režim**.
2. Vyberte jednu ze tří možností. Panel se zavře a aplikace zahájí změnu volby; zavření není potvrzení uložení.
3. Při novém otevření porovnejte zaškrtnutou položku. **Podle systému telefonu** označuje režim, nikoli právě světlý či tmavý výsledek zobrazení.
4. Pro návrat vyberte **Tmavý (výchozí)**. Zavření bez výběru vlastní volbu nemění. Pokud se volba po dalším spuštění vrátí, změna se nemusela uložit.

Postup odpovídá současnému zdroji; dostupnost v konkrétním APK porovnejte s [evidencí vydání](../zmeny/vydani.md). [Přesné chování výběru](../technika/volba-rezimu-vzhledu.md) odlišuje aktuální stav, zavření panelu a ukládání. Nový průchod na telefonu nebyl proveden.

Jazyk měníte samostatně přes **Nastavení → Jazyk**. Zvolte **Čeština**, **English** nebo **Slovenčina** a zkontrolujte texty rozhraní. Zpět se vrátíte výběrem původního jazyka. Jazyková volba nemění čísla uložených měření.

Číselné texty používají v češtině desetinnou čárku. Změna jazyka mění zobrazení, nikoli uložené měření nebo dávku; přesné chování a hranice vysvětluje [zobrazení čísel](../technika/zobrazeni-cisel.md).

## Inzulin, pera a pozadí

Přepínač zobrazení prostřiků v části **Inzulín a pera** mění jejich výpis. Výchozí je vypnutý; zapnutím ukážete prostřiky v Deníku a v posledních záznamech, vypnutím je znovu skryjete. Není to přepnutí klasifikace již uložené dávky mezi pacientskou dávkou a prostřikem. Opravu konkrétního záznamu proveďte v [deníku](denik.md).

Volba **Výpočet dávky: zobrazit rozpis automaticky** určuje počáteční stav nově otevřených karet dávky. Vypnutá volba nechává nově otevřený rozpis sbalený; na kartě jej otevřete přes **Zobrazit výpočet** a zavřete přes **Skrýt výpočet**. Zapnutí nastaví rozbalení pro nově otevřené karty. Hlavní dávka a aktivní upozornění se samotným sbalením neskrývají. Vidět zůstává také řádek použitého ISF, pokud jej karta obsahuje. Volba patří telefonu, při změně účtu zůstává. Pokud se po dalším načtení vrátí, nemusela se uložit. [Podrobnosti a platnost](../technika/rozpis-davky.md).

**Nastavení IOB** otevírá samostatnou stránku parametrů modelu aktivního inzulinu. Význam a meze parametrů, historie a varování na jejich dostupnost jsou v [návodu IOB](nastaveni-iob.md).

Část **Aplikace na pozadí** obsahuje stav monitorování, čas měření i jednotlivých cyklů, povolení přebití režimu Nerušit pro nízkou glykémii (pod ním i přepínač **Alarm nízké glykémie hraje dokola**, výchozí vypnutý; popisuje ho [návod upozornění](upozorneni.md#přepínač-nerušit-a-varování-o-kanálu)) a položku **Vyzkoušet upozornění**. Nastavení „běží“ nestačí: zkontrolujte také čerstvost CGM a oprávnění Androidu. Podrobný [návod upozornění](upozorneni.md) rozlišuje všechny tyto stavy a konkrétní dopad vypnutí. Změna vzhledu nebo rozsahu grafu je neovlivňuje.

## Soukromí a účet

**Biometrické přihlášení** zapíná možnost přihlásit se pomocí systémového ověření na podporovaném telefonu, pokud jsou dostupné potřebné uložené údaje. Samotný přepínač neprovede nové přihlášení ani nezaručí dostupnost biometrie. Nejde o nepřetržitý zámek každé obrazovky. Odhlášení a změna účtu mají vlastní úklid uložených údajů, viz [účet](ucet-a-data.md).

**Souhlasy a soukromí dat** otevírá evidenci účelů zpracování. **Moje data a účet** nabízí kopii dat, deaktivaci a odstranění. Deaktivace, odstranění a odvolání jednotlivého reportového odkazu jsou různé operace; návod pro odkazy je v [reportech](report-a-sdileni.md).

Dialog **Zásady ochrany osobních údajů** v aplikaci je textové shrnutí, nikoli technická kontrola aktuálního úložiště. V nynějším textu zůstává věta, že serverové šifrování v klidu se teprve připravuje, zatímco některé současné serverové cesty už ukládají šifrované soubory či pole, například dokumenty a cache reportu. Tento rozpor nelze použít ani jako tvrzení „vše je nešifrované“, ani „celá databáze je šifrovaná“. Pro konkrétní typ dat je rozhodující popsaná implementace.

## ChatGPT

Mezi soukromím a informacemi o aplikaci je samostatná část **ChatGPT** pro přihlášení a odhlášení asistenta katalogu. Tlačítko **Continue with ChatGPT** zahajuje jeho přihlášení. Jde o samostatné připojení vedle účtu GlucoBite; nevytváří se tím dávka ani se nemění alarmy. Dostupnost v sestavení a stav provedených kontrol shrnuje [evidence vydání](../zmeny/vydani.md).

Přihlášený stav ještě neznamená ověřené spojení: aplikace může přístup obnovovat teprve při dalším dotazu. Běžné odhlášení ChatGPT ponechává část identity pro příští přihlášení; není to odstranění účtu u poskytovatele.

Po odhlášení zkontrolujte skutečný stav části ChatGPT. Hláška o nepotvrzeném odvolání může doprovázet také chybu místního úložiště, nikoli jen výpadek sítě. Pokud zůstává přihlášení nebo se po dokončení čekajícího pokusu znovu objeví, odhlášení se nedá považovat za dokončené. Příslušné omezení a rozdíl mezi odhlášením a zapomenutím vysvětluje [technická kapitola](../technika/chatgpt-prihlaseni.md). Tento průchod zatím nemá nové ověření na telefonu.

## O aplikaci a podpora

**Verze** uvádí sestavení telefonu. Pokud server oznámí novější verzi, objeví se další položka. Tlačítko stažení je dostupné jen při dodané nabídce s URL; otevře odkaz. Zobrazení nabídky samo aplikaci neaktualizuje. Podpis a kompatibilitu instalace je nutné posoudit před instalací dalšího APK.

**Kontakt** načte adresu provozovatele z vašeho serveru. Jen použitelná adresa dovolí otevřít poštovní aplikaci; nenastavený a nedostupný kontakt mají vlastní podtituly. Zprávu je třeba sestavit a případně odeslat až v poště. [Postup a chybové stavy](kontakt.md). **Nutriční data** uvádějí původ databází a licenční přiznání. **Metoda výpočtu bolusu** otevírá informační dialog, nejde o přepínač konkrétního dávkovacího algoritmu. Při rozporu zkráceného textu se řiďte podrobným [výkladem skutečné kalkulačky](../medicina/davka.md), zejména dostupností vstupů a pořadím omezení.

**Diagnostika / Export logů** je popsána v [samostatném návodu](diagnostika.md). **Nahlásit problém** připraví technický balíček s náhledem, který odešlete sami; [postup](diagnostika.md#nahlasit-problem). **Spustit průvodce nastavením** obnoví stav průvodce a otevře jej znovu; není to výmaz zdravotních dat. **Odhlásit se** má konkrétní následky pro lokální účet a frontu, uvedené v [práci s účtem](ucet-a-data.md).

Spodní číslo verze má skrytou vývojovou akci pouze v debug sestavení: sedm klepnutí otevře debug stránku. V běžném release sestavení tato akce není aktivní. Název obrazovky v kódu proto sám neznamená dostupnost v uživatelském APK.

**ID:** U-SETTINGS-01. **Vlastník:** mobil. **Stav:** dosažitelné položky a účinky ověřeny v implementaci; systémové dialogy a migrace preferencí na novém zařízení dosud nevyzkoušeny. **Vydání:** [evidence](../zmeny/vydani.md). **Podklady:** `SettingsPage`, `SettingsCubit`, `UserSettingsService`, `AccentColorTile`, `NewerVersionTile`, `AccountSwitchCleanup`.

Nabídku novější verze, Stáhnout a odlišnou povinnou výzvu vysvětluje [aktualizace aplikace](aktualizace.md).

Podrobné mapování úložišť, defaultů a chybových stavů: [místní nastavení](../technika/mistni-nastaveni.md) a [živý vzhled](../technika/vzhled-aplikace.md). Ovladače byly ověřeny proti celému zdroji a české lokalizaci; průchod na telefonu čeká.

## Výběr jednotek a délky grafu krok za krokem

1. Otevřete **Nastavení → Jednotky** a vyberte **mmol/L** nebo **mg/dL**. Zkontrolujte název jednotky přímo u konkrétního zobrazeného čísla.
2. V položce **Výchozí rozsah grafu** vyberte **3 h**, **12 h** nebo **24 h**. Pod řádkem Nastavení se ukáže aktuální hodnota.
3. Panel se po výběru zavírá ihned. Pokud se volba po opětovném otevření nebo dalším spuštění vrátí, nemuselo se dokončit její uložení. Zavření panelu samo není potvrzovací zpráva úložiště.

**Spustit průvodce nastavením** nejprve obnoví značky průvodce a potom jej otevře. Nevyžaduje další potvrzení a neslouží k vymazání historie. Pokud se průvodce neotevře, nepředpokládejte, že se resetování dokončilo.

Úplné vysvětlení všech stavů, dialogů a řídicích návazností je v [technice obrazovky Nastavení](../technika/nastaveni-obrazovka.md). Část českých textů je pevně napsaná v kódu, takže změna jazyka nepřeloží všechny pomocné hlášky.

Podrobný [postup připojení ChatGPT](pripojeni-chatgpt.md) vysvětluje čekání na prohlížeč, chybějící oprávnění, uvítání a odpojení.

[Pořadí a skrývání akcí pod plus](nabidka-akci.md) se mění přímo přes **+ → Upravit**. Jde o jiné rozvržení než karty Přehledu.
