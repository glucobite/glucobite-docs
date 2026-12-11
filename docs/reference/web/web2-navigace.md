# Reference navigace, průvodce a pojmů webu2

[Reference](../README.md) · [Mapa a kontext](../../technika/web2-navigace.md) · [Návod čtenáře](../../uzivatel/web2-pruvodce.md)

21 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.35.0; nezměněné části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/stranky.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `64ea5779c11c300bdcfcf008de9ef54c4db75cb7c5f813cc9cf28f281e91fea9`, 301 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-d3df67a546d9fc32"></a>
### `s`

**ID:** `SYMBOL-d3df67a546d9fc32` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:22`

```typescript
(cesta: string, titulek: string, ucel: string, brana: Brana[] = ["hned"], navic: Partial<Stranka> = {}): Stranka =>
  (
```

Sestaví základní záznam stránky v centrální mapě.

**Vstupy, výsledek, účinky a meze:** Vstupy cesta,titulek,ucel, brana default[hned] a navic default{}. Vrací objekt se stavem pripravuji a nakonec rozbalí navic, které může předchozí pole přepsat. Volá statická deklarace STRANKY; následná smyčka přepíše stav podle HOTOVO/NAVRH. Nejde o routerové oprávnění ani odborné schválení.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-706793df3bc04f24"></a>
### `viditelna`

**ID:** `SYMBOL-706793df3bc04f24` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:176`

```typescript
(cesta: string) =>
```

Rozhodne, zda se má odkaz v daném sestavovacím režimu zobrazit.

**Vstupy, výsledek, účinky a meze:** Vstup přesná cesta. V náhledu vrátí true i pro neznámou cestu; v produkci pouze při najdi(cesta)?.stav===hotovo. Brana ani GITHUB_URL se tu nekontrolují. Volají menu, patička a průvodce; funkce sama negeneruje ani nechrání HTTP stránku.

**Současný kód** (revize webu `9a19500`, ř. 179, změna z 1. 12. 2026): V produkci vrátí true, když cesta má záznam a funkce `zverejnitelny` ze `src/zverejneni.mjs` jeho stav pustí; se zapnutým přepínačem `NAVRH_NA_WWW` tedy hotovo i navrh. Mapa má 89 záznamů, 85 ve stavu navrh a 4 hotovo, takže se v produkci ukazují odkazy na všechny.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-e52559d5423dd466"></a>
### `najdi`

**ID:** `SYMBOL-e52559d5423dd466` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:184`

```typescript
(cesta: string) =>
```

Najde přesný záznam cesty v mapě stránek.

**Vstupy, výsledek, účinky a meze:** Přijímá text cesty a vrací první shodu STRANKY.find nebo undefined. Neodstraňuje .html, lomítko, query či kotvu a nevytváří novou stránku. Používají šablony, viditelna a drobecky. Jednotliví volající mohou vstup upravit sami.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-e14ea38f3e24a7a4"></a>
### `najdi.callback#1`

**ID:** `SYMBOL-e14ea38f3e24a7a4` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:184`

```typescript
(x) =>
```

Porovná mapovanou cestu s požadovaným textem.

**Vstupy, výsledek, účinky a meze:** Vstup x je záznam STRANKY; vrací x.cesta===cesta. Událost WEB2-MAP-FIND-PATH je první přesná shoda, bez normalizace a vedlejších účinků.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-f0650dfe0f9d9ded"></a>
### `drobecky`

**ID:** `SYMBOL-f0650dfe0f9d9ded` · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/stranky.ts:187–196` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/stranky.ts:84`

```typescript
(cesta: string) =>
```

Připraví drobečkovou cestu od úvodu po aktuální segment.

**Vstupy, výsledek, účinky a meze:** Přesné / vrací prázdné pole. Jinak rozdělí cestu lomítky a zahodí prázdné části, začne položkou Domů (od 10. 11. 2026 stejné slovo jako v liště) a postupně skládá prefixy. Titulek vezme z najdi nebo původního segmentu. Výsledkem jsou objekty cesta/titulek; existenci všech možných prefixů tím neověří. Volá Drobecky.astro na vlastních i Starlight stránkách. Nevytváří historii návštěv.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/data/pojmy.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `a04161e2fa6e310305763d6cb81c2edb8a6dad8220d410993ffa4f664c9c1d8b`, 23 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-a5eec6a5764d336e"></a>
### `najdiPojem`

**ID:** `SYMBOL-a5eec6a5764d336e` · **Umístění:** `Web-GlucoBite/web2/src/data/pojmy.ts:10`

```typescript
(id: string): Pojem =>
```

Vrátí kanonické vysvětlení jednoho pojmu pro bublinu v textu.

**Vstupy, výsledek, účinky a meze:** Vstup id hledá v pevném POJMY. Při shodě vrací tentýž objekt id/pojem/vyklad; při absenci vyhodí Error s vysvětlením, ne prázdný či vymyšlený text. Volá Pojem.astro při sestavení. Slovníček mapuje stejné pole přímo. Přítomnost redakčního výkladu není jeho samostatná medicínská validace.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

<a id="symbol-a6cfa2bff7be43ef"></a>
### `najdiPojem.callback#1`

**ID:** `SYMBOL-a6cfa2bff7be43ef` · **Umístění:** `Web-GlucoBite/web2/src/data/pojmy.ts:11`

```typescript
(x) =>
```

Najde první pojem s přesným ID.

**Vstupy, výsledek, účinky a meze:** Parametr x z POJMY porovná x.id===id. Událost WEB2-TERM-FIND-ID je case-sensitive a nevyhledává podle textu názvu, prefixu či diakritických variant.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

## Modul `Web-GlucoBite/web2/src/components/Lista.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `998c0b41023c19f72825c233ee0a0f1b6f7982f7d63254482c704ec258f7189c`, 72 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

## Modul `Web-GlucoBite/web2/src/components/Pruvodce.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `fdc49d3cf09f42a58cc2ed1c94a0308182c7ab393944798a3b87634b5d51b74c`, 100 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má komponenta 104 řádků. Za pravidlo pro Tailscale přibyla větev pro `/navody/aplikace/01-prvni-spusteni`: když existuje karta Další, dostane podtitul „Jen máte-li hodinky Garmin. Bez nich rovnou krok 5: Upozornění a zkouška“. Karty za tímto místem jsou o 4 řádky níž (polohy se nepřepinovaly).

<a id="symbol-ade87f912ce1de87"></a>
### `callback#1`

**ID:** `SYMBOL-ade87f912ce1de87` · **Umístění:** `Web-GlucoBite/web2/src/components/Pruvodce.astro:11`

```typescript
(k) =>
```

Vybere dostupné skutečné kroky zprovoznění.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-GUIDE-FILTER-STEPS bere k z KROKY_NAVODU a vrací viditelna(k.cesta). Teprve po filtru se určuje index/počet, takže případná schválená podmnožina se přečísluje souvisle; neponechává původní mezery.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-6c1784b33e495a3c"></a>
### `callback#2`

**ID:** `SYMBOL-6c1784b33e495a3c` · **Umístění:** `Web-GlucoBite/web2/src/components/Pruvodce.astro:15`

```typescript
(k) =>
```

Najde index právě otevřeného návodu mezi viditelnými kroky.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-GUIDE-FIND-CURRENT porovná k.cesta===cesta v findIndex. Nenalezení dává -1. Horní krokovník se vloží jen při iKroku>=0; jiné stránky mají odlišný výpočet spodního dalšího/zpětného odkazu.

**Současný kód** (HEAD webu `8d61f7d`): Tento callback se na HEAD použije jen mimo podstránku kroku. Na podstránce z `PODSTRANKY_KROKU` (například návod Raspberry Pi pod krokem 1) hledá index jiný callback na témže řádku: porovná cestu kroku, pod který podstránka patří. Krokovník pak ukáže tentýž krok, „Další“ vede na další krok a „Zpět“ na rozcestník kroku.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-f68e7e96a000a2df"></a>
### `callback#5`

**ID:** `SYMBOL-f68e7e96a000a2df` · **Umístění:** `Web-GlucoBite/web2/src/components/Pruvodce.astro:81` · **Aktuální zápis AST:** `callback#3` (výslovná identita události)

```typescript
(k, i) =>
```

Vytvoří jeden dílek ukazatele skutečného zprovoznění.

**Vstupy, výsledek, účinky a meze:** Zachovaná událost WEB2-GUIDE-RENDER-PROGRESS, nyní AST callback#3. Vstupy k,i z filtrovaných kroky určují href a skrytý čitelný název. i===iKroku dostane aria-current=step a aktuální třídu, i<iKroku jen třídu hotovo. Nejde o uložené dokončení. Celý dílek je pouze zdrojově posouzená šablona.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/Drobecky.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `6f425c49258dd030cc68c7b6008ddc21da847514642933678d0c93c537c6e261`, 18 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-2343f3403de9c15e"></a>
### `callback#1`

**ID:** `SYMBOL-2343f3403de9c15e` · **Umístění:** `Web-GlucoBite/web2/src/components/Drobecky.astro:11`

```typescript
(p, i) =>
```

Vykreslí jednu úroveň drobečkové navigace.

**Vstupy, výsledek, účinky a meze:** Přebírá p,i z výsledku drobecky. Vše kromě poslední položky je odkaz; poslední je span s aria-current=page. Událost WEB2-BREADCRUMB-RENDER neověřuje, zda se neznámý fallback prefix skutečně sestavil. Při prázdném poli se celá navigace nevloží.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

## Modul `Web-GlucoBite/web2/src/components/Paticka.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `9d5d559e384e23b14f6c89e3c884f8f1cb720af16b54320295baf5ae78ffd0de`, 22 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-107798c2781e87cb"></a>
### `callback#1`

**ID:** `SYMBOL-107798c2781e87cb` · **Umístění:** `Web-GlucoBite/web2/src/components/Paticka.astro:4`

```typescript
(sl) =>
```

Připraví sloupec patičky s dostupnými odkazy.

**Vstupy, výsledek, účinky a meze:** Z `VSE` vytvoří kopii sloupce s odkazy filtrovanými podle `viditelna(h.split("#")[0])`. Fragment pro dostupnost odstraní, v původním odkazu jej zachová. Nesahá na query ani netestuje existenci kotvy. Samostatný další filtr odstraní prázdný sloupec.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-a5d5357cf25ca596"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-a5d5357cf25ca596` · **Umístění:** `Web-GlucoBite/web2/src/components/Paticka.astro:4`

```typescript
([h]) =>
```

Vybere dostupný cílový základ odkazu patičky.

**Vstupy, výsledek, účinky a meze:** Z dvojice `[h]` předá část před `#` do `viditelna`. Produkce tak ukazuje jen schválené stránky; náhled zachová katalog. Neprovádí kontrolu souboru, generování cíle ani oprávnění návštěvníka.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-60dbe3efe9d9964e"></a>
### `callback#2`

**ID:** `SYMBOL-60dbe3efe9d9964e` · **Umístění:** `Web-GlucoBite/web2/src/components/Paticka.astro:4`

```typescript
(sl) =>
```

Odstraní sloupec bez dostupných odkazů.

**Vstupy, výsledek, účinky a meze:** Vrací délku `sl.odkazy` pro filtr pravdivosti. V náhledu vzniká pět sloupců; při současných produkčních stavech zůstane jen Kontakt a právní s odkazem na zásady. Název sloupce se nemění podle zbylých položek.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-0a544eb0563e7ad2"></a>
### `callback#3`

**ID:** `SYMBOL-0a544eb0563e7ad2` · **Umístění:** `Web-GlucoBite/web2/src/components/Paticka.astro:10`

```typescript
(sl) =>
```

Vykreslí jeden filtrovaný sloupec patičky.

**Vstupy, výsledek, účinky a meze:** Z `sl` vytvoří navigaci označenou nadpisem a seznam odkazů. Sloupce vycházejí ze čtyř skupin menu a právní části, nikoli ze starého pevného počtu čtyř sloupců. Samotná šablona nic neodesílá ani neověřuje právní obsah.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-25f01b93c5d3c5d9"></a>
### `callback#3.callback#1`

**ID:** `SYMBOL-25f01b93c5d3c5d9` · **Umístění:** `Web-GlucoBite/web2/src/components/Paticka.astro:13`

```typescript
([h, t]) =>
```

Vykreslí jeden odkaz patičky včetně povolení fragmentu kontrolorem.

**Vstupy, výsledek, účinky a meze:** Ze dvojice `[h,t]` vytvoří `<a href={h} data-menu>{t}</a>`. Atribut dovoluje kontroloru odkaz do kapitoly jiné stránky; nedokládá existenci ID ani skutečné umístění v navigaci. Kliknutí neobsluhuje vlastní listener této patičky.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/pages/slovnicek.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `19ad487c0f07386134852c5907fc5e57765d1a75a61fb23381f7035474f50b43`, 35 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-02d48afb082d3bd9"></a>
### `callback#1`

**ID:** `SYMBOL-02d48afb082d3bd9` · **Umístění:** `Web-GlucoBite/web2/src/pages/slovnicek.astro:24`

```typescript
(p) =>
```

Vloží jeden kanonický pojem a jeho výklad do slovníčku.

**Vstupy, výsledek, účinky a meze:** Parametr p z POJMY vytvoří dt s id=p.id a názvem a dd s vyklad; má-li pojem `p.prirovnani`, přidá za zalomení řádku i přirovnání v `em`. Událost WEB2-GLOSSARY-RENDER-TERM používá totožný zdroj jako bubliny. Stránka má podle centrální mapy stav navrh; vykreslení těchto textů není doložené odborné schválení.

**Současný kód** (HEAD webu `8d61f7d`): Callback je na ř. 24 uvnitř skupin `SKUPINY_POJMU` (každá skupina má vlastní sekci s kotvou `skupina-…` a rychlou navigaci). Tělo `dt`/`dd` s přirovnáním se nezměnilo; kotvy pojmů zůstávají.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

## Modul `Web-GlucoBite/web2/src/components/Pojem.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `419f477b3f5c80b80ced8d21a95337d7420f1935eb21e115b48428c9a8d52656`, 10 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-1c06dfea14c65f50"></a>
### `main.pojem`

**ID:** `SYMBOL-1c06dfea14c65f50` · **Umístění:** `Web-GlucoBite/web2/src/components/Pojem.astro:1`

```typescript
main.pojem(props / public constants / slots)
```

Sestaví pojem v textu s vysvětlovací bublinou bez vlastní JavaScriptové obsluhy.

**Vstupy, výsledek, účinky a meze:** Logická jednotka komponenty. Props.id musí najít najdiPojem, jinak sestavení této části vyhodí chybu. Slot ponechá původní text; tlačítko ? má lidské aria-label a aria-describedby na `pojem-<id>`, vedlejší span má stejné ID, roletooltip a značku Pagefind ignore. Bublina obsahuje výklad, volitelné přirovnání v `em` (jen když `p.prirovnani` existuje) a odkaz na slovnicek#id. CSS ji ukazuje přes hover/focus-within; nejde o test skutečného dotyku/klávesnice. Opakované vložení téhož pojmu na jedné stránce vytvoří stejné ID; současný checker duplicity odmítá.

**Současný kód** (HEAD webu `8d61f7d`): Tlačítko bubliny už nemá viditelný znak ?; přístupný popisek `Co znamená: …` a vazba `aria-describedby` zůstávají. Obsah bubliny se nezměnil.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

## Modul `Web-GlucoBite/web2/src/components/VKostce.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `88ef213cb82c99d5134585e722997f0ce6aa76e32264ed865e6d17571ca5617d`, 20 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-5aba7066c90d4d2d"></a>
### `main.vkostce`

**ID:** `SYMBOL-5aba7066c90d4d2d` · **Umístění:** `Web-GlucoBite/web2/src/components/VKostce.astro:1`

```typescript
main.vkostce(props / public constants / slots)
```

Spojí stručné shrnutí s volitelným místním obsahem stránky.

**Vstupy, výsledek, účinky a meze:** Slot nese body shrnutí, props kapitoly default[] dvojice kotva/text. H2 má pevné v-kostce-h, při neprázdných kapitolách vznikne nav s místními odkazy. Nevkládá původní podrobneji ani jeho předěl. Vložit běžně jednou kvůli pevnému ID; neurčuje odbornou platnost shrnutí. Na revizi `10d4cd9a9` ji vkládaly Co to je, Je to pro mě, O projektu a stránka hodinek `/hodinky`.

**Současný kód** (HEAD webu `8d61f7d`): Přibyl prop `ilustrace` (výchozí false): přidá třídu `gb-vkostce-s-obrazkem` a vedle boxu pojmenovaný slot `obrazek`. Na HEAD komponentu vkládá jen stránka `/podporovana-zarizeni/hodinky`; Co to je, O projektu ani zrušená Je to pro mě ji nevkládají.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/components/GitHub.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `aad6ec5caab887ff60970c86351e0779c40555a250bc377bef0c2db064a6e6b9`, 10 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-42a6f21f2ea5eafb"></a>
### `main.github`

**ID:** `SYMBOL-42a6f21f2ea5eafb` · **Umístění:** `Web-GlucoBite/web2/src/components/GitHub.astro:1`

```typescript
main.github(props / public constants / slots)
```

Vloží skutečný nebo označený zástupný odkaz na veřejný projekt.

**Vstupy, výsledek, účinky a meze:** Props trida je volitelná CSS třída a cesta defaultprázdnýtext. Při pravdivém GITHUB_URL spojí základ+cesta bez normalizace lomítek, přidá rel=noopener a obsah slotu nebo text GitHub. Při prázdném nastavení použije #github, data-zastupne=github a vysvětlující title. Nepřipojuje target=_blank, nečte soukromý Git remote a nic nepublikuje. Aktuální zdroj má základ prázdný; produkční kontrola zástupnou značku odmítá.

**Současný kód** (revize webu `9a19500`): `GITHUB_URL` ve `src/data/spusteni.ts` je vyplněná adresou veřejného repozitáře, takže se vykresluje skutečný odkaz. Zástupná větev zůstává pro prázdnou adresu; její title je od 1. 12. 2026 „Adresa repozitáře“.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).

## Modul `Web-GlucoBite/web2/src/data/spusteni.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `434632c353ac8de20f29254b2da00db4b6ffb6fc5d77ab0d305315eb70548119`, 23 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-fc211c428de70cba"></a>
### `main.spusteni`

**ID:** `SYMBOL-fc211c428de70cba` · **Umístění:** `Web-GlucoBite/web2/src/data/spusteni.ts:1`

```typescript
main.spusteni(props / public constants / slots)
```

Drží veřejné redakční údaje připravovaného spuštění na jednom místě.

**Vstupy, výsledek, účinky a meze:** Logická konfigurační jednotka se třemi exporty. GITHUB_URL a ANALYTIKA_TOKEN jsou na HEAD prázdné řetězce. LICENCE od 4. 11. 2026 obsahuje zvolené licence (AGPL-3.0-or-later, GPL-3.0-or-later, CC BY-SA 4.0 a CC0-1.0); podle komentáře čekají na potvrzení advokátem. Používají GitHub odkazy, údaj o licenci a produkční vložení měření v layoutu/Starlight hlavě. Token analytiky je veřejný identifikátor určený do HTML, nikoli tajný klíč; prázdný nevyvolá tuto skriptovou větev. Nejde o vytvořený veřejný repozitář, právně potvrzenou licenci, důkaz měření nebo souhlas se zveřejněním. Změna vyžaduje nové sestavení odpovídajícího obsahu.

**Současný kód** (HEAD webu `8d61f7d`): `GITHUB_URL` je adresa veřejného repozitáře `glucobite/glucobite` na GitHubu (komentář: 19. 11. 2026, web jako v den spuštění). `LICENCE` je text: kód aplikace a serveru AGPL-3.0-or-later, widget a ciferník GPL-3.0-or-later, návody a snímky CC BY-SA 4.0, popisy rozhraní (API) CC0 1.0, technická dokumentace CC BY-SA 4.0; název a logo licence nezahrnuje. Technickou dokumentaci změnila na CC BY-SA 4.0 revize webu `c17d616` (8. 12. 2026, dříve CC BY 4.0) a komentář k licenci od ní uvádí rozhodnutí majitele z 8. 12. 2026: technická dokumentace pod CC BY-SA 4.0, stejně jako návody. `ANALYTIKA_TOKEN` je dál prázdný.

**Souvislosti:** [Stavy, filtrování a pořadí](../../technika/web2-navigace.md), [ovládání pro čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-web2-navigace-20261023).


## Odkazy na vyřazené identifikátory

<a id="symbol-0c3dff335f2c4592"></a>
<a id="symbol-b20ac335a27bd922"></a>
<a id="symbol-623e0c4f59fb40a5"></a>
<a id="symbol-0250baf9dc583173"></a>
<a id="symbol-9e942f002b579167"></a>
<a id="symbol-8a3796d71ee17919"></a>

Tyto identifikátory už nejsou součástí aktuální implementace. Současné stránky a události mají [novou referenci](web2-struktura.md) a [společný navigační kontext](../../technika/web2-navigace.md). Staré postupy a jejich důkazy zůstávají pouze v interní historii.

## Zachované cíle starších odkazů

<a id="symbol-f8e353648bbba8a5"></a>
<a id="symbol-9f7e19acf3f8bdd3"></a>
<a id="symbol-0ef35afc6a19fcc1"></a>
<a id="symbol-33be72b4b89c3b48"></a>
<a id="symbol-4d4b9620c09000a1"></a>

Tyto události či funkce nejsou součástí nynější implementace. [Současné menu](web2-menu.md) a [navigační kontext](../../technika/web2-navigace.md) popisují platný stav; dřívější těla a důkazy zůstávají v interní historii.

## Nové symboly mimo zmrazený inventář (HEAD webu `8d61f7d`)

Soubory nemají identitu ve zmrazeném inventáři ani záznam v registrech symbolů; většina přibyla po revizi `10d4cd9a9` (dávka U-26b, 25. 11. 2026). Karty jen popisují kód na HEAD webu `8d61f7d`.

<a id="novy-symbol-web2-src-data-pojmy-data-mjs"></a>
### Nový symbol mimo zmrazený inventář: `pojmy-data.mjs`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/data/pojmy-data.mjs:1–123` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `f8840c6d520b0e4d0faeee806ccaba63da917a0c5a05fd870332c51cbead2240`

Data slovníčku (od 9. 11. 2026 v `.mjs`, aby je četl i krok sestavení pojmů v textu). Na HEAD webu `8d61f7d` má `POJMY` 91 pojmů (na revizi `10d4cd9a9` 63; dřívější údaj 96 počty pojmů v `POJMY` nepotvrzují, 91 je i na revizích `0930da5` a `acd4e90`), mimo jiné hypoglykémii, režim Nerušit, výjimku z optimalizace baterie, kanál oznámení, synchronizaci, Google Play Protect, správce serveru, sudo, soubor `.env`, nano, VPN, Gradle, instalační kód, TDD, widget, ciferník a přehled hodinek, Health Connect a NFC. Výklady open source a Git a repozitář říkají, že kód GlucoBite je veřejný. `SKUPINY_POJMU` určuje skupiny stránky `/slovnicek`; pojem mimo skupiny spadne do skupiny Ostatní. Na revizi `acd4e90` výklad pojmu Synchronizace dodává, že klepnutím na čas synchronizace na obrazovce Přehled se otevře panel Synchronizace, který ukáže, co čeká v telefonu, a nabídne Zkusit odeslat znovu.

<a id="novy-symbol-web2-src-components-sl-bocnimenu-astro"></a>
### Nový symbol mimo zmrazený inventář: `sl/BocniMenu.astro a sl/bocni-menu.mjs`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/components/sl/BocniMenu.astro:1–21` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `8744532d3aa9a6a1fa9eab5ba21a5e519b38d54c56b8ddeb40c8630fe2b97751`

Náhrada bočního menu Starlightu (20. 11. 2026): `menuCasti` z `bocni-menu.mjs` vybere z celého menu jen část webu, ve které čtenář je (Návody, Jak aplikace počítá, Pro vývojáře včetně `/dokumentace`); ostatní části zůstanou dole jako odkazy Jinde na webu. Menu se nahradí v datech stránky před uložením stavu rozbalení. Stránka mimo všechny části dostane celé menu beze změny.
