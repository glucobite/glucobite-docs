# Zaznamenat životnost a výměnu senzoru

[Senzory a připojení](senzory.md) · [První nastavení](prvni-spusteni.md) · [Zásoby](zasoby.md) · [Upozornění](upozorneni.md)

Životnost je evidence v GlucoBite: z času nasazení a zadaného počtu dní vznikne odpočet, očekávaný konec a podklad pro připomínku. Zápis senzor fyzicky neaktivuje, neprodlužuje jeho funkci a nepotvrzuje příchod nové glykémie. Připojení LibreLinkUp nebo Dexcom Share se nastavuje samostatně podle [návodu k senzorům](senzory.md).

## Otevřít správu životnosti

V **Menu → Senzor** otevřete **Senzory (CGM)**. Pod sekcemi **CGM senzory** a **Priorita zdroje** najdete **Životnost senzoru**. Sem se dostanete také klepnutím na viditelnou senzorovou kartu na **Přehledu**. Klepnutí otevírá celý rozcestník, nikoli přímý detail jednoho senzoru.

Pokud evidenci zatím nemáte, karta ukáže **Sledování životnosti senzoru**, krátké vysvětlení a **Vyměněn teď**. Existující neukončené záznamy mají každý vlastní model, stav, čas nasazení, počet dní, očekávaný konec a ubývající proužek. U každého jsou **Vyměněn teď** a **Upravit**; pod seznamem je **Přidat další senzor**.

Po otevření se může nejprve zobrazit načítání. Prázdná karta nebo starý údaj po chybě nejsou potvrzením, že na serveru žádný záznam není. Pokud výsledek neodpovídá očekávání, opusťte rozcestník a znovu jej otevřete. Nezakládejte hned stejný senzor podruhé jen proto, že se zobrazení neobnovilo.

## První záznam nebo výměna konkrétního senzoru

1. U první evidence klepněte na **Vyměněn teď**. Pokud už běží více záznamů, klepněte na toto tlačítko u právě měněného senzoru. Otevře se **Výměna senzoru**.
2. Zkontrolujte vybraný model. Nabídka obsahuje **FreeStyle Libre 2 Plus**, **FreeStyle Libre 3**, **FreeStyle Libre 3 Plus** (předvyplní 15 dní), **Dexcom ONE+**, **Dexcom G7** a **Syai Tag**. Model a dny jsou předvyplnění, která je potřeba potvrdit podle skutečného senzoru.
3. Klepněte na **Nasazen: …**. Nejdříve vyberte datum a potom čas skutečného nasazení. Slovo „teď“ v původním tlačítku neznamená, že musíte použít současný čas.
4. Zkontrolujte pole **Životnost (dní)** a větu **Skončí …** pod ním. Po volbě modelu případně přepište počet dní.
5. Klepněte jednou na **Zaznamenat výměnu** a počkejte, až se formulář zavře. Případný následující dotaz na sklad je samostatné rozhodnutí, popsané níže.

Při výměně konkrétního senzoru se ukončí jeho předchozí evidovaný záznam a založí nový. Jiný souběžně evidovaný senzor se touto cestou neukončuje. Zpětné zadání výměny může změnit evidovaný konec předchozího záznamu; pokud by nové nasazení předcházelo jeho původnímu začátku, starý záznam se neukončí před vlastním začátkem.

### Co přesně dělají model a počet dní

| Volba ve formuláři | Předvyplněná životnost |
|---|---|
| FreeStyle Libre 2 Plus | 15 dní |
| FreeStyle Libre 3 | 14 dní |
| FreeStyle Libre 3 Plus | 15 dní |
| Dexcom ONE+ | 10 dní |
| Dexcom G7 | 10 dní |
| Syai Tag | 14 dní |

Tabulka popisuje výchozí hodnoty aplikace, nikoli ověření životnosti konkrétního výrobku. Tlačítko modelu přepíše pole na svůj výchozí počet dní, i když jste do něj předtím napsali vlastní číslo. Nejdříve proto zvolte model a potom upravte dny.

Nová výměna se pokusí převzít model měněného senzoru, případně rozpoznaný model z evidence nebo volbu z prvního nastavení. Při přidávání souběžného senzoru může nabídnout rodinu, která dosud neběží. Není to automatické rozpoznání právě nasazeného modelu. Bez použitelného předvyplnění zůstane 14 dní; tento obecný základ není potvrzením, že máte Libre. U nové výměny známého modelu se nabízí jeho výchozí délka, ne nutně vaše dřívější vlastní úprava.

Pole přijímá číslice. Účinný rozsah je 1–30 dní: 0 se pro výpočet převede na 1, vyšší hodnota na 30, prázdný nebo nečitelný vstup na 14. Původní text v poli se přitom nemusí přepsat. Formulář zde nenabízí samostatnou chybovou hlášku pro takový vstup; před uložením porovnejte číslo s větou **Skončí …** a zadejte běžné celé číslo v rozsahu.

### Datum, čas a zrušení

Nový záznam začíná předvyplněným současným časem. Kalendář dovoluje zpětné zadání přibližně 60 dní; při opravě staršího záznamu se rozsah rozšíří i k jeho původnímu datu. Budoucí datum se nenabízí a budoucí kombinace dne a hodiny se stáhne na současnost.

Zrušení kalendáře datum nezmění. Pokud už vyberete nový den a potom zrušíte výběr hodiny, zůstane nový den s dříve nastavenou hodinou. Po návratu proto vždy znovu přečtěte **Nasazen: …**. **Zrušit** v hlavním formuláři jej zavře bez odeslání nové změny, pokud jste ještě nespustili ukládání.

Během ukládání jsou tlačítka potvrzení, **Zrušit** a výběr času vypnuté a u potvrzení běží ukazatel. Modelové volby a pole dní mohou zůstat ovladatelné; po zahájení uložení už vstup neměňte. Formulář lze také zavřít systémovou cestou nebo gestem. Takové zavření během probíhajícího zápisu není jeho zrušením: záznam už mohl vzniknout a navazující skladový dotaz se pak nemusí zobrazit. Nejdříve ověřte kartu v rozcestníku.

## Opravit údaje, nebo přidat druhý senzor

**Upravit** u konkrétního řádku otevře **Upravit senzor** se současným začátkem, modelem a počtem dní. Opravte potřebné údaje a zvolte **Uložit**. Jde o tentýž evidovaný záznam; úprava nezakládá další spotřebu a nevyvolává dotaz na odečet senzoru ze zásob. Není určena k záznamu fyzické výměny za nový kus.

**Přidat další senzor** otevře **Další senzor**. Vysvětlení říká, že stávající záznam zůstane běžet. Ověřte model, čas i dny stejným způsobem a potvrďte **Přidat senzor**. Tato cesta přidává souběžnou evidenci a nic neukončuje; po vzniku nového záznamu může následovat skladový dotaz.

Pro výměnu jednoho ze dvou senzorů se vraťte k **Vyměněn teď** přímo u jeho řádku. Použití **Přidat další senzor** při běžné výměně by ponechalo starý záznam otevřený. V této obrazovce není samostatné tlačítko **Smazat**, **Ukončit** ani nabídka ukončené **Historie**.

## Převzít nabídnutou aktivaci z LibreLinkUp

Pokud aplikace získá návrh nové aktivace Libre, pod evidencí se může objevit věta **LibreLinkUp hlásí senzor nasazený …**, případně i číslo senzoru. Návrh čerpá přednostně ze serveru a při jeho nedostupnosti pro tento návrh může použít údaje telefonního LibreLinkUp. Zjištěný čas může pocházet ze starších uložených metadat; sám nepotvrzuje aktuální měření ani skutečný okamžik vaší poslední výměny.

- **Teď ne** skryje nabídku v právě otevřené kartě. Není to trvalé odmítnutí a po novém načtení se může vrátit.
- **Použít** rovnou zaznamená nabídnutý začátek s typem FreeStyle Libre 2 Plus a navrženou délkou; neotevírá nejprve editační formulář. Pokud aplikace najde běžící Libre záznam, vymění jej; jinou známou rodinu, například Dexcom, touto volbou nemění. U starší evidence bez určeného typu může být tento záznam považován za nahrazovaný.

Před **Použít** ověřte senzor a nasazení. Potřebujete-li jiný model nebo datum, zaznamenejte jej ručně přes příslušné **Vyměněn teď** či **Přidat další senzor**, nebo následně opravte skutečně vytvořený řádek přes **Upravit**. Stiskněte **Použít** jednou a vyčkejte; tato nabídka nemá vlastní viditelnou ochranu opakovaného stisku během práce.

Po převzetí může opět následovat dotaz na sklad. Už evidovaná aktivace se obvykle nenabízí; nepřítomnost nabídky ale není potvrzením připojení, správného modelu ani čerstvých dat. Dexcom Share zde obdobný návrh aktivace neposkytuje, jeho životnost zadávejte samostatně.

## Rozhodnout o odečtu ze zásob

Nový ruční záznam, výměna, přidání dalšího senzoru nebo potvrzená aktivace Libre mohou otevřít **Odečíst 1 senzor ze zásob?**. Nejde o podmínku vytvoření životnosti: nový záznam už předchází tomuto dotazu.

1. Přečtěte vysvětlení. Jestli jste kus odečetli ručně, zvolte **Ne, díky**.
2. Zkontrolujte správnou skladovou položku a její uvedené množství. Je-li nabízená jen jedna, je předvybraná, ale stále čeká na vaše potvrzení. Je-li položek více, klepněte na správný řádek; do výběru je **Odečíst 1** vypnuté.
3. Chcete-li kus skutečně odečíst, zvolte **Odečíst 1**. **Ne, díky**, systémový návrat nebo zavření dialogu odečet nevyžádají a záznam životnosti ponechají.
4. Po potvrzení zkontrolujte výsledek. **Odečteno 1 ks ze zásob** je hláška dokončené klientské cesty odečtu a navazujícího označení záznamu. Při **Odečet ze zásob se nepovedl** ověřte skutečný stav v **Menu → Zásoby**, než kus odečtete ručně nebo pokus zopakujete.

Dotaz používá dostupný serverový seznam položek druhu senzor s kladným množstvím. Při chybě načtení, bez takové zásoby nebo po opuštění obrazovky se může přeskočit beze zprávy. Chybějící dotaz neznamená provedený odečet. Oprava přes **Upravit** jej nenabízí; nevytvářejte kvůli dotazu další výměnu. Potřebnou ruční evidenci řešte podle [návodu k zásobám](zasoby.md) a podle skutečného zůstatku.

U množství v tomto dialogu se zobrazuje zaokrouhlený počet kusů. Malý kladný zůstatek proto může být nabídnut s textem „skladem 0 ks“. Výběr skladové položky se automaticky nepáruje s modelem zadaným do životnosti; zkontrolujte ji sami.

Při přerušení sítě může server odečet provést ještě před tím, než telefon získá odpověď nebo dokončí označení záznamu. Opakování stejného požadavku má ochranu proti dalšímu odečtu, ale nový ruční skladový odečet nebo nově založená výměna jsou jiné operace. Hlášku o neúspěchu proto nevykládejte jako jistotu, že se zůstatek nezměnil.

## Životnost při prvním nastavení

V současném průvodci V2 je **Životnost senzoru** nepovinný krok. Později jej lze znovu projít přes **Nastavení → Spustit průvodce nastavením**; tím se otevírá celý průvodce. Pro běžnou výměnu už zaznamenaného senzoru použijte správu v **Menu → Senzor**.

Pokud ve volbě zdroje nemáte senzor, krok ukáže vysvětlení a **Nepovinné — zadáte i později na kartě senzoru.** Přímý vstup do správy je **Menu → Senzor**; podle zdroje platí i ve starším APK 1.46.0+60 a ve všech novějších vydaných APK (v Nastavení senzor není). Věta průvodce v APK 1.46.0+60 je jen starší nápověda: radí připojit senzor v „Nastavení → Senzory“, kde senzory nejsou. Nainstalované APK 1.51.0+71 (úprava z 13. 11. 2026) v této nápovědě uvádí „Menu → Senzor“. V průvodci pokračujte **Další**; na volitelném úseku lze použít i **Dokončit teď**.

Když aplikace už najde běžící záznam pro zvolenou rodinu, zobrazí **Senzor už máme zaznamenaný a odpočet běží. Znovu ho zadávat nemusíte.** a očekávaný konec. Nový formulář se v této větvi nenabízí. Starší záznam bez určeného typu se může také použít. Zobrazení této věty není kontrolou příchodu měření.

Pokud formulář vidíte:

1. Klepněte na **Nasazeno: …** a vyberte datum a čas. Zdejší kalendář dovoluje přibližně 30 dní zpět až dnešek. Zrušení dne jej nemění; zrušení hodiny po výběru dne ponechá nově vybraný den s dřívější hodinou. Budoucí čas se omezí na okamžik otevření výběru.
2. Posuvníkem **Životnost (dny)** nastavte celé dny 1–30 a přečtěte vedle zobrazené číslo. Tato obrazovka nemá modelové čipy z dialogu výměny. Výchozí délka vychází ze zdroje v průvodci: běžná volba Libre (`libre2`) zde znamená 14 dní, Dexcom 10 dní a Syai (`syai`) 14 dní. Volbu **Syai** vyberete v předchozím kroku zdroje CGM. I zde jde o výchozí údaj aplikace, který zkontrolujte podle skutečně používaného senzoru. Není to totéž jako výchozích 15 dní čipu FreeStyle Libre 2 Plus v dialogu výměny. Senzor založený z této volby jmenuje karta a připomínka v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) „FreeStyle Libre“, protože volba platí pro jakýkoli Libre přes LibreLinkUp. Výchozích 14 dní se nemění.
3. Zvolte **Zaznamenat senzor** a vyčkejte. Během ukládání je datum, posuvník i toto tlačítko vypnuté. Po úspěšné klientské cestě se může ukázat **Uloženo — odpočet běží.** s koncem životnosti. Při **Nepodařilo se uložit. Zkuste to prosím znovu.** nejprve ověřte, zda už záznam nevznikl.
4. **Další** pokračuje průvodcem; samo toto tlačítko záznam životnosti nevytváří. **Zpět** mění krok a nevrací již provedený zápis. Po návratu a změně zdroje znovu zkontrolujte předvyplněné dny a skutečný záznam.

Průvodce přidává nový záznam, neukončuje předchozí senzor a nepokládá skladový dotaz. Potvrzení zde není doručenkou serverové zálohy ani ověřením připomínky. Samotný krok neprovádí stejné okamžité přeplánování jako potvrzení formuláře v senzorovém rozcestníku; dostupnost oznámení ověřujte samostatně podle [návodu k upozorněním](upozorneni.md).

## Přečíst stav a očekávaný konec

Konec se počítá ze zapsaného začátku plus počet celých 24hodinových bloků. Nejde o konec posledního kalendářního dne. Při změně letního a zimního času se proto místní hodina konce může lišit. Kontrolujte společně odpočet a větu **končí … v …**, případně **životnost skončila … v …**.

| Zobrazení | Co znamená v této evidenci |
|---|---|
| Zelený odpočet a ubývající proužek | Do očekávaného konce zbývá více než dva dny. Proužek ukazuje zbývající část zadané délky. |
| Žlutý odpočet | Kladný zbytek je nejvýše dva dny. Poblíž konce se text zpřesňuje na dny a hodiny, potom hodiny nebo **Senzor končí během hodiny**. |
| **Životnost vypršela — možná jste zapomněli zaznamenat výměnu** | Zadaný čas už uplynul a zdejší pravidlo nepotlačilo výzvu. Není to ověření, že fyzický senzor právě přestal pracovat. |
| **Životnost vypršela — senzor už nehlásí data** | Mírnější věta pro prošlý záznam, pokud aplikace našla nedávná data jiné rozpoznané rodiny, případně záznam sám rodinu nemá určenou. U známé rodiny se tato věta použije jen tehdy, když z ní v tomto posouzení nejsou nedávná data; při datech i z vlastní rodiny výzva k zaznamenání výměny zůstává. Není to přímá zkouška zařízení. |

„Běžící“ zde znamená neukončenou evidenci; může zůstat běžící i po vypočteném konci a bez nových dat. Pomocné posouzení nedávných dat pracuje s rodinami Libre, Dexcom a Syai v tříhodinovém okně, nikoli s fyzickou identitou konkrétního senzoru. Tato hranice není čerstvost glykémie pro alarm nebo návrh dávky. Odpočet ani zelená barva nepotvrzují bezpečnost, přesnost či použitelnost měření.

V rozcestníku zůstává prošlý záznam vidět. Na Přehledu se může takový řádek skrýt, pokud zdejší posouzení našlo jinou rodinu s nedávnými daty; u známé rodiny se však neskrývá, pokud má nedávná data také tato vlastní rodina. Pravidlo může skrýt i záznam bez známé rodiny. Karta nastavená pouze pro varování se objeví, když po tomto filtru zbývá alespoň jeden varovný řádek. Potom může ukázat i ostatní zbylé řádky bez varování. Text **Skrytá karta — ukazuje se kvůli varování** vysvětluje tuto volbu rozložení, nikoli nový glukózový alarm.

Prázdná nově načtená množina nedávných zdrojů sama prošlý řádek nepotlačí. Chyba celého načtení ale může ponechat dřívější seznam záznamů i posouzení zdrojů. Přehled nemá vlastní průběžně tikající odpočet; čas se přepočítává při obnově či překreslení. U jediného prošlého řádku na Přehledu může modelový název chybět; podle samotného názvu proto neposuzujte ztrátu záznamu.

V detailech **FreeStyle Libre** a **Dexcom** jsou karty životnosti jen informativní. Pro úpravu se vraťte do **Menu → Senzor**. Detail vyhledává neukončenou evidenci své rodiny, u starších netypovaných záznamů ji může převzít také. Libre bez takového záznamu může ukázat údaje poskytovatele, například **Aktivován** a **Vyprší**; Dexcom bez záznamu samostatný evidovaný odpočet nemá. Údaj poskytovatele a vaše ruční evidence nejsou stejná věc.

## Historie, záloha a připomínky

Výměna starý záznam z evidence automaticky nemaže: označí jej jako ukončený. Současný rozcestník však vypisuje neukončené záznamy, nikoli úplný historický seznam. Starší ukončené záznamy mohou sloužit k předvyplnění příštího modelu. Evidence uchovává přednostně všechny neukončené záznamy a doplňuje nejnovější ukončené do 20 položek; při více než 20 neukončených může být seznam delší. Nepovažujte jej za neomezený archiv.

Na novém telefonu může synchronizace obnovit serverovou kopii, pokud je místní evidence prázdná. Není to průběžné slučování všech změn několika telefonů ani záruka úplné historie. Zavřený formulář, nový odpočet nebo **Uloženo — odpočet běží.** znamenají dokončenou klientskou cestu místní evidence; serverové odeslání probíhá samostatně. Při výpadku připojení se může odložit. [Účet a přenos dat](ucet-a-data.md) vysvětluje související omezení.

Po ruční změně v rozcestníku se aplikace pokouší přeplánovat připomínky pro všechny neukončené senzory. Standardně plánuje dva dny a jeden den před koncem; prahy, které už minuly nebo by připadly na nasazení či před něj, přeskočí. Zpětně zadaná stará výměna tedy nemusí hned vyvolat připomínku. Samotné přeplánování může selhat bez chyby v odpočtu na kartě.

Připomínka může mít titul **🩹 Senzoru zbývají 2 dny** nebo **🩹 Senzoru zbývá poslední den**; při více senzorech se v titulu doplňuje model. Text uvádí konkrétní konec a vybízí vzít náhradní senzor. Je to informativní oznámení, ne glukózový alarm. Nemá akční tlačítko pro výměnu ani automatický odečet zásob. Pro záznam výměny přejděte obvyklou cestou do **Menu → Senzor**.

Naplánování není zárukou doručení. Záleží na oprávnění oznámení, provozu telefonu a doručovací cestě; projděte [kontrolu upozornění](upozorneni.md). Pravidlo, které tlumí prošlý řádek na Přehledu, samo neruší již naplánovanou připomínku. Při více než šesti neukončených záznamech plánovač obslouží jen šest nejstarších podle nasazení; zbylé odpočty přitom mohou být dál vidět.

### Sdílený telefon a přepnutí účtu

Následující zdrojové chování patří k novější větvi po starším APK 1.41.0+55. Run5 s APK 1.42.0+56 už má doloženou instalaci 1. listopadu 2026, následovanou 1.43.0+57 dne 4. listopadu; [doklady vydání](../zmeny/vydani.md#run5-nenasazeno) nejsou novým ověřením každého přepnutí účtu. Evidence senzorů patří účtu, pod kterým vznikla. Po přepnutí na jiný účet se senzory předchozího účtu na **Přehledu** ani v **Životnosti senzoru** neukazují a jejich připomínky se zruší. Nový účet dostane svou evidenci ze serveru při synchronizaci, pokud tam nějakou má; může to chvíli trvat.

Po návratu na původní účet se jeho senzory obnoví ze serveru jen v podobě, kterou telefon předtím stihl odeslat. Novější zdroj s ochranou N-4 zahrnuje zachycenou neodeslanou změnu evidence senzorů do blokující kontroly před změnou účtu nebo serveru. Nejprve dokončete synchronizaci na původním účtu a stav ověřte. Neodsouhlaste vědomé zahození, chcete-li změnu zachovat. Tato kontrola sama seznam nezálohuje a není zárukou zachování všech souběžných změn.

Export neodeslaných dat ani karanténa **nepřenášejí obsah evidence senzorů**; nesou pouze informaci o nepřenesené změně, nikoli počet všech senzorů. Při samotné změně senzoru bez přenositelných zdravotních záznamů se přenosový soubor tímto postupem nemusí vůbec vytvořit. Nespoléhejte proto na export jako na záchranu seznamu. [Přesná pravidla a omezení](../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru) rozlišují synchronizaci, zahození a přepnutí. Po návratu evidenci zkontrolujte; před novým zadáním ověřte, že nejde o už uloženou výměnu. Glykémie ani alarmy se evidencí senzorů neřídí.

### Cesta do jiného časového pásma

V současném kódu repozitáře se čas nasazení a ukončení ukládá jako okamžik. Po změně pásma telefonu zůstane konec životnosti stejným okamžikem a karta ho ukáže v novém místním čase; aplikace po změně pásma radí nové spuštění ([upozornění na změnu pásma](zmena-casoveho-pasma.md)). Ve starším APK 1.41.0+55 se uložený čas po změně pásma posune o rozdíl pásem, takže konec životnosti po cestě ověřte i podle skutečného času nasazení.

## Když výsledek neodpovídá očekávání

| Pozorování | Další krok a mez výkladu |
|---|---|
| **Výměnu se nepodařilo uložit** | Znovu otevřete rozcestník a ověřte model, začátek a počet dní. Obecná chyba nevylučuje, že některý dřívější krok už proběhl. |
| Formulář zmizel, ale skladový dotaz chybí | Nejprve ověřte nový řádek a zásoby. Dotaz mohl být přeskočen kvůli nedostupnému seznamu nebo zavření obrazovky; není to důkaz odečtu. |
| Vidíte dva záznamy místo jednoho | Zkontrolujte, zda jste použili přidání dalšího senzoru nebo průvodce místo výměny konkrétního. Návod zde nenabízí neexistující samostatné smazání či ukončení. |
| Odpočet uvádí jiný počet dní, než čekáte | Ověřte model, vlastní počet dní, skutečné nasazení a přesnou hodinu konce; čip mohl vrátit dny na výchozí hodnotu. |
| Karta z Přehledu zmizela, ale v rozcestníku zůstala | Zkontrolujte pravidlo varovné karty a posouzení jiných nedávných zdrojů. Zmizelý řádek není potvrzení smazání ani vypnutí připojení. |
| Připomínka nepřišla | Zkontrolujte, zda její čas už neminul při zadání, a potom oprávnění a provoz oznámení. Viditelná evidence nepotvrzuje doručení. |
| Po změně telefonu se starší stav neobnovil | Ověřte účet, síť a skutečný stav evidence. Obnova do prázdna nenahrazuje neomezenou historii ani slučování dvou neprázdných evidencí. |

Návod byl ověřen čtením aktuálního zdroje a českých textů. Průchod na telefonu, skutečné účty, odečty zásob a doručení oznámení se při dokumentování neprováděly. [Technický popis evidence](../technika/senzorove-relace-sluzba.md), [postup průvodce](../technika/pruvodce-zivotnosti-senzoru.md) a [výpočet životnosti](../technika/senzorove-relace-zivotnost.md) uvádějí podrobné podmínky.

[Připravené obrazové scénáře](../media/zivotnost-senzoru.md) jsou určené pro pořízení skutečných snímků v oddělené syntetické instalaci; snímky nejsou pořízené.
