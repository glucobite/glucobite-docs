# Android aktivita, kanály a životní cyklus

[Technická příručka](README.md) · [Laboratorní NFC a kryptografie](libre-laboratorni-nfc.md) · [Všech 75 definic](../reference/android/main-activity.md) · [Pravidla](../medicina/libre-laboratorni-pravidla.md)

`MainActivity.kt` je vstupní Android aktivita mobilní aplikace. Propojuje Flutter s funkcemi telefonu: Health Connect, sdílení souborů, NFC a pomocné výpočty vývojových senzorových cest. Vedle těchto vlastních handlerů připojuje samostatné pluginy pera a výběru JSON. Ty mají vlastní odpovědnost; registrace pluginu v aktivitě sama neprovádí import ani synchronizaci.

Výklad odpovídá zdrojům zkontrolovaným 24. října 2026 (oddíl [Pásmo z Androidu](#pasmo-z-androidu) revizi `1d4fc0e2` z 31. října 2026). Jeho 75 jednotlivých definic zahrnuje 37 pojmenovaných funkcí, 33 callbacků, dvě třídy, dva objekty a jeden konstruktor. Zvlášť jsou doloženy [vybrané výpočetní kontroly](../reference/android/main-kontroly.md). Životní cyklus Androidu, systémové dialogy, sdílení a fyzické NFC tímto během vykonány nebyly.

## Jak spolu části souvisejí

| Vrstva | Co zajišťuje | Kam pokračovat |
|---|---|---|
| Vytvoření aktivity | Systémové lišty, pokus o registraci kryptografického provideru, callback oprávnění HC | `onCreate` v [referenci](../reference/android/main-activity.md) |
| Připojení Flutter enginu | Registrace pluginů a handlerů nad messengerem | `configureFlutterEngine` ve stejné referenci |
| Health Connect | Systémová žádost, dotaz na vybraná oprávnění a dostupnost | [Přesné pravidlo](../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions) |
| Sdílení souboru | Předání povoleného souboru systémovému chooseru | Oddíl níže |
| Pásmo z Androidu | Id a aktuální posun systémového pásma pro detektor pásma (není ve vydaném APK 1.41.0+55; je poprvé ve vydaném APK 1.42.0+56, i ve vydaném APK 1.44.0+58 a v APK 1.46.0+60) | [Oddíl níže](#pasmo-z-androidu) |
| Běžný NFC odchyt | Převzetí tagu bez čtení jeho dat | [Životní cyklus NFC](../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle) |
| Čtení pera | Samostatný plugin a protokolová session | [Android plugin NovoPen](novopen-android-plugin.md), [session](novopen-nativni-relace.md) |
| Vývojové senzorové NFC a BLE | Aktivní protokolové pokusy, raw výstupy a pomocné výpočty | [Laboratorní kapitola](libre-laboratorni-nfc.md) |

Callbacky jsou v referenci pojmenované podle události, například `health.permissionResultDelivered` nebo `novoPen.readerReleasedRestorePassive`. Toto jméno vystihuje jejich účel a není závislé na pořadí anonymních funkcí v souboru. Přesná syntaxe inventury neprovádí automatické rozlišení všech volání; uvedené vazby pocházejí z individuálního čtení konkrétních míst.

## Vytvoření a připojení aktivity

Po `super.onCreate` se aktivita pokusí nastavit zobrazení od okraje k okraji a dočasné systémové lišty ovládané gestem. Od API 29 vypíná vynucení kontrastu navigační lišty. Tyto úpravy jsou obalené vlastní chybovou větví, takže neúspěch této části nepředstavuje sám o sobě úspěch nebo chybu získání zdravotních dat.

Další samostatný pokus volá `Security.addProvider(BouncyCastleProvider())`. Návratovou hodnotu nekontroluje a zpětně neověřuje, který provider je skutečně dostupný pod jménem BC. Přítomnost závislosti `bcprov-jdk18on:1.78.1` v sestavení proto není dokladem konkrétního chování provideru v telefonu. Dokumentační JVM kontroly si provider připravily výslovně ve svém odděleném prostředí.

Registrace launcheru Health Connect probíhá při vytvoření aktivity. Později `configureFlutterEngine` připojí `AlarmDndChannel`, `NovoPenPlugin`, `JsonFilePickerPlugin` a vlastní utility, HC, senzorový NFC a BLE crypto handler. Úklid staré `juggluco_cache` je pouze best effort odstranění tohoto staršího adresáře; nevytváří aktuální aktivní přenosovou cestu Juggluco.

## Health Connect: žádost a stav jsou různé operace

`hcReadPermissions` sestavuje šest READ skupin: kroky, spánkovou relaci, tep, klidový tep, saturaci a celkovou vydanou energii. Více aplikačních druhů spánku může sdílet jednu systémovou skupinu. `requestPermissions` přidává ještě cvičení, takže žádá sedm skupin.

| Operace nebo událost | Výsledek a důsledky |
|---|---|
| Žádost s existující pending odpovědí | `HC_BUSY`; další dialog se tímto handlerem nezahájí. |
| Žádost bez launcheru | `HC_NO_LAUNCHER`. |
| Přijatá žádost | Uložit odpověď a spustit systémový kontrakt se sedmi skupinami. |
| Návrat kontraktu | Převzít pending, vymazat ho před odpovědí a vrátit skutečnou množinu udělených oprávnění jako seznam. |
| Výjimka při spuštění žádosti | Vymazat pending a vrátit `HC_ERROR`. |
| `getGrantedPermissions` na SDK pod 34 | `HC_UNSUPPORTED_SDK`; jde o podmínku této vlastní kontrolní větve. |
| Dotaz při nedostupném SDK HC | `HC_UNAVAILABLE`. |
| Úspěšný stavový dotaz | Filtrovat šest helper skupin podle `PackageManager.checkSelfPermission`. |
| Výjimka ve stavovém dotazu | `HC_ERROR`; výsledek nezjištěn. |
| `isAvailable` | Porovnat stav SDK; při výjimce vrátit false. |
| Zánik aktivity s pending | Pokus o `HC_CANCELLED`, potom vymazání pending. |

Prázdná nebo částečná množina je konkrétní výsledek kontraktu. Neprázdná množina neznamená, že byly uděleny všechny potřebné skupiny. Výjimka dotazu zase neprokazuje jejich odebrání. Žádost nemá stejnou explicitní podmínku SDK 34 jako tato kontrola, a tabulku proto nelze použít jako obecné minimum podpory Health Connect.

Oficiální [PermissionController](https://developer.android.com/reference/androidx/health/connect/client/PermissionController) popisuje kontrakt se vstupní i výstupní množinou oprávnění. Aktuální aplikace zde stav zjišťuje vlastním dotazem na PackageManager; samotná podobnost názvu neznamená volání stejnojmenné SDK metody.

## Sdílení souboru

Utility handler ve vydaném APK 1.41.0+55 přijímá pouze `shareFile`; od revize `1d4fc0e2` (poprvé ve vydaném APK 1.42.0+56, i ve vydaném APK 1.44.0+58 a v APK 1.46.0+60) přidává `timeZoneId` ([níže](#pasmo-z-androidu)). Chybějící `path` vrací `INVALID_ARG` s textem `path is required`; neznámá metoda končí `notImplemented`. Helper sestaví soubor, vytvoří content URI přes FileProvider a otevře chooser `Export debug log`. Intent má `ACTION_SEND`, MIME `text/plain`, `EXTRA_STREAM` a dočasný grant pro čtení URI.

Autorita použitá kódem odpovídá manifestu: výsledný application ID s příponou `.fileprovider`. Aktuální `res/xml/file_paths.xml` povoluje pouze cache aplikace pomocí `cache-path` s `path="."`. Samotný argument cesty tím nezpřístupní libovolný soubor telefonu. FileProvider, neexistující soubor nebo otevření chooseru však mohou selhat; v tomto helperu není obecná catch větev, která by vše převedla na vlastní chybovou mapu.

Oficiální [nastavení bezpečného sdílení Androidu](https://developer.android.com/training/secure-file-sharing/setup-sharing) vysvětluje vazbu sdílených URI na deklarované XML cesty. Zde uvedené omezení na cache je navíc doloženo konkrétním aplikačním XML. Otevření chooseru není potvrzení, že cílová aplikace soubor převzala.

<a id="pasmo-z-androidu"></a>
## Pásmo z Androidu

Od commitu `1d4fc0e2` ([v původní evidenci run5 nevydáno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a v APK 1.46.0+60) utility handler obsluhuje také metodu `timeZoneId`. Vrátí mapu `id` = `TimeZone.getDefault().id` (například `America/New_York`) a `offsetMs` = posun tohoto pásma od UTC v milisekundách v okamžiku volání, včetně letního času. Hodnotu neověřuje a nepotřebuje oprávnění ani síť. Volá ji Dart funkce [`nactiNativniPasmo`](../reference/mobile/synchronizace-casoveho-pasma.md#symbol-4a08beebfe6165d3), která id i posun předá detektoru pásma; přijetí id a další kroky popisuje [časové pásmo telefonu](casove-pasmo-telefon-profil.md#pasmo-z-androidu).

Komentář zdroje uvádí, že Android výchozí pásmo po změně aktualizuje hned, kdežto Dart až po novém spuštění aplikace. Na zařízení to v dokumentaci ověřeno nebylo. Vydané APK 1.41.0+55 metodu nemá (volání by skončilo `notImplemented`) a neobsahuje ani volajícího v Dartu. [Funkční karta](../reference/android/main-activity.md#symbol-6b6ec3125362a614).

## NFC při přechodech aplikace

`onResume` získá adaptér a zkusí zapnout pasivní odchyt. Příznaky zahrnují NFC V, NFC A, přeskočení NDEF a vypnutí systémového zvuku. Callback nepřipojuje technologii, nečte data a nevyhodnocuje UID. V debug režimu zapisuje pouze obecný redigovaný marker. Starší komentář o logování UID nelze použít místo skutečného těla callbacku.

`onPause` se pokusí reader mode vypnout a pohltí `Exception`. Laboratorní skeny používají vlastní reader callbacky a po skončení zpravidla obnovují pasivní odchyt. Plugin pera má zvláštní [rozdíl mezi běžným stop a cleanup](novopen-android-plugin.md): obnova po běžném uvolnění se nepřenáší automaticky na zánik aktivity.

`onDestroy` se pokusí odpovědět čekající HC žádosti, pending vymaže, zavolá cleanup pluginu pera, zahodí jeho odkaz a pokračuje nadřazeným životním cyklem. Potlačená výjimka není potvrzení, že příslušná systémová operace skutečně doběhla. Pořadí je popsáno podle kódu; závody callbacků a skutečné chování po rotaci nebo ukončení telefonu vyžadují samostatný nativní průchod.

## Hranice tohoto popisu

Vývojová obrazovka je dosažitelná pouze při `kDebugMode`; nativní handlery se ovšem ve zdroji registrují bez stejné podmínky. Dosažitelnost obrazovky, registrace handleru a obsah konkrétního vydaného APK jsou tři oddělená tvrzení. [Vývojový návod](../vyvoj/laboratorni-nfc.md) popisuje ověřené popisky a větve, nikoli dokončenou telefonní akceptaci.

Jednotlivé funkce, chyby, vedlejší účinky a časové vazby najdete ve [funkční referenci](../reference/android/main-activity.md). Pomocné výpočty, které byly skutečně vykonány, mají vlastní [tabulku 87 kontrol](../reference/android/main-kontroly.md); tento počet neobsahuje systémové dialogy ani fyzické přiložení senzoru.
