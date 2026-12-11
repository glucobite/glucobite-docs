# Jak backend rozhoduje o stavu dohledu

**Výpočtové identity:** `CALC-DASHBOARD-SERVER-PRIVACY` — Hranice revize soukromí a metadata kohorty; `CALC-DASHBOARD-SERVER-FRESHNESS` — Čerstvost provozního podkladu; `CALC-DASHBOARD-SERVER-STATES` — Souhrn podčástí a snapshotu úloh; `CALC-DASHBOARD-SERVER-OUTCOME` — Podíl trefných výsledků v rozhodnutých případech.

[Technická příručka](README.md) · [Reference funkcí](../reference/dohled/server-jadro.md) · [Přehled](../dohled/prehled.md) · [Systém](../dohled/system.md) · [Pravidla klienta](dohled-pravidla.md)

Backendová služba převádí výsledky sond a registrů na podklady pro dohled. Klient potom ověřuje kontrakt a šablony vybírají texty a odznaky. Stav serverového souhrnu, barva stránky a rozhodnutí hlídače proto mají vlastní pravidla. Tato kapitola popisuje společné serverové helpery; vlastní dotazy jednotlivých endpointů navazují samostatně. Vlastník je vývoj backendu a provoz dohledu, platnost určuje [evidence vydání](../zmeny/vydani.md).

```mermaid
flowchart LR
  A[Databázové sondy] --> B[Serverové stavy]
  C[Snapshot plánovaných úloh] --> B
  D[Počet skutečných pacientů] --> E[Samostatná pojistka soukromí]
  B --> F[Obálka odpovědi API]
  E --> F
  F --> G[Kontrola klienta dohledu]
  G --> H[Šablona a pravidla zobrazení]
```

## Velikost agregátu a revize soukromí

Aktuální `AGGREGATE_K_SUPPRESSION=False` znamená, že samotná malá velikost kohorty agregát neschová. Číslo `K_THRESHOLD=5` zůstává v metadatech. Neznamená to, že počet menší než pět dokládá anonymitu; výsledek stále prochází dalšími pravidly a kontrolou povolených polí.

Metadata konkrétního řezu rozlišují neznámou velikost, nulu a právě jeden subjekt. `single_subject=True` vzniká jen při velikosti 1. Medián takového řezu je hodnotou jednoho subjektu, nikoli důkazem srovnání více osob. Nulová velikost má `single_subject=False`, neznámá velikost má oba příznaky `below_k` a `single_subject` rovny `None`.

Pojistka Přehledu používá **počet skutečných pacientů celé platformy**. To je jiná veličina než velikost jednotlivého agregátu. Rozsah se nyní čte z načtené konfigurace backendu přes _potvrzeni_soukromi. Kódový default FOR=2 zachovává konkrétní původní instalaci; není univerzálním potvrzením. FOR nejvýše nula vrátí podklady None a základní limit jeden, kladné číslo určí rozsah nejméně jeden. Počet rovný limitu je not_required, větší required a neznámý unknown. Datum a reference se pouze oříznou; jejich obsah se neověřuje. Dohledový příznak zobrazení serverový limit nemění. [Konfigurace, obě vrstvy a příklady](kontakt-a-provozni-nastaveni.md). Pojistka sama nemění oprávnění ani automaticky nezapíná potlačování. Název režimu a zaznamenané rozhodnutí nejsou nezávislým právním posouzením ochrany dat.

Alternativní větev po zapnutí potlačování by schovala i `None` velikost. Současný komentář tvrdící opak proto neslouží jako specifikace této větve. Při dokumentační zkoušce se přepínač změnil pouze v izolované paměti, nikoli v aplikaci.

## Čerstvost zdroje

Helper přijímá stáří a dva prahy v sekundách. Nejdříve kontroluje, zda je `configured` přesně `False`; takový zdroj je `not_configured` bez ohledu na stará data v úložišti. Při neznámém stáří vrací `not_instrumented`. U číselného stáří rozhoduje přísné překročení mezí:

| Situace | Čerstvost | Stav |
|---|---|---|
| Zdroj výslovně nepoužívá žádný aktivní účet | unknown | not_configured |
| Očekávanost není False, stáří není k dispozici | unknown | not_instrumented |
| Stáří přesahuje horní mez | stale | stale |
| Stáří přesahuje dolní mez, nikoli horní | aging | degraded |
| Ostatní běžné číselné stáří | fresh | ok |

S prahy 900 a 1800 sekund je přesně 15 minut ještě `fresh`, 15 minut a zlomek sekundy již `aging`, přesně 30 minut stále `aging` a teprve více než 30 minut `stale`. Samotný helper neověřuje konečnost či nezápornost: syntetické `NaN` a záporné stáří se dostanou do `fresh`. Nejde o doložené produkční vstupy. Tyto prahy jsou provozní pravidlo projektu a nepředstavují doporučení pro léčbu nebo záruku, že právě tak starý údaj lze použít pro konkrétní výpočet.

## Skládání provozního stavu

Serverové pořadí je `ok/not_configured`, `not_instrumented/suppressed`, `degraded`, `stale`, `unknown`, `conflict`. Vyšší skupina přebíjí nižší. Při shodné hodnotě zůstane dříve vybraný stav; výchozí `ok` tedy přežije i seznam obsahující jen `not_configured`.

Pravidlo není úplný validátor názvů. Neznámý název má při vstupu závažnost 4, ale po výběru je ve druhé straně porovnání hodnocen fallbackem 0. Syntetický seznam `other,degraded` proto dává `degraded`, obrácený seznam `degraded,other` dává `other`. Při rozšiřování kontraktu je potřeba sladit i tuto mapu; samotný název „nejhorší stav“ nezaručuje správný výsledek pro libovolný nový text.

## Databáze a migrační revize

Diagnostické dotazy používají vnořený transakční kontext `_probe`. Chyba se předá tomuto kontextu a teprve volající sonda ji přeloží na `unknown`. Helper nevolá rollback celé relace. Izolovaná zkouška ověřila pořadí vstupu, dotazu a ukončení kontextu; skutečné chování SQLAlchemy a PostgreSQL vyžaduje integrační prostředí.

Databázový ping provede `SELECT 1` a změří monotónní čas v milisekundách na jedno desetinné místo. Výsledek `ok` znamená úspěch tohoto dotazu. Neprokazuje přítomnost všech tabulek nebo možnost zápisu do všech částí systému.

Migrace se kontrolují zvlášť. Služba v pracovním vlákně načte koncové revize Alembicu z relativní konfigurace `alembic.ini`, potom přečte `alembic_version`. Požaduje neprázdnou množinu revizí databáze a přesnou shodu množin. Neshoda dává `degraded`; chyba načtení skriptů, konfigurace nebo SQL dává `unknown` a tři nedostupné údaje. Nic se tím nemigruje. Prázdné množiny na obou stranách nejsou úspěšnou kontrolou.

## Plánované úlohy a výsledky upozornění

Snapshot registru není seznam právě běžících operačních procesů. Služba přebírá očekávané a hlášené počty a délky seznamů chybějících, zastaralých a selhávajících úloh. Položky řadí podle jména; u každé má selhání přednost před zastaráním, potom následuje kontrola `ever_ran`. Kopíruje pouze povolená provozní pole. Text poslední výjimky ani přidané identifikátory záznamu nejsou součástí této projekce.

Celkový stav má vlastní přednost: pravdivé `all_ok`, pak chybějící nebo selhávající úloha, pak zastaralá úloha, jinak `unknown`. Prázdný snapshot tedy není zelený. Rozporný snapshot s `all_ok=True` a zároveň chybovým seznamem ovšem stále dává `ok`; helper spolehlivost vstupního registru znovu neposuzuje.

Volitelné `outcome` vzniká jen u záznamu s klíčem `outcome_hit`. Výpočet podílu je:

`hit_rate_pct = round(100 × hit / (hit + miss), 1)`

Při nulovém jmenovateli je výsledek nedostupný, nikoli 0 %. Neznámé případy se do jmenovatele nezahrnují; zůstávají v celkovém počtu. Syntetický příklad 2 trefné, 1 planý a 7 neznámých dává celkem 10, ale podíl 66,7 %. Jde o provozní součet, nikoli klinickou citlivost nebo záruku doručení.

Převody serveru jsou tolerantnější než následné [pravidlo klienta](dohled-pravidla.md): číselné řetězce převede, zlomky zkrátí a boolean přijme jako číslo. Záporné hodnoty nezakáže, takže 2 a −1 vytvoří 200 %. Přetečení může celé `outcome` změnit na nedostupné. Tato mez byla prokázána na syntetických datech a neznamená, že takové součty skutečný registr zaznamenal.

## Stav ověření

Čtrnáct funkcí a vnořených helperů má samostatné referenční karty. Provedeno 103 kontrol původních AST definic se syntetickými vstupy. Nebyl importován celý aplikační modul, načteno skutečné nastavení nebo kontaktována databáze. Nebyl měněn provoz, potlačování agregátů, účty ani aplikace. Zkouška přesné logiky není zkouška doručování, klinické výkonnosti nebo právního schválení.

Na jednotlivé helpery navazuje [sestavení Přehledu a Systému](dohled-server-system.md), včetně rozsahu dotazů, časových kotev, očekávanosti zdrojů a rozdílných celkových stavů.
