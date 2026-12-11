# Přesné budíky a potvrzení odhlášení: úplná reference

[Reference](../README.md) · [Obrazovka Nastavení](../../technika/nastaveni-obrazovka.md)

12 symbolů přesných budíků a 18 jednotek potvrzení odhlášení. Současné odhlášení s volbou Nejdřív odeslat je popsáno podle statického čtení z 29. 10. 2026. Dvě nezměněné pomocné karty výčtu si ponechávají dřívější významové ověření; jejich tehdejší polohy nejsou současným řádkovým indexem. Aktuální třída `_Bullet` je na řádcích 266–293 a její `build` na 272–292. Dřívější vykonání vybraných řídicích metod s náhradami prostředí není ověřením nové synchronizační větve nebo celého vykreslení.

## Modul `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart`

<a id="symbol-5e352a341b5c9426"></a>
### `ExactAlarmStatusRow`

**ID:** `SYMBOL-5e352a341b5c9426` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:28`

```dart
class ExactAlarmStatusRow
```

Samostatné varování při zjištěném neudělení přesných budíků.

**Vstupy, výsledek, účinky a meze:** Stateful s obnovou po návratu aplikace. Neznámý stav řádek skryje; absence varování není důkaz uděleného oprávnění.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-3062988d294ce2b8"></a>
### `ExactAlarmStatusRow.new`

**ID:** `SYMBOL-3062988d294ce2b8` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:29`

```dart
const ExactAlarmStatusRow({super.key})
```

Vytvoří řádek zjišťující přesné alarmy.

**Vstupy, výsledek, účinky a meze:** Volitelný key, žádné permission čtení v konstruktoru.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-1fbcba1f180dcc31"></a>
### `ExactAlarmStatusRow.needsAttention`

**ID:** `SYMBOL-1fbcba1f180dcc31` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:31`

```dart
static bool needsAttention(PermissionStatus? status)
```

Určí, zda se zobrazí varování.

**Vstupy, výsledek, účinky a meze:** PermissionStatus?; true pouze při nenulovém stavu a !isGranted. Null i granted→false, restricted/limited/provisional také vyvolají varování podle isGranted.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-358a2d466b736576"></a>
### `ExactAlarmStatusRow.createState`

**ID:** `SYMBOL-358a2d466b736576` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:41`

```dart
State<ExactAlarmStatusRow> createState()
```

Založí pozorovatele a místní permission stav.

**Vstupy, výsledek, účinky a meze:** Vrací nový _ExactAlarmStatusRowState s počátečním _status=null.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-22f2da8a023ffe3e"></a>
### `_ExactAlarmStatusRowState`

**ID:** `SYMBOL-22f2da8a023ffe3e` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:45`

```dart
class _ExactAlarmStatusRowState
```

Drží poslední stav přesných budíků a vazbu na lifecycle.

**Vstupy, výsledek, účinky a meze:** Bez busy příznaku a bez pořadového čísla čtení. Výsledek uloží jen při mounted; systémová oprávnění nevlastní.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-556aa77257b0ef1d"></a>
### `_ExactAlarmStatusRowState.initState`

**ID:** `SYMBOL-556aa77257b0ef1d` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:49`

```dart
void initState()
```

Připojí observer a načte oprávnění při otevření.

**Vstupy, výsledek, účinky a meze:** super, addObserver, _load bez await. Žádost o udělení se při startu nevyvolá.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-dadb03fc73107d6c"></a>
### `_ExactAlarmStatusRowState.dispose`

**ID:** `SYMBOL-dadb03fc73107d6c` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:56`

```dart
void dispose()
```

Odpojí observer přesných budíků.

**Vstupy, výsledek, účinky a meze:** removeObserver a super; již rozběhlý dotaz se nezruší.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-af8e5ec8d37a46df"></a>
### `_ExactAlarmStatusRowState.didChangeAppLifecycleState`

**ID:** `SYMBOL-af8e5ec8d37a46df` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:62`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Znovu přečte oprávnění při návratu do popředí.

**Vstupy, výsledek, účinky a meze:** Pouze resumed volá _load bez čekání; ostatní lifecycle stavy ignoruje.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-84e655cf2c00c854"></a>
### `_ExactAlarmStatusRowState._load`

**ID:** `SYMBOL-84e655cf2c00c854` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:68`

```dart
Future<void> _load()
```

Přečte systémové oprávnění a chybu zachová jako neznámou hodnotu.

**Vstupy, výsledek, účinky a meze:** await Permission.scheduleExactAlarm.status; catch→null; při mounted setState. Selhání může nahradit starý denied stav neznámým a varování zmizí.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-f56c11c6e23da353"></a>
### `_ExactAlarmStatusRowState._load.@setState:1`

**ID:** `SYMBOL-f56c11c6e23da353` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:75`

```dart
()
```

Uloží permission výsledek do řádku.

**Vstupy, výsledek, účinky a meze:** Přiřadí _status=s včetně null a vyvolá build. Neuděluje oprávnění.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-f386cc92f639d575"></a>
### `_ExactAlarmStatusRowState._request`

**ID:** `SYMBOL-f386cc92f639d575` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:78`

```dart
Future<void> _request()
```

Vyžádá oprávnění, obnoví cache tepu a znovu načte skutečný stav.

**Vstupy, výsledek, účinky a meze:** Chybu request zachytí, jeho návrat ignoruje. Potom await refreshPermissionCacheForHeartbeat a _load. Skutečný cache helper má vlastní catch a neposílá okamžitý tep; vrácené granted z request samo neurčuje stav řádku.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-07ff8ba9588afdb2"></a>
### `_ExactAlarmStatusRowState.build`

**ID:** `SYMBOL-07ff8ba9588afdb2` · **Umístění:** `mobile/lib/presentation/pages/settings/exact_alarm_status_row.dart:90`

```dart
Widget build(BuildContext context)
```

Zobrazí červené upozornění a akci Povolit, je-li stav známě neudělený.

**Vstupy, výsledek, účinky a meze:** Jinak SizedBox.shrink. Klíče settings_exact_alarm_row/fix. Text upozorňuje na možné zpoždění dávkových připomínek a pojistky; žádné samotné oznámení nevytváří.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

## Modul `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`

<a id="symbol-4662da735ce33f29"></a>
### `showLogoutConfirmDialog`

**ID:** `SYMBOL-4662da735ce33f29` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 61–86. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `Future<bool> showLogoutConfirmDialog(BuildContext context)`

**Účel:** Načte přehled čekajících záznamů a vyžádá vědomé potvrzení dobrovolného odhlášení; může nabídnout jejich předchozí odeslání.

**Vstupy a předpoklady:** BuildContext volající stránky. Z GetIt zkusí získat AppDatabase; do dialogu předá nullable PocetNeodeslanych a podle dostupnosti DB/SyncService také callback odeslání. Nevyžaduje nulový počet jako podmínku odhlášení.

**Výstup:** Future\<bool>: true jen po kladném zavření dialogu; false při zániku kontextu před jeho otevřením, zrušení nebo null výsledku showDialog. Výjimka není převáděna univerzálně na false.

**Postup a pravidla:** Získání DB je mimo count try. Await db?.pocetNeodeslanych zachytí na null, při unmounted vrátí false. Otevře showDialog s builderem a na konci vrátí confirmed??false. Builder připraví callback sync→nový počet→record(pocet,chyba), ale při konstrukci jej ještě nevyvolává.

**Vedlejší účinky:** Při vyvolání čte místní DB/fronty přes závislost a vytváří modální UI. Případné odeslání spouští až callback uvnitř dialogu. Samotný bool návrat neodhlašuje, nemaže fotografie ani nezastavuje sběrače.

**Chyby a meze:** Chyba prvního čtení počtu se skryje jako null; absence přehledu není potvrzená nula. GetIt retrieval před try a showDialog mohou vyhodit. Callback nemá vlastní catch, jeho chybu při stisku řeší State._odeslat.

**Skuteční volající:** MenuPage._logout a nastavení logout onTap čekají na true, znovu kontrolují mounted a teprve pak volají repository/Cubit logout. Odeslání používá stejný callback kontrakt OdeslatNeodeslane.

**Čas a souběh:** První dotaz nemá vlastní timeout, atomický snímek nebo zámek více vyvolání dialogu. Počet je počáteční snímek; později se mění jen po odeslání. Zavření dialogu neruší již zahájenou Future synchronizace.

<a id="ui-33686e5b1e9d9dad"></a>
**Otevření dialogu `UI-33686e5b1e9d9dad`** (`showDialog<bool>`, `logout_confirm_dialog.dart:72`, vlastník `showLogoutConfirmDialog`): Potvrzení odhlášení (`showDialog<bool>`) s `LogoutConfirmDialog`. Před otevřením zjistí počet neodeslaných záznamů (`pocetNeodeslanych`, chyba znamená „nevíme“), dialog ho ukáže, a když je k dispozici databáze i `SyncService`, nabídne `vsOdhlaseniNejdrivOdeslat`. `logoutButton` vrátí `true`, `cancel` `false`, zavření také `false`; odhlášení samo nic nemaže.

<a id="symbol-a2dff86c4b796f59"></a>
### `showLogoutConfirmDialog.@builder:1`

**ID:** `SYMBOL-a2dff86c4b796f59` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 74–83. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `(ctx)`

**Účel:** Sestaví aktuální stavový dialog s počtem a dostupnou cestou odeslání.

**Vstupy a předpoklady:** Framework předá ctx, který se v těle nepoužije. Closure zachycuje nullable db a počáteční pocet z wrapperu; dostupnost SyncService čte z GetIt.

**Výstup:** LogoutConfirmDialog s neodeslane a nullable odeslat. Není to již const widget bez vstupů.

**Postup a pravidla:** Předá pocet. Pokud db chybí nebo SyncService není registrovaný, předá null odeslat. Jinak vytvoří async closure, která později spustí sync a znovu spočítá čekající položky.

**Vedlejší účinky:** Vytvoří widget a případně closure; sama synchronizaci neprovádí.

**Chyby a meze:** Dostupnost registrace není potvrzení úspěšného budoucího získání služby, sítě nebo dotazu DB. První null pocet se nenahradí nulovým objektem.

**Skuteční volající:** Callback předaný do showDialog v showLogoutConfirmDialog. State z něj inicializuje svůj lokální počet; sync closure je samostatná nová jednotka.

**Čas a souběh:** Framework může builder vyvolat opakovaně; není zde vlastní trvalý čtecí stream. Zachycení DB není zámek účtu ani potvrzení identity během budoucího requestu.

<a id="symbol-fb4e04591b6a05b2"></a>
### `LogoutConfirmDialog`

**ID:** `SYMBOL-fb4e04591b6a05b2` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 93–104. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `class LogoutConfirmDialog extends StatefulWidget`

**Účel:** Nese vstupy potvrzení odhlášení a vytvoří stav pro volitelné odeslání čekajících dat.

**Vstupy a předpoklady:** Volitelný Key, nullable neodeslane a nullable OdeslatNeodeslane odeslat. Žádný přístupový token, email nebo cílový server není parametrem widgetu.

**Výstup:** StatefulWidget; createState poskytne nový _LogoutConfirmDialogState. Samotná třída nevrací potvrzení, to se předává modální navigaci.

**Postup a pravidla:** Uchová referenci na počáteční počet a callback. UI a následný počet vlastní State; nejde už o původní bezstavový obsah.

**Vedlejší účinky:** Konstrukce neprovádí IO, odeslání ani logout.

**Chyby a meze:** Neověřuje obsah map uvnitř počtu, úspěšnost callbacku ani skutečný stav připojení. Null znamená neznámý/nedodaný údaj, nikoli potvrzenou nulu.

**Skuteční volající:** Obvykle builder showLogoutConfirmDialog; veřejný konstruktor dovoluje i jiného volajícího s vlastním počtem/callbackem.

**Čas a souběh:** Vstupní pole jsou final reference. Stav kopíruje počáteční počet v initState; widget sám nemá timer nebo aktualizaci po každé DB změně.

<a id="symbol-5d6c591298a6eaed"></a>
### `LogoutConfirmDialog.new`

**ID:** `SYMBOL-5d6c591298a6eaed` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 94–94. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `const LogoutConfirmDialog({super.key, this.neodeslane, this.odeslat});`

**Účel:** Předá volitelné vstupy novému potvrzovacímu widgetu.

**Vstupy a předpoklady:** Key?, PocetNeodeslanych? a OdeslatNeodeslane?. Všechny jsou volitelné.

**Výstup:** Nová/const instance LogoutConfirmDialog; žádný výsledek synchronizace.

**Postup a pravidla:** Při konstrukci uloží neodeslane a odeslat do final polí a předá key předkovi.

**Vedlejší účinky:** Bez IO nebo vyvolání callbacku; počty hluboce nekopíruje.

**Chyby a meze:** Nevaliduje nezápornost součtů, kompletnost evidence ani příslušnost počtu k účtu. To nejsou záruky konstruktoru.

**Skuteční volající:** Wrapper builder, případně jiný přímý volající widgetu. State jeho pole čte při inicializaci a stisku odeslání.

**Čas a souběh:** Konstrukce sama nic nečeká. Pozdější změna okolní DB nebo obsahu předaných map nevyvolává sama čtecí obnovu tohoto State.

<a id="logoutconfirmdialogbuild"></a>

<a id="symbol-c0382edf74b3c361"></a>
### `_LogoutConfirmDialogState.build`

**ID:** `SYMBOL-c0382edf74b3c361` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 144–262. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `Widget build(BuildContext context)`

Stálá identita a kotva zůstávají zachované pro tutéž přesunutou roli. Současný vlastník je `_LogoutConfirmDialogState`; historické pořadí rozhodovacích callbacků bylo přiřazeno ručně podle účinku potvrdit/zrušit.

**Účel:** Vykreslí potvrzení odhlášení, případný soupis neodeslaných položek, akci odeslání a její poslední zprávu.

**Vstupy a předpoklady:** BuildContext s lokalizací a tématem, lokální _pocet/_odesilam/_zprava a widget.odeslat. Historické ID patřilo LogoutConfirmDialog.build; nyní je stejná role přesunutá do State.

**Výstup:** AlertDialog s rolovatelným obsahem a dvěma rozhodovacími akcemi; odeslání je samostatná volba uvnitř obsahu.

**Postup a pravidla:** Zachová původní varování a body. Jen při pocet!=null a pocet.blokuje přidá soupis; button vyžaduje nenull callback. Při _odesilam má onPressed=null a spinner. Nenull zprávu ukáže. Odhlásit vrací true, Zrušit false s autofocus.

**Vedlejší účinky:** Pouze sestavuje widgety a předává handlery. Network sync spustí až _odeslat; skutečný logout provede až volající po true.

**Chyby a meze:** Lokalizaci používá přes !. Chybějící počet nebo callback skryje část UI bez samostatného potvrzení nuly. Zpráva Odesláno vypovídá o posledním vráceném blokujícím součtu, ne o všech možných lokálních souborech.

**Skuteční volající:** Flutter životní cyklus _LogoutConfirmDialogState; obsahuje tear-off _odeslat a dvě původní anonymní rozhodovací closures, jejichž ID se zachovávají podle role.

**Čas a souběh:** Během odesílání zůstávají Odhlásit i Zrušit aktivní. Zavření neanuluje rozběhnutý sync; lokální mounted guard pouze zabrání pozdější změně zaniklého UI. Počet není živý DB stream.

<a id="logoutconfirmdialogbuildonpressed1"></a>

<a id="symbol-99bb69ee6ce0f67b"></a>
### `_LogoutConfirmDialogState.build.@onPressed:1`

**ID:** `SYMBOL-99bb69ee6ce0f67b` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 251–251. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `() => Navigator.pop(context, true)`

Stálá identita a kotva zůstávají zachované pro tutéž přesunutou roli. Současný vlastník je `_LogoutConfirmDialogState`; historické pořadí rozhodovacích callbacků bylo přiřazeno ručně podle účinku potvrdit/zrušit.

**Účel:** Předá volajícímu výslovné potvrzení odhlášení.

**Vstupy a předpoklady:** Closure zachycuje build context State. Nepřijímá ani nekontroluje počet nebo výsledek sync.

**Výstup:** Uzavření modální routy s true; handler přímo nevrací dokončený repository logout.

**Postup a pravidla:** Zavolá Navigator.pop(context,true), stejně jako původní rozhodovací callback před přesunem do State.

**Vedlejší účinky:** Zavře dialog. Zastavení monitoringu, přístupů nebo čištění dat teprve určuje následný caller.

**Chyby a meze:** Nemá vlastní catch ani ochranu při neplatném navigačním kontextu. Neodmítá potvrzení kvůli kladnému/unknown počtu.

**Skuteční volající:** Odhlásit se v actions tohoto dialogu; wrapper předá true MenuPage nebo nastavení.

**Čas a souběh:** Button není podmíněn _odesilam, funguje i během callbacku odeslání. Potvrzení není čekání na dokončení nebo zrušení tohoto callbacku.

<a id="logoutconfirmdialogbuildonpressed2"></a>

<a id="symbol-b220b7eec1dbd734"></a>
### `_LogoutConfirmDialogState.build.@onPressed:2`

**ID:** `SYMBOL-b220b7eec1dbd734` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 257–257. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `() => Navigator.pop(context, false)`

Stálá identita a kotva zůstávají zachované pro tutéž přesunutou roli. Současný vlastník je `_LogoutConfirmDialogState`; historické pořadí rozhodovacích callbacků bylo přiřazeno ručně podle účinku potvrdit/zrušit.

**Účel:** Zruší dobrovolné odhlášení a zavře potvrzení.

**Vstupy a předpoklady:** Closure používá build context State; nepřebírá údaje účtu nebo počet čekajících položek.

**Výstup:** Modální výsledek false; caller odhlášení neprovede.

**Postup a pravidla:** Zavolá Navigator.pop(context,false). Role a tělo odpovídají původnímu callbacku Zrušit; mění se vlastník build metody.

**Vedlejší účinky:** Navigační zavření; bez vlastního mazání nebo repository požadavku.

**Chyby a meze:** Nemá vlastní catch. Zrušit znamená zrušení odhlášení, nikoli rollback již dokončené části synchronizace.

**Skuteční volající:** FilledButton s autofocus v actions dialogu. Wrapper false zachovává jako neodhlásit.

**Čas a souběh:** Zůstává aktivní během _odesilam. Případná dříve zahájená Future běží dál; její pozdní návrat disposed State již neupraví.

<a id="symbol-3ebe2869a9324920"></a>
### `showLogoutConfirmDialog.@builder:1.@odeslat:1`

**ID:** `SYMBOL-3ebe2869a9324920` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 78–82. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `() async`

**Účel:** Spustí jednu synchronizaci ze stále otevřeného potvrzení a vrátí nový přehled čekajících dat.

**Vstupy a předpoklady:** Closure zachycuje nenull DB; SyncService získá z GetIt až při vyvolání. Explicitní argumenty nemá.

**Výstup:** Future record s nenull PocetNeodeslanych a nullable String chyba ze SyncResult.error.

**Postup a pravidla:** Awaituje GetIt SyncService.sync(), potom awaituje db.pocetNeodeslanych() a vrátí record. Výsledek sync není použit místo nového dotazu na počet.

**Vedlejší účinky:** Přenos a zápisy mohou proběhnout v SyncService; následně čte lokální evidenci. Samotný callback nevolá logout ani Navigator.pop.

**Chyby a meze:** Nemá catch. Chyba DI, synchronizace nebo nového dotazu odchází do State._odeslat; výsledek sync může existovat, ale chyba následného počtu zabrání návratu recordu.

**Skuteční volající:** Předává se jako widget.odeslat jen při dostupné DB a registrovaném SyncService. _LogoutConfirmDialogState._odeslat jej awaituje.

**Čas a souběh:** Pořadí je sync a až poté count; není to společná atomická transakce ani vlastní ochrana změny účtu. Zavření dialogu callback automaticky neruší.

<a id="symbol-7b8a4ca4003e93ed"></a>
### `OdeslatNeodeslane`

**ID:** `SYMBOL-7b8a4ca4003e93ed` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 89–90. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `typedef OdeslatNeodeslane = Future<({PocetNeodeslanych pocet, String? chyba})> Function();`

**Účel:** Pojmenuje typ callbacku odeslání pro potvrzovací dialog.

**Vstupy a předpoklady:** Funkce nemá argumenty; její implementace si musí potřebné závislosti zachytit jinak.

**Výstup:** Future record s polem pocet a nullable textem chyba. Alias sám nevytváří žádný výsledek.

**Postup a pravidla:** Deklaruje tvar kontraktu. State rozhoduje úspěšný text podle pocet.blokuje; null chyba sama tedy není úplná podmínka úspěchu a nenull chyba sama nemusí zabránit úspěšné větě při nulovém součtu.

**Vedlejší účinky:** Žádné; typová deklarace neprovádí synchronizaci nebo IO.

**Chyby a meze:** Typ není validátor správnosti počtu, identity účtu, plné fronty nebo bezpečného textu chyby. Výjimka Future je vedle vráceného chyba další možná chybová cesta.

**Skuteční volající:** Pole LogoutConfirmDialog.odeslat, produkční async closure ve wrapperu a _LogoutConfirmDialogState._odeslat.

**Čas a souběh:** Future dovoluje pozdní dokončení. Typ nestanovuje timeout, zámek, zrušení při zavření dialogu nebo počet souběžných volání.

<a id="symbol-999da1e3a0a231b3"></a>
### `LogoutConfirmDialog.createState`

**ID:** `SYMBOL-999da1e3a0a231b3` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 102–103. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `State<LogoutConfirmDialog> createState() => _LogoutConfirmDialogState();`

**Účel:** Vytvoří stavovou obsluhu potvrzovacího dialogu.

**Vstupy a předpoklady:** Bez explicitních argumentů; framework ji volá pro instanci widgetu.

**Výstup:** Nový _LogoutConfirmDialogState.

**Postup a pravidla:** Vrátí novou instanci State. Počáteční počet kopíruje až navazující initState.

**Vedlejší účinky:** Alokace State v paměti, bez čtení DB nebo odeslání.

**Chyby a meze:** Nemá vlastní catch nebo validaci vstupních polí widgetu.

**Skuteční volající:** Flutter lifecycle pro LogoutConfirmDialog. Toto je skutečně nová metoda po změně ze StatelessWidget.

**Čas a souběh:** Nepotvrzuje, že build byl vykreslen nebo uživatel něco stiskl. Nemá vlastní asynchronní čekání.

<a id="symbol-9beb98484190752c"></a>
### `_LogoutConfirmDialogState`

**ID:** `SYMBOL-9beb98484190752c` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 106–263. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `class _LogoutConfirmDialogState extends State<LogoutConfirmDialog>`

**Účel:** Drží poslední počet, průběh odesílání a jeho zprávu mezi překresleními dialogu.

**Vstupy a předpoklady:** Widget s počátečním počtem a callbackem; lokálně _pocet, _odesilam=false a _zprava. Předávané počty nekopíruje hluboce.

**Výstup:** State vytváří AlertDialog a obsluhuje volitelné odeslání; modální true/false zachovávají dvě staré rozhodovací akce.

**Postup a pravidla:** initState převezme počet. _odeslat nastaví čekání, vyvolá callback, zvolí zprávu a při mounted uloží výsledek. build podle těchto polí sestavuje soupis, spinner a akce.

**Vedlejší účinky:** Lokální setState změny; skutečná synchronizace je delegovaná callbacku. Nemá vlastní repository logout, timer nebo DB subscription.

**Chyby a meze:** Null počet zachovává jako unknown; nemá didUpdateWidget pro automatické převzetí jiného vstupního počtu. Vnitřní _odeslat kryje chyby callbacku, nikoli celý lifecycle nebo lokalizaci před try.

**Skuteční volající:** LogoutConfirmDialog.createState a framework. Přesunutý build a confirm/cancel callbacks využívají původní ID, nejsou vytvořené druhé stejné logické role.

**Čas a souběh:** Mounted kontrola brání pozdnímu setState po await, ne rušení IO. Nemá generaci operace nebo zámek; dvě programově souběžná volání mohou přepsat lokální výsledek podle pořadí dokončení.

<a id="symbol-64ea1bcd9afb4ba1"></a>
### `_LogoutConfirmDialogState.initState`

**ID:** `SYMBOL-64ea1bcd9afb4ba1` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 111–115. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `void initState()`

**Účel:** Přenese počáteční přehled čekajících dat do lokálního State.

**Vstupy a předpoklady:** widget.neodeslane může být PocetNeodeslanych i null.

**Výstup:** Void; po inicializaci má _pocet hodnotu stejné reference.

**Postup a pravidla:** Nejprve zavolá super.initState(), pak přiřadí _pocet=widget.neodeslane.

**Vedlejší účinky:** Pouze změna lokálního pole; žádný nový dotaz DB.

**Chyby a meze:** Nevaliduje obsah a null nemění na nulu. Nemá vlastní catch.

**Skuteční volající:** Flutter lifecycle po createState; build potom čte lokální počet.

**Čas a souběh:** Je to inicializační snímek. Chybí didUpdateWidget a kontinuální čtení; další změnu počtu v této třídě provádí až návrat odesílací akce.

<a id="symbol-15ae75d958be9be9"></a>
### `_LogoutConfirmDialogState._odeslat`

**ID:** `SYMBOL-15ae75d958be9be9` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 117–142. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `Future<void> _odeslat() async`

**Účel:** Obslouží Nejdřív odeslat, ukáže čekání a po dokončení vysvětlí stav kontrolované fronty.

**Vstupy a předpoklady:** widget.odeslat nullable; lokální počet, kontext lokalizace a mounted. Explicitní parametry nemá.

**Výstup:** Future\<void>; úspěch je zobrazenou lokální zprávou, nikoli bool potvrzením odhlášení.

**Postup a pravidla:** Při null f končí. Před try získá l10n! a nastaví odesilam=true/zprava=null. Novy začne jako starý počet. V try await f(), přebere v.pocet a zvolí Odesláno podle !blokuje; jinak použije chyba??popisCs. Catch vytvoří větu z výjimky a ponechá starý počet. Při unmounted po čekání končí, jinak uloží false/počet/zprávu druhým setState.

**Vedlejší účinky:** Vyvolá dodaný callback, který může synchronizovat a zapisovat data, a změní lokální stav UI. Dialog sama nezavírá a nevynucuje logout.

**Chyby a meze:** První lokalizace a setState jsou mimo try. Catch pokrývá callback a výběr textu; neexistuje univerzální never-throw záruka. Nenull chyba při nulovém blokujícím součtu nepřepne větu na neúspěch; prázdný text chyby se v neúspěšné větvi netrimuje.

**Skuteční volající:** Tear-off v build onPressed pro odeslání. Používá dva nové setState callbacky a typ OdeslatNeodeslane.

**Čas a souběh:** UI při _odesilam zakáže další stisk odeslání, ale metoda sama nemá early busy guard, timeout, cancel token ani generaci. Confirm/cancel zůstávají aktivní; po zavření již výsledek neaplikuje na disposed State.

<a id="symbol-06fc08c8897f137f"></a>
### `_LogoutConfirmDialogState._odeslat.@setState:1`

**ID:** `SYMBOL-06fc08c8897f137f` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 121–124. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `() { _odesilam = true; _zprava = null; }`

**Účel:** Označí zahájené čekání a odstraní předchozí zprávu.

**Vstupy a předpoklady:** Uzavírá aktuální State; nečte výsledek sítě ani DB.

**Výstup:** Void callback pro synchronní část setState.

**Postup a pravidla:** Přiřadí _odesilam=true a _zprava=null. Počet ponechá beze změny.

**Vedlejší účinky:** Změní dvě lokální pole; setState naplánuje nové UI.

**Chyby a meze:** Je vyvolán před try _odeslat; případná chyba lifecycle/setState není touto pozdější větví chycena.

**Skuteční volající:** _LogoutConfirmDialogState._odeslat před await callbacku.

**Čas a souběh:** Nejde o atomický lock. Teprve následující UI build používá příznak k deaktivaci běžného tlačítka; IO není tímto callbackem ještě dokončené.

<a id="symbol-c8d7ee0368b9ac85"></a>
### `_LogoutConfirmDialogState._odeslat.@setState:2`

**ID:** `SYMBOL-c8d7ee0368b9ac85` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 137–141. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `() { _odesilam = false; _pocet = novy; _zprava = zprava; }`

**Účel:** Uloží konečný lokální výsledek odesílacího pokusu do dialogu.

**Vstupy a předpoklady:** Zachycené novy a zprava z _odeslat, s novým nebo po chybě ponechaným původním počtem.

**Výstup:** Void callback; po něm se může překreslit počet a text.

**Postup a pravidla:** Nastaví _odesilam=false, _pocet=novy a _zprava=zprava.

**Vedlejší účinky:** Pouze lokální pole State a následné překreslení; nic tím necommitne na server.

**Chyby a meze:** Při výjimce callbacku novy může být starý počet. Výsledek se nekontroluje proti aktuální DB podruhé a žádná další validační brána tu není.

**Skuteční volající:** _LogoutConfirmDialogState._odeslat po mounted kontrole.

**Čas a souběh:** Použije se jen pro stále mounted State. Bez generačního čísla vyhrává poslední skutečné přiřazení; neznamená to, že jde o nejnověji zahájený požadavek.

<a id="symbol-6c193c208a8fd5c0"></a>
### `_Bullet`

**ID:** `SYMBOL-6c193c208a8fd5c0` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart:266`. Současné umístění ověřeno samostatně; původní význam a dřívější kontrolní rozsah zůstávají beze změny.

```dart
class _Bullet
```

Vykreslí jeden vysvětlující bod potvrzení odhlášení.

**Vstupy, výsledek, účinky a meze:** Stateless dvojice ikony a textu, bez interakce nebo rozhodování.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

<a id="symbol-e63a5fa780a79b79"></a>
### `_Bullet.new`

**ID:** `SYMBOL-e63a5fa780a79b79` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart`, řádky 267–267. Aktuální statické čtení 29. 10. 2026; tento rozsah nebyl spuštěn.

Signatura: `const _Bullet({super.key, required this.icon, required this.text});`

**Účel:** Vytvoří řádek výčtu s ikonou, textem a nově volitelným widgetovým klíčem.

**Vstupy a předpoklady:** Key? a povinné IconData icon a String text. Počty nepřebírá a neformátuje.

**Výstup:** Const _Bullet pro následné vykreslení jeho nezměněnou build metodou.

**Postup a pravidla:** Předá key předkovi, uloží icon/text. Nový key umožní označit řádek logout-neodeslane; výpočet soupisu dělá PocetNeodeslanych.popisCs.

**Vedlejší účinky:** Bez IO, přenosu, potvrzení nebo změny fronty.

**Chyby a meze:** Nevyhodnocuje správnost textu ani klinický či síťový stav; neprovádí vlastní validátory.

**Skuteční volající:** Build odhlašovacího dialogu pro původní body i nový soupis. Class a samotné _Bullet.build zůstávají bez nové významové změny.

**Čas a souběh:** Čistá konstrukce; klíč je identita widgetu, nikoli nový čas nebo důkaz dokončené synchronizace.

<a id="symbol-5b5d9f9bb42e241b"></a>
### `_Bullet.build`

**ID:** `SYMBOL-5b5d9f9bb42e241b` · **Umístění:** `mobile/lib/presentation/widgets/logout_confirm_dialog.dart:273`. Současné umístění ověřeno samostatně; původní význam a dřívější kontrolní rozsah zůstávají beze změny.

```dart
Widget build(BuildContext context)
```

Zobrazí ikonu a zalamovaný text bodu.

**Vstupy, výsledek, účinky a meze:** Row s ikonou 18 a Expanded Text, odsazení dolů 10. Výsledkem Widget, žádné účinky na účet.

**Souvislosti:** [Systémové řádky a potvrzování](../../technika/nastaveni-obrazovka.md), [účet](../../uzivatel/ucet-a-data.md).

