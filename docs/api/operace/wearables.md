# API denních dat wearables

[API](../README.md) · [Výběr zdroje a jednotky](../../technika/priorita-wearables.md) · [Reference](../../reference/backend/priorita-wearables.md)

<a id="api-23f9943a13dcbabf"></a>
## GET /api/v1/wearables/daily

**ID:** API-23f9943a13dcbabf. Handler get_wearable_daily v backend/routers/wearables.py. Vlastník: denní wearable data. Přístup get_current_user s Bearer tokenem, pouze vlastní profil a vlastní tabulkové řádky. Router nepřidává administrátorskou roli ani servisní klíč. Nečte tělo požadavku.

| Query | Pravidlo |
|---|---|
| days | Celé číslo 1–90 včetně, default 14. Neplatný text,0 a91 mají 422. |
| metrics | Volitelný řetězec oddělený čárkami. Prázdný řetězec nebo vynechání znamená všech 18 metrik. Neznámá jména se tiše ignorují, duplicity se sloučí, pořadí odpovědi určuje registr. |

Řetězec obsahující jen mezery nebo čárky je neprázdný vstup, ale nevytvoří žádnou známou položku; výsledkem proto není automaticky všech 18 metrik. Neznámý jediný název může platně vrátit prázdné seznamy a slovníky bez 400.

Poslední datum je dnešek podle pásma účtu, první datum je o days−1 kalendářních dní dříve. Obě hrany se zahrnují. Profilové preference ovlivňují pořadí zdrojů po rodinách metrik; zdroje se nesčítají. Samotné uložené date se nepřevádí z jiného pásma.

Odpověď 200 je [WearableDailyResponse](../schema/WearableDailyResponse.md):

- Days obsahuje vzestupně seřazená dostupná data a jejich metrics. Hodnota má value, source a source_label. Dny bez vybraných hodnot se nevytvářejí jako prázdné řádky.
- Sources obsahuje počty dnů podle zdrojů pro každou neprázdnou metriku. Jde o původ, nikoli počet jednotlivých minutových vzorků.
- Aggregation popisuje význam registrovaných požadovaných metrik, i když pro ně právě nejsou data.
- Missing znamená chybějící výsledek, u něhož nebylo doloženo, že zdroj není nakonfigurován.
- Not_configured obsahuje prázdné metriky, pro které pomocný registr vrátil přesněFalse na otázku dostupného zdroje.

Pomocný přehled vlastnictví se při chybě nahradí neznámým stavem a prázdné metriky potom spadají do missing. Missing tedy není vždy pozitivně prokázaná porucha připojeného zařízení. Pomocný přehled v současném kódu repozitáře (od revize `7542ac8a`) používá stejné pásmo účtu jako data dnů: okno od půlnoci prvního dne do půlnoci po posledním dni v tomto pásmu a název pásma předaný registru. Backend 1.52.0, nasazený 30. října 2026, tuto opravu neměl a používal pražské půlnoci i při jiné zóně účtu. Opravu obsahuje i nasazený backend 1.56.11 (8. prosince 2026, Sestava 1.0.0); poprvé byla nasazená s backendem 1.53.0 1. listopadu 2026; rozdíl popisuje [technická kapitola](../../technika/priorita-wearables.md#cteni-api-a-omezeni-zon) a [přehled vydání](../../zmeny/vydani.md#run5-nenasazeno).

Jednotky všech 18 metrik, pravidla nuly, fallback a omezení čerstvosti určuje táž kapitola. V API se hodnoty převádějí na float. Nečíselný převod se vynechá bez přidání do missing, protože předchozí resolver už výsledek měl; počty sources se počítají před tímto převodem. Schéma zde není další fyziologickou validací dat.

Syntetický požadavek: GET https://api.example.invalid/api/v1/wearables/daily?days=14&metrics=steps,hrv s Authorization: Bearer SYNTHETIC-NONFUNCTIONAL-TOKEN. Příklad jednoho dne s doloženou nulou kroků:

    {"days":[{"date":"2026-10-12","metrics":{"steps":{"value":0.0,"source":"garmin","source_label":"Garmin"}}}],"sources":{"steps":{"garmin":1}},"aggregation":{"steps":"maximum kumulativního čítače za den (= denní součet)"},"missing":[],"not_configured":[]}

Operace pouze čte, nic necommituje a nemá vlastní cache, kurzor ani stránkovací total. Opakování je bezpečné z hlediska zápisů; data se mohou změnit podle nových řádků, profilu nebo dne. Chyba resolveru/DB se tu nepřevádí na částečný úspěch; zachycena je jen pomocná vrstva overview a konkrétní číselné převody. Autentizace a middleware mají vlastní chybové stavy.

Ověření: součást 73 kontrol služby a routeru; skutečné SQLite dotazy s původními čtyřmi ORM modely, syntetická identita/profil, ASGI validace a explicitní nosič overview. Zóna helperu dneška byla řízená, přímé volání overview doložilo pevnou Prahu v tehdejší revizi. Opravu v revizi `7542ac8a` popisuje projektový test [`test_run4_tz_pasmo_profilu_2026_10_31.py`](../../reference/testy/backend-casove-pasmo-profilu-health-connect-a-desetinna-carka-davky-a-reportu.md) (okno podle New Yorku, profil bez pásma beze změny); při dokumentování se nespouštěl. Test není kontrolou živých integrací ani produkčních migrací. [Platnost](../../zmeny/vydani.md).

## Mobilní příjem odpovědi

[Modely a klient telefonu](../../technika/mobilni-denni-data.md) převádějí denní odpověď a používají minutovou sdílenou cache. Pole not_configured se v tomto modelu neuchovává; latestDay je poslední den, i když nemá žádnou platnou metriku.
