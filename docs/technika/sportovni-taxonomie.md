# Sportovní názvy a hrubá taxonomie zátěže

Tři vlastní funkce aktivně doplňují report aktivit přes activity_glucose_service._build_item a _summarize. Celý modul o 472 řádcích byl přečten včetně všech map. Komentář o úplnosti Garmin číselníku popisuje původ implementace; tento blok neověřuje aktuální externí enum, regulatorní stav ani klinickou účinnost.

## Vlastní mapy a přednost subsportu

sport_label rozlišuje chybějící/nepřevoditelný hlavní sport, mapovaný sport a neznámý číselný kód. Zachová neznámé číslo v textu „Aktivita (kód n)“. Známý subsport přidá po pomlčce, vynechá obecné (0) a neplatné (255). U hlavního sportuNone vrátí „Neznámá aktivita“ dříve, než zpracuje subsport.

load_type má opačné pořadí: nejprve zkusí override subsportu, pak hlavní sport. Proto známý subsport může určit kategorii i při sportNone. Podle vlastních map TRAINING10+STRENGTH20 a CYCLING2+HIIT70 skončí anaerobic. Neznámé kombinace používají unknown; nesrovnává biologickou věrohodnost dvojice kódů.

load_label přeloží kategorii na aerobní/anaerobní/smíšená/klidová/neurčeno. Report použije typ jako bucket a český název vloží do položky i souhrnu. Taxonomie nepřijímá intenzitu,tep,délku,glykémii ani IOB. Vlastní zařazení není predikcí individuálního glykemického účinku ani pravidlem dávkování. Klinické formulace v komentářích nebyly převzaty jako ověřené výroky.

## Přesná mez převodů

Obě číselné funkce používají int, nekontrolují tedy striktní integer typ. Catch pokrývá TypeError/ValueError, ne všechny výjimky; sport_label navíc opakuje konverzi detailu mimo catch. load_label nemá catch. Univerzální slib „nikdy nevyhazuje“ proto musí být zúžen na skutečné větve, bez domnělého runtime prokázání.

Stávající CALC-ACTIVITY-GLUCOSE a jeho dřívější důkazy jsou zachovány beze změny. Nové tři významy mohou doplnit source kontext této karty. Nové runtime/klinické důkazy 0.

[Individuální reference](../reference/backend/sportovni-taxonomie.md) obsahuje všechny tři signatury,vstupy,návraty,chyby,callery a časové hranice.

[Technická příručka](README.md) · [Individuální reference](../reference/backend/sportovni-taxonomie.md).
