# Jak vznikají společná data reportu

[Reporty](reporty.md) · [Souhrnné ukazatele](report-souhrnne-ukazatele.md) · [Asistent a výživa](report-asistent-a-zdroje-vyzivy.md) · [Reference jádra](../reference/backend/report-jadro-zaklad.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023)

Report nesestavuje každá obrazovka vlastní sadou výpočtů. Backend má společné asynchronní jádro `_build_report_data_core`, které připraví datový objekt `ReportDataResponse`. Obalové funkce jej používají pro API a pro vnitřní cestu HTML reportu. To sjednocuje datový základ; způsob zobrazení, dodatečné trendy, práce s tokenem a cache mají další pravidla v okolních funkcích.

Jádro přijímá uživatele a počet dnů, předanou databázovou relaci a volby request, save_snapshot, include_trend a locale. Samo neověřuje heslo ani token. Účet musí správně určit volající cesta; předání libovolného user objektu do jádra není samostatný způsob přihlášení.

## Od nastavení k uzavřeným dnům

Nejprve načte profil účtu. Z něj bere osobní dolní a horní cíl (při chybějící hodnotě 3,9 a 10,0 mmol/L), preference datových zdrojů, jazyk a časovou zónu. Bez použitelné zóny nastoupí Europe/Prague. Reportová zóna se používá i ve sdílených pomocných výpočtech a v místních dnech SQL. Věk se počítá vzhledem k dnešnímu datu této zóny, se zohledněním narozenin.

Konec období je dnešní místní půlnoc převedená do UTC. Začátek vzniká kalendářním posunem o požadované dny zpět. Sedm uzavřených dnů přes změnu letního času proto nemusí trvat 168 hodin. Dnešek zůstává rozpracovaný a běžná hlavní CGM a dávková data končí před jeho půlnocí. [Čas a vynechání zdrojů](report-vynechani-zdroju.md) rozlišují tato okna od dotazů na některé doplňkové analytické podklady.

Výběr CGM zdroje se nastaví **před prvním senzorovým dotazem**. Časové segmenty dovolují změnit vítězný senzor v průběhu období. Hlavní statistika tak nepřičítá souběžný druhý senzor k témuž času. Samostatná porovnávací sekce dvou senzorů tento výběr záměrně nepoužívá: potřebuje oba zdroje, ale její výsledek se nepřidává do hlavních glykemických metrik.

## Sled hlavních částí

```mermaid
flowchart TD
  A[Ověřená volající cesta a účet] --> B[Profil, jazyk, zóna a uzavřené místní dny]
  B --> C[Výběr senzorových segmentů a CGM řádků]
  C --> D[CGM souhrn a denní pásma]
  D --> E[Dávky, TDD, vazby k jídlům a uložené odezvy]
  E --> F[Dostupnost dat, upozornění a faktory úplnosti]
  F --> G[Rozšířené analýzy a denní profily podle vlastních bran]
  G --> H[Profilový kontext, zdravotní údaje a zdroje]
  H --> I[ReportDataResponse]
  I --> J[Navazující API nebo HTML zobrazení]
```

Základní CGM souhrn vyplní pokrytí a počet bodů. Průměr, SD, CV, GMI, pásma a GRI doplní až při více než jednom bodu. Denní TIR a dávkové souhrny mají své vlastní výběry. Průměr TDD například používá dny s příslušnými dávkovými záznamy, nikoli prostě délku reportu. [Souhrnné ukazatele](report-souhrnne-ukazatele.md) popisují přesné jmenovatele.

Rozšířená část má počáteční podmínku více než deseti CGM bodů. Zahrnuje glykemické metriky a epizody, korekce a jídla, souvislosti s aktivitou, denní profily, souhrn asistenta a další podmíněné části. Jednotlivé služby mají navíc vlastní minima a brány; splnění jedenácti bodů samo nezaručuje vyplněnou analýzu. Tyto prahy nezaměňujte s dostatečným pokrytím pro klinickou interpretaci.

Trojice CONGA1/2/4 vzniká v jediném `_cpu` callbacku nad totožnými řádky a předpočítanými časy. Její pořadí je pevné. Samotný CONGA algoritmus má [společnou matematickou specifikaci](../medicina/statistiky.md); callback pouze spojuje tři volání.

Denní profily mají [samostatná pravidla](report-denni-profily.md) pro prázdné dny, graf a chybu predikce. U Wellness je doloženo omezení související s proměnnou počtu bodů z posledního neprázdného dne; nejde proto obecně slibovat, že výběr standardního TIR závisí vždy jen na počtu bodů za celé období. [Přesný případ a dopad](report-denni-profily.md).

Na závěr se přidává kontext profilu a aktuálních IOB parametrů, manuální zdravotní řady, laboratorní přehled, metadata zdrojů a případně porovnání CGM senzorů. [Zdravotní řady](report-zdravotni-rady.md), [laboratoře](report-laboratorni-souhrny.md) a [provenience](report-zdroje-a-provenience.md) mají odlišná časová okna a podmínky. Například poslední laboratorní hodnoty se hledají v omezeném výběru celé historie, nikoli jen v základních dnech CGM reportu.

## Stav, zrušení a vedlejší účinky

Jádro nastavuje reportové kontextové proměnné pro zónu a jazyk a čte kontext zvolených zdrojů. Jeho veřejný obal spravuje kontext vynechaných wearables a filtr přidávaný k dotazům. Neslibuje se zde atomický snímek času, profilu a všech tabulek: jde o posloupnost asynchronních čtení, která mohou být ovlivněna probíhajícím příjmem dat.

Je-li předán Request, třikrát se mezi etapami kontroluje odpojení klienta. Při zjištěném odpojení vznikne CancelledError. Request=None tyto kontroly přeskočí; není to zjištění, že interní či HTML čtenář stále čeká. CPU callbacky samy nejsou důkazem okamžitého přerušení veškeré práce při odpojení.

save_snapshot má výchozí False. Výslovné True zavolá `_save_report_snapshot` a může způsobit zápis a commit. Chyba této nepovinné části se loguje, eviduje do degraded_sections a pokusí se o rollback. Proto nelze každý přímý vstup do jádra označit za bezvýhradně čtecí. Při dokumentačním ověřování tato cesta ani celé jádro spuštěny nebyly.

include_trend má také výchozí False. True přidává drahé trendové a předchozí periodické porovnání uvnitř rozšířené větve. Vnější interní cesta může tyto věci řešit samostatně. Cache, uložení snímku v okolní cestě, vydání odkazu a autorizaci je třeba číst v jejich konkrétních obalech; toto jádro je nenahrazuje.

## Výpadek části a částečný výsledek

U některých nepovinných částí výjimka vede k None nebo objektu available=False a k sanitized záznamu sekce a třídy výjimky v quality.degraded_sections. U laboratoří a některých dalších částí se navíc provádí pokus o rollback, aby relace mohla pokračovat. Seznam degraded_sections není úplným seznamem všech možných potíží: souhrn asistenta při výjimce jen vrátí None a zaloguje varování, některé jiné bloky mají odlišný fallback a část chyb se propaguje.

Prázdná nepovinná sekce tedy může znamenat nedostatek vstupů, nesplněnou bránu, výslovně nepoužívaný zdroj nebo zachycenou chybu. Jednotný výklad „nula znamená bez problému“ ani „prázdno znamená poruchu“ není správný. Data se mají vykládat podle konkrétního kontraktu sekce.

## Co bylo ověřeno

Celé původní tělo jádra bylo přečteno a propojeno s historií a otiskem snímku. V68 nových společných kontrolách se vykonaly přesně vymezené původní souhrnné bloky a CONGA callback nad umělými daty. Dříve ověřené pomocné funkce mají vlastní důkazy. **Celé jádro, skutečné SQL dotazy, HTTP, cache, zápis snímku ani úplný HTML report se tímto během neprovedly.** Detailní rozlišení má [záznam ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-zaklad-20261023).


[Navazující cache a interní cesta](report-datova-cache-a-snapshot.md) obnovují kontext a přidávají trend i pokus o snímek také při cache HIT. Jejich devět definic má samostatný omezený běhový důkaz; nejsou součástí tvrzení, že by bylo spuštěno celé jádro.
