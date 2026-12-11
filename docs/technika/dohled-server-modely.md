# Jak backend dokládá stav modelů A, B a C

[Technika](README.md) · [Reference osmi funkcí](../reference/dohled/server-modely.md) · [Návod Modely](../dohled/modely.md) · [Vykreslení Modelů a Provenance](dohled-modely-a-puvod.md)

Modelové karty spojují dva druhy důkazu: provozní stav A a pevně vybrané výzkumné artefakty B/C. Samotná barva souhrnu nevyjadřuje schválení modelu k používání. Vlastník kapitoly je vývoj backendu a modelové evidence; [vydání](../zmeny/vydani.md) rozlišuje aktuální kód, sestavení a nasazení.

## Provozní stav Modelu A

Služba čte zapnutí shadow režimu, cílové UID z MODEL_SHADOW_USER_ID, přítomnost inferenčního slotu v paměti a příznak rollbacku. Podmínky mají pevné pořadí:

| Podmínka | runtime_state |
|---|---|
| Shadow vypnutý | dormant |
| Zapnutý a UID je None | dormant |
| Zapnutý, UID není None a rollback aktivní | rolled_back |
| Zapnutý, UID není None, bez rollbacku, slot není načten | dormant |
| Zapnutý, UID není None, bez rollbacku, slot je přítomen | active |

Přítomnost slotu se testuje jen jako hodnota odlišná od `None`; tento endpoint neprovádí zkušební inferenci. Rollback je navíc přenesen samostatně jako engaged/clear. Vypnutý režim tedy může mít dormant a současně engaged rollback, protože obě pole mají vlastní význam.

Následují dva dotazy na UID ze shadow_user_id(), také při None s NULL filtrem; model deklaruje user_id nonnullable, skutečná DB se zde neověřovala: poslední pokus podle decision_at a poslední čas pokusu se stavem `ok`. Dotazy proběhnou i při vypnutém shadow režimu. `model_id` a `contract_version` pocházejí z posledního uloženého pokusu, nikoli přímou kontrolou identity slotu v paměti. Chybějící historie sama při nastaveném UID nezmění aktivní slot na dormant. V úspěšných datech je reason=shadow_user_not_configured vždy při UID None, nezávisle na enabled; chybová větev unknown toto nové pole nepřidává. Šablona Modely reason přímo nevykresluje.

Úspěšně zjištěný dormant nebo rolled_back má stále obálku `state=ok`: sonda získala známý stav. Chyba konfigurace, importu nebo SQL vytváří `unknown` s nedostupnými poli. `serving_approved` zůstává vždy `False`, také při chybě. Z těchto polí nelze odvodit konečný M4 verdikt nebo schválení klinického použití.

## Jak se ověřují artefakty

Serverový seznam povoluje přesné názvy čtyř manifestů, jejich SHA-256, očekávané verze a výstupní pole. Žádná cesta z požadavku ani hledání libovolně podobných souborů zde není. Kandidáti se zkoušejí v pořadí: nastavený adresář, adresář docs odvozený z umístění služby, relativní docs, kontejnerový /app/docs.

První existující soubor zastíní další kandidáty. Když má nesprávný otisk, kontrola se zastaví a nezkouší „lepší“ kopii dál. To je důležité při aktualizaci: soubor se správným názvem ve vyšším kandidátu může způsobit nedostupnou kartu, i když správná kopie leží jinde.

Nejdříve se porovnají přesné bajty souboru přes SHA-256. Potom se dekóduje UTF-8 a JSON a ověří manifest_version, pokud je pro položku požadována. Nakonec se vrátí pouze povolená pole; chybějící hodnota se stane `None`. Nepoužívá se náhradní Markdown text.

Jde o kontrolu připnutého obsahu, nikoli úplnou validaci všech typů nebo kryptografický podpis vydavatele. Neznámý klíč allowlistu či JSON jiného vrcholového typu mohou vyvolat výjimku, kterou zachytí sestavení celého seznamu karet. Tyto patologické větve byly zkoušeny s novými syntetickými soubory a dočasným seznamem v paměti dokumentačního testu, bez změny aplikace.

## Co přesně karty tvrdí

**A** má bránu M4, chybějící verdikt a serving False. Převzatý runtime stav může být active, dormant, rolled_back nebo unknown. Původ zůstává `runtime` i při unknown. Otisk je `None`, protože se tato karta neopírá o manifest.

**B** při ověřeném hlavním manifestu ukazuje M1, `not_serving` a serving údaj z artefaktu. Verdikt zůstává nedostupný s `verdict_state=not_instrumented`. Novější výzkumné soubory nejsou automaticky součástí této karty. Při chybě hlavního artefaktu jsou údaje nedoložené a původ `not_instrumented`.

**C** při ověřeném hlavním M3 manifestu ukazuje M3, NO-GO a `not_serving`. Pro `development_hypothesis_frozen=True` musí navíc projít oba vedlejší artefakty a v obou být přesně boolean `m3_verdict_changed=False`. Nula tuto podmínku nesplní. Původ `mixed` závisí na ověření M3-v2; sám o sobě nepotvrzuje také přítomnost frozen hypotézy. Chybějící frozen záznam proto může ponechat mixed a NO-GO, ale hypotéza nebude doložena jako zmrazená.

Při tomto přezkumu všechny čtyři aktuální soubory odpovídaly připnutým otiskům. B a hlavní C nesou datum běhu 20. července 2026, C-v2 a frozen hypotéza datum 21. července. Všechny mají serving False; hlavní C výslovně uvádí clinical_evidence=False. Čas sestavení dnešní odpovědi nemění stáří těchto dokladů. Toto je obsah vybraných karet, nikoli nový úplný verdikt nad všemi pozdějšími výzkumnými větvemi.

## Meze souhrnného stavu Models

Seznam vzniká v pořadí A, B, C. Výjimka při sestavování jedné karty ruší celý payload na `unknown` a `data=None`. Pokud karty vzniknou, služba zjišťuje pouze to, zda některá má `source.kind=not_instrumented`; v tom případě je souhrn `degraded`, jinak `ok`.

To znamená, že **souhrn může být ok i s runtime stavem A unknown**, protože A zůstává zdrojem runtime. Syntetická chyba jeho SQL spolu se skutečnými platnými B/C manifesty tuto větev prokázala. Vždy proto čtěte také jednotlivou kartu a panel běhu. Zelený zdroj s NO-GO zase není rozpor: známý negativní výzkumný závěr je platně doložený údaj.

Obálka úspěšného seznamu má mixed/fresh a aktuální čas sestavení. Jednotlivé zdroje mají vlastní data. Žádná z těchto funkcí nenasazuje model, nenahrazuje schválení, nezmění rollback ani nevypočítá dávku inzulinu.

## Rozsah ověření

Osm funkcí má významové karty a 56 provedených kontrol. Původní SHA ověřovač přečetl pouze čtyři vyjmenované výzkumné manifesty. Modelová konfigurace, slot, SQL výsledky a chybové stavy byly syntetické; skutečný provoz ani data pacientů se nedotazovaly. Ověření přesné projekce a otisků nepředstavuje validaci predikcí, klinickou revizi nebo důkaz právě běžícího modelu na serveru.
