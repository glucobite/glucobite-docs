# Zdraví & Aktivita: načítání, poslední Garmin a grafy

**Výpočtová identita:** `CALC-MOBILE-GARMIN-GRAPHS` — Časové body, min/max tepu, poslední Body Battery, prostý průměr stresu a barevné prahy.

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/prehled-zdravi.md) · [Úplná reference stránky](../reference/mobile/garmin-prehled.md) · [Platnost vydání](../zmeny/vydani.md)

Stránka GarminDashboardPage na cestě /garmin-dashboard skládá několik samostatných pohledů. Denní tabulka používá serverový výběr zdrojů za čtrnáct dní, karta Garminu poslední přijatou zprávu, dva grafy serverovou historii Garminu a graf tepu místní řadu Health Connectu. Shodné umístění na stránce neznamená shodné časové okno ani současný okamžik obnovy.

Tato kapitola popisuje současný zdrojový soubor. Všech jeho 70 symbolů má samostatnou kartu. Kontrola 63 syntetických případů provedla původní řídicí metody, chybové a barevné helpery a početní začátky grafových metod. Celý Flutter strom, skutečné fl_chart vykreslení, navigace, telefon a připojená zařízení nejsou tímto běhovým důkazem pokryty.

## Odpovědnost a závislosti

| Část | Vstup a vlastník | Výsledek |
|---|---|---|
| Místní Health Connect | HealthConnectService z GetIt, oprávnění, denní cache | HealthConnectData a seznam HRDataPoint; lokální čtení a následná synchronizace |
| Poslední Garmin | Nenulový stav DashboardBloc, jinak GET /api/v1/garmin-ciq/latest | GarminCIQData, nezávislé stáří jednotlivých metrik |
| Historie Garminu | GET /api/v1/garmin-ciq/history s query hours | Seznam GarminCIQReading pro Body Battery a stres |
| Denní souhrn | Vnořená WearableDailySection s GlobalKey | Čtrnáctidenní odpověď, z ní zobrazený nejnovější den |
| Záměry zdrojů | Singleton WearableIntentCache a jeho listener | Skrytí nebo ztišení konkrétních částí stránky |
| Vzhled a překlady | Flutter ThemeData a AppLocalizations | Barvy, texty, přepínače a navigace |

Stav stránky vlastní příznaky loading/refreshing/historyFailed, dostupnost a oprávnění HC, poslední načtená data, historii a vybrané hours. Službu ani singleton cache nevytváří. [Modely a význam času](garmin-hc-modely.md), [denní klient](mobilni-denni-data.md), [denní zobrazení](mobilni-denni-prehled.md) a [záměry zdrojů](wearable-zdroje.md) mají vlastní výklad.

## První otevření

InitState připojí listener záměrů a zahájí _init. Ten zapne loading, čeká na _loadAll a v finally u stále připojené stránky loading vypne. Výjimku pouze zapíše do debugPrint. Odstranění úvodního kolečka proto neprokazuje úspěch všech částí.

Pořadí _loadAll je závazné:

1. Obnovit záměry s force: true.
2. Zjistit dostupnost HC. Jen při dostupnosti znovu zkontrolovat oprávnění.
3. Pokud status.canAttemptRead, přečíst místní cache. Teprve když je null, zavolat fetchTodayData. Nenulový výsledek této větve spustí denní i tepovou synchronizaci bez čekání. První úspěšné getCachedData samo upload nespustí; fetchTodayData však může při potížích také vrátit cache. Nenulový výsledek proto není důkaz čerstvého čtení.
4. Po HC krocích prověřit mounted; odpojená stránka se k Garmin dotazům nedostane.
5. Zkusit nenulový garminCIQ v DashboardBloc. Chybějící Bloc je tolerovaný. Pokud místní Garmin stále chybí, provést GET latest a parsovat jeho nenulové tělo.
6. Spustit historii pro právě uložený rozsah bez čekání.

Dostupnost false sama čtení přes canAttemptRead nezakazuje: stav oprávnění zůstává počáteční unknown a tento stav dovoluje pokus. To je vlastnost řídicího kódu, nikoli potvrzení, že plugin na nepodporovaném zařízení data vrátí. Stav denied čtení přeskočí, ale Garmin větev pokračuje.

Výjimka z časných HC kroků opustí _loadAll před Garmin částí. _Init ji zachytí, nevytvoří však celkovou chybovou kartu. Naproti tomu chyba samostatného GET latest je zachycena místně a spuštění historie neblokuje. Nosič ověřil obě odlišné cesty; konkrétní plugin může některé chyby zachytit už uvnitř své služby.

## Ruční obnova a hranice dokončení

Potáhnutí a aktualizační ikona volají _refresh. Tato metoda používá již uložený stav oprávnění; sama znovu nezjišťuje dostupnost HC ani oprávnění a neprovádí GET latest.

Pokud se smí pokusit o HC čtení, nejdřív zavolá fetchTodayData. Nenulový výsledek může být nový, částečný i fallback z cache. Uloží jej do místního stavu a **vyčká dokončení denní synchronizační metody**. Její bool výsledek nevyhodnocuje: běžná chyba POST zachycená ve službě vrátí false a navazující přenos tepu, historie i load(force: true) denní sekce pokračují. Přenos tepu a historie se spouštějí bez čekání; denní sekce se awaituje. Pořadí umožňuje číst po pokusu o upload, ale neprokazuje přijetí nového souhrnu serverem.

Pokud denní synchronizace vyhodí výjimku, historie a denní sekce se v tomto průchodu nespustí; nová místní HC data přitom již mohou být uložená. Catch pouze loguje a finally vypne refreshing. Samotná denní sekce navíc zachytává vlastní chyby. Konec obnovovacího kolečka tedy neznamená jednotně čerstvý snímek celé stránky. Přenos tepu a historie mohou ještě běžet.

Metoda neobsahuje vlastní zámek. Dva vyvolané běhy se mohou překrývat. Dispose odpojí listener záměrů, ale neruší rozběhnuté dotazy ani synchronizace; mounted chrání vybrané pozdější aktualizace stavu, nikoli samotné síťové účinky.

## Historie, prázdno a pořadí odpovědí

Úspěšná historie nahradí celý seznam a vymaže historyFailed. Null tělo je prázdný úspěch. Každý prvek musí projít převodem na mapu a přísným parserem GarminCIQReading. Jediný neplatný čas nebo nesprávný integer zneplatní celý tento výsledek; dosavadní seznam zůstane a nastaví se historyFailed.

Chybová věta je vidět pouze při prázdné historii a neztišeném Garminu. Starší neprázdný seznam může po chybě dál vytvářet graf bez této věty. Absence grafu také může znamenat méně než dva použitelné body, nikoli chybu přenosu.

Přepínač ihned změní hours na 24 nebo 168 a zahájí dotaz. Dřívější body nemaže. Odpověď nekontroluje shodu se současným hours ani pořadové číslo požadavku. Ověřený příklad: odpověď pro 168 hodin dorazila první, starší požadavek pro 24 hodin druhý; konečný stav měl zvoleno 168, ale body z odpovědi pro 24. Mounted tento souběh neřeší.

## Poslední Garmin karta

ClassifyGarminLiveError označí DioException se statusem 404 jako neverSent. Vše ostatní je fetchFailed. Popisek fetchFailed říká, že se data nepodařilo načíst. NeverSent i neznámá null příčina používají výzvu spustit Garmin widget. Úspěšná null odpověď latest proto také může skončit touto výzvou; text není spolehlivou diagnózou příčiny.

Karta nemá použitelný obsah, pokud chybí celý model nebo jsou Body Battery i stres null. Při alespoň jedné hodnotě zobrazí existující údaje a čas hlavičky. Stáří červeně upozorňuje podle modelového pravidla více než 15 celých minut. Záporný čas hlavičky se pro text ořízne na nulu. Jednotlivá metrika může mít vlastní doplňkové stáří při alespoň pětiminutovém zpoždění za hlavičkou; přesné podmínky má [modelová kapitola](garmin-hc-modely.md).

BlocListener přijímá změnu objektu garminCIQ, jen pokud je nový model nenulový a stránka mounted. Null událost starou místní hodnotu nemaže. Přijetí z Bloc neobnoví historii a nevynuluje liveIssue. Karta tak může získat čerstvější číslo jinou cestou než ruční obnova.

## Záměry a informace o Health Connectu

| Podmínka | Dopad na stránku |
|---|---|
| Garmin dont_use | Skryje poslední kartu, oba Garmin grafy a jejich chybovou větu |
| Garmin pause | Zachová kartu a grafy, ztiší stáří/výzvy a chybu historie; číselné barvy skóre zůstávají |
| HC notice none | Žádná informace; tato větev předchází vyhodnocení pause |
| HC dont_use | Skryje HC informační kartu |
| HC pause při existující informaci | Tichý text bez tlačítka |
| HC unknown | Informace o neurčeném výsledku kontroly bez výzvy udělit oprávnění |
| HC partial | Chybějící skupiny a tlačítko Doplnit |
| HC bez oprávnění / nedostupný | Příslušná karta s tlačítkem Nastavit |

Doplnit a Nastavit navigují na /garmin-setup. Callback po návratu nevyvolává nové zjištění oprávnění. Změna priority směřuje na /wearable-source-priority.

Graf místního tepu a upozornění na více HC zdrojů nemají ve skládací metodě filtr dont_use. Skrytí HC informační karty proto nelze popsat jako vypnutí celé HC části nebo smazání dat. Upozornění na více zdrojů vychází z délky dataSources > 1, ne z prokázaných duplicit konkrétních aktivit.

## Časová okna a příprava bodů

| Vlastnost | Místní tep | Garmin Body Battery / stres |
|---|---|---|
| Vstup | HRDataPoint z HealthConnectData.hrTimeline | GarminCIQReading ze serverové historie |
| Levý okraj | now − 24 hodin | now − hours; běžně 24 nebo 168 |
| Filtr času | timestamp přísně po levém okraji | Stejný, navíc příslušná hodnota není null |
| Minimum | Rodič vyžaduje > 2 vstupní body, uvnitř karty stačí 1 po filtraci | Alespoň 2 body po filtraci |
| Souřadnice x | Celé minuty od levého okraje převedené na double | Stejné |
| Souřadnice y | Tep v bpm | Skóre zdroje bez doplnění jednotky % |
| Číslo nad grafem | Minimum a maximum filtrovaných bodů | Poslední Body Battery podle pořadí seznamu; prostý průměr stresu |

Žádný z těchto filtrů nemá horní mez now, netřídí ani neodstraňuje duplicity. Bod přesně na začátku okna vypadne, budoucí bod projde, pořadí vstupu se zachová. Dva body ve stejné minutě mohou mít shodné x. Příprava tak může předat i bod za pravou hranicí grafu; skutečné zobrazení a ořezání závisí na fl_chart a nebylo zde vykonáno.

Pro stres platí součet hodnot dělený počtem bodů. Každý bod váží stejně i při nepravidelných intervalech. Popisek převádí průměr přes toInt, tedy odřízne desetinnou část směrem k nule. Hodnoty 20 a 31 dávají 25,5, popisek 25. U Body Battery nemusí poslední prvek být chronologicky nejnovější, pokud server dodá neuspořádaný seznam.

Osa tepu používá minY = clamp(minimum − 10, 30, 200) a maxY = clamp(maximum + 10, 50, 220). Tato operace upravuje rozsah osy; nevaliduje vstupní tep. Skóre mají osu 0–100, ani jejich hodnoty se v této vrstvě na rozsah nevalidují.

## Vzhled grafů a význam barev

Tep má červenou vyhlazenou čáru bez značek bodů, plochu pod ní a výšku 100 px. Body Battery má zelenou čáru a pásma 0–25 a 75–100. Stres má oranžovou čáru, pásma 0–25, 50–75 a 75–100 a legendu čtyř stavů; samostatné žluté pásmo 25–50 se nekreslí. Styl není alarmové pravidlo.

| Rozsah čísla | Body Battery | Stres |
|---|---|---|
| null | Šedá | Šedá |
| Nízké skóre | Červená pod 25 | Zelená do 25 včetně |
| Další pásmo | Oranžová od 25 do méně než 50 | Žlutá nad 25 do 50 včetně |
| Další pásmo | Žlutá od 50 do méně než 75 | Oranžová nad 50 do 75 včetně |
| Vysoké skóre | Zelená od 75 | Červená nad 75 |

Body Battery helper čísla nad grafem používá stejné prahy jako karta; čára zůstává zelená. Jedná se o implementovanou vizuální klasifikaci aplikace. Dokumentace jí nepřisuzuje nezávisle doloženou klinickou vhodnost.

Tepové popisky po 240 minutách píšou pouze hodinu a :00, přestože počátek okna nemusí být v celou hodinu. Garmin používá interval 240 minut při hours == 24, jinak 1 440. Formát je při hours <= 24 hodina:00, jinak den.měsíc. Rodič předává pouze 24/168; jiné hodnoty by kombinovaly tato pravidla jinak. Malé texty 8–9 px a překlady vyžadují samostatné vizuální ověření.

## Co je doloženo a co čeká

63 kontrol pokrývá chybové rozlišení, hraniční barvy, prázdné a hraniční grafové vstupy, zachování pořadí/duplicit/budoucnosti, průměr, cache, oprávnění, Bloc přednost, chyby, souběh historie, pořadí obnovy a listener. Použité nosiče State/GetIt/Dio/HC/Bloc a hodiny jsou výslovné náhrady. Test neprováděl skutečné síťové požadavky ani systémové operace.

Početní prefixy grafů byly vykonány bez stromu widgetů. Nastavení os, barev, popisků a podmínky skládání jsou doloženy čtením zdroje. Rozlišení je uvedeno i u symbolů. Převzetí skutečného telefonu, přístupnosti, rozměrů textu a fl_chart zůstává samostatným úkolem.
