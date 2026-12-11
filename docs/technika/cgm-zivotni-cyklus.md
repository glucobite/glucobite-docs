# Spuštění a životní cyklus monitorování CGM

[Zapnutí a rozhodnutí účtu](cgm-monitoring-rizeni.md) · [Připomínky](cgm-pripominky-a-kontroly.md) · [Provozní stav](cgm-provozni-stav.md) · [Deset karet implementace](../reference/mobile/cgm-zivotni-cyklus.md)

Telefon připravuje monitorování při startu aplikace, vlastní sběr běží ve foreground službě a WorkManager tvoří další příležitost ke kontrole. Každá cesta má jiné spouštění a vlastní izolační stav. Úspěšné otevření aplikace, nativní hlášení „služba běží“ ani dokončená záložní úloha samy nepotvrzují přijaté měření nebo doručený alarm.

## Co připraví initialize

Main čeká na BackgroundCgmService.initialize uvnitř svého try/catch. Když inicializace selže, může aplikace pokračovat bez dokončené přípravy pozadí. Tato vlastnost je důvodem číst [diagnostiku služby](stav-monitorovani-na-pozadi.md), ne pouze to, zda se zobrazila úvodní obrazovka.

| Pořadí | Příprava | Chybová hranice |
|---|---|---|
| 1 | Inicializace notifikačního pluginu a obou callbacků klepnutí | Výjimka se propaguje; další kroky se neprovedou. |
| 2 | Postupné založení dvanácti Android kanálů, pokud je plugin dostupný | Výjimka uprostřed se propaguje, již provedené kanály se nevracejí. |
| 3 | Konfigurace background služby | Čeká na configure, ale jeho bool nevyhodnotí. Výjimka se propaguje. |
| 4 | Obnova DND stavu a cache oprávnění | Samostatný catch; chyba neblokuje další části. |
| 5 | Výchozí rozhodnutí u nerozhodnutého účtu | Vlastní helper řeší session; toto volání je mimo předchozí catch. |
| 6 | Kontrola restartu podle obnovených prefs | Samostatný catch. Při zapnutí a neaktivní službě požádá o start. |
| 7 | Inicializace WorkManageru a případná registrace fallback jobu | Samostatný catch; registrace úlohy není její skutečné vykonání. |
| 8 | Dorovnání časovaných oznámení | Proběhne před pending akcemi, aby se předčasně nepřepsala stopa výskytu. |
| 9 | Pending pizza, náplň, dávka, lékařská kontrola a zásoby | Jednotlivé kroky mají nezávislé catch. |
| 10 | Údržba Garmin přístupu a nový 24hodinový timer | První údržba běží bez čekání; timer není perzistentní OS job. |

Chybějící Android implementace notifikačního pluginu přeskočí vytváření kanálů a ostatní přípravu nezastaví. Přítomnost pluginu nebo úspěšný návrat konfigurace ale nejsou zkouška skutečného zvuku, alarmového oprávnění nebo spuštěného Dart isolatu.

Initialize nemá vlastní příznak „už hotovo“ ani uložený handle denního timeru. Dvě syntetická volání proto vytvořila dva tyto časovače. To dokládá absenci vnitřní ochrany; není to tvrzení, že současný main provádí běžně dvojí inicializaci. WorkManager má vlastní registrační pravidla, která s touto vlastností timeru nelze zaměňovat.

## Kanály založené touto metodou

Tabulka uvádí explicitní požadovanou důležitost při zakládání. Není potvrzením současného uživatelského nastavení existujícího kanálu nebo slyšitelnosti na telefonu. U položek, kde kód neuvede playSound či enableVibration, se nepřidává domněnka o konkrétní nativní hodnotě.

| ID | Účel | Importance v initialize |
|---|---|---|
| cgm_foreground | Trvalá informace služby | low |
| cgm_alarm_high | Vysoký práh | high |
| cgm_alarm_low | Základní nízký práh | max |
| cgm_signal_lost | Chybějící CGM | defaultImportance |
| rescue_prompt | Výzva zaznamenat léčbu hypo | high |
| night_hypo_pattern_alert | Noční vzorec | high |
| pizza_effect_reminder | Připomínka pizza efektu | high |
| hypo_prediction_alert | Prediktivní upozornění | high |
| proactive_gentle | Jemné proaktivní tipy | low |
| proactive_hypo_window | Rizikové časové okno | high |
| appointment_reminder | Blížící se kontrola | defaultImportance |
| supply_low | Docházející zásoby | high |

Další cesty vytvářejí nebo volí vlastní kanály, například [DND nízkého alarmu](alarm-dnd.md) a [společný zdrojový informační kanál](cgm-pripominky-a-kontroly.md). Dvanáct položek této metody není úplný seznam všech kanálů aplikace.

## Konfigurace služby a nativní vstup

Aktuální AndroidConfiguration má autoStart=false, autoStartOnBoot=true, isForegroundMode=true, notifikační ID 888 a typ specialUse. Současný AndroidManifest deklaruje stejný foregroundServiceType, odpovídající oprávnění, stopWithTask=false a exported=false. Starý úvodní komentář třídy s dataSync se nepřebírá jako platná konfigurace. Typ specialUse ve zdroji není zárukou budoucího nepřerušeného běhu na libovolném Androidu.

IosConfiguration má autoStart=false a onForeground=_onStart. Samotná tato větev nedokládá hotový a přezkoušený iOS produkt.

Třída i _onStart jsou označené vm:entry-point. Zdrojový přezkum potvrzuje anotace a vazbu konfigurace; neprováděl nové release sestavení, tree shaking, nativní start nebo restart telefonu. BackgroundCgmService má soukromý prázdný konstruktor a používá se staticky. Jeho statiky jsou samostatné v jednotlivých isolatech; ukládání značek do předvoleb není atomická náhrada sdílené paměti.

<a id="boot-a-stop"></a>
## Vstup foreground služby a vypnutí

_onStart je void async. Plugin jej vyvolá s instancí služby; volající nedostává Future označující dokončenou přípravu. Nejprve se registrují pluginy, nastaví cesta fgs a zaregistruje posluchač stopService. Teprve potom začne guard předvoleb.

Při úspěšném získání a reloadu předvoleb musí být monitoring výslovně true. False i chybějící rozhodnutí znamenají sundat watchdog, požádat o stopSelf a vrátit se bez fetch a obou timerů. Pokud ale získání nebo reload vyhodí výjimku, prázdný catch tuto kontrolu opustí a příprava pokračuje. Neznámý stav při poruše tedy není totožný s přečteným vypnutím.

Zpráva stopService později pouze vyvolá stopSelf bez čekání. V tomto callbacku se nemění uložené rozhodnutí a nejsou výslovně rušené jednotlivé Timer handles. Skutečný zánik služby a isolatu je práce další vrstvy; ručně vyvolaná RAM zpráva neprokazuje, že na skutečném telefonu již žádný kód neběží. Pro uživatelské vypnutí slouží [uložené řízení monitorování](cgm-monitoring-rizeni.md), ne pouhé zaměnění zprávy za kompletní úklid účtu.

<a id="ticky"></a>
## Pětiminutový a minutový tick

**Pravidlo `CALC-CGM-FGS-TICK-RECOVERY`** určuje příležitosti k práci, nikoli zaručený interval měření. Při průchodu guardem _onStart ihned spustí sync bez čekání a vytvoří dva timery:

| Událost | Tělo callbacku |
|---|---|
| foreground.fetchTick, každých 5 min podle registrace | Spustí _bgSyncCGM bez čekání. Překrytí řeší až lease uvnitř syncu. |
| foreground.alarmAndRecoveryTick, každých 60 s podle registrace | Případně jednou vyvolá aktualizaci trvalé informace, počká na _checkAlarms (ztráta signálu a krok fronty Syai, který může spustit průchod) a potom posoudí zmeškaný fetch. |

Minutový callback na Androidu před prvním nastavením čeká na isForegroundService. Po vyvolání setForegroundNotificationInfo nastaví _fgNotifShown=true, na Future tohoto nastavení však nečeká. Tento flag znamená stav volajícího, nikoli samostatnou nativní potvrzenku zobrazení.

Zmeškaný fetch se zkusí, pokud _lastBgSyncAttempt chybí nebo je přísně starší než 5 minut. Rovnost podle výrazu nestačí; nový skutečný čas může při následujícím průchodu hranici překročit. Budoucí marker nemá vlastní časovou korekci. Marker pokusu nastavuje vlastní sync až po získání lease, takže odmítnutý souběžný vstup nemá být zaměňován za provedený fetch.

Minutový blok má catch, ale chyba před zotavením může toto zotavení přeskočit. Pětiminutový callback má synchronní try kolem unawaited; tento try sám nezachytí pozdější odmítnutí Future. Původní _bgSyncCGM má vlastní vnější catch. Synteticky vyhazující náhrada syncu nebo alarmu sloužila pouze k vymezení strukturální hranice, nikoli jako důkaz běžné propagace chyby jejich skutečných těl.

<a id="wm"></a>
## WorkManager jako záložní příležitost

**Pravidlo `CALC-CGM-WORKMANAGER-FGS-GATE`** používá čas cyklu FGS služby. Dispatcher zaregistruje callback; v samotné obsluze se registrují pluginy a nastaví cesta wm. Název tasku ani inputData aktuální callback nepoužívá pro další větvení.

1. Získá prefs a z jejich současné cache ověří isMonitoringOn. False nebo chybějící klíč vrátí true bez reloadu.
2. Při původním true reloadne předvolby a přečte bg_last_cycle_fgs_at. Nejde o čas popředí ani o společný čas úspěchu.
3. Chybějící nebo neparsovatelný čas znamená zkusit fetch. Jinak je fetch potřeba při rozdílu přísně větším než 11 minut. Budoucí čas samostatná brána neopravuje a může fetch přeskočit.
4. Potom samostatně zkusí kontrolu ztráty signálu a samostatně restart FGS, je-li nativní isRunning false. Čerstvý FGS tep tyto dva kroky sám nevynechá.

Toto pravidlo neověřuje čerstvost každé glykémie. Dříve popsaný FGS cyklus a heartbeat mají [vlastní význam a omezení](cgm-provozni-stav.md).

**Omezení FIND-D3-683:** kontrola zapnutí je před reloadem a neopakuje se po něm. Syntetická cache true s nově uloženým false přesto dosáhla volání fetch a požadavku start. Obrácená stará cache false skončila bez přečtení nového true. To je přesná hranice této obsluhy; vlastní _onStart po nativním startu znovu čte rozhodnutí. Test nedokládá skutečnou četnost závodu, přenos zdravotních dat po vypnutí nebo úspěšný nativní restart. V aplikaci se nic neměnilo.

Callback při návratu přes svůj vnitřní try/catch vrací true i po zachycené chybě. Toto true proto není potvrzení nových dat, alarmu nebo úspěšného restartu. Registrace pluginů stojí ještě před uvedeným try. Periodická úloha navíc nepředstavuje vlastní hodinovou garanci Androidu; místní test OS plánovač vůbec nespouštěl.

## Důkazy, časová osa a meze

66 nových případů vykonalo původní dispatcher, initialize, _onStart a jejich pět vnořených callbacků. IsMonitoringOn a NazvyKanalu byly původní podpůrný kód. Notifikační a servisní rozhraní, předvolby, DND, připomínky a vlastní sync měly výslovné RAM poskytovatele. Timer v nosiči pouze uchoval callback a umožnil ruční tick; nebyl to skutečný časovač ani nativní služba. Třída a soukromý konstruktor mají zdrojový přezkum. Časové testy použily nezměněné hodiny s širokým odstupem, ne tvrzení o přesné runtime rovnosti 11 či 5 minut.

Místní zdroj flutter_background_service potvrzuje Future\<bool> configure/startService; neprováděl se install ani konfigurace skutečného pluginu. Manifest a main byly pouze přečtené. Červencový commit 30.7. dokládá přechod konfigurace na specialUse, změny runtime rozhodnutí jsou v srpnových a zářijových commitech a vstupní anotace třídy v commitu 18.10. Pozdější evidované mobilní vydání není nová vlastní zkouška nočního běhu.

Vlastník: životní cyklus mobilního monitorování. Přezkum 23.10.2026; [evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-zivotni-cyklus-20261023) a [matice vydání](../zmeny/vydani.md). Celý sync, fyzický telefon, nativní plánování a klinické převzetí mají samostatný rozsah.

[Vlastní celý synchronizační průchod](cgm-synchronizace-celek.md) popisuje tělo volané oběma ticky a WorkManagerem včetně předčasných návratů.
