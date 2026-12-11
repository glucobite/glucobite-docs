# Upozornění navazující na získanou CGM řadu

[Celý průchod](cgm-synchronizace-celek.md) · [Pravidla alarmů](../medicina/alarmy.md) · [Serverové skóre a noční vzorec](../medicina/rizikove-skore-a-nocni-vzorec.md) · [Proaktivní signály](proaktivni-signaly.md)

Tyto bloky leží za získáním CGM a alarmovou fází v _bgSyncCGM. Nejsou samostatným nepřetržitým plánovačem: pokud průchod dříve skončí na lease, přístupu nebo chybějících datech, neprovedou se. Pokračuje-li průchod [bez tokenu serveru](cgm-synchronizace-celek.md#bez-tokenu), přeskočí všechny serverové dotazy: rizikové skóre zůstane neznámé, kontrola po jídle, noční vzorec, source-freshness a proactive se nekonají. Lineární predikce z místních bodů proběhnout může, s neznámým IOB. Časové a datové brány jednotlivých bloků nelze zaměňovat s garancí nočního doručení.

<a id="chytre-brany"></a>
## Rizikové skóre a lineární predikce mají jiné vstupy

**Pravidlo `CALC-CGM-SMART-NOTIFICATION-GATES`** popisuje mobilní podmínky vyvolání. Přesné serverové skóre, trend a renderer predikce mají vlastní výpočtové karty; jejich výsledek není touto orchestrace nově klinicky validován.

Mobil nejprve zkusí GET statistics/hypo-risk s desetisekundovým HTTP timeoutem. Pouze 200 JSON poskytne score převedené z num na int, nullable iob_value jako double a nullable cgm_age_min. Chybu dotazu potlačí a pokračuje s neznámými údaji.

| Větev | Podmínky v mobilu | Účinek a čas markeru |
|---|---|---|
| Rizikové skóre | hypo_risk_notifications výchozí true; známé score ≥70; alespoň 30 min od posledního markeru | Show ID 11 na hypo_prediction_alert; potom uloží marker a čeká na log hypo_risk. |
| Predikce | Samostatné výchozí zapnutí true; alespoň 30 min od vlastního markeru; čerstvá řada vybraného cíle s alespoň 3 body | Posoudí trend a renderer; při splnění dalších bran show ID 31, potom marker, log a konec smyčky cílů. |

Stáří cgm_age_min se u skóre předává textovému helperu. V tomto calleru není samostatnou podmínkou pro vydání skórového upozornění. Nepřítomný dovětek o stáří není důkaz aktuálního měření.

Predikční řady připravuje predictionSeriesForAlarm z výsledku výběru zdroje, s mezí nastavenou intervalem ztráty signálu, jinak 15 minut. Z každé řady bere nejnovější hodnotu a společnou trendRateMmolPerMin. Neznámý rate znamená bez dalšího rendereru. Při známém rate spočítá počet klesajících sousedních dvojic, nejvýše z prvních čtyř dvojic.

Oznámení vyžaduje současně rate<0, alespoň dvě klesající dvojice, nenull výsledek HypoPredictionAlert.build a **neznámé IOB nebo IOB ≥ 1 U**. Neznámé IOB tedy není známá nula. Builder dostává pevný výchozí hypo práh 3,9 mmol/l, nikoli aktuálně uložený nízký alarmový práh. Mez pro případné zobrazení sacharidové rady je naopak uživatelův práh stoupání, jinak 6,5 mmol/l. Význam výsledného textu a jeho omezení popisuje [medicínská karta](../medicina/alarmy.md); nejde o nový pokyn k léčbě.

Po prvním skutečně vyvolaném prediktivním upozornění smyčka skončí, i kdyby bylo vybraných senzorových řad více. V rámci jednoho cyklu se tedy z této smyčky nevydává upozornění pro každý cíl zvlášť.

Riziko a predikce mají společný vnější try. Chyba při show, zápisu markeru nebo navazujícím logování skóre může v tomto průchodu přeskočit následující predikční větev. Následující velké bloky, například kontrola po jídle, mají své další catch a mohou pokračovat.

<a id="po-jidle"></a>
## Kontrola po jídle: rezervace, text a ACK

Při zapnutém post_meal_check_enabled, výchozí true, se stáhne pending seznam s limitem 20 a desetisekundovým timeoutem. Jen HTTP 200 a seznam pokračují dál. Před průchodem seznamu se znovu reloadnou prefs kvůli deduplikaci mezi popředím a pozadím.

Položka musí být mapa s číselným meal_event_id a neprázdným String alert_level. Název jídla má fallback „jídlo“. Deduplikační helper se volá před zobrazením. Výsledek stáří získává další helper z nullable meal_timestamp a aktuálního času; tento caller nevymýšlí náhradní čas měření.

| Výsledek | Mobilní postup |
|---|---|
| Již rezervovaná položka, shouldShow=false | Nezobrazí ani znovu neloguje; přesto zkusí ACK. |
| Má se ukázat a je stará | Použije post_meal_late s explicitně vypnutým zvukem a vibrací; vytvoří payload kind=post_meal s mealEventId a histId, potom historii. |
| Má se ukázat a není stará | Použije _showPostMealNotification s kanálem podle alert_level. Titulek high poznává pomocí contains('high') po převodu na malá písmena; vlastní text a kanál mají oddělené helpery. |

U staré položky se známou CGM vytváří text společný renderer. Bez CGM používá informační znění, že nejde o aktuální stav. [Přesné stáří a texty](oznameni-po-jidle.md) se mají číst společně s touto orchestrací.

ACK je POST post-meal-alerts/id/seen s osmisekundovým timeoutem, jeho status caller nečte a výjimku potlačí. Zkusí jej také po dedup skipu. Pokud však show nebo předchozí krok vyhodí chybu, k ACK této položky se nedojde; vnější catch rovněž přeskočí zbytek aktuálního seznamu. Již provedená deduplikační rezervace tím není automaticky vrácena. Nejde o atomickou transakci „rezervace + zobrazení + ACK“.

<a id="nocni-dotaz"></a>
## Noční vzorec: interval dotazu není počet upozornění

**Pravidlo `CALC-CGM-NIGHT-QUERY-THROTTLE`** platí při samostatném výchozím zapnutí true a místní hodině od 18 včetně do 22 bez této hranice. Od posledního uloženého markeru musí uplynout alespoň 24 hodin. Pak se zkusí GET statistics/night-hypo-pattern s desetisekundovým timeoutem.

Při HTTP 200 se marker uloží **před parsováním těla a před kontrolou should_alert/pattern_count**. Marker proto znamená úspěšný HTTP status dotazu, nikoli to, že bylo upozornění skutečně vydáno. Zůstane i při nevalidním JSON 200. Neúspěšný status či timeout tento marker v této větvi nenastavují.

ID 22 se zobrazí pouze při should_alert==true a pattern_count převedeném na int alespoň 2. Po zobrazení následuje log night_pattern. Mobil zde znovu neanalyzuje jednotlivé noci ani neověřuje úplnost podkladů. [Serverová karta](../medicina/rizikove-skore-a-nocni-vzorec.md) odlišuje počet dnů s nízkým bodem od klinicky vymezených epizod. Pevný text upozornění obsahuje návrh změny dávky či jídla; tento mobilní blok jeho léčebnou vhodnost nově neposuzuje.

<a id="wearable-informace"></a>
## Výpadek a kontinuita wearable zdroje

Záměry zdrojů se načtou jednou za tento cyklus. Výslovné pause nebo dont_use potlačí dvě následující informační větve. Neznámá či prázdná mapa je sama nepotlačuje. Na glukózové alarmy, signal-loss ani watchdog se tato konkrétní brána nevztahuje; [samostatná karta potlačení](cgm-provozni-stav.md) uvádí přesné chování.

| Větev | Potřebný podklad | Omezení a marker |
|---|---|---|
| Source-freshness | GET statistics/source-freshness; položka s String key, stale==true a ever==true | Nejméně 6 h od bg_outage_key_ts, marker až po show. |
| Wearable kontinuita | wearables_coverage z úspěšného proactive pollu; needs_attention==true a String source | Nejméně 24 h od bg_proactive_wearable_source_ts, marker až po show. |

Informace se posílají přes společný zdrojový helper, který má záložní kanál. U action_hint=open_oura_app je tělo zaměřené na otevření Oura aplikace, jinak používá obecnou informaci o připojení či napájení. Nejde o novou vlastní diagnózu hardware. Číselné stáří slouží k formátování textu.

Notifikační ID jsou odvozená z hashCode modulo malý rozsah: výpadky 300–349, kontinuita 340–369. Tyto rozsahy ani hash nejsou obecně jednoznačným identifikátorem zdroje. Historie a různé systémové položky se proto nesmějí zaměnit s úplným a trvalým seznamem všech výpadků. Konkrétní kolize na skutečném zařízení se tímto přezkumem netvrdí.

<a id="proactive"></a>
## Proactive poll, rizikové hodiny a paměť posledních upozornění

**Pravidlo `CALC-CGM-PROACTIVE-POLL-DEDUP`** vyžaduje výchozí zapnutí true a odstup alespoň 30 minut od bg_proactive_poll_ts. Tento marker se zapíše před síťovým požadavkem. Neúspěšný status, timeout nebo chyba parsování jej nevrátí; další běžný průchod tak může čekat na tento odstup i bez zpracované odpovědi.

Z HTTP 200 se nejprve čtou risky_hours.hours. Každá položka se přetypuje na num a převede na int; caller zde nekontroluje rozmezí 0–23 ani neodstraňuje duplicity. Nepřítomný seznam se změní na prázdný a jeho CSV přepíše cache. Nesprávný typ prvku může zastavit celý proactive blok dříve, než dojde na aktivní upozornění nebo kontinuitu.

Aktivní upozornění potřebuje nenull typ a neprázdný message. Paměť používá klíč type|fired_at; chybějící fired_at se mění na prázdný konec. Již zapamatovaný klíč potlačí i později změněný message. Neznámý či prázdný typ má výchozí ID 320 a titulek Tip; tři známé typy mají [samostatné mapování](cgm-pripominky-a-kontroly.md).

Po každém úspěšném show se klíč přidá do místního seznamu. Až po průchodu se seznam ořízne na posledních 50 a uloží. Chyba u pozdější položky tak může zastavit uložení již místně doplněných klíčů; dřívější pokus o zobrazení není touto chybou odvolán. Starší odstraněné klíče již tato paměť nemá. Opakované volání stejného ID v RAM testu je počet pokusů, ne počet současně viditelných Android dlaždic.

Tyto alerty se z mobilu znovu neodesílají do notifications/log, protože serverový podklad má vlastní evidenci. Větev wearable kontinuity se provádí až v rámci stejného úspěšného pollu a má navíc své 24hodinové omezení. Vypnutý master nebo ještě neuplynulých 30 minut tedy přeskočí i tuto kontinuitní podvětev.

## Rozsah kontroly

Celkové orchestrace se týká 81 nových případů a dva doplňkové případy vztahu lease a délky operace. V tomto ověření byly výběr řad, trend, predikční renderer, Abbott parsery, post-meal politika a texty výslovně dodanými poskytovateli. Testy těchto bran tedy neprokazují znovu jejich celé vnitřní algoritmy, klinickou účinnost, externí API nebo systémový zvuk. Zachovávají původní podmínky a pořadí v těle _bgSyncCGM.

Vlastník: mobilní navazující upozornění. Přezkum 23.10.2026; [evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-synchronizace-celek-20261023) a [platnost](../zmeny/vydani.md). Uživatelský postup zůstává v [příručce upozornění](../uzivatel/upozorneni.md); číselné meze této kapitoly popisují implementaci, nikoli univerzální léčebné nastavení.
