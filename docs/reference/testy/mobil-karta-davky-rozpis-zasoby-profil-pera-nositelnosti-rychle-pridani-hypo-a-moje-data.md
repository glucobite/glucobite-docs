# Testy mobilu: karta dávky a rozpis, zásoby a LibreLinkUp, profil a pera, nositelnosti, rychlé přidání, léčba hypoglykémie a moje data

**Vlastník oblasti:** vývoj / testy mobilních obrazovek: karta návrhu dávky (nový základ z historie, pojistky před stropem aktivního inzulinu, upozornění 40 %, sbalitelný rozpis), klíč idempotence zásob a formulář LibreLinkUp, vstupy profilu, průvodce, per a náplní, průvodce nositelností a zdroje dat, rychlé přidání jídla, záznam léčby hypoglykémie a stránka Moje data.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `pa_p5_zasoby_llu_2026_09_28_test.dart` a `pruvodce_wearables_2026_09_2x_test.dart` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/novy_zaklad_historie_b3_2026_10_02_test.dart` | `8ed100dc5336bc86f81c62514b5dd1723ca0e3dbe7dc00ffb73b84f540789c5d` | 66 |
| `mobile/test/presentation/opr1_g2_tdd40_2026_10_02_test.dart` | `791eb30e750a4e2ae194008959632789a504fee34a08806f6723c2813a2527e7` | 401 |
| `mobile/test/presentation/pa_p5_zasoby_llu_2026_09_28_test.dart` | `d75981d536855467d95d0e2b5a08d62e68fd9f62806f76813b16c213cd9fd2ef` | 253 |
| `mobile/test/presentation/profil_pera_vstupy_2026_09_25_test.dart` | `2b39fedeaffffdac78f5f7b51b35b6bb125cdf676b9404af1e54b0af587271c6` | 1214 |
| `mobile/test/presentation/pruvodce_wearables_2026_09_2x_test.dart` | `7b1899e67b031d9500378274945542ff4fda8bfbfe7d3cbe9e94fef74bd2b938` | 592 |
| `mobile/test/presentation/quick_add_cubit_test.dart` | `bde0c3263811bfd8ae5c5e31fdf35dafdff3d7c7ca59526e304a3fbccccf7d27` | 228 |
| `mobile/test/presentation/rescue_dialog_test.dart` | `9a6bf6119db92d05f317eab735e63d3cc2d08dc6fbc74b6ff4b034f029ddb09e` | 331 |
| `mobile/test/presentation/rozpis_vypoctu_u6_7_2026_10_13_test.dart` | `374138c05da59f5e29b6b219b4b6f2ff94c7aeea2f5fdd3d9dd63868de6eadc6` | 461 |
| `mobile/test/presentation/settings/my_data_page_test.dart` | `e97b2d6374ff773e93586933ad9e006fac045b63052bbf29bbf758545e4248bc` | 306 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Karta návrhu](../mobile/karta-navrhu.md) · [Kontrakt kalkulačky](../mobile/kalkulacka-mobilni-kontrakt.md) · [Řízení kalkulačky](../mobile/kalkulacka-rizeni.md) · [Rozpis dávky](../mobile/rozpis-davky.md) · [Tok zásob](../mobile/zasoby-tok.md) · [Senzor Libre](../mobile/libre-senzor-stranka.md) · [Profil](../mobile/profil-klient-a-stav.md) · [Průvodce](../mobile/pruvodce-sdileny-cubit.md) · [Stránka per](../mobile/inzulinova-pera-stranka.md) · [Náplň a jehla](../mobile/napln-a-jehla-jadro.md) · [Nositelnosti v průvodci](../mobile/pruvodce-nositelnosti.md) · [Rychlé přidání](../mobile/rychle-pridani.md) · [Dialog léčby hypo](../mobile/dialog-lecby-hypo.md) · [Klient Moje data](../mobile/moje-data-klient.md)

Devět mobilních testových modulů hlídá kartu návrhu dávky (zkušební nový základ z historie, řádky pojistek před stropem aktivního inzulinu, upozornění na 40 % denní dávky u vedlejší záložky a sbalitelný rozpis výpočtu), klíč idempotence zásob a formulář LibreLinkUp, vstupy profilu, průvodce, per a náplní, průvodce nositelností a zdroje dat, rychlé přidání jídla, záznam léčby hypoglykémie a stránku Moje data. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které opouštějí telefon nebo v něm zůstávají

Žádný z testů nedokládá ochranu soukromí obecně. S přihlašovacími údaji a údaji účtu souvisí jen několik konkrétních asercí nad atrapami a falešnými servery:

- [Modul 4, případ 4.11](#symbol-7ba0270f111cc381): e-mail a heslo LibreLinkUp se do nastavení uloží až po výběru sledovaného člověka; případy 4.12 a 4.13 totéž po zrušení výběru a bez dialogu (neuloží se nic).
- [Modul 5, případ 5.22](#symbol-0e6fb53f628bf62f): zamaskovaný e-mail LibreLinkUp neobsahuje celou adresu ani její část před zavináčem; případy 5.23 a 5.24 ověřují, že se adresa ani text bez zavináče při neúspěšném přihlášení neobjeví v historii logu služby.
- [Modul 9, případ 9.4](#symbol-97bdbcee1e956573): smazání účtu nejde odeslat bez opsaného kontrolního slova a hesla; případ 9.5 ověřuje, že se po smazání zavolá úklid místních dat a uživatel skončí na přihlášení.

Ostatní moduly (karta dávky, zásoby, profil, pera, rychlé přidání, léčba hypoglykémie) soukromí neověřují; patří sem jako testy mobilních obrazovek téže dávky. Úklid místních dat se dokládá jen voláním falešného repozitáře, ne obsahem telefonu. Syntetické e-maily a hesla z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je drží jen jako otisk SHA-256.

V souborech je 386 evidovaných identit: 99 terminálních test cases, 78 vlastních pomocných definic (atrapy a falešné třídy s konstruktory, metodami a getterem, funkce modulu a lokální funkce `main`, skupin a případů), 60 registračních kořenů (mobilní `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 149 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v jednotce mg/dL jen u převodu cíle v průvodci), dávky inzulinu, IOB a náplň pera v U, sacharidy v g, čas v ms, minutách, hodinách nebo dnech podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — text rozpisu na kartě návrhu, řádky pojistek a přiřazení k záložce (modul 2, případy 1–5; modul 8, případy 1–5).
- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — výběr čerstvé glykémie a vstupů kalkulačky při načtení návrhu (modul 2, případy 4–5; modul 8, případy 1–5).
- [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice) — informativní stáří poslední léčby hypoglykémie na kartě (modul 8, případy 1–5).
- [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) — řádek „Na pero“ a jeho přiřazení k zobrazené dávce (modul 8, případy 1–5).
- [CALC-SUPPLIES-UI-STATUS](../../technika/zasoby-stranka.md#calc-supplies-ui-status) — zobrazení zásob na stránce Zásob (modul 3, případ 5).
- [CALC-LIBRE-EMAIL-SHAPE](../../technika/libre-senzor-stranka.md#calc-libre-email-shape) — tvarová kontrola e-mailu LibreLinkUp (modul 3, případ 8).
- [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md) — převod cíle glykémie mezi mmol/l a mg/dL (modul 4, případy 8–10).
- [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md#calc-llu-patient-choice) — výběr sledovaného člověka v účtu LibreLinkUp (modul 4, případy 11–13).
- [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova) — přihlášení LibreLinkUp (pokusy a otisk účtu) (modul 4, případy 11–15; modul 5, případy 23–24).
- [CALC-CGM-LLU-GRAPH-ORCHESTRATION](../../technika/cgm-synchronizace-celek.md#llu-graph) — stažení grafu LibreLinkUp a identita ukládaného řádku (modul 4, případy 14–15).
- [CALC-LLU-MOBILE-WALLCLOCK](../../technika/libre-linkup-hodnota-a-cas.md#mobilni-cas) — čas měření Abbott jako absolutní okamžik (modul 4, případy 14–15).
- [CALC-PROFILE-DEMOGRAPHY-PROJECTION](../../technika/profil-mobil-demografie.md) — demografické volby formuláře profilu (modul 4, případ 3).
- [CALC-PEN-EDIT-COMMIT](../../technika/inzulinova-pera-stranka.md#calc-pen-edit-commit) — výsledek uložení pera a oddělené následky výměny náplně (modul 4, případy 19 a 21–22).
- [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state) — přechody neodečtených jednotek náplně (modul 4, případy 19–20).
- [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting) — účetní odečet náplně (modul 4, případy 19–20).
- [CALC-PEN-INVENTORY-DISPLAY](../../technika/inzulinova-pera-stranka.md#calc-pen-inventory-display) — zobrazení náplně v editoru pera (modul 4, případ 23).
- [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) — mapa skutečně změněných záměrů nositelností v průvodci (modul 5, případy 1–4).
- [CALC-WIZARD-WEARABLE-SAVE-ORDER](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) — serializace a pořadí ukládání záměrů v průvodci (modul 5, případy 4–5).
- [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md) — denní přehled z náramků: SpO₂ a popisek dne (modul 5, případy 8–12).
- [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation) — potvrzení připojení Oury (modul 5, případy 13–17).
- [CALC-OURA-TILE-STATE](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-tile-state) — stavy dlaždice Oury (modul 5, případ 17).
- [CALC-GARMIN-MOBILE-LAST-CONTACT](../../technika/garmin-parovani-mobil.md#last-contact) — popisek posledního kontaktu Garminu (modul 5, případ 20).
- [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection) — zápis a výběr jídelních událostí v DAO (modul 6, případy 3–5 a 9–10).
- [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input) — vstupní meze a čas záznamu léčby hypoglykémie (modul 7, případy 1–6 a 8).
- [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md) — gramy a původ gramáže léčby z katalogu (modul 7, případy 1–2 a 5–6).
- [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection) — výběr místních záznamů léčby (modul 7, případy 1–8).
- [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state) — výchozí položka a stav katalogu léčby (modul 7, případy 1–6 a 8).

Ostatní případy (nový základ z historie, klíč idempotence zásob, stav profilu, podtyp inzulinu pera, ruční zápis dávky, cache a slučování záměrů zdrojů, maskování e-mailu, stav rychlého přidání, volba rozpisu a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Případy 9.4–9.6 se týkají místního pravidla [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) (kontrolní slovo a heslo, které odemknou potvrzení smazání účtu); jeho záznam ve `vypocty-vyznam.json` je zatím kandidát čekající na deduplikaci a karta jeho ID neuvádí, proto jde jen o odkaz, ne o CALC vazbu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `novy_zaklad_historie_b3_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/novy_zaklad_historie_b3_2026_10_02_test.dart`

Modul hlídá zkušební („nanečisto“) nový základ dávky z historie, který server posílá v `breakdown.historie_novy_zaklad`. Případy 1.1 a 1.2 volají parser [`BreakdownInfo.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-345b01b751c72f09) (pole `historieNovyZaklad`) nad syntetickou mapou; případ 1.3 čte zdrojový soubor karty dávky `lib/presentation/widgets/meal_insight_card.dart` jako text, relativně k pracovnímu adresáři `mobile`. Doc komentář na ř. 7–17 je formálně připojený k `main`. Na ř. 10 uvádí, že karta nový základ ukáže jako šedý řádek; komentář na ř. 53–57 a případ 1.3 ale požadují opak (FIND-D3-2010). Věta „PŘED ZMĚNOU PADAJÍ“ na ř. 13–15 je historie.

### Dohledatelné test cases

<a id="symbol-9ad1f132622aa6af"></a>
#### 1.1 Parser odpovědi načte nový základ z historie a dávku k jídlu nemění

**ID:** `SYMBOL-9ad1f132622aa6af` · **Volání `test`:** ř. 20 · **Callback:** `20–40` · **Skupina:** [`main.@group:1`](#symbol-90826c8111c6fa9c) · **Původní název:** `breakdown načte historie_novy_zaklad_2026_10_02`

**Příprava:** `BreakdownInfo.fromJson` nad konstantní mapou s `meal_dose` 6.0 a vnořenou mapou `historie_novy_zaklad` (`zaklad_u` 5.0, `davka_jidlo_u` 7.5, `pocet` 5, `vyrazeno` 1, `bez_rozpadu` 2, `nanecisto` true).

**Požadovaný assert contract:** `historieNovyZaklad` není null a má `zakladU` = 5.0, `davkaJidloU` = 7.5, `pocet` = 5, `vyrazeno` = 1 a `bezRozpadu` = 2 (jednotky U podle názvů polí); `mealDose` zůstává 6.0.

**Meze:** Pole `nanecisto` případ po načtení nekontroluje. Zobrazení na kartě ani výpočet dávky se nezkouší; jde jen o čtení mapy. Vazba: čtení pole `historie_novy_zaklad` nemá vlastní CALC kartu; přijatá karta [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) pokrývá texty ISF, stropů, korekční rovnice a řádku pera, které případ nevolá.

<a id="symbol-4891a92ecb950ff3"></a>
#### 1.2 Starý server bez pole nebo s polem null dá prázdný nový základ bez chyby

**ID:** `SYMBOL-4891a92ecb950ff3` · **Volání `test`:** ř. 42 · **Callback:** `42–51` · **Skupina:** [`main.@group:1`](#symbol-90826c8111c6fa9c) · **Původní název:** `starý server bez pole ⇒ null, žádná chyba_2026_10_02`

**Příprava:** `BreakdownInfo.fromJson` jednou nad mapou jen s `meal_dose` 6.0, podruhé nad mapou s `historie_novy_zaklad` = null.

**Požadovaný assert contract:** V každém z výsledků je `historieNovyZaklad` null a parser nevyhodí výjimku.

**Meze:** Pole jiného typu (například seznam místo mapy) případ nezkouší. Vazba: čtení pole `historie_novy_zaklad` nemá vlastní CALC kartu; přijatá karta [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) pokrývá texty ISF, stropů, korekční rovnice a řádku pera, které případ nevolá.

<a id="symbol-e12301285a5c4144"></a>
#### 1.3 Zdroj karty dávky nemá šedý zkušební řádek nového základu

**ID:** `SYMBOL-e12301285a5c4144` · **Volání `test`:** ř. 58 · **Callback:** `58–64` · **Skupina:** [`main.@group:1`](#symbol-90826c8111c6fa9c) · **Původní název:** `karta dávky šedý řádek nanečisto neukazuje_2026_10_03`

**Příprava:** Načte `lib/presentation/widgets/meal_insight_card.dart` jako text (relativně k `mobile`).

**Požadovaný assert contract:** Text neobsahuje klíč `bolus_historie_novy_zaklad`, volání `textNovyZaklad(` ani úvod textu `'Zkušebně — nový výpočet`.

**Meze:** Jde o textovou kontrolu zdrojového souboru, ne o vykreslení karty; jiný tvar stejného řádku by textová kontrola nezachytila. Komentář ř. 53–57 popisuje nahrazení dřívějších testů; doc komentář `main` na ř. 10 tvrdí opak (viz FIND-D3-2010). Vazba: případ kód karty nevolá, jen prohledává text zdrojového souboru; karta [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) se proto neuplatní.

### Vlastní pomocné definice a registrace

<a id="symbol-5c9b7f7e39d7dc70"></a>
#### `main`

**ID:** `SYMBOL-5c9b7f7e39d7dc70` · **Umístění:** `7–66` · **Role:** registrační kořen

Doc komentář na ř. 7–17, deklarace na ř. 18: registrační kořen bez vlastní přípravy. Doc komentář na ř. 10 tvrdí, že karta nový základ ukáže jako šedý řádek; případ 1.3 požaduje, aby zdroj karty takový řádek neobsahoval, a komentář na ř. 53–57 to vysvětluje schováním řádku. Platí kód (FIND-D3-2010). Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-90826c8111c6fa9c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-90826c8111c6fa9c` · **Volání:** ř. 19 · **Umístění:** `19–65` · **Role:** registrační kořen

Skupina `B3 nový základ nanečisto` registruje 3 případy (č. 1.1, 1.2, 1.3).

## Modul 2: `opr1_g2_tdd40_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/opr1_g2_tdd40_2026_10_02_test.dart`

Modul ověřuje texty karty návrhu dávky [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) pro body 5 a 7 opravy OPR-1: řádky pojistek před stropem aktivního inzulinu (G2) bez čísel „(X → Y U)“ a upozornění na 40 % denní dávky u vedlejší záložky. Skupiny 1 a 2 volají čisté statické funkce [`MealInsightCard.predStropemAktivnihoInzulinu`](../mobile/karta-navrhu.md#symbol-4856dd49049a3006), [`MealInsightCard.textPojistkyRadek`](../mobile/karta-navrhu.md#symbol-a98ef55271081088) a [`MealInsightCard.upozorneniTdd40Zalozky`](../mobile/karta-navrhu.md#symbol-213cf26863eab20a) nad konstantami `DoseLimitEvent` (`_g4`, `_g1`, `_g2`) a nad odpovědí z parseru [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e). Skupina 3 kreslí kartu nad paměťovou databází Drift, atrapou API kalkulačky a kubitem; výpočet návrhu spouští [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5). Texty serveru jsou v testu konstanty (`_textStrop1`, `_textOdkryti3`, `_textDoseLimitedG4G2`, `_textTdd40Gramy`); komentář ř. 36 je odvozuje z `backend/locales/cs.py` (nečteno). Hlavička ř. 13–16 („DNES SPADNE → PO OPRAVĚ PROJDE“) a poznámky „Dnes:“ u případů jsou historie. Glykémie je v mmol/l, dávky v U.

### Dohledatelné test cases

<a id="symbol-ecf889d259065301"></a>
#### 2.1 Pojistka G4 nebo G1 před G2 je „před stropem“, samotný G2 ani řetěz bez G2 ne

**ID:** `SYMBOL-ecf889d259065301` · **Volání `test`:** ř. 185 · **Callback:** `185–203` · **Skupina:** [`main.@group:1`](#symbol-08821d9357980982) · **Původní název:** `predStropemAktivnihoInzulinu: G4 / G1 před G2 ano, jinak ne`

**Příprava:** `MealInsightCard.predStropemAktivnihoInzulinu` nad seznamy `[_g4, _g2]`, `[_g1, _g2]` a `[_g4]` s indexem 0 a nad `[_g4, _g2]` s indexem 1.

**Požadovaný assert contract:** Pro `[_g4, _g2]` i `[_g1, _g2]` na indexu 0 vrací true; pro `[_g4, _g2]` na indexu 1 (samotný G2) a pro `[_g4]` na indexu 0 vrací false.

**Meze:** Řetěz s více pojistkami před G2 ani G2 na začátku seznamu se nezkouší. Funkci karta [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) výslovně nejmenuje (jmenuje `_equationLine`, `_guardrailStepsFor`, `aktivniZalozka` a `radekNaPero`); karta ale výslovně popisuje pravidlo, které funkce provádí: číslo původní → konečné se u pojistky ukáže, jen pokud se nemá skrýt před G2, a před odkrytím G2 se u předchozích kroků oba konce schovají (části „Zásahy a odstranění duplicit“ a „Sbalení a přesný rozpis“). Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-41d724bf2607a9c1"></a>
#### 2.2 Řádek pojistky s G2 skryje čísla, bez skrytí končí „(3.0 → 2.4 U)“

**ID:** `SYMBOL-41d724bf2607a9c1` · **Volání `test`:** ř. 205 · **Callback:** `205–220` · **Skupina:** [`main.@group:1`](#symbol-08821d9357980982) · **Původní název:** `textPojistkyRadek: s G2 bez „(X → Y U)", bez G2 beze změny`

**Příprava:** `MealInsightCard.textPojistkyRadek` pro `_g4` (snížení 3.0 → 2.4 U při nízké glykémii) se `skrytCisla: true` a bez něj a pro `_g1` (strop G1) se `skrytCisla: true`.

**Požadovaný assert contract:** Skrytý text `_g4` neobsahuje `3.0` ani `2.4` a obsahuje `20 %`; neskrytý text `_g4` končí `(3.0 → 2.4 U)`; skrytý text `_g1` neobsahuje `30.0`.

**Meze:** Přesné znění důvodu se kontroluje jen přítomností `20 %`. Jazyk volání je výchozí (bez parametru `jazyk`). Komentář ř. 206–207 („Dnes:“) je historie. Funkci karta [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) výslovně nejmenuje (jmenuje `_equationLine`, `_guardrailStepsFor`, `aktivniZalozka` a `radekNaPero`); karta ale výslovně popisuje pravidlo, které funkce provádí: číslo původní → konečné se u pojistky ukáže, jen pokud se nemá skrýt před G2, a před odkrytím G2 se u předchozích kroků oba konce schovají (části „Zásahy a odstranění duplicit“ a „Sbalení a přesný rozpis“). Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-94113c83d13cde30"></a>
#### 2.3 Upozornění na 40 % denní dávky patří jen vedlejší záložce, která pole nese

**ID:** `SYMBOL-94113c83d13cde30` · **Volání `test`:** ř. 224 · **Callback:** `224–237` · **Skupina:** [`main.@group:2`](#symbol-a49d7c697774a1da) · **Původní název:** `upozorneniTdd40Zalozky: jen vedlejší záložka s polem`

**Příprava:** Odpověď z [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) nad [`_jsonHistorieAGramy`](#symbol-bd5343add689180f) (hlavní záložka „Z historie“ 8 U, vedlejší „Z gramů“ 25 U s polem `tdd40_warning`) a jednou bez pole (`sUpozornenim: false`).

**Požadovaný assert contract:** `MealInsightCard.upozorneniTdd40Zalozky(s, 'icr')` vrací přesně `_textTdd40Gramy`; pro hlavní záložku `'midi'` vrací null; bez pole vrací pro `'icr'` null.

**Meze:** Upozornění u vedlejší záložky „Z historie“ (pole v `midi_suggestion`) případ nezkouší. Komentář ř. 230 vysvětluje null u hlavní záložky boxem `dose_limited` nahoře; ten tu nevzniká. Funkci karta [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) výslovně nejmenuje (jmenuje `_equationLine`, `_guardrailStepsFor`, `aktivniZalozka` a `radekNaPero`); karta ale výslovně popisuje pravidlo, které funkce provádí: u vedlejší větve se samostatně převezme neprázdné `tdd40_warning` a karta jeho hodnotu znovu nepočítá (část „Zásahy a odstranění duplicit“). Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-8ad0402e42451a13"></a>
#### 2.4 Karta při stropu G2 neukáže čísla pojistky G4, dokud uživatel neklepne; rovnice zůstane

**ID:** `SYMBOL-8ad0402e42451a13` · **Volání `testWidgets`:** ř. 340 · **Callback:** `343–368` · **Zmrazený rozsah (historie):** `343–366` · **Skupina:** [`main.@group:3`](#symbol-3fc8de8ad8d8d402) · **Původní název:** `⭐ bod 5: CGM 4,3, výpočet 3,0, IOB 7, TDD 20 ⇒ 1,0 U; „2.4" ani „3.0" nikde, dokud uživatel neklepne; rovnice beze změny`

**Příprava:** Atrapa API vrátí odpověď z [`_jsonG4G2`](#symbol-e786bf3861cadd90) (G4 3,0 → 2,4 U a G2 → 1,0 U, IOB 7,0 U, strop 8,0 U); kartu nakreslí [`main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896) se sacharidy 100 g.

**Požadovaný assert contract:** Upravená dávka kubitu je 1.0. Na kartě není žádný text s `2.4`, `3.0`, `2,4` ani `3,0`; řádek „Glykémie pod 4,5 mmol/L → dávka ×0,8, tedy o 20 % méně“ je vidět právě jednou; rovnice `= 10,0 -7,0 -0,6 -1,4 = 1,0 U` je vidět právě jednou. Po klepnutí na klíč `bolus_iob_strop_ukazat` je vidět `(3,0 → 2,4 U)` a dávka zůstává 1.0.

**Meze:** Ověřuje se jen čeština (`Locale('cs')`) a jeden řetěz G4 + G2. Rozpis je rozbalený volbou ze `setUp`. Server se nevolá, odpověď je atrapa; nedávnou léčbu hypoglykémie modul nepřipravuje (`RescueEventDao` není v GetIt registrovaný), takže zjištění stáří poslední léčby skončí hned prázdným výsledkem a karta stáří poslední léčby se neuplatní. Komentář ř. 348 („Dnes:“) je historie. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-c2b6408b6dc4ad2d"></a>
#### 2.5 Po přepnutí na záložku „Z gramů“ se ukáže oranžový box 40 % a dávka 25 U; zpět na „Z historie“ box zmizí

**ID:** `SYMBOL-c2b6408b6dc4ad2d` · **Volání `testWidgets`:** ř. 370 · **Callback:** `373–399` · **Zmrazený rozsah (historie):** `371–397` · **Skupina:** [`main.@group:3`](#symbol-3fc8de8ad8d8d402) · **Původní název:** `⭐ bod 7: TDD 40, hlavní „Z historie" 8 U, „Z gramů" 250 g / ICR 10 = 25 U ⇒ po přepnutí oranžový box 40 % (16.0 U); dávka 25 U`

**Příprava:** Atrapa API vrátí odpověď z [`_jsonHistorieAGramy`](#symbol-bd5343add689180f) (hlavní „Z historie“ 8 U, vedlejší „Z gramů“ 25 U s upozorněním); kartu nakreslí [`main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896) se sacharidy 250 g.

**Požadovaný assert contract:** Na začátku je dávka 8.0 a box s klíčem `bolus_zalozka_tdd40` chybí. Po klepnutí na `bolus_zalozka_gramy` je dávka 25.0, box `bolus_zalozka_tdd40` je vidět, text `_textTdd40Gramy` je vidět a nadpis „Velká dávka — zkontrolujte zadání“ je vidět. Po klepnutí na `bolus_zalozka_historie` box zmizí a dávka je 8.0.

**Meze:** Barva boxu („oranžový“ v názvu) se nekontroluje. Odpověď je atrapa a hodnota TDD 40 z názvu je jen v textu upozornění. Komentář ř. 385 („Dnes:“) je historie. Nedávnou léčbu hypoglykémie modul nepřipravuje (`RescueEventDao` není v GetIt registrovaný), proto se karta stáří poslední léčby neuplatní. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-4e07a5ec30551560"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-4e07a5ec30551560` · **Umístění:** `34` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z balíku mocktail bez vlastních metod; chování nastavuje `setUp` skupiny „OPR-1 karta“. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-3fc8de8ad8d8d402), [`main.@group:3.@setUp:1`](#symbol-4c51e861b6fed5e3).

<a id="symbol-e786bf3861cadd90"></a>
#### `_jsonG4G2`

**ID:** `SYMBOL-e786bf3861cadd90` · **Umístění:** `70–136` · **Role:** pomocná definice

Doc komentář na ř. 70, deklarace na ř. 71. Vrátí syntetickou odpověď `suggest`: navržená dávka 1.0, hlavní zdroj `icr` (100 g, ICR 10.0), rozpad `meal_dose` 10.0 a `iob_adjustment` -7.0, pojistky G4 a G2, blok `iob_strop` (IOB 7.0, bez stropu 2.4, se stropem 1.0, strop 8.0, text stropu i odkrytí) a `dose_limited` s událostmi G4 3.0 → 2.4 a G2 2.4 → 1.0. Časy `generated_at` a `expires_at` jsou odvozené od `DateTime.now()` (platnost 15 min). Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 2.4).

<a id="symbol-bd5343add689180f"></a>
#### `_jsonHistorieAGramy`

**ID:** `SYMBOL-bd5343add689180f` · **Umístění:** `138–176` · **Role:** pomocná definice

Doc komentář na ř. 138–139, deklarace na ř. 140. Vrátí syntetickou odpověď s hlavním zdrojem `midi` 8.0 (5 podání) a vedlejší záložkou `icr` 25.0 (250 g, ICR 10.0); pole `tdd40_warning` s textem `_textTdd40Gramy` přidá jen při `sUpozornenim` (výchozí true). Pojistky ani blok stropu nemá. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2.3, 2.5).

<a id="symbol-1a6a1f371369aebe"></a>
#### `main`

**ID:** `SYMBOL-1a6a1f371369aebe` · **Umístění:** `178–401` · **Zmrazený rozsah (historie):** `178–399` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-08821d9357980982"></a>
#### `main.@group:1`

**ID:** `SYMBOL-08821d9357980982` · **Volání:** ř. 184 · **Umístění:** `184–221` · **Role:** registrační kořen

Skupina `OPR-1 bod 5 — řádky pojistek před G2` registruje 2 případy (č. 2.1, 2.2).

<a id="symbol-a49d7c697774a1da"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a49d7c697774a1da` · **Volání:** ř. 223 · **Umístění:** `223–238` · **Role:** registrační kořen

Skupina `OPR-1 bod 7 — upozornění 40 % u vedlejší záložky` registruje 1 případ (č. 2.3).

<a id="symbol-3fc8de8ad8d8d402"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3fc8de8ad8d8d402` · **Volání:** ř. 243 · **Umístění:** `243–400` · **Zmrazený rozsah (historie):** `243–398` · **Role:** registrační kořen

Skupina `OPR-1 karta` registruje `setUp`, `tearDown` a 2 případy (č. 2.4, 2.5) a definuje lokální funkce [`main.@group:3.dokresli`](#symbol-21ec7f8d18720e58), [`main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896). Sdílené proměnné skupiny jsou paměťová databáze, atrapa API a odpověď, kterou atrapa vrací.

<a id="symbol-4c51e861b6fed5e3"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-4c51e861b6fed5e3` · **Volání:** ř. 248 · **Umístění:** `248–290` · **Role:** registrační kořen

Před každým případem skupiny vymaže SharedPreferences, zapne automatické rozbalení rozpisu (`RozpisVypoctuStore.zobrazitAutomaticky` = true), otevře paměťovou databázi, nastaví atrapu API (`suggest` vrátí aktuální odpověď skupiny, `stropOdkryt` nic), znovu naplní GetIt jen databází a vloží čerstvé měření glykémie 4.3 mmol/l ze zdroje `dexcom_share` staré 2 minuty (komentář ř. 277: bez něj kalkulačka návrh nedá).

<a id="symbol-8cebbadf38321c2c"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-8cebbadf38321c2c` · **Volání:** ř. 292 · **Umístění:** `292–296` · **Role:** registrační kořen

Vrátí volbu rozbalení rozpisu na výchozí hodnotu `RozpisVypoctuStore.vychozi`, vyprázdní GetIt a zavře databázi.

<a id="symbol-21ec7f8d18720e58"></a>
#### `main.@group:3.dokresli`

**ID:** `SYMBOL-21ec7f8d18720e58` · **Umístění:** `298–303` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-3fc8de8ad8d8d402)

Nechá kartu dokreslit: prosté snímky a snímky po 50 ms a 300 ms. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2.4, 2.5); dále helper [`main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896).

<a id="symbol-3bddfa3eac08e896"></a>
#### `main.@group:3.pumpCard`

**ID:** `SYMBOL-3bddfa3eac08e896` · **Umístění:** `305–338` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-3fc8de8ad8d8d402)

Vytvoří `BolusCalculatorCubit` nad atrapou API a DAO paměťové databáze, v `runAsync` zavolá `loadSuggestion` (jídlo 1, porce 1, sacharidy podle parametru, výchozí 100 g), nakreslí `MealInsightCard` v češtině uvnitř `BlocProvider`, zavolá [`main.@group:3.dokresli`](#symbol-21ec7f8d18720e58) a vrátí kubit. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2.4, 2.5).

## Modul 3: `pa_p5_zasoby_llu_2026_09_28_test.dart`

**Zdroj:** `mobile/test/presentation/pa_p5_zasoby_llu_2026_09_28_test.dart`

Modul hlídá opravy PA-P5: klíč idempotence u odečtu a naskladnění zásob (V4-9) a formulář přihlášení LibreLinkUp (V4-15). Skupina 1 volá [`SuppliesRepository.consume`](../mobile/zasoby-tok.md#symbol-71b01d4a87a04bbf) a [`SuppliesRepository.restock`](../mobile/zasoby-tok.md#symbol-a97927757722e59e) nad skutečným [`SuppliesApiClient`](../mobile/zasoby-tok.md#symbol-62a0be5c51c59349) a atrapou Dio a funkci [`novyKlicZasob`](../mobile/zasoby-tok.md#symbol-52e38aaff6831c4a). Skupina 2 kreslí [`SuppliesPage`](../mobile/zasoby-stranka.md#symbol-afc801a20dd1f24d) s atrapou repozitáře v GetIt. Skupina 3 a případ 3.9 jen čtou zdrojové soubory stránek přes helper [`_bezKomentaru`](#symbol-4ab7be1c352e5645); případ 3.8 volá [`jePlatnyLluEmail`](../mobile/libre-senzor-stranka.md#symbol-fc8fed4c12ef3964). Hlavička ř. 1–16 popisuje modelovou situaci a stav „Dnes“ před PA-P5; jde o historii. Doc komentář helperu [`_bezKomentaru`](#symbol-4ab7be1c352e5645) tvrdí víc, než filtr dělá (FIND-D3-2011). Syntetické e-mailové adresy z případu 3.8 se neopisují.

### Dohledatelné test cases

<a id="symbol-917ce12f8683f178"></a>
#### 3.1 Odečet s klíčem pošle hlavičku `Idempotency-Key`

**ID:** `SYMBOL-917ce12f8683f178` · **Volání `test`:** ř. 80 · **Callback:** `80–91` · **Skupina:** [`main.@group:1`](#symbol-ec6bdb14c22ef0cb) · **Původní název:** `⭐ consume s klíčem ⇒ hlavička (dnes parametr neexistuje)`

**Příprava:** Repozitář nad `SuppliesApiClient` s atrapou Dio ze `setUp`; `repo.consume(7, idempotencyKey: 'supply-consume:abc')`.

**Požadovaný assert contract:** Výsledek má `quantity` = 2; atrapa zaznamenala právě jeden POST na `/api/v1/supplies/7/consume` s hlavičkou `Idempotency-Key` rovnou `supply-consume:abc`.

**Meze:** Že server stejný klíč pozná a odečte jednou, případ nedokládá; odpověď je atrapa. Poznámka v názvu („dnes parametr neexistuje“) je historie. Vazba: klíč idempotence zásob (repozitář, klient a `novyKlicZasob`) nemá vlastní CALC kartu; zásobové karty popisují formulář a zobrazení stránky.

<a id="symbol-49d452cf5b592855"></a>
#### 3.2 Naskladnění s klíčem pošle hlavičku a množství

**ID:** `SYMBOL-49d452cf5b592855` · **Volání `test`:** ř. 93 · **Callback:** `93–104` · **Skupina:** [`main.@group:1`](#symbol-ec6bdb14c22ef0cb) · **Původní název:** `⭐ restock s klíčem ⇒ hlavička + množství`

**Příprava:** `repo.restock(7, amount: 3, idempotencyKey: 'supply-restock:x')` nad stejnou atrapou.

**Požadovaný assert contract:** Právě jeden POST na `/api/v1/supplies/7/restock` s tělem `{'amount': 3.0}` a hlavičkou `Idempotency-Key` = `supply-restock:x`.

**Meze:** Jen celé kladné množství; jiné hodnoty se nezkouší. Vazba: klíč idempotence zásob (repozitář, klient a `novyKlicZasob`) nemá vlastní CALC kartu; zásobové karty popisují formulář a zobrazení stránky.

<a id="symbol-7a226d9ee4bd0ff5"></a>
#### 3.3 Odečet bez klíče nepošle žádné nastavení požadavku

**ID:** `SYMBOL-7a226d9ee4bd0ff5` · **Volání `test`:** ř. 106 · **Callback:** `106–112` · **Skupina:** [`main.@group:1`](#symbol-ec6bdb14c22ef0cb) · **Původní název:** `bez klíče ⇒ žádná hlavička (chování jako dřív)`

**Příprava:** `repo.consume(7)` bez klíče.

**Požadovaný assert contract:** Zaznamenaný POST má `options` rovné null, tedy ani hlavičku klíče.

**Meze:** Případ nedokládá, že takový požadavek server zpracuje „jako dřív“; jde o tvar volání Dio. Vazba: klíč idempotence zásob (repozitář, klient a `novyKlicZasob`) nemá vlastní CALC kartu; zásobové karty popisují formulář a zobrazení stránky.

<a id="symbol-0ea60ddccd62b3a4"></a>
#### 3.4 Nový klíč zásob je pro každou operaci jiný, má předponu a nejvýš 100 znaků

**ID:** `SYMBOL-0ea60ddccd62b3a4` · **Volání `test`:** ř. 114 · **Callback:** `114–120` · **Skupina:** [`main.@group:1`](#symbol-ec6bdb14c22ef0cb) · **Původní název:** `klíč: jiný pro každou operaci, ≤ 100 znaků (strop serveru)`

**Příprava:** Funkce `novyKlicZasob('consume')` volaná pro klíč `a` i `b`.

**Požadovaný assert contract:** Klíče `a` a `b` se liší; `a` začíná `supply-consume:` a má nejvýš 100 znaků.

**Meze:** Délka klíče `b` se nekontroluje; „strop serveru“ z názvu je jen tvrzení autora testu (server se nečetl). Vazba: klíč idempotence zásob (repozitář, klient a `novyKlicZasob`) nemá vlastní CALC kartu; zásobové karty popisují formulář a zobrazení stránky.

<a id="symbol-e6d987bb6485bc30"></a>
#### 3.5 Po ztracené odpovědi pošle „Zkusit znovu“ tentýž klíč a nové ťuknutí nový

**ID:** `SYMBOL-e6d987bb6485bc30` · **Volání `testWidgets`:** ř. 155 · **Callback:** `157–196` · **Skupina:** [`main.@group:2`](#symbol-5b9c2677792f9da3) · **Původní název:** `⭐ ztracená odpověď na „−1" ⇒ „Zkusit znovu" pošle TENTÝŽ klíč; nové ťuknutí nový`

**Příprava:** Stránka zásob v češtině se seznamem z `setUp` (Fiasp, 2 kusy). Atrapa `repo.consume` si zapisuje předaný klíč; první pokus vyhodí výjimku („odpověď se ztratila“), další vrátí množství 1.

**Požadovaný assert contract:** Po ťuknutí na ikonu odečtu, ťuknutí na „Zkusit znovu“ a dalším ťuknutí na ikonu odečtu jsou zaznamenané právě 3 klíče: první je řetězec, druhý se rovná prvnímu a třetí je jiný.

**Meze:** Že server stejnou operaci odečte jen jednou, případ nedokládá; repozitář je atrapa. Text a vzhled hlášky po chybě se nekontrolují; komentář ř. 184–185 („Dnes:“) je historie. Vazba: [CALC-SUPPLIES-UI-STATUS](../../technika/zasoby-stranka.md#calc-supplies-ui-status).

<a id="symbol-885a341a7f01af42"></a>
#### 3.6 Výměna náplně na stránce per odečítá zásobu s klíčem a opakování nese klíč i zásobu

**ID:** `SYMBOL-885a341a7f01af42` · **Volání `test`:** ř. 201 · **Callback:** `201–212` · **Skupina:** [`main.@group:3`](#symbol-c598f959e9e90776) · **Původní název:** `⭐ výměna náplně: odečet s klíčem, „Zkusit znovu" se stejným`

**Příprava:** Text `lib/presentation/pages/insulin/insulin_pens_page.dart` z [`_bezKomentaru`](#symbol-4ab7be1c352e5645).

**Požadovaný assert contract:** Text obsahuje `repo.consume(id, idempotencyKey: idempotencyKey)`, `klic: idempotencyKey,` a `supplyId: odecitanaZasoba,`.

**Meze:** Jde o přítomnost řetězců ve zdroji, ne o běh výměny; že „Zkusit znovu“ posílá stejný klíč, dokládá jen přítomnost pojmenovaného argumentu. Komentář ř. 209 je historie (U7-3 / PA-4). Vazba: textová kontrola zdrojového souboru; produkční kód se nevolá, proto se karta neuplatní.

<a id="symbol-e812667801ca92e5"></a>
#### 3.7 Karta senzoru už neposílá odečet přímo přes Dio, ale přes repozitář s klíčem

**ID:** `SYMBOL-e812667801ca92e5` · **Volání `test`:** ř. 214 · **Callback:** `214–220` · **Skupina:** [`main.@group:3`](#symbol-c598f959e9e90776) · **Původní název:** `senzor: už ne přímo přes Dio, ale přes repozitář`

**Příprava:** Text `lib/presentation/pages/cgm/sensor_session_card.dart` z [`_bezKomentaru`](#symbol-4ab7be1c352e5645).

**Požadovaný assert contract:** Text neobsahuje `apiClient.dio` a obsahuje `idempotencyKey: klicOdectuSenzoru(sessionId)`.

**Meze:** Textová kontrola; jiný přímý přístup k síti by případ nezachytil. Vazba: textová kontrola zdrojového souboru; produkční kód se nevolá, proto se karta neuplatní.

<a id="symbol-4f3a0de532b9385e"></a>
#### 3.8 Kontrola e-mailu LibreLinkUp odmítne překlepy a přijme běžné adresy

**ID:** `SYMBOL-4f3a0de532b9385e` · **Volání `test`:** ř. 225 · **Callback:** `225–236` · **Skupina:** [`main.@group:4`](#symbol-fad668c895e75825) · **Původní název:** `⭐ e-mail: překlepy odmítnuté (dnes funkce neexistuje)`

**Příprava:** `jePlatnyLluEmail` nad syntetickými vstupy: běžná adresa, adresa se znakem plus a mezerami okolo, prázdný text, jen mezery, text bez zavináče, zavináč bez jména, doména bez tečky, zdvojený zavináč, mezera ve jménu a doména začínající tečkou.

**Požadovaný assert contract:** Běžná adresa a adresa se znakem plus a mezerami okolo dají true, ostatní vstupy false.

**Meze:** Jde o lokální tvarovou kontrolu, ne o ověření existence účtu. Vnitřní zdvojené tečky a jiné zvláštní znaky se nezkouší. Syntetické adresy se na stránce neopisují. Vazba: [CALC-LIBRE-EMAIL-SHAPE](../../technika/libre-senzor-stranka.md#calc-libre-email-shape).

<a id="symbol-22a367af5ebf2df8"></a>
#### 3.9 Formulář LibreLinkUp vrací `_isLoading` ve `finally` a kontroluje e-mail před odesláním

**ID:** `SYMBOL-22a367af5ebf2df8` · **Volání `test`:** ř. 238 · **Callback:** `239–251` · **Skupina:** [`main.@group:4`](#symbol-fad668c895e75825) · **Původní název:** `` ⭐ `_isLoading = false` ve `finally` a kontrola e-mailu před odesláním ``

**Příprava:** Text `lib/presentation/pages/cgm/sensor_libre_page.dart` z [`_bezKomentaru`](#symbol-4ab7be1c352e5645).

**Požadovaný assert contract:** Text vyhoví regulárnímu výrazu `finally { if (mounted) setState(() => _isLoading = false);` (s libovolnými mezerami) a obsahuje `if (!jePlatnyLluEmail(email))` a `onPressed: _isLoading ? null : _prihlasit`.

**Meze:** Textová kontrola; že výjimka z přihlášení tlačítko nezablokuje, tvrdí jen `reason` (ř. 247), běh se nezkouší. Vazba: textová kontrola zdrojového souboru; produkční kód se nevolá, proto se karta neuplatní.

### Vlastní pomocné definice a registrace

<a id="symbol-4b4dfe318e467942"></a>
#### `_MockDio`

**ID:** `SYMBOL-4b4dfe318e467942` · **Umístění:** `32` · **Role:** atrapa nebo třída na oko

Atrapa `Dio` z balíku mocktail; chování nastavuje `setUp` skupiny klienta zásob. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-ec6bdb14c22ef0cb), [`main.@group:1.@setUp:1`](#symbol-a6fae88a97875493).

<a id="symbol-1bc3af6f17996d2d"></a>
#### `_MockRepo`

**ID:** `SYMBOL-1bc3af6f17996d2d` · **Umístění:** `34` · **Role:** atrapa nebo třída na oko

Atrapa `SuppliesRepository` z balíku mocktail; chování nastavuje `setUp` skupiny stránky Zásob a případ 3.5. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-5b9c2677792f9da3), [`main.@group:2.@setUp:1`](#symbol-d51fd66da598af3f).

<a id="symbol-4ab7be1c352e5645"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-4ab7be1c352e5645` · **Umístění:** `36–40` · **Role:** pomocná definice

Doc komentář na ř. 36, deklarace na ř. 37. Načte soubor podle relativní cesty po řádcích, filtrem `where` vynechá řádky, které po odsazení začínají `//`, a zbytek spojí znakem nového řádku. Doc komentář slibuje text „bez řádkových komentářů“, který „nechytá zmínku v komentáři“; filtr ale nechá komentář za kódem na témže řádku i blokové komentáře, takže zmínka v nich by kontrolu ovlivnila. Platí kód (FIND-D3-2011). Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 3.6, 3.7, 3.9).

<a id="symbol-8e64d57b891bcb1c"></a>
#### `main`

**ID:** `SYMBOL-8e64d57b891bcb1c` · **Umístění:** `42–253` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru. Lokální `void main()` registruje `setUpAll` a 4 skupiny; volajícím je testovací framework.

<a id="symbol-69d9c1b84b40a0c2"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-69d9c1b84b40a0c2` · **Volání:** ř. 45 · **Umístění:** `45–47` · **Role:** registrační kořen

Jednou před všemi případy zaregistruje náhradní hodnotu `Options()` pro shody `any()` v mocktailu.

<a id="symbol-ec6bdb14c22ef0cb"></a>
#### `main.@group:1`

**ID:** `SYMBOL-ec6bdb14c22ef0cb` · **Volání:** ř. 50 · **Umístění:** `50–121` · **Role:** registrační kořen

Skupina `V4-9 — klient zásob posílá Idempotency-Key` registruje `setUp` a 4 případy (č. 3.1, 3.2, 3.3, 3.4). Sdílené proměnné skupiny jsou atrapa Dio a seznam zaznamenaných POST požadavků.

<a id="symbol-a6fae88a97875493"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-a6fae88a97875493` · **Volání:** ř. 54 · **Umístění:** `54–78` · **Role:** registrační kořen

Před každým případem vytvoří atrapu Dio a prázdný seznam požadavků. Každý POST zaznamená cestu, tělo a nastavení a vrátí odpověď 200 s `id` 7 a `quantity` 2.

<a id="symbol-5b9c2677792f9da3"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5b9c2677792f9da3` · **Volání:** ř. 124 · **Umístění:** `124–197` · **Role:** registrační kořen

Skupina `V4-9 — stránka Zásob: „Zkusit znovu" = stejný klíč` registruje `setUp`, `tearDown` a 1 případ (č. 3.5).

<a id="symbol-d51fd66da598af3f"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-d51fd66da598af3f` · **Volání:** ř. 127 · **Umístění:** `127–146` · **Role:** registrační kořen

Před případem vymaže SharedPreferences, zaregistruje atrapu repozitáře zásob do GetIt (dříve registrovaný repozitář odebere) a nastaví `repo.list()` na jedinou zásobu inzulinu Fiasp s `id` 1, množstvím 2 a `is_low` false.

<a id="symbol-badc8a23e6a727e9"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-badc8a23e6a727e9` · **Volání:** ř. 148 · **Umístění:** `148–153` · **Role:** registrační kořen

Po případu odebere repozitář zásob z GetIt, pokud je registrovaný.

<a id="symbol-c598f959e9e90776"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c598f959e9e90776` · **Volání:** ř. 200 · **Umístění:** `200–221` · **Role:** registrační kořen

Skupina `V4-9 — výměna pera a senzor používají klíč přes repozitář` registruje 2 případy (č. 3.6, 3.7).

<a id="symbol-fad668c895e75825"></a>
#### `main.@group:4`

**ID:** `SYMBOL-fad668c895e75825` · **Volání:** ř. 224 · **Umístění:** `224–252` · **Role:** registrační kořen

Skupina `V4-15 — formulář LibreLinkUp` registruje 2 případy (č. 3.8, 3.9).

## Modul 4: `profil_pera_vstupy_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/profil_pera_vstupy_2026_09_25_test.dart`

Modul hlídá opravy vstupů do výpočtu dávky z 25. 9. 2026 (V2a-M4); vzorec dávky se nemění. Skupina 1 (M24) volá [`ProfileCubit.load`](../mobile/profil-klient-a-stav.md#symbol-9edc7f7f6f6e08c2) a [`ProfileCubit.save`](../mobile/profil-klient-a-stav.md#symbol-84cd5b667ec7606f) a kreslí stránku profilu; skupina 2 (W01, W02) kreslí krok průvodce [`ProfileStep`](../mobile/pruvodce-profil.md#symbol-4aea27677629c032) přes lokální helper [`main.@group:2.host`](#symbol-83211f8a5777e903); skupina 3 volá [`WizardCubit.setGlucoseUnit`](../mobile/pruvodce-sdileny-cubit.md#symbol-6183223ee873a609), [`WizardCubit.restoreRecommendedTargets`](../mobile/pruvodce-sdileny-cubit.md#symbol-059f5ddb9e36594b) a [`WizardCubit.lluLogin`](../mobile/pruvodce-sdileny-cubit.md#symbol-0e304816e86fe611) a statický převod [`UserSettingsService.mgdlToMmol`](../mobile/mistni-nastaveni.md#symbol-cb86041b77654405); případy 4.14 a 4.15 (MCG01) volají [`LibreLinkUpService.login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246), [`LibreLinkUpService.fetchConnections`](../mobile/librelinkup-sluzba.md#symbol-3bc556882b10d690) a [`LibreLinkUpService.fetchAndSaveHistory`](../mobile/librelinkup-sluzba.md#symbol-0f3ee07ffb1f22c9) nad falešným HTTP adaptérem Abbott [`_FakeHttp`](#symbol-e769b2d54ea9f8ad); skupina 4 (M26) volá [`effectivePenSubtype`](../mobile/inzulinova-pera-stranka.md#symbol-b96459e53f22bb4e); skupina 5 (M55, M60) volá [`commitPenEdit`](../mobile/inzulinova-pera-stranka.md#symbol-9c28092d79bfa896), [`InsulinCartridgeService.applyNfcDeductWithDebt`](../mobile/napln-a-jehla-jadro.md#symbol-2b1bbfd46b36556f) a [`InsulinCartridgeService.onCartridgeReplacedInUi`](../mobile/napln-a-jehla-jadro.md#symbol-deceb76d656b0d78) a kreslí [`PenCartridgeSection`](../mobile/inzulinova-pera-stranka.md#symbol-c64c8718052e48b6) s [`PenCartridgeEditState`](../mobile/inzulinova-pera-stranka.md#symbol-b20097300cf444b8); případy 4.24 a 4.25 (M37, M40) kreslí [`InsulinEntryPage`](../mobile/rucni-zapis-davky.md#symbol-4564fe57a5614bb4). Sdílená atrapa nastavení `createMockUserSettingsService` je v `test/helpers/mock_user_settings_service.dart` (nečteno). Hlavička ř. 17–18 odkazuje pro důvod pádu „u každého testu“ na záznam `docs/audit-realizace-2026-09-25/vlny/zaznamy/V2a-M4.md` (nečteno); modelové situace v komentářích skupin a poznámky „Dnes“ jsou historie. Glykémie je v mmol/l (v jednotce mg/dL jen tam, kde to případ říká), dávky a náplň v U, sacharidy v g. Syntetický e-mail účtu LibreLinkUp se neopisuje.

### Dohledatelné test cases

<a id="symbol-e42feb90c8d47233"></a>
#### 4.1 Když se profil nenačte, kubit hlásí chybu načtení a uložení nic neodešle

**ID:** `SYMBOL-e42feb90c8d47233` · **Volání `test`:** ř. 238 · **Callback:** `238–260` · **Zmrazený rozsah (historie):** `237–259` · **Skupina:** [`main.@group:1`](#symbol-6a57c9b7fa1b75d6) · **Původní název:** `⭐ cubit: GET selže ⇒ loadError, Uložit ⛔ nic neodešle`

**Příprava:** Atrapa repozitáře: `getProfile` vyhodí výjimku („offline“), `updateProfile` vrátí prázdnou mapu. `ProfileCubit.load()`, potom `save` s mapou výchozích hodnot formuláře (cíl 3.9–10.0, ICR null, strop sacharidů 500).

**Požadovaný assert contract:** Po načtení je stav `ProfileStatus.loadError`, `hasLoaded` false a `canSave` false; `save` vrátí false a `updateProfile` se nikdy nezavolá.

**Meze:** Zkouší se jen výjimka při načtení; jiné chyby serveru ne. Komentář skupiny ř. 224–227 (model „Dnes by formulář ukázal …“) je historie. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-6b3973f838c00d9c"></a>
#### 4.2 Chyba při uložení po úspěšném načtení nechá formulář a dovolí zkusit znovu

**ID:** `SYMBOL-6b3973f838c00d9c` · **Volání `test`:** ř. 262 · **Callback:** `263–277` · **Zmrazený rozsah (historie):** `262–276` · **Skupina:** [`main.@group:1`](#symbol-6a57c9b7fa1b75d6) · **Původní název:** `chyba při ULOŽENÍ (po načtení) nechá formulář a jde zkusit znovu (E8)`

**Příprava:** `getProfile` vrátí profil skupiny (váha 80, cíl 4.2–8.0, ICR 9.0, strop 120 g), `updateProfile` vyhodí výjimku („422“). `load()`, potom `save({'weight_kg': 81})`.

**Požadovaný assert contract:** `save` vrátí false, stav je `ProfileStatus.error` (ne `loadError`), `hasLoaded` true a `canSave` true.

**Meze:** Že stránka formulář „kreslí dál“, tvrdí jen komentář ř. 274; stránka se tu nekreslí. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-b839d0325b750aa8"></a>
#### 4.3 Stránka profilu po selhaném načtení ukáže „Zkusit znovu“ a po úspěšném opakování formulář s daty serveru

**ID:** `SYMBOL-b839d0325b750aa8` · **Volání `testWidgets`:** ř. 279 · **Callback:** `281–312` · **Zmrazený rozsah (historie):** `280–311` · **Skupina:** [`main.@group:1`](#symbol-6a57c9b7fa1b75d6) · **Původní název:** `⭐ stránka: GET selže ⇒ místo formuláře „Zkusit znovu"; po úspěšném opakování formulář s daty serveru`

**Příprava:** Atrapa `getProfile` vyhodí výjimku, dokud test nepřepne `getOk`; pak vrátí profil skupiny. Atrapa repozitáře je v GetIt; stránka profilu se nakreslí v češtině přes [`_app`](#symbol-2991409ade94e202).

**Požadovaný assert contract:** Nejdřív je vidět `ProfileLoadErrorView` a tlačítko s klíčem `profile_retry_button`, žádný `Form` ani text „Uložit profil“. Po přepnutí `getOk` a klepnutí na tlačítko `ProfileLoadErrorView` zmizí, `Form` je vidět, text `80` (váha ze serveru) je vidět a `updateProfile` se nikdy nezavolá.

**Meze:** Ostatní pole formuláře (cíl, ICR, strop) se po načtení nekontrolují; demografické volby formuláře také ne. Vazba: [CALC-PROFILE-DEMOGRAPHY-PROJECTION](../../technika/profil-mobil-demografie.md).

<a id="symbol-2f61ed31823b4e42"></a>
#### 4.4 Po pauze v psaní a dopsání ICR dostane server konečnou hodnotu a „Uloženo“ se ukáže až po ní

**ID:** `SYMBOL-2f61ed31823b4e42` · **Volání `testWidgets`:** ř. 346 · **Callback:** `348–393` · **Zmrazený rozsah (historie):** `347–392` · **Skupina:** [`main.@group:2`](#symbol-8efc8bee8de6a249) · **Původní název:** `⭐ W01: „1" → pauza → „12" ⇒ server dostane 12, „Uloženo" až po něm`

**Příprava:** `getProfile` vrátí prázdnou mapu; první `updateProfile` čeká na nedokončený Completer, další se hned vrátí. Krok Profil z [`main.@group:2.host`](#symbol-83211f8a5777e903); přes [`main.@group:2.tapKey`](#symbol-dd27e48f8330f574) volba „mám od lékaře“, do pole ICR `1`, pauza 1300 ms, pak `12`.

**Požadovaný assert contract:** Po pauze odešel právě jeden zápis s `icr` 1.0; po dopsání `12` není „Uloženo“ vidět. Po dokončení prvního požadavku je poslední odeslané `icr` 12.0, zápis s `icr` 1.0 je mezi odeslanými právě jednou a text „Uloženo“ je vidět právě jednou.

**Meze:** Časy debounce se ověřují jen pumpami falešného času. Příklad pizzy v komentáři ř. 382–383 je modelová situace autora testu, ne výpočet. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-444214cf0936d5e5"></a>
#### 4.5 Bez načteného profilu se ICR neodešle a „Uloženo“ se neukáže; po opakovaném načtení odejde viditelná hodnota

**ID:** `SYMBOL-444214cf0936d5e5` · **Volání `testWidgets`:** ř. 395 · **Callback:** `398–457` · **Zmrazený rozsah (historie):** `397–456` · **Skupina:** [`main.@group:2`](#symbol-8efc8bee8de6a249) · **Původní název:** `⭐ W02: profil nenačten + ICR 12 ⇒ ⛔ „Uloženo" se neukáže, icr se nepošle; po úspěšném opakovaném načtení odejde icr: 12`

**Příprava:** `getProfile` vyhodí výjimku, dokud test nepřepne `getOk`; potom vrátí `{'icr': 8.0}`. Do třetího textového pole váha `80`, přes [`main.@group:2.tapKey`](#symbol-dd27e48f8330f574) volba „mám od lékaře“ a ICR `12`, pauza 1500 ms.

**Požadovaný assert contract:** Odeslané mapy nejsou prázdné; každá má `weight_kg` 80.0 a žádná nemá klíč `icr` ani `isf_manual`. „Uloženo“ chybí a widget `wizard_profile_save_partial` je vidět. Po přepnutí `getOk` a klepnutí na jeho tlačítko je poslední odeslané `icr` 12.0, „Uloženo“ je vidět a `wizard_profile_save_partial` zmizí.

**Meze:** Pole se hledá indexem `TextField` (2), ne klíčem. Příklady dávek v komentářích ř. 402 a ř. 447–448 jsou modelové situace, ne výpočet. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-65b0466094f9ee79"></a>
#### 4.6 Volba „teď nemám“ bez načteného profilu nepošle ICR null

**ID:** `SYMBOL-65b0466094f9ee79` · **Volání `testWidgets`:** ř. 459 · **Callback:** `460–482` · **Zmrazený rozsah (historie):** `459–481` · **Skupina:** [`main.@group:2`](#symbol-8efc8bee8de6a249) · **Původní název:** `W02 pojistka: „teď nemám" bez načteného profilu ⛔ nepošle icr: null (nesmaže lékařovo ICR)`

**Příprava:** `getProfile` vždy vyhodí výjimku; přes [`main.@group:2.tapKey`](#symbol-dd27e48f8330f574) volba `wizard_profile_icr_not_now`, pauza 1500 ms.

**Požadovaný assert contract:** Žádná odeslaná mapa nemá klíč `icr` a „Uloženo“ není vidět.

**Meze:** Pokud se nic neodešle, smyčka kontrol je prázdná a případ přesto projde; že nějaký zápis odešel, případ nepožaduje. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-0ad661102fb16196"></a>
#### 4.7 Volba „mám od lékaře“ s prázdným polem a pozdě načtený profil nepošle ICR null a převezme 8

**ID:** `SYMBOL-0ad661102fb16196` · **Volání `testWidgets`:** ř. 484 · **Callback:** `487–535` · **Zmrazený rozsah (historie):** `486–533` · **Skupina:** [`main.@group:2`](#symbol-8efc8bee8de6a249) · **Původní název:** `🔴 V2a-OPRAVY W02: „mám od lékaře" s PRÁZDNÝM polem + pozdě načtený profil (ICR 8) ⛔ nepošle icr: null; převezme a ukáže 8`

**Příprava:** `getProfile` vyhodí výjimku, dokud test nepřepne `getOk`; potom vrátí `{'icr': 8.0}`. Váha `80`, přes [`main.@group:2.tapKey`](#symbol-dd27e48f8330f574) volba „mám od lékaře“ bez hodnoty, pauza 1500 ms, pak klepnutí na tlačítko ve `wizard_profile_save_partial`.

**Požadovaný assert contract:** Odeslané mapy nejsou prázdné; žádná nemá klíč `icr` s hodnotou null; poslední odeslané `icr` je 8.0 a text `8,0` je vidět právě jednou.

**Meze:** Text s čárkou ověřuje jen český formát zobrazení (komentář ř. 531). Komentář ř. 521–522 („Dnes:“) je historie. Vazba: načtení a uložení profilu (`ProfileCubit`, krok `ProfileStep`) nemá vlastní CALC kartu; případ ověřuje jen stav a odeslané mapy.

<a id="symbol-c5d15498b923b737"></a>
#### 4.8 Přepnutí jednotky cíle na mg/dL a zpět jen převede zobrazení; uložený cíl v mmol/l ani alarmové prahy se nemění

**ID:** `SYMBOL-c5d15498b923b737` · **Volání `test`:** ř. 561 · **Callback:** `562–591` · **Zmrazený rozsah (historie):** `560–589` · **Skupina:** [`main.@group:3`](#symbol-2ac048565bcda02e) · **Původní název:** `⭐ WST01: 5,0–8,0 mmol ⇒ mg/dL ⇒ zpět = 5,0–8,0 (ne 3,8–7,8)`

**Příprava:** Kubit z [`main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392) se skutečnou službou LibreLinkUp; cíl 5.0–8.0, pak `setGlucoseUnit('mg/dL')`, kontrola, pak `setGlucoseUnit('mmol/L')`.

**Požadovaný assert contract:** V mg/dL je jednotka `mg/dL` a cíl 90.0–144.0; poslední hodnoty předané `setGlucoseTargetLow` a `setGlucoseTargetHigh` atrapy nastavení jsou 5.0 a 8.0. Po návratu je cíl 5.0–8.0 a `setAlarmHypoThreshold` ani `setAlarmHyperThreshold` se nezavolaly.

**Meze:** Převod mg/dL se zkouší jen pro jeden cíl. Příklad korekce v komentáři ř. 584–585 je modelová situace, ne výpočet. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

<a id="symbol-523dc563a327cb68"></a>
#### 4.9 „Obnovit doporučené“ v mg/dL vrátí cíl 70–180

**ID:** `SYMBOL-523dc563a327cb68` · **Volání `test`:** ř. 593 · **Callback:** `593–606` · **Zmrazený rozsah (historie):** `591–604` · **Skupina:** [`main.@group:3`](#symbol-2ac048565bcda02e) · **Původní název:** `WST01: výchozí hodnoty vrátí JEN „Obnovit doporučené"`

**Příprava:** Kubit z [`main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392); cíl 5.0–8.0, jednotka mg/dL, `restoreRecommendedTargets()`.

**Požadovaný assert contract:** Cíl ve stavu je 70.0–180.0.

**Meze:** Slovo „JEN“ v názvu případ nedokládá: že výchozí hodnoty nevrátí jiná akce, se nezkouší. Komentář ř. 602–603 („Dřív …“) je historie. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

<a id="symbol-f13c77a67fea5438"></a>
#### 4.10 „Obnovit doporučené“ uloží v mmol/l i v mg/dL tentýž cíl 3,9–10,0 mmol/l

**ID:** `SYMBOL-f13c77a67fea5438` · **Volání `test`:** ř. 608 · **Callback:** `610–652` · **Zmrazený rozsah (historie):** `608–650` · **Skupina:** [`main.@group:3`](#symbol-2ac048565bcda02e) · **Původní název:** `⭐ V2a-OPRAVY WST01: „Obnovit doporučené" dá v mmol i v mg/dL TENTÝŽ cíl v mmol (3,9–10,0 = default nového profilu)`

**Příprava:** Kubit z [`main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392); lokální funkce [`main.@group:3.@test:3.ulozeneLow`](#symbol-aaa4f79d37c0562c) a [`main.@group:3.@test:3.ulozeneHigh`](#symbol-a76a0a6e7cacc573) čtou zachycené hodnoty. `restoreRecommendedTargets()` v mmol/l, pak cíl 5.0–8.0, jednotka mg/dL a znovu `restoreRecommendedTargets()`.

**Požadovaný assert contract:** V mmol/l je cíl ve stavu 3.9–10.0 a poslední uložené hodnoty 3.9 a 10.0. Poslední uložené hodnoty po obnově v mg/dL se rovnají těm z mmol/l a `UserSettingsService.mgdlToMmol` z cíle ve stavu dá 3.9 a 10.0.

**Meze:** Komentář ř. 638–639 („Dnes:“) je historie. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

<a id="symbol-7ba0270f111cc381"></a>
#### 4.11 Údaje LibreLinkUp se uloží až po výběru člověka a sleduje se jen zvolený

**ID:** `SYMBOL-7ba0270f111cc381` · **Volání `test`:** ř. 672 · **Callback:** `674–701` · **Zmrazený rozsah (historie):** `672–699` · **Skupina:** [`main.@group:3.@group:1`](#symbol-9a7a4ae0fea69557) · **Původní název:** `⭐ výběr člověka: údaje se uloží až PO výběru, sleduje se jen zvolený`

**Příprava:** Falešný Abbott ze `setUp` skupiny P1 s připojeními přítele a uživatele; kubit z [`main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392) se službou nad ním; syntetický e-mail a heslo do stavu kubitu; `lluLogin` s dialogem výběru, který si zapamatuje nabídnuté lidi, ověří, že se e-mail ani heslo zatím neuložily, a vrátí ID uživatele.

**Požadovaný assert contract:** Nabídnuté ID jsou v pořadí přítel, uživatel; stav je `LluLoginStatus.loggedIn`; e-mail i heslo se do nastavení uložily právě jednou a v SharedPreferences je pod `LibreLinkUpService.prefBgPatientId` ID uživatele.

**Meze:** Že se „sleduje jen zvolený“, dokládá jen uložené ID; běh polleru se nekontroluje. Serverová záloha se nezkouší. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md#calc-llu-patient-choice), [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova).

<a id="symbol-7bad1df179d6fb1f"></a>
#### 4.12 Zrušení výběru člověka nic neuloží a poller neběží

**ID:** `SYMBOL-7bad1df179d6fb1f` · **Volání `test`:** ř. 703 · **Callback:** `703–719` · **Zmrazený rozsah (historie):** `701–717` · **Skupina:** [`main.@group:3.@group:1`](#symbol-9a7a4ae0fea69557) · **Původní název:** `⭐ zrušení výběru ⇒ nic se neuloží, poller neběží`

**Příprava:** Stejný falešný Abbott a kubit; `lluLogin` s dialogem, který vrátí null.

**Požadovaný assert contract:** Stav je `LluLoginStatus.error` s chybou `WizardCubit.lluPatientChoiceCancelled`; e-mail ani heslo se neuložily; `llu.isPolling` je false a ID člověka v SharedPreferences je null.

**Meze:** Zkouší se jen zrušení po prvním výběru. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md#calc-llu-patient-choice), [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova).

<a id="symbol-9bfb7871c8746cf7"></a>
#### 4.13 Přihlášení bez dialogu výběru (starší volající) nic neuloží a ukáže hlášku

**ID:** `SYMBOL-9bfb7871c8746cf7` · **Volání `test`:** ř. 721 · **Callback:** `721–734` · **Zmrazený rozsah (historie):** `719–732` · **Skupina:** [`main.@group:3.@group:1`](#symbol-9a7a4ae0fea69557) · **Původní název:** `bez dialogu (starší volající) ⇒ nic se neuloží, hláška`

**Příprava:** Stejný falešný Abbott a kubit; `lluLogin()` bez dialogu.

**Požadovaný assert contract:** Stav je `LluLoginStatus.error` s neprázdnou chybou; e-mail se neuložil a `llu.isPolling` je false.

**Meze:** Uložení hesla a ID člověka se tu nekontroluje; přesné znění hlášky také ne. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md#calc-llu-patient-choice), [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova).

<a id="symbol-b8692bbe37668c0a"></a>
#### 4.14 Měření bez hodnoty neuloží starou hodnotu s novým časem

**ID:** `SYMBOL-b8692bbe37668c0a` · **Volání `test`:** ř. 743 · **Callback:** `744–781` · **Zmrazený rozsah (historie):** `742–779` · **Původní název:** `⭐ MCG01: měření bez hodnoty ⇒ ⛔ neuloží starou hodnotu s novým časem`

**Příprava:** Falešný Abbott: připojení uživatele s posledním platným měřením 14.0 před 90 minutami, graf s aktuálním měřením bez hodnoty před 1 minutou a jedním bodem 5.0 před 6 minutami. Služba nad falešnou DAO [`_FakeGlucoseDao`](#symbol-702fd86b9ea4b1e9); `login`, `fetchConnections`, `fetchAndSaveHistory`.

**Požadovaný assert contract:** `login` i `fetchConnections` vrátí true a `lastReading.value` je 14.0. Po stažení historie jsou uložené hodnoty přesně `[5.0]`, žádný uložený bod nemá čas měření bez hodnoty a hodnota 14.0 mezi uloženými není.

**Meze:** Zkouší se jen chybějící hodnota; jiné neplatné tvary měření ne. Model v komentáři ř. 740–741 (korekce „4 U místo 0,75 U“) je modelová situace, ne výpočet. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova), [CALC-CGM-LLU-GRAPH-ORCHESTRATION](../../technika/cgm-synchronizace-celek.md#llu-graph), [CALC-LLU-MOBILE-WALLCLOCK](../../technika/libre-linkup-hodnota-a-cas.md#mobilni-cas).

<a id="symbol-5ba3199dd839c275"></a>
#### 4.15 Platné aktuální měření se uloží s vlastní hodnotou a časem

**ID:** `SYMBOL-5ba3199dd839c275` · **Volání `test`:** ř. 783 · **Callback:** `784–814` · **Zmrazený rozsah (historie):** `782–812` · **Původní název:** `MCG01: platné aktuální měření se uloží s VLASTNÍ hodnotou a časem`

**Příprava:** Stejně jako případ 4.14, ale aktuální měření grafu má hodnotu 7.5 před 1 minutou a bod grafu 8.0 před 6 minutami.

**Požadovaný assert contract:** Mezi uloženými body je právě jeden s časem aktuálního měření a jeho hodnota je 7.5.

**Meze:** Uložení bodu grafu 8.0 se nekontroluje; návratové hodnoty `login` a `fetchConnections` také ne. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova), [CALC-CGM-LLU-GRAPH-ORCHESTRATION](../../technika/cgm-synchronizace-celek.md#llu-graph), [CALC-LLU-MOBILE-WALLCLOCK](../../technika/libre-linkup-hodnota-a-cas.md#mobilni-cas).

<a id="symbol-3449598431109ce2"></a>
#### 4.16 Pero B zůstane NovoRapid, i když historie zná Fiasp z pera A

**ID:** `SYMBOL-3449598431109ce2` · **Volání `test`:** ř. 831 · **Callback:** `831–833` · **Zmrazený rozsah (historie):** `829–831` · **Skupina:** [`main.@group:4`](#symbol-77241e932d3b9f59) · **Původní název:** `⭐ pero B zůstane NovoRapid, i když historie zná Fiasp z pera A`

**Příprava:** `effectivePenSubtype` pro konstantní pero B s místním podtypem `novorapid` a serverovou mapou `{'Pero A': 'fiasp'}`.

**Požadovaný assert contract:** Vrátí `novorapid`.

**Meze:** Jen konstantní vstup; neznámé nebo prázdné podtypy se nezkouší. Vazba: podtyp inzulinu pera (`effectivePenSubtype`) nemá vlastní CALC kartu; přijatá reference ho vede jako symbol stránky per.

<a id="symbol-120d3ae20a249266"></a>
#### 4.17 Předvyplnění typu a změna barvy pera typ nezmění

**ID:** `SYMBOL-120d3ae20a249266` · **Volání `test`:** ř. 835 · **Callback:** `835–841` · **Zmrazený rozsah (historie):** `833–839` · **Skupina:** [`main.@group:4`](#symbol-77241e932d3b9f59) · **Původní název:** `⭐ změna barvy (uložení dialogu) nezmění typ`

**Příprava:** Podtyp z `effectivePenSubtype(peroB, serverMapa)` předaný do `peroB.copyWith(color: 'blue', insulinSubtype: …)`.

**Požadovaný assert contract:** `insulinSubtype` výsledku je `novorapid`.

**Meze:** Dialog pera se nekreslí; že ho dialog takto předvyplní a uloží, tvrdí jen komentář ř. 836. Ověřuje se kopie konfigurace. Vazba: podtyp inzulinu pera (`effectivePenSubtype`) nemá vlastní CALC kartu; přijatá reference ho vede jako symbol stránky per.

<a id="symbol-75ad78c63c51c664"></a>
#### 4.18 Pero bez místního typu vezme jen mapování pod vlastním jménem, jinak nic

**ID:** `SYMBOL-75ad78c63c51c664` · **Volání `test`:** ř. 843 · **Callback:** `844–856` · **Zmrazený rozsah (historie):** `842–854` · **Skupina:** [`main.@group:4`](#symbol-77241e932d3b9f59) · **Původní název:** `bez lokálního typu ⇒ jen mapování pod VLASTNÍM jménem, jinak nic`

**Příprava:** Pero C bez podtypu; `effectivePenSubtype` se serverovou mapou pera A a s mapou `{'Pero C': 'humalog'}`.

**Požadovaný assert contract:** S mapou pera A vrátí null, s mapou pod vlastním jménem vrátí `humalog`.

**Meze:** Prázdné jméno pera se nezkouší. Vazba: podtyp inzulinu pera (`effectivePenSubtype`) nemá vlastní CALC kartu; přijatá reference ho vede jako symbol stránky per.

<a id="symbol-11ab5f98e3d3eb89"></a>
#### 4.19 Dluh staré náplně se po výměně na obrazovce neodečte od nové náplně

**ID:** `SYMBOL-11ab5f98e3d3eb89` · **Volání `test`:** ř. 921 · **Callback:** `922–945` · **Zmrazený rozsah (historie):** `920–943` · **Skupina:** [`main.@group:5`](#symbol-24624239f5ce980b) · **Původní název:** `⭐ M55: dluh 8 U, výměna z obrazovky na 300 U, sken bez nových dávek ⇒ 300 U (ne 292 U)`

**Příprava:** Pero ze `setUp` (náplň 300 U, zbývá 100 U, sledování zapnuté), dluh 8 U. `commitPenEdit` s novou náplní 300/300 U, příznakem výměny, `settings.addPenConfig` jako uložením a `service.onCartridgeReplacedInUi` jako úklidem; potom `applyNfcDeductWithDebt` bez nových dávek.

**Požadovaný assert contract:** `commitPenEdit` vrátí true a zbývá 300; po skenu zbývá stále 300 a mapa dluhů je prázdná.

**Meze:** Atrapa nastavení drží pera a dluhy v proměnných testu; DAO dávek je atrapa bez nastavení. Vazba: [CALC-PEN-EDIT-COMMIT](../../technika/inzulinova-pera-stranka.md#calc-pen-edit-commit), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state), [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting).

<a id="symbol-a259db4a9aa0b866"></a>
#### 4.20 Když selže nulování dluhu, další sken dluh znovu neodečte

**ID:** `SYMBOL-a259db4a9aa0b866` · **Volání `test`:** ř. 947 · **Callback:** `948–971` · **Zmrazený rozsah (historie):** `946–969` · **Skupina:** [`main.@group:5`](#symbol-24624239f5ce980b) · **Původní název:** `⭐ M55: selže nulování dluhu ⇒ druhý sken dluh NEODEČTE znovu`

**Příprava:** Dluh 8 U; první `applyNfcDeductWithDebt` se selhávajícím nulováním (`debtZeroBroken` true), druhý a třetí s funkčním úložištěm, vždy bez nových dávek.

**Požadovaný assert contract:** Po třech skenech zbývá 92 U (dluh odečtený právě jednou) a mapa dluhů je prázdná.

**Meze:** Zkouší se jen výjimka při nulování; selhání jiných zápisů ne. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state), [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting).

<a id="symbol-6e3c8e87edc1f267"></a>
#### 4.21 Když uložení pera selže, výměna náplně nemá žádné důsledky

**ID:** `SYMBOL-6e3c8e87edc1f267` · **Volání `test`:** ř. 973 · **Callback:** `973–986` · **Zmrazený rozsah (historie):** `971–984` · **Skupina:** [`main.@group:5`](#symbol-24624239f5ce980b) · **Původní název:** `⭐ M60: Uložit selže ⇒ ⛔ žádné důsledky výměny`

**Příprava:** `commitPenEdit` s příznakem výměny, uložením, které vyhodí výjimku, a úklidem, který zvýší počítadlo a vrátí true.

**Požadovaný assert contract:** `commitPenEdit` vrátí false a úklid se nezavolal (počítadlo 0).

**Meze:** Jen výjimka uložení; návrat false z úklidu se nezkouší. Vazba: [CALC-PEN-EDIT-COMMIT](../../technika/inzulinova-pera-stranka.md#calc-pen-edit-commit).

<a id="symbol-6adb0bc1ba58dc51"></a>
#### 4.22 Uložení pera bez výměny náplně nechá dluh být

**ID:** `SYMBOL-6adb0bc1ba58dc51` · **Volání `test`:** ř. 988 · **Callback:** `988–998` · **Zmrazený rozsah (historie):** `986–996` · **Skupina:** [`main.@group:5`](#symbol-24624239f5ce980b) · **Původní název:** `M60: Uložit bez výměny náplně ⇒ dluh se nechá být`

**Příprava:** Dluh 8 U; `commitPenEdit` s perem se změněnou barvou, bez výměny, s uložením a úklidem jako v případu 4.19.

**Požadovaný assert contract:** `commitPenEdit` vrátí true a dluh zůstává 8.

**Meze:** Že se úklid nezavolal, se kontroluje jen nepřímo přes nezměněný dluh. Vazba: [CALC-PEN-EDIT-COMMIT](../../technika/inzulinova-pera-stranka.md#calc-pen-edit-commit).

<a id="symbol-98b128f65bde21fe"></a>
#### 4.23 Výměna náplně v rozpracovaném formuláři neodečte zásobu ani neresetuje připomínku

**ID:** `SYMBOL-98b128f65bde21fe` · **Volání `testWidgets`:** ř. 1000 · **Callback:** `1003–1061` · **Zmrazený rozsah (historie):** `1001–1059` · **Skupina:** [`main.@group:5`](#symbol-24624239f5ce980b) · **Původní název:** `⭐ M60: „Vyměnil jsem náplň" v rozpracovaném formuláři ⛔ neodečte ze zásob ani neresetuje připomínku (Zrušit pak nic nezanechá)`

**Příprava:** Atrapy zásob (`list` vrátí prázdný seznam, `consume` prázdnou mapu) a připomínky v GetIt; `PenCartridgeSection` s rozpracovaným stavem `PenCartridgeEditState` pera ze `setUp`. Klepnutí na „Náplň vyměněna“, do pole dialogu `300` a „OK“.

**Požadovaný assert contract:** `replacedInDraft` je true a `remainingU` 300; `supplies.list`, `supplies.consume` ani `reminder.resetForPen` se nezavolaly.

**Meze:** Uložení ani „Zrušit“ z názvu se nekreslí a nezkouší; kontroluje se jen stav rozpracovaného formuláře. Text tlačítka je podle komentáře ř. 1036 bez rodu. Vazba: [CALC-PEN-INVENTORY-DISPLAY](../../technika/inzulinova-pera-stranka.md#calc-pen-inventory-display).

<a id="symbol-7592c17b0b403a0a"></a>
#### 4.24 Rychlé dvojité ťuknutí na Uložit zapíše 1 dávku 6 U, 1 odečet náplně a uloží poznámku

**ID:** `SYMBOL-7592c17b0b403a0a` · **Volání `testWidgets`:** ř. 1069 · **Callback:** `1070–1148` · **Zmrazený rozsah (historie):** `1068–1146` · **Původní název:** `⭐ M37: dvojí ťuknutí na Uložit ⇒ 1 dávka 6 U, 1 odečet náplně; M40: poznámka se uloží`

**Příprava:** Atrapy DAO dávek (žádné dávky pro IOB, klíč idempotence nenalezen, vložení vrátí 1), synchronizace a služby náplně v GetIt. Formulář ruční dávky se otevře tlačítkem; 10 ťuknutí na ikonu plus, poznámka „po obědě“, pak 2 ťuknutí na `insulin_entry_save` bez překreslení mezi nimi.

**Požadovaný assert contract:** Je vidět `6 U`; `insertDose` dostal právě jeden záznam s množstvím 6.0 a poznámkou „po obědě“; `onDoseRecorded` s 6.0 U a typem `rapid` se zavolal právě jednou; po zavření je vidět tlačítko `otevřít`.

**Meze:** Krok 0,5 U a 10 ťuknutí uvádí komentář ř. 1115; případ kontroluje jen výsledných 6 U. Model IOB v komentáři ř. 1066–1067 je modelová situace, ne výpočet. Vazba: ruční zápis dávky (`InsulinEntryPage`) nemá vlastní CALC kartu; DAO, synchronizace i služba náplně jsou atrapy, takže se karty náplně a DAO neuplatní.

<a id="symbol-78829c968e073a65"></a>
#### 4.25 Výjimka po úspěšném zápisu dávky ukáže uložení, zavře formulář a dávka je jedna

**ID:** `SYMBOL-78829c968e073a65` · **Volání `testWidgets`:** ř. 1156 · **Callback:** `1158–1213` · **Zmrazený rozsah (historie):** `1156–1211` · **Původní název:** `⭐ V2a-OPRAVY M37: výjimka po úspěšném insertu ⇒ „uloženo", formulář se zavře, jedna dávka`

**Příprava:** Atrapy jako v případu 4.24, ale bez registrované synchronizace (komentář ř. 1173–1174: `GetIt` po zápisu vyhodí). Formulář se otevře a jednou se klepne na `insulin_entry_save`.

**Požadovaný assert contract:** `insertDose` se zavolal právě jednou; text s „nepodařilo uložit“ není vidět, text s „uložena“ je vidět právě jednou a tlačítko `otevřít` je vidět (formulář zavřený).

**Meze:** Dávka se nemění (výchozí hodnota formuláře); že výjimka vznikla právě v GetIt, případ nepozoruje. Komentář ř. 1209 („Dnes:“) je historie. Vazba: ruční zápis dávky (`InsulinEntryPage`) nemá vlastní CALC kartu; DAO, synchronizace i služba náplně jsou atrapy, takže se karty náplně a DAO neuplatní.

### Vlastní pomocné definice a registrace

<a id="symbol-b674426f3d4a0b7d"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-b674426f3d4a0b7d` · **Umístění:** `61` · **Role:** atrapa nebo třída na oko

Atrapa `ProfileRepository` z balíku mocktail bez vlastních metod. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 4.1, 4.2, 4.3); dále registrace [`main.@group:2`](#symbol-8efc8bee8de6a249), [`main.@group:2.@setUp:1`](#symbol-ffc7e8f9e7234f8d), [`main.@group:3`](#symbol-2ac048565bcda02e), [`main.@group:3.@setUp:1`](#symbol-c80cf6723cb5a42a).

<a id="symbol-590ef0187b063733"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-590ef0187b063733` · **Umístění:** `63` · **Role:** atrapa nebo třída na oko

Atrapa `AppSettingsNotifier` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 25 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-2ac048565bcda02e), [`main.@group:3.@setUp:1`](#symbol-c80cf6723cb5a42a).

<a id="symbol-c622720b95135c5a"></a>
#### `_MockInsulinDoseDao`

**ID:** `SYMBOL-c622720b95135c5a` · **Umístění:** `65` · **Role:** atrapa nebo třída na oko

Atrapa `InsulinDoseDao` z balíku mocktail. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.24, 4.25); dále registrace [`main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e).

<a id="symbol-316329cdb87aba1a"></a>
#### `_MockSyncService`

**ID:** `SYMBOL-316329cdb87aba1a` · **Umístění:** `67` · **Role:** atrapa nebo třída na oko

Atrapa `SyncService` z balíku mocktail. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.24).

<a id="symbol-bd243418853fe01f"></a>
#### `_MockCartridgeService`

**ID:** `SYMBOL-bd243418853fe01f` · **Umístění:** `69` · **Role:** atrapa nebo třída na oko

Atrapa `InsulinCartridgeService` z balíku mocktail. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.24, 4.25).

<a id="symbol-358a8734fe3caf0b"></a>
#### `_MockReminder`

**ID:** `SYMBOL-358a8734fe3caf0b` · **Umístění:** `71` · **Role:** atrapa nebo třída na oko

Atrapa `InsulinCartridgeReminderService` z balíku mocktail. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.23).

<a id="symbol-295d7c8ca9257077"></a>
#### `_MockSupplies`

**ID:** `SYMBOL-295d7c8ca9257077` · **Umístění:** `73` · **Role:** atrapa nebo třída na oko

Atrapa `SuppliesRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.23).

<a id="symbol-702fd86b9ea4b1e9"></a>
#### `_FakeGlucoseDao`

**ID:** `SYMBOL-702fd86b9ea4b1e9` · **Umístění:** `75–89` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 75, deklarace na ř. 76. Paměťová náhrada `GlucoseReadingDao` (`Fake`) se seznamem vložených záznamů `inserted`; implementuje jen metody `existsByTimestamp` a `insertReading`. Že jde o „to, co volá `fetchAndSaveHistory`“, tvrdí doc komentář; produkční kód se tu nečetl. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15).

<a id="symbol-01d83e0dbe30da90"></a>
#### `_FakeGlucoseDao.existsByTimestamp`

**ID:** `SYMBOL-01d83e0dbe30da90` · **Umístění:** `80–82` · **Role:** člen třídy · **Vlastník:** [`_FakeGlucoseDao`](#symbol-702fd86b9ea4b1e9)

Vrátí true, když některý vložený záznam má čas ve stejném okamžiku jako předaný čas.

<a id="symbol-54ec989e69854595"></a>
#### `_FakeGlucoseDao.insertReading`

**ID:** `SYMBOL-54ec989e69854595` · **Umístění:** `84–88` · **Role:** člen třídy · **Vlastník:** [`_FakeGlucoseDao`](#symbol-702fd86b9ea4b1e9)

Přidá záznam do seznamu `inserted` a vrátí novou délku seznamu.

<a id="symbol-e769b2d54ea9f8ad"></a>
#### `_FakeHttp`

**ID:** `SYMBOL-e769b2d54ea9f8ad` · **Umístění:** `95–120` · **Role:** atrapa nebo třída na oko

Falešný `HttpClientAdapter` pro Dio: požadavek zapíše jako „metoda cesta“ do `calls`, odpověď (stav, tělo) vybere funkcí `route` a vrátí JSON. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále helper [`_dio`](#symbol-51d9d5873a66c604), registrace [`main.@group:3.@group:1`](#symbol-9a7a4ae0fea69557), [`main.@group:3.@group:1.@setUp:1`](#symbol-936c3d556a4b3f82).

<a id="symbol-f8e55ed95850462d"></a>
#### `_FakeHttp.new`

**ID:** `SYMBOL-f8e55ed95850462d` · **Umístění:** `96` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeHttp`](#symbol-e769b2d54ea9f8ad)

Konstruktor uloží předanou funkci `route`.

<a id="symbol-07f927fa3341ae51"></a>
#### `_FakeHttp.fetch`

**ID:** `SYMBOL-07f927fa3341ae51` · **Umístění:** `101–116` · **Role:** člen třídy · **Vlastník:** [`_FakeHttp`](#symbol-e769b2d54ea9f8ad)

Zapíše `'${options.method} ${options.path}'` do `calls`, zavolá `route(options)` a vrátí `ResponseBody.fromString` s JSON tělem, vybraným stavem a hlavičkou `application/json`.

<a id="symbol-8891658c68b3f958"></a>
#### `_FakeHttp.close`

**ID:** `SYMBOL-8891658c68b3f958` · **Umístění:** `118–119` · **Role:** člen třídy · **Vlastník:** [`_FakeHttp`](#symbol-e769b2d54ea9f8ad)

Prázdná implementace zavření adaptéru.

<a id="symbol-51d9d5873a66c604"></a>
#### `_dio`

**ID:** `SYMBOL-51d9d5873a66c604` · **Umístění:** `122–126` · **Role:** pomocná definice

Vytvoří `Dio` se základní adresou serveru Abbott pro EU a nastaví mu předaný falešný adaptér. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále registrace [`main.@group:3.@group:1.@setUp:1`](#symbol-936c3d556a4b3f82).

<a id="symbol-ca488b8ec323eeba"></a>
#### `_ted`

**ID:** `SYMBOL-ca488b8ec323eeba` · **Umístění:** `128–131` · **Role:** pomocná definice

Doc komentář na ř. 128, deklarace na ř. 129. Vrátí aktuální čas zaokrouhlený dolů na celé sekundy (Abbott posílá sekundy). Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále registrace [`main.@group:3.@group:1.@setUp:1`](#symbol-936c3d556a4b3f82).

<a id="symbol-8f160b57946657b0"></a>
#### `_gm`

**ID:** `SYMBOL-8f160b57946657b0` · **Umístění:** `133–141` · **Zmrazený rozsah (historie):** `133–140` · **Role:** pomocná definice

Vrátí mapu měření ve tvaru Abbott: jednotka 0, hodnota v mmol/l (může být null), hodnota v mg/dL jako mmol × 18.0 (null při null), čas v UTC ISO a šipka trendu 3. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále helper [`_conn`](#symbol-c955bda9fb1cb2dc).

<a id="symbol-c955bda9fb1cb2dc"></a>
#### `_conn`

**ID:** `SYMBOL-c955bda9fb1cb2dc` · **Umístění:** `143–149` · **Zmrazený rozsah (historie):** `142–148` · **Role:** pomocná definice

Vrátí mapu připojení LLU s ID člověka, křestním jménem, syntetickým příjmením a měřením z [`_gm`](#symbol-8f160b57946657b0). Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále registrace [`main.@group:3.@group:1.@setUp:1`](#symbol-936c3d556a4b3f82).

<a id="symbol-6039f988d7e28695"></a>
#### `_abbott`

**ID:** `SYMBOL-6039f988d7e28695` · **Umístění:** `153–194` · **Zmrazený rozsah (historie):** `152–193` · **Role:** pomocná definice

Vrátí funkci odpovědí falešného Abbottu (closure `_abbott.@callback:1`) pro daný seznam připojení a volitelné měření a data grafu. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.14, 4.15); dále registrace [`main.@group:3.@group:1.@setUp:1`](#symbol-936c3d556a4b3f82).

<a id="symbol-2991409ade94e202"></a>
#### `_app`

**ID:** `SYMBOL-2991409ade94e202` · **Umístění:** `200–205` · **Zmrazený rozsah (historie):** `199–204` · **Role:** pomocná definice

Obalí widget do `MaterialApp` s češtinou a lokalizačními delegáty aplikace. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.3, 4.23, 4.24, 4.25); dále helper [`main.@group:2.host`](#symbol-83211f8a5777e903).

<a id="symbol-ee4864c51181434d"></a>
#### `main`

**ID:** `SYMBOL-ee4864c51181434d` · **Umístění:** `207–1214` · **Zmrazený rozsah (historie):** `206–1212` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru a vezme instanci GetIt. Lokální `void main()` registruje `setUpAll`, `setUp`, `tearDown`, 5 skupin a 4 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-90a26e23dfd7ed47"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-90a26e23dfd7ed47` · **Volání:** ř. 211 · **Umístění:** `211–214` · **Zmrazený rozsah (historie):** `210–213` · **Role:** registrační kořen

Jednou před všemi případy zaregistruje náhradní hodnoty pro `any()`: prázdnou mapu a prázdný `InsulinDosesTableCompanion`.

<a id="symbol-d3ff5f32078f0780"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d3ff5f32078f0780` · **Volání:** ř. 216 · **Umístění:** `216–219` · **Zmrazený rozsah (historie):** `215–218` · **Role:** registrační kořen

Před každým případem vyprázdní GetIt a vymaže SharedPreferences.

<a id="symbol-7ba50864fb3bc0be"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-7ba50864fb3bc0be` · **Volání:** ř. 221 · **Umístění:** `221` · **Zmrazený rozsah (historie):** `220` · **Role:** registrační kořen

Po každém případu vyprázdní GetIt.

<a id="symbol-6a57c9b7fa1b75d6"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6a57c9b7fa1b75d6` · **Volání:** ř. 229 · **Umístění:** `229–313` · **Zmrazený rozsah (historie):** `228–312` · **Role:** registrační kořen

Skupina `M24 — profil se nenačetl` registruje 3 případy (č. 4.1, 4.2, 4.3). Sdílený je profil serveru: váha 80, cíl 4.2–8.0, ICR 9.0 a strop sacharidů 120 g.

<a id="symbol-8efc8bee8de6a249"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8efc8bee8de6a249` · **Volání:** ř. 318 · **Umístění:** `318–536` · **Zmrazený rozsah (historie):** `317–534` · **Role:** registrační kořen

Skupina `W01 / W02 — průvodce: uložení ICR` registruje `setUp` a 4 případy (č. 4.4, 4.5, 4.6, 4.7) a definuje lokální funkce [`main.@group:2.host`](#symbol-83211f8a5777e903), [`main.@group:2.tapKey`](#symbol-dd27e48f8330f574).

<a id="symbol-ffc7e8f9e7234f8d"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-ffc7e8f9e7234f8d` · **Volání:** ř. 322 · **Umístění:** `322–326` · **Zmrazený rozsah (historie):** `321–325` · **Role:** registrační kořen

Před každým případem skupiny vytvoří atrapu repozitáře profilu, prázdný seznam odeslaných map a zaregistruje atrapu do GetIt.

<a id="symbol-83211f8a5777e903"></a>
#### `main.@group:2.host`

**ID:** `SYMBOL-83211f8a5777e903` · **Umístění:** `328–336` · **Zmrazený rozsah (historie):** `327–335` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8efc8bee8de6a249)

Vrátí aplikaci z [`_app`](#symbol-2991409ade94e202) s krokem `ProfileStep` uvnitř posuvné plochy (closure `builder`). Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.4, 4.5, 4.6, 4.7).

<a id="symbol-dd27e48f8330f574"></a>
#### `main.@group:2.tapKey`

**ID:** `SYMBOL-dd27e48f8330f574` · **Umístění:** `338–344` · **Zmrazený rozsah (historie):** `337–343` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8efc8bee8de6a249)

Najde widget podle klíče, posune ho do viditelné části, nechá vše doběhnout, klepne a znovu nechá doběhnout. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.4, 4.5, 4.6, 4.7).

<a id="symbol-2ac048565bcda02e"></a>
#### `main.@group:3`

**ID:** `SYMBOL-2ac048565bcda02e` · **Volání:** ř. 541 · **Umístění:** `541–736` · **Zmrazený rozsah (historie):** `539–734` · **Role:** registrační kořen

Skupina `WizardCubit` registruje `setUp` a 3 případy (č. 4.8, 4.9, 4.10) a definuje lokální funkci [`main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392).

<a id="symbol-c80cf6723cb5a42a"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-c80cf6723cb5a42a` · **Volání:** ř. 546 · **Umístění:** `546–551` · **Zmrazený rozsah (historie):** `544–549` · **Role:** registrační kořen

Před každým případem skupiny vytvoří atrapu nastavení ze sdíleného helperu, atrapu repozitáře profilu (`getProfile` vrátí null) a atrapu notifikátoru nastavení.

<a id="symbol-36f80c0e6fbeb392"></a>
#### `main.@group:3.cubitWith`

**ID:** `SYMBOL-36f80c0e6fbeb392` · **Umístění:** `553–559` · **Zmrazený rozsah (historie):** `551–557` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-2ac048565bcda02e)

Vytvoří `WizardCubit` s atrapou nastavení, notifikátoru a profilu, s předanou službou LibreLinkUp a prázdným odesláním heartbeatu. Podle výskytu jména ve zdroji ho používá 6 z 25 případů modulu (č. 4.8, 4.9, 4.10, 4.11, 4.12, 4.13).

<a id="symbol-aaa4f79d37c0562c"></a>
#### `main.@group:3.@test:3.ulozeneLow`

**ID:** `SYMBOL-aaa4f79d37c0562c` · **Umístění:** `614–617` · **Zmrazený rozsah (historie):** `612–615` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:3.@test:3`](#symbol-f13c77a67fea5438)

Lokální funkce případu 4.10: vrátí hodnoty zachycené voláním `settings.setGlucoseTargetLow` (přes `verify`). Případ ji volá na ř. 627 a na ř. 635.

<a id="symbol-a76a0a6e7cacc573"></a>
#### `main.@group:3.@test:3.ulozeneHigh`

**ID:** `SYMBOL-a76a0a6e7cacc573` · **Umístění:** `618–621` · **Zmrazený rozsah (historie):** `616–619` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:3.@test:3`](#symbol-f13c77a67fea5438)

Lokální funkce případu 4.10: vrátí hodnoty zachycené voláním `settings.setGlucoseTargetHigh`. Případ ji volá na ř. 628 a na ř. 636.

<a id="symbol-9a7a4ae0fea69557"></a>
#### `main.@group:3.@group:1`

**ID:** `SYMBOL-9a7a4ae0fea69557` · **Volání:** ř. 654 · **Umístění:** `654–735` · **Zmrazený rozsah (historie):** `652–733` · **Role:** registrační kořen

Skupina `P1 (INT01/NEW06): průvodce u účtu s víc lidmi` registruje `setUp` a 3 případy (č. 4.11, 4.12, 4.13). Sdílené proměnné jsou falešný HTTP adaptér a služba LibreLinkUp.

<a id="symbol-936c3d556a4b3f82"></a>
#### `main.@group:3.@group:1.@setUp:1`

**ID:** `SYMBOL-936c3d556a4b3f82` · **Volání:** ř. 658 · **Umístění:** `658–670` · **Zmrazený rozsah (historie):** `656–668` · **Role:** registrační kořen

Před každým případem vytvoří falešný Abbott z [`_abbott`](#symbol-6039f988d7e28695) s připojeními z [`_conn`](#symbol-c955bda9fb1cb2dc) (přítel s glykémií 3.2 a uživatel s 9.0, s časem z [`_ted`](#symbol-ca488b8ec323eeba) u každého připojení), službu LibreLinkUp nad [`_dio`](#symbol-51d9d5873a66c604) a po případu zastaví její poller (`addTearDown(llu.stopPolling)`).

<a id="symbol-77241e932d3b9f59"></a>
#### `main.@group:4`

**ID:** `SYMBOL-77241e932d3b9f59` · **Volání:** ř. 821 · **Umístění:** `821–857` · **Zmrazený rozsah (historie):** `819–855` · **Role:** registrační kořen

Skupina `M26 — typ inzulinu pera` registruje 3 případy (č. 4.16, 4.17, 4.18). Sdílené jsou konstantní pero B (rychlý inzulin, podtyp `novorapid`) a serverová mapa jmen `{'Pero A': 'fiasp'}`.

<a id="symbol-24624239f5ce980b"></a>
#### `main.@group:5`

**ID:** `SYMBOL-24624239f5ce980b` · **Volání:** ř. 862 · **Umístění:** `862–1062` · **Zmrazený rozsah (historie):** `860–1060` · **Role:** registrační kořen

Skupina `M55 / M60 — výměna náplně` registruje `setUp` a 5 případů (č. 4.19, 4.20, 4.21, 4.22, 4.23) a definuje lokální funkci [`main.@group:5.remaining`](#symbol-926832a2eecfa1fb). Sdílené proměnné jsou atrapa nastavení, skutečná služba náplně, seznam per, mapa dluhů a příznak selhání nulování dluhu.

<a id="symbol-926832a2eecfa1fb"></a>
#### `main.@group:5.remaining`

**ID:** `SYMBOL-926832a2eecfa1fb` · **Umístění:** `870–871` · **Zmrazený rozsah (historie):** `868–869` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-24624239f5ce980b)

Vrátí `cartridgeRemainingU` pera se sériovým číslem skupiny. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.19, 4.20).

<a id="symbol-3c163e92a7184c0e"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-3c163e92a7184c0e` · **Volání:** ř. 873 · **Umístění:** `873–919` · **Zmrazený rozsah (historie):** `871–917` · **Role:** registrační kořen

Před každým případem vytvoří atrapu nastavení, vynuluje příznak selhání a dluhy a seznam s jedním perem (náplň 300 U, zbývá 100 U, výměna 1. 1. 2026, sledování zapnuté). Atrapa nastavení čte a zapisuje pera a dluhy v proměnných testu (zápis dluhu nejvýš 0 ho smaže, nebo vyhodí výjimku, když je nastavený příznak selhání). Nakonec vytvoří skutečnou `InsulinCartridgeService` nad atrapou nastavení a atrapou DAO dávek.

## Modul 5: `pruvodce_wearables_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/pruvodce_wearables_2026_09_2x_test.dart`

Modul hlídá nálezy auditu V4-C pro průvodce nositelností, hub „Moje zdroje dat“, dlaždice Oura a Garmin, denní přehled z náramků a maskování e-mailu LibreLinkUp. Volá čisté funkce a třídy aplikace: `WearablesStepLogic.changesToSend` a `WearablesSaveSerializer` (krok průvodce), [`WearableIntentCache.applyResponse`](../mobile/zdroje-cache-a-karty.md#symbol-ecc0182014848bad) a [`WearableIntentCache.clear`](../mobile/zdroje-cache-a-karty.md#symbol-d321c99a205a0387), [`WearableDailyView.fromResponse`](../mobile/denni-prehled-wearables.md#symbol-1433df2729808b05) a [`formatWearableDayLabel`](../mobile/denni-prehled-wearables.md#symbol-0cd1f62c11cdddff), [`ouraPripojeniPotvrzeno`](../mobile/oura-pripojovaci-dlazdice.md#symbol-30b178da3a4272e0), [`DataSourcesApiClient.mergeResponseForKeys`](../mobile/zdroje-klient.md#symbol-a3143fc956d25709), [`DataSourcesApiClient.setIntents`](../mobile/zdroje-klient.md#symbol-2e203f77f7e1cf85) a [`DataSourcesApiClient.readCachedIntents`](../mobile/zdroje-klient.md#symbol-82b20c593c71c08c), [`garminPosledniKontaktText`](../mobile/garmin-parovani-stranka.md#symbol-ca6246e395784423), [`maskLluEmail`](../mobile/librelinkup-sluzba.md#symbol-dba32f079860fb66) a [`LibreLinkUpService.login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246); případ 5.17 kreslí [`OuraConnectionTile`](../mobile/oura-pripojovaci-dlazdice.md#symbol-8e87eaecb67512bc). Seznamy zdrojů skládá produkční parser [`DataSource.listFromResponse`](../mobile/zdroje-klient.md#symbol-8874a14ac7ef546f) (helper [`_zdroje`](#symbol-52a0d26a6ec27ffc)) a denní odpovědi [`WearableDailyResponse.fromJson`](../mobile/denni-wearables.md#symbol-23da45707c10dc85) (helper [`_den`](#symbol-e044f550f5e16e36)). Hlavička ř. 5–6 tvrdí, že každý test na kódu před V4-C spadne a proč, je u testu; u části případů poznámka chybí (FIND-D3-2012). Poznámky „🪤 Dnes“ jsou historie. Syntetické e-mailové adresy a heslo se neopisují.

### Dohledatelné test cases

<a id="symbol-9f91c2e868b909c4"></a>
#### 5.1 Bez známého výchozího stavu odejde jen zaškrtnutý Garmin

**ID:** `SYMBOL-9f91c2e868b909c4` · **Volání `test`:** ř. 175 · **Callback:** `176–189` · **Skupina:** [`main.@group:1`](#symbol-9a44f04f278d8c7e) · **Původní název:** `⭐ zaškrtnu jen Garmin ⇒ odejde JEN Garmin (Oura/HC se nepřepíšou)`

**Příprava:** `changesToSend` s klíči Garmin, Oura a Health Connect, prázdným výchozím stavem, zaškrtnutým Garminem, `touched` true, `baselineKnown` false a `touchedKeys` jen Garmin.

**Požadovaný assert contract:** Výsledek je přesně `{garmin: use}`; Oura ani Health Connect neodejdou.

**Meze:** Jen jeden dotčený klíč; komentář ř. 177–178 („🪤 Dnes“) je historie. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-046914b2f9e00c3b"></a>
#### 5.2 Volba „Nic z toho“ platí i bez výchozího stavu

**ID:** `SYMBOL-046914b2f9e00c3b` · **Volání `test`:** ř. 191 · **Callback:** `191–201` · **Skupina:** [`main.@group:1`](#symbol-9a44f04f278d8c7e) · **Původní název:** `„Nic z toho" je výslovný výrok ⇒ platí i bez výchozího stavu`

**Příprava:** `changesToSend` s klíči Garmin a Oura, prázdným výchozím stavem, nic nezaškrtnuto, `none` true, `touched` true, `baselineKnown` false.

**Požadovaný assert contract:** Výsledek je `{garmin: dont_use, oura: dont_use}`.

**Meze:** Jen klíče Garmin a Oura bez Health Connect. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-2661806bc42a77de"></a>
#### 5.3 Se známým výchozím stavem platí, že nezaškrtnuté znamená „nemám“

**ID:** `SYMBOL-2661806bc42a77de` · **Volání `test`:** ř. 203 · **Callback:** `203–214` · **Skupina:** [`main.@group:1`](#symbol-9a44f04f278d8c7e) · **Původní název:** `pojistka: se ZNÁMÝM výchozím stavem platí dosavadní pravidlo`

**Příprava:** `changesToSend` s klíči Garmin a Oura, prázdným výchozím stavem, zaškrtnutým Garminem, `touched` true a `touchedKeys` Garmin; `baselineKnown` se nepředává (výchozí hodnota).

**Požadovaný assert contract:** Výsledek je `{garmin: use, oura: dont_use}`.

**Meze:** Že výchozí hodnota `baselineKnown` je „známý stav“, plyne z názvu a komentáře ř. 204; výchozí hodnotu parametru případ přímo nečte. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-dd597d69f3294604"></a>
#### 5.4 Odškrtnutí a nové zaškrtnutí během čekajícího uložení pošle po potvrzení druhý PUT `use`

**ID:** `SYMBOL-dd597d69f3294604` · **Volání `test`:** ř. 219 · **Callback:** `219–270` · **Skupina:** [`main.@group:2`](#symbol-86f820deee5924d1) · **Původní název:** `` ⭐ po potvrzení prvního PUT odejde druhý PUT `use` ``

**Příprava:** Výchozí stav `{garmin: use}`, nic nezaškrtnuto; lokální funkce [`main.@group:2.@test:1.rozdil`](#symbol-b57e7f90058b96d7) počítá změny přes `changesToSend`. `WearablesSaveSerializer` s odesláním, které změny zapíše, čeká na vlastní Completer a po úspěchu promítne změny do výchozího stavu. První `run()` se nechá čekat, pak se Garmin znovu zaškrtne a zavolá se druhé `run()`.

**Požadovaný assert contract:** Po prvním spuštění odešlo `{garmin: dont_use}`; druhé `run()` za čekajícího PUT nic neodeslalo. Po potvrzení prvního PUT odešel druhý `{garmin: use}`; po jeho potvrzení je ve výchozím stavu `use`.

**Meze:** Odklad před uložením se tu nezkouší (`run()` se volá přímo). Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md), [CALC-WIZARD-WEARABLE-SAVE-ORDER](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-9fbf8bfec9a05e5e"></a>
#### 5.5 Stejný rozdíl po úspěšném odeslání nespustí smyčku

**ID:** `SYMBOL-9fbf8bfec9a05e5e` · **Volání `test`:** ř. 272 · **Callback:** `272–283` · **Skupina:** [`main.@group:2`](#symbol-86f820deee5924d1) · **Původní název:** `server změnu nepřijal (stejný rozdíl znovu) ⇒ žádná smyčka`

**Příprava:** `WearablesSaveSerializer` s výpočtem změn, který vždy vrátí `{oura: use}`, a odesláním, které počítá volání a vrátí true.

**Požadovaný assert contract:** Po `run()` se odeslání zavolalo právě jednou.

**Meze:** Strop kol (`maxRounds`) se nezkouší. Vazba: [CALC-WIZARD-WEARABLE-SAVE-ORDER](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-f160b989e084232e"></a>
#### 5.6 Odpověď uložení z doby před odhlášením se nezapíše

**ID:** `SYMBOL-f160b989e084232e` · **Volání `test`:** ř. 288 · **Callback:** `289–306` · **Skupina:** [`main.@group:3`](#symbol-a37a1dc660ea36ae) · **Původní název:** `⭐ odpověď z doby před clear() se NEZAPÍŠE (další účet nic nezdědí)`

**Příprava:** Generace cache se zachytí, `cache.clear()`, pak `applyResponse` s odpovědí `{garmin: dont_use}` a starou generací.

**Požadovaný assert contract:** `applyResponse` vrátí false; cache nemá data, Garmin není „nepoužívat“ a v SharedPreferences pod `PrefKeys.dataSourceIntentsCache` nic není.

**Meze:** Přepnutí účtu se simuluje jen voláním `clear()`; skutečné odhlášení se nezkouší. Vazba: cache záměrů zdrojů (`WearableIntentCache`) nemá vlastní CALC kartu; [CALC-WIZARD-WEARABLE-SAVE-ORDER](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) popisuje ukládací smyčku průvodce, kterou případ nevolá.

<a id="symbol-59b489b979f7731a"></a>
#### 5.7 Odpověď se stejnou generací se zapíše

**ID:** `SYMBOL-59b489b979f7731a` · **Volání `test`:** ř. 308 · **Callback:** `308–316` · **Skupina:** [`main.@group:3`](#symbol-a37a1dc660ea36ae) · **Původní název:** `stejný účet ⇒ zapíše se normálně`

**Příprava:** `applyResponse` s odpovědí `{oura: pause}` a aktuální generací cache.

**Požadovaný assert contract:** `applyResponse` vrátí true a Oura je pozastavená (`isPaused`).

**Meze:** Zápis do SharedPreferences se tu nekontroluje. Vazba: cache záměrů zdrojů (`WearableIntentCache`) nemá vlastní CALC kartu; [CALC-WIZARD-WEARABLE-SAVE-ORDER](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) popisuje ukládací smyčku průvodce, kterou případ nevolá.

<a id="symbol-45ddb9b088de9f42"></a>
#### 5.8 K průměru SpO₂ z Oury se nepřipíše počet měření z Garminu

**ID:** `SYMBOL-45ddb9b088de9f42` · **Volání `test`:** ř. 321 · **Callback:** `322–337` · **Skupina:** [`main.@group:4`](#symbol-e08395407e00126a) · **Původní název:** `⭐ k Oura průměru se NEPŘIPÍŠE Garmin počet; počet má vlastní řádek`

**Příprava:** `WearableDailyView.fromResponse` nad dnem z [`_den`](#symbol-e044f550f5e16e36) s průměrem SpO₂ 96.0 z Oury a počtem měření 1 z Garminu (obojí z [`_v`](#symbol-aff07f52b7b34ce8)).

**Požadovaný assert contract:** Poznámka řádku průměru neobsahuje „Počet měření“ a obsahuje „Oura“; řádek počtu má zdroj `garmin` a text `1`.

**Meze:** Jiné metriky a pořadí skupin se nekontrolují. Komentář ř. 331 („🪤 Dnes“) je historie. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-493a63b272dbe155"></a>
#### 5.9 Se stejným zdrojem zůstane počet měření u průměru

**ID:** `SYMBOL-493a63b272dbe155` · **Volání `test`:** ř. 339 · **Callback:** `339–355` · **Skupina:** [`main.@group:4`](#symbol-e08395407e00126a) · **Původní název:** `pojistka: stejný zdroj ⇒ počet dál u průměru`

**Příprava:** Den s průměrem SpO₂ 94.0 a počtem 128 měření, obojí z Garminu.

**Požadovaný assert contract:** Poznámka průměru obsahuje `128` a samostatný řádek počtu měření chybí.

**Meze:** Jen zdroj Garmin. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-499cc0bde49d041b"></a>
#### 5.10 Den jarní změny času viděný druhý den ráno je „včera“

**ID:** `SYMBOL-499cc0bde49d041b` · **Volání `test`:** ř. 360 · **Callback:** `360–373` · **Skupina:** [`main.@group:5`](#symbol-acc2dac6aff12de1) · **Původní název:** `⭐ 29. 3. (jarní změna času) viděno 30. 3. ⇒ „včera", ne „dnes"`

**Příprava:** `formatWearableDayLabel` v češtině pro 29. 3. 2026 při „teď“ 30. 3. 2026 v 8:00.

**Požadovaný assert contract:** Vrátí `včera`.

**Meze:** Komentář ř. 363–364: na stroji bez změny času (UTC) případ prošel i dřív; zóna stroje se nenastavuje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-8597eed5f4febb26"></a>
#### 5.11 Den před půlnocí viděný po půlnoci je „včera“

**ID:** `SYMBOL-8597eed5f4febb26` · **Volání `test`:** ř. 375 · **Callback:** `375–384` · **Skupina:** [`main.@group:5`](#symbol-acc2dac6aff12de1) · **Původní název:** `23:59 vs 00:01 ⇒ rozdíl jeden den`

**Příprava:** `formatWearableDayLabel` pro 25. 9. 2026 23:59 při „teď“ 26. 9. 2026 0:01.

**Požadovaný assert contract:** Vrátí `včera`.

**Meze:** Jen tato hranice půlnoci. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-33df2acc51cf553c"></a>
#### 5.12 Den podzimní změny času je stále „včera“

**ID:** `SYMBOL-33df2acc51cf553c` · **Volání `test`:** ř. 386 · **Callback:** `386–395` · **Skupina:** [`main.@group:5`](#symbol-acc2dac6aff12de1) · **Původní název:** `podzimní změna času (25 h) ⇒ pořád „včera"`

**Příprava:** `formatWearableDayLabel` pro 25. 10. 2026 při „teď“ 26. 10. 2026 v 8:00.

**Požadovaný assert contract:** Vrátí `včera`.

**Meze:** Zóna stroje se nenastavuje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-e234172da3e07b3a"></a>
#### 5.13 Připojení se `needs_reconnect` se nepotvrdí

**ID:** `SYMBOL-e234172da3e07b3a` · **Volání `test`:** ř. 408 · **Callback:** `408–411` · **Skupina:** [`main.@group:6`](#symbol-ae9ebc73c30a3648) · **Původní název:** `⭐ server hlásí connected + needs_reconnect ⇒ NEpotvrzeno`

**Příprava:** `ouraPripojeniPotvrzeno` s mrtvým stavem skupiny (připojeno, `needsReconnect` true) jako `ted` a jednou s ním i jako `pred`, jednou s `pred` null.

**Požadovaný assert contract:** Každé volání vrátí false.

**Meze:** Jen stav s `needsReconnect`. Vazba: [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation).

<a id="symbol-41546575fe69c085"></a>
#### 5.14 Mrtvé spojení, které ožilo s novým tokenem, se potvrdí

**ID:** `SYMBOL-41546575fe69c085` · **Volání `test`:** ř. 413 · **Callback:** `413–415` · **Skupina:** [`main.@group:6`](#symbol-ae9ebc73c30a3648) · **Původní název:** `mrtvé spojení ožilo (nový token) ⇒ potvrzeno`

**Příprava:** `ouraPripojeniPotvrzeno` s `pred` mrtvým stavem a `ted` zdravým stavem `_zdravaOura`.

**Požadovaný assert contract:** Vrátí true.

**Meze:** Jen tento přechod stavů. Vazba: [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation).

<a id="symbol-1cb513f636d07a82"></a>
#### 5.15 Po „Znovu udělit SpO2“ nezměněný starý stav potvrzení nedá

**ID:** `SYMBOL-1cb513f636d07a82` · **Volání `test`:** ř. 417 · **Callback:** `417–428` · **Skupina:** [`main.@group:6`](#symbol-ae9ebc73c30a3648) · **Původní název:** `„Znovu udělit SpO2": starý stav beze změny ⇒ NEpotvrzeno`

**Příprava:** Stav bez SpO₂ (připojeno, rozsah jen `daily`, `spo2Authorized` false) jako `pred` i `ted`, pak se zdravým stavem jako `ted`.

**Požadovaný assert contract:** Stejný stav vrátí false, přechod na zdravý stav true.

**Meze:** Komentář ř. 425 („🪤 Dnes“) je historie. Vazba: [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation).

<a id="symbol-45d758e8a18024fa"></a>
#### 5.16 Bez předchozího připojení stačí zdravé připojení

**ID:** `SYMBOL-45d758e8a18024fa` · **Volání `test`:** ř. 430 · **Callback:** `430–436` · **Skupina:** [`main.@group:6`](#symbol-ae9ebc73c30a3648) · **Původní název:** `dosud nepřipojeno ⇒ stačí zdravé připojení`

**Příprava:** `ouraPripojeniPotvrzeno` s `pred` null a zdravým stavem, pak s prázdným `OuraStatus()`.

**Požadovaný assert contract:** Zdravý stav vrátí true, prázdný stav false.

**Meze:** Jen tyto stavy. Vazba: [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation).

<a id="symbol-f490fd8f3857f559"></a>
#### 5.17 Když selže načtení stavu po zdravém stavu, dlaždice Oury ukáže „stav neznámý“

**ID:** `SYMBOL-f490fd8f3857f559` · **Volání `testWidgets`:** ř. 438 · **Callback:** `439–475` · **Skupina:** [`main.@group:6`](#symbol-ae9ebc73c30a3648) · **Původní název:** `⭐ GET selže po zdravém stavu ⇒ vidět „stav neznámý"`

**Příprava:** Do GetIt se zaregistruje [`_FakeOura`](#symbol-aba7c635fd65d1cd) se stavy zdravý a výjimka; po případu se odregistruje (úklid `addTearDown`). Dlaždice se nakreslí a klepne se na „Synchronizovat“.

**Požadovaný assert contract:** Nejdřív je vidět „✅ Připojeno“ a žádný text s „nepodařilo zjistit“; po synchronizaci a dalším načtení je text s „nepodařilo zjistit“ vidět právě jednou.

**Meze:** Dlaždice je bez lokalizace (bez `locale`). Komentář ř. 469 („🪤 Dnes“) je historie. Vazba: [CALC-OURA-TILE-STATE](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-tile-state), [CALC-OURA-CONNECTION-CONFIRMATION](../../technika/oura-pripojeni-v-mobilu.md#calc-oura-connection-confirmation).

<a id="symbol-c0c6bb5f7c6e01d9"></a>
#### 5.18 Přeházené odpovědi rychlých změn A a B v hubu nevrátí Ouru na `use`

**ID:** `SYMBOL-c0c6bb5f7c6e01d9` · **Volání `test`:** ř. 480 · **Callback:** `480–498` · **Skupina:** [`main.@group:7`](#symbol-800c92aa9b2399ca) · **Původní název:** `⭐ UI: odpověď B před A ⇒ výsledek pause/pause`

**Příprava:** Optimistický stav z [`_zdroje`](#symbol-52a0d26a6ec27ffc) `{garmin: pause, oura: pause}`; `mergeResponseForKeys` nejdřív s odpovědí B (obojí pause) pro klíč Oura, pak s pozdní odpovědí A (Garmin pause, Oura use) pro klíč Garmin.

**Požadovaný assert contract:** Záměry výsledku z [`_zamery`](#symbol-7cff5ea225632c83) jsou `{garmin: pause, oura: pause}`.

**Meze:** Komentář ř. 496 („🪤 Dnes“) je historie. Vazba: slučování odpovědí a cache klienta zdrojů dat (`DataSourcesApiClient`) nemá vlastní CALC kartu.

<a id="symbol-7b460ed1e9586aa5"></a>
#### 5.19 Pozdní odpověď A nepřepíše Ouru v cache klienta

**ID:** `SYMBOL-7b460ed1e9586aa5` · **Volání `test`:** ř. 500 · **Callback:** `500–526` · **Skupina:** [`main.@group:7`](#symbol-800c92aa9b2399ca) · **Původní název:** `⭐ cache klienta: pozdní odpověď A nepřepíše Ouru`

**Příprava:** Klient zdrojů nad Dio se [`_OdlozenyServer`](#symbol-588f6b152676fcd2); `setIntents` pro Garmin (A) a pro Ouru (B), na zachycení požadavků čeká [`_dokud`](#symbol-4fce89e33a4f068a). Nejdřív se dokončí odpověď B (obojí pause), pak A (Oura use).

**Požadovaný assert contract:** Server zachytil právě 2 požadavky; `readCachedIntents` vrátí `{garmin: pause, oura: pause}`.

**Meze:** Komentář ř. 521 („🪤 Dnes“) je historie. Vazba: slučování odpovědí a cache klienta zdrojů dat (`DataSourcesApiClient`) nemá vlastní CALC kartu.

<a id="symbol-f98d78bb126c4be8"></a>
#### 5.20 Text posledního kontaktu Garminu říká „ozvalo se“, ne „poslalo data“

**ID:** `SYMBOL-f98d78bb126c4be8` · **Volání `test`:** ř. 531 · **Callback:** `531–544` · **Skupina:** [`main.@group:8`](#symbol-a2beff50374b4a0e) · **Původní název:** `⭐ text říká „ozvalo se", ne „poslalo data"`

**Příprava:** `garminPosledniKontaktText` s kontaktem před 4 minutami, s null a s kontaktem rovným „teď“ (26. 9. 2026 12:00).

**Požadovaný assert contract:** Vrátí „Naposledy se ozvalo před 4 min“ (bez „poslalo data“), pro null „Zatím se neozvalo“ a pro stejný čas „Naposledy se ozvalo právě teď“.

**Meze:** Hodiny a dny se nezkouší. Vazba: [CALC-GARMIN-MOBILE-LAST-CONTACT](../../technika/garmin-parovani-mobil.md#last-contact).

<a id="symbol-ea283c6cb3c0b49f"></a>
#### 5.21 Krátký, prázdný i e-mail bez zavináče se zamaskuje bez pádu

**ID:** `SYMBOL-ea283c6cb3c0b49f` · **Volání `test`:** ř. 549 · **Callback:** `549–555` · **Skupina:** [`main.@group:9`](#symbol-bab964d663169a43) · **Původní název:** `⭐ krátký, prázdný i bez „@" se zamaskuje bez pádu`

**Příprava:** `maskLluEmail` nad syntetickými vstupy: krátká adresa s jednopísmenným jménem a doménou s koncovkou, krátká adresa bez koncovky, prázdný text, text bez zavináče a delší adresa.

**Požadovaný assert contract:** Výsledky jsou: místo jména hvězdičky a z domény jen první znak s hvězdičkami (s koncovkou, pokud ji adresa má); pro prázdný text `(prázdný e-mail)`; pro text bez zavináče `***`; u delší adresy počáteční znaky jména, hvězdičky a první znak domény s koncovkou.

**Meze:** Syntetické adresy ani výsledky s nimi se na stránce neopisují. Vazba: maskování e-mailu LibreLinkUp (`maskLluEmail`) nemá vlastní CALC kartu; přijatá reference ho vede jako symbol služby LibreLinkUp.

<a id="symbol-0e6fb53f628bf62f"></a>
#### 5.22 Zamaskovaný e-mail nikdy neobsahuje celý e-mail ani jméno před zavináčem

**ID:** `SYMBOL-0e6fb53f628bf62f` · **Volání `test`:** ř. 557 · **Callback:** `557–568` · **Skupina:** [`main.@group:9`](#symbol-bab964d663169a43) · **Původní název:** `⭐ e-mail není NIKDY celý (ani jeho část před „@" u krátkých)`

**Příprava:** Smyčka přes syntetické adresy různé délky (včetně krátkých bez koncovky).

**Požadovaný assert contract:** Pro každou adresu maska neobsahuje celou adresu a nezačíná částí před zavináčem.

**Meze:** Jen tyto adresy; syntetické adresy se neopisují. Vazba: maskování e-mailu LibreLinkUp (`maskLluEmail`) nemá vlastní CALC kartu; přijatá reference ho vede jako symbol služby LibreLinkUp.

<a id="symbol-33f65c1ccfaee718"></a>
#### 5.23 Přihlášení s krátkou syntetickou adresou nespadne a vrátí false

**ID:** `SYMBOL-33f65c1ccfaee718` · **Volání `test`:** ř. 570 · **Callback:** `570–580` · **Skupina:** [`main.@group:9`](#symbol-bab964d663169a43) · **Původní název:** `⭐ přihlášení s „«redigováno sha256:bce651b6a42b»" nespadne — vrátí false`

**Příprava:** Služba LibreLinkUp nad Dio s adaptérem [`_Abbott401`](#symbol-58d6dfafaf6a5c38) (přihlášení vždy 401); `login` s krátkou syntetickou adresou a syntetickým heslem.

**Požadovaný assert contract:** `login` vrátí false a historie logu služby adresu neobsahuje.

**Meze:** Komentář ř. 576 („🪤 Dnes“) je historie. Že se formulář „netočí donekonečna“ (komentář ř. 571), případ nekreslí. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova).

<a id="symbol-58ece57e09b246b9"></a>
#### 5.24 Text bez zavináče při přihlášení dá jen false a v logu není

**ID:** `SYMBOL-58ece57e09b246b9` · **Volání `test`:** ř. 582 · **Callback:** `582–590` · **Skupina:** [`main.@group:9`](#symbol-bab964d663169a43) · **Původní název:** `text bez „@" ⇒ taky jen false, e-mail v logu není`

**Příprava:** Stejná služba; `login` s textem `bez-zavinace` a syntetickým heslem.

**Požadovaný assert contract:** `login` vrátí false a historie logu text `bez-zavinace` neobsahuje.

**Meze:** Jen odpověď 401. Vazba: [CALC-CGM-LLU-RELOGIN](../../technika/cgm-pristup-a-llu.md#llu-obnova).

### Vlastní pomocné definice a registrace

<a id="symbol-52a0d26a6ec27ffc"></a>
#### `_zdroje`

**ID:** `SYMBOL-52a0d26a6ec27ffc` · **Umístění:** `38–45` · **Role:** pomocná definice

Doc komentář na ř. 38, deklarace na ř. 39. Z mapy klíč → záměr složí odpověď serveru se seznamem `sources` a převede ji produkčním parserem `DataSource.listFromResponse`. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 5.18).

<a id="symbol-06e69541bf1a7e2c"></a>
#### `_telo`

**ID:** `SYMBOL-06e69541bf1a7e2c` · **Umístění:** `47–52` · **Role:** pomocná definice

Složí tělo odpovědi se seznamem `sources` (klíč, popisek a záměr) bez parseru. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 5.6, 5.7, 5.19).

<a id="symbol-7cff5ea225632c83"></a>
#### `_zamery`

**ID:** `SYMBOL-7cff5ea225632c83` · **Umístění:** `54–56` · **Role:** pomocná definice

Převede seznam zdrojů zpět na mapu klíč → drátová hodnota záměru. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 5.18).

<a id="symbol-aff07f52b7b34ce8"></a>
#### `_v`

**ID:** `SYMBOL-aff07f52b7b34ce8` · **Umístění:** `58–62` · **Role:** pomocná definice

Vrátí mapu metriky s hodnotou, zdrojem a popiskem zdroje. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 5.8, 5.9).

<a id="symbol-e044f550f5e16e36"></a>
#### `_den`

**ID:** `SYMBOL-e044f550f5e16e36` · **Umístění:** `64–72` · **Role:** pomocná definice

Složí odpověď s jediným dnem 25. 9. 2026 a předanými metrikami a převede ji přes `WearableDailyResponse.fromJson`. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 5.8, 5.9).

<a id="symbol-588f6b152676fcd2"></a>
#### `_OdlozenyServer`

**ID:** `SYMBOL-588f6b152676fcd2` · **Umístění:** `74–102` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 74–75, deklarace na ř. 76. Falešný `HttpClientAdapter`: požadavek zapíše do `pozadavky`, vytvoří Completer v `odpovedi` a odpoví až po jeho dokončení (řízené pořadí odpovědí). Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 5.19).

<a id="symbol-c62d9f1b91793765"></a>
#### `_OdlozenyServer.fetch`

**ID:** `SYMBOL-c62d9f1b91793765` · **Umístění:** `81–98` · **Role:** člen třídy · **Vlastník:** [`_OdlozenyServer`](#symbol-588f6b152676fcd2)

Zapíše požadavek, přidá Completer, počká na jeho mapu a vrátí ji jako JSON se stavem 200.

<a id="symbol-d86abc363bec9518"></a>
#### `_OdlozenyServer.close`

**ID:** `SYMBOL-d86abc363bec9518` · **Umístění:** `100–101` · **Role:** člen třídy · **Vlastník:** [`_OdlozenyServer`](#symbol-588f6b152676fcd2)

Prázdná implementace zavření adaptéru.

<a id="symbol-58d6dfafaf6a5c38"></a>
#### `_Abbott401`

**ID:** `SYMBOL-58d6dfafaf6a5c38` · **Umístění:** `104–122` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 104, deklarace na ř. 105. Falešný `HttpClientAdapter`, který na libovolný požadavek vrátí stav 401 s tělem `{"status":2}`. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 5.23, 5.24).

<a id="symbol-1cb4c5839963b6fb"></a>
#### `_Abbott401.fetch`

**ID:** `SYMBOL-1cb4c5839963b6fb` · **Umístění:** `106–118` · **Role:** člen třídy · **Vlastník:** [`_Abbott401`](#symbol-58d6dfafaf6a5c38)

Vrátí odpověď 401 s JSON tělem `{"status":2}`.

<a id="symbol-f948d1882f7a3dda"></a>
#### `_Abbott401.close`

**ID:** `SYMBOL-f948d1882f7a3dda` · **Umístění:** `120–121` · **Role:** člen třídy · **Vlastník:** [`_Abbott401`](#symbol-58d6dfafaf6a5c38)

Prázdná implementace zavření adaptéru.

<a id="symbol-aba7c635fd65d1cd"></a>
#### `_FakeOura`

**ID:** `SYMBOL-aba7c635fd65d1cd` · **Umístění:** `124–147` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 124–125, deklarace na ř. 126. Náhrada `OuraApiClient`: stavy vydává postupně ze seznamu, null znamená výjimku (server neodpověděl). Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 5.17).

<a id="symbol-3a23873877e538b7"></a>
#### `_FakeOura.new`

**ID:** `SYMBOL-3a23873877e538b7` · **Umístění:** `127` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeOura`](#symbol-aba7c635fd65d1cd)

Konstruktor uloží seznam stavů.

<a id="symbol-e15382ac95e4e6aa"></a>
#### `_FakeOura.getStatus`

**ID:** `SYMBOL-e15382ac95e4e6aa` · **Umístění:** `132–138` · **Role:** člen třídy · **Vlastník:** [`_FakeOura`](#symbol-aba7c635fd65d1cd)

Vezme stav na aktuálním indexu (za koncem seznamu poslední), index zvýší; null vyhodí jako `StateError`, jinak stav vrátí.

<a id="symbol-dae9b7afbdb4897c"></a>
#### `_FakeOura.triggerSync`

**ID:** `SYMBOL-dae9b7afbdb4897c` · **Umístění:** `140–142` · **Role:** člen třídy · **Vlastník:** [`_FakeOura`](#symbol-aba7c635fd65d1cd)

Vrátí `OuraSyncResult` se stavem `completed`.

<a id="symbol-bb4ec695fa41234b"></a>
#### `_FakeOura.noSuchMethod`

**ID:** `SYMBOL-bb4ec695fa41234b` · **Umístění:** `144–146` · **Role:** člen třídy · **Vlastník:** [`_FakeOura`](#symbol-aba7c635fd65d1cd)

Doc komentář na ř. 144, deklarace s anotací na ř. 145. Ostatní metody předá výchozímu `noSuchMethod` (test je nepotřebuje).

<a id="symbol-4fce89e33a4f068a"></a>
#### `_dokud`

**ID:** `SYMBOL-4fce89e33a4f068a` · **Umístění:** `149–155` · **Role:** pomocná definice

Doc komentář na ř. 149–150, deklarace na ř. 151. Nejvýš 50 kol čeká na nulové zpoždění, dokud předaná podmínka neplatí. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 5.19).

<a id="symbol-dd8176fe7954f81d"></a>
#### `main`

**ID:** `SYMBOL-dd8176fe7954f81d` · **Umístění:** `165–592` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru. Hlavička ř. 5–6 před ním tvrdí, že testy na kódu před V4-C spadnou a proč, je u testu; poznámku „🪤 Dnes“ ale má jen část případů (seznam u FIND-D3-2012) a komentář ř. 363–364 u případu 5.10 uvádí, že v UTC prošel i dřív. Platí kód (FIND-D3-2012). Lokální `void main()` registruje `setUp` a 9 skupin; volajícím je testovací framework.

<a id="symbol-d56a4c46ed887f8d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d56a4c46ed887f8d` · **Volání:** ř. 168 · **Umístění:** `168–171` · **Role:** registrační kořen

Před každým případem vymaže SharedPreferences a vynuluje cache záměrů (`WearableIntentCache.instance.debugSet(null)`).

<a id="symbol-9a44f04f278d8c7e"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9a44f04f278d8c7e` · **Volání:** ř. 174 · **Umístění:** `174–215` · **Role:** registrační kořen

Skupina `WST02 — výchozí stav ještě nepřišel` registruje 3 případy (č. 5.1, 5.2, 5.3).

<a id="symbol-86f820deee5924d1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-86f820deee5924d1` · **Volání:** ř. 218 · **Umístění:** `218–284` · **Role:** registrační kořen

Skupina `WST03 — odškrtnout a hned zase zaškrtnout během ukládání` registruje 2 případy (č. 5.4, 5.5).

<a id="symbol-b57e7f90058b96d7"></a>
#### `main.@group:2.@test:1.rozdil`

**ID:** `SYMBOL-b57e7f90058b96d7` · **Umístění:** `223–229` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:2.@test:1`](#symbol-dd597d69f3294604)

Lokální funkce případu 5.4: spočítá změny přes `WearablesStepLogic.changesToSend` nad aktuálním výchozím stavem a zaškrtnutím (klíč Garmin, `touched` true). Případ ji předává jako `computeChanges` na ř. 234.

<a id="symbol-a37a1dc660ea36ae"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a37a1dc660ea36ae` · **Volání:** ř. 287 · **Umístění:** `287–317` · **Role:** registrační kořen

Skupina `WST04 — odhlášení během čekajícího uložení` registruje 2 případy (č. 5.6, 5.7).

<a id="symbol-e08395407e00126a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-e08395407e00126a` · **Volání:** ř. 320 · **Umístění:** `320–356` · **Role:** registrační kořen

Skupina `WST05 — SpO₂: průměr z Oury, počet z Garminu` registruje 2 případy (č. 5.8, 5.9).

<a id="symbol-acc2dac6aff12de1"></a>
#### `main.@group:5`

**ID:** `SYMBOL-acc2dac6aff12de1` · **Volání:** ř. 359 · **Umístění:** `359–396` · **Role:** registrační kořen

Skupina `WST06 — popisek dne přes změnu času` registruje 3 případy (č. 5.10, 5.11, 5.12).

<a id="symbol-ae9ebc73c30a3648"></a>
#### `main.@group:6`

**ID:** `SYMBOL-ae9ebc73c30a3648` · **Volání:** ř. 399 · **Umístění:** `399–476` · **Role:** registrační kořen

Skupina `HUB01 — ověření připojení Oury po OAuth` registruje 5 případů (č. 5.13, 5.14, 5.15, 5.16, 5.17). Sdílený je mrtvý stav Oury (připojeno, `needsReconnect` true, expirace 1. 9. 2026).

<a id="symbol-800c92aa9b2399ca"></a>
#### `main.@group:7`

**ID:** `SYMBOL-800c92aa9b2399ca` · **Volání:** ř. 479 · **Umístění:** `479–527` · **Role:** registrační kořen

Skupina `HUB02 — dvě rychlé změny v hubu, odpovědi přeházené` registruje 2 případy (č. 5.18, 5.19).

<a id="symbol-a2beff50374b4a0e"></a>
#### `main.@group:8`

**ID:** `SYMBOL-a2beff50374b4a0e` · **Volání:** ř. 530 · **Umístění:** `530–545` · **Role:** registrační kořen

Skupina `HUB03 — hodinky se jen ozvaly, data neposlaly` registruje 1 případ (č. 5.20).

<a id="symbol-bab964d663169a43"></a>
#### `main.@group:9`

**ID:** `SYMBOL-bab964d663169a43` · **Volání:** ř. 548 · **Umístění:** `548–591` · **Role:** registrační kořen

Skupina `MCG03 — maskování e-mailu LibreLinkUp` registruje 4 případy (č. 5.21, 5.22, 5.23, 5.24).

## Modul 6: `quick_add_cubit_test.dart`

**Zdroj:** `mobile/test/presentation/quick_add_cubit_test.dart`

Modul ověřuje [`QuickAddCubit`](../mobile/rychle-pridani.md#symbol-47ac1a6356231df8) nad paměťovou databází Drift se skutečnými repozitáři jídel a jídelních událostí a frontou synchronizace. `setUp` naplní katalog přes [`MealRepositoryImpl.seedIfEmpty`](../mobile/katalog-jidel-repository.md#symbol-d2542499c4a563a4) a do GetIt zaregistruje atrapu `SyncService` ze sdíleného helperu `test/helpers/mock_sync_service.dart` (nečteno); komentář ř. 24–28 (M133) vysvětluje, proč. Případy volají [`QuickAddCubit.selectMeal`](../mobile/rychle-pridani.md#symbol-7e90757e2779fe1b), [`QuickAddCubit.save`](../mobile/rychle-pridani.md#symbol-af3a9072ab65d05c) a další metody kubitu; skupina 2 volá přímo [`MealEventRepositoryImpl.addMealEvent`](../mobile/jidelni-repozitar.md#symbol-bc50fb6beea111e3), [`MealEventDao.watchRecent`](../mobile/jidelni-udalosti-dao.md#symbol-840ca73edb96b270) (přes repozitář) a [`SyncQueueDao.watchPending`](../mobile/fronta-synchronizace.md#symbol-bcde3f5e2ad78c21). Uložení kubitu i přidání události ve skupině 2 zapisují přes repozitář do DAO jídelních událostí (podle přijaté reference [`MealEventRepositoryImpl.addMealEvent`](../mobile/jidelni-repozitar.md#symbol-bc50fb6beea111e3)), proto mají vazbu na kartu výběru a zápisu událostí. Na prvotní načtení kubitu případy čekají pevných 100 ms. Názvy případů jsou anglicky; český titulek je překlad s ohledem na to, co aserce opravdu ověřují.

### Dohledatelné test cases

<a id="symbol-f88111a2f1e10498"></a>
#### 6.1 Výchozí stav načte jídla a kategorie z databáze

**ID:** `SYMBOL-f88111a2f1e10498` · **Volání `test`:** ř. 45 · **Callback:** `45–55` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `initial state loads meals and categories from DB`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); čekání 100 ms.

**Požadovaný assert contract:** Seznamy jídel i kategorií nejsou prázdné, vybrané jídlo je null a stav je `QuickAddStatus.idle`.

**Meze:** Obsah katalogu se nekontroluje, jen neprázdnost. Čekání pevnou dobou závisí na rychlosti načtení. Vazba: stav kubitu rychlého přidání nemá CALC kartu pro výběr jídla a uložení; karta [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) pokrývá přepočet sacharidů a nabídku dávkové karty (`scaleCarbsGramsForBolus`, `vstupyKartyDavky`, `decideBolusOffer`), které kubit v těchto případech nevolá.

<a id="symbol-82c80dc13d6a6cee"></a>
#### 6.2 Výběr jídla převezme výchozí porci a jednotku

**ID:** `SYMBOL-82c80dc13d6a6cee` · **Volání `test`:** ř. 57 · **Callback:** `57–70` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `selectMeal updates state with meal defaults`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); `selectMeal` s prvním jídlem seznamu.

**Požadovaný assert contract:** Vybrané jídlo má stejné `id`; `portionValue` a `portionUnit` stavu se rovnají výchozím hodnotám jídla.

**Meze:** Jen první jídlo katalogu. Vazba: stav kubitu rychlého přidání nemá CALC kartu pro výběr jídla a uložení; karta [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) pokrývá přepočet sacharidů a nabídku dávkové karty (`scaleCarbsGramsForBolus`, `vstupyKartyDavky`, `decideBolusOffer`), které kubit v těchto případech nevolá.

<a id="symbol-61352abd77c339e2"></a>
#### 6.3 Uložení vytvoří jídelní událost a položku fronty synchronizace

**ID:** `SYMBOL-61352abd77c339e2` · **Volání `test`:** ř. 72 · **Callback:** `72–97` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `save creates meal event + sync_queue atomically`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); první jídlo, čas 24. 3. 2026 12:00, `save()`.

**Požadovaný assert contract:** Stav je `QuickAddStatus.saved`; `MealEventDao.getRecent(limit: 10)` vrátí právě 1 událost s názvem jídla a stavem synchronizace `pending`; fronta má právě 1 položku typu `meal_event` s operací `create`.

**Meze:** Slovo „atomically“ z názvu případ nedokládá: selhání jednoho ze zápisů se nezkouší. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-130994336c281e21"></a>
#### 6.4 Po úspěšném uložení se výběr jídla zruší

**ID:** `SYMBOL-130994336c281e21` · **Volání `test`:** ř. 99 · **Callback:** `99–110` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `save resets selectedMeal after success`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); první jídlo, čas 24. 3. 2026 12:00, `save()`.

**Požadovaný assert contract:** Vybrané jídlo je null.

**Meze:** Stav uložení se tu nekontroluje. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-b8d26a94fb9e0912"></a>
#### 6.5 Druhé uložení stejného jídla ve stejný čas se odmítne

**ID:** `SYMBOL-b8d26a94fb9e0912` · **Volání `test`:** ř. 112 · **Callback:** `112–136` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `duplicate submit is rejected`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); uložení prvního jídla v 24. 3. 2026 12:00, pak znovu výběr téhož jídla a času a druhé `save()`.

**Požadovaný assert contract:** Stav je `QuickAddStatus.error` se zprávou `duplicate`; `MealEventDao.getRecent(limit: 10)` vrátí právě 1 událost.

**Meze:** Jiný čas nebo jiné jídlo se nezkouší. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-1d170b41dd1a91e6"></a>
#### 6.6 Výběr kategorie nastaví vybranou kategorii a vypne oblíbené

**ID:** `SYMBOL-1d170b41dd1a91e6` · **Volání `test`:** ř. 138 · **Callback:** `138–153` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `selectCategory filters meals`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); `selectCategory` s ID první kategorie a čekání 100 ms.

**Požadovaný assert contract:** Seznam jídel před výběrem není prázdný; `selectedCategoryId` se rovná ID kategorie a `showFavorites` je false.

**Meze:** Že se jídla podle kategorie filtrují (název „filters meals“), případ nekontroluje: seznam jídel po výběru se neověřuje. Vazba: stav kubitu rychlého přidání nemá CALC kartu pro výběr jídla a uložení; karta [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) pokrývá přepočet sacharidů a nabídku dávkové karty (`scaleCarbsGramsForBolus`, `vstupyKartyDavky`, `decideBolusOffer`), které kubit v těchto případech nevolá.

<a id="symbol-fe0e859e7089c884"></a>
#### 6.7 Zrušení výběru vrátí výběr jídla

**ID:** `SYMBOL-fe0e859e7089c884` · **Volání `test`:** ř. 155 · **Callback:** `155–167` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `clearSelection resets to meal picker`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); `selectMeal` s prvním jídlem, pak `clearSelection()`.

**Požadovaný assert contract:** Po výběru jídlo není null; po zrušení je null a stav je `QuickAddStatus.idle`.

**Meze:** Ostatní pole stavu se nekontrolují. Vazba: stav kubitu rychlého přidání nemá CALC kartu pro výběr jídla a uložení; karta [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) pokrývá přepočet sacharidů a nabídku dávkové karty (`scaleCarbsGramsForBolus`, `vstupyKartyDavky`, `decideBolusOffer`), které kubit v těchto případech nevolá.

<a id="symbol-5d9d1be43cdb18a6"></a>
#### 6.8 Změna porce a poznámky se promítne do stavu

**ID:** `SYMBOL-5d9d1be43cdb18a6` · **Volání `test`:** ř. 169 · **Callback:** `169–180` · **Skupina:** [`main.@group:1`](#symbol-51ed0bd14f9905a7) · **Původní název:** `updatePortionValue and updateNote update state`

**Příprava:** Kubit z [`main.createCubit`](#symbol-1971ecec8071e643); `updatePortionValue(2.5)` a `updateNote('test note')`.

**Požadovaný assert contract:** `portionValue` je 2.5 a `note` je `test note`.

**Meze:** Meze porce se nezkouší. Vazba: stav kubitu rychlého přidání nemá CALC kartu pro výběr jídla a uložení; karta [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) pokrývá přepočet sacharidů a nabídku dávkové karty (`scaleCarbsGramsForBolus`, `vstupyKartyDavky`, `decideBolusOffer`), které kubit v těchto případech nevolá.

<a id="symbol-081ca1524b30f0f3"></a>
#### 6.9 Proud posledních událostí se po přidání jídelní události aktualizuje

**ID:** `SYMBOL-081ca1524b30f0f3` · **Volání `test`:** ř. 184 · **Callback:** `184–206` · **Skupina:** [`main.@group:2`](#symbol-02b19cb6d4ec2f10) · **Původní název:** `watchRecent stream updates after addMealEvent`

**Příprava:** Jídla z `db.mealDao.getAll()`; proud `mealEventRepo.watchRecent(limit: 10)`; přidání události přes `addMealEvent` (porce 1.0, jednotka `porce`, 24. 3. 2026 12:00).

**Požadovaný assert contract:** Katalog není prázdný; první hodnota proudu (`first`) je prázdná; po přidání vrátí nový odběr téhož proudu (znovu `first`) právě 1 událost s názvem jídla a stavem `pending`.

**Meze:** Pořadí a limit proudu se nezkouší. Že už otevřený odběr dostane aktualizaci (název „stream updates“), případ nedokládá: každé `first` je nový odběr. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-37c8e0ffcce84b1e"></a>
#### 6.10 Proud čekajících položek fronty odráží přidanou událost

**ID:** `SYMBOL-37c8e0ffcce84b1e` · **Volání `test`:** ř. 208 · **Callback:** `208–226` · **Skupina:** [`main.@group:2`](#symbol-02b19cb6d4ec2f10) · **Původní název:** `sync_queue watchPending reflects pending count`

**Příprava:** Proud `db.syncQueueDao.watchPending()`; přidání události přes `addMealEvent` (24. 3. 2026 13:00).

**Požadovaný assert contract:** První hodnota proudu (`first`) je prázdná; po přidání vrátí nový odběr téhož proudu (znovu `first`) právě 1 položku.

**Meze:** Typ a operace položky se tu nekontrolují; že už otevřený odběr dostane aktualizaci, případ nedokládá (každé `first` je nový odběr); proud fronty synchronizace vlastní CALC kartu nemá, vazba je přes zápis události. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

### Vlastní pomocné definice a registrace

<a id="symbol-af2286266971d971"></a>
#### `main`

**ID:** `SYMBOL-af2286266971d971` · **Umístění:** `13–228` · **Role:** registrační kořen

Registrační kořen se sdílenými proměnnými databáze a repozitářů jídel a jídelních událostí. Lokální `void main()` registruje `setUp`, `tearDown` a 2 skupiny a definuje lokální funkci [`main.createCubit`](#symbol-1971ecec8071e643); volajícím je testovací framework.

<a id="symbol-c497f12318bcaca7"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c497f12318bcaca7` · **Volání:** ř. 18 · **Umístění:** `18–31` · **Role:** registrační kořen

Před každým případem otevře paměťovou databázi, vytvoří repozitáře jídel a jídelních událostí, naplní katalog (`seedIfEmpty`), vyprázdní GetIt a zaregistruje atrapu `SyncService` (komentář ř. 24–28: bez ní by `save()` skončilo ve stavu `error`).

<a id="symbol-8ceba168d2d2c0e8"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-8ceba168d2d2c0e8` · **Volání:** ř. 33 · **Umístění:** `33–36` · **Role:** registrační kořen

Po každém případu vyprázdní GetIt a zavře databázi.

<a id="symbol-1971ecec8071e643"></a>
#### `main.createCubit`

**ID:** `SYMBOL-1971ecec8071e643` · **Umístění:** `38–42` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-af2286266971d971)

Vytvoří `QuickAddCubit` nad repozitáři jídel a jídelních událostí s uživatelem 1. Podle výskytu jména ve zdroji ho používá 8 z 10 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8).

<a id="symbol-51ed0bd14f9905a7"></a>
#### `main.@group:1`

**ID:** `SYMBOL-51ed0bd14f9905a7` · **Volání:** ř. 44 · **Umístění:** `44–181` · **Role:** registrační kořen

Skupina `QuickAddCubit` registruje 8 případů (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8).

<a id="symbol-02b19cb6d4ec2f10"></a>
#### `main.@group:2`

**ID:** `SYMBOL-02b19cb6d4ec2f10` · **Volání:** ř. 183 · **Umístění:** `183–227` · **Role:** registrační kořen

Skupina `Stream queries for UI refresh` registruje 2 případy (č. 6.9, 6.10).

## Modul 7: `rescue_dialog_test.dart`

**Zdroj:** `mobile/test/presentation/rescue_dialog_test.dart`

Modul ověřuje dialog záznamu léčby hypoglykémie [`RescueDialog`](../mobile/dialog-lecby-hypo.md#symbol-495437e5eb690140) nad paměťovou databází Drift: rychlou cestu „otevřít a klepnout na počet“, přepočet gramů z kusů podle katalogu a původ gramáže, „mimořádně jinou léčbu“ s volnými gramy, záznam bez množství, poznámku a pseudojednotky při prázdném katalogu. Katalog případy ukládají přes [`RescueCatalogService.save`](../mobile/katalog-lecby-hypo.md#symbol-2715ef1b4b6b39a3) (služba s atrapou API, která mlčí, a připojením hlášeným jako offline); uložené řádky čte helper [`main.saved`](#symbol-e8592f8766b3e207) přes [`RescueEventDao.getByTimeRange`](../mobile/lecba-hypo-dao.md#symbol-37990106ab69cf5a). Případ 7.6 otevírá dialog tlačítkem přes [`RescueDialog.show`](../mobile/dialog-lecby-hypo.md#symbol-2ccbf3cdfb7c7864) (helper [`_hostApp`](#symbol-4f22f4e0380a29b6)), případ 7.7 volá [`attachRescueNote`](../mobile/dialog-lecby-hypo.md#symbol-777950756b5ed7fb) a [`RescueEventDao.findByLocalId`](../mobile/lecba-hypo-dao.md#symbol-39b43bdbfb437634). Glykémie dialogu je 3.2 mmol/l, gramy sacharidů v g. Hlavička ř. 1–16 popisuje, co se hlídá; tvrzení o doplnění poznámky z potvrzení po uložení kód nedokládá (FIND-D3-2013). Komentáře „kdyby test neexistoval“ popisují záměr autora testu.

### Dohledatelné test cases

<a id="symbol-83287e8ee07c1d21"></a>
#### 7.1 Výchozí položka je předvybraná a klepnutí na počet rovnou uloží odhad gramů z katalogu

**ID:** `SYMBOL-83287e8ee07c1d21` · **Volání `testWidgets`:** ř. 136 · **Callback:** `137–163` · **Původní název:** `dvě klepnutí: výchozí položka je předvybraná, tap na počet uloží`

**Příprava:** Katalog s glukózovými tabletami (4 g na kus, neověřená gramáž, výchozí) a kostkou cukru (5 g); dialog z [`_app`](#symbol-be61ebfa44cccc36); klepnutí na tlačítko `3`.

**Požadovaný assert contract:** Tablety i kostka cukru jsou vidět. Uložen je právě 1 řádek: množství 3.0, jednotka `tableta`, 12.0 g, původ gramáže `catalog`, typ `glucose`, klíč položky `glucose_tablet` a stav `pending`.

**Meze:** Dialog se kreslí přímo (bez otevírání), takže počet klepnutí se tu jen předpokládá (komentář ř. 147). Synchronizace se nespouští. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-b35ce2887b5ba3ee"></a>
#### 7.2 Jiná položka přepočítá gramy podle vybraného kusu

**ID:** `SYMBOL-b35ce2887b5ba3ee` · **Volání `testWidgets`:** ř. 165 · **Callback:** `166–182` · **Původní název:** `jiná položka: gramy se přepočítají podle vybraného kusu`

**Příprava:** Stejný katalog; klepnutí na „Kostka cukru“ a pak na `2`.

**Požadovaný assert contract:** Uložený řádek má množství 2.0, 10.0 g, typ `sucrose` a klíč `sugar_cube`.

**Meze:** Původ gramáže se tu nekontroluje. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-d437cf1d46a72ff6"></a>
#### 7.3 „Mimořádně jiná léčba“ uloží volné gramy jako deklarované

**ID:** `SYMBOL-d437cf1d46a72ff6` · **Volání `testWidgets`:** ř. 184 · **Callback:** `185–220` · **Původní název:** `mimořádně jiná léčba: volné gramy se uloží jako „declared"`

**Příprava:** Katalog jen s tabletami; klepnutí na „Mimořádně jiná léčba“, do pole „Sacharidů celkem (g)“ `18`, volba „Směs (med, džus)“ a „Uložit“.

**Požadovaný assert contract:** Uložený řádek má 18.0 g, původ `declared`, typ `mixed`, klíč položky null a množství null.

**Meze:** Přepočet z katalogu se tu nevolá, proto bez vazby na kartu gramáže rescue; meze pole gramů se nezkouší. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-45c5f5ac8e627c5b"></a>
#### 7.4 Léčbu jde zaznamenat i bez množství

**ID:** `SYMBOL-45c5f5ac8e627c5b` · **Volání `testWidgets`:** ř. 222 · **Callback:** `222–235` · **Původní název:** `jde zaznamenat i „jen tak" a doplnit později`

**Příprava:** Katalog jen s tabletami; klepnutí na „Zaznamenat bez množství“.

**Požadovaný assert contract:** Uložený řádek má množství null, gramy null a stav `pending`.

**Meze:** „Doplnit později“ z názvu se nezkouší. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-c8f0611ae1466ef6"></a>
#### 7.5 Poznámku jde napsat před uložením a klepnutí na počet ji uloží

**ID:** `SYMBOL-c8f0611ae1466ef6` · **Volání `testWidgets`:** ř. 237 · **Callback:** `238–263` · **Původní název:** `poznámku jde napsat PŘED uložením — klepnutí na počet ji uloží`

**Příprava:** Katalog jen s tabletami; pole „Poznámka (nepovinné)“ je vidět; poznámka „džus, po zápase“ a klepnutí na `2`.

**Požadovaný assert contract:** Pole poznámky je vidět právě jednou; uložený řádek má tuto poznámku a množství 2.0.

**Meze:** Komentáře ř. 239–250 popisují regresi a rozhodnutí majitele; jde o historii. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-d875e42a3dbb75be"></a>
#### 7.6 Rychlá cesta zůstává otevřít a klepnout na počet a dialog se zavře

**ID:** `SYMBOL-d875e42a3dbb75be` · **Volání `testWidgets`:** ř. 265 · **Callback:** `266–288` · **Původní název:** `rychlá cesta jsou pořád DVĚ KLEPNUTÍ a nic nezdržuje`

**Příprava:** Katalog jen s tabletami; aplikace z [`_hostApp`](#symbol-4f22f4e0380a29b6); klepnutí na „Léčba hypo“ a na `3`.

**Požadovaný assert contract:** Dialog `RescueDialog` už není vidět; uložen je právě 1 řádek s množstvím 3.0, poznámkou null a stavem `pending`.

**Meze:** Potvrzení po uložení, které by dialog přežilo (doc komentář `_hostApp`), případ nekontroluje. Komentář ř. 285–286 vysvětluje stav `pending` bez `serverId`. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-35aee16ce8682718"></a>
#### 7.7 Poznámka k již odeslanému záznamu označí řádek k dorovnání PATCHem

**ID:** `SYMBOL-35aee16ce8682718` · **Volání `test`:** ř. 290 · **Callback:** `291–311` · **Původní název:** `poznámka k UŽ ODESLANÉMU záznamu si vyžádá PATCH (pending_update)`

**Příprava:** Do databáze se vloží řádek léčby se `serverId` 4242 a stavem `synced`; `attachRescueNote(localId, 'doplněno večer')`.

**Požadovaný assert contract:** `findByLocalId` vrátí řádek s touto poznámkou a stavem `pending_update`.

**Meze:** Odeslání PATCH ani report se nezkouší; komentář ř. 292–293 je záměr autora testu. Dialog se nekreslí; doplnění poznámky vlastní CALC kartu nemá, vazba je jen na čtení řádku. Vazba: [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection).

<a id="symbol-d01c9a6621cd1d4d"></a>
#### 7.8 S prázdným katalogem fungují dřívější pseudojednotky

**ID:** `SYMBOL-d01c9a6621cd1d4d` · **Volání `testWidgets`:** ř. 313 · **Callback:** `314–330` · **Původní název:** `prázdný katalog: legacy pseudojednotky pořád fungují`

**Příprava:** Katalog se neuloží; dialog z [`_app`](#symbol-be61ebfa44cccc36); je vidět „Kostky cukru“; klepnutí na `2`.

**Požadovaný assert contract:** Uložený řádek má jednotku `kostky`, množství 2.0, gramy null a klíč položky null.

**Meze:** Odhad gramů (5 g na jednotku) má podle komentáře ř. 327 dopočítat server; to se tu nezkouší. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection), [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

### Vlastní pomocné definice a registrace

<a id="symbol-a9d24fe240ce1ce8"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-a9d24fe240ce1ce8` · **Umístění:** `40` · **Role:** atrapa nebo třída na oko

Atrapa `ConnectivityService` z balíku mocktail; `setUp` jí nastaví stav offline. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-996fb5a8eba93932).

<a id="symbol-0be733695514d508"></a>
#### `MockRescueItemsApiClient`

**ID:** `SYMBOL-0be733695514d508` · **Umístění:** `42` · **Role:** atrapa nebo třída na oko

Atrapa `RescueItemsApiClient` z balíku mocktail; `setUp` jí nastaví prázdné odpovědi. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-5e9c687b4d7080ef), [`main.@setUp:1`](#symbol-996fb5a8eba93932).

<a id="symbol-be61ebfa44cccc36"></a>
#### `_app`

**ID:** `SYMBOL-be61ebfa44cccc36` · **Umístění:** `63–68` · **Role:** pomocná definice

Vrátí `MaterialApp` v češtině, jehož domovská plocha přímo obsahuje `RescueDialog` s glykémií 3.2. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.8).

<a id="symbol-4f22f4e0380a29b6"></a>
#### `_hostApp`

**ID:** `SYMBOL-4f22f4e0380a29b6` · **Umístění:** `70–87` · **Role:** pomocná definice

Doc komentář na ř. 70–72, deklarace na ř. 73. Vrátí `MaterialApp` v češtině s tlačítkem „Léčba hypo“, které dialog otevře přes `RescueDialog.show` s glykémií 3.2 (closure `builder`). Doc komentář slibuje i test potvrzení, které dialog přežije; případ 7.6, jediný uživatel helperu, kontroluje jen zavření dialogu a uložený řádek. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 7.6).

<a id="symbol-5e9c687b4d7080ef"></a>
#### `main`

**ID:** `SYMBOL-5e9c687b4d7080ef` · **Umístění:** `89–331` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru; sdílené proměnné jsou databáze, DAO léčby a atrapa API katalogu. Hlavička ř. 13–16 tvrdí, že se hlídá poznámka před uložením i její doplnění po uložení „z potvrzení“; žádný případ potvrzení po uložení nekreslí ani nekontroluje, komentář ř. 246–249 uvádí, že nabídka doplnění v potvrzení byla vrácena na prosté pole, a doplnění po uložení zkouší jen případ 7.7 přímým voláním funkce. Platí kód (FIND-D3-2013). Lokální `void main()` registruje `setUp`, `tearDown` a 8 případů na nejvyšší úrovni a definuje lokální funkci [`main.saved`](#symbol-e8592f8766b3e207); volajícím je testovací framework.

<a id="symbol-996fb5a8eba93932"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-996fb5a8eba93932` · **Volání:** ř. 96 · **Umístění:** `96–124` · **Role:** registrační kořen

Před každým případem vymaže SharedPreferences, otevře paměťovou databázi, nastaví atrapu API katalogu (`list` vrátí prázdné položky a návrhy, `putAll` prázdný seznam) a připojení offline, vyprázdní GetIt a zaregistruje databázi, DAO léčby, `AccountScope`, připojení, atrapu `SyncService` ze sdíleného helperu a službu katalogu nad atrapou API.

<a id="symbol-89645d712603547c"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-89645d712603547c` · **Volání:** ř. 126 · **Umístění:** `126–129` · **Role:** registrační kořen

Po každém případu vyprázdní GetIt a zavře databázi.

<a id="symbol-e8592f8766b3e207"></a>
#### `main.saved`

**ID:** `SYMBOL-e8592f8766b3e207` · **Umístění:** `131–134` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5e9c687b4d7080ef)

Vrátí řádky léčby z DAO v intervalu od včerejška do zítřka (`getByTimeRange`). Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.8).

## Modul 8: `rozpis_vypoctu_u6_7_2026_10_13_test.dart`

**Zdroj:** `mobile/test/presentation/rozpis_vypoctu_u6_7_2026_10_13_test.dart`

Modul hlídá sbalitelný rozpis výpočtu na kartě doporučené dávky [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) (U6-7, jen zobrazení) a volbu „zobrazit rozpis automaticky“. Skupina 1 kreslí kartu nad paměťovou databází Drift, atrapou API kalkulačky a kubitem, který spouští [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5); odpověď z [`_json`](#symbol-8d4c225e69760a97) nese pojistky G4 a G2, strop aktivního inzulinu, ISF, řádek „Na pero“, předstih aplikace a drobné varování; `setUp` vloží čerstvou glykémii 4.3 mmol/l a léčbu hypoglykémie před 20 minutami. Skupina 2 volá [`AppSettingsNotifier.setZobrazitRozpisVypoctu`](../mobile/app-settings-notifier.md#symbol-6b0f0d33ab92d9d9), [`RozpisVypoctuStore.load`](../mobile/rozpis-davky.md#symbol-b57eee0ebef4c41e), čte `AccountSwitchCleanup.prefsZarizeni` a kreslí [`RozpisVypoctuTile`](../mobile/rozpis-davky.md#symbol-e44a7f5a949f8bb3); stav volby drží [`RozpisVypoctuStore`](../mobile/rozpis-davky.md#symbol-8d93bfabc47b9a9d). Sdílená atrapa nastavení je v `test/helpers/mock_user_settings_service.dart` (nečteno). Poznámky „DNES SPADNE“ v hlavičce a „Dnes“ u případů jsou historie. Glykémie je v mmol/l, dávky v U; karta je v češtině s desetinnou čárkou.

### Dohledatelné test cases

<a id="symbol-ed6d958fad7d05ba"></a>
#### 8.1 Ve výchozím stavu je vidět velké číslo a všechna varování, rozpis je skrytý a tlačítko „Zobrazit výpočet“ je vidět

**ID:** `SYMBOL-ed6d958fad7d05ba` · **Volání `testWidgets`:** ř. 296 · **Callback:** `298–308` · **Zmrazený rozsah (historie):** `297–307` · **Skupina:** [`main.@group:1`](#symbol-01684243b9aa6670) · **Původní název:** `⭐ výchozí: velké číslo + všechna varování vidět, rozpis skrytý, tlačítko „Zobrazit výpočet" (DK11)`

**Příprava:** Karta z [`main.@group:1.pumpCard`](#symbol-b38859918198f56e) s volbou rozbalení vypnutou.

**Požadovaný assert contract:** Stav kubitu je `BolusCalcReady` s dávkou 1.0; [`main.@group:1.bezpecnostVidet`](#symbol-1cd0bb00e23923e1) projde; [`main.@group:1.rozpisVidet`](#symbol-3b851a6dc3b2e92d) s `ano: false` projde (řádky rozpisu chybí, ISF je vidět právě jednou); tlačítko `MealInsightCard.rozpisTlacitkoKey` a text „Zobrazit výpočet“ jsou vidět.

**Meze:** Ověřuje se jen čeština a jedna odpověď. Vazba DK11 je jen odkaz autora testu v názvu. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

<a id="symbol-f512bf78745d9254"></a>
#### 8.2 Klepnutí rozbalí rozpis bez změny čísel a nastavení a druhé klepnutí ho sbalí

**ID:** `SYMBOL-f512bf78745d9254` · **Volání `testWidgets`:** ř. 310 · **Callback:** `312–345` · **Zmrazený rozsah (historie):** `311–344` · **Skupina:** [`main.@group:1`](#symbol-01684243b9aa6670) · **Původní název:** `⭐ klepnutí rozbalí rozpis; čísla i dávka beze změny; nastavení se nemění; druhé klepnutí sbalí`

**Příprava:** Karta z [`main.@group:1.pumpCard`](#symbol-b38859918198f56e); zapamatuje se dávka a počet textů `1,0 U`; klepnutí na tlačítko rozpisu, kontrola, druhé klepnutí.

**Požadovaný assert contract:** Po rozbalení projde [`main.@group:1.rozpisVidet`](#symbol-3b851a6dc3b2e92d) s `ano: true`, je vidět „Skrýt výpočet“, projde [`main.@group:1.bezpecnostVidet`](#symbol-1cd0bb00e23923e1), dávka je stejná a textů `1,0 U` je víc než předtím; volba `RozpisVypoctuStore.zobrazitAutomaticky` zůstává false a `PrefKeys.showBolusBreakdown` v SharedPreferences je null. Po druhém klepnutí projde `rozpisVidet` s `ano: false`, `bezpecnostVidet` a dávka je stejná.

**Meze:** Komentář ř. 329 uvádí, že navíc přibude „🎯 Doporučená dávka 1.0 U“ s desetinnou tečkou; kód počítá jen texty `1,0 U` s čárkou. Platí kód (FIND-D3-2014). Které texty přibyly, se neověřuje, jen jejich počet. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

<a id="symbol-ad6a380d98dcb3a2"></a>
#### 8.3 Sbalený rozpis ukazuje řádek „Počítáno s ISF“

**ID:** `SYMBOL-ad6a380d98dcb3a2` · **Volání `testWidgets`:** ř. 347 · **Callback:** `349–357` · **Zmrazený rozsah (historie):** `348–356` · **Skupina:** [`main.@group:1`](#symbol-01684243b9aa6670) · **Původní název:** `⭐ U6-F1 sbaleno (výchozí) ⇒ „Počítáno s ISF" vidět (bolus_isf_evidence findsOneWidget) _2026_10_13`

**Příprava:** Karta z [`main.@group:1.pumpCard`](#symbol-b38859918198f56e) ve výchozím (sbaleném) stavu.

**Požadovaný assert contract:** „Zobrazit výpočet“ je vidět, rovnice `= 10,0 -7,0 -0,6 -1,4 = 1,0 U` vidět není; widget `bolus_isf_evidence` a text „📐 Počítáno s ISF 1,7 (večer, z 22 korekcí)“ jsou vidět právě jednou.

**Meze:** Text ISF je ze serverové odpovědi testu. Komentář ř. 353 („Dnes“) je historie. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

<a id="symbol-87abba81b4cadfee"></a>
#### 8.4 Rozbalený rozpis ukazuje řádek „Počítáno s ISF“ právě jednou

**ID:** `SYMBOL-87abba81b4cadfee` · **Volání `testWidgets`:** ř. 359 · **Callback:** `361–371` · **Zmrazený rozsah (historie):** `360–370` · **Skupina:** [`main.@group:1`](#symbol-01684243b9aa6670) · **Původní název:** `⭐ U6-F1 rozbaleno ⇒ „Počítáno s ISF" právě jednou (ne 2×) _2026_10_13`

**Příprava:** Karta z [`main.@group:1.pumpCard`](#symbol-b38859918198f56e); klepnutí na tlačítko rozpisu.

**Požadovaný assert contract:** Rovnice je vidět právě jednou; widget `bolus_isf_evidence` a text ISF jsou vidět právě jednou.

**Meze:** Jen jedna odpověď s ISF. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

<a id="symbol-5abec8c6e2a014a0"></a>
#### 8.5 Se zapnutou volbou je rozpis hned rozbalený

**ID:** `SYMBOL-5abec8c6e2a014a0` · **Volání `testWidgets`:** ř. 373 · **Callback:** `373–380` · **Zmrazený rozsah (historie):** `372–379` · **Skupina:** [`main.@group:1`](#symbol-01684243b9aa6670) · **Původní název:** `⭐ Nastavení zapnuto ⇒ rozpis hned rozbalený`

**Příprava:** `RozpisVypoctuStore.zobrazitAutomaticky` = true, pak karta z [`main.@group:1.pumpCard`](#symbol-b38859918198f56e).

**Požadovaný assert contract:** [`main.@group:1.rozpisVidet`](#symbol-3b851a6dc3b2e92d) s `ano: true` a [`main.@group:1.bezpecnostVidet`](#symbol-1cd0bb00e23923e1) projdou a „Skrýt výpočet“ je vidět.

**Meze:** Volba se nastavuje přímo v paměti, ne přes Nastavení. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

<a id="symbol-1d388abc5b7b4770"></a>
#### 8.6 Výchozí volba je sbalená; zapnutí se uloží a přežije nové načtení

**ID:** `SYMBOL-1d388abc5b7b4770` · **Volání `test`:** ř. 389 · **Callback:** `389–409` · **Zmrazený rozsah (historie):** `388–408` · **Skupina:** [`main.@group:2`](#symbol-a06f57be5eddff3e) · **Původní název:** `⭐ výchozí = sbaleno; uloží se a přežije „restart"`

**Příprava:** `AppSettingsNotifier` se sdílenou atrapou nastavení; `load()`, posluchač změn, `setZobrazitRozpisVypoctu(true)`; pak volba v paměti zpět na false a nový notifikátor s `load()`.

**Požadovaný assert contract:** Po prvním načtení je volba false; po zapnutí je `RozpisVypoctuStore.zobrazitAutomaticky` true, posluchač se nezavolal a v SharedPreferences je `PrefKeys.showBolusBreakdown` true; nový notifikátor po `load()` hlásí true.

**Meze:** „Restart“ se simuluje novým objektem nad stejnými SharedPreferences v paměti. Vazba: volba automatického rozbalení rozpisu (`RozpisVypoctuStore`, `AppSettingsNotifier`, `RozpisVypoctuTile`) nemá vlastní CALC kartu; karty místního nastavení (CALC-LOCAL-…) pokrývají převod jednotek a cíle, které případ nevolá.

<a id="symbol-1dda248e6da86e46"></a>
#### 8.7 Nečitelná uložená hodnota znamená výchozí „sbaleno“

**ID:** `SYMBOL-1dda248e6da86e46` · **Volání `test`:** ř. 411 · **Callback:** `411–417` · **Zmrazený rozsah (historie):** `410–416` · **Skupina:** [`main.@group:2`](#symbol-a06f57be5eddff3e) · **Původní název:** `nečitelná hodnota ⇒ výchozí „sbaleno"`

**Příprava:** SharedPreferences s textem `ano` pod `PrefKeys.showBolusBreakdown`; `RozpisVypoctuStore().load()`.

**Požadovaný assert contract:** `load()` vrátí false a volba v paměti je false.

**Meze:** Jen textová hodnota. Vazba: volba automatického rozbalení rozpisu (`RozpisVypoctuStore`, `AppSettingsNotifier`, `RozpisVypoctuTile`) nemá vlastní CALC kartu; karty místního nastavení (CALC-LOCAL-…) pokrývají převod jednotek a cíle, které případ nevolá.

<a id="symbol-1559f291f0d756d6"></a>
#### 8.8 Klíč volby patří k nastavení telefonu a při přepnutí účtu se nemaže

**ID:** `SYMBOL-1559f291f0d756d6` · **Volání `test`:** ř. 419 · **Callback:** `419–424` · **Zmrazený rozsah (historie):** `418–423` · **Skupina:** [`main.@group:2`](#symbol-a06f57be5eddff3e) · **Původní název:** `klíč = vzhled telefonu (při přepnutí účtu se nemaže)`

**Příprava:** Seznam `AccountSwitchCleanup.prefsZarizeni`.

**Požadovaný assert contract:** Seznam obsahuje `PrefKeys.showBolusBreakdown`.

**Meze:** Samotné přepnutí účtu se nespouští; jde o obsah seznamu. Vazba: volba automatického rozbalení rozpisu (`RozpisVypoctuStore`, `AppSettingsNotifier`, `RozpisVypoctuTile`) nemá vlastní CALC kartu; karty místního nastavení (CALC-LOCAL-…) pokrývají převod jednotek a cíle, které případ nevolá.

<a id="symbol-415a98ddfc0860b3"></a>
#### 8.9 Dlaždice v Nastavení přepíná a ukládá volbu

**ID:** `SYMBOL-415a98ddfc0860b3` · **Volání `testWidgets`:** ř. 426 · **Callback:** `426–459` · **Zmrazený rozsah (historie):** `425–458` · **Skupina:** [`main.@group:2`](#symbol-a06f57be5eddff3e) · **Původní název:** `dlaždice v Nastavení přepíná a ukládá volbu`

**Příprava:** `RozpisVypoctuTile` s notifikátorem nad sdílenou atrapou nastavení, v češtině.

**Požadovaný assert contract:** Text „Výpočet dávky: zobrazit rozpis automaticky“ je vidět; přepínač s klíčem `RozpisVypoctuTile.tileKey` je vypnutý; po klepnutí je volba v paměti true a přepínač zapnutý.

**Meze:** Uložení do SharedPreferences se tu nekontroluje. Vazba: volba automatického rozbalení rozpisu (`RozpisVypoctuStore`, `AppSettingsNotifier`, `RozpisVypoctuTile`) nemá vlastní CALC kartu; karty místního nastavení (CALC-LOCAL-…) pokrývají převod jednotek a cíle, které případ nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-15cce925b3da6b5f"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-15cce925b3da6b5f` · **Umístění:** `48` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z balíku mocktail; chování nastavuje `setUp` skupiny karty dávky. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-01684243b9aa6670), [`main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f).

<a id="symbol-8d4c225e69760a97"></a>
#### `_json`

**ID:** `SYMBOL-8d4c225e69760a97` · **Umístění:** `65–157` · **Zmrazený rozsah (historie):** `64–156` · **Role:** pomocná definice

Doc komentář na ř. 65–66, deklarace na ř. 67. Vrátí syntetickou odpověď `suggest`: dávka 1.0 z ICR (100 g, ICR 10.0), předstih 15 min, varování (strop, omezení dávky, drobné varování), rozpad s `meal_dose` 10.0 a `iob_adjustment` -7.0 a pojistkami G4 a G2, ISF 1.7 z bloku večer (22 korekcí, text ISF), řádek „Na pero“ 1.0 U, blok stropu (IOB 7.0, bez stropu 2.4, se stropem 1.0, strop 8.0) a `dose_limited` s událostmi G4 3.0 → 2.4 a G2 2.4 → 1.0. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f).

<a id="symbol-e37e11bcedf2220c"></a>
#### `main`

**ID:** `SYMBOL-e37e11bcedf2220c` · **Umístění:** `159–461` · **Zmrazený rozsah (historie):** `158–460` · **Role:** registrační kořen

Registrační kořen. Lokální `void main()` registruje `tearDown` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-a553922ddf192223"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-a553922ddf192223` · **Volání:** ř. 160 · **Umístění:** `160` · **Zmrazený rozsah (historie):** `159` · **Role:** registrační kořen

Po každém případu vrátí volbu `RozpisVypoctuStore.zobrazitAutomaticky` na false.

<a id="symbol-01684243b9aa6670"></a>
#### `main.@group:1`

**ID:** `SYMBOL-01684243b9aa6670` · **Volání:** ř. 162 · **Umístění:** `162–381` · **Zmrazený rozsah (historie):** `161–380` · **Role:** registrační kořen

Skupina `U6-7 karta dávky — rozpis výpočtu sbalitelný` registruje `setUp`, `tearDown` a 5 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5) a definuje lokální funkce [`main.@group:1.dokresli`](#symbol-ab1d53ae9602d103), [`main.@group:1.pumpCard`](#symbol-b38859918198f56e), [`main.@group:1.bezpecnostVidet`](#symbol-1cd0bb00e23923e1), [`main.@group:1.isfVidetPraveJednou`](#symbol-1abc85875613c3ea), [`main.@group:1.rozpisVidet`](#symbol-3b851a6dc3b2e92d). Sdílené proměnné skupiny jsou paměťová databáze a atrapa API.

<a id="symbol-aa91baf04be24b4f"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-aa91baf04be24b4f` · **Volání:** ř. 166 · **Umístění:** `166–213` · **Zmrazený rozsah (historie):** `165–212` · **Role:** registrační kořen

Před každým případem vymaže SharedPreferences, vypne volbu rozbalení, otevře paměťovou databázi, nastaví atrapu API (`suggest` vrátí odpověď z [`_json`](#symbol-8d4c225e69760a97), `stropOdkryt` nic), naplní GetIt databází a DAO léčby hypoglykémie, vloží měření 4.3 mmol/l ze zdroje `dexcom_share` staré 2 minuty a záznam léčby starý 20 minut.

<a id="symbol-a5a7e97554b55110"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-a5a7e97554b55110` · **Volání:** ř. 215 · **Umístění:** `215–218` · **Zmrazený rozsah (historie):** `214–217` · **Role:** registrační kořen

Po každém případu vyprázdní GetIt a zavře databázi.

<a id="symbol-ab1d53ae9602d103"></a>
#### `main.@group:1.dokresli`

**ID:** `SYMBOL-ab1d53ae9602d103` · **Umístění:** `220–225` · **Zmrazený rozsah (historie):** `219–224` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-01684243b9aa6670)

Nechá kartu dokreslit: prosté snímky a snímky po 50 ms a 300 ms. Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 8.2, 8.4); dále helper [`main.@group:1.pumpCard`](#symbol-b38859918198f56e).

<a id="symbol-b38859918198f56e"></a>
#### `main.@group:1.pumpCard`

**ID:** `SYMBOL-b38859918198f56e` · **Umístění:** `227–257` · **Zmrazený rozsah (historie):** `226–256` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-01684243b9aa6670)

Vytvoří `BolusCalculatorCubit` nad atrapou API a DAO paměťové databáze, v `runAsync` zavolá `loadSuggestion` (jídlo 1, porce 1, 100 g), nakreslí `MealInsightCard` v češtině uvnitř `BlocProvider`, zavolá [`main.@group:1.dokresli`](#symbol-ab1d53ae9602d103) a vrátí kubit. Podle výskytu jména ve zdroji ho používá 5 z 9 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5).

<a id="symbol-1cd0bb00e23923e1"></a>
#### `main.@group:1.bezpecnostVidet`

**ID:** `SYMBOL-1cd0bb00e23923e1` · **Umístění:** `260–277` · **Zmrazený rozsah (historie):** `259–276` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-01684243b9aa6670)

Doc komentář na ř. 259 („vidět VŽDY“). Ověří, že je vidět velké číslo `1,0 U`, řádek „Na pero“ s textem, box změny dávky, box stropu aktivního inzulinu a jeho tlačítko, nadpis „Bezpečnostní pojistky“, řádek snížení při glykémii pod 4,5 mmol/L, drobné varování, „Aplikujte 15 min před jídlem“, značka léčené hypoglykémie a tlačítka přijmout a zrušit. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 8.1, 8.2, 8.5).

<a id="symbol-1abc85875613c3ea"></a>
#### `main.@group:1.isfVidetPraveJednou`

**ID:** `SYMBOL-1abc85875613c3ea` · **Umístění:** `280–283` · **Zmrazený rozsah (historie):** `279–282` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-01684243b9aa6670)

Ověří, že widget `bolus_isf_evidence` a text „📐 Počítáno s“ a textem ISF jsou vidět právě jednou. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používá ho helper [`main.@group:1.rozpisVidet`](#symbol-3b851a6dc3b2e92d).

<a id="symbol-3b851a6dc3b2e92d"></a>
#### `main.@group:1.rozpisVidet`

**ID:** `SYMBOL-3b851a6dc3b2e92d` · **Umístění:** `285–294` · **Zmrazený rozsah (historie):** `284–293` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-01684243b9aa6670)

Podle parametru `ano` ověří, že řádky rozpisu (Jídlo, Úpravy, „Z obsahu sacharidů“, „Aktivní inzulín“ a rovnice) jsou vidět právě jednou, nebo chybí; nakonec zavolá [`main.@group:1.isfVidetPraveJednou`](#symbol-1abc85875613c3ea). Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 8.1, 8.2, 8.5).

<a id="symbol-a06f57be5eddff3e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a06f57be5eddff3e` · **Volání:** ř. 383 · **Umístění:** `383–460` · **Zmrazený rozsah (historie):** `382–459` · **Role:** registrační kořen

Skupina `U6-7 volba v Nastavení` registruje `setUp` a 4 případy (č. 8.6, 8.7, 8.8, 8.9).

<a id="symbol-20a23b75e082c482"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-20a23b75e082c482` · **Volání:** ř. 384 · **Umístění:** `384–387` · **Zmrazený rozsah (historie):** `383–386` · **Role:** registrační kořen

Před každým případem vymaže SharedPreferences a vypne volbu rozbalení v paměti.

## Modul 9: `my_data_page_test.dart`

**Zdroj:** `mobile/test/presentation/settings/my_data_page_test.dart`

Modul ověřuje stránku „Moje data“ (práva subjektu údajů): export dat na jedno klepnutí s viditelným průběhem a smazání účtu až po varování, opsání kontrolního slova a zadání hesla, po kterém se uklidí místní data a uživatel se odhlásí. Stránka se kreslí v češtině přes GoRouter (helper [`main.pumpPage`](#symbol-8fde2352a478a920)); klient [`DataSubjectApiClient`](../mobile/moje-data-klient.md#symbol-8ad5b32e102b3fc2) nahrazuje [`FakeDataSubjectApi`](#symbol-beedd1578c6c815f) a repozitář přihlášení [`FakeAuthRepository`](#symbol-45fb878d58aac2d8), obojí v GetIt. Kontrolní slovo test bere z konstanty aplikace `kDeleteConfirmWord`. Hlavička ř. 1–17 vysvětluje, proč test vznikl. Syntetická hesla se neopisují.

### Dohledatelné test cases

<a id="symbol-4710361055c07a4a"></a>
#### 9.1 Export se spustí jedním klepnutím a ukáže průběh

**ID:** `SYMBOL-4710361055c07a4a` · **Volání `testWidgets`:** ř. 142 · **Callback:** `142–159` · **Původní název:** `export je na jedno klepnutí a ukáže průběh`

**Příprava:** Stránka z [`main.pumpPage`](#symbol-8fde2352a478a920); klepnutí na `my_data_export_zip` a jeden snímek (bez `pumpAndSettle`, komentář ř. 146–148).

**Požadovaný assert contract:** Je vidět právě jeden `CircularProgressIndicator` a právě jeden text s „Stahuji“; falešný klient zaznamenal 1 export ve formátu `zip` a 0 smazání.

**Meze:** Dokončení exportu, zápis souboru ani sdílení se nezkouší; průběh falešného klienta je pevně 1024 z 2048 bajtů. Že jde o „bezpečnou operaci bez hesla“, dokládá jen nepřítomnost dialogu do prvního snímku. Vazba: spuštění exportu a text průběhu nemají vlastní CALC kartu; místní pravidlo [Velikost a druhá ochrana jména](../../technika/odvolani-pred-vymazem.md#calc-mydata-display-safety) (zatím jen kandidátní záznam bez CALC ID na kartě) se týká uloženého souboru, ke kterému případ nedojde.

<a id="symbol-4eed065eddb6dbd8"></a>
#### 9.2 Klepnutí na „smazat účet“ samo nic nesmaže

**ID:** `SYMBOL-4eed065eddb6dbd8` · **Volání `testWidgets`:** ř. 163 · **Callback:** `164–179` · **Původní název:** `klepnutí na „smazat účet" samo o sobě NIC nesmaže`

**Příprava:** Stránka z [`main.pumpPage`](#symbol-8fde2352a478a920); klepnutí na `my_data_delete_account`, pak na „Zrušit“.

**Požadovaný assert contract:** Po klepnutí je vidět `delete_warning_dialog` a smazání se nezavolalo; po „Zrušit“ je počet smazání i úklidů 0.

**Meze:** Zavření jiným způsobem (zpět, mimo dialog) se nezkouší. Vazba: varovací dialog smazání účtu nemá vlastní CALC kartu; místní pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) (zatím jen kandidátní záznam bez CALC ID na kartě) se uplatní až v potvrzovacím dialogu, který případ neotevírá.

<a id="symbol-0857808dd13d2716"></a>
#### 9.3 Varování jmenuje, co se ztratí, a nabídne deaktivaci a export

**ID:** `SYMBOL-0857808dd13d2716` · **Volání `testWidgets`:** ř. 181 · **Callback:** `182–194` · **Původní název:** `varování jmenuje, co se ztratí — alarmy i historie`

**Příprava:** Stránka z [`main.pumpPage`](#symbol-8fde2352a478a920); klepnutí na `my_data_delete_account`.

**Požadovaný assert contract:** Jsou vidět texty obsahující „alarmy“, „Glykémie“, „nenávratně“, „DEAKTIVACI“ a „vyexportujte“.

**Meze:** Kontroluje se jen přítomnost podřetězců v češtině, ne celé znění ani jejich umístění. Vazba: varovací dialog smazání účtu nemá vlastní CALC kartu; místní pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) (zatím jen kandidátní záznam bez CALC ID na kartě) se uplatní až v potvrzovacím dialogu, který případ neotevírá.

<a id="symbol-97bdbcee1e956573"></a>
#### 9.4 Bez opsaného slova a hesla nejde smazání odeslat

**ID:** `SYMBOL-97bdbcee1e956573` · **Volání `testWidgets`:** ř. 196 · **Callback:** `197–244` · **Původní název:** `bez opsaného slova a hesla nejde smazání odeslat`

**Příprava:** Stránka z [`main.pumpPage`](#symbol-8fde2352a478a920); varování, „Pokračovat“ (`delete_warning_continue`); v potvrzovacím dialogu postupně: prázdná pole, jen kontrolní slovo, jiné slovo se syntetickým heslem.

**Požadovaný assert contract:** Potvrzovací dialog `delete_confirm_dialog` je vidět; tlačítko `delete_confirm_submit` má ve všech třech stavech `onPressed` null; smazání se nezavolalo.

**Meze:** Kontrolní slovo s mezerami nebo malými písmeny se nezkouší; správnost hesla ověřuje až server. Vazba: případ ověřuje jen místní bránu tlačítka smazání (bez opsaného slova a hesla zůstane neaktivní); místní pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) má ve `vypocty-vyznam.json` zatím jen kandidátní záznam čekající na deduplikaci a karta jeho ID neuvádí, proto se CALC vazba neuvádí.

<a id="symbol-380a3baa6ef9f468"></a>
#### 9.5 Po opsání slova a zadání hesla se účet smaže, místní data uklidí a uživatel odhlásí

**ID:** `SYMBOL-380a3baa6ef9f468` · **Volání `testWidgets`:** ř. 246 · **Callback:** `247–273` · **Původní název:** `po opsání slova + hesle se smaže, uklidí a odhlásí`

**Příprava:** Stránka z [`main.pumpPage`](#symbol-8fde2352a478a920); varování, „Pokračovat“, kontrolní slovo a syntetické heslo, potvrzení.

**Požadovaný assert contract:** Falešný klient zaznamenal 1 smazání s předaným heslem; úklid místních dat (`purgeLocalAccountData`) se zavolal 1krát; aktuální trasa je `/login`.

**Meze:** Co úklid obsahuje (komentář ř. 269: databáze, tokeny, fotky, údaje CGM), případ nedokládá; volá se jen falešný repozitář. Počet volání `forceLogout` se nekontroluje. Vazba: smazání účtu, úklid místních dat a odhlášení nemají vlastní CALC kartu; místní bránou (opsané slovo a neprázdné heslo) případ jen projde a pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) má ve `vypocty-vyznam.json` zatím jen kandidátní záznam čekající na deduplikaci a karta jeho ID neuvádí, proto se CALC vazba neuvádí.

<a id="symbol-707e9cc61e1413fc"></a>
#### 9.6 Při špatném hesle účet zůstane a uživatel to pozná

**ID:** `SYMBOL-707e9cc61e1413fc` · **Volání `testWidgets`:** ř. 275 · **Callback:** `276–305` · **Původní název:** `špatné heslo: účet zůstává a uživatel to pozná`

**Příprava:** Falešný klient vyhodí při smazání `DioException` s odpovědí 401; stránka, varování, „Pokračovat“, kontrolní slovo, syntetické špatné heslo a potvrzení.

**Požadovaný assert contract:** Úklid se nezavolal, trasa zůstává `/my-data` a text obsahující „NEBYL smazán“ je vidět právě jednou.

**Meze:** Odpověď 429 zmíněná v doc komentáři ř. 41 se nezkouší. Vazba: reakce na odmítnuté smazání (401) nemá vlastní CALC kartu; místní bránou případ jen projde a pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) má ve `vypocty-vyznam.json` zatím jen kandidátní záznam čekající na deduplikaci a karta jeho ID neuvádí, proto se CALC vazba neuvádí.

### Vlastní pomocné definice a registrace

<a id="symbol-beedd1578c6c815f"></a>
#### `FakeDataSubjectApi`

**ID:** `SYMBOL-beedd1578c6c815f` · **Umístění:** `31–67` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 31, deklarace na ř. 32. Falešný klient práv subjektu údajů (podtřída `DataSubjectApiClient` nad prázdným `Dio`): počítá exporty, deaktivace a smazání, pamatuje si formát exportu a předané heslo; nastavená chyba `deleteError` se při smazání vyhodí. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-c36a98da9021bf96), [`main.@setUp:1`](#symbol-ca76a39d02220aba).

<a id="symbol-01e3bbf283dcfe4f"></a>
#### `FakeDataSubjectApi.new`

**ID:** `SYMBOL-01e3bbf283dcfe4f` · **Umístění:** `33` · **Role:** konstruktor třídy · **Vlastník:** [`FakeDataSubjectApi`](#symbol-beedd1578c6c815f)

Konstruktor předá nadtřídě nový `Dio()` bez nastavení.

<a id="symbol-c45f8719f4a110ac"></a>
#### `FakeDataSubjectApi.exportAll`

**ID:** `SYMBOL-c45f8719f4a110ac` · **Umístění:** `44–53` · **Role:** člen třídy · **Vlastník:** [`FakeDataSubjectApi`](#symbol-beedd1578c6c815f)

Zvýší počítadlo exportů, zapamatuje formát (výchozí `zip`), zavolá průběh s 1024 z 2048 bajtů a vrátí soubor se 3 bajty a jménem `export.zip`.

<a id="symbol-65e5dca9e689c45a"></a>
#### `FakeDataSubjectApi.deactivateAccount`

**ID:** `SYMBOL-65e5dca9e689c45a` · **Umístění:** `55–58` · **Role:** člen třídy · **Vlastník:** [`FakeDataSubjectApi`](#symbol-beedd1578c6c815f)

Zvýší počítadlo deaktivací; případy ho nekontrolují.

<a id="symbol-335073d26ac5ae73"></a>
#### `FakeDataSubjectApi.deleteAccount`

**ID:** `SYMBOL-335073d26ac5ae73` · **Umístění:** `60–66` · **Role:** člen třídy · **Vlastník:** [`FakeDataSubjectApi`](#symbol-beedd1578c6c815f)

Zvýší počítadlo smazání, zapamatuje heslo, vyhodí nastavenou chybu, jinak vrátí výsledek se 42 řádky a 3 smazanými soubory.

<a id="symbol-45fb878d58aac2d8"></a>
#### `FakeAuthRepository`

**ID:** `SYMBOL-45fb878d58aac2d8` · **Umístění:** `69–91` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 69, deklarace na ř. 70. Falešný `AuthRepository`, který počítá úklid místních dat a vynucené odhlášení; ostatní metody nic nedělají. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-c36a98da9021bf96), [`main.@setUp:1`](#symbol-ca76a39d02220aba).

<a id="symbol-237a10f5076a4efb"></a>
#### `FakeAuthRepository.purgeLocalAccountData`

**ID:** `SYMBOL-237a10f5076a4efb` · **Umístění:** `74–75` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Zvýší počítadlo úklidů místních dat.

<a id="symbol-2b5e7e32e8f91d91"></a>
#### `FakeAuthRepository.forceLogout`

**ID:** `SYMBOL-2b5e7e32e8f91d91` · **Umístění:** `77–78` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Zvýší počítadlo vynucených odhlášení; případy ho nekontrolují.

<a id="symbol-8a4ef45f31cee02f"></a>
#### `FakeAuthRepository.logout`

**ID:** `SYMBOL-8a4ef45f31cee02f` · **Umístění:** `80–81` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Prázdné odhlášení.

<a id="symbol-369b79f4c2d23bac"></a>
#### `FakeAuthRepository.login`

**ID:** `SYMBOL-369b79f4c2d23bac` · **Umístění:** `83–84` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Prázdné přihlášení s e-mailem a heslem.

<a id="symbol-b990d378788f6f41"></a>
#### `FakeAuthRepository.tryAutoLogin`

**ID:** `SYMBOL-b990d378788f6f41` · **Umístění:** `86–87` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Vrátí false.

<a id="symbol-128d8431049ccdcd"></a>
#### `FakeAuthRepository.isAuthenticated`

**ID:** `SYMBOL-128d8431049ccdcd` · **Umístění:** `89–90` · **Role:** člen třídy · **Vlastník:** [`FakeAuthRepository`](#symbol-45fb878d58aac2d8)

Asynchronní getter, který vrátí true.

<a id="symbol-c36a98da9021bf96"></a>
#### `main`

**ID:** `SYMBOL-c36a98da9021bf96` · **Umístění:** `93–306` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru; sdílené proměnné jsou falešný klient, falešný repozitář a aktuální trasa. Lokální `void main()` registruje `setUp`, `tearDown` a 6 případů na nejvyšší úrovni a definuje lokální funkci [`main.pumpPage`](#symbol-8fde2352a478a920); volajícím je testovací framework.

<a id="symbol-ca76a39d02220aba"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-ca76a39d02220aba` · **Volání:** ř. 100 · **Umístění:** `100–107` · **Role:** registrační kořen

Před každým případem vytvoří falešného klienta a repozitář, nastaví trasu `/my-data`, vyprázdní GetIt a obojí do něj zaregistruje.

<a id="symbol-4b4c92d3a12b8709"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-4b4c92d3a12b8709` · **Volání:** ř. 109 · **Umístění:** `109` · **Role:** registrační kořen

Po každém případu vyprázdní GetIt.

<a id="symbol-8fde2352a478a920"></a>
#### `main.pumpPage`

**ID:** `SYMBOL-8fde2352a478a920` · **Umístění:** `111–138` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c36a98da9021bf96)

Vytvoří GoRouter s trasami `/my-data` (stránka `MyDataPage`) a `/login` (prostý text `LOGIN`), posluchačem delegáta zapisuje aktuální trasu do `currentRoute` a nakreslí aplikaci v češtině s lokalizačními delegáty (komentář ř. 126–128: soubor hlídá konkrétní české znění). Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-3ba697e677220aa7"></a>`SYMBOL-3ba697e677220aa7` · 257–270 | `main.@group:3.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:3.@setUp:1`](#symbol-4c51e861b6fed5e3) | Vybere volání `api.suggest` s libovolnými pojmenovanými argumenty (jídlo, porce, glykémie, IOB, trend, sacharidy, čerstvost a údaje o dávkách klienta). |
| <a id="symbol-a91624dad2192957"></a>`SYMBOL-a91624dad2192957` · 270 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-4c51e861b6fed5e3) | Vrátí odpověď uloženou ve sdílené proměnné `odpoved` (nastaví ji případ). |
| <a id="symbol-05c2a458ecee46cb"></a>`SYMBOL-05c2a458ecee46cb` · 271 | `main.@group:3.@setUp:1.@when:2`, výběr volání v `when` | [registrace `main.@group:3.@setUp:1`](#symbol-4c51e861b6fed5e3) | Vybere volání `api.stropOdkryt` s libovolným ID návrhu. |
| <a id="symbol-4f456f881ee66888"></a>`SYMBOL-4f456f881ee66888` · 272 | `main.@group:3.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-4c51e861b6fed5e3) | Dokončí volání bez výsledku. |
| <a id="symbol-75138706d203b23a"></a>`SYMBOL-75138706d203b23a` · 315 | `main.@group:3.pumpCard.@runAsync:1`, tělo `runAsync` | [helper `main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896) | Spustí `cubit.loadSuggestion(mealId: 1, portions: 1, carbsGrams: carbs)` mimo falešné hodiny testu. |
| <a id="symbol-50968a954c1c323d"></a>`SYMBOL-50968a954c1c323d` · 329 | `main.@group:3.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896) | Prázdný callback potvrzení karty; případy ho nekontrolují. |
| <a id="symbol-947cf74753bf6e21"></a>`SYMBOL-947cf74753bf6e21` · 330 | `main.@group:3.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.@group:3.pumpCard`](#symbol-3bddfa3eac08e896) | Prázdný callback zrušení karty; případy ho nekontrolují. |
| <a id="symbol-bc49e9b5fa189f06"></a>`SYMBOL-bc49e9b5fa189f06` · 39 | `_bezKomentaru.@where:1`, filtr `where` | [helper `_bezKomentaru`](#symbol-4ab7be1c352e5645) | Ponechá řádek, který po odstranění úvodních mezer nezačíná `//`. |
| <a id="symbol-73aaf12f61407927"></a>`SYMBOL-73aaf12f61407927` · 58–62 | `main.@group:1.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:1.@setUp:1`](#symbol-a6fae88a97875493) | Vybere `dio.post` s libovolnou cestou, tělem a nastavením. |
| <a id="symbol-f79a075548965676"></a>`SYMBOL-f79a075548965676` · 63–77 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-a6fae88a97875493) | Zapíše cestu, pojmenovaný argument `data` a `options` do seznamu požadavků a vrátí `Response` se stavem 200 a tělem s `id` 7 a `quantity` 2. |
| <a id="symbol-90e4a151bf59eab6"></a>`SYMBOL-90e4a151bf59eab6` · 135 | `main.@group:2.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:2.@setUp:1`](#symbol-d51fd66da598af3f) | Vybere `repo.list()`. |
| <a id="symbol-b7322d2f583316d7"></a>`SYMBOL-b7322d2f583316d7` · 136–144 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-d51fd66da598af3f) | Vrátí seznam s jedinou zásobou inzulinu Fiasp (`id` 1, množství 2, ne nízká). |
| <a id="symbol-7e30116d84447e00"></a>`SYMBOL-7e30116d84447e00` · 161–164 | `main.@group:2.@testWidgets:1.@when:1`, výběr volání v `when` | [případ 3.5 `main.@group:2.@testWidgets:1`](#symbol-e6d987bb6485bc30) | Vybere `repo.consume` s libovolným ID a libovolným pojmenovaným klíčem. |
| <a id="symbol-89bd31fbfae86e8f"></a>`SYMBOL-89bd31fbfae86e8f` · 165–170 | `main.@group:2.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.5 `main.@group:2.@testWidgets:1`](#symbol-e6d987bb6485bc30) | Zapíše předaný klíč, zvýší počítadlo pokusů; při prvním pokusu vyhodí výjimku, jinak vrátí mapu s `id` 1 a `quantity` 1. |
| <a id="symbol-f667f6fa4aefef73"></a>`SYMBOL-f667f6fa4aefef73` · 82 | `_FakeGlucoseDao.existsByTimestamp.@any:1`, predikát `any` | [helper `_FakeGlucoseDao.existsByTimestamp`](#symbol-01d83e0dbe30da90) | Porovná čas záznamu s hledaným časem přes `isAtSameMomentAs`. |
| <a id="symbol-7dea5f0670a048af"></a>`SYMBOL-7dea5f0670a048af` · 158–194 | `_abbott.@callback:1`, vrácená funkce odpovědí | [helper `_abbott`](#symbol-6039f988d7e28695) | Pro cestu končící `/llu/auth/login` vrátí 200 s tokenem a ID uživatele, pro `/llu/connections` 200 se seznamem připojení; pro cestu grafu najde připojení podle ID a vrátí 200 s měřením (předané `graphMeasurement`, jinak měření připojení) a daty grafu, jinak 404 „not found“; ostatní cesty 404. |
| <a id="symbol-7187236df22307dc"></a>`SYMBOL-7187236df22307dc` · 240 | `main.@group:1.@test:1.@when:1`, výběr volání v `when` | [případ 4.1 `main.@group:1.@test:1`](#symbol-e42feb90c8d47233) | Vybere `repo.getProfile()` (odpoví výjimkou). |
| <a id="symbol-0ad4930354006b0e"></a>`SYMBOL-0ad4930354006b0e` · 241 | `main.@group:1.@test:1.@when:2`, výběr volání v `when` | [případ 4.1 `main.@group:1.@test:1`](#symbol-e42feb90c8d47233) | Vybere `repo.updateProfile` s libovolnou mapou. |
| <a id="symbol-88dc440201ad5abc"></a>`SYMBOL-88dc440201ad5abc` · 242 | `main.@group:1.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.1 `main.@group:1.@test:1`](#symbol-e42feb90c8d47233) | Vrátí prázdnou mapu. |
| <a id="symbol-71084698a80566cf"></a>`SYMBOL-71084698a80566cf` · 259 | `main.@group:1.@test:1.@verifyNever:1`, kontrola `verifyNever` | [případ 4.1 `main.@group:1.@test:1`](#symbol-e42feb90c8d47233) | Ověří, že se `repo.updateProfile` nezavolal. |
| <a id="symbol-b697e362895e6775"></a>`SYMBOL-b697e362895e6775` · 265 | `main.@group:1.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.2 `main.@group:1.@test:2`](#symbol-6b3973f838c00d9c) | Vrátí sdílený profil serveru. |
| <a id="symbol-7b34f5686cb17469"></a>`SYMBOL-7b34f5686cb17469` · 265 | `main.@group:1.@test:2.@when:1`, výběr volání v `when` | [případ 4.2 `main.@group:1.@test:2`](#symbol-6b3973f838c00d9c) | Vybere `repo.getProfile()`. |
| <a id="symbol-574652331c8ee98e"></a>`SYMBOL-574652331c8ee98e` · 266 | `main.@group:1.@test:2.@when:2`, výběr volání v `when` | [případ 4.2 `main.@group:1.@test:2`](#symbol-6b3973f838c00d9c) | Vybere `repo.updateProfile` s libovolnou mapou (odpoví výjimkou „422“). |
| <a id="symbol-5eacffa65d622ea3"></a>`SYMBOL-5eacffa65d622ea3` · 284 | `main.@group:1.@testWidgets:1.@when:1`, výběr volání v `when` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-b839d0325b750aa8) | Vybere `repo.getProfile()`. |
| <a id="symbol-09036aada98f155c"></a>`SYMBOL-09036aada98f155c` · 284–287 | `main.@group:1.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-b839d0325b750aa8) | Dokud `getOk` neplatí, vyhodí výjimku „offline“; potom vrátí profil serveru. |
| <a id="symbol-a14b078276b5263e"></a>`SYMBOL-a14b078276b5263e` · 288 | `main.@group:1.@testWidgets:1.@when:2`, výběr volání v `when` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-b839d0325b750aa8) | Vybere `repo.updateProfile` s libovolnou mapou. |
| <a id="symbol-95b5808b04c5536c"></a>`SYMBOL-95b5808b04c5536c` · 289 | `main.@group:1.@testWidgets:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-b839d0325b750aa8) | Vrátí prázdnou mapu. |
| <a id="symbol-68d43c268ac116df"></a>`SYMBOL-68d43c268ac116df` · 309 | `main.@group:1.@testWidgets:1.@verifyNever:1`, kontrola `verifyNever` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-b839d0325b750aa8) | Ověří, že se `repo.updateProfile` nezavolal. |
| <a id="symbol-115af29bad59852b"></a>`SYMBOL-115af29bad59852b` · 332 | `main.@group:2.host.@builder:1`, callback `builder` | [helper `main.@group:2.host`](#symbol-83211f8a5777e903) | Vrátí výsledek `const ProfileStep().build(context)`. |
| <a id="symbol-073fac1c72132e2b"></a>`SYMBOL-073fac1c72132e2b` · 349 | `main.@group:2.@testWidgets:1.@when:1`, výběr volání v `when` | [případ 4.4 `main.@group:2.@testWidgets:1`](#symbol-2f61ed31823b4e42) | Vybere `profile.getProfile()`. |
| <a id="symbol-c70907a0e16f2717"></a>`SYMBOL-c70907a0e16f2717` · 350 | `main.@group:2.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.4 `main.@group:2.@testWidgets:1`](#symbol-2f61ed31823b4e42) | Vrátí prázdnou mapu. |
| <a id="symbol-da244635f7a01601"></a>`SYMBOL-da244635f7a01601` · 352 | `main.@group:2.@testWidgets:1.@when:2`, výběr volání v `when` | [případ 4.4 `main.@group:2.@testWidgets:1`](#symbol-2f61ed31823b4e42) | Vybere `profile.updateProfile` s libovolnou mapou. |
| <a id="symbol-b435323b2714dca1"></a>`SYMBOL-b435323b2714dca1` · 352–359 | `main.@group:2.@testWidgets:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.4 `main.@group:2.@testWidgets:1`](#symbol-2f61ed31823b4e42) | Zkopíruje odeslanou mapu do `sent`; první volání vrátí budoucnost nedokončeného Completeru `prvni`, další hned prázdnou mapu. |
| <a id="symbol-c12e99e4ed6320c4"></a>`SYMBOL-c12e99e4ed6320c4` · 386 | `main.@group:2.@testWidgets:1.@where:1`, filtr `where` | [případ 4.4 `main.@group:2.@testWidgets:1`](#symbol-2f61ed31823b4e42) | Ponechá odeslané mapy s `icr` rovným 1.0. |
| <a id="symbol-cacdd8da5aa03a5f"></a>`SYMBOL-cacdd8da5aa03a5f` · 400 | `main.@group:2.@testWidgets:2.@when:1`, výběr volání v `when` | [případ 4.5 `main.@group:2.@testWidgets:2`](#symbol-444214cf0936d5e5) | Vybere `profile.getProfile()`. |
| <a id="symbol-b2b2def0ffd693d8"></a>`SYMBOL-b2b2def0ffd693d8` · 400–404 | `main.@group:2.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.5 `main.@group:2.@testWidgets:2`](#symbol-444214cf0936d5e5) | Dokud `getOk` neplatí, vyhodí výjimku „offline“; potom vrátí `{'icr': 8.0}`. |
| <a id="symbol-245cb33bc91b5ff0"></a>`SYMBOL-245cb33bc91b5ff0` · 405 | `main.@group:2.@testWidgets:2.@when:2`, výběr volání v `when` | [případ 4.5 `main.@group:2.@testWidgets:2`](#symbol-444214cf0936d5e5) | Vybere `profile.updateProfile` s libovolnou mapou. |
| <a id="symbol-41e93e4d18adc8ce"></a>`SYMBOL-41e93e4d18adc8ce` · 405–410 | `main.@group:2.@testWidgets:2.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.5 `main.@group:2.@testWidgets:2`](#symbol-444214cf0936d5e5) | Zkopíruje odeslanou mapu do `sent` a vrátí prázdnou mapu. |
| <a id="symbol-cadd5e9542d8c1f2"></a>`SYMBOL-cadd5e9542d8c1f2` · 461 | `main.@group:2.@testWidgets:3.@when:1`, výběr volání v `when` | [případ 4.6 `main.@group:2.@testWidgets:3`](#symbol-65b0466094f9ee79) | Vybere `profile.getProfile()` (odpoví výjimkou). |
| <a id="symbol-370b4ea8ccf88b44"></a>`SYMBOL-370b4ea8ccf88b44` · 462 | `main.@group:2.@testWidgets:3.@when:2`, výběr volání v `when` | [případ 4.6 `main.@group:2.@testWidgets:3`](#symbol-65b0466094f9ee79) | Vybere `profile.updateProfile` s libovolnou mapou. |
| <a id="symbol-ad290bdcd2a0d896"></a>`SYMBOL-ad290bdcd2a0d896` · 462–467 | `main.@group:2.@testWidgets:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.6 `main.@group:2.@testWidgets:3`](#symbol-65b0466094f9ee79) | Zkopíruje odeslanou mapu do `sent` a vrátí prázdnou mapu. |
| <a id="symbol-0c4f294921298bc2"></a>`SYMBOL-0c4f294921298bc2` · 489 | `main.@group:2.@testWidgets:4.@when:1`, výběr volání v `when` | [případ 4.7 `main.@group:2.@testWidgets:4`](#symbol-0ad661102fb16196) | Vybere `profile.getProfile()`. |
| <a id="symbol-5593997bc9e8e350"></a>`SYMBOL-5593997bc9e8e350` · 489–492 | `main.@group:2.@testWidgets:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.7 `main.@group:2.@testWidgets:4`](#symbol-0ad661102fb16196) | Dokud `getOk` neplatí, vyhodí výjimku „offline“; potom vrátí `{'icr': 8.0}`. |
| <a id="symbol-c1ff30f795826338"></a>`SYMBOL-c1ff30f795826338` · 493 | `main.@group:2.@testWidgets:4.@when:2`, výběr volání v `when` | [případ 4.7 `main.@group:2.@testWidgets:4`](#symbol-0ad661102fb16196) | Vybere `profile.updateProfile` s libovolnou mapou. |
| <a id="symbol-e254ac111a0c1a09"></a>`SYMBOL-e254ac111a0c1a09` · 493–498 | `main.@group:2.@testWidgets:4.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.7 `main.@group:2.@testWidgets:4`](#symbol-0ad661102fb16196) | Zkopíruje odeslanou mapu do `sent` a vrátí prázdnou mapu. |
| <a id="symbol-6aceca9c7b66d2f2"></a>`SYMBOL-6aceca9c7b66d2f2` · 550 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-c80cf6723cb5a42a) | Vrátí null (profil na serveru není). |
| <a id="symbol-6add1cb026ab2016"></a>`SYMBOL-6add1cb026ab2016` · 550 | `main.@group:3.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:3.@setUp:1`](#symbol-c80cf6723cb5a42a) | Vybere `profileRepo.getProfile()`. |
| <a id="symbol-562fd8f10965c8b0"></a>`SYMBOL-562fd8f10965c8b0` · 558 | `main.@group:3.cubitWith.@sendHeartbeatNow:1`, callback `sendHeartbeatNow` | [helper `main.@group:3.cubitWith`](#symbol-36f80c0e6fbeb392) | Prázdná asynchronní funkce místo odeslání heartbeatu. |
| <a id="symbol-bc390589073d2e12"></a>`SYMBOL-bc390589073d2e12` · 574 | `main.@group:3.@test:1.@verify:1`, kontrola `verify` | [případ 4.8 `main.@group:3.@test:1`](#symbol-c5d15498b923b737) | Zachytí hodnoty předané `settings.setGlucoseTargetLow`. |
| <a id="symbol-9704eb072dfc0998"></a>`SYMBOL-9704eb072dfc0998` · 577 | `main.@group:3.@test:1.@verify:2`, kontrola `verify` | [případ 4.8 `main.@group:3.@test:1`](#symbol-c5d15498b923b737) | Zachytí hodnoty předané `settings.setGlucoseTargetHigh`. |
| <a id="symbol-23453a84f4c5b171"></a>`SYMBOL-23453a84f4c5b171` · 589 | `main.@group:3.@test:1.@verifyNever:1`, kontrola `verifyNever` | [případ 4.8 `main.@group:3.@test:1`](#symbol-c5d15498b923b737) | Ověří, že se `settings.setAlarmHypoThreshold` nezavolal. |
| <a id="symbol-c1b9a7176dfcb66c"></a>`SYMBOL-c1b9a7176dfcb66c` · 590 | `main.@group:3.@test:1.@verifyNever:2`, kontrola `verifyNever` | [případ 4.8 `main.@group:3.@test:1`](#symbol-c5d15498b923b737) | Ověří, že se `settings.setAlarmHyperThreshold` nezavolal. |
| <a id="symbol-ce3d2174a45cc885"></a>`SYMBOL-ce3d2174a45cc885` · 615 | `main.@group:3.@test:3.ulozeneLow.@verify:1`, kontrola `verify` | [helper `main.@group:3.@test:3.ulozeneLow`](#symbol-aaa4f79d37c0562c) | Zachytí hodnoty předané `settings.setGlucoseTargetLow`. |
| <a id="symbol-1524729db042ab15"></a>`SYMBOL-1524729db042ab15` · 619 | `main.@group:3.@test:3.ulozeneHigh.@verify:1`, kontrola `verify` | [helper `main.@group:3.@test:3.ulozeneHigh`](#symbol-a76a0a6e7cacc573) | Zachytí hodnoty předané `settings.setGlucoseTargetHigh`. |
| <a id="symbol-e1bf15a6d6e5d595"></a>`SYMBOL-e1bf15a6d6e5d595` · 683–689 | `main.@group:3.@group:1.@test:1.@choosePatient:1`, callback `choosePatient` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Zapamatuje si nabídnuté lidi, ověří (vnořenými `verifyNever`), že se e-mail ani heslo zatím neuložily, a vrátí ID uživatele. |
| <a id="symbol-590f735d0aebd7e8"></a>`SYMBOL-590f735d0aebd7e8` · 686 | `main.@group:3.@group:1.@test:1.@choosePatient:1.@verifyNever:1`, kontrola `verifyNever` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Ověří, že se `settings.setLluEmail` před výběrem nezavolal. |
| <a id="symbol-4b10d422b13d3af0"></a>`SYMBOL-4b10d422b13d3af0` · 687 | `main.@group:3.@group:1.@test:1.@choosePatient:1.@verifyNever:2`, kontrola `verifyNever` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Ověří, že se `settings.setLluPassword` před výběrem nezavolal. |
| <a id="symbol-90a2fb187eb75512"></a>`SYMBOL-90a2fb187eb75512` · 693 | `main.@group:3.@group:1.@test:1.@map:1`, převod `map` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Z nabídnutého člověka vezme `patientId`. |
| <a id="symbol-22eac9e7db870f1d"></a>`SYMBOL-22eac9e7db870f1d` · 697 | `main.@group:3.@group:1.@test:1.@verify:1`, kontrola `verify` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Ověří, že se do nastavení uložil syntetický e-mail (počet volání kontroluje `called(1)`). |
| <a id="symbol-6440d45fd48dbc7f"></a>`SYMBOL-6440d45fd48dbc7f` · 698 | `main.@group:3.@group:1.@test:1.@verify:2`, kontrola `verify` | [případ 4.11 `main.@group:3.@group:1.@test:1`](#symbol-7ba0270f111cc381) | Ověří, že se do nastavení uložilo syntetické heslo (počet volání kontroluje `called(1)`). |
| <a id="symbol-b86340eae699cd9c"></a>`SYMBOL-b86340eae699cd9c` · 710 | `main.@group:3.@group:1.@test:2.@choosePatient:1`, callback `choosePatient` | [případ 4.12 `main.@group:3.@group:1.@test:2`](#symbol-7bad1df179d6fb1f) | Vrátí null (uživatel výběr zrušil). |
| <a id="symbol-0aeb40cec190b273"></a>`SYMBOL-0aeb40cec190b273` · 714 | `main.@group:3.@group:1.@test:2.@verifyNever:1`, kontrola `verifyNever` | [případ 4.12 `main.@group:3.@group:1.@test:2`](#symbol-7bad1df179d6fb1f) | Ověří, že se `settings.setLluEmail` nezavolal. |
| <a id="symbol-16b9f157515fcf7a"></a>`SYMBOL-16b9f157515fcf7a` · 715 | `main.@group:3.@group:1.@test:2.@verifyNever:2`, kontrola `verifyNever` | [případ 4.12 `main.@group:3.@group:1.@test:2`](#symbol-7bad1df179d6fb1f) | Ověří, že se `settings.setLluPassword` nezavolal. |
| <a id="symbol-d44f8798baf77aeb"></a>`SYMBOL-d44f8798baf77aeb` · 732 | `main.@group:3.@group:1.@test:3.@verifyNever:1`, kontrola `verifyNever` | [případ 4.13 `main.@group:3.@group:1.@test:3`](#symbol-9bfb7871c8746cf7) | Ověří, že se `settings.setLluEmail` nezavolal. |
| <a id="symbol-0540b26547d99800"></a>`SYMBOL-0540b26547d99800` · 773 | `main.@test:1.@map:1`, převod `map` | [případ 4.14 `main.@test:1`](#symbol-b8692bbe37668c0a) | Z vloženého záznamu vezme hodnotu glykémie. |
| <a id="symbol-e96753c5715d7168"></a>`SYMBOL-e96753c5715d7168` · 776 | `main.@test:1.@any:1`, predikát `any` | [případ 4.14 `main.@test:1`](#symbol-b8692bbe37668c0a) | Hledá vložený záznam s časem měření bez hodnoty. |
| <a id="symbol-32d9d67b8aaa3759"></a>`SYMBOL-32d9d67b8aaa3759` · 810 | `main.@test:2.@where:1`, filtr `where` | [případ 4.15 `main.@test:2`](#symbol-5ba3199dd839c275) | Ponechá vložené záznamy s časem aktuálního měření. |
| <a id="symbol-c1172921b4533b79"></a>`SYMBOL-c1172921b4533b79` · 871 | `main.@group:5.remaining.@firstWhere:1`, predikát `firstWhere` | [helper `main.@group:5.remaining`](#symbol-926832a2eecfa1fb) | Najde pero se sériovým číslem skupiny. |
| <a id="symbol-d0b5b0c787be4248"></a>`SYMBOL-d0b5b0c787be4248` · 888 | `main.@group:5.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vybere `settings.getPenConfigs()`. |
| <a id="symbol-9038bbe344d90978"></a>`SYMBOL-9038bbe344d90978` · 889 | `main.@group:5.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vrátí kopii seznamu per. |
| <a id="symbol-835a5acb97755982"></a>`SYMBOL-835a5acb97755982` · 890 | `main.@group:5.@setUp:1.@when:2`, výběr volání v `when` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vybere `settings.setPenConfigs` s libovolným seznamem. |
| <a id="symbol-2903618d2585e9f4"></a>`SYMBOL-2903618d2585e9f4` · 890–892 | `main.@group:5.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Nahradí seznam per kopií předaného seznamu. |
| <a id="symbol-39365ee74324acc7"></a>`SYMBOL-39365ee74324acc7` · 893 | `main.@group:5.@setUp:1.@when:3`, výběr volání v `when` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vybere `settings.addPenConfig` s libovolným perem. |
| <a id="symbol-b143d7a928dbefd9"></a>`SYMBOL-b143d7a928dbefd9` · 893–899 | `main.@group:5.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Nahradí v seznamu pero se stejným `penId` předaným perem (jiná pera ponechá). |
| <a id="symbol-a585f4944b6b9537"></a>`SYMBOL-a585f4944b6b9537` · 900 | `main.@group:5.@setUp:1.@when:4`, výběr volání v `when` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vybere `settings.getPenPendingDeduct` s libovolným sériovým číslem. |
| <a id="symbol-7ca649f9c8a8d085"></a>`SYMBOL-7ca649f9c8a8d085` · 901 | `main.@group:5.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vrátí dluh z mapy pro předané sériové číslo, jinak 0.0. |
| <a id="symbol-d0bf1db9594f0a58"></a>`SYMBOL-d0bf1db9594f0a58` · 903 | `main.@group:5.@setUp:1.@when:5`, výběr volání v `when` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Vybere `settings.setPenPendingDeduct` s libovolným číslem a hodnotou. |
| <a id="symbol-3e45e86ad2acf3a1"></a>`SYMBOL-3e45e86ad2acf3a1` · 904–913 | `main.@group:5.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-3c163e92a7184c0e) | Hodnota nejvýš 0: při příznaku selhání vyhodí výjimku („prefs down“), jinak dluh z mapy odebere; kladnou hodnotu do mapy zapíše. |
| <a id="symbol-a9f8e6c0f00e6e8a"></a>`SYMBOL-a9f8e6c0f00e6e8a` · 978 | `main.@group:5.@test:3.@savePen:1`, callback `savePen` | [případ 4.21 `main.@group:5.@test:3`](#symbol-6e3c8e87edc1f267) | Vyhodí výjimku („storage down“). |
| <a id="symbol-891d71f231182da4"></a>`SYMBOL-891d71f231182da4` · 979–982 | `main.@group:5.@test:3.@onCartridgeReplaced:1`, callback `onCartridgeReplaced` | [případ 4.21 `main.@group:5.@test:3`](#symbol-6e3c8e87edc1f267) | Zvýší počítadlo úklidu a vrátí true. |
| <a id="symbol-2ac9138acf982bda"></a>`SYMBOL-2ac9138acf982bda` · 1006 | `main.@group:5.@testWidgets:1.@when:1`, výběr volání v `when` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Vybere `supplies.list()`. |
| <a id="symbol-f8f95dd42d6ea13a"></a>`SYMBOL-f8f95dd42d6ea13a` · 1007 | `main.@group:5.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Vrátí prázdný seznam zásob. |
| <a id="symbol-1953833eeb77ab68"></a>`SYMBOL-1953833eeb77ab68` · 1009–1012 | `main.@group:5.@testWidgets:1.@when:2`, výběr volání v `when` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Vybere `supplies.consume` s libovolným ID a klíčem. |
| <a id="symbol-3e652cf09f0e61dc"></a>`SYMBOL-3e652cf09f0e61dc` · 1013 | `main.@group:5.@testWidgets:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Vrátí prázdnou mapu. |
| <a id="symbol-791d924676aa82f3"></a>`SYMBOL-791d924676aa82f3` · 1014 | `main.@group:5.@testWidgets:1.@thenAnswer:3`, odpověď `thenAnswer` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Dokončí reset připomínky bez výsledku. |
| <a id="symbol-bb2e9bf58b2c0e98"></a>`SYMBOL-bb2e9bf58b2c0e98` · 1014 | `main.@group:5.@testWidgets:1.@when:3`, výběr volání v `when` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Vybere `reminder.resetForPen` s libovolným perem. |
| <a id="symbol-c91c06bcefbad837"></a>`SYMBOL-c91c06bcefbad837` · 1028 | `main.@group:5.@testWidgets:1.@onChanged:1`, callback `onChanged` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Prázdný callback změny sekce. |
| <a id="symbol-760b19138857688b"></a>`SYMBOL-760b19138857688b` · 1051 | `main.@group:5.@testWidgets:1.@verifyNever:1`, kontrola `verifyNever` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Ověří, že se `supplies.list()` nezavolal. |
| <a id="symbol-f37ca9d348099a0f"></a>`SYMBOL-f37ca9d348099a0f` · 1053–1056 | `main.@group:5.@testWidgets:1.@verifyNever:2`, kontrola `verifyNever` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Ověří, že se `supplies.consume` nezavolal. |
| <a id="symbol-faa326a61ea181da"></a>`SYMBOL-faa326a61ea181da` · 1058 | `main.@group:5.@testWidgets:1.@verifyNever:3`, kontrola `verifyNever` | [případ 4.23 `main.@group:5.@testWidgets:1`](#symbol-98b128f65bde21fe) | Ověří, že se `reminder.resetForPen` nezavolal. |
| <a id="symbol-ee77ad991b994190"></a>`SYMBOL-ee77ad991b994190` · 1074 | `main.@testWidgets:1.@when:1`, výběr volání v `when` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vybere `dao.getRecentForIob` s libovolným počtem hodin. |
| <a id="symbol-d82b1c61b622433d"></a>`SYMBOL-d82b1c61b622433d` · 1075 | `main.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí prázdný seznam dávek. |
| <a id="symbol-a177c506239ee16c"></a>`SYMBOL-a177c506239ee16c` · 1076 | `main.@testWidgets:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí null (klíč idempotence nenalezen). |
| <a id="symbol-21edeacaa96b4c72"></a>`SYMBOL-21edeacaa96b4c72` · 1076 | `main.@testWidgets:1.@when:2`, výběr volání v `when` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vybere `dao.findByIdempotencyKey` s libovolným klíčem. |
| <a id="symbol-929814aa0eba61b5"></a>`SYMBOL-929814aa0eba61b5` · 1077 | `main.@testWidgets:1.@thenAnswer:3`, odpověď `thenAnswer` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí 1 (ID vloženého řádku). |
| <a id="symbol-4a4a757edf6caa26"></a>`SYMBOL-4a4a757edf6caa26` · 1077 | `main.@testWidgets:1.@when:3`, výběr volání v `when` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vybere `dao.insertDose` s libovolným záznamem. |
| <a id="symbol-d916ed298d446553"></a>`SYMBOL-d916ed298d446553` · 1078 | `main.@testWidgets:1.@thenAnswer:4`, odpověď `thenAnswer` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí prázdný `SyncResult`. |
| <a id="symbol-6e35b0b298c41bf4"></a>`SYMBOL-6e35b0b298c41bf4` · 1078 | `main.@testWidgets:1.@when:4`, výběr volání v `when` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vybere `sync.sync()`. |
| <a id="symbol-11269ed144ae40f9"></a>`SYMBOL-11269ed144ae40f9` · 1080–1085 | `main.@testWidgets:1.@when:5`, výběr volání v `when` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vybere `cartridge.onDoseRecorded` s libovolným perem, množstvím, typem a resetem jehly. |
| <a id="symbol-0835ad0c05e3d455"></a>`SYMBOL-0835ad0c05e3d455` · 1086 | `main.@testWidgets:1.@thenAnswer:5`, odpověď `thenAnswer` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí null. |
| <a id="symbol-13d5c89d35486481"></a>`SYMBOL-13d5c89d35486481` · 1097–1108 | `main.@testWidgets:1.@builder:1`, callback `builder` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí plochu s tlačítkem `otevřít` uprostřed. |
| <a id="symbol-c128ca7f04060972"></a>`SYMBOL-c128ca7f04060972` · 1100–1104 | `main.@testWidgets:1.@builder:1.@onPressed:1`, callback `onPressed` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Otevře novou trasu s formulářem ruční dávky. |
| <a id="symbol-5175a0793ce46fc7"></a>`SYMBOL-5175a0793ce46fc7` · 1102 | `main.@testWidgets:1.@builder:1.@onPressed:1.@builder:1`, callback `builder` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Vrátí `const InsulinEntryPage()`. |
| <a id="symbol-b5bc43438640711c"></a>`SYMBOL-b5bc43438640711c` · 1131 | `main.@testWidgets:1.@verify:1`, kontrola `verify` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Zachytí záznamy předané `dao.insertDose`. |
| <a id="symbol-cef3a3069cd06ab4"></a>`SYMBOL-cef3a3069cd06ab4` · 1139–1144 | `main.@testWidgets:1.@verify:2`, kontrola `verify` | [případ 4.24 `main.@testWidgets:1`](#symbol-7592c17b0b403a0a) | Ověří volání `cartridge.onDoseRecorded` s množstvím 6.0 a typem `rapid` (počet kontroluje `called(1)`). |
| <a id="symbol-126d8d79f66daf79"></a>`SYMBOL-126d8d79f66daf79` · 1161 | `main.@testWidgets:2.@when:1`, výběr volání v `when` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vybere `dao.getRecentForIob` s libovolným počtem hodin. |
| <a id="symbol-b6926aa6967badf3"></a>`SYMBOL-b6926aa6967badf3` · 1162 | `main.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí prázdný seznam dávek. |
| <a id="symbol-7f46249a10ac15e3"></a>`SYMBOL-7f46249a10ac15e3` · 1163 | `main.@testWidgets:2.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí null (klíč idempotence nenalezen). |
| <a id="symbol-541627191c3172b1"></a>`SYMBOL-541627191c3172b1` · 1163 | `main.@testWidgets:2.@when:2`, výběr volání v `when` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vybere `dao.findByIdempotencyKey` s libovolným klíčem. |
| <a id="symbol-d03ce9ff36acb9a4"></a>`SYMBOL-d03ce9ff36acb9a4` · 1164 | `main.@testWidgets:2.@thenAnswer:3`, odpověď `thenAnswer` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí 1 (ID vloženého řádku). |
| <a id="symbol-453e21f2546a7bf1"></a>`SYMBOL-453e21f2546a7bf1` · 1164 | `main.@testWidgets:2.@when:3`, výběr volání v `when` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vybere `dao.insertDose` s libovolným záznamem. |
| <a id="symbol-6d9fa18f84693504"></a>`SYMBOL-6d9fa18f84693504` · 1166–1171 | `main.@testWidgets:2.@when:4`, výběr volání v `when` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vybere `cartridge.onDoseRecorded` s libovolným perem, množstvím, typem a resetem jehly. |
| <a id="symbol-dccebec1e766d8e5"></a>`SYMBOL-dccebec1e766d8e5` · 1172 | `main.@testWidgets:2.@thenAnswer:4`, odpověď `thenAnswer` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí null. |
| <a id="symbol-35368dc2bbb8256e"></a>`SYMBOL-35368dc2bbb8256e` · 1184–1195 | `main.@testWidgets:2.@builder:1`, callback `builder` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí plochu s tlačítkem `otevřít` uprostřed. |
| <a id="symbol-3878dc79e55f8ee3"></a>`SYMBOL-3878dc79e55f8ee3` · 1187–1191 | `main.@testWidgets:2.@builder:1.@onPressed:1`, callback `onPressed` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Otevře novou trasu s formulářem ruční dávky. |
| <a id="symbol-5bc020ef037e01bc"></a>`SYMBOL-5bc020ef037e01bc` · 1189 | `main.@testWidgets:2.@builder:1.@onPressed:1.@builder:1`, callback `builder` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Vrátí `const InsulinEntryPage()`. |
| <a id="symbol-a6776c60cabd8282"></a>`SYMBOL-a6776c60cabd8282` · 1208 | `main.@testWidgets:2.@verify:1`, kontrola `verify` | [případ 4.25 `main.@testWidgets:2`](#symbol-78829c968e073a65) | Ověří volání `dao.insertDose` (počet kontroluje `called(1)`). |
| <a id="symbol-9fafd6d4d40c2962"></a>`SYMBOL-9fafd6d4d40c2962` · 235–243 | `main.@group:2.@test:1.@send:1`, callback `send` | [případ 5.4 `main.@group:2.@test:1`](#symbol-dd597d69f3294604) | Zapíše kopii změn do `odeslano`, přidá nový Completer do `cekajici` a vrátí jeho budoucnost s pokračováním `then`. |
| <a id="symbol-7f9629b813711f7a"></a>`SYMBOL-7f9629b813711f7a` · 239–242 | `main.@group:2.@test:1.@send:1.@then:1`, pokračování `then` | [případ 5.4 `main.@group:2.@test:1`](#symbol-dd597d69f3294604) | Po úspěchu promítne odeslané změny do výchozího stavu; výsledek vrátí. |
| <a id="symbol-91d6f1da43f5994d"></a>`SYMBOL-91d6f1da43f5994d` · 275 | `main.@group:2.@test:2.@computeChanges:1`, callback `computeChanges` | [případ 5.5 `main.@group:2.@test:2`](#symbol-9fbf8bfec9a05e5e) | Vrátí vždy `{oura: use}`. |
| <a id="symbol-dae2fbbecff183be"></a>`SYMBOL-dae2fbbecff183be` · 276–279 | `main.@group:2.@test:2.@send:1`, callback `send` | [případ 5.5 `main.@group:2.@test:2`](#symbol-9fbf8bfec9a05e5e) | Zvýší počítadlo odeslání a vrátí true. |
| <a id="symbol-30a908eb0b81f9d8"></a>`SYMBOL-30a908eb0b81f9d8` · 329 | `main.@group:4.@test:1.@expand:1`, převod `expand` | [případ 5.8 `main.@group:4.@test:1`](#symbol-45ddb9b088de9f42) | Rozbalí řádky všech skupin pohledu do jednoho seznamu. |
| <a id="symbol-a702cd9f558e3f22"></a>`SYMBOL-a702cd9f558e3f22` · 330 | `main.@group:4.@test:1.@firstWhere:1`, predikát `firstWhere` | [případ 5.8 `main.@group:4.@test:1`](#symbol-45ddb9b088de9f42) | Najde řádek metriky `spo2_avg`. |
| <a id="symbol-0e11313ec78fd49a"></a>`SYMBOL-0e11313ec78fd49a` · 334 | `main.@group:4.@test:1.@firstWhere:2`, predikát `firstWhere` | [případ 5.8 `main.@group:4.@test:1`](#symbol-45ddb9b088de9f42) | Najde řádek metriky `spo2_measurements`. |
| <a id="symbol-894912ae857346ae"></a>`SYMBOL-894912ae857346ae` · 346 | `main.@group:4.@test:2.@expand:1`, převod `expand` | [případ 5.9 `main.@group:4.@test:2`](#symbol-493a63b272dbe155) | Rozbalí řádky všech skupin pohledu do jednoho seznamu. |
| <a id="symbol-8d2b1891e643895c"></a>`SYMBOL-8d2b1891e643895c` · 348 | `main.@group:4.@test:2.@firstWhere:1`, predikát `firstWhere` | [případ 5.9 `main.@group:4.@test:2`](#symbol-493a63b272dbe155) | Najde řádek metriky `spo2_avg`. |
| <a id="symbol-5595993661e73ed3"></a>`SYMBOL-5595993661e73ed3` · 352 | `main.@group:4.@test:2.@map:1`, převod `map` | [případ 5.9 `main.@group:4.@test:2`](#symbol-493a63b272dbe155) | Z řádku vezme klíč metriky. |
| <a id="symbol-9c91b87065008da9"></a>`SYMBOL-9c91b87065008da9` · 447–451 | `main.@group:6.@testWidgets:1.@addTearDown:1`, úklid `addTearDown` | [případ 5.17 `main.@group:6.@testWidgets:1`](#symbol-f490fd8f3857f559) | Po případu odregistruje `OuraApiClient` z GetIt, pokud je registrovaný. |
| <a id="symbol-e0a47e6ed121470b"></a>`SYMBOL-e0a47e6ed121470b` · 507 | `main.@group:7.@test:2.@_dokud:1`, podmínka pro `_dokud` | [případ 5.19 `main.@group:7.@test:2`](#symbol-7b460ed1e9586aa5) | Platí, když server zachytil právě 1 odpověď. |
| <a id="symbol-61c9992caa8e5178"></a>`SYMBOL-61c9992caa8e5178` · 509 | `main.@group:7.@test:2.@_dokud:2`, podmínka pro `_dokud` | [případ 5.19 `main.@group:7.@test:2`](#symbol-7b460ed1e9586aa5) | Platí, když server zachytil právě 2 odpovědi. |
| <a id="symbol-bcfae7bffd115498"></a>`SYMBOL-bcfae7bffd115498` · 79–84 | `_hostApp.@builder:1`, callback `builder` | [helper `_hostApp`](#symbol-4f22f4e0380a29b6) | Vrátí tlačítko „Léčba hypo“ uprostřed plochy. |
| <a id="symbol-1300fc4f86ed5441"></a>`SYMBOL-1300fc4f86ed5441` · 81 | `_hostApp.@builder:1.@onPressed:1`, callback `onPressed` | [helper `_hostApp`](#symbol-4f22f4e0380a29b6) | Otevře dialog `RescueDialog.show` s glykémií 3.2. |
| <a id="symbol-774e71dff1b8b26e"></a>`SYMBOL-774e71dff1b8b26e` · 104–107 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-996fb5a8eba93932) | Na `api.list` vrátí záznam s prázdným seznamem položek a návrhů (server mlčí). |
| <a id="symbol-0eb4954cfe047a3e"></a>`SYMBOL-0eb4954cfe047a3e` · 109 | `main.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@setUp:1`](#symbol-996fb5a8eba93932) | Vybere `api.putAll` s libovolným seznamem. |
| <a id="symbol-6b4389b52b964bc7"></a>`SYMBOL-6b4389b52b964bc7` · 110 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-996fb5a8eba93932) | Vrátí prázdný seznam. |
| <a id="symbol-3ffabd9812977a66"></a>`SYMBOL-3ffabd9812977a66` · 114 | `main.@setUp:1.@when:2`, výběr volání v `when` | [registrace `main.@setUp:1`](#symbol-996fb5a8eba93932) | Vybere getter `connectivity.isOnline` (odpověď false). |
| <a id="symbol-77775613594c837b"></a>`SYMBOL-77775613594c837b` · 171–184 | `main.@group:1.@setUp:1.@when:1`, výběr volání v `when` | [registrace `main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f) | Vybere `api.suggest` s libovolnými pojmenovanými argumenty. |
| <a id="symbol-4cf2608770abc80d"></a>`SYMBOL-4cf2608770abc80d` · 184 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f) | Vrátí `BolusSuggestionResponse.fromJson` nad odpovědí z [`_json`](#symbol-8d4c225e69760a97). |
| <a id="symbol-47beb796702a0e10"></a>`SYMBOL-47beb796702a0e10` · 185 | `main.@group:1.@setUp:1.@when:2`, výběr volání v `when` | [registrace `main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f) | Vybere `api.stropOdkryt` s libovolným ID návrhu. |
| <a id="symbol-b46a4c66830a94da"></a>`SYMBOL-b46a4c66830a94da` · 186 | `main.@group:1.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-aa91baf04be24b4f) | Dokončí volání bez výsledku. |
| <a id="symbol-589874e6f0983c13"></a>`SYMBOL-589874e6f0983c13` · 234 | `main.@group:1.pumpCard.@runAsync:1`, tělo `runAsync` | [helper `main.@group:1.pumpCard`](#symbol-b38859918198f56e) | Spustí `cubit.loadSuggestion(mealId: 1, portions: 1, carbsGrams: 100)`. |
| <a id="symbol-f368a96d912e2792"></a>`SYMBOL-f368a96d912e2792` · 248 | `main.@group:1.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.@group:1.pumpCard`](#symbol-b38859918198f56e) | Prázdný callback potvrzení karty. |
| <a id="symbol-5c40b2f6d21f4eeb"></a>`SYMBOL-5c40b2f6d21f4eeb` · 249 | `main.@group:1.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.@group:1.pumpCard`](#symbol-b38859918198f56e) | Prázdný callback zrušení karty. |
| <a id="symbol-611ce383157a720a"></a>`SYMBOL-611ce383157a720a` · 317 | `main.@group:1.@testWidgets:2.@map:1`, převod `map` | [případ 8.2 `main.@group:1.@testWidgets:2`](#symbol-f512bf78745d9254) | Z widgetu `Text` vezme jeho text. |
| <a id="symbol-98d995fb99a1a83e"></a>`SYMBOL-98d995fb99a1a83e` · 396 | `main.@group:2.@test:1.@addListener:1`, posluchač `addListener` | [případ 8.6 `main.@group:2.@test:1`](#symbol-1d388abc5b7b4770) | Zvýší počítadlo překreslení notifikátoru. |
| <a id="symbol-3d08b4fb6dfd5f0a"></a>`SYMBOL-3d08b4fb6dfd5f0a` · 450 | `main.@group:2.@testWidgets:1.@runAsync:1`, tělo `runAsync` | [případ 8.9 `main.@group:2.@testWidgets:1`](#symbol-415a98ddfc0860b3) | Prázdná asynchronní funkce (nechá doběhnout rozjeté zápisy). |
| <a id="symbol-d92c4c1fac7e3736"></a>`SYMBOL-d92c4c1fac7e3736` · 115 | `main.pumpPage.@builder:1`, callback `builder` trasy | [helper `main.pumpPage`](#symbol-8fde2352a478a920) | Vrátí `const MyDataPage()` pro trasu `/my-data`. |
| <a id="symbol-3ce3287edefd27b3"></a>`SYMBOL-3ce3287edefd27b3` · 118 | `main.pumpPage.@builder:2`, callback `builder` trasy | [helper `main.pumpPage`](#symbol-8fde2352a478a920) | Vrátí plochu s textem `LOGIN` pro trasu `/login`. |
| <a id="symbol-8872803bc730a5b9"></a>`SYMBOL-8872803bc730a5b9` · 122–125 | `main.pumpPage.@addListener:1`, posluchač `addListener` | [helper `main.pumpPage`](#symbol-8fde2352a478a920) | Zapíše URI aktuální konfigurace delegáta do `currentRoute`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „JEN“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o auditech, rozhodnutích a stavu před opravou („Dnes“, „DNES SPADNE“, „na kódu před … spadne“) jsou historické poznámky, ne výsledek této reference; modelové příklady dávek v komentářích nejsou výpočtem.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 2, 3, 4, 5 a 8 se liší od zmrazeného pinu; posunuté rozsahy mají moduly 2, 4 a 8 (zmrazený rozsah je u dotčených identit uveden jako historie). Žádný současný symbol není mimo zmrazený inventář. Přiřazení všech 386 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/widgets/meal_insight_card.dart`, `lib/presentation/pages/insulin/insulin_pens_page.dart`, `lib/presentation/pages/cgm/sensor_session_card.dart` a `lib/presentation/pages/cgm/sensor_libre_page.dart`. Nečetly se sdílené testovací helpery `test/helpers/mock_user_settings_service.dart` a `test/helpers/mock_sync_service.dart`, záznamy auditu zmíněné v hlavičkách (`docs/audit-realizace-2026-09-25/vlny/zaznamy/V2a-M4.md`, `vlny/zaznamy/V4-C.md`) ani `backend/locales/cs.py`. Produkční moduly se zde nově nečetly celé; ke stanovení CALC vazeb se v nich jen dohledala volání (například `loadSuggestion` → výběr glykémie a stáří léčby, `connectWithResult` → přihlášení, `radekNaPero` → `NaPero.patriK`); odkazy vedou na přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
