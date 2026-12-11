# CGM: časy provozu, chyby a záměry nositelných zdrojů

[Stav monitorování](stav-monitorovani-na-pozadi.md) · [Zapnutí a zastavení](cgm-monitoring-rizeni.md) · [Přenos a potvrzení](cgm-prenos-a-okna.md) · [18 karet implementace](../reference/mobile/cgm-provozni-stav.md)

Provozní údaje pomáhají vysvětlit, zda aplikace běží a kudy získala podklady. Nejsou samy potvrzením nového měření nebo doručeného alarmu. BackgroundCgmService rozlišuje čas pokusu, dokončení cyklu, vlastního CGM měření, odesílací větve a poslední chyby. Záměry typu „Pozastavit“ mají užší účel: určují informativní hlášení o nositelných zdrojích.

## Kdo stav zapisuje a kdo jej čte

| Vrstva | Odpovědnost |
|---|---|
| LLU a serverová větev `_bgSyncCGM` | Předají zdroj a nejnovější známé measuredAt; při chybě zapíší kód a podle druhu zvýší čítač. Celá synchronizace má další brány. |
| `checkGlucoseAlarm` | Zapíše cyklus a zkusí měřicí heartbeat ještě před svými dalšími časovými a prahovými branami. Samotný zápis proto neznamená vyhodnocení prahu. |
| `_bgRecordPushSuccess` | Aktualizuje sdílený push timestamp/čítač, podle příznaku odstraní chybu. Volají i některé úspěšné záložní či prázdné přenosové větve. |
| `SyncService` v otevřené aplikaci | `recordForegroundPushSuccess` mění pouze sdílený čas push; chyby pozadí neodstraňuje. |
| `getHealthSnapshot` a `BgMonitorHealth` | Přečtou předvolby do neměnného DTO; samy nevytvoří celkové hodnocení provozu. |
| Nastavení a Dashboard | Přidají vlastní texty a časové podmínky. Dashboard porovnává pozadí podle FGS/WM a ignoruje samotný foreground cyklus. |

`_cyclePath` je statické pole jednoho isolatu. Rozlišuje `fgs`, `wm` a výchozí foreground; není zámkem mezi procesy. Zápisy probíhají jednotlivě přes SharedPreferences a mohou se při chybě zastavit uprostřed. Chybové helpery většinou selhání pohltí, ale to neposkytuje transakční konzistenci ani jistotu synchronizace cache.

<a id="cas-mereni"></a>
## „Poslední CGM“ patří času měření

**Pravidlo `CALC-CGM-MEASUREMENT-HEARTBEAT`** ukládá UTC čas předaného CGM bodu. Null nic nezapíše. Hodnota nad aktuálním časem + 2 min se odmítne; samotná podmínka připouští rovnost. Při čitelném předchozím čase se přijme jen přísně novější okamžik. Rovné a starší body nezmění značku, nečitelný předchozí text novému zápisu nebrání.

Příklad: cyklus v 12:00 obdrží měření z 11:55. Provozní dokončení cyklu může ukázat 12:00, ale poslední měření zůstane 11:55. Opětovné stažení téhož bodu v 12:05 neudělá z jeho měřicí značky 12:05. Pomocná metoda sama nemá dolní mez stáří: i starý čas je poctivější údaj než jeho nahrazení okamžikem stažení. O tom, zda je použitelný pro alarm, rozhodují jiné [časové a zdrojové brány](cgm-alarm-adaptery.md).

Povolená dvouminutová budoucí tolerance také znamená, že getter není obecným důkazem „čas není v budoucnosti“. Neověřuje zdroj, prioritu nebo kalibrační příznak. Uložení časové značky probíhá i před některými návraty alarmového evaluátoru. Kód rozlišuje data a jejich další interpretaci; evidence času nesmí být zaměněna za splněné všechny podmínky alarmu.

`_bgRecordCgmSuccess` zapisuje jeden čas vykonání do legacy úspěchu a do klíče dané cesty, potom text zdroje. Následný měřicí helper volá i po zachyceném selhání těchto zápisů. Proto může známé měření zůstat doložené i bez nového razítka cyklu a naopak null measuredAt dovolí nové razítko cyklu bez nového CGM času.

## Chyba, čítač a úspěch nejsou jedno pole

`_bgRecordFailure` vždy zkusí kód a čas. Při `countAsFailure=true` navíc zvýší čítač, při false jej ponechá. Druhý nezávislý blok předá chybu ErrorTelemetry jako error nebo warning s označením cesty. Záznam do této vrstvy není potvrzení odeslání na server; souhlas, redakce a fronta patří [telemetrii](../reference/mobile/telemetrie-chyb.md).

`_bgRecordPushSuccess(clearError:false)` zapíše nový čas a nulu do čítače, ale ponechá kód a čas chyby. To dovoluje ukázat poruchu přímého LLU přenosu i tehdy, když data zachránila serverová cesta. Výchozí true se pokusí oba chybové klíče odstranit. Selhání odstranění může ponechat jen část původního stavu. Helper nemá vlastní HTTP ani položkovou potvrzenku; [rozbor přenosu](cgm-prenos-a-okna.md) vysvětluje, proč ani transportní 200/201 neznamená přijetí každého bodu.

Otevřená aplikace úspěšným push přepíše jen společný timestamp. Nulování background chyb by maskovalo nefunkční službu, proto zde není. Stejně tak poslední úspěšné odeslání samo neříká, který proces je provedl. `_bgIsServiceRunning` naopak zjišťuje nativní bool a při selhání vrátí null; nečte čas měření ani přání monitorovat.

Marker nedostupnosti backendového tokenu má čas prvního zjištění v epochových milisekundách a přepisovaný poslední kód. Existující 0 se nepovažuje za absenci. Značka sama neruší přihlášení a nevyvolává síť nebo notifikaci; úspěšná autentizační cesta ji má vlastní metodou vyčistit. Není to datum posledního selhání ani údaj ze senzoru.

## Čtení snímku a jeho predikáty

`getHealthSnapshot` nejprve získá prefs, potom zkusí reload. Selhání reload zachytí a čte dosavadní cache; selhání získání prefs nebo následného typového getteru zachyceno není. U chybného časového textu `tryParse` vrátí null. Úspěšná data převádí na místní DateTime a zachovává časový okamžik. Konstruktor DTO sám žádné převody ani validaci nevykonává.

`hasActivity` znamená alespoň jeden z osmi časů: pokus, legacy úspěch, měření, tři cesty cyklu, push nebo chyba. Starý čas a samotný čas chyby také stačí. Pouhý zdroj, čítač nebo chybový kód nestačí. `hasError` je jiná otázka: kód není null; i prázdný řetězec vrací true. Není to porovnání, zda chybu už překonal novější úspěch. Provozní obrazovka musí číst konkrétní položky společně, místo aby jednu vlastnost považovala za zdravotní stav člověka nebo záruku alarmu.

Nastavení má vlastní kontrolu stáří měření nad 20 min; null nepobarvuje jako staré měření, ale popisuje absenci. Dashboard hledá poslední známý FGS/WM cyklus, aby otevření aplikace nemaskovalo tiché pozadí. Tyto časové významy jsou různé od [pravidla ztráty signálu](../medicina/alarmy.md) i od pouhého běhu nativní služby.

<a id="zamer-wearable"></a>
## Záměr nositelného zdroje tlumí dvě informativní hlášení

**Pravidlo `CALC-CGM-WEARABLE-INFO-MUTING`** potlačí jen výslovné `dont_use` nebo `pause` u konkrétního klíče. Týká se informace „data nepřicházejí“ s cooldownem 6 h na zdroj a výzvy ke kontinuitě „data chybí“ s cooldownem 24 h. Tyto záměry nečte výběr CGM, prahový alarm, ztráta signálu nebo watchdog.

Původní sdílený parser DataSourcesApiClient čte mapu a ponechá jen známé hodnoty use/dont_use/pause. Jeden neznámý záznam neodstraní ostatní. Prázdná či poškozená cache znamená „nevíme“ a nic sama neumlčí. Wrapper navíc chytá výjimku prefs, která nastane před parserovým try. Čtení nic nezapisuje a samo nereloaduje; jeho volající musí řešit aktuálnost cache. Přesná velikost písmen platí i v helperu: `PAUSE` není `pause`.

Příklad smíšeného vstupu: Oura pause, Garmin neznámá budoucí hodnota → hlášení Oura se potlačí, Garmin se touto vrstvou nepotlačí. Neznamená to příslib doručení Garmin oznámení; jeho další podmínky a oprávnění zůstávají. [Správa zdrojů](../uzivatel/zdravi-a-zdroje.md) vysvětluje uživatelský účel.

## Úklid zbytků LLU při serverové cestě

`isDexcomSource` jen hledá podřetězec dexcom bez ohledu na velikost písmen; není katalogový validátor nebo ověření účtu. Ve vydaném APK 1.41.0+55, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v repozitáři o úklidu po serverové záloze rozhoduje obecnější [`isDolozenyJinyZdrojNezLibre`](../reference/mobile/cgm-provozni-stav.md#symbol-1eb99c337c3ab118): kladně jen pro Dexcom (stejný podřetězec) nebo zdroj z registru, který není Libre, například Syai; `null` ani neznámý zdroj úklid nespustí. `_bgClearStaleLluMirror` se pokusí postupně odstranit čtyři background klíče. Bez tokenu i patientId neprovádí nic, takže samotný osiřelý region/accountId může zůstat. Při chybě odstranění může vzniknout částečný úklid. Secure storage s e-mailem/heslem tato metoda vůbec nečte; nemaže skutečný účet Abbottu. Nejde o univerzální návod odhlášení nebo důkaz následného úspěšného serverového stažení.

## Časová osa a rozsah kontroly

Historie Git doložila getHealthSnapshot v červencovém commitu 10. 7., měřicí helper nejpozději v commitu 3. 8. a další zásah 26. 8., tokenový marker 30. 8. a wearable wrapper 9. 9. Zdrojové komentáře mohou popisovat dřívější rozhodnutí; datum commitu je evidence vloženého kódu, nikoli instalace nebo zkoušky skutečného alarmu. Do příručky je převzato současné tělo, nikoli starší zaměňování času cyklu za čas měření.

75 nových izolovaných případů prošlo v prvním úplném běhu. Vykonaly se přesné vybrané Dart metody, celá neměnná diagnostická třída a původní sdílený parser s enumem. Předvolby a cache, telemetrie a nativní running dotaz jsou explicitní RAM poskytovatelé. Původní DateTime.now zůstal; budoucí příklady používají 1 a 3 min s časovou rezervou, nikoli tvrzení o přesné runtime zkoušce hrany 2 min. Testy neprovedly skutečné pluginy, persistentní data, celou synchronizaci, síť, doručení notifikace ani klinické posouzení. [Evidence ověření](../vyvoj/overeni-dokumentace.md#overeni-cgm-provozni-stav-20261023).

Vlastník: mobilní CGM a provozní diagnostika. Dokumentovaný zdroj podle [evidence vydání](../zmeny/vydani.md); kontrola 23. 10. 2026.

[Čtení backendového tokenu a LLU obnova](cgm-pristup-a-llu.md) vysvětlují původ read-fault diagnostiky i chyby, které může vyvolat následný finally úklid.
