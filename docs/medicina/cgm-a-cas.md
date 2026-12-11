# CGM: zdroj, kvalita, čas a pokrytí

[Matematická příručka](README.md) · [Statistiky](statistiky.md) · [Alarmy](alarmy.md)

**ID:** `CALC-CGM-INPUT`, `CALC-CGM-TIME`, `CALC-CGM-COVERAGE`. Karta popisuje implementovaná pravidla; jejich prahy a způsob práce s mezerami jsou konkrétní volby GlucoBite. Čerstvost pro zobrazení, alarm, návrh dávky a dlouhodobou statistiku jsou samostatné podmínky.

## Jednotka a dva časy

Základní statistická knihovna používá mmol/L. Aktuální běhový kód backendu i mobilu používá faktor **18,0 mg/dL na 1 mmol/L**: `mg/dL = mmol/L × 18.0`, opačně dělení. Backend sdílí `MGDL_PER_MMOL`, mobil `kMgdlNaMmol`; nativní NFC má vlastní konstantu se stejnou hodnotou. Shodný faktor ještě neznamená shodné zaokrouhlení: senzorový převod může ponechat plnou přesnost, místní nastavení a export mají vlastní pravidla. Mobilní `DexcomShareService._fetchRaw` přijímá výsledek 0,5–40,0 mmol/L a čas zaokrouhluje dolů na celé sekundy. Samostatný [výzkumný importer](vyzkum-kontrolni-pravidla.md) má nadále vlastní faktor 18,0182. Příjem ze zdroje musí nejprve správně rozpoznat jeho jednotku; násobení už převedené hodnoty by bylo chybou. `timestamp` popisuje měření, aktualizační a přijímací časy popisují pohyb záznamu. Historie doplněná dnes nezpětně vytváří včerejší alarm.

Server ukládá časové okamžiky s časovým pásmem. Výběr místního dne a časového bloku používá zónu uživatele/reportu. Telefon ji při startu a návratu do popředí synchronizuje. Starší komentář uvádějící pevně Prahu není automaticky specifikací dnešní cesty. Konkrétní helpery mají vlastní fallback; například ADRR bez předaného pásma používá Prahu.

## Co znamená preferovaný zdroj

`cgm_source_priority` seskupuje názvy záznamů do známých rodin, například `libre_linkup` a `dexcom_share`. Neznámý zdroj se v tomto výběru nestane automaticky známým senzorem. Režim `latest` volí nejnovější měření. Režim `prefer` zachová zvolenou rodinu, má-li hodnotu nejvýše 15 minut starou; jinak vrací nejnovější dostupnou a příznak přechodu na náhradní zdroj.

To je pravidlo **aktuálního údaje**. Serverový `select_for_alarm` v režimu `latest` při alespoň dvou čerstvých rodinách volí nižší hodnotu; při shodě novější. Preferovaná větev navazuje na preferenci a odmítá starý výsledek. Historický report používá další arbitráž zdrojů a segmenty období. Tyto tři úlohy se nesmějí sjednotit pouhým tvrzením „vždy vyhrává poslední bod“.

Serverový rozpor dvou zdrojů se hledá mezi hodnotami ne staršími než 15 minut, s tolerancí nejvýše jedné minuty do budoucnosti a časovou vzdáleností dvojice do deseti minut. Rozdíl musí být alespoň `max(1.7 mmol/L, 0.15 × nižší hodnota)`. Z více dvojic se vrátí jedna průběžně vybraná kvalifikovaná dvojice. Nový nezaokrouhlený rozdíl se porovnává s již zaokrouhleným dosavadním výsledkem, takže v těsných případech není zaručené striktní maximum původních rozdílů. Například 5,0 a 6,7 dosáhnou absolutní meze; 15,0 a 16,7 nedosáhnou relativní meze 2,25. Je to varovná projektová heuristika, nikoli kalibrace senzorů. Mobil má toleranci dvou minut do budoucnosti a odlišné předání alarmových řad; úplný [mobilní výběr a jeho hranice](volba-cgm.md) popisuje přesné rozdíly a odborná omezení odůvodnění.

Syntetická ilustrace pořadí: tři současné čerstvé rodiny s hodnotami 5,0000 / 6,7045 / 6,7044 mmol/L vytvoří první kvalifikovaný rozdíl 1,7045, uložený jako 1,70. Následující rozdíl 1,7044 je větší než uložených 1,70, a tak může dosavadní dvojici nahradit, přestože je menší než původních 1,7045. Jde o ručně odvozené chování uvedeného porovnávání, nikoli nový běh aplikace nebo doporučení pro interpretaci senzorů.

Samotný `latest_per_source` neověřuje všechny fyziologické a časové podmínky vstupu. Bezpečnost výběru závisí také na validaci při příjmu a na volajícím. Nelze ho samostatně použít jako univerzální validátor cizích dat.

## Příznaky kvality při příjmu

`cgm_ingest_guard.evaluate` zachovává záznamy a přiděluje nejvýše jeden příznak podle pořadí: známá nepřítomnost senzoru, expirace, zahřívání, nespolehlivý trend, zamrzlá série. `POLICY_DROP_SUSPECT` je vypnuté; označení není samo fyzické smazání měření.

| Pravidlo | Současná implementace |
|---|---|
| Libre – životnost a zahřívání | Pro výklad stavu cloudu pevně 15 dnů a 60 minut; nejde o tvrzení o všech modelech Libre |
| Nepřítomný senzor | Označení od známého `absent_since`, jinak od předaného/aktuálního času |
| Expirovaný senzor | Při známém konci označení hodnot přísně po konci; při hlášené expiraci bez času celé série |
| Zahřívání | Interval od aktivace včetně do aktivace +60 minut bez pravého kraje |
| Nespolehlivý trend Dexcom | Textové stavy `notcomputable` a `rateoutofrange` |
| Zamrzlá série | Stejná syrová celočíselná mg/dL hodnota, jinak stejná mmol/L hodnota zaokrouhlená na jedno místo; rozpětí alespoň 90 minut; Libre alespoň 5, Dexcom alespoň 8 bodů |
| Výjimka nízké hodnoty | Na závěr se u hodnoty nejvýše 4,0 mmol/L příznak odstraní, aby podezření nepotlačilo nízkou hodnotu |

Detekce zamrzlé série porovnává shodu a celkové rozpětí seřazených bodů; samostatný maximální odstup mezi body v tomto helperu není. Neznámý stav senzoru se neinterpretuje jako prokázaná expirace. Statistický filtr vylučuje `sensor_inactive`, `sensor_expired`, `warmup`, `frozen`; samotný `trend_unreliable` hodnotu ze statistik nevylučuje.

## Váhy pro statistiky

`glucose_stats.vahy_casem` přiřazuje každému bodu dobu v minutách. Duplicitní čas má jednu reprezentující hodnotu: první bod tohoto času obdrží váhu, další váhu nula. Nejde o průměrování různých hodnot se stejným časem.

Na každé straně bodu je běžně polovina intervalu k sousedu, nejvýše 7,5 minuty. Pokud odstup přesahuje 16 minut, nepřisoudí se bodu libovolně dlouhá mezera: použije se polovina blízkého odstupu z druhé strany, nebo typický půlodstup z mediánu kladných mezer nejvýše 16 minut. Typický půlodstup je omezen na 7,5 minuty; bez použitelných mezer je 7,5. Na vnějším konci řady se používá 7,5 minuty. Zadané okno ořezává levou a pravou polovinu váhy zvlášť. Předpokládá předem vybrané body v období; není obecným filtrem libovolných bodů mimo okno. Takový bod může ponechat nenulovou protější polovinu váhy, jak dokládá [ověření AGP producenta](../technika/report-grafy.md).

Tato váha je implementační zástupná doba pro statistiku, nikoli interpolované nepřetržité měření. Výsledky z čistě bodových výpočtů se při nepravidelné kadenci mohou lišit.

## Pokrytí a řídce doložený čas

`pokryti_casem` má od vah oddělený algoritmus sjednocení intervalů kolem bodů, s nejvýše 7,5 minutami na každé straně a rozdělením sousedních intervalů. Vrací pokryté a řídce doložené minuty. Řídké body mají referenční odstup nejméně deset minut nebo jsou izolované. **Součet statistických vah se proto obecně nemusí rovnat ukazateli pokrytí.**

`dny_s_daty_okna` jde po 24hodinových úsecích zpět od konce okna. Do počtu přidá úsek s alespoň 70% pokrytím. Nejstarší zkrácený úsek posuzuje vzhledem k jeho skutečné délce; může tedy přidat i částečný den. Reportové kalendářní dny mohou mít jiné hranice. Při změně letního času navíc místní kalendářní den nemusí mít 24 hodin.

Doporučení 14 dnů a přibližně 70% aktivního CGM pro souhrnné posouzení vychází z konsenzu, ale samo nedokládá každý vlastní algoritmus vah či kvalifikace dnů. Rozsah a omezení konsenzu jsou v tabulce 2 práce [Battelino a kol., 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6973648/) (`L4-01`).

## Denní okna

Sdílené `denni_okna` rozděluje místní hodiny: noc 00:00–06:00, ráno 06:00–12:00, odpoledne 12:00–18:00, večer 18:00–22:00 a pozdní večer 22:00–24:00. Levý kraj patří do intervalu, pravý do následujícího. Epizoda se označuje podle začátku; údaj `pres_pulnoc` říká, že konec připadl na pozdější datum. Toto označení není tvrzením, že celá epizoda ležela v jednom bloku.

## Příklady a omezení

- Tři časy 12:00, 12:05, 12:10 bez oříznutí oknem dostanou váhy 10, 5, 10 minut. Okraje neznámé historie jsou modelově zastoupené, nikoli změřené.
- Dvojice hodnot ve stejném čase nevytvoří dvojnásobný čas. Pořadí vstupu však rozhoduje, která hodnota získá nenulovou váhu.
- Prázdná série neposkytuje klinicky interpretovatelnou nulu; čtenářská vrstva musí zobrazit nedostatek dat.
- Ruční měření a testovací zdroj `mock` nejsou automaticky senzorovým pokrytím. Serverová 24hodinová statistika je výslovně vylučuje spolu s kalibracemi a smazanými záznamy.

**Implementace a kontrola:** `cgm_ingest_guard`, `cgm_source_priority`, `glucose_stats`, `cgm_window_stats`, `denni_okna`, reportová arbitráž. Rozbor proti kódu; matematické a časové příklady se ověřují samostatnými syntetickými kontrolami. Klinická revize pravidel kvality a jejich mezí není dokončena.

Úplné pořadí příznaků, uložení označení u duplicit, validaci preference a odlišné dotazy volajících popisuje [serverový příjem a výběr CGM](../technika/cgm-zdroje-a-kvalita.md). Kontrola obou celých modulů má 105 syntetických případů a samostatné vykonání SQL filtru v paměti.

**Předvýběr okna je nutný:** vahy_casem a pokryti_casem nevyřazují všechny body mimo okno. Omezují každou stranu časové podpory zvlášť; izolovaný bod daleko mimo okno může stále dostat 7,5 minuty. Volající musí body předem vybrat. Dny_s_daty_okna to dělá pomocí polootevřeného úseku. [Ověřené smlouvy](../technika/cgm-statistiky-knihovna.md) vysvětlují tuto mez i rozdíl vah a pokrytí po R5.


## Dostupnost CGM v reportu

Reportové coverage_pct vyjadřuje zastoupený čas, sparse_pct jeho řídkou část vzhledem k celému období. expected_readings a expected_per_day jsou samostatná metadata kadence; procento již není jejich poměrem s počtem bodů. observed může zahrnout více řádků stejného času, zatímco časovou podporu duplicitní okamžik nezvětší.

Reportový den s daty má alespoň 70% pokrytí celého místního dne, včetně hranice. I u oříznuté části reportového dne zůstane tento celý jmenovatel; není to shodné s posuvným knihovním dny_s_daty_okna. Časové procento explicitního okna používá jeho skutečnou délku, ale missing_hours převádí chybějící podíl přes nominální počet dnů×24. Při DST tedy nemusí být přesným rozdílem hodin. [Vzorce, datové toky a meze](../technika/report-cgm-vyber-a-pokryti.md).

Historický report vybírá vlastníka časového úseku, aktuální údaj a alarm mají vlastní arbitráž. Výběr v reportu před filtrem kvality i krátký koncový přechod senzoru mohou ovlivnit zahrnuté body. Bez jejich sjednocení se nemá z rozdílu s jinou obrazovkou vyvozovat změna zdravotního stavu.
