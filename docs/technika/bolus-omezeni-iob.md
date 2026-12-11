# Bolus: pořadí omezení, výběr IOB a výpočty nanečisto

**Výpočtové identity:** `CALC-DAVKA-GUARDY` — Dávka po G4/G1/G2/G_abs a oddělené upozornění TDD; `CALC-IOB-SERVER-SELECTION` — Celkový a přiřazený IOB z vlastních platných dávek.

[Technická příručka](README.md) · [Pomocné vstupní výpočty](bolus-pomocne.md) · [Reference 13 definic](../reference/backend/bolus-omezeni-iob.md) · [Matematika celku](../medicina/davka.md)

ID: MOD-BOLUS-OMEZENI-IOB. Platnost podle [snímku V1](../zmeny/vydani.md). Tato část popisuje zpracování jedné již odvozené dávky, dotazy IOB, srovnávací B+ a ukládání výzvy k sacharidům. Původní definice prošly 110 izolovanými kontrolami. Jejich provedení nad syntetickou RAM databází nenahrazuje celý serverový požadavek, skutečný telefon ani klinické posouzení.

## Pořadí společných ochran

`_apply_shared_guardrails` dostane číslo, nikoli celý požadavek s autentizací. Každý krok pracuje s výsledkem předchozího. Pořadí tedy nelze zaměnit.

| Krok | Podmínka | Číselný účinek a evidence |
|---|---|---|
| G4 | CGM <4,5 | `round(dávka× 0,8,1)`; událost adjustment, i pro záporný vstup |
| G1 | Existuje relativní strop a dávka jej překračuje | Dávka se rovná předanému stropu; cap událost |
| G2 | TDD>0, dávka>0, `round(IOB,1)>0`, součet dávky a původního IOB nad `round(TDD× 0,4,1)` | `round(round(TDD× 0,4,1)−IOB,1)`; může být nula i záporný výsledek |
| G5 | TDD>0 a IOB>TDD× 0,2 | Jen text o vysokém IOB; dávku nemění |
| G_abs | Dávka>30 U | Přesně 30 U, cap událost |
| Upozornění podílu TDD | TDD>0 a výsledná dávka>`round(TDD× 0,4,1)` | Beze změny, warning událost s mezí |

G2 používá zaokrouhlený IOB jen k rozhodnutí, zda je aktivní. Do součtu a odečtu používá původní číslo. Zbytek 0,049 U při běžném round 1 tuto bránu neaktivuje. Pořadí zaokrouhlení má význam: při TDD40,13 U a IOB 1,04 U je zaokrouhlený strop 16,1 U a výsledek G2 15,1 U. Záměna za jediný round(0,4×TDD−IOB,1) by dala jiný výsledek.

Bez TDD zůstává G4, G1 a absolutní strop. Bez aktivního IOB může dávka překročit 40 % TDD a zůstat nezměněná s upozorněním. Například vstup 40 U při TDD40 a IOB 0 skončí na 30 U kvůli absolutnímu stropu, potom dostane warning nad 16 U. Tyto příklady reprodukují kód; nevymezují bezpečnou dávku člověka.

TDD pro G2, G5 a upozornění dodává `_get_avg_tdd`: průměr zaznamenaných dní za 14 dní bez minima pěti dní. Dny se dělí v pásmu pacienta, takže u pacienta v jiném pásmu než Europe/Prague mohou meze vyjít jinak než ve starších revizích serveru. [Příklad a meze TDD](../medicina/isf.md#tdd-dny-v-pasmu-pacienta).

Helper nemá minimální podlahu a neobsahuje úvodní hypo hard-block G3. Ten řeší vnější vstupní bod. Výsledek helperu proto nesmí být samostatně vydáván za úplný návrh.

## Jak se zapisují a zobrazují zásahy

Kódy v `guardrails` se deduplikují, ale každá výpočetní větev má vlastní události v `limits`. Opakované volání může opakovat cap zprávy G1/G2/G_abs; není pravda, že se deduplikují všechny texty. G4 a G5 přidávají text jen při prvním přidání kódu. Warning o podílu TDD tento helper ještě nepřidá do hlavního seznamu; jeho finální prezentaci zajišťuje volající a [sestavení dose_limited](bolus-pomocne.md).

Při G1 následovaném G2 se poslední G1 zpráva z právě prováděného volání nahradí verzí bez původního čísla. Tím se v běžném upozornění nezobrazuje mezivýsledek před stropem IOB. Strukturované události se tím nemažou.

`_uplatni_strop_iob` nepočítá cap podruhé. Pokud ve stopě najde G2, připojí blok `iob_strop`. Dávku před stropem bere z první G2 události. Při záporném nebo intervalově nulovém výsledku ji převede na 0 U, nastaví `na_strope` a zvláštní důvod. Jde o nulu způsobenou omezením, nikoli automatickou výzvu k sacharidům. Kladný výsledek zachová. Bez události G2 nechá i záporné číslo volajícímu.

## Odkud se bere serverový IOB

Oba SQL průchody používají aktuální UTC čas a nejdelší DIA účinných parametrů IOB. Okno zahrnuje dolní i horní časovou hranici; vzorec pak dávku přesně na vlastní DIA již považuje za neaktivní. Dotazy jsou omezené na účet, vyřazují smazané záznamy a prostřiky. Pořadí je čas vzestupně.

| Průchod | Výběr a výsledek |
|---|---|
| `_compute_server_iob` | Všechny takto platné dávky; model vyřadí ne-rychlé typy; vrátí celkové IOB na setiny U |
| `_compute_matched_iob_with_detail` | Navíc vyžaduje vazbu `meal_event_id`; vrátí součet, detail a interní podklady B+ |
| `_compute_matched_iob` | Kompatibilní obálka vracející jen předchozí součet, se stejnými dotazy a kontextovým účinkem |

Podtyp uložený u konkrétní dávky má přednost před mapou názvu pera; mapu každá služba čte pro vlastní účet. Samotná matematika a fallbacky jsou v [IOB kartě](../medicina/iob.md), změny uživatelských parametrů v [technické příručce](iob-parametry.md). Chybějící parametry serverová celková větev zaloguje, ale pokračuje s původním fallbackem; nezavádí tady novou šestihodinovou šablonu.

Přiřazená větev nejprve provede count. Ten ještě nefiltruje smazané/prostřikové záznamy, takže může vyvolat další zbytečný dotaz. Vlastní výběr je už vyřadí; takový count je nepustí do IOB. Při prázdnu vrátí 0 a prázdný seznam a nastaví prázdné podklady B+.

Ve veřejném detailu se zobrazí jen zbytky po zaokrouhlení na setiny větší než 0,05 U. Jednotlivé malé zbytky tím nejsou odmazané z celkového výpočtu. Pro B+ se sbírají před tímto filtrem. Detail obsahuje původní množství, zbytek, ISO čas a celé uplynulé minuty, řazené od nejnovějšího. Samostatné `now` mezi celkovým a přiřazeným dotazem může způsobit malý rozdíl; přečtený volající přiřazené IOB ještě omezí celkovým a rozpad je výhradně informační. Aktivní dávka nadále odečítá celý autoritativní IOB.

Dotazy nejsou jedním uzamčeným snímkem vůči souběžnému ingestu. Dokumentační kontroly ověřily filtry a výpočet s neměnnými syntetickými daty, nikoli souběh PostgreSQL.

## Směsný inzulin má jiné časové okno

`_has_recent_mixed_insulin` hledá přesný typ mixed za posledních 14 dní, včetně obou časových hranic. Vyřadí prostřiky, smazané, budoucí a cizí dávky. Tento interval není maximální DIA rychlého modelu; délky těchto dvou kontrol se nesmějí zaměňovat. Podle výsledku se vyšší vrstva rozhoduje o dostupnosti návrhu.

## B+ zůstává samostatným srovnáním

Přiřazená větev ukládá do ContextVar `_BPLUS_DAVKY` zbytky dávek s ID návrhu, ID jídelní události a pizza příznakem. Přečtený volající před sběrem nastavuje None a po něm obnovuje původní token. None znamená chybějící podklady, prázdný list známou absenci. Při None a kladném matched IOB se B+ nepočítá; při nulovém matched může pokračovat s prázdným seznamem.

`_bplus_nanecisto` načte snímky vlastních návrhů v `begin_nested`. S klientským klíčem rozlišuje konkrétní událost, bez něj katalogové jídlo. Při nenalezeném explicitním klíči nespadne na katalogovou shodu. Dávky právě počítaného jídla vyřadí pouze z jídelního podílu B+, nikoli z celkového IOB. Cizí snímek ani dávka označená pizza_label=ano do jídelního podílu nepřispějí.

Po alternativním odečtu použije stejná omezení a převod G2. Zbývající záporný nebo intervalově nulový výsledek pro toto srovnání převede na 0. Vrátí tři čísla, nic sám trvale neukládá a neprodukuje výzvu k sacharidům. Aktivní návrh a jeho perzistence jsou oddělené. [Výpočtová karta B+](../medicina/rozpad-historicke-davky.md) obsahuje vlastní rovnice a interpretaci atribuce.

## Uložení výzvy a odpověď bez uloženého návrhu

`_save_eat_carbs_response` patří až do větve, která již rozhodla o výzvě. Dopočte [gramáž](../medicina/vyzva-k-sacharidum.md) a uloží `BolusSuggestion` se suggested_dose=0, složkami a M279. Nezapisuje skutečné podání inzulinu, konzumaci cukru ani rescue událost. Pořadí je add → commit → refresh → vložení upozornění do odpovědi.

Pokud selže commit, text výzvy se ještě nevloží. Pokud selže refresh, návrh už může být v databázi, ale volající dostane výjimku. Původní helper tyto chyby nezachytává a sám nemá idempotenci; dva úspěšné běhy vytvoří dva návrhy. Ověřeno v RAM SQLite, bez simulace výpadku skutečného serveru. Doporučené gramy jsou v odpovědi; model nemá samostatný sloupec s tímto číslem. Případná rekonstrukce z uložených dat proto není totéž co přečtení uložené gramáže.

Oproti tomu `_build_response` vůbec nepoužije db/user_id/meal_id a nic nezapisuje. Vrací suggestion_id=null, předané číslo nebo null a důvody chybějících podkladů. Mělká kopie `_EMPTY_DOSE_LIMITED` vytváří nový vnější dict, ale sdílí jeho prázdný seznam events; interní příjemci by jej neměli měnit. Tato vlastnost není dokladem, že jej běžné UI mění.

## Platnost a ověření

Atribuční detail je doložen commitem `5df874af` z 26. srpna, prezentace stropu `ceaf2855` z 26. září, B+ nanečisto `ea646d0b` z 2. října. Vyloučení právě počítaného jídla v B+ je doložené tělem `9240fb2f` a aktuální hranice G2 přes round(IOB,1) tělem `c2d5cafb` z 2. října 23:01. Dřívější minimální podlaha není součástí současného chování.

[110 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob) použilo původní definice, ORM a vzorce, výhradně syntetická data. PostgreSQL SQL byl sestaven a uchován, vykonání proběhlo v RAM SQLite s výslovnou kompatibilní náhradou JSONB, základních cizích tabulek a change-sequence sloupců. Neověřuje spouštěče change-feedu, produkční časové chování, síť, telefon ani klinickou vhodnost.

[Samostatná korekce a potvrzení](bolus-potvrzeni-korekce.md) vysvětlují následné stavy, revalidaci a samostatné pozorované podání.
