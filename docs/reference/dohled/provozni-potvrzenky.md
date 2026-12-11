# Čteče provozních potvrzenek a testovací brány

[Reference](../README.md) · [Technický výklad](../../technika/dohled-provozni-potvrzenky.md) · [Systém](../../dohled/system.md)

Vlastník: provozní dohled a správce záloh. Reference zahrnuje čteče provozních potvrzenek a textové vysvětlení jejich stavů. Výběr jména TLS a sestavení důvodového popisku jsou doložené statickým čtením; prahy ostatních čtečů mají vlastní rozsah ověření. [Platnost vydání](../../zmeny/vydani.md).

## Modul `admin-dashboard/app/backup_status.py`

Od RUN10 B (`b1fae5e01`, 13. 11. 2026, V-7) je obecný popisek důvodu `not_mounted` ve slovníku `REASON_LABELS` psaný pro každou instalaci: buď záložní skript soubor ještě nikdy nezapsal, nebo soubor na serveru existuje, ale do kontejneru dohledu nedoletěl mountem, a čtenář má zkontrolovat připojené soubory ve skriptu nebo compose, kterým dohled spouští. Odkaz na `deploy/redeploy.sh` a slovo „kopie“ z něj zmizely. Vlastní popisky kopie na NAS, zálohy serveru a certifikátu (`_NAS_REASON_LABELS`, `_SERVER_BACKUP_REASON_LABELS`, `_CERT_REASON_LABELS`) se nezměnily. Konstanta `REASON_LABELS` nemá vlastní identitu. Funkce od `_parse_iso` dál leží o 4 řádky níž a karty níže uvádějí polohy na HEAD `087d726fa`.

<a id="symbol-eacd90db12781233"></a>
### `precti_denik`

**ID:** `SYMBOL-eacd90db12781233` · **Umístění:** `admin-dashboard/app/backup_status.py:115`

```python
precti_denik(path: 'str | Path | None') -> dict[str, object]
```

Přečte souhrnný deník posledních selhání provozního skriptu.

**Vstupy, výsledek, účinky a meze:** Path nebo None → mapa consecutive,last_error,failed_at. Bez cesty, při OSError/UnicodeDecodeError, neplatném JSON nebo jiném kořenovém typu vrátí tři None. Consecutive používá _int_or_none, poslední chyba musí být neprázdný string a failed_at string bez validace zde. None není počet 0. Konverze NaN/Infinity může mimo záchyt vyhodit; nejde o úplný schema validator. Čte pouze předaný soubor, žádný zápis. Používají read_status a samostatný test gate.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-2839133c8cc3beb0"></a>
### `selhani_po_potvrzence`

**ID:** `SYMBOL-2839133c8cc3beb0` · **Umístění:** `admin-dashboard/app/backup_status.py:153`

```python
selhani_po_potvrzence(denik: dict[str, object], finished: datetime | None) -> bool
```

Rozhodne, zda deník dokládá selhání novější než dokončení úspěšné práce.

**Vstupy, výsledek, účinky a meze:** Denik mapa a finished datetime nebo None → bool. Vyžaduje consecutive integer>=1, známý finished, parsovatelný failed_at a striktně failed_at>finished. Rovnost i starší chyba vrací False. Čerstvým dokladům tak starý nevymazaný deník nezhorší stav. Typ bool by prošel jako int při přímém volání, běžný precti_denik jej ale odmítá. Neomezuje čas selhání vůči now. Žádné účinky.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-1f54a48718b94660"></a>
### `_parse_iso`

**ID:** `SYMBOL-1f54a48718b94660` · **Umístění:** `admin-dashboard/app/backup_status.py:277`

```python
_parse_iso(value: object) -> datetime | None
```

Rozpozná ISO čas potvrzenky nebo deníku a doplní UTC k naivnímu času.

**Vstupy, výsledek, účinky a meze:** Nestr nebo prázdno→None, nahrazuje Z za+00:00, datetime.fromisoformat, ValueError→None. Vědomé pásmo zachová, naivní doplníUTC bez posunu. Nezkoumá, zda se událost opravdu stala. Používají všechny čteče a srovnání deníku.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-e82b9003c46b863c"></a>
### `_int_or_none`

**ID:** `SYMBOL-e82b9003c46b863c` · **Umístění:** `admin-dashboard/app/backup_status.py:289`

```python
_int_or_none(value: object) -> int | None
```

Převede numerické pole provozního dokladu na celé číslo.

**Vstupy, výsledek, účinky a meze:** Int nebo float mimo bool→int(value), jinak None. Float zkracuje k nule, proto nejde o přísnou validaci celých čísel. Záporné ponechá; NaN/Infinity mohou vyhodit ValueError/OverflowError. Používá read_status i precti_denik. Na rozdíl od gate helperu nezamítá zlomkový float.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-2ed86ab0c96547ae"></a>
### `read_status`

**ID:** `SYMBOL-2ed86ab0c96547ae` · **Umístění:** `admin-dashboard/app/backup_status.py:315`

```python
read_status(path: str | Path, *, stale_after_hours: float, now: datetime | None=None, required_positive: tuple[str, ...]=('db_bytes', 'uploads_bytes'), require_true: tuple[str, ...]=(), extra_keys: tuple[str, ...]=(), subject: str='kopie', log_path: str='', failures_path: 'str | Path | None'=None) -> dict[str, object]
```

Vyhodnotí společnou část potvrzenky zálohy podle času a vybraných polí.

**Vstupy, výsledek, účinky a meze:** Path, povinný stale_after_hours, volitelné now, required_positive default DB/uploads, require_true, extra_keys, subject/log a deník. Čtení/JSON/type/čas chyby→unknown s důvodem; prázdný soubor je unparseable. Přenese povolená pole, numerické přes _int_or_none, extras pouze bool/string/number. Věk <-1h→clock_skew bez age_hours. Jinak uloží round(age,2); rozhodování o stáří používá původní věk. Nejdříve require_true isTrue (encrypted→not_encrypted), pak přítomné nekladné required_positive→empty_artifact. Chybějící/typově odmítnuté velikostiNone se propustí. Stale strict>práh→error; kladný deník převádí na failing bez časového srovnání. U čerstvého dokladu failing jen při novějším selhání. Jinak ok/fresh. Early unknown větve deník nečtou. Vrací slovník s daty a label, čte soubory, nic nespouští. Některé neplatné numerické typy, extra pole a naivní now mohou uniknout výjimkou mimo try, přes široký docstring. Volá snapshot/cert/cleanup.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-21b19a775915c6d9"></a>
### `_labelled`

**ID:** `SYMBOL-21b19a775915c6d9` · **Umístění:** `admin-dashboard/app/backup_status.py:489`

```python
_labelled(result: dict[str, object], subject: str='kopie', log_path: str='') -> dict[str, object]
```

Doplní obecný český text k důvodu provozní potvrzenky.

**Vstupy, výsledek, účinky a meze:** Mutuje a vrací předaný result. Failing s failing_po_uspechu použije zvláštní větu, dosadí subject/log/počet/chybu/stáří na celé hodiny; fallback log je obecný. Neznámý důvod ponechá jako klíč. Formátovací KeyError/IndexError/ValueError vrátí nevyplněnou šablonu. Text sám nic neměří a některá tvrzení předpokládají korektního producenta potvrzenky.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-df2e64d3107d1fbd"></a>
### `choose_nas_copy`

**ID:** `SYMBOL-df2e64d3107d1fbd` · **Umístění:** `admin-dashboard/app/backup_status.py:552`

```python
choose_nas_copy(push: dict[str, object]) -> dict[str, object]
```

Připraví jedinou podporovanou větev NAS kopie pro stránku a hlídač.

**Vstupy, výsledek, účinky a meze:** Přijímá mapu výsledku push, dělá mělkou kopii. Mechanism=None při původním unknown, jinak push. Jen error/stale přeznačí na unknown; failing a další chyby zůstávají. Připojí push_path, push_state už po převodu a push_age_hours, pak NAS label. Nevybírá mezi push a pull, nečte NAS a nepřenáší soubory. Zachová technické podklady i u starého dokladu.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-234b09ad174c0ceb"></a>
### `_nas_labelled`

**ID:** `SYMBOL-234b09ad174c0ceb` · **Umístění:** `admin-dashboard/app/backup_status.py:635`

```python
_nas_labelled(result: dict[str, object]) -> dict[str, object]
```

Nahradí obecný popisek vlastním textem pro čerstvou nebo starou NAS kopii.

**Vstupy, výsledek, účinky a meze:** Mutuje result.reason_label jen při důvodu ve _NAS_REASON_LABELS, ostatní zachová. Čerstvý text odkazuje na kontrolu velikosti/gzip producenta; čteč ji znovu neprovádí. Používá choose_nas_copy.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-dd48da329c2ef2b6"></a>
### `_server_backup_labelled`

**ID:** `SYMBOL-dd48da329c2ef2b6` · **Umístění:** `admin-dashboard/app/backup_status.py:659`

```python
_server_backup_labelled(result: dict[str, object]) -> dict[str, object]
```

Doplní popisek čerstvé zálohy serveru.

**Vstupy, výsledek, účinky a meze:** Při fresh přepíše reason_label na tvrzení o rozšifrování a rozbalení. Nekontroluje pole verified ani režim quick/full. Proto stejnou silnou větu vrátí i pro podporované quick nebo syntetické verified=False. Jiný důvod ponechá. Čteč není důkazem skutečného ověření archivu.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-081d2607d987196e"></a>
### `read_cert_status`

**ID:** `SYMBOL-081d2607d987196e` · **Umístění:** `admin-dashboard/app/backup_status.py:667`

```python
read_cert_status(path: str | Path, *, now: datetime | None=None) -> dict[str, object]
```

Spojí stáří kontroly certifikátu s oznámenou platností, vydavatelem a ověřením.

**Vstupy, výsledek, účinky a meze:** Read_status s48h prahem, days_left jako kladná velikost a šesti extra poli, bez síťového měření. Předá warn_days21. Jiná ne-ok než stale se vrátí bez dalšího vyhodnocení. Chybějící ne-int days→unknown/no_days_left. Stale odečte floor(již round age_hours/24), nejméně 0, připojí days_left_extrapolated a stavunknown. U fresh verify_ok isFalse→verify_failed; neprázdný issuer musí case-insensitive obsahovat Let's Encrypt, jinak wrong_issuer; chybějící issuer→no_issuer, bez explicitTrue verify→no_verify. Dnu<21 přebije remainingunknown na expiring_soon/stale, ale verify_failed/wrong_issuer se vrací dříve. Dny 0 už končí v read_status jako empty_artifact. Zdrojový práh a očekávaný issuer jsou pravidlo této instalace, nikoli obecné TLS doporučení. Zaokrouhlení stáří může odečíst další den těsně před celou 24h hranicí.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-05404ab33ebc2b35"></a>
### `_host_certifikatu`

**ID:** `SYMBOL-05404ab33ebc2b35` · **Umístění:** `admin-dashboard/app/backup_status.py:851–860`

```python
_host_certifikatu(result: dict[str, object]) -> str
```

**Účel:** Vybere jméno do důvodového textu certifikátu bez natvrdo zapsané domény vlastníka.

**Vstupy a předpoklady:** Slovník výsledku, zejména host. Úspěšná potvrzenka může host předat z read_status jako skalár; funkce sama žádný soubor potvrzenky neotvírá.

**Výstup:** Neprázdný string: přijatý host potvrzenky, normalizované prostředí nebo `<adresa-serveru>`.

**Postup a pravidla:** Nejprve importuje konfigurační pomocníky. Host převede str(result.get("host") or "").strip(). Neprázdný text přijme, pokud každý znak splní isalnum nebo je tečka či spojovník. Jinak vrátí verejny_host_serveru() nebo zástupnou konstantu.

**Vedlejší účinky:** Čtení vstupu a případné čtení prostředí přes helper; import konfiguračního modulu. Nepřepisuje result[host], neověřuje certifikát a nenavazuje spojení.

**Chyby a meze:** Filtr je pouze znakový, nikoli úplný DNS validátor: isalnum zahrnuje Unicode, samotná tečka či spojovník i číselný text projdou. Falsey hodnota 0 se ztratí před str, zatímco 123 se může stát hostem. Záložní env text stejným filtrem neprochází. Místní catch není.

**Volající a návaznosti:** _cert_labelled pro každý známý neprázdný popisek, i pokud daný text neobsahuje token {host}. Šablona system.html vybírá hlavičkové jméno jiným, jednodušším pořadím.

**Čas a souběh:** Synchronní volání; potvrzenka má přednost před momentálním env. Fallback nevyjadřuje čerstvost dokladu ani aktuální síťový stav.

**Platnost:** aktuální statické čtení 30. 10. 2026; tato jednotka nebyla nově spuštěna. Kódový stav není důkaz nasazení ani dostupnosti adresy.

<a id="symbol-b8301c592a1399e4"></a>
### `_cert_labelled`

**ID:** `SYMBOL-b8301c592a1399e4` · **Umístění:** `admin-dashboard/app/backup_status.py:863–868`

```python
_cert_labelled(result: dict[str, object]) -> dict[str, object]
```

**Účel:** Převede známý důvod TLS výsledku na certifikátový popisek a doplní do něj zvolené jméno serveru.

**Vstupy a předpoklady:** Mutovatelný výsledkový slovník s reason a případným host; slovník _CERT_REASON_LABELS určuje známé texty.

**Výstup:** Vrátí tentýž objekt výsledku; u známého neprázdného popisku změní jen reason_label.

**Postup a pravidla:** Vyhledá _CERT_REASON_LABELS.get(str(result.get("reason"))). Při truthy textu vyhodnotí _host_certifikatu(result) a nahradí všechny doslovné {host} přes replace. U neznámého důvodu zachová dosavadní reason_label.

**Vedlejší účinky:** Mutuje reason_label; helper může číst env. Nemění state, reason, days_left, issuer ani původní host. Lokálně nečte soubor a nezahajuje TLS měření.

**Chyby a meze:** Bez vlastního catch. Výběr hostu se vyhodnotí i pro známý text bez placeholderu. Název v popisku není důkaz správné konfigurace ani ověřeného aktuálního certifikátu.

**Volající a návaznosti:** read_cert_status ve svých návratových větvích; přes snapshot a _backup_files je popisek použitý na Systému i u provozního hlídače. Čteč a jeho prahy zde nejsou znovu převzaté.

**Čas a souběh:** Synchronní doplnění textu. Případný časový stav certifikátu byl stanoven upstream čtečem; tato funkce jej nepočítá.

**Platnost:** aktuální statické čtení 30. 10. 2026; tato jednotka nebyla nově spuštěna. Kódový stav není důkaz nasazení ani dostupnosti adresy.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-e8f3c0747c5e7e58"></a>
### `_cleanup_failing_labelled`

**ID:** `SYMBOL-e8f3c0747c5e7e58` · **Umístění:** `admin-dashboard/app/backup_status.py:891`

```python
_cleanup_failing_labelled(result: dict[str, object]) -> dict[str, object]
```

Zpřesní text doloženého selhání úklidu.

**Vstupy, výsledek, účinky a meze:** Pouze reason=failing; volí text podle failing_po_uspechu. Dosadí počet, poslední chybu, log a stáří zaokrouhlené na celé hodiny. Použije vlastní rod a význam úklidu; jiné stavy beze změny. Mutace předaného slovníku, žádné mazání dat.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-faba8db9fcf1d6d3"></a>
### `read_cleanup_status`

**ID:** `SYMBOL-faba8db9fcf1d6d3` · **Umístění:** `admin-dashboard/app/backup_status.py:908`

```python
read_cleanup_status(path: str | Path, *, now: datetime | None=None, failures_path: 'str | Path | None'=None) -> dict[str, object]
```

Vyhodnotí potvrzenku týdenního úklidu bez polí velikosti archivů.

**Vstupy, výsledek, účinky a meze:** Path, now a deník; deleguje read_status s prahem 180h, required_positive prázdné, subject úklid a jeho log. Pak přepíše failing text. Stale zůstáváerror, missingunknown. Nedokládá odstranění každého záznamu ani úspěch vnitřních operací, které producent chytil; ty popisuje provozní kapitola úklidu. Žádné spuštění úklidu.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-79c6ae04ef9192d9"></a>
### `snapshot`

**ID:** `SYMBOL-79c6ae04ef9192d9` · **Umístění:** `admin-dashboard/app/backup_status.py:979`

```python
snapshot(*, backup_path: str | Path, nas_copy_path: str | Path, server_backup_path: str | Path, cert_path: str | Path, cleanup_path: str | Path, now: datetime | None=None, nas_copy_failures_path: 'str | Path | None'=None, server_backup_failures_path: 'str | Path | None'=None, cleanup_failures_path: 'str | Path | None'=None) -> dict[str, dict[str, object]]
```

Složí pět provozních dokladů ve stejném pořadí pro Systém i hlídač.

**Vstupy, výsledek, účinky a meze:** Keyword cesty pro hlavní zálohu,NAS,server,cert,úklid a volitelné tři deníky; now předá všem. Vrátí backup,backup_nas,server_backup,cert,cleanup. Hlavní 36h bezdeníku, NAS52h s choose_nas_copy, server 52h s docker_root_bytes kladným pokud přítomný a encrypted isTrue, extras SERVER_BACKUP_KEYS; cert 48h a úklid 180h. Server verified je pouze přenesené pole, nikoli podmínka zelené. Test gate není součástí. Sekvenčně čte cesty; výjimka nepokrytá čtečem může přerušit celé skládání. Neprovádí backup,certcheck ani webhook.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

## Modul `admin-dashboard/app/test_gate_status.py`

<a id="symbol-dc39dc2afd28fe6f"></a>
### `_parse_iso`

**ID:** `SYMBOL-dc39dc2afd28fe6f` · **Umístění:** `admin-dashboard/app/test_gate_status.py:115`

```python
_parse_iso(value: object) -> datetime | None
```

Převede čas kdy z dokladu testovací brány na datetime.

**Vstupy, výsledek, účinky a meze:** Stejné rozpoznání ISO/Z a naivníhoUTC jako backup helper; nestr/prázdno/chyba→None. Čteč používá pro stáří běhu, nikoli porovnání skutečného nasazeného commitu.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-a9b0e21ea0bcfda3"></a>
### `_int_or_none`

**ID:** `SYMBOL-a9b0e21ea0bcfda3` · **Umístění:** `admin-dashboard/app/test_gate_status.py:127`

```python
_int_or_none(value: object) -> int | None
```

Přijme pouze celočíselný numerický počet testů nebo trvání.

**Vstupy, výsledek, účinky a meze:** Bool a nestr numerické texty odmítá, int vrací, float jen při is_integer, jinakNone. Záporné int ponechá; NaN/Infinity odmítne bez int převodu. Používá gate pro všechny counts a seconds, nezaručuje jejich součet nebo soulad se zelena.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-e6c8ef096cd6f376"></a>
### `_labelled`

**ID:** `SYMBOL-e6c8ef096cd6f376` · **Umístění:** `admin-dashboard/app/test_gate_status.py:138`

```python
_labelled(result: dict[str, object]) -> dict[str, object]
```

Sestaví text testové brány z jejího důvodu a posledního známého výsledku.

**Vstupy, výsledek, účinky a meze:** Mutuje result.reason_label, failing_po_behu přepne šablonu. True/False zelena vytvoří popis předchozího běhu, None neznámý. Commit zkrátí na 8 znaků, trvání round(seconds/60), neznámý důvod obecný text. Věta too_few používá globální TEST_GATE_MIN_PASSED100, nikoli result.min_passed: override tak může v textu uvádět jinou mez než výpočet. Formátovací chyby zachytí, ale tvorba hodnot včetně dělení trvání je před try. Při běžném read helperu trvání už numeric/None; libovolný přímý text může vyhodit. Text nic nenasazuje ani nespouští.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-ed819cb464a7bc40"></a>
### `read_test_gate_status`

**ID:** `SYMBOL-ed819cb464a7bc40` · **Umístění:** `admin-dashboard/app/test_gate_status.py:173`

```python
read_test_gate_status(path: str | Path, *, failures_path: str | Path | None=None, now: datetime | None=None, stale_after_hours: float=TEST_GATE_STALE_AFTER_HOURS, min_passed: int=TEST_GATE_MIN_PASSED) -> dict[str, object]
```

Přečte výsledek celé backendové testovací sady odděleně od pěti záloh/údržby.

**Vstupy, výsledek, účinky a meze:** Path, optional failures_path/now, stale 26h a min_passed100. Missing/unreadable/empty/unparseable se pokusí doplnit deníkem. Vyžaduje JSON objekt s časem kdy. Přenese stringcommit/rezim, boolzelena, přísné integercounts, seznam pouze string názvů. Věk <-1h→clock_skew včetně roundage bez deníku. U čerstvého dokladu novější selhání přebije výsledek. Stale strict>26→unknown s možností failuredeníku; jiný režim nežplna→unknown; zelenaFalse→error/red; chybějícíbool→unknown; prosloNone/nebo podmezí→unknown/too_few; jinakok/fresh. Nekontroluje soulad padlo/chyb/cervene ani součet sesbirano, důvěřuje explicitní zelena. Novější selhání se zobrazuje s posledním dokončeným během, nikoli přepsáním jeho čísel. Čte pouze předané soubory, nespojí commit s nasazením, nespouští testy ani webhook. Naivní now může vyhodit TypeError.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

<a id="symbol-3c85f3b03982f11d"></a>
### `_s_denikem`

**ID:** `SYMBOL-3c85f3b03982f11d` · **Umístění:** `admin-dashboard/app/test_gate_status.py:305`

```python
_s_denikem(result: dict[str, object], failures_path: str | Path | None) -> dict[str, object]
```

Doplní důkaz selhání nočního běhu, když jeho doklad chybí nebo zestárl.

**Vstupy, výsledek, účinky a meze:** Result a cesta deníku; precti_denik, consecutive int>=1→error/failing a kopie failurefields, jinak původníunknown. Na této náhradní cestě nevyžaduje čitelný failed_at ani porovnání s úspěchem. Nakonec _labelled. Odlišuje nedokončenou bránu od červené dokončené sady, ale neověřuje stáří samotného deníku.

**Souvislosti:** [Pravidla potvrzenek](../../technika/dohled-provozni-potvrzenky.md), [zálohy](../../provoz/zalohy.md), [úklid](../../provoz/uklid-dat.md), [testování](../../vyvoj/testovani.md), [stránka Systém](system-stranka.md) a [politika](pravidla.md).

