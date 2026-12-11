# IOB: úplná reference odhadu náběhu nanečisto

[Reference](../README.md) · [Výklad a souvislosti](../../technika/iob-nabeh.md)

Vlastník: backend, výpočet náběhu nanečisto. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 72 kontrol původních čistých funkcí a orchestrace s vymyšleným načítačem, záznamníkem session a konstruktorem výsledku. Původní 1 000násobný bootstrap byl vykonán. Databázové načítání, skutečné CLI, migrace, produkční data a telefonní průchod ověřeny během dokumentace nebyly. U každé funkce níže je tato hranice rozlišena.


## `backend/services/iob_nabeh.py` — celý modul


<a id="symbol-9c5f2fbbd16fa463"></a>

### `Davka`

Identita `SYMBOL-9c5f2fbbd16fa463`.

```python
Davka()
```

Frozen vstup dávky: ID, čas, počet U, podtyp a volitelná vazba na jídlo.

**Účinky, chyby a čas:** Bez I/O, bez vlastní validace částky a času.

**Návaznosti a ověření:** Načítací skript odfiltruje smazané/prime a jiné než rychlé dávky; kandidáti používají i ostatní rychlé dávky jako vylučující události.


<a id="symbol-f487e081371ab7ea"></a>

### `BodCgm`

Identita `SYMBOL-f487e081371ab7ea`.

```python
BodCgm()
```

Frozen CGM bod s časem, hodnotou a identifikátorem zdroje nazvaným senzor.

**Účinky, chyby a čas:** Bez I/O a číselné validace.

**Návaznosti a ověření:** DB cesta předává kanonickou rodinu zdroje, nikoli sériové číslo senzoru.


<a id="symbol-fe17aa509771d665"></a>

### `Kandidat`

Identita `SYMBOL-fe17aa509771d665`.

```python
Kandidat()
```

Frozen dvojice dávky a délky čistého úseku v minutách.

**Účinky, chyby a čas:** Bez I/O, neověřuje smysluplnost délky.

**Návaznosti a ověření:** Kandidátní filtr stanoví nejbližší následnou událost, vyhodnocení CGM kontroluje středy časových oken.


<a id="symbol-eaf645e5070b9f02"></a>

### `Korekce`

Identita `SYMBOL-eaf645e5070b9f02`.

```python
Korekce()
```

Frozen popis vyhodnocené korekce včetně dne, podtypu, startu, zdroje a mapy poklesů na U.

**Účinky, chyby a čas:** Bez I/O; mapa není hluboce neměnná. Chybějící bod má None, nikoli nulu.

**Návaznosti a ověření:** Seskupení po podtypech, mediány, podpora a bootstrap po dnech.


<a id="symbol-0b1e7babd0275e4d"></a>

### `je_rychla_2b`

Identita `SYMBOL-0b1e7babd0275e4d`.

```python
je_rychla_2b(insulin_type: Optional[str]) -> bool
```

Vrátí, zda neprázdný typ po lower patří do osmi přesných rychlých názvů.

**Účinky, chyby a čas:** Čisté, None je False a mezery neořezává.

**Návaznosti a ověření:** Filtr DB načítače; synteticky ověřena i odlišnost od obecné IOB kompatibility.


<a id="symbol-dee500808d584152"></a>

### `kandidati_korekci`

Identita `SYMBOL-dee500808d584152`.

```python
kandidati_korekci(davky: Sequence[Davka], jidla: Sequence[datetime], zachrany: Sequence[datetime], od: Optional[datetime]=None) -> Tuple[List[Kandidat], Dict[str, int]]
```

Vybere nevázané dávky 0,5–20 U od požadovaného počátku; vyloučí jídlo/záchranu za předchozí 3 h a jinou rychlou dávku za 4 h; vrátí kandidáty a počty.

**Účinky, chyby a čas:** Čisté. Hranice minulosti včetně; různé důvody mohou počítat tutéž dávku. Konec je nejbližší událost v následujících 6 h nebo 360 min.

**Návaznosti a ověření:** Volající musí dodat správně filtrované rychlé dávky včetně těch před počátkem. Původní hranice a překryvy důvodů vykonány.


<a id="symbol-2e51e95d37e7649c"></a>

### `okno_cgm`

Identita `SYMBOL-2e51e95d37e7649c`.

```python
okno_cgm(kandidat: Kandidat) -> Tuple[datetime, datetime]
```

Vrátí čas dávky minus 15 a plus 160 minut.

**Účinky, chyby a čas:** Čisté, nezkracuje okno podle cisty_min.

**Návaznosti a ověření:** Jeden CGM dotaz pro každou korekci; skutečně ověřena dvojice hranic.


<a id="symbol-66d084adf2da8a0c"></a>

### `vyber_senzor`

Identita `SYMBOL-66d084adf2da8a0c`.

```python
vyber_senzor(body: Sequence[BodCgm], ts: datetime, prioritni: Optional[str]) -> Optional[str]
```

Zdroje s bodem před podáním seřadí podle preference a četnosti v celém okně; při shodě vyhraje lexikograficky větší identifikátor.

**Účinky, chyby a čas:** Čisté, nevyžaduje minimální procento pokrytí. Preferovaný zdroj vyhraje i při nižší četnosti, pokud má start.

**Návaznosti a ověření:** Výběr jednoho zdroje pro korekci; všechny větve v syntetických kontrolách.


<a id="symbol-c4485cba2756d721"></a>

### `vyber_senzor.lambda#1`

Identita `SYMBOL-c4485cba2756d721`.

```python
lambda s
```

Klíč dvojice počet bodů a identifikátor pro výběr maxima.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Rovnost četnosti neřeší stáří senzoru; ověřena lexikografická shoda.


<a id="symbol-730b239196779b2d"></a>

### `_prumer`

Identita `SYMBOL-730b239196779b2d`.

```python
_prumer(body: Iterable[BodCgm], od: datetime, do: datetime) -> Optional[float]
```

Vrátí aritmetický průměr hodnot v uzavřeném časovém intervalu nebo None bez bodů.

**Účinky, chyby a čas:** Čisté, bez deduplikace, vážení času a kontroly konečnosti/plausibility.

**Návaznosti a ověření:** Start a pět následných oken používají stejný helper.


<a id="symbol-ee8bff9f4ff5e000"></a>

### `vyhodnot_korekci`

Identita `SYMBOL-ee8bff9f4ff5e000`.

```python
vyhodnot_korekci(kandidat: Kandidat, body: Sequence[BodCgm], prioritni: Optional[str]) -> Tuple[Optional[Korekce], Optional[str]]
```

Vybere zdroj, start nejméně 7 mmol/l a poklesy na U v 30/60/90/120/150 min; vrátí Korekce nebo důvod vyřazení.

**Účinky, chyby a čas:** Čisté; chybějící okna None, datum z timestampu. Kontroluje čistotu středu, ale průměr ±10 min neomezuje koncem čistého úseku.

**Návaznosti a ověření:** Původní funkce synteticky prokázala zahrnutí bodu 160 při čistém úseku 150; použitelná korekce nemusí mít žádné budoucí body.


<a id="symbol-5a31389d38b0a0ce"></a>

### `ciste_korekce`

Identita `SYMBOL-5a31389d38b0a0ce`.

```python
ciste_korekce(davky: Sequence[Davka], jidla: Sequence[datetime], zachrany: Sequence[datetime], body: Sequence[BodCgm], prioritni: Optional[str]=None) -> Tuple[List[Korekce], Dict[str, int]]
```

Spojí kandidátní a CGM filtr nad předanou sadou a doplní diagnostické počty.

**Účinky, chyby a čas:** Čisté, nepřijímá počátek sledovaného období; produkční skript používá dílčí funkce a vlastní načítání oken.

**Návaznosti a ověření:** Přímý helper pro malé vstupy a testy, skutečně vykonán.


<a id="symbol-1d27da051b52bd54"></a>

### `podle_subtypu`

Identita `SYMBOL-1d27da051b52bd54`.

```python
podle_subtypu(korekce: Iterable[Korekce]) -> Dict[str, List[Korekce]]
```

Seskupí korekce podle přesného řetězce podtypu.

**Účinky, chyby a čas:** Čisté, podtyp zde nevaliduje ani nenormalizuje.

**Návaznosti a ověření:** odhady_uzivatele následně volá samostatný odhad každé skupiny.


<a id="symbol-0560df545510da36"></a>

### `mediany`

Identita `SYMBOL-0560df545510da36`.

```python
mediany(korekce: Sequence[Korekce]) -> Dict[int, Tuple[Optional[float], int]]
```

Pro každý z pěti časů vrátí medián dostupných poklesů a počet hodnot.

**Účinky, chyby a čas:** Čisté, každá minuta může mít jiné korekce. Vynechá None, nikoli obecně neplatná nebo záporná čísla.

**Návaznosti a ověření:** Normalizace i každý bootstrap přepočítávají tuto statistiku.


<a id="symbol-b0aa8c0a7c5a754b"></a>

### `podily_maxima`

Identita `SYMBOL-b0aa8c0a7c5a754b`.

```python
podily_maxima(med: Dict[int, Tuple[Optional[float], int]]) -> Optional[Dict[int, float]]
```

Vyžaduje všech pět mediánů a kladný medián v 150 min; vrátí jejich poměr k tomuto poslednímu mediánu, jinak None.

**Účinky, chyby a čas:** Čisté. Referencí je 150 min, nikoli skutečné maximum; podíly mohou být záporné nebo nad jednou.

**Návaznosti a ověření:** Fit a bootstrap; chybějící čas a nulový pokles skutečně ověřeny.


<a id="symbol-86850809e9e7fbb5"></a>

### `model_podil`

Identita `SYMBOL-86850809e9e7fbb5`.

```python
model_podil(t: float, dia: int, peak: int) -> float
```

Vrátí podíl modelově již odeznělého IOB v čase t vůči odeznělé části ve 150 min.

**Účinky, chyby a čas:** Čisté, používá původní exponenciální IOB frakci a pevnou DIA. Nemá vlastní ochranu nulového jmenovatele ani validaci parametrů.

**Návaznosti a ověření:** Modelová křivka a detail výsledku; normalizace a známý vrchol prověřeny.


<a id="symbol-c4543cf90c17ea63"></a>

### `mrizka_peaku`

Identita `SYMBOL-c4543cf90c17ea63`.

```python
mrizka_peaku(dia: int) -> List[int]
```

Vytvoří vrcholy od 25 po 5 minutách do min(150, nejbližší dolní pětiminuta pod DIA/2 s rezervou 5).

**Účinky, chyby a čas:** Čisté; nevalidní malá DIA může dát prázdnou mřížku, helper není validátor nastavení.

**Návaznosti a ověření:** Analytická mřížka může přesahovat povolené uživatelské meze; čtyři DIA hrany ověřeny.


<a id="symbol-f112d06d991912a9"></a>

### `_krivky_modelu`

Identita `SYMBOL-f112d06d991912a9`.

```python
_krivky_modelu(dia: int) -> Dict[int, Dict[int, float]]
```

Předpočítá pět normalizovaných modelových bodů pro každý vrchol mřížky.

**Účinky, chyby a čas:** Čisté, vrací novou mapu.

**Návaznosti a ověření:** Opakované bootstrapové fitování sdílí stejné pevné křivky bez změny DIA.


<a id="symbol-3c5bb4c5837a7dbe"></a>

### `fit_peak`

Identita `SYMBOL-3c5bb4c5837a7dbe`.

```python
fit_peak(podily: Dict[int, float], dia: int, *, krivky: Optional[Dict[int, Dict[int, float]]]=None, preferovany: Optional[int]=None) -> Tuple[int, float]
```

Najde nejmenší součet pěti čtvercových odchylek po zaokrouhlení na 12 míst; shodu řeší blízkostí preferovanému a pak nižším vrcholem.

**Účinky, chyby a čas:** Čisté, volitelné předpočtené křivky. Prázdná mřížka selže assertion; preferovaný 0 se chová jako nezadaný.

**Návaznosti a ověření:** Známý vrchol 50, nulová chyba a obě pravidla shody skutečně ověřeny.


<a id="symbol-05ac8fda8339213c"></a>

### `_percentil_rank`

Identita `SYMBOL-05ac8fda8339213c`.

```python
_percentil_rank(serazene: List[int], q: float, *, nahoru: bool) -> int
```

Z indexu q krát N−1 vezme dolní nebo horní celé pořadí v seřazeném seznamu.

**Účinky, chyby a čas:** Čisté, neinterpoluje; prázdný seznam IndexError.

**Návaznosti a ověření:** Vnější hrany bootstrapového intervalu 2,5/97,5 %.


<a id="symbol-285c9b16058da131"></a>

### `bootstrap_po_dnech`

Identita `SYMBOL-285c9b16058da131`.

```python
bootstrap_po_dnech(korekce: Sequence[Korekce], dia: int, *, iteraci: int=BOOTSTRAP_ITERACI, seed: int=BOOTSTRAP_SEED, krivky: Optional[Dict[int, Dict[int, float]]]=None, preferovany: Optional[int]=None) -> Tuple[Optional[int], Optional[int], int]
```

Vybírá celé dny s opakováním, přepočítává mediány a fit, vrací interval a počet platných opakování; při méně než polovině platných interval chybí.

**Účinky, chyby a čas:** Čisté a deterministické pro seed. Prázdný vstup vrací None/None/0; neprázdný s iteraci=0 končí IndexError, běžné volání používá 1 000.

**Návaznosti a ověření:** Původních 1 000 opakování skutečně vykonáno včetně opakovatelnosti; nešlo o odhad ze skutečných pacientských dat.


<a id="symbol-05f48fae08c6bc17"></a>

### `OdhadNabehu`

Identita `SYMBOL-05f48fae08c6bc17`.

```python
OdhadNabehu()
```

Dataclass celého výsledku: parametry, počty, stav/důvod, fit, interval, návrh, SSE, podpora bootstrapu, křivka, detail a verze.

**Účinky, chyby a čas:** Bez I/O a vlastní validace; mutovatelný, None znamená neznámý výsledek.

**Návaznosti a ověření:** Mezivrstva mezi čistým výpočtem a samostatnou tabulkou odhadů.


<a id="symbol-5c500a7a44a49b67"></a>

### `OdhadNabehu.to_dict`

Identita `SYMBOL-5c500a7a44a49b67`.

```python
to_dict(self) -> dict
```

Převede všechna pole odhadu na pojmenovaný slovník s insulin_subtype.

**Účinky, chyby a čas:** Čisté; detail a křivku předává jako stejné mapy, není hluboká kopie.

**Návaznosti a ověření:** Diagnostický výpis skriptu a dokumentační kontrola, širší kontrakt než API pro mobil.


<a id="symbol-d372eeb8f79e61b6"></a>

### `_krivka_json`

Identita `SYMBOL-d372eeb8f79e61b6`.

```python
_krivka_json(med, podily, dia, peak_fit, peak_dnes) -> Dict[str, dict]
```

Pro každý čas uloží medián, počet, podíl dat a modelu odhadu/současného nastavení, čísla zaokrouhlí na tři místa.

**Účinky, chyby a čas:** Čisté; model dnešní sady vytváří i při nedostatku dat, neznámý fit zůstává None.

**Návaznosti a ověření:** Detail DB řádku a výpis, nikoli stručné mobilní API.


<a id="symbol-1f6126f8c9ac74e5"></a>

### `navrh_podle_runbooku`

Identita `SYMBOL-1f6126f8c9ac74e5`.

```python
navrh_podle_runbooku(subtyp: str, dia: int, peak_dnes: int, fit: int, interval: Tuple[Optional[int], Optional[int]]) -> Tuple[Optional[int], str, str]
```

Je-li dnešní vrchol mimo interval, omezí fit na platné meze a posune návrh nejvýše o 10 min; jinak vrátí stav bez změny nebo neznámý.

**Účinky, chyby a čas:** Čisté, bez historie a časovače čtyř týdnů, bez zápisu a bez aplikace. Hranice intervalu včetně.

**Návaznosti a ověření:** Přesné stavy, omezení cíle a oba směry kroku synteticky ověřeny.


<a id="symbol-055cea2f93832d52"></a>

### `odhad_nabehu`

Identita `SYMBOL-055cea2f93832d52`.

```python
odhad_nabehu(korekce: Sequence[Korekce], *, subtyp: str, dia: int, peak_dnes: int, zdroj_nastaveni: Optional[str]=None, iteraci: int=BOOTSTRAP_ITERACI, seed: int=BOOTSTRAP_SEED) -> OdhadNabehu
```

Pro již oddělený podtyp spočítá podporu 15 korekcí/10 dnů s bodem 150, křivku, mřížkový fit, interval a hypotetický návrh.

**Účinky, chyby a čas:** Čisté; typy korekcí znovu nefiltruje. Ruční/migrované nastavení jen označí; neblokuje hypotetický návrh. Okraj mřížky je pouze příznak.

**Návaznosti a ověření:** Úplná syntetická cesta fitu, málo korekcí/dnů, nulový pokles a chybějící čas ověřeny; DIA je současná hodnota pro celou skupinu.


<a id="symbol-c3d1de882582280f"></a>

### `popis_radku`

Identita `SYMBOL-c3d1de882582280f`.

```python
popis_radku(r) -> dict
```

Z ORM či stejného objektu vytvoří stručné API včetně None, stavu, počtů, intervalu, příznaku ruční sady a ISO data.

**Účinky, chyby a čas:** Čisté, nečte aktuální parametry a neposílá křivku/SSE. Chybějící detail doplní minimy 15/10 a ručním False.

**Návaznosti a ověření:** GET nabeh-nanecisto; prázdný odhad zůstává null a čas serializován, skutečně ověřeno.


## `backend/scripts/prepocet_nabehu_inzulinu.py` — celý modul


<a id="symbol-966e394bc8aa5e24"></a>

### `DataUzivatele`

Identita `SYMBOL-966e394bc8aa5e24`.

```python
DataUzivatele()
```

Odpojené vstupy jednoho účtu: dávky/jídla/záchrany, preference, současná mapa parametrů, asynchronní CGM callback a poznámky.

**Účinky, chyby a čas:** Dataclass bez I/O a validace; načítání provede až callback.

**Návaznosti a ověření:** Umožňuje vykonat původní jádro nad vymyšlenými daty bez skutečné DB.


<a id="symbol-c30bb69ad9847dfb"></a>

### `_utc`

Identita `SYMBOL-c30bb69ad9847dfb`.

```python
_utc(t: datetime) -> datetime
```

Naivní datetime opatří UTC, již zónovaný ponechá.

**Účinky, chyby a čas:** Čisté, neprovádí konverzi reprezentace již zónovaných časů.

**Návaznosti a ověření:** Převod DB časů a denní skupiny korekcí.


<a id="symbol-869b8ca86e661921"></a>

### `subtyp_davky`

Identita `SYMBOL-869b8ca86e661921`.

```python
subtyp_davky(dose, pen_subtypes: dict) -> str
```

Vybere explicitní podtyp, mapu podle jména pera, rozpoznání názvu či Fiaspu a nakonec NovoRapid; lower výsledek ověří proti šesti podtypům.

**Účinky, chyby a čas:** Čistý výpočet s lokálními importy helperů, nečte DB. Neznámý podtyp nahradí NovoRapidem.

**Návaznosti a ověření:** Stejné pořadí pro korekce jako IOB; tělo a návaznost přečteny, tento wrapper v nových 72 kontrolách nevykonán.


<a id="symbol-1d0cb7687be3c646"></a>

### `_uzivatele`

Identita `SYMBOL-1d0cb7687be3c646`.

```python
_uzivatele(session: AsyncSession, od: datetime) -> List[int]
```

Vrátí seřazená unikátní neprázdná user_id s dávkou od počátku období.

**Účinky, chyby a čas:** Jeden čtecí SQL dotaz bez horní meze a bez filtru smazání/prime/rychlosti.

**Návaznosti a ověření:** Automatický výběr účtů; následný načítač filtruje analýzu, SQL cesta zde pouze přečtena.


<a id="symbol-6415bd0e80e10d80"></a>

### `nacti_data_z_db`

Identita `SYMBOL-6415bd0e80e10d80`.

```python
nacti_data_z_db(session: AsyncSession, uid: int, od: datetime, do: datetime) -> DataUzivatele
```

Načte odpojené dávky/jídla/záchrany, perové podtypy, současné nastavení a preferenci zdroje; vytvoří CGM callback.

**Účinky, chyby a čas:** Čte DB konkrétního účtu. Dávky od počátku minus 4 h do konce; jídla/záchrany do konce plus 6 h. Bez zápisu parametrů.

**Návaznosti a ověření:** Celé tělo čteno; dokumentační jádro mělo výslovně vlastní načítač, skutečná DB nebyla použita.


<a id="symbol-049b55641cb243d4"></a>

### `nacti_data_z_db.nacti_cgm`

Identita `SYMBOL-049b55641cb243d4`.

```python
nacti_cgm(a: datetime, b: datetime) -> List[nab.BodCgm]
```

Pro jedno uzavřené okno načte timestamp/value/source nesmazaných, nekalibračních a nemock záznamů účtu; převede zdroj na rodinu.

**Účinky, chyby a čas:** Čtecí SQL dotaz, bez quality_flag, pokrytí či sériového čísla senzoru; výjimky nepolyká.

**Návaznosti a ověření:** Každá korekce má vlastní dotaz. Staticky přečteno, v syntetické orchestrace nahrazeno callbackem nad vlastními body.


<a id="symbol-2a23ea5107c927b0"></a>

### `odhady_uzivatele`

Identita `SYMBOL-2a23ea5107c927b0`.

```python
odhady_uzivatele(data: DataUzivatele, od: datetime, *, iteraci: int=nab.BOOTSTRAP_ITERACI) -> tuple[List[nab.OdhadNabehu], Dict[str, int]]
```

Vyfiltruje kandidáty od požadovaného počátku, načte jejich okna, rozdělí použitelné korekce podle podtypů a vypočítá odhady s diagnostikou.

**Účinky, chyby a čas:** Asynchronní čtení přes dodaný callback; pro podtyp bez použitelné korekce nevytváří řádek ani malo_dat. Fallback parametrů vyžaduje mapu NovoRapidu.

**Návaznosti a ověření:** Původní tělo vykonáno přes prepocet nad 15 vymyšlenými dny; žádný zápis do nastavení.


<a id="symbol-8c00ad9ceb0fe351"></a>

### `radek_z_odhadu`

Identita `SYMBOL-8c00ad9ceb0fe351`.

```python
radek_z_odhadu(uid: int, o: nab.OdhadNabehu)
```

Převede celý odhad na nový IobNabehOdhad s cílovým user_id.

**Účinky, chyby a čas:** Konstrukce ORM objektu, sama jej nepřidává/commitne; lokální import modelu.

**Návaznosti a ověření:** Syntetická kontrola výslovně nahradila konstruktor záznamníkem, nešlo o skutečný SQL INSERT.


<a id="symbol-95bafea74082f061"></a>

### `_f`

Identita `SYMBOL-95bafea74082f061`.

```python
_f(x) -> str
```

Pro None vrátí pomlčku, jinak str hodnoty.

**Účinky, chyby a čas:** Čisté, nerozlišuje další typy a nelokalizuje čísla.

**Návaznosti a ověření:** Konzolové výpisy zachovávají rozdíl nuly a chybějícího údaje.


<a id="symbol-38835ad4e80d6092"></a>

### `prepocet`

Identita `SYMBOL-38835ad4e80d6092`.

```python
prepocet(session, *, apply: bool, user_ids: Optional[Iterable[int]]=None, dni: int=VYCHOZI_DNI, ted: Optional[datetime]=None, nacti_data: Optional[Callable[..., Awaitable[DataUzivatele]]]=None, vypis: Callable[[str], object]=print, iteraci: int=nab.BOOTSTRAP_ITERACI) -> dict
```

Pro vybrané účty a období zavolá načítač a odhady, vytiskne souhrny/křivky, vrátí slovník; při apply přidá pouze odhady a jednou flushne.

**Účinky, chyby a čas:** Žádný vlastní commit. Bez apply žádné add ani flush; při chybě předá výjimku volajícímu. Výpis obsahuje citlivé souhrny skutečného provozu.

**Návaznosti a ověření:** Oba režimy původního těla ověřeny se záznamníkem a vlastními daty; 30 callback oken za dva běhy, žádná skutečná session.


<a id="symbol-e58aae096016683e"></a>

### `_hlavni`

Identita `SYMBOL-e58aae096016683e`.

```python
_hlavni(args: argparse.Namespace) -> int
```

Otevře skutečnou async session, spustí jádro, při apply commitne jinak rollback; při BaseException rollbackne a předá chybu.

**Účinky, chyby a čas:** DB a konzole; engine.dispose až po úspěšném dokončení bloku. Jeden společný transakční obal všech účtů.

**Návaznosti a ověření:** Pouze úplné čtení; databázové spojení a CLI při dokumentaci záměrně nevykonány.


<a id="symbol-05ee8a93bb8f7d59"></a>

### `main`

Identita `SYMBOL-05ee8a93bb8f7d59`.

```python
main(argv: Optional[list]=None) -> int
```

Parsuje volby dry-run/apply, opakovaného uživatele a délku období 180; konflikt přepínačů či méně než 14 dnů vrátí 2, jinak spustí async obal.

**Účinky, chyby a čas:** CLI, konzole a následná DB cesta. Bez apply je výchozí nanečisto; není zde plánovač opakování.

**Návaznosti a ověření:** Pouze úplné čtení, nikoli spuštění provozního skriptu; hranice čistých helperů se neopírají o validaci CLI.
