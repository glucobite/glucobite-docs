# Čísla, chybějící údaje a popisky v reportu

[Technická příručka](README.md) · [Jak vzniká report](reporty.md) · [Jazyk reportu](jazyk-reportu.md) · [Reference 23 definic](../reference/backend/report-popisky.md) · [Uživatelský návod](../uzivatel/report-a-sdileni.md)

ID: MOD-REPORT-POPISKY. Vlastník: backend rendereru. Platnost: [doložený současný stav V1](../zmeny/vydani.md). Tyto funkce převádějí již získané hodnoty na text nebo HTML. Samy nedetekují hypoglykémii, neurčují dávku inzulinu ani nepočítají klinický odhad. Správné čtení jejich výsledku vyžaduje oddělit nulu, nedostupnou hodnotu, dolní mez a omezený výpis.

## Jazyk čísel se mění jen po dobu vykreslení

Celý _build_html má synchronní dekorátor, který zjistí locale z předaných argumentů, normalizuje ji a nastaví ContextVar pro desetinnou čárku. Po úspěchu i výjimce vrátí předchozí stav. Čeština proto používá například 3,9, angličtina 3.9. Vnořený anglický výpis uvnitř českého po skončení nezmění jazyk vnějšího výpisu. Skutečná zkouška dvou souběžných vláken rovněž zachovala oddělené hodnoty.

| Helper | Co formátuje | Příklad v češtině |
|---|---|---|
| _cislo_cz | Výchozí jedno desetinné místo, odstraní desetinné koncové nuly | 2.0 → 2, 3.9 → 3,9 |
| _cislo_cz_d73 | Pevný počet desetinných míst | 2 → 2,0 |
| _rozmezi_cz_d66 | Dvě meze s pevnou přesností | 3,9–10,0 |
| _tisice_r18 | Skupiny tisíců a desetinný oddělovač | 12345.6 → 12 345,6 |
| _fmt_cil_d21 | Obecný číselný formát cíle | 0.5 → 0,5 |

Toto je pravidlo zobrazení; nemění vstupní numerickou hodnotu, jednotku nebo výpočet. Ne všechny helpery jsou validátory: vadný řetězec může vyvolat výjimku a zvláštní hodnoty NaN/inf se v části z nich nezachytávají. Pro obecný text se nesmí použít výměna desetinné tečky, která by mohla změnit i jiné znaky než číslo.

**FIND-D3-608 — volitelná nulová přesnost:** _cislo_cz používá rstrip nul ještě před jazykovou úpravou. Při des=0 se nuly mohou stát součástí celého čísla: syntetické 100 vrátí jako 1 a 0 jako prázdno. Výchozí des=1 tuto konkrétní větev nevyvolá. Kontrola přímých pojmenovaných volání ve všech povolených Python souborech našla pouze výchozí des=1. Jde tedy o doloženou mez pomocné funkce při jiném parametru, nikoli zjištění, že se v nynějším běžném reportu zobrazuje 100 jako 1. Funkce s pevnou přesností _cislo_cz_d73 a _rozmezi_cz_d66 tento rstrip nepoužívají.

Dekorátor není obecný async wrapper ani úplný překladač reportu. Pokud mu locale není předaná, používá cs; nenahrazuje to libovolné vlastní výchozí hodnoty jiné dekorované funkce. Skutečný renderer má výchozí cs. Jazyk samotných vět zajišťuje vedle tohoto kontextu překladový aparát.

## Co znamená „nejnovějších 20“

nejnovejsi_r17 jen vezme konec dodaného seznamu. Sám události podle času netřídí. Správný význam „nejnovější“ tedy závisí na pořadí od volající služby. V současných přímých hovorech se používá posledních 15 záchranných událostí a 20 hypoglykemických nebo hyperglykemických epizod.

oriznuto_r17 samostatně přidá informaci „Zobrazeno X z Y (nejnovejsi)“, pouze když je Y integer a přesahuje X. Neprovádí vlastní výběr řádků. Zpráva říká, že tabulka neukazuje celý dostupný seznam; neříká, že zbývající události jsou neznámé nebo že nebyly zahrnuté v souhrnu. Přesný rozsah souhrnu stanoví příslušný výpočet.

Limity helper nevaliduje. Při nule by Python řez [-0:] vrátil vše, při záporném limitu jiný řez. Tyto sondy nejsou popisem aktivního volání, jehož limity jsou 15 a 20. Funkce vytváří nový list a vstupní posloupnost nemutuje.

## Délka hypoglykemické epizody a zotavení

| Údaj v původním výsledku | Zobrazení délky |
|---|---|
| ongoing_at_data_end přesně True | ≥ N min (konec mimo data) |
| Jinak konec_pozorovan přesně False | ≥ N min (konec nepozorovan) |
| Ostatní případ | N m podle duration_min |

Znak ≥ znamená **dolní mez pozorované délky**, ne přesně známou celkovou dobu. První větev má přednost, pokud platí oba příznaky. Formátovací funkce tyto příznaky sama neodvozuje z měření a nepokouší se chybějící konec dopočítat.

Zotavení používá samostatné pole zotaveni_min. Známá hodnota včetně nuly se zobrazí s min. Bez této hodnoty a s výslovně nepozorovaným koncem se vypíše „bez konce v datech“, v ostatních případech pomlčka. Nečte se staré recovery_time_min a samotná délka nemá červenou klasifikaci; nedostupná hodnota je šedá. Doba od podání sacharidů je jiný interval a nesmí být automaticky zaměněna za dobu od začátku epizody.

Pro technický kontrakt je podstatné pořadí: při rozporném payloadu s číselným zotaveni_min a konec_pozorovan=False má v helperu přednost číslo. Stejně chybějící duration_min používá výchozí 0m, kdežto explicitní None se escapuje jako prázdno. Tato vrstva sama nezaručuje konzistenci nebo úplnost vstupu; tu musí doložit detektor a datový kontrakt. Integer 1/0 navíc není pro kontrolu is True/is False totéž co skutečný boolean.

Označení L2/L1 a Noc/Pozdní večer/Den přebírá připravené flagy. Noc má přednost před pozdním večerem; příznak přes půlnoc přidává dovětek. Bez level se použije L1 a bez časových flagů Den. Nejde o nově provedenou klasifikaci podle glykémie nebo timestampu.

## Souvislosti epizody nejsou určení příčiny

hypo_souvislost_detail přebírá již spočítané souvislosti: korekci bez jídla ve dvou hodinách před epizodou, případně glykémii při ní; pokud korekce chybí, součet rychlého inzulinu ve stejném okně. Dále může doplnit čas od posledního jídla do 24 hodin včetně a vzestup CGM dvě až čtyři hodiny před epizodou.

Chybějící údaj se vynechá, známá nula se zachová. Při přítomné korekci má tato větev přednost před souhrnnými dávkami, aby se nepsaly jako dvě nezávislé položky téhož kontextu. Text nic nového nepáruje, neověřuje vstupní detektor a nepřisuzuje epizodě prokázanou příčinu. Podkladový výpočet a klinické meze je třeba číst v navazujících výpočtových kartách.

## ISF v reportu používá výsledek společné služby

Adaptér isf_odhad_pro_report převádí IsfOdhad na slovník. Zachová čas odhadu, počet dní okna, bloky a celodenní úroveň. Každá úroveň nese isf, počet korekcí, požadované minimum, pouzitelny a rozsah. Rozsah se převádí z tuple na list, None zůstává None. Adaptér nepočítá druhý medián ani vlastní pravidlo použitelnosti.

Pokud renderer v `adv["isf_odhad"]` dostane slovník, i prázdný, `_isf_od is not None` vybere pozdější přepis celé ISF sekce. Původně připravený `_isf_se` s helperovou vysvětlivkou se do této nové sekce nepřebírá. Chybějící, null nebo jinak typovaný podklad ponechá záložní sestavení s vysvětlivkou. Rozdíl mezi skutečným zdrojovým textem „opravdu zapusobil“ a modelovaným IOB jmenovatelem vysvětluje [medicínská karta popisků](../medicina/report-klinicke-popisky.md); nejde o přímé měření fyziologického účinku.

Bloky se přenášejí v pořadí noc, ráno, odpoledne a večer, s hodinami 0–6, 6–12, 12–18 a 18–24 podle společné služby. Aktuální minima pro použitelnost jsou ve službě 5 korekcí pro blok a 10 pro den. Tyto hodnoty zde popisují převzatý programový kontrakt; jejich zdůvodnění a výpočet jsou v [kartě ISF](../medicina/isf.md).

Známá numerická hodnota může být zároveň označena jako nepoužitelná. Samotný adaptér ji kvůli tomu nemaže; renderer a uživatel musí číst také příznak a počet podkladů. Chybějící povinný blok způsobí KeyError, nevzniká tiše nulový blok. Test použil skutečné datové třídy a konstanty ISF se syntetickými hodnotami, nikoli skutečný výpočet korekcí pacienta.

## Informace o vynechaných jídlech a laboratorní šipka

Popisek vynechaných jídel se objeví jen pro kladný počet. Přijme číslo převoditelné přes int, vybere tvar 1 / 2–4 / ostatní a přebere hranici pokrytí ze služby AUC, nyní 70 %. Text vysvětluje, že při nedostatečném pokrytí jídlo **nelze srovnat**, nikoli že mělo dobrý výsledek. Samotné vyřazení a výpočet pokrytí neprovádí; [karta odezvy jídla](../medicina/auc-odezva-jidla.md) popisuje vlastní pravidlo.

Laboratorní buňka přidá červenou šipku jen když vstup výslovně uvádí reference source lab a flag high nebo low. Mezi hodnotou a mezí se v této funkci nic nepočítá. Jiné zdroje reference nebo jiný flag nechají buňku bez tohoto zvýraznění. Šipka tedy představuje předaný příznak laboratorní reference, ne nově stanovenou diagnózu.

## Vkládání textu, HTML a dat grafů

_esc escapuje běžný text a uvozovky. json_for_script řeší jinou situaci: serializuje objekt a zamění každý znak < za Unicode escape. Doslovné \</script> z dat tak nemůže ukončit HTML script, po dekódování však hodnota zůstane stejná. Výchozí json.dumps stále připouští NaN/Infinity; výstup se nesmí automaticky označit za přísný standardní JSON pro libovolného konzumenta.

Helpery pro interní legendu, laboratorní buňku, práh a popisek oříznutí vkládají některé již připravené fragmenty přímo. Nejsou obecnými sanitizéry volného uživatelského textu. prah_gb_d86 navíc pouze označí programové pravidlo GlucoBite; takový nápis sám není důkazem klinické validace.

## Rozsah důkazů

101 izolovaných kontrol vykonalo původních 23 definic, skutečné jazykové ContextVar, obnovu po chybě, vnořený kontext a dvě současná vlákna. Byly použity původní normalizace jazyka, ISF dataclasses a aktuální konstanty ISF/AUC. Zkoušky nevykonávaly medicínský detektor, celý _build_html, telefon nebo prohlížeč a nečetly skutečná data ani konfiguraci. Pracovní evidence navíc obsahuje současné přímé volající a časovou osu těl funkcí. [Výsledek a meze](../vyvoj/overeni-dokumentace.md#overeni-report-popisky).
