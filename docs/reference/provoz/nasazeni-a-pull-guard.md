# Ochrana odesílacího přenosu rsync

[Reference](../README.md) · [Nasazení a společná SSH vrstva](deploy-ssh.md)

**Vlastník oblasti:** vývoj a správa serverového přenosu. **Dokumentovaný stav:** 6. listopadu 2026. **Ověření:** úplné ruční čtení současného zdroje, `SOURCE_ONLY / NOT_EXECUTED`; bez běhu shellu, SSH, rsync, přístupu k provozním souborům nebo ověření nasazení.

Skript `scripts/server/gb-pull-guard.sh` kontroluje požadavek na odesílací přenos přes rsync. Po vstupních kontrolách buď předá práci programu `rrsync`, nebo sestaví omezenou větev nad systémovým rsync. Jeho vlastní spustitelný tok nevolá Git ani nasazovací příkaz. To, zda a kde jej skutečný server používá jako vynucený SSH příkaz, zde není ověřeno.

| Zdrojový snímek | Úplný rozsah | SHA-256 |
|---|---|---|
| `scripts/server/gb-pull-guard.sh` | 267 řádků, 16 293 bajtů | `36e8b9cbfbd7e3eba993d7962ebf08a329f066efd5062a2a6d4e75442e8f0ac5` |

Dvě existující identity níže označují vlastní shellové funkce. Hlavní tok je kontext souboru, nemá nově přidělené kanonické ID. Historický inventář uváděl u `log` rozsah 125–138 a u `deny` 133–268; současné úplné funkce mají přesné meze níže. Starý celosouborový otisk se od současného liší, takže nejde o doklad shodného historického těla nebo novou platnost starých testů.

## Rozhraní a životní cyklus souboru

Vlastní řídicí tok začíná na řádku 106 a končí návratem na řádku 263. Skript nejprve zapne `nounset` a `pipefail`; sám v tomto nastavení nezapíná `errexit`. Je-li konfigurační soubor čitelný, provede jej operátorem `.` ještě před přiřazením dalších výchozích hodnot a před kontrolami přenosu. Nejde o pouhé načtení dat. Obsah konfigurace nebyl čten: může změnit proměnné, volby shellu, provést další účinky nebo proces ukončit.

| Vstup nebo návaznost | Místní význam |
|---|---|
| `PULL_GUARD_CONF` | Volba konfiguračního souboru; konkrétní provozní výchozí cesta se zde nezveřejňuje. |
| `PULL_GUARD_ROOT` | Kořen přenosu; před pokračováním musí být adresářem. |
| `PULL_GUARD_LOG` | Cíl nepovinného doplňování diagnostiky. |
| `PULL_GUARD_RECEIPT` | Cíl potvrzení po úspěšném přenosu. |
| `PULL_GUARD_RRSYNC` | Prázdná hodnota spouští hledání pomocného programu; sentinel `none` následně vynutí větev bez něj. |
| `SSH_ORIGINAL_COMMAND` | Text požadavku; musí být neprázdný a projít níže uvedenými kontrolami. |
| `SSH_CONNECTION` | Zdroj označení protistrany pro diagnostiku a potvrzení; vybere se první pole oddělené mezerou. Prázdný výsledek nahrazuje štítek `neznámý`. |

Shellové vstupy jsou texty; pole argumentů vzniká až v záložní větvi. Konkrétní hosty, účty, cesty a obsah konfigurace, logů či potvrzení nejsou součástí této reference. `date`, `cut`, rsync i `rrsync` jsou vnější spolupracovníci. Jejich implementace a provozní stav nejsou tímto čtením ověřeny.

### Vstupní rozhodnutí a dvě větve přenosu

1. Chybějící původní příkaz odmítne přes `deny`. Text musí začínat `rsync` a mezerou a obsahovat podřetězce `--server` i `--sender`. Jde o textové kontroly, nikoli úplný parser argumentů; samy neprokazují přesnou syntaxi každého povoleného požadavku.
2. Kořen přenosu musí existovat jako adresář. Je-li volba `rrsync` prázdná, hledá se první spustitelný kandidát ze čtyř pevných míst. Teprve potom hodnota `none` vymaže volbu. Neprázdná nakonfigurovaná cesta se v této větvi znovu netestuje pomocí `-x`.
3. Při vybraném `rrsync` se nastaví štítek `rrsync` a program se zavolá s `-ro` a kořenem přenosu. Jeho ukončovací kód se uloží. Přítomnost přepínače sama není nezávislým potvrzením bezpečnosti jeho implementace.
4. Bez vybraného pomocníka se použije štítek `builtin`. Kolem `read -r -a` se vypne a znovu zapne rozvíjení názvů souborů. Dělení se řídí právě platnou hodnotou `IFS`, kterou tento příkaz sám nenastavuje; uvozovky v původním textu se nevyhodnocují jako nový shellový příkaz. Skript nepoužívá `eval`. Následné `set +f` neobnovuje případný dřívější stav této volby.
5. V záložním poli se odmítají níže uvedené vzory, každý argument obsahující `..` a absolutní argument, který předtím neprošel větví pro přepínač. Ostatní přepínače a relativní argumenty tímto filtrem projdou. Po úspěšném `cd` do kořene se systémovému rsync předají prvky pole za prvním slovem. Neúspěšné `cd` odmítne přes `deny`.

Odmítané vzory jsou `--remove-*`, `--delete*`, `--daemon`, `--files-from*`, `--copy-links`, `--copy-unsafe-links`, `--copy-dirlinks`, `--keep-dirlinks`, `--rsh*`, `--log-file*` a `--sender=*`. Kontrola `..` je podřetězcová a může odmítnout i jinak neškodný název. Změna pracovního adresáře není `chroot`; tento seznam ani čtení zdroje nedokládají úplné pokrytí všech voleb, symbolických odkazů či oprávnění. Nelze z něj odvodit prokázanou izolaci přenosu.

### Výsledek, potvrzení a částečná selhání

Doba se počítá rozdílem dvou hodnot `date +%s`, tedy podle nástěnných hodin, nikoli monotónního časovače. Po dokončení přenosu se uchová jeho kód `RC`. Při nule skript nejprve zapíše diagnostiku úspěchu. Potvrzení přepíše pouze tehdy, pokud test `-w` vyhodnotí jeho cíl jako zapisovatelný; chybějící obyčejný soubor tímto testem zpravidla neprojde a tato větev jej sama nezakládá.

Formát potvrzení obsahuje klíče `finished_at`, `mode`, `peer`, `root`, `guard`, `rsync_exit` a `duration_seconds`. Čas používá `date -u` a formát `%Y-%m-%dT%H:%M:%SZ`, režim je `pull`, kód přenosu je v úspěšné větvi nula. Textové hodnoty se vkládají přímo přes `printf`; samostatné JSON escapování není v tomto toku implementováno. Pro libovolné konfigurované texty proto nelze slíbit platný JSON.

Zápis jde přímo do cíle. Není zde atomické přejmenování, `fsync`, následné čtení ani zámek. Selhání může zanechat částečně přepsaný soubor; příslušná chyba se pouze předá loggeru. Úspěšný přenos tak může skončit nulou i bez nového úplného potvrzení. Při nenulovém kódu přenosu se zapíše diagnostika neúspěchu a starší potvrzení se nemaže. Samotná existence souboru proto nedokládá čerstvý úspěch.

Normální konec vrací `RC`; předčasné odmítnutí přes `deny` končí jedničkou. Vnější konfigurační kód nebo jinak změněné volby shellu mohou tok přerušit dříve. Stdout přenosového programu tento obal nepřesměrovává do vlastní evidence. Nevrací datový objekt ani potvrzení o nasazení aplikace.

<a id="symbol-55f4b8ebec9f98cc"></a>
## `log` — diagnostika bez potvrzení trvalého zápisu

**ID:** `SYMBOL-55f4b8ebec9f98cc` · **Současné umístění:** `scripts/server/gb-pull-guard.sh:125–132` · **Rozhraní:** shellová funkce `log`, první poziční textový argument a proměnná `LOG`.

Z prvního argumentu a místního času ve formátu `%Y-%m-%d %H:%M:%S` sestaví řádek. Pokud je cíl `LOG` zapisovatelný, pokusí se řádek připojit; neúspěch tohoto pokusu potlačí pomocí `|| true`. Řádek dále vypíše na stderr a explicitně vrátí nulu. Návrat tedy nepotvrzuje, že se log skutečně uložil. Chybějící první argument nemá vlastní výchozí hodnotu a při aktivním `nounset` není bezpečným prázdným vstupem. Pokud konfigurace zapne další ukončovací pravidla shellu, může se lišit i dosažení závěrečného návratu.

Volá jej `deny` a větve dokončení přenosu nebo problému s potvrzením. Funkce neprovádí redakci vstupního textu: diagnostika z volajících může obsahovat provozní údaje včetně textu požadavku a spojení. Z této reference proto nelze odvodit anonymitu skutečných logů. Logy zde nebyly otevřeny.

<a id="symbol-099edcdd46493c14"></a>
## `deny` — ukončení odmítnutého požadavku

**ID:** `SYMBOL-099edcdd46493c14` · **Současné umístění:** `scripts/server/gb-pull-guard.sh:134–138` · **Rozhraní:** shellová funkce `deny`, první poziční argument s důvodem odmítnutí.

Předá loggeru důvod i kontext spojení a původního příkazu, vypíše obecnou odmítací zprávu na stderr a ukončí celý proces kódem jedna. Nevrací boolean pro další rozhodování. Nepřidává vlastní zachytávání chyb loggeru ani vnějších příkazů; platí okolní nastavení shellu. Za aktivního `nounset` mohou chybějící `$1` nebo přímá expanze `${SSH_CONNECTION%% *}` bez nastavené proměnné přerušit sestavení argumentu pro `log` ještě před těmito výpisy a explicitním `exit 1`; odvozená hodnota `PEER` tuto přímou expanzi nechrání.

Používají ji kontroly chybějícího nebo nevyhovujícího příkazu, kořene a argumentů záložní větve včetně neúspěšné změny adresáře. Odmítnutí před přenosem nevytváří běžné úspěšné potvrzení a neodstraňuje starší log ani potvrzení. Nejde o transakční rollback jiných účinků, například již provedené konfigurace.

## Ruční větvové příklady a meze ověření

Následující očekávání jsou odvozena čtením a mají stav **NOT_EXECUTED**: chybějící příkaz vede k odmítnutí; sentinel `none` volí záložní větev; argument obsahující `..` je odmítnut; neúspěšný přenos vrací svůj kód bez smazání starého potvrzení; úspěšný přenos s nezapisovatelným potvrzením nemusí vytvořit nový doklad; potlačená chyba připojení logu není dokladem trvalého zápisu. Nejde o nové testové výsledky.

Rozsah zahrnuje celý současný soubor a obě vlastní funkce, nikoli těla konfigurace, `rrsync`, rsync, SSH či systémových nástrojů. Přijetí této reference není povolením spouštět příkazy, důkazem aktuálního nasazení ani ověřením bezpečnosti, úplnosti záloh nebo obnovy. Souvisící nasazovací reference výše má vlastní oddělené zdrojové a provozní doklady.
