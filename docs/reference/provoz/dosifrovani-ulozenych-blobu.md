# Reference dodatečného šifrování uložených blobů

[Reference](../README.md) · [Aplikační záloha](zalohy-aplikace.md) · [Zálohy a obnova](../../provoz/zalohy.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md)

**Vlastník oblasti:** vývoj / správa serverového úložiště.  
**Dokumentovaný stav:** vlastní úplná četba `backend/scripts/encrypt_existing_blobs.py:1–167` z 6. listopadu 2026, `source-only`.  
**SHA-256:** `90e5debcea256b5c4cdeb1f6823eb41a4515cab84ea882d90bd104c7857b232d`, `5886 B`.  
**Stav ověření:** 12 ručních hraničních kontraktů `NOT_EXECUTED`; žádný běh skriptu, kryptografické operace, databáze ani skutečné přílohy.

Skript prochází dvě konkrétní modelová pole a soubory v nastaveném adresáři. Hodnoty, které importované rozpoznávací helpery neoznačí za již šifrované, může předat importovaným šifrovacím helperům. Předmětem této reference je pět vlastních funkcí, pořadí kroků, čítače a hranice částečného dokončení. Není to postup k jeho spuštění ani doklad provedeného dosifrování, rotace klíčů nebo bezpečnosti použité kryptografie.

Skutečné bloby, klíče, prostředí, databázové hodnoty, účty a připojovací údaje nebyly otevřeny. Implementace `settings`, modelů, SQLAlchemy, `AsyncSessionLocal`, šifrovacích a logovacích helperů zůstaly nepřečtené. Žádné příklady klíčů nebo provozních hodnot se zde neuvádějí. Vazba na [zálohy](../../provoz/zalohy.md) poskytuje kontext správy uložených dat; nepřebírá jejich doklady jako důkaz této operace.

<a id="local-pymodule-backend-scripts-encrypt-existing-blobs-py"></a>
## Modul, závislosti a vstupní režim

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/encrypt_existing_blobs.py`, původ `pracovni/registry/moduly-python.json#/365`. Je to modulový záznam, nikoli šestá funkce nebo nové kanonické ID.

Na úrovni modulu se importují rozhraní, volá `get_logger(__name__)` a nastaví `_PAGE = 500`. Import souboru tedy není popisován jako bez účinků; účinky importovaných modulů a loggeru nejsou touto četbou doložené. Vlastní vstupní větev `__main__` volá `main()`. Jiný místní caller `main` v souboru není.

| Vlastní datová větev | Přesný software vstup | Delegované rozhraní |
|---|---|---|
| První databázové pole | `AppEventLog`, atribut `payload` | `select`, `AsyncSessionLocal`, `is_encrypted_json`, `encrypt_json` |
| Druhé databázové pole | `ReportSnapshot`, atribut `metrics` | stejná rozhraní, volání až po první větvi |
| Soubory | atribut konfigurace `settings.upload_dir`; jeho hodnota se nečetla | `os.walk`, souborové I/O, `is_encrypted_bytes`, `encrypt_bytes`, `os.replace` |

Textový název posledního souhrnu hovoří o fotografiích, ale vlastní iterátor nefiltruje přípony ani typ obsahu: navštíví všechny souborové položky vrácené průchodem adresáře. Rozsah proto není doložen jako „jen obrázky“. Ochranné podmínky modelů, struktura šifrovaného formátu, odvozování a výběr klíče ani autentizace dat se zde neurčují podle jména helperu.

Režim bez `--apply` neprovádí vlastní přiřazení zašifrovaných hodnot, `commit` ani zápis a nahrazení souborů v níže uvedených větvích. Přesto čte databázové hodnoty, celé soubory a volá rozpoznávací i logovací rozhraní. Není to režim bez čtení citlivého úložiště ani důkaz nulových účinků nepřečtených závislostí. Konkrétní programový text „nic nezapisuje“ je proto třeba číst v této místní hranici.

<a id="symbol-61a9ec1864259e8b"></a>
## `_backfill_jsonb`: dávkový průchod jedním atributem

**ID:** `SYMBOL-61a9ec1864259e8b` · **Umístění:** řádky `56–87`.  
**Rozhraní:** asynchronní `_backfill_jsonb(session, model, attr: str, *, apply: bool) -> tuple[int, int]`.

Volajícím je `_run`; dvakrát předává tutéž session a různý model/atribut. Funkce očekává model s porovnatelným `id`, session s použitými query/commit/expunge rozhraními a řádky s požadovaným atributem. Typy a interní chování těchto objektů nebyly čteny. Vytvoření korutiny samo neprovádí dotaz; děje se při jejím vykonávání.

Začíná kurzorem `last_id = 0` a nulovými čítači. Opakovaný dotaz vybere `id > last_id`, vzestupně podle `id`, nejvýše `_PAGE` řádků. Prázdný výsledek ukončí smyčku. Každý neprázdný řádek nejprve posune kurzor na své `id` a zvýší `seen`; teprve pak se načte atribut přes `getattr`. Z této podmínky plyne, že vlastní průchod nezačíná na nulových nebo záporných ID. Nepřeskakuje podle offsetu a sám neuzamyká společný snímek celého průchodu.

`None` a hodnoty přijaté `is_encrypted_json(value)` se přeskočí. Ostatní zvyšují `changed`; při `apply=True` se teprve poté výsledek `encrypt_json(value)` přiřadí zpět do téhož atributu. Při `apply=False` se šifrovací helper `encrypt_json` v této větvi nevolá. Samotné přeskočení rozpoznávacím helperem nedokládá ověření integrity obsahu nebo jeho rotaci.

Po každé neprázdné dávce následuje buď `await session.commit()`, nebo `session.expunge_all()`. Commit proběhne v zápisovém režimu i tehdy, když byly všechny hodnoty dávky přeskočeny. `expunge_all` působí na session, ne jen na jednu zde vybranou položku; zde neznamená vlastní implementaci rollbacku. Prázdná závěrečná dávka již tuto větev neprovede.

**Návrat a čítače:** `(seen, changed)`. `seen` zahrnuje všechny navštívené řádky včetně `None` a již rozpoznaných hodnot; `changed` počítá kandidáty před případným šifrovacím voláním. V režimu bez zápisu je to odhad kandidátů z tohoto průchodu, nikoli počet uložených změn. Ani v zápisovém režimu není čítač kryptografickým ověřením výsledku.

**Chyby a trvalé účinky:** funkce nemá vlastní `try`, retry, explicitní rollback nebo obnovu předchozích dávek. Chyby dotazu, atributu, rozpoznání, šifrování, přiřazení, commitu nebo expunge se propagují. Předchozí úspěšné commity tím nejsou automaticky vráceny. Při výjimce se dvojice čítačů nevrací; tato reference neodvozuje cleanup transakce z nepřečtené session implementace.

<a id="symbol-6676f19b9e2c3831"></a>
## `_iter_files`: generátor cest

**ID:** `SYMBOL-6676f19b9e2c3831` · **Umístění:** řádky `90–93`.  
**Rozhraní:** `_iter_files(upload_dir: str)` vrací generátor cest; volá jej `_backfill_photos`.

Při iteraci projde trojice `root, _dirs, files` z `os.walk(upload_dir)` a pro každý název souboru vydá `os.path.join(root, fn)`. Samotné vytvoření generátoru ještě neprochází adresář. Nečte obsah, nepřidává vlastní řazení, nefiltruje přípony, šifrované názvy nebo dočasný suffix a nemění seznam `_dirs`.

Výsledkem jsou průběžně vydávané cesty, nikoli předem ověřený seznam fotografií. Vlastní tělo nic nezapisuje a nemá obsluhu chyb; konkrétní zacházení `os.walk` s přístupem či odkazy je delegované. Neprokazuje jednotný snímek měnícího se souborového stromu.

<a id="symbol-44ed891df0d6e37f"></a>
## `_backfill_photos`: přečtení a případné nahrazení souborů

**ID:** `SYMBOL-44ed891df0d6e37f` · **Umístění:** řádky `96–120`.  
**Rozhraní:** `_backfill_photos(upload_dir: str, *, apply: bool) -> tuple[int, int]`; volá ji `_run` po opuštění databázového kontextu.

Prázdný vstup nebo výsledek `not os.path.isdir(upload_dir)` vrátí `(0, 0)`. Tato dvojice nerozlišuje prázdnou konfiguraci a adresář, který neprošel tímto testem; není důkazem absence všech příloh nebo dokončené migrace úložiště.

Pro každou cestu z `_iter_files` otevře soubor jako `rb` a načte jej celý do paměti. Pouze tento blok otevření/čtení má `except OSError: continue`. Přeskočený nečitelný soubor nezvýší `seen` a vlastní tělo o něm netiskne dílčí hlášku. Jiné chyby průchodu nebo dalšího zpracování tato obsluha nepokrývá.

Po úspěšném čtení se zvýší `seen`. Pokud `is_encrypted_bytes(raw)` vrátí pravdu, soubor se přeskočí. Jinak se zvýší `changed`. Jen při `apply=True` se zavolá `encrypt_bytes(raw)`, výsledek zapíše do pevného odvozeného jména `<původní cesta>.enc.tmp` v režimu `wb` a pak `os.replace(tmp, fpath)` nahradí původní cestu.

**Výstup a chyby:** vrací `(seen, changed)`, kde `seen` znamená úspěšně přečtené soubory a `changed` kandidáty neoznačené rozpoznávacím helperem. Nejde o čítač všech cest ani nezávisle ověřených šifrovaných výstupů. Výjimka šifrování, otevření/zápisu dočasného souboru nebo nahrazení není zachycena; může přerušit další průchod.

Dočasné jméno není unikátní pro běh a `wb` může přepsat již existující soubor téhož jména. Vlastní iterátor takový pozůstatek nevylučuje z dalších vstupů. Výsledek `encrypt_bytes` musí být použitelný pro binární `write`; chybu typu rovněž neodchytává. Návratový počet z `write` zde výslovně neporovnává. Skript nemá vlastní úklid v `finally`, záložní kopii, ověření opětovným načtením, zámek, `fsync` nebo společnou transakci více souborů. Změny předchozích souborů se při pozdější chybě tímto tělem nevracejí. Volání `os.replace` proto není důkaz atomického provedení celé operace nebo odolnosti všech kroků proti výpadku.

<a id="symbol-4bc0bffccb070a87"></a>
## `_run`: pořadí databázových a souborových fází

**ID:** `SYMBOL-4bc0bffccb070a87` · **Umístění:** řádky `123–143`.  
**Rozhraní:** asynchronní `_run(apply: bool) -> None`; volá ji `main` přes `asyncio.run`.

Nejdřív vytiskne označení režimu. Uvnitř jednoho `async with AsyncSessionLocal()` postupně vyčká `_backfill_jsonb` pro `AppEventLog.payload` a poté pro `ReportSnapshot.metrics`. Jeden session kontext neznamená jednu nedělitelnou transakci: obě volané funkce potvrzují vlastní dávky. Žádný `wait_for_db` nebo jiný místní readiness krok v tomto těle není.

Až po úspěšném opuštění session kontextu zavolá synchronní `_backfill_photos(settings.upload_dir, apply=apply)`. Souborová fáze uvnitř této asynchronní funkce nemá vlastní `await` a její čekání na soubory blokuje tento řídicí tok. Výjimka opuštění session zabrání jejímu zahájení. Výjimka druhé tabulky nebo souborů však sama nevrací již potvrzené předchozí dávky.

Po dokončení všech tří fází vytiskne pro každou `videno` a `k_sifrovani`; v režimu bez zápisu přidá pevnou vysvětlující zprávu. Poté volá `logger.info` s eventem `d02.backfill.done`, `apply` a druhými členy tří dvojic čítačů jako `app_events`, `report_snapshots`, `photos`. Log tedy používá počty kandidátů, ne počty `seen`, a volá se v obou režimech. Účinek loggeru, jeho cíl a skutečné vytvoření protokolu zde nejsou doložené.

Při normálním doběhnutí vrací implicitně `None`. Nemá lokální obsluhu chyb nebo pokračování po chybě fáze. Souhrn i log leží až za všemi fázemi; jejich nepřítomnost proto neznamená, že nedošlo k žádnému dřívějšímu commitu či nahrazení souboru. Také výstup nebo logger mohou selhat po již provedených změnách.

<a id="symbol-468c0254ad07e906"></a>
## `main`: parser a podmínka zápisového režimu

**ID:** `SYMBOL-468c0254ad07e906` · **Umístění:** řádky `146–163`.  
**Rozhraní:** `main() -> None`, bez formálních parametrů; při případném spuštění parser čte argumenty procesu.

Vlastní `ArgumentParser` registruje jediný přepínač `--apply` s akcí `store_true`. Nepředaný přepínač znamená `False`; cesta ke složce ani hodnota klíče nemají v tomto parseru vlastní argument. Chyby parsování a standardní nápověda jsou chováním importovaného parseru, nikoli zde nově ověřeným CLI během.

Při `args.apply` a nepravdivém `settings.data_encryption_key` vyvolá `SystemExit` s pevnou zprávou ještě před `asyncio.run`. Zpráva jmenuje `DATA_ENCRYPTION_KEY` a fallback popisky `CREDENTIALS_ENCRYPTION_KEY` / `GARMIN_ENCRYPTION_KEY`; jde pouze o softwarová označení: toto tělo samo nedokládá implementaci jejich fallbacku. Neověřuje zde formát, délku nebo kryptografickou platnost klíče. Bez `--apply` se díky zkrácenému vyhodnocení nečte ani tento konfigurační atribut v podmínce, i když pozdější rozpoznávací helpery mohou mít vlastní nepřečtené předpoklady.

Po této kontrole předá `_run(args.apply)` do `asyncio.run`; výjimky dále neodchytává a nepřevádí je na vlastní návratové kódy. `main` nemá výslovný úspěšný číselný návrat, normálně vrací `None`. Entry guard volá přímo `main()`, nikoli `SystemExit(main())`.

## Co tento zdrojový doklad potvrzuje

Dokládá popsaný vlastní tok, rozhraní pěti funkcí, šest existujících inventárních klíčů a přesné hranice lokální obsluhy chyb. Současný hash odpovídá uloženému descriptoru `manifest-current.json#/files/631` z 23. října 2026; původní per-ID zachycení na tehdejší bajty však nebylo nezávisle navázáno. Historické rozsahy katalogu se zachovávají a žádný starší významový souhlas se automaticky nepřenáší.

Žádné záznamy ani přílohy nebyly v této práci migrovány. Nebyla ověřena skutečná dostupnost klíče, dešifrovatelnost, obnova, bezpečné mazání původních bajtů ani nasazení skriptu. Ruční kontrakty jsou `NOT_EXECUTED`; jde o vývojářskou referenci, ne provozní doporučení k provedení operace.
