# Nová verze aplikace a aktualizace

[Uživatelská příručka](README.md) · [Nastavení](nastaveni.md) · [Stav vydání](../zmeny/vydani.md) · [Technické podrobnosti](../technika/verze-mobilu.md)

GlucoBite může při spuštění zjistit, že server nabízí novější verzi. Nabídka sama aplikaci neinstaluje. Stažení otevře odkaz mimo GlucoBite; dokončení instalace je samostatný krok Androidu.

Před aktualizací si poznamenejte současnou verzi a stav čekající synchronizace. Použijte balíček od určeného správce a ověřte jeho původ a očekávaný otisk. Odkaz nabídky sám nekontroluje podpis ani integritu APK. Starou aplikaci rutinně neodinstalovávejte a nemažte její úložiště: mohly by se ztratit neodeslané místní změny a nastavení. [Sestavení, podpis a instalace Androidu](../instalace/android.md) vysvětlují předpoklady správce.

## Běžná nabídka

Pod obsahem se může objevit proužek „Je k dispozici verze …“. Obsah lze dál používat.

- **Stáhnout:** otevře odkaz v externí aplikaci, pokud ho server poskytl v přijatelném formátu.
- **Odkaz k vyžádání u autora:** server neposkytl použitelný odkaz; tlačítko chybí.
- **Zavřít:** skryje proužek. Stejná nabídka se může při dalším vyhodnocení vrátit nejdříve za 24 hodin. Jiná verze se může ukázat dříve.

Stáhnout proužek také schová a odloží. Při selhání otevření ho aplikace ihned nevrací. Nabídku hledejte také v **Nastavení**, kde může zůstat řádek o novější verzi a tlačítko Stáhnout.

Není to systémová notifikace ani upozornění na glykémii. Při nedostupném serveru se informace nemusí načíst. Chybějící proužek proto nepotvrzuje poslední vydání. Rozlišujte číslo nabízené verze, sestavený instalační balíček a skutečnou instalaci v evidenci vydání.

## „Aktualizujte GlucoBite“

Současný kód obsahuje i povinnou výzvu. Může nahradit běžnou aplikaci, pokud server určí vyšší minimum nebo odpoví požadavkem na aktualizaci. Běžným tlačítkem Zpět ji nelze zavřít.

Zobrazuje zprávu serveru nebo obecný text o povinné verzi a číslo vaší verze. Při neprázdném odkazu nabízí **Aktualizovat**. Bez něj uvádí **„Novou verzi získáte od správce studie.“** Otevření odkazu nepotvrzuje stažení ani instalaci. Při nefunkčním odkazu si vyžádejte platný balíček od správce nebo autora.

Oprava údajů na serveru nemusí již otevřenou povinnou obrazovku v témže běhu ihned odstranit. Stránka nemá vlastní tlačítko nového ověření. Stav popisuje [technická kapitola](../technika/verze-mobilu.md); zobrazená stránka nepotvrzuje funkčnost sběru dat či alarmů.

## Dokončení instalace staženého APK

1. Otevřete určený APK soubor na telefonu. Pokud Android vyžádá oprávnění k instalaci pro aplikaci, z níž jej otevíráte, povolte pouze tento důvěryhodný instalační zdroj. Přesné ovladače se liší podle telefonu a Androidu; tento systémový průchod zde nebyl nově vyzkoušen.
2. Dokončete instalaci v Androidu a otevřete GlucoBite. Stažený soubor ani zavřená nabídka aktualizace nejsou potvrzením instalace.
3. Při chybě ponechte dosavadní aplikaci i data a předejte správci přesné znění chyby, verzi telefonu a identitu balíčku. Rozdílný podpis nebo applicationId vyžadují jiné řešení; obecná chyba instalace není pokynem k odinstalaci. Návrat staršího APK není automaticky možný ani ověřený.

## Po aktualizaci

Otevřete aplikaci, zkontrolujte verzi, přihlášení a stav používaných zdrojů. Aktualizace není nová instalace ani obnova nastavení; související postup je v [obnově nastavení](obnova-nastaveni.md). Sestavení a obnova vlastní instance patří do [provozní příručky](../provoz/README.md).

Návod vychází z přečtených obrazovek a ověřených pravidel brány. Nové snímky, otevření odkazu a instalace APK na telefonu v rámci dokumentování neproběhly.

Pravidlo 24h a vybrané metody zavření/otevření byly doplněny o izolované kontroly. Zjištěnou mez potvrzení uložení odkladu a další stavové podrobnosti popisuje [technický průchod UI](../technika/prihlaseni-a-aktualizace-ui.md).
