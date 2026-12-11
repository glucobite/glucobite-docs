# Datový kontrakt DataSourceIntentIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jeden záměr: „u zdroje ``key`` chci ``intent``".

* ``key``    — klíč z registru (``oura`` / ``garmin`` / ``health_connect`` …).
               Validuje router přes ``is_valid_source_key()`` → 422 se
               seznamem povolených klíčů.
* ``intent`` — ``use`` / ``dont_use`` / ``pause``. Validuje router přes
               ``VALID_INTENTS`` → 422.
* ``set_by`` — volitelné; ``None`` = server dosadí ``user``. Klient smí
               poslat jen ``user`` / ``wizard``. ⛔ ``system`` z klienta =
               422 — to je stav, který si smí nastavit jen backend sám
               (odvozený záměr musí být viditelně označený jako odhad, a
               to nemůže tvrdit klient).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `key` | ano | string; min. délka 1, max. délka 32 | Popis není součástí schématu; význam určuje operace a modul. |
| `intent` | ano | string; min. délka 1, max. délka 16 | Popis není součástí schématu; význam určuje operace a modul. |
| `set_by` | ne | string; min. délka 1, max. délka 16 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Vstup jedné volby: povinný key délky 1–32, povinný intent délky 1–16 a volitelný set_by délky 1–16 neboNone. Zakazuje dodatečná pole; konkrétní hodnoty povoluje až router podle registru. Řetězce netrimuje a neznámý key nebo intent se odmítne před zápisem celé dávky.

[Úplný API kontrakt](../operace/data_sources.md) · [Stavová pravidla](../../technika/stavy-zdroju-api.md) · [Reference](../../reference/backend/stavy-zdroju-api.md).
