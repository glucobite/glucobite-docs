# Záložky, návrat nahoru a tlačítko Zpět

[Uživatelský rozcestník](README.md) · [Přehled](prehled.md) · [Deník](denik.md) · [Technické podrobnosti](../technika/zalozky-zpet-a-navrat-nahoru.md)

Spodní lišta přepíná čtyři části aplikace: **Přehled, Deník, Statistiky a Menu**. Klepnutí na jinou záložku, opětovné klepnutí na stejnou záložku a systémové **Zpět** mají odlišný postup. Změna obrazovky sama neznamená uložení rozepsaného formuláře.

## Co připravit a kde začít

Otevřete hlavní aplikaci po přihlášení a dokončení potřebného prvního nastavení. Spodní lišta patří hlavnímu rámci; samostatný detail, dialog nebo průvodce může mít vlastní ovládání. Oprávnění telefonu ani spojení s hodinkami nejsou podmínkou samotného přepnutí těchto čtyř záložek.

Pokud právě měníte záznam, nejprve použijte jeho vlastní **Uložit**, **Hotovo** nebo výslovné zrušení. Vyčkejte na výsledek příslušného formuláře. Tato kapitola nevydává přepnutí záložky za potvrzení, že zápis proběhl.

## Přepnout na jinou část

1. Ve spodní liště klepněte na požadovanou záložku.
2. **Deník a Statistiky** běžně obnoví své poslední místo. Při první návštěvě se použije výchozí obrazovka dané větve.
3. **Menu a Přehled** se při příchodu z jiné záložky zpravidla otevřou na svém začátku. Pokud aplikace v jejich horní podstránce rozpozná možné rozpracování, místo resetu obnoví poslední místo.
4. Po přepnutí zkontrolujte nadpis a obsah. Otevřená podstránka není chyba sama o sobě; může být zachována právě kvůli poslednímu místu nebo rozpoznanému formuláři.

Posouzení rozpracování je omezené: aplikace zohledňuje blokování odchodu stránkou, některé druhy podstránek a neprázdná textová pole. Nejde o porovnání původních a nových hodnot. I předvyplněný text může podstránku zachovat, zatímco změna pouhého přepínače nemusí být tímto odhadem poznána. Nespoléhejte na lištu jako na obecnou ochranu neuložené práce.

## Klepnout znovu na současnou záložku

| Co právě vidíte | Co může následovat |
|---|---|
| Kořenovou obrazovku záložky | Požadavek otevřít její výchozí místo a vrátit obsah nahoru |
| Podstránku, která blokuje odchod | Aplikace předá požadavek běžné obsluze odchodu; podstránka může zobrazit vlastní potvrzení nebo zůstat otevřená |
| Podstránku s rozpoznaným možným rozpracováním | Podstránka zůstane zachovaná |
| Ostatní podstránku | Návrat na výchozí obrazovku příslušné záložky a okamžitý požadavek návratu nahoru |

Návrat rolování je v přečteném zapojení připojený k **Přehledu a Menu**. Přehled při opětovném klepnutí na svůj kořen může použít krátký plynulý pohyb; Menu používá okamžitý přesun. Při příchodu z jiné záložky oba používají okamžitý požadavek. U Deníku a Statistik se z tohoto pomocníku nedá odvodit stejná animace seznamu.

Pohyb není potvrzení obnovení dat. Může jej přerušit další dotyk nebo další navigační akce. Pokud obsah ještě nemá připojený seznam, samotný signál nečeká na jeho pozdější vykreslení.

## Použít systémové Zpět

1. **Na detailu nebo nad hlavním rámcem:** hlavní obsluha ponechá požadavek routeru. Obvykle se vracíte o obrazovku; vlastní formulář nebo dialog však může odchod posoudit a vyžádat potvrzení.
2. **Na kořeni Deníku, Statistik nebo Menu:** Zpět přepne na Přehled. Použije jeho poslední místo, nikoli stejný resetovací postup jako nové klepnutí na záložku Přehled. Návrat nemusí sám poslat příkaz k rolování nahoru.
3. **Na kořeni Přehledu:** první stisk zobrazí krátkou zprávu s výzvou stisknout Zpět znovu. Druhý stisk v intervalu kratším než dvě sekundy nechá požadavek pokračovat systému a může aplikaci opustit. Nejde o odhlášení ani příkaz k vymazání účtu.
4. Když další stisk přijde později, aplikace výzvu znovu zobrazí. Skutečné dokončení návratu do systému závisí i na routeru a platformě.

Tato pravidla popisují současné zapojení hlavního rámce. Průvodce nastavením a jiné samostatné části mají své vlastní postupy, například [první spuštění](prvni-spusteni.md). Historický pomocný obal v kódu není náhradním dnešním návodem.

## Když se výsledek liší od očekávání

- **Zůstala otevřená podstránka:** dokončete nebo výslovně zrušte její formulář a zkuste se vrátit jeho vlastním ovládáním.
- **Menu se vrátilo na začátek:** při příchodu z jiné záložky je to očekávané, pokud se v cíli nepoznala rozpracovaná podstránka.
- **Přehled se neposunul nahoru nebo pohyb skončil dříve:** vyčkejte na vykreslení a použijte běžný posun; návrat nahoru není kontrola čerstvosti měření.
- **Nejste si jisti uložením:** otevřete odpovídající záznam a zkontrolujte jeho skutečný stav. Pro přenos mezi telefonem a serverem pokračujte v [synchronizaci](synchronizace.md).
- **Potřebujete doložit odlišné chování:** použijte [diagnostiku](diagnostika.md) a popište výchozí obrazovku, cílovou záložku, zda šlo o klepnutí nebo systémové Zpět a zda byl otevřený formulář.

**Platnost a důkaz:** současné zdrojové zapojení bylo staticky přezkoumáno. Tento dokument není novým průchodem na telefonu, měřením animace nebo dokladem konkrétní instalace.
