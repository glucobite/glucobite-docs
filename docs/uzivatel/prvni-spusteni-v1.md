# Starší šestikrokové první nastavení

[První spuštění a současný průvodce V2](prvni-spusteni.md) · [Nastavení](nastaveni.md) · [Technický výklad](../technika/pruvodce-v1-a-sdilena-data.md)

Tento postup platí pro starší alternativu průvodce. V současném zdroji je výchozí V2; konkrétní sestavení může vybrat starší variantu. Pokud vidíte samostatné kroky profilu, nositelností nebo kontrolní Shrnutí, použijte [návod V2](prvni-spusteni.md). Šest kroků popsaných zde není zkráceným seznamem V2.

Otevření průvodce po přihlášení závisí na místním záznamu o dokončení. Později jej lze znovu spustit přes **Nastavení → Spustit průvodce nastavením**. Opakované spuštění nemaže dosavadní osobní volby ani historii. Tato kapitola vychází z kódu zkontrolovaného 26. října 2026; neprokazuje zapnutí starší varianty v konkrétním telefonu.

## Jak se pohybovat a co se ukládá

Ve starší variantě jsou po sobě Uvítání, Cíle glykémie, Inzulínové pero, CGM senzor, LibreLinkUp připojení a závěrečné oznámení. **Další** mění stránku; **Zpět** se nabízí od druhé stránky. Gesto přejetí mezi stránkami je vypnuté. Tečky ukazují pozici, nikoli úspěšnost uložených voleb.

Volby jazyka, jednotek, cílů, typu pera, typu senzoru a trendových prahů se zapisují při změně. **Zpět** tyto zápisy nevrací. **Další** není společné potvrzení všech zápisů. Může se také ještě dokončovat úvodní načítání dřívějšího nastavení. Pokud je po návratu nebo chybě výsledek nejistý, zkontrolujte konkrétní hodnotu v Nastavení a připojení na příslušné stránce senzoru.

**Přeskočit** se nabízí na druhé až páté stránce. Opustí celý starší průvodce a zaznamená jeho dokončení. Nejde jen o přeskočení jedné stránky a není to totéž jako **Hotovo**. Přehled rozdílů je níže.

## 1. Uvítání a jazyk

Na **Vítejte v GlucoBite** vyberte češtinu, angličtinu nebo slovenštinu a stiskněte **Další**. Zvolený jazyk se ukládá už při změně. Úvodní výběr podle jazyka telefonu a načtení dříve uloženého jazyka jsou samostatné kroky; pozdější načtení může dosavadní zobrazení ještě změnit.

## 2. Cíle glykémie, jednotky a trendové prahy

Vyberte **mmol/L** nebo **mg/dL** a nastavte dolní a horní mez cílového rozmezí. Používejte své osobně určené hodnoty. Předvyplněná čísla a rozsah posuvníků jsou nastavení programu; sama nepotvrzují vhodný léčebný cíl.

| Volba | Dostupný rozsah posuvníku | Co znamená |
|---|---|---|
| Dolní mez | 2–5 mmol/L nebo 36–90 mg/dL | Dolní mez osobního cílového rozmezí |
| Horní mez | 6–15 mmol/L nebo 108–270 mg/dL | Horní mez osobního cílového rozmezí |
| Upozornit při stoupání na | Číselně 4–12 | Práh hodnoty pro trendové upozornění, nikoli rychlost změny |
| Upozornit při klesání na | Číselně 2,5–6 | Práh hodnoty pro trendové upozornění, nikoli rychlost změny |

Změna jednotky převádí cílové meze. Místní a serverové ukládání těchto mezí používá mmol/L; zaokrouhlení může část přesnosti ztratit. Přepnutí jednotky není obnovení výchozích cílů. Barevný **Náhled cílového rozsahu** pouze ilustruje zvolené meze, nepočítá podíl skutečných měření v cíli.

**Omezení této starší obrazovky při mg/dL:** oba trendové posuvníky nadále pracují s čísly v mmol/L, ale text připojuje zvolenou jednotku mg/dL. Nevykládejte proto jejich číselný údaj jako správně převedený práh v mg/dL. Před spoléháním na trendové upozornění ověřte prahy v [Nastavení upozornění](upozorneni.md). Toto konkrétní omezení není přeneseno na V2, jehož trendový krok má vlastní převod.

Předchozí místní cíle může při otevření nahradit platný pár načtený z profilu na serveru. Chyba načtení profilu automaticky neznamená, že je místní nastavení neplatné; cíle přesto zkontrolujte. Tato stránka nemá úplnou odbornou kontrolu osobních mezí.

## 3. Inzulínové pero

Vyberte **NovoPen 6**, **NovoPen Echo Plus** nebo **Nemám pero / ruční zadávání**. Výběr se uloží jako typ pera. Sám nenačte dávky, nepřiřadí inzulin konkrétnímu peru a není zkouškou NFC. Po dokončení postupujte podle [návodu k inzulinu a perům](inzulin-a-pera.md).

Echo Plus je v této nabídce volitelný. Doprovodný text aplikace varuje před čtením pera v nevhodném stavu. Omezené ověření podpory Echo Plus uvádělo jen APK 1.48.1+65 a starší; v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) zní popis volby **NFC chytré pero s pamětí dávek (krok 0,5 U)**. Samotná dostupná volba není důkaz stejného rozsahu praktického ověření všech per. **Nemám pero** nemaže dříve zaznamenané dávky.

## 4. CGM senzor

V této starší nabídce lze vybrat **FreeStyle Libre2Plus** s popisem **Libre přes LibreLinkUp (potřebuje internet)** nebo **Nemám senzor**. Libre 3 a Dexcom G7 jsou v této konkrétní obrazovce zobrazené jako nepřístupné možnosti s informací **Brzy k dispozici**. Stav této nabídky nepopisuje všechny integrace současné aplikace; připojení Dexcomu má [samostatný postup](dexcom.md).

Volba senzoru je uložený záměr, nikoli přihlášení ke službě. **Nemám senzor** sama neodpojí dřívější připojení, nezastaví jeho načítání a nemaže glykémie. Odpojení proveďte na stránce příslušné služby. Pokud byl dříve uložen jiný typ, nemusí mu zde odpovídat označená dostupná položka.

## 5. LibreLinkUp připojení

Tento krok se zobrazí také po volbě **Nemám senzor**. Můžete pokračovat bez přihlášení; znamená to odložení připojení, nikoli jeho úspěch.

1. Do **LibreLinkUp email** a **LibreLinkUp heslo** zadejte přihlašovací údaje příslušné služby. Jde o přihlášení LibreLinkUp, ne o heslo účtu GlucoBite. Výchozí heslo se z úložiště do formuláře nenačítá.
2. Stiskněte **Přihlásit se k LibreLinkUp**. Během požadavku se zobrazuje **Přihlašuji...** a toto tlačítko je nepřístupné.
3. Pokud služba vyžaduje osobu, otevře se **Koho má GlucoBite sledovat?**. Vyberte správnou osobu a stiskněte **Sledovat**. **Zrušit** ukončí tento výběr bez vybrané osoby; neznamená úspěšné připojení. Při zprávě **Zvolený člověk v účtu není — vyberte znovu.** zkontrolujte dostupnou osobu znovu.
4. Po stavu **Přihlášen** zkontrolujte na [stránce senzoru](senzory.md) skutečný zdroj, sledovanou osobu a čas měření. Přihlášen sám nepotvrzuje úplnou historii, serverovou zálohu ani alarmy.

Prázdný e-mail nebo heslo login zastaví. Tato starší obrazovka ale nemá úplnou kontrolu formátu e-mailu a automaticky neodstraňuje okolní mezery. Při běžném neúspěchu může přesto uložit zadaný e-mail a heslo; chybová zpráva neznamená, že nic uloženo nebylo. Výběr **Zrušit**, nevyřešený výběr osoby a změna účtu mají odlišné předčasné návraty.

Pokud se během čekání změní účet nebo novější připojení předběhne starší, může se zobrazit **Mezitím se změnil účet — připojte senzor znovu.** Ověřte přihlášený účet a připojte se znovu. Po jiné chybě zkontrolujte připojení a poslední hodnotu; tlačítko nepovažujte za potvrzení přijetí historie.

E-mail se do pole kopíruje pouze při prvním sestavení jeho obsahu. Pozdější načtení uložených údajů se v poli nemusí automaticky projevit. Opravte viditelný údaj před přihlášením. O vztahu Libre účtu, sdílení a LibreLinkUp čtěte [návod senzoru](senzory.md); text tipu v aplikaci není kontrolou nastavení externího účtu.

## 6. Hotovo, přeskočení a návrat po chybě

Závěrečná stránka už před stiskem tlačítka ukazuje **Vše je nastaveno!** a **Tato nastavení můžete kdykoli změnit.** Jde o stálý text stránky. Teprve **Hotovo** zahájí dokončení. Během ukládání je jeho tlačítko nepřístupné.

| Výsledek | Hotovo | Přeskočit |
|---|---|---|
| Záznam o dokončení | Zapisuje se před dalšími místními kroky | Zapisuje se také |
| Průběžně změněné volby | Zůstávají | Zůstávají |
| Nastavení jednotlivých typů upozornění | Zapíná sedm typů a nastavuje část prahů | Tuto část neprovádí |
| Cíle v profilu na serveru | Po místní části zahájí samostatný požadavek, na jeho výsledek nečeká | Tento požadavek přímo nezahájí |
| Aktualizace stavu upozornění na serveru | Zahájí samostatně | Tuto část neprovádí |
| Navazující synchronizace UI | Zahájí se při odchodu bez čekání na výsledek | Zahájí se také bez čekání |

Dokončení nastavuje příznaky nízké/vysoké glykémie, stoupání/klesání, rychlého růstu/poklesu a ztráty signálu. Již přítomné prahy rychlosti a prodlevy ponechává, chybějící doplňuje programovými defaulty. Zároveň přepíše některé prahy podle právě načteného stavu. Tato operace sama nezapíná hlavní přepínač upozornění ani sledování na pozadí a neuděluje systémové oprávnění oznámení. Ověřte proto [všechna nastavení upozornění](upozorneni.md) a oprávnění telefonu.

Záznam dokončení se ukládá dříve než část dalších místních změn. Při pozdější chybě tak může další otevření aplikace průvodce přeskočit, i když celá operace nedoběhla. Chybí společný návrat všech zápisů do původního stavu. V takové situaci ověřte cíle, prahy, typ senzoru a připojení samostatně; je-li třeba, spusťte průvodce znovu z Nastavení. Neopakujte slepě přihlášení nebo změnu účtu bez kontroly viditelné identity.

Po přechodu na Přehled kontrolujte čas a zdroj hodnoty, skutečné připojení a uložené osobní cíle. Samotný přechod neprokazuje dokončení serverového požadavku nebo synchronizace. Tento popis je kontrolou implementace; skutečný průchod, doručení upozornění a chování konkrétního telefonu zde nebyly nově vykonány.

[Podrobná reference stránky](../reference/mobile/pruvodce-starsi-stranka.md) · [Sdílená ukládací vrstva](../reference/mobile/pruvodce-sdileny-cubit.md)
