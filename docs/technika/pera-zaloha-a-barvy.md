# Konfigurace per: záloha, podtypy a barvy

[Technická příručka](README.md) · [Návod per](../uzivatel/inzulin-a-pera.md) · [Obnova nastavení](../uzivatel/obnova-nastaveni.md) · [NFC](nfc-pera.md)

Konfigurace pera spojuje jeho identifikátor s názvem, typem inzulinu, vizuálním rozlišením a evidencí náplně/jehly. Místní `PenConfig` je uložený přes UserSettingsService. Serverová kopie slouží obnově prázdného telefonu. Samostatné mapování názvu na podtyp IOB má jiný klíč a jiný účel; úspěšná záloha konfigurace není potvrzení změny tohoto mapování.

Úplná reference je rozdělena na [zálohu a klienta:21 symbolů](../reference/mobile/pera-zaloha.md), [mapování podtypu:10 symbolů](../reference/mobile/pera-podtyp-klient.md) a [volbu barvy:15 symbolů](../reference/mobile/pera-barvy.md). Celý rozsah spolu s prostřiky prošel 101 izolovanými kontrolami. Skutečný server, trezor, NFC a Flutter render při nich použity nebyly.

## Spouštění zálohy a obnovy

`injection.dart` registruje jednu službu zálohy s Dio, UserSettingsService a AccountScope a připojí dva statické hooky místního nastavení. Změna per nejprve uloží místní JSON, pak ohlásí změnu; selhání hooku nevrací místní zápis. Odebrání pera vyvolá navíc samostatný hook pro serverové smazání.

| Operace | Čas a podmínka |
|---|---|
| Místní změna | Zruší starý a založí nový 3sekundový časovač; po něm vynucený push. |
| Periodická synchronizace | Nejprve pull do prázdného seznamu, potom nevynucený push. |
| Nevynucený push | Méně než 5min od posledního úspěchu se přeskočí; přesně 5min už projde. |
| Prázdná odpověď pull | Další nevynucený pull se tlumí 6 hodin. |
| Průvodce obnovou | Volá pull(force:true), který obejde odklad po prázdné odpovědi. |
| Dispose | Zruší čekající časovač. Neodpojí statické hooky ani již běžící požadavky. |

Prázdný místní seznam se neposílá na server. GET obnovy nejprve kontroluje, že není ani jedno místní pero; při neprázdném lokálu rovnou končí. Před zápisem stažené sady lokál zkontroluje podruhé. Příznak aplikace pull dočasně potlačí zpětné hooky, aby se právě stažená sada hned neposílala zpět. Počet obnovených per se vrací až po této operaci.

Klient konfigurací bere neočekávané tělo jiné než seznam jako prázdný seznam a ne-map prvky ignoruje. Taková prázdná odpověď může spustit 6hodinový odklad. Mapový řádek s prázdným ID se při obnově vynechá; neprázdný seznam, z něhož nezbude žádná konfigurace, odklad nenastavuje. Špatný datový typ může přerušit celou obnovu ještě před zápisem. Při úspěšném HTTP PUT se čas posledního push posune i tehdy, když parser vrátí prázdný seznam.

## Rozsah zálohy

| Údaje | Serverová mapa |
|---|---|
| ID, název, typ/podtyp, barva | Přenášené; podtyp v konfiguraci je zrcadlo pro obnovu. |
| Plná a zbývající náplň, práh a zapnutí hlídání | Přenášené, v U; nullable hodnoty se většinou posílají explicitně. |
| Čas výměny náplně a jehly | Při odeslání UTC, při obnově místní čas. |
| Počet použití jehly, limit a zapnutí hlídání | Přenášené. |
| Výslovně nastavený krok pera | Přenášený pouze pokud není null. |
| Model pera a raw model z NFC | Nepřenášené; při obnově zůstanou neznámé. |
| Automatické prostřiky a značky auto/reverted | Nejsou součástí této zálohy. |
| Historické dávky | Patří do jiné synchronizační cesty; nejsou položkami této mapy. |

U pera Echo Plus s neurčeným explicitním krokem vychází místní výchozí krok z modelu na 0,5U. Po obnově bez modelu může stejná konfigurace používat výchozí 1U. Je-li krok0,5U výslovně uložený v `dose_step_u`, zachová se. Ověření použilo původní PenConfig a oba převody; jde o vliv na výstup „Na pero“, ne o změnu samotné rovnice návrhu dávky.

Parser obnovy ořízne ID, při prázdném typu použije rapid, při chybějící barvě none a vypne chybějící přepínače hlídání. Neprovádí kompletní serverovou ani UI validaci. Například záporné číslo náplně v syntetické odpovědi přijme a desetinné počitadlo jehly zkrátí na celé. Vlastní server má vstupní číselné meze a validaci konečnosti; tolerantní mobilní parser nelze chápat jako jejich náhradu.

## Vlastnictví a souběh

Před push a DELETE služba porovnává uložený `pen_configs_owner_user_id` s aktivním ID. Chybějícího vlastníka adoptuje, známou neshodu blokuje. Pokud scope, aktivní ID nebo čtení chybí, pokračování dovolí. Kontrola tedy není bezpodmínečný zákaz nejasné identity.

Současný úklid účtu už maže místní `pen_configs`, nastavení prostřiků a značky, ačkoli starší komentář služby tvrdí, že pera nepřepínací úklid nemaže. **Klíč vlastníka per se však v přečtených seznamech ani prefixech úklidu nemaže.** Když po přepnutí není na serveru nového účtu co obnovit a uživatel přidá nové místní pero, přetrvávající staré ID vlastníka může blokovat jeho zálohování. Úspěšná neprázdná obnova vlastníka nastaví znovu; prázdná obnova ho nemění.

Další doložené meze:

- Push nastaví busy až po asynchronním načtení per a ověření vlastníka. Dvě časná volání tak mohou současně odeslat dvě sady. Dokončení prvního vypne jediný bool, zatímco druhý stále běží.
- Pull nekontroluje generaci účtu. Řízená stará odpověď může být po změně ID použita a označena novým aktuálním vlastníkem. Vnější SyncService kontroluje svoji generaci až po návratu této dvojice operací; tím již provedený zápis nevrátí.
- Druhá kontrola prázdného seznamu a asynchronní zápis nejsou jedna atomická operace. Pero vzniklé před kontrolou je zachováno; vzniklé po ní může pozdější zápis stažené sady přepsat.
- Časy posledního push/prázdného pull patří instanci služby a samy se na změnu účtu neresetují. Také časovač nezachycuje původní účet události, zpracovává stav v době spuštění.

Tyto scénáře byly vykonány nad původní službou s řízenými úložišti a časem. Nejsou tvrzením, že proběhly na konkrétním telefonu; upozorňují na rozdíl mezi obecnými sliby v komentářích a skutečnými hranicemi metod. Aplikace nebyla změněna.

## Smazání a dva serverové kontrakty

Záloha používá GET/PUT `/api/v1/pens/configs` a DELETE s URI-kódovaným `pen_id`. Server pracuje jen s vlastníkem přihlášeného účtu. PUT aktualizuje přítomné konfigurace, obnoví jejich případný tombstone, ale chybějící konfigurace nemaže. Prázdný PUT neznamená smazání všech per. DELETE vytváří tombstone; opakování nebo nepřítomné ID vrací 204 bez odhalování jiného vlastníka.

Pokud explicitní DELETE selže offline, služba chybu zaloguje, ale neuloží trvalou frontu smazání. Pozdější push bez tohoto pera jeho serverový řádek neodstraní. Při další obnově se tak může stará konfigurace znovu objevit. Toto chování není rollback lokálního odstranění ani smazání historických dávek.

Druhý klient používá `/api/v1/pens/subtypes` a identitu `insulin_name`. GET přísně parsuje každý řádek; vadný prvek nevynechá. PUT odešle pouze podtyp a převezme odpověď, aniž by sám kontroloval shodu jejího názvu s požadovaným. Server normalizuje podporované aliasy aspart→novorapid, lispro→humalog, glulisine→apidra. Smazání tohoto mapování nemění podtyp již zachycený u historické dávky.

Zálohovací router nepropisuje `user_pen_configs.insulin_subtype` do `insulin_pen_subtypes`. Ukládání kopie konfigurace proto samo nemění serverové přiřazení IOB podle názvu. Mobilní stranu ověřuje 101 kontrol. Navazující [serverový rozbor](../api/pera.md) doplňuje 76 kontrol původních schémat, ORM a HTTP cest, včetně chybějících polí, duplicitních identit a omezení lomítka v cestě.

## Barva pera

Modrá a šedá jsou pevné volby. Vlastní barva má řetězec `custom:#RRGGBB`. Editor drží pracovní barvu odděleně a callback rodiče zavolá až potvrzením; Zrušit ji nepotvrdí. Pokud není použitelná předchozí vlastní barva, editor začíná teal. Výběr má vypnutou průhlednost a umožňuje zadání hex hodnoty.

Veřejný parser neznámé nebo neparsovatelné barvy vrací primární barvu tématu; pomocník uvnitř ovladače vrací null. Oba odstraňují všechny znaky # a neověřují přesnou délku šest hex číslic. Vadný řetězec s prefixem custom proto může být stále označen jako vybraná vlastní volba, ale zobrazen náhradní výplní. Kontroly ověřily číslo předané konstruktoru Color, nikoli skutečné vykreslení nebo kontrast Flutteru.

## Důkaz

Vykonány celé čtyři nové moduly služeb/klientů a dříve popsané závislosti, vybrané původní modely a tři původní čisté UI helpery. Čtyři čtení hodin služby zálohy byla výslovně nahrazena pevnými hodinami, Timer byl řízen přes Dart Zone. DAO, prefs, trezorová služba a Dio byly paměťové náhrady. Konečný výsledek 101/101 zahrnuje dvě doplněné kontroly zachovaného vlastníka; předchozí 99/99 se nepřičítá podruhé.
