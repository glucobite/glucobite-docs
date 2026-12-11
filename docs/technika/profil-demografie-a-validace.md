# Profil backendu: uložení, dobrovolné údaje a validační meze

[Uživatelský profil](../uzivatel/profil-a-mereni.md) · [API](../api/profil-a-mereni.md) · [Všechna pole](../reference/backend/profil-pole-a-validace.md) · [Historie parametrů](historie-parametru-profilu.md) · [Darování](darovani-dat-balicky.md) · [Vydání](../zmeny/vydani.md)

Profil je jeden současný záznam přihlášeného účtu. Obsahuje osobní údaje, vybrané tělesné hodnoty a parametry používané dalšími částmi aplikace. Není celou historií vážení, laboratorních odběrů nebo změn všech osobních údajů. API, úložiště, mobilní formulář a výzkumný export jsou různé vrstvy. Tato kapitola popisuje aktuální serverový zdroj z 25. října 2026; samotnou dostupnost konkrétní instalace určuje odkazovaná matice vydání.

## Jak čtení a uložení navazují

1. Mobilní klient žádá GET `/api/v1/profile` s přihlášením. Router získá vlastníka z ověřovací závislosti a filtruje jeho user_id. Nepřebírá ID jiného člověka z těla požadavku.
2. Když profil dosud neexistuje, GET vrátí celý výsledek null. Tím jej nezaloží. Existující profil může mít jednotlivé nepovinné položky null; to je jiný stav než chybějící řádek. AuthService při běžné či studijní registraci vytváří řádek profilu i bez osobních údajů; první prázdný formulář proto automaticky neznamená, že GET vrátil celý null.
3. PUT stejné cesty nejprve ověří vstupní schéma. Běžné neplatné hodnoty se odmítají před samotným handlerem; oprava nesmí být nahrazena libovolným číslem jen kvůli průchodu mezemi.
4. Handler řádek najde nebo připraví nový. Zpracuje pouze skutečně zaslaná pole. Vynechané pole zachová, výslovné null přiřadí jako None. U nově vytvářeného řádku je nutné rozlišovat toto přiřazení od následného uplatnění konkrétních serverových defaultů při INSERT; živé DB chování se zde nezkoušelo.
5. Sdílenou mapu preferencí sloučí zvlášť. Ostatní hodnoty přiřadí, nastaví updated_at na aktuální UTC čas a provede commit. Pak obnoví objekt, zapíše log se jmény měněných polí a sestaví úplnou odpověď.
6. Odpověď je kontrolní stav uloženého profilu, nikoli potvrzení všech případných místních kroků telefonu nebo budoucího výzkumného předání. Datované váhové/HbA1c body se samotným PUT tohoto routeru nevytvářejí.

## Dobrovolné pohlaví a těhotenství

| Položka | Povolené nové hodnoty | Jak vyjádřit neuvedení |
|---|---|---|
| `sex` | `female`, `male`, `other`, `undisclosed` | `null` hodnotu vyčistí; vynechání ji nemění. |
| `pregnancy_status` | `pregnant`, `not_pregnant`, `undisclosed` | `null` hodnotu vyčistí; vynechání ji nemění. |

`undisclosed` je výslovně vybraná uložená odpověď. Null znamená, že hodnota není uložená. Tyto stavy se nepovažují za pohlaví, diagnózu nebo kladné/negativní tvrzení o těhotenství. Server zde nepřidává trim ani převod velkých písmen; například `Female` nebo ` female ` nejsou uvedené Literal hodnoty. Neověřuje společně kombinaci pohlaví a těhotenství. Případné chování mobilního ovládání je samostatná implementace, nikoli další podmínka tohoto API.

ORM ukládá dva nullable řetězce délky 16. Aktuální vstup je užší než tato úložná deklarace. Výstup má Optional[str], takže může přečíst dřívější neznámý řetězec; opětovné odeslání téhož řetězce dnešní Literal vstup může odmítnout. Po chybě proto ověřit skutečný serverový stav a nevyvozovat úspěšnou normalizaci pouze z toho, že údaj přišel při čtení.

Pro osobní uložení těchto polí router nemá zvláštní darovací souhlasovou bránu. Uložení samo souhlas neuděluje ani nevytváří darovací identitu. Neprovádí výpočet dávky, IOB nebo alarmové rozhodnutí z nové demografie. Není to klinická validace biologické nebo zdravotní informace.

## Ostatní hodnoty a jejich jednotky

[Tabulka vstupních mezí](../api/profil-a-mereni.md#pole-částečné-aktualizace-profilu) a [přesná reference všech polí](../reference/backend/profil-pole-a-validace.md) uvádějí každý rozsah a typ. Váha je v kg, výška v cm, profilové HbA1c v procentech, glukózové cíle v mmol/L, ICR v g/U a ISF v mmol/L/U. Uložitelné rozmezí není individualizovaná léčebná mez. Výchozí číselný komentář nebo název resetovacího tlačítka sám není externí odborný důkaz.

Historická data narození, diagnózy a HbA1c musejí být přísně před dneškem serveru. Dnešní datum se odmítne, i když už nastal konkrétní čas odběru. Termín návštěvy má offset/Z a podmínku minulosti těchto tří dat nemá. Vzájemné pořadí narození a diagnózy se zde nekontroluje.

Jméno, příjmení a adresa se před typovou kontrolou oříznou a prázdný text se převede na null. Pásmo se ořízne a ověří přes ZoneInfo; nepodporované jméno se odmítne. Jazyk se normalizuje na základ cs/en; nepodporovaný základ se uloží jako null. Jeho délková mez se uplatní ještě před následným normalizačním validátorem.

FiniteFloatModel nastavuje allow_inf_nan=False pro vstupní schéma. V kombinaci s Field mezemi chrání deklarovaná numerická profilová pole. To nenahrazuje samostatnou kontrolu libovolného obsahu netypované mapy preferencí a výstupní model nedědí stejné vstupní číselné meze. Zde nebyly frameworky ani jejich validátory znovu spuštěny.

## Sdílené preference se ukládají jinak

Vynechané data_source_preferences zachová celou starou mapu. Celá zaslaná hodnota null ji vyčistí. Jiný zaslaný dict vytvoří mělkou kopii: nezaslané klíče zůstanou, zaslaný vnořený klíč se nahrazuje jako celek.

Podklíč cgm přijme pouze helperem uznaný režim a zdroj. Přijetí preferred ověřuje ID v registru known_guards; samo nepotvrzuje připojený účet poskytovatele nebo dostupné měření. Neplatné cgm včetně null se přeskočí a předchozí klíč zůstane; null tedy není obecné odstranění tohoto podklíče. Podklíč isf_nesouhlas_nechat je samostatná dvojice rucni/vypocteny v mezích 0,5–10; helper převádí float a zaokrouhluje Python round na dvě místa. Null tento jediný klíč odstraní, neplatná dvojice zachová starou. Konverze může přijmout numerický text i bool; není to nový výpočet ISF. Ostatní klíče router přebírá i s null bez téže speciální kontroly. Odmítnutý payload může být uveden v logu v omezeném repr, což neznamená významovou anonymizaci obsahu.

## Historie a darovací výstup mají vlastní hranice

PUT označuje session zdrojem api_profile. Globální listener historie ale sleduje jen svůj pevný seznam jedenácti parametrů. Pohlaví a těhotenství, stejně jako osobní jména nebo přesná data narození a diagnózy, se tímto samotným štítkem nestanou historizovanými položkami. Historii všech změn těchto nových údajů proto nelze z tohoto mechanismu slíbit.

Výzkumná čtečka bere pro subject.json aktuální sex, výšku a těhotenství. Její profilový SELECT je načítá i při vypnuté body/cycle kategorii a teprve výstupní projekce uplatní jednotlivé brány. Pohlaví je součástí základního profilu, výška má body podmínku a těhotenství účinnou cycle větev se zvláštním souhlasem na straně volajícího. Samostatný cycle.json tato aktuální cesta nevytváří, přestože jej starší komentář modelu zmiňuje. Žádná zdejší změna sama nedokládá předání dat příjemci.

Věková a diabetická pásma mají vlastní zmrazení darovací identity. Profilový PUT je nepřepočítává a nepřepisuje hotové balíčky. Pozdější změna profilu proto nemá být vykládána jako oprava všech dříve vytvořených kopií. Přesný datový výběr a omezení poslední souhlasové kontroly popisuje [technika darování](darovani-dat-balicky.md).

## Chyby, opakování a návrat

Chybějící přihlášení a neplatný vstup řeší autentizační a validační vrstva. Samotný handler nemá vlastní catch pro DB chybu, souběžné založení, refresh nebo serializaci. Zápis není chráněn podmínkou verze ani společným řádkovým zámkem. Mělké slučování proto samo neřeší souběžné requesty nad starou kopií mapy.

Pokud po odeslání nepřijde jistý výsledek, nejprve znovu načíst profil a porovnat hodnoty. Chyba refresh, logu nebo odpovědi může nastat po úspěšném commitu. Prázdné opakování může znovu posunout updated_at a při prvním použití založit profil; nelze je vydávat za operaci bez účinků. Při chybě formuláře je navíc nutné podle uživatelského návodu zkontrolovat místní historii a připomínky, protože telefon má další samostatné kroky.

## Platnost a důkazy

Oba celé aktuální zdroje mají 12 zachovaných definic a 83 doplňkových položek; nevznikla nová primární funkce. Čtyři těla se změnila: ORM model, oba API modely a mapper. Ostatních osm těl je shodných s ověřenými starými bytes, ale například GET a PUT pracují s rozšířenými modely. Shodné tělo není samo důkaz stejného celého kontraktu.

Historických 115 kontrol z 9. října 2026 zůstává doloženo s původními SHA, RAM SQLite a výslovnými náhradami závislostí. Nezahrnují aktuální demografická pole, skutečné HTTP, přihlášení, PostgreSQL, nasazení nebo klinické převzetí. Nové příklady níže jsou pouze ručně odvozené a **NEBYLY PROVEDENY**.

| Situace | Ruční očekávání |
|---|---|
| GET bez řádku | Celý výsledek je null; nevzniká profil. |
| Existující profil bez demografie | Odpověď obsahuje oba klíče s null. |
| Vyplnit pohlaví | Vstup přijme hodnotu; jiné vynechané položky zachová. |
| Neuvést pohlaví výslovně | Uloží řetězec undisclosed, nikoli null. |
| Vyčistit pohlaví | Přiřadí None této položce; jiné vynechané pole nemění. |
| Vynechat demografii | Původní sex/pregnancy_status se tím nemaže. |
| Neznámý kód | Literal vstup jej odmítne před handlerem. |
| Jiná velikost písmen | Není automaticky normalizováno na female; odmítnutí. |
| Krajní mezery kódu | Nepoužije textový blank_to_none; odmítnutí. |
| Bez cross-field podmínky | Samostatné enumy jsou povolené; router nemá společný validátor jejich kombinace. |
| Dnešní historické datum | Odmítne d >= date.today(); skutečné hodiny ani model se zde nespouštějí. |
| Včerejší datum | Projít může tato časová podmínka; neprokazuje pravost odběru. |
| Kontrola bez pásma | AwareDatetime požaduje časové pásmo; příklad se neodeslal. |
| Délka/obsah cíle | Jednotlivé rozsahy dovolují hodnoty; tento router společně neověří cíl uvnitř pásma. |
| Jméno jen mezery | Before validátor převede na None. |
| Jazyk slovenský | Po délkové validaci normalizuje nepodporovaný základ na None. |
| Pásmo neznámé | ZoneInfo větev vede k validační ValueError; bez skutečného systémového pokusu. |
| Celá mapa null | Vyčistí celou sdílenou mapu. |
| CGM podklíč null | Speciální helper odmítne podklíč a dosavadní cgm zůstane. |
| ISF podklíč null | Odstraní jen tento klíč. |
| ISF číselné texty | Přímý pomocník používá float, takže číselné texty nejsou striktně odmítány podle původního typu. |
| Prázdný PUT | Může založit profil; updated_at nastaví vždy, není obecný no-op. |
| Chyba po commit | Profil už může být uložený; nejprve ověřit GET, neopírat závěr jen o chybu odpovědi. |
| Profil bez darovacího souhlasu | Profilový router nemá vlastní donation consent gate; uložení ale souhlas neudělí a samo data neodešle. |

## Další ručně odvozené hraniční příklady

Následující doplnění jsou **NOT_EXECUTED**: nebyl vytvořen DTO/ORM objekt, spuštěn validátor, request, logger ani DB. Ukazují zdrojovou větev, nikoli vyzkoušenou HTTP odpověď.

| Definice a vstup | Ručně očekávaný výsledek | Hranice |
|---|---|---|
| `UserProfile` — Pouze UserProfile(user_id=7) jako zdrojový scénář. | Konstrukce objektu není důkaz uloženého řádku ani všech serverových defaultů. | Žádná skutečná instance nebyla vytvořena. |
| `ProfileResponse` — user_id=7 a ostatní vynechaná pole při konstrukci. | Schéma má ostatních 25 výchozích None. _to_response ale normálně předá všech 26 hodnot. | Žádné DB/klinické fallbacky. |
| `ProfileUpdateRequest` — eating_window_start=22, eating_window_end=2. | Obě čísla splňují individuální rozsah; toto schéma nemá start<end pravidlo. | Nedokládá správnost či interpretaci nočního okna downstream. |
| `ProfileUpdateRequest.blank_to_none` — 123 jako přímá pomocná hodnota. | 123 beze změny. | Pozdější Pydantic typová validace je jiná vrstva. |
| `ProfileUpdateRequest.timezone_must_be_iana` — ' Europe/Prague ' | Europe/Prague, pokud je klíč v lokální TZ databázi dostupný. | Předchozí délka 64 se týká nezkráceného vstupu. |
| `ProfileUpdateRequest.locale_must_be_supported` — ' EN_us ' | en. | Samostatný validátor, typ a max délka již před ním. |
| `ProfileUpdateRequest.locale_must_be_supported` — 'en-??' | en. | Kontroluje základ, nikoli celou jazykovou značku. |
| `_isf_nechat_payload` — {rucni:"2.345",vypocteny:4,extra:8}. | (True,{rucni:2.35,vypocteny:4.0}); extra odpadne. | Ruční odvození float/round, nikoli výpočet doporučeného ISF. |
| `_isf_nechat_payload` — {rucni:True,vypocteny:10}. | True se převede na 1.0 a oba rozsahy projdou. | Není striktní JSON číslo. |
| `_isf_nechat_payload` — {rucni:0.49,vypocteny:2}. | (False,None). | Rozsah se kontroluje před zaokrouhlením. |
| `_merge_data_source_preferences` — existing={other:{a:1,b:2}}, incoming={other:{a:9}}. | other je nově jen {a:9}, vnořené b se neuchová. | Neznámý klíč se nepodrobuje deep merge. |
| `_merge_data_source_preferences` — Dva PUT vyčtou stejnou starou mapu a každý změní jiný klíč. | Jednotlivý merge zachová své staré klíče, ale pozdější zápis celé mapy může ztratit druhou souběžnou změnu. | Žádný zámek ani atomický SQL merge v handleru. |
| `_to_response` — Načtený profil s weight_kg=None a target_low=None. | Obě None se předají do DTO; zde se nedoplní hmotnost ani 3.9. | Default serveru a fallback čtenáře jsou jiné vrstvy. |
| `update_profile` — Změna pouze data_source_preferences. | Před commit flag_modified; log fields vznikne z update_data až po pop a tento klíč neobsahuje. | History hook může zachytit JSON jako celek; ne každý field je sledován. |
| `update_profile` — Změna pouze sex/pregnancy_status. | PUT přiřadí hodnoty a timestamp; profilový history allowlist tyto dva sloupce neobsahuje. | Bez tvrzení, že jinde neexistuje audit. |
| `update_profile` — commit uspěl, následné refresh nebo _to_response selže. | Handler nemá lokální kompenzaci; následné selhání neznamená automaticky vrácený již uskutečněný commit. | Žádný skutečný request nebo DB operace. |

