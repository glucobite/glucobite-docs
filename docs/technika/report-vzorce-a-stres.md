# Souhrnné vzorce, noční bazál a stres v reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Korelace a interpretace](../medicina/report-souvislosti.md) · [CGM čas a váhy](../medicina/cgm-a-cas.md) · [Reference 15 definic](../reference/backend/report-vzorce-a-stres.md)

**TECH-REPORT-PATTERNS-STRESS.** Tato část převádí již spočítané údaje na souhrnné karty a připravuje některé časové a korelační podklady. Karta neznamená diagnózu, potvrzenou příčinu ani návrh nové dávky. Je nutné rozlišit podmínku pro výpočet čísla, podmínku pro vytvoření karty a pravidlo, které ji nakonec zobrazí v konkrétním boxu.

## Od měření ke kartě vedou oddělené kroky

```mermaid
flowchart TD
    A[Vybrané CGM a dávky] --> B[Hodinová nízká okna]
    A --> C[Časy bazálních dávek a noční TBR]
    A --> D[CGM dny s dostatkem dat]
    D --> E[Den nebo týden s vybranými wearables]
    E --> F[Čtyři korelace a jejich nejistota]
    B --> G[advanced]
    C --> G
    F --> G
    H[Další předem spočítané souhrny] --> G
    G --> I[Pravidla pro sestavení karet]
    I --> J[Seznam patterns]
    J --> K[Renderer: hlavní a sledované souvislosti]
```

`_detect_patterns` sám nepočítá události, bazální dávku ani korelaci z původních záznamů. Čte advanced a vrací nové slovníky s icon, title, text a tone. Korelační karty mají navíc metadata a sledujeme. Vstup nemění. Používá aktuální české katalogové texty, nikoli samostatnou opisovanou větu v příručce.

Tato funkce může vrátit jedenáct karet. Zkrácení hlavního přehledu a lékařského souhrnu se děje až v [rendereru reportu](report-skladani.md). Některé korelace se přesunou do sledovaných nejistých souvislostí. Chybějící karta může znamenat nesplněný práh, nedostatek dat, nepočitatelnou korelaci i chybějící podklad; není to obecné potvrzení nepřítomnosti jevu.

## Přesné podmínky souhrnných karet

Tyto hodnoty jsou implementační výběrová pravidla GlucoBite. Nejsou zde vydávány za samostatně klinicky ověřené cíle pro změnu léčby.

| Karta | Současná podmínka |
|---|---|
| Časté malé korekce | correction_ratio alespoň 40 %, průměr korekce přísně nad 0 a nejvýše 3,5 U, počet korekčních bolusů alespoň 15. |
| Hypoglykémie v noci | Celkem alespoň 3 epizody, nočních alespoň 2 a jejich podíl alespoň 40 %. Titulek uvádí počet z celku. |
| Bazál a noční TBR | Dostatečný bazální podklad podle has_basal a číselné noc_tbr na nebo nad společnou mezí TBR pod 3,9: 4 %, při explicitní skupině senior 1 %. |
| Ranní vzestup | Předem spočtené dawn.detected je pravdivé. Zde se znovu nevyhodnocuje denní vzestup ani počet dnů. |
| Hypo po korekci | correction_overshoot_count alespoň 3. Karta popisuje zaznamenanou návaznost, neprokazuje příčinu. |
| Inzulin při nižším Wellness Score | Číselné ir_modifier alespoň 15 %. Varianta textu závisí na metodě normalizace. |
| Konkrétní hodinová okna | V hypo_hours jsou alespoň dvě dvojice. Text vezme první tři; producent mohl vrátit až pět. |
| HRV a následující TBR | Číselné r z hrv_next_tbr, včetně známé nuly. |
| Kroky a následující TBR | Číselné r z steps_next_tbr. |
| Týdenní HRV a CV | Číselné r z weekly_hrv_cv, počet má jednotku týdnů. |
| Skóre spánku a CV | Číselné r z sleepsc_cv. |

Věková skupina je argument _detect_patterns, který hlavní builder předá už z dříve vypočteného věku. Přítomnost advanced.user_profile s jinou hodnotou ji zde nenahrazuje. Starší přímé volání bez age_group použije standardní větev.

### Metoda čísla se promítá i do textu

U ir_method=tdd_fallback se popis vztahuje k denní dávce. U metody TDD vůči součtu AUC čistých jídel, včetně staršího payloadu bez ir_method, se popisuje inzulin na jednotku této plochy, nikoli prostá denní dávka. Pravidlo mezi těmito výklady samo neprovádí převod. Číslo ir_modifier a jeho vstupní skupiny připravuje předchozí producent.

Při corr_ratio alespoň 40 % může tato karta doplnit údaj o korekcích. U malé korekční karty se věta o úspěšnosti přidá jen pro číselnou **nenulovou** correction_success_rate. Známá nula se tedy v této konkrétní doplňkové větě vynechá stejně jako None; není správné z absence věty dovodit, že byla úspěšnost známá a příznivá. Samotná karta může dál existovat a jiné části reportu mohou stejný souhrn zobrazovat samostatně.

Bazální text použije jeden typický čas, pokud existuje; jinak vyjmenuje shluky, například 08:00 / 20:00. Nevytváří z nich průměr 14:00. Při chybějícím spread_h nedopisuje větu o pravidelnosti. Při spread_h alespoň 3 hodiny uvádí kolísání času, jinak pravidelnou větev popisu. Ani tato klasifikace nemění dávku.

## Jak vznikne hodinové nízké okno

`_hypo_hours_from_cgm` nejprve vynechá chybějící hodnotu či čas a nad celou řadou spočítá statistické časové váhy. Do každé místní hodiny vloží celou váhu příslušného bodu; nerozděluje ji mezi hodiny. Potom musí současně platit:

1. Nezaokrouhlený vážený podíl hodnot přísně pod 3,9 mmol/L v hodině je alespoň 10 %.
2. Nějaký podprahový bod v této hodině existuje alespoň ve třech různých místních datech.
3. Tato hodina má nejméně 70% časové pokrytí alespoň v polovině dnů období.

Počet nízkých dnů je podmínka podle přítomnosti bodu, ne další součet jeho váhy; i nulově vážená duplicita by v přímém vstupu mohla ovlivnit tento počet. Vlastní procento je však vážené. Jedna hodina s dostatkem bodů jediné noci nestačí.

Period_days dává počet dnů požadovaného období. Pokud chybí, použije se počet různých dat dodaných bodů. Nejde automaticky o stejný jmenovatel, jestliže v celém dni žádné body nebyly. Běžný caller předává kladnou délku reportu; helper není validátorem libovolného nekladného parametru.

Výsledné podíly se zaokrouhlí na jedno místo, seřadí sestupně podle této již zaokrouhlené hodnoty a vezme se prvních pět hodin. Shody zachovají pořadí, ve kterém hodiny vstoupily do seznamu. Souhrnná karta má navíc vlastní minimum dvou nalezených hodin a vypíše nejvýše tři z nich. Výpočet hodiny, vytvoření karty a úplnost zobrazeného seznamu jsou tedy různé úrovně.

## Pokrytí úseku a statistické váhy nejsou totéž

`_pokryti_useku_pct` převádí místní hranice do UTC a dělí minuty z `gs.pokryti_casem` skutečnou délkou úseku. Nezaokrouhluje a sám výsledek neomezuje na 100 %. Při nekladné délce vrátí 0. Jeho vstup musí být již vybraný do správného období.

Argument okno ve sdílené knihovně není náhradou předfiltru cizích bodů. Syntetický bod mimo úsek může pomocnému pokrytí ponechat jednu stranu podpory; toto chování a rozdíl pokrytí proti R5 vahám jsou v [kontraktu knihovny](cgm-statistiky-knihovna.md). Volající zde body seskupují do konkrétního místního dne či hodiny. Místní úsek může mít při změně času jinou skutečnou délku, proto se jeho minuty odvozují z UTC hranic.

## Bazální podklad a noční TBR

`_basal_nocturnal_insight` dostane už vybrané dlouhodobé dávky, bez prostřiků a smazaných záznamů. Neověřuje tyto vlastnosti znovu. Bez alespoň deseti dávek v sedmi různých místních datech vrátí pouze has_basal=False. **Tento příznak může znamenat nedostatek analytického podkladu, ne nepřítomnost bazální léčby.**

Po splnění brány počítá jednotky za den ze součtu zaznamenaných dávek děleného počtem dat, ve kterých nějaká taková dávka byla. Den bez záznamu se ve jmenovateli nestane automaticky dnem s nulovou dávkou. Například deset dávek po 10 U v sedmi datech dává 14,3 U na zaznamenaný dávkový den, nikoli průměr přes libovolně delší období reportu.

Noční body vybírá podle místních hodin 00:00–06:00 bez pravého kraje, ale váhy získá předem z celé CGM řady. Aby se noc_tbr vůbec uvedlo, potřebuje alespoň tři noci s nejméně 70% pokrytím. Jakmile je tato brána splněna, podíl používá **všechny noční váhy dodané řady**, i z dalších hůře pokrytých nocí. Nejde o přepočet jen nad vybranou trojicí dobrých nocí. Bez splnění brány je noc_tbr=None.

### Typický čas bazálu se počítá po kruhu

Hodiny 23 a 1 jsou sousední, nikoli dvojice s prostředkem v poledne. `_circular_typical_hour` je převede na úhly a vezme průměr sinusů a kosinusů. Délka výsledného vektoru r popisuje soustředění; při r přísně pod 0,5 se jeden typický čas nevydá. Při rovnosti se větev s časem ještě použije.

Při přijatém středu se dopočítá medián odchylek zabalených do intervalu [−12,12) a posune střed. Spread_h není směrodatná odchylka: je to absolutní odchylka na indexu floor(0,9×(n−1)) v seřazeném seznamu, na jedno desetinné místo. Vnější bazální helper typický čas dále zaokrouhlí na celou hodinu modulo 24.

Shluky jsou celé hodiny po round a modulo 24, kde je alespoň 25 % vstupních dávek. Dvě stejně velké skupiny v 08:00 a 20:00 nemají jeden převažující střed; vrátí se neznámý typický čas a tyto dva shluky. Ani tato metoda neposuzuje vhodnou dobu aplikace, jen popisuje zaznamenané časy.

## Generické denní a týdenní korelace

`_compute_fable_correlations` nejprve ponechá místní CGM dny s alespoň 70% časovým pokrytím. Pro ně spočítá standardní TBR a CV s vahami oříznutými na daný den. Nejsou-li takové dny, vrátí prázdný výsledek a wearable resolver se nevolá.

Z min/max těchto dat si přes resolved_daily načte HRV, skóre spánku a kroky s aktuálně předanými preferencemi zdrojů. Nevytváří vlastní pevnou volbu Oura nebo Garmin; tu spravuje [registr a priorita wearables](priorita-wearables.md). Rozmezí resolveru odpovídá rozmezí kvalifikovaných CGM dnů, nepřidává před něj další den jen pro první opožděný pár.

| Klíč | Vstup x | Vstup y | Co představuje n |
|---|---|---|---|
| hrv_next_tbr | HRV dne D | Standardní TBR dne D+1 | Dostupné denní dvojice |
| steps_next_tbr | Kroky D | Standardní TBR D+1 | Dostupné denní dvojice |
| sleepsc_cv | Skóre spánku D | CV D | Společné dny |
| weekly_hrv_cv | Průměr HRV vlastních dostupných dnů týdne | Průměr denních CV vlastních dostupných dnů týdne | Společné ISO týdny |

Denní lag nehledá náhradní nejbližší den a neinterpoluje mezery. Týdny se seskupují podle **ISO roku a čísla týdne**, nikoli pouze kalendářního roku. Jejich průměry mají vlastní podmnožiny dnů a žádné další minimum délky úplného týdne. V reprodukci mohl týdenní pár vzniknout z HRV v pátek a CGM v pondělí, přestože neexistoval žádný společný den. Počet týdnů se nemá vydávat za počet párovaných dnů.

Všechny tyto cesty delegují moderní korelace_s_nejistotou, s výchozím minimem osmi párů a dalšími pravidly nejistoty z [medicínské karty](../medicina/report-souvislosti.md). Vnitřní funkce _pearson je jen obal tohoto výpočtu. Není totožná se starším `_pearson_r`, který u nedostatku či nulového rozptylu vrací samotnou nulu a nemá interval ani stav dostupnosti. Pro starší helper nebyl nalezen současný aktivní volající v tomto exportním modulu.

### Karta důvěřuje metadatům producenta

Vzorcová funkce převezme známé r, n, interval a příznak jiste. Sama z n znovu neodvodí dostupnost nebo sílu. Jiste=False či chybějící příznak znamená sledujeme=True; hlavní a sledovaný seznam rozdělí renderer. Známá korelace r=0 je číselná a nevypadne jen kvůli nule. Neznámé r=None se vynechá.

Při chybě generického resolveru nebo výpočtu korelační helper sám výjimku nechytí. Hlavní builder má úzký try/except a uloží fable_corr={}. Tento konkrétní náhradní postup nepřidá položku do degraded_sections; prázdný souhrn tak v této cestě nemá vlastní důvod odlišující chybu od chybějícího podkladu. Izolovaná zkouška vykonala i původní rodičovský try blok, nikoli celý builder.

## Stres a TIR jsou párované po dnech

`stres_tir_po_dnech` dostane Garmin čas/stres a CGM čas/hodnotu. Stres=None vynechá, ale nula je platná číselná hodnota. Pro každý místní den s oběma zdroji a dostatečným CGM pokrytím spočítá obyčejný denní průměr stresu a časově vážený standardní TIR. Obě denní hodnoty zaokrouhlí na jedno místo **před** korelací. N je počet dnů, ne množství minutových vzorků.

Korelace se počítá při nejméně osmi denních párech stejným moderním helperem. Výsledek navíc obsahuje pairs s date/stress/tir a jednotka=dni. Známá síla vztahu a příznak jiste pro hlavní box jsou různá metadata. Výsledek neprokazuje směr příčiny a nejde o vyhodnocení akutní stresové situace.

### Stresová cesta má jiné horní časové omezení

`calc_stress_cgm_corr` čte Garmin řádky pro účet od since s nenulovým stresem. Bez nich vrátí zkrácený objekt s r=None, n=0, prázdnými pairs a interpretací nedostatku dat; některá pole moderního korelačního výstupu v této větvi chybějí. Nečte potom CGM vůbec.

Druhý dotaz čte CGM téhož účtu od since a s dynamickým CGM_SENSOR_ONLY. Vlastní arbitráž nenastaví, očekává ji z hlavního sestavení. **Ani jeden z těchto dvou dotazů nemá horní mez period_to.** Funkce tudíž může zahrnout i dostatečně pokrytou část dne za pravým krajem zbytku reportu. Následný denní helper ji sám neodmítá podle reportového konce, protože jej nedostává.

Pro syntetické uzavřené okno [1. 7.,9. 7.) zůstalo při přísném ořezu osm společných dnů. Původní stresová cesta nad vyhovujícími dostupnými daty navíc z 9. 7. do 20:00 spočítala devět párů a zahrnula datum 9. 7. Kontrola spojila skutečnou konstrukci obou původních SQL dotazů bez horní meze s původním výpočtem nad explicitní paměťovou odpovědí. Není to nové načtení produkční DB ani doložený report konkrétního člověka.

Při porovnání stresové části s ostatními souhrny se tedy nemá automaticky předpokládat totožný konec období. Je to současné doložené omezení, nikoli nově zavedené časové pravidlo. Aplikace zůstala beze změny.

## Rozsah ověření

15 nových definic má jednotlivé významové karty a 74 nových syntetických případů. Běžela původní AST těla, skutečné časové váhy a pokrytí původní čisté knihovny, dosavadní Fisherovy helpery, původní Translator a rekonstruované původní literální katalogy. Katalogy se vyhodnotily jako data, bez vykonávání jejich kódu; tato sada zkoušela český výstup a neznamená novou odbornou aprobaci textů.

Resolver wearables, modelové sloupce a DB odpovědi byly výslovné paměťové nosiče. SQL se skutečně sestavilo a zkompilovalo, ale neběželo nad reálnou databází. Původní úzký rodičovský try blok se ověřil odděleně od celé aplikace. Výstup počítá i charakterizaci časového omezení, ne jeho schválení jako konzistentního reportového období. Nebyl ověřen skutečný účet, integrace, celý builder/HTML/PDF, browser, telefon, executor, souběh, cache, nasazení ani klinická vhodnost. [Důkaz a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).
