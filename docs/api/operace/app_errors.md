# API — technické chyby aplikace

[API rozcestník](../README.md) · [Výklad celého přenosu](../../technika/diagnostika-prijem.md) · [Úložiště a výmaz](../../technika/diagnostika-vymaz.md)

Vlastník: serverová diagnostika. Všechny čtyři operace jsou registrované v backend/routers/app_errors.py a vyžadují přístupový Bearer token přihlášeného účtu. Vlastníka odvozují z autentizace, nikoli z JSON. Provedeno 67 izolovaných kontrol modelů/služby/routeru v paměťové ASGI aplikaci; bezpečnostní závislosti byly nahrazeny. To není provozní test oprávnění. Konkrétní snímek určuje [evidence vydání](../../zmeny/vydani.md).

<a id="api-d5074c5de9a0ea4b"></a>
## POST `/api/v1/app-errors`

**ID:** API-d5074c5de9a0ea4b. Handler create_errors_batch ukládá dávku vlastní mobilní diagnostiky. Vyžaduje analytics_diagnostics přes samostatnou fail-closed závislost, nezávislou na globálním consent_enforced; její podrobný výklad je v [souhlasech serveru](../../technika/souhlasy-server.md). Připojený app_errors_rate_limit používá 12 dávek za 60 sekund na klientskou IP; není to limit počtu occurrence_count.

Povinné JSON tělo [AppErrorsBatchCreate](../schema/AppErrorsBatchCreate.md) obsahuje 1–200 položek a volitelný kontext zařízení. Čas každé položky má pásmo; null ani prázdný seznam errors není platný. Neznámé kategorie source/severity/platform normalizuje služba, ne enum validátor schématu. Vstupní user_id ani klientský fingerprint neurčují ukládaného vlastníka nebo otisk.

| Odpověď | Význam |
|---|---|
| 201 [AppErrorsBatchResponse](../schema/AppErrorsBatchResponse.md) | Počty přijatých řádků a duplicit, odmítnuté indexy. Může obsahovat accepted_count 0 a samé odmítnuté položky. |
| 403 | Chybějící diagnostický souhlas: consent_required:analytics_diagnostics. |
| 422 | Chyba struktury či validace kterékoliv položky odmítá celý požadavek. |
| 429 | Připojený limiter odmítl nadlimitní přenos. |
| Chyba společné autentizace nebo serveru | Handler se nemusí dokončit; chyby commitu/rollbacku jsou odlišné od zachyceného insertu. |

Idempotence je dvojice vlastníka a idempotency_key. Opakování klíče nevytváří nový řádek ani nepřičítá počet jako novou chybu. Úspěšně vložené řádky služba commitne; zachycená chyba insertu rollbackne a vrátí rejected_items s třídou chyby. Index je od nuly vůči původnímu errors. Duplicity nejsou odmítnutí.

Současný mobil při všech 2xx odstraní přenesené výskyty a nečte rejected_items. Při servisním odmítnutí s HTTP 201 tedy nemá zaručené opakování. [Technický výklad](../../technika/diagnostika-prijem.md) uvádí doložený průchod a dopad na údaj posledního odeslání.

Syntetický příklad:

```json
{
  "errors": [{
    "occurred_at": "2026-01-20T12:00:00Z",
    "source": "http",
    "error_kind": "NetworkError",
    "platform": "android",
    "occurrence_count": 2,
    "idempotency_key": "documentation-example-01",
    "detail": {"message": "Synthetic connection failure"}
  }],
  "device": {"app_version": "0.0.0+0", "platform": "android", "device_model": "Example phone"}
}
```

<a id="api-deab13fe0913cb06"></a>
## GET `/api/v1/app-errors/summary`

**ID:** API-deab13fe0913cb06. Handler errors_summary vrací agregaci vlastních mobilních chyb. Nevyžaduje nově udělený souhlas pro čtení již uložených dat.

| Query | Výchozí stav a validace | Význam |
|---|---|---|
| days | 7, celé 1–90 | Dolní hranice occurred_at: současný UTC čas minus počet dní, včetně hranice. |
| group_by | kind | kind, endpoint, screen, version, fingerprint, source, status, device, manufacturer, os, os_sdk nebo platform. |
| limit | 25, celé 1–100 | Nejvyšší počet vrácených skupin, nikoli řádků ani událostí. |

Odpověď 200 je [AppErrorsSummaryResponse](../schema/AppErrorsSummaryResponse.md). total_rows a total_events se vztahují na celý vybraný rozsah; groups je omezené. Chybějící skupinový údaj se zobrazí klíčem —. Prázdný výběr má nuly a prázdné skupiny. Pořadí skupin řídí součet výskytů, shody nemají druhý pevný klíč. Bez kurzoru či offsetu. Neplatný query vstup je 422; přímá služba má vlastní fallback, který veřejná route nenahrazuje.

Čtení nic nepřepisuje. Opakovaný dotaz může vrátit novější stav; dvě agregace nejsou prezentovány jako atomický snapshot. Serverové zdroje jsou z tohoto uživatelského pohledu vyloučeny. Význam ukázkových sloupců a modelových kategorií vysvětluje [AppErrorGroup](../schema/AppErrorGroup.md).

<a id="api-4889b046df480947"></a>
## GET `/api/v1/app-errors/recent`

**ID:** API-4889b046df480947. Handler errors_recent vrací poslední vlastní mobilní řádky v časovém okně. Query days: celé 1–90, výchozí 7; limit: celé 1–500, výchozí 100. Neplatné hodnoty jsou 422. Nový souhlas není podmínkou čtení.

Odpověď 200 [AppErrorsListResponse](../schema/AppErrorsListResponse.md) obsahuje items a server_time. Repository řadí occurred_at sestupně; není zde stránkovací kurzor. Detail se dešifruje do nového modelu, bez write-back do ORM. Null detail znamená chybějící detail, nikoli chybu s nulovým obsahem. Selhání dešifrování jedné položky přeruší celou odpověď; nevrací se částečný seznam. Items neobsahuje user_id ani idempotency_key.

<a id="api-61c8548dc517d382"></a>
## DELETE `/api/v1/app-errors`

**ID:** API-61c8548dc517d382. Handler delete_my_errors bez JSON těla smaže vlastní mobilní diagnostiku a pokusí se odpojit vlastníka serverových řádků. Úspěch je **204 bez těla**, nikoli JSON s počtem. Počty se zapisují pouze do request.state.

Odpojení serverových řádků je ve vlastním savepointu; jeho chyba může být zalogována a operace přesto vrátí 204 po commitu mobilního výmazu. Chyba samotného delete nebo commitu se šíří. Opakování bez nových událostí nenajde další vlastní mobilní řádky, ale souběžný sběr může mezitím přidat nové.

Tato operace neodvolá analytics_diagnostics, nesmaže místní telefonní frontu a neprovede celý úklid ConsentService.revoke. Pro zastavení dalšího sběru je rozhodující [odvolání souhlasu](../../uzivatel/souhlasy.md), nikoli pouze výmaz historie. Serverové události se fyzicky nemažou; odpojí se jejich vlastník podle [pravidel úložiště](../../technika/diagnostika-vymaz.md).
