# Doplnění rozpadu dávek do starší historie

[Provozní příručka](README.md) · [Matematika rozpadu](../medicina/rozpad-historicke-davky.md) · [Vznik protokolu](../technika/protokol-jidla.md) · [Reference devíti symbolů](../reference/backend/skript-rozpadu.md)

Skript `backend/scripts/prestavba_rozpadu_historie.py` doplňuje sedm polí rozpadu první vlastní dávky v existujících protokolech jídel. Potom po jednotlivých katalogových jídlech porovná průměr celých prvních dávek s novým mediánem části připadající na jídlo. Je určen pro jednorázovou provozní práci nad historií, kterou již obsahuje databáze.

Nezakládá novou dávku, nepřestavuje akce protokolu ani jeho vyhodnocení a sám nezapíná alternativní základ návrhu. To je jiná práce než [úplná přestavba historie jídel](prestavba-historie-jidel.md). Aktuální využití rozpadu a B+ popisuje [matematická kapitola](../medicina/rozpad-historicke-davky.md).

## Vstupy a rozsah změny

Databáze musí mít sloupce zavedené migrací 0098. Samotná migrace starou historii automaticky nedoplní. Skript při běžném importu registruje všechny modely aplikace, protože neúplná registrace by mohla rozbít ORM vazby. V tomto dokumentačním běhu se tento import ani připojení k aplikaci neprováděly.

Bez omezení uživatelů si vybere všechny různé neprázdné user_id z protokolů. Volba `--uzivatel ID` může být opakovaná; nededuplikuje ID a nevyžaduje kladné číslo. Pro vybraného uživatele spojí protokoly s nesmazanými událostmi jídel a vezme vždy nejnovější protokol události, určený nejvyšším ID. Rozpad se může doplnit i protokolu, který zatím není úspěšně vyhodnocený.

Služba načte první vlastní dávku a použije zaznamenané podmínky protokolu: glykémii před jídlem, IOB, trend a rychlost trendu. Výpočet je stejná služba jako při vytváření protokolu. Výsledek se zapíše do `meal_part_u`, `correction_part_u`, `iob_part_u`, `trend_part_u`, `split_source`, `split_isf` a `split_target`. Pokud vhodná vlastní dávka chybí, všech sedm polí se nastaví na NULL; tím se odstraní i případný dřívější rozpad.

## Nanečisto a zápis

| Volba | Výsledek |
|---|---|
| Bez přepínače nebo `--dry-run` | Výpočty a nastavování polí proběhnou v session, na konci wrapper vrátí transakci. |
| `--apply` | Po návratu jádra wrapper potvrdí transakci a vypíše ZAPSÁNO. |
| `--apply --dry-run` současně | Parser oznámí konflikt a vrátí 2 bez spuštění jádra. |

Projekt určuje skutečné spuštění majiteli při nasazení. Před takovým zásahem musí mít správce ověřenou cílovou databázi a obnovitelnou [zálohu](zalohy.md). Dokumentační kontrola nenahrazuje provozní souhlas ani doklad uskutečněného běhu.

Při posuzování připraveného běhu nejprve zkontrolujte výsledek nanečisto: rozsah uživatelů, počet protokolů, zdroje rozpadu a zejména chyby. Teprve konkrétní vyhodnocený výpis může být podkladem pro rozhodnutí majitele o zápisu. Po případném skutečném zápisu je potřeba samostatně ověřit uložená pole a zaznamenat použitou revizi, režim, čas, počty a chyby. Žádný takový zápis tato dokumentace nově nedokládá.

## Co se děje při chybě

Načtení první dávky a výpočet jednoho rozpadu jsou uvnitř vnořené transakce. Samotné nastavení sedmi polí následuje až po opuštění tohoto bloku. Chyba zachycená u protokolu zvýší `chyb`, vypíše varování a nechá zpracování pokračovat. Na konci se provede flush všech zbývajících změn.

**Nenulové `chyb` samo nezakazuje commit.** Režim `--apply` může uložit úspěšnou část, napsat ZAPSÁNO a vrátit kód 0, i když některý protokol selhal. Hlavičku skriptu o jedné transakci nelze číst jako záruku úspěchu každého vybraného protokolu. Toto chování bylo potvrzeno původní orchestrací s náhradním transakčním záznamníkem a je vedeno jako FIND-D3-194.

Chyba mimo zachycenou per-protokolovou větev, například při závěrečném flush, souhrnu nebo commitu, vede ve wrapperu k rollbacku a znovuvyvolání výjimky. Uvolnění enginu je napsané až za tímto blokem; při propagované výjimce se na něj nedojde. Skutečné chování databáze při souběhu či po chybě ORM nebylo tímto izolovaným ověřením zkoušeno.

## Jak číst souhrn po jídlech

Pro srovnávací tabulku se z protokolů vyberou jen vyhodnocené úspěchy bez sdíleného bolusu s katalogovým meal_id. Opět se použije nejnovější protokol každé události. Z nich se pro každé katalogové jídlo vezme nejvýše 30 nejnovějších s vlastní dávkou.

| Sloupec | Význam |
|---|---|
| Podání | Počet vybraných protokolů s vlastní dávkou před vyřazením některých jídelních složek z nového mediánu. |
| Dnes průměr | Průměr prvních vlastních dávek přepočtených na katalogovou porci. |
| Nový medián | Medián jídelních složek po normalizaci porce a pravidlech vyřazení popsaných v matematické kapitole. |
| Vyřazeno | Počet číselných jídelních složek nepoužitých v novém základu, nikoli počet odmítnutých databázových zápisů. |
| Bez rozpadu | Počet chybějících složek vrácený mediánovým helperem; má níže uvedený okraj. |

Tabulka nerozděluje protokoly podle aktuální skupiny IOB. Proto se její číslo může lišit od konkrétní nabídky „Z historie“, i když jsou obě vypočtena ze stejné databáze. Výběr nezavádí ani nové minimální množství úspěšných podání pro nabídku návrhu. Chybějící položka katalogu dostane náhradní název a neznámou porci.

**Jestliže chybí rozpad u všech vybraných podání, mediánový helper vrátí None a souhrn ztratí počet chybějících hodnot.** Výpis pak ukáže prázdný nový medián, ale `bez rozpadu = 0`. Příklad se dvěma podáními bez rozpadu byl ověřen původními čistými helpery; jde o FIND-D3-193. Tento sloupec proto sám nestačí jako kontrola úplnosti doplnění. Při směsi známých a chybějících rozpadů se počet uchovává.

## Platnost a důkazy

Skript vznikl v commitu `ea646d0b` z 2. října 2026 spolu s B3/B30.1 a migrací 0098. Aktuální tělo má všech devět symbolů popsáno v referenci. Prošlo **54 izolovaných kontrol** původních funkcí a vybraných navazujících helperů. SQLAlchemy dotazy byly skutečně sestaveny nad minimálními modely, ale nebyly vykonány; jejich odpovědi, session, savepointy, commit, rollback, engine a načtení dávky/rozpadu byly výslovné náhrady. Testování nepoužilo skutečné záznamy ani produkční konfiguraci.

**Identita:** OPS-HISTORY-SPLIT. **Vlastník:** správce backendu / majitel nasazení. **Stav:** kód a izolované chování doloženy; skutečná provozní přestavba v tomto běhu neprovedena.
