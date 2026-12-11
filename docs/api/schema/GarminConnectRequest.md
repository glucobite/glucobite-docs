# Datový kontrakt GarminConnectRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `email` | ano | string (email) | E-mail cloudového účtu, formát EmailStr; nejedná se o kód párování widgetu. |
| `password` | ano | string | Heslo pro získání cloudové relace; povinný string bez minimální délky, do GarminConnection se neukládá. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin/connect`](../operace/garmin.md#api-d6c1e19a85678dcc)

## Chování při použití

Údaje pro kompatibilní cloudový login. EmailStr a povinný password:string; žádná minimální délka hesla, prázdný string typově projde. Heslo má být použito pro získání relace, nejde o payload párování widgetu.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
