# Mobilní cesta darování dat

[Uživatelský postup](../uzivatel/darovani-dat.md) · [API serveru](../api/darovani-dat.md) · [Serverové balíčky](darovani-dat-balicky.md) · [Formát](darovani-dat-format.md)

Následující počty zachycují původní přijatý F9 snímek; nepředstavují úplnou inventuru nové schránkové změny. Mobilní část poskytuje stav, sedmikrokový průvodce, změnu rozsahu, stažení a ruční sdílení i odvolání. Úplný výklad zahrnuje deset nových runtime souborů: **261 definic**, z toho 83 closures; doplňkově 145 jednotlivých field kontraktů. Pět existujících souborů má 220 zachovaných identit a pět nových definic, včetně čtyř closures. Pět nových testových souborů má 139 definic, z toho 75 closures, a 28 doplňkových polí. Pole se nepřičítají podruhé k raw inventáři. Jediný pasivní AST průchod zachytil 625 definic a nula syntaktických diagnostik; nejde o typovou kontrolu, build ani průchod telefonem. [Původ a rozsah](../vyvoj/overeni-dokumentace.md) · [Doklady](../vyvoj/overeni-dokumentace.md).

Nová [mobilní core vrstva](darovani-dat-mobil-core.md) z 25. 10. 2026 samostatně aktualizuje modely, HTTP klienta a Cubit: 113 definic = 84 zachovaných a 29 nových; 110 polí = 84 zachovaných a 26 nových. Původní identity a důkazy se nepřičítají znovu. Přesný nový pracovní zdroj má jeden vlastní pasivní AST průchod bez diagnostik; žádný nový aplikační nebo testový běh. [55 neprovedených příkladů](darovani-dat-mobil-core-priklady.md) rozlišuje kontakt/domácnost, schránkové výsledky, kompatibilitu a dílčí účinky. Další výklad UI a serverové/provozní přijetí této nové větve mají oddělené podklady. Navazující úzká delta proti historickému core107 přidala šest definic a osm polí. První start jejího nástroje skončil před čtením zdrojů; jediný úspěšný AST nových otisků má 113/110/0 a není přehráním staršího běhu.

## Hranice a zapojení

Nastavení má dlaždici `settings_donation_tile` v části soukromí, která otevírá `/donation`. Souhlasy přidávají účel `data_donation` s cestou na stejnou stránku. `_ConsentPurpose.cesta` vybírá navigační kartu místo přepínače. Karta čte udělení z již načtené `_granted`; nevytváří další dotaz při vykreslení. Po návratu a kontrole mounted spustí `_load`. Není to běžný přepínač `model_training`; u jeho UI názvu se pouze opravuje „anonymně“ na „pseudonymizovaně“.

`AppRouter` má dvě nové trasy v Menu větvi: `/donation` a `/donation/pruvodce`. Počet GoRoute stránek se mění z45 na 47, Menu z30 na 32; vlastní definice routeru z50 na 52. Globální auth/wizard redirect se nemění. Vložení dlaždice v Nastavení posouvá číslování několika closures; původní ID i role zůstávají podle akce/těla, aktuální lexikální název je veden zvlášť. Nové darovací klepnutí má kanonickou roli `donationOpen`, aby nespotřebovalo staré ID My data. [Přesné aliasy](../vyvoj/overeni-dokumentace.md).

`injection.dart:665–666` registruje jediný `DonationApiClient` nad `apiClient.dio`. Tento Dio má CookieManager, AuthInterceptor a ErrorTelemetryInterceptor. Darovací klient nepřidává vlastní token ani cookie jar. Přímé importy nových souborů nevolají kalkulačku dávky, IOB, alarmový řadič nebo Drift. Sdílení přesto používá již existující `AccountSwitchCleanup.smazExporty`; to je konkrétní souborový úklid, nikoli celé smazání osobních nastavení a alarmů.

## Datové modely a tolerantní parsování

| Vrstva | Přesná pravidla a meze |
|---|---|
| `_bool` | Přijme pouze skutečný bool. Text ani 0/1 nepřevádí. |
| `_int` | Bool odmítne; int ponechá; double zaokrouhlí `round`; String trimuje a použije `int.tryParse`. Nevaliduje nezápornost ani horní mez. NaN/nekonečno nemají ochranu před `round`. |
| `_str` | Neprázdný String ponechá bez trim; číslo převede na text. Samotné mezery neodmítne. |
| `_date` | Pouze neprázdný String přes `DateTime.tryParse`; neověřuje chronologii. |
| `_map`, `_list` | Map klíče převádí přes `toString`, možné kolize; ne-Map→{}. List vrací stejnou referenci; jiný typ→[]. |
| `_counts`, `_bools` | Uchovají jen převedené int nebo skutečné bool hodnoty. Chybějící počet nevymýšlejí jako 0, ale nečitelný celý kontejner je prázdný. |

Zdrojový obecný komentář „chybějící = null“ má konkrétní výjimky: `DonationStatus.available`, `enabled`, `recipientsOverriddenByEnv` a příznak alreadyShown mají fallback false; seznamy/mapy jsou prázdné. Naproti tomu velikost, ID, počet odstranění, souhlas nebo identita mají nullable údaje. Final kolekce nejsou hluboce neměnné a přímé konstruktory neprovádějí stejné parsování jako factory.

`DonationStatus.vychoziVyber` prochází pouze katalog. Povinné jádro vynutí true; potom má přednost nenulová uložená volba; potom známá volitelná kategorie dostane false a jiná `defaultOn`. Zachová tedy již uložené volitelné true, nepřidá chybějící jádro a u neznámé budoucí kategorie může použít serverový default. Interval přijme jen 1/7/30, jinak kDonationDefaultInterval, od RUN8 B8-M (5. 11. 2026) jeden den (dřív 7). Risk je soukromí, nikoli medicínský odhad.

## REST a převod chyb

| Metoda klienta | Požadavek a odpověď |
|---|---|
| `getStatus` | GET status→DonationStatus. |
| `putSettings` | PUT settings s categories/interval_days→DonationSettings. |
| `preview` | POST preview s jen přítomnými volbami; send/receive30s→DonationPreview. |
| `enable` | POST enable s categories,interval_days,adult_and_own_data:true,consent_version→DonationEnableResult. |
| `disable` | POST disable→DonationStatus. |
| `buildPackage` | POST packages→DonationPackage; nevyžaduje místně 202 ani building/ready. |
| `listPackages` | GET packages; přijme List nebo Map.packages; jen Map prvky. |
| `packagePreview` | GET packages/id/preview jako plain; String nebo toString, null→prázdno. |
| `downloadPackage` | GET packages/id/download jako bytes, receive 3min; null data→[]. |
| `deletePackage` | DELETE packages/id, bez místního mazání dřívější kopie. |
| `revoke` | POST revoke s confirm:true→DonationRevokeResult. |

Všechny cesty mají prefix `/api/v1/donation`. Sám klient neověřuje obsah checkboxů, lokální věk, povolené kategorie, kladnost ID, šifrování, limit 25MB nebo SHA staženého souboru. Některé DTO factory zvládnou nečitelnou odpověď jako prázdný model. Úspěšný Future tudíž není obecnou validací serverové smlouvy.

`DonationApiChyba.z` zpracuje pouze DioException; bez response vytvoří místní spojení. V Map data postupně čte error/detail/kořen, první vhodný code či kod a první reason_code. Prostý text uvnitř této Map přijme jen regexem malých písmen a podtržítek; holý String response.data takto neparsuje. `kodDuvodu` nejprve volí proStav+404→server_unsupported. Nově noveRozhrani+404/405 bez code i reasonCode také dává server_unsupported; jinak reasonCode, pak code odlišný od donation_unavailable a nakonec nevime. Nejde o skutečný odečet verze serveru. Pořadí může složit code a reason z různých obálek. `textDuvodu` má vlastní věty známých kódů; null/prázdno/nevime obecnou větu a jiný kód parametrizovaný fallback s kódem.

## Stav hlavní stránky

Aktuální celý výklad UI obsahuje [stav, balíčky, editor a dokumenty](darovani-dat-obrazovky-a-dokumenty.md), s [uživatelskými kroky](../uzivatel/darovani-stav-a-dokumenty.md). Čtyři zdroje mají 114 jednotek = 76 zachovaných + 38 nových, 32 doplňkových polí a 56 rolí. Core modely/HTTP/Cubit i průvodce mají vlastní přesné podklady a nepřičítají se znovu.

Hlavní nadpis upřednostní unavailable před enabled. Spinner je jen první loading s null statusem, další obnova může zachovat starý obsah. Obnovit a Dokumenty jsou bez busy brány; akce mají vlastní available/enabled/busy podmínky. Kontakt/domácnost, schránka, poslední send a další termín jsou samostatné osy.

Share/náhled karta nabízí také pro sent, ale současný server čte soubor jen při ready a jinak vrací 410. Odvolací dialog drží původní snapshot i po send; editor vychází z dřívějšího statusu a má zvláštní email/cycle brány. Dokumentový prohlížeč mění jazyk bez generation guardu a jeho pruh je řízen posledním modelem. [Přesné kontrakty a společné nálezy](darovani-dat-obrazovky-a-dokumenty.md).


## Průvodce a jednorázový kód

Celý současný průchod a všechny navazující brány popisuje [průvodce, kontakt a samostatný cyklus](darovani-pruvodce-kontakt-cyklus.md). Po GET se zachová platný uložený interval 1/7/30; při chybějícím nebo neplatném údaji používá průvodce novou náhradu 1. Krok Jak často je informační, bez voliče, a platné starší 7/30 nepřepisuje. Samostatný editor volič intervalu nadále má. Cyklus se v novém průvodci resetuje na false a ukáže se jen při dostupném textu vlastního účelu. Zapnutí cyklu otevře samostatnou stránku; návrat true je místní potvrzení, nikoli ještě serverové grant.

Přechod na index 3 znovu načte náhled, na index 4 případně texty. Dále v náhledu vyžaduje jen nenulový model a konec loading; neprázdnost všech polí neověřuje. Serverový router nepředává interval službě náhledu; počty a vzorek mají vlastní rozsah. [Serverová příprava](darovani-dat-balicky.md).

Brána zapnutí vyžaduje oba checkboxy, text, verzi, !zapinam a available. Postup je základní grant, případný samostatný grant cyklu, enable, pokus o zabezpečené uložení kódu a případný PUT kontaktu/domácnosti. Enable dostane očištěnou mapu při chybějícím cyklickém potvrzení/textu/verzi. Následný optional PUT používá původní výběr; server ale cyklický souhlas nezávisle ověřuje před náhledem i skutečným čtením. Výsledek enable se nepodmiňuje enabled==true.

Optional PUT se volá pouze při efektivním kontaktu nebo domácnosti true. Při vypnutí obou dřívějších true se může vynechat a zachovat staré serverové hodnoty; editor známé false odesílá. Chyba provedeného PUT nevrací enable a zobrazí se až na Hotovo. [Přesná podmínka a postup](darovani-pruvodce-kontakt-cyklus.md#vypnutí-obou-starších-voleb).

Trezor používá jeden klíč `donation_revocation_code`. Zápis vrací bool, čtení null, kontrola přítomnosti false; smazání void. Zápis a mazání logují jen typ chyby; čtení a kontrola přítomnosti chybu potlačí bez logu. Karta kódu umí schránku, textové sdílení a nový pokus zápisu. Její `_ulozeno` vznikne jednou z rodičovského uzUlozeno, chybí didUpdateWidget a callback do rodiče. Ruční úspěch proto nezmění rodičovské `_kodUlozen` pro varování při odchodu. Pokračovat na indexu 5 nastaví zobrazovací `_kod` na null a přejde na index 6 bez takového varování. Model `_vysledek` může dál držet původní `revocationCode`; tato větev neprokazuje odstranění všech kopií kódu z paměti.

PopScope po zapnutí blokuje obvyklé pop a deleguje zavření. Pouze index 5 s nenulovým kódem a rodičovským !kodUlozen se ptá na odchod; při potvrzení vyprázdní zobrazovací pole `_kod`. Kopii v `_vysledek.revocationCode` tím nemaže. Předzapínací kroky lze opustit běžným zpět. Hlavní tlačítko je Flexible/Align s heightFactor1, aby spodní lišta nezabrala celou volnou výšku; vizuální telefonní měření zde nebylo provedeno.

## Stažení, sdílení a mazání

Cubit před downloadem zavolá stávající úklid exportů starších jedné hodiny. Pouze přímé soubory v `<temp>/exports` s lastModified striktně před prahem jsou kandidáty; úklid má vlastní potlačování chyb. Pak download→adresář→create recursive→writeAsBytes(flush:true)→share cesty. Soubor po sdílení nesmaže. Injekce poskytovatele adresáře sama nenahrazuje dřívější volání smazExporty.

Název hledá klient první regexovou shodou filename v Content-Disposition, trimuje a nahrazuje nepovolené znaky podtržítkem. Hlavičkovou větev odmítne při prázdnu, tečce či dvou tečkách. Fallback po sanitizaci tutéž kontrolu neopakuje. Nezajišťuje unikátnost názvu, RFCfilename* nebo kompletní platformní pravidla. Fallback používá donationId balíčku, jinak balicek-ID, a příponu gbdonation/gbrevoke podle kind.

Server zapisuje downloaded_at a commitne před vrácením Response. Pozdější selhání mobilního zápisu či share tento čas nevrací. Systémový share nemá smlouvu příjemcova potvrzení. Serverové DELETE a místní úklid se netýkají kopií uložených jinou aplikací nebo u výzkumného příjemce.

<a id="castecne-vysledky-a-soubeh"></a>
## Částečné výsledky a souběh

| Hranice | Doložený význam zdroje |
|---|---|
| Grant→enable | První zápis může uspět a druhý selhat; mobil nemá rollback. |
| Server vydal kód→odpověď nedorazila | shown_at vzniká před commit/odpovědí; nový enable jej nemusí znovu vrátit. |
| Enable→trezor→mounted | Opuštění obrazovky nezabrání již rozběhnutému zápisu kódu. |
| Obnova statusu a seznamu | Požadavky nejsou jediný atomický snapshot; překrývající se načtení nejsou seřazena. |
| Download→soubor→share | Čas downloaded_at může být uložen i bez místního souboru; místní soubor může zůstat i bez sdílení. |
| Pauza→běžící builder | Enabled=false neruší rozběhnutý builder; konečná brána služby znovu kontroluje souhlas, ne enabled. |
| Revoke→běžící builder | Kontrola souhlasu před zápisem není společný zámek s odvoláním; nelze tvrdit absolutní závodovou garanci podle věty UI. |
| Revoke→místní delete | Cubit vyhodnotí absenci výjimky jako úspěch; smazání trezoru může selhat bez výsledkového příznaku. |
| Revoke bez zprávy | Normální serverový výsledek může být revoked=true a bez gbrevoke; důvod a ruční údaje mohou být nullable. |
| Ready zpráva→share selže | Výsledkový dialog jen ukáže chybu a automaticky neodhalí ruční údaje. |

AuthInterceptor označuje každý požadavek generací právě načteného tokenu pro ochranu obnovy 401. Starý token po změně účtu se nemá použít k refresh/retry/logout nového účtu. To je užší smlouva než opt-in `GeneraceUctuPozadavku.oznacit` s původní generací celé operace. Darovací klient toto opt-in extra neposílá. Není zde celková generace přes grant, enable, download, zápis a share; pozdější požadavek může načíst jiný aktuální token a místní vedlejší účinek může doběhnout po account cleanup. Jde o odvozené možnosti větví, nikoli doložený incident nebo uskutečněný přenos mezi účty.

Do AccountSwitchCleanup.trezorOsobni přibyl klíč kódu; seznam má nyní 54 položek oproti 53. Každé smazání se chytá samostatně a úklid exportů je oddělený. Staré RAM důkazy celého cleanup těla zůstávají historickými důkazy konkrétních starých SHA; nepovyšují se na nové vykonání této F9 delty. MyData nyní před vlastními potvrzeními výmazu nabízí samostatný darovací předkrok, pokud DI zná klienta. Chyba zjištění jej neblokuje; uživatel může pokračovat bez odvolání. Přijetí revokační zprávy, vnější DELETE souboru schránky a výzkumný výmaz jsou různé výsledky. [Přesný současný tok](odvolani-pred-vymazem.md).

## Časová osa a hranice ověření

Celých 20převzatých zdrojů včetně testů odpovídá po normalizaci konců řádků F9commitu20939a75 z23. října 2026; pět historických předobrazů přesně odpovídá dříve přijatým SHA. Původní specifikace i transportní fixture ještě obsahují staré vyloučení názvů jídel. Pozdější rozhodnutí variantaC, aktuální mobilní texty, backendový čtenář/export a skutečný zdroj souhlasového textu je zahrnují. Příručka používá poslední doložený stav. [Časová osa](../vyvoj/overeni-dokumentace.md).

Datované provozní doklady z 25. října uvádějí backend **1.47.0** se schématem **0106** v **15:44**, dohled **1.17.5** v **15:46** a sestavení APK **1.36.0+50** v **16:18**. Majitel hlásí instalaci APK v **17:09**; nejde o zde provedený průchod telefonem nebo darováním. Provozní zápis zároveň uvádí darování vypnuté a nenastavenou schránku. Skutečné prostředí ani souhlasy konkrétního účtu nebyly dotazovány. [Matice vydání](../zmeny/vydani.md) rozlišuje zdroj, sestavení, nasazení a hlášení instalace.

V tomto bloku se neprovedl nový test aplikace, HTTP, DB, login, build, plugin, telefon ani skutečné sdílení. Všechna uvedená referenční očekávání jsou ručně odvozená a nevykonaná. Syntaktická kontrola pasivním parserem není typové ověření Dio/Flutter ani účtové izolace. [Nové testové zdroje](../reference/mobile/darovani-dat-testy.md) · [Individuální reference](../reference/mobile/darovani-dat-modely-a-api.md).

## Tři pravidla mobilního zpracování

<a id="calc-donation-mobile-selection"></a>

### Počáteční výběr a interval

Identita CALC-DONATION-MOBILE-SELECTION. Modelový výběr prochází pouze katalog: povinné jádro true, pak uložený bool, pak známé volitelné false a jinak defaultOn. Modelový getter intervalu ponechá 1/7/30, jinak vrací kDonationDefaultInterval, od 5. 11. 2026 jeden den (dřív 7); používá jej editor. Průvodce oproti tomu po GET vždy vypne cycle a má vlastní intervalovou náhradu 1 při null/neplatné hodnotě, zatímco platné 7/30 zachová. Informační krok žádný interval nemění. [Úplné rozlišení vrstev](darovani-pruvodce-kontakt-cyklus.md#interval-tři-odlišné-vrstvy). Nová core vrstva doplňuje nullable kontaktní/domácnostní schopnosti, sVolbami bez clear přes null, jednoduchý e-mailový regex a rozdíl vynechaného versus explicitně false payloadu. Úplný kontrakt má [nová technická kapitola](darovani-dat-mobil-core.md#kontakt-domácnost-a-rozdíl-mezi-null-a-false); nejde o osobní nebo klinický výpočet. Modelový fallback kDonationDefaultInterval (od 5. 11. 2026 jeden den, dřív sedm) používá editor, nový průvodce po GET používá vlastní náhradu kDonationWizardInterval, rovněž jeden den. Deklarovaná cycle navíc podléhá samostatnému textu a souhlasu v calleru.

<a id="calc-donation-mobile-error-and-gates"></a>

### Důvod chyby a dostupnost akce

Identita CALC-DONATION-MOBILE-ERROR-AND-GATES. Při proStav má HTTP 404 první prioritu server_unsupported. Nové rozhraní používá stejný důvod také při 404/405, jen když chybí code i reasonCode; potom reasonCode předchází code a obecné donation_unavailable se vynechá. Dostupnost, enabled, pracuje, nullable schopnost schránky a přítomnost identity či souhlasu zůstávají oddělené. [Nová core kapitola](darovani-dat-mobil-core.md#chyby-a-kompatibilita-rozhraní) také rozlišuje nenull send DTO od ověřeného status sent. Jde o UI/klientský kontrakt, bez náhrady serverové autorizace nebo důkazu doručení. Průvodce navíc rozlišuje nenulovou podporu kontaktu/domácnosti, syntaktickou e-mailovou bránu a samostatný cyklický text s místním potvrzením. Nové 404/405 rozhraní je nutné posuzovat zvlášť od statusové cesty. [Konkrétní průvodcovské brány](darovani-pruvodce-kontakt-cyklus.md#načtení-a-sedm-kroků).

<a id="calc-donation-mobile-file-and-display"></a>

### Název souboru, velikost a datum

Identita CALC-DONATION-MOBILE-FILE-AND-DISPLAY. Klient hledá filename v hlavičce a sanitizuje jej; samostatný fallback nemá všechny stejné závěrečné kontroly. Nejde o obecný parser filename*. Velikost menší než 1 000 se zobrazí v B, pod 1 000 000 v kB po dělení 1 000 a jinak v MB po dělení 1 000 000. kB/MB mají jedno desetinné místo; jazyk en ponechá tečku a ostatní větve ji nahradí čárkou. Není zde další větev GB ani odmítnutí záporného vstupu. Datum používá toLocal: en dostane rok-měsíc-den s dvoumístným měsícem/dnem, ostatní den. měsíc. rok. Zobrazení není ověření úplnosti bajtů nebo správnosti původního časového pásma.
