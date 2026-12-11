# Řádek zrušené připomínky: úplná reference

[Souvislosti a postupy](../../technika/prehled-dotazy-a-varovani.md) · [Přehled](../../uzivatel/prehled.md)

Celý zdroj `mobile/lib/presentation/widgets/pripominka_davky_zrusena_radek.dart`, SHA-256 `da1eaf13de90e6d57843553a3df09932a841f7aaa73b9a59a051a77e3856d263`. 12 vlastních definic; pasivní AST a individuální čtení. Nejde o provedený telefonní test. Zdrojový rozsah může zahrnovat připojený komentář; prototyp níže je čistá deklarace.

<a id="symbol-289908c394d9d752"></a>
## `PripominkaDavkyZrusenaRadek`

**ID:** `SYMBOL-289908c394d9d752`. **Zdroj:** řádky 7–40.

```dart
class PripominkaDavkyZrusenaRadek extends StatefulWidget
```

**Účel:** V Přehledu vysvětlí existující místní zrušení dnešní připomínky.

**Vstupy a typy:** key, margin a volitelné hodiny nyni.

**Výsledek:** StatefulWidget, při platném snapshotu textový řádek.

**Postup a větve:** Vlastní stav čte dnesniZruseni, poslouchá zmenaZruseni a sdílenou obnovu, build ještě hlídá den.

**Vedlejší účinky:** Sama deklarace bez I/O; její stav čte prefs a registruje posluchače.

**Chyby a meze:** Nevytváří ani neruší systémový budík a neposkytuje doručenku jeho zrušení.

**Volající a návaznosti:** Konstantní PripominkaDavkyZrusenaRadek v DashboardPage.

**Čas a souběh:** Od 25.10 používá resume mixin i při const rodičovské konfiguraci; nemá vlastní půlnoční timer.

<a id="symbol-1cd0aef3e7a0858d"></a>
## `PripominkaDavkyZrusenaRadek.new`

**ID:** `SYMBOL-1cd0aef3e7a0858d`. **Zdroj:** řádky 26–30.

```dart
const PripominkaDavkyZrusenaRadek({
    super.key,
    this.margin = EdgeInsets.zero,
    this.nyni,
  })
```

**Účel:** Uloží okraj a volitelné hodiny zobrazovaného řádku.

**Vstupy a typy:** super.key, EdgeInsetsGeometry margin=EdgeInsets.zero, DateTime Function()? nyni.

**Výsledek:** Konstantně konstruovatelný řádek.

**Postup a větve:** Předá key a přiřadí pole.

**Vedlejší účinky:** Žádné vlastní I/O.

**Chyby a meze:** Injektované hodiny se zde nevolají ani nevalidují.

**Volající a návaznosti:** DashboardPage a případní testovací volající.

**Čas a souběh:** nyni lze vyhodnocovat opakovaně v jednom čtení; nejde o jednorázově zamrazený okamžik.

<a id="symbol-df6cb0add7ac51f5"></a>
## `PripominkaDavkyZrusenaRadek.createState`

**ID:** `SYMBOL-df6cb0add7ac51f5`. **Zdroj:** řádky 37–39.

```dart
State<PripominkaDavkyZrusenaRadek> createState()
```

**Účel:** Vytvoří stav řádku zrušené připomínky.

**Vstupy a typy:** Implicitní widget.

**Výsledek:** _PripominkaDavkyZrusenaRadekState.

**Postup a větve:** Vrátí nový State s nullable _zruseni a _naposledy.

**Vedlejší účinky:** Pouze alokace stavu.

**Chyby a meze:** Nemá vlastní catch.

**Volající a návaznosti:** Flutter při připojení řádku.

**Čas a souběh:** Čtení a registrace se provádějí až v initState.

<a id="symbol-20269395822df8c6"></a>
## `_PripominkaDavkyZrusenaRadekState`

**ID:** `SYMBOL-20269395822df8c6`. **Zdroj:** řádky 42–117.

```dart
class _PripominkaDavkyZrusenaRadekState
    extends State<PripominkaDavkyZrusenaRadek>
    with ObnovaPrehleduMixin<PripominkaDavkyZrusenaRadek>
```

**Účel:** Udržuje snapshot zrušení a jeho obnovu z místního úložiště.

**Vstupy a typy:** Widget, SharedPreferences a InsulinDoseReminderService; mixin sdílené obnovy.

**Výsledek:** Platný text nebo shrink.

**Postup a větve:** Init přihlásí notifier a čte; update může čtení omezit 30s; resume vynucuje překreslení; dispose odhlásí vlastní i mixin posluchač.

**Vedlejší účinky:** Prefs čtení/reload, posluchače a setState.

**Chyby a meze:** Úložná chyba nepřepíše poslední snapshot; chyba reload může ponechat cache.

**Volající a návaznosti:** createState a Flutter lifecycle, zmenaZruseni, ObnovaPrehleduMixin.

**Čas a souběh:** _naposledy je začátek pokusu, nikoli čas doloženého úspěchu. Čtení nejsou serializovaná.

<a id="symbol-fbcbf50297181156"></a>
## `_PripominkaDavkyZrusenaRadekState.naObnovuPrehledu`

**ID:** `SYMBOL-fbcbf50297181156`. **Zdroj:** řádky 48–53.

```dart
void naObnovuPrehledu()
```

**Účel:** Po sdíleném návratu požádá o načtení a překreslení i stejného snapshotu.

**Vstupy a typy:** Signál mixinu, aktuální hodiny a preferences.

**Výsledek:** void; Future _nacti zde nečeká.

**Postup a větve:** Zavolá _nacti(vzdyPrekreslit:true).

**Vedlejší účinky:** Pokus reload preferences a setState po úspěšném čtení.

**Chyby a meze:** Příznak vynucuje build jen v úspěšné čtecí větvi; vnější catch stále starý stav ponechá.

**Volající a návaznosti:** ObnovaPrehleduMixin._poSignaluObnovy po mounted kontrole.

**Čas a souběh:** Obchází místní didUpdateWidget30s podmínku, ale podléhá společné lifecycle brzdě 60s.

<a id="symbol-f4ca8d57181b7bef"></a>
## `_PripominkaDavkyZrusenaRadekState._ted`

**ID:** `SYMBOL-f4ca8d57181b7bef`. **Zdroj:** řádky 55–55.

```dart
DateTime _ted()
```

**Účel:** Poskytne nynější čas pro místní den a omezení obnovy.

**Vstupy a typy:** widget.nyni nebo systémové hodiny.

**Výsledek:** DateTime.

**Postup a větve:** Vrátí widget.nyni?.call() ?? DateTime.now().

**Vedlejší účinky:** Žádné vlastní I/O.

**Chyby a meze:** Výjimku injektovaných hodin nezachytí. Neprovádí toLocal nad injektovaným časem.

**Volající a návaznosti:** didUpdateWidget, _nacti a build.

**Čas a souběh:** Každé volání může vrátit jiný okamžik; datum je kalendář poskytnutého DateTime.

<a id="symbol-55967d7b1bf2e565"></a>
## `_PripominkaDavkyZrusenaRadekState.initState`

**ID:** `SYMBOL-55967d7b1bf2e565`. **Zdroj:** řádky 57–62.

```dart
void initState()
```

**Účel:** Připojí změnový notifier zrušení a načte první stav.

**Vstupy a typy:** Flutter init a sdílený InsulinDoseReminderService.zmenaZruseni.

**Výsledek:** void.

**Postup a větve:** super.initState přes mixin, addListener(_nacti), potom _nacti.

**Vedlejší účinky:** Dva zdroje signalizace: mixin a lokální notifier; první čtení prefs.

**Chyby a meze:** Bez vlastního catch; čtení má vnější catch, první _ted v _nacti je před ním.

**Volající a návaznosti:** Flutter po createState.

**Čas a souběh:** Notifikace v hlavním isolate fungují samostatně od lifecycle signálu; první čtení se nečeká.

<a id="symbol-5e0ea5799b7215fc"></a>
## `_PripominkaDavkyZrusenaRadekState.didUpdateWidget`

**ID:** `SYMBOL-5e0ea5799b7215fc`. **Zdroj:** řádky 64–72.

```dart
void didUpdateWidget(covariant PripominkaDavkyZrusenaRadek oldWidget)
```

**Účel:** Při skutečné změně widgetové konfigurace omezí četnost dalšího čtení.

**Vstupy a typy:** oldWidget a nullable _naposledy; aktuální _ted.

**Výsledek:** void; případně zahájí _nacti.

**Postup a větve:** Zavolá super; když _naposledy=null nebo absolutní rozdíl hodin je striktně větší než 30s, spustí _nacti.

**Vedlejší účinky:** Může načíst preferences, nevynucuje vždy build.

**Chyby a meze:** Práh je >30s, ne >=30s. Při stejné const instanci rodiče nemusí Flutter didUpdateWidget zavolat.

**Volající a návaznosti:** Flutter při aktualizaci konfigurace zachovaného State.

**Čas a souběh:** Absolutní rozdíl reaguje i na dostatečný pohyb hodin zpět. Nejde o periodické volání každých 30s.

<a id="symbol-b5a4ee829ea68c1c"></a>
## `_PripominkaDavkyZrusenaRadekState.dispose`

**ID:** `SYMBOL-b5a4ee829ea68c1c`. **Zdroj:** řádky 74–78.

```dart
void dispose()
```

**Účel:** Odhlásí změnový notifier při odstranění řádku.

**Vstupy a typy:** Implicitní State a stejná metoda _nacti jako při přihlášení.

**Výsledek:** void.

**Postup a větve:** RemoveListener ze zmenaZruseni, potom super.dispose přes mixin.

**Vedlejší účinky:** Zruší lokální posluchač a následně mixin odhlásí sdílený posluchač/observer podle počtu.

**Chyby a meze:** Neruší již běžící Future čtení; ty před setState hlídají mounted.

**Volající a návaznosti:** Flutter při odstranění State.

**Čas a souběh:** Po odhlášení se nové signály pro tento stav nepřipojují, dokončení dřívějšího I/O může ještě proběhnout.

<a id="symbol-1ecf16b1d6e6b40b"></a>
## `_PripominkaDavkyZrusenaRadekState._nacti`

**ID:** `SYMBOL-1ecf16b1d6e6b40b`. **Zdroj:** řádky 80–97.

```dart
Future<void> _nacti({bool vzdyPrekreslit = false})
```

**Účel:** Načte a porovná snapshot zrušení s volitelným nuceným překreslením.

**Vstupy a typy:** bool vzdyPrekreslit=false, SharedPreferences, hodiny _ted.

**Výsledek:** Future\<void>; při úspěchu případně změní _zruseni.

**Postup a větve:** Před try uloží _naposledy=_ted; získá prefs; vnitřní reload chybu ignoruje. Zavolá dnesniZruseni(prefs,_ted), hlídá mounted a při force nebo rozdílu nullable doJson řetězců provede setState.

**Vedlejší účinky:** Čte a reloaduje cache preferencí, zapisuje pouze pole State.

**Chyby a meze:** Vnější catch nic nemaže. ZruseniPripominky.doJson vrací String, porovnání je obsahové; nejde o porovnání identity dvou map.

**Volající a návaznosti:** Init, zmenaZruseni listener, didUpdateWidget a resume hook.

**Čas a souběh:** Bez sekvenčního tokenu čtení; _naposledy se mění i před neúspěchem. Nejde o potvrzení nativního zrušení budíku.

<a id="symbol-10787d9081333251"></a>
## `_PripominkaDavkyZrusenaRadekState._nacti.@setState:1`

**ID:** `SYMBOL-10787d9081333251`. **Zdroj:** řádky 92–92.

```dart
()
```

**Účel:** Přiřadí ověřený nullable snapshot řádku.

**Vstupy a typy:** Zachycené ZruseniPripominky? z z dnesniZruseni.

**Výsledek:** void.

**Postup a větve:** Nastaví _zruseni=z.

**Vedlejší účinky:** setState a build.

**Chyby a meze:** Neověřuje vlastní dávku z DB ani budík; platnost snapshotu posoudil service helper.

**Volající a návaznosti:** Podmíněný setState v _nacti.

**Čas a souběh:** Při force se provede i pro textově stejný záznam, aby se mohl změnit denní build guard.

<a id="symbol-54dd24e25dd21210"></a>
## `_PripominkaDavkyZrusenaRadekState.build`

**ID:** `SYMBOL-54dd24e25dd21210`. **Zdroj:** řádky 99–116.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí dnešní zrušení v jazyce kontextu.

**Vstupy a typy:** BuildContext, nullable _zruseni, widget.margin a _ted.

**Výsledek:** Shrink při null nebo jiném dni; jinak Padding s Text a klíčem b11_pripominka_zrusena_text.

**Postup a větve:** Hlídá den==dayKey(_ted), vezme maybeLocaleOf.languageCode nebo cs a předá snapshot do textZruseni; použije bodyMedium.

**Vedlejší účinky:** Pouze zobrazení.

**Chyby a meze:** Nevyžaduje AppLocalizations.of!; en/sk řeší service, jiné jazyky default cs. V build znovu neověřuje změnu času/typu plánu v prefs.

**Volající a návaznosti:** Flutter po čtení/setState či jiném skutečném buildu tohoto State.

**Čas a souběh:** Půlnoční skrytí nastane při buildu; bez signálu nebo buildu vlastní timer chybí.

## Stavová a konfigurační pole

| Pole | Typ a význam | Omezení |
|---|---|---|
| `PripominkaDavkyZrusenaRadek.margin` | `EdgeInsetsGeometry`. EdgeInsetsGeometry vnějšího odsazení textového řádku. | Default zero, caller bottom 12; neovlivní platnost zrušení. |
| `PripominkaDavkyZrusenaRadek.nyni` | `DateTime Function()?`. Volitelné DateTime Function() hodiny řádku. | Null bere DateTime.now; neprobíhá automatický převod injektovaného času na lokální. |
| `_PripominkaDavkyZrusenaRadekState._zruseni` | `ZruseniPripominky?`. Nullable ZruseniPripominky snapshot posledního úspěšného čtení. | Vnější chyba starý stav nemaže; build hlídá den, čas/typ nastavení posoudí jen nové čtení. |
| `_PripominkaDavkyZrusenaRadekState._naposledy` | `DateTime?`. Nullable DateTime začátku posledního pokusu _nacti. | Není to poslední úspěch; didUpdateWidget používá absolutní rozdíl striktně >30s. |

## Stálé role anonymních funkcí

- `reminder.cancelled.snapshot.commit` → [_PripominkaDavkyZrusenaRadekState._nacti.@setState:1](#symbol-10787d9081333251).
