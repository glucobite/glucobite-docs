# Opakované zaslání ověřovacího e-mailu: mobilní reference

[Účet a identita](../../uzivatel/ucet-a-data.md#poslat-overeni-znovu) · [Technický tok](../../technika/overeni-emailu-a-vymaz-pozvanek.md#poslat-overeni-znovu) · [API](../../api/autentizace.md#poslat-overeni-znovu)

Modul převádí žádost přihlášeného účtu a odpověď backendu na stavovou větu. Scheduled není potvrzení doručení. Všechny karty mají ruční zdrojové ověření **NOT_EXECUTED**; žádná aplikace, SMTP, HTTP, parser, test nebo zařízení se zde nepoužily. Samotný panel nepočítá dávku nebo IOB, nevyhodnocuje alarmy a neuděluje přihlášení nebo souhlasy. API cesta je vlastněný literál klienta, ne další callable.

Společný kontext karet: Menu → karta jména → Účet a identita; panel jen při skutečném bool false z /auth/me. Sdílený autentizovaný Dio přidává Bearer a může zpracovat 401 a obnovu tokenu. Panel vlastní pouze lokální Flutter stav; odchod sám síťový požadavek neruší a externí potvrzení e-mailu se nepropolluje. Backend má procesový limit 3 / 60 s / IP sdílený s resetem hesla; běžný bearer aktivního účtu. Pozdější SMTP výsledek se nevrací panelu. Tyto vazby neobnovují význam celého interceptoru nebo celé služby.

<a id="symbol-2c195213b4b73b34"></a>
## `StavOdeslaniOvereni`

**ID:** `SYMBOL-2c195213b4b73b34` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:24–36` · **Druh:** enum

```dart
enum StavOdeslaniOvereni
```

**Účel a kontext:** Pojmenuje jedenáct výsledků pro text a barvu.

**Vstupy:** Žádný vstup; definované stavy od odeslano po nevime.

**Výsledek:** Enum hodnota, nikoli potvrzení transportu.

**Algoritmus, účinky, chyby a životní cyklus:** Samotná deklarace nevykonává síť ani měnění stavu; používají ji klasifikátory a renderer.

**Volající a závislosti:** Hodnoty vytvářejí oba klasifikátory. Ukládá je VysledekOdeslaniOvereni; getter uspech a textOdeslaniOvereni podle nich volí barvu a větu.

**Příklady a ověření:** Například limit je pojmenovaný výsledek, ne naměřený počet zbývajících pokusů. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-7f63b9c09397f413"></a>
## `VysledekOdeslaniOvereni`

**ID:** `SYMBOL-7f63b9c09397f413` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:40–50` · **Druh:** class

```dart
class VysledekOdeslaniOvereni
```

**Účel a kontext:** Drží neměnný stav a případný HTTP kód.

**Vstupy:** StavOdeslaniOvereni stav a int? kod.

**Výsledek:** Objekt s final poli a getterem uspech.

**Algoritmus, účinky, chyby a životní cyklus:** Konstruktor neověřuje konzistenci kod/stav; nemá síť, cache ani trvalé úložiště.

**Volající a závislosti:** Objekty sestavují vyhodnotOdpovedOvereni a vyhodnotChybuOvereni. _poslat uloží výsledek; build jej předá textovému rendereru a čte uspech.

**Příklady a ověření:** Objekt se stavem chybaKod a kod=null konstruktor připustí; textový renderer použije náhradní číslo 0. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-5bbb64cabf4d454e"></a>
## `VysledekOdeslaniOvereni.new`

**ID:** `SYMBOL-5bbb64cabf4d454e` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:41–41` · **Druh:** constructor

```dart
const VysledekOdeslaniOvereni(this.stav, {this.kod})
```

**Účel a kontext:** Sestaví hodnotový výsledek bez další validace.

**Vstupy:** Povinný stav; nullable kod.

**Výsledek:** Konstantovatelný objekt.

**Algoritmus, účinky, chyby a životní cyklus:** Přiřadí final pole, neposílá požadavek. Volají klasifikátory; libovolná kombinace stavu a kódu není zakázaná.

**Volající a závislosti:** Přímo jej volají klasifikátory odpovědi a chyby. Stav a případný kód dále čtou getter uspech, textOdeslaniOvereni a větev already_verified v _poslat.

**Příklady a ověření:** Samotná konstrukce výsledku odeslano nepošle zprávu ani neověří adresu. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-25ee26f6e39fa06f"></a>
## `VysledekOdeslaniOvereni.uspech`

**ID:** `SYMBOL-25ee26f6e39fa06f` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:47–49` · **Druh:** getter

```dart
bool get uspech
```

**Účel a kontext:** Určí zelenou kategorii výsledku.

**Vstupy:** Implicitní stav objektu.

**Výsledek:** True jen pro odeslano nebo uzOvereno.

**Algoritmus, účinky, chyby a životní cyklus:** Dva enum testy OR; build barví výsledek podle tohoto getteru. Nejde o důkaz doručení.

**Volající a závislosti:** Čte jej _OvereniEmailuPolozkaState.build pouze při existujícím výsledku; rozhoduje o zelené nebo červené barvě textu.

**Příklady a ověření:** odeslano a uzOvereno dávají true; nevime dává false. Jde o barvu kategorie, nikoli doručenku. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-fc327c40f0c4ec50"></a>
## `vyhodnotOdpovedOvereni`

**ID:** `SYMBOL-fc327c40f0c4ec50` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:53–62` · **Druh:** function

```dart
VysledekOdeslaniOvereni vyhodnotOdpovedOvereni(Map<String, dynamic> data)
```

**Účel a kontext:** Převede úspěšnou mapu na výsledek panelu.

**Vstupy:** Map data, pouze klíč status.

**Výsledek:** scheduled→odeslano; already_verified→uzOvereno; jinak nevime.

**Algoritmus, účinky, chyby a životní cyklus:** Switch nad přesným řetězcem, ignoruje message. Čistá funkce; chybějící a neznámý status není úspěch.

**Volající a závislosti:** Volá jej _OvereniEmailuPolozkaState._poslat po dokončení widget.odeslat. Vrací VysledekOdeslaniOvereni; backendovou message nepoužije.

**Příklady a ověření:** Mapa se status=scheduled dává odeslano, prázdná mapa nevime. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-0d0e25f3cf211a7f"></a>
## `vyhodnotChybuOvereni`

**ID:** `SYMBOL-0d0e25f3cf211a7f` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:65–94` · **Druh:** function

```dart
VysledekOdeslaniOvereni vyhodnotChybuOvereni(Object chyba)
```

**Účel a kontext:** Převede finální síťovou nebo jinou chybu na stav.

**Vstupy:** DioException status a root Map reason u 503; nebo libovolný Object.

**Výsledek:** NonDio→nevime; chybějící status→bezSpojeni;401→neprihlasen;404/405→serverNeumi;429→limit;503 reason→bezPosty/bezAdresy nebo nelzePoslat;ostatní→chybaKod.

**Algoritmus, účinky, chyby a životní cyklus:** Nehledá nested detail.reason; současný globální handler reason rozbaluje. Nediagnostikuje skutečnou příčinu spojení, sám nic neopakuje ani neodhlašuje.

**Volající a závislosti:** Volá jej catch v _OvereniEmailuPolozkaState._poslat. Pracuje s konečnou chybou po společné síťové vrstvě; samo nevolá Dio, refresh ani logout.

**Příklady a ověření:** HTTP 503 s root reason=smtp_not_configured dává bezPosty; týž reason jen v detail dává nelzePoslat. Chybějící HTTP status dává bezSpojeni bez jistoty, že server nic nepřijal. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-33420bb0018c74e4"></a>
## `textOdeslaniOvereni`

**ID:** `SYMBOL-33420bb0018c74e4` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:97–125` · **Druh:** function

```dart
String textOdeslaniOvereni(VysledekOdeslaniOvereni v, AppLocalizations l10n)
```

**Účel a kontext:** Vybere lokalizovanou větu.

**Vstupy:** Výsledek v a nenull AppLocalizations.

**Výsledek:** Jedna z jedenácti r39 vět; chybaKod používá kod??0.

**Algoritmus, účinky, chyby a životní cyklus:** Úplný enum switch, bez síťového dotazu. Text sám nepřidává důkaz odeslání.

**Volající a závislosti:** Volá jej _OvereniEmailuPolozkaState.build pro nenull výsledek. Použije odpovídající r39 getter lokalizace; pouze větev chybaKod předává číselný argument.

**Příklady a ověření:** chybaKod s kod=500 předá 500 do r39ChybaKod; chybějící kod použije 0. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-f44a4421680f1d24"></a>
## `OvereniEmailuPolozka`

**ID:** `SYMBOL-f44a4421680f1d24` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:130–142` · **Druh:** class

```dart
class OvereniEmailuPolozka extends StatefulWidget
```

**Účel a kontext:** Předá odesílací callback a reakci na již ověřený účet svému stavu.

**Vstupy:** `Future<Map<String,dynamic>> Function()` odeslat; `VoidCallback?` poOvereni; key.

**Výsledek:** StatefulWidget, rodič ho ukáže pouze při bool false.

**Algoritmus, účinky, chyby a životní cyklus:** Nemá vlastní e-mail, UID ani Dio; nese callbacks. Životní cyklus stavu je lokální pro panel.

**Volající a závislosti:** Vytváří ji _AccountPageState.build při _emailOveren == false. Předává AccountApiClient.resendVerification a _poOvereniEmailu; createState vytvoří lokální stav panelu.

**Příklady a ověření:** Rodič s neznámým email_verified panel nevytvoří; tato podmínka patří rodiči, nikoli konstruktoru panelu. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-cff7ec425a358784"></a>
## `OvereniEmailuPolozka.new`

**ID:** `SYMBOL-cff7ec425a358784` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:131–135` · **Druh:** constructor

```dart
const OvereniEmailuPolozka({super.key, required this.odeslat, this.poOvereni})
```

**Účel a kontext:** Uloží závislosti panelu.

**Vstupy:** Povinný odeslat, nullable poOvereni, key.

**Výsledek:** Widget konfigurace.

**Algoritmus, účinky, chyby a životní cyklus:** Předání callbacku jej ještě nespouští a nekontroluje připojení nebo identitu.

**Volající a závislosti:** Volá jej AccountPage.build. Povinný odeslat je předaná metoda klienta; volitelný poOvereni je rodičovská reakce na already_verified. Konstrukce žádný callback nespouští.

**Příklady a ověření:** Předaný odeslat se nespustí při konstrukci; poOvereni může být null. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-0044bdd9108e8953"></a>
## `OvereniEmailuPolozka.createState`

**ID:** `SYMBOL-0044bdd9108e8953` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:141–141` · **Druh:** method

```dart
State<OvereniEmailuPolozka> createState()
```

**Účel a kontext:** Vytvoří soukromý stav panelu.

**Vstupy:** Implicitní Flutter lifecycle.

**Výsledek:** Nový _OvereniEmailuPolozkaState.

**Algoritmus, účinky, chyby a životní cyklus:** Nevykoná odeslání; stav začíná _posilam=false a výsledek=null.

**Volající a závislosti:** Volá ji životní cyklus Flutteru při vytvoření stavu widgetu. Vytvořený _OvereniEmailuPolozkaState vlastní čekání, výsledek a obsluhu tlačítka.

**Příklady a ověření:** Nový stav začíná bez výsledku a s _posilam=false; tím se neposílá žádná žádost. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-f33dcd85d1e3e9c8"></a>
## `_OvereniEmailuPolozkaState`

**ID:** `SYMBOL-f33dcd85d1e3e9c8` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:144–211` · **Druh:** class

```dart
class _OvereniEmailuPolozkaState extends State<OvereniEmailuPolozka>
```

**Účel a kontext:** Vlastní lokální čekání a poslední výsledek.

**Vstupy:** Widget callbacks, mounted, lokalizace.

**Výsledek:** Panel a přechody _posilam/_vysledek.

**Algoritmus, účinky, chyby a životní cyklus:** Není to trvalá fronta, globální zámek nebo nový plánovač; odchod sám neruší HTTP požadavek.

**Volající a závislosti:** Vytváří jej OvereniEmailuPolozka.createState. Flutter volá build, tlačítko volá _poslat; lokální pole propojují oba setState callbacky a renderer.

**Příklady a ověření:** Zánik stavu neznamená zrušení již zahájeného HTTP požadavku. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-03ba8132eb0544fe"></a>
## `_OvereniEmailuPolozkaState._poslat`

**ID:** `SYMBOL-03ba8132eb0544fe` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:148–165` · **Druh:** method

```dart
Future<void> _poslat() async
```

**Účel a kontext:** Spustí jeden uživatelský pokus a promítne výsledek do UI.

**Vstupy:** widget.odeslat, widget.poOvereni a mounted.

**Výsledek:** `Future<void>`, lokální výsledek a případně parentcallback.

**Algoritmus, účinky, chyby a životní cyklus:** SetState true/null; await+klasifikace v try; catch mapuje chybu; !mounted return; setState false/v; pouze already_verified volá parentcallback mimo try. Žádný vlastní retry/cancel/idempotence. Parentcallback může vyhodit mimo tento catch.

**Volající a závislosti:** Předává se jako onPressed tlačítka v build, pokud panel právě nečeká. Volá widget.odeslat a klasifikátory; pouze uzOvereno následně zavolá widget.poOvereni.

**Příklady a ověření:** scheduled nevolá rodičovský callback, already_verified ano; při !mounted se výsledek ani callback do UI nepředají. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-f31ebc8721ab138b"></a>
## `_OvereniEmailuPolozkaState.build`

**ID:** `SYMBOL-f31ebc8721ab138b` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:168–210` · **Druh:** method

```dart
Widget build(BuildContext context)
```

**Účel a kontext:** Vykreslí výzvu, tlačítko, spinner a zprávu.

**Vstupy:** Context, nenull AppLocalizations, _posilam, _vysledek.

**Výsledek:** Column v Padding s r39 ValueKeys.

**Algoritmus, účinky, chyby a životní cyklus:** Při čekání onPressed=null a spinner 16×16; jinak metoda _poslat. Výsledek jen při nonnull; zelený podle uspech, jinak červený. Build sám síť neposílá; l10n používá nullassert.

**Volající a závislosti:** Volá jej Flutter při vykreslení a po změnách stavu. Čte _posilam a _vysledek, používá textOdeslaniOvereni a uspech; pouze připojuje obsluhu _poslat.

**Příklady a ověření:** Při _posilam=true je onPressed=null a místo ikony spinner; nenull výsledek má text a barvu. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-1ccf13c3f7ebbf8c"></a>
## `_OvereniEmailuPolozkaState._poslat.@setState:1`

**ID:** `SYMBOL-1ccf13c3f7ebbf8c` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:149–152` · **Druh:** callback

```dart
() { _posilam = true; _vysledek = null; }
```

**Účel a kontext:** Zahájí čekání a skryje starý výsledek.

**Vstupy:** Uzavřený stav widgetu.

**Výsledek:** Void, dvě pole.

**Algoritmus, účinky, chyby a životní cyklus:** Synchronně před await, vyvolá překreslení; není zámkem požadavků mimo tento widget.

**Volající a závislosti:** Předá jej _poslat prvnímu setState před await. Mění _posilam a _vysledek; následný build podle nich deaktivuje tlačítko a skryje starý výsledek.

**Příklady a ověření:** Před čekáním nastaví true a null, nezávisle na budoucím výsledku požadavku. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-29d209133919b08b"></a>
## `_OvereniEmailuPolozkaState._poslat.@setState:2`

**ID:** `SYMBOL-29d209133919b08b` · **Zdroj:** `mobile/lib/presentation/pages/account/overeni_emailu.dart:160–163` · **Druh:** callback

```dart
() { _posilam = false; _vysledek = v; }
```

**Účel a kontext:** Ukončí čekání a uloží klasifikovaný výsledek.

**Vstupy:** Uzavřená lokální proměnná v.

**Výsledek:** Void, dvě pole.

**Algoritmus, účinky, chyby a životní cyklus:** Pouze po mounted kontrole; překreslení, žádný zápis serverového ověření.

**Volající a závislosti:** Předá jej _poslat druhému setState po kontrole mounted. Ukládá proměnnou v; následný build zobrazí text a barvu podle výsledku.

**Příklady a ověření:** Také pro výsledek limit nastaví _posilam=false a uloží v; červená zpráva není další čekající žádost. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-b9a927d736e3ba91"></a>
## `AccountApiClient.resendVerification`

**ID:** `SYMBOL-b9a927d736e3ba91` · **Zdroj:** `mobile/lib/data/remote/account_api_client.dart:31–36` · **Druh:** method

```dart
Future<Map<String, dynamic>> resendVerification() async
```

**Účel a kontext:** Pošle autentizovaný POST bez těla.

**Vstupy:** Existující Dio a ApiConstants.resendVerificationPath.

**Výsledek:** Map kopie response.data, pokud Map; jinak prázdná mapa.

**Algoritmus, účinky, chyby a životní cyklus:** await dio.post, bez vlastního catch; DioException pokračuje panelu. Bearer, odpověď 401 a obnovu tokenu řeší společná vrstva. Nemá vlastní idempotency key nebo account-generation extra. Převod `Map<String,dynamic>.from` může vyhodit i chybu nevyhovujících klíčů; panel ji přeloží jako neznámý výsledek. Taková chyba neprokazuje nepřijetí žádosti serverem.

**Volající a závislosti:** AccountPage jej předá jako widget.odeslat a _poslat jej vyvolá. Používá autentizovaný ApiClient.dio z DI a ApiConstants.resendVerificationPath; výslednou mapu klasifikuje panel.

**Příklady a ověření:** Nemapová úspěšná odpověď dává prázdnou mapu. Chyba převodu mapy se může projevit až po přijetí žádosti serverem. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-2642c9c282ad80a8"></a>
## `_AccountPageState._poOvereniEmailu`

**ID:** `SYMBOL-2642c9c282ad80a8` · **Zdroj:** `mobile/lib/presentation/pages/account/account_page.dart:136–144` · **Druh:** method

```dart
void _poOvereniEmailu()
```

**Účel a kontext:** Schová výzvu po odpovědi již ověřeného účtu.

**Vstupy:** mounted/context/l10n.

**Výsledek:** Void, _emailOveren=true a SnackBar.

**Algoritmus, účinky, chyby a životní cyklus:** !mounted return; setState true a r39UzOvereno. Nedělá nový GET/POST ani serverový zápis.

**Volající a závislosti:** AccountPage jej předá jako poOvereni. Panel jej volá po already_verified, mimo catch požadavku; používá setState, AppLocalizations a ScaffoldMessenger.

**Příklady a ověření:** Po already_verified nastaví místní příznak, skryje panel a zobrazí SnackBar; neprovádí nové načtení účtu. Ručně odvozený příklad, **NOT_EXECUTED**.

<a id="symbol-61460dd29911d539"></a>
## `_AccountPageState._poOvereniEmailu.@setState:1`

**ID:** `SYMBOL-61460dd29911d539` · **Zdroj:** `mobile/lib/presentation/pages/account/account_page.dart:139–139` · **Druh:** callback

```dart
setState(() => _emailOveren = true)
```

**Účel a kontext:** Změní lokální viditelnost výzvy.

**Vstupy:** Uzavřený rodičovský stav.

**Výsledek:** Void, _emailOveren=true.

**Algoritmus, účinky, chyby a životní cyklus:** Volá parent po already_verified, ne po scheduled; pouze UI, nic v DB.

**Volající a závislosti:** Volá jej setState v rodičovském _poOvereniEmailu po kontrole mounted. Mění pouze _emailOveren; AccountPage.build pak panel skryje.

**Příklady a ověření:** Změní pouze místní příznak na true; neprovádí serverové potvrzení e-mailu. Ručně odvozený příklad, **NOT_EXECUTED**.
