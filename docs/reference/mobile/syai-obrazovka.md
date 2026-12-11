# Syai: úplná reference detailu a zapínací karty

[Reference mobilu](../README.md) · [Technický výklad](../../technika/syai-obrazovka.md) · [Uživatelský návod](../../uzivatel/syai.md)

Platnost: current-source statická revize 29. října 2026. Vlastní rozsah tvoří celé moduly `sensor_syai_page.dart` a `syai_zapnuti_karta.dart`: 39 pojmenovaných jednotek včetně vnořených callbacků, 20 stavových/konfiguračních polí a 14 enum variant. Nebyl spuštěn import, analyzer/AST/parser, test, aplikace, DB/SQL, build ani zařízení.

V-4 přidává do detailu persistovanou diagnostiku selhávajícího zápisu Syai do lokální DB. Karta zapnutí byla ve V-4 byte-identická s předchozí revizí. **Revize B1 (11. 11. 2026):** předchozí APK 1.44.0+58 má kartu s barvami z tématu (a570ad11f) a bez sekce Health Connect; v repozitáři (commit `2aef011b2`) a v z něj postaveném APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, karta navíc obsahuje sekci Health Connect se sedmi novými jednotkami. Řádky u karet zapínací karty jsou řádky repozitáře. Diagnostický čas a počet jsou zobrazený snapshot předvoleb, nikoli nezávislá kontrola databáze. **Revize R10-Fa (13. 11. 2026):** Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) se z karty zapnutí mění jen `_sekceHc`: přibyla věta, že Health Connect čtení na pozadí neumí, a tlačítko Povolit se ukazuje jen při `nabidnoutPovoleni`. Ostatní jednotky se jen posunuly. Zkušební APK 1.46.0+60, které vzniklo 13. 11. 2026 ve VM z revize `4eba05415`, je postavené ze zdroje, který tuto změnu už obsahuje; druhé zkušební APK téhož čísla z revize `d4ab4f08e` je neobsahuje. „APK 1.46.0+60“ na této stránce znamená APK nainstalované u majitele 12.–16. 11. 2026. Vydaná APK od 1.46.1+61, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026, mají zapínací kartu ve znění repozitáře od `9b636bf08`. Řádky u karet zapínací karty jsou řádky repozitáře od `9b636bf08`; řádky v APK 1.46.0+60 jsou v závorce, když se liší.

**Revize Z7-5 (17. 11. 2026):** Commit `8f1f03814` přidal do `_SensorSyaiPageState` pozorovatele životního cyklu aplikace (`WidgetsBindingObserver`), pole `_obnova` s periodickým časovačem a tři pojmenované jednotky: callback časovače v `initState`, `dispose` a `didChangeAppLifecycleState`. Detail se tak znovu načte každých 20 s a po návratu aplikace z pozadí. Změnu obsahuje APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428` a které bylo u majitele nainstalované (instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) ji nemá.

## `sensor_syai_page.dart`

<a id="symbol-fdcfc8f609b7361f"></a>

### `SyaiDetailHodnota`

**ID: `SYMBOL-fdcfc8f609b7361f`.** Řádky 32–44.

```dart
enum SyaiDetailHodnota
```

**Účel:** Pojmenuje čtyři možné řádky poslední hodnoty v detailu.

**Vstupy:** Stavy nacitam, zDb, jenVeFronte, zadna.

**Výsledek:** Hodnota enumu pro výběr widgetu.

**Algoritmus:** Rozděluje načítání, DB kopii, novější čas přijetí v předvolbách a nepřítomnost obou.

**Účinky:** Deklarace bez IO.

**Chyby a limity:** jenVeFronte není čtení obsahu fronty; vzniká z kladného času v předvolbách.

**Návaznosti:** vyberHodnotuDetailuSyai a build stránky.

**Životní cyklus:** Platí pro jedno vykreslení naposledy načteného stavu, ne pro živý stream.

<a id="symbol-1d1b238d48be224b"></a>

### `SyaiDetailOtisk`

**ID: `SYMBOL-1d1b238d48be224b`.** Řádky 47–56.

```dart
enum SyaiDetailOtisk
```

**Účel:** Rozliší známý otisk a dvě vysvětlení jeho nepřítomnosti.

**Vstupy:** znamy, poPrvniHodnote, neznamyPoHodnote.

**Výsledek:** Jedna větev textu podpisu.

**Algoritmus:** Význam chybějícího otisku se liší podle toho, zda už byla známa hodnota.

**Účinky:** Deklarace bez změny předvoleb.

**Chyby a limity:** Známý otisk není potvrzením původu konkrétního broadcastu.

**Návaznosti:** vyberOtiskDetailuSyai a build stránky.

**Životní cyklus:** Otisk se zde jen zobrazuje; aktualizuje se s rodičovským načtením.

<a id="symbol-bed60308ff8df170"></a>

### `vyberHodnotuDetailuSyai`

**ID: `SYMBOL-bed60308ff8df170`.** Řádky 60–73.

```dart
SyaiDetailHodnota vyberHodnotuDetailuSyai({required bool nacteno, required DateTime? casVDb, required int? posledniHodnotaMs})
```

**Účel:** Zvolí, zda ukázat DB hodnotu, čas dosud nepřenesené hodnoty, čekání nebo prázdný stav.

**Vstupy:** Příznak dokončeného načtení, nullable čas DB a nullable epoch ms posledního přijetí.

**Výsledek:** SyaiDetailHodnota.

**Algoritmus:** Nenacteno má přednost. DB vítězí, pokud existuje a čas přijetí není kladný nebo není novější; jinak kladný čas dává jenVeFronte, zbytek zadna.

**Účinky:** Čistá funkce, bez IO nebo změny dat.

**Chyby a limity:** Neověřuje budoucnost ani stáří času, hodnotu glykémie ani skutečný obsah fronty. Rovnost časů vybírá DB.

**Návaznosti:** build předává `casVDb` pouze tehdy, když je zároveň DB hodnota non-null. Číselná nula se zde za null nepovažuje.

**Životní cyklus:** Vyhodnocuje snímek rodiče. Vypnutý příjem může nadále ukazovat historickou DB hodnotu.

<a id="symbol-59711ea8c3ace8f2"></a>

### `vyberOtiskDetailuSyai`

**ID: `SYMBOL-59711ea8c3ace8f2`.** Řádky 76–84.

```dart
SyaiDetailOtisk vyberOtiskDetailuSyai({required String? otisk, required bool hodnotaPrisla})
```

**Účel:** Vybere text známého nebo chybějícího otisku podpisu.

**Vstupy:** Nullable otisk a bool hodnotaPrisla.

**Výsledek:** znamy, neznamyPoHodnote nebo poPrvniHodnote.

**Algoritmus:** Každý neprázdný řetězec má přednost; jinak větví podle hodnotaPrisla.

**Účinky:** Čisté čtení argumentů.

**Chyby a limity:** Neprovádí trim, kontrolu hash formátu ani ověření podpisu; samotné mezery jsou neprázdný řetězec.

**Návaznosti:** build odvozuje hodnotaPrisla z větví zDb nebo jenVeFronte.

**Životní cyklus:** Rozhoduje pouze o vysvětlujícím textu, nezastavuje příjem.

<a id="symbol-5d30ac12556f5fb6"></a>

### `SyaiDiagnostikaRadek`

**ID: `SYMBOL-5d30ac12556f5fb6`.** Řádky 88–109.

```dart
enum SyaiDiagnostikaRadek
```

**Účel:** Pojmenuje diagnostické řádky stránky Syai včetně nového stavu selhávajícího zápisu do lokální DB.

**Vstupy:** Sedm variant: limit/neznámý stav fronty, záchrana, tři stavy pushe a dbZapisSelhava.

**Výsledek:** Enum použitý selektorem a výčtem UI textů.

**Algoritmus:** Nová varianta dbZapisSelhava je nezávislá na frontě a push stavu.

**Účinky:** Pouhá deklarace bez IO.

**Chyby a limity:** Varianta sama nedokazuje živou DB chybu; reprezentuje přítomný persistovaný čas první chyby.

**Návaznosti:** vyberDiagnostikuSyai a build SensorSyaiPage.

**Životní cyklus:** V-4 přidala sedmou variantu; stav zmizí až po odstranění diagnostických pref klíčů producentem.

<a id="symbol-78607b26b05f64b2"></a>

### `vyberDiagnostikuSyai`

**ID: `SYMBOL-78607b26b05f64b2`.** Řádky 112–136.

```dart
List<SyaiDiagnostikaRadek> vyberDiagnostikuSyai({required SyaiDiagnostikaFronty? fronta, required String? stavPushe})
```

**Účel:** Složí pořadí diagnostických řádků z DB chyby, fronty a push stavu.

**Vstupy:** Nullable SyaiDiagnostikaFronty, nullable stavPushe a volitelný dbZapisChybaOdMs.

**Výsledek:** Seznam `SyaiDiagnostikaRadek`; DB chyba je při jakémkoli non-null čase vždy první, včetně nuly nebo záporné hodnoty.

**Algoritmus:** Nejprve přidá dbZapisSelhava pro jakýkoli non-null čas, potom frontaNevime/frontaNadLimit, záchranu a jednu známou push variantu.

**Účinky:** Čistá funkce; nic nečte ani nemaže.

**Chyby a limity:** Neověřuje epochu, kladnost nebo stáří dbZapisChybaOdMs a nepoužívá počet; fronta null nevytvoří frontaNevime.

**Návaznosti:** _SensorSyaiPageState.build.

**Životní cyklus:** Vyhodnocuje poslední načtený snapshot; pořadí DB řádku před ostatními je součástí V-4 UI.

<a id="symbol-13d637fc92fff7b8"></a>

### `SensorSyaiPage`

**ID: `SYMBOL-13d637fc92fff7b8`.** Řádky 139–144.

```dart
class SensorSyaiPage extends StatefulWidget
```

**Účel:** Veřejná routovaná stránka detailu Syai s místní hodnotou, otiskem, zapínací kartou a diagnostikou včetně DB zápisu.

**Vstupy:** Volitelný widget key.

**Výsledek:** State vytvářený createState.

**Algoritmus:** Samotný widget je konfigurace; načítání provádí _SensorSyaiPageState.

**Účinky:** Konstrukce bez IO.

**Chyby a limity:** Přítomnost stránky nepotvrzuje úspěšné načtení ani běh producenta diagnostiky.

**Návaznosti:** App router pro /sensor-syai.

**Životní cyklus:** StatefulWidget po dobu otevřené routy.

<a id="symbol-b9b4a78f12079cca"></a>

### `SensorSyaiPage.new`

**ID: `SYMBOL-b9b4a78f12079cca`.** Řádky 140–140.

```dart
const SensorSyaiPage({super.key})
```

**Účel:** Předá volitelný widget key konstruktoru stránky.

**Vstupy:** Nullable key bez vlastního defaultu.

**Výsledek:** Nová konstantní konfigurace stránky.

**Algoritmus:** Pouze super.key.

**Účinky:** Žádné IO.

**Chyby a limity:** Nevytváří připojení ani nenačítá hodnotu.

**Návaznosti:** Route builder.

**Životní cyklus:** Konfigurace je neměnná, mutable data drží State.

<a id="symbol-c9ecd561818be283"></a>

### `SensorSyaiPage.createState`

**ID: `SYMBOL-c9ecd561818be283`.** Řádky 143–143.

```dart
State<SensorSyaiPage> createState()
```

**Účel:** Založí stav stránky Syai.

**Vstupy:** Žádné parametry.

**Výsledek:** Nový _SensorSyaiPageState.

**Algoritmus:** Přímá konstrukce State.

**Účinky:** Alokace stavu.

**Chyby a limity:** Není kontrolou platnosti přihlášení či senzoru.

**Návaznosti:** Flutter pro SensorSyaiPage.

**Životní cyklus:** initState následně spustí jednorázové načtení.

<a id="symbol-4c0de7b004953873"></a>

### `_SensorSyaiPageState`

**ID: `SYMBOL-4c0de7b004953873`.** Řádky 150–389.

```dart
class _SensorSyaiPageState extends State<SensorSyaiPage> with WidgetsBindingObserver
```

**Účel:** Drží snapshot detailu Syai: DB hodnotu, čas přijetí, otisk, frontovou/push diagnostiku a nově první čas i uložený počet DB chyby.

**Vstupy:** Stav vzniká přes _nacti a obnovuje se při otevření, callbacku zapínací karty, každých 20 s a po návratu aplikace z pozadí (od `8f1f03814`).

**Výsledek:** State pro vykreslení SensorSyaiPage; snapshot se obnovuje opakovaně.

**Algoritmus:** Dvě nová nullable int pole se načtou z SharedPreferences bez ohledu na zapnutí Syai.

**Účinky:** Načítá DAO, preference a diagnostiku souborové fronty; setState aktualizuje celý snapshot.

**Chyby a limity:** Společný catch může ponechat částečně načtené hodnoty a přesto nastavit _nacteno. Persistovaná DB diagnostika může být zastaralá. Volání _nacti z časovače, návratu z pozadí a callbacku karty se navzájem nevylučují; snapshot určí poslední dokončené načtení.

**Návaznosti:** Flutter životní cyklus SensorSyaiPage.

**Životní cyklus:** Od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) má periodický časovač _obnova (Timer.periodic 20 s, stejný rytmus jako SyaiZapnutiKarta), který při mounted volá _nacti, a jako WidgetsBindingObserver načte stránku znovu po návratu aplikace z pozadí (AppLifecycleState.resumed). dispose časovač zruší a observer odebere. Jde jen o zobrazení; příjem hodnot ani alarmy se nemění. APK 1.46.2+62 (nainstalované 17. 11. 2026) periodický timer nemá; rodičovský stav se tam obnoví jen při explicitním _nacti a perioda v SyaiZapnutiKarta obnovuje jen kartu.

<a id="symbol-29b17fdf4c9b6d4e"></a>

### `_SensorSyaiPageState.initState`

**ID: `SYMBOL-29b17fdf4c9b6d4e`.** Řádky 164–173.

```dart
void initState()
```

**Účel:** Po vytvoření detailu zahájí první načtení.

**Vstupy:** Žádné parametry.

**Výsledek:** void.

**Algoritmus:** super.initState, registrace observeru (WidgetsBinding.instance.addObserver), volání _nacti bez await a od `8f1f03814` (v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) založení časovače _obnova: Timer.periodic 20 s, který při mounted volá _nacti. APK 1.46.2+62 (nainstalované 17. 11. 2026) dělá jen super.initState a _nacti.

**Účinky:** Zahájí asynchronní čtení lokálních dat, zaregistruje stav jako posluchače životního cyklu aplikace a spustí periodické obnovování.

**Chyby a limity:** Nečeká na dokončení _nacti; časovač nezjišťuje, zda předchozí načtení ještě běží. Časovač i observer ruší až dispose.

**Návaznosti:** Flutter při založení State.

**Životní cyklus:** Jednou na danou instanci State; časovač pak běží do dispose.

<a id="symbol-93f4f3992c8ab7c2"></a>

### `_SensorSyaiPageState.initState.@periodic:1`

**ID: `SYMBOL-93f4f3992c8ab7c2`.** Řádky 170–172.

```dart
(_)
```

**Účel:** Callback časovače `_obnova`: každých 20 s znovu načte detail Syai.

**Vstupy:** Parametr časovače (nepoužitý).

**Výsledek:** void.

**Algoritmus:** Když je stav stále `mounted`, zavolá `_nacti` bez await. Rytmus 20 s je stejný jako u karty zapnutí `SyaiZapnutiKarta`, aby si karta a řádek „poslední hodnota“ neprotiřečily.

**Účinky:** Zahájí asynchronní čtení lokálních dat a následné vykreslení.

**Chyby a limity:** Nečeká na dokončení předchozího načtení. Po `dispose` neběží, protože časovač zruší `dispose`.

**Návaznosti:** `Timer.periodic` založený v `initState`. Test: [Testy mobilu: obnova stránky Syai](../testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md).

**Životní cyklus:** Od `initState` do `dispose`, každých 20 s. Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) tento kód nemá.

<a id="symbol-7bdb401115016c53"></a>

### `_SensorSyaiPageState.dispose`

**ID: `SYMBOL-7bdb401115016c53`.** Řádky 176–180.

```dart
void dispose()
```

**Účel:** Při zavření detailu zastaví obnovování a odhlásí sledování životního cyklu aplikace.

**Vstupy:** Žádné parametry.

**Výsledek:** void.

**Algoritmus:** Zruší časovač `_obnova` (je-li založený), odebere stav z pozorovatelů `WidgetsBinding` a zavolá `super.dispose`.

**Účinky:** Ukončí periodické načítání a příjem změn životního cyklu.

**Chyby a limity:** Už běžící `_nacti` nepřeruší; to samo kontroluje `mounted` před `setState`.

**Návaznosti:** Flutter při odstranění State. Test: [Testy mobilu: obnova stránky Syai](../testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md).

**Životní cyklus:** Jednou na instanci State. Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) tento kód nemá.

<a id="symbol-f3af66703ccd81d6"></a>

### `_SensorSyaiPageState.didChangeAppLifecycleState`

**ID: `SYMBOL-f3af66703ccd81d6`.** Řádky 187–189.

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

**Účel:** Po návratu aplikace z pozadí znovu načte detail Syai.

**Vstupy:** `state: AppLifecycleState`.

**Výsledek:** void.

**Algoritmus:** Při `AppLifecycleState.resumed` a `mounted` zavolá `_nacti`; jiné stavy ignoruje. Stránka tak po návratu neukazuje současně „Syai připojeno“ (karta) a „zatím žádná hodnota“ (stav z doby otevření).

**Účinky:** Zahájí asynchronní čtení lokálních dat.

**Chyby a limity:** Jde jen o zobrazení; příjem hodnot ani alarmy se nemění.

**Návaznosti:** `WidgetsBinding`, u kterého se stav registruje v `initState`. Test: [Testy mobilu: obnova stránky Syai](../testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md).

**Životní cyklus:** Při každé změně životního cyklu aplikace od `initState` do `dispose`. Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) tento kód nemá.

<a id="symbol-2592c18917cbbb47"></a>

### `_SensorSyaiPageState._nacti`

**ID: `SYMBOL-2592c18917cbbb47`.** Řádky 163–212.

```dart
Future<void> _nacti() async
```

**Účel:** Načte všechny podklady detailu včetně V-4 DB diagnostiky.

**Vstupy:** DAO z getIt, SharedPreferences a složka Syai.

**Výsledek:** Po mounted kontrole uloží hodnotu/čas, otisk, poslední přijetí, frontu, push stav, dbChybaOd a dbChybaPocet a nastaví _nacteno.

**Algoritmus:** DAO je volitelné; prefs se reloadnou. Poslední hodnota a push stav se čtou jen při zapnutém Syai, ale oba DB diagnostické klíče i fronta se čtou také při vypnutí.

**Účinky:** Čte DAO, prefs a filesystem diagnostiku; provede setState.

**Chyby a limity:** Jediný catch zachytí chybu kteréhokoli kroku, zaloguje ji a pokračuje s dosud načtenými lokálními proměnnými. Nepotvrzuje konzistenci dvojice čas/počet.

**Návaznosti:** initState a callback SyaiZapnutiKarta.onZmena.

**Životní cyklus:** Jednorázový snapshot; vypnutí nemaže frontu ani automaticky diagnostiku zápisu.

<a id="symbol-a172d38506d7822e"></a>

### `_SensorSyaiPageState._nacti.@setState:1`

**ID: `SYMBOL-a172d38506d7822e`.** Řádky 201–211.

```dart
()
```

**Účel:** Atomicky přenese lokálně načtený snapshot do polí State včetně dvou V-4 hodnot.

**Vstupy:** Lokální proměnné _nacti po úspěšném nebo částečně neúspěšném čtení.

**Výsledek:** Aktualizovaný state a _nacteno=true.

**Algoritmus:** Přiřadí devět datových polí, nově _dbZapisChybaOd a _dbZapisChybaPocet.

**Účinky:** Vyvolá Flutter setState a nové vykreslení.

**Chyby a limity:** Neověřuje vzájemnou konzistenci nebo epochu; null zůstává platný stav neznáma.

**Návaznosti:** _SensorSyaiPageState._nacti po mounted kontrole.

**Životní cyklus:** Callback existuje pouze během jednoho volání _nacti.

<a id="symbol-217af9c7e61bd2e0"></a>

### `_SensorSyaiPageState._cas`

**ID: `SYMBOL-217af9c7e61bd2e0`.** Řádky 214–218.

```dart
String _cas(DateTime t)
```

**Účel:** Připraví stručný čas pro řádek hodnoty.

**Vstupy:** DateTime t.

**Výsledek:** Text den. měsíc. hh:mm.

**Algoritmus:** Použije day/month/hour/minute objektu, hodiny a minuty doplní na dvě číslice.

**Účinky:** Bez IO.

**Chyby a limity:** Nedělá toLocal/toUtc, neuvádí rok, sekundy ani pásmo a nepoužívá lokalizovaný formatter.

**Návaznosti:** build pro DB čas nebo čas předvolby.

**Životní cyklus:** Formátuje přesně předaný DateTime při vykreslení.

<a id="symbol-823de5c121543c3c"></a>

### `_SensorSyaiPageState.build`

**ID: `SYMBOL-823de5c121543c3c`.** Řádky 249–388.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí detail Syai, kartu zapnutí, poslední hodnotu/otisk a diagnostické řádky včetně V-4 DB chyby.

**Vstupy:** Poslední state snapshot, l10n a MediaQuery.

**Výsledek:** Scaffold s AppCards; diagnostika se zobrazí jen při neprázdném seznamu.

**Algoritmus:** Selektor dostane dbZapisChybaOd; větev dbZapisSelhava formátuje tento epoch ms přes DateTime.fromMillisecondsSinceEpoch a _cas a předá počet _dbZapisChybaPocet ?? 0 do l10n.

**Účinky:** Deklarativní tvorba widgetů; SyaiZapnutiKarta může později zavolat _nacti.

**Chyby a limity:** Jakýkoli non-null čas se převádí bez validace rozsahu nebo kladnosti. Zobrazená nula při chybějícím počtu znamená fallback neznáma, nikoli prokázaných nula selhání.

**Návaznosti:** Flutter framework.

**Životní cyklus:** DB diagnostický řádek je první; ostatní diagnostika a nezměněná karta zůstávají současně viditelné.

## `syai_zapnuti_karta.dart`

<a id="symbol-0547d9ff140f27b7"></a>

### `SyaiZapnutiKarta`

**ID: `SYMBOL-0547d9ff140f27b7`.** Řádky 29–57.

```dart
class SyaiZapnutiKarta extends StatefulWidget
```

**Účel:** Sdílí zapínací a stavovou kartu mezi detailem a prvním průvodcem.

**Vstupy:** key, nullable onZmena, nactiSlozku, hodiny, jeAndroid a v repozitáři a ve vydaných APK od 1.46.0+60 healthConnect.

**Výsledek:** StatefulWidget s injektovatelnými závislostmi.

**Algoritmus:** Konfigurace poskytne callback, načítání složky, hodiny, případné přepsání platformy a v repozitáři a ve vydaných APK od 1.46.0+60 most SyaiHealthConnect (v testech náhrada).

**Účinky:** Konstrukce bez IO.

**Chyby a limity:** Testovací přepsání platformy či hodin není ověření skutečného Androidu.

**Návaznosti:** SensorSyaiPage a CgmConnectStep.

**Životní cyklus:** Každá karta má samostatný State a timer.

<a id="symbol-a27ff73607948033"></a>

### `SyaiZapnutiKarta.new`

**ID: `SYMBOL-a27ff73607948033`.** Řádky 30–37.

```dart
const SyaiZapnutiKarta({super.key, this.onZmena, this.nactiSlozku, this.hodiny, this.jeAndroid, this.healthConnect})
```

**Účel:** Uloží konfiguraci společné karty.

**Vstupy:** Šest volitelných argumentů v repozitáři a ve vydaných APK od 1.46.0+60, v předchozím APK 1.44.0+58 pět; vlastní pole mají null default.

**Výsledek:** Konstantní widget.

**Algoritmus:** Přímé přiřazení this a super.key.

**Účinky:** Žádné IO ani přepnutí senzoru.

**Chyby a limity:** Bez validace závislostí; nevolá callback.

**Návaznosti:** Detail s onZmena a průvodce bez něj.

**Životní cyklus:** Fallbacky se uplatní až v metodách State.

<a id="symbol-ccd0625b4ece135e"></a>

### `SyaiZapnutiKarta.createState`

**ID: `SYMBOL-ccd0625b4ece135e`.** Řádky 56–56.

```dart
State<SyaiZapnutiKarta> createState()
```

**Účel:** Vytvoří samostatný stav zapínací karty.

**Vstupy:** Bez parametrů.

**Výsledek:** Nový _SyaiZapnutiKartaState.

**Algoritmus:** Přímá konstrukce.

**Účinky:** Alokace State.

**Chyby a limity:** Nenačte předvolby před návratem.

**Návaznosti:** Flutter pro SyaiZapnutiKarta.

**Životní cyklus:** Následně initState spustí čtení a timer.

<a id="symbol-8f926d606c519ebe"></a>

### `_SyaiZapnutiKartaState`

**ID: `SYMBOL-8f926d606c519ebe`.** Řádky 59–390 (v APK 1.46.0+60 59–380).

```dart
class _SyaiZapnutiKartaState extends State<SyaiZapnutiKarta>
```

**Účel:** Řídí potvrzení, stav příjmu, varování, chybu a práci zapínací karty.

**Vstupy:** V předchozím APK 1.44.0+58 sedm interních polí včetně Timer? a SharedPreferences?; v repozitáři a ve vydaných APK od 1.46.0+60 navíc _hc (SyaiHcStav?), _hcNacteno a late final _hcMost.

**Výsledek:** Stavový UI kontroler.

**Algoritmus:** Čte předvolby každých 20 s, přepíná nastavení a mapuje pět stavů na text a barvu. V repozitáři a ve vydaných APK od 1.46.0+60 při každém načtení na Androidu dotáže i stav Health Connect a vykreslí jeho sekci. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) se mění jen `_sekceHc` (věta „neumí“ a podmínka tlačítka Povolit).

**Účinky:** Mění nastavení přes SyaiNastaveni, timer ruší v dispose.

**Chyby a limity:** Timer může zahájit další načtení před dokončením předchozího; nejsou zde generation tokens. Neovládá dávkový výpočet ani IOB.

**Návaznosti:** Flutter a uživatelské akce karty.

**Životní cyklus:** Stav, checkbox a chyba jsou místní pro instanci; předvolby jsou sdílené se službou.

<a id="symbol-672659a936fcc2bd"></a>

### `_SyaiZapnutiKartaState._ted`

**ID: `SYMBOL-672659a936fcc2bd`.** Řádky 70–70.

```dart
DateTime _ted()
```

**Účel:** Vybere zdroj aktuálního času pro stav a zapnutí.

**Vstupy:** Nullable widget.hodiny.

**Výsledek:** DateTime z funkce hodin.

**Algoritmus:** Použije widget.hodiny, jinak DateTime.now a zavolá ji.

**Účinky:** Žádný vlastní zápis.

**Chyby a limity:** Výjimku či chybný čas injektované funkce sám neřeší.

**Návaznosti:** _nacti a _zapni.

**Životní cyklus:** Hodiny čte při každém volání, neuchovává počáteční čas.

<a id="symbol-e130794eb5d16512"></a>

### `_SyaiZapnutiKartaState._android`

**ID: `SYMBOL-e130794eb5d16512`.** Řádky 72–72.

```dart
bool get _android
```

**Účel:** Určí, zda je povolené tlačítko zapnutí na dané platformě.

**Vstupy:** Nullable widget.jeAndroid nebo Platform.isAndroid.

**Výsledek:** bool.

**Algoritmus:** Null fallback, nikoli logické OR; explicitní false je zachováno.

**Účinky:** Bez IO.

**Chyby a limity:** Samotný getter neblokuje metodu _zapni při přímém zavolání ani neověřuje dostupnost aplikace Syai.

**Návaznosti:** build při textu omezení a enabled stavu zapnutí.

**Životní cyklus:** Čte se při každém build.

<a id="symbol-667e1395278ecb3d"></a>

### `_SyaiZapnutiKartaState._nactiHc`

**ID: `SYMBOL-667e1395278ecb3d`.** Řádky 77–85.

```dart
Future<void> _nactiHc() async
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): načte stav Health Connect pro sekci karty.

**Vstupy:** _android, most _hcMost.

**Výsledek:** Future\<void>; při mounted nastaví _hc (null = stav nelze zjistit) a _hcNacteno = true.

**Algoritmus:** Mimo Android hned konec; jinak await _hcMost.stav(), mounted gate, setState.

**Účinky:** Volání metody kanálu syaiHcStav (nativně samostatné vlákno, na Androidu do 13 meziprocesový dotaz).

**Chyby a limity:** Chyby kanálu převádí na null už most; zde žádný catch. Nemá ochranu proti překrytým voláním z timeru.

**Návaznosti:** _nacti (initState, timer 20 s, po zapnutí/vypnutí) a _povolHc.

**Životní cyklus:** Kontroluje mounted po await.

<a id="symbol-dfcdf8804d50e7d1"></a>

### `_SyaiZapnutiKartaState._nactiHc.@setState:1`

**ID: `SYMBOL-dfcdf8804d50e7d1`.** Řádky 81–84.

```dart
()
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): zapíše načtený stav Health Connect.

**Vstupy:** Zachycené s (SyaiHcStav?).

**Výsledek:** void setState callback.

**Algoritmus:** _hc = s; _hcNacteno = true.

**Účinky:** Rebuild karty.

**Chyby a limity:** null se uloží jako „nelze zjistit“, ne jako „nepovoleno“.

**Návaznosti:** _nactiHc.

**Životní cyklus:** Synchronní lokální změna.

<a id="symbol-742f908b593f1a7b"></a>

### `_SyaiZapnutiKartaState._povolHc`

**ID: `SYMBOL-742f908b593f1a7b`.** Řádky 87–95.

```dart
Future<void> _povolHc() async
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): otevře žádost Health Connect o čtení glukózy a čtení na pozadí a pak znovu načte stav.

**Vstupy:** Most _hcMost.

**Výsledek:** Future\<void>.

**Algoritmus:** setState(_pracuji = true); try await _hcMost.pozadat(); finally při mounted _pracuji = false; potom _nactiHc.

**Účinky:** Systémový dialog Health Connect (metoda kanálu syaiHcPozadat, jen dvě oprávnění).

**Chyby a limity:** Výsledek dialogu nevyhodnocuje, rozhoduje nový dotaz na stav. Chyba kanálu skončí jen v debugPrint mostu. První setState nemá mounted gate.

**Návaznosti:** Tlačítko „Povolit čtení z Health Connect“ v _sekceHc.

**Životní cyklus:** Během práce je tlačítko vypnuté (_pracuji).

<a id="symbol-ebeb476e60524d84"></a>

### `_SyaiZapnutiKartaState._povolHc.@setState:1`

**ID: `SYMBOL-ebeb476e60524d84`.** Řádky 88–88.

```dart
() => _pracuji = true
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): označí práci karty.

**Vstupy:** Bez vstupu.

**Výsledek:** void.

**Algoritmus:** _pracuji = true.

**Účinky:** Rebuild; tlačítka karty se vypnou.

**Chyby a limity:** Bez mounted gate.

**Návaznosti:** _povolHc.

**Životní cyklus:** Před await.

<a id="symbol-0effe46fb1afff8e"></a>

### `_SyaiZapnutiKartaState._povolHc.@setState:2`

**ID: `SYMBOL-0effe46fb1afff8e`.** Řádky 92–92.

```dart
() => _pracuji = false
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): ukončí práci karty po žádosti.

**Vstupy:** Bez vstupu.

**Výsledek:** void.

**Algoritmus:** _pracuji = false.

**Účinky:** Rebuild.

**Chyby a limity:** Volá se jen při mounted.

**Návaznosti:** finally v _povolHc.

**Životní cyklus:** Po dialogu, před novým načtením stavu.

<a id="symbol-c52c41bb85b897de"></a>

### `_SyaiZapnutiKartaState._hhmm`

**ID: `SYMBOL-c52c41bb85b897de`.** Řádky 97–98.

```dart
static String _hhmm(DateTime t)
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): formátuje čas jako HH:MM.

**Vstupy:** DateTime (místní čas z mostu).

**Výsledek:** Řetězec s doplněnými nulami.

**Algoritmus:** hour a minute přes padLeft(2, '0').

**Účinky:** Žádné.

**Chyby a limity:** Bez data a pásma; čas z jiného dne vypadá stejně.

**Návaznosti:** _sekceHc.

**Životní cyklus:** Čistá funkce.

<a id="symbol-f9a2d244418cf76e"></a>

### `_SyaiZapnutiKartaState._sekceHc`

**ID: `SYMBOL-f9a2d244418cf76e`.** Řádky 100–185 (v APK 1.46.0+60 100–175).

```dart
List<Widget> _sekceHc(AppLocalizations l10n)
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026, je i ve vydaných APK 1.46.1+61 a 1.46.2+62; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): sestaví sekci Health Connect na kartě Syai.

**Vstupy:** Lokalizace, _hc, _hcNacteno, _pracuji.

**Výsledek:** Seznam widgetů.

**Algoritmus:** Vždy nadpis „Health Connect“ a vysvětlení. Před prvním načtením nic dalšího. _hc == null ⇒ „Stav Health Connect se nepodařilo zjistit.“ a konec. Nedostupný ⇒ „Health Connect v tomto telefonu není k dispozici — hodnoty Syai nepřijdou.“ a konec. Vše povoleno ⇒ „Čtení z Health Connect je povolené ✅“. Jinak glukoza != true ⇒ chybí oprávnění ke glukóze, jinak pozadi != true ⇒ chybí čtení na pozadí; pod tím tlačítko „Povolit čtení z Health Connect“. Pak, je-li čas, „Poslední čtení z Health Connect: HH:MM“ a při chybě jiné než chybi_opravneni „Poslední čtení z Health Connect selhalo ({druh}). Zkusí se znovu za 5 minut.“ Tak v APK 1.46.0+60. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) je mezi těmito větvemi nová: glukoza je true a hc.pozadiNeumi ⇒ „Health Connect v tomto telefonu čtení na pozadí neumí — …“ (text sensorSyaiHcPozadiNeumi, ValueKey syai-hc-pozadi-neumi, barva varování); teprve jinak pozadi != true ⇒ chybí čtení na pozadí. Tlačítko „Povolit čtení z Health Connect“ se přidá jen při hc.nabidnoutPovoleni, při „neumí“ tedy ne.

**Účinky:** Žádné; tlačítko volá _povolHc.

**Chyby a limity:** glukoza == null (nevíme) se ukáže jako chybějící oprávnění (FIND-D3-973). „Poslední čtení“ je čas posledního pokusu (FIND-D3-971). Čas posledního měření se nezobrazuje. Chyba zápisu do fronty se neukáže (FIND-D3-972). nabidnoutPovoleni z mostu se nepoužívá. Od `9b636bf08` (v repozitáři a ve vydaných APK od 1.46.1+61) se nabidnoutPovoleni používá (podmínka tlačítka).

**Návaznosti:** build (jen na Androidu).

**Životní cyklus:** Přepočítá se při každém build.

<a id="symbol-02e2a9aa21bffce0"></a>

### `_SyaiZapnutiKartaState.initState`

**ID: `SYMBOL-02e2a9aa21bffce0`.** Řádky 188–193 (v APK 1.46.0+60 178–183).

```dart
void initState()
```

**Účel:** Načte stav karty a nastaví obnovu po 20 sekundách.

**Vstupy:** Žádné parametry.

**Výsledek:** void.

**Algoritmus:** super, _nacti bez await, Timer.periodic(Duration20s).

**Účinky:** Založí timer a čtení předvoleb.

**Chyby a limity:** Bez serializace dvou současných _nacti; interval není přesná garance časování platformy.

**Návaznosti:** Flutter při vytvoření State.

**Životní cyklus:** Timer žije do dispose, není rodičovským refreshem detailu.

<a id="symbol-d30dfa7b716cf0b4"></a>

### `_SyaiZapnutiKartaState.initState.@periodic:1`

**ID: `SYMBOL-d30dfa7b716cf0b4`.** Řádky 192–192 (v APK 1.46.0+60 182–182).

```dart
(_) => _nacti()
```

**Účel:** Na každém ticku timeru obnoví stav zapínací karty.

**Vstupy:** Ignorovaný Timer argument.

**Výsledek:** Future\<void> z _nacti, který periodický timer nečeká.

**Algoritmus:** Přímo zavolá _nacti.

**Účinky:** Zahájí reload předvoleb a následný setState.

**Chyby a limity:** Neobnoví rodičovský dotaz DB, diagnostiku detailu ani síťové spojení.

**Návaznosti:** Timer.periodic v initState.

**Životní cyklus:** Opakuje se přibližně každých 20s do cancel; rozpracované čtení cancel timeru nezruší.

<a id="symbol-4381ba83454a587c"></a>

### `_SyaiZapnutiKartaState.dispose`

**ID: `SYMBOL-4381ba83454a587c`.** Řádky 196–199 (v APK 1.46.0+60 186–189).

```dart
void dispose()
```

**Účel:** Zruší periodickou obnovu při odstranění karty.

**Vstupy:** Nullable _obnova.

**Výsledek:** void.

**Algoritmus:** _obnova?.cancel(), potom super.dispose().

**Účinky:** Zruší budoucí ticky timeru.

**Chyby a limity:** Nezruší již běžící asynchronní IO; _nacti použije mounted.

**Návaznosti:** Flutter při zrušení State.

**Životní cyklus:** Příjem senzoru v nastavení nevypíná.

<a id="symbol-e676a05799b5789f"></a>

### `_SyaiZapnutiKartaState._nacti`

**ID: `SYMBOL-e676a05799b5789f`.** Řádky 201–216 (v APK 1.46.0+60 191–206).

```dart
Future<void> _nacti() async
```

**Účel:** Obnoví předvolby a odvodí stav karty i varování původu.

**Vstupy:** Cached _prefs nebo getInstance, hodiny.

**Výsledek:** Při mounted nastaví prefs, stav a _varovani.

**Algoritmus:** reload kvůli jinému izolátu, mounted gate, SyaiNastaveni.stav a SyaiVarovaniStav.svitiVarovani. V repozitáři a ve vydaných APK od 1.46.0+60 po bloku try/catch vždy zavolá _nactiHc, i když čtení předvoleb selhalo.

**Účinky:** Čtení předvoleb a UI update.

**Chyby a limity:** Catch pouze debugPrint; při chybě zůstane starý zobrazený stav. Nemá zámek proti překrytým načtením.

**Návaznosti:** initState, timer a dokončení přepnutí.

**Životní cyklus:** Kontroluje mounted před setState; nevolá rodičovské onZmena při timeru. V repozitáři a ve vydaných APK od 1.46.0+60 se tím i stav Health Connect obnovuje každých 20 s.

<a id="symbol-3e2db5546c0e2e8e"></a>

### `_SyaiZapnutiKartaState._nacti.@setState:1`

**ID: `SYMBOL-3e2db5546c0e2e8e`.** Řádky 207–211 (v APK 1.46.0+60 197–201).

```dart
()
```

**Účel:** Zobrazí nově načtené předvolby, stav a varování.

**Vstupy:** Zachycené prefs; _ted().

**Výsledek:** void setState callback.

**Algoritmus:** Uloží _prefs, výsledek stav a svitiVarovani.

**Účinky:** Vyvolá rebuild potomka.

**Chyby a limity:** Výjimky v odvození zachytí vnější _nacti; změny uvnitř callbacku mohou být částečné.

**Návaznosti:** setState v _nacti.

**Životní cyklus:** Běží synchronně po reload a mounted gate.

<a id="symbol-ae301c803631c265"></a>

### `_SyaiZapnutiKartaState._zapni`

**ID: `SYMBOL-ae301c803631c265`.** Řádky 218–242 (v APK 1.46.0+60 208–232).

```dart
Future<void> _zapni() async
```

**Účel:** Po potvrzení požádá o zapnutí příjmu Syai a zobrazí případnou chybu.

**Vstupy:** Místní _potvrzeno, předvolby, složka, hodiny a lokalizace.

**Výsledek:** Future\<void>, stav se znovu načte a onZmena se zavolá po pokusu.

**Algoritmus:** Bez checkboxu nastaví chybu a skončí. Jinak busy+clearerror, get prefs/dir, await zapni; catch viditelná chyba při mounted; finally busyfalse; reload a callback.

**Účinky:** Přepíná prefs a soubory přes SyaiNastaveni, vyvolá obnovu rodiče.

**Chyby a limity:** Chyba může přijít po částečném nastavení. onZmena se volá i po zachyceném neúspěchu; metoda nemá vlastní platform guard. Callback po reload nemá vlastní mounted gate ani catch.

**Návaznosti:** Tlačítko Zapnout Syai, které build blokuje při busy/neAndroid.

**Životní cyklus:** Během čekání jsou ovladače vypnuté; operaci nezruší odstranění widgetu, mounted chrání jen vybrané UI zápisy.

<a id="symbol-92e75e5633495f05"></a>

### `_SyaiZapnutiKartaState._zapni.@setState:1`

**ID: `SYMBOL-92e75e5633495f05`.** Řádky 221–221 (v APK 1.46.0+60 211–211).

```dart
() => _chyba = l10n.sensorSyaiPotvrzeniChybi
```

**Účel:** Vysvětlí chybějící potvrzení před zapnutím.

**Vstupy:** Aktuální český či jiný lokalizovaný text.

**Výsledek:** Přiřazený text, setState použije jako void callback.

**Algoritmus:** Nastaví _chyba, _zapni potom vrátí bez IO.

**Účinky:** Pouze UI chyba.

**Chyby a limity:** Není kontrolou skutečné instalace či fungování Syai; ověřuje jen checkbox.

**Návaznosti:** První větev _zapni.

**Životní cyklus:** Zobrazí se do další změny checkboxu či pokusu.

<a id="symbol-35107d88356aa2d0"></a>

### `_SyaiZapnutiKartaState._zapni.@setState:2`

**ID: `SYMBOL-35107d88356aa2d0`.** Řádky 224–227 (v APK 1.46.0+60 214–217).

```dart
()
```

**Účel:** Označí začátek pokusu zapnutí a odstraní starou chybu.

**Vstupy:** Aktuální State.

**Výsledek:** void.

**Algoritmus:** _pracuji=true; _chyba=null.

**Účinky:** Zakáže příslušné ovladače po rebuild.

**Chyby a limity:** Nezaručuje úspěch pozdějšího IO.

**Návaznosti:** setState před try v _zapni.

**Životní cyklus:** Synchronní začátek pokusu; finally práci odblokuje pokud je mounted.

<a id="symbol-5d9a0f354a30c9cb"></a>

### `_SyaiZapnutiKartaState._zapni.@setState:3`

**ID: `SYMBOL-5d9a0f354a30c9cb`.** Řádky 235–235 (v APK 1.46.0+60 225–225).

```dart
() => _chyba = l10n.sensorSyaiChybaZapnuti('$e')
```

**Účel:** Převede zachycenou chybu zapnutí na viditelný text.

**Vstupy:** Zachycené e a lokalizace.

**Výsledek:** Chybový řetězec.

**Algoritmus:** Použije textovou reprezentaci výjimky v lokalizované zprávě.

**Účinky:** Zobrazí chybu na kartě.

**Chyby a limity:** Neprovádí rollback ani redakci textu samotné výjimky.

**Návaznosti:** catch v _zapni při mounted.

**Životní cyklus:** Po chybě pokračuje finally, nové načtení a onZmena.

<a id="symbol-bf6ecfeb873d7521"></a>

### `_SyaiZapnutiKartaState._zapni.@setState:4`

**ID: `SYMBOL-bf6ecfeb873d7521`.** Řádky 238–238 (v APK 1.46.0+60 228–228).

```dart
() => _pracuji = false
```

**Účel:** Odblokuje kartu po dokončení pokusu zapnutí.

**Vstupy:** Aktuální State.

**Výsledek:** false přiřazené v setState callbacku.

**Algoritmus:** Nastaví _pracuji=false.

**Účinky:** Obnoví dostupnost ovladačů.

**Chyby a limity:** Odblokování není potvrzením úspěšného zapnutí.

**Návaznosti:** finally _zapni pouze při mounted.

**Životní cyklus:** Proběhne po úspěchu i zachycené chybě.

<a id="symbol-244b3e0b2f17b083"></a>

### `_SyaiZapnutiKartaState._vypni`

**ID: `SYMBOL-244b3e0b2f17b083`.** Řádky 244–260 (v APK 1.46.0+60 234–250).

```dart
Future<void> _vypni() async
```

**Účel:** Požádá o vypnutí příjmu Syai a obnoví stav.

**Vstupy:** Předvolby a složka z injekce/fallbacku.

**Výsledek:** Future\<void>.

**Algoritmus:** Busy+clearerror, await SyaiNastaveni.vypni; catch jen debugPrint; finally busyfalse; _nacti a onZmena.

**Účinky:** Mění nastavení přes service, obnoví rodiče.

**Chyby a limity:** Žádný vlastní potvrzovací dialog nebo viditelná chyba catch. Callback může běžet i po selhání; metoda nemá vlastní mounted gate před závěrečným callbackem.

**Návaznosti:** Tlačítko Vypnout Syai, při busy disabled.

**Životní cyklus:** Historie/fronta se neřídí odstraněním widgetu; zachování a úklid definuje samostatná service.

<a id="symbol-b7627a45355bafd7"></a>

### `_SyaiZapnutiKartaState._vypni.@setState:1`

**ID: `SYMBOL-b7627a45355bafd7`.** Řádky 245–248 (v APK 1.46.0+60 235–238).

```dart
()
```

**Účel:** Označí počátek vypnutí a smaže dřívější viditelnou chybu.

**Vstupy:** Místní State.

**Výsledek:** void.

**Algoritmus:** Nastaví _pracuji=true, _chyba=null.

**Účinky:** Rebuild karty a blokace ovladačů.

**Chyby a limity:** Nezobrazuje chybu vypnutí předem ani nedělá potvrzovací dialog.

**Návaznosti:** První setState _vypni.

**Životní cyklus:** Do finally nebo zániku State.

<a id="symbol-b1d9b6bf94fdc58a"></a>

### `_SyaiZapnutiKartaState._vypni.@setState:2`

**ID: `SYMBOL-b1d9b6bf94fdc58a`.** Řádky 256–256 (v APK 1.46.0+60 246–246).

```dart
() => _pracuji = false
```

**Účel:** Odblokuje ovladače po pokusu vypnutí.

**Vstupy:** Místní State.

**Výsledek:** false jako přiřazená hodnota callbacku.

**Algoritmus:** _pracuji=false.

**Účinky:** Pouze změna UI.

**Chyby a limity:** Neznamená úspěšné odstranění souborového markeru či předvolby.

**Návaznosti:** finally _vypni při mounted.

**Životní cyklus:** Proběhne po úspěchu i zachycené chybě.

<a id="symbol-a9317b45a07ff61a"></a>

### `_SyaiZapnutiKartaState._textStavu`

**ID: `SYMBOL-a9317b45a07ff61a`.** Řádky 262–275 (v APK 1.46.0+60 252–265).

```dart
String _textStavu(AppLocalizations l10n)
```

**Účel:** Přiřadí pěti stavům příjmu lokalizovaný popisek.

**Vstupy:** SyaiStavPripojeni _stav a l10n.

**Výsledek:** Text stavu.

**Algoritmus:** Exhaustivní switch vypnuto/cekam/pripojeno/nicNeprislo/mlci.

**Účinky:** Bez IO nebo změny nastavení.

**Chyby a limity:** Text připojeno je stav z předvoleb, nikoli serverový handshake.

**Návaznosti:** build stavového řádku.

**Životní cyklus:** Použije naposledy načtený _stav.

<a id="symbol-9cb83d570fbbdf17"></a>

### `_SyaiZapnutiKartaState._barvaStavu`

**ID: `SYMBOL-9cb83d570fbbdf17`.** Řádky 277–289 (v APK 1.46.0+60 267–279).

```dart
Color _barvaStavu()
```

**Účel:** Přiřadí pěti stavům vizuální význam.

**Vstupy:** _stav.

**Výsledek:** Barva z tématu context.gb (v předchozím APK 1.44.0+58 i v repozitáři; dřívější konstanty DT nahradila změna a570ad11f mimo tento balík).

**Algoritmus:** Vypnuto→text3, čekání→info, připojeno→good, nic/mlci→bad, vše z context.gb.

**Účinky:** Bez IO.

**Chyby a limity:** Barva není validace hodnoty ani konektivity serveru.

**Návaznosti:** build pro ikonu a titul.

**Životní cyklus:** Synchronní mapování snímku State.

<a id="symbol-8e9f107c45de60e2"></a>

### `_SyaiZapnutiKartaState.build`

**ID: `SYMBOL-8e9f107c45de60e2`.** Řádky 292–389 (v APK 1.46.0+60 282–379).

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí stav, návod, potvrzení, přepínače a chyby společné karty.

**Vstupy:** Lokalizace, _stav, _varovani, _potvrzeno, _pracuji, _chyba, platforma; v repozitáři a ve vydaných APK od 1.46.0+60 i _hc a _hcNacteno přes _sekceHc.

**Výsledek:** AppCard.

**Algoritmus:** Odvodí zapnuto a problem; přidá platformní/problémové/varovné texty a návod. V repozitáři a ve vydaných APK od 1.46.0+60 na Androidu hned za návod vloží sekci Health Connect (_sekceHc), i při vypnutém Syai. Ve vypnuté větvi checkbox+Zapnout; v zapnuté Vypnout. Chyba na konci. Barvy textů z tématu context.gb.

**Účinky:** Předá handlery tlačítkům a checkboxu; samo nevolá přepnutí.

**Chyby a limity:** Nezaškrtnutí samo nezakazuje Zapnout; to blokuje busy nebo neAndroid. Vypnout nemá platformní blok. Varování je samostatný bool a build ho neváže na zapnuto.

**Návaznosti:** Flutter po lokálním setState a změně kontextu.

**Životní cyklus:** Jedna implementace pro průvodce a detail; pouze detail poskytuje onZmena.

<a id="symbol-0d82803b1d65e63b"></a>

### `_SyaiZapnutiKartaState.build.@onChanged:1`

**ID: `SYMBOL-0d82803b1d65e63b`.** Řádky 354–357 (v APK 1.46.0+60 344–347).

```dart
(v) => setState(() { _potvrzeno = v ?? false; _chyba = null; })
```

**Účel:** Převezme změnu checkboxu a odstraní chybu předchozího pokusu.

**Vstupy:** Nullable bool v z CheckboxListTile.

**Výsledek:** void callback.

**Algoritmus:** Obalí změnu dvou polí v setState.

**Účinky:** Pouze místní UI, žádný souhlas uložený na server.

**Chyby a limity:** Při _pracuji je handler null; změna checkboxu sama příjem nezapne.

**Návaznosti:** CheckboxListTile.onChanged v build.

**Životní cyklus:** Potvrzení žije v této instanci karty, neukládá se trvale.

<a id="symbol-4fedfeffacf8dfd6"></a>

### `_SyaiZapnutiKartaState.build.@onChanged:1.@setState:1`

**ID: `SYMBOL-4fedfeffacf8dfd6`.** Řádky 354–357 (v APK 1.46.0+60 344–347).

```dart
()
```

**Účel:** Zapíše hodnotu checkboxu a vyčistí chybu.

**Vstupy:** Zachycené nullable v.

**Výsledek:** void setState callback.

**Algoritmus:** _potvrzeno=v??false; _chyba=null.

**Účinky:** Rebuild karty.

**Chyby a limity:** Null považuje za false; žádné ověření instalace aplikace Syai.

**Návaznosti:** Vnořený setState v onChanged.

**Životní cyklus:** Synchronní lokální změna před dalším stiskem tlačítka.

## Deklarační doplněk

Enumy mají 14 variant: čtyři hodnotové, tři otiskové a sedm diagnostických. V-4 přidala `SyaiDiagnostikaRadek.dbZapisSelhava`. State stránky má devět polí, nově `_dbZapisChybaOd` a `_dbZapisChybaPocet`; zapínací widget měl ve V-4 čtyři vstupy a jeho state sedm polí; v repozitáři a ve vydaných APK od 1.46.0+60 má widget pět vstupů (nově `healthConnect`) a state devět polí a jedno `late final` pole (`_hc`, `_hcNacteno`, `_hcMost`). Přesný strojový seznam je v pracovním `DEKLARACE-SUPPLEMENT-CURRENT.json`.

## Důkazní hranice

Jakýkoli non-null `dbZapisChybaOdMs` — kladný, nulový i záporný — selektor považuje za přítomnou chybu. Build jej převádí na místní `DateTime` bez kontroly epochy. Chybějící počet zobrazuje přes `?? 0`; taková nula není důkaz nulového počtu skutečně selhaných zápisů. Producent, mazání a možné zastarání jsou popsány v technické kapitole fronty.

