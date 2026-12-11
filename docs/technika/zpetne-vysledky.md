# Uložení a provoz zpětných výsledků

[Technická příručka](README.md) · [Matematické karty](../medicina/zpetne-vysledky.md) · [Reference](../reference/backend/zpetne-vysledky.md) · [Start serveru](start-serveru.md) · [Zdraví serveru](../provoz/zdravi-serveru.md)

`notification_outcome_monitor` a `bolus_outcome_monitor` jsou dvě serverové úlohy pro zpětnou analytiku. První doplňuje výsledek již uloženého upozornění, druhá shrnutí po navázané dávce. Nevstupují do okamžitého doručení alarmu ani do potvrzení nového návrhu dávky. Pro význam hit/miss/na, přesnou matematiku a rozdílný výběr CGM slouží [dvě výpočtové karty](../medicina/zpetne-vysledky.md).

Vlastník: serverová analytika a dohled. Dva moduly, 24 funkcí včetně dvou anonymních klíčů řazení; původní těla byla ověřena 130 izolovanými kontrolami. Databázové dotazy a commity běžely nad syntetickou SQLite v paměti, infrastruktura a souhlasy měly explicitní náhrady. Skutečnou verzi a meze snímku určuje [evidence vydání](../zmeny/vydani.md).

## Životní cyklus a interval

Obě úlohy registruje startup v `backend/main.py` pomocí `start_scheduler`. První tick může začít bez úvodního odkladu. Po dokončení pokusu následuje přerušitelné čekání 1 800 sekund; doba práce se k intervalu přičítá. Není zajištěn běh přesně v celou a půl hodinu. Řízené ukončení brání novému tiku, zrušení se jako běžná Exception nepohlcuje.

Scheduler zámek rozhodne, zda instance dávku provede. Obsazený zámek se vykáže jako success s nulou. Každá dávka vybírá pouze `User.is_active=True`, poté zpracovává účty postupně. Chyba jednoho účtu se loguje a ostatní pokračují. Dávka může vrátit nulu a scheduler může zaznamenat success i po chybách všech účtů. Nulový čítač nerozliší chybějící práci, nedostatečná data a tyto chyby.

Výsledkem normálního průchodu je počet nově ukončených řádků, nikoli počet aktivních osob, zkontrolovaných bodů CGM nebo doručených zpráv. Provozní závěr proto musí spojit [stav úloh](../provoz/zdravi-serveru.md), chybové logy a skutečný obsah odvozených dat.

## Datová cesta a hranice transakce

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant M as Monitor jednoho účtu
    participant D as Databáze
    participant R as Paměťový registr dohledu
    S->>D: vyber aktivní účty
    S->>M: postupný pokus účtu
    M->>D: čekající události a jejich CGM okna
    M->>M: klasifikace a brány dostupnosti
    opt výsledek upozornění a povolená doplňková evidence
        M->>R: record_outcome ještě před commitem
        M->>M: připrav extra.outcome_eval
    end
    M->>D: jediný commit ukončených výsledků účtu
    M-->>S: počet výsledků, nebo chyba
```

Každý účet má vlastní session. Úloha uloží výsledky a vyhodnocovací čas jen při dosažení koncového stavu, poté provede jeden commit za účet. Přeskočené okno se znovu zkouší podle pravidel karty. Není společná transakce všech účtů; úspěch jedné osoby se nevrací při chybě další.

Chyba klasifikace či commitu může přerušit celý účet. Při zavření neúspěšné session se v testu skutečně vrátily necommitnuté změny. To však nevrací již provedený zápis do procesního registru. Ověřený scénář vyhodnotil upozornění, zavolal record_outcome a následně selhal na commitu: databáze stále měla outcome NULL, ale volání procesního registru již proběhlo. Stav dohledu proto není transakčně svázaný s uloženými výsledky.

Registry a jejich deduplikaci popisuje [reference životního cyklu serveru](../reference/backend/zivotni-cyklus.md). Klíč upozornění má tvar notif:\<id>; restart nebo vyřazení klíče z omezené paměti mění rozsah deduplikace. Tato nová sada sledovala volání registru, znovu nespouštěla jeho celou skutečnou implementaci.

## Souhlas a konfigurační přepínač

| Vrstva | Co řídí |
|---|---|
| `care_analytics` | Povolení nového doplňkového záznamu notification outcome do registru a extra. Při chybě dotazu se použije False. |
| `TASK_OUTCOME_RECORDING_ENABLED` | Stejnou doplňkovou evidenci lze vypnout pro aplikaci. Výchozí hodnota v config.py je True. |
| Základní sloupce outcome/evaluated_at | Tento monitor je plní i bez souhlasu či při vypnutém přepínači. |
| Doručení upozornění | Není součástí těchto monitorů a tato brána ho neřídí. |
| Výsledek bolusového návrhu | Bolus monitor zde nemá volání této souhlasové brány ani tohoto přepínače. |

Souhlas se zjišťuje jednou za účet s čekajícími notifikacemi. Nastavení pochází ze serverové konfigurace načtené procesem; změna prostředí běžící instance sama nedokládá změnu jeho hodnoty. Helper při neexistujícím atributu používá False, ač deklarovaný config má výchozí True. Právní vhodnost tohoto rozdělení není závěrem dokumentační kontroly; popisuje skutečné větvení kódu.

Záznam `extra.outcome_eval` neobsahuje vlastní user_id, ale zůstává v řádku spojeném s uživatelem. Není proto anonymním souborem jen tím, že přímý identifikátor vynechá. Samotné označení „pro modely“ neprokazuje použití při trénování. Datové brány výzkumu a model_training se kontrolují samostatně.

## Doplňkový JSON a chyby

`_zapis_vysledek` chrání celé tělo včetně následného chybového logu. Při chybě vrací None, takže základní vyhodnocení může pokračovat. Mapa doplňkových polí používá setdefault: nepřepíše vysledek, kontrakt a ostatní základní klíče. Caller vytváří nový slovník `{původní extra, outcome_eval}`, aby se změna JSON zaznamenala; dřívější sourozenecká pole zachovává.

Čtení preference a rescue má vlastní fallback None nebo prázdný seznam. Ten je konkrétním omezením významu výsledku. Helpery při chybě SQL samy neprovádějí rollback. Proto není možné obecně slíbit, že po chybě dotazu bude každá skutečná databázová session pokračovat bez dalšího zotavení; tato sada takové chování PostgreSQL nezkoušela.

Doplňkové extra je plaintext JSONB ve skutečném modelu. [Úklid](uchovani-a-uklid.md) odděluje mazání textových sloupců od uchování celého řádku; odmazání title/body neodstraňuje automaticky outcome_eval. Kontrakt je součást významu dat. Již vyhodnocené řádky se po aktualizaci nepočítají znovu, takže při exportu nebo analýze nesmějí odlišné verze nepozorovaně splynout.

## Jak ověření číst

130 kontrol zahrnuje původní klasifikátory a výpočty, skutečné filtry vlastníka a času, rescue, navázanou dávku, nulové/neplatné stavy, různá okna, deduplikaci návrhu, souhlasy, rollback a všechny základní větve obou schedulerů. V paměťové databázi byly jen minimální modely potřebné pro dotazy. Zóna vrácených SQLite časů byla doplněna explicitním adaptérem.

Prostředí nepoužilo skutečný účet, pacientskou databázi, senzor, notifikační zařízení ani síť. Výsledek neověřuje nasazení, produkční migrace, klinickou vhodnost klasifikace nebo skutečné fyzické podání dávky. Úplná [funkční reference](../reference/backend/zpetne-vysledky.md) umožňuje dohledat každý helper včetně jeho výjimek a volajících cest.
