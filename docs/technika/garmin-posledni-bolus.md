# Garmin: čas od posledního bolusu známého serveru

[Přenos a rozhraní](garmin-ciq-prenos.md) · [Datový kontrakt](../api/schema/CurrentResponse.md) · [Reference tří produkčních vstupů](../reference/backend/garmin-ciq-prenos.md) · [Původní testy](../reference/backend/garmin-bolus-testy.md) · [Nastavení IOB](../uzivatel/nastaveni-iob.md)

Backend 1.45.0 přidává do společného stavu pro hodinky `last_bolus_ago_s`: celé sekundy od poslední způsobilé dávky rychlého inzulínu, kterou má uloženou server. Doložené nasazení z 23. října 20:37 má zdrojový text odpovídající tomuto přezkumu. Údaj je dostupný v samostatném GET `/api/v1/garmin-ciq/current` i uvnitř `current` po POST `/api/v1/garmin-ciq/batch`; obě cesty používají stejný builder.

Čas dávky není čas doručení dat, čas výpočtu IOB ani jistota, že inzulín byl fyzicky podán. Server navíc nemůže ukázat dosud nesynchronizovanou dávku. Výsledek není doporučení k další dávce.

<a id="tri-casy"></a>
## Tři různé časové údaje

| Pole | Co je jeho podkladem | Jednotka |
|---|---|---|
| `measured_ago_s` | Vybrané CGM měření. | Celé sekundy při sestavení odpovědi. |
| `iob_measured_ago_s` | Nejnovější způsobilá dávka libovolného typu známá serveru. | Celé sekundy; není okamžik přepočtu IOB. |
| `last_bolus_ago_s` | Nejnovější způsobilý záznam přesně typu `rapid`. | Celé sekundy; není čerstvost stažené odpovědi. |

Příklad: server zná dlouhodobý inzulín před 30 minutami a rychlý před 135 minutami. Stáří podkladů IOB vyjde 1800 s, čas posledního bolusu 8100 s. Samotné `iob_u` je samostatný informativní výpočet v jednotkách U; věk dávky jej nenahrazuje.

<a id="vyber"></a>
## Výběr dávky a přesný výpočet

Pravidlo **CALC-GARMIN-LAST-BOLUS-AGE** používá `_newest_dose_age_seconds`. Dotaz nejprve vybere řádky stejného účtu, `is_deleted=False`, `is_prime=False` a `timestamp<=now`. Pro bolus přidá přesnou rovnost `insulin_type="rapid"`; bez parametru zůstávají všechny typy pro původní význam IOB. Z filtrovaných řádků vezme `MAX(timestamp)`.

Nemá limit nejvyššího stáří dávky ani další podmínku množství, pera nebo DIA. Dávku z budoucnosti vyřadí před maximem; může proto vrátit starší způsobilou dávku. Nejde o stejné pravidlo jako pomocné časování Dexcomu, které nejprve získá skupinové maximum a budoucí kandidát odmítá až potom.

Bez času vrátí `None`. Naivní databázový čas označí jako UTC. Jinak vrátí `max(0, int((now-max_ts).total_seconds()))`. Původní běžný volající používá aware UTC referenční čas. `int` u kladného věku odřízne zlomek sekundy, neprovádí zaokrouhlení k nejbližší.

| Situace | `last_bolus_ago_s` |
|---|---:|
| Žádný vhodný rychlý inzulín, včetně pouze dlouhodobého inzulínu. | `null` |
| Platná dávka přesně v referenčním čase. | `0` |
| Platná dávka před 0,9 s. | `0` |
| Platná dávka před 135 minutami. | `8100` |
| Platná dávka před 24 hodinami a 3 s, bez novější. | `86403` |
| Pouze budoucí rychlá dávka. | `null` |

Zákaz nahrazovat chybějící bolus nulou proto neznamená zákaz skutečné nuly. Neznámý údaj a čerstvý známý záznam musí klient rozlišovat. Samotné Pydantic schéma dovoluje integer/null s výchozím null a nemá `minimum`; nezáporný běžný výsledek vytváří helper, nikoli modelová validace.

<a id="slozeni"></a>
## Zapojení, chyby a chybějící CGM

1. Builder připraví profil a výběr hlavního CGM. Bez vybraného CGM vrátí `None` ještě před IOB i bolusem. Tato změna tedy nezavádí samostatnou odpověď jen s dávkou; GET nadále vrací 204.
2. Dřívější větve sestaví glykémii, trend, případnou řadu/deltu a statistiky. Přepínač `GARMIN_CIFERNIK_DATA` řídí deltu a graf, nikoli nové pole bolusu.
3. Spočte se informativní IOB a bez parametru se zjistí stáří dávky všech typů. Parametry IOB jsou v ContextVar a vrátí se ve `finally`. Selhání až dotazu na stáří může ponechat již spočtené IOB a null jeho stáří.
4. V novém samostatném `try` se provede dotaz s `insulin_type="rapid"`. Běžná výjimka ponechá bolus null, zapíše `garmin_ciq.current.last_bolus_failed` s textem chyby omezeným na 200 znaků a pokračuje sestavením odpovědi.
5. Vrátí se společný model. Samotné `stale=True` pro CGM neodstraňuje věk bolusu. Výpočet je oddělený od přenosu nebo vykreslení na konkrétní verzi hodinek.

Samostatný `try` chrání Python tok. Nevytváří novou transakci ani rollback a neopraví skutečnou PostgreSQL relaci po chybě SQL. Builder sám necommitne; commit a kontakt zařízení zůstávají odpovědností obalového endpointu. Zachovaná glykémie v paměťovém modelu není důkaz, že po skutečné databázové chybě skončí úspěšně celý HTTP požadavek.

<a id="overeni"></a>
## Rozsah provedeného ověření

Všech **22 nových případů** prošlo: čtyři přesná původní bolusová testová těla, osm dalších SQL/časových situací, osm průchodů celé nové builder větve, jeden přezkum modelového schématu a jeden případ rozlišení null/0 při skutečném knihovním JSON převodu. Původní fixture a helper byly vykonané pouze nad výslovnou SQLite v paměti s šesti sloupci. Z jejich dekorátorů se odstranily pouze vazby na framework; těla včetně zavírání relací zůstala původní. Aplikační model byl nahrazen nosičem právě těchto šesti sloupců.

Použit byl SQLAlchemy 2.0.28 a Pydantic 2.6.3. Profil, arbitráž CGM, jednotka, trend, statistiky, IOB a vnitřní importy builderu měly výslovné paměťové poskytovatele; matematika těchto služeb tím nebyla znovu přezkoumaná. Test chybových větví používal řízené Python výjimky, které neprokazují chování skutečně neplatné PostgreSQL transakce. JSON převod pocházel z dostupného FastAPI 0.110.0, což je knihovní rozsah, nikoli tvrzení shody s produkční deklarací.

Původní pytest, aplikace, konfigurace, prostředí, conftest, skutečné účty, databáze a hodinky spuštěné nebyly. Celý router kromě tří zde přezkoumaných top-level definic zachoval stejné AST; starší 59 případů serverových helperů a 29 případů Dexcomu nebylo znovu prováděno ani započítáno.
