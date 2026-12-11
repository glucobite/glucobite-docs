# Vlastní úpravy knihovny Health Connect

[Vývoj](README.md) · [Testování](testovani.md) · [Health Connect pro uživatele](../uzivatel/health-connect.md) · [Chybová cesta](../technika/health-fork-chybove-vetve.md) · [Vlastní reference](../reference/android/health-fork.md) · [Původ knihovny](../reference/android/health-upstream.md)

Vlastník: správce mobilní a nativní integrace. Platnost: [jediná matice vydání](../zmeny/vydani.md). Aktuální vlastní zdroje, patch i návaznosti byly přečtené a staticky porovnané. Dřívější projektové doklady sestavení se vztahují k uvedeným vydáním; nový Gradle build, telefonní průchod ani test Health Connectu v tomto dokumentačním běhu neproběhl.

## Co se skutečně používá

Mobil deklaruje `health: ^13.3.1`, ale vrcholový `dependency_overrides` přesměrovává knihovnu na `third_party/health`. Rozhodující je místní kopie. `UPSTREAM-VERSION` i její `pubspec.yaml` uvádějí 13.3.1. Aktuálně přečtený blok `health` v locku má `source: path`, cestu `third_party/health`, verzi 13.3.1 a `dependency: direct main`. Tento poslední popisek není podmínkou ochrany; rozhodující cesta a zdroj se kontrolují odděleně. Soubor lock není potvrzení instalace konkrétního APK.

Fork vyžaduje Dart `^3.12.0` a Flutter `>=3.44.0`. Android knihovna deklaruje compile/target SDK 36, minimum 26 a Java/Kotlin JVM 11; hlavní Android aplikace má vlastní cíl JVM 17. Hodnota `kotlin_version=1.9.22` v převzatém `buildscript` zůstala zapsaná, sama však není důkazem skutečně vyřešené verze celé Gradle sestavy. Přítomné iOS soubory a registrace knihovny nejsou potvrzením podpory GlucoBite na iOS.

## Šest skutečně dotčených souborů

| Soubor v `mobile/third_party/health` | Vlastní změna |
|---|---|
| `android/src/main/kotlin/cachet/plugins/health/GlucoBiteSafety.kt` | Nový logovací handler scope, helper chybové odpovědi a dvě textové konstanty. |
| `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | Handler připojený do sdíleného scope; odpovědnost celé třídy a připojení enginu jsou individuálně popsané. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | Sedm lokálních `catch (Throwable)`; odebrání oprávnění má pouze log, ostatních šest pokus o chybovou odpověď. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | Zachycená chyba `getData` se vrací jako error místo úspěšného prázdného seznamu. |
| `android/build.gradle` | Odstranění vlastního aplikování `kotlin-android` a přechod z `kotlinOptions` na `kotlin.compilerOptions`; JVM 11 zachováno. |
| `pubspec.yaml` | Minimální požadavky Dart/Flutter pro tuto konfiguraci sestavení; verze knihovny zůstává 13.3.1. |

Oficiální archiv 13.3.1 má ověřený otisk a celý vybraný obsah byl porovnán. Z 38 souborů je 32 byte-identických, pět změněných a jeden vlastní nový. Uložený patch obsahuje všech šest dotčených cest; přesná textová aplikace všech 15 hunků proti archivovému základu odpovídá aktuálním zdrojům. Porovnání normalizuje CRLF při práci s textem; není vydáváno za nové spuštění sestavení nebo zkoušku aplikace patche pomocí Gitu. Vlastní metadata `README-GLUCOBITE-FORK.md`, `UPSTREAM-VERSION` a `glucobite-fork.patch` mají svůj účel navíc vůči převzatému balíčku.

Knihovna obsahuje 22 individuálně popsaných vlastních nebo změněných jednotek, včetně devíti callbacků, a tři sekundární deklarace. Starších 383 raw identit zůstává dohledatelných: 13 odpovídá vlastním jednotkám, 370 patří do odůvodněné převzaté skupiny. Aktuální přesnější seznam 70 nezměněných Kotlin deklarací se s tímto inventářem překrývá; nesčítá se s ním. [Úplná mapa a původ](../reference/android/health-upstream.md).

## Tři smlouvy, které je nutné zachovat

1. **Chyba operace a scope.** Lokální chráněné tělo se pokouší doručit chybu konkrétnímu volání. Handler scope pouze loguje nezachycené selhání a nemá jeho `Result`. Není globálním handlerem všech vláken, časovým limitem ani zárukou fungujících alarmů.
2. **Čtení a význam absence.** Chyba uvnitř `getData` musí zůstat odlišitelná od platného `[]`. Aplikace potřebuje současně `readFailed` a stav READ_STEPS. Odstranění této odlišnosti může změnit neznámé kroky na zdánlivě naměřenou nulu. Ne všechny ostatní převzaté čtecí metody používají stejný kontrakt.
3. **Sestavení a použitý zdroj.** Místní override, lock, požadované nástroje a Kotlin konfigurace musí odpovídat posuzované sestavě. Úspěšné zachycení chyby nezaručuje kompatibilitu sestavení a úspěšný build nedokládá každou chybovou větev.

Podrobný [technický kontrakt](../technika/health-fork-chybove-vetve.md) vysvětluje argumenty před `try`, okamžitou odpověď `revokePermissions`, zrušení scope, více stránek i převzaté Dart obaly vracející při chybě `false`.

## Co kontrolují G6 a G6b

Wrapper ověřuje umístění override, adresář a označení verze, existenci bezpečnostního souboru, text jména handleru, shodu tří verzí a tvar Kotlin konfigurace. Hledá nekomentované řádky odpovídající `scope.launch {` a na následujícím neprázdném řádku vyžaduje `try {`. Po `pub get` G6b čte blok knihovny v locku a vyžaduje `source: path` s cestou forku.

Jde o textové kontroly. Neprokazují typ zachycené výjimky, pokrytí jinak zapsaných korutin, právě jednu odpověď, úspěšný překlad ani úplné chování kanálu. Chybějící detekovaný `launch` by se sám neproměnil v důkaz ochrany. Hlavní analyzer navíc vylučuje `third_party/**`, takže jeho zelený výsledek není kontrolou celé knihovny.

**Varování G6/G6b build nezastaví.** Wrapper je uloží do výsledné evidence. Při předání sestavy je nutné projít tato varování spolu s výsledkem překladu a identitou artefaktu. Pro dřívější skutečná sestavení platí jejich datované projektové doklady v matici vydání; nepřevádějí se na nový výsledek tohoto běhu.

## Údržba při změně základu

Postup je určen vývojáři v oddělené pracovní kopii. Níže uvedené sestavení a telefonní scénáře v tomto dokumentačním běhu nebyly provedené. Předpokladem je přístup k požadovaným nástrojům, vlastní schválené testovací konfiguraci a syntetické oddělené instalaci; [úplný postup sestavení](../instalace/android.md) určuje další požadavky.

1. Určete přesné upstream vydání a získejte jeho oficiální metadata, archiv a deklarovaný SHA-256. V pracovní složce pro aktualizaci ověřte otisk staženého archivu. Při neshodě nepokračujte s jeho obsahem; návrat je dosavadní zajištěná kopie.
2. Vedle stávající knihovny připravte čistý základ. Uchovejte dosavadní vlastní zdroje, README, patch, verzi, licence i pracovní změny. Před zajištěním nesmažte jedinou existující kopii. Do běžného vendoringu nepatří upstream `example/` a `test/`; jejich samostatné testování vyžaduje vlastní prostředí.
3. Porovnejte celý vybraný strom a individuálně posuďte všechny tři smlouvy výše. Stav starého upstream issue nebo PR nenahrazuje porovnání nové implementace. Nové metody, argumentové validace a nové cesty zrušení prověřte i mimo dříve upravené řádky.
4. Do připravené kopie přeneste pouze stále potřebné rozdíly. Zachovejte význam `revokePermissions`, chyby `getData` a zpracování neznáma na straně aplikace. Kontext patche, který nesedí, vyžaduje obsahovou revizi; nevnucujte mu staré řádky mechanicky.
5. Aktualizujte `UPSTREAM-VERSION`, verzi místního balíčku, požadavek hlavní aplikace a minimum nástrojů jako jednu změnu. Přegenerujte patch pro **všechny dotčené soubory včetně `pubspec.yaml`**, nikoli pouze adresář `android`. Ověřte, že čistý základ s patchem textově odpovídá zamýšlené kopii; neponechte nezahrnutou vlastní změnu.
6. Z adresáře `mobile` připravené kopie proveďte schválené získání závislostí; zkontrolujte následný blok `health` v locku. Rozhodující je `source: path` a správná cesta/verze, ne historický příklad hodnoty `dependency`. Dále postupujte podle vývojových kontrol a build wrapperu. Zaznamenejte nástroje, varování G6/G6b, výsledek překladu a otisk APK; varování není samo odmítnutí buildu.
7. V syntetické telefonní sestavě ověřte dostupnost poskytovatele, odmítnuté a odebrané oprávnění, platný prázdný den, selhání jedné skupiny, další stránky, zrušení a opakování. Kontrolujte význam nuly proti neznámému údaji i stav cache. Nepoužívejte pacientská data a nevyvolávejte skutečné alarmové situace jako dokumentační experiment.
8. Aktualizujte reference, příklady, konfiguraci, matici vydání a evidence skutečného ověření. Dokud není změna převzatá, ponechte možnost návratu k předchozí zajištěné sadě zdrojů a kompatibilní sestavě. Návrat zdrojů neprokazuje návrat dat ani instalace; patří do obecného postupu aktualizace.

[Oficiální návod Flutteru pro autory pluginů](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors) podporuje odstranění vlastního aplikování KGP, přechod na `compilerOptions` a zvýšení minima Flutter/Dart. Neprokazuje úspěšný build této konkrétní aplikace. Budoucí verze nástrojů posuzujte podle aktuálních oficiálních požadavků, ne podle historického odhadu v komentáři.

## Kdy lze místní úpravy opustit

Nejprve musí být doloženy všechny tři smlouvy v náhradní implementaci a jejích volajících: lokální i záložní zacházení s chybou, rozlišení selhání od platného prázdna a kompatibilní sestavení. Samotná migrace KGP nebo vyřešené issue nestačí. Odstranění override, místní kopie a build kontrol je následná posuzovaná změna se zkouškou celé sestavy; tato dokumentace je neprovádí.

Upstream `LICENSE` je MIT s copyrightem Technical University of Denmark (2020) a požadavkem zachovat oznámení. Tím se neurčuje licence celého GlucoBite ani jeho dokumentace. Před přenosem zachovejte původ a licenční soubory; [licence a převzaté části](../reference/android/health-upstream.md) mají oddělenou evidenci.
