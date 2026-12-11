# Serverový stav a původ modelových karet

[Reference](../README.md) · [Technický výklad](../../technika/dohled-server-modely.md) · [Návod Modely](../../dohled/modely.md)

Vlastník: vývoj backendu a modelové evidence. Osm původních funkcí, 56 kontrol; přesná shoda čtyř připnutých manifestů. Runtime vstupy jsou syntetické. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-0fbd5db41e3606a2"></a>
### `get_model_a_status`

**ID:** `SYMBOL-0fbd5db41e3606a2` · **Umístění:** `backend/services/admin_dashboard_service.py:991`

```python
get_model_a_status(db: AsyncSession) -> dict
```

Spojí zapnutí stínového běhu, paměťový slot a poslední uložené pokusy Modelu A.

**Vstupy, výsledek, účinky a meze:** Čte settings.model_shadow_enabled, přítomnost mss._model_infer přes is not None a rolled_back v paměťovém stavu. Priorita: vypnuto→dormant, nenastavený MODEL_SHADOW_USER_ID→misconfigured (R3-5, 3. 11. 2026; podle komentáře kódu ho dohled vede mezi kritickými stavy), rollback→rolled_back, chybějící slot→dormant, jinak active. Bez ohledu na zapnutí provede dotazy na poslední řádek a maximum decision_at se status=ok pro UID ze shadow_user_id(). None zde není časným návratem: vstupuje jako NULL filtr do SQL. V úspěšných datech je reason=shadow_user_not_configured při UID None i při vypnutém flagu; při chybě celé sondy zůstává unknown bez tohoto nového reason. Šablona Modely reason přímo nevypisuje. Dotazy nemají _probe. Model ID a contract_version pocházejí z posledního řádku, nikoli introspekcí právě načteného slotu. Vrací model-a-status-v1, single_user_shadow a vždy serving_approved=False. Úspěch sondy dává obálku ok/fresh i při dormant či rolled_back. Jakákoli Exception v try vytvoří úplná unknown pole, enabled=None, ale serving stále False. Volá vlastní router a _card_model_a; nespouští inferenci, nenasazuje model a nemění rollback.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-30f0fe7406cf490f"></a>
### `_manifest_dir_candidates`

**ID:** `SYMBOL-30f0fe7406cf490f` · **Umístění:** `backend/services/admin_dashboard_service.py:1182`

```python
_manifest_dir_candidates()
```

Určí pořadí míst, kde smí služba hledat pevně pojmenované manifesty.

**Vstupy, výsledek, účinky a meze:** Nejdříve pravdivý settings.admin_dashboard_manifest_dir, potom repository docs odvozené z __file__, relativní docs a /app/docs. Nepoužívá cestu z HTTP požadavku ani glob. Prázdný override se vynechá, whitespace se neodstraňuje. Chyba odvození repo cesty přeskočí pouze tento kandidát; vytvoření override Path leží před try. Volá _verify_manifest; sama soubory nečte a nemění. Pořadí rozhoduje, který existující soubor zastíní ostatní.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-325b6b149288de1f"></a>
### `_verify_manifest`

**ID:** `SYMBOL-325b6b149288de1f` · **Umístění:** `backend/services/admin_dashboard_service.py:1197`

```python
_verify_manifest(key: str)
```

Ověří přesný otisk vybraného manifestu a vrátí jen povolená pole.

**Vstupy, výsledek, účinky a meze:** Key vybírá z _MANIFEST_ALLOWLIST filename, SHA-256, očekávanou verzi a pole. První kandidát s is_file vyhraje; chyby ověření existence přeskočí kandidáta. Chybějící/neudostupný soubor vrací manifest_not_found/manifest_unreadable. Přesná byte SHA shoda je před JSON parsingem. Hash mismatch nezkusí další adresář. UTF-8/JSON chyba→manifest_unparseable; očekávaná manifest_version při neshodě→manifest_version_mismatch. None verze tuto kontrolu vypne. Úspěch vrátí allowlist přes data.get, chybějící pole None. Není to úplný JSON schema validator: neznámý klíč nebo ověřený JSON list může vyvolat výjimku. Volají B/C karty, get_models ji zachytí. Žádný Markdown fallback, zápis, inference nebo klinické hodnocení.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-f800282e1a5de02c"></a>
### `_source`

**ID:** `SYMBOL-f800282e1a5de02c` · **Umístění:** `backend/services/admin_dashboard_service.py:1228`

```python
_source(kind, id_, as_of, hash_verified)
```

Zabalí druh, identitu, datum a stav ověření původu modelové karty.

**Vstupy, výsledek, účinky a meze:** Převezme kind,id_,as_of,hash_verified do čtyř stejnojmenných polí (id_→id). Neověřuje jejich typy, datum ani hash a nemá vedlejší účinky. Používají A/B/C karty; hodnotu hash_verified musí podložit volající. None u runtime není tvrzení o chybném manifestu, protože runtime karta není artefaktová.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-f4c21be648fb925f"></a>
### `_card_model_a`

**ID:** `SYMBOL-f4c21be648fb925f` · **Umístění:** `backend/services/admin_dashboard_service.py:1232`

```python
_card_model_a(db: AsyncSession) -> dict
```

Vytvoří kartu Modelu A z provozního statusu.

**Vstupy, výsledek, účinky a meze:** Await get_model_a_status, data or{}; gate pevně M4, verdict None, serving_approved=False. Deployment, model_id a contract_version přebírá z data. Původ má vždy kind=runtime, id=model-a-status-v1, as_of z obálky a hash_verified=None. Nepřenáší obálkový state ani freshness. Proto i neúspěšná sonda s deployment unknown zůstane runtime kartou; get_models ji neoznačí jako neověřený artefakt. Žádný výpočet konečného M4 verdiktu nebo přepnutí serving.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-1971319cadf57b13"></a>
### `_card_model_b`

**ID:** `SYMBOL-1971319cadf57b13` · **Umístění:** `backend/services/admin_dashboard_service.py:1248`

```python
_card_model_b() -> dict
```

Vytvoří historicky připnutou kartu M1 Modelu B.

**Vstupy, výsledek, účinky a meze:** _verify_manifest(model_b_m1). Neúspěch vrací neznámá hlavní pole, původ not_instrumented/hash False a bezpečný note s kategorií příčiny. Úspěch: gate M1, verdict None, verdict_state not_instrumented, deployment not_serving, serving_approved=bool projekčního pole a artefaktový původ s run_date. Vrací pouze ověřenou allowlist projekci. Nehledá novější M2 nebo jiné výzkumné soubory; tato karta není kompletní výzkumná časová osa. Současný připnutý manifest má serving False.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-9eaf00ffd5353640"></a>
### `_card_model_c`

**ID:** `SYMBOL-9eaf00ffd5353640` · **Umístění:** `backend/services/admin_dashboard_service.py:1271`

```python
_card_model_c() -> dict
```

Vytvoří kartu M3 a samostatně ověří zmrazení vývojové hypotézy Modelu C.

**Vstupy, výsledek, účinky a meze:** Vždy zavolá tři ověření: hlavní M3, M3-v2 a frozen hypothesis. Chybějící hlavní manifest vrací nedoloženou kartu bez verdiktu, bez ohledu na vedlejší artefakty. Při ověřeném hlavním manifestu je gate M3, verdict pevně NO-GO, deployment not_serving, serving bool z projekce. Development_hypothesis_frozen vyžaduje oba vedlejší otisky a v obou přesné m3_verdict_changed is False; číselná 0 nestačí. Source kind je mixed podle samotné platnosti v2, nikoli podle frozen záznamu. Pole m3_verdict_changed je pevně False; v2 projekce nebo důvod jejího neověření se připojí. Vývojová hypotéza nemění NO-GO ani nespouští model.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).

<a id="symbol-b4a6076302401c1e"></a>
### `get_models`

**ID:** `SYMBOL-b4a6076302401c1e` · **Umístění:** `backend/services/admin_dashboard_service.py:1304`

```python
get_models(db: AsyncSession) -> dict
```

Sestaví pevný seznam karet A, B a C s omezeným souhrnným stavem.

**Vstupy, výsledek, účinky a meze:** Načte A asynchronně a B/C synchronně v tomto pořadí. Exception z libovolné karty vrací celá data=None, state/freshness unknown a source_kind mixed. Pokud karty vzniknou, zjišťuje jen přítomnost source.kind=not_instrumented: ta dává degraded, jinak ok. Nedostupný runtime A tento predikát nesplňuje, takže může existovat state=ok s A.deployment=unknown. Také NO-GO je platný výzkumný závěr, nikoli chyba zdroje. Úspěšná obálka je mixed/fresh s časem sestavování; jednotlivé artefakty mají vlastní starší datum. Volá router models; endpoint nic neaktivuje ani nenasazuje.

**Souvislosti:** [Stav a původ modelů](../../technika/dohled-server-modely.md), [šablona Modely](models-stranka.md), [šablona Provenance](provenance-stranka.md), [router a obálka](router-a-obalka.md).
