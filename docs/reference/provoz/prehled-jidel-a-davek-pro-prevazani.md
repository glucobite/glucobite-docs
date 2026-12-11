# Přehled jídel a dávek před ručním převázáním

[Reference](../README.md) · [Párování dávek](../../technika/parovani-davek.md) · [Serverové modely](../backend/modely.md)

**Vlastník oblasti:** vývoj / provozní přehled vazeb jídel a dávek.

Skript `backend/scripts/list_meals_doses_for_relink.py` sestavuje textový přehled jídel, časově blízkých rychlých dávek a existujících vazeb pro zvolený účet. Výstup rozlišuje volného kandidáta, více možností a absenci volné dávky. Sám vazby nepřidává ani nepřevazuje. Jeho softwarová kategorie „jednoznačné“ není klinické doporučení ani oprávnění provést změnu.

Tato reference vychází z celého současného souboru o 142 řádcích, přečteného k 6. listopadu 2026. Zdrojový otisk je `55a1a7cc36aad0bed1c37aceee32989eb26e9182e282f9bb066d666c93ffe0ca`. Popis zahrnuje čtyři vlastní funkce a modulový kontext. Skript ani databáze nebyly spuštěny; žádné skutečné záznamy, účty či výstupní seznamy nebyly čteny.

## Vstupy, výstupy a hranice

| Vstup | Význam v přečteném souboru |
|---|---|
| `--user` | `argparse` převádí text na `int`; `_run` jej používá jako filtr `user_id`. Vlastní kontrola existence účtu nebo kladnosti zde není. |
| `--all` | Přepínač `store_true`; bez něj se přeskočí jídla, k nimž už vybraný seznam dávek obsahuje vazbu. S ním se vypíší i taková jídla. |

Zdroj má pevnou výchozí hodnotu účtu pro chybějící `--user`. Její konkrétní hodnota zůstává neprůhledná a zde se neopisuje. Nejde o výběr automaticky odvozený od přihlášeného uživatele. Vlastní parser nemá přepínač dry-run ani apply: v tomto souboru je pouze přehledový tok.

Výsledkem je standardní textový výstup, nikoli vrácený seznam, JSON, exportní soubor nebo provedené převázání. Případný skutečný výpis by obsahoval identifikátory, časy, názvy jídel, porce, množství dávek a vazby; jejich hodnoty nejsou součástí této dokumentace. Řídicí funkce při běžném dokončení vracejí `None`.

Importovaná rozhraní jsou `AsyncSessionLocal`, `MealEvent`, `InsulinDose`, SQLAlchemy `select` a standardní časové/asynchronní funkce. Jejich implementace, konfigurace relace, schéma celé DB a skutečná data nebyly čteny. [Modelová reference](../backend/modely.md) poskytuje návazný kontext; toto čtení její současnou implementaci nově nepřebírá.

<a id="symbol-545d03e0a9f8bd60"></a>
## Místní čas: `_loc`

**Identita:** `SYMBOL-545d03e0a9f8bd60`. Současné umístění: řádky 32–33. Parametr `dt` nemá deklarovanou typovou anotaci; podle použití potřebuje rozhraní pro `astimezone`. Deklarovaný návrat je `str`.

Helper převede předaný čas do `Europe/Prague` a formátuje jej jako rok–měsíc–den a hodinu s minutou pomocí `%Y-%m-%d %H:%M`. Výstup nezobrazuje sekundy ani číselný posun časové zóny. Helper volá `_run` pro jídlo, dávku a sousední jídla.

Není zde vlastní kontrola typu, chybějící hodnoty nebo přítomnosti časové zóny. Chyby přístupu k rozhraní, převodu či formátování se propagují. Chování na naivním datu je delegované časové knihovně; helper mu nepřiřazuje vlastní pravidlo UTC. Databázi ani soubor sám nemění.

<a id="symbol-8318eba3ec604567"></a>
## Časový odstup: `_off`

**Identita:** `SYMBOL-8318eba3ec604567`. Současné umístění: řádky 36–38. Parametry `dose_ts` a `meal_ts` nemají deklarované anotace. Použitá rozhraní musí umožnit odečtení a získání sekund; deklarovaný návrat je `str`.

Pořadí je dávka minus jídlo. Po převodu rozdílu na minuty se znaménko vybere podle ještě nezaokrouhlené hodnoty: nezáporná má `+`, záporná `-`. Absolutní velikost se vypíše formátem `.0f` a doplní se `min`. Jde o formátování pro přehled, nikoli změnu uloženého času nebo validaci dávky. Znaménko a zaokrouhlená velikost jsou dvě oddělené části výstupu.

`_run` helper používá pro dávky i pro čas sousedního jídla vůči právě zobrazenému jídlu. Výjimky nekompatibilních časů, odečtení nebo formátování nejsou zachyceny. Nevzniká zde samostatný zápis ani síťový požadavek.

<a id="symbol-bd5a73fd9e624237"></a>
## Výběr a přehled: `_run`

**Identita:** `SYMBOL-bd5a73fd9e624237`. Současné umístění: řádky 41–128. Deklarované vstupy jsou `user_id: int` a `show_all: bool`, návrat `None`. Funkce je asynchronní: samotné zavolání poskytne korutinu, její vlastní tok je nutné vyčkat. Místní volající `main` ji předává do `asyncio.run`.

### Pořadí načtení

Nejprve vstoupí do asynchronního kontextu relace. Následují dva oddělené, postupně vyčkané dotazy a materializace jejich celých výsledků:

1. `MealEvent`: shodný `user_id`, `deleted_at` je `None`, pořadí podle rostoucího `timestamp`.
2. `InsulinDose`: shodný `user_id`, `is_deleted` porovnané s `False` a `insulin_type` rovné softwarovému identifikátoru `rapid`, rovněž rostoucí `timestamp`.

Dotaz na dávky sám nevyřazuje příznak `is_prime`. Neobsahuje zde vlastní časové omezení, stránkování ani limit počtu řádků; časové okno se použije až v paměti pro jednotlivá jídla. Seznam ostatních jídel vzniká z téhož načteného seznamu.

### Vazba, okno a kandidát

Jídlo je pro účely tohoto přehledu „už navázané“, pokud některá dávka z vybraného seznamu má `meal_event_id` rovné jeho ID. Tento test není omezen časovým oknem. Pokud je `show_all` nepravdivé, takové jídlo se přeskočí ještě před zvýšením počítadla zobrazených jídel.

Pro zobrazené jídlo je okno od 30 minut před jeho časem do 2 hodin po něm, včetně obou krajů. Jsou to pevné softwarové konstanty skriptu, nikoli doporučené léčebné intervaly. Do přehledu vstoupí všechny vybrané dávky s časem v tomto okně. „Jiné jídlo“ znamená položku se stejnou časovou podmínkou a odlišným ID.

Volný kandidát musí mít `meal_event_id` rovné `None` a nesmí mít pravdivé `is_prime`. Samotný `bolus_suggestion_id` odlišný od `None` jej z kandidátů nevyřazuje; objeví se pouze jako značka vazby na návrh. Dávky již spojené s jídlem i dávky `is_prime` se v časovém přehledu mohou zobrazit, ale nejsou tím volným kandidátem.

Text výpisu obsahuje místní časy, časové odstupy a značky vazeb. Porce jídla používá obecný formát `g`; množství dávky se zobrazuje na jedno desetinné místo `.1f` se softwarovým popiskem `j`. Jde pouze o formátování zobrazení, včetně zaokrouhlení na uvedený počet desetinných míst; uložená množství se nemění a jednotky se nepřevádějí.

### Kategorie a souhrn

Pokud v okně není žádná vybraná dávka, výpis skončí pro toto jídlo prázdnou hláškou a smyčka pokračuje; seznam jiných jídel se v této časné větvi nevypisuje. Jinak se po dávkách případně vypíší jiná jídla a upozornění na ruční rozhodnutí.

Kategorie se počítají pouze pro jídla, která nemají výše popsanou existující vazbu:

| Podmínka | Kategorie |
|---|---|
| Žádná dávka v okně, nebo později prázdný seznam volných ne-prime kandidátů | Bez volné dávky. |
| Neprázdný seznam volných kandidátů a zároveň jiné jídlo v okně nebo více než jeden volný kandidát | Nejednoznačné; text odkazuje na ruční rozhodnutí. |
| Právě jeden volný kandidát a žádné jiné jídlo v okně | Softwarová kategorie jednoznačné. |

Přítomnost jiného jídla nezmění prázdný seznam volných kandidátů na nejednoznačnou kategorii: větev „bez volné dávky“ má přednost. Naopak ostatní zobrazené dávky, které nejsou volnými kandidáty, samy nezvyšují počet volných kandidátů.

Při `--all` mohou do počtu zobrazených jídel vstoupit i již navázaná jídla; do tří kategorií nevstupují. Součet tří kategorií proto nemusí odpovídat počtu všech zobrazených jídel. Výsledek neurčuje automatickou změnu vazby a není klinickým posouzením správnosti párování.

### Účinky a selhání

Vlastní tělo otevírá relační kontext, čte a vypisuje. Neobsahuje přiřazení do modelových polí, přidání nebo mazání řádku, commit, explicitní rollback ani volání navazujícího writeru. Závěrečná pevná věta tvrdí read-only dokončení; rozsah této reference je konkrétní vlastní tělo, nikoli úplný audit importů a relačního manažeru.

Výjimky otevření relace, dotazů, materializace, převodu časů, formátování, výpisu a ukončení kontextu nejsou lokálně zachyceny. Pokud nastanou po dřívějších výpisech, část standardního výstupu už může existovat. Vlastní retry, vlastní chybový návratový objekt nebo řízený číselný exit zde nejsou. Konkrétní transakční chování importovaného kontextu není nově určeno.

<a id="symbol-bfea6acb6758ccb9"></a>
## Vstup z procesu: `main`

**Identita:** `SYMBOL-bfea6acb6758ccb9`. Současné umístění: řádky 131–138. Nemá formální parametry, deklarovaný návrat je `None`; vstupem jsou argumenty procesu.

`main` vytvoří parser, načte argumenty a předá `_run` zvolený účet a příznak `--all` prostřednictvím `asyncio.run`. Vlastní funkce nevrací aplikační kód `0` nebo `1` a nemá vlastní `SystemExit` obal. Parser však může při neplatném argumentu nebo své vestavěné obsluze vyvolat `SystemExit`; to není totéž jako návrat funkce. Volání `--help` nebylo provedeno.

Nezachycené výjimky asynchronního toku se propagují. Samotné `asyncio.run` může odmítnout neplatný kontext běžící smyčky; tato reference neprokazuje vložení skriptu do cizí smyčky. Příručka zde neobsahuje příkaz ke spuštění nad skutečným účtem.

<a id="local-pymodule-backend-scripts-list-meals-doses-for-relink-py"></a>
## Modul, původ a rozsah dokladu

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/list_meals_doses_for_relink.py`, původ `moduly-python.json#/370`. Jde o modulový kontext, nikoli pátou funkci či nové kanonické ID. Celý současný rozsah je 1–142.

Na úrovni modulu se importují uvedená rozhraní a vytvářejí konstanty `PRE`, `POST` a `TZ`, včetně `ZoneInfo`. Import tedy není bez jakéhokoli účinku; jejich možné chyby i další účinky importovaných modulů jsou delegované. Vlastní podmínka `__main__` spouští `main` pouze v přímé vstupní větvi. Jiný vnější caller nebo současná produkční dosažitelnost nebyly tímto čtením doloženy. Samostatný skript ručního převázání nebyl součástí tohoto rozsahu.

Současný SHA je shodný s uloženým celosouborovým otiskem manifestu z 23. října 2026; nyní byl ale znovu získán při celém současném čtení. Historické inventární polohy čtyř ID zůstávají stejné jako výše uvedené současné polohy. Není tím nově rekonstruováno původní zachycení RAW identity, signatury ani obnoveno globální SEM nebo celé modely.

Patnáct ručně odvozených hraničních situací má stav `NOT_EXECUTED`. Zahrnují filtry, vazbu mimo okno, kandidáta spojeného s návrhem, prioritu prázdného seznamu, příznak `is_prime`, souhrn při `--all`, formátování a chyby. Nejde o provedené testy, výsledek PASS/FAIL, DB důkaz ani klinickou validaci. Zdrojové komentáře a docstring zůstaly neprůhledné; potřebné softwarové literály byly jednotlivě klasifikovány. Žádný skutečný výstup, data, prostředí nebo účet nebyly čteny a žádný import, AST, test ani běh aplikace nebyl proveden.
