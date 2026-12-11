# Odhad náběhu inzulinu nanečisto

[Úložiště odhadů z migrace 0102](migrace-parametru-a-odhadu-iob-0101-0102.md) samo odhad nepočítá ani nemění nastavení; downgrade zahodí jeho uloženou historii.

[Technická příručka](README.md) · [Nastavení v telefonu](../uzivatel/nastaveni-iob.md) · [Časová platnost parametrů](iob-parametry.md) · [Rovnice IOB](../medicina/iob.md) · [Úplná reference](../reference/backend/iob-nabeh.md)

Tato funkce porovnává průběh glykémie po vybraných korekcích s tvarem modelu aktivního inzulinu. Při pevné době působení DIA hledá čas vrcholu, který nejlépe odpovídá normalizovanému poklesu. Výsledkem je samostatný odhad s intervalem nejistoty a případným hypotetickým návrhem. **Současná fáze nic nemění v nastavení účtu, výpočtu dávky ani IOB.** Zápis odhadu do databáze není aplikace navrženého parametru.

Produktový stav je výpočet nanečisto s připraveným zobrazením v mobilu. Kód se skládá z čisté služby `iob_nabeh.py`, provozního skriptu `prepocet_nabehu_inzulinu.py`, tabulky `iob_nabeh_odhady`, čtecího API a informační karty. Uživatel na kartě nemá tlačítko pro přijetí návrhu. Platnost zdrojů je vymezena [snímkem V1](../zmeny/vydani.md); nový běh nad skutečnými zdravotními údaji nebyl při dokumentaci proveden.

## Co je vstupem a co znamená čistá korekce

Skript standardně pracuje s posledními 180 dny. Načte dávky, jídla, záchranné sacharidy, vybraná okna CGM, mapu podtypů per a současnou osobní sadu DIA/vrcholu. Dávky určené k naplnění jehly a smazané dávky nejsou vstupem. Pomocné předchozí dávky se načítají ještě čtyři hodiny před počátkem období, aby mohly vyloučit korekci na jeho první hranici.

Rozpoznání rychlého inzulinu zde vyžaduje neprázdný typ, který po převodu na malá písmena patří do množiny `rapid`, `novorapid`, `humalog`, `apidra`, `fiasp`, `lispro`, `aspart`, `lyumjev`. Chybějící typ se zde za rychlý nepovažuje a bílé znaky se neořezávají. To je konkrétní pravidlo této analýzy; jiné části IOB mají vlastní kompatibilní rozpoznání.

Kandidát musí být dávka bez vazby na jídlo, o velikosti 0,5 až 20 U včetně a v požadovaném období. Následující podmínky se vztahují k času podání `t`:

| Podmínka | Přesná hranice |
|---|---|
| Žádné jídlo před korekcí | Žádný čas v uzavřeném intervalu `t−3 h` až `t`. |
| Žádná jiná rychlá dávka | Žádná dávka s jiným ID v `t−4 h` až `t`, obě hranice včetně. Zahrnuje i dávku s vazbou na jídlo. |
| Žádná záchrana před korekcí | Žádný čas v `t−3 h` až `t`, obě hranice včetně. |
| Konec čistého úseku | Nejbližší následující jídlo, jiná dávka nebo záchrana v `(t, t+6 h]`, jinak šest hodin. |

Počítadla vyřazení nejsou vzájemně výlučné skupiny: jedna korekce může současně narazit na jídlo, jinou dávku i záchranu. Počet kandidátů je určen ještě před těmito třemi filtry. Bazální inzulin není jinou rychlou dávkou v této definici, ale definice sama nedokazuje nepřítomnost všech ostatních vlivů na glykémii.

## CGM: volba jednoho zdroje a dostupnost bodů

Pro každého kandidáta se samostatně načte okno od 15 minut před podáním do 160 minut po něm. Databázový dotaz vyřadí smazané záznamy, kalibrace a zdroj začínající `mock`. Nemá vlastní podmínku na `quality_flag`, podíl pokrytí, konečnost hodnot ani fyziologické meze. Takovou kontrolu nelze do dokumentace této služby doplnit jen proto, že existuje v jiném toku CGM.

Zdroje se nejdříve převedou společným pomocným pravidlem na rodinu, například varianty Libre na odpovídající společný zdroj. Pole pojmenované `senzor` zde představuje tento klíč zdroje. **Nejde o sériové číslo konkrétního fyzického senzoru.** Dva fyzické senzory stejné rodiny nejsou tímto dotazem samostatně rozlišeny.

Způsobilý zdroj musí mít alespoň jeden bod v intervalu 15 minut před podáním až čas podání včetně. Má-li takový bod prioritní zdroj z profilu, použije se, i když jiný zdroj má hustší data. Jinak vyhraje zdroj s nejvyšším počtem řádků v celém načteném okně; při rovnosti lexikograficky větší klíč. Každá korekce pak používá pouze vybraný klíč. Režim profilu bez preference nepřidává žádnou přednost.

Výchozí glykémie je obyčejný aritmetický průměr bodů vybraného zdroje v `t−15` až `t`. Musí dosáhnout alespoň 7 mmol/l. Chybějící bod znamená `bez_cgm_pred`, nižší start `start_pod_limitem`. Duplicitní řádky mají v průměru každý vlastní váhu. Služba zde neprovádí interpolaci.

Pro minuty 30, 60, 90, 120 a 150 se vypočítá průměr v okně ±10 minut a pokles na jednotku podané dávky:

```text
pokles(u) = (průměr před dávkou − průměr kolem minuty u) / dávka v U
```

Pokud je konec čistého úseku před středem `u`, hodnota je chybějící. Pokud je střed přesně na konci čistého úseku, výpočet se ještě provede. **Průměrovací okno se však koncem čistého úseku nezkracuje.** Například při konci ve 150. minutě může průměr použít i bod ze 160. minuty, již za další událostí. Tento okraj je ověřen synteticky a omezuje význam slova „čistá“ v dnešní implementaci.

Korekce může projít startem, a přesto nemít žádný budoucí průměr. Počet použitelných korekcí v diagnostice tedy nemusí být počtem korekcí poskytujících podklady pro vlastní odhad.

## Normalizovaná křivka a hledání vrcholu

Korekce se rozdělí podle podtypu inzulinu. Pro každý z pěti časů se nezávisle vezme medián všech nechybějících poklesů na jednotku. Jednotlivé body proto mohou reprezentovat odlišné množiny korekcí. Přítomnost hodnoty není totéž jako kladný pokles.

Pro základní podporu se počítají jen korekce s nechybějící hodnotou v 150. minutě. Je jich potřeba alespoň **15 z alespoň 10 různých dnů**. Den je datum timestampu předané korekce; databázová cesta používá UTC, nikoli den podle místního pásma profilu. Nesplnění nejdříve vrací `malo_korekci`, případně `malo_dni`.

Všechny mediány musí být dostupné a medián v 150. minutě musí být kladný. Jinak vznikne `nevim` s důvodem `chybi_cas` nebo `bez_poklesu`. Při dostupných datech se používá:

```text
datový podíl(u) = medián poklesu(u) / medián poklesu(150)
modelový podíl(u; D, p) = [1 − IOB_frakce(u; D, p)]
                         / [1 − IOB_frakce(150; D, p)]
```

`D` je současná DIA podtypu, `p` zkoušený vrchol. Frakce pochází z [původní rovnice IOB](../medicina/iob.md). Funkce nazvaná `podily_maxima` normalizuje konkrétně k hodnotě ve 150. minutě, ne k největšímu pozorovanému poklesu. Podíly v ostatních časech proto mohou být záporné i větší než jedna.

DIA se neodhaduje a nemění se podle historické sady každé dávky. Mřížka vrcholů začíná na 25 minutách, postupuje po pěti a končí nejvýše ve 150 minutách, současně nejméně pět minut pod polovinou DIA. U DIA 240 minut končí na 115, u 300 na 145 a od 360 na 150. Tato analytická mřížka je širší než meze povolené pro uložené osobní nastavení.

Pro každé `p` se sečte pět čtverců rozdílu datového a modelového podílu. Součet se pro rozhodnutí zaokrouhlí na 12 desetinných míst. Vyhraje nejnižší chyba; při shodě vrchol nejbližší současnému nastavení a pak nižší vrchol. Příznak `na_hrane_mrizky` pouze označuje výsledek na krajním bodu, sám odhad ani návrh nezakáže.

## Interval nejistoty a návrh nanečisto

Původní algoritmus provádí 1 000 bootstrapových opakování s pevným seedem 20261002. V každém vybírá s opakováním celé dny, v počtu původních různých dnů. Každý vybraný den přinese všechny své korekce. Znovu se vytvoří mediány, podíly a nejlepší vrchol. Vstupem této fáze jsou všechny vybrané korekce podtypu, včetně těch bez bodu ve 150. minutě.

Opakování bez úplné normalizovatelné křivky se přeskočí. Je-li platných méně než polovina, interval nevznikne a výsledek je `nevim / bootstrap_nestabilni`. Jinak se ze seřazených vrcholů vybere dolní 2,5% a horní 97,5% pořadí, zaokrouhlená ven na skutečně nalezené body mřížky. Neinterpoluje se mezi vrcholy. Jde o nejistotu tohoto algoritmu nad těmito daty; výpočet není nezávislým klinickým potvrzením osobního nastavení.

| Situace | Stav a výstup |
|---|---|
| Chybí interval | `nevim`, žádný návrh. |
| Současný vrchol leží v intervalu, včetně hranic | `beze_zmeny / interval_pokryva_dnesni`. |
| Nejlepší vrchol po omezení na povolené meze odpovídá současnému | `beze_zmeny / mez_oref0`. |
| Cíl je jinde | `navrh`, pohyb nejvýše o 10 minut směrem k omezenému cíli; důvod rychlejšího či pomalejšího náběhu. |

Povolené meze cíle se berou ze služby osobních parametrů včetně odstupu od poloviny DIA. Současná funkce návrhu nemá časovač čtyř týdnů, historii již nabídnutých změn, následné sledování hypoglykémií ani cestu pro aplikaci návrhu. Text „nejvýš 10 minut za 4 týdny“ na kartě vyjadřuje zamýšlené pravidlo budoucí nabídky; v této fázi se pouze vypočítá jeden hypotetický krok do 10 minut.

Zdroje `uzivatel`, `spravce` i `migrace` nastavují příznak ručního nastavení. Příznak nezastaví výpočet hypotetického návrhu. Žádný ze zdrojů však není touto službou přepsán.

## Uložení, API a stáří výsledku

Pro každý podtyp s alespoň jednou korekcí, která prošla startem, vznikne odhad, případně `malo_dat`. Pokud žádná korekce neprojde, odhad daného podtypu se nevytvoří. To vysvětluje rozdíl mezi „málo dat“ a „pro tento inzulin se odhad zatím nepočítal“. Samotná nepřítomnost řádku není důkaz, že provozní skript nebyl nikdy spuštěn.

Databázový řádek obsahuje použitou DIA a tehdejší současný vrchol, zdroj nastavení, počty korekcí/dnů, odhad, interval, hypotetický návrh, chybu fitu, počet platných bootstrapů, křivku, diagnostiku a verzi výpočtu. Neobsahuje změnu `user_iob_settings`. Počty a chybějící numerické výsledky zůstávají odlišné; chybějící odhad není nula minut.

`GET /api/v1/iob/nabeh-nanecisto` patří přihlášenému uživateli. Nejprve načte 60 nejnovějších řádků podle času vytvoření a ID, potom z nich vybere první pro každý podtyp. Je to společný limit před seskupením: podtyp bez záznamu mezi těmito 60 může z odpovědi chybět, i když má starší řádek. Odpověď obsahuje stav dostupnosti a fázi `nanecisto`; křivka a SSE se do stručného mobilního kontraktu neposílají. Databázová chyba se po rollbacku a zalogování promění na `dostupne=false` a prázdné odhady. Prázdná funkční tabulka naopak vrací `dostupne=true`.

Mobil přijímá jen položky s očekávaným podtypem, stavem, DIA a současným vrcholem. Vadnou položku přeskočí; numerické hodnoty převádí na celá čísla, chybějící počty mají nulu, chybějící fit/interval/návrh zůstanou prázdné. Datum výpočtu se převádí do místního času telefonu.

Karta zobrazuje `peak_aktualni_min` uložený **v okamžiku výpočtu odhadu**. Přestože popisek říká „Appka teď počítá“, API jej při načtení neporovnává s novějším nastavením účtu. Po pozdější ruční změně proto tento popisek může být zastaralý. Autoritativní aktuální hodnoty jsou v samotném nastavení IOB a datum odhadu určuje kontext porovnání. Podobně příznak `migrace` vede ke stejnému textu o ručním zadání jako zdroj `uzivatel`, přestože vznikl převzetím kompatibilních hodnot.

## Provozní skript a jeho hranice

Skript se používá z backendového prostředí s obvyklým připojením k databázi. Následující volby popisují existující rozhraní; při tvorbě dokumentace nebyl skutečný provozní příkaz vykonán.

| Volba | Význam |
|---|---|
| Bez přepínače zápisu nebo `--dry-run` | Vypočítá a vypíše výsledky, transakci ukončí rollbackem. Výpis může obsahovat zdravotní souhrny a není veřejný log. |
| `--apply` | Přidá pouze řádky odhadů a commitne; nemění osobní parametry. |
| `--uzivatel ID`, případně opakovaně | Omezí výpočet na uvedené účty. Bez volby se vybírají účty s dávkou od počátku období. |
| `--dni N` | Délka období, standardně 180, CLI vyžaduje alespoň 14. |

Současné `--apply` a `--dry-run` nebo období pod 14 dnů vrátí chybu s kódem 2. Automatický výběr účtů sám nefiltruje smazané či naplňovací dávky ani horní konec; teprve následný načítač filtruje skutečný vstup analýzy. Jídla a záchrany načítá až šest hodin za konec období, jiné dávky jen do konce období. U dodatečně zvoleného historického konce tak tato tři omezení nejsou symetrická.

Čisté jádro `prepocet` neprovádí commit. Režim zápisu přidá odhady a jednou provede flush. Obal `_hlavni` drží jednu session pro zadané účty, commit/rollback a předá chybu dál; úspěšný konec uvolní engine. Chyba jednoho účtu tak není samostatně potvrzeným částečným úspěchem ostatních. Skript sám není plánovačem opakovaného běhu.

## Co bylo ověřeno

72 dokumentačních kontrol vykonalo původní čisté funkce, rozpoznání kandidátů, zdrojů a časových hranic, mřížku, známou syntetickou křivku a skutečný algoritmus 1 000 bootstrapů. Původní jádro skriptu se provedlo nad nově vymyšlenými daty s výslovně náhradním načítačem, záznamníkem session a konstruktorem výsledku. Ověřilo rozdíl bez zápisu / přidání pouze odhadu. Databázový načítač, skutečné CLI, migrace, produkční databáze, mobilní průchod a klinická validace se neprováděly. Úplný seznam funkcí včetně těch ověřených pouze čtením je v [referenci](../reference/backend/iob-nabeh.md).
