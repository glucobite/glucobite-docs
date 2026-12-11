# Garmin: dvě datové cesty a potvrzený přenos

[Uživatelský widget](../uzivatel/garmin-widget.md) · [Párování](../uzivatel/garmin-parovani.md) · [Technická příručka](README.md)

Widget je aplikace Connect IQ v Monkey C. `GlucoBiteWidgetApp` sestavuje plný pohled, krátký náhled a službu pozadí. Trvalý stav je v `Application.Storage`; popředí a pozadí nad ním spolupracují, ale mají rozdílný paměťový rozpočet. Moduly s příponou `Fg` obsahují části určené pro popředí, aby se zbytečně nenačítaly do menšího prostoru pozadí.

```mermaid
sequenceDiagram
    participant W as Hodinky / lokální fronta
    participant M as Telefonní přenos Garmin
    participant B as Backend / token zařízení
    participant D as Databáze účtu
    W->>W: Čtení historie, kontrola kurzorů, omezená fronta
    W->>M: POST /garmin-ciq/batch
    M->>B: Vzorky, aktivity, identita zařízení
    B->>B: Autorizace, meze, čas, deduplikace
    B->>D: Uložení přijatých dat a commit
    B-->>M: Počty, odmítnutí, kurzory, případně current
    M-->>W: Odpověď
    W->>W: Vyřadit odeslanou část, uložit potvrzené kurzory
    alt Odpověď nepřišla
        W->>W: Ponechat frontu pro opakování
    end
    W->>M: Samostatný GET /garmin-ciq/current podle potřeby
    M->>B: Přístupový údaj zařízení
    B->>D: CGM, parametry IOB a statistiky
    B-->>W: Aktuální podklad / 204 bez CGM / chyba
    W->>W: Cache, průběžně rostoucí stáří, skrytí starého údaje
```

Schéma používá zkrácené cesty pod `/api/v1`. Serverový přístup nevyžaduje, aby telefonní Flutter aplikace právě byla otevřená; přenos hodinek má vlastní závislosti na Garmin spojení a síti.

## Párování a identita

Hodinky vytvářejí požadavek `pair-init` s identitou a modelem zařízení. Server vydá náhodný osmiznakový kód s pětiminutovou platností. Telefon ověří `pair-lookup`, zobrazí model a po výslovném potvrzení použije `pair-confirm` s identifikátorem zjištěného párování. Hodinky sledují `pair-poll`. Token po vyzvednutí čeká na místní potvrzení účtu; `GlucoBitePairingFg.confirmPending` jej teprve aktivuje.

`DeviceContext` odlišuje uživatele, identitu zařízení a identifikátor tokenu. `_resolve_device_id` váže běžný token na jeho zařízení; klient nesmí změnou těla přisvojit jiné zařízení. Databázové klíče a kurzory mají vlastníka i zařízení, aby se historie dvou hodinek neslévala bez rozlišení.

Generace párování je součást ochrany asynchronních odpovědí: `GlucoBiteCurrent.genOk` odmítá odpověď s konkrétní odlišnou generací; kompatibilní vstup null kontrolu vynechává. Odpojení a nový účet tak nemají převzít předchozí právě dobíhající data. Kompatibilní staré párovací endpointy stále mohou existovat v backendu; jejich registrace nedokládá přítomnost nastavení kódu v současném widgetu.

## Čtení a fronta

`GlucoBiteSamples` čte historie tepu, stresu, Body Battery a SpO₂ a aktuální denní čítače. Historické okno je dvě hodiny s časovou rezervou a nejvýše 30 vzorky jedné metriky v jednom sběru. Denní záznamy mají vlastní minimální odstup 570 sekund. Chybějící API, prázdná historie a selhání iterátoru jsou různé příčiny absence.

`GlucoBiteQueue` má nominálně nejvýše 150 vzorků; kapacita může klesnout podle paměťových podmínek. Velikost síťové dávky začíná na 40, pohybuje se mezi 10 a 120 a při úspěchu roste po osmi. Aktivita spotřebuje v rozpočtu dávky ekvivalent šesti vzorků. Tyto limity widgetu jsou užší než serverový strop 200 vzorků a 20 aktivit.

`GlucoBiteActivities` čte dokončené aktivity, zachycuje oznámení o dokončení a udržuje samostatnou frontu nejvýše 20 položek. První doplnění a maximální stáří ve widgetu jsou 29 dní. Přípustná délka aktivity je 60–86 400 sekund, vzdálenost má vlastní ochranný test `meters / duration > 30`; při jeho splnění se může vynechat pouze vzdálenost a aktivita zůstat. Jde o vstupní ochrany software, nikoli definici toho, co je či není zdravotně významný pohyb.

Značky v `GlucoBiteCursors` rozlišují místní postup čtení od timestampu potvrzeného serverem. Reset odstraní obě sady značek. Nemění uložené serverové vzorky. Čtení historie je omezené také tím, co platforma právě poskytuje; ani reset nezaručuje kompletní backfill.

## Serverový ingest

`receive_batch` posuzuje stáří vzorků do 48 hodin a budoucí toleranci deset minut, u aktivit stáří do 30 dní. Přesná rovnost hranici je přípustná. Každý vzorek má dvojici epochového času v sekundách a hodnoty. Povolené rozsahy:

| Metrika | Rozsah přijetí |
|---|---|
| Tep | 20–250 bpm |
| Klidový tep | 25–120 bpm |
| Stres, Body Battery | 0–100 |
| Kroky | 0–200 000 |
| Kalorie | 0–30 000 kcal |
| Vzdálenost | 0–1 000 000 m |
| Patra | 0–2 000 |
| Aktivní minuty | 0–1 440 min |
| Dechová frekvence | 2–60 dechů/min |
| SpO₂ | 50–100 % |

Tyto intervaly jsou filtry přenosu, nejsou referenční zdravotní pásma. `parse_batch_metrics` první duplicitní dvojici metrika/čas v jedné dávce ponechá a další počítá jako duplicitu. Databáze používá `ON CONFLICT DO NOTHING` pro `(user_id, device_id, metric, timestamp)`. Změněná hodnota při opakování téhož klíče proto není obecná oprava původního vzorku.

Aktivity se identifikují začátkem; při duplicitním začátku uvnitř jedné dávky poslední položka nahradí předchozí a současně se eviduje duplicita. Nepřijatelná vzdálenost může být vynechána při zachování aktivity. Zápis aktivit má vnořenou transakci: jeho chyba nemusí zrušit úspěšné vzorky. `rejected` proto může obsahovat `activity_write_failed` i při HTTP 200.

Widget při 200/201 odstraňuje celou právě odeslanou část fronty a zvlášť eviduje součet odmítnutí. Nejde o potvrzení, že server přijal každý vzorek. Při ztracené odpovědi se fronta opakuje a databázový klíč omezuje duplicity. Při chybě přenosu zůstává, dokud ji neomezí jiné kapacitní či opravné mechanismy.

## Podklad pro displej

`build_current_payload` používá společný výběr CGM podle preference, převádí jednotky a počítá IOB na serveru. Bez vybraného CGM vrací nepřítomný podklad; samostatný endpoint pak vrací 204. Tato cesta neposkytuje nezávislé IOB při zcela chybějícím CGM. Selhání výpočtu statistik nebo IOB může ponechat glykémii a příslušné doplňkové pole `null`.

Trend se bere z posledních tří hodnot téhož zdroje. Rychlost je rozdíl krajních hodnot dělený minutami; hranice jsou přísně nad 0,06 a 0,17 mmol/l/min a symetricky pod zápornými hodnotami. Při méně než třech bodech či nekladném intervalu je trend neznámý. Tato větev není totožná s trendovou korekcí dávky. Převod do mg/dl zde používá importovaný společný faktor 18,0, který používá také současná statistická knihovna backendu. Konkrétní vykreslené číslo dále závisí na zaokrouhlení příslušné cesty.

`iob_measured_ago_s` navzdory názvu představuje čas od poslední nezrušené a neprostřikové dávky, která není v budoucnosti; dotaz neomezuje typ na rychlý inzulin. Stáří samotného vypočteného IOB proto widget odvozuje od stažení. Směšování těchto dvou časů by vytvářelo nesprávné hodnocení čerstvosti.

`GlucoBiteCurrent.store` ve zdroji 1.29.0 při 204 zkusí odstranit starou glykémii, IOB, statistiky, deltu i řadu. Pomocné mazání není ověřenou transakcí. Při 401 označí nutnost párování. Ostatní chyby zaznamená a poslední cache může dál stárnout. Zápis polí není jedna atomická transakce: při selhání uložení klíčového pole se neposune čas stažení, ale některá předchozí pole už mohla být přepsaná. Diagnostická chyba úložiště proto nesmí být vykládána jako potvrzený konzistentní nový snímek.

## Pozadí, spotřeba a omezení

Systémový časovač se registruje s intervalem pěti minut; kontrola ztraceného plánu má vlastní třicetiminutovou mez. `GlucoBiteBackground` může odložit malou dávku po nedávném úspěchu, ale aktivita, plná dávka nebo novější chyba odklad ruší. Odpověď s přiloženým `current` šetří samostatné stažení. Po odmítnutí tokenu se nepokračuje jako při běžném výpadku sítě.

Paměťové ochrany umějí zmenšit dávku a diagnostikovat fázi přerušeného běhu. Snížení dávky má dolní mez; pokračující porucha na této mezi není vyřešená dalším zmenšováním. Historická evidence 1.28.1 dokládá konkrétní opravu průchodu omezeným pozadím a následné použití na Venu Sq 2; nenahrazuje nové měření všech modelů či neomezený provoz bez ztrát.

Vlastník: Garmin a ingest. Stav: statická kontrola hlavních datových cest a limitů; aktuální nezávislé kontroly parserů jsou vedeny odděleně od fyzických testů. [Platnost](../zmeny/vydani.md). Hlavní moduly: `GlucoBiteBackground`, `GlucoBiteQueue`, `GlucoBiteSamples`, `GlucoBiteActivities`, `GlucoBiteCurrent`, `GlucoBiteInfo`, `routers/garmin_ciq.py`.

## Podrobný serverový kontrakt

[Serverový přenos a zobrazení](garmin-ciq-prenos.md) doplňuje výše uvedený tok o všechna API pole, hranice transakcí a přesný význam odmítnutí. Pro opakování je podstatné, že raw duplicita zachová první hodnotu, zatímco kompatibilní kopie může přijmout novou neprázdnou hodnotu. Parser aktivit také neizoluje neobsloužený OverflowError. Tyto doložené meze nelze nahradit obecným příslibem idempotence nebo izolace každé chyby. [Samostatný popis párování](garmin-parovani-server.md).


[Podrobná cache current](garmin-current-cache.md) popisuje všech 32 uzlů, časovou bránu, částečné zápisy, ořez řady a měřidla. [GB IOB a rámec G1](garmin-complications-g1.md) vymezuje osm uzlů publikátoru a rozdíl zdrojové přípravy od dostupného ciferníku. Serverový zdroj přidává [volitelný výpočet series/delta](garmin-cifernik-server.md) s výchozím zapnutím. Nasazení tohoto kódu poprvé dokládá záznam z 23. října kolem 20:00. Face 0.1.0 má úplný [zdrojový výklad](garmin-cifernik.md) a samostatné hlášení majitelovy instalace; nativní doručení řady zůstává odděleným ověřením.

[Úplná návaznost sběru, fronty a kurzorů](garmin-sber-fronta-kurzory.md) zpřesňuje rozdíl 48h podlahy a nejvýše 2h historického requestu, lokální postup po ořezu, FIFO pořadí vložení, tiché chyby i přerušovací stage. Obsahuje referenci všech 35 deklarací těchto vlastníků.

[Úplný průchod aktivit a background služby](garmin-aktivity-pozadi.md) rozlišuje událost dokončení, historii, seřazenou frontu, diagnostické počty, odklad dávky, generační brány i samostatný current. Obsahuje všech 45 deklarací těchto dvou vlastníků.
