# Odvolání před výmazem: úplná reference

[Postup pro uživatele](../../uzivatel/smazani-uctu-a-darovani.md) · [Technický tok](../../technika/odvolani-pred-vymazem.md) · [Moje data](../../uzivatel/ucet-a-data.md)

Každá současná definice má vlastní osmipolový výklad a úplný prototyp. Pole se počítají zvlášť; anonymní role jsou již zahrnuté mezi funkcemi. Současný zdroj byl čten staticky, bez skutečného účtu, exportu, sdílení nebo mazání. Starší izolované důkazy jiného SHA zůstávají v pracovní historii.

## SYMBOL-e53905735c53b9db

`ZjisteniOdvolani`

```dart
class ZjisteniOdvolani
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 26–35; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Nese výsledek zjištění, zda a jak nabídnout darovací odvolání.

**Vstupy:** bool schranka a případný DonationPackage odvolaciBalicek.

**Výstup:** Neměnná obálka dvou final referencí.

**Postup:** Uchová podporu schránky a případný nalezený čekající odvolací soubor.

**Vedlejší účinky:** Konstrukce nic neodesílá ani nerevokuje.

**Chyby a meze:** Null balíček běžně odpovídá aktivnímu darování, ale typ sám takovou invariantní vazbu nevynucuje.

**Volající a návaznosti:** zjistitOdvolaniPredVymazem a hlavní nabídková funkce.

**Čas a souběh:** Snapshot stavu; pozdější změny serveru znovu neověřuje samotná obálka.

## SYMBOL-6a296a677953d02a

`ZjisteniOdvolani.new`

```dart
const ZjisteniOdvolani({required this.schranka, this.odvolaciBalicek})
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 27–27; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Sestaví zjištění odvolání pro další UI.

**Vstupy:** required bool schranka a volitelný nullable balíček.

**Výstup:** Konstantně konstruovatelná ZjisteniOdvolani.

**Postup:** Přiřadí oba vstupy, nepředaný balíček je null.

**Vedlejší účinky:** Žádné HTTP nebo místní úložiště.

**Chyby a meze:** Neověřuje kind/status/ID předaného modelu.

**Volající a návaznosti:** Dvě návratové větve zjišťovací funkce.

**Čas a souběh:** Konstrukce neváže snapshot na konkrétní generaci účtu.

## SYMBOL-8b2552bde009f6d7

`zjistitOdvolaniPredVymazem`

```dart
Future<ZjisteniOdvolani?> zjistitOdvolaniPredVymazem(
  DonationApiClient api, {
  Duration limit = const Duration(seconds: 5),
})
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 39–56; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zjistí aktivní darování nebo dosud neodeslanou a nestaženou odvolací zprávu.

**Vstupy:** DonationApiClient api a Duration limit s výchozími 5 sekundami.

**Výstup:** `Future<ZjisteniOdvolani?>`; null při nesplněném výběru.

**Postup:** GET status s vlastním timeout; maDarovani vrátí hned. Jinak samostatný list s timeout, první revocation/ready s sentAt i downloadedAt null vrátí, jinak null.

**Vedlejší účinky:** Až dva HTTP čtecí požadavky.

**Chyby a meze:** Síť/404/timeout se šíří volajícímu. downloadedAt může být serverová stopa žádosti bez úspěšného předání.

**Volající a návaznosti:** nabidnoutOdvolaniPredVymazem; statické testovací scénáře.

**Čas a souběh:** Limit platí odděleně pro každý ze dvou Future, není celková pětisekundová záruka. Timeout nezaručuje anulování základního HTTP.

## SYMBOL-af52b401e558e297

`_Volba`

```dart
enum _Volba
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 58–58; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Vymezuje čtyři místní výsledky nabídky.

**Vstupy:** Žádné argumenty deklarace; hodnoty schranka, sdilet, bez a zpet.

**Výstup:** Enum _Volba.

**Postup:** Pojmenované hodnoty rozlišují odeslání, share, vědomé pokračování bez a návrat.

**Vedlejší účinky:** Deklarace nevykonává žádnou akci.

**Chyby a meze:** Null z uzavřeného dialogu je další výsledek mimo enum a hlavní switch jej výslovně řeší.

**Volající a návaznosti:** _NabidkaDialog tlačítka a switch hlavní nabídky.

**Čas a souběh:** Volba sama není serverový stav ani výsledek potvrzeného výmazu.

## SYMBOL-8d889bbce13d9d26

`nabidnoutOdvolaniPredVymazem`

```dart
Future<bool> nabidnoutOdvolaniPredVymazem(
  BuildContext context, {
  required DonationApiClient api,
  OdvolaciKodUloziste? uloziste,
  SdileniSouboru? sdilej,
  Future<Directory> Function()? adresar,
  Duration limit = const Duration(seconds: 5),
})
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 62–113; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Nabídne odvolání před nevratným výmazem a vrátí, zda pokračovat k dalším potvrzením.

**Vstupy:** BuildContext, klient, volitelné úložiště/share/adresář a discovery limit.

**Výstup:** `Future<bool>`; false při Zpět i null z dialogu, true také při chybě nebo nepotřebné nabídce.

**Postup:** Zkusí zjištění; chyba/null/unmounted dovolí true. Vytvoří Cubit a _Prubeh, opakuje dialog; send/share uspějí do true, neúspěch nabídku opakuje. finally spustí close bez čekání.

**Vedlejší účinky:** Čtení stavu, dialogy a podle volby revoke/send/share. Ve finally se zahájí cubit.close() bez čekání na jeho Future.

**Chyby a meze:** Výjimka zjištění i smyčky loguje jen runtimeType a vrací true. Konstrukce Cubitu a _Prubeh leží mimo tyto dva vnitřní try; případnou výjimku zachytí až MyData._deleteAccount. Nepřítomnost nabídky není potvrzení neexistence historického daru.

**Volající a návaznosti:** MyDataPage._deleteAccount před jeho vlastním varováním, pouze při registrovaném klientu.

**Čas a souběh:** mounted není generační ochrana ani zrušení HTTP. Limit neobaluje následné akce; true neprovádí samo účetní DELETE.

## SYMBOL-de439da812d018a7

`nabidnoutOdvolaniPredVymazem.@builder:1`

```dart
(_)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 92–92; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Sestaví konkrétní nabídku dostupných cest.

**Vstupy:** Nepoužitý kontext builderu a zachycený bool schranka.

**Výstup:** _NabidkaDialog.

**Postup:** Předá podporu schránky beze změny.

**Vedlejší účinky:** Pouze render, bez revoke nebo účtového výmazu.

**Chyby a meze:** Podpora vychází z dřívějšího statusu, ne z nového dotazu při každém renderu.

**Volající a návaznosti:** `showDialog<_Volba>` v hlavní nabídkové smyčce.

**Čas a souběh:** Při opakování nabídky se používá tentýž zachycený snapshot schranka.

## SYMBOL-17b1d61f58df8cec

`_Prubeh`

```dart
class _Prubeh
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 117–122; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Pamatuje již známý výsledek odvolání a soubor během jedné nabídky.

**Vstupy:** DonationPackage? balicek a pozdější DonationRevokeResult? odvolano.

**Výstup:** Místní měnitelný objekt _Prubeh.

**Postup:** Balíček může přijít už ze zjištění; úspěšné revoke uloží model, aby se po send/share chybě zbytečně neopakovalo.

**Vedlejší účinky:** Samotná třída neprovádí I/O.

**Chyby a meze:** Ztracenou odpověď revoke objekt nemůže obnovit; cache vzniká až po známém výsledku.

**Volající a návaznosti:** Hlavní nabídka a _zajistiBalicek.

**Čas a souběh:** Žije jen v jednom volání nabídky; není persistentní ani zamknutý proti změně účtu.

## SYMBOL-e09a7176c353b778

`_Prubeh.new`

```dart
_Prubeh(this.balicek)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 118–118; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Založí místní průběh s případnou již připravenou zprávou.

**Vstupy:** Poziční DonationPackage? balicek.

**Výstup:** Nový _Prubeh, odvolano začíná null.

**Postup:** Přiřadí balíček a ponechá druhé nullable pole bez známého výsledku.

**Vedlejší účinky:** Žádná revokace v konstruktoru.

**Chyby a meze:** Null balíček neznamená chybu a vyžádá případný pozdější revoke.

**Volající a návaznosti:** nabidnoutOdvolaniPredVymazem.

**Čas a souběh:** Nemá obnovu stavu z předchozího přerušeného volání.

## SYMBOL-75c249aebf03d933

`_zajistiBalicek`

```dart
Future<(DonationPackage?, bool)> _zajistiBalicek(
  BuildContext context,
  DarovaniCubit cubit,
  _Prubeh prubeh,
)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 127–159; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zajistí zprávu k odeslání nebo ukáže dostupné ruční údaje.

**Vstupy:** Context, DarovaniCubit a měnitelný _Prubeh.

**Výstup:** `Future<(DonationPackage?, bool)>`; druhý prvek dovoluje pokračování bez souboru.

**Postup:** Známý balíček vrátí hned. Jinak při neznámém výsledku await odvolat; chybu vysvětlí a dovolí nový výběr. Úspěch cacheuje. Bez ready balíčku ukáže ruční cestu a vrátí (null,true), s ready (b,false).

**Vedlejší účinky:** Nepřímo revoke a místní úklid kódu/obnova Cubitu; případně dialog.

**Chyby a meze:** Neověřuje revoked==true samostatně nad jeOk. Null výsledek, chybějící balíček či ruční donor/code mají různé návraty; neznámé údaje se nedoplňují odhadem.

**Volající a návaznosti:** _odeslat a _sdilet.

**Čas a souběh:** Po známém úspěchu se revoke v této smyčce neopakuje. Zavření ručního dialogu neověřuje uchování kódu ani výzkumné zpracování.

## SYMBOL-f219d88b6f4f4042

`_odeslat`

```dart
Future<bool> _odeslat(
  BuildContext context,
  DarovaniCubit cubit,
  _Prubeh prubeh,
)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 161–189; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Provede odvolací cestu přes přijímací schránku.

**Vstupy:** Context, Cubit a _Prubeh; lokálně zachytí l10n a případný messenger.

**Výstup:** `Future<bool>`; true dovolí pokračovat k dalším účetním potvrzením.

**Postup:** Zajistí balíček, při null vrátí jeho pokračovací bool. Jinak await odeslatOdvolani; pro jeOk a nenull model s odeslano zobrazí výsledek a true, jinak chybový dialog a false.

**Vedlejší účinky:** Revoke podle potřeby, serverová operace schránky, obnova stavu a Snackbar/dialog.

**Chyby a meze:** HTTP úspěch s revocation:null nepovažuje za úspěch. Modelové odeslano znamená pouze nenulovou revocation a nevyžaduje drops_failed=0 ani určitý status.

**Volající a návaznosti:** Volba _Volba.schranka v hlavní nabídce.

**Čas a souběh:** Parametr discovery limit zde nepůsobí. Serverové DELETE, revokační PUT a výzkumný výmaz jsou oddělené účinky; mounted není jejich potvrzení.

## SYMBOL-edab92a49ba9d12a

`_sdilet`

```dart
Future<bool> _sdilet(
  BuildContext context,
  DarovaniCubit cubit,
  _Prubeh prubeh,
)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 191–208; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Stáhne a nabídne systémové sdílení odvolacího souboru.

**Vstupy:** Context, Cubit a _Prubeh.

**Výstup:** `Future<bool>`; při jeOk true, při vysvětlené chybě false.

**Postup:** Zajistí zprávu, případný koncový bool vrátí; jinak await stahnoutASdilet. Živý context při neúspěchu ukáže důvod s případnými ručními údaji.

**Vedlejší účinky:** HTTP stažení, místní exports soubor, systémové share a následná obnova Cubitu.

**Chyby a meze:** Úspěšný Future share není potvrzení doručení. Pozdější obnova může také selhat a předchozí soubor může zůstat.

**Volající a návaznosti:** Volba _Volba.sdilet v nabídce.

**Čas a souběh:** Bez původní generace účtu a bez celkového pětisekundového limitu; příjemce není dotazován.

## SYMBOL-74e9d0442d60277e

`_chybaDialog`

```dart
Future<void> _chybaDialog(
  BuildContext context,
  String text,
  DonationRevokeResult? odvolano,
)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 211–257; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zobrazí konkrétní chybu nebo ruční cestu odvolání.

**Vstupy:** Context, String text a nullable výsledek revoke.

**Výstup:** `Future<void>` ze showDialog.

**Postup:** Předá znění a dostupný výsledek builderu dialogu.

**Vedlejší účinky:** Otevření dialogu, nikoli další HTTP.

**Chyby a meze:** Nepřítomný model znamená, že donor/code nemá co zobrazit. Neověřuje, zda si je člověk uchoval.

**Volající a návaznosti:** _zajistiBalicek, _odeslat a _sdilet.

**Čas a souběh:** Volající čeká na uzavření; výsledek dialogu sám nerozlišuje potvrzené doručení.

## SYMBOL-f6906cb95849ac72

`_chybaDialog.@builder:1`

```dart
(ctx)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 219–255; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Sestaví text chyby a případně ruční identifikaci odvolání.

**Vstupy:** Dialogový ctx, text a nullable DonationRevokeResult.

**Výstup:** AlertDialog s posuvným obsahem a Zavřít.

**Postup:** Vždy zobrazí text; důvod přidá při null revocationPackage a známém reason. S modelem zobrazí donorId a kód, chybějící hodnoty jako ?.

**Vedlejší účinky:** Jen render čitelných údajů a navigační akce.

**Chyby a meze:** Otazník neoznačuje platný kód; samotný dialog neověřuje správnost ručního předání.

**Volající a návaznosti:** showDialog v _chybaDialog.

**Čas a souběh:** Údaje mohou žít v modelu po dobu nabídky; zavření není jejich bezpečná zeroizace.

## SYMBOL-049a711f8b986add

`_chybaDialog.@builder:1.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 251–251; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Uzavře vysvětlení nebo ruční údaje.

**Vstupy:** Dialogový ctx.

**Výstup:** void; pop bez návratové hodnoty.

**Postup:** Navigator.of(ctx).pop().

**Vedlejší účinky:** Zavře tento dialog.

**Chyby a meze:** Nepotvrzuje, že kód byl opsaný nebo revokace doručena.

**Volající a návaznosti:** Tlačítko Zavřít v _chybaDialog.

**Čas a souběh:** Další chování určuje volající: návrat do nabídky nebo pokračování k varování výmazu.

## SYMBOL-211ab025c21b1a4d

`_NabidkaDialog`

```dart
class _NabidkaDialog extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 259–309; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zobrazuje předvýmazovou volbu revokace nebo vědomého pokračování.

**Vstupy:** bool schranka a lokalizovaný context.

**Výstup:** StatelessWidget _NabidkaDialog.

**Postup:** Uchová podporu schránky a v build nabídne dostupné cesty.

**Vedlejší účinky:** Konstrukce nic neodvolává ani nemaže.

**Chyby a meze:** Od RUN10 (e430febf5) dialog nemá poznámku NÁVRH; právní schválení textu se zde neprokazuje.

**Volající a návaznosti:** Builder hlavní nabídkové smyčky.

**Čas a souběh:** Widget je snapshot jedné nabídky, ne serverová záruka dostupnosti pozdější akce.

## SYMBOL-07386bec3694c74e

`_NabidkaDialog.new`

```dart
const _NabidkaDialog({required this.schranka})
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 260–260; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Převezme podporu odeslání do schránky.

**Vstupy:** required bool schranka.

**Výstup:** Konstantně konstruovatelný dialog.

**Postup:** Přiřadí finální pole.

**Vedlejší účinky:** Žádná síťová akce.

**Chyby a meze:** False skryje tlačítko, neznamená odstranění všech historických souborů.

**Volající a návaznosti:** nabidnoutOdvolaniPredVymazem builder.

**Čas a souběh:** Neprovádí obnovení podpory při každém zobrazení.

## SYMBOL-3f8d0168a2bfefa1

`_NabidkaDialog.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 265–308; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Vykreslí vysvětlení před výmazem a všechny příslušné akce.

**Vstupy:** BuildContext, l10n, theme a schranka.

**Výstup:** AlertDialog s posuvným vysvětlením a tlačítky.

**Postup:** Zobrazí důsledky ztráty kódu a poznámku, že se kód smaže s účtem (od RUN10, e430febf5, bez poznámky NÁVRH). Odeslat do schránky jen při true; share, bez a Zpět vždy.

**Vedlejší účinky:** Render; skutečné účinky řídí hlavní smyčka podle výsledného enum.

**Chyby a meze:** Běžné uzavření bez volby vrací null a rodič skončí false, i když komentář mluví jen o Zpět.

**Volající a návaznosti:** Flutter pro _NabidkaDialog.

**Čas a souběh:** Není progress skutečného serverového výmazu; tento dialog předchází jeho vlastním potvrzením.

## SYMBOL-9180278cd9aced8e

`_NabidkaDialog.build.@onPressed:1`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 288–288; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zvolí odeslání odvolání do schránky.

**Vstupy:** Context nabídky; tlačítko existuje při schranka=true.

**Výstup:** void; pop s _Volba.schranka.

**Postup:** Vrátí enum čekající smyčce.

**Vedlejší účinky:** Pouze navigace dialogu; samotné HTTP přijde později.

**Chyby a meze:** Výsledek volby není potvrzené odeslání.

**Volající a návaznosti:** FilledButton f9_vymaz_do_schranky.

**Čas a souběh:** Před dalším await hlavní smyčka znovu ověří mounted.

## SYMBOL-029239e9ed8587c6

`_NabidkaDialog.build.@onPressed:2`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 293–293; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zvolí souborovou cestu odvolání.

**Vstupy:** Context nabídky.

**Výstup:** void; pop s _Volba.sdilet.

**Postup:** Vrátí příslušnou hodnotu enum.

**Vedlejší účinky:** Zavře nabídku, neotevírá samo systémové share.

**Chyby a meze:** Neověřuje dostupnost výsledného balíčku.

**Volající a návaznosti:** TextButton f9_vymaz_sdilet.

**Čas a souběh:** Stažení a share řídí následná _sdilet.

## SYMBOL-5594804ded1963e9

`_NabidkaDialog.build.@onPressed:3`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 298–298; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Dovolí pokračovat bez provedení nabízené revokace.

**Vstupy:** Context nabídky.

**Výstup:** void; pop s _Volba.bez.

**Postup:** Vrátí vědomé rozhodnutí čekající smyčce.

**Vedlejší účinky:** Zavře nabídku, nevolá revoke.

**Chyby a meze:** Výzkumná data ani balíčky tím nejsou odvolané; další účetní potvrzení zůstávají.

**Volající a návaznosti:** TextButton f9_vymaz_bez.

**Čas a souběh:** True z hlavní funkce je povolení postupu, nikoli okamžitý DELETE.

## SYMBOL-d41149102cf1b36e

`_NabidkaDialog.build.@onPressed:4`

```dart
()
```

Zdroj `mobile/lib/presentation/pages/darovani/odvolani_pred_vymazem.dart`, deklarace 303–303; SHA-256 `04c251afd1aded42d69231906e7515fff9cd620d5948decdf841ae45787b0713`.

**Účel:** Zruší současný postup předvýmazové nabídky.

**Vstupy:** Context nabídky.

**Výstup:** void; pop s _Volba.zpet.

**Postup:** Vrátí enum, který hlavní funkce převede na false.

**Vedlejší účinky:** Zavření dialogu bez účtového DELETE.

**Chyby a meze:** Předchozí revoke z dřívějšího pokusu ve stejné smyčce se tím automaticky nevrací.

**Volající a návaznosti:** TextButton f9_vymaz_zpet.

**Čas a souběh:** Rodič MyData skončí před varováním; již provedené vnější účinky zůstávají samostatné.

## Pole a konstanty

### FIELD-4d839052c31bda77

```dart
/// Server má přijímací schránku (`dropbox_configured == true`).
  final bool schranka;
```

**Účel:** Podpora schránky ze zjištěného stavu.

**Vstupy:** Povinný pojmenovaný nenulový bool schranka v konstruktoru ZjisteniOdvolani.

**Výstup:** Hodnota pole ZjisteniOdvolani.schranka typu bool.

**Postup:** Status dropboxConfigured??false.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor ZjisteniOdvolani.

**Chyby a meze:** False může znamenat chybějící pole staršího serveru.

**Volající a návaznosti:** Čtení: Hlavní nabídka a její dialog.

**Čas a souběh:** Snapshot discovery, ne živé ověření dostupnosti dalšího PUT.

### FIELD-9301e726b111238d

```dart
/// Už odvolané, ale odvolací zpráva ještě neodešla ani se nestáhla.
  /// `null` = darování je aktivní (odvolání se teprve vytvoří).
  final DonationPackage? odvolaciBalicek;
```

**Účel:** Dříve připravená odvolací zpráva pro nabídku.

**Vstupy:** Volitelný pojmenovaný DonationPackage? odvolaciBalicek; nepředaná hodnota je null.

**Výstup:** Hodnota pole ZjisteniOdvolani.odvolaciBalicek typu DonationPackage?.

**Postup:** Nalezený první ready revocation bez sentAt/downloadedAt, jinak při aktivním daru null.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor výsledku zjištění.

**Chyby a meze:** Typ sám nevaliduje ID, kind ani status.

**Volající a návaznosti:** Čtení: Inicializace _Prubeh.

**Čas a souběh:** Finální reference na modelový snapshot; pozdější odpovědi serveru tento objekt automaticky neobnovují.

### FIELD-ec36961fde039590

```dart
DonationPackage? balicek;
```

**Účel:** Cache známého odvolacího balíčku v jedné nabídce.

**Vstupy:** Povinný poziční DonationPackage? balicek v _Prubeh.new; lze výslovně předat null.

**Výstup:** Hodnota pole _Prubeh.balicek typu DonationPackage?.

**Postup:** Přichází ze zjištění nebo z úspěšného revoke, poté se znovu vrací.

**Vedlejší účinky:** Inicializace nebo změna: _Prubeh.new a _zajistiBalicek.

**Chyby a meze:** Nenulová cache se vrací před další ready kontrolou.

**Volající a návaznosti:** Čtení: _zajistiBalicek; _odeslat a _sdilet používají jeho vrácený balíček.

**Čas a souběh:** Krátkodobá RAM cache bez perzistence a bez původní generace účtu.

### FIELD-106efec0518bde50

```dart
DonationRevokeResult? odvolano;
```

**Účel:** Cache známého výsledku revoke.

**Vstupy:** Nullable DonationRevokeResult? bez initializeru, proto výchozí null; doplní jej až známý výsledek.

**Výstup:** Hodnota pole _Prubeh.odvolano typu DonationRevokeResult?.

**Postup:** Start null, při známém úspěchu se uloží a další pokusy revoke neopakují.

**Vedlejší účinky:** Inicializace nebo změna: _zajistiBalicek.

**Chyby a meze:** Ztracenou neznámou odpověď tímto nelze obnovit; donor/code mohou být null.

**Volající a návaznosti:** Čtení: _zajistiBalicek, _odeslat a _sdilet; _chybaDialog dostává hodnotu jako samostatný argument.

**Čas a souběh:** Obsahuje i citlivý kód po dobu nabídky, bez zaručené zeroizace.

### FIELD-0756a19794116e15

```dart
final bool schranka;
```

**Účel:** Viditelnost schránkové akce v dialogu.

**Vstupy:** Povinný pojmenovaný nenulový bool schranka v _NabidkaDialog.new.

**Výstup:** Hodnota pole _NabidkaDialog.schranka typu bool.

**Postup:** Při true přidá Odeslat odvolání do schránky.

**Vedlejší účinky:** Inicializace nebo změna: Konstruktor _NabidkaDialog.

**Chyby a meze:** Skrytí tlačítka neznamená výzkumné smazání nebo automatické revoke.

**Volající a návaznosti:** Čtení: build dialogu.

**Čas a souběh:** Používá snapshot z počátečního discovery i při opakování nabídky.

## Čtyři hodnoty výsledné volby

- `_Volba.schranka`: Volba budoucího odeslání; sama ještě nic neposílá.
- `_Volba.sdilet`: Volba budoucího stažení a systémového sdílení.
- `_Volba.bez`: Vědomé pokračování k účetním potvrzením bez této revokace.
- `_Volba.zpet`: Ukončení předkroku s false; nevrací dřívější serverové účinky.
