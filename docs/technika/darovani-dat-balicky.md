# Darování dat: jak backend připravuje balíček

[Uživatelský postup](../uzivatel/darovani-dat.md) · [API a oprávnění](../api/darovani-dat.md) · [Datový formát](darovani-dat-format.md) · [Provoz exporteru](../provoz/darovani-dat-exporter.md)

Darování dat připravuje oddělenou kopii vybraných zdravotních údajů. Výrobní část ji uloží do outboxu; aplikace umožňuje stažení a sdílení. Novější větev F9-S přidává samostatný [přenos do přijímací schránky](darovani-schrankou.md), automatický i ruční. Výroba, stažení, přijetí schránkou a převzetí výzkumníkem mají vlastní výsledky a žádný z nich sám nepotvrzuje všechny následující kroky.

Výrobní služby nyní používají formát **1.1.0** a samostatnou verzi exporteru **1.0.0**. Rozšíření F9-S přidává [odesílání do schránky](darovani-schrankou.md), F9-M pak [údaje o dárci a zvláštní souhlas](darovani-udaje-o-darci.md). Číslo backendu, migrace, sestavení telefonu a skutečné nasazení či instalace jsou samostatně doložené v [platnosti vydání](../zmeny/vydani.md). V této dokumentační kontrole nebyla spuštěna aplikace, databáze, šifrování ani skutečný export.

## Pojmy, které se při čtení nesmějí slít

| Pojem | Význam |
|---|---|
| Souhlas `data_donation` | Samostatně uložené rozhodnutí uživatele; může být neplatné i při existujícím nastavení darování. |
| `enabled` | Uživatel dovoluje přípravu dalších balíčků. Pozastavení jej vypne. |
| Darovací identita | Donor UUID, soukromý HMAC klíč, časový posun a odvolací kód. Udržuje návaznost balíčků jednoho dárce. |
| Datový balíček `.gbdonation` | ZIP s vybranými a pseudonymizovanými daty, následně zašifrovaný pro vybrané veřejné age příjemce. |
| Náhled | Buď předběžná ukázka s dočasným tajemstvím, nebo text z přesných bajtů již připravovaného balíčku. Tyto dvě cesty mají jiné významy. |
| Odvolací balíček `.gbrevoke` | Zašifrovaný podklad pro odvolání již předaných dat. Musí se dostat k příjemci odděleně. |
| `downloaded_at` | Serverová značka zapsaná po přečtení souboru a před vrácením HTTP odpovědi; žádné potvrzení doručení telefonu. |

## Rozdělení práce mezi moduly

| Modul | Odpovědnost a reference |
|---|---|
| `__init__` | Lehké konstanty formátu a exporteru; neimportuje celý systém. |
| `identita`, `souhlas`, `konfigurace`, `kategorie` | [Identita, podmínky, příjemci a výběr dat](../reference/backend/darovani-dat-identita-a-souhlas.md). |
| `model`, `cteni` | [Paměťové modely, sloupcový SQL výběr, údaje o dárci a kurzory](../reference/backend/darovani-dat-cteni.md). |
| `subjekt` | [Pásma věku a délky diabetu, zaokrouhlená výška a účelové brány](darovani-udaje-o-darci.md). |
| `pseudonym`, `nightscout`, `manifest`, `nahled`, `balicek` | [Posun, mapování JSON, manifest a šifrovací obal](../reference/backend/darovani-dat-format.md). |
| `sluzba`, `odchozi` | [Orchestrace, stavové přechody, soubory a úklid](../reference/backend/darovani-dat-sluzby.md). |

## Podmínky zapnutí

Dostupnost serveru má vlastní pořadí: procesní příznak darování, správně vybraní příjemci a dostupná knihovna šifrování. Dále musí konkrétní uživatel mít účinný souhlas, potvrdit plnoletost a vlastní původ dat a zapnout darování. `available=true` tedy ještě neznamená, že uživatel darování zapnul nebo udělil souhlas.

Souhlasová brána vyhodnocuje účel `data_donation`; pro kategorii cycle se samostatně ověřuje `data_donation_cycle`. Kromě `granted` deleguje na pravidlo zastavení po lhůtě nového znění. Výjimka, která z pomocníka doputuje až do wrapperu, vede k False. Některé vnitřní chyby však samotné pravidlo nového znění převádí na NEZASTAVENO, takže dříve udělený souhlas může zůstat účinný. Nelze proto tvrdit, že každá chyba všech vnořených kontrol automaticky zastaví export. Účelová pravidla a jejich vlastní meze popisuje [reference souhlasů](../reference/backend/darovani-udaje-a-ucely.md). Komentář o výchozím vypnutí není odečtem skutečného prostředí serveru.

Zapnutí porovnává uložené číslo verze souhlasu s částí před první tečkou v zaslané verzi. Kategorie normalizuje; povolené API intervaly jsou 1, 7 a 30 dnů. Samotný service helper převádí interval na int, ale tuto množinu znovu nevynucuje. Autoritu přístupu, potvrzovací těla a HTTP chyby uvádí [API darování](../api/darovani-dat.md).

<a id="calc-donation-categories"></a>
## CALC-DONATION-CATEGORIES: výběr a jádro

Katalog má patnáct kategorií. Šest tvoří povinné jádro: glukóza, inzulin, sacharidy včetně názvů jídel, záchranné sacharidy, profil a senzory. Zbývajících devět je výchozím stavem vypnutých; nově zahrnují body a cycle. Přímá normalizace vždy odmítne neznámé jméno, také při `prisne=False`. Přísná větev navíc odmítne vypnutí jádra, tolerantní je zachová zapnuté. Někteří volající před normalizací neznámá uložená jména odfiltrují; tuto toleranci nevytváří samotný helper.

Kategorie body zpřístupní váhu a HbA1c v čase a zaokrouhlenou výšku v subject.json. Kategorie cycle nestačí sama: musí projít zvláštní souhlasovou bránou; backend nyní předává pouze povolený stav těhotenství a důvod, že menstruační data nesbírá. Údaje o dárci jsou součástí jádrového profilu, pokud čtečka vytvoří nenull subjektový model.

Pro tabulkové čtení se vybírají explicitní sloupce. Pomocník `_jen_povolene` používá sjednocení katalogových sloupců; skutečný výběr zapnutých kategorií provádí už předcházející výběr dotazu. Přehled `SUBJEKT_SLOUPCE` sám mechanicky neomezuje každý SQL dotaz: subjektová čtečka načítá pohlaví, výšku a těhotenství a výstup omezí následnou projekcí. **Názvy jídel se předávají a opt-in kontakt může přidat e-mail do metadat.** Poznámky a fotografie se těmito projekcemi nevybírají. Přesné zdroje a výjimky uvádí [datový katalog](darovani-dat-format.md#datovy-katalog).

## Od zapnutí po hotový soubor

1. Při první aktivaci vznikne identita. Pokud po dřívějším odvolání není aktivní identita, vznikne nová a kurzor se vyprázdní. Nové balíčky pak mohou obsahovat znovu i starší data s jinými UID a posunem.
2. První zpřístupnění odvolacího kódu dostane časovou značku před databázovým commit a před HTTP odpovědí. Ztráta odpovědi může znamenat, že opakované zapnutí kód již nevrátí.
3. Ruční požadavek nebo plánovač založí `building` balíček s UUID a zvýší sekvenci identity. Tento zápis se commitne ještě před čtením zdravotních dat.
4. Builder znovu ověří server, účinný souhlas, enabled a aktivní identitu. Bezpečně přečte uložené tajemství; při nečitelnosti odmítne pokračovat, místo aby změnil identitu náhradním klíčem.
5. Zkopíruje nastavení a starý kurzor, zvlášť omezí cycle podle souhlasu a použije či uloží pásma dárce. Zachytí opt-in kontakt a případné společné označení serveru. Oddělená čtecí Session provede dotazy. Nový kurzor existuje zatím pouze v paměti.
6. Připraví pseudonymní model, Nightscout JSON, metadata, přesný náhled a manifest. Zkontroluje objem, sestaví ZIP a zašifruje jej pro vybrané příjemce.
7. Před zápisem souborů znovu zkontroluje obecný souhlas a diskové podmínky. Tato poslední kontrola již neopakuje zvláštní souhlas cycle, enabled, aktivní stav identity, kategorie, kontakt, společné označení ani příjemce. Změna během dlouhé přípravy proto nemusí změnit již zachycený obsah.
8. Zapíše šifrovaný soubor a vedlejší **nešifrovaný** text náhledu jako dvě oddělené souborové operace. Potom uloží ready, hash, počty, nový kurzor a další termín; provede rotaci a commit.

### Stav balíčku

| Stav | Kdy se používá | Co nedokládá |
|---|---|---|
| `building` | Řádek je trvale založený před samotnou prací. | Úspěšný obsah nebo existenci souboru. |
| `ready` | Builder zapsal soubory a commitnul metadata. | Převzetí telefonu nebo výzkumníka. |
| `sent` | Odesílací větev přijala HTTP 201 nebo 409 s kódem exists a commitnula stav. | Shodu již existujícího obsahu, vyzvednutí výzkumníkem nebo úplný místní výmaz. |
| `failed` | Byla zachycena chyba a podařilo se zapsat její stav. | Automatické odstranění každého možného zbytku. |
| `deleted` | Místní odstranění, například rotací. | Výmaz dříve sdílené kopie. |
| `deleted_revoked` | Místní datový balíček odstraněný při odvolání. | Dokončené odvolání u externího příjemce. |

<a id="calc-donation-read-cursors"></a>
## CALC-DONATION-READ-CURSORS: přírůstky a okna

Sekvenční zdroje jsou `glucose_readings`, `insulin_doses`, `meal_events` a `rescue_events`. Používají pár `change_txid/change_seq` a společný watermark načtený pro jedno sestavení. V každé tabulce se zpracuje nejvýše nastavený limit řádků v dávkách do 5000. Kurzor postupuje přes všechny přečtené řádky, také přes mock, kalibrace, prostřiky a jiné vynechané položky. Smazaný řádek se zpracuje dříve než tyto filtry a může vytvořit náhrobek.

Dalších čtrnáct zdrojů používá konkrétní časový sloupec. Patří sem také weight_readings a hba1c_readings: okno se vybírá přes updated_at, zatímco čas výstupní události nebo náhrobku vychází z measured_at. První okno začíná nejstarší hodnotou; další začíná předchozím koncem minus sedm dnů. Konec je nejvýše 365 dnů od začátku a současně nejvýše nynější čas. SQL hranice je začátek včetně, konec bez něj. Uvnitř volání se řadí podle času a id, do uloženého kurzoru se přenáší pouze čas.

**Doložená mez algoritmu:** konec dávky se porovnává s konstantou 5000, i když poslední požadavek může být kratší. Při limitech 7500 nebo 3750 může plná kratší dávka posunout kurzor na celý konec okna přes dosud nečtené řádky. Když tyto řádky leží před následným sedmidenním překryvem, mohou zůstat nepředané. Při dostatečně hustém překryvu a jiném limitu může naopak docházet k opakování starého úseku bez postupu. Toto omezení platí také pro nové časové řady váhy a HbA1c, které používají stejný okenní pomocník. Jde o podmíněný závěr z větví kódu; skutečný výskyt na databázi nebyl v dokumentačním běhu testován.

### Výmazové záznamy senzoru

Aktivní relace senzoru může dát dvě události se vstupními ID `id:start` a `id:stop`. Náhrobek smazané relace používá pouze původní `id`. HMAC proto vytváří jiný řetězec UID. Výzkumný importer porovnává UID přesně a nemá zvláštní mapování této dvojice. Za těchto podmínek nelze slibovat, že náhrobek sám smaže dříve importované start/stop události. Jde o samostatný zdrojový nález, ne důkaz provedeného nesprávného výmazu skutečných dat.

<a id="calc-donation-profile-export"></a>
## CALC-DONATION-PROFILE-EXPORT: profil, IOB a pásmo

Čtečka přebírá [historii profilových parametrů](historie-parametru-profilu.md) pouze pro profilovou entitu a její sledovaná pole. Celá historie libovolných app settings se tímto neexportuje. Bez historie použije aktuální povolené profilové hodnoty s `start=None` a důvodem mezery. Neodvozuje minulé ICR či ISF z dávek.

Hranice profilových změn sjednocuje se začátky a odvoláními IOB parametrů, mimo IOB zdroj `migrace`. Pro známý čas vybírá created <= čas a revoked > čas; pro neurčený počátek bere první známý řádek každého podtypu bez tohoto filtru. Druhé pravidlo je fallback, nikoli nezávislé doložení minulosti. Při opakovaném časovém klíči se přepíší jen profilové hodnoty posledního výstupu, ostatní metadata se zpětně celá nepřepočítají.

Před profilovým výstupem odstraní `timezone` a `data_source_preferences`. Historii pásma čte samostatně; první známou zónu aplikuje také zpětně a uvede čas její znalosti. Chybějící historii nahradí aktuálním pásmem s důvodem. Pozdější neznámou IANA zónu řeší sdílený helper návratem k Europe/Prague. To není důkaz skutečného pásma každého historického měření.

## Dva druhy náhledu

Předběžný náhled provede celkové SQL COUNT a odděleně ukázku z posledního dne s limitem 2000 řádků na tabulku a dočasným tajemstvím. Je dostupný i bez provozuschopného age šifrování; autorizační podmínky zůstávají na API. Celkové počty mohou obsahovat řádky, které skutečný mapper vynechá. Senzor zase může vytvořit dvě výstupní události z jednoho řádku. Profilová historie ani subjektové seznamy používaných inzulinů, senzorů a CGM zdrojů nejsou omezené stejným jednodenním filtrem. Tento předběžný náhled navíc nepředává opt-in kontakt a společné označení do přípravy metadat; není proto úplnou ukázkou všech metadat budoucího skutečného balíčku.

Náhled přiložený ke skutečnému balíčku vzniká z přesných již serializovaných datových bajtů. Uvádí jejich hashe; ze seznamu vezme prvních pět položek, z objektu obsahujícího jen seznamy prvních pět z každé sekce. Jiný smíšený objekt, například subject.json, vypíše celý jako jednu ukázku, tedy i s delšími vnořenými seznamy. Pět ukázek není horní velikost v bajtech. Vedle šifrovaného souboru zůstává tato ukázka v outboxu jako plaintext, včetně možných názvů jídel a opt-in kontaktního e-mailu z meta.json. Pevná věta náhledu o nikdy nepředávaném e-mailu či volném textu je širší než skutečně sestavované bajty a nesmí být vykládána jako jejich kontrola. Oprávnění a ochrana outboxu jsou proto součástí [provozního postupu](../provoz/darovani-dat-exporter.md).

<a id="calc-donation-lifecycle"></a>
## CALC-DONATION-LIFECYCLE: limity, čas a souběh

Výchozí objemové limity jsou 200 000 000 B nekomprimovaných souborů a 25 000 000 B šifrovaného balíčku. Kontrola probíhá až po alokaci a sestavení příslušného obsahu. Velikostní retry čte znovu, postupně s limity 120000, 60000, 30000, 15000, 7500 a 3750 řádků na tabulku. Další vypočtené snížení na 1875 již není sedmým pokusem. Nejde o garantovaný limit paměti procesu.

Semafor omezuje stavbu na jednu v aktuální event loop procesu. Nezamyká jiné worker procesy, změnu nastavení ani odvolání. Timeout 300 sekund začíná až po získání semaforu. Zrušení čekání na `asyncio.to_thread` nemusí zastavit již běžící práci ve vlákně; může po cleanup vzniknout pozdní soubor. Stavy building ani sekvence nejsou tímto obalem jednou distribuovanou transakcí.

Běžná rotace se pokouší držet nejvýše dvanáct ready datových balíčků, ale běžně vybírá pouze serverově označené stažené. Když jich není dost, může počet zůstat nad dvanácti. Při globálním zaplnění forced rotace přidá nestažené kandidáty a může odstranit alespoň jeden i pod limitem. Týká se jen aktuálního uživatele a nezahrnuje odvolací archivy. Limit tedy není prostá časová doba uchování ani pevná kvóta všech souborů.

Pozastavení nastaví enabled=False a ponechá souhlas, identitu a starší balíčky. Odvolání nejprve samostatně commitne odvolání souhlasu, potom se pokusí vypnout nastavení, odstranit ready/building data a revokovat aktivní identitu. Pokud zná kód a dostupné příjemce, může vytvořit `.gbrevoke` i při vypnutém příznaku darování. Chybějící archiv neznamená, že souhlas nebyl odvolaný; výsledek nese konkrétní důvod a případné údaje pro ruční předání.

Poslední souhlasová kontrola a následné čekání na souborové operace nejsou jedna atomická hranice s odvoláním. Bez společného zámku a opětovného ověření identity zůstává zdrojově možný souběh, kdy dříve zahájená stavba dokončuje publikaci během odvolání. Totéž časové omezení se týká samostatného cycle souhlasu: na konci se ověřuje pouze obecný data_donation. Zvláštní souhlas odvolaný po jeho počáteční kontrole může zanechat již zachycený těhotenský údaj v právě sestavovaném obsahu. Dokumentace z této implementace nevyvozuje absolutní příslib „po klepnutí už nemůže vzniknout žádný soubor“.

## Co musí kontrolovat další ověření

Zdrojová kontrola pokrývá všechny vlastní definice; neprokazuje fungování na konkrétních skutečných datech. Nevykonané referenční situace zahrnují chybný souhlas, nečitelné tajemství, různé časové zóny, tvrdé hranice velikosti, necelou poslední SQL dávku, senzorový náhrobek, přerušení zápisu a souběh odvolání. Jejich očekávání a meze jsou vedené samostatně v pracovní evidenci. Pro nasazení, klíče, migrace a obnovu platí [provozní postup](../provoz/darovani-dat-exporter.md) a poslední doložené vydání.

## Konkrétní referenční situace podle kódu

Tyto situace jsou ručně odvozená vysvětlení větví. **Nebyly v dokumentačním běhu vykonány** a nepředstavují potvrzení konkrétní DB, telefonu, šifrování nebo výmazu.

| Situace | Očekávání podle implementace | Podmínky a meze |
|---|---|---|
| categories={glucose:False}, strict=True | JadroNelzeVypnout; bez změny významu ostatních klíčů. | Přímý helper; HTTP mapování je samostatný kontrakt. |
| categories={glucose:False}, strict=False | Glucose zůstane True; jádro není odemčeno. | Tolerantní reader může předem odstranit neznámá jména. |
| unknown category v přímé normalizaci | ValueError, nikoli automatický export nové kategorie. | Přímý helper, ne caller předfiltrující katalog. |
| soft-deleted source=mock řádek | Náhrobek před mock filtrem. | Pořadí source větví. |
| glukóza is_calibration=True nebo value=None | Vynechání s příslušným dropped důvodem; kurzor po přečteném řádku postupuje. | Nejde o runtime SQL test. |
| insulin is_prime=True | Vynechání prime_pera, bez nové dávky v exportu. | Nezmění původní záznam. |
| okno má >7500 řádků a limit 7500; poslední požadavek 2500 je plný | len 2500<5000 nastaví posledni=None a kurzor=do přes nepřečtený zbytek. | Nález podmíněný skutečnou distribucí dat a dosažením tohoto velikostního pokusu. |
| okno má >3750 řádků a limit 3750; první požadavek je plný | len 3750<5000 může posunout celé do. | Žádný skutečný DB dotaz. |
| překryv 7 dnů obsahuje alespoň celý dělitelný limit řádků | Další kurzor může zůstat u starého úseku a opakovat jej. | Stagnace závisí na časovém rozložení a hranicích. |
| sensor live id=42 a potom smazaný id=42 | Živé UID vstupy sensor_sessions:42:start/stop, tombstone sensor_sessions:42; přesné UID příjemce nespojí. | Neprovádí HMAC ani importer; žádný skutečný ID42. |
| profilová historie chybí, aktuální profil existuje | Fallback startNone + historie_nezaznamenana; ne úplná stará platnost. | K9 historie je samostatně zdokumentovaná. |
| t=None a více IOB řádků téhož subtype | Použije první známý řádek bez časového revoked filtru. | Vstupní pořadí již created/id. |
| t přesně revoked_at starého IOB | Starý řádek neplatí, protože revoked > t. | Bez lékového dopočtu. |
| dva profilové body s týmž klíčem | Přepíše pouze hodnoty posledního výstupu; ostatní metadata se celá nepřepočtou. | Doslovná větev kódu. |
| ztracená enable odpověď po commit shown_at | Opakování může code již nevrátit. | Podmíněná síťová situace, bez skutečného požadavku. |
| všech šest velikostních pokusů nevyhoví | too_large; limit 1875 již nepoužit. | Bez alokace velkých dat. |
| soubor přesně na package/raw stropu | <= vyhoví této kontrole; ostatní podmínky se dál uplatňují. | Žádný skutečný zápis; limity konfigurace neodečteny z env. |
| 12+ hotových balíčků, žádný downloaded | Běžná rotace nemusí snížit počet na 12. | Datové ready, odvolací archivy vynechány. |
| forced rotace při globálním tlaku a méně než 12 vlastních ready | Může vybrat alespoň jeden včetně nestaženého. | Jen aktuální uživatel; nikoli globální úklid ostatních. |
| timeout během to_thread souborového zápisu | Task čekání může skončit, thread může později dokončit soubor po cleanup. | Zdrojově odvozený souběh, bez simulace. |
| revoke po poslední consent kontrole builderu před await writes/commit | Chybí společný zámek a finální identity/consent recheck; může dojít k souběžné publikaci. | Podmíněný race, nikoli doložený incident. |
| ConsentService.revoke commitne, pozdější část donation.odvolat selže | Souhlas může zůstat trvale odvolaný i při chybě odpovědi. | Dvě oddělené transakční hranice; nedává příjemcovo potvrzení. |
