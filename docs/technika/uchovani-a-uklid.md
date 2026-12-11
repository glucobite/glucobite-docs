# Uchování dat a pravidelný úklid

[Technická příručka](README.md) · [Provoz úklidu](../provoz/uklid-dat.md) · [Reference funkcí](../reference/backend/uklid-dat.md) · [Výmaz účtu](vlastni-data.md) · [Zálohy](../provoz/zalohy.md)

Server pravidelným úklidem odstraňuje vybrané staré záznamy, omezuje volný text oznámení a opakuje nedokončené dočištění po výmazu. Každý druh dat má vlastní podmínku. Zelená potvrzenka úklidu ani označení tabulky jako „log“ proto neříká, že byla odstraněna všechna osobní či zdravotní data.

Vlastník: datová vrstva serveru a provozní správce. Popsané chování vychází z `backend/cleanup_tasks.py` a `scripts/cleanup.sh` ve [zdokumentovaném snímku](../zmeny/vydani.md). 105 kontrol provedlo původní Python s paměťovou databází a výslovnými náhradami; 28 kontrol skutečný Bash nad syntetickými soubory s nahrazeným Dockerem. PostgreSQL, běžící plánovač, skutečné soubory účtů a nasazená instance v této sadě použity nebyly.

## Kdy se pravidlo uplatní

Číselné hodnoty níže jsou **výchozí parametry kódu**, nikoli osobní nastavení, proměnné `.env` nebo nově doložený harmonogram instalace. Společná funkce volá jednotlivé úlohy bez parametrů. Lhůta znamená způsobilost při nejbližším úspěšném průchodu; není to automatické smazání přesně v okamžiku dosažení daného věku.

Ve zdrojovém spouštěči je uveden vzor cronu neděle ve 04:00. Instalace tohoto pravidla ani jeho časové pásmo nebyly nově ověřeny. Při pravidelném úspěšném týdenním spouštění přibývá do dalšího průchodu přibližně nejvýše týden; výpadek, chybné hodiny, přerušený předchozí krok nebo nezapsaná potvrzenka mohou výsledek změnit. Nelze z toho odvozovat bezpodmínečný slib smazání do 37 dní.

## Přehled aktuálních pravidel

| Data | Výchozí hranice a čas | Co se provede | Co je třeba rozlišit |
|---|---|---|---|
| Události jídel | 90 dní od `deleted_at` | Fyzický DELETE dříve smazaných událostí. | `deleted_at` musí být nenulové. Nesmazané události tímto pravidlem nemizí. |
| Refresh tokeny | 7 dní po `expires_at` | Fyzický DELETE prošlých tokenů. | Nerozhoduje samotný příznak odvolání. Dodatečná lhůta neprodlužuje platnost tokenu. |
| `app_event_log` | 90 dní od serverového `created_at` | Celé řádky včetně payloadu. | Události používání mohou nést klinický kontext; nejsou obecně anonymní. |
| `app_error_log` | 30 dní od serverového `created_at` | Celé řádky včetně detailu. | Zahrnuje mobilní i serverové zdroje, bez filtru platformy. |
| Text oznámení | 365 dní od `created_at` | `title` a `body` se změní na null. | Strukturovaná pole, `extra`, `outcome` a ostatní sloupce zůstávají. |
| Celé řádky oznámení | Vypnuto: 0 | V běžné konfiguraci bez DELETE. | Samostatný parametr lze v kódu předat kladný; nejde o přepínač v mobilu. |
| Garmin realtime | 365 dní od `timestamp` | DELETE pouze s odpovídajícím denním souhrnem. | Shodný účet a místní den v pásmu pacienta. |
| Garmin CIQ samples | 365 dní od `timestamp` | DELETE bez podmínky denního souhrnu. | Odlišná tabulka surových vzorků. |
| `glucose_readings` | Bez věkového mazání touto úlohou | Pouze měření počtů, velikosti a odhadů. | Výmaz účtu a jiné datové operace mají vlastní pravidla. |
| Koš a nedokončený výmaz artefaktů | Podle navazujících služeb | Dva samostatné pokusy o dočištění. | Chyby se mohou potlačit; viz [koš a zbytky](../provoz/vymaz-a-kos.md). |

U databázových věkových DELETE a odstraňování textu platí **čas < hranice**. Přesná rovnost zůstává. Koš používá vlastní pravidlo alespoň 24 hodin; toto se na něj nesmí mechanicky přenášet.

Nula není univerzální vypnutí: u jídel, refresh tokenů, app-events a app-errors nastaví hranici na „nyní“ a stále může mazat. U obou Garmin funkcí a obou větví oznámení nekladná hodnota vypíná příslušnou větev. Záporné parametry prvních čtyř funkcí nejsou validovány a posunuly by hranici do budoucnosti.

## Příjem, událost a smazání jsou různé časy

Událost vytvořená v telefonu před rokem, ale přijatá serverem dnes, má staré `event_ts` a nové serverové `created_at`. Serverová 90denní retence app-events ji posuzuje podle přijetí. Místní fronta naproti tomu po úspěšné odpovědi uklízí potvrzené události starší než 14 dní podle `eventTs`. Obě vrstvy mohou tutéž událost uchovávat různě dlouho; viz [celý tok událostí](udalosti-aplikace.md).

Záznam jídla může mít starý čas konzumace a nedávné `deleted_at`. Úklid počítá od smazání, nikoli od jídla. Refresh token posuzuje `expires_at`; uchování expirovaného řádku neznamená povolené přihlášení. Časy cutoff vznikají pro jednotlivé úlohy samostatným `datetime.now(UTC)`, nejsou jedním společným razítkem celého běhu.

## Text oznámení není celý zdravotní kontext

Odstranění textu je UPDATE dvou sloupců. Řádek s oběma již prázdnými poli se znovu nezapočte. Strukturovaná glykémie, trend, prahy, predikce, rozšíření `extra` a výsledek reakce mohou být dále součástí uloženého záznamu. Tato operace není úplným výmazem události ani obecným anonymizováním.

Pokud volající výslovně zapne i mazání celých řádků, proběhne po odstranění textu ve stejné session a jednom commitu. Stejný řádek může být v čítači odstraněných textů i odstraněných řádků; součet není počet různých záznamů. Při obou vypnutých větvích se přesto otevře session a provede commit.

## Garmin: podmínka denního souhrnu

Realtime úklid nejprve najde účty se starými podrobnými daty. `resolve_patient_zones` dodá pásmo každého účtu, včetně evidované náhradní Prahy. Pro každého pak SQL hledá denní řádek stejného účtu s datem odvozeným z `timestamp` v tomto pásmu. Bez takového řádku podrobná data ponechá, i kdyby byla výrazně starší než rok.

Podmínka `EXISTS` prokazuje existenci souhrnného řádku, ne jeho úplnost, obsah všech metrik či čerstvost přepočtu. Zóna je ta, kterou dodá resolver při úklidu. Její historická účinnost není samostatným vstupem dotazu. Všichni zpracovaní uživatelé sdílejí jednu transakci a jeden commit; chybějící výsledek resolveru či chyba databáze přeruší funkci.

CIQ samples používá přímo `timestamp < cutoff` a denní souhrn nevyžaduje. Obě funkce jsou skutečně volány ze společného úklidu. Mazání podrobných dat neznamená smazání `garmin_daily_data`.

## Měření růstu glykémií

Audit provádí pouze SELECT. `dry_run=False` je odmítnuto ještě před otevřením session. Hodnota `GLUCOSE_READINGS_RETENTION_DAYS = 0` se vrací jako popis stavu; funkce nemá skrytou DELETE větev, kterou by tato konstanta sama aktivovala.

Počítá všechny řádky, nejstarší a nejnovější měření, počet řádků s měřením v posledních 7 a 30 dnech a počet různých uživatelů. Samostatně spočítá soft-delete, mock a kalibrace. Tyto skupiny se mohou překrývat a nejsou z celkového počtu vyřazeny. Jde o provozní objem databáze, nikoli klinickou kvalitu nebo počet použitelných CGM bodů. Časová okna nemají horní podmínku „nejvýše nyní“; budoucí timestamp by do nich mohl vstoupit.

Počet za 30 dní je podle **času měření**, ne podle insertu. Import staré historie mimo toto okno zvětší celkovou tabulku, ale jeho řádky nevstoupí do 30denního tempa. Tempo tedy není přesný počet všech nových databázových zápisů.

| Výsledek | Přesný postup |
|---|---|
| `rows_per_day` | `round(rows_30d / 30, 1)`; řádků za den. |
| `bytes_per_row` | Při kladném počtu a velikosti `round(total_bytes / total_rows, 1)`; bajtů na řádek. |
| `projected_bytes_per_year` | `int(rows_per_day × 365 × (total_bytes / total_rows))`; již zaokrouhlené denní tempo, ale nezaokrouhlený poměr velikosti. |
| Hypotetické retence | Tři počty s `timestamp < DB now() − 365/730/1095 dní`; pouze náhled, ne mazání. |
| Varování | Počet nejméně 20 000 000 nebo velikost nejméně `20 × 1024³` bajtů, tedy 20 GiB. |

Syntetický příklad: 1 000 celkových řádků, 301 měření v 30denním okně a 100 500 bajtů dává tempo 10,0, poměr 100,5 a projekci 366 825 bajtů. Projekce je lineární odhad z nynějšího objemu; nezaručuje budoucí velikost a nezapočítává všechny zálohy či růst počtu účtů.

Výpočet velikosti je PostgreSQL specifický. Výjimka tohoto SELECT se zapíše jako `size_unavailable`, ale session se v catch nevrací rollbackem ani savepointem. Následující náhledové SELECT nejsou zaručeně proveditelné, pokud chyba zneplatní transakci. Izolovaná sada tento sled simulovala; nenahrazuje novou zkoušku běžícího PostgreSQL. Celková obálka chybu auditu potlačí a pokračuje dočištěním.

## Pořadí, částečný úspěch a opakování

```mermaid
flowchart TD
    A[Spouštěč cleanup.sh] --> B[cleanup_all]
    B --> C[Jídla a tokeny]
    C --> D[Události a diagnostika]
    D --> E[Text oznámení]
    E --> F[Garmin realtime a CIQ]
    F --> G[Audit objemu glykémií]
    G --> H[Koš a výzkumné artefakty]
    H --> I[cleanup.all_done]
    C -. nechycená chyba .-> X[Další úlohy se neprovedou]
    D -. nechycená chyba .-> X
    E -. nechycená chyba .-> X
    F -. nechycená chyba .-> X
    G -. zachycená chyba .-> H
    H -. zachycené chyby helperů .-> I
```

Prvních sedm úklidových funkcí nemá v `cleanup_all` samostatný catch. Chyba tokenů například zabrání pozdější retenci diagnostiky, ale již commitnutý úklid jídel se nevrátí. Není zde společná transakce ani automatický návrat odstraněných dat. Opakování znovu vyhodnotí aktuální hranice; dříve smazané řádky už nenajde.

Audit glykémií má vlastní catch. Dočištění po výmazu má dva další catch bloky: jeden pro koš, druhý pro artefakty. Pokud selžou oba, funkce může vrátit `{}` a společný úklid přesto zapíše `cleanup.all_done`. U artefaktů se výstup vloží do slovníku před commitem; při jeho selhání mohou vrácené čítače popisovat pokus bez potvrzené změny v DB. Pro posouzení dočištění je nutný související chybový log a stav konkrétního helperu.

Modul ani Bash spouštěč zde nemají vlastní zámek proti souběhu. Potvrzenka a deník selhání se přepisují přímo. Další souběžná spuštění proto nejsou prostředkem, jak získat spolehlivější důkaz. Pravidla zápisu a vyhodnocení dokladů popisuje [provozní návod](../provoz/uklid-dat.md).

Retence databáze zpětně nepřepisuje zálohy, externí exporty nebo kopie mimo tento proces. Tyto části mají vlastní [uchování záloh](../provoz/zalohy.md) a [výmaz a obnovu](../provoz/vymaz-a-kos.md).
