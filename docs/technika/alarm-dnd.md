# Nerušit, alarmový kanál a co dokládá jeho stav

[Technika](README.md) · [Upozornění pro uživatele](../uzivatel/upozorneni.md) · [Úplná reference Dart a Kotlin](../reference/mobile/alarm-dnd.md) · [Pravidla alarmů](../medicina/alarmy.md)

**ID:** MOD-ALARM-DND. **Vlastník:** mobil a nativní Android. **Stav:** významová kontrola celé služby a nativní obsluhy; 51 izolovaných kontrol původního Dartu. Nativní kód, systémové obrazovky a doručení nebyly spuštěny. **Vydání:** [evidence komponent](../zmeny/vydani.md).

## Úloha v cestě alarmu

Alarmové vyhodnocení rozhodne, zda má zpráva vzniknout. Tento modul následně pomáhá zvolit kanál pro nízkou glykémii; sám nevyhodnocuje glykémii, neurčuje dávku a žádné oznámení neposílá. `BackgroundCgmService._fireThresholdAlarm` pro nízkou větev čte `lowAlarmChannelId`, pro vysokou volí `cgm_alarm_high`. Typ zprávy uložený do historie zůstává `cgm_alarm_low` i při použití bypass kanálu.

Prahová nízká větev přidává kategorii alarm. Skóre rizika a prediktivní varování používají jiný kanál `hypo_prediction_alert`; testovací notifikace používá `cgm_alarm_high` a typ `test_notification`. Test tedy neověřuje cestu nízkého alarmu ani přebití Nerušit.

```mermaid
sequenceDiagram
  participant UI as Nastavení nebo start aplikace
  participant D as AlarmDndService
  participant K as Kotlin v hlavním enginu
  participant P as Místní preference
  participant B as Alarmová cesta na pozadí
  UI->>D: refresh
  D->>P: přání alarm_bypass_dnd
  D->>K: isPolicyAccessGranted
  alt přání zapnuté a přístup true
    D->>K: ensureBypassChannel
    Note over K: existující kanál pouze čte, nový zřizuje pod další kontrolou
  else vypnuto nebo přístup není true
    D->>K: isBypassChannelReady
  end
  D->>K: channelAudibility zvoleného ID
  D->>P: alarm_low_channel_id a cache tepu
  D-->>UI: snímek stavu
  B->>P: uložené ID a současné přání
  Note over B: tento krok znovu nečte Android
```

Hlavní engine registruje `AlarmDndChannel` v `MainActivity.configureFlutterEngine`. Pozadí nespoléhá na dostupnost tohoto vlastního kanálu: čte poslední uložený výsledek. Nastavení DND proto patří telefonu a jeho systému, nejde o serverem udělené oprávnění.

## Čtyři různé významy

| Údaj | Význam |
|---|---|
| `wanted` | Místní přání uživatele; chybějící klíč znamená true |
| `policyGranted` | Bezpečnostní bool výsledku dotazu; může být false i při neznámé platformě |
| `channelReady` | Výsledek připravenosti bypass kanálu, unknown se ve snímku nahrazuje false |
| `platformKnown` | Obě odpovědi policy a ready byly nenulové |
| `channelAudible` | Tříhodnotové varovné pravidlo GlucoBite nad fakty o zvoleném kanálu |
| `notificationsEnabled` | Dostupný bool globálního povolení oznámení, jinak null |

`active = wanted && channelReady` nepoužívá oprávnění ani slyšitelnost. Zelený stav v Nastavení ještě navíc vyžaduje, aby `channelMuted` nebyl true. Tep přes `activeOrUnknown` odešle false při vypnutém přání, null při neznámé platformě a jinak `active`. **Bypass aktivní v tepu není potvrzení slyšitelného nebo doručeného alarmu.**

Při `granted=null, ready=true, wanted=true` může místní `active` být true, ale tep je null. Při `granted=false, ready=true` může být active true a současně needsPermission true. Tyto kombinace konstruktor nezakazuje. Ani zmizení varování samo nepředstavuje zkoušku celého doručení.

## Pravidlo varování kanálu

Karta pravidla **CALC-ALARM-CHANNEL-AUDIBILITY**:

1. Oznámení aplikace jsou výslovně vypnutá → false.
2. Kanál podle odpovědi neexistuje → null, i kdyby ostatní předaná pole naznačovala problém.
3. Známá důležitost je pod 4 → false.
4. Zvuk je výslovně nepřítomen → false.
5. Povolení, důležitost nebo zvuk zůstaly neznámé → null.
6. Jinak → true.

To je vlastní provozní pravidlo, bez medicínských jednotek. Hodnota false spouští varování „ztlumený kanál“. Pravidlo ale vyžaduje důležitost alespoň HIGH=4. Android uvádí zvuk i pro DEFAULT=3; označení „ztlumený“ je tedy přísnější než důkaz nepřítomnosti zvuku. Viz [oficiální tabulka důležitosti Androidu](https://developer.android.com/develop/ui/compose/notifications/channels#set-the-importance-level), ověřeno 9. 10. 2026.

Příklady: povoleno, existuje, importance 4 a zvuk → true; totéž s importance 3 → false; neexistující kanál při povolených oznámeních → null; vypnutá oznámení i bez kanálu → false. Chybějící informace neznamená automaticky vypnutí.

Adaptér přijímá importance jako num a usekne desetinnou část přes toInt. Nečíselné typy jsou neznámé; nekonečno/NaN může při přímém volání helperu vyhodit chybu, kterou obal refresh zachytí. Skutečný Kotlin dodává Int. Pravidlo nečte hlasitost, aktuální filtr Nerušit, zvukový výstup ani schopnost člověka upozornění zaznamenat.

## Nativní chování a jeho meze

`ensureBypassChannel` pod SDK26 vrátí false. Existující `cgm_alarm_low_dnd` pouze přečte přes canBypassDnd. U nového kanálu ověří oprávnění, nastaví HIGH, bypass, vibrace, světla, badge a zvuk s AudioAttributes USAGE_ALARM/SONIFICATION. Po createNotificationChannel znovu načte canBypassDnd. Nemaže kanál a nepřepisuje uživatelskou volbu.

Toto je konkrétní strategie GlucoBite. Nepřebíráme obecné absolutní tvrzení komentáře, že bypass již nikdy nelze ovlivnit: aktuální [API setBypassDnd](https://developer.android.com/reference/android/app/NotificationChannel#setBypassDnd(boolean)) výslovně váže možnost aplikace na policy access a na to, zda kanál změnil uživatel. Stejná reference popisuje bypass pro filtr PRIORITY; neprokazuje univerzální průchod každým režimem ztišení. Ověřeno 9. 10. 2026.

Dart zachovává chybějící odpověď kanálu jako null. Některé Kotlin helpery ale zachytí interní Exception a vrátí false; takovou chybu již Dart nerozezná od známého záporného stavu. `channelAudibility` zvlášť zachytává dotaz povolení jako null, při chybě čtení samotného kanálu však zůstane exists=false.

Otevření nastavení vrací pouze úspěch navigace. Při existujícím kanálu a neprokázaně vypnutých oznámeních jde do nastavení kanálu; jinak do nastavení oznámení celé aplikace. Chybějící cílová Activity nebo zachycená chyba vrací false. Aplikace neuděluje oprávnění za uživatele.

## Uložení, obnova a selhání

Přepnutí nejprve zkusí uložit `alarm_bypass_dnd` a potom vždy provede refresh. Při neúspěšném zápisu může vrátit staré přání nebo default true. Uložení vypnutí proto nelze odvodit jen z dokončení Future.

Refresh vrací zjištěné ID i při neúspěšném uložení `alarm_low_channel_id`. UI pak může popisovat bypass, zatímco pozadí čte starší legacy ID. Bool false z preference setteru se ignoruje stejně jako zachycená výjimka, bez explicitního výsledku chyby pro uživatele. Opětovná kontrola může tento rozdíl odstranit, ale nejde o transakci.

Při čtení uloženého ID má vypnuté přání přednost i před dříve uloženým bypass ID. Neznámé ID a poškozený typ vedou k legacy. Výpadek celého úložiště v refresh naopak ponechá výchozí wanted=true a stále může vyvolat dotaz či zřízení nativního kanálu. Žádná z těchto metod nemá zámek proti překryvu volání ani vlastní timeout.

Most `MonitorHeartbeatReporter.cacheDndState` je volán po pokusu uložit ID. Skutečný helper zachytává vlastní chyby; fixture pouze zaznamenává jeho argumenty. Chyba ukládání preference není v tomto snímku samostatným varováním.

## Opakování zvuku nízkého alarmu

Přepínač **Alarm nízké glykémie hraje dokola** (místní klíč `alarm_low_insistent`, výchozí vypnutý) se týká jen prahového alarmu nízké glykémie a jeho zkoušky, a to jen na kanálu `cgm_alarm_low_dnd`, který přebíjí Nerušit (`AlarmDokola.hratDokola`). Trendová hlášení, ostatní kanály, prahy, ID kanálů a opakování po 15 minutách se nemění.

V APK 1.49.1+69 (u majitele od 26. 11. do 1. 12. 2026) dostane takové upozornění příznak Androidu `FLAG_INSISTENT`, takže systém opakuje zvuk kanálu, dokud uživatel upozornění neotevře nebo neodsune. Po mezi 5 minut (`AlarmDokola.mez`) aplikace ověří, že upozornění je pořád v liště a mezitím nepřišlo novější zobrazení téhož ID. Pak ho zruší (`cancel`; Android tím zastaví zvuk i vibrace) a hned ho zobrazí znovu se `silent: true`. Zvuk opakuje systém jako zvuk upozornění a ten hraje v jednu chvíli jen jeden; nové upozornění se zvukem, i z jiné aplikace, proto smyčku ukončí dřív.

APK 1.50.0+70 (u majitele 1.–3. 12. 2026), APK 1.51.0+71 (u majitele 3.–7. 12. 2026) a nainstalované APK 1.52.0+72 (u majitele od 7. 12. 2026) hrají opakovaný zvuk vlastním modulem `mobile/third_party/glucobite_alarm/` (Java, bez nových oprávnění). `GlucobiteAlarm.start` přehrává dokola zvuk kanálu alarmu s účelem `USAGE_ALARM` a podle nastavení kanálu i vibrace; upozornění se pak zobrazí potichu. Přehrávač skončí podle toho, co nastane dřív: uplyne mez, upozornění zmizí z lišty (kontrola každé 2 sekundy, ticho až po dvou kontrolách po sobě), nebo se aplikace vrátí do popředí a přehrávač už hraje aspoň 5 sekund (`stopPoNavratu`); návratem do popředí je i zavření stažené lišty nad otevřenou aplikací (stav `inactive` a pak `resumed`). Ztrátu zvukového fokusu nebere v úvahu, takže hraje i během hovoru; zvuk jiného upozornění ho podle zkoušky ve Zkušebně jen krátce ztlumí (asi 2,4 s). V APK 1.51.0+71 a 1.52.0+72 zobrazuje služba CGM upozornění, která nejsou prahovým alarmem (například trend „klesá“), se `silent: true`, dokud přehrávač hraje (`GlucobiteAlarm.hraje`); když dotaz selže, zobrazí je se zvukem jako dřív. Drží vlastní zámek probuzení s časovým limitem a v procesu běží jen jeden přehrávač. Když zvuk nezačne hrát (chyba, zapnutý režim Nerušit, kanál alarmu bez zvuku nebo zablokovaný), vrátí `start` hodnotu false a upozornění se zobrazí jako v APK 1.49.1+69, se zvukem kanálu a příznakem `FLAG_INSISTENT`.

**Mez i bez přepínače (APK 1.51.0+71).** Vlastní přehrávač hlídá mez sám. Jinak rozhoduje `AlarmDokola.hlidatMez`: tichý přepis po mezi 5 minut se naplánuje, když nehraje vlastní přehrávač a buď je přepínač zapnutý, nebo jde o prahový alarm nízké glykémie či jeho zkoušku na kanálu nízké glykémie (`isLowAlarmChannel`), i s vypnutým přepínačem. Důvodem je výchozí zvuk budíku, který má v souboru značku opakování. Tichý přepis nese čas prvního zobrazení (`when`, `showWhen`), takže lišta po ztišení nevypadá o 5 minut čerstvější. Trendová hlášení se to netýká.

**Opakování nízkého alarmu (APK 1.52.0+72, sestavené 7. 12. 2026, u majitele od 7. 12. 2026).** `lowAlarmRepeatDue` porovnává odstup od posledního alarmu s intervalem 15 minut zmenšeným o toleranci 30 sekund (`lowAlarmRepeatTolerance`). Kontrola služby přibližně po 5 minutách, která přijde těsně před uplynutím 15 minut, tak opakování neodsune o celý cyklus (ve Zkušebně 2. 12. 2026 vyšlo s APK 1.51.0+71 asi 20 minut, 7. 12. 2026 s APK 1.52.0+72 15 minut). Interval, práh, stáří měření ani ID kanálů se nemění.

Popis vychází ze čtení zdroje revizí `24c74d997`, `1c477277d`, `c66dc343d` (APK 1.51.0+71) a `b3884dee1` (APK 1.52.0+72; v `mobile/` se do `c79ecf253` nic nemění); dokumentace aplikaci ani telefon nespouštěla. Zkoušky ve Zkušebně (27. 11., 2. 12. a 7. 12. 2026) a kontrola auditora (1. 12. 2026) jsou projektové doklady; na skutečném telefonu se chování přehrávače po instalaci nezkoušelo. Uživatelský popis je v [upozorněních](../uzivatel/upozorneni.md#přepínač-nerušit-a-varování-o-kanálu).

## Ověření a odkazy

51 kontrol pokrývá explicitní tabulku audibility, hranice 3/4, neznámé typy, všechny kombinace volby ID, pořadí oprávnění a zřízení, výpadek úložiště/platformy, neúspěšné zápisy a obaly šesti metod kanálu. Očekávání jsou zapsána samostatně, nikoli odvozena voláním téhož pravidla.

Původní Dart modul běžel proti paměťovým nosičům; skutečný Kotlin a návazné volající byly ověřeny čtením. Nebyl vytvořen systémový kanál, poslána notifikace, otevřeno nastavení ani změněn telefon. [Reference](../reference/mobile/alarm-dnd.md) uvádí každý symbol; uživatelský postup je v [upozorněních](../uzivatel/upozorneni.md).

[Návaznost cache oprávnění pro tep](cgm-cache-opravneni.md): při návratu do aplikace se DND stav nemění obecnou runtime obnovou; zjištěná aktivita a uživatelské přání mají odlišný význam.
