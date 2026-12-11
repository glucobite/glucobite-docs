# Dvě různá Wellness skóre v reportu

[Technický přehled](README.md) · [Reporty](reporty.md) · [Reference pěti definic](../reference/backend/report-wellness.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023)

Report má souhrnné **GlucoBite Wellness Score** a samostatné **denní skóre**. Oba ukazatele skládá projekt z více vstupů, ale používá jiné složky, váhy i datové podmínky. Souhrnné skóre nevzniká průměrem denních skóre. Jde o vlastní experimentální ukazatele; jejich výpočet a reprodukce nejsou klinickou validací.

| Vlastnost | Souhrn za období | Denní seznam |
|---|---|---|
| Producent | `_calc_gbite_wellness` | `calc_wellness_scores` |
| Uložení do reportu | `advanced.gbite_wellness` | `advanced.wellness_scores` |
| Glykemický vstup | Standardní TIR s aktuálním omezením výběru ve volajícím (FIND-D3-673) a dny bez začátku hypo epizody | Bodový TIR a bodový podíl hodnot pod 3,9 mmol/L |
| Další vstupy | Oura readiness, sleep score, HRV trend | Garmin Body Battery a stres |
| Základní váhy | 30/20/20/15/15 | 40/30/20/10 |
| Chybějící wearable složka | Vynechá se a mění se jmenovatel | Vynechá se a mění se maximum bodů |
| Nedostatečná data | `score=0`, `unavailable=true` a důvod | `score=null`, `unavailable=true`; den bez CGM v seznamu vůbec není |
| Navazující použití | Souhrnný box a lékařský přehled | Graf, označené dny a skupiny pro průzkumné porovnání inzulinu |

## Souhrnné skóre: cesta od dat po box

```mermaid
flowchart TD
    A[Hlavní builder: CGM, epizody, Oura, sestava zdrojů] --> B{Počet CGM je předaný a nejvýše nula?}
    B -->|ano| C[Nevyhodnoceno: no_cgm]
    B -->|ne| D[Normalizace dostupných složek a vážený průměr]
    D --> E[Metadata: zahrnuto, chybí, nesbírá, neznámé]
    E --> F{Je předané pokrytí a splňuje obě datové brány?}
    F -->|ne| G[Nevyhodnoceno: low_coverage]
    F -->|ano nebo pokrytí nepředáno| H[Číslo 0 až 100]
    G --> I[Šedé vysvětlení v HTML]
    H --> J{Číslo je větší než nula?}
    J -->|ano| K[Číslo, neutrální pruhy a sestava zdrojů]
    J -->|ne| L[Současná podmínka box skryje]
```

Diagram zachycuje aktuální větev v kódu včetně známého omezení pro platnou nulu. Není návrhem změny algoritmu. Samotné vytvoření dat ještě nezaručuje zobrazení čísla.

### Co tvoří číslo

| Složka | Normalizace | Původní maximum |
|---|---|---:|
| TIR | `min(mezinárodní_TIR / 70, 1)` | 30 bodů |
| Bez hypo | Dny bez začátku hypo epizody / změřené dny | 20 bodů |
| Recovery | Oura readiness / 100 | 20 bodů |
| Spánek | Oura sleep score / 100 | 15 bodů |
| HRV trend | Stoupající 1; stabilní 0,8; klesající 0,4 | 15 bodů |

Výpočet vezme součet `normalizovaná_hodnota × původní_váha`, vydělí jej součtem vah dostupných složek a vynásobí 100. Výsledek zaokrouhlí a omezí na interval 0–100. Pruhy dostávají samostatně zaokrouhlené původní body; jejich součet proto obecně není výsledné skóre.

Příklad: TIR alespoň 70 %, žádný den se začátkem hypo a žádná Oura data při sestavě bez prstenu dávají `(30 + 20) / 50 × 100 = 100`. Pokud se při stejných glykemických datech přidá readiness 50 a ostatní Oura složky chybějí, je výsledek `60 / 70 × 100`, po zaokrouhlení 86. Změna sestavy může změnit číslo i bez změny CGM. U plné sestavy s readiness 100, sleep score 100 a stabilním HRV je skóre 97, protože HRV přispívá 12 z 15 bodů.

Zamýšleným glykemickým vstupem souhrnu je `advanced.tir_std_pct`, tedy standardní pásmo 3,9–10,0 mmol/L. **Současné hlavní volání má doložené omezení FIND-D3-673:** podmínka `n>1` později čte počet čistých bodů posledního neprázdného denního profilu, protože stejná proměnná přepsala původní celkový počet. Má-li tento den jediný bod, volání předá osobní `cgm.tir_percent` i při tisících bodů a dostatečném pokrytí celého období. Při dvou bodech se vrátí ke standardnímu TIR. Při shodě obou cílů rozdíl nevzniká; při osobním užším cíli se může změnit skutečné vydané skóre. [Přesná reprodukce 40/100 a podmínky](report-denni-profily.md#wellness-posledni-den-find673). Samotný helper pouze zpracuje dodaný TIR a toto chybné předání neopravuje. [Rozdíly měřítek](../medicina/statistiky.md).

### Co znamenají změřené dny a „bez hypo“

Hlavní builder předává `quality.valid_days = len(cgm.daily_tir)`. Tento počet není `quality.days_with_data`: druhý ukazatel používá samostatnou bránu alespoň 70 % času každého dne. Stejné slovo „den s daty“ proto bez názvu pole nestačí k výkladu jmenovatele. [CGM pokrytí a oba počty dnů](report-cgm-vyber-a-pokryti.md).

Hypo část vytvoří množinu štítků `start_date_local`, případně prvních deseti znaků `start`. Opakované epizody se stejným štítkem dne odečtou jen jeden den. Odečítá se **den začátku epizody**; překročení půlnoci automaticky neodečte další den. Funkce nedostává seznam všech změřených kalendářních dnů a sama s ním neprovádí průnik. Je závislá na konzistentním formátu a rozsahu dodaných epizod.

Při 30 dnech období, pěti změřených dnech a jednom dni se začátkem hypo je složka 4/5, tedy 80 %, nikoli 29/30. Takový model vysvětluje samotnou složku; při běžně předaném pokrytí nesplní pět dnů celkovou datovou bránu pro třicetidenní report a skóre se nevydá. `measured_days=0` dává neznámou složku, nikoli 0 % či 100 %. Nepředaný počet (`None`) zachovává starší výpočet z celého období.

### Dostupnost a sestava zdrojů

Při předaném počtu CGM bodů nejvýše nula se helper vrátí hned s důvodem `no_cgm`. Bez tohoto počtu (`None`) se tato kompatibilní brána nepoužije. Výstup této časné větve má méně stavových polí než běžný výstup; spotřebitel nemůže vyžadovat všechny klíče bez výchozí hodnoty.

Při předaném procentu pokrytí platí dvě podmínky zároveň:

1. Předané pokrytí je alespoň 70 %.
2. Je-li předaný i počet změřených dnů, dosahuje alespoň `ceil(0,7 × počet_dnů_období)`, nejméně jednoho dne.

Pro 7/14/30/90 dnů jsou minima 5/10/21/63 dnů. Nejde o trvalé minimum pěti dnů pro každý report. Porovnání pokrytí používá předanou hodnotu před jejím zaokrouhlením do vysvětlení. Při modelovém vstupu 69,999 % se tedy skóre nevydá, přestože vysvětlující JSON ukáže 70,0 %. Běžný hlavní vstup již pochází ze zaokrouhleného CGM souhrnu.

Brána je až za výpočtem komponent. Při zamítnutí zůstávají v JSON jednotlivé příspěvky a `computed_from`, ale nejsou vydaným výsledkem. Platný rozpis s `complete_for_setup=true` může současně mít `unavailable=true`; prvé popisuje přítomnost složek, druhé datovou bránu. Bez předaného pokrytí se obě závěrečné podmínky neprovádějí. Hlavní builder pokrytí předává.

| Stav složky | Význam v tomto helperu |
|---|---|
| `included` | Normalizovaná hodnota existuje; zahrnuje i skutečnou nulu |
| `missing_data` | Očekávaná složka nemá hodnotu |
| `not_collected` | Chybějící Oura složka patří zdroji ve stavu `not_used` |
| `unknown` | Oura hodnota chybí a nelze určit sestavu |

`partial` označuje chybějící či neznámé složky sestavy, nikoli samotnou nepřítomnost prstenu. `sources`/`basis` jsou metadata sestavy a sama nezaručují, že z každého uvedeného zdroje skutečně přispěl číselný vstup. Přímý rozpor „not_used, ale hodnota dodána“ helper neodmítá: dodaná hodnota má přednost pro zahrnutí, zatímco popis zdrojů zůstane CGM. Tato reprodukce kontraktu helperu nedokazuje, že takovou kombinaci běžně vytváří hlavní report.

Známý TIR 0 znamená 0 bodů této složky. Pro přímý vstup `tir=None` zůstává v helperu stará náhrada normalizací 0,5, i když přehled složek hlásí TIR jako zahrnutý. Běžné hlavní volání dodává číselný TIR. Toto omezení přímého kontraktu nelze zobecnit na chybějící wearable složky: ty se skutečně vynechávají bez náhradní hodnoty.

### Co čte aktuální HTML

Pozitivní dostupné skóre se ukazuje neutrálně s interním štítkem, složkami, sestavou a vysvětlením nesrovnatelnosti různých sestav. Staré barevné hodnocení a slovní verdikty „výborný/dobrý/průměrný/nízký“ nejsou aktuální prezentací. Datové pole `interpretation` se stále vytváří, ale HTML jej pro tento box nečte.

Při `low_coverage` vzniká šedé „nevyhodnoceno“ s pokrytím a počtem změřených dnů. Při `no_cgm` box zůstane skrytý. **Platná nula se dnes také skryje**, protože pozitivní větev vyžaduje `score > 0` a nevydá pro ni náhradní vysvětlení. Původní výpočet nad TIR 0 %, začátkem hypo v každém změřeném dni a bez Oura složek skutečně vrací dostupné skóre 0. To je doložený nesoulad FIND-D3-655; aplikace se v této dokumentační práci neměnila. Nepřítomnost boxu tedy sama nedokazuje nepřítomnost ani nedostatek CGM dat.

## Denní skóre: jiná metoda a jiná návaznost

Funkce načte dvě sady řádků pro účet v intervalu od místní půlnoci začátečního dne do předaného konce bez pravého okraje. CGM query používá aktuální senzorový, kvalitativní a kontextový výběr. Garmin query v tomto helperu nepoužívá registr sestavy. Počet query neroste s počtem dnů; řádky se rozdělí podle místního data v paměti. Nepůlnoční začátek helper zaokrouhlí dolů, takže jeho přímý kontrakt není libovolné přesné okno od daného okamžiku.

Den bez CGM se úplně vynechá. Den s několika body zůstává v seznamu, ale může mít `score=null`. Tyto dvě absence jsou různé a při hledání nevykázaných dnů je nutné znát i požadované období.

| Denní složka | Body před přeškálováním |
|---|---|
| TIR v 3,9–10,0 mmol/L | `min(40, TIR / 70 × 40)` |
| Podíl bodů pod 3,9 mmol/L | `max(0, 30 − procento × 7,5)` |
| Body Battery | `min(20, denní_průměr / 100 × 20)` |
| Stres | `max(0, 10 − denní_průměr / 10)` |

Denní TIR i nízký podíl jsou **podíly bodů**, protože volání `glucose_band_percentages` nepředává časové váhy. Datová brána přitom používá **časové pokrytí**. Dostatečné pokrytí samo nezmění podíl bodů na časově váženou metriku. Modelový plný den s pěti minutami mezi body v první polovině a minutou ve druhé dal 16,7 % bodového TIR, zatímco časově vážený výsledek nad stejnými hodnotami byl přibližně 50 %. [Význam časových vah](../medicina/cgm-a-cas.md).

Body se sečtou a vydělí dostupným maximem 70, 80, 90 nebo 100, poté přeškálují na 100 a zaokrouhlí. Maximum 80 znamená přítomný stres bez BB, 90 BB bez stresu. Skutečná nula Garmin hodnoty je platná a zahrne se. `has_wearable` značí alespoň jednu číselnou Garmin složku v daném dni, nikoli obecný důkaz připojených hodinek. Denní funkce nemá závěrečné omezení čísla na 0–100; očekává vstupy v jejich doméně a není jejich schémovým validátorem.

### Pokrytí denního skóre a přechod času

Vyhodnocení používá již na jedno desetinné místo zaokrouhlené pokrytí z `_calculate_cgm_coverage` a porovnává je s 70 %. Modelová podpora 1 007,5 minuty běžného dne je asi 69,965 %, zaokrouhlí se na 70,0 % a den se vyhodnotí. Pod 70 % je `score=null`, dostupné části se nepovažují za nulu a nevstupují do rozdělení dobrých/špatných dnů. Poslední částečný den se porovnává s celým místním dnem, i když query končí například v poledne.

**FIND-D3-656:** tato funkce předává jako hranice pokrytí dvě místní půlnoci se stejnou instancí časové zóny. Rozdíl datetime v helperu je pak 24 hodin i při přechodu času. Časová podpora UTC řádků se dělí tímto jmenovatelem. Jiný reportový `_dny_s_daty` hranice před rozdílem převádí do UTC a použije skutečných 23 či 25 hodin.

| Syntetický den v Europe/Prague | Podpora CGM | Podíl skutečné délky dne | Pokrytí denního Wellness | Denní skóre dostupné? | Stejný den započítán `_dny_s_daty`? |
|---|---:|---:|---:|---|---|
| 29. 3. 2026, 23 hodin | Celý den | 100 % | 95,8 % | Ano | Ano |
| 29. 3. 2026 | 966 minut | 70 % | 67,1 % | Ne | Ano |
| 25. 10. 2026, 25 hodin | Celý den | 100 % | 100 % po stropu | Ano | Ano |
| 25. 10. 2026 | 1 008 minut | 67,2 % | 70,0 % | Ano | Ne |

Tabulka je izolovaná reprodukce původních funkcí, nikoli záznam skutečného pacienta či telefonu. Nemění závěr pro běžný 24hodinový den. Obecné tvrzení „denní wellness má vždy stejnou datovou bránu jako ostatní denní reportové ukazatele“ současný kód nepodporuje.

### Označený den není totéž co nízké skóre

U vyhodnoceného dne nastaví `is_red_flag=true`, pokud je bodový TIR **pod 50 %**, nízký podíl **nad 5 %** nebo dostupný průměr BB **pod 25**. Hranice jsou ostré: samotné hodnoty 50/5/25 podmínku nesplní. Stres ani konečné skóre pod 60 nejsou samostatné důvody. Důvod se zapisuje jako `score_components`.

U nevyhodnoceného dne se tyto procentní podmínky nepoužijí. Zůstane ale označení při alespoň jednom bodu **pod 3,0 mmol/L**, s důvodem `severe_hypo_unevaluated_day`. To je kontrola hodnoty, nikoli potvrzení trvání L2 epizody. U dostatečně pokrytého dne samotný ojedinělý bod pod 3,0 není nezávislou red podmínkou, pokud neplatí některá ze tří předchozích podmínek; pole `severe_hypo_in_data` jej přesto nese.

Modelový den s TIR 100 %, bez nízkých hodnot a BB 20 má skóre 82 a je označený. Jiný den s TIR 50 %, nízkým podílem 5 %, BB 25 a stresem 100 má skóre 34 a označený není. Navazující skupiny používají číselné skóre: alespoň 60 proti méně než 60; `null` nejde do žádné skupiny. `red_flag_count` počítá označení samostatně. Pro čtení reportu není zaměnitelné „nižší skóre“, „označený den“, „bod pod 3,0“ ani „detekovaná hypo epizoda“.

## Co se ověřilo a co zůstává omezené

Pět vlastních definic má jednotlivé významové karty a 82 nových izolovaných případů. Běžel původní vybraný AST včetně skutečných knihovních výpočtů, úzkého hlavního volání, dělení denních skupin a dostupnostních větví rendereru. Kladná prezentační větev se pouze vyhodnotila podmínkou; celý box ani celý report se nově nerenderovaly.

SQL se skutečně sestavilo. Jeden test jej vykonal pouze v SQLite v paměti se syntetickými UTC daty, explicitním obnovením UTC u vrácených časů a atributovým nosičem. Ověřil filtry a projekci, ne PostgreSQL typy, driver či session. Ostatní async vstupy byly výslovné paměťové odpovědi; žádná skutečná aplikace, DB, ingest, účet, síť, telefon, cache, souběh, nasazení ani klinické převzetí neproběhly. Historie objasňuje původ změn; nepředstavuje nové potvrzení nasazení.
