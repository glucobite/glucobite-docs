# Obrazovky modelů a původu odpovědi

[Technická příručka](README.md) · [Návod Modely](../dohled/modely.md) · [Návod Provenance](../dohled/provenance.md) · [Webová vrstva](dohled-web.md)

Modely a Provenance jsou čtecí stránky. První odděluje registr modelů a běh Modelu A; druhá ukazuje metadata jediného přehledového zdroje. Nejde o nástroje pro nasazení modelu ani obecný audit každého záznamu. [Vydání](../zmeny/vydani.md) rozlišuje současný zdroj od skutečně doloženého nasazení.

## Modely: dva nezávislé zdroje

GET /models předá šabloně models z interního /models a model_a z /model-a/status. Oba zdroje mají vlastní stavový řádek s časem. Registr iteruje všechny dodané modely; klíč model_key má přednost před key. Karty vypisují bránu, verdikt, nasazení, schválení použití, identifikátor, contract_version a výsledek ověření otisku. Šablona nevypočítává vývojový verdikt ani klinickou vhodnost.

Výsledek serving_approved=False se vypíše jako False. U textových polí se falsy hodnoty nahrazují pomlčkou. U Modelu A s chybějícím výsledkem otisku se vysvětlí, že zdrojem je živý runtime; nejde automaticky o selhání kontroly souboru. Ostatní případy mají obecnou nápovědu ověření SHA. Konkrétní původ karty určuje backend a podrobně jej popisuje [uživatelský návod](../dohled/modely.md).

Brána vykreslení je pravdivost data, nikoli povinné state=ok. Zastaralá data se mohou zobrazit současně se stavovým upozorněním. Syntetická rozporná obálka suppressed s vyplněnými daty dokonce vykreslila upozornění i karty; tato kontrola ukazuje hranici šablony a nepotvrzuje, že takovou obálku současný klient běžně vytvoří. Explicitní data=None vyvolá prázdný panel, prázdný dict může zůstat bez něj i bez karet.

## Runtime, rollback a poslední úspěch

Panel běhu vzniká při pravdivých runtime datech. Do browserového pruhu vloží dva explicitní signály: runtime_state s náhradou unknown a rollback_state, kde clear převádí na ok. Rolled_back patří mezi kritické stavy veřejné policy. Signály pouze mění zobrazení otevřené stránky; [serverový hlídač](dohled-hlidac.md) má vlastní cyklus a doručování.

Čtyři řádky uvádějí běhový stav, schválení, rollback a last_success_at. Čas posledního úspěchu se nezmění na čas obnovení stránky. Chybějící hodnota runtime může současně vyvolat signál unknown, i když samostatný odznak metriky není vykreslen stejnou větví. Sledujte panel zdroje, text i horní souhrn společně.

V této šabloně není editor schválení, přepínač stínového režimu, tlačítko rollbacku ani spuštění tréninku. Společné Odhlásit je jediný formulář; ostatní prvky slouží ke čtení a vysvětlení.

## Provenance: metadata i při neúspěchu

GET /provenance načítá overview a šablona vždy vypíše šest položek: schema_version,source_kind,generated_at,as_of,freshness a fetched_at. Vnitřní data přehledu se zde nevypisují. Source_state navíc ukáže stav a případný error_code.

Žádná podmínka neschovává tyto řádky při unknown nebo data=None. To je vhodné pro diagnostiku, ale aktuální datum nesmí být zaměněno za úspěch: klientská náhradní chybová obálka může mít nové časové značky. Fetched_at navíc označuje sestavení odpovědi dohledu. Poslední úspěch uvnitř jiné komponenty může být podstatně starší.

Seznam runtime → kód → ověřený artefakt → datovaný dokument je vysvětlující text. Šablona sama tyto zdroje neporovnává, nevybírá poslední platné rozhodnutí a neaudituje všechny plochy. Podobně její věta o fail-closed není důkazem úplné kontroly každé hodnoty; přesný kontrakt a meze popisuje [API klient](dohled-api-klient.md).

## Ověření a detail

Původní Modely, Provenance a Studie dohromady prošly 95 kontrolami Jinja se syntetickými obálkami. Kontroly zahrnují oddělené zdroje, false/None/prázdno, escapování, rollback signály a metadata při chybě. Nejde o nové zjištění skutečného běhu modelu, dostupnosti souborů nebo produkčního přihlášení.

Každou podmínku lze dohledat v [šesti jednotkách Modelů](../reference/dohled/models-stranka.md) a [čtyřech jednotkách Provenance](../reference/dohled/provenance-stranka.md). Společné formátování má [vlastní referenci](../reference/dohled/spolecne-sablony.md).
