# Grafy a číselné popisky reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Statistiky a percentily](../medicina/statistiky.md) · [Reference funkcí](../reference/backend/report-grafy.md)

Tato stránka popisuje převod připravených dat na čáry, pruhy, šipky a číselné texty. **Výpočet ukazatele, jeho dostupnost a způsob vykreslení jsou samostatné kroky.** U miniaturního AGP je zde ověřen také původní datový producent. U ostatních grafů je rozsah kontroly vymezen na prezentaci a konkrétní části volajícího.

Stav odpovídá [dokumentovanému snímku reportu](../zmeny/vydani.md). Vlastník: reporty. Ověření 18. října 2026 zahrnuje 109 izolovaných kontrol Pythonu a 10 kontrol původního syntetického SVG v prohlížeči; neznamená klinické převzetí celého reportu.

## AGP: od měření k patnáctiminutovým slotům

**CALC-REPORT-AGP.** AGP skládá více dní do společné osy 24 hodin. Není to záznam jednoho skutečného dne ani předpověď. Aktivní producent _agp_body dostane již vybraná CGM měření a hranice období. Vynechá řádky s chybějící hodnotou nebo časem, odvodí [časové váhy](../medicina/cgm-a-cas.md) nad celou řadou a vytvoří 96 slotů místního dne.

Slot se určuje celým podílem (hodina × 60 + minuta) / 15. Eviduje hodnoty s vahami a množinu různých místních dat. Pro výpočet musí mít nejméně **sedm různých dní** a alespoň jednu kladnou váhu. Samotný velký počet bodů z jednoho dne nestačí. Vypočtené vážené percentily 5, 25, 50, 75 a 95 se zaokrouhlují na dvě desetinná místa. Algoritmus váženého percentilu má [samostatný výklad](../medicina/statistiky.md).

Reportová varianta s_mezerami=True zachová všech 96 slotů a v nezpůsobilých místech vloží neznámé percentily. Varianta pro API s False tyto sloty vynechá. Pokud není způsobilý ani jeden slot, obě vrátí prázdný seznam.

Hranice okna pro vážení nejsou obecný filtr libovolně předaných řádků. Původní knihovna ořezává levou a pravou polovinu váhy zvlášť; bod mimo okno může ponechat nenulovou protější polovinu. Producent proto spoléhá na předchozí výběr měření. Aktuální interní reportový dotaz má čas >= period_from a < period_to a senzorový filtr. Tato kapitola tento SQL průchod pouze četla; vykonána byla matematická část nad syntetickými vstupy.

Ponechaný pomocník _agp_block_index vrací **pětiminutový** index 0–287. Jeho dohledaná použití jsou ve starších ověřovacích skriptech a testech časového pásma. Aktivní _agp_body jej nevolá. Není tedy správné odvodit velikost dnešních reportových slotů z jeho staršího komentáře.

## Kdy se AGP ukáže

Renderer ještě posoudí quality.days_with_data:

| Doložený počet kvalifikovaných dní | Výsledek |
|---|---|
| Méně než 10 | AGP se skryje, zobrazí se důvod a odkaz na denní křivky v reportu |
| 10 až 13 | Profil se může zobrazit se štítkem orientační |
| Alespoň 14 | Bez tohoto orientačního štítku |
| Neznámý počet ve starším vstupu | Kompatibilně zobrazení neblokuje |

To je jiná podmínka než sedm různých dní pro konkrétní slot. Počet dní s daty se zde nepřepočítává. Programová pravidla sedmi dní, hranic 10/14 a přesného vážení jsou v této kartě popisem implementace. Citace v aplikaci sama není doložením klinické vhodnosti každé z těchto voleb; odborný přezkum zdrojů má svůj stav v [bibliografii](../medicina/zdroje.md).

Prázdný profil bez informace o příliš malém počtu dní dostane text o nedostupnosti dat. Žádná z těchto větví neprovádí nový sběr ani automatické prodloužení období.

## Miniaturní SVG pro lékařský souhrn

Miniatura je samostatná serverová větev. Používá plátno 560 × 110, vodorovnou kreslicí šířku 526 a výšku 84. Čas 0–24 hodin převádí lineárně na x = 28 + hodina / 24 × 526. Glykémii omezuje na **2–16 mmol/L** a převádí obráceně na osu y; hodnoty mimo tento rozsah skončí na příslušném okraji.

Při více než 48 vstupních bodech vezme každý druhý. Pro běžných 96 slotů tak ponechá 48 pozic po půlhodině. Nejde o průměrování sousedních slotů; liché pozice se přeskočí.

Světlý polygon skládá horní p95 dopředu a dolní p5 v opačném pořadí. Tmavší polygon obdobně p75 a p25. Medián tvoří jedna SVG cesta. Osobní rozmezí se promítne do světlého pozadí a dvou čárkovaných hranic, se stejným ořezem osy. Aktuální pomocníci pořadí bodů nemění a neprovádějí další validaci jednotek nebo mezí.

### Chybějící slot není v miniatuře vždy vidět jako mezera

Pomocník _agp_pts odstraní neznámé percentily a vrátí jen známé souřadnice. _agp_line poté sestaví jedinou spojenou cestu; nezačne nový úsek po chybějícím slotu. Také polygon spojí zbylé vrcholy. **Datový producent tedy mezeru zachová, ale tato miniatura ji překlene.** Jde o FIND-D3-613.

Původní producent i celá větev miniatury byly vykonány nad 14 syntetickými dny. V každém dni chyběl slot 12:00, ostatní měření byla po 15 minutách. V datovém výstupu je p50 pro 12:00 neznámé. Po půlhodinovém výběru ale SVG spojí 11:30 rovnou s 12:30. Prohlížeč tuto spojnici skutečně vykreslí.

Nález se týká této serverové miniatury. Neprokazuje stejné chování hlavního interaktivního grafu nebo mobilního grafu; ty mají vlastní vykreslovací cesty. Ani spojnice nevytváří nové uložené měření. Její omezení je v tom, že pohledem na miniaturu nelze vždy rozpoznat nevyhodnocený čas.

### Souhrnný popisek Medián a IQR

Čára obsahuje mediány jednotlivých slotů. Číselný popisek **„Medián“ pod miniaturou** však vzniká jako aritmetický průměr zbývajících p50 a zaokrouhlení na jedno místo. Podobně číselné konce popisku IQR vznikají průměrem p25 a p75. Nejde o nový výpočet mediánu či kvartilů všech měření a nejde ani o medián hodnot zobrazené čáry. To je FIND-D3-614.

V ověřeném syntetickém příkladu mají všechny dostupné sloty před 16:00 hodnotu 4 mmol/L, od 16:00 hodnotu 13 mmol/L; slot 12:00 chybí. Po výběru a odstranění mezery zbývá 31 hodnot p50 = 4 a 16 hodnot p50 = 13:

- Průměr zobrazených mediánů = (31 × 4 + 16 × 13) / 47 = přibližně 7,064, v popisku **7,1 mmol/L**.
- Medián těchto 47 hodnot je **4 mmol/L**.
- Protože jsou hodnoty každého jednotlivého slotu přes dny stejné, obdobné průměrování p25 a p75 vytvoří popisek IQR **7,1–7,1**. Toto rozpětí nepopisuje celkový rozptyl mezi ranními a večerními měřeními.

V dokumentaci je zachován skutečný význam zobrazovaného čísla. Nálezy nejsou hlášením konkrétního pacientského incidentu a aplikace se při jejich ověření nezměnila.

## Graf záchranných sacharidů a doby zotavení

Bodový graf přebírá již připravené příhody. Vodorovná osa používá gramy sacharidů, pokud producent uvede x_unit=g; jinak pseudojednotky. Renderer jednotky sám nepřevádí. Rozsah je nejméně 30 g s rezervou 5 g nad dodaným maximem, nebo nejméně 3 pseudojednotky s rezervou 0,5. Svislá osa má nejméně 60 minut a rezervu 15 minut nad předaným maximem.

Souřadnice x je lineární bez ořezu. Souřadnice y omezí jen horní hodnotu doby zotavení na maximum osy; zápornou dobu samotný helper neořízne. Volající trendové čáry záporné odhady na nulu omezuje zvlášť. Běžná data musí mít platné nezáporné hodnoty.

Všechny body mají stejnou modrofialovou barvu. Barva neoznačuje rychlost zotavení za správnou či nesprávnou a graf nemá léčebný cíl „zotavit se do 30 minut“. Výklad konkrétního postupu léčby nelze odvodit z této vizualizace. Tato kontrola nepočítala příhody, regresi ani potřebné množství sacharidů.

Histogram časů zotavení používá jednu neutrální barvu. Šířka je zaokrouhlený podíl počtu příhod na předaném celku. Každý kladný počet má minimální viditelnou šířku 4 px: například jedna z tisíce příhod může být popsaná 0 %, a přesto má malý pruh. Přesný počet zůstává vedle grafu. Nejde o druhou procentní hodnotu.

## Wellness, fáze spánku a šipky

Pruh složky Wellness zobrazuje příspěvek dělený maximální vahou. Známá nula je hodnocená složka s prázdným pruhem. Neznámý příspěvek nebo included=False vytvoří šedý řádek nehodnoceno, případně důvod a poznámku o základu. Barva pruhů je neutrální. Helper neurčuje samotné skóre, jeho klinickou platnost ani dostupnost celého boxu.

Pruh fáze spánku vynechá nekladný podíl a jinak vykreslí dodané procento bez vlastní normalizace. Volající požaduje dostupný přehled a známé tři hlavní podíly; zbytek počítá jako max(0; zaokrouhlené 100 − součet). Zbytek pod 1 % samostatně nekreslí. Barvy identifikují fáze, nejsou verdiktem o kvalitě spánku.

Šipky rozdílu TIR, GMI, CV a TDD používají při absolutním rozdílu < 0,5 vodorovnou šipku. Přesná rovnost 0,5 již ukáže směr s číslem; všechny směrové šipky mají neutrální barvu. Parametr higher_is_better je kvůli kompatibilitě stále v signatuře, ale barvu neovlivňuje. TIR používá procentní body, TDD jednotky U a ostatní odpovídající předanou jednotku. Chybějící předchozí číslo šipku odstraní; chybějící současné číslo musí řešit volající.

Pomocník pro trend HbA1c, hmotnosti a BMI má starší trojici šipka/text/barva. Současné karty z ní ale přebírají pouze první dvě položky; barva v této návratové trojici sama není důkazem barevného hodnocení karty. Původní volající část byla v kontrolách vykonána.

## Formátování není validace

| Pomocník a oblast | Současné chování a mez |
|---|---|
| Desetinná hodina jídla | Celá hodina a zaokrouhlené minuty; nepřenáší případných 60 minut do další hodiny. Syntetický vstup 16,999 vrací 16:60; běžné průměry producent zaokrouhluje na dvě desetinná místa. Výskyt vadného času v provozu zde prokázán nebyl. |
| Četnost hypoglykémie | Jedno desetinné místo s čárkou či tečkou podle předaného nastavení; neznámé číslo je pomlčka. |
| Číselné údaje nevyhodnoceného Wellness | Přijímá int/float, ostatní typy nahradí pomlčkou. Nevypočítává dostupnost a není úplnou validací typů. |
| Laboratorní číslo | Známý počet desetinných míst používá pevný formát. Jinak obecný formát; při vědecké notaci přejde na celé číslo. Velmi malé číslo tak může být zobrazeno jako 0; rozsah hodnot a katalog markeru řeší jiné vrstvy. |
| Počet měření či porovnání | Nejprve převod int, tedy odříznutí zlomku, pak české oddělení tisíců mezerou nebo anglické čárkou. |
| Datum | Přeskládá první tři části prvních deseti znaků z roku-měsíce-dne na den.měsíc.rok. Neověřuje platnost kalendářního data a nepřevádí časové pásmo. |
| Rizikové indexy | Známá hodnota a spocteno=True se vypíše na dvě místa, jinak nedostatek dat. Známá nula je v helperu platná. Konkrétní volání MODD však předává bool(modd), takže nulové MODD označí jako nedostatek dat; dostupnost některých jiných indexů má odlišné příznaky. |

Pruhy neomezují libovolné vstupy na 0–100 %. Předání příspěvku většího než maxima může vytvořit šířku nad 100 %, kterou vizuálně ořízne okolní kontejner. Připravené HTML popisky se v některých helperových větvích připojují přímo; obecné uživatelské texty musí být ošetřeny ve volajícím. Ověření formátovače není důkaz bezpečnosti všech datových vstupů celého rendereru.

## Rozsah důkazů

Vykonáno bylo 22 původních definic: 20 vnořených pomocníků rendereru a dvě exportní funkce AGP. Závislosti časových vah a vážených percentilů zůstaly původní. Dále se vykonala celá původní větev SVG miniatury s jejími podmínkami a legendou, přesná nastavení os bodového grafu a vybrané sestavení zdravotních karet.

První numerický běh měl 107 úspěchů ze 108: očekával obecné odfiltrování řádků mimo vážené okno. Čtení původní funkce ukázalo nesprávný předpoklad testu; samostatný rozklad obou polovin vah jej opravil. Původní neúspěšný výsledek i vysvětlení jsou uchovány. Konečný běh má 109/109 a prohlížeč dalších 10/10, bez dvojího započítání prvního pokusu.

Oba snímky původního syntetického SVG byly vizuálně přečteny na velké a úzké ploše. Nešlo o celý report, telefon nebo skutečnou pacientskou zprávu; drobné popisky miniatury nejsou náhradou podrobné tabulky. Šest vybraných historických revizí a 81 přímých volání doplňuje důkaz platnosti. [Souhrn provedených kontrol](../vyvoj/overeni-dokumentace.md#overeni-report-grafy).


[JavaScriptové grafy](report-grafy-javascript.md) mají samostatnou úplnou zdrojovou referenci 113 funkcí. Rozlišení pevných a navržených os, nehodnocených dní a bodů jídel doplňuje zdejší serverové SVG cesty.


[Producenti a časová okna AGP](report-agp-okna.md) mají samostatných 51 společných kontrol s historií: mobil vrací jen vyplněné číselné sloty, současný report předává obě hranice DTO a zachovává mezery. Nejde o nový výpočet percentilem ani opakované započtení zdejších kontrol grafů.
