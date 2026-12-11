# Mobilní R‑1 a MD‑2 až MD‑6 — technický kontrakt

Platnost: aktuální zdroj na pinech vedených v interní evidenci dokumentace. Základ změny je commit `add1c72e5`; pozdější app delta mění jen údaje sestavení, nikoli zde vlastněných třináct zdrojů. Kontrola byla pouze statická.

<a id="r-1-stavovy-automat-id-41"></a>

## R‑1: stavový automat ID 41

`DashboardBloc._detectCgmSourceWarning` zapisuje `PrefKeys.cgmNoLiveSourceAt` jen při jeho dosavadní nepřítomnosti. Zachovává se tedy začátek souvislého období bez živého zdroje; opakované obnovení Přehledu jej neposouvá. Při živém zdroji se značka odstraní. Ostatní přijaté větve detektoru, včetně MD‑1 rozlišení čerstvé hodnoty jiného zdroje než Syai, zůstávají zachované.

`BackgroundCgmService._checkCgmSourceDisconnected` rozděluje příznaky:

| Skupina | Vstup do rozhodnutí |
|---|---|
| `jinyPriznak` | reset secure storage, selhání Dexcom loginu nebo nedostupný backend token; platí ihned |
| `bezZivehoZdrojeOdMs` | první zachovaný čas `cgmNoLiveSourceAt`; platí až při stáří alespoň 10 minut |
| `oznamenoAtMs` | čas po dokončení `_showNotification`; tvoří 12h cooldown, není důkaz doručení OS |
| `ziveOdMs` | procesem zapsaný začátek souvislé nepřítomnosti všech příznaků, jen když ID 41 visí |

Čistý helper `id41Krok` vrací `nic`, `zobrazit` nebo `zrusit`. Rovnost s desetiminutovou mezí už vyhoví. Při zdravém stavu bez dříve oznámeného ID 41 se pomocná značka maže. Při dříve oznámeném ID se první zdravý cyklus zapíše jako `cgmId41ZiveOd`; do deseti minut se nemění notifikace ani cooldown. Návrat libovolného příznaku značku živosti smaže. Po deseti minutách se nejprve odstraní čas oznámení i značka živosti a potom se zkusí `cancel(41)`. Pokud zrušení pluginem vyhodí, chyba se pouze vypíše; odstraněné značky už nevyvolají automatický další pokus o cancel v následujícím zdravém cyklu.

Větev zobrazení volá `_showNotification(id:41, channelId:_signalLostChannelId, ...)` a teprve po jejím návratu ukládá `cgmSourceDisconnectedNotifiedAt`. Wrapper nejprve awaituje plugin show a potom zápis do historie. Statický zdroj nepotvrzuje systémové doručení, viditelnost ani přečtení. ID 2/3, hypo, predikce, dávka, IOB, text a kanál alarmů se R‑1 nemění.

`AccountSwitchCleanup.prefsOsobni` nově zahrnuje `cgmId41ZiveOd`, takže účet B nepřebírá rozběhnutou dobu živosti účtu A. Jednotlivé preference se mažou v existujícím fail-open úklidu; návrat metody proto není atomickým potvrzením odstranění každého klíče.

## MD‑2: identifikátory v ladicí cestě

Ze source literals zmizely konkrétní UID, sériové číslo a ukázka patřící vlastníkovu senzoru. Dokumentace ani registry je neopakují.

`maskMac` přijímá nullable text. Null/prázdno vrátí `mac#—`; přesně šest hex bajtů oddělených jednotně `:` nebo `-` maskuje na pět `XX` a poslední uppercase bajt; jiný tvar vrátí `mac#?`. Volá jej `Libre2PlusBleDriver.connectDirect` jen pro řádek `MAC:`. Helper není součástí obecného `redactTechnical` a poslední bajt zůstává spojitelný.

`Libre2PlusBleDriver.sensorUid` je nullable kopie UID předaného `performAesHandshake` nebo `performA1Handshake`. Oba handshaky jej nastaví až po kontrole nejméně osmi bajtů. `_processFullPacket` bez UID nebo s kratším UID Feistel pokus přeskočí a vrátí se; AES větev před tímto místem zůstává samostatná. Ladicí `_uidZNfcSkenu` parsuje `_l2pGuideUid`; bez skenu vrací null a oba UI handshaky skončí před voláním driveru.

`Libre3KeyDerivation.parseSensorUid` má nezměněný parser; změnila se pouze bezpečná nulová ukázka v komentáři. NFC získané UID může ladicí stránka stále držet a zobrazit. MD‑2 proto není tvrzením, že runtime diagnostika neobsahuje žádný identifikátor.

## MD‑3: redukce odpovědi přihlášení pro log

`kodChybyPrihlaseniProLog` čte pouze Map. `detail` typu List převádí na unikátní, v pořadí prvního výskytu zachované typy odpovídající `[a-z0-9_.-]{1,64}`; bez použitelného typu vrací `validace:?`. Jinak má přednost platný `code`, poté platný string `detail`; volný text je `detail_text`, chybějící/ne-mapový tvar `-`.

`_LoginPageState._submit` přestal do jednoho řádku přidávat `e.response.data`; vypíše HTTP status a výsledek helperu. Stále samostatně loguje `e.type`, `e.message`, `e.error` a prvních pět řádků stack trace. MD‑3 neanalyzuje jejich možné vnitřní texty a není globálním redakčním filtrem.

## MD‑4: formát prahu rychlosti

`mistaPrahuNotifikace` vrací 2 pouze pro přesný suffix `mmol/L/min`, jinak 1. `_ThresholdSlider.build` nadále zobrazuje minuty jako `round()`; ostatní čísla předá `mmolUi` s počtem míst helperu. Rapid-rise/fall callbacks stále ukládají původní `double`; rozsahy, divisions a alarmové vyhodnocení se nemění.

<a id="md-5-trisekundovy-stav-neznamy"></a>

## MD‑5: třísekundový stav neznámo

`KarantenaPruh` dostal testovací loader a stav `_limit/_nacteno`. Timer se zakládá jen při testovacím loaderu nebo dostupné DB. Po `kLimitNacitaniKaranteny` a před dokončením nastaví `_chybaCteni=true`; Future neruší. Pozdní úspěch nastaví souhrn, odstraní chybu a případně odvodí klíč účtu. Výjimka se loguje a ponechá neznámo. Dispose ruší pouze timer.

Bez DB a bez loaderu `_nacti` vrátí a timer nevznikne; výchozí prázdný souhrn skryje pruh. Testovací loader záměrně nečte účet a nevytváří přenosový klíč. Akce přenést, uložit a zahodit nejsou změnou MD‑5.

## MD‑6: kontext ve volbě měření

`MealInsightCard._buildGlukometrKonflikt` vložil za zobrazené IOB existující `PenUnknownIobWarning` a `KarantenaDavkyIobVarovani`. První se ukáže jen při otevřené dávce neznámé velikosti v šestihodinovém okně; druhý podle mladých dávek v karanténě nebo neznámého čtení. Oba jsou display-only. Callbacky volby CGM/glukometru, uložení jídla bez dávky a zrušení zůstávají stejné.

## Registry a meze důkazu

Nové funkční identity a chybějící typy pruhu jsou v [úplné referenci](../reference/mobile/mobilni-ochrany-r1-md.md). Konstanta, preference a pole jsou vedeny v interní evidenci dokumentace; globální inventář symbolů samostatná pole zpravidla nepočítá. Skutečně změněné vazby UI, funkcí (feature), konfigurace (CFG) a výpočtů (CALC) byly aktualizovány jednotlivě. MD‑1, V4 a B‑3 se pouze odkazují a jejich dřívější karty se nepřepisují.

Testové soubory byly jen přečteny. Jejich assertions jsou statický důkaz očekávání, nikoli nový provedený běh, potvrzení instalace nebo klinická validace.
