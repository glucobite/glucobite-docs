# API vlastních dat a ukončení účtu

[API příručka](README.md) · [Uživatelský návod](../uzivatel/ucet-a-data.md) · [Serverová služba](../technika/vlastni-data.md) · [Mobilní klient](../technika/moje-data-mobil.md) · [Generovaný kontrakt](operace/data_subject.md)

Tři operace používají přihlášeného `current_user` a společnou Bearer autentizaci. Nemají parametr cizího user_id a nevyžadují správní roli. Jejich účinek se výrazně liší: export vytváří kopii, deaktivace zastaví dostupnost účtu se zachováním dat a DELETE provede nevratný výmaz. Skutečným klientem je `DataSubjectApiClient` z obrazovky Moje data a účet.

## GET /api/v1/data/export

**Účel:** získat vlastní export podle společného registru vlastnictví. Query `format` je enum `zip|json`, default zip; není zde časové období, stránkování ani volba tabulek. Heslo pro znovuověření se nevyžaduje. Neznámý formát vrací 422 před voláním služby.

Úspěch 200 má `application/zip` nebo `application/json`, Content-Disposition s doporučeným `glucobite_data_<uid>_<UTCdatum>.<přípona>` a souborovou odpověď. ZIP má účet, 56 tabulkových exportů, dostupné přílohy a manifest. JSON má stejné tabulkové/účtové části a pouze metadata příloh. Konkrétní výjimky a redakci uvádí [serverový rozsah](../technika/vlastni-data.md); označení kompletní export není příslib bitové kopie všech úložišť.

Služba nejprve sestaví dočasný soubor a commitne audit data.export, potom jej router začne odesílat. Po běžném dokončení FileResponse připojená BackgroundTask zkusí temp odstranit. Starlette 0.47.2 po běžném dokončení FileResponse spouští background úkol, ale časné návraty 400/416 při vadném nebo nevyhovujícím Range a výjimky při přípravě či přenosu mohou tento bod minout. Volání není chráněno všeobecným finally; background cleanup tedy není zárukou úklidu při každém ukončení. Viz [oficiální FileResponse 0.47.2](https://github.com/encode/starlette/blob/0.47.2/starlette/responses.py#L339-L377) a [BackgroundTask](https://github.com/encode/starlette/blob/0.47.2/starlette/background.py#L17-L29). Nový GET lze opakovat pro další kopii; vytvoří další audit, může zachytit novější data a vrátí nové generated_at. Není zde idempotency key nebo serverová cache exportu. Nebyla ověřena časová konzistence při souběžném zápisu do různých tabulek.

Syntetický požadavek:

```http
GET /api/v1/data/export?format=json HTTP/1.1
Host: example.invalid
Authorization: Bearer SYNTHETIC-NONFUNCTIONAL-TOKEN
```

Chyba databáze, serializace, archivního zápisu nebo auditu může zabránit vytvoření odpovědi. Neověřitelné přílohy však služba zaznamená do manifestu a dostupný export může vrátit HTTP 200: files_complete=false, files_unverifiable=[{path,error}]. Počet je i v interním summary a auditu; router summary ignoruje a nepřidává zvláštní stav ani hlavičku. Klient musí přečíst manifest uvnitř souboru. JSON příznak se týká metadat příloh, nikoli jejich obsahu; FileNotFoundError při zmizení mezi kroky se přeskočí bez chyby. Selhání auditu po sestavení může zanechat temp, protože response cleanup ještě nevznikl. Telefon navíc drží přijaté bajty v paměti, nastavuje pětiminutové send/receive timeouty a zvlášť ukládá/sdílí kopii. Tyto klientské kroky nejsou součástí serverového HTTP 200.

## POST /api/v1/account/deactivate

**Účel:** vratně označit vlastní účet jako neaktivní. Bez těla, query, dodatečného hesla či confirm. Služba nastaví is_active=false, odvolá všechny refresh relace, zapíše audit a commitne; zdravotní data a integrační přístupy ponechá.

Úspěšná odpověď:

```json
{"status":"deactivated","user_id":701}
```

Číslo je pouze syntetický příklad. Další použití neaktivního účtu omezuje společná autentizace. Reaktivace není párovou operací tohoto routeru a nelze ji vyvolat opakováním přihlášení nebo resetem hesla. Správce ji provede skriptem `deploy/spravce/ucet_znovu_aktivovat.py` (pomocník serveru mimo obraz backendu, příkaz ke spuštění je v hlavičce souboru) podle štítku `P-…` z dohledu: bez `--ostre` jen vypíše stav, s `--ostre --potvrzuji <stejný štítek>` nastaví jen `is_active=True`, ve stejné transakci zapíše do auditu záznam `account.reactivated` a nic jiného nemění; účet se pak přihlásí původním heslem. Opakovaný požadavek může být odmítnut už proto, že první deaktivace uspěla. Mobilní odhlášení (v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) běžné `logout`) a návrat na přihlášení následují až po odpovědi; jejich selhání nevynuluje serverový commit.

## DELETE /api/v1/account

**Účel:** nevratně odstranit vlastní účet a jeho registrovaná data. Bez parametrů cesty/query. Má dodatečnou dependency `account_delete_rate_limit`: společný limiter nyní vymezuje pět pokusů za 60 sekund pro klientskou IP. Reálný stav limiteru/proxy nebyl v novém ASGI ověření vykonán; byl zde výslovný nosič.

Tělo:

| Pole | Kontrakt |
|---|---|
| confirm | Bool, default false. Handler vyžaduje true. |
| password | Povinný řetězec alespoň jednoho znaku; skutečné aktuální heslo se znovu ověřuje serverem. |

```json
{"confirm":true,"password":"SYNTHETIC-EXAMPLE-ONLY"}
```

Žádné pole s uživatelským ID ani kontrolním slovem SMAZAT se neodesílá. Slovo je lokální pojistka telefonu, ne náhrada autentizace. Heslo složené z mezer projde strukturální délkou, jeho správnost však stále rozhoduje ověřovač. Neznámá pole výchozí Pydantic model ignoruje.

Po validaci těla router nejprve ověří confirm. Bez něj nevstoupí do kontroly hesla. Potom zavolá password reauth a až po úspěchu hard_delete. Služba má [přesné databázové a souborové hranice](../technika/vlastni-data.md). User ID pro odpověď zachytí před fyzickým odstraněním objektu.

| Odpověď | Význam |
|---|---|
| 200 | Databázový výmaz dokončen a vytvořen veřejný výsledek; soubory mohou čekat na dočištění. |
| 400 | confirm není true. |
| 401 | Společná autentizace odmítla relaci nebo znovuověření odmítlo heslo. |
| 422 | Chybějící/prázdné heslo nebo jiný vadný vstupní model. |
| 429 | Společný limit pokusů. |
| Jiná chyba / ztracená odpověď | Nelze z obecné síťové chyby automaticky odvodit, že server nic neprovedl. |

Příklad úspěšné odpovědi s nedokončeným souborovým úklidem:

```json
{
  "status":"deleted",
  "user_id":701,
  "total_rows":5,
  "files_deleted":4,
  "deleted":{"glucose_readings":3,"insulin_doses":2},
  "files_cleanup_pending":2,
  "had_donation":true,
  "donation_revoked":false,
  "donation_sent_not_revoked":2
}
```

Příklad je zkrácený na dvě tabulky. Skutečný deleted obsahuje předem spočtené delete-enabled položky včetně nul. total_rows je jejich součet; není počtem všech fyzických změn včetně users, FK SET NULL, potlačení a artefaktů. files_deleted počítá doložené odstranění při tomto běhu. files_cleanup_pending je počet nevyřízených souborů nebo neověřených položek; může být spodní mez. Pole má default 0 pro kompatibilitu.

Interní files_cleanup_scheduled, training_suppressed a artifacts_purged router do veřejné odpovědi nepředává. Současný mobil navíc files_cleanup_pending ignoruje a zobrazí pouze total_rows/files_deleted. Výsledná věta v telefonu proto nenahrazuje provozní kontrolu dočištění.

DELETE nemá idempotency key ani zámek celého účtu. Po skutečném smazání není běžné opakování totéž co neškodné DELETE chybějícího podřízeného záznamu: autentizace už nemá původního aktivního vlastníka. Souběžné skutečné PostgreSQL požadavky nebyly ověřeny. Operace neodvolává kopie, které už uživatel exportoval mimo aplikaci.

## Auditní kontext a důkaz

Router předává IP ze společného helperu a nejvýše 500 znaků User-Agent. Zdejší helper sám nezaručuje správné nastavení důvěry k proxy. Důvěryhodný původ IP, globální error middleware a původní JWT zůstávají oddělené vrstvy.

Ve starších 87 izolovaných kontrolách byly použity tehdejší route registrace, vstupní a odpovědní modely s vlastními otisky; HTTP část běžela uvnitř procesu se syntetickou identitou a servisní náhradou. Nová aditivní trojice darovacích polí byla posouzena pouze ze zdroje, bez nového HTTP nebo aplikačního běhu. Samostatně byly vykonány původní řídicí metody služby s explicitní DB náhradou a skutečnými umělými soubory v dokumentaci. Nejde o test živého účtu, produkčního serveru, skutečného hesla nebo transakce PostgreSQL.

## Darovací úklid ve výsledku výmazu

Interní služba vrací donation_files_deleted a donation_files_pending, ale router je do veřejné AccountDeleteResponse nepředá. Nulové files_cleanup_pending proto nevypovídá o darovací složce; ta se čistí samostatně až po DB commitu. [Přesná hranice](../technika/vlastni-data.md#darovací-soubory-při-výmazu-účtu).

## Darovací stav před výmazem

Aktuální zdroj odpovědi má devět polí. Přidává `had_donation`, `donation_revoked` a `donation_sent_not_revoked`, všechna volitelná s výchozím null. Při chybě zjištění server zachová null; nepřevádí je na potvrzené false/0. `had_donation` znamená existenci místní identity, `donation_revoked` nepřítomnost aktivní identity u existujícího dárce a čítač jen místní data/sent balíčky aktivních identit. Nejde o živý výpis schránky ani potvrzení výmazu výzkumných kopií. Přesné větve, SAVEPOINT a souběh popisuje [technický kontrakt](../technika/vymaz-uctu-a-darovani.md).

Mobil nabízí odvolání samostatně před DELETE. Serverový handler jeho dokončení nevyžaduje a sám jej neprovádí. Dosavadní AccountDeleteResult čte jen total_rows/files_deleted; nové serverové příznaky nejsou tímto výsledkovým modelem prezentovány. `donation_files_deleted/pending` router dál neodesílá a není opraveno dosavadní neúplné předání souborového výsledku. Nový source-only přezkum nemění historický generovaný OpenAPI ani počet 265 API deklarací.

