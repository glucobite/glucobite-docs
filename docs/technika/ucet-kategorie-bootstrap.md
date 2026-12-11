# Vytvoření uživatele a výchozích kategorií

Vlastník oblasti: backend a životní cyklus účtu. Stav: úplný zdrojový a významový přezkum 24.10.2026. Deset vlastních definic ve dvou celých modulech. Jde pouze o zdrojový popis: žádná registrace, přihlášení, DB/SQL, aplikace nebo skutečná konfigurace se nespouštěly ani neimportovaly.

## Repository uživatele

`UserRepository` uchovává odkaz na `AsyncSession` předanou callerem. Lookupy `get_by_id`, `get_by_email` a `get_by_username` provedou SELECT a vrátí User nebo None. Email/username se pouze převedou `lower()`: bez strip, Unicode casefold, validace formátu nebo kontroly vlastnictví adresy. Žádný lookup nepřidává `is_active` filtr ani autentizační dependency. `count` počítá všechny users bez rozlišení aktivity, ověření nebo období.

Aktuální `AuthService.login` používá email a následně ověřuje hash i aktivitu účtu. Registrační větve používají email pro detekci existujícího účtu, včetně neaktivního; neenumerující odpověď a dummy hash jsou chováním tohoto calleru. Refresh a zjištění uživatele z tokenu vyhledají ID a poté odmítnou chybějící/neaktivní řádek. Při cíleném hledání nebyl nalezen přímý aktivní vlastní caller username lookupu nebo count; deklarace sama nepředstavuje aktivní username přihlášení.

`create` převede email/username na lowercase a předaný `hashed_password` i `is_admin` uloží do nového ORM objektu. Nehashuje ani neověřuje heslo, formát adresy nebo oprávnění nastavit roli. Provede add, flush a refresh; commit a rollback chybí. User po návratu tedy není sám o sobě potvrzení trvale dokončené registrace. Unique omezení email/username jsou deklarována v modelu; závod mezi callerovým check-existing a vytvořením zde vlastní upsert/retry neřeší.

Docstring třídy tvrdí, že všechna SQL nad User žijí jen zde. Současné zdroje ale obsahují přímé User operace také v jiných službách a routerech; tuto větu nelze převzít jako architektonickou záruku. Relevantní matching lines jsou v manifestu, bez čtení skutečných účtů nebo výsledků dotazů.

## Tři odlišné kroky doplnění kategorií

`build_default_meal_categories(user_id)` pouze vytvoří šest nových MealCategory objektů. Pevné štítky jsou Snídaně, Oběd, Večeře, Svačina, Nápoj a Rychlé CU, s vlastními normalizovanými názvy, barvou, ikonou a pořadím 1..6. Nejde o šest vložených jídel, sacharidové hodnoty nebo léčebné dávky. Funkce se session vůbec nepracuje.

`add_default_meal_categories(db,user_id)` tuto sadu zařadí pomocí add a vrátí její délku 6. Nedělá query, flush nebo commit a nemá existenci guard. Výsledek je počet zařazených objektů, nikoli počet zde potvrzených řádků. Opakované přidání není samo idempotentní upsert.

`ensure_default_meal_categories` nejdříve spočítá všechny kategorie uživatele, včetně inactive. Pokud existuje alespoň jedna, vrátí 0 a nic nedoplňuje. Jinak zavolá add a pokusí se commitnout. Při IntegrityError z tohoto commit bloku provede rollback, technický info log a vrátí 0; při úspěchu zaloguje a vrátí 6. Neporovnává konkrétní constraint a nerozlišuje, zda šlo právě o souběžné vložení kategorií.

Toto pravidlo neobnovuje smazané/inactive kategorie a nedoplňuje neúplnou sadu, má-li uživatel alespoň jeden řádek. SELECT/add nejsou atomické. Model deklaruje unique `(user_id,name_normalized)`, ale samotné existence deklarace není důkaz provedené migrace ani konkrétního souběhového výsledku.

## Transakce a skutečný rozsah chyb

Registrační `AuthService.register` a `register_study` předají do repository již spočtený hash a `is_admin=False`. Po create změní generované username, doplní profil, šest kategorií, parametry a audit a až pak provedou vlastní commit. Kategorie se tedy zařazují do stejné otevřené transakce jako další části účtu. Toto je zdrojová návaznost, nikoli nově vykonaný registrační scénář nebo důkaz úspěchu v produkci.

Lazy cesta `MealCategoryService.list_active` volá ensure jen po prázdném seznamu aktivních kategorií. Při kladném návratu seznam znovu načte; při 0 vrátí původní seznam. Ensure používá stejnou session a nemá savepoint: jeho commit/rollback se netýká jen jeho vlastních objektů. SQLAlchemy popisuje flush při transakčním commit a konfigurovatelný autoflush před některými ORM operacemi. [Oficiální SQLAlchemy2.0 dokumentace](https://docs.sqlalchemy.org/en/20/orm/session_basics.html#flushing). Skutečná session konfigurace se zde nečetla; requirements deklaruje 2.0.28.

Příslib fail-open má přesný limit: try obaluje jen commit a zachytává pouze IntegrityError. SELECT včetně případného autoflush, konstrukce a add jsou před try. Jiné commit chyby a selhání rollback nebo logování se zde nepotlačují. Žádný problém se uměle nevyvolával; jde o hranice přítomných catch bloků. Vlastní metody repository nemají catch ani rollback. Sdílená session také neposkytuje vlastní cache, účtovou dependency nebo souběhový zámek navíc.

## Časy, existující karty a důkaz

Vlastní funkce nepřijímají časové okno a nepočítají čerstvost účtu. Timestamps a další defaulty deklarují User/MealCategory modely; tuto deklaraci nelze zaměnit za skutečně uložené hodnoty. Devět již přijatých modelových/caller karet je přesně zachováno jako kontext a nepřidává se podruhé.

[Individuální reference](../reference/backend/ucet-kategorie-bootstrap.md) · [Technická příručka](README.md). Nové runtime,SQL a klinické případy:0.
