# Průvodce: cílové rozmezí, jednotky a trendové prahy

[Technická příručka](README.md) · [25 úplných karet](../reference/mobile/pruvodce-cile-a-trendove-prahy.md) · [Uživatelský postup](../uzivatel/prvni-spusteni.md#cile-prahy-pruvodce) · [Sdílená data](pruvodce-v1-a-sdilena-data.md) · [Navigace V2](pruvodce-navigace.md)

## Kde se kroky otevřou

Výchozí sestavení směruje `/wizard` do `WizardV2Page`, protože `WIZARD_V2` má v `AppConfig` výchozí hodnotu `true`. Jiný buildový přepínač může otevřít V1. Tento výklad vlastní dva celé UI moduly v `mobile/lib/presentation/pages/wizard/v2/steps/`; nedokládá průchod konkrétním vydaným APK.

`buildWizardV2Steps` řadí `TargetRangeStep` po kroku Nerušit a před `ThresholdsStep`. Cílový krok dědí `optional=false`, trendový vrací `true`. Oba dědí `showFor=true`, takže nemají vlastní podmínku podle Androidu nebo služby CGM. Navigaci, stabilní ID a nabídku **Dokončit teď** řídí shell; tento okruh je znovu nepřezkoumává jako celek. Vlastní ID jsou `target_range` a `thresholds`.

## Tři odlišná čísla

**Cílové rozmezí** je dvojice dolní/horní hodnoty. Průvodce ji ukládá jako osobní cíl a při svém dokončení ji použije také pro low/high alarmové prahy. **Trendové prahy** jsou hodnoty glykémie, při kterých mohou upozornění při stoupání nebo klesání reagovat. **Rychlostní prahy** jsou jiná nastavení v mmol/L/min a tyto dva kroky pro ně nemají posuvníky. Pouhé posunutí trendového slideru samo nezapne typ alarmu.

| Údaj | `WizardState` | Úložiště přes sdílený cubit/službu | Zobrazení |
|---|---|---|---|
| Dolní/horní cíl | Hodnota v `glucoseUnit` | Kanonické mmol/L | Přímo stav, desetina mmol/L nebo celé mg/dL |
| Rising/falling práh | Vždy kanonické mmol/L | Kanonické mmol/L v secure storage a zrcadle prefs | Převod pouze v UI podle `glucoseUnit` |
| Jednotka | Řetězec `mmol/L` nebo `mg/dL` z nabídky | Samostatný secure-storage zápis | Přesná shoda `mg/dL` volí mg/dL větev |

Společný převod používá faktor `18.0`. `mmolToMgdl` násobí a zaokrouhlí na celé mg/dL; `mgdlToMmol` dělí a vrací jednu desetinu mmol/L. Zpětný převod proto není obecně bezeztrátový. Funkce `mmolUi` pouze formátuje desetinný oddělovač podle jazyka a nemění jednotku ani uložené číslo.

## Rozsahy a význam clamp

| Posuvník | mmol/L: minimum–maximum | mg/dL: minimum–maximum | Krok nabídky |
|---|---|---|---|
| Dolní cíl | 2.0–5.0 | 36–90 | 0.1 mmol/L nebo 1 mg/dL |
| Horní cíl | 6.0–15.0 | 108–270 | 0.1 mmol/L nebo 1 mg/dL |
| Při stoupání | 4.0–12.0 | 72–216 | 0.1 mmol/L nebo 1 mg/dL |
| Při klesání | 2.5–6.0 | 45–108 | 0.1 mmol/L nebo 1 mg/dL |

Meze prvních dvou posuvníků pocházejí z `WizardState`. Čtyři statické konstanty trendových mezí vlastní `ThresholdsStep`; nejsou samostatnými funkcemi. Tabulka popisuje programové UI meze, nikoli klinické schválení vhodných osobních cílů.

Každý slider omezí pomocí `clamp` jen hodnotu svého jezdce. Popisek i text vedle názvu čtou původní stav a mohou tak ukázat číslo mimo rozsah jezdce. Sestavení widgetu tím číslo neopraví ani nepřepíše úložiště. Žádný vlastní helper neprokazuje konečnost čísla či platnost neznámého řetězce jednotky. Nabídka jednotek obsahuje dvě konkrétní hodnoty; její callback bere `sel.first` bez místní ochrany prázdné množiny.

Cílové popisky používají `mmolUi` s jednou desetinou při mmol/L a bez desetin při mg/dL. Trendové mg/dL popisky používají celočíselný `toStringAsFixed(0)`, mmol/L větev `mmolUi`. Posuvníky předají mg/dL vstup zaokrouhlený na celé číslo. Trendový callback jej navíc převede zpět do kanonické jednotky; cílový callback převod ponechá cubitu.

## Odkud přijdou předvyplněné hodnoty

Samotné konstruktory kroků nic nenačítají. Sdílený `loadExisting` načte lokální jednotku a canonical cíle. Následně se pokusí o profil ze serveru. Pokud získá dvojici čísel `target_low`/`target_high` s `high > low`, použije ji a zapíše i lokálně. Tato větev není v kódu podmíněna prázdností místních cílů; starší komentář o novém telefonu není úplným kontraktem větve. Při zachycené chybě pokračuje s dosaženým stavem, bez společné transakce pro oba zápisy. Z toho nelze odvozovat pozorovaný incident na zařízení.

Při mg/dL se cíle převedou do zobrazovacího stavu. Trendové prahy se načtou samostatně z telefonu a zůstanou v mmol/L. Hodnoty čistého konstruktoru `WizardState` 3.8/7.8 pro cíl a 6.5/4.5 pro trend nejsou potvrzením toho, co ukáže již načtený účet.

**Obnovit doporučené** deleguje `restoreRecommendedTargets`, která čte programové canonical defaulty `UserSettingsService` 3.9/10.0. V mmol/L ukáže 3.9/10.0, v mg/dL 70/180; v obou případech zapíše 3.9/10.0 mmol/L. Starší konstrukční pomocné hodnoty `WizardState.defaultLowMgDl/defaultHighMgDl` 68/140 nejsou zdrojem této obnovy. Tlačítko nemění trendové prahy, jednotku, profilová léčebná pole ani celý průvodce. Název tlačítka nevyjadřuje individuální léčebné doporučení dokumentace.

## Průběžný zápis a dokončení

Cílový a trendový krok registrují callbacky s cílovým UI kontraktem `void`. Cubitové metody vracejí `Future<void>`, na kterou UI callbacky nečekají. To je popis cílového rozhraní a delegace, nikoli neověřené tvrzení o přesném odvozeném návratovém typu anonymní closure.

1. Při cílovém posunu cubit nejprve emituje zobrazovací hodnotu a pak ji uloží kanonicky. Při změně jednotky odvodí canonical cíle, emituje nový zobrazovací stav a postupně zapisuje jednotku, dolní a horní cíl. Při opětovném výběru stejné jednotky ji jen uloží, bez převodu cílů.
2. Při trendovém posunu cubit emituje canonical číslo. `UserSettingsService` poté zapíše secure storage a zrcadlo `notifRisingThreshold` nebo `notifFallingThreshold` v prefs. Tento práh tedy může ovlivnit čtenáře nastavení ještě před dokončením průvodce; callback zde nemění přepínač alarmu.
3. `completeWizard` nejprve zapíše dokončení a pak zavolá `_saveDefaultNotifThresholds`. Z cílů odvodí canonical low/high alarmové prahy a uloží je přes settings službu; canonical trendové prahy zapíše do prefs bez dalšího převodu.
4. Dokončení zapíná rising, falling, rapid-rise, rapid-fall, low, high a signal-loss typy. Rychlostní prahy a dobu ztráty signálu doplní pouze při chybění klíče a označí je výchozí zástupkou. Tyto položky nejsou dalšími vstupy vlastněných dvou UI kroků.
5. Až potom následuje profilový update cílového rozmezí a provozní tep. Na profilový update se nečeká jako na potvrzené serverové uložení. Podrobný protokol a známé částečné selhání dokončení popisuje [sdílený cubit](../reference/mobile/pruvodce-sdileny-cubit.md) a [jeho technický tok](pruvodce-v1-a-sdilena-data.md).

Samotné posunutí cílového slideru tedy není přímým zápisem alarmového low/high prahu. Dokončení naproti tomu může přepsat dříve nastavené low/high i trendové prahy aktuálním stavem průvodce, včetně situace, kdy uživatel volitelný trendový krok nepoužil. **Zpět** nevrací průběžné zápisy a **Dokončit teď** samo nepotvrzuje dřívější nečekané Future jednotlivých UI callbacků.

## Selhání a souběh

Těla kroků nemají vlastní timeout, debounce, frontu zápisů, účetní/generační epochu, lokální chybovou zprávu nebo rollback. Emise RAM předchází diskovému zápisu. Více rychlých gest může spustit více delegovaných zápisů; samotná změna labelu není potvrzení jejich úspěchu ani pořadí. Secure storage a prefs nejsou společná transakce; část operace může být provedena před pozdější chybou. Tento zdrojový popis neprokazuje konkrétní provozní selhání telefonu.

`buildWhen` u cílového kroku porovnává jednotku a dva cíle, u trendového jednotku a dva trendové prahy. Jiná emise stavu nemusí vyvolat tuto přestavbu. Widgetové změny tématu/lokalizace nebo rodičovského stromu jsou samostatný důvod; filtr není globální zákaz rebuildu.

## Konkrétní kontrolní situace — NOT_EXECUTED

- Po obnově při mg/dL se očekává 70/180 na obrazovce a 3.9/10.0 v canonical úložišti. Nezaměnit s počátečními 68/140.
- Při trendovém výběru 117 mg/dL se předá 6.5 mmol/L. Nezmění se rychlostní práh v mmol/L/min.
- Při syntetickém dolním cíli 1.0 mmol/L se thumb omezí na 2.0, text stále formátuje 1.0. Build sám hodnotu neopraví.
- Při selhání druhého zápisu trendového prahu může být předchozí RAM/secure-storage krok dokončen. Z textu nelze tvrdit společný rollback.
- Při dokončení s aktuálním cílem se low/high alarmy odvodí z něj i bez ruční návštěvy Nastavení. Nejde o zkoušku doručení alarmu nebo správnosti jeho evaluátoru.

Všech 25 vlastních jednotek má v [referenci](../reference/mobile/pruvodce-cile-a-trendove-prahy.md) vlastní konkrétní příklad. Tento přezkum byl zdrojový: neproběhl widget, aplikace, serverový požadavek, storage, alarm ani klinické ověření.
