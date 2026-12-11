# Oura: připojení, rozhraní a mobilní cache

[Návod](../uzivatel/oura.md) · [Pravidelný sběr a návrat do aplikace](oura-synchronizace.md) · [API](../api/operace/oura.md) · [Mobilní reference](../reference/mobile/oura-klient.md) · [Serverová reference](../reference/backend/oura-router.md) · [Význam hodnot](../medicina/oura-hodnoty-a-stari.md)

Integrace má tři oddělené části. Prohlížeč zprostředkuje povolení přístupu k účtu Oura. Backend uchová připojení, stahuje a vyhodnocuje data. Mobil volá vlastní backend a zobrazuje jeho výsledky. `OuraApiClient` nepřistupuje přímo do cloudu Oura a neukládá jeho přístupové tokeny.

[Konkrétní mobilní karta](oura-pripojeni-v-mobilu.md) navíc rozlišuje životnost po rozbalení, spuštění adresy versus potvrzení OAuth, měkké časové okno, neznámý stav a odlišné busy flagy akcí. [Úplná reference jejího vlastního zdroje](../reference/mobile/oura-pripojovaci-dlazdice.md) doplňuje zdejší klientské/serverové karty a nepřičítá znovu jejich historické běhy.

Kapitola zachovává historický snímek 50 definic `oura_api_client.dart` a tehdejších 16 definic routeru `oura.py` z [22. října](../zmeny/vydani.md); současný staticky revidovaný router má 21 definic. Vlastník: integrace Oura. Průchod fyzickým prstenem, autorizace skutečného účtu a zobrazení na telefonu nebyly v tomto běhu provedeny.

## Připojení účtu

```mermaid
sequenceDiagram
    participant M as Mobil
    participant B as Backend GlucoBite
    participant S as Úložiště OAuth state
    participant P as Prohlížeč a Oura
    M->>B: POST login-url s identitou účtu
    B->>S: Vydat jednorázový state pro účet a provider oura
    S-->>B: State s TTL 10 minut
    B-->>M: authorize_url
    M->>P: Otevřít adresu a dokončit autorizaci
    P->>B: GET callback s code a state
    B->>S: Spotřebovat state a získat účet
    alt State není platný
        B-->>P: HTML 400, začít připojení znovu
    else Platný state
        B->>B: exchange_code pro určený účet
        B-->>P: HTML 200 nebo pevná chyba HTML 400
    end
    M->>B: GET status
    B-->>M: Konfigurace, oprávnění a potřeba reconnectu
```

`POST /login-url` je mobilní cesta: autentizovaným požadavkem získá adresu, kterou už externí prohlížeč může otevřít bez bearer hlavičky GlucoBite. Starší `getLoginUrl(baseUrl)` pouze spojí texty do `/login`; nic nenačítá a přihlašovací údaj do prohlížeče nepřenese. Koncové lomítko ani platnost adresy nekontroluje.

State je jediný nosič identity v callbacku. Callback nepotřebuje aktuální přihlášení v prohlížeči a nemůže si vybrat účet jiným parametrem. Primární vydání a atomické spotřebování deleguje na `oauth_state_service`. Při libovolné chybě DB vydání se po pokusu o rollback vytvoří podepsaný fallback `s1.userId.exp.nonce.hmac`. Spotřeba zkouší nejprve DB state, pak ověří podpis; platný podpis označí v paměti procesu ještě před pokusem zapsat jeho hash do sdílené tabulky. `IntegrityError` zápis odmítne, jiná DB chyba je fail-open pouze s procesovou ochranou.

DB state s `expires_at <= now` se po smazání odmítne. Podepsaný fallback přijme `exp == int(now)`, odmítne `exp < int(now)` i `exp > int(now) + 660`; změna JWT secretu podpis zneplatní. Podpis může být ověřen po restartu nebo jiným workerem se stejným secretem, ale globální jednorázovost závisí na úspěšném DB markeru. Při jiné DB chybě zůstává jen procesová ochrana a po restartu či mezi workery ji nelze slíbit. Spotřebovaný state se po neúspěšné výměně kódu nevrací; nový pokus musí začít v mobilu.

Návratová HTML stránka má pevné nadpisy **Oura připojena** nebo **Připojení se nezdařilo**. Sama neotevře mobil a neprovede stažení. Dvě chyby callbacku už používají vykání; pomocná věta ve spodní části šablony ještě obsahuje starší formulaci bez diakritiky. Pomocný generátor vloží message bez escapování, ale současné callbacky mu předávají pevné vnitřní zprávy. Není určen k vykreslení libovolného uživatelského textu.

## Oprávnění a diagnostický stav

Všechny operace kromě callbacku vyžadují účet. Deklarovanou bránu `THIRD_PARTY_INTEGRATIONS` mají `login-url`, `sync`, `sync-if-stale` a `sync/full`. Čtecí operace, odpojení a starší GET `login` ji v routeru nemají. Skutečné vynucení řídí centrální `CONSENT_ENFORCED`; jeho výchozí hodnota ve zdroji není důkazem konfigurace běžící instance. Viz [souhlasové brány](souhlasove-brany.md).

`GET /status` vrátí bez tokenového řádku jen `connected=false`. S řádkem vrátí `connected=true`, časy expirace a změny, scopes, jejich seznam, oprávnění SpO₂ a potřebu nového připojení. Access ani refresh token nevrací. Connected je přítomnost konfigurace; nezaručuje čerstvá měření nebo úspěch dalšího stažení.

Mobil má kompatibilní pravidla, která je nutné číst přesně:

| Pole | Přednost a neznámá hodnota |
|---|---|
| `grantedScopes` | Výslovný seznam z odpovědi má přednost i při prázdném seznamu. Bez něj se rozpadne starší `scopes` podle mezer a čárek. |
| `spo2Authorized` | Výslovný bool má přednost. Jinak se v neprázdném seznamu hledá podřetězec `spo2` bez ohledu na velikost písmen; prázdný seznam vrací null. |
| `needsReconnect` | Výslovný bool má přednost. Jinak přesný `connection_state=needs_reconnect` znamená true, nepřítomný stav null a každý jiný nenull údaj false. Neznámé nové označení se tedy samo nezachová jako neznámo. |
| `scopesKnown` | Pouze neprázdnost seznamu, nikoli validita jeho položek nebo úplnost oprávnění. |

Parsování používá striktní typy: textový bool nebo desetinný počet místo int nejsou automaticky přijaty. Závada formátu není nulový výsledek. Seznam scopes převádí položky na text, takže nevalidní položka může projít jako text; server a mobil navíc nerozdělují kompatibilní scopes zcela stejně.

## Čtení pro Přehled a cache

`getLatest`, `getSickDayCheck` a `getMorningStrain` používají globální klíče `oura:latest`, `oura:sick-day-check` a `oura:morning-strain`. `AsyncTtlCache` sdílí běžící Future i hotový výsledek v platném záznamu po dobu 90 sekund od zahájení načtení. Po uplynutí TTL může další volání začít nový požadavek i tehdy, když starý ještě běží. Jde o úsporu opakovaných GET, nikoli limit stáří spánku. Ostatní metody klienta tuto cache nepoužívají.

Cache kontroluje generaci účtu. Nová generace nepřevezme záznam starého účtu a jeho pozdní dokončení nezapíše jako aktuální. Již vrácený Future starého volajícího se tím ale nezruší; další ochranu potřebuje volající. `invalidateDashboardCache` pouze zahodí tři klíče, neprovede GET a neposílá notifier. [Koordinátor návratu do popředí](oura-synchronizace.md) řeší, kdy invalidovat a oznámit obnovu třem zobrazením.

Completed i partial dávají `stahlNovaData=true`, také při nulových počtech a dílčích chybách. Je to rozhodnutí o opětovném načtení, nikoli důkaz nového měření. `isPartial` může současně platit s `isError`, pokud server pošle chyby i status error. Pro úplný deklarovaný úspěch musí být completed a prázdné errors. `reason` má při převodu zprávy přednost před `message`. Časy posledního pokusu a měření se do `OuraSyncResult` neukládají.

## Tři různé otázky na zdravotní výsledek

`latest` skládá poslední spánek a poslední readiness dvěma samostatnými dotazy. Mohou pocházet z různých nocí. `last_date` bere ze spánku, pokud existuje, a společné stáří všech hodnot tím nepotvrzuje. Zdejší route nemá limit stáří. Teplotní nulu zachová a zaokrouhlí na dvě místa, ale HRV nulu převádí kvůli pravdivostní podmínce na null; ostatní nenulové HRV zaokrouhlí na jedno místo.

`sick-day-check` deleguje známky zátěže samostatné službě. Její None se změní na `detected=false`, takže tato jednoduchá odpověď nerozlišuje nedostatek podkladů od nezjištěných známek. Mobil použije neprázdný oříznutý serverový text, jinak současnou záložní větu. Starší `recommended_actions` ukládá pro kompatibilitu, ale nesestavuje z nich aktuální odstavec. Nadpis se může odvodit ze severity; samotný getter nezajišťuje, že panel má být zobrazený.

`morning-strain` předá slovník služby beze změny; None převede na `available=false, reason=insufficient_data`. Mobil zachová důvod, datum, poslední datum i neznámé komponenty. Skóre zaokrouhlí, nečíselnou či chybějící `components.<jméno>.value` ponechá null. `freshnessAt` porovnává komponenty kalendářních dat přes UTC půlnoci: dnešek i budoucnost jsou dnes, jeden den zpět včera, starší datum stará a neparsovatelné neznámá. Nepočítá počet uplynulých hodin a datum nejprve nepřevádí do pásma telefonu. Parser není striktní validátor YYYY-MM-DD.

Jednotky, syntetický příklad dvou různých nocí a hranice interpretace popisuje [samostatná karta hodnot a stáří](../medicina/oura-hodnoty-a-stari.md). Výpočet nemoci a ranní zátěže se neposuzuje jako klinicky platný jen tím, že klient správně převedl JSON.

## Ověření

Dne 22. října prošlo na první běh **59 mobilních a 52 serverových kontrol** nad tehdejšími původními těly. Mobil vykonal původní třídy, parsery a gettery spolu s původním `AsyncTtlCache`; Dio a generace účtu byly paměťové náhrady. Serverový historický běh pokryl tehdejších 16 routerových těl s pevnými hodinami a paměťovými rozhraními DB, OAuth a syncu. Současných pět testových souborů bylo 29. října pouze staticky přečteno; nový test run ani vykonání dnešních 21 routerových definic se netvrdí.

Neběžely skutečné HTTP/ASGI dependencies, cloud, persistentní OAuth služba, PostgreSQL, souběh více workerů, prohlížeč ani Flutter. Devadesátisekundová expirace cache nebyla čekáním znovu odměřena. Dřívějších 107 serverových a 58 mobilních kontrol plánovaného sběru a popředí je samostatná starší evidence a nepřičítá se znovu. [Doklady a výsledky](../vyvoj/overeni-dokumentace.md#overeni-oura-klient-router).
