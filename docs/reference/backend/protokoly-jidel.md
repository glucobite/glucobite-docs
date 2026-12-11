# Protokoly jídel a deklarace druhého vzestupu: úplná reference

[Reference](../README.md) · [Výklad a souvislosti](../../technika/protokol-jidla.md)

Vlastník: serverové protokoly a historie jídel. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

182 kontrol vykonalo původní aritmetiku, stavové helpery a vybrané úplné průchody builderu, hodnotitele, fronty a detektoru. SQLAlchemy dotazy se sestavovaly nad minimálními modely; výsledkové řádky, transakce, zámky a okolní CGM/IOB/rozpadové služby byly výslovné náhrady. Neprovedl se SQL příkaz ani klinický či telefonní průchod. Vybrané pizza helpery mají navíc předchozí RAM SQL důkazy v dokumentačním ověření inzulinu.


## `backend/services/meal_protocol_service.py` — celý modul


<a id="symbol-5f532eb242abb2d8"></a>

### `davky_k_jidlu`

Identita `SYMBOL-5f532eb242abb2d8`.

```python
davky_k_jidlu(protokol) -> list[float]
```

Z actions protokolu vybere množství bolusů výslovně označených this_meal, v původním pořadí.

**Účinky, chyby a čas:** Čisté; chybějící akce znamenají prázdný seznam, chybějící množství nulu. Prostřik zde sám znovu nefiltruje, spoléhá na builder.

**Návaznosti a ověření:** Historie první dávky a počet úspěšných podání; žádný časový fallback na nepřiřazený bolus. Původní helper vykonán.


<a id="symbol-a313ec418b1e5623"></a>

### `je_druha_davka_pizzy`

Identita `SYMBOL-a313ec418b1e5623`.

```python
je_druha_davka_pizzy(akce) -> bool
```

Rozpozná bolus striktně po 30 min, který není other_meal ani prostřik.

**Účinky, chyby a čas:** Čisté; nevyžaduje první dávku a ignoruje pizza_label.

**Návaznosti a ověření:** Používá se pro výjimku z potlačení rušivé CGM křivky. Současné dávkové vzorky vybírá přísnější druhe_davky_pizzy; oba významy nejsou zaměnitelné.


<a id="symbol-563dc94dad63a751"></a>

### `muze_patrit_k_jidlu`

Identita `SYMBOL-563dc94dad63a751`.

```python
muze_patrit_k_jidlu(akce) -> bool
```

Ověří typ bolus, nepřítomnost other_meal a prostřiku.

**Účinky, chyby a čas:** Čistý predikát bez časového omezení; připouští vlastní, nepřiřazené i staré neoznačené akce.

**Návaznosti a ověření:** Společná způsobilost první a dalších dávek; množství zde nevaliduje.


<a id="symbol-dc811db81a48efc8"></a>

### `prvni_davka_jidla`

Identita `SYMBOL-dc811db81a48efc8`.

```python
prvni_davka_jidla(actions) -> int | None
```

Vrátí index nejdřívější způsobilé akce v inkluzivním okně −30 až +360 minut, jinak None.

**Účinky, chyby a čas:** Čisté; při stejném nejnižším čase ponechá první index. Vstupní akce nemusí být seřazené.

**Návaznosti a ověření:** Jediný pozdní bolus v +47 min je první, nikoli druhá dávka. Pravidlo nezávisí na labelu ano/ne.


<a id="symbol-a819217035777df2"></a>

### `druhe_davky_pizzy`

Identita `SYMBOL-a819217035777df2`.

```python
druhe_davky_pizzy(actions) -> list[dict]
```

Po nalezení první dávky vrátí ostatní způsobilé bolusy po 30 min, kromě pizza_label ne.

**Účinky, chyby a čas:** Čisté, zachová vstupní pořadí, sám další horní časovou mez neuplatňuje.

**Návaznosti a ověření:** Detektor velikosti/četnosti a otázka k dávce. Běžné builderové akce končí +240 min, širší helperové okno samo tento vstup nerozšíří.


<a id="symbol-8387b59a5be25eb4"></a>

### `pizza_dotaz_pro_davku`

Identita `SYMBOL-8387b59a5be25eb4`.

```python
pizza_dotaz_pro_davku(actions, offset_davky: float) -> bool
```

Pro offset nejvýše 360 min zjistí, zda je akce s tato_davka mezi druhými dávkami a má label None.

**Účinky, chyby a čas:** Čisté; chybějící offset nebo vyšší hodnota vrátí False. Identitu konkrétní akce zde nese značka, ne její číselné porovnání s offsetem argumentu.

**Návaznosti a ověření:** Předstupeň otázky v přehledu; celý původní helper vykonán již v dokumentačním ověření inzulinu.


<a id="symbol-452355e4ecde5c42"></a>

### `pizza_dotaz_k_davce`

Identita `SYMBOL-452355e4ecde5c42`.

```python
pizza_dotaz_k_davce(db: AsyncSession, user_id: int, dose) -> dict | None
```

Pro neoznačenou rychlou nesmazanou dávku bez prostřiku prochází vlastní jídla od dávky minus 6 h do minus 30 min, nejnovější první, a sestaví jejich dávkové akce.

**Účinky, chyby a čas:** Čtecí SQL. Respektuje případnou pevnou vazbu dávky; časy akcí zaokrouhlí na minuty, množství na desetinu. Vrací první vhodný dotaz nebo None.

**Návaznosti a ověření:** Vlastnictví dávky zajišťuje volající lookup, pomocník filtruje účet v jídlech a dávkovém kontextu. Zaokrouhlení kolem 30 min doloženo v dokumentačním ověření inzulinu.


<a id="symbol-bfa37e2ad32cca1a"></a>

### `pizza_dotazy`

Identita `SYMBOL-bfa37e2ad32cca1a`.

```python
pizza_dotazy(db: AsyncSession, user_id: int, now: datetime | None=None) -> list[dict]
```

Z posledních 6 h do nynějška vybere nejvýše 20 nejnovějších neoznačených vlastních rychlých dávek bez prostřiku/smazání a u každé hledá dotaz.

**Účinky, chyby a čas:** Čtecí SQL, limit se uplatní před posouzením způsobilosti. Vrací pouze nalezené dotazy v pořadí dávek.

**Návaznosti a ověření:** Endpoint přehledové otázky; nemusí vrátit 20 položek ani prohledat každou starší způsobilou dávku.


<a id="symbol-1e002a2182a728fc"></a>

### `_klic_zdroje_cgm`

Identita `SYMBOL-1e002a2182a728fc`.

```python
_klic_zdroje_cgm(source: str | None) -> str
```

Převede původ měření na registrované ID zdroje; neznámý zachová, prázdný nahradí otazníkem.

**Účinky, chyby a čas:** Čistá delegace na source_id_for_reading.

**Návaznosti a ověření:** Sjednocení aliasů pro senzorové skupiny; v dokumentačním ověření explicitní alias adaptér, plný registr má samostatné CGM ověření.


<a id="symbol-7dd652c2547b1602"></a>

### `vyber_zdroj_cgm`

Identita `SYMBOL-7dd652c2547b1602`.

```python
vyber_zdroj_cgm(body: list[tuple[datetime, str]], meal_ts: datetime, prioritni: str | None) -> tuple[str | None, str]
```

Vybere jeden zdroj: jediný dostupný; jinak preferovaný s dostatkem dat; jinak vyhovující s největším pokrytím, počtem odlišných časů a lexikograficky nejvyšším ID.

**Účinky, chyby a čas:** Čisté; nevyhovující částečné zdroje nikdy nespojí. Jedinému zdroji se dostatek dat ověřuje až následně.

**Návaznosti a ověření:** Vrací zdroj a důvod pro logy hodnotitele i čisté detekce druhého vzestupu. Původní výběrové větve a shody vykonány.


<a id="symbol-ded75adfc3a0d2b7"></a>

### `vyber_zdroj_cgm.lambda#1`

Identita `SYMBOL-ded75adfc3a0d2b7`.

```python
lambda z
```

Řadicí klíč tvoří pokrytí, počet unikátních časů a ID zdroje.

**Účinky, chyby a čas:** Čistý callback pro max.

**Návaznosti a ověření:** Počet skutečných časů je tie-breaker, nikoli samotná definice pokrytí.


<a id="symbol-a92ca79fc1e7fe34"></a>

### `_prioritni_zdroj_cgm`

Identita `SYMBOL-a92ca79fc1e7fe34`.

```python
_prioritni_zdroj_cgm(db: AsyncSession, user_id: int) -> str | None
```

Načte data_source_preferences účtu, použije společný parser a vrátí preferovaný zdroj nebo None pro režim latest.

**Účinky, chyby a čas:** Čtecí SQL, bez commitu.

**Návaznosti a ověření:** Jednotná preference s hlavním CGM výběrem; při tvorbě dokumentace parser nahrazen, původní dotaz a wrapper vykonány.


<a id="symbol-6c40f20a797534ea"></a>

### `je_uspesne_podani`

Identita `SYMBOL-6c40f20a797534ea`.

```python
je_uspesne_podani(protokol) -> bool
```

Vyžaduje success přímo True, vyhodnoceno, nesdílený bolus a alespoň jednu vlastní dávkovou akci.

**Účinky, chyby a čas:** Čisté; NULL úspěch není False ve významu dat, ale predikátu nevyhoví. Neprovádí sám deduplikaci protokolů.

**Návaznosti a ověření:** Počet podání pro historii kalkulačky musí používat spolu s SQL filtrem nejnovějšího protokolu.


<a id="symbol-1ac8a9d2d29dd766"></a>

### `jen_nejnovejsi_protokol_jidla`

Identita `SYMBOL-1ac8a9d2d29dd766`.

```python
jen_nejnovejsi_protokol_jidla()
```

Vytvoří korelovanou NOT EXISTS podmínku vylučující protokol s novějším ID stejného meal_event_id.

**Účinky, chyby a čas:** Sestavení SQL bez jeho vykonání. Pro NULL meal_event_id novější shodu nenajde; poddotaz neobsahuje další user filtr.

**Návaznosti a ověření:** Historie a detektor používají nejnovější řádek bez ohledu na úspěch či IOB bucket starší duplicity; předpokládá konzistentní vlastnictví vazeb.


<a id="symbol-a70931cabf0e8ed9"></a>

### `zneplatnit_protokol_smazaneho_jidla`

Identita `SYMBOL-a70931cabf0e8ed9`.

```python
zneplatnit_protokol_smazaneho_jidla(p: MealProtocol) -> None
```

Vymaže výsledkové metriky, odpojí meal_id, nastaví vyhodnoceno a updated_at.

**Účinky, chyby a čas:** Mutuje předaný ORM objekt bez commitu; nemaže celý protokol ani akce.

**Návaznosti a ověření:** Smazané jídlo zůstává dohledatelné, ale vypadne z katalogové historie. Původní helper vykonán v deleted větvi builderu.


<a id="symbol-89a6bccdcc475ed7"></a>

### `dostatek_dat_cgm`

Identita `SYMBOL-89a6bccdcc475ed7`.

```python
dostatek_dat_cgm(casy: list[datetime], meal_ts: datetime) -> tuple[bool, float, float]
```

Ze sjednocení oříznutých intervalů ±7,5 min kolem odlišných časů v okně 0–240 spočítá pokrytí a největší časovou díru včetně okrajů.

**Účinky, chyby a čas:** Čisté; vyhoví pokrytí ≥0,70 a díra ≤30 min. Bez bodů vrací False,0,240.

**Návaznosti a ověření:** Datová brána hodnotitele a čistého druhého vzestupu. Původní aritmetika ověřena při kadenci 1/5/15/30 min, duplicitách a mezerách.


<a id="symbol-9640c99e077e82f0"></a>

### `auc_nad_baseline`

Identita `SYMBOL-9640c99e077e82f0`.

```python
auc_nad_baseline(body: list[tuple[datetime, float]], baseline: float) -> float
```

Seřadí body a sečte lichoběžníky z kladných rozdílů koncových hodnot vůči baseline přes skutečné minuty.

**Účinky, chyby a čas:** Čisté, přes Δt≤0 nebo >20 min neintegruje; součet zaokrouhlí na desetinu. Průchod baseline uvnitř úseku nerozděluje přesně.

**Návaznosti a ověření:** Metrika mmol/l·min mimo přímou definici úspěchu. Ručně přepočítaný příklad 7→9 při baseline 6 a 10 min dává 20.


<a id="symbol-750d61aa58f786c1"></a>

### `_kadence_min`

Identita `SYMBOL-750d61aa58f786c1`.

```python
_kadence_min(casy: list[datetime]) -> float
```

Vrátí medián sousedních kladných rozestupů nejvýše 20 min, při nedostatku nulu.

**Účinky, chyby a čas:** Čisté; vstup sám neřadí.

**Návaznosti a ověření:** ma_epizodu předává časy již seřazené křivky. Kadence se odhaduje z celé křivky, nikoli jen z nalezené epizody.


<a id="symbol-bbe2865c2a4e542d"></a>

### `ma_epizodu`

Identita `SYMBOL-bbe2865c2a4e542d`.

```python
ma_epizodu(body: list[tuple[datetime, float]], podminka, min_delka_min: float) -> bool
```

V seřazené křivce hledá souvislou řadu splňující predikát o délce poslední minus první čas plus typická kadence alespoň požadované minimum.

**Účinky, chyby a čas:** Čisté; nesplněná hodnota a mezera >20 min řadu přeruší.

**Návaznosti a ověření:** TAR >10 po 30 min a TBR <3,9 po 15 min. Pravidlo nenahrazuje obecný epizodový algoritmus jiné části aplikace.


<a id="symbol-135aec22f5d5d247"></a>

### `hodnota_pri_jidle`

Identita `SYMBOL-135aec22f5d5d247`.

```python
hodnota_pri_jidle(body: list[tuple[datetime, float]], meal_ts: datetime) -> float | None
```

Vybere nejbližší hodnotu v ±7,5 min, při stejné vzdálenosti přednostně před jídlem.

**Účinky, chyby a čas:** Čisté, bez kandidáta None. Při další shodě tuple rozhodne i hodnota.

**Návaznosti a ověření:** Baseline AUC a čisté pizza křivky, ne přepis uloženého cgm_before.


<a id="symbol-c8e4d9db81b07f8e"></a>

### `trend_pred_jidlem`

Identita `SYMBOL-c8e4d9db81b07f8e`.

```python
trend_pred_jidlem(body: list[tuple[datetime, float]], meal_ts: datetime) -> tuple[str | None, float | None]
```

Vezme první a poslední bod vybraného zdroje v −25 až 0 min, spočítá mmol/l/min a klasifikuje nad 0,03 rising, pod −0,03 falling, jinak stable.

**Účinky, chyby a čas:** Čisté; méně než dva body nebo nekladný celkový rozestup vrátí dvojici None. Rychlost zaokrouhluje na čtyři desetinná místa až po klasifikaci.

**Návaznosti a ověření:** Builder i hodnotitel; původní hranice a skutečné časové rozestupy vykonány.


<a id="symbol-4943fdb6c857e9de"></a>

### `_podminky_realneho_cgm`

Identita `SYMBOL-4943fdb6c857e9de`.

```python
_podminky_realneho_cgm(user_id: int, od: datetime, do: datetime) -> list
```

Vrátí společné SQL podmínky účtu, inkluzivního času, nesmazání, nekalibrace, nemanual zdroje a filtr kvality statistik.

**Účinky, chyby a čas:** Jen tvorba SQL, bez čtení. Další deduplikaci čísel nebo normalizaci kadence neprovádí.

**Návaznosti a ověření:** Výsledek, trend, AUC a čistá křivka sdílejí definici vstupů; historický cgm_before má jiný dotaz.


<a id="symbol-aaa3210c6d94399c"></a>

### `_body_kolem_jidla`

Identita `SYMBOL-aaa3210c6d94399c`.

```python
_body_kolem_jidla(db: AsyncSession, user_id: int, meal_ts: datetime) -> list[tuple[datetime, float, str]]
```

Načte reálné CGM −25 až +7,5 min a vrátí čas, float hodnotu a normalizovaný zdroj.

**Účinky, chyby a čas:** Čtecí SQL, časové řazení.

**Návaznosti a ověření:** Pomocné body pro trend/baseline, nikoli rozšíření čtyřhodinové datové brány výsledku.


<a id="symbol-942ec8e36ac4ccc8"></a>

### `_iob_pred_jidlem_z_davek`

Identita `SYMBOL-942ec8e36ac4ccc8`.

```python
_iob_pred_jidlem_z_davek(db: AsyncSession, user_id: int, meal_event_id: int, meal_ts: datetime) -> float
```

Načte účinné osobní parametry, dávky v max DIA před jídlem bez vlastního meal_event_id a perové subtype; předá je společnému calculate_iob_at_time.

**Účinky, chyby a čas:** Čtecí SQL; vylučuje smazané/prostřiky, ale typ inzulinu v dotazu neomezuje. Vrací float IOB.

**Návaznosti a ověření:** Náhrada chybějící nebo vlastní dávkou ovlivněné timeline. Při tvorbě dokumentace výpočet IOB explicitně nahrazen a ověřeno předání času, dávkových podmínek a parametrů.


<a id="symbol-be4a5d71665a7719"></a>

### `_iob_skupina`

Identita `SYMBOL-be4a5d71665a7719`.

```python
_iob_skupina(iob_before: float | None) -> str | None
```

Mapuje None na None, méně než 0,5 U na low, méně než 2 U na medium, jinak high.

**Účinky, chyby a čas:** Čisté, vlastní validaci čísla neprovádí.

**Návaznosti a ověření:** Kontext historie, hranice 0,5 a 2 vykonány.


<a id="symbol-0ef12ba4c40938f9"></a>

### `_time_of_day`

Identita `SYMBOL-0ef12ba4c40938f9`.

```python
_time_of_day(hour: int) -> str
```

Mapuje hodinové celé číslo na morning (6–11), afternoon (12–17), evening (18–21), jinak night.

**Účinky, chyby a čas:** Čisté, neprovádí převod časového pásma.

**Návaznosti a ověření:** V současném kódu repozitáře (TZ-N3, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) builder předává hodinu místního času pacienta: čas jídla převede do pásma z `user_profiles.timezone` (bez platného pásma `settings.tz`, výchozí Europe/Prague). Backend 1.52.0, nasazený 30. října 2026, předával hodinu UTC z `meal_ts.hour`. Funkce sama pásmo nepřevádí.


<a id="symbol-dcce36422bfbb68b"></a>

### `_day_type`

Identita `SYMBOL-dcce36422bfbb68b`.

```python
_day_type(dt: datetime) -> str
```

Sobotu a neděli předaného datetime označí weekend, ostatní workday.

**Účinky, chyby a čas:** Čisté, bez převodu pásma.

**Návaznosti a ověření:** Historický kontext protokolu. V současném kódu repozitáře (TZ-N3, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) dostává místní datetime pacienta, takže sobota a neděle se určují podle místního data, ne podle UTC. Hodnotu `day_type` dnes žádný serverový čtenář nepoužívá.


<a id="symbol-e4bb48b5100d3e20"></a>

### `_unscaled_se_stropy`

Identita `SYMBOL-e4bb48b5100d3e20`.

```python
_unscaled_se_stropy(out: dict, basis: str, second_doses) -> dict
```

U výstupu bez přepočtu doplní důvod a největší surovou dávku; průměr nad 30 U skryje a jinak doplní překročení osobního maxima.

**Účinky, chyby a čas:** Mutuje a vrací tentýž slovník. Neprovádí škálovanou dolní mez 0,1 U. Chybný max při TypeError/ValueError ponechá None.

**Návaznosti a ověření:** Všechny běžné i nouzové unscaled větve; vstupní dávky očekává použitelné, není univerzální validátor historického JSON.


<a id="symbol-0a33e5d7475e1656"></a>

### `_normalize_second_dose`

Identita `SYMBOL-0a33e5d7475e1656`.

```python
_normalize_second_dose(*, second_doses, second_dose_portions, catalog_portion_value: float | None, portion_multiplier: float | None) -> dict
```

Sestaví jednotný výstup druhé dávky. Z dávek a porcí vypočte průměr na společnou katalogovou referenci, zkontroluje pás [min poměru/2,max poměru×2], vynásobí požadovanou porcí a použije meze zobrazení.

**Účinky, chyby a čas:** Čistý výpočet nového slovníku. Chybějící kontext/katalog/porce vrací unscaled průměr, číslo mimo rozsah nebo  >30 U či škálované <0,1 U skryje. Překročení největší surové dávky pouze označí.

**Návaznosti a ověření:** Přesné pořadí zaokrouhlení, důvody a příklady jsou v kartě CALC-MEAL-SECOND-DOSE. Synteticky ověřeny meze, dvojnásobná porce, nulový výsledek a chybějící reference.


<a id="symbol-020f814584c111be"></a>

### `pizza_tdd40`

Identita `SYMBOL-020f814584c111be`.

```python
pizza_tdd40(avg_second_dose, tdd) -> dict
```

Z konečné kladné TDD vytvoří zaokrouhlenou mez 40 % a příznak, zda ji vydaná druhá dávka striktně překračuje.

**Účinky, chyby a čas:** Čisté; neznámá/neplatná TDD znamená dvě hodnoty None a False. Samotné množství dávky se nemění.

**Návaznosti a ověření:** Informační doplněk společný vybraným odpovědím kalkulačky/katalogu; používá konstantu z kalkulátoru.


<a id="symbol-3023e89a4d39889c"></a>

### `build_protocol`

Identita `SYMBOL-3023e89a4d39889c`.

```python
build_protocol(db: AsyncSession, user_id: int, meal_event_id: int) -> int | None
```

Pod zámkem načte vlastní jídlo, kontext, dávkové/jídelní/rescue akce a sdílení; aktualizuje nejnovější protokol nebo založí nový a uloží rozpad vlastní první dávky.

**Účinky, chyby a čas:** DB práce a vlastní commit. Chybějící jídlo vrací None, smazané zneplatní. Garmin chyby zachytí, rozpad chrání savepointem. Sám neresetuje starý výsledek ani nevyhodnocuje CGM.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Glykémii před jídlem (nejbližší bod v okně ±7,5 min kolem času jídla, libovolný zdroj) hledá jen mezi nesmazanými řádky (`is_deleted` false, K-U3-2, 3. 11. 2026).

**Návaznosti a ověření:** Celý průchod podrobně v technické kapitole. Nové created_at=čas jídla; existující created_at nemění. V současném kódu repozitáře (TZ-N3, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) určuje `time_of_day` a `day_type` z místního času pacienta: naivní čas jídla považuje za UTC, převede ho přes `resolve_user_timezone` (o jeden SELECT profilu víc) a teprve potom volá `_time_of_day` a `_day_type`. Oba popisky čte jen historie jídla (`get_meal_history` vrací `time_of_day`); do návrhu dávky nevstupují. Již uložené protokoly si starý popisek podle UTC ponechají, dokud se znovu nesestaví; migrace neexistuje. Vykonány původní větve nad výslovně náhradními výsledky SQL a periferiemi.


<a id="symbol-19f0e986549310a9"></a>

### `build_protocol.lambda#1`

Identita `SYMBOL-19f0e986549310a9`.

```python
lambda z
```

Klíč pro volbu trendového zdroje tvoří počet předjídelních bodů a ID zdroje.

**Účinky, chyby a čas:** Čistý callback pro max.

**Návaznosti a ověření:** Použije se jen když preferovaný zdroj mezi dostupnými předjídelními body není.


<a id="symbol-c05abceef675ab5f"></a>

### `build_protocol.lambda#2`

Identita `SYMBOL-c05abceef675ab5f`.

```python
lambda a
```

Řadí akce podle zaokrouhleného time_offset_min.

**Účinky, chyby a čas:** Čisté stabilní řazení.

**Návaznosti a ověření:** Při rovnosti zůstává pořadí přidání dávek, jídla a rescue; neřadí dodatečně podle přesných původních sekund.


<a id="symbol-355df072f21226cc"></a>

### `nastav_rozpad`

Identita `SYMBOL-355df072f21226cc`.

```python
nastav_rozpad(protokol, rozpad: dict | None) -> None
```

Do sedmi vyjmenovaných sloupců protokolu zapíše hodnoty z mapy, chybějící či celý None změní na NULL.

**Účinky, chyby a čas:** Mutace předaného objektu, bez commitu.

**Návaznosti a ověření:** Po odpojení vlastní dávky neuchovává starý rozpad. Databázovou existenci cíle ověřuje volající.


<a id="symbol-49c6cbcb4cbc856a"></a>

### `nacti_prvni_vlastni_davku`

Identita `SYMBOL-49c6cbcb4cbc856a`.

```python
nacti_prvni_vlastni_davku(db: AsyncSession, user_id: int, meal_event_id: int, meal_ts: datetime)
```

Vrátí první rychlou vlastní dávku jídla v −90 až +240 min, bez smazání/prostřiku, řazenou časem a ID.

**Účinky, chyby a čas:** Čtecí SQL, bez výsledku None.

**Návaznosti a ověření:** Pomocník pro přestavbu rozpadu; oproti builderovému dávkovému řazení má explicitní druhý klíč ID.


<a id="symbol-f3df58f7b5eaf7d1"></a>

### `rozpad_pro_protokol`

Identita `SYMBOL-f3df58f7b5eaf7d1`.

```python
rozpad_pro_protokol(db: AsyncSession, user_id: int, *, prvni_davka, cgm_before: float | None, iob_before: float | None, cgm_trend: str | None, cgm_trend_rate: float | None) -> dict | None
```

Bez vlastní dávky vrátí None. Jinak použije vlastní nenulový snímek návrhu, případně dopočet s glykémií/IOB/trendem a korekčním výběrem v čase dávky.

**Účinky, chyby a čas:** Čtecí SQL a delegace na historie_rozpad. Bez cgm_before ISF/cíl nedohledává. Výjimky sám nechytá; chrání je builder.

**Návaznosti a ověření:** Původní rozhodnutí snímek/nulový snímek/dopočet vykonáno s náhradním rozpadovým vzorcem; odbornou správnost rozpadu dokumentační ověření netestuje.


<a id="symbol-83286cd1d7c23d26"></a>

### `_vynuluj_vysledek`

Identita `SYMBOL-83286cd1d7c23d26`.

```python
_vynuluj_vysledek(p: MealProtocol) -> None
```

Nastaví deset výsledkových metrik včetně success a score na None.

**Účinky, chyby a čas:** Mutuje objekt, ale sám nemění outcome_evaluated, updated_at, trend ani všechny ostatní sloupce.

**Návaznosti a ověření:** Volající doplní stav pro chybějící data nebo smazané jídlo.


<a id="symbol-62272870c6267a09"></a>

### `vyhodnot_protokol`

Identita `SYMBOL-62272870c6267a09`.

```python
vyhodnot_protokol(db: AsyncSession, user_id: int, p: MealProtocol, now: datetime | None=None) -> str
```

Načte čas události, reálný CGM jednoho zdroje, datovou bránu a rescue; při dostatku dat uloží extrémy, bodový TIR, časovou AUC/epizody, trend, úspěch a vlastní skóre.

**Účinky, chyby a čas:** Mění objekt bez commitu. Nedostatek dat před 24 h nechá stav beze změny, později vymaže metriky a označí nelze_posoudit. Chybějící jídlo označí neúspěch/skóre 0, ale všechny staré metriky nevyprázdní.

**Návaznosti a ověření:** CALC-MEAL-OUTCOME uvádí úplné vzorce a limity. Přímý helper nemá 4h vstupní bránu ani ořezání CGM na now; tyto podmínky se nesmějí předpokládat bez kontroly volajícího.


<a id="symbol-e2b8c848c16bdec8"></a>

### `vyhodnot_protokol.lambda#1`

Identita `SYMBOL-e2b8c848c16bdec8`.

```python
lambda r
```

Klíč value pro nejvyšší CGM bod.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Čas maxima bere první nejvyšší bod v časově řazeném vstupu.


<a id="symbol-e3c64463c0521d37"></a>

### `vyhodnot_protokol.lambda#2`

Identita `SYMBOL-e3c64463c0521d37`.

```python
lambda v
```

Predikát CGM striktně nad 10 pro TAR epizodu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Délku 30 min rozhodne ma_epizodu, nikoli počet bodů sám.


<a id="symbol-f37ab9d5e2e23dc2"></a>

### `vyhodnot_protokol.lambda#3`

Identita `SYMBOL-f37ab9d5e2e23dc2`.

```python
lambda v
```

Predikát CGM striktně pod 3,9 pro TBR epizodu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Délku 15 min rozhodne ma_epizodu; mez 3,9 je sama ještě v cílovém pásmu.


<a id="symbol-4bdf4c6da1d65399"></a>

### `evaluate_pending_outcomes`

Identita `SYMBOL-4bdf4c6da1d65399`.

```python
evaluate_pending_outcomes(db: AsyncSession, user_id: int) -> int
```

Vybere do 20 vlastních nevyhodnocených protokolů starších než 4 h, stabilně podle created_at/ID a s posunem uloženým v paměti účtu; na konci fronty začne znovu.

**Účinky, chyby a čas:** Per-položkové výjimky loguje, před 24 h ponechá opakování, od 24 h nastaví neúspěch/skóre 0. Má jeden závěrečný commit bez savepointu/rollbacku každé položky; commit může propustit chybu.

**Návaznosti a ověření:** Vrací jen počet úspěchů/neúspěchů, nikoli čekající, nehodnotitelné a chybové položky. Kurzor se mění před dokončením commitu; reálná SQL chyba transakce nebyla při tvorbě dokumentace simulována PostgreSQL.


<a id="symbol-301a9c7a758a182d"></a>

### `detect_delayed_absorption`

Identita `SYMBOL-301a9c7a758a182d`.

```python
detect_delayed_absorption(db: AsyncSession, user_id: int, meal_id: int, *, portion_multiplier: float | None=None, catalog_portion_value: float | None=None) -> dict
```

Spojí naměřený detektor s ruční deklarací přes delayed_absorption.reconcile.

**Účinky, chyby a čas:** Delegované čtení bez vlastního uložení; porci/reference předá oběma potřebným argumentům detektoru.

**Návaznosti a ověření:** Veřejný vstup pro kalkulačku a katalog. Výsledné detected/čas mohou být ruční, množství zůstává měřené.


<a id="symbol-66e0c0176f759b28"></a>

### `pridej_tdd40`

Identita `SYMBOL-66e0c0176f759b28`.

```python
pridej_tdd40(pizza: dict, tdd) -> dict
```

Vytvoří kopii pizza slovníku a přidá informaci o 40 % TDD pro výsledné avg_second_dose.

**Účinky, chyby a čas:** Čistý doplněk; při libovolné běžné chybě loguje a vrací původní objekt. Nemění dávku.

**Návaznosti a ověření:** Vybraná volající místa jej používají samostatně, nejde o povinné pole každého holého detect výstupu.


<a id="symbol-65191b34f13d6a2c"></a>

### `_load_second_rise_declaration`

Identita `SYMBOL-65191b34f13d6a2c`.

```python
_load_second_rise_declaration(db: AsyncSession, user_id: int, meal_id: int)
```

Pro vlastní katalogové jídlo načte šest deklarovaných/reviewed polí a vytvoří DeclaredSecondRise.

**Účinky, chyby a čas:** Čtecí SQL; nulové meal_id nebo chybějící řádek vrací sdílenou prázdnou deklaraci.

**Návaznosti a ověření:** Detektor a API přehled. Vlastní pole deklarace neobsahuje dávkové jednotky.


<a id="symbol-f60253ddd453fa49"></a>

### `_krivka_pizzy_puvodni`

Identita `SYMBOL-f60253ddd453fa49`.

```python
_krivka_pizzy_puvodni(db, user_id, p, meal_ts, prioritni, now)
```

Čte všechny body účtu v 0–240 min bez současných kvalitativních filtrů, vyžaduje alespoň 10 a bere uloženou baseline nebo 6.

**Účinky, chyby a čas:** Čtecí SQL, ignoruje parametr priority i now.

**Návaznosti a ověření:** Pouze historický porovnávací režim provozního skriptu; běžný aktuální detektor používá _krivka_pizzy.


<a id="symbol-a4a96118a1c4d1b7"></a>

### `_krivka_pizzy`

Identita `SYMBOL-a4a96118a1c4d1b7`.

```python
_krivka_pizzy(db, user_id, p, meal_ts, prioritni, now)
```

Načte reálné CGM od −25 min do min(jídlo+240,now), vybere jeden zdroj podle dat po jídle a ověří jeho časové pokrytí.

**Účinky, chyby a čas:** Čtecí SQL; bez dostatku dat None. Vrátí zaokrouhlené minutové body po jídle a baseline ze stejného senzoru, případně uloženou nebo 6.

**Návaznosti a ověření:** Aktivní křivková větev detektoru; body před jídlem pomáhají baseline, nerozšiřují pokrytí výsledkového okna.


<a id="symbol-32795afbdeacf8b2"></a>

### `_analyza_druheho_vzestupu`

Identita `SYMBOL-32795afbdeacf8b2`.

```python
_analyza_druheho_vzestupu(krivka) -> dict
```

Z křivky najde první maximum v 0–90 min, minimum do 60 min po něm a maximum po minimu; údolí musí být pod baseline+1.

**Účinky, chyby a čas:** Čisté; chybějící fáze vrací brana=False, jinak čas druhého maxima a rozdíl vrchol−údolí.

**Návaznosti a ověření:** Prah vzestupu >1,5 aplikuje až volající. Při shodách hodnot se udržuje první nalezená položka.


<a id="symbol-86e02cacb8fdb5e9"></a>

### `_analyza_druheho_vzestupu.lambda#1`

Identita `SYMBOL-86e02cacb8fdb5e9`.

```python
lambda x
```

Klíč hodnoty pro první maximum v časné části.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Okno 0–90 min se filtruje před max.


<a id="symbol-51747ca8f5e94a91"></a>

### `_analyza_druheho_vzestupu.lambda#2`

Identita `SYMBOL-51747ca8f5e94a91`.

```python
lambda x
```

Klíč hodnoty pro minimum po prvním vrcholu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Časový rozsah první vrchol výlučně až +60 min včetně.


<a id="symbol-7f85ab735d1a6998"></a>

### `_analyza_druheho_vzestupu.lambda#3`

Identita `SYMBOL-7f85ab735d1a6998`.

```python
lambda x
```

Klíč hodnoty pro další maximum po údolí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Výstup stále neznamená splnění >1,5 ani absenci rušivé události.


<a id="symbol-47658e1229553d0b"></a>

### `_detect_from_protocols`

Identita `SYMBOL-47658e1229553d0b`.

```python
_detect_from_protocols(db: AsyncSession, user_id: int, meal_id: int, *, portion_multiplier: float | None=None, catalog_portion_value: float | None=None, _krivka_vzestupu=None, _brana_davek_z_krivky: bool=False, _cas_z_vrcholu_prednost: bool=False) -> dict
```

Načte do 20 nejnovějších vyhodnocených nesdílených protokolů katalogového jídla, vyloučí starší duplicity a při alespoň 3 spojí křivkovou a dávkovou cestu. Při četnosti alespoň 50 % v jedné cestě vrátí detected.

**Účinky, chyby a čas:** Čtecí SQL a čisté výpočty. Celkový jmenovatel zůstává i při přeskočených protokolech; četnost používá maximum dvou počtů, ne sjednocení. Normalizace má chráněný fallback. Ostatní DB/detekční chyby může propustit.

**Návaznosti a ověření:** CALC-MEAL-SECOND-DOSE rozepisuje rušivé události, první druhou dávku na protokol, medián času, průměr množství, rozsah porcí a aktuální/historické přepínače. Nevyžaduje úspěšnost všech vstupních protokolů.


<a id="symbol-d4703e2be45d75c4"></a>

### `backfill_protocols`

Identita `SYMBOL-d4703e2be45d75c4`.

```python
backfill_protocols(db: AsyncSession, user_id: int, days: int=90) -> dict
```

Kompatibilní wrapper předá vlastní účet a interval nyní−days bez horní meze společné přestavbě, vrátí zachované klíče výsledku.

**Účinky, chyby a čas:** Delegované DB zápisy, bez vlastní validace days nebo oprávnění; není HTTP endpointem.

**Návaznosti a ověření:** Současný admin handler volá prestav_okno přímo. Wrapper je zachován pro ruční/starší volání; původní delegace synteticky vykonána.


## `backend/services/delayed_absorption.py` — celý modul


<a id="symbol-455b4f1357705ac4"></a>

### `DeclaredSecondRise`

Identita `SYMBOL-455b4f1357705ac4`.

```python
DeclaredSecondRise()
```

Frozen dataclass ruční deklarace: přítomnost True/False/None, čas, původ a čas zadání i dřívějšího review.

**Účinky, chyby a čas:** Konstrukce bez vlastní validace mezí a bez I/O. Neobsahuje jednotky inzulinu.

**Návaznosti a ověření:** Data katalogového jídla, nikoli štítek jedné konkrétní dávky. API validace a normalizace jsou samostatné vrstvy.


<a id="symbol-eda503109d9023ea"></a>

### `DeclaredSecondRise.is_empty`

Identita `SYMBOL-eda503109d9023ea`.

```python
is_empty(self) -> bool
```

Vrací, zda has_second_rise je přímo None.

**Účinky, chyby a čas:** Čistá property; False není prázdná deklarace.

**Návaznosti a ověření:** Tříhodnotová sémantika zabraňuje zaměnit vědomé popření za chybějící informaci.


<a id="symbol-79c82fb413640bc6"></a>

### `clamp_declared_delay`

Identita `SYMBOL-79c82fb413640bc6`.

```python
clamp_declared_delay(delay_min: Optional[int]) -> Optional[int]
```

Ponechá None, ostatní převede int a ořízne do 20–300 min.

**Účinky, chyby a čas:** Čisté; neplatný typ/text může propustit převodní chybu. Ořezání slouží jako pojistka již uložených dat, nikoli náhrada API validace.

**Návaznosti a ověření:** reconcile používá normalizovaný čas v efektivním výsledku i části declared.


<a id="symbol-49905a278083862a"></a>

### `protocols_needed`

Identita `SYMBOL-49905a278083862a`.

```python
protocols_needed(protocol_count: int) -> int
```

Vrátí počet chybějících protokolů do minima 3, záporný počet nejprve považuje za 0.

**Účinky, chyby a čas:** Čisté, výsledek nejméně 0.

**Návaznosti a ověření:** Průhlednost vysvětlení nedostatku historie.


<a id="symbol-7ae62b63bc5460e6"></a>

### `occurrences_needed_for_pattern`

Identita `SYMBOL-7ae62b63bc5460e6`.

```python
occurrences_needed_for_pattern(protocol_count: int) -> int
```

Pro kladný počet vrátí nejméně 1 a horní celou polovinu, pro 0 či záporný počet vrací 3.

**Účinky, chyby a čas:** Čisté; u 3 a 4 protokolů potřebuje 2 výskyty, u 5 tři.

**Návaznosti a ověření:** Informační práh pro uživatele; minimum počtu protokolů a počet výskytů jsou rozdílné podmínky.


<a id="symbol-1de1c63f3188ec8a"></a>

### `reconcile`

Identita `SYMBOL-1de1c63f3188ec8a`.

```python
reconcile(*, measured: Optional[dict], declared: Optional[DeclaredSecondRise]) -> dict
```

Zkopíruje měření a sladí ho s deklarací: ruční přítomnost/čas mají přednost; rozliší unknown, declared_only, detected_only, agreement a dva konflikty. Přidá oddělené podklady a průhlednost.

**Účinky, chyby a čas:** Čisté. Jednotky pouze zachová z měření, i když ruční ne vypne jev. Časová shoda je do 20 min, chybějící čas při dvou ano také agreement; opakování konfliktu řídí přesný review klíč.

**Návaznosti a ověření:** CALC-MEAL-DECLARATION obsahuje celou tabulku a hraniční interpretaci. Původní dataclass i všechny stavové větve vykonány na syntetických mapách.


<a id="symbol-efcf1eb82f70061a"></a>

### `_measurement_has_verdict`

Identita `SYMBOL-efcf1eb82f70061a`.

```python
_measurement_has_verdict(measured: dict) -> bool
```

Rozhodne, zda protocol_count po int převodu dosahuje 3.

**Účinky, chyby a čas:** Čisté; reason sám nevyhodnocuje a neověřuje klinickou kvalitu počtu.

**Návaznosti a ověření:** Používá se při rozporu ručního ano a měřeného ne, aby málo dat nebylo automaticky negativním závěrem.


<a id="symbol-eff1a51509f09be5"></a>

### `_review_key`

Identita `SYMBOL-eff1a51509f09be5`.

```python
_review_key(detected_flag: bool, detected_delay: Optional[int]) -> int
```

Vrátí −1 pro měřené ne, −2 pro měřené ano bez času, jinak celočíselný čas.

**Účinky, chyby a čas:** Čisté, chybný čas může při int selhat.

**Návaznosti a ověření:** Přesný klíč už viděného rozporu; neaplikuje 20 min toleranci pro opakované upozornění.


<a id="symbol-42ffd37d7d40d0cb"></a>

### `review_key_for`

Identita `SYMBOL-42ffd37d7d40d0cb`.

```python
review_key_for(measured: Optional[dict]) -> int
```

Z volitelné naměřené mapy vytvoří review klíč pomocí detected a suggested_notification_delay_min.

**Účinky, chyby a čas:** Čistý wrapper; prázdná mapa odpovídá nezjištěnému jevu.

**Návaznosti a ověření:** Uložení uživatelova rozhodnutí ponechat ruční hodnotu.
