# Reference zpětných výsledků upozornění a dávky

[Reference](../README.md) · [Matematika](../../medicina/zpetne-vysledky.md) · [Provoz a ukládání](../../technika/zpetne-vysledky.md)

Vlastník: serverová analytika. Dva úplně přečtené moduly, 24 karet včetně anonymních klíčů řazení. Původní těla a skutečné paměťové SQL ověřeny 130 kontrolami. Souhlas, parser preference, registr zdrojů, procesní čítač a zámky mají explicitní náhrady. Verzi vymezuje [evidence snímku](../../zmeny/vydani.md).

## Modul `backend/tasks/notification_outcome_monitor.py`

<a id="symbol-3d85a413c2425ed5"></a>
### `_classify`

**ID:** `SYMBOL-3d85a413c2425ed5` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:170`

```python
_classify(ntype: Optional[str], cgm_value: Optional[float], predicted_value: Optional[float], threshold: Optional[float], values: list[float], extra: Optional[dict]=None) -> str
```

Určí základní hit, miss nebo na z minima a maxima hodnot jednoho zdroje.

**Vstupy, výsledek, účinky a meze:** Vstupy: typ, aktuální a predikované CGM, případný threshold v mmol/l, neprázdná posloupnost values a extra.alert_level. Post-meal high předchází post-meal low, potom obecné hypo/low nebo predikce<4, potom high, poté směrová tolerance 0,5 a stabilní rozpětí. Přísné low/high meze jsou< a>; obecné tolerance včetně. Chybějící práh je 10 nebo 3.9 podle větve; obyčejné hypo předaný threshold nepoužije. Bez dostatečného typu/predikce na. Čistá funkce; prázdné/nenumerické hodnoty mohou vyvolat výjimku, není obecný validátor.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-6a15971e33e1d8a0"></a>
### `_prvni_potvrzeni`

**ID:** `SYMBOL-6a15971e33e1d8a0` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:233`

```python
_prvni_potvrzeni(ntype: Optional[str], cgm_value: Optional[float], predicted_value: Optional[float], threshold: Optional[float], values: list[float], extra: Optional[dict]) -> Optional[int]
```

Najde index prvního bodu, při němž základní klasifikátor nad prefixem poprvé vrátí hit.

**Vstupy, výsledek, účinky a meze:** Stejné vstupy jako klasifikátor, vrací nulový index nebo None. Opakovaně volá _classify nad values[:i], tedy kvadratická práce v počtu bodů; nepřidává jinou definici prahu. _vyhodnot_okno jej volá jen po základním hit a převádí čas bodu na lead_min. Stabilní větev může mít první hit již z jednoho bodu, přijetí celého okna se rozhoduje zvlášť. Bez zápisů.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-21c247498d9ba9ca"></a>
### `_max_mezera_min`

**ID:** `SYMBOL-21c247498d9ba9ca` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:269`

```python
_max_mezera_min(casy: list[datetime], w_start: datetime, w_end: datetime) -> float
```

Změří největší časovou mezeru včetně okrajů hodnoticího okna.

**Vstupy, výsledek, účinky a meze:** Casy, w_start a w_end vyžadují porovnatelné datetime. Vyřadí None a body mimo interval, seřadí a přidá hrany; maximum sousedních rozdílů převede na minuty a zaokrouhlí na 1 místo. Prázdné hodinové okno vrací 60. Zaokrouhlení před branou dovoluje například 15.04→15.0. Neshodné typy/zóny mohou selhat. Čistý helper _vyhodnot_okno.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-e51343cb876152b4"></a>
### `_id_zdroje`

**ID:** `SYMBOL-e51343cb876152b4` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:284`

```python
_id_zdroje(source_value: Optional[str]) -> Optional[str]
```

Převede označení čtení na společné ID CGM zdroje.

**Vstupy, výsledek, účinky a meze:** Prázdný nebo přesný manual vrací None. Jinak volá source_id_for_reading; neznámý či chybový výsledek ponechá jako původní text. Nevytváří whitelist ani klinické ověření původu. Dynamický import a jeho Exception mají stejný fallback; používá _po_zdrojich.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-dcb489f42156b652"></a>
### `_po_zdrojich`

**ID:** `SYMBOL-dcb489f42156b652` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:301`

```python
_po_zdrojich(rows: list) -> dict[str, list]
```

Seskupí platně označené zdroje do časově seřazených řad.

**Vstupy, výsledek, účinky a meze:** Rows jsou trojice hodnota/čas/source. _id_zdroje rozhodne o skupině, float převede hodnotu; manual a prázdný zdroj vynechá. Alias stejného ID slučuje. Časy třídí lambda#1, stejné časy nededuplikuje. Vrací mapu ID na trojice s původním označením zdroje. Neplatné hodnoty mohou uniknout jako chyba celého účtu.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-5976a62ae42fd100"></a>
### `_po_zdrojich.lambda#1`

**ID:** `SYMBOL-5976a62ae42fd100` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:311`

```python
lambda x
```

Určuje časový klíč řazení uvnitř jedné řady CGM.

**Vstupy, výsledek, účinky a meze:** Anonymní callback ve _po_zdrojich vrací x[1], tedy datetime z trojice. Python sort je stabilní při rovnosti; nevkládá sekundární pořadí nebo průměr. Žádný samostatný stav ani zápis.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-2215675a8d1796d4"></a>
### `_vyber_zdroj`

**ID:** `SYMBOL-2215675a8d1796d4` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:315`

```python
_vyber_zdroj(po_zdrojich: dict[str, list], preferovany: Optional[str]) -> Optional[str]
```

Vybere preferovaný přítomný zdroj nebo nejhustší řadu s deterministickým pořadím při shodě.

**Vstupy, výsledek, účinky a meze:** Prázdná mapa→None. Preferovany musí být neprázdný a klíč mapy; potom vyhraje bez testu pokrytí či aktuálního stáří. Jinak třídí podle callbacku lambda#1. Nejde o select_for_alarm ani přepnutí po 15min nečinnosti. Používá _vyhodnot_okno.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-13be3819e8d0552e"></a>
### `_vyber_zdroj.lambda#1`

**ID:** `SYMBOL-13be3819e8d0552e` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:324`

```python
lambda s
```

Stanoví pořadí kandidátů podle počtu bodů a ID.

**Vstupy, výsledek, účinky a meze:** Z uzávěry čte po_zdrojich a pro ID s vrací dvojici(-len(po_zdrojich[s]),s). Nejvyšší počet vyhraje; rovnost řeší abecední ID. Počet zahrnuje také případné duplicity. Bez změny mapy.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-3d5c038353bdb350"></a>
### `_je_rozpor`

**ID:** `SYMBOL-3d5c038353bdb350` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:327`

```python
_je_rozpor(po_zdrojich: dict[str, list]) -> bool
```

Hledá nadlimitní rozdíl přibližně současných čtení různých zdrojů.

**Vstupy, výsledek, účinky a meze:** Seřazené dvojice ID, každý bod první řady a nejbližší bod druhé do±5min včetně. min nad dvojicí vzdálenost/hodnota při časové shodě vybere nižší hodnotu. Absolutní rozdíl>1 mmol/l vrací True; přesně 1 ne. Bez blízkého páru pokračuje. Kontroluje také nevybraný zdroj; neporovnává automaticky každý stejně blízký bod. Čistý helper, časové datové chyby mohou uniknout.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-cb138dfa6bd92be2"></a>
### `_je_hypo_smer`

**ID:** `SYMBOL-cb138dfa6bd92be2` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:346`

```python
_je_hypo_smer(ntype: Optional[str], cgm_value: Optional[float], predicted_value: Optional[float], extra: Optional[dict]) -> bool
```

Pozná směr upozornění, u něhož se rescue má zohlednit jako zásah.

**Vstupy, výsledek, účinky a meze:** Typ obsahující hypo/low/fall, extra úroveň hypo/low, predikce<4 nebo predikce<aktuálníCGM dávají True. Nejde o stejnou klasifikaci jako _classify; tento helper jen řídí větev zásahu. Chybějící data bez markeru vrátí False.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-147b28bfdc5c757e"></a>
### `_je_stabilni_predikce`

**ID:** `SYMBOL-147b28bfdc5c757e` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:369`

```python
_je_stabilni_predikce(ntype: Optional[str], cgm_value: Optional[float], predicted_value: Optional[float], extra: Optional[dict]) -> bool
```

Rozliší obecnou stabilní předpověď vyžadující pokrytí i pro hit.

**Vstupy, výsledek, účinky a meze:** Typické hypo/low/high/hyper a post-meal s určenou úrovní vrací False. Jinak musí existovat obě hodnoty, predikce>=4 a přesně se rovnat cgm_value. Chrání přijetí stabilní předpovědi z jediného bodu s nulovým rozptylem. Používá _vyhodnot_okno, bez účinků.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-c8d931ec5f96c5cf"></a>
### `_vyhodnot_okno`

**ID:** `SYMBOL-c8d931ec5f96c5cf` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:392`

```python
_vyhodnot_okno(*, ntype: Optional[str], cgm_value: Optional[float], predicted_value: Optional[float], threshold: Optional[float], extra: Optional[dict], rows: list, w_start: datetime, w_end: datetime, preferovany: Optional[str], zasah: bool, uzavrit: bool) -> dict
```

Spojí výběr zdroje, základní klasifikaci, pokrytí, rozpor a zásah do jednoho výsledku.

**Vstupy, výsledek, účinky a meze:** Keyword vstupy nesou upozornění, řádky CGM, časové okno, preferenci, rescue boolean a příznak dosažení 13 dní. Vybere zdroj a určí zaokrouhlenou mezeru i rozpor. Pořadí: rozpor → na; rescue při poklesu bez hit → na; naměřený hit nebo pokrytý stabilní hit → hit; pokrytý miss → miss; nezařaditelné → na; uzavrit → na; jinak sloupec None pro retry. Přidá lead, původ, počet a doplněk v2. U ne-hit maže lead/zdroj. Jde o čistou orchestraci. Docstring slibující nikdy nevyhodí není plošným try/except; datové chyby helperů se mohou šířit.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-4d73c136499f152a"></a>
### `_zapis_vysledek`

**ID:** `SYMBOL-4d73c136499f152a` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:495`

```python
_zapis_vysledek(*, notif_id: Optional[int], outcome: str, souhlas: bool, lead_min: Optional[float]=None, zdroj: Optional[str]=None, pocet_cteni: Optional[int]=None, doplnek: Optional[dict]=None) -> Optional[dict]
```

Při povolené evidenci zaznamená procesní výsledek a připraví doplňkový JSON.

**Vstupy, výsledek, účinky a meze:** TASK_OUTCOME_RECORDING_ENABLED a souhlas musí být true; jinak None. Na či neznámý výsledek mapuje na unknown, volá record_outcome se stabilním notif:\<id> nebo bez klíče při None. Vrací výsledek, lead, zdroj, počet, 60minutové okno a kontrakt v2. Doplněk přes setdefault nesmí přepsat základní klíče. Celé tělo i fallback log jsou best effort. Zápis do registru proběhne před pozdějším databázovým commitem; nejde o společnou transakci. _evaluate_user teprve přiřadí vrácený JSON.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-888b97b5ed970fca"></a>
### `_ma_souhlas_care_analytics`

**ID:** `SYMBOL-888b97b5ed970fca` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:573`

```python
_ma_souhlas_care_analytics(db, user_id: int) -> bool
```

Získá souhlas pro doplňkovou evidenci výsledku vlastního účtu.

**Vstupy, výsledek, účinky a meze:** Dynamicky volá ConsentService(db).has_consent(user_id,CARE_ANALYTICS). Výjimku loguje a vracíFalse. Tato brána řídí _zapis_vysledek, nikoli základní sloupecoutcome ani doručování alarmu. Používá jednou za účet s čekající prací. Logovací fallback nemá druhý catch jako _zapis_vysledek.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-a140a18c09a55bf0"></a>
### `_preferovany_zdroj`

**ID:** `SYMBOL-a140a18c09a55bf0` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:604`

```python
_preferovany_zdroj(db, user_id: int) -> Optional[str]
```

Načte uloženou preferenci CGM pro zpětné hodnocení.

**Vstupy, výsledek, účinky a meze:** Čte vlastní UserProfile.data_source_preferences, předá společnému parse_preference a vrátí None pro režim latest, jinak preferred. Chybu dotazu, importu nebo parseru loguje a vrací None; neprovádí vlastní rollback po SQL chybě. Caller bez preference volí podle počtu bodů. Profil nemění.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-2f128a1b4746739d"></a>
### `_casy_zasahu`

**ID:** `SYMBOL-2f128a1b4746739d` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:630`

```python
_casy_zasahu(db, user_id: int, od: datetime, do: datetime) -> list[datetime]
```

Načte vlastní nesmazané rescue události v zadaném uzavřeném intervalu.

**Vstupy, výsledek, účinky a meze:** Vstupy user_id, od a do. SQL zahrnuje obě hranice a is_deleted=False. Vrací nenulové časy. Zachycená Exception vede k prázdnému seznamu a logu; chybějící informaci o zásahu tak nelze odlišit od žádného zásahu. Caller jednou načte 14 dní a pro každý alarm hledá čas v jeho okně. Bez zápisu či samostatného rollbacku.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-5ffd681d4575124c"></a>
### `_evaluate_user`

**ID:** `SYMBOL-5ffd681d4575124c` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:655`

```python
_evaluate_user(user_id: int) -> int
```

Vyhodnotí čekající upozornění jednoho účtu a jedním commitem uloží ukončené výsledky.

**Vstupy, výsledek, účinky a meze:** Vybírá outcome NULL a věk 90 minut až 14 dní včetně. Jednou načte souhlas, preferenci a rescue, pro každý řádek provede CGM dotaz v intervalu [alarm, +60 minut]. Výsledek _vyhodnot_okno s None přeskočí, ostatním zapisuje outcome/evaluated_at; obohacení extra má vlastní catch a nový slovník. Základní výsledek vznikne i bez souhlasu či při vypnuté evidenci. Commit jen při processed > 0. Výjimka z řádku nebo commitu uniká a session může vrátit i dřívější změny tohoto účtu. Procesní čítač se takto společně nevrací.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-2ae86e4079e2bf03"></a>
### `check_all_users`

**ID:** `SYMBOL-2ae86e4079e2bf03` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:774`

```python
check_all_users() -> int
```

Vybere aktivní účty a sečte uložené výsledky upozornění.

**Vstupy, výsledek, účinky a meze:** SQL is_active=True, vlastní session pro výběr, poté postupné _evaluate_user. Chybu účtu loguje a ostatní pokračují, součet zahrnuje jen normální návraty. Po selhání všech účtů může vrátit nulu bez chyby celé dávky. Nejde o počet doručených alarmů ani všech prozkoumaných řádků.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-cd459a88ddab2b16"></a>
### `schedule_notification_outcome_monitor`

**ID:** `SYMBOL-cd459a88ddab2b16` · **Umístění:** `backend/tasks/notification_outcome_monitor.py:799`

```python
schedule_notification_outcome_monitor() -> None
```

Plánuje půlhodinové pokusy zpětného hodnocení upozornění.

**Vstupy, výsledek, účinky a meze:** První tick začíná bez úvodního čekání, další po práci a 1 800 sekundách. Scheduler zámek, registr success/error a přerušitelné čekání. Obsazený zámek je success 0; zachycené chyby účtů se také mohou projevit obyčejným success 0. Uniklá celková chyba zapisuje error a další pokus následuje až po intervalu. CancelledError se šíří. Nezasahuje do mobilního doručení.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

## Modul `backend/tasks/bolus_outcome_monitor.py`

<a id="symbol-ac236f44e05ee9a8"></a>
### `_max_mezera_min`

**ID:** `SYMBOL-ac236f44e05ee9a8` · **Umístění:** `backend/tasks/bolus_outcome_monitor.py:70`

```python
_max_mezera_min(casy: list, w_start: datetime, w_end: datetime) -> float
```

Měří pokrytí čtyřhodinového okna největší mezerou včetně hran.

**Vstupy, výsledek, účinky a meze:** Stejná definice jako u notification helperu: časy uvnitř okna, seřazení, přidání hran, maximum sekund dělené 60 a round na jedno místo. Vrací minuty; prázdné čtyřhodinové okno má 240 minut. Volající porovnává již zaokrouhlenou mezeru s 15. Nededuplikuje zdroje ani nerovná jejich kadenci.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-fb44518ea4887a6d"></a>
### `_compute_outcome`

**ID:** `SYMBOL-fb44518ea4887a6d` · **Umístění:** `backend/tasks/bolus_outcome_monitor.py:84`

```python
_compute_outcome(values: list[float], start_ref: Optional[float]) -> dict
```

Spočítá minimum, konec, bodový podíl v rozmezí a změnu od referenční glykémie.

**Vstupy, výsledek, účinky a meze:** Neprázdná časově seřazená values v mmol/l a start_ref nebo None. Min/end zaokrouhlí na dvě místa; hypo porovnává již zaokrouhlené minimum < 3,9. TIR je 100 × počet nezaokrouhlených bodů v [3,9; 10] / n, zaokrouhlený na jedno místo. Start_ref včetně nuly má přednost, jen None bere první bod. Delta zaokrouhlená na dvě místa používá již zaokrouhlený konec. Vrací šest polí včetně n_readings; bez účinků a validace pokrytí. Prázdný vstup selže.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-35c1eb0e326be3b8"></a>
### `_evaluate_user`

**ID:** `SYMBOL-35c1eb0e326be3b8` · **Umístění:** `backend/tasks/bolus_outcome_monitor.py:107`

```python
_evaluate_user(user_id: int) -> int
```

Vytvoří výsledky návrhů s navázanou způsobilou dávkou vlastního účtu.

**Vstupy, výsledek, účinky a meze:** JOIN vlastního kladného návrhu s outcome NULL a vlastní živé dávky, is_prime IS False, věk 4 hodiny až 14 dní včetně. Nefiltruje amount > 0 nebo rapid typ. Dávky řadí vzestupně; první způsobilá dávka návrhu vstoupí do sady seen ještě před CGM branami, další se již nezkusí. Okno [dávka, +4 hodiny], vlastní CGM bez manual/kalibrace/smazání, všechny ostatní zdroje sloučeny. Alespoň šest bodů a zaokrouhlená mezera nejvýše 15 minut. Při úspěchu JSON a čas, jeden commit za účet. Nedostatek nechává NULL pro retry bez samostatného konečného na. Chyba se šíří.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-ac9efe80525f18d2"></a>
### `check_all_users`

**ID:** `SYMBOL-ac9efe80525f18d2` · **Umístění:** `backend/tasks/bolus_outcome_monitor.py:204`

```python
check_all_users() -> int
```

Sečte nově uložené čtyřhodinové výsledky aktivních účtů.

**Vstupy, výsledek, účinky a meze:** Výběr is_active=True, každý účet má samostatnou obálku a catch. Počet návrhů nedokládá fyziologický účinek ani aplikaci inzulinu. Chyby jednotlivců se potlačí a mohou dát celkovou nulu, chyba SQL výběru se šíří.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

<a id="symbol-b4dd5c8aab0b6fc5"></a>
### `schedule_bolus_outcome_monitor`

**ID:** `SYMBOL-b4dd5c8aab0b6fc5` · **Umístění:** `backend/tasks/bolus_outcome_monitor.py:229`

```python
schedule_bolus_outcome_monitor() -> None
```

Spouští zpětné hodnocení navázaných dávek s půlhodinovým čekáním.

**Vstupy, výsledek, účinky a meze:** Kostra tick, zámek, dávka, success/error a čekání 1 800 sekund. První pokus začíná hned, čas práce se přičítá. Obsazený zámek je success 0, uniklá Exception celé dávky error, zrušení se šíří. Skutečný scheduler zámek a čekání byly v sadě náhrady. Úloha nezapisuje predikční hit/miss do record_outcome.

**Souvislosti:** [Výpočtové karty](../../medicina/zpetne-vysledky.md) vysvětlují všechny větve, okna, příklady a rozdíly mezi zdroji. [Technická kapitola](../../technika/zpetne-vysledky.md) propojuje startup, scheduler, sessions, souhlas, JSON a dohled. Tyto monitory nevolají okamžité doručení alarmu.

