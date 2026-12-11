# Ukládání odezev jídel a historické přepočty

[Technika](README.md) · [Výpočet AUC](../medicina/auc-odezva-jidla.md) · [Statistické API](statistiky-jidla-api.md) · [Pravidelný monitor](prepocty-monitory.md) · [Reference](../reference/backend/meal-auc.md)

Meal_auc_service vytváří odvozené MealResponse a MissedBolusEvent z jídel, CGM a navázaných dávek účtu. Služba nepodává inzulín a neposílá oznámení. Její záznamy pak čtou statistiky a reportové části. Oproti MealProtocol jde o jinou odvozenou vrstvu s vlastním tříhodinovým oknem; [matematická karta](../medicina/auc-odezva-jidla.md) popisuje rozdíly.

## Kdo výpočet spouští

Ruční API požadavek zařazuje úplný historický přepočet do úlohy na pozadí. Pravidelný recalc monitor jej spouští pro účty pod vlastním zámkem a čeká 12 hodin po dokončení dávky. Při startu má první tick bez tohoto úvodního čekání. Změny jídel mohou přes [invalidaci](../reference/backend/invalidace.md) spustit úplný nebo omezený přepočet dotčených dnů.

Není doložené obecné pravidlo „výpočet vždy v06:00 UTC“ jen podle úvodního komentáře služby. Skutečný rozvrh určuje aktivní volající. Zámek účtu také pořizuje volající; samotný run_full_historical ani run_daily_meal_calculations jej neobsahují. Přímý nový volající musí zachovat tuto koordinaci.

## Den a jeho vstupní buffery

Denní výpočet bez parametru bere včerejší UTC den. Jídla vybírá podle vlastníka, času v polootevřeném intervalu od půlnoci do další půlnoci a deleted_at=NULL. Řadí je vzestupně. Když žádné živé jídlo nenajde, vrátí(0,0) bez dalšího dotazu, úklidu nebo commitu.

Explicitní date_to_process pouze nastaví na půlnoc v předaném pásmu. Tato funkce jej sama nenormalizuje do UTC. Běžný historický a omezený volající dodávají UTC dny; pro jiné přímé volání je rozdíl důležitý.

CGM se načítá od začátku dne minus 3 hodiny do konce plus 3 hodiny se sdílenými pravidly kvality. Dávky mají buffer±1 hodina kolem dne, filtry smazání/prostřiku a následný společný filtr rychlých typů. Tyto buffery jsou rozsah načtení, nikoli konečná okna baseline, AUC nebo vzestupu jednotlivého jídla.

Každé jídlo staré alespoň 180 minut vstoupí do vyhodnocených ID. Mladší se pouze přeskočí: nemění ani jeho případné starší odvozené řádky. Služba pak volí jednu rodinu CGM, kontroluje baseline a počet bodů a sestaví výsledky. Matematické podmínky a jejich omezení jsou v samostatné kartě.

## Upsert a význam návratových počtů

MealResponse se ukládá pomocí INSERT ON CONFLICT nad dvojicí(user_id,meal_event_id). Při konfliktu se obnoví baseline, plocha, vrchol, čas vrcholu, pokrytí, čistota, časování a calculated_at. Vytvoření nového i aktualizace existujícího řádku přičítají 1 do auc_count. Tento počet proto není počet nově vzniklých jídel ani nových databázových řádků.

MissedBolusEvent má stejný jedinečný klíč. Při potvrzeném vzestupu bez navázané dávky se přepíše čas, vzestup, severity a calculated_at. **Confirmed se v aktualizační části nepřepisuje.** Opakovaný přepočet tak zachová dřívější potvrzení, dokud nález stále kvalifikuje. Missed_count opět počítá upserty, nikoli nové nálezy od posledního spuštění.

Původní PostgreSQL upsert konstrukce byla v dokumentačním ověření vykonána prostřednictvím SQLAlchemy nad SQLite v paměti s příslušným jedinečným klíčem. Opakování zachovalo jediný řádek i confirmed=True. To dokládá testované chování v syntetickém prostředí; skutečné PostgreSQL transakční závody tím ověřeny nebyly.

## Co přepočet odstraní a co ponechá

| Situace | MealResponse | MissedBolusEvent |
|---|---|---|
| Jídlo je příliš mladé | V této větvi se nemění. | V této větvi se nemění. |
| Starší jídlo nově nemá baseline nebo 10 bodů | Stará odezva se odstraní. | Bez nově známé navázané dávky se starý nález ponechá. |
| Je znám navázaný bolus, ale CGM nestačí | Stará neplatná odezva se odstraní. | Nález se odstraní i bez dostatečného CGM. |
| Odezva je spočitatelná a vzestup klesl pod 2,5 | Odezva se uloží/obnoví. | Starý nález se odstraní. |
| Nález dál splňuje podmínky | Odezva se uloží/obnoví. | Upsert zachová confirmed. |
| Jídlo je soft-deleted | Denní výběr je vůbec nevidí. | Úplný přepočet odstraňuje obě odvozené vrstvy úvodním úklidem. |

Pravidlo ponechání starého nálezu při nedostatku CGM je záměrně jiné než u čistě odvozené odezvy: z neznalosti nového vzestupu nelze odvodit zrušení potvrzeného nálezu. Naopak známá vazba dávky poskytuje konkrétní důvod jeho odstranění ještě před kontrolou CGM.

Mazání je omezené na účet. Denní výpočet maže pouze ID, která skutečně vyhodnotil, ale nepřepočetl, nebo pro která získal důvod zrušit nález. Neprovádí plošné smazání všech odvozených záznamů dne. Bez živých jídel se tato část vůbec nespustí.

## Úplný přepočet není jedna transakce

Run_full_historical nejprve vymaže odvozené řádky daného účtu odkazující na jeho soft-deleted jídla a tuto část commitne. Potom najde nejstarší živé jídlo. Pokud žádné není, vrátí nuly po provedeném úklidu.

Následně postupuje od půlnoci nejstaršího jídla po včerejší UTC den včetně. Dnešek nepřepočítává ani tehdy, když je jeho konkrétní jídlo již starší tří hodin. V této funkci není pevný limit 90 dnů; délku určuje dostupná historie. Každý neprázdný den má vlastní závěrečný commit.

Při chybě SQL nebo výpočtu se výjimka propaguje volajícímu. Předchozí dny nebo úvodní úklid už mohou být potvrzené a nevracejí se společně zpět. Služba sama neobsahuje retry ani catch pro jednotlivé jídlo. Odpověď 202 z ručního API tudíž nelze chápat jako atomické dokončení celé historie.

## Omezený přepočet po založení jídel

Dny_po_zalozeni_jidel rozšíří každý čas nového jídla o čtyři hodiny na obě strany a vybere všechny protínané UTC dny. None ignoruje, dny sjednotí a seřadí. Při přesném dosažení sousední půlnoci zahrne i sousední den. Toto je pracovní rozsah aktualizace, nikoli okno fyziologického účinku.

Run_meal_days normalizuje vstupy na UTC půlnoci, odstraní duplicity a přeskočí dnešek a budoucí dny. Zbylé dny předá témuž dennímu výpočtu, takže se nemění jeho AUC nebo klasifikace. Neprovádí však úvodní úklid všech historických soft-deleted jídel jako run_full_historical. Volající musí zvolit variantu podle skutečného typu změny; omezený přepočet není automaticky plnou náhradou všech účinků historického průchodu.

## Ověření

14 symbolů služby má významovou referenci.83 kontrol zahrnulo čisté pomocníky, skutečné syntetické SQL upserty/mazání, zachování potvrzení a výběr dnů. Modely, čas a okolní infrastruktura byly oddělené od aplikace; žádné reálné údaje nebo konfigurace se nečetly. Výběr dnů úplného a omezeného orchestru byl navíc zkoušen s náhradou denního workeru, zatímco denní výpočet měl vlastní skutečné testované tělo. K dokumentačnímu ověření nepatří klinická akceptace ani produkční souběh.
