# ISF, ICR a výběr podkladu pro korekci

[Medicínská příručka](README.md) · [Návrh dávky](davka.md) · [Korekce](korekce.md) · [IOB](iob.md) · [Pacientský profil](../uzivatel/profil-a-mereni.md)

Identifikátory: `CALC-ISF-KOREKCE`, `CALC-ISF-MEDIAN`, `CALC-ISF-VYBER`, `CALC-ISF-NOC`, `CALC-ISF-NESOUHLAS`, `CALC-TDD-FALLBACK`, `CALC-ICR`. Vlastník: služby ISF a kalkulačky. Platnost: [snímek V1](../zmeny/vydani.md). Popsané větve jsou aktivní podle dostupných dat; nejde o model A/B/C ani shadow experiment. Ověření 7. října 2026: úplné čtení odhadu a výběru, 82 izolovaných syntetických kontrol. DB přepočet, skutečný telefon a klinická validace zde provedeny nebyly. Pásmo pacienta a záložní pásmo bloku byly ručně přečtené 31. října 2026. Výběr 14 uzavřených dnů TDD a jeho návaznosti byly samostatně ručně přečtené 4. listopadu; nové aplikační kontroly se nespouštěly. Historické výsledky nepotvrzují tuto pozdější změnu.

## Co výsledky znamenají

ISF je v této aplikaci vyjádřen v **mmol/l na jednotku inzulinu**. Ve vzorci korekce dělí rozdíl glykémie proti cíli. Vyšší ISF proto při kladném rozdílu znamená menší korekční složku. ICR má jinou jednotku: **gramy sacharidů na jednotku inzulinu**. Jídelní základ se z gramů získá dělením ICR. TDD je celková zaznamenaná denní dávka v U/den.

Jsou to tři odlišné podklady. Aplikace nemá automaticky správný ISF nebo ICR jen proto, že dokáže zobrazit číslo. Doložené chování výběru níže není doporučením měnit osobní léčbu podle syntetických příkladů.

## Z jakých dat vzniká odhad ISF

`calculate_isf_from_corrections` vybírá dávky vlastníka, které nejsou smazané ani označené jako prostřik. Kandidát musí mít přesný typ `rapid`, množství **0,5–20 U včetně** a čas v přepočítávaném intervalu. Není nutný zvláštní ruční štítek „korekce“; způsobilost se rozhoduje podle okolních událostí a CGM. Jiné rychlé aliasy uznávané pomocnou funkcí IOB nejsou samy shodné s tímto SQL filtrem kandidátů.

Výchozí přepočet prochází posledních **97 dní**, s koncem alespoň tři hodiny před nynějškem. Sedm dnů navíc umožňuje porovnání současného odhadu s odhadem k minulému týdnu. Pro výpočet skutečně použitelných korekcí načítá:

| Podklad | Výběr a důvod |
|---|---|
| Inzulin | Nesmazané neprostřikové dávky v širším okně; zpětný přesah je maximum z 6 hodin a maximální DIA uživatele. Model následně určí účinek rychlého inzulinu. |
| Jídelní události | Nesmazané události od pěti hodin před začátkem kandidátů do konce posledního tříhodinového okna. Záznam předlohy sám není jídelní událostí. |
| Rescue | Nesmazané záznamy od tří hodin před začátkem až po konec oken. Množství zde nemění existenci vylučující události. |
| CGM | Vlastník, nesmazané, nekalibrační hodnoty, zdroj mimo `manual`, filtr kvality `stats_exclusion_clause`, chronologické pořadí. Přesah před začátek je 15 minut. |
| Profil a pera | Časové pásmo, preference zdroje, podtypy inzulinu a časově účinné IOB parametry. |

Kód v tomto místě CGM dále neslévá do pevných pětiminutových průměrů ani nevytváří chybějící hodnoty. Série jsou oddělené podle zdroje. Duplicity v čase nepřidají pokryté minuty, ale pokud by prošly vstupní evidencí, mohou ovlivnit aritmetický průměr počátečních či koncových hodnot. Odolnost vstupního úložiště proti duplicitám je tedy další vrstva, ne vlastnost samotného průměru.

## Jedna korekce: přesné pořadí bran

Označme čas dávky `t0` a konec `t1=t0+3 hodiny`. Každá neúspěšná brána ukončí vyhodnocení kandidáta bez řádku výsledku (`None`). Není to nulový ISF.

1. **Jídlo:** žádná jídelní událost v `(t0−3 h, t1]`. Pro událost v dřívější části `(t0−5 h, t0−3 h]` se kontroluje opožděné vstřebávání („pizza efekt“); jeho přítomnost také vyloučí kandidáta. Jídlo přesně tři hodiny před dávkou tedy projde jen bez pizza efektu; přesně pět hodin před dávkou už tato kontrola nevyloučí. Selhání zjištění pizza efektu se loguje a konzervativně bere jako přítomný efekt. Bez `meal_id` helper vrací False.
2. **Záchranné sacharidy:** žádný rescue záznam v `(t0−3 h, t1]`. Přesná levá hranice se nepovažuje za kolizi.
3. **Zdroj a pokrytí:** vybere se jedna celá série CGM a musí pokrývat nejméně 80 % času tříhodinového okna. Série se neskládají dohromady, aby společně splnily minimum.
4. **Počáteční hodnota:** aritmetický průměr hodnot včetně hranic `t0±15 min`. Musí existovat a být alespoň **6,0 mmol/l**. Průměr používá i hodnoty po samotné injekci.
5. **Časný vzestup:** maximum v `[t0, t0+90 min]` nesmí být větší než počáteční průměr plus **2,0 mmol/l**. Rovnost projde.
6. **Koncová hodnota:** aritmetický průměr posledních 15 minut `[t1−15 min, t1]`. Musí existovat. Pokles se měří proti této hodnotě, nikoli proti nejnižší hodnotě celého okna.
7. **Návrat od minima:** najde se první výskyt minima v `[t0,t1]`. Nejvyšší následující hodnota nesmí minimum překročit o více než **2,0 mmol/l**. Rovnost projde. Tato podmínka slouží jako projektová heuristika možného nezapsaného jídla, ne jako prokázaná příčina vzestupu.
8. **Pokles:** rozdíl počátečního a koncového průměru musí být **0,5–15,0 mmol/l včetně**.
9. **Modelovaný účinek inzulinu:** musí být kladný. Zahrnuje i zbytek dřívějšího rychlého inzulinu a rychlé dávky uvnitř okna. Přítomnost IOB nad 0,5 U sama korekci nevylučuje.
10. **ISF:** podíl poklesu a modelovaného účinku musí ležet v **0,5–10,0 mmol/l/U včetně**. Teprve pak vznikne záznam.

Filtry neumějí z absence zapsané události dokázat, že člověk skutečně nejedl. V této vyhodnocovací funkci není další brána aktivity, nemoci či úplnosti bazální evidence. Omezení je třeba uvést i u korekce, která všemi programovými podmínkami projde.

## Pokrytí a výběr senzoru

Každý CGM bod pokryje interval `čas ±2,5 min`. Interval se ořízne na `[t0,t1]` a překrývající se části se započtou pouze jednou:

```text
pokrytí = délka sjednocení oříznutých intervalů / (t1 − t0)
```

Například 100 kopií bodu uprostřed okna pokryje jen 5 ze 180 minut, tedy přibližně 2,78 %. Pravidelná pětiminutová série včetně okrajů pokryje celé okno. Jednominutová série má při stejné souvislé dostupnosti stejné 100% časové pokrytí, nikoli pětkrát větší váhu pokrytí. Toto pravidlo je odlišné od počtu vzorků v počátečním a koncovém průměru.

Pro každou sérii se nejprve spočítá pokrytí. Pokud existuje preferovaná série s alespoň 80 %, dostane přednost. Když preferovaná série nestačí a jiná sama splní 80 %, použije se tato jiná celá série. Pokud nikdo nestačí, vrací se nejlepší dostupný kandidát a následující brána ho odmítne. Při shodě rozhoduje v `max` dvojice `(pokrytí, název_zdroje)`; pořadí vložení do slovníku není prioritou. Více názvů ve skupině preferovaných zdrojů se také srovnává podle pokrytí.

## Rovnice a zaokrouhlení

```text
účinek_U = max(0, round(IOB(t0) + součet rychlých dávek v (t0,t1] − IOB(t1), 3))
pokles = průměr_CGM_start − průměr_CGM_konec
ISF_surový = pokles / účinek_U
uložený_ISF = round(ISF_surový, 3)
```

Oba konce IOB se vyhodnocují se stejnou tabulkou parametrů účinnou pro začátek okna. Výraz „zapůsobilo“ znamená **výsledek modelu IOB**, ne přímo naměřený biologický účinek. Dávka přesně v `t0` vstoupí do počátečního IOB; do součtu nových dávek se nepřičte podruhé. Prostřik se nezapočítá. Podrobnosti modelu a podtypů jsou v [kartě IOB](iob.md).

Rozsahy poklesu a ISF se kontrolují před zaokrouhlením výsledného řádku. Řádek ukládá ISF, pokles a účinek na tři desetinná místa; počáteční a koncovou CGM na dvě; pokrytí na tři. Pro medianový odhad se poté používají uložené ISF a zaokrouhlení na dvě desetinná místa. `round` je chování Pythonu včetně jeho práce s binární reprezentací a polovinami; nejde o deklaraci obchodního zaokrouhlení vždy nahoru.

Syntetický příklad: počáteční průměr 10,0, koncový 6,0 mmol/l, modelovaný účinek 2,0 U, dostatečné pokrytí a žádná vylučující událost. Pokles je 4,0 a ISF 2,0 mmol/l/U. Dělit celou původní podanou dávkou 3 U by dalo jiný výsledek; to není současný jmenovatel. Zda skutečný IOB model právě v daných časech dává účinek 2 U, musí doložit jeho vstupy — příklad ho záměrně zadává jako syntetický podklad.

## Jedna dávka jednou, medián za 90 dní

Tabulka `isf_korekce` má unikátní `insulin_dose_id`. Přepočet řádek vloží nebo aktualizuje; dříve způsobilý záznam v přepočítaném rozsahu, který nově neprojde, odstraní. Opětovné spuštění proto neznamená přidání dalšího nezávislého vzorku téže dávky. Různé dávky mohou mít překrývající se tříhodinová okna; jejich statistickou nezávislost tato jedinečnost nezaručuje.

`odhad_isf(k_okamziku)` čte korekce s časem dávky od `okamžik−90 dní` do `okamžik−3 hodiny` včetně. Připojená dávka musí stále patřit účtu a nebýt smazaná ani prostřik. Výstup pro blok i celý den obsahuje medián, počet různých korekcí, minimum pro použitelnost a minimum/maximum hodnot. Rozsah min–max není interval spolehlivosti.

| Místní blok | Hodiny | Minimum korekcí |
|---|---|---:|
| Noc | 00:00 až před 06:00 | 5 |
| Ráno | 06:00 až před 12:00 | 5 |
| Odpoledne | 12:00 až před 18:00 | 5 |
| Večer | 18:00 až před 24:00 | 5 |
| Celodenní odhad | Všechny bloky dohromady | 10 |

Blok při přepočtu používá časové pásmo profilu. Neoznačený čas helper chápe jako UTC. Uložené bloky se mohou změnit při novém přepočtu s jiným pásmem; nejde o neměnnou historii někdejšího nastavení pacienta.

Medián `[1,1,2,3,10]` je 2. Pět korekcí stačí pro použitelný blok, ale pět celkem nestačí pro použitelný celodenní odhad. I menší počet může mít zobrazenou číselnou hodnotu a zároveň `pouzitelny=False`; neznamená to připravený podklad pro dávku.

`isf_estimates` obsahuje denní snímky pro statistiky. Jejich `sample_count` se **nesčítá přes dny**, protože stejné korekce se opakují v klouzavé historii. Označení jistoty snímku je `high` od 10, `medium` od 3, jinak `low`; toto označení není totožné s hranicí použitelnosti bloku 5 a není kalibrovanou pravděpodobností.

## Který ISF použije kalkulačka

Aktivní pořadí je: **použitelný blok → použitelný celodenní odhad → kladný ruční ISF → dostupné pravidlo 100/TDD → bez hodnoty**. Nejde o bezpodmínečnou přednost ruční hodnoty před odhadem. Odpověď obsahuje přesný zdroj a důvod, počty pro obě úrovně a nevyužité noční kandidáty. Starší pole `isf_source` zjednodušuje blok i den na `computed`; nový `isf_evidence` je přesnější.

V noci se vhodný blok porovná s další dostupnou úrovní v uvedeném pořadí. Označme rozdíl aktuální CGM proti cíli `D`. Výběr má zabránit zvýšení inzulinové korekční složky oproti této další úrovni:

| Situace | Kdy se noční blok nepoužije |
|---|---|
| `D ≥ 0`, případně směr není znám | Noční ISF je **menší** než další ISF. |
| `D < 0` | Noční ISF je **větší** než další ISF. |
| Další úroveň není dostupná | Není s čím srovnávat; použitelný noční blok zůstane. |

Například při kladném rozdílu +3 mmol/l by ISF 2 znamenal korekci 1,5 U a ISF 3 korekci 1 U; noční výběr ponechá 3. Pod cílem při rozdílu −3 dává ISF 4 jen −0,75 U, zatímco ISF 3 dává −1 U; větší noční ISF by tak méně snížil celkovou dávku a výběr ponechá 3. Jde jen o srovnání této složky před dalšími pravidly návrhu.

Větev doporučených sacharidů navíc bere maximum z použitého a evidovaných nevyužitých nočních ISF. Při záporné korekci může přepočítat velikost přebytku a omezit ji proti původní hodnotě. Proto nelze jedno vybrané číslo mechanicky dosadit do každého textu doporučení; návaznost popisuje [dávka](davka.md).

<a id="tdd-dny-v-pasmu-pacienta"></a>
## Náhradní pravidla a skutečný jmenovatel TDD

Při chybějícím vhodném osobním podkladu kalkulačka může použít `ISF=round(100/TDD,2)`. Pro ICR nejprve používá kladnou ruční hodnotu, jinak `ICR=round(500/TDD,1)`. Obě náhrady vyžadují kladný TDD a alespoň **5 dnů se záznamem v posledních 14 uzavřených místních kalendářních dnech** pacienta. Dnešní rozpracovaný den se do této cesty nezapočítává.

Nejprve se načtou vlastní nesmazané neprostřikové dávky v širším šestnáctidenním časovém okně. Podporované rychlé, bazální a směsné typy se sečtou po místním datu a denní součty se zaokrouhlí na 0,1 U. Z denní mapy potom zůstanou jen data **od dnes−14 včetně do včerejška včetně**. Průměr těchto součtů se rovněž zaokrouhlí na 0,1 U. Šestnáctidenní dotaz je pouze rezerva pro získání dat, nikoli šestnáctidenní průměr.

Dny bez záznamu nevstupují do průměru jako nula. Ani uzavřený kalendářní den automaticky neprokazuje úplnost bazálních a bolusových záznamů. Existující denní součet nula je odlišný od chybějícího dne. Tento společný podklad přebírají také navazující meze; obálka `_get_avg_tdd` sama minimum pěti dnů nevyžaduje.

Modelově při místním dnešku 4. listopadu zůstává 21. říjen až 3. listopad. Dávka z 20. října i celý 4. listopad vypadnou; chybějící dny se nedoplní. Pět uzavřených dnů po 40 U a dnešních 100 U proto v této cestě dává průměr 40 U/den z pěti dnů. Jde o ručně odvozené očekávání implementace (`NOT_EXECUTED`), nikoli osobní doporučení.

Den záznamu určuje **pásmo pacienta** z `user_profiles.timezone`. `_get_tdd_stats` je čte týmž dotazem jako dávky a předá je `daily_tdd_local`. Chybějící, prázdný nebo neplatný název znamená výchozí pásmo serveru `settings.tz`, jehož výchozí i vzorová hodnota je Europe/Prague; neplatné serverové pásmo znamená Europe/Prague. Stejné pořadí používá blok ISF, takže TDD i blok běžně vycházejí ze stejného pásma; odlišná je jen chybová větev bloku popsaná níže. Uzavřené dny TDD se vymezují podle místního dneška v okamžiku volání, i když se volající pokouší srovnat odhad s minulým týdnem; nejde o rekonstrukci TDD k tomuto minulému okamžiku. Starší revize serveru před 31. říjnem 2026 dělily dny TDD vždy podle Europe/Prague; kterou revizi server skutečně používá, určuje [přehled vydání](../zmeny/vydani.md).

Synteticky: pět evidovaných denních součtů po 40 U dává TDD 40, náhradní ISF 2,5 a ICR 12,5. Kód sám nepozná, zda v ostatních dnech chybí evidence. To je matematický příklad implementace, ne osobní doporučení.

Modelový příklad pásma: pacientka s pásmem America/New_York v zimním čase zapíše šest dní po sobě v 7:00 rychlý inzulin 10 U a ve 20:00 bazál 20 U, přičemž všech sedm dotčených místních dat musí v obou porovnávaných pásmech ležet uvnitř stejného výběru uzavřených dnů; příklad izoluje dělení podle pásma a neposuzuje ořez hranic okna. V jejím pásmu vzniká šest dní po 30 U, tedy TDD 30, náhradní ISF `round(100/30, 2)` = 3,33 mmol/l/U a ICR `round(500/30, 1)` = 16,7 g/U. Bazál ve 20:00 odpovídá v Praze 2:00 dalšího dne. Pražské dělení by dalo sedm dní 10, pětkrát 30 a 20 U, TDD `round(180/7, 1)` = 25,7, ISF 3,89 a ICR 19,5. Bez ručního ICR tak pro 60 g sacharidů činí jídelní složka 60 / 16,7 po zaokrouhlení na 0,1 U 3,6 U místo 3,1 U, ještě před korekcí, aktivním inzulinem, trendem a mezemi, a mez G2 aktivního inzulinu, tedy 0,4 × TDD zaokrouhleno na 0,1 U, 12 U místo 10,3 U. Změna nastane jen tam, kde místní a pražská půlnoc rozdělí záznamy jinak. Jiné dělení může změnit i počet dní, a tím splnění minima pěti dní: při stejném rozvrhu jen čtyři dny dají v pásmu pacientky čtyři dny po 30 U, takže 100/TDD ani 500/TDD se nepoužijí; pražské dělení by dalo pět dní 10, třikrát 30 a 20 U, TDD 24,0 a náhradní ISF 4,17 mmol/l/U i ICR 20,8 g/U. Pásmo se bere ze současného nastavení profilu pro celé 14denní okno; po změně pásma se jinak rozdělí i starší dny a nejde o pásmo platné v okamžiku dávky. U pacienta s pásmem Europe/Prague a u pacienta bez pásma na serveru s výchozím Europe/Prague zůstává samotné dělení dávek do místních dnů pražské. Následný výběr 14 uzavřených dnů se však použije i zde; výsledek proto nemusí odpovídat staršímu klouzavému oknu. Den s přechodem letního času zůstává jedním místním dnem; každý okamžik dávky patří ke svému místnímu datu.

Původ pravidel: [Cengiz et al., ISPAD 2022, oddíl 6, s. 1284–1285](https://www.ispad.org/static/683e33fd-2575-46e6-854de074e692451e/Ch9-InsulinISPAD2022.pdf) uvádí 500/TDD pro počáteční sacharidový poměr a 1800/TDD v mg/dl, resp. 100/TDD v mmol/l pro korekční faktor. Jde o pediatrický konsenzus s individualizací, nikoli validaci GlucoBite nebo jeho minima pěti dnů. [Walsh, Roberts a Bailey, 2011](https://pubmed.ncbi.nlm.nih.gov/21303635/) odvozují nastavení kalkulátoru z retrospektivních pumpových dat; tento výzkumný kontext nelze zaměnit za validaci zdejšího odhadu z tříhodinových CGM oken.

## Nesouhlas s ruční hodnotou a změna proti týdnu

Dialog nesouhlasu porovnává kladný ruční ISF s **použitelným celodenním** odhadem. Nejprve oba zaokrouhlí na dvě desetinná místa a počítá `(odhad−ruční)/ruční`. Otevře se při absolutním rozdílu **větším než 25 %**, nikoli při přesné rovnosti.

- **Smazat ruční** odešle `isf_manual=null`.
- **Upravit** otevře pacientský profil.
- **Nechat** uloží dvojici ruční/vypočtený pro potlačení opakování dialogu. **Nemění pořadí zdrojů ISF v kalkulačce.**

Potlačení platí, když ruční hodnota zůstane stejná s tolerancí `<0,005` a odhad se proti zapamatovanému neposune o více než 25 %. Mobil navíc v jednom běhu eviduje již ukázanou dvojici na dvě desetinná místa. Při chybě uložení ji z této evidence odstraní, aby bylo možné se zeptat znovu. Zavření dialogu bez volby není serverový souhlas ani změna profilu.

Týdenní upozornění porovnává dva výsledky stejného výběru pro nynější blok: aktuální a k okamžiku před sedmi dny. Alespoň jeden musí být z vypočteného zdroje blok/den a změna musí přesáhnout 25 %. Ruční hodnota a náhradní TDD v tomto srovnání jsou načtené nyní; nejde o rekonstrukci všech nastavení účinných před týdnem. Pokud se změnil zdroj, text stále může popisovat změnu čísel, nikoli čistou změnu stejného osobního odhadu.

## Přepočet, API a chybové stavy

`POST /api/v1/statistics/recalculate-isf` vrací 202 a `status=started`, jen naplánuje úlohu. Úloha se pokusí získat uživatelský advisory zámek třídy ISF; při již běžícím přepočtu skončí bez dalšího výpočtu. Služba upsertuje korekce, odstraní nově neplatné řádky v rozsahu, upsertuje dnešní blokové snímky, odstraní dnešní prázdné bloky a commitne. Návratové celé číslo je **počet uložených bloků**, ne počet nových korekcí. Chyba úlohy se loguje; původní 202 se zpětně nezmění na dokončený výsledek.

`GET /api/v1/statistics/isf-estimates` vrací vlastní denní snímky sestupně podle výpočtu, bez limitu či stránkování. Nejde o přímý návrat `IsfOdhad` pro kalkulačku. Prázdný seznam je platný úspěch. Přepočet spouští také monitor a invalidace změněných dat; přesný účinek závisí na tom, jaký rozsah volající znovu zpracuje.

Pokud se pro blok nepodaří přečíst pásmo profilu, návrh zapíše varování a blok určí ve výchozím pásmu serveru `settings.tz` (výchozí Europe/Prague). Chybějící nebo neplatný název v profilu chybou není; ten už stejným výchozím pásmem nahradí `resolve_user_timezone`. Modelově: při selhání čtení profilu v 5:30 UTC v zimě a výchozím `settings.tz` dostane pacient s pásmem America/New_York blok podle pražských 6:30, tedy ráno, ačkoli u něj je 0:30 a blok noc. TDD tuto záložní větev nemá; chyba jeho dotazu se propouští. Při chybě načtení současného či týdenního odhadu vrací načítací pomocná funkce obě hodnoty nedostupné; výběr pak může sestoupit na ruční nebo náhradní větev. Chybějící odhad nesmí být v textu zaměněn za nulovou citlivost.

## Podklady, meze a ověření

Tříhodinové okno, filtry 3/5 hodin, pokrytí 80 %, rozsahy 0,5–20 U, 6,0 mmol/l, 0,5–15 mmol/l a 0,5–10 mmol/l/U, počty 5/10, medián za 90 dní, noční výběr a upozornění 25 % jsou **projektová pravidla**. Výše uvedené obecné odborné zdroje nejsou jejich samostatným klinickým schválením. Nízký pokles může odrážet jiné vlivy než nízkou citlivost; model IOB, nezapsané jídlo či dávka, aktivita, stav senzoru a neúplná evidence ovlivní význam výsledku.

Historická sada 82 syntetických kontrol pokrývala tehdejší bloky, medián/minima, časové pokrytí, výběr a hlavní vylučovací větve. Nevztahuje se automaticky na později změněné časové vymezení TDD. Nový výběr uzavřených dnů má samostatná ruční očekávání bez spuštění aplikace. IOB účinek a pizza výsledek jsou v této sadě dodané testovací vstupy, aby šly ověřit konkrétní ISF podmínky; skutečná IOB matematika má samostatné kontroly pilotu. Tyto dva důkazy dohromady nejsou novým testem celého přepočtu nad PostgreSQL.

Implementační kotvy: `services/isf_service.py`, `services/bolus_calculator_service.py` (výběr a TDD/ICR), `services/iob_service.py::insulin_acted_in_window`, `utils/insulin_types.py`, `models/isf_estimate.py`, `routers/statistics.py`, mobilní `IsfNesouhlasHlidac`. Popsána je současná tříhodinová korekce s časovým pokrytím a parametry IOB účinnými na začátku okna.

[Významová reference všech symbolů ISF a konkrétních navazujících funkcí](../reference/backend/isf.md) propojuje kartu s implementací.

Report přebírá tento odhad přes [adaptér ISF](../technika/report-popisky.md). Zachová hodnotu, počet podkladů, použitelnost a rozsah; nepočítá vlastní druhý medián. Ověření adaptéru není další klinickou validací estimatoru.

[Stručná reportová vysvětlivka ISF](report-klinicke-popisky.md) přebírá skutečné konstanty společné služby. Nenahrazuje všechny zde popsané podmínky výběru; její text není nový výpočet nebo samostatně validovaný odhad.


## Předání odhadu do reportu

[Reportové ISF helpery](../technika/report-isf-auc.md) už medián nepočítají. Oddělují použitelný místní blok/den pro posouzení události a orientační číselné řádky JSON, kde se hodnoty pod minimem mohou zobrazit s low příznakem. Stav ok znamená existenci čísla, ne splněnou použitelnost. Noční dávkový strop se na čistě reportový výběr pro text nevztahuje. Přesná HTML cesta může mít další artifact override; serializer sám není důkaz jejího výsledku.
