# Chyby appky: události a stav sběru

[Dohled](README.md) · [Diagnostika telefonu](../uzivatel/diagnostika.md) · [Souhlasy telefonu](../uzivatel/souhlasy.md) · [Ovládání](ovladani.md)

**GUIDE-DOHLED-CHYBY.** Položka **Chyby appky** ukazuje agregované chybové záznamy telefonu i serveru. Přístup má správce. Výsledky pomáhají vyhledat opakující se provozní problém; samotná četnost neprokazuje jeho příčinu.

## Postup

1. Otevřete **Chyby appky** a vyberte 7, 30 nebo 90 dní.
2. Nejprve zkontrolujte panely mobilního a serverového kanálu. Bez fungujícího sběru není prázdný seznam důkazem bezchybného provozu.
3. Rozlišujte **události** od **řádků**. Jeden uložený řádek může zastupovat opakování stejné chyby.
4. Prohlédněte nejčetnější skupiny a časy posledního výskytu. Tabulky nejsou seznamem jednotlivých uživatelů.
5. Při serverovém problému zkontrolujte i zahazování událostí a čas a chybu posledního průchodu zápisem. Potom přejděte na Systém nebo k příslušné provozní příručce.

## Dva kanály

| Kanál | Podmínka a význam |
|---|---|
| Mobilní diagnostika | Závisí na účelu souhlasu `analytics_diagnostics`. Nula řádků nerozlišuje bezchybný provoz od neuděleného souhlasu či nedoručené diagnostiky; backend ji označuje jako `not_instrumented`. |
| Serverové provozní chyby | Sběr je provozní; konkrétní serverový řádek může mít vlastníka pouze podle diagnostického souhlasu. Uživatelské mobilní výpisy tyto zdroje vždy vylučují. Stav odvozuje také z běžící zapisovací služby, nikoliv pouze z počtu uložených řádků. |

Serverový panel ukazuje `captured` (zachyceno), `written` (uloženo), `dropped` (zahozeno), poslední průchod zápisem, případnou chybu uložení a odfiltrovaný známý šum. `Pending`, počet průchodů a poslední zachycení existují v podkladové telemetrii, ale tato stránka je samostatně nevypisuje. Tato počítadla patří běžícímu procesu od jeho spuštění. Nejde o stejné období jako vybrané 7/30/90 dní databázových tabulek.

Stav zapisovací služby `alive` se mapuje na `ok`, `disabled` a `not_started` na nedoložený sběr, `degraded` a `starting` na zhoršený stav; ostatní stavy na neznámý. Nenulové `dropped` znamená, že uložené počty nezahrnují vše, co proces zachytil. Potlačený známý šum má vlastní počet a pravidla; neznamená vyřešení ostatních chyb.

## Počty, skupiny a čas

Celkové **řádky** jsou počet záznamů, **události** součet `occurrence_count`. Mobilní počty se odvozují odečtením známých serverových zdrojů od celku, se spodní mezí nula. Při chybě načtení stavu serverového sběrače nebo registru jeho zdrojů se serverový počet nastaví na nulu a všechny řádky vyjdou jako mobilní. Server přitom zůstává unknown. Takové rozdělení nelze používat jako spolehlivé porovnání kanálů.

Společné tabulky seskupují podle zdroje, platformy, druhu chyby, endpointu, obrazovky, verze aplikace, modelu zařízení, výrobce a OS. Samostatné serverové tabulky seskupují druh, logger/obrazovku a endpoint. Každá vrací nejvýše deset skupin, seřazených podle součtu událostí. Součet viditelných řádků proto nemusí odpovídat celku. Pomlčka ve skupině znamená chybějící kategorii.

Výběr se řídí `occurred_at >= now − délka_okna`; nemá samostatnou horní hranici pro budoucí čas. U seskupeného záznamu se započte jeho celý `occurrence_count`, nejde o rekonstrukci časů každého opakování. Podíl chyb jedné verze závisí i na jejím rozšíření: bez počtu aktivních instalací nelze porovnat pravděpodobnost chyby na uživatele. Obdobně výskyt u jednoho výrobce není důkazem závady výrobce.

## České popisky serverových událostí

U tří známých událostí uvidíte čitelný název **spolu s původním technickým klíčem**. Doprovodná nápověda vysvětlí význam a doporučenou kontrolu. Popisek událost nevyřešil, nezměnil počet výskytů a nepotvrdil dokončení výmazu.

| Původní klíč a zobrazený název | Význam a další kontrola |
|---|---|
| `diagnostics.purge_failed` — 🧹 Smazání diagnostiky uživatele se nepovedlo celé | Některý krok výmazu diagnostiky selhal. Správce má dohledat `step` a typ `error` v příslušné provozní diagnostice; samotný popisek neprokazuje, které záznamy zůstaly. |
| `account.files_path_unverifiable` — 📁 Server nemohl ověřit soubory účtu | Stav cesty nebo souborů se nepodařilo ověřit. Nelze tvrdit „smazáno“. Je potřeba prověřit oprávnění a připojení úložiště a navázat na postup výmazu. |
| `account.trash_unverifiable` — 🗑️ Koš smazaných účtů nejde přečíst | Koš se nepodařilo přečíst; neznamená to prázdný koš. Prověřte přístupnost a připojení příslušného úložiště; tato stránka koš sama neopravuje ani nemaže. |

Ve společných tabulkách se český doplněk přidává jen u **druhu chyby**. Samostatné serverové tabulky jej vyhledávají u svých klíčů. Neznámý klíč zůstává viditelný v původní podobě; chybějící překlad není chybějící událost. Vyhledání rozlišuje velikost písmen a po oříznutí mezer vyžaduje celý známý klíč. [Technické návaznosti](../technika/dohled-chyby-stranka.md#skupiny-a-význam-popisků) vysvětlují rozdíl mezi doplňujícím textem a skutečným sběrem.

## Typ chyby není celý původní log

Neošetřená SQLAlchemy IntegrityError se v jednom aplikačním eventu popisuje typem, názvem omezení a omezenými rámci místo původní závěrečné zprávy. Tím se nemění počty ani úspěšnost operace. Jiné typy chyb mohou mít odlišný text a traceback. Obsah agregované telemetrie není totožný se stdout nebo souborovým logem a sám nepotvrzuje sanitizaci všech provozních výstupů. [Jak správce čte tyto podklady](../provoz/logy-a-sber-chyb.md#co-znamena-omezeny-popis-integrityerror) · [Přesný serverový kontrakt](../technika/diagnostika-neosetrenych-chyb.md).

## Prázdný stav a omezení

Šablona obsahuje zvláštní text pro prázdný, ale doloženě instrumentovaný sběr. V současné větvi backendu se však mobilní kanál při nule řádků označí jako nedoložený, což přes celkovou závažnost brání nastavení `empty_but_instrumented`. Při úplně prázdných tabulkách proto očekávejte nedoložený stav; nelze slibovat zelené potvrzení nuly chyb. Rozpor je veden v pracovních nálezech.

Neznámý stav může znamenat neplatnou odpověď nebo chybu databázového dotazu. Obnovte stránku; pokud problém trvá, zkontrolujte server a přihlášení. Tato stránka nenabízí opravu, smazání chyby ani změnu souhlasu. Kopírování nebo export údajů nemění původní záznam. [Obecný CSV export](ovladani.md) slouží grafům; není exportem všech těchto tabulek.

**Kontrola:** `errors.html`, `admin_dashboard_service.get_app_errors`, `AppErrorLogRepository.totals/aggregate`, klient a registrace stránky; serverová projekce znovu ověřena 16. 10. 2026 v dokumentačním ověření s 50 syntetickými kontrolami čerstvosti a diagnostiky. Reálné logy ani pacientská diagnostika nebyly načítány.

[Datová vrstva diagnostiky](../technika/diagnostika-vymaz.md) vysvětluje, proč se liší počet řádků a výskytů, proč počet modelů zařízení není počet lidí a proč doprovodné agregované vzorky nemusí pocházet z jedné události.

## Upřesnění spolehlivosti počtů

Last_flush je poslední průchod, včetně prázdného nebo neúspěšného. Při chybě DB vybraná dávka odpadne bez navýšení dropped; nula dropped proto sama neprokazuje úplnost. Written počítá vložené/aktualizované řádky, captured výskyty a pending různé paměťové klíče. Registr scheduleru může vykázat success s processed 0 také po zachycené chybě zápisu, zatímco sběrač správně hlásí degraded.

Při současném stdout a souborovém handleru může jedna chyba běžného Python loggeru vstoupit do telemetrie dvakrát; structlog event vstoupil v izolované kontrole jednou. Porovnání četností proto vyžaduje i znalost logovací cesty. [Podrobný výklad](../technika/telemetrie-server.md) a [postup správce](../provoz/logy-a-sber-chyb.md) uvádějí ověření a jeho meze.

Původní HTML má 63 syntetických kontrol stavových větví a všech skupin. Čas posledního výskytu u jednotlivé skupiny zůstává v nápovědě jako původní text, bez pražského převodu ostatních časů stránky. [Technický výklad zobrazení](../technika/dohled-chyby-stranka.md) uvádí přesný rozsah polí a rozdíl mezi prázdnou serverovou a společnou skupinou.

[Serverový výklad počtů a stavů](../technika/dohled-server-ingest-chyby.md) vysvětluje i nedosažitelný příznak prázdného doloženého sběru a hranice náhradního rozdělení kanálů.
