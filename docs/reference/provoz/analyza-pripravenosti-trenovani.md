# Diagnostika připravenosti dat pro trénování

[Reference](../README.md) · [Serverové modely](../backend/modely.md) · [Výzkumné datové adaptéry](../backend/model-a-data.md)

**Vlastník oblasti:** vývoj / diagnostika datových vazeb pro modely.

Skript `backend/scripts/analyze_training_readiness.py` vypisuje agregované počty měření, dávek, jídel, odezev a návrhů pro vybrané uživatele. Smyslem přehledu je ukázat dostupné podklady a vazby. Nevrací rozhodnutí, zda je model připravený; vlastní řídicí tok nevolá trénování a neposuzuje klinickou správnost dat.

Popsán je celý současný soubor o 177 řádcích k 6. listopadu 2026, se čtyřmi vlastními funkcemi a modulovým kontextem. Zdrojový otisk je `ddc26294c6bdfd3c235cdc67f35ce79ee9a19358b474bbb1b351f83cb32f109a`. Soubor byl pouze čten; skript, jeho závislosti ani databáze nebyly spuštěny. Skutečné účty, měření, dávky, prostředí a klíče nebyly otevřeny.

## Vstup, výstup a důležité omezení

| Vstup | Chování přečteného souboru |
|---|---|
| Chybějící `--user` | Parser předá `None`; `_run` vybere ID aktivních uživatelů a seřadí je podle ID. |
| `--user` | Text se převádí na `int` a předá přímo jediné analýze. Vlastní ověření existence, aktivity ani kladnosti ID zde není. |

Žádný vlastní parametr časového intervalu, omezení počtu záznamů, výstupního souboru, dry-run nebo apply není definován. Výstupem je text na standardním výstupu. Při skutečném běhu by obsahoval ID uživatele, agregované počty a rozsah časů; žádné takové výsledky nejsou zde doloženy. Řídicí funkce normálně dokončují s `None`, nikoli s booleovským výsledkem nebo uloženým stavem připravenosti.

**Závěrečné slovní hodnocení není vypočtený verdikt.** Věty o „bohatých“ podkladech pro Model A/MIDI a „tenké“ vazbě pro Model B s odkazem na backfill se tisknou bezpodmínečně. Nezmění se ani při nulových počtech. Čísla se do vět dosadí, ale skript podle nich nevybírá text, práh způsobilosti ani PASS. Totéž platí pro popisky „klíčová mezera“ a „strop pro monitor-outcome“: jsou to pevné interpretace výpisu, nikoli samostatně prokázaná zjištění.

Importovanými rozhraními jsou SQLAlchemy `select`, `func`, `and_`, `AsyncSessionLocal` a modely `User`, `GlucoseReading`, `InsulinDose`, `MealEvent`, `MealResponse` a `BolusSuggestion`. Jejich implementace a celá databázová schémata nebyly v této práci čteny. Návazná modelová reference je kontext, ne nové převzetí těchto implementací.

<a id="symbol-3f03a025802abf51"></a>
## Získání skalární hodnoty: `_scalar`

**Identita:** `SYMBOL-3f03a025802abf51`. Současné i původně uložené umístění: řádky 34–35. Parametry `session` a `stmt` ani návrat nemají vlastní typové anotace. Podle použití musí relace nabídnout asynchronní `execute` a jeho výsledek `scalar`.

**Účel a výsledek:** Počká na provedení předaného statementu a vrátí přímo skalární výsledek. `None` sám nenahrazuje nulou. Samotné zavolání asynchronní funkce vytvoří korutinu; práce nastává při čekání na ni.

**Chyby a účinky:** Nemá vlastní validaci nebo catch. Chyby provedení či převodu výsledku se přenesou volajícímu. Helper netiskne a nevolá commit. Skutečný transakční nebo autoflush režim dodané relace tím není určen.

**Volající:** V tomto souboru jej používá `_analyze_user` pro sedmnáct samostatných skalárních dotazů. Jiní volající nebyli dohledáváni mimo vlastněný soubor.

<a id="symbol-d50b40e659edae0d"></a>
## Přehled jednoho uživatele: `_analyze_user`

**Identita:** `SYMBOL-d50b40e659edae0d`. Umístění: řádky 38–150. `user_id` má anotaci `int`, `session` nemá anotaci a deklarovaný návrat je `None`. Jde o asynchronní funkci; sama neověřuje platnost nebo aktivitu ID.

### Co se vybírá

Každá skupina níže je omezena na předané ID uživatele. Dotazy nemají vlastní časové okno.

| Skupina | Přesný rozsah dotazů |
|---|---|
| Měření CGM | Počet, nejnižší a nejvyšší timestamp a počet různých výsledků databázového `date(timestamp)`. Všechny čtyři dotazy vyžadují `is_deleted == False`. |
| Dávky celkem a prime | Aktivní dávky zde znamenají `is_deleted == False`. Počet prime přidává `is_prime == True`. |
| Rychlé dávky a jídlo | Stejný základ doplněný o `insulin_type == "rapid"` a `is_prime == False`; druhý počet vyžaduje `meal_event_id IS NOT NULL`. |
| Dávky a návrh | Počet aktivních dávek s `bolus_suggestion_id IS NOT NULL`; nejde pouze o rychlé dávky. |
| Typy dávek | Počty aktivních dávek seskupené podle `insulin_type`. Výsledek se později řadí v Pythonu. |
| Jídla a odezvy | Jídla mají `deleted_at is None`. Odezvy se počítají celkem a zvlášť s `is_clean == True`. Jiný filtr mazání odezev zde není. |
| Návrhy | Celkem; zvlášť návrhy s `suggested_dose > 0`, s `outcome IS NOT NULL` (bez kontroly neprázdnosti) a s JSON textovým polem `outcome["hypo"].astext == "true"`. Žádný další filtr mazání návrhů zde není. |
| Návrhy s navázanou dávkou | Počet různých ID návrhu po spojení přes `bolus_suggestion_id`. Návrh i dávka patří vybranému uživateli, dávka vyžaduje `is_deleted == False` a návrh kladné `suggested_dose`. |

Poslední spojení nepřebírá filtr rychlého typu nebo ne-prime dávky a neporovnává skutečné množství dávky s návrhem. Více dávek navázaných na stejné ID návrhu nezvyšuje jeho distinct počet. Výsledek dokládá jen tuto softwarovou vazbu, nikoli správnost párování nebo léčebný účinek.

SQL podmínka rovnosti s `False` není totožná s chybějící či `NULL` hodnotou. Počet různých `date(timestamp)` není kontrola souvislého pokrytí, hustoty měření nebo úplných dnů. Soubor neprovádí explicitní převod časové zóny; význam databázového `date` a timestampů závisí na nepřečteném rozhraní úložiště.

### Návraty, formát a selhání

Pro skalární počty používá volající náhradu nepravdivého výsledku nulou. Min/max timestampy se takto nenahrazují a mohou zůstat `None`. Podíl rychlých dávek navázaných na jídlo se při nenulovém jmenovateli násobí procentním faktorem a tiskne formátem `.0f`, tedy bez desetinných míst. Při nulovém jmenovateli se vytiskne pomlčka „—“. Šířka sedmi znaků u počtu měření a osmi u názvu typu slouží pouze zarovnání.

Soubor sestaví sedmnáct skalárních výběrů a jeden seskupený výběr typů dávek. Teprve potom následuje výpis uživatele, agregací a pevných závěrečných vět. Funkce nevrací jejich strukturovanou kopii ani stav připravenosti.

Chyba kteréhokoli dotazu, převodu, formátování nebo výpisu není lokálně zachycena. `sorted(type_rows)` může selhat, pokud vrácené klíče nejsou vzájemně porovnatelné; řazení ve zdroji neošetřuje chybějící typ zvlášť. Tisk může zůstat částečný. Funkce neizoluje chyby jednotlivých sekcí ani neprovádí opakování.

**Účinky a návaznost:** Volá ji `_run`. Vlastní tělo obsahuje výběrové konstrukce a tisk, nikoli insert, update, delete nebo commit. To samo neprokazuje read-only databázové oprávnění, neměnnost importovaných rozhraní nebo jednotný snapshot více dotazů. Deklarovaný návrat je `None`.

<a id="symbol-a420f56b0fe317ac"></a>
## Výběr uživatelů a relace: `_run`

**Identita:** `SYMBOL-a420f56b0fe317ac`. Umístění: řádky 153–166. Vstup `user` má anotaci `Optional[int]`, deklarovaný návrat je `None`; funkce je asynchronní.

Otevře jediný asynchronní kontext `AsyncSessionLocal`. Když `user` není `None`, vytvoří jednoprvkový seznam přímo z něj. Zvlášť nekontroluje existenci nebo aktivitu účtu, takže ani neexistující explicitní ID nevede přes větev „žádní uživatelé“. Bez explicitního ID vybere `User.id` s `is_active == True` a řadí podle ID.

Prázdný seznam vypíše „Žádní uživatelé.“ a vrátí se. Závěrečný nápis `READ-ONLY` se v této větvi netiskne. Neprázdný seznam zpracovává sekvenčně; na každou `_analyze_user` čeká před další. Teprve po všech úspěšných dokončeních vytiskne pevnou závěrečnou větu o nezapsání dat.

Per-user catch, retry nebo pokračování po chybě není. Selhání jednoho uživatele proto zastaví další i závěrečný výpis. Kontext relace je hranicí úklidu při odchodu, ale jeho přesná implementace, transakční izolace, autoflush, commit nebo rollback nebyly z importované závislosti nově potvrzeny. Samotný skript explicitní begin, commit ani rollback nevolá.

<a id="symbol-17f6823840047934"></a>
## Parser a vstupní bod: `main`

**Identita:** `SYMBOL-17f6823840047934`. Umístění: řádky 169–173. Nemá formální argumenty a deklaruje návrat `None`. Vstupem je argumentová řádka přes `argparse`.

Vytvoří parser s popisem diagnostiky, přidá nepovinný `--user` s převodem `int` a defaultem `None`, načte argumenty a předá `args.user` do `_run` přes `asyncio.run`. Chybějící a explicitně zadaný uživatel tedy vedou do výše odlišných větví. Žádná vlastní kontrola kladnosti ID není.

Nápovědu a neplatné argumenty řeší parser svým ukončením; vlastní mapování návratových kódů nebo catch dalších chyb zde není. Běh pod již aktivní událostní smyčkou může selhat v delegovaném `asyncio.run`; soubor nenabízí jiný synchronní obal. Importované implementace nebyly vykonány ani analyzovány.

<a id="local-pymodule-backend-scripts-analyze-training-readiness-py"></a>
## Modulový kontext a dosažitelnost

Původní modulová položka je pouze lokální klíč `LOCAL:PYMODULE:backend/scripts/analyze_training_readiness.py`, nikoli nová kanonická identita nebo pátá funkce. Čtyři funkce zachovávají existující ID. Historické pozice jsou evidovány odděleně od současného čtení; shodný celý otisk s manifestovým záznamem nenahrazuje významové čtení nebo ověření runtime.

Vlastní `main` se volá pod `__main__` na řádcích 176–177. Importy databáze a modelů však stojí mimo tuto podmínku. Z toho, že se při importu nespustí vlastní `main`, nelze odvozovat absenci účinků importovaných modulů. V této práci nebyly importy provedeny a externí spouštěcí call sites nebyly doloženy.

## Ruční příklady hranic — neprovedeno

| Situace | Očekávání odvozené z četby |
|---|---|
| Není explicitní uživatel a výběr aktivních ID je prázdný | Pouze hláška o prázdném výběru; bez závěrečného footeru. |
| Explicitní ID bez odpovídajících záznamů | Přímá analýza může vypsat nulové počty; pevné „bohaté“ a „tenké“ věty se stále tisknou. Existence účtu se zde nepotvrzuje. |
| Nulový počet rychlých dávek | Procentní část je „—“, ne provedené dělení nulou. |
| Chyba uprostřed zpracování uživatelů | Následující uživatelé ani závěrečný footer nejsou garantováni. |
| Chybějící nebo nesrovnatelný typ dávky při řazení | Soubor nemá zvláštní ochranu; záleží na skutečně vrácených klíčích. |
| Více dávek ke stejnému kladnému návrhu | Spojený přehled počítá různá ID návrhu, nikoli počet těchto dávek. |

Všechny příklady mají stav `NOT_EXECUTED`. Žádná skutečná data, dotaz, skript, test ani výpočet připravenosti nebyly spuštěny. Text není doporučením provést diagnostiku nad osobními daty ani potvrzením bezpečnosti, úplnosti dat nebo způsobilosti modelu.
