# Připomínky a samostatné kontroly CGM na pozadí

[Upozornění pro uživatele](../uzivatel/upozorneni.md) · [Prahové alarmy](alarmy-prah-a-opakovani.md) · [Pojistka běhu](monitor-watchdog.md) · [Dvanáct karet implementace](../reference/mobile/cgm-pripominky-a-kontroly.md)

Časovaná připomínka dávky, upozornění na stáří CGM a prahový alarm mají odlišné vstupy i spouštění. Připomínka používá místní kalendář a uložený plán. Kontrola ztráty signálu používá poslední uložený čas měření. Prahové alarmy se posuzují nad přijatou řadou glykémie a tato samostatná kontrola je znovu nepočítá. Všechny tyto cesty závisejí na dostupném běhu a oprávněních telefonu.

## Dorovnání při otevření aplikace

`reconcileScheduledNotifications` je samostatná cesta mimo synchronizační lease. Získá předvolby, obnoví jejich cache a provede následující kroky. Nemusí čekat, až bude dovolen další úplný CGM sync.

| Pořadí | Úloha | Význam hranice |
|---|---|---|
| 1 | Denní připomínka dávky | Nejdřív vyhodnotí již splatnou instanci a její markery. |
| 2 | Vyprázdnění splatné fronty | Doručení položek, jejichž termín již nastal, spravuje ScheduledNotificationQueue. |
| 3 | Obnovení budíků fronty | Plánování budoucích položek je další krok téže fronty. |
| 4 | Připomínka krevního tlaku | BpReminderService zkontroluje a obnoví svůj plán. |

Každý ze čtyř kroků má samostatné zachycení chyby: pokud jeden selže, zkusí se další. Chyba při počátečním získání nebo reloadu předvoleb naopak zastaví celé dorovnání. Volání nepřidává nový timer, nezískává CGM a neposuzuje glykemické prahy. Initialize je volá při startu; dashboard při návratu do popředí zavolá své dorovnání a až potom obsluhu čekajících akcí připomínky dávky. Toto pořadí omezuje přepsání informace o již proběhlém výskytu.

`runBackgroundFetchOnce` je pouze přímý obal celé synchronizace. Neobchází její lease a neslibuje nový bod. `runAlarmCheckOnce` je přímý obal kontroly ztráty signálu. Oba obaly mají volající mimo třídu, včetně WorkManager callbacku; jejich název sám neprokazuje úspěch nebo trvalé spuštění na zařízení.

<a id="denni-pravidlo"></a>
## Výběr dnešní připomínky

**Pravidlo `CALC-CGM-DAILY-REMINDER-DELIVERY`** organizuje připomenutí. Neurčuje dávku inzulinu a nezaznamenává jeho skutečné podání.

| Stav | Výsledek kontroly |
|---|---|
| Připomínka vypnutá nebo bez rozhodnutí | Zavolá úklid vypnuté připomínky a skončí. Výchozí zapnutí je false. |
| Kladný čas odložení ještě nenastal | Skončí; dnešní běžný termín mezitím neposuzuje. |
| Čas odložení nastal | Zkusí doručení bez denního markeru. Jen při vyřízení odstraní odložení a obnoví plán. |
| Dnešní den je již označený nebo jej zrušil navazující záznam dávky | Pouze udržuje plán dalších budíků. |
| Před místním časem připomínky | Pouze udržuje plán. Výchozí čas je 8:00. |
| Právě v místním termínu nebo později | Zkusí doručení s dnešním dayKey a potom obnoví plán i při návratu false. |

Den používá místní rok, měsíc a den. Cílový DateTime se vytváří místním konstruktorem; nejedná se o pevný UTC čas. Metoda sama nekontroluje platný rozsah hodiny/minuty ani maximální stáří opožděné připomínky. Nastavovací obrazovka a podpůrný plánovač mají další pravidla. Zdejší přezkum jejich celý vnitřní algoritmus nenahrazuje.

Kladné odložení má přednost před denním termínem. Pokud jeho doručení ještě čeká na OS budík nebo selže, čas odložení zůstává a běžná denní větev se při tomto volání neprovede. Úspěšně vyřízené odložení samo neposune denní marker.

<a id="prednost-budiku"></a>
## Přednost budíku a náhradní zobrazení

Doručovací helper hledá výskyt s přesně stejným epochovým časem. Nejdřív primární marker ID4500, potom odpovídající položku série. Je-li tento výskyt evidovaný, dá OS budíku tři minuty od cíle; před hranicí vrací false, při přesné rovnosti již může pokračovat. Bez nalezeného výskytu se na tuto ochrannou dobu nečeká.

Potom zkusí nárok na daný čas a po reloadu znovu ověří zapnutí a denní marker. Nárok přes zápis a zpětné čtení předvoleb není atomický compare-and-set. Kód sám připouští souběžné průchody; zápis nároku proto není záruka právě jednoho zobrazení. Pokud se po reloadu zjistí vypnutí, nárok se uvolní. Pokud se zjistí již vyřízený den, tato větev se vrátí ještě před pozdějším finally a nárok zde neodstraní.

| Informace o konkrétním budíku | Postup |
|---|---|
| ID zůstává v pending seznamu | Náhradní cesta zkusí původní ID zrušit a zobrazí připomínku jako ID4500. |
| Seznam nelze zjistit, tedy null | Také se zkusí náhradní cesta. Produkční gateway sem převádí běžnou chybu dotazu pluginu. |
| ID v seznamu chybí | Kód instanci považuje za doručenou budíkem a dopíše pouze historii. |

Absence ID není potvrzením pohledu člověka, zvuku nebo úspěšné injekce. Příručka proto nepřebírá komentářové označení „prokazatelné doručení“ jako důkaz těchto událostí. Pokud doručil budík, historie zachovává histId z primárního markeru či konkrétní série. Při náhradě se vytváří nové histId a JSON s kind=insulin_dose. Zbytek série jiných časů zůstává zachovaný.

Produkční `cancel` v gateway vlastní platformní chybu zachytí. Náhradní show tedy může pokračovat, i když skutečné zrušení nebylo potvrzené. Syntetické rozhraní, které vyhodí chybu přímo z cancel nebo pending, v testu vymezilo strukturální hranici volajícího; nepopisuje běžnou implementaci těchto dvou wrapperů.

<a id="zapis-a-chyba"></a>
## Co se stane mezi zápisem a zobrazením

Po kontrole nároku se denní marker zapíše ještě před pokusem o zobrazení a `forgetOccurrence` odstraní právě tento výskyt z evidence. Teprve potom začíná blok try/catch/finally, který obsluhuje zobrazení nebo doplnění historie.

Uvnitř tohoto bloku je pořadí náhradní cesty: sestavit specifikaci → zkusit zrušit původní budík, pokud existoval → show → historie. Chyba uvnitř bloku vrátí false a obnoví předchozí denní marker, případně jej odstraní. Už odstraněný výskyt tím ale neobnoví. Finally se pokusí uvolnit nárok.

**Omezení FIND-D3-681:** chyba zápisu dne nebo odstranění výskytu nastane před tímto chráněným blokem. Může tedy přeskočit rollback i závěrečné uvolnění. Původní helper pro odstranění primárního markeru nemá vlastní catch. Syntetický případ s chybou podkladového remove po zápisu dne ponechal perzistentní den jako vyřízený, nárok přítomný a neprovedl show. Místní cache odstraněného markeru už byla prázdná, protože odpovídající kontrakt shared_preferences mění cache před odpovědí úložiště. Tento případ dokládá hranici programu, nikoli četnost poruchy na reálném telefonu nebo klinickou újmu.

`NotificationCenter.record` naopak své chyby i třísekundový timeout potlačuje. Běžná chyba zápisu historie po úspěšném show tedy sama nevyvolá rollback dne a neopakuje připomínku jako neúspěšnou. Timeout také není potvrzení zrušení původní operace; syntetická pozdní historie mohla doběhnout. Zobrazená připomínka, lokální historie, uložený marker a záznam skutečně podané dávky jsou čtyři různé věci.

<a id="ztrata-signalu"></a>
## Ztráta signálu podle uloženého času

**Pravidlo `CALC-CGM-SIGNAL-LOSS-COOLDOWN`** nejdřív čte zapnutí z kanonického nastavení, potom staršího klíče a nakonec výchozí true. Mez stáří je kanonická hodnota, jinak 15 minut. Čas posledního měření musí být kladný.

Pro čas nejvýše teď je věk celé číslo minut od tohoto času. Výstraha vyžaduje **věk přísně větší než mez**. Při výchozí mezi15 proto15min30s ještě nestačí;16min30s již podmínku splní. Pokud je uložený čas v budoucnosti, kód věk uměle nastaví na mez+1. Text „před16min“ v takové větvi není skutečně změřeným odstupem.

Další pokus připustí nejdříve při rozdílu alespoň 30 minut od `bg_signal_loss_shown_ts`. Ve vydaném APK 1.41.0+55, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v repozitáři pak ještě reloadne předvolby a porovná klíč účtu se začátkem volání: změnil-li se účet nebo server, vrátí se bez zápisu, bez ID3, bez logu a bez kroku Syai; důvod je jen v ladicím výpisu (FIND-D3-966) a další minutový tik vyhodnotí znovu. Jinak tento čas zapíše před `_showNotification`, které vytváří ID3 na kanálu cgm_signal_lost. Po jeho návratu spustí bez čekání log s typem signal_loss a extra.minutes_ago. Běžná nová data, vypnutí upozornění nebo chybějící první čas měření vynulují dřívější marker, aby další výpadek mohl ohlásit hned.

**Omezení FIND-D3-682:** chyba show uložený čas pokusu nevrací. Pokud data zůstanou stará, další průchod proto může čekat na uplynutí 30 minut i bez úspěšné notifikace; při výjimce show se také ještě nespustí následný serverový log. Budoucí čas markeru nemá vlastní korekci a prodlouží čekání. Jde o doložené pořadí programu a izolovaný syntetický případ, nikoli měření reálné četnosti selhání systému.

Kontrola obnovuje prefs cache přes reload jen těsně před zobrazením, nepolluje senzor a neověřuje, že uložený čas pochází z aktuálně zvoleného zdroje. Chybějící čas měření se nebere jako staré měření: ID3 nevznikne. Na konci téhož volání ve vlastním catch proběhne krok fronty Syai: při změně souboru fronty spustí průchod synchronizace z podnětu Syai (alarm ze Syai do přibližně 60 s) a změnu potvrdí, jen když průchod proběhl ([karta](../reference/mobile/cgm-pripominky-a-kontroly.md#symbol-d3ad5f50f36c5cb8)). Výsledek proto vykládejte společně s [tokem CGM](cgm-alarm-adaptery.md) a [diagnostikou](stav-monitorovani-na-pozadi.md).

## Provozní log není potvrzenka doručení

`_logNotification` získá backendovou adresu ze zrcadla serveru pro izolát a přístupový token; neznámá adresa (po migraci bez pádu na adresu z buildu; adresu z buildu bere už jen stav bez značky migrace a bez účtu) i chybějící token znamenají, že nic neposílá, jinak pošle POST na /api/v1/notifications/log s UTC fired_at. Nullable hodnoty se vynechávají; nuly a prázdná mapa extra zůstávají. Samotné HTTP čekání má 8s timeout. Celý postup zachytává chyby, nečte však status odpovědi, neobnovuje 401 a neprovádí retry. Úspěšný návrat tedy neprokazuje přijetí serverem ani přečtení upozornění.

## Jemné tipy a informace o zdroji

| Typ ze serverového podkladu | Mobilní ID | Krátký titulek |
|---|---|---|
| night_hypo_nudge | 321 | 🌙 Večerní tip |
| post_exercise_watch | 322 | 🏃 Po cvičení |
| weekly_recovery | 323 | 📉 Týdenní souhrn |
| Jiný nebo prázdný typ | 320 | ℹ️ Tip |

Obě mapování používají přesnou shodu řetězce. Neprovádějí klinický výpočet; tělo a podmínky odeslání mají dalšího vlastníka. Stejné ID může nahradit předchozí systémovou položku.

Informativní hlášky o zdroji používají `_showDataSourceInfoNotification`. Úspěšné založení společného kanálu vybere data_source_contradiction; false ponechá původní fallback kanál. Původní ensureChannel své běžné chyby převádí na false. Následné zobrazení už je mimo obranný catch obalu. Tento výběr nemění důvod odeslání, ID ani text a nesměruje tudy glukózové prahy, signal-loss nebo watchdog.

## Starší údržba Garmin přístupu

Initialize zkouší `_runDailyMaintenance` bez čekání a zakládá interval 24 hodin, pokud daný proces dále běží. Helper získává registrovaný GarminTokenService a pouze při true z obnovy vytváří oznámení ID10. Jeho tělo stále pevně tvrdí 365 dnů a ruční přenos tokenu do hodinek. Není to měření skutečné expirace z odpovědi ani instrukce pro současné párování kódem. [Platný postup párování](../uzivatel/garmin-parovani.md) má oddělenou starší kompatibilní cestu. Tato dokumentace neposílala žádnou žádost o nový token.

## Platnost a rozsah ověření

104 nových izolovaných případů prošlo s původními dvanácti vybranými metodami, osmi podpůrnými metodami ExactAlarmScheduler, původním ArmedOccurrence, dayKey a wrapperem NotificationCenter.record. Cache a podkladová mapa předvoleb byly oddělené RAM objekty. Zobrazování, síť, fronta, tlak, specifikace/plánovač připomínky, obnova Garmin tokenu a celý CGM sync měly výslovně vymezené náhradní poskytovatele. Jejich vnitřní algoritmy se tím nepovažují za úplně převzaté. Původní8s HTTP a3s historie timeout se nezkracovaly. Kontrola signal-loss používala skutečné hodiny s širokými časovými odstupy, nikoli tvrzení o přesné runtime rovnosti hranice.

Git dokládá údržbu Garminu 3.4., cooldown ztráty signálu 27.7., vrácení přesných budíků v commitu 18.8. a dorovnání se sérií v commitu 25.8. Zdrojové komentáře některé změny označují dřívějším dnem. Ochrana přepnutí účtu je v zářijovém commitu 26.9., zrušení připomínky po zápisu dávky v commitu 2.10. Změna textů je doložena 18.10. Žádná z těchto položek sama nepřidává nové ověření instalace nebo budoucího doručení na telefonu.

Vlastník: mobilní připomínky a provoz CGM. Přezkum 23.10.2026; [evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-pripominky-a-kontroly-20261023) a [matice vydání](../zmeny/vydani.md). Nejde o vykonání celé synchronizační smyčky, Androidu nebo klinické ověření.

[Úplný společný plánovač](presne-budiky.md) doplňuje dříve podpůrně vykonané helpery o gateway, UTC převod, specifikaci a přesný význam pending seznamu.

[Plánování a rozhodnutí o zrušení](denni-pripominka-plan.md) doplňuje přesná původní těla služby o místní kalendář, nespořádané odložení a podmínky snapshotu. Jejích 64 nových případů se odděluje od zdejších dřívějších doručovacích scénářů s výslovnými náhradami podkladové služby.

[Údržba série a dorovnání připomínky](denni-pripominka-stav.md) doplňuje původní záložní smyčku; obsahuje samostatné nové scénáře, nikoli opakování dřívějších kontrol.
