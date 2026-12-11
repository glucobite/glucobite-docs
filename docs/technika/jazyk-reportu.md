# Jazyk, jednotky a porovnání v reportu

**Výpočtová identita:** `CALC-REPORT-PERIOD-DELTA` — Rozdíl dvou procentních ukazatelů, počet událostí nebo U.

[Technická příručka](README.md) · [Životní cyklus reportu](reporty.md) · [Čtení a sdílení reportu](../uzivatel/report-a-sdileni.md) · [24 symbolů implementace](../reference/backend/jazyk-reportu.md)

Veřejný report je v současné verzi vždy česky. Anglická větev je do odborné revize vypnutá společnou konstantou v reportovém routeru; podrobnosti vysvětluje [řízení přístupu a jazyka](report-vstupy.md). Následující popis rozlišuje dostupné české zobrazení a obecné překladové mechanismy, které ve zdroji zůstávají.

Report má dvě jazykové vrstvy. Krátké serverové zprávy se získávají podle pojmenovaného překladového klíče. Rozsáhlé HTML vzniká z české šablony a jeho anglická varianta se vytváří následným nahrazováním známých fragmentů. Číselné oddělovače se nastavují už během sestavování HTML. Je proto potřeba současně hlídat výpočet, formát čísla a překlad jeho okolí.

Česká zpráva pro lékaře píše (commit `98361b77b`, 20. 11. 2026) texty spisovně s diakritikou (například „Klíčové metriky“, „Lékařský souhrn“, „Čas v rozmezí“); dřív byly šablona `routers/report_html.py` i katalog `REPORT_TEXTS` v `locales/cs.py` záměrně bez háčků a čárek. Změnily se jen texty a několik překlepů (například „Nezaznamenán“); čísla, výpočty, prahy ani barvy semaforů ne. Katalog dál píše přesně tytéž věty jako šablona, takže anglická varianta vzniká stejným nahrazováním fragmentů. Hodnoty dvou starých klíčů katalogu s upozorněním v obou jazycích nově uvádějí, že GlucoBite je aplikace ve vývoji a používáte ji na vlastní odpovědnost. Vnitřní klíče kategorií příčin (například pro souvislosti hypoglykémií a vysokých hodnot) zůstávají bez diakritiky; s diakritikou je jen zobrazovaný text. Schéma cache zprávy se proto změnilo na `gb024-v26`. Zlaté soubory testu B4 (`backend/tests/golden_b4_2026_11_05/`) jsou převedené na diakritiku stejným commitem; čísla v nich zůstala. V revizi `fef5eabe5` (backend shodný s `54018eb58`) má `locales/cs.py` 3774 řádků (SHA-256 v LF `8fc9187f1feccc40466c9534b811b79844944e65308db15b1ec30e2f4605040a`) a `locales/en.py` 3582 řádků (SHA-256 v LF `a8d59bb8d0adc5472ed1c6b59dfe89152e5216eb409f7be27557821d837190f5`).

## Volba jazyka

`resolve_locale` upřednostní explicitní hodnotu od volajícího, potom první neprázdné pole profilu `locale`, `preferred_locale` nebo `language`, potom hlavičku Accept-Language a nakonec češtinu. Jde o obecný helper; konkrétní endpoint mu musí příslušné vstupy opravdu předat. Nepodporovaná neprázdná hodnota na vyšší úrovni končí českým výchozím jazykem, nikoli hledáním dalšího zdroje.

Normalizace podporuje `cs` a `en`, regionální přípony a podtržítka. Hlavička může obsahovat více jazyků s kvalitou q; vítězí nejvyšší kladné q, při rovnosti první položka. Hvězdičky a nepodporované jazyky se vynechají. Chybná kvalita znamená nulu, ale hodnota nad 1 není tímto helperem odmítnuta.

## Krátká zpráva a celé HTML

Překladač krátkých zpráv nejprve hledá klíč v cílovém jazyce a pak v češtině. Klíč neznámý v obou katalozích vyvolá chybu; stejně tak chybějící hodnota pro formátovací zástupný symbol. Dosazené hodnoty se automaticky neescapují pro HTML. Tento helper proto není bezpečnostní filtr.

V současném kódu repozitáře (změna N10 z [run5](../zmeny/vydani.md#run5-nenasazeno), nasazeného s backendem 1.53.0 1. listopadu 2026; je i v backendu 1.55.1, nasazeném 12. listopadu 2026, [evidence vydání](../zmeny/vydani.md)) píše čeština v textech karty dávky a korekce (klíče `bolus.*` a `korekce.*`) desetinnou čárku: místo „Dávka omezena na 4.0 U“ vrátí server „Dávka omezena na 4,0 U“. Překladač u těchto klíčů obalí čísla tak, že formát (počet míst, zaokrouhlení) zůstane a změní se jen oddělovač. Od změny NAL-4 (`c297cf509`, backend 1.54.0 ze 4. listopadu 2026) platí totéž i pro české texty klíčů `report.*`. Dvě pevná čísla v české šabloně jsou přepsaná ručně („CGM < 3,9 mmol/L“, „o 0,5 U“). Angličtina a všechny číselné údaje odpovědi (dávka, `limits`, `breakdown`, JSON) zůstávají s tečkou; jde jen o zobrazení. Server zná jen `cs` a `en`: slovenština v profilu (`user_profiles.locale`) nebo jako jediný jazyk hlavičky Accept-Language skončí jako čeština s čárkou; bez jazyka v profilu a se záložní angličtinou v hlavičce vrátí server angličtinu s tečkou. Čárku nedostane text, který volající předá už jako hotový řetězec; to je případ upozornění N3 při korekci.

HTML lokalizace v češtině vrátí vstup beze změny. V angličtině nahrazuje společné katalogové fragmenty od nejdelších. Hranice brání například tomu, aby překlad krátkého slova poškodil delší slovo. U víceslovných frází mohou přímo přiléhat číslice. Doplňková náhrada řeší text typu „4 z 20“ i s některými vloženými značkami.

Náhrady probíhají nad celým řetězcem, tedy i nad atributy značek; nejde o průchod DOM. Doslovné HTML entity jsou součástí klíče. Nový popisek musí mít odpovídající zdrojový i cílový fragment. Samotná přítomnost anglického klíče nezaručuje, že se přeloží jinak sestavená česká věta.

Anglický průchod vloží meta značku verze textu za první přesné `<head>`. Český průchod ji nevkládá. Aktuální konstanta obou katalogů je stále `2026-07-p05.v1`, i když texty byly později změněny. Pro přesnou reprodukci je potřeba i revize kódu a obsahový otisk katalogu.

## Co znamená rozdíl oproti předchozímu období

TIR, TBR a GMI jsou zde hodnoty vyjádřené v procentech. Odečtení dvou takových hodnot je uvedeno v **procentních bodech**. Například z 70,0 % na 72,3 % vznikne `+2,3 p. b.`; neaktivní anglická překladová větev používá `+2.3 pp`. Nejde o relativní procentní změnu vůči původní hodnotě.

| Ukazatel | Zobrazení rozdílu | Podmínka porovnání |
|---|---|---|
| TIR | Procentní body, jedno desetinné místo | Předchozí hranice rozmezí musejí být číselné a každá se od aktuální lišit o méně než 0,05 mmol/l. |
| TBR | Procentní body, jedno desetinné místo | Předchozí metadata musejí označovat kumulativní podíl pod 3,9 (`lt_3_9_cumulative`). |
| GMI | Procentní body, jedno desetinné místo | Aktuální GMI musí být způsobilé k číselnému zobrazení a předchozí GMI číselné; nedostatek podkladů má vlastní text. |
| Počet hypoglykémií | Celý počet bez procentní jednotky | Dostupná předchozí hodnota; práh zobrazení rozdílu je 1. |
| Průměrné TDD | Jednotky U | Dostupná předchozí hodnota; práh zobrazení rozdílu je 1 U. |

Rozdíl menší než 0,5 u první trojice se slovně shrne jako „beze změny“. Přesných 0,5 už zobrazí šipku a číslo. Jde o pravidlo zobrazení aplikace, nikoli o ověřenou hranici klinické významnosti. Chybějící předchozí hodnota zobrazí pomlčku; jiná definice TIR/TBR má zvláštní oznámení o nesrovnatelném měřítku. Celá sekce navíc závisí na dostupnosti předchozího období.

Šipka nahoru či dolů ukazuje pouze směr. Oba směry mají stejnou neutrální barvu. Historický parametr `higher_better` už barvu neřídí. Porovnání neříká, že například pokles TDD je sám o sobě žádoucí.

## Noci a zdroje dat

Pro jednotku `noci` skládá štítek zdroje i přehled zdrojů počet s nedělitelnou mezerou a správným tvarem: „1 noc“, „2 noci“, „14 nocí“. Neaktivní anglická lokalizace obsahuje night/nights. Pomocník vrací i pravou závorku; nevrací samotný počet. Jednotky d a x touto novou větví neprocházejí.

Oprava textu nemění výběr nocí. Rozdíl mezi uzavřeným obdobím přehledu a počtem podkladů konkrétní analýzy nadále vysvětluje [životní cyklus reportu](reporty.md). Správně skloňovaná jednotka není důkaz, že dvě různé sekce mají stejné časové okno.

## Souvislost a oslovení

Šest dotčených tištěných míst používá „souvislost (r)“ a anglicky „association (r)“: metodika Oury, hluboký spánek a ranní vzestup, text stresu bez dat, text spánku bez dat, stravovací okno a popis stresové analýzy. Změna označení nezměnila Pearsonův výpočet a sama nedoplnila interval nejistoty do analýzy stravovacího okna. Starší technické klíče mohou v katalogu stále existovat.

České věty dotčené úpravou R2-d vykají. Například interpretace kroků mluví o glykémii „ve vašich datech“ a výslovně rozlišuje souvislost od příčiny. Její helper pouze vybere text podle r; sám nepočítá statistický test ani interval. Proto jeho prostřední věta „Bez významné korelace“ nemá být vydávána za samostatně provedený test statistické významnosti.

## Platnost a ověření

K 20. říjnu bylo posledním doloženým nasazením backendu 1.43.0 z 19. října; oba reportové zdroje byly tehdy byteově porovnány s revizí uvedenou u tohoto nasazení a shodovaly se. Backend 1.55.1 byl nasazen 12. listopadu 2026 v 07:31 (revize `d240ba394`; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 96), naposledy je doložen backend 1.56.0 od 18. listopadu 2026 v 09:33 (revize `1dae80729`, řádek 99). Reportová cache je v obou revizích `gb024-v25`; byteové porovnání reportových zdrojů s nimi se neopakovalo. Nejde o nové čtení živého serveru ani čtenářské převzetí PDF/HTML. Původní pravidla popisků zůstávají zachovaná; veřejná anglická cesta je nyní vypnutá. Časová osa starších úprav je v pracovní evidenci. [Evidence současného reportu](report-cache.md) a [release matrix](../zmeny/vydani.md).

Provedeno **79 kontrol** původních funkcí na smyšlených číslech a řetězcích: celý modul i18n, aktuální doslovné katalogy, šest pomocníků HTML a interpretace kroků. Ověření neotevíralo skutečný report ani pacientská data; celý renderer, PDF, prohlížeč a nasazení tím ověřeny nejsou. Podmínky porovnání a obě místa popisku nocí byly navíc zkontrolovány v kódu. U helperů je zdokumentováno také chování NaN/nekonečna; jejich ošetření musí zajistit volající.

**Identita:** TECH-REPORT-LANGUAGE. **Vlastník oblasti:** backend / reporty. **Implementace:** `backend/utils/i18n.py`, vybrané části `backend/routers/report_html.py`, `backend/routers/export_report.py`, katalogy `backend/locales/cs.py` a `en.py`.

[Podrobné číselné a významové helpery](report-popisky.md) doplňují skutečný ContextVar a jeho obnovu, oddělovače tisíců, meze volitelné přesnosti, pravidla oříznutí tabulek a zachování neznámého údaje. Nejde o nový medicínský výpočet.

Doplnění ověření současného veřejného jazyka: 43 kontrol původních těl helperů a tří handlerů potvrzuje češtinu před i po ověření tokenu, čekání, chyby a návod k tisku. Neaktivní anglická větev byla zkoušena pouze dočasným přepnutím konstanty v izolované paměti; nevydává se za odborně schválenou ani uživatelsky dostupnou.
