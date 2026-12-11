# Úplná přestavba historie: reference provozního skriptu

[Reference](../README.md) · [Výklad a souvislosti](../../provoz/prestavba-historie-jidel.md)

Vlastník: provozní správce historie jídel. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

75 kontrol vykonalo původní funkce, porovnávání a formátování. SQL výsledky, transakce, session, engine a klinické služby nahradily explicitní paměťové záznamníky. Neprovedl se žádný SQL příkaz, připojení ke skutečné databázi ani spuštění produkčního skriptu. Ověření pořadí volání není integrační důkaz PostgreSQL savepointů.


## `backend/scripts/prestavba_historie_jidel.py` — celý modul


<a id="symbol-448715c2649781c5"></a>

### `_otisk_protokolu`

Identita `SYMBOL-448715c2649781c5`.

```python
_otisk_protokolu(session: AsyncSession, uid: int) -> dict[int, tuple]
```

Načte nejnovější protokol každého vlastního jídla podle nejvyššího ID a vrátí bucket IOB, sdílení, success a outcome_evaluated.

**Účinky, chyby a čas:** Čtecí PostgreSQL DISTINCT ON; bool převod sdílení/hodnocení sjednotí NULL s False, success zachová NULL.

**Návaznosti a ověření:** Otisk před/po pro souhrn změn; vlastní SQL jen přečteno, původní převod výsledkových řádků vykonán s náhradou.


<a id="symbol-e67da99fbd899fda"></a>

### `_zmeny_protokolu`

Identita `SYMBOL-e67da99fbd899fda`.

```python
_zmeny_protokolu(pred: dict[int, tuple], po: dict[int, tuple]) -> dict
```

U jídel přítomných před i po počítá změnu IOB bucketu, sdílení a dvojice výsledkových flagů; zvlášť počítá nová ID.

**Účinky, chyby a čas:** Čisté porovnání tuple. Zmizelé protokoly nemají zvláštní počet a do změn společných ID nevstupují.

**Návaznosti a ověření:** Řádek N1 ve výpisu; ověřena současná změna všech tří oblastí, nové i chybějící ID.


<a id="symbol-4c6b08d35af20be2"></a>

### `_c1`

Identita `SYMBOL-4c6b08d35af20be2`.

```python
_c1(session: AsyncSession, uid: int) -> dict
```

Převede jediný výsledkový řádek agregace C-1 na slovník celých čísel, prázdné hodnoty nahradí nulou.

**Účinky, chyby a čas:** Čtecí SQL nad jídly, dávkami a protokoly; agreguje i více protokolů téhož jídla pomocí bool_or.

**Návaznosti a ověření:** Kontrola pokrytí vlastní dávkou, hodnocení, IOB bucketu a duplicit. Filtry SQL vysvětluje provozní kapitola; PostgreSQL agregace nebyla vykonána.


<a id="symbol-cf80c90e6b10eb26"></a>

### `_c2`

Identita `SYMBOL-cf80c90e6b10eb26`.

```python
_c2(session: AsyncSession, uid: int) -> dict[int, tuple[str, int]]
```

Načte počet použitelných protokolů jednotlivých katalogových jídel a vrátí mapu ID → název/počet.

**Účinky, chyby a čas:** Čtecí SQL, NULL počet převede na nulu. Počítá řádky protokolů, nikoli nutně odlišné jídelní události před sloučením duplicit.

**Návaznosti a ověření:** Změna prahu historie a žebříček největších rozdílů; nejde o úplný filtr skutečného kalkulátoru.


<a id="symbol-13592a5d208a82f9"></a>

### `_zmena_zdroje`

Identita `SYMBOL-13592a5d208a82f9`.

```python
_zmena_zdroje(pred: dict, po: dict) -> list[dict]
```

Pro sjednocení katalogových ID v obou stavech zjistí překročení prahu tří použitelných protokolů v obou směrech.

**Účinky, chyby a čas:** Čisté; chybějící strana má počet nula, jméno preferuje nový stav a výstup řadí podle ID.

**Návaznosti a ověření:** Orientační historie/gramy ve výpisu. Vlastní návrh dávky dál vybírá kalkulátor podle dalších podmínek.


<a id="symbol-d65ae8d02db4ea44"></a>

### `_nejvic_ziskaji`

Identita `SYMBOL-d65ae8d02db4ea44`.

```python
_nejvic_ziskaji(pred: dict, po: dict, n: int=15) -> list[tuple]
```

Vrátí nejvýše n změněných počtů jako rozdíl, jméno, před a po; výchozí n=15.

**Účinky, chyby a čas:** Čisté; řadí sestupně podle absolutní změny a pak názvu. Zahrnuje ztráty i zisky, záporné n neodmítá a má běžný význam řezu Pythonu.

**Návaznosti a ověření:** Doplňkový výpis C-2, jeho název neznamená jen zlepšení.


<a id="symbol-904d787be8a6492b"></a>

### `_nejvic_ziskaji.lambda#1`

Identita `SYMBOL-904d787be8a6492b`.

```python
lambda r
```

Vytvoří řadicí dvojici záporné absolutní změny a názvu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stejně velký zisk a ztrátu seřadí podle jména.


<a id="symbol-a28312ad461e297d"></a>

### `_parametry_rezimu`

Identita `SYMBOL-a28312ad461e297d`.

```python
_parametry_rezimu(rezim: str) -> dict
```

Mapuje čtyři přesné názvy režimů na skryté parametry detektoru: historická křivka a brány, jednotlivé mezivrstvy nebo prázdný slovník pro dnešní default.

**Účinky, chyby a čas:** Bez DB; neznámý název ValueError. Režim produkce je historický štítek skriptu, nikoli zjištění verze právě nasazeného serveru.

**Návaznosti a ověření:** Původní mapování vykonáno se zástupcem staré křivky; běžná aplikace tyto porovnávací přepínače nepředává.


<a id="symbol-47d3f7806e1ccb1d"></a>

### `_pizza_prehled`

Identita `SYMBOL-47d3f7806e1ccb1d`.

```python
_pizza_prehled(session: AsyncSession, uid: int, *, rezim: str) -> dict[int, dict]
```

Pro vlastní katalogová jídla s vyhodnocenými protokoly zavolá měřený detektor ve zvoleném režimu, načte ruční deklaraci a sladí je přes delayed_absorption.reconcile.

**Účinky, chyby a čas:** Čtecí SQL a delegované čtení. Vrátí nabídku, čas, velikost druhé dávky, počet vzorků, četnost a příznak ruční volby; i ruční False je ruční zadání.

**Návaznosti a ověření:** Dávka zde není přepočtena na porci. Ověřen wrapper se syntetickou detekcí/deklarací, nikoli detektor samotný.


<a id="symbol-1190b25a980fe4ee"></a>

### `_ukazane_cislo`

Identita `SYMBOL-1190b25a980fe4ee`.

```python
_ukazane_cislo(z: dict | None)
```

Vrátí dose pouze při přítomném záznamu a detected=True, jinak None.

**Účinky, chyby a čas:** Čisté, číselná validace není součástí helperu.

**Návaznosti a ověření:** Odlišuje změnu skutečně zobrazovaného čísla od skryté hodnoty detektoru.


<a id="symbol-dbc5264c2ba8871e"></a>

### `_o94_klic`

Identita `SYMBOL-dbc5264c2ba8871e`.

```python
_o94_klic(z: dict | None) -> tuple
```

Vytvoří klíč nabídka, delay a zobrazované číslo.

**Účinky, chyby a čas:** Čisté; delay zahrne i při detected=False. Četnost ani počet vzorků do klíče nevstupují.

**Návaznosti a ověření:** Určuje, zda se katalogové jídlo objeví v hlavním seznamu změn rozpoznání.


<a id="symbol-32028297315673d0"></a>

### `_zmena_cisla`

Identita `SYMBOL-32028297315673d0`.

```python
_zmena_cisla(pred: dict | None, vrstvy: dict[str, dict | None]) -> dict | None
```

Pokud se změnilo konečné zobrazované číslo, rozloží přechody na přestavbu dat a tři vrstvy detekce. Změnu surové dávky uzná při přestavbě dat nebo při O102 s jiným počtem vzorků; ostatní označí chyba.

**Účinky, chyby a čas:** Čisté, vrací None při stejné konečné viditelné hodnotě. Při pouhém ukázání/skrytí stejné dávky vrátí vysvětlení bez chyby. Změna počtu vzorků je zde evidenční heuristika, ne klinický důkaz.

**Návaznosti a ověření:** Výpis přidá varování, ale samotný návrat chyba=True automaticky nepřeruší ostrou transakci. Hraniční kombinace skutečně vykonány.


<a id="symbol-fc5886c37e004451"></a>

### `_zmena_cisla.u`

Identita `SYMBOL-fc5886c37e004451`.

```python
u(x)
```

Naformátuje hodnotu jako přibližné U nebo pomlčku pro None.

**Účinky, chyby a čas:** Čistý lokální formatter.

**Návaznosti a ověření:** Vysvětlení rozdílu druhé dávky; číslo není nově vypočteno tímto formatterem.


<a id="symbol-485f04d45ae19211"></a>

### `_zmena_o94`

Identita `SYMBOL-485f04d45ae19211`.

```python
_zmena_o94(pred: dict, vrstvy: dict[str, dict]) -> list[dict]
```

Pro katalogová jídla se změněným klíčem sestaví původní stav, mezivrstvu O94, konečný stav, příčiny a rozpad změny čísla.

**Účinky, chyby a čas:** Čisté, řazení podle ID. Změna samotné četnosti či vzorků bez změny klíče se nevypíše; mezivrstvy samy bez konečné změny také ne.

**Návaznosti a ověření:** Srovnání historického režimu před přestavbou s aktuálním defaultem po přestavbě; název zůstává kompatibilní s rozšířenými vrstvami.


<a id="symbol-c9862b896cf375fe"></a>

### `_o94_text`

Identita `SYMBOL-c9862b896cf375fe`.

```python
_o94_text(z: dict) -> str
```

Vytvoří čitelný řádek nabídky, času, dávky, četnosti a příčin; podle potřeby doplní mezivrstvu, ruční přednost, dopad na ISF a nevysvětlenou změnu čísla.

**Účinky, chyby a čas:** Čisté formátování. Textové varování neprovádí rollback ani přepočet ISF.

**Návaznosti a ověření:** Správce musí číst obsah výpisu; ukázky s ruční False, skrytím a změnou vrstvy ověřeny.


<a id="symbol-39be07a64ae260a4"></a>

### `_o94_text.ano`

Identita `SYMBOL-39be07a64ae260a4`.

```python
ano(x)
```

Vrátí ANO nebo NE podle pravdivosti detected.

**Účinky, chyby a čas:** Čistý formatter.

**Návaznosti a ověření:** Původní, konečný i mezivrstvový výpis nabídky.


<a id="symbol-6acaf0c5a69c51bb"></a>

### `_o94_text.cas`

Identita `SYMBOL-6acaf0c5a69c51bb`.

```python
cas(x)
```

Formátuje delay v minutách, při None pomlčku.

**Účinky, chyby a čas:** Čisté, i nula se zobrazí jako čas.

**Návaznosti a ověření:** Nezjišťuje dostupnost nebo doručení skutečné notifikace.


<a id="symbol-a60910d7960f3572"></a>

### `_o94_text.davka`

Identita `SYMBOL-a60910d7960f3572`.

```python
davka(x)
```

Při skryté nabídce vrátí pomlčku, při zobrazené číselnou dávku nebo text bez čísla.

**Účinky, chyby a čas:** Čisté; text „změř se“ je převzatý výstup skriptu, ne nové doporučení dokumentace.

**Návaznosti a ověření:** Pomáhá odlišit žádnou nabídku od nabídky bez spočteného množství.


<a id="symbol-1f3793c2cc95ae8f"></a>

### `_uzivatele`

Identita `SYMBOL-1f3793c2cc95ae8f`.

```python
_uzivatele(conn: AsyncConnection) -> list[int]
```

Vybere odlišná ID účtů s alespoň jedním nesmazaným jídlem a seřadí je.

**Účinky, chyby a čas:** Čtecí SQL; nefiltruje is_active ani datum posledního použití.

**Návaznosti a ověření:** Výchozí rozsah úplného skriptu se liší od aktivních účtů týdenního monitoru.


<a id="symbol-f639c28ff00283a8"></a>

### `_zalohuj`

Identita `SYMBOL-f639c28ff00283a8`.

```python
_zalohuj(conn: AsyncConnection, vypis: Callable) -> str
```

Vytvoří celotabulkovou kopii meal_protocols pojmenovanou UTC časem a vypíše počet řádků.

**Účinky, chyby a čas:** PostgreSQL CREATE TABLE AS, bez samostatného commitu; při kolizi názvu hledá příponu od _2. Kopíruje i jiné účty než vybrané, ale nekopíruje všechny související tabulky ani jejich obnovovací postup.

**Návaznosti a ověření:** Probíhá před vnitřním savepointem, zůstane po úspěšném nanečisto s vnějším commitem. Při výjimce vnější transakce vrátí i tuto kopii.


<a id="symbol-27824a4a0de6e965"></a>

### `_archiv_duplicit`

Identita `SYMBOL-27824a4a0de6e965`.

```python
_archiv_duplicit(session: AsyncSession, souhrn: dict) -> str
```

Vytvoří nejvýše jednu archivní tabulku za běh, prázdnou kopii protokolů s poli sloucen_do a bolus_suggestions_ids.

**Účinky, chyby a čas:** PostgreSQL DDL v transakci; unikátní časový název s příponou při kolizi. Pokud souhrn už obsahuje jméno, další SQL nedělá.

**Návaznosti a ověření:** Sloučení duplicit archivuje celé staré řádky a informace k obnově vazeb. Nanečisto se tento archiv rollbackne.


<a id="symbol-77f11137be07f650"></a>

### `_sloucit_duplicity`

Identita `SYMBOL-77f11137be07f650`.

```python
_sloucit_duplicity(session: AsyncSession, uid: int, souhrn: dict, vypis: Callable) -> list[dict]
```

Pro starší duplicitní protokoly účtu ponechá nejvyšší ID každého jídla, archivuje odstraněné řádky a ID odkazujících návrhů, ověří počet, přepojí návrhy a odstraní staré protokoly.

**Účinky, chyby a čas:** Zápis SQL, bez vlastního commitu. Při rozdílném archivním počtu vyvolá RuntimeError před UPDATE/DELETE. Vnitřní výběr max ID vychází z meal_event_id bez dalšího filtru uživatele, předpokládá konzistentní vlastnictví vazeb.

**Návaznosti a ověření:** Původní pořadí příkazů a vázané parametry ověřeny záznamníkem; PostgreSQL ARRAY/ANY/DDL ani skutečná obnova nevykonány.


<a id="symbol-3bd03759e0fadd21"></a>

### `prestavba`

Identita `SYMBOL-3bd03759e0fadd21`.

```python
prestavba(conn: AsyncConnection, *, ostre: bool, zaloha: bool, user_ids: Optional[Iterable[int]]=None, vypis: Callable[[str], object]=print) -> dict
```

Ověří podmínku ostrého běhu se zálohou, připraví rozsah účtů a uvnitř savepointu spojí duplicity, celou přestavbu, souhrny a porovnání detekčních vrstev.

**Účinky, chyby a čas:** AsyncSession používá join_transaction_mode=create_savepoint a expire_on_commit=False. Nanečisto vrátí vnitřní savepoint, ostře jej uvolní; vnější commit dělá volající. Propagovaná BaseException zavře session a vrátí aktivní savepoint.

**Návaznosti a ověření:** Dílčí v.chyb ani nevysvětlená změna čísla nejsou podmínkou odmítnutí commitu. Obě situace byly na původním těle synteticky doloženy až k uvolnění savepointu.


<a id="symbol-78c1ba5a25a99ed0"></a>

### `_hlavni`

Identita `SYMBOL-78c1ba5a25a99ed0`.

```python
_hlavni(args: argparse.Namespace) -> int
```

Otevře spojení a vnější transakci, zavolá prestavba s CLI volbami, při výjimce rollbackne a znovu vyvolá chybu, jinak commitne a dispose engine.

**Účinky, chyby a čas:** Databázové I/O. Výjimka přeskočí závěrečné dispose, spojení ale obaluje kontextový správce. Prázdný args.uzivatel se převádí na výchozí rozsah účtů.

**Návaznosti a ověření:** V dokumentační kontrole použit výhradně falešný engine; původní aplikační database se neimportovala.


<a id="symbol-54ea21338a01b3d0"></a>

### `_spust`

Identita `SYMBOL-54ea21338a01b3d0`.

```python
_spust(args: argparse.Namespace) -> int
```

Provede asynchronní hlavní funkci přes asyncio.run a vrátí její návratový kód.

**Účinky, chyby a čas:** V ostrém programu zakládá event loop; výjimky propouští.

**Návaznosti a ověření:** Synchronní CLI vstup. V dokumentaci nahrazen pouze runner pro okamžitě dokončené syntetické coroutines.


<a id="symbol-3b0f792b14af44e5"></a>

### `main`

Identita `SYMBOL-3b0f792b14af44e5`.

```python
main(argv: Optional[list[str]]=None) -> int
```

Parsuje --nanecisto, --zaloha, --ostre a opakovatelné celočíselné --uzivatel. Současné nanečisto/ostře a ostrý běh bez zálohy odmítne kódem 2; jinak spustí práci.

**Účinky, chyby a čas:** CLI výstup, DB až delegací. Opakovaná stejná ID nededuplikuje a nevyžaduje jejich kladnost. Samotné --nanecisto není další odlišná větev proti výchozímu režimu.

**Návaznosti a ověření:** Ověřeny konflikty přepínačů, odmítnutí i dvě provedení stejného uživatele. Žádná původní produkční CLI se skutečnou konfigurací spuštěna nebyla.
