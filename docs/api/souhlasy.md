# Souhlasy: čtyři operace a jejich skutečný význam

[API](README.md) · [Serverové chování](../technika/souhlasy-server.md) · [Uživatelský postup](../uzivatel/souhlasy.md) · [Úplný kontrakt](operace/consents.md)

Texty jsou veřejné, stav a změny patří přihlášenému účtu. Podporováno je sedm účelů uvedených v [technické kapitole](../technika/souhlasy-server.md). Neznámý účel v grant nebo cestě revoke je strukturální chyba. Stav souhlasu nenahrazuje systémové oprávnění, cloudové přihlášení ani jednorázové potvrzení reportového odkazu.

<a id="api-e0b839181d82399e"></a>
## GET /api/v1/consents/texts

Veřejná operace pro registraci, souhlasové obrazovky a obnovu znění. Parametr `locale` je nepovinný text, výchozí `cs`, nejvýše 10 znaků. Vrací zvolený jazyk, při úspěšném načtení také požadovaný jazyk a příznak fallbacku, globální verzi a mapu použitelných textů. Každý obsahuje title, body, text_hash a vlastní/fallback verzi.

`available=false` znamená, že není co nabídnout; `uplny` označuje úplnost vůči kanonickým účelům. Nečitelný katalog vrátí 200 s prázdnými purposes a verzí null, nikoli prázdný platný text. Tato větev neobsahuje všechna pole běžného úspěchu. Některý chybný vnořený tvar může naopak vyvolat neošetřenou chybu; nelze slibovat stejný fallback pro všechny vady JSONu.

Operace nic nezapisuje. Vlastní stránkování, cache hlavičky nebo aplikační rate limit tento handler nedeklaruje; mohou působit společné vrstvy serveru. Hash je z ořezaného spojeného textu a verzování se nesmí zaměnit s verzí APK. [Registrovaný kontrakt](operace/consents.md#api-e0b839181d82399e).

<a id="api-b807348694192059"></a>
## GET /api/v1/consents

Vyžaduje běžnou autentizaci. Vrací consents se stavem všech sedmi účelů vlastníka, lhuta a zastavene_ucely. Neexistující záznam je revoked bez časů; needs_reconsent je podnět k rozhodnutí, nikoli nový stav udělení. Locale a shown_locale mohou být různé a historická neznámá hodnota zůstává null.

Výsledek je sestaven několika čteními. Základní chyba načtení stavu se šíří; chyby doplňkové lhůty se mohou projevit prázdným/neaktivním přehledem a logem. API proto není jediným provozním důkazem vypnutého přepínače. Bez zápisu, bez parametrů stránkování a bez podmíněného ETag v handleru. [Kontrakt](operace/consents.md#api-b807348694192059).

<a id="api-668ada60ffd1a6a4"></a>
## POST /api/v1/consents

Povinné JSON tělo obsahuje purpose. Volitelné version je celé číslo alespoň 1; locale má nejvýše 10 znaků a výchozí cs; source nejvýše 20 znaků; text_hash nejvýše 64 znaků. Volitelná pole mohou být null. Source se při prázdné/null hodnotě nahradí api. Tělo neobsahuje user_id: vlastník pochází z autentizace.

```json
{"purpose":"model_training","version":5,"locale":"cs","source":"mobile"}
```

Ukázka ilustruje tvar, ne příkaz pro libovolnou instanci: klient má načíst aktuální znění a jeho version/hash. Verze 5 ve zdrojovém JSON sama nedokládá právě aktivní DB verzi.

Při úspěchu vrací 200 ConsentItem. Bez použitelného textu vrátí 409 consent_text_missing, při explicitní neshodě čísla nebo kontrolovaného hashe 409 consent_version_invalid; neplatný vstup obvykle 422. Chybějící hash není automaticky ověřená shoda. Přesné globální HTTP obalení chyby může provést společný handler aplikace; izolovaná kontrola zde vykonala původní těla, nikoli middleware.

Mění souhlas, audit a u tréninku účinnost potlačení; commit řídí služba. Deník a refresh jsou pozdější kroky. Opakování obnoví časy/audit a nemá idempotency klíč. Chyba po commitu nemusí znamenat odmítnutý souhlas. [Kontrakt](operace/consents.md#api-668ada60ffd1a6a4).

<a id="api-8a7b91e7aba0718b"></a>
## POST /api/v1/consents/{purpose}/revoke

Purpose v cestě je člen aktuálního enum. Tělo je nepovinné; při potvrzování dopadu integrací má tento tvar:

```json
{"potvrzuji_vypnuti_sberu":true}
```

Bez potvrzení se u integrací nejprve zjistí aktivní/nejistý dopad. Vyžaduje-li potvrzení, odpoví 409 s kódem revoke_stops_data_collection, mapou aktivni_integrace a jmennými seznamy zastavi_se a nejiste. To není dokončené odvolání. Potvrzený druhý požadavek provede službu a při úspěchu vrátí 200 ConsentItem.

Jiné účely nebo prokázané nulové integrace mohou projít bez potvrzovací odpovědi. Uložení statusu revoked ponechává původní granted_at/verzi/jazyky, aby se nezaměnila historie s aktuálním stavem. Podle účelu se navíc potlačuje trénink, mažou evidované kopie či diagnostika a odpojují vyjmenované integrace. Historická data se tím obecně nemažou. [Kontrakt](operace/consents.md#api-8a7b91e7aba0718b).

## Klienti, opakování a kontrola výsledku

Mobilní souhlasový repository a obrazovky načítají texty a stav, posílají grant a revoke; registrační průchod používá veřejné texty. Reconsent posílá nové rozhodnutí pro konkrétní účel. Po nejasné chybě znovu načtěte stav: ruční opakování mutation není bez dalších časových a auditních účinků.

Služba neobnovuje automaticky vypnuté cloudové integrace po grant. Zrušení reportového odkazu je jiná operace. Pozastavení po lhůtě je dočasné rozhodování bran, nikoli fyzický přepis statusu. Přesné podmínky a časové hranice mají [serverové souhlasy](../technika/souhlasy-server.md).

Čtyři handlery, jejich modely, služba, repository a katalog jsou významově přečtené. Dokumentační ověření s 96 izolovanými kontrolami používá syntetický katalog a původní těla s náhradami DB, auditu a vedlejších služeb. Autentizace, živý server, skutečná osoba ani nezávislá revize textů se nepoužily.
