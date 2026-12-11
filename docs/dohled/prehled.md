# Přehled: první kontrola provozu

[Dohled](README.md) · [Ovládání a stavy](ovladani.md) · [Modely](modely.md) · [Význam modelových metrik](metriky-modelu.md)

**GUIDE-DOHLED-PREHLED.** Po přihlášení se otevře **Přehled**. Je to rozcestník k problémům služby: základní infrastruktura, počty účtů, registr modelů a výpočty Modelu A nanečisto. Stránka neposkytuje doporučení léčby konkrétního člověka.

## Doporučený postup

1. Přečtěte stav a čas každého zdroje. Jedna obnovená stránka může obsahovat úspěšně načtený přehled a současně nedostupná modelová data.
2. Prohlédněte pět karet služeb. Při problému pokračujte na **Systém**; zelená karta plánovaných úloh sama nepotvrzuje příchod dat.
3. Zkontrolujte upozornění na rozsah posouzení soukromí, pokud se zobrazuje. Jde o provozní evidenci nastavení, nikoliv automatické právní posouzení.
4. Přečtěte registr modelů. Rozlišujte bránu vývoje, verdikt, nasazení a schválení použití. Podrobnosti otevřete přes **Modely**.
5. U statistik nanečisto porovnejte nejprve počty pokusů, spárovaných výsledků a uživatelů, potom chybu a pokrytí intervalu. Malý soubor dat nezískává přesvědčivost samotnou zelenou barvou.
6. Pro časový vývoj vyberte **7 dní**, **30 dní** nebo **90 dní**. Pevné souhrnné karty označené „7 dní“ zůstávají sedmidenní; přepínač mění historické grafy.

## Základní služby a účty

| Karta | Co je skutečně kontrolováno |
|---|---|
| API server | Úspěšně zpracovaná odpověď tohoto endpointu. Hodnota `ok` je v sestavení přehledu nastavena přímo; nápověda odkazující na samostatný `/health` neodpovídá této cestě výpočtu. |
| Databáze | Kontrolní dotaz do databáze. |
| Migrace schématu | Porovnání aplikovaných revizí s hlavami migrací dostupnými aplikaci. |
| Plánované úlohy | Registrované běhy a jejich stav. Úloha může doběhnout, přestože konkrétní integrace nevrátila data. |
| Úložiště souborů | Backend provádí zkušební zápis do datového úložiště. Otevření stránky tedy není zcela bez vedlejších účinků na serveru; při tvorbě této dokumentace se tato kontrola nespouštěla. |

**Uživatelé celkem**, **Aktivní uživatelé**, **Neaktivní uživatelé** a **Správci** jsou počty účtů. „Aktivní“ zde znamená příznak účtu v databázi, nikoli přihlášení dnes nebo pravidelný přenos CGM. Správce může být zároveň aktivním účtem; karty se proto nesčítají jako čtyři oddělené skupiny.

**Skutečných pacientů** používá aktivní účty po odfiltrování servisních účtů podle pravidel stránky Pacienti. Není to počet účastníků studie ani počet lidí s úplnou datovou historií. Při chybě zjištění se ukáže neznámý stav.

Souhrny mají v doloženém kódu vypnuté skrývání malých skupin (`AGGREGATE_K_SUPPRESSION = False`); konstanta prahu 5 nadále existuje pro případ jeho zapnutí. Označení agregace bez identifikátorů nezaručuje, že údaj za jediného člověka nelze s další znalostí přiřadit. Aktuální evidence posouzení má potvrzený rozsah dva skutečné pacienty; výstraha nastává při počtu větším než dva. Není to obecně použitelný limit pro jiné nasazení.

## Modely a pozorování nanečisto

Tři karty A/B/C uvádějí bránu, verdikt, stav nasazení a `serving_approved`. Chybějící verdikt znamená chybějící doložený údaj. Přítomnost modelu v přehledu neznamená, že upravuje navrženou dávku.

Souhrn platformy za sedm dní ukazuje aktivní uživatele ve stínovém záznamu, všechny zapsané pokusy, spárované výsledky, medián MAE a jeho mezikvartilové rozpětí, medián pokrytí intervalu a 95. percentil latence. **Aktivní uživatel modelu** zde znamená uživatele s alespoň jedním záznamem v okně, včetně neúspěšných pokusů. Pojem se liší od aktivního účtu výše.

Rozbalení **Rozkliknout detail Modelu A** ukazuje další rozdělení včetně rychlých změn glykémie. Starší řádky bez označení rychlé změny nelze dodatečně považovat za „bez rychlé změny“. Pokud označení chybí všude, podskupina je nedoložená. Pokud označení existuje, ale žádný řádek nesplňuje rychlou změnu, podskupina nemá data. Přesnou definici najdete v [kartě metrik](metriky-modelu.md).

Historické grafy mají dvě různé oblasti: jednotlivé pozorované konto (`single_user_shadow`) a agregace napříč uživateli. Nesrovnávejte je jako dvě totožné populace. Denní statistiky vznikají v UTC, ačkoliv obecné časy stránky se zobrazují v Praze. U agregované historie je čas bodu konec dne; u historie jednotlivého konta začátek dne. V grafu proto může být stejný den sběru označen sousedním datem.

Srovnání oken používá dostupné hodnoty posledních 7 nebo 30 kalendářních dní a sousedního předchozího okna. Neověřuje úplnost všech dní. U 90denního výběru se toto srovnání nepočítá. Změna MAE, pokrytí nebo latence může souviset i se změnou počtu či skladby dat; šipka není důkaz změny kvality modelu.

## Prázdný stav a další postup

- **Žádné záznamy v okně:** modelové agregace používají stav `not_instrumented`. To může zbarvit horní pruh výstražně i při prosté absenci řádků. Zkontrolujte stav modelu a tok dat; nedoplňujte nulu.
- **Skryto / suppressed:** backend hodnoty nevydal. Klient je nedopočítává. Ověřte verzi a nastavení instance.
- **Neznámý stav:** načtení nebo smlouva odpovědi selhaly. Obnovte stránku, zkontrolujte přihlášení a Systém.
- **Plánované části instrumentace:** readiness, modely na uživatele a tréninková fronta jsou neaktivní plánované části se stavem **Ještě nezačalo**. Backend pro ně dodává False; samy nezbarví horní pruh výstražně. Nejsou to ovládací prvky pro jejich zapnutí.

Úspěšná kontrola znamená, že umíte určit čas, rozsah a původ zobrazených dat a případný problém otevřít v příslušné části. Návrat probíhá hlavní navigací; prohlížením nelze opravit účet ani schválit model.

**Důkaz:** `admin-dashboard/app/templates/overview.html`, `main.py`, `static/charts.js`; `backend/services/admin_dashboard_service.py` (`get_overview`, modelové agregace a historie). Původní šablona ověřena 16. 10. 2026 ve 108 syntetických Jinja kontrolách; bez přístupu do skutečného dohledu. [Platnost](../zmeny/vydani.md).

V grafu **Model A kvalita** používají MAE v mmol/l a p95 latence v ms společnou pravou osu; nejsou převedeny na tutéž jednotku. Výšku jejich čar vzájemně neporovnávejte jako stejné měření. [Katalog grafů](../technika/dohled-grafy.md) popisuje samostatné agregované grafy, rozdílné jednotky i meze exportu.

Pruh i vysvětlivky mluví o soukromí obecně, bez osoby majitele (DOH-02, `51362b876`). Pruh pro víc pacientů říká, že anonymizace stačí, jen dokud je na serveru jediný skutečný pacient, a radí: zvažte, zda vám stačí; pokud ano, potvrďte rozhodnutí v konfiguraci serveru (`PRIVACY_REVIEW_CONFIRMED_FOR`, `PRIVACY_REVIEW_CONFIRMED_ON`, `PRIVACY_REVIEW_CONFIRMED_REF`) a dohledu (`DASHBOARD_PRIVACY_REVIEW_CONFIRMED`); pokud ne, skrývání pod prahem vrací přepínač `admin_dashboard_service.AGGREGATE_K_SUPPRESSION` v kódu serveru. Potvrzení se ukazuje jako „potvrzeno“ s datem a odkazem, ne jako rozhodnutí konkrétní osoby. Dohled 1.17.17, nasazený 12. 11. 2026 v 7:32 (`d240ba394`), tyto texty nemění.

Upozornění **Rozhodnutí o soukromí je nutné zvážit znovu** je záměrně oddělené od technického stavu služby a samo nebarví horní provozní pruh. Přečtěte je i tehdy, když je provoz zelený. Hlášky **Zatím žádné historické body** a **Zatím málo historických dat** mohou vzniknout také při zastaralé odpovědi s existujícími body; samy nedokládají prázdnou historii. [Technický průchod](../technika/dohled-prehled-stranka.md) vysvětluje podmínky všech částí přehledu.

Počet skutečných pacientů celé platformy a velikost konkrétního agregátu jsou rozdílné údaje. Aktuální pojistka požaduje revizi při více než dvou skutečných pacientech; nedostupný počet má stav nevíme. Přesnou hranici a význam metadat vysvětlují [serverová pravidla dohledu](../technika/dohled-server-jadro.md).

## Potvrzení soukromí a popisek přístupu

Při textu **Potvrzení rozhodnutí o soukromí: nenastaveno** má backend údaj o potvrzení, ale vlastní konfigurace dohledu jej nepovoluje vydávat za místně potvrzený. Není to výpadek backendu ani nový právní závěr. Správce má ověřit podklady a [nastavení vlastní instance](../instalace/konfigurace-dohledu.md); samotné zapnutí příznaku žádné posouzení neprovádí.

Požadavek **Rozhodnutí o soukromí je nutné zvážit znovu** se tímto příznakem nevypíná. Čtěte jej i při zeleném provozním pruhu. Patička **IP allowlist: nenastaveno** (s ikonou otazníku) zase znamená chybějící deklaraci, nikoli zjištění otevřené nebo uzavřené sítě. Text aktivní · LAN + VPN je údaj konfigurace, který potřebuje vlastní provozní ověření.
