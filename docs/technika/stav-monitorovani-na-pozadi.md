# Jak rozlišovat stav monitorování na pozadí

[Technická příručka](README.md) · [Uživatelská kontrola upozornění](../uzivatel/upozorneni.md) · [Rozhodnutí a start/stop](cgm-monitoring-rizeni.md) · [Panel Nastavení](nastaveni-obrazovka.md) · [Doložená vydání](../zmeny/vydani.md)

Uložené zapnutí, běžící nativní služba Androidu, vykonaný Dartcyklus, nové měření a doručené oznámení jsou různé stavy. Žádný jeden údaj je nepotvrzuje všechny. K 20. 10. 2026 bylo posledním doloženým sestavením a majitelem hlášenou instalací APK 1.34.0+48; dnes je u majitele podle společné matice vydání APK 1.52.0+72 (nainstalováno 7. 12. 2026, předtím od 3. 12. 2026 APK 1.51.0+71); dokumentátor skutečný telefon neobsluhoval. Z čísla instalace nelze odvodit provedení každého alarmového scénáře.

## Co ukazuje přepínač a co proces

Panel Nastavení načítá odděleně isRunning, isEnabled a getHealthSnapshot. Přepínač používá uloženou runtime volbu, nikoli výchozí přání nerozhodnutého uživatele. Zelená značí zapnuto a služba hlásí běh, oranžová zapnuto a služba neběží, šedá uložené vypnutí. Možný je i stav vypnuto při stále běžícím procesu: zastavovací invoke není potvrzení ukončení.

IsEnabled reloaduje cache a chybu mění nafalse. IsRunning předává pluginový dotaz bez vlastního catch. Obnova UI postupně čeká na všechny odpovědi a při chybě nebo souběhu může ponechat/přepsat starší stav; [podrobná karta Nastavení](nastaveni-obrazovka.md) vysvětluje tyto meze. Barva není zkouška senzorového vstupu, sítě, zvuku nebo každého kanálu.

## Tři cykly, měření a push

Nastavení → Aplikace na pozadí → Monitorování na pozadí odděluje **Cyklus — služba: … · pojistka: … · appka: …**. Jde o lastCycleFgsAt, lastCycleWmAt a lastCycleFgAt. Vedle nich stojí poslední měření CGM a poslední odeslání na server.

| Údaj | Co dokládá | Co z něj nelze samotného vyvodit |
|---|---|---|
| FGS cyklus | Evidovaný běh služební cesty | Že dostala nové měření nebo doručila alarm |
| WorkManager cyklus | Evidovaný běh záložní cesty | Že současně běží hlavní FGS smyčka |
| Popředí | Evidovaný běh otevřené aplikace | Že bude fungovat po jejím opuštění |
| Poslední CGM | Čas nejnovějšího evidovaného měření | Že je nyní dostatečně čerstvé pro každou funkci |
| Poslední push | Evidovaný úspěch odeslání | Že z něj konkrétní alarm skutečně zazněl |

Varovná větev Přehledu vybírá novější z FGS a WorkManager značky, popředí vynechává. Čerstvá záložní značka může zabránit varování i bez doloženého FGS cyklu. Při obou null není stejná větev jako při prokazatelně starém běhu. Nepřítomnost pruhu tudíž není potvrzení zdraví všech cest.

## Start služby a nezávislá pojistka

Třída BackgroundCgmService i _onStart mají vm:entry-point. Anotace je doložená ve zdroji; samotná přítomnost ani nativní isRunning není skutečnou zkouškou spuštění Dartisolátu. Zdrojová oprava vstupního bodu má vlastní datované projektové doklady. Starší emulátorové pozorování je samostatná evidence, neslouží jako univerzální horní mez prodlevy nebo aktuální telefonní test.

StartService ukládá zapnutí před nativní žádostí, neověřuje její bool výsledek a pokouší se nasadit watchdog a WorkManager. StopService ukládá vypnutí a odesílá příkaz; watchdog odzbrojí jen při výslovně uživatelském důvodu. Značka naplánované pojistky, skutečný běh služby a výsledek sběru mají proto oddělenou odpovědnost. [Přesné pořadí a chybové větve](cgm-monitoring-rizeni.md).

[Žlutý pruh a oznámení zdroje](cgm-pruh-a-oznameni.md) navíc rozlišují chybějící přihlášení telefonního zdroje od dostupných serverových dat. Takový pruh není kompletní kontrola běhu ani oprávnění alarmů.

## Co bylo ověřené

Původní řídicí metody prošly 52 izolovanými případy s RAM předvolbami a výslovnými poskytovateli nativních hranic. Samostatné dřívější karty mají vlastní důkazy ke staleness panelu, alarmovým branám a watchdogu. Nový fyzický telefonní průchod, celý životní cyklus služby, pozadí za úspor baterie, všechny kanály a skutečné doručení tímto převzaté nejsou. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

[Podrobné časy, chyby a BgMonitorHealth](cgm-provozni-stav.md) rozlišují čas měření, cyklu a společné odesílací větve; úspěch otevřené aplikace nemaže chyby pozadí.

[Získání a obnova cache oprávnění](cgm-cache-opravneni.md) odděluje neznámo od nepovoleno a runtime/HC část od Nerušit.

[Sestavení tepu a jeho chybějící pole](cgm-tep-sestaveni.md) vysvětluje, proč připravený provozní objekt nebo testovací zpráva nepotvrzují skutečný hypo alarm.

[Celý provozní reportér](monitor-heartbeat-reporter.md) a [pojistka 45/25min](monitor-watchdog.md) mají vlastní reference a izolované důkazy, oddělené od skutečného doručení.

[Spuštění a záložní příležitosti](cgm-zivotni-cyklus.md) vysvětlují, proč úspěšný návrat WorkManageru nebo příznak běžící služby neprokazují nové CGM měření.
