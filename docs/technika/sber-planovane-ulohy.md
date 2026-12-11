# Plánovaný sběr CGM a dat z nositelné elektroniky

[Technická příručka](README.md) · [Start serveru](start-serveru.md) · [Zdraví serveru](../provoz/zdravi-serveru.md) · [Reference úloh](../reference/backend/sber-planovane-ulohy.md) · [Souhlasové brány](souhlasove-brany.md)

Server má samostatné smyčky pro Dexcom Share, LibreLinkUp a dvojici Oura/Garmin. Umožňují sběr či zpracování i bez otevřené mobilní obrazovky. Dostupnost služby, vhodné připojení, aktivní účet a použitelné údaje poskytovatele jsou další podmínky; běžící smyčka je sama nezaručuje.

Vlastník: backendové integrace a provoz. Popsán je současný kód tří modulů `backend/tasks/{dexcom_sync,libre_sync,wearables_sync}.py` ve [snímku](../zmeny/vydani.md). Původní vstupy mají [referenční karty](../reference/backend/sber-planovane-ulohy.md); dva nové časové helpery Dexcomu a jeho vybrané testy mají [vlastní referenci](../reference/backend/dexcom-zarovnani.md). Původních 112 izolovaných kontrol provedlo tehdejší těla s výslovnými náhradami externích služeb, zámků a čekání. Výběr aktivních účtů běžel skutečným SQL v paměti; neproběhlo připojení skutečného senzoru, prstenu, hodinek, účtu ani cloudové služby.

## Co dělá jedna smyčka

| Úloha | Čekání po průchodu | Vybrané účty | Provedená práce |
|---|---:|---|---|
| Dexcom | 60–300 s podle posledních čtení, náhradně 300 s | Aktivní účet a aktivní Dexcom připojení. | `DexcomShareService.sync_from_db`. |
| Libre | 60 s | Aktivní účet a aktivní Libre připojení. | `LibreLinkUpPoller.sync_from_db` a vyhodnocení odpovědi. |
| Wearables | 1800 s, tedy 30 min | Plný pokus: všechny aktivní účty. Rychlý: aktivní účty s aktivním tokenem Oury bez známé potřeby opětovného připojení. | První a každý dvanáctý pokus: Oura days_back=7, Garmin a souhlas. Ostatní: jen Oura days_back=2. |

První průchod začne bez úvodního časovače. Další začíná až po dokončení práce a následném čekání. Například desetisekundový Libre průchod a 60 sekund čekání dává přibližně 70 sekund mezi začátky; nejde o pevný kalendářní rozvrh každé celé minuty. Zátěž a doba služeb mohou interval prodloužit. Účty se zpracovávají postupně.

V každém tiku se nejprve zaznamená `record_tick` a pak se zkusí společný databázový zámek příslušné úlohy. Obsazený zámek znamená přeskočení práce a přesto `record_success(processed=0)`. Zámek se uvolní před čekáním; brání překryvu, nikoli dalšímu běhu jiné instance hned po uvolnění. Zdejší dokumentační test ověřil chování volající smyčky, nikoli skutečné PostgreSQL zamykání.

Při nechycené běžné výjimce z dávky smyčka zapíše `record_error` a vypíše chybu. Libre/wearables čekají svůj celý interval; Dexcom od 1.45.0 poté samostatně zkusí pomocný dotaz a nové zarovnání, při jejich chybě 300 s. Nemá okamžité opakování s rostoucí prodlevou. `scheduler_sleep` reaguje na ukončení serveru; nový tick se po signálu stop nezačne. Zrušení pomocí `CancelledError` se nepovažuje za běžnou zachycenou výjimku. Podrobnosti jsou v [životním cyklu serveru](start-serveru.md).

## Klíče, aktivita účtu a souhlas

Dexcom a Libre ještě před databázovým výběrem čtou `settings.cred_encryption_key`. Bez použitelné hodnoty vracejí nulu. Přihlašovací údaje následně načítá služba z databázového připojení daného účtu; tyto smyčky nezískávají uživatelské heslo z komentářů ani ze starých názvů proměnných v main.py.

Wearables nemá stejnou společnou bránu před celým během. Oura se volá i bez tohoto obecného klíče a její vlastní služba rozhodne o dostupnosti. Garmin agregace jej zde vyžaduje, přestože nezískává data z Garmin cloudového přihlášení. Garmin kontrola přísunu má další samostatnou session a zkusí se i bez klíče.

Dexcom, Libre a plná wearable dávka před zpracováním volají `zkontroluj_a_nahlas` pro vybrané účty. Je to pozorovatel [souhlasu integrací](souhlasove-brany.md), který může ohlásit udělený, odvolaný, chybějící nebo nezjistitelný stav; současné rozhodnutí této cesty dovoluje pokračování. Navíc **volající nepoužívá vrácený bool jako podmínku**. Samotná budoucí změna helperu z True na False by tyto smyčky nezastavila. Bylo to ověřeno přímo na původních volajících s náhradou vracející False.

Rychlá wearable dávka souhlasový pozorovatel nevolá; Oura watchdog naopak běží po obou druzích pokusu. Podmínky této zdrojové verze 1.41.0 rozepisuje [samostatný průchod](oura-synchronizace.md).

Deaktivace účtu mění filtr `User.is_active`; odpojení konkrétní integrace řeší její vlastní služby. Nejde o tutéž operaci jako chybějící záznam souhlasu. Výběr ID probíhá před následnými uživatelskými pokusy; tato obálka seznam znovu nekontroluje těsně před každým voláním. Současný stav a závod s odpojením musí řešit i navazující služba, nelze jej odvodit jen z počátečního JOIN.

## Co znamená počet zpracovaných

Dexcom a Libre vracejí počet vybraných účtů. Jednotlivá uživatelská funkce běžnou výjimku zachytí a zaznamená konec pokusu, takže počet může být kladný i tehdy, když služba nepřijala žádné měření. Vrácený slovník se statusem `error` se v obou těchto obálkách loguje jako informační `tick.done`; jinou závažnost může doplnit služba nebo Libre pozorovatel.

Wearables sčítá uživatelské obálky, které nepropagovaly výjimku. Oura, Garmin agregace a Garmin pozorovatel mají uvnitř samostatné try bloky. Selhání Oury proto samo nezastaví pokus Garminu a obálka se stále může započítat. Oura `partial` a `error` mimo `not_connected` se přímo logují jako warning. Obecné výjimky wearable větví mohou do logu přidat prvních 200 znaků textu; nejde o automatickou redakci všech citlivých informací.

`_last_run` označuje dokončení příslušné uživatelské obálky, také po zachycených chybách. Rychlá wearable větev tuto značku plného průchodu neaktualizuje. Je to paměť procesu. Není z něj čas posledního naměřeného bodu ani důkaz přenosu konkrétního účtu. Registr plánovaných úloh proto čtěte spolu s datovou čerstvostí, výsledkem služby a chybovým logem.

## Libre: stav odpovědi a dvě chybové větve

Libre drží pro účet poslední referenční čas a čas posledního chybového hlášení. Obě paměti zaniknou s procesem. Pravidla se vyhodnocují v tomto pořadí:

1. `status=ok` nastaví referenční čas na nyní a odstraní omezení opakovaného hlášení. **Neověřuje přitom `accepted` ani čas měření.** Také `ok, accepted=0` tento pozorovatel uklidní.
2. `status=disabled` odstraní referenční čas. Čas posledního chybového hlášení však ponechá.
3. `patient_missing` a `patient_selection_required` mohou ihned vyvolat `libre.ingest_patient_missing`. Není třeba čekat 20 minut. Druhé hlášení se potlačí, pokud od předchozího neuplynulo alespoň 30 minut.
4. Jiný výsledek bez reference založí počáteční čas a nic nehlásí. Další pokusy před uplynutím 20 minut mlčí.
5. Od 20 minut včetně explicitní `sensor_present=False` obnoví referenční čas bez chyby. Chybějící, null nebo jinak neznámý údaj není totéž co False.
6. Pokud nebyla splněna výjimka pro nepřítomný senzor a nebrání throttle, zapíše se `libre.ingest_stale`. Nejbližší opakování je po 30 minutách včetně.

Obě chybové větve sdílejí jeden throttle. Krátce po obecném stale hlášení proto může být nové hlášení o výběru pacienta potlačeno; po `ok` se omezení zruší. Zpětný skok hodin může oddálit vyhodnocení, protože se používají běžné rozdíly časů.

Tento mechanismus sleduje kontrakt odpovědi polleru. Neposkytuje sám nezávislé potvrzení čerstvých měření v databázi. Výjimka samotného pozorovatele je v uživatelské obálce tiše potlačena, aby nezastavila sync.

## Oura: posun měření a kompatibilní odpověď

Při přítomném klíči `latest_measurement_at` rozhoduje čas, nikoli počet přepsaných řádků. První platný čas po startu procesu znamená začátek sledování. Další pokrok nastane pouze při striktně vyšším čase; nižší hodnota nesníží zapamatované maximum. Datetime bez pásma se vykládá jako UTC. Neplatný nebo přítomný null čas neznamená pokrok.

Pouze když celý klíč **chybí**, používá se kompatibilní součet kladných celočíselných `sleep`, `readiness`, `heartrate`, `spo2`. Boolean, textové číslo, desetinné číslo, záporná hodnota a jiné klíče se nezapočítávají. Nulový součet není důkaz fyziologické nuly.

Pokrok uloží čas jeho pozorování na serveru, nikoli přímo čas měření. První starý watermark tedy může po restartu založit nové období klidu. Kód nevyžaduje, aby posun doprovázel kladný počet zápisů nebo právě status `completed`, a neodmítá budoucí watermark. Dostupnost čerstvých dat se proto má posuzovat také samostatnou databázovou kotvou.

| Odpověď nebo podmínka | Důsledek pozorovatele |
|---|---|
| `error` a `reason=not_connected` | Vymaže referenční čas, maximum měření i throttle. |
| `status=skipped` | Nevyhodnocuje chybu ani neposouvá reference. |
| Rozpoznaný pokrok | Nastaví čas pozorování na nyní, smaže throttle. |
| První jiný pokus bez reference | Založí čas nyní bez chyby. |
| Nejméně 48 h bez rozpoznaného pokroku | `wearables.oura.ingest_stale`, pokud nebrání throttle. |
| Nejméně 12 h od posledního takového hlášení | Smí se znovu ohlásit trvající problém. |

`skipped` nezastavuje plynutí času: jen v tomto tiku nic neposuzuje. Příští běžný pokus stále porovná nynější čas se starou referencí. Všechny tyto stavy jsou místní procesu; opakované restarty mohou začátek sledování posouvat.

## Garmin: párování, měření a ping jsou různé údaje

Garmin kontrola využívá společný registr zdrojů. Aktivní párování znamená neodvolaný token typu `garmin_ciq`. Kotva dat je maximum `timestamp` z `garmin_realtime_readings`; počátek připojení je nejstarší vytvoření dosud aktivního tokenu. Tato část neporovnává věk podle nejpomalejší jednotlivé metriky a neopírá se o přítomnost starého serverového Garmin loginu.

| Dostupné podklady | Stav |
|---|---|
| Bez aktivního připojení | `not_connected`, věk 0; žádná chyba. |
| Poslední data mladší než 48 h | `ok`. |
| Poslední data nejméně 48 h stará | `stale`. |
| Bez dat, připojení mladší než 48 h | `pending`. |
| Bez dat, připojení nejméně 48 h staré | `never_arrived`. |
| Připojeno, bez dat i času připojení | `pending`, věk 0. |

Věk se převádí na celé sekundy. Budoucí kotva může dát záporný věk a stav `ok` nebo `pending`; klasifikátor ji samostatně nezneplatní. Očekává vzájemně odečitatelné časy.

Jen u `stale` a `never_arrived` se podle dvanáctihodinového throttle zapisuje `wearables.garmin.ingest_stale`. Až tehdy se dotáže na poslední `last_seen_at` aktivních Garmin tokenů. `watch_pinging=True` znamená ping mladší než 48 hodin; přesná rovnost už nestačí. Tento údaj pomáhá odlišit hlásící se hodinky bez metrik od mlčících hodinek. **Ping nemění stale metrik na čerstvé.**

Zdravý, čekající či odpojený stav smaže throttle. Časy párování a měření pocházejí z databáze, takže se restartem procesu nezaloží nové 48 hodinové období; zanikne jen paměť omezení hlášení. Po restartu se proto trvající Garmin problém může znovu ohlásit při prvním průchodu.

## Návaznosti a meze důkazu

```mermaid
flowchart LR
    A[Start serveru] --> B[Smyčka a její zámek]
    B --> C[Výběr aktivních účtů]
    C --> K{Rychlá Oura?}
    K -->|ne| D[Pozorování souhlasu]
    K -->|ano| E[Služba konkrétního zdroje]
    D --> E
    E --> F[Výsledek pokusu]
    F --> G[Počet zpracovaných obálek]
    F --> H[Pozorovatel přísunu]
    G --> I[Registr úloh]
    H --> J[Provozní log a telemetrie]
```

Provozní chyba není automaticky zdravotní upozornění pacientovi ani doklad doručení správci. Do dohledu vede další [cesta serverové telemetrie](telemetrie-server.md) s vlastními pravidly. Dostupnost těchto smyček také nenahrazuje mobilní oprávnění, místní alarmový průchod nebo kontrolu zdroje na telefonu.

Základní chování API a obrazovek navazuje přes [datový kontext integrací](data/integrace.md), [Ouru](../uzivatel/oura.md) a [Garmin párování](../uzivatel/garmin-parovani.md). Úplné algoritmy cloudových služeb a widgetového příjmu mají další samostatné podmínky; tento přezkum tří plánovaných obálek je nepovažuje za novou zkoušku poskytovatele.

[Úplná serverová cesta Libre](libre-server.md) doplňuje výběr osoby, cache, parser a transakce. Prázdný graf může vrátit ok a obnovit referenční čas dohledu bez nového měření.


## Časování a platnost Oury

Zdrojový backend 1.41.0 používá jednu smyčku s třicetiminutovým čekáním po práci a plným slotem po každých dvanácti pokusech. Obsazený zámek a chyba slot spotřebují. Původní nasazená 1.40.1 měla šestihodinové čekání po každém plném průchodu; nasazení nové kadence není doloženo. [Přesné podmínky, časová okna a mobilní návrat](oura-synchronizace.md) jsou ověřeny 107 serverovými a 58 mobilními kontrolami.

## Zarovnání Dexcomu

[Přesný vzorec a pomocný dotaz](dexcom-zarovnani.md) doplňují 29 nových izolovaných případů. Po hlavní práci se bere nejnovější uložený čas za každé aktivní připojení; dotaz je mimo sběrný zámek a nemá stejný User.is_active filtr jako výběr pro synchronizaci. Výsledek je jediná prodleva celého dalšího tiku. Nominální interval_sec=300 v registru úloh se tím nemění. Doplněk neprovádí vlastní zarovnání plánovače hodinek a jeho skutečný vliv na zpoždění dat není nativně změřený.
