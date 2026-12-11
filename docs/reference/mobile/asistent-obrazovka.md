# Reference celé obrazovky asistenta

[Reference](../README.md) · [Technický průchod](../../technika/jidlo-s-ai.md) · [Uživatelský postup](../../uzivatel/jidlo-s-ai.md)

69 karet současného celého modulu včetně U8. Dřívější význam nezměněných uzlů zachován po shodě zdrojového SHA a runtime tokenů; změny ručně aktualizovány.58 nových kontrol společného U8 toku doplňuje dřívější ověření; úplný Flutter render neproveden.

## Modul `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart`

<a id="symbol-4f29c12fca6abad9"></a>
### `_otevritNahledVychozi`

**ID:** `SYMBOL-4f29c12fca6abad9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:66`

```dart
Future<void> _otevritNahledVychozi(BuildContext context, AsistentNavrh n)
```

Otevře návrh asistenta ve společném náhledu importu katalogu.

**Vstupy, výsledek, účinky a meze:** Převezme context a AsistentNavrh, přes root navigaci otevře MealCatalogImportPage se zdroj=ai a stejným dokumentem. Čeká na návrat stránky; samo nevkládá položky, nevaliduje dokument ani nepočítá dávku.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-c96ab2c905d1f1ca"></a>
### `_otevritNahledVychozi.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-c96ab2c905d1f1ca` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:69`

```dart
(_)
```

Sestaví importní stránku pro konkrétní návrh.

**Vstupy, výsledek, účinky a meze:** Předá původní mapu n.dokument bez kopie a výslovný původ AI. Navazující import provádí vlastní kontrolu položek a vyžaduje výběr k uložení.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-a310037677276f04"></a>
### `_otevritPrihlaseniVychozi`

**ID:** `SYMBOL-a310037677276f04` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:75`

```dart
Future<void> _otevritPrihlaseniVychozi(BuildContext context)
```

Otevře samostatnou správu připojení ChatGPT nad hlavní navigací.

**Vstupy, výsledek, účinky a meze:** Použije společný root navigátor a vrací Future dokončenou po návratu. Obnovu lokálního stavu asistenta zajišťuje _prihlasit; tato funkce nezahajuje vlastní OAuth.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-cf4118b20297f3e8"></a>
### `_otevritPrihlaseniVychozi.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-cf4118b20297f3e8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:78`

```dart
(_)
```

Vytvoří samostatnou stránku nastavení ChatGPT.

**Vstupy, výsledek, účinky a meze:** Nemá vstupní účet ani token, vrací const ChatGptNastaveniPage. Její sekce používá stejnou SIWC službu jako hlavní Nastavení.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3d8d83e56ff97c3d"></a>
### `textAsistentDuvodu`

**ID:** `SYMBOL-3d8d83e56ff97c3d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:81`

```dart
String textAsistentDuvodu(AppLocalizations l10n, AsistentDuvod d)
```

Převede všech 27 důvodů chyby na lokalizované vysvětlení.

**Vstupy, výsledek, účinky a meze:** Úplný switch AsistentDuvod; místní limit doplní aktuální maxDotazu=300. Nečte síť, oprávnění ani čas; neúspěch nastavení, účtu, odpovědi a fotografie jsou oddělené textové větve.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-51f30a84cf7bb98e"></a>
### `textDoby`

**ID:** `SYMBOL-51f30a84cf7bb98e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:116`

```dart
String textDoby(AppLocalizations l10n, Duration d)
```

Zformátuje dobu do dalšího pokusu na minuty nebo hodiny a minuty.

**Vstupy, výsledek, účinky a meze:** Nejprve vezme celé d.inSeconds, vydělí 60 a zaokrouhlí nahoru, minimum je jedna minuta i pro nulu/zápornou dobu. Od 60 minut používá hodiny a zbytek, i 0 minut. Zlomek sekundy se ztratí před zaokrouhlením: 60,5 s zobrazuje 1 min. Nejde o živý odpočet.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e80fa0b61c27fdcc"></a>
### `_Zprava`

**ID:** `SYMBOL-e80fa0b61c27fdcc` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:125`

```dart
class _Zprava
```

Přenáší jednu zprávu zobrazeného rozhovoru pouze v paměti stránky.

**Vstupy, výsledek, účinky a meze:** Vedle role/textu/návrhu/chyby/webpříznaku drží celý AsistentOdpoved a záměr fotografie odpovědi pro opětovné otevření kontroly U8. Neuchovává bajty fotografie ani seznam názvů použitý konkrétním dotazem.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-beada23e49adf2b9"></a>
### `_Zprava.uzivatel`

**ID:** `SYMBOL-beada23e49adf2b9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:129`

```dart
_Zprava.uzivatel(this.text, {this.zamerFotky})
      : jeUzivatel = true,
        navrh = null,
        chyba = null,
        webNedostupny = false,
        odpoved = null,
        zamerOdpovedi = null
```

Vytvoří uživatelskou bublinu s textem a případným záměrem fotografie.

**Vstupy, výsledek, účinky a meze:** JeUzivatel=true, navrh/chyba/odpoved/zamerOdpovedi null, webfalse. Volitelný zamerFotky je označení, nikoli bajty.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-6c01b4dd0080e434"></a>
### `_Zprava.asistent`

**ID:** `SYMBOL-6c01b4dd0080e434` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:137`

```dart
_Zprava.asistent(
    this.text, {
    this.navrh,
    this.webNedostupny = false,
    this.odpoved,
    this.zamerOdpovedi,
  })  : jeUzivatel = false,
        chyba = null,
        zamerFotky = null
```

Vytvoří bublinu asistenta s návrhem a celým výsledkem U8.

**Vstupy, výsledek, účinky a meze:** Text poziční; optional navrh/webNedostupny/odpoved/zamerOdpovedi. Rolefalse, chyba/zamerFotky null. Konstruktor nevyžaduje vzájemnou konzistenci navrh a odpoved.navrh.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-79c2149a0cf58332"></a>
### `_Zprava.chyba`

**ID:** `SYMBOL-79c2149a0cf58332` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:147`

```dart
_Zprava.chyba(AsistentChyba this.chyba)
      : jeUzivatel = false,
        text = '',
        navrh = null,
        webNedostupny = false,
        zamerFotky = null,
        odpoved = null,
        zamerOdpovedi = null
```

Vytvoří chybovou bublinu bez návrhu a úspěšné odpovědi.

**Vstupy, výsledek, účinky a meze:** AsistentChyba; textprázdný, rolefalse, navrh/zamerFotky/odpoved/zamerOdpovedi null, webfalse. Nejde o tah v odesílané úspěšné historii.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-8be2b16369c0f329"></a>
### `AsistentPage`

**ID:** `SYMBOL-8be2b16369c0f329` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:168`

```dart
class AsistentPage
```

Nabízí sdílený textový/fotografický rozhovor pro katalog i záznam jídla.

**Vstupy, výsledek, účinky a meze:** Optional závislosti a nové titul/úvod/názvy/predDotazem/poOdpovedi/zadatRucne. Při všechnull zůstává katalogový importní tok. Služba a navazující obrazovky provádějí vlastní činnost; stránka sama jídlo nezapisuje.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-0e356423071e81bc"></a>
### `AsistentPage.new`

**ID:** `SYMBOL-0e356423071e81bc` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:169`

```dart
const AsistentPage({
    super.key,
    this.asistent,
    this.siwc,
    this.otevritNahled,
    this.otevritPrihlaseni,
    this.otevritOdkaz,
    this.vybratFotku,
    this.prevestFotku,
    this.titulek,
    this.uvod,
    this.nazvyKatalogu,
    this.predDotazem,
    this.poOdpovedi,
    this.zadatRucne,
  })
```

Převezme služby a volitelné rozšíření rozhovoru pro U8.

**Vstupy, výsledek, účinky a meze:** Const constructor, defaultnull. Přítomnost nazvyKatalogu zvolí katalogově informovaný dotaz; poOdpovedi změní zpracování výsledku. Samotné předání callbacků je nespouští.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-be84783278d907f6"></a>
### `AsistentPage.createState`

**ID:** `SYMBOL-be84783278d907f6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:219`

```dart
State<AsistentPage> createState()
```

Vytvoří nový stav a prázdnou konverzaci pro nové vložení stránky.

**Vstupy, výsledek, účinky a meze:** Vrací _AsistentPageState. Návrat z podstránky zachová stávající State; jeho nové vytvoření naopak založí prázdné seznamy a příznaky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-fcba9781a7461ee6"></a>
### `_AsistentPageState`

**ID:** `SYMBOL-fcba9781a7461ee6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:223`

```dart
class _AsistentPageState
```

Udržuje konverzaci, textovou historii, přílohu, kvótu a stav běhu.

**Vstupy, výsledek, účinky a meze:** Bubliny nyní mají celou odpověď pro návrat do kontroly U8. Jeden _bezi/_zruseni pro stránku; není generace předběžného katalogového dialogu ani vazba seznamu názvů na každou bublinu. Starší lifecycle/fotografické meze platí dál.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-027c144bf4f4d30d"></a>
### `_AsistentPageState.initState`

**ID:** `SYMBOL-027c144bf4f4d30d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:251`

```dart
void initState()
```

Při vložení stránky spustí načtení připojení.

**Vstupy, výsledek, účinky a meze:** Po super.initState volá unawaited(_nacistStav). UI nejprve zobrazuje spinner. Nezachycuje případnou pozdější chybu uvítacího dialogu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-642439a1debad08b"></a>
### `_AsistentPageState.dispose`

**ID:** `SYMBOL-642439a1debad08b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:257`

```dart
void dispose()
```

Při opuštění stránky požádá o zrušení dotazu a uvolní ovladače.

**Vstupy, výsledek, účinky a meze:** Volá _zruseni?.zrusit, dispose textového a posuvného controlleru, poté super. Nečeká na síťové zrušení, neruší čekající převod fotografie a explicitně nemaže obsah seznamů/bajtů. Mounted kontroly chrání pozdní výsledky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e931d1cda50cd4e0"></a>
### `_AsistentPageState._nacistStav`

**ID:** `SYMBOL-e931d1cda50cd4e0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:266`

```dart
Future<void> _nacistStav()
```

Načte stav SIWC a podle oprávnění připraví použití asistenta.

**Vstupy, výsledek, účinky a meze:** Jakoukoli výjimku stav() přeloží na nepřihlášeno s ulozisteNecitelne. Po await kontroluje mounted, uloží stav; pouze přihlášený s asistentPovolen načte limit a nabídne uvítání. Není zde generace načtení ani vymazání rozhovoru při změně účtu. Chyba uvítání se šíří.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-65fcbb672616dc0c"></a>
### `_AsistentPageState._nacistStav.@setState:1`

**ID:** `SYMBOL-65fcbb672616dc0c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:274`

```dart
()
```

Zapíše právě přečtený stav připojení do stránky.

**Vstupy, výsledek, účinky a meze:** Volající už zkontroloval mounted. Callback mění pouze _stav, zachovává zprávy, historii, poslední dotaz a fotografie pro opakování.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-c3bced64ef01f428"></a>
### `_AsistentPageState._nacistLimit`

**ID:** `SYMBOL-c3bced64ef01f428` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:287`

```dart
Future<void> _nacistLimit()
```

Obnoví zobrazený místní počet dotazů a čekání.

**Vstupy, výsledek, účinky a meze:** Postupně čeká na zbyvaDotazu a casDoDalsihoDotazu; teprve po obou výsledcích a kontrole mounted zapíše oba údaje. Při libovolné chybě ponechá staré hodnoty. Nemá timer; vypršení kvóty samo neobnoví tlačítka.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-94adef2925d7d826"></a>
### `_AsistentPageState._nacistLimit.@setState:1`

**ID:** `SYMBOL-94adef2925d7d826` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:292`

```dart
()
```

Společně nahradí viditelný zbytek dotazů a čekací dobu.

**Vstupy, výsledek, účinky a meze:** Zapisuje dvě lokální hodnoty získané postupnými čteními. Není to rezervace dalšího dotazu ani atomický snímek úložiště; síťová služba limit kontroluje znovu při odesílání.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-8c9a08b835f3f16c"></a>
### `_AsistentPageState._prihlasit`

**ID:** `SYMBOL-8c9a08b835f3f16c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:301`

```dart
Future<void> _prihlasit()
```

Otevře správu připojení a po návratu znovu načte stav.

**Vstupy, výsledek, účinky a meze:** Použije předaný callback nebo výchozí stránku, čeká, pak při mounted zavolá _nacistStav. Výjimku navigace nepřekládá. Změna účtu neodstraní předchozí historii ani uložený návrh.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3f7b0fc0e90613bb"></a>
### `_AsistentPageState._odeslatZPole`

**ID:** `SYMBOL-3f7b0fc0e90613bb` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:306`

```dart
Future<void> _odeslatZPole()
```

Převezme draft a volitelně nabídne místní katalog před odesláním.

**Vstupy, výsledek, účinky a meze:** Trim textu, snapshotfotky; prázdný bezfoto/busy/příprava→return. PredDotazem pouze pro neprázdný text bezfoto; false nebo !mounted ponechá draft. Po await se znovu neověříbusy. Pak clearpole, uživatelská bublina, vyprázdnění přílohy/chyby a unawaited _odeslat. Předběžná chyba je mimo sendcatch.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-b5ae59e0e3b7b47b"></a>
### `_AsistentPageState._odeslatZPole.@setState:1`

**ID:** `SYMBOL-b5ae59e0e3b7b47b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:319`

```dart
()
```

Přesune dotaz z editoru do viditelného rozhovoru.

**Vstupy, výsledek, účinky a meze:** Přidá uživatelskou zprávu jen s textem a záměrem, nastaví _fotka a _vadaFotky na null. Fotografie je dál předaná síťové cestě a může zůstat v _posledniFotka po chybě.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-9402b9202f74a31a"></a>
### `_AsistentPageState._zkusitZnovu`

**ID:** `SYMBOL-9402b9202f74a31a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:327`

```dart
Future<void> _zkusitZnovu(AsistentChyba e)
```

Zopakuje poslední dotaz po opravitelné chybě.

**Vstupy, výsledek, účinky a meze:** Bez posledního textu nebo při _bezi nic neudělá. Při limitPlanu nejprve resetuje pauzu služby. Posílá stejný text i poslední neúspěšnou fotografii; nepřidává druhou uživatelskou bublinu, nekontroluje _pripravujeFotku a neobnovuje již spotřebovaný místní počet.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-6cb05b6773f5db47"></a>
### `_AsistentPageState._prilozitFotku`

**ID:** `SYMBOL-6cb05b6773f5db47` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:336`

```dart
Future<void> _prilozitFotku()
```

Vybere zdroj fotografie, načte bajty a připraví je k odeslání.

**Vstupy, výsledek, účinky a meze:** Běh/preparace blokují vstup. Sheet vybere camera/gallery; null nebo unmounted skončí. Selhání pickeru přidá fotkaNenactena a ponechá starý snímek. Po načtení nastaví přípravu, čeká na původní pripravitFotku, chybu převodu mapuje na fotkaFormat. Výsledek při mounted nahradí přílohu nebo ji zruší; chybějící generace dovolí pozdní přepsání uživatelského odebrání.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="ui-bb781a5ef8312f6f"></a>

**Místo otevření (spodní panel)** `UI-bb781a5ef8312f6f` · `showModalBottomSheet` · `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:341`: přiložení fotky v asistentovi otevře spodní panel s úchytem, nadpisem „Fotka jídla nebo obalu“, krátkou poznámkou a volbami „Fotoaparát“ a „Galerie“. Volba spustí výběr fotky a její přípravu k odeslání; zavření panelu nic nepřiloží. Při běžícím dotazu nebo přípravě fotky se panel neotevře.

<a id="symbol-d18b9ecd9c3257ee"></a>
### `_AsistentPageState._prilozitFotku.@builder:1`

**ID:** `SYMBOL-d18b9ecd9c3257ee` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:344`

```dart
(ctx)
```

Vytvoří panel výběru fotoaparátu nebo galerie.

**Vstupy, výsledek, účinky a meze:** SafeArea se dvěma řádky a lokalizovaným upozorněním na obsah fotografie. Text nikam se neukládá je silnější než doložené chování nativního pickeru s cache; technická dokumentace tuto hranici výslovně uvádí.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-4d16305a3f9e3811"></a>
### `_AsistentPageState._prilozitFotku.@builder:1.@onTap:1`

**ID:** `SYMBOL-4d16305a3f9e3811` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:368`

```dart
()
```

Vrátí ze spodního panelu volbu fotoaparátu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop předá ImageSource.camera; fotografování zahajuje až pokračování hlavního helperu. Nevytváří fotografii ani oprávnění samo.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-786c06216eb15732"></a>
### `_AsistentPageState._prilozitFotku.@builder:1.@onTap:2`

**ID:** `SYMBOL-786c06216eb15732` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:374`

```dart
()
```

Vrátí ze spodního panelu volbu galerie.

**Vstupy, výsledek, účinky a meze:** Navigator.pop předá ImageSource.gallery. Zrušení panelu vrací null a již přiložený snímek zachová.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3fa668eb1436c08f"></a>
### `_AsistentPageState._prilozitFotku.@setState:1`

**ID:** `SYMBOL-3fa668eb1436c08f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:388`

```dart
()
```

Ukáže důvod selhání načtení fotografie.

**Vstupy, výsledek, účinky a meze:** Nastaví pouze _vadaFotky=fotkaNenactena; dřívější _fotka zůstává přiložená. Před dalším odesláním je třeba ověřit náhled, protože chybové hlášení samo přílohu neodstranilo.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-f2cad3cee72857ac"></a>
### `_AsistentPageState._prilozitFotku.@setState:2`

**ID:** `SYMBOL-f2cad3cee72857ac` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:396`

```dart
()
```

Označí běžící přípravu už načtených bajtů.

**Vstupy, výsledek, účinky a meze:** Nastaví _pripravujeFotku=true až po návratu pickeru. Během samotného systémového výběru tento příznak není nastaven. Blokuje nové odeslání z pole a další přiložení.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-19305f7e5fa2a965"></a>
### `_AsistentPageState._prilozitFotku.@setState:3`

**ID:** `SYMBOL-19305f7e5fa2a965` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:407`

```dart
()
```

Zobrazí dokončenou přílohu nebo důvod jejího odmítnutí.

**Vstupy, výsledek, účinky a meze:** Zruší příznak přípravy, zapíše hotovo.vada a bajty jen při vada=null. Není zde porovnání generace výběru, takže pozdní výsledek může vrátit ručně odstraněnou fotografii.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-ae4063554a139a35"></a>
### `_AsistentPageState._odebratFotku`

**ID:** `SYMBOL-ae4063554a139a35` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:414`

```dart
void _odebratFotku()
```

Odstraní právě viditelnou přílohu a její chybové vysvětlení.

**Vstupy, výsledek, účinky a meze:** Mění _fotka/_vadaFotky na null; nemění záměr, _posledniFotka ani čekající převod. Odebrání nové přílohy proto nemaže snímek uchovaný k opakování posledního neúspěšného dotazu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-2bf761bdb84ccdce"></a>
### `_AsistentPageState._odebratFotku.@setState:1`

**ID:** `SYMBOL-2bf761bdb84ccdce` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:414`

```dart
()
```

Provede místní vyčištění přílohy v editoru.

**Vstupy, výsledek, účinky a meze:** Dvě nullable hodnoty se nastaví na null. Nejde o mazání nativní cache, zrušení odeslaného požadavku ani potvrzení odstranění fotografie u poskytovatele.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-c2d666920e8d176e"></a>
### `_AsistentPageState._odeslat`

**ID:** `SYMBOL-c2d666920e8d176e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:419`

```dart
Future<void> _odeslat(String text, {AsistentFotka? fotka})
```

Vede jeden UI pokus a předá úspěch importnímu náhledu nebo U8 callbacku.

**Vstupy, výsledek, účinky a meze:** Nastavíbusy/cancel/poslednídotaz/foto a živýtext. Kopiehistorie; namescallback→novámetoda služby s await načtenými názvy, jinak běžnáfoto/textvětev. Úspěch při mounted přidá historiia bublinu včetně celéodpovědi/záměru; finally uvolníspolečnýbusy. Po kvótě poOdpovedi pro návrh/nebo shodu; jinak běžnýnáhled. Navazujícíchyba je mimo catch. Přímé volání nemá vlastníbusyguard; souběh předběžných dialogů může přepsatspolečnýstav.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-d3b5fedb5a1d4fec"></a>
### `_AsistentPageState._odeslat.@setState:1`

**ID:** `SYMBOL-d3b5fedb5a1d4fec` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:421`

```dart
()
```

Přepne stránku do čekání a zapamatuje vstup pro opakování.

**Vstupy, výsledek, účinky a meze:** Nastaví _bezi=true, prázdný živý text, nový token, text a případné bajty poslední fotografie. Žádný limit paměti pro fotografii nad rámec navazujících helperů tu není.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e2f8deeb4c1a8018"></a>
### `_AsistentPageState._odeslat.priTextu`

**ID:** `SYMBOL-e2f8deeb4c1a8018` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:430`

```dart
void priTextu(String t)
```

Přebírá průběžný text streamu pro živou bublinu.

**Vstupy, výsledek, účinky a meze:** Pokud je stránka stále připojená, uloží celý předaný řetězec a naplánuje posun dolů. Nenakládá s textem jako HTML; callback nemá vlastní kontrolu účtu/generace dotazu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-77e3dfaa8d772589"></a>
### `_AsistentPageState._odeslat.priTextu.@setState:1`

**ID:** `SYMBOL-77e3dfaa8d772589` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:432`

```dart
()
```

Nahradí průběžně zobrazený text odpovědi.

**Vstupy, výsledek, účinky a meze:** Přepisuje _zivyText celým t; nespojuje delty sám. Jeho volající očekává, že sestavení průběžného textu již provedl parser služby.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-b7deea6a94e3a5a2"></a>
### `_AsistentPageState._odeslat.@setState:2`

**ID:** `SYMBOL-b7deea6a94e3a5a2` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:467`

```dart
()
```

Uloží úspěšný tah a bublinu s úplnou odpovědí.

**Vstupy, výsledek, účinky a meze:** Fotku do historie nahradí textem, _posledniFotka=null. Odpovědní text trim nebo placeholder počtu návrhu, jinak žádný odpovědní tah. Bublina nese odpoved/zamerOdpovedi. Webnedostupný ukáže nejvýš jednou. Nenese konkrétní seznam odeslaných jmen.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-a1101529a5cb5aa0"></a>
### `_AsistentPageState._odeslat.@setState:3`

**ID:** `SYMBOL-a1101529a5cb5aa0` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:503`

```dart
()
```

Přidá konkrétní chybu služby do konverzace.

**Vstupy, výsledek, účinky a meze:** Uchová původní AsistentChyba v _Zprava.chyba, takže UI může ukázat další pokus, přihlášení nebo správu využití. Nepřidává neúspěšný dotaz ani chybu do _historie.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-d533085dfb8112db"></a>
### `_AsistentPageState._odeslat.@setState:4`

**ID:** `SYMBOL-d533085dfb8112db` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:507`

```dart
()
```

Zobrazí obecnou chybu při neočekávané výjimce.

**Vstupy, výsledek, účinky a meze:** Vytvoří AsistentChyba(chybaOpenAi) bez původního obsahu výjimky. Tato cesta může pokrýt i místní problém služby; její text není důkazem zavinění poskytovatelem.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-dac03c0d4db5ae1e"></a>
### `_AsistentPageState._odeslat.@setState:5`

**ID:** `SYMBOL-dac03c0d4db5ae1e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:514`

```dart
()
```

Po skončení dotazu obnoví ovládání stránky.

**Vstupy, výsledek, účinky a meze:** Nastaví _bezi=false, vyčistí živý text a cancel token. Ponechává poslední dotaz a při chybě také jeho snímek pro ruční opakování; nevrací místní kvótu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-ebd1a09103cb072a"></a>
### `_AsistentPageState._nacistNazvyKatalogu`

**ID:** `SYMBOL-ebd1a09103cb072a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:535`

```dart
Future<List<String>> _nacistNazvyKatalogu()
```

Načte jména pro nový dotaz a při chybě pokračuje bez seznamu.

**Vstupy, výsledek, účinky a meze:** Nullcallback→const[]. Jinak awaitprovider; catch zaloguje pouze u8_nazvy_katalogu_chyba a vrátí[]. Nevyčistí případnou cizí cache uvnitř provideru a nekontroluje zrušení během jeho čekání.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-25edcad5bab59b7a"></a>
### `_AsistentPageState._otevritNavrh`

**ID:** `SYMBOL-25edcad5bab59b7a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:547`

```dart
Future<void> _otevritNavrh(AsistentNavrh navrh)
```

Předá konkrétní návrh náhledu importu.

**Vstupy, výsledek, účinky a meze:** Po kontrole mounted použije testovací callback nebo výchozí root navigaci. Čeká na návrat; není zde vlastní kontrola účtu, duplicity, probíhajícího dotazu nebo opakovaného otevření, tyto podmínky mají UI a import.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-fabb5325ed22f5b4"></a>
### `_AsistentPageState._otevritZBubliny`

**ID:** `SYMBOL-fabb5325ed22f5b4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:552`

```dart
Future<void> _otevritZBubliny(_Zprava z)
```

Znovu otevře výsledek starší bubliny podle režimu stránky.

**Vstupy, výsledek, účinky a meze:** Pokud poOdpovedi a odpoved existují, při mounted předá celou odpověď a záměr a vrátí se. Jinak nenull navrh jde do _otevritNavrh. Tlačítko v buildu vzniká jen u bubliny s navrh, takže metoda není běžně dosažitelná u shody bez návrhu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-fd26de4773bd6952"></a>
### `_AsistentPageState._zastavit`

**ID:** `SYMBOL-fd26de4773bd6952` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:565`

```dart
void _zastavit()
```

Požádá token právě běžícího dotazu o zrušení.

**Vstupy, výsledek, účinky a meze:** Nullable volání zrusit; neukládá chybovou bublinu samo, čeká na zpracování ve službě. Zastavení nedokládá vrácení kvóty ani odvolání již doručeného požadavku.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-fe4f75ca11177c9c"></a>
### `_AsistentPageState._dolu`

**ID:** `SYMBOL-fe4f75ca11177c9c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:567`

```dart
void _dolu()
```

Naplánuje posun konverzace na konec po snímku UI.

**Vstupy, výsledek, účinky a meze:** Registruje addPostFrameCallback při novém textu a stavu. Nekontroluje, zda si uživatel právě čte starší zprávy; žádné plynulé scrollování nebo slučování více callbacků tu není.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-7b64703ab577542a"></a>
### `_AsistentPageState._dolu.@addPostFrameCallback:1`

**ID:** `SYMBOL-7b64703ab577542a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:568`

```dart
(_)
```

Posune připojený scroll controller na maximální rozsah.

**Vstupy, výsledek, účinky a meze:** Bez hasClients skončí. Jinak jumpTo(maxScrollExtent), bez dalšího mounted testu. Ověřen předávací nosič, nikoli skutečné chování Flutteru po odstranění stránky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-b0e3870aa17f1aea"></a>
### `_AsistentPageState.build`

**ID:** `SYMBOL-b0e3870aa17f1aea` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:574`

```dart
Widget build(BuildContext context)
```

Vybere načítání, autorizovaný rozhovor nebo přihlašovací vysvětlení.

**Vstupy, výsledek, účinky a meze:** Nadpis widget.titulek??lokalizovanýdefault. SwitchSIWC povolí rozhovor jenpři asistentPovolen; ostatnístavy příslušnýdůvod. Nevytvářízápis jídla; render nebyl spuštěn.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-fedde9b978c9fd9d"></a>
### `_AsistentPageState._bezPrihlaseni`

**ID:** `SYMBOL-fedde9b978c9fd9d` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:594`

```dart
Widget _bezPrihlaseni(AppLocalizations l10n, SiwcDuvod? duvod)
```

Vysvětlí chybějící přístup asistenta a nabídne přihlášení či ruční jídlo.

**Vstupy, výsledek, účinky a meze:** Původnídůvod/nastavení a tlačítko doChatGPT. Pokud widget.zadatRucne!=null, přidá ručníalternativu i bezAI přihlášení. Nic seautomaticky neodesílá.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e842c53d12c653c9"></a>
### `_AsistentPageState._bezPrihlaseni.@onPressed:1`

**ID:** `SYMBOL-e842c53d12c653c9` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:617`

```dart
()
```

Z nedostupného asistenta otevře přihlášení.

**Vstupy, výsledek, účinky a meze:** Spustí _prihlasit bez čekání callbacku widgetu. Po návratu tato metoda obnoví stav; chyba navigace nemá zde vlastní obsluhu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3a267cfe8644ffd1"></a>
### `_AsistentPageState._konverzace`

**ID:** `SYMBOL-3a267cfe8644ffd1` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:635`

```dart
Widget _konverzace(AppLocalizations l10n)
```

Sestaví rozhovor s kvótou, přílohou a rozšířením pro jídlo.

**Vstupy, výsledek, účinky a meze:** Widget.uvod??default, oznámeníplánu a správyvyužití, bubliny, živýtext, kvóta, pole/foto/odeslatstop. Horníručnítlačítko jenpři callbacku, při_bezi vypnuté. PoleonSubmitted volá novouasync _odeslatZPole bezawait. Odeslánípřed katalogovým dialogem zatímnemábusy; render pouze staticky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-490d81bafbad2cab"></a>
### `_AsistentPageState._konverzace.@onPressed:1`

**ID:** `SYMBOL-490d81bafbad2cab` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:657`

```dart
()
```

Z horního pruhu otevře správu využití.

**Vstupy, výsledek, účinky a meze:** Volá společný otevritSpravovatVyuziti s předaným openerem bez čekání. Nezastavuje dotaz a nepotvrzuje navýšení či obnovení limitu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-590dca998ea454c4"></a>
### `_AsistentPageState._konverzace.@callback:1`

**ID:** `SYMBOL-590dca998ea454c4` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:727`

```dart
()
```

Spustí přiložení fotografie z tlačítka fotoaparátu.

**Vstupy, výsledek, účinky a meze:** Callback existuje jen mimo běh, vyčerpání a převod. Volá unawaited(_prilozitFotku), samotný helper má další lokální ochranu běhu/preparace.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-80a38362ad60f67a"></a>
### `_AsistentPageState._konverzace.@onSubmitted:1`

**ID:** `SYMBOL-80a38362ad60f67a` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:739`

```dart
(_)
```

Spustí odeslání draftu při potvrzení klávesnicí.

**Vstupy, výsledek, účinky a meze:** Unawaited(_odeslatZPole()); metoda sama ověří prázdnývstup/busy/přípravufotky a případnýkatalog. Callbacknezachytává samostatně chybu předběžné nabídky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-86af5c71d2096fbc"></a>
### `_AsistentPageState._konverzace.@callback:2`

**ID:** `SYMBOL-86af5c71d2096fbc` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:764`

```dart
()
```

Spustí async odeslání z hlavního tlačítka.

**Vstupy, výsledek, účinky a meze:** Unawaited(_odeslatZPole()); builder jej poskytuje mimo běh/přípravu a nevyčerpanoukvótu. Předběžnéawait může zůstat souběžněvolatelné.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e5d7aecda2e2c85c"></a>
### `_AsistentPageState._nahledFotky`

**ID:** `SYMBOL-e5d7aecda2e2c85c` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:775`

```dart
Widget _nahledFotky(AppLocalizations l10n)
```

Ukáže chybu přílohy, miniaturu, odebrání a účel fotografie.

**Vstupy, výsledek, účinky a meze:** Při bajtech vykreslí 56×56 Image.memory, při chybě dekódování ikonu. Dvě volby etiketa/talíř mění záměr; odebrání a chips blokuje pouze _bezi, nikoli příprava. Při současném starém snímku a chybě pickeru jsou vidět oboje.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3ff0846f67db3dae"></a>
### `_AsistentPageState._nahledFotky.@errorBuilder:1`

**ID:** `SYMBOL-3ff0846f67db3dae` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:804`

```dart
(_, __, ___)
```

Nahradí nevykreslitelný náhled ikonou obrázku.

**Vstupy, výsledek, účinky a meze:** Vrací čtverec 56×56 s ikonou a ignoruje konkrétní výjimku. Nemění _fotka ani _vadaFotky, a proto samotné selhání miniatury snímek nevyřadí z odeslání.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-6d4fabc731df2091"></a>
### `_AsistentPageState._nahledFotky.@callback:1`

**ID:** `SYMBOL-6d4fabc731df2091` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:827`

```dart
(_)
```

Zvolí interpretaci fotografie jako etikety.

**Vstupy, výsledek, účinky a meze:** Hodnotu selected z ChoiceChip ignoruje; setState vždy nastaví etiketa. Dostupnost řídí pouze stav běžícího dotazu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-54eb97a7c0274fd8"></a>
### `_AsistentPageState._nahledFotky.@callback:1.@setState:1`

**ID:** `SYMBOL-54eb97a7c0274fd8` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:828`

```dart
()
```

Uloží záměr etikety do rozepsané přílohy.

**Vstupy, výsledek, účinky a meze:** Změní pouze _zamer. Přesný význam pro prompt doplňuje textDotazuSFotkou; bajty se změnou záměru nemění.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-2c875329dc08300f"></a>
### `_AsistentPageState._nahledFotky.@callback:2`

**ID:** `SYMBOL-2c875329dc08300f` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:836`

```dart
(_)
```

Zvolí interpretaci fotografie jako jídla na talíři.

**Vstupy, výsledek, účinky a meze:** Bez ohledu na bool selected nastaví talir. Neodhaduje hmotnost, nedoplňuje živiny a neodesílá nic bez následného dotazu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-3cd93fa75dda8d5e"></a>
### `_AsistentPageState._nahledFotky.@callback:2.@setState:1`

**ID:** `SYMBOL-3cd93fa75dda8d5e` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:836`

```dart
()
```

Uloží záměr talíře do rozepsané přílohy.

**Vstupy, výsledek, účinky a meze:** Mění pouze _zamer. Výběr ovlivní až příští AsistentFotka vytvořenou z pole; již neúspěšný snímek uchovaný pro opakování si zachová původní záměr.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-6913bfbcaf266ea7"></a>
### `_AsistentPageState._zivaBublina`

**ID:** `SYMBOL-6913bfbcaf266ea7` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:848`

```dart
Widget _zivaBublina(AppLocalizations l10n)
```

Ukáže čekání a průběžný prostý text odpovědi.

**Vstupy, výsledek, účinky a meze:** Levá bublina s indikátorem a ChatGPT odpovídá; text jen neprázdný. Zde nejsou návrhy, HTML, odkazy vykonávané modelem ani tlačítko uložení.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-17661c68bf3d7976"></a>
### `_AsistentPageState._bublina`

**ID:** `SYMBOL-17661c68bf3d7976` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:874`

```dart
Widget _bublina(AppLocalizations l10n, _Zprava z, int i)
```

Zobrazí uživatelský text/fotoštítek nebo odpověď, poznámku a návrh.

**Vstupy, výsledek, účinky a meze:** TextjakoText bezHTML. AI bublina ukáže webovéomezení a limitnávrhu; tlačítkoZkontrolovatjenkdyžnavrh!=null, při_bezi vypnuté. Nově otevírá _otevritZBubliny. Samostatnáshoda beznavrhu nemá tímto buildem tlačítko pro návrat kdialogu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e65dacf5a4d51557"></a>
### `_AsistentPageState._bublina.@callback:1`

**ID:** `SYMBOL-e65dacf5a4d51557` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:931`

```dart
()
```

Otevře kontrolu či náhled uložené bubliny bez čekání callbacku.

**Vstupy, výsledek, účinky a meze:** Unawaited(_otevritZBubliny(z)); přepne podlepoOdpovedi/odpoved, nikoli jen podle navrh. Chybanavigace má stejnoumez jakoautomatickéotevření.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-836b76b739694cf6"></a>
### `_AsistentPageState._chybaBublina`

**ID:** `SYMBOL-836b76b739694cf6` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:939`

```dart
Widget _chybaBublina(AppLocalizations l10n, AsistentChyba e, int i)
```

Sestaví vysvětlení chyby a dostupné opravné akce.

**Vstupy, výsledek, účinky a meze:** Důvod/detail/plaintext, čekání, kód/requestId a dřívější správa/přihlášení/retry posledníchyby. Při zadatRucne přidá ručníalternativu; tento chybovýcallback není podmíněný _bezi, na rozdíl od horního. Render staticky.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-59acb345d2e74bce"></a>
### `_AsistentPageState._chybaBublina.@onPressed:1`

**ID:** `SYMBOL-59acb345d2e74bce` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:978`

```dart
()
```

Z chybové bubliny otevře správu využití.

**Vstupy, výsledek, účinky a meze:** Volá sdílený helper, který potlačuje neúspěch otevření. Neodstraňuje chybovou zprávu a nerestartuje dotaz.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-c5886c1257025425"></a>
### `_AsistentPageState._chybaBublina.@onPressed:2`

**ID:** `SYMBOL-c5886c1257025425` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:985`

```dart
()
```

Z chybové bubliny přejde ke správě přihlášení.

**Vstupy, výsledek, účinky a meze:** Spustí _prihlasit bez čekání. Callback nemá blokaci _bezi; při starší chybě může otevřít správu, i když už probíhá nový dotaz.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-02e5fb19e739776b"></a>
### `_AsistentPageState._chybaBublina.@callback:1`

**ID:** `SYMBOL-02e5fb19e739776b` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:991`

```dart
()
```

Spustí ruční opakování posledního chybného dotazu.

**Vstupy, výsledek, účinky a meze:** Volá _zkusitZnovu(e). Podmínku poslední bubliny a getter lzeZkusitZnovu nastavuje builder; helper sám kontroluje jen existenci textu/běh a případnou pauzu plánu.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

<a id="symbol-e8bdbb228bbb7040"></a>
### `_AsistentPageState._obal`

**ID:** `SYMBOL-e8bdbb228bbb7040` · **Umístění:** `mobile/lib/presentation/pages/meals_catalog/asistent_page.dart:1007`

```dart
Widget _obal({
    required Key key,
    required bool vpravo,
    required List<Widget> deti,
    Color? barva,
  })
```

Sjednotí rozměry a pozadí konverzačních bublin.

**Vstupy, výsledek, účinky a meze:** Zadaný key, strana, děti a volitelná barva; zarovnání vlevo/vpravo, šířka nejvýše 520, vnitřní odsazení 10, dolní mezera 10 a zaoblení DT.rCard. Výchozí barva závisí na roli. Bez přístupu ke službám nebo změny dat.

**Souvislosti:** [Původní společný rozhovor](../../technika/asistent-obrazovka.md), [režim jídla a jeho hranice](../../technika/jidlo-s-ai.md), [služba](../../technika/asistent-shoda-jidla.md).

