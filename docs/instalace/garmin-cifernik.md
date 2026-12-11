# Sestavení a instalace GlucoBite Face

[Uživatelská příručka](../uzivatel/garmin-cifernik.md) · [Technický kontrakt](../technika/garmin-cifernik.md) · [Funkce skriptu a konfigurace](../reference/garmin/sestaveni-face.md) · [Verze a doklady](../zmeny/vydani.md)

Zdroj ciferníku je `garmin-cifernik/GlucoBiteFace`, sestavení řídí `garmin-cifernik/build-cifernik.ps1`. Poslední doloženě sestavená watchface je **0.3.0** (17. 11. 2026 ve 21:54, sedm modelů výchozí sady, vlastní ID aplikace); od 18. 11. 2026 ráno je podle `CHANGELOG-CIFERNIK.md` na hodinkách majitele (vívoactive 6), předtím tam byla **0.2.1**. Skript ciferníku nepřekládá ani nepáruje widget. Projektová textová evidence uvádí widget **1.30.1** dne 25. října ve **20:33** a Face **0.2.1** ve **20:34**, vždy **7/7 modelů** včetně `vivoactive6`. Majitel 26. října hlásí nahrání obou na nové vívoactive 6. Dvě fotky dokládají přechod a obsah widgetu; samostatná fotografie Face a průchod všech modelů chybějí. Commitovaný zdroj 0.3.0 s 69 modely projekt 17. 11. 2026 sestavil pro sedm modelů výchozí sady; majitel ho 18. 11. 2026 nahrál na vívoactive 6, ostatní modely tím ověřené nejsou. Dříve ho zkušebně přeložila projektová matice z 27. 10. 2026 (zkušební klíč, simulátor) a projektová zkouška ve virtuálním počítači pro jediný model `fenix9pro43mm`. [Společná matice vydání](../zmeny/vydani.md) odděluje tyto důkazy. Žádné nové PRG, klíče, SDK nebo zařízení se při dokumentování nečetly ani nespouštěly.

## Předpoklady a podpis

Potřebujete oprávněnou pracovní kopii konkrétní revize, PowerShell, Java a Garmin Connect IQ SDK, odpovídající changelog a původní podpisový klíč widgetu. Soukromé GB DATA je viditelné podle podpisu: Face musí používat stejnou podpisovou identitu jako skutečně instalovaný widget. Nový náhodný klíč tuto shodu nezajistí. Skript ve výchozím stavu odkazuje na původní místo klíče widgetu, nepřipravuje jeho kopii a nový klíč nevyrábí. Parametr `-Klic` zvolí jiný soubor klíče; musí to být tentýž klíč, kterým je podepsaný widget.

Tabulka níže je výchozí sada skriptu: bez `-Model` a bez `-Vse` přeloží právě těchto sedm modelů. Manifest ciferníku 0.2.1 vyjmenovával právě je. Commitovaný manifest 0.3.0 (HEAD `bee0ab97b`) vyjmenovává v `<iq:products>` stejných 69 modelů jako manifest widgetu 1.31.0. `-Model` přijme kterýkoli z nich a `-Vse` přeloží všechny; obojí zároveň skript zastaví. Seznam s ID pro build vede projektová matice `docs/MATICE-HODINEK-GARMIN.md` (stav 27. 10. 2026; modely v ní prošly jen překladem a simulátorem SDK 9.2.0). Doložená sestavení 0.2.1 i 0.3.0 pokrývají jen sedm modelů tabulky. Manifest má minApiLevel 5.0.0, ComplicationSubscriber a SensorHistory. Seznam cílů sestavení není fyzická zkouška všech zařízení.

| Produktové ID | Cíl sestavení |
|---|---|
| `venusq2` | Venu Sq 2 |
| `fenix843mm` | fēnix 8 43 mm |
| `fenix847mm` | fēnix 8 47 mm |
| `fenix8solar47mm` | fēnix 8 Solar 47 mm |
| `fenix8solar51mm` | fēnix 8 Solar 51 mm |
| `fenix8pro47mm` | fēnix 8 Pro 47 mm |
| `vivoactive6` | vívoactive 6 |

## Průchod skriptu

1. Ověří syntaktickou trojici verze manifestu a přítomnost nadpisu `# [x.y.z]` této verze v changelogu. Není zde obdobná samostatná brána odmítající nové sestavení již nasazené stejné verze.
2. Požaduje existující klíč widgetu a kontroluje, zda se jeho SHA neshoduje s označenými uniklými zálohami. To není ověření identity skutečně instalované aplikace nebo úplná kontrola původu klíče.
3. Preferuje Java z Android Studia; jinak spoléhá na PATH. Z nalezených `monkeyc.bat` v SDK adresáři vybere lexikograficky první po sestupném seřazení cest, nikoli doložené sémantické maximum verze SDK.
4. Pro vybrané modely vytvoří `bin`, smaže starý cílový PRG a volá překladač s modelem, jungle a stejným klíčem widgetu. V `finally` vrátí pracovní adresář a odstraní JAVA_TOOL_OPTIONS z procesu; původní hodnotu neobnovuje.
5. Uloží do evidence verzi, poměr úspěšných modelů, velikosti, 12 hexprefixy SHA a trvání. Zápis evidence opakuje nejvýše pětkrát, jeho konečný neúspěch pouze ohlásí varováním. Doklad sestavení se nesmí zaměnit za doklad nahrání na hodinky.

Příkazy pro vlastní oprávněné sestavení, spouštěné ze složky `garmin-cifernik`:

```powershell
.\build-cifernik.ps1
.\build-cifernik.ps1 -Model venusq2
.\build-cifernik.ps1 -Model vivoactive6
.\build-cifernik.ps1 -Vse
```

Současný skript posuzuje úspěch jednotlivého překladače **existencí výstupního souboru**. Nevyhodnocuje přímo LASTEXITCODE, neověřuje hlavičku PRG a nezapisuje otisk celého zdrojového projektu. Zelený řádek je proto důkaz podle těchto konkrétních podmínek skriptu, ne obecné ověření platného nativního běhu. Při kontrole převzetí oddělte skutečný výstup překladače, verzi, otisk souboru a následné ověření zařízení. Tento dokument popisuje skript a jeho meze; nehlásí novou čistou instalaci SDK. Veřejný skript `scripts/sestav-hodinky.ps1` překládá ciferník společně s widgetem stejným vlastním klíčem; jeho projektovou zkoušku z 13. 11. 2026 ve virtuálním počítači a její meze popisuje [postup widgetu](garmin-widget.md) a funkce skriptu [jeho reference](../reference/garmin/sestav-hodinky.md).

## Nahrání a ověření výsledku

Pro cílový model použijte jeho soubor `bin/GlucoBiteFace-<produkt>.prg`. Projektový postup předpokládá připojení hodinek kabelem, vložení správného PRG do `GARMIN/APPS/` a následný výběr ciferníku **GlucoBite Face** na hodinkách. Podrobnosti připojení konkrétního zařízení musí odpovídat jeho aktuálnímu režimu. Skript tento krok neprovádí a návod nebyl nově vyzkoušen pro každý model.

Po výběru rozlište základní tři věci: ciferník se vykreslil, našel GB DATA a dostal rámec se známým časem měření. Ověřte stavový text, stáří, změnu při další odpovědi widgetu a položky systémového menu ciferníku. Samostatně se posuzuje chování po odpojení telefonu, zobrazení starých dat a úsporný režim. Majitelovo dosavadní hlášení bez fotografie nepokrývá všechny tyto průchody.

Graf/delta závisejí na serveru s doplňky, poslední bolus navíc vyžaduje backend alespoň 1.45.0 a widget alespoň 1.30.0. Aktuální verzi a doklady backendu uvádí [společná matice vydání](../zmeny/vydani.md); samotný Face tyto údaje nevytváří. Na vívoactive 6 používejte widget s deklarovaným cílem tohoto modelu, tedy alespoň 1.30.1. Doklad služby nenahrazuje kontrolu doručení na konkrétní hodinky. Explicitní vypnutí grafových doplňků a načtení env_file popisuje [konfigurace backendu](konfigurace-backendu.md#cfg-be-garmin-cifernik-data); bolus tomuto přepínači nepodléhá. Face nevyžaduje nové přihlášení nebo vlastní párovací kód.
