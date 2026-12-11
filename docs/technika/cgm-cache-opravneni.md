# CGM: oprávnění pro provozní tep a obnova cache

[Stav monitorování](stav-monitorovani-na-pozadi.md) · [Provozní časy](cgm-provozni-stav.md) · [Nerušit](alarm-dnd.md) · [10 karet implementace](../reference/mobile/cgm-cache-opravneni.md)

Provozní tep potřebuje rozlišovat, zda je oprávnění známě udělené, známě neudělené nebo se je nepodařilo zjistit. Background cesta čte uložený výsledek; platformní dotazy připravují UI cesty při startu a návratu aplikace. Nepřítomný údaj se nesmí vydávat za úspěch ani za doložené zamítnutí.

<a id="tri-stavy"></a>
## Tři stavy a dvě různé činnosti

**Pravidlo `CALC-CGM-PERMISSION-CACHE`** zachovává true/false/null. Ve společném reporterovém `_put` je true/false skutečný bool zápis, zatímco null znamená odstranění klíče. V uložené cache tedy neleží doslovný null, ale chybějící položka. Při pozdějším sestavování tepu ji příjemce může rozlišit od známého false.

| Cesta | Výsledek a hranice |
|---|---|
| Veřejné isNotificationPermissionGranted / isBatteryOptimizationIgnored | Čtení stavu bez request; nemají vlastní catch a chyba dotazu se předá volajícímu. |
| Veřejné requestNotificationPermission / requestBatteryOptimization | Aktivní žádost poskytovateli, návrat status.isGranted; bez vlastní cache nebo reportu. |
| `_probeRuntimePermissions` | Tři samostatné pokusy o čtení, každá chyba znamená null jen pro danou položku. Další dotazy pokračují. |
| `_probeHealthConnectPermissions` | Známé granted → true, denied/partial → false, unknown/chyba/timeout → null. |

Povolení notifikací, výjimka baterie a přesné budíky jsou tři různé dotazy. Samy neověří, zda je konkrétní kanál slyšitelný, zda přebíjí Nerušit nebo zda v budoucnu nezanikne proces. Stav skutečného hypo kanálu patří [samostatnému modelu Nerušit](alarm-dnd.md), časy cyklu a měření mají [vlastní evidenci](cgm-provozni-stav.md).

## Start a návrat do aplikace mají odlišné zápisy

Při startu initialize nejprve získá AlarmDndStatus z AlarmDndService.refresh a předá jej `_cachePermissionsForHeartbeat`. Ta změří tři runtime oprávnění a uloží je spolu s DND policy a skutečným activeOrUnknown. Nezamění uživatelovo přání wanted za potvrzeně aktivní bypass. Pokud platforma neodpověděla a uživatel jej chce, výsledek je neznámý; při výslovném nechtěném bypassu je false známo z přání i bez odpovědi platformy. Tato startovní cesta sama HC sondu nevolá.

Při návratu do popředí MainScaffold volá refreshPermissionCacheForHeartbeat bez čekání. Stejný helper čekaně používá řádek přesných budíků po svém request. Helper změří runtime trojici a potom HC, zavolá `cacheRuntimePermissions` a **ponechá DND policy/bypass beze změny**. Nepoužívá obecnou startovní cache s chybějícím DND, která by jej odstranila. Samostatné změny Nerušit dorovnává AlarmDndService.

```mermaid
flowchart TD
    A[Start nebo návrat UI] --> B[Tři nezávislé runtime dotazy]
    B --> C{Volající cesta}
    C -->|Start| D[Přidat předaný DND stav]
    C -->|Návrat| E[Zjistit HC s čekáním nejvýše 5 s]
    D --> F[Zapsat tři runtime a dva DND klíče]
    E --> G[Zapsat tři runtime a HC, zachovat DND]
    F --> H[Cache pro pozdější tep]
    G --> H
```

Tyto funkce samy nevolají reportIfDue ani nenastavují nový budík. Příští běžící cyklus a reporter teprve rozhodnou o odeslání. Z obnovy cache nelze slíbit doručení změny na server do přesného počtu minut. Helper také neprokazuje skutečný běh na UI isolatu vlastní kontrolou; doložená volání patří UI a platformní guard zajišťuje závislost HealthConnectService.

## Health Connect: omezení čekání není zrušení práce

Sonda použije registrovaný HealthConnectService z GetIt, jinak novou instanci. Identitní callback `healthConnectPermissionProbe.statusResolved` předá výsledek dál. Druhá událost `healthConnectPermissionProbe.timeoutUnknown` po původních pěti sekundách vrátí null. Později dokončený podkladový Future tím není zrušený. Skutečná HC služba může mít vlastní doplnění cache po odpovědi; tento její nativní průchod zde nebyl vykonaný.

Předaný HealthConnectPermissionStatus rozlišuje denied včetně částečného udělení od unknown. False zde neříká „není uděleno vůbec nic“, ale „známý stav neobsahuje všechna požadovaná oprávnění“. Příslušné skupiny jsou kroky, spánek, tep, klidový tep, SpO₂ a kalorie. Přístup ke konkrétním metrikám má navazující služba; tento bool není samotný sběr hodnot a HC zde není vstupem glykémie.

Runtime trojice nemá vlastní timeout každého platformního getteru. Pokud poskytovatel nezkončí, samotná samostatná try nezaručí časový strop celé obnovy. Ani pětisekundová mez HC proto není obecnou horní mezí doby všech permission metod. Helpery nemají zámek pro několik souběžných návratů aplikace.

## Částečné zápisy a stará cache

Oba skutečné reporterové cache helpery postupně mění jednotlivé klíče a až nakonec zapisují společný čas v epochových milisekundách. Jediný catch nevrátí dřívější změny. Příklad: notification se změní na false, mazání neznámé battery položky selže → další exact/HC hodnoty a čas mohou zůstat staré. To je zdokumentovaná mez ukládání; v izolované zkoušce ji vyvolal RAM poskytovatel, nikoli skutečná porucha telefonu.

Cache není současný přímý dotaz na systém. Stáří cache a skutečné změny oprávnění zůstávají samostatnou otázkou i při správném přenosu null. Tato vrstva neuděluje Health Connect oprávnění, sama neotevírá systémové nastavení, nezakládá DND kanál a nedokládá doručení alarmu.

## Ověření a vývoj tématu

Git doložil startovní cache v commitu 31. 8.; návratový helper v commitu 21. 9. a HC sondu v commitu 22. 9. Komentáře HC změnu přiřazují 21. 9.; odlišné datum vložení do commitu není další instalace. Popis zde odpovídá současným tělům a ponechává předešlé chování jen v pracovní časové ose.

59 nových izolovaných případů prošlo v prvním úplném běhu. Vykonalo se osm původních obalových/metodových těl včetně dvou vnořených callbacků, původní tři reporterové cache helpery a stavové modely DND/HC jako závislosti. Všechny dotazy a request používají RAM poskytovatele, bez systémového dialogu nebo změny skutečných oprávnění. Zkouška použila původní pětisekundový timeout beze zkrácení; podkladovou práci nativního HC tím netestovala. [Evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-cache-opravneni-20261023).

Vlastník: mobilní oprávnění a provozní tep. Zdrojový přezkum 23. 10. 2026; [platnost vydání](../zmeny/vydani.md). [Reference deseti definic](../reference/mobile/cgm-cache-opravneni.md).
