# Účet, identita a změna hesla: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/ucet-identita-heslo.md) · [Návod](../../uzivatel/ucet-a-data.md)

Všech 41 symbolů klienta a obrazovky účtu. Celý klient a vybrané původní stavové metody/validátory byly vykonány s paměťovými náhradami; Flutter build a skutečný dialog nikoli.

## Modul `mobile/lib/data/remote/account_api_client.dart`

<a id="symbol-f8971c8a1c6df19a"></a>
### `AccountApiClient`

**ID:** `SYMBOL-f8971c8a1c6df19a` · **Umístění:** `mobile/lib/data/remote/account_api_client.dart:16`

```dart
class AccountApiClient
```

Zajišťuje čtení přihlašovací identity a změnu hesla již přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** Drží injektované Dio běžného ApiClient s autentizací. Jméno, příjmení a adresu neukládá; to obstarává ProfileRepository. Klient nemá vlastní cache, generaci ani úložiště biometrických údajů.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Přibyla metoda `resendVerification()` (vlastní karta `SYMBOL-b9a927d736e3ba91` na stránce ověření e-mailu): `POST /api/v1/auth/resend-verification`. Při 200 vrací mapu `status` (`scheduled` nebo `already_verified`) a `message`, jinou odpověď jako prázdnou mapu. Chyby 429 a 503 hází jako `DioException`.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-a2c170e7843b09a7"></a>
### `AccountApiClient.new`

**ID:** `SYMBOL-a2c170e7843b09a7` · **Umístění:** `mobile/lib/data/remote/account_api_client.dart:17`

```dart
AccountApiClient({required this.dio})
```

Převezme autentizovaného HTTP klienta.

**Vstupy, výsledek, účinky a meze:** Povinný dio pouze uloží. Nepřidává interceptor ani nekontroluje relaci; správné zapojení zajišťuje DI.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-905154bf0646af2f"></a>
### `AccountApiClient.getMe`

**ID:** `SYMBOL-905154bf0646af2f` · **Umístění:** `mobile/lib/data/remote/account_api_client.dart:21`

```dart
Future<Map<String, dynamic>> getMe()
```

Načte údaje přihlašovací identity z /api/v1/auth/me.

**Vstupy, výsledek, účinky a meze:** GET bez těla, data přetypuje na Map a zkopíruje do Map<String,dynamic>. Null, jiné typy nebo neřetězcové klíče mohou vyhodit chybu; nic nevaliduje po jednotlivých polích. Kopie je mělká. AccountPage používá jen email.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-c9e65f6a750d8eb7"></a>
### `AccountApiClient.changePassword`

**ID:** `SYMBOL-c9e65f6a750d8eb7` · **Umístění:** `mobile/lib/data/remote/account_api_client.dart:38`

```dart
Future<void> changePassword({
    required String currentPassword,
    required String newPassword,
  })
```

Odešle současné a nové heslo přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** Povinné řetězce předá beze změny jako current_password/new_password na POST /api/v1/auth/change-password. Vrací Future\<void>, ignoruje úspěšné tělo a chyby propaguje. Neaktualizuje místní credentials, tokeny ani notifiery; skutečné ověření a odvolání obnovovacích relací dělá server.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

## Modul `mobile/lib/presentation/pages/account/account_page.dart`

<a id="symbol-e77b63d4c90c8a59"></a>
### `AccountPage`

**ID:** `SYMBOL-e77b63d4c90c8a59` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:26`

```dart
class AccountPage
```

Odděluje osobní identitu a změnu hesla od klinických parametrů pacientského profilu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget pro /account: jméno/příjmení/adresa přes ProfileRepository, e-mail jen čtení přes AccountApiClient, heslo v samostatném dialogu. Export/deaktivace/výmaz jsou jinde v MyDataPage. Dostupnost této stránky sama nedává správní oprávnění.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-cb063df9e0f56601"></a>
### `AccountPage.new`

**ID:** `SYMBOL-cb063df9e0f56601` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:27`

```dart
const AccountPage({super.key})
```

Vytvoří konstantní stránku účtu.

**Vstupy, výsledek, účinky a meze:** Přebírá jen volitelný key; nenačítá data v konstruktoru.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-2c0728d43569f651"></a>
### `AccountPage.createState`

**ID:** `SYMBOL-2c0728d43569f651` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:29`

```dart
State<AccountPage> createState()
```

Vytvoří stav editoru osobní identity.

**Vstupy, výsledek, účinky a meze:** Vrací nový _AccountPageState; načítání spustí až initState.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-c691b326652b5712"></a>
### `_AccountPageState`

**ID:** `SYMBOL-c691b326652b5712` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:33`

```dart
class _AccountPageState
```

Drží načtenou identitu, zobrazený e-mail a stav načítání/ukládání.

**Vstupy, výsledek, účinky a meze:** Vlastní formKey a tři kontroléry, nullable email, loading a saving. Profil a /me načítá postupně, chyby skryje. Nemá samostatný příznak neúspěšně načteného profilu, konflikt revision ani kontrolu generace účtu.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Drží navíc `_jeSpravce` (`is_admin` z `/auth/me`, `null` = nevíme, položka se ukáže) a `_emailOveren` (`email_verified`, `null` = starší server, nic se neukazuje). Metoda `_poOvereniEmailu` při odpovědi „už ověřený“ skryje výzvu a ukáže snackbar `r39UzOvereno`.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-8536ff991ef638d8"></a>
### `_AccountPageState.initState`

**ID:** `SYMBOL-8536ff991ef638d8` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:51`

```dart
void initState()
```

Spustí načtení účtové obrazovky.

**Vstupy, výsledek, účinky a meze:** Po super volá _load bez await. Spinner zůstane do jejího závěrečného mounted setState.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-e53a9e2946b76178"></a>
### `_AccountPageState.dispose`

**ID:** `SYMBOL-e53a9e2946b76178` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:57`

```dart
void dispose()
```

Uvolní tři identitní kontroléry.

**Vstupy, výsledek, účinky a meze:** Dispose jména, příjmení a adresy, pak super. Rozběhnuté HTTP Future neruší.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-e7751c644826c883"></a>
### `_AccountPageState._load`

**ID:** `SYMBOL-e7751c644826c883` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:65`

```dart
Future<void> _load()
```

Postupně načte identitní pole profilu a přihlašovací e-mail.

**Vstupy, výsledek, účinky a meze:** GetProfile je první; nenulovou mapu převede přes toString do tří kontrolérů, null ponechá dosavadní text. Chybu zachytí bez UI hlášky. Potom nezávisle getMe a email.toString; chybu také ignoruje. Závěrem u mounted vypne loading. Čtení není souběžné ani transakční a nepřidává úspěch/chybu profilu do stavu.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Z `/auth/me` čte i `email_verified`; jen hodnota typu bool se uloží do `_emailOveren`, jinak `null`.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-8270c1f09de5b3fe"></a>
### `_AccountPageState._load.@setState:1`

**ID:** `SYMBOL-8270c1f09de5b3fe` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:88`

```dart
()
```

Ukončí počáteční načítání účtového formuláře.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=false i po chybách obou čtení. Mounted kontroluje okolní metoda, bez zvláštního error banneru.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-f5928df8ae25314c"></a>
### `_AccountPageState._saveIdentity`

**ID:** `SYMBOL-f5928df8ae25314c` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:91`

```dart
Future<void> _saveIdentity()
```

Odešle všechny tři identitní hodnoty po ořezání okrajových mezer.

**Vstupy, výsledek, účinky a meze:** Validate formuláře, saving=true, pak ProfileRepository.updateProfile s first_name/last_name/address. Prázdné texty jsou skutečně poslané a server je normalizuje na null. Úspěch ukáže zelenou zprávu, chyba červenou s _friendlyError, finally u mounted vypne saving. Neověřuje předchozí úspěch načtení ani neváže vstup na jeho verzi; po chybě načtení může odeslat prázdné náhrady.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-5bfed53a26183f54"></a>
### `_AccountPageState._saveIdentity.@setState:1`

**ID:** `SYMBOL-5bfed53a26183f54` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:94`

```dart
()
```

Zapne indikaci ukládání identity.

**Vstupy, výsledek, účinky a meze:** Saving=true; tím build vypne hlavní tlačítko. Samotná metoda další přímé volání neodmítá.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-1dad4e70fc0fac6c"></a>
### `_AccountPageState._saveIdentity.@setState:2`

**ID:** `SYMBOL-1dad4e70fc0fac6c` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:119`

```dart
()
```

Ukončí indikaci ukládání po úspěchu i chybě.

**Vstupy, výsledek, účinky a meze:** Finally u mounted nastaví saving=false. Není to počítadlo souběžných zápisů.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-6426536a3a147442"></a>
### `_AccountPageState._friendlyError`

**ID:** `SYMBOL-6426536a3a147442` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:123`

```dart
static String _friendlyError(Object e, AppLocalizations l10n)
```

Převede chybu účtového zápisu nebo hesla na text pro tuto obrazovku.

**Vstupy, výsledek, účinky a meze:** U Dio vezme nenulový detail z mapy přes toString nebo neprázdné celé textové tělo. Jinak vrátí myDataErrorConnection, i při mapové message o validaci. Ne-Dio vrací toString. Na rozdíl od serverMessageFrom nemá limit textu, HTML heuristiku ani specializaci souhlasů.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-fc871a3e9dc077d3"></a>
### `_AccountPageState._openChangePassword`

**ID:** `SYMBOL-fc871a3e9dc077d3` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:146`

```dart
Future<void> _openChangePassword()
```

Otevře modal se současným a novým heslem.

**Vstupy, výsledek, účinky a meze:** Await showDialog\<void> nad vlastním context, builder vytvoří _ChangePasswordDialog. Výchozí chování bariéry/routy nemění vlastními parametry; neprovádí změnu hesla sám.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="ui-62492213be187812"></a>
**Otevření dialogu `UI-62492213be187812`** (`showDialog<void>`, `account_page.dart:147`, vlastník `_AccountPageState._openChangePassword`): **Spouštěč:** položka změny hesla na obrazovce Účet (`onTap: _openChangePassword`). **Druh a obsah:** `showDialog<void>` s widgetem `_ChangePasswordDialog`: současné heslo, nové heslo a jeho zopakování se společným přepínačem viditelnosti. **Potvrzení:** dialog sám volá `AccountApiClient.changePassword`; po úspěchu se zavře a ukáže hlášku o změně hesla, chybu ukáže přímo v sobě. **Zrušení:** „Zrušit“ (během odesílání zablokované) nebo klepnutí mimo dialog; metoda `_openChangePassword` jen čeká na zavření a nic dalšího nedělá.

<a id="symbol-2e42786243502a94"></a>
### `_AccountPageState._openChangePassword.@builder:1`

**ID:** `SYMBOL-2e42786243502a94` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:149`

```dart
(_)
```

Vytvoří obsah dialogu změny hesla.

**Vstupy, výsledek, účinky a meze:** Kontextový parametr ignoruje a vrací konstantní _ChangePasswordDialog bez předvyplněných hesel.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-84a2dcbf9db905a8"></a>
### `_AccountPageState.build`

**ID:** `SYMBOL-84a2dcbf9db905a8` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:154`

```dart
Widget build(BuildContext context)
```

Sestaví načítání nebo formulář identity a přihlašovacích údajů.

**Vstupy, výsledek, účinky a meze:** Po loading ukáže tři volitelná pole, readonly email nebo Nedostupné, heslový řádek s pevným maskovacím textem, poznámku soukromí a Uložit účet. E-mailový řádek se při chybě neskrývá, navzdory komentáři u _load. Heslové tečky nejsou načtené heslo. Časově úplný render nebyl proveden.

**Současný kód** (HEAD `472c9978d`): Při `_emailOveren == false` vloží pod e-mail položku `OvereniEmailuPolozka`, která volá `AccountApiClient.resendVerification` a po „už ověřený“ `_poOvereniEmailu` (i ve vydaném APK 1.44.0+58). Barvy poznámky soukromí a šedého textu z tématu jsou v repozitáři, v přeskočeném APK 1.45.0+59 a ve vydaných APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026 (ne v předchozím 1.44.0+58).

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-cef7604a68c4c550"></a>
### `_AccountPageState.build.@validator:1`

**ID:** `SYMBOL-cef7604a68c4c550` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:176`

```dart
(v)
```

Omezí vyplněné jméno na 100 jednotek délky po trim.

**Vstupy, výsledek, účinky a meze:** Null/prázdno povoleno; delší text vrátí accountMaxChars(100). Kontrolér neupravuje; trim proběhne při odeslání.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-f5fcedf669d5f36e"></a>
### `_AccountPageState.build.@validator:2`

**ID:** `SYMBOL-f5fcedf669d5f36e` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:192`

```dart
(v)
```

Omezí příjmení na 100 jednotek délky po trim.

**Vstupy, výsledek, účinky a meze:** Null/prázdno povoleno, překročení lokalizovaná chyba. Neověřuje skutečnou identitu osoby.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-98425c7a09ac7d36"></a>
### `_AccountPageState.build.@validator:3`

**ID:** `SYMBOL-98425c7a09ac7d36` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:209`

```dart
(v)
```

Omezí adresu na 255 jednotek délky po trim.

**Vstupy, výsledek, účinky a meze:** Pole je volitelné a lze je vědomě vymazat. Nevaliduje formát poštovní adresy ani její existenci.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-5ed29d032f9ab222"></a>
### `_SectionHeader`

**ID:** `SYMBOL-5ed29d032f9ab222` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:297`

```dart
class _SectionHeader
```

Vykresluje titulky skupin v účtovém formuláři.

**Vstupy, výsledek, účinky a meze:** StatelessWidget drží title; nemá akce ani stav dat a neslouží jako navigace.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-c3e7d7236a929aca"></a>
### `_SectionHeader.new`

**ID:** `SYMBOL-c3e7d7236a929aca` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:298`

```dart
const _SectionHeader(this.title)
```

Převezme text sekce.

**Vstupy, výsledek, účinky a meze:** Povinný poziční String title pouze uloží; bez I/O.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-f5d6b1fe22dfb5a7"></a>
### `_SectionHeader.build`

**ID:** `SYMBOL-f5d6b1fe22dfb5a7` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:301`

```dart
Widget build(BuildContext context)
```

Upraví vzhled názvu sekce podle tématu.

**Vstupy, výsledek, účinky a meze:** Vrací Padding a Text s titleSmall, primary barvou, w700 a letterSpacing0.5. Neovlivňuje validaci či ukládání.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-d40596c53364f3ac"></a>
### `_ChangePasswordDialog`

**ID:** `SYMBOL-d40596c53364f3ac` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:317`

```dart
class _ChangePasswordDialog
```

Odděluje dočasné vstupy změny hesla od profilu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget se třemi kontroléry ve stavu. Hesla nejsou předvyplněna ze serveru ani místního biometrického úložiště. Po úspěchu žádá zavření a zprávu.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-207ae3e265b10120"></a>
### `_ChangePasswordDialog.new`

**ID:** `SYMBOL-207ae3e265b10120` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:320`

```dart
const _ChangePasswordDialog()
```

Vytvoří konstantní prázdný heslový dialog.

**Vstupy, výsledek, účinky a meze:** Bez parametrů či I/O; vstupní hesla vzniknou až ve stavu.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-d6b66c113e2a5fe6"></a>
### `_ChangePasswordDialog.createState`

**ID:** `SYMBOL-d6b66c113e2a5fe6` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:322`

```dart
State<_ChangePasswordDialog> createState()
```

Vytvoří stav pro současné, nové a opakované heslo.

**Vstupy, výsledek, účinky a meze:** Vrací nový _ChangePasswordDialogState s obscure=true, submitting=false a error=null.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-4f1d77bc8fed16df"></a>
### `_ChangePasswordDialogState`

**ID:** `SYMBOL-4f1d77bc8fed16df` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:326`

```dart
class _ChangePasswordDialogState
```

Řídí validaci, zobrazení hesel a serverový požadavek změny.

**Vstupy, výsledek, účinky a meze:** FormKey, tři kontroléry a obscure/submitting/error. Jedna obscure volba platí všem polím; neudržuje serverovou relaci a po změně neaktualizuje uložené biometrické credentials.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-5ef3d3588f8edcf6"></a>
### `_ChangePasswordDialogState.dispose`

**ID:** `SYMBOL-5ef3d3588f8edcf6` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:335`

```dart
void dispose()
```

Uvolní tři heslové kontroléry.

**Vstupy, výsledek, účinky a meze:** Současné, nové a potvrzení dispose, potom super. Neodesílá změnu a neruší již odeslaný požadavek.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-6b3f508a5646d10b"></a>
### `_ChangePasswordDialogState._submit`

**ID:** `SYMBOL-6b3f508a5646d10b` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:343`

```dart
Future<void> _submit()
```

Po lokální validaci požádá AccountApiClient o změnu hesla.

**Vstupy, výsledek, účinky a meze:** Nejprve smaže error, při neplatném formuláři se vrátí. Jinak submitting=true, odešle přesné current/new texty. U mounted úspěchu zachytí ScaffoldMessenger před Navigator.pop a potom ukáže zelenou zprávu. Catch u mounted zobrazí _friendlyError a odemkne tlačítka. Nemá finally úspěšného resetu busy, protože dialog opouští; nemá in-method guard ani timeout.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-50b643ca3f27a527"></a>
### `_ChangePasswordDialogState._submit.@setState:1`

**ID:** `SYMBOL-50b643ca3f27a527` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:344`

```dart
()
```

Vyčistí starou serverovou chybu před novou validací.

**Vstupy, výsledek, účinky a meze:** Error=null i pokud následná validace formulář odmítne.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-bb7293ab8954e52e"></a>
### `_ChangePasswordDialogState._submit.@setState:2`

**ID:** `SYMBOL-bb7293ab8954e52e` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:347`

```dart
()
```

Označí zahájenou změnu hesla.

**Vstupy, výsledek, účinky a meze:** Submitting=true vypne dvě dialogová tlačítka v build; sám nezamyká všechny možné přímé invokace.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-edb97123af13fb76"></a>
### `_ChangePasswordDialogState._submit.@setState:3`

**ID:** `SYMBOL-edb97123af13fb76` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:365`

```dart
()
```

Zobrazí selhání změny hesla a obnoví ovládání.

**Vstupy, výsledek, účinky a meze:** Error přes _AccountPageState._friendlyError, submitting=false. Okolní catch ověřil mounted; obnovu relace neprovádí.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-2a58095f391c69b9"></a>
### `_ChangePasswordDialogState.build`

**ID:** `SYMBOL-2a58095f391c69b9` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:372`

```dart
Widget build(BuildContext context)
```

Sestaví tři heslová pole, přepínač viditelnosti a Zrušit/Změnit.

**Vstupy, výsledek, účinky a meze:** Všechna pole sdílí obscure. Loading vypne akční tlačítka; pole a přepínač viditelnosti tímto kódem nejsou disabled. UI neomezuje maximální délku 128 serverové politiky.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-aa7c3cc674e38014"></a>
### `_ChangePasswordDialogState.build.@validator:1`

**ID:** `SYMBOL-aa7c3cc674e38014` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:390`

```dart
(v)
```

Vyžádá současné heslo.

**Vstupy, výsledek, účinky a meze:** Null/prázdno odmítá, mezery dovolí a netrimuje; správnost ověří server.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-6d39b8df84a182c8"></a>
### `_ChangePasswordDialogState.build.@onPressed:1`

**ID:** `SYMBOL-6d39b8df84a182c8` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:406`

```dart
()
```

Přepne viditelnost všech heslových polí.

**Vstupy, výsledek, účinky a meze:** Volá setState s inverzí obscure. Nezmění obsah kontrolérů ani jej neposílá.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-3792e41495a2673f"></a>
### `_ChangePasswordDialogState.build.@onPressed:1.@setState:1`

**ID:** `SYMBOL-3792e41495a2673f` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:406`

```dart
()
```

Invertuje příznak maskování hesel.

**Vstupy, výsledek, účinky a meze:** Obscure=!obscure; protože build čte stejný příznak pro tři pole, mění se jejich maskování společně.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-299b13991b40713b"></a>
### `_ChangePasswordDialogState.build.@validator:2`

**ID:** `SYMBOL-299b13991b40713b` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:409`

```dart
(v)
```

Vyžádá nové heslo nejméně 8 jednotek String a odlišné od zadaného současného.

**Vstupy, výsledek, účinky a meze:** Null/krátké vrací accountPasswordTooShort, přesná shoda accountPasswordMustDiffer. Neověřuje maximum ani blocklist a heslo netrimuje.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-93a79aa8e430ba8f"></a>
### `_ChangePasswordDialogState.build.@validator:3`

**ID:** `SYMBOL-93a79aa8e430ba8f` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:427`

```dart
(v)
```

Zkontroluje shodu potvrzení s novým heslem.

**Vstupy, výsledek, účinky a meze:** Vstup v porovná přesně s new controller; neshoda resetPasswordMismatch. Potvrzení není v HTTP payloadu.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

<a id="symbol-c9cb2e74091dc413"></a>
### `_ChangePasswordDialogState.build.@callback:1`

**ID:** `SYMBOL-c9cb2e74091dc413` · **Umístění:** `mobile/lib/presentation/pages/account/account_page.dart:443`

```dart
()
```

Zavře dialog tlačítkem Zrušit.

**Vstupy, výsledek, účinky a meze:** Navigator.pop se předá jen když není submitting. Samotné zavření nevrací už provedenou serverovou změnu.

**Souvislosti:** [Účtová identita a heslo](../../technika/ucet-identita-heslo.md), [profil a jeho serverový zápis](../../technika/profil-a-mereni.md).

### Household doplnění existujících karet Účtu

`_AccountPageState._load` na řádcích 58–80 vedle profilu/e-mailu čte `is_admin` z `/auth/me`; pouze bool uloží, jiný tvar nebo chyba ponechá null. `_AccountPageState.build` na řádcích 135–269 přidává sekci Domácnost a `PozvankyDomacnostiPolozka(jeSpravce: _jeSpravce)`. Null role záměrně dovolí route ukázat a případné 403 přeloží stránka. Viditelnost není přístup k datům ani autorizační brána.

