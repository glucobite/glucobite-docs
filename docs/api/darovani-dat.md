# API darování dat

[API rozcestník](README.md) · [Backend a hranice](../technika/darovani-dat-backend.md) · [Všechny datové modely](../reference/backend/darovani-dat-schemata.md) · [Individuální handlery](../reference/backend/darovani-dat-api.md)

Všech čtrnáct operací vyžaduje běžné přihlášení přes get_current_user; všechny kromě GET /documents mají také vlastní requestovou DB relaci. Cesty jsou pod /api/v1/donation. Vlastníka určuje ověřený účet; klient neposílá user_id v těle. package_id v cestě je interní číselné ID, odlišné od donation UUID.

## Přehled operací

| Metoda a cesta | Vstup | Výstup a hlavní účinek |
|---|---|---|
| GET /status | Bez těla | 200 DonationStatus; dostupnost, souhlas, identita, nastavení, příjemci a katalog. |
| PUT /settings | DonationSettingsIn | 200 DonationSettingsOut; uloží kategorie a interval. |
| POST /preview | DonationPreviewIn | 200 DonationPreviewOut; dočasný vzorek, nakonec rollback. |
| POST /enable | DonationEnableIn | 200 DonationEnableOut; zapnutí a případně jednorázový kód. |
| POST /disable | Bez těla | 200 DonationStatus po službovém vypnutí. |
| POST /packages | Bez těla | 202 PackageOut pro přijaté sestavení, samostatná práce pokračuje. |
| GET /packages | Bez těla | 200 seznam PackageOut, nejnovější created_at a potom id první. |
| GET /packages/{package_id}/preview | Číselné ID cesty | 200 text/plain UTF-8 hotového náhledu. |
| GET /packages/{package_id}/download | Číselné ID cesty | 200 application/octet-stream a doporučený název souboru. |
| DELETE /packages/{package_id} | Číselné ID cesty | 204 bez těla; místní znepřístupnění/úklid podle aktuálního stavu. |
| POST /revoke | DonationRevokeIn | 200 DonationRevokeOut; odvolání a případný odvolací balíček. |
| POST /packages/{package_id}/send | Číselné ID cesty, bez těla | 200 DonationSendOut se stavem sent nebo already_sent; ruční odeslání hotového balíčku do přijímací schránky. |
| POST /revocation/send | Bez těla | 200 DonationRevocationSendOut; odvolací zpráva do schránky a mazání dosud nevyzvednutých balíčků. |
| GET /documents | Nepovinný dotaz lang, nejvýše 16 znaků | 200 DonationDocumentsOut; dokumenty k darování se stavem, verzí a vráceným jazykem. |

## Typy, defaulty a význam neznámé hodnoty

Schémata jsou BaseModel nad projektovým pydantic==2.6.3 bez vlastního strict/extra přepnutí. Je nutné rozlišovat deklarovaný typ od striktního požadavku na nezměněný JSON vstup: Pydantic může běžně provádět převody a neznámá pole standardně ignoruje. [Oficiální dokumentace Pydantic2.6](https://docs.pydantic.dev/2.6/concepts/models/) dokládá obecné chování této větve; není důkazem nového běhu aplikace.

Pole Optional s None není nula, prázdný řetězec ani úspěšně prázdný výsledek. Především has_data=None znamená nezjištěný stav, zatímco false je zjištěné prázdno. available serveru, enabled vlastníka a consent.granted mají odlišné role. [Všech 69 API polí](../reference/backend/darovani-dat-schemata.md) popisuje jednotlivé typy a výchozí hodnoty.

## Nastavení a náhled

SettingsIn má povinné categories a interval_days s default 1 (od F9-S, 25. 10. 2026). EnableIn k nim přidává povinné adult_and_own_data a consent_version. PreviewIn obě pole dovoluje vynechat s None. Intervalový validator připouští 1, 7, 30; kategorie a povinné jádro kontroluje služba.

PUT/settings mapuje vypnutí jádra na 422 donation_core_category_required a ostatní kategorický ValueError na 422 donation_unknown_category. Nejde o operaci grant souhlasu.

POST/preview volá limiter s parametry 6 požadavků / 60 sekund podle účtu ještě před try. Potom případně normalizuje kategorie a volá nahled pouze s nimi. Deklarovaný interval_days nepředává; klient jím tedy nezmění vzorkovací okno. Uvnitř try platí finally rollback i při kategorické chybě. Odmítnutí limiterem před try touto finally větví neprojde. Samotné chování společného limiteru závisí na jeho prostředí a není zde nově vykonané.

PreviewOut vrací counts, period, removed, preview_text a sample_window_days s default 1. Pole counts obsahuje samostatné celkové SQL počty za serverem počítané oblasti; čitelná preview_text je omezená denní ukázka. Tyto dvě velikosti se nemusí shodovat a nepředstavují potvrzení celého budoucího exportu.

Syntetický, neprovedený vstup pro uložení jádra:

~~~json
{"categories":{"glucose":true,"insulin":true,"carbs":true,"rescue":true,"profile":true,"sensors":true},"interval_days":7}
~~~

Jde o příklad známých klíčů; normalizaci vynechaných volitelných kategorií provádí služba. Názvy jídel patří v současném obsahu ke carbs; obecné tvrzení bez veškerého volného textu by bylo nesprávné. Podrobnosti jsou v [obsahu balíčku](../technika/darovani-dat-format.md).

## Zapnutí, vypnutí a odvolání

POST/enable nejprve používá již udělený darovací souhlas a další brány služby. Kategorické chyby dostávají 422. DarovaniChyba ze služby vyvolá rollback a strukturovanou chybu s jejím statusem, kódem a důvodem. Předchozí samostatný grant není tímto rollbackem automaticky odvolán.

Výsledek zapnutí obsahuje enabled, donor_id, revocation_code_already_shown a nullable revocation_code/next_due_at. Vydání kódu je zaznamenané serverem; tato odpověď ještě neprokazuje jeho uložení telefonem. Bezpečné uchování a chování při opakovaném zapnutí popisuje [průvodce](../uzivatel/darovani-dat.md).

POST/disable nejprve zavolá vypnout a potom stav. Druhé volání může selhat po již dokončeném prvním kroku. Síťová chyba proto sama nedokládá konečný stav. Vypnutí se liší od odvolání a neukončuje automaticky všechny běžící práce vláken.

POST/revoke přijímá povinné confirm:bool. False handler odmítne 422 confirmation_required. Při true deleguje na odvolat. Výstup rozlišuje revoked a nullable revocation_package s reason_code_if_null; úspěšné odvolání může být bez vytvořeného souboru. Cesta nemá vlastní obecnou feature gate, ale její vedlejší služby stále mohou selhat. Žádný výsledek nepotvrzuje, že příjemce dostal .gbrevoke nebo vymazal své kopie.

## Přijetí a seznam balíčků

POST/packages provádí kontroly v tomto pořadí:

1. Dostupnost serveru; jinak 409 donation_unavailable s příslušným reason_code.
2. Pokud už existuje vlastní building, vrátí 409 donation_already_building/building; jinak pokračuje ke kontrole nastavení.
3. Nastavení existuje a enabled; jinak 409 donation_unavailable/user_disabled.
4. Platný darovací souhlas; jinak 409 consent_missing/consent_missing.
5. Limiter s parametry 3 požadavků / 3 600 sekund podle účtu.
6. Založení manual balíčku; chybějící identita dává 409 donation_unavailable/revoked.
7. Sestavení DTO a vytvoření samostatné asynchronní úlohy. Teprve potom vrací 202.

Přijaté DTO není samotný soubor a není potvrzením ready. Kontrolní SELECT building sám neprokazuje atomické vyloučení druhého souběžného přijetí. Služba sestavení má vlastní další pravidla a transakce.

GET/packages vrací všechny vlastní stavy a druhy, bez parametrů stránkování a bez obecné availability podmínky. Aktuální seznam je oddělený od existence souboru při následném GET. Pole counts, size_bytes a časy mohou být None.

## Vlastnictví, čtení a mazání

Chybějící nebo cizí package_id vrací stejnou 404 donation_package_not_found. Preview vyžaduje ready a čitelný odvozený náhled. Download navíc vyžaduje file_name a dostupné bajty. Není-li stav nebo obsah k dispozici, vrací 410 donation_package_gone; pro chybějící soubor používá důvod nevime.

Download nastaví downloaded_at v UTC a commitne před vytvořením Response s bajty a Content-Disposition. Čas proto není důkaz dokončeného přenosu do telefonu, sdílení ani potvrzení výzkumníka. Opakovaný serverový download může čas znovu aktualizovat.

DELETE odmítá building (409). Jinak nejprve zavolá diskový úklid obou souborů. Ignoruje jeho bool výsledky, jen ready přepne na deleted/deleted_at a poté commitne. Odpověď 204 neprokazuje úplné fyzické odstranění. Smazání balíčku neodvolá soubory u příjemce a diskové změny nejsou součástí SQL rollbacku.

## Odeslání do schránky a dokumenty

Operace POST /packages/{package_id}/send, POST /revocation/send a GET /documents jsou v routeru od 25. 10. 2026 (commit `a314d2994`) a nasazený backend je obsahuje od téhož dne. Podrobný výklad je v [serverovém rozhraní schránky](../technika/darovani-dat-api-schranky.md#rozhraní-a-dosažení) a v [popisu odeslání, odvolání a dokumentů](../technika/darovani-schrankou.md). Jednotlivé handlery popisuje reference: [send_package](../reference/backend/darovani-dat-api.md#symbol-8610f35819796a38), [send_revocation](../reference/backend/darovani-dat-api.md#symbol-dc07be86d2eb5bb7) a [get_documents](../reference/backend/darovani-dat-api.md#symbol-e2d9fb1b96104c1c); volané služby jsou v [referenci schránky a dokumentů](../reference/backend/darovani-schranka-a-dokumenty.md).

POST /packages/{package_id}/send nejprve ověří vlastnictví balíčku (chybějící nebo cizí balíček vrací 404 donation_package_not_found), potom uplatní limit 10 požadavků / 3 600 sekund podle účtu (při překročení 429). Úspěch vrací sent, u dříve odeslaného balíčku already_sent. Chyby služby mají kód donation_send_failed se statusem a reason_code služby: 404 nebo 409 package_not_ready; 409 dropbox_not_configured, donation_disabled, user_disabled, consent_missing, revoked, identity_secret_unreadable nebo důvod chybějícího platného veřejného klíče příjemce; 413 package_too_large; 502 dropbox_unreachable nebo dropbox_rejected. Neočekávaná chyba vede přes rollback na 502 s důvodem nevime. Stav sent nepotvrzuje vyzvednutí výzkumníkem.

POST /revocation/send nemá tělo a má limit 5 požadavků / 3 600 sekund podle účtu (při překročení 429). Funguje i při vypnutém darování na serveru, ale s dosud aktivní identitou vrací 409 not_revoked a bez nastavené schránky 409 dropbox_not_configured. Účet bez jakékoli identity dostane 200 s revocation null a reason_code_if_null no_identity. Nepovedené nahrání vrací 502 dropbox_unreachable nebo dropbox_rejected a neočekávaná chyba 502 nevime; všechny tyto chyby mají kód donation_send_failed. Výsledek nese revocation (sent, already_sent, nebo null s reason_code_if_null) a čítače drops_deleted, drops_not_found a drops_failed. Operace není atomická: data ve schránce mohou být smazaná, i když nahrání odvolací zprávy potom selže. Nenahrazuje první potvrzené POST /revoke.

GET /documents přijímá nepovinný dotaz lang nejvýše 16 znaků; delší vstup odmítne společná validace 422. Handler nemá vlastní závislost na DB relaci (relaci otevírá jen přihlášení přes get_current_user) a nekontroluje dostupnost darování, funguje tedy i při vypnutém darování. Podporuje cs, en a sk; jiný nebo chybějící jazyk vede na cs. Odpověď nese status, version, lang, documents a reason_code; když podklad nejde načíst ani v češtině, vrací status unavailable s reason_code documents_unavailable. Nasazený backend vrací dokumenty ve stavu approved (nasazeno 2. 12. 2026); podle záznamu projektu schválil advokát, majitel 2. 12. 2026.

## Skutečný tvar chyb

Router helper vytváří HTTPException.detail jako code, message a volitelný reason_code. Hlavní aplikace tento slovník, který nemá textové error, zabalí pod error a přidá status_code. Následuje syntetický neprovedený příklad konkrétní větve:

~~~json
{"error":{"code":"donation_unavailable","message":"Darování není dostupné.","reason_code":"server_disabled"},"status_code":409}
~~~

Tvar detail z úvodního komentáře routeru tedy není konečné tělo odpovědi v main. Mobilní parser prochází error, detail i kořen. Strukturní validační 422 vzniká v jiném společném handleru; nemá být vydávána za tuto konkrétní darovací výjimku.

## Důkazy a limity ověření

Úplně přečtený router, shodný s revizí `c66dc343d` (backend 1.56.9; router je bajtově stejný jako v `1fa2dea9e`, backend 1.56.8, v revizi `902f92c05`, backend 1.56.10, i v nasazené revizi `209cd19a9`, backend 1.56.11 ze Sestavy 1.0.0), má 16 vlastních funkcí, z toho 14 endpointů a 2 helpery. Každý je samostatně popsán v [referenci](../reference/backend/darovani-dat-api.md). Jde o statické ověření současného zdroje a volajících; nebyl proveden autentizovaný HTTP požadavek, změna souhlasu, SQL commit, vytvoření či smazání skutečného balíčku. Příklady jsou vlastní analytické ukázky a nezvyšují počet vykonaných testů.
