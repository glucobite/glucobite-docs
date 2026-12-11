# Reference úklidu osobního nastavení při změně účtu

**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Úklid účtu](../../technika/uklid-uctu.md) · [Přihlášení](../../technika/prihlaseni-mobilu.md)

**RUN5-NAL N3 (31. 10. 2026):** v současném kódu repozitáře (`1d4fc0e2`, soubor SHA-256 `db13ae4de48f9786879774203e0c1f4281c67da51ed8b1391dd6c0d009757897`) maže úklid také místní evidenci senzorů a jejího vlastníka. Vydané APK 1.41.0+55 tuto změnu neobsahuje; commit `1d4fc0e2` je předkem vydaného APK 1.42.0+56 (u majitele nainstalovaného 1. 11. 2026) i APK 1.46.2+62, nainstalované u majitele 17. 11. 2026 ([evidence vydání](../../zmeny/vydani.md#run5-nenasazeno)). [Pojistka čtení senzorů](../../technika/senzorove-relace-sluzba.md#prepnuti-uctu-n3).

Vlastník: mobil / účet. Celých 12 definic přezkoumáno k 20. říjnu. Nové položky osobních preferencí doplňují současné potvrzení odmítnutí a dvojí zápis dávky. Deset nových kontrol vykonalo celé původní tělo s RAM závislostmi; historie dřívějších kontrol je zachována odděleně.

## Modul `mobile/lib/core/services/account_switch_cleanup.dart`

<a id="symbol-327889e982dbf565"></a>
### `AccountSwitchCleanup`

**ID:** `SYMBOL-327889e982dbf565` · **Zdroj:** `mobile/lib/core/services/account_switch_cleanup.dart:37–753`

```dart
abstract final class AccountSwitchCleanup
```

**Účel:** Vymezuje úklid osobních údajů telefonu při změně účtu.

**Vstupy:** Osobní preference, prefixy, trezor, notifikační brána a dočasný adresář dle konkrétních metod.

**Výstup:** Postupný úklid bez souhrnného výsledku.

**Postup:** Seznam osobních preferencí má na HEAD `c11ab06b7` 59 položek (i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; ve vydaném APK 1.41.0+55 54); `PrefKeys.dexcomOdmitnutoAt`, `PrefKeys.dexcomOdmitnutoPocet` a `SensorSessionService.unsentKey` přibyly po N3, který přidal `sensor_sessions_v1` a `sensor_sessions_owner_user_id`. Senzorové tombstony `sensor_sessions_tombstones_v1_<id>` záměrně nemaže. Sedm prefixů, deset markerů obnovy a ve starším podkladu deset položek zařízení; osobní trezor má 54 položek včetně donation_revocation_code. **Deklarativní doplnění z 5. listopadu 2026:** V novější revizi přibyl do seznamu `prefsZarizeni` odkaz na `PrefKeys.appVzhledRezim`. Jde o doložené členství v deklarovaném seznamu; seznam má na HEAD 11 položek; kontrola nedokládá nový účinek mazání nebo zachování nastavení při přepnutí účtu.

**Vedlejší účinky:** Vybrané preference, trezor, cache, připomínky, rozložení a exporty. Třída nemá databázovou transakci.

**Chyby a meze:** Seznam zařízení je klasifikace, nikoli aktivní filtr; neznámé klíče mohou zůstat. Chyby trezoru se zachycují po jednotlivých klíčích.

**Volající a návaznosti:** Přechod přihlášení a účtu; sdílení F9 používá pouze smazExporty.

**Čas a souběh:** Nemá zámek proti pozdnímu zápisu F9. Staré RAM důkazy zůstávají u původních SHA; nejde o nový běh.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

<a id="symbol-05312519c4234d7e"></a>
### `AccountSwitchCleanup.smazOsobniNastaveni`

**ID:** `SYMBOL-05312519c4234d7e` · **Zdroj:** `mobile/lib/core/services/account_switch_cleanup.dart:404–541`

```dart
static Future<void> smazOsobniNastaveni({
    FlutterSecureStorage? trezor,
    SharedPreferences? prefsInstance,
    NotificationGateway? brana,
    Directory? tempAdresar,
  })
```

**Účel:** Postupně uklidí osobní nastavení s volitelnými závislostmi.

**Vstupy:** Nepovinné trezor, prefsInstance, brana a tempAdresar.

**Výstup:** `Future<void>`.

**Postup:** Přečte ID per, zruší připomínky, resetuje IOB/TTL, osobní preference a prefixy, zapíše značku účtu, po klíčích maže trezor a pak uklidí rozložení a exporty. Seznam nově zahrnuje odvolací kód. Tělo metody se v N3 nezměnilo; rozšířený seznam ale v současném kódu repozitáře smaže i místní evidenci senzorů účtu A a jejího vlastníka. Relace, které telefon nestihl odeslat, nemají serverovou kopii.

**Vedlejší účinky:** Místní preference a služby; přidání klíče F9 nevolá serverové odvolání.

**Chyby a meze:** Preference mají společný catch, první výjimka může přeskočit zbytek. Trezor má catch po klíčích a může kód ponechat. Konečný log není souhrnem bezchybnosti.

**Volající a návaznosti:** Úklid autentizačního přechodu; sdílení daru tuto celou metodu nevolá.

**Čas a souběh:** Není transakce; nová serverová relace může být zapsána dříve. Původní RAM kontroly nebyly zopakovány.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

<a id="symbol-c057c2ec804a5684"></a>
### `AccountSwitchCleanup.adresarExportu`

**ID:** `SYMBOL-c057c2ec804a5684` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:609–615`

```dart
static Future<Directory> adresarExportu({Directory? tempAdresar})
```

Vrátí objekt adresáře \<temp>/exports podle předaného tempAdresar nebo systémového getTemporaryDirectory.

**Vstupy, výsledek, účinky a meze:** Adresář nevytváří a nekontroluje jeho existenci. Systémové hledání může vyhodit; veřejný úklid tuto chybu zachytí. Cesta je závislá na platformním oddělovači.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-5a5f1345a2947495"></a>
### `AccountSwitchCleanup.smazExporty`

**ID:** `SYMBOL-5a5f1345a2947495` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:617–655`

```dart
static Future<int> smazExporty({
    Directory? tempAdresar,
    Duration? starsiNez,
    DateTime? ted,
  })
```

Odstraní přímé soubory z určeného adresáře exportů a vrátí počet úspěšných smazání.

**Vstupy, výsledek, účinky a meze:** Bez stáří zkusí všechny přímé File; s Duration starsiNez jen lastModified striktně před ted−starsiNez. Rovnost zůstane. Složky a Link přeskakuje, nerekurzuje a rodič nemaže. Dílčí chyba pokračuje, chyba enumerace ukončí s dosaženým počtem; chybějící adresář vrací 0. Jde o úklid dočasných exportů, ne odvolání sdílených kopií.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-a69ece0ad381703b"></a>
### `AccountSwitchCleanup.idPripominekPer`

**ID:** `SYMBOL-a69ece0ad381703b` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:657–694`

```dart
static List<int> idPripominekPer(String? penConfigsJson)
```

Z JSON seznamu konfigurací per odvodí ID upozornění na náplň a jehlu.

**Vstupy, výsledek, účinky a meze:** Nemapové položky a prázdné penId přeskočí; opakované vypočtené ID deduplikuje v pořadí prvního výskytu. Použije celý PenConfig.fromJson, takže chyba typu i jiného pole pozdějšího pera zahodí všechna dosud získaná ID a vrátí prázdný seznam. ID jsou 4000/5000 plus stejný zbytek hashCode modulo 1000; různá pera mohou sdílet ID.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-626924d4d50c678a"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu`

**ID:** `SYMBOL-626924d4d50c678a` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:696–752`

```dart
static Future<void> _zrusPripominkyUctu(
    NotificationGateway brana, {
    List<int> idPer = const <int>[],
  })
```

Postupně požádá o zrušení dávkové série, fronty tlaku/lékaře, pizzy, per a senzoru.

**Vstupy, výsledek, účinky a meze:** Nejprve disarmAll s globální instancí prefs, pak explicitně 4500 a 7001–7007; předaný prefsInstance hlavního úklidu se do této první větve nepřenáší. Fronta 42/50/51 a idPer využije bránu; pizza a SensorReminderService mají vlastní službu. Není cancelAll všech oznámení ani doklad zrušení CGM alarmů.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-d753afbeb8b731c6"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.bezpecne`

**ID:** `SYMBOL-d753afbeb8b731c6` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:700–706`

```dart
Future<void> bezpecne(String co, Future<void> Function() krok)
```

Spustí jeden asynchronní rušicí krok a zachytí jeho chybu.

**Vstupy, výsledek, účinky a meze:** Text co použije jen v logu. Volajícímu nevrátí informaci o úspěchu; účelem je neblokovat další rušení.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-43bd0d355e951ac3"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.@bezpecne:1`

**ID:** `SYMBOL-43bd0d355e951ac3` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:708–711`

```dart
()
```

Před smazáním nastavení načte globální SharedPreferences a požádá o odpojení dávkové série.

**Vstupy, výsledek, účinky a meze:** Deleguje InsulinDoseReminderService.disarmAll a předává bránu. Při chybě další explicitní rušení ID stále pokračuje.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-8f9178159496a346"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.@bezpecne:2`

**ID:** `SYMBOL-8f9178159496a346` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:718–718`

```dart
()
```

Zruší právě iterované pevné ID dávkové připomínky přes bránu.

**Vstupy, výsledek, účinky a meze:** Zahrnuje 4500 a 7001 až 7007 jako pojistku i při chybějících značkách série; každé ID má samostatný catch.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-7f743062ed49add9"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.@bezpecne:3`

**ID:** `SYMBOL-7f743062ed49add9` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:728–728`

```dart
()
```

Předá ID 42,50 nebo 51 ke zrušení přes ScheduledNotificationQueue.

**Vstupy, výsledek, účinky a meze:** Použije stejnou explicitně dodanou bránu; odstranění položky fronty a systémového plánu vlastní navazující služba, zde jsou ověřené argumenty.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-12523f749d3e3f9e"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.@bezpecne:4`

**ID:** `SYMBOL-12523f749d3e3f9e` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:740–740`

```dart
()
```

Předá jedno odvozené ID náplně či jehly do rušicí fronty.

**Vstupy, výsledek, účinky a meze:** Jde o ID získané před vymazáním konfigurací per. Prázdný seznam při chybě parseru znamená, že se tato větev pro pera neprovede.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).

<a id="symbol-2394007822682b5e"></a>
### `AccountSwitchCleanup._zrusPripominkyUctu.@bezpecne:5`

**ID:** `SYMBOL-2394007822682b5e` · **Umístění:** `mobile/lib/core/services/account_switch_cleanup.dart:750–750`

```dart
()
```

Po ostatních skupinách požádá SensorReminderService.cancelAll o zrušení jeho připomínek.

**Vstupy, výsledek, účinky a meze:** Vytváří službu s výchozími závislostmi; nedostává bránu z hlavního parametru. Test používá náhradu celé služby a skutečná oznámení neruší.

**Souvislosti:** [Fáze úklidu, zachovaná data a chyby](../../technika/uklid-uctu.md), [dvojí zápis dávky](../../technika/dvoji-zapis-davky.md), [odmítnutá glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md).
