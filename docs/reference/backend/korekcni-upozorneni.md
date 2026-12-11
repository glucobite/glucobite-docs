# Reference: serverová upozornění při korekci

[Technický kontrakt](../../technika/korekcni-upozorneni.md). Každá níže uvedená vlastní definice má samostatný význam. Popis vychází ze současného zdroje; nativní nebo provozní průchod se netvrdí.

<a id="symbol-dba5262d9c863cf1"></a>

## _konecne

`SYMBOL-dba5262d9c863cf1` · `backend/services/upozorneni_korekce.py:46`–`47`

```python
_konecne(x: Any) -> bool
```

**Účel:** Ověří, zda hodnota pro číselné větvení upozornění patří mezi Python int/float, není bool a math.isfinite ji označí jako konečnou.

**Vstupy a jednotky:** x: Any; připouští int/float včetně jejich podtříd, bool explicitně vyloučí. None, text a jiné číselné třídy do math.isfinite nepustí.

**Výstup:** Bool výsledku konjunkce; pro nepřijatý typ/bool vrátí False, pro konečné běžné int/float True, pro NaN/±inf False.

**Postup a hranice:** Krátké vyhodnocení isinstance(x,(int,float)) and not isinstance(x,bool) and math.isfinite(x). Nic nepřevádí přes float() před typovou podmínkou.

**Vedlejší účinky:** Žádné vlastní IO, stav, log, mutace ani čtení hodin; jen volá math.isfinite pro povolený typ.

**Chyby a limity:** Nemá catch a není absolutně neházející validační brána: například převod extrémně velkého Python int uvnitř math.isfinite může vyvolat OverflowError. Běžný chybný typ je short-circuit False.

**Volající:** Jen upozorneni_korekce: CGM a target v první bráně, poté rychlost a IOB jednotlivě. Jiný aktivní produkční caller nebyl nalezen.

**Čas a souběh:** Synchronní stateless predikát bez časových jednotek, cache nebo zámku. Neověřuje stáří CGM ani datum hodnoty.

<a id="symbol-0fe56a9a45d38079"></a>

## zaokrouhli_iob

`SYMBOL-0fe56a9a45d38079` · `backend/services/upozorneni_korekce.py:50`–`56`

```python
zaokrouhli_iob(iob: float) -> float
```

**Účel:** Zaokrouhlí IOB určený k textovému zobrazení na desetinu U pomocí výslovného floor vzorce, který nepoužívá Python round().

**Vstupy a jednotky:** iob: float v U podle anotace; samostatná funkce nevaliduje typ, konečnost ani nezápornost. Aktivní caller ji volá až po _konecne(iob) a iob>=0.5.

**Výstup:** Float math.floor(iob*10+0.5)/10 pro úspěšně provedenou aritmetiku; mění pouze zobrazovanou hodnotu iob_u, nikoli vstup IOB.

**Postup a hranice:** Vynásobí deseti, přičte 0.5, vezme floor a vydělí deseti. Pro používané kladné hodnoty jde o záměr půl nahoru; formule není obecné zaokrouhlení záporných vazeb od nuly a podléhá binární float reprezentaci.

**Vedlejší účinky:** Žádné IO nebo mutace; návrat nového číselného výsledku. Neupravuje breakdown ani dávku.

**Chyby a limity:** Žádný catch. Nepodporovaný typ/aritmetika nebo floor nad NaN/inf propagují výjimku. Ani konečný vstup nezaručí konečnost násobení deseti; bool zde není sám odmítnut.

**Volající:** upozorneni_korekce při vytvoření N3 iob_u. Mobilní zaokrouhliIobProText je samostatná identita a zdrojové dvojče, nikoli Python caller.

**Čas a souběh:** Synchronní čistý výpočet bez hodin nebo sdíleného stavu; desetina U je přesnost výstupního textového údaje, nikoli krok podávané dávky.

<a id="symbol-12a4dab24b14830f"></a>

## upozorneni_korekce

`SYMBOL-12a4dab24b14830f` · `backend/services/upozorneni_korekce.py:59`–`88`

```python
upozorneni_korekce(*, cgm: Optional[float], korekcni_cil: Optional[float], rychlost: Optional[float], posledni_jidlo: Optional[datetime], iob: Optional[float], now: datetime) -> list[dict]
```

**Účel:** Sestaví informativní položky N2/N1/N3 z již dostupných hodnot, pokud je CGM přísně nad korekčním cílem; nic z výpočtu dávky nemění.

**Vstupy a jednotky:** Pouze keyword vstupy: cgm a korekcni_cil v mmol/l, rychlost v mmol/l/min, posledni_jidlo datetime nebo None, iob v U nebo None a explicitní now datetime. Běžná čísla musí projít _konecne; jídlo/datetime se tímto predikátem netestují.

**Výstup:** Nový list[dict] v pevném pořadí N2, N1, N3. N2 jen kod; N1 kod+jidlo_v jako původní datetime; N3 kod+iob_u jako zaokrouhlený float. Nedostatečné/nevhodné CGM/target nebo CGM<=target vrátí [].

**Postup a hranice:** První brána vyžaduje konečné CGM a target a cgm>target. N2 přidá při konečné rychlosti<-0.03. N1 počítá (now-posledni_jidlo).total_seconds()/60 a vyžaduje 30<=věk<=180. N3 přidá při konečném iob>=0.5 a zavolá zaokrouhli_iob. Jednotlivé podmínky jsou nezávislé po úvodní bráně.

**Vedlejší účinky:** Bez DB, sítě, logu, mutace vstupů nebo vlastního datetime.now. Vytváří pouze seznam a slovníky; N1 ponechá odkaz na předaný datetime.

**Chyby a limity:** Chybějící rychlost/IOB přeskočí jen danou číselnou větev a None jídlo jen N1. Není všeobecný catch: nekompatibilní datetime (např. naive versus aware), špatný typ jídla/now, číselné overflow nebo chyba zaokrouhlení propagují. Neprovádí vlastní kontrolu freshness/status návrhu, kladné korekční dávky ani nastavení mobilního vypínače.

**Volající:** upozorneni_pro_navrh po dotazu na poslední jídlo a float(cil). Produkční přímé invokace mimo tento wrapper nenalezeny; odkazy ve fixture/testech jsou jen historický kontext, bez replay.

**Čas a souběh:** N1 meze 30 a 180 minut jsou obě včetně; budoucí jídlo nesplní věkový interval. Odečítá předané datetime přímo, bez ensure_utc nebo normalizace zón, s běžnou Python datetime sémantikou. Hlavní route předávají generated_at v aware UTC. N2 je ostrá mez, N3 včetně; čistá funkce nesynchronizuje DB ani senzory.

<a id="symbol-15a11abfd721d24b"></a>

## s_texty

`SYMBOL-15a11abfd721d24b` · `backend/services/upozorneni_korekce.py:91`–`116`

```python
s_texty(upozorneni: list[dict], *, locale: Optional[str], tz: ZoneInfo) -> list[dict]
```

**Účel:** Převede interní upozornění na odpovědní položky s lokalizovaným textem a u N1 s ISO časem.

**Vstupy a jednotky:** upozorneni: list[dict] s kod, u N1 jidlo_v datetime, u N3 iob_u formátovatelné na jednu desetinu; keyword locale a tz. Anotace ZoneInfo nenahrazuje validaci.

**Výstup:** Nový list slovníků: každý má původní kod a text, N1 jidlo_v.isoformat(), N3 původní iob_u. Ostatní vstupní pole se nekopírují. Neznámý kód zůstane v kod, ale dostane text N2.

**Postup a hranice:** Nejprve translator(locale), pak iterace. N1 uloží ISO původního datetime a jen cas pro text převede astimezone(tz).strftime(%H:%M). N3 text formátuje přes f-string :.1f. Všechny jiné kódy jdou do else textu N2. Vstupní pořadí se zachová. Protože IOB předá překladači jako hotový řetězec, desetinná čárka změny N10 (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) se na něj nevztahuje: česká věta zní „Ještě vám působí 1.5 U inzulinu“ s tečkou, zatímco ostatní texty `korekce.*` mají čárku. Číselné pole `iob_u` zůstává 1.5.

**Vedlejší účinky:** Nevykonává vlastní DB/HTTP ani logger, nemění vstupní slovníky. Čte překladové katalogy přes translator; zpracování naive času může použít místní zónu procesu v astimezone.

**Chyby a limity:** Žádný catch. Chybějící povinné klíče způsobí KeyError; nesprávné datetime/tz nebo neformátovatelný iob_u propagují své výjimky. Translator může propagovat neznámý klíč či chybu format. Neznámý kod se neodmítá. I pro prázdný seznam se translator vytvoří před cyklem.

**Volající:** upozorneni_pro_navrh po safe_zoneinfo. Aktivní vstup z upozorneni_korekce obsahuje jen tři známé kódy; neznámý-code fallback je rozhraní helperu, nikoli doložený současný incident.

**Čas a souběh:** Výstupní ISO zůstává v původní reprezentaci datetime; text HH:mm je v předané zóně a neobsahuje datum/offset. Sama funkce nevynucuje aware ani UTC vstup a nečte now. Jazyk určuje předaný locale, nezjišťuje profil sama.

<a id="symbol-01aa3e45490ddaa4"></a>

## posledni_jidlo

`SYMBOL-01aa3e45490ddaa4` · `backend/services/upozorneni_korekce.py:119`–`145`

```python
posledni_jidlo(db, user_id: int, now: datetime, *, vyloucit_klic: Optional[str]=None) -> Optional[datetime]
```

**Účel:** Načte jediný čas posledního nesmazaného meal_event daného uživatele, který není v budoucnosti proti předanému now, s volitelným vyloučením právě počítané události.

**Vstupy a jednotky:** db async session, user_id int, now datetime; keyword vyloucit_klic str nebo None. Vyloučení aktivuje pouze truthy klíč, tedy nikoli None ani prázdný řetězec.

**Výstup:** Optional[datetime] z scalar_one_or_none: timestamp vybraného řádku nebo None. Nevrací celé jídlo, gramy, jeho katalog ani diagnózu.

**Postup a hranice:** Uvnitř lazy importuje select a MealEvent. SELECT jen MealEvent.timestamp WHERE user_id==user_id, deleted_at IS NULL, timestamp<=now, ORDER BY timestamp DESC LIMIT 1. Pokud je vyloucit_klic truthy, přidá idempotency_key!=klíč. Await db.execute a scalar_one_or_none.

**Vedlejší účinky:** Jeden plánovaný read dotaz přes předanou session a lazy import SQLAlchemy/modelu při skutečném volání. Zdroj sám nevolá add/update/delete/commit/rollback ani logger; případné chování sdílené session se neověřovalo spuštěním.

**Chyby a limity:** Výjimky importu, konstrukce nebo vykonání dotazu a čtení výsledku propagují; žádný catch/rollback uvnitř. Není vlastní UUID, timezone, stale/snapshot ani typový validátor. Zvolený timestamp při shodách nepotřebuje další ID pro tento skalární výstup, ale pořadí mezi stejnými časy není výslovně určeno.

**Volající:** upozorneni_pro_navrh pro každý nenull target. /suggest předá meal_event_local_uuid jako vyloučení; /korekce ho nepředá. Nepoužívá mobilní lokální databázi ani nesynchronizované jídlo mimo serverovou session.

**Čas a souběh:** Horní čas timestamp<=now je včetně; bez dolního omezení, věk 30–180 min vyhodnotí až čistá funkce. Datetime sloupec je timezone=True podle MealEvent; helper sám čas nepřevádí a nezamyká řádky ani neslibuje atomický snímek spolu s výpočtem dávky.

<a id="symbol-c049e16ff8106a5d"></a>

## upozorneni_pro_navrh

`SYMBOL-c049e16ff8106a5d` · `backend/services/upozorneni_korekce.py:148`–`185`

```python
upozorneni_pro_navrh(db, *, user_id: int, navrh: dict, cgm: float, rychlost: float, now: datetime, locale: Optional[str], timezone_name: Optional[str], vyloucit_klic: Optional[str]=None) -> list[dict]
```

**Účel:** Doplní informativní korekční upozornění pro již vytvořený návrh: přečte jeho target/IOB, serverový čas posledního jídla a převede výsledek na lokalizované response položky.

**Vstupy a jednotky:** db a keyword user_id, navrh dict, cgm mmol/l, rychlost mmol/l/min, now datetime, locale, timezone_name a volitelný vyloucit_klic. Čte navrh.breakdown.target_cgm a iob_total; sám nepočítá CGM trend, korekční cíl ani IOB.

**Výstup:** Lokalizovaný list[dict] pro pole upozorneni_korekce. Když target_cgm is None, okamžitě []. Jinak vrátí s_texty výsledku čisté funkce; dávku, navrh ani breakdown nemutuje.

**Postup a hranice:** breakdown=navrh.get(breakdown) or {}; cil=breakdown.get(target_cgm). Jen None cíl ukončí před DB. Jinak await posledni_jidlo, poté zavolá čistou funkci s float(cil), původním cgm/rychlost a breakdown.get(iob_total). Vybere safe_zoneinfo(timezone_name, default=PRAGUE_TZ), potom s_texty. Stav návrhu, correction>0 ani vypínač zde netestuje.

**Vedlejší účinky:** Při nenull cíli vyvolá DB read i tehdy, když pozdější finite/CGM brána vrátí prázdno; poté překlad a výběr ZoneInfo. Sám nemá DB zápis/commit/rollback/log ani přímou změnu dávkového výsledku.

**Chyby a limity:** Žádný vlastní catch: chybně tvarované truthy breakdown, float(cil), DB, datetime, zaokrouhlení i překlady mohou propagovat. Falsey breakdown se nahradí {}. Jen target se převádí float(), takže číselný string nebo bool mohou být přijaty jako číslo; IOB se nepřetypuje. /suggest a /korekce zachytí Exception, zalogují a zapíší []; tato konkrétní catch větev neprovádí rollback session.

**Volající:** backend/routers/bolus_calculator.py:suggest a korekce, obě po hlavním výpočtu. Předávají request.current_cgm/current_trend_rate, profilový locale/timezone a aware UTC generated_at pořízený před hlavním výpočtem. suggest navíc vyloučí body.meal_event_local_uuid; korekce ne. Router je aktivní pod /api/v1/bolus-calculator.

**Čas a souběh:** Použije explicitní generated_at, nikoli vlastní pozdější datetime.now; i po await hlavního výpočtu tedy porovnává proti tomuto zachycenému času. Chybějící/neplatný timezone_name přes safe_zoneinfo padá na Europe/Prague. Krok DB a následné čisté zpracování nemají vlastní lock/transaction snapshot ani recheck freshness.

[Technický tok a společné limity](../../technika/korekcni-upozorneni.md).
