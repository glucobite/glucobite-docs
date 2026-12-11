# Jídlo s AI: navigace, rozhovor a katalogová shoda

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/jidlo-s-ai.md) · [Kontrakt služby](asistent-shoda-jidla.md) · [Formuláře](rychle-jidlo-obrazovky.md) · [Reference toku](../reference/mobile/jidlo-s-ai.md) · [Reference asistenta](../reference/mobile/asistent-obrazovka.md)

Vlastník: mobil / jídlo, navigace a AI. Platnost: aktuální U8 podle [evidence vydání](../zmeny/vydani.md). JidloSAiPage skládá existující AsistentPage s místním katalogem a vlastními vstupy/výstupy. Samotný rozhovor neukládá jídlo; callback otevírá následnou kontrolu nebo běžné rychlé přidání.

```mermaid
flowchart TD
 A[Otevření a zachycení času] --> B[Text nebo fotografie]
 B --> C{Text bez fotografie?}
 C -->|ano| D[Místní podobnost názvů]
 D -->|použít katalog| Q[Rychlé přidání]
 D -->|pokračovat s AI| N[Načíst názvy]
 D -->|zavřít| B
 C -->|ne| N
 N --> E[Dotaz asistenta]
 E -->|textové upřesnění| B
 E -->|návrh nebo shoda| F[Ověřit shodu]
 F -->|použít katalog| Q
 F -->|kontrola návrhu| K[Kontrola sacharidů]
 K -->|potvrzení| Z[Zápis a nabídka dávky]
 B -->|ručně| R[Ruční formulář]
```

## Čas a data katalogu

Čas je late final zachycený v initState pomocí vložených nebo systémových hodin. Nečeká se na první dotaz ani odpověď. Stejný čas se předává QuickAddPage.casJidla, ručnímu formuláři a kontrole odhadu.

Výchozí katalog je první emise MealRepository.watchMeals. Obal _katalog při libovolné výjimce vrátí prázdný seznam. Výchozí četnosti čtou SQL seskupení meal_events podle kladného lokálního meal_id s is_deleted=0; tento konkrétní SELECT neobsahuje user_id podmínku. Oddělení účtů proto nelze dokládat samotnou touto funkcí: závisí na obsahu lokální databáze a [úklidu účtu](uklid-uctu.md). Chyba načtení četností vrací prázdnou mapu a nechá řazení na ostatních kritériích.

_nazvyProAi načte katalog i četnosti, připraví názvy společným helperem a uloží je do jediného pole _odeslaneNazvy. Při chybě explicitně vloženého provideru četností se k přiřazení nedojde; vnější AsistentPage chybu pohltí a dotaz pokračuje s prázdným seznamem.

## Předběžná nabídka katalogu

AsistentPage._odeslatZPole vezme trim textu a snímek fotografie. Pro text bez fotografie zavolá predDotazem. JidloSAiPage použije podobnaJidla s default maximem 3. Při prázdném výsledku nebo nepřipojeném contextu vrací true; AsistentPage po návratu ověří svůj mounted. Při shodách modal ukáže název/porci a možnosti použít konkrétní MealEntity nebo pokračovat s AI.

Výběr MealEntity otevře QuickAdd s předvýběrem a pak vrací false, takže se dotaz neodesílá. True znamená odeslat, null při zavření znamená false a ponechání draftu. Chyba navigace/provideru predDotazem leží před try samotného odesílání a může se propustit bez standardní AI chybové bubliny.

## Čekání před nastavením busy

_bezi se nastaví až v _odeslat, tedy po await predDotazem. Dvě rychlá volání _odeslatZPole proto mohou vstoupit do předběžné nabídky současně. Po návratu první nabídky začíná dotaz, ale druhý pokračující callback už znovu neověřuje busy.

Kontrolovaný průchod vyvolal dvě uživatelské bubliny a dva pokusy služby. Náhrada respektující původní ochranu jediného běhu odmítla druhý jako jinyDotazBezi; jeho finally však v UI vymazalo _bezi a _zruseni, zatímco první dotaz ještě čekal. Jde o souběh řídicího stavu, nikoli důkaz dvou skutečně odeslaných HTTP dotazů. V příručce je proto uvedeno jediné klepnutí a čekání na nabídku.

## Odeslání a zpracování odpovědi

Přítomnost callbacku nazvyKatalogu vybírá novou metodu zeptatSeSNazvyKatalogu, včetně fotografie. Při každém novém volání nebo ručním retry se názvy načítají znovu. Chyba provideru zapíše jen bezpečnou událost a použije[]; sama není důvodem odmítnutí celého dotazu. Automatické HTTP retry stejného volání už používá jeden načtený seznam.

Úspěšná bublina nyní drží celou AsistentOdpoved a záměr fotografie, vedle textu/návrhu. Historie posílaná dalším dotazům stále obsahuje jen text a zástupný popis fotografie či počtu navržených položek. Shoda bez návrhu/textu může přidat pouze uživatelský tah bez odpovědi do textové historie.

Po finally a obnovení kvóty zavolá stránka poOdpovedi, jestliže odpověď obsahuje návrh nebo nenull shodu. Prostý text zůstane v rozhovoru. Přítomnost callbacku potlačí běžný importní náhled; bez něj zůstává dosavadní katalogové chování. Výjimka z poOdpovedi leží mimo catch dotazu a nezruší uloženou úspěšnou bublinu.

## Ověření shody a otevření výsledku

Po odpovědi se načte současný katalog a overitShoduKatalogu porovná název s _odeslaneNazvy. Ověřená shoda otevře dialog. True vede do QuickAdd, null zůstane v konverzaci, false umožní kontrolu návrhu. Tlačítko pro false existuje pouze při nenull navrh. Bez shody se případný návrh otevírá přímo; shoda bez návrhu, kterou nelze ověřit, v této vrstvě neotevře nic a sama nevytváří další chybovou větu.

Kontrola dostává stejný čas, záměr a ruční fallback. Když její route vrátí true, vnější stránka zavolá maybePop bez čekání. Jiný výsledek nechá rozhovor otevřený. Cesta QuickAdd ani ruční fallback tento výsledek nevyhodnocují pro automatické zavření vnějšího toku.

## Jediný seznam názvů a starší bubliny

Pole _odeslaneNazvy patří celé stránce, nikoli konkrétní odpovědi. Starší bublina znovu zavolá poOdpovedi proti poslednímu seznamu, který mohl vytvořit jiný dotaz. Při chybě přípravy nových názvů může navíc zůstat starý seznam, ačkoli nový dotaz odešel s[]. V řízeném testu odpověď se starým názvem prošla proti takto zachované cache a otevřela katalog.

Důkaz neříká, že poskytovatel v běžném režimu bez názvů takové pole skutečně vrací. Prokazuje, že ověření v této vrstvě není pevně svázané s konkrétním požadavkem. Kód také neukládá původní katalogový snímek s odpovědí; po dalších dotazech nebo změnách katalogu může být výsledek odlišný.

_otevritZBubliny umí předat celou odpověď vlastnímu callbacku, ale build tlačítko Zkontrolovat vytváří pouze uvnitř podmínky navrh!=null. U samostatné shody proto po zavření automatického dialogu žádné opětovné tlačítko nevznikne. Tento poslední závěr je staticky doložený přesným tělem _bublina; nebyl vydáván za vykonaný Flutter render.

## Ověření a hranice

58/58 izolovaných kontrol vykonalo celý modul JidloSAiPage s RAM konstruktory widgetů a vybrané původní řídicí metody AsistentPage. Hledání a katalogová validace jsou původní; služba AI, SIWC, navigace a SQL řádky výslovné nosiče. Výchozí SQL byl zachycen jako text, nikoli spuštěn proti databázi. Kontrola služby má samostatných 47 případů, potvrzovací formuláře 77 a jádro 120; jejich součty se nedublují.

Neproběhl skutečný Flutter render, účet, HTTP, externí model, fotografický dekodér, telefon ani klinická zkouška. Další média a průchody jsou evidované jako připravené scénáře, nikoli hotové snímky.
