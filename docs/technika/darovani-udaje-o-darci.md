# Údaje o dárci, věková pásma a samostatný souhlas s cyklem

[Darování dat](../uzivatel/darovani-dat.md) · [Výroba balíčků](darovani-dat-balicky.md) · [Souhlasové brány](souhlasy.md) · [Úplná reference 17 deklarací](../reference/backend/darovani-udaje-a-ucely.md)

Nová zdrojová větev přidává k darovaným událostem také `subject.json`, tedy základní popis dárce pro čtenáře výzkumného balíčku. Věk a délku diabetu neposílá jako přesné datum nebo počet roků, ale jako pásma. Výšku v této části zpracovává pouze při zapnuté kategorii `body`; údaje o těhotenství navíc podléhají samostatnému souhlasu a kategorii `cycle`.

Lehký modul exporteru uvádí formát `1.1.0` a samostatnou verzi exporteru `1.0.0`. Tato kapitola dokládá připnuté zdroje vytváření údajů a souhlasové politiky. Přenos, zabalení všech souborů, přijetí importerem a nasazení mají vlastní důkazy v navazujících kapitolách a [evidenci vydání](../zmeny/vydani.md). Samotný výskyt nové konstanty nepotvrzuje celý aktualizovaný tok ani dostupnost konkrétního serveru.

## Jaké informace tato část připravuje

| Položka | Zdrojový význam a podmínka |
|---|---|
| `age_band_at_start` | Věkové pásmo k referenčnímu dni. Přesné datum narození se do této projekce nevkládá. |
| `diabetes_duration_band_at_start` | Pásmo dokončených roků od diagnózy ke stejnému dni. Přesné datum diagnózy se zde nevkládá. |
| `sex` | Pouze jedna z hodnot female, male, other, undisclosed. Jiná nebo chybějící hodnota má důvod v `gb_missing`. |
| `therapy`, `therapy_basis` | Pevné mdi a glucobite_supports_pens_only. Popisují podporovanou cestu aplikace, nikoli nezávisle zjištěnou skutečnou terapii každého člověka. |
| `insulins_used`, `sensor_types_used`, `cgm_sources_used` | Seznamy dodané čtecí vrstvou. Samotný skládací helper je netřídí, nekopíruje a neověřuje klinickou správnost. |
| `height_cm_5` | Výška v centimetrech zaokrouhlená na násobek pěti; jen při účinné kategorii body a přijatém vstupu. |
| `pregnancy_status` | Jen při účinné kategorii cycle a hodnotě pregnant, not_pregnant nebo undisclosed. |
| `gb_missing` | Vysvětlení chybějících nebo vypnutých údajů. Chybějící hodnota se nenahrazuje odhadnutým číslem. |

Tato projekce sama neposílá datum narození, rok diagnózy nebo přesnou výšku. Z tohoto jednoho helperu však nelze vyvozovat úplný rozsah jiných souborů balíčku nebo anonymitu celého systému. Výběr dalších událostí a případný volný text mají samostatný [datový katalog](darovani-dat-format.md#datovy-katalog).

## Technická karta věkových pásem a jejich uložení

<a id="calc-donation-subject-bands"></a>

**ID:** CALC-DONATION-SUBJECT-BANDS. **Implementace:** `_cele_roky`, `pasmo_veku`, `pasmo_delky`, `spocti_pasma`, `_zacatek_dat`, `pasma_z_db`, `zmraz_pasma`, `pasma_identity`. Jde o projektové seskupení a práci s uloženým stavem, nikoli klinická stadia nebo validovaný výzkumný standard.

Počet dokončených roků je rozdíl roků zmenšený o jednu, jestliže měsíc a den reference ještě předcházejí měsíci a dni začátku. Například datum narození 29. února dosáhne v nepřestupném roce podle tohoto porovnání dalšího výročí až 1. března. Pásmové helpery nejprve odlišují chybějící datum a datum pozdější než reference; obě situace mají vlastní důvod a žádné pásmo.

| Dokončený věk | Výstupní pásmo |
|---|---|
| Méně než 18 | `<18` |
| 18 až 24 | `18-24` |
| 25 až 69 | Pětileté skupiny `25-29`, `30-34` až `65-69` |
| 70 a více | `70+` |

| Dokončená délka diabetu | Výstupní pásmo |
|---|---|
| Méně než rok | `<1` |
| 1 až 4 roky | `1-4` |
| 5 až 9 let | `5-9` |
| 10 až 19 let | `10-19` |
| 20 až 29 let | `20-29` |
| 30 let a více | `30+` |

Referenční den má přesné softwarové vymezení: nejstarší timestamp nesmazané `GlucoseReading` daného uživatele, převedený na UTC den. Nejde o minimum všech druhů zdravotních záznamů. Dotaz sám nevylučuje mock nebo kalibrační měření a nekontroluje, zda čas neleží v budoucnosti. Naivní timestamp označí jako UTC. Pokud žádnou takovou glykémii nenajde, použije dnešní UTC den.

První vyhodnocení se ukládá do identity: obě pásma, jejich důvody a `bands_frozen_at`. Další volání s nenulovým markerem použijí uložené hodnoty. Cílem tohoto mechanismu je, aby pozdější balíčky téže identity neměnily pásmo při každých narozeninách. Samotná podmínka markeru však není databázovým zámkem.

```mermaid
flowchart TD
    A[Zapnutí nebo stavba balíčku] --> B{Identita má marker zmrazení?}
    B -->|ano| C[Převzít uložená pásma a důvody]
    B -->|ne| D[Načíst profil a referenční UTC den]
    D --> E[Spočítat pásma nebo důvody chybění]
    E --> F[Přiřadit hodnoty a UTC marker identitě]
    F --> G[Commit provede volající]
    C --> H[Předat do subject.json]
    G --> H
```

Zmrazení platí také pro chybějící údaje. Jestliže při prvním uložení profil nebo datum chyběly, pozdější doplnění profilu samo tuto cestu nepřepočítá. Pokud nebyla žádná vybraná glykémie, zmrazí se výsledek založený na tehdejším dnešním dni. To je důležité při interpretaci delší řady balíčků; označení „na začátku“ neznamená automaticky první den skutečně převzatých výzkumných dat.

`zmraz_pasma` samo necommitne. Při zapnutí zachytí jeho chybu nadřazená služba, takže chyba této části sama nemusí zrušit aktivaci darování. Při stavbě dosud nezmrazené identity může služba pásma uložit před čtením dat. Naproti tomu předběžný náhled bez uložených pásem může vypočíst hodnoty jen pro čtení.

## Technická karta projekce a chybějících údajů

<a id="calc-donation-subject-projection"></a>

**ID:** CALC-DONATION-SUBJECT-PROJECTION. **Implementace:** `vyska_po_5_cm`, `postav_subjekt`. **Vstupy:** předaná pásma, seznamy, profilové hodnoty a účinné kategorie. **Výstup:** mapa `gb_subject_v1` s důvody v `gb_missing`. Jde o vlastní technickou politiku projekce; její klinická nebo právní přiměřenost není tímto zdrojovým rozborem potvrzená.

Výška používá vzorec `int(5 * round(v / 5))`. Hodnota None, převod odmítnutý jako TypeError/ValueError, NaN nebo nekladné číslo nedají výšku. Python [round](https://docs.python.org/3.14/library/functions.html#round) při přesné polovině volí sudou možnost: syntetických 172,5 cm proto dá 170 cm, zatímco 177,5 cm dá 180 cm. Nejde o pravidlo „vždy nahoru“. Zdroj obecného zaokrouhlení není důkazem nasazené verze Pythonu.

Přímý helper nemá vlastní horní mez a neodmítne kladné nekonečno před pozdějším zaokrouhlením; taková větev může vyhodit chybu. Malý kladný přímý vstup může po zaokrouhlení dát nulu. Běžný profilový vstup má další ověřování v jiné vrstvě. Tato kapitola tato omezení neprohlašuje za skutečně uložená chybná data.

| Situace | Co vznikne |
|---|---|
| Body je vypnuté | Výška se nevloží; důvod kategorie_body_vypnuta. |
| Body je zapnuté, výška chybí nebo ji helper nepřijal | Důvod nevyplneno_uzivatelem. |
| Sex je mimo povolenou sadu | Důvod podle toho, zda profil existuje. Nic se neodhadne z jiných údajů. |
| Cycle je účinně zapnuté, pregnancy_status je známé | Vloží tuto hodnotu a samostatně vysvětlí neodebíraná menstruační data. |
| Cycle je účinně zapnuté, pregnancy_status chybí | Důvod nevyplneno_uzivatelem. |
| Caller vypnul cycle kvůli chybějícímu zvláštnímu souhlasu | Důvod cycle_consent_missing. |
| Cycle je jinak vypnuté | Důvod kategorie_cycle_vypnuta. |

Tato větev backendu menstruační záznamy nesbírá; při zapnuté cycle uvádí `cycle_data_not_collected`. Těhotenství se neodvozuje z pohlaví a helper neprovádí klinickou kontrolu jejich vzájemné slučitelnosti.

Výstupní `frozen_at_enrollment=True` je pevná hodnota skládacího helperu. Sama nepotvrzuje, že právě vznikl DB commit, a může být přítomná i v náhledu vypočteném bez uloženého zmrazení. Rovněž neznamená, že byly navždy zmrazeny všechny další vlastnosti subjektu: výška, sex a seznamy přicházejí od calleru pro konkrétní sestavení.

## Technická karta zvláštního souhlasu

<a id="calc-donation-cycle-gate"></a>

**ID:** CALC-DONATION-CYCLE-GATE. **Implementace:** oba darovací souhlasové helpery, kanonický `ConsentPurpose` a `reconsent_policy`. **Výstup:** účinné povolení konkrétního účelu nebo jeho nepovolení; zvlášť vysvětlující politika lhůty.

`data_donation` a `data_donation_cycle` jsou dva různé účely. Zapnutí kategorie cycle samo souhlas nevytváří. Při stavbě a předběžném náhledu nadřazená služba ověří zvláštní účel; pokud neprojde, vypne cycle v kopii kategorií a předá důvod. Uložená původní volba kategorie se tímto jedním krokem sama nemění. Obecná výroba ostatních povolených dat může pokračovat.

Obě darovací brány volají `ConsentService.has_consent` a při běžné chybě propagované do jejich catch vracejí False. Nezávisí na přeskočení obecné HTTP kontroly přepínačem `consent_enforced`. `has_consent` vyžaduje udělený řádek a posoudí také případné zastavení po lhůtě nového znění. Vnitřní `je_zastaveny` však část chyb obnovovacího dotazu samo převádí na „nezastaveno“; u existujícího granted může proto výsledek zůstat True. Označení fail-closed není příslib zamítnutí při každé vnitřní chybě callee. Zda se tato lhůta uplatňuje v konkrétní instalaci, určuje její konfigurace a uložený stav; komentář o výchozím vypnutí není odečtem produkční hodnoty.

Kanonický enum nyní obsahuje osm účelů. Pozitivní politika dovoluje po lhůtě zastavit šest z nich: trénink, laboratorní zpracování, hlášení pádů, automatickou diagnostiku, obecné darování a cyklus. Péče a integrace jsou jmenovitě mimo tento pozitivní seznam. Přehled politiky je abecedně řazená mapa, nikoli seznam skutečně pozastavených účtů nebo příkaz k odpojení senzoru. Neznámé jméno se automaticky nestává zastavitelným.

Tato souhlasová kontrola při nové stavbě sama nemaže starší balíček nebo výzkumnou kopii. [Odvolání a předání odvolací zprávy](darovani-schrankou.md) mají oddělené kroky a možné částečné výsledky. Ovládání nové obrazovky souhlasu má vlastní mobilní průchod; existence enum člena sama jeho dostupnost nedokládá.

## Meze ověření

Zdrojový rozbor zahrnuje všech 17 deklarací pěti modulů, 33 doplňkových polí a jeden sekundární generator hodnot enum. Dřívějších šest identit se zachovává. Nové příklady jsou ručně odvozené a výslovně neprovedené; nebyl použit skutečný profil, pacientská data, databáze, export nebo účet. Nová zdrojová větev se nepředkládá jako nezávislé klinické hodnocení ani potvrzená produkční instalace.
