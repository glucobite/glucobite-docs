# Oprava vlastníka a režimu datových složek — reference

[Reference](../README.md) · [Nasazovací shell backendu](nasazovaci-shell-backendu.md)

**Vlastník oblasti:** vývoj a správa datových složek backendu. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** celé současné zdrojové tělo přečteno ručně, `SOURCE_ONLY / NOT_EXECUTED`. Shell, sudo, změny vlastníka či režimu a kontroly skutečného disku zde nebyly provedeny.

`scripts/fix-prava-data.sh` se pokouší sjednotit vlastníka dvou datových stromů a přidat vlastníkovi přístup. Před změnou si do paměti zapamatuje vlastníky vybraných stavových souborů; po úspěšné rekurzivní změně je zkusí obnovit. Tato obnova není transakcí ani úplným návratem původních oprávnění. Selhání části kroků se záměrně potlačuje a některá ukončení obnovu přeskočí.

| Zdrojový snímek | Úplný rozsah | SHA-256 |
|---|---|---|
| `scripts/fix-prava-data.sh` | 89 řádků, 4 050 bajtů | `030f4c6153034c43172468669711c53d34dbc6513c49a98c024d8fa1d011507d` |

Existuje jediná původní identita `SYMBOL-07fdd3bc67bfeaec`. Její historická lexikální evidence uvádí `_sudo` na řádcích 40–90; současný úplný helper je na 41–45. Historická horní mez přesahuje uložených 89 řádků a zůstává výslovně historická. Shodný celosouborový descriptor není důkazem původního zachycení tohoto těla. Hlavní tok níže je nekanonický kontext souboru; nový modulový nebo funkční identifikátor se nevytváří.

## Rozhraní souboru a předpoklady

Hlavní řízení zahrnuje řádky 33–89 včetně deklarace pomocníka. Zapíná `set -euo pipefail`. Neošetřená chyba, neplatná expanze nebo selhání pomocného příkazu proto může tok přerušit; explicitně chráněné větve s `if`, `&&` a `|| true` mají vlastní chování popsané níže. Skript nemá obecný handler pro návrat předchozího stavu.

| Vstup nebo odvozená hodnota | Místní význam |
|---|---|
| `GB_KOREN` | Neprázdné nastavení určí kořen. Jinak se pomocí `BASH_SOURCE[0]`, `dirname`, přechodu do nadřazené složky a `pwd` kořen odvodí z umístění skriptu. Skutečná provozní cesta se zde nezveřejňuje. |
| `GB_APP_UID`, `GB_APP_GID` | Neprázdné nastavení určí cílového vlastníka a skupinu. Výchozí identity zůstávají neprůhledné; jejich existence a oprávnění na konkrétním systému nebyly ověřeny. |
| `DATA_DIR`, `LOGS_DIR` | Dvě cesty sestavené z kořene a relativních softwarových složek `data` a `logs`. Skutečný obsah nebo oprávnění těchto cest nebyly čteny. |
| Externí nástroje | Používá `mkdir`, `stat`, `chown`, `chmod`, `ls` a případně `sudo`; jejich dostupnost a implementace nejsou tímto source čtením ověřeny. |

Použitý operátor `:-` vybírá výchozí větev také pro prázdné nastavení. Vlastní hlavní tok neobsahuje parser argumentů příkazové řádky. Žádná skutečná hodnota prostředí, UID/GID, přístupový klíč, datový soubor ani log nebyly kvůli této referenci otevřeny.

<a id="symbol-07fdd3bc67bfeaec"></a>
## `_sudo` — přímý pokus a případné neinteraktivní opakování

**ID:** `SYMBOL-07fdd3bc67bfeaec` · **Současné umístění:** `scripts/fix-prava-data.sh:41–45` · **Rozhraní:** `_sudo` dostává příkaz a jeho argumenty jako shellové poziční parametry.

Nejprve vykoná předané `"$@"` přímo a potlačí stderr. Při úspěchu vrátí `0`. Při neúspěchu ověří dostupnost jména `sudo` přes `command -v` a zkusí stejný vektor argumentů pomocí `sudo -n`, opět s potlačeným stderr. Úspěch vrátí `0`; pokud žádná větev neuspěje, explicitně vrátí `1`. `-n` je neinteraktivní pokus, nikoli potvrzení dostupného oprávnění.

Uvozované předání zachovává hranice argumentů. Helper nevaliduje přítomnost příkazu ani neomezuje jeho druh; jeho vlastní volající zde předávají pevné operace nad složkami a soubory. Stdout předaného příkazu nepotlačuje. Původní diagnostika stderr se při těchto pokusech může ztratit.

První neúspěšný příkaz může mít částečné účinky. Druhý pokus stejné operace je opakováním nad již změněným stavem, ne rollbackem. Vlastní návratový kód nerozlišuje chybějící sudo, zamítnuté oprávnění ani jinou příčinu chyby. Helper volají vytvoření složek, rekurzivní změny a obnovovací operace hlavního toku.

## Hlavní tok a skutečné hranice obnovy

### 1. Vytvoření složek · řádek 47

První `mkdir -p` se pokusí založit obě cesty přímo. Když selže, následuje `_sudo mkdir -p`: helper znovu zkusí přímý příkaz a teprve potom případně sudo. Selhání celé této větve koncové `|| true` potlačí. Pokračování tedy samo nepotvrzuje existenci obou složek a opakované pokusy mohou zanechat částečně vytvořený strom.

### 2. Zachycení vybraných vlastníků · řádky 50–55

Ve složce `DATA_DIR` se projdou pouze přímé vzory `*_status.json` a `*_failures.json`. Položka musí projít testem `-f`; neodpovídající glob nebo jiná položka se přeskočí. Nejde o rekurzivní inventuru všech stavových souborů.

Pro každý vybraný soubor se do proměnné `ZAPAMATOVANO` připojí řádek s cestou, oddělovačem `|` a výstupem `stat -c %u:%g`. Formát znamená číselného vlastníka a skupinu. Při selhání `stat` připojí prázdné pole vlastníka. Obnovovací smyčka pak tento řádek přeskočí a nezvýší `SELHALO`. Nezachycuje se původní režim souboru ani úplná přístupová metadata.

Jde o obyčejný víceřádkový text v paměti shellu, bez atomického snímku nebo zámku. Cesta obsahující oddělovač či nový řádek nemá vlastní escapování a může rozbít pozdější čtení záznamu. Skutečné cesty ani výstupy `stat` zde nevznikly.

### 3. Rekurzivní vlastník a přístup · řádky 58–65

Skript přes `_sudo` požádá o `chown -R` s cílovým vlastníkem a skupinou pro oba stromy. Pokud helper vrátí neúspěch, vypíše vysvětlení a skončí kódem `3`; obnovovací smyčka se neprovede. Rekurzivní operace přitom již mohla část stromu změnit.

Při úspěchu se přes helper zkusí `chmod -R u+rwX`. Jde o přidání čtení a zápisu vlastníkovi a podmíněného spouštění/průchodu; velké `X` se uplatní na adresáře a již spustitelné soubory. Tento operátor sám neodstraňuje přístup skupiny nebo ostatních. Jeho neúspěch se potlačí přes `|| true`, takže následná úspěchová zpráva není ověřením dokončeného nastavení režimů.

### 4. Obnova uložených vlastníků · řádky 69–85

Here-document předá paměťový seznam do smyčky `while IFS='|' read -r sf sown`. Smyčka není na konci pipeline; její čítače zůstávají k dispozici závěrečnému rozhodnutí. Prázdná cesta, prázdný vlastník a soubor, který již neprojde `-f`, se přeskočí bez přírůstku počtu selhání.

Pro zbývající položku se přes `_sudo chown` zkusí uložený vlastník. Při úspěchu následuje požadavek `chmod 644`, jehož chyba se potlačí, a zvýší se `VRACENO`. Standardní režim `644` žádá čtení a zápis vlastníka, čtení skupiny a ostatních, bez spouštěcích bitů. Nejde o vrácení původního režimu, který se ani nezachytil. `VRACENO` proto počítá úspěšné obnovovací operace vlastníka, nikoli úplně ověřená oprávnění.

Při neúspěšném obnovovacím `chown` se zvýší `SELHALO`, vypíše diagnostika a smyčka pokračuje další položkou. Neprobíhá kontrolní čtení, které by potvrdilo výsledný vlastnický pár nebo režim všech souborů. Dosavadní změny se nevracejí.

### 5. Závěr · řádky 86–89

Vypíše souhrn a zkusí `ls -ld` obou cílových složek; chyba tohoto výpisu je potlačena. Nenulové `SELHALO` vede k výstupu `4`, jinak k explicitnímu výstupu `0`. Úspěšný konec tedy neověřuje potlačená selhání `mkdir` nebo `chmod`, obnovu vlastníků u záznamů s nezachyceným nebo prázdným vlastníkem ani položky přeskočené obnovovací smyčkou.

| Výsledek podle vlastního řízení | Význam |
|---|---|
| `3` | Rekurzivní změna vlastníka neuspěla; obnova uložených položek se přeskočí. Částečné změny mohou zůstat. |
| `4` | Alespoň jedna provedená obnovovací změna vlastníka neuspěla. Ostatní kroky mohly být provedeny. |
| `0` | Tok došel na konec bez zaznamenané obnovovací chyby vlastníka; potlačené chyby a přeskočené položky tím nejsou ověřeny. |
| Jiné předčasné ukončení | Neošetřená chyba při aktivních volbách shellu může přerušit tok před závěrečným kódem. |

## Účinky, souběh a ověření

Vlastní operace mění souborová metadata a mohou vytvářet složky; obsah datových souborů přímo nepřepisují. Neexistuje zde vlastní `trap`, záloha původních oprávnění, transakce ani garantovaný úklid při přerušení. Mezi zachycením a obnovou se stav může změnit. Symbolické odkazy a ACL nejsou samostatně validovány a jejich skutečné chování závisí také na externích nástrojích a systému.

Ručně odvozené větve zahrnují přímý úspěch, opakování přes sudo, potlačené vytvoření složek, prázdný záznam vlastníka při chybě `stat`, rekurzivní částečné selhání, chybu obnovy, zmizelý soubor a potlačenou chybu režimu. Všechny mají stav **NOT_EXECUTED**. Nejde o měření aktuálních oprávnění nebo schválení zásahu na skutečných datech.

Doložen je kontrakt celého současného souboru a jeho jediné vlastní funkce. Skutečné použití v nasazení, účty, data, stav disku a implementace externích nástrojů zůstávají mimo tento rozsah. Odkazovaná nasazovací reference má vlastní oddělené doklady.
