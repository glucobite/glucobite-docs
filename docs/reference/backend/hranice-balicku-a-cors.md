# Čtyři hranice backendových modulů bez vlastních funkcí

**Vlastník oblasti:** backend / vývoj.  
**Stav ověření:** zdrojový snímek z 6. listopadu 2026, `NOT_EXECUTED`. Celý `cors.py` byl přečten s neprůhledným komentářem; u tří inicializátorů byl zjištěn pouze počet bajtů a otisk. Žádný modul se neimportoval ani nespustil.

[Reference](../README.md) · [Životní cyklus serveru](../../technika/start-serveru.md) · [Reference životního cyklu](zivotni-cyklus.md)

**Změna 17. 11. 2026:** Commit `ff281cb91` soubor `backend/middleware/cors.py` jako nepoužívaný smazal, v repozitáři od té doby není. Žádný modul ho neimportoval. Nastavení CORS je dál jen v `backend/main.py`: `CORSMiddleware` z FastAPI se seznamem povolených originů z konfigurace (`settings.allowed_origins`, proměnná [`ALLOWED_ORIGINS`](../../instalace/konfigurace-backendu.md#allowed_origins)), na HEAD `828e9871a` na řádcích 156–163 a v revizi `7b0b6e029` před smazáním beze změny na řádcích 155–162. Odstranění patří k verzi backendu 1.56.0, kterou projekt nasadil 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 (revize `035b7b1a9`) soubor ještě obsahoval. Karta souboru níže proto popisuje stav do 17. 11. 2026; zbývající tři inicializátory se nezměnily.

Tato krátká reference přiřazuje čtyřem existujícím module-discovery položkám jejich skutečný úzký obsah a meze. **V žádné z těchto čtyř jednotek není vlastní callable.** `cors.py` měl až do svého smazání 17. 11. 2026 jediný aktivní příkaz `pass`; zbývající tři soubory mají aktuálně nula bajtů. Čtyři modulové položky nejsou čtyři funkce a názvy adresářů nejsou důkazem vykonání skriptu, úlohy nebo testu.

| Zdroj | Rozsah současného podkladu | SHA-256 |
|---|---|---|
| `backend/middleware/cors.py` (smazán v `ff281cb91`) | Celý text revize před smazáním, `2` řádky a `71` bajtů | `9bbe839af7bc029cad2074b246662541381bdea206659c141d45cfa35c4e982f` |
| `backend/scripts/__init__.py` | `0` bajtů, žádné fyzické řádky | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `backend/tasks/__init__.py` | `0` bajtů, žádné fyzické řádky | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `backend/tests/__init__.py` | `0` bajtů, žádné fyzické řádky | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |

<a id="local-pymodule-backend-middleware-cors-py"></a>
## `backend/middleware/cors.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/middleware/cors.py`. Původní modulový ukazatel je `pracovni/registry/moduly-python.json` → `/101`.

**Stav na HEAD:** soubor je od commitu `ff281cb91` (17. 11. 2026) odstraněný. Popis níže platí pro revize do `7b0b6e029` včetně nasazené revize `035b7b1a9`.

**Účel a rozhraní současného obsahu.** Jde o evidovaný modul bez vlastní aktivní implementace: jediný příkaz `pass` neprovádí vlastní operaci. Soubor nemá importy, přiřazení exportovaných jmen, funkce ani třídy. Nevytváří middleware objekt a nedeklaruje vlastní volatelné rozhraní.

**Vstupy, výstup a účinky.** Vlastní zdroj nepřijímá argumenty, nečte konfiguraci nebo prostředí, nevrací doménový výsledek a nezapisuje stav. Nemá vlastní chybovou větev, obsluhu výjimky, cache nebo úklid. Komentář se nevykládal jako důkaz plánovaného účelu.

**Životní cyklus a meze.** `pass` leží přímo v těle modulu. Z této jednotky nelze odvodit nastavení CORS, seznam povolených originů, registraci middleware ani chování běžící aplikace. Jejich skutečné umístění a importované implementace tento omezený přezkum nečetl. Přítomnost souboru s názvem `cors.py` sama neznamená, že zde aplikace CORS nastavuje.

## Tři aktuálně prázdné inicializátory

Následující karty jsou tři samostatné modulové identity. Jejich vlastní tělo má nyní nula bajtů, takže nemá deklarované vstupy, exporty, vlastní funkce ani inicializační příkazy. Žádný neprázdný inicializační obsah se v tomto kroku neotevřel. Kdyby některý soubor při kontrole nebyl prázdný, jeho tělo by zůstalo mimo povolenou četbu; v tomto snímku takový případ nenastal.

<a id="local-pymodule-backend-scripts-init-py"></a>
### `backend/scripts/__init__.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/scripts/__init__.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/355`.

Prázdný inicializační soubor na hranici balíčku `backend/scripts`. Ve vlastním obsahu nic nenačítá, nevybírá ani nespouští ze sousedních skriptů. Nemá vlastní návratový kontrakt, chybovou větev nebo vedlejší zápis. Kontrakty jednotlivých provozních skriptů nejsou touto prázdnou jednotkou popsány ani ověřeny.

<a id="local-pymodule-backend-tasks-init-py"></a>
### `backend/tasks/__init__.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/tasks/__init__.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/529`.

Prázdný inicializační soubor na hranici balíčku `backend/tasks`. Ve vlastním obsahu neregistruje, neplánuje ani nespouští úlohy. Nemá vlastní stav, volatelné rozhraní nebo úklid. Pořadí spuštění a účinky skutečných pracovních úloh určují jiné zdroje, které tento balík nečetl.

<a id="local-pymodule-backend-tests-init-py"></a>
### `backend/tests/__init__.py`

**Existující klíč:** `LOCAL:PYMODULE:backend/tests/__init__.py`. **Původní ukazatel:** `pracovni/registry/moduly-python.json` → `/543`.

Prázdný inicializační soubor na hranici balíčku `backend/tests`. Neobsahuje test case, fixture, assertion, konfiguraci testovací DB ani vlastní přípravu či úklid. Tato karta není výsledkem sběru nebo spuštění testů a nepřebírá chování `conftest.py`.

## Společný životní cyklus a platnost

U všech čtyř karet je popsán pouze vlastní obsah souboru. Importovací mechanismus, případný kód nadřazeného balíčku, knihovny, konfigurace a ostatní členové adresářů jsou mimo tento rozsah. Prázdný inicializátor sám nepřidává příkaz, ale není důkazem, že jakýkoli import celého projektu nemůže mít jiné účinky nebo selhat. Odkazy na životní cyklus serveru jsou orientační kontext, nikoli náhrada vlastního důkazu těchto čtyř souborů.

Čtyři `LOCAL:PYMODULE:` klíče se zachovávají jako dohledatelné katalogové identity. Nepovyšují se na nová kanonická ID, aliasy nebo funkce. Aktuální prázdnost tří inicializátorů je přímo doložená současným počtem bajtů a otiskem; nespoléhá jen na starší nulové deskriptory. Pro prázdný soubor se neuvádí fiktivní řádek `0`: nemá fyzický řádkový rozsah.

Běh aplikace, importy, AST, testy, síť, DB, Git ani jiná konfigurace se neprováděly. Test rozhraní callable je zde `NOT_APPLICABLE`, protože žádný vlastní callable neexistuje. Nejde o CORS bezpečnostní posudek, potvrzení provozního stavu nebo schválení importovaných komponent.
