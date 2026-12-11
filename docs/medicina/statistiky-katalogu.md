# Co znamenají statistiky v katalogu

**Výpočtové identity:** `CALC-CATALOG-SUCCESS` — Podíl úspěšných mezi vyhodnocenými protokoly; `CALC-CATALOG-MIDI` — Aritmetický průměr prvních dávek a štítek podle počtu.

[Matematická příručka](README.md) · [Katalog](../uzivatel/potraviny-a-katalog.md) · [Hodnocení jídla](hodnoceni-jidla.md) · [Historie pro návrh](../technika/historie-jidla-a-nabidka.md)

Karta katalogového jídla může zobrazit počet výskytů, úspěšnost, průměr MIDI a informaci o druhém vzestupu. Všechny tyto údaje vznikají z uložených dat, ale nepoužívají stejný výběr. Zdrojem popsaného souhrnu je meal_stats v backend/routers/meals.py, čtený ze zdrojového snímku 9. října 2026. Nejde o nový dávkovací výpočet.

## Počty a úspěšnost

Server nejprve vybere aktivní katalogová jídla přihlášeného uživatele. Protokoly pak seskupí podle meal_id. occurrence_count je počet protokolů, nikoli SQL počet různých záznamů snědeného jídla. Dotaz zde nevybírá pouze nejnovější protokol pro každou událost a nepřipojuje filtr nesmazaných meal_events. Obnovované či historické protokoly se proto nesmějí bez další kontroly vydávat za počet jedinečných jídel.

| Pole | Význam | Prázdný případ |
|---|---|---|
| occurrence_count | Všechny vlastní protokoly dané katalogové identity | 0 |
| successful_count | Protokoly se success=true bez další podmínky vyhodnocení | 0 |
| evaluated_count | Protokoly s outcome_evaluated=true | 0 |
| success_rate | Úspěšné mezi vyhodnocenými dělené počtem vyhodnocených | null, pokud není co hodnotit |

Úspěšnost se zaokrouhluje na tři desetinná místa v rozsahu 0–1. Není obecně rovna successful_count / occurrence_count ani successful_count / evaluated_count: její čitatel výslovně vyžaduje současně success=true a outcome_evaluated=true. Pět úspěšných vyhodnocených protokolů a tři nevyhodnocené dávají 1,000, tedy 100 %. Nulový počet vyhodnocených znamená neznámou úspěšnost, nikoli 0 %.

Pole last_eaten se odvozuje z nejvyššího created_at protokolu a převede na kalendářní datum. V tomto dotazu to není čas snědení jídla ani výslovný převod do pacientovy časové zóny. Název pole je proto třeba číst s tímto omezením.

## Průměr MIDI a údaj o jistotě

Samostatný dotaz vybere vlastní protokoly se success=true a shared_bolus=false. Z každého vezme pouze první akci typu bolus; chybějící amount u takové akce přispěje nulou. Protokol bez bolusové akce se do dávkového seznamu nedostane. Následující výpočet již sám nevyžaduje outcome_evaluated=true.

Z nejméně tří takto vybraných hodnot se počítá běžný aritmetický průměr a zaokrouhlí na jedno desetinné místo. Při menším počtu je avg_midi=null. Štítek midi_confidence je low pro 0–2 hodnoty, medium pro 3–4 a high od pěti. Tyto hranice jsou vlastními pravidly aplikace. Nevyjadřují interval statistické spolehlivosti, rozptyl dávky ani klinicky ověřenou jistotu.

Například první dávky 2, 3 a 7 jednotek dávají průměr 4,0 a štítek medium. Pátý dostupný protokol může změnit štítek na high, i kdyby se hodnoty výrazně rozcházely. Souhrn v tomto místě nenormalizuje množství jídla, neodstraňuje odlehlé dávky a nezohledňuje aktuální IOB. Nemá se proto použít jako aktuální doporučení na pero. Výběr použitelných historických podkladů pro kalkulačku a [rozpad dávky](rozpad-historicke-davky.md) mají vlastní pravidla.

## Druhý vzestup v seznamu

Příznak z měření zde znamená, že alespoň jeden vlastní protokol pro dané meal_id má second_rise_detected=true. Nejde o nové spuštění plného detektoru nad křivkami při každém otevření katalogu.

Pokud uživatel nic nedeklaroval, zobrazený příznak vychází z tohoto měření. Výslovné uživatelské ano i ne mají přednost. Při současném ano a naměřeném příznaku je zdroj both; jinak se použije uložený zdroj nebo declared. Odpověď zachovává také samotný naměřený příznak, zdroj a uložené zpoždění. Rozdíl mezi měřením a deklarací vysvětluje [druhá dávka](druha-davka.md).

## Interpretace a ověření

Tato stránka dokumentuje implementaci a její matematiku, nikoli obecné léčebné doporučení. Počet protokolů, přesnost přenosu a klinická použitelnost jsou různé vlastnosti. Syntetické příklady nevyužívají skutečná pacientská data. Podrobná zdrojová karta je v [referenci routeru](../reference/backend/katalog-routery.md); rozsah provedených kontrol je samostatně zachycen v pracovních výsledcích.

Dne 9. října 2026 prošlo 67 izolovaných kontrol původních SQL dotazů, služeb a těla statistik na vymyšlených tabulkách SQLite v paměti. Samostatných 118 kontrol pokrývá formát a importní pravidla. Nahrazeny byly okolní závislosti; PostgreSQL, autentizace, fotografie a skutečný telefon tím ověřeny nejsou.

[Mobilní zobrazení odznaku](../technika/katalog-obrazovka.md) převádí serverový poměr na celé procento a avg_midi označuje jako Ø 1. dávka. Vlastní parser, načítání a jeho stáří jsou doloženy 70 kontrolami celého dokumentačního ověření obrazovky; nejde o dalších 70 serverových statistických testů.

## Souhrn stejných názvů v lékařském reportu

[Reportový výběr MIDI a BVI](../technika/report-souhrnne-panely.md) používá připravené otisky jídel, vlastní seskupení podle názvu a vlastní minimum tří výskytů. Nezaměňujte jej automaticky se statistikou jedné položky katalogu. BVI popisuje rozptyl absolutních dávek; dvojice průměr ± směrodatná odchylka není doporučené dávkovací rozmezí.
