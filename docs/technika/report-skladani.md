# Jak se skládá úplná zpráva pro lékaře

[Životní cyklus reportu](reporty.md) · [Vykreslení a tisk](report-vykresleni-a-ovladani.md) · [Reference hlavní funkce](../reference/backend/report-skladani.md) · [Čtení zprávy](../uzivatel/report-a-sdileni.md)

Hlavní funkce `_build_html` převádí připravená reportová data do jedné úplné HTML stránky. Vedle formátování obsahuje vlastní podmínky zobrazení, výběry souhrnů, pořadí upozornění a menší agregace. Není tedy jen obalem, který předá všechny hodnoty šabloně. Pro pochopení čísla je potřeba sledovat jak jeho producenta, tak tuto poslední vrstvu.

Tato kapitola popisuje nynější kompozici a její návaznosti. Přezkum Pythonové hlavní funkce nezastupuje úplný přezkum producentů v `export_report.py`, vykonání vložených grafů, ověření všech větví ani odborné převzetí výpočtů.

## Hranice mezi získáním dat a sestavením stránky

```mermaid
flowchart TD
  T[Ověřený přístup k reportu] --> A[Sestavení modelu a AGP]
  A --> I[Doplnění ISF a nejvýše 12 snapshotů stejné délky období]
  I --> C[run_cpu: přenesený časový a jazykový kontext]
  C --> B[_build_html]
  B --> M[Měřítka a dostupnost]
  M --> P[Tabulky, souhrny, upozornění a grafová data]
  P --> H[Hlavní HTML a samostatný lékařský souhrn]
  H --> Z[Očíslování citací a seznam zdrojů]
  Z --> L[Lokalizace výsledného HTML]
  L --> K[Volající: cache a HTTP odpověď]
  K --> V[Prohlížeč: grafy, mapa, rozbalení a tisk]
```

Asynchronní `_build_report_artifact` připraví vstupy a předá synchronní renderer do `report_jobs.run_cpu`. Historie snapshotů je volitelná; chyba jejího dotazu může vést k prázdné historii. To není chyba přepínače v prohlížeči. Podrobnosti dotazů, přístupu, expirace, cache a odvolání patří do [přípravy](report-priprava.md) a [vstupních cest](report-vstupy.md).

Samotná hlavní funkce nemá databázový parametr a neposílá e-mail ani síťový požadavek. Není však matematicky čistá ve smyslu vždy totožného výsledku pro stejné argumenty: používá současný čas v reportovém kontextu a pomocník pro výběr skriptových tagů kontroluje místní přítomnost knihoven. Odkaz na knihovnu se načítá až v prohlížeči. Jazykový dekorátor dočasně nastaví oddělovač desetinných čísel a předchozí stav obnoví i při výjimce.

## Vstupní kontrakt a výsledek

| Argument | Co musí dodat volající |
|---|---|
| `data` | Model s obdobím, připraveným názvem pacienta, CGM, inzulinem, kvalitou a rozšířenými daty. Číselná pole musejí splnit vnitřní kontrakt; libovolný slovník nestačí. |
| `agp` | Již vypočtené percentilové body v lokálních časových slotech, včetně případných neznámých percentilů. Renderer je může ještě potlačit podle počtu dní. |
| `for_pdf` | Volba HTML bez společného bloku interaktivních grafů Chart.js. Sama negeneruje PDF a neodstraní veškerý JavaScript. |
| `expires_str`, `remaining_str` | Texty či značky pro lištu platnosti. Oprávnění a expiraci nekontrolují. |
| `snapshots` | Volitelný seznam historie souhrnů; nepřítomnost se předá pomocníku jako prázdný seznam. |
| `locale` | Vnitřní jazykový parametr rendereru a formátování. Veřejná přístupová cesta nyní vynucuje češtinu. |

Vrací řetězec úplného HTML: dokument, styly, obsah, skripty a zdroje. Nevrací HTTP odpověď, soubor, token ani potvrzení o odeslání. Současná veřejná cesta označená PDF používá HTML s pokyny k tisku; nelze z názvu argumentu nebo cesty odvozovat serverovou konverzi.

Neplatný vnitřní typ může vyvolat `AttributeError`, `KeyError`, `TypeError`, převodní chybu či chybu číselného formátu. Hlavní tělo nemá všeobecný záchyt, který by každou takovou chybu nahradil prázdnou sekcí. Výslovné kompatibilní a chybové větve se týkají jen konkrétních údajů. Připravené texty se také neescapují všechny stejně; hranice například pro název pacienta je popsána ve [vykreslení](report-vykresleni-a-ovladani.md).

## Osobní a mezinárodní měřítko

Hlavní TIR a rozdělení pod cílem / v cíli / nad cílem používají osobní meze z profilu. Klinické TBR pod 3,9 mmol/L je samostatná kumulativní hodnota. Při osobní dolní mezi pod 3,9 se část klinických nízkých hodnot může nacházet uvnitř osobního pásma; proto popisek neslibuje, že klinické TBR je vždy podmnožinou času pod osobním cílem.

Hodnocení TIR proti 70 % se vztahuje na mezinárodní pásmo. Pokud jsou osobní meze jiné, hlavní osobní číslo zůstane neutrální a hodnocení použije samostatný mezinárodní TIR. Chybí-li, report uvede, že hodnocení nelze provést. Stejně rozlišuje TAR nad osobní horní mezí a mezinárodní čas nad 10,0 mmol/L; osobní podíl se automaticky neporovnává s mezinárodním cílem.

Měsíční trend a TIR složka celkového Wellness mají mezinárodní měřítko. Rozdíl proti předchozímu reportovému období naopak vyžaduje doloženou shodu osobních mezí; pro TBR potřebuje označení stejné kumulativní definice. Chybějící označení měřítka není souhlas se srovnáním. [Přesné prahy](../medicina/report-prahy.md), [souhrny](report-souhrnne-panely.md) a [význam ukazatelů](../medicina/README.md) udržují podrobnosti.

## Dostupnost není jedna společná podmínka

Následující tabulka popisuje podmínky softwaru. Nepředstavuje nové klinické schválení jednotlivých minim.

| Místo | Brána v hlavním sestavení | Co se stane bez splnění |
|---|---|---|
| Úvodní upozornění na kvalitu | Celkové pokrytí alespoň 70 % a alespoň 14 dní s daty, případně alespoň 10 dní při pokrytí alespoň 80 % | Vypíše důvody upozornění; samo nesmaže všechny metriky |
| GMI | Stav ze společného helperu: pod 10 dní bez čísla, 10–13 orientačně, od 14 běžně | Potlačí i příslušná srovnání GMI; laboratorní hodnota může zůstat |
| AGP | Známý počet dní pod 10 potlačí profil, 10–13 přidá orientační označení | Důvod nebo nedostupnost; stará data s neznámým počtem dní mají kompatibilní větev |
| Příznak velmi slabého CGM pokrytí u KPI | Pokrytí menší než 50 % | Některé příznivé popisky nahradí nehodnotitelným stavem; nejde o univerzální zámek všech textů a barev |
| Ranní glykémie nalačno | Alespoň 3 dny a známý medián | Vysvětlení nedostatku dat |
| Pracovní dny proti víkendu | Alespoň 2 dny v každé skupině | Počty obou skupin a důvod |
| Stravovací okno | Alespoň 5 dní | Důvod chybějících záznamů jídel |
| PPG | Alespoň 3 čistá jídla | Počet a vysvětlení |
| Hodinová mapa a automatické vzorce | Alespoň 50 obsazených buněk z 168 | Náhradní vysvětlení místo mapy či vzorců |
| Hodnocení nepřítomnosti vzorců | Alespoň 24 buněk s potřebným počtem měření | Nelze hodnotit; to je jiná podmínka než vložení celé mapy |
| Složení spánku | Příznak dostatku dat a známé tři hlavní fáze | Počet nocí a zdroj, bez vymyšlených referenčních fází |
| Oura | Dostupnost a alespoň 3 dny | Větev podle registru zdrojů; některá starší kombinace s použitým zdrojem může nevložit sekci |
| Ranní Strain | Dostupnost a alespoň 3 dny | Samostatný blok se nevytvoří; graf má navíc minimum 5 denních záznamů |
| Krevní tlak | Dostupnost a alespoň 1 měření | Sekce se nevytvoří; trend navíc potřebuje 4 měření a graf 3 body |
| HbA1c / hmotnost | Dostupný alespoň jeden z těchto druhů měření | Sekce se nevytvoří; samotné BMI ji neotevře, grafy potřebují 2 body |
| Rozložení zotavení z hypo | Alespoň 3 příhody s potvrzeným koncem | Počet a důvod; příhody bez konce jsou vyčíslené zvlášť |
| Historický přehled jídel | Alespoň 2 agregované položky | Důvod a případná poznámka o vyřazených jídlech |
| Inzulinový asistent | Kladný počet návrhů | Nevytvoří se jeho statistická sekce |

Den s dostatkem dat a den s alespoň jedním měřením nejsou stejná definice. Některé staré payloady bez nových polí používají počet denních profilů nebo dřívější počty; konkrétní fallback nelze vydávat za nový přepočet kvality. [Reference dostupnosti](report-dostupnost.md) vysvětluje i nevyhodnocený výsledek a různé stavy nositelných zdrojů.

Další výslovná vnější podmínka ovládá pokročilé CGM indexy: sekce se vloží, pokud je `modd > 0` nebo `lbgi > 0` nebo `hbgi > 0`. Samotná připravená hodnota ADRR, CONGA či reboundu tuto sekci neotevře. Formatter uvnitř přitom umí některé známé nuly zobrazit. Přítomnost výsledku v JSON proto sama nezaručuje viditelnost jeho řádku.

## Tři vrstvy souhrnů

Úvodní celkové označení dává přednost překročenému TBR nebo času pod 3,0 před splněným TIR. Potom rozliší neznámý mezinárodní TIR, splněný cíl a nesplněný cíl. Jde o konkrétní rozhodovací pořadí aplikace; příznivý TIR neodstraní nízké hodnoty.

Samostatný červený banner má vlastní podmínku: překročený cíl TBR nebo alespoň jednu vykázanou událost úrovně 2. Počet událostí a procento času pod 3,0 tedy nejsou v každém místě zaměnitelná podmínka. [Tabulky příhod](report-tabulky-prihod.md) rozlišují příhodu, její délku a procento času.

**Klíčová zjištění** sbírají konkrétní signály, například L2, zvýšené TBR, čas bolusu, noční souvislosti, rychlý pokles, opakovaný vzorec, stacking, variabilitu a TIR. Seřadí je podle číselné priority a vezmou první tři. **Body k diskusi** sestaví jiný seznam, zahrnující například bazální podíl v kontextu nočního profilu, ranní hodnoty, nedostatek zápisů léčby, epizody TAR a pozdní noční nízké hodnoty po aktivitě; zobrazí nejvýše šest. Shody zachovávají pořadí vložení.

Tyto seznamy nejsou úplným výpisem všech nalezených situací. Nepřítomnost určité věty může být výsledkem kapacity souhrnu, nikoli nepřítomnosti podkladů. Jejich priority jsou vlastním pořadím aplikace. [Souhrnné panely](report-souhrnne-panely.md) dokládají řazení, omezení a menší agregace; původ a interpretaci jednotlivého výpočtu dohledávejte v medicínské příručce.

## Dvě podoby stejného reportu

Hlavní stránka a skrytý lékařský souhrn používají společné připravené proměnné, ale mají vlastní rozvržení a výběr. Souhrn obsahuje například šest KPI, malou SVG podobu AGP, posledních 14 dodaných denních TIR a nejnovějších 20 hypo příhod. Dlouhá stránka má v jedné hypo tabulce prvních 10 předaných příhod. Nelze odvodit, že tabulky musí mít stejné řádky a pořadí.

Tabulky TAR vybírají nejnovějších 20, záchranné sacharidy nejnovějších 15, krevní tlak nejvýše 20 posledních. HbA1c a hmotnost mají každý až 20 řádků v samostatných blocích, nikoli společné globální řazení. Stacking nabídne posledních pět předaných položek a další položky rozbalí; to samo nevrátí položky, které už ořízl producent. [Přesné výběry](report-tabulky-prihod.md).

Menší mapa rizika v lékařském souhrnu není hodinová mapa průměru/SD. Používá jiné bloky a podíly, minimum v buňce a prioritu barev. Stejně je SVG miniatura AGP jinou kreslicí cestou než plný Chart.js graf. Jejich omezení včetně spojování přes chybějící sloty jsou v [grafech](report-grafy.md) a [prahových kartách](../medicina/report-prahy.md).

## Grafy, tisk a dokončení dokumentu

Datové řady se serializují do stránky. Pole s názvy jídel používá `json_for_script`, aby znak menší než nemohl předčasně ukončit skript; běžný `json.dumps` ostatních polí není automaticky totožný bezpečnostní kontrakt pro libovolný text. Grafy se zakládají až při načtení stránky, obvykle po kontrole počtu bodů a přítomnosti cílového plátna.

`for_pdf=True` nastaví společný `chart_script` na prázdný řetězec. Zachová serverové HTML a SVG, ale dynamická denní mřížka se bez tohoto inicializátoru nenaplní. Samostatný přepínač hodinové mapy a ovládání lékařského souhrnu jsou v jiných skriptech. Tento parametr proto neznamená úplně bezskriptový dokument ani záruku dokončených grafů v PDF.

Na konci renderer předá celé HTML funkci `ocisluj`: očísluje značky citací podle prvního výskytu a vloží seznam použitých zdrojů. Až potom proběhne `localize_report_html`. Veřejné reporty jsou nyní vždy české; vnitřní anglické testovací varianty nejsou dokladem zapnuté veřejné angličtiny. [Jazyk a čísla](jazyk-reportu.md).

Vygenerování řetězce není potvrzením úspěšného načtení knihoven v prohlížeči, hotového tisku, přesného počtu stran nebo nasazení. Hlavička používá časový kontext, zatímco některé pevné vysvětlující texty stále doslovně jmenují Europe/Prague; tyto texty samy neurčují skutečný převod času.

## Doklady a dosud otevřený rozsah

Nové izolované ověření provedlo **22 hraničních případů** nad třemi přesnými úseky původní hlavní funkce: bránou kvality, příznakem pokrytí pod 50 % a pořadím celkového označení. Modely byly syntetické, citační a číselná prezentace měly výslovné nosiče v paměti. Neimportovala se aplikace, databáze ani skutečná konfigurace.

Předchozích 298 integračních a 199 prohlížečových kontrol zůstává samostatným dokladem vybraných větví. Přímé porovnání doložilo totožný text těla hlavní funkce, ale celé současné moduly mají také pozdější změny v přístupových a jazykových cestách. Starý běh se proto neoznačuje za nové vykonání celého nynějšího modulu a nepřičítá se podruhé.

Dokončená Pythonová významová karta hlavní funkce neznamená uzavření celého reportového systému: [vložené grafové callbacky již mají individuální referenci](report-grafy-javascript.md), zatímco úplné vykonání grafů a přezkum producentů exportu pokračují. [Nové důkazy](../vyvoj/overeni-dokumentace.md#overeni-report-main-20261023), [dřívější vykreslení](../vyvoj/overeni-dokumentace.md#overeni-report-renderer).


[Individuální reference vložených grafů](report-grafy-javascript.md) nyní popisuje 113 grafových funkcí a stacking událost. Zdrojové pokrytí nezastupuje nový celý běh prohlížeče ani uzavření producentů exportu.


[Původ časových popisků a souhrnu podané dávky](report-cas-a-podane-davky.md) má navazující referenci 14 definic. Zbytek datových producentů zůstává samostatnou frontou.
