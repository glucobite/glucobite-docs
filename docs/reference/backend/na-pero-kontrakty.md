# Na pero: pomocné validace a obálka návrhu

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

**ID modulu:** `MOD-NA-PERO-CONTRACTS`. Přehled uzavírá zbývající deklarace celého souboru `backend/services/na_pero.py` po samostatně zdokumentovaném významu `na_pero` (`SYMBOL-a40a0955333a1fed`). Tyto kontextové funkce se znovu nezapočítávají.

**Rozsah ověření:** celé vlastní tělo modulu a níže uvedené individuální významy; pouze statické čtení původního zdroje. Žádný nový aplikační, SQL, telefonní nebo klinický test. Komentáře o schválení či léčebných účincích nejsou samostatný důkaz.

**Zdroj SHA256:** `22ac3b65298e71d8c71d2939a107624427eb7b696cd5c08aa5dea692e95faeed`.

Výpočtový kontext je existující [CALC-NA-PERO v dávkové kartě](../../medicina/davka.md). Pravidla zde vytvářejí zobrazené zaokrouhlení hotového návrhu; nepředstavují nový výpočet dávky.

<a id="symbol-3060ce10e7bfbcae"></a>

## `_konecne`

**ID:** `SYMBOL-3060ce10e7bfbcae`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:59–64`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
_konecne(x: Any) -> Optional[float]
```

**Účel:** Převede podporovanou konečnou číselnou hodnotu na float pro prezentační výpočet na peru.

**Vstupy:** x: libovolná hodnota; jednotku určuje caller (U, mmol/l nebo rychlost).

**Výstup:** float pro konečné int/float mimo bool; jinak None.

**Postup:** Nejprve odmítne bool a jiné typy než int/float, potom float(x) a math.isfinite. Neprovádí parsování textu ani kontrolu kladnosti.

**Vedlejší účinky:** Žádné IO ani změna vstupu.

**Chyby a meze:** Převod mimo rozsah float může vyhodit výjimku; není try/except. Záporná konečná hodnota projde, její význam posuzuje caller.

**Návaznosti:** platny_krok; duvody_dolu; na_pero; na_pero_pro_navrh.

**Čas a souběh:** Synchronní pomocná konverze bez hodin, účtu či zámku.

<a id="symbol-f2300739a0c010a8"></a>

## `platny_krok`

**ID:** `SYMBOL-f2300739a0c010a8`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:67–70`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
platny_krok(krok: Any) -> float
```

**Účel:** Vybere kladný konečný krok pera pro následné zaokrouhlení zobrazení.

**Vstupy:** krok: libovolná hodnota v U; modulový default VYCHOZI_KROK_U=1.0 U.

**Výstup:** Kladný float krok, jinak 1.0 U.

**Postup:** Volá _konecne; pouze k is not None and k>0 přijme. Nepovolený typ, bool, NaN, inf, nula a záporná hodnota skončí defaultem, pokud konverze sama neselže.

**Vedlejší účinky:** Bez úložiště; nečte konfiguraci pera ani profil.

**Chyby a meze:** Nekontroluje příslušnost k podporovaným krokům 0.5/1 U; přijme libovolný kladný konečný krok. Výjimka z float převodu se neodchytává.

**Návaznosti:** na_pero; na_pero_pro_navrh.

**Čas a souběh:** Synchronní hodnota bez cache a čerstvosti.

<a id="symbol-44aff3d2ad21af9e"></a>

## `duvody_dolu`

**ID:** `SYMBOL-44aff3d2ad21af9e`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:73–95`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
duvody_dolu(cgm: Any=None, trend: Optional[str]=None, iob: Any=None, isf: Any=None, rychlost: Any=None) -> list[str]
```

**Účel:** Sestaví seřazené důvodové kódy pro zaokrouhlení dávky na peru směrem dolů.

**Vstupy:** cgm mmol/l, trend nullable text, iob U, isf mmol/l/U, rychlost mmol/l/min; všechny default None.

**Výstup:** Nový list[str] s nejvýše třemi kódy: cgm_pod_6, klesa, aktivni_inzulin v tomto pořadí.

**Postup:** Čísla čistí _konecne. CGM<6 přidá první kód; trend přesně falling/fallingFast/falling_fast NEBO rychlost<−0.03 přidá jeden kód klesa. IOB×ISF>3+1e−9 přidá poslední. Rovnosti prahů nestačí; chybějící/neplatný údaj vlastní podmínku nespustí.

**Vedlejší účinky:** Pouze lokální seznam; nepočítá novou doporučenou dávku.

**Chyby a meze:** Trend se netrimuje ani nemění case. Kladnost IOB/ISF ani konečnost jejich součinu se samostatně nekontrolují; dva záporné vstupy mohou mít kladný součin. Prahy jsou pravidla implementace, nikoli nové klinické potvrzení.

**Návaznosti:** na_pero.

**Čas a souběh:** Žádný vlastní limit stáří CGM/IOB; rozhoduje jen ze vstupního snímku.

<a id="symbol-01fab997eb7a8f83"></a>

## `_cislo_txt`

**ID:** `SYMBOL-01fab997eb7a8f83`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:98–103`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
_cislo_txt(x: float, locale: Optional[str]) -> str
```

**Účel:** Formátuje číslo do krátkého textu pro řádek na peru.

**Vstupy:** x: float; locale nullable text; výchozí větev jazyka je cs při None/prázdném locale.

**Výstup:** Řetězec bez desetinné části pro číslo vzdálené od round(x) o méně než 1e−9; jinak jedna desetinná pozice.

**Postup:** Nejprve abs(x−round(x))<EPS a převod round na int/string. Jinak f-string .1f; locale.lower().startswith(en) zachová tečku, všechny ostatní locale nahradí tečku čárkou.

**Vedlejší účinky:** Pouze nový text; nepřepočítává číselnou dávku.

**Chyby a meze:** Neprovádí vlastní finite/type validaci. NaN/inf nebo nesprávný typ mohou selhat v round či formátování; locale je očekávaný string. Jedna desetinná pozice může skrýt jemnější krok.

**Návaznosti:** na_pero přes krok a výslednou dávku.

**Čas a souběh:** Synchronní bez času a bez měněného globálního locale.

<a id="symbol-c701df37057a7fb1"></a>

## `na_pero_pro_navrh`

**ID:** `SYMBOL-c701df37057a7fb1`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:166–209`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
na_pero_pro_navrh(navrh: dict, *, krok: Any, cgm: Any, trend: Optional[str], rychlost: Any, locale: Optional[str]) -> Optional[dict]
```

**Účel:** Doplní prezentační obálku pro hlavní návrh a dvě alternativy z již hotového výsledku kalkulačky.

**Vstupy:** navrh dict; keyword-only krok U, cgm mmol/l, trend text, rychlost mmol/l/min, locale. IOB U a ISF mmol/l/U čte z breakdown.iob_total/isf.

**Výstup:** None pro ne-dict nebo truthy eat_carbs_instead/iob_authority_uncertain. Jinak nový dict krok_u,krok_z_pozadavku,navrh,z_historie,z_gramu; jednotlivé hodnoty mohou být None.

**Postup:** Po úvodních gate načte breakdown or {} a sestaví společné argumenty. iob_strop.na_strope potlačí JEN hlavní na_pero(suggested_dose), bez kontroly že dávka je nula. Lokální _zalozka nezávisle zpracuje midi_suggestion a icr_suggestion. krok_z_pozadavku je pravdivý jen pro kladný konečný původní krok.

**Vedlejší účinky:** Nemění navrh ani suggested_dose; nové slovníky a lokalizované texty přes na_pero. Samo neukládá do DB.

**Chyby a meze:** Truthy breakdown/iob_strop nesprávného typu může selhat na .get; obal to neodchytává. Eat/uncertainty gate potlačí celý výstup včetně alternativ, strop potlačí pouze hlavní položku. Nejde o nový výpočet doporučení ani klinické ověření.

**Návaznosti:** backend/routers/bolus_calculator.py:463 a649; oba regiony try/except nastaví result.na_pero=None při výjimce.

**Čas a souběh:** Synchronní z předaného výsledku, bez síťového dotazu a vlastního testu stáří vstupů; routerová IO jsou mimo tento helper.

<a id="symbol-3835ede77fe0d2b5"></a>

## `na_pero_pro_navrh._zalozka`

**ID:** `SYMBOL-3835ede77fe0d2b5`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:199–201`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
_zalozka(klic: str) -> Optional[dict]
```

**Účel:** Převede jednu pojmenovanou alternativu hotového návrhu na prezentační hodnotu pera.

**Vstupy:** klic: str; uzávěr navrh a spolecne z právě probíhajícího na_pero_pro_navrh.

**Výstup:** None pro chybějící/ne-dict záložku; jinak výsledek na_pero nad polem dose.

**Postup:** navrh.get(klic); isinstance(z,dict) rozhoduje, zda volat na_pero(z.get(dose),**spolecne). Nad rámec nadřazených gate nepřidává kontrolu stropu pro alternativu.

**Vedlejší účinky:** Žádná změna záložky; vzniknou pouze odvozené hodnoty.

**Chyby a meze:** Neověřuje autoritu ani obsah záložky mimo dict; chybějící/neplatné dose řeší na_pero. Výjimky se zde nezachytávají.

**Návaznosti:** Na dvou přímých místech v na_pero_pro_navrh: midi_suggestion a icr_suggestion.

**Čas a souběh:** Lokální synchronní funkce vytvořená při jednom volání obalu; není callback, handler ani samostatná událost.

<a id="symbol-4c360ff0de4e8994"></a>

## `pen_dose_u_k_ulozeni`

**ID:** `SYMBOL-4c360ff0de4e8994`. **Druh:** `function`. **Zdroj:** `backend/services/na_pero.py:212–223`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
pen_dose_u_k_ulozeni(pole: Optional[dict]) -> Optional[float]
```

**Účel:** Vyjme z hlavního prezentačního návrhu hodnotu určenou callerem k analytickému uložení.

**Vstupy:** pole: optional dict s vnořeným navrh a davka_u v U.

**Výstup:** None pro ne-dict pole/navrh nebo chybějící davka_u; jinak přímo uložená hodnota davka_u, včetně 0.0.

**Postup:** Dva isinstance(...,dict) guardy; poté hlavni.get(davka_u). Nekontroluje stav ani numerický typ vrácené hodnoty.

**Vedlejší účinky:** Samo nic neukládá; router následně může zapsat pen_dose_u do vlastní BolusSuggestion podle suggestion_id a user_id.

**Chyby a meze:** Typová anotace Optional[float] není běhová validace: cizí davka_u se vrátí nezměněná. Méně-než-krok dává None jen díky struktuře výstupu na_pero, ne díky zdejší kontrole stavu.

**Návaznosti:** backend/routers/bolus_calculator.py:475 a660; při hodnotě is not None a truthy suggestion_id provede chráněný update/commit, při selhání rollback.

**Čas a souběh:** Synchronní extrakce; neprovádí časové ani transakční záruky callerova zápisu.

[Hlavní funkce na_pero](na-pero-helper.md) má samostatnou individuální kartu;společně tyto dvě stránky pokrývají celý modul.
