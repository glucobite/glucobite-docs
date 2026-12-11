# Nasazovací shell backendu a návrat předchozího kódu

[Reference](../README.md) · [Brána shody verze](brana-co-bezi.md) · [Vydání](../../zmeny/vydani.md)

**Vlastník oblasti:** vývoj / provozní nasazovací obal backendu.

Soubor `scripts/deploy.sh` je Bash skript, který řídí zálohu, aktualizaci checkoutu, kontrolu shody verze, sestavení a spuštění služby přes Docker Compose. Zvlášť upravuje oprávnění bind-mountů a vybraným stavovým souborům se pokouší vrátit předchozího vlastníka. Při neúspěchu následné kontroly živosti vrací předchozí kód. Nejde o úplnou obnovu databáze ani o doklad, že byl tento postup skutečně proveden.

Popis vychází z celého současného souboru o 193 řádcích, přečteného k 6. listopadu 2026, otisk `2b0e038fb92ec05d9276724a87f7c3bc1a4c42d4fc641a3a21c3b19c317dcdfd`. Současný soubor má dva vlastní helpery a hlavní shellový tok. Starší inventární snímek měl 160 řádků a jiný SHA; jeho lexikální rozsahy nejsou dnešními těly funkcí. Žádný shellový příkaz, Git, Docker, záloha, HTTP ani nasazení nebyly tímto čtením spuštěny.

## Vstupy a rozhraní

Skript nemá vlastní parser argumentů, interaktivní potvrzení ani přepínač dry-run. Na začátku sám nastavuje `DEPLOY_DIR` a z něj odvozené umístění `GB_ENV_FILE`. Konkrétní provozní kořen a cesta souboru s prostředím zůstaly neprůhledné; obsah souboru nebyl otevřen. Jejich přítomnost v programu není dokladem skutečného nastavení serveru.

| Rozhraní nebo proměnná | Vlastní použití |
|---|---|
| `DEPLOY_DIR` | Kořen pracovního checkoutu pro Git, zálohovací skript, kontrolní nástroj a Compose konfiguraci. |
| `GB_ENV_FILE` | Soubor předávaný výslovně přes `--env-file` při každém volání Compose. Úvodní test ověřuje `-f`, nikoli obsah nebo platnost proměnných. |
| `DATA_DIR`, `LOGS_DIR` | Odvozená umístění pro vytvoření adresářů a změny vlastnictví/oprávnění; skutečné adresáře nebyly čteny. |
| `PREV_COMMIT`, `NEW_COMMIT` | HEAD checkoutu před a po aktualizaci. Nejsou samy revizí skutečně běžícího obrazu ani deployment receipt. |
| `STATUS_OWNERS` | Dočasný textový záznam cesty a vlastníka vybraných stavových souborů. Jejich skutečná jména, obsah a vlastníci nebyli zjišťováni. |
| `APP_UID`, `APP_GID` | Odvozené z výstupu jednorázového kontejnerového příkazu, nikoli pevně doložená identita procesu. |

Volání `scripts/backup.sh`, `scripts/check-co-bezi.py`, Compose konfigurace `docker/docker-compose.yml` i vlastní implementace služby jsou delegované. Jejich těla nebyla součástí tohoto čtení. [Reference brány shody verze](brana-co-bezi.md) poskytuje existující kontext kontrolního nástroje; zde se nově potvrzuje pouze to, jak jej tento shell volá.

<a id="symbol-d6cc20c370aec6c4"></a>
## Výstupní helper: `log`

**Historická identita:** `SYMBOL-d6cc20c370aec6c4`, původ `symboly-ostatni.json#/589`, starý lexikální rozsah 7–95. **Současná vlastní funkce:** řádek 7. Starý rozsah nevymezuje tuto jednořádkovou funkci a přímá rovnost původního zachyceného těla s dnešní funkcí není doložena.

Helper používá jen první poziční argument `$1`. Přidá formátované datum a čas a vypíše řádek pomocí `echo`; další argumenty sám neskládá. Nemá vlastní kontrolu počtu argumentů, parser ani práci se samostatným logovým souborem. Konkrétní provozní výstup nevznikl a nebyl čten.

Výsledkem je standardní výstup a shellový status posledního `echo`; nejde o typovaný návratový objekt. Volání `date` a výpis jsou delegované systémovým příkazům. Tento helper nepotvrzuje pravdivost zprávy, kterou mu předá volající, ani provedení nasazení.

<a id="gb-compose"></a>
## Jednotné volání Compose: `gb_compose`

**Současné umístění:** řádek 16. V přesně omezeném inventárním dohledání stejného souboru nebylo pro tento helper nalezeno samostatné kanonické ID. Tato stránka mu přiděluje pouze místní dokumentační kotvu, nikoli nový inventární identifikátor nebo alias historického `log`.

Helper volá `docker compose` s výslovným `--env-file` z `GB_ENV_FILE` a s `-f` pro `docker/docker-compose.yml` pod nastaveným kořenem. Za tyto argumenty předá všechny své vlastní poziční argumenty prostřednictvím uvozovaného `$@`. Na rozdíl od `log` tedy zachovává celé předané rozhraní argumentů.

Nemá vlastní validaci podřízeného příkazu, retry nebo převod chyby. Vrací shellový status příkazu Compose. Jeho možné sestavovací, kontejnerové a souborové účinky určuje dodaný příkaz a nepřečtená konfigurace; zde žádný nenastal. Tentýž helper se používá pro sestavení, jednorázové zjištění UID/GID, spuštění i návrat kódu.

<a id="hlavni-tok"></a>
## Hlavní tok: záloha, aktualizace a kontrolní brána

1. Skript zapne `set -e`. Pokud `GB_ENV_FILE` není podle `-f` soubor, vypíše chybu a skončí explicitně `1`, ještě před vlastními příkazy Git, zálohou nebo aktualizací.
2. Z checkoutu přečte předchozí HEAD do `PREV_COMMIT`. Potom zavolá zálohovací skript. Jeho výsledek ani úplnost zálohy tato reference nezjišťuje.
3. Přejde do checkoutu, provede `git pull origin main` a přečte nový HEAD. Vlastní tok zde předem neověřuje čistotu pracovního stromu ani nepřevádí uložený HEAD na důkaz starého běžícího obrazu.
4. Dočasně vypne `-e` jen kolem kontroly `check-co-bezi.py` s `--repo` a `--jen backend`. Uloží návratový kód a znovu zapne `-e`. Každý nenulový kód znamená explicitní konec `1` před vlastním Compose build/up.
5. Při úspěchu brány následuje Compose `build --no-cache` pro službu `glucobite`.

Selhání brány nastává až po záloze a aktualizaci checkoutu. Tento shell v té větvi sám nevrací Git na předchozí commit. Zpráva o ponechání starých kontejnerů se vztahuje k pořadí vlastních dosud neprovedených build/up příkazů; neprokazuje skutečný stav kontejnerů ani vedlejší účinky delegované zálohy.

## Oprávnění datových adresářů a stavových souborů

Vytvoření datového a logového adresáře přes `mkdir -p` je ošetřeno pokračováním i při chybě. U existujících souborů v datovém umístění odpovídajících `*_status.json` a `*_failures.json` skript před rekurzivní změnou zachytí vlastníka pomocí formátu `%u:%g`. Nečte tímto vlastním příkazem jejich obsah. V této dokumentační práci se neprovedl ani tento souborový průchod.

UID a GID se snaží získat přes jednorázové Compose `run --rm --no-deps -T` s `--entrypoint sh` a příkazy `id -u` a `id -g` v dané službě. Zpracování odstraní CR, vezme poslední dva řádky a z nich první/poslední hodnotu. Následná vlastní kontrola odmítá nepovolené znaky a prázdnou stranu dvojice; nejde o úplné ověření, že jde o zamýšleného uživatele či skupinu. Neúspěch tohoto zjištění je tolerovaný a může vést k přeskočení oprav oprávnění.

Pokud obě hodnoty zůstanou neprázdné, následuje rekurzivní `chown` datového a logového umístění. Po neúspěchu se zkusí `sudo -n chown`; pokud selže také, vypíše se varování a tok pokračuje. Rekurzivní `chmod` přidává `u+rwX`, jeho selhání se ignoruje.

Pak se z uloženého textu po oddělovači `|` čtou cesta a původní vlastník. Prázdné hodnoty a neexistující soubory se přeskočí. U ostatních se zkusí vrácení vlastníka, opět s neinteraktivním sudo fallbackem. Po úspěšném `chown` se zkusí `chmod 644` a zvýší se `RESTORED`; chyba tohoto chmod se však ignoruje. Počítadlo tedy není důkazem, že byl u všech těchto souborů skutečně nastaven režim `644`.

Chyby vlastnictví nebo neplatné UID/GID nezakládají obecné zastavení nasazení. Tyto příkazy mohou mít částečné účinky ještě před pozdější chybou. Nejde o úplnou obnovu záloh, stavových dat nebo všech původních oprávnění.

## Spuštění a podmínka živosti

Po oprávněních následuje Compose `up -d` a čekání 15 sekund. Zdroj obsahuje pevný kontrolní cíl; jeho konkrétní provozní origin a port zůstaly neprůhledné. Programová cesta je `/api/health/live`.

Větev úspěchu závisí na pipeline `curl -fs` a `grep -q`, který hledá přesný textový fragment `"status":"ok"`. Vlastní shell neparsuje JSON ani neověřuje všechny položky readiness, storage nebo celou funkčnost aplikace. Nevytváří vlastní opakovací smyčku. Skript sám nezapíná `pipefail` ani `-u`; návraty pipeline a přerušení je nutné chápat v kontextu shellu, nikoli jako komplexní zdravotní protokol.

Při splnění této podmínky vypíše zdroj zprávu o úspěchu a dojde k závěrečnému výpisu. Tyto zprávy nejsou skutečný deployment proof v této dokumentační práci. Úspěch textové podmínky sám nedokládá oprávnění všech souborů, běžící revizi obrazu, schéma DB nebo bezpečnost služby.

## Návrat předchozího kódu a jeho meze

Pokud první kontrola živosti neuspěje, provádí se vlastní návratová větev:

1. Z rozdílu předchozího a nového commitu vybere změněná jména pod `backend/migrations/versions` a spočítá neprázdné řádky. Rozlišuje neprázdný seznam, prázdný seznam a selhání rozdílu. To je informace o cestách v kódu; nezjišťuje, které migrace skutečně proběhly ani stav databáze. Zdrojová věta při prázdném seznamu o nezměněném schématu se proto nepřebírá jako nezávisle doložený fakt.
2. Provede `git checkout` na `PREV_COMMIT`, znovu sestaví službu bez cache a spustí Compose `up -d`.
3. Po 10 sekundách zopakuje tutéž podmínku živosti a vypíše úspěch nebo neúspěch návratu.
4. V obou těchto výsledcích návratové větve následuje explicitní `exit 1`. Ani úspěšná druhá kontrola tedy neznamená úspěšný návratový kód původního pokusu. Závěrečný výpis hlavní úspěšné cesty se zde neprovede.

Vlastní aktivní návratová větev neprovádí obnovu DB, downgrade migrací nebo spuštění obnovovacího skriptu. Pouhá zmínka `restore.sh` ve zprávě není jeho volání. Checkout předchozího commitu také nedokládá návrat původní větve či odstranění účinků zálohy, změn oprávnění a jiných dřívějších kroků. Selhání některého příkazu pod `set -e` může ukončit tok dříve; automatický rollback zde není obecný handler pro všechny předchozí chyby.

## Původ a rozsah dokladu

Historické `SYMBOL-d6cc20c370aec6c4` zůstává inventárním odkazem na starý lexikální záznam. Celý současný soubor i oba vlastní helpery jsou zde popsány novým čtením; nezakládá se tím rovnost starého těla, nová kanonická identita `gb_compose`, funkční odpočet inventáře ani převzetí jiných nasazovacích cest. Vnější současní volající nebyli nově zjišťováni a při načtení přes `source` tento soubor nemá ochranný main guard: vlastní horní tok by se také vykonal.

Dvacet jedna ručně odvozených hraničních situací má stav `NOT_EXECUTED`. Operativní cesty, tajemství, skutečné env hodnoty, UID/GID, souborové obsahy a původní logy nebyly otevřeny ani použity. Potřebné softwarové příkazy, formáty a konstanty byly klasifikovány jednotlivě. Komentáře nebyly použity jako důkaz aktivního provádění; deklarované zprávy se odlišují od skutečných příkazů a jejich výsledků. Tato reference je čtený kontrakt, nikoli provedený build, nasazení, kontrola endpointu nebo obnova.
