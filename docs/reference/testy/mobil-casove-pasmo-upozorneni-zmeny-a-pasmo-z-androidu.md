# Testy mobilu: upozornění na změnu časového pásma a pásmo z Androidu

[Reference](../README.md) · [Synchronizace časového pásma](../mobile/synchronizace-casoveho-pasma.md) · [Testy pásma po návratu do popředí](mobil-start-aplikace-tep-po-dokonceni-pruvodce-a-casove-pasmo-po-navratu.md)

Tři testové moduly hlídají práci s časovým pásmem telefonu. Od 31. 10. 2026 aplikace upozorní na změnu pásma dialogem s původním a novým pásmem, posunem hodin a připomínkou, že poměry jako ICR a ISF může po přesunu potřebovat upravit člověk sám; aplikace žádný poměr nemění a do profilu posílá jen jméno pásma. Týž den přibylo skutečné jméno pásma z Androidu místo odhadu podle posunu a kontrola změny pásma za běhu aplikace. Modul z 3. 11. 2026 hlídá, že kontrola pásma nepřepne místní pásmo knihovny `timezone` na UTC. Služba se testuje s náhradními callbacky (detekce pásma, aktualizace profilu, hodiny) a náhradními `SharedPreferences`; skutečný server ani zařízení se nepoužívají.

Stránka popisuje 35 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart`

Soubor má 303 řádků (SHA-256 obsahu v LF `ea98810295ede41f1ac837e2d30a8ccf61b6e42bef9e3b5e7cbda588c73be057`). Přidal ho commit `7542ac8a3` (31. 10. 2026). Vznikl spolu s upozorněním na změnu pásma v aplikaci. Konstanty `praha` a `newYork` jsou jména pásem IANA. Definic: 20. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `7542ac8a3` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-c23edbb7cf802066"></a>
### `_Svet`

**ID:** `SYMBOL-c23edbb7cf802066` · **Druh:** třída · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:40–57`

```dart
class _Svet {
```

**Účel:** Náhradní okolí služby synchronizace pásma: pásmo telefonu, výpadek sítě, hodiny a záznam odeslaných polí.

**Vstupy:** Pole `zona` (výchozí Praha), `sitPada`, `ted` (2. 11. 2026 12:00 UTC), `odeslano`.

**Výstup:** Třída s továrnou `sluzba`.

**Postup:** Viz `sluzba`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy skupiny upozornění a test odesílaných polí.

**Čas a souběh:** Proměnný stav po dobu testu.

<a id="symbol-97a919b796e5e7be"></a>
### `_Svet.sluzba`

**ID:** `SYMBOL-97a919b796e5e7be` · **Druh:** metoda · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:46–56`

```dart
TimezoneSyncService sluzba() => TimezoneSyncService(detect: () => zona, updateProfile: (fields) async {
```

**Účel:** Vytvoří `TimezoneSyncService` napojenou na náhradní okolí.

**Vstupy:** Žádné (čte pole objektu).

**Výstup:** `TimezoneSyncService`.

**Postup:** Detekce pásma vrací `zona`; aktualizace profilu při `sitPada` vyhodí `SocketException`, jinak si pole uloží do `odeslano` a vrátí `timezone`; přihlášení je vždy `true`; hodiny vrací `ted`; interval kontroly při návratu je nula (bez brzdy).

**Vedlejší účinky:** Při volání služby zápis do `odeslano`.

**Chyby a meze:** Při `sitPada` aktualizace profilu selže výjimkou.

**Volající a návaznosti:** Testy.

**Čas a souběh:** Synchronní vytvoření; callbacky asynchronní.

<a id="symbol-f233330279dfb00a"></a>
### `_prefs`

**ID:** `SYMBOL-f233330279dfb00a` · **Druh:** funkce · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:59–65`

```dart
Future<SharedPreferences> _prefs(String? potvrzeno) async {
```

**Účel:** Připraví náhradní `SharedPreferences` s potvrzeným pásmem.

**Vstupy:** `potvrzeno` (`String?`).

**Výstup:** `Future<SharedPreferences>`.

**Postup:** Nastaví počáteční hodnoty (prázdné, nebo `kProfileTimezoneSyncedKey` = zadané pásmo), zruší statickou instanci a vrátí novou.

**Vedlejší účinky:** Mění globální náhradní úložiště.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy.

**Čas a souběh:** Asynchronní.

<a id="symbol-0832c6a124d7ef4a"></a>
### `main`

**ID:** `SYMBOL-0832c6a124d7ef4a` · **Druh:** funkce · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:67–303`

```dart
void main() {
```

**Účel:** Registrační kořen testů upozornění na změnu časového pásma z 31. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny a 2 testy; celkem 13 případů.

**Postup:** Inicializuje vazbu Flutteru a `setUp` před každým testem vynuluje `TimezoneSyncService.cekajiciZmena`. Zaregistruje skupinu upozornění, skupinu posunu hodin, test odesílaných polí, skupinu dialogu a textovou kontrolu napojení. Úvodní komentář uvádí, že po změně pásma může tělo reagovat jinak a poměry musí upravit člověk sám; aplikace je nemění.

**Vedlejší účinky:** Registrace; `setUp` mění statický `ValueNotifier`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-113deedeabacd933"></a>
### `main.@group:1`

**ID:** `SYMBOL-113deedeabacd933` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:72–172`

```dart
group('upozornění na změnu pásma', () {
```

**Účel:** Skupina „upozornění na změnu pásma“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest asynchronních testů služby.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c30d37c3bdb12c70"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-c30d37c3bdb12c70` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:73–93`

```dart
test('1. Praha → New York ⇒ čekající upozornění s posunem -6 h', () async {
```

**Účel:** Hlídá čekající upozornění po přesunu z Prahy do New Yorku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Potvrzené pásmo je Praha; po změně pásma a o 9 hodin později vrátí `syncOnResume` výsledek `sent`. `cekajiciZmena` nese původní a nové pásmo a posun −360 minut (2. 11.: středoevropský zimní čas proti východoamerickému). Obě pásma jsou uložená pod klíči čekající změny a nová instance služby je po „restartu“ načte přes `nactiCekajiciZmenu`.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bc461108fecd14da"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-bc461108fecd14da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:95–101`

```dart
test('2a. beze změny pásma ⇒ ⛔ žádné upozornění', () async {
```

**Účel:** Hlídá, že beze změny pásma žádné upozornění nevznikne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `syncOnResume` vrátí `unchanged` a `cekajiciZmena` zůstane `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cb4b13cd0310f56f"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-cb4b13cd0310f56f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:103–110`

```dart
test('2b. úplně první sync (nic potvrzeného) ⛔ není změna', () async {
```

**Účel:** Hlídá, že úplně první synchronizace není změna.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez potvrzeného pásma a s pásmem New York vrátí `syncAtStartup` výsledek `sent`, ale upozornění ani uložené nové pásmo nevznikne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1577f851f8bd2843"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-1577f851f8bd2843` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:112–142`

```dart
test('3. „Rozumím" ⇒ zmizí a stejná změna se ⛔ neukáže znovu', () async {
```

**Účel:** Hlídá potvrzení „Rozumím“ a opakované cesty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Při výpadku sítě vrátí `syncOnResume` `failed`, ale upozornění na New York vznikne hned (tělo se posunulo i bez sítě). `potvrdUpozorneni` ho smaže, odstraní čekající klíč a uloží potvrzené pásmo. Další návrat bez potvrzení serverem upozornění znovu neukáže. Po obnovení sítě se New York odešle; po návratu do Prahy o týden později vznikne nové upozornění z New Yorku do Prahy.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4524131e881fea10"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-4524131e881fea10` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:144–158`

```dart
test('4. návrat do pásma serveru před potvrzením ⇒ upozornění pryč', () async {
```

**Účel:** Hlídá zrušení upozornění po návratu do pásma serveru před potvrzením.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Při výpadku sítě vznikne upozornění na New York; po návratu pásma na Prahu vrátí `syncOnResume` `unchanged`, upozornění zmizí a čekající klíč je smazaný.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-600466e9dffa6c76"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-600466e9dffa6c76` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:160–171`

```dart
test('5. změna času (DST) se zmrazeným now ⛔ NENÍ změna pásma', () async {
```

**Účel:** Hlídá, že přechod mezi letním a zimním časem není změna pásma.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se zmrazenými hodinami 25. 10. 2026 před a po posunu hodin zpět a 28. 3. 2027 po posunu vpřed vrací `syncOnResume` vždy `unchanged` a upozornění nevznikne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e585bd7a1b35c66c"></a>
### `main.@group:2`

**ID:** `SYMBOL-e585bd7a1b35c66c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:174–200`

```dart
group('posun hodin', () {
```

**Účel:** Skupina „posun hodin“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje test posunu kolem změn času a test formátu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ee04ebf844c94959"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-ee04ebf844c94959` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:175–192`

```dart
test('6. Praha → NY kolem změn času (jiné dny v Evropě a v USA)', () {
```

**Účel:** Hlídá výpočet posunu mezi pásmy v různých dnech kolem změn času.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `posunPasemMinut` Praha → New York dává −360 minut 24. 10. a 2. 11. 2026, ale −300 minut 26. 10. 2026 a 20. 3. 2027, kdy jedno pásmo už čas změnilo a druhé ještě ne; opačný směr 29. 3. 2027 dává +360. Neznámé pásmo `Mars/Olympus` vrátí `null` místo vymyšleného čísla.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6e2e5a2b65dad96c"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-6e2e5a2b65dad96c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:194–199`

```dart
test('formát posunu', () {
```

**Účel:** Hlídá formát posunu pro text.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `formatujPosunPasma` dává „-6 h“, „+6 h“, „+5:30 h“ a „0 h“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-888056f2f2740bc4"></a>
### `main.@test:1`

**ID:** `SYMBOL-888056f2f2740bc4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:202–218`

```dart
test('7. ⛔ appka nemění žádný poměr: do profilu jde jen timezone', () async {
```

**Účel:** Hlídá, že aplikace do profilu posílá jen pásmo a nemění žádný poměr.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po změně pásma a potvrzení mají všechna odeslaná pole jediný klíč `timezone`. Zdroj `lib/core/services/timezone_sync_service.dart` neobsahuje `icr`, `isf_manual`, `'isf'` ani `carb_ratio`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-396302055a75a2f3"></a>
### `main.@group:3`

**ID:** `SYMBOL-396302055a75a2f3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:220–293`

```dart
group('8. dialog', () {
```

**Účel:** Skupina „dialog“ upozornění na změnu pásma.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Definuje lokální funkci `pust`, která vykreslí aplikaci v daném jazyce s tlačítkem „otevřít“; to zavolá `ukazUpozorneniNaZmenuPasma` se syntetickou změnou z Prahy do New Yorku a posunem −360 minut. Zaregistruje dva widgetové testy a test překladů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-314006e5c0d581ef"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-314006e5c0d581ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:247–270`

```dart
testWidgets('cs: odkud, kam, posun, ICR / ISF a „Rozumím" potvrdí', (tester) async {
```

**Účel:** Hlídá český obsah dialogu a potvrzení tlačítkem.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog s klíčem `tzZmenaDialog` obsahuje titulek „Změnilo se časové pásmo“, text s novým a dřívějším pásmem, „Posun hodin: -6 h“, zmínku „ICR, ISF“ a větu „Aplikace žádné poměry sama nemění“. Klepnutí na `tzZmenaRozumim` zavolá potvrzení právě jednou a dialog zavře.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-976bb7e31a64388b"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-976bb7e31a64388b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:272–280`

```dart
testWidgets('Zpět (zavření mimo tlačítko) ⛔ nepotvrdí', (tester) async {
```

**Účel:** Hlídá, že zavření dialogu tlačítkem Zpět upozornění nepotvrdí.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog zavře `Navigator.pop`; potvrzení se nezavolá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-ac94e08a67c0f36b"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-ac94e08a67c0f36b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:282–292`

```dart
test('en / sk: stejné sdělení o ICR / ISF', () {
```

**Účel:** Hlídá stejné sdělení v češtině, angličtině a slovenštině.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `cs`, `en` a `sk` text `tzZmenaPomery` obsahuje „ICR, ISF“, `tzZmenaPasma` nové pásmo, `tzZmenaPosun` posun a titulek, tlačítko i text o denních úsecích nejsou prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0cba29b9eadd14e0"></a>
### `main.@test:2`

**ID:** `SYMBOL-0cba29b9eadd14e0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run4_tz_upozorneni_2026_10_31_test.dart:295–302`

```dart
test('9. MainScaffold dialog napojuje (start i návrat do popředí)', () {
```

**Účel:** Hlídá napojení dialogu v `MainScaffold`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `lib/presentation/widgets/main_scaffold.dart` obsahuje posluchače `cekajiciZmena`, `nactiCekajiciZmenu()`, `ukazUpozorneniNaZmenuPasma(` a `potvrdUpozorneni` (při startu i po návratu do popředí).

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart`

Soubor má 138 řádků (SHA-256 obsahu v LF `61f93ad0658101b9182f6ebbe414271ac44cb77c8030a562438d7a0ae76c537c`). Přidal ho commit `1d4fc0e26` (31. 10. 2026). Vznikl spolu s pásmem hlášeným Androidem (`NativniPasmo`, `nactiNativni`, `posledniNativniPasmo`). Definic: 10. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `1d4fc0e26` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-79ca20bd2c6266c1"></a>
### `_offsetMinut`

**ID:** `SYMBOL-79ca20bd2c6266c1` · **Druh:** funkce · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:26–31`

```dart
int _offsetMinut(String zona, DateTime utc) {
```

**Účel:** Spočítá posun pásma od UTC v minutách k danému okamžiku.

**Vstupy:** `zona` (IANA), `utc` (`DateTime`).

**Výstup:** `int`.

**Postup:** Inicializuje databázi pásem a vrátí `timeZoneOffset` okamžiku v daném pásmu.

**Vedlejší účinky:** Přenačte databázi pásem knihovny `timezone`.

**Chyby a meze:** Neznámé pásmo vyhodí výjimku.

**Volající a návaznosti:** Test New Yorku.

**Čas a souběh:** Synchronní.

<a id="symbol-f09f337b768d0315"></a>
### `main`

**ID:** `SYMBOL-f09f337b768d0315` · **Druh:** funkce · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:33–138`

```dart
void main() {
```

**Účel:** Registrační kořen testů pásma telefonu z Androidu z 31. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 6 případů.

**Postup:** Inicializuje vazbu Flutteru; `tearDown` po každém testu vynuluje `posledniNativniPasmo`. Zaregistruje skupinu skutečného města z Androidu a skupinu změny pásma za běhu. Komentář uvádí, že se nemění žádný poměr, jen jméno pásma v profilu.

**Vedlejší účinky:** Registrace; `tearDown` mění globální proměnnou.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-47bf34a788d3afc3"></a>
### `main.@group:1`

**ID:** `SYMBOL-47bf34a788d3afc3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:37–73`

```dart
group('TZ-N5 — skutečné město z Androidu', () {
```

**Účel:** Skupina „skutečné město z Androidu“: `detectIanaTimeZone` s pásmem hlášeným systémem.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy. Úvodní komentář uvádí, že dřívější otisk posunu vracel první pásmo se stejnými pravidly, takže telefon v New Yorku hlásil jiné město.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5c5fa3f76c82a9a7"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5c5fa3f76c82a9a7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:38–49`

```dart
test('new_york_neni_detroit_2026_10_31', () {
```

**Účel:** Hlídá, že platné pásmo z Androidu se použije.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S nativním pásmem `America/New_York` a jeho skutečným posunem vrátí `detectIanaTimeZone(setLocal: false)` právě `America/New_York`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b9e194bf6c6d2953"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-b9e194bf6c6d2953` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:51–60`

```dart
test('nesmyslne_id_z_androidu_se_ignoruje_2026_10_31', () {
```

**Účel:** Hlídá, že nesmyslné id z Androidu se ignoruje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S nativním pásmem `Mars/Olympus` je výsledek stejný jako bez nativního pásma (otisk podle posunu jako dřív).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-67ecf986adf9054f"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-67ecf986adf9054f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:62–72`

```dart
test('id_ktere_nesedi_s_posunem_se_nepouzije_2026_10_31', () {
```

**Účel:** Hlídá, že id, které nesedí s posunem, se nepoužije.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S nativním pásmem `Asia/Tokyo` a posunem −123 minut je výsledek stejný jako bez nativního pásma; kontrola platí, jen když počítač testu sám není v Tokiu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d2e7ec1765dc202a"></a>
### `main.@group:2`

**ID:** `SYMBOL-d2e7ec1765dc202a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:75–137`

```dart
group('TZ-N6 — změna pásma za běhu', () {
```

**Účel:** Skupina „změna pásma za běhu“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy. Úvodní komentář uvádí, že běžící aplikace dřív změnu pásma nezaznamenala (Dart drží pásmo procesu a návrat brzdí 5 minut).

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7321115baabb4871"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-7321115baabb4871` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:76–106`

```dart
test('zmena_id_z_androidu_obejde_brzdu_navratu_2026_10_31', () async {
```

**Účel:** Hlídá, že změna id z Androidu obejde brzdu kontroly při návratu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S potvrzenou Prahou a stojícími hodinami vrátí první `syncOnResume` `unchanged`. Po změně nativního pásma na New York druhý návrat ihned není `throttled`, odešle se právě `America/New_York` a vznikne čekající upozornění na New York. Na konci test upozornění vynuluje.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`; mění statický `ValueNotifier`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-17950d3904f62e52"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-17950d3904f62e52` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:108–122`

```dart
test('bez_zmeny_brzda_plati_dal_2026_10_31', () async {
```

**Účel:** Hlídá, že beze změny id brzda platí dál.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dva návraty těsně po sobě se stejným nativním pásmem: druhý vrátí `throttled`.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dfe5d43fb18a641e"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-dfe5d43fb18a641e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_tz_n5_n6_pasmo_z_androidu_2026_10_31_test.dart:124–136`

```dart
test('dart_ve_starem_pasmu_rekne_restart_2026_10_31', () {
```

**Účel:** Hlídá rozpoznání, že hodiny Dartu běží ve starém pásmu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když `posledniNativniPasmo` hlásí posun o 300 minut jiný než `DateTime.now()`, vrátí `hodinyAplikaceVeStaremPasmu` `true` (dialog pak poradí restart); při stejném posunu `false`.

**Vedlejší účinky:** Mění globální `posledniNativniPasmo` (vrací `tearDown`).

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart`

Soubor má 49 řádků (SHA-256 obsahu v LF `45857b410735bdb6725d76be64631b0588a1667427f9d363460d403730444b5f`). Přidal ho commit `5b19dbe70` (3. 11. 2026). Vznikl spolu s funkcí `zajistiDatabaziPasem`, která databázi pásem načte jen jednou. Definic: 5. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-a083006c730d9b01"></a>
### `main`

**ID:** `SYMBOL-a083006c730d9b01` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart:18–49`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že kontrola pásma neresetuje místní pásmo knihovny `timezone` (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zvolí pevný okamžik 3. 11. 2026 12:00 UTC. `setUp` načte databázi pásem a nastaví `tz.local` na `Europe/Prague`. Zaregistruje čtyři testy. Úvodní komentář vysvětluje, že každé volání `initializeTimeZones()` databázi přenačte a nastaví `tz.local` na UTC; oprava načítá databázi jen jednou přes `zajistiDatabaziPasem`.

**Vedlejší účinky:** Registrace; `setUp` mění globální stav knihovny `timezone`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9dd3b4bd3b715c37"></a>
### `main.@test:1`

**ID:** `SYMBOL-9dd3b4bd3b715c37` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart:26–29`

```dart
test('posun_pasem_nemeni_tz_local_2026_11_03', () {
```

**Účel:** Hlídá `posunPasemMinut`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Posun z Prahy do Tokia je +480 minut a `tz.local` zůstane `Europe/Prague`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b9722fdebba0ce43"></a>
### `main.@test:2`

**ID:** `SYMBOL-b9722fdebba0ce43` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart:31–37`

```dart
test('stejny_posun_nemeni_tz_local_2026_11_03', () {
```

**Účel:** Hlídá `pasmaSeStejnymPosunem`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Praha a Bratislava mají stejný posun a `tz.local` zůstane `Europe/Prague`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-71eff2b26602acf4"></a>
### `main.@test:3`

**ID:** `SYMBOL-71eff2b26602acf4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart:39–42`

```dart
test('detekce_bez_setlocal_nemeni_tz_local_2026_11_03', () {
```

**Účel:** Hlídá `detectIanaTimeZone` bez nastavení místního pásma.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `detectIanaTimeZone(setLocal: false)` zůstane `tz.local` `Europe/Prague`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-45b4b4a41bc2538e"></a>
### `main.@test:4`

**ID:** `SYMBOL-45b4b4a41bc2538e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/tz_local_se_neresetuje_2026_11_03_test.dart:44–48`

```dart
test('zajisti_databazi_nacte_jen_kdyz_chybi_2026_11_03', () {
```

**Účel:** Hlídá `zajistiDatabaziPasem`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po volání je databáze pásem neprázdná a `tz.local` zůstane `Europe/Prague`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
