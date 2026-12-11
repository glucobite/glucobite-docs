# Matematika korekce bez jídla

[Matematická příručka](README.md) · [Kalkulačka k jídlu](davka.md) · [Uživatelský průchod](../uzivatel/korekce.md) · [IOB](iob.md)

**ID:** `CALC-CORRECTION`, `RULE-CORRECTION-N1-N3`, `RULE-CGM-METER-CONFLICT`. Jde o výklad implementace, nikoli potvrzení klinické vhodnosti nastavených konstant. Výpočet je serverový, používá stejnou korekční část jako návrh k jídlu, ale má samostatné podmínky pro nulu, chybějící údaje a uložení návrhu bez jídla.

## Vstupy a pořadí bran

Vstup tvoří aktuální glykémie `G` v mmol/l, její čas a příznak čerstvosti, klientské IOB v U, směr a rychlost trendu v mmol/l/min a informace o nesynchronizovaných dávkách. Server doplňuje vlastní IOB, pacientský profil, podklady ISF a průměrnou denní dávku inzulinu TDD.

Pořadí v `korekce_dose` je důležité:

1. `G < 3.9` vytvoří zvláštní uložený návrh 0 U se stavem hypo a informací `recommended_carbs_g=15`. Tato větev běží před kontrolou stáří i před porovnáním IOB; běžný mobilní volající přitom čerstvost posuzuje již před žádostí.
2. Nedávný smíšený inzulin vrátí stav bez čísla.
3. Staré/nepoužitelné CGM vrátí stav bez čísla. Přesná serverová časová kontrola je sdílená s [návrhem k jídlu](davka.md).
4. Server vypočte své IOB a porovná je s klientem. Při nejisté autoritě vrátí stav bez čísla, přestože pro diagnostiku může uvést konzervativní maximum obou hodnot.
5. Vybere korekční cíl a ISF. Bez kladného použitelného ISF vrátí „nevím“, nikoli 0 U.
6. Spočítá korekci, rozhodne o nule, případně použije sdílená omezení a uloží návrh typu `korekce` bez `meal_id`.

## Cíl, ISF a vzorec

Je-li v profilu vyplněn `target_postmeal`, používá se jeho hodnota zaokrouhlená na jedno desetinné místo. Jinak je cílem zaokrouhlený střed `target_low` a `target_high`; při chybějících mezích se doplní 3,9 a 10,0. Název pole `target_postmeal` neznamená, že tato korekce obsahuje jídlo.

Výběr ISF je sdílený s kalkulačkou: zvažuje odhad pro časový blok, ruční údaj, kvalitu odhadu a případný náhradní výpočet `100 / TDD` při dostatečné historii. Výstup nese zdroj a vysvětlení. Výpočet nesmí nahradit chybějící ISF jedničkou nebo nulou.

Základní členy v jednotkách inzulinu jsou:

```text
C0 = round((G − cíl) / ISF, 1)
A  = −round(IOB, 1)
C  = C0, případně snížené podle poklesu
T  = trendová úprava
V  = round(C + A + T, 1)
```

Při rozpoznaném poklesu a kladné korekci vzniká lineární pomocný odhad `G30 = G + 30 × rychlost`. Člen `C` se může snížit na `round(max(0, (G30 − cíl) / ISF), 1)`, pokud je menší než dosavadní korekce. Jde o lineární projektovou korekci trendu, nikoli o plný fyziologický model.

Trendová úprava `T` je −0,5 U pouze při textovém směru `falling` a rychlosti přísně pod −0,05; +0,5 U při `rising` a rychlosti přísně nad +0,05. Jinak je nula. První poklesová kontrola přijímá více názvů klesajícího směru nebo libovolnou zápornou rychlost; dvě podmínky tudíž nejsou totožné.

Telefon pro CGM počítá rychlost mezi prvním a posledním bodem vybraného zdroje v posledních 25 minutách, s rozdílem času v celých minutách. Pod dvěma body, při nekladném intervalu nebo chybě vrací `stable, 0`. Tato hodnota může znamenat chybějící použitelný trend, nikoli prokázanou stabilitu. Pro ruční měření předává `stable, 0` záměrně a UI uvede, že trend chybí.

## Proč může vyjít nula

Kladný trend sám nesmí vyrobit korekci při glykémii nejvýše na cíli nebo když člen `C + A` vychází nekladně. Nulový stav vznikne při `G <= cíl`, při nekladném zaokrouhleném `C + A`, nebo při nekladném výsledku `V`; malé hodnoty dále sjednocuje pomocná kontrola numerické nuly.

Například pro syntetické `G=10`, cíl 6, ISF 2 a IOB 1 je `C0=2`, `A=−1`. Bez trendu je mezivýsledek 1 U. Při rychlosti −0,06 vyjde pomocné `G30=8,2`, korekce se sníží na 1,1 U a trend odečte dalších 0,5 U: `V=−0,4`, tedy nulový stav. Tento příklad ilustruje pořadí softwarových operací; nepředstavuje individuální návrh dávky.

Teprve kladná větev používá sdílené limity, například zmírnění při nízké glykémii, strop součtu IOB a nové dávky podle TDD a absolutní strop 30 U. Relativní strop podle historického jídla se zde nepoužívá, protože žádné jídlo není předáno. Nedostatek TDD nevytvoří smyšlený TDD; odpověď výslovně upozorní na chybějící podklad. Přesné pořadí sdílených limitů uvádí [dávka](davka.md).

## Výběr CGM proti ručnímu měření

Mobilní brána považuje údaj za čerstvý podle `Duration.inMinutes` v rozsahu 0–15 včetně. Proto tato konkrétní implementace zaokrouhluje časový rozdíl k nule: například 15 minut 30 sekund ještě má hodnotu 15 a mírně budoucí čas pod jednu minutu může mít nulu. Serverová brána se tím nenahrazuje a může vstup odmítnout přísněji.

Jsou-li obě hodnoty čerstvé, rozdíl alespoň 2,0 mmol/l (s tolerancí `1e-9`) nebo ruční hodnota pod 3,9 vyvolá výběr zdroje uživatelem. Není to totéž jako mez rozporu dvou CGM rodin popsaná v [CGM](cgm-a-cas.md). Při menším rozdílu používá tato mobilní větev CGM; při jediném čerstvém zdroji jej použije samostatně.

## Upozornění N1, N2, N3

`upozorneni_korekce` vytváří texty pouze pro konečnou číselnou glykémii přísně nad konečným korekčním cílem. Booleovské hodnoty odmítá jako čísla. Výstupní pořadí je:

| Kód | Podmínka | Význam pro výpočet |
|---|---|---|
| N2 | Konečná rychlost přísně pod −0,03 mmol/l/min | Text o poklesu; samo upozornění dávku nemění. |
| N1 | Poslední nezrušené jídlo bylo před 30–180 minutami včetně | Uvede místní čas jídla; samo nepřidá model vstřebávání. |
| N3 | Konečné IOB alespoň 0,5 U | Ukáže IOB zaokrouhlené na desetinu pravidlem `floor(IOB×10+0.5)/10`. |

Server hledá poslední nesmazané jídlo daného uživatele nejvýše v aktuálním čase. V návrhu k právě zapsanému jídlu může vyloučit jeho klíč, zatímco samostatná korekce jej nemá. Selhání doplnění upozornění se zachytí a odpověď může obsahovat prázdný seznam; prázdný seznam tedy nemusí znamenat prokázanou nepřítomnost všech okolností.

Telefon přidává samostatný text, pokud najde místní záznam léčby hypo v posledních dvou hodinách. Při chybě čtení této evidence text vynechá. Ani tento text sám dávku nepřepočítává.

## Výstup, potvrzení a ověření

Číselný návrh dostává identifikátor, čas vzniku a expiraci po pěti minutách. Odpověď obsahuje stav, rozpad, zdroj ISF, omezení a případné zaokrouhlení „Na pero“. Potvrzení sdílí kontroly s [kalkulačkou](davka.md); nevytváří inzulinový záznam. Mobil po úspěchu přejde do ručního zápisu s jeho vlastní počáteční hodnotou.

Doklad tvoří `korekcni_cast`, `korekce_dose`, `_vyber_korekce`, router a mobilní volající ve [snímku](../zmeny/vydani.md). Sdílené čisté části IOB, poklesové korekce a zaokrouhlení byly ověřeny syntetickými kontrolami pilotu. Navazující dokumentační ověření vykonalo původní korekční službu a SQL/ORM v syntetické RAM SQLite, s výslovně dodanými výsledky výběru ISF a TDD. Úplný síťový průchod, PostgreSQL souběh a klinická vhodnost tím prokázány nejsou.

[Podrobný serverový průchod a 86 kontrol](../technika/bolus-potvrzeni-korekce.md) rozlišují všechny stavy korekce, původní přijetí plánu a pozdější observed_dose. G10 má v dotazu dolní časovou mez, ale nikoli horní; příklad budoucích dávek je nález FIND-D3-601.
