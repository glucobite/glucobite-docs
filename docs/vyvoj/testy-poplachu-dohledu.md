# Testové scénáře poplachů dohledu

[Vývoj](README.md) · [Reference všech definic](../reference/testy/poplachy-dohledu.md) · [Hlídač dohledu](../technika/dohled-hlidac.md) · [Provozní postup](../provoz/hlidac-dohledu.md)

Vlastník: vývoj dohledu. Stav: úplný významový přezkum dvou testových modulů proti zdroji z18. října 2026;67 definic včetně pomocných hodin, klientů, odesílačů a callbacků. Při tvorbě dokumentace se původní testy nespouštěly. Očekávání níže vysvětlují, co by jejich konkrétní asserty kontrolovaly; nejsou novým potvrzením běhu nebo doručení zprávy.

## Aktualizace APK je vlastní stav

První sada rozlišuje aktuální verzi, starší známou verzi se stavem ok, starší verzi vyžadující aktualizaci a neznámý údaj. Cíl přichází z obálky /system; chybějící cíl není nahrazen konstantou dohledu. Označení aktualizace má vlastní CSS prefix flag-, nikoli state- pro celkový stav platformy.

Sada používá jednu syntetickou older_ok verzi 0.9.9; pytest monkeypatch ji vloží do paměťové matice na dobu testu. První starší ok verzi vybírá podle pořadí slovníku a odlišnosti od aktuálního klíče; neobsahuje samostatnou podmínku číselně menší verze. Podrobnosti změny D2 a zbývajících skutečných ok řádků uvádí [výklad starších testů matice](testy-starsi-matice.md).

| Scénář | Konkrétní očekávání | Co se neověřuje |
|---|---|---|
| Aktuální/starší ok/older_ok | Událost aktualizace pouze pro older_ok, critical a pokyn k další akci | Odeslání nebo instalace APK |
| Stejný stav po delší dobu | Dvanáct cyklů v časech 0–44 h má jedinou APK critical | Běh procesu po dva dny, restart a obnova jeho stavu |
| Aktualizované hlášení | Po změně na aktuální nebo starší ok jediná recovery | Skutečný heartbeat telefonu |
| Cíl či hlášená verze zmizí | Nevznikne nová APK událost ani falešná recovery | Veškeré možné chyby kontraktu |
| Dva pseudonymy | Každý má vlastní komponentu APK_OUTDATED_PREFIX | Škálování nebo skutečné účty |
| Současně problém pacienta a APK | Pacientská provozní událost je v pořadí před všemi APK událostmi | Latence doručení nebo klinická naléhavost |

HTML test připraví čtyři pacientské řádky, ale výslovně kontroluje jen tři známé popisky a několik textů stránky. Neověřuje přiřazení každého popisku ke konkrétní buňce. Samostatný případ bez cílové verze kontroluje nevíme a nepřítomnost zeleného označení ve vyříznutém HTML řádku. Ani jeden není průchodem skutečného prohlížeče.

## Opakování nedoručené události a připomínka jsou odlišné

Druhá sada připravuje odesílač, který může vyhodit OSError. Všechny pokusy přidá do attempts; pouze úspěšné návraty i do delivered. Zápis do delivered v tomto testu znamená úspěch náhrady, nikoli potvrzení vzdáleného přijímače.

Při prvním selhání se ve scénáři další cyklus ručně vyvolá po posunu hodin o5 minut. Má zkusit stejnou kritickou událost znovu; po úspěchu už následující cyklus další pokus nedělá. Totéž platí pro APK, která jinak patří mezi komponenty bez připomínek, i pro nedoručenou recovery. Test s dlouhodobým selháváním provede čtyři cykly a pak ručně odstraní chybu. Tím se neověřuje skutečný pětiminutový plánovač nebo jeho chování při restartu.

Při dvou cestách testová HA cesta selhává a sekundární NTFY uspěje. Očekává se, že tento úspěch stačí k zaznamenání doručení a další cyklus nebude doposílat primární cestu. Zvláštnost fake senderu je důležitá: s fail_urls se počítadlo nesnižuje, takže označená cesta selhává trvale, dokud ji test sám nezmění.

## Potvrzení běhu vyžaduje čitelná data

V auth scénářích login buď vrátí testové credentials, ale všechna čtení vracejí unauthenticated obálku, nebo sám vyhodí připravenou ApiError 401. Dvě po sobě jdoucí chyby mají vytvořit watcher_auth critical bez události backend nedostupný a bez deadman pingu. Po obnovení platných odpovědí vznikne recovery a ping. Jediný chybový cyklus mezi dvěma úspěšnými má zůstat bez zprávy a bez pingu v chybovém cyklu.

Zvláštní případ nahradí pacientský řez obálkou patient_ops_privacy_violation a požaduje nulový počet pingů. Nezkouší celý seznam odmítaných polí ani skutečné osobní údaje. Termín deadman zde označuje externí potvrzení, že hlídač dokázal přečíst požadovaná data; nesmí se zaměňovat za potvrzení funkčního alarmu telefonu nebo zdravotního stavu člověka.

## Hranice podkladu

Testy mají vlastní náhrady času, přihlášení, API a odesílání; nemají skutečný telefon, hodinky nebo webhook. Názvy jako nikdy, za 5 minut nebo všechny čtyři stavy je třeba číst společně s konkrétním počtem cyklů a assertů v [referenci](../reference/testy/poplachy-dohledu.md). Kontrola absence @ či http je jen kontrola vybraného řetězce, nikoli úplný audit anonymizace. Historické komentáře „dnes selhává“ nejsou aktuálním výsledkem.

Tato kapitola nepřidává provedené testy do [evidence ověření](overeni-dokumentace.md). Současná pravidla samotného hlídače a jejich dříve vykonané izolované kontroly jsou v [technickém výkladu](../technika/dohled-hlidac.md). Doklad o skutečně zapnutém hlídači v konkrétní instalaci se vede zvlášť v provozní dokumentaci.
