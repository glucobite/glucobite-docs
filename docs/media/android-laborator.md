# Ilustrace laboratorní NFC obrazovky Androidu

[Vývojový návod](../vyvoj/laboratorni-nfc.md) · [Technické souvislosti](../technika/libre-laboratorni-nfc.md)

Oba scénáře jsou připravené podle aktuálního kódu z 24. října 2026. Snímek, zařízení ani skutečný telefonní průchod zatím nejsou k dispozici. Připravený scénář se nepočítá jako ilustrace nebo vykonaný uživatelský test.

<a id="media-android-lab-guards"></a>
## MEDIA-ANDROID-LAB-GUARDS — vstup a ovládání

**Účel:** ukázat vývojovou NFC část a vysvětlit dostupnost pouze v debug režimu. Vazba: `UI-ANDROID-DEBUG-NFC-TOOLS`, [vstup do návodu](../vyvoj/laboratorni-nfc.md#vstup).

**Budoucí příprava:** oddělené prostředí bez skutečného účtu a senzorových údajů; zaznamenat skutečný commit/build, Android verzi, model, jazyk, téma a velikost písma. Ověřit také odmítnutí `/debug` mimo `kDebugMode`. Tato dokumentace nezakládá potvrzení, že uvedené prostředí již existuje nebo že byl takový pokus proveden.

**Očekávaný obsah:** skutečná NFC tlačítka `Kotlin`, `Diag`, `0x22` a `0x20`, dostatek okolí pro orientaci. Bez přiložení reálného senzoru a bez spuštění aktivních příkazů jen kvůli snímku.

**Popisek:** „Laboratorní NFC volby dostupné v debug sestavení. Jednotlivá tlačítka spouštějí odlišné aktivní protokolové pokusy.“

**Alternativní text:** „NFC část vývojové obrazovky s volbami Kotlin, Diag, 0x22 a 0x20.“

**Stav:** `scenario_ready_not_captured`. Soubor: žádný. Zařízení a OS: nezaznamenané. Kontrola soukromí čeká na skutečný soubor; musí zahrnout i sousední pole, systémové lišty a metadata.

<a id="media-android-lab-output"></a>
## MEDIA-ANDROID-LAB-OUTPUT — výsledek a hranice výkladu

**Účel:** ukázat podmíněnou kartu `NFC Scan Result`, rozdíl výzvy a dokončeného logu a omezení označení CURRENT. Vazba: `UI-ANDROID-DEBUG-NFC-RESULT`, [čtení výsledku](../vyvoj/laboratorni-nfc.md#vysledek).

**Budoucí příprava:** čistě syntetický výsledek vložený do odděleného testovacího prostředí, nikoli čtení účtu, senzorového logu nebo fyzického zařízení vlastníka. Příklad musí zřetelně uvést, že nejde o klinické měření. Pro úspěšnou a chybovou větev lze připravit více snímků téhož scénáře; není to několik automaticky splněných položek.

**Očekávaný obsah:** karta je skrytá pro prázdný text a viditelná pro výzvu či výsledek; nadpis a monospaced obsah odpovídají kódu. Chybový příklad může zobrazit syntetický `FATAL`; číselný příklad musí uvést skutečný relativní věk. Tato karta neobsahuje vlastní Copy tlačítko.

**Popisek:** „Diagnostický text se vrací i při neúspěchu komunikace. CURRENT v laboratorní větvi není nezávislé potvrzení čerstvosti ani klinické správnosti.“

**Alternativní text:** „Karta NFC Scan Result se syntetickým logem, vyznačeným stavem operace a relativním stářím ukázkového vzorku.“

**Stav:** `scenario_ready_not_captured`. Soubor: žádný. Skutečný build, model, OS, jazyk, téma a písmo se doplní při pořízení. Kontrola soukromí musí vyloučit skutečné UID, MAC, PIN, receiver ID, zdravotní údaje i metadata, která by je mohla obsahovat.
