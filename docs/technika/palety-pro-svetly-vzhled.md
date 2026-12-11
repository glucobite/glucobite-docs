# Světlé varianty akcentu a výběr podle jasu

[Jednotlivé zdrojové smlouvy](../reference/mobile/palety-pro-svetly-vzhled.md) · [Dřívější výklad vzhledu](vzhled-aplikace.md)

Doplněk k 5. 11. 2026 rozlišuje data palety od volby, kterou provede volající. `AccentPreset` nyní drží dvě palety. `paletteFor(Brightness brightness)` vrátí pro `Brightness.light` pole `lightPalette`, v opačné větvi pole `palette`. Metoda sama nezjišťuje systémový režim, nečte uložené preference a nic nevykresluje.

## Co se změnilo ve zdrojovém modelu

Existující `AccentPalette` získala pět pevných členů `copperLight`, `lavenderLight`, `blueLight`, `tealLight` a `roseLight`. Jde o hodnoty `static const AccentPalette`, nikoli o pět nových funkcí. Enum `AccentPreset` předává každé ze svých pěti variant kromě `String id` a `AccentPalette palette` také `AccentPalette lightPalette`. Konstruktor má tři povinné poziční this-parametry.

| Varianta | Základní paleta | Světlá paleta |
|---|---|---|
| `copper` | `AccentPalette.copper` | `AccentPalette.copperLight` |
| `lavender` | `AccentPalette.lavender` | `AccentPalette.lavenderLight` |
| `blue` | `AccentPalette.blue` | `AccentPalette.blueLight` |
| `teal` | `AccentPalette.teal` | `AccentPalette.tealLight` |
| `rose` | `AccentPalette.rose` | `AccentPalette.roseLight` |

## Přesná UI data světlých palet

Každá buňka níže je argument `Color(...)` z nové konstantní deklarace. Tabulka popisuje zdrojová ARGB data; sama neprokazuje kontrast nebo vhodnost barev pro zdravotní stav.

| Paleta | accent | accentStrong | accentPress | accentTint | accentTint2 | onAccent |
|---|---|---|---|---|---|---|
| `copperLight` | `0xFF96501A` | `0xFFA85E24` | `0xFF7E4214` | `0x1F96501A` | `0x3396501A` | `0xFFFFFFFF` |
| `lavenderLight` | `0xFF6A4BC0` | `0xFF7757CC` | `0xFF583AA8` | `0x1F6A4BC0` | `0x336A4BC0` | `0xFFFFFFFF` |
| `blueLight` | `0xFF3354BD` | `0xFF3F60C9` | `0xFF2945A3` | `0x1F3354BD` | `0x333354BD` | `0xFFFFFFFF` |
| `tealLight` | `0xFF0C6F6B` | `0xFF107B77` | `0xFF085D5A` | `0x1F0C6F6B` | `0x330C6F6B` | `0xFFFFFFFF` |
| `roseLight` | `0xFFAA3A73` | `0xFFB6467F` | `0xFF923062` | `0x1FAA3A73` | `0x33AA3A73` | `0xFFFFFFFF` |

## Kdo hodnoty používá

Vymezené odkazy v nastavení volají `paletteFor`: dlaždice předává `Theme.of(context).brightness`; výběr akcentu používá svou proměnnou `jas` pro vzorek a zaškrtnutí. To je zdrojové předání vstupu, nikoli důkaz aktuálního jasu telefonu. Kompletní ukládání, navigace a aktualizace notifikátoru zůstávají samostatnými rozsahy.

Další vymezený kontext `AppTheme.lightAccentFor` přímo čte `lightPalette`. Tento doplněk nepopisuje celé tělo tohoto pomocníku, jeho ostatní větve ani kompletní sestavení tématu. Nepřisuzuje návratu z `paletteFor` automatickou změnu všech míst aplikace.

## Chyby, čas a hranice

Nová metoda je synchronní výběr pole. Nemá callback, await, listener, vlastní mutaci, úložiště ani explicitní throw/catch. `brightness` je povinný nenulovatelný parametr bez výchozí hodnoty; případy mimo tento typový kontrakt nejsou slíbeny. Neprobíhá zde časové čekání ani cache.

Stávající výběr ID přes `fromId` je převzat jen přes přijatou kartu a přesnou shodu zdrojového úseku. Jeho dřívější posouzení se neobnovuje. Nové třetí pole rozšiřuje výsledný objekt předvolby, i když starý výběrový kód zůstal stejný. Stejný úsek těla není důkaz shodného chování všech globálů, importů či celé třídy.

## Konkrétní neprovedené příklady

- **`ACCENT-LIGHT-NR-01` — NOT_EXECUTED:** Zdrojový odkaz AccentPalette.blueLight, bez vytvoření obrazovky. Pojmenovaná static const paleta má šest Color argumentů accent/accentStrong/accentPress/accentTint/accentTint2/onAccent; jejich ARGB jsou pevná UI data tohoto zdroje. Žádný kontrast se neměří.
- **`ACCENT-LIGHT-NR-02` — NOT_EXECUTED:** Zdrojová varianta AccentPreset.blue. Varianta nese id blue, stávající palette blue a novou lightPalette blueLight. Enum a pole samy nezapisují předvolby ani nevykreslují aplikaci.
- **`ACCENT-LIGHT-NR-03` — NOT_EXECUTED:** Přečtený řádek varianty blue volá interní const konstruktor se třemi pozičními argumenty. Parametry this.id/this.palette/this.lightPalette vyplní tři final pole. Nejde o veřejně libovolně vytvářené instance enumu nebo o načtení uložené předvolby.
- **`ACCENT-LIGHT-NR-04` — NOT_EXECUTED:** Přímé zdrojové větve AccentPreset.rose.paletteFor(Brightness.light) a s Brightness.dark. Porovnání s Brightness.light vybírá pole lightPalette, ostatní větev pole palette; pro rose tedy source reference roseLight, respektive rose. Není to měření viditelnosti či kontrastu.

Není přidána nová klinická ani samostatná výpočetní karta pro dekorativní barvy. Jediná rozhodovací větev je přesně popsána v [kontraktu `paletteFor`](../reference/mobile/palety-pro-svetly-vzhled.md#symbol-c6a54d7c753cedc3). Aplikace, vykreslení, měření kontrastu, síť, databáze ani zařízení nebyly v tomto zdrojovém doplňku spuštěny.
