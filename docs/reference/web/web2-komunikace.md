# Reference komunikačních a stavových šablon webu 2

[Reference](../README.md) · [Kontext](../../technika/web2-komunikace.md) · [Postup čtenáře](../../uzivatel/web2-kontakt-a-stavy.md)

10 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.34.0; nezměněné helpery zachovávají své datované důkazy. Nové anonymní pořadí se nepovažuje za novou identitu události. Skutečný render, telefon a veřejné nasazení tím nejsou potvrzené. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/pages/pro-lekare.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `1fc6b6600a8efdbad720969ce5ee4d8bc4c8c92e9dc96940cbca82190c854746`, 224 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-7a226ed288ded6f5"></a>
### `main.clinician_page`

**ID:** `SYMBOL-7a226ed288ded6f5` · **Umístění:** `Web-GlucoBite/web2/src/pages/pro-lekare.astro:1`

```typescript
main.clinician_page (own static template logical unit)
```

Vloží stručný návrhový úvod pro lékaře a edukátory.

**Vstupy, výsledek, účinky a meze:** Bez formuláře či klinického výpočtu, metadata najdi(/pro-lekare). Pevné sekce popisují účel, omezení a zprávu pro lékaře; odkaz na /jak-se-pocita a KONTAKT je navigace, ne výpočetní karta ani autorizace reportu. Nezpracovává reportový token, žádné skutečné údaje pacienta a neurčuje dávku. Text o stavu aplikace ve vývoji není doklad dokončeného odborného převzetí. Stav navrh; výklad skutečného reportu, platnosti odkazu a matematiky je samostatný. Pouze zdrojový přezkum.

**Současný kód** (HEAD webu `8d61f7d`): Stránka má od 20. 11. 2026 nový vzhled (styly `pro-lekare.css`, skript listovače `pro-lekare.js`): úvod s větou, že GlucoBite je experimentální aplikace ve vývoji bez klinického ověření, přehled Co je GlucoBite, Co dělá, Co nedělá, Jak zpráva přijde a Podporovaná zařízení, listovač 25 snímků vzorové zprávy pro lékaře s vymyšleným pacientem a kontakt e-mailem. PDF ani odkaz ke stažení stránka nemá.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/pages/soukromi.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `0cad948a6491fbf97e8d9e964e54221f9c79d8232578d9563b37b9bef618241d`, 122 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-dfc7beb6c29eab34"></a>
### `main.web_privacy_page`

**ID:** `SYMBOL-dfc7beb6c29eab34` · **Umístění:** `Web-GlucoBite/web2/src/pages/soukromi.astro:1`

```typescript
main.web_privacy_page (own static template logical unit)
```

Vloží text zásad webu a novinek s volitelným odstavcem analytiky.

**Vstupy, výsledek, účinky a meze:** Používá najdi(/soukromi), pevnou verze=2026-10-v 1 a TextovaStranka. Mapa ji nyní označuje hotovo, komentář ale požaduje posouzení návrhu; hotovo zde není doklad právního schválení. Pevný text se týká webu a odběru, ne celé vlastní mobilní/serverové instalace. Odstavec analytiky se vloží jen při pravdivých PRODUKCE i ANALYTIKA_TOKEN; aktuální vlastní token je prázdný. Text sám neposílá analytický požadavek, neuděluje souhlas, nemaže adresu a nevynucuje právní lhůtu. Právní výroky a skutečné nastavení poskytovatele touto zdrojovou kontrolou neověřené.

**Současný kód** (HEAD webu `8d61f7d`): Úvod dodává, že data z aplikace leží jen na vlastním serveru a darování dat má vlastní dokumenty v aplikaci. E-mail slouží k novinkám o nových verzích a opravách. Oddíl pomocníka se jmenuje Pomocník webu; fórum přihlašuje jen přes Google, které předá číslo účtu a e-mail. Štítky čeká na právníka v textu nejsou; komentáře k oddílům pomocníka a fóra dál zmiňují posouzení právníkem. Na revizi `acd4e90` (1. 12. 2026) úvod říká, že data z aplikace se ukládají v telefonu a po synchronizaci na vlastním serveru. Volitelné funkce, které si uživatel sám zapne (například odhad sacharidů z fotky, sdílení reportu nebo darování dat), předají vybraný obsah dál. Oddíl Pomocník webu uvádí, že na část otázek pomocník odpoví připravenou odpovědí a nic dál se neposílá. Když odpověď tvoří umělá inteligence, posílá se text otázky, až tři předchozí otázky z téhož rozhovoru a vybrané úryvky z návodů.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/pages/potvrzeno.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `c93ce265bfa885a337ef6e272d62579f6475c7aa51acce8feba38f4de81db251`, 14 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-84ac4a19ac6c0918"></a>
### `main.subscription_confirmation`

**ID:** `SYMBOL-84ac4a19ac6c0918` · **Umístění:** `Web-GlucoBite/web2/src/pages/potvrzeno.astro:1`

```typescript
main.subscription_confirmation (own static template logical unit)
```

Zobrazí pevnou následnou stránku po očekávaném potvrzení odběru.

**Vstupy, výsledek, účinky a meze:** najdi(/potvrzeno) vrací technickou hotovo stránku; Zaklad dostane neindexovat a pevný popis. Text říká, že odběr je potvrzený, a odkazuje na úvod/odhlášení z e-mailu. Při přímém otevření se zobrazuje tentýž text: vlastní zdroj nečte query/token a nevolá poskytovatele k ověření. Potvrzení se očekává před přesměrováním u externí služby; stránka jej nevykonává ani nedokládá. Bez skutečného poskytovatele, prohlížeče či e-mailu; jen zdrojový přezkum.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/pages/odhlaseno.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `e7fce9bff9d1ad0d081dbcea9e42c0ae8618e906b71eea2438bcdcac2e072baa`, 14 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-c24f4535ada2ce60"></a>
### `main.subscription_unsubscribe`

**ID:** `SYMBOL-c24f4535ada2ce60` · **Umístění:** `Web-GlucoBite/web2/src/pages/odhlaseno.astro:1`

```typescript
main.subscription_unsubscribe (own static template logical unit)
```

Zobrazí pevnou následnou stránku po očekávaném odhlášení.

**Vstupy, výsledek, účinky a meze:** najdi(/odhlaseno) dodá technickou hotovo stránku, Zaklad má neindexovat a pevný popis. Šablona pouze vypíše odhlášení a návrat na úvod. Sama nemění seznam adres ani neověřuje query/token či stav u poskytovatele; přímé otevření není důkaz uskutečněného odhlášení. Stav musí vzniknout skutečným poskytovatelovým postupem. Bez odhlašování, síťových volání či browseru, pouze zdrojový přezkum.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/pages/404.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `67b8530520ecb34fcda6d58a8ba658c9e28fc9d72241355bd5d4f0faa62c04fa`, 15 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-87452078b768b83a"></a>
### `main.not_found_page`

**ID:** `SYMBOL-87452078b768b83a` · **Umístění:** `Web-GlucoBite/web2/src/pages/404.astro:1`

```typescript
main.not_found_page (own static template logical unit)
```

Sestaví vlastní stránku nenalezeného obsahu s návratem na úvod.

**Vstupy, výsledek, účinky a meze:** Má vlastní lokální objekt stranka pro /404, titulek, ucel, brana=[hned], stav=hotovo; nepoužívá centrální najdi. Zaklad dostane neindexovat, TextovaStranka hlavní nadpis a odkaz /. Šablona sama neurčuje HTTP status ani pravidlo serveru pro fallback; to je odpovědnost buildu/hostingu/Workeru. Samotný text neprokazuje, že libovolná neznámá URL skutečně vrátí HTTP 404. Jen zdrojové posouzení, bez požadavku na hosting.

**Současný kód** (HEAD webu `8d61f7d`): Stránka přidává větu, že se adresa možná změnila nebo má překlep, a čtyři odkazy: úvod, Návody, Hledat a Kde hledat pomoc.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/components/TextovaStranka.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `d68df35930f6797035257b4221fc5a5f7eb0127ed35bc5a3f1becc300e4671ce`, 11 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-72bad9968538e87b"></a>
### `main.text_page`

**ID:** `SYMBOL-72bad9968538e87b` · **Umístění:** `Web-GlucoBite/web2/src/components/TextovaStranka.astro:1`

```typescript
main.text_page (own static template logical unit)
```

Vloží jednoduchý textový obal s hlavním nadpisem a výchozím slotem.

**Vstupy, výsledek, účinky a meze:** Jediný props titulek se vloží do h 1 a následně slot do společného obalu .gb-text-stranka/.obal.text. Používají soukromí, potvrzení, odhlášení a 404. Nevytváří celý dokument, metadata, oprávnění ani potvrzení obchodní operace; to je mimo tento obal. Nenastavuje podmíněný prázdný slot nebo vlastní síťový efekt. Pouze zdrojová šablona bez renderu.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/components/Prouzek.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `27d3e963a0f135c06a7b7cf9ac710b59a730bc055b7763b884b3369bf2571ece`, 11 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-a781f45e2670067a"></a>
### `main.status_strip`

**ID:** `SYMBOL-a781f45e2670067a` · **Umístění:** `Web-GlucoBite/web2/src/components/Prouzek.astro:1`

```typescript
main.status_strip (own static template logical unit)
```

Vloží společný pevný stavový proužek informačního webu.

**Vstupy, výsledek, účinky a meze:** Bez props, podmínek nebo callbacku, div role=note s redakčním textem o vlastním sestavení a omezeních. Vkládá jej Lista, kterou sdílejí vlastní i Starlight stránky. Nečte uživatelský souhlas, zdravotní stav, verzi instalace ani dostupnost veřejného repozitáře. Text pro den spuštění je návrhová komunikace; jeho zobrazení samo nic neschvaluje. Zdrojově prověřené, bez skutečné obrazovky.

**Současný kód** (HEAD webu `8d61f7d`): Proužek má dvě varianty: plné znění (GlucoBite je experimentální aplikace ve vývoji, sestavujete si ji na vlastní odpovědnost) a krátkou „Aplikace ve vývoji, na vlastní odpovědnost.“ pro úzké obrazovky (`aria-hidden`); podle komentáře plné znění zůstává pro čtečky obrazovky.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/VaseData.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `da334795ed71dd32493e28e3689896ff8d38bb1cbb31953ba0a859301591e285`, 27 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-59003f2076259f61"></a>
### `main.data_explanation`

**ID:** `SYMBOL-59003f2076259f61` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/VaseData.astro:1`

```text
main.data_explanation (own static template logical unit)
```

Sestaví statické vysvětlení soukromí a budoucího sdílení v rozhodovací stránce.

**Vstupy, výsledek, účinky, volající a meze:** VaseData vypisuje data-h, e-mailový kontext webu, odkaz /soukromi a body o vlastním serveru, výrobním cloudu, ochraně telefonu a budoucím dobrovolném sdílení. Text o tom, že GlucoBite sám nic nikam neposílá, byl přesunut z dřívějšího rozbalení této stránky do společného panelu. Na revizi `10d4cd9a9` jej importovala pouze je-to-pro-me; nevznikl nový příjemce ani souhlasový formulář. Komponenta nemá frontmatter stav, handler, přenos nebo novou implementaci anonymizace. Neomezená redakční věta se nepřebírá jako úplný datový kontrakt aplikace: ta má konkrétní synchronizační, cloudové, diagnostické a volitelné AI cesty. Je to zdrojový text návrhu, ne odborné či provozní potvrzení všech tvrzení.

**Současný kód** (HEAD webu `8d61f7d`): Úvod už nežádá o budoucí sdílení dat. Tučná věta říká, že web sbírá jen e-mail k odběru a aplikace bez souhlasu žádná zdravotní data neposílá; data jdou autorovi jen při zapnutém darování dat (odkaz na `/ai-modely#darovani`) a dotaz Jídla s AI jde do OpenAI přes účet ChatGPT uživatele. Body o budoucím sdílení a pravidlech sdílení jsou pryč. Žádná stránka na HEAD komponentu nevkládá (Je to pro mě je zrušená).

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/components/sekce/CoNeni.astro`

**Dokumentovaný stav:** na revizi webu `8d61f7d` (25. 11. 2026) soubor není, odebral ho commit `fabf09b`. Karty jsou vyřazené jednotky s poslední polohou na revizi `10d4cd9a9`.

<a id="symbol-68ce3bb911b4b82d"></a>
### `main.limitations` (vyřazená jednotka)

**ID:** `SYMBOL-68ce3bb911b4b82d` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/CoNeni.astro:1` (revize webu `10d4cd9a9`) · **Jméno:** `main.limitations`

Sekci commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; omezení jsou na úvodu (Co to není) a na `/co-to-je#verit`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/Pomoct.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `8b355c09ebf88349b6626cd6db3cdac5b3a801caeb63f28e9d006ffca54aa45d`, 25 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-3886288d5a7c5f0a"></a>
### `main.contribution`

**ID:** `SYMBOL-3886288d5a7c5f0a` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/Pomoct.astro:1`

```typescript
main.contribution (own static template logical unit)
```

Vloží pevnou výzvu ke spolupráci s připraveným kontaktním odkazem.

**Vstupy, výsledek, účinky a meze:** Bez props a formuláře. Sekce pomoct/pomoct-h má čtyři typy možné pomoci: zařízení, vývoj, odbornou zpětnou vazbu a iPhone. Mailto obsahuje předmět, ale žádnou zprávu neposílá. Používá Komunita; věta o veřejném kódu je návrhový redakční text, ne existence přístupného repozitáře. Nevytváří účet přispěvatele ani neopravňuje k přístupu k datům. Pouze zdrojový přezkum.

**Současný kód** (HEAD webu `8d61f7d`): Na první místo přibyla karta darování dat (bez jména a e-mailu, dobrovolně, kdykoli odvolatelné; vlastní AI modely GlucoBite v aplikaci zatím nejsou) s odkazem na postup v návodu k aplikaci. Karta zařízení odkazuje na `/podporovana-zarizeni`. Položka pro vývojáře říká, že kód je veřejný na GitHubu (odkaz na repozitář `glucobite/glucobite`); příspěvky přes GitHub s podpisem DCO bez CLA, pro AI agenty pravidla `AGENTS.md`. Štítek o budoucím zveřejnění v kódu není.

**Souvislosti:** [Odpovědnosti a meze](../../technika/web2-komunikace.md), [kontakt a stavové stránky](../../uzivatel/web2-kontakt-a-stavy.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-komunikace-20261023).


## Odkazy na vyřazené identifikátory

<a id="symbol-09f1da5c97081c69"></a>
<a id="symbol-189feb5fe9f1671c"></a>

Tyto identifikátory už nejsou součástí aktuální implementace. Současné stránky a události mají [novou referenci](web2-struktura.md) a [společný navigační kontext](../../technika/web2-navigace.md). Staré postupy a jejich důkazy zůstávají pouze v interní historii.
