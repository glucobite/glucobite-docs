# Export jídel, reportová schémata a audit

Vlastník oblasti: backend a datové kontrakty. Stav: přezkoumaný aktuální pracovní kód 24.10.2026, bez nového dokladu nasazení. [Individuální reference](../reference/backend/export-audit-kontrakty.md) · [Technická příručka](README.md). Vybrané pomocné funkce mají [izolované RAM důkazy](overeni-tep-cas-export.md);SQL a HTTP průchody tím ověřeny nejsou.

## Dvě různé exportní cesty

`main.py:174` registruje raw meal-event GET `/api/v1/export/meal-events` z routers/export.py. `schemas/export.py` ale obsahuje i body a preflight modely jiného report routeru: GET `/export/unused-sources-with-data` a POST `/export/generate`. Sdílené jméno modulu neznamená shodný payload, feature flag nebo stejný způsob potvrzení.

Přečtená mobilní ExportPage používá report generate a dialog pro nepoužívané zdroje. V hledání nebyl nalezen vlastní aktivní mobilní caller přesného raw meal GET. ExportRequest se svým 90d validátorem také nebyl nalezen jako aktivně konstruovaný/importovaný model; raw route má samostatné Query parametry a stejné kontroly přímo v těle.

## Raw meal GET: flag, rozsah a odpověď

Route vyžaduje autentizovaného current_user, format enum json/csv a aware from/to Query(aliasy from/to). Samotný endpoint kontroluje settings.enable_export; false vrátí 403 insufficient_permissions. Skutečný runtime flag/config se nečetl. Pak from>=to vrací 400 a rozdíl>timedelta(days=90) vrací 400 export_range_too_large. Rovných 90d projde; prázdný interval ne.

ExportService sama flag, aware typ nebo 90d mez nekontroluje. Přímý interní caller by musel tyto předpoklady zajistit sám; anotace fmt není runtime enum validátor a každá non-json hodnota skončí v CSV větvi. Aktuální nalezený service caller je jen raw route.

Response obsahuje media_type application/json nebo text/csv a Content-Disposition attachment s `glucobite_export_{from_dt.date()}_{to_dt.date()}.json/csv`. Jde o paměťový obsah, ne streamování nebo vytvořený serverový soubor. Filename používá datumové části původních request datetime; serializer času se také výslovně nepřepíná do UTC. Sestavená Response neprokazuje dokončení klientského downloadu.

## Načítání, strop a audit počtu

Repo filtruje explicitní user_id, deleted_at IS NULL a obě timestamp meze inclusive. Service volá přesně page 1/page_size 10000. Proto načte nejvýše 10000 eventů a další stránky nedoplňuje, ani když total hlásí vyšší počet. Časové 90d omezení není strop počtu událostí. Dodané pořadí je timestamp DESC bez dalšího id tiebreakeru.

Count a page jsou dva dotazy bez vlastního společného snapshot locku. Total je počet shodných řádků v count, ne nutně len(events). Audit new_value.count i logger count používají total. Případný rozdíl proti obsahu není klientovi raw response oznámen samostatným has_more nebo truncated polem.

Po čtení service zapíše action export.downloaded s format, total a from/to text, commitne a zapíše log export.generated. Až potom serializuje JSON/CSV. Název action proto nedokazuje dokončenou serializaci nebo doručení; render chyba může následovat po uloženém auditu. Stejná session se používá pro repo i audit.

## Formáty a nutriční snapshot

| Pole | Jednotka a původ |
|---|---|
| id, timestamp, meal_name, category | Uložená event identita/čas a čitelné snapshot názvy. |
| portion_value, portion_unit | Původní číslo a uložená jednotka porce; export nic nepřepočítává. |
| note, source | Uložený text a zdrojový štítek, bez redakční logiky helperu. |
| nutrition_carbs_g, protein_g, fat_g, fiber_g | Uložené gramy za snědenou porci. |
| nutrition_kcal, nutrition_source | Uložená energie kcal a provenance snapshotu; ne nový výpočet katalogu. |

JSON má 8 základních klíčů a 6 přidaných nutrition klíčů. Render používá isoformat, ensure_ascii=False, indent 2 a uložené hodnoty; nutrition atribut absent/None dá JSON null, ne 0. Všechna events a pak celý JSON string jsou v paměti. Helper nemá vlastní konverzi neznámých typů nebo finite guard.

CSV používá stejných 14 sloupců, 6 nutrition sloupců na konci. I bez events vrátí hlavičku. Category/note falsey přejdou na prázdný string a nutrition None/absent na prázdnou buňku; skutečná 0 zůstane 0. Prázdná buňka tak nerozlišuje null a původní empty text. Standardní DictWriter řeší CSV quoting, nikoli zvláštní sanitizaci spreadsheet formula prefixů; žádný spreadsheet se neotvíral nebo neprováděl.

Obě cesty pouze kopírují snapshot. Neobnovují stará data z aktuálního katalogu, neexportují nutrition_snapshot_at a neposkytují klinický důkaz správnosti nutričních čísel. [Modelový kontext](../medicina/vyziva-snimky.md) je zachovaný odděleně.

## Sdílená reportová schémata a skutečné callery

UnusedSourceWithData je prostý model key, label, intent, days_with_data; schema samo neověřuje registry key, enum intent nebo kladný počet. Reportový preflight caller vybírá nepoužívané zdroje s daty přes wearable registr. UnusedSourcesWithDataResponse má sources default[]; prázdno může znamenat nic k nabídnutí i fail-soft chybu callera. Není to univerzální důkaz absence dat.

ExportGenerateBody má exclude_sources default[], sharing_acknowledged nullable bool a sharing_ack_client nullable str max 32; extra pole ignoruje. Neznámé JSON pole se ignoruje v modelu, ale neznámý source key odmítne skutečný helper _validate_exclude_sources s 422 a normalizuje duplicitní klíče podle registry pořadí. Vynechání se váže jen na konkrétní report token, ne trvalou uživatelskou preferenci.

Schema samo nevynucuje potvrzení. Reportový caller před token zápisem rozliší False→422, True→předané serverové now, None/chybějící body→neznámé potvrzení a warning. _kdo_potvrdil vrátí trim klientskou verzi jen s nenulovým potvrzovacím časem, jinak None. To je kontrakt implementace a self-report verze klienta, nikoli nezávislé ověření znění UI nebo právní závěr.

Mobil buildGenerateBodyForDecision posílá povinný acknowledged argument, případnou trim verzi a exclude_sources jen při exclude s neprázdným seznamem. Přečtená stránka exportu tyto hodnoty opravdu odesílá do `/export/generate`. Celý report router a jeho token/render funkce jsou již přijatý kontext; nevznikají jejich nové karty nebo runtime důkazy.

## Audit: flush není samostatný commit

AuditService je tenký wrapper. Konstruktor vytvoří AuditRepository nad caller session. Log předá action, user/entity, old/new, IP/UA beze změny, awaitne create a zahodí vrácený ORM entry. Repo.create udělá add a flush, žádný commit, rollback nebo savepoint. Flush se týká sdílené session; trvalost určuje caller transakce.

Action se neporovnává s modelovým AUDIT_ACTIONS seznamem, volné JSON snapshoty se zde nešifrují/redigují a vstupní délky se nevalidují proti DB políčkům. To jsou hranice interního API, ne doklad konkrétního vadného záznamu. Žádná audit data, IP, uživatel nebo log nebyly čteny.

AuditRepository používají také AuthService a přímý IOB caller. AuditService se používá v dalších meal/glucose/insulin/sync/consent/data-subject a report cestách;callsite evidence uchovává jen skutečně nalezené source řádky a netvrdí nové plné review všech jejich modulů.

List_by_entity filtruje jen entity_type/entity_id, limit default 50, bez user predikátu; list_by_user explicitní user_id, limit default 100. Oba řadí created_at DESC, bez cursoru nebo id tiebreakeru a bez vlastní autorizace/mezí argumentu limit. V type-resolved nalezených AuditRepository callerech se jejich aktivní volání neprokázalo; stejnojmenné metody jiných repos nejsou důkazem použití. Kdo je použije, musí zajistit odpovídající autorizaci mimo repo.

Z existence create/read metod a komentáře NEVER delete neplyne DB-enforced immutable trail nebo potvrzení úplnosti všech povinných událostí. Exportní audit action je evidence požadavku/načtení podle aktuálního kódu, nikoli ACK úspěšného stažení nebo přijetí lékařem.


## Samostatné technické karty pravidel

Následující identity popisují jednotlivé kontrakty, ne nové klinicky ověřené algoritmy. Stav jednotlivých příkladů je uveden u karty. Vybrané deduplikační,časové a formátovací větve mají izolované RAM důkazy;ostatní kontrakty zůstávají zdrojové.

<a id="calc-meal-export-range"></a>
### Povolený časový rozsah exportu jídel

**ID `CALC-MEAL-EXPORT-RANGE`.** Vstupy a jednotky: Dva aware datetime údaje; jejich porovnání a rozdíl typu Python timedelta.. Přesný předpis: `from_dt<to_dt AND (to_dt-from_dt)<=timedelta(days=90)`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Kontroly jsou samostatně v route a nepoužitém modelu. Přímé volání služby je samo nevynucuje. Nový HTTP průchod nebyl vykonán.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: from==to je odmítnuto; rozdíl přesně 90d projde,90d+1s ne. Route a nepoužitý model mají oddělené kontroly; samotná service je nevynucuje. Statické odvození, nikoli HTTP test.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-meal-export-page-count"></a>
### Exportní stránka versus auditovaný počet

**ID `CALC-MEAL-EXPORT-PAGE-COUNT`.** Vstupy a jednotky: Počet vrácených řádků, celkový počet z odděleného count dotazu a dvě časové meze včetně.. Přesný předpis: `events=repo(page=1,page_size=10000,from>=inclusive,to<=inclusive);audit_count=total_count_query`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Count a stránka nejsou jedním vlastním atomickým snímkem. Auditovaný počet nepotvrzuje úplnost obsahu nebo dokončení stažení.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: Při total 10001 a len(events)10000 se serializuje 10000 a audituje 10001. To je podmíněný zdrojový příklad, nikoli tvrzení o existujících datech. Empty export může stále vytvořit CSV hlavičku.

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.

<a id="calc-meal-export-nutrition-representation"></a>
### Výživa ve formátech exportu

**ID `CALC-MEAL-EXPORT-NUTRITION-REPRESENTATION`.** Vstupy a jednotky: Sacharidy, bílkoviny, tuk a vláknina v gramech, energie v kcal a text zdroje za snědenou porci.. Přesný předpis: `copy6nutrition fields;None→JSONnull or CSVempty;0→0;no recomputation`. Kroky a pořadí jsou vyložené výše a v individuální referenci.

Meze, chybějící data a interpretace: Převádí se uložený snímek, bez nového výpočtu katalogu. Prázdná CSV buňka a skutečná nula mají rozdílný význam. Nejde o důkaz klinické správnosti živin.. Pravidlo neověřuje fyzickou přesnost měření nebo dokončení přenosu.

Příklady a stav ověření: 6 izolovaných RAM případů ověřilo prázdné formáty,JSON null/0,CSV prázdno/0 a quoting,Unicode,původní ISO offset a chybějící povinné atributy. Výběr stránky,audit a download tím ověřeny nejsou. [Rozsah a konkrétní případy](overeni-tep-cas-export.md).

Autorita: aktuální vlastní implementace v dokumentovaném snímku. Externí klinický zdroj pro tyto aplikační meze se netvrdí; odborné převzetí neproběhlo.
