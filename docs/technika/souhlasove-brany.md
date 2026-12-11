# Která kontrola souhlasu skutečně zastaví operaci

[Technická příručka](README.md) · [Rozhodnutí a lhůty](souhlasy-server.md) · [Matice účelů](souhlasy.md) · [Uživatelský návod](../uzivatel/souhlasy.md) · [Tréninkové kopie](denik-odvolani.md)

Slovo „kontrola“ v názvu funkce neznamená vždy odmítnutí. HTTP dependency, tréninkový výběr, pozorování běžící úlohy a provozní přehled mají různé adresáty i následky chyby. Tato kapitola propojuje jejich skutečná těla a volající; neodvozuje rozsah ochrany jen ze jména souhlasu.

## Přehled chování

| Vrstva | Co posuzuje | Chybějící / odvolaný souhlas | Chyba zjištění |
|---|---|---|---|
| Obecná `require_consent` | Konkrétní známý účel pro přihlášený účet. | Při consent_enforced=True vrátí 403; při False tuto kontrolu přeskočí. | Chyba ConsentService se šíří, není zde změněna na kladné rozhodnutí. |
| Diagnostická dependency | analytics_diagnostics v ingestu app_errors. | 403 bez ohledu na obecný přepínač. | Kontrola vrátí False a dependency 403, s logem. |
| Výběr pro trénink | Nejvyšší ID tréninkového souhlasu a případná lhůta. | Účet není v množině způsobilých. | Chyba základního SQL se šíří; lhůtová obálka má vlastní popsaný fallback. |
| Pozorování Libre/Dexcom/wearables úlohy | Stav third_party_integrations. | Zapíše varování a vrátí True. | Zapíše stav nevime a také vrátí True. |
| Individuální potřeba obnovení | Chybějící/odvolaný souhlas a prokázaná aktivní integrace. | Při doloženém sběru vrátí potreba=True. | Vrátí potreba=None; samo nic neodpojí. |
| Agregace dohledu | Počty aktivních účtů s doloženým sběrem a stavem souhlasu. | Rozliší odvoláno a chybí. | Samostatné nevime; při chybě základního souhlasového dotazu všechny čtyři hodnoty None. |

Vypnutá obecná kontrola souhlasu neodstraňuje autentizaci HTTP. Zároveň nevypíná samostatnou diagnostickou kontrolu ani tréninkové filtrování. Naopak funkce `zkontroluj_a_nahlas` je záměrně pozorovací: její True neznamená udělený souhlas.

## Úloha, stav připojení a výslovné odvolání

Běžící úlohy Libre, Dexcom a wearables volají pozorování souhlasu. To rozlišuje `granted`, `revoked`, `missing` a `nevime` a pro neudělený/neověřený stav přidává log s názvem úlohy a časem UTC. Neprovádí přepnutí `is_active`, nezastavuje cyklus a neprokazuje čerstvý příjem měření. Samotný výběr aktivních připojení probíhá jinde v úloze.

Výslovné odvolání souhlasu má jinou větev: `disconnect_all_integrations` nastavuje `is_active=False` konkrétním registrovaným připojením. Ta jsou čtyři:

| Klíč | Model | Jméno ve vysvětlení dopadu |
|---|---|---|
| dexcom | DexcomConnection | Dexcom |
| libre | LibreConnection | FreeStyle Libre |
| garmin | GarminConnection | Garmin Connect |
| oura | OuraToken | Oura Ring |

Tento seznam neobsahuje DeviceToken Garmin CIQ ani telefonní trezor. Odpojení nepřepisuje credentials a nemaže zdravotní historii. Znovuudělení souhlasu samo tyto deaktivované řádky automaticky neaktivuje. Příjem ze všech možných zařízení proto nelze posoudit pouze podle výsledku této jedné funkce.

## Zjištění dopadu a skutečný zápis mají různé chyby

Počítání aktivních integrací vrací pro každý registrovaný zdroj nezáporný počet, při chybě **−1**. Před potvrzením odvolání tak lze odlišit prokázanou nulu od neověřeného zdroje. Jmenný formatter dává kladné počty do `zastavi_se`, záporné/chybějící/None do `nejiste` a nuly vynechává. Neznámý nenulový klíč se neztratí: objeví se doslovně mezi nejistými.

Samotná aktualizační funkce však chybu UPDATE loguje a vrací **0**. V souhrnu odpojování tedy nula nemusí znamenat úspěšně zjištěný prázdný zdroj; může skrývat neúspěšný zápis. Při chybě importu modelu se jeho klíč z výsledku vynechá. Chyba chybějící třídy (AttributeError) není tímto ImportError blokem zachycena.

Funkce neprovádí vlastní commit ani rollback/savepoint. Syntetické ověření potvrdilo pokračování smyčky po vložené chybě, ale neprokazuje použitelnost skutečné PostgreSQL transakce po chybě SQL příkazu. Provozní posouzení úspěchu musí spojit konkrétní výsledek, chybové logy a skutečný stav řádků; samotný návrat souhrnné mapy není úplným důkazem odpojení.

## Kdy je uživatel požádán o obnovení

Individuální kontrola nejprve načte stav souhlasu. U granted další integrační dotazy nedělá. U nevime vrátí neznámý výsledek. U chybějícího nebo odvolaného pak zjišťuje aktivní počty:

1. Jakýkoli kladný počet prokazuje sběr, i když jiný zdroj nelze přečíst.
2. Bez kladného důkazu znamená záporný počet neznámý stav.
3. Chybějící očekávaný rozsah mapy také znamená neznámý stav; helper kontroluje počet klíčů podle vnitřního kontraktu.
4. Úplná mapa nul znamená, že touto registrovanou cestou není co obnovovat.

`potreba=True` je podnět k rozhodnutí, ne automatické udělení nebo výmaz. ConsentService nastaví uživatelský příznak jen při přesném True a použitelném textu. None je zachováno pro provozní posouzení a samo nemá vyrušit člověka výzvou založenou pouze na chybě dotazu.

## Provozní součty a částečná dostupnost

Přehled dohledu načte souhlasy pro předaný seznam aktivních účtů a potom aktivní vlastníky čtyř integrací. Standardně jde o pět pokusů o dotaz bez cyklu dotazů po jednotlivých účtech. Více aktivních integrací jedné osoby se sjednotí v množině.

Příklad: jeden účet má revoked a doložený Dexcom, druhému řádek souhlasu chybí a má doložený Dexcom, u třetího bez souhlasu se kvůli nečitelnému zdroji sběr nepodaří rozhodnout. Výstup je `sbira_bez_souhlasu=2`, `odvolano=1`, `chybi=1`, `nevime=1`. Neznámý účet se nepřičte k prokázanému problému a zároveň nezmizí jako nula.

Chyba jedné integrace tedy nezahazuje pozitivní důkazy z ostatních. To upřesňuje obecný komentář o „všech hodnotách None při jakékoli chybě“: takový výsledek patří vnějšímu chybovému bloku, zejména nezdařenému souhlasovému dotazu. Vstup `active_ids=None` znamená neznámý seznam, `[]` znamená prokázaně žádné účty. Výstup obsahuje jen počty; identifikátory nejsou součástí vrácené agregace.

Při duplicitních souhlasech se individuální a hromadná cesta mohou lišit. Individuální pozorovatel používá scalar_one_or_none a více řádků vyhodnotí jako nevime. Agregace mapu přepisuje posledním vráceným řádkem bez výslovného pořadí. Ověřený syntetický případ proto dal individuálně neznámý výsledek, ale v agregaci žádný neznámý účet. Aktuální existence takových duplicit v nasazené DB není z tohoto testu doložená.

## Datová brána tréninku

Jednotlivá kontrola deleguje ConsentService.has_consent pro model_training. Hromadná kontrola bere nejvyšší ID tréninkového souhlasu na účet, vybere pouze granted a odstraní účty se zastaveným tréninkem po lhůtě. Výsledek je množina ID.

Tato funkce sama neověřuje stav účtu User.is_active, přítomnost katalogového textu ani aktivní suppression list. Potlačení je další brána v `build_deid_dataset`, nikoli součást této jedné návratové hodnoty. Ze způsobilosti nelze odvodit, že konkrétní model data skutečně použil nebo že splňuje odborná kritéria. [Potlačení a evidované kopie](denik-odvolani.md) vysvětlují odvolání a výmaz.

## Ověření a časová osa

Pozorovací funkce úloh je doložena zdrojovou změnou z 15. září. Ve stejný den se odpojovací seznam rozšířil na Garmin a Ouru a dostal společné jmenné vysvětlení. Samostatný přehled potřeby obnovení byl přidán 23. září; datum uvnitř komentáře nepřepisuje datum commitu.

Dokumentační ověření pokrývá 18 symbolů šesti modulů: [čtyři skupiny bran](../reference/backend/souhlasy-brany.md), [integrace](../reference/backend/souhlasy-integrace.md) a [obnovení/dohled](../reference/backend/souhlasy-obnoveni.md). Všech **62 izolovaných kontrol** prošlo. Běžela původní těla a původní ORM deklarace s výslovnými nosiči vykonání dotazů, služby a lhůty. Žádný skutečný účet, cloud, připojení, token, SQL transakce ani HTTP autentizace se neměnily. Právní a klinické posouzení nesplývá s těmito softwarovými kontrolami.

Ve třech [plánovaných sběrech](sber-planovane-ulohy.md) se bool vrácený zkontroluj_a_nahlas nepoužívá jako podmínka. Změna samotného helperu na False by tyto volající nezastavila; izolované ověření zachovalo aktivní SQL výběr a prokázalo následné volání služby i při False. Současný stav je pozorování, nikoli obecná brána sběru.
