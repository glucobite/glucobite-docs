# Vazby darování do existujících mobilních modulů

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Pět tematicky změněných souborů zachovává 220 dřívějších identit a přidává pět nových definic. Jejich přesné karty jsou v příslušných původních referencích: [směrování](smerovani-aplikace.md), [Souhlasy](souhlasy-obrazovky.md), [Nastavení](nastaveni-obrazovka.md). Tato stránka doplňuje pět field kontraktů; nepočítají se jako další raw definice. Historické runtime důkazy zůstávají u původních SHA.

Od RUN10 (13. 11. 2026) je darování i v Menu a jeho obrazovky nemají plovoucí plus. Stránka proto popisuje i [zdrojový test RUN10](#symbol-2e33243ee83276c9) se 16 identitami.

<a id="field-c5960dec0c337fb4"></a>
## `AppRouter.router`

**Zdroj:** `mobile/lib/core/router/app_router.dart:85` · **Místní ID:** `FIELD-c5960dec0c337fb4`

Karta cituje jen části statického `router`, které přidalo darování dat (F9) a RUN10. Výřezy jsou ze současného kódu repozitáře (HEAD `d11b6634b`, otisk souboru `f493feb3…`). Celý router s 50 trasami `GoRoute` popisuje [reference směrování](smerovani-aplikace.md#symbol-586d97f3a7fe8370); karta ho neopakuje, aby nezastarávala s každou změnou jiné trasy.

Importy pomocné funkce shellu (ř. 49–50, RUN10) a obou stránek darování (ř. 58–59):

```dart
import 'package:mobile/presentation/widgets/nad_spodni_listou.dart'
    show bezFabuNaCeste; // RUN10
import 'package:mobile/presentation/pages/darovani/darovani_page.dart'; // F9 darování dat
import 'package:mobile/presentation/pages/darovani/darovani_pruvodce_page.dart'; // F9
```

Builder společného shellu (ř. 184–189, RUN10):

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, navigationShell) => MainScaffold(
    navigationShell: navigationShell,
    // ⭐ RUN10: darování dat bez „+" (zakrýval tlačítka průvodce).
    bezFabu: bezFabuNaCeste(state.uri.path),
  ),
```

Trasy darování na konci větve Menu (ř. 463–475):

```dart
// F9 (2026-10-23): darování dat pro výzkum — stav + průvodce
// (Menu › Záznamy a data — RUN10; i Nastavení → Soukromí).
// Bez plovoucího „+" (bezFabuNaCeste). ⛔ Nic z alarmové cesty.
GoRoute(
  path: '/donation',
  name: 'donation',
  builder: (context, state) => const DarovaniPage(),
),
GoRoute(
  path: DarovaniPage.cestaPruvodce,
  name: 'donation-pruvodce',
  builder: (context, state) => const DarovaniPruvodcePage(),
),
```

**Účel:** Přidá do statického směrovače dvě mobilní trasy darování a od RUN10 na nich skryje plovoucí plus.

**Vstupy:** Původní konfigurace a noví cíloví DarovaniPage/DarovaniPruvodcePage; cesta průvodce je konstanta `DarovaniPage.cestaPruvodce` (`/donation/pruvodce`).

**Výstup:** GoRouter; v současném kódu repozitáře má 50 tras `GoRoute`, z toho dvě darování.

**Postup:** Větev Menu přidává `/donation` a `/donation/pruvodce` jako ploché sourozence ostatních stránek; auth/wizard redirect se nemění. Builder shellu předá `MainScaffold` příznak `bezFabu`, který `bezFabuNaCeste` zapne pro `/donation` a cesty pod ní.

**Vedlejší účinky:** Při inicializaci routeru připojí původní listenable; nové buildery pouze konstruují stránky.

**Chyby a meze:** Není doklad skutečné navigace nebo OS deep linku.

**Volající a návaznosti:** GlucoBiteApp a navigační ovladače Nastavení/Souhlasů.

**Čas a souběh:** Statické pole není znovu vytvářeno pro každý vstup do stránky.

<a id="field-13f451bb17752add"></a>
## `AccountSwitchCleanup.trezorOsobni`

**Zdroj:** `mobile/lib/core/services/account_switch_cleanup.dart:262` · **Místní ID:** `FIELD-13f451bb17752add`

```dart
/// 🔒 OSOBNÍ klíče ve **FlutterSecureStorage**.
  ///
  /// ⛔ Jména jsou tu opsaná ručně, protože konstanty v
  /// `UserSettingsService` jsou privátní. ⚠️ Test hlídá, že se seznam
  /// s tím souborem nerozejde.
  ///
  /// 🔴🔴 ⛔ Klíč šifrované databáze (`db_sqlcipher_key` i sloty
  /// `db_sqlcipher_key_v<n>`, V1-F) sem **NIKDY** nepatří — je to klíč
  /// ZAŘÍZENÍ k databázi na disku, ⛔ ne údaj účtu. Jeho smazání = databáze
  /// se neotevře (AUD-04). Přepnutí účtu data maže přes
  /// `wipeAllHealthData()`, ⛔ ne výměnou klíče. Hlídá to
  /// `test/core/services/prepnuti_uctu_2026_09_2x_test.dart`.
  static const List<String> trezorOsobni = [
    // průvodce a profil
    'wizard_completed',
    'wizard_progress_step',
    'user_language',
    'glucose_unit',
    'theme_mode',
    'default_chart_range_hours',
    'glucose_target_low',
    'glucose_target_high',
    'pen_type',
    'sensor_type',
    // ⚠️ zrcadla prahů — setter je píše do `notif_*`, takže cizí hodnota
    // by se odtud dala zpátky „opravit" na cizí
    'alarm_hypo_enabled',
    'alarm_hypo_threshold',
    'alarm_hyper_enabled',
    'alarm_hyper_threshold',
    'alarm_rapid_rise_enabled',
    'alarm_rapid_fall_enabled',
    'alarm_snooze_minutes',
    'alert_rising_threshold',
    'alert_falling_threshold',
    // ⚠️ B27.5 (M-094, 3. 10. 2026): `rapid_rise_rate` a `slow_rise_rate`
    // appka už nečte ani nepíše (mrtvá nastavení smazána), ale STARÉ instalace
    // je mají v úložišti ⇒ úklid je maže dál (bezpečnostní úklid B8-AUTH,
    // nic cizího nesmí přežít přepnutí účtu). ⛔ Neodstraňovat.
    'rapid_rise_rate',
    'slow_rise_rate',
    'notifications_enabled',
    'post_meal_check_enabled',
    // ⭐ B9: vypínač „Upozornění při korekci" (UserSettingsService)
    'upozorneni_korekce_enabled',
    // 🔴 přihlášení účtu A na tomhle telefonu
    'biometric_auth_enabled',
    'biometric_email',
    'biometric_password',
    // osobní souhlas
    'crash_reporting_enabled',
    // 🧬 F9 (23. 10. 2026): odvolací kód darování dat účtu A
    // (`OdvolaciKodUloziste.klic`)
    'donation_revocation_code',
    // pero a jeho počítadla
    'pen_configs',
    'pen_pending_deduct',
    // 💉 PROSTŘIK-AUTO (29. 9. 2026): nastavení prostřiku per pero + značky
    // dávek (UUID řádků smazané DB účtu A)
    'pen_auto_prime',
    'pen_auto_prime_marks',
    // spárování senzoru — patří člověku, na kterém je nalepený
    'libre3_sensor_uid',
    'libre3_patch_info',
    'libre3_account_id',
    'libre3_ble_pin',
    'libre3_ble_address',
    'libre2plus_sensor_uid',
    'libre2plus_patch_info',
    'libre2plus_ble_address',
    // integrace s cizími systémy — ⚠️ obsahují adresy a tokeny účtu A
    //
    // 🔴 POZOR — TYHLE ČTYŘI ŘÁDKY ⛔ NEMAZAT, i když ta funkce už neexistuje.
    // 17. 9. 2026 byla obrazovka „Nastavení → Integrace" i celý wizard krok
    // smazán (docs/ODSTRANENO-INTEGRACE-HA-INFLUX-NIGHTSCOUT-2026-09-17.md).
    // ⭐⭐ Jenže na telefonech, které appku měly DŘÍV, ty hodnoty v trezoru
    // pořád LEŽÍ — a nové verze je nemají čím smazat. Kdyby tenhle seznam
    // zkrátil, zůstala by adresa (a token) účtu A v telefonu **navždy** a
    // přežila by i přepnutí na účet B.
    // ⇒ Pravidlo: *kód, který data VYRÁBĚL, smí zmizet hned; kód, který je
    //   UKLÍZÍ, musí přežít o jednu generaci déle.*
    // ⛔ Odstranit až ve verzi, o které víme, že ji minul každý telefon.
    // ✅ Hlídá to test `test/core/services/ucet_b_nedostane_prahy_uctu_a_test.dart`.
    'ha_webhook_url',
    'influxdb_url',
    'influxdb_token',
    'nightscout_url',
    // ostatní volby
    'connection_mode',
    'juggluco_bridge_enabled',
    'cgm_smoothing_enabled',
    'next_appointment_at_ms',
    'last_sync_error',
    // 🩺 T2-A (PŘEDAT balíku P č. 1): dávky pera „bez velikosti" (Echo Plus)
    // patří ÚČTU A — účtu B by jinak svítilo „IOB může být podhodnocené"
    // s cizími dávkami. Jméno z konstanty úložiště, ať se nerozejdou.
    PenUnknownDoseStore.storageKey,
    // 🧩 T2-A (O2 A / O3 A): rozvržení přehledu a Garmin sloty — volba
    // člověka (jako `theme_mode`) ⇒ účet B začne s výchozím (dnešním).
    // Paměť `DashboardLayoutStore` se nuluje níž v [smazOsobniNastaveni].
    UserSettingsService.dashboardLayoutKey,
    UserSettingsService.dashboardGarminSlotsKey,
    // 🤖 U5-3 (12. 10. 2026): přihlášení „Sign in with ChatGPT" účtu A —
    // tokeny jeho plánu ChatGPT, e-mail, vydaný `client_id`. ⛔ Účet B nesmí
    // čerpat z cizího plánu ChatGPT. Maže se CELÝ profil (i host id) ⇒
    // „čerstvý telefon". (Odvolání u OpenAI tady neběží — úklid je bez sítě
    // a fail-open; tokeny jsou pryč z telefonu.) ⛔ Nic z alarmů.
    SiwcUloziste.klic,
  ];
```

**Účel:** Zahrne odvolací kód mezi osobní hodnoty uklízené při změně účtu.

**Vstupy:** Dosavadní seznam a klíč donation_revocation_code.

**Výstup:** Const seznam nyní 54 položek.

**Postup:** Přidání jednoho klíče do existujícího per-key mazacího průchodu.

**Vedlejší účinky:** Samotná konstanta nic nemaže; smazOsobniNastaveni provádí best effort mazání.

**Chyby a meze:** Selhání delete nebo pozdější zápis nejsou touto klasifikací vyloučeny.

**Volající a návaznosti:** smazOsobniNastaveni a zdrojový test klíče.

**Čas a souběh:** Úklid není společná transakce s enable nebo trezorovým zápisem.

<a id="field-5b658f979b9f01b8"></a>
## `kNazvyUcelu`

**Zdroj:** `mobile/lib/data/models/consent_info.dart:63` (deklarace ř. 72–84 na HEAD `43f1128c8`) · **Místní ID:** `FIELD-5b658f979b9f01b8`

```dart
/// Lidský název účelu — ⭐ pro nadpisy, seznamy a **notifikace**.
///
/// ⚠️ Primárně se všude bere `title` **ze serveru**; tohle je záchrana pro
/// místa, kde text serveru k dispozici ⛔ není (třeba notifikace naplánovaná
/// na příští týden). ⛔ Účel, který tu chybí, se zobrazí svým klíčem —
/// ⭐ ošklivě, ⛔ ale pravdivě.
///
/// 🪤 Bydlí to v **modelech**, ⛔ ne na obrazovce: potřebuje to i
/// `ReconsentNotifikace`, a import service → page by udělal kruh.
const Map<String, String> kNazvyUcelu = <String, String>{
  'care_analytics': 'Analýza dat pro vaši péči',
  // F9 P7 (23. 10. 2026): pseudonymizovaná data ⛔ nejsou anonymní.
  'model_training': 'Trénink modelu (pseudonymizovaně)',
  'labs_docs_processing': 'Zpracování výsledků a dokumentů',
  'third_party_integrations': 'Propojení s dalšími službami',
  'crash_reports': 'Hlášení chyb a pádů',
  'analytics_diagnostics': 'Automatické hlášení technických chyb',
  // 16. 11. 2026 (snímek majitele po instalaci 1.46.1): obrazovka „Souhlasy se
  // změnily“ ukazovala v seznamu lhůt technické klíče `data_donation`.
  'data_donation': 'Darování dat pro výzkum',
  'data_donation_cycle': 'Darování údajů o cyklu a těhotenství',
};
```

**Účel:** Opraví zavádějící anonymitu u popisku tréninku modelu.

**Vstupy:** Statická mapa názvů purpose.

**Výstup:** model_training nyní Trénink modelu (pseudonymizovaně). Od commitu `69f326815` (16. 11. 2026) mají lidský název i účely darování: `data_donation` „Darování dat pro výzkum“ a `data_donation_cycle` „Darování údajů o cyklu a těhotenství“.

**Postup:** Změní jediný zobrazovaný řetězec; klíče a datové modely souhlasu zůstávají.

**Vedlejší účinky:** Žádný grant, verze nebo síťový zásah.

**Chyby a meze:** Mapa zůstává fallback a neznámý klíč má vlastní fallback. Do `69f326815` v ní darovací účely chyběly, a proto obrazovka „Souhlasy se změnily“ ukazovala v seznamu lhůt technické klíče. Oprava je od vydaného APK 1.46.2+62, nainstalovaného u majitele 17. 11. 2026; starší APK 1.46.1+61 (revize `e0aa438f1`) ji nemá. Hlídá ji test [`nazvy_ucelu_darovani_2026_11_16_test.dart`](../testy/mobil-nazvy-ucelu-darovani.md).

**Volající a návaznosti:** notifikace/reconsent a další zobrazení bez serverového title.

**Čas a souběh:** Synchronní textová změna bez nové runtime verifikace.

<a id="field-f5c73c2ff43b2fed"></a>
## `_ConsentPurpose.cesta`

**Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:106` · **Místní ID:** `FIELD-f5c73c2ff43b2fed`

```dart
/// 🧬 F9: účel se ⛔ nepřepíná tady, ale na vlastní stránce (`cesta`).
  /// Tady se jen ukáže stav a odkaz — udělit jde jen v průvodci (náhled,
  /// 18+, odvolací kód), odvolat na stránce darování.
  final String? cesta;
```

**Účel:** Rozliší účel spravovaný na vlastní stránce.

**Vstupy:** Nullable String z konstruktoru, default null.

**Výstup:** Pro data_donation /donation; pro původní účely null.

**Postup:** _buildBody při nenulové cestě vybere navigační kartu.

**Vedlejší účinky:** Samotné pole nic neotevírá.

**Chyby a meze:** Nenulová hodnota není potvrzení uděleného souhlasu.

**Volající a návaznosti:** _odkazNaStranku a jeho onTap.

**Čas a souběh:** Po návratu se snapshot načítá samostatně.

<a id="field-50d50bacf6659131"></a>
## `_kPurposes`

**Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:112` · **Místní ID:** `FIELD-50d50bacf6659131`

```dart
const List<_ConsentPurpose> _kPurposes = [
  _ConsentPurpose(
    key: 'care_analytics',
    icon: Icons.insights_outlined,
    title: 'Analýza dat pro vaši péči',
    description:
        'Umožní počítat z vašich glykémií, inzulínu a jídel statistiky, trendy '
        'a upozornění (např. čas v cílovém rozmezí nebo riziko hypoglykémie). '
        'Data zůstávají vaše.',
  ),
  _ConsentPurpose(
    key: 'model_training',
    icon: Icons.model_training_outlined,
    // F9 P7 (23. 10. 2026): „anonymně“ ⇒ „pseudonymizovaně“ — data jsou
    // pseudonymizovaná, ne anonymní (jen UI kopie; text na serveru beze změny).
    title: 'Trénink modelu (pseudonymizovaně)',
    description:
        'Vaše data pseudonymizovaně pomohou trénovat model pro přesnější doporučení '
        'a predikce — pro vás i ostatní lidi s diabetem. Kdykoli odvolatelné.',
  ),
  _ConsentPurpose(
    key: 'labs_docs_processing',
    icon: Icons.description_outlined,
    title: 'Zpracování výsledků a dokumentů',
    description:
        'Umožní nahrát a zpracovat laboratorní výsledky a dokumenty od lékaře '
        '(karta pacienta), aby se propsaly do vašich přehledů.',
  ),
  _ConsentPurpose(
    key: 'third_party_integrations',
    icon: Icons.hub_outlined,
    title: 'Propojení s dalšími službami',
    // 17. 9. 2026: z výčtu odstraněn „Nightscout" — appka ho od tohohle dne
    // vůbec nezná (smazán, viz docs/ODSTRANENO-INTEGRACE-HA-INFLUX-NIGHTSCOUT-
    // 2026-09-17.md). ⭐⭐ Jmenovat u souhlasu službu, kterou neumíme, je
    // nepravdivý text — a to je u souhlasu horší než u kteréhokoli jiného textu.
    // ⭐ Čtyři jména níž = PŘESNĚ ty čtyři zdroje, které odvolání odpojí
    //   (`services/integrations_disconnect.py`). ⛔ Nerozcházet ty dva seznamy.
    description:
        'Umožní propojení a výměnu dat s dalšími službami, které si sami zapojíte '
        '(Dexcom, LibreLinkUp, Garmin, Oura).',
  ),
  _ConsentPurpose(
    key: 'crash_reports',
    icon: Icons.bug_report_outlined,
    title: 'Hlášení chyb a pádů',
    // ⭐ V5-E (PŘEDAT V4-6): dřív „Anonymní technická hlášení…". Od M57
    // (Q19 B) posílá přihlášený uživatel s hlášením svůj token, aby server
    // souhlas ověřil i sám ⇒ server ví, od koho hlášení je ⇒ „anonymní" by
    // byla nepravda. ⛔ Jen popisek v appce — právní text a verze účelu
    // (`backend/consent_texts.json`) se NEMĚNÍ (anonymitu neslibuje).
    description:
        'Technická hlášení o pádech aplikace pomáhají rychleji '
        'opravovat chyby. Neobsahují vaše zdravotní data.',
  ),
  // Opt-in diagnostika (2026-08). ZÁMĚRNĚ oddělené od `crash_reports`: tam
  // jde hlášení o PÁDU aplikace, tady appka sama posílá technický popis
  // i jiných chyb (HTTP, pozadí…).
  // Default VYPNUTO; server je fail-closed (bez souhlasu 403 a nic se neuloží).
  _ConsentPurpose(
    key: 'analytics_diagnostics',
    // POZN.: ikona vybraná ze sady, která je v repu už použitá (Icons.
    // troubleshoot_* v tomhle projektu nikde není ověřená) — „construction"
    // = pracuje se na tom, ne „něco je rozbité".
    icon: Icons.construction,
    title: 'Automatické hlášení technických chyb',
    description:
        'Když se v aplikaci něco pokazí, odešle se sama technická informace '
        'o chybě: druh chyby, obrazovka, verze aplikace a telefonu. '
        'ŽÁDNÁ zdravotní data — glykémie, jídla, dávky ani poznámky se '
        'neodesílají. Pomáhá to chyby najít a opravit dřív, než na ně '
        'narazí někdo další. Vypnutím zároveň smažete, co už bylo odesláno.',
  ),
  // 🧬 F9 (23. 10. 2026): darování dat pro výzkum. ⭐ Přepínač, který
  // v appce chybí, je souhlas, který nejde odvolat ⇒ účel je tu vidět
  // VŽDY; ovládá se ale na stránce „Darování dat" (průvodce + odvolání),
  // protože udělení potřebuje náhled, potvrzení 18+ a odvolací kód.
  // ⛔ Nesouvisí s alarmy ani výpočtem dávky.
  _ConsentPurpose(
    key: 'data_donation',
    icon: Icons.volunteer_activism_outlined,
    title: 'Darování dat pro výzkum',
    description:
        'Dobrovolné darování pseudonymizovaných dat pro výzkum projektu '
        'GlucoBite. Zapíná se jen v průvodci (s náhledem dat), vypnout '
        'a odvolat ho můžete na stránce Darování dat. Bez něj o nic '
        'nepřijdete.',
    cesta: '/donation',
  ),
];
```

Značky z komentářů kódu jsou v citacích vynechané.

**Účel:** Doplní viditelný darovací účel a zpřesní popis tréninku modelu.

**Vstupy:** Sedm statických _ConsentPurpose položek.

**Výstup:** Šest běžných účelů a odkazový data_donation.

**Postup:** Darování obsahuje dobrovolný pseudonymizovaný popis a cestu /donation.

**Vedlejší účinky:** Sama konstanta nic neuděluje ani neodvolává.

**Chyby a meze:** Nejde o načtené právní texty nebo důkaz serverového seedu.

**Volající a návaznosti:** _ConsentsPageState._buildBody.

**Čas a souběh:** Synchronní katalog; stav udělení přichází ze samostatného snapshotu.

## Zdrojový test RUN10: Menu a darování bez plovoucího plus

Soubor `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart` (RUN10 A `e430febf5`, doplněný v `9b636bf08` a `fa02d6edf`) hlídá řádek darování v Menu, vynechání plovoucího plus na obrazovkách darování, napojení routeru a shellu a texty bez označení návrhu; v `9b636bf08` přibyla kontrola cesty Menu → Senzor v pruhu bez senzoru a v `fa02d6edf` kontrola, že texty f9HotovoText a dashboardEmptySubtitle vedou přes Menu. Karty popisují zdroj na HEAD `087d726fa` (SHA-256 celého zdroje `76990497e3c87b26f634de23070b050103c1f27cd1c0181cdc7ad6e415f2adb4`). Žádný test se při dokumentování nespustil; komentář souboru „Dnes spadne … po opravě projde“ je očekávání autora testu, ne doložený výsledek.

<a id="symbol-2e33243ee83276c9"></a>

### `_MockAuth`

**ID:** `SYMBOL-2e33243ee83276c9` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:49–49` · **Současný běh:** NEPROVEDENO.

```dart
class _MockAuth extends Mock implements AuthRepository
```

**Účel:** Náhrada AuthRepository pro GetIt v tomto testu.

**Vstupy a předpoklady:** Žádné; mocktail Mock bez vlastních stubů.

**Výstup:** Instance implementující AuthRepository.

**Postup a rozhodování:** Prázdné tělo. Žádné when(...) se nenastavuje, případné volání vrátí výchozí odpověď mocktailu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje, které metody AuthRepository testované stránky volají. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@setUp:1 ji registruje přes `GetIt.instance.registerSingleton<AuthRepository>`.

**Čas a souběh:** Žije od setUp do tearDown (GetIt.reset).

<a id="symbol-67f5428af73a6da3"></a>

### `_fabKey`

**ID:** `SYMBOL-67f5428af73a6da3` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:51–51` · **Současný běh:** NEPROVEDENO.

```dart
const _fabKey = ValueKey<String>('test_fab')
```

**Účel:** Klíč náhradního plovoucího tlačítka v napodobenině shellu.

**Vstupy a předpoklady:** Žádné.

**Výstup:** `ValueKey<String>('test_fab')`.

**Postup a rozhodování:** Konstanta; testy hledají find.byKey(_fabKey).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Označuje SizedBox 62×62 napodobeniny, ne skutečný _Fab z MainScaffold. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _router a oba testWidgets (main.@testWidgets:1 a :2).

**Čas a souběh:** Konstanta kompilace.

<a id="symbol-1e406a3bbcebcaac"></a>

### `_stav`

**ID:** `SYMBOL-1e406a3bbcebcaac` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:53–61` · **Současný běh:** NEPROVEDENO.

```dart
const _stav = DonationStatus(…)
```

**Účel:** Pevný stav darování, ve kterém je průvodce dostupný.

**Vstupy a předpoklady:** Žádné.

**Výstup:** DonationStatus: available true, reasonCode 'ok', jeden příjemce (label 'hlavni', fingerprint 'ab12 cd34'), katalog glucose (defaultOn, riziko stredni) a insulin (defaultOn, riziko nizke).

**Postup a rozhodování:** Konstantní objekt modelu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Syntetická data, ne odpověď serveru. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _Api.getStatus.

**Čas a souběh:** Konstanta kompilace.

<a id="symbol-c53affa5ca75bd01"></a>

### `_Api`

**ID:** `SYMBOL-c53affa5ca75bd01` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:63–87` · **Současný běh:** NEPROVEDENO.

```dart
class _Api extends DonationApiClient
```

**Účel:** Náhrada REST klienta darování pro průchod průvodcem bez sítě.

**Vstupy a předpoklady:** Konstruktor _Api() volá super(dio: Dio()) bez nastavené adresy.

**Výstup:** getStatus vrací _stav; preview vrací DonationPreview(counts {'entries.json': 288}, previewText 'X'); enable vrací DonationEnableResult(enabled true, donorId 'd-1', revocationCode 'ABCD-EFGH-IJKL').

**Postup a rozhodování:** Tři přepsané async metody vracejí konstanty a nečtou předané kategorie, interval ani verzi souhlasu. Ostatní metody klienta nepřepisuje.

**Vedlejší účinky:** Žádné síťové volání v přepsaných metodách.

**Chyby a meze:** Neověřuje obsah požadavků ani serverovou validaci. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _router (DarovaniPruvodcePage(api: _Api())).

**Čas a souběh:** Odpovědi bez zpoždění (jen async návrat).

<a id="symbol-b7ed598a496aa473"></a>

### `_Souhlasy`

**ID:** `SYMBOL-b7ed598a496aa473` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:89–115` · **Současný běh:** NEPROVEDENO.

```dart
class _Souhlasy extends ConsentsRepository
```

**Účel:** Náhrada repozitáře souhlasů pro krok souhlasu v průvodci.

**Vstupy a předpoklady:** Konstruktor volá super(apiClient: ConsentsApiClient(dio: Dio())).

**Výstup:** getTexts (pro jakékoli locale) vrací ConsentTexts verze 5, locale cs, s jediným účelem data_donation (title 'Darování dat', body 'TEXT SOUHLASU', textHash 'hash-1', version 5). grant(...) je prázdná async metoda.

**Postup a rozhodování:** Konstantní texty; udělení souhlasu nic neukládá ani neposílá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje skutečné texty souhlasu ani jejich verzi na serveru. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _router (DarovaniPruvodcePage(souhlasy: _Souhlasy())).

**Čas a souběh:** Bez zpoždění.

<a id="symbol-8842c4f6d5a408d5"></a>

### `_Uloziste`

**ID:** `SYMBOL-8842c4f6d5a408d5` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:117–130` · **Současný běh:** NEPROVEDENO.

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Účel:** Paměťová náhrada trezoru odvolacího kódu.

**Vstupy a předpoklady:** uloz(String kod).

**Výstup:** uloz uloží kód do pole ulozeno a vrátí true; jeUlozen vrátí ulozeno != null; smaz nic nedělá.

**Postup a rozhodování:** Jedno nullable pole String? ulozeno.

**Vedlejší účinky:** Jen změna pole v paměti; žádný SecureStorage.

**Chyby a meze:** Neověřuje skutečné uložení v telefonu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _router (DarovaniPruvodcePage(uloziste: _Uloziste())).

**Čas a souběh:** Nová instance při každém sestavení stránky průvodce v _router.

<a id="symbol-6289c63156ddab97"></a>

### `_pumpuj`

**ID:** `SYMBOL-6289c63156ddab97` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:132–136` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _pumpuj(WidgetTester tester)
```

**Účel:** Posune testovací čas po krocích místo pumpAndSettle.

**Vstupy a předpoklady:** WidgetTester tester.

**Výstup:** `Future<void>`.

**Postup a rozhodování:** Šestkrát tester.pump(Duration(milliseconds: 30)), celkem 180 ms simulovaného času.

**Vedlejší účinky:** Překreslení testovaného stromu.

**Chyby a meze:** Nečeká na ustálení; delší animace by mohla zůstat nedokončená. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@testWidgets:2 (i vnořená klepni).

**Čas a souběh:** Jen simulovaný čas testovacího bindingu.

<a id="symbol-c80425f40e8172ee"></a>

### `_router`

**ID:** `SYMBOL-c80425f40e8172ee` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:138–183` · **Současný běh:** NEPROVEDENO.

```dart
GoRouter _router()
```

**Účel:** Napodobenina shellu MainScaffold, ve které FAB řídí stejná funkce jako v aplikaci.

**Vstupy a předpoklady:** Žádné.

**Výstup:** GoRouter s initialLocation '/menu' a jedním StatefulShellRoute.indexedStack s jedinou větví.

**Postup a rozhodování:** Builder shellu vrací Scaffold: body = shell; floatingActionButton = null, když bezFabuNaCeste(state.uri.path), jinak SizedBox(key _fabKey, 62×62); umístění centerDocked; bottomNavigationBar = SizedBox(height 64). Cesty: '/menu' → MenuPage; '/donation' → Scaffold s TextButton 'DAROVANI_STRANKA', který zavolá context.push('/donation/pruvodce'); '/donation/pruvodce' → DarovaniPruvodcePage s _Api, _Souhlasy, _Uloziste a prázdným sdilejText.

**Vedlejší účinky:** Při každém volání nový GoRouter.

**Chyby a meze:** Nepoužívá AppRouter ani MainScaffold; shodu s produkčním kódem hlídá jen textová kontrola main.@test:2. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@testWidgets:1 a :2 přes _app(_router()).

**Čas a souběh:** Synchronní sestavení konfigurace.

<a id="symbol-634ce6cbf14a91fc"></a>

### `_app`

**ID:** `SYMBOL-634ce6cbf14a91fc` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:185–190` · **Současný běh:** NEPROVEDENO.

```dart
Widget _app(GoRouter router)
```

**Účel:** Obalí router do MaterialApp s českou lokalizací.

**Vstupy a předpoklady:** GoRouter router.

**Výstup:** MaterialApp.router (locale cs, AppLocalizations.localizationsDelegates a supportedLocales, routerConfig).

**Postup a rozhodování:** Přímá konstrukce widgetu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez tématu aplikace a bez GlucoBiteApp. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Oba testWidgets.

**Čas a souběh:** Synchronní.

<a id="symbol-72dc1a2e9e4bc0b5"></a>

### `main`

**ID:** `SYMBOL-72dc1a2e9e4bc0b5` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:192–342` · **Současný běh:** NEPROVEDENO.

```dart
void main()
```

**Účel:** Registruje šest testů RUN10: čtyři test a dva testWidgets.

**Vstupy a předpoklady:** l10n = lookupAppLocalizations(Locale('cs')).

**Výstup:** Registrace testů.

**Postup a rozhodování:** setUp vyprázdní GetIt a zaregistruje AuthRepository (_MockAuth) a UserSettingsService (createMockUserSettingsService()); tearDown GetIt vyprázdní. Pořadí registrací: main.@test:1, main.@testWidgets:1, main.@testWidgets:2, main.@test:2, main.@test:3 (přidán v 9b636bf08), main.@test:4 (rozšířen v fa02d6edf).

**Vedlejší účinky:** Registrace; při běhu změny globálního GetIt.

**Chyby a meze:** Testy čtou zdrojové soubory relativně k pracovnímu adresáři (spouštění z mobile/ podle komentáře na ř. 21). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Test runner.

**Čas a souběh:** Sériové testy jednoho souboru; GetIt je globální.

<a id="symbol-0799d2b5f11c92fe"></a>

### `main.@test:1`

**ID:** `SYMBOL-0799d2b5f11c92fe` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:203–209` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Test:** `run10_cesty_bez_fabu_jen_darovani_2026_11_13`

**Účel:** bezFabuNaCeste platí jen pro cesty darování.

**Vstupy a předpoklady:** Cesty '/donation', '/donation/pruvodce', '/menu', '/settings', '/dashboard', '/donations', '/'.

**Výstup:** Požadované podmínky: první dvě true, ostatní false (reason = cesta).

**Postup a rozhodování:** Přímé volání funkce a expect.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není důkaz průchodu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@test:1 v main.

**Čas a souběh:** Synchronní.

<a id="symbol-cfc79109ad22b526"></a>

### `main.@testWidgets:1`

**ID:** `SYMBOL-cfc79109ad22b526` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:212–230` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Test:** `run10_menu_ma_darovani_a_vede_na_donation_2026_11_13`

**Účel:** Menu má řádek darování, ťuknutí vede na /donation a tam plus není.

**Vstupy a předpoklady:** Plocha 400×2400 (setSurfaceSize), _app(_router()), skutečná MenuPage.

**Výstup:** Požadované podmínky: na /menu je FAB napodobeniny; řádek s klíčem menu_donation existuje právě jednou a obsahuje text l10n.f9DlazdiceNazev; po ťuknutí je vidět 'DAROVANI_STRANKA' a FAB chybí (reason „darování bez +“).

**Postup a rozhodování:** pumpWidget, pumpAndSettle, kontroly, tap na řádek, pumpAndSettle, kontroly.

**Vedlejší účinky:** Při vykonání sestaví MenuPage nad náhradami z GetIt; addTearDown vrátí velikost plochy.

**Chyby a meze:** Ověřuje napodobeninu shellu, ne MainScaffold; text řádku jen přes l10n klíč. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@testWidgets:1 v main.

**Čas a souběh:** Async; dvakrát čeká na ustálení (pumpAndSettle).

<a id="symbol-e5304b0f34ecc7d6"></a>

### `main.@testWidgets:2`

**ID:** `SYMBOL-e5304b0f34ecc7d6` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:233–273` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Test:** `run10_pruvodce_vsechny_kroky_bez_fabu_2026_11_13`

**Účel:** Celý průvodce darováním jde projít a jeho tlačítka nezakrývá plus.

**Vstupy a předpoklady:** Fyzická velikost 1080×2400 při devicePixelRatio 2,0 (logicky 540×1200); _router, _Api, _Souhlasy, _Uloziste.

**Výstup:** Požadované podmínky: před každým klepnutím přes klepni je tlačítko hitTestable právě jednou a FAB chybí; po prvním Pokračovat je hitTestable i f9_zpet; na konci jsou hitTestable f9_zavrit a f9_vytvorit_hned a FAB chybí.

**Postup a rozhodování:** router.push('/donation'), ťuknutí na 'DAROVANI_STRANKA' (push /donation/pruvodce), potom klepni: f9_dale čtyřikrát (kategorie, interval, náhled, souhlas). Zaškrtávací pole f9_chk_souhlas a f9_chk_dospely: ensureVisible a tap bez kontroly klepni. Pak klepni f9_zapnout (odvolací kód) a f9_dale (hotovo).

**Vedlejší účinky:** Při vykonání volá náhradní _Api.enable a ukládá kód do paměti _Uloziste; addTearDown vrátí view.

**Chyby a meze:** U zaškrtávacích polí se hitTestable ani nepřítomnost FAB nekontrolují. Napodobenina shellu, ne MainScaffold; skutečný server, trezor ani sdílení se nepoužijí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@testWidgets:2 v main.

**Čas a souběh:** Async; mezi kroky _pumpuj (180 ms simulovaného času), bez pumpAndSettle.

<a id="symbol-e1f7b1ff94e70264"></a>

### `main.@test:2`

**ID:** `SYMBOL-e1f7b1ff94e70264` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:275–286` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Test:** `run10_router_a_shell_napojene_na_bez_fabu_2026_11_13`

**Účel:** Produkční router a shell jsou na bezFabu skutečně napojené a vstup z Nastavení zůstal.

**Vstupy a předpoklady:** Soubory lib/core/router/app_router.dart, lib/presentation/widgets/main_scaffold.dart a lib/presentation/pages/settings/settings_page.dart (relativně k mobile/).

**Výstup:** Požadované podmínky: router obsahuje 'bezFabu: bezFabuNaCeste(state.uri.path)', shell 'floatingActionButton: widget.bezFabu' a Nastavení "context.push('/donation')".

**Postup a rozhodování:** readAsStringSync a contains.

**Vedlejší účinky:** Při vykonání čte tři soubory.

**Chyby a meze:** Textová kontrola zdroje, ne chování; projde i s řetězcem v komentáři. Na HEAD 087d726fa se každý řetězec ve zdroji vyskytuje (app_router.dart ř. 188, main_scaffold.dart ř. 380, settings_page.dart ř. 202). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@test:2 v main.

**Čas a souběh:** Synchronní čtení souborů.

<a id="symbol-75a10906ec3cbf03"></a>

### `main.@test:3`

**ID:** `SYMBOL-75a10906ec3cbf03` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:291–322` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Test:** `run10_cesta_k_senzoru_menu_senzor_2026_11_13`

**Účel:** Pruh „není přihlášený žádný senzor“ radí cestu Menu → Senzor, ne neexistující Nastavení → Senzory (přidáno v 9b636bf08).

**Vstupy a předpoklady:** textPruhuBezSenzoru(zdroje: 'Libre ani Dexcom', nedavnaData: true i false); soubory lib/l10n/app_cs.arb, app_en.arb, app_sk.arb a lib/presentation/pages/dashboard/dashboard_bloc.dart.

**Výstup:** Požadované podmínky: text pruhu obsahuje 'Menu → Senzor' a neobsahuje 'Nastavení → Senzory'; řádky souborů kromě celořádkových komentářů neobsahují žádný ze šesti starých řetězců (mimo jiné 'v Nastavení → Senzory', 'Settings → Sensors', 'Nastaveniach → Senzory').

**Postup a rozhodování:** Dvě volání funkce; potom pro každý soubor readAsLinesSync, vynechání řádků začínajících po trimLeft na '//', spojení a contains pro každý zakázaný řetězec.

**Vedlejší účinky:** Při vykonání čte čtyři soubory.

**Chyby a meze:** Vynechává jen celořádkové komentáře; kontroluje jen vyjmenované tvary řetězců. Obsah textPruhuBezSenzoru tato dávka nečetla, popisuje jen kontrolu testu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@test:3 v main.

**Čas a souběh:** Synchronní.

<a id="symbol-eadd75f8d4ffaaf3"></a>

### `main.@test:4`

**ID:** `SYMBOL-eadd75f8d4ffaaf3` · **Zdroj:** `mobile/test/presentation/darovani/run10_darovani_menu_bez_fabu_2026_11_13_test.dart:324–341` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Test:** `run10_texty_darovani_bez_navrh_2026_11_13`

**Účel:** Texty darování v aplikaci nejsou označené jako návrh a cesty v textech vedou přes Menu.

**Vstupy a předpoklady:** lib/l10n/app_cs.arb, app_en.arb a app_sk.arb.

**Výstup:** Požadované podmínky: v každém jazyce f9HotovoText i dashboardEmptySubtitle obsahují 'Menu →' (reason: jazyk; přidáno v fa02d6edf) a žádná řetězcová hodnota klíče začínajícího 'f9' neobsahuje 'NÁVRH', 'DRAFT', 'Draft', 'advokát' ani 'lawyer' (reason: jazyk, klíč, text).

**Postup a rozhodování:** jsonDecode každého ARB; dvě kontroly contains na pojmenovaných klíčích (přetypování as String, chybějící klíč by test shodil); potom průchod položkami, klíče mimo f9 (i metadata '@f9…') a neřetězcové hodnoty přeskočí.

**Vedlejší účinky:** Při vykonání čte tři soubory.

**Chyby a meze:** Porovnání rozlišuje velikost písmen (malé 'návrh' neodhalí); generované app_localizations*.dart nekontroluje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@test:4 v main.

**Čas a souběh:** Synchronní.
