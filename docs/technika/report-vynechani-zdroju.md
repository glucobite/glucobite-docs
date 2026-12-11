# Jednorázové vynechání zdrojů při sestavení reportu

[Reporty](reporty.md) · [Zdroje a počty](report-zdroje-a-provenience.md) · [Dostupnost a texty absence](report-dostupnost.md) · [Reference jedenácti definic](../reference/backend/report-vynechani-sestaveni.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023)

Volba vynechání říká, která měření z nositelných zdrojů se nemají použít v jedné konkrétní zprávě. Nemaže jejich uložené záznamy, neodpojuje zařízení a není trvalou preferencí „používám/nepoužívám“. V době sestavování reportu se dočasně mění vstup jeho čtecích dotazů. Vysvětlení vynechání se má objevit v přehledu zdrojů, aby příjemce věděl, proč data chybějí.

## Cesta od požadavku k datům

API `GET /api/v1/export/report-data` je tenký wrapper pro přihlášený účet. Přijímá délku 7–90 dnů s výchozími 14 a předává request společné cache datové části. Samotné tělo nevytváří token, neposílá exclude_sources, nepočítá HTML/PDF ani nepřidává trend či snapshot. Příslušnou validaci a přihlášení řeší framework a dependencies. Ostatní exportní cesty předávají vynechané zdroje přes uloženou volbu konkrétního reportu a jeho cache klíč; samotný zde popsaný builder trvalé preference nepersistuje.

`build_report_data` nejprve normalizuje klíče podle centrálního registru: nyní Oura, Garmin a Health Connect. Duplicitní klíče odstraní a pořadí bere z registru. Interní normalizace neznámé položky tiše vypustí, ale striktní kontrola těla generate je odmítá odpovědí 422. Tyto dvě vrstvy proto nemají stejný účel: jedna stabilizuje interní vstup, druhá nesmí potichu změnit explicitní uživatelský požadavek.

Bez vynechání wrapper přímo zavolá jádro s původními argumenty. Při vynechání proběhnou postupně tyto kroky:

1. Z profilu a místního dne se odvodí reportové hranice.
2. Ještě nad viditelnými měřeními se pro vynechávané zdroje spočítají dny s daty.
3. Tento slovník se nastaví do kontextu aktuálního sestavení.
4. Na konkrétní ORM session se dočasně připojí filtr měřicích modelů.
5. Spustí se stejné jádro reportu s předanými request/save_snapshot/include_trend/locale.
6. Při opuštění bloku se odstraní filtr a v finally se obnoví předchozí hodnota kontextu.

Chyba ani zrušení sestavování nejsou záměrně potlačené. Běžný cleanup po obou byl ověřen; případná chyba knihovní registrace či odstranění listeneru se může dál šířit. Wrapper také sám nepřidává transakční snapshot, automatické opakování či kompenzaci dřívějších kroků.

## Která měření filtr zahrnuje

| Zdroj | Registrované měřicí modely |
|---|---|
| Oura | OuraDailySleep, OuraDailyReadiness, OuraHeartrate |
| Garmin | GarminRealtimeReading, GarminDailyData, GarminActivity, GarminCiqSample |
| Health Connect | HealthConnectDaily, HealthConnectHRReading |

Seznam je odvozený z `WearableSourceSpec.data_models`, nikoli z druhé ručně udržované mapy uvnitř reportu. Neobsahuje CGM, inzulin, jídla ani párovací/tokenové modely. Existující fakt připojení tedy může zůstat v přehledu viditelný, i když se měření pro tuto zprávu vynechají.

Manager připojuje `do_orm_execute` na `db.sync_session`. Pouze u SELECT doplní ORM kritéria `false` pro vybrané modely s podporou aliasů. Nejde o fyzický DELETE ani o obecnou autorizaci všech myslitelných SQL řetězců. Dokumentovaný účinek se vztahuje k používaným ORM tvarům dotazů. Při chybějící sync_session se pouze zaloguje varování a filtr se nedá vynutit; takový testovací či nesprávný volající nesmí být vydáván za důkaz skutečně skrytých dat.

Filtr je omezený na konkrétní session. Samostatná druhá session jej nepřebírá, což bylo ověřeno. To není záruka izolace úloh, které by nesprávně sdílely tutéž session; takové souběžné používání nebylo testováno.

## Období a počet pro vysvětlující větu

Přípravný helper čte profilovou IANA zónu. Chybějící či neplatná zóna používá Europe/Prague. Výlučný konec je dnešní místní půlnoc převedená do UTC, začátek vznikne odečtením kalendářních dnů v místní zóně. Sedmidenní pražské okno přes jarní změnu má 167 skutečných hodin a přes podzimní 169; nezačíná proto omylem v 01:00 či 23:00 po prostém odečtení 168 hodin v UTC.

Stejná původní aritmetika v přípravném helperu i úzkých třech přiřazeních hlavního builderu dala stejné hranice pro oba přechody a pro Tokio. Profil a aktuální čas se však čtou v oddělených krocích. Shoda vzorce sama není atomickým důkazem shody při současné změně profilu nebo při přechodu místní půlnoci.

`_count_excluded_days` používá přesně předané hranice a callback jednotlivého zdroje. U Health Connectu je to _days_health_connect, který v současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) nezapočítá denní řádek se samými null. Neprovádí úpravu minus mikrosekunda z [popisných dnů R-1.9](report-zdroje-a-provenience.md). Počítá před připojením filtru, jinak by skryté měření neposkytlo původní počet. Neznámé zdroje přeskočí. Při chybě counteru či převodu počtu zaloguje problém, vrátí náhradní 0 a pokusí se o rollback; chyba rollbacku se také loguje a další zdroj se zpracuje.

Náhradní nula při chybě není potvrzená absence dat. Vynechání se přesto provede a ve větě může zůstat 0 dnů. Příručka proto nevykládá každý takový počet jako nezávisle ověřený skutečný stav. Samostatný současný textový rozpor v náhradních boxech řeší [dostupnost reportu](report-dostupnost.md); správné skrytí vstupu automaticky neověřuje každý související text.

## Vedlejší účinky a oprávnění

Tento wrapper neřeší přihlášení a neslouží jako samostatné veřejné oprávnění. To patří API či tokenové vrstvě. Samotné skrývání nevstupuje do jiného aktivního výpočtu inzulinu nebo alarmu; aplikuje se na čtení měřicích modelů této reportové session. Výpočet reportu může používat předané příznaky: explicitní save_snapshot=True může v jádru vyvolat uložení snapshotu. Nelze tedy z čistě čtecího filtru dovozovat, že každé možné volání celého builderu je bez zápisu.

V ověření dokumentace se core, cache, count callbacky i rollback nahradily výslovnými paměťovými poskytovateli. Žádný skutečný snapshot, účet, preference, token ani data se neměnily.

## Ověření

Prošlo 48 společných případů jedenácti původních definic včetně tří metod manageru, handleru a jeho lambda callbacku. Použily se skutečné SQLAlchemy 2.0.28 ORM konstrukce, registrování/odstranění eventů na nebindovaných sessions a kompilace pro PostgreSQL. Session neměla engine ani připojení. Eventový stav se vyvolal výslovně nad syntetickými modely, ne skutečným DB požadavkem.

Kontroly zahrnuly všechny aktuální měřicí modely registru a tvary count/distinct místních dat/max/sloupec/entita/alias. Prověřily vynechané versus ostatní modely, oddělené sessions, chyby i cancellation a obnovení předchozího kontextu. Endpoint byl vykonán jen jako původní tělo s paměťovou cache; autentizace, frameworková validace a skutečná HTTP serializace nebyly spuštěné. Čas byl pevný syntetický vstup. Neprovedla se skutečná DB služba, celý core, cache, report, aplikace, telefon, síť, nasazení ani klinické převzetí.
