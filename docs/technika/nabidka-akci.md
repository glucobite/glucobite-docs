# Nabídka akcí: osobní rozvržení a editor

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/nabidka-akci.md) · [Úplná reference](../reference/mobile/nabidka-akci.md) · [Úklid účtu](uklid-uctu.md)

Vlastník: mobil / navigace. Platnost: současný zdrojový snímek a [evidence vydání](../zmeny/vydani.md). Rozvržení nabídky plus je místní prezentační nastavení. Model vybírá pořadí a viditelnost, widget je vykresluje, společná fabAkceDefinice sestavuje devět akcí a MainScaffold dodává zavření i otevření cílů. Výpočet dávky, alarmy ani synchronizace zdravotních záznamů nejsou součástí ukládání tohoto rozvržení.

## Tok při otevření a změně

```mermaid
sequenceDiagram
    participant U as Uživatel
    participant M as MainScaffold
    participant P as SharedPreferences
    participant S as FabAkceSheet
    U->>M: otevřít plus
    M->>P: načíst rozvržení a označit tip
    M->>S: devět definic, rozvržení, tip
    U->>S: přesun nebo oko
    S->>S: změnit lokální rozvržení
    S->>M: onZmena(next)
    M->>P: zahájit zápis bez čekání UI
    U->>S: Hotovo
    S->>S: ukončit editaci, zachovat rozvržení
```

`_openActionSheet` začíná výchozím pořadím a vypnutým tipem. Chyba získání prefs, čtení nebo zpracování nastavení má tolerantní větev; po načítání kontroluje mounted a pak otevře modální list. Pokud prefs nebyly vůbec získány, editor stále funguje místně, ale rodičův onZmena nemá kam zapisovat.

Společná factory připraví každé dlaždici obsluhu, která nejprve zavře modal a pak předá otevření cíle hlavnímu rámci. Hypo předá `cgmValue: null`, Pero zavolá pomocníka skenu. Ostatní cíle jsou `/blood-pressure`, `/manual-glucose`, `/insulin-entry`, `/korekce`, `/quick-add`, `/meal-ai` a `/meal-manual`. Samotný callback nevytváří dávku, jídlo ani záznam léčby.

## Model a normalizace

| Pravidlo | Skutečný význam |
|---|---|
| Stabilní ID | `hypo`, `tlak`, `glykemie`, `inzulin`, `korekce`, `pero`, `jidlo`, `jidlo_ai`, `jidlo_rucne`; překlad názvu je nemění. |
| Chráněná položka | Pouze `hypo` není možné skrýt; stále ji lze přesunout. |
| Široký řádek | Pouze `korekce`; před ní se případný lichý řádek dokončí. Model ostatní páruje po dvou; vykreslení je při velkém písmu skládá pod sebe. |
| Duplicity v order | První známý výskyt zůstane, další se vynechají. |
| Neznámé ID nebo jiný typ | V order/hidden se ignoruje. |
| Chybějící známé ID | Doplní se na konec ve výchozím pořadí. |
| Skryté položky | Všechna známá povolená ID z hidden, i když původně chyběla v order. Doplněná položka tedy nemusí být viditelná. |
| Verze JSON | Writer uvádí `v: 1`; reader hodnotu `v` nekontroluje. |
| Vadný JSON či neobjekt | `decode` vrací výchozí pořadí bez skrytých položek. Čtecí služba zachytí i chybu typu prefs. |

Například `{"order":["hypo"],"hidden":["jidlo_ai"]}` doplní všech devět známých ID, ale Jídlo s AI bude skryté. Příslib, že každé doplněné ID je vždy viditelné, zde neplatí. Hypo zůstává chráněné také při podvrženém `hidden:["hypo"]`.

Veřejné konstruktory z JSON a kopírovací operace vracejí neměnitelné listy a množiny. Hodnotová rovnost porovnává pořadí i skrytou množinu. Hash zahrnuje pouze velikost skryté množiny, takže rozdílné stejně velké množiny mohou mít stejný hash; následné `==` je rozliší.

## Přesuny a zobrazení

Model `presun(oldIndex,newIndex)` přijímá index před odebráním. Při pohybu dopředu jej zmenší o jednu, ořízne do rozsahu a vrátí this při neúčinném přesunu. Nový callback seznamu `onReorderItem` poskytuje index po odebrání, proto UI při přesunu dopředu přičítá jednu. Šipka nahoru předá index−1, dolů index+2. Všechny 81 kombinací devíti výchozích a cílových pozic byly porovnány s nezávisle složeným očekáváním.

Běžná nabídka filtruje viditelné ID i podle přítomných definic. Editor naopak pracuje s celým pořadím a u chybějící definice vrátí prázdný keyed widget. MainScaffold v současném zapojení dodává všech devět definic. Záruka Hypo v modelu tedy není obecnou zárukou vykreslení při libovolně poškozeném calleru widgetu.

Mapa definic používá ID jako klíč; při duplicitě vyhraje poslední definice. Patička skrytých počítá účinně skrytá ID modelu, nikoli počet existujících definic. Tyto vlastnosti jsou rozhraním widgetu, nikoli dalšími volbami pro uživatele.

## Životní cyklus editoru

Stav převezme počáteční rozvržení jednou; není zde `didUpdateWidget` pro pozdější cizí aktualizaci. `_zmen` ignoruje hodnotově stejný výsledek, jinak nejprve změní lokální stav a až potom zavolá rodiče. Výjimka rodičova callbacku se propustí po místní změně.

AnimationController se vytvoří v `initState` s periodou 260 ms a vždy uvolní v dispose. Zapnutí úprav je chráněné proti opakovanému vstupu, vyžádá haptickou odezvu a spustí vratnou animaci jen při tehdy vypnutém omezení animací. Samostatné přehodnocení už běžící animace při změně systémové preference tu není. Náklon střídá směr podle řádku a dosahuje přibližně ±0,49°. Při zastavení je nulový.

**Hotovo** zastaví animaci, nastaví ji na nulu a přepne zpět na běžnou nabídku. Neukládá ani nezavírá modal. **Obnovit výchozí** předá výchozí model do běžné změnové cesty bez potvrzovacího dialogu. Nevrací spotřebu tipu a nesahá na rozvržení Přehledu.

## Ukládání a jeho hranice

| Klíč | Obsah, výchozí stav a účinnost |
|---|---|
| `fab_akce_poradi_v1` | JSON text `{v,order,hidden}`. Chybějící/nečitelný znamená výchozí rozvržení. Načte se při otevření plus; editor své změny ukazuje ihned. |
| `fab_akce_tip_zobrazen` | Bool. Chybějící znamená dosud nenabídnutý tip; při prvním zpracování se zapisuje true. |

Výchozí rozvržení se ukládá odstraněním klíče. Jiná hodnota se zapisuje jako JSON. Budoucí změna výchozího pořadí se proto může projevit i uživateli, který dříve nic neupravoval. Oba klíče patří do osobního úklidu při změně účtu; nejsou v této službě synchronizované na server.

Služba čeká na svůj jednotlivý zápis, ale rodič ji volá bez await. Výjimku loguje a pohltí, návratový false ze setteru ignoruje. Není zde potvrzení persistence, rollback UI ani čekání při zavření. Syntetická chyba i false zachovaly původní uložená data, zatímco editor mohl dál zobrazovat novou hodnotu. Při souběhu dvou řízeně opožděných zápisů se mohl později dokončit starší: služba nemá vlastní řazení. To prokazuje absenci ochrany v této vrstvě, nikoli konkrétní plánování skutečného Android pluginu.

Tip se označuje **před** kontrolou mounted a otevřením modal listu. Zaniklá stránka nebo chyba otevření jej tedy mohou spotřebovat bez zobrazení. Naopak false při zápisu bool může vést k opakovanému nabídnutí tipu. Údaj znamená výsledek místního pokusu o zápis, nikoli potvrzené přečtení člověkem.

## Důkaz a meze

Provedeno **108/108** izolovaných kontrol původní logiky, úložiště, vybraných State metod/editorových callbacků a celé `_openActionSheet` včetně devíti definic a jejich akcí. Použity paměťové náhrady prefs, context, navigace, State, AnimationController, haptiky, NFC a rescue služby. Původní konstanty cest a klíčů byly převzaty ze zdrojů; skutečná klinická akce se nevykonala.

Build widgetů byl podrobně přečten, ale Flutter render, systémové tažení, čtečka obrazovky, zvětšené písmo, platformní preference a skutečné zavření modal listu nebyly spuštěny. Repozitářové widgetové testy byly přečteny pro rozsah; nejsou započítány jako zde provedený běh. Zdrojové otisky, přesné výřezy a datum jsou v pracovním protokolu.

[Přehled klíčů a jejich vlastnictví](../vyvoj/napojeni-prihlaseni-a-nabidky.md) propojuje rozvržení a jednorázový tip s úklidem při změně účtu.

[Aktuální rozložení při velkém písmu](pruvodce-a-stavove-texty.md#velké-písmo-v-nabídce-plus) používá scale(10)>=16 a modální useSafeArea; nezasahuje do pořadí ani akcí.

## Definice na jednom místě a chybějící položka

Aktuální `fab_akce_definice.dart` má všech devět produktových položek, sedm pevných tras a dvě zvláštní akce Hypo/Pero. [Hlavní rámec a cíle](hlavni-ramec-a-akce.md) oddělují vytvoření seznamu, zavření modalu a skutečné otevření. Pořadí uživatele se touto změnou nemění.

Běžná nabídka vypíše chybějící definice do technického logu a vynechá je; přímý renderer řádku vrací prázdný widget místo chyby nenull tvrzení. Nejde o automatickou obnovu ztracené akce ani o položku započítanou mezi uživatelem skryté. Původní buildery byly cíleně vykonány se záznamovými widgety při běžném i1,6násobném písmu. Nových 25runtime a4AST kontroly neopakují dřívější 108 a neprokazují Flutter render nebo skutečné gesto. [Aktuální reference](../reference/mobile/definice-rychlych-akci.md).
