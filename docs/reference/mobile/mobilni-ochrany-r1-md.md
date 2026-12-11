# Mobilní R‑1 a MD‑2 až MD‑6 — změněné symboly

[Navazující reference Libre 2 Plus BLE](libre2plus-ble-fragmenty-a-lab.md) vysvětluje zbývající laboratorní členy a callbacky. Dřívější čtyři zde popsané metody si ponechávají vlastní datovanou přejímku.

Zdrojové piny, plná pole významů a přesné operace jsou vedeny v interní evidenci dokumentace. Níže jsou jen skutečně změněné nebo v centrálním registru dosud chybějící jednotky. Nezměněné callbacky a celé přijaté moduly MD‑1/V4/B‑3 se znovu nepřičítají.

<a id="r-1--id-41"></a>

## R‑1 — ID 41

<a id="symbol-bdebf5f03bed5650"></a>
### `BackgroundCgmService._checkCgmSourceDisconnected`

**ID:** `SYMBOL-bdebf5f03bed5650` · **Umístění:** `background_cgm_service.dart:5846–5954`

Čte čtyři poruchové značky, uložený čas oznámení a nový začátek živosti. Příznaky rozdělí na okamžité a časovaný „žádný živý zdroj“, udržuje souvislost zdravého období, volá `id41Krok`, případně `_showNotification` nebo `cancel(41)`. Po úspěšném návratu show wrapperu uloží cooldown. Před cancel maže obě preference; chyba pluginu se loguje a další zdravý cyklus cancel neopakuje. Neověřuje skutečné doručení ani stav hardwaru.

<a id="symbol-2575a8d3a589b339"></a>
### `BackgroundCgmService.id41Krok`

**ID:** `SYMBOL-2575a8d3a589b339` · **Umístění:** `background_cgm_service.dart:5984–6006`

Čistý stavový helper. `jinyPriznak` platí hned; samotný `bezZivehoZdrojeOdMs` až po deseti minutách včetně rovnosti. Bez příznaku vrátí zrušit jen při existujícím oznámení a alespoň desetiminutové živosti. Zobrazení dále respektuje 12h cooldown. Vrací pouze enum; nic neukládá a plugin nevolá.

<a id="symbol-88f600f1ec612604"></a>
### `Id41Krok`

**ID:** `SYMBOL-88f600f1ec612604` · **Umístění:** `background_cgm_service.dart:6665–6674`

Enum `nic / zobrazit / zrusit`. Je výsledkem rozhodnutí pro ID 41, nikoli potvrzením provedené nebo doručené notifikace.

<a id="symbol-f6016662f9a2bda9"></a>
### `DashboardBloc._detectCgmSourceWarning`

**ID:** `SYMBOL-f6016662f9a2bda9` · **Umístění:** `dashboard_bloc.dart:488–684`

Při prázdném seznamu živých zdrojů zapisuje `cgmNoLiveSourceAt` pouze pokud dosud chybí; tím uchová první čas pro R‑1. Při živém zdroji klíč odstraní. Zbytek bohatého detektoru včetně MD‑1, tokenu, oprávnění a health stavu zůstává. Celý vnější catch vrací null; null není důkaz zdravého CGM.

<a id="symbol-05312519c4234d7e"></a>
### `AccountSwitchCleanup.smazOsobniNastaveni`

**ID:** `SYMBOL-05312519c4234d7e` · **Umístění:** `account_switch_cleanup.dart`

Stávající best-effort úklid osobních preferences nově zahrnuje `cgmId41ZiveOd`, aby nový účet nepřevzal rozběhnutou dobu zdravého stavu účtu předchozího. Jednotlivé klíče maže v existující fail-open smyčce; návrat metody proto není atomickým důkazem, že každý klíč skutečně zmizel.

## MD‑2 — identifikátory a MAC

<a id="symbol-96657399fb76a188"></a>
### `maskMac`

**ID:** `SYMBOL-96657399fb76a188` · **Umístění:** `log_redaction.dart:43–49`

Null/prázdno → `mac#—`; šest dvojic hex oddělených `:` nebo `-` → pět maskovaných bajtů a poslední uppercase; jiný tvar → `mac#?`. Volá jej jen konkrétní driver log. Ponechaný poslední bajt je spojitelný a helper není globální redaktor.

<a id="symbol-5ad0b78c58a85314"></a>
### `Libre2PlusBleDriver.connectDirect`

**ID:** `SYMBOL-5ad0b78c58a85314` · **Umístění:** `libre2plus_ble_driver.dart:138–209`

Předanou MAC používá pro BLE zařízení stejně jako dříve, ale diagnostický řádek ji předává `maskMac`. Připojení, fallback autoConnect, GATT a chyby se tím nemění; nejde o maskování hodnoty před platformním BLE API.

<a id="symbol-40e7455b20e287f2"></a>
### `Libre2PlusBleDriver._processFullPacket`

**ID:** `SYMBOL-40e7455b20e287f2` · **Umístění:** `libre2plus_ble_driver.dart:353–445`

Po sestavení a případné AES analýze čte `sensorUid`. Null nebo méně než osm bajtů zaloguje a ukončí Feistel část. Už nepoužívá literal UID vlastníka. Ani platné UID nedokládá správnost výzkumného dešifrování či glykémie.

<a id="symbol-8897adf981b8ef7e"></a>
### `Libre2PlusBleDriver.performAesHandshake`

**ID:** `SYMBOL-8897adf981b8ef7e` · **Umístění:** `libre2plus_ble_driver.dart:704–825`

Po kontrole délky UID uloží jeho kopii do `sensorUid` a pokračuje dosavadním AES handshake. Kratší vstup se odmítne před kopií. Kopie zůstává v instanci do přepsání či zániku; není redigovaná hodnota.

<a id="symbol-6c26a96954e3d164"></a>
### `Libre2PlusBleDriver.performA1Handshake`

**ID:** `SYMBOL-6c26a96954e3d164` · **Umístění:** `libre2plus_ble_driver.dart:867–1041`

Stejně ukládá kopii alespoň osmibajtového UID před původním A1 postupem. MD‑2 nemění kroky protokolu, timeouty ani jejich výzkumný status.

<a id="symbol-fe21e9d1a3286783"></a>
### `Libre3KeyDerivation.parseSensorUid`

**ID:** `SYMBOL-fe21e9d1a3286783` · **Umístění:** `libre3_key_derivation.dart:180–192`

Parser odstraní dvojtečky a whitespace, požaduje 16 hex znaků a vrací osm bajtů; chybu převádí na null. Algoritmus se nezměnil, jen source příklad už neobsahuje identifikátor vlastníka.

<a id="symbol-856c8a8c4da08582"></a>
### `_DebugPageState._uidZNfcSkenu`

**ID:** `SYMBOL-856c8a8c4da08582` · **Umístění:** `debug_page.dart:451–456`

Čte `_l2pGuideUid`, deleguje parseru a převádí výsledek na běžný seznam. Null znamená chybějící či nečitelný sken; nevyrábí náhradní UID.

<a id="symbol-97975cc567357c26"></a>
### `_DebugPageState._sendL2pAesHandshake`

**ID:** `SYMBOL-97975cc567357c26` · **Umístění:** `debug_page.dart:459–488`

Vyžaduje připojený driver a UID ze skenu. Bez UID přidá ladicí text a vrátí se; jinak volá AES handshake. UI stále může UID získané skenem držet a zobrazit.

<a id="symbol-6ed94edd5456c80c"></a>
### `_DebugPageState._sendL2pA1Handshake`

**ID:** `SYMBOL-6ed94edd5456c80c` · **Umístění:** `debug_page.dart:491–528`

Má stejnou UID bránu pro A1. Potom zachovává původní patchInfo fallback a volání driveru. Nejde o produkční CGM cestu.

## MD‑3 — přihlašovací log

<a id="symbol-845c4abd6dbd338e"></a>
### `kodChybyPrihlaseniProLog`

**ID:** `SYMBOL-845c4abd6dbd338e` · **Umístění:** `login_page.dart:142–160`

Z Map vybírá bezpečný strojový souhrn. List detailů → množina platných `type`; potom platný `code`; potom platný detail nebo `detail_text`; ostatní `-`. Nevypisuje input/msg, ale neprochází rekurzivně jiné položky a není redaktorem okolních exception polí.

<a id="symbol-f96ca4a84ace6019"></a>
### `_LoginPageState._submit`

**ID:** `SYMBOL-f96ca4a84ace6019` · **Umístění:** `login_page.dart:563–636`

V Dio catch loguje status a výsledek helperu místo celého response body. Ostatní logy typu, message, error a části stacku zůstávají. Uživatelský výběr chyby a stav formuláře se MD‑3 nemění.

## MD‑4 — zobrazení prahu

<a id="symbol-aabbd512c043c902"></a>
### `mistaPrahuNotifikace`

**ID:** `SYMBOL-aabbd512c043c902` · **Umístění:** `notifications_page.dart:1085–1086`

Přesný suffix `mmol/L/min` → 2, jiný → 1. Čistý formátovací helper, žádná validace či změna hodnoty.

<a id="symbol-1ac4394991e25ec9"></a>
### `_ThresholdSlider.build`

**ID:** `SYMBOL-1ac4394991e25ec9` · **Umístění:** `notifications_page.dart:1132–1170`

Minutový suffix dál zaokrouhluje na celé číslo; ostatní používá `mmolUi` a nový helper. Slider, clamp, divisions a callback zůstávají. Formát dvou míst nemění uložený double ani alarm.

## MD‑5 — pruh karantény

<a id="symbol-6c6f0927fcdede40"></a>
### `KarantenaPruh`

**ID:** `SYMBOL-6c6f0927fcdede40` · **Umístění:** `neodeslane_prenos_dialogy.dart:1375–1386`

Stateful pruh souhrnu a akcí karantény. Nově přijímá testovací loader; produkčně čte DB z argumentu nebo GetIt. Samotný typ nic nenačte bez svého state.

<a id="symbol-3f07b79520bce241"></a>
### `KarantenaPruh.new`

**ID:** `SYMBOL-3f07b79520bce241` · **Umístění:** `neodeslane_prenos_dialogy.dart:1376`

Volitelné `db` a test-only `nactiProTest`. Loader není produkční fallback a při jeho použití se neodvozuje klíč účtu.

<a id="symbol-28281218bb1b02ff"></a>
### `_KarantenaPruhState`

**ID:** `SYMBOL-28281218bb1b02ff` · **Umístění:** `neodeslane_prenos_dialogy.dart:1388–1546`

Drží souhrn, klíč účtu, příznak chyby, timer a dokončení čtení. Akce přenos/export/zahození jsou starší kontext; MD‑5 mění jen čekání a neznámý stav.

<a id="symbol-e703baf51e7ddab1"></a>
### `_KarantenaPruhState.initState`

**ID:** `SYMBOL-e703baf51e7ddab1` · **Umístění:** `neodeslane_prenos_dialogy.dart:1405–1415`

Při loaderu či DB založí třísekundový Timer a bez await spustí `_nacti`. Bez obou zdrojů timer nevznikne.

<a id="symbol-3fcfaec03ec65b3f"></a>
### Timer callback v `initState`

**ID:** `SYMBOL-3fcfaec03ec65b3f` · **Umístění:** `neodeslane_prenos_dialogy.dart:1408–1412`

Po limitu skončí bez změny při unmounted nebo dokončeném čtení; jinak loguje zdržení a nastaví `_chybaCteni=true`. Future neruší.

<a id="symbol-68a73067a87df49c"></a>
### `_KarantenaPruhState.dispose`

**ID:** `SYMBOL-68a73067a87df49c` · **Umístění:** `neodeslane_prenos_dialogy.dart:1418–1421`

Ruší timer a volá super. Neumí zrušit samotné DB Future.

<a id="symbol-4f181f85efb86583"></a>
### `_KarantenaPruhState._nacti`

**ID:** `SYMBOL-4f181f85efb86583` · **Umístění:** `neodeslane_prenos_dialogy.dart:1423–1447`

Bez loaderu i DB vrátí bez nastavení `_nacteno`. Jinak awaituje souhrn a případně účet, označí dokončení a zruší timer. Pozdní výsledek nahradí neznámo; výjimka nastaví neznámo. Po dispose už setState nevolá.

<a id="symbol-5e6083f2ce613617"></a>
### `_KarantenaPruhState.build`

**ID:** `SYMBOL-5e6083f2ce613617` · **Umístění:** `neodeslane_prenos_dialogy.dart:1479–1545`

Chyba/timeout má přednost a kreslí kartu nevíme. Jinak prázdný souhrn nic nekreslí; neprázdný ukáže počty a podmíněné akce. Skrytý pruh bez DB není potvrzení prázdna.

## MD‑6 — konflikt měření

<a id="symbol-43e8b4bcf52ed197"></a>
### `MealInsightCard._buildGlukometrKonflikt`

**ID:** `SYMBOL-43e8b4bcf52ed197` · **Umístění:** `meal_insight_card.dart:2655–2768`

Zachovává obě hodnoty a callbacky volby. Za IOB nově vkládá existující podmíněné widgety pro neznámou dávku pera a mladé dávky v karanténě. Widgety mohou být skryté; jejich přítomnost v tree sama nemění IOB, dávku ani zvolený zdroj.
