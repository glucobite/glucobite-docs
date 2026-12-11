# Připravit a spravovat přijímací schránku

Tento návod je pro správce přijímací služby a oprávněného příjemce darovaných souborů. Běžný dárce používá [Darování dat v mobilu](../uzivatel/darovani-dat.md). Schránka přijímá neprůhledné soubory, dočasně je drží a vydává je držiteli administrátorského tokenu. Výzkumné zpracování pokračuje samostatným importerem.

Platnost: implementace `darovani-schranka` z 25. října 2026, health `0.1.0`. Nasazení této komponenty není tímto rozborem doložené. Následující postup popisuje přípravu a kontrolu schválené budoucí konfigurace; při tvorbě dokumentace se Cloudflare, bucket, účet, tajemství ani provozní data neotevíraly a nic se nenasazovalo. Projektový podklad podmiňuje ostré zapnutí rozhodnutím vlastníka a dokončeným právním posouzením/DPIA; tento návod takové rozhodnutí ani právní závěr nenahrazuje.

## Než začnete

Potřebujete určit správce poskytovatelova účtu, oprávněné příjemce a správu jejich age identit. Administrátorský token schránky je jiný údaj než soukromý age klíč: token povoluje list/get/delete, age identita dovoluje rozšifrovat správně adresovaný obsah. Znalost jednoho není náhradou druhého.

Předem vymezte oddělenou syntetickou zkoušku, retenční rozhodnutí a důkaz, který bude potvrzovat skutečné nasazení. Připravte úložiště příjemce mimo repo a synchronizované pracovní složky. Žádné skutečné tokeny, identity a datové balíčky nepatří do dokumentačních ukázek. Zdejší testový ADMIN řetězec není vhodný provozní secret.

## Připravit deklarovanou konfiguraci

1. Použijte samostatnou přijímací komponentu s produkčním vstupem `src/index.js`. Falešné `pomucky/falesny-r2.js` patří jen testům a nepřipojuje se jako provozní backend.
2. Připravte R2 bucket a vazbu jménem `SCHRANKA`. Veřejný TOML požaduje `jurisdiction="eu"`; samotný řádek nedokládá skutečně vytvořené umístění ani celou síťovou cestu. Zaznamenejte skutečnou zvolenou konfiguraci podle poskytovatelových podmínek mimo veřejné podklady.
3. Zkontrolujte limit jednoho uploadu `MAX_BYTES`, výchozí text `26214400`, a společnou denní kvótu `DAILY_QUOTA`, výchozí `500`. Nula vypíná pouze kvótu. Nula u MAX_BYTES vrací limit 25 MiB. Vyšší limit není dokladem dostupné paměti či CPU.
4. Administrátorský `ADMIN_TOKEN` vložte při schválené přípravě jako secret poskytovatele, nikdy jako aktivní hodnotu do TOML. Zdrojový návod doporučuje alespoň 32 znaků; kód kontroluje nejméně 16. Způsob bezpečného vytvoření a uchování musí vlastnit určený správce. Dokumentace skutečnou hodnotu neobsahuje.
5. Zkontrolujte deklarace `logpush=false`, `[observability] enabled=false` a logovou sekci s vypnutým `enabled` a `invocation_logs`. Nastavení veřejného souboru a skutečný stav účtu ověřujte odděleně. Kód bez console není důkazem absence providerových síťových metadat.
6. Rozhodněte retenční pravidla. README navrhuje smazání `d/` po 30 dnech, `r/` po 90 dnech a `q/` po dvou dnech. Jde o návrhy k rozhodnutí, které Worker sám nenastaví. Bez samostatného nastavení neplatí slib automatického vyprázdnění schránky. U odvolání je rozhodnutí K-F9S-4 stále otevřené: pokud by se použilo navržené `r/` po 90 dnech a příjemce odvolání včas nevyzvedl, zpráva by mohla zmizet, zatímco dříve importovaná data zůstávají. Takové vypršení není potvrzením zpracovaného odvolání (FIND-D3-845). Skutečná retence účtu poskytovatele nebyla zjišťována.

Celý přehled 15 deklarovaných klíčů a secret/binding kontraktů navazuje na [techniku](../technika/darovani-prijimaci-schranka.md) a [API](../api/prijimaci-schranka.md). Soubor `compatibility_date` nastavuje API kompatibilitu, není datem nasazení. Deklarace `workers_dev=true` také sama nevytváří dostupnou veřejnou adresu.

## Ověřit skutečné zprovoznění

Po schváleném nasazení nejprve odděleně zaznamenejte revizi zdroje, datum, správné bindingy a dosažitelnou adresu. `GET /v1/health` má ukázat ok, verzi a nakonfigurovaný max_bytes. Tento krok sám nečte R2, neověřuje admin secret ani vypnutí logů.

Následující ověření má proběhnout ve vymezené syntetické zkoušce: přijetí platně zašifrovaného souboru pro testovou identitu, admin list, stažení, skutečné ověření dešifrování a až poté samostatný delete. Zkontrolujte také odmítnutí špatného hashe, překročené délky a kvóty. Statické testy v repu používají nekryptografickou syntetiku a falešné R2; nejsou náhradou tohoto průchodu nebo měření CPU/paměti.

Ověřte skutečné logové nastavení a retenci podle poskytovatele. Nepřebírejte odhady cen a bezplatných kvót z projektového README jako aktuální provozní rozpočet. Tento dokument takové částky neověřoval a nepoužívá je jako podmínku úspěchu.

## Vyzvednout a potvrdit soubory

Pro běžné vyzvednutí je určený `vyzkum/schranka/vyzvedni.py`. Admin token bere z `GB_SCHRANKA_ADMIN_TOKEN`, nikoli z argumentu příkazové řádky, a při HTTP nepovoluje přesměrování. Vlastní token a cestu k identitě nedávejte do sdílených výpisů.

1. Určete adresu schránky a povolený výstupní adresář. Klient odmítá související zakázané cesty podle výzkumných pravidel; konkrétní syntetická zkouška nesmí mířit na skutečné osobní údaje.
2. Prohlédněte počty obou kategorií. Klient listuje `d/` a `r/` zvlášť a stránkuje cursorem. Jedna stránka nebo její velikost není celý snapshot bucketu.
3. Stažený objekt musí mít správný klíč, odpovídající velikost a magic. Klient při existujícím lokálním souboru porovnává hash a konflikt nepřepisuje. U nového souboru ověří opětovným čtením, že na disku jsou přesné stažené bajty.
4. Pro požadavek smazání z bucketu klient vyžaduje age identitu a ověření rozšifrování. Bez identity může stáhnout uzamčené originály, ale nemaže je. Rozšifrovaný obsah se v tomto kontrolním kroku explicitně nezapisuje; odstranění lokální reference není slib fyzického vymazání RAM.
5. Teprve po úspěšných kontrolách klient žádá admin DELETE. Rozdělte počty staženo, již uloženo, ověřeno a smazáno. Čítač smazáno může zahrnout i odpověď 404 „už nepřítomné“, není důkazem, že tento konkrétní pokus odstranil existující objekt.
6. Odvolání se ukládají do samostatné složky a musí být následně zpracována výzkumným importerem. Samotné vyzvednutí nebo vymazání schránky ještě neodvolá importované kopie.

Ruční admin DELETE nemá v samotném Workeru podmínku předchozího uložení/dešifrování. Její obcházení tedy není náhradou výše uvedeného klientského pořadí. Souběžně měněný klíč navíc nemá vazbu na konkrétní ověřenou verzi stažených bajtů; tuto mez je nutné držet odděleně od běžné sekvenční zkoušky.


### Příkazový vstup klienta

Python prostředí a závislosti připravte podle provozu výzkumného importeru. Ze složky projektu je vstupem `vyzkum/schranka/vyzvedni.py`; nejde o příkaz Workeru. Klient má parametry `--url`, `--vystup`, volitelné `--identita`, `--smazat` a `--timeout` s výchozími 60 sekundami pro jednu žádost.

Následující ukázka je neprovedený text pro pozdější schválené prostředí. Doména je nefunkční a oba adresářové zástupné údaje je nutné nahradit povolenými cestami mimo repo a OneDrive. Výstup smí od 13. 11. 2026 ležet i v gitignorované složce `vyzkum-data` v kořeni repozitáře, identita ne. Token se nepíše do argumentů; klient jej požaduje z `GB_SCHRANKA_ADMIN_TOKEN`. Skutečné tajemství nevkládejte do sdíleného textu nebo diagnostiky.

```powershell
.\vyzkum\.venv\Scripts\python.exe .\vyzkum\schranka\vyzvedni.py --url 'https://schranka.example.invalid' --vystup '<POVOLENY_VYSTUP>' --identita '<AGE_IDENTITA>'
```

Tato varianta žádá stažení a ověření rozšifrování, soubory ve schránce ponechává. Teprve po schválení mazání se přidává `--smazat`; bez identity jej klient odmítne. Bez `--identita` se stahují uzamčené originály bez ověřeného dešifrování a nic se nemaže.

Výstup rozlišuje `stazeno_balicku`, `stazeno_odvolani`, `uz_ulozeno`, `overeno_rozsifrovani`, `smazano` a `problemy`. Návrat CLI je 0 při výstupu bez zaznamenaných problémů, 1 při dílčích problémech a 2 při zachycené `Chyba`. Není to důkaz provedeného importu. Nezachycené hostitelské/diskové chyby se mohou projevit jinak.

## Když se něco nepodaří

| Projev | Význam a další kontrola |
|---|---|
| Health 200, upload 500 | Health bucket netestuje. Prověřit skutečný binding a provozní chybu bez zveřejnění requestu/tajemství; po 500 může objekt již existovat. |
| Upload 409 exists | Klíč už je přítomný. Neznamená to porovnání obsahu. Server jej přijímá jako úspěch, příjemce musí ověřit stažené bajty. |
| 411 nebo 413 | Rozlišit deklarovanou hlavičku a skutečnou délku streamu; pouhá změna názvu souboru nepomůže. |
| 400 not_age | Neshoda místního strukturálního filtru. Jeho průchod by naopak stále nezaručil správný příjemcův klíč. |
| 429 quota_exceeded | Vyčerpaný zachycený UTC den; čítač je přibližný. Nekontrolované opakování nevyprázdní schránku ani nezvýší kvótu. |
| Admin 401 | Prověřit secret, délku a přesný Bearer. Nezkoušet sdílet token v diagnostice. |
| Donor DELETE 404 | Stejný výsledek pro absenci, klíč i chybný token; nelze z něj určit jedinou příčinu. |
| Vyzvednutí hlásí konflikt nebo neověřené rozšifrování | Ponechat vzdálený objekt, ověřit identitu a lokální kopii; neřešit problém automatickým ručním smazáním. |

Další souborové a hostitelské chyby klienta nemusejí mít všechny stejný strojový wrapper. Vrchol CLI zachytává `Chyba`, samotné diskové operace mohou selhat jinak. Tvrzení „každý problém má kód“ proto není obecná záruka celého prostředí.

## Záloha, úklid a stav ověření

Uchování uzamčeného originálu, práce s vědeckými daty a pozdější obnova patří k výzkumným nástrojům příjemce, které tato dokumentace nepopisuje. Provozní administrátorský token, age identita a obsah bucketu mají rozdílné účely a zálohy. Ani smazání objektu ze schránky nesmí být popsané jako výmaz všech již přenesených kopií.

Návod vychází z celého Workeru, testového helperu, testů a deklarované konfigurace; navazující klient byl dočtený celý jako kontext. Nebyl spuštěn test, nasazení, cloudový dotaz, HTTP, účet, klíč nebo skutečný balíček. Základní text je zdrojově doložený; skutečný provozní a uživatelský průchod, snímky, výkonnost a aktuální provider konfigurace jsou samostatné následné kontroly. [Reference Workeru](../reference/schranka/worker.md) a [reference statických pojistek](../reference/schranka/testy-a-falesne-r2.md) popisují každou vlastní jednotku.
