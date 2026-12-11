# Zdraví, hodinky a volba zdroje

[Rozcestník](../README.md) · [Health Connect](health-connect.md) · [Oura](oura.md) · [Připojení Garminu](garmin-parovani.md) · [Pravidla výběru](../technika/wearable-zdroje.md)

**Menu → Zdraví & wearables** sdružuje přehled pohybu, spánku a dalších údajů, správu připojení a prioritu zdrojů. Oura, Garmin a Health Connect jsou odlišné cesty přenosu; nemusíte mít všechny. „Další zařízení (brzy)“ je oznámení přípravy, nikoli aktivní připojovací postup.

Pro povolení systémových údajů otevřete spodní položku **Health Connect**. [Úplný postup nastavení](health-connect.md) rozlišuje chybějící oprávnění, neověřený stav a nedostupnou službu; popisuje také opětovné ověření po návratu ze systémového nastavení.

## Tři různá nastavení

| Volba | Co řídí |
|---|---|
| Připojení zařízení | Oprávnění získávat data. U Garminu zařízení dostává také přístup k údajům GlucoBite. |
| Moje zdroje dat: Používám / Dočasně nehlídat / Nepoužívám | Záměr, které zdroje se mají hlídat a ukazovat ve vybraných přehledech. |
| Zdroje dat – priorita | Který použitelný zdroj se upřednostní pro konkrétní druh denní hodnoty. |

Volba **Nepoužívám** zařízení neodpojuje a nemaže historii. Pokud je zdroj připojený nebo jeho připojení nelze zjistit, dialog tuto skutečnost vysvětlí a nabídne **Přestat hlídat** nebo **Zrušit**. U prokazatelně nepřipojeného zdroje se toto potvrzení nevyžaduje. **Dočasně nehlídat** rovněž není zákaz příjmu dat. Pokud z takového zdroje nová data přijdou, aplikace může nabídnout **Zapnout** hlídání. Chcete-li opravdu odpojit integraci, použijte její vlastní ovládání připojení.

Změna záměru se odesílá na server. Při chybě se ovladač vrátí k předchozí hodnotě a ukáže chybu. Chyba odpovědi však může vzniknout až po uložení na serveru. Pokud není výsledek jasný, znovu načtěte přehled a ověřte aktuální volbu.

## Stav zdroje

**Připojeno · data chodí** uvádí stáří posledního podkladu dané integrace. **Data nechodí od…** znamená překročení jejího limitu čerstvosti. **Čeká na první data** a **žádná data nedorazila** rozlišují nové připojení od dlouhodobého chybění. **Stav neumíme zjistit** není potvrzení odpojení ani zdravé funkce.

Tyto limity se liší podle zdroje. Denní záznam Oura se neposuzuje podle stejného času jako častější zprávy widgetu Garmin. Zelený stav zdroje není důkaz aktuální CGM hodnoty, funkčního alarmu ani dostupnosti všech jednotlivých metrik.

## Priorita

Otevřete **Zdroje dat – priorita**. Pro skupiny s více možnostmi lze ponechat **Automaticky** nebo preferovat zdroj. Preference přestaví pořadí; když zvolený zdroj nemá použitelnou hodnotu, může nastoupit další. Není to výhradní filtr „pouze tento přístroj“. Nastavení se ukládá v telefonu a synchronizuje do profilu.

Výchozí pořadí je:

| Denní veličina | Pořadí |
|---|---|
| Délka spánku | Oura → Garmin → Health Connect |
| Klidový tep | Oura → Garmin → Health Connect |
| Kroky a kalorie | Garmin → Health Connect |
| Průměrné SpO₂ | Oura → Garmin → Health Connect |
| HRV, skóre spánku, připravenost | Oura |
| Stres, Body Battery, patra, aktivní minuty, vzdálenost, dechová frekvence, minimum a počet měření SpO₂ | Garmin |

Společná volba skupiny neznamená, že každý zdroj poskytuje každou metriku této skupiny. Například preferovaný Health Connect pro pohyb nezajistí patra, která tento serverový registr bere jen z Garminu. Priorita nositelností nemění [prioritu CGM a alarmů](senzory.md).

## Přehled dat

Podrobný postup včetně jednotlivých řádků, panelu původu, grafů a chyb obnovy je v [denním přehledu zdraví](prehled-zdravi.md).

**Přehled dat (kroky, spánek, tep…)** zobrazuje denní souhrny s označením zdroje, dostupné živé údaje Garminu a historii. Obnovení tahem načítá nové podklady; část závisí na místním Health Connectu, část na serveru. Síťová chyba a chybějící měření se rozlišují. Dříve načtená karta se nemá číst jako právě obnovený výsledek.

Jednotky jsou kroky a patra jako počty, vzdálenost v metrech/kilometrech, energie v kcal, aktivní doba v minutách, spánek v hodinách a minutách, tep v bpm, HRV v ms, SpO₂ v procentech a dechová frekvence v deších za minutu. Skóre spánku a připravenosti jsou skóre zdroje 0–100. Body Battery představuje skóre přístroje, nikoli laboratorní měření tělesné energie.

Při čtení trendu sledujte také změny zdroje. „Klidový tep“ může znamenat noční minimum Oura, sedmidenní hodnotu Garminu nebo údaj z Health Connectu. Nejde o totožný výpočet provedený třemi zařízeními. Denní minimum, maximum a průměr rovněž nejsou okamžité hodnoty.

Barevná karta Garminu používá pro Body Battery zelenou od 75, žlutou od 50, oranžovou od 25 a červenou níže; pro stres zelenou do 25, žlutou do 50, oranžovou do 75 a červenou výše. Chybějící údaj je šedý. Jde o pravidla zobrazení této aplikace, bez doloženého klinického schválení těchto hranic pro GlucoBite.

Vlastník: integrace a denní přehledy. Ověřeno z `HealthHubPage`, `DataSourcePrioritySection`, `GarminDashboardPage`, `wearable_metric_catalog.dart` a serverového registru. Připojení konkrétních zařízení v rámci dokumentování nezkoušeno. [Platnost](../zmeny/vydani.md).

## Když přehled zdrojů nejde načíst

Chyba v kartě **Moje zdroje dat** neznamená, že musíte znovu připojit zařízení. Použijte **Zkusit znovu**. Přehled dat, priority a připojovací položky níže zůstávají samostatně dostupné. Pokud server vrátí prázdný seznam, karta ukáže obecné vysvětlení; to samo nepotvrzuje, že byla zařízení odpojena.

Během ukládání volby je ovladač daného zdroje dočasně nedostupný a ukazuje malé načítání. Vyčkejte na dokončení. Pokud se objeví chyba, předchozí volba se vrátí. Po nejistém výsledku znovu otevřete přehled a zkontrolujte stav před dalším opakováním.

Pomlčka místo volby znamená, že volba není známá; neznamená automaticky Používám. Pomlčka místo času znamená chybějící čas posledních dat. Aplikace jej nenahrazuje datem prvního připojení. **Co s tím?** je dostupné jen tam, kde server dodal radu nebo rozpoznaný klíč rady.

**Připojit** přímo v řádku je nabízeno jen u známého nepřipojení Garminu nebo Health Connectu. Oura se připojuje rozbalením její samostatné karty níže. Chybějící tlačítko samo není důkaz, že připojení funguje. Informace o příjmu dat při pauze či nepoužívání není alarm glykémie; **Zapnout** změní volbu hlídání stejnou cestou jako rozbalovací nabídka.

## Tichá zpráva při obnoveném příjmu dat

Pokud zdroj posílá data i při vaší volbě Nepoužívám nebo Dočasně nehlídat, může na něj aplikace upozornit také v kanálu **Zdroje dat**. Pro tuto konkrétní zprávu používá jednu informaci za trvající epizodu, další omezení opakování na 30 dní a odklad mezi 22:00 a 8:00. Odklad znamená další vhodné vyhodnocení při používání aplikace; zpráva nemusí přijít přesně v osm hodin. Pokud jste informaci už viděli v přehledu zdrojů, další notifikace pro tutéž epizodu se potlačí.

Zpráva sama nezapne hlídání, neodpojí zařízení a není varováním o glykémii. Chcete-li volbu změnit, otevřete rozcestník a použijte Zapnout nebo nabídku daného zdroje. Další zprávy o výpadcích mohou používat stejný kanál, ale mají vlastní pravidla. [Podrobnosti upozornění](upozorneni.md).

## Jak změnit a ověřit prioritu denních hodnot

1. V Menu otevřete Zdraví & wearables a Zdroje dat – priorita.
2. Najděte skupinu údajů. U rodiny s více zdroji klepněte na Automaticky nebo na řádek preferovaného zdroje. Značka výběru se změní hned; samostatné Uložit zde není.
3. U pohybu platí volba zároveň pro kroky a kalorie. Skupiny s jediným zdrojem obsahují vysvětlení místo volby.
4. V přehledu denních hodnot sledujte také štítek skutečně použitého zdroje. Při chybějící použitelné hodnotě preferovaného přístroje může být použit náhradní.
5. Pro návrat klepněte na Automaticky. Historie měření se tím nemaže.

Při výpadku sítě se místní volba pokusí odeslat při dalším načtení či synchronizaci. Aktuální obrazovka nemá samostatné potvrzení serverového uložení ani ukazatel čekající priority. Zvolená značka proto sama neprokazuje, že je stejné nastavení už na druhém telefonu. Pokud se stránka nedonačte, vraťte se a otevřete ji znovu; přetrvávající problém patří k diagnostice aplikace. Kontrola tohoto postupu vychází z celého zdroje a izolovaných metod, ne z nového průchodu skutečným telefonem. [Podrobná pravidla ukládání](../technika/priority-zdroju.md).

## Jak jsou čísla zaokrouhlená

Katalog denních metrik používá celé počty s nezlomitelnou mezerou mezi tisíci, SpO₂ a dechovou frekvenci s jednou desetinou a vzdálenost od 1 000 m v kilometrech s jednou desetinou. Délka spánku ukazuje hodiny a minuty; zbylé sekundy nevypisuje. Zaokrouhlení může způsobit, že 999,9 m uvidíte jako 1 000 m, zatímco přesně 1 000 m už jako 1,0 km. Nula, kterou vrátí datová vrstva jako platnou, se neskrývá pomlčkou. Názvy metrik a desetinná čárka tohoto katalogu jsou pevné, i když je zbytek aplikace přepnutý do jiného jazyka.

Stavový přehled zdrojů formátuje den posledních dat podle jazyka: česky/slovensky „6. 9.“, anglicky „6/9“ (den/měsíc). Chybějící datum zůstává pomlčka. Samostatný denní souhrn používá pro dnešek a včerejšek přeložené názvy; starší den uvádí ve tvaru „6. 9.“ i v angličtině. [Dostupnost podle vydání](../zmeny/vydani.md).

## Jak souvisí hlídání s uloženými daty

„Pozastaveno“ nebo „Nepoužívám“ vyjadřuje vaši volbu hlídání. Tato volba sama neodpojí zdroj a nevymaže dřívější měření. Zpráva za období je proto může obsahovat i tehdy, když jsou hodinky nyní pozastavené. Samostatné vynechání zdroje z konkrétní zprávy se ve zprávě výslovně uvede. Stav připojení také nepotvrzuje, že právě probíhá úspěšný přenos. [Podrobné souvislosti](../technika/registr-wearables.md).

## Čekání, stáří a data při pauze

Po novém připojení může zdroj čekat na první data. Server tuto toleranci používá po dobu kratší než sedm dní; při sedmi dnech a více nebo při neznámém datu připojení už může oznámit, že první data nedorazila. Pro běžné posouzení stáří má Oura hranici 48 hodin a Garmin90 minut. Nejde o frekvenci fyziologického měření, ale o pravidlo tohoto stavového přehledu.

U pozastaveného zdroje může aplikace upozornit, že se přesto objevila novější čerstvá data. Pauza zůstává platná, dokud ji sami nezměníte. Pokud při změně volby přijde chyba potvrzení, mohla být změna již uložena; znovu načtený přehled ukáže aktuální stav. [Přesná pravidla a význam časů](../technika/stavy-zdroju-api.md).

U denních údajů Garminu rozlišujte datum dne a čas poslední synchronizace. Starší uložený souhrn se novým otevřením obrazovky nestává novým měřením. [Technický výklad původu denních souhrnů](../technika/garmin-denni-souhrny.md) popisuje také rozdíly agregací a neúplné dny.

## Nepřipojený zdroj a vaše volba

Při nepřipojeném zdroji bez výslovné volby Používám se ukáže neutrální **Nepřipojeno**. Věta **Používáte, ale není připojeno** je určena pro záměr Používám. Text sám nepřipojí zařízení ani nepotvrdí doručení dat. [Podmínky a meze](../technika/pruvodce-a-stavove-texty.md#kdy-zdroj-říká-nepřipojeno).
