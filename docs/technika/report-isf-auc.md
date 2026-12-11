# Jak report přebírá ISF a denní AUC jídel

[Technika](README.md) · [Reporty](reporty.md) · [ISF metodika](../medicina/isf.md) · [AUC jedné odezvy](../medicina/auc-odezva-jidla.md) · [Kandidáti na nezapsané jídlo](report-phantom-jidla.md) · [Reference](../reference/backend/report-phantom-isf-auc.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023)

Tyto pomocníky je třeba odlišit od původních výpočtů. ISF již odhadla služba čistých korekcí; report jej vybírá či převádí do kompatibilních polí. AUC již vznikla u jednotlivých odezev jídel; report ji sčítá po místních dnech. Přenos nebo součet není nové měření ani automatické potvrzení použitelnosti vstupu.

## CALC-REPORT-ISF-BRIDGES — odhad, zobrazení a výběr pro událost

### Jeden zdroj odhadu, dva různé kontrakty

Hlavní builder požádá `isf_service.odhad_isf` o odhad **k period_to** a chybu zachytí v okolním bloku s vnořenou transakcí. Tentýž objekt pak používá sekce ISF a výběr pro souvislosti hypo. Nejde o průměr starých denních `isf_estimates` snapshotů. Původní vznik čistých korekcí, medián a jeho brány jsou v [metodice ISF](../medicina/isf.md); nová karta je znovu neprohlašuje za klinicky ověřené.

| Cesta | Kdy připustí číselnou hodnotu |
|---|---|
| `_isf_report_pro_udalost` | Použitelný a truthy ISF místního bloku, jinak použitelný a truthy celodenní ISF |
| `isf_z_odhadu_b243` | Jakýkoli blokový nebo denní ISF, který není None, i když použitelnost ještě není splněná; blok má potom confidence low |

Může tedy existovat orientační reportové číslo, které výběr pro konkrétní událost správně nepoužije. To samo není rozpor. Pouhé `stav='ok'` také neznamená „všechny odhady jsou použitelné“.

### Výběr pro konkrétní událost

Pořadí je **blok, jinak den**, nikoli obráceně. Původní `blok_dne(ts,tz)` převede okamžik do pacientské zóny; naive čas kompatibilně pokládá za UTC. Použitelnost odhadu obvykle přichází ze skutečné služby: blok od pěti a den od deseti korekcí. Reportový helper toto minimum sám nepřepočítává; čte `pouzitelny`.

Noční pravidlo dávkového návrhu „noc jen snížit“ se zde neuplatňuje. Jde o výběr pro popis události, ne o dávku. Například použitelný noční blok ISF 4 a použitelný denní ISF 2 vrátí pro reportovou událost 4; neslibuje to použití 4 v jiném dávkovacím scénáři.

None odhad znamená neznámý výsledek. Test truthy navíc přeskočí známou nulu; to je přímý kontrakt helperu, nikoli tvrzení, že běžná služba vytvoří nulovou čistou korekci. Původní služba má vlastní meze ISF.

Jakákoli chyba ve výběru či převodu se zaznamená warningem s informací o výjimce a vrátí None. Chybějící blok může ukončit try dříve, než se vůbec zkusí denní záloha; standardní IsfOdhad však podle kontraktu obsahuje všechny čtyři klíče. Bez vlastního databázového dotazu, změny odhadu, opakování či výpočtu inzulinu.

### Kompatibilní pole JSON reportu

`isf_z_odhadu_b243(None)` vrací prázdné estimates a by_block, neznámý overall i počet korekcí, stav `nepodarilo_se` a zdroj `isf_service`. Neobnovuje čísla ze starých snapshotů. Úspěšný odhad bez čísel má místo toho `malo_korekci`, celodenní počet 0 a prázdné seznamy.

Bloky se zapisují v pevném pořadí **noc, ráno, odpoledne, večer**, s hodinami 0–6 /6–12 /12–18 /18–24. Známý ISF se zaokrouhlí na dvě desetiny, počty převádějí na int s fallbackem 0. Rozsah se přebírá přímo; serializer jej znovu nezaokrouhluje. Chybí-li, obě meze jsou None.

Confidence je high podle předaného `pouzitelny`, jinak low. Blokový odhad ze čtyř korekcí tak může být číselně přítomen jako orientační, zatímco pěti korekcemi splní obvyklé minimum služby. Den s devíti korekcemi také může mít číselný overall, i když ještě není použitelný pro výběr. `overall_avg` je kompatibilní název pole; jeho hodnota je převzatý **medián služby**, nikoli nový průměr.

Stav `ok` vzniká, pokud existuje alespoň jedno blokové nebo denní číslo včetně 0. Počet korekcí v timeline je celodenní počet, ne součet blokových reportových řádků či denních snapshotů. Serializer není validační schema: neověřuje shodu bool použitelnosti s počtem, konečnost ani vzájemné meze; vadný ne-None objekt může vyvolat chybu bez vlastního catch.

**HTML má další vrstvu:** současný renderer může tato kompatibilní pole později nahradit `advanced.isf_odhad` z artifact builderu. Zde ověřený serializer tedy sám neprokazuje finální podobu celého HTML. Tato varianta je vedená v samostatné [reportové architektuře](reporty.md).

## CALC-REPORT-DAILY-MEAL-AUC — místní denní součet

`denni_auc_jidel_b245` dostává dvojice `(auc_value,timestamp_jidla)`. Pro MealResponse jde o plochu z [tříhodinové odezvy jídla](../medicina/auc-odezva-jidla.md) v **mmol/L·min**. Nevytváří novou CGM křivku, nepočítá znovu baseline ani lichoběžníky.

    datum = ISO datum z to_local(timestamp_jidla)
    denní_AUC[datum] += float(auc_value)

Chybějící AUC nebo čas přeskočí. Známá nula vytvoří známý denní součet 0; bez vstupů vrátí prázdnou mapu. Sám nezaokrouhluje, nedělí počtem jídel, nenormalizuje na denní trvání a neodstraňuje duplicitní řádky. Počítá dodané hodnoty; přímou zápornou nebo nekonečnou hodnotu sám nevaliduje.

Místní den určuje skutečné reportové pásmo. Jídlo 11. července v 00:30 SELČ je 10. července 22:30 UTC, ale součet patří pod **2026-07-11**. Zimní offset a dvě opakované podzimní hodiny se také řeší převodem okamžiku před získáním data. Nejde o ukrojení UTC datumu.

V hlavním volajícím před součtem probíhá query známých AUC čistých MealResponse, nesmazaných jídel účtu v **[period_from,period_to)** podle času jídla. Tato query v novém ověření neběžela; byla přečtena. Helper sám žádné období, čistotu, pokrytí nebo příslušnost účtu neověřuje.

Navazující srovnání používá po dnech poměr TDD / denní AUC a vlastní minimum alespoň pěti použitelných dnů v každé wellness skupině. Toto minimum ani poměr nevytváří samotný součtový helper a neznamená univerzální míru inzulinové rezistence. Přesné širší výběry volajícího musí zůstat samostatně doložené; tato karta je nenahrazuje.

## Ověření a omezení

Společných 74 nových případů zahrnuje [phantom část](report-phantom-jidla.md), skutečné původní IsfOdhad/IsfUroven, konstruktor mediánu a původní mapování bloků jako dříve popsané závislosti. Ověřeny jsou volby blok/den, minima a orientační stav, chyby s paměťovým warning nosičem, pořadí a rozsahy serializace, známá nula proti None, AUC místní půlnoc/DST, duplicity a raw součet. Staré karty a případy služby se znovu nepočítají.

Neběžely odhadové DB query, celý ISF servis/import, aplikace/config/skutečné modely/DB/SQL/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení nebo klinické převzetí. Původní pure ISF definice byly vybrané přes AST, bez spouštění ostatních importů a služeb. [Evidence a meze](../vyvoj/overeni-dokumentace.md#overeni-report-phantom-isf-20261023).


## Použití ISF v hypo souvislostech

[CALC-REPORT-HYPO-CONTEXT](report-hypo-souvislosti.md) ukazuje přesnou nerovnost a prioritu: Overcorrection výslovně používá IOB a CGM dvě hodiny před hypem, zatímco většina IOB pravidel používá hlavní údaj na začátku. Bez ISF tato větev nemá starou hodnotu 0,85. Samotné vybrání kategorie nevyžaduje zapsanou nepropojenou dávku a nepotvrzuje skutečnou korekci.
