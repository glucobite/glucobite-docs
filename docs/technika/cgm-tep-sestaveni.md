# CGM: sestavení provozního tepu a význam testovací zprávy

[Provozní časy](cgm-provozni-stav.md) · [Cache oprávnění](cgm-cache-opravneni.md) · [Nerušit](alarm-dnd.md) · [Sedm karet implementace](../reference/mobile/cgm-tep-sestaveni.md)

Provozní tep dává serveru podklad o stavu aplikace. Tato část BackgroundCgmService snímek připraví a předá reportéru; samostatný MonitorHeartbeatReporter rozhoduje o odeslání, přístupu, časové bráně a zpracování odpovědi. Připravený objekt ani dokončený best-effort wrapper nejsou potvrzením příjmu na serveru nebo alarmu na telefonu.

## Odkud pocházejí jednotlivá pole

| Pole snímku | Původ a význam |
|---|---|
| appVersion/osName/osSdk | DeviceContext, pouze String/String/int. Neočekávaný typ znamená neznámé pole. |
| monitoringEnabled | Uložené rozhodnutí: true/false/null, bez domyšleného výchozího zapnutí. |
| fgsRunning | Dotaz na nativní službu; chyba znamená null. Nesouvisí automaticky s novým CGM bodem. |
| tři lastCycle časy | Samostatné dokončení FGS, WorkManager a otevřené aplikace. |
| lastReadingMeasuredAt | Uložený čas skutečného měření podle [měřicího helperu](cgm-provozni-stav.md#cas-mereni). |
| lastPushSuccessAt | Společné razítko odesílací větve; může je aktualizovat i otevřená aplikace. |
| consecutiveFailures/kód/čas chyby | Diagnostické předvolby; count default 0, kód může být zachovaný i při úspěšné záložní cestě. |
| backendTokenFaultCode/UnavailableSince | Poslední důvod a čas prvního trvajícího zjištění; epochové milisekundy, existující 0 není absence. |
| watchdogArmedFor | Uložený čas plánované pojistky, nikoli potvrzení jejího budoucího doručení. |
| šest permission bool? | Cache notifikací/baterie/přesných budíků/DNDpolicy/aktivního bypassu/HC. False a chybějící údaj zůstávají odlišné. |
| tři alarmEnabled bool? | Přímo kanonické prefs, bez vlastního legacy fallbacku nebo defaultu v tomto sestavování. |
| lastReadingSource/cgmSource | Stejný uložený řetězec předaný do dvou polí, ne dvě nezávislá ověření zdroje. |
| cgmSourceConnected | Pomocník poskytne doložené false při značce odpojení nebo null; sám nikdy nevytvoří true. |

Snímek nemá pole pro glykémii, dávku nebo číselné prahy. Tímto rozborem se ale neprohlašuje za vykonaný celý přenosový payload nebo serverová kontrola. [Samostatný rozbor reportéru](monitor-heartbeat-reporter.md) doplňuje jeho časové brzdy, payload a odesílací pokusy; backendový příjemce má vlastní stav API. Nepřítomný alarmEnabled není v této vrstvě důkaz, že člověk alarm vypnul; runtime evaluátor může mít jiné vlastní výchozí hodnoty.

## Co se stane při nedostupném údaji

Nejprve se získají SharedPreferences a zkusí reload. Selhání reload se zachytí, ale čte se starší cache. Získání prefs mimo tento catch může naopak selhat celé. DeviceContext má vlastní ochranu: při chybě se pokračuje bez metadat a kosmetický neočekávaný typ se změní na null. Známé `os_sdk` jako double se nepřevádí na int.

CachedBool při chybějícím klíči vrací null, při známém false jej zachová. Neověřuje stáří ani správnost libovolného nesprávně typovaného uloženého údaje. Časový helper DateTime.tryParse vrací null při chybném textu, ale sám neprovádí toLocal/toUtc nebo filtrování stáří. Proto zde nejsou všechny chybové situace jedna společná „neznámo“: typová chyba getteru může ukončit přímou konstrukci. Nadřazené provozní obaly tyto chyby zachytávají.

## Běžný a vynucený pokus

`_bgFlushTelemetry` má dvě oddělené try: nejprve ErrorTelemetry.flushIfDue, potom sestavení běžného tepu. Selhání prvního kroku nezablokuje pokus druhého. Vlastní souhlas, backoff, interval a fronta chyby nejsou v tomto obalu. Volání na konci `_bgSyncCGM` je za catch, nikoli ve finally. [Celý průchod](cgm-synchronizace-celek.md#predcasne-navraty) nově ověřil, že odmítnutá lease, chybějící přístup a návrat bez serverových dat tento flush přeskočí; cesta přes vnější catch jej naopak může dosáhnout. Není to potvrzení odeslání všech tepů.

`sendHeartbeatNow` nastaví force=true a čeká na stejnou konstrukci, chybu pouze zapíše diagnosticky. Nastavení po změně monitoringu na něj čeká; změna Nerušit jej spustí bez čekání. Source reportéru ukazuje, že force přebíjí časové brzdy, ale stále potřebuje použitelný token a úspěšný HTTP pokus. Současně má vlastní single-flight a odložený nejnovější vynucený snímek. Tyto větve reportéru nebyly součástí zde vykonané zkoušky a nejsou potvrzením okamžitého doručení.

Provozní tep nemá v těchto helperech vlastní nový časovač. Uložení nebo přepnutí hodnoty proto není samo další spuštění sítě, zejména pokud volající konstrukci vyvolá asynchronně. Úspěšný zvuk nebo aktuální CGM nelze odvozovat z kosmetických metadat, uložené pojistky či přijatého provozního objektu.

## Co skutečně zkouší „Vyzkoušet upozornění“

Tlačítko Nastavení volá `sendTestNotification`. Ta předá ID **99**, kanál **cgm_alarm_high** a historický typ **test_notification**, aby test nebyl v archivu zaměněný za vysokou glykémii. Titulek a tělo jsou pevné české texty. Nejde o vyhodnocení glykémie, dedup, snooze nebo kontrolu watchdogu.

Skutečný hypo alarm používá vlastní nízký kanál a kategorii; cesta přebíjející Nerušit má další [nativní podmínky](alarm-dnd.md). Zobrazená testovací zpráva proto nepotvrzuje správné nastavení nízkého kanálu, zvuk při Nerušit nebo všechna oprávnění. Tato metoda nepřipravuje DND kanál. Vykonaná zkouška pouze zaznamenala parametry delegace do RAM poskytovatele; nevytvořila skutečné systémové oznámení ani záznam pacientovy historie.

## Historie a důkazy

Git doložil testovací wrapper v commitu 28. 3., provozní sestavení v commitu 31. 8. a vynucenou cestu v commitu 1. 9. Nejde o data nového nasazení. Poslední doložené verze mají [samostatnou evidenci](../zmeny/vydani.md).

31 nových izolovaných případů prošlo v prvním úplném runtime běhu. Použily přesná čtyři původní těla včetně tří lokálních helperů, původní Snapshot a vybrané gettery jako závislosti. Předvolby/cache, DeviceContext, native running, reporter, flush telemetrie a zobrazení zprávy byly RAM poskytovatelé. Zkouška s vyhazujícím poskytovatelem charakterizuje ochranu volajícího; neprokazuje, že skutečný chráněný reporter běžně vyhodí stejnou chybu. Příprava nosiče nejprve postrádala dvě podpůrné metody; kompilační chyba byla opravena doplněním jejich originálů a není vykázána jako chyba aplikace. [Rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-cgm-tep-sestaveni-20261023).

Vlastník: mobilní provozní stav. Zdroj přezkoumán 23. 10. 2026; skutečný reportér, celý sync, HTTP, nativní kanály, účet a telefon nejsou touto dílčí zkouškou převzaté. [Reference sedmi definic](../reference/mobile/cgm-tep-sestaveni.md).

[Úplná reference reportéru a jeho 101 izolovaných případů](monitor-heartbeat-reporter.md) je samostatná od výše uvedených 31 případů sestavení snímku; stejné výsledky se nesčítají dvakrát.
