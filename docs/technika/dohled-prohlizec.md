# Časy, trendy a souhrnný stav v prohlížeči

[Technická příručka](README.md) · [Ovládání](../dohled/ovladani.md) · [Reference všech funkcí](../reference/dohled/browser.md) · [Serverový hlídač](dohled-hlidac.md)

Server dohledu připraví stránku, její data a veřejnou část provozních pravidel. Soubor dashboard.js pak v otevřeném dokumentu upraví časy, připojí obnovení a kopírování, dopočítá trendy a sestaví horní pruh. Sám se nedotazuje backendu a neposílá provozní upozornění. Platnost se vztahuje ke [zdrojovému snímku](../zmeny/vydani.md); skutečný stav instalace se musí doložit zvlášť.

## Pořadí a závislosti

```mermaid
flowchart TD
  A[HTML od serveru a JSON pravidel] --> B{Pravidla existují a jsou platný JSON?}
  B -- ne --> X[Další inicializace se neprovede]
  B -- ano --> C[Časy a sekundový přepočet stáří]
  C --> D[Volba obnovy v místním úložišti]
  D --> E[Obsluha kopírování]
  E --> F[Srovnání denních řad]
  F --> G[Signály aktuální stránky]
  G --> H[Horní pruh]
```

Pravidla vkládá base.html z policy.browser_policy. Skript převezme množiny kritických a varovných stavů, mez nulového párování, počet cyklů a interval obnovy. healthyStates nepoužívá; shadowStallCycles sice převezme, ale při lokálním výpočtu nepoužije. Object.freeze chrání vlastnosti obalu, nikoli obsah vložených Set.

Chybějící pravidla nebo syntakticky vadný JSON znamenají tichý návrat. Tvar platného JSON nemá úplnou validaci. Další chyby se obecně nezachytávají: zákaz localStorage může ukončit inicializaci po založení sekundového časovače a před trendy i horním pruhem. Chybějící cílový element trendu může obdobně zastavit pozdější souhrn. Nejde o novou chybu přihlášení nebo důkaz výpadku backendu.

## Tři různé práce s časem

| Oblast | Skutečný postup |
|---|---|
| Absolutní čas | Date z datetime, poté Intl cs-CZ, Europe/Prague, datum i čas medium. Neplatný vstup ponechá původní text. |
| Stáří v liště | Každou sekundu rozdíl od Date.now; pod 60 s sekundy, pod 3600 s minuty, dále hodiny. Budoucí čas se ořízne na 0. Neplatný může zobrazit před NaN h. |
| Den pro trend | Prvních deset znaků as_of se doplní na poledne UTC. Čas a offset původního bodu se při denním zařazení ignorují. |

Absolutní časy správně využívají letní či zimní posun konkrétního okamžiku. Zkratka zóny v liště je naproti tomu určena při otevření stránky a dále se neobnovuje. Atribut data-time-style se v tomto skriptu nevyhodnocuje, takže i prvek označený stylem date dostane datum s časem. Relativní čas neznamená nové stažení dat; čerstvost podkladů se čte u zdroje.

## Obnovení a kopírování

Volba obnovy se uchovává pod glucobite-dashboard-auto-refresh v localStorage daného originu a profilu prohlížeče. Pouze uložený text on ji zapne; jiná hodnota znamená vypnutí. Inicializace i každá změna nejprve zruší starý interval, případně založí nový s aktuálně pevnými 60000 ms a uloží on/off. Obnovuje celou aktuální URL včetně query, takže na rozdíl od odkazu Obnovit v HTML zachová parametr historie. Zákaz úložiště není ošetřen; jeho skutečné chování závisí na prohlížeči.

Kopírování čte pouze textContent cíle z data-copy-target a zapisuje do schránky. Nevykoná příkaz. Chybějící cíl nebo schránka okamžitě ukáže Označ text ručně bez návratového časovače. Po skutečném pokusu o zápis se ukáže Zkopírováno nebo stejná náhradní výzva a po2,5 s se text vrátí na Kopírovat. Opakovaná kliknutí nejsou zamčená a mohou mít více časovačů.

## Výpočet srovnání období

**CALC-DASHBOARD-TREND.** Vstupem je denní řada z již sestavené stránky a klíč metriky. Není to přepočet z jednotlivých pacientských měření. Rozhodující je poslední platné datum v řadě, nikoli dnešní datum počítače. Pro délku d je aktuální okno od E−(d−1) do E a předchozí od E−(2d−1) do E−d, všechny hranice včetně. Uživatelské trendové panely používají d=7 nebo 30.

Příklad: pro poslední den 14. října a sedmidenní okno se srovnává 8.–14. říjen s1.–7. říjnem. Když řada končí starým datem, jsou stará i obě srovnávaná období. Chybějící dny se nedoplňují a duplicitní den zůstane více body.

Přijímají se jen konečné hodnoty typu number. Null, bool, číselný text, NaN a nekonečno se vynechají; záporné číslo projde. V každém okně stačí jediná přijatá hodnota. U účtů se vezme poslední konečná hodnota, u stínových metrik nevážený průměr bodů. Poslední bod s null tedy nebrání použití starší známé hodnoty téhož okna. Průměr denních metrik není automaticky metrika všech původních vzorků.

Pro hodnotu C v aktuálním a P v předchozím okně je rozdíl Δ=C−P a procentní změna 100×Δ/|P|. Při P=0 procento chybí; nejde o0 %. Bez čísel v jednom okně se žádný nový trend nevykreslí a zůstane původní náhradní text. Syntetické P=2,C=4 dává +2 a +100 %, P=−2,C=2 dává +4 a +200 %. Znaménko absolutního rozdílu určuje šipku; rozdíl se zobrazí na dvě desetinná místa, procento na jedno.

Zelená znamená změnu ve směru uvedeném šablonou: higher považuje za zlepšení růst, jiná hodnota pokles. Nulový rozdíl je neutrální. Chybí statistický test, požadavek na plné období i vážení počtem podkladových měření. Tuto barvu nelze vydávat za klinickou významnost změny.

## Horní pruh a párování

Skript nejprve sesbírá všechny data-alert-state, potom všechny .status-badge s první třídou state- a nakonec případný lokální signál Modelu A. Nejde o jediné pořadí všech prvků v DOM. U odznaku se vysvětlení bere z aria-label, u atributu z data-alert-label; prázdný popisek se nahradí slovem komponenta. Verze označené .patient-flag se do seznamu samy nepřidávají.

| Výsledek | Stavové klíče |
|---|---|
| Kritický | critical, conflict, down, error, failed, rolled_back |
| Varovný | degraded, not_instrumented, stale, unknown |
| Samy nerozhodnou | například not_started, not_configured, off, armed, configured, misconfigured, suppressed nebo neznámý klíč |

První kritický signál má přednost před kterýmkoli varovným; bez kritického se použije první varovný. Pokud není ani jeden, pruh se stane zeleným. To potvrzuje pouze absenci vybraného signálu na této stránce. Ani známý odznak misconfigured/suppressed sám není v uvedených množinách; konkrétní stránka může dodat ještě jiný související signál. Nevyvozujte z barvy zdraví všeho, co není zobrazeno.

Pokud existuje shadow-comparison-data, skript samostatně porovná sedmidenní paired_count. Musí existovat alespoň jedna konečná hodnota v obou oknech; součet aktuálních hodnot musí být≤0 a předchozí>0. Potom přidá failed s textem Model A přestal párovat. Úplně chybějící aktuální okno nezpůsobí náhradní nulu, ale jediná nula mezi ostatními chybějícími dny již podmínku splní. Text proto není důkaz úplného týdenního měření. Tato větev nemá cyklovou paměť ani poměrovou hysterezi [serverového hlídače](dohled-hlidac.md) a nic neodesílá.

## Ověření a hranice

Prošlo 97 izolovaných kontrol původního JavaScriptu v existujícím Node: stavové množiny, pořadí, časové hrany, schránka, obnova, chyby úložiště, dělení oken a ručně odvozené numerické příklady. DOM, časovače a schránka byly syntetické. Veřejná policy byla převzata ze současných konstant; samotný původní export policy je ověřen samostatně.

Tato kontrola nedokládá CSS čitelnost, vykreslení v konkrétním prohlížeči, oprávnění skutečné schránky ani přihlášený průchod. Grafy a exporty vlastní samostatný charts.js. Veškeré podklady byly pouze čteny a zápisy vznikly v dokumentační složce.
