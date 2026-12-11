# Porovnání denních hranic časových zón

`backend/scripts/measure_timezone_day_shift.py` čte CSV bodů, seskupuje stejné vstupy podle kalendářních dnů v referenční a kandidátních zónách a tiskne rozdíly. Výpočet pojmenovaný `tir` je v tomto skriptu podíl vstupních bodů splňujících zadanou podmínku, nikoli časově vážený důkaz klinického výsledku. Tato reference popisuje zdroj; žádný CSV soubor ani skutečné měření nebyly otevřeny nebo provedeny.

**Oblast odpovědnosti:** backend a provozní diagnostika časových hranic; osobní garant zde není určen. **Dokumentovaný stav:** úplná prostá četba dne 6. 11. 2026, 221 řádků, SHA-256 `51a9ee61b674bd164af22fd3a0aaf7d2fac297baa02693b5d5563634e01a6d28`. **Stav ověření:** source-only, ruční očekávání `NOT_EXECUTED`. Výchozí meze hodnot, názvy výchozích zón, komentáře a skutečné údaje zůstaly neprůhledné. Neproběhla změna systémové časové zóny.

<a id="local-pymodule-backend-scripts-measure-timezone-day-shift-py"></a>

## Modul a datový tok

**Identita:** `LOCAL:PYMODULE:backend/scripts/measure_timezone_day_shift.py`, původ `moduly-python.json#/380`, rozsah 1–221. Je to existující discovery klíč, ne nový kanonický symbol.

Modul používá standardní `argparse`, `csv`, `datetime`, `ZoneInfo` a `defaultdict`. Neimportuje vlastní aplikační databázi ani routery; implementace knihoven a databáze pravidel časových zón nebyly součástí četby. Vlastní tok je CSV → normalizace časů do UTC → seskupení podle zóny → porovnání a textový výpis. Kód neobsahuje vlastní SQL, síťové volání, nastavení systémové zóny nebo zápis výsledného souboru.

Pod `__name__ == "__main__"` na řádcích 220–221 volá `main` a předá jeho návratovou hodnotu do `SystemExit`. Výstup může obsahovat vstupní cestu, rozsah datumů, hranice a datově odvozené souhrny; skript je sám nerediguje. Žádný skutečný výpis zde nevznikl.

<a id="symbol-135d358e380badd1"></a>

## `load_readings`

**Umístění / identita:** řádky 59–81, `SYMBOL-135d358e380badd1`. Rozhraní: `load_readings(path: str) -> list[tuple[datetime, float]]`.

Otevře textový soubor s `encoding="utf-8"` a `newline=""`, použije `csv.DictReader` a očekává klíče `timestamp` a `value`. Oba vstupy přes fallback na prázdný řetězec ořeže pomocí `strip`. Chybějící nebo prázdná položka vede k přeskočení řádku, nikoli k vlastní chybě schématu hlavičky.

Pokud časový řetězec končí `+00`, nahradí právě tento tříznakový konec za `+00:00`. Neobsahuje zvláštní vlastní přepis `Z`; jiné rozpoznávání ponechává `datetime.fromisoformat`. Načtení času a převod hodnoty přes `float` jsou v `try`, kde pouze `ValueError` vede k přeskočení řádku. Naivní čas bez `tzinfo` považuje za UTC, nikoli za čas referenční zóny. Pak každý čas převede přes `astimezone(timezone.utc)` a uloží dvojici.

Seznam se před vrácením seřadí na místě podle času callbackem níže. Duplicity neodstraňuje; neověřuje jednotky, fyziologický rozsah, konečnost `float`, pravidelnost vzorkování nebo mezery. Souborový kontext zavře při odchodu, ale chyby otevření, dekódování, CSV a další nepokryté chyby propagují. Volá ji `main`.

<a id="symbol-5dc1d1ba6abcc25f"></a>

### Klíč řazení `load_readings.lambda#1`

**Umístění / identita:** řádek 80, `SYMBOL-5dc1d1ba6abcc25f`. Ručně popsané rozhraní: jeden vstup `x`, výstup jeho první položka, očekávaný čas.

Je klíčem `out.sort` v [`load_readings`](#symbol-135d358e380badd1). Sám nemění dvojici ani neprovádí I/O; řazení seznamu zajišťuje volající. Nevhodný typ nebo chybějící první položka může vyvolat chybu bez vlastního handleru. Není to další převod času.

<a id="symbol-d8aa7b4740dae954"></a>

## `daily_tir`

**Umístění / identita:** řádky 84–96, `SYMBOL-d8aa7b4740dae954`. Rozhraní: `daily_tir(readings, tz: ZoneInfo, tir_low: float, tir_high: float) -> dict`.

Každý čas převede do `tz` a použije jeho `date()` jako klíč. Počet `n` zvýší pro každý bod; počet uvnitř zvýší při inkluzivním `tir_low <= val <= tir_high`. Vrací mapu pozorovaných datumů na `n` a `tir`, kde `tir` je procentní podíl těchto bodů zaokrouhlený na **jedno desetinné místo**. Prázdný vstup vrátí prázdnou mapu; nevytváří prázdné dny mezi body a neváží intervaly jejich trváním.

Hranice se předávají jako vstupy; tato reference neuvádí klinické defaulty ani je neschvaluje. Funkce nekontroluje jejich pořadí nebo konečnost hodnot a vstup sama znovu nenormalizuje tak jako loader. Nemění původní seznam a nemá vlastní I/O ani handler pro vadné časy či typy. Při obvyklém použití factory vytváří čítač až pro skutečně navštívený bod, takže nevzniká prázdný bucket dělený nulou. Volá ji `main` pro referenční i kandidátní zóny.

<a id="symbol-9ac2287e999701bc"></a>

### Factory `daily_tir.lambda#1`

**Umístění / identita:** řádek 86, `SYMBOL-9ac2287e999701bc`. Bezargumentová factory vrací nový slovník s nulovými čítači `n` a `in`.

Používá ji `defaultdict` při chybějícím klíči v [`daily_tir`](#symbol-d8aa7b4740dae954). Každé takové volání poskytuje samostatný slovník; nejde o sdílený předem vytvořený čítač mezi dny. Nemá vlastní I/O, další validaci ani zachycení chyb.

<a id="symbol-9597d53f7d38ceed"></a>

## `overall_tir`

**Umístění / identita:** řádky 99–104, `SYMBOL-9597d53f7d38ceed`. Rozhraní: `overall_tir(readings, tir_low: float, tir_high: float) -> tuple[int, float]`.

Získá počet přes `len`. Pro prázdný vstup vrátí `(0, 0.0)`; jinak spočítá body ve stejném inkluzivním rozsahu a vrátí počet a procentní podíl zaokrouhlený na **dvě desetinná místa**. Výsledek používá stejné váhy bodů, ne délky časových intervalů.

Časová zóna není vstupem ani součástí této funkce. `main` ji v kandidátní smyčce znovu volá se stejnými body a hranicemi; tento opakovaný výpočet není nezávislý medicínský nebo časový oracle. Vlastní kontrola mezí a konečnosti chybí; chyby délky, iterace či porovnání propagují. Žádné I/O zde není.

<a id="symbol-f80844ee23e5d88f"></a>

## `utc_today_mismatch_hours`

**Umístění / identita:** řádky 107–122, `SYMBOL-f80844ee23e5d88f`. Rozhraní: `utc_today_mismatch_hours(tz: ZoneInfo, sample_date) -> int`.

Z komponent `year`, `month`, `day` vstupu sestaví 24 UTC okamžiků, jeden na začátku každé celé hodiny. Počítá, kolikrát se datum UTC okamžiku liší od data jeho převodu do `tz`. Nečte systémové „dnes“. `main` předává datum prostředního prvku časově seřazených UTC bodů, tedy výběr podle indexu, ne nezávislou reprezentativní sadu dnů.

Konverze používá `ZoneInfo` pro jednotlivé okamžiky. Vlastní implementace přechodů DST ani tabulky pravidel se zde znovu neposuzují. Jde o vzorek 24 UTC hodinových bodů, nikoli délku celého místního dne, minutovou integraci nebo důkaz správnosti dne s 23 či 25 hodinami. Neplatné datum, zóna nebo další chyba konstrukce či převodu nemají vlastní handler. Funkce neprovádí I/O ani změnu systémové zóny; volá ji výpis v `main`.

<a id="symbol-d06d013d7310e569"></a>

## `main`

**Umístění / identita:** řádky 125–217, `SYMBOL-d06d013d7310e569`. Rozhraní: `main() -> int`, procesní argumenty přes `argparse`.

| Volba | Zpracování |
|---|---|
| `--csv` | Povinná vstupní cesta; žádný skutečný soubor v této práci otevřen nebyl. |
| `--ref` | Referenční jméno zóny; zdrojový default zůstává skrytý. |
| `--tz` | `append`, opakované kandidátní zóny; bez nich pevný seznam pěti neprůhledných defaultních jmen. Duplicity vlastní kód neodstraňuje. |
| `--tir-low`, `--tir-high` | Převod `float`, defaulty ze zdrojových konstant zůstávají skryté; vlastní kontrola pořadí nebo konečnosti není. |

Po načtení prázdného výsledku vypíše diagnostiku na stderr a vrátí `2`. Jinak vytváří referenční `ZoneInfo` bez vlastního záchytu, spočítá denní a celkový souhrn a tiskne hlavičku. Chybná reference tak může ukončit postup ještě před hlavičkou. Parserové chyby a nápovědu deleguje `argparse`.

Pro každého kandidáta chrání pouze konstrukci `ZoneInfo` obecným `except Exception`: vypíše diagnostiku a pokračuje. Další výpočty a výpisy už tento handler nepokrývá. I pokud žádný kandidát tímto průchodem neprojde, může závěrečný souhrn a návrat `0` stále nastat; návratový kód tedy není důkazem přijetí všech zón nebo úspěšného ověření správnosti.

### Co přesně porovnává

Denní rozdíly počítá pouze pro **průnik datumů** obou map. Od kandidátního denního `tir` odečítá referenční a rozdíl zaokrouhluje na jedno místo; vedle něj uchovává rozdíl `n`. Počet změněných dnů sleduje pouze nenulový zaokrouhlený rozdíl `tir`, nikoli samotnou změnu počtu bodů. Okrajová data přítomná jen v jedné mapě se do těchto denních delt nezahrnou.

Samostatně prochází všechny body a počítá ty, jejichž kalendářní datum v kandidátní a referenční zóně se liší. Tento čítač není omezen průnikem denních map. Tiskne počty dnů, přesunutých bodů, souhrny denních rozdílů, opětovný celkový podíl a hodinový vzorek výše. Prázdné seznamy delt mají ve výpisech vlastní nulové fallbacky; ty nejsou novým důkazem absence chyb.

Pro detail vybírá nejvýše deset dnů podle absolutní delty `tir`. Tabulku ale otevře jen tehdy, když první vybraná delta `tir` není nulová. Samotné změny `n` bez delty `tir` proto detailní tabulku otevřít nemusí. Uvnitř tabulky vynechává řádky, kde jsou oba rozdíly nulové. Nejde o nezávislé posouzení příčin změny ani klinické závažnosti.

<a id="symbol-1bb239cc9d20b3d0"></a>

### Klíč řazení `main.lambda#1`

**Umístění / identita:** řádek 202, `SYMBOL-1bb239cc9d20b3d0`. Jeden vstup `x`, výstup záporné absolutní hodnoty jeho druhé položky, tedy denní delty `tir`.

Je klíčem `sorted(deltas, ...)` v [`main`](#symbol-d06d013d7310e569). Vyvolá pořadí od největší absolutní delty; neřadí podle počtu bodů. Shody zachovávají vstupní pořadí již seřazených společných datumů. Sám nemění n-tici ani neprovádí I/O; chyby indexování, typu či `abs` propagují.

## Ruční očekávání — NOT_EXECUTED

Chybějící CSV položky nebo zachycený `ValueError` mohou snížit počet použitých bodů bez samostatné chyby hlavičky. Naivní čas se považuje za UTC. Přesunutý bod se může promítnout do jiného počtu dnů, zatímco denní delta sleduje pouze společná data. Celkový podíl znovu používá stejné body a hranice. Čistě početní změna může zůstat bez detailní tabulky. Nic z toho nebylo provedeno nad skutečnými údaji ani přepočítáno jako nový oracle.

Současný fyzický hash souhlasí s historickým descriptorem. Tato shoda sama neobnovuje per-ID rawcapture, staré signatury, AST, source_doc nebo runtime výsledky. Existující tři callbacky mají vlastní dohledatelné karty; nevznikají nové identity, klinické závěry ani automatický C1 zápočet.
