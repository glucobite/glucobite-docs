# Neošetřená chyba: text, rámce a provozní log

[Provoz logů](../provoz/logy-a-sber-chyb.md) · [Serverový sběrač](telemetrie-server.md) · [Redakce URL](redakce-access-url.md) · [Reference handleru](../reference/backend/zivotni-cyklus.md#symbol-c9cc49a516e4c633) · [Dohled](../dohled/chyby.md)

Serverový handler neošetřené výjimky připraví event unhandled_exception a potom obecnou odpověď 500. Popis výjimky má dvě větve. Změna se vztahuje k tomuto jednomu eventu; nepředstavuje plošný filtr všech výstupů serveru. Nasazení konkrétního kódu sleduje [matice vydání](../zmeny/vydani.md).

## Jaká pole vznikají

| Vstup | Pole připravená helperem | Co se tím neprokazuje |
|---|---|---|
| Skutečný SQLAlchemy IntegrityError nebo jeho podtřída | error: název typu a constraint nebo unknown; error_type; constraint; exception s posledními 12 formátovanými položkami tracebacku a závěrem `<hidden — R2-8>` | Oprava databáze, bezpečnost jiných logových cest nebo obsah všech zdrojových řádků |
| Ostatní typ výjimky | error=str(exc), error_type a exc_info=True pro běžné formátování tracebacku | Odstranění citlivého obsahu celého textu nebo řetězce příčin |

Rozhoduje isinstance vůči importovanému SQLAlchemy typu. Jiná výjimka se stejným názvem třídy není touto větví automaticky chráněna. Posledních 12 položek není 12 fyzických řádků ani pevný délkový limit. Formátované rámce mohou obsahovat cesty a zdrojové řádky; do zvláštního pole se však nepřipojuje původní závěrečný text výjimky nebo celý řetězec jejích příčin.

Handler vedle těchto polí přidává metodu, status_code 500, app_version z existujícího header helperu a cestu přes redact_url_path. Čte request.url.path, tedy bez query. Redakce cesty sama neupravuje error nebo exception. Pokud příprava a logger proběhnou, klient dostane JSON s obecnou interní chybou; tato funkce do něj nevkládá SQL nebo traceback. Neprovádí rollback ani pokus operaci zopakovat.

## Odkud se vezme název omezení

_nazev_constraintu prochází exc, exc.orig a příčinu orig. První neprázdný String constraint_name vrátí zkrácený na 63 znaků. Tato atributová větev nemá kontrolu abecedy nebo citlivosti obsahu. Nejde o dotaz do databázového schématu a nepřevádí libovolnou hodnotu na bezpečný identifikátor.

Teprve bez takového atributu zkusí regex nad str(exc). Hledá přesné malé constraint, mezeru a dvojité uvozovky s 1–63 znaky A–Z, a–z, číslicemi nebo podtržítkem. Hledání rozlišuje velikost písmen. Tato fallback větev chrání str/search pomocí catch Exception; předchozí přístupy k atributům zůstávají mimo něj. Popisový helper a handler nemají obecný catch kolem všech těchto kroků. Není tedy pravda, že zvláštní větev str(exc) nikdy ani nevyvolá; nepřebírá jeho celý výsledek do pole error.

## Co mění hide_parameters

Asynchronní engine v database.py se vytváří s doslovným hide_parameters=True. Není to nové Settings pole ani samostatná proměnná prostředí. SQLAlchemy při svém formátování tímto přepíná oddělený výpis SQL parametrů na značku o jejich skrytí. Parametry a orig zůstávají atributy objektu; volba nemaže SQL statement, vlastní text zprávy nebo všechny informace původního driveru. Nezasahuje do samotného obsahu dotazu nebo DB transakce.

Toto knihovní nastavení a zvláštní logovací helper jsou dvě obrany s různým dosahem. Nelze z nich odvodit, že je bezpečné zveřejnit libovolný str(exc), celý traceback nebo celý provozní soubor. Také se tím netvrdí obsah chyb jiných loggerů či frameworkového výpisu; tyto cesty se musejí posuzovat samostatně. Samotná připomínka takové možné cesty není pozorovaný únik nebo nový prokázaný provozní incident.

## Provozní log a databázová telemetrie

Setup_logging předává event přes formátování výjimky a telemetry_processor. Ten může vytvořit samostatnou paměťovou kopii pro app_error_log, ale vrací původní event beze změny. Obsahová redakce telemetrie proto není obsahovou redakcí původního stdout nebo rotujícího souboru.

Pro nový telemetrický klíč se message, stack a context redigují a omezují na 600, 4000 a 300 znaků. Stack před redakcí používá nejvýše prvních 8000 znaků vstupu. Kontext navíc povoluje jen známé skalární klíče, jednotlivě do 120 znaků. Klíč constraint na tomto seznamu není, a proto se neuchová jako samostatná kontextová položka; název přesto může zůstat v error, který se stává zprávou a prochází textovou redakcí. Opakování stejného klíče zachovává první detail, takže poslední text nemusí nahradit starší zprávu.

Sběr má přepínače, filtry šumu, omezený paměťový buffer a následný flush. Jeden logger event proto není potvrzením trvalého DB řádku a prázdný přehled není potvrzením bezchybného provozu. Tyto mechanismy podrobně rozlišuje [telemetrický průchod](telemetrie-server.md).

## Start serveru

Start nejprve nastaví logging a potom instaluje dosavadní access-log redakci. Vybrané zachycené chyby úložiště, vendorovaných knihoven, souhlasů a spouštění schedulerů logují název třídy výjimky. Nový popisový helper se v těchto startup větvích nevolá. Nastavení loggerů httpx/httpcore a access filtr jsou další samostatné mechanismy; jejich přítomnost není důkazem úspěšného startu nebo plošné redakce všech následných tracebacků.

Při předávání diagnostiky rozlišujte čas, event a typ od volného textu a posuzujte skutečný kanál. Tato dokumentace nevyžaduje vyvolání chyby, otevření citlivých logů nebo pokus o opravný zásah. [Postup správce](../provoz/logy-a-sber-chyb.md) vede od stavu sběru k jednotlivým podkladům.
