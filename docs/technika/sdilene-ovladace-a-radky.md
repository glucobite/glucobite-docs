# Společné řádky, tlačítka, karty a volba stavu

[Technická příručka](README.md) · [23 úplných karet](../reference/mobile/sdilene-ovladace-a-radky.md) · [Téma a pevné tokeny](tema-a-design-tokeny.md) · [Přehledové UI](prehled-ui-legenda-tir-hodnota-stitek.md)

## Co tato vrstva zajišťuje

Komponenty ve složce `presentation/widgets/ds` odstraňují opakované skládání stejného vzhledu. `DsListRow` představuje záznam se dvěma textovými částmi, `MenuRow` položku rozcestníku, `AppButton` akční tlačítko, `AppToggle` řízený přepínač, `AppCard` obal libovolného obsahu, `AppChip` stav volby filtru a `SectionLabel` nadpis sekce. Samotná komponenta nečte senzor, účet, databázi ani server. Nevyvozuje správnost nebo aktuálnost zdravotního údaje z barvy.

Všechny vlastní třídy jsou `StatelessWidget`. Konfiguraci drží ve `final` polích; vlastní controller, stream, předplatné, timer nebo `setState` tu není. Animované potomky přepínače dostávají konkrétní konfigurační hodnoty a deklarované trvání, nikoli příkaz uložit preference. Vydaný APK, telefonní gesta, font, rozvržení a kontrast nebyly v tomto rozsahu zkoušeny.

## Dosažitelnost a odpovědnost volajících

Barrel `ds.dart` exportuje všechny zde popsané soubory. `DsListRow` je přímo použit v Přehledu pro připravené texty záznamů. Příklad dávkového řádku předává ikonu, title, složené meta a již připravené časové popisky. Samotný řádek nerozhoduje, zda jde o dávku proplachu; případnou průhlednost nastavuje jeho rodič.

`MenuRow` v Menu dostává lokalizovaný title a konkrétní `context.push`, například pro profil nebo senzor. `SectionLabel` dostává lokalizovaný název sekce. Účetní `AppCard` v Menu předává navigaci na účet, zatímco Syai karta ve stejném obalu vkládá vlastní stavový obsah. Z obalu proto nelze odvozovat jednotnou trasu, přihlášení nebo přístupové oprávnění.

`AppButton` má nalezené přímé použití na párovací stránce Garminu. Text je `Páruji…` při `_claiming`, jinak `Spárovat`. Callback je `null`, pokud párování právě běží nebo kód není kompletní. Tuto podmínku vlastní stránka; tlačítko samo nezná kód, počet pokusů, server ani výsledek párování. Nemá parametr busy ani vestavěný spinner. Pokud jiný volající předá callback trvale, komponenta jej sama proti opakovaným tapům nezamkne.

`AppChip` v historii záznamů dostává například `state.showInsulin` a callback `cubit.toggleFilter(RecordType.insulin)`. Stav filtru a skutečné filtrování patří cubitu. Vodorovný posun filtračního pásu patří stránce. Přepínač `AppToggle` je exportovaný, ale při literálním hledání v celém `mobile/lib` nebyl nalezen jeho externí constructor caller. Jeho smlouva je proto popsána jako dostupná sdílená komponenta, bez vymyšlené cesty v Nastavení.

## Zobrazený stav a povolená akce jsou samostatné vstupy

| Komponenta | Co určuje vzhled | Co určuje vlastní tap akci | Co komponenta sama nemění |
|---|---|---|---|
| `AppButton` | `variant`, barvy, text, ikona | `onPressed` | Probíhající operaci a výsledek |
| `AppToggle` | `value` | `onChanged` | Uloženou nebo nadřazenou bool hodnotu |
| `AppChip` | `active`, ikona, text | `onTap` | Vybraný filtr |
| `AppCard` | Plocha, gradient, rámeček, child | `onTap` pro obal | Akce uvnitř child |
| `DsListRow` | Předané řetězce a ikona | `onTap`, jinak bez vlastního InkWell | Jednotku, čas a doménový záznam |
| `MenuRow` | Texty, ikona, trailing/šipka | `onTap` předané InkWell | Navigační historii nebo stav trailing |

Null callback se zde nepřekládá na zvláštní zeslabenou paletu. Aktivně vypadající čip může mít `onTap=null`; zapnutý přepínač může mít `onChanged=null`. `MenuRow` ponechá výchozí šipku i bez callbacku. Naopak `AppCard(onTap:null)` může obsahovat funkční tlačítko: absence akce obalu nevypíná podstrom. Tato skutečnost neprokazuje vadu konkrétní obrazovky; přesný případ závisí na konfiguraci volajícího.

Callback přepínače předává negaci hodnoty zachycené v příslušné instanci. Při vstupu `false` po tapu pošle `true`, ale nemění původní `value`. Pokud rodič novou konfiguraci zatím nevytvoří, další tap může poslat znovu `true`. Zde není await, debounce ani ochrana před souběžnou nadřazenou prací. Dvě 200ms animace popisují změnu vzhledu, nikoli čas dokončení zápisu nebo dosaženou odezvu na telefonu.

## Text, chybějící údaje a čas

Řádky přijímají řetězce. `rightVal="0"` se zobrazí stejně jako jiný nenulový řetězec; komponenta nerozlišuje klinickou nulu, neznámý stav nebo převod jednotek. `time` a `time2` nejsou `DateTime`, nevztahuje se na ně vlastní časové pásmo a widget je automaticky nepřepočítává. Zastaralý předaný text se nestane čerstvým jeho zobrazením.

`meta`, `sub`, `rightVal`, `time` a `time2` se skrývají podle `null`, nikoli podle prázdnosti textu. `time2` se může zobrazit i bez `time`. U `DsListRow` zůstává před pravým sloupcem mezera, i když neobsahuje žádný popisek. `SectionLabel` mění text na velká písmena, ale text nepřekládá a nemá lokalizační lookup. Prázdný nadpis nechává Padding.

Řádky a tlačítko nastavují u některých textů `TextOverflow.ellipsis`, ale nedeklarují vlastní `maxLines`. Čip a nadpis sekce nemají vlastní ellipsis. Nelze z toho bez rodičovských omezení a renderu slíbit jediný řádek nebo chování všech délek překladů. `fullWidth` tlačítka přepíná `Row.mainAxisSize`, nikoli pevnou šířku zařízení.

## Vzhledové varianty a přednost vstupů

Primary tlačítko používá akcentní pozadí a jeho foreground; soft používá tlumenou plochu a rámeček; ghost transparentní pozadí a jiný rámeček. Override `color` ovlivní primary/soft, u ghost zůstane transparentní pozadí. `foregroundColor` přepíše text i ikonu, ale samo se nepřepočítává z nového pozadí. Vhodnost kombinace proto nelze vyvozovat z přítomnosti override parametru.

U karty má neprázdný `gradient` přednost před `color`; do dekorace se v takové větvi předá `color=null`. Poloměr rámečku není samostatná deklarace oříznutí veškerého child. `margin` je vnější odsazení, vlastní InkWell je uvnitř. Skutečné souřadnice tapu a výsledek gesture arény nebyly měřeny.

Aktivní čip vždy používá zaškrtnutí místo dodané ikony. Pro paletu rovnou `AccentPalette.copper` volí pevný tmavý foreground, pro ostatní palety `onAccent`. Tento výběr je přesná zdrojová větev, nikoli test kontrastu nebo univerzální posouzení přístupnosti. Výchozí barvy a poloměry poskytují [tokeny](tema-a-design-tokeny.md); akcent se čte z rozšíření aktuálního tématu s měděnou zálohou. Samotná barva zde není alarm nebo léčebné doporučení.

## Chyby a hranice ověření

Vlastní callbacky a build metody nemají try/catch, chybový návrat, retry nebo rollback. Selhání konkrétní operace proto musí popsat její vlastník. Tyto komponenty nezaručují úspěch navigace či uložení tím, že callback přijaly. Absence vlastního catch není tvrzení, že každá konfigurace nebo celé UI nikdy nevyhodí výjimku.

Příklady u všech [23 jednotlivých karet](../reference/mobile/sdilene-ovladace-a-radky.md) jsou konkrétní syntetické situace odvozené z doslova přečteného zdroje, označené **NOT_EXECUTED**. Neproběhl widget test, render, měření kontrastu, klávesové/čtečkové ovládání ani zkouška zařízení. Tento text dokládá současné smlouvy komponent; nepřezkoumává znovu navazující výpočty, celé obrazovky nebo obsah vydaného APK.
