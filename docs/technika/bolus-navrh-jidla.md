# Návrh dávky k jídlu: od vstupů k uloženému návrhu

[Technická příručka](README.md) · [Výběr výsledku a příklady](../medicina/vyber-navrhu-jidla.md) · [Reference](../reference/backend/bolus-navrh-jidla.md) · [Uživatelský postup](../uzivatel/jidlo-a-navrh.md)

ID: MOD-BOLUS-NAVRH-JIDLA. Vlastník: dávkovací služby. Platnost: [snímek V1](../zmeny/vydani.md). `suggest_dose` je společný serverový průchod, který propojuje jídlo, glykémii, aktivní inzulin a dostupnou historii. **Nezapisuje injekci.** Vytvoří návrh a podklady pro jeho vysvětlení. Návrh může chybět, mít hodnotu nula, obsahovat výzvu k sacharidům nebo kladné číslo.

Původní funkce, její čtyři lokální pomocníci, navazující matematika a SQL/ORM prošly [98 izolovanými kontrolami](../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla). Výběr ISF/ICR/TDD a detektor pozdní odezvy měly výslovně dodané syntetické výsledky. Nejde o průchod skutečným účtem, telefonem nebo klinické převzetí.

## Kdo připravuje vstupy

Handler POST suggest nejprve načte profil a uplatní osobní limit sacharidů. Pro kladné meal_id čte katalogovou porci a sacharidy pouze u předlohy přihlášeného účtu; při meal_id=0 jde o cestu bez serverové předlohy. Do uloženého návrhu se nula převede na NULL. Samotná služba není univerzálním validátorem HTTP těla: rozsahy a konečnost čísel zajišťují také schéma a router.

Služba dostává dnešní skutečné množství, jednotku, katalogovou referenci, sacharidy celé porce, CGM a čas, klientské IOB, slovní trend a rychlost, diagnostiku neodeslaných dávek a volitelné lokální UUID události. UUID používá srovnávací atribuce a navazující upozornění; **není idempotentním klíčem vytvoření návrhu**. Parametry modelu IOB předá dekorátor přes ContextVar. [API význam polí](../api/schema/SuggestRequest.md) a [parametry ISF/ICR/TDD](../medicina/isf.md) vymezují jejich původ.

<a id="chybejici-sacharidy-a-vysvetleni"></a>
## Chybějící sacharidy a vysvětlení

`carbs_grams` jsou gramy aktuálního jídla skutečně dodané do požadavku. `catalog_carbs_grams` jsou údaje předlohy načtené routerem. Server je automaticky nezaměňuje. Pokud v požadavku nejsou sacharidy a G7 zjistí méně než tři použitelná podání, vrátí `suggested_dose=null`, `missing_inputs=["carbs","meal_history"]`, bez nového ID a bez zápisu návrhu.

| Katalogové sacharidy | Význam vysvětlení |
|---|---|
| Kladné konečné číslo | U předlohy sacharidy uložené jsou, ale do tohoto návrhu nepřišly a samy se nedosazují. Hláška požaduje jejich zadání pro aktuální výpočet. |
| None, nula, záporné či nekonečné číslo | Zůstává základní vysvětlení chybějících gramů a historie; katalog nedokládá kladný použitelný údaj. |

Pomocník `_text_bez_sacharidu` mění pouze překladový klíč. V časné větvi vybírá `bolus.insufficient_history[.carbs_not_sent]`, v pozdějším vysvětlujícím bloku `bolus.no_dose.needs_carbs[.carbs_not_sent]`. Podmínky návratu, seznam chybějících vstupů, počty a numerické složky zachovává. Český i anglický překlad existuje; samotná přítomnost katalogových gramů proto nezaručuje dostupný návrh.

Celý časný průchod se dvěma syntetickými podáními, chybějícím vstupem a katalogem None/50 g byl vykonán v obou jazycích. Pozdější blok byl vykonán izolovaně se zadaným stavem; jeho ověření se nevydává za nový úplný HTTP scénář. Běžný vstup 50 g při ICR 10 g/U dal v obou katalogových variantách stejných 5 U. [Reference helperu](../reference/backend/bolus-navrh-jidla.md#symbol-68eeff73375c8648) · [Přesné důkazy](../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023).

## Pevné pořadí bran

| Krok | Co se vyhodnotí | Důsledek |
|---|---|---|
| 1 | Převod porce a obecné upozornění | Poměr se vypočte před dalšími větvemi, ale sám ještě nic nezapíše |
| 2 | CGM <3,9 mmol/l | Uloží 0 U, eat_carbs_instead=true, 15 g, primary_source=guardrail; konec ještě před kontrolou serverového IOB |
| 3 | Nedávný směsný inzulin | Odpověď bez čísla a nového ID |
| 4 | Čerstvost CGM, serverové IOB a autorita | Stará CGM a nejisté IOB pokračování jídelní větve automaticky nezastaví; upraví složky a jistotu |
| 5 | Neurčitý převod porce | Bez sacharidů konec bez čísla; se sacharidy může pokračovat ICR |
| 6 | Soulad sacharidů s katalogem | Rozdíl nad faktor 1,5 v kterémkoli směru je upozornění, nikoli přepočet sacharidů |
| 7 | Způsobilá historie | Při méně než třech podáních a bez sacharidů návrat G7 bez zápisu |
| 8 | Historický základ, ISF/cíl, společná korekce/IOB/trend a atribuce | Připraví složky a srovnávací údaje |
| 9 | G12 proti původním dávkám | Při překročení skončí **celý požadavek před ICR**, i když jsou zadány sacharidy |
| 10 | MIDI omezení, stacking G10 a rozlišení stropu IOB | Záporná předvolená MIDI může ihned přejít na výzvu k sacharidům |
| 11 | Souhrn historie a pozdní odezva | Jsou samostatné informace, nikoli další přičítaná dávka |
| 12 | ICR a jeho vlastní omezení | Záporná ICR má různé chování podle dostupnosti/předvolby MIDI |
| 13 | Hlavní větev, vysvětlení, B+ nanečisto a zápis | Add → commit → refresh; až router přidá další pole |

Hypo větev používá dodaný klientský IOB v podkladech, protože serverová autorita ještě nebyla určena. Její neutrální příznaky autority neznamenají, že už proběhla synchronizační kontrola. G7 zase nahrazuje seznam guardů jediným G7, ale ponechává již sestavená upozornění a příznaky stale/nejistoty. Seznam guardů proto není úplný záznam všech předchozích rozhodnutí.

**FIND-D3-600:** celý průchod potvrdil dříve ověřený pomocník: při stale CGM, rising a rychlosti 0,06 je korekční složka nula, ale trend zůstává +0,5 U. Při nejistém IOB se také potlačí kladná korekce, nikoli samostatný trend. [Mobilní brány](kalkulacka-rizeni.md) a [samostatná korekce](bolus-potvrzeni-korekce.md) mají vlastní přísnější odmítnutí. Tento serverový výsledek se nesmí vydávat za důkaz, že se takové číslo zobrazilo na skutečném telefonu.

## Přesný výběr historie MIDI

Základní SQL omezuje účet, jídlo, outcome_evaluated=True, success=True a shared_bolus=False. Přidává `jen_nejnovejsi_protokol_jidla`: starší protokol stejné meal_event_id vyřadí novější ID, i když tento novější protokol sám později nesplní způsobilost. Protokoly bez meal_event_id se tím mezi sebou nesloučí. Řazení je created_at sestupně, poté ID sestupně.

Nejdříve se bere cluster současného autoritativního IOB: low pod 0,5 U, medium od 0,5 do méně než 2 U, jinak high. Pokud je použitelných protokolů méně než tři **a sacharidy nejsou zadány**, dotaz se zopakuje bez clusteru. S kladnými sacharidy se fallback do jiných skupin nedělá. Výstup tuto volbu označuje `same_bucket_low/medium/high` nebo `fallback_all_buckets`.

SQL načte všechny vyhovující řádky. Teprve Python filtruje přítomnost seznamu `davky_k_jidlu` a provede [:30]. Nejde o databázový LIMIT ani pevné časové okno. Dávka musí být akcí type=bolus s linked_to=this_meal. Pro aktivní průměr se z každého seznamu bere **první** množství, nikoli součet všech dalších dávek. Historická meal akce a katalogová porce pak určují [normalizaci a G12](../medicina/porce-a-historie-davky.md).

Počet n se týká tohoto výběru. Interní confidence je high při n≥5, medium při n≥3, jinak low; stale nebo nejistý IOB jej snižuje na low. Toto označení se v běžné odpovědi zachová i při hlavní ICR a není statisticky kalibrovanou jistotou dané dávky.

## Dvě větve, společné složky, samostatná omezení

Historický základ je zaokrouhlený průměr normalizovaných prvních dávek násobený dnešním poměrem. ICR základ je round(sacharidy / ICR, 1). Ke každému se přidají společné korekční složky a odečte celý relevantní IOB; rozdělení na přiřazený/volný je informační. [Pořadí G4/G1/G2, absolutního stropu a TDD upozornění](bolus-omezeni-iob.md) je stejné, ale seznamy událostí omezení pro MIDI a ICR jsou oddělené.

Finální dose_limited vychází pouze z hlavní větve. Sdílené warnings a guardrails mohou obsahovat i události druhé větve. Nadlimitní upozornění vedlejší větve je navíc v jejím `tdd40_warning`; samo nepřepne hlavní dose_limited.warned. Čtenář nesmí z pouhého kódu v celém seznamu odvodit, že byl právě hlavní výsledek takto omezen.

| Dostupnost | Běžná hlavní větev |
|---|---|
| MIDI existuje a n≥3 | MIDI, i když ICR také existuje |
| MIDI existuje, n<3, ICR existuje | ICR; MIDI je informativní |
| MIDI existuje, ICR chybí | MIDI, i při n<3, pokud průchod nezastavila dřívější G7 |
| MIDI chybí, ICR existuje | ICR |
| Obě chybějí po pozdním vyhodnocení | primary_source=none, suggested_dose=None |

Zvláštní záporné větve mají před touto tabulkou přednost. Jejich [úplná matice](../medicina/vyber-navrhu-jidla.md) ukazuje, proč se někdy ICR vůbec nevypočte a proč sekundární záporná ICR může být pouze nula. Běžná přesná nula, nula kvůli G2 a výzva k sacharidům mají různé příznaky.

## Historický přehled a pozdní odezva

`history` běžné odpovědi načítá vlastní vyhodnocené protokoly stejného jídla s deduplikací události, bez limitu 30, bez filtru úspěchu či shared_bolus. Proto může při 35 protokolech uvádět total_occurrences=35 a midi_count=30. Jmenovatel úspěšnosti zahrnuje jen success≠None; prázdno dává 0 %, pouze neurčité výsledky null. TAR používá všechny vybrané protokoly včetně neurčitých. Průměr peak_cgm a peak_time_min vynechává nulové i chybějící hodnoty; čas pak převádí na int. To se liší od [samostatného endpointu posledních 20 protokolů](bolus-potvrzeni-korekce.md).

Pozdní odezva „pizza“ první dávku nenavyšuje. Její množství a prodleva se uloží jako informace pro navazující kartu/připomínku. Běžná cesta detektoru předá poměr a katalogovou porci, potom přidá údaje o 40 % TDD. **Časná výzva kvůli záporné předvolené MIDI volá detektor bez těchto parametrů a bez následného TDD obohacení.** Pozdní výzva z odložené řídké MIDI již obohacený slovník má. Dokumentační kontroly ověřily parametry volání; vlastní detektor má [samostatný výklad](../medicina/druha-davka.md).

Běžná odpověď obsahuje pre_bolus_min=10 jako pevnou hodnotu. Není to výpočet podle konkrétního senzoru nebo individuální léčebné doporučení. Některé časné odpovědi pole vůbec nemají. `breakdown.meal_dose` v běžné odpovědi stále označuje historický základ, i když je hlavní ICR: bez historie může být 0, zatímco hlavní ICR je 5 U. Pro gramový základ je třeba číst příslušnou větev a její vstupy.

## Zápis, chybějící výsledek a opakování

V běžné závěrečné cestě se ukládají komponenty návrhu, použitý ISF/cíl, historický průměr a počet, informace o pozdní odezvě a volitelné hodnoty nanečisto. Nový medián a B+ aktivní návrh nemění. Chyba nového základu nebo B+ je zachycena; chyba přiřazení IOB vede k nulovému informativnímu přiřazení a chybějícímu detailu, takže B+ se nevytvoří. Celý IOB v aktivním odečtu přitom zůstává.

**FIND-D3-603 — null v odpovědi a nula v záznamu:** při chybějící historii a chybějícím ICR, ale zadaných sacharidech, může průchod dojít až k závěrečnému uložení. Vrací suggested_dose=None, primary_source=none, missing_inputs a nové ID. Konstruktor však používá `suggested_dose=primary_dose or 0`, takže databázový záznam nese 0. To není totéž jako skutečně vypočtený nulový návrh. Konzument ani analytika nesmějí samotné ID či uloženou nulu zaměnit za prokázanou dostupnost doporučení. Syntetický test neprokazuje chybnou akci skutečného uživatele.

Volání není idempotentní. Dva stejné vstupy vytvářejí dvě ID. Selhání commitu se šíří bez trvalého návrhu; selhání refresh po úspěšném commitu může ponechat uložený návrh, přestože volající dostane chybu. Detektor pozdní odezvy se zde neobaluje obecným try/except a jeho výjimka před vytvořením návrhu také ukončí výpočet. Nesdílené SQL čtení a následný commit nejsou důkazem úplné konzistence při souběžné změně dávek; [potvrzení](bolus-potvrzeni-korekce.md) dělá vlastní revalidaci.

## Co ještě přidává HTTP handler

Po návratu služby handler přidá generated_at a expires_at, odvozené od času zachyceného **před** výpočtem a TTL pěti minut. Uložený created_at se může lišit. Dále přidává upozorneni_korekce, na_pero a historie_nabidka; běžné chyby těchto doplňků zachytává a vrací prázdné či null hodnoty. Číselnou hodnotu Na pero může uložit samostatným update/commit po vytvoření návrhu. Selhání tohoto dodatečného zápisu nemění už vytvořené ID na neexistující návrh. Při tvorbě dokumentace byl router čten; celé HTTP middleware se nevykonalo.

## Platnost a ověření

Aktuální výklad odpovídá dokumentovanému zdroji a celému porovnání služby z 23. října. Dřívější algoritmické sady nebyly v tomto přezkumu znovu spuštěné. Historie revizí, původních formulací a důkazů je v oddělené pracovní evidenci; provozní verzi a nasazení rozlišuje [evidence vydání](../zmeny/vydani.md).

[Ověření routeru](bolus-router.md) vykonalo původní HTTP handlery a schémata přes ASGI se syntetickými závislostmi. Nových 50 kontrol upřesňuje pouze popsanou změnu textů. Žádná z těchto sad nenahrazuje skutečnou autentizaci, produkční souběh či telefonní průchod.
