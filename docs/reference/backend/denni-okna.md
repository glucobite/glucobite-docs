# Reference lokálních hodinových oken

[Technický kontrakt](../../technika/denni-okna.md). Každá níže uvedená vlastní definice má samostatný význam. Popis vychází ze současného zdroje; nativní nebo provozní průchod se netvrdí.

<a id="symbol-0b78001f43613b3f"></a>

## `v_okne`

`SYMBOL-0b78001f43613b3f` · `backend/services/denni_okna.py:61`

```python
def v_okne(hodina: int, okno: tuple[int, int]) -> bool:
```

**Účel:** Rozhodne o příslušnosti předané místní hodiny k dvoumeznímu oknu včetně možnosti přechodu přes půlnoc.

**Vstupy:** hodina:int a okno=(od,do). Typové anotace samy neověřují rozsah 0–23 ani platnost mezí.

**Výstup:** bool. Při od<do je počátek včetně a konec bez; v opačné větvi stačí hodina>=od nebo hodina<do.

**Postup:** Rozbalí dvojici. Pro od<do vrací od<=hodina<do. Jinak vrací dvě porovnání spojená OR. Od==do tedy u běžných porovnatelných hodin funguje jako celé okno,nikoli prázdné.

**Vedlejší účinky:** Žádné I/O,hodiny,zápis ani změna vstupu. Neprovádí modulo 24,normalizaci časové zóny nebo dělení trvání epizody.

**Chyby a hranice:** Bez catch a vlastní validace. Chybná délka dvojice může vyvolat ValueError,neporovnatelné hodnoty TypeError. Číslo mimo 0–23 nemusí vyvolat chybu a u wrap okna může přesto vyhovět.

**Volající:** je_noc,je_pozdni_vecer,blok_dne; přímo export_report._bloky_vazene_b207 a _calc_night_safety pro řádky i startovní hodiny epizod.

**Čas a souběh:** Jednotka hodina dne ve vstupním lokálním civilním čase. Bez data,offsetu,DST politiky nebo souběžného stavu; správnou konverzi zajišťuje caller.

**Závislosti:** Dvojice okna a nativní porovnání; žádné externí služby.

<a id="symbol-7b9f92e97b6f3d24"></a>

## `je_noc`

`SYMBOL-7b9f92e97b6f3d24` · `backend/services/denni_okna.py:70`

```python
def je_noc(hodina: int) -> bool:
```

**Účel:** Vyhodnotí zdrojovou noční hodinu podle konstanty NOC=(0,6).

**Vstupy:** hodina:int očekávaná jako místní 0–23. Datum nebo časové pásmo nepřijímá.

**Výstup:** bool z v_okne(hodina,NOC),pro platné celé hodiny true 0 až 5 a false od 6.

**Postup:** Jediné delegování do sdíleného membership helperu s NOC; nepočítá jinou noční definici nebo interval přes 22:00.

**Vedlejší účinky:** Pouze návrat bool,bez čtení hodin,DB,logování nebo spuštění alarmu.

**Chyby a hranice:** Přebírá typové chyby porovnání z v_okne. Nekontroluje,že vstup je validní lokální hodina; nejde o validátor timestampu.

**Volající:** okno_hodiny; export_report.detect_hypo_events,detect_hypo_events_uroven2,_detect_tar_episodes a fallback večerního vzorce; activity_glucose_service._is_nocturnal.

**Čas a souběh:** 06:00 již nepatří do tohoto okna. V activity helperu převod to_local může chybět,pak se použije at.hour v jeho původní reprezentaci. Tato funkce převod nikdy nedoplňuje.

**Závislosti:** v_okne; NOC. Komentář o konsenzu není touto statickou kontrolou zdroje nově odborně ověřen.

<a id="symbol-7d7aacb0a849a3fc"></a>

## `je_pozdni_vecer`

`SYMBOL-7d7aacb0a849a3fc` · `backend/services/denni_okna.py:75`

```python
def je_pozdni_vecer(hodina: int) -> bool:
```

**Účel:** Vyhodnotí oddělené pozdně večerní okno podle POZDNI_VECER=(22,24).

**Vstupy:** hodina:int v místním čase,bez data nebo offsetu.

**Výstup:** bool z v_okne(hodina,POZDNI_VECER),pro platné celé hodiny true 22 a 23.

**Postup:** Deleguje na stejný half-open helper; 24 je exkluzivní horní mez,nikoli samostatná platná hodina timestampu.

**Vedlejší účinky:** Bez I/O,změny času nebo generování události.

**Chyby a hranice:** Vlastní validace/catch chybí. Hodina 24 vrátí false,nerozpoznává tím chybný čas jako výjimku.

**Volající:** okno_hodiny a stejné reportové hypo/L 2/TAR převody; _detect_evening_bolus_hypo_pattern používá helper jako fallback při chybějícím flagu.

**Čas a souběh:** 22:00 je včetně,půlnoc již pozdní večer není. Zařazení začátku epizody nemění pozdější průběh do dalšího okna.

**Závislosti:** v_okne; POZDNI_VECER.

<a id="symbol-a1460830474019bf"></a>

## `okno_hodiny`

`SYMBOL-a1460830474019bf` · `backend/services/denni_okna.py:80`

```python
def okno_hodiny(hodina: int) -> str | None:
```

**Účel:** Převede hodinu na jeden ze dvou nočních klíčů nebo výsledek mimo obě okna.

**Vstupy:** hodina:int jako lokální hodina předaná callerem.

**Výstup:** str noc,pozdni_vecer nebo None. Pro platné hodiny 0–23 je None den 06:00–21:59.

**Postup:** Nejprve je_noc,potom je_pozdni_vecer; první shoda vrací příslušnou modulovou konstantu,jinak None. Nevrací všech pět denních bloků.

**Vedlejší účinky:** Žádné; neukládá rozhodnutí a nečte profilovou zónu.

**Chyby a hranice:** None označuje nesoulad s oběma okny,nikoli ověřenou validitu nebo chybějící data. Mimo rozsah může také vrátit None,typová chyba helperů propaguje.

**Volající:** okno_epizody. Přímý vnější aktivní caller tohoto jména v prohledaném backend zdroji nalezen nebyl.

**Čas a souběh:** Klasifikuje samotnou hodinu bez data. Vše závisí na již připravené lokální reprezentaci,ne na UTC převodu uvnitř helperu.

**Závislosti:** je_noc;je_pozdni_vecer;OKNO_NOC;OKNO_POZDNI_VECER.

<a id="symbol-fb58831516054243"></a>

## `blok_dne`

`SYMBOL-fb58831516054243` · `backend/services/denni_okna.py:90`

```python
def blok_dne(hodina: int) -> str:
```

**Účel:** Vybere první z pěti definovaných bloků celého dne podle předané hodiny.

**Vstupy:** hodina:int a modulová uspořádaná BLOKY_DNE s klíčem,popiskem,počátkem a koncem.

**Výstup:** str noc,rano,odpoledne,vecer nebo pozdni_vecer; při žádné shodě ValueError.

**Postup:** Iteruje tabulku v jejím pořadí a přes v_okne vyzkouší příslušnost. Ihned vrací první klíč. Po vyčerpání zvedne ValueError s předanou hodnotou.

**Vedlejší účinky:** Pouze čtení konstantní tabulky v paměti; nepočítá procenta,semafor nebo ISF.

**Chyby a hranice:** Vlastní ValueError vzniká při žádné shodě. Rozsah a runtime typ předem nekontroluje; neporovnatelné hodnoty mohou selhat v helperu. Pro platné celé 0–23 tabulka pokrývá celý den.

**Volající:** V prohledaných aktivních backend callerech nebyla přímá invokace této hodinové funkce nalezena. Report tvoří seznam bloků přímo z BLOKY_DNE. Stejnojmenná funkce services.isf_service.blok_dne má jiný kontrakt a není tento caller.

**Čas a souběh:** Bloky jsou 0–6,6–12,12–18,18–22,22–24 v lokálních hodinách. Neprovádí kalendářní ani DST konverzi a nevytváří pevnou 24 hodinovou dobu v UTC.

**Závislosti:** BLOKY_DNE;v_okne;ValueError.

<a id="symbol-e222ca9fb4bdf761"></a>

## `okno_epizody`

`SYMBOL-e222ca9fb4bdf761` · `backend/services/denni_okna.py:98`

```python
def okno_epizody(zacatek_local: datetime, konec_local: datetime | None = None) -> dict:
```

**Účel:** Přiřadí již vytvořené epizodě noční klíč podle místní hodiny začátku a poznámku o pozdějším místním datu konce.

**Vstupy:** zacatek_local:datetime; konec_local:datetime|None=None. Caller má dodat správně převedené místní datetimes; helper nevyžaduje aware a neověřuje jejich společnou zónu.

**Výstup:** dict se dvěma klíči: okno jako noc/pozdni_vecer/None a pres_pulnoc jako bool.

**Postup:** pres_pulnoc je bool(konec neníNone a konec.date()>zacatek.date()). Okno vzniká výhradně z okno_hodiny(zacatek.hour); konec.hodina nerozhoduje o přiřazení.

**Vedlejší účinky:** Nový dict,bez změny epizody,času nebo zdroje dat. Nevyhledává ani nedělí epizody a nepočítá jejich délku.

**Chyby a hranice:** Bez catch; neplatné objekty mohou vyvolat AttributeError/TypeError. Obrácené pořadí nebo rozdílné zóny nevaliduje. Stejné nebo dřívější datum konce dává pres_pulnoc false,pozdější datum může být i o více dnů.

**Volající:** export_report.detect_hypo_events,detect_hypo_events_uroven2 a _detect_tar_episodes předávají to_local začátku i konce. Noční statistika a renderer pak čtou vzniklé flagy; definice CGM epizod zůstává v cgm_epizody.

**Čas a souběh:** Porovnává civilní data,takže nejde o výpočet uplynulých hodin ani ověření skutečného přechodu půlnoci na časové ose. Např. start 23:50/konec příští 00:30 patří do pozdního večera s poznámkou; to je staticky odvozený příklad,ne nový test.

**Závislosti:** okno_hodiny;datetime.hour/date;bool. Žádná DB,profilová služba nebo vlastní clock.
