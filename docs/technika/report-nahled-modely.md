# Datové modely mobilního náhledu reportu

[Technika](README.md) · [Načtení náhledu](export-obrazovka.md#stav-stránky-a-náhled) · [Reference 13 definic](../reference/mobile/report-nahled-modely.md) · [API reportů](../api/reporty.md)

`ReportData` převádí serverovou odpověď do hodnot, které čte obrazovka exportu. Statistiky sám nepočítá. Jde o čtyři malé modely: celý report, CGM, inzulin a kvalita dat. Jejich odpovědností je typování a uchování výsledku, nikoli ověření medicínské správnosti.

Celý soubor `report_data.dart` byl přezkoumán proti snímku 20. října 2026. Původní factory, konstruktory a getter CV byly vykonány nad syntetickými mapami. Nové dokumentační ověření tak doplňuje dřívější zkoušku `ExportPage`, ve které byl parser náhledu pouze testovou náhradou.

## Co modely obsahují

| Model | Údaje a jednotky | Použití |
|---|---|---|
| `ReportData` | Počet dnů; hranice období a čas sestavení jako řetězce; jméno; tři podmodely | Kontejner celého náhledu |
| `ReportCGMData` | Průměr a SD v mmol/L; CV, GMI, podíly pásem a aktivita senzoru v %; GMI také v mmol/mol; počet měření; denní mapy TIR | Na stránce se zobrazuje část souhrnu |
| `ReportInsulinData` | Průměrné denní dávky v U/den, počty rychlých a pomalých dávek, denní mapy, průměrné časování v minutách nebo null, počty jídel, mapy odhadů ISF | Převzatý inzulinový souhrn |
| `ReportDataQuality` | Počty dnů, úplnost a CGM pokrytí v %, příznaky dostupnosti, varovné texty a řetězcové hranice dat | Úplnost, upozornění a prázdný začátek |

Jednotky jednotlivých klíčů uvnitř obecných map určuje serverový kontrakt; tento model jejich schéma nekontroluje. Pro význam čísel používejte [medicínskou příručku](../medicina/README.md), pro přesné typy [referenci modelů](../reference/mobile/report-nahled-modely.md).

## Povinný údaj, null a nula

Factory požadují většinu polí bez výchozí hodnoty. Počty používají `as int`, numerické metriky `as num` a `toDouble`, příznaky `as bool`, časová pole `as String`. Počet dnů `14.0` proto není totéž co celočíselných `14`; číselný řetězec není automaticky převeden na číslo.

`patient_name` smí chybět nebo být null a přejde na **Pacient**. `avg_bolus_timing_min` může být null, což znamená chybějící průměrné časování, nikoli nula minut. Null v povinném GMI nebo jiném numerickém poli naopak vyvolá chybu. Vnořené mapy CGM, inzulinu a kvality jsou povinné, i když obrazovka všechny jejich hodnoty přímo nevypisuje.

Datum model ukládá jako text. Neověřuje, že jde o datum, že začátek předchází konci nebo že délka odpovídá počtu dnů. Neomezuje procenta na 0–100, neověřuje součet pásem a nekontroluje, zda jsou platné dny nejvýše dny období. Přijetí typu proto není potvrzení věcné konzistence odpovědi.

## Seznamy jsou sdílené pohledy

`daily_tir`, `daily_tdd` a `isf_estimates` používají `List.cast<Map<String,dynamic>>()`, varování `List.cast<String>()`. Nejde o hlubokou kopii ani o úplnou kontrolu všech prvků při vytvoření modelu.

Izolované příklady ukázaly:

- Model se mohl vytvořit nad denním seznamem obsahujícím číslo místo mapy; chyba se objevila až při přístupu k tomuto prvku.
- Dodatečné přidání prvku do původního seznamu změnilo délku seznamu viděného modelem.
- Nesprávný prvek varování rovněž selhal až při čtení.

To je důležité pro umístění chybové hranice. `ExportPage._loadPreview` zachytí chybu vyvolanou přímo v `fromJson`, ale pozdější čtení špatně typovaného prvku ve widgetu už není součástí původního asynchronního parseru. Konkrétní následný pád Flutter renderu při tvorbě dokumentace reprodukován nebyl.

## Místní popisek variability

Getter `ReportCGMData.cvInterpretation` používá přesně tyto větve:

| CV v procentech | Vrácený text |
|---|---|
| Nejvýše 36 | `Stabilni` |
| Více než 36 a nejvýše 45 | `Mirna variabilita` |
| Ostatní hodnoty | `Vysoka variabilita` |

Jde o pravidlo textu v aplikaci. Getter neověřuje kvalitu dat a sám nepředstavuje odborné posouzení. Text není lokalizovaný a nemá diakritiku. V aktuálně přezkoumané `ExportPage` se tento getter nepoužívá; stránka ukazuje samotné procento CV. Přítomnost getteru tedy není dokladem viditelného slovního hodnocení na této obrazovce.
