# Čtení tabulek, vzorců, diagramů a obrázků

[Rozcestník](../README.md) · [Údržba dokumentace](udrzba-dokumentace.md) · [Slovník](../zacatek/slovnik.md)

Tato stránka ukazuje společný formát zdrojového Markdownu a místního webového náhledu. Nejde o léčebný příklad ani o snímek mobilní aplikace. Vydání odpovídá [dokumentovanému snímku V1](../zmeny/vydani.md); vlastníkem formátu je správce dokumentace.

## Tabulka a jednoduchý výpočet

Rozdíl mezi nulou a chybějícím údajem se zachovává ve všech příručkách:

| Příklad | Význam | Výpočet |
|---|---|---|
| 3 úspěšně ověřené odkazy ze 4 | Známý čitatel i jmenovatel | `100 × 3 / 4 = 75 %`. |
| 0 ověřených ze 4 | Známý nulový čitatel | `100 × 0 / 4 = 0 %`. |
| Počet všech odkazů není znám | Chybí jmenovatel | Podíl nelze určit; nenahrazuje se nulou. |

Obecný vztah je **p = 100 × n / N**, kde `n` je počet ověřených položek, `N > 0` počet všech položek a `p` podíl v procentech. Ukázkové počty nejsou souhrnem kontroly této dokumentace. V odborných kapitolách se navíc vždy uvádějí jednotky vstupů, výběr dat, hranice okna a pořadí omezení a zaokrouhlení.

Na úzké obrazovce lze širokou tabulkou posouvat vodorovně. Klávesnicí do ní přejdete tabulátorem; její obsah zůstává tabulkou, nikoli obrázkem.

## Diagram a jeho textový význam

```mermaid
flowchart LR
    A[Ověřený zdroj] --> B[Markdown kapitoly]
    B --> C[Vybraný snímek]
    C --> D[Místní webový náhled]
    C --> E[Zdrojové procházení]
```

Schéma říká, že obě čtenářská zobrazení vycházejí ze stejného vybraného snímku. Oprava patří do Markdown kapitoly. Diagram neslibuje automatickou publikaci; jednotlivé přenosy a jejich kontrola jsou popsány v [údržbě dokumentace](udrzba-dokumentace.md#výběr-pro-náhled-a-pozdější-publikaci).

Pod diagramem v náhledu lze otevřít jeho textovou podobu. Základní syntaxe je přenositelná do prostředí podporujícího bloky Mermaid, včetně GitHubu. Skutečné soukromé vydání nebylo kvůli ověření této ukázky zveřejněno. [Dokumentace Mermaid k vložení a vykreslování](https://mermaid.js.org/intro/getting-started.html).

## Skutečný snímek místního náhledu

![Rozcestník místního náhledu dokumentace: vlevo příručky, nahoře hledání a uprostřed výběr čtenářské cesty.](../media/nahled-dokumentace.png)

Obrázek zachycuje dokumentační rozcestník při lokální kontrole 7. října 2026 v prohlížeči Chrome, okno 1440 × 1000 obrazových bodů, čeština, světlé téma a výchozí velikost písma. Neobsahuje účet, zdravotní data ani soukromou adresu. Je to snímek dokumentačního webu; není důkazem průchodu GlucoBite na telefonu. Navigace a rozsah kapitol se při dalším zpracování mohou rozšířit.

## Odkazy a opravy

[Interní odkaz na hlavní rozcestník](../README.md) vede uvnitř stejného vydání. [Odkaz na postup opravy](udrzba-dokumentace.md#oprava-stranky) míří na stabilní kotvu. Externí citace výše otevírá původní odborný nebo technický zdroj a není součástí místní dokumentace.

V rámci kontroly formátu se odděluje dostupnost cíle odkazu, správnost kotvy, čitelnost zobrazení a věcná správnost tvrzení. Funkční odkaz sám nezaručuje, že zdroj podporuje všechna tvrzení stránky.
