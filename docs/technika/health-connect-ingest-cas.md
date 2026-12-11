# Health Connect: příjem, deduplikace a časové kontrakty

Vlastník oblasti: backend a datové kontrakty. Stav: přezkoumaný aktuální pracovní kód 24.10.2026, bez nového dokladu nasazení. [Individuální reference](../reference/backend/health-connect-ingest-cas.md) · [Technická příručka](README.md). Vybrané pomocné funkce mají [izolované RAM důkazy](overeni-tep-cas-export.md);SQL a HTTP průchody tím ověřeny nejsou.

## Aktivní tok a modelová identita

`main.py:185` registruje `/api/v1/health-connect`. Backend nepulluje Health Connect z telefonu nebo cloudového účtu; přijímá již agregovaný denní payload a bodovou řadu z mobilu. HealthConnectService.syncDailyToServer a syncHRTimelineToServer jsou skutečné HTTP callery. Injection je napojuje také do upload callbacků HealthConnectForegroundSync; Garmin dashboard je volá při načtení/refresh. HRDataPoint.toJson odesílá timestamp v UTC ISO.

Čtený foreground caller posílá denní souhrn, potom HR po dávkách, ukončí stránkování při první neúspěšné dávce a výsledek HR nepoužije jako podmínku úspěchu souhrnu. Pro doplňované dny je HR obdobně best-effort. To je caller hranice, nikoli nový mobilní semantic/runtime proof nebo garance platformových HC oprávnění/retence. Server nemá pro tyto endpointy vlastní periodický provider fetch.

Denní identita je `(user_id,date)`, HR identita `(user_id,timestamp)`. [Modely a migrace 0007/0008](../api/operace/health_connect.md) jsou deklarované schéma, nikoli aplikovaná DB změna. Tři již přijaté model/finite karty zůstávají zachované.

## Veřejné API a validační meze

| Cesta | Přesná hlavní hranice |
|---|---|
| POST `/daily` | HealthConnectDailyCreate; atomický PostgreSQL upsert a COALESCE nullable polí. Den bez jediné měřené hodnoty se v současném kódu repozitáře neuloží ([`status=empty`](#prazdny-den)). |
| GET `/daily/{date}` | Parse date textu v těle; přesný user+date SELECT, chybějící row 404. |
| GET `/daily?days=30` | days 1–365; dolní mez today(user zone)-days včetně, bez horní meze/LIMIT. |
| POST `/heart-rate-batch` | Nejvýše 2000 bodů, prázdné pole platné; batch date je povinný text, ale route jej nepoužije. |
| GET `/heart-rate?hours=24` | hours 1–168; UTC dolní časová mez, vzestupné pořadí, bez upper bound nebo page/limit. |

Všude je current_user auth a DB session; oba POSTy mají souhlasovou dependency THIRD_PARTY_INTEGRATIONS. Vynucení záleží na config flagu, jeho runtime hodnota se nečetla. GETy ji nemají.

Daily schema má plain date:str bez formátového validátoru; date.fromisoformat běží až v route a ValueError zde není zachycen. Pole steps/calories/sleep seconds a daily HR jsou nullable int bez pozitivních/range mezí; avg_spo2 je finite float bez percent range. Source je volný str s default health_connect a data_sources volný nullable str, bez schema max délky proti DB 50/500. Chyby DB nebo nevalidní datum nejsou zde přeloženy na vlastní endpoint odpověď.

Jednotky názvů a mobilního mapování: sleep pole jsou sekundy, HR je bpm, steps počet, calories denní klientské číslo a avg_spo2 saturace dodaná mobilním agregátorem. Server tyto jednotky nepřepočítává a neověřuje skutečný měřicí původ nebo fyziologickou pravdivost hodnot. HRPoint má 20–300 bpm, source max 100 a AwareDatetime; tato přísnější mez se nevztahuje automaticky na daily resting/avg HR.

## Denní COALESCE merge a null

Save_daily používá model_dump(exclude={date}), takže payload obsahuje i defaulty a None neuvedených optional polí. Nový řádek dostane všechna tato data. Při konfliktu nullable pole dostanou COALESCE(excluded.field,old.field); source se přepíše vždy excluded.source a updated_at na aktuální serverový UTC čas.

None tedy při aktualizaci uchová starou hodnotu, ale nula nebo prázdný string ji přepíší. Komentář „neprázdné“ v tomto kontextu znamená non-null, nikoli nonzero/nonblank. API nemá explicitní clear mechanismus pro nulování staré metriky na null. Vypuštěný source má default health_connect a také může přepsat starý source.

Jeden SQL upsert řeší identitu při souběhu; není to merge podle měřicího času, klientské revision nebo source preference. Novější request s nenulovým starým číslem může přepsat dřívější údaj. Zopakování payloadu mění updated_at. Přijetí souhrnu není důkaz úplného dne nebo nově naměřených dat.

<a id="prazdny-den"></a>
### Den bez jediné hodnoty (N19)

Současný kód v repozitáři (run5, změna N19) před upsertem zkontroluje devět měřených polí `HC_DAILY_METRIKY`: kroky, celkový, hluboký, REM a lehký spánek, klidový a průměrný tep, saturaci a kalorie. Když jsou všechna null, route vrátí HTTP 200 s `{"status": "empty", "date": …}` a do databáze nic nezapíše. Typicky jde o telefon bez oprávnění Health Connectu, jehož čtení všech skupin selže. Pole `source`, `data_sources` ani časové údaje den s daty nezakládají. Backend 1.52.0, nasazený 30. října 2026, tuto kontrolu neměl a takový den ukládal jako řádek se samými null. Kontrolu přinesl backend 1.53.0, nasazený 1. listopadu 2026; viz [změny v repozitáři po 30. říjnu](../zmeny/vydani.md#run5-nenasazeno).

Chybějící hodnota se tím nemění na nulu. Nula je hodnota: `steps=0` se uloží a den se počítá jako den s daty. Částečný den s jedinou vyplněnou metrikou se uloží také, ostatní pole zůstanou null a pozdější zápis je přes COALESCE doplní. Prázdný požadavek na už existující den nezmění nic, ani `updated_at`, `source` ani ne-null text `data_sources` včetně prázdného řetězce, které by dřívější upsert přepsal.

Řádky se samými null uložené před touto změnou v databázi zůstávají; žádná migrace je nemaže. Počty dní s daty, záložní objem kvality dat, pokrytí a kotva pacientského dohledu je podmínkou [`hc_den_ma_hodnotu`](../reference/backend/health-connect-ingest-cas.md#SYMBOL-afbd34e7ca0ca993) přeskočí. GET `/daily` a `/daily/{date}` je dál vracejí jako položky se samými null: přesné GET takového starého dne dá 200, nový prázdný den nevznikne a dá 404. Dohledový přehled platformy bere čas posledního příjmu z `created_at` bez tohoto filtru.

Mobil v repozitáři (commit `1d4fc0e2`) prázdný den sám neodesílá. Vydané APK 1.41.0+55 jej odesílá při synchronizaci dnešního dne a při přímém volání `syncDailyToServer`; doplňování starších dnů prázdné dny vynechávalo už dříve. Od serveru s N19 dostane úspěšnou odpověď `empty`. Projektové testy N19 jsou zapsané v commitu; dokumentace je nespouštěla. Mobilní pravidlo ale za hodnotu považuje i neprázdnou řadu tepu, kterou denní souhrn nepřenáší; den jen s řadou tepu proto souhrn se samými null odešle a dostane `empty` ([foreground synchronizace](health-connect-popredi.md#prazdny-dnesek)).

## HR: přesný čas, výběr vítěze a dvě úrovně dedupu

Helper ensure_utc odmítne tzinfo=None a převede čas na UTC. Dedup se provádí přes přesný datetime včetně sekund a zlomků; není zde floor na minutu. Dva různé časy v téže minutě se nesloučí. Čtený mobilní producer rovněž staví timeline z přesných p.dateFrom. Komentáře o minutě jsou předpoklad kadence, nikoli serverový bucket kontrakt.

Helper normalizuje source pomocí str/strip, prázdné na None, bez lowercase. Spočte četnost každého named source ve všech vstupních bodech, včetně duplicit. Kandidáty řadí podle `(-count,source_text,index)`; None má count=-1, takže jde za named zdroje. První kandidát každého timestampu vyhraje. Klíč neobsahuje HR hodnotu nebo uživatelskou wearable preferenci.

Při shodném named source a konfliktních HR na tentýž čas rozhoduje původní index. Tvrzení docstringu o úplné nezávislosti na pořadí je proto příliš široké. Jiný počet okolních bodů stejného source nebo rozdělení do requestů také může změnit in-batch vítěze. Jde o statický kontrakt, ne reprodukovaný incident.

Každý další bod stejného času se stejným HR jako zvolený vítěz zvýší exact_duplicates, s jiným HR conflicts. „Exact“ zde neznamená shodný source nebo celý objekt; konflikty se nepočítají jako počet odlišných hodnot mezi všemi poraženými. Výsledek se nakonec řadí podle UTC timestampu samostatnou lambda, která už vítěze nevolí.

Route vloží winners jedním bulk INSERT ON CONFLICT(user,timestamp) DO NOTHING a RETURNING id. Saved je počet returned řádků, skipped=počet všech vstupních bodů-saved. V odpovědi jsou zvlášť in-batch exact/conflict počty. Již uložená identita se nepřepíše, ani když nová dávka preferuje jiný source nebo přináší jinou HR hodnotu. Rozdíl proti DB se na conflict hodnotu neporovnává; in_batch_conflicts není counter takových kolizí. Není zde per-item SQL reject/savepoint cesta.

Batch date se nepoužívá k filtrování nebo partitioningu. HR body mohou překročit deklarovaný den i aktuální now; schema/route nemají future timestamp guard. GET timeline má také pouze lower bound. Validace jednoho HRPoint může odmítnout request ještě před route; helper s libovolnými ručními objekty může vyhodit atributové/převodní/timezone chyby jako celek.

## Source priority je oddělená rozhodovací vrstva

Počty source v HR dedupu nejsou preference uživatele. Daily ingest preference nečte a v payloadu jen uloží source/data_sources. Čtený wearable_source_priority.priority_for a resolve_daily používají vlastní pořadí metrik při následném výběru ze zdrojů. Z jednoho in-batch vítěze proto nevyvozujeme univerzální prioritu HC proti Garmin/Oura ani pravidlo všech statistik. Tento blok nemění jejich přijaté karty.

## Časové helpery: co opravdu znamená Prague

| Funkce | Přesný kontrakt |
|---|---|
| now_utc | Samostatný wall-clock snapshot aware UTC, bez monotonic garance. |
| safe_zoneinfo | Truthy jméno→ZoneInfo; při Exception fallback na dodaný default nebo module Europe/Prague. Nehlásí použití fallbacku. |
| resolve_user_timezone | SELECT profile.timezone, pak profil→settings.tz→Praha. DB/import/config chyby nepolyká. Config fallback argument se čte i při platném profilu. |
| today_prague | Dnešní date ve výslovně dodaném pásmu, jen bez něj Praha. |
| prague_date_range_to_utc | Lokální start 00:00:00 a end 23:59:59 převede do UTC; konec nemá poslední mikrosekundy a není následující půlnoc. |
| ensure_utc | Test tzinfo=None→ValueError, jinak astimezone UTC; naive hodiny nepřeznačuje. |
| to_prague | ensure_utc a převod do dodaného pásma/default Prahy. |
| format_for_ha | Lokální `%Y-%m-%d %H:%M:%S`, bez offsetu/pásma/zlomků. Aktivní přímý caller nenalezen. |
| format_for_display | Lokální `%d.%m.%Y %H:%M`, bez offsetu/pásma/sekund; main.last_meal volá bez user tz. |

Kalendářní range může při DST trvat jinak než N×24h. Helper neověřuje pořadí date hranic ani nedoplňuje vlastní rozhodnutí pro neexistující/dvojznačnou lokální půlnoc. Formátovaný lokální text bez offsetu není canonical wire identity a může být při návratu hodin nejednoznačný. Parametr tz a skutečný caller jsou proto součástí každé karty, ne závěr odvozený jen z názvu.

Auth service a meal event používají now_utc pro vlastní časové kotvy; Oura používá calendar range pro své okno; statistiky/reporty/wearables a další služby volají per-user resolver. Callsite evidence zachovává nalezené řádky a neslibuje celé body nesouvisejících modulů. Stará Oura karta ani její runtime důkazy se tímto blokem nepřehrávají nebo nenahrazují.


## Samostatné technické karty pravidel

Následující identity popisují jednotlivé kontrakty, ne nové klinicky ověřené algoritmy. Stav jednotlivých příkladů je uveden u karty. Vybrané deduplikační,časové a formátovací větve mají izolované RAM důkazy;ostatní kontrakty zůstávají zdrojové.

<a id="calc-hc-daily-merge"></a>
### Denní slučování nullable metrik

**ID `CALC-HC-DAILY-MERGE`.** Vstupy a jednotky: Kalendářní datum uživatele; kroky jako počet, spánek v sekundách, tep v bpm, saturace a kalorie v původních klientských jednotkách.. Přesný předpis: `allNull(HC_DAILY_METRIKY)→status=empty,bez zápisu; jinak newnullable=COALESCE(excluded.field,old.field);newsource=excluded.source;updated_at=servernowUTC`. Podmínka prázdného dne platí pro současný kód repozitáře (N19), ne pro nasazený 1.52.0. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Požadavek bez jediné měřené hodnoty nevytvoří řádek ani nezmění existující. Null uchová staré pole, nula a prázdný text je přepíší. Pořadí není určeno klientskou revizí. Nový SQL důkaz nebyl vykonán.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: Původní kroky 100, nové null →100; nové 0 →0. Všechna měřená pole null →`empty`, řádek nevznikne ani se nezmění. Starý source může nahradit i výchozí health_connect. Očekávání je odvozené z SQL výrazu, nebylo zde spuštěno.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-hc-hr-batch-priority"></a>
### Výběr tepu pro přesný okamžik

**ID `CALC-HC-HR-BATCH-PRIORITY`.** Vstupy a jednotky: Přesný UTC čas bodu, tep v bpm, text zdroje a počty bodů v právě přijaté dávce.. Přesný předpis: `priority=(-source_count,source_text,index),None_count=-1;total=kept+exact_duplicates+conflicts;winner per exact UTC timestamp`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Shodný zdroj a konfliktní tep rozliší původní index. Četnost zdroje zahrnuje i opakované vstupy. Výsledek není důkaz fyzické duplicity nebo pravidelné minutové kadence.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: 14 izolovaných RAM případů ověřilo prázdný vstup,přesný čas versus stejnou minutu,source četnost/tie/index,normalizaci a chybové vstupy. Nejde o SQL dedup nebo důkaz senzorové pravdivosti. [Rozsah a konkrétní případy](overeni-tep-cas-export.md).

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-hc-hr-saved-counts"></a>
### Počet nových a přeskočených tepových bodů

**ID `CALC-HC-HR-SAVED-COUNTS`.** Vstupy a jednotky: Celkový počet vstupních bodů a počet id skutečně vrácených příkazem INSERT.. Přesný předpis: `saved=len(RETURNING ids);skipped=input_total-saved`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Skipped slučuje poražené body dávky a již existující DB identity. Rozdílná hodnota proti starému DB řádku nemá samostatné počítadlo. Nový SQL důkaz nebyl vykonán.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: Ze3 vstupních bodů a1 vráceného INSERT id plyne saved 1/skipped2. Samotné skipped 2 nerozliší shodu s DB od poraženého bodu v dávce. Nejde o vykonaný SQL příklad.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-hc-history-lower-bounds"></a>
### Dolní meze historie a timeline

**ID `CALC-HC-HISTORY-LOWER-BOUNDS`.** Vstupy a jednotky: Kalendářní dny v pásmu uživatele u denních souhrnů; uplynulé hodiny od nynějšího UTC času u bodové timeline.. Přesný předpis: `sinceDate=today(userZone)-days;date>=sinceDate;HRsince=nowUTC-hours;timestamp>=HRsince`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Obě dolní meze jsou včetně. Horní mez a stránkovací strop chybějí; počet dní nebo hodin proto neurčuje přesný počet řádků.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: Dnes 24.10. a days 1 znamená date>=23.10., nikoli jen jeden řádek. Budoucí uložený den horní mez nevyloučí. Prázdná odpověď je platný seznam. Odvozeno ze zdroje, bez DB průchodu.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-local-date-range-utc"></a>
### Převod lokálního kalendářního rozsahu do UTC

**ID `CALC-LOCAL-DATE-RANGE-UTC`.** Vstupy a jednotky: Počáteční a koncové místní datum, zvolené časové pásmo; výstup tvoří dva aware UTC okamžiky.. Přesný předpis: `UTC(local(start,00:00:00,tz)),UTC(local(end,23:59:59,tz))`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Konec má přesnost na sekundy. Helper nepřidává vlastní rozhodnutí o dvojznačné či neexistující půlnoci a interval nemusí trvat násobek 24 hodin.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: 11 přiřazených izolovaných RAM případů ověřilo vybrané UTC/kalendářní a DST větve včetně konce 23:59:59,čtvrthodinového offsetu a obráceného rozsahu. DB/config resolver a neexistující půlnoci nebyly vykonány. [Rozsah a konkrétní případy](overeni-tep-cas-export.md).

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-hc-hr-input-boundaries"></a>
### Validační meze bodového tepu

**ID `CALC-HC-HR-INPUT-BOUNDARIES`.** Vstupy a jednotky: Tep v bpm, timestamp s pásmem, délka názvu zdroje ve znacích a počet vstupních bodů.. Přesný předpis: `timestamp aware;20<=HR_bpm<=300;source length<=100;0<=len(points)<=2000`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Jde o validační meze aplikace, nikoli klinická referenční pásma. Denní souhrnové položky tepu mají odlišný kontrakt. Pravdivost měření se tím neověří.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: 20 i300bpm jsou v deklarované mezi,19 a301 mimo ni; maximum 2000 vstupních bodů, prázdný seznam přípustný, naive timestamp odmítnut. Denní resting/avg HR má jiný kontrakt. Není to klinické referenční pásmo ani nově spuštěný modelový test.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.
