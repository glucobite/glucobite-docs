# Co ověřují serverové testy U12

[Vývoj](README.md) · [Reference všech definic](../reference/testy/backend-u12.md) · [Evidence ověření](overeni-dokumentace.md)

Pět původních modulů U12 má společně 122 vlastních definic. V této kapitole jsou přezkoumány proti zdroji, včetně pomocných session, HTTP náhrad, callbacků a testů. Původní statický přezkum nebyl spuštěním celého testovacího projektu; čtyři testová těla hledání byla později přímo vykonána s výslovným RAM okolím podle níže odkazovaného aktuálního dokladu. Samostatně vykonané původní aplikační funkce mají vlastní výsledky v odkazovaných tematických kapitolách; jejich úspěch automaticky neznamená úspěch celého původního pytest souboru.

| Skupina | Co požadují původní testy | Co z nich nelze odvodit |
|---|---|---|
| Návrh s chybným ID jídla | Neexistující/cizí ID má 200, varování a NULL vazbu; vlastní ID zůstává; po odstranění volatilních polí stejná odpověď jako meal_id0 | Nezávislou správnost výpočtu dávky nebo splnění všech mezí izolace účtů |
| Nedostupný OFF | Timeout a 503 nesou off_unavailable; vlastní limiter nese off_rate_limited. Prázdný úspěch zachová původní tvar | HTTP status z přímého volání handleru, reálný přenos ani všechny katalogové cache |
| Souhlasy při startu | Soulad je no-op, chybějící katalog se doplní, změněný hash se nepřepisuje, chyba/timeout mají stavový výsledek | Skutečné migrace a upsert, úplný čas startupu nebo ochranu vyšší aktivní verze |
| Podmíněná Oura | Nepřipojení, pětiminutová čerstvost,25min stáří, prázdná paměť, chyba/rollback a struktura registrace | Skutečné přihlášení, HTTP 200 celého požadavku, cloud nebo přesnou 20min hranici |
| Rychlejší Oura smyčka | Třináct tiků, okna 2/7d, cooldown 20min a1h default, force, evidence souhlasu, četnost watchdogu | Maximální prodlevu v provozu, obsazený zámek, reálnou délku práce nebo veškeré tranzitivní účinky |

## Náhrady prostředí jsou součástí významu testu

Testy návrhu jídla používají client, auth_headers, db a test_user z okolních fixture. Jejich helpery skutečně požadují vložení profilu, druhého účtu, kategorií a jídel a čtou uloženou vazbu návrhu. Bez ověření prostředí se nejedná o čistě čtecí scénář. V rámci dokumentace nebyly tyto fixture ani conftest spuštěny.

Ostatní čtyři soubory deklarují několik testových proměnných prostředí přes setdefault. To ponechá již existující hodnotu beze změny a samo nezaručuje oddělení od okolní konfigurace. Následují normální importy služeb; jejich uvedený samostatný příkaz není automatickým důkazem bezpečné izolace. Dokumentační kontroly proto používaly oddělené výběry původních těl s výslovnými náhradami.

Fake session obvykle ignoruje SQL a vrací předem připravené řádky. Takový test může prověřit větvení volajícího, ale nemůže potvrdit skutečný filtr uživatele, is_active, expirace nebo chování databázového rollbacku. Souhlasová fixture dokonce nahrazuje celý upsert prostým přepsáním seznamu očekávanými řádky; nepokrývá tím jeho skutečná pravidla zachování existujících verzí.

## Číst tvrzení přesně podle assertů

Test pojmenovaný „chyba je 200“ u Oury volá handler přímo a porovnává slovník. Důkaz HTTP odpovědi musí doplnit skutečná ASGI/HTTP kontrola se všemi relevantními dependency. Test „nejpozději po 30 minutách“ nahrazuje práci i čekání okamžitými funkcemi a kontroluje požadovanou prodlevu; skutečná smyčka čeká až po dokončení práce. Test „nečitelný JSON“ předává syntetický dict bez locales, nepoškozený soubor. Testy zdrojových řetězců potvrzují přítomnost či absenci textu; nevykonávají dotčený průchod.

Historické komentáře „dnes padá“ zachycují stav před opravou. V čistopisu nejsou vydávány za aktuální neúspěšný výsledek. Každá definice v [referenci](../reference/testy/backend-u12.md) uvádí konkrétní očekávání, použitou náhradu a omezení.

## Návaznosti na doložené chování

- [Bolus router a validace jídla](../technika/bolus-router.md) a [kalkulačka](../api/kalkulacka.md).
- [Hledání potravin v telefonu](../technika/hledani-potravin-mobil.md) a [API potravin](../api/operace/foods.md).
- [Souhlasy při startu](../provoz/souhlasy-pri-startu.md), včetně nalezeného souběhu chybějící a vyšší aktivní verze.
- [Oura synchronizace](../technika/oura-synchronizace.md) a [podmíněný endpoint](../api/oura-synchronizace.md).
- [Původ souhrnu API](../api/puvod-kontraktu.md), který odděluje registraci signatur od provedení handleru.
