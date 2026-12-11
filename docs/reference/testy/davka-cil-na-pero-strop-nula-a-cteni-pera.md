# Testy dávky: korekční cíl, řádek na pero, strop, nula a čtení pera

**Vlastník oblasti:** vývoj / testy názvu a popisu korekčního cíle, řádku „Na pero“ a kroku pera, přesné nuly návrhu, dotazu na pizza dávku, období obrazovky Statistiky, stropu aktivního inzulinu a upozornění nad 40 % denní dávky, vykání textů karty dávky a čtení NFC pera s dávkami neznámé velikosti.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/korekcni_cil_b1_2026_10_02_test.dart` | `867ee2d8769cb6f1fbf6119afa7d5d9d99f7c0d277ca5147a550cba35f319d93` | 89 |
| `mobile/test/presentation/na_pero_b6_2026_10_02_test.dart` | `c33d93b83461590287184593c02962bab75778060175b370cea27e71bb708362` | 266 |
| `mobile/test/presentation/nula_davky_2026_09_25_test.dart` | `77a5d7b7e36d86cb66e32d21a96fb7ff398e67c8f5d41ab27d5b1c18b8a0deda` | 192 |
| `mobile/test/presentation/pizza_davka_dotaz_karta_2026_10_02_test.dart` | `d3e6359083a96da1205d64d7a86cd543dca4e7760bfe8fbb6dbae5cfe99e3c74` | 151 |
| `mobile/test/presentation/statistiky_inzulinu_2026_09_2x_test.dart` | `06bea1883d6096c575f400f8915fdb1a8e6c115cffd354c597d5ee349e10b671` | 312 |
| `mobile/test/presentation/strop_davky_b2_2026_10_02_test.dart` | `37196e7f84668a554dc144a64d264aa31dc43b54793bcc957372919c490330f8` | 477 |
| `mobile/test/presentation/u6_6_texty_karty_davky_2026_10_13_test.dart` | `fb12f722ddbd47f083953a5beac3cc7b08cbfa137dee96c383008e91af4b66a2` | 133 |
| `mobile/test/presentation/utils/pero_nfc_balik_p_2026_09_30_test.dart` | `5e3efb77dd5ff23e146c316d8d5233682300dd3e9b4ced11b47d78b0e730ab6c` | 920 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: záchrana, rozpad, strop a druhá dávka](davka-zachrana-rozpad-strop-a-druha-davka.md) · [Mobilní kontrakt kalkulačky](../../technika/kalkulacka-mobilni-kontrakt.md) · [Karta návrhu](../../technika/karta-navrhu.md) · [Řádek Na pero](../../technika/na-pero-cesta-vystupu.md) · [Inzulinové statistiky](../../technika/inzulinove-statistiky-ui.md) · [Sken pera a import](../../technika/nfc-sken-a-import.md) · [Dávky pera neznámé velikosti](../../technika/pero-nezname-davky-uloziste.md)

Osm mobilních testových modulů Flutteru. Hlídají název, popis a text rovnice korekčního cíle, čtení řádku „Na pero“ z odpovědi `/suggest` a krok výchozího pera, kladné tvrzení přesné nuly návrhu na kartě, kartu „Byla to pizza dávka?“, meze dotazů a popisek zkráceného období na obrazovce Statistiky, strop aktivního inzulinu s tlačítkem pro odkrytí spočtené dávky a upozornění nad 40 % denní dávky, vykání textů karty dávky a čtení NFC pera: dávky neznámé velikosti, trvalý log čtení, skenovací panel, ruční zápis po 0,5 U, model Echo Plus, prostřik v průvodci a varování u IOB. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 252 evidovaných identit: 70 terminálních test cases, 45 vlastních pomocných definic, 47 registračních kořenů (osm mobilních `main`, jejich skupiny a lifecycle `setUpAll`, `setUp` a `tearDown`) a 90 vnořených callbacků (44 v případech, 46 v pomocných definicích a registracích). Každá identita má níže vlastní kotvu a vlastní popis. Nové symboly mimo zmrazené universe vlastní výčet nenašel.

## Jednotky a vazba na výpočetní karty

Glykemie a korekční cíl jsou v mmol/l, ISF v mmol/l/U, ICR v g/U, dávky, aktivní inzulin (IOB), strop a krok pera v jednotkách inzulinu U, denní dávka (TDD) v U, sacharidy v g. Časy jsou místní nebo UTC podle zápisu v testu, délky v ms, s, min, h a dnech, podíl v %. ID dávek, jídel a návrhů, počty volání, řádků, položek a měření jsou bez jednotky. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky ani IOB tato stránka nemění ani nehodnotí: návrhy dávky, strop, řádek na pero a upozornění v testech jsou pevné odpovědi atrapy serveru a telefon je jen čte a zobrazuje.

- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka návrhu s korekčním cílem v mmol/l a ISF v mmol/l/U; testy modulu 1 hlídají jen název, popis a text rovnice korekčního cíle, ne výpočet.
- [CALC-NA-PERO](../../medicina/davka.md) — převod hotového návrhu na krok pera v U včetně stavů `nula` a `mene_nez_krok`; v testech jen pevné hodnoty odpovědi atrapy a krok pera, který posílá telefon.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — ochranná pravidla serveru (strop aktivního inzulinu G2 a samostatné varování o velikosti dávky nad 40 % TDD) v U; v testech jen jako pevná odpověď atrapy.
- [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) — texty ISF, stropů a korekční rovnice a přiřazení řádku pera k dávce v mobilním kontraktu kalkulačky.
- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — text zobrazovaného rozpisu karty návrhu a přiřazení pojistek k záložce.
- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — zvolená glykemie v mmol/l, její čerstvost a trend posílaný serverové kalkulačce; testy ji jen připravují čerstvým čtením.
- [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state) — stav serverových sekcí obrazovky Statistiky (IOB nejméně 5 bodů, stres 10 párů) a společný zápis podle platné generace.
- [CALC-NOVOPEN-ANDROID-RESULT](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result) — tvar výsledku kanálu pera: `doses` s jednotkami v U a `unknown_doses` jen s časem a sérií.
- [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention) — záznam čtení pera v trvalém logu a jeho délka nejvýš 50 položek.
- [CALC-PEN-UNKNOWN-SCAN-DEDUP](../../technika/pero-nezname-davky-uloziste.md#calc-pen-unknown-scan-dedup) — párování dávek neznámé velikosti podle pera a času do 90 s a věkový filtr.
- [CALC-PEN-UNKNOWN-WARNING-WINDOW](../../technika/pero-nezname-davky-uloziste.md) — okno otevřených dávek neznámé velikosti pro varování u IOB.
- [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md) — označení zaznamenaného inzulinu jako prostřiku podle časové posloupnosti pera; pravidlo je volitelné a ve výchozím stavu vypnuté.

Komentáře a dokumentační komentáře testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu nebo u pomocné definice.

## Modul 1: `korekcni_cil_b1_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/korekcni_cil_b1_2026_10_02_test.dart`

Mobilní testy B1 (medicínský audit M-013, 2. 10. 2026). Podle dokumentačního komentáře `main` (ř. 11–21) se posuvník `target_postmeal` v profilu jmenoval „cíl po jídle 2–3 h“, ačkoli kalkulačka na něj počítá korekci v jakoukoli dobu; mění se jen text, hodnota ani výpočet ne. Testované jednotky: konstanty [`kKorekcniCilNadpis`](../mobile/profil-obrazovka.md) a [`kKorekcniCilZdroj`](../mobile/profil-obrazovka.md) a funkce [`korekcniCilPopis`](../mobile/profil-obrazovka.md) z profilu, [`korekceRadekText`](../mobile/karta-navrhu.md#symbol-74893db0a51f968f) z karty návrhu a text nápovědy `settingsBolusMethodClassic` v češtině, angličtině a slovenštině. Komentář ř. 16–19 popisuje stav před opravou. Případ 4 čte produkční zdroj profilu jako text, a proto se podle aserce spouští z `mobile/`. Soubor se po zmrazení 23. 10. změnil (88 → 89 řádků); rozsahy jsou čerstvé. Modul nemá proměnné bez identity.

### Dohledatelné test cases

<a id="symbol-34c11f7b89137467"></a>
#### 1. Nadpis posuvníku je „Korekční cíl“

**ID:** `SYMBOL-34c11f7b89137467` · **Callback:** `24–26` · **Původní název:** `nadpis posuvníku je „Korekční cíl"_2026_10_02`

**Příprava:** Žádná; čte se konstanta [`kKorekcniCilNadpis`](../mobile/profil-obrazovka.md).

**Požadovaný assert contract:** Hodnota je přesně „Korekční cíl“.

**Meze:** Hlídá jen text nadpisu; hodnota cíle v mmol/l ani výpočet korekce se netestují. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-7bc2f882384710a6"></a>
#### 2. Popis korekčního cíle s číslem středu rozmezí

**ID:** `SYMBOL-7bc2f882384710a6` · **Callback:** `29–41` (volání na ř. 28) · **Zmrazený rozsah z 23. 10.:** `29–40` (jen historie, soubor se později změnil) · **Původní název:** `popis pro BFU: každá korekce + střed rozmezí s číslem_2026_10_02`

**Příprava:** [`korekcniCilPopis`](../mobile/profil-obrazovka.md) se středem rozmezí 3,8–7,8 mmol/l spočteným v testu, tedy 5,8 mmol/l; podruhé se středem rozmezí 3,9–10,0 mmol/l, tedy 6,95 mmol/l.

**Požadovaný assert contract:** Pro 5,8 mmol/l přesně vykající věta: na tuto hodnotu appka počítá korekci po jídle, nalačno i v noci, a když ji uživatel nenastaví, použije se střed jeho cílového rozmezí „(teď 5,8 mmol/L)“. Pro 6,95 mmol/l text obsahuje „(teď 7,0 mmol/L)“.

**Meze:** Střed rozmezí počítá test, ne funkce. Druhá aserce vyžaduje 7,0 mmol/l s desetinnou čárkou; komentář ř. 38 to přirovnává k serverovému `round(6.95, 1)`, server se zde nečetl. Komentáře ř. 31 a 39 uvádějí vykání a desetinnou čárku v české větě. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-3a83bda8b57dce96"></a>
#### 3. Místo nedoloženého doporučení odkaz na lékaře

**ID:** `SYMBOL-3a83bda8b57dce96` · **Callback:** `43–47` · **Zmrazený rozsah z 23. 10.:** `42–46` (jen historie, soubor se později změnil) · **Původní název:** `místo nedoloženého doporučení odkaz na lékaře_2026_10_02`

**Příprava:** Žádná; čte se konstanta [`kKorekcniCilZdroj`](../mobile/profil-obrazovka.md).

**Požadovaný assert contract:** Hodnota je přesně „Hodnotu si nastavte podle doporučení svého lékaře.“

**Meze:** Hlídá jen text; žádná číselná hodnota cíle se netestuje. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-55890eca989acc48"></a>
#### 4. V profilu nezůstal starý text ani doporučené hodnoty

**ID:** `SYMBOL-55890eca989acc48` · **Callback:** `50–66` (volání na ř. 49) · **Zmrazený rozsah z 23. 10.:** `49–65` (jen historie, soubor se později změnil) · **Původní název:** `v profilu nezůstal starý text „Cíl po jídle" ani doporučení 7.0 / 6.5 / 6.0_2026_10_02`

**Příprava:** Načte produkční soubor `lib/presentation/pages/profile/profile_page.dart` relativně k pracovnímu adresáři (soubor musí existovat; důvod aserce: test se pouští z `mobile/`).

**Požadovaný assert contract:** Text souboru neobsahuje „Cíl po jídle“, „Kam by měla glykémie dojít“ ani „Konzervativní 7.0“, každé v zápisu s diakritikou i s escapovanými sekvencemi Unicode (`\u00ED`, `\u011B`, `\u00E9`). Obsahuje přiřazení `fields['target_postmeal'] = _targetPostmeal` (podle komentáře ř. 64 se pole nepřejmenovává kvůli synchronizaci se serverem).

**Meze:** Test čte produkční zdroj jako text; tato reference ho nečetla, a proto výsledek netvrdí. Název zmiňuje doporučení „7.0 / 6.5 / 6.0“, seznam ale hledá jen „Konzervativní 7.0“; hodnoty 6,5 a 6,0 se nehledají. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-28b292e0169817ed"></a>
#### 5. Řádek korekce na kartě s korekčním cílem

**ID:** `SYMBOL-28b292e0169817ed` · **Callback:** `70–72` · **Zmrazený rozsah z 23. 10.:** `69–71` (jen historie, soubor se později změnil) · **Původní název:** `„Korekce (8.0 → korekční cíl 5.8)"_2026_10_02`

**Příprava:** [`korekceRadekText`](../mobile/karta-navrhu.md#symbol-74893db0a51f968f) s glykemií 8,0 mmol/l a korekčním cílem 5,8 mmol/l.

**Požadovaný assert contract:** Text je přesně „Korekce (8.0 → korekční cíl 5.8)“ s desetinnou tečkou.

**Meze:** Jen formát textu; korekční dávka v U se nepočítá ani netestuje. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-855720845ebe9e96"></a>
#### 6. Server cíl neposlal: místo čísla otazník

**ID:** `SYMBOL-855720845ebe9e96` · **Callback:** `74–76` · **Zmrazený rozsah z 23. 10.:** `73–75` (jen historie, soubor se později změnil) · **Původní název:** `server cíl neposlal ⇒ „?" (nic nezmizí potichu)_2026_10_02`

**Příprava:** [`korekceRadekText`](../mobile/karta-navrhu.md#symbol-74893db0a51f968f) s glykemií 8,0 mmol/l a cílem `null`.

**Požadovaný assert contract:** Text je přesně „Korekce (8.0 → korekční cíl ?)“.

**Meze:** Název („nic nezmizí potichu“) popisuje záměr; aserce porovnává jen tento text. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-65331b65d989e948"></a>
#### 7. Nápověda klasického výpočtu používá slovo korekční cíl ve třech jazycích

**ID:** `SYMBOL-65331b65d989e948` · **Callback:** `80–87` · **Zmrazený rozsah z 23. 10.:** `79–86` (jen historie, soubor se později změnil) · **Původní název:** `cs / en / sk_2026_10_02`

**Příprava:** Instance `AppLocalizationsCs`, `AppLocalizationsEn` a `AppLocalizationsSk`, text `settingsBolusMethodClassic`.

**Požadovaný assert contract:** Česky obsahuje „Korekce = (aktuální - korekční cíl) / ISF“, anglicky „Correction = (current - correction target) / ISF“ a slovensky „Korekcia = (aktuálna - korekčný cieľ) / ISF“.

**Meze:** Aserce `contains`; zbytek nápovědy se nekontroluje. Rovnice je text nápovědy, ne výpočet; ISF se v ní uvádí bez jednotky (mmol/l/U). Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

### Vlastní pomocné definice a registrace

<a id="symbol-113fecb811a3984c"></a>
#### `main`

**ID:** `SYMBOL-113fecb811a3984c` · **Umístění:** `11–89` · **Definice:** ř. 22 (rozsah začíná dokumentačním komentářem na ř. 11–21) · **Zmrazený rozsah z 23. 10.:** `11–88` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Lokální `void main()` registruje tři skupiny. Dokumentační komentář nad ní nese popis změny a příkaz spuštění.

<a id="symbol-2208dec511ff413e"></a>
#### `main.@group:1`

**ID:** `SYMBOL-2208dec511ff413e` · **Umístění:** `23–67` · **Zmrazený rozsah z 23. 10.:** `23–66` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Registruje skupinu „B1 profil — korekční cíl“ se čtyřmi případy.

<a id="symbol-1ce891cf13e82356"></a>
#### `main.@group:2`

**ID:** `SYMBOL-1ce891cf13e82356` · **Umístění:** `69–77` · **Zmrazený rozsah z 23. 10.:** `68–76` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Registruje skupinu „B1 karta dávky — řádek korekce“ se dvěma případy.

<a id="symbol-8cae60d7943388fc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-8cae60d7943388fc` · **Umístění:** `79–88` · **Zmrazený rozsah z 23. 10.:** `78–87` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Registruje skupinu „B1 nápověda „Klasický výpočet“ — stejné slovo“ s jedním případem.

## Modul 2: `na_pero_b6_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/na_pero_b6_2026_10_02_test.dart`

Mobilní testy B6 (medicínský audit 2026-10, M-014), karta dávky „Na pero“. Podle dokumentačního komentáře souboru (ř. 1–18) je zaokrouhlení na pero jen v zobrazení, nepředvyplňuje dávku a `suggested_dose` se nemění (A13); krok pera posílá mobil, výchozí pero je naposledy použité rychlé, jinak první rychlé, jinak 1,0 U, a Echo Plus má předvyplněno 0,5 U (B18); výpočet na pero je jen na serveru. Testované jednotky: [`NaPero`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-0801dd36d3aae6f3), [`NaPeroPole`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-4b20a93188620065), [`MealInsightCard.radekNaPero`](../mobile/karta-navrhu.md#symbol-7b623a6e111f60a2), [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823), [`krokVychozihoPera`](../mobile/novopen-nfc-driver.md#symbol-1417b8da4c74c40f), [`PenConfigSyncService.toWire`](../mobile/pera-zaloha.md#symbol-d27fa783a4a67a9e), [`PenConfigSyncService.fromWire`](../mobile/pera-zaloha.md#symbol-3943611b5d00895a) a [`InsulinDoseDao.getLastRapidPenSerial`](../mobile/inzulinove-davky-dao.md#symbol-53501b5cad40614e). Odpověď serveru staví helper `_odpoved`; řádek pera helper `_radek`. Skupina 4 používá databázi Drift v paměti. Proměnné bez vlastní identity: konfigurace per `rapid1`, `echo` a `bazal` skupiny 3 (ř. 182–194) a `db` skupiny 4 (ř. 226).

### Dohledatelné test cases

<a id="symbol-cb8f958134a5c060"></a>
#### 1. Přesný návrh zůstává, řádek na pero je vedle

**ID:** `SYMBOL-cb8f958134a5c060` · **Callback:** `80–88` · **Původní název:** `A13: suggested_dose zůstává přesný, na_pero je vedle`

**Příprava:** [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) nad výchozí odpovědí `_odpoved()` (návrh 5,6 U, řádky na pero 6 U, 6 U a 4 U).

**Požadovaný assert contract:** `suggestedDose` 5,6 U; `naPero` není `null`; řádek `navrh` má dávku 6,0 U a text „Na pero: 6 U“; [`NaPeroPole.proZalozku`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-c0778c4c281f0a1d) pro `icr` dává 4,0 U a pro `midi` 6,0 U.

**Meze:** Hodnoty na pero jsou pevné hodnoty atrapy; telefon je podle komentáře ř. 10–11 jen zobrazuje a test zaokrouhlení nepočítá. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-8461a69f64f2afc5"></a>
#### 2. Starý server bez pole nebo jiný tvar dá null

**ID:** `SYMBOL-8461a69f64f2afc5` · **Callback:** `90–97` · **Původní název:** `starý server bez pole / jiný tvar ⇒ null (řádek se neukáže)`

**Příprava:** Odpověď bez klíče `na_pero`; odpověď s `na_pero` = řetězec „x“; [`NaPero.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-59ad048f293b13a4) nad mapou jen s textem „bez čísla“ a nad `null`.

**Požadovaný assert contract:** Ve všech čtyřech případech `null`.

**Meze:** Název uvádí, že se řádek neukáže; test kartu nevykresluje, dokládá jen `null` v modelu. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-4506dd85d65edcba"></a>
#### 3. Méně než krok: číslo na pero chybí, text zůstává

**ID:** `SYMBOL-4506dd85d65edcba` · **Callback:** `99–111` · **Původní název:** `„méně než krok": číslo na pero chybí, text ano`

**Příprava:** [`NaPero.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-59ad048f293b13a4) nad řádkem `_radek` s celkem 0,7 U, dávkou `null`, stavem `mene_nez_krok` a textem s větou o nejmenší dávce 1 U.

**Požadovaný assert contract:** Výsledek není `null`; `davkaU` je `null`; `stav` je `mene_nez_krok`; [`NaPero.patriK`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-6f9c9086eb29ad77) pro 0,7 U je `true`.

**Meze:** Stav a text jsou pevná data atrapy (krok 1,0 U); test nedokládá, kdy server stav `mene_nez_krok` vytvoří. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-d9c9ca2227efbe7f"></a>
#### 4. Řádek patří k zobrazené dávce aktivní záložky

**ID:** `SYMBOL-d9c9ca2227efbe7f` · **Callback:** `115–119` · **Původní název:** `patří k zobrazené dávce aktivní záložky`

**Příprava:** Výchozí odpověď; [`MealInsightCard.radekNaPero`](../mobile/karta-navrhu.md#symbol-7b623a6e111f60a2) pro záložku `midi` se zobrazenou dávkou 5,6 U a pro `icr` se 4,3 U.

**Požadovaný assert contract:** Řádek `midi` má 6,0 U, řádek `icr` 4,0 U.

**Meze:** Statická funkce karty; karta se nevykresluje. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-5b6a2c4049e45cdb"></a>
#### 5. Po ruční úpravě dávky řádek zmizí

**ID:** `SYMBOL-5b6a2c4049e45cdb` · **Callback:** `122–126` (volání na ř. 121) · **Původní název:** `A13: po ruční úpravě dávky řádek zmizí (mluvil by o jiném čísle)`

**Příprava:** Výchozí odpověď (návrh 5,6 U); [`MealInsightCard.radekNaPero`](../mobile/karta-navrhu.md#symbol-7b623a6e111f60a2) pro `midi` se zobrazenou dávkou 6,0 U a 5,0 U.

**Požadovaný assert contract:** V obou případech `null`.

**Meze:** Zobrazená dávka se liší od návrhu; případ nezkoumá jiné odchylky než tyto dvě hodnoty. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-2e505d8ceea9831c"></a>
#### 6. Přesná nula a nula na stropu jsou bez řádku

**ID:** `SYMBOL-2e505d8ceea9831c` · **Callback:** `128–144` · **Původní název:** `přesná nula a „0 U na stropu" ⇒ bez řádku (vysvětlí je číslo)`

**Příprava:** Odpověď s návrhem 0,0 U, jen jednou záložkou a řádkem `navrh` ve stavu `nula` („Na pero: 0 U“); druhá odpověď s výchozím `na_pero` a `iob_strop` s `na_strope` = ano.

**Požadovaný assert contract:** [`MealInsightCard.radekNaPero`](../mobile/karta-navrhu.md#symbol-7b623a6e111f60a2) pro `midi` a 0,0 U dává `null`; pro odpověď na stropu a 5,6 U také `null`.

**Meze:** Název tvrdí, že tyto stavy vysvětlí číslo; test kartu nevykresluje. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-1a0f31579862a3be"></a>
#### 7. Jediná záložka: řádek hlavního návrhu

**ID:** `SYMBOL-1a0f31579862a3be` · **Callback:** `146–158` · **Původní název:** `jediná záložka ⇒ řádek hlavního návrhu`

**Příprava:** Odpověď bez `icr_suggestion` s krokem 0,5 U a řádkem `navrh` (5,6 U na 5,5 U, text „Na pero: 5,5 U“).

**Požadovaný assert contract:** [`MealInsightCard.radekNaPero`](../mobile/karta-navrhu.md#symbol-7b623a6e111f60a2) pro `midi` a 5,6 U vrátí řádek s textem „Na pero: 5,5 U“.

**Meze:** Řádky `z_historie` a `z_gramu` v odpovědi chybějí. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-fc4c706c207286f6"></a>
#### 8. Poznámka o zaokrouhlení dolů se přenese beze změny

**ID:** `SYMBOL-fc4c706c207286f6` · **Callback:** `160–178` · **Původní název:** `poznámka „zaokrouhleno dolů" se přenese beze změny`

**Příprava:** Odpověď s jedinou záložkou a řádkem `navrh` 5,6 U na 5 U s poznámkou „zaokrouhleno dolů — glykémie klesá“.

**Požadovaný assert contract:** Řádek pro `midi` a 5,6 U má `dolu` ano a poznámku přesně „zaokrouhleno dolů — glykémie klesá“.

**Meze:** `dolu` nastavuje helper `_radek` podle přítomnosti poznámky; důvod zaokrouhlení dolů test nedokládá. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-3f247213c1d7c994"></a>
#### 9. Echo Plus má krok 0,5 U, jinak 1,0 U, ruční krok má přednost

**ID:** `SYMBOL-3f247213c1d7c994` · **Callback:** `196–201` · **Původní název:** `Echo Plus předvyplněno 0,5; jinak 1,0; ruční krok má přednost`

**Příprava:** [`PenConfig.krokPeraU`](../mobile/novopen-nfc-driver.md#symbol-25e3c2589a70ac44) u `rapid1`, `echo` a jejich kopií s ručním krokem (`copyWith(doseStepU: …)`).

**Požadovaný assert contract:** `rapid1` 1,0 U; `echo` 0,5 U; `echo` s ručním krokem 1,0 U dá 1,0 U; `rapid1` s ručním krokem 0,5 U dá 0,5 U.

**Meze:** Krok je údaj konfigurace pera v U, ne dávka. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-7cfec8ce32808a76"></a>
#### 10. Výchozí krok: naposledy použité rychlé pero, jinak první rychlé, jinak 1,0 U

**ID:** `SYMBOL-7cfec8ce32808a76` · **Callback:** `203–210` · **Původní název:** `naposledy použité rychlé pero, jinak první rychlé, jinak 1,0`

**Příprava:** [`krokVychozihoPera`](../mobile/novopen-nfc-driver.md#symbol-1417b8da4c74c40f) nad seznamy konfigurací a sériovým číslem naposledy použitého pera.

**Požadovaný assert contract:** [`rapid1`, `echo`] a „E1“ dá 0,5 U; [`rapid1`, `echo`] a `null` dá 1,0 U; [`echo`, `rapid1`] a „neznámé“ dá 0,5 U; [`bazal`] a „L1“ dá 1,0 U; prázdný seznam dá 1,0 U.

**Meze:** Pero `bazal` má ruční krok 0,5 U, přesto se podle komentáře ř. 207 nepočítá, ani když bylo použité naposledy; výsledek je 1,0 U. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-40aff7119504513a"></a>
#### 11. Krok přežije uložení i serverovou zálohu

**ID:** `SYMBOL-40aff7119504513a` · **Callback:** `212–222` · **Původní název:** `krok přežije uložení i serverovou zálohu`

**Příprava:** Kopie `echo` s ručním krokem 1,0 U; `toJson`/`fromJson` [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823); [`PenConfigSyncService.toWire`](../mobile/pera-zaloha.md#symbol-d27fa783a4a67a9e) a [`PenConfigSyncService.fromWire`](../mobile/pera-zaloha.md#symbol-3943611b5d00895a).

**Požadovaný assert contract:** Po JSON zůstane krok 1,0 U; `echo` bez ručního kroku má po JSON krok `null`; zálohovací mapa má `dose_step_u` 1,0 U a zpětný převod krok 1,0 U; mapa pro `echo` klíč `dose_step_u` nemá.

**Meze:** Komentář ř. 219 uvádí, že nenastavený krok se na server neposílá; server se nevolá. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-8f960e5a8efb33f4"></a>
#### 12. Poslední rychlé pero z deníku přeskočí bazál a ruční zápis

**ID:** `SYMBOL-8f960e5a8efb33f4` · **Callback:** `256–264` (volání na ř. 255) · **Původní název:** `nejnovější rychlá dávka z pera; bazál a ruční zápis se přeskočí`

**Příprava:** Prázdná databáze; pak `davka` vloží čtyři dávky po 4 U: rychlou z pera R1 ve 2. 10. 2026 8:00 UTC, rychlou z E1 v 9:00, dlouhodobou z L1 v 10:00 a ruční rychlou bez pera v 11:00 UTC.

**Požadovaný assert contract:** [`InsulinDoseDao.getLastRapidPenSerial`](../mobile/inzulinove-davky-dao.md#symbol-53501b5cad40614e) na prázdné databázi `null`, po vložení „E1“.

**Meze:** Test nedokládá, jak se výsledek použije pro výchozí krok; to popisuje případ 10 téhož modulu jen nad seznamem konfigurací. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

### Vlastní pomocné definice a registrace

<a id="symbol-0c673fa8aaee6925"></a>
#### `_radek`

**ID:** `SYMBOL-0c673fa8aaee6925` · **Umístění:** `32–48` · **Role:** pomocná definice

Sestaví mapu jednoho řádku `na_pero`: `celkem_u` = `celkem` v U, `krok_u` 1,0 U, `stav` (výchozí `davka`), `davka_u` = `davka` v U nebo `null`, `dolu` = zda je zadaná `poznamka`, prázdné `duvody`, `text` (výchozí „Na pero: 6 U“) a `poznamka`. Použití: 4 z 12 případů modulu ([`main.@group:1.@test:3`](#symbol-4506dd85d65edcba), [`main.@group:2.@test:3`](#symbol-2e505d8ceea9831c), [`main.@group:2.@test:4`](#symbol-1a0f31579862a3be), [`main.@group:2.@test:5`](#symbol-fc4c706c207286f6)); v definici [`_odpoved`](#symbol-658a40ab09151f52).

<a id="symbol-658a40ab09151f52"></a>
#### `_odpoved`

**ID:** `SYMBOL-658a40ab09151f52` · **Umístění:** `50–76` · **Role:** pomocná definice

Sestaví odpověď `/suggest`: `suggestion_id` 42, `suggested_dose` = `suggested` (výchozí 5,6 U), jistota `high`, zdroj `midi`, `midi_count` 5, prázdná varování, `midi_suggestion` s dávkou `suggested`; při `obeZalozky` (výchozí ano) také `icr_suggestion` 4,3 U s ICR 10,0 g/U; časy 2. 10. 2026 10:00 a 10:15 UTC; `iob_strop`, je-li zadán; `na_pero` = zadané `naPero`, jinak krok 1,0 U a řádky `navrh` a `z_historie` (celkem `suggested`, na pero 6 U) a `z_gramu` (celkem 4,3 U, na pero 4 U). Použití: 7 z 12 případů modulu ([`main.@group:1.@test:1`](#symbol-cb8f958134a5c060), [`main.@group:1.@test:2`](#symbol-8461a69f64f2afc5), [`main.@group:2.@test:1`](#symbol-d9c9ca2227efbe7f), [`main.@group:2.@test:2`](#symbol-5b6a2c4049e45cdb), [`main.@group:2.@test:3`](#symbol-2e505d8ceea9831c), [`main.@group:2.@test:4`](#symbol-1a0f31579862a3be), [`main.@group:2.@test:5`](#symbol-fc4c706c207286f6)).

<a id="symbol-0ab71ce3761d5c4e"></a>
#### `main`

**ID:** `SYMBOL-0ab71ce3761d5c4e` · **Umístění:** `78–266` · **Role:** registrační kořen

Lokální `void main()` registruje čtyři skupiny.

<a id="symbol-34af7cfa4306a69a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-34af7cfa4306a69a` · **Umístění:** `79–112` · **Role:** registrační kořen

Registruje skupinu „B6 odpověď /suggest — pole na_pero“ se třemi případy.

<a id="symbol-c0b2619ba0391ac1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c0b2619ba0391ac1` · **Umístění:** `114–179` · **Role:** registrační kořen

Registruje skupinu „B6 karta — kdy se řádek „Na pero“ ukáže“ s pěti případy.

<a id="symbol-3dec46c7d93d7a97"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3dec46c7d93d7a97` · **Umístění:** `181–223` · **Role:** registrační kořen

Registruje skupinu „B18 krok výchozího pera“: konstantní konfigurace [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823) `rapid1` (R1, rychlé), `echo` (E1, rychlé, model Echo Plus) a `bazal` (L1, dlouhodobé, ruční krok 0,5 U) a tři případy.

<a id="symbol-f52108c0ca29cb32"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f52108c0ca29cb32` · **Umístění:** `225–265` · **Role:** registrační kořen

Registruje skupinu „B18 poslední rychlé pero z deníku dávek“: proměnnou `db`, `setUp`, `tearDown`, lokální funkci `davka` a jeden případ.

<a id="symbol-2f118d9507d31dc2"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-2f118d9507d31dc2` · **Umístění:** `228` · **Role:** registrační kořen

Před každým případem skupiny otevře novou databázi Drift v paměti (`AppDatabase.forTesting(NativeDatabase.memory())`).

<a id="symbol-8f30b9f092af3374"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-8f30b9f092af3374` · **Umístění:** `229` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

<a id="symbol-a7bd184aaf3b32aa"></a>
#### `main.@group:4.davka`

**ID:** `SYMBOL-a7bd184aaf3b32aa` · **Umístění:** `231–253` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-f52108c0ca29cb32)

Vloží přes `insulinDoseDao.insertDose` dávku 4 U inzulinu „NovoRapid“ typu `typ` s časem `ts`, `localUuid` „uuid-“ + `klic`, `userId` 1, klíčem idempotence `klic` a sériovým číslem pera `serial`; zdroj je `manual` bez pera, jinak `nfc`. Použití: 1 z 12 případů modulu ([`main.@group:4.@test:1`](#symbol-8f960e5a8efb33f4)).

## Modul 3: `nula_davky_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/nula_davky_2026_09_25_test.dart`

Mobilní testy V2a-Z (audit 2026-09-25, C05 / Q5 A): podle komentáře ř. 1–8 je návrh přesně 0 U kladné tvrzení „0 U — další inzulin není potřeba“, ne nedostatek dat ani výzva k jídlu; server posílá `no_more_insulin_needed` a `reason`. Vzorec dávky se nemění, testuje se jen parsování pole a text na kartě. Testované jednotky: [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e), [`BolusSuggestionResponse.hasSuggestion`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-32bf207bbd4a7503), [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b), [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396) a karta [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804). Návrhy 0,0 U a 4,5 U jsou pevné odpovědi atrapy `MockBolusApi`, ne výpočet. Skupina 2 používá databázi Drift v paměti a čerstvé CGM čtení 6,0 mmol/l před 2 min. Konstanta `_duvodServeru` (ř. 26) je serverový text nuly. Proměnné `db`, `api` a `odpoved` skupiny 2 (ř. 79–81) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-3502bfeff2b1ae9b"></a>
#### 1. Server pošle příznak nuly a důvod, appka je načte

**ID:** `SYMBOL-3502bfeff2b1ae9b` · **Callback:** `53–60` · **Původní název:** `⭐ server pošle příznak + reason ⇒ appka je načte`

**Příprava:** [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) nad `_json` s dávkou 0,0 U, `no_more_insulin_needed` ano a důvodem `_duvodServeru`.

**Požadovaný assert contract:** `noMoreInsulinNeeded` ano; `zeroDoseReason` je přesně „0 U — další inzulin není potřeba.“; [`BolusSuggestionResponse.hasSuggestion`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-32bf207bbd4a7503) ano (důvod aserce: nula je platný návrh).

**Meze:** Nula je pevná odpověď atrapy, ne výpočet. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-e680f56a2f11641e"></a>
#### 2. Starší server bez pole: příznak ne, důvod chybí

**ID:** `SYMBOL-e680f56a2f11641e` · **Callback:** `62–66` · **Původní název:** `starší server (bez pole) ⇒ false, chování beze změny`

**Příprava:** `_json` s dávkou 0,0 U bez příznaku a bez důvodu.

**Požadovaný assert contract:** `noMoreInsulinNeeded` ne; `zeroDoseReason` je `null`.

**Meze:** Název tvrdí, že se chování nemění; test čte jen tato dvě pole. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-9711144741a6118d"></a>
#### 3. Důvod výzvy k sacharidům se za důvod nuly nevydává

**ID:** `SYMBOL-9711144741a6118d` · **Callback:** `68–75` · **Původní název:** `reason „Sněz sacharidy" se za důvod nuly nevydává`

**Příprava:** `_json` s dávkou 0,0 U, důvodem „Vysoký IOB.“ a `eat_carbs_instead` ano, bez příznaku nuly.

**Požadovaný assert contract:** `noMoreInsulinNeeded` ne; `zeroDoseReason` je `null`; `eatCarbsReason` je „Vysoký IOB.“.

**Meze:** Název cituje text „Sněz sacharidy“; test používá důvod „Vysoký IOB.“. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-332e5232dc46140a"></a>
#### 4. Přesná nula: karta řekne, že další inzulin není potřeba

**ID:** `SYMBOL-332e5232dc46140a` · **Callback:** `157–169` (volání na ř. 156) · **Původní název:** `⭐ přesná nula ⇒ karta řekne „další inzulin není potřeba"`

**Příprava:** Odpověď atrapy s dávkou 0,0 U, příznakem nuly a důvodem `_duvodServeru`; `pumpCard`.

**Požadovaný assert contract:** Stav cubitu je [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396); jednou text „0.0 U“, jednou klíč `bolus_zero_dose_reason` a jednou text důvodu. Na konci se cubit zavře.

**Meze:** Komentář ř. 165 popisuje stav před opravou. Čerstvá glykemie 6,0 mmol/l je jen podmínka přípravy. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-562a679269228654"></a>
#### 5. Příznak bez textu: záložní text appky

**ID:** `SYMBOL-562a679269228654` · **Callback:** `171–178` · **Původní název:** `příznak bez textu ⇒ záložní text appky`

**Příprava:** Odpověď s dávkou 0,0 U a příznakem nuly bez důvodu; `pumpCard`.

**Požadovaný assert contract:** Jednou klíč `bolus_zero_dose_reason` a jednou text konstanty `kBolusZeroDoseFallback`.

**Meze:** Hodnota konstanty `kBolusZeroDoseFallback` se zde nečetla. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-d20b0a8fbdc4aabb"></a>
#### 6. Kontrola: běžná dávka 4,5 U bez textu o nule

**ID:** `SYMBOL-d20b0a8fbdc4aabb` · **Callback:** `181–190` (volání na ř. 180) · **Původní název:** `kontrola: běžná dávka 4,5 U ⇒ žádný text o nule`

**Příprava:** Odpověď s dávkou 4,5 U a příznakem nuly ne; `pumpCard`.

**Požadovaný assert contract:** Jednou text „4.5 U“; klíč `bolus_zero_dose_reason` chybí.

**Meze:** Karta zobrazuje dávku s desetinnou tečkou; název ji píše s čárkou. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-cd5825ce6e5cc646"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-cd5825ce6e5cc646` · **Umístění:** `24` · **Role:** pomocná definice

Atrapa `BolusCalculatorApiClient` (mocktail). Použití: v definici [`main.@group:2.@setUp:1`](#symbol-9e98f2e31c562dbb).

<a id="symbol-14bcbf6cdc45d067"></a>
#### `_json`

**ID:** `SYMBOL-14bcbf6cdc45d067` · **Umístění:** `28–47` · **Role:** pomocná definice

Sestaví odpověď `/suggest`: `suggestion_id` 5, `suggested_dose` = `davka` v U, jistota `high`, `midi_count` 5, prázdná varování, `eat_carbs_instead` = `eatCarbs` (výchozí ne); `no_more_insulin_needed` jen při zadaném `nula` a `reason` jen při zadaném `duvod`; `generated_at` teď a `expires_at` za 15 min. Použití: 6 z 6 případů modulu ([`main.@group:1.@test:1`](#symbol-3502bfeff2b1ae9b), [`main.@group:1.@test:2`](#symbol-e680f56a2f11641e), [`main.@group:1.@test:3`](#symbol-9711144741a6118d), [`main.@group:2.@testWidgets:1`](#symbol-332e5232dc46140a), [`main.@group:2.@testWidgets:2`](#symbol-562a679269228654), [`main.@group:2.@testWidgets:3`](#symbol-d20b0a8fbdc4aabb)).

<a id="symbol-0c08af21934514b5"></a>
#### `main`

**ID:** `SYMBOL-0c08af21934514b5` · **Umístění:** `49–192` · **Role:** registrační kořen

Lokální `void main()` inicializuje testovací vazbu Flutteru a registruje dvě skupiny.

<a id="symbol-37dc950771506c4d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-37dc950771506c4d` · **Umístění:** `52–76` · **Role:** registrační kořen

Registruje skupinu „C05 / Q5 A — DTO“ se třemi případy.

<a id="symbol-e4704dda7420aef6"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e4704dda7420aef6` · **Umístění:** `78–191` · **Role:** registrační kořen

Registruje skupinu „C05 / Q5 A — karta návrhu“: proměnné `db`, `api` a `odpoved`, `setUp`, `tearDown`, lokální funkci `pumpCard` a tři widgetové případy.

<a id="symbol-9e98f2e31c562dbb"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-9e98f2e31c562dbb` · **Umístění:** `83–119` · **Role:** registrační kořen

Před každým případem skupiny vyprázdní atrapu `SharedPreferences`, otevře databázi Drift v paměti, vytvoří `MockBolusApi` se stubem `suggest` (vrací aktuální `odpoved`), vynuluje `GetIt` a zaregistruje databázi. Vloží čerstvé CGM čtení 6,0 mmol/l s časem před 2 min (zdroj `dexcom_share`); podle komentáře ř. 106 bez něj kalkulačka návrh nedá.

<a id="symbol-e97a86c387874638"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-e97a86c387874638` · **Umístění:** `121–124` · **Role:** registrační kořen

Po každém případu skupiny vynuluje `GetIt` a zavře databázi.

<a id="symbol-fcbc21808f11e06b"></a>
#### `main.@group:2.pumpCard`

**ID:** `SYMBOL-fcbc21808f11e06b` · **Umístění:** `126–154` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-e4704dda7420aef6)

Vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) nad atrapou a DAO databáze, v `runAsync` zavolá [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) (jídlo 1, porce 1, 30 g sacharidů), vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) „Oběd“ v `MaterialApp` bez zadaného locale a dvakrát překreslí (podruhé po 50 ms). Vrátí cubit. Použití: 3 z 6 případů modulu ([`main.@group:2.@testWidgets:1`](#symbol-332e5232dc46140a), [`main.@group:2.@testWidgets:2`](#symbol-562a679269228654), [`main.@group:2.@testWidgets:3`](#symbol-d20b0a8fbdc4aabb)).

## Modul 4: `pizza_davka_dotaz_karta_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/pizza_davka_dotaz_karta_2026_10_02_test.dart`

Mobilní testy B8.2 (medicínský audit 2026-10, M-041; NOC-OTAZKY B26, 2. 10. 2026): karta [`PizzaDavkaDotazKarta`](../mobile/pizza-dotaz-a-volba.md#symbol-70a4f131be8766c0) „Byla to pizza dávka?“ a volba [`PizzaLabelVolba`](../mobile/pizza-dotaz-a-volba.md#symbol-02f95b4a8a1b71b0) v detailu dávky. Podle dokumentačního komentáře `main` (ř. 10–14) tu nic nepočítá dávku; odpověď jen označí dávku na serveru. Klient [`PizzaLabelApiClient`](../mobile/jidlo-klient-a-stitky.md#symbol-72e179415843cac7) nahrazuje vlastní atrapa `_FakeClient`, kterou `setUp` dosadí do statického `PizzaDavkaDotazKarta.clientOverride`; síť se nevolá. Dotaz [`PizzaDotaz`](../mobile/jidlo-klient-a-stitky.md#symbol-5a8c0270a40d5491) je dávka 10,0 U (ID 501) z 2. 10. 2026 19:30 místního času k jídlu „Pizza“ z 18:00 (ID události 77). Proměnné `client` (ř. 18) a `dotaz` (ř. 38–45) a pole atrapy `polozky`, `chyba`, `ulozenyLabel` a `ulozeno` (ř. 132–135) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-d5bda635e1efa841"></a>
#### 1. Dotaz ze serveru: karta s textem a třemi volbami

**ID:** `SYMBOL-d5bda635e1efa841` · **Callback:** `48–60` (volání na ř. 47) · **Původní název:** `dotaz ze serveru ⇒ karta s textem a třemi volbami`

**Příprava:** `polozky` atrapy = [`dotaz`]; vykreslí [`PizzaDavkaDotazKarta`](../mobile/pizza-dotaz-a-volba.md#symbol-70a4f131be8766c0) a počká na ustálení.

**Požadovaný assert contract:** Jednou klíč `pizza_davka_dotaz_karta`; jednou text „Dávka 10,0 U v 19:30 — byla to pizza dávka k jídlu Pizza (18:00)?“; jednou „Ano, pizza dávka“, „Ne, korekce“ a „Teď ne“.

**Meze:** Časy jsou místní; text dávky s desetinnou čárkou. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

<a id="symbol-8b0c1c7409e424be"></a>
#### 2. Volba „Ne, korekce“ uloží odpověď a karta zmizí

**ID:** `SYMBOL-8b0c1c7409e424be` · **Callback:** `63–77` (volání na ř. 62) · **Původní název:** `„Ne, korekce" ⇒ uloží „ne" k dávce a karta zmizí`

**Příprava:** Karta s `dotaz`; pak `polozky` = prázdný seznam (komentář: server už se neptá) a klepnutí na klíč `pizza_dotaz_ne`.

**Požadovaný assert contract:** `ulozeno` atrapy je přesně [(501, „ne“)]; klíč karty chybí. Nakonec test překreslí po 5 s a počká na ustálení, aby doběhla krátká zpráva (komentář ř. 74).

**Meze:** Uložení dokládá jen atrapa `_FakeClient.nastav`; server se nevolá. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

<a id="symbol-6da0c0323054d387"></a>
#### 3. Volba „Teď ne“: nic se neuloží a na tutéž dávku se už neptá

**ID:** `SYMBOL-6da0c0323054d387` · **Callback:** `80–95` (volání na ř. 79) · **Původní název:** `„Teď ne" ⇒ nic se neuloží a podruhé se na tutéž dávku neptá`

**Příprava:** Karta s `dotaz`; klepnutí na klíč `pizza_dotaz_pozdeji`; potom jiná obrazovka a nové vykreslení karty se stejnými `polozky`.

**Požadovaný assert contract:** `ulozeno` je prázdný; klíč karty chybí po klepnutí i po novém vykreslení.

**Meze:** Mechanismus odložení (atrapa `SharedPreferences` v tomtéž případu) se zde nečetl; případ dokládá jen chování v rámci jednoho běhu. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

<a id="symbol-e76c389e2069eee6"></a>
#### 4. Server neodpoví: karta se neukáže

**ID:** `SYMBOL-e76c389e2069eee6` · **Callback:** `98–103` (volání na ř. 97) · **Původní název:** `⛔ server neodpoví ⇒ karta se neukáže a nic nespadne`

**Příprava:** `chyba` atrapy = ano (`dotazy` vyhodí výjimku); vykreslí kartu a počká na ustálení.

**Požadovaný assert contract:** Klíč karty chybí.

**Meze:** Část názvu „nic nespadne“ je dána jen tím, že vykreslení doběhne bez výjimky; samostatná aserce na to není. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

<a id="symbol-8cd7dcd6f33ee77f"></a>
#### 5. Detail dávky bez serverového ID: jen vysvětlení

**ID:** `SYMBOL-8cd7dcd6f33ee77f` · **Callback:** `105–112` · **Původní název:** `detail dávky bez serverového id ⇒ jen vysvětlení`

**Příprava:** Vykreslí [`PizzaLabelVolba`](../mobile/pizza-dotaz-a-volba.md#symbol-02f95b4a8a1b71b0) se `serverDoseId` `null`.

**Požadovaný assert contract:** Jednou text obsahující „Odpověď půjde nastavit po synchronizaci dávky.“.

**Meze:** Volby štítku se nekontrolují. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

<a id="symbol-eb675660533e11b1"></a>
#### 6. Detail dávky: odpověď jde změnit

**ID:** `SYMBOL-eb675660533e11b1` · **Callback:** `114–126` · **Původní název:** `detail dávky ⇒ odpověď jde změnit`

**Příprava:** `ulozenyLabel` atrapy = „ano“; vykreslí [`PizzaLabelVolba`](../mobile/pizza-dotaz-a-volba.md#symbol-02f95b4a8a1b71b0) se `serverDoseId` 501; potom klepne na klíč `pizza_label_ne`.

**Požadovaný assert contract:** Volba `ChoiceChip` s klíčem `pizza_label_ano` je vybraná; po klepnutí je `ulozeno` přesně [(501, „ne“)] a vybraná je volba `pizza_label_ne`.

**Meze:** Uložení dokládá jen atrapa. Výpočetní karta CALC pro dotaz na pizza dávku neexistuje; technický popis je [Otázky, zrušená připomínka a neúplná dávka v Přehledu](../../technika/prehled-dotazy-a-varovani.md).

### Vlastní pomocné definice a registrace

<a id="symbol-a1c923a59e47fb5d"></a>
#### `main`

**ID:** `SYMBOL-a1c923a59e47fb5d` · **Umístění:** `10–127` · **Definice:** ř. 15 (rozsah začíná dokumentačním komentářem na ř. 10–14) · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu, deklaruje `client`, registruje `setUp` a `tearDown`, lokální funkci `app`, dotaz `dotaz` a šest widgetových případů bez skupiny.

<a id="symbol-4fca1f562c440ab9"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-4fca1f562c440ab9` · **Umístění:** `20–25` · **Role:** registrační kořen

Před každým případem vyprázdní a resetuje atrapu `SharedPreferences`, vytvoří nový `_FakeClient` a dosadí ho do statického `PizzaDavkaDotazKarta.clientOverride`.

<a id="symbol-813b8082b6502782"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-813b8082b6502782` · **Umístění:** `27–29` · **Role:** registrační kořen

Po každém případu vrátí `PizzaDavkaDotazKarta.clientOverride` na `null`.

<a id="symbol-eac42c07521c8866"></a>
#### `main.app`

**ID:** `SYMBOL-eac42c07521c8866` · **Umístění:** `31–36` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-a1c923a59e47fb5d)

Obalí widget do `MaterialApp` s locale `cs`, delegáty a jazyky `AppLocalizations` a `Scaffold` se `SingleChildScrollView`. Použití: 6 z 6 případů modulu ([`main.@testWidgets:1`](#symbol-d5bda635e1efa841), [`main.@testWidgets:2`](#symbol-8b0c1c7409e424be), [`main.@testWidgets:3`](#symbol-6da0c0323054d387), [`main.@testWidgets:4`](#symbol-e76c389e2069eee6), [`main.@testWidgets:5`](#symbol-8cd7dcd6f33ee77f), [`main.@testWidgets:6`](#symbol-eb675660533e11b1)).

<a id="symbol-931a72abe58cf3e1"></a>
#### `_FakeClient`

**ID:** `SYMBOL-931a72abe58cf3e1` · **Umístění:** `129–151` · **Role:** pomocná definice

Atrapa [`PizzaLabelApiClient`](../mobile/jidlo-klient-a-stitky.md#symbol-72e179415843cac7) bez sítě. Pole: `polozky` (seznam [`PizzaDotaz`](../mobile/jidlo-klient-a-stitky.md#symbol-5a8c0270a40d5491), výchozí prázdný), `chyba` (výchozí ne), `ulozenyLabel` a `ulozeno` (seznam dvojic ID dávky a štítku). Použití: v definici [`main.@setUp:1`](#symbol-4fca1f562c440ab9).

<a id="symbol-60c6066f275f7d55"></a>
#### `_FakeClient.new`

**ID:** `SYMBOL-60c6066f275f7d55` · **Umístění:** `130` · **Role:** pomocná definice · **Vlastník:** [`_FakeClient`](#symbol-931a72abe58cf3e1)

Konstruktor předá rodiči nový `Dio()`; přepsané metody ho nepoužívají. Použití: v definici [`main.@setUp:1`](#symbol-4fca1f562c440ab9).

<a id="symbol-82318fa8711b53d1"></a>
#### `_FakeClient.dotazy`

**ID:** `SYMBOL-82318fa8711b53d1` · **Umístění:** `137–141` · **Definice:** ř. 138 (rozsah začíná anotací na ř. 137) · **Role:** pomocná definice · **Vlastník:** [`_FakeClient`](#symbol-931a72abe58cf3e1)

Při `chyba` vyhodí `Exception` „offline“, jinak vrátí `polozky`. Použití: strojové hledání přímé volání v modulu nenašlo; atrapu dosadí `main.@setUp:1` do `PizzaDavkaDotazKarta.clientOverride` a přepisuje [`PizzaLabelApiClient.dotazy`](../mobile/jidlo-klient-a-stitky.md#symbol-5069668bbc0e24e4); volání z produkční karty se zde nečetlo.

<a id="symbol-1c66d0f7882d0a1f"></a>
#### `_FakeClient.label`

**ID:** `SYMBOL-1c66d0f7882d0a1f` · **Umístění:** `143–144` · **Definice:** ř. 144 (rozsah začíná anotací na ř. 143) · **Role:** pomocná definice · **Vlastník:** [`_FakeClient`](#symbol-931a72abe58cf3e1)

Vrátí `ulozenyLabel`. Použití: strojové hledání přímé volání v modulu nenašlo; přepisuje [`PizzaLabelApiClient.label`](../mobile/jidlo-klient-a-stitky.md#symbol-f3b11cd591750fd8); volání z produkční volby se zde nečetlo.

<a id="symbol-34363f630d8f56f0"></a>
#### `_FakeClient.nastav`

**ID:** `SYMBOL-34363f630d8f56f0` · **Umístění:** `146–150` · **Definice:** ř. 147 (rozsah začíná anotací na ř. 146) · **Role:** pomocná definice · **Vlastník:** [`_FakeClient`](#symbol-931a72abe58cf3e1)

Přidá do `ulozeno` dvojici ID dávky a štítku a uloží štítek do `ulozenyLabel`. Použití: strojové hledání přímé volání v modulu nenašlo; přepisuje [`PizzaLabelApiClient.nastav`](../mobile/jidlo-klient-a-stitky.md#symbol-159b25eff5c99773); volání z produkční karty se zde nečetlo, výsledek čtou případy přes `client.ulozeno`.

## Modul 5: `statistiky_inzulinu_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/statistiky_inzulinu_2026_09_2x_test.dart`

Mobilní testy V3-C (audit 2026-09-23, realizace 26. 9. 2026), obrazovka [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6). Podle dokumentačního komentáře souboru (ř. 1–15): M31 — období „Měsíc“ a „3 měsíce“ se dřív ptala za mezí serveru (IOB × CGM 168 h, stres 30 dní) a sekce hlásila chybu; teď se appka ptá nejvýš na meze serveru a zkrácení přizná popiskem. M32 — pozdě doběhnutá odpověď za týden nesmí přepsat měsíc; platí jen poslední načítání (`_requestGen`). Testované jednotky: [`popisekZkracenehoObdobi`](../mobile/inzulinove-statistiky-ui.md#symbol-126ee93e8741ff59), [`StatisticsService`](../mobile/statistiky-klient.md) (konstanty `maxIobCgmHours`, `maxStressDays`, metody `getIOBCGMOverlay` a `getStressCGM`) a stránka. HTTP obsluhuje `Dio` s interceptorem `fakeDio` bez spojení; databáze Drift je v paměti. Komentář ř. 12–14 uvádí, že Flutter se v běhu auditu nespouští a test ověří majitel. Typy `Odpoved` (ř. 41) a `Zaznam` (ř. 44), proměnná `binding` (ř. 111), lokalizace `l10n` skupiny 1 (ř. 121) a `db` skupiny 3 (ř. 166) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-fe3066ccd44cd57a"></a>
#### 1. Sekce ukazuje celé vybrané období: bez popisku

**ID:** `SYMBOL-fe3066ccd44cd57a` · **Callback:** `123–126` · **Původní název:** `sekce ukazuje celé vybrané období ⇒ žádný popisek`

**Příprava:** [`popisekZkracenehoObdobi`](../mobile/inzulinove-statistiky-ui.md#symbol-126ee93e8741ff59) s českými lokalizacemi pro vybrané a zobrazené období 7 a 7 dní a 30 a 30 dní.

**Požadovaný assert contract:** V obou případech `null`.

**Meze:** Jen čistá funkce popisku. Výpočetní karta CALC pro meze dotazů a popisek zkráceného období neexistuje; technický popis včetně tabulky mezí je [Inzulinové statistiky](../../technika/inzulinove-statistiky-ui.md).

<a id="symbol-5e6b8f925ec16b38"></a>
#### 2. Měsíc u IOB s mezí 7 dní: popisek „Jen posledních 7 dní“

**ID:** `SYMBOL-5e6b8f925ec16b38` · **Callback:** `128–137` · **Původní název:** `⭐ „Měsíc" u IOB (mez 7 dní) ⇒ „Jen posledních 7 dní"`

**Příprava:** [`popisekZkracenehoObdobi`](../mobile/inzulinove-statistiky-ui.md#symbol-126ee93e8741ff59) pro 30 dní vybraných a 7 dní zobrazených; pro 90 a 30 dní.

**Požadovaný assert contract:** Text obsahuje „posledních 7 dní“, resp. „posledních 30 dní“.

**Meze:** Aserce `contains`; celý text popisku se nekontroluje. Výpočetní karta CALC pro meze dotazů a popisek zkráceného období neexistuje; technický popis včetně tabulky mezí je [Inzulinové statistiky](../../technika/inzulinove-statistiky-ui.md).

<a id="symbol-d1c98d0b75358adf"></a>
#### 3. Služba se neptá za mez serveru: 2160 h a 90 dní dají 168 h a 30 dní

**ID:** `SYMBOL-d1c98d0b75358adf` · **Callback:** `141–160` · **Původní název:** `⭐ 2160 h / 90 dní ⇒ dotaz na 168 h / 30 dní`

**Příprava:** [`StatisticsService`](../mobile/statistiky-klient.md) nad `fakeDio` bez obsluh (odpověď 200 s prázdným seznamem); `getIOBCGMOverlay` se 2160 h a `getStressCGM` s 90 dny.

**Požadovaný assert contract:** `maxIobCgmHours` je 168 h, `maxStressDays` 30 dní; jediný dotaz na `/api/v1/statistics/iob-cgm-overlay` má `hours` 168 h a jediný dotaz na `/api/v1/statistics/stress-cgm` má `days` 30 dní.

**Meze:** Důvody asercí („víc je vždy 422“) jsou tvrzení autora testu o serveru; server se zde nečetl. Výpočetní karta CALC pro meze dotazů a popisek zkráceného období neexistuje; technický popis včetně tabulky mezí je [Inzulinové statistiky](../../technika/inzulinove-statistiky-ui.md).

<a id="symbol-e4c6dcb35d3d072f"></a>
#### 4. Tři období: IOB nejvýš 168 h, stres nejvýš 30 dní, zkrácení je vidět popiskem

**ID:** `SYMBOL-e4c6dcb35d3d072f` · **Callback:** `220–274` (volání na ř. 218) · **Původní název:** `⭐ M31: všechna tři období ⇒ IOB ≤ 168 h, stres ≤ 30 dní, zkrácení je vidět popiskem`

**Příprava:** `pripravDi` s `fakeDio`, který pro cestu IOB × CGM vrací `iobJson` a pro stres `stresJson`; `pumpStranku` (Týden), pak `prepni` na „Měsíc“ a na „3 měsíce“.

**Požadovaný assert contract:** Týden: klíče `stat_iob_obdobi` a `stat_stres_obdobi` chybějí. Měsíc: jednou `stat_iob_obdobi` s textem obsahujícím „posledních 7 dní“, `stat_stres_obdobi` chybí. 3 měsíce: jednou `stat_iob_obdobi` a jednou `stat_stres_obdobi` s „posledních 30 dní“. Dotazy: 3 na IOB × CGM s `hours` nejvýš 168 h a 3 na stres s `days` nejvýš 30 dní; dotazy na `/api/v1/statistics/cgm-stats` mají `days` přesně [7, 30, 90].

**Meze:** Sekce IOB a stresu dostávají 12 bodů a 12 párů; podle reference [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state) tak mají dost dat pro zobrazení. Ostatní cesty vracejí prázdný seznam. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-55dc856fddae0c11"></a>
#### 5. Pozdní odpověď za týden nepřepíše měsíc

**ID:** `SYMBOL-55dc856fddae0c11` · **Callback:** `278–310` (volání na ř. 276) · **Původní název:** `⭐ M32: pozdní odpověď za týden NEpřepíše měsíc (Týden → Měsíc, měsíc doběhne dřív)`

**Příprava:** `fakeDio` pro `/statistics/cgm-stats` drží odpověď, dokud test neotevře bránu pro 7 nebo 30 dní; odpověď má 1111 měření (7 dní) nebo 4444 (jinak). `pumpStranku` (týden visí), `prepni` na „Měsíc“ (měsíc visí), otevře bránu 30, pak bránu 7.

**Požadovaný assert contract:** Po dokončení měsíce je jednou text „4444“; po pozdním dokončení týdne zůstává jednou „4444“ a „1111“ chybí.

**Meze:** Podle reference [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state) se výsledky zapisují podle platné generace; test dokládá jen čísla na dlaždici měření. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

### Vlastní pomocné definice a registrace

<a id="symbol-0d6c147221bdf47d"></a>
#### `MockApiClient`

**ID:** `SYMBOL-0d6c147221bdf47d` · **Umístění:** `37` · **Role:** pomocná definice

Atrapa `ApiClient` (mocktail). Použití: v definici [`main.@group:3.pripravDi`](#symbol-e9292c8eda76f822).

<a id="symbol-d0f509e31c5bb5bd"></a>
#### `fakeDio`

**ID:** `SYMBOL-d0f509e31c5bb5bd` · **Umístění:** `46–72` · **Definice:** ř. 48 (rozsah začíná dokumentačním komentářem na ř. 46–47) · **Role:** pomocná definice

Vytvoří `Dio` s interceptorem bez spojení. Každý dotaz zapíše do `zaznam` (cesta → seznam kopií parametrů dotazu). Pro první cestu z `cesty`, kterou cesta dotazu končí, počká na obsluhu a vrátí odpověď 200 s jejími daty; neuvedená cesta dostane 200 s prázdným seznamem. Použití: 3 z 5 případů modulu ([`main.@group:2.@test:1`](#symbol-d1c98d0b75358adf), [`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f), [`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)).

<a id="symbol-8d0b8c9e304d0a33"></a>
#### `cgmStatsJson`

**ID:** `SYMBOL-8d0b8c9e304d0a33` · **Umístění:** `74–90` · **Role:** pomocná definice

Sestaví souhrn CGM: období 7 dní, průměr 7,2 mmol/l, SD 2,1 mmol/l, CV 29,0 %, GMI 6,6 % a 49,0 mmol/mol, TIR 72,0 %, TBR 3,0 % a 1,0 %, TAR 20,0 % a 4,0 %, počet měření = argument, aktivní senzor 96,0 %, rozmezí 3,9–10,0 mmol/l. Použití: 1 z 5 případů modulu ([`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)).

<a id="symbol-a5f90ee56fb39185"></a>
#### `iobJson`

**ID:** `SYMBOL-a5f90ee56fb39185` · **Umístění:** `92–99` · **Role:** pomocná definice

Sestaví 12 bodů IOB × CGM od 20. 9. 2026 10:00 UTC po 5 min: IOB 1,2 U, glykemie 6,0 až 7,1 mmol/l (krok 0,1 mmol/l). Použití: 1 z 5 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f)).

<a id="symbol-e8548b6a75e159b8"></a>
#### `stresJson`

**ID:** `SYMBOL-e8548b6a75e159b8` · **Umístění:** `101–108` · **Role:** pomocná definice

Sestaví 12 bodů stresu × CGM od 20. 9. 2026 10:00 UTC po 5 min: stres 20 až 75 (krok 5, bez jednotky), glykemie 6,5 mmol/l. Použití: 1 z 5 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f)).

<a id="symbol-9bf73cc4bad78fdf"></a>
#### `main`

**ID:** `SYMBOL-9bf73cc4bad78fdf` · **Umístění:** `110–312` · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu a pro automatizovanou vazbu nastaví výchozí časový limit případu 30 s, vypne varování Drift o více databázích a registruje tři skupiny.

<a id="symbol-957cfe5b4d9c3877"></a>
#### `main.@group:1`

**ID:** `SYMBOL-957cfe5b4d9c3877` · **Umístění:** `119–138` · **Role:** registrační kořen

Registruje skupinu „M31 — popisek zkráceného období“: při registraci načte české lokalizace `l10n` (komentář ř. 120: text je v ARB) a dva případy.

<a id="symbol-94d5f2ed93c169d1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-94d5f2ed93c169d1` · **Umístění:** `140–161` · **Role:** registrační kořen

Registruje skupinu „M31 — StatisticsService se nikdy neptá za mez serveru“ s jedním případem.

<a id="symbol-cf1471c665c57ab5"></a>
#### `main.@group:3`

**ID:** `SYMBOL-cf1471c665c57ab5` · **Umístění:** `165–311` · **Role:** registrační kořen

Registruje skupinu „InsulinStatisticsPage — M31 / M32“: proměnnou `db`, lokální funkce `pripravDi`, `pumpni`, `pumpStranku` a `prepni`, `tearDown` a dva widgetové případy.

<a id="symbol-e9292c8eda76f822"></a>
#### `main.@group:3.pripravDi`

**ID:** `SYMBOL-e9292c8eda76f822` · **Umístění:** `168–184` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cf1471c665c57ab5)

Vyprázdní atrapu `SharedPreferences`, otevře databázi Drift v paměti (`closeStreamsSynchronously`), vynuluje `GetIt` a zaregistruje databázi, `InsulinDoseDao`, `GlucoseReadingDao` a `MockApiClient`, jehož getter `dio` vrací předaný `Dio`. Použití: 2 z 5 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f), [`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)).

<a id="symbol-d6e19165dc29c3bc"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-d6e19165dc29c3bc` · **Umístění:** `186–189` · **Role:** registrační kořen

Po každém případu skupiny vynuluje `GetIt` a zavře databázi.

<a id="symbol-d1ac4ea9d5f0e8b0"></a>
#### `main.@group:3.pumpni`

**ID:** `SYMBOL-d1ac4ea9d5f0e8b0` · **Umístění:** `192–196` · **Dokumentační komentář:** ř. 191 (těsně před rozsahem inventáře) · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cf1471c665c57ab5)

Osmkrát překreslí po 50 ms. Dokumentační komentář uvádí, že `pumpAndSettle` by animace grafu vyčerpaly. Použití: 1 z 5 případů modulu ([`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)); v definicích [`main.@group:3.pumpStranku`](#symbol-57cf43156fe176d6), [`main.@group:3.prepni`](#symbol-13fd960bce4bf0de).

<a id="symbol-57cf43156fe176d6"></a>
#### `main.@group:3.pumpStranku`

**ID:** `SYMBOL-57cf43156fe176d6` · **Umístění:** `198–211` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cf1471c665c57ab5)

Nastaví plochu 1200 × 6000 bodů s poměrem 1,0, zaregistruje `addTearDown(tester.view.reset)` (odkaz na metodu, ř. 201, bez vlastní identity), vykreslí [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6) v `MaterialApp` s locale `cs` a zavolá `pumpni`. Použití: 2 z 5 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f), [`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)).

<a id="symbol-13fd960bce4bf0de"></a>
#### `main.@group:3.prepni`

**ID:** `SYMBOL-13fd960bce4bf0de` · **Umístění:** `213–216` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-cf1471c665c57ab5)

Klepne na první text `obdobi` (období) a zavolá `pumpni`. Použití: 2 z 5 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f), [`main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11)).

## Modul 6: `strop_davky_b2_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/strop_davky_b2_2026_10_02_test.dart`

Mobilní testy B2 a B2.1 (medicínský audit 2026-10): strop aktivního inzulinu s vysvětlením a tlačítkem „Ukázat spočtenou dávku (bez stropu)“, upozornění nad 40 % denní dávky a text „denní dávku zatím neznám“. Modelový příklad komentáře ř. 12–14: TDD 40 U, 40 % = 16 U, aktivní inzulin 6 U, výpočet 12 U, karta 10 U. Komentář ř. 21–22: výpočet dávky se v telefonu nemění a předvyplněná dávka zůstává dávka se stropem. Komentář ř. 16–19 popisuje stav před opravou. Testované jednotky: [`DoseLimitedInfo`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-431e7d529b1d050f), [`DoseLimitedInfo.jenStropAktivnihoInzulinu`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-f38ad5320296f193), [`IobStrop`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-096a8baab7cc9dc7), [`IobStrop.varovani`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb464e53287e12ca), [`IobStrop.textOdkryti`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb101cf82cc1e402), [`IobStrop.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-0eff2b503b2115da), [`BolusCalculatorApiClient.stropOdkryt`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-b5aa75eb38159dd1), [`desetinnaCarkaVTextu`](../mobile/jednotky-a-desetinna-carka.md#symbol-f5802e1fdb61c85d), [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) a karta [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804). Konstanty textů (ř. 43–65) jsou podle komentáře ř. 42 „přesně podle backendu“; backend se zde nečetl a stránka shodu netvrdí. Tyto texty v testu slouží jen jako pevné odpovědi atrapy. Soubor se po zmrazení 23. 10. změnil (474 → 477 řádků); rozsahy jsou čerstvé. Proměnné `db`, `api` a `odpoved` skupiny 2 (ř. 234–236) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-efed1ac4ddd67cf5"></a>
#### 1. Upozornění nad 40 % TDD v dose_limited: příznak varováno

**ID:** `SYMBOL-efed1ac4ddd67cf5` · **Callback:** `140–169` · **Zmrazený rozsah z 23. 10.:** `139–168` (jen historie, soubor se později změnil) · **Původní název:** `⭐ dose_limited „warning" (40 % TDD) ⇒ warned, box se ukáže`

**Příprava:** [`DoseLimitedInfo.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-649e558226bb6572) nad mapou: omezeno ne, upraveno ne, varováno ano, změněno ne, závažnost `warning`, původní i konečná dávka 18,0 U, událost `G_tdd40_warning` s mezí 16,0 U a zprávou `_textTdd40`; podruhé nad mapou jen se závažností `none`.

**Požadovaný assert contract:** `warned` ano, `changed` ano, `limited` ne, [`DoseLimitedInfo.jenStropAktivnihoInzulinu`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-f38ad5320296f193) ne; u druhé mapy `warned` ne.

**Meze:** Test požaduje `changed` ano, ačkoli vstupní mapa nese `changed` ne; odvození se zde nečetlo. Název zmiňuje, že se box ukáže; test kartu nevykresluje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-b478f39bdcc87531"></a>
#### 2. Jen strop aktivního inzulinu: G2 ano, G2 s absolutním stropem ne

**ID:** `SYMBOL-b478f39bdcc87531` · **Callback:** `171–188` · **Zmrazený rozsah z 23. 10.:** `170–187` (jen historie, soubor se později změnil) · **Původní název:** `jenStropAktivnihoInzulinu: jen G2 ano, G2 + G_abs ne`

**Příprava:** `_g2DoseLimited` z 12,0 U na 10,0 U; druhá mapa z 45,0 U na 30,0 U s přidanou událostí `G_abs_cap` z 38,0 U na 30,0 U.

**Požadovaný assert contract:** [`DoseLimitedInfo.jenStropAktivnihoInzulinu`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-f38ad5320296f193) je u první mapy ano, u druhé ne.

**Meze:** Hodnoty jsou pevná data atrapy, ne výpočet pojistek. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-e9e239650a1bca3f"></a>
#### 3. Strop aktivního inzulinu: náhradní text bez čísla bez stropu, odkrytí s číslem

**ID:** `SYMBOL-e9e239650a1bca3f` · **Callback:** `191–227` (volání na ř. 190) · **Zmrazený rozsah z 23. 10.:** `190–226` (jen historie, soubor se později změnil) · **Původní název:** `⭐ IobStrop: náhradní texty bez čísla bez stropu; odkrytí s číslem`

**Příprava:** [`IobStrop`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-096a8baab7cc9dc7) s IOB 6,0 U, dávkou bez stropu 12,0 U, se stropem 10,0 U a stropem 16,0 U; [`IobStrop.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-0eff2b503b2115da) se serverovými texty; strop s IOB 17,0 U, 3,0 U, 0,0 U a 16,0 U na stropu; strop jen s IOB 6,0 U.

**Požadovaný assert contract:** [`IobStrop.varovani`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb464e53287e12ca) začíná „🛑 Strop aktivního inzulinu: 10.0 U.“, neobsahuje „12.0“ a obsahuje „(16.0 U)“; [`IobStrop.textOdkryti`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb101cf82cc1e402) je přesně `_textOdkryti12`. Ze serveru: varování je přesně `_textStrop10` a odkrytí „ze serveru“. Na stropu: varování začíná „🛑 0 U — aktivní inzulin je na stropu.“ a neobsahuje „3.0“. Bez dávky bez stropu je odkrytí `null`.

**Meze:** Komentář ř. 198 popisuje text před opravou. Celé znění náhradního varování kontroluje modul 7 (U6-6). Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-243c0dbe49d11585"></a>
#### 4. IOB 6 U, výpočet 12 U: karta 10 U s vysvětlením, 12 U až po klepnutí a zápis jen prvního klepnutí

**ID:** `SYMBOL-243c0dbe49d11585` · **Callback:** `331–387` (volání na ř. 328) · **Zmrazený rozsah z 23. 10.:** `330–384` (jen historie, soubor se později změnil) · **Původní název:** `⭐ B2.1: IOB 6, výpočet 12 ⇒ 10 U + vysvětlení; 12 U až po klepnutí; předvyplněná dávka beze změny; zapíše se jen první klepnutí`

**Příprava:** Odpověď atrapy: návrh 10,0 U, odečet IOB −6,0 U, `iob_strop` (IOB 6 U, bez stropu 12 U, se stropem 10 U, strop 16 U, serverové texty `_textStrop10` a `_textOdkryti12`), `dose_limited` z `_g2DoseLimited` z 12,0 U na 10,0 U a obě zprávy ve `warnings`; `pumpCard`; třikrát `klepniUkazat`.

**Požadovaný assert contract:** Předvyplněná dávka (`editedDose`) je 10,0 U po celou dobu. Před klepnutím: jednou klíč `bolus_iob_strop`, jednou text `_textStrop10` převedený [`desetinnaCarkaVTextu`](../mobile/jednotky-a-desetinna-carka.md#symbol-f5802e1fdb61c85d) pro `cs`, jednou text `_textDoseLimitedG2`; žádný text s „12.0“ ani „12,0“; klíč `bolus_iob_strop_odkryto` chybí; jednou „Ukázat spočtenou dávku (bez stropu)“; jednou „→ 10,0 U“. Po 1. klepnutí: jednou klíč odkrytí, převedený `_textOdkryti12`, „Schovat spočtenou dávku“ a text obsahující „(12,0 → 10,0 U)“; `stropOdkryt` ano. Po 2. klepnutí klíč odkrytí chybí a „12.0“ ani „12,0“ nejsou vidět. Po 3. klepnutí je odkrytý text vidět a [`BolusCalculatorApiClient.stropOdkryt`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-b5aa75eb38159dd1) se zavolá právě jednou s ID návrhu 77.

**Meze:** Komentář ř. 363 uvádí v rozpisu pojistek „→ 10.0 U“ s tečkou, aserce ř. 364 hledá „→ 10,0 U“ s čárkou; platí kód (FIND-D3-1470). Komentář ř. 358 popisuje stav před opravou. Návrh 10,0 U je pevná odpověď atrapy. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-1ee441195958d105"></a>
#### 5. Na stropu: IOB 17 U dá 0 U, box se stropem, 3 U až po klepnutí

**ID:** `SYMBOL-1ee441195958d105` · **Callback:** `391–423` (volání na ř. 389) · **Zmrazený rozsah z 23. 10.:** `388–420` (jen historie, soubor se později změnil) · **Původní název:** `⭐ B2.1 na stropu: IOB 17 ⇒ 0 U, box „🛑 0 U …", 3 U až po klepnutí`

**Příprava:** Odpověď atrapy: návrh 0,0 U, jídlo 20,0 U, odečet IOB −17,0 U, důvod `_textNaStrope`, `iob_strop` (IOB 17 U, bez stropu 3 U, se stropem 0 U, strop 16 U, na stropu, texty `_textStrop0` a `_textOdkryti3`) a `_textStrop0` ve `warnings`; `pumpCard`; jednou `klepniUkazat`.

**Požadovaný assert contract:** `editedDose` 0,0 U před i po klepnutí; jednou převedený `_textStrop0`; převedený `_textOdkryti3` chybí a žádný text neobsahuje „Bez stropu“; po klepnutí je převedený `_textOdkryti3` vidět jednou; žádný text neobsahuje „Snězte“.

**Meze:** Komentář ř. 420 uvádí, že nemá být výzva k jídlu; aserce hledá jen slovo „Snězte“. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-0d2671041a773012"></a>
#### 6. 18 U nad 40 % TDD: box „Velká dávka“, dávka 18 U beze změny, text jen jednou

**ID:** `SYMBOL-0d2671041a773012` · **Callback:** `427–464` (volání na ř. 425) · **Zmrazený rozsah z 23. 10.:** `424–461` (jen historie, soubor se později změnil) · **Původní název:** `⭐ B2: 18 U nad 40 % TDD ⇒ oranžový box „Velká dávka", dávka 18 U beze změny, text jen jednou`

**Příprava:** Odpověď atrapy: návrh 18,0 U, `dose_limited` s varováním `G_tdd40_warning` (18,0 U, mez 16,0 U) a zprávou `_textTdd40`, `_textTdd40` ve `warnings`; `pumpCard`.

**Požadovaný assert contract:** `editedDose` 18,0 U; jednou klíč `bolus_dose_changed_box`; jednou „Velká dávka — zkontrolujte zadání“; „Dávka upravena“ chybí; jednou `_textTdd40`; žádný text s „Bezpečnostní pojistky“; klíč `bolus_iob_strop` chybí.

**Meze:** Název uvádí oranžový box; barva se nekontroluje. Komentář ř. 456 popisuje nadpis před opravou. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-620411db2800c238"></a>
#### 7. Neznámá denní dávka: text „Denní dávku zatím neznám …“ je vidět

**ID:** `SYMBOL-620411db2800c238` · **Callback:** `467–475` (volání na ř. 466) · **Zmrazený rozsah z 23. 10.:** `464–472` (jen historie, soubor se později změnil) · **Původní název:** `B2: TDD neznámý ⇒ „Denní dávku zatím neznám …" je vidět`

**Příprava:** Odpověď atrapy s návrhem 25,0 U a varováním `_textTddNeznam`; `pumpCard`.

**Požadovaný assert contract:** `editedDose` 25,0 U; jednou text „Denní dávku zatím neznám — kontrola 40 % neběží.“.

**Meze:** Text je pevné serverové varování atrapy; test nedokládá, kdy ho server pošle. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-81fc83dbf8cc494d"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-81fc83dbf8cc494d` · **Umístění:** `40` · **Zmrazený rozsah z 23. 10.:** `39` (jen historie, soubor se později změnil) · **Role:** pomocná definice

Atrapa `BolusCalculatorApiClient` (mocktail). Použití: v definici [`main.@group:2.@setUp:1`](#symbol-f610a1129a627c1f).

<a id="symbol-7e6589491135580b"></a>
#### `_json`

**ID:** `SYMBOL-7e6589491135580b` · **Umístění:** `67–107` · **Definice:** ř. 68 (rozsah začíná dokumentačním komentářem na ř. 67) · **Zmrazený rozsah z 23. 10.:** `66–106` (jen historie, soubor se později změnil) · **Role:** pomocná definice

Sestaví odpověď `suggest` (dokumentační komentář: hlavní návrh „Z gramů“): `suggestion_id` 77, `suggested_dose` = `davka` v U, zdroj `icr`, jistota `high`, `midi_count` 0, varování `warnings`, `no_more_insulin_needed` ne, `reason` jen je-li zadán, časy teď a za 15 min; `icr_suggestion` s dávkou `davka`, ICR 10,0 g/U a sacharidy `jidlo` × 10 g; rozpis: jídelní dávka `jidlo` (výchozí 18,0 U), korekce 0,0 U, odečet IOB `iobOdecet` (výchozí 0,0 U), trend 0,0 U, prázdné pojistky, cíl 6,0 mmol/l, ISF 2,0 mmol/l/U ze zdroje `manual`; `iob_strop` a `dose_limited` jen jsou-li zadány. Použití: 4 z 7 případů modulu ([`main.@group:2.@testWidgets:1`](#symbol-243c0dbe49d11585), [`main.@group:2.@testWidgets:2`](#symbol-1ee441195958d105), [`main.@group:2.@testWidgets:3`](#symbol-0d2671041a773012), [`main.@group:2.@testWidgets:4`](#symbol-620411db2800c238)).

<a id="symbol-156beb3f531e6ff6"></a>
#### `_g2DoseLimited`

**ID:** `SYMBOL-156beb3f531e6ff6` · **Umístění:** `109–131` · **Zmrazený rozsah z 23. 10.:** `108–130` (jen historie, soubor se později změnil) · **Role:** pomocná definice

Sestaví `dose_limited` pro strop aktivního inzulinu: omezeno ano, upraveno ne, varováno ne, změněno ano, závažnost `critical`, původní dávka `z` a konečná `na` v U, jediná událost `G2_kombiob_limit` druhu `cap` z `z` na `na` a zpráva (výchozí `_textDoseLimitedG2`). Použití: 2 z 7 případů modulu ([`main.@group:1.@test:2`](#symbol-b478f39bdcc87531), [`main.@group:2.@testWidgets:1`](#symbol-243c0dbe49d11585)).

<a id="symbol-faa4cbe46abd0604"></a>
#### `main`

**ID:** `SYMBOL-faa4cbe46abd0604` · **Umístění:** `133–477` · **Zmrazený rozsah z 23. 10.:** `132–474` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Lokální `void main()` inicializuje testovací vazbu Flutteru a registruje dvě skupiny.

<a id="symbol-f79a716ae3780e1a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f79a716ae3780e1a` · **Umístění:** `139–228` · **Zmrazený rozsah z 23. 10.:** `138–227` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Registruje skupinu „B2 / B2.1 — DTO“ se třemi případy.

<a id="symbol-d0312dcf04aa0375"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d0312dcf04aa0375` · **Umístění:** `233–476` · **Zmrazený rozsah z 23. 10.:** `232–473` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Registruje skupinu „B2.1 karta — strop aktivního inzulinu“: proměnné `db`, `api` a `odpoved`, `setUp`, `tearDown`, lokální funkce `dokresli`, `pumpCard` a `klepniUkazat` a čtyři widgetové případy.

<a id="symbol-f610a1129a627c1f"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-f610a1129a627c1f` · **Umístění:** `238–275` · **Zmrazený rozsah z 23. 10.:** `237–274` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Před každým případem skupiny vyprázdní atrapu `SharedPreferences`, otevře databázi Drift v paměti, vytvoří `MockBolusApi` se stubem `suggest` (vrací aktuální `odpoved`) a stubem [`BolusCalculatorApiClient.stropOdkryt`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-b5aa75eb38159dd1) (bez výsledku), vynuluje `GetIt`, zaregistruje databázi a vloží čerstvé CGM čtení 6,0 mmol/l s časem před 2 min (zdroj `dexcom_share`).

<a id="symbol-35e57db601d38aec"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-35e57db601d38aec` · **Umístění:** `277–280` · **Zmrazený rozsah z 23. 10.:** `276–279` (jen historie, soubor se později změnil) · **Role:** registrační kořen

Po každém případu skupiny vynuluje `GetIt` a zavře databázi.

<a id="symbol-18426e1b1b1e5066"></a>
#### `main.@group:2.dokresli`

**ID:** `SYMBOL-18426e1b1b1e5066` · **Umístění:** `282–287` · **Zmrazený rozsah z 23. 10.:** `281–286` (jen historie, soubor se později změnil) · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-d0312dcf04aa0375)

Překreslí čtyřikrát: hned, po 50 ms, hned a po 300 ms. Použití: v definicích [`main.@group:2.pumpCard`](#symbol-7be8dfab1c80318f), [`main.@group:2.klepniUkazat`](#symbol-915bc2cfecde235e).

<a id="symbol-7be8dfab1c80318f"></a>
#### `main.@group:2.pumpCard`

**ID:** `SYMBOL-7be8dfab1c80318f` · **Umístění:** `289–319` · **Zmrazený rozsah z 23. 10.:** `288–318` (jen historie, soubor se později změnil) · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-d0312dcf04aa0375)

Vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) nad atrapou a DAO databáze, v `runAsync` zavolá [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) (jídlo 1, porce 1, 180 g sacharidů), vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) „Oběd“ v `MaterialApp` s locale `cs` a zavolá `dokresli`. Vrátí cubit. Použití: 4 z 7 případů modulu ([`main.@group:2.@testWidgets:1`](#symbol-243c0dbe49d11585), [`main.@group:2.@testWidgets:2`](#symbol-1ee441195958d105), [`main.@group:2.@testWidgets:3`](#symbol-0d2671041a773012), [`main.@group:2.@testWidgets:4`](#symbol-620411db2800c238)).

<a id="symbol-915bc2cfecde235e"></a>
#### `main.@group:2.klepniUkazat`

**ID:** `SYMBOL-915bc2cfecde235e` · **Umístění:** `321–326` · **Zmrazený rozsah z 23. 10.:** `320–325` (jen historie, soubor se později změnil) · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-d0312dcf04aa0375)

Najde tlačítko s klíčem `bolus_iob_strop_ukazat`, posune ho do viditelné oblasti, klepne a zavolá `dokresli`. Použití: 2 z 7 případů modulu ([`main.@group:2.@testWidgets:1`](#symbol-243c0dbe49d11585), [`main.@group:2.@testWidgets:2`](#symbol-1ee441195958d105)).

## Modul 7: `u6_6_texty_karty_davky_2026_10_13_test.dart`

**Zdroj:** `mobile/test/presentation/u6_6_texty_karty_davky_2026_10_13_test.dart`

Mobilní testy U6-6 (13. 10. 2026): podle komentáře ř. 1–19 texty karty dávky vykají a nemají rod. Backendové texty hlídá [serverové dvojče `test_u6_6_texty_karty_davky_2026_10_13.py`](davka-zachrana-rozpad-strop-a-druha-davka.md#pymodule-backend-tests-test-u6-6-texty-karty-davky-2026-10-13); zde se hlídají řetězce v telefonu. Bod A čte zdrojáky `lib/presentation/widgets/meal_insight_card.dart` a `lib/data/remote/bolus_calculator_api_client.dart` jako text; bod B porovnává náhradní věty [`IobStrop.varovani`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb464e53287e12ca), [`IsfManualNesouhlas.popis`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-8e01785afc545243) a konstantu `kUsdaVlakninaText`. Komentář ř. 15–18 popisuje stav před opravou. Na úrovni souboru jsou bez vlastní identity seznam slov tykání `_tykani` (ř. 28–34), výjimky `_neDruhaOsoba` (ř. 37), třída písmen `_p` (ř. 39) a regulární výrazy `_slova` (ř. 41–45), `_druhaOsoba` (ř. 47–51), `_jsemMuzsky` (ř. 54–58) a `_literal` (ř. 60).

### Dohledatelné test cases

<a id="symbol-b74411fcd83418a8"></a>
#### 1. Zdrojáky karty a API klienta bez tykání

**ID:** `SYMBOL-b74411fcd83418a8` · **Callback:** `87–93` · **Původní název:** `A: zdrojáky karty a API klienta bez tykání (2026_10_13)`

**Příprava:** `_skenuj` nad `lib/presentation/widgets/meal_insight_card.dart` a `lib/data/remote/bolus_calculator_api_client.dart`; výsledky se sloučí.

**Požadovaný assert contract:** Mapa nálezů je prázdná (důvod aserce vypisuje nalezené řádky).

**Meze:** Test čte produkční zdroje jako text relativně k pracovnímu adresáři; tato reference je nečetla a výsledek netvrdí. Komentář ř. 9–11 mluví o řetězcích „mimo komentáře“; `_skenuj` přeskakuje jen celé řádky začínající `//` a prochází jen řetězce v jednoduchých uvozovkách. Komentář ř. 15–18 popisuje stav před opravou. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-017a86596f196ae6"></a>
#### 2. Náhradní text stropu aktivního inzulinu vyká

**ID:** `SYMBOL-017a86596f196ae6` · **Callback:** `95–111` · **Původní název:** `B: náhradní text stropu aktivního inzulinu vyká (2026_10_13)`

**Příprava:** [`IobStrop`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-096a8baab7cc9dc7) s IOB 6,0 U, dávkou bez stropu 12,0 U, se stropem 10,0 U a stropem 16,0 U, bez serverového textu.

**Požadovaný assert contract:** [`IobStrop.varovani`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cb464e53287e12ca) je přesně celá vykající věta, která začíná „🛑 Strop aktivního inzulinu: 10.0 U. Ještě vám působí 6.0 U inzulinu.“, uvádí 40 % „vaší denní dávky (16.0 U)“ a končí „rozhodujete vy.“; `_nalez` nad ní je prázdný.

**Meze:** Čísla jsou s desetinnou tečkou. Serverové texty modulu 6 tykají; ty se v této aserci nepoužívají. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-73bb19e5fef7635a"></a>
#### 3. Náhradní text nesouhlasu ručního ISF vyká

**ID:** `SYMBOL-73bb19e5fef7635a` · **Callback:** `113–124` · **Původní název:** `B: náhradní text nesouhlasu ručního ISF vyká (2026_10_13)`

**Příprava:** [`IsfManualNesouhlas.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-f48b0de69df5d159) nad mapou: ruční ISF 3,0, vypočtený 2,1 (mmol/l/U) a 22 korekcí.

**Požadovaný assert contract:** [`IsfManualNesouhlas.popis`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-8e01785afc545243) je přesně „Zadali jste ISF 3,0, z historie (22 korekcí) vychází 2,1. Smazat ruční, upravit, nebo nechat?“.

**Meze:** Text uvádí ISF bez jednotky. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-b0d9808b6db8c791"></a>
#### 4. Upozornění na sacharidy včetně vlákniny (USDA) vyká

**ID:** `SYMBOL-b0d9808b6db8c791` · **Callback:** `126–131` · **Původní název:** `B: upozornění USDA (vláknina) vyká (2026_10_13)`

**Příprava:** Žádná; čte se konstanta `kUsdaVlakninaText`.

**Požadovaný assert contract:** Hodnota je přesně „Sacharidy včetně vlákniny (USDA) — ověřte na etiketě.“.

**Meze:** Jen text. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

### Vlastní pomocné definice a registrace

<a id="symbol-bcd961bc9610528a"></a>
#### `_nalez`

**ID:** `SYMBOL-bcd961bc9610528a` · **Umístění:** `62–69` · **Role:** pomocná definice

Vrátí seznam nálezů v textu: celá slova ze seznamu `_tykani` (bez ohledu na velikost písmen, hranice podle písmen Unicode), slova končící na -eš, -íš nebo -áš kromě výjimek `_neDruhaOsoba` (váš, náš, příliš, nejspíš) a spojení „jsem“ se slovem končícím na -l (`_jsemMuzsky`). Použití: 1 z 4 případů modulu ([`main.@group:1.@test:2`](#symbol-017a86596f196ae6)); v definici [`_skenuj`](#symbol-36ffedba685f33da).

<a id="symbol-36ffedba685f33da"></a>
#### `_skenuj`

**ID:** `SYMBOL-36ffedba685f33da` · **Umístění:** `71–83` · **Role:** pomocná definice

Přečte soubor `cesta` po řádcích (relativní cesta, tedy vůči pracovnímu adresáři), přeskočí řádky, které po odříznutí mezer začínají `//`, a na ostatních projde řetězce v jednoduchých uvozovkách (`_literal`). Neprázdný výsledek `_nalez` zapíše pod klíč „cesta:řádek“. Vrátí mapu nálezů. Použití: 1 z 4 případů modulu ([`main.@group:1.@test:1`](#symbol-b74411fcd83418a8)).

<a id="symbol-d5406c5599d06e4b"></a>
#### `main`

**ID:** `SYMBOL-d5406c5599d06e4b` · **Umístění:** `85–133` · **Role:** registrační kořen

Lokální `void main()` registruje jednu skupinu.

<a id="symbol-2013d5322dc7f721"></a>
#### `main.@group:1`

**ID:** `SYMBOL-2013d5322dc7f721` · **Umístění:** `86–132` · **Role:** registrační kořen

Registruje skupinu „U6-6 — texty karty dávky vykají“ se čtyřmi případy.

## Modul 8: `pero_nfc_balik_p_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/utils/pero_nfc_balik_p_2026_09_30_test.dart`

Mobilní testy balíku P (30. 9. 2026) po incidentu pera NovoPen Echo Plus z 29. 9. 2026. Podle dokumentačního komentáře souboru (ř. 1–20) protokol pera testují JVM testy Androidu; zde je vrstva Dart. Komentář ř. 9–18 popisuje stav před opravou po bodech A až F. Kanál pera `_kanal` (`com.glucobite/novopen`) obsluhuje atrapa `setMockMethodCallHandler`; testovací sériové číslo pera je konstanta `_serial` (ř. 81). Úložiště dávek neznámé velikosti [`PenUnknownDoseStore`](../mobile/pero-nezname-davky.md#symbol-8bdb5b4b99b8a6aa) pracuje nad atrapou bezpečného úložiště `_storageNad`. Testované jednotky mimo jiné: [`NovoPen6NfcDriver`](../mobile/novopen-nfc-driver.md#symbol-f229fbb921120a6c), [`PenReadLog`](../mobile/logy-redakce-a-cteni-pera.md#symbol-f3a3ab21ae6b4912), [`PenScanGate`](../mobile/pen-sken-pomocne.md#symbol-4c636791f7777cfd), [`showPenScanSheet`](../mobile/pen-sken-panel.md#symbol-fef66617ec38c7ba), [`InsulinEntryPage`](../mobile/rucni-zapis-davky.md#symbol-4564fe57a5614bb4), [`NovoPen6NfcDriver.detectModel`](../mobile/novopen-nfc-driver.md#symbol-85ac2f8fe14c229e), [`updatePenModelAfterScan`](../mobile/pen-sken-pomocne.md#symbol-429ebbb79092a78a), [`PenStep`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-c0bbd2a13afbcd71), [`applyAutoPrimeForFirstImport`](../mobile/pridani-pera-pruvodce.md#symbol-51fa40094b5e38c3) a [`PenUnknownIobWarning`](../mobile/pen-neznama-davka-varovani.md#symbol-20563d0efbcef390). Pomocník `createMockUserSettingsService` a typ `MockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart` jsou mimo dávku a nečetly se; popis přípravy vychází jen z volání v testu. Na úrovni souboru jsou bez vlastní identity `_kanal` (ř. 80), `_serial` (ř. 81) a české lokalizace `_cs` (ř. 83); dále `trezor` v `main` (ř. 177), `ted` skupin 2 a 7 (ř. 296 a 874), `db`, `settings`, `volani` a `platforma` skupiny 3 (ř. 341–344), `dao` skupiny 4 (ř. 524) a `db`, `dao`, `settings` a `pravidla` skupiny 6 (ř. 775–778).

### Dohledatelné test cases

<a id="symbol-5384c0c11491526c"></a>
#### 1. Dávky neznámé velikosti se předají (čas ano, jednotky ne), log je bez jednotek

**ID:** `SYMBOL-5384c0c11491526c` · **Callback:** `197–239` (volání na ř. 196) · **Původní název:** `⭐ unknown_doses se předají (čas ano, jednotky ne); log bez jednotek`

**Příprava:** Kanál pera vrátí na `startNovoPenScan` `_odpovedPera` s dávkou 2 U před 30 min a dávkou neznámé velikosti před 10 min; [`NovoPen6NfcDriver`](../mobile/novopen-nfc-driver.md#symbol-f229fbb921120a6c) se zdrojem logu `sheet`, [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db).

**Požadovaný assert contract:** Jedna dávka; [`NovoPen6NfcDriver.lastScanResult`](../mobile/novopen-nfc-driver.md#symbol-256973651311b3f4) má jednu dávku neznámé velikosti se sériovým číslem `_serial` a model „Novo Nordisk A/S NovoPen“. [`PenReadLog.entries`](../mobile/logy-redakce-a-cteni-pera.md#symbol-314240e5b88df385) má jeden záznam: výsledek `success`, zdroj `sheet`, konec `watermark`, `unknown_count` 1, `release_sent` ano, bez klíče `units` a se sériovým číslem bez `_serial` (jen otisk). V `SharedPreferences` pod `PenReadLog.prefsKey` je jeden řetězec. [`DiagnosticsService.gatherReport`](../mobile/diagnostika.md#symbol-2ed44a715bce778d) obsahuje „--- NFC čtení pera“, „konec=watermark“ a „bez_velikosti=1“.

**Meze:** Odpověď kanálu je atrapa; nativní čtení se nevolá. Nastavení diagnostiky je `createMockUserSettingsService()`, které se nečetlo. Vazba: [CALC-NOVOPEN-ANDROID-RESULT](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result), [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention).

<a id="symbol-295d85a86908f8b9"></a>
#### 2. Chyba PEN_ENDED: čistá chyba s kódem a fází v logu

**ID:** `SYMBOL-295d85a86908f8b9` · **Callback:** `241–261` · **Původní název:** `chyba PEN_ENDED: čistá chyba s kódem + fáze v logu`

**Příprava:** Kanál pera vyhodí `PlatformException` s kódem `PEN_ENDED` a detaily: fáze `config`, konec `released_by_pen`, `rlre_sent` ano.

**Požadovaný assert contract:** [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db) vrátí prázdný seznam; `errorCode` je `PEN_ENDED`; záznam logu má výsledek `error`, kód `PEN_ENDED`, fázi `config` a `rlre_sent` ano.

**Meze:** Text chyby se nekontroluje. Vazba: [CALC-NOVOPEN-ANDROID-RESULT](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result), [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention).

<a id="symbol-1564a3b1154c264c"></a>
#### 3. Zrušení kvůli limitu se v logu jmenuje „timeout“

**ID:** `SYMBOL-1564a3b1154c264c` · **Callback:** `263–284` · **Původní název:** `zrušení kvůli limitu ⇒ log „timeout" (ne „cancel")`

**Příprava:** Kanál na `startNovoPenScan` vrátí nedokončenou budoucnost, na `stopNovoPenScan` ji ukončí chybou `SCAN_CANCELLED`; test počká nejvýš 50 kol fronty na start a zavolá [`NovoPen6NfcDriver.cancelScan`](../mobile/novopen-nfc-driver.md#symbol-80769603f1812a37) s důvodem `timeout`.

**Požadovaný assert contract:** Jediný záznam logu má výsledek `timeout`.

**Meze:** Název tvrdí „ne cancel“; aserce kontroluje jen hodnotu `timeout`. Vazba: [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention).

<a id="symbol-7c4a7d3fde3024f8"></a>
#### 4. Log drží nejvýš 50 čtení

**ID:** `SYMBOL-7c4a7d3fde3024f8` · **Callback:** `286–291` · **Původní název:** `log drží nejvýš 50 čtení`

**Příprava:** [`PenReadLog.append`](../mobile/logy-redakce-a-cteni-pera.md#symbol-63d2a9e6bc9f6a19) opakovaně `PenReadLog.maxEntries` + 5krát (zdroj „t“, výsledek `success`).

**Požadovaný assert contract:** [`PenReadLog.entries`](../mobile/logy-redakce-a-cteni-pera.md#symbol-314240e5b88df385) má přesně `PenReadLog.maxEntries` položek.

**Meze:** Test pracuje s konstantou, ne s číslem 50; hodnotu 50 uvádí název a reference [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention). Vazba: [CALC-PEN-READ-LOG-RETENTION](../../technika/logy-redakce-a-cteni-pera.md#calc-pen-read-log-retention).

<a id="symbol-c3b9078b7fac78e1"></a>
#### 5. Úložiště uloží, nezdvojí, vyřešenou nevzkřísí a starou neuloží

**ID:** `SYMBOL-c3b9078b7fac78e1` · **Callback:** `299–326` (volání na ř. 298) · **Původní název:** `uloží, nezdvojí (±90 s), vyřešenou nevzkřísí, starou neuloží`

**Příprava:** [`PenUnknownDoseStore.addFromScan`](../mobile/pero-nezname-davky.md#symbol-7ffcbca167c674e6) k času 29. 9. 2026 19:30 UTC: dávky v 18:49 a 18:53 a 1. 9. 2026 8:00 UTC; opakovaný sken 18:49:20; [`PenUnknownDoseStore.open`](../mobile/pero-nezname-davky.md#symbol-171d2be98a0b876e) pro `_serial`; [`PenUnknownDoseStore.markResolved`](../mobile/pero-nezname-davky.md#symbol-49014d7f53e0e50a) první a [`PenUnknownDoseStore.markDismissed`](../mobile/pero-nezname-davky.md#symbol-a769b25a9a2080b4) druhé; nový sken 18:53.

**Požadovaný assert contract:** První import přidá 2 a 1 je příliš stará; druhý nic nepřidá a 1 je známá; otevřené jsou 2; po vyřešení a zamítnutí nejsou otevřené žádné; třetí import nic nepřidá (vyřešené se znovu nevzkřísí).

**Meze:** Název uvádí ±90 s; test ověřuje jen rozdíl 20 s. Mez 90 s a věkový filtr popisuje reference [CALC-PEN-UNKNOWN-SCAN-DEDUP](../../technika/pero-nezname-davky-uloziste.md#calc-pen-unknown-scan-dedup). Vazba: [CALC-PEN-UNKNOWN-SCAN-DEDUP](../../technika/pero-nezname-davky-uloziste.md#calc-pen-unknown-scan-dedup).

<a id="symbol-817defb4b41911fb"></a>
#### 6. Okno pro varování u IOB: jen otevřené a mladší 6 h

**ID:** `SYMBOL-817defb4b41911fb` · **Callback:** `328–336` · **Původní název:** `okno pro varování u IOB: jen otevřené a mladší 6 h`

**Příprava:** [`PenUnknownDoseStore.addFromScan`](../mobile/pero-nezname-davky.md#symbol-7ffcbca167c674e6) dávek 2 h a 7 h před 29. 9. 2026 19:30 UTC; [`PenUnknownDoseStore.openWithin`](../mobile/pero-nezname-davky.md#symbol-19b7f8fab74bb633) s `kIobWarningWindow`.

**Požadovaný assert contract:** Jedna položka.

**Meze:** Hodnota konstanty `kIobWarningWindow` se nečetla; test dokládá jen, že 2 h je uvnitř a 7 h vně. Vazba: [CALC-PEN-UNKNOWN-WARNING-WINDOW](../../technika/pero-nezname-davky-uloziste.md).

<a id="symbol-1d9c153c317497e8"></a>
#### 7. Přenos jen s dávkou neznámé velikosti: ne „nic nového“, viditelný záznam, žádná dávka 0 U, vibrace

**ID:** `SYMBOL-1d9c153c317497e8` · **Callback:** `398–435` (volání na ř. 396) · **Původní název:** `⭐ C1: přenos JEN s dávkou bez velikosti ⇒ ne „nic nového", viditelný záznam „doplň", ⛔ žádná dávka 0 U, vibrace`

**Příprava:** Kanál pera zapisuje volání do `volani` a na start vrátí `_odpovedPera` jen s dávkou neznámé velikosti před 5 min; `otevri`.

**Požadovaný assert contract:** Text `addPenScanNoDoses` chybí; jednou text `penReadNoKnownSizeDoses` a jednou klíč `pen_unknown_block`; v DAO dávek není v rozsahu ±1 den žádný řádek (důvod: nepočítat jako 0 U); [`PenUnknownDoseStore.open`](../mobile/pero-nezname-davky.md#symbol-171d2be98a0b876e) má jednu položku; v `platforma` je volání `HapticFeedback.vibrate` s argumentem `HapticFeedbackType.mediumImpact`.

**Meze:** Texty se porovnávají s českými lokalizacemi `_cs`; jejich znění se nečetlo. Výpočetní karta CALC pro průběh skenovacího panelu a bránu čtení neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-1b924dd53fc789e6"></a>
#### 8. Běžící přenos limit neutne ani po 120 s

**ID:** `SYMBOL-1b924dd53fc789e6` · **Callback:** `438–468` (volání na ř. 437) · **Původní název:** `⭐ C2: běžící přenos se limitem ⛔ neutne (ani po 120 s)`

**Příprava:** Kanál na start vrátí nedokončenou budoucnost; `otevri`; zpráva platformy `onNovoPenTransferStarted`; překreslení po 120 s; pak dokončení `_odpovedPera()` bez dávek a desetkrát 100 ms.

**Požadovaný assert contract:** `volani` je po otevření i po 120 s přesně [`startNovoPenScan`]; po zprávě je jednou text `penReadTransferring`; po dokončení jednou `addPenScanNoDoses`.

**Meze:** Důvod aserce popisuje stav před opravou (stop po 45 s). Výpočetní karta CALC pro průběh skenovacího panelu a bránu čtení neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-7b7bcf9beb5b3857"></a>
#### 9. Po chybě jen „Zkusit znovu“ až po pauze 5 s, nic samo

**ID:** `SYMBOL-7b7bcf9beb5b3857` · **Callback:** `471–506` (volání na ř. 470) · **Původní název:** `⭐ C3: po chybě jen „Zkusit znovu" až po pauze 5 s, nic samo`

**Příprava:** Hodiny `PenScanGate.now` na 29. 9. 2026 20:00 (místní čas); start vyhodí `SCAN_ERROR` „Tag was lost.“; `otevri`; posun hodin o 5 s a překreslení po 1 s; překreslení po 60 s; klepnutí na klíč `pen_scan_retry`.

**Požadovaný assert contract:** Jednou text `penScanTagLost`; tlačítko opakování je nejdřív neaktivní a je vidět text `penReadRetryIn(5)`; po 5 s je aktivní; po 60 s proběhl start jednou (důvod: žádné automatické opakování); v `platforma` je `HapticFeedback.vibrate` bez argumentu; po klepnutí proběhly dva starty.

**Meze:** Pauzu řídí atrapa hodin; reálný čas se neměří. Výpočetní karta CALC pro průběh skenovacího panelu a bránu čtení neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-05f01b5ac29e90e5"></a>
#### 10. Brána čtení: nikdy souběžně, pauza 5 s

**ID:** `SYMBOL-05f01b5ac29e90e5` · **Callback:** `508–519` · **Původní název:** `PenScanGate: nikdy souběžně, pauza 5 s`

**Příprava:** Hodiny `PenScanGate.now` = proměnná `t` od 29. 9. 2026 20:00; [`PenScanGate.tryBegin`](../mobile/pen-sken-pomocne.md#symbol-c1b7078ec0ff5802), [`PenScanGate.end`](../mobile/pen-sken-pomocne.md#symbol-4399a6223036bf46) a posuny o 4 s a 1 s.

**Požadovaný assert contract:** První `tryBegin` ano, druhý ne (souběžně ne); po `end` ne (pauza); po 4 s ne; po 5 s ano.

**Meze:** Jen statická brána; sken se nespouští. Výpočetní karta CALC pro průběh skenovacího panelu a bránu čtení neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-d583052efaaf5a60"></a>
#### 11. Ruční zápis: 1 U, „+“, 1,5 U a do databáze jde 1,5 U

**ID:** `SYMBOL-d583052efaaf5a60` · **Callback:** `578–589` · **Původní název:** `⭐ 1 U → „+" → 1,5 U a do DB jde 1.5`

**Příprava:** `otevriZapis` s [`InsulinEntryPage`](../mobile/rucni-zapis-davky.md#symbol-4564fe57a5614bb4); klepnutí na klíč `insulin_entry_plus`; `uloz`.

**Požadovaný assert contract:** Nejdřív jednou „1 U“, po klepnutí jednou „1,5 U“; zachycený jediný `insertDose` atrapy DAO má množství 1,5 U.

**Meze:** Důvod aserce popisuje stav před opravou (2 U). DAO je atrapa. Výpočetní karta CALC pro krok ručního zápisu dávky neexistuje; technický popis je [Ruční dávka: od návrhu k místnímu zápisu](../../technika/rucni-zapis-davky.md).

<a id="symbol-216eb7c8b8c10482"></a>
#### 12. Ruční zápis nejméně 0,5 U

**ID:** `SYMBOL-216eb7c8b8c10482` · **Callback:** `591–600` · **Původní název:** `nejméně 0,5 U`

**Příprava:** `otevriZapis` s [`InsulinEntryPage`](../mobile/rucni-zapis-davky.md#symbol-4564fe57a5614bb4); klepnutí na klíč `insulin_entry_minus`.

**Požadovaný assert contract:** Jednou „0,5 U“; tlačítko minus je neaktivní.

**Meze:** Ukládání se netestuje. Výpočetní karta CALC pro krok ručního zápisu dávky neexistuje; technický popis je [Ruční dávka: od návrhu k místnímu zápisu](../../technika/rucni-zapis-davky.md).

<a id="symbol-a012097d22575dbd"></a>
#### 13. Doplnění dávky neznámé velikosti: čas z pera, záznam vyřešen, bez vazby na čekající návrh

**ID:** `SYMBOL-a012097d22575dbd` · **Callback:** `604–638` (volání na ř. 602) · **Původní název:** `⭐ doplnění dávky bez velikosti: čas z pera, záznam vyřešen, ⛔ bez vazby na čekající návrh bolusu`

**Příprava:** `SharedPreferences` s čekajícím návrhem ID 77 a jeho časem; [`PenUnknownDoseStore.addFromScan`](../mobile/pero-nezname-davky.md#symbol-7ffcbca167c674e6) dávky neznámé velikosti před 1 h; `otevriZapis` s [`InsulinEntryPage`](../mobile/rucni-zapis-davky.md#symbol-4564fe57a5614bb4) s časem, ID záznamu a úložištěm; „+“ a `uloz`.

**Požadovaný assert contract:** Zachycený záznam má 1,5 U, čas shodný s časem z pera a `bolusSuggestionId` `null` (zpětná dávka se neváže na čekající návrh); [`PenUnknownDoseStore.open`](../mobile/pero-nezname-davky.md#symbol-171d2be98a0b876e) je prázdný.

**Meze:** DAO je atrapa; synchronizace a náplň jsou atrapy se stuby. Výpočetní karta CALC pro krok ručního zápisu dávky neexistuje; technický popis je [Ruční dávka: od návrhu k místnímu zápisu](../../technika/rucni-zapis-davky.md).

<a id="symbol-03c7816c12690ed2"></a>
#### 14. Formát množství v ručním zápisu

**ID:** `SYMBOL-03c7816c12690ed2` · **Callback:** `640–644` · **Původní název:** `formát množství`

**Příprava:** [`InsulinEntryPage.formatUnits`](../mobile/rucni-zapis-davky.md#symbol-c49329b7d47b6750) pro 2 U a 1,5 U v `cs` a 1,5 U v `en`.

**Požadovaný assert contract:** „2“, „1,5“ a „1.5“.

**Meze:** Jen statický formát. Výpočetní karta CALC pro krok ručního zápisu dávky neexistuje; technický popis je [Ruční dávka: od návrhu k místnímu zápisu](../../technika/rucni-zapis-davky.md).

<a id="symbol-516cf22602f88d19"></a>
#### 15. Echo Plus čte týž NFC driver a 1,5 U projde

**ID:** `SYMBOL-516cf22602f88d19` · **Callback:** `650–663` (volání na ř. 649) · **Původní název:** `⭐ PenRegistry: Echo Plus čte týž NFC driver (1,5 U projde)`

**Příprava:** Kanál pera vrátí `_odpovedPera` s dávkou 1,5 U z 29. 9. 2026 12:00 UTC a modelem „NovoPen Echo Plus“; driver z [`PenRegistry.getDriver`](../mobile/cgm-kontrakty-zdroje-registr.md#symbol-2c00b40b34a7f151) pro `PenType.novoPenEchoPlus`; [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db).

**Požadovaný assert contract:** Množství dávek je přesně [1,5 U].

**Meze:** Důvod aserce popisuje stav před opravou (prázdný seznam). Vazba: [CALC-NOVOPEN-ANDROID-RESULT](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

<a id="symbol-68ada031509ac6eb"></a>
#### 16. Rozpoznání modelu: „echo“ nebo půljednotky jsou Echo Plus

**ID:** `SYMBOL-68ada031509ac6eb` · **Callback:** `665–682` · **Původní název:** `detectModel: „echo" nebo půljednotky = Echo Plus`

**Příprava:** [`NovoPen6NfcDriver.detectModel`](../mobile/novopen-nfc-driver.md#symbol-85ac2f8fe14c229e) pro surový model „NovoPen Echo Plus“; „Novo Nordisk A/S NovoPen“ s jednotkami [2, 1,5] U a [2, 3] U; „NovoPen 6“.

**Požadovaný assert contract:** [`PenModel`](../mobile/novopen-nfc-driver.md#symbol-1a4cdfc987b80552) `echoPlus`, `echoPlus`, `null` a `novoPen6`.

**Meze:** Jen statická funkce. Výpočetní karta CALC pro rozpoznání modelu pera neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-7af8e58e5664990f"></a>
#### 17. Model se uloží k peru, pořadí per zůstane a Echo se nepřepíše

**ID:** `SYMBOL-7af8e58e5664990f` · **Callback:** `685–719` (volání na ř. 684) · **Původní název:** `⭐ model se uloží k peru (bez migrace), pořadí per zůstane, Echo se nepřepíše`

**Příprava:** Nastavení s konfiguracemi A („Fiasp“) a `_serial` („Echo“) a stubem zápisu; [`updatePenModelAfterScan`](../mobile/pen-sken-pomocne.md#symbol-429ebbb79092a78a) s modelem „Novo Nordisk A/S NovoPen“ a jednotkami [2, 1,5] U, potom s [2, 3] U.

**Požadovaný assert contract:** Poprvé `echoPlus`; pořadí ID [A, `_serial`]; druhé pero je Echo Plus se surovým modelem „Novo Nordisk A/S NovoPen“; model přežije JSON. Podruhé zůstává `echoPlus`.

**Meze:** Název uvádí „bez migrace“; test to dokládá jen JSON konfigurace. Výpočetní karta CALC pro rozpoznání modelu pera neexistuje; technický popis je [Od otevření skenu k místnímu importu pera](../../technika/nfc-sken-a-import.md).

<a id="symbol-28f75fdd0ccd05cf"></a>
#### 18. Starý JSON pera bez modelu dá model null

**ID:** `SYMBOL-28f75fdd0ccd05cf` · **Callback:** `722–730` (volání na ř. 721) · **Původní název:** `starý JSON pera bez modelu ⇒ model null (výchozí = dnešní chování)`

**Příprava:** [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823).fromJson nad mapou s ID „X“, názvem „N“ a typem `rapid`.

**Požadovaný assert contract:** `model` je `null` a `toJson` neobsahuje klíč `model`.

**Meze:** Jen převod JSON. Výpočetní karta CALC pro uložení konfigurace pera neexistuje; technický popis je [Konfigurace per: záloha, podtypy a barvy](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-c6b2db7dd3a294e2"></a>
#### 19. Průvodce v2: Echo Plus jde zvolit a ukáže upozornění

**ID:** `SYMBOL-c6b2db7dd3a294e2` · **Callback:** `733–770` (volání na ř. 732) · **Původní název:** `⭐ průvodce v2: Echo Plus jde zvolit + upozornění`

**Příprava:** Nastavení `createMockUserSettingsService()` v `GetIt`; atrapa profilu vrací `null`; [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) s atrapou oznamovatele nastavení, `LibreLinkUpService` a prázdným `sendHeartbeatNow`; `addTearDown(cubit.close)` (odkaz na metodu, ř. 745, bez vlastní identity); krok [`PenStep`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-c0bbd2a13afbcd71) v `Builder`.

**Požadovaný assert contract:** Položka `ListTile` „NovoPen Echo Plus“ je aktivní; po klepnutí je typ pera ve stavu cubitu `kPenTypeEchoPlus`; jednou klíč `wizard_pen_echo_plus_warning` a jednou text `penReadEchoPlusWarning`.

**Meze:** Důvod aserce popisuje stav před opravou („Podpora připravována“). Výpočetní karta CALC pro volbu pera v průvodci neexistuje; technický popis je [Kontrakt pera a skutečné NFC cesty](../../technika/pero-kontrakt-a-nfc-cesty.md).

<a id="symbol-2ee77bf77d261022"></a>
#### 20. Prostřik je výchozí vypnutý: první import beze změny

**ID:** `SYMBOL-2ee77bf77d261022` · **Callback:** `830–842` · **Původní název:** `⛔ výchozí vypnuto ⇒ první import beze změny`

**Příprava:** `prvniImport` (2,0 U a 4,0 U po 2 min); [`applyAutoPrimeForFirstImport`](../mobile/pridani-pera-pruvodce.md#symbol-51fa40094b5e38c3) s pravidlem vypnuto.

**Požadovaný assert contract:** Žádné značky; žádný řádek není prostřik; mapa `pravidla` je prázdná.

**Meze:** Databáze Drift v paměti; nastavení je atrapa. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-60ea8e22408e2447"></a>
#### 21. Prostřik zapnutý v průvodci: 2 U a 4 U do 5 min dají 2 U prostřik; vrácení vrátí celé načtení

**ID:** `SYMBOL-60ea8e22408e2447` · **Callback:** `845–869` (volání na ř. 844) · **Původní název:** `⭐ zapnuto v průvodci: 2 U + 4 U do 5 min ⇒ 2 U prostřik; „Vrátit" vrátí celé načtení`

**Příprava:** `prvniImport`; [`applyAutoPrimeForFirstImport`](../mobile/pridani-pera-pruvodce.md#symbol-51fa40094b5e38c3) s pravidlem zapnuto; potom [`undoWholeAutoPrimeImport`](../mobile/pridani-pera-pruvodce.md#symbol-82f22780f64d88a3) se zpětným krokem [`undoAutoPrime`](../mobile/pera-prostriky.md#symbol-3132d8daf780697a).

**Požadovaný assert contract:** Jedna značka; první řádek 2,0 U je prostřik, druhý ne; pravidlo pro `_serial` je uložené jako zapnuté (pravidlo se uloží k peru); vrácení vrátí 1 a žádný řádek už není prostřik.

**Meze:** Rozdíl časů je 2 min; mez 5 min z názvu test neověřuje. „Celé načtení“ dokládá jen počet 1 a zrušené označení. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-0136c3b669058a4e"></a>
#### 22. Otevřená dávka neznámé velikosti mladší 6 h: varování

**ID:** `SYMBOL-0136c3b669058a4e` · **Callback:** `876–896` · **Původní název:** `otevřená dávka bez velikosti < 6 h ⇒ varování`

**Příprava:** [`PenUnknownDoseStore.addFromScan`](../mobile/pero-nezname-davky.md#symbol-7ffcbca167c674e6) dávky 2 h před 29. 9. 2026 20:00 UTC; [`PenUnknownIobWarning`](../mobile/pen-neznama-davka-varovani.md#symbol-20563d0efbcef390) s úložištěm a hodinami `ted`; 50 ms v `runAsync` a překreslení.

**Požadovaný assert contract:** Jednou klíč `pen_unknown_iob_warning` a jednou text `penReadIobUnknownWarning(6)`.

**Meze:** Varování je jen zobrazení; IOB ani dávka se nemění. Vazba: [CALC-PEN-UNKNOWN-WARNING-WINDOW](../../technika/pero-nezname-davky-uloziste.md).

<a id="symbol-1ef49887dc856737"></a>
#### 23. Bez otevřené dávky nebo se starší dávkou: nic

**ID:** `SYMBOL-1ef49887dc856737` · **Callback:** `899–918` (volání na ř. 898) · **Původní název:** `bez otevřené dávky (nebo starší) ⇒ nic (dnešní chování)`

**Příprava:** Totéž s dávkou 7 h před `ted`.

**Požadovaný assert contract:** Klíč `pen_unknown_iob_warning` chybí.

**Meze:** Případ bez záznamu v úložišti test zvlášť nezkouší. Vazba: [CALC-PEN-UNKNOWN-WARNING-WINDOW](../../technika/pero-nezname-davky-uloziste.md).

### Vlastní pomocné definice a registrace

<a id="symbol-743f7319910cb249"></a>
#### `_MockStorage`

**ID:** `SYMBOL-743f7319910cb249` · **Umístění:** `66` · **Role:** pomocná definice

Atrapa `FlutterSecureStorage` (mocktail). Použití: v definici [`_storageNad`](#symbol-792bb435174e19c9).

<a id="symbol-2069e326788c19ab"></a>
#### `_MockCartridge`

**ID:** `SYMBOL-2069e326788c19ab` · **Umístění:** `68` · **Role:** pomocná definice

Atrapa `InsulinCartridgeService` (mocktail). Použití: v definicích [`main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34), [`main.@group:4.@setUp:1`](#symbol-743387427ef3a20c).

<a id="symbol-a63edf97caecfe29"></a>
#### `_MockReminder`

**ID:** `SYMBOL-a63edf97caecfe29` · **Umístění:** `70` · **Role:** pomocná definice

Atrapa `InsulinCartridgeReminderService` (mocktail). Použití: v definici [`main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34).

<a id="symbol-2ac6924566592344"></a>
#### `_MockDoseDao`

**ID:** `SYMBOL-2ac6924566592344` · **Umístění:** `72` · **Role:** pomocná definice

Atrapa `InsulinDoseDao` (mocktail). Použití: v definici [`main.@group:4.@setUp:1`](#symbol-743387427ef3a20c).

<a id="symbol-57f189209dda1601"></a>
#### `_MockSync`

**ID:** `SYMBOL-57f189209dda1601` · **Umístění:** `74` · **Role:** pomocná definice

Atrapa `SyncService` (mocktail). Použití: v definici [`main.@group:4.@setUp:1`](#symbol-743387427ef3a20c).

<a id="symbol-efe5b79baf6de2ce"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-efe5b79baf6de2ce` · **Umístění:** `76` · **Role:** pomocná definice

Atrapa `ProfileRepository` (mocktail). Použití: 1 z 23 případů modulu ([`main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2)).

<a id="symbol-2e28c751ee0da86b"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-2e28c751ee0da86b` · **Umístění:** `78` · **Role:** pomocná definice

Atrapa `AppSettingsNotifier` (mocktail). Použití: 1 z 23 případů modulu ([`main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2)).

<a id="symbol-7eb0f6e1f58a3854"></a>
#### `_messenger`

**ID:** `SYMBOL-7eb0f6e1f58a3854` · **Umístění:** `85–86` · **Role:** pomocná definice

Getter na úrovni souboru: vrátí testovací `defaultBinaryMessenger` z `TestDefaultBinaryMessengerBinding.instance`. Přes něj test nastavuje atrapy kanálů a posílá zprávy z platformy. Použití: 7 z 23 případů modulu ([`main.@group:1.@test:1`](#symbol-5384c0c11491526c), [`main.@group:1.@test:2`](#symbol-295d85a86908f8b9), [`main.@group:1.@test:3`](#symbol-1564a3b1154c264c), [`main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8), [`main.@group:3.@testWidgets:2`](#symbol-1b924dd53fc789e6), [`main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857), [`main.@group:5.@test:1`](#symbol-516cf22602f88d19)); v definicích [`main.@tearDown:1`](#symbol-e1e6cf0bf25654a5), [`main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34).

<a id="symbol-792bb435174e19c9"></a>
#### `_storageNad`

**ID:** `SYMBOL-792bb435174e19c9` · **Umístění:** `88–105` · **Definice:** ř. 89 (rozsah začíná dokumentačním komentářem na ř. 88) · **Role:** pomocná definice

Vytvoří `_MockStorage` nad mapou `trezor` (dokumentační komentář: sdílené testem): čtení klíče vrátí hodnotu z mapy, zápis s hodnotou ji uloží a zápis s `null` klíč odstraní. Vrátí úložiště. Použití: v definici [`main.@setUp:1`](#symbol-5b14bc3a1f5c8136).

<a id="symbol-b6724b98d65b24fc"></a>
#### `_odpovedPera`

**ID:** `SYMBOL-b6724b98d65b24fc` · **Umístění:** `107–149` · **Definice:** ř. 108 (rozsah začíná dokumentačním komentářem na ř. 107) · **Role:** pomocná definice

Sestaví JSON odpovědi kanálu pera (dokumentační komentář: formát `NovoPenPlugin.kt` po balíku P): model (výchozí „Novo Nordisk A/S NovoPen“), `serial` = `_serial`, `start_time` 0; `doses` z dvojic čas a jednotky (`timestamp_ms`, `units` v U, `pen_serial`, nulové surové časy); `unknown_doses` z časů (jen `timestamp_ms` a `pen_serial`); `read_log` (výchozí: fáze `done`, konec `watermark`, 12 výměn, 40 přenosů, 1 dávka čtení, 1200 ms, 1 platný a 1 neznámý záznam, uvolnění odesláno a potvrzeno, perem neuvolněno, model). Použití: 4 z 23 případů modulu ([`main.@group:1.@test:1`](#symbol-5384c0c11491526c), [`main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8), [`main.@group:3.@testWidgets:2`](#symbol-1b924dd53fc789e6), [`main.@group:5.@test:1`](#symbol-516cf22602f88d19)).

<a id="symbol-7d59baf50f331da5"></a>
#### `_app`

**ID:** `SYMBOL-7d59baf50f331da5` · **Umístění:** `151–156` · **Role:** pomocná definice

Obalí obrazovku do `MaterialApp` s locale `cs` a delegáty a jazyky `AppLocalizations`. Použití: 3 z 23 případů modulu ([`main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2), [`main.@group:7.@testWidgets:1`](#symbol-0136c3b669058a4e), [`main.@group:7.@testWidgets:2`](#symbol-1ef49887dc856737)); v definicích [`main.@group:3.otevri`](#symbol-259b2def86ef7388), [`main.@group:4.otevriZapis`](#symbol-80b6870c78234e0e).

<a id="symbol-46c926fa113e97cf"></a>
#### `main`

**ID:** `SYMBOL-46c926fa113e97cf` · **Umístění:** `158–920` · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu, vypne varování Drift o více databázích, registruje `setUpAll`, `setUp` a `tearDown` modulu, deklaruje `trezor` a registruje sedm skupin A až G.

<a id="symbol-e33eb78647ef427c"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-e33eb78647ef427c` · **Umístění:** `162–175` · **Role:** registrační kořen

Jednou před případy modulu zaregistruje jako záložní hodnotu pro `any()` záznam `InsulinDosesTableCompanion.insert` (1 U rychlého inzulinu „x“, uživatel 1, zdroj `manual`, časy 1. 1. 2026 UTC).

<a id="symbol-5b14bc3a1f5c8136"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-5b14bc3a1f5c8136` · **Umístění:** `179–184` · **Role:** registrační kořen

Před každým případem modulu vyprázdní atrapu `SharedPreferences`, založí prázdný `trezor`, dosadí `_storageNad(trezor)` do `PenUnknownDoseStore.storageOverride` a zavolá [`PenScanGate.reset`](../mobile/pen-sken-pomocne.md#symbol-a2b71eead5c4c4c0).

<a id="symbol-e1e6cf0bf25654a5"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-e1e6cf0bf25654a5` · **Umístění:** `186–192` · **Role:** registrační kořen

Po každém případu modulu vrátí `PenUnknownDoseStore.storageOverride` na `null`, resetuje `PenScanGate`, zruší atrapy kanálu pera a platformového kanálu a vynuluje `GetIt`.

<a id="symbol-0f0e58f9c20f0e44"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0f0e58f9c20f0e44` · **Umístění:** `195–292` · **Role:** registrační kořen

Registruje skupinu „A — driver: dávky bez velikosti + trvalý log čtení“ se čtyřmi případy.

<a id="symbol-8ccf48b5680d5d9b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8ccf48b5680d5d9b` · **Umístění:** `295–337` · **Role:** registrační kořen

Registruje skupinu „B — úložiště dávek neznámé velikosti“: čas `ted` 29. 9. 2026 19:30 UTC a dva případy.

<a id="symbol-200f0b2cc188db50"></a>
#### `main.@group:3`

**ID:** `SYMBOL-200f0b2cc188db50` · **Umístění:** `340–520` · **Role:** registrační kořen

Registruje skupinu „C — skenovací sheet“: proměnné `db`, `settings`, `volani` a `platforma`, `setUp`, `tearDown`, lokální funkci `otevri`, tři widgetové případy a jeden běžný případ.

<a id="symbol-cd7dfe87e8d8bf34"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-cd7dfe87e8d8bf34` · **Umístění:** `346–371` · **Role:** registrační kořen

Před každým případem skupiny otevře databázi Drift v paměti, vyprázdní seznamy `volani` a `platforma`, vytvoří nastavení `createMockUserSettingsService()` se stubem jediné konfigurace pera (`_serial`, „Fiasp“, rychlé), zaregistruje do `GetIt` nastavení, DAO dávek, `AccountScope` a atrapy náplně a připomínky a atrapou platformového kanálu zapisuje volání do `platforma`.

<a id="symbol-62c952bbd1282a73"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-62c952bbd1282a73` · **Umístění:** `373–375` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

<a id="symbol-259b2def86ef7388"></a>
#### `main.@group:3.otevri`

**ID:** `SYMBOL-259b2def86ef7388` · **Umístění:** `377–394` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-200f0b2cc188db50)

Vykreslí `Scaffold` s tlačítkem „sken“, které otevře [`showPenScanSheet`](../mobile/pen-sken-panel.md#symbol-fef66617ec38c7ba), klepne na něj a desetkrát překreslí po 100 ms. Použití: 3 z 23 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8), [`main.@group:3.@testWidgets:2`](#symbol-1b924dd53fc789e6), [`main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857)).

<a id="symbol-6371f9f505b0562b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-6371f9f505b0562b` · **Umístění:** `523–645` · **Role:** registrační kořen

Registruje skupinu „D — O10: ruční zápis po 0,5 U (výpočet beze změny)“: proměnnou `dao`, `setUp`, lokální funkce `otevriZapis` a `uloz`, tři widgetové případy a jeden běžný případ.

<a id="symbol-743387427ef3a20c"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-743387427ef3a20c` · **Umístění:** `526–549` · **Role:** registrační kořen

Před každým případem skupiny vytvoří atrapy DAO, synchronizace a náplně se stuby: dávky pro IOB prázdný seznam, hledání podle klíče idempotence `null`, vložení dávky vrátí 1, synchronizace prázdný `SyncResult`, záznam dávky do náplně `null`. Zaregistruje je do `GetIt` spolu s `AccountScope` a nastavením `createMockUserSettingsService()`.

<a id="symbol-80b6870c78234e0e"></a>
#### `main.@group:4.otevriZapis`

**ID:** `SYMBOL-80b6870c78234e0e` · **Umístění:** `551–568` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-6371f9f505b0562b)

Vykreslí `Scaffold` s tlačítkem „otevřít“, které přes `Navigator` otevře předanou stránku, klepne na něj a počká na ustálení. Použití: 3 z 23 případů modulu ([`main.@group:4.@testWidgets:1`](#symbol-d583052efaaf5a60), [`main.@group:4.@testWidgets:2`](#symbol-216eb7c8b8c10482), [`main.@group:4.@testWidgets:3`](#symbol-a012097d22575dbd)).

<a id="symbol-5113093e5cf317c4"></a>
#### `main.@group:4.uloz`

**ID:** `SYMBOL-5113093e5cf317c4` · **Umístění:** `570–576` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-6371f9f505b0562b)

Najde tlačítko s klíčem `insulin_entry_save`, posune ho do viditelné oblasti, počká na ustálení, klepne a znovu počká. Použití: 2 z 23 případů modulu ([`main.@group:4.@testWidgets:1`](#symbol-d583052efaaf5a60), [`main.@group:4.@testWidgets:3`](#symbol-a012097d22575dbd)).

<a id="symbol-c7fda9b142ea0706"></a>
#### `main.@group:5`

**ID:** `SYMBOL-c7fda9b142ea0706` · **Umístění:** `648–771` · **Role:** registrační kořen

Registruje skupinu „E — O9 Echo Plus + model pera“ se čtyřmi běžnými a jedním widgetovým případem.

<a id="symbol-bcdf427ede0a89e4"></a>
#### `main.@group:6`

**ID:** `SYMBOL-bcdf427ede0a89e4` · **Umístění:** `774–870` · **Role:** registrační kořen

Registruje skupinu „F — O11: prostřik v průvodci přidáním pera“: proměnné `db`, `dao`, `settings` a `pravidla`, `setUp`, `tearDown`, lokální funkce `prvniImport` a `radky` a dva případy.

<a id="symbol-d1c774528c82745e"></a>
#### `main.@group:6.@setUp:1`

**ID:** `SYMBOL-d1c774528c82745e` · **Umístění:** `780–800` · **Role:** registrační kořen

Před každým případem skupiny otevře databázi Drift v paměti, vezme její DAO dávek, založí prázdnou mapu `pravidla` a vytvoří nastavení se stuby: uložení pravidla prostřiku zapíše [`PenAutoPrimeSettings`](../mobile/nastaveni-prostriku.md#symbol-2f83c1cabb1cb246) do `pravidla` podle sériového čísla, čtení vrátí uložené pravidlo, jinak vypnuté.

<a id="symbol-e91b8bd6f8cc91fc"></a>
#### `main.@group:6.@tearDown:1`

**ID:** `SYMBOL-e91b8bd6f8cc91fc` · **Umístění:** `802` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

<a id="symbol-cac8260632edb1f2"></a>
#### `main.@group:6.prvniImport`

**ID:** `SYMBOL-cac8260632edb1f2` · **Umístění:** `804–822` · **Role:** pomocná definice · **Vlastník:** [`main.@group:6`](#symbol-bcdf427ede0a89e4)

Sestaví dvě dávky pera `_serial` rychlého inzulinu „Fiasp“ ze zdroje `novopen6`: 2,0 U v 29. 9. 2026 12:00 UTC (klíč k1) a 4,0 U ve 12:02 UTC (klíč k2). Importuje je přes [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) pro uživatele 1 a vrátí vložené řádky. Použití: 2 z 23 případů modulu ([`main.@group:6.@test:1`](#symbol-2ee77bf77d261022), [`main.@group:6.@test:2`](#symbol-60ea8e22408e2447)).

<a id="symbol-549256479f2d9af3"></a>
#### `main.@group:6.radky`

**ID:** `SYMBOL-549256479f2d9af3` · **Umístění:** `824–828` · **Role:** pomocná definice · **Vlastník:** [`main.@group:6`](#symbol-bcdf427ede0a89e4)

Načte dávky z DAO v rozsahu 28. 9. až 30. 9. 2026 UTC a seřadí je podle času vzestupně. Použití: 2 z 23 případů modulu ([`main.@group:6.@test:1`](#symbol-2ee77bf77d261022), [`main.@group:6.@test:2`](#symbol-60ea8e22408e2447)).

<a id="symbol-7a3c44ba43fa2c55"></a>
#### `main.@group:7`

**ID:** `SYMBOL-7a3c44ba43fa2c55` · **Umístění:** `873–919` · **Role:** registrační kořen

Registruje skupinu „G — varování u návrhu dávky / IOB (jen zobrazení)“: čas `ted` 29. 9. 2026 20:00 UTC a dva widgetové případy.

## Dohledatelnost vnořených callbacků

Vnořený callback není samostatný test case. Má původní ID a vlastníka s vlastní kotvou na této stránce. Typové callbacky `when`, `thenAnswer`, `verify`, predikáty `where`, `map` a komparátor `sort` mají popis ověřený u každého řádku ve zdroji; callbacky s logikou jsou označené.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-f825c113aee2eed2"></a>`SYMBOL-f825c113aee2eed2` · `88–101` | `main.@group:2.@setUp:1.@when:1`, `when` | [registrace `main.@group:2.@setUp:1`](#symbol-9e98f2e31c562dbb) · `nula_davky_2026_09_25_test.dart` | Zachytí `api.suggest` s `any` pro dvanáct pojmenovaných argumentů. |
| <a id="symbol-76178307a6c3fe20"></a>`SYMBOL-76178307a6c3fe20` · `101` | `main.@group:2.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-9e98f2e31c562dbb) · `nula_davky_2026_09_25_test.dart` | Vrátí aktuální `odpoved`. |
| <a id="symbol-68da071f660b1a2f"></a>`SYMBOL-68da071f660b1a2f` · `133` | `main.@group:2.pumpCard.@runAsync:1`, `runAsync` | [helper `main.@group:2.pumpCard`](#symbol-fcbc21808f11e06b) · `nula_davky_2026_09_25_test.dart` | Zavolá `loadSuggestion` pro jídlo 1, porci 1 a 30 g sacharidů. |
| <a id="symbol-c393151cfb5fe482"></a>`SYMBOL-c393151cfb5fe482` · `144` | `main.@group:2.pumpCard.@onConfirm:1`, `onConfirm` | [helper `main.@group:2.pumpCard`](#symbol-fcbc21808f11e06b) · `nula_davky_2026_09_25_test.dart` | Prázdná obsluha potvrzení. |
| <a id="symbol-b8d4f107644dbc00"></a>`SYMBOL-b8d4f107644dbc00` · `145` | `main.@group:2.pumpCard.@onCancel:1`, `onCancel` | [helper `main.@group:2.pumpCard`](#symbol-fcbc21808f11e06b) · `nula_davky_2026_09_25_test.dart` | Prázdná obsluha zrušení. |
| <a id="symbol-aa614335f1c443b5"></a>`SYMBOL-aa614335f1c443b5` · `51–70` | `fakeDio.@onRequest:1`, `onRequest` s logikou | [helper `fakeDio`](#symbol-d0f509e31c5bb5bd) · `statistiky_inzulinu_2026_09_2x_test.dart` | Zapíše dotaz do `zaznam`, najde první cestu s `endsWith`, počká na obsluhu a vrátí 200 s jejími daty; jinak 200 s prázdným seznamem. |
| <a id="symbol-02f5faaeb92d8e5c"></a>`SYMBOL-02f5faaeb92d8e5c` · `53` | `fakeDio.@onRequest:1.@putIfAbsent:1`, `putIfAbsent` | [helper `fakeDio`](#symbol-d0f509e31c5bb5bd) · `statistiky_inzulinu_2026_09_2x_test.dart` | Pro novou cestu vytvoří prázdný seznam parametrů. |
| <a id="symbol-2eae64ef491c59f4"></a>`SYMBOL-2eae64ef491c59f4` · `182` | `main.@group:3.pripravDi.@when:1`, `when(...).thenReturn` | [helper `main.@group:3.pripravDi`](#symbol-e9292c8eda76f822) · `statistiky_inzulinu_2026_09_2x_test.dart` | Zachytí getter `api.dio`; navazující `thenReturn` vrátí předaný `Dio`. |
| <a id="symbol-7ae8366f295c4ff2"></a>`SYMBOL-7ae8366f295c4ff2` · `225` | `main.@group:3.@testWidgets:1.@callback:1`, obsluha cesty IOB × CGM | [případ `main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f) · `statistiky_inzulinu_2026_09_2x_test.dart` | Vrátí `iobJson()`. |
| <a id="symbol-40aeadb3be78ec25"></a>`SYMBOL-40aeadb3be78ec25` · `226` | `main.@group:3.@testWidgets:1.@callback:2`, obsluha cesty stresu | [případ `main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f) · `statistiky_inzulinu_2026_09_2x_test.dart` | Vrátí `stresJson()`. |
| <a id="symbol-8cda8683493e21d0"></a>`SYMBOL-8cda8683493e21d0` · `271` | `main.@group:3.@testWidgets:1.@map:1`, `map` | [případ `main.@group:3.@testWidgets:1`](#symbol-e4c6dcb35d3d072f) · `statistiky_inzulinu_2026_09_2x_test.dart` | Vrátí `days` dotazu na souhrn CGM. |
| <a id="symbol-c4ccdaac5e886667"></a>`SYMBOL-c4ccdaac5e886667` · `284–290` | `main.@group:3.@testWidgets:2.@callback:1`, obsluha cesty souhrnu CGM s logikou | [případ `main.@group:3.@testWidgets:2`](#symbol-55dc856fddae0c11) · `statistiky_inzulinu_2026_09_2x_test.dart` | Přečte `days` z dotazu, počká na bránu pro tento počet dní a vrátí `cgmStatsJson` s 1111 měřeními pro 7 dní, jinak se 4444. |
| <a id="symbol-30406aa161c5c721"></a>`SYMBOL-30406aa161c5c721` · `242–255` | `main.@group:2.@setUp:1.@when:1`, `when` | [registrace `main.@group:2.@setUp:1`](#symbol-f610a1129a627c1f) · `strop_davky_b2_2026_10_02_test.dart` | Zachytí `api.suggest` s `any` pro dvanáct pojmenovaných argumentů. |
| <a id="symbol-05e3c51d37f77e22"></a>`SYMBOL-05e3c51d37f77e22` · `255` | `main.@group:2.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-f610a1129a627c1f) · `strop_davky_b2_2026_10_02_test.dart` | Vrátí aktuální `odpoved`. |
| <a id="symbol-84802e52abbbcd82"></a>`SYMBOL-84802e52abbbcd82` · `256` | `main.@group:2.@setUp:1.@when:2`, `when` | [registrace `main.@group:2.@setUp:1`](#symbol-f610a1129a627c1f) · `strop_davky_b2_2026_10_02_test.dart` | Zachytí `api.stropOdkryt` s libovolným `suggestionId`. |
| <a id="symbol-73d9537a2947ac82"></a>`SYMBOL-73d9537a2947ac82` · `257` | `main.@group:2.@setUp:1.@thenAnswer:2`, `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-f610a1129a627c1f) · `strop_davky_b2_2026_10_02_test.dart` | Prázdná asynchronní odpověď. |
| <a id="symbol-4c2e1f7e847d4c46"></a>`SYMBOL-4c2e1f7e847d4c46` · `296` | `main.@group:2.pumpCard.@runAsync:1`, `runAsync` | [helper `main.@group:2.pumpCard`](#symbol-7be8dfab1c80318f) · `strop_davky_b2_2026_10_02_test.dart` | Zavolá `loadSuggestion` pro jídlo 1, porci 1 a 180 g sacharidů. |
| <a id="symbol-c94843ebfb0acad5"></a>`SYMBOL-c94843ebfb0acad5` · `310` | `main.@group:2.pumpCard.@onConfirm:1`, `onConfirm` | [helper `main.@group:2.pumpCard`](#symbol-7be8dfab1c80318f) · `strop_davky_b2_2026_10_02_test.dart` | Prázdná obsluha potvrzení. |
| <a id="symbol-b6a07d8d349d46c4"></a>`SYMBOL-b6a07d8d349d46c4` · `311` | `main.@group:2.pumpCard.@onCancel:1`, `onCancel` | [helper `main.@group:2.pumpCard`](#symbol-7be8dfab1c80318f) · `strop_davky_b2_2026_10_02_test.dart` | Prázdná obsluha zrušení. |
| <a id="symbol-5a7753a4eaf3caf5"></a>`SYMBOL-5a7753a4eaf3caf5` · `384` | `main.@group:2.@testWidgets:1.@verify:1`, `verify(...).called(1)` | [případ `main.@group:2.@testWidgets:1`](#symbol-243c0dbe49d11585) · `strop_davky_b2_2026_10_02_test.dart` | Ověří volání `api.stropOdkryt` s ID návrhu 77; navazující `called(1)` požaduje právě jedno. |
| <a id="symbol-8dc5c7c7f936ad6b"></a>`SYMBOL-8dc5c7c7f936ad6b` · `63` | `_nalez.@map:1`, `map` | [helper `_nalez`](#symbol-bcd961bc9610528a) · `u6_6_texty_karty_davky_2026_10_13_test.dart` | Vrátí celý nález slova tykání. |
| <a id="symbol-99a549d1290b1ccc"></a>`SYMBOL-99a549d1290b1ccc` · `66` | `_nalez.@map:2`, `map` | [helper `_nalez`](#symbol-bcd961bc9610528a) · `u6_6_texty_karty_davky_2026_10_13_test.dart` | Vrátí slovo na -eš, -íš nebo -áš (skupina 1). |
| <a id="symbol-84a7b78d357b6b6e"></a>`SYMBOL-84a7b78d357b6b6e` · `67` | `_nalez.@where:1`, predikát `where` | [helper `_nalez`](#symbol-bcd961bc9610528a) · `u6_6_texty_karty_davky_2026_10_13_test.dart` | Vyřadí slova z výjimek `_neDruhaOsoba` po převodu na malá písmena. |
| <a id="symbol-b1c1136bf899c063"></a>`SYMBOL-b1c1136bf899c063` · `68` | `_nalez.@map:3`, `map` | [helper `_nalez`](#symbol-bcd961bc9610528a) · `u6_6_texty_karty_davky_2026_10_13_test.dart` | Vrátí celý nález spojení „jsem … -l“. |
| <a id="symbol-7fe74a8e8f483b25"></a>`SYMBOL-7fe74a8e8f483b25` · `91` | `_storageNad.@when:1`, `when` | [helper `_storageNad`](#symbol-792bb435174e19c9) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `storage.read` s libovolným klíčem. |
| <a id="symbol-b72c824ba22f4320"></a>`SYMBOL-b72c824ba22f4320` · `92` | `_storageNad.@thenAnswer:1`, `thenAnswer` | [helper `_storageNad`](#symbol-792bb435174e19c9) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí hodnotu klíče z mapy `trezor`. |
| <a id="symbol-424b06a6fd0b3db6"></a>`SYMBOL-424b06a6fd0b3db6` · `94` | `_storageNad.@when:2`, `when` | [helper `_storageNad`](#symbol-792bb435174e19c9) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `storage.write` s libovolným klíčem a hodnotou. |
| <a id="symbol-504e7d338edc370a"></a>`SYMBOL-504e7d338edc370a` · `95–103` | `_storageNad.@thenAnswer:2`, `thenAnswer` s logikou | [helper `_storageNad`](#symbol-792bb435174e19c9) · `pero_nfc_balik_p_2026_09_30_test.dart` | Hodnota `null` klíč z `trezor` odstraní, jinak hodnotu zapíše. |
| <a id="symbol-9634b1da7197eb8f"></a>`SYMBOL-9634b1da7197eb8f` · `199–207` | `main.@group:1.@test:1.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:1.@test:1`](#symbol-5384c0c11491526c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Na `startNovoPenScan` vrátí `_odpovedPera` s dávkou 2 U před 30 min a dávkou neznámé velikosti před 10 min, jinak `null`. |
| <a id="symbol-6ab4448fc4839d26"></a>`SYMBOL-6ab4448fc4839d26` · `242–252` | `main.@group:1.@test:2.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:1.@test:2`](#symbol-295d85a86908f8b9) · `pero_nfc_balik_p_2026_09_30_test.dart` | Na jakékoli volání vyhodí `PlatformException` `PEN_ENDED` s detaily fáze a konce. |
| <a id="symbol-660ad5dfda73b03f"></a>`SYMBOL-660ad5dfda73b03f` · `265–274` | `main.@group:1.@test:3.@setMockMethodCallHandler:1`, obsluha kanálu pera s logikou | [případ `main.@group:1.@test:3`](#symbol-1564a3b1154c264c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Na start vytvoří a vrátí nedokončenou budoucnost `bezi`; na stop ji ukončí chybou `SCAN_CANCELLED`; jinak `null`. |
| <a id="symbol-2464f0721f4ea9af"></a>`SYMBOL-2464f0721f4ea9af` · `356` | `main.@group:3.@setUp:1.@when:1`, `when` | [registrace `main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `settings.getPenConfigs`. |
| <a id="symbol-883d586262714741"></a>`SYMBOL-883d586262714741` · `357–359` | `main.@group:3.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí jedinou konfiguraci pera `_serial` „Fiasp“ (rychlé). |
| <a id="symbol-1a33fa9bb75622ad"></a>`SYMBOL-1a33fa9bb75622ad` · `367–370` | `main.@group:3.@setUp:1.@setMockMethodCallHandler:1`, obsluha platformového kanálu | [registrace `main.@group:3.@setUp:1`](#symbol-cd7dfe87e8d8bf34) · `pero_nfc_balik_p_2026_09_30_test.dart` | Přidá volání do `platforma` a vrátí `null`. |
| <a id="symbol-6eb5834414c73179"></a>`SYMBOL-6eb5834414c73179` · `381–386` | `main.@group:3.otevri.@builder:1`, `builder` | [helper `main.@group:3.otevri`](#symbol-259b2def86ef7388) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `Scaffold` s tlačítkem „sken“. |
| <a id="symbol-82e4ce82845102bb"></a>`SYMBOL-82e4ce82845102bb` · `383` | `main.@group:3.otevri.@builder:1.@onPressed:1`, `onPressed` | [helper `main.@group:3.otevri`](#symbol-259b2def86ef7388) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zavolá `showPenScanSheet(context)`. |
| <a id="symbol-e4b3ddb5d5fb6f79"></a>`SYMBOL-e4b3ddb5d5fb6f79` · `400–406` | `main.@group:3.@testWidgets:1.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zapíše metodu do `volani`; na start vrátí `_odpovedPera` jen s dávkou neznámé velikosti před 5 min, jinak `null`. |
| <a id="symbol-4474e0bcac40452f"></a>`SYMBOL-4474e0bcac40452f` · `416–419` | `main.@group:3.@testWidgets:1.@runAsync:1`, `runAsync` | [případ `main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8) · `pero_nfc_balik_p_2026_09_30_test.dart` | Načte dávky z DAO v rozsahu ±1 den kolem `ted`. |
| <a id="symbol-adb990080ceacd01"></a>`SYMBOL-adb990080ceacd01` · `423` | `main.@group:3.@testWidgets:1.@runAsync:2`, `runAsync` | [případ `main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8) · `pero_nfc_balik_p_2026_09_30_test.dart` | Načte otevřené dávky neznámé velikosti z nového `PenUnknownDoseStore`. |
| <a id="symbol-4189ae2c47f56937"></a>`SYMBOL-4189ae2c47f56937` · `429–431` | `main.@group:3.@testWidgets:1.@where:1`, predikát `where` | [případ `main.@group:3.@testWidgets:1`](#symbol-1d9c153c317497e8) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere volání `HapticFeedback.vibrate` s argumentem `HapticFeedbackType.mediumImpact`. |
| <a id="symbol-849d4effd9ee23bd"></a>`SYMBOL-849d4effd9ee23bd` · `440–444` | `main.@group:3.@testWidgets:2.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:3.@testWidgets:2`](#symbol-1b924dd53fc789e6) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zapíše metodu do `volani`; na start vrátí nedokončenou budoucnost `vysledek`, jinak `null`. |
| <a id="symbol-dab358f2907cbd85"></a>`SYMBOL-dab358f2907cbd85` · `453` | `main.@group:3.@testWidgets:2.@handlePlatformMessage:1`, odpověď `handlePlatformMessage` | [případ `main.@group:3.@testWidgets:2`](#symbol-1b924dd53fc789e6) · `pero_nfc_balik_p_2026_09_30_test.dart` | Prázdná obsluha odpovědi na zprávu z platformy. |
| <a id="symbol-cbf9a80a53dd2886"></a>`SYMBOL-cbf9a80a53dd2886` · `473` | `main.@group:3.@testWidgets:3.@callback:1`, hodiny `PenScanGate.now` | [případ `main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí proměnnou `hodiny`. |
| <a id="symbol-f44cccfe159425ca"></a>`SYMBOL-f44cccfe159425ca` · `474–480` | `main.@group:3.@testWidgets:3.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zapíše metodu do `volani`; na start vyhodí `PlatformException` `SCAN_ERROR` „Tag was lost.“, jinak `null`. |
| <a id="symbol-e31539a6565e5040"></a>`SYMBOL-e31539a6565e5040` · `492` | `main.@group:3.@testWidgets:3.@where:1`, predikát `where` | [případ `main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere volání `startNovoPenScan`. |
| <a id="symbol-678331dd98ac516e"></a>`SYMBOL-678331dd98ac516e` · `497–498` | `main.@group:3.@testWidgets:3.@where:2`, predikát `where` | [případ `main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere `HapticFeedback.vibrate` bez argumentu. |
| <a id="symbol-cfc68f63181333f6"></a>`SYMBOL-cfc68f63181333f6` · `505` | `main.@group:3.@testWidgets:3.@where:3`, predikát `where` | [případ `main.@group:3.@testWidgets:3`](#symbol-7b7bcf9beb5b3857) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere volání `startNovoPenScan`. |
| <a id="symbol-4dde057638a465dc"></a>`SYMBOL-4dde057638a465dc` · `510` | `main.@group:3.@test:1.@callback:1`, hodiny `PenScanGate.now` | [případ `main.@group:3.@test:1`](#symbol-05f01b5ac29e90e5) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí proměnnou `t`. |
| <a id="symbol-db4010ac7eab9b37"></a>`SYMBOL-db4010ac7eab9b37` · `530` | `main.@group:4.@setUp:1.@when:1`, `when` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `dao.getRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-055d8879c9abdfac"></a>`SYMBOL-055d8879c9abdfac` · `531` | `main.@group:4.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí prázdný seznam dávek. |
| <a id="symbol-619888a2e846602f"></a>`SYMBOL-619888a2e846602f` · `532` | `main.@group:4.@setUp:1.@when:2`, `when` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `dao.findByIdempotencyKey` s libovolným klíčem. |
| <a id="symbol-d3b9b78e2382030d"></a>`SYMBOL-d3b9b78e2382030d` · `532` | `main.@group:4.@setUp:1.@thenAnswer:2`, `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `null`. |
| <a id="symbol-7c887d896f14a6fb"></a>`SYMBOL-7c887d896f14a6fb` · `533` | `main.@group:4.@setUp:1.@when:3`, `when` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `dao.insertDose` s libovolným záznamem. |
| <a id="symbol-f0ec3c1431bf5110"></a>`SYMBOL-f0ec3c1431bf5110` · `533` | `main.@group:4.@setUp:1.@thenAnswer:3`, `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí 1. |
| <a id="symbol-76551fb0b72d4d39"></a>`SYMBOL-76551fb0b72d4d39` · `534` | `main.@group:4.@setUp:1.@when:4`, `when` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `sync.sync()`. |
| <a id="symbol-33fbf54d5b2a3430"></a>`SYMBOL-33fbf54d5b2a3430` · `534` | `main.@group:4.@setUp:1.@thenAnswer:4`, `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí prázdný `SyncResult`. |
| <a id="symbol-eec1f7e80aa51bd5"></a>`SYMBOL-eec1f7e80aa51bd5` · `536–541` | `main.@group:4.@setUp:1.@when:5`, `when` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `cartridge.onDoseRecorded` s libovolným perem, množstvím, typem a výměnou jehly. |
| <a id="symbol-dcfee153a5232ed3"></a>`SYMBOL-dcfee153a5232ed3` · `542` | `main.@group:4.@setUp:1.@thenAnswer:5`, `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-743387427ef3a20c) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `null`. |
| <a id="symbol-c1c924bcd28c9c3c"></a>`SYMBOL-c1c924bcd28c9c3c` · `555–562` | `main.@group:4.otevriZapis.@builder:1`, `builder` | [helper `main.@group:4.otevriZapis`](#symbol-80b6870c78234e0e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `Scaffold` s tlačítkem „otevřít“. |
| <a id="symbol-ad655d12b13c72c9"></a>`SYMBOL-ad655d12b13c72c9` · `557–559` | `main.@group:4.otevriZapis.@builder:1.@onPressed:1`, `onPressed` | [helper `main.@group:4.otevriZapis`](#symbol-80b6870c78234e0e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Přes `Navigator.push` otevře `MaterialPageRoute` s předanou stránkou. |
| <a id="symbol-656012a8297640de"></a>`SYMBOL-656012a8297640de` · `558` | `main.@group:4.otevriZapis.@builder:1.@onPressed:1.@builder:1`, `builder` trasy | [helper `main.@group:4.otevriZapis`](#symbol-80b6870c78234e0e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí předanou stránku `page`. |
| <a id="symbol-1faf569efaa7a5c1"></a>`SYMBOL-1faf569efaa7a5c1` · `585` | `main.@group:4.@testWidgets:1.@verify:1`, `verify(...).captured` | [případ `main.@group:4.@testWidgets:1`](#symbol-d583052efaaf5a60) · `pero_nfc_balik_p_2026_09_30_test.dart` | Ověří `dao.insertDose` a zachytí jeho argument (`captureAny`). |
| <a id="symbol-be1dc3f562b89e7d"></a>`SYMBOL-be1dc3f562b89e7d` · `612` | `main.@group:4.@testWidgets:3.@runAsync:1`, `runAsync` | [případ `main.@group:4.@testWidgets:3`](#symbol-a012097d22575dbd) · `pero_nfc_balik_p_2026_09_30_test.dart` | Přidá do úložiště dávku neznámé velikosti pera `_serial` s časem `cas`. |
| <a id="symbol-e1b645b4717e718a"></a>`SYMBOL-e1b645b4717e718a` · `628` | `main.@group:4.@testWidgets:3.@verify:1`, `verify(...).captured` | [případ `main.@group:4.@testWidgets:3`](#symbol-a012097d22575dbd) · `pero_nfc_balik_p_2026_09_30_test.dart` | Ověří `dao.insertDose` a zachytí jeho argument. |
| <a id="symbol-7901dbadb0d06026"></a>`SYMBOL-7901dbadb0d06026` · `636` | `main.@group:4.@testWidgets:3.@runAsync:2`, `runAsync` | [případ `main.@group:4.@testWidgets:3`](#symbol-a012097d22575dbd) · `pero_nfc_balik_p_2026_09_30_test.dart` | Načte otevřené dávky neznámé velikosti z úložiště. |
| <a id="symbol-f5b4a8ba11a219d0"></a>`SYMBOL-f5b4a8ba11a219d0` · `651–659` | `main.@group:5.@test:1.@setMockMethodCallHandler:1`, obsluha kanálu pera | [případ `main.@group:5.@test:1`](#symbol-516cf22602f88d19) · `pero_nfc_balik_p_2026_09_30_test.dart` | Na start vrátí `_odpovedPera` s dávkou 1,5 U a modelem „NovoPen Echo Plus“, jinak `null`. |
| <a id="symbol-b243db742fc0bdbe"></a>`SYMBOL-b243db742fc0bdbe` · `662` | `main.@group:5.@test:1.@map:1`, `map` | [případ `main.@group:5.@test:1`](#symbol-516cf22602f88d19) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí množství dávky v U. |
| <a id="symbol-91a0591dc1d8dc24"></a>`SYMBOL-91a0591dc1d8dc24` · `691` | `main.@group:5.@test:3.@when:1`, `when` | [případ `main.@group:5.@test:3`](#symbol-7af8e58e5664990f) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `settings.getPenConfigs`. |
| <a id="symbol-576d833c64151d37"></a>`SYMBOL-576d833c64151d37` · `691` | `main.@group:5.@test:3.@thenAnswer:1`, `thenAnswer` | [případ `main.@group:5.@test:3`](#symbol-7af8e58e5664990f) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí aktuální seznam `ulozeno`. |
| <a id="symbol-23a1369103049cd3"></a>`SYMBOL-23a1369103049cd3` · `692` | `main.@group:5.@test:3.@when:2`, `when` | [případ `main.@group:5.@test:3`](#symbol-7af8e58e5664990f) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `settings.setPenConfigs` s libovolným seznamem. |
| <a id="symbol-2fe78976d19d5a08"></a>`SYMBOL-2fe78976d19d5a08` · `692–696` | `main.@group:5.@test:3.@thenAnswer:2`, `thenAnswer` s logikou | [případ `main.@group:5.@test:3`](#symbol-7af8e58e5664990f) · `pero_nfc_balik_p_2026_09_30_test.dart` | Nahradí `ulozeno` kopií předaného seznamu konfigurací. |
| <a id="symbol-0f0a0cbed273714d"></a>`SYMBOL-0f0a0cbed273714d` · `705` | `main.@group:5.@test:3.@map:1`, `map` | [případ `main.@group:5.@test:3`](#symbol-7af8e58e5664990f) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí ID pera. |
| <a id="symbol-cbeca9a5f393335c"></a>`SYMBOL-cbeca9a5f393335c` · `737` | `main.@group:5.@testWidgets:1.@when:1`, `when` | [případ `main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `profile.getProfile`. |
| <a id="symbol-daafaf2b23460ffb"></a>`SYMBOL-daafaf2b23460ffb` · `737` | `main.@group:5.@testWidgets:1.@thenAnswer:1`, `thenAnswer` | [případ `main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `null`. |
| <a id="symbol-bffa5b0e277b7fad"></a>`SYMBOL-bffa5b0e277b7fad` · `743` | `main.@group:5.@testWidgets:1.@sendHeartbeatNow:1`, `sendHeartbeatNow` | [případ `main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2) · `pero_nfc_balik_p_2026_09_30_test.dart` | Prázdná asynchronní funkce. |
| <a id="symbol-1fe1ea2d1b4f36e2"></a>`SYMBOL-1fe1ea2d1b4f36e2` · `752` | `main.@group:5.@testWidgets:1.@builder:1`, `builder` | [případ `main.@group:5.@testWidgets:1`](#symbol-c6b2db7dd3a294e2) · `pero_nfc_balik_p_2026_09_30_test.dart` | Sestaví `PenStep().build(ctx)`. |
| <a id="symbol-4ed3a665e6daabf7"></a>`SYMBOL-4ed3a665e6daabf7` · `790` | `main.@group:6.@setUp:1.@when:1`, `when` | [registrace `main.@group:6.@setUp:1`](#symbol-d1c774528c82745e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `settings.setPenAutoPrimeSettings` s libovolnými argumenty. |
| <a id="symbol-ce10b1a92f4729d3"></a>`SYMBOL-ce10b1a92f4729d3` · `791–794` | `main.@group:6.@setUp:1.@thenAnswer:1`, `thenAnswer` s logikou | [registrace `main.@group:6.@setUp:1`](#symbol-d1c774528c82745e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zapíše pravidlo (druhý argument) do `pravidla` pod sériové číslo (první argument). |
| <a id="symbol-c1c6897349fd6422"></a>`SYMBOL-c1c6897349fd6422` · `795` | `main.@group:6.@setUp:1.@when:2`, `when` | [registrace `main.@group:6.@setUp:1`](#symbol-d1c774528c82745e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Zachytí `settings.getPenAutoPrimeSettings` s libovolným sériovým číslem. |
| <a id="symbol-1751c8c54b3a080b"></a>`SYMBOL-1751c8c54b3a080b` · `796–798` | `main.@group:6.@setUp:1.@thenAnswer:2`, `thenAnswer` s logikou | [registrace `main.@group:6.@setUp:1`](#symbol-d1c774528c82745e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí pravidlo z `pravidla`, jinak `PenAutoPrimeSettings.off`. |
| <a id="symbol-c465054a077d0068"></a>`SYMBOL-c465054a077d0068` · `828` | `main.@group:6.radky.@sort:1`, komparátor `sort` | [helper `main.@group:6.radky`](#symbol-549256479f2d9af3) · `pero_nfc_balik_p_2026_09_30_test.dart` | Porovná řádky podle času. |
| <a id="symbol-04ccec52bdefae5d"></a>`SYMBOL-04ccec52bdefae5d` · `840` | `main.@group:6.@test:1.@where:1`, predikát `where` | [případ `main.@group:6.@test:1`](#symbol-2ee77bf77d261022) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere řádky označené jako prostřik. |
| <a id="symbol-81872d99d53acc2b"></a>`SYMBOL-81872d99d53acc2b` · `864` | `main.@group:6.@test:2.@undo:1`, zpětný krok `undo` | [případ `main.@group:6.@test:2`](#symbol-60ea8e22408e2447) · `pero_nfc_balik_p_2026_09_30_test.dart` | Pro značku zavolá `undoAutoPrime` nad DAO a nastavením. |
| <a id="symbol-ec938d17d768d280"></a>`SYMBOL-ec938d17d768d280` · `868` | `main.@group:6.@test:2.@where:1`, predikát `where` | [případ `main.@group:6.@test:2`](#symbol-60ea8e22408e2447) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vybere řádky označené jako prostřik. |
| <a id="symbol-0749e5bc99cc0f16"></a>`SYMBOL-0749e5bc99cc0f16` · `879–882` | `main.@group:7.@testWidgets:1.@runAsync:1`, `runAsync` | [případ `main.@group:7.@testWidgets:1`](#symbol-0136c3b669058a4e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Přidá dávku neznámé velikosti 2 h před `ted`. |
| <a id="symbol-f376dffe56068970"></a>`SYMBOL-f376dffe56068970` · `885` | `main.@group:7.@testWidgets:1.@now:1`, hodiny `now` | [případ `main.@group:7.@testWidgets:1`](#symbol-0136c3b669058a4e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `ted`. |
| <a id="symbol-7e566b47478db3d2"></a>`SYMBOL-7e566b47478db3d2` · `887–889` | `main.@group:7.@testWidgets:1.@runAsync:2`, `runAsync` | [případ `main.@group:7.@testWidgets:1`](#symbol-0136c3b669058a4e) · `pero_nfc_balik_p_2026_09_30_test.dart` | Počká 50 ms. |
| <a id="symbol-1d7e3453be1db9c5"></a>`SYMBOL-1d7e3453be1db9c5` · `902–905` | `main.@group:7.@testWidgets:2.@runAsync:1`, `runAsync` | [případ `main.@group:7.@testWidgets:2`](#symbol-1ef49887dc856737) · `pero_nfc_balik_p_2026_09_30_test.dart` | Přidá dávku neznámé velikosti 7 h před `ted`. |
| <a id="symbol-6cdf093745ea00bc"></a>`SYMBOL-6cdf093745ea00bc` · `908` | `main.@group:7.@testWidgets:2.@now:1`, hodiny `now` | [případ `main.@group:7.@testWidgets:2`](#symbol-1ef49887dc856737) · `pero_nfc_balik_p_2026_09_30_test.dart` | Vrátí `ted`. |
| <a id="symbol-e97e6616cddc9462"></a>`SYMBOL-e97e6616cddc9462` · `910–912` | `main.@group:7.@testWidgets:2.@runAsync:2`, `runAsync` | [případ `main.@group:7.@testWidgets:2`](#symbol-1ef49887dc856737) · `pero_nfc_balik_p_2026_09_30_test.dart` | Počká 50 ms. |

## Rozsah důkazu

Kde je testový název širší než jeho aserce, uvádí to případ v mezích. Názvy a komentáře jako „dnes spadne → po opravě projde“, „nikdy“, „nic nespadne“ nebo „jen jednou“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Návrhy dávky, strop, řádky na pero, upozornění a odpovědi kanálu pera jsou pevné odpovědi atrap; testy nedokládají výpočet dávky ani nativní čtení pera, jen co mobil s odpovědí udělá.

Přiřazení všech 252 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty a proměnné modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají. U lokální funkce `main.@group:3.pumpni` (statistiky) leží dokumentační komentář těsně před rozsahem inventáře; je uveden zvlášť. Dvě registrace `addTearDown` s odkazem na metodu (statistiky ř. 201, pero ř. 745) nemají vlastní identitu; jsou popsané u svého vlastníka. Dva soubory (`korekcni_cil_b1_2026_10_02_test.dart`, `strop_davky_b2_2026_10_02_test.dart`) se po zmrazení změnily; rozsahy jsou čerstvé ze současného zdroje a zmrazený rozsah je uveden jen jako historie.

Četba neobsahovala běh Flutter testů, import aplikace do nástroje, zařízení, NFC, databázi mimo test ani HTTP. Pomocník `mobile/test/helpers/mock_user_settings_service.dart`, produkční implementace, překlady ARB a hodnoty importovaných konstant (`kBolusZeroDoseFallback`, `kIobWarningWindow`, `PenReadLog.maxEntries`, `kPenTypeEchoPlus`) se zde nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
