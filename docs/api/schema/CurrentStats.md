# Datový kontrakt CurrentStats

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `window_h` | ano | integer | Délka posuvného okna statistik v hodinách, aktuálně 24. |
| `tir` | ano | number | Procento použitých bodů v osobním cílovém rozmezí včetně obou hranic. |
| `tbr` | ano | number | Procento pod pevnou hranicí 3,9 mmol/l; nepatří místo below do osobního rozkladu celku. |
| `below` | ne | number; výchozí `0.0` | Procento pod osobní dolní mezí; spolu s tir a tar tvoří rozdělení použitých bodů. |
| `tar` | ano | number | Procento nad osobní horní mezí. |
| `avg` | ano | number | Průměrná glykémie ve stejné jednotce jako CurrentResponse.unit. |
| `avg_window_h` | ano | integer | Okno tohoto průměru v hodinách; současně shodné s window_h. |
| `count` | ano | integer | Počet skutečně použitých měření po přípravě řady, nikoli počet přenosů. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Přenáší statistiky posuvného okna pro hodinky. window_h a avg_window_h v hodinách, tir/tbr/below/tar v procentech, avg v jednotce CurrentResponse.unit, count skutečně použitých bodů. below má default 0, ostatní pole povinná. tbr je pod pevnou hranicí 3,9mmol/l; below pod osobním cílem. Do rozkladu celku patří below+tir+tar, ne tbr+tir+tar. Schéma nemá ge/le pro procenta/count; matematiku řeší cgm_window_stats.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).
