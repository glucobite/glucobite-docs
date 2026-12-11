# Testy mobilu: rod na tlačítkách a informace o nezapsané výměně

[Reference](../README.md) · [Informace o nezapsané výměně](../mobile/pripominky-zivotni-cyklus.md#symbol-375eeb58889430e1) · [Texty mimo widgety](../mobile/texty-mimo-widgety.md)

Testový modul z 5. 11. 2026 hlídá dvě věci. Řetězce v kódu aplikace mimo překlady nesmějí na tlačítkách a v hláškách používat mužský rod ani tvar „(a)“, například „Vyměnil jsem“. Informace „Výměna náplně / jehly se NEZAPSALA“ musí odkazovat na tlačítko neutrálně („Tlačítko pro výměnu náplně“). Commit `34cbdd6fa` (5. 11. 2026) přidal test spolu s úpravou této věty ve službě připomínek náplní. Commit `8f1f03814` (17. 11. 2026) převedl text informace do překladů; druhý test od té doby kontroluje volání překladu ve službě a českou větu v souboru ARB. Oba testy čtou zdroj jako text a widget nestaví.

Stránka popisuje 4 definice: pomocnou funkci, registrační kořen `main` a dvě registrace testů. Anonymní funkce uvnitř testů jsou součástí karty testu. Zdroj byl přečten celý na HEAD `a623160ba` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `mobile/test/presentation/a20_u3_rod_tlacitek_2026_11_05_test.dart`

Soubor má 63 řádků (SHA-256 obsahu v LF `f0129bb099c04dec93accc6a1c9016497e20e6237e240d2600ea581fba3bf069`). Přidal ho commit `34cbdd6fa` (5. 11. 2026) a naposledy ho změnil `8f1f03814` (17. 11. 2026). Importuje jen `dart:io` a `flutter_test`. Testy celkem: 2 případy, bez parametrizace.

**Platnost:** Testový kód repozitáře od `34cbdd6fa` (5. 11. 2026), druhý test v dnešní podobě od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Opravu věty, kterou hlídá první test, obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované u majitele 17. 11. 2026). Texty v ARB, které čte druhý test, má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalované, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 má stejnou českou větu zapsanou přímo ve službě.

<a id="symbol-33779c2c344b9fc1"></a>
### `_literaly`

**ID:** `SYMBOL-33779c2c344b9fc1` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/a20_u3_rod_tlacitek_2026_11_05_test.dart:20–27`

```dart
Iterable<String> _literaly(String radek) sync* {
```

**Účel:** Vrátí řetězcové literály jednoho řádku zdroje, aby test hledal jen v textech, ne v kódu.

**Vstupy:** `radek`: jeden řádek souboru `.dart`.

**Výstup:** `Iterable<String>` (generátor `sync*`): obsah každého literálu v jednoduchých nebo dvojitých uvozovkách.

**Postup:** Když řádek po odsazení začíná `//`, nevrátí nic. Jinak regulárním výrazem najde literály v jednoduchých i dvojitých uvozovkách (včetně escapovaných znaků) a vrátí obsah první nebo druhé skupiny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vynechá jen celý řádek komentáře; komentář za kódem na témže řádku neodřízne, i když to popisuje dokumentační komentář funkce. Víceřádkové řetězce nerozpozná. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** `main.@test:1`.

**Čas a souběh:** Synchronní, líně vyhodnocený generátor.

<a id="symbol-5f880735111ab671"></a>
### `main`

**ID:** `SYMBOL-5f880735111ab671` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/a20_u3_rod_tlacitek_2026_11_05_test.dart:29–63`

```dart
void main() {
```

**Účel:** Registrační kořen dvou textových testů rodu na tlačítkách a informace o nezapsané výměně.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace dvou testů.

**Postup:** Zaregistruje `main.@test:1` a `main.@test:2`; skupiny ani společnou přípravu nemá.

**Vedlejší účinky:** Žádné při registraci; soubory čtou až testy.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-5464ebf2d0bc5874"></a>
### `main.@test:1`

**ID:** `SYMBOL-5464ebf2d0bc5874` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/a20_u3_rod_tlacitek_2026_11_05_test.dart:30–49`

```dart
test('a20_zadny_rod_v_textech_mimo_arb_2026_11_05', () {
```

**Účel:** Hlídá, že žádný řetězec v kódu aplikace mimo překlady nepíše na tlačítkách a v hláškách mužský rod ani tvar „(a)“.

**Vstupy:** Bez parametrů; čte soubory složky `lib/` relativně k pracovní složce testu (`mobile/`).

**Výstup:** Výsledek expect; test projde, nebo selže se seznamem nálezů.

**Postup:** Regulární výraz (Unicode) hledá tvary „Vyměnil“, „Doplnil“, „ověřil“ nebo „Ověřil“ a „nechtěl“ nebo „Nechtěl“ následované „jsem“ nebo „(a)“, dále „jsem“ (i s velkým písmenem) se slovem končícím na „l“ a libovolné slovo končící „l(a)“. Test projde rekurzivně všechny soubory `.dart` ve složce `lib/` kromě `lib/l10n/` (generované překlady), zpětná lomítka v cestě převede na lomítka a u každého řádku zkontroluje literály z `_literaly`. Nález zapíše jako cesta, číslo řádku a literál. Seznam nálezů musí být prázdný; v důvodu selhání je celý seznam.

**Vedlejší účinky:** Čtení souborů zdroje aplikace.

**Chyby a meze:** Textová kontrola literálů; widget ani aplikaci nestaví. Komentáře na samostatném řádku se nekontrolují. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** `main`.

**Čas a souběh:** Synchronní test.

<a id="symbol-f9e3c5500ea57f14"></a>
### `main.@test:2`

**ID:** `SYMBOL-f9e3c5500ea57f14` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/a20_u3_rod_tlacitek_2026_11_05_test.dart:51–62`

```dart
test('a20_informace_nezapsano_zustava_srozumitelna_2026_11_05', () {
```

**Účel:** Hlídá, že informace o nezapsané výměně náplně a jehly zůstává srozumitelná: služba bere text z překladů a česká věta odkazuje na tlačítko neutrálně.

**Vstupy:** Bez parametrů; čte `lib/core/services/insulin_cartridge_reminder_service.dart` a `lib/l10n/app_cs.arb`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Služba musí obsahovat volání `l.cartridgeChangeNotSavedBody(pero)` a `l.needleChangeNotSavedBody(pero)`. Český soubor ARB musí obsahovat „Tlačítko pro výměnu náplně“, „Tlačítko pro výměnu jehly“ a „potvrďte to na obrazovce per“. Do commitu `8f1f03814` (17. 11. 2026) hledal test tytéž tři věty přímo ve zdroji služby.

**Vedlejší účinky:** Čtení dvou souborů.

**Chyby a meze:** Textová kontrola; oznámení nestaví ani nezobrazuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** `main`.

**Čas a souběh:** Synchronní test.
