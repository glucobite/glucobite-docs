# GlucoBite

GlucoBite je systém pro vedení a propojení záznamů o glykémii, inzulinu, jídle a údajích z nositelných zařízení. Mobilní aplikace pro Android ukazuje přehled dne, deník, odhad aktivního inzulinu (IOB), návrh dávky k jídlu, statistiky a doplňková upozornění. Vlastní server data ukládá, synchronizuje a zpracovává. Dohledové centrum hlídá jeho provoz a hodinky Garmin zobrazují vybrané údaje.

**Pro koho je:** pro lidi, kteří si chtějí vést tyto záznamy v jedné aplikaci nad **vlastním serverem**, a pro správce, kteří takový server provozují. Server si instalujete a spravujete sami.

> [!WARNING]
> **GlucoBite je aplikace ve vývoji. Sestavujete si ji a používáte na vlastní odpovědnost.**
>
> - Systém není klinicky ověřený. Výpočty jako IOB nebo návrh dávky jsou odhady z vašich záznamů a nastavení, nikoli měření.
> - Návrh dávky je výpočet podle vašich nastavení; o dávce rozhodujete vy podle plánu od lékaře. Přijetí návrhu zaznamená jen vaše rozhodnutí; skutečné podání inzulinu se zapisuje zvlášť.
> - GlucoBite nenahrazuje hlavní alarmy aplikace vašeho senzoru. Chybějící upozornění neznamená, že je vše v pořádku.
> - Hodinky ani dohledové centrum nepotvrzují, že telefon právě vyhodnotil glykémii nebo zazvonil.

## Součásti

| Část | Co dělá | Technologie |
|---|---|---|
| **Server (backend)** | Uživatelské účty, synchronizace, ukládání dat, společné výpočty, integrace a reporty | Python, FastAPI, PostgreSQL, Docker Compose |
| **Dohledové centrum** | Samostatná webová aplikace pro správce: stav serveru, toky dat, verze součástí, chyby | Python, FastAPI, vlastní kontejner |
| **Mobilní aplikace** | Přehled, deník, zápis událostí, místní výpočty a upozornění, čtení inzulinových per a vybraných zdrojů glykémie | Flutter, Android |
| **Hodinky Garmin** | Widget GlucoBite odesílá data z hodinek a zobrazuje glykémii a IOB; ciferník GlucoBite Face přebírá údaje z widgetu | Connect IQ (Monkey C) |
| **Informační web** | Představuje projekt, návody a odběr novinek: [www.glucobite.app](https://www.glucobite.app) | Astro, samostatný repozitář |

Podporovanou platformou mobilní aplikace je **Android**. Složky dalších platforem ve Flutter projektu neznamenají podporu iOS, Windows, macOS ani Linuxu.

**Aktuální verze:** Sestava 1.0.0, první veřejná verze, vydaná 8. 12. 2026: mobilní aplikace 1.52.0+72, server 1.56.11, dohledové centrum 1.18.11, widget 1.31.0, ciferník 0.3.0. Zdrojový kód tohoto vydání je ve vydáních [glucobite/glucobite `sestava-1.0.0`](https://github.com/glucobite/glucobite/releases/tag/sestava-1.0.0) a [glucobite/glucobite-garmin `sestava-1.0.0`](https://github.com/glucobite/glucobite-garmin/releases/tag/sestava-1.0.0); vydání nemají přílohy, aplikaci i hodinky si sestavujete sami. Co Sestava umí, shrnuje [CHANGELOG.md](CHANGELOG.md). Podrobný popis a návody jsou na webu [www.glucobite.app](https://www.glucobite.app).

## Instalace

Instalujte v tomto pořadí: **server → mobilní aplikace (APK) → hodinky**. Každý další krok potřebuje adresu a účet z předchozího.

Než začnete, přečtěte si [předpoklady a hranice vlastní instalace](docs/instalace/README.md). Úplná čistá instalační zkouška všech součástí na nové sestavě zatím není doložená. Každý návod uvádí, co bylo vyzkoušeno a co ne.

### 1. Server

1. [Připravit a poprvé spustit vlastní server](docs/instalace/prvni-server.md)
2. [Konfigurace backendu](docs/instalace/konfigurace-backendu.md) – všechna nastavení serveru
3. Volitelně dohledové centrum: [příprava dohledu](docs/instalace/prvni-dohled.md) a [jeho konfigurace](docs/instalace/konfigurace-dohledu.md)

Potřebujete Linuxový server s Dockerem, vlastní doménu s TLS certifikátem a vlastní hesla a klíče. Ukázkové hodnoty nejsou hotová konfigurace. Datované zkoušky na menším hardwaru popisují stránky [Raspberry Pi](docs/instalace/raspberry-pi-a-usb-zalohy.md) a [Synology NAS](docs/instalace/synology-nas-zkouska.md).

### 2. Mobilní aplikace (APK)

[Sestavit a nainstalovat Android aplikaci](docs/instalace/android.md). APK si sestavujete sami a podepisujete vlastním klíčem. Při prvním spuštění zadáte adresu svého serveru; můžete ji načíst i z QR kódu od správce serveru.

### 3. Hodinky Garmin

1. [Sestavit a nahrát widget](docs/instalace/garmin-widget.md) a [spárovat ho s účtem](docs/uzivatel/garmin-parovani.md)
2. Volitelně [ciferník GlucoBite Face](docs/instalace/garmin-cifernik.md); funguje jen spolu s nainstalovaným a spárovaným widgetem

Widget a ciferník se nahrávají ručně do hodinek. Nejsou v obchodě Connect IQ Store a mobilní APK je neobsahuje.

## Dokumentace

Dokumentace je česky ve složce [`docs/`](docs/README.md). Vede od přehledu k detailu:

| Část | Pro koho a o čem |
|---|---|
| [Seznámení](docs/zacatek/prehled.md) a [slovník](docs/zacatek/slovnik.md) | Co GlucoBite umí, jak do sebe části zapadají a co znamenají pojmy |
| [Uživatelská příručka](docs/uzivatel/README.md) | Telefon, deník, jídla, upozornění, senzory, report, hodinky a darování dat |
| [Instalace](docs/instalace/README.md) | Vlastní server, dohled, APK a hodinky |
| [Provoz](docs/provoz/README.md) | Aktualizace, zálohy, obnova, zdraví serveru a výpadky |
| [Dohledové centrum](docs/dohled/README.md) | Obrazovky a význam stavů pro správce |
| [Medicína a matematika](docs/medicina/README.md) | Jak aplikace počítá IOB, návrh dávky, statistiky a další výstupy |
| [Architektura](docs/technika/architektura.md) | Přehled součástí, [průchody systémem](docs/technika/pruchody.md) a [bezpečnost](docs/technika/bezpecnost.md) |
| [Technická příručka](docs/technika/README.md) | Podrobný popis zdrojů, dat a jednotlivých částí systému |
| [API](docs/api/README.md) | Rozhraní serveru pro klienty |
| [Reference implementace](docs/reference/README.md) | Popis jednotlivých funkcí a metod kódu |
| [Vývoj a ověřování](docs/vyvoj/README.md) | Kde najít implementaci, jak posoudit dopad změny a jak se dokumentace udržuje |
| [Verze](docs/zmeny/vydani.md) | Vydané a nainstalované verze součástí |

Toto je repozitář dokumentace. Zdrojový kód je veřejně ve dvou repozitářích: [glucobite/glucobite](https://github.com/glucobite/glucobite) (mobilní aplikace, server, dohledové centrum a instalace serveru) a [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) (widget a ciferník pro hodinky Garmin). Technická příručka, API a reference popisují kód z těchto repozitářů. Odkazy na interní pracovní podklady, které v repozitáři nejsou, jsou v textu ponechané jen jako prostý text.

Diagramy jsou zapsané v Markdownu ve formátu Mermaid a GitHub je vykresluje přímo na stránce.

Známé problémy a omezení najdete v [ZNAME-PROBLEMY.md](ZNAME-PROBLEMY.md).

## Licence

Kód a dokumentace mají oddělené licence:

- **Text této dokumentace a její obrázky:** [Creative Commons Uveďte původ-Zachovejte licenci 4.0 Mezinárodní (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.cs), Copyright © 2026 GlucoBite contributors (autoři projektu GlucoBite), stejně jako návody a snímky v repozitáři kódu. Upravenou dokumentaci, kterou sdílíte dál, musíte poskytnout pod stejnou licencí. Podrobnosti a doporučený způsob uvedení autora jsou v souboru [LICENSE-DOCS.md](LICENSE-DOCS.md).
- **Zdrojový kód:** kód mobilní aplikace, serveru a dohledového centra v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) je pod licencí GNU AGPL-3.0-or-later, widget a ciferník pro hodinky Garmin v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) pod licencí GNU GPL-3.0-or-later. Plné znění je v souboru `LICENSE` příslušného repozitáře. Na kód se licence dokumentace nevztahuje.
- **Návody, snímky a popisy API v repozitářích kódu:** návody a snímky jsou pod licencí CC BY-SA 4.0, popisy API (`backend/contracts/`) pod CC0 1.0. Platí pro ně soubor [`LICENSE-PLAN.md`](https://github.com/glucobite/glucobite/blob/main/LICENSE-PLAN.md) repozitáře kódu, ne licence této dokumentace.

Název a logo GlucoBite žádná z těchto licencí nezahrnuje.

Data a díla třetích stran citovaná v dokumentaci si ponechávají své vlastní licence.

## Přispívání a bezpečnost

Do tohoto repozitáře dokumentace se pull requesty ani hlášení (issues) nepřijímají. Chybu v dokumentaci pošlete e-mailem na [lukas@glucobite.app](mailto:lukas@glucobite.app).

Do kódu se přispívá v repozitáři kódu podle jeho [CONTRIBUTING.md](https://github.com/glucobite/glucobite/blob/main/CONTRIBUTING.md): pull request z vlastního forku proti větvi `main` s podpisem DCO (`git commit -s`). Otázky patří do Discussions, potvrzené chyby kódu do Issues repozitáře kódu.

- Jak nahlásit chybu v dokumentaci a jak přispět do kódu: [CONTRIBUTING.md](CONTRIBUTING.md)
- Jak soukromě nahlásit zranitelnost: [SECURITY.md](SECURITY.md)

## Kontakt

Projekt GlucoBite vedou jeho autoři (GlucoBite contributors).

E-mail: [lukas@glucobite.app](mailto:lukas@glucobite.app)
