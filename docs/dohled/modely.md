# Modely: stav registru a běhu

[Dohled](README.md) · [Přehled](prehled.md) · [Metriky nanečisto](metriky-modelu.md) · [Původ odpovědi](provenance.md)

**GUIDE-DOHLED-MODELY.** Položka **Modely** ukazuje, co dohled umí doložit o modelech A, B a C. Správce zde nic nenasazuje, nespouští trénink ani nemění dávku. Pro čtení je nutná administrátorská relace a dostupný interní backend.

## Postup a význam polí

1. Otevřete **Modely** a přečtěte stav zdroje nad kartami.
2. U každé karty zkontrolujte vývojovou bránu a verdikt. Prázdná hodnota není souhlas ani zamítnutí.
3. Samostatně zkontrolujte nasazení a **Schváleno sloužit** (`serving_approved`). Číslo brány samo nenahrazuje toto schválení.
4. Přečtěte identifikátor a stáří zdroje a výsledek ověření jeho otisku.
5. U Modelu A pokračujte k panelu běhu; pro počty a chyby otevřete **Přehled**.

| Pole | Význam a meze |
|---|---|
| Brána `gate` | Evidovaná etapa M0–M5. Karta není automatický proces, který by vyhodnotil splnění všech podmínek etapy. |
| Verdikt `verdict` | Doložený výsledek příslušné evidence. `null` se nezobrazuje jako GO. |
| Nasazení `deployment` | Provozní stav, například `active`, `dormant` nebo `not_serving`. Aktivní stínový běh stále nemusí sloužit uživateli. |
| `serving_approved` | Samostatný údaj o schválení použití. Není tlačítkem ani klinickým potvrzením. |
| `model_id`, `contract_version` | Identita artefaktu a verze datového rozhraní, pokud je backend skutečně doloží. Pomlčka znamená chybějící údaj. |
| Zdroj a `hash_verified` | Původ evidované karty a ověření předem povoleného artefaktu. Neověřuje kvalitu predikce. |

## Co jednotlivé karty čtou

**Model A** používá živý stav serverové služby a poslední uložené stínové záznamy. V této cestě je brána M4, verdikt chybí a `serving_approved` je výslovně `False`. Otisk zdroje je `null`, protože karta nevzniká z manifestu; samotná pomlčka otisku proto u A není poruchou ověření souboru.

**Model B** čte pouze předem povolený a otiskem ověřený manifest M1. Při úspěšném ověření ukazuje M1, `not_serving` a hodnotu schválení z manifestu; verdikt není instrumentovaný. Při chybě ověření se karta nepřepne na odhad podle názvu souboru, ale vrací neznámé či nedoložené údaje. Tato karta nemusí popisovat veškeré novější výzkumné materiály uložené jinde.

**Model C** vychází z vybraných manifestů M3, M3v2 a zmrazené vývojové evidence. Při platném hlavním artefaktu karta uvádí M3, NO-GO a `not_serving`. Příznak zmrazeného vývoje vyžaduje také ověření navazujících artefaktů a jejich údaje o nezměněném verdiktu. Chybějící hlavní artefakt znamená nedoloženou kartu, nikoliv nové vývojové rozhodnutí.

Výběr manifestů je pevně omezený serverovým seznamem. Přidání libovolného souboru do adresáře samo nezmění kartu. Podrobné výzkumné výsledky je nutné číst s vlastní verzí a protokolem; souhrnný registr není jejich plným popisem.

## Panel běhu Modelu A

Stav `dormant` nastává při vypnutém stínovém režimu nebo chybějícím inferenčním slotu. Zapnutý režim bez cílového MODEL_SHADOW_USER_ID dává (změna R3-5) stav `misconfigured`, který dohled řadí mezi kritické stavy. Přesné pořadí je vypnuto (dormant) → nenastavený účet (misconfigured) → rollback (rolled_back) → chybějící slot (dormant) → active. Vypnutí i nenastavení proto předcházejí rolled_back, samostatný příznak rollbacku však může zůstat engaged. Samotné číselné ID nepotvrzuje existenci účtu, čerstvá data nebo skutečný sběr. [Nastavení cíle](../instalace/konfigurace-backendu.md#cfg-be-model-shadow-user-id).

Panel ukazuje stav, schválení použití, rollback a čas posledního úspěchu. Backend v úspěšných datech přidává při nenastaveném UID reason=shadow_user_not_configured. Šablona dohledu (R9-1) pak v panelu nad řádky metrik ukáže poznámku: při `misconfigured` varování, že model je zapnutý, ale chybí MODEL_SHADOW_USER_ID a nic neběží; při vypnutém režimu (`dormant`) jen informaci, že model předpovědi není součástí instalace a nejde o poruchu. Dotazy na poslední pokus přesto proběhnou s NULL filtrem. Při chybě sondy je unknown a konfigurační reason nemusí být přítomen. Poslední úspěch se hledá podle záznamu se stavem `ok`, nikoliv podle kliknutí na Obnovit. Obnovená stránka tak může správně ukazovat starý čas úspěchu. Při chybě dotazu se nesmí chybějící čas vyložit jako právě spuštěný model.

Souhrnný stav zdroje může být **V pořádku**, i když jednotlivá karta A uvádí **unknown**. Backendový souhrn kontroluje nedoložené artefaktové zdroje, zatímco A zůstává runtime zdrojem i při chybě sondy. V takové situaci čtěte stav A jako nedostupný; zelený souhrn jej nepotvrzuje.

## Když údaje chybí

Při neznámé kartě nejprve ověřte dostupnost backendu a původ odpovědi, potom přítomnost a otisk očekávaných manifestů nebo nastavení stínového běhu. Opakované obnovení nemění stav modelu. Karty s runtime a artefaktovým původem mohou mít různé rozhodné časy. Návrat na Přehled je bezpečný; na této stránce neexistuje změna, kterou by bylo třeba ukládat nebo vracet.

**Kontrola:** původní šablona a 56 izolovaných serverových kontrol k 16. 10. 2026; čtyři připnuté manifesty mají shodné otisky. Skutečný runtime, nasazení a výsledky instance nebyly dotazovány. [Serverový výklad](../technika/dohled-server-modely.md) odděluje ověřené artefakty od syntetických provozních vstupů.

Původní šablona má také syntetické kontroly stavových větví. [Technický výklad Modelů](../technika/dohled-modely-a-puvod.md) rozlišuje pravdivost dat, stav zdroje a samostatné signály runtime/rollback; neověřuje nové skutečné nasazení.
