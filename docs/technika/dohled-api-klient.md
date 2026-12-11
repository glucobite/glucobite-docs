# Komunikace dohledového centra s backendem

[Technika](README.md) · [Příručka dohledu](../dohled/README.md) · [Interní API](../api/dohled.md) · [Reference všech symbolů](../reference/dohled/api-klient.md)

Vlastník: vývoj dohledu. Stav: celý API klient významově přečten a ověřen 189 izolovanými kontrolami; síťová a uživatelská integrace tím potvrzena není. Platnost podle [matice vydání](../zmeny/vydani.md). Nové rozhraní potravin je v dokumentovaném zdrojovém stavu dohledu; jeho přítomnost na skutečně nasazené instanci je samostatný údaj.

## Úloha a hranice

DashboardApiClient propojuje webový server dohledu s backendem. Prohlížeč navštíví stránku dohledu; její server si vyžádá zdroje, vyhodnotí jejich obálky a předá výsledky šabloně. Servisní klíč a přístupový token používá tato serverová vrstva. Klient sám nevede prohlížečovou relaci, neukládá odpovědi a nepřihlašuje se automaticky před každým čtením.

```mermaid
sequenceDiagram
    participant B as Prohlížeč správce
    participant W as Web dohledu
    participant C as API klient
    participant S as Backend
    B->>W: Chráněná stránka
    W->>W: Kontrola relace a případná obnova tokenu
    W->>C: Načtení zdrojů mimo hlavní smyčku
    C->>S: Požadavek s příslušnými hlavičkami
    S-->>C: HTTP status a data
    C->>C: JSON, obálka, stáří, vybrané obsahové kontroly
    C-->>W: Výsledek nebo unknown s důvodem
    W->>W: Kontrola autentizace zdrojů a pokus o audit
    W-->>B: HTML nebo návrat k přihlášení
```

Stejný klient používá také provozní hlídač. Jeho interval, přihlašování a odesílání upozornění jsou další vrstva; běh jednoho čtecího požadavku nedokládá běh hlídače. Web omezuje souběh načítání semaforem a synchronní klientské operace přesouvá do vláken. Tyto vlastnosti zajišťuje main, nikoli samotný klient.

## Přihlašovací údaje a požadavky

| Operace | Cesta | Přístupové údaje |
|---|---|---|
| Přihlášení | POST /api/v1/auth/login | E-mail a heslo v JSON; bez servisního klíče |
| Obnova | POST /api/v1/auth/refresh | Obnovovací cookie; bez beareru a servisního klíče |
| Metadata pozvánek | GET /api/v1/auth/study/invites | Bearer správce |
| Interní přehledy | /api/internal/admin-dashboard/v1 + suffix | Bearer správce a X-Dashboard-Service-Key |
| Audit | POST pod interním prefixem /audit-events | Stejné dvě hlavičky jako interní přehledy |

Přihlášení vyžaduje neprázdný textový přístupový token a přesné označení bearer. Obnovovací hodnotu vybírá z prvního názvu cookie obsahujícího slovo refresh. Kontrola není omezena na přesné jméno refresh_token. Samotný návrat BackendCredentials nepotvrzuje roli správce; tu musí potvrdit chráněné serverové rozhraní a navazující průchod aplikace.

Obnova vrací nový přístupový token. Klient nepřebírá případně změněnou obnovovací cookie z odpovědi a sám nemění relaci. Webová vrstva rozhoduje, zda token uložit nebo relaci zrušit. Podrobnosti používání jsou v [přihlášení a ovládání](../dohled/ovladani.md).

Parametr authenticated v pomocné JSON metodě má pouze dokumentační roli v místě volání. Jeho hodnota nepřidává autentizaci. Rozhodující jsou skutečně předané hlavičky. Klient také sám neověřuje podpis JWT, dostupnost servisního klíče nebo oprávnění uživatele; to jsou povinnosti dalších vrstev.

## Přenos, chyby a opakování

Výchozí timeout jednoho přenosu je 4 sekundy. Výchozí transport sestaví urllib Request, otevře odpověď a přečte celé tělo. V tomto modulu není vlastní horní limit velikosti odpovědi, opakování neúspěšného požadavku nebo odpovědní cache. Časový limit nelze zaměnit za úplný garantovaný čas složeného načtení celé stránky.

| Vstupní chyba | Kód klienta |
|---|---|
| HTTP 401 | unauthenticated |
| HTTP 403 | admin_required |
| HTTP 422 | contract_rejected |
| HTTP 429 | rate_limited |
| HTTP 503 | source_unavailable |
| Jiný chybový HTTP status | upstream_error |
| Přímý TimeoutError/socket.timeout | timeout |
| URLError nebo OSError | source_unavailable |
| Chybné UTF-8 nebo JSON | invalid_json |
| JSON s kořenem jiným než objekt | invalid_json_shape |

Transport při HTTP chybě nezahrnuje tělo odpovědi ani její hlavičky do ApiError. Krátký kód omezuje přenos serverových detailů do uživatelského zobrazení. ApiError však sama libovolný dodaný text nečistí; bezpečnost závisí na jejích volajících místech.

Metoda get zachytí ApiError vzniklou při přenosu a validaci a sestaví unknown s data=null. Nepřevádí ji na prázdný úspěšný seznam. Jiné výjimky se obecně nezachytávají. Login a refresh předávají ApiError volajícímu. Audit ji převádí na False. Není proto správné přisuzovat všem metodám stejné chování při chybě.

## Okna historie

Aktuální shadow přehledy přijímají v klientu 24h, 7d a 30d. Historické cesty a errors/top přijímají 7d, 30d, 60d a 90d. Modelové historie přidávají bucket=day. Pro tyto cesty musí volající zadat window; klient automaticky nepoužije serverový výchozí parametr. Jiné cesty parametr window odmítnou.

Neplatné okno vyvolá invalid_window ještě před blokem převodu na unknown a bez síťového požadavku. Jde tedy o chybu volání, která může propagovat ven. Webové přepínače vystavují užší uživatelský výběr; dostupnost 60d v klientu neznamená další tlačítko v rozhraní.

## Společná obálka a stáří

Klient vyžaduje schema_version=admin-dashboard-api-v1, známý state a freshness, textová generated_at/as_of/source_kind a data jako objekt nebo null. Chybějící data připouští. Neznámá nadbytečná pole neodstraňuje. generated_at musí být text, ale není zde parsován jako datum; source_kind nemá vlastní uzavřený výčet.

Obálka je stará, pokud to již říká state nebo freshness, anebo pokud UTC nyní minus as_of přesahuje nastavený práh, výchozích 900 sekund. Přesně 900 sekund ještě nestačí. Neplatný nebo časovým pásmem neurčený as_of vede ke stale; čas v budoucnosti tímto pravidlem odmítnut není.

Při zastarání se state přepíše na stale a freshness na stale. Výjimkou je suppressed, který si zachová svůj stav. Přepis se týká i původního unknown, pokud nese starý nebo neplatný čas. Data se při něm neodstraňují. Vzniká mělká kopie obálky; vnořený datový objekt zůstává stejný.

Unknown vytvořený při chybě má aktuální čas klienta a data=null. Tento čerstvý čas znamená vznik chybové informace, nikoli nově zjištěný stav sledovaného systému. Podobně 15minutový limit obálky není totožný s limitem stáří CGM nebo hlášení telefonu uvnitř dat.

## Obsahové kontroly a jejich skutečné meze

| Řez | Kdy klient kontroluje obsah | Co kontrola pokrývá |
|---|---|---|
| Šest vybraných agregátů | Po společné obálce bez ohledu na výsledný stav | Zakázané identifikační klíče, e-mailový tvar řetězcových hodnot, hloubku |
| Pacienti | Jen ok, degraded, not_instrumented | Vrchní a řádkové klíče, smlouvu, počet, štítek, stav, důvody a nepřítomnost float |
| Studijní souhrn | Jen ok | Strukturu účtů a řady, počty a jejich vybrané vztahy |
| Nenalezené potraviny | ok a stale s nenulovými daty | Seznamy a vybraná pole řádků, potom agregátní filtr |
| Pozvánky | Vlastní cesta vždy při načtení seznamu | Povolená metadata, datum s pásmem, nepřítomnost kódu a hashe |

Agregátní filtr se automaticky uplatní pro overview, accounts-consents, system/ingest-health, model-a/shadow-aggregate, history/accounts a history/model-a-shadow-aggregate. Porovnání používá přesnou cestu před doplněním řízeného okna. Libovolně ručně přidaný query řetězec by tuto shodu změnil; specializovaná metoda potravin proto filtr volá sama.

Filtr prochází hodnoty objektů a seznamů do hloubky 8. Odmítá například user_id, email, label nebo pseudonym po normalizaci názvu klíče a hodnoty připomínající e-mail. E-mailový vzor však nezkouší na názvech klíčů a nerozpoznává všechny formy osobních údajů. Nelze z něj odvodit obecnou anonymitu výstupu ani právní závěr o anonymizaci.

U pacientů klient přijímá nejvýše 50 řádků se štítkem P-xxxxxx. Zákaz typu float se vztahuje na všechny procházené hodnoty, ale celé číslo ani text neposuzuje podle významu. Vnořené bloky nemají úplné pole po poli validované schéma. Zdravotní význam celého čísla či identifikátor v libovolném jiném textu tak sám neodhalí.

**Zastaralá pacientská odpověď tuto obsahovou kontrolu přeskočí.** Stačí, aby společný krok změnil původní ok na stale. Syntetická odpověď s neplatným štítkem a desetinnou hodnotou pak zůstala ve výsledku. Šablona Pacienti podle zdrojového průchodu zastavuje tabulku při unknown, nikoli obecně při stale. Jde o doloženou mezeru poslední klientské kontroly, nikoli o zjištění skutečného úniku dat na provozované instanci. Současný serverový kontrakt a jeho ochrany je nutné posuzovat samostatně.

Studijní souhrn kontroluje součet active+inactive=total, meze optional active_last_7d, nejvýše 200 bodů, pořadí datumů a kumulací a shodu poslední kumulace s total. Nekontroluje, zda denní počet odpovídá rozdílu kumulativních počtů. Při jiném stavu než ok, včetně stale, tento validátor obsah neprověřuje.

Potraviny mají výchozí top=20 a povolený rozsah 1–100. Samotné seznamy mohou mít do 100 položek i při menším požadovaném top. Počet a off_neodpovedel musí být nezáporná celá čísla bez bool. Kontrola neověřuje úplně metadata, volitelné pocet_off_odpovedel ani vztahy mezi počty. Datum musí odpovídat tvaru YYYY-MM-DD, ale neověřuje se skutečný kalendářní den ani pořadí prvního a posledního dne. EAN musí odpovídat regexu číslic v délce 8–14; klient sám nepočítá kontrolní číslici. To se nesmí zaměnit za normalizaci a validaci prováděnou při sběru metrik na backendu.

Regexy EAN, data a pacientského štítku používají koncovou kotvu $, která v tomto použití připouští i závěrečný znak nového řádku. Odpovědi se po kontrole neořezávají. Tato mez je doložena syntetickými vstupy.

## Pozvánky a audit

Seznam pozvánek má nejvýše 500 položek. Kód a jeho hash se odmítají, interní id se z normalizovaného výstupu odstraní. Poznámka je omezená délkou 120 znaků, ale neprochází agregátním e-mailovým filtrem. Pro datum se naopak vyžaduje parsovatelný čas včetně pásma. Použitá pozvánka zůstává used i po expiraci; nepoužitá s expirací rovnou nyní je expired. Počty se počítají z přijatého seznamu, nikoli samostatným dotazem.

Audit je samostatný POST. Klient uznává úspěch jen při 204, ne při libovolném 2xx. Neplatnou akci nebo sekci odmítá ještě před požadavkem. Obsahuje study a foods, ale ne errors. Úplné porovnání se serverovým seznamem je v [interním API](../api/dohled.md). Zobrazení stránky může pokračovat i po neúspěšném auditu; existence stránky nedokládá úspěšný auditní zápis.

## Důkaz a navazující ověření

Kontroly načetly celý původní modul beze změny jeho těla. Pouze čas a transport byly explicitně syntetické; každé volání urllib.urlopen bylo nahrazeno. Byly ověřeny hlavičky a cesty, přihlašovací kontrakty, chyby přenosu, okna, hrany stáří a obsahové filtry včetně popsaných přijatých neplatných vstupů.

Neproběhlo přihlášení ke skutečnému účtu, HTTP spojení, zápis auditu, čtení pacientských dat ani zobrazení stránky v provozní instanci. Nevzniká důkaz TLS, pravidel přesměrování, celého životního cyklu relace nebo generování odpovědí backendem. Podrobné vstupy, výsledky, otisky a časová osa jsou v oddělené pracovní evidenci; veřejná reference je propojena s jednotlivými funkcemi.
