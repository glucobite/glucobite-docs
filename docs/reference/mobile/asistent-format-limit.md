# Reference datových pomocníků asistenta katalogu

[Reference](../README.md) · [Data a odpověď](../../technika/asistent-data-a-odpoved.md) · [Místní limit](../../technika/asistent-mistni-limit.md)

95 karet sedmi celých aktuálních modulů; 196 izolovaných kontrol. Aktuální U6-8 převod formátů a pracovní U6-F1 podmíněný úklid. Původní katalogový validátor, skutečný balík path pro Windows/POSIX, preference/picker/dekodér jako výslovné náhrady. Mazání jen syntetického souboru uvnitř dokumentace; žádná skutečná fotografie, účet či telefon. [Platnost vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/core/ai/asistent/asistent_chyba.dart`

<a id="symbol-9ca9fada42a56bca"></a>
### `AsistentDuvod`

**ID:** `SYMBOL-9ca9fada42a56bca` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:5`

```dart
enum AsistentDuvod
```

Rozlišuje 27 důvodů, proč asistent nemohl dokončit úkol.

**Vstupy, výsledek, účinky a meze:** Kódy pokrývají plán, nárok, dostupnost, model/funkci, přihlášení/oprávnění, nastavení/odmítnutí, síť/čas/stream, prázdný či neplatný výstup, místní limit, zrušení/souběh, modely, text a čtyři fotografické chyby. Enum nic nezjišťuje; příčinu stanovuje služba, český text a tlačítka vytváří UI. Kód není důkaz reálného nároku konkrétního účtu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-5c70c8ab813fb658"></a>
### `AsistentChyba`

**ID:** `SYMBOL-5c70c8ab813fb658` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:109`

```dart
class AsistentChyba
```

Přenáší typ problému a podklady pro chybovou bublinu.

**Vstupy, výsledek, účinky a meze:** Povinný důvod, volitelný technický kód, HTTP stav, ID požadavku, detail odmítnutí, čekání Duration a důvod SIWC. Getter akce vychází jen z důvodu. Třída sama nezkracuje detail ani nesanitizuje kód/ID; omezení musí udělat volající. Nemění úložiště ani síť.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-5bebc4b4005917f9"></a>
### `AsistentChyba.new`

**ID:** `SYMBOL-5bebc4b4005917f9` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:112`

```dart
const AsistentChyba(
    this.duvod, {
    this.kod,
    this.httpStatus,
    this.requestId,
    this.detail,
    this.dalsiPokusZa,
    this.siwcDuvod,
  })
```

Vytvoří popis jedné chyby bez dalších účinků.

**Vstupy, výsledek, účinky a meze:** Přebírá hodnoty beze změny; i dlouhý detail nebo neupravený requestId jsou technicky možné. Null označuje nedostupný detail. DalsiPokusZa je trvání do dalšího místního pokusu, ne čas resetu plánu poskytovatele.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-183be50805f88951"></a>
### `AsistentChyba.nabidnoutSpravovatVyuziti`

**ID:** `SYMBOL-183be50805f88951` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:141`

```dart
bool get nabidnoutSpravovatVyuziti
```

Určí, zda nabídnout správu využití ChatGPT.

**Vstupy, výsledek, účinky a meze:** True pouze pro limitPlanu a nemaNarok. Neotvírá URL a neověřuje dostupnost jeho obsahu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b38e6715e70943cc"></a>
### `AsistentChyba.nabidnoutPrihlaseni`

**ID:** `SYMBOL-b38e6715e70943cc` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:145`

```dart
bool get nabidnoutPrihlaseni
```

Určí, zda nabídnout nové přihlášení.

**Vstupy, výsledek, účinky a meze:** True pro prihlaseniNeplati, neprihlaseno nebo chybiOpravneni; samotnou obnovu ani OAuth nezahajuje.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-7c17fbaef2b786c2"></a>
### `AsistentChyba.lzeZkusitZnovu`

**ID:** `SYMBOL-7c17fbaef2b786c2` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:151`

```dart
bool get lzeZkusitZnovu
```

Vybere chyby s ručním opakováním stejného dotazu.

**Vstupy, výsledek, účinky a meze:** True pro nedostupne, sit, casovyLimit, nedokonceno, preruseno, chybaOpenAi, prazdnyVysledek, neplatnyVystup, zruseno, modelNedostupny a limitPlanu. Ostatní včetně fotografických chyb false. To je nabídka UI, nikoli automatické opakování.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b1ea06b8c1342e48"></a>
### `AsistentChyba.toString`

**ID:** `SYMBOL-b1ea06b8c1342e48` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_chyba.dart:168`

```dart
String toString()
```

Sestaví krátký technický popis chyby.

**Vstupy, výsledek, účinky a meze:** Zahrnuje důvod a nepřítomností řízená pole kod/http/requestId. Vynechává detail, čas čekání a siwcDuvod; neupravuje však předaný kód a requestId. Proto nejde o obecnou redakci libovolných tajných údajů.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

## Modul `mobile/lib/core/ai/asistent/asistent_konstanty.dart`

<a id="symbol-ede1361962bc01fc"></a>
### `AsistentKonstanty`

**ID:** `SYMBOL-ede1361962bc01fc` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_konstanty.dart:1`

```dart
class AsistentKonstanty
```

Souhrn pevné konfigurace klienta asistenta.

**Vstupy, výsledek, účinky a meze:** Adresy /v1/models, /v1/responses a správy využití; 300 místních dotazů za klouzavých 24 h, nejvýše 50 zobrazených položek, limit odpovědi 120 s, cache modelů 24 h, šest předchozích zpráv, 2000 UTF-16 jednotek textu. Fotografie nejvýše 1500000 bajtů, požadavek výběru 1280×1280 a kvalita 85. Čekání pro 503 je 2 a 8 s; namespace glucobite, funkce navrhni_polozky. Preference modelů gpt-5.4-mini, gpt-5.2-mini, gpt-5.1-mini, gpt-5-mini jsou pravidlo aplikace, ne záruka dostupnosti. ZakazanaPole je sada 16 klíčů kontrolovaná při ověřování, ne automatický filtr obecného JSON. Dostupnost U6 určuje vydání. U6-8 přidává stranyPrevoduFotky=[1280,1024,800,640] pro postupné pokusy o překódování.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

**Místa čtení konfigurace asistenta.** Jde o konstanty `static const` třídy `AsistentKonstanty` (`mobile/lib/core/ai/asistent/asistent_konstanty.dart`). Uživatel je v aplikaci nemění, mění se jen novým sestavením. Kotva řádku je vlastní kotvou ID.

| ID | Konstanta a hodnota | Kdo ji čte a účinek |
|---|---|---|
| <a id="cfg-ai-maxdotazu"></a>`CFG-AI-MAXDOTAZU` | `maxDotazu` = `300` dotazů | Výchozí `max` třídy `AsistentLimit`: nejvýš 300 odeslaných dotazů v klouzavém okně. Stejné číslo ukazuje hláška místního limitu a počet zbývajících dotazů na obrazovce asistenta. |
| <a id="cfg-ai-oknolimitu"></a>`CFG-AI-OKNOLIMITU` | `oknoLimitu` = `Duration(hours: 24)` | Výchozí `okno` třídy `AsistentLimit`: časy starší než 24 h (a časy v budoucnosti) se do limitu nepočítají. |
| <a id="cfg-ai-maxpolozek"></a>`CFG-AI-MAXPOLOZEK` | `maxPolozek` = `50` položek | `_navrhZPolozek` ponechá prvních 50 položek odpovědi; stejné číslo se dosadí do věty pokynu „Nejvýš … položek“. |
| <a id="cfg-ai-limitodpovedi"></a>`CFG-AI-LIMITODPOVEDI` | `limitOdpovedi` = `Duration(seconds: 120)` | Výchozí parametr konstruktoru `AsistentKatalogu`: konečný termín jednoho požadavku na seznam modelů i jedné streamované odpovědi. |
| <a id="cfg-ai-platnostmodelu"></a>`CFG-AI-PLATNOSTMODELU` | `platnostModelu` = `Duration(hours: 24)` | Seznam modelů pro tentýž účet se 24 h bere z paměťové cache; po uplynutí nebo s `obnovit` se načte znovu. |
| <a id="cfg-ai-maxtahuhistorie"></a>`CFG-AI-MAXTAHUHISTORIE` | `maxTahuHistorie` = `6` tahů | `sestavitTeloPozadavku` vloží do požadavku jen posledních šest tahů historie konverzace. |
| <a id="cfg-ai-maxdelkadotazu"></a>`CFG-AI-MAXDELKADOTAZU` | `maxDelkaDotazu` = `2000` znaků (UTF-16) | Delší text po oříznutí zastaví `_zeptatSe` chybou `dlouhyDotaz` ještě před odesláním; stejné číslo je `maxLength` vstupního pole. |
| <a id="cfg-ai-maxbajtufotky"></a>`CFG-AI-MAXBAJTUFOTKY` | `maxBajtuFotky` = `1500000` bajtů | Větší fotka vede v `zkontrolovatFotku` k důvodu `fotkaVelka` a neodešle se; `pripravitFotku` k této mezi převádí jiné formáty. |
| <a id="cfg-ai-maxstranafotky"></a>`CFG-AI-MAXSTRANAFOTKY` | `maxStranaFotky` = `1280` px | `maxWidth` a `maxHeight` výběru fotky přes `image_picker`. |
| <a id="cfg-ai-kvalitafotky"></a>`CFG-AI-KVALITAFOTKY` | `kvalitaFotky` = `85` | `imageQuality` výběru fotky přes `image_picker`. |
| <a id="cfg-ai-cekanipri503"></a>`CFG-AI-CEKANIPRI503` | `cekaniPri503` = `[2 s, 8 s]` | Při odpovědi 503 nejvýš dvě automatická opakování s těmito čekáními; čekání lze zrušit. |

## Modul `mobile/lib/core/ai/asistent/asistent_fotka.dart`

<a id="symbol-2bdbf74ecfd85a12"></a>
### `ZamerFotky`

**ID:** `SYMBOL-2bdbf74ecfd85a12` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:23`

```dart
enum ZamerFotky
```

Rozlišuje čtení etikety a odhad jídla na talíři.

**Vstupy, výsledek, účinky a meze:** Etiketa žádá přepis údajů; talir žádá rozpoznání, případný dotaz na porci a označení odhadu. Enum neklasifikuje obraz ani nezaručuje správnost modelu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-7cc2650d40e5eac0"></a>
### `AsistentFotka`

**ID:** `SYMBOL-7cc2650d40e5eac0` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:33`

```dart
class AsistentFotka
```

Drží bajty jedné přiložené fotografie a její záměr.

**Vstupy, výsledek, účinky a meze:** Uint8List se nezkopíruje a nezamkne, takže změna původního seznamu mění budoucí dataUrl. Objekt sám neověřuje formát, velikost, rozměry či metadata. DataUrl rozpoznává MIME z bajtů. Příprava a kontrola jsou samostatné funkce; textová historie neobsahuje přílohu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-c7a56121af61479a"></a>
### `AsistentFotka.new`

**ID:** `SYMBOL-c7a56121af61479a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:38`

```dart
const AsistentFotka(this.bajty, {required this.zamer})
```

Vytvoří fotografickou přílohu bez kontroly obsahu.

**Vstupy, výsledek, účinky a meze:** Povinné bajty a pojmenovaný záměr, obě hodnoty jen převezme. ZkontrolovatFotku musí zavolat nadřazená služba/UI. Žádný zápis ani síť.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-51745bdcc11afa90"></a>
### `AsistentFotka.dataUrl`

**ID:** `SYMBOL-51745bdcc11afa90` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:43`

```dart
String get dataUrl
```

Zakóduje aktuální bajty do obrazového vstupu se zjištěným MIME.

**Vstupy, výsledek, účinky a meze:** MimeFotky určí image/jpeg, image/png, image/webp nebo image/gif. Při null se použije záložní image/jpeg, ačkoli služba takový vstup standardně odmítne. Celé bajty se převedou do Base64 bez samostatného odstranění metadat nebo překódování. Vytváří paměťový řetězec; 1500000 bajtů má 2000000 Base64 znaků plus prefix.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-4aa7250487a57324"></a>
### `AsistentFotka.toString`

**ID:** `SYMBOL-4aa7250487a57324` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:49`

```dart
String toString()
```

Vypíše pouze záměr a počet bajtů fotografie.

**Vstupy, výsledek, účinky a meze:** Bez Base64 a obrazového obsahu; délka odpovídá aktuálnímu seznamu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-da791b1eb5194e35"></a>
### `FormatFotky`

**ID:** `SYMBOL-da791b1eb5194e35` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:60`

```dart
enum FormatFotky
```

Rozlišuje formáty před odesláním či převodem obrázku.

**Vstupy, výsledek, účinky a meze:** JPEG, PNG, WebP, GIF, HEIF, BMP nebo neznámý. Rodina HEIF zahrnuje podle major brand také AVIF; enum sám obraz nedekóduje.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-e5ef349622fea3a7"></a>
### `_ascii`

**ID:** `SYMBOL-e5ef349622fea3a7` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:63`

```dart
bool _ascii(List<int> b, int od, String s)
```

Porovná úsek bajtů s konkrétní ASCII značkou.

**Vstupy, výsledek, účinky a meze:** Vstupní seznam, offset a text. Pokud délka nestačí, false; jinak porovná jednotlivé codeUnitAt. Offset sám nevaliduje, interní volání používají nezáporné konstanty či kontrolovaný index. Žádná změna seznamu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-3215263c91ff28a3"></a>
### `rozpoznatFormat`

**ID:** `SYMBOL-3215263c91ff28a3` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:87`

```dart
FormatFotky rozpoznatFormat(List<int> b)
```

Určí kandidátní formát z krátké signatury.

**Vstupy, výsledek, účinky a meze:** Pořadí: FF D8 FF → JPEG; první čtyři bajty 89 50 4E 47 → PNG; RIFF na 0 a WEBP na 8 → WebP; GIF87a/GIF89a → GIF; ftyp na 4 a známý čtyřznakový major brand na 8 → HEIF; BM → BMP; jinak neznámý. Nečte celý kontejner, rozměry ani kompatibilní HEIF značky za major brand. Značky jsou přesné a citlivé na velikost písmen.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b4ec4068574902a6"></a>
### `jeJpeg`

**ID:** `SYMBOL-b4ec4068574902a6` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:110`

```dart
bool jeJpeg(List<int> b)
```

Ověří, že rozpoznatFormat vrací JPEG.

**Vstupy, výsledek, účinky a meze:** Deleguje novému rozpoznávači; tříbajtová signatura stále není úplná validace JPEG ani jeho rozměrů/metadat.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-c33840956dd2f19e"></a>
### `_jeAnimovanyGif`

**ID:** `SYMBOL-c33840956dd2f19e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:113`

```dart
bool _jeAnimovanyGif(List<int> b)
```

Hledá značku smyčky GIF jako důvod k převodu na statický obrázek.

**Vstupy, výsledek, účinky a meze:** Od offsetu 6 prohledá bajty na přesný text NETSCAPE2.0. Jde o heuristiku podle řetězce, ne parsování počtu snímků; animace bez této značky se takto neprokáže a náhodný výskyt značky může převod vyvolat.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-aea413d99fb220fb"></a>
### `_jeAnimovanyWebp`

**ID:** `SYMBOL-aea413d99fb220fb` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:124`

```dart
bool _jeAnimovanyWebp(List<int> b)
```

Zkontroluje příznak animace v očekávaném místě WebP.

**Vstupy, výsledek, účinky a meze:** Vyžaduje délku>20, VP8X na offsetu 12 a bit0x02 v bajtu 20. Nepřechází obecný seznam chunků a nepoužívá dekodér.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-6e9f8484956eafe6"></a>
### `mimeFotky`

**ID:** `SYMBOL-6e9f8484956eafe6` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:128`

```dart
String? mimeFotky(List<int> b)
```

Určí, zda může obrázek jít přímo do těla požadavku a pod jakým MIME.

**Vstupy, výsledek, účinky a meze:** JPEG/PNG vrací přímo, WebP/GIF jen když příslušná heuristika neoznačí animaci. HEIF/BMP/neznámý a označená animace vrací null a příprava zkusí převod. Není to úplná kontrola dekódovatelnosti ani záruka přijetí poskytovatelem.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-2457c3ca578fec7f"></a>
### `zkontrolovatFotku`

**ID:** `SYMBOL-2457c3ca578fec7f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:138`

```dart
AsistentDuvod? zkontrolovatFotku(List<int> bajty)
```

Vrátí důvod odmítnutí připravené přílohy před odesláním.

**Vstupy, výsledek, účinky a meze:** Prázdné bajty nebo null z mimeFotky → fotkaFormat; potom délka>1500000 → fotkaVelka; jinak null. Přesná mez povolená, formát má přednost před velikostí. Funkce sama obrázek nepřevádí; o to se při přiložení stará pripravitFotku.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-f1695ab2ef3e5d5e"></a>
### `prevestFotkuNaPng`

**ID:** `SYMBOL-f1695ab2ef3e5d5e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:159`

```dart
Future<Uint8List?> prevestFotkuNaPng(Uint8List bajty, int maxStrana)
```

Zkusí z původních bajtů získat první snímek a překódovat jej do PNG.

**Vstupy, výsledek, účinky a meze:** Vytvoří ui.ImmutableBuffer, codec s callbackem cílových rozměrů, přečte první frame a jeho image.toByteData(PNG). Null data či výjimka vrací null. Vrací pohled na přesný offset a délku ByteData. Finally uvolní získaný Image a Codec; převzetí bufferu je kontrakt Flutter API. Žádný vlastní souborový zápis či síť. Kontroly použily výslovný codec/image nosič, skutečné dekódování HEIF/PNG na telefonu neprovedeno.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-0b0d03b3a3636d59"></a>
### `prevestFotkuNaPng.@getTargetSize:1`

**ID:** `SYMBOL-0b0d03b3a3636d59` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:170`

```dart
(int w, int h)
```

Omezí delší stranu obrázku bez zvětšování menšího vstupu.

**Vstupy, výsledek, účinky a meze:** Pokud šířka i výška≤maxStrana, vrátí oba původní rozměry. Jinak u w≥h nastaví pouze width=maxStrana, u portrétu pouze height=maxStrana; druhou stranu dopočítává codec podle svého kontraktu. Parametr se zde nevaliduje; běžná příprava používá kladné pevné hodnoty.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-8f5cf10cae833bb7"></a>
### `pripravitFotku`

**ID:** `SYMBOL-8f5cf10cae833bb7` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:196`

```dart
Future<PripravenaFotka> pripravitFotku(
  Uint8List bajty, {
  PrevestFotku? prevest,
})
```

Připraví obrázek z výběru pro asistenta nebo vrátí konkrétní vadu.

**Vstupy, výsledek, účinky a meze:** Prázdný vstup → fotkaFormat. Rozpoznaný přímo odesílatelný formát do 1500000 bajtů vrátí původní referenci bez dekódování. Ostatní zkouší překódovat z původních bajtů postupně s delší stranou1280,1024,800,640. První nenull/neprázdný rozpoznaný výsledek do limitu přijme; nerozlišuje, zda náhradní převodník opravdu vrátil PNG. Chyba/null/neznámý formát okamžitě ukončí smyčku jako fotkaFormat, pokud dosud žádný převod nešel přečíst, jinak fotkaVelka. Čtyři nadlimitní výsledky → fotkaVelka. Bez odeslání a bez změny kvóty. Sám neomezuje původní počet pixelů ani vstupní velikost před dekódováním.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-a0863dd9fccc955c"></a>
### `vychoziTextFotky`

**ID:** `SYMBOL-a0863dd9fccc955c` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:238`

```dart
String vychoziTextFotky(ZamerFotky z)
```

Dodá český dotaz při odeslání fotografie bez vlastního textu.

**Vstupy, výsledek, účinky a meze:** Etiketa žádá přečíst tabulku a navrhnout položku; talíř rozpoznat a odhadnout porci, případně se doptat. Text je instrukce pro model, mimo lokalizované UI.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-f58f6a3e81508a84"></a>
### `_uvodFotky`

**ID:** `SYMBOL-f58f6a3e81508a84` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:249`

```dart
String _uvodFotky(ZamerFotky z)
```

Označí typ fotografie před vlastním textem uživatele.

**Vstupy, výsledek, účinky a meze:** Pro etiketu a talíř vrací odpovídající českou větu v závorkách. Používá textKFotce, žádná analýza obrázku.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-da2a294a3777d577"></a>
### `textKFotce`

**ID:** `SYMBOL-da2a294a3777d577` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:255`

```dart
String textKFotce(String text, ZamerFotky z)
```

Spojí záměr fotografie s textem aktuálního dotazu.

**Vstupy, výsledek, účinky a meze:** Vstup ořízne trim; při prázdném použije vychoziTextFotky, jinak úvod a jednu mezeru před oříznutým textem. Sám nehlídá délku; služba kontroluje vlastní napsaný text ještě před doplněním úvodu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b4ded47b26c2aea8"></a>
### `zastupceFotky`

**ID:** `SYMBOL-b4ded47b26c2aea8` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:263`

```dart
String zastupceFotky(ZamerFotky z)
```

Vrátí textový štítek pro historii bez obrazových bajtů.

**Vstupy, výsledek, účinky a meze:** Přesně (fotka obalu) nebo (fotka jídla). Neodstraňuje ani nevymazává původní přílohu z jiných proměnných.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-e984b1820d1d3ff3"></a>
### `textTahuSFotkou`

**ID:** `SYMBOL-e984b1820d1d3ff3` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:269`

```dart
String textTahuSFotkou(String text, ZamerFotky z)
```

Vytvoří text předchozí zprávy s fotografií.

**Vstupy, výsledek, účinky a meze:** Vrací samotný štítek pro prázdný trimovaný vstup, jinak štítek, mezeru a trimovaný text. Je to obsah historie pro další tahy; opakování stejného požadavku je samostatná cesta služby/UI.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-26a834d44f9cc399"></a>
### `vybratFotkuImagePicker`

**ID:** `SYMBOL-26a834d44f9cc399` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:279`

```dart
Future<Uint8List?> vybratFotkuImagePicker(ImageSource zdroj)
```

Vybere snímek a po úspěšném čtení se pokusí uklidit jeho dočasnou kopii.

**Vstupy, výsledek, účinky a meze:** Předá ImageSource, maxWidth/maxHeight1280 a imageQuality85; null znamená zrušení. Jinak předá x.path a x.readAsBytes do precistAUkliditFotku. Chyba výběru/čtení se šíří, úklid se po chybě čtení neprovede. Chyby mazání se potlačí; bajty se vrátí až po doběhnutí pokusu o úklid. Jde pouze o vrácenou cestu, ne prohlídku celé cache, odstranění EXIF nebo nativní garanci bez diskového zápisu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-563b0383deaf4ee5"></a>
### `_vychoziDocasnaSlozka`

**ID:** `SYMBOL-563b0383deaf4ee5` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:307`

```dart
Future<String?> _vychoziDocasnaSlozka()
```

Získá cestu do dočasného adresáře aplikace.

**Vstupy, výsledek, účinky a meze:** Čeká na getTemporaryDirectory a vrátí path. Tato tenká obálka chybu nepohlcuje; zachytí ji až smazatDocasnouFotku. Ve zdejší kontrole nahradil systémový provider výslovný nosič.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-647a457e6e9b0e49"></a>
### `_vychoziSmazat`

**ID:** `SYMBOL-647a457e6e9b0e49` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:310`

```dart
Future<void> _vychoziSmazat(String cesta)
```

Odstraní konkrétní soubor, pokud podle File.existsSync existuje.

**Vstupy, výsledek, účinky a meze:** Neprovádí vlastní kontrolu povoleného adresáře; tu má volající. Po kladném existsSync čeká na File.delete, nepoužívá recursive. Neexistující cesta je úspěšný no-op; výjimka se šíří do obalu úklidu. Skutečný soubor byl ověřen pouze na syntetické fixture uvnitř dokumentace.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-d5a0d99a343c35c8"></a>
### `leziUvnitrSlozky`

**ID:** `SYMBOL-d5a0d99a343c35c8` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:315`

```dart
bool leziUvnitrSlozky(String cesta, String slozka)
```

Lexikálně ověří, zda cesta patří pod zadaný kořen.

**Vstupy, výsledek, účinky a meze:** Prázdný/jen mezerový vstup odmítne. Nad původním netrimovaným řetězcem provede p.absolute, p.normalize a p.isWithin. Kořen sám, sousední prefix a únik přes .. odmítne. Relativní cesta se vztahuje k pracovnímu adresáři. Neověřuje existenci, vlastníka ani rozlišení symbolických odkazů. Původní tělo prověřeno se skutečným balíkem path pro Windows a s výslovným POSIX kontextem.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-aa60584b6c85b6d4"></a>
### `smazatDocasnouFotku`

**ID:** `SYMBOL-aa60584b6c85b6d4` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:323`

```dart
Future<bool> smazatDocasnouFotku(
  String cesta, {
  DocasnaSlozkaAppky? docasnaSlozka,
  SmazatSoubor? smazat,
})
```

Podmíněně zkusí odstranit vrácený snímek uvnitř dočasného adresáře.

**Vstupy, výsledek, účinky a meze:** Načte předaný/výchozí kořen, null či cesta mimo kořen vrátí false. Jinak čeká na předaný/výchozí deleter a vrátí true. Veškeré výjimky pohlcuje, loguje jen runtimeType a vrací false. True znamená dokončený deleter; i již neexistující soubor tak vrací true. Nemá časový limit ani ověření konečné existence.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-173fb3957c5e563e"></a>
### `precistAUkliditFotku`

**ID:** `SYMBOL-173fb3957c5e563e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_fotka.dart:343`

```dart
Future<Uint8List> precistAUkliditFotku(
  String cesta,
  Future<Uint8List> Function() precist, {
  DocasnaSlozkaAppky? docasnaSlozka,
  SmazatSoubor? smazat,
})
```

Přečte bajty snímku a následně počká na pokus o úklid.

**Vstupy, výsledek, účinky a meze:** Nejprve await precist(), potom await smazatDocasnouFotku a nakonec původní Uint8List bez kopie. Výsledek bool úklidu ignoruje. Není zde finally: chyba čtení se šíří a úklid nezačne; chyba mazání nebrání vrácení bajtů, ale nekončící mazání či provider může vrácení zdržet bez vlastní časové meze.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

## Modul `mobile/lib/core/ai/asistent/asistent_limit.dart`

<a id="symbol-df24bff5b40a6072"></a>
### `AsistentLimitUloziste`

**ID:** `SYMBOL-df24bff5b40a6072` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:8`

```dart
class AsistentLimitUloziste
```

Oddělí pravidlo limitu od místa uložení časů.

**Vstupy, výsledek, účinky a meze:** Asynchronní seznam int milisekund od Unix epochy. Kontrakt nemá účet, transakci ani synchronizaci více instancí; tyto vlastnosti nelze předpokládat jen z rozhraní.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-0f3ddfd286c45426"></a>
### `AsistentLimitUloziste.nacist`

**ID:** `SYMBOL-0f3ddfd286c45426` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:11`

```dart
Future<List<int>> nacist()
```

Předepisuje načtení odesílacích časů.

**Vstupy, výsledek, účinky a meze:** Vrací Future seznamu int; validaci stáří a třídění provádí AsistentLimit, kopírování záleží na implementaci.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-fc29746e418a714e"></a>
### `AsistentLimitUloziste.ulozit`

**ID:** `SYMBOL-fc29746e418a714e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:12`

```dart
Future<void> ulozit(List<int> casy)
```

Předepisuje nahrazení seznamu časů.

**Vstupy, výsledek, účinky a meze:** Future\<void> nemá samostatný návrat trvalého potvrzení zápisu. Chybové a souběžné chování určuje implementace.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-31d5451ddde06d2c"></a>
### `AsistentLimitPrefs`

**ID:** `SYMBOL-31d5451ddde06d2c` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:15`

```dart
class AsistentLimitPrefs
```

Uloží místní počítadlo do preferencí telefonu.

**Vstupy, výsledek, účinky a meze:** Klíč u5_asistent_dotazy_v1 obsahuje seznam řetězců s časy, bez obsahu dotazu a ID účtu. Zdroj neodděluje více ChatGPT účtů; úklid GlucoBite účtu je další samostatné pravidlo. Chyby čtení se převádějí na prázdný seznam.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-ab9e745ded4e27b7"></a>
### `AsistentLimitPrefs.nacist`

**ID:** `SYMBOL-ab9e745ded4e27b7` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:19`

```dart
Future<List<int>> nacist()
```

Přečte časy a zahodí neparsovatelné položky.

**Vstupy, výsledek, účinky a meze:** GetInstance → getStringList nebo prázdný seznam → int.tryParse → whereType\<int>. Záporné časy a duplicity zatím zůstávají. Jakákoli výjimka vrací prázdno, ne chybový stav; nic nečistí na disku.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-442b8c1809e24aad"></a>
### `AsistentLimitPrefs.ulozit`

**ID:** `SYMBOL-442b8c1809e24aad` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:30`

```dart
Future<void> ulozit(List<int> casy)
```

Přepíše preferenci řetězcovými časy.

**Vstupy, výsledek, účinky a meze:** Každé int převede na desetinný text a čeká na setStringList. Výjimka se šíří, booleanské false se však ignoruje; úspěšný Future\<void> proto nemusí znamenat uložený počet.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-7b39fee29d79b06f"></a>
### `AsistentLimitPrefs.ulozit.@map:1`

**ID:** `SYMBOL-7b39fee29d79b06f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:33`

```dart
(c)
```

Převede jediný čas na text preference.

**Vstupy, výsledek, účinky a meze:** Interpolace celého int bez změny jednotky; neformátuje lokální datum a nefiltruje rozsah.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-f114a2bfc3c77956"></a>
### `AsistentLimitVPameti`

**ID:** `SYMBOL-f114a2bfc3c77956` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:37`

```dart
class AsistentLimitVPameti
```

Nabízí náhradní úložiště pro izolované ověření.

**Vstupy, výsledek, účinky a meze:** Veřejný seznam casy začíná prázdný; načítání a zápis kopírují seznamy. Nevytváří disk ani další ochranu souběhu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b495031a2d62f2f8"></a>
### `AsistentLimitVPameti.nacist`

**ID:** `SYMBOL-b495031a2d62f2f8` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:41`

```dart
Future<List<int>> nacist()
```

Vrátí kopii paměťového seznamu.

**Vstupy, výsledek, účinky a meze:** Volající může vrácený seznam měnit bez změny uložených časů; Future je dokončené asynchronním tělem.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-2f2c18030a7c6a32"></a>
### `AsistentLimitVPameti.ulozit`

**ID:** `SYMBOL-2f2c18030a7c6a32` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:44`

```dart
Future<void> ulozit(List<int> casy)
```

Převezme kopii nového seznamu do RAM.

**Vstupy, výsledek, účinky a meze:** Pozdější změna argumentu uložené časy neovlivní. Nahrazení není transakční operace číst–upravit–zapsat.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-5b7b368b84165a4b"></a>
### `AsistentLimit`

**ID:** `SYMBOL-5b7b368b84165a4b` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:48`

```dart
class AsistentLimit
```

Řídí místní počet dotazů v klouzavém časovém okně.

**Vstupy, výsledek, účinky a meze:** Časy a hodiny jsou injektovatelné, výchozí maximum 300 a okno 24 h. Vlastní fronta chrání zapocitat pouze uvnitř jedné instance. Jde o místní ochranu, nikoli zjištění zbývajícího limitu plánu ChatGPT.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-93c6353d44a512c6"></a>
### `AsistentLimit.new`

**ID:** `SYMBOL-93c6353d44a512c6` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:52`

```dart
AsistentLimit({
    AsistentLimitUloziste? uloziste,
    DateTime Function()? hodiny,
    this.max = AsistentKonstanty.maxDotazu,
    this.okno = AsistentKonstanty.oknoLimitu,
  })  : _uloziste = uloziste ?? AsistentLimitPrefs(),
        _hodiny = hodiny ?? DateTime.now
```

Nastaví zdroj časů, hodiny a parametry místního limitu.

**Vstupy, výsledek, účinky a meze:** Default AsistentLimitPrefs, DateTime.now, 300 a 24 h. Max ani trvání se nevalidují; max=0 může později způsobit RangeError. Konstruktor nic nečte a nezapisuje.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-86e580da97a4aefb"></a>
### `AsistentLimit._platne`

**ID:** `SYMBOL-86e580da97a4aefb` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:66`

```dart
Future<List<int>> _platne()
```

Vybere a seřadí časy uvnitř účinného okna.

**Vstupy, výsledek, účinky a meze:** Nejprve odečte okno od odečtených hodin, potom await načtení. Vrací novou seřazenou kopii s od < čas ≤ teď; duplicity zachová, budoucí časy zahodí. Samotné čtení staré časy trvale nemaže. Posun hodin během await se pro toto filtrování už nepromítne.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-bf6884422e77e76c"></a>
### `AsistentLimit._platne.@where:1`

**ID:** `SYMBOL-bf6884422e77e76c` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:72`

```dart
(c)
```

Rozhodne o příslušnosti jednoho času do okna.

**Vstupy, výsledek, účinky a meze:** Dolní mez je vyloučená, horní zahrnutá. Vzorek přesně 24 h starý už při výchozím nastavení nepočítá, budoucí čas také ne.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-02d6cd5513b78884"></a>
### `AsistentLimit.zbyva`

**ID:** `SYMBOL-02d6cd5513b78884` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:75`

```dart
Future<int> zbyva()
```

Spočítá počet dosud použitelných místních dotazů.

**Vstupy, výsledek, účinky a meze:** Z délky _platne vrací n≥max ? 0 : max−n. Bez zápisu a bez rezervace; souběžný dotaz může počet ihned změnit. Chyby vlastního úložiště se šíří.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-7064fd187bf2a408"></a>
### `AsistentLimit.casDoDalsiho`

**ID:** `SYMBOL-7064fd187bf2a408` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:81`

```dart
Future<Duration?> casDoDalsiho()
```

Určí čekání do uvolnění další pozice.

**Vstupy, výsledek, účinky a meze:** Při počtu pod max vrací null. Jinak vybere čas na indexu length−max a přičte okno; odečte znovu načtené hodiny a výsledek omezí zdola na 1000 ms. U nadměrného seznamu rozhoduje nejstarší z posledních max, ne nejstarší celkový. Bez rezervace či zápisu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-59b57f9ae849766e"></a>
### `AsistentLimit.zapocitat`

**ID:** `SYMBOL-59b57f9ae849766e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:92`

```dart
Future<void> zapocitat()
```

Zařadí kontrolu a zápis jednoho dotazu do vlastní fronty.

**Vstupy, výsledek, účinky a meze:** Vytvoří Completer a naváže práci na _fronta; vrátí vlastní Future, takže chyba jedné položky nepoškodí frontu dalších. Vnější služba volá před HTTP odesláním; tato metoda sama neví, zda k síťovému odeslání došlo.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-15cef74f6399af4b"></a>
### `AsistentLimit.zapocitat.@then:1`

**ID:** `SYMBOL-15cef74f6399af4b` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:96`

```dart
(_)
```

Provede sériovou kontrolu kvóty a připsání času.

**Vstupy, výsledek, účinky a meze:** Čeká na casDoDalsiho; při čekání dokončí Future chybou mistniLimit s Duration. Jinak znovu načte _platne, přidá nový čas hodin a uloží seznam. Výjimku i stack předá Completeru. Dvě čtení a zápis nejsou transakční mezi více instancemi; false z prefs se k této vrstvě nedostane.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-441d1507fa60f36a"></a>
### `AsistentLimit.zkontrolovat`

**ID:** `SYMBOL-441d1507fa60f36a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_limit.dart:113`

```dart
Future<void> zkontrolovat()
```

Ověří limit před další přípravou bez započtení.

**Vstupy, výsledek, účinky a meze:** Null čekání znamená dokončení bez účinku; jinak AsistentChyba(mistniLimit,dalsiPokusZa). Nechrání proti změně počtu mezi kontrolou a pozdějším zapocitat.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

## Modul `mobile/lib/core/ai/asistent/sse_parser.dart`

<a id="symbol-20498df766bdc9f2"></a>
### `SseUdalost`

**ID:** `SYMBOL-20498df766bdc9f2` · **Umístění:** `mobile/lib/core/ai/asistent/sse_parser.dart:5`

```dart
class SseUdalost
```

Drží jeden blok postupné odpovědi serveru.

**Vstupy, výsledek, účinky a meze:** Volitelný event a povinný text data, který může obsahovat odpověď modelu. Neparsuje JSON ani neukládá data; odběratel zpracovává význam.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-39c31c8709550e9c"></a>
### `SseUdalost.new`

**ID:** `SYMBOL-39c31c8709550e9c` · **Umístění:** `mobile/lib/core/ai/asistent/sse_parser.dart:8`

```dart
const SseUdalost({required this.data, this.event})
```

Vytvoří událost z textu a volitelného názvu.

**Vstupy, výsledek, účinky a meze:** Přebírá řetězce bez validace a bez sanitizace; null event dovoluje určit typ z JSON data.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-60e78b507e344d57"></a>
### `SseUdalost.toString`

**ID:** `SYMBOL-60e78b507e344d57` · **Umístění:** `mobile/lib/core/ai/asistent/sse_parser.dart:16`

```dart
String toString()
```

Zobrazí typ události bez jejího datového obsahu.

**Vstupy, výsledek, účinky a meze:** Chybějící event nahradí pomlčkou. Event samotný nefiltruje; data se do textu nedostanou.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-856eab93c59aec6b"></a>
### `parsovatSse`

**ID:** `SYMBOL-856eab93c59aec6b` · **Umístění:** `mobile/lib/core/ai/asistent/sse_parser.dart:21`

```dart
Stream<SseUdalost> parsovatSse(Stream<List<int>> bajty)
```

Převádí libovolně dělené bajty na kompletní SSE události.

**Vstupy, výsledek, účinky a meze:** Asynchronní stream přes utf8.decoder a LineSplitter zvládne dělené české znaky i CR/LF/CRLF. Prázdný řádek ukončí blok: spojí data řádky znakem LF, kromě trimované hodnoty [DONE], a resetuje event/data. Komentáře a neznámá pole ignoruje; odstraní nejvýše jednu mezeru po dvojtečce. Pole data bez dvojtečky znamená prázdnou hodnotu. Neuzavřený poslední blok zahodí; neplatné UTF-8 propaguje FormatException. Neprovádí reconnect, limit velikosti, JSON validaci ani rozpoznání úspěchu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

## Modul `mobile/lib/core/ai/asistent/asistent_pozadavek.dart`

<a id="symbol-0c78ba1e3fadacaf"></a>
### `_pravidlaPolozek`

**ID:** `SYMBOL-0c78ba1e3fadacaf` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:17`

```dart
String _pravidlaPolozek()
```

Sdílí pravidla katalogu s ručním importním promptem.

**Vstupy, výsledek, účinky a meze:** Hledá úsek od KAŽDÁ POLOŽKA po UKÁZKA:, trimuje a první text Nejvýš 500 položek nahradí 50. Při chybějících či obrácených značkách vrací celý původní prompt beze změny stropu. Ověřeny současné značky a náhrada, ne budoucí změna promptu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-36dcc03541ed60dd"></a>
### `AsistentTah`

**ID:** `SYMBOL-36dcc03541ed60dd` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:63`

```dart
class AsistentTah
```

Uchovává jednu předchozí textovou zprávu konverzace.

**Vstupy, výsledek, účinky a meze:** String text a bool jeUzivatel; nejsou zde obrazové bajty, role system ani funkční výsledek. Třída nemá délkovou kontrolu, perzistenci ani vlastní omezení historie.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-1b814e3855f2421a"></a>
### `AsistentTah.uzivatel`

**ID:** `SYMBOL-1b814e3855f2421a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:66`

```dart
const AsistentTah.uzivatel(this.text) : jeUzivatel = true
```

Vytvoří předchozí zprávu uživatele.

**Vstupy, výsledek, účinky a meze:** Text převezme beze změny a nastaví jeUzivatel=true. U fotografického tahu předává UI textového zástupce, ne dataUrl.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-8b1f30ec48dbfed5"></a>
### `AsistentTah.asistent`

**ID:** `SYMBOL-8b1f30ec48dbfed5` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:67`

```dart
const AsistentTah.asistent(this.text) : jeUzivatel = false
```

Vytvoří předchozí textovou zprávu asistenta.

**Vstupy, výsledek, účinky a meze:** Text převezme beze změny a nastaví jeUzivatel=false. Obsah může být upřesňující otázka nebo vysvětlení.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-9be7b08ef8e704f7"></a>
### `AsistentTah.toString`

**ID:** `SYMBOL-9be7b08ef8e704f7` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:72`

```dart
String toString()
```

Vypíše pouze roli zprávy.

**Vstupy, výsledek, účinky a meze:** Vrací AsistentTah(user) nebo AsistentTah(assistant), bez jejího textu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-dd799a7ceb80e6f2"></a>

### `schemaNavrhniPolozky`

[Aktuální karta](asistent-shoda-jidla.md#symbol-dd799a7ceb80e6f2) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-ad46220b5ecb8dc9"></a>
### `schemaNavrhniPolozky.cisloNeboNull`

**ID:** `SYMBOL-ad46220b5ecb8dc9` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:80`

```dart
Map<String, Object?> cisloNeboNull()
```

Vytvoří nové schéma neznámé nebo číselné výživové hodnoty.

**Vstupy, výsledek, účinky a meze:** Vrací type=[number,null]; null není nula. Neupravuje jednotku ani přípustný rozsah.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-8452ae5e7c386ede"></a>

### `sestavitTeloPozadavku`

[Aktuální karta](asistent-shoda-jidla.md#symbol-8452ae5e7c386ede) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-318dfacafaef720d"></a>
### `AiModel`

**ID:** `SYMBOL-318dfacafaef720d` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:199`

```dart
class AiModel
```

Přenáší ID modelu a případné čitelné jméno.

**Vstupy, výsledek, účinky a meze:** Slug je identifikátor pro požadavek, nazev slouží zobrazení. Datový typ sám netestuje dostupnost, cenu nebo obrazové schopnosti.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-9f4eeb8d2d336eb7"></a>
### `AiModel.new`

**ID:** `SYMBOL-9f4eeb8d2d336eb7` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:203`

```dart
const AiModel({required this.slug, this.nazev})
```

Vytvoří položku nabídky modelů.

**Vstupy, výsledek, účinky a meze:** Povinný slug, volitelné jméno, bez trimu či validace. Filtr odpovědi má vlastní omezení.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-d38435fabb503e23"></a>
### `AiModel.toString`

**ID:** `SYMBOL-d38435fabb503e23` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:210`

```dart
String toString()
```

Vypíše technické ID modelu.

**Vstupy, výsledek, účinky a meze:** Obsahuje slug beze změny, nikoli display_name nebo obsah konverzace.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-3b28c0cf667c37e6"></a>
### `rozebratModely`

**ID:** `SYMBOL-3b28c0cf667c37e6` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:214`

```dart
List<AiModel> rozebratModely(Object? json)
```

Z odpovědi vybere explicitně nabízené modely v pořadí serveru.

**Vstupy, výsledek, účinky a meze:** Kořen musí být Map; seznam models, při null data. Prázdné či nesprávně typované nenull models nezpůsobí fallback. Bere jen Map s visibility přesně list, slug nebo při null id musí být neprázdný String do 100 UTF-16 jednotek. Mezery netrimuje, duplicity zachová; display_name jen při String. Neplatné položky přeskočí, neplatný kořen vrací prázdný konstantní seznam.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-845554cf5aa84004"></a>
### `vybratModel`

**ID:** `SYMBOL-845554cf5aa84004` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:232`

```dart
String? vybratModel(List<AiModel> modely, {String? ulozeny})
```

Vybere ID modelu podle uložené volby a pevných priorit.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam → null; platná uložená hodnota → ta; jinak první dostupný ze čtyř preferovaných ID. Pak první slug obsahující po lowercase mini a neobsahující codex ani nano; nakonec první serverový model bez těchto filtrů. Shoda uložených a preferovaných ID je přesná a citlivá na velikost písmen. Výběr nepíše profil a nezjišťuje obrazové schopnosti.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-48298e131c2361fe"></a>
### `vybratModel.@map:1`

**ID:** `SYMBOL-48298e131c2361fe` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_pozadavek.dart:240`

```dart
(m)
```

Vyjme slug z každé modelové položky.

**Vstupy, výsledek, účinky a meze:** Zachová pořadí a duplicity pro navazující porovnání; žádná normalizace ani zápis.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

## Modul `mobile/lib/core/ai/asistent/asistent_vystup.dart`

<a id="symbol-b762085ad9eccdeb"></a>
### `AsistentNavrh`

**ID:** `SYMBOL-b762085ad9eccdeb` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:22`

```dart
class AsistentNavrh
```

Přenáší návrh do náhledu importu před lidským potvrzením.

**Vstupy, výsledek, účinky a meze:** Mapa dokumentu v1, původní počet položek, počet platných z omezeného výběru a volitelná poznámka. Konstruktor mapu nekopíruje. Předběžně platné neznamená uložené ani schválené uživatelem/serverem; aktuální katalog se zde ještě neporovnává.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-fa60672a0b6261e9"></a>
### `AsistentNavrh.new`

**ID:** `SYMBOL-fa60672a0b6261e9` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:25`

```dart
const AsistentNavrh({
    required this.dokument,
    required this.pocetCelkem,
    required this.pocetPlatnych,
    this.poznamka,
  })
```

Vytvoří návrh s explicitními počty.

**Vstupy, výsledek, účinky a meze:** Povinný dokument a dva počty; žádná automatická kontrola jejich souladu. Nevytváří databázový záznam a neprovádí klinické posouzení hodnot.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-24c9048f06e5e678"></a>
### `AsistentNavrh.pocetZobrazeno`

**ID:** `SYMBOL-24c9048f06e5e678` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:46`

```dart
int get pocetZobrazeno
```

Vrátí aktuální délku dokument.items.

**Vstupy, výsledek, účinky a meze:** Používá vynucený nenull List cast. Chybně sestavený dokument může vyhodit typovou chybu; následná změna mapy se projeví v počtu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-81c388a99760bfed"></a>
### `AsistentNavrh.oriznuto`

**ID:** `SYMBOL-81c388a99760bfed` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:48`

```dart
bool get oriznuto
```

Označí, že se nezobrazuje celý původní návrh.

**Vstupy, výsledek, účinky a meze:** Porovnává pocetCelkem > pocetZobrazeno, ne pevně >50. Nemění data.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-c4bd5f1243de9210"></a>

### `AsistentOdpoved`

[Aktuální karta](asistent-shoda-jidla.md#symbol-c4bd5f1243de9210) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-3193e94ecb908355"></a>

### `AsistentOdpoved.new`

[Aktuální karta](asistent-shoda-jidla.md#symbol-3193e94ecb908355) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-be01d3b196579456"></a>
### `AsistentOdpoved.toString`

**ID:** `SYMBOL-be01d3b196579456` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:83`

```dart
String toString()
```

Vypíše počty a přítomnost textu bez jeho obsahu.

**Vstupy, výsledek, účinky a meze:** Navrh zobrazuje původní počet nebo null; text pouze bool isNotEmpty. Vynechá model, requestId a vlastní data návrhu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-14ebf2a3f81bfd8f"></a>
### `_Volani`

**ID:** `SYMBOL-14ebf2a3f81bfd8f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:88`

```dart
class _Volani
```

Akumuluje jedno volání návrhové funkce.

**Vstupy, výsledek, účinky a meze:** Volitelné jméno, StringBuffer delt a volitelný úplný řetězec argumentů; jedno volání může mít alias ID i indexu v mapě. Objekt je měnitelný a nemá limit velikosti.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-f4fb93607f5f4464"></a>
### `_Volani.new`

**ID:** `SYMBOL-f4fb93607f5f4464` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:90`

```dart
_Volani(this.jmeno)
```

Založí akumulátor volání s případně ještě neznámým názvem.

**Vstupy, výsledek, účinky a meze:** Argumenty začínají prázdné, žádné JSON parsování ani vedlejší účinky.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-f23ba26717bec741"></a>
### `_Volani.argumenty`

**ID:** `SYMBOL-f23ba26717bec741` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:96`

```dart
String get argumenty
```

Upřednostní dokončené argumenty před sebranými úseky.

**Vstupy, výsledek, účinky a meze:** Vrací hotoveArgumenty, je-li nenull, včetně prázdného řetězce; jinak delty.toString. Neověřuje úplnost JSON.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-111166fb28894fad"></a>
### `KonecStreamu`

**ID:** `SYMBOL-111166fb28894fad` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:99`

```dart
enum KonecStreamu
```

Označí poslední známý terminální stav odpovědi.

**Vstupy, výsledek, účinky a meze:** Probiha, hotovo, nedokonceno nebo selhalo. Stavový parser hodnotu nastavuje; služba podle ní rozhoduje, zda výstup smí použít.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-d23e57759743f1d8"></a>
### `StavOdpovedi`

**ID:** `SYMBOL-d23e57759743f1d8` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:102`

```dart
class StavOdpovedi
```

Skládá text, volání funkcí a stav jednoho přijatého streamu.

**Vstupy, výsledek, účinky a meze:** Původní pořadí volání ukládá odděleně od mapy aliasů, text spojuje do bufferu, sleduje web_search_call a bezpečný kód chyby. Sám nezastavuje odběr, nehlídá čas ani velikost a po terminální události další volání zpracovat nezakazuje.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-a71d61617d4c4d3c"></a>
### `StavOdpovedi.text`

**ID:** `SYMBOL-a71d61617d4c4d3c` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:114`

```dart
String get text
```

Vrátí dosud složený text odpovědi.

**Vstupy, výsledek, účinky a meze:** Zkopíruje StringBuffer do String; může být částečný, prázdný nebo obsahovat odmítnutí. Bez trimu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-17ccaec2f0f735a1"></a>
### `StavOdpovedi._zapsatVolani`

**ID:** `SYMBOL-17ccaec2f0f735a1` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:116`

```dart
void _zapsatVolani(String klic, String? jmeno)
```

Založí volání nebo doplní jeho jméno.

**Vstupy, výsledek, účinky a meze:** Nový klíč přidá do mapy i pořadí. Existující změní jméno pouze při nenull vstupu, argumenty zachová. Neporovnává jméno s povolenou funkcí.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-be43d6366753afb4"></a>
### `StavOdpovedi._najit`

**ID:** `SYMBOL-be43d6366753afb4` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:126`

```dart
_Volani? _najit(Map<dynamic, dynamic> j)
```

Přiřadí deltu argumentů k dříve přijatému volání.

**Vstupy, výsledek, účinky a meze:** Nejprve známé item_id, potom známý alias #output_index, potom vytvoří neznámé řetězcové item_id bez jména. Samotný dosud neznámý index bez ID vrací null a jeho delta se zahodí. Index interpoluje bez číselné validace.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-022e0946caae6580"></a>
### `StavOdpovedi._kodZ`

**ID:** `SYMBOL-022e0946caae6580` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:138`

```dart
static String? _kodZ(Object? e)
```

Vybere a vyčistí technický kód streamové chyby.

**Vstupy, výsledek, účinky a meze:** Z Map bere code nebo při null type, z přímého String jej použije rovnou. Jiný typ → null. Čištění přebírá ze SiwcLog.bezpecnyKod, nikoli z chybového detailu.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-0e78593d770fc593"></a>
### `StavOdpovedi.zpracovat`

**ID:** `SYMBOL-0e78593d770fc593` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:147`

```dart
bool zpracovat(SseUdalost u, {void Function(String text)? priTextu})
```

Zpracuje jednu JSON událost a vrátí, zda odběratel má stream ukončit.

**Vstupy, výsledek, účinky a meze:** Nečitelné JSON či nenMap → false; JSON type/String má přednost před event. Text/refusal delty se přidávají a callback dostává celý dosavadní text. Added/done zakládají function_call, vytvářejí alias indexu a done přebírá úplné arguments; web_search_call nastaví příznak. Arguments delta/done zapisují přes _najit. Completed doplní záložní data a vrátí true/hotovo; incomplete uloží reason a nedokonceno; failed/error vyčistí code nebo unknown_error a selhalo. Neznámé typy ignoruje. Callback může vyhodit vlastní chybu, buffer je už změněn. Nejde o omezený či samočinně se uzavírající stavový automat.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-7ef4f544375a1e39"></a>
### `StavOdpovedi._doplnitZOdpovedi`

**ID:** `SYMBOL-7ef4f544375a1e39` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:222`

```dart
void _doplnitZOdpovedi(Object? r)
```

Doplní data z finální odpovědi, když v dané celé kategorii chyběla.

**Vstupy, výsledek, účinky a meze:** Kořen a output musí být Map/List. Pokud před průchodem existují jakékoli neprázdné argumenty, další finální function_call nedoplňuje; analogicky jakýkoli dosavadní text zablokuje celý finální text. Jinak projde výstup, přijme funkce a message/output_text/refusal; webový příznak doplňuje vždy. Neopraví částečné argumenty nebo text plnou finální hodnotou, ani nedoplňuje jednotlivá chybějící volání vedle už přijatých.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-b4ed793cace7cb4d"></a>
### `StavOdpovedi._doplnitZOdpovedi.@any:1`

**ID:** `SYMBOL-b4ed793cace7cb4d` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:227`

```dart
(v)
```

Zjišťuje, zda libovolné volání již má nějaké argumenty.

**Vstupy, výsledek, účinky a meze:** Stačí neprázdný řetězec, bez ohledu na jeho JSON platnost či název funkce. Výsledek řídí doplnění celé kategorie, nikoli jen tohoto volání.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-5668cd3d436bf20b"></a>
### `StavOdpovedi.argumentyNavrhu`

**ID:** `SYMBOL-5668cd3d436bf20b` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:260`

```dart
List<String> argumentyNavrhu()
```

Vrátí argumenty rozpoznaných návrhových funkcí v pořadí.

**Vstupy, výsledek, účinky a meze:** Odstraní duplicitní odkazy na tentýž objekt. Přijímá přesné navrhni_polozky i libovolný název končící .navrhni_polozky nebo __navrhni_polozky; namespace tedy neomezuje jen na glucobite. Vrací i prázdné argumenty, bez parsování JSON. Funkci neprovádí jako kód.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-a5469e9f7d754695"></a>

### `zpracovatVystup`

[Aktuální karta](asistent-shoda-jidla.md#symbol-a5469e9f7d754695) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-1c8a7e5cc3636ba2"></a>
### `_navrhZPolozek`

**ID:** `SYMBOL-1c8a7e5cc3636ba2` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:377`

```dart
AsistentNavrh _navrhZPolozek(List<Object?> polozky, String? poznamka)
```

Omezí návrh na prvních 50 položek a provede předběžnou validaci.

**Vstupy, výsledek, účinky a meze:** Ořez je před sestavením obálky v1. Originální položky se neopravují, list se zkopíruje mělce. SestavitNahled dostane prázdné existující názvy a zdrojAi=true; počet platných zahrnuje všechny neodmítnuté řádky, duplicity uvnitř návrhu jsou odmítnuté. I nula platných řádků vrací návrh pro vysvětlení v náhledu. Výjimku obálky převádí na neplatnyVystup. Poznámka null/prázdná → null, jinak prvních 500 UTF-16 jednotek. Původní počet zachová včetně odříznutých položek.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.

<a id="symbol-bd5c34af21b781ef"></a>
### `_navrhZPolozek.@where:1`

**ID:** `SYMBOL-bd5c34af21b781ef` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_vystup.dart:394`

```dart
(r)
```

Započítá do předběžné platnosti řádky, které validátor neodmítl.

**Vstupy, výsledek, účinky a meze:** Testuje stav != odmitnuta. S prázdným katalogem to nezjišťuje duplicity proti skutečnému uživatelovu katalogu; ty řeší následný importní náhled a server.

**Souvislosti:** [Data asistenta](../../technika/asistent-data-a-odpoved.md) propojují vstup, model, SSE a katalogový náhled; [místní limit](../../technika/asistent-mistni-limit.md) chrání počet pokusů. Volajícím je AsistentKatalogu a AsistentPage; navazují na SIWC profil a validátor katalogu. Výsledky popsaných symbolů neprovádějí import ani dávkový výpočet.


**Platnost dotčených zdrojů:** celé změněné moduly byly porovnány 22. října 2026. Starší identity a důkazy nezměněných větví zůstávají zachované. [Přesný rozsah nové kontroly](../../vyvoj/overeni-dokumentace.md#overeni-import-vice-bloku).
