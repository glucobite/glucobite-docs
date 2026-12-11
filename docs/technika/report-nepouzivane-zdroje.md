# Volba nepoužívaných zdrojů před reportem

[Technika](README.md) · [Obrazovka reportu](export-obrazovka.md) · [Postup pro uživatele](../uzivatel/report-a-sdileni.md#příprava-a-vytvoření) · [Reference 18 definic](../reference/mobile/report-nepouzivane-zdroje.md)

Zařízení může mít v období zprávy záznamy, přestože je uživatel nyní označuje jako nepoužívané nebo pozastavené. Pomocný dotaz umožní před vydáním odkazu rozhodnout, zda tyto podklady zahrnout. Volba se vztahuje k jednomu reportu; nemění připojení zařízení, uložený záměr ani jeho historii.

Celý soubor `export_unused_sources_dialog.dart` byl přezkoumán ve snímku 20. října 2026. Jeho čisté helpery a asynchronní obálky byly vykonány s RAM závislostmi; skutečné zobrazení dialogu a jeho ovládání zatím při tvorbě dokumentace ověřené nejsou.

## Dotaz a pravidlo při chybě

`fetchUnusedSourcesWithDataFailOpen` volá `GET /api/v1/export/unused-sources-with-data` s `days`. Má přijímací timeout šest sekund a zároveň šestisekundový limit celého očekávaného Future. Druhá obálka zahrnuje i čekání před příjmem odpovědi. Výslovný cancel token tu není, takže konec čekání není dokladem zrušení podkladového požadavku.

Když dotaz, typování nebo parser vyhodí chybu, helper vrátí prázdný seznam a zanechá pouze ladicí stopu. Volající se potom neptá a pokračuje výchozím zahrnutím dat. Absence dialogu proto neprokazuje, že žádný nepoužívaný zdroj s daty neexistuje; může znamenat i nedostupnou kontrolu.

V izolované zkoušce se skutečně vykonal krátký vložený limit jedné milisekundy nad čekajícím Future. Nejde o měření šestisekundového dotazu v síti nebo rychlosti serveru.

## Parsování jedné položky a celé odpovědi

| Pole | Zpracování | Co se nekontroluje |
|---|---|---|
| `key` | Nullable string, oříznutí mezer; bez klíče se položka vynechá | Seznam známých integrací |
| `label` | String s oříznutím; chybějící nebo prázdný nahradí klíč | Vhodnost textu pro zvolený jazyk |
| `intent` | String, chybějící je prázdný | Zda opravdu jde o `dont_use` nebo `pause` |
| `days_with_data` | `num` převedené na celé číslo, null je 0 | Nezápornost a vztah k délce období |

`tryFromJson` přes název a obecný komentář není bezvýjimečný parser každého vstupu. Například číselný klíč nebo řetězec namísto počtu dnů vyvolá chybu přetypování. `parseUnusedSourcesResponse` ji samo nezachytí: pokud je uprostřed seznamu vadná položka, nedokončí se celý výsledek. Až vnější fetch obálka z této chyby udělá prázdný seznam, takže nevrátí ani platné položky před ní.

Nemapové body, chybějící seznam `sources` nebo jiný typ kolekce přímo vedou k prázdnému seznamu. U jednotlivých položek se přeskočí `null` vrácené parserem. Platné pořadí a duplicity se zachovají a výsledek je neměnný seznam. `shouldAskAboutUnusedSources` kontroluje jen neprázdnost, nikoli pozitivní počet dnů.

## Jedna volba pro celý seznam

Dialog uvádí popisek každého zařízení a počet dnů s daty, vysvětluje viditelnost vynechání ve zprávě a připomíná, kde se mění trvalé nastavení. Neposkytuje jednotlivá zaškrtávátka. Zahrnutí nebo vynechání se vztahuje ke všem nabídnutým klíčům.

Klepnutí mimo dialog jej podle `barrierDismissible:false` nezavře. Zavření s null výsledkem se mapuje na `cancelled`; volající `ExportPage` potom nevydá odkaz. Skutečné systémové gesto Zpět nebylo při tvorbě dokumentace vykonáno. Obsah se posouvá a texty získává z lokalizace; popisky zdrojů přebírá ze serveru.

## Tělo požadavku

`buildGenerateBodyForDecision` vždy vytvoří `sharing_acknowledged` z povinného bool parametru. Ani zde samotná hodnota `true` nedokazuje zobrazení dialogu; odpovědnost za její předání po potvrzení nese volající. Verze klienta se trimuje a přidá jako `sharing_ack_client`, jen když zůstane neprázdná.

| Rozhodnutí | Další obsah těla |
|---|---|
| `include` | Žádné `exclude_sources` |
| `exclude` a neprázdný seznam | Všechny klíče v původním pořadí, včetně duplicit |
| `exclude` a prázdný seznam | Žádné `exclude_sources` |
| `cancelled`, pokud by se chybně dostalo až sem | Základní tělo bez vynechání; builder sám síťový úkon nezastavuje |

Příklad se syntetickými zdroji: při vynechání Oury a Garminu, potvrzení úkonu a známé verzi vytvoří tělo tvar:

```json
{
  "sharing_acknowledged": true,
  "sharing_ack_client": "synthetic-version",
  "exclude_sources": ["oura", "garmin"]
}
```

Seznam neposkytuje lokální záruku, že klíče přijme server. Serverový kontrakt a význam vynechání popisuje [API reportů](../api/reporty.md). Celý kontext časových oken, potvrzení, zrušení a mezery mezi asynchronními kroky je v [obrazovce reportu](export-obrazovka.md).
