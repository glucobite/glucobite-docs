# API kontaktu provozovatele

[API](README.md) · [Návod](../uzivatel/kontakt.md) · [Technický tok](../technika/kontakt-a-provozni-nastaveni.md) · [Reference](../reference/backend/kontakt-a-adresy.md)

**GET `/api/v1/app/kontakt`** vrací přihlášenému klientovi kontakt nakonfigurovaný provozovatelem této instance. Operace nemá query, cestové parametry, tělo ani stránkování a nic neodesílá.

<a id="api-515539803d7c5e0a"></a>

**ID:** `API-515539803d7c5e0a` · [Schéma `KontaktResponse`](schema/KontaktResponse.md).

<a id="přístup-vstupy-a-odpověď"></a>

## Přístup

Endpoint vyžaduje `get_current_user`. Identita se dále nepoužívá k výběru kontaktu; údaj je společný pro přihlášené uživatele dané instance. Odmítnutá autentizace není úspěšná odpověď s `email: null`.

## Odpověď s nastaveným kontaktem

```json
{
  "email": "support@example.invalid",
  "reason": null,
  "message": null
}
```

Backend kontakt ořízne, ale neověřuje jeho syntaxi ani doručitelnost. Doména příkladu je úmyslně nefunkční.

## Odpověď bez kontaktu

```json
{
  "email": null,
  "reason": "not_configured",
  "message": "Správce serveru nenastavil kontakt."
}
```

`reason` je strojově čitelný důvod současné větve a `message` její české vysvětlení. Současný mobil tato dvě pole nečte: chybějící či nepoužitelný `email` a také HTTP 404 převádí na nenastavený kontakt; ostatní chyby na nedostupný kontakt. Backendová pole proto sama nedokládají konkrétní zobrazenou větu v aplikaci.

<a id="účinky-opakování-a-chyby"></a>

## Účinky a meze

Handler pouze čte už načtené `Settings` a sestaví model. Nevytváří zprávu, nemění konfiguraci a neotevírá poštovního klienta. Starší server bez registrované trasy může vrátit 404, síť může selhat a konfigurace se bez obnovení běžícího nastavení nemusí změnit. Současný mobil rozlišuje nenastavený a nedostupný kontakt uvedeným pravidlem nad `email` a typem chyby, nikoli čtením `reason` nebo `message`.

<a id="klient-a-ověření"></a>

Tento popis je doplnění aktuálního modelu podle statické kontroly zdroje, ne nový importem vygenerovaný úplný OpenAPI export.

