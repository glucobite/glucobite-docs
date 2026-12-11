# Syai: kdy se měření mohou posílat na server

[Technická příručka](README.md) · [Úplná reference podpory serveru](../reference/mobile/syai-server-podpora.md) · [Příjem glykémie v API](../api/glucose.md) · [Volba vlastního serveru](adresa-serveru-a-ladici-mobil.md)

Telefon přijímá měření Syai místně. Odesílání na zvolený server má samostatnou bránu: pokračuje při kladném výsledku aktuálního version-info nebo cache téhož přesného originu; při nevyužitelném novém ověření může volající použít i prošlou cache. HTTP 200/201 je potom jen hrubá dávková podmínka: implementace zastaví kurzor při rozpoznaném `unknown_source`, neověřuje však úplné potvrzení všech položek. Podpůrný modul `syai_server_podpora.dart` rozpozná schopnost z odpovědi, uloží výsledek pro jeden origin a umí najít odmítnutí `unknown_source`. Sám HTTP nevolá a neovládá lokální alarmovou větev.

## Co znamená odpověď version-info

Volající `_bgSyaiServerPodporuje` používá `GET /api/v1/version-info` s limitem 10 s. Výsledek rozlišuje tři stavy:

| Výsledek parseru | Přijatý tvar | Dopad v odesílání |
|---|---|---|
| `true` | Mapa s textovým `min_supported_version`, mapou `modules` a `cgm_syai == true` | Může pokračovat push. |
| `false` | Rozpoznaná mapa version-info bez mapy modules nebo bez hodnoty true | Push se zastaví, zapisuje se důvod `server_bez_syai`. |
| `null` | Neplatný JSON nebo nerozpoznaný tvar těla | Bez použitelného předchozího výsledku push stojí s důvodem `nevime`. |

Chybějící modules zde má přísnější význam než obecná aditivní volba registrace: pro Syai není povolení k odeslání. Aktuální backend ve svém `server_modules()` deklaruje `cgm_syai: true`; pokud sestavení mapy modulů selže, version-info stále může vrátit původní pole bez modules. Rozhoduje skutečná odpověď a cache daného serveru, nikoli pouhé porovnání čísla vydání. [Evidence vydání](../zmeny/vydani.md) dokládá komponenty odděleně od konkrétního spojení telefonu.

## Cache a meze časové platnosti

Jediný klíč `syai_server_cgm_syai` nese `origin|1/0|epoch_ms`. Není to mapa všech dříve navštívených serverů. `zPrefs` vrátí záznam jen při přesné shodě textu originu; sám nic nenormalizuje a neověřuje časovou platnost.

`platiK` bere kladný výsledek jako běžně platný kratší dobu než 6 h a záporný kratší dobu než 1 h. Stáří musí být nezáporné; přesná rovnost s hranicí už platná není. Například kladný výsledek starý 5 h je platný, starý 6 h už vyvolá pokus o nové ověření. Záznam z budoucnosti časovou bránou neprojde.

Tyto intervaly nejsou tvrdým zákazem použití staré cache. Volající po neúspěšném GET, jiném HTTP stavu nebo nerozpoznaném těle vrací i prošlé `ulozeno?.podporuje` pro tentýž origin. Dlouhý výpadek tak může udržet staré povolení i starou nepodporu. Výjimka při počátečním čtení předvoleb navíc nastane před vnitřním try síťové metody; nadřazený `_bgPushSyai` ji zachytí, ale podpora se nově nepotvrdí.

## Odeslání a odpověď po položkách

Po kladné podpoře běží POST `/api/v1/glucose/readings/` s bearer tokenem a limitem 15 s. Při 401/403 se volající jednou pokusí obnovit token a znovu odeslat. Za základní úspěšný HTTP stav považuje 200 nebo 201.

Pokud tělo obsahuje kladné číselné `rejected_unknown_source_count` nebo položku `rejected_items` s přesným kódem `unknown_source`, uloží se negativní podpora se současným časem, diagnostika `server_odmitl_zdroj` a push kurzor se neposune. Příští opakování používá stejné idempotency klíče; serverové deduplikační pravidlo má vlastní [API popis](../api/glucose.md).

Detektor neověřuje celé potvrzení dávky. Chybné či prázdné JSON tělo vrací false a jiné kódy odmítnutí ani accepted_count nehodnotí. Při HTTP 200/201, nerozpoznaném unknown_source a nenulovém novém kurzoru může proto volající kurzor posunout i bez důkazu přijetí všech položek. Poté smaže diagnostický stav a zkusí úklid potvrzených dílů. Při neúspěšném HTTP kurzor neposune; samotná tato větev ale nemusí přepsat starší diagnostický text.

Push sám nevytváří místní databázovou kopii. Ta má samostatnou cestu `SyaiDoDb` a svůj kurzor. Běžný úklid dílů potřebuje potvrzení oběma kurzory; posun pouze push kurzoru tedy sám neznamená okamžité smazání fronty. Přepínací záchrana však používá výběr nad větším z push a DB kurzoru: bod pod příliš daleko posunutým push kurzorem nemusí znovu vybrat. Jde o doloženou mez řízení potvrzení, nikoli tímto během prokázanou ztrátu dat; nezávislá DB kopie může existovat. Úplný přenosový modul má samostatnou revizi.

## Diagnostický stav a rozsah důkazu

`syaiZapisStavPushe` ukládá jediný text `syai_push_stav`, při null jej odstraní a stejný text znovu nezapisuje. Textový parametr není omezen enumem a bool výsledky zápisů předvoleb se neověřují. Chybějící důvod proto sám nepotvrzuje doručení všech dat nebo aktuální dostupnost serveru. Lokální alarmy mají vlastní podmínky příjmu a živosti; tato serverová brána je sama nezastavuje.

Celý podpůrný modul a oba přímé síťové volající byly přečteny staticky. Testový soubor posloužil pouze jako datovaný popis očekávání; testy ani síť nebyly spuštěny. Kapitola nedokládá provoz libovolného vlastního serveru, průchod konkrétním telefonem ani klinické převzetí alarmů.
