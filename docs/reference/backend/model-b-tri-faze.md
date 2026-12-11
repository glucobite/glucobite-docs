# Model B F1/F2/F3: úplná reference reportové orchestrace

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-tri-faze.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 60 syntetických kontrol původních variant, kontextových adaptérů, reportových helperů a všech tří rendererů. Skutečné exporty, celý hlavní běh, trénink ani klinické posouzení provedeny nebyly.


## `backend/scripts/model_b_v2_three_phase.py` — celý modul


<a id="symbol-7d44a214921aed68"></a>

### `_sha`

Identita `SYMBOL-7d44a214921aed68`.

```python
_sha(payload: bytes) -> str
```

Vrátí lowercase SHA-256 dodaných bajtů s prefixem sha256:.

**Účinky, chyby a čas:** Čisté; bez čtení souborů a bez časové závislosti.

**Návaznosti a ověření:** Manifest a otisk serializovaného kontextového inventáře.


<a id="symbol-be308954df9eb179"></a>

### `_file_sha`

Identita `SYMBOL-be308954df9eb179`.

```python
_file_sha(path: Path) -> str | None
```

Je-li cesta přítomná, přečte celý soubor a vrátí jeho hash; chybějící cestu vyjádří None.

**Účinky, chyby a čas:** Čtení do paměti. Nečitelný soubor či adresář vyvolá běžnou I/O chybu; mezera mezi exists a čtením není chráněna.

**Návaznosti a ověření:** Kontextové soubory a volitelné vstupy manifestu; absence není hash prázdného souboru.


<a id="symbol-c2af7ac673430a03"></a>

### `_pct`

Identita `SYMBOL-c2af7ac673430a03`.

```python
_pct(numerator: int, denominator: int) -> float
```

Převede čitatel/jmenovatel na procenta zaokrouhlená na čtyři desetinná místa; při nulovém jmenovateli vrátí 0.

**Účinky, chyby a čas:** Čisté, bez kontroly nezápornosti či čitatel≤jmenovatel.

**Návaznosti a ověření:** Coverage a četnosti událostí; nula při prázdné skupině není důkaz nepřítomnosti rizika.


<a id="symbol-ce83a968edf6b0d8"></a>

### `_median`

Identita `SYMBOL-ce83a968edf6b0d8`.

```python
_median(values: Sequence[float]) -> float | None
```

Pro neprázdnou sekvenci spočte medián zaokrouhlený na čtyři místa, jinak None.

**Účinky, chyby a čas:** Čisté, sama nefiltruje NaN/inf.

**Návaznosti a ověření:** Skupinový TIR a rozdíl pozdního/časného maxima.


<a id="symbol-18bc1359a5b37736"></a>

### `_session_map`

Identita `SYMBOL-18bc1359a5b37736`.

```python
_session_map(contract: CgmDataContract) -> dict[str, tuple]
```

Seskupí již normalizované contract.readings podle session_id do tuple.

**Účinky, chyby a čas:** Čisté; pořadí uvnitř session zachová, znovu nesortuje ani nevaliduje.

**Návaznosti a ověření:** Opakované vyhodnocení variant a proxy pozdního náběhu nad stejným zvoleným senzorem.


<a id="symbol-b787eb2dda16ee49"></a>

### `_load_development`

Identita `SYMBOL-b787eb2dda16ee49`.

```python
_load_development(args)
```

Načte prior split, osobní a AZT adaptéry; převezme role a cutoff, ověří zavřené holdouty a připraví development akce, kontrakty a mapy session.

**Účinky, chyby a čas:** Čte lokální exporty a archiv. Změna cutoffu/veřejného seznamu nebo flag jiný než False vyvolá RuntimeError; chyby adaptéru propagují. Surová data se mohou načíst před filtrem rolí. Sama nekontroluje exportní hlavičku.

**Návaznosti a ověření:** Main ji kontroluje dříve. Sdílí ji také M1 a navazující výzkum; žádné outcome holdoutu zde nevyhodnocuje. Kompletní tělo staticky přečteno, skutečný export neotevřen.


<a id="symbol-53769232ba138029"></a>

### `_evaluate_variants`

Identita `SYMBOL-53769232ba138029`.

```python
_evaluate_variants(data) -> dict[str, dict[str, list[VariantEpisode]]]
```

Pro každou ze šesti variant vyhodnotí všechny development akce; osobní dovolí tři rekonstrukce, veřejná použije striktní konfiguraci.

**Účinky, chyby a čas:** Čisté výpočty nad předanými daty. Výstup je mapa varianta→personal/public→VariantEpisode. Chybějící vazby subjektů či session mohou propustit chyby; žádný trénink ani zápis.

**Návaznosti a ověření:** Původní evaluate_variant, šest oken a F1/F3; synteticky provedeny všechny varianty.


<a id="symbol-7714cdbc81e64c25"></a>

### `_f1_report`

Identita `SYMBOL-7714cdbc81e64c25`.

```python
_f1_report(data, variants) -> dict
```

Pro šest variant a tři populace sestaví počty, výsledky a změny proti frozen; vyjádří omezení segmentovaného a budoucím confounderem upraveného outcome.

**Účinky, chyby a čas:** Čistý slovník. Početní snapshot >=300 epizod/bloků a <20 L2 je popisný, není aktuální M1 gate. Datum a interpretační pravidla jsou konstanty.

**Návaznosti a ověření:** F1 JSON/Markdown a výběr segmented_first_confounder_min60 pro F3. Schválení nového frozen outcome i serving zůstávají False.


<a id="symbol-418725443c9ec20c"></a>

### `_context_source`

Identita `SYMBOL-418725443c9ec20c`.

```python
_context_source(snapshot, feature: str) -> str
```

Z provenance konkrétního příznaku převede source na str, None na missing.

**Účinky, chyby a čas:** Čisté; chybějící feature/provenance KeyError.

**Návaznosti a ověření:** F2 rozdělení zdrojů mezi dostupnými příznaky, nikoli kvalita či priorita zdroje.


<a id="symbol-47f38275bc69e1e1"></a>

### `_f2_report`

Identita `SYMBOL-47f38275bc69e1e1`.

```python
_f2_report(data, f1, args)
```

Načte optional CSV, vytvoří fyzické a recorded-availability snímky, coverage, diagnostiku denních joinů, kontrolu časů provenance a obsahový otisk kontextu.

**Účinky, chyby a čas:** Čte optional soubory; nefituje model. Prázdné akce vedou při min/max k ValueError. Porušení časových pravidel ukládá do seznamu bez výjimky. Action_id je klíč a duplicita by přepsala snímek. Vrací report a fyzické snapshots.

**Návaznosti a ověření:** F2 popisuje dostupnost, ne přínos predikce. MEASURED se řídí přítomným CSV, i kdyby mělo jen hlavičku. Dokumentační ověření s 60 kontrolami obsahuje skutečné parsování umělého Oura exportu a renderery.


<a id="symbol-6063036a239db93b"></a>

### `_f2_report.lambda#1`

Identita `SYMBOL-6063036a239db93b`.

```python
lambda item
```

Řadicí klíč jména kontextového souboru.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní kontextový fingerprint bez závislosti na pořadí souborů v inventáři.


<a id="symbol-3970963b46280603"></a>

### `_f2_report.lambda#2`

Identita `SYMBOL-3970963b46280603`.

```python
lambda item
```

Klíč period_end, source pro nejnovější vhodnou noc.

**Účinky, chyby a čas:** Čistý callback; shodu času rozhodne text zdroje.

**Návaznosti a ověření:** Diagnostika důvodu chybějící denní metriky; starší noc se kvůli její hodnotě nedoplňuje.


<a id="symbol-a50ccf359491e21b"></a>

### `_f2_report.lambda#3`

Identita `SYMBOL-a50ccf359491e21b`.

```python
lambda item
```

Klíč local_date, source pro nejnovější readiness den.

**Účinky, chyby a čas:** Čistý callback, místní datum již připravené adaptérem.

**Návaznosti a ověření:** Diagnostika dne nebo chybějící metriky v aktuálním/předchozím místním dni.


<a id="symbol-93273206663121cf"></a>

### `_accepted`

Identita `SYMBOL-93273206663121cf`.

```python
_accepted(rows: Sequence[VariantEpisode]) -> list[VariantEpisode]
```

Zachová v původním pořadí pouze VariantEpisode s pravdivým accepted_for_exploration.

**Účinky, chyby a čas:** Čisté; další způsobilost nekontroluje.

**Návaznosti a ověření:** Vstup F3, nezaměňovat se samostatnou frozen čistotou epizody.


<a id="symbol-e205e942b1d9425b"></a>

### `_timing_category`

Identita `SYMBOL-e205e942b1d9425b`.

```python
_timing_category(minutes: float) -> str
```

Zařadí minuty dávka−jídlo: <=−5 pre, (−5,5] near, >5 post.

**Účinky, chyby a čas:** Čisté. NaN propadne do post, pokud jej upstream neodstraní. Meze mají přesně uvedenou uzavřenost.

**Návaznosti a ověření:** Skupiny F3; kontinuální prebolus_minutes má opačné znaménko. Všechny čtyři hrany synteticky ověřeny.


<a id="symbol-a261ed5a6d84ce0b"></a>

### `_group_outcome`

Identita `SYMBOL-a261ed5a6d84ce0b`.

```python
_group_outcome(rows: Sequence[VariantEpisode], key_fn) -> dict
```

Seskupí epizody podle callbacku, vrátí počty, průměr/medián dostupného TIR a L1/L2 četnosti.

**Účinky, chyby a čas:** Čisté. TIR vyloučí pouze None, ne NaN. Rizikový jmenovatel jsou všechny epizody skupiny; pouze is True se počítá jako událost. Klíče musí jít vzájemně seřadit, teprve pak se převádějí na str.

**Návaznosti a ověření:** Timing skupiny a IOB strata. Výsledky nejsou upraveny na pacienta ani na konfúzní proměnné.


<a id="symbol-9cfc6a71dc1eb5e6"></a>

### `_continuous_correlations`

Identita `SYMBOL-9cfc6a71dc1eb5e6`.

```python
_continuous_correlations(rows: Sequence[VariantEpisode]) -> dict
```

Vypočte Pearson/Spearman pro šest příznaků proti TIR; vyřadí None/ne-konečný příznak a None TIR.

**Účinky, chyby a čas:** Čisté. TIR NaN/inf explicitně nefiltruje. Vrací n i při nedostatečné variabilitě, potom korelace None; pravidla helperu correlation sdílí kapitola explorace.

**Návaznosti a ověření:** F3 osobní/public/spojené popisné asociace, bez intervalů a korekce mnoha porovnání.


<a id="symbol-8b678828f80cd94e"></a>

### `_continuous_correlations.lambda#1`

Identita `SYMBOL-8b678828f80cd94e`.

```python
lambda item
```

Převede meal_at−decision_at na minuty.

**Účinky, chyby a čas:** Čistý getter, kladně značí dávku před jídlem.

**Návaznosti a ověření:** Kontinuální prebolus příznak má opačné znaménko než timing skupiny ve stejném reportu.


<a id="symbol-3a1d83fca229f97c"></a>

### `_continuous_correlations.lambda#2`

Identita `SYMBOL-3a1d83fca229f97c`.

```python
lambda item
```

Vrátí sacharidy g z epizody.

**Účinky, chyby a čas:** Čistý getter.

**Návaznosti a ověření:** Vnější helper řeší chybějící a ne-konečnou hodnotu před korelací.


<a id="symbol-f0826cc5b359a1d6"></a>

### `_continuous_correlations.lambda#3`

Identita `SYMBOL-f0826cc5b359a1d6`.

```python
lambda item
```

Vrátí skutečně podanou dávku U.

**Účinky, chyby a čas:** Čistý getter.

**Návaznosti a ověření:** Korelace historické akce s pozorovaným TIR, nikoli přínos změny dávky.


<a id="symbol-46874e723959d31f"></a>

### `_continuous_correlations.lambda#4`

Identita `SYMBOL-46874e723959d31f`.

```python
lambda item
```

Vrátí kauzální IOB U z epizody.

**Účinky, chyby a čas:** Čistý getter.

**Návaznosti a ověření:** Asociace se odvíjí od přesné varianty rekonstrukce IOB upstream.


<a id="symbol-1b9f2e3ef3359f0f"></a>

### `_continuous_correlations.lambda#5`

Identita `SYMBOL-1b9f2e3ef3359f0f`.

```python
lambda item
```

Vrátí CGM v okamžiku rozhodnutí v mmol/l.

**Účinky, chyby a čas:** Čistý getter.

**Návaznosti a ověření:** F3 základní stav, společná filtrace se provádí v rodičovské funkci.


<a id="symbol-55215638012aa419"></a>

### `_continuous_correlations.lambda#6`

Identita `SYMBOL-55215638012aa419`.

```python
lambda item
```

Vrátí sklon CGM v mmol/l/min.

**Účinky, chyby a čas:** Čistý getter.

**Návaznosti a ověření:** F3 základní stav; význam sklonu určuje původní kontrakt, ne nová regrese zde.


<a id="symbol-50b940f2d935d426"></a>

### `_context_correlations`

Identita `SYMBOL-50b940f2d935d426`.

```python
_context_correlations(rows, snapshots) -> dict
```

Pro každý z 19 příznaků spojí přijatou epizodu s jejím snapshotem a TIR, jen pokud je příznak available.

**Účinky, chyby a čas:** Čisté. Bez snapshotu nebo bez TIR se řádek vynechá; numerická konečnost se zde znovu nekontroluje.

**Návaznosti a ověření:** F3 pouze osobní větev, veřejný kontext nepředpokládá. Prázdné skupiny mají n=0 a None korelace.


<a id="symbol-a27dfaea6906690c"></a>

### `_delayed_rise_proxy`

Identita `SYMBOL-a27dfaea6906690c`.

```python
_delayed_rise_proxy(rows, data) -> dict
```

Ve zdroji vybraném v čase rozhodnutí porovná maxima +60 až <120 a +120 až 240 min. Vyžaduje dvě hodnoty v každém okně; low-carb <=30 g a rozdíl >=1 mmol/l označí proxy.

**Účinky, chyby a čas:** Čisté čtení předaných kontraktů; žádný zdroj nebo málo bodů přeskočí. Chybějící akce/veřejná osoba KeyError. Neověřuje znovu mezery ani dostupnost jednotlivých bodů; předpokládá frozen-clean vstup.

**Návaznosti a ověření:** F3 popis pozdního růstu; z tvaru křivky nesmí odvodit tuk/bílkoviny. Hrany 30 g a 1 mmol/l ověřeny.


<a id="symbol-01144ffcba12248c"></a>

### `_f3_report`

Identita `SYMBOL-01144ffcba12248c`.

```python
_f3_report(data, variants, snapshots, f2)
```

Z přijaté segmentované varianty vytvoří timing a IOB skupiny, korelace po zdrojích, pořadí nejvýše osmi signálů a frozen-clean proxy.

**Účinky, chyby a čas:** Čistý slovník, bez modelu. Ranking n>=20 a Spearman ne-None; směr nula proti nenulové se pokládá za konzistentní. Část slovních závěrů a text o třech dělených jídlech jsou pevné, ne výpočet.

**Návaznosti a ověření:** F3 je popisná explorace, nezmění bránu ani serving. Synteticky ověřen rozpor pevného slovního závěru s kohortou bez HR.


<a id="symbol-66e988e5c4f08a34"></a>

### `_f3_report.timing_groups`

Identita `SYMBOL-66e988e5c4f08a34`.

```python
timing_groups(rows)
```

Deleguje skupinový souhrn s timingovým klíčem.

**Účinky, chyby a čas:** Čistá vnořená funkce.

**Návaznosti a ověření:** Stejný postup pro osobní, public a spojenou větev.


<a id="symbol-92774bf298faf355"></a>

### `_f3_report.timing_groups.lambda#1`

Identita `SYMBOL-92774bf298faf355`.

```python
lambda row
```

Převede decision_at−meal_at na minuty a timing kategorii.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Záporně dávka před jídlem; oddělit od kontinuálního prebolus getteru.


<a id="symbol-967702c24059d180"></a>

### `_f3_report.lambda#1`

Identita `SYMBOL-967702c24059d180`.

```python
lambda item
```

Řadí podle záporné absolutní Spearman korelace, potom názvu příznaku.

**Účinky, chyby a čas:** Čistý callback, bez další statistické významnosti.

**Návaznosti a ověření:** Výběr nejvýše osmi popisných signálů; velká absolutní korelace sama nedokládá přenositelnost.


<a id="symbol-871e5316d5573a6d"></a>

### `_f3_report.lambda#2`

Identita `SYMBOL-871e5316d5573a6d`.

```python
lambda row
```

Zařadí IOB do <0,5 / [0,5,2) / >=2 U, None přes or 0.0 do první skupiny.

**Účinky, chyby a čas:** Čistý callback; nevaliduje ne-konečné hodnoty.

**Návaznosti a ověření:** IOB skupinové četnosti v F3, s předpoklady předchozího kontraktu.


<a id="symbol-ac86fd6624f20c53"></a>

### `_f1_markdown`

Identita `SYMBOL-ac86fd6624f20c53`.

```python
_f1_markdown(report: Mapping) -> str
```

Vytvoří český Markdown s počty variant a omezeními outcome.

**Účinky, chyby a čas:** Čistý renderer bez zápisu. Pevná věta 11 L2 nemusí odpovídat novému reportu; chybějící klíče vyvolají chybu.

**Návaznosti a ověření:** Proveden na umělém reportu s nulou L2; příručka odkazuje na vypočtená pole, ne na tuto historickou konstantu.


<a id="symbol-576eb01b79741d53"></a>

### `_f2_markdown`

Identita `SYMBOL-576eb01b79741d53`.

```python
_f2_markdown(report: Mapping) -> str
```

Vykreslí coverage, rozdíl recorded/fyzické dostupnosti, důvody chybění a inventář souborů.

**Účinky, chyby a čas:** Čistý renderer, MEASURED vybere větev s inventářem. Část historických nadpisů a výklad backfillu je pevná.

**Návaznosti a ověření:** Obě větve synteticky vykresleny. Dostupnost nelze zaměnit za predikční účinnost.


<a id="symbol-6034d915fb2fe821"></a>

### `_f3_markdown`

Identita `SYMBOL-6034d915fb2fe821`.

```python
_f3_markdown(report: Mapping) -> str
```

Vykreslí timing, ranking a proxy, připojí interpretační meze.

**Účinky, chyby a čas:** Čistý renderer bez zápisu. Historické shrnutí nejsilnějších signálů, tří dělených jídel a čekání M1 na L2 jsou konstanty.

**Návaznosti a ověření:** Aktuální M1 má vlastní bránu a kapitolu. Renderer vykreslen na umělých výsledcích, historické věty se neberou jako nové měření.


<a id="symbol-6140d6da7d017ebf"></a>

### `_f3_markdown.display`

Identita `SYMBOL-6140d6da7d017ebf`.

```python
display(value) -> str
```

Zobrazí None jako NA a jinou hodnotu přes str.

**Účinky, chyby a čas:** Čistá vnořená funkce, neprovádí nové zaokrouhlení.

**Návaznosti a ověření:** Veřejná Spearman hodnota tabulky signálů.


<a id="symbol-0b501b7fdfafc905"></a>

### `main`

Identita `SYMBOL-0b501b7fdfafc905`.

```python
main() -> int
```

Ověří osobní hlavičku, načte development, vyhodnotí varianty a tři fáze, sestaví šest reportů a jejich manifest, poté soubory jednotlivě atomicky uloží.

**Účinky, chyby a čas:** Čte výzkumné soubory, zapisuje reporty; bez model fitu a serverového zápisu. Výchozí cíle pod repo/docs, datum konstantní, sada není jedna transakce. Vrací 0 po dokončení zápisů. Hlavička fail-closed před adaptéry.

**Návaznosti a ověření:** Staticky přečteno, v dokumentační zakázce nespouštěno. Syntetické testy používají jen pomocníky a cíle pod přidělenou složkou. Odkaz na předpoklady a sedm artefaktů má samostatná kapitola.


<a id="symbol-043d553f2e2c513d"></a>

### `main.lambda#1`

Identita `SYMBOL-043d553f2e2c513d`.

```python
lambda item
```

Řadí páry výstupní cesta/bajty podle jména souboru.

**Účinky, chyby a čas:** Čistý callback; dva cíle se stejným basename mohou v artifact_hashes přepsat klíč.

**Návaznosti a ověření:** Deterministický slovník hashů šestice reportů, uživatelské cesty proto musejí mít rozlišitelné názvy.
