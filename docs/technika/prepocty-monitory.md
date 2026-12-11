# Pravidelné přepočty, sledování rizika a výsledků jídel

[Technická příručka](README.md) · [Start serveru](start-serveru.md) · [Zdraví serveru](../provoz/zdravi-serveru.md) · [Reference](../reference/backend/prepocty-monitory.md) · [Protokol jídla](protokol-jidla.md)

Tyto tři serverové úlohy udržují odvozené výsledky nebo zaznamenávají vypočtené riziko. Mají podobnou smyčku, ale různé jednotky výsledku a různé zacházení s chybou jednoho účtu. Z jejich společného označení „úspěch“ nelze odvodit stejnou záruku.

Vlastník: serverová analytika a provoz. Stav: deset funkcí či tříd tří modulů přezkoumáno, 69 izolovaných kontrol původních těl. Vstupy rizika a výstupy přepočtových služeb byly syntetické náhrady. Sada ověřuje plánování a chyby, nikoli nově výpočty ISF, IOB nebo klinickou vhodnost skóre. Verzi určuje [snímek dokumentace](../zmeny/vydani.md).

## Přehled a význam počtů

| Úloha | Čekání po dokončení | Co vrací dávka | Co se stane při chybě účtu |
|---|---:|---|---|
| Recalc | 12 hodin | Počet vyřízených uživatelských obálek, pokud žádná neselhala. | Ostatní účty pokračují, na konci celé dávky se vyvolá RecalcTickError. |
| Risk | 5 minut | Počet vybraných aktivních účtů. | Chyba se loguje, dávka stále může úspěšně vrátit kladný počet. |
| Outcome jídel | 1 hodina | Součet počtů vyhodnocených protokolů. | Chyba služby se změní na nulu, bez výsledné chyby celé dávky. |

Každá dávka vybírá `User.is_active=True`. Počet aktivních osob se tedy nesmí porovnávat přímo s počtem protokolů. První tick nastane bez úvodního čekání; další až po práci a intervalu. Není to pevný kalendářní příslib „přesně dvakrát denně“.

Kostru tvoří tick, pokus o scheduler zámek, případná dávka a záznam success/error. Obsazený zámek se zapisuje jako success s nulou. Úlohy mají přerušitelné čekání a spolupracují s [ukončením serveru](start-serveru.md). Běžná chyba tiku se opakuje až po příslušném intervalu; zrušení úlohy se jako běžná Exception nepohlcuje. Skutečné PostgreSQL zámky touto sadou spuštěny nebyly.

## Recalc: tři nezávislé kroky jednoho účtu

1. Historická analýza jídel volá `meal_auc_service.run_full_historical`. Má vlastní session a per-user zámek druhu meal recalc; služba vrací počty AUC a vynechaných bolusů.
2. Odhady citlivosti z korekcí volají `isf_service.calculate_isf_from_corrections` v jiné session a pod jiným per-user zámkem.
3. `reconcile_iob_recent` předá přepočet posledního 24hodinového okna IOB do stejné koordinace, kterou používají další změny dávek. Podrobnosti předání, souběhu a návratových stavů vysvětluje [reference invalidace](../reference/backend/invalidace.md).

Každý krok má svůj try blok. Chyba prvního proto nezabrání druhému ani třetímu. Nejde o jednu atomickou transakci: provedený dřívější krok se při pozdější chybě společně nevrací. Samotný monitor nepřidává commit přes celou skupinu; ukládání zajišťují volané služby.

`_recalc_user` vrací počet selhaných částí. U IOB počítá jako chybu pouze přesný status `error` nebo vyvolanou výjimku. Odpověď `queued` znamená předání další práci, ale tato obálka ji sama neoznačí jako chybu. Obsazený per-user zámek jídel či ISF také není chyba.

Proto **aktualizace `_last_run` neprokazuje právě dokončený přepočet všech tří tabulkových oblastí**. Když jsou oba per-user zámky obsazené a IOB je pouze queued, obálka přesto vrátí nulu chyb a aktualizuje čas. Syntetická kontrola provedla přesně tuto kombinaci. Ke kontrole aktuálnosti je nutný konkrétní výsledek příslušné služby a fronty.

Dávka se pokusí o všechny vybrané osoby. Za účet se třemi selhanými částmi přičte jednu neúspěšnou osobu, nikoli tři. Pokud se vyskytl alespoň jeden takový účet nebo uniklá chyba jeho obálky, po souhrnném logu vyvolá `RecalcTickError`. Scheduler následně zapisuje error; úspěšné přepočty ostatních účtů tím nejsou odvolány.

## Risk: provozní záznam skóre

Monitor při uplynulém cooldownu volá `routers.statistics.calculate_risk_score`. Pro skóre pod 70 skončí bez varovného logu. Při skóre 70 nebo vyšším vytvoří `risk.alert` se skóre a přispívajícími faktory a zapamatuje čas. Hranice 70 je implementované pravidlo této obálky, nikoli kalibrovaná pravděpodobnost nebo obecné léčebné doporučení.

Po varovném logu po dobu kratší než 30 minut vůbec znovu nevolá výpočet. Přesně po 30 minutách již smí. Nízké skóre se do cooldownu nezapisuje. Paměť je místní procesu; restart ji vynuluje a více procesů nemá jeden sdílený třicetiminutový seznam. Scheduler zámek koordinuje současný tick, ne trvalou historii varování.

Tělo monitoru **neposílá pacientovi push zprávu**, nezapisuje tento výsledek do notification_log a nevolá doručovací službu. Pacientské místní notifikace mají vlastní [mobilní alarmovou cestu](../medicina/alarmy.md). Log ani běžící server nenahrazuje její oprávnění a běh telefonu.

Aktuální `risk.alert` je warning s poli user_id, score a factors. Nemá chybový marker vyžadovaný [procesorem serverové telemetrie](telemetrie-server.md), takže samotné toto volání není důkazem záznamu v app_error_log nebo poplachu dohledu. Chyby výpočtu mají jiná logová volání a jinou cestu.

Uživatelská chyba se zachytí v dávce. Dávka i po třech neúspěšných výpočtech může vrátit tři vybrané osoby a scheduler zaznamená úspěšný průchod. `processed_count` zde nelze číst jako počet úspěšně vytvořených skóre nebo počet doručených varování. Tento monitor se také nesmí zaměňovat s offline výzkumným modelem C jen kvůli společnému slovu „riziko“.

## Outcome: čekající protokoly jídel

Úloha předává práci `meal_protocol_service.evaluate_pending_outcomes`. Výběr způsobilých jídel, časová okna, filtrace CGM, výpočet a ukládání výsledků jsou odpovědností této služby; popisuje je [protokol jídla](protokol-jidla.md) a [hodnocení](../medicina/hodnoceni-jidla.md). Samotný monitor nerozhoduje podle jedné právě naměřené glykémie.

Normální návrat, také s počtem nula, aktualizuje `_last_run`. Výjimku služby v již otevřené session zachytí, zapíše a vrátí nulu bez aktualizace tohoto času. Import či chyba při vstupu do session mohou uniknout; vyšší dávka je zachytí a pokračuje dalším účtem.

Dávka sčítá počty vyhodnocených protokolů. Například tři aktivní účty po dvou výsledcích vrátí šest. Pokud každému selže služba, vrátí nulu a nemusí vyvolat chybu scheduleru. Nulový součet tedy sám nerozliší, zda nebylo co vyhodnocovat, zda algoritmus nic způsobilého nenašel, nebo zda byly potlačeny chyby.

## Jak výsledek posuzovat

```mermaid
flowchart TD
    A[Aktivní účty] --> B[Pokus jednoho účtu]
    B --> C{Která úloha?}
    C --> R[Recalc: počet selhaných částí]
    C --> H[Risk: chyba zapsána, počet účtů zůstává]
    C --> O[Outcome: chyba služby vrátí nulu]
    R --> D[Po všech účtech případná RecalcTickError]
    H --> E[Možný success s kladným processed]
    O --> F[Možný success0]
```

Provozní kontrola musí spojit [registr úloh](../provoz/zdravi-serveru.md), konkrétní chybové události a stáří odvozených dat. Nevyvozujte společnou transakci, kompletní odborné vyhodnocení ani doručení upozornění jen z posledního ticku. Všechna uvedená časová razítka `_last_run` a cooldown jsou paměť procesu, nikoli trvalý audit výsledků.

Denní i historická služba mají nyní vlastní [výklad ukládání odezev](odezvy-jidel-a-prepocty.md) a83 izolovaných kontrol. To rozšiřuje důkaz vnitřní služby; původních 69 kontrol monitorů nad náhradami tím není zpětně změněno na test celého řetězce.
