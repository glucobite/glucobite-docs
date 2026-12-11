# Z čeho se sestavuje protokol jídla

[Technická příručka](README.md) · [Hodnocení výsledku](../medicina/hodnoceni-jidla.md) · [Druhá dávka](../medicina/druha-davka.md) · [Přestavba](prestavba-historie-jidel.md) · [Reference](../reference/backend/protokoly-jidel.md)

`MealProtocol` je serverový odvozený příběh jedné jídelní události. Obsahuje kontext před jídlem, seřazené akce, vazbu na katalogové jídlo a pozdější výsledek. Založení protokolu ještě neznamená, že byla glykémie vyhodnocena nebo že je záznam použitelný pro návrh z historie.

## Pořadí sestavení

`build_protocol` nejprve získá transakční zámek pro `meal_event_id`, potom načte jídlo s filtrem účtu a obnovou hodnot již načteného ORM objektu. Chybějící jídlo vrátí jako `None`. Smazanému jídlu nový protokol nezaloží; všechny jeho vlastní existující protokoly odpojí od katalogu a označí nehodnotitelně s prázdnými výsledkovými metrikami. Jsou-li takové řádky nalezeny, uloží je.

U živého jídla shromáždí následující kontext:

| Pole | Výběr a význam |
|---|---|
| `cgm_before` | Nejbližší hodnota účtu v ±7,5 minuty, zaokrouhlená na desetinu; tento konkrétní dotaz nevyřazuje ruční, kalibrační, smazané nebo kvalitativně vyloučené body |
| Trend | Reálné CGM −25 až +7,5 minuty; pro předjídelní trend jen body do času jídla. Přednost má preferovaný zastoupený zdroj, jinak nejvíce bodů a stabilní ID |
| `iob_before` | Nejbližší bod IOB timeline v −15 až +5 minutách, případně výpočet přímo z dávek |
| Garmin kontext | Nejbližší stress, tep, body battery a kroky v ±15 minutách; chyby této volitelné části se zachytí |
| Čas od posledního jídla | Poslední předchozí nesmazané jídlo stejného účtu, rozdíl v hodinách na jednu desetinu |
| Sdílený bolus | Přítomnost jiného nesmazaného jídla v ±15 minutách, bez požadavku na doloženou společnou dávku |

Přesnost slov „před jídlem“ má tedy implementační meze: nejbližší CGM, IOB a Garmin kontext mohou pocházet i z několika minut po jídle. Naproti tomu trend používá jen časy do jídla. Výběr CGM pro pozdější úspěch je přísnější a je popsán samostatně v [hodnocení jídla](../medicina/hodnoceni-jidla.md).

Uložené `cgm_before` se proto nesmí automaticky chápat jako poslední platné senzorové měření. Při přestavbě může časově bližší smazaný nebo ruční bod předstihnout nesmazaný CGM bod. Výběr z libovolného zdroje je záměrně zachován pravidlem V3-D kvůli historické cestě druhých dávek pizza efektu (O94 B) a záložní hodnotě druhého vzestupu. Doložený otevřený nález a plán po 31. říjnu se týká pouze chybějícího filtru is_deleted; nepředstavuje požadavek zavést filtr zdroje. Zobrazení ruční glykémie v Deníku tento dotaz nemění. Připravený Deník zatím úpravu ani mazání ručního měření nenabízí.

## IOB bez vlastní jídelní dávky

Pokud timeline není dostupná, přepočítá se IOB v čase jídla z dávek podle účinných osobních parametrů. Stejný postup se použije, pokud existuje vlastní nesmazaná dávka bez prostřiku podaná nejpozději v čase vybraného bodu timeline. Není tedy prováděn prostý odečet vlastní dávky od potenciálně neaktuální timeline.

Přímý výběr zahrnuje dávky účtu od nejdelší osobní DIA před jídlem až do času jídla, včetně mezí, bez smazaných a prostřiků. Vyloučí vazbu na právě zpracované jídlo. Typ inzulinu v tomto dotazu není dodatečně omezen; skutečný výpočet a subtype řeší společná [služba IOB](iob-timeline.md). Perové subtype mapování doplní podle inzulinového jména.

IOB skupina je `low` pod 0,5 U, `medium` od 0,5 do méně než 2,0 U a `high` od 2,0 U. Chybějící IOB dává chybějící skupinu; nula je platná hodnota skupiny `low`.

## Akce a vazby

Builder ukládá akce v okně −90 až +240 minut. Rychlé dávky vyžadují `rapid`, nesmazaný stav a výslovné `is_prime=False`. Časy dávky zaokrouhluje na celé minutové offsety, množství na desetiny U. Vazbu označuje:

- `this_meal`: dávka je přiřazena k právě zpracovanému jídlu;
- `other_meal`: má neprázdnou vazbu na jiné jídlo;
- `unlinked`: není přiřazena.

Je-li přítomna odpověď `pizza_label` ano/ne, přenese ji do akce. Dále přidá samotné jídlo s absolutní `portion_value` a názvem a nesmazané rescue události stejného okna. U rescue je zapsána částka a jednotka; nulová částka se touto konkrétní větví převede na `None`. Nakonec akce seřadí podle zaokrouhleného offsetu, při rovnosti zachová pořadí vkládání.

`davky_k_jidlu` následně přijímá jen akce `bolus` s `linked_to='this_meal'`. Nevybírá náhradní první dávku z časového okna. Samotný helper spoléhá na filtr prostřiků při tvorbě akcí; z libovolně předaného starého JSON jej znovu nevyřazuje. „Úspěšné podání“ pro historii navíc vyžaduje `success is True`, vyhodnoceno, nesdílený bolus a neprázdný seznam vlastních dávek.

## Aktualizace a stáří

Pokud již protokol existuje, builder aktualizuje řádek s nejvyšším ID daného `meal_event_id`. Starší duplicity zde nemaže; výběrová podmínka historie je umí vyřadit a [úplný provozní skript](../provoz/prestavba-historie-jidel.md) je umí archivovat a sloučit.

Nový protokol dostane `created_at=čas jídla`. Existující protokol si `created_at` ponechá i po změně času události. Jeho `updated_at` se obnoví. Proto nelze zaměňovat tyto dva sloupce s vždy aktuálním časem jídla; konkrétní dopad na věkové brány popisuje medicínská karta.

Denní blok má pásma 6–11 morning, 12–17 afternoon, 18–21 evening, jinak night; sobota a neděle jsou weekend. V současném kódu repozitáře (změna TZ-N3, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) se obojí určuje z **místního času pacienta**: builder přečte pásmo z profilu (`user_profiles.timezone`, bez platného pásma `settings.tz`, výchozí Europe/Prague), čas jídla bez pásma považuje za UTC a převede ho. Oběd ve 12:30 v Praze (11:30 UTC v zimním čase) tak dostane afternoon; večeře v pátek 20:30 v New Yorku (sobota 00:30 UTC) evening a workday. Backend 1.52.0, nasazený 30. října 2026, bral hodinu i den v UTC, takže stejné jídlo stálo jako morning, respektive night a weekend.

Popisky slouží jen historii jídla na kartě (`time_of_day` v odpovědi meal-history); `day_type` dnes žádný serverový čtenář nečte a do návrhu dávky nevstupuje ani jeden. Protokoly uložené dřív si popisek podle UTC ponechají, dokud se protokol znovu nesestaví (například přestavbou historie); migrace starých řádků není součástí změny.

## Uložený rozpad první dávky

První vlastní dávka z akcí se předá helperu rozpadu. Ten nejprve zkusí její vlastní snímek `BolusSuggestion`; snímek nulového návrhu z této větve vyřadí. Jinak provede dopočet s korekčním výběrem v čase dávky. Je-li k dispozici glykémie, načte ISF a cíl; ruční profilové hodnoty přitom vycházejí z dostupného aktuálního profilu, jehož úplnou historickou časovou řadu tato cesta nemá.

Ukládá se sedm polí: část jídla, korekce, IOB, trendu, původ rozpadu, použitá ISF a cíl. Bez vlastní dávky se všech sedm vyprázdní. Výpočet je obalen savepointem; při jeho chybě se zaloguje problém a sestavení protokolu pokračuje. Samotný tento zápis nedokládá, že rozpad ovlivnil návrh dávky: použití dalšími službami musí mít vlastní doloženou cestu.

## Transakce a navazující výpočty

Builder sám na konci commituje. Neprovádí automaticky celé hodnocení úspěšnosti ani reset starého výsledku. Při opravách proto musí být volán prostřednictvím [orchestrace přestavby](prestavba-historie-jidel.md), která zařídí reset před jeho commitem a následné hodnocení. Přímé zavolání builderu samo o sobě není rovnocenné dokončené opravě historie.

Původní builder, hodnotitel i detektor byly přečteny v celém rozsahu. Syntetické kontroly sestavovaly skutečné SQLAlchemy dotazy nad minimálními mapami, ale řádky a transakční účinky dodávaly náhrady. Ověřené pořadí volání zámků a commitů proto nenahrazuje test reálného souběhu PostgreSQL. Verze zdrojů je svázána se [snímkem dokumentace](../zmeny/vydani.md).

## Matematika uloženého rozpadu

[Rozpad historické dávky](../medicina/rozpad-historicke-davky.md) vysvětluje snímek versus dopočet, sedm uložených hodnot, nulový návrh a samostatné srovnávací výpočty. Nový základ ani B+ v současném kódu nepřepisují aktivní návrh.
