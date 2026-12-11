# Bolus: porce, čerstvost, korekce a hlášky — reference pomocných funkcí

[Reference](../README.md) · [Technický průchod](../../technika/bolus-pomocne.md)

Výslovně vymezený díl bolusové služby: 18 vrchních definic a jedna vnořená obálka, celkem 19 karet. Nejde o úplnou referenci celého souboru. Původní pomocné výpočty prošly 131 izolovanými kontrolami. Zbývající orchestrace návrhu, potvrzení a databázových dotazů se dokládá samostatně.


**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `backend/services/bolus_calculator_service.py`

<a id="symbol-a1f45c0b3fc2ef16"></a>
### `_s_iob_parametry`

**ID:** `SYMBOL-a1f45c0b3fc2ef16` · **Umístění:** `backend/services/bolus_calculator_service.py:116`

```python
_s_iob_parametry(fn)
```

Obalí asynchronní vstupní bod nastavením parametrů IOB pro dobu jeho běhu.

**Vstupy, výsledek, účinky a meze:** Vrací dekorátorovou obálku s functools.wraps, zachovává metadata původní funkce. Platí pro návrh k jídlu, samostatnou korekci a potvrzení. IOB parametry nepočítá ani neověřuje; přenáší je přes ContextVar místo změny podpisů vnitřních funkcí. Vnější stav se obnoví i při výjimce. Parametry None znamenají nepředanou konfiguraci, jejich další výklad patří původní IOB službě.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-fbc1cb7519aaa424"></a>
### `_s_iob_parametry._obal`

**ID:** `SYMBOL-fbc1cb7519aaa424` · **Umístění:** `backend/services/bolus_calculator_service.py:121`

```python
_obal(*args, iob_parametry=None, **kwargs)
```

Provede jedno volání s jeho vlastní sadou parametrů IOB.

**Vstupy, výsledek, účinky a meze:** Keyword iob_parametry odebere z předávaných kwargs, nastaví _IOB_PARAMETRY a uchová token. Ostatní argumenty beze změny předá fn a awaituje její výsledek. Finally resetuje token při úspěchu, výjimce i uzavření korutiny. Vnořené volání obnoví hodnotu vnějšího volání. ContextVar má kontextovou, nikoli globální sdílenou hodnotu; nezajišťuje databázový zámek. Ověřeno syntetické vnoření a close, nikoli celý event loop aplikace.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-efed6fbe07ae9e0c"></a>
### `_normalize_portion_unit`

**ID:** `SYMBOL-efed6fbe07ae9e0c` · **Umístění:** `backend/services/bolus_calculator_service.py:322`

```python
_normalize_portion_unit(unit: str | None) -> str | None
```

Sjednotí jednoduchý zápis jednotky před porovnáním porcí.

**Vstupy, výsledek, účinky a meze:** String ořízne, převede na malá písmena a odstraní koncové tečky; prázdný text i neřetězcový vstup vrací None. Neprovádí převod kg/g, litry/ml ani sloučení aliasů gram/g. Například G. odpovídá g, ale gram nikoli. Čistá deterministická funkce bez stavu.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-bc00579c937a30c3"></a>
### `_is_finite_positive`

**ID:** `SYMBOL-bc00579c937a30c3` · **Umístění:** `backend/services/bolus_calculator_service.py:330`

```python
_is_finite_positive(value) -> bool
```

Rozhodne, zda lze hodnotu použít jako konečné kladné číslo.

**Vstupy, výsledek, účinky a meze:** Převádí float; TypeError/ValueError vrací False. Nula, záporné hodnoty, NaN a obě nekonečna jsou False. Kladný číselný text i True jsou při přímém volání přijaty. Nevynucuje typ API ani horní mez porce; OverflowError při převodu extrémního integeru nezachytává. Volá se pro porce, katalogovou referenci a historii.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-a070a3bbbddefd8d"></a>
### `_je_presna_nula`

**ID:** `SYMBOL-a070a3bbbddefd8d` · **Umístění:** `backend/services/bolus_calculator_service.py:340`

```python
_je_presna_nula(value) -> bool
```

Vybere větev nulové čisté potřeby podle úzkého intervalu kolem nuly.

**Vstupy, výsledek, účinky a meze:** True právě pro -0,05 < float(value) < 0,05, včetně -0,0. Obě hranice jsou vyloučené, neplatný převod i NaN jsou False. Nezaokrouhluje a nezmění dávku. Jde o rozhodnutí mezi výsledkem 0 U a další větví, nikoli obecné pravidlo Python round: tvrzení o zaokrouhlení nesmí nahradit přesné ostré meze.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-cbd34be7226a3a4e"></a>
### `_resolve_portion_multiplier`

**ID:** `SYMBOL-cbd34be7226a3a4e` · **Umístění:** `backend/services/bolus_calculator_service.py:361`

```python
_resolve_portion_multiplier(*, portions: float, portion_unit: str | None=None, catalog_portion_unit: str | None=None, catalog_portion_value: float | None=None) -> tuple[float | None, str]
```

Převede skutečné množství jídla na násobek katalogové porce.

**Vstupy, výsledek, účinky a meze:** Keyword vstupy portions, dvě volitelné jednotky a catalog_portion_value. Vrací tuple násobitel nebo None a důvod. Neplatné množství → invalid_portions. S kladným konečným katalogem porovnává jednotky jen když obě zná, pak dělí množství referencí; neshoda → unit_mismatch, poměr >20 → portion_over_catalog_multiple. Bez katalogu odmítá měřenou jednotku na kterékoli straně a množství >10; jinak zachová číslo s legacy_no_catalog i pro neznámou jednotku. Žádná jednotková konverze ani ukládání. Neurčitý násobek blokuje historickou větev, nikoli automaticky dostupnou větev ze sacharidů.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-3df96709a97a5cb9"></a>
### `_protocol_portion_value`

**ID:** `SYMBOL-3df96709a97a5cb9` · **Umístění:** `backend/services/bolus_calculator_service.py:426`

```python
_protocol_portion_value(protocol) -> float | None
```

Najde množství jídla spojené s historickou dávkou.

**Vstupy, výsledek, účinky a meze:** Projde protocol.actions nebo prázdný seznam a použije první akci type=meal. Její kladné konečné portions převede na float, jinak ihned vrátí None; další meal již nehledá. Bez takové akce vrací None. Pole portions nese absolutní množství, nikoli počet katalogových porcí. Předpokládá dict položky: poškozená jiná položka může vyvolat AttributeError. Zdroj dat je uložený protokol.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-06ac69e2bc68c3e2"></a>
### `_normalize_first_doses`

**ID:** `SYMBOL-06ac69e2bc68c3e2` · **Umístění:** `backend/services/bolus_calculator_service.py:443`

```python
_normalize_first_doses(first_doses, protocol_portions, catalog_portion_value: float | None) -> list[float]
```

Přepočítá první historické dávky na společnou katalogovou porci.

**Vstupy, výsledek, účinky a meze:** Pro každou dvojici ze zip(doses, portions) počítá dávka × reference / tehdejší množství, pokud je množství kladné konečné. Referencí je platné catalog_portion_value, jinak 1. Bez tehdejší porce zachová dávku. Neplatný převod dávky se změní na 0; negativní či nefinitní float se zde neodmítá. Zip potichu vynechá nepárový konec. Nezaokrouhluje, netřídí a neověřuje úspěch protokolů; za výběr a sladění seznamů odpovídá volající suggest_dose.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-f8ed4f1b808ffd35"></a>
### `_history_dose_limit`

**ID:** `SYMBOL-f8ed4f1b808ffd35` · **Umístění:** `backend/services/bolus_calculator_service.py:476`

```python
_history_dose_limit(first_doses) -> float | None
```

Odvodí mez kontroly G12 z původních prvních dávek stejného jídla.

**Vstupy, výsledek, účinky a meze:** Zachová jen konečné kladné hodnoty. Při méně než třech vrací None, jinak max(dávky) × 3 + 2 U. Nejde o průměr ani normalizované dávky. Funkce sama nic neblokuje: suggest_dose porovnává jídelní základ s mezí ostrým > a při překročení ukončí celý požadavek před ICR, i se zadanými sacharidy. Rovnost mez nepřekračuje. Koeficienty jsou vlastní programová pravidla; úspěch historického protokolu neprokazuje klinickou bezpečnost všech odvozených násobků.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-09d18c5f048925cd"></a>
### `_record_limit`

**ID:** `SYMBOL-09d18c5f048925cd` · **Umístění:** `backend/services/bolus_calculator_service.py:499`

```python
_record_limit(limits: list[dict] | None, guardrail: str, *, kind: str, before: float, after: float, limit: float | None=None) -> None
```

Přidá strukturovanou stopu zásahu nebo upozornění.

**Vstupy, výsledek, účinky a meze:** Při limits=None nic neprovede, ani nezkouší číselné převody. Jinak append dict guardrail/kind/from_u/to_u a volitelný limit_u, čísla převede float a round na jedno desetinné místo. Neodmítá bezezměnové události a nemění samotnou výpočetní proměnnou. Chybné vstupy mohou vyvolat výjimku. Seznam se mění na místě; zprávu později vytváří _build_dose_limited.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-e1187e9525ed616e"></a>
### `_guardrail_text`

**ID:** `SYMBOL-e1187e9525ed616e` · **Umístění:** `backend/services/bolus_calculator_service.py:525`

```python
_guardrail_text(tr, guardrail: str, *prefixes: str) -> str
```

Vybere první dostupný popisek ochranného pravidla.

**Vstupy, výsledek, účinky a meze:** Zkouší translator(prefix + guardrail) v pořadí prefixů. Zachytává pouze KeyError chybějícího klíče; pokud nic nenajde, vrátí samotný kód. Formátovací nebo jiné chyby se šíří. Funkce pomáhá zachovat čitelný důvod nového pravidla i při neúplném slovníku.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-cc226dc83ba55817"></a>
### `_build_adjustment_message`

**ID:** `SYMBOL-cc226dc83ba55817` · **Umístění:** `backend/services/bolus_calculator_service.py:541`

```python
_build_adjustment_message(adjustments: list[dict], tr, *, pred_stropem_iob: bool=False) -> str
```

Sestaví hlášku popisující změnu dávky v řetězci úprav.

**Vstupy, výsledek, účinky a meze:** Vyžaduje neprázdný seznam, vezme from_u první a to_u poslední události. Důvody deduplikuje podle guardrail v původním pořadí a hledá adjust_reason, potom limit. Při pred_stropem_iob=True použije text bez původních čísel, pouze důvody/popisky; jinak doplní originál, konec a absolutní rozdíl. Pokles vybírá při to<from, rovnost používá zvýšovací větev. Nekontroluje souvislost mezikroků; obvykle dostává již vyfiltrované skutečné úpravy.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-d06d6195284d42c6"></a>
### `_build_dose_limited`

**ID:** `SYMBOL-d06d6195284d42c6` · **Umístění:** `backend/services/bolus_calculator_service.py:586`

```python
_build_dose_limited(limits: list[dict], *, original: float | None, final: float | None, locale: str | None=None) -> tuple[dict, str | None]
```

Přeloží události omezení do příznaků a výsledného upozornění.

**Vstupy, výsledek, účinky a meze:** Vrací payload a stejnou zprávu zvlášť. Cap identifikuje podle kódu G1/G2/G_abs, nikoli podle kind nebo rozdílu; úpravu podle kind=adjustment a nerovných hodnot. Z warning použije poslední. Závažnost je critical > warning > notice > none. Poslední warning zachová jen pokud final>limit_u (chybějící limit se bere jako 0); potlačená událost zůstane v events. Při G2 skryje původní dávku v textu, ale original_dose v payloadu zachová. Potom připojí hlášku úprav, po G2 také bez mezivýsledků. Zprávy oddělí dvěma novými řádky; bez zpráv None. Events je mělká kopie seznamu, prvky sdílené. Neprovádí výpočet ani změnu dávky.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-ff4bc7365d2ef980"></a>
### `_upozorneni_tdd40_zalozky`

**ID:** `SYMBOL-ff4bc7365d2ef980` · **Umístění:** `backend/services/bolus_calculator_service.py:720`

```python
_upozorneni_tdd40_zalozky(limits: list[dict], final: float | None, tr) -> str | None
```

Vytvoří upozornění o překročení podílu TDD pro další záložku.

**Vstupy, výsledek, účinky a meze:** Z limits nebo prázdného seznamu vezme poslední warning a porovná finální dávku s jeho limit_u, default 0. Jen při final>limit vrátí lokalizovanou bolus.tdd40_warning, jinak None. Nezaokrouhluje výpočet ani neopakuje cap; zprávu formátuje translator. Umožňuje zviditelnit varování i u právě nepředvolené výpočetní větve.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-68ef131c55532007"></a>
### `_cgm_materially_changed`

**ID:** `SYMBOL-68ef131c55532007` · **Umístění:** `backend/services/bolus_calculator_service.py:746`

```python
_cgm_materially_changed(suggestion_cgm: float, latest_cgm: float) -> bool
```

Rozhodne, zda je změna CGM významná při potvrzování návrhu.

**Vstupy, výsledek, účinky a meze:** True pokud round(abs(latest-suggestion),3)>0,5 mmol/l nebo se změní strana ostrého testu <3,9 či <4,5. Překročení prahu funguje oběma směry i při velmi malém rozdílu. Přesných 0,5 a například 0,5004 mimo prahy nezneplatní; 0,501 ano. Neověřuje čas a kvalitu měření ani sám návrh nemaže. Číselné vstupy předpokládá validované.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-36f31d29b2acfa85"></a>
### `_is_cgm_stale`

**ID:** `SYMBOL-36f31d29b2acfa85` · **Umístění:** `backend/services/bolus_calculator_service.py:766`

```python
_is_cgm_stale(cgm_fresh: bool | None, cgm_ts: datetime | None, now: datetime) -> bool
```

Sjednotí serverový výklad čerstvosti měření.

**Vstupy, výsledek, účinky a meze:** Explicitní cgm_fresh=False vrací stale vždy. S timestampem považuje naive čas za UTC a počítá stáří proti now; budoucnost i >15 minut jsou stale, přesně 15 minut ještě ne. Timestamp má přednost před True příznakem. Bez času uzná čerstvost jen při explicitním True; jinak stale. Počítá přesné sekundy, nikoli mobilní celé minuty. Now musí být časově kompatibilní; není dotazem na senzor.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-cdf74a81486e10e5"></a>
### `_reconcile_iob_authority`

**ID:** `SYMBOL-cdf74a81486e10e5` · **Umístění:** `backend/services/bolus_calculator_service.py:790`

```python
_reconcile_iob_authority(client_iob: float, server_iob: float, client_unsynced_iob: float | None, client_dose_count_5h: int | None, client_max_dose_ts: datetime | None) -> tuple[float, bool, str | None]
```

Porovná serverový IOB se známkami chybějící klientské evidence.

**Vstupy, výsledek, účinky a meze:** Neviděný podíl je max(max(0, unsynced nebo 0), max(0, klient-server)). Do 0,5 U včetně vrací původní serverový IOB, True a None. Nad mezí vrací max(server, klient), False a diagnostický text se zdrojem unsynced+gap/client_server_gap/client_unsynced. Neznámý podíl nepřičítá k serveru. Počet dávek za 5 h a poslední čas pouze doplní do důvodu; nerozhodují. Funkce nic nesynchronizuje, nezapisuje a sama nevaliduje konečnost. Navazující cesta k jídlu a samostatná korekce reagují odlišně.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-978d4b3307812718"></a>
### `_text_smesny_inzulin`

**ID:** `SYMBOL-978d4b3307812718` · **Umístění:** `backend/services/bolus_calculator_service.py:869`

```python
_text_smesny_inzulin(locale: str | None) -> str
```

Vrátí důvod nedostupnosti při nedávném směsném inzulinu.

**Vstupy, výsledek, účinky a meze:** None, prázdný jazyk nebo prefix cs bez ohledu na velikost písmen volí češtinu; všechny jiné neprázdné jazyky angličtinu. Používá dva pevné texty, nikoli společný translator. Například fr zde znamená anglický text, ačkoli obecný katalog pro fr volí češtinu. Nezjišťuje samo typ ani stáří inzulinu.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

<a id="symbol-dd342dc87a6d42e7"></a>
### `korekcni_cast`

**ID:** `SYMBOL-dd342dc87a6d42e7` · **Umístění:** `backend/services/bolus_calculator_service.py:883`

```python
korekcni_cast(*, current_cgm: float, target_cgm: float | None, isf_value: float | None, current_iob: float, current_trend: str, current_trend_rate: float, cgm_stale: bool, iob_authority_uncertain: bool, guardrails: list[str], warnings: list[str], tr) -> dict
```

Spočítá společnou korekci podle CGM, odečet IOB a trendovou složku.

**Vstupy, výsledek, účinky a meze:** S čerstvou CGM a kladným ISF: round((CGM-cíl)/ISF,1); nejistá autorita potlačí jen kladný výsledek. Correction_bez_g9 uchová tuto hodnotu, iob_adj=-round(IOB,1). Při slovním poklesu falling/fallingFast/falling_fast nebo záporné rychlosti a kladné korekci spočítá CGM+rychlost×30 a jen sníží korekci na round(max(0,(predikce-cíl)/ISF),1); změnu zapíše do předaných guardrails/warnings. Samostatně přesný falling s rychlostí <−0,05 dává −0,5 U a při <−0,08 další zprávu; přesný rising s >0,05 dává +0,5 U. Tento krok není uvnitř funkce blokovaný stale ani nejistým IOB. Vrací pět polí bez celkové dávky, stropů nebo DB zápisu. Viz FIND-D3-600 a rozdíl obou volajících v technické kapitole.

**Souvislosti:** [Porce a historie dávky](../../medicina/porce-a-historie-davky.md), [technický průchod](../../technika/bolus-pomocne.md), [matematika celku](../../medicina/davka.md), [API](../../api/kalkulacka.md), [veřejný souhrn ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).
