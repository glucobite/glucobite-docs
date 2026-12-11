# Grafy, mezery a export dat dohledu

[Technická příručka](README.md) · [Ovládání](../dohled/ovladani.md) · [Úplná reference](../reference/dohled/grafy.md) · [Výpočty modelových metrik](../dohled/metriky-modelu.md)

Grafy jsou vykreslením dat, která server dohledu vložil do stránky. Místní charts.js z nich připraví konfiguraci Chart.js a nabídne PNG/CSV. Nevydává další požadavky backendu, nepočítá MAE z jednotlivých glykémií a nevytváří nový vývojový verdikt. Zdrojová a provozní platnost se řídí [maticí vydání](../zmeny/vydani.md).

## Katalog grafů

| Stránka / graf | Řady a jednotky | Podklad |
|---|---|---|
| Přehled: Model A objem | Pokusy, Způsobilé, Spárované; počty pokusů | shadow-history-data: attempt_count,eligible_attempt_count,paired_count |
| Přehled: Model A kvalita | Dostupnost a pokrytí v %; MAE v mmol/l; p95 latence v ms | Stejná historie: availability_pct,interval_coverage_pct,mae_mmol,p95_latency_ms |
| Systém: Historie ingestů | Každý source_key jako samostatná řada počtu měření za den | ingest-history-data: points.reading_count |
| Účty a souhlasy: Historie účtů | Celkem, Aktivní, Souhlasy; počty podle backendové definice | accounts-history-data: total,active,consents_granted |
| Studie: Nábor studie | Sloupce nové registrace; čára zapojeno kumulativně | study-recruitment-data: registered_count,cumulative_count |
| Přehled: Overall vs rapid MAE | Dva mediány a čtyři hranice IQR; mmol/l | shadow-aggregate-history-data.series: overall/rapid_change.mae_mmol |
| Přehled: Overall vs rapid coverage | Dva mediány pokrytí intervalu v % | overall/rapid_change.interval_coverage_pct.median |
| Přehled: Overall vs rapid latence | Dva p95 v ms | overall/rapid_change.latency_ms.p95 |

Objem/kvalita jednotlivého stínového konta a agregace napříč uživateli jsou odlišné podklady. Účty označené aktivní mají význam backendového čítače, nikoli automaticky posledního přihlášení. Studie zde měří registrace, nikoli dokončení studie nebo léčebný výsledek.

Ve společném grafu Model A kvalita sdílejí procenta levou osu. MAE a p95 latence sdílejí pravou osu y1, přestože mají odlišné jednotky; skript je nenormalizuje. Výšku jejich čar proto nelze navzájem srovnávat jako tutéž veličinu. Rozlišujte název řady a jednotku, případně použijte samostatné agregované grafy. IQR řady jsou přerušované čáry, ne vyplněné pásmo.

## Kdy graf vznikne

Načtená knihovna Chart.js je podmínkou celého skriptu. Pokud chybí, nevzniknou grafy, tlačítka PNG ani aktivace CSV; serverové karty tím samy nezanikají. Ve skutečné stránce navíc šablona rozhoduje, zda vloží plátno a JSON. U běžných historií Přehledu, Systému a Účtů vyžaduje stav ok a neprázdnou řadu; Studie předává svou registrační řadu podle větve souhrnu.

Skript kontroluje existenci plátna a základní tvar pole, ne úplný kontrakt každého bodu. Syntakticky chybný JSON se změní na null. Neočekávaný bod nebo výjimka konstruktoru grafu se však dále neodchytává a může přerušit přípravu následujících grafů a aktivaci CSV. Prázdný graf proto není automaticky důkaz prázdné databáze.

## Denní osa a chybějící hodnoty

Z as_of se použije prvních deset znaků jako textové datum. Seznam dnů pokrývá první až poslední datum včetně, po UTC dnech. Popisky osy se jen zkrátí českým formátem v Europe/Prague. Časový offset původního as_of se pro zařazení dne nepřepočítává.

| Situace | Výsledek skriptu |
|---|---|
| Mezi 1. a3. říjnem chybí bod | Osa obsahuje i2. říjen, datová řada má v tomto dni null. |
| Více bodů stejného dne | Poslední položka ve vstupním poli vyhraje; nemusí mít nejpozdější hodinu. |
| Obyčejná řada obsahuje text nebo bool | values jej předá Chart.js bez vlastní číselné validace. CSV jej později vynechá. |
| Agregovaný řez má jiný stav než ok | sliceValues vrátí null, včetně stale,suppressed a not_instrumented. |
| Agregovaný řez má nečíselnou/neplatnou hodnotu | Null; přijímá jen konečné číslo. Nula a záporné číslo projdou. |
| Neplatné krajní datum | Rozsah dní může být prázdný, přestože jiný bod měl platné datum. |

Všude se nastavuje spanGaps=false. Příprava tedy žádá knihovnu, aby spojnice nepřeklenovala chybějící bod; nevyplňuje ho nulou. Žádný helper ale neurčuje příčinu mezery. Z mezery samotné nelze odlišit nevzniklé měření, nevydaný souhrn, chybu přenosu nebo zkrácení dat. Předání nastavení bylo ověřeno, samotné pixely čar zatím tímto během nikoli.

U obyčejných řad se stav jednotlivého bodu znovu nevyhodnocuje; výběr odpovědi zajišťuje předchozí klient/šablona. Agregovaná větev navíc vyžaduje ok u každého řezu. Tyto rozdíly se nesmějí shrnout jako univerzální tvrzení, že všechno ostatní vždy zaručeně odfiltruje grafový skript.

## PNG

Ke každému skutečně vytvořenému grafu se přidá Stáhnout PNG. Kliknutí získá chart.toBase64Image(image/png,1) a vyvolá prohlížečové stažení datové URL. Název se převede na malá písmena, odstraní diakritiku a oddělí části pomlčkami; například Model A objem dává model-a-objem.png. Jméno samo neobsahuje čas ani verzi zdroje.

Výsledkem má být obrázek grafu v jeho současném stavu, nikoli kopie celé stránky nebo původní datový export. Hlášení o připravení je text do přístupnostního prvku; nepotvrzuje, že uživatel soubor uložil. Případná chyba canvas nebo zamítnutí stahování nemá vlastní úplnou obsluhu v tomto skriptu.

## CSV

Tlačítko Stáhnout viditelná data CSV se aktivuje, když je zaregistrován alespoň jeden graf. Nemusí obsahovat žádný číselný bod; tehdy může výstup obsahovat jen hlavičku. Při kliknutí se vezmou aktuální chart.data všech zaregistrovaných grafů, jejich datové řady a denní popisky. Konečné číslo vytvoří řádek; null,undefined,bool,text,NaN a nekonečno se vynechají. Záporná čísla a nula se zachovají.

Formát je UTF-8 s BOM, středníky, CRLF a čtyřmi sloupci graf,datum,řada,hodnota. Každá buňka je v uvozovkách, vnitřní uvozovky se zdvojí. Hodnoty se nezaokrouhlují podle vzhledu grafu. Jméno souboru používá UTC den okamžiku exportu: v Praze po půlnoci může ještě obsahovat předchozí datum.

Export neprochází karty ani HTML tabulky. Nepřihlíží k viditelnosti řady přepnuté v legendě: syntetická kontrola potvrdila export řady s hidden=true. Věta aplikace o právě vykreslených hodnotách je proto užší než skutečný průchod dat. Pro soukromí posuzujte obsah výsledného souboru podle názvů řad; odhlášení uložený soubor neodvolá.

CSV citování chrání strukturu buněk, samo neanonymizuje text ani nemění případný úvodní znak=. Běžné názvy většiny řad jsou konstantní, ingest používá source_key. Není tím tvrzen průchod libovolného textu uživatele současnými backendovými filtry.

## Ověření a návaznosti

Celý původní charts.js prošel 95 izolovanými kontrolami v Node. Zkontrolovány konfigurace všech osmi grafů, jednotky/osové přiřazení, mezery, duplicity, typy hodnot, vznik tlačítek, CSV obsah a chybové větve. Úplná reference obsahuje 32 funkcí a callbacků s pojmenováním podle odpovědnosti.

Chart.js byla při tomto běhu výslovně nahrazena nosičem konfigurace. Stejně tak DOM, Blob, schránka stahování a object URL byly paměťové; žádný CDN ani skutečný download nebyl použit. Doklad tedy potvrzuje přípravu dat, ne kvalitu PNG, čitelnost grafu nebo podporu konkrétního prohlížeče. Syntetický CSV byl uložen jen do pracovní evidence dokumentace.

[Browserové trendy](dohled-prohlizec.md) mají odlišný postup: duplicitní dny tam zůstávají samostatnými body pro průměr. Stejný vstup tedy může být v grafu zobrazen posledním bodem dne a v trendu započten vícekrát. V obou případech jde o výklad skutečného kódu, nikoli o sjednocení nebo změnu aplikace.
