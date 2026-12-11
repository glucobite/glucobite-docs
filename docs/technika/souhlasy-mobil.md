# Souhlasy v telefonu: stav, rozhodnutí a připomínky

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/souhlasy.md) · [Serverové rozhodnutí](souhlasy-server.md) · [Vynucování souhlasů](souhlasove-brany.md)

Telefon načítá stav a aktuální znění ze serveru. Zároveň si ukládá místní svolení pro dvě diagnostické služby a evidenci automatických výzev. Tyto údaje mají odlišný význam: udělený souhlas je serverové rozhodnutí, místní přepínač pomáhá řídit odesílání telefonu a čítač výzev pouze omezuje opakování dialogu.

Vlastník: mobilní účet, souhlasy a notifikace. Stav: významová kontrola pěti celých modulů, 78 karet a 101 izolovaných kontrol; skutečný telefon a OS doručení nejsou tímto ověřením potvrzeny. [Evidence vydání](../zmeny/vydani.md) rozlišuje zdroj, sestavení a instalaci.

## Odpovědnosti a data

| Vrstva | Co přijímá a předává |
|---|---|
| ConsentsApiClient | Přes společné Dio posílá GET stavu/textů a POST grant/revoke. Odpovědi GET vrací jako surová data. |
| ConsentsRepository | Z různých podporovaných tvarů odpovědi vytváří jednotný snapshot a aktualizuje dvě místní diagnostická zrcadla. |
| ConsentState | Účel, granted, needsReconsent a případná dřívější verze. Neobsahuje celé znění. |
| ConsentTexts / ConsentTextEntry | Globální i konkrétní verze, jazyk, titulek, tělo a hash načteného znění. |
| ConsentSnapshot | Stav účelů, pozastavené účely a lhůta z jednoho HTTP výsledku. |
| ReconsentService | Zjišťuje, na co se má znovu zeptat, a eviduje četnost/rozhodnutí pro účel a verzi. |
| ReconsentNotifikace | Vypočte termíny a předá připomínky plánovací frontě; jednorázovost eviduje podle globální verze. |

Přesné funkce jsou v referenci [datové vrstvy](../reference/mobile/souhlasy-data.md), [obnovy rozhodnutí](../reference/mobile/souhlasy-obnoveni.md) a [připomínek](../reference/mobile/souhlasy-pripominky.md). UI volající jsou popsány níže ve vztahu k těmto službám; plná reference obrazovek je samostatná oblast.

## Načtení stavu není jen čtení

```mermaid
sequenceDiagram
    participant UI as Obrazovka nebo kontrola obnovy
    participant R as ConsentsRepository
    participant S as Server
    participant D as Místní diagnostika
    participant C as Hlášení pádů
    UI->>R: getSnapshot
    R->>S: GET /api/v1/consents
    S-->>R: stavy, pozastavení, lhůta
    R->>R: normalizace stavů
    R->>D: zrcadlit analytics_diagnostics
    R->>C: zrcadlit crash_reports, čekat nejvýše 3 s
    R->>R: normalizace pozastavení a lhůty
    R-->>UI: ConsentSnapshot
```

Místní zrcadlo obdrží true, pokud v načteném seznamu existuje udělená položka příslušného účelu. Když účel v **úspěšné odpovědi** chybí, zrcadlo dostane false. Selhání HTTP před načtením tento krok neprovede; nelze je zaměnit s úspěšně načtenou odpovědí bez souhlasu.

Diagnostické zrcadlení se awaituje a nemá v této obálce samostatný časový strop. Hlášení pádů má třísekundový timeout; chybu nebo vypršení pouze loguje. Timeout nezruší původní Future. Z návratu snapshotu proto neplyne, že skončily všechny opožděné účinky podřízené závislosti.

Čtecí `ReconsentService.check` samo nezapisuje čítače a neplánuje připomínky, ale používá právě tento snapshot. Není tedy bez všech místních vedlejších účinků. Síťové timeouty také samy nezaručují dokončení všech následných lokálních kroků.

## Normalizace a její hranice

Stavy mohou přijít jako seznam, seznam vložený pod consents/items/data/results nebo mapa po účelech. U seznamové položky se účel čte z purpose/key/name. Parser neprovádí deduplikaci ani vlastní seznam povolených účelů; skutečný serverový kontrakt je užší než všechny přijímané varianty.

Pro granted má v mapě přednost boolean příznak, pak neprázdný status/state a až potom přítomnost granted_at bez revoked_at. Řetězce se převádějí na malá písmena, ale neořezávají. Například `status:granted` nepřebije explicitní `granted:false`; výsledek zůstane false. Potřeba obnovy se parsuje nezávisle, takže neudělená integrace může mít needsReconsent=true.

U nesmluvní duplicitní odpovědi se mohou dvě cesty rozejít. Seznam s analytics_diagnostics granted a potom revoked dá v přehledové mapě false, protože vyhraje poslední položka. Zrcadlo však používá any a dostane true. Izolovaná zkouška tento rozdíl potvrdila; netvrdí tím existenci takové odpovědi v nasazeném systému.

Textový parser bere globální verzi a položky purposes. Exact available:false znamená nedostupnost. Položka s neprázdným titulkem nebo tělem může být přijata; pouhé mezery zůstanou. Per-purpose verze musí po převodu být alespoň jedna, jinak se používá globální fallback. Globální verze takto omezena není. Desetinné verze se zaokrouhlují; nečíselný vstup obvykle vede na null, ale NaN/Infinity při převodu mohou vyvolat chybu. „Tolerantní parser“ není zárukou, že libovolný nesmluvní vstup nikdy nevyhodí výjimku.

Lhůta se zapne pouze při exact boolean true. Numerické dny se ořezávají na celé číslo, záporné zbývající dny na nulu; řetězcové číslo se nepřebírá. Chybějící blok dává vypnutý model. Údaj zero se nesmí zaměnit s `null`: nula je číslo od serveru, null chybějící údaj. Důvod pozastavení se ořízne a musí zůstat neprázdný. Skutečnou účinnost lhůty určuje [serverová politika](souhlasy-server.md), ne parser telefonu.

## Udělení a odvolání

Grant předává účel, verzi jako String a případné neprázdné locale/text_hash. Klient zde hash nepřepočítává a mezery neořezává. Až po úspěchu API se nastaví místní diagnostický nebo crash přepínač true. Chyba této místní aktualizace se pouze loguje; nepřepisuje již uložené serverové rozhodnutí.

Revoke obdobně čeká na API a až potom mění zrcadlo false. U automatické diagnostiky ještě zkusí smazat serverovou historii; neúspěch dodatečného purge loguje. Pokud selže původní API požadavek, tyto místní kroky nenastanou. Při nejasné síťové odpovědi je proto nutné znovu načíst serverový stav.

U integrací se potvrzení vypnutí sběru odesílá pouze po výslovném parametru true z potvrzovacího průchodu. Výchozí volání posílá null tělo a nechává server rozhodnout, zda je potřeba druhý dialog. Tato vrstva sama nepředpokládá, že jsou všechny zdroje bezpečně odpojené; rozsah má [serverový seznam integrací](souhlasove-brany.md).

## Kdy vznikne automatická výzva

Kontrola nejprve načte snapshot a vybere needsReconsent. Pokud nic nečeká, texty vůbec nežádá. Jinak načte aktuální katalog pro jazyk aplikace; bez dostupného katalogu nebo bez konkrétního textu není co nabídnout. Texty a snapshot pocházejí ze dvou požadavků, nikoli z jedné serverové transakce.

Automatická cesta pro každou dvojici **účel + verze znění** ověřuje místní historii:

1. Je-li daný účel pro tuto verzi označen jako rozhodnutý, přeskočí jej.
2. Při třech nebo více evidovaných výzvách jej přeskočí.
3. Při odstupu kratším než 20 hodin od poslední výzvy jej přeskočí. Přesně 20 hodin už dovolí nové nabídnutí.
4. Při chybě preferencí místní omezení neuplatní. Neudělí tím žádný serverový souhlas.

Starší globální čítače a časy se zohlední jen tam, kde verze konkrétního účelu odpovídá globálu: použije se větší počet a pozdější čas. Nová per-purpose verze tak nemusí zdědit vyčerpaný globální čítač. Budoucí uložený čas naopak nabídku potlačí, dokud nepřestane splňovat podmínku krátkého odstupu.

Ruční `userInitiated:true`, používané volbou **Zobrazit nové znění**, obchází čítače i místní značku rozhodnutí. Stále potřebuje serverové stavy a konkrétní text. Neudělený souhlas se zachová jako currentlyGranted=false, aby UI nepopisovalo obnovu něčeho, co uživatel dříve neudělil.

`maybeShowReconsent` zapisuje markPromptShown ještě před kontrolou mounted a otevřením stránky. Čítač proto eviduje pokus této cesty, nikoli potvrzené zhlédnutí. Částečný neúspěch sekvenčních zápisů může ponechat čítač bez nového času nebo jen část položek; chyby se logují. Klíče samy nejsou pojmenované účtem. Přesné chování při změně účtu vyžaduje posoudit navazující úklid, nikoli odvodit izolaci pouze z názvu služby.

## Připomínky mají jiná pravidla než dialogy

Plán vzniká při automatické nabídce, mimo `check`, a předává se bez čekání na dokončení OS operace. Použije nejmenší zbývající počet dnů z lhůtové mapy. Bez zapnuté politiky, délky a neprázdné mapy nevznikne; plánovač navíc vyžaduje kladnou celkovou délku a kladné zbývající dny.

| Položka | Výpočet |
|---|---|
| První | Dnes v místním poledni; pokud už minulo, za jednu minutu. |
| Prostřední | Den, kdy podle načtených počtů zbývá round(celková délka/2) dnů. Minulý termín se přeskočí. |
| Poslední | Místní poledne za počet zbývajících dnů. |

Plán obsahuje nejvýše tři položky a další minulá poledne se nedohánějí. Při prvním otevření přesně v polovině lhůty dopoledne mohou první i prostřední připomínka vyjít na stejné poledne; výpočet je neslučuje. Při zero zbývajících dnů nevytvoří žádný nový plán. Absolutní termíny nejsou průběžně přepočítávaným serverovým odpočtem.

Známé omezení prvního textu: při celkové délce deset dnů a zbývajících třech říká „Máte na to 10 dní“, ale poslední připomínku plánuje za tři dny. Rozhodující pro aktuální lhůtu je nově načtený stav na obrazovce, nikoli tato obecná věta. Texty o zachování alarmů se vztahují k seznamu účelů vyjmutých z automatického pozastavení; nejsou zárukou funkčního senzoru, sítě nebo výslovně odpojené integrace.

Plán používá společná ID **7301–7303** a značku již naplánováno podle **globální verze**. Nemá samostatnou značku pro každý účel a jeho novou verzi. Pokud se změní pouze konkrétní účel při stejném globálu, již existující značka zabrání dalšímu plánování. Rozhodnutí o jedné položce ruší celou trojici a značku ponechá. To je odlišné od per-purpose čítačů dialogů; nepřítomnost další připomínky nedokazuje vyřešení všech souhlasů.

Jména v textu volající přebírá z celého serverového seznamu zastavitelných účelů, ne pouze z aktuálně čekajících položek. Konkrétní stav je proto třeba číst podle snapshotu jednotlivých účelů. Samotný seznam ve větě připomínky není novým vyhodnocením serverových oprávnění.

Při selhání prostředního enqueue může první položka zůstat předaná frontě a značka ještě nebude zapsaná. Při selhání prostředního cancel se třetí zrušení již nezkusí. Celý blok chybu loguje; úspěšný návrat obálky není důkazem úplného doručení ani úplného zrušení. Kanál má administrativní importance default a vibrate=false; systémová oprávnění a skutečnou frontu řeší jiné části aplikace.

## Ověření a návaznost

Všech **101 izolovaných kontrol** prošlo nad původními těly pěti modulů. Byly ověřeny payloady, normalizace, pořadí zrcadlení, chybové větve, skutečný třísekundový Future timeout, per-purpose limity, kompatibilní globální klíče, výpočet termínů a částečné chyby plánování/rušení. HTTP, preference, diagnostické služby a plánovací fronta byly výslovné náhrady v paměti. Skutečný účet, telefon, Flutter render ani OS oznámení se nepoužily.

Časová osa dokládá zavedení lhůt a připomínek 19. září, přesunutí plánování mimo check ještě týž den, přechod dialogů na verze po účelech 26. září a přenos currentlyGranted 30. září. Návod používá tuto poslední implementaci. Stejná těla souhlasových modulů byla po obnovení práce znovu porovnána pomocí otisků; samotné rozšíření okolního projektu na U5 jejich znění nezměnilo.

[Úplný výklad obrazovek](souhlasy-obrazovky.md) navazuje 99 kartami pěti UI modulů a 74 kontrolami řídicích metod. Rozlišuje běžný přepínač bez hash od rozhodnutí nad celým zněním, oba potvrzovací průchody a meze jednorázových dialogů.
