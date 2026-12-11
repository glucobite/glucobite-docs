# CGM: život relace, opětovný start a prázdný displej

[Úplná reference 22 jednotek](../reference/mobile/cgm-relace-start-a-stari.md) · [Technická příručka](README.md) · [Kontrakty CGM](cgm-kontrakty-zdroje-registr.md) · [Zobrazení Přehledu](../medicina/zobrazeni-prehledu.md)

Když se telefon přihlašuje ke cloudovému CGM, může mezitím uživatel připojit jiné údaje nebo změnit účet GlucoBite. Když data nepřicházejí, může naopak zůstat poslední známý záznam. Aplikace proto odděluje platnost rozběhnutého požadavku od rozhodnutí při startu a od prezentace posledního údaje. Tato kapitola vysvětluje konkrétní spojení pěti malých modulů. Celé algoritmy přihlášení, výběru zdroje a alarmů zůstávají v jejich vlastních kapitolách.

Zdrojový stav byl přečten 5. listopadu 2026. Všechny příklady jsou **NOT_EXECUTED**: nejde o ověření účtu, cloudové služby, alarmů, klinické vhodnosti ani skutečného chování na telefonu.

## 1. Epocha jedné relace

Každá z obou cloudových služeb má vlastní `EpochaRelaceCgm`. V ní začíná soukromý `int _hodnota` na nule. `hodnota` vrací aktuální číslo, `nova()` jej synchronně zvýší a vrátí, `plati(int zachycena)` kontroluje pouze rovnost.

Přihlašovací metoda zachytí epochu před čekáním a po návratu z čekání ji může porovnat. Nové explicitní připojení nebo odpojení mezitím zvýší číslo; starší odpověď potom nemusí patřit nové relaci. Ve vybraných návaznostech LLU se číslo mění při připojení a `logout`, u Dexcom při `_pripojit`, zahození paměťové relace, odpojení a úklidu údajů. Tato revize neobnovuje celý význam uvedených služeb ani každý jejich asynchronní přechod.

Epocha sama nevypne síťový požadavek, nezruší `Future`, nezamkne několik zápisů a nic nemaže. Musí ji správně používat caller před konkrétními účinky. Kontrola platná před `await` není slibem platnosti po něm. Dvě instance stejné pomocné třídy nemají společný čítač.

Výsledek `VysledekPrihlaseniCgm` rozlišuje `ok`, `selhalo` a `zahozeno`. Poslední stav označuje zastaralý výsledek; není automaticky chybou hesla. Starší adaptéry `login` vracejí `bool` a úspěchem je v nich pouze `ok`. Dexcom startup caller si navíc zachytí epochu a při neúspěchu zastaralé relace se vrátí bez větve banneru. To není všeobecný důkaz, že každý neúspěch na telefonu proběhne bez zprávy.

## 2. Co se po přihlášení při startu porovnává

Generace účtu v `AccountScope` je jiná veličina než epocha konkrétní cloudové relace. Při startu se zachytí generace a přihlašovací údaje. Po dokončení přihlášení caller znovu načítá příslušná nastavení a předá hotové argumenty čistým helperům. Helpery samy nečtou bezpečné úložiště ani přihlašovací API.

`stavUlozenychUdajuLlu` nejprve vrátí `zmizely`, jestliže nynější e-mail nebo heslo jsou null či prázdné. Jinak musí pro `stejne` přesně souhlasit oba řetězce; zbývající případy jsou `jine`. Whitespace se neodstraňuje a velikost písmen se nemění. Příklady používají pouze symboly E/P/Q, nikdy skutečné údaje.

`stavUlozenychUdajuDexcom` nejprve vyžaduje `pripojen == true` a neprázdné nenull jméno. Potom porovná pouze jméno. Heslo ani region nejsou jeho parametry; výsledek `stejne` tudíž sám nepotvrzuje jejich shodu nebo platné přihlášení. Příznak a jméno může caller číst při oddělených `await`; čistý helper z nich neudělá atomický snímek.

<a id="calc-cgm-start-reconciliation"></a>

## Rozhodnutí při startu CGM

**Pravidlo `CALC-CGM-START-RECONCILIATION`.**

Je to technické rozhodovací pravidlo aplikace. `rozhodnoutStartCgm` dostane klasifikovaný `stav` a `bool ucetSeZmenil`. Druhý argument dodává caller jako negaci `AccountScope.isCurrent` dříve zachycené generace. Samotná funkce nemá žádný přístup k účtu, síti nebo polleru.

| Klasifikace | Účet se nezměnil | Generace účtu se změnila |
| --- | --- | --- |
| `stejne` | `pokracovat` | `pokracovat` |
| `zmizely` | `pokracovat` | `zahodit` |
| `jine` | `nechat` | `nechat` |

První větev má prioritu: jiné údaje znamenají `nechat`, i když se změnila generace. Kombinace zmizelých údajů a změny generace vede k `zahodit`. Ostatní možnosti vracejí `pokracovat`. Samotné null z čtení nestačí k zahození, protože může být i výsledkem neúspěšného čtení. Stejné údaje společně se změnou generace také nejsou automatický důvod k zahození.

V bounded LLU startup calleru se po úspěšném `login` a znovu po `fetchConnections` vyhodnotí rozhodnutí. `zahodit` volá úklid této paměťové relace a zrcadla, `nechat` se vrátí. Pokračující větev ještě podléhá samostatné bráně `lluSpustitPollerPoStartu` podle spojení a stavu pacienta; samotné `pokracovat` tedy bezpodmínečný start LLU polleru nezaručuje. Dexcom startup při `zahodit` zahodí paměťovou relaci, při `nechat` se vrátí a pokračující větev volá `startPolling`. Přesný rozsah úklidu a doručování dat náleží těmto službám; čisté rozhodovací helpery jej nevykonávají.

**Ruční příklady — NOT_EXECUTED:** `zmizely + false` pokračuje, `zmizely + true` zahodí, `jine + true` nechá novější relaci. LLU neprázdná mezera není prázdný řetězec; oproti jinému očekávanému e-mailu vyjde `jine`. Dexcom shodné jméno s true příznakem dává `stejne`, aniž helper porovná heslo nebo region.

## 3. Zda se ještě ukáže aktuální číslo

<a id="calc-cgm-display-freshness"></a>

## Zobrazovací brána stáří

**Pravidlo `CALC-CGM-DISPLAY-FRESHNESS`.**

`GlucoseDisplayGate` je vlastní prezentační pravidlo. Používá dvě konstanty typu `Duration`: `kGlucoseDisplayMaxAge = Duration(minutes: 60)` a `kGlucoseDisplayFutureTolerance = Duration(minutes: 5)`. Neposkytují klinické schválení čísla, léčebný práh ani společnou hranici všech ostatních výpočtů a upozornění.

Pro nenull razítko se vypočte `age = (now ?? DateTime.now()).difference(timestamp)`. `isDisplayable` vrátí false při null nebo stáří menším než záporných pět minut; jinak porovná stáří s 60 minutami. Oba okraje přijímaného intervalu jsou včetně. Jde o přesnou `Duration`, nikoli o zaokrouhlené celé minuty.

| Předaný čas při pevném `now = T` | `isDisplayable` | `age` |
| --- | --- | --- |
| null | false | null |
| přesně `T + 5 minut` | true | `Duration.zero` |
| `T + 5 minut + 1 mikrosekunda` | false | null |
| `T` | true | `Duration.zero` |
| přesně `T − 60 minut` | true | 60 minut |
| `T − 60 minut − 1 mikrosekunda` | false | známé stáří větší než 60 minut |
| `T − 2 hodiny` | false | 2 hodiny |

`age` nezaměňuje neznámý čas s nulou. Malý povolený předstih převádí na nulu; příliš budoucí nebo chybějící čas vrátí jako null. Známý starý údaj dál poskytuje k vysvětlení — proto neobsahuje horní bránu 60 minut.

Ani jedna metoda nezkoumá číslo glukózy, jednotku, přesnost senzoru, kvalitu záznamu nebo stav připojení. Volitelný `DateTime? now` dovolí dodat jeden konkrétní okamžik; nenastavuje systémový čas. Při vynechání se čas čte při každém volání. Samotná třída nemá timer; změna hodin nebo plynutí času se projeví při dalším volání či sestavení rodiče, ne automatickým tickerem uvnitř helperu.

## 4. Kdo rozhodne mezi číslem a panelem

Na detailech Libre a Dexcom je nejprve podmínka přítomné hodnoty. Při nevyhovujícím razítku se vloží `CgmValueTooOldPanel` s názvem příslušného zdroje a `showAlarmsNote: false`; jinak se vykreslí číselná karta. Bez hodnoty se tato konkrétní větev vůbec nevloží. Není proto přesné tvrdit, že helper sám všude zobrazuje panel pro každý chybějící údaj.

Na hlavním CGM readoutu Přehledu se čerstvé duální vstupy ještě filtrují stejnou branou. Alespoň dva vyhovující vstupy mají přednost jako dvě mini-hodnoty. Jinak nevyhovující hlavní čas vede k panelu a zbývající větev k velkému číslu. Jiný příznak `stale` samostatně ovlivňuje barvu, šipku a banner; není synonymem této hodinové brány. Přehled také nepředá nevyhovující číselnou hodnotu do titulku zkratky léčby hypo; zde se neobnovuje úplný význam léčebného postupu ani podmínka viditelnosti této zkratky.

`CgmValueTooOldPanel` samotný `isDisplayable` nevolá. Kdo jej sestaví přímo pro čerstvé razítko, stále dostane tento panel. Oprávněnost výběru větve zajišťuje rodič. Panel nemá vlastní odběr dat, časovač ani retry. Text „Zkontrolujte senzor a přihlášení ke službě CGM.“ je vykreslený text, ne tlačítko nebo automatické znovupřihlášení.

## 5. Text stáří a hranice sdělení

`formatCgmAge` používá lokalizované celé minuty pod 60 minut, celé hodiny pod 1440 minut a pak celé dny. Na 60 minutách se přepne na hodiny, na 1440 na dny. Například 1439 minut znamená 23 celých hodin. Nejde o rekonstrukci kalendářního dne ani přesný čas poslední události. Pokud někdo předá zápornou `Duration` přímo, formatter ji sám neopraví; běžný panel dostává stáří od helperu, který malý budoucí předstih omezí na nulu.

Při null stáří se zobrazí samostatná věta o neznámém stáří a nepřipojí se zdroj. Při známém stáří se použije řádek poslední hodnoty; neprázdný `sourceLabel` je předtím ořezán přes `trim`. Null či prázdný popisek vede k variantě bez zdroje.

Panel vždy obsahuje pomlčku, nadpis, řádek stáří, vysvětlení a text dalšího kroku. `showAlarmsNote` přidává pouze lokalizovaný odstavec o omezeních upozornění při chybějících datech. Vypnutí odstavce neaktivuje ani nevypne alarmy. Viditelný panel také sám neprokazuje dostupnost dat ostatních zdrojů, nastavení notifikací, systémová oprávnění nebo skutečné doručení alarmu.

## 6. Zdroje dat je odkaz

V nastavení upozornění je `DataSourcesLinkTile`. Obsahuje titulek „Zdroje dat“, vysvětlující podtitulek, ikonu senzorů a šipku. Tap použije existující routu `/health-hub`, která vytváří `HealthHubPage`. Dlaždice nemá přepínač a sama neukládá ani nezjišťuje, které zdroje se skutečně hlídají.

Typed target callbacku je `VoidCallback`, tedy `void Function()`. Tělo zavolá `context.push(route)` a na navigační výsledek nečeká; nepřidává catch, busy flag nebo ochranu opakovaného tapu. Samotná navigace nepotvrzuje připojení senzoru, zapnutí zdroje nebo doručení upozornění. Konstruktor nepřijímá kromě `Key? key` žádná další data.

## Rozsah a návaznosti

Úplné vstupy, výstupy, chyby, čas a vlastní příklad každé deklarace jsou v [referenci](../reference/mobile/cgm-relace-start-a-stari.md). Šest kombinací startu a časové okraje jsou ručně odvozené, nikdy vykonané scénáře. Nové dokumentační identity obou pravidel nemění kód, matematiku aplikace, již přijaté výklady přihlášení nebo alarmů a neposkytují klinické schválení. Historické komentáře v hlavičkách popisují původ změny, ale nejsou nově ověřenou událostí ani důkazem současného doručování.
