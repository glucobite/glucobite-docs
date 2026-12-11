# Jak brána doplňuje běhové závislosti

[Společná příprava](priprava-bran.md) · [Plná brána](../provoz/plna-brana.md) · [Úplná reference](../reference/provoz/brana-behovych-zavislosti.md)

K2 a plná testovací brána mohou testovat nový commit uvnitř již běžícího aplikačního kontejneru. Nový zdroj proto může vyžadovat balík, který jeho dosavadní prostředí neobsahuje. Společná příprava má pro tyto přímé běhové požadavky zvláštní krok. Tento text popisuje současný kód; příprava, instalace, Docker ani testovací databáze se při jeho ověřování nespustily.

## Dvě odlišné instalace

Příprava nejprve používá dosavadní `brana_doinstaluj_balicky`: z hostitelského `requirements-dev.txt` instaluje vývojové balíky do prostředí aplikačního kontejneru a zkouší vybrané importy. Tato cesta může systémové balíky změnit.

Po vytvoření a kontrole kopie HEAD následuje `brana_doinstaluj_bezove_zavislosti`. Porovnává **z této kopie** oba soubory, které instaluje Dockerfile, `backend/requirements.txt` i `backend/requirements-serving.txt`, s metadaty dostupných distribucí (od commitu `49226f506` z 3. 11. 2026). Chybí-li v kopii `requirements-serving.txt`, příprava skončí STOP s kódem 2 ještě před porovnáním. Není-li co doplnit, vrátí se bez pip instalace. Jinak zapisuje požadavkový soubor do kopie a spouští pip s `--target` do její `.brana-zavislosti`, bez cache a s `--no-deps`. Následuje zpřístupnění souborů pro čtení a odstranění bytecode v této složce.

`brana_env` řadí do `PYTHONPATH` nejprve kopii backendu a potom tuto dočasnou složku; běžné site-packages zůstávají další vrstvou. Pomocník se znovu spustí se stejným prefixem jako testy. Neprázdný výsledek druhé kontroly znamená explicitní konec 2. Úspěch pipu bez prázdné následné kontroly nestačí.

Dočasná složka se odstraní při příštím novém vytvoření kopie. Není to samostatný čistý image, úplný lock závislostí ani návrat všech systémových balíků do původního stavu. Pořád se kombinuje starší běžící prostředí, nová kopie kódu a případné lokálně doplněné požadavky.

```mermaid
flowchart TD
  A[Kopie HEAD a kontrola čerstvosti] --> B[Čtení requirements z kopie]
  B --> C{Vlastní kontrola vrátí řádky?}
  C -->|Ne| F[Poštovní pojistka a testovací fáze]
  C -->|Ano| D[Pip do dočasné složky bez tranzitivních závislostí]
  D --> E[Nová kontrola ve stejném prefixu prostředí]
  E -->|Prázdný seznam| F
  E -->|Neprázdný seznam| X[Konec 2]
```

Pip a Docker mohou také skončit svým jiným nenulovým kódem podle chybového režimu volajícího. Schéma nepředstavuje záruku jednotného kódu všech poruch. Plná brána může při použitelné staré zelené potvrzence skončit ještě před celou přípravou; tento krok se v takové větvi znovu neprovede.

<a id="calc-gate-requirement-check"></a>
## Co přesně znamená splněný požadavek

**CALC-GATE-REQUIREMENT-CHECK.** Je to vlastní softwarové pravidlo výběru řádků pro doplnění, nikoli důkaz úplné instalovatelnosti nebo úspěšného běhu aplikace. Výsledkem jednotlivého porovnání je `true`, `false` nebo `None`; poslední stav znamená, že tento parser výsledek nezná. Celý pomocník vrací pořadový seznam řádků, které nepovažuje za splněné.

Jméno distribuce převádí na malá písmena a běhy tečky, podtržítka či pomlčky mění na jednu pomlčku. Toto konkrétní pravidlo odpovídá [normalizaci jmen PyPA](https://packaging.python.org/en/latest/specifications/name-normalization/). Validaci obecného názvu však samotná transformační funkce neprovádí.

Verze má vlastní omezený parser: číselné release části, vybrané předverze, post a dev. Při běžném porovnání se lokální přípona neúčastní klíče a koncové nulové release části se zkracují. `===` je místo toho přesná shoda trimovaných řetězců. Wildcard `==`/`!=` porovnává release prefix. `~=` vyžaduje alespoň dva cílové segmenty, spodní mez a prefix bez posledního segmentu.

Úplný [standard verzových specifikátorů PyPA](https://packaging.python.org/en/latest/specifications/version-specifiers/) má širší pravidla. Tato dokumentace netvrdí, že vlastní implementace představuje jeho úplný parser či resolver: například verze s epochou `N!` jí není známá. Předverze, metadata, extras a výběr vhodného wheelu nejsou obecně ověřené tím, že se vrátil prázdný seznam.

| Ručně odvozený vstup | Výsledek vlastního helperu |
|---|---|
| Normalizace `Foo._-BAR` | `foo-bar` |
| `1.4.0 == 1.4` | `true` |
| `1.4rc1 >= 1.4` | `false` |
| `1.9 ~= 1.4` | `true` |
| `1.5 ~= 1.4.5` | `false` |
| `1.4.0 == 1.4.*` | `true` |
| `1.4.0 === 1.4` | `false` |
| Běžné porovnání s verzí `1!1.4` | `None`, tedy neznámé |

Tabulka je odvozená z aktuálních větví, nikoli zde vykonaný běh helperu nebo externího resolveru.

## Množina řádků a její meze

Metadata distribucí se načtou jednou před průchodem. První nalezené normalizované jméno vyhrává; jde o verzi z metadat, nikoli o pokus importovat právě tento modul. Z řádku se odstraní koncový komentář začínající `#` na začátku nebo po mezeře a následně se ořízne okolní whitespace.

Prázdné řádky se přeskočí. Volby začínající pomlčkou a URL požadavky pouze vyvolají varování a z kontroly se vynechají. Tato pomocná kontrola proto nepotvrzuje jejich splnění. Extras v hranatých závorkách se při lookupu neověřují. Čárkou oddělené podmínky vyžadují shodu všech částí; první neznámá nebo nepravdivá podmínka vrátí celý očištěný řádek. Funkce `nesplnene` vrací řádky v původním pořadí a opakované řádky zachová; teprve výpis programu je deduplikuje, takže každý chybějící řádek vytiskne jen jednou.

Marker za středníkem helper sám nevyhodnocuje. Zachová jej ve vráceném řádku, který dostane pip. To má konkrétní mez: jestliže balík chybí, ale marker pro toto prostředí neplatí, pip jej může oprávněně přeskočit a druhá vlastní kontrola jej stále vrátí jako chybějící. Brána pak může skončit 2. Je to podmíněný zdrojový příklad, nikoli v tomto běhu pozorované selhání prostředí.

`--no-deps` znamená, že tato instalace nedopočítává a nestahuje celý tranzitivní graf. Prázdný seznam následné kontroly potvrzuje pouze podmínky, které helper skutečně posuzuje. Až následující sběr a testy mohou odhalit další chybějící import; jejich existenci není možné odvozovat jen z tohoto popisu.

## Výstup programu a diagnostika

`main` očekává alespoň jednu cestu k requirements a zadané soubory načte za sebou; příprava mu předává `requirements.txt` i `requirements-serving.txt`. Bez cesty v argumentech nebo při zachyceném OSError čtení kteréhokoli souboru vrací 2. Při úspěšném čtení tiskne chybějící řádky na stdout, opakovaný řádek jen jednou, a vrací **0 i při neprázdném seznamu**. Varování mají stderr. UnicodeDecodeError nebo jiná nezachycená výjimka může mít vlastní procesní výsledek.

K2 poté spouští přesně deset pojmenovaných testovacích souborů; plná brána má vlastní sběr a celou sadu. Ani zelená K2, ani úspěšná kontrola závislostí není potvrzení nového nasazení. Přesný stav běhu a artefaktu patří do [evidence vydání](../zmeny/vydani.md).
