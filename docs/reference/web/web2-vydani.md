# Reference převzetí dokumentace a stránek vydání webu2

[Reference](../README.md) · [Datový průchod](../../technika/web2-vydani.md) · [Čtení stránek](../../uzivatel/vydani-web2.md)

20 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.34.0; nezměněné helpery zachovávají své datované důkazy. Nové anonymní pořadí se nepovažuje za novou identitu události. Skutečný render, telefon a veřejné nasazení tím nejsou potvrzené. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/data/vydani.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `7e4e0bbcaec40fcc5ec2e7faeac83604ebcb1a72644b28f1185604fb57f0d578`, 53 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Soubor má 62 řádků. `vyberSestavy` dostává navíc `jakoWww: NAVRH_NA_WWW`. Nový export `PRAZDNE` říká, že převzatý seznam vydání chybí nebo neobsahuje žádnou sestavu; `POSLEDNI` a `KOMPATIBILITA` pak mají hodnotu `null`. Nový export `TEXT_BEZ_SESTAVY` je společný text stránek Vydání, Co s čím funguje a Používám pro tento prázdný stav: věta, že žádná sestava ještě nevyšla a že se tu sama objeví, jakmile vyjde první (co je v ní nového, verze všech částí a pořadí aktualizace). Od revize webu `e9c0247` (9. 12. 2026) je převzatý seznam vydání z tagu `sestava-1.0.0` a obsahuje Sestavu 1.0.0 (vydaná 8. 12. 2026), takže prázdný stav s převzatými daty nenastává. Podle komentáře se zástupná data ukážou jen s vypnutým přepínačem v náhledu.

<a id="symbol-aaf57c5576105189"></a>
### `stavVerze` (vyřazená jednotka)

**ID:** `SYMBOL-aaf57c5576105189` · **Poslední poloha:** `Web-GlucoBite/web2/src/data/vydani.ts:37` (revize webu `10d4cd9a9`) · **Jméno:** `stavVerze`

Funkci commit `e514ef6` (20. 11. 2026, schéma 2 sestav) odebral. Data sestav a kompatibility vybírá `vyberSestavy` z `vydani-schema.mjs`; chybějící údaj podle komentáře zastaví sestavení, stav nevíme už neexistuje. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/src/data/zname-problemy.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `e22b9dd3edbe70553be41d67733c26fb7ba293c5d304421f8aa448631457d5cb`, 30 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-780460ef107adb2d"></a>
### `razeni`

**ID:** `SYMBOL-780460ef107adb2d` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.ts:21`

```typescript
(a: Problem, b: Problem) =>
```

Seřadí otevřené problémy podle významu oblasti a potom data.

**Vstupy, výsledek, účinky a meze:** Porovnává Problem a,b. Oblasti upozorneni a vypocty mají společnou váhu 0, data1, hodinky 2 a ostatni3. Rozdíl vah má přednost; při rovnosti porovná b.aktualizovano.localeCompare(a.aktualizovano), tedy sestupně jako text. Nepřevádí datum ani verzi na číselný čas a nesčítá závažnost. Používá OTEVRENE po filtru; důvěřuje vstupnímu schématu.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-7cd77ec87983c525"></a>
### `callback#1`

**ID:** `SYMBOL-7cd77ec87983c525` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.ts:23`

```typescript
(p) =>
```

Vybere neopravené problémy do otevřeného seznamu.

**Vstupy, výsledek, účinky a meze:** Vstup p z importovaného či zástupného pole; vrací p.stav!==opraveno. Otevřené proto zahrnují otevreny,obchazka i jakýkoli jiný neopraveno text. Událost WEB2-PROBLEMS-SELECT-OPEN; pak následuje sort(razeni). Vlastní validace povolených stavů zde není.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-2942ef32ae956262"></a>
### `callback#2`

**ID:** `SYMBOL-2942ef32ae956262` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.ts:24`

```typescript
(p) =>
```

Vybere opravené problémy do odděleného seznamu.

**Vstupy, výsledek, účinky a meze:** Vrací přesně p.stav===opraveno. Událost WEB2-PROBLEMS-SELECT-FIXED se použije před sestupným řazením dat; nemění původní objekt, filter vytvoří nové pole.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-97b435d7bdd8e9c8"></a>
### `callback#3`

**ID:** `SYMBOL-97b435d7bdd8e9c8` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.ts:24`

```typescript
(a, b) =>
```

Seřadí opravené problémy od nejnovějšího textového data.

**Vstupy, výsledek, účinky a meze:** Porovnává b.aktualizovano.localeCompare(a.aktualizovano), bez priority oblasti a bez parsování datumů. Událost WEB2-PROBLEMS-SORT-FIXED-DATE. Pro předpokládaný jednotný ISO formát odpovídá pořadí datumů; libovolný jiný formát se neověřuje.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-b70347cec828cda5"></a>
### `DULEZITE`

**ID:** `SYMBOL-b70347cec828cda5` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.ts:25`

```typescript
(p: Problem) =>
```

Rozhodne o zvýraznění problému týkajícího se upozornění nebo výpočtů.

**Vstupy, výsledek, účinky a meze:** Parametr Problem p; vrací přesnou shodu oblasti upozorneni nebo vypocty. Nezohledňuje stav či datum, neposuzuje medicínské riziko automatickou analýzou textu. Šablona otevřeného problému podle boolean přidá třídu a varovný štítek.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/src/pages/vydani.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `50f2acd354ce964bdb67025dc6c9966d7ec9b77020e110e87e7fce7c37fac010`, 32 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

**Současný kód** (revize webu `9a19500`): Soubor má 33 řádků. Při prázdném `VYDANI` stránka místo seznamu karet ukáže `TEXT_BEZ_SESTAVY`; seznam se vykreslí jen při aspoň jedné sestavě. Odkazy na kompatibilitu a známé problémy zůstávají.

<a id="symbol-9b52a11f729a9f6a"></a>
### `callback#1`

**ID:** `SYMBOL-9b52a11f729a9f6a` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani.astro:19`

```python
(v) =>
```

Vytvoří jednu kartu v seznamu vydání.

**Vstupy, výsledek, účinky a meze:** Vstup v z VYDANI při sestavení. Odkaz vede na /vydani/v.verze, obsahuje datum, části, StitkyVydani a shrnutí. Pořadí je pořadí vstupního pole; tato šablona sama nesortuje. Nad seznamem může být zástupné označení podle ZASTUPNE. Událost WEB2-RELEASE-LIST-CARD; žádný update aplikace ani síťová kontrola vydání se nespouští.

**Současný kód** (HEAD webu `8d61f7d`): Karta má nadpis `nadpisSestavy(v)` (Sestava X.Y.Z — název) a části přes `castiTextem(v)` v pořadí aktualizace.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-2ac371ec122c16b2"></a>
### `callback#1.callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-2ac371ec122c16b2` · **Poslední poloha:** `Web-GlucoBite/web2/src/pages/vydani.astro:21` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1.callback#1`

Callback commit `e514ef6` (20. 11. 2026, schéma 2 sestav) odebral; text částí skládá `castiTextem` v `data/vydani.ts`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/src/pages/vydani/[verze].astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `3b7c6b12ab344680a6569da402d32afc21156d46c2b42dbe88bd008ce39dfa01`, 49 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi webu `9a19500` je soubor beze změny; `getStaticPaths` tvoří stránky jen z `VYDANI`, takže dokud nevyšla žádná sestava, žádná stránka sestavy nevznikne.

<a id="symbol-f12e7947aecd9800"></a>
### `getStaticPaths`

**ID:** `SYMBOL-f12e7947aecd9800` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:11`

```python
function getStaticPaths()
```

Předá Astro cestu a data každého vydání pro statické sestavení detailu.

**Vstupy, výsledek, účinky a meze:** Bez vlastních parametrů mapuje současné VYDANI. Vrací pole {params:{verze:v.verze},props:{v}}; verzi nepřepočítává ani nezjišťuje z HTTP. Chybějící/duplicitní/neplatný text nevaliduje. Vstup musí splnit kontrakt dat pro Astro; stránka pak používá Astro.props.v. Volá sestavovací mechanismus Astro, v této dokumentaci byl přečten zdroj bez buildu.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-dd10e293bd41127a"></a>
### `getStaticPaths.callback#1`

**ID:** `SYMBOL-dd10e293bd41127a` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:12`

```python
(v) =>
```

Sestaví jeden parametr a props statické stránky vydání.

**Vstupy, výsledek, účinky a meze:** Parametr v je záznam vydání; vrací verze do params a stejný objekt v do props. Událost WEB2-RELEASE-DETAIL-STATIC-PATH. Neprovádí kopii ani ověření původu záznamu.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-7e445c63028a9fe0"></a>
### `callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-7e445c63028a9fe0` · **Poslední poloha:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:25` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1`

Callback commit `e514ef6` (20. 11. 2026, schéma 2 sestav) odebral; verze částí vypisuje nový callback přes `PORADI` (ř. 31) v pořadí server, dohled, aplikace, widget, ciferník. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-5a1ae552450c4a28"></a>
### `callback#2`

**ID:** `SYMBOL-5a1ae552450c4a28` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:35`

```python
(c) =>
```

Vypíše jeden krok pořadí aktualizace z dat vydání.

**Vstupy, výsledek, účinky a meze:** Přebírá c z poradi_aktualizace a vloží CASTI[c] nebo c do ol. Událost WEB2-RELEASE-DETAIL-UPDATE-ORDER. Sama nic neaktualizuje a nevynucuje předepsané pořadí procesu.

**Současný kód** (HEAD webu `8d61f7d`): Krok pořadí aktualizace je na ř. 35 a vypisuje `CASTI[c]` bez náhradního klíče.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-737e5625b8818e1b"></a>
### `callback#3`

**ID:** `SYMBOL-737e5625b8818e1b` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:40`

```python
(z) =>
```

Vloží jednu textovou změnu do detailu vydání.

**Vstupy, výsledek, účinky a meze:** Parametr z ze zmeny se zobrazí v li. Událost WEB2-RELEASE-DETAIL-CHANGE je šablonové vykreslení dodaného textu, ne import changelogu za běhu.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-e542f96aa184f7f0"></a>
### `callback#4`

**ID:** `SYMBOL-e542f96aa184f7f0` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/[verze].astro:43`

```python
(z) =>
```

Vypíše jeden známý problém přiložený k danému vydání.

**Vstupy, výsledek, účinky a meze:** Parametr z ze zname_problemy se vloží do li. Událost WEB2-RELEASE-DETAIL-KNOWN-PROBLEM; při prázdném poli okolní šablona místo seznamu ukáže text Žádné známé. To je obsah konkrétního datasetu, ne nezávislé ověření absence vad.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/src/pages/vydani/kompatibilita.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `d14abfac43aff64d715eccfb93c8dd2b43e4c4505a17cfffebccd94f9d79c889`, 34 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

**Současný kód** (revize webu `9a19500`): Soubor má 37 řádků. Bez sestavy nebo bez kompatibility je `radky` prázdné pole a stránka místo tabulky ukáže `TEXT_BEZ_SESTAVY` s větou „Tabulka, co s čím funguje, přibude s ní.“ Dva závěrečné odstavce (aplikaci aktualizovat až po serveru, upozornění se kvůli číslu verze nevypnou) se ukazují vždy, i bez sestavy.

<a id="symbol-9a29267d8f4e757a"></a>
### `callback#1`

**ID:** `SYMBOL-9a29267d8f4e757a` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/kompatibilita.astro:10`

```python
(druh) =>
```

Připraví řádky pro dvě podporované skupiny komponent.

**Vstupy, výsledek, účinky a meze:** Přebírá druh z pevného pole aplikace,widget, volá Object.entries(KOMPATIBILITA[druh]) a vnořený map. FlatMap spojí všechny řádky v tomto pořadí. Událost WEB2-COMPATIBILITY-FLATTEN-GROUP. Nedoplňuje neznámé verze ani neřadí číselné verze.

**Současný kód** (HEAD webu `8d61f7d`): Řádky se skládají na ř. 10 z `DRUHY` (dohled, aplikace, widget, ciferník) místo pevné dvojice aplikace a widget.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-0db395d50b8502e2"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-0db395d50b8502e2` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/kompatibilita.astro:10`

```python
([verze, k]) =>
```

Sestaví jeden objekt řádku kompatibility.

**Vstupy, výsledek, účinky a meze:** Z [verze,k] vrátí {druh,verze,...k}. Pole z k se rozbalí až poslední, takže chybný import s vlastním druh či verze je může přepsat. Událost WEB2-COMPATIBILITY-ROW-DATA důvěřuje deklarovanému JSON kontraktu; TypeScript typ ho za běhu neověří.

**Současný kód** (HEAD webu `8d61f7d`): Vnořený callback je na témže ř. 10; tělo `{ druh, verze, ...k }` se nezměnilo.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

<a id="symbol-8f5de6ec671a5b05"></a>
### `callback#2`

**ID:** `SYMBOL-8f5de6ec671a5b05` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/kompatibilita.astro:25`

```python
(r) =>
```

Vytvoří viditelný řádek tabulky kompatibility.

**Vstupy, výsledek, účinky a meze:** Vstup r obsahuje skupinu, verzi, server_min,stav,omezeni. Zobrazí lidský DRUH, minimální server s ≥ nebo otazník, text stavu podle matice s fallbackem nevime a omezení nebo pomlčku. Událost WEB2-COMPATIBILITY-RENDER-ROW neblokuje funkce aplikace. Zobrazená hodnota je datový záznam, nikoli právě provedená zkouška kompatibility.

**Současný kód** (HEAD webu `8d61f7d`): Řádek ukazuje část s velkým písmenem (`CASTI`), verzi, `≥ server_min` vždy a stav s ikonou `IKONY_STAVU`; záložní stav nevíme ani otazník v kódu nejsou.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/src/pages/vydani/zname-problemy.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `cd59e0183f37e9ad3d08c154d0dbb6e284d9dbd1e51c0e68a0c6b7f8d643b1f1`, 87 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-4e142109c879c3e6"></a>
### `callback#1`

**ID:** `SYMBOL-4e142109c879c3e6` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/zname-problemy.astro:46`

```typescript
(p) =>
```

Vykreslí otevřený problém s jeho dopadem a případnou obcházkou.

**Vstupy, výsledek, účinky a meze:** Parametr p z OTEVRENE vytvoří li s id=p.id, případným zvýrazněním DULEZITE, oblastí, stavem a verzí. Text obsahuje koho se týká, co se děje a při pravdivém jak_obejit také obcházku. P.github!==null přidá GitHub komponentu s /issues/hodnota; validity čísla se zde neověřuje. Událost WEB2-PROBLEMS-OPEN-CARD. Při prázdném seznamu okolí vypíše Žádný známý otevřený problém, což není provedený audit aplikace.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

<a id="symbol-89b5bbb8d01f2199"></a>
### `callback#2`

**ID:** `SYMBOL-89b5bbb8d01f2199` · **Umístění:** `Web-GlucoBite/web2/src/pages/vydani/zname-problemy.astro:72`

```typescript
(p) =>
```

Vypíše stručný již opravený problém v rozbalovacím seznamu.

**Vstupy, výsledek, účinky a meze:** Parametr p z OPRAVENE vytvoří id a titulek a text verze opravy. Událost WEB2-PROBLEMS-FIXED-CARD. Details se zobrazí pouze při neprázdném poli; callback nevytváří opravu ani neověřuje její nasazení.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/components/StitkyVydani.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `99330280d567db580b1ea3914bd0a4509631b96b31b57d4facdf5e3d8a246b6d`, 9 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-382c06f946985836"></a>
### `callback#1`

**ID:** `SYMBOL-382c06f946985836` · **Umístění:** `Web-GlucoBite/web2/src/components/StitkyVydani.astro:8`

```python
(s) =>
```

Zobrazí jeden štítek důležité změny vydání.

**Vstupy, výsledek, účinky a meze:** Vstup s z props.stitky se vloží do třídy gb-stitek-s a textu STITKY[s]. Rodičovský odstavec je jen pro neprázdné pole. Událost WEB2-RELEASE-LABEL-RENDER; očekávají se meni-vypocty,meni-alarmy,bezpecnostni. Neznámý runtime řetězec nemá výslovný fallback textu; TypeScript union sám JSON nekontroluje. Volají seznam a detail vydání.

**Souvislosti:** [Původ, pořadí a meze dat](../../technika/web2-vydani.md), [přesné ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Nové symboly mimo zmrazený inventář (HEAD webu `8d61f7d`)

Soubory nemají identitu ve zmrazeném inventáři ani záznam v registrech symbolů; většina přibyla po revizi `10d4cd9a9` (dávka U-26b, 25. 11. 2026). Karty jen popisují kód na HEAD webu `8d61f7d`.

<a id="novy-symbol-web2-src-data-vydani-schema-mjs"></a>
### Nový symbol mimo zmrazený inventář: `vydani-schema.mjs`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/data/vydani-schema.mjs:1–96` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `393a64a532415929a1dc73f3b345c07de926aef2afc80e53b2012a4888e42732`

Pravidla schématu 2 dat o sestavách (20. 11. 2026): pořadí částí server, dohled, aplikace, widget, ciferník (`PORADI_CASTI`), části s řádky kompatibility (`DRUHY_KOMPATIBILITY`), štítky a tři stavy kompatibility. `overSestavy` vrací seznam chyb; `vyberSestavy` vybere převzatá data, nebo v náhledu zástupná, a vyhodí chybu (sestavení skončí), když data neodpovídají schématu, když je převzatý jen jeden ze dvou souborů nebo když v produkci chybí skutečné sestavy.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Soubor má 100 řádků. `vyberSestavy` (ř. 85) má pátý vstup `jakoWww` (výchozí `false`) a ve výsledku pole `prazdne`. Bez skutečné sestavy v produkci nebo s `jakoWww` vrátí prázdný stav (`zastupne: false`, `prazdne: true`, prázdné `vydani`, `kompatibilita` `null`); produkce bez sestav už chybou nekončí. Zástupná data vrací jen náhled s vypnutým `jakoWww`. Chybou dál končí data mimo schéma i jen jeden převzatý soubor.
