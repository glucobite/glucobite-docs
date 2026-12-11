# Datový kontrakt AppErrorDeviceContext

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Šest volitelných kategorií společných celé dávce: verze aplikace (30 znaků), platforma (16), OS (60), model (60), výrobce (40), SDK (integer 1–999). Null či vynechání znamená nezjištěno. Neznámá pole se ignorují; žádný hardware/person identifier není samostatným polem. Při ukládání mají dostupné texty položky přednost. Platform unknown u položky však nepřevezme android z této dávky. Texty znovu filtruje služba.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Kontext ZAŘÍZENÍ — jeden na celou dávku (ne na každou chybu).

PROČ NA DÁVCE A NE U ZÁZNAMU: model telefonu, výrobce a verze systému jsou
pro celé zařízení stejné; u záznamu by se jen opakovaly (a klient navíc
opakování téže chyby slučuje do ``occurrence_count``, takže by to nafouklo
payload bez jediné nové informace). Server hodnoty rozkopíruje do řádků,
aby se podle nich dalo agregovat v SQL.

⛔ **ŽÁDNÝ IDENTIFIKÁTOR.** Povolené jsou jen KATEGORICKÉ údaje, které sdílí
desetitisíce telefonů (``samsung SM-S911B``, ``Android 15 (SDK 35)``,
``1.0.0+1``). Sem NESMÍ přibýt ``android_id``, IMEI, sériové číslo,
``identifierForVendor`` ani hostname telefonu (na Androidu je to jméno
zadané uživatelem, tedy identifikátor OSOBY).

Pojistka je strukturální: model má **pevný seznam polí** a
``extra="ignore"`` — cokoli navíc se zahodí JEŠTĚ PŘED service vrstvou.
(Vědomě ``ignore`` a ne ``forbid``: budoucí klient nesmí kvůli jednomu poli
navíc dostat 422 a zacyklit se na dávce, kterou nikdy neodešle.)

📜 SHODA S TEXTEM SOUHLASU: účel ``analytics_diagnostics`` slibuje „verze
aplikace, verze systému, model telefonu". Tenhle výčet je přesně to — a
rozšířit ho (locale, RAM, velikost displeje, zdroj instalace…) nejde bez
NOVÉ revize textu souhlasu (``consent_texts.json`` → ``version`` + migrace),
protože změna textu bez bumpu verze tiše rozbije ``text_hash`` u už
udělených souhlasů. Hlídá to
``tests/test_consent_analytics_diagnostics_2026_08.py``.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `app_version` | ne | string; max. délka 30 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `platform` | ne | string; max. délka 16 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `os_version` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `os_sdk` | ne | integer; min 1.0, max 999.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_manufacturer` | ne | string; max. délka 40 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_model` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

