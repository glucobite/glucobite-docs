# Ruční převázání jídel a dávek podle pevného plánu

[Reference](../README.md) · [Párování dávek](../../technika/parovani-davek.md) · [Serverové modely](../backend/modely.md)

**Vlastník oblasti:** vývoj / provozní úpravy vazeb jídel a dávek.

Skript `backend/scripts/relink_meals_manual.py` zpracovává ve zdroji pevně uvedený plán přesunů existujících vazeb a doplnění dosud volných dávek k jídlům. Nejprve provádí přesuny `MOVES`, potom přiřazení `LINKS`. Výchozí cesta končí rollbackem; jediný vlastní přepínač `--apply` vybírá závěrečný commit. Nejde o uživatelský editor, obecné API ani automatické klinické rozhodování.

Reference popisuje celý současný soubor o 141 řádcích k 6. listopadu 2026, otisk `44f0a306f7706cbcffb52a30348478bfe24f4b12eeb76612174d8abb0ff98cb1`. Tři vlastní funkce, jeden vnořený klíč výběru a modulový kontext mají samostatné stávající identity. Skript, importy ani DB nebyly spuštěny. Konkrétní účet a všechny hodnoty ručního plánu zůstaly neprůhledné a zde se neuvádějí.

## Vstupy a důležité hranice

| Vstup | Význam v přečteném souboru |
|---|---|
| `USER_ID` | Pevná hodnota ve zdroji. Vlastní parser ji nepřijímá z příznaku ani ji neodvozuje od přihlášeného uživatele. Hodnota se neopisuje. |
| `MOVES` | Deklarovaný `list[tuple[int, int, float]]`: zdrojové jídlo, cílové jídlo, porovnávané množství. Konkrétní položky ani jejich hodnoty nejsou součástí příručky. |
| `LINKS` | Deklarovaný `list[tuple[int, float]]`: jídlo a porovnávané množství. Jde o data plánu, nikoli další funkce nebo výsledek jeho ověření. |
| `--apply` | `argparse` akce `store_true`. Bez příznaku je `apply` nepravdivé a na konci se vyčká rollback; s příznakem commit. |

Parser nemá vlastní `--user`, vstupní soubor plánu, potvrzovací dialog ani oddělený příznak `--dry-run`. Neprobíhá obecné předběžné ověření celého plánu před každou změnou. Toto je popis existujícího zdroje, nikoli pokyn ke změně aplikace nebo ke spuštění nad skutečnými záznamy.

Dvě softwarové konstanty řídí kandidátní výběr: `SEARCH` je 180 minut a `AMT_TOL` je `0.01`. Časové okno je symetrické kolem jídla, krajní časy jsou zahrnuté; porovnání absolutního rozdílu množství je naopak přísné `< 0.01`. Jde o implementovaná pravidla hledání, nikoli doporučené dávky, léčebné tolerance nebo provedený matematický test. Databázová přesnost tohoto porovnání nebyla měřena.

Importovaná rozhraní zahrnují `AsyncSessionLocal`, `MealEvent`, `InsulinDose`, SQLAlchemy `select` a `func`. Jejich těla, skutečné nastavení relace a modelové či databázové podmínky nebyly čteny. [Modelová reference](../backend/modely.md) je návazný popis, nikoli nové převzetí všech importovaných implementací.

<a id="symbol-a228009ea601b4be"></a>
## Čas pro výpis: `_loc`

**Identita:** `SYMBOL-a228009ea601b4be`. Současné umístění: řádky 59–60. Parametr `dt` nemá deklarovanou anotaci; podle použití potřebuje rozhraní `astimezone`. Deklarovaný návrat je `str`.

Helper převede čas do `Europe/Prague` a použije `%m-%d %H:%M`: měsíc, den, hodina a minuta. Rok, sekundy ani posun časové zóny se ve výstupu nezobrazují. Volá jej `_run` pro čas vybrané dávky ve větvích `MOVES` a `LINKS`.

Chybějící nebo nekompatibilní hodnota se zde nevaliduje. Chyby převodu a formátování se propagují. Chování na naivním datu je delegované časové knihovně; vlastní pravidlo UTC není stanoveno. Helper sám žádnou modelovou vazbu nemění.

<a id="symbol-6656df8280642471"></a>
## Zpracování plánu: `_run`

**Identita:** `SYMBOL-6656df8280642471`. Současné umístění: řádky 63–131. Jediný deklarovaný parametr je `apply: bool`, návrat je `None`. Funkce je asynchronní; její zavolání poskytne korutinu. Místní `main` ji předává do `asyncio.run`.

Po vstupu do relačního kontextu načte všechna jídla s `MealEvent.user_id` rovným pevnému `USER_ID` a sestaví slovník podle ID. Vlastní dotaz na jídla nemá podmínku `deleted_at`; nelze mu připsat soft-delete filtr jiného skriptu. Vznikne prázdná množina `consumed` a počítadla link, move a skip.

### Nejprve přesuny `MOVES`

Pro každou položku se hledá dávka se shodným uživatelem, vazbou na zdrojové jídlo, absolutním rozdílem množství menším než `AMT_TOL` a `is_deleted` porovnaným s `False`. Dotaz neobsahuje omezení `insulin_type`, `is_prime`, časového okna ani množiny `consumed`. Výsledek používá `scalars().first()` bez vlastního `order_by` a bez kontroly jednoznačnosti.

Pokud dávka nenalezena nebo cílové jídlo není v načteném slovníku, zvýší se skip a pokračuje další položka. Pokud se obě podmínky splní, skript nejprve vypíše zamýšlený přesun, potom nastaví `meal_event_id` nalezené dávky na cílové jídlo, přidá její ID do `consumed` a zvýší move.

Tato větev nevybírá nejbližší čas a nepřebírá filtry následné fáze `LINKS`. Samotná množina `consumed` není ve vyhledání přesunu uplatněna. Opakované položky tedy nejsou předem odmítnuty jako obecná duplicita plánu. Konkrétní ruční plán nebyl takto vyhodnocován ani měněn.

### Potom přiřazení `LINKS`

Pokud cílové jídlo z položky není ve slovníku, zvýší se skip. Jinak dotaz hledá dávky splňující současně:

- shodný `USER_ID`, `insulin_type` rovné `rapid`, `is_prime` porovnané s `False` a `is_deleted` porovnané s `False`;
- `meal_event_id` rovné `None`;
- absolutní rozdíl množství od položky plánu přísně menší než `0.01`;
- čas od jídla minus 180 minut do jídla plus 180 minut, včetně obou krajů.

Celý výsledek se načte do seznamu a až potom se vyřadí ID v `consumed`. Pokud nic nezůstane, zvýší se skip. Jinak se vybere kandidát s nejmenší absolutní časovou vzdáleností pomocí níže popsaného klíče. `bolus_suggestion_id` není v této větvi filtrem a skript jej nepřepisuje.

Před přiřazením se vypíší jídlo, dávka a podepsaný časový odstup. Vypsané množství je `amt` z pevného plánu, formátované pomocí `g`, nikoli samostatný výpis uloženého `best.amount`. Rozdíl převedený ze sekund na minuty používá formát `+.0f`; jde o prezentační zaokrouhlení, nikoli přepočet dávky. Pak se změní pouze `best.meal_event_id`, ID se zaznamená do `consumed` a zvýší se link. Další přiřazení tak znovu nepoužije stejné ID z již zpracovaných přesunů nebo přiřazení.

### Dokončení a částečné zpracování

Souhrn link, move a skip se vypisuje ještě před commitem nebo rollbackem. Přeskočená položka nezastaví ostatní a nulový skip není podmínkou pro commit. Vypsaný počet akcí proto dokládá postup vlastního toku před dokončením transakce, nikoli již potvrzené uložení celého plánu.

| Režim | Co vlastní tělo provádí |
|---|---|
| Bez `--apply` | Po obou smyčkách vyčká `session.rollback()` a až potom vypíše dry-run zprávu. |
| S `--apply` | Po obou smyčkách vyčká `session.commit()` a až potom vypíše zprávu o zápisu. |

V obou režimech již proběhly dotazy a přiřazení do objektů v relaci. Dry-run není pouhý čtecí výběr. Chování automatického flush při následujících dotazech závisí na nepřečtené konfiguraci ORM; nelze tvrdit, že před závěrečným rollbackem nenastane žádný pokus o databázový zápis nebo zámek. Zdrojová dry-run věta není nezávislý důkaz tohoto širšího tvrzení.

Vlastní skript nemá lokální `try/except`, retry ani obsluhu chyby pro každou položku. Výjimka dotazu, atributu, porovnání, formátování, výpisu, commitu, rollbacku či ukončení kontextu se propaguje. Při výjimce před závěrečnou větví není vlastní explicitní rollback zaručen touto cestou; účinky relačního kontextu jsou delegované. Část výstupu už může existovat. Selhání závěrečného výpisu po vyčkaném commitu samo nedokládá, že commit neproběhl. Úplná atomicita a skutečné účinky nebyly nově testovány.

<a id="symbol-3f65c953ba927158"></a>
## Vnořený klíč nejbližšího času: `_run.lambda#1`

**Identita:** `SYMBOL-3f65c953ba927158`. Současné umístění: řádek 117. Parametr kandidáta `c` ani návrat nemají deklarovanou anotaci. Podle použití potřebuje kandidát čas `timestamp` slučitelný s časem právě zpracovaného jídla; výsledkem je číselný klíč absolutního rozdílu v sekundách.

Klíč předává `_run` do `min` až po vyloučení prázdného seznamu. Uzavírá aktuální `me` a sám nemění vazbu. Při stejně vzdálených kandidátech nemá další rozhodovací podmínku. `min` ponechá prvního podle pořadí předaného seznamu, ale dotaz sám vlastní řazení neurčuje; nelze slíbit deterministické rozhodnutí podle ID nebo dřívějšího času. Chyby atributů, nekompatibilních časů a aritmetiky se propagují do `_run`.

<a id="symbol-5a5925876ab8e23a"></a>
## Vstup procesu: `main`

**Identita:** `SYMBOL-5a5925876ab8e23a`. Současné umístění: řádky 134–137. Nemá formální parametry, deklarovaný návrat je `None`. Parser převezme argumenty procesu a výsledek příznaku `--apply` předá do `_run` přes `asyncio.run`.

Vlastní funkce nevrací aplikační číselný kód a nemá vlastní `SystemExit` obal. Standardní parser může při neplatném argumentu nebo své vestavěné obsluze vyvolat `SystemExit`; asynchronní a relační chyby nejsou zachyceny. `--help` ani jiný proces nebyl vyvolán. Nevzniká zde potvrzení oprávnění volajícího ani obecná validace všech pevných položek.

<a id="local-pymodule-backend-scripts-relink-meals-manual-py"></a>
## Modul a původ

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/relink_meals_manual.py`, původ `moduly-python.json#/411`. Jde o modulový kontext, nikoli pátou funkci nebo nové kanonické ID. Současný úplný rozsah je 1–141.

Import relace předchází průchodu modelovým balíčkem. Vlastní modul prochází `pkgutil.iter_modules` nad `models.__path__` a každou nalezenou položku importuje pod jménem v prostoru `models`. Smyčka zde nemá vlastní rekurzivní průchod, filtr druhu ani obsluhu importní chyby. Teprve dále vznikají časová zóna a konfigurace včetně neprůhledných dat plánu. Tento importní lifecycle nastane i při běžném importním názvu nebo před parserovou chybou; není odložen až za `--apply`.

Vlastní podmínka `__main__` zavolá `main` jen v přímé vstupní větvi. Importované implementace, vnější callery a současná produkční dosažitelnost nejsou tímto čtením potvrzeny. Samostatný přehledový skript nebyl znovu čten a jeho odlišné filtry se sem nepřenášejí.

Fresh whole SHA souhlasí se stored manifestem z 23. října 2026; historické inventární polohy odpovídají uvedeným současným polohám. To neobnovuje původní RAW-capture signatury ani globální SEM a netvrdí nový alias. Pevné datové skupiny nejsou přičítány jako funkce.

Sedmnáct ručně odvozených hraničních situací je `NOT_EXECUTED`. Konkrétní hodnoty plánu, skutečná databáze, účet ani zdravotní údaje nebyly čteny či použity. Komentáře a docstring zůstaly neprůhledné, potřebné softwarové literály byly klasifikovány jednotlivě. Neproběhl import, AST, test, SQL, DB připojení ani běh skriptu. Jde o zdrojovou vývojářskou referenci, nikoli provedený dry-run, potvrzený zápis nebo klinické schválení.
