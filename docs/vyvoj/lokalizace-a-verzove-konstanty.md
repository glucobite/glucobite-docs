# Lokalizace a verzové konstanty

[Vývoj](README.md) · [Identita mobilního sestavení](../reference/mobile/identita-sestaveni.md) · [Matice dohledu](../technika/dohled-verze.md) · [Evidence vydání](../zmeny/vydani.md)

Číslo verze a text rozhraní jsou součástí konkrétního sestavení. Úprava zdrojového souboru sama nezmění již nainstalovanou aplikaci. Vývojář musí udržet shodu deklarací, generovaných textů, výsledného artefaktu a dokladu jeho instalace; každá z těchto skutečností má vlastní důkaz.

## Identita komponent

Mobilní pubspec.yaml určuje version ve tvaru jádro+build. AppBuildInfo ji opakuje jako synchronně dostupné konstanty version a build. fullVersion je spojí, display v debug režimu přidá -dev. To umožňuje označit diagnostiku i v době, kdy není možné čekat na platformní plugin. Tato třída nečte metadata skutečného jiného zařízení.

V backend/build_info.py je BACKEND_VERSION provozní číslo zdroje a LATEST_APP_VERSION výchozí nejnovější mobilní verze pro konfiguraci. Konfigurační override může údaj o nejnovější APK změnit. Dohled má vlastní matice a očekávané verze; pro rozhodnutí o nové APK používá číslo oznámené backendem, jak vysvětluje [samostatná kapitola](../technika/dohled-verze.md).

Konkrétní současná čísla, sestavení, otisky a doložené instalace jsou soustředěné v [evidenci vydání](../zmeny/vydani.md). Záměna zdrojového latest za již nasazený údaj by mohla návštěvníkovi dohledu vysvětlit aktualizaci nesprávně.

## Odkud pocházejí texty mobilu

l10n.yaml používá složku lib/l10n, šablonu app_en.arb, výstup app_localizations.dart a třídu AppLocalizations. Vlastní texty jsou v ARB pro češtinu, angličtinu a slovenštinu. Generované Dart soubory převádějí klíče na gettery nebo metody s parametry; plurály vybírá knihovna intl podle localeName.

Překladové dávky v tool/l10n_batches jsou pracovní vstupy konkrétních změn, nikoli součást běhového přepínání jazyka. U8 přidává postup jídla, U9 upozornění na expiraci, U10 úpravu nabídky a U9F1 upřesňuje informace o názvech odesílaných z katalogu. Současný u8AiIntro vychází z U9F1, nikoli ze starší věty v dávce U8.

Důležitý důsledek pro údržbu: současný l10n_add.py odmítá duplicitní klíč v načítaných dávkách a již existující klíč s odlišným textem. Není to obecný přepisovač všech historických dávek. Hromadné opakování starého U8 spolu s U9F1 proto není postup, jak obnovit současný ARB. Při úpravě existujícího textu respektujte aktuální zdroj ARB a pravidla nástroje, potom ověřte generovaný výstup. Dokumentační běh generování ani zápis do aplikace neprováděl.

Úplný vývojářský postup pro přidávání, kontrolu a vlastní generátor je v [příručce lokalizačních nástrojů](lokalizacni-nastroje.md). Rozlišuje kontrolní přepínače od následných postupných zápisů a popisuje omezení JSON, regexů a pluralového parseru.

## Parametry, jednotky a plurály

Parametr není jen místo pro libovolný text. count je int, například počet dní nebo skrytých dlaždic. name, carbs, time a reason jsou řetězce připravené volajícím. Překlad u8ReviewItemCarbs sám nepřepočítává sacharidy; k předanému formátovanému číslu připojí jednotku gramů. Časový text sám nevolí časové pásmo a chybová věta sama neklasifikuje skutečnou příčinu chyby.

Čeština a slovenština mají u počtu dní větve one/few/other, angličtina one/other. Ověřené příklady 0, 1, 2 a 5 používají skutečnou instalovanou intl. Výběr textu „dnes“ proti počtu dní však provádí [platnost přihlášení](../technika/platnost-prihlaseni-mobil.md); samotná pluralizační metoda zná pouze svůj parametr.

Texty tvrdící, že se nepřipojují glykémie a dávky, se vztahují k automaticky sestaveným datům požadavku. Nejsou filtrem obsahu, který uživatel sám napíše nebo vyfotí. Rozsah přesně vysvětluje [Jídlo s AI](../technika/jidlo-s-ai.md).

## Přehled současných klíčů U8 až U10

Tabulky zachycují české znění aktuálního ARB. Parametry v závorkách vyjadřují vstup textu; chování a dostupnost prvků vyplývají z navazujících návodů. U překladů s dlouhým plurálem je uveden popis větví, přesné tři jazykové výstupy jsou ověřené v pracovní evidenci.

### Jídlo a kontrola odhadu

[Postup a souvislosti](../uzivatel/jidlo-s-ai.md).

| Klíč | Vstupy | Současný český text |
|---|---|---|
| `u8FabAiMeal` | žádné | Jídlo s AI |
| `u8FabAiMealSub` | žádné | Popis nebo fotka |
| `u8FabManualMeal` | žádné | Jídlo bez katalogu |
| `u8FabManualMealSub` | žádné | Sacharidy ručně |
| `u8AiTitle` | žádné | 🤖 Jídlo s AI |
| `u8AiIntro` | žádné | Napište, co jíte (třeba „svíčková, 4 knedlíky“), nebo přiložte fotku talíře či etikety. ChatGPT odhadne sacharidy, vy je zkontrolujete a návrh dávky spočítá appka jako obvykle. ChatGPT dostane i názvy jídel z vašeho katalogu (jen názvy), aby našel shodu. |
| `u8EnterCarbsManually` | žádné | Zadat sacharidy ručně |
| `u8CatalogMatchTitle` | žádné | Máte v katalogu podobné jídlo |
| `u8CatalogMatchBody` | žádné | Použít ho? Uvidíte i historii dávek k tomuto jídlu. |
| `u8CatalogMatchUse` | name: String | Použít „{name}“ |
| `u8CatalogMatchAskAi` | žádné | Ne, zeptat se AI |
| `u8AiCatalogMatchTitle` | žádné | AI to poznala jako jídlo z vašeho katalogu |
| `u8AiCatalogMatchBody` | name: String | Je to „{name}“? Použít ho z katalogu (s historií dávek), nebo zkontrolovat odhad AI? |
| `u8AiCatalogMatchUse` | žádné | Použít z katalogu |
| `u8AiCatalogMatchReview` | žádné | Zkontrolovat odhad AI |
| `u8ReviewTitle` | žádné | 🤖 Odhad AI — zkontrolujte |
| `u8ReviewIntro` | žádné | Zkontrolujte položky a porce. Sacharidy se pro návrh dávky použijí, až je potvrdíte. |
| `u8ReviewTotalLabel` | žádné | Sacharidy celkem |
| `u8ReviewEstimate` | žádné | (odhad) |
| `u8ReviewEstimateNote` | žádné | Odhad z fotky nebo bez ověřeného zdroje — porovnejte ho s tím, co opravdu jíte. |
| `u8ReviewItemCarbs` | carbs: String | {carbs} g sacharidů |
| `u8ReviewItemCarbsUnknown` | žádné | sacharidy neznámé |
| `u8ReviewItemInvalid` | žádné | Položka od AI má neplatné hodnoty — do součtu se nepočítá. |
| `u8ReviewPortion` | žádné | Porce |
| `u8ReviewMealTime` | time: String | Čas jídla: {time} |
| `u8SaveToCatalog` | žádné | Uložit do katalogu na příště |
| `u8SaveToCatalogNote` | žádné | Příště jídlo najdete v katalogu i s historií dávek. |
| `u8CarbsAgree` | žádné | Sacharidy souhlasí → spočítat dávku |
| `u8ErrUnknownItems` | žádné | Některá zahrnutá položka nemá sacharidy — odškrtněte ji, nebo zadejte sacharidy ručně. |
| `u8ErrNoItems` | žádné | Není zahrnutá žádná položka. |
| `u8ErrCarbsRange` | žádné | Sacharidy musí být větší než 0 a nejvýše 500 g. |
| `u8ErrCarbsMissing` | žádné | Zadejte sacharidy v gramech. |
| `u8NoItemsFromAi` | žádné | AI nenavrhla žádnou použitelnou položku. Zkuste popis upřesnit, nebo zadejte sacharidy ručně. |
| `u8ManualTitle` | žádné | Jídlo bez katalogu |
| `u8ManualIntro` | žádné | Zadejte sacharidy sami — jako na papíře. Návrh dávky spočítá appka stejně jako u jídla z katalogu. |
| `u8ManualName` | žádné | Název (nepovinné) |
| `u8DefaultMealName` | time: String | Jídlo {time} |
| `u8ManualCarbs` | žádné | Sacharidy celkem (g) |
| `u8ManualPortion` | žádné | Porce (nepovinné) |
| `u8ManualSaveButton` | žádné | Uložit a spočítat dávku |
| `u8ManualSaveToCatalogNote` | žádné | Uloží se jako vaše jídlo: zadané sacharidy na tuto porci. |
| `u8ErrName` | žádné | Název musí mít 2–120 znaků, bez odkazů a bez znaků < >. |
| `u8CarbsAiConfirmed` | žádné | 🍽️ Sacharidy: odhad AI, potvrzeno vámi |
| `u8CatalogSaved` | žádné | Jídlo je uložené i v katalogu. |
| `u8CatalogExists` | žádné | V katalogu už je jídlo se stejným názvem — znovu se neukládá. Záznam jídla je uložený. |
| `u8CatalogRejected` | reason: String | Do katalogu se neuložilo: {reason} Záznam jídla je uložený. |
| `u8CatalogFailed` | žádné | Do katalogu se teď uložit nepodařilo (bez spojení se serverem). Záznam jídla je uložený. |
| `u8CatalogInvalid` | žádné | Do katalogu se neuložilo: hodnoty od AI neprošly kontrolou katalogu. Záznam jídla je uložený. |

### Platnost přihlášení

[Postup a souvislosti](../uzivatel/prihlaseni-platnost.md).

| Klíč | Vstupy | Současný český text |
|---|---|---|
| `u9ReloginTitle` | žádné | Znovu přihlásit k serveru |
| `u9LoginExpiresInDays` | count: int | Přihlášení k serveru vyprší za count den / dny / dní — přihlaste se prosím znovu. |
| `u9LoginExpiresToday` | žádné | Přihlášení k serveru vyprší dnes — přihlaste se prosím znovu |
| `u9LoginExpiresButton` | žádné | Přihlásit se |

### Úprava nabídky plus

[Postup a souvislosti](../uzivatel/nabidka-akci.md).

| Klíč | Vstupy | Současný český text |
|---|---|---|
| `u10FabTip` | žádné | Tip: podržením dlaždice můžete změnit pořadí nebo dlaždice skrýt. |
| `u10FabEdit` | žádné | Upravit |
| `u10FabEditHint` | žádné | Upravit pořadí a skrytí dlaždic |
| `u10FabEditTitle` | žádné | Úprava nabídky |
| `u10FabEditPrompt` | žádné | Přetáhněte dlaždici na jiné místo nebo použijte šipky. Oko dlaždici skryje nebo zobrazí. |
| `u10FabDone` | žádné | Hotovo |
| `u10FabReset` | žádné | Obnovit výchozí |
| `u10FabHiddenLabel` | žádné | Skryto |
| `u10FabCannotHide` | žádné | Nelze skrýt |
| `u10FabHypoLocked` | žádné | Rychlou pomoc při hypo nelze skrýt, musí být vždy po ruce. Přesunout ji můžete. |
| `u10FabHide` | name: String | Skrýt dlaždici {name} |
| `u10FabShow` | name: String | Zobrazit dlaždici {name} |
| `u10FabMoveUp` | name: String | Posunout výš: {name} |
| `u10FabMoveDown` | name: String | Posunout níž: {name} |
| `u10FabDrag` | name: String | Přesunout dlaždici {name} |
| `u10FabHiddenFooter` | count: int | Skryté dlaždice: {count} · Upravit |

### Vysvětlení asistenta

[Postup a souvislosti](../uzivatel/asistent-katalogu.md).

| Klíč | Vstupy | Současný český text |
|---|---|---|
| `u5SettingsExplain` | žádné | Asistent pomáhá jen s vyhledáním a odhadem makroživin potravin pro váš katalog jídel. Požadavky čerpají z vašeho předplatného ChatGPT Plus nebo Pro, GlucoBite za to nic neúčtuje. Do ChatGPT se posílá jen text, který napíšete, a fotka, kterou sami přiložíte (jen jídlo nebo obal); u „Jídla s AI“ navíc názvy jídel z vašeho katalogu (jen názvy), aby AI poznala, co už máte — nikdy glykémie, dávky ani sacharidy z katalogu. Nic se neuloží bez vašeho potvrzení. *Poznámka dokumentace: text neuvádí, že v pokračujícím rozhovoru jde s dotazem i předchozí rozhovor ([známý problém V16](../zmeny/zname-problemy.md#poučení-o-asistentovi-ai-nezmiňuje-odesílání-předchozího-rozhovoru)).* |
| `u5WelcomeBody` | žádné | Každý dotaz na asistenta čerpá z limitu vašeho předplatného ChatGPT (Plus nebo Pro). Využití můžete sledovat a spravovat v ChatGPT → Nastavení → Využití. Do ChatGPT se posílá jen text, který napíšete, a fotka, kterou sami přiložíte (jen jídlo nebo obal); u „Jídla s AI“ navíc názvy jídel z vašeho katalogu (jen názvy), aby AI poznala, co už máte — nikdy glykémie, dávky ani sacharidy z katalogu. Hodnoty od AI jsou odhad — před uložením do katalogu je zkontrolujete. *Poznámka dokumentace: text neuvádí, že v pokračujícím rozhovoru jde s dotazem i předchozí rozhovor ([známý problém V16](../zmeny/zname-problemy.md#poučení-o-asistentovi-ai-nezmiňuje-odesílání-předchozího-rozhovoru)).* |

## Ověření a meze

Celé porovnání ARB proti předchozímu přezkoumanému snímku našlo ve všech třech jazycích stejných 70 dotčených textových klíčů: 68 nových a dvě změny existujících vysvětlení asistenta. Aktuální text a metadata parametrů odpovídají poslední doložené verzi dávky. Původní generované gettery a metody těchto klíčů prošly 219 kontrolami výstupů včetně pluralizačních větví. Dalších 11 kontrol zahrnuje shodu dat, deklarací a původní AppBuildInfo s oběma hodnotami debug příznaku.

Generované soubory jsou evidované skupinově s původem v ARB a konfiguraci generátoru. Tato kontrola nezkouší všechny starší překlady aplikace, jazykovou vhodnost u rodilých mluvčích, čitelnost na obrazovce, pořadí focusu nebo čtečku obrazovky. Neproběhl Flutter build, gen-l10n ani instalace APK. Vlastní obrazovkové metody a pravidla mají samostatné významové karty. Test `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart` (od `9e87a7f90`, 13. 11. 2026; texty, které hlídá, mají vydaná APK od 1.46.1+61) čte ARB všech tří jazyků jako JSON. U deseti klíčů s konkrétní obrazovkou požaduje cestu Menu → Inzulínová pera, Pacientský profil, Zásoby nebo Čím léčím hypoglykémii. U pěti obecných rad požaduje text s Menu a bez Nastavení, Nastaveniach nebo Settings. Žádná hodnota ARB nesmí obsahovat cestu z Nastavení na profil, zásoby, katalog léčby hypoglykémie, pera nebo senzor. České texty, které do Nastavení patří (Souhlasy a soukromí dat, Moje data a účet, jazyk), musí zůstat. Test zde nebyl spuštěn (NEPROVEDENO). Od 13. 11. 2026 má deset identit a karty v oddílu [Karty testu cest Menu](#karty-testu-cest-menu) na konci stránky; položku v manifestu souborů zatím nemá (FIND-D3-2503).

## Současné konstanty identity

AppBuildInfo a `version:` v pubspec.yaml na HEAD `d11b6634b` obsahují **1.46.0+60** (čísla zavedl commit `2aef011b2`, 11. 11. 2026). `fullVersion` spojí jádro a build; `display` připojí `-dev` právě při `kDebugMode`. Z výrazů vyplývá 1.46.0+60, případně 1.46.0+60-dev. Changelog APK vede 1.46.0+60 jako postavené 11. 11. 2026 ve 22:46 a podle hlášení majitele nainstalované 12. 11. 2026 dopoledne; 1.45.0+59 bylo postavené, ale nenainstalované. Pozdější změny mobilu, například RUN10 (`e430febf5`, 13. 11. 2026), v tomto sestavení nejsou. Od `6acc34818` (16. 11. 2026) nese zdroj 1.46.1+61 (vydané APK z revize `e0aa438f1`) a od `43f1128c8` (17. 11. 2026) 1.46.2+62 (APK z revize `7b0b6e029`, u majitele nainstalované 17. 11. 2026); obě obsahují RUN10. Commit `0b98be502` (17. 11. 2026) pak zvedl číslo ve zdroji na 1.47.0+63; APK 1.47.0+63 je podle evidence sestavení postavené 17. 11. 2026 ve 22:44 z revize `527494428`, u majitele zatím nainstalované není. Jde o projektovou evidenci, ne o zde provedené čtení telefonu nebo binárky; zdroje a omezení uvádí [doklad vydání](../zmeny/vydani.md). Starší stav 1.42.0+56 a rozdíl větve run5 vysvětluje [historický oddíl dokladu](../zmeny/vydani.md#run5-nenasazeno). Dřívější datovaná ověření zůstávají zachovaná; v této kontrole nebyl spuštěn Dart, Flutter, test ani build.

Synchronní hodnotu čtou Nastavení, patička menu, Debug, diagnostika a hlášení pádu. DeviceContext naproti tomu nejprve zkusí PackageInfo: AppBuildInfo je jeho náhrada při prázdné verzi nebo výjimce. Podrobnosti rozlišuje [reference AppBuildInfo](../reference/mobile/identita-sestaveni.md).

Předchozí sestavení 1.37.0+51 až 1.40.0+54 vede chronologicky [evidence vydání](../zmeny/vydani.md) i s rozsahem jejich dokladů. Nejde o zde provedené čtení telefonu nebo binárky.

## Karty testu cest Menu

Test `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart` (RUN10 bod 4, `9e87a7f90`, 13. 11. 2026) hlídá, že texty průvodce vedou na obrazovky v Menu a ne přes Nastavení. Texty od `9e87a7f90` tomu odpovídají a mají je vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty s cestou přes Nastavení (např. „Nastavení → Profil“). Test má deset jednotek: čtyři deklarace nejvyšší úrovně, `main`, jednu skupinu a čtyři registrace testů; první tři jsou ve smyčce přes jazyky, takže při běhu vznikne deset testů. Dokumentace test jen přečetla, nespustila (NEPROVEDENO).

<a id="symbol-203f472813cbf359"></a>
### `_arb`

**ID:** `SYMBOL-203f472813cbf359` · **Druh:** function · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:18–20`

```dart
Map<String, dynamic> _arb(String jazyk)
```

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Načte ARB soubor jazyka jako mapu.

**Vstupy:** jazyk (cs, en, sk).

**Výstup:** `Map<String, dynamic>`.

**Postup:** `jsonDecode(File('lib/l10n/app_<jazyk>.arb').readAsStringSync())`.

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Všechny čtyři testy skupiny.

**Čas a souběh:** Synchronní.

<a id="symbol-cbca85ddbdeacf66"></a>
### `_ocekavane`

**ID:** `SYMBOL-cbca85ddbdeacf66` · **Druh:** constant · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:23–61`

```dart
const _ocekavane = <String, List<String>>{
```

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Deset klíčů ARB s konkrétní obrazovkou a cestou, kterou musí text obsahovat v cs, en a sk.

**Vstupy:** Žádné.

**Výstup:** `Map<String, List<String>>` (klíč → tři cesty).

**Postup:** Pera (wizardV2PenHow, u12WizardNextNoPen): Menu → Inzulínová pera; profil (wizardV2ProfileHow, wizardV2ProfileOptional, wizardV2ProfileIcrNoValue, wizardV2ProfileIsfNoValue, wizardV2ApptHow): Menu → Pacientský profil; zásoby (wizardV2SuppliesHow): Menu → Zásoby; léčba hypoglykémie (wizardV2RescueOptional, wizardV2RescueUnavailable): Menu → Čím léčím hypoglykémii; v en a sk odpovídající překlady.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.@test:1.

**Čas a souběh:** Konstanta kompilace.

<a id="symbol-28563170a77ba7c7"></a>
### `_obecneVMenu`

**ID:** `SYMBOL-28563170a77ba7c7` · **Druh:** constant · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:66–72`

```dart
const _obecneVMenu = [
```

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Pět klíčů s obecnou radou „doladíte později“, které musí odkazovat na Menu.

**Vstupy:** Žádné.

**Výstup:** `List<String>`.

**Postup:** wizardV2WelcomeIntro, wizardV2SummaryHow, wizardV2SummaryWarnHint, wizardV2FinishEarlyHint, wizardV2Next4.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.@test:2.

**Čas a souběh:** Konstanta kompilace.

<a id="symbol-e0018115358c6e11"></a>
### `_spatneCesty`

**ID:** `SYMBOL-e0018115358c6e11` · **Druh:** top_level_variable · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:75–79`

```dart
final _spatneCesty = RegExp(
```

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Regulární výraz neexistujících cest z Nastavení na obrazovky, které jsou v Menu.

**Vstupy:** Žádné.

**Výstup:** RegExp.

**Postup:** (Nastavení|Nastaveniach|Settings) → a za tím Profil/Profile, Zásoby/Supplies, Čím léčím/Čím liečim/How I treat, Inzulínov, Insulin pen nebo Insulin Pen, Senzor nebo Sensor.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.@test:3.

**Čas a souběh:** Inicializace při prvním použití.

<a id="symbol-3285ad208042f5b6"></a>
### `main`

**ID:** `SYMBOL-3285ad208042f5b6` · **Druh:** function · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:81–138`

```dart
void main()
```

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Registruje jednu skupinu testů cest v textech průvodce.

**Vstupy:** Žádné.

**Výstup:** Registrace skupiny.

**Postup:** Lokální seznam jazyků cs, en, sk a group(...).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** flutter_test runner.

**Čas a souběh:** Synchronní.

<a id="symbol-c5a08dad21f1da86"></a>
### `main.@group:1`

**ID:** `SYMBOL-c5a08dad21f1da86` · **Druh:** callback · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:84–137`

```dart
()
```

**Název testu:** `Cesty v textech průvodce vedou do Menu (2026-11-13)`

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Skupina „Cesty v textech průvodce vedou do Menu (2026-11-13)“.

**Vstupy:** Seznam jazyků.

**Výstup:** Registrace testů.

**Postup:** Ve smyčce přes tři jazyky zaregistruje tři testy (ve zdroji 1–3, při běhu každý třikrát s předponou jazyka) a nakonec jeden test jen pro češtinu.

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:1 v main.

**Čas a souběh:** Synchronní.

<a id="symbol-31182f6d1d593f3f"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-31182f6d1d593f3f` · **Druh:** callback · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:87–96`

```dart
()
```

**Název testu:** `$jazyk: konkrétní obrazovky = Menu → …`

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Konkrétní obrazovky v textech vedou přes Menu.

**Vstupy:** Žádné parametry; ARB přes _arb.

**Výstup:** Výsledek expect.

**Postup:** Pro jazyk i a každý klíč z _ocekavane musí hodnota ARB obsahovat i-tou cestu. Ve zdroji je jedna registrace uvnitř smyčky; při běhu vzniknou tři testy (cs, en, sk).

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace v main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-21ea5c93f8097946"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-21ea5c93f8097946` · **Druh:** callback · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:98–109`

```dart
()
```

**Název testu:** `$jazyk: obecné „doladíte později" = v Menu`

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Obecné rady „doladíte později“ zmiňují Menu, ne Nastavení.

**Vstupy:** Žádné parametry; ARB přes _arb.

**Výstup:** Výsledek expect.

**Postup:** Každý klíč z _obecneVMenu musí obsahovat Menu a nesmí obsahovat Nastavení, Nastaveniach ani Settings. Ve zdroji je jedna registrace uvnitř smyčky; při běhu vzniknou tři testy (cs, en, sk).

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace v main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-49dddc4cfbe68880"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-49dddc4cfbe68880` · **Druh:** callback · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:111–122`

```dart
()
```

**Název testu:** `$jazyk: žádná neexistující cesta „Nastavení → Profil/Zásoby/…"`

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Žádný text ARB neobsahuje neexistující cestu přes Nastavení.

**Vstupy:** Žádné parametry; ARB přes _arb.

**Výstup:** Výsledek expect.

**Postup:** Projde všechny klíče kromě metadat @…; řetězcové hodnoty, které vyhovují _spatneCesty, sbírá do seznamu; seznam musí být prázdný. Ve zdroji je jedna registrace uvnitř smyčky; při běhu vzniknou tři testy (cs, en, sk).

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace v main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-1207dfee715b059a"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-1207dfee715b059a` · **Druh:** callback · **Zdroj:** `mobile/test/l10n/cesty_menu_misto_nastaveni_2026_11_13_test.dart:125–136`

```dart
()
```

**Název testu:** `co v Nastavení opravdu je, zůstává (Souhlasy, Moje data)`

**Platnost:** Testový kód repozitáře od `9e87a7f90` (13. 11. 2026); testy nejsou součástí APK. Texty, které hlídá, jsou od téhož commitu v repozitáři i ve vydaných APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) má ještě starší texty průvodce s cestou přes Nastavení.

**Účel:** Cesty do Nastavení, které existují, zůstávají (jen čeština).

**Vstupy:** Žádné parametry; ARB přes _arb.

**Výstup:** Výsledek expect.

**Postup:** t1aCgmConsentWithout obsahuje Nastavení → Souhlasy a soukromí dat, privacyPolicyText Nastavení → Moje data a účet a wizardV2LanguageHow v Nastavení.

**Vedlejší účinky:** Jen čtení souborů ARB.

**Chyby a meze:** Čte ARB jako JSON relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace v main.@group:1.

**Čas a souběh:** Synchronní.
