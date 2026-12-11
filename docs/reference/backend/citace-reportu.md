# Reference: citace reportu

Čtyři individuální source-only kontrakty; tři top-level funkce a jeden named replacement callback. Bibliografická/klinická ani runtime validace se tímto neprovádí.

<a id="symbol-3010bfae9ec2ce0f"></a>

## cit

`SYMBOL-3010bfae9ec2ce0f` · `backend/services/report_zdroje.py:261`–`269`

```python
cit(*klice: str) -> str
```

**Účel:** Vytvoří interní citační marker z jednoho nebo více známých klíčů registru; čísla při tom ještě nepřiděluje.

**Vstupy:** Libovolný počet pozičních klice:str, ale alespoň jeden. Známé klíče jsou v aktuálním mutable dictionary ZDROJE (34 zdrojových textových záznamů). Jednotky ani datum nejsou vstupem.

**Výstup:** Řetězec ⟦CIT:key1;key2⟧ se vstupním pořadím a opakováními klíčů. Nevrací HTML horní index, bibliografický text ani důkaz správnosti citovaného tvrzení.

**Postup:** Bez klíče ValueError. Každý klíč membership testem ověří v ZDROJE; první neznámý vyvolá KeyError. Po validaci spojí středníkem uvnitř pevných Unicode oddělovačů.

**Vedlejší účinky:** Jen čte registr a vytváří řetězec; žádné IO, prohlížeč, DB, log, změna registru ani globální čítač.

**Chyby a limity:** Výslovný ValueError při prázdném *args a KeyError při neznámém klíči. Nemá catch; nevhodný/unhashable typ může propagovat TypeError. Neověřuje bibliografii, URL dostupnost, klinickou autoritu ani sémantickou vazbu článku k metrice.

**Volající:** Aktivní routers/report_html.py importuje přímo cit a používá jej při skládání reportu i v module-level konstantách _D13_SPANEK_POPIS a _D32_POHYB_LITERATURA. Neznámý klíč by se proto nemusel projevit až při renderování; validace se provádí při skutečném volání.

**Čas a souběh:** Synchronní bez časových jednotek/cache. Pořadí volání cit nerozhoduje o číslech; určují se až podle pořadí markerů v hotovém markup. Registr se nesnímá do neměnné kopie.

<a id="symbol-d1506f3a9cb8395c"></a>

## _sup

`SYMBOL-d1506f3a9cb8395c` · `backend/services/report_zdroje.py:272`–`274`

```python
_sup(cisla: list[int]) -> str
```

**Účel:** Obalí dodaný seznam citačních čísel do malého HTML horního indexu.

**Vstupy:** cisla:list[int] podle anotace; příchozí pořadí i opakování přebírá, funkce je sama netřídí/nevaliduje. Aktivní caller dodá seřazené deduplikované kladné indexy.

**Výstup:** String <sup class=cit ...>[n,m]\</sup> s pevnými inline styly. Pro prázdný list by vznikl prázdný obsah závorek; nejde o klikací odkaz na bibliografii.

**Postup:** str(c) pro každý prvek, comma join, spojení s pevným \<sup> prefixem/suffixem. Třídění a deduplikace patří volajícímu callbacku.

**Vedlejší účinky:** Žádné IO, mutace, registr nebo čítač; pouze tvorba textu.

**Chyby a limity:** Bez catch nebo kontroly, že prvky jsou int. Jejich str/iterace může propagovat chybu; obsah se tu HTML-neescapuje. Aktivní cesta vytváří indexy z len(poradi), takže nejde o obecný sanitizer libovolného vstupu.

**Volající:** Pouze ocisluj._nahrad jako výstup regex replacement callbacku. Generátor uvnitř join není další explicitní vlastní raw definice tohoto zvoleného inventáře.

**Čas a souběh:** Synchronní stateless HTML helper, bez lokality/doby/date nebo sdílené číslovací paměti.

<a id="symbol-0650069925d7977e"></a>

## ocisluj

`SYMBOL-0650069925d7977e` · `backend/services/report_zdroje.py:277`–`313`

```python
ocisluj(markup: str, *, nadpis: str, uvod: str) -> tuple[str, list[str]]
```

**Účel:** Nahradí citační markery horními indexy v pořadí prvního textového výskytu a do první section značky vloží seznam použitých zdrojů.

**Vstupy:** markup:str a povinné keyword nadpis/uvod:str. Používá regex ⟦CIT:([A-Za-z0-9;\-]+)⟧, marker ⟦ZDROJE⟧ a registr ZDROJE. Zpracovává celý string, nikoli HTML DOM nebo jen viditelný text.

**Výstup:** Tuple(nový_HTML,poradi), kde poradi je nový list zdrojových klíčů v pořadí přidělených čísel 1..n. Bez rozpoznané citace se section markery odstraní a seznam je prázdný. Chybějící section marker znamená, že vytvořená bibliografie nemá kam být vložena; funkce ji nepřidá automaticky jinam.

**Postup:** Nové lokální poradi=[] a cislo={}. Regex sub volá vlastní _nahrad zleva doprava a nahradí markery. Pokud poradi není prázdné, pro každý unikátní klíč vytvoří numbered li s html.escape(ZDROJE[k],quote=False) a celý oddíl id=zdroje; nadpis i uvod vloží raw. Jinak oddil prázdný. replace(section,oddil,1) potom odstraní všechny zbývající section markery. Vrátí out a poradi.

**Vedlejší účinky:** Lokálně mutuje číslovací seznam/mapu přes closure, vrací nový markup; žádný registry write, DB, síť, log, klinický výpočet nebo fetch citovaných URL. Citation URL/DOI v bibliografii zůstává textem, funkce z něj negeneruje anchor.

**Chyby a limity:** Bez catch. Přímý raw marker neprochází cit membership validací: neznámé či prázdné klíče rozpoznané regexem mohou nejprve dostat lokální číslo a pak vyvolat KeyError při ZDROJE[k]. Chybně tvarovaný marker, který regex neshodne, zůstane textem. Nadpis/uvod ani zbytek markup se nesanitizují. Bez section markeru není vyvolána vlastní chyba, i když citační indexy vznikly.

**Volající:** routers/report_html.py:_build_html po složení celého dokumentu, který obsahuje ODDIL_ZNACKA před disclaimerem. Předá český nadpis/úvod, výstup ocisluj pošle až potom do localize_report_html(locale). Seznam _citovano dále v tomto footeru nepoužije. Celý renderer nebyl nově čten; jen importy, konkrétní konstanty a závěrečná finalizace.

**Čas a souběh:** Číslování začíná pro každý call znovu, bez sdíleného čítače/cache. Definuje je pořadí regex markerů v hotovém stringu, nikoli čas sestavení podbloků nebo cit volání. Regex zpracuje i shodný marker v atributu/komentáři, protože neparsuje HTML; bibliografie registr nesnímá proti externím souběžným změnám.

<a id="symbol-ce0e41a046e865be"></a>

## ocisluj._nahrad

`SYMBOL-ce0e41a046e865be` · `backend/services/report_zdroje.py:288`–`296`

```python
_nahrad(m: re.Match) -> str
```

**Účel:** Pojmenovaný nested regex replacement callback přidělí a znovu použije lokální čísla klíčů jednoho markeru a vrátí horní index.

**Vstupy:** m:re.Match, očekává group(1) s klíči oddělenými středníkem; closure poradi:list[str],cislo:dict[str,int] a modulový _sup. Není samostatné veřejné API.

**Výstup:** HTML _sup(sorted(cisla)) s čísly v rostoucím pořadí a každým číslem nejvýše jednou v daném markeru. Globální poradi nových klíčů naopak zachová pořadí prvního objevení ve vstupních markerech.

**Postup:** Split group(1) podle semicolon. Při prvním klíči append do poradi a cislo[k]=len(poradi), u známého použije index. Lokální cisla přidá jen jednou, seřadí a předá _sup. Obsah klíče před očíslováním neověřuje v ZDROJE.

**Vedlejší účinky:** Mutuje jen lokální per-call seznam/mapu rodiče ocisluj. Nevytváří vlastní per-module registry nebo stav mezi dokumenty a nevykonává IO.

**Chyby a limity:** Bez catch; nesprávný match/group nebo vnější manipulace closure může propagovat chybu. Neznámý klíč tu není odmítnut, KeyError je až v sestavování bibliography rodičem. Opakování se deduplikuje podle klíče/čísla, nikoli podle stejného bibliografického textu dvou různých registrních klíčů.

**Volající:** Předán jako replacement do _ZNACKA_RE.sub uvnitř ocisluj. Vytvoří se nově při každém volání rodiče a navenek se nevrací. Stabilní role report.sources.replaceCitationMarker zachovává původní SYMBOL-ce0e41a046e865be.

**Čas a souběh:** Synchronní callback po pořadí regex průchodu. Žádný čas, cache nebo zámek; closure je oddělená mezi jednotlivými ocisluj calls.

[Technický tok a limity HTML číslování](../../technika/citace-reportu.md).
