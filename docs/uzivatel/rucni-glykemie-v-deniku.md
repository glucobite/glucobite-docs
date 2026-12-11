# Najít ručně zapsanou glykémii v Deníku

[Uživatelská příručka](README.md) · [Deník](denik.md) · [Zadat ruční měření](senzory.md#zadat-glykémii-ručně) · [Platnost vydání](../zmeny/vydani.md)

V Deníku lze zkontrolovat dříve zapsané měření glukometrem a jeho místní stav odeslání. Současný zdrojový tok přidává nabídku úpravy hodnoty a smazání popsanou níže; její dostupnost ve své instalaci poznáte podle nabídky řádku.

Původní zobrazení řádku a filtru bylo doloženo pro **APK 1.26.0+36**: sestavení 9. října 2026 v 11:49 a hlášená instalace ve 14:08. Tato starší evidence sama nepotvrzuje dnešní editor ani jeho instalaci. Nový průchod na telefonu se při této dokumentaci neprovedl.

## Postup

1. Otevřete dolní záložku **Deník**.
2. Vyberte období, do kterého měření patří. Nejprve vymažte případné hledání.
3. Ponechte zapnutý filtr **🧪 Ruční glykémie**. Ve výchozím stavu je zapnutý.
4. V seznamu najděte dlaždici **ruční měření**. Ukazuje čas a hodnotu na jedno desetinné místo s jednotkou **mmol/L**. Řadí se podle času mezi ostatní události.
5. Klepněte na řádek nebo jej dlouze podržte. Zobrazí se nabídka se stavem odeslání a dostupnými akcemi popsanými níže.

Dlaždice nezakládá nové měření. Novou skutečně naměřenou hodnotu zadávejte samostatně přes [formulář ruční glykémie](senzory.md#zadat-glykémii-ručně).

## Co znamená stav odeslání

| Zpráva | Význam |
|---|---|
| **Záznam je odeslaný na server.** | Místní záznam má stav synchronizováno. |
| **Záznam je uložený v telefonu a čeká na odeslání na server.** | Místní uložení se podařilo, dokončené odeslání zatím není potvrzené. |
| **Změna je uložená v telefonu a čeká na odeslání na server.** | Místní stav čekající opravy nebo smazání; nejde o nové potvrzení serveru. |
| **Server hodnotu odmítl — záznam zůstává jen v telefonu.** | Je evidováno odmítnutí; samotné opakované otevření řádku jej neopraví. |
| **Stav odeslání na server nevíme.** | Stav neodpovídá žádné z předchozích rozpoznaných hodnot; nelze tvrdit úspěšné odeslání. |

Zpráva vychází z místního stavu záznamu. Otevření informace neprovádí nezávislé nové čtení serveru.

## Úprava a smazání

1. Klepněte na ruční měření nebo jej dlouze podržte. Otevře se nabídka se stavem odeslání, **Upravit hodnotu** a **Smazat**.
2. Pro opravu zvolte **Upravit hodnotu**. Editor předvyplní dosavadní číslo. Přijímá čárku i tečku, normalizuje hodnotu na jedno desetinné místo a poté ověřuje softwarové rozmezí **1,0–25,0 mmol/L**. Čas tímto editorem nezadáváte. Nejde o doporučené cílové rozmezí glykémie.
3. Stiskněte **Uložit** nebo odešlete pole klávesnicí. Běžný neplatný vstup ponechá dialog otevřený s chybou. Tlačítko zůstává dostupné pro další pokus. Zrušení editoru nic neukládá.
4. Zpráva **Hodnota upravena** znamená místní výsledek. Aplikace potom požádá o obnovení seznamu a synchronizaci na pozadí. Ověřte hodnotu a následný stav změny; nejde o nezávislé potvrzení serveru.
5. Pro odstranění zvolte **Smazat → Smazat ruční glykémii? → Smazat**. Potvrzení ukazuje hodnotu a místní datum/čas. Zrušení před potvrzením nemaže. Zpráva **Ruční glykémie smazána** je opět místní výsledek; přenos má vlastní pravidla a může selhat.

Dialog upozorňuje, že dřívější návrhy, které hodnotu již použily, se zpětně nepřepočítají. Tato kapitola popisuje ovládání a zobrazené upozornění; nově neověřuje historické kalkulace. Pokud se objeví zpráva, že záznam už nelze upravit, nepočítejte s úspěšnou změnou. Chybějící editor nebo zpráva také nejsou potvrzením zápisu. Možnost změny závisí na dostupném místním úložišti a stavu záznamu.

Novou naměřenou hodnotu nadále zakládejte samostatným formulářem. Pro opravu existujícího záznamu použijte nabídku tohoto řádku; opětovné založení stejného měření ji nenahrazuje. [Technické souvislosti a meze](../technika/rucni-glykemie-historie-editor.md) oddělují místní změnu od serverového přenosu.

## Když měření chybí

- Ověřte verzi aplikace, období a zapnutí filtru ruční glykémie.
- Vypněte filtr **Poznámka**. Ruční glykémie nemá poznámkové pole a tento filtr ji proto vynechá.
- Vymažte hledání. Hledání Deníku není obecné vyhledávání všech druhů měření.
- Průběžné senzorové body se do této části Deníku nepřidávají. Nejde o alternativní úplný seznam CGM.
- Kalibrační body a místně označené smazané záznamy se nezobrazují. Prázdný výsledek filtru není potvrzení smazání dat na serveru.

Přesné filtrování vybírá zdroj `manual`, neodstraněné a nekalibrační záznamy včetně obou časových hranic. Změna filtru je pouze změnou zobrazení.

## Stav kontroly

Původní popis zobrazení a filtru má kontrolu z 9. října. Nabídka úpravy a smazání byla doplněna podle současného zdroje a příslušných omezených návazností. Staré filtry a jejich celkový výběr se tímto znovu neposuzovaly. Nový skutečný průchod na telefonu, vykreslení, přenos ani screenshot v tomto běhu neproběhly.
