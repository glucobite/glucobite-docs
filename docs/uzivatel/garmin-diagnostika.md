# Jak číst diagnostiku hodinek Garmin

[Widget a jeho údaje](garmin-widget.md) · [Ovládání a potvrzení](garmin-otevreny-widget.md) · [Párování](garmin-parovani.md) · [Technický výklad](../technika/garmin-diagnostika-sonda.md) · [Plán snímků, dosud nepořízených](../media/garmin-diagnostika.md)

Tento postup pomůže zjistit, kterou část práce hodinky zaznamenaly. **Zelený text, prázdná chyba nebo prázdná fronta samy nepotvrzují čerstvé měření ani nepřetržitý provoz.** Telefonní alarmy se ověřují odděleně. Návod vychází z kódu widgetu 1.30.0. Widget 1.30.1 se od 1.30.0 liší jen přidaným modelem vívoactive 6 a číslem verze. Od 18. 11. 2026 má majitel na hodinkách widget 1.31.0 (sestavený 17. 11. 2026); zdroj stránek diagnostiky (`GlucoBiteDiagView.mc`) se v něm proti 1.30.1 změnil jen v komentářích. Nový skutečný průchod zařízení a snímky ještě nejsou provedené.

Otevřete plný widget a nejprve na první stránce zkontrolujte účet, jednotku a stáří glykémie i IOB. Při čekajícím potvrzení dokončete samostatné párování. Potom přejděte na stránku Spojení a postupujte podle potřebných následujících obrazovek. Mezi nimi použijte další/předchozí podle hodinek; akce výběru je popsána ve spodním řádku. Před případným resetem si zaznamenejte původní stav, protože byste jinak ztratili část podkladu pro porovnání.

## Doporučené pořadí kontroly

1. Spojení a Naposledy: který uložený kontakt a čas operace skutečně vidíte.
2. Přenos, Ztráty a Chyby: zda čeká fronta a co o ní dokládají lokální stopy.
3. Senzory nebo Aktivity: odkud podklady přicházejí a co znamenají jejich různé počty.
4. Zařízení a Zdraví: zda jde o očekávanou sestavu a co zaznamenala technická diagnostika.
5. Spotřeba a Rádio: srovnávejte jen známé stejné období měření a stejné podmínky.

<a id="strana-4"></a>
## 4/19 — Spojení

Stav Potvrď účet / Nespárováno / Spáruj znovu / Připojeno / Čekám na spojení a maskovaný účet.

Potvrzení čekajícího účtu je na první stránce. Připojeno se odvozuje z uloženého kontaktu kratšího než 16 minut, nikoli z nového síťového testu nebo čerstvosti glykémie.

Výběr otevře potvrzovací dialog místního odpárování. Před jeho použitím si zaznamenejte výchozí stav; odvolání na serveru zkontrolujte v telefonu.

<a id="strana-5"></a>
## 5/19 — Naposledy

Odesláno, Služba, Staženo; případně Pády a Fronta smazána.

Odesláno je větev úspěšné batch odpovědi, Služba začátek temporal cyklu a Staženo čas uloženého current. Pády jsou lokální stopy přerušené fáze, ne samostatně určená příčina.

Stránka slouží ke čtení. Porovnejte časy s frontou a chybami.

<a id="strana-6"></a>
## 6/19 — Přenos

Fronta/kapacita, případný raw limit dávky, kurzor a případné varování minima dávky.

Zdejší Kurzor je vyšší z místního a serverového postupu pouze pro tep. Není potvrzení přijetí všech vzorků. Kapacita je odlišná od velikosti jedné dávky.

Výběr nabízí samostatně potvrzovaný reset kurzorů. Neprovádějte jej jen pro zelenější údaj; předem zaznamenejte čísla a rozumějte omezenému načtení historie.

<a id="strana-7"></a>
## 7/19 — Ztráty

Kladné čítače Zahozeno, Nepřečteno, Server odmítl, Senzor selhal a případná Podlaha.

Žádné zobrazené čítače neprokazují, že se nikdy nic neztratilo. Nula, chybějící údaj i chyba čtení se zde mohou sloučit; některé stopy se při odpárování mažou.

Stránka slouží ke čtení. Zaznamenejte jednotlivé čítače a období od posledního úklidu.

<a id="strana-8"></a>
## 8/19 — Chyby

Dosud nepřekonané přenosové/current chyby a právě viditelná párovací zpráva.

Prázdný seznam znamená jen žádné právě zobrazené chybové stopy. Neprokazuje, že se všechny tři operace opravdu vykonaly nebo fungovaly nepřetržitě.

Stránka slouží ke čtení. Párovací zpráva může být i pokyn nebo čekání.

<a id="strana-9"></a>
## 9/19 — Chyby dříve

Nedávno překonané send/current chyby s časem; případně informace o prázdné historii.

Překonané stopy se ukazují nejvýše šest hodin včetně hranice. Prázdno není důkaz souvislého bezchybného šestihodinového dohledu.

Stránka slouží ke čtení. Minulou chybu nepovažujte automaticky za nynější poruchu.

<a id="strana-10"></a>
## 10/19 — Senzory

Tep, Stres, Body Battery a SpO₂: čas potvrzeného kurzoru, neodesláno, nepodporováno nebo neměří se.

Čas bere serverový kurzor zachycený při sondě; dostupný vzorek nemusí být přenesený. Neúspěch celé sondy není totéž co nepodpora všech senzorů.

Výběr obnoví společnou sondu pro stránky 10–12. Nevyžádá přenos vzorků nebo zdravotní alarm.

<a id="strana-11"></a>
## 11/19 — Denní data

Kroky, Kalorie, Patra a Vzdálenost se stejnými diagnostickými stavy.

Sonda ověřuje nenull dostupnost odečtu, ne přepočet přírůstků nebo úplný denní přenos. U těchto dat může být čas vzorku jen časem odečtení současného denního součtu.

Výběr obnoví společnou sondu. Aktuální hodnotu nebo nastavení zdravotní integrace hledejte v příslušné aplikaci.

<a id="strana-12"></a>
## 12/19 — Denní data 2

Aktivní minuty, Dech a Klidový tep se stavy dostupnosti a přenosu.

Dech je právě dostupná frekvence, klidový tep profilový průměr z historie. Společný název denní stránky z nich neudělá dnešní součty.

Výběr obnoví stejnou sondu jako na dvou předchozích stránkách.

<a id="strana-13"></a>
## 13/19 — Aktivity

Registrace konce aktivity, poslední activity kurzor, fronta, prohledané a Nové/přijato.

Nové/přijato znamená předvalidované a validované položky posledního skenu, nikoli accepted serveru. Zařazení, aktuální fronta a doručení se liší.

Stránka slouží ke čtení. Registrace události není okamžitá síťová doručenka dokončeného tréninku.

<a id="strana-14"></a>
## 14/19 — Aktivity 2

Zařazeno, Bez času, Bez trvání a Trvání mimo s případnou poslední délkou.

Zařazeno počítá vložení do fronty; není to její čistý růst nebo součet uložený na serveru. Počítadla mají resetovací meze.

Stránka slouží ke čtení. Zaznamenejte důvod a původní hodnotu délky.

<a id="strana-15"></a>
## 15/19 — Aktivity 3

Bez sportu, Bez vzdálenosti, Odloženo a Zahozeno, pokud mají kladnou stopu.

Odložení nemusí být trvalá ztráta aktivity. Bez vzdálenosti je konkrétní ochranný čítač, ne každý záznam bez tohoto pole.

Stránka slouží ke čtení. Porovnejte se skutečnou frontou a následným přenosem.

<a id="strana-16"></a>
## 16/19 — Zařízení

Verze widgetu, technický model, rozměry a tvar dc, ovládání, případně Connect IQ.

Číslo u tlačítek vzniká z masky podporovaných vstupních typů, není fyzické sčítání tlačítek. Verze Connect IQ je jiná než verze widgetu nebo Face.

Stránka slouží ke čtení a porovnání s evidencí instalace.

<a id="strana-17"></a>
## 17/19 — Zdraví

Glance, Glance síť, Timer a Vejde se.

Zdraví se týká aplikace. Glance ok je kódová stopa, timer plán není přenos a Vejde se vychází jen ze zaznamenaných omezených detektorů. Není to klinický stav nebo úplný vizuální audit.

Výběr resetuje stopy přesahu. Předem je zaznamenejte; reset nepotvrzuje, že už se vše vejde.

<a id="strana-18"></a>
## 18/19 — Spotřeba

Baterie, doba reference, počet operací rádia a probuzení.

Odhad za den se ukáže až po hodině a kladném poklesu. Jde o celé hodinky, ne izolované jouly GlucoBite. Nuly čítačů mohou být fallback chybějících údajů.

Výběr založí novou měřicí referenci a vynuluje příslušné měřiče. Nejprve zaznamenejte původní stav a dobu pozorování.

<a id="strana-19"></a>
## 19/19 — Rádio

Odesláno, Staženo, případně Z glance a Přiloženo za dobu měření.

Četnost za hodinu se doplňuje až od hodiny. Přiložené current není další samostatný HTTP request; názvy jsou provozní počítadla, ne skutečně změřená energie.

Výběr resetuje stejné měřiče jako Spotřeba. Zpět se z vedlejší stránky vrací na první.

## Návrat a co si uchovat

Zpět z vedlejší stránky vrací na první stránku; odtud opustíte widget podle systému. Pro porovnání si uchovejte verzi/model, čas pozorování a rozdílné časy odeslání/služby/stažení, frontu a konkrétní hlášení. Žádný diagnostický reset sám neopraví senzor, serverové záznamy nebo telefonní upozornění. Odpojení zařízení, reset kurzorů a reset měřičů jsou různé akce.

Pokud obrazovka tvrdí, že se od instalace nic neztratilo nebo že šest hodin nebyla chyba, čtěte to pouze jako absenci právě viditelných lokálních stop. Nejde o nezávislý audit. [Přesné důkazní meze a známý rozpor textu](../technika/garmin-diagnostika-sonda.md#diagnosticke-tvrzeni).

Vlastník: Garmin diagnostika. Ověřeno čtením Diag/Probe a konkrétních volajících, bez provádění resetů, párování, skutečné sítě nebo měření na hodinkách. [Platnost vydání](../zmeny/vydani.md).
