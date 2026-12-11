# Místní fronta, čekající vazby a opakované odeslání

[Vlastní schéma měření a synchronizačních metadat](cgm-a-synchronizacni-schema.md) odděluje sloupce od chování zdejšího DAO a opakování. Předchozí algoritmické a SQL kontroly zůstávají ve svém původním rozsahu.

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/synchronizace.md) · [Celý průchod synchronizace](synchronizace.md) · [Reference fronty](../reference/mobile/fronta-synchronizace.md) · [Reference UI](../reference/mobile/sync-pozornost.md)

Vlastník: mobilní synchronizace. Platnost konkrétního vydání určuje [společná evidence](../zmeny/vydani.md). Základ níže byl přezkoumán v U2; novější dotčené části mají samostatné doplnění a nelze je považovat za opakování celé původní sady. Ověření: celé DAO a oba moduly zobrazení, vybrané úplné metody velkého SyncService; 102 kontrol původního Dartu s náhradami periferií a 33 kontrol původního SQL nad RAM SQLite. Není tím ověřen celý SyncService, skutečná databáze telefonu, Flutter, síťový backend ani přepnutí účtu na zařízení.

## Tři různé množiny položek

`sync_queue` nese typ entity, místní UUID, operaci, čas vytvoření, počet pokusů, poslední čas a chybu. Obsah doménového záznamu leží jinde. Řádek fronty tak může představovat opravu, založení, smazání či vazbu; počet řádků není počet unikátních zdravotních událostí.

| Výběr | Podmínka a limit |
|---|---|
| `getPending` | SQL vybere `attempts < 8`, seřadí podle vytvoření; Dart vynechá backoff a naplní požadovaný počet připravených, výchozí 50. |
| `watchPending` | Aktivní řádky pod osmi pokusy, bez filtru backoffu, výchozí limit 50. Z tohoto seznamu vzniká běžný odznak. |
| `watchVyzadujePozornost` | Pozastavené `attempts ≥ 8`; nebo chyba s posledním pokusem a vytvořením starším než sedm dní; nebo `insulin_link` starší než dvě hodiny. Nejstarších nejvýše 500. |
| `getAllQueued` | Všechny druhy stavů v pořadí vytvoření, ale jen do limitu; výchozí 500, souhrn retry žádá 2000. |
| `countDead` / `watchDeadCount` | Agregovaný počet pozastavených řádků bez limitovaného seznamu. |

Hranice stáří používají `createdAt`, nikoli poslední chybu. Rovnost dvou hodin či sedmi dní ještě časovou větev nesplňuje. Čas je zachycen při založení streamu; ikona jej obnovuje každých patnáct minut a při `resumed`. Při chybějící DB se ikona nevytvoří, prázdné vstupy renderer nahrazuje nulovými součty a nemá samostatný error panel.

Souhrn `SyncPozornost` už stáří neověřuje. Očekává správně předvybrané řádky a rozlišuje aktivní vazby, jiné dlouho čekající položky, blokovaný katalog a ostatní historii. Počty odmítnutých glykémií a dávek přicházejí dalšími dvěma streamy z doménových tabulek. Jedna dávka tak může souviset s několika položkami souhrnu.

## Pokus, výpadek a čekací pauza

Pro neklasifikovanou chybu `markAttempt` přičte pokus a uloží čas/chybu. Při trvalé chybě `markDeadLetter` nastaví rovnou osm. Výpadek v běžné frontě používá `zaznamenatVypadek`, který zvýší počet nejvýše na sedm a nezasáhne už pozastavený řádek. Přechodná chyba trvalého záměru vazby jen zapisuje čas/chybu a počet nezvyšuje.

Backoff je `min(3600, 15 × 2^clamp(attempts − 1, 0, 8))` sekund. Pro běžné živé pokusy 1–7 tedy 15, 30, 60, 120, 240, 480 a 960 sekund. Nulové pokusy, chybějící poslední čas a čas v budoucnosti nebo právě nyní neblokují. Přesná hranice uplynulé pauzy už pokus povolí. Větev s nulovými pokusy tedy nemusí mít pauzu, i když ukládá čas přechodné chyby.

Raw aktualizace ukládají čas v **unixových sekundách** a oznamují změnu tabulky přes `customUpdate(... updates: {syncQueueTable})`. Oznámení je důležité pro reakci UI. Samostatná kompatibilní oprava `vratitObetiVypadku` poznává konkrétní starší texty Dio výpadků a vrací jejich počet na sedm; nemění poslední čas ani chybu. Nejde o totéž co uživatelem vyžádaný reset na nulu.

## Proč záměr dávka–jídlo čeká

Aktivní záměry používají typ `insulin_link`; operace `link:<místní UUID jídla>` znamená přiřazení, jiné znění parser interpretuje jako odpárování. Před odesláním `PATCH /api/v1/insulin/doses/{id}/link` musí existovat serverové ID dávky a při přiřazení také jídla.

| Kód uložený v `last_error` | Rozhodnutí |
|---|---|
| `ceka:davka_odmitnuta` | Dávka má místní stav `rejected`. |
| `ceka:davka_neodeslana` | Dávka ještě není ve stavu `synced`. |
| `ceka:davka_na_serveru_neni` | Aktuální úplné dohledání neobsahuje její klíč. |
| `ceka:davka_bez_id` | Dávka je `synced`, ale telefon nemá kladné serverové ID a právě nemá důkaz nepřítomnosti. |
| `ceka:jidlo_odmitnuto` | Fronta cílového jídla obsahuje alespoň jednu pozastavenou položku. |
| `ceka:jidlo_neodeslano` | Jídlo dosud nemá serverové ID, ale uvedená blokace nebyla nalezena. |
| `meal_event smazán lokálně` | Cílové jídlo chybí nebo je místně smazané; záměr je pozastaven. |

`zapsatDuvodCekani` mění pouze odlišný důvod aktivního řádku. Nepřidá pokus, nezmění `lastAttempt` a nepřepíše důvod už pozastavené položky. Pokud chybí či byla smazána samotná dávka, průchod záměr odstraní jako bezpředmětný; nedělá z tohoto odstranění nově úspěšný PATCH.

Při 200/204 se uzavře konkrétní záměr. Chyby 400/404/422 vyvolané jako Dio výjimka ho pozastaví; výpadky a 401/408/429 mají přechodnou větev. Neočekávaný status **bez výjimky** jde do přechodné větve, takže klasifikace závisí i na způsobu, jak HTTP vrstva chybu předala. Pouhé čekání na ID samo nenastavuje `anyFailed`; souhrn této domény může být `domainOk`, přestože vazba ještě neodešla.

## Dohledání chybějícího čísla dávky

Kandidát je nesmazaná dávka `synced` se serverovým ID `null`, nula nebo záporným. Záměr musí být starý alespoň deset minut. Další dohledání je dovoleno nejdříve po třiceti minutách od předchozího pokusu; čas se nastavuje i při následném síťovém selhání. Výslovný retry třicetiminutovou značku resetuje, ale neodstraní desetiminutovou podmínku stáří záměru.

Sdílený helper pro dohledání dávek začne osm dní před nejstarším časem kandidátů. Na stránku žádá 1 440 záznamů a provede nejvýše 50 stránek. Stránkuje aktivní serverové dávky a mapuje jejich idempotentní klíče na ID. Kratší stránka ukončí úplné okno. Nalezení všech hledaných klíčů, limit stránek nebo nemožnost posunout kurzor může skončit s `uplny=false`; neznámý klíč pak není důkaz smazání. Nalezené kladné ID se zapíše místně, dávka se znovu nevytváří.

Množina prokázaně nenalezených UUID žije jen v návratu aktuálního volání. Při příštím cyklu omezeném třicetiminutovou pauzou vrátí helper prázdnou množinu. Důvod `davka_na_serveru_neni` se tak může přepsat obecnějším `davka_bez_id`, přestože nové síťové zjištění neproběhlo. Příručka proto nepovažuje změnu takového textu za důkaz, že se dávka na serveru mezitím objevila.

Chyby síťové části a navazujícího zápisu tento wrapper chytá. Předběžné čtení kandidátů je před jeho `try`; jeho databázová výjimka může uniknout navzdory obecnějšímu komentáři „nehází“. Kontrola generace účtu v `_pushVazbyDavek` následuje také po vrácení dohledání; zdejší dokumentační kontrola neprokazuje izolaci celého účtu při každém možném souběhu.

## Výslovné opakování a význam souhrnu

`zkusitOdeslatZnovu` při již běžícím syncu vrátí `bezi` bez resetu. Jinak vrátí pozastavené položky mimo `meal_rozdil` do fronty: `attempts=0`, `lastAttempt=null`, původní chyba zůstane do dalšího rozhodnutí. Doménový obsah a samotné dávky/glykémie tato operace přímo neopravuje. Sledovaná ID jsou sjednocení vrácených položek a aktuálních aktivních záměrů vazeb, bez dvojího započtení stejného ID.

Offline výsledek může vzniknout až po úspěšném resetu. Při síti se zavolá běžný sync. Pokud byl mezitím jiný běh rychlejší, `skipped` se změní na `bezi`. Po dokončení se načte nejstarších 2 000 řádků a vytvoří se:

- **vráceno**: počet původně obnovených pozastavených položek;
- **odesláno**: sledovaná ID, která nejsou v následném výřezu;
- **blokováno**: pozastavené řádky výřezu mimo katalogové rozdíly;
- **čeká**: aktivní `insulin_link` ve výřezu, bez podmínky dvou hodin;
- **důvod**: první důvod příslušné neprázdné kategorie.

„Odesláno“ není přímý součet úspěšných HTTP odpovědí. Při 2 001 zbývajících řádcích může sledované ID poslední položky chybět ve výřezu a být započteno jako odeslané, přestože frontu neopustilo. Samotné odstranění bezpředmětného záměru má také jiný význam než úspěšné přiřazení. Toto omezení je doloženo vykonáním původního helperu s řízeným výběrem fronty.

Text **Nic dalšího nevisí** kontroluje jen nulové `blokovano` a `ceka`. Neověřuje všechny ostatní aktivní typy ani všechny doménové stavy. Při stavu `chyba` renderer vypíše obecnou chybu, i když se do výsledku současně dostaly dílčí čítače. Tyto zprávy nesmějí v dokumentaci vystupovat jako celkové potvrzení shody telefonu a serveru.

## Podrobnosti a navigace panelu

Detaily se čtou z místních DAO v pořadí řádků, katalogové typy se vynechají. U jídla se doplní název a čas, u vazby čas dávky a cílového jídla. Chybějící záznam zachová detail s frontovým časem; výjimka se změní na obecný typ se zachovaným důvodem. Panel zobrazí prvních pět a počet dalších. Neznámou surovou chybu nepřenáší přímo do textu, ale uvede, že důvod nezná.

Čas se převádí na místní, bez roku a sekund. Čeština/slovenština mají den a měsíc, anglický prefix měsíc/den. Prostý text `HTTP 401` je popsán jako odmítnutí, zatímco odpovídající Dio text jako výpadek; stejnou odchylku má doporučení čekat. Jde o přesný limit textového rozpoznávání, nikoli jinou serverovou politiku.

Katalog se otevírá jako podstránka; Deník přes `goNamed` přepíná kořenovou větev. Retry zavře panel a zobrazí průběžný a závěrečný osmivteřinový snackbar. Běžný synchronizační odznak spouští pouze `sync()`, nikoli reset odmítnutých položek.

Při dalším ověření je nutný skutečný telefonní průchod s odmítnutým jídlem a čekající vazbou, opravením jídla, offline stavem, novým pokusem, zachovaným katalogovým rozdílem a odlišením doménových odmítnutí. Zde provedené kontroly dokládají pomocníky a SQL, nikoli tuto kompletní instalaci.

Současná ikona už počet odmítnutých glykémií získává ze seznamu klíčů a odečítá položky vzaté na vědomí. Nové potvrzení nemění sync_queue ani řádky glykémie; [úplná návaznost a 27 izolovaných kontrol](glykemie-uloziste-a-odmitnuti.md). Stav ostatních změn velkého SyncService a celé UI reference se přezkoumává samostatně.
