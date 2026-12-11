# Společná příprava testovacích bran

[Technika](README.md) · [Plná a noční brána](../provoz/plna-brana.md) · [Reference helperů](../reference/provoz/priprava-bran.md)

Vlastník: vývoj / provoz. Platnost podle [matice vydání](../zmeny/vydani.md). Knihovna docker/_brana-spolecne.sh je sdílená mezi K2 a plnou bránou. Sama nepředstavuje spuštěnou testovací sadu. Nové dokumentační kontroly používaly její původní těla s výslovnou syntetickou náhradou infrastruktury.

## Role a spuštění

Knihovna se načítá přes source, aby funkce pracovaly v kontextu volající brány. Přímé spuštění odmítne kódem 2. Nevytváří vlastní kompletní chybový režim: očekává jej od volajícího. K2 a plná brána poté rozhodují, které testy se skutečně spustí a jak se vyhodnotí výsledek.

Názvy kontejnerů, databázové role, testovací DB i vnitřní dočasné kopie jsou pevné. Kořen repozitáře se odvozuje od umístění knihovny. Tato konfigurace popisuje konkrétní způsob provozu GlucoBite; sama není univerzálním instalátorem pro libovolnou sestavu.

| Oblast | Co příprava používá | Co se skutečně mění |
|---|---|---|
| Hostitelské repo | HEAD pro archiv, pracovní soubory pro část kontrol | Čte zdroje a kontrolní součty |
| Databázový kontejner | PostgreSQL a testovací DB | Může vytvořit testovací databázi |
| Aplikační kontejner | Běžící prostředí Pythonu | Instaluje vývojové závislosti, vytvoří kopii repa, upraví její práva a případně doplní běhové požadavky do dočasné složky |
| Testovací proces | PYTHONPATH kopie, testovací URL, dočasné uploady | Následné testy mají vlastní operace; nejsou těmito helpery provedeny |

## Databáze a závislosti

Zjištění DB je pipeline SELECT z pg_database a grep výstupu. Pokud tato pipeline uspěje se shodou, databáze se nevytváří. Jinak se zkusí CREATE DATABASE. Tato konstrukce nerozlišuje skutečnou nepřítomnost od selhání dotazu nebo přístupu. Izolovaná kontrola ukázala, že při chybě čtecího příkazu a úspěšném vytvoření může helper skončit úspěšně.

Existující databáze se tímto helperem nemaže ani nepřipravuje její schéma. Operace testovacích fixtures a migrací jsou až další vrstva. Současné používání jednoho jména testovací DB je důvodem koordinace popsané u [zámku brány](../provoz/plna-brana.md).

Seznam závislostí se kopíruje z backend/requirements-dev.txt na hostu do kontejneru. Pip běží jako root s --break-system-packages a bez cache. Následuje kontrolní import osmi jmen: pytest, pytest_timeout, aiosqlite, psycopg2, sklearn, pandas, pyarrow a jsonschema (jsonschema od commitu `ac1074fef`, 27. 10. 2026). Úspěch importu potvrzuje dostupnost tohoto vzorku, nikoli všech verzí a funkcí všech závislostí.

Příprava používá aplikační kontejner. Vývojové balíky mohou měnit jeho systémové prostředí; samostatný krok pro přímé běhové požadavky používá dočasnou složku kopie a následnou kontrolu. Přesné pořadí, omezený verzový parser a hranice popisuje [doplnění běhových závislostí](brana-behovych-zavislosti.md). Nejde o samostatný čistý testovací image ani automatický rollback prostředí.

## Kopie zdrojů a čerstvost

Dočasný cílový adresář v kontejneru se nejprve odstraní a založí znovu. Git archive HEAD pak pošle celý verzovaný obsah do docker cp přes standardní vstup. Výsledná kopie zachovává tvar kořene repozitáře: backend, mobil, Garmin, dokumenty a další verzované části. Nejde pouze o obsah backendu.

Archiv obsahuje commit HEAD, nikoli neuložené změny nebo nezverzované soubory. Toto pravidlo však není obecným filtrem citlivých údajů uvnitř již verzovaného obsahu. Záleží na tom, co commit skutečně obsahuje.

Následuje kontrola backend/main.py, čtecí a průchozí práva a odstranění __pycache__ z kopie. Chyba samotného vnitřního find úklidu se potlačuje. Zkopírovaný zdrojový strom se po skončení této knihovny nemaže; další úklid je věcí provozu.

Kontrola čerstvosti porovnává SHA-256 devíti konkrétních backendových souborů mezi hostitelským pracovním stromem a kontejnerovou kopií. Provede ji přes skutečné načtení souboru Pythonem. Neshoda zastaví přípravu kódem 2. Kontrolovaný vzorek zahrnuje izolační test, conftest, konfiguraci pytest, auditní skript, vybrané routery a autentizační službu; úplný seznam je v [referenci](../reference/provoz/priprava-bran.md).

Samostatně se hledá marker izolačního testu a očekávané soubory/adresáře Garminu, dokumentace, nginx a mobilu. Jde o kontrolu potřebné struktury a vzorku obsahu. Změna mimo tento vzorek se nemusí projevit neshodou. Nelze proto tvrdit, že helper dokazuje úplnou shodu každého pracovního souboru s testovaným commitem.

## Pošta a souborové úložiště

Příprava vyhledává v kopii konkrétní texty: přepis poštovních proměnných v conftest, jména příslušných nastavení, definici bezi_testy v routeru hlášení chyb a přesměrování UPLOAD_DIR do testovacího adresáře. Chybějící shoda končí kódem 2 před spuštěním sady.

Tyto grep kontroly samy funkce nevolají, neanalyzují pořadí jejich vykonání a nezjišťují všechny možné integrační přístupy. Přítomnost textového markeru není ekvivalentem runtime testu, že žádná cesta nemůže poslat zprávu nebo sáhnout na skutečný soubor. Příprava tím doplňuje další ochrany testovacího prostředí, nikoli nezávislý důkaz všech jejich vlastností.

## Text prostředí pro pytest

brana_env pouze vypíše shellový prefix. Obsahuje dočasný domovský adresář a uploady, zákaz tvorby Python bytecode, PYTHONPATH s kopií backendu a za ní dočasnou složkou běhových závislostí a prázdné poštovní proměnné. TEST_DATABASE_URL se skládá z databázové adresy dostupné až uvnitř kontejneru: odstraní se její poslední část za lomítkem a připojí jméno testovací databáze.

Expanze je záměrně odložená; samotné vytisknutí prefixu nepřečte skutečnou databázovou adresu. Řetězec není validátor URI a není určený k libovolnému doplňování nedůvěryhodných vstupů. V dokumentační kontrole byl porovnáván pouze jako text; nebyl vyhodnocen proti skutečnému prostředí.

Prefix předává testovací URL pro testovací konfiguraci. To, že ji jednotlivé testy skutečně používají, závisí také na conftest a testovaném kódu. Knihovna sama nemění všechny možné proměnné ostatních integrací.

## Chyby a rozsah ověření

Jednotlivé explicitní ochranné kontroly používají exit 2. Dřívější běžné chyby Dockeru, kopie nebo pip však mohou pod set-e volajícího skončit svým vlastním návratovým kódem. Nelze všechny přípravné chyby interpretovat jako přesně jeden normalizovaný status. [Plná brána a deploy](../provoz/plna-brana.md) mají navazující pravidla pro jejich zpracování.

Izolované kontroly vykonaly původní helpery, skutečné výpočty hostitelských SHA nad syntetickými soubory a jejich chybové větve. Docker a Git byly nahrazeny záznamem požadované operace a kontrolovaným výsledkem. Nebyla založena DB, nainstalován balík, kopírován skutečný commit do kontejneru ani smazán serverový adresář. Ochrany pošty a úložiště byly ověřeny jako textové podmínky přípravy, nikoli skutečným odesíláním či prací s pacientskými soubory.
