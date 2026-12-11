# API návrhu a potvrzení

[Rozcestník](../README.md) · [API](README.md) · [Algoritmus](../medicina/davka.md)

Vlastník: backend a mobilní klient. Platnost: [snímek V1](../zmeny/vydani.md). Stav: registrace a schémata exportována bez startupu a databáze, chování přečteno v implementaci. Operace nejsou klinickou zkouškou.

Prefix routeru je `/bolus-calculator`; pod serverovou registrací `/api/v1` vznikají plné cesty níže. Autentizace používá přístupový JWT uživatele v `Authorization: Bearer …`; server načítá IOB parametry a profil stejného účtu. Vyžaduje transakční databázi. Všechna ukázková data jsou syntetická.

| Metoda a cesta | Účel | Zápis a opakování |
|---|---|---|
| `POST /api/v1/bolus-calculator/suggest` | Vytvořit jídelní návrh a jeho vysvětlení | Může vytvořit záznam návrhu; opakování není deduplikace podle těla |
| `POST /api/v1/bolus-calculator/korekce` | Samostatná korekce bez jídelního základu | Samostatné stavy dávka/nula/nevíme; nezaměňovat se suggest |
| `POST /api/v1/bolus-calculator/confirm` | Přijmout existující návrh po revalidaci | Zámek řádku; opakování již přijatého návrhu vrací původní přijetí |

Další operace routeru, včetně historie, zaznamenání odkrytí stropu a servisního přepočtu, jsou v [úplném registru API](README.md). Úplné typy a výchozí hodnoty jsou v exportovaném kontraktu; význam důležitých stavů je součástí této stránky.

## Vyžádání návrhu

```http
POST https://api.example.invalid/api/v1/bolus-calculator/suggest
Authorization: Bearer NEFUNKCNI_UKAZKOVY_TOKEN
Content-Type: application/json

{
  "meal_id": 0,
  "portions": 150,
  "portion_unit": "g",
  "carbs_grams": 30,
  "current_cgm": 7.5,
  "current_cgm_timestamp": "2026-10-06T12:00:00Z",
  "cgm_fresh": true,
  "current_iob": 0.0,
  "current_trend": "stable",
  "current_trend_rate": 0.0,
  "client_unsynced_iob": 0.0,
  "pen_step_u": 1.0
}
```

Čas v ukázce není určen pro živý požadavek. Server při současném zpracování rozhoduje i podle svého času, profilu, historie a dávek; samotné toto tělo neurčuje číselnou odpověď. `cgm_fresh=true` nenahrazuje časovou kontrolu. `meal_id=0` umožňuje gramovou větev bez serverové katalogové předlohy.

Odpověď je slovník s návrhem a kontextem. `suggested_dose=null` znamená nedostupný návrh. `suggested_dose=0` musí být vyloženo spolu s `no_more_insulin_needed`, `eat_carbs_instead`, `reason` a `iob_strop`. `midi_suggestion` a `icr_suggestion` mohou chybět nebo být `null`; nepoužitelnou větev nelze nahradit nulou. `generated_at` a `expires_at` jsou časové značky UTC s offsetem. `dose_limited` popisuje skutečně použitá omezení a varování.

Validační chyba požadavku je HTTP 422. Chybějící či neplatné přihlášení řeší autentizační vrstva. Nedostatek klinických vstupů může být HTTP 200 s vysvětlením bez čísla: klient musí číst obsah, ne pouze status. Zejména `iob_authority_uncertain` a `server_ledger_behind` vyžadují odpovídající uživatelský stav.

## Potvrzení

```json
{
  "suggestion_id": 123,
  "actual_dose": 2.0,
  "current_cgm": 7.5,
  "current_cgm_timestamp": "2026-10-06T12:00:00Z",
  "current_iob": 0.0
}
```

ID 123 je nefunkční ukázka. Pole `actual_dose` při prvním potvrzení představuje přijímaný plán. U již přijatého návrhu a bez všech tří revalidačních polí se další hodnota jednou uloží do samostatného `observed_dose`; původní plán se nepřepíše a žádná injekce tím nevzniká. Povolený rozsah těla je 0–100 U; tento validační rozsah se nesmí interpretovat jako doporučený rozsah dávek. `meal_event_id` je volitelné; cizí záznam se k návrhu nepřipojí.

| Výsledek | Chování klienta |
|---|---|
| `200`, `status=confirmed` | Přijetí uspělo; skutečný inzulin se zaznamená zvlášť |
| `200`, `idempotent_replay=true` | Již přijatý návrh; nepočítat jako další podání |
| `200`, `status=not_found` | Návrh pro účet nenalezen; nehlásit úspěšné přijetí |
| `409`, `expired` | Nový návrh po načtení aktuálních dat |
| `409`, `inputs_changed` | Změnil se některý revalidovaný podklad; nový výpočet |
| `409`, `revalidation_required` | Chybí údaje povinné pro první přijetí |
| `422` | Neplatné tělo; neopakovat beze změny |

Při síťové nejistotě je opakování stejného potvrzení chráněno stavem návrhu a zámkem. Nezaručuje však záznam injekce ani opravu lokálních dat. Podrobné pořadí revalidace je v [CALC-POTVRZENI](../medicina/davka.md#potvrzení-samostatný-transakční-algoritmus).

[Automatické doplnění vazby skutečné dávky na návrh](../technika/parovani-davek.md) používá samostatné časové a množstevní podmínky. Přijatý návrh a později přiřazený fyzický záznam dávky jsou dvě různé události.

## Údržba odvozené historie

[Ruční přestavba a přehodnocení](prestavba-jidel.md) jsou samostatné operace. Backfill znovu sestaví vstupy protokolů; reevaluate-protocols posoudí existující vstupy. Jejich čítače nejsou potvrzením podané dávky ani úplného úspěchu každého databázového zápisu.

## Doplňující počty historie v odpovědi suggest

Současný zdroj přidává `historie_nabidka` po dokončení návrhu: jde o informační objekt počtů, případně `null` při chybě doplňku. Starší server může klíč vynechat. [Přesný kontrakt a návaznosti](../technika/historie-jidla-a-nabidka.md) popisují čítače, `zapocteno`, `jina_skupina_iob`, `nabizi_se` a mobilní výklad. Tento doplněk není novým endpointem a nemění uloženou dávku.

[Mobilní protějšek](../technika/kalkulacka-mobilni-kontrakt.md) vysvětluje přesné requesty pěti operací, parsování odpovědi a oddělení dostupnosti čísla od jeho revalidace.

[Serverové pomocné funkce](../technika/bolus-pomocne.md) upřesňují přesnou patnáctiminutovou hranici, revalidaci přes 3,9/4,5 mmol/l a rozdíl trendové složky při staré CGM mezi návrhem k jídlu a samostatnou korekcí. Jde o původní helpery a čtení volajících, nikoli nově provedený živý API průchod.

[Úplný serverový průchod potvrzení](../technika/bolus-potvrzeni-korekce.md) doplňuje přesné meze, SQL výběr poslední CGM, pořadí zaokrouhlení IOB a samostatný timestamp odkrytí. Všechny čtyři operace mají [lidský kontrakt](operace/bolus_calculator.md); 86 kontrol dokumentačního ověření vykonává služby, nikoli celé HTTP middleware.

[Celý serverový návrh k jídlu](../technika/bolus-navrh-jidla.md) má 98 izolovaných kontrol. Současný POST suggest může vrátit nové ID i při suggested_dose=null; uložená nula není důkaz vypočtené nulové potřeby. Výzva k sacharidům má jinou sadu polí než běžný návrh.

## Nedostupná předloha a nové pole odpovědi

Ve zdrojovém backendu 1.41.0 nedostupné kladné meal_id pokračuje jako návrh bez katalogové předlohy: meal_not_found=true a lokalizované varování, výpočtu i nabídce historie se předá 0. Vlastní nalezené jídlo a vstupní 0 mají false. Návrh může mít číslo nebo běžný stav bez čísla podle zbývajících vstupů. [Přesný kontrakt a rozdíl nula/null](../technika/bolus-router.md#nedostupna-predloha-jidla). Nasazení této verze zatím není doložené.
