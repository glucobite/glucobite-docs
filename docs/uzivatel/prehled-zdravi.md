# Jak přečíst a obnovit přehled zdraví

[Uživatelská příručka](README.md) · [Zdroje a priority](zdravi-a-zdroje.md) · [Připojení Garminu](garmin-parovani.md) · [Health Connect](health-connect.md)

V **Přehledu dat** zjistíte, co dodaly hodinky, prsten a telefon, z jakého dne údaje jsou a který zdroj dodal konkrétní číslo. Denní hodnoty, poslední zpráva Garminu a grafy mají různé časy a mohou se obnovit nezávisle.

Postup je zkontrolovaný podle současného kódu Android aplikace. Průchod na telefonu, skutečné snímky a přístupnost ještě nejsou ověřené; [platnost vydání](../zmeny/vydani.md) se eviduje samostatně.

## Než začnete

Přihlaste se do svého účtu. Pro nová serverová data potřebujete připojení k internetu a alespoň jeden nastavený zdroj. Zdroj můžete připojit podle návodu pro [Garmin](garmin-parovani.md), [Ouru](oura.md) nebo [Health Connect](health-connect.md). Přehled otevřete i bez naplněných údajů; chybějící Health Connect sám nezamyká serverové hodnoty Garminu nebo Oury.

U Health Connectu záleží také na dostupnosti služby a povolených skupinách dat. Povolení všech skupin samo nezaručuje, že zdroj už nějaké měření dodal.

## Otevření a první orientace

1. Otevřete **Menu**.
2. Zvolte **Zdraví & wearables**.
3. V části přehledu klepněte na **Přehled dat (kroky, spánek, tep…)**. Otevře se stránka **Zdraví & Aktivita**; při úvodním načítání uvidíte kolečko.
4. Nejprve si přečtěte datum u **Hodnoty za…**. Potom prohlížejte jednotlivá čísla a jejich zdroj.
5. Níže rozlišujte kartu **Garmin hodinky**, případný místní graf **Tepová frekvence — 24h** a samostatné grafy **Body Battery** a **Stres**.

Konec úvodního kolečka neprokazuje, že všechny části uspěly. Některá část může být prázdná nebo obsahovat dříve načtené hodnoty.

## Denní hodnoty: den, zdroj a detail

Denní část zobrazuje nejnovější den v načteném čtrnáctidenním okně. Může to být **dnes**, **včera** nebo starší datum. Tato část nemá vlastní výběr dne; přepínač **24h / 7 dní** níže její datum nemění.

| Skupina | Co v ní může být |
|---|---|
| **Pohyb** | Kroky, Kalorie v kcal, Vzdálenost v m nebo km, Vyšlapaná patra, Aktivní minuty |
| **Srdce a energie** | Klidový tep v bpm, HRV v ms, Stres, nejvyšší a nejnižší denní Body Battery |
| **Spánek** | Délka spánku v hodinách/minutách, Skóre spánku a Připravenost ve formátu číslo / 100 |
| **Dýchání a okysličení** | Průměr a minimum SpO₂ v %, počet měření SpO₂, průměr a minimum dechové frekvence v dechů/min |

Skupina bez řádků se nemusí zobrazit. Neznámá metrika z novějšího serveru může mít technický název.

1. U hodnoty přečtěte značku **Garmin**, **Oura** nebo **Health Connect**. Různé metriky stejného dne mohou mít různé zdroje.
2. Klepněte na řádek s číslem. Otevře se spodní panel s názvem, hodnotou a zdrojem.
3. Pokud jsou příslušné podklady dostupné, najdete v panelu **Jak hodnota vzniká** a **Kdo ji dodal**. Počet dní u zdroje se vztahuje k celému načtenému oknu; není to počet vzorků, ze kterých vzniklo jediné zobrazené číslo.
4. Panel zavřete tlačítkem **Zpět**. Na řádku **neměřeno** se detail neotevírá.
5. Chcete-li změnit přednost zdroje, použijte **Změnit, kdo u které hodnoty vyhrává**. Otevře se samostatné nastavení [priority zdrojů](zdravi-a-zdroje.md). Po návratu přehled obnovte a zkontrolujte datum i odznak zdroje.

**0** je dodané číslo, které se zobrazuje jako nula; není to náhrada chybějící hodnoty ani samostatné potvrzení fyzické nehybnosti. **neměřeno** znamená chybějící použitelný údaj pro zobrazený den. Patička **Neměřeno** uvádí metriky chybějící v načteném okně. Sama neprokazuje, že je zařízení vůbec neumí.

Pokud nejnovější den nemá žádné použitelné číslo, může se ukázat **Zatím žádná data z náramků**, i když starší den data měl. Přehled automaticky nevybere starší neprázdný den. Připojovací pozvánka se může skrýt podle záměrů zdrojů; samotný prázdný stav tím nezmizí.

Celé hodnoty se zaokrouhlují, desetinné metriky mají zpravidla jedno místo. Vzdálenost od 1 000 m se píše v kilometrech. Délka spánku se převádí na hodiny a celé minuty. Denní Body Battery má v této tabulce symbol %, zatímco samostatná karta ukazuje index bez %. Jde o skóre zdroje, nikoli o procento laboratorně měřené energie nebo baterii hodinek.

### Jak číst počet měření SpO₂

U průměru SpO₂ může být poznámka **Počet měření: …**. Aplikace ji připojí k průměru pouze při shodném zdroji obou údajů. Počet z jiného zdroje zůstává samostatným řádkem. Když počet chybí, text přizná, že není známý; u Oury má aplikace vlastní vysvětlení nočního měření. Chybějící počet se nenahrazuje nulou. Společný název metriky sám nezaručuje stejnou metodu jejího získání u různých zařízení.

## Poslední zpráva Garminu

Karta **Garmin hodinky** je oddělená od denního souhrnu. Zobrazuje poslední dostupné **Body Battery (energie těla)** a **Stres**. Podle dostupnosti může jedno číslo chybět a ukázat **—**.

Nejprve přečtěte stáří v hlavičce karty. Body Battery nebo stres mohou být starší než tato hlavička; pokud je rozdíl alespoň pět celých minut a vlastní čas je známý, zobrazí se pod metrikou další stáří. Nepřítomnost dalšího času nezaručuje, že obě hodnoty vznikly současně.

| Co vidíte | Význam a další krok |
|---|---|
| Číslo a údaj **před…** | Hodnota je dostupná. Posuďte její stáří před použitím jako současné informace. |
| **⚠ hodinky neposlaly data… (nejsou na ruce?)** | Aplikace překročila vlastní mez stáří: více než 15 celých minut. Prověřte widget a přenos podle [připojení Garminu](garmin-parovani.md). |
| **Nedostupné** a **(data se nepodařilo načíst)** | Načtení selhalo; neplyne z toho, že hodinky nic neměří. Zkontrolujte připojení a platnost přihlášení. |
| **Nedostupné** a **(spusťte Garmin widget)** | Tento text může znamenat dosud nedodaná data i neurčenou příčinu. Není to jistá diagnóza vypnutého widgetu. |
| **Hlídání pozastaveno** | Zobrazení stáří a související výzvy jsou ztišené. Staré hodnoty i barevné rozlišení skóre mohou zůstat viditelné. |

Body Battery je zelené od 75, žluté od 50, oranžové od 25 a červené pod 25. Stres je zelený do 25 včetně, žlutý do 50, oranžový do 75 a červený výše; popisky jsou **Klidný**, **Nízký**, **Střední**, **Vysoký**. Jsou to zobrazovací pravidla této aplikace. Barva není klinické posouzení ani potvrzení, že telefon doručuje alarmy.

Při volbě **Nepoužívám** u Garminu se jeho poslední karta a oba historické grafy skryjí. Dřívější historie se tím nemaže. Volbu zdroje a odpojení vysvětluje [návod zdrojů](zdravi-a-zdroje.md).

## Grafy a přepínač období

| Graf | Odkud bere data | Co mění **24h / 7 dní** |
|---|---|---|
| **Tepová frekvence — 24h** | Místní časová řada Health Connectu | Tento graf nemění. Okno je posledních 24 hodin, dostupná řada však nemusí celé okno pokrývat. |
| **Body Battery — 24h / 168h** | Historie Garminu ze serveru | Přepíná posledních 24 nebo 168 hodin. V nadpisu sedmidenního grafu se píše **168h**. |
| **Stres — 24h / 168h** | Historie Garminu ze serveru | Stejný výběr jako u Body Battery. Denní tabulka se tím nemění. |

1. Posuňte se ke grafům Garminu a klepněte na **24h** nebo **7 dní**. Přepínač se ukáže, pokud byla načtena neprázdná historie a Garmin není skrytý.
2. Vyčkejte na načtení požadovaného období. Při změně mohou zatím zůstat body předchozí odpovědi; neměňte období opakovaně rychle za sebou.
3. Zkontrolujte nadpis grafu a časové popisky. Pokud po rychlém přepnutí nesouhlasí s očekávaným průběhem, zvolte požadované období znovu a vyčkejte.

Každý Garmin graf potřebuje alespoň dva použitelné body. Graf tepu se přidává při více než dvou načtených bodech a uvnitř jeho okna musí alespoň jeden zůstat. Chybějící graf tedy nemusí znamenat chybu celého připojení. Načtení denních souhrnů ani samotné párování Garminu nenahradí místní řadu tepu. Denní cache Health Connectu tuto řadu při opětovném načtení neobnoví.

U tepu je vedle názvu minimum a maximum použitých bodů v bpm. U Body Battery je číslo posledního bodu dodaného seznamu; stránka seznam sama časově neřadí. U stresu je prostý průměr bodů s odříznutou desetinnou částí, například 25,5 se ukáže jako 25. Není to časově vážený denní průměr.

Čáry spojují a vyhlazují dodané body. Souvislá čára sama nedokládá měření v každé minutě ani nepřerušený přenos. Skóre mají osu 0–100; osa neověřuje správnost vstupního čísla. Popisky času jsou orientační a zjednodušený popisek celé hodiny neznamená, že každé měření vzniklo právě v tuto hodinu. Při podezřelém datu nebo budoucím bodu zkontrolujte také čas zařízení; filtr budoucí čas sám nevylučuje.

## Obnovení údajů

1. Zkontrolujte připojení telefonu.
2. Potáhněte obsah stránky dolů nebo dole klepněte na ikonu s popiskem **Aktualizovat**. Při obnově ikonu nahradí kolečko.
3. Počkejte na dokončení a znovu přečtěte **Hodnoty za…**, zdroj u důležitých čísel a stáří Garmin karty.

Obnova se pokusí přečíst místní Health Connect podle již zjištěného stavu oprávnění, předat denní souhrn serveru, načíst historii a obnovit denní tabulku. Při nedostupném novém čtení může Health Connect vrátit dočasnou denní cache; ta může krátce po půlnoci ještě popisovat předchozí den. Denní část serveru má při běžném otevření vlastní krátkou cache, kterou ruční obnova obchází.

Konec kolečka není potvrzení nového měření ani společná doručenka všech přenosů. Přenos tepu a načítání historie mohou ještě běžet. Běžné neúspěšné odeslání souhrnu nemusí obnovu dalších částí zastavit ani vyvolat samostatnou hlášku. Jiná časná chyba může naopak zbývající kroky přeskočit. Poslední Garmin karta se touto akcí přímo znovu nestahuje; může se změnit díky hlavnímu Přehledu nebo při opětovném otevření této stránky.

Po změně oprávnění Health Connectu použijte **Zpět** do rozcestníku a stránku otevřete znovu. Samotné další tažení kontrolu oprávnění neopakuje.

## Když se část přehledu nenačte

| Problém | Co ověřit a kam pokračovat |
|---|---|
| **Denní přehled se nepodařilo načíst…** | Zkontrolujte internet a zkuste jedno obnovení. Jde o chybu načtení, nikoli důkaz nulových nebo neměřených hodnot. |
| Po obnově zůstala stejná čísla | Přečtěte datum a zdroj. Předchozí odpověď může při další chybě zůstat bez nového chybového pruhu. |
| Chybí Body Battery nebo stresový graf | Zkuste požadované období; graf potřebuje alespoň dva použitelné body. U prázdné historie může být věta **Grafy Body Battery a stresu se nepodařilo načíst…**. Při staré neprázdné historii nebo pozastavení se tato věta nemusí ukázat. |
| **Health Connect: stav připojení se nepodařilo ověřit…** | Stav není známý; aplikace jej nemá za prokázané odebrání oprávnění. Pokračujte [nastavením Health Connectu](health-connect.md), pokud potíže trvají. |
| **Health Connect: chybí…** a **Doplnit** | Klepněte na **Doplnit**. Otevře se nastavení Health Connectu; po změně se vraťte a přehled otevřete znovu. |
| **Health Connect nemá oprávnění** nebo **Health Connect není nainstalován** a **Nastavit** | Klepněte na **Nastavit** a zkontrolujte skutečný stav podle návodu Health Connectu. Text o instalaci vychází z výsledku dostupnosti, který může být záporný i při technickém selhání. |
| **Health Connect: Hlídání pozastaveno.** | Informace je ztišená podle vašeho záměru. Přehodnocení volby je v [Zdraví & wearables](zdravi-a-zdroje.md). |
| Upozornění, že Health Connect sbírá z více aplikací | Aplikace zjistila více názvů zdrojů; samo to nedokazuje dvojí započtení konkrétní aktivity. Prověřte zdroje v Health Connectu podle jeho návodu. |

Volba **Nepoužívám** u Health Connectu skrývá jeho informační kartu. Na této stránce sama neschová již načtený graf tepu ani upozornění na více zdrojů. Není to smazání dat nebo odpojení všech přenosů.

Při potížích neopakujte mnoho obnov současně: odpovědi nemají společnou ochranu pořadí a později doručená starší odpověď může nahradit novější. Vyčkejte, obnovte jednou a posuďte výsledek. Pokud problém trvá, pokračujte návodem konkrétního připojení a [diagnostikou](diagnostika.md).

## Návrat a další vysvětlení

Tlačítkem **Zpět** se vrátíte do **Zdraví & wearables**. Prohlížení hodnot a zavření detailu nic neupravuje. Obnovení však může odesílat místní Health Connect data; zavření stránky není příkaz ke zrušení již zahájeného přenosu.

Tato stránka neovládá [alarmy glykémie](upozorneni.md). Podrobnosti popisují [načítání a grafy](../technika/garmin-prehled.md), [denní zobrazení](../technika/mobilni-denni-prehled.md), [čas Garmin hodnot](../technika/garmin-hc-modely.md) a [pravidla zdrojů](../technika/wearable-zdroje.md). Průchod na skutečném odděleném telefonu se syntetickými údaji a doplnění snímků zůstávají samostatným ověřením.

[Připravené obrazové scénáře](../media/prehled-zdravi.md) rozlišují dvanáct variant; skutečné snímky dosud nebyly pořízeny.
