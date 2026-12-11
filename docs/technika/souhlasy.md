# Evidence souhlasů a skutečné brány zpracování

[Migrace 0086](migrace-puvodu-souhlasu-fotek-a-davek.md) přidává serverem zvolený jazyk do shown_locale bez historického dopočtu; samotné DDL neověřuje skutečné přečtení nebo právní platnost.

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/souhlasy.md) · [API kontrakt](../api/operace/consents.md) · [Reportové tokeny](reporty.md)

Stav souhlasu vlastní backend v `UserConsent`; katalog obsahuje texty a `ConsentVersion` aktivní verze. Mobil zrcadlí stav pro UI a pro některé místní sběrače. Záznam `granted` a skutečné povolení konkrétní operace nejsou vždy totožné: `ConsentService.has_consent` navíc posuzuje případné pozastavení po lhůtě a volající může mít další konfigurační bránu.

## Kontrakt a uložení rozhodnutí

`GET /api/v1/consents/texts` je veřejná cesta pro texty, včetně registrace. Vrací globální verzi, verzi jednotlivého účelu, skutečný i požadovaný jazyk, příznak jazykového náhradního znění a SHA-256 textu `title + dvě nové řádky + body` po oříznutí okrajů. Chybějící katalog dává `available=false`, prázdné účely a seznam chybějících textů. To není prázdný platný souhlas.

`GET /api/v1/consents` vyžaduje účet. Vrací stav osmi účelů, verzi, požadovaný a zobrazený jazyk, časy udělení/odvolání, potřebu obnovení a dostupnost textu, doplněné o lhůtu a pozastavené účely. Neexistující řádek se zobrazuje jako `revoked`, s časy/verzí NULL; neznamená to, že člověk v minulosti skutečně provedl akci odvolání.

`POST /api/v1/consents` přijímá účel ze známého enum, volitelnou celočíselnou verzi ≥1, jazyk do 10 znaků, zdroj do 20 znaků a hash do 64 znaků. Bez katalogového textu odmítne 409 `consent_text_missing`. Pokud existuje aktivní DB verze, nesouhlasící explicitní verze nebo hash vyvolá 409 `consent_version_invalid`. Chybějící hash není totéž jako jeho prokázaná shoda; kompatibilní klient jej nemusí poslat. Při chybějícím aktivním DB záznamu nelze touto větví tvrdit ověření proti aktivní verzi, i když existuje katalogový text.

Udělení vytvoří nebo upraví řádek vlastníka, nastaví `granted`, UTC časy a zdroj, zachová požadovaný jazyk a zvlášť zapíše skutečně použité znění. Vzniká audit. Opakované udělení znovu aktualizuje čas a audit; není operací se stabilním idempotency klíčem.

`POST /api/v1/consents/{purpose}/revoke` nastaví stav `revoked`; případná pole původního udělení/verze se automaticky nemažou. Rozhodující je status, nikoli přítomnost `granted_at`. Opakování může provést úklid znovu a změní čas odvolání. Doprovodné účinky podle účelu jsou níže; po commitu mohou některé následné kroky selhat, takže síťová chyba sama neurčuje konečný stav řádku.

## Matice vynucování

| Vrstva | Podmínka a skutečný dopad |
|---|---|
| `require_consent` | Při `consent_enforced=false` kontrolu přeskočí. Při zapnutí bez platného souhlasu vrátí 403 `consent_required:účel`. Výchozí konfigurace je false; registrace nových účtů má zvláštní konfigurační ochranu vyžadující zapnutí. |
| `care_analytics` | Brána je na routerech glykémie, inzulinu, jídelních událostí a aplikačních událostí a vybraných cestách zdravotních měření / senzorových relací. Nelze ji popsat pouze jako skrytí odvozených statistik. |
| `labs_docs_processing` | Označené laboratorní a dokumentové operace používají obecnou bránu. Katalog laboratorních markerů má vlastní dostupnost. |
| `third_party_integrations` | Obecnou bránu používají označené cesty Libre, Dexcom, Oura, starší Garmin a Health Connect. Nestačí to k závěru, že ji mají všechny zařízeními autentizované trasy. |
| `analytics_diagnostics` | Samostatná kontrola v `diagnostics_consent` odmítá při chybě a bez souhlasu nezávisle na obecném `consent_enforced`. |
| `model_training` | Trénovací datová cesta a vyřazování subjektu mají vlastní kontroly; text v UI sám neprokazuje užití dat konkrétním modelem. |
| `crash_reports` | Samostatný automatický CrashReporter používá místní zrcadlo. Server kontroluje souhlas jen při dostupné identitě a zapnutém vynucování; anonymní větev jej nekontroluje. Ruční export logů je jiná cesta. |
| `data_donation` | Samostatná darovací služba odmítá export bez platného souhlasu nezávisle na obecném consent_enforced; další podmínkou je dostupnost serveru a nastavení vlastníka. |
| Reportový odkaz | Vydání má jednorázové potvrzení úkonu; platný odkaz se dál čte podle tokenu. Odvolání ostatního souhlasu jej nenahrazuje. |

Tato matice vymezuje účinky nalezených mechanismů. Přesné registrace a závislosti jednotlivých operací patří do jejich API karet; přítomnost jména účelu není důkazem úplného globálního vypnutí každé související cesty.

## Odvolání a vedlejší účinky

Při odvolání tréninku se vytvoří záznam potlačení pseudonymního subjektu a odstraní se odpovídající evidované artefakty. Nové udělení označí předchozí potlačení jako nahrazené. Události jdou i do deníku odvolání pro obnovu dat. Tento postup nelze bez dalšího vydávat za matematické odstranění vlivu ze všech již existujících modelových vah.

Odvolání automatické diagnostiky volá odstranění pacientských diagnostických záznamů a odpojení serverových řádků od uživatele, poté doplňkový úklid po commitu. Mobil aktualizuje cache svolení a ještě žádá serverový purge; chyby tohoto dodatečného pokusu loguje. Úplnost odstranění je třeba ověřovat pro jednotlivé typy dat, nikoli pouze návratovou hodnotou přepínače.

Odvolání integrací nejprve počítá aktivní záznamy modelů `DexcomConnection`, `LibreConnection`, `GarminConnection`, `OuraToken`. Kladný počet znamená aktivní; −1 znamená, že stav nešel zjistit. Bez potvrzení vyvolá i neznámý stav 409 `revoke_stops_data_collection` s přehledem jistého a nejistého dopadu. Aktuální mobil nabídne konkrétní dialog a teprve po souhlasu pošle `potvrzuji_vypnuti_sberu=true`.

`disconnect_all_integrations` přepíná těmto řádkům `is_active=false`. Nezahrnuje současné Garmin CIQ `DeviceToken`, nepřepisuje telefonní úložiště hesel a nemaže zdravotní historii. Handler `garmin_ciq` nemá stejnou deklarovanou bránu souhlasu jako starší router `garmin`. Z názvu funkce „all“ nelze odvodit odpojení všech současných příjmových cest. Chyby jednotlivých aktualizací jsou zachyceny; dopad na celou SQL transakci je nutné ověřit v integraci. Jde o konkrétní otevřenou mezeru mezi obecným textem a rozsahem implementace.

## Nové verze, lhůta a oznámení

`needs_reconsent` se běžně určí porovnáním udělené a nejvyšší aktivní DB verze pro účel. Zvláštní doplnění integrací zjišťuje potřebu obnovení sběru, takže potřeba rozhodnutí nemusí vždy znamenat dříve udělený platný souhlas. Text musí být k dispozici. Serverová volba jazyka a verze je samostatná od globálního čísla katalogu.

Pozastavení po lhůtě řídí dva parametry: `reconsent_zastavit_po_lhute` (výchozí false) a `reconsent_lhuta_dnu` (výchozí 10). Pozitivní seznam dovoluje pozastavit trénink, laboratorní zpracování, hlášení pádů, automatickou diagnostiku, darování dat a jeho samostatný účel cyklu. `care_analytics` a `third_party_integrations` v něm nejsou, aby pouhé odložení nového textu nezastavilo jejich cestu dat. To se liší od výslovného odvolání popsaného výše.

Čas lhůty se počítá od `ConsentVersion.created_at`, nikoli od okamžiku prvního přečtení uživatelem: celé 24hodinové úseky v UTC. Zastavení nastane, když počet celých dnů **překročí** lhůtu; rovnost ještě nezastaví. Chybějící datum/aktivní verze a chyby výpočtu vedou v této vrstvě k nepozastavení nebo k prázdnému přehledu. Více jazykových řádků téže verze musí mít konzistentní datum, jinak volba řádku může ovlivnit odpočet.

Mobil automatické výzvy omezuje podle účelu/verze a odstupu nejméně 20 hodin; explicitní otevření uživatelem místní potlačení obchází. Uložené rozhodnutí pro účel/verzi další automatickou výzvu potlačí. Při nedostupnosti textů neukazuje souhlas s prázdným textem. Po rozhodnutí ruší naplánované připomínky společné fronty reconsentu — i když může zbývat jiné nevyřízené rozhodnutí.

Notifikace se plánují až při skutečném automatickém dotazu, nejvýše tři: prvotní připomenutí, polovina lhůty a závěr. Používají místní poledne; prošlá první se posune o minutu, prošlé další se vynechají. Plán je označen pro globální verzi, takže rušení a pozdější opakování je nutné odlišit od serverového odpočtu. Nejde o glykémické alarmy.

**ID:** T-CONSENTS-01. **Vlastník:** backend / mobil / správa dat. **Stav:** statická významová revize; konkrétní nasazená konfigurace, SQL transakční chyby a zařízení dosud neověřeny integračně. **Vydání:** [evidence](../zmeny/vydani.md). **Podklady:** `ConsentService`, `ConsentRepository`, `consent_katalog`, `reconsent_stav`, `reconsent_policy`, `integrations_disconnect`, `diagnostics_purge`, mobilní `ReconsentService` a `ReconsentNotifikace`.

## Podrobná evidence odvolání a obnovy

[Deník a tréninkové kopie](denik-odvolani.md) rozlišují zápis souhlasu, potlačení, fyzický soubor a postcommit deník. Přehrání regrantu samo nemaže již existující tombstone a již aktivní tombstone nemusí spustit nový výmaz souborů. Přesné hranice nelze odvodit z obecného slova „atomické“.

## Úplná reference serverového rozhodování

[Serverové souhlasy](souhlasy-server.md) doplňují všech 57 symbolů šesti modulů a 96 izolovaných kontrol. Výslovně rozlišují globální a jazykovou aktivní verzi, datum lhůty, neřazené duplicity, postcommit chyby a veřejný JSON kontrakt. [Čtyři API operace](../api/souhlasy.md) mají samostatný významový výklad.

[Podrobná matice souhlasových bran](souhlasove-brany.md) rozlišuje obecnou HTTP kontrolu, diagnostiku, trénink a pozorování běžících úloh. Upřesňuje také nulový výsledek po chybě odpojování a rozdílné zpracování duplicitních řádků v dohledu.

[Výmaz diagnostiky](diagnostika-vymaz.md) rozlišuje smazání mobilních řádků, odstranění vazby serverových záznamů a dodatečný úklid po commitu. Samostatné smazání historie neodvolává souhlas pro budoucí sběr.

[Mobilní výklad](souhlasy-mobil.md) odděluje serverové rozhodnutí od místních zrcadel a od četnosti dialogů. Připomínky se plánují podle globální verze, zatímco automatické dotazy podle účelu a jeho verze.

## Samostatné darovací účely

Darování používá obecný účel `data_donation` a zvláštní `data_donation_cycle` pro údaje o cyklu a těhotenství. Oba mají vlastní bránu, která při propagované běžné chybě vrací False a nezávisí na obecném consent_enforced a patří do pozitivního seznamu politiky lhůty. Udělení souhlasu a zapnutí darování jsou samostatné kroky. Chybějící zvláštní souhlas vypne cycle v účinné kopii kategorií pro stavbu nebo náhled; obecné povolené darování tím nemusí skončit. Podrobnosti a hranice vysvětluje [projekce údajů o dárci](darovani-udaje-o-darci.md#calc-donation-cycle-gate). Stav právního schválení textu se z členství enum ani z názvu účelu neodvozuje. Původní běhové kontroly mají svůj tehdejší rozsah; tento nový přírůstek je doložen statickým čtením.
