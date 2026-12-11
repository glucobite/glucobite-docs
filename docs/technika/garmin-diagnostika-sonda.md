# Garmin: co skutečně dokládá diagnostika a sonda

[Návod pro čtenáře](../uzivatel/garmin-diagnostika.md) · [Reference 47 deklarací](../reference/garmin/diagnostika-sonda.md) · [Aktivity a pozadí](garmin-aktivity-pozadi.md) · [Sběr a fronta](garmin-sber-fronta-kurzory.md) · [Vykreslení](garmin-zobrazeni.md) · [Plán snímků](../media/garmin-diagnostika.md)

Diagnostické stránky čtou místní stopy, nikoli nezávislý úplný audit provozu. Stejná prázdná hodnota může znamenat nepřítomný údaj, nesprávný typ nebo zachycenou chybu čtení. Barva a krátký text vznikají až z těchto omezených podkladů. Je potřeba odlišit, kterou operaci stopa zaznamenala a zda je stále použitelná.

Tento výklad pokrývá všech 41 deklarací GlucoBiteDiag a šest deklarací GlucoBiteProbe. WidgetView předá číslo stránky a volá příslušný renderer; Probe výsledky uchovává v paměti do vyžádaného obnovení nebo jiného vynulování. Zde se pouze četl zdroj, žádná diagnostická akce nebo skutečný nativní snímek neproběhly.

## Která stránka čte který podklad

| Strana | Hlavní vlastník a omezení |
|---|---|
| 4 Spojení | Lokální token/repair/pending a vybraný čas kontaktu. |
| 5 Naposledy | Oddělené časy batch odpovědi, začátku temporal cesty a current; přerušovací stopy. |
| 6 Přenos | Vzorková fronta, naučená dávka a max místní/serverový kurzor pouze pro tep. |
| 7 Ztráty | Jen dostupné kladné diagnostické čítače, nikoli zaručená úplnost historie. |
| 8–9 Chyby | Aktuální a nedávno překonané stopy; jejich absence není důkaz provedených operací. |
| 10–12 Senzory / Denní data | Cached sonda, serverový kurzor a dostupnost nenull podkladu. |
| 13–15 Aktivity | Registrace událostí, serverový startový kurzor a různé počty skenu/fronty. |
| 16 Zařízení | Verze, technický model, rozměry dc a podporované vstupní vlastnosti. |
| 17 Zdraví | Stav aplikace: náhled, síť, timer a zaznamenané přesahy. |
| 18–19 Spotřeba / Rádio | Projekce z referenční baterie a lokálních počítadel operací. |

<a id="spojeni"></a>
## Připojeno není nový test spojení

**CALC-GARMIN-DIAG-CONNECTION** používá nejvyšší z last_sync a lastBackgroundFetch. Pokud není lokální pairing, tento čas je kladný a `now−lastContact < 960 s`, považuje zařízení za připojené. Přesná šestnáctiminutová hranice už nevyhoví. Není zde samostatná podmínka nezáporného stáří, takže budoucí stopa může také projít.

Párování vychází z přesného needs_pairing=true nebo z chybějícího neprázdného tokenového řetězce; podpis JWT se tím neověřuje. Čekající potvrzení má přednost před ostatními kreslenými stavy a vede na první stránku. Jinak se podle podkladů ukazuje nespojený, připojený nebo čekající stav a případný maskovaný účet.

Odesláno na další stránce je last_sync, Služba je last_bg_run a Staženo je current fetched. Čítač Pády je stopa zbylé fáze, ne přímé určení OOM příčiny. [Celý background průchod](garmin-aktivity-pozadi.md#chyby-a-casy) vysvětluje, proč se začátek cyklu a různé úspěchové stopy nesmějí zaměnit s doručením všech dat.

<a id="chyby-a-historie"></a>
## Relativní platnost chyb a šestihodinová historie

**CALC-GARMIN-DIAG-ERROR-WINDOW** vyžaduje u přenosové chyby číselný kód a čas. Bez známé last_send_ok nebo při `errAt > sendOk` je aktuální. Jinak může být minulá pouze při stáří nejvýše 21600 s včetně. Přesná rovnost chyby a úspěchu už není aktuální. Není dolní časový guard, budoucí stopy se mohou vejít také.

Current chyba má vlastní porovnání z Info; pokud už není aktuální, čte se její uložená historická stopa přes InfoFg se stejnou horní šestihodinovou mezí. Viditelná párovací zpráva přidá řádek, ale samostatná historie párování se zde nevede. Zpráva může být také čekání nebo pokyn. _pastText záporné stáří omezí na nulu, což neopravuje původní timestamp.

Prázdné řádky nemají samostatnou kontrolu, že se odeslání, stažení a párování opravdu provedly. Při absenci minulých i aktuálních stop nelze doložit souvislé pokrytí všech posledních šesti hodin.

<a id="diagnosticke-tvrzeni"></a>
## Známý rozpor absolutních textů a dostupných stop

**CALC-GARMIN-DIAG-EMPTY-STATE** popisuje větev se sloučenou absencí. _LossRow přidá pouze Number větší než nula. Chybějící klíč, nesprávný typ, čtecí chyba a skutečná nula tak mohou vytvořit stejný prázdný seznam.

**FIND-D3-704:** drawLosses potom může zobrazit „Nic se neztratilo.“ a tvrzení o žádné ztrátě od instalace. Podklad takový závěr neověřuje. Některé čítače, například q_dropped, s_trunc a s_iter_n, se při místním odpárování zkoušejí vymazat; jiné větve chybu tiše pohltí nebo čítají jen vybranou událost. S_trunc například není přesný počet všech nepřečtených vzorků. Také drawErrors/drawPastErrors při prázdných stopách používají širší text o bezchybnosti operací nebo šesti hodin.

Dokumentace proto tato hlášení interpretuje pouze jako **žádné právě zobrazené příslušné stopy**. Jde o doložený vztah zdrojových větví a textů, nikoli vlastní pozorování ztracených zdravotních dat nebo skutečného nativního selhání. Aplikace nebyla změněná; případná oprava jejích popisků patří jejímu vlastníkovi.

<a id="sonda-stav"></a>
## Stav senzoru: čas, neodesláno, nepodporováno, neměří se

**CALC-GARMIN-DIAG-PROBE-STATE** má toto pořadí:

| Podklad řádku | Zobrazení |
|---|---|
| Číselný serverový cursor se stářím nejvýše 48 hodin. | Zelený krátký čas. |
| Jinak číselný sampleAt se stářím nejvýše 48 hodin. | Neodesláno. |
| Jinak API=false. | Nepodporováno. |
| Jinak. | Neměří se. |

Serverový kurzor má přednost i před API=false. Budoucí čas nemá vlastní odmítnutí. Tento 48hodinový zobrazovací limit není 15minutová čerstvost glykémie a už vůbec ne důkaz aktuálního zdravotního stavu. Sonda může být cached, takže ani právě vykreslená stránka nemusí obsahovat nejnovější dostupný kurzor.

Probe čte Cursors.get, tedy serverovou značku. Stránka Přenos oproti tomu čte sinceFor(heart_rate), vyšší místní/serverovou značku jedné metriky. Tyto dva „časy postupu“ mají odlišný význam. U denního podkladu může sampleAt znamenat pouze čas odečtu nenull současné hodnoty, ne původní čas vzniku denního součtu nebo profilového průměru.

<a id="sonda-cteni"></a>
## Co sonda skutečně zkouší a kde zachytí výjimku

**CALC-GARMIN-DIAG-PROBE-READ** nastavuje SensorHistory period jako Number 1, tedy počet záznamů, ne Time.Duration. To je záměrně jiná cesta než [historický sběr](garmin-sber-fronta-kurzory.md#historicke-okno). Rozlišení časového okna a počtu upřesňuje primární [SensorHistory API](https://developer.garmin.com/connect-iq/api-docs/Toybox/SensorHistory.html).

Čtyři has kontroly zjišťují existenci API tepu, stresu, Body Battery a SpO₂. Vytvoření iterátoru se ale vyhodnocuje jako argument ještě před zavoláním _probe. Výjimka při tomto otevření není zachycená interním catch helperu a může přerušit celou Probe.run. WidgetView._ensureMetrics ji zachytí a nastaví výsledek na null; obrazovka pak říká, že se sondu nepodařilo spustit. Není to totéž co nepodpora všech senzorů.

_probe kontroluje nenull data, ne jejich úplný numerický rozsah. Vrátí dostupný sample.when, nebo jako náhradu nynější čas. Má interní pojistku nejvýše pěti prohlédnutých položek, zatímco požadavek period=1 zůstává jeden záznam. _at u denní hodnoty uzná jakoukoli nenull hodnotu včetně nuly. V mapě zůstávají skupina, popisek, API, příznak vzorku, jeho čas a serverový kurzor; samotná číselná hodnota se nepřenáší.

ActivityMonitor.getInfo má vlastní catch, ale následná čtení jeho polí sdílejí jedno try; selhání dřívějšího pole může další přeskočit. Profilový klidový tep má samostatnou větev. Výběr na kterékoli stránce 10–12 zruší společnou cached sondu, takže se všechny tři skupiny připraví znovu.

<a id="radky-a-presah"></a>
## Počet řádků, zkrácení a omezené stopy přesahu

**CALC-GARMIN-DIAG-OVERFLOW** odhaduje kapacitu z výšky XTINY+2 pixelů. Pokud logických položek zbývá více než kapacita, vyhradí jednu pozici pro upozornění „! chybi N radku“. Bez místa si alespoň zkusí poznamenat počet chybějících.

LabelValue však může z jedné položky vytvořit více textových řádků. DrawRows počítá logické položky a před nimi kontroluje jen jednu výšku, takže poslední víceřádková položka může překročit předpoklad, i když počítané rest vyjde nula. Nejde o obecnou pixelovou záruku všech textů a modelů.

Uložené přesahy jsou sticky: poslední stránka/počet a šířková stránka zůstávají do resetu. RAM se mění před best-effort zápisem; stejné hodnoty mohou další zápis potlačit. _noteWidthCut se zde volá při zkrácení legendy, nepokrývá všechna zkrácení titulku, popisu nebo hodnoty v DrawFg. Hlášení „Vejde se: ano“ je tedy absence těchto konkrétních zaznamenaných markerů, nikoli výsledek dnešní prohlídky každé stránky.

<a id="technicke-zdravi"></a>
## Stránka Zdraví: náhled, síť a timer

**CALC-GARMIN-DIAG-HEALTH** je technická prezentace, nikoli zdravotní hodnocení:

| Pole | Zobrazovací rozhodnutí |
|---|---|
| Glance | Bez času NIKDY; stáří omezené zdola na nulu, nad 24 h oranžové; neúspěšná hlavní kresba červeně. |
| Glance síť | Null nezkoušela, 0 bez odpovědi, -1 neodesláno, 200/204 ok, ostatní raw kód. Čas je stopa pokusu. |
| Timer | API převedené přes secondsOf: null neplánován, 300 pět minut, jinak jiný plán; samostatně čas pokusu registrace. |
| Vejde se | Nejprve zaznamenaný výškový přesah, potom šířková stopa, jinak lokální odhad řádků. |

Ok náhledu neověřuje čerstvé údaje ani pixelový výsledek všech řádků. Síťový kód neověřuje každý kritický storage zápis. Normalizovaný timer údaj není sám potvrzený přenos. Přesná pravidla vlastníků jsou ve [vykreslení](garmin-zobrazeni.md), [životním cyklu](garmin-zivotni-cyklus.md) a [current cache](garmin-current-cache.md).

<a id="spotreba-a-cetnost"></a>
## Projekce baterie a počtu operací

**CALC-GARMIN-DIAG-RATES** vyžaduje číselný počátek reference a používá elapsed=max(0,now−since). Chybějící jednotlivé čítače převádí pro zobrazení na nulu. Od přesné hodiny přidá k počtu `count*3600/elapsed` jako /h; předtím ukazuje pouze raw počet.

Denní odhad poklesu baterie se objeví pouze při dostupném počátečním i současném procentu, elapsed≥3600 a kladném rozdílu. Používá `drop*86400/elapsed` s Number aritmetikou. Nejde o spotřebu izolovanou jen na aplikaci ani přesný vývoj v každé jednotlivé hodině. [Primární System.Stats](https://developer.garmin.com/connect-iq/api-docs/Toybox/System/Stats.html) popisuje battery jako zbývající procento zařízení.

Součet rádia je tx+rx+rxUi. Attached je počet přiložených current cest a samostatně se do něj nepřičítá jako nový request. Wake a skip mají jiný význam než energie. Měřicí reference a automatické zacházení s nabíjením jsou podrobně v [current cache](garmin-current-cache.md#baterie-reference).

<a id="zarizeni-a-vstupy"></a>
## Verze a odhad vstupů zařízení

**CALC-GARMIN-DIAG-DEVICE** z inputButtons spočítá nastavené bity pouze prvních 24 pozic a kombinuje je s dostupným isTouchScreen. SDK maska označuje podporované typy tlačítkového vstupu a touch zahrnuje dostupnost i povolení v nastavení. Tento počet bitů není nezávislý fyzický počet tlačítek. MonkeyVersion je podporovaná verze Connect IQ ve třech částech, nikoli verze widgetu nebo Face: [DeviceSettings API](https://developer.garmin.com/connect-iq/api-docs/Toybox/System/DeviceSettings.html).

Chybějící nebo nečitelný údaj vede na ? nebo vynechaný řádek. DisplayInfo bere rozměry předaného dc a projektovou skupinu tvaru; technický model je partNumber z párovacího helperu. Tyto texty nejsou nové měření fyzického zařízení, podpisu PRG nebo skutečně nainstalované sestavy.

<a id="resety"></a>
## Tři různé resety a odpárování

**CALC-GARMIN-DIAG-RESET-BOUNDARY** odlišuje tyto operace:

| Operace | Účinek a meze |
|---|---|
| Reset stopy přesahu | Vynuluje RAM a zkusí tři mazání v jednom catch; neověří pak všechny obrazovky. |
| Reset měřičů | Zkusí získat procento baterie, jinak ponechá default 0, a předá referenci Current.resetMeters; nemá úspěchový readback. |
| Reset kurzorů | Jiná foreground cesta, odstranění obou metrikových prefixů; není odpojení účtu nebo neomezená obnova historie. |
| Odpárování | Posun generace, kopie starého tokenu, místní úklid a samostatné resety; nakonec pokus serverového odvolání předané kopie. |

DeleteKeys při odpárování chrání každý klíč odděleně. Jiná víceklíčová mazání s jedním catch mohou po první chybě přeskočit další kroky. Ani čtyři resety vlastníků nejsou společná transakce. Některé měřiče/provozní stopy se mění, zatímco pair_gen a naučené vlastnosti batch/floor zůstávají; neplatí univerzální výmaz všech storage klíčů. [Přesné pořadí odvolání](garmin-parovani-klient.md) odlišuje lokální a serverový výsledek.

## Rozsah ověření

Celá obě primární těla a konkrétní WidgetView vazby byly přečtené. Nová reference má 47 individuálních karet, doplněných 16 UI vazbami diagnostických stránek, samostatným návodem a 16 plánovanými scénáři médií. Žádný nový screenshot, skutečný reset nebo nativní aplikační případ nevznikl. [Plán snímků](../media/garmin-diagnostika.md) je výslovně nepořízený. [Důkazní rozsah](../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).
