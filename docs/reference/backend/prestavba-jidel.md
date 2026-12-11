# Přestavba jídel: úplná reference orchestrace a týdenní úlohy

[Reference](../README.md) · [Výklad a souvislosti](../../technika/prestavba-historie-jidel.md)

Vlastník: serverová historie jídel a dohled. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

105 kontrol vykonalo původní těla obou modulů a dvou vybraných API handlerů. SQL výběru, resetu a transakcí běželo v RAM SQLite s minimálními modely a UTC adaptérem. Klinický builder/hodnotitel, osobní DIA, PostgreSQL zámky, plánování a HTTP závislosti byly výslovné náhrady. Tím se nedokládá klinická správnost ani skutečný souběh produkční databáze.


## `backend/services/meal_protocol_rebuild.py` — celý modul


<a id="symbol-7b8172c3c4f61061"></a>

### `okno_iob_davky`

Identita `SYMBOL-7b8172c3c4f61061`.

```python
okno_iob_davky(max_dia_min: Optional[int]=None) -> timedelta
```

Vrací délku doznívání dávky pro výběr dotčených jídel. Se zadanou osobní DIA použije maximum této hodnoty a serverového DIA_MINUTES; bez ní maximum konfigurace a statické subtype tabulky.

**Účinky, chyby a čas:** Čisté vytvoření timedelta; int osobní hodnotu převádí, chybný vstup může vyvolat výjimku. Nejde o samotný výpočet zbývajícího inzulinu.

**Návaznosti a ověření:** jidla_zasazena_davkou dodává nejdelší DIA účtu. Synteticky ověřena osobní délka 420 min, konfigurační dolní mez 300 i tabulkové maximum 360.


<a id="symbol-24f2abf9e9938b5e"></a>

### `VysledekPrestavby`

Identita `SYMBOL-24f2abf9e9938b5e`.

```python
VysledekPrestavby()
```

Dataclass výsledku: dokončené přestavby, chyby, vyhodnocení, vybraná ID jídel a zvlášť zneplatnění smazaných jídel.

**Účinky, chyby a čas:** Nová instance má vlastní prázdný seznam; počet vybraných ID se nemusí rovnat dokončeným přestavbám.

**Návaznosti a ověření:** Vrací jádro; logy, týdenní dohled a ruční operace čtou jednotlivé čítače, nikoli jeden atomický stav celé zakázky.


<a id="symbol-c5ac0ee51bd8ced7"></a>

### `VysledekPrestavby.jako_dict`

Identita `SYMBOL-c5ac0ee51bd8ced7`.

```python
jako_dict(self) -> dict
```

Vrátí pět čítačů; jidel je délka seznamu ID.

**Účinky, chyby a čas:** Čistá serializace bez seznamu jednotlivých jídel.

**Návaznosti a ověření:** Monitorové logy a pracovní skript; přesný slovník ověřen.


<a id="symbol-da1010068d87b93b"></a>

### `_cisla`

Identita `SYMBOL-da1010068d87b93b`.

```python
_cisla(ids: Iterable[Optional[int]]) -> set[int]
```

Přeskočí None, ostatní převede int a odstraní duplicity.

**Účinky, chyby a čas:** Čisté; nevaliduje kladnost, bool se převádí a nečíselný text vyvolá ValueError.

**Návaznosti a ověření:** Předvýběr explicitních starých/nových vazeb a ID jídel, poté vlastní SQL filtr účtu a smazání.


<a id="symbol-85b02c11bcd40785"></a>

### `_casy`

Identita `SYMBOL-85b02c11bcd40785`.

```python
_casy(casy: Iterable[Optional[datetime]]) -> list[datetime]
```

Vyřadí None a zachová pořadí ostatních časů.

**Účinky, chyby a čas:** Bez kontroly typu či pásma; opakované časy zde neslučuje.

**Návaznosti a ověření:** Výběrové funkce spojují nalezená ID do množiny.


<a id="symbol-e38de79a5677fd19"></a>

### `_ziva_jidla`

Identita `SYMBOL-e38de79a5677fd19`.

```python
_ziva_jidla(db: AsyncSession, user_id: int, ids: set[int]) -> list[int]
```

Pro neprázdnou množinu ID přečte jen nesmazaná jídla daného účtu a vrátí unikátní vzestupná ID.

**Účinky, chyby a čas:** Čtecí SQL bez commitu; prázdný vstup neprovede dotaz. Chyby SQL propouští.

**Návaznosti a ověření:** Poslední filtr všech běžných přestaveb; pořadí ID nemusí být pořadím času jídla.


<a id="symbol-7104cad5a24ccbb2"></a>

### `jidla_v_okne`

Identita `SYMBOL-7104cad5a24ccbb2`.

```python
jidla_v_okne(db: AsyncSession, user_id: int, t_od: Optional[datetime], t_do: Optional[datetime]) -> list[int]
```

Vrátí nesmazaná jídla účtu s časem v obou inkluzivních mezích; None příslušnou mez vypne.

**Účinky, chyby a čas:** Čtecí SQL, řazení timestamp ASC bez druhého klíče.

**Návaznosti a ověření:** Časové selektory a ruční/týdenní přestavba. Původní SQL ověřeno v RAM včetně hraničních minut, účtu a smazání.


<a id="symbol-bc8087bc627101bc"></a>

### `jidla_zasazena_davkou`

Identita `SYMBOL-bc8087bc627101bc`.

```python
jidla_zasazena_davkou(db: AsyncSession, user_id: int, casy_davek: Iterable[Optional[datetime]], meal_event_ids: Iterable[Optional[int]]=()) -> list[int]
```

Spojí explicitní vazby se všemi jídly od každé dávky minus 240 min do dávky plus maximum 90 min a osobního IOB okna.

**Účinky, chyby a čas:** Načte nejdelší DIA uživatele i při prázdném seznamu časů; opakované SQL výsledky deduplikuje a znovu filtruje živá vlastní jídla.

**Návaznosti a ověření:** Volající předává starý i nový čas opravy. Zachytí i pozdější jídlo, jehož kontext IOB se dávkou změnil.


<a id="symbol-74f0553a93653c47"></a>

### `jidla_zasazena_zachranou`

Identita `SYMBOL-74f0553a93653c47`.

```python
jidla_zasazena_zachranou(db: AsyncSession, user_id: int, casy_zachrany: Iterable[Optional[datetime]]) -> list[int]
```

Spojí jídla v okně každé záchrany minus 240 až plus 90 min.

**Účinky, chyby a čas:** Čtecí SQL, živé vlastní výsledky seřazené podle ID; nepoužívá DIA.

**Návaznosti a ověření:** Rescue invalidace potřebuje aktualizovat akce a výsledek, nikoli doznívání inzulinu.


<a id="symbol-a2db888db57abeb9"></a>

### `jidla_zasazena_zmenou_jidla`

Identita `SYMBOL-a2db888db57abeb9`.

```python
jidla_zasazena_zmenou_jidla(db: AsyncSession, user_id: int, casy_jidla: Iterable[Optional[datetime]], meal_event_ids: Iterable[Optional[int]]=()) -> list[int]
```

Spojí výslovně uvedená jídla a sousedy do čtyř hodin na obě strany od všech předaných časů.

**Účinky, chyby a čas:** Čtecí SQL; starý a nový čas se posuzují odděleně, výsledek je sjednocený a filtrovaný.

**Návaznosti a ověření:** Porce, přesun, smazání i doplnění nového souseda mohou změnit společný kontext historie.


<a id="symbol-953ea5c1ab8b26a3"></a>

### `_reset_vyhodnoceni`

Identita `SYMBOL-953ea5c1ab8b26a3`.

```python
_reset_vyhodnoceni(db: AsyncSession, user_id: int, meal_event_id: int) -> list
```

Načte všechny protokoly účtu navázané na jídlo a přes ORM vymaže jedenáct výsledkových polí; outcome_evaluated nastaví False.

**Účinky, chyby a čas:** Flush bez commitu. Resetuje i více protokolů téhož jídla a zachová ostatní vstupy/metadatové sloupce.

**Návaznosti a ověření:** Práce s identitní mapou předchází přehlédnutí změn při novém výpočtu; v RAM ověřeny duplicity, cizí účet i návrat po rollbacku.


<a id="symbol-f4dd777a962ce93f"></a>

### `_pocet_cekajicich`

Identita `SYMBOL-f4dd777a962ce93f`.

```python
_pocet_cekajicich(db: AsyncSession, user_id: int) -> int
```

Spočítá vlastní protokoly s outcome_evaluated=False a created_at striktně starším než čtyři hodiny vůči nynějšku.

**Účinky, chyby a čas:** Čtecí SQL; NULL outcome_evaluated se nepočítá. Přesná rovnost čtyř hodin ještě nevyhoví.

**Návaznosti a ověření:** Smyčka náhradního vyhodnocení; používá created_at protokolu, nikoli zde samostatný timestamp jídla.


<a id="symbol-d9eab2bb11315058"></a>

### `vyhodnot_cekajici`

Identita `SYMBOL-d9eab2bb11315058`.

```python
vyhodnot_cekajici(db: AsyncSession, user_id: int, max_kol: int=100000) -> int
```

Opakuje společný evaluate_pending_outcomes, dokud ubývá počet starých čekajících protokolů, nejvýše max_kol, výchozí 100000.

**Účinky, chyby a čas:** Delegované zápisy; přičítá návratové počty služby. Při stagnaci či růstu fronty končí, chyby předává volajícímu.

**Návaznosti a ověření:** Záložní cesta jádra při nepřítomném přímém hodnotiteli nebo při resetovat_vyhodnoceni=False; nevrací počet všech pokusů.


<a id="symbol-e3bed0a23f6ba24e"></a>

### `prestav_jidla`

Identita `SYMBOL-e3bed0a23f6ba24e`.

```python
prestav_jidla(db: AsyncSession, user_id: int, meal_event_ids: Iterable[Optional[int]], *, resetovat_vyhodnoceni: bool=True, vyhodnotit: bool=True) -> VysledekPrestavby
```

Pro vlastní živá ID postupně sestaví protokol. Při resetu nejprve vezme sestavovací zámek a vymaže staré výsledky, potom volá builder; následně znovu načte protokoly a případně vyhodnotí starší než čtyři hodiny.

**Účinky, chyby a čas:** Builder sám commituje; druhá fáze má další commit. Chyba jídla zvýší chyb, zkusí rollback a pokračuje. Předvýběr leží mimo catch. None z builderu přeskočí dokončení, případný flush resetu nemusí být commitnut.

**Návaznosti a ověření:** Syntetický builder a hodnotitel izolují orchestrace; skutečné RAM transakce dokládají, že chyba po prvním commitu nevrací starý úspěch k novým vstupům. Klinická pravidla jsou v meal_protocol_service.


<a id="symbol-a5daf4cea7f7f67e"></a>

### `prestav_okno`

Identita `SYMBOL-a5daf4cea7f7f67e`.

```python
prestav_okno(db: AsyncSession, user_id: int, t_od: Optional[datetime], t_do: Optional[datetime], **kw) -> VysledekPrestavby
```

Vybere živá jídla v časovém okně, deleguje jádro s předanými volbami a potom zneplatní protokoly smazaných jídel.

**Účinky, chyby a čas:** Dva průchody DB; zneplatneno je samostatný čítač. Výběrové chyby a chyby mimo vnitřní ochrany může propustit.

**Návaznosti a ověření:** Týdenní monitor, administrátorský backfill a úplný datový skript; None na konci znamená bez horního omezení.


<a id="symbol-f49f9e7d21f51b7f"></a>

### `zneplatnit_protokoly_smazanych_jidel`

Identita `SYMBOL-f49f9e7d21f51b7f`.

```python
zneplatnit_protokoly_smazanych_jidel(db: AsyncSession, user_id: int, t_od: Optional[datetime], t_do: Optional[datetime]) -> int
```

Spojí jídla a protokoly, vybere vlastní smazaná jídla s dosud neprázdným meal_id protokolu a zavolá builder jednou pro každé ID.

**Účinky, chyby a čas:** Čtecí join a delegované zápisy. Výjimku jednotlivého jídla zaloguje a rollbackne; do návratového počtu započte i volání vracející None. Tyto chyby nezvyšují chyb původního souhrnu přestavby.

**Návaznosti a ověření:** Samotné zneplatnění provádí builder. Ověřeny vlastní účty obou tabulek, duplicity a pokračování po injektované chybě.


<a id="symbol-6d891c3f6fe47ad7"></a>

### `_prestav_v_nove_session`

Identita `SYMBOL-6d891c3f6fe47ad7`.

```python
_prestav_v_nove_session(user_id: int, ids: list[int]) -> None
```

Otevře AsyncSessionLocal a spustí prestav_jidla s výchozím resetem a vyhodnocením; zaznamená souhrn.

**Účinky, chyby a čas:** Samostatná session, delegované commity, bez vlastního catch.

**Návaznosti a ověření:** Cíl fire-and-forget po přesunu většího výběru na pozadí. Neobdrží volby původního inline požadavku.


<a id="symbol-fa7413b07c6c124a"></a>

### `_na_pozadi`

Identita `SYMBOL-fa7413b07c6c124a`.

```python
_na_pozadi(user_id: int, ids: list[int], duvod: str) -> None
```

Obalí novou session pomocí fire_and_forget, vytvoří úlohu asyncio a zaloguje důvod i počet ID.

**Účinky, chyby a čas:** Plánování v paměti procesu; neukládá trvalý job ani stav dokončení pro klienta. Chyba samotného create_task může vystoupat do post-commit wrapperu.

**Návaznosti a ověření:** Týdenní přestavba je omezená pojistka, nikoli obnova libovolně starého importu. V testu úloha proběhla okamžitým explicitním adaptérem.


<a id="symbol-c34bfeea3ad008be"></a>

### `_bezpecne`

Identita `SYMBOL-c34bfeea3ad008be`.

```python
_bezpecne(db: AsyncSession, user_id: int, ids: list[int], duvod: str, **kw) -> Optional[VysledekPrestavby]
```

Prázdnému výběru vrátí nulový souhrn. Nejvýše 30 ID zpracuje inline s předanými volbami; více naplánuje na pozadí a vrátí None.

**Účinky, chyby a čas:** Sama nemá catch. Při přesunu na pozadí se kw nepředávají, takže reset=False a vyhodnotit=False se ztratí.

**Návaznosti a ověření:** Doloženo na původních wrapperových tělech: 30 položek bez hodnocení, 31 položek s výchozím resetem a hodnotitelem. Počet posuzuje před případnou deduplikací v jádře.


<a id="symbol-d878026d8783ac62"></a>

### `prestav_po_zmene_davky`

Identita `SYMBOL-d878026d8783ac62`.

```python
prestav_po_zmene_davky(db: AsyncSession, user_id: int, casy_davek: Iterable[Optional[datetime]], meal_event_ids: Iterable[Optional[int]]=(), *, duvod: str='davka', jen_existujici: bool=False) -> Optional[VysledekPrestavby]
```

Vybere jídla z obou časů/vazeb dávky; s jen_existujici je omezí na ta, která už mají protokol, a zvolí inline/pozadí.

**Účinky, chyby a čas:** Běžnou výjimku zachytí, zaloguje, zkusí rollback a vrátí None. Volá se až po uložení dávky. Filtr existence není databázové unique omezení ani atomická ochrana proti závodu.

**Návaznosti a ověření:** Inzulinové mutace, potvrzení návrhu, sync a dodatečné IOB invalidace. None znamená naplánováno i zachycené selhání; nerozlišuje je návratový typ.


<a id="symbol-5452d4e94d05bc4c"></a>

### `prestav_po_zmene_jidla`

Identita `SYMBOL-5452d4e94d05bc4c`.

```python
prestav_po_zmene_jidla(db: AsyncSession, user_id: int, casy_jidla: Iterable[Optional[datetime]], meal_event_ids: Iterable[Optional[int]]=(), *, duvod: str='jidlo') -> Optional[VysledekPrestavby]
```

Vybere jídlo a okolí ±4 h od starého/nového času a deleguje bezpečně obalenou přestavbu.

**Účinky, chyby a čas:** Běžnou výjimku loguje, zkusí rollback a vrátí None; počáteční uložení musí být commitnuté před voláním.

**Návaznosti a ověření:** Editace porce/času a smazání jídla; původní wrapper ověřen i při selhání počátečního SQL.


<a id="symbol-65ae978f2cf4d0f3"></a>

### `po_zalozeni_jidel`

Identita `SYMBOL-65ae978f2cf4d0f3`.

```python
po_zalozeni_jidel(db: AsyncSession, user_id: int, meal_event_ids: Iterable[Optional[int]], *, duvod: str='nove_jidlo') -> Optional[VysledekPrestavby]
```

Živá nová jídla sestaví s volbami bez resetu a hodnocení; potom přestaví ostatní sousedy ±4 h s běžnými výchozími volbami.

**Účinky, chyby a čas:** Souhrny spojí jen pokud obě větve vrátí skutečný výsledek. Pozadí může znamenat None nebo pouze částečný inline souhrn; výjimky loguje a rollbackne.

**Návaznosti a ověření:** Create, duplicate a starší sync push. Neomezuje změnu historie jen na novou položku; soused může sdílet dávku. Limit pozadí se vyhodnocuje pro obě skupiny samostatně.


<a id="symbol-9e67e396d0aa12b4"></a>

### `VysledekPrehodnoceni`

Identita `SYMBOL-9e67e396d0aa12b4`.

```python
VysledekPrehodnoceni()
```

Dataclass počtu resetovaných/přehodnocených protokolů a četností stavů hodnotitele.

**Účinky, chyby a čas:** Čítače jsou v paměti; následný rollback jejich hodnoty nevrací.

**Návaznosti a ověření:** Souhrn ručního přehodnocení se nesmí chápat jako počet zaručeně uložených výsledků.


<a id="symbol-c8f9d3d0414bdce1"></a>

### `VysledekPrehodnoceni.pocet`

Identita `SYMBOL-c8f9d3d0414bdce1`.

```python
pocet(self, *stavy: str) -> int
```

Sečte četnosti všech předaných stavů, chybějící má nulu.

**Účinky, chyby a čas:** Čisté int převody, opakovaný název se započte opakovaně.

**Návaznosti a ověření:** Router spojuje úspěch a neúspěch do reevaluated a nelze posoudit vrací zvlášť.


<a id="symbol-4bddf3a5c0fb2910"></a>

### `prehodnot_protokoly`

Identita `SYMBOL-4bddf3a5c0fb2910`.

```python
prehodnot_protokoly(db: AsyncSession, user_id: int, *, vse: bool, now: Optional[datetime]=None) -> VysledekPrehodnoceni
```

Vybere podle ID staré vlastní protokoly: při vse=True všechny, jinak pouze již vyhodnocené s success NULL. Bez sestavení vstupů je po jednom předá společnému hodnotiteli.

**Účinky, chyby a čas:** Při vse resetuje jedenáct polí; commit po každém protokolu, chyba zvýší stav chyba a rollbackne. Čítače a stav přičte před commitem, takže při jeho selhání mohou nadhodnotit uložené výsledky. Závěrečný commit leží mimo catch.

**Návaznosti a ověření:** Dva režimy ruční API operace; původní SQL a commit/rollback vykonány, hodnotitel nahrazen. Reset_null nepřidává nehodnotitelný protokol do čekající fronty.


## `backend/tasks/meal_protocol_rebuild_monitor.py` — celý modul


<a id="symbol-603c8cc7c59268bc"></a>

### `_aktivni_uzivatele`

Identita `SYMBOL-603c8cc7c59268bc`.

```python
_aktivni_uzivatele(session_factory: Callable) -> list[int]
```

Otevře session a přečte ID účtů s is_active=True.

**Účinky, chyby a čas:** Čtecí SQL, bez explicitního řazení; nevybírá podle posledního přihlášení nebo dostupnosti jídel.

**Návaznosti a ověření:** Výchozí seznam účtů týdenní úlohy, původní dotaz ověřen na syntetických účtech.


<a id="symbol-958451138d3fdbf7"></a>

### `_prestav_vsechny`

Identita `SYMBOL-958451138d3fdbf7`.

```python
_prestav_vsechny(session_factory: Callable, user_ids: Optional[Iterable[int]]=None) -> int
```

Pro předaná ID nebo aktivní účty otevře postupně samostatné session a přestaví jídla od nynějška minus 14 dní bez horní meze.

**Účinky, chyby a čas:** Částečné výsledky se průběžně ukládají; chyba účtu nezastaví další. Pokud některý souhrn má chyb nebo vyletí výjimka, na konci vyvolá RuntimeError s počtem dotčených účtů.

**Návaznosti a ověření:** Dohled pak hlásí chybu i když část práce uspěla. Automatická pojistka nepokrývá celou starší historii.


<a id="symbol-e640f303b35439e5"></a>

### `jeden_tik`

Identita `SYMBOL-e640f303b35439e5`.

```python
jeden_tik(session_factory: Optional[Callable]=None, user_ids: Optional[Iterable[int]]=None) -> int
```

Nahlásí tick, určí session factory, spustí všechny účty a při úspěchu uloží processed jako počet přestavěných jídel.

**Účinky, chyby a čas:** Chyby hlavní práce zachytí, zapíše record_error a vrátí 0; nevrací tím už dokončené commity. Počáteční record_tick je mimo try, takže komentář „nikdy nevyhodí“ není absolutní ochrana všech závislostí.

**Návaznosti a ověření:** Ruční či plánované jedno spuštění; synteticky ověřen sukces, dílčí chyba i běžná výjimka jednoho účtu.


<a id="symbol-4152b4c420d925eb"></a>

### `schedule_meal_protocol_rebuild_monitor`

Identita `SYMBOL-4152b4c420d925eb`.

```python
schedule_meal_protocol_rebuild_monitor()
```

Při startu zaznamená tick, počká 900 s a do ukončení scheduleru opakuje běh s následným čekáním 604800 s.

**Účinky, chyby a čas:** Je-li dostupný a přiřazený scheduler lock, běží jen držitel; zamknutý běh přeskočí. Importní chyba či chybějící mapování dovolí běh bez zámku; chyba lock bloku se hlásí do dohledu.

**Návaznosti a ověření:** Nejde o pevný den v týdnu: interval začíná po práci, restart znovu odloží první běh o 15 minut. Ověřeny větve lock získán/obsazen/chybný/nenamapovaný s řízeným čekáním, nikoli reálný souběh PostgreSQL.
