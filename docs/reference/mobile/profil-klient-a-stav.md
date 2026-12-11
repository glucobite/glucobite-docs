# Mobilní profil: klient, repository a stav obrazovky

[Reference](../README.md) · [Návod](../../uzivatel/profil-a-mereni.md) · [Technické souvislosti](../../technika/profil-a-mereni.md)

Úplná četba tří modulů k 9. říjnu 2026. [43 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-profil-dart) vykonalo původní definice s výslovně náhradním Dio, nosičem stavu Cubit a fallbackem hlášky. Žádné skutečné HTTP, Flutter Bloc, widgety nebo telefon nebyly spuštěny.

## `mobile/lib/data/remote/profile_api_client.dart` — celý modul

<a id="symbol-aa625226bb424e68"></a>

### `ProfileApiClient`

Identita `SYMBOL-aa625226bb424e68`.

```dart
class ProfileApiClient
```

Přenáší profil mezi mobilní vrstvou a serverem přes vložené Dio; sjednocuje cestu /api/v1/profile.

**Účinky, chyby a čas:** Nevytváří lokální cache, historii měření ani vlastní retry. Přihlášení a síťové chování závisejí na vloženém klientu.

**Návaznosti a ověření:** Obě původní metody byly vykonány s náhradní sítí; HTTP a skutečné Dio nikoli.

<a id="symbol-9d699a80a987513e"></a>

### `ProfileApiClient.new`

Identita `SYMBOL-9d699a80a987513e`.

```dart
ProfileApiClient({required this.dio})
```

Uloží povinnou instanci dio do klienta.

**Účinky, chyby a čas:** Konstrukce žádný požadavek neodesílá.

**Návaznosti a ověření:** Používá konfiguraci dodanou skládáním aplikace; v testu vlastní kontrolovaný Dio.

<a id="symbol-60847389f4078714"></a>

### `ProfileApiClient.getProfile`

Identita `SYMBOL-60847389f4078714`.

```dart
/// GET /api/v1/profile → Map or null (profile not yet filled)
  Future<Map<String, dynamic>?> getProfile()
```

Odešle GET profilu; prázdný serverový profil null vrátí jako platný chybějící údaj.

**Účinky, chyby a čas:** Nenulovou mapu kopíruje na Map<String,dynamic>. Neočekávaný jiný tvar vyvolá chybu typu; síťové chyby nepohlcuje.

**Návaznosti a ověření:** Repository a Cubit zpracují výsledek. Testy rozlišily null, mapu, kopii mapy a neplatný seznam.

<a id="symbol-97015a3b75c23563"></a>

### `ProfileApiClient.updateProfile`

Identita `SYMBOL-97015a3b75c23563`.

```dart
/// PUT /api/v1/profile — partial update, returns updated profile
  Future<Map<String, dynamic>> updateProfile(Map<String, dynamic> fields)
```

Odešle PUT s předanou mapou polí beze změny a vrátí kopii mapy odpovědi.

**Účinky, chyby a čas:** Zachovává explicitní null v těle. Odpověď předpokládá nenulovou; null přes ! vyvolá chybu. Neprovádí rollback lokálních účinků formuláře.

**Návaznosti a ověření:** Původní tělo ověřeno pro metodu, cestu, data, úspěch i neplatný null výsledek.

## `mobile/lib/data/repositories/profile_repository.dart` — celý modul

<a id="symbol-37b3e54a23ffa480"></a>

### `ProfileRepository`

Identita `SYMBOL-37b3e54a23ffa480`.

```dart
class ProfileRepository
```

Tenká vrstva zpřístupňující profil přes ProfileApiClient.

**Účinky, chyby a čas:** Sama neukládá data, nemění jednotky a nemá odlišné chování offline.

**Návaznosti a ověření:** Serverový profil zůstává autoritou této konkrétní cesty; místní historie má jiné DAO.

<a id="symbol-2815a1343fc3d74d"></a>

### `ProfileRepository.new`

Identita `SYMBOL-2815a1343fc3d74d`.

```dart
ProfileRepository({required this.apiClient})
```

Přijme povinný apiClient.

**Účinky, chyby a čas:** Konstrukce je bez síťového účinku.

**Návaznosti a ověření:** Test skládá skutečnou repository s původním klientem a kontrolovanou sítí.

<a id="symbol-83e05d9c69f036c0"></a>

### `ProfileRepository.getProfile`

Identita `SYMBOL-83e05d9c69f036c0`.

```dart
Future<Map<String, dynamic>?> getProfile()
```

Předá getProfile klientovi včetně možnosti vrátit null.

**Účinky, chyby a čas:** Chyby se šíří k volajícímu; žádné automatické výchozí hodnoty.

**Návaznosti a ověření:** Používá ProfileCubit.load a další volající; přenos přímo ověřen.

<a id="symbol-5c4794249716b447"></a>

### `ProfileRepository.updateProfile`

Identita `SYMBOL-5c4794249716b447`.

```dart
Future<Map<String, dynamic>> updateProfile(Map<String, dynamic> fields)
```

Předá aktualizační mapu klientovi a vrátí jeho future s profilem.

**Účinky, chyby a čas:** Nefiltruje pole ani null a sama neřeší databázovou historii.

**Návaznosti a ověření:** Původní předání ověřeno včetně explicitního zrušení termínu.

## `mobile/lib/presentation/pages/profile/profile_cubit.dart` — celý modul

<a id="symbol-783e6ca61791044e"></a>

### `ProfileStatus`

Identita `SYMBOL-783e6ca61791044e`.

```dart
enum ProfileStatus
```

Rozlišuje initial, loading, loaded, saving, saved, error a loadError.

**Účinky, chyby a čas:** error patří neúspěšnému uložení; loadError neúspěšnému GET. Rozdíl umožňuje stránce zachovat rozepsaná pole nebo ukázat opakování načtení.

**Návaznosti a ověření:** Všechny hodnoty jsou prověřeny v kombinaci s podmínkou canSave.

<a id="symbol-b4e3058baf1bb5c0"></a>

### `ProfileState`

Identita `SYMBOL-b4e3058baf1bb5c0`.

```dart
class ProfileState
```

Drží stav operace, mapu profilu, chybovou hlášku a hasLoaded určující, zda někdy uspělo načtení.

**Účinky, chyby a čas:** Null data mohou znamenat platný dosud nevyplněný profil. Samotný status nevyjadřuje veškerou platnost formuláře.

**Návaznosti a ověření:** Používá ProfileCubit i stránka; není trvalá cache mezi instalacemi.

<a id="symbol-a4ed1f08b9968ef6"></a>

### `ProfileState.new`

Identita `SYMBOL-a4ed1f08b9968ef6`.

```dart
const ProfileState({
    this.status = ProfileStatus.initial,
    this.data,
    this.errorMessage,
    this.hasLoaded = false,
  })
```

Vytvoří stav s výchozím initial, bez dat/chyby a hasLoaded=false.

**Účinky, chyby a čas:** Připravené výchozí hodnoty formuláře tím ještě neopravňuje ukládat na server.

**Návaznosti a ověření:** Po úspěšném load/save vzniká nový stav s hasLoaded=true.

<a id="symbol-ddd6c7a56597908a"></a>

### `ProfileState.canSave`

Identita `SYMBOL-ddd6c7a56597908a`.

```dart
/// Uložit jde jen nad NAČTENÝM profilem (M24) a ne během ukládání.
  bool get canSave
```

Vrací hasLoaded && status != saving.

**Účinky, chyby a čas:** Před prvním úspěšným GET a během ukládání vrací false. S hasLoaded=true vrací true i pro pozdější loadError či loading; viditelnost formuláře a inicializaci hlídá stránka zvlášť.

**Návaznosti a ověření:** Původní getter testován pro všech sedm stavů s oběma hodnotami hasLoaded.

<a id="symbol-ea2ad2d12b64393d"></a>

### `ProfileState.copyWith`

Identita `SYMBOL-ea2ad2d12b64393d`.

```dart
ProfileState copyWith({
    ProfileStatus? status,
    Map<String, dynamic>? data,
    String? errorMessage,
    bool? hasLoaded,
  })
```

Vytvoří kopii stavu a nahradí jen argumenty, které nejsou null.

**Účinky, chyby a čas:** Pomocí null nelze vyčistit starou mapu ani hlášku. Explicitní false však přepíše hasLoaded. Neprovádí hlubokou kopii mapy.

**Návaznosti a ověření:** Proto úspěšné operace vytvářejí nový ProfileState; test zachytil zachování chyby a dat při null.

<a id="symbol-ec00c2a543862e8f"></a>

### `ProfileCubit`

Identita `SYMBOL-ec00c2a543862e8f`.

```dart
class ProfileCubit
```

Řídí stav načítání a ukládání profilu na jedné obrazovce prostřednictvím repository.

**Účinky, chyby a čas:** Nemá vlastní perzistenci, debounce, generaci účtu ani podmínku posledního platného požadavku v tomto modulu.

**Návaznosti a ověření:** Původní definice vykonána s minimálním nosičem Cubit emit/state; interní chování Flutter Bloc a widgety netestovány.

<a id="symbol-76f7eb207fdad4cb"></a>

### `ProfileCubit.new`

Identita `SYMBOL-76f7eb207fdad4cb`.

```dart
ProfileCubit({required this.repository}) : super(const ProfileState())
```

Přijme povinnou repository a inicializuje rodiče prázdným ProfileState.

**Účinky, chyby a čas:** Sama načítání nespouští.

**Návaznosti a ověření:** Na load musí navázat volající; save před load v ověření neodeslal nic.

<a id="symbol-9edc7f7f6f6e08c2"></a>

### `ProfileCubit.load`

Identita `SYMBOL-9edc7f7f6f6e08c2`.

```dart
/// Načte profil. 🔁 M24 (Q2d ✅, V2a-M4 25. 9. 2026): chyba GET ⇒
  /// [ProfileStatus.loadError] (stránka ukáže „Nepodařilo se načíst —
  /// Zkusit znovu“ MÍSTO formuláře). Dřív `error` ⇒ vykreslil se editovatelný
  /// formulář s výchozími hodnotami a Uložit přepsal i to, na co uživatel
  /// nesáhl (profil 4,2–8,0 ⇒ 3,9–10,0: korekce při 12 mmol/l a ISF 2
  /// 2,95 U → 2,5 U; ruční ICR 9 ⇒ auto; strop 120 g ⇒ 500 g).
  Future<void> load()
```

Oznámí loading, vyčká GET a při úspěchu vytvoří loaded s daty a hasLoaded=true. Platí i pro odpověď null.

**Účinky, chyby a čas:** Při výjimce vytvoří loadError kopií původního stavu s popsanou chybou. Dřívější data/hasLoaded může zachovat; fallback vyzývá zopakovat načtení. Žádný generační token ani rušení předchozího load zde není.

**Návaznosti a ověření:** Testy provedly první chybu, opakování, null profil, mapu i pozdější chybu. describeApiError byl v testu nahrazen pouhým návratem fallbacku; rozbor serverové hlášky se tím netvrdí.

<a id="symbol-84cd5b667ec7606f"></a>

### `ProfileCubit.save`

Identita `SYMBOL-84cd5b667ec7606f`.

```dart
/// E8 / UI-SAVE (2026-08): když server hodnotu ODMÍTNE, uživatel to musí
  /// poznat — a musí se dozvědět CO opravit.
  ///
  /// Dřív se do UI lepilo `'Nepodařilo se uložit profil: $e'`, tedy syrový
  /// `DioException […] status code of 422`. Backend přitom u každé validační
  /// chyby posílá českou akční hlášku (`message`) — [describeApiError] ji
  /// vytáhne. Stav zůstává `error` (ne `saved`), takže se NEUKÁŽE zelené
  /// „Profil uložen" a rozepsaná pole na stránce zůstanou, jak jsou.
  ///
  /// ⭐ M24: bez načteného profilu se ⛔ NIC neodešle (vrací `false`).
  Future<bool> save(Map<String, dynamic> fields)
```

Pokud canSave dovolí, oznámí saving, předá aktualizaci a po úspěchu vytvoří saved s novou mapou a vrátí true.

**Účinky, chyby a čas:** Při zákazu nic neodešle a vrátí false. Chybu převádí na error s hláškou, zachovanými daty a false. Druhé save během čekání je blokované; null odpověď PUT skončí chybou.

**Návaznosti a ověření:** Testy kontrolovaným Completer doložily čekání a blokování druhého zápisu. Neřeší to souběh různých účtů ani několik nezávislých zápisů z formuláře.
