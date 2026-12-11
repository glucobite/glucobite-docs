# Reference Garmin: současné deklarace widgetu

[Komplikace a kontrakt](../../technika/garmin-complications-g1.md) · [Samostatná konfigurace Face](sestaveni-face.md) · [Reference](../README.md)

Tři aktuální jednotky widgetu: manifest, deklarace komplikací a řetězce. Karta manifestu popisuje zdroj 1.31.0; vydanou verzi 1.30.1 zařazuje odstavec pod ní. Jde o čtení zdroje, nikoli SDK nebo zařízení. Osm jednotek odstraněných sond bylo výslovně vyřazeno a archivováno; kotvy níže slouží jen starším odkazům. Konfiguraci současného Face pokrývá samostatná reference.

<a id="symbol-233e2cfe8720dfcf"></a>
## `logical-unit`

**ID:** `SYMBOL-233e2cfe8720dfcf` · **Zdroj:** `garmin-widget/GlucoBiteWidget/manifest.xml:1` · **Stav:** současný zdroj, bez nového runtime ověření

```xml
Own xml configuration unit
```

Vymezuje identitu, platformní požadavky, podporované modely a oprávnění běžného widgetu.

**Vstupy, výsledek, účinky a meze:** Manifest formátu 3 má typ widget, vstup GlucoBiteWidgetApp, verzi 1.31.0 a minApiLevel 5.0.0. `<iq:products>` vyjmenovává 69 modelů, stejný seznam a pořadí jako manifest ciferníku 0.3.0. Oprávnění zůstávají Background, Communications, SensorHistory, Fit, UserProfile a ComplicationPublisher; jazyky jsou ces/eng. Manifest vymezuje cíl překladu; neprokazuje nahrání nebo běh na každém modelu. `build-widget.ps1` ověřuje shodu verze s `WIDGET_VERSION` a seznam modelů čte z `<iq:products>` bez komentářů: bez parametrů přeloží výchozí sadu sedmi modelů (`$PrvniModel` a `$ZbyleModely`: fenix847mm, venusq2, fenix843mm, fenix8solar47mm, fenix8solar51mm, fenix8pro47mm a vivoactive6), která musí být podmnožinou manifestu; `-Model` přijme kterýkoli model manifestu, `-Vse` přeloží všechny a oba přepínače zároveň skript zastaví. Veřejný `scripts/sestav-hodinky.ps1` přijme jen model, který je v manifestu widgetu i ciferníku a je stažený v SDK Manageru. Soukromý podpisový klíč se v dokumentaci nečte.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../vyvoj/garmin-cifernik-experiment.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

**Aktuální změna manifestu:** Proti 1.30.1 se změnily application.version (1.30.1 → 1.31.0), seznam produktů (sedm → 69), komentáře a od commitu `ebe35caee` (17. 11. 2026) i ID aplikace: manifest nese veřejné zástupné ID `00000000-0000-4000-8000-000000000001`. Skutečné ID doplní `build-widget.ps1` z klíče `GB_GARMIN_WIDGET_ID` v `glucobite.config.json` do vygenerovaného `manifest.vlastni.xml` mimo Git. Se zástupným ID skript nepřekládá: chybějící klíč doplní nově vytvořeným UUID a klíč rovný zástupnému ID build zastaví. Typ, API minimum, oprávnění a jazyky jsou po odstranění komentářů shodné s 1.30.1. Předchozí 1.30.1 proti 1.30.0 změnila verzi a přidala vivoactive6. Tato konfigurace není doklad podpisu, instalace nebo fyzické zkoušky.

**Časové zařazení:** Widget **1.31.0** projekt sestavil **17. 11. 2026 ve 21:52** pro sedm modelů výchozí sady s vlastním ID aplikace (`EVIDENCE-BUILDU-WIDGET.md`); podle `CHANGELOG-WIDGET.md` ho majitel 18. 11. 2026 ráno nahrál na své hodinky vívoactive 6 (spolu s ciferníkem 0.3.0); předtím tam byl widget **1.30.1**. Dříve zdroj zkušebně přeložila projektová matice (27. 10. 2026, překlad a simulátor) a zkouška ve virtuálním počítači 13. 11. 2026 pro `fenix9pro43mm`. Předchozí vydaná 1.30.1 se sedmi modely byla u majitele od 26. 10. 2026 (vívoactive 6). Významový záznam této karty popisuje manifest 1.31.0 na HEAD `828e9871a`.

<a id="symbol-ff4ef49bd0ab05d2"></a>
## `logical-unit`

**ID:** `SYMBOL-ff4ef49bd0ab05d2` · **Zdroj:** `garmin-widget/GlucoBiteWidget/resources/complications/complications.xml:1` · **Stav:** současný zdroj, bez nového runtime ověření

```xml
Own xml configuration unit
```

Deklaruje dvě stabilní komplikace widgetu pro odlišné příjemce.

**Vstupy, výsledek, účinky a meze:** ID 0 je public GB IOB přes řetězce ComplIobLong/Short a obsahuje faceIt. ID 1 je private GB DATA přes ComplDataLong/Short a bez faceIt; obě používají deklarovanou ikonu. ID se musí shodovat s modulem GlucoBiteComplication. Soukromá viditelnost je SDK omezení na stejný vývojářský klíč, nikoli ověřený přenos nebo audit celé instalace. Poznámka o odmítnutí faceIt pro private je projektový záznam překladu, nikoli zde spuštěný překladač.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../vyvoj/garmin-cifernik-experiment.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-03e6835dbbb51b16"></a>
## `logical-unit`

**ID:** `SYMBOL-03e6835dbbb51b16` · **Zdroj:** `garmin-widget/GlucoBiteWidget/resources/strings/strings.xml:1` · **Stav:** současný zdroj, bez nového runtime ověření

```xml
Own xml configuration unit
```

Sdílí pojmenované textové zdroje hlavního widgetu a jeho komplikací.

**Vstupy, výsledek, účinky a meze:** Soubor obsahuje 5 pojmenovaných řetězců. Pro dvě komplikace vymezuje ComplIobLong/Short a nové ComplDataLong/Short; hodnoty GB IOB a GB DATA jsou rozhraním pro hledání příjemcem, nikoli jen vzhledovou změnou. Textové zdroje nevypočítávají glykémii, IOB ani čerstvost a jejich existence není doklad dostupného překladu či konkrétního jazyka na zařízení.

**Návaznosti:** [Vlastnictví, datový tok a meze modulu](../../vyvoj/garmin-cifernik-experiment.md). Vnitřní delegování a frameworkové vstupy jsou uvedeny v textu karty; seznam přímých volání sám nevystihuje sdílené úložiště ani životní cyklus.

<a id="symbol-6fda1bcf85fdff97"></a>
<a id="symbol-3dc26fdf03049921"></a>
<a id="symbol-353691ca6ce90148"></a>
<a id="symbol-c1906e4cc81e4b09"></a>
<a id="symbol-3e1f6e2ec190da0e"></a>
<a id="symbol-41d8c4ad5e412e4f"></a>
<a id="symbol-6518785bc1e66982"></a>
<a id="symbol-3e7a41a41f36c897"></a>
