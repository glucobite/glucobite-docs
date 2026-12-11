# Reference serverových testů darování a historie

Zde jsou všechny vlastní definice šestnácti testových modulů. Začněte [vývojovou příručkou](../../../vyvoj/testy-darovani-a-historie.md), která vysvětluje společné prostředí a meze výsledků. Karty potom umožňují dohledat konkrétní helper, fixture, test nebo vnořenou náhradu. Aktuální rozšíření vysvětluje také [příručka schránky, profilu a účtu](../../../vyvoj/testy-f9-schranka-profil-ucet.md).

## Jak číst kartu

Každá definice má osm samostatných významových částí: účel, vstupy, výstup, postup, účinky, chyby, volající a životní cyklus. Rozsah zdroje, prototyp, dekorátory a hash segmentu určují, ke kterému kódu výklad patří. Výsledek skutečného testového běhu v této dokumentaci není. Deklarovaná parametrizace může vyrobit více případů nebo žádný; počet karet proto není počet zelených testů.

## Moduly

| Modul | Vlastní definice | Deklarace |
|---|---:|---:|
| [Závislosti serverové brány](brana-zavislosti-2026-10-24.md) | 28 | 5 |
| [Úplnost allowlistu darování](f9-allowlist-uplnost-2026-10-23.md) | 10 | 3 |
| [API darování, balíček a výmaz](f9-api-darovani-2026-10-23.md) | 21 | 1 |
| [Obsah a šifrování balíčku](f9-balicek-2026-10-23.md) | 17 | 7 |
| [Vypnuté darování, příjemci a limity](f9-dormant-2026-10-23.md) | 21 | 0 |
| [Ochrana nezměněnosti matematiky](f9-nesaha-na-matematiku-2026-10-23.md) | 2 | 2 |
| [Pseudonymizace času a identifikátorů](f9-pseudonymizace-2026-10-23.md) | 8 | 3 |
| [Účel data_donation a jeho brána](f9-souhlas-darovani-2026-10-23.md) | 17 | 1 |
| [Historie parametrů K9](k9-historie-parametru-2026-10-23.md) | 21 | 1 |
| [Celá izolace uživatelských účtů](multiuser-isolation.md) | 53 | 9 |
| [Registr souhlasů a textové pojistky](souhlas-slibuje-jen-to-co-kod-dela-2026-09-11.md) | 14 | 6 |
| [Schránka, profil a účet](f9s-schranka-2026-10-25.md) | 103 | 7 |
| [Darování naostro bez klíče (RUN9)](run9-darovani-naostro-2026-11-09.md) | 37 | 0 |
| [Izolace darování v plné bráně G5](g5-izolace-darovani-2026-11-12.md) | 2 | 0 |
| [Texty darování a správce z konfigurace (F0)](f0-texty-darovani-a-spravce-2026-11-03.md) | 6 | 3 |
| [Strážce slabých tajemství pro heslo databáze a klíč dohledu (RUN7-ROT)](run7-rot-strazce-tajemstvi-2026-11-05.md) | 7 | 3 |
| **Celkem** | **367** | **51** |

Modul RUN7-ROT s darováním nesouvisí. Hlídá strážce slabých tajemství v konfiguraci serveru a je zde zařazen jako další datovaný serverový test.

## Společná hranice prostředí

Session autouse `setup_schema` z backendového conftest připravuje a maže testové schéma i pro některá těla bez vlastní DB operace. Filtr markerů toto sám nevypne. Spuštění vyžaduje samostatně ověřenou postradatelnou testovou DB. Zdrojová dokumentace žádný pytest, conftest import ani DB připojení neprovedla.

API případy používají testového klienta aplikace; schránkové scénáře navíc MockTransport a paměťovou náhradu přijímače; scénář celé cesty RUN9 spouští přes `node` místní schránku na `127.0.0.1`. Testový klíč, falešná age obálka a dummy connection nejsou provozní údaje. Ready/sent, úspěch náhradního PUT a lokální úklid neprokazují vyzvednutí výzkumníkem nebo smazání všech kopií. Modul schránky, profilu a účtu má sedm deklarací; další zaznamenaný zápis do existujícího dict není osmým polem.

## Co ponechat oddělené

- Uložený zdroj a jeho aktuální statický kontrakt.
- Historický commit a jeho tehdejší tvrzení o běhu.
- Datovaný doklad nasazení či buildu.
- Případné budoucí vykonání testů v izolovaném prostředí.

Tyto vrstvy mají odlišné důkazy. Přehled vydání vede [poslední doložené verze](../../../zmeny/vydani.md).
