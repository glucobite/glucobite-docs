# Jak report vybírá souvislost hyper epizody

[Technika](README.md) · [Reporty](reporty.md) · [Vznik hyper epizody](report-tar-rebound.md) · [Medicínské souvislosti](../medicina/report-souvislosti.md) · [Reference tří definic](../reference/backend/report-tar-souvislosti.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-tar-souvislosti-20261023)

Řádek hyper epizody může obsahovat jídlo, zaznamenané dávky, časový odstup, souvislost s předchozí hypoglykémií nebo další kontext. Kompatibilní klíč `root_cause` se v programu stále používá, ale dnešní texty popisují **souvislost v záznamech**. Nepotvrzují příčinu vysoké glykémie ani správnost dávkování.

Hlavní builder nejprve vytvoří standardní hyper epizody a případný osobní doplněk. Jejich spojenému seznamu předá stejnou klasifikační funkci. Ta mění původní slovníky v paměti, takže obě samostatně uložené sady následně nesou doplněné údaje. Toto přiřazování samo nemění skutečné události v databázi.

```mermaid
flowchart TD
    A[Hyper epizoda a její začátek] --> B{Nejbližší jídlo v předchozích 4 hodinách?}
    B -->|ano| C[Dávky kolem jídla: první čas a součet]
    C --> D[První splněné pravidlo: absence, časování, poměr, IOB, pizza, rychlý vzestup]
    B -->|ne| E[Předchozí hypo, jinak Garmin stres, jinak ranní okno]
    D --> F[Kategorie a vybrané údaje pro text]
    E --> F
    G[Předchozí hypo do 3 h] --> F
```

## CALC-REPORT-TAR-USUAL-DOSE — obvyklé U na 10 g

### Co se skutečně srovnává

Nejde o medián absolutní dávky. `_tar_median_u_na_10g` nejdříve seskupí řádky podle **ID konkrétního jídla v deníku**, sečte přiřazené U a pro každé takové jídlo vypočte:

    poměr_U_na_10g = součet_přiřazených_U / sacharidy_g × 10
    obvyklá_hodnota = medián poměrů nejméně tří různých jídel

Chybějící či nepřevoditelné gramy nebo U vynechá; gramy musí být kladné. Při opakovaných řádcích stejného ID zůstane první přijatá gramáž a dávky se sčítají. Minimum jsou **tři jídla po všech filtrech**, nikoli tři dávky nebo tři join řádky. Bez minima je výsledek None, ne nulová obvyklá dávka. Známé nulové U se zachovají. Helper sám není úplnou validací dat: například záporné U nebo nekonečné hodnoty neodmítá; to není tvrzení o jejich přijetí běžným API.

10 g/1 U, 30 g/3 U a 60 g/6 U mají všechny poměr 1 U na 10 g. Poloviční porce s poloviční dávkou se tedy tímto pravidlem nestane menší normalizovanou dávkou. Více časově přiřazených dávek ke stejnému jídlu se sčítá ještě před poměrem. Je to popis zaznamenaných událostí, ne návrh, kolik U podat příště.

### Odkud přichází historie a její hranice

Klasifikátor načítá jídla **stejného přesného názvu** a účtu, nesmazaná, se známými sacharidy. Připojuje rychlé nesmazané neprostřikové dávky v ±90 minutách kolem každého historického jídla. Nemá pevný počet dnů historie. Pokud zná `period_to`, jídlo musí být před ním; řadí je sestupně podle času a použije **limit 300 spojených řádků**, nikoli 300 různých jídel. Jedna událost s více dávkami může spotřebovat více míst a řez může být uvnitř skupiny.

Cache drží surovou historii pro daný název pouze během jednoho volání klasifikátoru. `_tar_median_bez_vlastniho_d15` potom pro každou posuzovanou událost znovu vyřadí její vlastní ID a známé časy **na konci období nebo později**. Teprve potom platí minimum tří cizích jídel. Starší třísloupcové řádky bez času ponechává; datum jim nedovozuje.

Neexistuje další omezení „jen před okamžikem posuzovaného jídla“. Retrospektivní report tak může použít i jiné pozdější jídlo uvnitř svého období. Také současné pojmenování či katalogový příznak nejsou automaticky historickým stavem v době jídla. Tato pravidla je třeba znát při srovnání dříve vytvořených reportových snapshotů.

Historický join a aktuální časové přiřazení neprokazují, že dávka patřila jen jednomu jídlu. Při překrytých oknech se může přiřazovat opakovaně. Není tu samostatné ověření skutečného podání nebo terapeutické srovnatelnosti jídel stejného názvu.

## CALC-REPORT-TAR-CONTEXT — první vyhovující souvislost

### Prefetch a jeho rozsah

`_add_tar_root_cause` je async čtecí výpočet. Pro neprázdné epizody nejprve provede čtyři přehledové query v tomto pořadí:

| Data | Rozsah a filtr |
|---|---|
| Jídla | Účet, nesmazaná, od nejstaršího začátku epizody minus 4 h do nejpozdějšího začátku včetně |
| Dávky | Účet, rychlé, nesmazané, bez prostřiku; předchozí rozsah rozšířený o ±90 minut |
| Garmin stress | Účet, známá hodnota, [nejstarší začátek−60min, nejpozdější začátek), poslední kraj bez |
| IOB | Účet, časový buffer 10 minut kolem rozsahu možných jídel |

Jen pokud se v načtených jídlech vyskytuje katalogové `meal_id`, následuje query pizza příznaků: deklarace `second_rise_declared` **nebo** návrh s `delayed_absorption` téhož účtu a meal_id. U tohoto návrhu není další časové omezení ani podmínka potvrzeného skutečného podání. Jde o existující příznak, nikoli nezávisle změřené složení jídla. Bez katalogového ID se tato cesta nespouští.

Historie poměrů se dotazuje až podle potřeby, nejvýše jednou pro každý název v daném volání. Prázdné epizody neprovedou žádnou query. Funkce nemá vlastní opakování, zachytávání chyb ani zajištění jednotného transakčního snapshotu napříč všemi await; tyto vlastnosti závisí na okolí.

### Výběr jídla a dávky

Pro každou epizodu vybere **nejnovější jídlo v intervalu [začátek−4h, začátek]**. Novější záznam má přednost; jídlo až po epizodě se nevybírá. Gramy převede na číslo a použije jen kladné, jinak v kontextu zůstanou neznámé.

Všechny načtené rychlé dávky v **±90 minutách od tohoto jídla, oba kraje včetně**, se připojí časově. U se sčítají a vypíší na jednu desetinu. Rozhodnutí o časování používá **první** dávku, ne nejbližší nebo největší. Například dávka před jídlem a další po něm nezpůsobí kategorii „dávka po jídle“, jestliže první byla před ním. Okno může zahrnout i dávku pozdější než začátek hyper epizody; tento retrospektivní součet není časově zaručenou příčinou jejího vzniku.

### Pořadí kategorií, pokud jídlo existuje

Nižší pravidla se zkoušejí jen dokud žádné předchozí nevybralo kategorii.

| Pořadí | Kategorie v datech | Přesné pravidlo |
|---|---|---|
| 1 | Bez zapsane davky | Žádný načtený rychlý dávkový řádek v ±90 min; neznamená důkaz, že člověk inzulin nepodal |
| 2 | Davka po jidle | První dávka striktně více než 15 min po jídle |
| 3 | Mensi davka nez obvykle | Známé kladné gramy i součet U>0, známý medián a aktuální U/10g striktně pod 0,8×mediánem |
| 4 | Nizky IOB pri jidle | Epizoda 30–120 min po jídle včetně a nejbližší známá hodnota IOB do ±10 min je striktně pod 0,5 U |
| 5 | Pozdni vzestup (pizza priznak) | Odstup striktně nad 120 min a získaný pizza příznak |
| 6 | Rychly vzestup po jidle | Maximum CGM 25–35 min po jídle minus minimum CGM v ±7,5 min kolem jídla je striktně nad 3,0 mmol/L |
| 7 | Po jidle | Jídlo existuje, předchozí podmínky nevybraly nic |

IOB nula je známý nízký údaj, None není nulový aktivní inzulin. Při stejné vzdálenosti se vybere dřívější řádek; pokud má neznámou hodnotu, funkce znovu nehledá jiný známý kandidát. Samotný nejbližší bod nenahrazuje rekonstrukci skutečného průběhu IOB.

„Vzestup za 30 minut“ je uvedená **kombinace extrémů dvou oken**, nikoli směrnice nebo rozdíl dvou přesných časových bodů. Stačí jeden bod v každé části; není vlastní minimum pokrytí či počtu. Hodnota přesně 3,0 pravidlo nesplní. CGM část se nepočítá, pokud už vyhrála absence dávky, časování, medián, IOB či pizza.

Časování se porovnává raw proti 15, ale `bolus_timing_min` je zaokrouhlené celé číslo a popis `davka_po_jidle_min` používá ořezání int. Rozdíl 15,9 min proto může vybrat tuto kategorii, mít timing 16 a ve větě „první dávka +15 min“. Přesnost popisku a hranice rozhodnutí nejsou totožné.

### Když jídlo chybí

Původní čisté CGM jádro vyhledá hypo epizody ve stejné řadě. Za předchozí hypo se považuje taková, jejíž **poslední nízký timestamp** je 0–3 h před začátkem hyper včetně. Nepoužívá potvrzené zotavení a nemá samostatnou podmínku `konec_pozorovan=true`. Vybere poslední odpovídající epizodu a textově uvede čas **jejího začátku**.

Bez jídla rozhodne:

1. Předchozí hypo → „Po hypu“.
2. Jinak průměr bodů Garmin stress za poslední hodinu [začátek−60min,začátek) striktně nad 60 → „Stres (Garmin)“.
3. Jinak místní hodina od 4 včetně do 8 bez a již předaný `dawn.detected=true` → „Ranní vzestup“.
4. Jinak „Nezjištěna“.

Průměr stresu není časově vážený a nemá vlastní minimum počtu měření, takže jediný bod 61 může pravidlo splnit. Při dřívější hypo se stresová větev už neposuzuje; existující jídlo zase potlačí tuto celou větev kategorií. Čas předchozí hypo se však může připojit **i k potravinové kategorii** jako doplněk.

### Co se mění a co se zobrazuje

`root_cause` a `souvislost` se na dodaném slovníku přepíší. Timing se u nalezených dávek doplní; jinak `setdefault` nastaví None jen pokud klíč ještě chyběl. Opakované přepočítání již obohaceného slovníku proto může starý timing ponechat. Běžný doložený builder nejprve vytváří nové epizody, takže tento přímý kontrakt sám nedokládá zastaralý údaj v reálném reportu.

Text nese **údaje skutečně vypočtených větví**, nikoli automaticky všechny možné konkurenční souvislosti. Kategorie prioritou potlačené se zpětně nedopočítávají. Nezjištěný kontext není důkaz nepřítomnosti událostí, jen výsledek uvedeného výběru a dostupných záznamů.

Původní úzký `_tar_souvislost_text` vypisuje čas po jídle, escapovaný název, známé gramy, součet U nebo nepřítomnost zapsané dávky, případně vybrané časování/poměry/IOB/vzestup a předchozí hypo. Kategorie ve skutečné šabloně mají po pozdějším přepisu **neutrální barvu**, i když výše v těle zůstala stará barevná mapa. Nemá se přebírat její překonaný barevný výklad.

## Ověření, původ a meze

Prošlo 77 nových společných případů původních tří definic, již popsaného čistého CGM jádra a časových helperů. Vykonány byly také původní úzké textové helpery s běžným HTML escape a výslovným neutrálním čárkovým formátovačem. Závislosti, jejich karty a staré případy se znovu nezapočítávají.

Dotazy se skutečně sestavily a kompilovaly pro PostgreSQL, ale **neprováděly se**. Odpovědi byly vymyšlené paměťové řádky v původním pořadí query. Toto odděluje důkaz paměťového výběru a priority od neprovedeného důkazu DB joinů, datových typů, izolace a query plánů. Přípravná syntaktická chyba koncových závorek testovacího souboru byla opravena před kterýmkoli případem; první kompletní výsledek 77/77 je započten jednou.

Konstanty 4 h, ±90 min, 0,8, tři jídla, 0,5 U, 30–120 min, vzestup nad 3 a Garmin stress nad 60 jsou **aplikační pravidla tohoto klasifikátoru**. Jejich existence a softwarová kontrola nejsou klinickou validací léčebných hranic. Výsledek neprokazuje kauzalitu, optimální dávku, glykemický index, skutečné složení ani pozdější potřebnou terapii. Primární odborné posouzení této kombinace a její populace nebylo provedeno.

Neběžela aplikace/config/skutečné modely/DB/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser, telefon, cache/souběh/nasazení nebo klinické převzetí. Bez změn aplikace. [Evidence a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-tar-souvislosti-20261023).
