# Aktivní inzulin: model, dávky a parametry

[Rozcestník](../README.md) · [Medicínská příručka](README.md) · [Návrh dávky](davka.md)

ID: CALC-IOB, CALC-IOB-PARAMETRY, CALC-IOB-OKNO. Vlastník: výpočetní služby a mobil. Platnost: [snímek V1](../zmeny/vydani.md). Stav: aktivní exponenciální model; lineární serverová větev je zachovaná konfigurační kompatibilita. Telefon počítá IOB stejnou rovnicí jako server jen ve výchozím exponenciálním modelu; lineární větev má jen server, a když ji správce zapne, telefon a server se mohou lišit. Ověření: zdrojový kód a syntetická numerická kontrola; bez klinické revize.

## Význam a vstupy

IOB je modelový odhad zbytku účinku zaznamenaného rychlého inzulinu, v jednotkách U. Není přímým měřením inzulinu ani předpovědí výsledné glykémie. Chybějící dávka, chybný čas nebo nesprávný typ inzulinu změní výsledek i při bezchybně vypočtené rovnici.

Vstup tvoří dávka v U, čas podání, typ a podtyp inzulinu a parametry křivky. DIA `D` i čas vrcholu `p` jsou v minutách. Uživatelovy parametry jsou časově účinné: server pro výsledek v okamžiku `t` vybírá nastavení platné v `t`, nikoli automaticky nastavení platné při podání každé jednotlivé dávky. Nejstarší známé nastavení podtypu platí i zpětně.

Podtyp se určuje postupně: podtyp uložený u dávky → přiřazení názvu pera → rozpoznání názvu inzulinu → starší rozpoznání Fiaspu → výchozí NovoRapid. Čistá serverová funkce pro neznámý typ `None` předpokládá rychlý inzulin. Bazální a směsný typ se do bolusového IOB nezařazuje. Prostřiky a smazané dávky musí vyřadit volající dotaz; samotná `calculate_iob_at_time` kontrolu `is_prime` ani `is_deleted` neprovádí. Mobilní kalkulátor prostřiky vyřazuje přímo.

## Přesná rovnice

Pro stáří dávky `x` v minutách je zbývající podíl `f(x)=1` při `x≤0` a `f(x)=0` při `x≥D`. Agregátor budoucí dávky (`x<0`) vynechává, přestože samotná matematická funkce pro záporný čas vrací 1.

```text
tau = p * (1 - p/D) / (1 - 2*p/D)
a   = 2*tau/D
S   = 1 / (1 - a + (1+a)*exp(-D/tau))
f(x)= 1 - S*(1-a) * ((x*x/(tau*D*(1-a)) - x/tau - 1)*exp(-x/tau) + 1)
f(x)= max(0, min(1, f(x)))
IOB = sum(dávka_i * f(stáří_i))
```

Server sčítá nezaokrouhlené příspěvky a výsledný součet zaokrouhlí na tři desetinná místa; mobil pro zobrazení na jedno. Počet aktivních dávek na serveru zahrnuje způsobilé dávky s `0≤x<D`. Samotný podíl je bezrozměrný.

Historické označení `_iob_fraction_biexp` a konfigurace `IOB_MODEL=biexponential` zůstávají v kódu. Algebraické jádro odpovídá exponenciální větvi [oref0 v připnuté referenční revizi `88cf032`](https://github.com/openaps/oref0/blob/88cf032aa74ff25f69464a7d9cd601ee3940c0b3/lib/iob/calculate.js#L125-L135), zdroj [L2-35](zdroje.md#l2-35). Upstream této revize deklaruje [MIT](https://raw.githubusercontent.com/openaps/oref0/88cf032aa74ff25f69464a7d9cd601ee3940c0b3/LICENSE.txt). Jde o nově doložený srovnávací bod, nikoli důkaz přesné historicky převzaté revize. Odlišné časové hrany, zaokrouhlení a parametry se nesmějí zaměnit za shodu celé pipeline. Připnutí ani licence nedokládají klinickou vhodnost GlucoBite.

## Parametry a jejich dostupnost

| Podtyp | Šablona pro nový účet: DIA / vrchol, min | Zachované parametry migrovaného účtu a nenahraný mobilní fallback, min |
|---|---:|---:|
| Fiasp | 360 / 55 | 240 / 55 |
| Lyumjev | 360 / 55 | 240 / 50 |
| NovoRapid | 360 / 75 | 300 / 75 |
| Humalog | 360 / 75 | 270 / 65 |
| Apidra | 360 / 75 | 255 / 60 |
| Jiný rychlý | 360 / 75 | 300 / 75 |

Jde o implementované šablony a zachování historie, ne univerzální léčebné doporučení. Uživatel může mít individuálně změněné hodnoty. Server bez řádku nastavení používá nejnovější šablonu a zapíše varování. Čistá výpočetní funkce bez předaných parametrů zachovává starou tabulku. Mobil bez kdykoli načtených parametrů používá starou tabulku a viditelně označuje, že parametry nejsou načtené; tento stav nelze vydávat za potvrzenou shodu se serverem nového účtu.

Validace DIA: 240–540 min v kroku 15 min. Vrchol: Fiasp/Lyumjev 35–100 min, ostatní 50–120 min, krok 5 min. Navíc `peak≤DIA/2−5`; při polovině DIA by rovnice dělila nulou. Platná DIA pod 300 min se uloží s varováním. Chyby mají samostatné kódy, například `dia_krok`, `peak_mimo_meze`, `peak_nad_polovinou_dia`.

Mobilní služba kontroluje ID vlastníka cache a obnovuje nastavení po přihlášení, při návratu do popředí nejdříve po minutě a podle potřeby při stáří alespoň hodinu. Samotné načtení cache neodmítá staré hodnoty. Změna účtu resetuje paměť, ale kontroly identity nepokrývají celý asynchronní zápis a načítání cache; řízené ověření doložilo možnost přenosu staré tabulky přes tuto mezeru. Přesné podmínky a rozdíl mezi pamětí a úspěšným uložením popisuje [mobilní implementace](../technika/iob-mobil.md).

Mobilní grafy detailu a výskytu jídla používají pro své historické body **současnou** mobilní tabulku a současnou délku okna dávek. Historický výběr serveru tím není napodoben: po změně parametrů mohou výsledky pro stejné datum vyjít jinak. Numerická shoda při stejných vstupech neprokazuje shodu těchto časových kontextů.

## Časová osa a zapůsobený inzulin

Serverová časová osa má pětiminutový krok. Přepočet nabírá i dávky před začátkem požadovaného období, podle nejdelší relevantní DIA včetně historie parametrů. Horní hranice nesmí přesáhnout současnost. Záznamy dávky se vybírají pro daného uživatele, nesmazané a bez prostřiků. Přepočet při nových dávkách je omezen oknem nejvýše 90 dní zpět.

`insulin_acted_in_window` vrací pro interval `[start,end]`:

```text
zapůsobilo = max(0, round(IOB(start) + dávky v (start,end] - IOB(end), 3))
```

Pro oba konce použije jednu tabulku parametrů platnou v `start`, aby odčítal tutéž křivku. Dávka přesně na začátku je už v `IOB(start)`, proto se znovu nepřičítá. Funkce sama navíc vyřazuje prostřiky. Tento výstup se používá při odhadu ISF; není zaměnitelný se součtem podaných dávek v okně.

## Příklady a meze ověření

Syntetický příklad: dvě jednotky v čase výpočtu mají IOB 2 U; dávka přesně na konci DIA má IOB 0 U. Dávka v budoucnosti není součástí součtu. U více dávek se příspěvky nejprve sečtou a až potom zaokrouhlí.

Numerické ověření porovnalo uzavřený vzorec s nezávislou Simpsonovou integrací normalizované aktivity `x*(1-x/D)*exp(-x/tau)` pro osm dvojic parametrů a osm časů. Tolerance podílu byla `1e-9`. Samostatně byly kontrolovány časové hranice, typy, součet dávek, validace parametrů a rozhodnutí o nejistém IOB. Úspěch této kontroly neprokazuje úplnost vstupních dávek, klinickou výkonnost ani aktuální chod telefonu.

Implementace: `backend/services/iob_service.py`, `iob_parametry.py`, `causal_iob.py`; `mobile/lib/utils/iob_calculator.dart`, `iob_parametry.dart`; `IobParametryService`; serverové routery a DAOs vybírající dávky. Viz také [API kalkulačky](../api/kalkulacka.md) a [zdroje a rozsah tvrzení](zdroje.md).

Úplný mechanismus výběru podle času, odvolání, fallbacku, zápisu a auditu popisuje [technická kapitola parametrů](../technika/iob-parametry.md). Zde uvedený fallback účtu bez historie se liší od okraje, kdy má všech šest podtypů pouze odvolané historické záznamy.

[Analýza náběhu nanečisto](../technika/iob-nabeh.md) používá stejnou IOB frakci pro porovnání tvaru poklesu po korekcích. Hledá vrchol při pevné DIA, ukládá samostatný odhad a žádné parametry dávky nebo IOB neupravuje.

Úplná [technická kapitola IOB a časové osy](../technika/iob-timeline.md) rozlišuje filtrované dávky od připojeného CGM, popisuje kotvu a omezení párování při duplicitních časech. Přírůstkový limit 90 dnů se po konečném zaokrouhlení může rozšířit o necelých 5 minut.

Klasifikaci vstupní dávky před výpočtem popisuje [pravidlo prostřiku](prostriky.md). Její chyba změní složení součtu i při správné rovnici IOB.

[Výběr dávek v bolusové službě](../technika/bolus-omezeni-iob.md) dokládá vlastní účet, časové meze, filtr prostřiků/smazání, rozdíl celkového a přiřazeného IOB a práh zobrazení detailu. Malý zbytek vynechaný v seznamu není automaticky vynechaný ze součtu.
