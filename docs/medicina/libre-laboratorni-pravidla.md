# Pravidla Android mostu a laboratorního raw NFC

[Medicínská a matematická příručka](README.md) · [Android](../technika/android-main-kanaly.md) · [Laboratorní cesta](../technika/libre-laboratorni-nfc.md) · [Definice](../reference/android/main-activity.md) · [Vykonané kontroly](../reference/android/main-kontroly.md)

Tyto karty popisují aktuální vlastní implementaci `MainActivity.kt`, zkontrolovanou 24. října 2026. Technické rozhodnutí kanálu, správnost výpočtu a klinická platnost jsou samostatné věci. Laboratorní gain, teplotní koeficienty, meze skin/ambient, faktor stáří a výběr CURRENT zde mají doloženou implementaci; nezávislé klinické odůvodnění ani validace proti výrobci tímto během doloženy nejsou.

Vykonalo se 43 syntetických kontrol devíti vybraných původních funkcí a 44 kontrol původních výpočetních a řídicích fragmentů v odděleném JVM prostředí. Jde o 87 případů, bez nového započítávání závislostí. Žádná karta z toho neodvozuje úspěšný nativní dialog, komunikaci s fyzickým senzorem nebo ověřenou zdravotní hodnotu. Přesné vstupy, očekávání, výsledky a meze mají [samostatnou referenci](../reference/android/main-kontroly.md).

## Přehled

| Karta | Rozhodnutí nebo výstup |
|---|---|
| [HC oprávnění](#calc-android-hc-permissions) | Co je udělené, neznámé, nedostupné nebo čekající. |
| [NFC životní cyklus](#calc-android-nfc-lifecycle) | Kdo vlastní reader a co znamená uvolnění. |
| [Transport](#calc-libre-lab-transport) | Pokus, opakování, reconnect a diagnostický log. |
| [Aktivace](#calc-libre-lab-activation) | Volba příkazu a minimální formát odpovědi. |
| [Vlastní auth](#calc-libre-lab-auth) | Čtyřbajtový tag z 16bitového mixu. |
| [BLE kryptografie](#calc-libre-lab-crypto) | Konstrukce klíče, CMAC a CTR. |
| [ADC](#calc-libre-lab-adc) | Vlastní raw převod a jednotky. |
| [Kvalita a pořadí](#calc-libre-lab-quality) | Skin/ambient, stabilita a CURRENT. |
| [Stáří](#calc-libre-lab-aging) | Vlastní násobný koeficient. |
| [Bajtový rámec](#calc-libre-lab-byte-frame) | Low32, endian, CRC a A5 padding. |

<a id="calc-android-hc-permissions"></a>
## CALC-ANDROID-HC-PERMISSIONS — oprávnění a nejistota

**Účel a implementace:** `hcReadPermissions`, handler `health.methodCall`, návrat `health.permissionResultDelivered` a `onDestroy`. Vstupem jsou metoda, verze SDK, dostupnost HC, existence launcheru, pending odpověď a skutečně vrácená množina oprávnění. Výstupem je seznam, konkrétní chyba nebo dostupnost služby.

Helper kontroluje šest READ skupin: Steps, SleepSession, HeartRate, RestingHeartRate, OxygenSaturation a TotalCaloriesBurned. Žádost navíc přidává ExerciseSession, tedy sedm skupin. Stavový dotaz tohoto handleru kontroluje pouze šest helper skupin a má vlastní podmínku SDK alespoň 34. Tato mez není obecnou medicínskou hranicí ani univerzálním minimem Health Connect.

Množina vrácená dialogem se předává bez převodu na „vše povoleno“. Příklad: udělené pouze kroky znamenají právě tuto skupinu; neznamenají automaticky povolený spánek a tep. Výjimka stavového dotazu je `HC_ERROR`, nedostupná služba `HC_UNAVAILABLE` a nižší SDK `HC_UNSUPPORTED_SDK`. Žádná z těchto odpovědí není prokázané odebrání všech oprávnění. `isAvailable` při výjimce vrací false a tuto nejistotu sama dále nerozlišuje.

**Souběh a chyby:** druhá žádost s pending dostane `HC_BUSY`, chybějící launcher `HC_NO_LAUNCHER`. Předání výsledku pending nejprve vymaže. Zánik aktivity se pokusí vrátit `HC_CANCELLED`; potlačená výjimka odpovědi není důkaz doručení.

**Zdroj a odůvodnění:** aktuální aplikační větve a technický [kontrakt PermissionController](https://developer.android.com/reference/androidx/health/connect/client/PermissionController). Klinická interpretace z tohoto technického zdroje neplyne. **Ověření:** individuální zdrojový přezkum; žádný nový vykonaný HC nebo Android případ.

**Navazující mobilní stránka:** [Nastavení Health Connectu](../technika/health-connect-nastaveni.md) má samostatně ověřených 19 definic. Převzatý granted/denied/unknown stav, seznam z cache, pokus o čtení a serverové přijetí jsou odlišné výsledky. Zpětná vazba rozhoduje v pořadí granted → unknown → systemWontAskAgain → dialogUnavailable → chybí. systemWontAskAgain je vlastní odvození z nepřidaného počtu granted a příznaků výsledku; není zde nově prokázané čtení USER_FIXED ani počtu odmítnutí. Dokončení otevření systémové obrazovky samo nedokládá návrat uživatele; stránka nemá vlastní resumed observer. Původní nativní pravidlo a jeho důkazy zůstávají zachované.

<a id="calc-android-nfc-lifecycle"></a>
## CALC-ANDROID-NFC-LIFECYCLE — odchyt, úklid a potvrzení

**Účel a implementace:** `onResume`, `onPause`, `enablePassiveNfcInterceptor`, `onDestroy`, `finishReaderMode` a související callbacky. Vstupem je stav aktivity, adaptér a dokončení konkrétního readeru. Výstupem je pokus o změnu reader mode, nikoli datová kvalita.

Pasivní callback používá příznaky NFC V a A, přeskočení NDEF a tiché platformní chování. Sám nečte data, nevolá transceive a v debug zapíše jen obecný marker. Převzetí tagu tím nepotvrzuje jeho model, identitu nebo platnost dat.

Laboratorní reader se po operaci vypíná a zkouší obnovit pasivní odchyt. `onPause` má vlastní pokus o disable s potlačenou Exception. `onDestroy` navíc ruší HC pending a čistí plugin pera. Běžné uvolnění pluginu a jeho cleanup mají [odlišné větve](pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Příklad:** návrat textového výsledku na UI může být naplánovaný před finally úklidem. Samotná odpověď tedy nedokládá, že je reader v tomto okamžiku již uvolněný. Návrat ze stránky zase není sám explicitním cancel příkazem těchto čtyř tlačítek.

**Zdroj a odůvodnění:** vlastní řízení životního cyklu; nejde o klinickou heuristiku. **Ověření:** zdrojové větve a vazby, bez vykonaného Android lifecycle, fyzického tagu nebo ověření závodů callbacků.

<a id="calc-libre-lab-transport"></a>
## CALC-LIBRE-LAB-TRANSPORT — pokusy a význam OK

**Účel a implementace:** `tryTransceive`, `transceiveWithRetry`, `runGen2SingleCmd`, lokální `readBlock` a callbacky předání logu. Vstupy jsou NFC technologie, bajty příkazu, počet pokusů a odpovědi; výstup je bytes/null, výjimka nebo seznam logových řádků.

`tryTransceive` provede jeden pokus. Při chybovém bitu 0 vrací null; TagLost a IOException zkoušejí close/connect pro další práci, ale tentýž příkaz se znovu neposílá. Prázdná odpověď může projít jeho lokálním OK. `transceiveWithRetry` má výchozí tři pokusy a po výjimkách čeká 50, 100 a 150 ms; poslední pauza proběhne i před konečným throw. Při retries=0 se neprovede přenos a vznikne obecná chyba. Tento helper sám neověřuje flag ani CRC.

Gen2 test po Inventory odešle všechny čtyři varianty pořadí A1, výrobce a subcommandu. První odpověď s nulovým prvním bajtem a délkou nad dva bajty je souhrnné firstOK; další varianty se přesto odešlou. `readBlock` má jinou podmínku: po odstranění A5 požaduje neprázdnou odpověď s flagem 0 a vrací zbytek.

**Příklady:** reconnect po TagLost není úspěšné zopakování téhož požadavku. Přijatý log s `FATAL` není protokolový úspěch. Redigovaná hlavička s délkou nesanitizuje následný výpis jednotlivých bajtů. Status platformního předání, obsah obálky a validita měření se neslučují.

**Zdroj a odůvodnění:** vlastní diagnostické a transportní větve, bez autoritativního klinického doporučení. **Ověření:** zdrojový přezkum; žádný nový vykonaný transport, reconnect nebo fyzické NFC.

<a id="calc-libre-lab-activation"></a>
## CALC-LIBRE-LAB-ACTIVATION — výběr A0/A8 a datový výsledek

**Účel a implementace:** `runLibre3Activation`, `handleLibre3Tag` a callbacky jeho odpovědi. Vstupy: tag, receiver ID, hodiny a raw odpovědi. Výstup: datová mapa s vnitřním success, případnou adresou/PIN, raw hex a logem, případně platformní chyba při nevhodném tagu.

Po prvním A1 se odstraní úvodní A5. Jen flag 0 a délka alespoň 25 dovolují přečíst stav na indexu 15. Pouze stav 1 volí A8, jinak zůstává A0; také chyba prvního kroku může pokračovat s A0. Příkaz používá epochové sekundy minus jedna, nízkých 32 bitů času i receiver ID a vlastní CRC popsané v [rámcové kartě](#calc-libre-lab-byte-frame).

Formát druhé odpovědi projde při flagu 0 a alespoň 17 bajtech po A5 strip. Získané údaje se nepovažují za ověřené jen kvůli jejich délce: vrácené CRC se zde nekontroluje a tato větev nevytváří CGM vzorek. Chyba může být uvnitř `result.success` mapy jako `success=false`; čtenář musí rozlišit doručení mapy a její obsah.

**Hraniční příklady:** 16 bajtů s nulovým flagem nestačí, 17 s nulovým flagem projde minimálním predikátem, nenulový flag neprojde. Samostatný `isActivationError` je ovšem nyní bez nalezeného volajícího; jeho kontrola není vykonáním celého handleru s inline podmínkou.

**Zdroj a odůvodnění:** vlastní protokolový experiment. Shoda s výrobcem ani vhodnost aktivace nejsou doložené. **Ověření:** pět syntetických případů původního pomocného predikátu v sadě 43; sekvence NFC a příslušná Android odpověď jsou pouze přezkoumané podle kódu.

<a id="calc-libre-lab-auth"></a>
## CALC-LIBRE-LAB-AUTH — vlastní čtyřbajtový tag

**Účel a implementace:** objekt `Libre2Auth` a funkce `u16`, `prepareVariables`, `op`, `processCrypto`, `usefulFunction`. Vstupem je UID, subcommand a secret; výstupem jsou čtyři bajty pro vlastní laboratorní příkaz. UID musí umožnit čtení indexů 0 až 5; zde není samostatný délkový guard.

`u16(high,low)` maskuje signed bajty na 0 až 255 a spojí high/low. Při key slovech k0 až k3 sestaví příprava stav:

```text
s1 = (u16(uid5, uid4) + sub + secret) & 0xffff
s2 = (u16(uid3, uid2) + k2) & 0xffff
s3 = (u16(uid1, uid0) + 2 * sub) & 0xffff
s4 = (0x241a xor k3) & 0xffff
```

`op` posune nízkých 16 bitů o dvě doprava, podle původního bitu 0 přidá XOR k1 a podle bitu 1 XOR k0. `processCrypto` rozvine řetěz r0 až r7, spojí odpovídající první a druhou čtveřici pomocí XOR a vrací obrácené pořadí slov. Přesné kroky každé funkce jsou v [referenci](../reference/android/main-activity.md). `usefulFunction` pak vezme první dvě slova výsledku, XOR s 0x4163 a 0x4344 a vydá jejich low/high bajty. Vnitřní helper nevynucuje omezení subcommandu; konkrétní diagnostika používá 1A a 1E.

**Zdroj a původ:** komentář a odpovídající přečtené funkce [DiaBLE](https://github.com/gui-dos/DiaBLE/blob/main/DiaBLE/Libre2.swift). Upstream byl čten v aktuální větvi, bez získaného přesného commitu. To je technická stopa, nikoli úplný licenční audit nebo schválení výrobcem. **Ověření:** individuální zdrojový výklad, bez nového vykonání tohoto auth mixu nebo ověření fyzickým senzorem.

<a id="calc-libre-lab-crypto"></a>
## CALC-LIBRE-LAB-CRYPTO — root, CMAC a CTR

**Účel a implementace:** `bleDeriveRootKey`, `bleDeriveSessionKey`, `bleDecryptF002` a jejich kanál. Vstupy jsou bajtová pole, optional patchInfo a čítač; výstupem jsou raw bytes nebo chyba handleru. Není zde potvrzení senzorového protokolu ani klinické kvality.

| Výpočet | Přesné rozložení |
|---|---|
| Root A key | První nejvýše dva bajty secret do pevných pozic, první nejvýše osm bajtů UID do dalšího pevného slotu, zbytek šestnáctibajtového klíče nulový. |
| Root A data | UID oříznuté/padded na osm bajtů, tato osmice dvakrát. AES/ECB/NoPadding. |
| Root B key | Při patchInfo délky alespoň šest: prvních šest patch bajtů, nejvýše prvních šest UID do pevného slotu, poslední čtyři bajty nulové. |
| Root B data | Obrátit celé UID, teprve potom vzít prvních osm a doplnit nulami; tuto osmici dvakrát. AES/ECB/NoPadding. |
| Volba root | A se počítá vždy. Je-li dostupná větev B, vrací se B, jinak A. |
| Session | AES-CMAC s rootKey nad přesným zřetězením phoneNonce + sensorNonce; vlastní délkový guard nonce chybí. |
| F002 | AES-CTR: IV je nonce nejvýše osm bajtů, low 16 counter v big-endian, šest nul. Žádný vlastní MAC test zprávy. |

**Syntetické příklady:** UID `0001020304050607`, secret `0102` a chybějící patch dávají root A `1f20b1a673c464496f5712650f4dd322`. Patch `0a0b0c0d0e0f` se stejným UID dává B `82bcf09ac3c393b7817196ac7b92ec31`. Pětibajtový patch stále volí A. Delší UID se u B obrací před ořezem, takže není ekvivalentní oříznutí původního UID před obrácením. Čítače 0 a 65536 mají stejné low 16; to je implementované rozložení IV, nikoli doporučení k bezpečné správě nonce.

**Zdroj a odůvodnění:** vlastní konstrukce klíčových vstupů; [NIST CMAC příklady](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_CMAC.pdf), strany 1–2, potvrzují pouze použité příklady primitiva. **Ověření:** šest root, čtyři CTR a dva CMAC případy v sadě 43; nezávislá očekávání byla připravena přes Python cryptography. Provider BC 1.78.1 byl výslovně připraven ve fixture. Android registrace provideru, kanál a senzorové vyjednání zůstávají nevykonané.

<a id="calc-libre-lab-adc"></a>
## CALC-LIBRE-LAB-ADC — vlastní raw převod

**Účel a implementace:** lokální `u16le`, datová třída `GR` a callbacky dekódování trend/history v `runLibre3Diagnostic`. Vstupy: šestibajtový slot, gain, čas senzoru a vlastní aging faktor. Výstupy: raw a upravené mg/dL, mmol/l, teplota, status, relativní minuty a příznak skin.

Slot ukládá tempRaw, ADC a status jako tři little-endian u16. Vlastní rovnice je:

```text
tempC = tempRaw / 10.0
mgdlRaw = ADC * gain / 8000.0
mgdlFinal = mgdlRaw * (1 + 0.02 * (35.0 - tempC)) * agingFactor
mmol = mgdlFinal / 18.0
isSkin = tempC > 32.0
```

Teplota je v °C, výstupy mají kódem deklarované jednotky mg/dL a mmol/l. Konstanta `MGDL_NA_MMOL = 18.0` převádí uvedené číselné jednotky v této implementaci; validitu celého převodu raw ADC tím nepotvrzuje. Gain má výchozí 920, může jej nahradit metadata block 3 offset 4. Chybějící čas je 0. Datový kontejner sám rozsah ani status nevaliduje.

**Nezávislý syntetický výpočet:** tempRaw=350, ADC=1600, gain=920 a faktor=1 dávají 35 °C, raw 184 mg/dL, final 184 mg/dL a přibližně 10,22222222 mmol/l. Při 34 °C a faktoru 1,005 vychází 188,6184 mg/dL a přibližně 10,4788 mmol/l. Při přesně 32 °C je isSkin=false, při 32,1 °C true. Jde o aritmetiku této vlastní rovnice, nikoli skutečně změřené hodnoty.

**Chyby a hranice:** chybějící bloky mohou nechat nulové buffery; prázdný výsledek tím není automaticky číselná nula glykémie. Příliš krátký trend buffer může způsobit bounds chybu. Historický callback naopak pro krátký slot vrací null a následný `filterNotNull` jej odstraní.

**Zdroj a odůvodnění:** vlastní aplikační koeficienty. Nezávislé klinické zdůvodnění 8000, 920, 0,02, referenční teploty 35 °C a jejich kombinace nebylo doloženo. **Ověření:** původní literal fragmenty, nezávislá Decimal aritmetika se 40 číslicemi a syntetické buffery v sadě 44; bez hardwarové, výrobní nebo klinické validace.

<a id="calc-libre-lab-quality"></a>
## CALC-LIBRE-LAB-QUALITY — filtry, pořadí a CURRENT

**Účel a implementace:** výběr trend ring, decodeHistory, skin/ambient filtry, výběr teplot a souhrn v `runLibre3Diagnostic`. Výstupem je laboratorní výpis vybraných hodnot a informativní stabilita. Nejde o klinicky validovanou klasifikaci kvality senzoru.

| Pravidlo | Implementovaná podmínka |
|---|---|
| Trend pořadí | `trendLatest=(sensorTime-1)%16`; pro i=0..15 index `(trendLatest-i+16)%16`. |
| Historie | `histLatest=((sensorTime-1)/15)%32`; pro i=0..31 index `(histLatest-i+32)%32`. Relativní věk i×15 minut. |
| Skin | Teplota striktně nad 32 °C a mmol včetně mezí 1 a 30. |
| Ambient | Není skin a teplota včetně mezí 15 a 32 °C. |
| Status | Je uložen a vypisován; sám nevyřazuje skin hodnotu. |
| Stabilita | Alespoň tři skin vzorky; nejvýše prvních pět teplot; max−min striktně pod 3 °C. |
| CURRENT | První skin vzorek po uvedených filtrech; bez vlastní meze maximálního stáří. |

Při času 0 je trendLatest=-1, ale přičtení 16 ve výběru dává indexy 15 až 0. Historie má díky Kotlin dělení `-1/15=0` indexy 0,31,…,1. Není to chyba záporného indexu. Čas 0 nicméně sám neblokuje další výpočty a vede na aging 1,10. Nedostupná metadata tedy nesmí být v popisu proměněna na jistě platná metadata.

**Hraniční příklady:** 1 a 30 mmol/l projdou, hodnoty těsně mimo interval ne. Přesně 32 °C není skin a může být ambient. Teploty se spreadem přesně 3 °C jsou unstable; menší spread při dostatečném počtu je stable. Šestá teplota už výsledek stability nemění. Stabilita zpětně nevyřazuje dříve vybraná čísla.

Samostatný syntetický vstup s novějšími ne-skin sloty a až posledním přijatelným skin slotem dává CURRENT starý 15 minut. Ani dobrá teplotní stabilita proto nepotvrzuje, že byl vybrán čerstvý vzorek. Souhrnný průměr a rozsah se počítají pouze z již přijatého seznamu; neodstraňují tyto meze vstupní klasifikace.

**Zdroj a odůvodnění:** vlastní prahová a pořadová pravidla. Klinické odůvodnění 32 °C, intervalu 1–30 mmol/l, 3 °C, počtu tří/pěti vzorků a způsobu CURRENT není zde doloženo. **Ověření:** původní řídicí a výpočetní fragmenty v sadě 44, včetně jedné indexové vlastnosti přes 65 536 u16 časů; nikoli miliony samostatných aplikačních případů nebo klinická akceptace.

<a id="calc-libre-lab-aging"></a>
## CALC-LIBRE-LAB-AGING — vlastní násobek stáří

**Účel a implementace:** lokální `agingFactor` v `runLibre3Diagnostic`. Vstupem jsou relativní minuty senzoru, dny se počítají dělením 1440,0. Výstup násobí teplotně upravenou hodnotu.

| Dny podle kódu | Faktor |
|---|---|
| méně než 1 | 1,10 |
| od 1 do méně než 2 | 1,07 |
| od 2 do méně než 3 | 1,05 |
| od 3 do méně než 4 | 1,03 |
| od 4 do méně než 5 | 1,02 |
| od 5 do méně než 7 | 1,01 |
| od 7 do méně než 10 | 1,005 |
| alespoň 10 | 1,00 |

Přesný kraj patří následující větvi: 1439 minut dává 1,10, 1440 minut 1,07; 10079 minut 1,01, 10080 minut 1,005; 14400 minut 1,00. Záporný čas se neodmítá a projde první větví. Také fallback 0 při chybějícím času znamená 1,10.

**Zdroj a odůvodnění:** vlastní heuristika. Klinické oprávnění těchto násobků, přenositelnost mezi senzory nebo odůvodnění změn právě v těchto dnech nebyly doloženy. **Ověření:** 16 explicitních hraničních vstupů původní funkce v sadě 43. Shoda čísel potvrzuje implementaci tabulky, nikoli její léčebnou vhodnost.

<a id="calc-libre-lab-byte-frame"></a>
## CALC-LIBRE-LAB-BYTE-FRAME — rámec, CRC a padding

**Účel a implementace:** `buildActivationCmd`, `crc16Abbott`, jeho bitový callback, alternativní `crc16Lsb`, `stripLeadingA5` a hex formátování. Vstupy jsou bajty, command, výrobce, timestamp a receiver ID. Výstupem je příkazový rámec nebo upravené bajtové pole/text.

Rámec má hlavičku `02, command, manufacturer`, potom čtyři little-endian bajty low32 času, čtyři little-endian bajty low32 receiver ID a dva bajty CRC low/high. CRC pokrývá pouze osmibajtový payload. Init je 0xffff, polynom 0x1021, vstupní bajty se vkládají do horních osmi bitů, kroky jsou MSB first a výsledek se maskuje na 16 bitů; finální XOR se nepřidává.

**Příklady:** nad ASCII `123456789` dává původní `crc16Abbott` 10673 (0x29b1), nad prázdným payloadem 65535. Alternativní `crc16Lsb` mění pořadí vstupních bitů a pro tentýž text dává 35318; nemá nalezeného současného volajícího a nesmí nahradit aktivní CRC příkazu. Syntetický low32 příklad příkazu je `02a00788776655998877666191`; vstupy a očekávání jsou v [kontrolní referenci](../reference/android/main-kontroly.md).

`stripLeadingA5` odstraní všechny A5 pouze na začátku. Samé A5 tedy vytvoří prázdné pole; vnitřní A5 zůstanou. Hex formátování neanonymizuje vstup. Existence příkazového CRC nedokládá kontrolu CRC přijaté aktivační odpovědi, kterou aktuální handler neprovádí.

**Zdroj a odůvodnění:** konkrétní vlastní byte layout a algoritmus z aktuálního kódu. Jde o technickou integritu příkazu, ne klinický důkaz. **Ověření:** dva příkazové příklady, šest CRC příkladů a dva strip případy v sadě 43. Nezávislý CRC oracle používá `binascii.crc_hqx`; LSB varianta před ním obrací vstupní bity. Žádné fyzické odeslání rámce se neuskutečnilo.
