# Datový tok aktivit a glykémie do reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Uživatelský postup](../uzivatel/aktivity-v-reportu.md) · [Výpočtová karta](../medicina/aktivita-glykemie.md) · [Reference 24 symbolů](../reference/backend/aktivita-glykemie.md)

**ID:** MOD-ACTIVITY-GLUCOSE. **Vlastník:** backend reportů / Garmin. **Platnost:** [evidence vydání](../zmeny/vydani.md). **Ověření:** celá služba a izolovaný HTML blok, 135 syntetických kontrol; žádný skutečný účet nebo provozní databáze.

`build_activity_glucose_section` je čtecí doplněk sestavení lékařského reportu. Vlastní připojení hodinek, příjem aktivity a ukládání měření řeší jiné části systému. Tato služba dostane databázovou relaci, identitu účtu, období, převod místního času a osobní dolní mez cílového pásma. Odvozené údaje sestavuje až při čtení, takže nově doručené CGM nebo tep mohou doplnit starou aktivitu při dalším sestavení zprávy.

```mermaid
flowchart TD
  R[Report: účet, období, místní čas a dolní mez] --> A[Výběr aktivit podle začátku]
  A -->|žádné| W[Sonda libovolného Garmin vzorku v období]
  W --> N[available false a watch_active]
  A -->|alespoň jedna| C[CGM v rozšířeném okně a reportovém kontextu]
  C --> H[Tep konkrétních hodinek, IOB, jídla a rescue]
  H --> I[Řádek každé aktivity: okna a kontext]
  I --> S[Souhrn všech řádků]
  S --> T[HTML: souhrny všech aktivit, prvních 20 řádků]
  N --> T
  A -->|chyba hlavního dotazu| D[Volající zachytí výjimku a označí sekci degraded]
  C -->|chyba hlavního dotazu| D
  H -->|chyba dotazu na tep| D
```

## Identita, čas a načítání

Každý SQL výběr omezuje user_id. Aktivity se vybírají podle `started_at >= period_from` a `< period_to` a řadí vzestupně. Služba nevybírá pouze překryv s obdobím. Aktivita začínající před jeho počátkem se neobjeví, přestože v období skončí; aktivita začínající uvnitř se objeví, i když skončí později.

Celkový rozsah načtení začíná hodinu před nejranějším startem a končí dvanáct hodin po nejpozdějším konci. CGM, jídla a rescue mají oba kraje tohoto rozsahu včetně. Finální řádek si z něj znovu vybere vlastní intervaly. Tato služba sama neořezává rozšířené okno na konec hlavního reportu ani na aktuální čas.

`_utc` pouze doplní UTC k naivnímu datetime. Čas, který už zónu obsahuje, neobrací na jiný offset. Místní popisky a noční příznak používají callback reportu; bez něj zůstanou u předaných časů. Skutečné časové a kvalitativní podmínky jsou popsány v [matematické kartě](../medicina/aktivita-glykemie.md).

## Výběr CGM vyžaduje reportový kontext

`_load_cgm` importuje `CGM_SENSOR_ONLY` z export_report až uvnitř volání. Do SQL přidá jeho podmínky ke svému účtu a časovému rozsahu. Reportový filtr může pracovat s ContextVars, které připravuje sestavení reportu, včetně volby rodin a vlastnictví zdrojů. Samostatné volání služby bez správně připraveného kontextu není ověřenou náhradou celého reportového toku.

Samotný loader vrátí seřazené dvojice datetime/float. Nepřidává vlastní interpolaci, odstraňování duplicit, horní mez stáří nebo kontrolu délky mezer. Čisté výpočty očekávají právě toto řazení. Dokumentační test SQL použil explicitní syntetický filtr, aby nemusel importovat celou aplikaci; dokládá správné vložení dodaných podmínek, nikoli skutečné vyhodnocení reportových ContextVars.

## Kontext aktivity

Tep se načítá jedním agregačním dotazem na každou aktivitu, protože intervaly se mohou překrývat. Podmínky zahrnují identitu hodinek a metric heart_rate. Počet je count(value), tedy počet ne-NULL hodnot. Když není žádná, výsledná mapa nemá pro aktivitu položku a řádek doplní nulu vzorků a None pro průměr/maximum. Tato služba nezjišťuje tepové zóny.

IOB se načte jedním dotazem přes celý rozsah začátků ±15 minut a přiřazuje se binárním vyhledáním sousedních bodů. Hodnota je již uložený odhad v U; služba znovu nevolá inzulinový model. Přípustný je bod před i po startu, při rovnosti vyhraje dřívější. Stejný bod může sloužit více aktivitám.

Jídla používají outer join katalogu podle ID i vlastníka. Cizí nebo chybějící katalog tedy nezpřístupní jinou gramáž; vlastní událost zůstane ve výsledku s None. Převod porce deleguje původnímu resolve_meal_carbs. Ten používá současné katalogové hodnoty, nikoli snapshot na dávce. Změna katalogu může změnit nový report historie, aniž se změnil samotný záznam aktivity.

Rescue se načítá samostatně s is_deleted=False. Součet jeho gramů nikdy nepřičítá do běžných jídel této sekce. Zde se pouze zobrazuje uložená událost; nevytváří se návrh léčby ani dávky. Výstup rozlišuje None a známou nulu, ale ne každá zobrazovací větev ukáže počet neznámých gramáží.

## Chyby a prázdné stavy

| Místo | Chování služby | Důsledek pro výklad |
|---|---|---|
| Žádné aktivity | available=False, count=0 a dotaz na vzorky hodinek. | Nejde o důkaz, že žádná fyzická aktivita neproběhla. |
| Sonda hodinek selže | Zachytí Exception a vrátí watch_active=False. | False nerozlišuje žádné vzorky od neúspěšného dotazu. |
| Aktivity existují | watch_active=True bez další sondy. | Příznak není test právě fungujícího spojení. |
| Dotaz na aktivity, CGM nebo tep selže | Výjimka se propaguje. | Ochranu celé sekce poskytuje až reportový caller. |
| Dotaz na IOB, jídla nebo rescue selže | Příslušná pomocná funkce vrátí prázdnou mapu/seznam. | Chybějící kontext nemusí znamenat skutečnou absenci událostí. |
| Import či převod hodnot mimo try selže | Může se propagovat i u volitelné části. | Docstring služby neslibuje širší ochranu, než má skutečný kód. |

Volající report obaluje tuto sekci try/except. Při výjimce nastaví available=False, count=0 a watch_active=False a přidá záznam přes `_record_degraded`. Samotná služba neobsahuje retry, commit, rollback ani vlastní cache. Zachycení SQL chyby v pomocníku také nedokládá, že skutečná PostgreSQL relace je po chybě dál použitelná: dokumentační náhrada selhání tento transakční stav nesimuluje.

## Datový výstup a HTML

Úspěšná sekce obsahuje pole activities, count, hranice oken, použitý práh a souhrny. Řádek nese identitu aktivity, místní popisky, sport a hrubou skupinu zátěže, glykémii a příznaky pro tři intervaly, počty bodů, IOB, jídla, rescue, tep a proředěnou křivku. Jednotky a přesný význam příznaků jsou ve [výpočtové kartě](../medicina/aktivita-glykemie.md).

HTML zpracuje nejvýše prvních dvacet aktivit, které služba seřadila od nejstarší. Karty a rozpad podle typu zátěže však používají souhrn všech aktivit. U většího počtu připojí poznámku o omezení tabulky. Neexistuje zde stránkování seznamu ani výběr posledních dvaceti. Pole curve tento blok přímo nevykresluje.

Číselný směr změny je neutrální. Nízký počet bodů během aktivity je červený, kvalifikované minimum může být červené, pozdní „ne“ neutrální a nehodnotitelné okno šedé „bez dat“. Barevné skupiny zátěže jsou kategorie sportů, nikoli výpočet účinku na glykémii. Textové popisky aktivity se escapují před vložením do tabulky.

Doložené nepřesnosti současné prezentace jsou popsány u [uživatelského čtení](../uzivatel/aktivity-v-reportu.md): „bez dat“ zahrnuje jeden bod; noční součet nemusí být podmnožinou pozdních epizod; rescue součet může obsahovat jen známou část. Příručka vysvětluje skutečné chování, aplikaci v rámci dokumentování neopravuje.

## Rozsah ověření a údržba

22 symbolů celé služby a dva lokální HTML helpery mají [významovou referenci](../reference/backend/aktivita-glykemie.md). Testy ověřily časové hrany, oddělení účtů, vlastníka katalogu, stejné hodinky pro tep, IOB tie-break, pravidla nízkých hodnot, zaokrouhlení, proředění křivky, chybové větve a skutečně vytvořený HTML fragment. Nešlo o prohlížečový test celého reportu, test ingestu Garmin ani klinickou validaci.

Při změně služby znovu zkontrolujte související tabulku, souhrny a uživatelský výklad. Změna definice epizod v cgm_epizody sama automaticky nemění zdejší `_hypo_episode`. Změna sport_taxonomy nebo denni_okna se naopak propíše přes sdílené importy. Změny osobní dolní meze, reportového výběru CGM a aktuálního katalogu mohou změnit výsledek i bez změny této služby.
