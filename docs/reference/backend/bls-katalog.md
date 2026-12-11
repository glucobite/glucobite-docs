# Reference BLS: načítání, sestavení a import

[Reference](../README.md) · [Význam dat](../../technika/bls-katalog.md) · [Provoz](../../provoz/import-bls.md)

Vlastník: veřejný katalog / backend. Platnost dle [matice vydání](../../zmeny/vydani.md). Všech 18 vlastních funkcí ve třech modulech, 107 izolovaných kontrol. Skutečný produkční import, originální XLSX ani odborná revize překladů nebyly provedeny.

## Modul `backend/services/bls_katalog.py`

<a id="symbol-92684d18ddc6bac3"></a>
### `slozit`

**ID:** `SYMBOL-92684d18ddc6bac3` · **Umístění:** `backend/services/bls_katalog.py:57`

```python
slozit(text: str | None) -> str
```

Připraví text pro hledání bez běžné diakritiky a s jednotnými mezerami.

**Vstupy, výsledek, účinky a meze:** Vstup str nebo None; vrací str. Falsy vstup dává prázdný text, jinak Unicode NFKD, odstranění kombinujících znaků, lower a sloučení bílých znaků s trim. ß se nemění na ss; neprovádí jazykové skloňování. Čistá synchronní funkce bez I/O, neplatný pravdivý typ může vyvolat výjimku. Používá index synonym a serverové lokální hledání; SQL obdoba používá omezený translate seznam, nikoli toto tělo.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-e1de5de64be5df99"></a>
### `source_id`

**ID:** `SYMBOL-e1de5de64be5df99` · **Umístění:** `backend/services/bls_katalog.py:66`

```python
source_id(kod: str) -> str
```

Spojí BLS kód se jmenným prostorem veřejného katalogu.

**Vstupy, výsledek, účinky a meze:** Vstup kod, výstup text bls:\<kod> pomocí interpolace. Neověřuje formát, neodstraňuje mezery a neprovádí databázové hledání. Používá převod řádku, index synonym a importer jako stabilní identitu; žádné vedlejší účinky.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-916dd7f789c4d6a5"></a>
### `nacti`

**ID:** `SYMBOL-916dd7f789c4d6a5` · **Umístění:** `backend/services/bls_katalog.py:71`

```python
nacti() -> dict
```

Načte a v procesu podrží celý český výběr BLS.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; implicitně DATA_PATH. Čte UTF-8 JSON a vyžaduje objekt s polozky typu list; jinak ValueError. Chybějící soubor ve skutečnosti vyvolá FileNotFoundError, chyba JSON vlastní výjimku. Lru_cache(maxsize=1) vrací stejný měnitelný dict; nesleduje změny souboru, nevaliduje každou živinu. Používají importer a index synonym. Invalidace této cache sama nezruší cache indexu.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-bc65ff5489a4c46d"></a>
### `polozka_na_radek`

**ID:** `SYMBOL-bc65ff5489a4c46d` · **Umístění:** `backend/services/bls_katalog.py:79`

```python
polozka_na_radek(p: dict) -> dict
```

Převede jednu položku výběru na hodnoty pro model PublicFood.

**Vstupy, výsledek, účinky a meze:** Vyžaduje dict s nazev a kod; chybějící klíč vyvolá KeyError. Český název nastaví do name/name_cs, category z kategorie, confidence použije truthy hodnotu nebo B, source=bls a prefixovaný source_id. Šest živin převádí int/float na float a vše ostatní na None, nikoli nulu; bool projde jako číslo a NaN/Infinity nejsou odfiltrovány. Energie kcal/100 g, ostatní g/100 g. Vrací nový dict bez zápisu DB. Importer jej používá pro porovnání a vložení; nepřenáší německý název, synonyma, overit, brand, barcode či porci.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-1d0febe2bbe4aa48"></a>
### `_index_synonym`

**ID:** `SYMBOL-1d0febe2bbe4aa48` · **Umístění:** `backend/services/bls_katalog.py:101`

```python
_index_synonym() -> tuple[tuple[str, tuple[str, ...]], ...]
```

Vytvoří v paměti index složených synonym a jejich BLS identifikátorů.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; z nacti vezme polozky. Výjimku samotného načtení zachytí a vrátí prázdnou tuple; výjimky z následné smyčky už propagují. Pro každý item složí neprázdná synonyma přes slozit a uchová tuple(sid, tuple(synonyma)); položky bez použitelných synonym vynechá. Lru_cache(maxsize=1) si zapamatuje i prázdný výsledek po chybě. Neprovádí DB zápis ani deduplikaci SID. Volá source_ids_podle_synonym; potřebuje samostatnou invalidaci po změně podkladu.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-57dd9a5287cc0055"></a>
### `source_ids_podle_synonym`

**ID:** `SYMBOL-57dd9a5287cc0055` · **Umístění:** `backend/services/bls_katalog.py:115`

```python
source_ids_podle_synonym(dotaz: str, *, strop: int=200) -> list[str]
```

Najde identifikátory potravin podle českých synonym pro serverové hledání.

**Vstupy, výsledek, účinky a meze:** Vstup dotaz a keyword strop=200. Po slozit je délka <2 bez výsledku; délka 2 vyžaduje celé shodné synonymum, >=3 dovoluje podřetězec. V pořadí indexu přidává SID a teprve pak kontroluje počet >=strop; strop 0 nebo záporný tak dovolí první shodu. Vrací list[str], bez deduplikace a bez záruky existence těchto řádků v DB. Sama nezapisuje; první volání může přes cache číst JSON. Chyby nekonzistentních položek se mohou propagovat. _lokalni_hledani kombinuje výstup s source=bls a SQL IN.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

## Modul `backend/scripts/import_bls.py`

<a id="symbol-ff025ccdc13560eb"></a>
### `_stejne`

**ID:** `SYMBOL-ff025ccdc13560eb` · **Umístění:** `backend/scripts/import_bls.py:45`

```python
_stejne(a, b) -> bool
```

Rozhodne, zda se dvě hodnoty importovaného pole považují za stejné.

**Vstupy, výsledek, účinky a meze:** Dvě int/float porovnává přes absolutní rozdíl <1e-6, striktně menší; bool se zde také chová jako číslo. NaN i dvojice stejných nekonečen nejsou numericky shodné. Ostatní typy porovnává a==b, takže None/None je shoda a None/0 nikoli. Vrací bool, bez I/O; tolerance je v jednotce konkrétního pole. Používá _rozdily.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-1d7a21768ebd6724"></a>
### `_rozdily`

**ID:** `SYMBOL-1d7a21768ebd6724` · **Umístění:** `backend/scripts/import_bls.py:51`

```python
_rozdily(radek: PublicFood, novy: dict) -> list[str]
```

Vyjmenuje spravovaná pole, jejichž importovaný obsah se liší od databáze.

**Vstupy, výsledek, účinky a meze:** Vstup radek PublicFood a novy dict; výstup seznam jmen v pořadí POLE_RADKU. Používá _stejne nad deseti poli (jména, kategorie, confidence, šest živin); neporovnává barcode, brand, source, porce ani čas. Chybějící atribut/klíč propaguje. Bez změny objektu, volá proved.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-91be21f6326beb27"></a>
### `proved`

**ID:** `SYMBOL-91be21f6326beb27` · **Umístění:** `backend/scripts/import_bls.py:55`

```python
proved(session, *, apply: bool=False, prepsat_zmenene: bool=False, polozky: list[dict] | None=None) -> dict
```

Porovná BLS výběr s veřejným katalogem a podle režimu vloží či přepíše řádky.

**Vstupy, výsledek, účinky a meze:** Async session; apply=False, prepsat_zmenene=False, polozky=None načte veřejný JSON. Převod do mapy podle prefixovaného kódu ponechá poslední vstupní duplicitu. SELECT zahrne source=bls OR source_id LIKE bls:%. Cizí zdroj bez vlastní BLS shody se přeskočí; při BLS i cizí shodě se použije první BLS. Bez shody se počítá nový a jen při apply přidá s trojicí časů UTC. Beze změny se netýká času. Rozdíly se vypíší, přepis všech deseti polí včetně None a last_fetched_at/updated_at nastane jen při apply+prepsat. Přebývající BLS řádky se vrátí seřazené, nemažou se. Kombinace jejich None a str source_id vyvolá TypeError před commitem. Apply provede jeden commit i při nulové změně; dry-run nemění session. Vrací souhrnný dict; neřeší vlastní rollback, zamykání, konkurenci nebo staré duplicity. Původní _run dodává session; podrobná tabulka stavů v provozním výkladu.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-a4dba37d52c679d4"></a>
### `_vypis`

**ID:** `SYMBOL-a4dba37d52c679d4` · **Umístění:** `backend/scripts/import_bls.py:118`

```python
_vypis(s: dict) -> None
```

Převede souhrn importera na text pro správce.

**Vstupy, výsledek, účinky a meze:** Vyžaduje úplný souhrnný dict z proved, vrací None a tiskne režim, atribuci a počty. Vypíše nejvýše prvních 50 odlišných SID a jmen polí. Při odlišnostech a nulovém počtu přepsání přidá vysvětlení volby --prepsat-zmenene; cizí a přebývající řádky tiskne jen počtem. Není JSON export a nevypisuje původní/cílová čísla. Chybějící klíče nejsou zachytávány. Volá _run.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-34ea9b0e167ee038"></a>
### `_run`

**ID:** `SYMBOL-34ea9b0e167ee038` · **Umístění:** `backend/scripts/import_bls.py:136`

```python
_run(apply: bool, prepsat: bool) -> None
```

Otevře backendovou databázovou session pro jeden běh importera a vypíše výsledek.

**Vstupy, výsledek, účinky a meze:** Async vstupy apply a prepsat; uvnitř importuje AsyncSessionLocal z database, vstoupí do async context manageru, await proved a předá souhrn do _vypis. Vrací None; správa spojení a ukončení session patří kontextovému správci. Výjimky neobaluje, neověřuje HTTP oprávnění. Volá main. Při dokumentačním ověření byl pouze tento import database výslovně nahrazen oddělenou paměťovou session; skutečná konfigurace se nepoužila.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-1f6619135d257ea8"></a>
### `main`

**ID:** `SYMBOL-1f6619135d257ea8` · **Umístění:** `backend/scripts/import_bls.py:143`

```python
main() -> None
```

Zpracuje přepínače příkazové řádky pro nanečisto nebo vědomý zápis.

**Vstupy, výsledek, účinky a meze:** Implicitní vstup argv. --dry-run a --apply jsou vzájemně výlučné; výchozí je apply=False. --prepsat-zmenene bez --apply skončí argparse chybou. Přijaté volby předá asyncio.run(_run(...)); bez návratové hodnoty, výstup přes _vypis, chyby parseru SystemExit a chyby jádra propagují. Spouští modulový if-main. Parser byl kontrolován s náhradním _run, skutečné tělo _run zvlášť na paměťové session.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

## Modul `backend/scripts/bls_sestav_vyber.py`

<a id="symbol-dc9fe8b4abcd90c6"></a>
### `cislo`

**ID:** `SYMBOL-dc9fe8b4abcd90c6` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:60`

```python
cislo(v)
```

Převede hodnotu buňky BLS na zaokrouhlené číslo nebo chybějící údaj.

**Vstupy, výsledek, účinky a meze:** Bool a None vrací None; int/float převádí na float a round(...,2), všechny texty včetně numerického textu, TR, - a <LOD/<LOQ vrací None. Nula zůstává nula; záporná čísla, NaN a Infinity nejsou odmítnuty. Jednotky nemění, pouze omezuje desetinná místa. Bez I/O, volá sestav pro šest živin. Nejde o převod obecně lokalizovaných čísel ani klinickou validaci.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-8a30685caea5a7c6"></a>
### `nacti_xlsx`

**ID:** `SYMBOL-8a30685caea5a7c6` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:69`

```python
nacti_xlsx(cesta: str) -> dict[str, dict]
```

Načte identitu a šest vybraných hodnot z prvního listu originální tabulky.

**Vstupy, výsledek, účinky a meze:** Vstup cesta str; openpyxl.load_workbook(read_only=True), bez data_only. První řádek je hlavička. Sloupce se hledají podle CODE+mezera bez Datenherkunft/Referenz; poslední shoda vyhraje, chybějící kódy SystemExit. Každý řádek s truthy prvním polem se uloží pod str(kod).strip(), jména z druhého/třetího sloupce a živiny dle indexů; duplicitní kód v XLSX přepíše poslední řádek. Vrací dict kód→raw údaje, ještě nezaokrouhluje. I/O a parsovací chyby propagují, workbook nemá explicitní close v této funkci. Volá main; synteticky kontrolován skutečný openpyxl.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-eb99bbe01ca02d26"></a>
### `nacti_preklad`

**ID:** `SYMBOL-eb99bbe01ca02d26` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:94`

```python
nacti_preklad(cesta: str) -> list[dict]
```

Přečte české názvy, kategorie, synonyma a poznámky z textového výběru.

**Vstupy, výsledek, účinky a meze:** Vstup UTF-8 cesta, výstup list[dict]. Prázdné řádky a # na sloupci 0 ignoruje; @ na sloupci 0 nastaví oříznutou kategorii. Položka vyžaduje >=2 části svislítka a truthy kategorii, jinak SystemExit s číslem řádku. Ořízne kód/název, třetí část rozdělí čárkami na neprázdná synonyma. Čtvrtá je poznámka nebo None; prefix OVERIT bez ohledu na velikost odstraní po dvojtečku, bez ní vrací obecnou poznámku. Další části ignoruje. Neověřuje duplicity ani prázdný kód/název; I/O chyby propagují. Volá main při --preklad.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-dd65bf7d58b031a1"></a>
### `sestav`

**ID:** `SYMBOL-dd65bf7d58b031a1` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:118`

```python
sestav(xlsx: dict[str, dict], preklad: list[dict]) -> dict
```

Složí vybranou českou podmnožinu s živinami a vlastní klasifikací A/B.

**Vstupy, výsledek, účinky a meze:** Vstup slovník XLSX a seznam výběru. Duplicate kód, duplicate nazev.lower() nebo kód nepřítomný v XLSX ukončí SystemExit; lower kontrola název neořezává. Z původních dat bere německý název a šest hodnot přes cislo, z výběru český název/kategorii/synonyma/overit. B při prvním znaku kódu D/X/Y nebo truthy overit, jinak A. Chybějící klíče a prázdný kód v nekonzistentním vstupu mohou propustit běžnou výjimku. Vrací pevnou HLAVICKA + pocet + polozky; bez zápisu souboru. Neukládá původ/referenci jednotlivých živin a nemění pevná metadata podle jiného dodaného vydání XLSX. Volá main před zapis.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-0635486f08a1d071"></a>
### `zapis`

**ID:** `SYMBOL-0635486f08a1d071` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:145`

```python
zapis(data: dict, cesta: Path) -> None
```

Zapíše výběr jako UTF-8 JSON s jednou položkou na řádek pro kontrolu změn.

**Vstupy, výsledek, účinky a meze:** Vstup data dict a cesta Path; vrací None. Hlavičku formátuje s odsazením, položky kompaktně bez ASCII escapování. Složený text znovu parsuje přes json.loads, vytvoří rodiče a přímo write_text přepíše cíl. Není atomický zápis, záloha, kontrola SHA ani úplná validace rozsahů; standardní Python json dovoluje NaN/Infinity. Chyby serializace a souboru propagují. Volá main, v ověření pouze cíle pod dokumentace-v1.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

<a id="symbol-8384d53d2f373cca"></a>
### `main`

**ID:** `SYMBOL-8384d53d2f373cca` · **Umístění:** `backend/scripts/bls_sestav_vyber.py:156`

```python
main() -> None
```

Spojí načtení tabulky a překladu, sestavení a zápis výběru podle argumentů.

**Vstupy, výsledek, účinky a meze:** Implicitně argv; povinné --xlsx, volitelné --preklad, --vstup a --vystup. Bez překladu čte polozky z JSON vstupu; oba JSON defaulty jsou DATA_PATH. Volá sestav(nacti_xlsx(...),preklad), zapis a vypíše počet a cestu. Defaultní cíl tedy přepisuje aplikační soubor, není režimem nanečisto. Neprovádí databázový import ani síťové stažení. Parser SystemExit, ostatní chyby propouští. Původní main ověřen oběma větvemi výhradně s explicitními syntetickými cestami v dokumentaci.

**Souvislosti:** [BLS a cesta do hledání](../../technika/bls-katalog.md), [sestavení/import a chyby](../../provoz/import-bls.md), [serverové hledání](../../technika/potraviny-server.md).

