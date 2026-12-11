# Dexcom: plán snímků

[Uživatelský postup](../uzivatel/dexcom.md) · [Technický popis](../technika/dexcom-senzor-a-pripojeni.md)

Žádný z následujících snímků není pořízený. Nejsou přiloženy obrázky ani tvrzení o provedeném telefonním průchodu. Připravují se pouze se syntetickými údaji na oddělené schválené instalaci; skutečnou verzi, OS a zařízení je nutné zaznamenat při pořízení. Ověřit světlé i tmavé téma, běžné i zvětšené písmo a citlivé údaje v obrazu i metadatech.

| MEDIA | Krok | Očekávané zobrazení |
|---|---|---|
| `MEDIA-DEXCOM-INITIAL-LOADING` | Otevřít detail | Ukazatel načítání a následně načtená stránka, bez interpretace jako stav senzoru. |
| `MEDIA-DEXCOM-NO-DATA` | Nepřipojený zdroj bez místních bodů | Chybějící aktuální číslo i denní statistika, dostupné připojení. |
| `MEDIA-DEXCOM-BOTH-CONNECTED` | Místní i serverové připojení | Zelená karta a text dvou cest; čas měření čitelný odděleně. |
| `MEDIA-DEXCOM-UNKNOWN-SERVER` | Připojeno místně, server nedostupný | Neznámý serverový stav, nikoli tvrzení vypnutí. |
| `MEDIA-DEXCOM-OLD-VALUE-HISTORY` | Starý vybraný bod s historií | Pomlčka místo velkého čísla a dál dostupná historie. |
| `MEDIA-DEXCOM-DAY-BOUNDARIES` | Bodová statistika na hranicích cílů | Příklad 3,9; 5,0; 10,0 při cíli 3,9–10,0: 100 %, průměr 6,3. |
| `MEDIA-DEXCOM-TRACKED-LIFETIME` | Evidovaná relace Dexcomu | Životnost pochází ze záznamu nasazení; druhý scénář bez záznamu kartu skryje. |
| `MEDIA-DEXCOM-DIALOG-DEFAULT` | Otevřít připojení | Prázdná pole, skryté heslo, výchozí evropský region. |
| `MEDIA-DEXCOM-DIALOG-REGIONS` | Otevřít pokročilý region | EU mimo USA, USA, Japonsko; výběr před submit. |
| `MEDIA-DEXCOM-DIALOG-ERROR` | Prázdná pole a obecná chyba | Přesný text chyby, bez skutečného účtu nebo hesla. |
| `MEDIA-DEXCOM-ACCOUNT-CHANGED` | Simulované předběhnutí připojení | Konkrétní výzva k novému připojení, bez špatné rady k heslu. |
| `MEDIA-DEXCOM-SERVER-STOP-UNKNOWN` | Odpojení a nejistý následný server status | Samostatné zastavení a zdrojově doložená nejistota textu při ok=true/status=null. |

Životnost navazuje na již evidovanou UI-SENSOR-LIFETIME-PROVIDER-DETAILS; nevytváří druhou identitu stejné plochy. Přihlašovací údaje se ve snímcích nesmějí stát skutečnými přístupy.
