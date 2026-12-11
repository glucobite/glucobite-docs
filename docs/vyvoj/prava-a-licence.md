# Práva, licence a třetí strany

[Rozcestník](../README.md) · [Vývoj](README.md) · [Údržba dokumentace](udrzba-dokumentace.md) · [Bibliografie](../medicina/zdroje.md)

Tato stránka shrnuje, z čeho se dokumentace skládá, pod jakými licencemi je a co ještě chybí u výstupu místního náhledu. Nejde o právní posouzení. Dokumentace je veřejná: na web GlucoBite se přebírá z publikačního exportu dokumentace. Místní náhled dokumentace je jen pracovní kontrolní pomůcka a sám nic nezveřejňuje. Licence dokumentace i oddělené licence zdrojového kódu GlucoBite jsou uvedeny níže.

## Licence dokumentace

Text dokumentace, vlastní diagramy, obrázky a vlastní soubory náhledu (stránky, styly, skript náhledu, rejstřík vyhledávání a šablona) jsou pod licencí **Creative Commons Uveďte původ-Zachovejte licenci 4.0 Mezinárodní (CC BY-SA 4.0)**, stejně jako návody a snímky v repozitáři kódu. Viz [shrnutí licence](https://creativecommons.org/licenses/by-sa/4.0/deed.cs) a [úplný právní text](https://creativecommons.org/licenses/by-sa/4.0/legalcode). Copyright © 2026 GlucoBite contributors (autoři projektu GlucoBite). Při sdílení nebo úpravě uveďte autora, název, licenci a změny, například: „GlucoBite – dokumentace“, autoři projektu GlucoBite, CC BY-SA 4.0, upraveno. Upravenou dokumentaci, kterou sdílíte dál, musíte poskytnout pod stejnou licencí. Licence textu platí i pro krátké úryvky kódu, signatury a ukázky požadavků, které jsou součástí stránek.

Zdrojový kód GlucoBite má vlastní licence, oddělené od licence dokumentace. Kód mobilní aplikace, serveru a dohledového centra je ve veřejném repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) pod licencí **GNU AGPL-3.0-or-later**, widget a ciferník pro hodinky Garmin v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) pod licencí **GNU GPL-3.0-or-later**; plné znění je v souboru `LICENSE` příslušného repozitáře. Návody a snímky v repozitáři kódu jsou pod licencí CC BY-SA 4.0 a popisy API (`backend/contracts/`) pod CC0 1.0 podle souboru `LICENSE-PLAN.md` repozitáře kódu. Název a logo GlucoBite žádná z těchto licencí nezahrnuje. CC BY-SA 4.0 se nevztahuje ani na knihovny, data a názvy třetích stran popsané níže; ty se řídí vlastními podmínkami.

## Obrázky a diagramy

| Obsah | Původ |
|---|---|
| [Snímek místního náhledu dokumentace](../media/nahled-dokumentace.png) | Vlastní snímek webového náhledu dokumentace; nejde o snímek aplikace v telefonu. |
| [Report na úzkém displeji](../media/report-mobil-presah.png) | Vlastní snímek původního rendereru reportu se syntetickými daty. |
| Diagramy v kapitolách | Vlastní textový zápis; v náhledu je vykresluje knihovna Mermaid. |

Dokumentace neobsahuje převzaté obrázky ani loga jiných firem.

## Použité knihovny náhledu

Statický náhled používá při sestavení Astro a převodník Markdownu satteri (obojí licence MIT); jejich kód se do výstupu nekopíruje. Diagramy načítá přes `mermaid.esm.min.mjs` z balíku Mermaid 12.1.0. Jeho hlavní licence MIT je přiložená u knihovny. Přibalené části obsahují také dílčí upozornění pro Lodash, části Cytoscape a DOMPurify; hlavní licence Mermaid je nenahrazuje. Fyzický výstup obsahuje 281 souborů balíku Mermaid 12.1.0: 105 modulů, které vstup náhledu načítá (19 hned, ostatní až podle typu diagramu), hlavní licenční soubor a dalších 175 souborů jiných sestavení téže knihovny, které náhled nenačítá. Mezi načítanými moduly je i ELK (`elkjs`) ve verzi 0.9.3; verzi dokládá cesta sestavení zapsaná v přibaleném neminifikovaném souboru. Náhled ho načte jen pro diagram s rozvržením ELK a žádná stránka dokumentace takový diagram dnes nemá. Očekávaná licence ELK je Eclipse Public License 2.0 (EPL-2.0); její text ani upozornění ELK ale v přibalených souborech nejsou, takže ji místní podklady nedokládají. Mermaid do sebe vkládá i další knihovny, hlavně d3 (ISC, starší části BSD-3-Clause), Chevrotain (Apache-2.0) a řadu knihoven pod MIT; ani jejich licenční texty v přibalených souborech nejsou. Mapa licencí po souborech je připravená jako podklad; licence většiny vložených knihoven v ní ale zatím nejsou místně doložené. Publikační export dokumentace knihovnu Mermaid ani jiné soubory třetích stran neobsahuje; diagramy v něm zůstávají textovým zápisem Mermaid a GitHub je vykresluje sám. Kdyby se měl zveřejnit i výstup místního náhledu, bylo by k němu potřeba přiložit licenční texty a upozornění vložených knihoven, zejména EPL-2.0 pro ELK.

## Data a zdroje třetích stran

Odborné zdroje jsou uvedeny bibliografickým údajem a vlastním shrnutím v [bibliografii](../medicina/zdroje.md); dokumentace z nich nepřebírá delší doslovné pasáže.

Výběr potravin z Bundeslebensmittelschlüssel (BLS) 4.0 Max Rubner-Institutu je k dispozici pod licencí CC BY 4.0; atribuce a popis změn jsou v kapitole [Katalog BLS](../technika/bls-katalog.md). Výzkumné datové sady popsané v kapitole [Externí výzkumná data](externi-vyzkumna-data.md) se do dokumentace nepřebírají; jejich podmínky určuje původní vydavatel. Údaje o výrobcích z Open Food Facts dokumentace také nepřebírá; podmínky jejich použití zde nejsou posouzeny.

## Názvy produktů a služeb

Dokumentace uvádí názvy produktů a služeb jiných firem (například Dexcom, FreeStyle Libre a LibreLinkUp, Garmin a Connect IQ, Oura, Health Connect, Open Food Facts, NovoPen) pouze k popisu toho, s čím GlucoBite spolupracuje. Tyto názvy mohou být ochrannými známkami svých vlastníků. Uvedení názvu v dokumentaci samo neznamená spolupráci s jeho vlastníkem ani jeho schválení.
