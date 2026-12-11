# Syai nastavení, živost a záchrana — úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/syai-nastaveni-a-texty.md) · [Textové stavy](syai-texty.md)

Úplná reference modulu `syai_nastaveni.dart` zahrnuje 24 jednotek včetně testovacího setteru a dvou vnořených callbacků. Pole, varianty enumu a výchozí argumenty jsou vysvětlené na konci. Popis je ověřený čtením kódu; funkční průchod telefonem má samostatný doklad. [Platnost a vydání](../../zmeny/vydani.md).

<a id="symbol-89b5b493c185a743"></a>

## SyaiStavPripojeni

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 30–48.

```dart
enum SyaiStavPripojeni
```

**Účel:** Pět stavů připojení pro UI.

**Vstupy:** Bez vstupu.

**Výsledek:** Pět jmenovaných enum hodnot.

**Postup:** Pět stavů připojení pro UI. Pět jmenovaných enum hodnot.

**Účinky:** Žádné.

**Chyby a meze:** Časový význam neurčuje enum, ale vyhodnotStavSyai.

**Souvislosti:** Používají jej nastavení, texty, dashboard a background.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používají jej nastavení, texty, dashboard a background.

<a id="symbol-6d94240013ad072d"></a>

## vyhodnotStavSyai

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 50–76.

```dart
SyaiStavPripojeni vyhodnotStavSyai({required bool zapnuto, required int? zapnutoOdMs, required int? posledniHodnotaMs, required DateTime ted})
```

**Účel:** Odvodí stav Syai z příznaku a časů.

**Vstupy:** Příznak zapnutí, dva volitelné epochové časy a referenční čas.

**Výsledek:** Vypnuto, čekání, připojeno, nic nepřišlo nebo mlčí.

**Postup:** Vypnuto má přednost. Kladný čas poslední hodnoty s rozdílem nejvýše 15min dává pripojeno. Je-li starší a není před posledním zapnutím, vrací mlci. Jinak chybějící čas zapnutí dává nicNeprislo; rozdíl od zapnutí nejvýše 15min čekání, větší nicNeprislo. Záporný rozdíl také splní horní mez.

**Účinky:** Žádné.

**Chyby a meze:** Budoucí poslední timestamp má záporné stáří a projde jako čerstvý; funkce nemá horní +15min mez a převod epochy může vyhodit.

**Souvislosti:** Volají ji SyaiNastaveni.stav a source-liveness.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Volají ji SyaiNastaveni.stav a source-liveness.

<a id="symbol-89c81c404a07219b"></a>

## SyaiNastaveni

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 78–427.

```dart
class SyaiNastaveni
```

**Účel:** Statický jmenný prostor nastavení, živosti, záchrany a úklidu Syai.

**Vstupy:** Bez instance.

**Výsledek:** Sada statických operací.

**Postup:** Statický jmenný prostor nastavení, živosti, záchrany a úklidu Syai. Sada statických operací.

**Účinky:** Operace uvnitř čtou a mění prefs a soubory.

**Chyby a meze:** Nezajišťuje transakčnost mezi SharedPreferences a soubory.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `syai_nastaveni.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): `nactiZachranuSNecitelnymi` (R2-14, 29. 10. 2026) vrací vedle položek i jména souborů, které nešly přečíst nebo mají neprázdný poškozený řádek (R3-12). `zachranaKeSmazaniSync` vybere ke smazání po exportu jen čitelné soubory. Měření mimo 0,5–40 mmol/l se dál vědomě vynechávají. Obě metody zatím nemají vlastní identitu.

**Souvislosti:** Volají jej UI, background, účetní cleanup a Moje data.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Volají jej UI, background, účetní cleanup a Moje data.

<a id="symbol-61a92eb994a04dc8"></a>

## SyaiNastaveni._

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 79–79.

```dart
SyaiNastaveni._()
```

**Účel:** Soukromý konstruktor zakazuje běžné instance.

**Vstupy:** Bez parametrů.

**Výsledek:** Nevytváří veřejně použitelnou instanci.

**Postup:** Soukromý konstruktor zakazuje běžné instance. Nevytváří veřejně použitelnou instanci.

**Účinky:** Žádné.

**Chyby a meze:** Použitelný jen uvnitř knihovny.

**Souvislosti:** Třída je statický jmenný prostor.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Třída je statický jmenný prostor.

<a id="symbol-d4e074683cfdbba8"></a>

## SyaiNastaveni.slozka

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 83–90.

```dart
static Future<Directory> slozka()
```

**Účel:** Odvodí a zapamatuje support/syai adresář.

**Vstupy:** Bez parametrů; používá platformní support directory.

**Výsledek:** Objekt Directory, nikoli záruku existující složky.

**Postup:** Odvodí a zapamatuje support/syai adresář. Objekt Directory, nikoli záruku existující složky.

**Účinky:** Nastaví procesovou cache _slozkaZnama.

**Chyby a meze:** Chyby provideru propaguje; adresář nevytváří.

**Souvislosti:** Složku předávají další Syai operace.

**Životní cyklus:** Asynchronní získání platformní cesty; cache nastaví až po návratu provideru, nevytvoří adresář.

<a id="symbol-db4e329924d981d9"></a>

## SyaiNastaveni.slozkaZnama

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 95–95.

```dart
static Directory? get slozkaZnama
```

**Účel:** Vrátí procesově známou složku Syai.

**Vstupy:** Bez parametrů.

**Výsledek:** Directory nebo null.

**Postup:** Vrátí procesově známou složku Syai. Directory nebo null.

**Účinky:** Žádné.

**Chyby a meze:** Neověřuje existenci ani účetní příslušnost.

**Souvislosti:** Nastavuje ji slozka().

**Životní cyklus:** Synchronní čtení procesové cache; není trvalá evidence existující složky.

<a id="symbol-ba7eb9804ee284fc"></a>

## SyaiNastaveni.slozkaZnamaProTest

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 100–100.

```dart
static set slozkaZnamaProTest(Directory? d)
```

**Účel:** Test-only setter nastaví nebo vynuluje procesovou cache známé Syai složky bez platformního provideru.

**Vstupy:** Nullable Directory.

**Výsledek:** Setter nevrací hodnotu.

**Postup:** Test-only setter nastaví nebo vynuluje procesovou cache známé Syai složky bez platformního provideru. Setter nevrací hodnotu.

**Účinky:** Přímo přepíše statické pole _slozkaZnama.

**Chyby a meze:** Neověřuje existenci adresáře, účet ani oprávnění; visibleForTesting je záměr použití, nikoli runtime brána.

**Souvislosti:** Aktuální callsites jsou jen ve statickém testu upozornění před smazáním účtu; produkční kód čte getter slozkaZnama.

**Životní cyklus:** Synchronní přepsání společné procesové cache; visibleForTesting není runtime omezení přístupu.

<a id="symbol-0d1fe056d832924b"></a>

## SyaiNastaveni.jeZapnuto

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 102–103.

```dart
static bool jeZapnuto(SharedPreferences prefs)
```

**Účel:** Čte lokální příznak zapnutí Syai.

**Vstupy:** SharedPreferences.

**Výsledek:** Bool; chybějící klíč znamená false.

**Postup:** Čte lokální příznak zapnutí Syai. Bool; chybějící klíč znamená false.

**Účinky:** Pouze čtení prefs.

**Chyby a meze:** Neověřuje přijímací gate ani data.

**Souvislosti:** Používá ji stav a UI.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá ji stav a UI.

<a id="symbol-1595aecd52262d4e"></a>

## SyaiNastaveni.stav

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 106–112.

```dart
static SyaiStavPripojeni stav(SharedPreferences prefs, DateTime ted)
```

**Účel:** Přečte tři preference a vyhodnotí stav.

**Vstupy:** SharedPreferences a referenční čas.

**Výsledek:** SyaiStavPripojeni.

**Postup:** Přečte tři preference a vyhodnotí stav. SyaiStavPripojeni.

**Účinky:** Pouze čtení prefs.

**Chyby a meze:** Dědí budoucí-timestamp mez vyhodnotStavSyai.

**Souvislosti:** Používají jej UI a textové stavy.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používají jej UI a textové stavy.

<a id="symbol-9859fdd689c69e53"></a>

## SyaiNastaveni.jeZivy

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 116–122.

```dart
static bool jeZivy(SharedPreferences prefs, DateTime ted)
```

**Účel:** Považuje Syai za živý jen ve stavu připojeno.

**Vstupy:** SharedPreferences a čas.

**Výsledek:** Bool.

**Postup:** Považuje Syai za živý jen ve stavu připojeno. Bool.

**Účinky:** Pouze čtení prefs.

**Chyby a meze:** Dědí budoucí timestamp jako čerstvý. Jakoukoli výjimku ze stav převádí na false.

**Souvislosti:** Volá cgm_source_liveness.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Volá cgm_source_liveness.

<a id="symbol-e9e97845db9106bd"></a>

## SyaiNastaveni.zapni

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 126–137.

```dart
static Future<void> zapni({required SharedPreferences prefs, required Directory dir, required DateTime ted})
```

**Účel:** Zapíše lokální zapnutí a vytvoří přijímací gate.

**Vstupy:** Prefs, Syai adresář a čas.

**Výsledek:** Future\<void>.

**Postup:** Zapíše lokální zapnutí a vytvoří přijímací gate. Future\<void>.

**Účinky:** Nejprve zapisuje enabled/time do prefs, pak vytváří adresář a gate.

**Chyby a meze:** Bez rollbacku: pozdější I/O chyba může ponechat prefs zapnuté bez gate. Bool výsledky setBool/setInt se nevyhodnocují.

**Souvislosti:** Volá zapínací karta.

**Životní cyklus:** Více await kroků bez rollbacku a bez zámku s receiverem či souběžným vypnutím.

<a id="symbol-a152d1a6f8a825ee"></a>

## SyaiNastaveni.vypni

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 140–155.

```dart
static Future<void> vypni({required SharedPreferences prefs, required Directory dir})
```

**Účel:** Vypne lokální příjem a maže gate.

**Vstupy:** Prefs a adresář.

**Výsledek:** Future\<void>.

**Postup:** Vypne lokální příjem a maže gate. Future\<void>.

**Účinky:** Nejdřív zkusí smazat souborovou bránu, potlačí FileSystemException, potom nastaví prefs false a odstraní čas zapnutí.

**Chyby a meze:** Jen FileSystemException gate je zachycena; prefs chyby propagují a neodstraněná gate může dál přijímat. Bool výsledky setBool/remove se nevyhodnocují.

**Souvislosti:** Volá zapínací karta a cleanup.

**Životní cyklus:** Nejprve souborová brána, potom předvolby. Bez transakce a bez mazání fronty.

<a id="symbol-f035fea300149179"></a>

## SyaiNastaveni.pocetNeodeslanychZFronty

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 161–179.

```dart
static Future<int> pocetNeodeslanychZFronty({required SharedPreferences prefs, required Directory dir, DateTime? ted})
```

**Účel:** Spočítá platné položky nad vyšším kurzem push/DB.

**Vstupy:** Prefs, adresář a volitelný čas.

**Výsledek:** Počet nebo -1 při jakékoli chybě.

**Postup:** Načte push a DB kurzor, vybere větší, přidá hranici účtu a zavolá SyaiFronta.vyber. Vrací délku filtrované deduplikované dávky; catch vrací-1. Vyber vylučuje čas striktně větší než ted+15min, nikoli každou budoucí hodnotu.

**Účinky:** Čte kurzory a raw frontu.

**Chyby a meze:** Validaci deleguje parseru; catch-all mění chybu na -1.

**Souvislosti:** Předchází záchraně a account cleanup.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Předchází záchraně a account cleanup.

<a id="symbol-49943bf76fa3affe"></a>

## SyaiNastaveni.zachranNeodeslanouFrontu

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 187–213.

```dart
static Future<SyaiZachranaFronty> zachranNeodeslanouFrontu({required SharedPreferences prefs, required Directory dir, DateTime? ted})
```

**Účel:** Přejmenuje aktuální a starší díly fronty na rescue soubory.

**Vstupy:** Prefs, adresář a volitelný čas.

**Výsledek:** Původní kandidátní počet z výběru (nebo -1) a příznak selhání jednotlivého přejmenování; není to nově ověřený počet skutečně zachráněných položek.

**Postup:** Při počtu 0 skončí bez IO přejmenování. Jinak sestaví čas a seznam aktuálního i nalezených starých dílů. Každý existující soubor zkusí přejmenovat na rescue jméno. Pouze zachycený FileSystemException nastaví ponechatFrontu; vrátí původní n a tento flag.

**Účinky:** Čte počet a přejmenovává existující díly.

**Chyby a meze:** Per-file zachytí jen FileSystemException; jiné chyby mohou propagovat. Počet -1 vyvolá pokus o přejmenování stejně jako kladný počet, sám však nenastavuje ponechatFrontu. Příznak je true jen při zachyceném selhání přejmenování.

**Souvislosti:** Volá account cleanup před smazVse.

**Životní cyklus:** Počet je snímek před přejmenováním; operace není transakce se souběžným receiverem ani pozdějším úklidem.

<a id="symbol-26a404f0135d90be"></a>

## SyaiNastaveni.seznamZachrany

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 219–232.

```dart
static Future<List<String>> seznamZachrany(Directory dir)
```

**Účel:** Asynchronně vypíše názvy rescue souborů.

**Vstupy:** Adresář.

**Výsledek:** Při dokončeném výpisu lexikograficky seřazené názvy; při chybě dosud nasbíraný, případně prázdný seznam před sort.

**Postup:** Asynchronně vypíše názvy rescue souborů. Při dokončeném výpisu lexikograficky seřazené názvy; při chybě dosud nasbíraný, případně prázdný seznam před sort.

**Účinky:** Čte adresář.

**Chyby a meze:** Chybu čtení převádí na dosud nasbíraný seznam, nerozlišuje úplnost/částečnost/absenci. Catch vrací před řazením.

**Souvislosti:** Používá Moje data.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá Moje data.

<a id="symbol-67a97fd9d753092b"></a>

## SyaiNastaveni.seznamZachranySync

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 237–250.

```dart
static List<String> seznamZachranySync(Directory dir)
```

**Účel:** Synchronně vypíše názvy rescue souborů.

**Vstupy:** Adresář.

**Výsledek:** Při dokončeném výpisu seřazené názvy; při chybě dosud nasbíraný seznam před sort.

**Postup:** Synchronně vypíše názvy rescue souborů. Při dokončeném výpisu seřazené názvy; při chybě dosud nasbíraný seznam před sort.

**Účinky:** Synchronně čte adresář.

**Chyby a meze:** Chybu převádí na dosud nasbíraný, případně prázdný seznam; při návratu z catch se řazení neprovede.

**Souvislosti:** Používá nactiZachranu.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá nactiZachranu.

<a id="symbol-9338056d6eba5781"></a>

## SyaiNastaveni.nactiZachranu

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 257–258.

```dart
static List<SyaiPolozka> nactiZachranu(Directory dir)
```

**Účel:** Best-effort načte a deduplikuje rescue položky.

**Vstupy:** Adresář.

**Výsledek:** Položky seřazené podle data.

**Postup:** Na HEAD je tělo výraz `nactiZachranuSNecitelnymi(dir).polozky`; ten projde výpis rescue souborů, synchronně čte text a rozděluje řádky, parsuje a filtruje rozsah 0,5–40mmol/L. Jedna společná mapa ponechá první výskyt klíče napříč celým průchodem. Catch přeskočí zbytek daného souboru. Výsledný seznam řadí dateMs vzestupně; filtr budoucnosti zde není.

**Účinky:** Čte rescue soubory, drží mapu podle idempotency key.

**Chyby a meze:** Výjimka přeskočí zbytek daného souboru; první klíč vyhrává a není filtr budoucnosti.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `syai_nastaveni.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): Vrácené položky jsou stejné jako dřív: poškozený řádek i nečitelný soubor se do položek nedostanou. Nová metoda je navíc vrací jako `necitelne`, `nactiZachranu` je zahazuje.

**Souvislosti:** Používá Moje data pro export/obnovu.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá Moje data pro export/obnovu.

<a id="symbol-86deba31b635478f"></a>

## SyaiNastaveni.nactiZachranu.@putIfAbsent:1

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 291–291.

```dart
() => m
```

**Účel:** Callback vrací právě parsovanou položku pro nový klíč.

**Vstupy:** Uzavírá proměnnou m.

**Výsledek:** SyaiPolozka m.

**Postup:** Callback vrací právě parsovanou položku pro nový klíč. SyaiPolozka m.

**Účinky:** Může vložit hodnotu přes putIfAbsent.

**Chyby a meze:** Nespustí se pro duplicitní klíč; první položka zůstává.

**Souvislosti:** Vnořený callback nactiZachranu.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Vnořený callback nactiZachranu.

<a id="symbol-938ac76b255c5f3a"></a>

## SyaiNastaveni.nactiZachranu.@sort:1

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 279–279.

```dart
(a, b)
```

**Účel:** Callback řadí rescue položky podle epochového data.

**Vstupy:** Dvě SyaiPolozka.

**Výsledek:** Celé číslo z compareTo.

**Postup:** Callback řadí rescue položky podle epochového data. Celé číslo z compareTo.

**Účinky:** Mění pořadí seznamu skrze sort.

**Chyby a meze:** Stabilitu pro shodné časy negarantuje.

**Souvislosti:** Vnořený callback nactiZachranu.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Vnořený callback nactiZachranu.

<a id="symbol-e4dfcadde22f6029"></a>

## SyaiNastaveni.smazZachranu

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 324–336.

```dart
static int smazZachranu(Directory dir, List<String> jmena)
```

**Účel:** Maže vybrané rescue soubory podle prefixu.

**Vstupy:** Adresář a názvy.

**Výsledek:** Počet zachycených per-item selhání; neexistující a prefixem odmítnuté názvy počet nezvyšují.

**Postup:** Maže vybrané rescue soubory podle prefixu. Počet zachycených per-item selhání; neexistující a prefixem odmítnuté názvy počet nezvyšují.

**Účinky:** Synchronně maže soubory.

**Chyby a meze:** Kontroluje jen prefix názvu, ne kanonický basename/containment; výjimky jednotlivých souborů zachytí a započítá, ostatní položky pokračují.

**Souvislosti:** Používá Moje data.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá Moje data.

<a id="symbol-69d331397e04113f"></a>

## SyaiNastaveni.smazVse

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 353–380.

```dart
static Future<int> smazVse({required SharedPreferences prefs, required Directory dir, bool ponechatFrontu = false})
```

**Účel:** Čistí Syai soubory a preference a zapisuje novou hranici.

**Vstupy:** Prefs, adresář a volba ponechat frontu.

**Výsledek:** Počet zachycených FileSystemException při mazání, pokud metoda doběhne; nikoli počet úspěšně smazaných souborů.

**Postup:** Vyjmenuje díly a spojí je se známými jmény. Při ponechatFrontu přeskočí díly; jinde počítá FileSystemException mazání. Následně postupně remove všech prefKlice a zavolá _zapisHraniciZbytku. Výjimka před posledním krokem ho může přeskočit.

**Účinky:** Zjišťuje díly, maže soubory, odstraňuje prefs a zapisuje hranici/kurzory.

**Chyby a meze:** Nemá obecný catch; počáteční získání dílů a prefs.remove mohou ukončit zbytek. File delete chytá jen FileSystemException; bool remove se neověřuje.

**Souvislosti:** Volá account cleanup; ponechatFrontu pochází ze záchrany.

**Životní cyklus:** Součást přepínání účtu; nadřazený caller po zachycené chybě pokračuje fail-open.

<a id="symbol-96ddc3d01258c706"></a>

## SyaiNastaveni._zapisHraniciZbytku

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 387–426.

```dart
static Future<void> _zapisHraniciZbytku({required SharedPreferences prefs, required Directory dir})
```

**Účel:** Best-effort nastaví hranici a oba kurzory na konec zbylé fronty.

**Vstupy:** Prefs a adresář.

**Výsledek:** Future\<void>.

**Postup:** Vnější catch potlačí každou chybu. Zjistí zbylé díly a zachová maximum staré hranice a nového kurzoru výběru. Při vyhozené chybě výběru porovná současný čas. Bez dílu hranici odstraní, se zbytkem a nekladným max použije nyní; postupně zapisuje hranici a oba kurzory bez transakce.

**Účinky:** Čte díly a zapisuje tři preference.

**Chyby a meze:** Celý catch je fail-open; zápisy nejsou transakční a může zůstat stará/částečná hranice.

**Souvislosti:** Volá ji smazVse.

**Životní cyklus:** Poslední best-effort krok po odstraňování prefs. Částečný zápis tří klíčů nebo stará hranice mohou zůstat.

<a id="symbol-11f358d3aff99ee1"></a>

## SyaiZachranaFronty

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 430–438.

```dart
class SyaiZachranaFronty
```

**Účel:** Výsledek záchrany s počtem a rozhodnutím o ponechání fronty.

**Vstupy:** Hodnoty poskytne konstruktor.

**Výsledek:** Neměnný datový nosič.

**Postup:** Výsledek záchrany s počtem a rozhodnutím o ponechání fronty. Neměnný datový nosič.

**Účinky:** Žádné.

**Chyby a meze:** Negarantuje, že počet je nezáporný.

**Souvislosti:** Vrací jej zachranNeodeslanouFrontu.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Vrací jej zachranNeodeslanouFrontu.

<a id="symbol-89c0500664d361d6"></a>

## SyaiZachranaFronty.new

Zdroj: `mobile/lib/core/services/syai/syai_nastaveni.dart`, řádky 431–431.

```dart
const SyaiZachranaFronty({required int pocet, bool ponechatFrontu = false})
```

**Účel:** Sestaví neměnný výsledek záchrany.

**Vstupy:** Povinný počet, volitelně ponechatFrontu=false.

**Výsledek:** SyaiZachranaFronty.

**Postup:** Sestaví neměnný výsledek záchrany. SyaiZachranaFronty.

**Účinky:** Žádné.

**Chyby a meze:** Nevynucuje rozsah počtu.

**Souvislosti:** Používá jej záchranná operace.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače. Používá jej záchranná operace.

## Pole, konstanty a výchozí parametry

Varianty `SyaiStavPripojeni`: `vypnuto`, `cekamNaPrvniHodnotu`, `pripojeno`, `nicNeprislo`, `mlci`.

| Vlastník | Pole | Typ a výchozí stav |
|---|---|---|
| `SyaiNastaveni` | `_slozkaZnama` | `static Directory?`, null |
| `SyaiZachranaFronty` | `pocet` | `final int`, povinné při konstrukci |
| `SyaiZachranaFronty` | `ponechatFrontu` | `final bool`, false |

`smazVse.ponechatFrontu` a `SyaiZachranaFronty.ponechatFrontu` mají výchozí hodnotu `false`. Pole a enum varianty nejsou další callable identity.
