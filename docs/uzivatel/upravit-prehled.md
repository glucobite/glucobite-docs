# Upravit pořadí a obsah Přehledu

[Uživatelská příručka](README.md) · [Význam hodnot Přehledu](prehled.md) · [Obnova karet](prehled-obnova-a-karty.md) · [Technický výklad](../technika/prehled-rozlozeni.md)

Obrazovka **Upravit přehled** mění pořadí karet, jejich běžnou viditelnost a čtyři veličiny v mobilní kartě Garminu. Měníte tím své uspořádání obrazovky. Zdravotní záznamy zůstávají dostupné v příslušných částech aplikace.

## Otevření stejného editoru

Na Přehledu klepněte v horní liště na ikonu úprav. Stejné místo otevřete přes **Nastavení → Upravit přehled**, dlouhým podržením dostupné karty Garminu nebo přes odkaz **Skryté karty: … · Upravit** dole na Přehledu. Poslední odkaz se ukáže, jen pokud je alespoň jedna karta označena jako skrytá. Dlouhé podržení Garminu je dostupné tehdy, když se tato karta skutečně zobrazuje.

Editor nemá samostatné tlačítko **Uložit**. Každá změna se projeví hned v paměti aplikace a současně se ji telefon pokusí místně uložit. Po dokončení úprav se vraťte obvyklou navigací zpět. Návrat ze stránky sám nepotvrzuje dokončení všech zápisů.

Při prvním načítání editor může krátce ukázat výchozí nebo dosavadní rozložení. Vyčkejte na jeho ustálení před úpravou druhé části nastavení. Současná implementace nemá samostatný ukazatel, který by potvrzoval úspěšné načtení a uložení obou částí. Pokud místní uložení selže, změna může platit pouze do restartu a editor neukáže zvláštní chybový dialog.

## Změna pořadí a skrytí

V části **Karty — pořadí změníte tažením za ☰** uchopte značku **☰** u vybrané karty a přetáhněte ji nahoru nebo dolů. Přepínačem vpravo kartu zobrazíte nebo označíte jako skrytou. U vypnuté karty zůstává v editoru její název a označení **Skryto**; nastavení lze kdykoli vrátit.

Výchozí pořadí je následující:

1. Aktivní inzulín (IOB).
2. Inzulín v náplni pera.
3. Životnost senzoru.
4. Docházející zásoby.
5. Hodinky Garmin.
6. Oura — připravenost.
7. Ranní zátěž.
8. Čas v cílovém rozmezí (TIR).
9. Příští kontrola u lékaře.
10. Poslední záznamy.

Zapnutý přepínač znamená, že jste kartu sami neskryli. Její skutečné zobrazení dále závisí na příslušných datech, připojení a dalších podmínkách: například karta kontroly bez termínu nebo Garmin bez dostupných dat nemusí být vidět. Podrobnosti jednotlivých karet vysvětluje [hlavní Přehled](prehled.md).

## Pevná oblast a návrat skryté karty

Informační blok **Vždy nahoře** vysvětluje čtyři části, které tímto editorem nelze přesunout ani skrýt: aktuální glykémii s jejími upozorněními, léčbu hypoglykémie, pruh omezeného běhu aplikace a upozornění na možnou nemoc. Tento popisek vyjadřuje pravidlo uspořádání. Nezaručuje, že všechny čtyři části uvidíte v každém stavu, například bez aktuálních dat nebo bez zjištěné podmínky pro upozornění.

U IOB, náplně pera, životnosti senzoru a zásob může odpovídající varování dočasně zobrazit i kartu, kterou jste skryli. Poznámka **Skrytá karta — ukazuje se kvůli varování** vysvětluje tento návrat. U IOB se návrat týká konkrétně neznámého množství nedávné dávky pera; automaticky nepokrývá všechny možné nejistoty ve výpočtu. U náplně se uplatňuje mez daného pera, u senzoru jeho evidovaná životnost a u zásob serverový seznam nízkých položek.

Karta tím neztratí označení skrytí. Po odeznění podmínky se opět běžně nekreslí. Dole uvedený počet skrytých karet proto může zahrnovat i kartu, kterou právě vidíte kvůli varování. Tento počet není soupisem chybějících dat a nepotvrzuje, že ostatní senzory či zásoby jsou v pořádku.

## Textová upozornění při korekci

Přepínač **Upozornění při korekci** je stejná volba jako v nastavení oznámení. Ovládá příslušné textové rady v aplikaci. Význam situací vysvětluje [korekce](korekce.md). Samotným přepínačem se nemění vypočtená dávka, naměřená glykémie ani systémové glykémické alarmy.

Volba je samostatná od pořadí a skrytí karet. **Obnovit výchozí** v tomto editoru ji nepřepne zpět. V běžném zapojení služeb se také ukládá místně; její okamžitý vzhled opět není potvrzením úspěšného zápisu.

## Čtyři hodnoty Garminu

V části **Garmin karta — 4 hodnoty** otevřete nabídku u příslušného místa a vyberte veličinu. Nabídka obsahuje tepovou frekvenci, Body Battery, stres, kroky, klidovou tepovou frekvenci, kalorie, patra, aktivní minuty, dechovou frekvenci, SpO₂ a vzdálenost. Výchozí čtveřice je tep, Body Battery, stres a kroky.

Pokud při běžném výchozím nebo dosud jedinečném výběru zvolíte metriku už použitou v jiném místě, obě pozice se prohodí. Například zvolíte-li do prvního místa Kroky, původní tep se přesune na čtvrté místo. Obnova dříve uloženého neobvyklého seznamu však kontroluje známé klíče po jednotlivých pozicích a nemusí odstranit všechny duplicity; editor není hromadným opravovačem takového seznamu. Pro návrat k běžné jedinečné čtveřici lze obnovit výchozí rozvržení a poté volby znovu upravit.

Výběr metriky nevytvoří měření a nedožádá oprávnění v hodinkách. Pokud hodinky hodnotu neposlaly, karta použije **—**. Skutečně dodaná nula se může zobrazit jako **0**. Jednotlivé metriky mohou mít různé časy měření; denní součet ze včerejška není dnešní součet. Body Battery označuje údaj energie těla v systému Garmin, nikoli nabití baterie hodinek. [Připojení Garminu](garmin-parovani.md) a [diagnostika](garmin-diagnostika.md) řeší jinou část cesty než tento místní výběr.

## Obnovit výchozí a přepnutí účtu

Tlačítko **Obnovit výchozí** vrátí pořadí deseti karet, zruší jejich skrytí a nastaví původní čtyři veličiny Garminu. Neresetuje osobní zdravotní záznamy ani všechna ostatní nastavení. Hláška o výchozím rozvržení následuje po obou pokusech o zápis; současná cesta ji může ukázat i po chybě místního uložení. Pokud se po novém otevření aplikace vracejí staré volby, samotná předchozí hláška není důkazem, že se trvale uložily.

Rozvržení se ukládá v telefonu jako osobní nastavení. Při běžném úklidu přepnutí účtu se odstraňují jeho dva místní klíče a sdílená paměť se vrací na výchozí hodnoty. Nejde o přenos rozvržení na jiné zařízení. Technické hranice souběžného zápisu a účtového úklidu popisuje [úložiště rozvržení](../technika/prehled-rozlozeni.md).

**ID návodu:** GUIDE-MOBILE-DASHBOARD-LAYOUT. **Rozsah ověření:** celé dva zdrojové soubory a jejich konkrétní návaznosti; čtení testových kontraktů bez jejich spuštění. Průchod na telefonu, čtečka obrazovky a chování skutečného trezoru nejsou tímto textem doloženy. Návrhy obrazových ukázek jsou [vedeny zvlášť](../media/prehled-rozlozeni.md).
