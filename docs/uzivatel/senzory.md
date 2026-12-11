# Senzory, zdroje glykémie a ruční měření

[Rozcestník](../README.md) · [Začínáme](prvni-spusteni.md) · [Upozornění](upozorneni.md) · [Význam času a kvality](../medicina/cgm-a-cas.md) · [Zaznamenat životnost a výměnu](zivotnost-senzoru.md)

GlucoBite získává průběžná měření přes účet LibreLinkUp nebo Dexcom Share. Připojení má dvě části: telefon může stahovat přímo od poskytovatele a server může nezávisle udržovat vlastní spojení. Nápis „připojeno“ proto čtěte společně s časem posledního měření a se stavem telefonní i serverové cesty. Přihlášení, běžící stahování a čerstvá glykémie jsou tři různé informace.

## Otevření přehledu

V **Menu → Senzor** otevřete stránku **Senzory (CGM)** se zdroji CGM, **Prioritou zdroje** a **Životností senzoru**. Karta zdroje otevírá podrobnosti. Zobrazené stavy rozlišují nepřipojený zdroj, připojení a aktivní pravidelné stahování. Po návratu z detailu se v rozcestníku obnoví příznaky připojení. V detailu Libre **Obnovit data** znovu přečte místní snímek a databázi; samo nepožaduje nový cloudový graf ani znovu nečte serverový stav člověka. V detailu Dexcom tlačítko **Obnovit** také načítá místní zobrazení a samo nežádá nové měření u poskytovatele. Původní čas měření se těmito úkony nemění.

Aktivní integrace popsané zde jsou síťové. Přítomnost experimentálních ovladačů Libre NFC/BLE ve zdrojích není dokladem běžně dostupného přímého čtení senzoru v této variantě aplikace.

## Připojení LibreLinkUp

[Úplný postup připojení, výběru člověka, stavů a odpojení Libre](libre-pripojeni.md).

1. Otevřete kartu Libre a zadejte přihlašovací údaje pro LibreLinkUp. Jde o jiné přihlášení než účet GlucoBite.
2. Dokončete přihlášení. Pokud účet nabízí více sledovaných osob, aplikace otevře **Koho má GlucoBite sledovat?** Vyberte správnou osobu a stiskněte **Sledovat**. **Zrušit** výběr nepotvrdí; aplikace nemá potichu zvolit jiného člověka.
3. Zkontrolujte zobrazenou glykémii a její čas. Detail podle dostupných údajů ukazuje sériové číslo senzoru, stav, aktivaci, konec životnosti a statistiku dneška.
4. Zkontrolujte také stav serverového připojení. Úspěch v telefonu sám o sobě nedokládá, že se podařilo uložit záložní připojení na serveru.

Telefon při běžícím stahování požaduje hodnotu hned a potom přibližně jednou za 60 sekund. Interval není slib doručení každou minutu: odpověď závisí na poskytovateli, síti a běhu aplikace. Pokud zatím není dostupná vybraná osoba, služba zkouší seznam spojení znovu s odstupem pěti minut. Nově přijatá hodnota se ukládá do místní databáze a čeká na synchronizaci; alarmy navíc posuzují prioritu zdrojů a stáří měření.

Pokud výběr osoby chybí nebo zvolená osoba z účtu zmizela, vraťte se do detailu připojení. Aplikace umí oznámit nutnost nového výběru; postup odpojení a opětovného připojení obnoví vazbu. Aplikace při dokončení připojení kontroluje změnu účtu GlucoBite; tato kontrola není důvodem přepínat účet během rozpracovaného připojování. Hláška **Mezitím se změnil účet — připojte senzor znovu** znamená, že máte připojit zdroj pod právě otevřeným účtem.

**Po přepojení Libre zkontrolujte nové měření, ne jen stav spojení.** Server může do další aktualizace ukazovat starší sériové číslo senzoru a čas synchronizace předchozího připojení. Ani nový čas synchronizace sám nestačí: prázdný graf jej může obnovit bez nové glykémie. Porovnejte také čas měření a správnou sledovanou osobu. [Význam stavů serveru](../technika/libre-server.md) rozlišuje připojení, kontrolu osoby a příjem dat.

## Připojení Dexcom Share

[Podrobný postup Dexcomu](dexcom.md) provází přihlášením, regiony, chybami, detailem a odpojením. V detailu Dexcom je tlačítko **Obnovit**: znovu načítá místní údaje a samo nežádá nové měření u poskytovatele.


V kartě Dexcom vyplňte přihlašovací jméno, heslo a region účtu. Podporované větve jsou USA, **EU (mimo USA)** a Japonsko. Volba určuje, kterému regionálnímu serveru se aplikace přihlásí; nesprávný region může způsobit odmítnutí platných údajů.

Po připojení zkontrolujte poslední hodnotu, čas, stav pravidelného stahování a případnou chybu. Telefon stahuje ihned a poté po 60 sekundách. Jedna odpověď může doplnit až 288 bodů za posledních 24 hodin. Opakované body se rozpoznávají podle času a zdroje. Obnova vypršené relace používá uložené údaje; dočasný výpadek sítě není totéž jako nesprávné heslo.

Dexcom Share této implementaci neposkytuje identifikaci senzoru, jeho aktivaci a konec životnosti stejným způsobem jako Libre. Údaje o životnosti se proto vedou samostatně. Ručně nastavený termín nelze chápat jako potvrzení technického stavu senzoru od výrobce.

## Co znamená priorita zdrojů

**Nejaktuálnější hodnota** vybírá z dostupných zdrojů podle času měření. **Přednost má …** dává přednost konkrétnímu zdroji, dokud má použitelná čerstvá data; při jejich absenci může výběr použít jiný zdroj. Preferovaný zdroj se tedy nerovná bezpodmínečnému používání poslední známé hodnoty z tohoto zdroje.

Změna se nejprve uplatní v telefonu, včetně místního výběru pro alarmy. Pokud čeká odeslání na server, telefon a server ještě nemusí mít stejnou preferenci. Bez nastavené priority vybírá serverový alarmový helper při dvou čerstvých zdrojích nižší hodnotu, i když se nespustí hláška o rozporu. S nastavenou prioritou použije čerstvý prioritní zdroj; nižší údaj druhého zdroje sám tuto volbu nezmění. Podrobné prahy a rozdíly mezi zobrazením a alarmem uvádí [výběr CGM](../medicina/cgm-a-cas.md).

Výsledek volby ověřujte podle označení zdroje a času u čísla. Ručně zadané měření je samostatný záznam a nenahrazuje plynulou řadu CGM ani její dostupnost pro všechny statistiky.

## Stáří, mezery a životnost

Velký údaj o glykémii má vlastní kontrolu zobrazitelnosti: společná brána přijímá měření nejvýše 60 minut staré a toleruje čas nejvýše pět minut před hodinami telefonu. To je hranice této zobrazovací pomůcky. Návrh dávky a alarmy mají přísnější a odlišné podmínky, typicky čerstvost kolem 15 minut. Viditelné číslo proto samo neprokazuje dostupnost návrhu dávky.

Čas posledního úspěšného stažení vypovídá o spojení; čas poslední glykémie vypovídá o stáří dat. Server může právě odpovědět starou hodnotou. Prázdný úsek grafu nevyplňujte odhadem jako měření. Některé výpočty hodnoty s příznakem zahřívání, neaktivního či prošlého senzoru nebo zamrzlých dat vynechávají; podmínky nejsou stejné ve všech výstupech.

Životnost senzoru slouží i k připomínce výměny a evidenci zásob. Úprava životnosti mění evidenci a návazné připomínky, sama fyzický senzor neaktivuje ani neprodlouží jeho funkci. [Podrobný postup životnosti senzoru](zivotnost-senzoru.md) ukazuje první záznam, výměnu, opravu, souběžný senzor, nabídku Libre a samostatný dotaz na sklad.

## Zadat glykémii ručně

Otevřete prostřední **+** a akci glykémie; zobrazí se **Zadat glykémii ručně**. Stejný formulář může nabídnout i stránka korekce při chybějícím měření. Hodnotu nastavujete posuvníkem nebo rychlou volbou; formulář nemá pole pro psaní čísla.

1. Změňte předvyplněných **5,5** podle skutečného měření. Posuvník nabízí **1,0–25,0 mmol/L po 0,1**; rychlé volby jsou **3,9, 5,0, 5,5, 7,0, 8,0 a 10,0**. Zobrazení používá jedno desetinné místo a oddělovač podle jazyka aplikace. Tyto meze ovládacího prvku nejsou doporučeným cílovým pásmem.
2. Klepněte na řádek s časem. V dialogu **Kdy jste měřili?** vyberte datum nejvýše 30 dní zpětně a poté v **V kolik hodin?** čas. Zrušení kteréhokoli dialogu ponechá původní datum a čas. Budoucí kombinaci formulář odmítne hláškou; původní vybraný čas se tím nezmění.
3. Zkontrolujte hodnotu i čas a stiskněte **Uložit** jednou. Vyčkejte na dokončení. Tlačítko zde nemá ochranu proti opakovanému spuštění; další stisknutí může vytvořit další požadavek na uložení.
4. Po úspěšném dokončení ukládacího volání zobrazí otevřený formulář **Glykémie uložena** a vrátí se zpět. Náhradní text při chybějící lokalizaci je **Hodnota uložena**. Hláška potvrzuje tento místní krok; nepotvrzuje odeslání na server ani dokončenou synchronizaci.

Změna posuvníku, rychlé volby nebo data sama měření neukládá. Zdroj pro ukládání předává `manual` a stav `pending`; jednotlivé vrstvy přenosu a zobrazení v Deníku mají samostatné návody. Barvě samotné nepřisuzujte osobní cílové pásmo. Při jiné chybě tento formulář nemá vlastní univerzální chybové potvrzení ani automatické opakování.

**Stav ověření:** Současný vstupní postup je staticky ověřen podle zdroje k 6. 11. 2026; nový průchod na telefonu ani skutečné odeslání neproběhly. Následující dostupnost podle verzí APK zůstává datovaným historickým kontextem, nikoli novým přezkumem editoru Deníku.

V sestaveném APK 1.26.0 lze zapsanou hodnotu také dohledat v [Deníku jako ruční měření](rucni-glykemie-v-deniku.md), včetně informace o odeslání. Zobrazení neumožňuje opravu ani smazání. Dostupnost výpisu je doložena také hlášením instalace.

## Odpojení a změna telefonu

Odpojení v detailu zastavuje místní stahování a žádá ukončení serverové vazby. Pokud aplikace oznámí **Na serveru se nepodařilo odpojit**, místní odpojení není důkazem vypnutí serveru. Opakujte serverové odpojení, až bude spojení dostupné, a ověřte jeho stav. Neznámý stav serveru není „vypnuto“.

Odhlášení nebo přepnutí účtu čistí místní údaje, ale serverové stahování předešlého účtu může pokračovat. Na novém telefonu se místní hesla nepřenášejí jako běžná data účtu; serverové spojení přitom může stále existovat. Podrobnosti popisuje [účet a data](ucet-a-data.md).

## Když se něco nedaří

| Pozorování | Co zkontrolovat a co výsledek znamená |
|---|---|
| Připojeno, ale číslo nestárne správně nebo se nemění | Porovnejte čas měření se současným časem a stavem u poskytovatele; přihlášení není důkaz nových dat. |
| Telefon zobrazuje data, serverová záloha hlásí chybu | Přímá cesta může fungovat samostatně. Ověřte serverové připojení; nepředpokládejte zálohu. |
| Zdroj po změně priority není použit | Zkontrolujte čerstvost, čekající synchronizaci nastavení a případný rozpor mezi zdroji. |
| Přihlášení bylo přerušeno změnou účtu | Připojte senzor znovu v aktuálním účtu; neopakujte bez kontroly identity. |
| Hodnota je vidět, ale návrh dávky není dostupný | Zobrazení a kalkulačka používají jiné časové a kvalitativní brány. Otevřete vysvětlení u návrhu. |
| Data dorazí, ale upozornění nepřijde | Projděte [nastavení a diagnostiku upozornění](upozorneni.md); samotné stažení alarm nezaručuje. |

Doklad: registrace stránek CGM, `LibreLinkUpService`, `DexcomShareService`, `ForegroundCgmAlarm`, `GlucoseDisplayGate` a místní formulář ruční glykémie ve [zdrojovém snímku](../zmeny/vydani.md). Návod je ověřen čtením implementace; skutečné připojení účtů a průchod na telefonu v rámci dokumentování provedeny nebyly.

Technické chování odeslání — zejména trvalé versus přechodné odmítnutí a důvod, proč opakované odeslání neopraví starý záznam — vysvětluje [příjem glykémie](../api/glucose.md).

Podrobné [pravidlo mobilního výběru CGM](../medicina/volba-cgm.md) vysvětluje hranici 15 minut, alarmy při více senzorech, otázku na prioritu a meze informační neshody. [Uložení volby](../technika/priority-zdroju.md) popisuje také čekání na server a opakování po výpadku.

## Ověření uložené priority

V sekci priority klepněte na **Nejaktuálnější hodnota** nebo **Přednost má Libre/Dexcom**. Volba se označí hned a ukládá se bez samostatného tlačítka Uložit. Nejaktuálnější znamená nejnovější čas měření; později doručený historický bod nemusí být vybrán.

Při neúspěšném odeslání se může objevit věta, že volba platí v tomto telefonu a na server se odešle po připojení. Absence této věty však není spolehlivým potvrzením serverového dorovnání při rychlých opakovaných změnách. Po nejistém výsledku sekci znovu otevřete a zkontrolujte skutečně načtenou volbu. Při chybě místního uložení může značka do nového otevření zůstat optimistická. Postup je ověřen ze zdroje a izolovaných metod; skutečný telefonní průchod stále čeká.

[Technický popis vstupních obrazovek](../technika/cgm-vstupni-obrazovky.md) rozlišuje místní zápis, barvu formuláře a stav připojení. Tři tečky v přehledu nejsou potvrzením odpojení; po chybě čtení mohou zůstat zobrazené. Vraťte se a rozcestník znovu otevřete.

Výsledek připojení sám nepotvrzuje doplnění historie: při chybě stahování může zůstat připojeno bez nových historických bodů. Vždy zkontrolujte skutečný čas měření a průběh grafu. Podrobné hranice ukládání, výběru člověka a odpojení vysvětluje [řídicí vrstva připojení](../technika/nastaveni-stav.md).


Údaj o posledním odeslání v pozadí není samostatným potvrzením uložení každého bodu. Současná větev může zaznamenat úspěch po HTTP odpovědi i při položkovém odmítnutí serverem. [Přesné omezení přenosu](../technika/cgm-prenos-a-okna.md#potvrzeni-polozek) odděluje odeslání, uložená data a alarmový průchod.

## Serverové časování Dexcomu

Backend 1.45.0 po dokončení serverového Dexcom průchodu nově odhaduje další čekání z časů posledních uložených čtení, v rozmezí 60–300 sekund. Nejde o přepínač v telefonu nebo záruku okamžitě nového měření. Přímá mobilní cesta a plánovač hodinek mají vlastní chování; tento serverový výpočet je sám nepřenastavuje. [Technické podmínky a přesné hranice](../technika/dexcom-zarovnani.md) rozlišují požadovanou prodlevu, čas měření a skutečnou dostupnost dat.

[Jak funguje serverová cesta Dexcom](../technika/dexcom-share-provider.md) vysvětluje také odpojení a rozdíl mezi připojením, časem posledního sběru a časem měření. Samotná zpráva o úspěchu sběru nepotvrzuje, že byl uložen nový nebo čerstvý bod.

[Jak se počítá a zálohuje očekávaná životnost](../technika/senzorove-relace-zivotnost.md) vysvětluje celé 24hodinové bloky, ruční ukončení a meze návrhu z Libre. Nabídnutá aktivace může vycházet ze starších uložených metadat; před potvrzením zkontrolujte skutečný senzor a čas nasazení.

[Technický popis kroku průvodce](../technika/pruvodce-zivotnosti-senzoru.md) vysvětluje výběr začátku a délky. Založení touto cestou samo neukončuje starou relaci ani neodečítá zásobu; potvrzení v průvodci není serverová doručenka.
