# Datový kontrakt SupplyResponse

[API zásob](../operace/supplies.md) · [Kontrakty](README.md) · [Matematika](../../medicina/vydrz-zasob.md)

Výsledek jedné položky. Seznam vrací pole těchto objektů; odstranění nemá tělo. Pole user_id a created_at se neposílají.

| Pole | Typ | Význam |
|---|---|---|
| id | integer | Identifikátor vlastní skladové položky. |
| kind | string | Druh položky; běžné vstupy dovolují insulin nebo sensor. |
| label | string nebo null | Volitelný štítek. |
| quantity | number | Aktuální počet skladových kusů. |
| units_per_item | number nebo null | Uložená IU na kus; může být null i při výpočtu s 300 IU. |
| days_per_item | integer nebo null | Uložené dny na senzor; může být null i při výpočtu se 14 dny. |
| insulin_type | string nebo null | rapid/long, případně neurčený nebo historický typ; volí větev spotřeby. |
| low_threshold | number | U senzoru kusy, u inzulinu dny. |
| auto_track | boolean | Uložený příznak navazujícího sledování. |
| updated_at | datetime nebo null | Čas poslední uložené úpravy; výpočet odhadu jej sám neposouvá. |
| is_low | boolean | Senzor podle počtu; inzulin podle zaokrouhlené výdrže, nulový počet vždy nízký. |
| days_left | number nebo null | Odhad dní na desetinu; null je neznámý výsledek, ne nula. |
| reserve_iu | number nebo null | Inzulinová rezerva v IU na desetinu; u senzoru null. |
| avg_daily | number nebo null | Kladný průměr IU za den pro zvolený typ, jinak null. |
| avg_daily_use | number nebo null | Přesný alias avg_daily pro mobil. |
| idempotent_replay | boolean | True pouze u rozpoznaného opakování consume/restock; jinak False. |

Při kladném počtu inzulinu bez použitelné spotřeby je days_left=null a is_low=False. To není potvrzení dostatečné zásoby. Quantity=0 vynutí nízký stav i bez průměru. Vstupní kapacity zůstávají v odpovědi původní včetně null, náhradní výpočet je nepřepisuje.

Replay vrací současný stav řádku a současný dopočet, nikoli uloženou historickou odpověď. Může se lišit od prvního úspěšného výsledku, pokud mezitím proběhl jiný skladový pohyb. GET/POST/PATCH nastavují výchozí idempotent_replay=False.
