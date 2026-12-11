# Kontrola a doplnění textů souhlasů při startu

[Provozní příručka](README.md) · [Start backendu](../technika/start-serveru.md) · [Význam souhlasů](../technika/souhlasy-server.md) · [Reference funkcí](../reference/backend/souhlasy-start.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-u12-souhlasy-start)

Server při přijímání souhlasu porovnává verzi a otisk textu s katalogem v databázi. Zdrojový JSON a databázové řádky proto musí souhlasit. Souhlas uživatele je samostatný záznam: doplnění textů samo nikomu souhlas neuděluje.

Ve zdrojovém backendu **1.41.0** se kontrola provádí také při startu. Používá stejný porovnávač a stejný zápisový helper jako provozní skripty. [Evidence vydání](../zmeny/vydani.md) rozlišuje tuto implementaci od dosud nedoloženého nasazení.

## Místo ve spuštění serveru

Po připojení k databázi získá backend migrační zámek, provede migrace a případné naplnění prázdné instalace. Ještě pod tímto zámkem zavolá zajisti_texty_souhlasu. Až poté zámek uvolní a založí plánované smyčky. Více instancí této startovní cesty se tak při migracích a doplnění serializuje; samostatný ruční seed skript stejný zámek sám nezískává.

Kontrola pracuje s backend/consent_texts.json v kořeni aplikace. Cesta do backend/data zmíněná v některých starších komentářích není skutečná _JSON cesta. Připojený provozní datový adresář proto nepřebíjí katalog dodaný s aplikací.

## Kdy se něco zapisuje

| Nález společné kontroly | Akce při startu | Výsledný stav |
|---|---|---|
| Všechny očekávané verze, otisky a aktivita souhlasí | Pouze SELECT, ukončení čtecí transakce rollbackem | ok |
| Všechny zaznamenané rozdíly jsou chybějící očekávané řádky | Doplnění přes společný helper, commit a nové porovnání | naseedovano jen při následném souladu, jinak nesoulad |
| Některý zaznamenaný rozdíl je jiný hash, neaktivní řádek nebo vyšší aktivní verze | Bez automatického seedu, warning s rozdíly | nesoulad |
| Nelze odvodit srovnatelný katalog | Bez seedu, warning s důvody | nevime |
| Běžná výjimka nebo vypršení asynchronního čekání | Warning, obálka umožní pokračovat ve startu | chyba |

Při více rozdílech stačí jediný jiný důvod než neseedovano a automatické doplnění se neprovede ani pro ostatní chybějící položky. Počet upserts v logu je počet skutečných změn helperu, nikoliv počet všech účelů v katalogu.

Při čisté instalaci může databáze obsahovat staré verze z migrací. Doplnění aktuálních verzí je nemaže. U syntetických šesti účelů s verzí 1 v databázi a verzí 5 v JSON zůstalo šest původních řádků a přibylo šest nových. Druhý start už neprovedl další commit.

## Vyšší aktivní verze a kontrola po zápisu

Porovnávač vyhodnocuje důvody v pořadí **chybí přesná verze → nesedí otisk → neaktivní → vyšší aktivní verze**. U každého očekávání skončí prvním nalezeným důvodem. To má konkrétní hranici:

- JSON očekává verzi 5.
- V databázi je pro stejný účel a jazyk jen aktivní verze 6.
- První porovnání nahlásí pouze chybějící verzi 5, takže startovní služba tuto verzi doplní a commitne.
- Druhé porovnání už rozpozná vyšší aktivní verzi 6. Výsledek je nesoulad; obě verze zůstávají aktivní.

Vyšší řádek se tím nepřepíše ani nedeaktivuje. Přesto vznikl zápis ještě před zjištěním tohoto druhu nesouladu. Obecná věta „při vyšší aktivní verzi se nikdy nic nezapisuje“ proto není přesná. Správce musí číst i stav_po v záznamu consent.seed_pri_startu.naseedovano, nikoliv pouze název události. Tato hranice je evidovaná jako nález; aplikace se při dokumentování neměnila.

## Co z časového limitu a chyb nelze vyvozovat

Výchozích **15 sekund** se předává asyncio.wait_for kolem asynchronní části _proved. Synchronní načtení JSON proběhne před tím. Rušení asynchronní práce je kooperativní a závisí také na ukončení session. Hodnota proto není tvrdou horní mezí celého startu serveru.

Běžná chyba při čtení JSON vrací chyba; stav nevime se používá pro dokončené vyhodnocení nepoužitelného katalogu. Časový limit rovněž vrací chyba. Vnější CancelledError propaguje, protože jej obslužný except Exception nepokrývá; tvrzení v komentáři „nikdy nevyhazuje“ nemá tento doslovný rozsah.

Doplnění se commitne **před** druhým čtením. Selhání druhého čtení vrátí chyba, ale nevrátí již provedený commit. Stejně tak čtecí rollback po druhém vyhodnocení není zrušení předešlého doplnění. Provozní log chyby proto sám neříká „nic se nezapsalo“.

Pokračující start nepotvrzuje, že půjde přijmout nový souhlas. Rozhraní stále ověřuje konkrétní verzi a otisk a může odmítnout nesoulad. Tato startovní kontrola se netýká doručování telefonních alarmů ani jejich nového ověření.

## Ruční kontrola a seed jsou různé operace

**check_consent_versions.py** pouze porovnává. Vrací kód 0 pro soulad, 1 pro nesoulad a 2 pro neznámý stav; poslední řádek je JSON pro provozní nástroje. Sám nevolá upsert a necommituje. Neúspěch kontroly tedy není sám opravou.

**seed_consent_versions.py** sdílí upsert_texty se startem, ale jeho CLI neprovádí stejnou předběžnou podmínku „jen chybějící řádky“. Přesný existující řádek s jiným hashem přepíše a aktivuje. Řádek se stejným hashem však ponechá beze změny, i kdyby byl neaktivní. Staré verze nemaže a vyšší aktivní verzi automaticky neodstavuje. Není univerzální opravou všech důvodů nesouladu. Kontrola a hash také neověřují typ ani věcnou kvalitu nadpisu a těla: existující klíč s null nebo číslem může být převeden na text. Dostupnost smysluplného znění pro uživatele musí posuzovat vlastní katalogová vrstva.

Před použitím opravné operace správce určí, které znění a verze mají platit, zachová potřebnou zálohu a zkontroluje výsledek opakovaným čtecím porovnáním. Samotné zopakování seedu při neaktivním řádku se stejným hashem nebo při vyšší aktivní verzi problém nemusí odstranit. Postup nevytváří nové rozhodnutí uživatele a nenahrazuje [správu verzí a opakovaného potvrzení](../technika/souhlasy-server.md).

## Doklad a hranice ověření

**55/55 izolovaných kontrol** vykonalo původní službu, porovnávač, společný upsert, odvození verze, hash a ORM model nad vymyšlenými texty a řádky v paměti. Zahrnují soulad, prázdnou instalaci, druhý start, různé neshody, vyšší verzi, chybu po commitu, časový limit a vnější zrušení. Umístění volání pod zámkem je ověřené strukturou zdroje main.startup.

Žádná provozní databáze, katalog rozhodnutí uživatelů, účet ani skutečný seed nebyly použity. Počty commitů jsou pozorované volání syntetické session; neprokazují izolaci PostgreSQL, trvalý zápis ani souběh více instancí. CLI vstupy a registrace všech modelů byly pouze přečteny.

**ID:** OPS-CONSENT-START. **Produktový stav:** implementováno ve zdroji 1.41.0, nasazení nedoloženo. **Stav dokumentace:** uvedená logika a hranice přezkoumány. **Odborný rozsah:** technická integrita verzí; nejde o právní posouzení obsahu souhlasů.
