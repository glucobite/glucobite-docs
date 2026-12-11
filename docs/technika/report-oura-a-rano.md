# Oura, snídaně a ranní souvislosti v reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Oura pro uživatele](../uzivatel/oura.md) · [Výklad korelací](../medicina/report-souvislosti.md) · [Reference 17 definic](../reference/backend/report-oura-a-rano.md)

**TECH-REPORT-OURA-MORNING.** Tato část reportu páruje noční a denní údaje, popisuje HRV a ranní glykémii. Výstupy jsou souvislosti v dostupných záznamech. Neurčují příčinu změny, nepotvrzují diagnózu ranního fenoménu a neodvozují změnu dávky. Vybraný senzor, kvalitu a časové období CGM zajišťuje předchozí [příprava dat](report-cgm-vyber-a-pokryti.md).

## Pět korelací Oura má různé datumové párování

`oura_korelace` dostane noční Oura záznamy, denní TIR a denní inzulinové součty. TIR mapuje pouze ze standardního tir_std_percent a vyžaduje číselné coverage_pct alespoň 70 %. Osobní tir_percent není náhradou. Denní TDD má vlastní mapu číselných tdd; tato funkce na něj stejnou TIR bránu neaplikuje.

| Noční údaj | Jednotka vstupu | Denní cíl | Datum cíle |
|---|---|---|---|
| Skóre spánku | Skóre uložené v score | Standardní TIR (%) | Následující den |
| Teplotní odchylka | °C | TDD (inzulinové jednotky) | Stejný den |
| Průměrný tep | tepů/min | Standardní TIR | Stejný den |
| Průměrné HRV | ms | Standardní TIR | Stejný den |
| Teplotní odchylka | °C | Standardní TIR | Následující den |

Posun je kalendářní den od data nočního záznamu, nikoli hledání měření přesně o 24 hodin později. U skóre, tepu a HRV kód vynechává nulu i None. U teplotní odchylky je 0,0 platná, vynechá se pouze None. Také číselná nula TDD je pro tento helper známá hodnota. Nelze všechny nuly sjednotit jako chybějící údaj.

Každý vztah se předá společnému výpočtu s minimem **sedm párů**. Nespočitatelné r při nedostatku nebo nulovém rozptylu se nevrací jako nula, vztah se neuvádí. Známá slabá korelace se naopak neschovává jen kvůli malé absolutní hodnotě. Výstup nese r, n, 95% interval, sílu a příznak jiste pro pravidlo hlavního boxu. Ten má další podmínky, včetně počtu alespoň 30 párů; viz [společná karta a omezení korelace](../medicina/report-souvislosti.md).

Helper počítá páry ze seznamu, sám nekontroluje jedinečnost nocí ani fyziologické rozsahy. Běžná tabulka OuraDailySleep má jedinečnost účtu a data. Jiný ručně předaný seznam ji ale nemá automaticky zajištěnou. Datumové mapy denních údajů při opakovaném klíči přebírají poslední vloženou hodnotu.

## HRV trend neznamená automaticky sedm souvislých kalendářních nocí

`hrv_trend_3_noci` očekává hodnoty od nejstarší k nejnovější. Vynechá nepravdivé vstupy a ostatní převede na čísla. Potřebuje alespoň pět platných hodnot. Z posledních nejvýše sedmi vypočte průměr avg_7d a výběrový variační koeficient, z posledních tří průměr avg_3_noci.

- Krátký průměr přísně pod 85 % delšího znamená klesajici.
- Přísně nad 115 % znamená stoupajici.
- Rovnosti a zbývající hodnoty znamenají stabilni.

Třídu vybírají nezaokrouhlené průměry. Výstupní průměry, poslední hodnota a CV mají jedno desetinné místo. n_noci=3 označuje délku krátkého okna; není to počet všech vstupních nocí. Při nedostatku se vrací None a vyšší vrstva má chybějící komponentu vynechat, ne doplnit známou nulu.

Funkce nemá datumy. Sedm hodnot může pocházet z nesouvislých nocí a při pěti hodnotách je avg_7d ve skutečnosti průměrem těchto pěti. Vyšší vrstva ji volá nad dostupnými nočními záznamy období. Pojmenování pole samo nezaručuje úplnost posledního kalendářního týdne. Jedna poslední hodnota 35 po šesti hodnotách 50 dává ve zkoušce stále stabilní trend, zatímco poslední tři hodnoty 35 již klesající. Tento implementační příznak není klinický verdikt.

## Popis po snídani vybírá způsobilé ranní jídlo

`po_snidani_popis` dostane trojice času jídla, vrcholu v mmol/L a času vrcholu v minutách. Hlavní builder vybírá čisté odezvy a používá svou podmínku pokrytí; helper sám tyto filtry znovu neprovádí.

Po převodu do místního času ponechá jen ranní blok **od 06:00 včetně do 12:00 bez této hodiny**, s dostupným časem a vrcholem. Pro každý den zvolí nejčasnější takto způsobilé jídlo. To nemusí být úplně první jídlo dne: jídlo před 06:00 se vynechá a první ranní jídlo bez známého vrcholu může nahradit pozdější ranní jídlo.

Dni je počet dnů s vybraným vrcholem. Median_vrchol se počítá ze všech těchto vrcholů na jedno místo. Median_min na celé minuty používá jen podmnožinu se známým časem vrcholu. Mediány tedy mohou mít různý jmenovatel. Známá nula projde, bez dat je dni=0 a oba mediány None. Výstup popisuje dostupné čisté odezvy, ne příčinu vyšší glykémie nebo vhodnost bolusu.

## Kde se bere probuzení

Současný `casy_probuzeni` načítá **Oura bedtime_start a bedtime_end**. Pro účet vybere uložené datum od požadovaného začátku minus jeden den do konce plus jeden den, oba kraje včetně, a vyžaduje nenulový bedtime_end. Potom kandidáty přeskupí podle skutečného místního data konce a ponechá požadovaný rozsah.

Samostatný `vyber_cas_probuzeni` je obecnější: dostane kandidáty libovolného zdroje. Do výběru smí konec spánku přísně po 03:00 a nejvýše ve 12:00 daného místního dne. Přednost má spánek, jehož známý začátek je nejpozději ve 03:00, potom delší trvání. Při shodě zůstane první kandidát vráceného seznamu. Zdroj do pořadí nevstupuje. Kandidát bez začátku má délku nula, ale stále může poskytnout použitelný konec.

Naivní časy se označí jako UTC, protože tak zní smlouva těchto helperů. Již vědomý čas si původní objekt zóny zachová; `_aware_utc` jej přes svůj název nepřevádí vždy do UTC. Výstup může být UTC čas stejného okamžiku, přestože den byl vybírán v jiné zóně.

Databázový dotaz nemá vlastní řazení a vrací jen aktuálně zapojené Oura údaje. Obecnost výběrového helperu není důkaz zapojeného zdroje probuzení z Health Connect či Garminu. `cas_probuzeni` je jednodenní obal stejného dotazu, nikoli další nezávislý poskytovatel.

Při chybě dotazu sám `casy_probuzeni` výjimku nezachytí. Hlavní builder ji zachytí, použije prázdnou mapu a zaznamená degradaci cas_probuzeni. Ranní výpočet pak má postup bez známého probuzení. Vnější chyba celé ranní analýzy má jinou degradovanou sekci ranni_vzestup a prázdný dawn objekt. Čtenář má odlišit chybějící podklad od nulového naměřeného vzestupu.

## Ranní okno se určuje pro každý den zvlášť

```mermaid
flowchart TD
    A[Den s alespoň nějakými CGM body] --> B[Začátek v místních 03:00]
    B --> C{Známé probuzení po 03:00?}
    C -->|ano| D[Konec při probuzení, nejpozději v 10:00]
    C -->|ne| E[Konec při první společné události před 07:00, jinak 07:00]
    D --> F{Událost před koncem?}
    F -->|ano| X[Den vyřazen]
    F -->|ne| G[Prověření začátků nočních hyp a délky okna]
    E --> G
    G --> H[Průměr první a poslední čtvrthodiny]
    H --> I[Denní rozdíl, medián a dostupnost]
```

Společný seznam událostí obsahuje časy **jídel, rychlých inzulinových dávek a záchranných sacharidů**. Začátek okna je 03:00 místně. Při známém pozdějším probuzení je konec min(probuzení,10:00). Kterákoli společná událost od začátku včetně a před tímto koncem vyřadí celý den. Událost přesně na konci už do tohoto vyřazení nepatří.

Bez vhodného probuzení skončí okno první událostí od 03:00 a přísně před 07:00. Není-li taková, skončí v 07:00. Událost přesně ve 03:00 vytvoří příliš krátké okno; událost přesně v 07:00 se vykáže jako dosažení časového limitu, ne jako dřívější ukončení událostí.

Dále se vyřadí den se zaznamenaným **začátkem** hypo epizody v intervalu [00:00,04:00), s oknem kratším než 120 minut nebo bez dat v některé krajní patnáctiminutové části. Rovnost dvou hodin projde. Výběr začátků není úplný test překryvu všech nočních epizod: událost začínající před půlnocí se tímto startovým filtrem neodmítne, aniž by helper znal její konec.

Počty vyřazení se vedou podle první dosažené větve a jen nad dny přítomnými v dodané CGM řadě. Nejsou to automaticky počty všech kalendářních dnů požadovaného období bez dat. Konec při probuzení se vykáže v této kategorii i tehdy, když byl oříznut na limit 10:00.

## Krajní průměry nejsou souhrnem celého průběhu

`_prumer` vezme obyčejný průměr hodnot v polootevřeném intervalu. Pro začátek jde o první 15 minut od 03:00, pro konec o posledních 15 minut před zvoleným koncem. Neváží body časem, neinterpoluje, nevyžaduje více než jeden bod na každé straně a neověřuje pokrytí celého okna. Délka okna alespoň dvě hodiny není totéž co dvě hodiny doloženého měření.

Syntetický příklad se dvěma body 03:00=5 a 06:59=8 mmol/L bez zaznamenaných událostí dal rozdíl +3,0. Tři takové dny daly detected=True, přestože mezi krajními body nebyl průběh doložený. Tento příznak je implementační pravidlo nad dostupnými vstupy, nikoli klinické potvrzení vzestupu bez jiných událostí.

Denní rozdíl se nejprve zaokrouhlí na dvě desetinná místa. Z těchto denních rozdílů se spočítají median, min, max a po_dnech. Detected vyžaduje alespoň tři započtené dny a medián **přísně nad 1,5 mmol/L**. Například původní denní rozdíl 1,504 se zaokrouhlí na 1,50 a tuto přísnou hranici nepřekročí.

Kompatibilní avg_rise je zde medián, ne průměr. Baseline a dawn_avg jsou samostatné mediány začátků a konců; jejich rozdíl se nemusí rovnat median rozdílů. Pro začátky 5, 6, 9 a konce 6, 9, 10 jsou změny 1, 3, 1 s mediánem 1, zatímco rozdíl obou krajních mediánů je 9−6=3. Bez započteného dne zůstane současný median=None, ale některé kompatibilní klíče používají 0,0; dostupnost je třeba číst ze současných polí.

## Co znamená doplněk od probuzení

Doplňkový od_probuzeni vznikne jen u započteného dne se známým probuzením. Hledá první **společnou událost** od probuzení, která nastane přísně před 13:00 a alespoň 30 minut po probuzení. Potom porovná první čtvrthodinu od probuzení s poslední čtvrthodinou před touto událostí. I zde jde o bodové průměry a samostatný počet dostupných dnů.

Současný HTML popisek říká „Od probuzení do prvního jídla“, ale vstupní seznam zahrnuje také rychlé dávky a záchranné sacharidy. Reprodukce použila původní sestavení seznamu s **žádným jídlem a jedinou rychlou dávkou v 08:30**, probuzením v 08:00 a příslušnými CGM krajními body. Výsledek přesto obsahoval doplněk s jedním dnem a změnou +1,0 mmol/L. Nelze tedy bez dalšího předpokládat, že konec tohoto podúdaje byl skutečně jídlem.

Jde o doložený rozdíl mezi popiskem a datovým kontraktem, ne o nově potvrzený případ u konkrétního uživatele. Aplikace zůstala beze změny. Současnou příručku je proto třeba číst s tímto omezením názvu.

## Starší dawn helper zůstává oddělený

`detect_dawn_phenomenon` porovnává všechna měření v místních 02:00–04:00 se všemi v 04:00–08:00, bez párování jednotlivých dnů, jídel a probuzení. Nad rozdílem 1,5 nastaví detected. Současný hlavní builder tento helper pro ranní popis nepoužívá; zůstal v časovém testu a starším ověřovacím skriptu. Jeho výsledek proto není druhou současnou definicí téže reportové funkce.

## Ověření a jeho rozsah

17 nových definic má jednotlivé významové karty a 68 nových syntetických případů. Běžela původní AST těla, skutečné již popsané korelační helpery a denní okna. Asynchronní načtení mělo výslovný nosič odpovědi v paměti a skutečnou konstrukci/kompilaci SQL, bez dotazu na databázi nebo importu skutečného ORM modelu.

Prověřené jsou párování stejného/následujícího dne, standardní TIR, nulové a chybějící hodnoty, minimální počty, HRV a hranice ranních oken, pravidla vyřazení i rozdíl společné události a popisku jídla. Poslední případ vykonal i původní výraz pro sestavení společného seznamu; HTML popisek je doložený jako zdrojový literál, bez nového běhu celého rendereru nebo browseru. Odborná vhodnost pravidel, skutečný Oura účet, DB, celý builder, executor, cache, endpoint, HTML/PDF, telefon, síť a nasazení ověřené nebyly. [Důkaz a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).
