# API reportů: význam, opakování a chyby

[API](README.md) · [Technický průchod](../technika/reporty.md) · [Uživatelský postup](../uzivatel/report-a-sdileni.md) · [Kontrakt exportu](operace/export_report.md) · [Kontrakt HTML](operace/report_html.md)

Tato kapitola vysvětluje reportové odkazy a související exporty. Přesná pole schémat jsou propojena z generovaného kontraktu. `/api/v1/export/*` zde uvedené používá přihlášení uživatele; `/report/{token}*` používá tajný token v URL bez přihlášení příjemce. Token do reportu není přihlašovací token aplikace ani token Garminu.

## Vstupy a operace

| Metoda a cesta | Chování |
|---|---|
| `GET /api/v1/export/period?days=14` | Převádí období na datum od/do a zónu profilu. `days` celé číslo 7–90, výchozí 14. `date_to` je poslední zahrnutý den, přestože vnitřní časová hranice je následující půlnoc bez jejího zahrnutí. |
| `GET /api/v1/export/unused-sources-with-data?days=14` | Zdroje označené jako nepoužívané/pozastavené, které mají data ve stejném reportovém období. `sources: []` znamená i možnost chyby přípravného dotazu; není důkazem absence všech takových dat. Chyba jednotlivého zdroje jej může ze seznamu vynechat. |
| `GET /api/v1/export/report-data?days=14` | Datový náhled a kvalita. Není vydáním veřejného odkazu. Používá datovou cache; konkrétní schéma viz kontrakt. Samotný handler nevstupuje do semaforu `render_slot` veřejného HTML. |
| `POST /api/v1/export/generate?days=14` | Vytváří nový token, vrátí `id`, `report_url`, `pdf_url`, `token`, `expires_at`. Sestavení HTML nastane při otevření. `days` 7–90. Není idempotentní: každý přijatý pokus vytváří další token. |
| `GET /api/v1/export/tokens` | Nejvýše 100 vlastních záznamů od nejnovějšího; bez stránkování a bez původní tajné URL. Stav `aktivni`, `vyprsel` nebo `zneplatnen`; odvolání má při určení stavu přednost před expirací. |
| `POST /api/v1/export/tokens/{token_id}/revoke` | Pouze vlastní token, jinak 404. První přijetí nastaví čas a audit; další zachová původní čas. Vždy se pokusí invalidovat cache účtu. |
| `GET /api/v1/export/csv/cgm?days=14` | K 6. 11. 2026: text CSV glykemických řádků účtu s podmínkou `GlucoseReading.is_deleted.is_(False)` od `now − days`, chronologicky; aktualizace podle zdroje, bez nového HTTP/DB průchodu. `days` 1–90. Exportní dotaz neomezuje rodinu zdroje jako hlavní report a nemá horní časovou mez. |
| `GET /api/v1/export/csv/insulin?days=14` | Text CSV nesmazaných dávek s `is_prime=False` od `now − days`, chronologicky. Nemá horní časovou mez. |
| `GET /report/{token}` | Ověření, cache / příprava, HTML. Může vrátit 202 při přípravě, 200 při vydání, 304 při shodném ETag, 404 pro neplatný odkaz, 503 při nedostupné kapacitě či chybě, 504 po časovém limitu. Omezení frekvence může odpovědět 429. |
| `GET /report/{token}/status` | Po ověření tokenu vrací JSON `state: working / ready / failed`. `working` může obsahovat fázi a uplynulé sekundy vlastního reportu; timeout stavového dotazu se zde převádí na `working`, nikoli jistotu skutečného běhu. Může znovu naplánovat přípravu. |
| `GET /report/{token}/pdf` | Po ověření vrátí HTML s návodem k tisku, nikoli PDF bytes. Stav 200 proto neznamená vznik PDF. |
| `GET /report/_assets/{filename}` | Veřejné povolené soubory pro grafy; neumožňuje libovolný soubor serveru. |

Oprávnění a validace dotazů probíhají před čtením pacientských dat. Chyby přihlášení se řídí [účtem](../uzivatel/ucet-a-data.md); tento popis neuděluje běžnému uživateli přístup k jinému `user_id`.

## Potvrzení vytvoření

```json
{
  "exclude_sources": ["garmin"],
  "sharing_acknowledged": true,
  "sharing_ack_client": "synthetic-client"
}
```

Příklad je syntetický. Klíče `exclude_sources` musí být skutečné klíče registru zdrojů daného serveru; neznámý klíč způsobí 422. Prázdný seznam nebo chybějící pole znamená nevynechávat zdroje. Seznam se normalizuje a uloží k tokenu; neaktualizuje profil. Neznámá ostatní pole těla se ignorují kvůli kompatibilitě.

`sharing_acknowledged=true` zapisuje čas potvrzení. `false` vrátí 422 před vytvořením tokenu. `null`, chybějící pole nebo chybějící celé tělo zůstává podporovanou kompatibilní větví: token vznikne, ale čas potvrzení je NULL. **NULL neznamená potvrzeno.** Aktuální mobil posílá potvrzení při konkrétním úkonu. `sharing_ack_client` je nejvýše 32 znaků, ořízne se na okrajích a ukládá se jen s potvrzením; prázdné nebo chybějící znamená neznámou verzi klienta. Jde o klientovo tvrzení, nikoli kryptografický důkaz jeho verze.

Při generování server odstraní záznamy s expirací přísně menší než aktuální čas. Vydání tokenu a jeho vlastnictví jsou uloženy v transakci před vrácením URL. Ztracenou odpověď nelze bezpečně opakovat jako totožnou operaci; ověřte seznam vydaných odkazů. Výchozí TTL je 48 hodin, autoritou je `expires_at` odpovědi.

## Význam nul, časů a souborů

`access_count=0` je uložený počet evidovaných otevření, ne záruka, že obsah nikdo neviděl. `last_accessed_at=null` znamená chybějící evidovaný přístup; audit může selhat nezávisle na vydání HTML. `revoked_at=null` pouze říká, že není uložené odvolání; odkaz může být expirovaný. Prázdné `excluded_sources` znamená bez tohoto výslovného vynechání, nikoli přítomnost všech zdrojů.

Časy tokenů jsou ISO 8601 s UTC posunem. CSV `timestamp_utc` zachovává serverový čas záznamu, `timestamp_local` je zóna uživatele ve formátu bez offsetu, takže při podzimní změně času může být místní text nejednoznačný; k rozlišení použijte UTC sloupec. Glykémie CSV je v mmol/l zaokrouhlená na dvě desetinná místa, inzulin `amount_units` v U. Případný `pen_serial` je identifikátor zařízení, nikoli jednotka dávky.

Výstupní HTML nemá pevně zmrazené období v tokenu. Klienti archivující výsledek musí uchovat konkrétní obsah a jeho období, nikoli jen URL. `pdf_url` je kompatibilní pole, přestože současný cíl poskytuje instrukce. HTML cache nenese soukromou URL; platnost se vloží až při vydání konkrétnímu tokenu.

**ID:** API-REPORT-SEM. **Vlastník:** backend. **Stav:** významová revize uvedených operací podle implementace; integrační průchod se skutečnou DB neproveden. **Vydání:** [evidence](../zmeny/vydani.md). **Kontext:** `routers/export_report.py`, `routers/report_html.py`, `schemas/export.py`, `middleware/rate_limit.py` a `middleware/timeout.py`.

[Cache a HTTP hlavičky](../technika/report-cache.md) doplňují přesný ETag, weak prefix, wildcard a private/no-cache. Tyto hlavičky nejsou no-store, odvolání kopie u příjemce ani náhrada kontroly tokenu.

[Přístup, jazyk a platnost odkazu](../technika/report-vstupy.md) mají 63 izolovaných kontrol. Asset endpoint má [úplný lidský kontrakt](operace/report_html.md#api-7d318ce0914fec99); vrací JavaScript s roční cache a nečte data účtu. Čítač otevření není počet unikátních příjemců ani potvrzení přečtení.

Všechny čtyři veřejné reportové operace mají [úplný lidský kontrakt](operace/report_html.md). [Příprava reportu](../technika/report-priprava.md) dokládá 202/status, přesný význam working/ready/failed, odlišnou busy volbu formátu a odvolání u již běžícího požadavku.


[Technický výklad vydání a stavů](../technika/report-vydani-odkazu.md) a [CSV sloupce a čas](../technika/report-csv-presny-kontrakt.md) rozvádějí tento kontrakt. Nový důkaz přímo provedl původní těla s RAM účinky; nenahrazuje HTTP autorizační průchod.
