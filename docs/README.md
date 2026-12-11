# GlucoBite — dokumentace

GlucoBite propojuje glykémii, záznamy inzulinu, jídla a údaje z nositelných zařízení. Aplikace pro Android poskytuje přehled, deník, výpočty a doplňková upozornění. Server ukládá a zpracovává data, dohledové centrum sleduje provoz a Garmin widget přenáší a zobrazuje vybrané údaje.

**Stav:** vznikající dokumentace V 1 ke zdrojovému snímku popsanému v [evidenci vydání](zmeny/vydani.md). Kontrola kódu, spuštěná výpočetní kontrola, průchod na telefonu a odborné schválení jsou samostatné věci. GlucoBite se zde neoznačuje za klinicky ověřený systém. Sestava 1.0.0 vyšla 8. 12. 2026; zdrojový kód je v repozitářích glucobite/glucobite a glucobite/glucobite-garmin. Vydání Sestavy a otevření repozitářů veřejnosti jsou dvě samostatné události. Ani jedno samo neznamená dokončenou dokumentaci V 1 ani odborné schválení.

## Vyberte si cestu

| Potřebuji | Začněte zde |
|---|---|
| Pochopit, co systém umí a co potřebuji | [Seznámení](zacatek/prehled.md) a [slovník](zacatek/slovnik.md) |
| Používat telefon, deník a integrace | [Uživatelská příručka](uzivatel/README.md) |
| Porozumět návrhu dávky | [Jídlo a návrh](uzivatel/jidlo-a-navrh.md), [IOB](medicina/iob.md), [kalkulačka](medicina/davka.md) |
| Provozovat vlastní sestavu | [Instalace](instalace/README.md) a [provoz](provoz/README.md) |
| Zorientovat se ve zdrojích a datech | [Technická příručka](technika/README.md), [průchody systémem](technika/pruchody.md) |
| Připojit klienta nebo změnit rozhraní | [API](api/README.md) |
| Kontrolovat provoz a stav přenosů | [Dohledové centrum](dohled/README.md) |
| Přezkoumat čísla, pravidla a zdroje | [Medicínská a matematická příručka](medicina/README.md) |
| Dohledat konkrétní metodu | [Reference implementace](reference/README.md) |
| Zorientovat se na informačním webu a v odběru novinek | [Samostatný web](uzivatel/informacni-web.md) |
| Zjistit, co se připravuje pro veřejné vydání | [Stav přípravy](zmeny/priprava-verejneho-vydani.md) |
| Zjistit, co v aktuálních verzích nefunguje, jak má, a jak to obejít | [Známé problémy](zmeny/zname-problemy.md) |
| Přispět nebo udržovat dokumentaci | [Vývoj a ověřování](vyvoj/README.md) |

## Jak číst výstupy

**Měření** pochází ze senzoru nebo ručního zápisu. **Odhad** vzniká výpočtem. **Návrh** je nabídka, kterou lze posoudit a přijmout; jeho přijetí neprokazuje podání inzulinu. **Nula** je vypočtená či zadaná hodnota. **Chybějící údaj** znamená, že výsledek není k dispozici. Známé výjimky: upozornění po jídle může chybějící měření ukázat jako „CGM 0,0“ ([V13](zmeny/zname-problemy.md#upozornění-po-jídle-může-vycházet-ze-starého-měření-nebo-z-jiného-senzoru)) a náhled exportu může u období bez dat ukázat GMI „0,0 %“ ([V14](zmeny/zname-problemy.md#odhad-gmi-se-může-ukázat-i-bez-dostatku-měření)). U každé hodnoty sledujte jednotku, zdroj a čas.

GlucoBite nenahrazuje hlavní alarmy aplikace senzoru. Widget a dohled nejsou vzdáleným potvrzením, že telefon právě vyhodnotil glykémii nebo zazvoní. Konkrétní závislosti vysvětlují [upozornění](uzivatel/upozorneni.md) a [matice výpadků](provoz/vypadky.md).

Vlastník obsahu: správce dokumentace GlucoBite. Licence: text, obrázky a vlastní soubory náhledu jsou pod [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.cs), Copyright © 2026 GlucoBite contributors (autoři projektu GlucoBite); zdrojový kód má oddělené licence: mobilní aplikace, server a dohledové centrum v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) GNU AGPL-3.0-or-later, widget a ciferník v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) GNU GPL-3.0-or-later. Podrobnosti jsou na stránce [Práva a licence](vyvoj/prava-a-licence.md). Jazyk: čeština. Dokumentované vydání: [Sestava 1.0.0](zmeny/vydani.md#sestava-1-0-0), vydaná 8. 12. 2026. Podrobné zdrojové otisky, historie a výsledky kontrol se vedou odděleně v interní pracovní evidenci; nepatří do publikačního výběru.

[Garmin widget](uzivatel/garmin-widget.md) a [GlucoBite Face](uzivatel/garmin-cifernik.md) mají samostatné návody: přenos, zobrazení, stáří a dosažitelné nastavení se čtou odděleně od doloženého sestavení a instalace.

- Podrobná implementace Androidu: [kanály a lifecycle](technika/android-main-kanaly.md), [laboratorní NFC](technika/libre-laboratorni-nfc.md), [funkční reference](reference/android/main-activity.md).

## Profil a shrnutí průvodce

[Úplný průchod profilu a Shrnutí](uzivatel/profil-a-shrnuti-v-pruvodci.md) má [technický popis](technika/pruvodce-profil-a-shrnuti.md), individuální reference a [osm přesných obrazových scénářů](media/pruvodce-profil-shrnuti.md). Rozlišuje rozhodnutí, uložení a dokončení. Snímky zatím nebyly pořízené.

[Pacientský profil, pohlaví a těhotenství](uzivatel/profil-pohlavi-a-tehotenstvi.md) popisuje nepovinné demografické volby, uložení a souvislost s darováním.

## Darování a výzkumný příjem

Začněte [mapou darování a výzkumného příjmu](technika/darovani-dat-mapa.md), která propojuje dárce, telefon, backend, samostatnou schránku a výzkumného příjemce. Dárce má [úplný průvodce](uzivatel/darovani-dat.md) a [výklad stavu a dokumentů](uzivatel/darovani-stav-a-dokumenty.md). Správce naváže [přípravou balíčků](provoz/darovani-dat-exporter.md) a [provozem schránky](provoz/prijimaci-schranka.md). Jednotlivé fáze mají odlišné podmínky a ověření.

Pokud chcete odvolat dříve darovaná data, použijte před smazáním účtu [příslušný postup](uzivatel/smazani-uctu-a-darovani.md); smazání účtu samo nepotvrzuje odstranění dříve předaných kopií.
