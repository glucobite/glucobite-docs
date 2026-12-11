# Syai v telefonu: příjem broadcastu a čtení z Health Connect, fronta a místní přenos

[Technická příručka](README.md) · [Android receiver](../reference/android/syai-broadcast-prijem.md) · [Mobilní reference](../reference/mobile/syai-fronta-a-prenos.md) · [CGM zdroje a kvalita](cgm-zdroje-a-kvalita.md) · [Čtení z Health Connect (repozitář)](../reference/android/syai-health-connect.md)

Příjem Syai propojuje nativní Android receiver, souborovou frontu, místní databázi a krok na pozadí. V předchozím APK 1.44.0+58 je jediným vstupem broadcast. V repozitáři (commit `2aef011b2`) a v z něj postaveném APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, přibyl druhý vstup, nativní čtenář Health Connect, který zapisuje do téže fronty; popisuje ho oddíl [Druhý vstup: čtení z Health Connect](#health-connect). Následující průchod vysvětluje pořadí a meze těchto modulů. [Platnost a doložená vydání](../zmeny/vydani.md) se vedou samostatně; tato revize kódu nepotvrzuje funkční průchod konkrétním telefonem.

## Hranice této cesty

Tato kapitola začíná broadcastem oficiální aplikace Syai (v předchozím APK 1.44.0+58 jediný vstup), v repozitáři a ve vydaných APK od 1.46.0+60 také záznamem z Health Connect, a končí třemi spotřebiteli souborové fronty: alarmovým krokem na pozadí, místním zápisem do Drift a ochranou dat při změně účtu. Stránku nastavení Syai a serverová konfigurační pole nehodnotí. Propojení na backendový B-3 quality guard vymezuje pouze v rozsahu telefonního POSTu; úplný guard popisuje navazující kapitola.

Příjem Syai v telefonu **není quality guard**. Telefon přijme tvar zprávy, Dart převede jednotku a odmítne nečitelný tvar, hodnotu mimo rozsah nebo čas příliš v budoucnosti. Telefon nevytváří ani neposílá `quality_flag`. Po přijetí platné dávky však aktuální serverová služba pro `syai_app` načte omezený kontext stejného účtu a zdroje a může uložit serverově vypočtený příznak `frozen`. Stav senzoru, warm-up a expiraci tato B-3 cesta neodvozuje.

## Tok jedné hodnoty

1. Android manifest zveřejňuje `SyaiBroadcastReceiver` pouze pro jednu akci broadcastu aplikace Syai (identifikátor končí `.action.SYAI_TAG_APP`; celý je v konstantě `SyaiBroadcastReceiver.AKCE` a v Android manifestu). `exported=true` dovoluje broadcast z jiné aplikace; dotaz na balíček `com.syai.tag` pouze zpřístupňuje informaci o instalaci a podpisu na Androidu 11+, není oprávněním k senzoru.
2. Receiver pokračuje jen při existenci `filesDir/syai/zapnuto`. Jinak zprávu zahodí bez čítače.
3. Přijme jen `collection=entries`, textové `data` nejvýše 524 288 znakových jednotek podle `String.length` a nejvýše 600 položek. První mez není bajtová velikost JSON. Jedna položka musí být JSON objekt typu `sgv` s kladným číselným `date` a konečným číselným `sgv`; `date` se převádí `toLong()` bez samostatné kontroly konečnosti a desetinná část se ořízne.
4. Receiver připíše JSONL řádek do `fronta.jsonl`. Hodnotu ani časový rozsah zde neposuzuje. Přidá volitelnou šipku, dostupný balíček odesílatele, otisk nainstalovaného `com.syai.tag` a monotónní `prijato`.
5. Dart `SyaiFronta.vyber` čte aktuální díl před výpisem otočených dílů. Tento pořádek brání přeskočení řádků při souběžném otočení. Vrací jen řádky nad vyšší z kurzoru a hranice předchozího účtu.
6. `sgv` se převádí beze zaokrouhlení dělením `SyaiKlice.mgdlNaMmol`. Tato konstanta je pouze alias společného mobilního `kMgdlNaMmol`, jehož aktuální hodnota je `18.0`. Nejde o tvrzení, že úplně každý výzkumný nebo syntetický nástroj v repozitáři už používá 18.0.
7. Fronta odmítne hodnotu mimo 0,5–40 mmol/L a měření více než 15 minut v budoucnosti. Duplicity podle `syai_{epoch_s}` ponechá jen jednou. Platné body seřadí podle času měření, ale kurzory stále postupují podle `prijato`.

Úplný řádek, který `parsujRadek` neparsuje, zvyšuje čítač tvaru, ale neposune kurzor. Parser kontroluje konečnost pouze u `sgv`; nekonečné/NaN `date` či `prijato` mohou při `toInt()` vyhodit výjimku mimo zachycený `FormatException` a zrušit daný vyšší krok čtení. Desetinné `date` a `prijato` se ořezávají na celé číslo.

<a id="health-connect"></a>
<a id="druhý-vstup-čtení-z-health-connect-v-repozitáři-nenasazeno"></a>

## Druhý vstup: čtení z Health Connect

**Platnost:** Celý tento oddíl popisuje kód v repozitáři (commit `2aef011b2`, změna `f4a7898b1`). Z tohoto commitu bylo podle `docs/changelog/CHANGELOG-APK.md`, `EVIDENCE-BUILDU-APK.md` a README buildu postaveno APK **1.46.0+60** (11. 11. 2026 ve 22:46), které bylo podle téhož changelogu u majitele nainstalované od **12. 11. 2026 dopoledne** do 16. 11. 2026; pak ho nahradilo vydané APK 1.46.1+61 a 17. 11. 2026 APK 1.46.2+62. Předchozí APK **1.44.0+58** ani přeskočené, nenainstalované APK **1.45.0+59** tento vstup nemají a Syai v nich přichází jen broadcastem. Dokumentace nic z oddílu nespouštěla; projektové ověření na telefonu majitele z 12. 11. 2026 shrnuje pododdíl Zpoždění za běžného chodu níže. [Reference 27 jednotek](../reference/android/syai-health-connect.md) popisuje každou funkci zvlášť. **Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61)** se mění pravidlo, kdy čtenář čte, časový limit volání a zjištění čtení na pozadí. Zkušební APK 1.46.0+60, které vzniklo 13. 11. 2026 ve VM z revize `4eba05415`, je postavené ze zdroje, který tyto změny už obsahuje; druhé zkušební APK téhož čísla z revize `d4ab4f08e` je neobsahuje. „APK 1.46.0+60“ na této stránce znamená APK nainstalované u majitele 12.–16. 11. 2026. Text níže popisuje APK 1.46.0+60; kde se repozitář a vydaná APK od 1.46.1+61 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) od `9b636bf08` liší, je to u věty výslovně uvedeno.

Podle komentáře zdroje a changelogu v repozitáři posílá aplikace Syai broadcast adresně jen do jiného open-source systému pro řízení pumpy, takže na telefonu majitele 11. 11. 2026 k GlucoBite nedorazil; jde o projektový záznam, ne o ověření této dokumentace. Pozdější zápis z 12. 11. 2026 v `STAV-VYDANI-VEN-2026-11-05.md` uvádí pro týž stav jinou příčinu: Syai 2026 podle něj posílá data jen do Health Connect. Podle obou zápisů cesta přes broadcast k GlucoBite nevede. Podle téhož komentáře Syai zapisuje glykémii do Health Connect se zpožděním asi 2–5 minut a repozitář tuto cestu označuje jako dočasnou.

### Kdy čtenář v repozitáři běží

1. V repozitáři manifest registruje `SyaiHealthConnectStart`, ContentProvider s `exported=false` a autoritou `${applicationId}.syaihcstart`. Android ho vytváří při startu procesu aplikace; podle komentáře i tehdy, když proces po restartu telefonu spustí jen monitorovací služba.
2. V repozitáři jeho `onCreate` jednou za proces spustí `SyaiHealthConnect.spust`: démonické vlákno `syai-hc`, první tik po 20 s, každý další 60 s po skončení předchozího.
3. V repozitáři každý tik postupuje v tomto pořadí:
   - chybí soubor `filesDir/syai/zapnuto` (Syai vypnuté) ⇒ tik skončí a nic nezapíše;
   - od poslední výjimky čtení neuplynulo 5 minut ⇒ tik skončí;
   - poslední známé měření je mladší než 4 minuty **a** poslední čtení mladší než 5 minut ⇒ tik skončí (šetření počtu čtení; tak v APK 1.46.0+60). Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) místo toho tik skončí, když `SyaiHcRozvrh.maCist` vrátí false: poslední měření je mladší než 7 minut a čtení mladší než 5 minut, nebo měření chybí či je starší než 15 minut a čtení je mladší než 3 minuty;
   - Health Connect není dostupný ⇒ do `hc_stav.json` zapíše `hc_nedostupne`;
   - oprávnění ke čtení glukózy není `true` (zamítnuto i nezjištěno) ⇒ zapíše `chybi_opravneni`;
   - jinak čte. Oprávnění ke čtení na pozadí tik předem nekontroluje (ani v repozitáři od `9b636bf08`).

### Co čtenář v repozitáři čte a předává

- V repozitáři čte jen záznamy `BloodGlucoseRecord` s původem `com.syai.tag` (filtr `dataOriginFilter` a ještě kontrola `packageName` u každého záznamu).
- V repozitáři je okno při prvním čtení v procesu 24 hodin, jinak 3 hodiny zpět; horní mez je teď + 5 minut. Čte nejvýš 10 stránek.
- V repozitáři vynechá záznam s časem ≤ 0 nebo s hladinou NaN či nekonečnou a hladinu převede na mg/dL.
- V repozitáři přeskočí časy, které už v tomto procesu předal (paměť nejvýš 2000 časů); po startu procesu předá celé okno a duplicity odfiltruje `pripsano.txt` v přijímači.
- V repozitáři předá položky `{type: sgv, date: čas měření, sgv: mg/dL}` seřazené podle času, po nejvýš 500, metodě `SyaiBroadcastReceiver.pripisZHealthConnect`. Šipku trendu nepředává.
- V repozitáři `pripisZHealthConnect` znovu ověří soubor `zapnuto` a pod společným zámkem `ZAMEK` zavolá stejné zpracování jako broadcast (`zpracujData`): kontrola tvaru, deduplikace, jeden zápis do `fronta.jsonl`, čítače. Odesílatel je pevně `com.syai.tag`, otisk podpisu se doplní z nainstalované aplikace.
- V repozitáři od tohoto místa platí beze změny celý průchod výše: kontrola 0,5–40 mmol/L a nejvýš 15 minut v budoucnosti v Dartu, minutový hlídač fronty, alarmový krok s oknem 12 hodin, místní databáze a odeslání na server. Do fronty jde **čas měření** z Health Connect, ne čas čtení.

### Kdy z hodnoty Syai v repozitáři vznikne alarm a kdy ne

Commit `f4a7898b1` prahy ani pravidla alarmů nemění; alarm z hodnoty Syai vzniká v repozitáři jen stávající funkcí `checkGlucoseAlarm`. Hodnoty níže jsou citované ze zdroje a dokumentace je nehodnotí:

- výchozí práh nízké glykémie `PrefKeys.defaultLowThreshold = 3.9` a vysoké `defaultHighThreshold = 10.0`, pokud uživatel neuložil jiné;
- brána stáří: hodnota se nevyhodnotí, je-li měření starší než uložené nastavení **Ztráta signálu** (`notifSignalLossMinutes`, výchozí `defaultSignalLossMinutes = 15` minut); komentář čtenáře a changelog uvádějí pevných 15 minut (FIND-D3-970);
- `acceptAlarmReading`: pro daný zdroj projde jen měření novější než naposledy vyhodnocené;
- nízký alarm na hraně: první hodnota na nebo pod prahem, nebo přechod z hodnoty nad prahem na hodnotu na nebo pod ním; opakování nejdříve po 15 minutách (`_lowAlarmRepeat`) jen z měření ne staršího než 15 minut (`_lowAlarmRepeatMaxAge`); souběh zdrojů tlumí 90sekundové okno (`_crossSourceAlarmWindow`).

Alarm z této cesty v repozitáři **nevznikne**, když: Syai je vypnuté; Health Connect není dostupný; oprávnění ke glukóze chybí nebo ho nelze zjistit; čtení skončí výjimkou (do dalšího pokusu pauza 5 minut); Syai do Health Connect nic nezapsalo; záznam má jiný původ; hodnota je mimo 0,5–40 mmol/L nebo více než 15 minut v budoucnosti; měření je starší než nastavení Ztráta signálu; čas měření není novější než poslední vyhodnocený bod Syai; nebo je příslušný druh alarmu vypnutý.

### Chybějící hodnota není nula (DK11)

- V repozitáři čtenář neplatný záznam vynechá a nic za něj nedosadí; do fronty nejde nula.
- Když Health Connect v repozitáři nic nevrátí, do fronty nepřijde nic a z této cesty nevznikne žádný prahový alarm; o chybějících datech pak hlásí jen stávající upozornění Ztráta signálu (ID 3, jen když už dřív nějaká hodnota přišla), stávající upozornění ID 41, že Syai neposílá data, a stav karty Syai.
- V repozitáři `posledni_mereni_ms = 0` ve stavu znamená „zatím žádné měření“ a Dart z něj udělá prázdnou hodnotu, ne čas 0.
- V repozitáři se nezjištěný stav oprávnění (`null`) zapíše a na kartě ukáže stejně jako chybějící oprávnění (FIND-D3-973).

### Když Health Connect chybí, oprávnění chybí nebo zápis selže (repozitář)

| Situace v repozitáři | Co udělá tik | Co ukáže karta Syai | Další pokus |
|---|---|---|---|
| Syai vypnuté | nic, ani stav | podle stavu karty „Vypnuto“ | každý tik znovu zkontroluje |
| Health Connect nedostupný | stav `hc_nedostupne` | „Health Connect v tomto telefonu není k dispozici — hodnoty Syai nepřijdou.“ | další tik (60 s), bez pauzy |
| Oprávnění ke glukóze chybí nebo nejde zjistit | stav `chybi_opravneni` | „Chybí oprávnění ke čtení glukózy…“ a tlačítko Povolit | další tik, bez pauzy |
| Glukóza povolena, čtení na pozadí ne | tik pozadí nekontroluje; podle komentáře skončí čtení na pozadí `SecurityException` | „Chybí oprávnění ke čtení na pozadí…“, případně „Poslední čtení z Health Connect selhalo (…)“ | po výjimce za 5 min |
| Glukóza povolena, čtení na pozadí ne a Health Connect tuto funkci neumí (repozitář od `9b636bf08` a vydaná APK od 1.46.1+61) | jako řádek výše; tik pozadí nekontroluje | „Health Connect v tomto telefonu čtení na pozadí neumí…“; tlačítko Povolit se neukáže | jako řádek výše |
| Výjimka při čtení | do stavu jen jméno třídy výjimky; čas posledního měření se neposune | „Poslední čtení z Health Connect selhalo (druh). Zkusí se znovu za 5 minut.“ | nejdřív za 5 min |
| Zápis do fronty selže (návrat −1) | dávka se neoznačí jako předaná, ale čas posledního měření se posune; stav bez chyby | nic (FIND-D3-972) | v tiku, kdy je nejnovější měření staré aspoň 4 min, nejpozději 5 min po čtení, plus až jeden tik 60 s (APK 1.46.0+60; od `9b636bf08` v repozitáři a ve vydaných APK od 1.46.1+61 podle `maCist` také nejpozději 5 min po čtení plus jeden tik); nepředané hodnoty se v okně 3 h pošlou znovu |

Latenci alarmu po neúspěšném zápisu zde jen popisujeme; posouzení patří povinnému nezávislému posudku. Údaj „Poslední čtení“ v `hc_stav.json` je v repozitáři čas posledního pokusu, včetně `hc_nedostupne`, `chybi_opravneni` a výjimky (FIND-D3-971).

<a id="pocet-cteni-a-limity"></a>

### Kolik čtení vzniká, limity Health Connect a zaseknuté čtení (repozitář)

Vše v tomto pododdílu platí pro kód v repozitáři (`c23642ff8` i pozdější HEAD `069fd592f`, soubor `SyaiHealthConnect.kt` shodný s `2aef011b2`) a tedy pro APK 1.46.0+60, u majitele nainstalované 12.–16. 11. 2026. Počet čtení dokumentace na telefonu nespouštěla ani neměřila; kontrola po 24 hodinách (S-2), která má limity Health Connect ukázat, je podle projektu naplánovaná na 13. 11. Commit `9b636bf08` (13. 11. 2026) pak `SyaiHealthConnect.kt` změnil a přidal `SyaiHcRozvrh.kt`; odlišnosti repozitáře uvádí poslední věta položek níže. Tato změna v APK 1.46.0+60 není; obsahují ji až vydaná APK od 1.46.1+61 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026). Kontrola S-2 naplánovaná na 13. 11. se proto týká chování APK 1.46.0+60.

- **Jak často se čte.** Tik běží s pevnou prodlevou 60 sekund od konce předchozího. Čtení se přeskočí jen tehdy, když je poslední známé měření mladší než 4 minuty **a zároveň** poslední čtení mladší než 5 minut. Jakmile je nejnovější přečtený záznam starý aspoň 4 minuty, čte se v každém tiku, dokud nepřijde čerstvější záznam. Dokud čtenář v procesu žádné měření nepřečetl (`posledniMereniMs = 0`, také když Syai do Health Connect nic nezapsalo), pravidlo přeskočení neplatí a každé čtení pokrývá 24 hodin. Kód tedy čte nejvýš jednou za tik, tj. nejvýš asi 1 440krát za 24 hodin. Jedno čtení znamená 1 až 10 volání `readRecords` (stránky) a na Androidu 13 a starším navíc dotaz na oprávnění přes Health Connect. Kolik čtení skutečně vznikne, závisí na tom, kdy Syai záznamy zapisuje. Auditor 11. 11. 2026 odhadl asi 850–1 150 čtení denně; jde o jeho odhad, tato dokumentace ho neověřila. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) rozhoduje `SyaiHcRozvrh.maCist`: bez známého měření a v tichu nad 15 minut čte nejvýš jednou za 3 minuty, tedy nejvýš asi 480krát za 24 hodin (výpočet z kódu, neměřeno), do 7 minut po čase posledního měření nejvýš jednou za 5 minut a mezi 7 a 15 minutami v každém tiku. Kolik čtení denně skutečně vznikne, dokumentace nepočítala ani neměřila.
- **Pauza po chybě.** Jakákoli výjimka při čtení uloží čas chyby. Dalších 5 minut tik skončí hned po kontrole souboru `zapnuto` a stav nezapisuje. Potom čtení zkusí znovu; trvá-li příčina, opakuje se pokus zhruba jednou za 5 minut a jeden tik. Úspěšné čtení pauzu zruší. Při výjimce se už přečtené stránky nepředají a čas posledního měření se neposune.
- **Okna a stránky.** První čtení v procesu a každé další, dokud žádné měření přečteno nebylo, sahá 24 hodin zpět, jinak 3 hodiny zpět; horní mez je teď + 5 minut. Na jeden tik nejvýš 10 stránek; zbytek okna se v tomto tiku nepřečte.
- **Limity Health Connect.** Podle oficiální dokumentace Androidu existují limity počtu volání Health Connect; čísla tato dokumentace neuvádí. Kód počet volání nepočítá a nesynchronizuje přes změny (changes token); spoléhá jen na pravidlo přeskočení a pauzu po chybě. Kdyby volání kvůli limitu skončilo výjimkou, platí pauza po chybě a karta ukáže druh chyby. Při vyčerpání denního limitu by hodnoty Syai z Health Connect nepřicházely až do jeho obnovení. O chybějících datech by se pak ozvalo jen stávající hlídání stáří popsané v pododdílu Chybějící hodnota není nula výše (FIND-D3-1015). Na telefonu neověřeno. Od `9b636bf08` v repozitáři kód volání dál nepočítá a změny nesynchronizuje; S2 jen snižuje počet čtení, takže FIND-D3-1015 je v repozitáři řešen jen částečně.
- **Čtení bez časového limitu.** Volání `readRecords` (`SyaiHealthConnect.kt:197`) i dotaz na oprávnění na Androidu 13 a starším (`:117`) běží v `runBlocking` bez `withTimeout` nebo jiného limitu. Plánovač má jediné vlákno `syai-hc` a `scheduleWithFixedDelay` naplánuje další tik až po skončení předchozího. Kdyby volání nevrátilo, čtení Syai z Health Connect v tomto procesu stojí až do jeho restartu. Výjimka nevznikne, takže `hc_stav.json` zůstane na posledním zapsaném čase a karta žádnou chybu neukáže. Zámek `ZAMEK` se během čtení nedrží, příjem broadcastu tím zablokovaný není. O chybějících datech se opět ozve jen hlídání stáří (FIND-D3-1016). Kdyby visel dotaz na oprávnění při otevření karty (`stav` ve vlákně z MainActivity), Dart most nemá časový limit a sekce Health Connect zůstane jen s nadpisem a vysvětlením. To platí pro APK 1.46.0+60. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) běží `readRecords` (nově `:207`) i dotaz na oprávnění (nově `:116`) v `SyaiHcRozvrh.sLimitem` s limitem 30 sekund. Vypršení u `readRecords` je výjimka, kterou tik chytí: do `hc_stav.json` zapíše druh chyby a nastane pauza 5 minut. Vypršení dotazu na oprávnění vrátí null, takže tik zapíše `chybi_opravneni`. Karta po otevření nečeká na žádný z těchto dotazů déle než limit; `stav` se ptá na dvě oprávnění (nejvýš asi 2 × 30 s) a nová `umiCteniNaPozadi` limit nemá. Zaseknutí čtenáře do restartu procesu tím podle kódu odpadá (FIND-D3-1016); na telefonu neověřeno.
- **Čtení na pozadí.** Aplikace nezjišťuje, zda Health Connect v telefonu funkci čtení na pozadí podporuje: vlastní kód aplikace (`mobile/android/app/src`, `mobile/lib`) `FEATURE_READ_HEALTH_DATA_IN_BACKGROUND` nepoužívá. Přibalený plugin `health` (`mobile/third_party/health`) má metodu `isHealthDataInBackgroundAvailable`, aplikace ji ale nevolá. Karta proto ukáže „Chybí oprávnění ke čtení na pozadí…“ a tlačítko Povolit stejně, ať oprávnění jen není udělené, nebo funkci Health Connect v telefonu nemá; tyto dva případy nerozliší. To platí pro APK 1.46.0+60. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) to aplikace zjišťuje: `SyaiHealthConnect.umiCteniNaPozadi` se ptá na `FEATURE_READ_HEALTH_DATA_IN_BACKGROUND` a výsledek posílá ve stavu jako `pozadi_umi`. Když funkce chybí a glukóza je povolená, karta ukáže „Health Connect v tomto telefonu čtení na pozadí neumí…“ s radou aktualizovat Health Connect a tlačítko Povolit neukáže. Nezjištěný stav se za „neumí“ nepočítá. Tik čtení na pozadí předem nekontroluje ani v repozitáři.

### Zpoždění za běžného chodu (repozitář)

V repozitáři se zpoždění skládá ze zápisu Syai do Health Connect (podle komentáře 2–5 min, neověřeno), z čekání na tik čtenáře a z minutového hlídače fronty. Tik čte, jakmile je poslední známé měření staré aspoň 4 minuty nebo od posledního čtení uplynulo 5 minut, a tiky jdou po 60 sekundách. Dokumentace na telefonu nic neměřila. Projekt 12. 11. 2026 zapsal (`CHANGELOG-APK.md` `[1.46.0+60]`, jen časy, bez hodnot glykémie): se zamčeným telefonem asi od 11:45 do 12:06 přicházely na server hodnoty zdroje `syai_app` po 5 minutách bez mezer, asi 1 minutu po měření; smyčku na pozadí zápis označuje za alarmovou cestu. Po instalaci bylo Syai v GlucoBite vypnuté, takže se nic nepřebíralo; po zapnutí se dohnalo 50 minut zpět. Rozklad zpoždění na jednotlivé části zápis neuvádí. Pravidlo 4 minut platí pro APK 1.46.0+60. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) je další měření „na řadě“ až 7 minut po čase posledního měření a od té chvíle se čte každý tik; podle komentáře zdroje se nová hodnota pozná do 1 minuty od zápisu do Health Connect jako dřív a po návratu z ticha přijde první hodnota nejvýš o 2 minuty později. Dokumentace to neměřila.

## Dvě nezávislá potvrzení

Frontu čtou dva odlišní spotřebitelé:

- `prefKurzor` je coarse push kurzor. Callsite jej posune po HTTP 200/201, pokud omezený detektor v těle nerozpozná `unknown_source`. Není to potvrzení každé položky: vadné JSON tělo nebo jiné kódy v `rejected_items` mohou zůstat nerozpoznané;
- `prefKurzorDb` potvrzuje místní Drift až po úspěšném zápisu nebo přeskočení, které implementace pokládá za duplicitu.

Přímý background push současně nezapisuje do Drift. Lokální kopie vzniká pouze nezávislým `SyaiDoDb` a dostává `syncStatus=pending`. Samotný posun push kurzoru proto starý díl nesmaže, protože běžný úklid vyžaduje i DB kurzor. Před změnou účtu však výběr a počet neodeslaných používají vyšší z obou kurzorů. Pokud coarse ack přešel přes jinak odmítnutou položku dřív, než vznikla DB kopie, pre-switch výběr ji pod tímto maximem znovu nevezme. Zdroj tím dokládá reziduální riziko, nikoli skutečně nastalou ztrátu.

Starý otočený díl se zvažuje až při dvou kladných kurzorech, stáří nejméně 24 hodin a mimo nejvyšší starý díl. Parsovatelné řádky musí být pod oběma kurzory a nesmějí ležet na nebo pod hranicí předchozího účtu. Jednotlivý neparsovatelný řádek se však při rozhodování přeskočí; obsahuje-li díl aspoň jeden parsovatelný bezpečný řádek, vadný řádek sám smazání nezablokuje. Díl bez jediného parsovatelného řádku a chyba čtení/smazání zůstávají zachovány. Aktuální díl se nemaže.

## Přenos do místní databáze

`SyaiDoDb.preved` řadí souběžná volání za isolate-local statický future zámek; mezi izoláty ani procesy tento zámek neplatí. Před čtením ověří zapnutí, generaci účtu a aktivní relaci. Každý bod ukládá jako `source=syai_app`, `localUuid=syai_{epoch_s}` a `syncStatus=pending`. Před zápisem kontroluje stejný čas a zdroj.

Po chybě insertu se znovu hledá stejný čas a zdroj. Pokud existuje, položka se přeskočí. Vedle toho se jako přeskočení bere i textově rozpoznaná SQLite unique chyba; tato druhá větev sama nedokazuje, že kolidující řádek má stejný čas a zdroj, a je proto reziduální mezí, ne „bezpečně doloženou“ duplicitou. Jiná chyba zápisu zastaví dávku. Nejnižší `prijatoMs` mezi místem zastavení a zbývajícími body v měřicím pořadí určí hranici; DB kurzor se posune nejvýše na tuto hranici minus jedna.

V‑4 nad tímto tokem udržuje dvě preference:

- `syai_db_zapis_chyba_od` je první zaznamenaný epochový čas chyby. Další chybné pokusy jej nepřepisují, dokud úspěšný dokončený průchod diagnostiku nesmaže;
- `syai_db_zapis_chyba_pocet` je poslední počet všech bodů dávky s `prijatoMs` na nebo nad hranicí zastavení. Není to přesný počet chybných insertů a může zahrnout body již zapsané nebo přeskočené.

Pomocná metoda diagnostiky ignoruje návratové bool hodnoty ukládání a mazání preferencí, zachytí výjimku a pouze ji zaloguje. Úspěšná větev proto vyjadřuje pokus oba klíče odstranit, ne potvrzenou persistenci. Nula zobrazená jako výchozí počet rovněž neprokazuje nulový počet skutečných chyb.

Diagnostika se volá až po kontrole, že account guard stále platí. Časné návraty při vypnutí, chybějící relaci či účtu, změna účtu, timeout, vnější výjimka a neúspěšná kontrola účtu mohou starou diagnostiku ponechat. Timeout vrací `syai_timeout`, jiné neočekávané selhání `syai_exception`; veřejná metoda neháže.

Obrazovka Syai načítá oba diagnostické klíče i při vypnutém Syai. Jakýkoli non-null `int?` čas — včetně nuly nebo záporné hodnoty — vybere řádek „Zápis do databáze se nedaří“ jako první diagnostiku. Hodnotu bez validace převádí přes `DateTime.fromMillisecondsSinceEpoch`; chybějící počet zobrazuje jako `0`. Periodický dvacetisekundový refresh je uvnitř samostatné zapínací karty a rodičovskou diagnostiku automaticky neobnovuje.

Před načtením vstupů kalkulačky může aplikace čekat nejvýše tři sekundy na stejný přenos. To nemění výpočet dávky: pouze se pokusí dostat už změřenou hodnotu do DB. Při chybě pokračuje kalkulačka se stavem, který už v DB je.

## Alarmový krok a push

`nactiKrokSyai` je oddělený, fail-open krok hlavní CGM smyčky:

- pro alarm čte platné body posledních 12 hodin, nezávisle na push kurzoru;
- pro server čte vše za push kurzorem, seřadí podle `prijato` a omezí jednu dávku na 1000 bodů;
- čtení alarmové i push části má vlastní pětisekundovou mez;
- timeout push části nezruší už sestavenou alarmovou řadu;
- celý krok při timeoutu nebo výjimce vrátí prázdný výsledek s kódem chyby a ostatní zdroje pokračují.

Minutový hlídač porovnává velikost a čas změny aktuálního souboru. Změnu označí jako viděnou až po skutečně proběhlém CGM cyklu. Přeskočený lease nebo výjimka ji nepotvrdí, takže další tik ji zkusí znovu. Pětiminutový běžný časovač zůstává zálohou.

Lease smyčky není atomický zámek. SharedPreferences neumí compare-and-set; po zápisu se běh stáhne jen při cizím vlastníkovi s ostře pozdější expirací a chyba reloadu je fail-open. Dva cykly se proto mohou v úzkém závodním okně překrýt. Watcher dostane `true` jen tehdy, když podnětový běh lease nejprve získal a došel do svého `finally`; neznamená to, že každý síťový či datový krok uspěl.

## Změna účtu a záchrana

Před změnou účtu se aplikace pokusí převést i frontu vypnutého Syai do DB starého účtu. Každý chybějící bod následně ověří dotazem na čas a zdroj. Pokud převod nebo ověření selže, obnoví předchozí DB kurzor a vrátí `false`.

Konkrétní přihlašovací caller při `false` vytvoří blokující počet Syai a změnu odmítne, pokud blokující záznamy zůstávají. Samotný helper však vrací jen bool a jiné callsites jeho výsledek ne vždy používají stejně. Background push kontroluje účet před voláním helperu, ale kontrola není atomická s HTTP a posunem kurzoru; změna po poslední kontrole se uvnitř `_bgPushSyai` znovu neověřuje.

Hranice `syai_hranice_prijato` brání použití starých řádků pro alarm, DB a push. Běžný dílový úklid řádek na nebo pod hranicí chrání před smazáním; širší `smazVse` je samostatný account-cleanup krok, který se pokusí díly smazat nebo odložit jako `zachrana_*`. Tato kapitola nevlastní širší modul exportu neodeslaných záznamů.

## Ověření odesílatele není blokace

Android 14+ může dodat balíček odesílatele; receiver také zjišťuje SHA-256 podpis nainstalovaného `com.syai.tag`. Nedostupný údaj je `null`. Neshoda se ukládá pro následné varování, ale hodnotu neblokuje. Samotný otisk nainstalovaného balíčku není kryptografickým důkazem původu konkrétního broadcastu.

## Co z této revize nelze tvrdit

- že broadcast na konkrétním telefonu skutečně dorazil; komentář zdroje a changelog 1.46.0 v repozitáři uvádějí opak pro telefon majitele 11. 11. 2026, což je projektový záznam, ne ověření této dokumentace;
- že Health Connect, aplikace Syai nebo nativní čtenář fungují na každém telefonu; projektový zápis z 12. 11. 2026 dokládá jen průchod na telefonu majitele s APK 1.46.0+60 (časy na serveru, 20 minut se zamčeným telefonem), ne jednotlivé větve kódu;
- že `sgv` konkrétní verze Syai má v každém zařízení očekávanou jednotku;
- že zápis, alarm, push nebo přepnutí účtu byly vykonány;
- že serverový quality guard konkrétní hodnotu Syai označil — zdroj dokládá možnost výpočtu po serverovém POSTu, ne výsledek konkrétního běhu;
- že přesně pinovaný mobilní zdroj byl součástí instalované APK nebo byl na zařízení provozně ověřen; komponentní stav sestavení a nasazení je oddělen výše.

## Hranice vůči serverovému B-3 guardu

B-3 se spouští až po položkové validaci mobilního batch API. Vybere pouze rodiny bez serverového polleru, dnes Syai. Server dotáže body stejného účtu a aliasu v okně od nejstaršího bodu dávky minus 90 minut do nejnovějšího bodu, s limitem 3000, a vynechá stejné idempotency klíče. Dotaz dnes nefiltruje smazání ani kalibrace.

Guard spojí kontext s novou dávkou, ale vrací příznaky jen pro dávku. Příznak sám měření neodmítá. Při výjimce server pokračuje bez nových příznaků; závěrečný krok odznačí číselné hodnoty nejvýše 4,0 mmol/L. Žádná z těchto vlastností není klinickou zárukou ani důkazem úspěšného provozního běhu. Dvě nové testové deklarace byly v tomto auditu pouze přečteny a mají stav **NOT_EXECUTED**.


