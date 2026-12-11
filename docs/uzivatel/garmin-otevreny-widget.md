# Pracovat s otevřeným widgetem Garmin

[Widget a všech 19 stránek](garmin-widget.md) · [Připojení hodinek](garmin-parovani.md) · [Jak vznikají texty a stavy](../technika/garmin-otevreny-widget.md)

Tento postup je určen pro otevřený GlucoBite 1.30.0. Popis je ověřen proti kódu; nový průchod na hodinkách nebyl proveden. Malá karta v seznamu a samostatný ciferník Face mají jiné rozhraní. Způsob fyzického výběru závisí na ovládání hodinek, význam dostupné akce ukazuje spodní řádek.

## Projít stránky a vrátit se

1. Otevřete widget. První stránka je Glykemie, nebo Parovani podle stavu připojení. Označení n/19 ukazuje místo ve stejné smyčce.
2. Akcí další/předchozí přepínejte stránky; po poslední následuje první a opačně. [Úplný přehled](garmin-widget.md) vysvětluje obsah každé stránky.
3. Akcí zpět z vedlejší stránky se vraťte na první. Další návrat z první widget zavře. Samotné listování nezaručuje nové stažení hodnot.

## Obnovit údaje

1. Přejděte na Glykemie, Statistiky nebo Statistiky 2.
2. Aktivujte **vyber: obnovit**. Během párování se obnova current nemusí zahájit; při běžící obnově má patička přednostně text **Aktualizuji...**.
3. Po skončení zkontrolujte nově zobrazené stáří a případnou chybovou zprávu. Čas stažení a čas měření jsou různé; právě stažené staré měření se nestane čerstvým.
4. Pokud se požadavek nezahájí, opakovaný rychlý výběr není důkazem dalšího requestu. Podmínky fetcheru a připojení popisuje [přehled výpadků](garmin-widget.md).

Obnova má také místní rozestup jedné instance: ruční pokus nejdříve po 10 s, automatický při otevření po 60 s od předchozího pokusu. Při právě rozpracovaném požadavku další nezačne. Odmítnutý token vyžaduje nové spárování, ruční obnovit tuto podmínku neobchází. Ani povolený pokus sám nepotvrzuje čerstvé měření. [Přesný životní cyklus](../technika/garmin-zivotni-cyklus.md#foreground-current) odlišuje požadavek, odpověď a uložené údaje.

Řádek **bolus** se na první stránce zobrazuje jen při odpovídajícím stavu a dostupnosti podkladu. **bolus ?** neříká, že dávka nebyla; **bolus --** je chybějící serverový údaj po splnění předchozích podmínek. I známý bolus může zůstat jako ?, pokud chybí IOB podklad pro příznak dostupnosti. Známé IOB 0 a chybějící IOB nejsou stejný stav. [Přesné pořadí podmínek](../technika/garmin-otevreny-widget.md#pravidlo-bolus-widget) rozlišuje toto chování od ciferníku. Údaj zná jen synchronizované záznamy, nepotvrzuje poslední skutečné podání.

Statistiky při příliš staré/neznámé odpovědi nahradí čísla vysvětlením. U použitelné odpovědi může jednotlivé pole stále chybět. Otazník/nedostupne nejsou nuly. Malý graf se kreslí jen pokud existuje řada a zbývá místo; jeho chybění samo neprokazuje chybu přenosu.

## Potvrdit nebo odmítnout účet

1. Při dokončení [párování kódem z hodinek](garmin-parovani.md) vyčkejte na **Potvrd ucet** nebo příslušný dialog.
2. Aktivujte výběr a zkontrolujte zobrazený maskovaný účet. Text **Ucet nelze overit!** není potvrzením identity.
3. Potvrďte jen zamýšlený účet. Jiná odpověď než výslovné ano je v delegátu odmítnutí; po odmítnutí se používá nové párování.
4. Ověřte následný skutečný stav hodinek a telefonu. Návrat na první stránku sám není důkaz aktivace: mezitím mohl token propadnout nebo úložiště selhat.

V obrazovce může zůstat starý text záložního párování přes nastavení Garmin Connect. Tato cesta není v současném widgetu implementovaná a není druhým krokem tohoto návodu. Použijte aktuální kód z hodinek a potvrzení účtu.

## Obnovit místní sondu nebo měření

Na stránkách **Senzory**, **Denni data** a **Denni data 2** akce **vyber: zmerit znovu** zahodí cache místní sondy. Následující kreslení se pokusí získat její nový výsledek. Nejde o přímý příkaz k odeslání všech zdravotních dat serveru.

Na **Zdravi** akce **vyber: kontrola znovu** resetuje záznam překročení prostoru. Na **Spotreba/Radio** akce **vyber: merit znovu** resetuje měřicí okno příslušných čítačů. Zaznamenejte výchozí hodnoty, pokud je chcete porovnat. Tato čísla se týkají zařízení/provozu, název Zdravi nehodnotí zdraví člověka.

## Rozjet sběr znovu

1. Přejděte na **Prenos** a zaznamenejte frontu a dosavadní stav.
2. Aktivujte **vyber: rozjet sber**. Otevře se samostatné potvrzení **Rozjet sber znovu?**; zrušením se reset nepotvrdí.
3. Po potvrzení se widget pokusí odstranit serverové i lokální kurzory. Token a již čekající frontu tím nemaže.
4. Sledujte následující skutečné běhy a potvrzené přenosy. Historické čtení bez kurzoru používá omezené první okno, běžně dvě hodiny; úplnou ztracenou historii tím nelze slíbit.

Tento úkon neodpojuje účet, neodstraní serverová data a není léčbou nepodporovaného senzoru. Reset má tiché chybové větve a sám nevrací ověřené potvrzení všech zápisů.

## Odpárovat hodinky

1. Přejděte na **Spojeni** a aktivujte **vyber: odparovat**.
2. Přečtěte dialog **Odparovat hodinky?**. Zrušením se odpárování nepotvrdí; ano předá akci vlastníkovi údržby.
3. Úkon cílí na místní přístup, neodeslané fronty, kurzory, current a část diagnostické stopy. Neodeslaná fronta se tím nezálohuje. Některý stav zařízení, například naučený limit dávky přenosu, zůstává.
4. Zkontrolujte následné párování i [serverový seznam zařízení v telefonu](garmin-parovani.md). Místní přechod na nový kód neprokazuje, že serverové odvolání úspěšně dorazilo; nečeká se na jeho odpověď.

## Stav průchodu a ilustrací

Textové kroky fungují i bez obrázků. Potřebné samostatné scény pro oddělenou instalaci se syntetickými údaji jsou: první stránka s bolusem a grafem na úzkém displeji; známý bolus při chybějícím IOB; dvě statistické stránky s chybějícím polem a neaktuální odpovědí; čekající účet s maskovaným/neznámým hintem; oba různé potvrzovací dialogy; stav po resetu kurzorů a po odpárování. Fotografie reálných zdravotních údajů nebyly pro tento návod čtené a nativní průchod zůstává zvlášť k ověření.
