# Historie oznámení: načtení, textový detail a navigace

Vlastník oblasti: mobilní historie upozornění. Stav: úplný zdrojový přezkum s kontrolním čtením 24.10.2026, bez nového nativního průchodu. [Uživatelský postup](../uzivatel/historie-oznameni.md).

Stránka `/notification-history` čte místní archiv přes `NotificationCenter.load()`. Každý řádek otevírá uložený text v `NotificationDetailDialog` se skrytým odkazem Historie. Tato cesta nevyhodnocuje payload a nikdy sama nezapisuje dávku. Živé klepnutí zachycené `MainScaffold` nejdřív zkouší cílovou akci a teprve bez cíle může otevřít stejný detail.

[Jednotlivé definice](../reference/mobile/historie-oznameni-ui.md) · [Ukládání a živé klepnutí](historie-a-klepnuti.md) · [Původní model a úložiště](../reference/mobile/historie-a-klepnuti.md) · [Přihlášení a jeho tap cíl](../reference/mobile/prihlaseni-navaznosti.md) · [Úklid účtů](uklid-uctu.md)

## Co bylo skutečně zkontrolováno

Celý `notification_history_page.dart` má 242 řádků, SHA-256 `07fc2042819132d500040f0535dbbb5eb348d7e124c217f9b3d1a391ac373d30`. Celý `notification_detail_dialog.dart` má 219 řádků, SHA-256 `82ec704f6ee4f48855fa912e031ab1edd5394b2e04856970c170fa7184580061`. Oba odpovídají zachycenému HEAD. Syntax parser ve vlastním scope jednou našel 29 definic bez diagnostiky. Všech 29 dostalo individuálních osm významových polí a 10 anonymních callbacků stálé role. Stávající karty služby a starší runtime důkazy zůstávají zachované.

Tato nová kontrola je source-only: 0 aplikačních případů a 0 kanonických běhů. Nebyly vykonány widgety, nativní dialogy, prefs, DB, účty, zařízení, síť ani notifikace. Pozorované limity jsou důsledky konkrétních těl a jejich skutečných callerů; nejde o nový reprodukční test na telefonu ani o potvrzení nasazení.

## Stav stránky a obnova

`createState()` vytvoří vlastní `_NotificationHistoryPageState`; `_entries` je zpočátku null. `initState()` zavolá `super` a spustí `_load()` bez čekání. `_load()` vyčká `NotificationCenter.load()`, ověří `mounted` a pak v `setState` nahradí celý list. Nemění při zahájení již načtený seznam zpět na null.

| Hodnota `_entries` | Viditelný stav | Dostupné akce |
|---|---|---|
| null | Spinner | V tomto stavu není delete ani pull refresh |
| prázdný list | Ikona a dvě lokalizované zprávy | Prázdný stav nemá `RefreshIndicator` |
| neprázdný list | Hlavička a řádky archivu | Delete, pull refresh a otevření detailu |

`NotificationCenter.load()` reloaduje prefs a vrací uložené pořadí po převodu platných položek; při zachycené chybě vrátí `[]`. Stránka tedy nerozliší chybu od skutečně prázdného archivu. Nemá vlastní timeout, chybovou zprávu ani opakování. Případné dlouhé čekání může zachovat počáteční spinner. V běžném zápisu služba vkládá nejnovější položku dopředu a odřízne list na 80; samotné UI ani load neprovádí vlastní sort či nový limit. Číslo v hlavičce je délka skutečně vráceného listu, nikoli serverový total nebo počet nepřečtených zpráv.

Stránka nemá odběr změn, timer, observer návratu do popředí ani vlastní `dispose`. Nový zápis v pozadí proto sám nevyvolá rebuild. Další čtení přichází z pull refresh neprázdného seznamu nebo po clear; dostupnost pull gesta při krátkém seznamu se tímto čtením nepotvrdila. `_load` nemá request ID nebo single-flight: starší, později dokončené čtení může nahradit novější snapshot. Mounted guard brání tomuto konkrétnímu setState po odpojení, neurčuje pořadí čtení.

## Hlavička, řádek a skutečně dostupný text

`ListView.separated` má `itemCount = entries.length + 1`. Index 0 je hlavička s lokalizovaným počtem, ostatní indexy přistupují na `entries[i-1]`. První oddělovač je `SizedBox.shrink()`, takže mezi hlavičkou a prvním záznamem není čára; další mezery mají Divider. Žádná stránkovací ani vyhledávací akce v těchto tělech není.

Řádek používá `NotificationCenter.labelForType`, sdílenou ikonu, barvu a čas. Titulek má nejvýše dva řádky s ellipsis. Neprázdné tělo má jeden řádek s ellipsis a přesně `replaceAll('\n', ' ')`; není to obecné normalizování whitespace. V detailu není vlastní `maxLines`: titulek je běžný Text a tělo je `Flexible → SingleChildScrollView → SelectableText`. Zobrazí se tedy celý **dodaný uložený** text, který už mohl být při `record` oříznut: služba nechá prvních 1000 UTF-16 jednotek a přidá znak ellipsis. UI původní část za tímto clipem neobnoví. Záznam `db_quarantine_expired` navíc existuje jako archivní stopa bez zobrazené notifikace; délka archivu sama není počet doručení.

Tato dvě UI těla přímo nečtou HTTP archiv, DB, CGM nebo aktuální profil. Čtou pouze seznam služby a údaje entry. Úvodní starší komentář stránky o serverových datech není náhradou současné specifikace backendu. Nemění se tím existující popis serverového archivu. Payload se v náhledu ani detailu nevypisuje a není zde HTML/Markdown renderer. Text se při zobrazení znovu nepřekládá.

## Potvrzené mazání a jeho skutečná hranice

Delete ikona je viditelná pouze po načtení neprázdného listu. `_confirmClear()` získá lokalizace, otevře `showDialog<bool>` a pokračuje pouze pro přesné `true`. Zrušit vrací false, potvrzení vrací true; zavření jinou cestou může vrátit null. Výchozí lokální Flutter `showDialog` má `barrierDismissible=true`. Po true následuje `await NotificationCenter.clear()` a potom `await _load()`.

Český vysvětlující text zní: „Smaže se jen tenhle archiv v telefonu. Zobrazená upozornění ani jejich nastavení to neovlivní.“ To odpovídá konkrétní clear cestě: odstraňuje jen `notif_history_v1`, nevolá cancel oznámení, nezmění alarmové preference a nečistí pending tap klíče. Clear zachytává výjimky a ignoruje bool výsledek remove. Dokončení Future tedy není potvrzením trvalého odstranění. Následné load může znovu ukázat zbytky, nově zapsaná data nebo prázdný list vzniklý chybou load.

Není busy flag ani serializace proti souběžným writerům. `_confirmClear` po zavření potvrzení znovu neověřuje mounted před clear; pozdější `_load` ho kontroluje až po čtení. UI i klíč archivu jsou bez parametru uživatele. Z toho lze doložit absenci filtru v této cestě, nikoli novým během prokázat konkrétní mezikonto scénář. Dřívější pravidla úklidu účtu se nemění.

## Dvě odlišné cesty klepnutí

| Zdroj interakce | Skutečné pořadí | Výsledek |
|---|---|---|
| Archivní řádek | `_row.onTap → NotificationDetailDialog.show(context, e, showHistoryLink:false)` | Textový detail bez dalšího odkazu Historie, bez vyhodnocení tapTarget |
| Živé pending klepnutí s cílem | `MainScaffold → consumePendingTap → target != null → _otevritMistoZNotifikace` | Zápis dávky, NFC, pera nebo přihlášení podle existujícího kontraktu |
| Živé pending klepnutí bez cíle a s entry | `MainScaffold → NotificationDetailDialog.show(context, entry)` | Textový detail s odkazem Historie |
| Bez cíle i bez entry | MainScaffold skončí | Žádný dialog z této větve |

Služba pending slot spotřebuje před dohledáním a posouzením stáří; existující TTL je 10 minut. Tyto mechanismy patří původním kartám a zde se nepřepočítávají jako nové významy nebo testy. MainScaffold má `_notifBusy`; přímá archivní onTap a statická show vlastní zámek nemají. Z historie se proto ani známý payload pizza/dávky nepředá automaticky do formuláře. Detail neukládá příznak přečtení, read ACK nebo dávku.

`NotificationDetailDialog.show` před otevřením ověří `context.mounted`, použije root navigator a bariéru s alpha 0.62 a čeká na zavření modalu. Jeho builder pouze předá entry a flag. Odkaz Historie má přesné pořadí: `GoRouter.of(context)` se získá **před** root pop, pak následuje `router.push('/notification-history')`. Vrácená Future z push se nečeká, callback nemá catch. Zachycení routeru před pop je konkrétní ochrana práce s dialogovým elementem; není to potvrzení úspěchu cílové stránky. Tlačítko Zavřít volá jen root pop bez výsledku.

<a id="calc-notification-history-type-style"></a>
## Ikona a barva se řídí řetězcem typu

**Technická karta `CALC-NOTIFICATION-HISTORY-TYPE-STYLE`.** Vstupem je přesný řetězec typu, výstupem ikona a barevný token. Jednotky se neuplatňují. Následující tabulka je úplné vlastní mapování, bez klinického prahu. Příklady ze zdroje: cgm_alarm_low→gluLow,post_meal_low→accent,neznámý řetězec→generická ikona/accent. Chybějící či jinak zapsaný typ není opraven na podobnou známou hodnotu. Nové vykonání těchto příkladů ani odborné schválení neproběhlo.


Funkce nevyhodnocují glykémii, čas nebo payload. Neznámý typ má `notifications_outlined` a `DT.accent`. Přesné porovnání je case-sensitive.

| Typy | Ikona | Barva |
|---|---|---|
| `cgm_alarm_low`, `rescue_prompt`, `hypo_prediction_alert`, `post_meal_hypo` | `trending_down` | `DT.gluLow` |
| `cgm_alarm_high`, `post_meal_high` | `trending_up` | `DT.warn` |
| `cgm_signal_lost` | `sensors_off` | `DT.text2` |
| `night_hypo_pattern_alert` | `nightlight_round` | `DT.accent` |
| `proactive_gentle` | `lightbulb_outline` | `DT.accent` |
| `proactive_hypo_window` | `lightbulb_outline` | `DT.warn` |
| `post_meal_low` | `restaurant_outlined` | `DT.accent` |
| `sick_day_alerts` | `thermostat` | `DT.warn` |
| `insulin_low`, `insulin_dose_reminder` | `vaccines_outlined` | `DT.accent` |
| `insulin_needle` | `colorize_outlined` | `DT.accent` |
| `bp_reminder` | `monitor_heart_outlined` | `DT.accent` |
| `appointment_reminder` | `event_outlined` | `DT.accent` |
| `supply_low` | `inventory_2_outlined` | `DT.accent` |
| `pizza_effect_reminder` | `local_pizza_outlined` | `DT.accent` |

Ikonový switch má 19 explicitních typů, barevný devět. Například `post_meal_low` a noční vzorec nejsou barevnou funkcí vyhodnoceny jako gluLow. `sensor_expiry` nebo `rescue_sync` použijí generický fallback. To je přesná mapa implementace, nikoli klinický semafor s odvozenými prahy.

## Jazyk a čas

Ovládací texty jsou aktuálně z `AppLocalizations`: cs/en/sk hodnoty 11 použitých klíčů jsou zachyceny přesně v `texty-aktualni.json`. České hlavní texty jsou Historie upozornění, Smazat historii?, Smazat, Zrušit, Historie a Zavřít. `notifHistoryHeader(count)` dosazuje počet do lokalizované věty. Typový štítek přichází z pevně českého `NotificationCenter.labelForType`, zatímco uložený title/body zůstává ve svém původním jazyce. Lokalizovaný rámec tedy sám nezaručuje plně jednotný jazyk veškerého obsahu.

`formatNotificationTime` sestaví `DD.MM. HH:mm` bez roku, sekund, locale a časové zóny. Vnořená `two` používá `toString().padLeft(2, '0')`, delší řetězec neořezává. Funkce nevolá `toLocal()` ani `toUtc()`. Běžné `NotifHistoryEntry.fromJson` vytváří z epoch milisekund lokální DateTime; jiný caller může předat UTC objekt a tehdy helper vypíše jeho UTC komponenty. Nejde o relativní stáří ani o automatický převod při změně zóny otevřené obrazovky.

## Platnost popisu

Popis odpovídá zdrojovému snímku přezkoumanému 24. října 2026. Historie změn je vedena odděleně; datum commitů nebo úvodní komentář není důkaz nasazení. Dostupné komponentní verze uvádí [matice vydání](../zmeny/vydani.md).
