# Skener potravin: server, místní záloha a životní cyklus

[Technika](README.md) · [Návod pro uživatele](../uzivatel/skenovani-potravin.md) · [Reference 31 aktuálních a 6 nahrazených karet](../reference/mobile/skener-potravin.md) · [Karta potraviny](karta-potraviny.md)

Vlastník: mobil / veřejné potraviny. Výběr zdroje odpovídá zdrojovému stavu z 15. října 2026 (mobil 1.29.2+41, rozlišení přetížení v backendu U7 1.39.0) a jeho text se od té doby nezměnil. Kamera a čtení kódu popisují změnu RUN4-ZX z 30. října 2026 a odebrání oprávnění K-R5-3 a A7e z 31. října. Projekt nyní dokládá druhý build 1.42.0+56 a jeho instalaci 1. listopadu, následně build 1.43.0+57 a instalaci 4. listopadu; to samo nenahrazuje položkový výpis oprávnění. Ten dokládá až čtení archivních APK (viz [oprávnění](#skener-opravneni)). První 1.42 sestavení bylo zrušeno. APK do 1.41.0+55 používalo dřívější knihovnu, viz [historické srovnání](#skener-vydane-apk). Sestavení, instalace a nasazení dokládá [matice verzí](../zmeny/vydani.md). Původní funkce výběru zdroje byly vykonány v 96 izolovaných kontrolách; kamerový a databázový průchod čeká.

## Propojení vrstev

Rychlé přidání otevírá BarcodeScannerPage přes _openFoodDbAndOfferBolus. Knihovní ReaderWidget předá platný kód metodě _onScan, ta získá FoodCacheDao, FoodApiClient a ConnectivityService z GetIt. NajdiPotravinuPodleKodu rozhodne o zdroji. Výsledek se zobrazí pomocí NutritionCard.show; NutritionCardResult se předává zpět na živý kontext rychlého přidání, které teprve posuzuje navazující nabídku dávky. Start kamery hlásí ReaderWidget metodě _onKamera.

~~~mermaid
flowchart TD
  A[Platný kód ze skeneru] --> B{Online při zahájení?}
  B -->|ne| C[Místní cache]
  B -->|ano| D[GET foods/barcode]
  D -->|použitelná potravina| E[Pokus o zápis cache]
  E --> F[Karta odpovědi serveru]
  D -->|null nebo needsRefresh| C
  D -->|Dio chyba nebo vlastní limit| C
  C --> G{Místní řádek?}
  G -->|ano| H[Karta s datem uložení]
  G -->|ne| I[Zpráva podle důvodu]
  F --> J[Výsledek karty volajícímu]
  H --> J
~~~

Stejný helper používá FoodSearchPage při výběru nalezeného výrobku s neprázdným kódem. Tam se kód předem trimuje a další rozhodování se liší: při offline výsledku bez cache může zůstat původní položka vyhledávání, pokud nemá needsRefresh. Skener nemá takovou původní položku. Ani jedna cesta nepředává kartě přímo offline/pretizeno; karta dostává potravinu, datum a serverNenasel.

## Rozhodnutí o zdroji

Helper bere barcode beze změny, snapshot boolean online a tři asynchronní funkce. Sám nerozpoznává síť, neověřuje formát EAN, nemá timeout, retry ani maximální stáří cache.

| Větev | Čtení | Zápis | Výstupní příznaky |
|---|---|---|---|
| Offline | Jen cache | Žádný | offline=true, pretizeno=false, serverNenasel=false |
| Online, použitelný model | Server | Pokus o cache | Vše false, datum null |
| Server vrátí null | Server, pak cache | Žádný | serverNenasel=true pouze při místním nálezu |
| Serverový model needsRefresh=true | Server, pak cache | Model se nezapíše | Stejně jako null |
| Dio 503 s off_rate_limited nebo off_unavailable | Server, pak cache | Žádný | offline=true a pretizeno=true |
| Ostatní DioException | Server, pak cache | Žádný | offline=true, pretizeno=false |
| Jiná výjimka serverového callbacku | Server | Žádný | Výjimka se propustí |

Cache nález se převádí na PublicFood a přidává se cachedAt. Bez řádku je food i datum null. ServerNenasel proto není univerzálním indikátorem HTTP 404: při prázdné cache zůstane false. Text bez nálezu se řídí prioritou pretizeno, offline, ostatní.

FoodApiClient převádí HTTP 404 na null, ostatní Dio chyby propustí a pro sken nastavuje receiveTimeout 15 sekund. Pokud by někdo helperu předal callback, který přímo vyhodí DioException se statusem 404, helper ji vyloží jako síťovou nedostupnost. Ověření pokrývá oba rozdílné kontrakty. Null či typově poškozené JSON tělo může vyvolat jinou výjimku, která na cache automaticky nepřejde.

Výjimky z čtení cache se také propouštějí. Výjimky zápisu jsou naopak zachyceny široce: debug zpráva a vrácení čerstvého serverového modelu. Úspěch zobrazení tedy není potvrzení trvalého uložení.

## Co přesně znamená 503 U7

JePretizeniDatabazeVyrobku vyžaduje skutečný response.statusCode 503 a Map tělo. Přijímá error=off_rate_limited nebo off_unavailable přímo či uvnitř detail Map přes _jeKodPretizeni. Status uvedený pouze v těle nestačí; obecná 503, HTML, jiný kód nebo 429 nevyhoví. Shoda v detail může vyhovět i vedle jiného error v kořeni.

Backend používá dva odlišné kódy: off_rate_limited pro vyčerpaný vlastní procesní limit a off_unavailable pro nedostupnou odpověď OFF bez použitelného serverového nálezu. U7-1b rozšiřuje novou 503 i na druhý případ. Mobil je sjednotí do pretizeno+offline a stejné lokalizované věty.

Tělo v obou případech obsahuje retry_after_s=60; mobil toto číslo nečte a nevytváří minutový časovač. Při prázdné místní cache používá běžné dvousekundové čekání. S místní kopií otevře její datovanou kartu bez samostatné hlášky přetížení.

Externí OFF 429/503, timeout a jiné chyby v návratu off_neodpovedel tedy v aktuální větviU7-1b již nevedou na 404. Router nejdříve zaznamená metriky a vrátí 503 off_unavailable. Vlastní limit oproti tomu metriky přeskočí. Podrobné pořadí a skutečné zploštění HTTP chyby dokládá [kontrakt skenu](../api/potraviny-sken.md).

Backendový limit produktu je oddělený od limitu textového hledání. Přesné serverové větve mají samostatnou referenci služby; tento text z nich používá pouze kontrakt potřebný pro mobil.

## Obsah místní zálohy

Převod zachovává serverId, kód, name/nameCz, značku, sacharidy, tuk, bílkoviny, energii, vlákninu, velikost/popisek porce, zdroj, důvěru a kategorii. Nullable hodnoty se zapisují jako explicitní Value(null), nikoli jako chybějící pole. CachedAt se nastavuje při každém připraveném zápisu, včetně aktualizace existujícího řádku.

Cukry, sourceId, carbsIncludeFiber, carbsNote a needsRefresh v místní tabulce nejsou. Po načtení tedy první čtyři chybí a needsRefresh má konstruktorový default false. Karta má vlastní odvození příznaku USDA podle zdroje, takže ztrátu polí nelze zaměnit za jistý zánik celého upozornění. Přesná pravidla jsou v [kartě potraviny](karta-potraviny.md).

FoodCacheDao hledá přesnou shodu kódu, nejvýše jeden řádek. Upsert při nenull kódu nejprve hledá stávající řádek a aktualizuje jeho localId; jinak použije insertOrReplace. Vlastní implementace nemá zde deklarované vyhledání podle name+source. Schéma nemá takovou jedinečnou kombinaci. Komentář DAO proto není podkladem pro tvrzení o deduplikaci bezkódových položek.

Cache není historický jídelní snímek. Změna cache sama nepřepisuje dříve zaznamenané jídlo. Datum z telefonu se liší od serverového last_fetched_at i data události jídla.

## Jedno čtení a návrat z karty

Skener pracuje v režimu jednoho kódu. Knihovna vyhodnotí snímek a platný výsledek předá metodě _onScan; další snímek zpracuje nejdříve zhruba po dvou sekundách (výchozí scanDelaySuccess a scanDelay po jedné sekundě), po neúspěšném snímku po jedné sekundě. Neplatné čtení, například kód s chybnou kontrolní číslicí, aplikace nedostane a nezobrazí k němu žádnou hlášku.

Processing guard odmítne kód dřív, než se přečte. Jinak [kodZeSkenu](../reference/mobile/skener-potravin.md#symbol-b77256ec5e46157a) vrátí text kódu doslova; null nebo shoda s lastBarcode skončí bez dotazu. Řetězec se neořezává, nedoplňuje ani nekontroluje a stejný text jde do `GET /foods/barcode/{kód}` i do hledání v místní cache.

Úvodní lokalizace a setState stojí před try. Poté processing=true a lastBarcode přetrvají přes lookup i otevřenou kartu. Kamera se při kartě nezastavuje: náhled i čtení běží dál a další kódy zahodí processing. Po lookup je mounted kontrola; karta dostává potravinu a případné označení místní kopie.

Nenull výsledek karty se předá Navigator.pop. Null výsledek jen vymaže lastBarcode; finally při mounted uvolní processing. Zůstane-li tentýž kód v záběru, další čtení může kartu otevřít znovu. Skenování samotné nezapisuje výskyt jídla, nespouští synchronizaci jídla ani dávku.

Bez nálezu má SnackBar při přetížení osm sekund, jinak čtyři; dvě sekundy čekání drží processing, potom se lastBarcode smaže. Další čtení může stejný kód zopakovat ještě během viditelnosti původní zprávy.

Akce Zadat ručně nejprve testuje mounted a až potom použije context pro pop bez výsledku. Oprava odpovídá historickému pádu popsanému v komentáři k 10. 9.; dohledaný commit je z 11. 9. Tyto údaje nejsou totéž datum.

## Chyby a odchod z obrazovky

Catch v _onScan zobrazí nutritionError pouze při mounted a nemaže lastBarcode. Po chybě proto tentýž kód zůstane potlačen; jiný kód projde. Kamera se kvůli chybě nezastavuje ani neobnovuje.

Odchod během lookup neodvolá síťový požadavek ani zápis do cache. Teprve po dokončení helperu se kontroluje mounted. Odchod během karty zabrání pozdnímu pop. Obsluha není navázaná na generaci účtu; ověření neprokazuje konkrétní přenos dat mezi skutečnými účty.

Dispose zruší hlídač startu kamery a volá super.dispose. Kameru uvolňuje vlastní dispose knihovního ReaderWidget bez čekání; konec nativní kamery ani ostatních úloh se nepotvrzuje. Pozdní SnackBar akce má vlastní mounted guard.

<a id="skener-kamera-zxing"></a>
## Kamera a knihovna ZXing

Kód repozitáře po změně RUN4-ZX čte kódy knihovnou `flutter_zxing` 3.1.0 (zxing-cpp přes FFI, licence MIT) a kameru ovládá plugin `camera` 0.12 přes CameraX, bez Google Play služeb. Stránka používá zadní kameru (výchozí volbu knihovny), všechny formáty (`Format.any`), celý snímek (`cropPercent: 0`) a důkladnější hledání (`tryHarder`). Rámeček 260×160 je jen vizuální vrstva a oblast čtení neomezuje. Galerie a přepnutí kamery nejsou zapnuté. Svítilnu nabízí tlačítko knihovny nahoře uprostřed, pokud kamera při startu přijme nastavení blesku.

Text kódu vytváří knihovna. Podle jejího zdroje se při zapnutém EAN-13 hlásí UPC-A jako třináctimístný kód s úvodní nulou a UPC-E se převádí na tutéž třináctimístnou podobu; doplňkový dvou- nebo pětimístný kód se ignoruje. Kódy GS1 a binární obsah dostávají textovou podobu knihovny. Aplikace tento text dál nemění. Uložený klíč se ale s přečteným textem shodovat nemusí: server ukládá kód tak, jak jej vrátí Open Food Facts (`code` odpovědi), telefon ukládá kód ze serverové odpovědi a obě cache hledají přesnou shodu přečteného textu. Jak Open Food Facts převádí dvanácti- a třináctimístné podoby UPC, zde doložené není. Zda dřívější ML Kit vracel u UPC stejnou podobu, z dostupného zdroje doložit nelze; shoda řetězců mezi oběma knihovnami proto ověřená není. Registr nálezů to vede jako FIND-D3-967: jde o vstup vyhledání potraviny, a tedy i sacharidů pro návrh dávky; dokumentace chování jen popisuje a o dalším postupu rozhoduje vlastník.

Start kamery hlídá stránka dvěma cestami. Knihovna po úspěšné inicializaci nebo chybě volá _onKamera. Chyba vede na kartu s důvodem: odepřený přístup (text výjimky obsahuje CameraAccessDenied, CameraAccessRestricted nebo slovo permission) dostane větu o oprávnění a tlačítko Otevřít nastavení, jiná chyba obecnou větu s neupraveným textem výjimky. Pokud telefon kameru nenabídne, knihovna nic nehlásí; po 15 sekundách proto hlídač ukáže větu, že se kamera nespustila. Pozdější úspěšný start kartu skryje. Karta vždy nabízí Zadat ručně, které zavře skener bez výsledku.

<a id="skener-opravneni"></a>
Oprávnění CAMERA deklaruje manifest aplikace a o systémový souhlas žádá plugin CameraX při vytvoření kamery. Knihovna ZXing vytváří kameru bez zvuku (`enableAudio: false`), proto plugin žádá jen o kameru, ne o mikrofon. Plugin `camera_android_camerax` 0.7.6+1, který knihovna používá, ve svém vlastním manifestu deklaruje navíc `RECORD_AUDIO` a `WRITE_EXTERNAL_STORAGE` (jen do Androidu 9). Od změny K-R5-3 (commit `1e4d0536`) manifest aplikace v repozitáři obě oprávnění odebírá zápisem `tools:node="remove"`, protože skener zvuk nenahrává ani neukládá soubory; `CAMERA` zůstává. Na odvozené oprávnění to ale nestačilo. První sestavení APK 1.42.0+56 z 31. října (revize `ec3b668d`) mělo podle changelogu APK navíc `READ_EXTERNAL_STORAGE`. Podle changelogu ho k zápisu, který plugin žádá, přidalo samo slučování manifestů jako odvozené oprávnění; sloučený manifest dokumentace nečetla, takže tento původ ověřený není. Projekt toto sestavení zrušil; podle changelogu neopustilo počítač, na kterém vzniklo. Commit `463043e2` (A7e) proto v manifestu aplikace odebírá stejným zápisem i `READ_EXTERNAL_STORAGE`. Žádost o oprávnění k úložišti dokumentace v `mobile/lib` nenašla a manifest žádného Flutter pluginu z `pubspec.lock` čtení úložiště nedeklaruje. Druhé sestavení 1.42.0+56 z 31. října 20:52 (revize `d196d863`, SHA prefix `58E13A9D9FDEA820`) svazuje build README s konkrétním celým hashem. Novější changelog už výslovně hlásí A7e shodu s 1.41.0+55 (29=29, bez RECORD_AUDIO a READ/WRITE_EXTERNAL_STORAGE); tvrzení tedy není omezené jen na název starého commitu. Položkový výpis tohoto APK dokumentace 13. listopadu přečetla přímo z archivního souboru se stejným celým hashem: vlastní čtecí skript otevřel APK jako archiv ZIP a přečetl binární manifest, bez aapt2 a bez spouštění. APK deklaruje 29 oprávnění `uses-permission`, mezi nimi `CAMERA`; `RECORD_AUDIO`, `READ_EXTERNAL_STORAGE` ani `WRITE_EXTERNAL_STORAGE` v něm nejsou. Archivní APK 1.41.0+55 má stejný seznam. Nezávislý peer výpis obou souborů zopakoval vlastním parserem a FIND-D3-950 je tím uzavřený (doklady `pracovni/overeni/agent-n3-36-20261113` a `pracovni/overeni/peer-n3-36-20261113`). Pro novější 1.43.0+57 se dochoval build log se souhrnem G7 shoda 30, baseline cestou 1.42 a novým SHA prefixem FCE95927F22C42BB; ani tento souhrn neobsahuje položkové řádky ani nenahrazuje výpis staršího APK. APK 1.46.0+60 (SHA-256 začínající `6591BA1239501E1A`, shodné s evidencí vydání; u majitele nainstalované od 12. listopadu 2026) má podle stejného čtení 31 oprávnění: proti 1.42.0+56 navíc `READ_BLOOD_GLUCOSE` (čtení glykémie) a `READ_HEALTH_DATA_IN_BACKGROUND` (čtení dat na pozadí) z Health Connect, která changelog uvádí jako dvě oprávnění navíc v kontrole G7 schválená majitelem; žádné oprávnění neubylo, `CAMERA` zůstává a mikrofon ani úložiště nepřibyly. Nezávislý peer výpis zopakoval vlastním parserem nad souborem se stejným hashem (doklady `pracovni/overeni/agent-n3-38-20261113` a `pracovni/overeni/peer-n3-38-20261113`). U předchozího APK 1.46.1+61 i u APK 1.46.2+62 nainstalovaného 17. listopadu 2026 uvádí changelog APK kontrolu G7 „oprávnění beze změny“; jejich položkový výpis dokumentace nečetla. Podrobnosti rozlišuje [G7 a dochované doklady](klientske-sestavovaci-skripty.md#g7-opravneni). Plugin také deklaruje funkci `android.hardware.camera.any` bez `required="false"`; jak ji sloučení zapíše vedle volitelné kamery z manifestu aplikace, rovněž ověřené není. FIND-D3-951 se týká uses-feature; G7 porovnává jen oprávnění a tuto funkci nehlídá. Knihovna obnovuje kameru po návratu do popředí jen tehdy, když už byla inicializovaná. Po povolení kamery v nastavení se proto skener na stejné obrazovce sám nespustí; je potřeba jej zavřít a otevřít znovu. Toto chování je odvozené ze zdroje knihovny a na telefonu ověřené není.

<a id="skener-vydane-apk"></a>
## Rozdíl proti vydanému APK

APK do 1.41.0+55 včetně bylo podle historické evidence sestavené z revize, která změnu RUN4-ZX neobsahuje. Používá `mobile_scanner` 6.0.11 s Google ML Kit: ovladač s DetectionSpeed.normal, metodu _onDetect s prvním rawValue záchytu, zastavení kamery při otevřené kartě a nové spuštění po jejím zavření bez výsledku a ikonu svítilny v horní liště. Při chybě kamery ukáže výchozí chybový prvek knihovny jen s ikonou a obecnou anglickou větou, bez důvodu a bez tlačítek. Výběr zdroje, cache, karta potraviny a návaznost na nabídku dávky jsou v obou verzích stejné; text kódu UPC, který do nich vstupuje, se ale může lišit (viz [Kamera a knihovna ZXing](#skener-kamera-zxing), FIND-D3-967). Dřívější jednotky popisuje [reference](../reference/mobile/skener-potravin.md#symbol-ae09c5d693107fe5). Manifest aplikace v revizi vydaného APK (`e79978bc`) deklaruje pro kameru jen `CAMERA` a nic neodebírá. Tehdejší plugin `mobile_scanner` 6.0.11 ve svém manifestu deklaruje také jen `CAMERA`. Mikrofon ani zápis do úložiště nedeklaruje manifest žádného Flutter pluginu z `pubspec.lock` této revize; manifesty knihoven z Mavenu (například ML Kit a AndroidX) čtené nebyly. Úplný výpis oprávnění ze sestaveného souboru vydaného APK projektové doklady neobsahují; záznam kontroly A7e jen uvádí, že první sestavení 1.42.0+56 mělo proti němu navíc `READ_EXTERNAL_STORAGE`. Dokumentace proto 13. listopadu přečetla výpis přímo z archivního APK 1.41.0+55: 29 oprávnění `uses-permission` s `CAMERA`, bez `RECORD_AUDIO`, `READ_EXTERNAL_STORAGE` i `WRITE_EXTERNAL_STORAGE`, tedy stejný seznam jako u druhého sestavení 1.42.0+56 ([oprávnění](#skener-opravneni)).

## Zobrazení a ověření

Build sestavuje horní lištu jen s titulkem, náhled ReaderWidget, rámeček, indikátor hledání, spodní nápovědu a případnou kartu chyby kamery. Rámeček a nápověda propouštějí dotyky (IgnorePointer), aby nepřekryly tlačítka knihovny. Vzhled a hardware jsou staticky přečtené, nevykonané.

[Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-skener-potravin) identifikuje SHA zdrojů a každou náhradu. Vybraná původní Dart těla výběru zdroje i vnitřních uzávěrů běžela s celým skutečným FoodApiClient; text těchto jednotek je v aktuálním zdroji shodný. Metody kamery po RUN4-ZX (_onScan, _onKamera, initState, build) tímto ověřením neprošly. Projektový test RUN4-ZX hlídá odstranění ML Kit, doslovné předání kódu funkcí kodZeSkenu a věty chyby kamery; kameru ani knihovnu nespouští. Projektový test K-R5-3 ([`run5_k_r5_3_4_5_2026_10_31_test.dart`](../reference/testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-870c0f3115ae7112)) čte jen text manifestu aplikace: odebírací řádky mikrofonu a zápisu, od A7e i řádek čtení úložiště (test `cteni_uloziste_odstraneno_z_manifestu_2026_10_31`), a deklaraci `CAMERA`. Sloučený manifest ani sestavené APK nekontroluje. Dokumentace tyto testy nespouštěla.

[Výsledky 96 kontrol](../vyvoj/overeni-dokumentace.md#overeni-skener-potravin) nejsou telefonní akceptací. Dosud neověřený scénář zahrnuje oprávnění, rozpoznání kódu skutečnou knihovnou, cyklus pozadí/popředí, svítilnu, vzhled a navazující záznam jídla. Žádný skutečný účet, API, DB ani fotoaparát se při zdejším ověření nepoužil.

[Měření nenalezených potravin](../provoz/potraviny-nenalezeno.md) rozlišuje jmenovatele a neodpovězené dotazy; vlastní limit skenu se do něj v U7 vůbec nepočítá.

[Samostatná kontrola místní cache](cache-potravin.md) dokládá upsert a dotazy 55 kontrolami skutečného Drift/SQLite v paměti. Bez kódu se stejná položka při běžném insertu může uložit opakovaně.
