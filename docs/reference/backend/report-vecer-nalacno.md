# Reference večerního párování, parametrů a statistik nalačno

[Reference](../README.md) · [Večerní dávka a hypo](../../technika/report-vecerni-parovani.md) · [Statistiky nalačno](../../technika/report-nalacno.md)

Sedm definic propojuje časovou normalizaci, DIA konkrétní dávky a jeho původ, večerní párování a oba režimy výběru CGM pro denní mediány nalačno.

## Modul `backend/routers/export_report.py`

<a id="symbol-e91be75ab71b7ab3"></a>
### `_utc_aware`

**ID:** `SYMBOL-e91be75ab71b7ab3` · **Umístění:** `backend/routers/export_report.py:6974`

```python
_utc_aware(ts: datetime) -> datetime
```

Označí naive timestamp jako UTC pro reportové párování dávky a hypo, aby se mohl porovnat s aware okamžiky.

**Vstupy, výsledek, účinky a meze:** Vstup datetime, návrat stejného aware objektu nebo kopie naive s tzinfo UTC. Aware zónu nepřepočítává na UTC, pouze chybějící zónu doplní. Bez IO, změny vstupu, validace jiného typu, logu/retry/souběhu; ne-datetime může vyvolat AttributeError. Používá jej výběr DIA a večerní vzorec CALC-REPORT-EVENING-DIA-LIMIT/PATTERN; případy jsou součást 63 společných kontrol.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-0b814c7a810a0fc0"></a>
### `_limit_parovani_davky_min`

**ID:** `SYMBOL-0b814c7a810a0fc0` · **Umístění:** `backend/routers/export_report.py:6978`

```python
_limit_parovani_davky_min(dose, iob_params=None, pen_subtypes: Optional[dict]=None) -> int
```

Určí horní časový limit spojení konkrétní večerní dávky a následné hypo podle DIA jejího rychlého subtypu a nastavení platného v čase dávky; nepočítá vlastní IOB (CALC-REPORT-EVENING-DIA-LIMIT).

**Vstupy, výsledek, účinky a meze:** Dávka má timestamp a volitelný insulin_name/insulin_subtype; iob_params je efektivní historie nebo hotová tabulka, pen_subtypes volitelné mapování názvu pera. Čas normalizuje _utc_aware. None parametry výslovně použijí SABLONA_V1 s 360 min, nikoli obecný legacy None kontrakt IOB služby. Jinak původní _tabulka_parametru vybere k_casu(doseTime) či přímo tabulku. Pořadí subtypu: explicitní neprázdný → mapování známého insulin_name → detekce názvu → Fiasp pojistka → původní _get_iob_params_for_subtype s NovoRapid fallbackem. Neznámý explicitní subtype se už zpět nerozpoznává z názvu. Vrací int DIA v minutách, nic neukládá, nevaliduje znovu tabulku a chyby timestampu/dat propaguje bez catch/retry. Původní IOB pomocníci, šablona a skutečná historie byly vybrané pure AST závislosti v 63 společných případech, žádná skutečná křivka či DB service nenaběhla.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-3f8002a17401802b"></a>
### `_nacti_parametry_parovani_b203`

**ID:** `SYMBOL-3f8002a17401802b` · **Umístění:** `backend/routers/export_report.py:7006`

```python
_nacti_parametry_parovani_b203(db, user_id: int) -> tuple
```

Načte podklady pro večerní párování a vrátí vedle parametrů i původ limitu, aby chybějící vlastní nastavení či selhání nebyly vydávány za potvrzené osobní hodnoty.

**Vstupy, výsledek, účinky a meze:** Async db/user_id → (efektivní iob_params, mapování insulin_name→subtype, zdroj). Nejprve volá efektivni_iob_parametry, pak čtecí query mapování per účtu a přímo iteruje výsledek. Opakovaný název přepíše poslední řádek; není vlastní ORDER BY. Zdroj sablona_bez_nastaveni podle par.bez_nastaveni, jinak nastaveni. Jakákoli chyba v provideru, query či iteraci vrátí (None,{},vychozi_nedostupne), warning s exc_info; i už načtené parametry se při pozdější chybě mapování zahodí. Žádný DB zápis, vlastní cache/retry/transakční snapshot/cancellation guard. Běžný main výsledek předá vzorci i se zdrojem. Nové případy vykonaly původní tento wrapper se skutečným SQL sestavením/PG kompilací, ale efektivni_iob_parametry byl výslovný RAM async provider, nikoli skutečná DB služba; logger RAMcollector. Původní dependency karty a staré testy se nepřičítají.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-00bedc955ec423c5"></a>
### `_detect_evening_bolus_hypo_pattern`

**ID:** `SYMBOL-00bedc955ec423c5` · **Umístění:** `backend/routers/export_report.py:7027`

```python
_detect_evening_bolus_hypo_pattern(daily_profiles: list, hypo_events: list, rapid_doses: list, iob_params=None, pen_subtypes: Optional[dict]=None, limit_zdroj: Optional[str]=None) -> dict
```

Najde nejvýše jeden časový pár večerní dávky a hypo pro každý místní den dávky, s limitem DIA; výsledek slouží vzorci a denním anotacím reportu, nikoli důkazu příčiny (CALC-REPORT-EVENING-HYPO-PATTERN).

**Vstupy, výsledek, účinky a meze:** daily_profiles zůstává kompatibilní nečtený argument; hypo slovníky mají startISO/nadir, rychlé dávky jsou již vybrané okolím. Hypo v pozdním večeru či noci podle příznaků: true se převezme, absent/None se doplní z místní hodiny, explicit False fallback blokuje; pozdní večer má přednost. Dávky místně 18<=h<22 seskupí po místním datu v pořadí vstupu. Každé vybere skutečný původní DIA helper; min/max limitů zahrne všechny takové dávky i bez páru. Pro každý den první dávka v pořadí s prvním vhodným hypem v pořadí vyhraje; rozdíl timestampů nejprve zaokrouhlení na celé minuty, pak 0<diff<=DIA. Proto 20s→0 může vypadnout a 360min29s→360 se zahrnout. Nehledá nejbližší minimum odstupu a seznamy neřadí. occurrence nese datum dávky/časy/množství na jednu desetinu/nadir/odstup/okno/hypo.pres_pulnoc kopii/limit, per_day odkazuje na stejnou occurrence. warning>=2 je počet dávkových dnů, ne všech hypo; per_day může main anotovat i jeden den. daily_profiles se v této funkci nemění, žádný IO/DB/cache/log/retry, výjimky dat propaguje. limit_zdroj=None zvolí jen podle params=None, nikoli podle vnitřního bez_nastaveni; main správně předává zdroj readeru. Bez dávek min/max None, bez párů count 0. Původní pure parametrická historie i celá funkce ověřeny v 63 společných případech, ne skutečný IOB účinek či klinická souvislost.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-3ba0aa2b5db60f96"></a>
### `_calc_fasting_stats`

**ID:** `SYMBOL-3ba0aa2b5db60f96` · **Umístění:** `backend/routers/export_report.py:7143`

```python
_calc_fasting_stats(user_id: int, db, cgm_rows, rapid_doses, period_from, period_to, avg_tdd: float=0.0) -> dict
```

Vybere reportové noční CGM body pro statistiku označenou nalačno, vytvoří medián za každý místní den a z nich souhrn; známé potravinové/dávkové a IOB brány mají vlastní režimy a omezení (CALC-REPORT-FASTING-GLUCOSE).

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou user/session, CGM timestamp/value v mmol/L, rychlé dávky, period_from/to a avg_tdd v U/den. Vybírá místní [02,05), sám nově nefiltruje CGM periodu/zdroj/kvalitu. Bez vhodných bodů empty/0 dnů bez query; jinak dva prefetche jídel [from,to) a IOB [from−15min,to+15min]. Raw práh max(0.5 U,0.03×avgTDD), výstup na dvě desetiny. Globální use_iob znamená libovolný IOB řádek v původním [from,to] včetně, nikoli dostupnost u každého CGM bodu. Jídlo v [bod−2h,bod) vyřadí. V IOB režimu vyřadí jen známý nejbližší IOB ±15min ≥raw práh; neznámý ponechá bez rapid fallback. Bez globálního IOB režimu vyřazuje rychlá dávka v předchozím 2h okně. FIND-D3-668 dokládá vzdálený IOB řádek, který změní tři dny s recent dávkami z nuly na tři zahrnuté, zatímco původní HTML píše bez rychlé dávky. Ponechané body seskupí po místních dnech, medián každého dne má stejnou váhu; minimum tři různé dny bez vlastního minima pokrytí. Pod minimem statistiky None a známý počet dnů. Výstupní medián/průměr denních mediánů zaokrouhlí na jednu desetinu; sample SD počítá z raw denních mediánů a CV dělí již zaokrouhleným průměrem, na jednu desetinu, při avg<=0 CV0. Kompatibilní stability je stable při CV<20, jinak variable; aktuální HTML tento verdikt nečte. Žádný DB zápis či mutace vstupů, bez retry/catch/snapshotu, chyby časů/dat/statistik/DB propaguje. Sedm reportových definic a pure IOB závislosti byly vykonané v 63 společných případech; SQL jen kompilace a paměťové odpovědi, úzká původní karta s přiznanými nosiči, nikoli skutečná DB/celý HTML/klinické posouzení.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-9cb76fcd4d333b84"></a>
### `_calc_fasting_stats._nearest_iob`

**ID:** `SYMBOL-9cb76fcd4d333b84` · **Umístění:** `backend/routers/export_report.py:7186`

```python
_nearest_iob(ts)
```

Najde nejbližší IOB z prefetchnuté timeline do 15 minut pro konkrétní CGM bod nalačno.

**Vstupy, výsledek, účinky a meze:** Closure čte vzestupné _iob_ts a sladěné _iob_vals, vstup datetime. bisect_left vybere sousedy i−1 a i; kontroluje rozdíl<=900s včetně a přepíše jen přísně bližší, proto remíza dřívější. Vrací původní hodnotu v U či None při prázdnu/bez kandidáta; také vybraná hodnota None zůstane neznámá a nehledá se další známý bod. Nula je známá. Žádný IO/mutace/validace/souběh/retry; neporovnatelné časy či nesladěný index mohou způsobit chybu. V IOB režimu outer chybějící hodnotu ponechá bez rapidfallback (FIND668), není to důkaz nízkého inzulinu. O(log n), ověřeno původním outerem v 63 společných případech.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

<a id="symbol-97a9363436d3f8f0"></a>
### `_calc_fasting_stats._within_last_2h`

**ID:** `SYMBOL-97a9363436d3f8f0` · **Umístění:** `backend/routers/export_report.py:7215`

```python
_within_last_2h(sorted_ts: list, ts) -> bool
```

Odpoví, zda se v předchozích dvou hodinách před CGM bodem nachází jídlo nebo dávka z předem seřazených časů.

**Vstupy, výsledek, účinky a meze:** Closure čte _fast_2h=2h, vstup sorted_ts a ts. Výsledek bisect_left(ts)>bisect_left(ts−2h), tedy existuje bod v [ts−2h,ts); přesně dvouhodinový zahrne, ve stejném čase ne. Prázdný seznam False. Nedělá normalizaci, deduplikaci, kontrolu typu či skutečného příjmu, jen pracuje s časovým kontraktem dodaného seznamu. Bez IO/stavu/mutace/retry, O(log n), chybná naive/aware kombinace může vyvolat TypeError. Vnější funkce jídla řadí a rapid timestampy nejprve sloučí do setu; helper je pouze test existence, ne součet U či pokrytí. Hrany vykonané v 63 společných případech původní funkce.

**Souvislosti:** [DIA a večerní vzorec](../../technika/report-vecerni-parovani.md), [CGM nalačno a neznámý IOB](../../technika/report-nalacno.md), [IOB parametry](../../technika/iob-parametry.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vecer-nalacno-20261023).

