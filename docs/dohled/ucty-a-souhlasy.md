# Účty a souhlasy: počty a nevyřízená obnovení

[Dohled](README.md) · [Souhlasy v telefonu](../uzivatel/souhlasy.md) · [Účet a data](../uzivatel/ucet-a-data.md) · [Ovládání](ovladani.md)

**GUIDE-DOHLED-SOUHLASY.** Stránka **Účty a souhlasy** ukazuje souhrnné počty účtů, rozhodnutí o jednotlivých účelech, úplnost textů souhlasů a dvě odlišné situace vyžadující pozornost: aktivní integraci bez doloženého souhlasu a udělený souhlas ke staršímu znění. Správce zde souhlas za uživatele neuděluje.

## Postup

1. Otevřete **Účty a souhlasy** a zkontrolujte čas i stav odpovědi.
2. Přečtěte počty účtů a rozhodnutí pro jednotlivé účely.
3. Zkontrolujte **Znění souhlasů**. Potvrzení úplnosti vyžaduje výslovně kladný výsledek kontroly katalogu.
4. Přečtěte **Sbíráme bez doloženého souhlasu**, včetně řádku neúplného zjištění. Nejde o tutéž veličinu jako čekání na nové znění.
5. V **Kdo se po změně znění nepotvrdil** ověřte lhůtu a skutečně oznámený přepínač zastavení po lhůtě.
6. Pro vývoj počtů otevřete historii 7, 30 nebo 90 dní; respektujte omezení její rekonstrukce níže.

## Účty a rozhodnutí

Počty celkem, aktivních, neaktivních a správců mají stejný význam jako na [Přehledu](prehled.md). Rozpis souhlasů zahrnuje aktivní účty včetně případných aktivních servisních účtů. Pro každý účel zobrazuje udělené a odvolané souhlasy; nejde o všechny historické změny rozhodnutí.

Tato agregace klasifikuje řádek podle časů: vyplněné `revoked_at` má přednost, jinak vyplněné `granted_at` znamená udělený souhlas. Chybějící řádek se započte jako neznámý. Existující řádek bez obou časů se však v současném rozpisu nezapočte do žádného ze tří sloupců. Součet sloupců proto nemusí pokrýt všechny aktivní účty a nulový sloupec neznámých není za této okolnosti potvrzením úplnosti. Jiná kontrola na téže stránce používá sloupec `status`; při nekonzistentní databázi se výsledky mohou lišit. Duplicita kombinace uživatel–účel vyvolá stav `conflict`. V takovém případě nelze souhrn číst jako bezchybný přehled; stránka duplicity neopravuje.

Agregát bez přímých identifikátorů není automaticky anonymní vůči člověku, který zná malou skupinu. Pro jednoho aktivního uživatele čísla popisují právě jeho rozhodnutí. Při zapnutém skrývání malých skupin může backend vrátit `suppressed`; neznamená to nulu souhlasů.

## Úplnost znění

Panel kontroluje, zda účely mají použitelný český text v katalogu. Nečitelnost katalogu, chybějící položka, prázdné či příliš krátké tělo a zástupný text mají odlišné důvody. Neznámá odpověď není zeleným výsledkem. Účel bez použitelného textu se nenabízí v katalogu a jeho udělení odmítá server chybou `409 consent_text_missing`.

Kladná kontrola znamená splnění implementovaných kontrol obsahu katalogu, nikoliv právní posouzení vhodnosti textu nebo doložení toho, co konkrétní uživatel skutečně přečetl. Schválené znění a odpovídající verze musí spravovat pověřený člověk. Dohled neobsahuje editor textů ani tlačítko publikace nové verze.

## Aktivní integrace bez dokladu

Kontrola porovnává aktivní účty, souhlas `third_party_integrations` a příznak aktivního připojení čtyř serverových integrací. Počet nevyplývá z důkazu právě přeneseného vzorku: aktivní připojení může být porouchané. Nadpis „Sbíráme“ je proto třeba číst jako zjištěnou kombinaci aktivní integrace a chybějícího dokladu.

| Údaj | Význam |
|---|---|
| Sbírá bez souhlasu | Součet účtů s aktivní integrací a odvolaným či chybějícím záznamem souhlasu. Účet se počítá jednou, i když má více integrací. |
| Z toho souhlas odvolal | Záznam existuje, ale `status` není `granted`. |
| Z toho chybí záznam | Pro účel chybí řádek souhlasu. |
| Nepodařilo se zjistit | Účty bez doloženého souhlasu, u nichž nebyla prokázána aktivní integrace, ale některou integrační tabulku se nepodařilo přečíst. Nepřičítají se k prokázaným případům. |

Nula prokázaných případů se nezobrazí jako úplné potvrzení, pokud část účtů zůstává neznámá. Samotné obnovení stránky souhlas ani připojení nemění. Náprava vychází z rozhodnutí uživatele a ze skutečného stavu integrace; obnovení staršího souhlasu a odvolání mají [konkrétní rozdílné dopady](../uzivatel/souhlasy.md).

## Starší znění a lhůta

Počítají se aktivní účty s uděleným souhlasem ke starší verzi, jen pro účely s použitelným textem a aktivní verzí. Při více aktivních verzích stejného účelu se bere nejvyšší číslo. Chybějící číslo udělené verze se považuje za starší. Odvolané a zcela chybějící souhlasy do této kontrolní skupiny nevstupují.

**Čeká na potvrzení** je počet různých účtů s alespoň jedním takovým účelem. **Nejdéle čeká** se odvozuje od vytvoření nynější aktivní verze, nikoliv od prvního zobrazení výzvy v telefonu. Stáří se počítá po celých 24 hodinách v UTC. **Po lhůtě** vyžaduje počet celých dní přísně větší než lhůta; při rovnosti ještě nevzniká.

Výchozí hodnota lhůty v aktuální konfiguraci je 10 dní, ale rozhoduje hodnota vrácená konkrétní instancí. Pokud lhůta není určena, počet po lhůtě je neznámý. Pole **Zastavuje po lhůtě** oznamuje zvláštní přepínač; výchozí stav je vypnutý. Jeho zapnutí se vztahuje jen na vyjmenované zastavitelné účely, nikoliv na plošné vypnutí péče a zdrojů. Přesné chování popisuje [příručka souhlasů](../uzivatel/souhlasy.md).

## Historie není úplný audit

Historie rekonstruuje počty z nynějších řádků uživatelů a souhlasů. Pro každý UTC den zjišťuje, které účty už byly vytvořeny, a u aktivních či administrátorských účtů používá **jejich dnešní příznak**. Pozdější deaktivace tedy změní i rekonstruovanou starší křivku aktivních účtů. Nejde o uložený historický snímek tehdejších oprávnění.

Souhlasy se započítají, pokud jejich čas udělení leží nejpozději v rozhodném okamžiku a čas odvolání je pozdější nebo chybí. Pokud současný řádek nezachovává všechny minulé cykly udělení a odvolání, křivka je nemůže obnovit. Počet souhlasů je počet řádků účelů, nikoliv počet osob. Uživatel se šesti účely může přispět šesti souhlasy.

Okno zahrnuje den dolní hranice až dnešek včetně; při sedmidenním výběru proto může vzniknout osm denních bodů. Body jsou označené koncem dne nebo aktuálním časem. Trend počtu účtů porovnává poslední hodnotu dvou sousedních oken, nikoliv průměr denních počtů. Chybějící či neplatná historie se nevykreslí jako nula.

**Kontrola:** `accounts_consents.html`, `_consent_breakdown`, `_reconsent_stav`, `_sber_bez_souhlasu`, `_consent_texty_stav`, `get_accounts_consents`, `get_history_accounts`, `reconsent_potreba.prehled_pro_dohled`; serverová projekce znovu ověřena 16. 10. 2026 v 51 syntetických kontrolách a historie v samostatném dokumentačním ověření s 63 kontrolami. Žádné skutečné souhlasy nebyly načteny ani změněny. [Serverový výklad](../technika/dohled-server-souhlasy-studie.md) uvádí přesné počty a meze.

Při zapnutém **Zastavuje po lhůtě** může být vedle textu ANO odznak **warn** (s ikonou otazníku): tento stav není ve společném překladu ani v množině varování horního pruhu. Samotný tento odznak proto souhrnný pruh nezbarví. Čtěte oznámenou hodnotu přepínače a skutečné chování ověřte podle provozních podkladů. Hláška **Zatím málo historických dat** se může objevit i při zastaralé historické odpovědi. [Technický průchod](../technika/dohled-ucty-souhlasy.md) uvádí 94 kontrol původní šablony a její přesné hranice.

Historie active a admin se zpětně rekonstruuje podle **současných** příznaků účtů. Historické souhlasy jsou počtem záznamů všech typů, nikoli počtem jedinečných lidí. Sedmidenní okno zahrnuje osm kalendářních bodů. Přesné hranice a omezení popisuje [historický průchod](../technika/dohled-server-historie.md).
