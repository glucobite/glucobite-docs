# Datový kontrakt LhutaInfo

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⏱️ Co appka smí říct o lhůtě — ⭐ a **jen když je to pravda**.

🔴🔴 Dokud je varianta C vypnutá, je tenhle blok ⭐ **inertní**
(`zapnuto=false`, prázdno). ⛔ Appka pak ⛔ NESMÍ mluvit o zastavení —
⭐⭐ *nesmíme hrozit něčím, co neuděláme.* Je to táž třída lži jako
slib, který kód neumí splnit, jen obráceným směrem.

⭐ Naopak když se zapne, appka dostane **lhůtu i jmenný seznam ze
serveru** ⇒ ⛔ nemá (a ⛔ nesmí mít) žádné z těch čísel natvrdo.
*Číslo, které někde žije podruhé, se dřív nebo později rozejde.*

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `zapnuto` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `lhuta_dnu` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `zastavitelne` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `nikdy_nezastavime` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `zbyva_dnu` | ne | object; výchozí `{}` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

