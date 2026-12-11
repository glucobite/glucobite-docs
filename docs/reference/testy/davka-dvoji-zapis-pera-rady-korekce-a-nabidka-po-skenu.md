# Testy dávky: dvojí zápis z pera, rady ke korekci a nabídka dávky po skenu

**Vlastník oblasti:** vývoj / testy možného dvojího zápisu ruční dávky a dávky z pera, skrývání rad ke korekci a rozložení tlačítka Korekce na Přehledu a nabídky dávky po zápisu jídla ze skeneru nebo z databáze potravin.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/utils/u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | `8601798c9cc1ebb9f0425f551d5530028daeeb91ffd44dea90fa6f6c1bf0f574` | 382 |
| `mobile/test/presentation/ux_korekce_prehled_2026_10_02_test.dart` | `2d3b2fe630268a6a47f4f6b81e4a4cd69d3085cda141319be1276512e1cd24c4` | 235 |
| `mobile/test/sken_a_db_nabidka_davky_2026_09_23_test.dart` | `263294e4addaeae2b72124ada4fad918c20b8ab9021167227a17e0ac01ccc362` | 367 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Ruční dávka a pozdější záznam z pera](../../technika/dvoji-zapis-davky.md) · [Pravidlo podobnosti dávek](../../medicina/dvoji-zapis-davky.md) · [Rada ke korekci](../mobile/korekcni-upozorneni-box.md) · [Rychlé přidání jídla a nabídka dávky](../../technika/rychle-pridani.md) · [Testy dávky: korekční upozornění, karta kalkulačky a historie jídel](davka-korekcni-upozorneni-kalkulacka-a-historie-jidel.md)

Tři mobilní testové moduly Flutteru. První hlídá U14 / E4 A: možný dvojí zápis ruční dávky a dávky z pera (čisté pravidlo podobnosti, hledání dvojice v databázi, odpovědi „tatáž“, „dvě dávky“ a zavření dialogu, dialog a existující potvrzení smazání). Druhý hlídá rady ke korekci na Přehledu (křížek, návrat skryté rady, vypínač v editoru Přehledu), rozložení karty IOB podle šířky a umístění tlačítka Korekce kontrolou textu zdroje. Třetí hlídá nabídku dávkové karty po zápisu jídla ze skeneru čárového kódu nebo z databáze potravin: rozhodnutí o nabídce, větu s důvodem, jediný převod sacharidů na porci a statické pojistky zapojení. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 95 evidovaných identit: 44 terminálních test cases, 15 vlastních pomocných definic, 17 registračních kořenů (tři mobilní `main`, jejich skupiny a lifecycle `setUp` a `tearDown`) a 19 vnořených callbacků (16 v případech, 3 v pomocných definicích `vse` a `otevri`). Každá identita má níže vlastní kotvu a vlastní popis. Nové symboly mimo zmrazené universe vlastní výčet nenašel.

## Jednotky a vazba na výpočetní karty

Dávky inzulinu jsou v jednotkách inzulinu U, sacharidy a porce v g, časy jsou místní časy `DateTime` bez časového pásma (18. 10. 2026, 2. 10. 2026 a 23. 9. 2026), rozdíly času v min nebo h a časovače v s. Šířka karty IOB je v logických pixelech Flutteru; velikost testovacího okna je ve fyzických pixelech s poměrem 2,0. Počty řádků, kandidátů, výskytů textu a volání jsou bez jednotky. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky ani IOB tato stránka nemění ani nehodnotí: testy hlídají jen, které záznamy dávek existují, co se zobrazí a zda se dávková karta nabídne, ne výši dávky.

- [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md) — podobnost ruční dávky a dávky z pera (rozdíl nejvýše 0,5 U, čas nejvýše 30 min, známé typy shodné), výběr kandidáta, paměť odpovědi „dvě dávky“ a vliv výslovného smazání ručního záznamu.
- [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility) — skrytí a návrat informační rady ke korekci, přepínač rad a zavíratelnost boxu.
- [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) — pořadí rozhodnutí o nabídce dávkové karty (offline, starší než 60 min, sacharidy nebo serverové ID) a převod sacharidů v g na zadané množství.

Komentáře a dokumentační komentáře testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu nebo u pomocné definice.

## Modul 1: `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart`

**Zdroj:** `mobile/test/presentation/utils/u14_e4_dvoji_zapis_davky_2026_10_18_test.dart`

Mobilní testy U14 / E4 A (rozhodnutí majitele 18. 10. 2026, komentář ř. 1–11): sken pera do 30 min od ručně zapsané podobné dávky má vést k dotazu, zda jde o tutéž dávku; nic se nesloučí ani nesmaže samo. Čisté pravidlo je [`moznaTatazDavka`](../mobile/dvoji-zapis-davky.md#symbol-7125076453bd455d), hledání dvojic [`najdiDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-acf3a8c731582eb7), provedení odpovědi [`provedOdpovedDvojiZapisu`](../mobile/dvoji-zapis-davky.md#symbol-ed45a7f98e538fee) s odpověďmi [`DvojiZapisOdpoved`](../mobile/dvoji-zapis-davky.md#symbol-8251685439a29677), paměť odpovědí „dvě dávky“ [`DvojiZapisVolby.dveDavky`](../mobile/dvoji-zapis-davky.md#symbol-aa59877bb9d85e6e), zvýraznění v Deníku [`nevyreseneDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-8dbae2fb468d237a) a [`textDvojihoZapisu`](../mobile/denik-helpery.md#symbol-6d23bed3d2da6937), dialog [`ukazDotazDvojiZapis`](../mobile/dvoji-zapis-davky.md#symbol-d8e8dee72e2233f6) a existující potvrzení smazání [`potvrditSmazaniDavky`](../mobile/denik-helpery.md#symbol-c5d1dfe5fabe8848). Databáze Drift je v paměti, `SharedPreferences` jsou atrapa s prázdnými výchozími hodnotami. Komentář ř. 6–8 popisuje stav před U14 („dnes by padlo“), komentář ř. 9–10 uvádí, že se výpočet IOB ani dávky netestuje. Komentář ř. 3–4 cituje znění dotazu jinak, než ho vyžaduje kód testu; platí kód (FIND-D3-1500, u pomocné definice `main.@group:3.otevri`). Deklarace bez vlastní identity: české texty `_cs` (ř. 28), `db` a `dao` skupiny 2 (ř. 77–78) a kandidát `k` skupiny 3 (ř. 270–288).

### Dohledatelné test cases

<a id="symbol-3054c6389dff1bd3"></a>
#### 1. Rozdíl nejvýše 0,5 U a nejvýše 30 min znamená možnou tutéž dávku

**ID:** `SYMBOL-3054c6389dff1bd3` · **Callback:** `58–63` · **Původní název:** `|Δ| ≤ 0,5 U a ≤ 30 min ⇒ ano`

**Příprava:** `tataz` (ruční dávka ve 12:00, typy `rapid`) pro ruční 4 U a pero 4 U po 10 min; ruční 4 U a pero 4,5 U po 10 min; ruční 4 U a pero 3,5 U po 30 min; ruční 4 U a pero 4 U o 30 min dřív.

**Požadovaný assert contract:** Všechna čtyři volání vrátí `true`; u posledního s důvodem „pero i PŘED ručním“.

**Meze:** Rozdíl přesně 0,5 U a čas přesně 30 min jsou na mezi včetně. Číselnou toleranci pravidla nad 0,5 U test nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-6aff8e8ac4feade2"></a>
#### 2. Větší rozdíl množství, delší čas nebo jiný typ znamená jinou dávku

**ID:** `SYMBOL-6aff8e8ac4feade2` · **Callback:** `65–69` · **Původní název:** `víc než 0,5 U / 30 min / jiný typ ⇒ ne`

**Příprava:** `tataz` pro ruční 4 U a pero 4,6 U po 10 min; ruční 4 U a pero 4 U po 31 min; ruční 4 U typu `long` a pero 4 U typu `rapid` po 10 min.

**Požadovaný assert contract:** Všechna tři volání vrátí `false`.

**Meze:** Čas mezi 30 a 31 min ani rozdíl mezi 0,5 a 0,6 U test nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-c66f92736e7f7c37"></a>
#### 3. Prázdný typ u jedné strany rozhoduje jen množství a čas

**ID:** `SYMBOL-c66f92736e7f7c37` · **Callback:** `71–73` · **Původní název:** `typ neznámý u jedné strany ⇒ rozhoduje množství a čas`

**Příprava:** `tataz` pro ruční 4 U s prázdným typem a pero 4 U typu `rapid` po 10 min.

**Požadovaný assert contract:** Výsledek `true`.

**Meze:** Název mluví o neznámém typu; test zkouší jen prázdný řetězec u ruční strany, ne `null` ani prázdný typ pera. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-269865afe2788322"></a>
#### 4. Ruční 4 U ve 12:00 a pero 4,5 U ve 12:20 tvoří jednu dvojici

**ID:** `SYMBOL-269865afe2788322` · **Callback:** `136–144` · **Původní název:** `ruční 4 U ve 12:00 + pero 4,5 U ve 12:20 ⇒ JEDNA dvojice`

**Příprava:** `rucni` 4 U ve 12:00 a 4 U v 9:00 (komentář „mimo okno“), `pero` 4,5 U ve 12:20; [`najdiDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-acf3a8c731582eb7) s jedinou novou dávkou z pera.

**Požadovaný assert contract:** Právě jeden kandidát; jeho ruční řádek má čas 12:00 a dávka z pera idempotenční klíč vložené dávky.

**Meze:** Ruční dávka v 9:00 je 3 h 20 min před perem, tedy daleko mimo okno 30 min; výběr nejbližšího ze dvou kandidátů v okně test nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-1409181e1a262e9b"></a>
#### 5. Ruční dávka s rozdílem množství nad 0,5 U nevede k dotazu

**ID:** `SYMBOL-1409181e1a262e9b` · **Callback:** `146–150` · **Původní název:** `ruční jiné množství (> 0,5 U) ⇒ žádný dotaz`

**Příprava:** `rucni` 4 U ve 12:00, `pero` 5 U ve 12:10; [`najdiDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-acf3a8c731582eb7).

**Požadovaný assert contract:** Seznam kandidátů je prázdný.

**Meze:** Rozdíl je 1 U; mez 0,5 U zde test nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-1fd537db5ea0caec"></a>
#### 6. Prostřik s vyloučeným klíčem nevede k dotazu

**ID:** `SYMBOL-1fd537db5ea0caec` · **Callback:** `153–164` (volání na ř. 152) · **Původní název:** `prostřik označený automaticky (vyloučený klíč) ⇒ žádný dotaz`

**Příprava:** `rucni` 2 U ve 12:00, `pero` 2 U ve 12:01; [`najdiDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-acf3a8c731582eb7) s `vyloucitKlice` obsahujícím idempotenční klíč dávky z pera.

**Požadovaný assert contract:** Seznam kandidátů je prázdný.

**Meze:** Název mluví o prostřiku „označeném automaticky“; test klíč vyloučí sám, automatické označení prostřiku nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-1d841941308fdf52"></a>
#### 7. Odpověď tatáž a v potvrzení Zrušit nic nezmění

**ID:** `SYMBOL-1d841941308fdf52` · **Callback:** `167–186` (volání na ř. 166) · **Původní název:** `„Ano, je to tatáž" + v potvrzení „Zrušit" ⇒ NIC se nezmění`

**Příprava:** `rucni` 4 U ve 12:00, `pero` 4 U ve 12:05, jediný kandidát z [`najdiDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-acf3a8c731582eb7); [`provedOdpovedDvojiZapisu`](../mobile/dvoji-zapis-davky.md#symbol-ed45a7f98e538fee) s odpovědí `DvojiZapisOdpoved.tataz` a potvrzením, které počítá volání a vrátí `false`.

**Požadovaný assert contract:** Potvrzení se zavolá právě jednou (důvod: otevře existující potvrzení smazání), funkce vrátí `false` a nesmazané řádky jsou dva.

**Meze:** Text potvrzení ani obnovu připomínky test nekontroluje. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-7c051a94032404ab"></a>
#### 8. Odpověď tatáž a Smazat smaže ruční záznam existující cestou, pero zůstane

**ID:** `SYMBOL-7c051a94032404ab` · **Callback:** `189–209` (volání na ř. 188) · **Původní název:** `✅ „Ano, je to tatáž" + „Smazat" ⇒ ruční smazaný EXISTUJÍCÍ cestou, pero zůstává`

**Příprava:** Stejná dvojice 4 U ve 12:00 a 4 U ve 12:05; [`provedOdpovedDvojiZapisu`](../mobile/dvoji-zapis-davky.md#symbol-ed45a7f98e538fee) s odpovědí `tataz` a potvrzením vracejícím `true`.

**Požadovaný assert contract:** Funkce vrátí `true`; v tabulce zůstanou dva řádky (důvod: tombstone, řádek zůstává do synchronizace); ruční řádek (`manual`) má `isDeleted` `true` a stav `InsulinDoseDao.stavCekaSmazani`; řádek z pera (`novopen6`) má `isDeleted` `false`.

**Meze:** Hodnotu konstanty `stavCekaSmazani` test neuvádí; synchronizaci ani přepočet IOB nespouští. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-1f767c86c6f1e3f9"></a>
#### 9. Odpověď dvě dávky ponechá oba záznamy a příště se už neptá

**ID:** `SYMBOL-1f767c86c6f1e3f9` · **Callback:** `211–235` · **Původní název:** `„Ne, jsou to dvě dávky" ⇒ obě zůstanou, příště se už neptá`

**Příprava:** Stejná dvojice; [`provedOdpovedDvojiZapisu`](../mobile/dvoji-zapis-davky.md#symbol-ed45a7f98e538fee) s odpovědí `DvojiZapisOdpoved.dveDavky` a potvrzením, které by test při zavolání nechalo selhat.

**Požadovaný assert contract:** Funkce vrátí `false`; nesmazané řádky jsou dva; [`DvojiZapisVolby.dveDavky`](../mobile/dvoji-zapis-davky.md#symbol-aa59877bb9d85e6e) obsahuje [`DvojiZapisKandidat.klic`](../mobile/dvoji-zapis-davky.md#symbol-c4c98b73dc1e8f58) dvojice; nové hledání s touto pamětí vrátí prázdný seznam; [`nevyreseneDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-8dbae2fb468d237a) s touto pamětí vrátí prázdnou mapu (důvod: zodpovězená dvojice se v historii nezvýrazní).

**Meze:** Paměť je jen v atrapě `SharedPreferences` téhož případu; trvanlivost přes restart aplikace test nezkouší. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-1cab197f87fa9ada"></a>
#### 10. Zavřený dialog bez volby ponechá oba záznamy a historie dvojici zvýrazní

**ID:** `SYMBOL-1cab197f87fa9ada` · **Callback:** `238–266` (volání na ř. 237) · **Původní název:** `dialog zavřen bez volby ⇒ obě zůstanou a historie dvojici zvýrazní`

**Příprava:** Stejná dvojice; [`provedOdpovedDvojiZapisu`](../mobile/dvoji-zapis-davky.md#symbol-ed45a7f98e538fee) s odpovědí `null` a potvrzením, které by test při zavolání nechalo selhat.

**Požadovaný assert contract:** Funkce vrátí `false`; nesmazané řádky jsou dva; [`nevyreseneDvojiZapisy`](../mobile/dvoji-zapis-davky.md#symbol-8dbae2fb468d237a) bez paměti odpovědí má dva záznamy (důvod: oba řádky dvojice); [`textDvojihoZapisu`](../mobile/denik-helpery.md#symbol-6d23bed3d2da6937) pro místní ID ručního řádku vrátí český text `u14DvojiZapisHistorie`.

**Meze:** Znění textu `u14DvojiZapisHistorie` se nečetlo; test porovnává jen se stejnou lokalizací. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-a88efeb714c99d83"></a>
#### 11. Volba Ano, je to tatáž vrátí odpověď tataz

**ID:** `SYMBOL-a88efeb714c99d83` · **Callback:** `327–333` · **Původní název:** `„Ano, je to tatáž" ⇒ tataz`

**Příprava:** `otevri` s akcí klepnutí na klíč `u14_dvoji_zapis_ano`.

**Požadovaný assert contract:** Kromě asercí v `otevri` je výsledek `DvojiZapisOdpoved.tataz`.

**Meze:** Text tlačítka test nekontroluje, jen klíč. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-4b06f88948acfe37"></a>
#### 12. Volba Ne, jsou to dvě dávky vrátí odpověď dveDavky

**ID:** `SYMBOL-4b06f88948acfe37` · **Callback:** `335–341` · **Původní název:** `„Ne, jsou to dvě dávky" ⇒ dveDavky`

**Příprava:** `otevri` s akcí klepnutí na klíč `u14_dvoji_zapis_ne`.

**Požadovaný assert contract:** Kromě asercí v `otevri` je výsledek `DvojiZapisOdpoved.dveDavky`.

**Meze:** Text tlačítka test nekontroluje, jen klíč. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

<a id="symbol-4a914a0e7f3960de"></a>
#### 13. Existující potvrzení smazání vrátí false po Zrušit a true po Smazat

**ID:** `SYMBOL-4a914a0e7f3960de` · **Callback:** `344–371` (volání na ř. 343) · **Původní název:** `EXISTUJÍCÍ potvrzení smazání: „Zrušit" ⇒ false, „Smazat" ⇒ true`

**Příprava:** `MaterialApp` bez lokalizačních delegátů s tlačítkem „smazat?“, jehož `onPressed` přidá výsledek [`potvrditSmazaniDavky`](../mobile/denik-helpery.md#symbol-c5d1dfe5fabe8848) do seznamu. Klepnutí na „smazat?“, kontrola titulku, klepnutí na „Zrušit“, znovu „smazat?“ a klepnutí na klíč `potvrzeni_smazani_davky_smazat`.

**Požadovaný assert contract:** Po prvním otevření je přesně jeden text „Smazat inzulín?“; seznam výsledků je nakonec `[false, true]`.

**Meze:** Titulek „Smazat inzulín?“ a tlačítko „Zrušit“ hledá podle českého textu bez českého locale; zdroj textů dialogu se nečetl. Výpočetní karta CALC pro samotný dialog potvrzení smazání neexistuje; technický popis je [Ruční dávka a pozdější záznam z pera](../../technika/dvoji-zapis-davky.md) a reference [`potvrditSmazaniDavky`](../mobile/denik-helpery.md#symbol-c5d1dfe5fabe8848).

<a id="symbol-76ea1b6b802b1317"></a>
#### 14. Klepnutí mimo dialog vrátí null a nic se nerozhodne

**ID:** `SYMBOL-76ea1b6b802b1317` · **Callback:** `374–380` (volání na ř. 373) · **Původní název:** `klepnutí mimo dialog ⇒ null (nic se nerozhodne)`

**Příprava:** `otevri` s akcí `tapAt` na bod (5, 5) v logických pixelech.

**Požadovaný assert contract:** Kromě asercí v `otevri` je výsledek `null`.

**Meze:** Předpokládá, že bod (5, 5) leží mimo dialog; skutečné rozměry dialogu test nekontroluje. Vazba: [CALC-DOUBLE-DOSE-CANDIDATE](../../medicina/dvoji-zapis-davky.md).

### Vlastní pomocné definice a registrace

<a id="symbol-e3d29a9d4023a5ef"></a>
#### `_t`

**ID:** `SYMBOL-e3d29a9d4023a5ef` · **Umístění:** `30` · **Role:** pomocná definice

Vrátí místní `DateTime` 18. 10. 2026 v hodinu `h` a minutu `m`. Použití: 7 z 14 případů modulu ([`main.@group:2.@test:1`](#symbol-269865afe2788322), [`main.@group:2.@test:2`](#symbol-1409181e1a262e9b), [`main.@group:2.@test:3`](#symbol-1fd537db5ea0caec), [`main.@group:2.@test:4`](#symbol-1d841941308fdf52), [`main.@group:2.@test:5`](#symbol-7c051a94032404ab), [`main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9), [`main.@group:2.@test:7`](#symbol-1cab197f87fa9ada)); v definici [`main.@group:1.tataz`](#symbol-549372cb30b5cd3a); v těle registrace na ř. 278, 282, 283, 287.

<a id="symbol-23277cade9563f83"></a>
#### `_zPera`

**ID:** `SYMBOL-23277cade9563f83` · **Umístění:** `32–41` · **Role:** pomocná definice

Vytvoří [`InsulinDose`](../mobile/pero-kontrakt-typy-adaptery.md#symbol-0d3b9ce738759f71) z pera: množství `u` v U, typ `typ` (výchozí `rapid`), název NovoRapid, čas `ts`, zdroj `novopen6`, pevné testovací sériové číslo pera a idempotenční klíč složený z času v ms a množství. Použití: v definici [`main.@group:2.pero`](#symbol-6dfed7a73783eb1c); v těle registrace na ř. 287.

<a id="symbol-35a0d4402d94a458"></a>
#### `main`

**ID:** `SYMBOL-35a0d4402d94a458` · **Umístění:** `43–382` · **Role:** registrační kořen

Lokální `void main()` inicializuje testovací vazbu Flutteru, vypne varování driftu o více databázích (`dontWarnAboutMultipleDatabases`) a registruje tři skupiny.

<a id="symbol-9d590f98190d1c8f"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9d590f98190d1c8f` · **Umístění:** `47–74` · **Role:** registrační kořen

Registruje skupinu „⭐ čisté pravidlo „podobná dávka““ s lokální funkcí `tataz` a třemi případy.

<a id="symbol-549372cb30b5cd3a"></a>
#### `main.@group:1.tataz`

**ID:** `SYMBOL-549372cb30b5cd3a` · **Umístění:** `48–56` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-9d590f98190d1c8f)

Zavolá [`moznaTatazDavka`](../mobile/dvoji-zapis-davky.md#symbol-7125076453bd455d) s ruční dávkou `r` v U typu `rt` (výchozí `rapid`) ve 12:00 a dávkou z pera `p` v U typu `pt` (výchozí `rapid`) ve 12:00 posunuté o `minut` min (výchozí 10 min, záporná hodnota znamená pero před ručním záznamem). Vrátí výsledek pravidla. Použití: 3 z 14 případů modulu ([`main.@group:1.@test:1`](#symbol-3054c6389dff1bd3), [`main.@group:1.@test:2`](#symbol-6aff8e8ac4feade2), [`main.@group:1.@test:3`](#symbol-c66f92736e7f7c37)).

<a id="symbol-deaea19951da04df"></a>
#### `main.@group:2`

**ID:** `SYMBOL-deaea19951da04df` · **Umístění:** `76–267` · **Role:** registrační kořen

Registruje skupinu „⭐ databáze: najít / Ano / Ne / zavřeno“ s proměnnými `db` a `dao`, `setUp`, `tearDown`, lokálními funkcemi `rucni`, `pero` a `vse` a sedmi případy.

<a id="symbol-41447dd78ad63127"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-41447dd78ad63127` · **Umístění:** `80–89` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné výchozí hodnoty atrapy `SharedPreferences`, otevře `AppDatabase.forTesting` nad `NativeDatabase.memory()` se synchronním zavíráním proudů a vezme `db.insulinDoseDao`.

<a id="symbol-dbbf5cf33858454d"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-dbbf5cf33858454d` · **Umístění:** `91` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi (`db.close()`).

<a id="symbol-623b4ebce6cdfc95"></a>
#### `main.@group:2.rucni`

**ID:** `SYMBOL-623b4ebce6cdfc95` · **Umístění:** `93–108` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-deaea19951da04df)

Vloží přes [`InsulinDoseDao.insertDose`](../mobile/inzulinove-davky-dao.md#symbol-62c9ed20b486f1bf) ruční dávku: místní UUID a idempotenční klíč `rucni-` s časem v ms, uživatel 1, množství `u` v U, typ `typ` (výchozí `rapid`), název NovoRapid, čas `ts`, zdroj `manual`, stav synchronizace `pending`, časy vytvoření a změny `ts`. Sériové číslo pera nenastavuje. Použití: 7 z 14 případů modulu ([`main.@group:2.@test:1`](#symbol-269865afe2788322), [`main.@group:2.@test:2`](#symbol-1409181e1a262e9b), [`main.@group:2.@test:3`](#symbol-1fd537db5ea0caec), [`main.@group:2.@test:4`](#symbol-1d841941308fdf52), [`main.@group:2.@test:5`](#symbol-7c051a94032404ab), [`main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9), [`main.@group:2.@test:7`](#symbol-1cab197f87fa9ada)).

<a id="symbol-6dfed7a73783eb1c"></a>
#### `main.@group:2.pero`

**ID:** `SYMBOL-6dfed7a73783eb1c` · **Umístění:** `110–129` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-deaea19951da04df)

Sestaví dávku z pera přes `_zPera(ts, u)`, vloží ji přes [`InsulinDoseDao.insertDose`](../mobile/inzulinove-davky-dao.md#symbol-62c9ed20b486f1bf) (místní UUID `uuid-` s idempotenčním klíčem, uživatel 1, množství `u` v U, typ `rapid`, zdroj `novopen6`, sériové číslo pera a klíč z `_zPera`, stav `pending`) a vrátí ji jako [`InsulinDose`](../mobile/pero-kontrakt-typy-adaptery.md#symbol-0d3b9ce738759f71). Použití: 7 z 14 případů modulu ([`main.@group:2.@test:1`](#symbol-269865afe2788322), [`main.@group:2.@test:2`](#symbol-1409181e1a262e9b), [`main.@group:2.@test:3`](#symbol-1fd537db5ea0caec), [`main.@group:2.@test:4`](#symbol-1d841941308fdf52), [`main.@group:2.@test:5`](#symbol-7c051a94032404ab), [`main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9), [`main.@group:2.@test:7`](#symbol-1cab197f87fa9ada)).

<a id="symbol-b3def25f458bc12e"></a>
#### `main.@group:2.vse`

**ID:** `SYMBOL-b3def25f458bc12e` · **Umístění:** `131–134` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-deaea19951da04df)

Načte všechny řádky tabulky `insulinDosesTable` včetně smazaných a seřadí je podle času vzestupně. Použití: 4 z 14 případů modulu ([`main.@group:2.@test:4`](#symbol-1d841941308fdf52), [`main.@group:2.@test:5`](#symbol-7c051a94032404ab), [`main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9), [`main.@group:2.@test:7`](#symbol-1cab197f87fa9ada)).

<a id="symbol-96c61b16a7827cdc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-96c61b16a7827cdc` · **Umístění:** `269–381` · **Role:** registrační kořen

Registruje skupinu „⭐ dialog (UX)“. Při registraci vytvoří kandidáta `k` ([`DvojiZapisKandidat`](../mobile/dvoji-zapis-davky.md#symbol-d8b6b0f54a655c7e)): ruční řádek 4 U typu `rapid` ve 12:00 (místní ID 1, zdroj `manual`, stav `pending`, nesmazaný, ne prostřik) a dávku z pera `_zPera` 4,5 U ve 12:07. Obsahuje lokální funkci `otevri` a čtyři případy.

<a id="symbol-6d7b83f2c67fd7de"></a>
#### `main.@group:3.otevri`

**ID:** `SYMBOL-6d7b83f2c67fd7de` · **Umístění:** `290–325` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-96c61b16a7827cdc)

Vykreslí `MaterialApp` s českým locale a lokalizacemi, v ní tlačítko „otevřít“, jehož `onPressed` zavolá [`ukazDotazDvojiZapis`](../mobile/dvoji-zapis-davky.md#symbol-d8e8dee72e2233f6) s kandidátem `k`, uloží výsledek a nastaví příznak `hotovo`. Klepne na tlačítko, počká na ustálení a vyžaduje přesně jeden text „Je to tatáž dávka jako ruční záznam v 12:00?“ a přesně jeden widget s textem obsahujícím „z pera: 4,5 U v 12:07“. Potom provede předanou akci `akce`, počká na ustálení, vyžaduje `hotovo` `true` a vrátí výsledek dialogu. Komentář modulu ř. 3–4 cituje dotaz jako „Je to tatáž dávka, kterou jste zapsal(a) ručně v HH:MM?“; aserce ř. 316–319 vyžaduje jiné znění. Platí kód (FIND-D3-1500). Použití: 3 z 14 případů modulu ([`main.@group:3.@testWidgets:1`](#symbol-a88efeb714c99d83), [`main.@group:3.@testWidgets:2`](#symbol-4b06f88948acfe37), [`main.@group:3.@testWidgets:4`](#symbol-76ea1b6b802b1317)).

## Modul 2: `ux_korekce_prehled_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/ux_korekce_prehled_2026_10_02_test.dart`

Mobilní testy UX z 2. 10. 2026 (přání majitele po instalaci APK 1.23.0+31, dokumentační komentář knihovny ř. 1–13): rady ke korekci na Přehledu mají křížek, editor Přehledu má vypínač rad, rozložení karty IOB závisí na šířce a tlačítko Korekce stojí v kartě IOB vedle hodnoty. Testované jednotky: box [`UpozorneniKorekceBox`](../mobile/korekcni-upozorneni-box.md#symbol-584684ef7166b5db) s pamětí skrytých rad [`SkryteRadyKorekce`](../mobile/korekcni-upozorneni-box.md#symbol-70376558390ed496), upozornění [`UpozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-fe0b9d7b619c9ff4) s kódy [`UpozorneniKorekceKod`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-b856905eaa390979), přepínač `upozorneniKorekceZapnuto` v [`UserSettingsService`](../mobile/mistni-nastaveni.md#symbol-9a14c3b6f142674a), editor [`DashboardLayoutEditorPage`](../mobile/prehled-rozlozeni-editor.md#symbol-319442d095358dae) nad [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907), rozložení [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) s výsledkem [`IobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-0052405e9baf6eb7). Komentář ř. 5–8 popisuje stav před úpravou („dnes spadne“), komentář ř. 10 uvádí, že se mění jen zobrazení. Skupina 3 čte zdrojové soubory aplikace jako text cestou relativní k pracovní složce (podle komentáře ř. 12 se testy spouštějí z `mobile/`). Deklarace bez vlastní identity: pole `layout` a `slots` třídy `_PametovyBackend` (ř. 31–32), vyhledávače `_box` a `_krizek` (ř. 58–59), v `main` čas jídla `jidlo` 2. 10. 2026 12:15 (ř. 62), seznam `n2` s jedinou radou N2 (ř. 63–65) a `n2n1` s radou N2 a N1 s časem jídla (ř. 66–69), ve skupině 3 texty `dashboard` a `scaffold` (ř. 192–196). Dvě registrace `addTearDown` na ř. 152–153 předávají odkaz na metodu, ne closure, a proto nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-7acecaa3358db39f"></a>
#### 1. Křížek skryje aktuální radu i po dalším obnovení dat

**ID:** `SYMBOL-7acecaa3358db39f` · **Callback:** `78–92` · **Původní název:** `křížek skryje aktuální radu_2026_10_02`

**Příprava:** `_app` s [`UpozorneniKorekceBox`](../mobile/korekcni-upozorneni-box.md#symbol-584684ef7166b5db) nad seznamem `n2` (jediná rada N2) a `zavritelny` `true`; klepnutí na `_krizek`; znovu stejný box.

**Požadovaný assert contract:** Před klepnutím je `_box` nalezen jednou, po klepnutí ani po novém vykreslení se stejnou radou se nenajde.

**Meze:** Skrytí trvá jen v paměti [`SkryteRadyKorekce`](../mobile/korekcni-upozorneni-box.md#symbol-70376558390ed496) během případu; `setUp` ji před případem vymaže. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-a109f5d8ba368ce0"></a>
#### 2. Nová rada k jídlu se ukáže, skrytá rada N2 ne

**ID:** `SYMBOL-a109f5d8ba368ce0` · **Callback:** `95–107` (volání na ř. 94) · **Původní název:** `nová rada (jídlo) se ukáže, skrytá ne_2026_10_02`

**Příprava:** Box s `n2` skrytý křížkem, potom box se seznamem `n2n1` (rada N2 a rada N1 s jídlem 2. 10. 2026 12:15).

**Požadovaný assert contract:** `_box` je nalezen jednou, přesně jeden widget obsahuje „12:15“ a žádný widget neobsahuje „Glykémie klesá“.

**Meze:** Test předpokládá, že text rady N2 obsahuje „Glykémie klesá“ a text N1 čas jídla 12:15; texty rad se nečetly (reference [`UpozorneniKorekceBox`](../mobile/korekcni-upozorneni-box.md#symbol-584684ef7166b5db)). Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-526bbadc8c18a99f"></a>
#### 3. Když situace skončí a vrátí se, rada je zase vidět

**ID:** `SYMBOL-526bbadc8c18a99f` · **Callback:** `110–130` (volání na ř. 109) · **Původní název:** `situace skončí a vrátí se ⇒ rada je zase vidět_2026_10_02`

**Příprava:** Box s `n2` skrytý křížkem, potom box s prázdným seznamem rad (komentář: pokles skončil), potom znovu box s `n2` (komentář: nová situace).

**Požadovaný assert contract:** `_box` je na konci nalezen jednou.

**Meze:** Mezikrok s prázdným seznamem test sám nekontroluje. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-d90655bb318eed08"></a>
#### 4. Box bez zavíratelnosti nemá křížek a je vidět i po skrytí na Přehledu

**ID:** `SYMBOL-d90655bb318eed08` · **Callback:** `133–145` (volání na ř. 132) · **Původní název:** `u návrhu dávky / Korekce bez křížku a vždy vidět_2026_10_02`

**Příprava:** Box s `n2` a `zavritelny` `true` skrytý křížkem; potom box s `n2` bez parametru `zavritelny` (komentář: stejná rada na stránce Korekce nebo u návrhu).

**Požadovaný assert contract:** `_box` je nalezen jednou a `_krizek` se nenajde.

**Meze:** Název jmenuje návrh dávky a stránku Korekce; test vykresluje jen samotný box s výchozím `zavritelny`, ne tyto stránky. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-1f8704a293423f1b"></a>
#### 5. Vypínač rad v editoru Přehledu vypne rady

**ID:** `SYMBOL-1f8704a293423f1b` · **Callback:** `149–175` (volání na ř. 148) · **Původní název:** `editor Přehledu: vypínač rad natrvalo_2026_10_02`

**Příprava:** Testovací okno 1080 × 3200 fyzických pixelů s poměrem 2,0 (obnova přes `addTearDown`), [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) nad `_PametovyBackend`, [`DashboardLayoutEditorPage`](../mobile/prehled-rozlozeni-editor.md#symbol-319442d095358dae) v `MaterialApp` s českým locale; po ustálení posun o 200 logických pixelů v prvním `Scrollable`, dokud není vidět klíč `editor_upozorneni_korekce`; klepnutí na něj.

**Požadovaný assert contract:** Vypínač je nalezen jednou a po klepnutí má `UserSettingsService.upozorneniKorekceZapnuto` hodnotu `false`.

**Meze:** Název říká „natrvalo“; test kontroluje jen statický přepínač v paměti, ne uložení nastavení ani obsah `_PametovyBackend`. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-53d82366898102d9"></a>
#### 6. Šířka běžného telefonu 380 dává řádek s ikonou

**ID:** `SYMBOL-53d82366898102d9` · **Callback:** `179–181` (volání na ř. 178) · **Původní název:** `běžný telefon ⇒ ikona, text, hodnota a Korekce v řádku_2026_10_02`

**Příprava:** [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) pro šířku 380 logických pixelů.

**Požadovaný assert contract:** Výsledek `IobKartaRozlozeni.sIkonou`.

**Meze:** Název popisuje ikonu, text, hodnotu a Korekci v řádku; test porovnává jen hodnotu výčtu. Podle reference [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) je mez 370 logických pixelů; přímo na mezi test nezkouší. Výpočetní karta CALC pro rozložení karty IOB podle šířky neexistuje; technický popis je reference [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) a [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-b0785147ede789e2"></a>
#### 7. Užší karta 320 a 296 je bez ikony

**ID:** `SYMBOL-b0785147ede789e2` · **Callback:** `182–185` · **Původní název:** `užší ⇒ bez ikony, Korekce dál vedle hodnoty_2026_10_02`

**Příprava:** [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) pro šířky 320 a 296 logických pixelů.

**Požadovaný assert contract:** Obě volání vrátí `IobKartaRozlozeni.bezIkony`.

**Meze:** Podle reference [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) je dolní mez této větve 290 logických pixelů; přímo na mezi test nezkouší. Výpočetní karta CALC pro rozložení karty IOB podle šířky neexistuje; technický popis je reference [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) a [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-ced0c1c2075f318f"></a>
#### 8. Velmi úzká karta 250 dává tlačítko pod hodnotou

**ID:** `SYMBOL-ced0c1c2075f318f` · **Callback:** `186–188` · **Původní název:** `velmi úzko ⇒ až teď tlačítko pod hodnotu_2026_10_02`

**Příprava:** [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) pro šířku 250 logických pixelů.

**Požadovaný assert contract:** Výsledek `IobKartaRozlozeni.tlacitkoPod`.

**Meze:** Vykreslení karty test nezkouší. Výpočetní karta CALC pro rozložení karty IOB podle šířky neexistuje; technický popis je reference [`iobKartaRozlozeni`](../mobile/prehled-oura-a-iob.md#symbol-66c671afd02416f3) a [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-63a70605c139004f"></a>
#### 9. Tlačítko Korekce je jen v kartě IOB, ne pod CGM

**ID:** `SYMBOL-63a70605c139004f` · **Callback:** `198–208` · **Původní název:** `tlačítko je jen v kartě IOB, ne pod CGM_2026_10_02`

**Příprava:** Text `dashboard_page.dart` načtený při registraci skupiny.

**Požadovaný assert contract:** Řetězec `KorekceTlacitko(` je v textu právě jednou a leží za `class _IobCard` a před dalším výskytem `class ` (hledaným od pozice o 10 znaků za začátkem řetězce `class _IobCard`).

**Meze:** Jde o hledání textu bez odstranění komentářů; vykreslení ani přítomnost karty CGM se nekontroluje. Tlačítko je [`KorekceTlacitko`](../mobile/korekce.md#symbol-2c20d619f146f3b1). Statická kontrola textu zdrojového souboru, ne výpočet; výpočetní karta CALC se na ni nevztahuje. Technický popis je [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-5d0cedb11f980506"></a>
#### 10. Tlačítko Korekce je vedle hodnoty, pod ní jen v nouzi

**ID:** `SYMBOL-5d0cedb11f980506` · **Callback:** `210–217` · **Původní název:** `tlačítko je VEDLE hodnoty, pod ní jen v nouzi_2026_10_02`

**Příprava:** Text `dashboard_page.dart`; komentář cituje přání majitele z 2. 10. „chci to vedle sebe“.

**Požadovaný assert contract:** Text odpovídá regulárnímu výrazu `hodnota,\s*const SizedBox\(width: 8\),\s*tlacitko,` (hodnota, mezera 8 logických pixelů, tlačítko).

**Meze:** Kontroluje jen pořadí v textu; větev „pod hodnotou“ ani skutečné rozložení na obrazovce nekontroluje. Statická kontrola textu zdrojového souboru, ne výpočet; výpočetní karta CALC se na ni nevztahuje. Technický popis je [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-7980245b31bfe0d5"></a>
#### 11. Korekce je i v nabídce prostředního tlačítka plus

**ID:** `SYMBOL-7980245b31bfe0d5` · **Callback:** `219–229` · **Původní název:** `Korekce je i pod prostředním „+"_2026_10_02`

**Příprava:** Text `main_scaffold.dart` ze skupiny a nově přečtený `lib/presentation/widgets/fab_akce_definice.dart` (komentář U15 / K-U10-1 z 19. 10. 2026: definice dlaždic jsou v tomto souboru).

**Požadovaný assert contract:** `main_scaffold.dart` obsahuje `fabAkceDefinice(`; `fab_akce_definice.dart` obsahuje `Key('fab_akce_korekce')`, `korekce = '/korekce'` a `onTap: trasa(FabAkceCile.korekce)`.

**Meze:** Jen přítomnost textu; navigaci ani zobrazení nabídky nekontroluje. Funkce je [`fabAkceDefinice`](../mobile/definice-rychlych-akci.md#symbol-a5be35065827b657). Statická kontrola textu zdrojového souboru, ne výpočet; výpočetní karta CALC se na ni nevztahuje. Technický popis je [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

<a id="symbol-4b596c6a31a81020"></a>
#### 12. Rady na Přehledu mají křížek

**ID:** `SYMBOL-4b596c6a31a81020` · **Callback:** `231–233` · **Původní název:** `rady na Přehledu mají křížek_2026_10_02`

**Příprava:** Text `dashboard_page.dart`.

**Požadovaný assert contract:** Řetězec `zavritelny: true` je v textu právě dvakrát.

**Meze:** Neověřuje, u kterých dvou míst se řetězec vyskytuje. Statická kontrola textu zdrojového souboru, ne výpočet; výpočetní karta CALC se na ni nevztahuje. Technický popis je [Jak Přehled sestavuje a obnovuje karty](../../technika/prehled-karty-a-obnova.md).

### Vlastní pomocné definice a registrace

<a id="symbol-bd49fe1d4fc16c14"></a>
#### `_PametovyBackend`

**ID:** `SYMBOL-bd49fe1d4fc16c14` · **Umístění:** `30–49` · **Role:** pomocná definice

Paměťová náhrada rozhraní [`DashboardLayoutBackend`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-af6544b7ad1171f0) s poli `layout` a `slots` (bez vlastní identity); nic se neukládá mimo instanci. Použití: 1 z 12 případů modulu ([`main.@testWidgets:1`](#symbol-1f8704a293423f1b)).

<a id="symbol-1624cb99ed1d47f0"></a>
#### `_PametovyBackend.readLayout`

**ID:** `SYMBOL-1624cb99ed1d47f0` · **Umístění:** `34–35` · **Definice:** ř. 35 (rozsah začíná anotací na ř. 34) · **Role:** pomocná definice · **Vlastník:** [`_PametovyBackend`](#symbol-bd49fe1d4fc16c14)

Vrátí uložený text rozložení `layout`, na začátku `null`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) přes rozhraní `DashboardLayoutBackend` (pole `_backend`).

<a id="symbol-1f439bc55e8ae512"></a>
#### `_PametovyBackend.writeLayout`

**ID:** `SYMBOL-1f439bc55e8ae512` · **Umístění:** `37–40` · **Definice:** ř. 38 (rozsah začíná anotací na ř. 37) · **Role:** pomocná definice · **Vlastník:** [`_PametovyBackend`](#symbol-bd49fe1d4fc16c14)

Uloží předaný text rozložení do `layout`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) přes rozhraní `DashboardLayoutBackend` (pole `_backend`).

<a id="symbol-805b2bd52ead09b3"></a>
#### `_PametovyBackend.readGarminSlots`

**ID:** `SYMBOL-805b2bd52ead09b3` · **Umístění:** `42–43` · **Definice:** ř. 43 (rozsah začíná anotací na ř. 42) · **Role:** pomocná definice · **Vlastník:** [`_PametovyBackend`](#symbol-bd49fe1d4fc16c14)

Vrátí uložený text slotů Garmin `slots`, na začátku `null`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) přes rozhraní `DashboardLayoutBackend` (pole `_backend`).

<a id="symbol-158c84c18d9df293"></a>
#### `_PametovyBackend.writeGarminSlots`

**ID:** `SYMBOL-158c84c18d9df293` · **Umístění:** `45–48` · **Definice:** ř. 46 (rozsah začíná anotací na ř. 45) · **Role:** pomocná definice · **Vlastník:** [`_PametovyBackend`](#symbol-bd49fe1d4fc16c14)

Uloží předaný text slotů Garmin do `slots`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) přes rozhraní `DashboardLayoutBackend` (pole `_backend`).

<a id="symbol-84bcdfad9ba2ff4a"></a>
#### `_app`

**ID:** `SYMBOL-84bcdfad9ba2ff4a` · **Umístění:** `51–56` · **Role:** pomocná definice

Obalí widget `child` do `MaterialApp` s českým locale, lokalizacemi a `Scaffold`. Použití: 4 z 12 případů modulu ([`main.@group:1.@testWidgets:1`](#symbol-7acecaa3358db39f), [`main.@group:1.@testWidgets:2`](#symbol-a109f5d8ba368ce0), [`main.@group:1.@testWidgets:3`](#symbol-526bbadc8c18a99f), [`main.@group:1.@testWidgets:4`](#symbol-d90655bb318eed08)).

<a id="symbol-251734277d3a41a2"></a>
#### `main`

**ID:** `SYMBOL-251734277d3a41a2` · **Umístění:** `61–235` · **Role:** registrační kořen

Lokální `void main()` připraví čas jídla a seznamy rad `n2` a `n2n1`, registruje `setUp`, `tearDown`, skupinu 1, samostatný případ editoru a skupiny 2 a 3.

<a id="symbol-8cee8f2ea83e8f0e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-8cee8f2ea83e8f0e` · **Umístění:** `71–74` · **Role:** registrační kořen

Před každým případem modulu vymaže paměť skrytých rad přes [`SkryteRadyKorekce.reset`](../mobile/korekcni-upozorneni-box.md#symbol-061cbf2d01c4353f) a nastaví statický přepínač `UserSettingsService.upozorneniKorekceZapnuto` na `true`.

<a id="symbol-12eb8d79684ed5d7"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-12eb8d79684ed5d7` · **Umístění:** `75` · **Role:** registrační kořen

Po každém případu modulu vrátí statický přepínač `UserSettingsService.upozorneniKorekceZapnuto` na `true`.

<a id="symbol-e5cac1823390c68c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e5cac1823390c68c` · **Umístění:** `77–146` · **Role:** registrační kořen

Registruje skupinu „křížek na radách (Přehled)“ se čtyřmi widget případy.

<a id="symbol-d4a07c96f7426670"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d4a07c96f7426670` · **Umístění:** `177–189` · **Role:** registrační kořen

Registruje skupinu „rozložení karty IOB podle šířky“ se třemi případy.

<a id="symbol-eaa807f9c621d4fc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-eaa807f9c621d4fc` · **Umístění:** `191–234` · **Role:** registrační kořen

Registruje skupinu „umístění tlačítka Korekce (zdrojový kód)“. Při registraci synchronně přečte `lib/presentation/pages/dashboard/dashboard_page.dart` do `dashboard` a `lib/presentation/widgets/main_scaffold.dart` do `scaffold`; chybějící soubor by selhal už při registraci. Obsahuje čtyři případy.

## Modul 3: `sken_a_db_nabidka_davky_2026_09_23_test.dart`

**Zdroj:** `mobile/test/sken_a_db_nabidka_davky_2026_09_23_test.dart`

Mobilní testy hlášení majitele z 23. 9. 2026 (komentář ř. 1–37): po zápisu jídla ze skeneru čárového kódu nebo z hledání v databázi potravin se nenabízela dávková karta. Komentář popisuje příčinu, opravu a body A až D, které se hlídají. Testované jednotky: rozhodnutí [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) s verdikty [`BolusOfferVerdict`](../mobile/rychle-pridani.md#symbol-b9e81b0d80363006), věta [`bolusNotOfferedMessage`](../mobile/rychle-pridani.md#symbol-98aab5e64cf3edc0) a její zobrazení [`showBolusNotOffered`](../mobile/rychle-pridani.md#symbol-2dceca565551dfea), převod [`PublicFood.macrosForPortion`](../mobile/potraviny-klient.md#symbol-6e775f3627228a85) na [`PublicFood`](../mobile/potraviny-klient.md#symbol-54894d9ad46d41f2) a [`scaleCarbsGramsForBolus`](../mobile/rychle-pridani.md#symbol-4d8491a99b7c24f7). Skupiny C a D čtou zdrojové soubory aplikace jako text přes `_cti` a před hledáním odstraní komentáře přes `_bezKomentaru`; hlídají zapojení [`offerBolusAfterFoodDbRecord`](../mobile/rychle-pridani.md#symbol-df02bfc2054d5f33), [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) a [`NutritionCardResult`](../mobile/karta-potraviny.md#symbol-d2a181e60a6a1d0e). Podle reference [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) je pořadí rozhodnutí offline, potom starší než 60 min, potom serverové ID nebo kladné sacharidy, jinak bez sacharidů. Komentář ř. 33–34 uvádí, že se výpočet dávky nemění. Deklarace bez vlastní identity: čas `now` 23. 9. 2026 12:00 (ř. 49) a potravina `food` skupiny C (ř. 216).

### Dohledatelné test cases

<a id="symbol-a3354de3e04fb44c"></a>
#### 1. Online, čerstvé jídlo se sacharidy vede k nabídce

**ID:** `SYMBOL-a3354de3e04fb44c` · **Callback:** `52–63` · **Původní název:** `✅ online + čerstvé + sacharidy → offer`

**Příprava:** [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) online, čas jídla = `now`, sacharidy 45 g, bez serverového ID.

**Požadovaný assert contract:** Výsledek `BolusOfferVerdict.offer`.

**Meze:** Jen jedna kombinace vstupů. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-689fe1e94b5cc84e"></a>
#### 2. Bez sacharidů, ale se serverovým ID vede k nabídce

**ID:** `SYMBOL-689fe1e94b5cc84e` · **Callback:** `65–76` · **Původní název:** `✅ bez sacharidů, ale se serverovým ID (historie) → offer`

**Příprava:** [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) online, čas jídla = `now`, sacharidy `null`, se serverovým ID.

**Požadovaný assert contract:** Výsledek `BolusOfferVerdict.offer`.

**Meze:** Sacharidy 0 g se serverovým ID test nezkouší. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-8ac192fd128129be"></a>
#### 3. Offline vede k verdiktu offline i při jinak platných vstupech

**ID:** `SYMBOL-8ac192fd128129be` · **Callback:** `78–89` · **Původní název:** `⛔ offline → offline (i když je vše ostatní v pořádku)`

**Příprava:** [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) offline, čas jídla = `now`, sacharidy 45 g, se serverovým ID.

**Požadovaný assert contract:** Výsledek `BolusOfferVerdict.offline`.

**Meze:** Jen jedna kombinace vstupů. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-685b8571b9900d42"></a>
#### 4. Offline má přednost před starým jídlem

**ID:** `SYMBOL-685b8571b9900d42` · **Callback:** `92–103` (volání na ř. 91) · **Původní název:** `⛔ offline má přednost před „zpětně" (pořadí jako v ruční cestě)`

**Příprava:** [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) offline, čas jídla o 3 h dřív než `now`, sacharidy 45 g, bez serverového ID.

**Požadovaný assert contract:** Výsledek `BolusOfferVerdict.offline`.

**Meze:** Pořadí ostatních větví zde test nezkouší. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-10b5ee982000003c"></a>
#### 5. Jídlo starší než 60 min vede k tooOld, přesně 60 min ještě projde

**ID:** `SYMBOL-10b5ee982000003c` · **Callback:** `106–128` (volání na ř. 105) · **Původní název:** `⛔ jídlo starší než 60 min → tooOld; přesně 60 min ještě projde`

**Příprava:** [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) online, sacharidy 45 g, bez serverového ID, čas jídla 61 min a podruhé 60 min před `now`. Komentář uvádí, že BUG-025 používalo `inMinutes > 60`, takže 60 min ještě není zpětně.

**Požadovaný assert contract:** Pro 61 min `BolusOfferVerdict.tooOld`, pro 60 min `BolusOfferVerdict.offer`.

**Meze:** Že starší jídlo má přednost i před nabídkou se sacharidy, dokládá první volání. Čas mezi 60 a 61 min ani budoucí čas jídla test nezkouší. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-2eff619c0bebc2c8"></a>
#### 6. Bez sacharidů i bez serverového ID vede k noCarbs

**ID:** `SYMBOL-2eff619c0bebc2c8` · **Callback:** `130–144` · **Původní název:** `bez sacharidů i bez serverového ID → noCarbs (ne prázdno)`

**Příprava:** V cyklu pro sacharidy `null` a 0 g: [`decideBolusOffer`](../mobile/rychle-pridani.md#symbol-df4d01b579cce124) online, čas jídla = `now`, bez serverového ID.

**Požadovaný assert contract:** Obě volání vrátí `BolusOfferVerdict.noCarbs` (důvod obsahuje hodnotu sacharidů).

**Meze:** Záporné ani nekonečné sacharidy test nezkouší. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-6384a36483b59074"></a>
#### 7. Verdikt bez nabídky má větu s důvodem, nabídka žádnou

**ID:** `SYMBOL-6384a36483b59074` · **Callback:** `148–166` · **Původní název:** `každý ne-offer verdikt má větu s důvodem; offer nemá žádnou`

**Příprava:** České lokalizace `lookupAppLocalizations(cs)`; [`bolusNotOfferedMessage`](../mobile/rychle-pridani.md#symbol-98aab5e64cf3edc0) v cyklu pro hodnoty výčtu [`BolusOfferVerdict`](../mobile/rychle-pridani.md#symbol-b9e81b0d80363006).

**Požadovaný assert contract:** Pro `offer` je výsledek `null`; pro ostatní hodnoty není `null`, po oříznutí není prázdný a malými písmeny obsahuje „doporu“ nebo „dávk“.

**Meze:** Celé znění vět se nečetlo; test hlídá jen podřetězce a jen českou verzi. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-00a09bc9d6d2df5b"></a>
#### 8. showBolusNotOffered opravdu ukáže SnackBar s důvodem

**ID:** `SYMBOL-00a09bc9d6d2df5b` · **Callback:** `169–212` (volání na ř. 168) · **Původní název:** `showBolusNotOffered OPRAVDU ukáže SnackBar s důvodem`

**Příprava:** `MaterialApp` s českým locale a lokalizacemi; `Builder` uloží `BuildContext`. V cyklu pro `offline`, `tooOld` a `noCarbs` zavolá [`showBolusNotOffered`](../mobile/rychle-pridani.md#symbol-2dceca565551dfea), vykreslí snímek a potom SnackBar skryje a počká na ustálení. Nakonec zavolá funkci pro `offer` a posune čas o 5 s.

**Požadovaný assert contract:** Pro každý ze tří verdiktů je přesně jeden text rovný české větě [`bolusNotOfferedMessage`](../mobile/rychle-pridani.md#symbol-98aab5e64cf3edc0); po volání pro `offer` není žádný `SnackBar`.

**Meze:** Posun o 5 s podle komentáře nechá doběhnout časovače SnackBarů (4 s), aby test neskončil s čekajícím časovačem; délku zobrazení test nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-e2eaa4174d754c7a"></a>
#### 9. Sacharidy na porci: 50 g na 100 g krát 200 g dává 100 g

**ID:** `SYMBOL-e2eaa4174d754c7a` · **Callback:** `219–221` (volání na ř. 218) · **Původní název:** `PublicFood.macrosForPortion: 50 g/100 g × 200 g = 100 g sacharidů`

**Příprava:** [`PublicFood.macrosForPortion`](../mobile/potraviny-klient.md#symbol-6e775f3627228a85) potraviny `food` (50 g sacharidů na 100 g) pro porci 200 g.

**Požadovaný assert contract:** Položka `carbs` je 100 (g).

**Meze:** Ostatní makroživiny test nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-491c4f420b141b33"></a>
#### 10. Helper posílá poměr porce ku porci, sacharidy se nemění

**ID:** `SYMBOL-491c4f420b141b33` · **Callback:** `223–228` · **Původní název:** `helper posílá poměr porce/porce = ×1 → sacharidy se NEMĚNÍ`

**Příprava:** Sacharidy porce 100 g z `macrosForPortion(200)`; [`scaleCarbsGramsForBolus`](../mobile/rychle-pridani.md#symbol-4d8491a99b7c24f7) se sacharidy 100 g, výchozím množstvím 200 a zadaným množstvím 200. Komentář uvádí, že takto volá [`offerBolusAfterFoodDbRecord`](../mobile/rychle-pridani.md#symbol-df02bfc2054d5f33).

**Požadovaný assert contract:** Výsledek 100 g.

**Meze:** Že tak volá i produkční helper, ověřuje jen statický případ `main.@group:3.@test:5`. Podle reference [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) platí poměr jedna jen pro výchozí množství nad 0,01; tuto mez test nezkouší. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-7cba4d5e77794cc8"></a>
#### 11. Poslání sacharidů na 100 g místo porce by dalo dvojnásobek

**ID:** `SYMBOL-7cba4d5e77794cc8` · **Callback:** `231–237` (volání na ř. 230) · **Původní název:** `🪤 kdyby se poslalo „na 100 g" místo porce, vyšlo by DVOJNÁSOBEK`

**Příprava:** [`scaleCarbsGramsForBolus`](../mobile/rychle-pridani.md#symbol-4d8491a99b7c24f7) se sacharidy porce 100 g, výchozím množstvím 100 a zadaným množstvím 200 (komentář: past dvojího přepočtu).

**Požadovaný assert contract:** Výsledek 200 g.

**Meze:** Dokumentuje past jako hodnotu; že ji produkční kód nepoužívá, hlídá statický případ `main.@group:3.@test:5`. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-dfe6adf473913b45"></a>
#### 12. Ruční cesta nad řádkem z databáze: změna porce je jeden přepočet

**ID:** `SYMBOL-dfe6adf473913b45` · **Callback:** `239–244` · **Původní název:** `ruční cesta nad řádkem z DB: změna porce = jeden přepočet`

**Příprava:** [`scaleCarbsGramsForBolus`](../mobile/rychle-pridani.md#symbol-4d8491a99b7c24f7) se sacharidy 100 g, výchozím množstvím 200 a zadaným množstvím 100 (komentář: katalog uloží 100 g sacharidů pro výchozí porci 200 g, uživatel zadá 100 g).

**Požadovaný assert contract:** Výsledek 50 g.

**Meze:** Uložení katalogu ani obrazovku rychlého přidání test nevolá. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-98e13a8521d37b0e"></a>
#### 13. Ve zdroji helperu je výchozí množství rovno zadanému

**ID:** `SYMBOL-98e13a8521d37b0e` · **Callback:** `246–262` · **Původní název:** `⭐ ve zdrojáku helperu je basis == portions (statická pojistka)`

**Příprava:** Text `lib/presentation/pages/quick_add/bolus_offer_after_meal.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Text bez komentářů odpovídá regulárnímu výrazu volání `scaleCarbsGramsForBolus(result.carbsGrams, result.portionG, result.portionG)` s volitelnými mezerami a čárkou na konci.

**Meze:** Jen tvar textu volání; že je volání v [`offerBolusAfterFoodDbRecord`](../mobile/rychle-pridani.md#symbol-df02bfc2054d5f33) a dosažitelné, test nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-7dd561027759d08a"></a>
#### 14. Karta potraviny bere sacharidy z macrosForPortion

**ID:** `SYMBOL-7dd561027759d08a` · **Callback:** `265–282` (volání na ř. 264) · **Původní název:** `⭐ NutritionCard bere sacharidy z macrosForPortion (jediný přepočet)`

**Příprava:** Text `lib/presentation/widgets/nutrition_card.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Text obsahuje `_macros['carbs']` a neodpovídá regulárnímu výrazu `carbsPer100g\s*!?\s*\*`.

**Meze:** Komentář mluví o vlastním násobení „/ 100“; výraz zachytí jen násobení hned za `carbsPer100g`, ne jiný tvar výpočtu. Platí kód. Karta je [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf). Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-77ead20328622af5"></a>
#### 15. Karta potraviny už neotvírá kartu s dávkou sama

**ID:** `SYMBOL-77ead20328622af5` · **Callback:** `286–303` · **Původní název:** `⛔ NutritionCard už NEOTVÍRÁ MealInsightCard sama`

**Příprava:** Text `nutrition_card.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Text neobsahuje `MealInsightCard.show(` a obsahuje `NutritionCardResult(`.

**Meze:** Jen přítomnost textu; že karta výsledek opravdu vrací volajícímu, test nekontroluje. Výsledek je [`NutritionCardResult`](../mobile/karta-potraviny.md#symbol-d2a181e60a6a1d0e). Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-a3840b07671d801f"></a>
#### 16. Skener i hledání předávají výsledek karty nahoru

**ID:** `SYMBOL-a3840b07671d801f` · **Callback:** `305–324` · **Původní název:** `⭐ skener i hledání předávají výsledek karty nahoru`

**Příprava:** V cyklu texty `lib/presentation/pages/food/barcode_scanner_page.dart` a `lib/presentation/pages/food/food_search_page.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Každý z obou textů odpovídá výrazu `Navigator.pop(context, result)` a neodpovídá výrazu `Navigator.pop(context, food)` (s volitelnými mezerami).

**Meze:** Jen tvar textu; proměnná `result` musí podle důvodu pocházet z `NutritionCard.show`, což test nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-db2a4b430dffc844"></a>
#### 17. Rychlé přidání i katalog po návratu z databáze nabídnou dávku

**ID:** `SYMBOL-db2a4b430dffc844` · **Callback:** `326–340` · **Původní název:** `⭐ QuickAdd i Katalog po návratu z DB nabídnou dávku`

**Příprava:** V cyklu texty `lib/presentation/pages/quick_add/quick_add_page.dart` a `lib/presentation/pages/meals_catalog/meals_catalog_page.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Oba texty obsahují `offerBolusAfterFoodDbRecord(`.

**Meze:** Jen přítomnost volání; podmínky a pořadí zavolání test nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-d8f73df9a23caaf5"></a>
#### 18. Ruční cesta jde přes totéž rozhodnutí decideBolusOffer

**ID:** `SYMBOL-d8f73df9a23caaf5` · **Callback:** `343–349` (volání na ř. 342) · **Původní název:** `⭐ ruční cesta jde přes TÝŽ decideBolusOffer (nemůže se rozejít)`

**Příprava:** Text `quick_add_page.dart` přes `_cti` a `_bezKomentaru`.

**Požadovaný assert contract:** Text obsahuje `decideBolusOffer(` i `showBolusNotOffered(`.

**Meze:** Název říká, že se cesty nemohou rozejít; test kontroluje jen přítomnost obou volání v textu. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

### Vlastní pomocné definice a registrace

<a id="symbol-2d326432e67c6de5"></a>
#### `main`

**ID:** `SYMBOL-2d326432e67c6de5` · **Umístění:** `48–351` · **Role:** registrační kořen

Lokální `void main()` nastaví čas `now` 23. 9. 2026 12:00 a registruje skupiny A až D.

<a id="symbol-aed60321c4301c03"></a>
#### `main.@group:1`

**ID:** `SYMBOL-aed60321c4301c03` · **Umístění:** `51–145` · **Role:** registrační kořen

Registruje skupinu „A. decideBolusOffer — čisté rozhodnutí“ se šesti případy.

<a id="symbol-be4d49d3eb5b5916"></a>
#### `main.@group:2`

**ID:** `SYMBOL-be4d49d3eb5b5916` · **Umístění:** `147–213` · **Role:** registrační kořen

Registruje skupinu „B. ⛔ Nikdy mlčet“ s jedním testem a jedním widget testem.

<a id="symbol-4a7f41cbc6b1506f"></a>
#### `main.@group:3`

**ID:** `SYMBOL-4a7f41cbc6b1506f` · **Umístění:** `215–283` · **Role:** registrační kořen

Registruje skupinu „C. ⚠️ Přepočet „na 100 g → porce“ se děje JEDNOU“. Při registraci vytvoří potravinu `food` ([`PublicFood`](../mobile/potraviny-klient.md#symbol-54894d9ad46d41f2) „Rohlík“, sacharidy 50 g na 100 g). Obsahuje šest případů.

<a id="symbol-7382ea255096a40e"></a>
#### `main.@group:4`

**ID:** `SYMBOL-7382ea255096a40e` · **Umístění:** `285–350` · **Role:** registrační kořen

Registruje skupinu „D. Statická pojistka zapojení obou cest“ se čtyřmi případy.

<a id="symbol-e48b42135a40898c"></a>
#### `_cti`

**ID:** `SYMBOL-e48b42135a40898c` · **Umístění:** `353–362` · **Definice:** ř. 354 (rozsah začíná dokumentačním komentářem na ř. 353) · **Role:** pomocná definice

Otevře `File(cesta)` relativně k aktuální pracovní složce, vyžaduje `existsSync()` `true` (důvod: soubor nenalezen, `flutter test` se spouští z `mobile/`) a vrátí celý text souboru. Dokumentační komentář uvádí cestu relativní k `mobile/`; to platí jen při spuštění z této složky. Použití: 6 z 18 případů modulu ([`main.@group:3.@test:5`](#symbol-98e13a8521d37b0e), [`main.@group:3.@test:6`](#symbol-7dd561027759d08a), [`main.@group:4.@test:1`](#symbol-77ead20328622af5), [`main.@group:4.@test:2`](#symbol-a3840b07671d801f), [`main.@group:4.@test:3`](#symbol-db2a4b430dffc844), [`main.@group:4.@test:4`](#symbol-d8f73df9a23caaf5)).

<a id="symbol-904f3eb70cc27613"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-904f3eb70cc27613` · **Umístění:** `364–367` · **Definice:** ř. 365 (rozsah začíná dokumentačním komentářem na ř. 364) · **Role:** pomocná definice

Nahradí mezerou blokové komentáře `/* … */` (i přes více řádků) a potom vše od `//` do konce řádku. Regulární výraz nerozlišuje řetězce, takže odstraní i `//` uvnitř řetězcového literálu. Použití: 6 z 18 případů modulu ([`main.@group:3.@test:5`](#symbol-98e13a8521d37b0e), [`main.@group:3.@test:6`](#symbol-7dd561027759d08a), [`main.@group:4.@test:1`](#symbol-77ead20328622af5), [`main.@group:4.@test:2`](#symbol-a3840b07671d801f), [`main.@group:4.@test:3`](#symbol-db2a4b430dffc844), [`main.@group:4.@test:4`](#symbol-d8f73df9a23caaf5)).

## Dohledatelnost vnořených callbacků

Vnořený callback není samostatný test case. Má původní ID a vlastníka s vlastní kotvou na této stránce. Typové callbacky (`sort`, predikáty `where` a `firstWhere`, argument `potvrditSmazani:` bez logiky, argument `akce` volání `otevri` a `builder` bez logiky) mají popis ověřený u každého řádku ve zdroji; callbacky s logikou jsou označené.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-62c308ba429987e1"></a>`SYMBOL-62c308ba429987e1` · `134` | `main.@group:2.vse.@sort:1`, `sort` | [helper `main.@group:2.vse`](#symbol-b3def25f458bc12e) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Porovná dva řádky podle času `timestamp` vzestupně. |
| <a id="symbol-88c21ec9eeca9401"></a>`SYMBOL-88c21ec9eeca9401` · `178–181` | `main.@group:2.@test:4.@potvrditSmazani:1`, argument `potvrditSmazani:` s logikou | [případ `main.@group:2.@test:4`](#symbol-1d841941308fdf52) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Zvýší počítadlo `dotazano` a vrátí `false` (uživatel zvolí Zrušit). |
| <a id="symbol-70b593b6de9c44c0"></a>`SYMBOL-70b593b6de9c44c0` · `185` | `main.@group:2.@test:4.@where:1`, `where` | [případ `main.@group:2.@test:4`](#symbol-1d841941308fdf52) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Propustí jen nesmazané řádky (`!isDeleted`). |
| <a id="symbol-03fd0d68063e1e16"></a>`SYMBOL-03fd0d68063e1e16` · `199` | `main.@group:2.@test:5.@potvrditSmazani:1`, argument `potvrditSmazani:` | [případ `main.@group:2.@test:5`](#symbol-7c051a94032404ab) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vrátí `true` (uživatel zvolí Smazat). |
| <a id="symbol-ab15dc226e3a79fb"></a>`SYMBOL-ab15dc226e3a79fb` · `204` | `main.@group:2.@test:5.@firstWhere:1`, `firstWhere` | [případ `main.@group:2.@test:5`](#symbol-7c051a94032404ab) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vybere první řádek se zdrojem `manual`. |
| <a id="symbol-e414ac628081f59a"></a>`SYMBOL-e414ac628081f59a` · `205` | `main.@group:2.@test:5.@firstWhere:2`, `firstWhere` | [případ `main.@group:2.@test:5`](#symbol-7c051a94032404ab) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vybere první řádek se zdrojem `novopen6`. |
| <a id="symbol-c30cca26f3c52611"></a>`SYMBOL-c30cca26f3c52611` · `222` | `main.@group:2.@test:6.@potvrditSmazani:1`, argument `potvrditSmazani:` s logikou | [případ `main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Při zavolání nechá test selhat přes `fail` (odpověď Ne nesmí nabízet smazání). |
| <a id="symbol-23516b61770813ea"></a>`SYMBOL-23516b61770813ea` · `226` | `main.@group:2.@test:6.@where:1`, `where` | [případ `main.@group:2.@test:6`](#symbol-1f767c86c6f1e3f9) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Propustí jen nesmazané řádky (`!isDeleted`). |
| <a id="symbol-ffcfb680608c9f1c"></a>`SYMBOL-ffcfb680608c9f1c` · `249` | `main.@group:2.@test:7.@potvrditSmazani:1`, argument `potvrditSmazani:` s logikou | [případ `main.@group:2.@test:7`](#symbol-1cab197f87fa9ada) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Při zavolání nechá test selhat přes `fail` (zavřený dialog nic nenabízí). |
| <a id="symbol-08377d2162ac9946"></a>`SYMBOL-08377d2162ac9946` · `254` | `main.@group:2.@test:7.@where:1`, `where` | [případ `main.@group:2.@test:7`](#symbol-1cab197f87fa9ada) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Propustí jen nesmazané řádky (`!isDeleted`). |
| <a id="symbol-b3f1f41d5083ed4e"></a>`SYMBOL-b3f1f41d5083ed4e` · `257` | `main.@group:2.@test:7.@firstWhere:1`, `firstWhere` | [případ `main.@group:2.@test:7`](#symbol-1cab197f87fa9ada) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vybere první řádek se zdrojem `manual`. |
| <a id="symbol-3df2471f7e0e7285"></a>`SYMBOL-3df2471f7e0e7285` · `302–310` | `main.@group:3.otevri.@builder:1`, `builder` | [helper `main.@group:3.otevri`](#symbol-6d7b83f2c67fd7de) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vrátí `Scaffold` s tlačítkem `TextButton` „otevřít“. |
| <a id="symbol-6d660b2c627ccece"></a>`SYMBOL-6d660b2c627ccece` · `304–307` | `main.@group:3.otevri.@builder:1.@onPressed:1`, `onPressed` uvnitř `builder` s logikou | [helper `main.@group:3.otevri`](#symbol-6d7b83f2c67fd7de) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Počká na `ukazDotazDvojiZapis(ctx, k)`, výsledek uloží do `vysledek` a nastaví `hotovo` na `true`. Lexikálně leží v callbacku `builder`; vlastníkem je nejbližší pomocná definice `otevri`. |
| <a id="symbol-909aecbcb460d79e"></a>`SYMBOL-909aecbcb460d79e` · `330` | `main.@group:3.@testWidgets:1.@otevri:1`, argument `akce` volání `otevri` | [případ `main.@group:3.@testWidgets:1`](#symbol-a88efeb714c99d83) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Klepne na widget s klíčem `u14_dvoji_zapis_ano`. |
| <a id="symbol-78f4bca795a3001e"></a>`SYMBOL-78f4bca795a3001e` · `338` | `main.@group:3.@testWidgets:2.@otevri:1`, argument `akce` volání `otevri` | [případ `main.@group:3.@testWidgets:2`](#symbol-4b06f88948acfe37) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Klepne na widget s klíčem `u14_dvoji_zapis_ne`. |
| <a id="symbol-db3ae7dee8a3406c"></a>`SYMBOL-db3ae7dee8a3406c` · `349–355` | `main.@group:3.@testWidgets:3.@builder:1`, `builder` | [případ `main.@group:3.@testWidgets:3`](#symbol-4a914a0e7f3960de) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Vrátí `Scaffold` s tlačítkem `TextButton` „smazat?“. |
| <a id="symbol-ac2da2431b2ba0f8"></a>`SYMBOL-ac2da2431b2ba0f8` · `351–352` | `main.@group:3.@testWidgets:3.@builder:1.@onPressed:1`, `onPressed` uvnitř `builder` s logikou | [případ `main.@group:3.@testWidgets:3`](#symbol-4a914a0e7f3960de) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Počká na `potvrditSmazaniDavky(ctx)` a výsledek přidá do seznamu `vysledky`. Lexikálně leží v callbacku `builder`; vlastníkem je nejbližší případ. |
| <a id="symbol-048c46e6180e6c45"></a>`SYMBOL-048c46e6180e6c45` · `377` | `main.@group:3.@testWidgets:4.@otevri:1`, argument `akce` volání `otevri` | [případ `main.@group:3.@testWidgets:4`](#symbol-76ea1b6b802b1317) · `u14_e4_dvoji_zapis_davky_2026_10_18_test.dart` | Klepne přes `tapAt` na bod (5, 5) v logických pixelech. |
| <a id="symbol-726baadd981e69b9"></a>`SYMBOL-726baadd981e69b9` · `178–181` | `main.@group:2.@testWidgets:1.@builder:1`, `builder` s logikou | [případ `main.@group:2.@testWidgets:1`](#symbol-00a09bc9d6d2df5b) · `sken_a_db_nabidka_davky_2026_09_23_test.dart` | Uloží předaný `BuildContext` do proměnné `ctx` případu a vrátí `SizedBox.shrink()`. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a komentáře jako „dnes spadne“, „dnes by padlo“, „natrvalo“, „nemůže se rozejít“ nebo „nikdy mlčet“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Statické případy čtou text zdrojových souborů aplikace a hledají v něm řetězce nebo regulární výrazy; nedokládají chování za běhu. Testy nepočítají dávku ani IOB: hlídají, které záznamy dávek zůstanou, co se zobrazí a zda se dávková karta nabídne.

Přiřazení všech 95 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty a proměnné modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají. Dvě registrace `addTearDown` s odkazem na metodu nemají closure, a proto ani vlastní identitu.

Četba neobsahovala běh Flutter testů, import aplikace do nástroje, zařízení, databázi mimo test ani HTTP. Produkční implementace, překlady (ARB) a zdrojové soubory aplikace, které statické případy čtou jako text, se zde nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
