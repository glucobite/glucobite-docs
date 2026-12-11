# Interaktivní založení nebo změna správce dohledu

[Reference](../README.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md) · [Relace a konfigurace dohledu](../dohled/relace-a-konfigurace.md) · [Vydání](../../zmeny/vydani.md)

Skript `backend/scripts/create_dashboard_admin.py` slouží k interaktivnímu vytvoření účtu správce nebo změně již existujícího účtu. Při nalezení zadaného e-mailu zapne příznaky správce a aktivity a nahradí výsledek heslového helperu; nepřidává jen další oprávnění bez změny hesla. Jde o samostatný provozní nástroj, nikoli webový formulář, endpoint nebo součást automaticky provedené instalace.

Tato reference popisuje celý současný soubor o 91 řádcích k 6. listopadu 2026 a dvě vlastní funkce. Zdrojový otisk je `9dd1c6475a4162472be5dac3aeb62906b6eca25f1a9c52c338fa7fcb1e49827e`. Čtení zdroje nedokládá připojení k databázi, skutečné založení účtu, přihlášení, nasazení ani provedený bezpečnostní test. Skutečné adresy, hesla a uložené účty nebyly čteny.

## Co skript potřebuje a co mění

Vstup obstarává terminál: `input` poskytne e-mail jako `str`, `getpass.getpass` heslo a jeho potvrzení jako `str`. Zdroj neobsahuje `argparse`, vlastní zpracování `argv`, přepínače ani neinteraktivní větev. Hodnoty se zde neuvádějí ani nevymýšlejí jako doklad skutečného účtu.

Skript používá importované rozhraní `models`, `User`, `AsyncSessionLocal`, `wait_for_db`, `select` a `hash_password`. Jejich implementace, připojovací nastavení, skutečné klíče a databázová data nejsou součástí tohoto čtení. [Reference životního cyklu](../backend/zivotni-cyklus.md) je návazným popisem serverového kontextu; není tím znovu potvrzena současná implementace všech těchto závislostí.

Pořadí je důležité: nejprve se registrují modelové moduly a importují závislosti, až potom se čtou a kontrolují interaktivní vstupy. Odmítnutí vstupu tedy předchází vlastnímu čekání na DB a otevření relace, ale není návratem před všemi importy.

<a id="symbol-6e3612ac5a88babe"></a>
## Registrace modelů: `_register_all_models`

**Identita:** `SYMBOL-6e3612ac5a88babe`. Současné umístění: `backend/scripts/create_dashboard_admin.py`, řádky 24–29. Historický inventář měl stejné řádkové umístění; přímá vazba původního zachycení identity na tehdejší bajty není nově prohlašována.

**Volání a typy:** `_register_all_models()` nemá parametry. Při normálním dokončení implicitně vrací `None`.

Helper importuje balíček `models`, projde položky získané pomocí `pkgutil.iter_modules(models.__path__)` a každou importuje pod názvem `models.<name>`. Vlastní smyčka neprovádí rekurzivní procházení balíčků ani nefiltruje jejich druh. Volá ji `main` ještě před čtením údajů z terminálu.

**Účinky a chyby:** provádí importy. Jejich další registrační nebo jiné účinky jsou delegované a zde nepřečtené. Chyba importu či procházení není zachycena a přeruší volající tok; helper nemá vlastní retry, návratový kód ani chybovou hlášku. Není důkazem správnosti všech modelů nebo jejich schématu.

<a id="symbol-e0035b4df475d195"></a>
## Interaktivní tok: `main`

**Identita:** `SYMBOL-e0035b4df475d195`. Současné umístění: `backend/scripts/create_dashboard_admin.py`, řádky 32–87. Historické řádky 32–87 zůstávají zachované jako inventární údaj.

**Volání a typy:** `main()` nemá formální parametry. Je asynchronní; samotné zavolání poskytne korutinu. Po `await main()` je výsledek `int`: při třech lokálních odmítnutích vstupu `1`, po dokončeném zápisu a závěrečném výstupu `0`. Další nezachycené výjimky tento číselný návrat nenahrazují vlastní chybovou větví.

### Vstupy a odmítnutí

1. E-mail se ořízne pomocí `strip()` a převede na malá písmena pomocí `lower()`. Prázdná hodnota nebo nepřítomnost znaku `@` vyvolá chybový výstup a návrat `1`. Jde pouze o tyto dvě podmínky, nikoli úplné ověření syntaxe nebo vlastnictví e-mailu.
2. První heslo musí mít délku alespoň 12 znaků. Kratší hodnota způsobí výstup o krátkém heslu a návrat `1`. Je to zde přečtené softwarové pravidlo, nikoli formální bezpečnostní ověření.
3. Druhé skryté zadání se musí přesně rovnat prvnímu. Neshoda způsobí chybový výstup a návrat `1`.

Tyto návraty nastanou před `wait_for_db` a před `AsyncSessionLocal`. Skript však už před nimi provedl registraci a importy. Chyby terminálového vstupu či `getpass` nemají vlastní obsluhu.

### Výběr účtu a uložení

Po lokálních kontrolách `main` zavolá `wait_for_db` a vstoupí do asynchronní relace `AsyncSessionLocal`. Dotaz porovnává `User.email` s normalizovaným vstupním e-mailem; výsledek čte přes `scalar_one_or_none()`.

| Výsledek dotazu | Vlastní změna v přečteném skriptu |
|---|---|
| Existující záznam | Nastaví `is_admin=True`, `is_active=True` a do `hashed_password` uloží výsledek `hash_password(pw1)`. Ponechá dosavadní `username`. |
| Záznam nenalezen | Sestaví uživatelské jméno, přidá nový `User` s normalizovaným e-mailem, výsledkem heslového helperu a oběma příznaky `True`. |

Pro nový účet se základ jména vezme z části před prvním `@`; prázdnou část nahradí pevný softwarový popisek `dashboard`. Základ se omezí na prvních 80 znaků. Pokud už existuje `User.username` se zvoleným jménem, zkouší se přípony `-2`, `-3` a další. Přípona se připojuje až za omezený základ; smyčka nemá vlastní horní limit. Modelové délkové či databázové podmínky nebyly z importované implementace čteny.

Obě úspěšné větve směřují k jednomu `await db.commit()`. Až potom následuje závěrečný výstup a návrat `0`. Vlastní skript nezachycuje výjimky dotazu, heslového helperu, přidání záznamu, commitu nebo výstupu. Neobsahuje vlastní retry ani explicitní rollback; chování relačního kontextového manažeru je delegované. Selhání výpisu po commitu není důkazem, že commit nenastal.

### Co potvrzuje výstup

Závěrečná zpráva rozlišuje vytvoření a aktualizaci a interpoluje e-mail i uživatelské jméno. Vlastní výpisy tohoto souboru neinterpolují proměnné s heslem. Další pevná věta tvrdí, že se heslo nevypsalo ani nezalogovalo; je to text programu, nikoli důkaz o všech nepřečtených importech, heslovém helperu nebo infrastrukturním logování. Algoritmus, sůl a návratový typ `hash_password` zde nejsou nově určeny.

Tento zdroj nemá před změnou existujícího záznamu vlastní kontrolu oprávnění volajícího. Předpoklady oprávněného spuštění a ochrany terminálu nelze odvodit jako již ověřené pouze z přítomnosti tohoto skriptu. Žádný skutečný účet nebyl tímto čtením povýšen ani mu nebylo změněno heslo.

<a id="local-pymodule-backend-scripts-create-dashboard-admin-py"></a>
## Modul a životní cyklus

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/create_dashboard_admin.py`, původ `moduly-python.json#/362`. Jde o modulovou identitu, nikoli třetí funkci nebo nově vytvořené kanonické ID. Současný rozsah je 1–91.

Na úrovni modulu se po neprůhledném úvodním docstringu importuje `sys`, na začátek `sys.path` se přidá pevná softwarová cesta `/app` a importují se standardní pomocné moduly. Samotný import souboru tedy není bez jakéhokoli účinku, ale jeho vlastní podmínka `__main__` při běžném importním názvu nespouští `main`.

V přímé vstupní větvi `__main__` je korutina předána do `asyncio.run` a její výsledek do `SystemExit`. Lokální validační návrat `1` a úspěšný návrat `0` se tak předávají jako ukončovací hodnota. Nezachycená výjimka může běh přerušit mimo tyto dvě řízené cesty. Cesta `/app` je deklarace zdroje, nikoli zjištění skutečné kontejnerové instalace.

## Rozsah dokladu

Soubor byl celý přečten jako maskovaný prostý text; nezbytné softwarové popisky a validační konstanty byly jednotlivě klasifikovány. Komentáře a docstringy, které by mohly obsahovat příklady, zůstaly neprůhledné. Dvanáct ručně odvozených hraničních situací je `NOT_EXECUTED`; nejsou to provedené testy ani nové výsledky PASS/FAIL.

Nebyl importován ani spuštěn skript, ORM, modely, heslový helper nebo aplikace. Nebyla otevřena DB, skutečné účty, hesla, prostředí ani provozní logy. Celé ověření instalace, přístupu do dohledu, zabezpečení nebo nasazení z této reference nevyplývá.
