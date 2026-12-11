# Přečíst nebo vymazat historii oznámení

[Uživatelská příručka](README.md) · [Nastavení upozornění](upozorneni.md) · [Technické chování](../technika/historie-oznameni-ui.md)

Historie uchovává místní texty oznámení v telefonu. Pomůže vrátit se ke zprávě, jejíž náhled v Androidu už nevidíte. Záznam neprokazuje, že oznámení zaznělo nebo že jste jeho obsah přečetli. Čísla a časy ve zprávě popisují její uložený obsah; otevření detailu nepořizuje nové měření.

## Otevřít a přečíst zprávu

1. Otevřete **Menu → Historie upozornění**. Stejnou stránku otevře odkaz z obrazovky **Upozornění**.
2. Počkejte na načtení. Vyplněná historie ukazuje počet místních záznamů, jejich typ, čas a zkrácený titulek či tělo.
3. Klepněte na konkrétní řádek. Otevře se textový detail; delší tělo můžete posouvat a označit pro kopírování. Tlačítko **Zavřít** vás vrátí k seznamu.
4. Potřebujete-li novější seznam, u neprázdné historie použijte stažení dolů. Obrazovka se sama průběžně neobnovuje. Prázdný stav toto gesto nenabízí; stránku můžete zavřít a znovu otevřít.

Detail ukazuje celý dostupný **uložený** text. Při jeho zápisu mohl dlouhý obsah dostat výpustku; původní odříznutou část detail neobnoví. Běžný archiv uchovává nejvýše 80 posledních záznamů. Čas v seznamu nemá rok ani označení pásma. Barva a ikona označují typ zprávy, nikoli nově vyhodnocený současný zdravotní stav.

## Když je historie prázdná nebo čeká

| Co vidíte | Co z toho lze zjistit | Další krok |
|---|---|---|
| Načítací kolečko | Čtení ještě nedalo stránce výsledek; stránka nemá vlastní časový limit. | Chvíli vyčkejte; při dlouhém čekání se vraťte a stránku otevřete znovu. |
| Zprávu o prázdné historii | Seznam je prázdný, ale stejný stav může vzniknout při zachycené chybě čtení. | Samotný prázdný stav nepovažujte za důkaz, že žádné upozornění nevzniklo. |
| Starší seznam po nové zprávě | Stránka drží již načtený seznam a nemá živý odběr. | Zkuste obnovení; při krátkém seznamu není dostupnost gesta zatím ověřena na telefonu. |

## Vymazat místní archiv

1. V načtené neprázdné historii klepněte na ikonu koše. U prázdného seznamu nebo při načítání se koš nezobrazuje.
2. Přečtěte potvrzení **Smazat historii?**. **Zrušit** nebo zavření dialogu žádost o smazání nepotvrdí.
3. Chcete-li pokračovat, klepněte na **Smazat**. Aplikace požádá o vymazání místního archivu a seznam znovu načte.
4. Podívejte se na výsledek. Nový zápis v pozadí může historii opět doplnit a chyba uložení může ponechat staré položky. Samotné zavření dialogu není potvrzením trvalého odstranění.

Mazání archivu neruší zobrazené systémové notifikace, nenastavuje alarmy a nemaže měření nebo dávky. Pro vypnutí konkrétního druhu použijte jeho nastavení. Historie má společné místní úložiště bez vlastního výběru účtu; u sdíleného telefonu nelze ze starého textu odvodit, kterého přihlášeného člověka se týká.

## Archivní řádek a živé klepnutí

Řádek v této historii vždy otevírá textový detail. Nepřesune vás sám k zápisu dávky ani neprovede dávkovou akci, i když text pochází z pizza připomínky. Klepnutí na čerstvou systémovou notifikaci má jinou obsluhu: podle typu může otevřít příslušný formulář. [Přehled těchto cílů](upozorneni.md#historie-a-klepnutí-na-oznámení) vysvětluje i omezenou platnost čekajícího klepnutí.

V běžném textovém detailu otevřeném ze živé zprávy může být tlačítko **Historie**. Detail otevřený přímo z archivního řádku jej skrývá, protože už v historii jste. Zavření detailu neukládá potvrzení přečtení.

**Platnost návodu:** vlastníci mobilní historie a upozornění; zdrojově přezkoumáno 24.10.2026. Návod je připravený podle skutečných textů a obsluh; úplný průchod a snímky oddělené instalace na telefonu ještě neproběhly. [Konkrétní scénáře snímků](../media/historie-oznameni.md) jsou připravené a neslouží jako důkaz fungující obrazovky.
