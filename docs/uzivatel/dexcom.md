# Dexcom: připojení, detail a odpojení

[Rozcestník](../README.md) · [Všechny zdroje glykémie](senzory.md) · [Životnost a výměna senzoru](zivotnost-senzoru.md) · [Účet a data](ucet-a-data.md)

Tento postup vysvětluje obrazovku **Dexcom** a její připojovací formulář podle zdrojů ověřených 25. 10. 2026. GlucoBite používá Dexcom Share přes internet. Připojení účtu Dexcom je jiné než přihlášení do GlucoBite. Údaje o spojení, čas měření a zaznamenaná životnost senzoru popisují různé věci; kontrolujte je společně.

## Otevřít detail

1. V **Menu** v části **Zdraví** otevřete **Senzor**. Zobrazí se stránka **Senzory (CGM)**.
2. V části **CGM senzory** klepněte na **Dexcom**.
3. Vyčkejte, až zmizí načítání. Detail obsahuje stav připojení a podle dostupných dat aktuální hodnotu, poslední čtení, dnešní statistiku a zaznamenanou životnost. Dole je samostatná karta připojení.

Stejný připojovací formulář se používá také v kroku Dexcomu při úvodním průvodci. Tam se navíc uplatňuje souhlas s integrací podle příslušného kroku. Samostatný detail tyto okolní kroky neopakuje.

## Připojit účet

1. V nepřipojené kartě stiskněte **Připojit Dexcom**. Otevře se dialog se stejným názvem.
2. Vyplňte uživatelské jméno a heslo k vlastnímu účtu Dexcom. Heslo je v poli skryté. Jméno aplikace zbaví mezer na začátku a konci; heslo předává přesně tak, jak je napsané. Zkontrolujte proto i nechtěnou mezeru při vložení hesla.
3. Pro jiný než předvolený evropský region otevřete volbu **Region**. Seznam nabízí **EU (mimo USA)**, **USA** a **Japonsko**. Vyberte region účtu; změna této volby sama ještě připojení neprovede.
4. Přečtěte nápovědu v dialogu. Stačí mít v aplikaci Dexcom zapnuté sdílení (Share); nikoho zvát nemusíte, sledující k připojení GlucoBite potřeba není. Nápověda formuláře v Sestavě 1.0.0 (APK 1.52.0+72) přesto píše, že musíte mít zapnuté sdílení „a aspoň jednoho sledujícího — jinak se sdílení nespustí“. Ta věta je starší rada a pro připojení neplatí; bod je i mezi [známými problémy](../zmeny/zname-problemy.md). U některých účtů nabízí radu vložit **Account ID** místo běžného jména. Tato rada patří k současnému formuláři GlucoBite; sama neověřuje platnost konkrétního účtu nebo podporu fyzického senzoru.
5. Stiskněte **Připojit** jednou a vyčkejte. Během zpracování se pole a tlačítka deaktivují. Při úspěchu se dialog zavře a připojovací karta znovu zjistí místní a serverový stav.
6. Ověřte novou glykémii a její skutečný čas. Úspěšné zavření dialogu potvrzuje výsledek připojovací služby; nepotvrzuje nový bod, dokončené uložení všech přístupových údajů ani úspěch serverové záložní cesty.

**Zrušit** zavře formulář bez odeslání v této akci. Klepnutí mimo dialog jej nezavře. Systémové Zpět zde nemá vlastní blokovací pravidlo; pokud dialog při probíhající operaci opustíte, samotné zavření již zahájené připojení nezruší. Po návratu proto skutečný stav znovu ověřte.

Při chybě zůstanou pole ve formuláři dostupná po skončení pokusu. Prázdné jméno nebo heslo vyvolá **Vyplňte uživatelské jméno i heslo.** Ostatní odmítnutí používá obecnou chybu a radu k údajům nebo Account ID; v APK 1.51.0+71 (u majitele 3.–7. 12. 2026) i tehdy, když selhalo jen spojení přes internet. Nainstalované APK 1.52.0+72 (u majitele od 7. 12. 2026) při výpadku sítě ukáže **Nepodařilo se spojit se serverem Dexcomu (zkontrolujte internet). Aplikace to za chvíli zkusí znovu.** a při vypršení času spojení **Server Dexcomu neodpověděl včas. Aplikace to za chvíli zkusí znovu.** místo rady k údajům; chyba serveru Dexcomu (HTTP) radí k údajům dál. Samotný tvar kódu Account ID se používá jen pro výběr nápovědy. Není potvrzením existujícího účtu.

Hláška **Mezitím se změnil účet — připojte senzor znovu.** znamená, že se připojovací pokus nemá pokládat za dokončený pod nově otevřeným účtem. Zkontrolujte, kdo je přihlášen do GlucoBite, a připojení proveďte znovu pod správným účtem. Během pokusu účet nepřepínejte.

## Rozumět připojení telefonu a serveru

Horní **Stav připojení** ukazuje místně načtené údaje. **Přihlášeno** vychází z paměťové relace a **Sledování aktivní** z přítomnosti pravidelného stahování. **Připojeno (sledování zastaveno)** rozlišuje uložené spojení a zastavený telefonní sběr. Ani jeden z těchto popisků neříká, že právě dorazila nová glykémie.

Dolní karta připojení zjišťuje server samostatně. Může popsat běžící telefonní i serverovou cestu, pouze telefonní cestu, nebo neznámý stav serveru. Text o fungování při vypnutém telefonu vyjadřuje zamýšlenou úlohu serverové cesty. Nelze z něj odvodit zaručenou dostupnost nebo čerstvost dat. Neznámý stav serveru není potvrzení jeho vypnutí.

Horní část a dolní karta se mohou po připojení nebo odpojení dočasně lišit: karta obnoví vlastní stav, ale sama nespustí nové načtení celého detailu. Obnovte detail nebo se vraťte do přehledu senzorů a otevřete jej znovu. Přehled po návratu z detailu načte příznaky připojení znovu.

## Obnovit zobrazené údaje

V načteném detailu lze stáhnout seznam směrem dolů. Při místně připojeném zdroji je navíc tlačítko **Obnovit**. Obě cesty znovu načtou místně uložená měření, osobní cíle a stav služeb. Během načítání se obsah dočasně nahradí ukazatelem průběhu; po návratu obsahu se samostatně obnoví i karta připojení.

**Obnovit** v tomto detailu samo neobjednává nové měření u Dexcomu. Nové body dodává samostatná stahovací služba. Pokud se po obnovení čas měření neposunul, nejde o potvrzení, že byl získán nový bod. Stejně tak čas úspěšného spojení nemusí být časem poslední glykémie.

Pokud načítání zůstane viset, vraťte se a detail otevřete znovu. Tato stránka nemá pro všechny chyby čtení společnou chybovou obrazovku nebo automatické opakování. Dlouhé čekání proto nelze vykládat jako stav senzoru.

## Číst hodnotu, historii a statistiku

**Aktuální hodnota** vybírá nejnovější místní záznam Dexcomu; pouze při chybějící místní historii použije poslední hodnotu uloženou v paměti služby. Může proto dočasně zobrazovat jiný okamžik než jiná část aplikace. Hodnota je v mmol/L, zaokrouhlená na jednu desetinu. Šipka je místní odhad z posledních tří bodů historie, nikoli předpověď nebo rozhodnutí o léčbě.

Velké číslo se zobrazí jen tehdy, má-li použitelný čas: nejvýše 60 minut starý a nejvýše pět minut v budoucnosti vůči hodinám telefonu. Jinak jeho místo zaujme pomlčka a vysvětlení starých nebo nedůvěryhodných dat. Tato hranice slouží pro zobrazení. Alarmy a další výpočty mají vlastní pravidla; viditelné číslo ani stav připojení samy nepotvrzují jejich dostupnost. Pokud chybí aktuální data, použijte pro kontrolu aktuálního měření aplikaci svého senzoru.

Popisek **Poslední stažení** v horním stavu v této implementaci používá čas vybraného měření. Nejde o samostatně měřený čas posledního úspěšného stažení. **Poslední čtení** ukazuje nejvýše 12 bodů, od nejnovějšího. Řádky obsahují místní hodinu a minutu bez data; mohou zahrnovat i předchozí den. Historické body se stejnou bránou pro velké číslo neskrývají.

Řádek **Poslední chyba** se ukáže jen u připojeného Dexcomu se zaznamenanou chybou. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) v něm místo technického textu stojí věta pro člověka, například **Přihlášení k Dexcomu vypršelo. Aplikace se přihlásí znovu sama.** nebo **Server Dexcomu neodpověděl včas. Aplikace to za chvíli zkusí znovu.** (cs, en, sk). Technický text zůstává podle zdroje jen v záznamu aplikace. Úspěšné stažení řádek samo nesmaže; ukazuje poslední zaznamenanou chybu, ne nutně trvající.

Barva hodnoty porovnává bod s osobním dolním a horním cílem: pod dolním cílem je červená, nad horním oranžová a mezi nimi zelená. Rovnost s kteroukoli mezí patří do pásma. Barva sama nevytváří upozornění a nenahrazuje jeho nastavení.

**Dnešní statistika (Dexcom)** počítá jen místní Dexcom záznamy od půlnoci podle hodin telefonu do načtení stránky. Ukazuje bodový průměr, minimum, maximum a procento bodů v osobním pásmu včetně obou hranic. Každý bod má stejnou váhu; výsledek není podíl celého dne spolehlivě pokrytého měřením. Mezery v datech ani různá četnost měření tuto váhu neupravují. Při žádných dnešních bodech se karta nezobrazí; její absence neznamená nulovou glykémii nebo nulové riziko. Po půlnoci je potřeba nové načtení, aby se vybral nový den.

Například ze tří bodů 3,9; 5,0; 10,0 mmol/L při cíli 3,9–10,0 patří všechny tři do pásma. Zobrazený podíl je 100 %, průměr 6,3 mmol/L, minimum 3,9 a maximum 10,0. To je aritmetická ukázka významu karty, nikoli důkaz úplnosti celodenního měření.

## Životnost senzoru

Share této obrazovce nedodává ověřené sériové číslo, začátek nebo konec fyzického senzoru. Karta **Životnost senzoru** vychází ze samostatně zaznamenané relace Dexcomu. U starších údajů může místo známé rodiny použít také běžící evidenci s neurčeným nebo neznámým typem; samotný odpočet tím nepotvrzuje totožnost fyzického senzoru. Zobrazuje se, jen pokud je takový záznam dostupný. Datum nasazení a očekávaný konec proto čtěte jako evidenci v GlucoBite. Chybějící karta může znamenat chybějící nebo nenačtenou evidenci; sama nedokazuje, že senzor nepracuje.

Nasazení, opravu a výměnu zadávejte podle [návodu životnosti senzoru](zivotnost-senzoru.md). Odpočet a informace o převzetí jiným živým senzorem sdílí pravidla s ostatními obrazovkami. Změna záznamu neaktivuje fyzický senzor ani neprodlouží jeho skutečnou funkci.

## Odpojit a ověřit server

1. V připojené kartě stiskněte **Odpojit** a vyčkejte. Aplikace zastavuje telefonní stahování, čistí místní údaje a žádá ukončení serverové cesty.
2. Po skončení zkontrolujte dolní kartu. Místní stav se zobrazí jako nepřipojený i tehdy, když výsledek serveru není známý. Horní část detailu se může změnit až po obnovení.
3. Pokud karta zjistí, že server dál běží, ukáže varování a **Zastavit na serveru**. Tato akce žádá ukončení pouze serverové cesty a následně se znovu ptá na její stav. Během akce je tlačítko deaktivované.
4. Zpráva **Serverové stahování zastaveno.** se odvozuje z následně zjištěného nepřipojeného serverového stavu. Při selhání spojení výsledek znovu ověřte po jeho obnovení.

V současném kódu existuje i nejistá větev: když požadavek na zastavení uspěje, ale následné zjištění stavu selže, může se zobrazit **Server hlásí, že stahování ještě běží — zkuste to prosím znovu.** Tato věta v takové situaci není důkazem nově potvrzeného běhu. Po obnovení spojení otevřete kartu znovu a zkontrolujte skutečný stav. Také zmizení varovného boxu při neznámém výsledku samo nepotvrzuje zastavení.

Odhlášení a přepnutí účtu mají vlastní pravidla úklidu. Serverová cesta předchozího účtu může pokračovat; stav nově přihlášeného účtu není jejím potvrzením. Souvislosti vysvětluje [účet a data](ucet-a-data.md).

## Čtení a alarmy na pozadí

Telefon může používat Share přímo i na pozadí. Potřebuje internet k Dexcomu, místně uložené použitelné údaje a povolený běh na pozadí. Výpadek vašeho serveru nemusí přímé čtení zastavit; odhlášení a jiné odmítnuté brány však cestu mohou omezit. Že telefon měření z Dexcomu přijímá i bez spojení s vaším serverem, je ověřeno automatickými testy; na fyzickém telefonu se zastaveným serverem nevyzkoušeno. U Libre a Syai výpadková zkouška ukázala, že telefon měření dál přijímá. Alarmy telefon vyhodnocuje z přijatých měření; skutečné doručení alarmu nízké glykémie při zastaveném serveru ale ověřené není u žádného ze tří senzorů. Zvuk alarmu vyzkoušejte tlačítkem **Vyzkoušet alarm nízké glykémie** a hlavní alarmy nechte zapnuté v aplikaci senzoru. Když server přihlášení odmítne, příjem měření touto cestou nefunguje u Dexcomu ani u Libre a Syai. Přímé čtení Share není spojení se senzorem bez internetu.

Po odmítnutí loginu může telefon před dalším pokusem čekat 5, 10, 20 až 30 minut. Síťová chyba sama tento narůstající odklad nevytváří. V monitorování rozlišujte login, chybu Share, čas měření a serverovou zálohu. Úspěšné spojení ani stará hodnota nezaručují nový bod nebo zvuk alarmu. Při chybě přihlášení zkontrolujte údaje v **Menu → Senzor** na kartě **Dexcom**; čekající stav neřešte opakovaným zadáváním dalších loginů. Cesta Menu → Senzor platí podle zdroje i ve starším APK 1.46.0+60 a ve všech novějších vydaných APK; v Nastavení senzor není. Nápovědy aplikace (hláška o odmítnutém jménu nebo hesle a pruh na Přehledu) ale v APK 1.46.0+60 ještě radí „Nastavení → Senzory“. Nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) v těchto nápovědách uvádí „Menu → Senzor“.

Výběr zdroje, kontrola stáří a alarmová nastavení platí dál. Přímý bod z pozadí se touto cestou sám neukládá do místní historie ani neodesílá serveru. Podrobnosti vysvětluje [technický tok pozadí](../technika/dexcom-prime-cteni-na-pozadi.md).

## Rychlé řešení potíží

| Pozorování | Co udělat a jak výsledek číst |
|---|---|
| Připojení selhalo | Zkontrolujte region, přesně vložené heslo, Share a radu formuláře k identifikátoru; obecná chyba sama neurčuje příčinu. |
| Připojeno, ale není nová hodnota | Porovnejte čas měření v aplikaci senzoru, potom obnovte detail; zelené připojení není nový bod. |
| Dole připojeno, nahoře nepřipojeno | Obnovte celý detail nebo jej znovu otevřete; části mají samostatné snímky stavu. |
| Číslo nahradila pomlčka, historie zůstala | Jde o kontrolu zobrazení poslední hodnoty. Historie se záměrně může zobrazovat dál. |
| Serverový čas se liší od mini-historie | Dlaždice neprovádí stejný převod času do místního pásma jako historie. Samotná odlišná hodina není důkaz nového měření. |
| Dnešní statistika chybí | Pro vybraný místní den nejsou načtené Dexcom body; nejde o výsledek 0 %. |
| Po odpojení není potvrzen server | Znovu otevřete připojení po obnovení sítě. Neznámý stav neznamená vypnutí. |
| Chybí životnost | Zkontrolujte vlastní záznam nasazení; Share jej této stránce nenahrazuje. |

Postup je doložen čtením aktuálních zdrojů a časové osy. Skutečné přihlášení Dexcom, chování telefonu, dostupnost služby a klinická správnost nebyly tímto dokumentováním ověřeny. [Technický popis](../technika/dexcom-senzor-a-pripojeni.md) a [přesná reference](../reference/mobile/dexcom-senzor-a-pripojeni.md) uvádějí návaznosti jednotlivých funkcí.
