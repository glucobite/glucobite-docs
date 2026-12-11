# Epizody, zotavení a frekvence v datech reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Epizodové jádro](../medicina/epizody.md) · [Blokové přehledy](report-numerika-a-bloky.md) · [Reference 11 definic](../reference/backend/report-epizody-zotaveni-frekvence.md)

**TECH-REPORT-EPISODE-ADAPTERS.** Společné jádro rozpoznává epizody z dostupných CGM dat; report z nich vytváří seznamy, příznaky a souhrny. Záznam epizody není potvrzení symptomů ani automaticky příhoda vyžadující pomoc jiné osoby. Tato kapitola popisuje převody a návaznosti, nikoli pokyny k léčbě.

## Jeden základ, několik různých výstupů

```mermaid
flowchart TD
    A[Vybraná CGM řada] --> B[Seřazení a očištění pro epizodové jádro]
    B --> C[Epizody pod 3,9]
    B --> D[Samostatné události pod 3,0]
    C --> E[Reportový seznam včetně místního času]
    E --> F[Zotavení od začátku do potvrzeného návratu]
    F --> G[Průměr, maximum a rozložení]
    E --> H[Počty a denní příznaky]
    D --> H
    H --> I[Přepočet na týden měření s minimem dat]
    E --> J[Starší kompatibilní zotavení od nadiru]
    J --> K[Datová pole, odlišná definice]
```

Počet obecných hypo epizod, počet obecných epizod obsahujících úroveň 2 a počet samostatných událostí pod 3,0 mohou být různá čísla. Jedna delší epizoda pod 3,9 může obsahovat dva oddělené úseky splňující L2. Současný report používá pro souhrnný počet L2 samostatný seznam událostí, takže se tento případ počítá jako dvě L2 události, i když obecná tabulka ukáže jednu rodičovskou epizodu s označením L2.

## Co přidává převod do reportu

`detect_hypo_events` nechá společný helper vytvořit stabilně seřazenou řadu bez chybějícího času a hodnoty. Z ní přebírá epizody `epizody_hypo`. Výchozí hranice je 3,9 mmol/L; programové volání ji může předat jinou. Parametr min_dur zůstal v signatuře kvůli kompatibilitě, ale samotné trvání dnes neřídí. Určuje ho [společné epizodové jádro](../medicina/epizody.md), včetně časových vah, potvrzování návratu a výpadků přísně nad 16 minut.

| Reportové pole | Význam |
|---|---|
| start, end | ISO časy začátku a posledního zahrnutého bodu epizody. end není samo potvrzený okamžik zotavení. |
| start_local, start_date_local, hour | Místní zobrazení začátku v zóně reportu. |
| duration_min | Zaokrouhlené vážené trvání jádra v celých minutách; nemusí být end−start. |
| nadir | Minimum zahrnutých hodnot v mmol/L, na dvě místa. |
| level, prodlouzena | Převzaté algoritmické klasifikace. |
| nocturnal, pozdni_vecer | Časový blok začátku; noční a pozdně večerní okno jsou oddělené. |
| pres_pulnoc | Konec spadá do pozdějšího místního data. Událost nadále patří k začátku. |
| konec_pozorovan | Data doložila návrat podle jádra. |
| ongoing_at_data_end | Převzatý zvláštní příznak konce dat v epizodě; není totéž co každé nepozorované ukončení. |
| rate_of_fall, fall_type | Dostupný sklon před začátkem a jeho implementační třída. |
| zotaveni_min | Současná doba od začátku epizody do začátku potvrzeného návratu, nebo None. |

Při ukončení mezerou může být konec_pozorovan=False a současně ongoing_at_data_end=False. Tyto údaje se nemají sloučit do jediného tvrzení „stále probíhá“. Také samostatný izolovaný bod může díky krajní časové podpoře splnit nízkoúrovňovou 15minutovou bránu; seznam epizod sám neověřuje dostatek dat.

`detect_hypo_events_uroven2` obdobně převádí vlastní události pod 3,0. Nese čas, trvání, minimum, příznaky konce a denního okna, ale nepřidává rychlost poklesu ani zotavení. Indexy obou převodů patří k očištěné seřazené řadě, nikoli k původnímu pořadí databázové odpovědi.

## Jak vzniká rychlost poklesu před epizodou

Převod vybere před začátkem nejvýše čtyři poslední hodnoty na nebo nad předanou hranicí. Teprve z tohoto výběru ponechá body nejvýše 20 minut před začátkem. Může tedy zůstat méně než čtyři či vůbec žádný bod.

- Dva body se změří přímým rozdílem hodnot děleným jejich odstupem v minutách.
- Alespoň tři body se předají SciPy Savitzky-Golay s oknem 3 a stupněm 2; sklon se potom bere z posledních dvou výsledků a posledního časového odstupu.
- Při menším počtu nebo nekladném odstupu dvou použitých časů zůstane rychlost i třída neznámá.

Sklon je v mmol/L/min. Původní nezaokrouhlená hodnota nejprve vybere třídu rapid při ≤−0,100, jinak moderate při ≤−0,055, jinak slow. Do rate_of_fall se zapíše sklon na tři desetinná místa. Zobrazené zaokrouhlení proto není novým vstupem pro třídu. Tento výpočet nebere budoucí průběh a nevydává predikci nebo návrh léčby.

V dostupném prostředí této dokumentace nebyla SciPy. Větev se třemi a více vhodnými předchozími body byla zkontrolovaná ve zdroji, **nebyla runtime ověřená** a nebyla nahrazená funkcí předstírající úspěch. Spuštěné příklady použily pouze větve, které tuto závislost nepotřebují. To nevypovídá o přítomnosti knihovny v nasazeném backendu.

## Současné zotavení má konkrétní začátek i konec

`zotaveni_min_b206` nejprve vyžaduje pozorovaný konec. Potom ve stejné očištěné řadě vezme **první řádek po posledním bodu epizody** podle i_do+1 a odečte čas začátku. Výsledek zaokrouhlí na celé minuty. Jádro již ověřilo, že návrat trval dostatečně dlouho; souhrn neměří až do posledního bodu, kterým se tato podmínka potvrdila.

Příklad: epizoda začíná v minutě 0, poslední nízký bod je v 10, návratové body jsou v 15, 20 a 25. Po doloženém návratu je zotaveni_min=15. Není to 25 minut do posledního potvrzujícího bodu a nezačíná to až v nejnižší glykémii. Vážené duration_min epizody může být zároveň jiná délka.

Bez pozorovaného konce nebo bez navazujícího řádku vrací None. Nepočítá z konce dostupných dat příznivé krátké zotavení a nepoužívá nulu jako výplň. Správnost indexu ale sám neověřuje: nesmí dostat jiný či přeuspořádaný seznam než ten, ze kterého epizoda vznikla.

### Průměr, maximum a pásma

`statistika_zotaveni_d1` používá pouze nechybějící zotaveni_min a označí výsledek zotaveni_definice=b206. Průměr má jedno desetinné místo, maximum původní přesnost vstupní hodnoty. Bez známých hodnot jsou oba None. Neznámé epizody do průměru nevstupují; známá nula by naopak do jmenovatele vstoupila.

| Pole rozložení | Pravidlo |
|---|---|
| 0_15 | Známá hodnota nejvýše 15 min. |
| 16_30 | Známá hodnota nad 15 a nejvýše 30. |
| 31_60 | Nad 30 a nejvýše 60. |
| nad_60 | Nad 60. |
| s_koncem | Počet všech známých zotaveni_min. |
| bez_konce | Hodnota chybí a konec_pozorovan je výslovně False. |
| nezname | Hodnota chybí a není výslovné False, například starší neúplný payload. |

Číselná hodnota má v helperu přednost před příznakem. Rozporuplný ručně vytvořený slovník se proto nepovažuje za nezávisle ověřenou epizodu; funkce není validátorem cizích dat. Běžný producent předává konzistentní strukturu. Do pásem se vejde i zadaná desetinná hodnota 15,1, přestože aktivní zotavení je již celočíselně zaokrouhlené.

Kompatibilní slow_recoveries nad 45 minut zůstává v datech. Současný souhrnný report je nepoužívá jako hodnocení zotavení. HTML navíc u starého souhrnu bez značky b206 nepřebírá průměr staré definice: přepočítá jej z nynějších polí příhod a chybějící konce uvádí zvlášť.

## Starší zotavení od nadiru je jiné pole

`_add_recovery_times` stále mění seznam reportových událostí na místě, ale vyplňuje **recovery_time_min**, recovery_unknown_gap a nadir_offset_min. Zotaveni_min nepřepisuje a současný průměr ho z těchto starých polí nenahrazuje.

Pro každou událost inicializuje stará pole i tehdy, když nejsou měření. V okně od start do start+duration_min+10 minut, oba kraje včetně, hledá mezi hodnotami pod 3,9 nejnižší bod. Při shodě vyhraje první ve stabilně seřazeném pořadí. Od nadiru potom hledá dvě po sobě jdoucí hodnoty alespoň 4,0 a měří až k **druhé** z nich. Všechny body stejného času jako nadir přeskočí. Dopředné hledání není znovu ohraničeno původním koncem epizody.

Mezera mezi sousedními body přísně nad 20 minut hledání ukončí s neznámým výsledkem a recovery_unknown_gap=True. Rovnost 20 je dovolená. Pokud druhý návrat chybí z jiného důvodu, recovery_time_min může být None a příznak mezery zároveň False. Neznámý čas se nemá zaměnit za potvrzené zotavení.

Ve výše uvedeném příkladu nízkých bodů 0, 5 a 10 s návraty 15, 20 a 25 vyšlo současné zotavení 15 min a staré zotavení od prvního nadiru 20 min. Obě čísla mohou být současně v datech; liší se definicí, nikoli automaticky chybou jednotky. Samostatná pole staré metriky slouží kompatibilitě API a nesmějí být bez uvedení definice porovnávaná s aktuálním souhrnem.

## Frekvence je za týden měření, nikoli vždy za kalendářní týden

Pro zvolený počet dnů d a časové pokrytí p procent se počítá:

- změřené týdny `w=(d×p/100)/7`, pokud d>0, jinak 0;
- změřené hodiny `h=168×w`;
- frekvence `počet událostí/w`, zvlášť pro všechny hypo epizody a samostatné L2.

Aby se frekvence uvedla, musí existovat kladný změřený čas, **alespoň 72 hodin měření a alespoň 20 % pokrytí**. Pod kteroukoli mezí se vrací None a malo_dat=True. Rovnosti projdou. Tyto minimální hodnoty jsou doložená implementační pravidla GlucoBite; nejsou zde vydávány za konsenzuální cíle počtu událostí týdně.

Při pokrytí pod 70 % je orientacni=True. To je další nezávislý příznak: může být současně malo_dat=True a žádná vypočtená frekvence. Známý počet nula při dostatečném podkladu naproti tomu dává skutečnou frekvenci 0,0.

Příklad: tři dny se 100% pokrytím představují 72 hodin a 3/7 týdne měření. Jedna hypo epizoda dává 2,3 za týden měření. Dvě samostatné L2 události dávají 4,7. U patnácti dnů s 20% pokrytím vyjde stejný změřený čas, frekvence se může uvést, ale zůstane orientační.

Brány a podíly se vyhodnocují z nezaokrouhlených mezihodnot. Výstup measured_hours má jedno místo, measured_weeks dvě a frekvence jedno. Tak může zaokrouhlený popisek 72,0 h stále doprovázet malo_dat=True, jestliže původní čas byl těsně pod 72; podobně coverage_pct=70,0 může být orientační při původním pokrytí těsně pod 70. Výstupní příznaky se nemají z těchto zaokrouhlených popisků zpětně přepočítávat.

HTML pro starší payload umí minimum dopočítat ze známých změřených hodin nebo týdnů. Při aktuálním přítomném malo_dat přebírá tento příznak; pod minimem vypíše důvod a obě frekvence skryje. Přítomnost prázdného či staršího pole neznamená automaticky známou nulu.

## Denní karta má tři oddělené příznaky

`_denni_karta_hypo` dostane už vybrané příhody dne a jeho glykémie. `has_hypo` znamená alespoň jednu epizodu začínající v tomto dni; has_severe_hypo znamená některou s číselným level==2. Tento historicky pojmenovaný klíč znamená algoritmickou L2, nikoli potvrzenou klinickou závažnost vyžadující pomoc druhé osoby.

Pokud není epizoda, ale existuje hodnota pod 3,9, vznikne low_without_episode=True. Den tak nemusí krátký nízký úsek zamlčet a současně ho nemá označit za rozpoznanou epizodu jen podle jediného nevyhovujícího čísla. Při přítomné epizodě se tento zvláštní příznak krátkého úseku nezapíná. Přiřazení přes půlnoc dělá okolní builder podle začátku, nikoli tento helper.

## Rozsah ověření

11 nových definic má jednotlivé významové karty a 64 nových syntetických případů. Běžela původní reportová AST těla nad původním celým čistým epizodovým jádrem a skutečnými časovými vahami. Ověřené jsou převody, řazení, místní příznaky, rozdíl rodičovských a L2 událostí, známý/nezjištěný konec, obě definice zotavení, pásma, souhrny, denní karta i hraniční frekvence.

Větev SciPy se třemi a více vhodnými předchozími body nebyla vykonaná. Výslovný blokující nosič by při jejím náhodném použití ukončil zkoušku; nestalo se to. Nedošlo k instalaci knihovny ani úpravě aplikace. Staré karty jádra, vah a denních oken jsou závislosti, ne nové karty této kapitoly. Celý report, endpointy, CPU executor, souběh, cache, HTML/PDF, prohlížeč, telefon, skutečná data, síť, nasazení ani klinická revize nově ověřené nejsou. [Důkaz a hranice](../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).
