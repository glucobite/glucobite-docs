# Rozpad historické dávky a výpočty nanečisto

[Medicínská příručka](README.md) · [Aktivní návrh dávky](davka.md) · [Protokol jídla](../technika/protokol-jidla.md) · [Reference všech pomocníků](../reference/backend/rozpad-historie.md)

Tato kapitola pokrývá `CALC-MEAL-SPLIT`, `CALC-HISTORY-SHADOW` a `CALC-BPLUS-SHADOW`. První výpočet ukládá do protokolu rozklad skutečné první dávky. Další dva z něj nebo ze snímků návrhů vytvářejí srovnávací údaje nanečisto. **Současný návrh dávky ani jeho předvyplněnou hodnotu tyto srovnávací údaje nepřepisují.**

Server ukládá nový historický základ do `midi_avg_new` a posílá jej v `breakdown.historie_novy_zaklad`. Současný mobil pole načte, ale zkušební řádek na kartě nezobrazuje. B+ se ukládá do `davka_bplus` a doprovodných sloupců pro pozdější porovnání. Přítomnost uloženého čísla není důkazem aktivace jiného dávkování.

Jde o matematický popis vlastních pravidel programu. Rozklad nedokazuje, kolik jednotek v těle skutečně působilo na jídlo a kolik na korekci. Syntetické ověření není klinickou validací této atribuce.

## Proč se dávka rozkládá

Celá první dávka k jídlu může zahrnovat korekci výchozí glykémie, odečet již aktivního inzulinu a úpravu podle trendu. Průměr takových celých dávek proto nemusí představovat samostatnou složku na jídlo. GlucoBite pro srovnání rekonstruuje tuto složku a uchovává původ výpočtu.

Vstupem je **skutečně zaznamenaná vlastní první dávka**, kterou vybere builder protokolu. Volba první dávky a její vazby je popsána v [technickém průchodu](../technika/protokol-jidla.md). Čistý pomocník `rozpad_davky` sám nevyhledává jídlo, neověřuje vlastnictví ani nevybírá z více dávek.

Množství a jednotlivé části se vyjadřují v U, glykémie a cíl v mmol/l, ISF v mmol/l na U, rychlost trendu v mmol/l/min. Vnitřní převod odmítá `None`, boolean, nečíselný text a nekonečná čísla. U skutečné dávky takový vstup vyvolá `ValueError`. Samotný pomocník ale nevynucuje kladnou dávku; její platnost musí zajistit příjem a volající vrstva.

## Rozpad podle snímku návrhu

Pokud existuje použitelný navázaný `BolusSuggestion`, použijí se uložené komponenty tohoto návrhu. Nečtou se namísto nich aktuální hodnoty profilu:

```text
K = correction_dose
T = trend_adjustment
I = −iob_adjustment
J = skutečná_dávka − K − T + I
```

`J` je rekonstruovaná část na jídlo, `K` korekční část, `T` trendová úprava. `I` se ukládá se znaménkem odpovídajícím tomu, o kolik odečet IOB původní dávku zmenšil. Běžné `iob_adjustment` je záporné, takže uložené `iob_part_u` vychází kladně. Pomocník sám další kontrolou znaménka neopravuje nestandardní historický snímek.

Chybějící nebo neplatná jednotlivá komponenta se nahradí nulou. ISF a cíl se uchovají z `isf_used` a `target_used`, mohou však zůstat prázdné. Výsledek má `split_source='navrh'`.

Rozdíl mezi návrhem a skutečně zapsanou dávkou se celý projeví v `J`. Například skutečných 5 U, korekce 1,2 U, nulový trend a původní odečet IOB −1 U dávají `J = 5 − 1,2 + 1 = 4,8 U`. Změna při zaokrouhlení na pero se zde nerozděluje poměrně mezi komponenty.

Snímek s konečným `suggested_dose≤0` se pro rozpad považuje za nepoužitelný a přejde se na dopočet. Je-li `suggested_dose` v mapě úplně nepřítomné nebo nečíselné, samotná tato podmínka snímek nevyřadí. To je rozdíl mezi starým neúplným snímkem a doloženým nulovým návrhem.

## Rozpad bez použitelného snímku

Při známé CGM, kladném ISF a známém cíli:

```text
K = (CGM_před_jídlem − cíl) / ISF
I = IOB_před_jídlem, při chybějící hodnotě 0
J = skutečná_dávka − K − T + I
```

Korekce může být záporná. Tento dopočet sám neuplatňuje všechny ochrany a rozhodovací větve původního živého návrhu; rekonstruuje uvedenou rovnici z dostupného kontextu.

| Podklady | Korekce | `split_source` |
|---|---:|---|
| CGM, kladný ISF a cíl existují | Výše uvedený podíl | `dopocet` |
| CGM chybí nebo není konečná | 0 | `dopocet_bez_cgm` |
| CGM existuje, ale ISF nebo cíl nejsou použitelné | 0 | `dopocet_bez_isf` |

Trendová komponenta vyžaduje současně odpovídající slovní stav a rychlost: `falling` a rychlost striktně pod −0,05 dávají −0,5 U; `rising` a rychlost striktně nad +0,05 dávají +0,5 U. Jinak je nulová. Rovnost na prahu úpravu nespustí. Tento krok může proběhnout i ve větvi bez `cgm_before`, pokud volající trendové údaje dodal.

Příklad: dávka 2,5 U, CGM 5,0, cíl 5,5, ISF 1 a IOB 1 U, bez trendové úpravy. Korekce je −0,5 U a rekonstruovaná část na jídlo `2,5 − (−0,5) + 1 = 4 U`.

Čtyři části se zaokrouhlují samostatně na dvě desetinná místa, ISF na tři a cíl na dvě. Výpočet částí před tímto výstupním zaokrouhlením používá dostupnou plnou přesnost. Záporné `J` se v rozpadovém záznamu ponechá; vyřazení pro další základ je samostatný krok.

## Nový základ historie nanečisto

`novy_zaklad_nanecisto` dostává protokoly již vybrané kalkulačkou. Sám nefiltruje úspěch, účet, sdílení, stáří ani skupinu IOB. V současném volání jde o stejný soubor protokolů, ze kterého kalkulačka čerpá vlastní historické první dávky. Podmínky výběru popisuje [aktivní návrh](davka.md).

Pro každý protokol vezme konečné `meal_part_u`. Chybějící, nečíselná nebo nekonečná část zvyšuje `bez_rozpadu` a nevstoupí do seznamu. Absolutní porci čte z první akce typu `meal`; pokud je tato akce neplatná, nehledá další platnější jídelní akci.

```text
reference = kladná konečná katalogová porce, jinak 1
část_za_referenční_porci = meal_part_u × reference / porce_protokolu
```

Bez platné kladné porce protokolu se část ponechá beze změny. Pokud chybí katalogová reference, ale protokol porci má, stále se použije reference 1 a dělí se touto porčí. Není to ve všech chybějících kontextech automatické „ponech celé číslo“.

Z takto přepočtených konečných částí se nejprve vypočte medián **včetně nulových a záporných částí**. Potom se ponechají jen hodnoty:

```text
část > 0 a část ≤ 3 × původní_medián
```

Práh je inkluzivní. Nový základ je medián ponechaných částí, zaokrouhlený na dvě desetinná místa. Nejde o opakované odstraňování odlehlých hodnot až do ustálení. Pokud původní medián vyjde nekladný, mohou být vyřazeny i všechny kladné části.

Příklady:

| Přepočtené části, U | Výsledek |
|---|---|
| −1, 4, 4, 5, 40 | První medián 4; odstraní −1 a 40; nový základ 4, počet 3 |
| 1, 2, 6 | Mez 6 je zahrnuta; nový základ 2, počet 3 |
| 1, 2, 6,01 | Poslední hodnota je nad mezí; nový základ 1,5, počet 2 |
| −1, 0, 4 | První medián 0; nezůstane žádná hodnota |

Při úplné absenci konečných částí vrací celý helper `None`. Pokud části existovaly, ale všechny byly vyřazeny, vrací mapu s `zaklad_u=None`, `pocet=0` a počty vyřazených/chybějících. Samotný helper nevyžaduje tři vzorky; může vypočítat medián jediného vzorku. To neaktivuje použití pro dávkování.

Kalkulačka doplní `davka_jidlo_u = round(zaklad_u × portion_multiplier, 1)` a `nanecisto=True`. Výjimku při tomto srovnávacím výpočtu zachytí a ponechá nový základ prázdný. Aktivní historický průměr `midi_avg` se počítá odděleně z celých normalizovaných prvních dávek.

## B+: odkud pochází jídelní část IOB

B+ nepřebírá `meal_part_u` z protokolu. Použije snímek návrhu, který je navázán na každou dřívější dávku:

```text
J_snímek = max(0, suggested_dose − correction_dose − trend_adjustment − iob_adjustment)
podíl_jídla = J_snímek / (J_snímek + max(0, correction_dose))
IOB_jídlo = součet(zbytek_dávky_U × podíl_jídla)
```

Pokud chybí použitelné `suggested_dose`, je nekladné nebo vyjde nekladný jmenovatel, podíl je nula. Horní mez podílu je jedna. Chybějící jednotlivé komponenty jsou nulové; chybějící korekce/trend/odečet při kladném návrhu tedy může dát podíl jedna. Negativní korekce se do jmenovatele nepřidává.

Do součtu nepřispěje dávka bez ID návrhu, bez nalezeného snímku, s `pizza_label='ano'` ani s nekladným či neplatným zbytkem. Označení `ne` tuto konkrétní větev nevylučuje. Čistý součtový pomocník sám nekontroluje `meal_event_id`; očekává, že dávky patřící k jídlům předala volající vrstva. Není samostatnou autoritou pro párování dávky s jídlem.

Snímek s návrhem 5 U, korekcí 1 U a nulovým trendem/IOB má jídelní podíl 4/5. Zbytky dvou takových dávek 2 U a 1 U přispějí celkem 2,4 U do srovnávacího `IOB_jídlo`.

Serverový wrapper `_bplus_nanecisto` načítá snímky pouze pro účet volajícího a před výpočtem odfiltruje dávky k právě počítanému jídlu. S klientským klíčem hledá totožnost konkrétní jídelní události. Bez klíče používá shodu katalogového jídla ve snímku jako konzervativnější náhradu. Pokud klient klíč pošle, ale odpovídající událost se nenajde, tato větev se sama nepřepne na katalogovou náhradu.

## B+: alternativní odečet nanečisto

Pro konečné nezáporné celkové IOB se jídelní složka omezí na interval od nuly do celkového IOB:

```text
I_j = max(0, min(IOB_jídlo, IOB_celkem))
I_k = IOB_celkem − I_j
odečet_B+ = −round(I_k + min(I_j, max(0, korekce − I_k)), 1)
odečet_B+ = max(odečet_B+, −round(IOB_celkem, 1))
```

Korekční složka se odečte celá. Jídelní složka může snížit pouze zbývající kladnou korekci. Poslední `max` chrání před větším odečtem než v současné větvi včetně rozdílů plovoucího zaokrouhlení. Bez jídelní složky je výsledek přesně `−round(IOB_celkem, 1)`.

Například při celkovém IOB 4 U, z toho jídelním 3 U, je korekční IOB 1 U. Pro korekci 0 vyjde odečet −1 U, pro korekci 2 odečet −2 U a pro korekci 8 odečet −4 U. Jsou to porovnání algoritmu, nikoli doporučení změnit dávku.

Wrapper přičte stejný vybraný jídelní základ a trend, použije sdílené ochrany včetně relativního/absolutního stropu a stropu IOB. Nulový nebo záporný alternativní výsledek sjednotí na nulu. Uloží alternativní dávku a použité dvě složky IOB. Vyšší vrstva výjimku zachytí a uloží prázdný alternativní výpočet. Skutečné `suggested_dose` zůstává výsledkem hlavní větve.

## Úložiště a ověření

Sloupce vznikají migrací 0098 jako nullable bez výchozí hodnoty a bez automatického doplnění staré historie. Prázdný sloupec může znamenat dosud nepřestavěnou historii, chybějící podklady nebo chybu výpočtu; není automaticky nula. Samotná migrace nedokládá vykonanou přestavbu ani nasazení.

Všech deset čistých pomocníků má 79 prošlých syntetických kontrol. Zahrnují ručně odvozené příklady, chybějící údaje, nulový návrh, znaménka, porce, obě meze odlehlosti a kontrolu invariantů B+ nad 324 kombinacemi. Těchto 324 kombinací je jeden souhrnný kontrolní případ. Volající úseky kalkulačky, migrace a aktuální mobilní chování byly čteny; nový telefonní ani databázový průchod při tvorbě dokumentace neproběhl. [Platnost a manifest](../zmeny/vydani.md).

## Doplnění starší historie

[Provozní skript doplnění rozpadu](../provoz/doplneni-rozpadu.md) používá stejný výpočet nad existujícími protokoly. Návod rozlišuje režim nanečisto, skutečný zápis a pokračování po chybě jednotlivého protokolu. Souhrn nového mediánu má zvláštní omezení, když chybí rozpad u všech vybraných podání; nulový sloupec „bez rozpadu“ v tomto případě nedokládá úplnost.


## Vyhodnocení uložených srovnání

[Dotazy 8/8b a10/10b](../provoz/diagnostika-historie.md) porovnávají původní měření s citlivostní variantou po opravě párování. Výklad rozlišuje čas jídla, návrhu, dávky a zápisu. Pozorované výsledky původní dávky nedokládají účinek dávky vypočtené pouze nanečisto.

[Serverová orchestrace B+](../technika/bolus-omezeni-iob.md) doplňuje výklad o podklady ContextVar, tenantové SQL, vnořenou transakci, prázdné versus neznámé dávky, výběr stejného jídla a následné guardy. Původní wrapper i sdílená matematika byly vykonány v novém vymezeném dokumentačním ověření nad RAM SQLite; aktivní návrh tím nebyl přepnut.
