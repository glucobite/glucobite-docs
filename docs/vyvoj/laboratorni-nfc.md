# Vývojová obrazovka laboratorního NFC

[Vývoj](README.md) · [Technické vysvětlení](../technika/libre-laboratorni-nfc.md) · [Android kanály](../technika/android-main-kanaly.md) · [Výpočty a meze](../medicina/libre-laboratorni-pravidla.md) · [Scénáře ilustrací](../media/android-laborator.md)

Tento návod pomáhá číst skutečné ovládání a výsledky vývojové NFC části. Popisky, navigace a reakce jsou ověřené podle aktuálního kódu z 24. října 2026. Průchod obrazovkou na telefonu nebyl proveden; návod proto nedokládá funkční přiložení nebo aktivaci konkrétního senzoru. Nejde o postup běžného získávání klinicky ověřené glykémie.

<a id="vstup"></a>
## Jak se k obrazovce dostat

1. Použijte oddělené vývojové prostředí s debug sestavením. Zdrojový router i klepání na patičku nastavení kontrolují `kDebugMode`; v release a profile režimu tato cesta není dostupná.
2. V nastavení sedmkrát klepněte na patičku s verzí. Od čtvrtého klepnutí může kód zobrazovat zbývající počet. Následuje cesta `/debug`.
3. V debug obrazovce vyhledejte NFC část s tlačítky `Kotlin`, `Diag`, `0x22` a `0x20`. Ve stejném okolí jsou také jiné NFC volby; jejich přítomnost neznamená totožnou implementaci.

Před jakýmkoli fyzickým experimentem je potřeba samostatný testovací protokol a vhodné testovací zařízení. Tlačítka níže odesílají aktivní příkazy; `Diag` obsahuje i unlock a pokus o enable streaming. Dokumentační běh tato tlačítka nepoužil a nezměnil žádný senzor ani nastavení aplikace.

<a id="ovladani"></a>
## Co jednotlivé volby spouštějí

| Popisek | Před zahájením / kontrola vstupu | Implementovaný výsledek |
|---|---|---|
| `Kotlin` | Ruční AccountId se ořízne a převádí na celé číslo. Neplatný vstup zobrazí `Invalid AccountId` a skončí před voláním driveru. Bez override se použije uložené nebo vytvořené ID. | Výzva k přiložení, poté aktivační log. Vnitřní úspěch může zobrazit BLE MAC a blePIN a uložit je do nastavení. |
| `Diag` | Zobrazí `NFC Diagnostic`, výzvu k přiložení a `Gen2 protocol test...`. | Log diagnostiky včetně vlastního raw výpočtu, pokud se příslušné větve dokončí. Text může obsahovat `FATAL`. |
| `0x22` | Zobrazí `Gen2 readAttribute` a ukázku `SEND: 02 A1 07 22`. | Nativní helper zkouší čtyři varianty příkazu, nikoli pouze tuto úvodní ukázku. |
| `0x20` | Zobrazí `Gen2 readChallenge` a ukázku `SEND: 02 A1 07 20`. | Stejný variantový mechanismus pro challenge; první úspěch další varianty nezastaví. |

Úvodní text se zapisuje do společného `_nfcScanResult`. Po dokončení operace jej výsledek nahradí; nejde o nezávislý panel pro každý pokus. Konkrétní výpis vzniká až po návratu driveru a kontrole, že je stránka stále připojená. Samotné čekání ve výzvě nedokládá připojení správného tagu ani dokončení komunikace.

<a id="vysledek"></a>
## Jak číst výsledek

Karta s nadpisem `NFC Scan Result` se zobrazuje pouze při neprázdném výsledkovém textu. Obsah je monospaced text. V této kartě není samostatné tlačítko Copy; jeho existenci proto nelze odvozovat z toho, že jde o diagnostiku.

U aktivace hledejte vnitřní `success` a případný `Error`, ne pouze skutečnost, že platformní volání vrátilo odpověď. `result.success` může nést mapu s `success=false`. U diagnostického logu úspěšné předání řetězců nevylučuje `FATAL`, neznámý stav nebo absenci přijatelných skin vzorků.

Raw výstup může obsahovat identifikátory a přístupová metadata včetně BLE adresy a PIN. Nadpis s textem o redigování nezaručuje odstranění následujících bajtů. Pro budoucí ilustrace a sdílené příklady připravte čistě syntetické podklady a zkontrolujte celý viditelný obsah i metadata souboru.

Číslo označené CURRENT je v této laboratorní větvi první filtrovaný skin vzorek. Samostatná kontrola maximálního stáří zde není; doložený syntetický případ vybral vzorek starý 15 minut. Shoda implementovaného vzorce nebo teplotního filtru nepotvrzuje správnost měření. Podrobnosti a přesné hranice mají [pravidlové karty](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

<a id="konec"></a>
## Návrat a další krok

Ze stránky se vraťte běžnou navigací Zpět. Samotný návrat není ve zde uvedených čtyřech tlačítkách samostatný příkaz cancel ani potvrzení, že proběhl celý nativní úklid. Aktivita má vlastní `onPause`, `onDestroy` a obnovu pasivního NFC; jejich chování s čekající operací je třeba převzít samostatným telefonním scénářem.

Pro rozbor konkrétní větve použijte [technickou kapitolu](../technika/libre-laboratorni-nfc.md), potom příslušnou definici v [referenci](../reference/android/main-activity.md). Ke skutečně vykonaným kontrolám slouží [přehled 87 případů](../reference/android/main-kontroly.md). Ilustrace mají zatím [dva připravené scénáře](../media/android-laborator.md); žádný se nevydává za pořízený snímek.
