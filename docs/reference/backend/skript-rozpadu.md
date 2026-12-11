# Skript doplnění rozpadu historie

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Všech devět symbolů provozního skriptu má významový popis. [Provozní průchod](../../provoz/doplneni-rozpadu.md) vysvětluje výběr a rozdíl mezi návratem nanečisto, částečným úspěchem a uložením. 54 kontrol vykonalo původní těla s výslovnými náhradami databáze, transakcí a načtení podkladů; žádná skutečná přestavba neproběhla.

## `backend/scripts/prestavba_rozpadu_historie.py` — celý modul

<a id="symbol-54cfc787527f22ef"></a>

### `souhrn_jidla`

Identita `SYMBOL-54cfc787527f22ef`.

```python
souhrn_jidla(protokoly: list, catalog_portion_value: float | None) -> dict
```

Sestaví srovnání dnešního průměru prvních vlastních dávek s novým mediánem jídelní složky pro jedno katalogové jídlo. Z již vybraných protokolů ponechá ty s akcí this_meal a prvních nejvýše 30 v dodaném pořadí.

**Účinky, chyby a čas:** První vlastní dávky normalizuje na katalogovou porci, vypočítá průměr zaokrouhlený na dvě místa a nový medián deleguje do historie_rozpad. Sama nekontroluje úspěch, sdílený bolus, datum ani skupinu IOB. Pokud mediánový helper vrátí None, nahradí ho prázdným slovníkem: při všech chybějících rozpadech ztratí jejich počet a vypíše bez_rozpadu=0. Chybné akce mohou propagovat výjimku.

**Návaznosti a ověření:** Ověřeny původní normalizační, dávkové a mediánové helpery: porce, limit po filtru, pořadí, výběr jen vlastní dávky, částečně i zcela chybějící rozpad. Výsledek je diagnostické srovnání, nikoli přepsání návrhu dávky.

<a id="symbol-04d78eaf7a9f9592"></a>

### `_uzivatele`

Identita `SYMBOL-04d78eaf7a9f9592`.

```python
_uzivatele(session: AsyncSession) -> list[int]
```

Získá různé user_id z tabulky protokolů, vynechá NULL a vrátí vzestupně seřazený seznam. Zahrne každého s protokolem, nikoli pouze uživatele s úspěšným jídlem.

**Účinky, chyby a čas:** Čte jednu SQL projekci DISTINCT; bez zápisu, bez filtru aktivity uživatele. SQL chyby propaguje. Skutečně vybraný seznam může být prázdný.

**Návaznosti a ověření:** Původní SQL sestaveno nad minimálním ORM, řádky výslovně nahrazeny. Ověřeny NULL, řazení a DISTINCT; skutečná databáze nebyla dotázána.

<a id="symbol-88e574684ceb3df8"></a>

### `_rozloz_uzivatele`

Identita `SYMBOL-88e574684ceb3df8`.

```python
_rozloz_uzivatele(session: AsyncSession, uid: int) -> dict
```

Pro daného uživatele spojí protokoly s nesmazanými událostmi jídel a ponechá nejnovější protokol každé události. Pro každý načte první vlastní dávku, spočítá rozpad ze zaznamenaného CGM/IOB/trendu a nastaví sedm polí.

**Účinky, chyby a čas:** Výběr nevyžaduje úspěch ani vyhodnocení. Načtení dávky a výpočet jsou uvnitř savepointu, vlastní nastav_rozpad až po jeho ukončení. Exception kolem těchto kroků zvýší chyb, vypíše omezený detail a pokračuje. None rozpad vymaže všech sedm polí a zvýší bez_vlastni_davky. Na konci flush; jeho chyba už propaguje. Čítače nejsou závazkem úspěšného commitu.

**Návaznosti a ověření:** Původní orchestrace, setter a SQL podmínka nejnovějšího protokolu vykonány s explicitními náhradami session, výsledků a výpočtu rozpadu. Ověřen pokračující průchod po chybě, vymazání polí a pořadí setteru vůči savepointu. Náhradní savepoint nedokládá chování PostgreSQL při flush.

<a id="symbol-79e8c52ab06fe9e2"></a>

### `_souhrn_po_jidlech`

Identita `SYMBOL-79e8c52ab06fe9e2`.

```python
_souhrn_po_jidlech(session: AsyncSession, uid: int) -> list[dict]
```

Vybere úspěšné vyhodnocené nesdílené protokoly s katalogovým meal_id, vždy jen nejnovější pro událost. Seřadí je od nejnovějších podle created_at a id, seskupí podle katalogového jídla, doplní jméno a katalogovou porci a zavolá souhrn_jidla.

**Účinky, chyby a čas:** Na rozdíl od osobního návrhu nerozděluje podle skupiny IOB. Při prázdném výběru nečte katalog. Chybějící katalog má náhradní název jídlo ID a neznámou porci. Jídla bez vlastní dávky se do výsledku nedostanou. Výsledky řadí podle počtu použitých podání sestupně; SQL/normalizační chyby propagují.

**Návaznosti a ověření:** Původní tělo a lambda vykonány s řízenými SQL výsledky; ověřeny prázdná větev, dvě čtení, filtry, náhradní katalog a řazení. Nejde o shodný výběr jako karta konkrétního návrhu.

<a id="symbol-a724d311aab47f60"></a>

### `_souhrn_po_jidlech.lambda#1`

Identita `SYMBOL-a724d311aab47f60`.

```python
lambda x
```

Vrací záporný počet podání a tím při vzestupném sort vytvoří pořadí jídel od nejvyššího počtu.

**Účinky, chyby a čas:** Nemění počty ani nerozhoduje o kvalitě výsledku. Při rovnosti stabilní sort ponechá předchozí pořadí skupin odvozené z výběru protokolů.

**Návaznosti a ověření:** Vykonáno v původním souhrnu; příklad se dvěma a jedním podáním ověřil pořadí.

<a id="symbol-312826bb058e516d"></a>

### `_f`

Identita `SYMBOL-312826bb058e516d`.

```python
_f(x) -> str
```

Formátuje nepřítomnou hodnotu jako dlouhou pomlčku a číselnou hodnotu na dvě desetinná místa s tečkou.

**Účinky, chyby a čas:** Jde o text konzolového výpisu, nikoli jazykové formátování HTML reportu. Nečíselný nenulový vstup může formátováním chybovat; nepřevádí řetězce ani nevaliduje jednotky.

**Návaznosti a ověření:** Původní funkce ověřena pro None a 2,5. Používá ji tabulka průměru a mediánu.

<a id="symbol-5f58d8037f03f28b"></a>

### `prestavba`

Identita `SYMBOL-5f58d8037f03f28b`.

```python
prestavba(session: AsyncSession, *, apply: bool, user_ids: Optional[Iterable[int]]=None, vypis: Callable[[str], object]=print) -> dict
```

Projde výslovně předané identifikátory uživatelů, nebo si je zjistí z protokolů. U každého provede rozpad a poté souhrn podle jídel; vypíše stav a tabulku a vrátí strukturovaný přehled.

**Účinky, chyby a čas:** Parametr apply zde určuje pouze nadpis. Jádro samo necommitne ani nevrátí transakci. Prázdný explicitní seznam zpracuje nikoho; opakovaná ID se nededuplikují, ale stejný klíč souhrnu se při dalším průchodu přepíše. Čítač chyb nepřerušuje práci. Výjimka vyššího kroku propaguje volajícímu.

**Návaznosti a ověření:** Ověřeny automatický výběr, prázdný seznam a absence commit/rollback uvnitř jádra. Vložený vypis řídí běžné výpisy této funkce; varování jednotlivých protokolů uvnitř _rozloz_uzivatele používá vlastní print.

<a id="symbol-f611e9ab0bea45f7"></a>

### `_hlavni`

Identita `SYMBOL-f611e9ab0bea45f7`.

```python
_hlavni(args: argparse.Namespace) -> int
```

Otevře session, předá volby jádru a po úspěšném návratu rozhodne o transakci: apply provede commit a vypíše ZAPSÁNO, jinak rollback a oznámení nanečisto. Po ukončení session uvolní engine a vrátí nulu.

**Účinky, chyby a čas:** Zachytí BaseException z jádra i commitu, provede rollback a výjimku znovu vyvolá. Zachycené per-protokolové chyby jádro vrací jako statistiku, proto i chyb>0 může skončit commitem a kódem 0. Dispose je až za blokem session; při propagované chybě se na něj nedojde. Výpis úspěchu nevypovídá o všech protokolech.

**Návaznosti a ověření:** Původní wrapper vykonán s čistě náhradním enginem/session i jádrem s původními funkcemi. Ověřen dry-run, částečný úspěch, chyba flush a chyba commitu. Žádná skutečná transakce nebo zásah do aplikace neproběhl.

<a id="symbol-3d18950238589f93"></a>

### `main`

Identita `SYMBOL-3d18950238589f93`.

```python
main(argv: Optional[list[str]]=None) -> int
```

Zpracuje přepínače dry-run, apply a opakovatelný celočíselný uzivatel. Kombinaci apply a dry-run odmítne návratovým kódem 2, jinak spustí asynchronní _hlavni.

**Účinky, chyby a čas:** Bez přepínačů je apply=False, tedy nanečisto. Argparse odmítá nečíselné ID; pozitivitu ani jedinečnost ID tato vrstva nekontroluje. Vrací výsledek _hlavni a nezachytává jeho výjimky. Import celého provozního modulu by navíc registroval všechny aplikační modely; v ověření byl tento import vynechán.

**Návaznosti a ověření:** Původní parser ověřen s náhradním async cílem: konflikt, výchozí režim, opakovaná ID a neplatný text. Skutečný CLI skript ani jeho databázové závislosti nebyly spuštěny.
