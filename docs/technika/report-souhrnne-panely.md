# Souhrnné panely a pořadí položek reportu

**Výpočtové identity:** `CALC-REPORT-BVI` — Rozptyl absolutních kladných dávek u stejného názvu jídla a první tři skupiny; `CALC-REPORT-MIDI-VYBER` — Výběr nejnižšího a nejvyššího průměrného inzulinu na pseudojednotku porce; `CALC-REPORT-WELLNESS-VYBER` — Nejvýše dvě nejslabší známé složky vlastního Wellness.

[Technická příručka](README.md) · [Reporty](reporty.md) · [Reference funkcí](../reference/backend/report-souhrnne-panely.md) · [Stav vydání](../zmeny/vydani.md)

Report obsahuje i menší souhrny, které přebírají již připravená data, vybírají položky do omezeného prostoru a dávají jim čitelný popisek. Právě zde je důležité rozlišit chybějící údaj, pořadí zobrazení a skutečný výpočet zdravotního ukazatele.

Tato kapitola popisuje poslední doložený kód reportu. Ověření vykonalo dvanáct původních pomocných funkcí, deset původních řadicích callbacků a vybrané přesné úseky volajícího. Všechny vstupy byly syntetické. Vykonání celého reportu, sestavení podkladů z databáze a klinická validace jsou samostatné úkoly.

## Složky Wellness: nezapočtené a chybějící

GlucoBite Wellness je vlastní experimentální ukazatel. Tento panel sám neshromažďuje měření ani nepočítá celé skóre; dostává připravené složky a jejich dostupnost. [Podrobnosti zobrazení pruhů](report-grafy.md).

Pole included má přednost před náhradním odvozením. Pokud chybí, složka se považuje za zahrnutou právě tehdy, když její contribution není neznámé. Známých 0 bodů je tedy zahrnutá složka. Výslovné included=False ji vyloučí i vedle známého příspěvku; výslovné None zůstane nepravdivým výsledkem a nenahradí se odhadem.

Důvod se vybírá nejprve podle status:

| Stav | Zobrazený význam |
|---|---|
| not_collected | Uživatel tento druh dat nesbírá, nepoužívá prsten Oura |
| missing_data | Data za období chybějí |
| missing_data u HRV a Oura ve stavu used | Výslovný doplněk, že trend potřebuje alespoň pět dní |
| Jiný nebo nerozpoznaný stav | Nehodnoceno, bez dat z prstenu |

Starší vstup bez status odvozuje stav ze zahrnutí a ze stavu Oury. Nepoužívaný prsten znamená nesbíraná data, neprázdný jiný stav Oury znamená chybějící data a neznámý stav obecnou neznámost. Tato kompatibilita nedokazuje, že konkrétní spojení funguje; zobrazuje informaci předanou producentem.

### Nejslabší složky

Box vybírá nejvýše dvě složky s nejnižším poměrem příspěvek / maximální váha, a to jen při poměru **menším než 0,85**. Přesně 85 % maxima se nezařadí. Shodné poměry zachovají pořadí vložení: TIR, Bez hypo, Recovery, Spánek, HRV, pokud daná složka prošla dostupností.

TIR je základní kandidát. Bez hypo vstoupí jen se známým příspěvkem. Recovery a Spánek potřebují známé pole value, takže i známá nula se považuje za dostupnou. HRV používá pravdivost value; prázdná hodnota se nezařadí. Tyto podmínky jsou pravidly tohoto boxu, nikoli novým výpočtem dostupnosti Oury.

Výsledek pouze jmenuje složky. Text o spánkové hygieně, zátěži nebo úpravě léčby z tohoto pořadí nevzniká. Hranice 85 %, váhy a výběr dvou položek jsou vlastní prezentační volby GlucoBite.

## Dávky podle kategorie jídla

Řádek uvádí název kategorie, počet jídel, průměrnou, nejnižší a nejvyšší dávku a celkový inzulin. Dávky jsou v U a tisknou se na jedno desetinné místo. Chybějící číselné klíče mají výchozí nulu; výslovná nečíselná hodnota není totéž a může formátování odmítnout. Název kategorie se escapuje.

Tato funkce nepočítá průměr ani neurčuje, které dávky k jídlům patří. Producent musí předat již vypočtený souhrn. Samotná vysoká dávka v kategorii nedokládá nevhodnost jídla.

## Opakovaná jídla: AUC, vrchol a četnosti

Agregovaný řádek používá název jídla, počet výskytů, průměr a medián AUC, průměrný vrchol, směr změny AUC, úspěšnost a četnost překročení horní meze.

- Interní trend improving se vypíše jako **AUC klesá**.
- Worsening se vypíše jako **AUC roste**.
- Ostatní hodnoty se vypíší jako stabilní.

Šipky neudělují zdravotní známku. AUC, úspěšnost i TAR rate mají neutrální barvu. Úspěšnost a TAR rate potřebují známé procento a nenulový jmenovatel. Známých 0 % při kladném jmenovateli je platná hodnota; neznámé procento nebo nulový jmenovatel zobrazí pomlčku.

Průměrný vrchol má starší kontrolu pravdivosti: i číselná nula se skryje. Vstupy mají být fyziologicky smysluplné hodnoty producenta; kontrola tohoto kontraktu není důkazem, že se nula v reálném souhrnu vyskytuje.

Celková úspěšnost pod tabulkou je **součet úspěchů / součet hodnocených výskytů × 100**, zaokrouhlený na jedno místo. Není to průměr procent jednotlivých jídel. Například 1 ze 2 a 9 z 18 dá dohromady 10 z 20, tedy 50 %. Výběr a definici úspěchu musí doložit producent, nikoli tento formatter.

Poznámka o největším podílu na čase nad rozmezím vybere maximum pouze mezi jídly s podílem **větším než 20 %** a kladným tar_count. Přesně 20 % se nezařadí. Při shodě maxima se zachová první položka. Poznámka uvádí podíl a obecné „Probrat s lékařem“, nepřepočítává dávku.

## MIDI: nejméně a nejvíce inzulinu na porci

MIDI v této části je dodaný inzulin na pseudojednotku porce. Pseudojednotka není gram sacharidů; různé porce nemusí znamenat stejnou sacharidovou zátěž. Tento přehled proto používá slovní spojení **nejméně / nejvíce inzulinu na porci**, nikoli „nejlepší / nejhorší jídlo“.

Postup přímo v rendereru:

1. Pro každé pojmenované jídlo vezme insulin_per_portion; starší effective_icr použije pouze při úplné nepřítomnosti prvního klíče.
2. Neznámá hodnota se vynechá. Výslovné insulin_per_portion=None nepoužije starší náhradu.
3. Seskupí výskyty podle přesného názvu jídla.
4. Skupina potřebuje alespoň tři výskyty se známou metrikou.
5. Vypočte aritmetický průměr metriky a doprovodný průměr AUC.
6. Teprve mezi alespoň dvěma způsobilými různými názvy vybere minimum a maximum.

Chybějící či nepravdivé AUC má v tomto doprovodném průměru náhradu 0. Samotný renderer znovu neověřuje bolus, porci ani nezápornost metriky; spoléhá na výběr producenta. Pokud zbude jen jeden název, vypíše důvod vynechání srovnání. Při rovnosti všech průměrů může minimum i maximum označit stejnou první skupinu.

Syntetický příklad: tři výskyty A s hodnotami 1, 2 a 3 U/porce mají průměr 2. Tři výskyty B po 4 U/porce mají průměr 4. C se dvěma výskyty neprojde, i kdyby mělo nižší hodnoty. [Odlišný kontext statistik katalogu](../medicina/statistiky-katalogu.md) má vlastní vstupy a nesmí se zaměňovat s tímto výběrem reportu.

## BVI: rozptyl absolutních dávek

Bolus Variability Index v reportu je experimentální popis rozptylu zaznamenaných dávek u stejného názvu jídla. Nezohledňuje změnu velikosti porce, sacharidy, výchozí glykémii ani aktivní inzulin. Není návrhem dávky.

Výběr přijme pouze neprázdný název a známý bolus_u větší než 0. Skupina potřebuje alespoň tři takové dávky. Pro dávky d₁ až dₙ v U počítá:

- Průměr μ = součet dávek / n.
- Výběrovou směrodatnou odchylku s = √[součet (dᵢ − μ)² / (n − 1)].
- BVI = 100 × s / μ, zaokrouhlené na celé procento.
- Průměr a směrodatnou odchylku pro další zobrazení zaokrouhlí na jedno desetinné místo.

BVI se vypočte z nezaokrouhleného průměru a odchylky. Až následně se seřadí sestupně podle již zaokrouhleného BVI a zobrazí první tři skupiny; shody zachovají pořadí vložení.

Řádek vypíše **zaokrouhlený průměr − zaokrouhlená odchylka / zaokrouhlený průměr + zaokrouhlená odchylka**. Není to minimum a maximum skutečných dávek, interval spolehlivosti ani doporučené dávkovací rozmezí. Dolní konec se neořezává na nulu.

| Syntetické dávky | Průměr | Výběrová odchylka | BVI | Vytištěná dvojice |
|---|---|---|---|---|
| 2, 4, 6 U | 4 U | 2 U | 50 % | 2,0 / 6,0 U |
| 1, 1, 10 U | 4 U | √27 ≈ 5,196 U | 130 % | −1,2 / 9,2 U |

Druhý příklad ukazuje, proč dvojici nelze číst jako možnou nebo doporučenou dávku. Výstup používá neutrální barvu a text „Rozptyl dávek u stejného názvu jídla“. Minimum tří záznamů a výběr tří skupin jsou vlastní pravidla aplikace. Kontroly reprodukují matematiku, nikoli klinickou vhodnost ukazatele.

## Jednotlivé jídlo v přehledu

Řádek jednotlivého výskytu ukazuje jméno, AUC, vrchol a jeho čas, čas bolusu, dávku, řetězec dávek a MIDI.

Známá nulová dávka i nulové MIDI se zobrazí. Čas bolusu se tiskne jako celé minuty se znaménkem; 0 znamená +0m. Při shared_bolus=True a neznámém MIDI se objeví „Sdílený bolus“ s vysvětlením přiřazení bližšímu jídlu. Známé MIDI má před touto poznámkou přednost.

Sloupec TAR? má vlastní přesnou hranici: vrchol **větší než osobní horní mez** dostane neutrální trojúhelník TAR; vrchol rovný mezi dostane neutrální OK. Chybějící vrchol má pomlčku v indikátoru. Není to totéž jako potvrzení, že všechny časové podmínky úspěšnosti jídla byly splněny.

Název jídla se escapuje. Řetězec doses_text je naopak již připravený obsah producenta a helper jej vloží přímo; totéž platí pro interní časový popisek. Číselné formátování není obecný validátor: výslovné None u vrcholu nebo času vrcholu může v jejich textovém sloupci vytvořit doslovné None, desetinný čas bolusu nesplní celočíselný formát. To jsou doložené hranice helperu; tento běh neprokazuje takové výstupy v provozu.

## ISF a barevné označení procent

ISF tabulka přebírá odhad citlivosti v mmol/L/U, rozsah, počet korekcí a příznak použitelnosti. Číselný formatter přijme int/float a tiskne dvě desetinná místa s jazykovým oddělovačem; řetězec obsahující číslo zůstane neznámý. Známá nula se zobrazí.

Použitelnost se **nepřepočítává z počtu korekcí**: rozhoduje předané pouzitelny. Kladný stav vypíše zeleně „ano“ s minimem, záporný stav šedě počet z požadovaného minima a ztlumí odhad. Rozsah potřebuje dvojici hodnot; jiný tvar zobrazí pomlčku. Správnost příznaku a odhadu patří [pravidlům ISF](../medicina/README.md).

Barvy TBR na kartách dne jsou jiná větev. Pomocník deleguje společné tabulce prahů: pod 3,0 mmol/L červeně od 1 % času, pod 3,9 od 4 %, ve větvi senior od 1 %. Neznámá hodnota nemá varovnou barvu. Vstup senior už zvolil volající. [Přesný původ a meze těchto pravidel](../medicina/report-semafory.md).

## Pořadí souhrnů a upozornění

| Místo | Pravidlo řazení | Omezení |
|---|---|---|
| Souvislosti hypo příhod | Klesající počet | Počty vznikají z prvních deseti předaných hypo příhod; shody zachovají pořadí vložení |
| Typy záchranných sacharidů | Klesající počet | Přehled z připravených počtů; neznámé názvy se escapují |
| Úvodní zjištění | Rostoucí číselná priorita | První tři; shody zachovají původní pořadí pravidel |
| Body k diskusi | Rostoucí číselná priorita | Prvních šest; řazení samo neurčuje nové zdravotní riziko |
| Jistota návrhu kalkulačky | high, medium, low, unknown | Ostatní klíče až potom podle řetězcového názvu; při prázdném přehledu pomlčka |

Číselné priority jsou pořadím aplikace, nikoli nezávisle validovanou stupnicí rizika. Tato kontrola vykonala řazení a omezení počtu; všechny podmínky vzniku jednotlivých upozornění musí být posouzeny v širší logice reportu.

## Obecné prezentační funkce

Karta souhrnu záchranných sacharidů vkládá dodaný název, hodnotu, barvu a poznámku. Sama neodvozuje množství sacharidů, rebound ani jejich správnost. Nápověda s otazníkem vkládá text přímo do title; tři současná volání používají interní popisy a číselnou horní mez. Není určena k přímému vložení libovolného uživatelského textu.

Ve zdroji zůstává pomocník mc pro obecné barvy. V aktuálním reportovém modulu nemá žádné přímé Python volání. Jeho historický vzorec se proto nevydává za pravidlo současných karet; reference jej eviduje jako ponechaný helper.

## Ověření a časová platnost

Konečný běh prošel **87/87 kontrolami**. Nezávislé očekávání BVI používá desetinný výpočet výběrového rozptylu; ostatní kontroly zahrnují hraniční počty, 85% hranici, pořadí při shodách, null/nulu, lokalizaci a původní omezení seznamů.

Historické revize slouží k odlišení současného popisu od odstraněných barev a hodnotících vět. Příručka uvádí současný výsledek; zachované interní názvy nejsou důvodem k návratu starých interpretací. [Záznam ověření a jeho meze](../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).


## Odkud přichází celé Wellness číslo

[Souhrnný producent a samostatná denní metoda](report-wellness.md) mají nově popsané datové brány a vlastní vzorce. Zdejší panel dostává jejich podklad; rozpis příspěvků sám není dokladem vydaného skóre. Současná kladná podmínka boxu skryje i platné skóre 0.
