# Zapnutí darování: celý průvodce

[Darování dat pro výzkum](darovani-dat.md) · [Technický tok](../technika/darovani-pruvodce-kontakt-cyklus.md) · [Souhlasy](souhlasy.md)

Průvodce umožňuje dobrovolně zapnout darování vlastních zdravotních dat pro výzkum GlucoBite. Je určen dospělému člověku. Má sedm kroků: účel a příjemce, výběr dat, frekvence, náhled, souhlas, odvolací kód a Hotovo. Odmítnutí darování neomezuje výpočet dávky ani upozornění na glykémii.

Návod vychází ze současného kódu a serverových návazností. Skutečné provedení na telefonu, zapnutí vašeho účtu ani nastavení vašeho serveru tím nejsou ověřeny. Když darování není dostupné, stránka vysvětlí důvod; podrobný průchod zde zůstává použitelný pro porozumění připravené funkci.

## Otevření a bezpečný začátek

1. V **Menu** v části **Záznamy & data** otevřete **Darovat data pro výzkum**. Stejná položka je i v **Nastavení** v části **Soukromí** a stejná stavová stránka je dostupná přes **Souhlasy a soukromí dat**. Řádek v Menu přibyl úpravou z 13. 11. 2026, kterou obsahuje i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71); starší sestavení aplikace, včetně APK 1.46.0+60, ho ještě nemají.
2. Na stránce Darování počkejte na načtení stavu. Pokud funkce není dostupná, přečtěte důvod a postup ve [stavovém návodu](darovani-dat.md#jak-číst-stav-a-nedostupnost).
3. Je-li nabídnuté **Zapnout darování**, otevřete jím průvodce **Darovat data**. Při chybě jeho vlastního načtení lze použít **Zkusit znovu**.
4. Před pokračováním se ujistěte, že pracujete ve správném účtu. Během zapínání nepřepínejte účet; jednotlivé zápisy a uchování kódu mohou doběhnout v různých okamžicích.

Pouhé otevření průvodce souhlas neuděluje. V prvních krocích můžete použít Zpět nebo odejít. Po zapnutí se návrat chová jinak: z posledních dvou kroků zavírá průvodce a nevrací k dřívějšímu znění souhlasu. Po úpravě z 13. 11. 2026 se v průvodci plovoucí tlačítko **+** neukazuje, takže nezakrývá tlačítka kroků; spodní lišta záložek zůstává. Starší sestavení, včetně APK 1.46.0+60, ho ještě ukazují.

## 1. Proč a komu

Přečtěte vysvětlení výzkumu a upozornění na soukromí. Zdravotní průběhy jsou pseudonymizované, ale nejsou anonymní. Časový posun a jiná označení nezaručují, že vás nikdo ve spojení s dalšími údaji neurčí.

Základní rozsah zahrnuje také **názvy jídel včetně vlastních názvů tak, jak je zapisujete**. Pokud do názvu vložíte jméno, místo nebo jiné osobní údaje, mohou se tím dostat i do daru. Volné poznámky a fotografie mají jiné zacházení; upozornění na názvy jídel nepřeskakujte.

U příjemce zkontrolujte jméno a otisk klíče. Zobrazený otisk můžete porovnat s důvěryhodným zveřejněným údajem projektu. Samotný název není ověření důvěryhodnosti. Výrazné varování o přepsaném příjemci znamená, že server uvádí jiné nastavení; pokračujte jen při porozumění této změně.

Text může vysvětlovat automatické předání do přijímací schránky, pokud ji server skutečně má nastavenou. Jde o podmíněnou cestu. Zobrazení tohoto popisu neprokazuje odeslání, vyzvednutí ani zařazení konkrétního balíčku do výzkumu. [Rozlišení kroků předání](../technika/darovani-prijimaci-schranka.md).

Tlačítkem **Pokračovat** přejdete k výběru. Tím ještě nezapínáte darování.

## 2. Co darovat

Základ tvoří glykémie ze senzoru, dávky inzulinu, jídla se sacharidy a názvy, záchranné sacharidy, nastavení léčby a výměny senzoru. Základní přepínače jsou uzamčené na zapnuto. Když tento rozsah předat nechcete, darování nezapínejte.

Další kategorie dodává server. Současný katalog rozlišuje tuky/bílkoviny/vlákninu/energii, návrhy dávky a vaše rozhodnutí, uložený aktivní inzulin, upozornění a výsledek, Garmin, Ouru, Health Connect, tělesné údaje a cyklus. U nového výběru jsou známé volitelné kategorie vypnuté. U dříve uložených voleb se může obnovit vaše předchozí zapnutí; cyklus má zvláštní pravidlo níže. Ikony a popisky upozorňují na deklarované riziko rozpoznání člověka. „Zatím žádná data“ je informace o současném obsahu, nikoli zákaz samotného přepínače.

Do daru mohou patřit také základní údaje z profilu, například věkové pásmo, pásmo délky diabetu a pohlaví. Tělesné údaje a cyklus mají samostatné kategorie podle současného serverového katalogu. Přesný rozsah rozhoduje server a načtené znění souhlasu; jeho vysvětlení není ověřením vyplněnosti vašeho profilu. [Serverový tok](../technika/darovani-dat-backend.md).

### Těhotenství a menstruační cyklus

Plánovaný snímek `MEDIA-DONATION-CYCLE-CONSENT` zachytí tento krok se syntetickými údaji. Snímek není pořízený; postup lze projít i bez obrázku.

Kategorie cyklu se ukáže jen tehdy, když aplikace načetla její samostatné znění souhlasu. Při novém otevření průvodce začíná vypnutá, i když byla v dřívějším výběru zapnutá.

1. Zapněte přepínač této kategorie. Otevře se stránka **Souhlas: těhotenství a menstruační cyklus**.
2. Přečtěte celý předaný nadpis a text.
3. Chcete-li pokračovat, zaškrtněte samostatné potvrzení a zvolte **Souhlasím a zapnout**. Bez zaškrtnutí je tlačítko nedostupné.
4. Návrat přes **Zpět** nebo systémový odchod kategorii tímto pokusem nezapne. Když text chybí, uvidíte vysvětlení a potvrzení zůstane zakázané.

Současný backend tuto kategorii naplňuje uloženým stavem těhotenství; menstruační data zatím nesbírá. Název obrazovky a souhlasu proto nepotvrzuje existenci takových záznamů.

Tato podstránka potvrzuje výběr místně. Serverový samostatný souhlas se zapisuje až při závěrečném zapnutí darování. Samostatná stránka text sama znovu nenačítá; při problému se vraťte a řešte načtení textů v průvodci. Chybějící přepínač sám neprokazuje, že na serveru nemáte žádná historická data cyklu.

Plánovaný snímek `MEDIA-DONATION-CYCLE-NO-TEXT` ukáže chybějící text pouze v odděleném syntetickém scénáři. Běžný katalog v takovém případě cyklus skrývá; snímek zatím nebyl pořízen.

### Dobrovolný kontakt

Plánovaný snímek `MEDIA-DONATION-WIZARD-CONTACT-VALIDATION` zachytí tento krok se syntetickými údaji. Snímek není pořízený; postup lze projít i bez obrázku.

Pokud server tuto volbu podporuje, můžete zapnout **Připojit můj e-mail, abyste mě mohli kontaktovat**. U nových voleb je vypnutá; dříve uložená hodnota se obnovuje. Aplikace upozorní, že připojení adresy zásadně mění možnost spojit balíček s konkrétním člověkem.

Po zapnutí se objeví pole **E-mail**. Prázdná nebo místně nesprávně zapsaná adresa ukáže **Zadejte platný e-mail** a nepovolí pokračování z tohoto kroku. Kontrola ověřuje pouze tvar adresy. Neověřuje její doručitelnost a nezaručuje, že projde přísnější serverovou kontrolou délky.

### Dobrovolné označení domácnosti

Volba **Označit, že jsme jedna domácnost (bez jmen)** dovoluje připojit společné náhodné označení balíčkům na témže serveru. Umožňuje jejich propojení; absence jmen sama není zárukou anonymity. Volbu zapínejte jen tehdy, pokud její význam chcete přijmout. Starší server může některou nebo obě nové volby skrýt.

**Pozor při vypínání dříve uložených voleb:** když v průvodci vypnete kontakt i domácnost současně, současná implementace nemusí jejich vypnutí odeslat. Nespoléhejte proto pouze na místní přepínače a následné Hotovo. Po zapnutí zkontrolujte serverový stav a v editoru **Změnit kategorie a interval** obě volby výslovně uložte. Editor odesílá také známé hodnoty false. Již předané balíčky nebo adresy u příjemce tím zpětně nemizí.

## 3. Jak často

Tento krok nyní zobrazuje vysvětlení denní přípravy a podmíněného automatického odesílání. **V průvodci již není volič Denně/Týdně/Měsíčně.**

Skutečný použitý interval však závisí na načteném nastavení:

| Načtený údaj | Co průvodce odešle při zapnutí |
|---|---|
| Platně uložené 1, 7 nebo 30 dnů | Zachová tuto hodnotu. |
| Údaj chybí nebo je nepodporovaný | Použije nový výchozí 1 den. |

Věta o denním režimu tedy sama nemění dříve uložených 7 nebo 30 dnů. Samostatný editor nastavení stále volbu intervalu má. Přípravu řídí server, nikoli přesný časovač telefonu; další předpokládaný termín se zobrazuje zvlášť.

Příslib „vždy jen nová data od minula“ na obrazovce čtěte s mezemi exportu. Některé proudy mají překryvy a znovu čtená okna, takže se položky mohou úmyslně opakovat. [Čtení a příprava balíčků](../technika/darovani-dat-balicky.md).

## 4. Náhled

Po vstupu počkejte na dokončení přípravy. Zobrazí se počty, posunuté období, upozornění na základní profilové údaje, názvy jídel a serverový seznam odstraněných údajů. Rozbalte **Přesný obsah ukázky**, chcete-li číst vrácený text.

Počty nad ukázkou nejsou počet řádků malé ukázky. Serverový vzorek vychází z krátkého časového okna a používá dočasný posun; nejde o přesný obsah všech budoucích darů. Prázdné počty mají vlastní vysvětlení. Pokud se náhled nepodaří, přečtěte důvod a použijte **Zkusit znovu**.

Mobil nepovolí další krok během načítání ani bez vráceného modelu. Neověřuje ovšem úplnost každého jeho pole. Když údaje nedávají smysl nebo rozsahu nerozumíte, vraťte se a výběr prověřte před udělením souhlasu.

## 5. Souhlas

Přečtěte skutečně načtený nadpis i celý základní souhlas ze serveru. Jazyk tohoto textu se může lišit od jazyka ovládání. Odkaz **Dokumenty k darování** otevírá související dokumenty k darování; nenahrazuje právě zobrazené znění. Ve starších sestaveních, včetně APK 1.46.0+60, má odkaz ještě dovětek „(NÁVRH)“. Samotný nadpis souhlasu posílá server: backend 1.55.1 (nasazený 12.–16. 11. 2026) ho měl s dovětkem „(NÁVRH)“; backendy nasazené od 16. 11. 2026, včetně backendu 1.56.11 nasazeného 8. 12. 2026, ho posílají bez něj. [Dokumenty a stav](darovani-stav-a-dokumenty.md).

Když text nebo jeho verze chybí, aplikace vysvětlí problém a nepovolí zapnutí. Zvolte **Zkusit znovu**; chybějící právní text nenahrazujte odhadem.

Samostatně zaškrtněte **Souhlasím s textem výše** a **Je mi 18 let nebo víc a daruji jen svá vlastní data**. Potom použijte **Souhlasím a zapnout darování**. Při zvolené kategorii cyklu aplikace navíc zapisuje její samostatný souhlas. Místní checkbox dospělosti není kontrola dokladu ani ověření skutečného věku.

Operace má několik částí: základní souhlas, případný souhlas cyklu, zapnutí, pokus o uložení kódu a případné uložení kontaktu/domácnosti. Chyba pozdější části automaticky nevrací dřívější úspěch. Pokud se zobrazí chyba nebo se průběh přeruší, zkontrolujte zvlášť stránku Darování a Souhlasy. Nepředpokládejte, že se neuložilo vůbec nic.

## 6. Odvolací kód

Kód umožňuje příjemci rozpoznat vaše odvolání. Server jej běžně ukazuje jednorázově. Mobil se jej po zapnutí automaticky pokusí uložit do zabezpečeného úložiště telefonu.

Zkontrolujte výsledek karty. Pokud ukládání selže, použijte **Uložit do telefonu** jako nový pokus a uchovejte si další vhodnou kopii. **Kopírovat** a **Sdílet** pracují s textem samotného kódu; vyberte důvěryhodné místo a příjemce. Návrat ze systémové nabídky sám nepotvrzuje skutečné uchování.

**Před Pokračovat se přesvědčte, že kód máte.** Toto tlačítko jeho viditelnou kopii skryje a přejde na Hotovo i při neúspěšném uložení, bez dalšího dotazu. Zpět může naopak varovat podle výsledku prvního automatického pokusu; po úspěšném ručním opakování může být toto varování zastaralé. Rozhodujte podle skutečného výsledku karty a své uchované kopie.

Věta, že kód byl ukázán dříve, znamená, že se znovu nevydá tímto běžným průchodem. Ztracená odpověď serveru nemusí jít opakováním napravit. Při ztrátě serveru jsou důležité vaše vlastní kopie. Skrytí kódu na obrazovce nepředstavuje fyzický výmaz všech kopií v paměti ani revokaci.

## 7. Hotovo

Stránka připomene zapnutí a může uvést přibližný další termín. Pokud selhalo následné uložení kontaktu nebo domácnosti, uvidíte zvláštní zprávu, že **darování je zapnuté, ale volby se nepodařilo uložit**. Zkontrolujte je v editoru a uložte znovu. Jestli odejdete už z kódového kroku, tuto pozdější větu nemusíte vidět.

**Zavřít** vrátí přehled, který znovu načte stav. **Vytvořit balíček hned** požádá server o přípravu; po přijaté odpovědi se průvodce zavře a ukáže zprávu o přípravě. Ta nepotvrzuje hotový soubor, přijetí do schránky ani vyzvednutí výzkumníkem. Výsledek ověřujte na stavové stránce. Při chybě zůstane vysvětlení na Hotovo.

Zavření průvodce již udělené souhlasy ani zapnutí neruší. Pro přerušení, změnu voleb a odvolání použijte odpovídající postup v [hlavním návodu darování](darovani-dat.md).

## Když některý krok nejde

| Situace | Další postup |
|---|---|
| Darování není dostupné | Přečtěte důvod. Chybějící příjemce, šifrování nebo nastavení řeší správce. |
| Kontakt/domácnost se nezobrazují | Server může pole neznat. Skrytí není potvrzení vymazání starších voleb. |
| Cyklus se nezobrazuje | Není načten samostatný text jeho účelu; nezapínejte jej náhradním přepínačem. |
| Potvrzení cyklu je šedé | Vyžaduje dostupný text a vlastní zaškrtnutí. |
| Pokračovat z výběru je šedé | Ověřte alespoň jednu kategorii a při kontaktu správně zapsaný e-mail. |
| Náhled chybí | Počkejte, případně použijte Zkusit znovu. |
| Základní zapnutí je šedé | Je nutný načtený text/verze, obě potvrzení a dostupná funkce. |
| Zapnutí skončilo chybou | Ověřte Darování i Souhlasy; předchozí část mohla uspět. |
| Kód se neuložil | Zkuste samostatné uložení a před pokračováním uchovejte kopii. |
| Hotovo hlásí chybu voleb | Darování mohlo být zapnuté; zkontrolujte a uložte volby přes editor. |

[Hlavní návod](darovani-dat.md) · [Reference průvodce](../reference/mobile/darovani-dat-pruvodce.md) · [Reference kontaktu a cyklu](../reference/mobile/darovani-kontakt-a-cyklus.md)
