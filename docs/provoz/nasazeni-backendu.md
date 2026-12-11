# Nasazení backendu z PowerShellu

[Migrace 0031–0035](../technika/migrace-indexu-alertu-a-snimku-0031-0035.md) přidávají dva indexy, čtyři pole a dvě tabulky. Pouze 0031 má vlastní IF EXISTS guard; downgrade 0032–0035 maže stavové sloupce nebo celé tabulky a neobnovuje jejich data.

[Migrace potravin, korekčních polí a vazeb 0026–0030](../technika/migrace-potravin-korekcnich-poli-a-vazeb-0026-0030.md) obsahují požadavek na pg_trgm a jednorázový UPDATE celé tabulky protokolů. Částečné IF NOT EXISTS není guard celého upgrade. Downgrade může ztratit cache, osobní korekční hodnoty nebo vazby; návrat obrazu je neobnovuje.

[Migrace sacharidů, Oura, profilu a tlaku 0021–0025](../technika/migrace-sacharidu-oura-profilu-a-tlaku-0021-0025.md) mohou při downgrade odstranit ruční údaje, pověření, měření i sdílené preference. Návrat obrazu je neobnoví; samotné vytvoření tabulek neprokazuje úspěšný OAuth, synchronizaci nebo klinický výsledek.

Původní tabulky Garmin/Health Connect a uložené IOB vysvětluje [schema řetězce 0006–0010](../technika/migrace-wearables-a-iob-0006-0010.md). Tento zdrojový dodatek nedokládá nové nasazení a downgrade neobnovuje smazané řádky.

[Migrace výsledků a profilu 0011–0015](../technika/migrace-reakci-jidel-reportu-lecby-a-profilu-0011-0015.md) vysvětlují původ šesti tabulek. Downgrade je může odstranit i s ruční léčbou, potvrzeními nebo profilem; návrat obrazu není obnova těchto dat. Tento zdrojový popis není nový důkaz aplikované migrace.

[Migrace typů inzulinu a protokolů 0016–0020](../technika/migrace-typu-inzulinu-a-navrhu-0016-0020.md) nepřenášejí původní profilovou volbu do mapy per a nespouštějí komentářový backfill dávek. Strukturální downgrade neobnoví ztracené typy ani protokoly; jejich existence ve zdrojích není nový důkaz aplikování na instanci.

[Provozní příručka](README.md) · [Instalace](../instalace/README.md) · [Zálohy](zalohy.md) · [Kontrola zdraví](kontrola-zdravi.md) · [Reference funkcí](../reference/provoz/deploy-ssh.md) · [Doložené vydání](../zmeny/vydani.md)

Tento postup popisuje `scripts/deploy-backend.ps1` a společnou vrstvu `_ssh-common.ps1` v rozsahu dříve doložených revizí. Novější provozní pozorování run5/run6 je uvedeno níže; samo neobnovuje významovou kontrolu všech funkcí dnešního skriptu. Je určen správci existující vlastní instance. **Úplné skutečné nasazení v rámci tvorby dokumentace provedeno nebylo.** Skript mění Git, serverové soubory, kontejnery a podle startu také schéma. Úspěch se odlišuje od správného výsledku všech funkcí telefonu a hodinek.

Před prvním založením sestavy použijte [první serverový průchod](../instalace/prvni-server.md). Tento aktualizační obal počítá s již připravenou instancí a jeho předběžná brána i aplikační záloha mají další provozní závislosti.

[Migrace jídel a auditních polí bolusu 0095–0100](../technika/migrace-jidla-a-bolusu-0095-0100.md) připravují volitelná pole. Rollback ztrácí snímky, klasifikaci i zálohu kroku; návrat image je neobnoví.

[Konkrétní migrace wearables a reportů 0077–0085](../technika/migrace-wearables-a-reportu.md) rozlišují změnu schématu, následné aplikační zápisy a nevratné ztráty při downgrade. Návrat image nevrací smazané párovací kódy, záměry nebo exportní volby.

## Poslední doložený stav nasazení

Poslední doložený backend je podle projektové evidence **1.56.0**, revize `1dae80729`, schéma **0109** bez migrace, nasazený **18. 11. 2026 v 09:33** (14,8 min, „sada zelena“, otisk `55DDA507`; podle changelogu brána 7 829 testů, 10 přeskočeno, 0 selhání). Před ním projekt nasadil **1.55.3** (revize `035b7b1a9`, 17. 11. 2026 ve 20:32) a **1.55.2** (revize `30149fb0c`, 16. 11. 2026 ve 20:10), oba se schématem 0109. Backend **1.55.1**, revize `d240ba394`, schéma **0109** bez migrace, byl nasazený **12. 11. 2026 v 07:31** (14,2 min, „sada zelena“, otisk `491D8F7F`). První pokus téhož dne v 06:27 z `069fd592f` zastavila plná brána G5: podle changelogu 7 z 7 805 testů selhalo, protože testy výchozího stavu darování četly skutečné proměnné `DONATION_*` serverového kontejneru. Brána běží před zálohou i buildem, takže se podle projektu na serveru nic nezměnilo; oprava byla jen v testech ([plná brána](plna-brana.md), [časová osa](../zmeny/vydani.md#nasazeni-syai-hc-20261112)). Předchozí **1.55.0**, revize `ca77f873d`, byl nasazený **10. 11. 2026 ve 20:21** (15,4 min, „sada zelena“) a znovu **11. 11. v 06:37**; changelog uvádí nasazení 11. 11. ([časová osa](../zmeny/vydani.md#nasazeni-run9-20261111)). Starší run6 backend **1.54.0**, revize `860ed516`, měl start **4. listopadu 07:10:40 SEČ**, podle projektu bez nové migrace a se schématem **0107 (head)**. G5 prošla **7 624 / 0 / 9** za 741 s, ale následující kontrola logu skončila **exit 1 „V logu je Traceback“**. Nový kontejner již běžel. Projekt připsal stopu známé hlášce passlib×bcrypt a zaznamenal výslovné pokračování schválené majitelem; teprve samostatné A3b a A4 uvádějí schéma a **29 OK / 0 problém / 0 nevím / 0 varování**. Evidenční řádek byl doplněn ručně s poznámkou RUCNE. Tento dílčí postup není bezchybný exit 0 původního skriptu ani obecné povolení ignorovat chyby. Předchozí 1.53.0 na `d42c5659` je doložené od 1. listopadu 08:13, G5 **7 498 / 0 / 9**; run5 už není pouze v repozitáři. [Kanonická časová osa](../zmeny/vydani.md#run6-nasazeni) odlišuje bránu, start, STOP, pozdější kontroly, dohled a instalaci telefonu. Dokumentátor žádnou z těchto operací neprovedl.

## Co je potřeba připravit

Spouští se z kořene vlastní kopie projektu. Zdroj požaduje PowerShell alespoň 5.1; nové izolované ověření proběhlo v PowerShellu 7 a samo nepotvrzuje všechny rozdíly verze 5.1. Potřebujete Git, dostupný příkaz ssh a oprávnění ke své instanci. Cíl lze předat parametrem Server, ale serverová struktura a služba jsou ve skriptu pevné: složka GlucoBite na serveru autora a Compose služba `glucobite`. Nejde o obecný instalátor do libovolného adresáře.

Předem musí odpovídat verze v build_info, nadpis changelogu a tabulka běžícího backendu. Migrace se hledají v `backend/migrations/versions`; místní kontrola vybírá poslední název `0*.py`, není obecným řešením více Alembic větví. Vzdálený postup používá existující serverovou konfiguraci. Společná SSH vrstva nevyžaduje její obsah jako vstup a dokumentace skutečné hodnoty nečte.

Příkaz v příkladu obsahuje nefunkční zástupný server. Správce musí použít svoji existující instanci a odpovídající přístup; příklad nebyl vykonán:

```powershell
.\scripts\deploy-backend.ps1 -Server 'spravce@server.example.invalid'
```

## Postup a očekávaný výsledek

1. Zkontrolujte konkrétní verzi, změny backendu/dockeru, související migraci a dostupnou vlastní zálohu. Nalezený soubor nebo uvedené číslo není dokladem nasazení. [Evidence vydání](../zmeny/vydani.md) odděluje zdroj, build a skutečné datované hlášení.
2. Připravte commit a push, nebo zvolte větev `-Push -Message 'Popis vlastnich zmen'`. Tato větev provádí `git add -A -- . :!docs/dokumentace-v1`; dokumentaci vyjímá z tohoto přidávání. Commit však používá celý již připravený index, takže je nutné zvlášť ověřit i obsah připravený před spuštěním. Názvy i obsah před tím musí správce zkontrolovat. Prázdná zpráva při dotazu ruší postup.
3. Spusťte skript s vlastním cílem. Místní G1/G2 ověří verzi/changelog a migraci; G3 rozdělí změny. `docs/changelog/` a celá `docs/dokumentace-v1/` se v úvodní G3 pouze oznámí, ostatní změny mohou zastavit. Nejde o výjimku pro celý adresář docs.
4. Sledujte G4: předchozí řádek stejné verze musí mít stejný známý krátký otisk backend/docker. Chybějící otisk znamená nevíme. Vědomý jiný obsah pod stejnou verzí má vlastní přepínač a poznámku v dokladu; běžné Force toto rozhodnutí neobchází.
5. Po připojení proběhne jediný připravený vzdálený postup. Vlastní vstup hesla případně obsluhuje SSH klient. Base64 přenáší text šablony; samo nepředstavuje šifrování. ConnectTimeout je limit navazování spojení, nikoli časový limit celého buildu.
6. Po vzdálené části čtěte zvlášť výsledek plné sady, schéma, `/api/health/live`, `/api/health` a G7 souhlasy. Dílčí zelený řádek není závěrečné HOTOVO. Ověřte také skutečné uložení řádku evidence; při neúspěchu jej skript jen vypíše pro ruční uchování.
7. Podle konečného stavu proveďte odpovídající kontrolu vlastní instance. Nový backend může už běžet i při nenulovém výsledku následného ověření. Dohled, APK a widget jsou samostatné následné kroky, které tento skript pouze připomene. [Kontrola zdraví](kontrola-zdravi.md) a [dohled](../dohled/README.md) vysvětlují rozsah jejich údajů.

## Shoda místního a serverového commitu

Před připojením skript přečte celý místní hash commitu a vyžaduje přesně 40 hexadecimálních znaků. Nečitelný nebo neplatný výsledek nasazení zastaví ještě před SSH, a to i s `Force`. Po serverovém `git pull` porovná celý serverový hash s celým místním hashem; nesoulad ukončí vzdálený postup kódem 90 před novým buildem. Do té chvíle už ale mohly proběhnout přípravné změny serverového repozitáře a pull.

Krátké hashe slouží výpisu a evidenci; různá délka jejich zobrazení na dvou strojích sama neznamená jiný commit. `Force` vyprázdní očekávaný hash a vzdálené porovnání tím přeskočí. Kontrola shody commitu také nenahrazuje kontrolu místních změn, sestaveného obrazu, databázového schématu ani zdravotního stavu služby. G4 má nadále vlastní otisk obsahu backend/docker a vlastní pravidla.

Tato aktualizace návodu byla 29. října 2026 ověřena statickým čtením obou nasazovacích skriptů a nového testového souboru. Test ani nasazovací skript se v dokumentační práci nespouštěly.

## Co se děje na serveru

```mermaid
flowchart TD
    PC["Místní G1/G2/G3, případný push, G4"] --> SSH["Jedno SSH / připravený Bash text"]
    SSH --> GIT["Úprava indexu a vybraných skriptů, git pull, kontrola commitu"]
    GIT --> G0["G0 tabulka běžící verze"]
    G0 --> G5["G5 plná testovací brána"]
    G5 --> BACKUP["Záloha před nasazením"]
    BACKUP --> PREP["Vendor assets, práva dat a potvrzenek"]
    PREP --> BUILD["Docker build / up / start a migrace"]
    BUILD --> OBS["Log, schéma, live, health, G7 souhlasy"]
    OBS --> EVID["Místní evidence a konečný kód"]
```

Vzdálená šablona začne `set -e`, přejde do pevného repa, provede reset indexu a checkout vybraných skriptových cest, pak pull. Od RUN9-UMASK nastaví před pullem `umask 022`, po pullu přidá právo čtení pro ostatní jen sledovaným běžným souborům (`git ls-files`, bez symlinků; nesledovaných souborů jako `.env`, klíčů, záloh a `data/` se nedotkne) a hned vrátí `umask 077`, aby záloha před nasazením vznikla jen pro vlastníka. G0 měří tabulku běžící verze; G5 se spouští před zálohou a buildem. Při červené sadě nový build/start ještě neproběhl, ale Git a příprava testů už mohly serverové soubory změnit. Formulaci „na serveru se nic nezměnilo“ proto nelze chápat doslova pro celý disk a stav repa.

G5 odpojuje stdin dítěte pomocí `/dev/null`, aby další proces nespotřeboval zbytek přenášeného skriptu. Kód 1 sady se překládá na vzdálený 91, obsazený zámek 4 na 95 a jiný nenulový výsledek na 93. [Samostatná brána](plna-brana.md) vysvětluje potvrzenky a jejich omezení. Nulový kód může využít dřívější potvrzenku téhož commitu; není to vždy nový plný běh testů.

Bez přeskočení se záloha provede před vendor assets a buildem; explicitní selhání zálohy končí 71. Oprava vlastnictví se deleguje na společný skript a potvrzenky/deníky mají vlastní pravidla. Nezapisovatelná potvrzenka může znamenat chybějící důkaz běžící úlohy, nikoli nutně neprovedenou zálohu. Nasazení pokračuje při některých těchto varováních. [Zálohy a potvrzenky](zalohy.md) mají vlastní výklad.

Compose používá env soubor v kořeni serverového repozitáře: `docker/docker-compose.yml` odkazuje na `../.env`. Příkazy spuštěné z `docker/` musejí jednoznačně odkazovat na tento zdroj; samotná kontrola souboru nepotvrzuje hodnoty načtené novým kontejnerem. Po build/up skript čeká 30 sekund a čte označené výstupy. Live má nejvýše šest pokusů s jednotlivým curl limitem 10 sekund a čekáním 5 sekund po neúspěchu; nejde tedy o pevnou třicetisekundovou mez celé kontroly. Log obsahuje omezené okno a filtr, proto chybějící stopa není sama důkaz chybějící migrace. Rozhodující je také aktuální schéma.

G7 pouze zjišťuje shodu katalogu textů souhlasů v DB se souborem verze. Automaticky neprovádí seed ani neuděluje souhlas člověku. Je-li nutné katalog doplnit, samostatný správní postup a jeho dopady popisuje [katalog při startu](souhlasy-pri-startu.md).

## Přepínače a jejich skutečný rozsah

| Parametr | Význam |
|---|---|
| Server | Vlastní SSH cíl; nemění pevnou serverovou cestu a název služby. |
| Push / Message | Add s výjimkou docs/dokumentace-v1, commit a push před spojením. Bez Message se vyžádá text. Následná kontrola ignoruje prázdné a dokumentační řádky; ostatní změny musí chybět. |
| Force | Obchází úvodní nečistý strom a očekávanou shodu serverového commitu; neobchází G4 a G5 a nemění filtr následné kontroly uvnitř Push. |
| StejneCislo | Výslovné pokračování G4 při jiném/neznámém otisku stejné verze; poznámka uchová i předchozí/současný otisk. |
| BezTestu | Nahradí G5 označeným přeskočením. Nevytváří důkaz zelené sady a zapisuje se do poznámky. |
| SkipBackup | Vynechá přednasazovací zálohu a zapíše to do evidence. Není obnovou ani kontrolou kvality dřívější zálohy. |

## Jak číst konec a chyby

| Výsledek | Co lze vyvodit |
|---|---|
| HOTOVO / 0 | Známé odpovídající schéma, live 200, rozpoznané health ok a G7 ok v zachycených výstupech. Neověřuje všechny funkce systému. |
| NASAZENO, ALE CHYBA / 1 | Konečná větev po nasazení vidí live ne 200 nebo nesoulad souhlasů. Existují i dřívější okamžité STOP větve s kódem 1. |
| NASAZENO, NEOVERENO / 2 | Chybí ověřitelné schéma/health nebo G7 není známé ok. Neznámé není potvrzený úspěch. |
| STOP před buildem | Nový kontejner se ještě nespustil; podle fáze však už mohl proběhnout commit/push, pull nebo příprava sady. |

V nasazovacím pokusu 1.54.0 zachycený Traceback ukončil postup ihned; pozdější samostatné doklady tohoto případu jsou popsány výše. **Současný zdroj** už volá `Over-TracebackVLogu`: vyhodnocuje jen řádky obsahující Traceback. Jmenovité pravidlo uspěje, když řádek odpovídá ohraničenému jménu loggeru (porovnání bez rozlišení velikosti písmen) a současně obsahuje nakonfigurovaný řetězec zprávy (s rozlišením velikosti písmen). Jde o podřetězec kdekoli v řádku, nikoli o ověření začátku zprávy nebo rozbor polí JSON. Vyloučené výskyty se spočítají a vypíší; nevysvětlené stopy končí STOP a při chybě načtení pravidel se nic nevyloučí. Tato novější změna není zpětnou vlastností run6 ani obecnou zárukou bezpečnosti logu; podrobná reference helperu vyžaduje vlastní revizi. Známé jiné schéma a live 503 mají další STOP větve. Selhání zápisu evidence může vyvolat jen varování a výpis řádku, proto je nutné kontrolovat i skutečně uložený doklad. Tento PowerShell tok automaticky nevrací předchozí kontejner; [obnova](obnova.md) je samostatná činnost.

<a id="jmenovite-vyjimky-logu"></a>
### Jmenovitá výjimka logu není úspěch nasazení

Novější zdroj run7 má vlastní `Over-TracebackVLogu`. Nad zachyceným logem vybere řádky obsahující Traceback, odliší jmenovité výjimky a vypíše jejich počty. **Nevysvětlený řádek zastaví proces před místní evidencí**, přesto může nový kontejner už běžet; neprovádí se tím rollback. Bez vybraných řádků se helper tiše vrátí a následuje další místní vyhodnocení zachycených výsledků. Vzdálené dotazy na schéma a zdraví už mohla šablona provést před návratem na PC.

Shoda výjimky je přesnější než samotný druh chyby, má ale konkrétní textové meze: token loggeru se hledá regexem bez rozlišení velikosti písmen na celém řádku a zpráva jako pevný podřetězec s rozlišením velikosti písmen. Není to parsování skutečného pole logger ani porovnání začátku zprávy. Při chybě načtení pravidel se nic nevyloučí; není-li zároveň žádný Traceback, tento helper chybu loaderu sám nevypíše. [Referenční karta](../reference/provoz/deploy-ssh.md#symbol-408b49e2c93a152d) popisuje příklady i rozdíl proti backendové telemetrii a health-checku.

Tato vlastnost patří nové implementaci v repozitáři, **nikoli zpětně nasazovacímu pokusu 1.54.0**. Jeho exit 1 a navazující samostatné ověření zůstávají v [časové ose](../zmeny/vydani.md#run6-nasazeni). Čtení zdroje zde není další spuštěné nasazení ani povolení ignorovat jiné chyby.

## Dvě omezení třídění změn

Při přejmenování z dokumentace do backendu řádek porcelain začíná původní cestou. Úvodní regex jej proto může ponechat ve výjimce Dokumentace, přestože nový cíl už patří kódu. Nové izolované ověření prokázalo tuto klasifikaci nad vymyšleným řádkem, nikoli konkrétní chybné nasazení. Správce má při pohybu mezi oblastmi kontrolovat oba konce přejmenování.

Ve větvi Push používá následná kontrola stejný Test-JeDokumentaceV1 jako G3. Samotný nově vzniklý dokumentační řádek tedy tuto kontrolu neblokuje. Zůstává jiná konkrétní mez: dokumentace připravená v indexu již před spuštěním se výjimkou v pozdějším add neodebere a následující commit bez omezení cest ji může zahrnout. Jde o zdrojový závěr podložený kontraktem Gitu, nikoli zde pozorovaný incident. Před vlastním použitím Push ověřte celý obsah připravený k commitu; skript jej touto výjimkou nečistí. Význam indexu a výchozího commitu popisují [git-add](https://git-scm.com/docs/git-add) a [git-commit](https://git-scm.com/docs/git-commit).

## Důkaz a hranice návodu

Aktuální dva moduly mají 22 pojmenovaných funkcí, devět callbacků a sedm řídicích/vložených jednotek. Sdílené třídění dokumentace, vyloučení této cesty při add a následný filtr jsou popsané podle aktuálního zdroje. Nový Test-JeDokumentaceV1 prošel jen syntaktickým ParseInput, bez dot-sourcování nebo vykonání skriptu. Dřívější izolované důkazy ostatních původních těl zůstávají v evidenci se svými verzemi.

Nových 30 případů ověřilo vybrané původní funkce a dva úzké postcommit AST řezy s výslovnými RAM náhradami Gitu/zastavení. V těchto izolovaných případech se nespustil skutečný Git, SSH, Bash šablona, Docker, záloha, migrace, seed, konfigurace, klíč, log serveru nebo zařízení. Mimo ně se historie a konkrétní zdrojové blob pouze četly pomocí Gitu. Tím není nově potvrzeno nasazení ani obnova vlastní instance. [Přesný rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-deploy-spolecne-20261023) a [reference](../reference/provoz/deploy-ssh.md) umožňují dojít od tohoto postupu ke konkrétní funkci.
