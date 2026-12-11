# Nastavit denní připomínku dávky

[Upozornění](upozorneni.md) · [Zápis dávky a pera](inzulin-a-pera.md) · [Přesná pravidla připomínky](../technika/denni-pripominka-plan.md) · [Platnost vydání](../zmeny/vydani.md)

Denní připomínka připomíná váš uložený plán. Nejde o nově vypočtenou dávku podle aktuální glykémie a její zobrazení nepotvrzuje, že dávka ještě nebyla podána. Skutečně podanou dávku ověřujte v deníku; samotné oznámení ani jeho historie ji nevytvářejí.

Popis vychází ze současného zdroje pro Android a doložené matice vydání. Tato konkrétní obrazovka nebyla dokumentátorem nově projita na telefonu. Pro dostupné doručování jsou potřeba povolená oznámení, příslušný kanál, přesné budíky a funkční chod aplikace; viz [kontrola upozornění](upozorneni.md#zapnout-a-zkontrolovat-cestu-upozornění).

## Postup

1. Otevřete **Menu → Upozornění** a část **Připomínka dávky inzulínu**.
2. Zapněte **Denní připomínka dávky**. Objeví se její další volby a diagnostika. Změna se zapisuje při ovládání; společné Uložit zde není.
3. Klepněte na **Čas připomínky** a vyberte čas. Zavření výběru bez potvrzení dosavadní čas nemění. Plán se vztahuje k místnímu času telefonu.
4. Posuvníkem **Dávka** nastavte počet jednotek ze svého plánu. Obrazovka nabízí celé 1–60 U a ukládá hodnotu po dokončení posunu. Výchozí hodnota v kódu je 10 U; není to doporučení pro vás.
5. V **Typ inzulínu** zvolte **Rychlý** nebo **Pomalý**. U **Pero** vyberte existující pero nebo **Bez pera**. Volba pera ovlivňuje, zda uložená dávka může dnešní připomínku zrušit.
6. V **Po aplikaci** zvolte způsob dalšího otevření. Položka **Uložit do DB** v současném kódu znamená otevřít zápis dávky. **Načíst přes NFC** při klepnutí na denní připomínku nabídne sken pera. Samotným klepnutím se dávka neuloží.
7. Po opětovném otevření zkontrolujte čas a volby. Zobrazené nastavení ještě nepotvrzuje úspěšné budoucí doručení. Diagnostický text a pozorovaný test posuzujte spolu se systémovými povoleními.

Pod volbou Po aplikaci už vysvětlení o tlačítku „Uložit dávku“ není. Současná připomínka takové tlačítko nevytváří. Platné chování je otevření příslušného místa v aplikaci a následný vlastní záznam nebo NFC načtení. Také historická dlaždice z dřívějšího buildu sama není potvrzením uložené dávky.

Změna času, jednotek a typu vyvolává přenasazení. Volba pera a Po aplikaci se v jejich obsluze pouze uloží. Změna režimu Po aplikaci se čte při dalším zpracování klepnutí; nevytváří zpětně záznam již podané dávky.

## Když jste dávku již zapsali

Před dnešním časem může odpovídající uložená dávka zrušit jen dnešní výskyt připomínky. Základní podmínky jsou shodný typ, stejný místní den a čas dávky v intervalu od tří hodin před plánem do plánovaného času. Je-li nastavené konkrétní pero, musí dávka patřit tomuto peru. Rychlá připomínka bez nastaveného pera se tímto pravidlem neruší; běžná rychlá dávka k jídlu sama neprokazuje, že jde o připomínaný plán.

Příklad pro plán 08:00: při vyhodnocení v 07:00 může shodná dávka z 05:00 dnešek zrušit. Při vyhodnocení přesně v 08:00 už tato větev nezruší dnešní připomínku. U časů blízko půlnoci záleží i na shodě kalendářního dne. Jde o pravidlo aplikace, nikoli pokyn měnit čas nebo velikost podání.

Na přehledu se může objevit například **Dávka 7,5 U zapsána v 06:05 — dnešní připomínka(08:00) zrušena**. Tento řádek vysvětluje místní stav. Změna času nebo typu plánu jej může zneplatnit; změna pera či počtu jednotek sama již uložené zrušení nezneplatňuje. Při opravě dávky vždy zkontrolujte její skutečný záznam a následný stav připomínky; samotný řádek není doručenkou zrušení všech systémových budíků.

Řádek se znovu čte při místní změně a v současném zdroji také po návratu aplikace z pozadí. Rychlé návraty sdílená obnova omezuje; nejde o nepřetržitou kontrolu. Při chybě může zůstat poslední načtený text. Změna dne ho skryje při dalším překreslení, vlastní půlnoční budík tento řádek nemá. Pokud stav nesedí, ověřte plán v Notifikacích a záznam dávky v Deníku; kvůli samotnému starému textu dávku znovu nezapisujte. [Jak se řádek obnovuje](../technika/prehled-dotazy-a-varovani.md#řádek-zrušené-připomínky).

<a id="po-oprave-nebo-smazani"></a>
## Zkontrolovat připomínku po opravě dávky

Předpokladem je vlastní správně rozpoznaný záznam a znalost, zda ještě nenastal dnešní čas připomínky. Tato kontrola nemění váš léčebný plán.

1. V dolní záložce **Deník** najděte dnešní inzulín a podržte jeho řádek. Otevře se **Upravit inzulín**; [podrobný návod](denik.md) vysvětluje také čekající synchronizaci.
2. Zkontrolujte datum, čas, množství a skutečně zamýšlenou změnu. **Uložit** uloží opravu; **Smazat → Smazat inzulín? → Smazat** potvrdí odstranění. Při zrušení potvrzení se záznam nemaže.
3. Vraťte se na přehled a zkontrolujte řádek dnešního zrušení. Před plánovaným časem se může přenést na jinou vyhovující dávku; pokud žádná nezůstala, aplikace se pokusí obnovit dnešní plán. V čase připomínky a později se touto cestou dnešek nevrací.
4. V deníku ověřte výsledek opravy a zvlášť stav synchronizace. Změna řádku zrušení není potvrzením, že systémový budík opravdu vznikl nebo zmizel. Při nejasnosti použijte nastavení a diagnostiku níže.

Přepínač **Prostřik (test průtoku)** (ve starším APK **Průtok pera (priming)**) ovlivňuje IOB a statistiky, ale tento mechanismus připomínky příznak prostřiku nepřenáší. Samotné přepnutí na prostřik tedy nezaručí obnovení připomínky. Neměňte záznam nebo množství jen kvůli požadovanému stavu upozornění; záznam má odpovídat skutečnosti. [Přesná podmínka](../technika/denni-pripominka-stav.md#zmena-davky) vysvětluje současné omezení.

<a id="diagnostika-notifikaci"></a>
## Vyzkoušet kanál připomínky

Postup je zdrojově ověřený, nový průchod na telefonu čeká. Diagnostika žádá systémová oprávnění a skutečně vyvolává testovací oznámení; není pouhým náhledem.

1. Otevřete **Menu → Upozornění → Připomínka dávky inzulínu**. U zapnuté denní připomínky zvolte **Diagnostika upozornění**.
2. Projděte případné systémové žádosti o oznámení a přesné budíky. Potom se zobrazí report s oprávněními, pásmem, pending stavem a místním plánovaným časem. Otazník nebo nezjistitelné nejsou potvrzením povolení.
3. Nechte aplikaci otevřenou přibližně minutu. Sledujte zvlášť **OKAMŽITÝ test** a **NAPLÁNOVANÝ test (60 s)**. Text „odeslána“ nebo „naplánováno“ sám nepotvrzuje, že jste oznámení viděli nebo slyšeli.
4. Při CHYBA zohledněte, u kterého kroku report skončil; další test nemusel být proveden. Při chybění oznámení postupujte podle [systémových povolení a kanálu](upozorneni.md#když-se-upozornění-neobjeví). Z jediného výsledku nelze určit konkrétní příčinu ani výrobce systému.
5. Dialog zavřete **Zavřít**. Testovací oznámení není záznam inzulínu. Případná skutečná dávka se zapisuje samostatně podle skutečnosti.

<a id="stare-oznameni"></a>
## Když reagujete na oznámení ze starší verze

1. Pokud stará dlaždice nabízí **Uložit dávku**, nepovažujte stisk za uložený inzulín. Současná obsluha zobrazí vysvětlení, že se nic nezapsalo; při chybě zobrazení může vysvětlení přijít až po dalším otevření.
2. Otevřete aplikaci a zkontrolujte skutečný deník. Pokud je potřeba doplnit pravdivý záznam, použijte [zápis dávky](inzulin-a-pera.md); nevytvářejte druhý záznam jen podle starého tlačítka.
3. Staré **Odložit** může ještě vytvořit kompatibilní odložení. Při převodu starého uloženého příznaku mimo tříhodinové okno aplikace další odloženou připomínku nevytvoří a vysvětlí to oznámením. Otevření oznámení není novým doporučením dávky.
4. Vraťte se k dnešnímu nastavení a výsledkům deníku. Současné nové připomínky tato akční tlačítka nevytvářejí; klepnutí otevírá aplikaci.

## Odložení, vypnutí a potíže

Současná připomínka nemá nové tlačítko Odložit. Aplikace stále může zpracovat starší uložené odložení z kompatibilní cesty. U vícečetné série zůstává doložená nesrovnalost: vedle odloženého času může plánovací seznam obsahovat i dřívější nebo shodný běžný termín. Přesný [technický příklad](../technika/denni-pripominka-plan.md#plan) je ověřený nad kódem; skutečné doručení této varianty na telefonu nebylo nově provedeno.

Vypnutí **Denní připomínky dávky** vypne její plán a vyvolá zrušení příslušných budíků. Nemaže dávky z deníku ani historii všech oznámení. Při problému s doručením se vraťte k [diagnostice a systémovým povolením](upozorneni.md#když-se-upozornění-neobjeví). Nepřítomnost oznámení sama nepotvrzuje podanou dávku ani úspěšnou změnu nastavení.

Ověření této kapitoly zahrnuje čtení skutečných ovládacích prvků a 64 izolovaných případů plánovacího a rozhodovacího kódu. Dalších 45 izolovaných scénářů prověřilo vybrané stavové cesty; skutečné nasazení, diagnostika, telefon a klinická vhodnost mají oddělený stav kontroly; žádná skutečná dávka se kvůli dokumentování nezapisovala.

[Úplný postup Notifikací](nastaveni-oznameni.md) zahrnuje také konkrétní nastavení a aktivní diagnostiku této sekce.
