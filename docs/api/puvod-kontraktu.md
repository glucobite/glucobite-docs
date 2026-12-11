# Původ, rozsah a meze API kontraktu

[API rozcestník](README.md) · [Datové kontrakty](schema/README.md) · [Doložená vydání](../zmeny/vydani.md) · [Ověření dokumentace](../vyvoj/overeni-dokumentace.md)

Současný souhrnný registr obsahuje **254 unikátních dvojic metoda + cesta**. Z nich je **246 operací v OpenAPI** a osm jsou metody GET/HEAD čtyř rozhraní dokumentace frameworku ve vývojové konfiguraci. Souhrn má **230 pojmenovaných schémat**. Počet metod není počtem URL, obrazovek ani úplně ověřených funkcí.

## Co bylo skutečně zjištěno

Základ pochází z dřívějšího izolovaného exportu skutečné aplikace bez startupu a sítě. Následné významové revize opravovaly či doplňovaly jednotlivé kontrakty podle aktuální implementace; jejich podklady jsou vedené po operacích. Současná kontrola porovnala úplnou množinu metod a cest proti deklaracím routerů a jejich registraci v aktuálním `main.py`.

Dvě chybějící operace byly nyní navíc zaregistrovány v samostatném FastAPI nosiči z původních dekorátorů a signatur:

| Operace | Nově ověřená struktura | Významový výklad |
|---|---|---|
| `POST /api/v1/oura/sync-if-stale` | Prefix, metoda, odpověď objekt, žádné tělo, Bearer schéma a navázané dependency | [Podmíněná synchronizace Oury](oura-synchronizace.md) |
| `GET /api/internal/admin-dashboard/v1/foods/not-found` | `top` s výchozí 20 a rozsahem 1–100, hlavička služby a Bearer schéma, odpovědi 200/422 | [Přehled nenalezených potravin](../dohled/potraviny.md) |

Pro dependency byly použity původní signatury, včetně vnořené dependency souhlasu. Jejich těla se při exportu nevykonala. Kontrola tedy dokládá podobu kontraktu a vazby, nikoli přihlášení, práva skutečného účtu, databázi, Oura přenos nebo dostupnost metody na nasazeném serveru.

17 strukturálních kontrol potvrdilo shodu množiny cest, parametry obou operací, bezpečnostní schéma, zachování dosavadních modelů a skutečnost, že doplnění změnilo právě tyto dvě operace. Textové příručky jednotlivých operací byly zachovány. Starší běhový export zůstává samostatným dokladem; tento krok **není novým úplným importem aplikace ani opětovným exportem všech odpovědních modelů**.

## Dostupnost závisí na konfiguraci a startu

Routery interního dohledu a modelového shadow rozhraní se v `main.py` importují uvnitř samostatných bloků try. Chyba importu může danou skupinu vyřadit, zatímco aplikace pokračuje. Přítomnost v souhrnu popisuje zamýšlenou registraci při úspěšném importu; sama nepotvrzuje dostupnost této skupiny v každém běhu.

Čtyři rozhraní frameworkové dokumentace, zahrnutá osmi metodami, patří vývojové konfiguraci: `/internal/openapi.json`, `/internal/docs`, `/docs/oauth2-redirect` a `/internal/redoc`. Nejsou běžnými operacemi mobilního klienta. Jejich dřívější export neprokazuje veřejné zpřístupnění v produkci.

Pole `info.version` souhrnného OpenAPI zůstává `1.0.0`, protože stejnou hodnotu záměrně používá konstrukce aplikace. Nelze z něj odvozovat vydání backendu. Konkrétní verze a instalace mají vlastní [evidenci](../zmeny/vydani.md).

## Jak číst schéma a lidský výklad

OpenAPI je doklad deklarovaných parametrů, typů a části chyb. Neprokazuje klinický význam čísla, provedení transakce, idempotenci, souběh ani skutečný obsah všech dynamických odpovědí. Zvlášť u obecného `dict`, ručně sestavovaného HTML/JavaScriptu nebo chyb zachycených uvnitř handleru je rozhodující popis konkrétní operace.

Text deklarace může obsahovat zjednodušení, které tělo programu neplní za všech okolností. Například slib „nikdy 500“ u podmíněné synchronizace Oury se nevztahuje na chyby všech vnějších dependency a middleware. Dokumentace proto výslovně odděluje deklarovaný popis, přezkoumané chování a skutečně vykonané scénáře.
