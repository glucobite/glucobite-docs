# Připojit senzor a zvolit hodinky při prvním nastavení

[První nastavení](prvni-spusteni.md) · [Zdroje glykémie](senzory.md) · [Zdraví a hodinky](zdravi-a-zdroje.md) · [Jak průvodce ukládá](../technika/pruvodce-senzory-a-nositelnosti.md)

Tento postup doplňuje první nastavení V2. Vysvětluje připojení senzoru a pozdější otázku **Máte hodinky nebo prsten?**. Přihlášení ke cloudové službě senzoru, přijetí glykémie a zaškrtnutí hodinek jsou samostatné výsledky. Po dokončení je zkontrolujte zvlášť.

Platnost: současné zdroje ověřené 25. 10. 2026, přihlášený uživatel mobilu a sestava s průvodcem V2. Průchod telefonem čeká. Vlastník: mobilní průvodce; [evidence vydání](../zmeny/vydani.md).

## Než začnete

Pro první nastavení se přihlaste do svého účtu GlucoBite. Pro LibreLinkUp nebo Dexcom Share připravte přístup ke zvolené cloudové službě senzoru a internet. Účet této služby je odlišný od účtu GlucoBite; Syai má [samostatný postup](syai.md). Hlavní upozornění ponechte v aplikaci senzoru; dokončený průvodce sám neověřuje doručování alarmů telefonu. Podrobnou přípravu účtů popisují [LibreLinkUp](libre-pripojeni.md) a [Dexcom](dexcom.md).

Při opakovaném spuštění se část hodnot může předvyplnit z místních a serverových nastavení. Heslo Libre formulář do textového pole sám nepředvyplňuje. Kontrolujte proto skutečně viditelné údaje. Změna kroku nepředstavuje automatické odpojení nebo odvolání již uděleného souhlasu.

## Vybrat zdroj glykémie

1. V kroku **Odkud berete glykémii?** zvolte **FreeStyle Libre** (platí pro každý Libre sdílený přes LibreLinkUp; APK 1.48.1+65 a starší tu měla **FreeStyle Libre 2 Plus**), **Dexcom**, **Syai** nebo **Zatím nemám / nastavím později** podle toho, co budete používat. Syai má [vlastní postup zapnutí a sdílení](syai.md); samotná volba názvu příjem ještě nezapíná.
2. Zvolte **Další**. Následuje **Připojení senzoru**, jehož obsah se přizpůsobí volbě. Samotná volba názvu ještě senzor nepřipojila.
3. Pokud jste připojení odložili, přečtěte informaci o pozdějším nastavení a pokračujte přes **Další**. Připojení později doplníte v nabídce senzorů. Nevytváří se tím nové měření.

## Souhlas před cloudovým připojením

1. Počkejte na načtení **Souhlasu s propojením senzoru**. Již udělený souhlas může rovnou zpřístupnit připojovací ovládání.
2. Pokud je nabídnuto udělení, otevřete **Celé znění souhlasu** a přečtěte text dodaný serverem. Podle skutečného textu se rozhodněte.
3. Chcete-li souhlas udělit, klepněte na **Souhlasím s propojením se službami třetích stran**. Tato akce souhlas rovnou odesílá; není zde další samostatné tlačítko Uložit. Během čekání je checkbox nedostupný.
4. Po úspěchu se objeví **Souhlas s propojením je udělený — senzor můžete připojit.** a samotné připojovací ovládání.

Při chybě načtení použijte **Zkusit znovu**. Při chybě udělení zkontrolujte internet a zkuste souhlas znovu. Chcete-li se rozhodnout později, můžete pokračovat přes **Další**; chybějící připojení tím není dokončeno. Odvolání souhlasu má vlastní postup v [souhlasech a datech](ucet-a-data.md), tento checkbox neslouží jako odvolávací přepínač.

Tato karta řídí připojovací ovládání uvnitř průvodce. Nevypíná sama všechny již existující přenosy či alarmy. Karta dostupné glykémie je zobrazena samostatně i mimo toto ovládání.

## LibreLinkUp

1. Po zpřístupnění formuláře vyplňte **E-mail** a **Heslo** účtu LibreLinkUp podle [připojovacího návodu](libre-pripojeni.md). Obrazovka upozorňuje na odlišný e-mail sdílecího účtu; nepoužívejte syntetické příklady dokumentace jako skutečné přístupy.
2. Klepněte jednou na **Přihlásit k LibreLinkUp** a vyčkejte. Tlačítko při přihlašování ukazuje čekání; textová pole zůstávají upravitelná. Změna pole uprostřed čekání nemusí změnit již zahájený pokus.
3. Nabídne-li se výběr sledované osoby, vyberte správného člověka podle společného dialogu. Zrušení výběru nepotvrzuje připojení žádné nové osoby.
4. Po zprávě **LibreLinkUp je připojený ✓** ještě ověřte hodnotu a její čas. Přihlášení a stažení nebo uložení historie mohou skončit v odlišnou chvíli.

Prázdná pole vyvolají **Vyplňte e-mail i heslo — bez nich se přihlásit nedá.** U běžné chyby ověřte údaje a internet. Hláška **Mezitím se změnil účet — připojte senzor znovu.** vyžaduje ověřit přihlášeného uživatele GlucoBite a opakovat připojení pod správným účtem. Během pokusu účet nepřepínejte. Po nejistém výsledku zkontrolujte stav v detailu senzoru; obecná chyba sama neznamená, že se žádné údaje neuložily.

## Dexcom

1. Po souhlasu se přímo v průvodci objeví stejná připojovací karta jako v detailu Dexcomu. Není potřeba odcházet z prvního nastavení na jinou stránku.
2. Zvolte **Připojit Dexcom**, doplňte uživatelské jméno, heslo a správný region svého účtu. Přečtěte nápovědu v dialogu.
3. Pokračujte přes **Připojit** a vyčkejte. Úplný postup, význam Account ID, chyby a zrušení dialogu popisuje [návod Dexcomu](dexcom.md#připojit-účet).
4. Po návratu ověřte stav karty a čas dostupné glykémie. Samotné zavření připojovacího dialogu nepotvrzuje doručení nového měření ani funkčnost všech cest přenosu.

## Co říká karta první hodnoty

**Čekáme na první hodnotu ze senzoru…** znamená, že karta zatím nepřijala použitelný údaj. Věta o obvyklých pěti minutách je text obrazovky, nikoli zaručená dodací lhůta. Můžete pokračovat přes **Další**.

**Vidíme vás: …** ukazuje první dostupný přijatý vzorek a **naměřeno v …** jeho místní čas. Výchozí čtení vybírá nejnovější dostupný údaj ze služeb Dexcom, LibreLinkUp a místní databáze; běžné nulové či záporné hodnoty a vzorek starší než 30 minut odmítá. Nemusí tedy pocházet z právě připojované větve. Po prvním přijetí se tato karta přestane pravidelně obnovovat. Její zobrazený čas při dalším čekání stárne. Karta je v současné implementaci v Libre a Dexcom větvi; Syai má samostatnou zapínací kartu. Již rozběhnuté čtení může později původní číslo ještě změnit, i když pravidelný časovač skončil. Podrobnosti výběru a čekání popisuje [technický výklad první hodnoty](../technika/pruvodce-cgm-volba-a-prvni-hodnota.md).

Číslo nepovažujte za samostatné potvrzení aktuálního spojení nebo alarmů. Správný čas telefonu je důležitý; tato jednoduchá karta nemá horní odmítnutí času v budoucnosti. Pro průběžnou kontrolu použijte přehled a detail zvoleného senzoru. V průvodci jsou jednotky podle vašeho nastavení; mg/dL se zobrazí jako celé číslo, mmol/L na jednu desetinu.

## Máte hodinky nebo prsten?

1. V pozdější nepovinné části otevřete **Máte hodinky nebo prsten?**. Vyčkejte na úvodní předvyplnění. Nabídka může zatím obsahovat záložní seznam; následně se doplní podle serveru.
2. Zaškrtněte zdroje, které používáte. Obvykle jsou nabízeny **Garmin**, **Oura** a na Androidu **Health Connect**. Server může nabídnout i další řádek; jeho název přebírá aplikace ze serveru.
3. Pokud nic z nabídky nepoužíváte, zvolte **Nic z toho**. Pouhé ponechání nedotčených prázdných checkboxů není stejné rozhodnutí.
4. Volba se po krátkém odkladu průběžně odesílá. Není zde tlačítko Uložit. Během malého ukazatele ukládání můžete dál vybírat; po skončení vždy zkontrolujte, zda se neobjevila chyba.
5. Připojení zařízení a oprávnění dokončete samostatně v **Menu → Zdraví & wearables** podle [návodu zdrojů](zdravi-a-zdroje.md). Toto zaškrtnutí neposkytuje Health Connect oprávnění ani nepřihlásí Oura či nespáruje Garmin.

**Zkontrolujte všechny zobrazené řádky.** Pokud už byl výchozí stav načtený, změna jedné volby může odeslat „nepoužívám“ také u jiného prázdného řádku, ke kterému jste se dosud nevyjádřili. Když výchozí stav známý není, krok zpravidla posílá jen řádky, kterých jste se dotkli; **Nic z toho** se vztahuje na celou nynější nabídku. Po nejistém výsledku ověřte volby v **Moje zdroje dat**.

Dřívější **Dočasně nehlídat** se ukazuje jako zaškrtnuté: zařízení používáte, ale máte pro něj dočasně pozastavené hlídání. Průvodce tuto pauzu při prostém ponechání zaškrtnutí zachovává. K cílenému zapnutí hlídání použijte správu zdrojů. Odškrtnutí a opětovné zaškrtnutí v různou chvíli může mít odlišný výsledek podle toho, zda mezitím proběhlo uložení; neslouží jako spolehlivý ovladač pauzy.

Při zprávě **Volbu se nepodařilo uložit, ale můžete pokračovat…** zůstává místní výběr viditelný, ale nelze jej pokládat za potvrzený serverový stav. Pokračovat můžete; po obnovení připojení otevřete **Moje zdroje dat** ve správě zdraví a volbu zkontrolujte nebo opravte. Tento krok nemá vlastní trvalou frontu, která by zaručila pozdější odeslání bez další akce.

## Přeskočení, zpět a dokončení

- Pokud jste se nabídky nositelností nedotkli, **Přeskočit** přejde dál bez nového odeslání z této akce.
- Po klikání již některá volba mohla odejít na server. **Přeskočit** ruší ještě čekající odklad, ale nevrací dřívější zápis ani nezastavuje právě probíhající ukládání. Nejde o zrušení všech změn.
- **Zpět** vrací krok a **Další** pokračuje. Neodvolávají už udělený souhlas ani neodpojují senzor. Navigace nečeká na potvrzení všech změn nositelností.
- V nepovinné části můžete použít **Dokončit teď**, v posledním kroku **Hotovo**. To potvrzuje dokončení průvodce, nikoli úspěch každé integrace nebo všech serverových zápisů.

Po dokončení zkontrolujte na Přehledu zdroj a čas měření. V **Moje zdroje dat** zkontrolujte záměry nositelností a v jejich samostatných připojovacích částech skutečné spojení. Při potřebě opravy použijte [LibreLinkUp](libre-pripojeni.md), [Dexcom](dexcom.md), [Garmin](garmin-parovani.md), [Oura](oura.md) nebo [Health Connect](health-connect.md).

## Když se obrazovka a výsledek liší

| Co vidíte | Co ověřit a jak pokračovat |
|---|---|
| Souhlas nejde načíst | Internet, poté Zkusit znovu; bez připojení můžete průvodcem pokračovat. |
| Souhlas se nepodařilo uložit | Vyčkejte na skončení indikace a opakujte podle zobrazené chyby; neberte čekání za úspěch. |
| Login selhal nebo byl zrušen výběr osoby | Ověřte správný účet a člověka; opravte přístup v příslušné větvi. |
| Hodnota je viditelná, ale má starý čas | Karta se po prvním vzorku sama zastaví; ověřte nový stav mimo průvodce. |
| Hodinky jsou zaškrtnuté, ale nemají data | Zaškrtnutí je záměr. Samostatně ověřte připojení a oprávnění v Menu → Zdraví & wearables. |
| Po chybě či rychlém odchodu nevíte, co se uložilo | Znovu načtěte Moje zdroje dat a ověřte skutečný stav před další opravou. |

Text byl zkontrolován proti kódu a českým překladům. Připojení skutečného senzoru, průchod zařízeními, screenshoty, zvětšené písmo a ověření alarmů tímto zpracováním neproběhly.
