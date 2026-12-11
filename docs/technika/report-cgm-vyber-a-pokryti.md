# Výběr CGM zdrojů a pokrytí v reportu

[Technická příručka](README.md) · [Reporty a sdílení](reporty.md) · [Čtení reportu](../uzivatel/report-a-sdileni.md) · [Matematika času CGM](../medicina/cgm-a-cas.md) · [Reference 31 definic](../reference/backend/report-cgm-vyber-a-pokryti.md)

**TECH-REPORT-CGM-SELECTION.** Tato kapitola vysvětluje, která senzorová měření se dostanou do reportu a jak vzniknou údaje o dostupnosti dat. Výběr senzoru pro historický report má jiný účel než výběr aktuální hodnoty či alarmu. Neodvozuje klinickou přesnost senzoru a nevolí dávku inzulinu. Konkrétní dokumentovaný snímek a dostupnost vydání určuje [evidence verzí](../zmeny/vydani.md).

## Proč report vybírá vlastníka úseku

Pokud člověk nosí dva senzory současně, jejich měření nelze bez dalšího sečíst do jedné statistiky: minutový zdroj by měl pětkrát více bodů než pětiminutový. Naopak ponechání jediného senzoru za celé dlouhé období může ztratit období po jeho výměně. Report proto určuje **časové úseky vlastnictví**. V každém úseku mají do statistických dotazů procházet měření jeho vlastníka. Hranice mohou být uprostřed dne.

Vlastník je pravidlo výběru existujících řádků. Nepřidává ztracená měření, nepřevádí mezery na platnou glykémii a neznamená potvrzené nošení senzoru ve všech okamžicích úseku. Mezera bez měření může stále patřit dosavadnímu zdroji a současně mít nulové datové pokrytí.

```mermaid
flowchart TD
    A[Účet a časové okno reportu] --> B[Načtení zdroje a času senzorových řádků]
    B --> C[Odhad kadence každého zdroje]
    C --> D[Aktivní běhy a kandidátní časové úseky]
    D --> E[Volba vlastníka každého úseku]
    E --> F[Segmenty a celoobdobové primary]
    F --> G[Kontext sestavovaného reportu]
    G --> H[Dotazy: vlastník, kalibrace, smazání a kvalita]
    H --> I[Vybrané řádky a samostatné výpočty]
    I --> J[Časové pokrytí a řídký čas]
    I --> K[Časové váhy pro statistiky]
    I --> L[Místní dny s dostatkem dat]
```

Příjem z cloudu, alarmy telefonu a volba aktuální hodnoty jsou předchozí či souběžné cesty popsané v [CGM datových tocích](cgm-zdroje-a-kvalita.md). Reportová arbitráž je nenahrazuje.

## Co se načte před arbitráží

`_load_cgm_sources` provede jeden dotaz na zdroj a čas. Požaduje účet, interval od včetně do bez pravého kraje, zdroj jiný než manual/mock, příznaky kalibrace a smazání rovné False. Řadí podle zdroje a času. Tento první dotaz **nevyřazuje quality_flag**. Z jeho podkladu se teprve určí vlastníci.

Následný běžný statistický dotaz rozbalí `CGM_SENSOR_ONLY`: zdrojového vlastníka, vynechání kalibrací, vynechání smazaných a filtr kvality. Účet a časové okno přidává každý volající. Objekt filtru sám tyto dvě podmínky neobsahuje. Podmínka zdroje vznikne až při jeho iteraci, takže se do ní promítne aktuální kontext.

| Příznak kvality | Statistický filtr |
|---|---|
| NULL / žádný příznak | Projde. Historie se neodmítá jen proto, že nemá novější označení. |
| sensor_inactive, sensor_expired, warmup, frozen | Vyřadí se z výpočtu. |
| trend_unreliable | Projde: neznámá šipka sama neznamená neplatnou hodnotu. |
| Jiný neznámý název | Projde, jde o seznam vyloučení. |

Filtr neporovnává číselnou glykémii. Příjmový guard má vlastní pravidlo, které odstraňuje podezření u nízkých hodnot; tuto ochranu nelze vydávat za novou kontrolu uvnitř reportového filtru. [Příjem a kvalita](cgm-zdroje-a-kvalita.md) popisují pořadí i meze příznaků.

`CGM_SENSOR_WITH_SUSPECT` má stejný zdrojový, kalibrační a mazací filtr, ale vynechá podmínku kvality. Je určený pro přípravu křivky, která podezřelou část vyjádří mezerou. Samotné načtení podezřelého bodu do této větve neznamená jeho započtení do TIR či průměru.

## Kadence se odhaduje z časů

**Kadence** je počet očekávaných čtení za den. Není zde číselník povolených značek senzorů. Odhad vychází z kladných odstupů sousedních seřazených časů jednoho zdroje. None se vynechá a opakovaný čas nevytvoří další kladný odstup.

Odhad nejdříve vyžaduje dostatek mezer nejvýše 15 minut. Pokud tato skupina stačí, vezme její medián. Teprve při nedostatku použije skupinu mezer nejvýše 60 minut. Výchozí minimum je jediný interval; pro zpřesnění malé části je minimum dvanáct. Jedna krátká mezera proto může v základním odhadu rozhodnout, i když jsou ostatní mnohem delší.

Medián v sekundách se kosmeticky srovná na nejbližší celou minutu, je-li rozdíl nejvýše 5 % jeho původní hodnoty. Následně se omezí na 30 sekund až 30 minut a počet čtení je zaokrouhlené `86400 / odstup`. Například 60 s a 61 s dávají 1440/den, 65 s dává 1329/den, 5 min 288/den, 15 min 96/den a 30 min 48/den. Bez použitelného odhadu se doplní 288/den. To je náhradní metadata, nikoli doložený počet chybějících paketů konkrétního poskytovatele.

## Jak vzniknou segmenty

Neprázdné zdrojové seznamy se seřadí. Jediný zdroj dostane jeden neomezený segment. Při více zdrojích algoritmus pracuje takto:

1. Odhadne kadenci každého zdroje z celého okna a vytvoří jeho aktivní běhy. Běh se přeruší až mezerou **větší** než `max(6 × kadence, 30 minut)`. Rovnost nepřeruší. Konec běhu je poslední bod plus jedna kadence.
2. Ze začátků a konců běhů vytvoří časovou osu. Od poslední ponechané hranice přidá další teprve při vzdálenosti alespoň 30 minut. Jestli jinak nevzniknou dvě hranice, doplní konec nejméně 30 minut od začátku.
3. Pro každou dvojici ponechaných hranic vybere skutečně přítomné body jednotlivých zdrojů v polootevřeném intervalu. Bez bodů zdědí předchozího vlastníka. Při jediném přítomném zdroji obvykle předá jemu; výjimkou je stále aktivní předchozí vlastník, jehož běh sahá alespoň do konce části.
4. Při souběhu řadí zdroje podle níže uvedeného klíče. Dosavadní vlastník si část ponechá, pokud vyzyvatel nepřekročí jeho první skóre o **více než 25 %**. Rovnost hranice 1,25 tedy pro změnu nestačí. Toto pravidlo stabilizuje výběr; není klinické srovnání senzorů.
5. Sousední části stejného vlastníka sloučí. Pokud zůstane přes 24 segmentů, postupně pohlcuje nejkratší vnitřní segment do předchozího, znovu slučuje a zaznamená omezení. Krajní segmenty nepohlcuje. Takové omezení může zahodit body původního vlastníka pohlcené části.

První segment má start=None, poslední end=None. Uvnitř na sebe navazují a pravý kraj náleží následujícímu segmentu. Neomezený kraj znamená nejbližšího známého vlastníka mimo sestavovací okno. Neznamená neomezené časové okno výsledného dotazu. Trend a srovnání předchozího období potřebují vlastní arbitráž svého širšího okna.

### Jaké skóre zdrojů se porovnává

`_cgm_source_quality` vrací lexikografickou pětici, větší je lepší:

| Pořadí | Kritérium |
|---|---|
| 1 | Počet bodů / (kadence × nezáporná délka úseku ve dnech). |
| 2 | Záporné chybějící hodiny odvozené od počtů a kadence. |
| 3 | Samotný počet bodů. |
| 4 | Nejnovější čas. |
| 5 | Název zdroje pro deterministické rozlišení. |

Toto skóre není časové pokrytí zobrazené v reportu. Duplicity se zde nezahazují a poměr může přesáhnout 1. Nečte se hodnota glykémie ani příznak kvality. Primary je vítěz stejného klíče za celé období; skutečné segmenty mohou mít jiné vlastníky. Primary zůstává pro kompatibilní pole zdroje a náhradní větev, není slibem jediného senzoru v celém reportu.

## Pět údajů, které se nesmějí zaměnit

| Údaj | Co znamená |
|---|---|
| observed | Počet dodaných časů bez None; počítá i duplicitní čas. |
| expected_readings | Zaokrouhlený informativní počet podle nominálního počtu dnů a kadencí částí. |
| coverage_pct | Procento času období zastoupené daty podle samostatné časové podpory. |
| sparse_pct | Kolik procent celého období z pokrytého času zastupují jen řídká data; není to procento uvnitř coverage. |
| days_with_data | Počet místních kalendářních dnů, které mají alespoň 70 % časového pokrytí celého dne. |

Proto může být pokrytí vysoké i při mnohem menším počtu bodů, jestliže jde o pravidelnou historii po 15 minutách. Současně bude podstatná nebo veškerá část pokrytí označená jako řídká. Velký počet duplicit naopak nemusí zvýšit pokrytý čas vůbec.

## Přesný výpočet pokrytí a očekávaných počtů

Pro nominální počet dnů `d=max(0,period_days)`, podíly částí `fᵢ` a jejich kadence `cᵢ` platí informativní `E=Σ(d×fᵢ×cᵢ)`. Podíly vzniknou z délek segmentů oříznutých na okno a normalizují se jejich součtem. Kadence části je hustší z kadence zdroje a dostatečně podloženého odhadu části. Bez segmentů nebo průniku je jedna část s podílem 1. Na výstupu je expected_readings=round(E), expected_per_day=round(E/d), případně náhradní odhad při nulovém d.

**Samotné procento se již nedělí očekávaným počtem bodů.** `gs.pokryti_casem` vrátí pokryté minuty P a jejich řídkou část R. Platné okno má délku W ve skutečných minutách; bez něj se používá d×1440. Pro kladné W je podíl `q=min(1,P/W)` a řídký podíl `r=min(q,R/W)`. Procenta jsou 100q a 100r na jedno desetinné místo. Pokud E=0, publikovaná procenta jsou 0.

Podpora bodů má nejvýše 7,5 minuty na každou stranu, u souseda polovinu mezery, s ořezem na hranici okna. Řídkost je podle referenčního odstupu alespoň deset minut; samostatný bod je řídký. Algoritmus pokrytí se po změně časových vah R5 obecně **nerovná součtu vah statistik**. Podrobný [vzorec a kontrakt knihovny](cgm-statistiky-knihovna.md) je společný zdroj tohoto rozdílu.

Vstupní řádky musí být už vybrané do období. Argument window není náhradou tohoto předfiltru: i vzdálený cizí bod může nízkoúrovňovému helperu ponechat jednu stranu podpory. Ani rozdělení očekávaných počtů samo neověřuje source bodů; přebírá hotový vybraný proud.

### Chybějící hodiny a změna letního času

missing_hours je `max(0,1−q) × d × 24`, je-li E nenulové; missing_days je tento výsledek dělený 24. Používá nominální počet dnů, zatímco coverage s explicitním oknem používá jeho skutečné minuty. U jarního dne dlouhého 23 hodin a přesně polovičního pokrytí tedy coverage=50 %, missing_hours=12,0, ačkoli nepokrytá skutečná délka okna je 11,5 h. U podzimního 25hodinového dne stejná procenta dávají také 12,0 místo 12,5 h. Údaj nelze bez této meze číst jako přesný rozdíl hodin okna.

## Jak se počítá den s daty

Reportový `_dny_s_daty` jde od místní půlnoci po kalendářních dnech zóny reportu. Pro každý vybere jen časy od začátku včetně do konce bez pravého kraje a spočítá časovou podporu. Jmenovatelem je celý místní den v UTC: podle dne 23, 24 nebo 25 hodin. Alespoň 70 % se počítá včetně hranice.

U částečně zvoleného dne se čitatel ořízne na report, jmenovatel zůstává celý den. Plně doložených dvanáct hodin tedy nepřidá den; osmnáct hodin běžného dne jej přidat může. Obecný knihovní `dny_s_daty_okna` jde po posuvných 24hodinových úsecích a nejstarší zkrácenou část hodnotí vůči její vlastní délce. Tyto dva počty nemají být zaměňovány. Konsenzuální zdroje a meze interpretace dostupnosti CGM jsou uvedené v [medicínské kartě](../medicina/cgm-a-cas.md); zdejší rozdělení a prahy popisují implementaci GlucoBite.

## Kontext, náhradní větve a širší okna

`_apply_cgm_sources` načte dvojici a nastaví dva ContextVar pro aktuální sestavení. Samotný helper předchozí hodnoty neobnovuje. I prázdný výsledek nahradí dřívější volbu hodnotami None/[]; chyba načtení se naopak šíří před změnou. Při více segmentech zapíše jejich zdroje a hranice.

Konstrukce zdrojového predikátu má vlastní náhradní postup při chybě segmentů: primary, pak alespoň vyloučení manual/mock. `_resolve_cgm_sources` zachytává jen chybu segmentace, nikoli chybu při předchozím sestavování kvality zdrojů. Není to univerzální záruka dokončení libovolného poškozeného vstupu.

Historický trend si načte širší období, arbitráž i Python výběr provede v `_trend_cgm_from_one_query` a výsledek dočasně použije pro výpočet. Původní kontext vrací v try/finally; náhradní cesta a předchozí období používají `_cgm_sources_for_window`. Tento samostatný správce obnovuje své tokeny při výstupu. Přečtení této návaznosti zde nenahrazuje dosud samostatnou významovou kartu celého trendového producenta ani zkoušku souběhu requestů.

## Aktuální meze výběru

**Krátké předání na konci okna.** Ponechávání hranic po nejméně 30 minutách nemusí připojit poslední krátký zbytek časové osy. Reprodukce: starý zdroj má body v minutách 0–55 po pěti minutách, nový v 60, 65 a 70. Aktivní hranice jsou 0, 60 a 75; poslední se neponechá. Arbitráž zpracuje jen první část a vrátí jediný neomezený starý zdroj. Všechna tři měření nového se vyřadí z reportového výběru. Prodloužení stejného nového běhu na celých 30 minut již vytvořilo oba segmenty. Bezpodmínečný slib, že každý nepřekrývající se přechod zachová všechny body, by tedy nebyl správný.

**Výběr před kvalitou.** Souběh minutového zdroje s frozen a platného pětiminutového zdroje byl zpracován jako jediný vlastník prvního zdroje. Následné vyřazení frozen ponechalo nula řádků, ačkoli druhý zdroj dodal 24 platných bodů. Samostatný běh téhož algoritmu nad předem kvalitativně vybraným vstupem ponechal pětiminutový zdroj. Statistické API filtruje kvalitu už před arbitráží; shodná pomocná funkce výběru proto sama nezaručuje shodu vstupního proudu s reportem.

Obě situace byly reprodukované pouze na vymyšlených datech původními funkcemi, bez změny aplikace. Není tím doložen konkrétní případ na telefonu nebo v provozu. Chybějící část reportu sama o sobě nedokazuje, že přestal příjem nebo vyhodnocování alarmů; tyto cesty je třeba posuzovat samostatně.

## Rozsah ověření

31 vlastních definic má jednotlivé významové karty: třídy, metody, helpery a čtyři rozhodovací callbacky. Prošlo 113 samostatných syntetických případů přesných původních AST těl. Podmínky SQL byly sestavené skutečným SQLAlchemy a vybrané filtry vykonané jen nad tabulkou v RAM SQLite. Asynchronní načítání mělo výslovný paměťový nosič odpovědi; CPU nosič volal funkci v paměti, ne skutečný executor. Prohlídka původních testů a skriptů nebyla během jejich celých modulů.

Zkoušky zahrnuly kadence, řídké/duplicitní body, segmentové hranice, souběh, strop 24 segmentů, kvalitu, kontextové větve, částečné dny a oba DST přechody. Případy známých mezí potvrzují současné chování, **ne splnění žádoucího zachování všech platných dat**. Nebyl nově ověřen celý endpoint, cache, souběh, export HTML/PDF, prohlížeč, telefon, síť, nasazení ani klinická vhodnost. [Doklad a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).


## Odlišná denní brána Wellness

Výše popsaný `_dny_s_daty` používá skutečnou délku místního dne v UTC. [Denní Wellness](report-wellness.md) předává témuž obecnému coverage helperu místní hranice bez převodu před jejich rozdílem, a jeho jmenovatel tak zůstává 24 hodin i na DST. Jde o doloženou odlišnost konkrétního volajícího; obecné tvrzení o stejné denní dostupnosti těchto ukazatelů by nebylo správné.
