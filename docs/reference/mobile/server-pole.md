# Pole Server: widget, akce a potvrzení

[Reference implementace](../README.md) · [Technický výklad](../../technika/adresa-serveru-a-ladici-mobil.md) · [Přihlašovací obrazovka](prihlaseni-obrazovka.md) · [Síťová vrstva](sitova-vrstva.md) · [Místní databáze](mistni-databaze.md)

Zdroj: `mobile/lib/presentation/pages/auth/server_pole.dart`, ručně staticky ověřený 29. října 2026. Přesné otisky a časová osa jsou v pracovní evidenci. Úplná ruční statická inventura vlastních tříd, výčtů, konstruktorů, metod, getterů, helperů a callbacků; Dart analyzer, AST ani parser nebyl spuštěn.

## Modul `mobile/lib/presentation/pages/auth/server_pole.dart`

<a id="symbol-b8e516f5905fec71"></a>
### `ServerPole`

**ID:** `SYMBOL-b8e516f5905fec71` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:23–36`

```dart
class ServerPole extends StatefulWidget
```

Zobrazuje current server a umožňuje bezpečnou změnu v odhlášeném UI.

**Vstupy:** Konstruktor přijímá key, zakazano a `skenujQr` (`@visibleForTesting`, `Future<String?> Function(BuildContext)?`; `null` = skener ZXing `ServerQrSkenerPage`).

**Výsledek:** StatefulWidget.

**Účinky:** Vlastní stav v _ServerPoleState.

**Chyby a meze:** Sám neověřuje, že stránka je odhlášená; spoléhá na umístění v LoginPage.

**Souvislosti:** Je vložen v LoginPage nad formulářem.

<a id="symbol-6dbc0ee640bd4bf0"></a>
### `ServerPole.new`

**ID:** `SYMBOL-6dbc0ee640bd4bf0` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:24–24`

```dart
const ServerPole({super.key, this.zakazano = false, this.skenujQr})
```

Vytvoří pole serveru s volitelným zákazem ovládání.

**Vstupy:** Widget key, bool zakazano a nepovinný testovací `skenujQr`.

**Výsledek:** Const widget.

**Účinky:** Žádné.

**Chyby a meze:** zakazano pouze vypíná UI během loginu, nechrání přímé volání logiky.

**Souvislosti:** LoginPage předává _loading.

<a id="symbol-fe641eeb0877ddbb"></a>
### `ServerPole.createState`

**ID:** `SYMBOL-fe641eeb0877ddbb` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:34–35`

```dart
@override
State<ServerPole> createState()
```

Vytvoří soukromý stav widgetu.

**Vstupy:** Bez parametrů.

**Výsledek:** Nový _ServerPoleState.

**Účinky:** Alokuje stav.

**Chyby a meze:** Žádné vlastní ošetření.

**Souvislosti:** Standardní Flutter lifecycle.

<a id="symbol-cbb25dfc6f2b5b2b"></a>
### `_ServerPoleState`

**ID:** `SYMBOL-cbb25dfc6f2b5b2b` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:38–342`

```dart
class _ServerPoleState extends State<ServerPole>
```

Drží editor adresy, průběh operace, chybu, počet blokátorů a cílový origin.

**Vstupy:** Stav je vytvořen ServerPole.createState.

**Výsledek:** Flutter State.

**Účinky:** Vlastní TextEditingController a spouští databázové/exportní/karanténní akce.

**Chyby a meze:** Souběh je omezen UI příznakem _pracuji; některé asynchronní chyby propagují.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Přibyla metoda `_nacistQr` (vlastní karta `SYMBOL-dd6767d64911a6a7`): naskenovaný text projde `adresaServeruZQr`. Tajemství nebo cesta v QR, nepovolená adresa či jiný obsah skončí chybou u pole. Platnou adresu člověk potvrdí v dialogu `server-qr-potvrzeni` a teprve pak se vloží do pole. Uloží se až běžným „Uložit“ s ověřením serveru.

**Souvislosti:** Spojuje ServerConfig, AppDatabase, server_pole_logika a dialogy přenosu.

<a id="symbol-92f1975a7d7f9944"></a>
### `_ServerPoleState.initState`

**ID:** `SYMBOL-92f1975a7d7f9944` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:49–53`

```dart
void initState()
```

Naplní režim editace a text aktuálním originem.

**Vstupy:** Bez parametrů; čte ServerConfig.origin.

**Výsledek:** void.

**Účinky:** Volá super, nastaví _upravuji a controller.text.

**Chyby a meze:** Neodebírá listener, žádný nepřidává; pozdější externí změnu notifieru neposlouchá.

**Souvislosti:** První lifecycle krok stavu.

<a id="symbol-def1c98122b0afed"></a>
### `_ServerPoleState.dispose`

**ID:** `SYMBOL-def1c98122b0afed` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:56–59`

```dart
void dispose()
```

Uvolní textový controller.

**Vstupy:** Bez parametrů.

**Výsledek:** void.

**Účinky:** Volá _ctrl.dispose a super.dispose.

**Chyby a meze:** Další asynchronní práce používá mounted guard, ale dispose ji explicitně neruší.

**Souvislosti:** Konec Flutter lifecycle.

<a id="symbol-491ae551e487a245"></a>
### `_ServerPoleState._db`

**ID:** `SYMBOL-491ae551e487a245` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:61–63`

```dart
AppDatabase? get _db
```

Najde AppDatabase v GetIt bez vyhození při neregistrované službě.

**Vstupy:** Bez parametrů.

**Výsledek:** Registrovaná AppDatabase, jinak null.

**Účinky:** Pouze čte service locator.

**Chyby a meze:** Null v _pocitej znamená PocetNeodeslanych.nic; v běžném injection je DB registrována.

**Souvislosti:** Používají ji všechny akce neodeslaných.

<a id="symbol-5c013d4000cbda8e"></a>
### `_ServerPoleState._pocitej`

**ID:** `SYMBOL-5c013d4000cbda8e` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:65–69`

```dart
Future<PocetNeodeslanych> _pocitej()
```

Přizpůsobí databázové počítadlo signatuře zmenServer.

**Vstupy:** Bez parametrů.

**Výsledek:** Počet z DB; bez registrované DB konstanta nic.

**Účinky:** Může číst databázi, preference a Syai frontu přes pocetNeodeslanych.

**Chyby a meze:** Chyby DB propaguje zmenServer, který je převádí na syntetický blokátor; null DB je naopak fail-open nula.

**Souvislosti:** Předává se jako povinný callback do zmenServer.

<a id="symbol-1c74df7c7f48a3ad"></a>
### `_ServerPoleState._ulozit`

**ID:** `SYMBOL-1c74df7c7f48a3ad` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:71–108`

```dart
Future<void> _ulozit()
```

Spustí změnu serveru a promítne výsledný stav do UI.

**Vstupy:** Čte controller a context lokalizaci.

**Výsledek:** Future\<void>; úspěch zobrazí snackbar.

**Účinky:** Nastaví pracovní stav, volá zmenServer a podle výsledku upraví editor/chybu/blokátory/cíl.

**Chyby a meze:** Výjimky z overServer/ulozOrigin nejsou zde zachyceny; po await používá mounted guard.

**Souvislosti:** Je obsluhou submit textového pole i tlačítka Ověřit a uložit.

<a id="symbol-6e21c292df54dea2"></a>
### `_ServerPoleState._ulozit.@setState:1`

**ID:** `SYMBOL-6e21c292df54dea2` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:73–77`

```dart
()
```

Přepne UI do pracovního stavu před změnou.

**Vstupy:** Bez parametrů; uzavírá stav widgetu.

**Výsledek:** void callback.

**Účinky:** Nastaví _pracuji=true a vyčistí chybu i blokátory.

**Chyby a meze:** Běží synchronně uvnitř setState.

**Souvislosti:** První callback _ulozit.

<a id="symbol-6ec5aac2c46d4401"></a>
### `_ServerPoleState._ulozit.@setState:2`

**ID:** `SYMBOL-6ec5aac2c46d4401` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:80–103`

```dart
()
```

Promítne VysledekZmenyServeru do polí stavu.

**Vstupy:** Uzavírá v a lokalizaci.

**Výsledek:** void callback.

**Účinky:** Vypne pracovní stav; podle switch nastaví editor, lokalizovanou chybu, počet a cíl.

**Chyby a meze:** Spoléhá na úplný switch enumu; popis počtu používá české popisCs i v jiných lokalizacích.

**Souvislosti:** Druhý callback _ulozit po mounted guard.

<a id="symbol-a6e4006e311e3683"></a>
### `_ServerPoleState._zahodit`

**ID:** `SYMBOL-a6e4006e311e3683` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:110–127`

```dart
Future<void> _zahodit()
```

Po potvrzení trvale zahodí aktuálně evidované neodeslané položky.

**Vstupy:** Vyžaduje DB a dříve uložený PocetNeodeslanych.

**Výsledek:** Future\<void>; při zrušení či chybějícím stavu nic.

**Účinky:** Otevře potvrzovací dialog, volá db.zahodNeodeslane, ukáže snackbar a vyčistí UI blokaci.

**Chyby a meze:** Chybu DB nezachytává. Dialog ukazuje dřívější snapshot počtu, zatímco zahodNeodeslane při potvrzení znovu počítá a maže current odpovídající položky; nově přibylé položky nemusely být v potvrzovacím textu.

**Souvislosti:** Jedna ze tří cest po blokaci změny serveru.

<a id="symbol-0149085d8fe66c64"></a>
### `_ServerPoleState._zahodit.@setState:1`

**ID:** `SYMBOL-0149085d8fe66c64` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:123–126`

```dart
()
```

Vyčistí lokální UI stav po úspěšném zahození.

**Vstupy:** Bez parametrů.

**Výsledek:** void.

**Účinky:** Nastaví _neodeslane a _chyba na null.

**Chyby a meze:** Nespouští znovu _ulozit; uživatel musí akci opakovat.

**Souvislosti:** Callback _zahodit po snackbar.

<a id="symbol-bb96510ca22ebb2f"></a>
### `_ServerPoleState._exportovat`

**ID:** `SYMBOL-bb96510ca22ebb2f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:131–143`

```dart
Future<void> _exportovat()
```

Spustí dialog trvalé kopie a po ověřeném uvolnění odstraní blokaci UI.

**Vstupy:** Context a volitelná DB z getteru.

**Výsledek:** Future\<void>; bez potvrzeného uvolnění nic.

**Účinky:** Volá showExportNeodeslanychDialog, ukáže snackbar a vyčistí stav.

**Chyby a meze:** Podrobné chyby řeší dialog; metoda kontroluje mounted, ale sama výjimku neobaluje.

**Souvislosti:** Cesta c1 po blokaci, následný import je v Nastavení.

<a id="symbol-fc2e878b1973ac1d"></a>
### `_ServerPoleState._exportovat.@setState:1`

**ID:** `SYMBOL-fc2e878b1973ac1d` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:139–142`

```dart
()
```

Vyčistí blokaci po potvrzeném exportu a uvolnění.

**Vstupy:** Bez parametrů.

**Výsledek:** void.

**Účinky:** Nastaví _neodeslane a _chyba na null.

**Chyby a meze:** Neověřuje soubor znovu; spoléhá na bool dialogu.

**Souvislosti:** Callback _exportovat.

<a id="symbol-81bb889f8fc6e4b3"></a>
### `_ServerPoleState._odeslatNaNovyServer`

**ID:** `SYMBOL-81bb889f8fc6e4b3` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:147–176`

```dart
Future<void> _odeslatNaNovyServer()
```

Přesune přenositelné položky do karantény a poté dokončí změnu serveru.

**Vstupy:** Vyžaduje DB a uložený cílový origin.

**Výsledek:** Future\<void>; zrušení či chybějící stav nic.

**Účinky:** Sbírá neodeslané, načte zdroj, potvrdí dialog, volá presunDoKaranteny, ukáže snackbar a znovu volá _ulozit.

**Chyby a meze:** Chybu přesunu zachytí do lokalizované chyby; chyby sběru/dialogu či následného _ulozit nejsou zde obecně zachyceny.

**Souvislosti:** Cesta c3 je nabízena jen při známém cíli jiného serveru.

<a id="symbol-6bb979338482711d"></a>
### `_ServerPoleState._odeslatNaNovyServer.@setState:1`

**ID:** `SYMBOL-6bb979338482711d` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:164–164`

```dart
() => _chyba = AppLocalizations.of(context)!.vs2ExportNejde('$e')
```

Zapíše chybu přesunu do UI.

**Vstupy:** Uzavírá zachycenou výjimku e a context.

**Výsledek:** void.

**Účinky:** Nastaví _chyba.

**Chyby a meze:** Text vystavuje String výjimky uživateli; žádná další redakce zde není.

**Souvislosti:** Catch větev _odeslatNaNovyServer.

### `_ServerPoleState._nacistQr`

**ID:** `SYMBOL-dd6767d64911a6a7` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:181–229`

```dart
Future<void> _nacistQr()
```

Načte adresu serveru z QR kódu a po potvrzení člověkem ji vloží do pole adresy.

**Vstupy:** Kontext `State`; `widget.skenujQr` (volitelná náhrada skeneru), jinak `ServerQrSkenerPage` otevřená přes `Navigator` s návratem `String?`.

**Výsledek:** `Future<void>`; přerušené skenování, `null` nebo odmítnutí v dialogu nic nemění.

**Účinky:** Text z QR předá `adresaServeruZQr`. Při stavu jiném než `StavQrServeru.ok` nebo bez originu nastaví `_chyba`: `tajemstviNeboCesta` → `vsServerQrTajemstvi`, `nepovolena` → `vsServerNepovolena`, jinak `vsServerQrNeniAdresa`. Platný origin ukáže v dialogu `server-qr-potvrzeni`; po volbě Použít zapíše origin do `_ctrl` a vymaže `_chyba`. Otevře skener a potvrzovací dialog; mění jen text pole a chybu ve `State`.

**Chyby a meze:** Adresu neukládá ani neověřuje u serveru, to udělá až běžné Uložit (`_ulozit`). Výjimky skeneru ani dialogu tu nezachytává. Po každém `await` kontroluje `mounted`.

**Souvislosti:** Ikona QR (`server-pole-qr`) v `_ServerPoleState.build`; při `zakazano` nebo `_pracuji` je vypnutá.

<a id="symbol-8e6ee108bf548620"></a>
### `_ServerPoleState.build`

**ID:** `SYMBOL-8e6ee108bf548620` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:232–341`

```dart
Widget build(BuildContext context)
```

Vykreslí kompaktní zobrazení serveru nebo celý editor s následnými akcemi.

**Vstupy:** BuildContext a current fields/widget.zakazano.

**Výsledek:** Row pro známý needitovaný origin, jinak Column editoru.

**Účinky:** Pouze vytváří widgety; callbacky mohou spustit změnu, export, karanténu či zahození.

**Chyby a meze:** Čte ServerConfig.origin bez listeneru, takže rebuild musí vyvolat stav/rodič.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Pole adresy má ikonu skeneru QR (`server-pole-qr`). Při `zakazano` nebo během práce je vypnutá, jinak spustí `_nacistQr`.

**Souvislosti:** UI vrstva nad zmenServer a přenosovými dialogy.

<a id="symbol-e528b468f953b3f2"></a>
### `_ServerPoleState.build.@onPressed:1`

**ID:** `SYMBOL-e528b468f953b3f2` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:253–253`

```dart
() => setState(() => _upravuji = true)
```

Přepne známý server do editačního režimu.

**Vstupy:** Bez parametrů; uzavírá State.

**Výsledek:** void.

**Účinky:** Volá vnořený setState a nastaví _upravuji=true.

**Chyby a meze:** Je dostupný jen pokud widget.zakazano=false.

**Souvislosti:** TextButton Změnit server.

<a id="symbol-a909ad1fbd19295d"></a>
### `_ServerPoleState.build.@onSubmitted:1`

**ID:** `SYMBOL-a909ad1fbd19295d` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:290–290`

```dart
(_) => _ulozit()
```

Odešle editor klávesnicí.

**Vstupy:** Ignorovaná textová hodnota; metoda čte controller.

**Výsledek:** Vrací Future z _ulozit, který Flutter callback neawaituje.

**Účinky:** Spustí celý tok změny serveru.

**Chyby a meze:** Při _pracuji je TextField disabled, ale callback sám stav neověřuje.

**Souvislosti:** TextField.onSubmitted.

<a id="symbol-1f5b984b10835941"></a>
### `showZahoditNeodeslaneDialog`

**ID:** `SYMBOL-1f5b984b10835941` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:346–355`

```dart
Future<bool> showZahoditNeodeslaneDialog(BuildContext context, PocetNeodeslanych pocet)
```

Otevře potvrzení zahození a normalizuje zrušení na false.

**Vstupy:** Context a souhrn počtů.

**Výsledek:** true jen když dialog vrátí true; null se mění na false.

**Účinky:** Otevře modal dialog.

**Chyby a meze:** Výjimku showDialog neobaluje.

**Souvislosti:** Volá jej _zahodit i LoginPage.

<a id="symbol-eca16e83d21f505a"></a>
### `showZahoditNeodeslaneDialog.@builder:1`

**ID:** `SYMBOL-eca16e83d21f505a` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:352–352`

```dart
(_) => ZahoditNeodeslaneDialog(pocet: pocet)
```

Sestaví obsah modálního potvrzení.

**Vstupy:** Ignoruje dialogový context a uzavírá pocet.

**Výsledek:** ZahoditNeodeslaneDialog.

**Účinky:** Vytvoří widget.

**Chyby a meze:** Žádné vlastní ošetření.

**Souvislosti:** showDialog.builder.

<a id="symbol-e017dc4446378f24"></a>
### `ZahoditNeodeslaneDialog`

**ID:** `SYMBOL-e017dc4446378f24` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:358–366`

```dart
class ZahoditNeodeslaneDialog extends StatefulWidget
```

Zobrazuje destruktivní potvrzení s opsáním ZAHODIT.

**Vstupy:** Konstruktor dostává PocetNeodeslanych.

**Výsledek:** StatefulWidget vracející bool přes Navigator.pop.

**Účinky:** Vlastní textové pole ve state.

**Chyby a meze:** Samotný dialog nic nemaže; pouze vrací rozhodnutí.

**Souvislosti:** Používá slovoZahoditOpsano a lokalizované počty.

<a id="symbol-b58f74f4b2c5f6f9"></a>
### `ZahoditNeodeslaneDialog.new`

**ID:** `SYMBOL-b58f74f4b2c5f6f9` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:359–359`

```dart
const ZahoditNeodeslaneDialog({super.key, required this.pocet})
```

Uloží souhrn položek pro potvrzovací text.

**Vstupy:** Widget key a povinný počet.

**Výsledek:** Const dialog widget.

**Účinky:** Žádné.

**Chyby a meze:** Počet se po otevření automaticky neobnovuje.

**Souvislosti:** Vytváří jej showZahoditNeodeslaneDialog.

<a id="symbol-63b603411286c57c"></a>
### `ZahoditNeodeslaneDialog.createState`

**ID:** `SYMBOL-63b603411286c57c` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:364–365`

```dart
State<ZahoditNeodeslaneDialog> createState()
```

Vytvoří stav potvrzovacího dialogu.

**Vstupy:** Bez parametrů.

**Výsledek:** Nový _ZahoditNeodeslaneDialogState.

**Účinky:** Alokuje state.

**Chyby a meze:** Žádné.

**Souvislosti:** Standardní Flutter lifecycle.

<a id="symbol-04a55ff27e761d30"></a>
### `_ZahoditNeodeslaneDialogState`

**ID:** `SYMBOL-04a55ff27e761d30` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:368–421`

```dart
class _ZahoditNeodeslaneDialogState extends State<ZahoditNeodeslaneDialog>
```

Drží text opsaného potvrzovacího slova.

**Vstupy:** Vytvořen dialogem.

**Výsledek:** Flutter State.

**Účinky:** Vlastní TextEditingController.

**Chyby a meze:** Neváže se na aktuální počet v DB, jen na snapshot widget.pocet.

**Souvislosti:** Řídí povolení destruktivního tlačítka.

<a id="symbol-c445d06a992f5eb9"></a>
### `_ZahoditNeodeslaneDialogState.dispose`

**ID:** `SYMBOL-c445d06a992f5eb9` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:372–375`

```dart
void dispose()
```

Uvolní controller potvrzovacího textu.

**Vstupy:** Bez parametrů.

**Výsledek:** void.

**Účinky:** Volá _ctrl.dispose a super.dispose.

**Chyby a meze:** Žádné vlastní ošetření.

**Souvislosti:** Konec lifecycle dialogu.

<a id="symbol-8f34f8db28cd9fab"></a>
### `_ZahoditNeodeslaneDialogState.build`

**ID:** `SYMBOL-8f34f8db28cd9fab` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:378–420`

```dart
Widget build(BuildContext context)
```

Vykreslí počet, telemetrii, pole ZAHODIT a bezpečně zvýrazněné akce.

**Vstupy:** BuildContext, widget.pocet a controller.text.

**Výsledek:** AlertDialog.

**Účinky:** Vytváří callbacky změny a Navigator.pop(true/false).

**Chyby a meze:** Potvrzení je povoleno jen podle textu, ale aktuální DB se v dialogu znovu nepřepočítá.

**Souvislosti:** Po true teprve volající provede db.zahodNeodeslane.

<a id="symbol-c3ea7b44c6c8a3e8"></a>
### `_ZahoditNeodeslaneDialogState.build.@onChanged:1`

**ID:** `SYMBOL-c3ea7b44c6c8a3e8` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:401–401`

```dart
(_) => setState(() {})
```

Vyvolá rebuild po změně potvrzovacího textu.

**Vstupy:** Ignoruje novou hodnotu, čte controller.

**Výsledek:** void.

**Účinky:** Volá setState bez další změny pole.

**Chyby a meze:** Spoléhá na TextEditingController jako zdroj textu.

**Souvislosti:** TextField.onChanged.

<a id="symbol-2ef77cca0e8d64c1"></a>
### `_ZahoditNeodeslaneDialogState.build.@onPressed:1`

**ID:** `SYMBOL-2ef77cca0e8d64c1` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:409–409`

```dart
() => Navigator.pop(context, true)
```

Vrátí potvrzené destruktivní rozhodnutí.

**Vstupy:** Uzavírá context.

**Výsledek:** void.

**Účinky:** Uzavře dialog s true.

**Chyby a meze:** Callback je null, dokud slovo není opsáno; sám DB nemaže.

**Souvislosti:** Destruktivní TextButton.

<a id="symbol-7d2de5f1e2341423"></a>
### `_ZahoditNeodeslaneDialogState.build.@onPressed:2`

**ID:** `SYMBOL-7d2de5f1e2341423` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:415–415`

```dart
() => Navigator.pop(context, false)
```

Zruší destruktivní rozhodnutí.

**Vstupy:** Uzavírá context.

**Výsledek:** void.

**Účinky:** Uzavře dialog s false.

**Chyby a meze:** Žádné.

**Souvislosti:** Primární bezpečná akce Zrušit.

<a id="symbol-459e4a97b8ebb77e"></a>
### `_ServerPoleState.build.@onPressed:1.@setState:1`

**ID:** `SYMBOL-459e4a97b8ebb77e` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:253–253`

```dart
()
```

Uvnitř obsluhy tlačítka zapne editační režim serveru.

**Vstupy:** Uzavírá stav widgetu.

**Výsledek:** void.

**Účinky:** Nastaví _upravuji na true uvnitř setState.

**Chyby a meze:** Sám neověřuje zakazano; vnější onPressed je při zákazu null.

**Souvislosti:** Vnořený callback _ServerPoleState.build.@onPressed:1.

<a id="symbol-677f4807ffd8e197"></a>
### `_ZahoditNeodeslaneDialogState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-677f4807ffd8e197` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole.dart:401–401`

```dart
()
```

Vyvolá rebuild po změně textu ZAHODIT bez přímé změny pole.

**Vstupy:** Bez parametrů; vnější onChanged ignoruje předaný text.

**Výsledek:** void.

**Účinky:** Prázdné tělo setState označí state k rebuildu.

**Chyby a meze:** Hodnota zůstává v TextEditingController; callback ji nekopíruje do pole.

**Souvislosti:** Vnořený callback _ZahoditNeodeslaneDialogState.build.@onChanged:1.

## Pole, konstanty a hodnoty výčtů

| Vlastník | Pole, typ a výchozí stav | Význam |
|---|---|---|
| `ServerPole` | `final bool zakazano`, v konstruktoru `false` | Vnější zákaz úpravy během přihlašování. |
| `_ServerPoleState` | `final _ctrl = TextEditingController()` | Adresa v editačním poli; dispose jej uvolní. |
| `_ServerPoleState` | `bool _upravuji = false` | `initState` přepíše podle chybějícího originu. |
| `_ServerPoleState` | `bool _pracuji = false` | Rozpracované ověření či uložení. |
| `_ServerPoleState` | `String? _chyba`, `PocetNeodeslanych? _neodeslane`, `String? _cil`; všechny `null` | Chyba, poslední souhrn a cílový server pro další nabídku. |
| `ZahoditNeodeslaneDialog` | `final PocetNeodeslanych pocet`, povinný argument | Snapshot počtu zobrazený před potvrzením. |
| `_ZahoditNeodeslaneDialogState` | vlastní `final _ctrl = TextEditingController()` | Nezávislé pole potvrzovacího slova; dispose jej uvolní. |

## Hranice důkazu

Reference popisuje aktuální text podle statického čtení zdroje. Neproběhl import aplikace, Dart/Flutter, test, runtime, AST/parser, databáze, SQL, HTTP, build, deploy ani zařízení. Názvy testů a commitů nejsou potvrzením běhu.
