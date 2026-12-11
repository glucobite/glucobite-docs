# Co mění ovladače oprávnění a typu zařízení v diagnostice

Diagnostická stránka nabízí zkušební notifikaci, dvě žádosti o oprávnění a dva dropdowny typu zařízení. Jde o oddělené ovladače. Výběr senzoru nepřipojí senzor; získané oprávnění samo nepřinese nové měření a dokončená žádost o notifikaci sama nepotvrdí, že ji uživatel viděl nebo slyšel. [Přesná reference](../reference/mobile/debug-opravneni-a-mistni-volby.md) popisuje všech devět dosud samostatně nepopsaných callbacků.

## Tři klepnutí a tři asynchronní odpovědi

„Test notifikace“ zavolá `BackgroundCgmService.sendTestNotification()` a počká na návrat jeho `Future`. Pouze pokud je použitý `context` ještě připojený k widgetu, zobrazí hlášku „Testovací notifikace odeslána“. Tato věta odpovídá místu v kódu po dokončeném volání, není samostatným potvrzením systémového doručení, slyšitelnosti, uzamčené obrazovky nebo hypo alarmu. Kód této closure žádný takový výsledek nečte.

„Battery optimization“ čeká na `requestBatteryOptimization()`. Vrácený bool promítne do dvou textů o povolení nebo zamítnutí výjimky. „Notification permission“ stejným způsobem čeká na `requestNotificationPermission()` a ukáže jednu ze dvou permission hlášek. Krátké aktuální tělo obou službových žádostí předává žádost pluginu a vrací `status.isGranted`; UI samo nerozlišuje další důvody stavu. Podtitulek Android13+ není podmínkou zdejšího callbacku.

Všechny tři funkce mají vlastní asynchronní návrat `Future<void>`, ačkoli `ListTile.onTap` má cílový callback typu `void Function()`. Žádná z těchto funkcí nemá vlastní `catch`, timeout, cancellation nebo příznak bránící dalšímu klepnutí. Když čekání vyhodí výjimku, místní úspěšná snackbar věta se neprovede. Při odpojení widgetu po zahájení operace se potlačí hláška, nikoli zpětně již zahájený systémový účinek. Callback také nečeká na uplynutí zobrazení snackbar zprávy.

Vnitřní algoritmy alarmů a platformních služeb nejsou novou přejímkou. U jejich souboru se změnil celý otisk proti historickému posudku, proto je použit pouze omezený současný deklarativní/await/return kontext pro tyto callery. Žádný starší review stamp se neposouvá.

## Dva dropdowny a šest synchronních callbacků

Senzorové menu získá `SensorTypeExtension.selectableTypes`, pro každý člen vytvoří `DropdownMenuItem<SensorType>` s toutéž enum hodnotou a názvem z `displayName` a spotřebuje mapování přes `toList()`. Nabídka pera provede stejný postup nad `PenTypeExtension.selectableTypes`. Tyto seznamy a popisky mají vlastní přijaté [CGM](../reference/mobile/cgm-kontrakty-zdroje-registr.md) a [pen](../reference/mobile/pero-kontrakt-typy-adaptery.md) kontrakty; zde se znovu netestují.

Každý `onChanged` dostane nullable enum. Null nic nemění. Nenull hodnota vede k synchronnímu `setState` a přiřazení jednoho místního pole. Vnitřní callback se nesmí zaměnit za uloženou konfiguraci, odpověď zařízení či vykonanou NFC/BLE operaci. Neprovádí ani vlastní kontrolu členství hodnoty v nabídce; normální položky UI pocházejí ze zmíněného seznamu.

Počáteční pole jsou senzor `freestyleLibre2Plus` a pero `novoPen6`. Volba žije v paměti daného `State`; žádná zdejší closure nevolá preference, server, registr nebo factory driveru. Omezený přesný lookup obou polí v aktuálním souboru našel pouze deklarace, `initialValue`, dvě přiřazení a navazující vysvětlující text. Ten čte výrobce a deklarované příznaky podpory. Ikona NFC/BLE v tomto shrnutí proto není výsledek testu rádia či konkrétního modelu.

## Hranice příkladů

Všech devět příkladů je ruční NOT_EXECUTED očekávání z kódu. Nebyla vyvolána notifikace, systémová permission žádost, widget, plugin, senzor nebo pero. Nevznikl nový CALC: tento okruh popisuje prezentaci, delegování a místní null brány, nikoli nový výpočet dávky či zdravotní vyhodnocení. Velké tělo stránky a přijaté BLE/NFC/LibreLinkUp algoritmy zůstávají mimo nový rozsah.
