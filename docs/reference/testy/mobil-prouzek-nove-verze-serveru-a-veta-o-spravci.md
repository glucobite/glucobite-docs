# Testy mobilu: proužek nové verze serveru a aplikace a věta o správci serveru

[Reference](../README.md) · [Porovnání verzí a aktualizační brána](../mobile/verze-a-aktualizace.md) · [Kořen aplikace a aktualizační obrazovky](../mobile/aktualizace-obrazovky.md) · [Oznámení nové verze](mobil-atrapa-nastaveni-preklepy-a-vykani-lokalizaci-moje-data-a-nova-verze.md)

Čtyři testové moduly hlídají oznámení nové verze. Proužek „Je k dispozici verze …“ nad `Navigator` se od 27. 10. 2026 vykreslí bez výjimky i bez `Overlay` a jde zavřít. Od 10. 11. 2026 stejný proužek ohlašuje i nové vydání serveru: aplikace se ptá jen vlastního serveru, odkaz na poznámky převezme jen z GitHubu, proužek je pod obsahem a nic neblokuje a vidí ho všichni přihlášení uživatelé domácnosti. Modul z 3. 11. 2026 hlídá větu „Zeptejte se správce svého serveru na nové APK“ a to, že v lokalizacích není jméno majitele.

Stránka popisuje 23 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/nova_verze_prouzek_nad_navigatorem_2026_10_27_test.dart`

Soubor má 75 řádků (SHA-256 obsahu v LF `34c0f1f9df56510fb732f385205a5845227219a85c6b5a5ef8e19278c21917a3`). Přidal ho commit `823f42583` (27. 10. 2026). Vznikl spolu s odstraněním `tooltip` z tlačítka zavření proužku. Definic: 2. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `823f42583` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2e261f6e798b055b"></a>
### `main`

**ID:** `SYMBOL-2e261f6e798b055b` · **Druh:** funkce · **Zdroj:** `mobile/test/nova_verze_prouzek_nad_navigatorem_2026_10_27_test.dart:25–75`

```dart
void main() {
```

**Účel:** Registrační kořen testu proužku nové verze aplikace nad `Navigator` (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 2 případy.

**Postup:** Vezme `AppVersionGate.instance`; `setUp` vyprázdní náhradní `SharedPreferences`, `tearDown` vynuluje `updateOffer`. Lokální funkce `appJakoVProdukci` vloží proužek jako v aplikaci do `builder` nad `Navigator`, kde není `Overlay`. Pro nabídku bez odkazu a s odkazem zaregistruje widgetový test. Úvodní komentář uvádí, že tlačítko zavření mělo `tooltip` a bez `Overlay` vyhodilo „No Overlay widget found“; starší testy dávaly proužek pod `Navigator`, a chybu proto neviděly.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění náhradní úložiště a stav brány.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7f6312ae9a7b6087"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-7f6312ae9a7b6087` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/nova_verze_prouzek_nad_navigatorem_2026_10_27_test.dart:53–73`

```dart
testWidgets('proužek nad Navigatorem se vykreslí bez chyby a jde zavřít ' '(odkaz: ${nabidka.hasDownloadUrl}) _2026_10_27', (tester) async {
```

**Účel:** Hlídá, že proužek nad `Navigator` se vykreslí bez výjimky a jde zavřít.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastaví nabídku verze (bez odkazu ke stažení, nebo s odkazem na doméně `.invalid`), vykreslí aplikaci a dvakrát posune snímek. Bez výjimky je vidět proužek `newer_version_notice` i obsah a tlačítko má sémantický popis „Zavřít“ pro čtečku obrazovky. Po klepnutí na `newer_version_notice_dismiss` proužek zmizí bez výjimky a obsah zůstane. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart`

Soubor má 97 řádků (SHA-256 obsahu v LF `675c38df8b36a98fb8dcba28ff610d7af004551be23b14af67d7e1c70b697f86`). Přidal ho commit `3c63b15df` (3. 11. 2026) a naposledy ho změnil `5bc4eda02` (19. 11. 2026): ve veřejném klonu dva testy ověří opačný stav (sůl otisků chybí), nic se nepřeskakuje. Importuje sdíleného pomocníka otisků `test/_otisky_majitele.dart`; jméno majitele v testu zapsané není. Definic: 5. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `3c63b15df` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-fc445d5e3c778377"></a>
### `main`

**ID:** `SYMBOL-fc445d5e3c778377` · **Druh:** funkce · **Zdroj:** `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart:32–97`

```dart
void main() {
```

**Účel:** Registrační kořen testů věty o novější verzi bez jména majitele (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy: texty věty ve třech jazycích, nepřítomnost jména v lokalizacích, viditelný řádek a kontrolu pomocníka otisků. Pomocník `../_otisky_majitele.dart` porovnává otisky, takže jméno v testu zapsané není. Proměnná `_verejnyKlon` (od 19. 11. 2026) rozlišuje veřejný klon bez `docs/BACKLOG.md` a bez soukromého nástroje exportu; dva testy v něm ověří opačný stav, nic se nepřeskakuje.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d5484fc9fd95966b"></a>
### `main.@test:1`

**ID:** `SYMBOL-d5484fc9fd95966b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart:33–46`

```dart
test('b_veta_novejsi_verze_odkazuje_na_spravce_serveru_2026_11_03', () {
```

**Účel:** Hlídá znění `aboutNewerVersionAvailable` ve třech jazycích.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Česky „Je k dispozici novější verze. Zeptejte se správce svého serveru na nové APK.“, anglicky a slovensky obdobně s vykáním.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dd5fe7bf6d09c7a5"></a>
### `main.@test:2`

**ID:** `SYMBOL-dd5fe7bf6d09c7a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart:48–69`

```dart
test('b_jmeno_majitele_nikde_v_l10n_2026_11_03', () {
```

**Účel:** Hlídá, že jméno majitele není v žádném souboru lokalizací.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vezme soubory `.arb` a `.dart` ve složce `lib/l10n` (alespoň 7). V soukromém repozitáři musí být pomocník otisků v režimu `master` (sůl otisků); ve veřejném klonu soubor soli chybět musí a pomocník je v režimu `verejne`. V žádném souboru `najdi` nenajde otisk jména ani příjmení; důvod chyby uvádí jen popis nálezu.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou; v soukromém repozitáři bez soli otisků test selže na režimu. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9e45c0cd5938199c"></a>
### `main.@test:3`

**ID:** `SYMBOL-9e45c0cd5938199c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart:71–75`

```dart
test('b_viditelny_radek_dal_bez_jmena_2026_11_03', () {
```

**Účel:** Hlídá, že viditelný řádek v O aplikaci používá větu bez jména.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/widgets/newer_version_tile.dart` obsahuje `l10n.vsNovejsiVerzeSpravce`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-26b5935f927a163e"></a>
### `main.@test:4`

**ID:** `SYMBOL-26b5935f927a163e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/f0_b_novejsi_verze_spravce_serveru_2026_11_03_test.dart:77–96`

```dart
test('a_pomocnik_otisku_najde_podvrzenou_hodnotu_2026_11_03', () {
```

**Účel:** Hlídá, že pomocník otisků najde podvrženou hodnotu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve veřejném klonu ověří opak: bez soli pomocník vymyšlenou hodnotu na doméně `.example.test` neotiskne (`null`), v adrese nic nenajde a `kousky` dál rozloží tečkovaný řetězec na všechny souvislé části. V soukromém repozitáři z vymyšlené hodnoty vytvoří otisk; `najdi` ho najde v adrese s touto hodnotou a nenajde v jiné adrese. Shodu s pomocníkem v Pythonu hlídá backend.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart`

Soubor má 227 řádků (SHA-256 obsahu v LF `dded5e66298f4b30473949b24da66c2bad7730188a53007701dc1ebb2fa920e2`). Přidal ho commit `92d4024d7` (10. 11. 2026). Vznikl spolu s proužkem nového vydání serveru, který znovu používá `NewerVersionNotice`. Definic: 12. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `92d4024d7` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-3753ad8f3636aeea"></a>
### `main`

**ID:** `SYMBOL-3753ad8f3636aeea` · **Druh:** funkce · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:33–227`

```dart
void main() {
```

**Účel:** Registrační kořen testů proužku „vyšla nová verze serveru“ z 10. 11. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 14 případů.

**Postup:** Vezme `AppVersionGate.instance`; `setUp` vynuluje `serverRelease` a `updateOffer` a vyprázdní náhradní úložiště, `tearDown` oba stavy znovu vynuluje. Zaregistruje skupiny převzetí odpovědi, dotazu na server a proužku.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění stav brány a náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d63aa6b6c02a9ac6"></a>
### `main.@group:1`

**ID:** `SYMBOL-d63aa6b6c02a9ac6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:48–95`

```dart
group('applyServerUpdate', () {
```

**Účel:** Skupina `applyServerUpdate`: převzetí odpovědi serveru o novém vydání.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 9 případů.

**Postup:** Zaregistruje dva testy a v cyklu sedm testů „ticho“.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6bd3a9a02509b9e0"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-6bd3a9a02509b9e0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:49–67`

```dart
test('novější vydání ⇒ nabídka s odkazem na poznámky', () {
```

**Účel:** Hlídá nabídku s odkazem na poznámky k vydání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `newer_available: true`, značkou vydání a odkazem na stránku vydání na GitHubu nastaví `serverRelease` na `ServerReleaseOffer` se značkou a odkazem. `updateRequired` zůstane `null`: proužek aplikaci nikdy neblokuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-58fe2d6cd227165d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-58fe2d6cd227165d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:69–77`

```dart
test('cizí odkaz se nepřevezme', () {
```

**Účel:** Hlídá, že cizí odkaz se nepřevezme.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S odkazem na jinou doménu (`.example`) má nabídka značku vydání, ale odkaz `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6c5af7b8476e46be"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-6c5af7b8476e46be` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:88–93`

```dart
test('ticho pro $data', () {
```

**Účel:** Hlídá ticho u odpovědí, které nové vydání neohlašují.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Předem nastavená nabídka po `applyServerUpdate` zmizí pro `newer_available` `false` nebo `null`, prázdnou nebo nečíselnou značku, chybějící značku, vypnutou kontrolu (`enabled: false`) a stav `unavailable`. Registruje se v cyklu (7 případů).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-346be5057876db1d"></a>
### `main.@group:2`

**ID:** `SYMBOL-346be5057876db1d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:98–142`

```dart
group('checkServerRelease', () {
```

**Účel:** Skupina `checkServerRelease`: dotaz na vlastní server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9f31472915f74526"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-9f31472915f74526` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:99–122`

```dart
test('ptá se jen vlastního serveru na /api/v1/app/server-update', () async {
```

**Účel:** Hlídá, že se brána ptá jen vlastního serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `Dio` se syntetickou adresou na doméně `.example` a zachytávačem, který odpověď vrátí sám. Jediný požadavek jde na cestu `/api/v1/app/server-update` vlastního serveru a nabídka převezme značku vydání.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ffaf72b17ae4dd86"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ffaf72b17ae4dd86` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:124–135`

```dart
test('chyba serveru (starší server 404 / offline) ⇒ ticho', () async {
```

**Účel:** Hlídá ticho při chybě serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zachytávač požadavek odmítne (`DioExceptionType.unknown`, jako starší server nebo výpadek); `serverRelease` zůstane `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-136bcf699148b8fb"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-136bcf699148b8fb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:137–141`

```dart
test('⛔ appka sama na GitHub nechodí (zdroj brány)', () {
```

**Účel:** Hlídá, že aplikace sama nechodí na GitHub.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `lib/core/services/app_version_gate.dart` neobsahuje `api.github.com`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-94555d6dd5fce2d6"></a>
### `main.@group:3`

**ID:** `SYMBOL-94555d6dd5fce2d6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:145–226`

```dart
group('proužek', () {
```

**Účel:** Skupina „proužek“: znovu použitý `NewerVersionNotice` pro nové vydání serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Definuje hledání obsahu a proužku `server_release_notice` a lokální funkci `wrap`, která vykreslí `NewerVersionNotice` kolem obsahu s tlačítkem a volitelnou funkcí otevření odkazu. Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7ba921840fb79995"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-7ba921840fb79995` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:167–195`

```dart
testWidgets('nová verze ⇒ proužek pod obsahem, obsah dál vidět a klikatelný', (tester) async {
```

**Účel:** Hlídá polohu a chování proužku.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Proužek ukazuje značku vydání a zmínku o správci serveru a je pod obsahem (horní okraj proužku je níž než spodní okraj obsahu), takže obsah, například tlačítko alarmu, zůstává vidět a klikatelný. Nejde o dialog ani `MaterialBanner`. Klepnutí na poznámky otevře odkaz s hostitelem `github.com`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-5d8a10d1ef7c8b10"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-5d8a10d1ef7c8b10` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/p3_nova_verze_serveru_2026_11_10_test.dart:197–225`

```dart
testWidgets('zavřít ⇒ pro tu verzi natrvalo; další verze znovu', (tester) async {
```

**Účel:** Hlídá zavření proužku pro jednu verzi.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez odkazu chybí tlačítko poznámek. Po zavření proužek zmizí a pod `kServerReleaseDismissedKey` je uložená značka vydání. Po novém vykreslení se stejnou verzí proužek není; pro další vydání se ukáže znovu.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/run9c_server_update_vsichni_2026_11_10_test.dart`

Soubor má 48 řádků (SHA-256 obsahu v LF `3eadff5ed9c05de428bf20ae370072071a6e2fc2e33a21ab2096473f04ffe1bd`). Přidal ho commit `6dfedf4fc` (10. 11. 2026). Regulární výraz `_role` hledá jména příznaků role správce. Definic: 4. Testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře od `6dfedf4fc` (10. 11. 2026); testy nejsou součástí APK. Commit testu mění jen testy; hlídané chování přidal `92d4024d7` (10. 11. 2026). Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-c53f21e0ed14f028"></a>
### `main`

**ID:** `SYMBOL-c53f21e0ed14f028` · **Druh:** funkce · **Zdroj:** `mobile/test/run9c_server_update_vsichni_2026_11_10_test.dart:17–48`

```dart
void main() {
```

**Účel:** Registrační kořen kontrol, že proužek nové verze serveru vidí všichni přihlášení uživatelé domácnosti (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři textové kontroly zdroje s regulárním výrazem role `isAdmin|is_admin|isHouseholdAdmin|jeSpravce`. Úvodní komentář uvádí, že text o správci serveru říká, kdo aktualizuje, ne komu se proužek ukáže.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-056866354c6da6fb"></a>
### `main.@test:1`

**ID:** `SYMBOL-056866354c6da6fb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run9c_server_update_vsichni_2026_11_10_test.dart:18–25`

```dart
test('main.dart: dotaz server-update bez podmínky na správce', () {
```

**Účel:** Hlídá, že dotaz na nové vydání v `main.dart` nezávisí na roli.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Najde `checkServerRelease` v `lib/main.dart` a v okolí 1 500 znaků před a 200 za voláním nesmí být výraz role.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Když je volání blíž začátku souboru než 1 500 znaků, `substring` vyhodí výjimku a test selže. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-85dd8409eceda062"></a>
### `main.@test:2`

**ID:** `SYMBOL-85dd8409eceda062` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run9c_server_update_vsichni_2026_11_10_test.dart:27–35`

```dart
test('brána a proužek nečtou roli správce', () {
```

**Účel:** Hlídá, že brána ani proužek nečtou roli správce.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `app_version_gate.dart` ani `newer_version_notice.dart` neobsahují výraz role.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1db4cb6281495abb"></a>
### `main.@test:3`

**ID:** `SYMBOL-1db4cb6281495abb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run9c_server_update_vsichni_2026_11_10_test.dart:37–47`

```dart
test('text „Aktualizaci dělá správce serveru" zůstává', () {
```

**Účel:** Hlídá, že text „Aktualizaci dělá správce serveru“ zůstává.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text je v `lib/l10n/app_cs.arb` nebo přímo ve widgetu proužku.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
