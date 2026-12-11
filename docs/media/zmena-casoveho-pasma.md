# Obrazové scénáře: změna časového pásma

[Návod](../uzivatel/zmena-casoveho-pasma.md) · [Reference](../reference/mobile/synchronizace-casoveho-pasma.md)

Pro tuto kapitolu dosud nebyly pořízené snímky ani proveden průchod na telefonu. Seznam je plán pro oddělenou syntetickou instalaci se zkušebním serverem; nepoužívat skutečné zdravotní údaje, účty ani přístupové údaje. U každého snímku uvést sestavení, Android verzi, jazyk, téma a velikost písma. Snímek dialogu nedokládá, že server pásmo převzal.

| Plán | Krok návodu | Co má být čitelné | Syntetický scénář a příprava | Co doložit zvlášť |
|---|---|---|---|---|
| `MEDIA-TZ-ZMENA-DIALOG` | 1–4 | Titulek, oba názvy pásem, „Posun hodin: -6 h“, věta o úsecích dne, tučná věta o ICR/ISF, tlačítko **Rozumím** | Emulátor s Europe/Prague a potvrzeným profilem; přepnout systémové pásmo na America/New_York (zimní datum), vrátit aplikaci do popředí | Výsledek PUT profilu a potvrzovací cache, ne jen zobrazení. |
| `MEDIA-TZ-ZMENA-RESTART` | 3 | Navíc věta o novém spuštění a o alarmech | Změnit pásmo za běhu aplikace bez restartu | Rozdíl posunu Androidu a aplikace; po restartu věta zmizí. |
| `MEDIA-TZ-ZMENA-NAVRAT` | Co se stane po volbě | Upozornění America/New_York → Europe/Prague s „+6 h“ | Po potvrzení New Yorku přepnout zpět na Europe/Prague | Nové čekající upozornění, ne opakování starého. |
| `MEDIA-TZ-ZMENA-ZPET` | Co se stane po volbě | Stejný dialog po zavření Zpět a dalším návratu | Zavřít systémovým Zpět, přepnout do pozadí a vrátit se | Že se nic nepotvrdilo. |
| `MEDIA-TZ-ZMENA-EN-SK` | — | Anglický a slovenský text všech řádků | Stejný scénář s jazykem en a sk | Shoda sdělení o ICR/ISF ve všech jazycích. |

Žádná položka tohoto plánu není důkazem pořízeného obrazu, nasazení příslušné verze ani klinického schválení.
