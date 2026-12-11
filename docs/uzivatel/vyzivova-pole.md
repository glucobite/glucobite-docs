# Vyplnit porci a nepovinné výživové údaje

[Uživatelská příručka](README.md) · [Katalog jídel](potraviny-a-katalog.md) · [Import](import-katalogu.md)

V katalogu můžete k jídlu uchovat výživové údaje pro opakované použití. Vztahují se k jeho **výchozí porci**. Založení nebo změna katalogové položky samo nezaznamenává, že jste jídlo snědli.

Otevřete **Menu → Katalog jídel → Přidat jídlo**, nebo otevřete detail existujícího jídla. Postup odpovídá přečtenému zdroji; skutečný průchod na telefonu nebyl při tvorbě dokumentace proveden. Dostupné vydání vymezuje [evidence verzí](../zmeny/vydani.md).

1. Vyplňte velikost a jednotku výchozí porce. Například 1 kus a 80 g jsou dvě různá vyjádření množství.
2. V samostatném poli sacharidů uveďte gramy sacharidů pro celou tuto porci. Neznámý údaj ponechte prázdný; známou nulu zapište jako 0.
3. V sekci **Výživa (volitelné)** vyplňte údaje, které znáte. Neznámá pole není potřeba nahrazovat nulami.
4. Opravte pole s chybovým textem a zkontrolujte, že všechna čísla popisují stejnou výchozí porci.
5. Změny potvrďte **Uložit**. Ověřte údaje po opětovném otevření položky; místní uložení samo nepotvrzuje dokončenou synchronizaci.

| Pole | Co zadat |
|---|---|
| Energie (kcal) | Energii na výchozí porci, v kilokaloriích |
| Bílkoviny (g) | Gramy bílkovin na výchozí porci |
| Tuky (g) | Gramy tuků na výchozí porci |
| Vláknina (g) | Gramy vlákniny na výchozí porci |
| Hmotnost porce (g) | Hmotnost celé výchozí porce, i když je hlavní jednotkou například kus |

Pokud máte údaje na 100 g a vaše výchozí porce má 80 g, nepřepisujte je do této sekce beze změny: sekce očekává údaje právě na 80 g. Samotné vyplnění hmotnosti ostatní pole automaticky nepřepočítá. Při výběru výrobku z databáze používá aplikace zvláštní [nutriční kartu s přepočtem](potraviny-a-katalog.md).

## Čárka, tečka, prázdné pole a nula

Desetinnou čárku i tečku lze zadat: 0,5 a 0.5 mají stejný význam. Zápis musí být dokončený; například 12, je zatím neplatný. Nepoužívejte oddělovače tisíců, znaménko plus ani vědecký zápis jako 1e-7.

Prázdné výživové pole znamená **nevím**. Nula u energie, bílkovin, tuků, vlákniny nebo sacharidů znamená **znám hodnotu a je nulová**. Hmotnost porce a hlavní množství porce musí být při vyplnění kladné.

Technické meze nepovinné sekce jsou 5000 kcal, 2000 g pro každou z bílkovin/tuků/vlákniny a 5000 g pro hmotnost porce. Aplikace tímto formulářem nekontroluje, zda údaje dávají smysl navzájem. Nejde o doporučené množství.

## Když uložení není dostupné

| Co vidíte | Co zkontrolovat |
|---|---|
| „Zadejte kladné číslo, např. 0,5“ | Dokončený desetinný zápis, žádné znaménko ani písmena. U hmotnosti nesmí být nula. |
| „Nejvýš …“ | Jednotku, velikost referenční porce a uvedenou horní mez. |
| Chybu u velmi malého čísla už při otevření | Pokud se zobrazilo například 1e-7, přepište tutéž hodnotu desetinně, tedy 0,0000001. Je to doložené omezení formátu pole. |
| Zmizelou položku v krátkém výživovém souhrnu | Neznámé údaje se vynechávají. Jejich nepřítomnost neznamená nulu. |
| Méně desetinných míst v souhrnu | Souhrn zaokrouhluje pro zobrazení. Detail pole zachovává uloženou přesnost. |

Výživová sekce sama nic neukládá a neprovádí výpočet dávky. Její role při vzniku konkrétního záznamu je popsaná v [průchodu jídlem a návrhem](jidlo-a-navrh.md); podrobnosti validace uvádí [technická kapitola](../technika/cisla-a-vyzivovy-formular.md).
