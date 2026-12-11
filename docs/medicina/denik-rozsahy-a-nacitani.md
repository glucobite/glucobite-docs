# Deník: období, načítání a import hledaných událostí

[Pravidla aplikace](README.md) · [Datový řadič Deníku](../technika/denik-cubit.md) · [Návod](../uzivatel/denik.md)

Tyto tři karty vysvětlují časové a rozhodovací podmínky, které mění viditelný seznam. Nejde o klinické prahy ani doporučení inzulinu. Primárním podkladem je současný `record_history_cubit.dart` a jeho přesný zdrojový otisk v [referenci](../reference/mobile/denik-cubit.md). Všechny popsané číselné hranice jsou pravidla implementace; zkoušky nepotvrzují úplnost skutečné databáze nebo serveru.

<a id="calc-history-date-range"></a>
## CALC-HISTORY-DATE-RANGE — časový rozsah

**Vstupy:** počet dní nebo dvě data, předaný čas `now`, uložená předvolba a režim hledání. **Výstup:** `dateFrom`, `dateTo` a příznak režimu pro DAO dotazy.

| Větev | Přesné pravidlo |
|---|---|
| Dnes (`days == 1`) | Místní půlnoc dne podle kalendářních komponent `now`. |
| Jiný počet dní | `now.subtract(Duration(days: days))`, zachování časové složky podle výsledku odečtu. |
| Horní mez dne | `DateTime(year, month, day, 23, 59, 59, 999)`, další mikrosekundy 0. |
| Vlastní interval | Po převodu na místní půlnoci prohodit obrácené dny, konec druhého dne stejným helperem. |
| Zapnutí hledání | Uložit původní interval, začít rokem 2000, skončit koncem dneška. |
| Vypnutí hledání | Kladnou předvolbu přepočítat z nového nynějšího času; jinak obnovit uložený vlastní interval, pokud existuje. |

Například syntetický čas 24. 10. 2026 14:35:12,456789 dává pro Dnes začátek 24. 10. v 00:00 a pro tři dny začátek 21. 10. v 14:35:12,456789. Vlastní obrácená volba 24.–20. 10. dává 20. 10. 00:00 až 24. 10. 23:59:59,999. Tyto konkrétní výstupy byly vykonány v izolované sadě; nejde o osobní historii.

**Invarianty a meze:** helpery nevolají předem `toLocal`, ale vytvářejí místní čas z komponent vstupu. Neověřují kladnost počtu dní ani UI mez 365 dní. Konec na milisekundě 999 není poslední teoretická mikrosekunda dne. Výběr vlastního období během aktivního hledání nepřepíše předhledací snapshot, takže jeho ukončení může obnovit starší interval. Také tato posloupnost byla vykonána s RAM DAO. Pravidlo nevaliduje léčebný režim a nemění uložené časy událostí.

**Implementace:** `zacatekDne`, `konecDne`, `rozsahPresetu`, `rozsahVlastni`, `setPreset`, `setCustomRange`, `setSearching`. **Ověření:** konkrétní výsledky z 52 případů řadiče; UI kalendář a skutečné SQL hranice nebyly spuštěné. **Odborný původ:** vlastní technické pravidlo výběru období, bez tvrzení o klinickém doporučení.

<a id="calc-history-feed-state"></a>
## CALC-HISTORY-FEED-STATE — viditelné položky a chyba

**Vstupy:** sedm typových příznaků, období, `isSearching`, `noteOnly`, výsledky nebo výjimka DAO. **Výstup:** `items`, `isLoading`, `error`.

Řadič načítá postupně, nikoli atomicky: inzulin → jídla → léčba hypo → tlak → HbA1c → váha → volitelná ruční glykémie. Jídla mají požadovaný limit **500**, při hledání **5 000**. Seznam se řadí sestupně podle vlastního času události; shodný čas nemá druhý řadicí klíč. Poznámkový filtr požaduje nenull text s neprázdným trim. Ruční glykémie jím neprojde. Následný textový filtr a skrytí prostřiků patří jiné vrstvě, takže tato položková sada ani počet Nalezeno nejsou počet všech serverových dat.

Při chybě se nepublikuje částečný nový seznam, ponechají se staré `items`, načítání se vypne a uloží se text chyby. Page ji nemá ve vlastní samostatné chybové větvi. `copyWith` při vynechaném argumentu `error` chybu maže; to není důkaz následného úspěšného načtení.

**Souběh:** období je zachycené ze začátku běhu, zatímco další příznaky se čtou průběžně. Bez čísla požadavku nebo závěrečné kontroly zastaralosti může starší pomalejší běh přepsat novější dokončený seznam. Izolovaný scénář s řízenými Future tento výsledek doložil. Zkouška používající RAM záznamník také prokázala pokus emitovat po zavření; neověřovala skutečnou reakci knihovny Bloc. Chyba nebo závod samy neprokazují změnu či odstranění serverové události.

**Implementace:** `loadData`, jeho porovnávací callback, `_hasNote`, stav a jeho `copyWith`. **Ověření:** sedm druhů, poznámky, volitelné DAO, zachování starého výsledku při chybě a řízené opačné pořadí dokončení. **Odborný původ:** vlastní technické pravidlo zobrazení, bez klinické platnosti odvozované z úspěšného běhu.

<a id="calc-history-search-import"></a>
## CALC-HISTORY-SEARCH-IMPORT — zpoždění a doplnění jídel

**Vstupy:** text dotazu, aktuální generace účtu, stav Cubitu, HTTP odpověď, existující lokální serverová ID a katalogový překlad. **Výstup:** doplněné chybějící události a případné opakované načtení.

Odklad je **400 ms**, minimální délka oříznutého dotazu ve veřejné debounced cestě **2 znaky**, požadovaný limit odpovědi **100**. Přímý testovací vstup minimální délku neověřuje. Nový timer ruší starý timer; nový síťový běh ruší starý token. Posluchač účtu ruší token, nikoli dosud čekající timer. Zavření ruší obojí. Pro délku výsledku neexistuje záruka, že klient dosáhl všech shod.

Status musí být 200. Payload smí být seznam nebo mapa s `results` či `items`. Před zpracováním a před každým řádkem se kontroluje aktuálnost generace a nezavřený Cubit. Import vyžaduje celočíselné ID, odmítá dva známé různé vlastníky, ponechává již existující serverové ID beze změny a smazané neexistující události nevytváří. Serverovou identitu katalogu překládá samostatnou službou; bezprostředně před insertem znovu ověří generaci. Nejde o update existujícího řádku ani o atomické zpracování celé odpovědi.

Náhradní vlastník je `server user_id ?? známé aktivní ID ?? 1`. Náhradní porce je 1, jednotka `ks`, název `Unknown`, při chybějícím čase aktuální okamžik. `mealId` používá výsledek překladače, při null číslo 0. Jde o technické fallbacky, nikoli potvrzené původní hodnoty. Pět nutričních snapshotů prochází původním `platneCislo`: nenumerické, nekonečné, `NaN` a záporné pole je neznámé; **0 je známá hodnota**. Podrobný význam živin má [výživová příručka](vyziva-snimky.md).

Chyba jednoho řádku může ukončit zbytek odpovědi, dříve vložené řádky ponechat a nevyvolat závěrečné obnovení. Chyby se pouze logují. Vymazání dotazu neodstraňuje již importované události. Kontrola generace před zahájením insertu není po celou dobu zápisu samostatnou atomickou SQL podmínkou.

**Implementace:** `searchServerDebounced`, `_searchServer`, `_upsertSearchResult`, `_aktivniUcet`, `close`, posluchač účtu a `platneCislo`. **Ověření:** syntetická zrušení, generační změna během čekání, známý/cizí/neznámý vlastník, existující/smazaný/chybějící řádek, neplatná prostřední položka a nutriční nula. Katalogový překladač, skutečný transport, SQL unikátnost a účetní přihlášení byly přiznané náhrady. **Odborný původ:** vlastní aplikační pravidlo importu, bez klinického či bezpečnostního odborného přezkumu.
