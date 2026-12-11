# Obrazovky souhlasů a potvrzování rozhodnutí

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/souhlasy.md) · [Mobilní služby](souhlasy-mobil.md) · [Server](souhlasy-server.md)

Správa souhlasů nabízí šest běžných přepínačů a dva odkazy do darování: obecné darování a zvláštní souhlas pro těhotenství/cyklus. Odkaz sám nic neuděluje ani neodvolává. Samostatná stránka k rozhodnutí ukazuje konkrétní celé znění ze serveru. Obě cesty ukládají rozhodnutí přes stejnou repository, ale pracují s jinou informací o textu. Karta pozastavení, jednorázový dialog a připomínka pouze upozorňují; jejich zobrazení žádný souhlas neuděluje.

Vlastník: mobilní účet a souhlasy. Stav: úplná významová kontrola 101 symbolů pěti modulů, historických 74 kontrol vybraných původních řídicích metod; bez telefonu a Flutter renderu. Vydání určuje společná [evidence](../zmeny/vydani.md). Reference: [obě stránky](../reference/mobile/souhlasy-obrazovky.md), [odvolání a dopady](../reference/mobile/souhlasy-odvolani.md), [pozastavení](../reference/mobile/souhlasy-pozastaveni.md). Aktuální celý první modul (34 identit) byl 26. října 2026 znovu vyložen ze zdroje bez přehrání těchto kontrol. [Cyklus a testy verzí](souhlasy-cyklus-a-verze.md) jsou samostatný doplněk.

## Vstupy, stavy a navigace

| Plocha | Vstup | Co ukáže / provede |
|---|---|---|
| Souhlasy a soukromí dat | Nastavení, cesta /consents, úvod nebo pruh pozastavení | GET snapshot, šest přepínačů, dva odkazy darování, potřeby obnovy a pozastavení. Obnova volá nové načtení; načítací Center není vždy posuvný seznam. |
| Úvod Soukromí a vaše data | První místně neevidované nabídnutí | Obecné vysvětlení a cesta do správy. Rozumím i pouhé zavření eviduje dokončené nabídnutí, ne souhlas. |
| Stránka k rozhodnutí | Automatický prompt nebo ruční Zobrazit nové znění | Celý předaný text, verze a samostatná dvojice rozhodnutí pro každý účel. |
| Něco jsme pozastavili | Neprázdné stopped z načteného snapshotu | Názvy a důvody, tlačítko Potvrdit nové znění. |
| Aplikace teď neběží celá | Jednorázová nabídka pro neprázdné pozastavení | Názvy a cesta Zobrazit souhlasy; Teď ne pouze zavře dialog. |
| Aplikace neběží celá | Seznam pozastavení na přehledu | Počet pozastavených položek, klepnutí otevře správu. |

Stránka správy nejprve ukazuje načítání. Úspěch nahradí mapu granted, množinu needsReconsent a seznam stopped. Chyba nastaví obecnou zprávu o připojení a zakryje dosavadní obsah chybovou větví; staré kolekce se v paměti nemažou. Souběžná načtení nemají ochranu pořadovým číslem. Pořadí dokončení tedy může být významné. Cache textů se s každým novým snapshotem nezahazuje.

## Darovací odkazy a rozlišení cyklové kategorie

`data_donation` i `data_donation_cycle` mají cestu `/donation`; `_odkazNaStranku` používá vlastní snapshot a po návratu jej obnoví. Nevstupují do `_toggle`. Editor cyklu dělá PUT nastavení, celkové odvolání mění hlavní darovací účel a identitu. To samo nedokládá samostatný ovladač revoke aktuálního cyklového grantu. [Přesná podmínka a nález 848](souhlasy-cyklus-a-verze.md#hranice-samostatneho-odvolani-cyklu) se týkají doložených UI cest, nikoli absence obecného backendového API.

## Dvě cesty udělení

| Vlastnost | Přepínač v nastavení | Stránka konkrétního znění |
|---|---|---|
| Zobrazený obsah | Krátký místní popis účelu | Celé tělo konkrétní položky z promptu |
| Verze grant | Načtená verze účelu; při nedostupnosti fallback 5.0 | Per-purpose verze položky promptu |
| Jazyk | Aktuální jazyk aplikace, při chybě cs | Jazyk skutečně vráceného katalogu v promptu |
| Hash textu | Nepředává | Předává hash položky, pokud jej katalog obsahuje |
| Evidence místního rozhodnutí | Nevolá markDecided | Po API volá markDecided pro účel/verzi |
| Následné načtení | Úspěch sám nenačte nový snapshot | Po návratu z ručního otevření jej načte stránka správy |

Přepínač nejprve optimisticky změní místní hodnotu a zamkne pouze daný účel. Je-li katalog již dostupný v cache, znovu jej kvůli verzi nečte. Při chybě prvního načtení textů přesto může odeslat grant s5.0. Server potom rozhoduje podle své současné verze a nastavených kontrol; nelze tvrdit, že tato cesta vždy nejprve zobrazila celý aktuální text. Její popis není posouzením právní platnosti rozhodnutí.

Při výjimce se cache textů vyprázdní, přepínač se vrátí a zobrazí se chyba. Není tím prokázán rollback serveru: odpověď mohla zmizet po uložení. Je nutné nové načtení. Po úspěchu se naopak automaticky neobnoví needsReconsent/stopped, takže vedle přepnuté hodnoty může do obnovení zůstat stará karta.

Stránka konkrétního znění používá předaný prompt; sama při konfliktu nezískává nový katalog. Zobrazí nové celé tělo a případné **číslo** dřívější verze, nikoli její celé historické znění. Nadpis rozlišuje všechny neudělené položky, směs a všechny dříve udělené položky. Toto rozlišení vychází z původního promptu a po vyřízení části se nepřepočítá jen podle zbytku.

Po úspěšném grant/revoke následuje místní evidence rozhodnutí, odstranění položky a zpráva o výsledku. Po poslední položce se stránka zavře, jestliže Navigator dovoluje návrat. Rozhodnu se později pouze zavře stránku; neudělí rozhodnutí ani nevrátí čítače již evidovaného automatického nabídnutí. Identitou rozhodnuté položky je purpose, nikoli její pozice v seznamu.

Ruční otevření má ochranu proti souběhu a obchází četnost automatických výzev. Null ze služby vysvětluje stejnou větou o nenačteném znění i tehdy, kdy již nic nečeká. Není proto samostatným důkazem serverové poruchy. Znovunačtení po návratu pomáhá sladit přehled se serverem.

## Odvolání, odstoupení a chyby

```mermaid
flowchart TD
    A[Požadavek odvolání] --> B{Integrace?}
    B -->|ne| C[Místní vysvětlení dopadu]
    C -->|potvrzeno| D[První revoke bez zvláštního příznaku]
    C -->|zrušeno| X[Bez odvolání]
    B -->|ano| D
    D -->|úspěch| E[Hotovo]
    D -->|409 se správným kódem| F[Dialog konkrétního dopadu ze serveru]
    F -->|zrušeno| X
    F -->|potvrzeno| G[Druhý revoke s potvrzením zastavení sběru]
    G -->|úspěch| E
    D -->|jiná chyba| H[Chyba k vyřízení volajícím]
    G -->|chyba| H
```

Většina účelů má dialog Nechat zapnuté / Přesto odvolat. Integrace jej přeskočí a nejprve žádají server o skutečný dopad. Speciální dialog se otevře pouze pro status 409 a přesný kód revoke_stops_data_collection. Jiná 409, například konflikt verze, nesmí být potvrzena jako vypnutí sběru. Rozbalení přijímá error, detail a přímé tělo podle obsahu, ne podle jediné očekávané obálky.

Pokud člověk nepotvrdí druhý dialog, opakovaný požadavek se neodešle. Pokud druhý požadavek selže, neexistuje třetí automatické potvrzení. Neočekávané chyby se předají volajícímu. U běžného účelu zánik kontextu zabrání úvodnímu dialogu; u integrace může první API požadavek odejít i před kontrolou mounted. Kontext se kontroluje až při potřebě serverového dialogu.

Seznamy zastavi_se a nejiste jsou prioritní, pokud alespoň jeden obsahuje text. Starší mapa počtů slouží jen jako náhradní formát: kladné int znamená známý zdroj, záporné int nejistý, nula nic nepřidá. Číselný řetězec ani double se v této větvi nebere jako počet. Neznámý klíč dostane vlastní doslovný název, nikoli jméno jiné integrace. Bez konkrétního seznamu se ukáže obecné varování; absence jmen neznamená absenci následku.

Dialog výslovně rozlišuje zastavení dalšího sběru a ponechání historických zdravotních dat. U jediného zdroje glykémie upozorní na chybějící vstupy pro alarmy. Skutečný rozsah odpojování a jeho mezery určuje [serverová implementace](souhlasove-brany.md), nikoli široké místní popisky. Totéž platí pro tvrzení o tréninku, anonymitě a diagnostickém výmazu: přesný popis je v [bránách](souhlasove-brany.md) a [diagnostickém úložišti](diagnostika-vymaz.md).

Diagnostika neotevřeného dialogu posílá tvary obalů a omezená metadata, s responseBody:null. Její pomocník čte code pouze z detail, ačkoli rozhodovací parser umí i error. Asynchronní telemetrii nečeká; ochranný try tedy nesmí být vykládán jako univerzální zachycení všech pozdějších chyb Future.

## Pozastavení a jednorázový dialog

Automatická kontrola obnovy eviduje pokus o zobrazení a spouští připomínky před kontrolou připojeného kontextu. Čítač výzev proto není počet prokazatelně přečtených textů. Samostatná kontrola pozastavení dělá další GET snapshotu. Pro značku stavového dialogu se pokusí načíst globální verzi katalogu; při chybě textů použije 0.

Klíč appka_necela_dialog_vN obsahuje pouze globální verzi. Neobsahuje účet, účel ani seznam pozastavení. Chyba čtení preferencí dovolí nabídku. Značka true se ovšem zapisuje **před** showDialog a před poslední kontrolou mounted. Při selhání dialogu nebo zániku kontextu po zápisu může klíč zůstat spotřebovaný bez skutečného zobrazení. Chyba zápisu má opačný dopad: dialog se může opakovat.

Vnější maybeShowAppkaNecela při chybě vrací prázdný seznam. Volající tedy z tohoto návratu nerozliší žádné pozastavení a selhání kontroly či dialogu. Pruh s prázdným seznamem se skryje. Jeho absence proto není potvrzením plně dostupného zpracování; spolehlivější cestou je úspěšné nové načtení v nastavení. Zobrazit souhlasy otevírá běžnou správu a nic automaticky neuděluje.

Karta lhůty používá při nejkratším zbývajícím čase nejvýše dva dny výraznější barvu a ikonu časovače. Je to naléhavost administrativního rozhodnutí, nikoli zdravotní hodnocení. Uvádí celou politiku zastavitelných účelů, ne jen konkrétní čekající položky. Obecné věty o zachování alarmů znamenají, že tyto základní účely automatická lhůta nezastavuje; negarantují dostupný senzor, síť nebo telefonní oznámení.

## Rozsah ověření

Historických 74/74 kontrol pokrylo rozbalení chyb, starší a nové seznamy dopadů, obě odvolací cesty, zrušení, chyby, načtení UI stavu, cache/fallback verze, oba grant payloady, busy, nadpisy, konec rozhodování, lhůtové texty, pořadí automatického otevření a jednorázové značky. Původní řídicí těla běžela s výslovnými paměťovými závislostmi. Dialogové buildery a widgetové stromy se nevykreslovaly; skutečná navigace a přístupnost čekají na samostatný průchod. Důkazy platí pro původní uložené snímky, u ConsentsPage mimo jiné SHA `ae7b2d0cf277244eaae474cd57e8217bce881e71cfa1f7e70d3998b204f9d30a`. Nový současný SHA stránky ani změněný helper scrollování tím nebyly vykonány.

Injektovaná chyba služby markDecided v jednom scénáři ověřuje jen reakci volajícího na takovou závislost. Není důkazem obvyklé chyby skutečné služby, která vlastní chyby preferencí zachytává; její běh má samostatných 101 kontrol. Tyto dvě úrovně evidence se nezaměňují.
