# Model B: doplňkový audit CLVer a D1NAMO

[Vývoj](README.md) · [M0](model-b-m0.md) · [Společná okna TN12](model-b-tn12.md) · [Reference funkcí](../reference/backend/model-b-nove-kohorty.md)

ID: `WORKFLOW-MODEL-B-ADDITIONAL-M0`. Platnost podle [snímku V1](../zmeny/vydani.md). `backend/scripts/nightly_model_b_additional_m0.py` provádí průzkum dvou zdrojů. Hledá dostatek jídel s fyzickým bolusem a měřeným čtyřhodinovým výsledkem. Neučí model, nezkouší jiné dávky a nemění aplikaci.

Obě větve používají stejný CGM helper jako [TN12](model-b-tn12.md): alespoň 40 bodů v 0–240 minutách, výchozí bod nejvýše deset minut starý, krajní i vnitřní mezery nejvýše deset minut a samostatná minima pro časné, pozdní a TIR okno. Převzaté okno neznamená, že mají shodnou kontrolu identity jídla nebo shodnou bránu M1.

## CLVer: od záznamu pumpy k trojici

Veřejný portál JAEB označuje CLVer jako studii hybridního uzavřeného okruhu a verapamilu pro zachování funkce beta buněk při nově vzniklém diabetu 1. typu. Stránka datasetu vyžaduje údaje žadatele a přijetí podmínek; její existence ani řetězec v lokálním reportu nedokládá konkrétní oprávnění k následnému použití. [JAEB: CLVer dataset](https://public.jaeb.org/dataset/591).

Skript čte ze ZIP tři tabulky bez rozbalování na disk:

| Tabulka v `Data Tables/` | Pole a filtr | Význam |
|---|---|---|
| `DeviceCGM.txt` | `PtID`, `DeviceDtTm`, přesné `RecordType == CGM`, `Value` v 9–720 mg/dl | senzorové hodnoty; jiné record types se vynechají |
| `DevicePump.txt` | `BWZCarbInput > 0` | sacharidy zadané do bolusového průvodce pumpy |
| `DevicePumpBOLUSCOMPLETED.txt` | `InsulinDelivered > 0` | zaznamenaný dokončený bolus |

První dvě tabulky se načítají po 250 000 řádcích, třetí celá najednou. Data tedy nejsou všechna zpracovávána se stejným paměťovým omezením. Kladnost sacharidů a inzulinu není explicitní kontrola konečnosti; kladné nekonečno může tímto filtrem projít.

Čas má pevný formát měsíc/den/rok a dvanáctihodinový čas s AM/PM. Neplatné hodnoty se vyřadí. Samostatný převod časového pásma ani historickou dostupnost záznamu skript neřeší. CGM se setřídí a duplicitní měření ve stejném čase sloučí minimem. Sacharidové a dávkové události se pouze seřadí.

Analýza pokračuje jen pro osoby přítomné ve všech třech mapách. Pro každou sacharidovou událost odmítne další **ostře pozdější** událost nejpozději v +240 minutách. Poté vyžaduje úplné CGM okno a alespoň jeden bolus od −45 do +30 minut včetně. Sečte všechny tyto bolusy a načasování odvodí od prvního z nich.

Hodnota zadaná do průvodce pumpy není nezávisle potvrzené snědené množství. Adaptér neověřuje, zda událost představuje skutečně samostatné jídlo. Nemá TN12 kontrolu duplicitní identity ani zákaz znovupoužití dávky. **Dva stejné sacharidové řádky ve stejném čase mohou vytvořit dvě čisté trojice se stejným bolusem a stejným CGM.** Syntetické ověření tento případ provedlo. Samotný název `clean_triplet_count` tedy nezaručuje nezávislost epizod.

Výstup uvádí počty osob v jednotlivých mapách i jejich průniku, počty sacharidových řádků a bolusů, přijaté trojice/osoby, L1/L2 podle společného okna a důvody vyloučení. Místní `model_b_m1_eligible` znamená pouze alespoň 300 přijatých trojic a 20 osob. Nevyžaduje čtyři časové skupiny a tukové skupiny TN12 ani všechny současné brány [M1](model-b-m1.md). Nevytváří nový holdout split.

## D1NAMO: kalorie nemohou zastoupit gramy sacharidů

Primární záznam D1NAMO na Zenodo popisuje dataset s dvaceti zdravými účastníky a devíti lidmi s diabetem 1. typu, získaný v běžných podmínkách. Obsahuje fyziologické signály, glukózu a anotované fotografie jídla. Pro tuto větev je relevantní archiv `diabetes_subset_pictures-glucose-food-insulin.zip`, zveřejněný v záznamu verze 1.2.0. [Zenodo: D1NAMO](https://zenodo.org/records/5651217).

Adaptér zpracovává pevně devět identifikátorů `001` až `009`. Pro každého přečte a lokálně zapíše `food.csv`, `glucose.csv` a `insulin.csv`, tedy 27 tabulek. Chybějící očekávaný člen ZIP je chyba; počet devět je konstanta, nikoli počet osob se skutečně přijatým výsledkem.

| Vstup | Interpretace v této větvi |
|---|---|
| food `datetime`, `calories` | datum s dvojtečkami mezi částmi data se upraví na ISO; kalorie se převedou na číslo |
| glucose `date`, `time`, `type`, `glucose` | pouze typ cgm bez ohledu na velikost písmen; mmol/l se násobí 18 pro společný helper |
| insulin `date`, `time`, `fast_insulin` | pouze konečný kladný rychlý inzulin; pomalý inzulin se nepoužije |

Kalorie se nepřevádějí na gramy sacharidů a textový popis jídla se k jejich odhadu nepoužívá. I pokud existuje párované jídlo, dávka a měření, `carbohydrate_grams_available` i `model_b_v0_eligible` zůstanou false. Výsledek je počet trojic s kaloricky popsaným jídlem, nikoli počet způsobilých sacharidových vstupů zmrazeného Modelu B.

Po parsování se setřídí CGM a dávky. **Jídla se nesetřídí**, ačkoli následné hledání dalšího jídla používá algoritmus vyžadující seřazené pole. Se stejnými umělými událostmi v pořadí 0, +120 min byla přijata jedna trojice; v pořadí +120, 0 dvě. Výsledek tak může záviset na pořadí CSV. Ani v této větvi není dodatečná ochrana před duplicitním jídlem či znovupoužitím dávky.

Další mez parseru se týká nečíselné glukózy. Čas se přidává do seznamu ještě před úspěšným převodem hodnoty. Zachycená chyba převodu může zanechat rozdílnou délku seznamu časů a hodnot a pozdější deduplikace pak selže. Syntetické ověření potvrdilo ValueError. Dokumentace tuto cestu nepopisuje jako bezpečné přeskočení vadného řádku.

Pole kalorií samo nevyžaduje kladnost nebo konečnost. Výsledný počet může zahrnovat číselně neplatný kalorický popis, protože gramáž sacharidů se v této větvi stejně neposuzuje. Základní počty jídel, CGM bodů a dávek vznikají před některými následnými filtry; je nutné je odlišovat od počtu striktních trojic a osob.

## Původ, licence a výstupní soubory

Obě větve vypočítají SHA skutečně přečteného ZIP. Tento doplňkový skript však předem nevyžaduje shodu s pevně zadaným hashem archivu nebo zmrazené specifikace. Hash identifikuje použitý soubor; bez předchozího očekávání nezastaví změnu kohorty.

D1NAMO vrací pevný řetězec `commercially_usable_cc_by_sa_with_attribution_and_share_alike_review`. V dokumentačním čtení stránky Zenodo se konkrétní licenční hodnota nevykreslila a metadata API nebyla dostupná. Z tohoto řetězce proto zde nevyvozujeme potvrzené obchodní oprávnění ani přesnou verzi licence. Identita datasetu a jeho obsah byly ověřeny z primárního záznamu, licenční položka zůstává k doložení. Žádný archiv nebyl kvůli dokumentaci stažen a nebyly přijaty podmínky za vlastníka projektu.

Hlavní funkce spustí oba analyzátory, vytvoří JSON a Markdown report a uloží kopii JSON jako ingest `summary.json`. D1NAMO navíc zapisuje zmíněných 27 CSV. Každý soubor používá ověřovaný atomický zápis, celá sada není společná transakce. Po chybě mohou dříve zapsané tabulky zůstat. Výchozí produkční/výzkumné cesty se během dokumentačního ověřování nepoužily.

Datum v reportu je pevné `2026-07-21`. Některé interpretační věty rendereru, například malý průnik CLVer, jsou pevně napsaný komentář původní analýzy. Nový vstup je sám nepřepíše. Pro nový běh jsou rozhodující přepočtená pole reportu a ověřené vstupy. `serving_approved` je false bez ohledu na počet trojic.

## Rozsah dokumentačního ověření

Společných **73 kontrol** s TN12 použilo výhradně vymyšlené ZIP, CSV a oddělené pracovní adresáře dokumentace. Skutečně proběhlo parsování třítabulkového CLVer, čtení a zápis všech 27 syntetických D1NAMO tabulek, kontrola duplicit, pořadí a chyby glukózy. Zkouška nevypovídá o skutečných počtech v kohortě. Úplný hlavní příkaz, reportové renderery a pacientské zdroje se nespouštěly.

Každá vlastní funkce obou skriptů má [samostatnou referenční kartu](../reference/backend/model-b-nove-kohorty.md). Důkazy a nálezy jsou vedené v `pracovni/overeni/model-b-nove-kohorty` a pracovním registru; změna zdrojových adaptérů není součástí této dokumentační zakázky.
