# Datový kontrakt ExportGenerateBody

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Volitelné tělo ``POST /export/generate``.

🔴 Chybějící tělo NEBO prázdný seznam = PŘESNĚ dnešní chování (starší APK
tělo neposílá vůbec; nové APK při „Zahrnout" taky ne). Jen neprázdný
seznam něco mění — a to ⛔ jen pro ten jeden export (server volbu
NEUKLÁDÁ jako preferenci, viz ``generate_report``).

Klíče se validují v routeru proti registru (neznámý ⇒ 422, ⛔ ne tiché
ignorování — pacient by věřil, že zdroj vynechal, a lékařka by ho viděla).

⚠️ ``extra="ignore"`` ZÁMĚRNĚ (ne ``forbid`` jako u ``/data-sources``):
tohle tělo je na cestě k vytvoření zprávy pro lékaře. Kdyby budoucí APK
přidalo pole dřív, než ho server zná, ⛔ nesmí kvůli tomu spadnout
generování reportu pro všechny. Neznámé POLE ignorujeme; neznámý
KLÍČ ZDROJE ne — to je rozdíl mezi „nerozumím formátu" a „nerozumím
tomu, co pacient chce vynechat".

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `exclude_sources` | ne | pole: string | Popis není součástí schématu; význam určuje operace a modul. |
| `sharing_acknowledged` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sharing_ack_client` | ne | string; max. délka 32 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/export/generate`](../operace/export_report.md#api-73f957b526eb0fb0)
