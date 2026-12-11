# Reference připojení ChatGPT, loga a navigace

[Reference](../README.md) · [Obrazovky a souvislosti](../../technika/chatgpt-obrazovky.md) · [Uživatelský postup](../../uzivatel/pripojeni-chatgpt.md)

43 karet tří celých modulů; od RUN10 (13. 11. 2026) přibyla 44. karta [`bezFabuNaCeste`](#symbol-ac63d1716a79c686) v modulu `nad_spodni_listou.dart`, popsaná jen ze zdroje. Vybrané řídicí funkce a celé moduly loga a navigace mají 50 izolovaných kontrol. Výslovné náhrady widgetů, kontextu, dialogu, navigátoru, plátna a SIWC; žádný skutečný Flutter render, účet, přihlášení nebo odhlášení.

## Modul `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart`

<a id="symbol-b84002cbf0f12c92"></a>
### `_otevritVychozi`

**ID:** `SYMBOL-b84002cbf0f12c92` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:33`

```dart
Future<bool> _otevritVychozi(Uri url)
```

Otevře předanou adresu ve vnější aplikaci.

**Vstupy, výsledek, účinky a meze:** Deleguje launchUrl s externalApplication a vrací jeho bool; nevyhodnocuje úspěch a nepolyká výjimku. Volá jej obal správy využití.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-878aa0cb96ee3cd2"></a>
### `otevritSpravovatVyuziti`

**ID:** `SYMBOL-878aa0cb96ee3cd2` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:36`

```dart
Future<void> otevritSpravovatVyuziti([OtevritOdkaz? otevrit])
```

Pokusí se otevřít přehled využití ChatGPT.

**Vstupy, výsledek, účinky a meze:** Použije předaný opener nebo výchozí s adresou z AsistentKonstanty. False výsledek ignoruje, každou výjimku zachytí a vrátí bez informace volajícímu. Neposkytuje vlastní hlášku, kopírování odkazu nebo opakování.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d11e0957d4b28502"></a>
### `textSiwcDuvodu`

**ID:** `SYMBOL-d11e0957d4b28502` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:47`

```dart
String textSiwcDuvodu(AppLocalizations l10n, SiwcDuvod d)
```

Přeloží každý z20SIWC důvodů do lokalizované věty.

**Vstupy, výsledek, účinky a meze:** Úplný switch vrací konkrétní u5Siwc klíč. Nevyhodnocuje skutečnou příčinu ani dodatečné informace; silná tvrzení některých textů, například o smazání uloženého profilu, jsou text UI, ne samostatný důkaz úspěšného výmazu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a6e3e53474119476"></a>
### `ukazatUvitaniJednou`

**ID:** `SYMBOL-a6e3e53474119476` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:74`

```dart
Future<bool> ukazatUvitaniJednou(
  BuildContext context,
  SiwcSluzba sluzba, {
  OtevritOdkaz? otevrit,
})
```

Ukáže vysvětlení čerpání plánu a zapamatuje jeho zobrazení.

**Vstupy, výsledek, účinky a meze:** Globální _uvitaniBezi zabrání souběžnému dialogu napříč voláními. Čtení profilu selže → false; bez profilu, již zobrazené uvítání či odpojený context → false. Jinak čeká na dialog s barrierDismissible=false a pak uloží uvitaniZobrazeno=true; chybu uložení ignoruje a přesto vrátí true. Chyba dialogu se šíří, finally vždy uvolní guard. Samotný helper nekontroluje token/scope, to dělají jeho volající. Po zavření dialogu znovu neověří účet; pozdní uložení může označit nový profil.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="ui-00fcae859b5c68b1"></a>
**Otevření dialogu `UI-00fcae859b5c68b1`** (`showDialog<void>`, `chatgpt_sekce.dart:93`, vlastník `ukazatUvitaniJednou`): Jednorázové uvítání asistenta ChatGPT, které nejde zavřít klepnutím mimo (`barrierDismissible: false`). Ukazuje logo, titulek a vysvětlení čerpání plánu; tlačítko `u5ManageUsage` otevře správu využití a okno nechá otevřené, `u5WelcomeOk` ho zavře. Po zavření se uloží `uvitaniZobrazeno=true`; když se to nepovede, ukáže se okno příště znovu.

<a id="symbol-e33448015b0eac95"></a>
### `ukazatUvitaniJednou.@builder:1`

**ID:** `SYMBOL-e33448015b0eac95` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:96`

```dart
(ctx)
```

Vytvoří obsah uvítacího dialogu.

**Vstupy, výsledek, účinky a meze:** AlertDialog s32px logem, titulkem, vysvětlením a akcemi Spravovat využití/Rozumím. Obsah je prostý Text. Zákaz zavření klepnutím mimo dialog není sám zákaz systémového návratu; PopScope tu není. Render nebyl ověřen.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a3798e3b77b94287"></a>
### `ukazatUvitaniJednou.@builder:1.@onPressed:1`

**ID:** `SYMBOL-a3798e3b77b94287` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:107`

```dart
()
```

Z uvítání otevře správu využití.

**Vstupy, výsledek, účinky a meze:** Spustí opener bez čekání; dialog tím sám nezavře a výsledek se uživateli samostatně nezobrazuje.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-abac857632342cc6"></a>
### `ukazatUvitaniJednou.@builder:1.@onPressed:2`

**ID:** `SYMBOL-abac857632342cc6` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:112`

```dart
()
```

Zavře uvítací dialog tlačítkem Rozumím.

**Vstupy, výsledek, účinky a meze:** Navigator.pop dialogového kontextu. Flag zobrazení ukládá až pokračování ukazatUvitaniJednou. Žádné udělení oprávnění ChatGPT ani potvrzení výživových údajů.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d5cbb2828bb26302"></a>
### `ContinueWithChatGptButton`

**ID:** `SYMBOL-d5cbb2828bb26302` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:129`

```dart
class ContinueWithChatGptButton
```

Sdílené přihlašovací tlačítko s logem a názvem ChatGPT.

**Vstupy, výsledek, účinky a meze:** Předaný nullable callback řídí dostupnost; barvy černá/bílá se volí podle světlosti tématu. Komponenta nezahajuje OAuth sama a její vykreslení neprokazuje soulad s aktuálními pravidly značky.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-c7485dcc0d262e0a"></a>
### `ContinueWithChatGptButton.new`

**ID:** `SYMBOL-c7485dcc0d262e0a` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:135`

```dart
const ContinueWithChatGptButton({super.key, required this.onPressed})
```

Převezme callback pro kliknutí.

**Vstupy, výsledek, účinky a meze:** OnPressed je povinný parametr, ale může být null pro zakázání. Volitelný Key; žádné další účinky.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d221fa8e103bc49e"></a>
### `ContinueWithChatGptButton.build`

**ID:** `SYMBOL-d221fa8e103bc49e` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:142`

```dart
Widget build(BuildContext context)
```

Sestaví 48px vysoké tlačítko přes dostupnou šířku.

**Vstupy, výsledek, účinky a meze:** Tmavé téma → bílé pozadí/černý obsah, světlé opačně; StadiumBorder, logo a lokalizační text u5ContinueWithChatgpt, který v českém ARB zní Continue with ChatGPT. Předá callback do FilledButton. Barvy nejsou akcentem aplikace. Statická revize bez Flutter renderu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a16537fda66e3522"></a>
### `ChatGptSekce`

**ID:** `SYMBOL-a16537fda66e3522` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:174`

```dart
class ChatGptSekce
```

Zařazuje správu přihlášení ChatGPT do Nastavení.

**Vstupy, výsledek, účinky a meze:** Stavový widget s volitelnou náhradou SiwcSluzba a openeru odkazů. Používá se v hlavním Nastavení i na samostatné stránce z asistenta.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-44a431d4cb1094f7"></a>
### `ChatGptSekce.new`

**ID:** `SYMBOL-44a431d4cb1094f7` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:176`

```dart
const ChatGptSekce({super.key, this.sluzba, this.otevritOdkaz})
```

Převezme závislosti sekce nebo ponechá výchozí.

**Vstupy, výsledek, účinky a meze:** Null služba se později nahradí GetIt singletonem; opener se předává do správy využití a uvítání. Konstruktor nic nenačítá.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f2ee4c4822932bde"></a>
### `ChatGptSekce.createState`

**ID:** `SYMBOL-f2ee4c4822932bde` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:182`

```dart
State<ChatGptSekce> createState()
```

Vytvoří řídicí stav jedné vložené sekce.

**Vstupy, výsledek, účinky a meze:** Nová _ChatGptSekceState; vlastní Cubit může existovat současně s Cubitem jiné zobrazené sekce, služba je sdílená.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5510471b90bcdffa"></a>
### `_ChatGptSekceState`

**ID:** `SYMBOL-5510471b90bcdffa` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:186`

```dart
class _ChatGptSekceState
```

Napojí sekci na vlastní SIWC Cubit.

**Vstupy, výsledek, účinky a meze:** Lazy služba z widgetu/GetIt, vlastní SiwcCubit. Init načítá stav; dispose zavírá Cubit bez čekání, ale výslovně neruší probíhající OAuth ve službě. Zobrazení vychází z emitovaných stavů.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8dfb84d53847ae11"></a>
### `_ChatGptSekceState.initState`

**ID:** `SYMBOL-8dfb84d53847ae11` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:190`

```dart
void initState()
```

Zahájí načtení přihlášení při otevření sekce.

**Vstupy, výsledek, účinky a meze:** Po super spustí _cubit.nacist bez čekání a bez vlastního catch. Nezahajuje automatické nové přihlášení.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-50cd580437cb7be9"></a>
### `_ChatGptSekceState.dispose`

**ID:** `SYMBOL-50cd580437cb7be9` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:196`

```dart
void dispose()
```

Ukončí poslouchání místního Cubitu při odstranění sekce.

**Vstupy, výsledek, účinky a meze:** Unawaited close a super.dispose; nevolá _cubit.zrusit ani službu odhlášení. Samotný odchod není roven stisknutí Zrušit přihlášení.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-80c5afabd670a617"></a>
### `_ChatGptSekceState._odhlasit`

**ID:** `SYMBOL-80c5afabd670a617` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:202`

```dart
Future<void> _odhlasit()
```

Po odhlášení ukáže hlášku podle potvrzení revokace.

**Vstupy, výsledek, účinky a meze:** Před await zachytí lokalizaci a případný ScaffoldMessenger. Po _cubit.odhlasit použije posledniOdhlaseni.odvolaniPotvrzeno nebo false a zobrazí potvrzený či nepotvrzený text. Nemá catch ani následnou kontrolu mounted; chyba nacist z Cubitu přeskočí snackbar. Text pro false obsahuje tvrzení Odhlášeno v telefonu, které při chybě místního uložení nelze obecně potvrdit; viz dřívější nález 358.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-2d8ec4a034ea6cac"></a>
### `_ChatGptSekceState.build`

**ID:** `SYMBOL-2d8ec4a034ea6cac` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:216`

```dart
Widget build(BuildContext context)
```

Rozdělí sekci podle stavu přihlášení a poslouchá přechod po loginu.

**Vstupy, výsledek, účinky a meze:** BlocConsumer s explicitním Cubitem; nadpis z ARB uppercase, barva akcentu. Přihlašování, přihlášení, nepřihlášení i chyba mají samostatné widgety. Token se ve stavu/UI nepřenáší.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-7d386035a6b2d042"></a>
### `_ChatGptSekceState.build.@listenWhen:1`

**ID:** `SYMBOL-7d386035a6b2d042` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:221`

```dart
(p, c)
```

Omezí reakci pro uvítání na dokončení přihlašování.

**Vstupy, výsledek, účinky a meze:** True jen při předchozím SiwcPrihlasuje a novém SiwcPrihlaseno. Pouhé startovní nacist přihlášeného profilu tento přechod nesplňuje.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-38220cf74aa8279e"></a>
### `_ChatGptSekceState.build.@listener:1`

**ID:** `SYMBOL-38220cf74aa8279e` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:222`

```dart
(context, stav)
```

Po úspěšném přihlášení s oprávněním zkusí ukázat uvítání.

**Vstupy, výsledek, účinky a meze:** Je-li stav přihlášený a asistentPovolen, zavolá ukazatUvitaniJednou bez čekání. Další duplicitní dialog chrání globální helper; listener sám chybu dialogu nezachytí.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-5adc9220ba4a383f"></a>
### `_ChatGptSekceState.build.@builder:1`

**ID:** `SYMBOL-5adc9220ba4a383f` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:229`

```dart
(context, stav)
```

Sestaví titul a obsah odpovídající SIWC stavu.

**Vstupy, výsledek, účinky a meze:** Prihlasuje → čekání/zrušení; Prihlaseno → údaje/plán/odhlášení; Neprihlaseno či ChybaStav → vysvětlení a login. Chybový kod/duvod se předají do nepřihlášené větve. Žádná změna profilu při sestavení.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-83cbb3a4b0048ac6"></a>
### `_ChatGptSekceState._prihlasuje`

**ID:** `SYMBOL-83cbb3a4b0048ac6` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:264`

```dart
List<Widget> _prihlasuje(AppLocalizations l10n)
```

Zobrazí probíhající přihlášení a možnost zrušení.

**Vstupy, výsledek, účinky a meze:** Spinner, text Čekám na přihlášení v prohlížeči… a tlačítko Zrušit přihlášení. Neobsahuje vlastní odpočet, načítání ani časovač.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6cad1e86edda063c"></a>
### `_ChatGptSekceState._prihlasuje.@onPressed:1`

**ID:** `SYMBOL-6cad1e86edda063c` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:279`

```dart
()
```

Předá explicitní zrušení přihlášení Cubitu.

**Vstupy, výsledek, účinky a meze:** Unawaited _cubit.zrusit; stav a další uklízení určuje Cubit/služba.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d0f8bef8f87803cc"></a>
### `_ChatGptSekceState._prihlaseno`

**ID:** `SYMBOL-d0f8bef8f87803cc` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:284`

```dart
List<Widget> _prihlaseno(AppLocalizations l10n, SiwcPrihlaseno s)
```

Ukáže známý účet, plán a správu připojení.

**Vstupy, výsledek, účinky a meze:** Neprázdný email ve větě Přihlášený účet; jinak obecné přihlášení. Nenull/neprázdný plan se ukáže, hodnoty se zde netrimují. Vždy informace o plánu, odhadu a akce využití/odhlášení. Pokud chybí oprávnění, přidá vysvětlení a přihlašovací tlačítko. Nemá přepínač zapnout/vypnout asistenta.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-ae4b6c897d142ffd"></a>
### `_ChatGptSekceState._prihlaseno.@onPressed:1`

**ID:** `SYMBOL-ae4b6c897d142ffd` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:327`

```dart
()
```

Znovu zahájí login při chybějícím oprávnění.

**Vstupy, výsledek, účinky a meze:** Unawaited _cubit.prihlasit; neobchází scope a nemění jeho hodnotu v UI.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a5781e5ec0816406"></a>
### `_ChatGptSekceState._prihlaseno.@onPressed:2`

**ID:** `SYMBOL-a5781e5ec0816406` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:337`

```dart
()
```

Z přihlášené sekce otevře správu využití.

**Vstupy, výsledek, účinky a meze:** Unawaited společný helper; jeho false/exception se uživateli nedává jako vlastní chyba.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-96999f890774041a"></a>
### `_ChatGptSekceState._prihlaseno.@onPressed:3`

**ID:** `SYMBOL-96999f890774041a` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:344`

```dart
()
```

Zahájí odhlášení tlačítkem Odhlásit.

**Vstupy, výsledek, účinky a meze:** Unawaited _odhlasit bez potvrzovacího dialogu a bez místního stavu disabled při odhlašování. Skutečné tokenové a místní účinky řeší služba.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8c28a092e889a10a"></a>
### `_ChatGptSekceState._neprihlaseno`

**ID:** `SYMBOL-8c28a092e889a10a` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:352`

```dart
List<Widget> _neprihlaseno(
    AppLocalizations l10n,
    SiwcDuvod? duvod,
    String? kod,
  )
```

Vysvětlí nepřihlášení či chybu a nabídne pokračování.

**Vstupy, výsledek, účinky a meze:** Volitelný duvod a v jeho větvi kod; při jinyUcet také Zapomenout uložený účet. Vždy login tlačítko, vysvětlení asistenta a odhadu. Kod bez duvodu se nezobrazuje. Akce zapomenout není obecné tlačítko pro každý odhlášený profil.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-50a43a847a432fa4"></a>
### `_ChatGptSekceState._neprihlaseno.@onPressed:1`

**ID:** `SYMBOL-50a43a847a432fa4` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:374`

```dart
()
```

Při konfliktu identity zapomene uložený ChatGPT profil.

**Vstupy, výsledek, účinky a meze:** Unawaited _cubit.zapomenout; bez dalšího potvrzení v této obrazovce. Profil/tokenové důsledky a chyby popisuje služba SIWC.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8bab62f5346d492c"></a>
### `_ChatGptSekceState._neprihlaseno.@onPressed:2`

**ID:** `SYMBOL-8bab62f5346d492c` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:381`

```dart
()
```

Spustí login z nepřihlášeného nebo chybového stavu.

**Vstupy, výsledek, účinky a meze:** Deleguje Cubitu bez čekání v callbacku. Opakovaný souběh loginu chrání Cubit, nikoli tato lambda.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e9e5beb90354b34e"></a>
### `ChatGptNastaveniPage`

**ID:** `SYMBOL-e9e5beb90354b34e` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:394`

```dart
class ChatGptNastaveniPage
```

Nabízí samostatnou stránku se stejnou přihlašovací sekcí.

**Vstupy, výsledek, účinky a meze:** Použije se z asistenta místo nutnosti procházet celé Nastavení. Volitelné služba a opener dovolují stejné řízení i ověření.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-f7b6ee65e10fc9c1"></a>
### `ChatGptNastaveniPage.new`

**ID:** `SYMBOL-f7b6ee65e10fc9c1` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:398`

```dart
const ChatGptNastaveniPage({super.key, this.sluzba, this.otevritOdkaz})
```

Převezme případné náhrady služby a otevírání odkazů.

**Vstupy, výsledek, účinky a meze:** Volitelné Key/sluzba/otevritOdkaz, nic nevykonává.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-a19ba61a4800ec80"></a>
### `ChatGptNastaveniPage.build`

**ID:** `SYMBOL-a19ba61a4800ec80` · **Umístění:** `mobile/lib/presentation/pages/settings/chatgpt_sekce.dart:403`

```dart
Widget build(BuildContext context)
```

Sestaví stránku Nastavení obsahující jen ChatGPT sekci.

**Vstupy, výsledek, účinky a meze:** Scaffold s lokalizovaným settingsTitle, SafeArea a ListView s24px spodním odsazením. ChatGptSekce dostane předané závislosti. Samotný návrat do asistenta řeší volající navigace.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/widgets/chatgpt_logo.dart`

<a id="symbol-a84b09d874ec2819"></a>
### `chatGptLogoPath`

**ID:** `SYMBOL-a84b09d874ec2819` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:22`

```dart
Path chatGptLogoPath()
```

Vytvoří vektorovou cestu znaku použitou v tlačítku a uvítání.

**Vstupy, výsledek, účinky a meze:** 118 příkazů M/C/L/Z a8uzavřených kontur v souřadnicích viewBox21×21. Původní spuštěné příkazy porovnány s oběma uloženými SVG při toleranci 1e−9; geometrie shodná. Nový objekt Path při každém přímém volání, bez sítě a souborového zápisu. Nejde o ověření online původu, licence ani pravidel značky.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-8998fd45de37a867"></a>
### `ChatGptLogoPainter`

**ID:** `SYMBOL-8998fd45de37a867` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:145`

```dart
class ChatGptLogoPainter
```

Vykreslí sdílenou cestu jednotným měřítkem.

**Vstupy, výsledek, účinky a meze:** Uchovává barvu; cesta je static final vytvořená jednou. U6 používá kratší rozměr plátna a vystředění, takže rozdílná šířka/výška logo samy nedeformují.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-6b0edd8ec6890b71"></a>
### `ChatGptLogoPainter.new`

**ID:** `SYMBOL-6b0edd8ec6890b71` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:148`

```dart
ChatGptLogoPainter(this.color)
```

Převezme barvu loga.

**Vstupy, výsledek, účinky a meze:** Nemá vlastní validaci povolených barev; volající tlačítko volí černou/bílou, uvítání používá onSurface tématu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-d87f09c1a5f4a0ed"></a>
### `ChatGptLogoPainter.paint`

**ID:** `SYMBOL-d87f09c1a5f4a0ed` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:153`

```dart
void paint(Canvas canvas, Size size)
```

Vystředí a nakreslí logo bez změny poměru stran.

**Vstupy, výsledek, účinky a meze:** S=min(width,height)/21; dx=(width−21s)/2 a dy=(height−21s)/2. Save→translate→scale(s,s)→drawPath s barvou→restore. Nulová kratší strana vede na nulové měřítko. Ověřeno proti záznamovému Canvasu včetně nečtvercových rozměrů; skutečný raster/render neproveden.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-b8343c7497c917b1"></a>
### `ChatGptLogoPainter.shouldRepaint`

**ID:** `SYMBOL-b8343c7497c917b1` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:170`

```dart
bool shouldRepaint(ChatGptLogoPainter oldDelegate)
```

Vyžádá překreslení při změně barvy.

**Vstupy, výsledek, účinky a meze:** Porovnává oldDelegate.color != color; samotné rozměry tohoto rozhodnutí nejsou vstupem. Žádné jiné účinky.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e9793cbbdcf57b00"></a>
### `ChatGptLogo`

**ID:** `SYMBOL-e9793cbbdcf57b00` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:175`

```dart
class ChatGptLogo
```

Vloží znak jako čtvercový widget v dané barvě.

**Vstupy, výsledek, účinky a meze:** Default size 21; Center s faktory 1 brání přenesení roztahované šířky rodiče přímo na vnitřní čtverec. Skutečná omezení rodiče stále určuje Flutter.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-e3becf9c1c83e100"></a>
### `ChatGptLogo.new`

**ID:** `SYMBOL-e3becf9c1c83e100` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:183`

```dart
const ChatGptLogo({super.key, required this.color, this.size = 21})
```

Převezme barvu a požadovanou velikost čtverce.

**Vstupy, výsledek, účinky a meze:** Povinná color, size default 21, volitelný Key. Neověřuje kladnost size a nenačítá SVG za běhu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-81ea19007084bc4c"></a>
### `ChatGptLogo.build`

**ID:** `SYMBOL-81ea19007084bc4c` · **Umístění:** `mobile/lib/presentation/widgets/chatgpt_logo.dart:188`

```dart
Widget build(BuildContext context)
```

Zabalí malované logo do vycentrovaného čtverce.

**Vstupy, výsledek, účinky a meze:** Center(widthFactor:1,heightFactor:1)→SizedBox.square(dimension:size)→CustomPaint s novým painterem. Strom kontrolován v explicitním nosiči, není to důkaz skutečného rozložení dialogu v telefonu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/widgets/nad_spodni_listou.dart`

<a id="symbol-ac63d1716a79c686"></a>
### `bezFabuNaCeste`

**ID:** `SYMBOL-ac63d1716a79c686` · **Umístění:** `mobile/lib/presentation/widgets/nad_spodni_listou.dart:35`

```dart
bool bezFabuNaCeste(String cesta)
```

Rozhodne, zda shell na dané cestě vynechá plovoucí plus (obrazovky darování dat).

**Vstupy, výsledek, účinky a meze:** Vrací true pro přesně `/donation` a pro každou cestu začínající `/donation/`, jinak false; porovnání rozlišuje velikost písmen, takže `/donations` nevyhoví. Router ji volá v builderu shellu se `state.uri.path` a výsledek předá jako `MainScaffold.bezFabu`. Podle komentáře modulu podstránky otevřené přes `Navigator.push` adresu `/donation…` nemění; funkce to sama nezjišťuje. Je to čistá funkce bez vedlejších účinků a alarmů ani výpočtu dávky se netýká.

**Souvislosti:** [Hlavní rámec](hlavni-ramec.md#symbol-f10eafdba2c6d75f) čte výsledek jako `MainScaffold.bezFabu`; [směrování](smerovani-aplikace.md#symbol-0c3332aa6941b1f8) ho počítá v builderu shellu. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-eb228b21a35f360e"></a>
### `fabMimoKlavesnici`

**ID:** `SYMBOL-eb228b21a35f360e` · **Umístění:** `mobile/lib/presentation/widgets/nad_spodni_listou.dart:39`

```dart
Widget? fabMimoKlavesnici(BuildContext context, Widget fab)
```

Skryje tlačítko shellu, pokud systém hlásí spodní překryv.

**Vstupy, výsledek, účinky a meze:** MediaQuery.viewInsetsOf(context).bottom>0 vrací null; jinak vrátí původní widget. Signálem je právě spodní inset, ne obecná detekce jakékoli klávesnice. Lištu samo nemění a po změně vstupu jej přepočítá volající build.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

<a id="symbol-064ed6da259c2403"></a>
### `otevritPresCelouObrazovku`

**ID:** `SYMBOL-064ed6da259c2403` · **Umístění:** `mobile/lib/presentation/widgets/nad_spodni_listou.dart:43`

```dart
Future<T?> otevritPresCelouObrazovku<T>(
  BuildContext context,
  WidgetBuilder builder,
)
```

Otevře podstránku na kořenovém navigátoru nad lištou a centrálním tlačítkem.

**Vstupy, výsledek, účinky a meze:** Povinný context a WidgetBuilder, obecný typ výsledku T. Navigator.of(rootNavigator:true).push(MaterialPageRoute\<T>) vrací Future<T?> z následného pop. Builder zpracovává route, helper nepřepisuje výsledek ani neprovádí vlastní back handler. Ověřeno s náhradou navigátoru, bez skutečného Flutter stromu.

**Souvislosti:** [Technický průchod obrazovkami](../../technika/chatgpt-obrazovky.md) spojuje uvítání, stav Cubitu, správu využití, odhlášení, logo a navigaci. [Služba SIWC](../../technika/chatgpt-prihlaseni.md) spravuje profil; asistent připojení používá. Dostupnost změn vymezuje [evidence vydání](../../zmeny/vydani.md).

