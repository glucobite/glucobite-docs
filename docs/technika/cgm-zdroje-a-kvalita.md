# Příjem CGM, kvalita a výběr aktuálního zdroje

[Technická příručka](README.md) · [Uživatelský návod k senzorům](../uzivatel/senzory.md) · [Matematická karta](../medicina/cgm-a-cas.md) · [Úplná reference 48 symbolů](../reference/backend/cgm-zdroje.md)

Server řeší dvě odlišné otázky: zda má přijaté měření dostat poznámku o podezřelé kvalitě a kterou z dostupných hodnot použít jako aktuální glykémii. Poznámku přiděluje `cgm_ingest_guard`; volbu mezi zdroji provádí `cgm_source_priority`. Výsledek závisí také na dotazu, který oběma funkcím dodá vstupy. Samotný výběrový helper nepředstavuje úplnou validaci měření.

Jde o aktivní serverovou logiku v [dokumentovaném snímku](../zmeny/vydani.md). Telefon má vlastní implementaci a místní nastavení; krátkodobě se může lišit od serveru, pokud změna preference ještě nebyla synchronizována. Kapitola popisuje server. Neprokazuje vlastnosti konkrétního fyzického senzoru ani klinickou vhodnost nastavených mezí.

## Cesta od poskytovatele k použití

1. Libre poller nebo Dexcom služba převede odpověď poskytovatele na položky CGM. Metadata senzoru či trendu předá kontrole kvality.
2. `evaluate` vrátí seznam příznaků ve stejném pořadí a délce. Měření nemaže ani nepřerovnává. Když kontrola vyvolá běžnou výjimku, obě přečtená volající místa chybu zalogují a pokračují bez nových příznaků.
3. `GlucoseService.create_batch` ukládá přijaté položky, případně doplní příznak již existujícímu záznamu. Rozpoznání duplicity, validace příjmu a zamítnutí neznámého zdroje jsou samostatné kroky. Tvrzení „kontrola kvality nic nezahazuje“ neznamená, že aplikace přijme libovolně neplatný vstup.
4. Aktuální údaj se vybírá ze známých rodin zdrojů podle preference. Statistické dotazy mohou příznaky kvality vyloučit; aktuální výběr a alarmový helper je samy nefiltrují.
5. Příjemce výběru uplatní vlastní pravidla zobrazení, stáří, trendu a dalšího výpočtu. Vybraný bod ještě sám neznamená odeslané upozornění nebo dostupný návrh dávky.

Samotné `evaluate` nemá vlastní databázovou historii a zamrznutí hledá jen ve vstupní sekvenci. Serverové pollery Libre a Dexcom mu dál předávají právě svou dávku. Nová mobilní větev B-3 však před voláním načte pro zdroje bez serverového polleru omezený kontext stejného uživatele a stejných aliasů z DB; `evaluate_with_context` jej spojí s validními položkami dávky a vrátí jen příznaky nových položek. Kontext tedy poskytuje caller, ne guard.

## Společný registr zdrojů

| Rodina a štítek | Hodnoty pole `source` | Pravidla vestavěného adaptéru |
|---|---|---|
| `libre_linkup`, Libre | `libre_api`, `libre2`, `libre3`, `libre_ble` | Metadata stavu, 15 dní životnosti, 60 minut zahřívání; zamrznutí nejméně 90 minut a 5 bodů |
| `dexcom_share`, Dexcom | `dexcom_share`, `dexcom_g7` | Neznámý stav senzoru; zamrznutí nejméně 90 minut a 8 bodů; dva textové stavy nespolehlivého trendu |
| `syai`, Syai | `syai_app` | Neznámý stav senzoru; konfigurované zamrznutí nejméně 90 minut a 8 bodů; data zapisuje telefon |

Registrace Syai zpřístupňuje alias `syai_app` identifikaci rodiny, preferenci i guardu. Syai nemá serverový poller (`server_poller=false`), a proto jej `phone_ingest_guards()` vybere pro mobilní příjem. `GlucoseService.prijmi_z_mobilu` po položkové validaci načte až 3000 řádků stejného uživatele a Syai aliasu od nejstaršího bodu dávky minus 90 minut do nejnovějšího bodu dávky, vynechá stejné idempotency klíče a předá kontext spolu s dávkou guardu. Libre a Dexcom mají `server_poller=true`, takže se v této mobilní větvi znovu nehodnotí. Příznak vzniká na serveru; telefon jej neposílá.

Rodina je identita způsobu získávání dat, nikoli sériové číslo senzoru. Dvě měření `libre2` a `libre3` soutěží o jediný poslední bod Libre. Uvedení aliasu v registru samo nedokládá dostupnost samostatné integrace nebo přímého BLE čtení v uživatelské aplikaci.

Porovnání aliasů je přesné a rozlišuje velikost písmen. `manual`, `mock` a neznámé texty se ve výběru mezi senzory vynechají. Registr dodává také katalog a štítky pro preference. `register_guard` umí zdroj přidat za běhu procesu; opakované ID bez `replace=True` vyvolá `ValueError`. Přepis existujícího ID nemění jeho pořadí. Kolizi stejného aliasu mezi dvěma různými adaptéry registr nezakazuje: při hledání vyhraje první odpovídající adaptér. Rozšíření registru nenahrazuje úpravu dalších vstupních kontraktů, které mají vlastní seznam přijímaných zdrojů.


## Telefonní kontext B-3: přesné hranice

Mobilní caller pracuje jen s položkami, které prošly vstupním modelem. Pro každý guard bez serverového polleru vybere pozice jeho aliasů, dotáže stejný účet a zdroj v časovém okně a volá `evaluate_with_context`. Dotaz je ve savepointu; jakákoli výjimka se zachytí, zaloguje se typ chyby a příjem pokračuje s `quality_flags=None`.

Dotaz dnes nefiltruje `is_deleted` ani `is_calibration`. Strop 3000 řádků je ochrana velikosti dotazu, nikoli záruka úplnosti libovolně husté historie. Chyba jednoho telefonního guardu vrátí `None` pro celou pomocnou větev, tedy neponechá ani případné příznaky dříve zpracované rodiny. Guard nic nezahazuje; jiné validační, databázové, auditní nebo commit chyby mají samostatné chování.

`evaluate_with_context` předá `SensorState.unknown()`; neodvozuje warm-up, expiraci ani přítomnost senzoru. U Syai se tak v této cestě uplatňuje frozen heuristika. Závěrečný fail-open krok `evaluate` odstraní příznak u číselné hodnoty nejvýše 4,0 mmol/L a u nečitelného čísla. Tato bezpečnostní volba neříká, že hodnota je správná nebo že ji lze klinicky použít.

Při rozšíření registru nestačí samotné `server_poller=false`: telefonní service přeskočí záznam s nekladným `frozen_span_minutes` nebo `frozen_min_points`. Dotaz nemá vlastní timeout; savepoint a fail-open catch jsou ochranné kroky, nikoli časová či transakční záruka. Limit 3000 se uplatní před vyřazením klíčů nové dávky, takže tyto duplicity mohou zmenšit použitelný starší kontext. Překrývají-li se aliasy více telefonních rodin, pozdější vyhodnocení stejných pozic může nahradit dřívější flags. Výsledek tohoto helperu nemění starší kontextové řádky; samostatná větev duplicity v create_batch však může doplnit původně prázdný uložený příznak.

## Jak vzniká příznak kvality

Výstup obsahuje `flags` a počty jednotlivých příznaků v `counts`. `flagged` počítá položky s příznakem odlišným od `None`. `None` zde znamená pouze nepřidělení příznaku touto kontrolou; není to osvědčení správnosti měření.

První použitelné pravidlo má přednost, kromě závěrečné výjimky nízké hodnoty:

1. **Nepřítomnost.** Při známém stavu a `present=False` dostane `sensor_inactive` měření s časem alespoň `absent_since`. Chybí-li tento čas, použije se předaný `now`, jinak aktuální UTC. Historické body před touto hranicí se kvůli nepřítomnosti neoznačí.
2. **Expirace.** Je-li stav známý, hlásí expiraci a neznáme `expires_at`, označí se celá dávka jako `sensor_expired`. Při známém konci se pro každé dosud neoznačené měření použije striktní podmínka `timestamp > expires_at`; přesná rovnost ještě neoznačuje. Čas konce se používá i při `known=False`, pokud jej volající přesto dodá.
3. **Zahřívání.** Dosud neoznačený bod v intervalu `[activated_at, activated_at + warmup_minutes)` dostane `warmup`. Dřívější historie patřící předchozímu senzoru se tímto pravidlem nemění. I zde rozhoduje přítomnost času aktivace, nikoli samotné `known`.
4. **Trend.** U Dexcomu `notcomputable` a `rateoutofrange` po oříznutí mezer a převodu na malá písmena vytvoří `trend_unreliable`. Metadata jsou zarovnaná indexem; kratší seznam pokrývá jen svůj začátek. Dřívější příznak zůstává.
5. **Zamrznutí.** Shodná řada s dostatečným počtem bodů a rozpětím dostane `frozen`, ale pouze tam, kde ještě příznak není.
6. **Výjimka hodnoty nejvýše 4,0 mmol/L.** Na závěr se jakýkoli příznak této položky odstraní. Také nečitelná číselná hodnota zachycená jako `TypeError` nebo `ValueError` se ponechá bez příznaku; její platnost musí vyřešit jiná vrstva. `NaN` nemá stejný účinek, protože porovnání s 4,0 není pravdivé.

Toto pořadí má praktický důsledek: dlouhá shodná řada označená `trend_unreliable` nedostane silnější `frozen`. Protože statistický filtr samotný nespolehlivý trend přijímá, taková řada jím projde. Nejde o souběžnou množinu všech nalezených problémů; každý bod má jen jeden příznak.

## Co přesně znamená zamrzlá řada

Helper seřadí indexy bodů s platným objektem `datetime`. Původní pořadí výsledných příznaků zachová. Klíčem rovnosti je celočíselné `raw_value` v mg/dL; bez něj se používá `value` v mmol/L zaokrouhlené na jedno desetinné místo. Rozdílný klíč nebo nečitelná hodnota řadu ukončí. Python zde považuje i `bool` za celé číslo; tato drobná vlastnost helperu není příslibem přijetí takového vstupu celým API.

Počet musí dosáhnout minima adaptéru a čas posledního minus prvního bodu musí být alespoň 90 minut. **Mezi sousedními body není samostatný limit mezery ani požadavek pravidelné kadence.** Pět stejných Libre bodů rozložených po třech hodinách proto tuto podmínku splní. Stejně tak helper nerozděluje řadu podle fyzického sériového čísla; očekává vhodně sestavenou dávku od volajícího. Přesná shoda klíče neprokazuje fyzické odpojení senzoru.

Časy se v této vrstvě automaticky nepřevádějí z naive na UTC. Smíšení časů bez pásma a s pásmem může vyvolat `TypeError`. Serverové volající místo zachytí selhání kontroly jako celku a uloží data bez nových příznaků. Není správné tvrdit, že každý vadný tvar vždy jen dostane vlastní příznak.

## Stav Libre a metadata Dexcomu

Libre adaptér čte objekt `sensor` z odpovědi spojení. Chybějící objekt znamená známou nepřítomnost; prázdný objekt je naopak přítomný senzor s neznámou aktivací. Sériové číslo bere z neprázdného `sn`, případně `s`, pokud výsledkem je text.

Číselné `a` interpretuje jako epochu v sekundách. Boolean nepřijme jako aktivaci. Neplatná či příliš velká epocha zachycená při konverzi znamená přítomný senzor bez ověřené aktivace. Konec spočítá přičtením pevných 15 dní; pole `w` pro tento výpočet nepoužívá. `expired` je pravdivé až striktně po konci. Jsou to implementační pravidla adaptéru, nikoli obecná specifikace všech výrobků Libre. `absent_since` samotný převodník nedopočítává; trvalé sledování prvního hlášení nepřítomnosti zajišťuje poller.

Dexcom adaptér zkouší nejprve textové `trend_direction`, teprve při netextové hodnotě `trend_description`. Prázdný text je stále text, takže druhou hodnotu nepoužije. Bez textu vrátí prázdná metadata. Serverový příjem předává neznámý stav senzoru a nevyrábí si z trendu datum aktivace nebo expirace.

## Zápis příznaku a jeho čtenáři

`quality_flags` v `create_batch` odpovídá seznamu už zvalidovaných položek, nikoli původnímu mobilnímu poli včetně odmítnutých. Kratší seznam doplní zbytek jako `None`. U duplicity se příznak doplní pouze tehdy, když nový není `None` a uložený dosud je `None`. Existující příznak se touto cestou nemaže ani nepřepisuje. Samotné doplnění příznaků vyvolá commit i bez nových měření. Pozdější čisté vyhodnocení stejného bodu tedy automaticky nevyčistí dřívější označení.

Statistická SQL podmínka přijímá `NULL` nebo hodnotu mimo čtveřici `sensor_inactive`, `sensor_expired`, `warmup`, `frozen`. Přijímá `trend_unreliable` i dosud neznámý textový příznak. Jde o seznam vyloučení, nikoli seznam povolených hodnot. Příjemce přidává své další filtry, například účet, období, kalibrace, smazání a výběr zdroje. Reportové porovnání senzorů potřebuje oba zdroje; běžná metrika naproti tomu brání dvojímu započtení stejného času.

## Preference: čtení a změna

Preference žije pod `data_source_preferences.cgm`. Ostatní klíče sdílené mapy patří například wearable zdrojům. Hodnota má `mode` rovné `latest` nebo `prefer` a volitelné `preferred` s ID rodiny.

Při **čtení uložené hodnoty** se netvarovaná mapa, neznámý režim nebo neplatná priorita vrací do chování `latest`. Režim se ořízne a převede na malá písmena; ID se pouze ořízne. `DEXCOM_SHARE` proto není platné ID. Režim `latest` může zachovat uložené `preferred`, ale při výběru je ignoruje. Přímo vytvořený datový objekt neprovádí tutéž validaci jako parser.

Při **zápisu** normalizátor neplatné režimy a ID odmítne návratem `None`; profilový merge pak zachová předchozí CGM volbu a zaloguje odmítnutí. Prázdná mapa se normalizuje na `latest`. Celá příchozí mapa rovná `None` má odlišný význam: vyčistí kompletní mapu preferencí, nejen CGM. Běžná změna klíče `cgm` ostatní ploché klíče zachová.

`preferred_source_values` vrátí aliasy pro SQL filtr pouze pro platně nalezenou preferovanou rodinu. Neověřuje čerstvost ani přítomnost měření. Volající, například revalidace návrhu dávky, musí podmínky svého dotazu vyřešit sám.

## Aktuální bod, náhradní zdroj a alarm

`latest_per_source` projde známé rodiny, přeskočí neplatný čas nebo nezkonvertovatelnou hodnotu a vybere nejnovější bod každé rodiny. Naive čas chápe jako UTC. Při přesně shodném čase zachová první bod vstupu; rodiny vrátí v pořadí registru. Nekontroluje konečnost čísla, fyziologický rozsah, smazání, kalibraci ani příznak kvality.

| Situace | `select_current` | `select_for_alarm` |
|---|---|---|
| Žádný známý bod | `Selection.chosen=None`, hodnota `None` | `None` |
| `latest`, jeden zdroj | Nejnovější bod | Bod pouze při stáří nejvýše 15 minut |
| `latest`, alespoň dva čerstvé zdroje | Nejnovější čas | Nejnižší hodnota; při stejné hodnotě novější čas |
| `prefer`, prioritní bod nejvýše 15 minut starý | Prioritní bod | Tentýž bod |
| `prefer`, prioritní bod chybí nebo je starší | Nejnovější dostupný bod, `fell_back=True` a původní ID | Stejný výběr, navíc odmítnutí bodu staršího než 15 minut |

Při shodném nejnovějším čase několika rodin rozhodne pořadí registru, dnes Libre, potom Dexcom a potom Syai. Bez vstupů se příznak přechodu nezapíná. Jsou-li všechna dostupná data stará, aktuální výběr může stále vrátit starý bod; zobrazení musí jeho stáří řešit samostatně. `worst_case_per_source` vrací nejnižší čerstvý bod bez preference pro diagnostiku a kompatibilitu; jeho jméno se v historickém repository rozhraní dochovalo, přestože současná alarmová cesta používá jiný helper.

Příklad: Libre 3,2 mmol/L nyní a Dexcom 5,5 mmol/L před pěti minutami. Bez priority aktuální výběr vrátí Libre a alarmový helper také Libre. S prioritou Dexcom vrátí obě větve 5,5. Při obráceném časovém pořadí a bez priority by přehled mohl ukázat novějších 5,5, ale alarmový helper by stále vybral 3,2. Rozpor mezi senzory se nevyžaduje jako podmínka této alarmové volby.

## Časové a kvalitativní hranice volajících

Běžné repository `list_recent_for_arbitration` omezuje účet, nesmazané a nekalibrační body, čas od `now−45 minut` do `now` včetně a nejvýše 200 řádků sestupně. Ruční zdroj vyloučí už dotaz; další neznámé zdroje vynechá helper. Kvalitu úmyslně nefiltruje. Tuto cestu používá `get_current` a přečtené sestavení aktuální odpovědi Garminu.

Samotné priority a alarmové helpery kontrolují stáří jen jednostranně: budoucí bod má záporné stáří, a proto může projít. Ochranu před budoucností zde dodává běžné repository. **Nelze ji automaticky připsat každému volání.** Přečtená větev hypo-risk ve `statistics.py` sestavuje samostatný dotaz s dolní časovou mezí a limitem 60; v tomto dotazu nejsou filtry smazání, kalibrace ani horní časová mez. Tyto helpery je nedoplní. To je zaznamenané omezení konkrétní cesty, nikoli tvrzení o výskytu vadných produkčních dat.

Navíc hypo-risk obaluje alarmový výběr vlastní záložní větví do 20 minut: při chybějícím čerstvém výběru se zkouší starší vybraný zdroj a ponechané ruční či neznámé řádky . Proto `None` z `select_for_alarm` samo neznamená, že celý tento endpoint skončil bez glykémie. Podrobnosti navazují na [kartu alarmů](../medicina/alarmy.md).

## Zjištění rozporu mezi zdroji

Porovnání posledních bodů vyžaduje stáří nejvýše 15 minut, čas nejvýše minutu v budoucnosti a vzdálenost měření nejvýše 10 minut. Mez rozdílu je `max(1,7 mmol/L, 15 % nižší hodnoty)` a rovnost se započítá. Výstup obsahuje vyšší a nižší bod; JSON uvádí jejich hodnoty na jedno desetinné místo a rozdíl na dvě.

Při více rodinách se kandidát porovnává s již zaokrouhleným rozdílem dosavadního výsledku, ne se stále uchovávaným nezaokrouhleným maximem. Výběr se tudíž může při velmi těsných rozdílech lišit od matematického maxima. Dnešní vestavěný registr má tři rodiny. Pokud každá dodá použitelný čerstvý bod, smyčka posoudí až tři dvojice; uvedené zaokrouhlení proto může ovlivnit výběr výsledné dvojice. Rozpor nemění vybranou glykémii ani příznaky kvality. Prahy jsou projektová heuristika; komentáře o MARD či přesnosti glukometrů nejsou klinickým důkazem vhodnosti těchto konkrétních mezí pro dva CGM.

## Ověření této kapitoly

Historických 105 kontrol původních funkcí na vymyšlených datech patří stavu před B-3. Pokrývaly aliasy a preference, časové rovnosti, fallback, zamrznutí, nízké hodnoty a původní SQL filtr v paměťové databázi; nedokládají nový telefonní kontextový caller.

Pro B-3 byly staticky přečteny celý guard, `GlucoseService`, repository a dvě nové testové deklarace. Testy B-3 **nebyly spuštěny**; jejich názvy ani assertions nejsou důkazem úspěchu. Neběžel import, DB/SQL, HTTP, telefon ani klinická validace. Projektová hranice 90 minut / 8 bodů a hypo výjimka nejvýše 4,0 mmol/L proto nejsou zárukou klinické správnosti.

[Reportové porovnání obou zdrojů](../medicina/porovnani-cgm.md) používá společné aliasy a prahy rozporu, ale jiné párování, období a filtr kvality. Jeho výsledek nepřepisuje aktuální volbu zdroje.

[Příjem a čtení glykémií přes API](../api/glucose.md) podrobně rozlišuje vadnou položku, duplicitu, uložený příznak a odmítnutí celého požadavku. Popisuje i rozdíl seznamu historie a aktuální arbitráže.

Původní vlastní dotaz hypo-risk a navazující volba zdroje jsou nyní ověřeny i nad syntetickým SQL. [Karta skóre](../medicina/rizikove-skore-a-nocni-vzorec.md) vysvětluje limit 60 před arbitráží, trend z celé čerstvé rodiny a případnou převahu ručního bodu ve starší záložní větvi.


