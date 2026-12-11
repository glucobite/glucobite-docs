# Čištění a normalizace textu na serveru

Celý modul `backend/utils/text.py` má čtyři vlastní funkce. Veřejné funkce připravují text pro uložení nebo normalizují dotaz pro hledání; dva soukromé helpery jsou mezikroky sanitizace. Jde o synchronní transformace řetězců: samy neukládají databázi, nic neposílají, nelogují a nečtou čas. Callery zajišťují validaci vstupních schémat, délkové limity, duplicity a transakce.

## Sanitizace pro uložení

`sanitize_text(text: str) -> str` nejprve odstraní vybrané ASCII řídicí znaky. Poté nejvýše desetkrát provede `_jedno_kolo`: `bleach.clean(tags=[], strip=True)`, `html.unescape` a nové odstranění řídicích znaků. Rovnost starého a nového výsledku smyčku ukončí. Při vyčerpání všech deseti měnících se kol se použije další Bleach průchod bez následného dekódování. Tuto větev je nutné odlišit od dosaženého pevného bodu.

Nakonec regex vloží mezeru za `<`, pokud následuje ASCII písmeno, `/`, `!` nebo `?`, a výsledek ořízne pomocí `strip()`. Obvyklé porovnání s mezerou za `<` tato úprava nezasahuje. Samostatné uvozovky, ampersandy a některá `<` zůstávají běžnými znaky. Výstup může být prázdný a v mezní větvi může zachovat escapovanou podobu.

`_odstran_ridici` maže pouze rozsahy U+0000–0008, U+000B, U+000C, U+000E–001F a U+007F. Tabulátor a CR/LF neobsahuje; nejde o odstranění všech Unicode formátovacích znaků. `_jedno_kolo` je mezikrok: dekódování může odhalit další tagový tvar, který zpracuje až další kolo. Není vhodné jeho výstupu automaticky připsat vlastnosti celé sanitizace.

Anotace `str` není převod neznámé hodnoty. Helpery nepřijímají `None` jako prázdný řetězec a chyby knihoven nezachytávají. Nemají vlastní délkový limit. Strop počtu kol není časový ani paměťový limit velikosti vstupu. Docstring deklaruje idempotenci; tento zdrojový blok ji univerzálně neprokazuje pro patologickou větev po vyčerpání stropu.

## Normalizace pro hledání

`normalize_text(text: str) -> str` provede NFD, zakóduje ASCII s `errors="ignore"`, dekóduje výsledné bajty jako UTF-8, použije `lower()` a `strip()`. Je to ztrátová transformace. Znaky bez zachované ASCII podoby se zahodí; různé názvy mohou kolidovat a neprázdný řetězec může skončit prázdný. Vnitřní mezery a ASCII interpunkce se tím neslučují ani obecně neodstraňují.

NFD není kompatibilitní NFKD a `lower()` není `casefold()`. Funkce není obecná transliterace, sanitizace HTML ani generátor jedinečného klíče. `key_from_name` v katalogovém importu teprve dodatečně mění mezery a interpunkci, doplňuje krátký základ a řeší kolize příponou.

`MealService.search` kontroluje délku dotazu před normalizací. Tento zdrojový kontrakt nezaručuje nejméně dva znaky výsledné ASCII podoby. Konkrétní výsledky databázového dotazu zde nebyly vykonány.

## Aktivní návaznosti a výstupní kontext

Sanitizaci používají služby jídel, kategorií, událostí, synchronizační ingest, import katalogu a router záchranných sacharidů. Název a poznámka se někde dodatečně zkracují nebo se prázdný výsledek převádí na `None`; to jsou pravidla konkrétního calleru. Seed a servisní skripty nejsou důkazem aktivního HTTP toku.

HTML report používá samostatné `_esc`, které volá `html.escape(str(value), quote=True)`. Sanitizace vstupu tuto výstupní ochranu nenahrazuje. Oficiální dokumentace Bleach odlišuje HTML fragment od atributů, CSS, JavaScriptu a dalších kontextů; GlucoBite navíc Bleach výsledek dekóduje. [Bleach 6.4.0: sanitizing text fragments](https://bleach.readthedocs.io/en/v6.4.0/clean.html). Standardní dekódování referencí a rozdíl od escapování popisuje [Python 3.12: html](https://docs.python.org/3.12/library/html.html#html.unescape); formy normalizace popisuje [Python 3.12: unicodedata](https://docs.python.org/3.12/library/unicodedata.html#unicodedata.normalize).

`requirements.txt` deklaruje Bleach 6.4.0. Nebyla zjišťována skutečně nainstalovaná ani nasazená verze. AST byl přečten jednou pro tento nový modul; žádná funkce aplikace nebo knihovny, test, DB ani SQL případ nebyl spuštěn. Zdrojový popis není penetrační nebo univerzální bezpečnostní důkaz.
