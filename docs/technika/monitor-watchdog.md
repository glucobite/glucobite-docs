# Nezávislá pojistka běhu na pozadí

[Upozornění pro uživatele](../uzivatel/upozorneni.md) · [Pravidla alarmů](../medicina/alarmy.md) · [Provozní tep](monitor-heartbeat-reporter.md) · [Šest karet modulu a volajícího](../reference/mobile/monitor-watchdog.md)

BackgroundMonitorWatchdog plánuje jedno oznámení, které se má ozvat, když aplikace dlouho neobnoví jeho termín. Nezávislost znamená použití systémové gateway mimo vlastní minutový Dart timer; nedokládá, že operační systém za všech podmínek budík doručí nebo že je slyšitelný. Je to provozní pojistka s vlastními omezeními, nikoli další měření glykémie.

<a id="presun-pojistky"></a>
## Přesná pravidla posunu

**Pravidlo `CALC-MONITOR-WATCHDOG`** plánuje na `now+45min`. Při existujícím termínu nejprve zkontroluje zbývající čas:

| Zbývá do uloženého termínu | Chování |
|---|---|
| Více než 25min | Bez plánování, ponechat dosavadní marker. |
| Právě 25min nebo méně | Pokusit se o nový termín now+45min. |
| Marker chybí | Pokusit se o první termín now+45min. |

Zdroj počítá 25min jako `timeout45 − rearmWhenCloserThan20`. Příklad: první plán v14:00 míří na 14:45. V14:20 zbývá 25min a už se zkusí přesun na 15:05. Názvy a komentáře o zbývajících 20min či přibližně 25min mezi změnami tento skutečný predikát nevystihují. Původní kód se dokumentováním neměnil.

Gateway používá ID43, kanál `cgm_monitor_watchdog` a pevný provozní text o45min. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) se titulek a text berou z ARB (`watchdogTitle`, `watchdogBody`) v jazyce aplikace; text radí i Automatické spouštění u telefonů Xiaomi, Huawei, Honor, Oppo, Realme, OnePlus a Vivo a při chybě překladu se použije záložní čeština v kódu. ID a kanál se nemění. Při návratu true se uloží nový epochový čas. Při false se zkusí marker odstranit. Při výjimce celé tělo chybu pohltí a může zůstat starý marker. Stejně tak selhání zápisu po úspěšném plánování vytvoří rozdíl mezi plánem a místní diagnostikou. Vykonaná zkouška používá recording gateway, nikoli skutečný AlarmManager.

## Co obnovovací vstup nedokazuje

`armWatchdogOnDelivery` vyžaduje neprázdné readings a zapnutou runtime volbu monitorování. Neprochází čas ani hodnoty řádků a nemá vlastní podmínku, že alarmový evaluátor úspěšně dokončil práci nad čerstvými daty. Caller za alarmovým try/catch předává původní readings; zachycená chyba evaluace sama tomuto následnému volání nebrání.

Syntetický seznam s dávno starým, ale neprázdným řádkem mohl přes původní helper obnovit plán. To je potvrzení úzké podmínky helperu, nikoli zkouška celé synchronizace, zmeškaného alarmu nebo zdravotní újmy. Dřívější omezení FINDING-WATCHDOG-FRESH se tím zpřesňuje a nepřidává se pod novým číslem. Čerstvost měření a [ztráta signálu](../medicina/alarmy.md) mají své další větve.

Plánovaná pojistka tedy není zelené potvrzení čerstvé bezchybné alarmové série. Platí i opačné rozlišení: neúspěch plánování může mít příčinu v oprávnění či systému a sám neprokazuje, že právě přestala přicházet glykémie. Při interpretaci je potřeba číst [samostatné provozní časy](cgm-provozni-stav.md).

## Zrušení a čtení stavu

Disarm nejprve čeká na gateway.cancel(43), potom odstraní marker. Chyba první operace může ponechat marker i bez potvrzeného zrušení; chyba druhé může ponechat starý údaj po úspěšném zrušení. Operace nemá transakční rollback. Uživatelovo vypnutí a technické zastavení nejsou stejný důvod; [stopService](cgm-monitoring-rizeni.md) předává záměr samostatným parametrem.

ArmedFor čte pouze uložené int milisekundy a vrací DateTime. Neověřuje stav OS, neodstraňuje minulý termín a i0 znamená známý epochový čas. Uživatel proto nemá z tohoto samotného údaje vyvozovat, že skutečný budík pořád existuje.

## Rozsah důkazů

Watchdog a arm helper jsou v commitu 30.8.; datum je evidence kódu, nikoli nový device test. Časové příklady používají explicitně předaný now a ověřují obě strany hranice včetně rovnosti. Skutečná gateway, oprávnění a zvuk se nespouštěly. Z101nových společných případů mají jednotlivé watchdog větve vlastní jména v důkazu; stejný soubor se nepočítá podruhé. [Ověření](../vyvoj/overeni-dokumentace.md#overeni-monitor-heartbeat-watchdog-20261023).

Vlastník: mobilní pojistka. Zdroj přezkoumán 23.10.2026. Nastavení 45/25min je pravidlo softwaru bez nově doložené klinické účinnosti; žádná univerzální fyziologická bezpečná prodleva se z něj neodvozuje. [Reference pěti uzlů a arm helperu](../reference/mobile/monitor-watchdog.md).
