# Návrh dávky, korekce a potvrzení

[Rozcestník](../README.md) · [Medicínská příručka](README.md) · [Uživatelský postup](../uzivatel/jidlo-a-navrh.md)

ID: CALC-DAVKA, CALC-KOREKCE-SLOZKA, CALC-IOB-AUTORITA, CALC-DAVKA-GUARDY, CALC-NA-PERO, CALC-POTVRZENI. Vlastník: dávkovací služby. Platnost: [snímek V1](../zmeny/vydani.md). Ověření: původní řídicí služba a SQL/ORM vykonány v syntetické RAM SQLite, s výslovně dodanými výsledky vybraných závislostí. Úplný HTTP/telefonní průchod, PostgreSQL souběh a odborná revize neproběhly.

## Účel a hranice

Kalkulačka propojí podklad na jídlo s glykémií, aktivním inzulinem a trendem. Výsledkem může být kladná hodnota, skutečná nula, výzva k sacharidům nebo stav „nelze určit“. **Návrh, přijatý návrh a skutečně zaznamenaná injekce jsou různé objekty.** Čísla níže popisují program; nevymezují doporučenou léčbu jednotlivce.

Výpočet na serveru používá `suggest_dose`. Mobil jej obaluje kontrolou čerstvosti a synchronizace. Samostatná korekce používá `korekce_dose`; bez jídelního základu má i jiné návratové stavy. Nanečisto počítané varianty historie a B+ se ukládají pro srovnání, ale nepřepisují aktivní výsledek.

## Vstupy a normalizace

| Vstup | Význam a jednotka | Podmínka |
|---|---|---|
| `meal_id` | Serverová předloha jídla | 0 znamená cestu bez serverové předlohy; kladné ID se hledá v účtu volajícího |
| `portions`, `portion_unit` | Skutečné množství a jednotka | Musí jít převést na násobek katalogové porce; neplatné množství se nesmí tiše oříznout |
| `carbs_grams` | Sacharidy v celé zadané porci, g | `null` není 0; zadané číslo musí být konečné a kladné; API i profil mohou omezit horní mez |
| `current_cgm`, čas | Glykémie v mmol/l a čas měření | API rozsah 1–30 mmol/l; informace o čerstvosti a čas jsou samostatné |
| `current_iob` | Lokální IOB, U | Server jej porovnává s vlastní evidencí; API 0–50 U |
| Trend a rychlost | Slovní stav a mmol/l/min | Číslo rychlosti musí být konečné; některé větve používají i konkrétní řetězec stavu |
| Klientská diagnostika dávek | Nesynchronizovaný IOB, počet a nejnovější čas | Podklad k odhalení, že server nezná všechen inzulin |
| Profil a historie | Cíl, ISF, ICR, TDD, protokoly a IOB parametry | Načítají se pro přihlášený účet; nejsou univerzálními konstantami |

Pro katalogovou předlohu mobilní `scaleCarbsGramsForBolus` počítá `sacharidy_předlohy * skutečné_množství / základní_množství`; při základu ≤0,01 používá 1. Výsledek musí být `0<C≤500 g`, jinak vyhodí chybu. Potravinová karta již přepočet provedla: předání stejné gramáže v čitateli a jmenovateli zachová výsledek při základu>0,01; menší základ aktivuje popsaný fallback 1. U zdroje se sacharidy včetně vlákniny je původ zobrazen; dokumentace ani tento přenos vlákninu dodatečně neodečítají.

## Pořadí aktivního návrhu k jídlu

1. Glykémie pod 3,9 mmol/l spouští `G3_hypo_block`: návrh inzulinu 0, `eat_carbs_instead=true` a implementovaný údaj 15 g. Tato větev končí dříve než načtení serverového IOB. Hodnota 15 g je chování softwaru, nikoli individuálně odvozená potřeba.
2. Nedávný směsný inzulin vede k nedostupnému návrhu s důvodem; model jej neumí rozdělit na složky účinku.
3. Vyhodnotí se čerstvost CGM a autorita IOB. Stará CGM blokuje korekci podle ISF, ale samostatný trendový krok helperu tím není automaticky vypnutý; mobil v běžném průchodu starý vstup odmítá ještě před použitelným návrhem.
4. Určí se převod porce. Bez převodu lze pokračovat gramovou větví, pokud jsou sacharidy. Bez obojího je návrh nedostupný. Rozdíl sacharidů vůči katalogovému přepočtu větší než faktor 1,5 v kterémkoli směru vytváří upozornění.
5. Pro historii MIDI se vybírají nejnovější protokoly příslušného jídla a účtu: vyhodnocené, úspěšné, bez sdíleného bolusu, s nalezenými dávkami. Maximálně 30 protokolů. Nejprve stejná skupina IOB (`<0,5`, `<2`, jinak vysoká); při méně než třech a bez sacharidů se zkusí všechny skupiny.
6. První dávky protokolů se normalizují podle porcí. Průměr se škáluje na aktuální porci; chybějící podklady vedou k nedostupné historické větvi. Historická ochrana G12 při překročení meze podle `_history_dose_limit` ukončí celý požadavek ještě před ICR, i při zadaných sacharidech.
7. Načte se cílová glykémie a vybraný ISF. Spočítají se společné korekční složky, poté samostatně historická a gramová větev. Rozdělení IOB na přiřazený a volný se zobrazuje, ale aktivní odečet nadále používá **celý** příslušný IOB.
8. Na každou dostupnou větev se v níže uvedeném pořadí použijí ochranná pravidla. Záporná potřeba může vést k výzvě k sacharidům; není obecně totéž co návrh 0 U.
9. Historie se předvolí od tří použitelných protokolů; jinak se při dostupnosti preferuje gramová větev. Historická větev může zůstat informační. Pokud není žádný podklad, vrátí se důvod a seznam chybějících vstupů.
10. Zapíše se záznam návrhu, nikoli inzulinová dávka. Router přidá dobu platnosti, doplňující upozornění a převod „Na pero“.

Jistota označená `high/medium/low` je interní pravidlo (`n≥5`, `n≥3`, jinak nízká); stáří CGM nebo nejistá autorita IOB ji snižují. Nejde o kalibrovanou pravděpodobnost klinicky správné dávky.

<a id="kdyz-icr-nebo-isf-chybi"></a>
## Když ICR nebo ISF v profilu nevyplníte

Prázdné pole ICR nebo ISF v profilu výpočet samo nevypne. Server použije náhradní hodnoty, pokud k nim má podklady:

| Hodnota | Pořadí zdrojů | Podmínka náhrady |
|---|---|---|
| ICR (g/U) | kladná ruční hodnota → `round(500/TDD, 1)` → bez hodnoty | Kladný TDD a aspoň 5 dnů se záznamem v posledních 14 uzavřených místních kalendářních dnech |
| ISF (mmol/l/U) | použitelný odhad denního bloku (aspoň 5 vhodných korekcí) → použitelný celodenní odhad (aspoň 10) → kladná ruční hodnota → `round(100/TDD, 2)` → bez hodnoty | Odhady z korekcí za posledních 90 dní; pravidlo 100/TDD má stejnou podmínku TDD jako ICR |

TDD je průměrný denní součet všech zapsaných dávek: rychlého, bazálního i směsného inzulinu. Kdo v Deníku zapisuje jen bazální inzulin, má TDD i z něj odvozený ICR jen z bazálu; pět takových dnů stačí, aby kalkulačka po uložení jídla nabídla číselný návrh rychlého inzulinu. Neúplná historie, například částečně přepsané záznamy z pumpy, dává jiný TDD, než je skutečná denní dávka. Bez ICR i bez historie jídla návrh k jídlu nevznikne a karta uvede chybějící podklad.

Použitelný odhad ISF z korekcí má přednost i před ručně zadaným ISF. Dialog o nesouladu s ruční hodnotou porovnává jen celodenní odhad, takže při odhadu z denního bloku se neukáže. Karta návrhu uvádí použitý faktor; odpověď serveru obsahuje zdroj ISF a důvod jeho výběru ([karta ISF, ICR a TDD](isf.md)). Pravidla 500/TDD a 100/TDD a minimum pěti dnů jsou projektová pravidla, ne osobní nastavení léčby. Původ ICR z pravidla 500/TDD karta návrhu nevypisuje. TDD sčítá jen zapsané dávky: když část dávek nezapisujete (například automatické dávky pumpy), vyjde TDD nižší a náhradní ICR i ISF budou nepřesné.

## Korekční složka a autorita IOB

```text
korekce = round((glykémie - cíl) / ISF, 1)
odečet_IOB = -round(IOB, 1)
základ_z_gramů = round(sacharidy / ICR, 1)
návrh_před_omezením = round(jídelní_základ + korekce + odečet_IOB + trend, 1)
```

ISF má jednotku mmol/l na U, ICR g na U. Bez čerstvé CGM nebo kladného ISF je korekce 0; toto je nulová **složka**, ne potvrzení nulové celkové potřeby. Při nejistém IOB se kladná korekce potlačí. Při klesajícím trendu se kladná korekce může snížit podle lineárního odhadu `glykémie + rychlost*30`; záporná korekce se takto neupravuje. Slovní `falling` spolu s rychlostí `<−0,05` přidává −0,5 U; `rising` s rychlostí `>0,05` přidává +0,5 U. Tyto úpravy a třicetiminutové promítnutí jsou vlastní pravidla GlucoBite.

**Rozsah brány čerstvosti a IOB:** uvedený trendový krok ±0,5 U není uvnitř sdíleného helperu blokovaný starou CGM ani nejistým IOB. Původní helper například i při stale, rising a rychlosti 0,06 vrací korekci 0 a trend +0,5 U. Návrh k jídlu tuto složku přebírá; samostatná korekce při staré CGM nebo nejisté evidenci vrací stav bez čísla ještě před helperem. [Přesné hranice a důkaz FIND-D3-600](../technika/bolus-pomocne.md) rozlišují pomocný výpočet od navazujícího [vykonaného celého těla služby](../technika/bolus-navrh-jidla.md); síťový API a telefonní průchod zůstávají neprovedené.

Neviděný inzulin se odhaduje jako `max(max(0, client_unsynced_iob), max(0, client_iob-server_iob))`. Do 0,5 U včetně se použije serverový IOB. Nad 0,5 U je autorita nejistá a pro konzervativní výpočet se použije větší z klientského a serverového IOB. Mobil na příznak reaguje samostatným stavem nesynchronizované evidence. Porovnání telefonu a serveru působí jen jedním směrem: zohlední, když telefon vidí víc aktivního inzulinu než server. Když má server víc než telefon, rozdíl se nehlásí a výpočet použije serverový IOB. Počet dávek a jejich nejnovější čas jsou diagnostické údaje; samy v této funkci nepřebíjejí číselný test.

Syntetický příklad korekční složky: CGM 9, cíl 6, ISF 2, IOB 1, rychlost −0,06 mmol/l/min a stav `falling`. Promítnutá glykémie je 7,2; korekce klesne z 1,5 na 0,6 U, odečet IOB je −1 U a trend −0,5 U. Nejde o celkový návrh bez jídelního základu a následujících omezení.

## Ochranná pravidla v pořadí

| Pořadí | Podmínka | Účinek |
|---:|---|---|
| 1 | CGM <4,5 mmol/l | Vynásobí dostupný návrh 0,8 a zaokrouhlí na 0,1 U |
| 2 | Překročení relativního stropu | Historie: 2× průměr první dávky × násobek porce; gramy: 2× gramový jídelní základ |
| 3 | Kladná dávka, `round(IOB,1)>0` a `IOB+dávka>round(0,4*TDD,1)` | Omezí na `round(round(0,4*TDD,1)−IOB,1)`; následná obsluha stropu může vrátit nulu s vlastním důvodem |
| 4 | `IOB>0,2*TDD` | Upozornění na vysoký IOB |
| 5 | Dávka >30 U | Absolutní strop 30 U |
| 6 | Dávka >`round(0,4*TDD,1)` | Samostatné varování o velikosti dávky; nezaměňovat s kombinovaným stropem IOB |

Bez známého kladného TDD se pravidla vyžadující TDD neuplatní a výsledek doprovází informace o chybějícím podkladu. Dvě nebo více rychlých dávek během posledních 60 minut přidávají upozornění na vrstvení. Uvedená procenta, absolutní strop a větve jsou implementační heuristiky; obecná publikace o kalkulátorech je sama neschvaluje.

## Převod na krok pera

`na_pero` odmítá nečíselné, nekonečné a záporné vstupy. Neplatný krok se nahrazuje 1 U. Pro částku pod 0,5 U vrací stav `nula`; pro částku alespoň 0,5 U, ale menší než krok, vrací `mene_nez_krok` a `davka_u=null`. Jinak:

```text
důvod_dolů = CGM<6 nebo klesající slovní trend nebo rychlost<−0,03 nebo IOB*ISF>3
počet_kroků = floor(celkem/krok)               při důvodu_dolů
počet_kroků = floor(celkem/krok + 0,5)         jinak
dávka_na_pero = round(počet_kroků*krok, 2)
```

Kód používá toleranci `1e-9` na hranicích. Například 1,5 U při kroku 1 U a CGM 8 stabilní bez vysokého IOB dává 2 U; při CGM 5,9 dává 1 U. Hodnota 0,5 U s krokem 1 U dává „méně než krok“ a žádnou číselnou dávku. Výstup není důkazem skutečného nastavení pera ani podání.

[Celá cesta řádku Na pero](../technika/na-pero-cesta-vystupu.md) propojuje výběr kroku, serverový výpočet, podmínky zobrazení a oddělené předvyplnění ruční evidence. Uložené `pen_dose_u` samo neprokazuje, že telefon řádek zobrazil.

## Potvrzení: samostatný transakční algoritmus

Server zamkne návrh pro daného uživatele pomocí `FOR UPDATE`. Již potvrzený návrh vrací původní výsledek s `idempotent_replay`; pozdější pozorovaná dávka může jednorázově doplnit samostatné `observed_dose`. První potvrzení:

1. Návrh musí existovat a čas musí být před `created_at + 5 minut`.
2. Musí být předány glykémie, její čas a IOB; jinak `revalidation_required`.
3. CGM musí mít stáří 0–15 min a hodnota vůči návrhu se nesmí lišit více než 0,01 mmol/l.
4. Nesmí přibýt aktualizovaná nesmazaná neprostřiková dávka mimo vazbu k tomuto návrhu. Novější preferovaná CGM se kontroluje na materiální změnu podle `_cgm_materially_changed`.
5. Nově spočtený serverový IOB se nesmí lišit o více než 0,3 U po zaokrouhlení rozdílu na tři místa; klientský přebytek nad serverem nesmí být přes 0,5 U.
6. Uloží se přijatá hodnota a rozdíl proti návrhu. Volitelný jídelní záznam se nejprve ověří vůči účtu. Existující nepřiřazená rychlá dávka v okolí potvrzení může být spojena s jídlem; **nová injekce se zde nevytváří**.

Router převádí `expired`, `inputs_changed` a `revalidation_required` na HTTP 409. `not_found` zůstává platnou odpovědí se stavem; nelze automaticky předpokládat HTTP 404. Mobil navíc kontroluje totožnost času a hodnoty měření a otisk lokálních dávek; jeho revalidace je přísnější než některé serverové tolerance.

Implementace: `backend/services/bolus_calculator_service.py`, `na_pero.py`, `routers/bolus_calculator.py`; mobilní `BolusCalculatorCubit`, `MealInsightCard`. [API operace a syntetická data](../api/kalkulacka.md) · [Model IOB](iob.md) · [Zdroje a omezení důkazů](zdroje.md).

Podrobný výběr citlivosti, noční srovnání a podmínky náhradního ICR vysvětluje [karta ISF, ICR a TDD](isf.md).

## Podklady z jednotlivých jídel

[Hodnocení jídla](hodnoceni-jidla.md) vysvětluje časové pokrytí, bodový TIR, úspěch a skóre, ze kterých se skládá použitelná historie. [Druhá dávka](druha-davka.md) má vlastní výběr protokolů, přepočet porcí a ruční deklaraci; pravidla první a druhé dávky nejsou totožná.

## Srovnávací výpočty nanečisto

[Rozpad historické dávky](rozpad-historicke-davky.md) má samostatné rovnice pro jídelní složku, nový medián a variantu B+. Současný mobil nový základ přijímá, ale řádek nanečisto nezobrazuje. Uložené srovnávací hodnoty nezaměňujte s aktivním návrhem.

[Čtyřhodinový výsledek navázané dávky](zpetne-vysledky.md) je samostatný zpětný souhrn. Bodový TIR, minimum a delta neprokazují příčinný účinek návrhu a nemají zaměnitelný význam s hodnocením protokolu jídla.

Převod odpovědi a textů v telefonu popisuje [mobilní kontrakt kalkulačky](../technika/kalkulacka-mobilni-kontrakt.md). Samotné gettery modelu nekontrolují všechny podmínky pro vydání nebo přijetí návrhu.

[Mobilní příprava a revalidace](../technika/kalkulacka-rizeni.md) upřesňuje čerstvost v celých minutách, konflikt glukometru,25minutový trend a opakovanou kontrolu před přijetím. Tyto konkrétní klientské hranice nejsou zaměnitelné se serverovou formulí.

Přesné validační větve porce, nulových sacharidů a časové nabídky obsahuje [přepočet rychlého přidání](../technika/rychle-pridani.md). Doplněna je i výjimka poměru DB porce při základu≤0,01; tato softwarová hranice není klinické doporučení.

[Samostatná karta porcí a G12](porce-a-historie-davky.md) uvádí normalizaci na katalogovou porci, minimum historie, poměrové limity a všechny fallbacky. [Textové vysvětlení omezení](../technika/bolus-pomocne.md) odlišuje změnu dávky, warning, uchované události a skrytí mezivýsledku po G2.

[Podrobné pořadí omezení a výběru IOB](../technika/bolus-omezeni-iob.md) zachycuje i opakování hlášek a okamžik commitu. [Výzva k sacharidům](vyzva-k-sacharidum.md) má samostatnou kartu gramáže; nula vzniklá stropem G2 se s ní nesmí zaměnit.

[Podrobné potvrzení a pozorované podání](../technika/bolus-potvrzeni-korekce.md) upřesňují režim bez revalidačních polí, zaokrouhlení serverového IOB před tolerancí, čtení pouze nejnovější CGM a neodfiltrovaný quality_flag. Přijatá ruční hodnota se znovu neořezává doporučovacími capy; není novou injekcí.

[Úplná rozhodovací karta hlavního návrhu](vyber-navrhu-jidla.md) doplňuje matici obou větví, přesný rozdíl null/nula a 98 kontrol původního řídicího průchodu.

[Přesná individuální reference na_pero](../reference/backend/na-pero-helper.md) a [pomocné kontrakty](../reference/backend/na-pero-kontrakty.md) doplňují všechna těla modulu včetně chybových mezí. Výklad podkladů a source-only stav pravidla zůstává oddělený od vykonaného či klinického důkazu.
