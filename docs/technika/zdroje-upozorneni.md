# Tiché zprávy o zdrojích dat

[Technika](README.md) · [Zdroje a priority](wearable-zdroje.md) · [Návod](../uzivatel/zdravi-a-zdroje.md) · [Upozornění](../uzivatel/upozorneni.md) · [Úplná reference](../reference/mobile/zdroje-upozorneni.md)

Tato cesta informuje, že zdroj dál posílá data, ačkoli uživatel zvolil Nepoužívám nebo Dočasně nehlídat. Rozpor vzniká jen při serverovém receiving_anyway=true a známém odpovídajícím záměru. Služba nemění automaticky záměr, připojení ani priority. Celý modul má 32 významových karet a [66 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-zdroje-upozorneni) původních pravidel a koordinace.

## Kdy se vyhodnocuje

Dashboard volá checkFromServer po prvním vykreslení a při návratu do popředí. Metoda vyžaduje registrovaný ApiClient, načte preferences a zkontroluje brzdu. Samostatný GET používá přímo Dio; nepřepisuje cache záměrů přes DataSourcesApiClient. Před síťovým pokusem uloží čas kontroly, takže obyčejná síťová chyba běžně další pokus odloží. Jde o vyhodnocení při volání z aplikace, ne pravidelnou úlohu zaručenou každých šest hodin.

Kontrola je dovolena při prvním běhu, po alespoň šesti hodinách nebo při záporném časovém rozdílu po posunu hodin zpět. Navíc ji ve dne dovolí jakýkoli uložený deferred stav. Tato poslední výjimka může opakovat neúspěšný GET i uvnitř šesti hodin: kontrola to prokázala se stále odloženým stavem a třemi neúspěšnými pokusy. Proto není přesné přebírat komentář, že po každé síťové chybě bez výjimky následuje šestihodinová pauza.

Hub po úspěšném GET a neprázdném PUT předá seznam acknowledgeSeen. Uživatel už informaci vidí v řádku, proto se tato epizoda označí jako oznámená bez další notifikace. Čas posledního skutečného pokusu o oznámení se tím nenastavuje. Prázdná nebo částečná vstupní sada sama nemaže stavy chybějících zdrojů.

## Epizoda, opakování a noc

Epizoda je souvislá řada vyhodnocení se zjištěným rozporem. Stav každého klíče uchovává episodeActive, episodeNotified, lastNotifiedAt a deferred. Pravidla se uplatňují v tomto pořadí:

1. Pokud rozpor není, epizoda skončí a příznaky se resetují. Čas poslední notifikace zůstává kvůli omezení opakování.
2. Pokud je trvající epizoda již oznámená, další zpráva nevznikne ani po více než 30 dnech.
3. Pokud od poslední notifikace neuplynulo 30×24 hodin, nové oznámení se potlačí. Epizoda ale zůstane neoznámená, takže může být posouzena později. Záporný rozdíl při posunu času toto omezení také splní.
4. Mezi 22:00 včetně a 8:00 vyjma se oznámení odloží: deferred=true, bez označení za oznámené. Po 8:00 se může posoudit při dalším denním volání. Není naplánované přesné ranní doručení.
5. Jinak politika navrhne notify a nastaví nový čas posledního oznámení. Koordinátor jej ještě může změnit podle výsledku _show.

IsNight pracuje s hour předaného DateTime. Sám pásmo nepřevádí; běžná cesta předává DateTime.now, tedy místní čas. Třicetidenní cap je uplynulá doba, nikoli kalendářní měsíc.

## Kanál, zobrazení a historie

Definice kanálu má historické ID data_source_contradiction a název Zdroje dat. Požaduje low důležitost, vypnutý zvuk i vibrace. Jednotlivý požadavek používá také low prioritu. Není tu full-screen intent ani přepnutí do alarmové kategorie. ensureChannel vrací false při chybě nebo chybějící Android implementaci; návrat sám neprokazuje systémové oprávnění.

BackgroundCgmService používá z této služby pouze definici kanálu a ensureChannel pro další informativní zprávy o zdrojích. Přečtený _showDataSourceInfoNotification má při neúspěchu založení kanálu vlastní fallbackChannelId. Pravidla nočního odkladu a epizod této kapitoly se proto nesmějí automaticky vztáhnout na všechny zprávy používající stejný kanál.

_Show nejprve vytvoří nové ID historie a payload s kind=data_source_contradiction a source_key. Potom zavolá plugin.show a až po jeho návratu NotificationCenter.record. Úspěch obou volání není důkaz, že uživatel oznámení viděl nebo slyšel. Při chybě show vrátí false; koordinátor zachová aktivní neoznámenou epizodu a původní čas cap.

Stejný false nastane i tehdy, když plugin.show uspěl a selže až zápis historie. Izolovaný test pak při dalším evaluate zaznamenal druhé volání show. Dokumentace tedy nepovažuje selhání historie za prokázané nedoručení oznámení. Skutečná reakce systému Android se tímto testem neověřuje.

Jazyk se bere z UserSettingsService, při chybě z příslušného zrcadla preferences a jinak cs. Přesně podporované hodnoty jsou cs/en/sk. Text zprávy pochází z lokalizace; serverový název zdroje se dosadí do titulku.

## Identita oznámení

Systémové ID je 5400 + abs(hashCode klíče) modulo 100, tedy jedna ze sta hodnot 5400–5499. U stejného klíče ve stejném běhu vyjde totéž; různé klíče mohou kolidovat. Kontrola našla takovou dvojici mezi smyšlenými klíči. Neprokazuje tím kolizi aktuálních produkčních zdrojů.

Komentář o stabilitě String.hashCode napříč spuštěními není přenositelná záruka. Oficiální dokumentace vyžaduje shodu pro stejné řetězce, ale obecný kontrakt hashCode negarantuje shodu mezi běhy. Příručka proto neslibuje trvalou identitu systémového ID na všech runtime verzích. [Dart String.hashCode](https://api.dart.dev/dart-core/String/hashCode.html), [Dart Object.hashCode](https://api.dart.dev/dart-core/Object/hashCode.html).

## Perzistence a chyby

Jeden JSON klíč data_source_contradiction_state obsahuje mapu epizod, druhý data_source_contradiction_last_check čas síťového pokusu. Pruning odstraní prázdné ukončené epizody. Jakýkoli nenulový lastNotifiedAt ponechá; zde není automatická expirace položky po 30 dnech.

FromJson přijímá bool příznaky přes rovnost true a čas jako číslo epochových milisekund. Extrémní číslo mimo rozsah DateTime ale vyvolá výjimku. ReadStates ji zachytí společně s chybami JSON a vrátí prázdnou mapu, včetně zahození dříve rozparsovaných správných položek. Tím se ztratí v tomto čtení i jejich evidence opakování. Komentář o nezaručeném tvaru vstupu tedy nelze rozšířit na absolutní bezvýjimečnost parseru.

Počáteční preferences.getString v readStates stojí před try a může chybu předat. Hlavní veřejné asynchronní vstupy mají nadřazený catch. WriteStates výjimku samo nepolyká a bool výsledek setString nekontroluje. Vlastní síťová kontrola ani evaluate v tomto modulu nepoužívá generaci účtu; úplný přechod přihlášení je další samostatný scénář.

## Historie a rozsah ověření

Revize df4793f6 ze 27. září 2026 07:38:18 +02:00 v tomto modulu pouze opravila komentář o obsluze klepnutí z historického názvu na handleNotificationTap. Neměnila algoritmus epizody nebo nočního odkladu. Propojená oprava WST04 cache záměrů je v 7b61133a z 26. září; jde o jinou ochranu v jiném modulu.

Všech 66 kontrol používá původní těla, ale náhradní síť, preference, plugin, historii a lokalizaci. Ověřují časové meze, cap, viděnou epizodu, chyby jednotlivých kroků a následné stavy. Žádné skutečné oznámení neodešlo. Nebyly testovány OS povolení, živý účet, systémové plánování ani telefon. [Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-zdroje-upozorneni) a [Časová souvislost a meze ověření](../vyvoj/overeni-dokumentace.md#overeni-zdroje-upozorneni) vymezují důkaz.
