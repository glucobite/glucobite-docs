# Reference nových stránek a událostí webu 2

[Reference](../README.md) · [Mapa a průvodce](../../technika/web2-navigace.md) · [Čtenářský postup](../../uzivatel/web2-pruvodce.md) · [Funkce](../../technika/web2-funkce.md)

13 aktuálních významových karet. Dotčené položky mají přezkum pracovního obsahu označeného v changelogu až 0.37.0; ostatní části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/scripts/kontrola-dist.mjs`

<a id="symbol-9083872ddbc465a6"></a>
### `zkontroluj.callback#7`

**ID:** `SYMBOL-9083872ddbc465a6` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:242`

```javascript
(v) =>
```

Vyhodnotí výjimku z pravidla odkazu do středu jiné stránky.

**Vstupy, výsledek, účinky a meze:** Událost WEB 2-DIST-ALLOW-CROSSPAGE-ANCHOR testuje regex výjimky na proměnné href získané z atributů odkazu. Some ukončí první shoda. Pevné výjimky připouštějí přesné /#novinky a /#priklad, případně prefixy /slovnicek# a /vydani/zname-problemy#. Odpovídající marker data-menu se posuzuje před tímto some. Neověřuje cílové ID ani oprávnění; query či .html mohou shodu výjimky změnit.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/Pruvodce.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `fdc49d3cf09f42a58cc2ed1c94a0308182c7ab393944798a3b87634b5d51b74c`, 100 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-1ab71f7505490b57"></a>
### `popis`

**ID:** `SYMBOL-1ab71f7505490b57` · **Umístění:** `Web-GlucoBite/web2/src/components/Pruvodce.astro:23`

```typescript
(c: string) =>
```

Vrátí samostatný popis knihy pro kartu Další nebo Zpět.

**Vstupy, výsledek, účinky a meze:** Přesnou cestu `c` vyhledá v místním objektu `KNIHA` a vrátí objekt nebo `undefined`. Popis je nezávislý na skupinách menu; na revizi `8d61f7d` má `KNIHA` tři záznamy: Co to je, Nový uživatel: návody, Stávající uživatel (na revizi `10d4cd9a9` mezi nimi byla i Je to pro mě). Funkce sama znovu nefiltruje viditelnost. Kroky a knihy se filtrují před výpočtem dalšího/zpětného odkazu; případné budoucí částečné schválení má vlastní hraniční scénáře.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/VKostce.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `88ef213cb82c99d5134585e722997f0ce6aa76e32264ed865e6d17571ca5617d`, 20 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-34f3806e64ea7b21"></a>
### `callback#1`

**ID:** `SYMBOL-34f3806e64ea7b21` · **Umístění:** `Web-GlucoBite/web2/src/components/VKostce.astro:15`

```typescript
([kotva, text]) =>
```

Vytvoří odkaz jedné kapitoly ve shrnutí.

**Vstupy, výsledek, účinky a meze:** Událost WEB 2-SUMMARY-RENDER-CHAPTER: z [kotva,text] vznikne href #kotva a text. Žádná kontrola existence ID se v komponentě nekoná. Je to navigace uvnitř téže stránky, nikoli otevření detailu nebo změna nastavení; šablona source-only.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/pages/co-to-je.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `09815ea55d316b1aee2d1c5ae417c337bc3c873d51dbcf7b7423d1e6fd7f7a84`, 277 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-6244005ae9497401"></a>
### `callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-6244005ae9497401` · **Poslední poloha:** `Web-GlucoBite/web2/src/pages/co-to-je.astro:64` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1`

Seznam `casti` a jeho callback commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; části a číslovaný postup jsou v jednom pevném seznamu kapitoly Jak to funguje. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-d2c6c6fa4e07085f"></a>
### `callback#2`

**ID:** `SYMBOL-d2c6c6fa4e07085f` · **Umístění:** `Web-GlucoBite/web2/src/pages/co-to-je.astro:164`

```typescript
(s) =>
```

Vytvoří kartu jedné funkční oblasti s rozbalením podrobností.

**Vstupy, výsledek, účinky a meze:** Událost WEB 2-WHAT-RENDER-FEATURE-CHAPTER z `s,i` vytvoří `article` s ID, titulkem a ukázkou z `UKAZKA[s.id]`. Vnitřní zavřené `details` mají dva přepínané popisky; uvnitř jsou `Dlazdice`, neprázdné meze `nedela`, při `info===ai` další vysvětlení a jen u první oblasti syntetický placeholder snímku. Ukázka může chybět při neznámém ID. Nativní stav rozbalení ani CSS nejsou výpočtem dostupnosti funkce.

**Současný kód** (HEAD webu `8d61f7d`): Callback má jen parametr `s` (ř. 164–169): vytvoří `article` s ID oblasti, titulkem s ikonou a jednou větou ukázky z `UKAZKA`. Rozbalení, dlaždice, meze, vysvětlení AI ani zástupný snímek v něm nejsou; úplný seznam je na `/co-umi`.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-77e43aa1dfbad510"></a>
### `main.what_is`

**ID:** `SYMBOL-77e43aa1dfbad510` · **Umístění:** `Web-GlucoBite/web2/src/pages/co-to-je.astro:1`

```typescript
main.what_is (own markup, props and build data)
```

Vysvětlí systém a nabídne osm karet oblastí s volitelnými podrobnostmi.

**Vstupy, výsledek, účinky a meze:** Metadata `/co-to-je` mají stav návrhu. Statické `UKAZKA` dodávají osmi oblastem ikonu a krátký příklad. Každá oblast je nyní článek s titulkem a ukázkou; vnitřní původně zavřené `details.gb-zobrazit` obsahují dlaždice, meze a případně další vysvětlení AI. Přepínané texty jsou Zobrazit víc a Skrýt. CSS s `:has` žádá, aby otevřená karta zabírala celou šířku mřížky. Žádné automatické desktopové otevření ani vlastní listener oblastí zde není. Stránka neověřuje podporu hardware či funkčnost popsaných schopností. Hodinkový záznam casti a odstavec toku dat nově popisují také čas od poslední rychlé dávky, ciferník s grafem a poslední tři hodiny. Jde o změnu pevných textů; obě mapovací těla, režim dostupnosti a podmínky kompozice zůstávají stejné.

**Současný kód** (HEAD webu `8d61f7d`): Stránka spojuje dřívější Co to je a zrušenou Je to pro vás: kapitoly Jak to funguje (ilustrace celku, oficiální aplikace senzoru, Syai přes Health Connect v témže telefonu), GlucoBite a oficiální aplikace senzoru (doplněk, ne náhrada; experimentální aplikace ve vývoji), Z čeho se projekt skládá (dva veřejné repozitáře na GitHubu), Co umí (osm karet s ukázkou bez rozbalení), tlačítko na úplný seznam `/co-umi`, Kolik to stojí (`Milniky`, `InfoServer`), Na co se můžete spolehnout (alarmy, výpadek) a Kam dál. Komponenty `Dlazdice`, `InfoAi` ani `SyntetickySnimek` nevkládá.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/pages/pouzivam.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `7078a196dddd66f78845e8ee40db5c9c405ca8c3fe4c79061974c21a1c8c504a`, 104 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-82a6cd835bdb7d7f"></a>
### `callback#1`

**ID:** `SYMBOL-82a6cd835bdb7d7f` · **Umístění:** `Web-GlucoBite/web2/src/pages/pouzivam.astro:37`

```typescript
(k) =>
```

Vybere dostupné návody údržby do uživatelského rozcestníku.

**Vstupy, výsledek, účinky a meze:** Událost WEB 2-HUB-FILTER-MAINTENANCE bere k a vrací viditelna(k.cesta); zachová pořadí aktualizace, zálohy/obnova, každý den, alarmy. Do 1. 12. 2026 je produkce odfiltrovala všechny; na revizi webu `9a19500` má všech 17 cílů stav navrh a se zapnutým přepínačem `NAVRH_NA_WWW` je produkce ukazuje. Neověřuje provedenou zálohu ani verzi aplikace.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-e6986f98c1177188"></a>
### `callback#2` (vyřazená jednotka)

**ID:** `SYMBOL-e6986f98c1177188` · **Poslední poloha:** `Web-GlucoBite/web2/src/pages/pouzivam.astro:38` (revize webu `10d4cd9a9`) · **Jméno:** `callback#2`

Callback commit `e514ef6` (20. 11. 2026, schéma 2 sestav) odebral; verze částí vypisuje `castiTextem` z `data/vydani.ts` v pořadí aktualizace. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-1ad52689c0cf3319"></a>
### `callback#3`

**ID:** `SYMBOL-1ad52689c0cf3319` · **Umístění:** `Web-GlucoBite/web2/src/pages/pouzivam.astro:70`

```typescript
(p) =>
```

Vytvoří stručný řádek jednoho ze tří prvních otevřených problémů.

**Vstupy, výsledek, účinky a meze:** Událost WEB 2-HUB-RENDER-TOP-PROBLEM: p dodá titulek, stav přes STAVY a koho_se_tyka; DULEZITE rozhodne ikonu varování. Tato mapovací větev nic neřadí, neověřuje výskyt u návštěvníka a problém neřeší. Vyčerpávající podrobnosti jsou na stránce známých problémů.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-7b7230371be8ec41"></a>
### `main.user_hub`

**ID:** `SYMBOL-7b7230371be8ec41` · **Umístění:** `Web-GlucoBite/web2/src/pages/pouzivam.astro:1`

```typescript
main.user_hub (own markup, props and build data)
```

Nabídne uživateli společný rozcestník vydání, problémů a údržby.

**Vstupy, výsledek, účinky a meze:** Metadata /pouzivam mají navrh. POSLEDNI a OTEVRENE přebírá ze stejných již popsaných datových modulů jako vydání/problémy; top je slice(0,3) bez nového řazení. Udržbových sedm cílů filtruje viditelna; sekce zmizí při prázdném poli. Příznaky ZASTUPNE označují ukázková data, nikoli skutečně instalovanou verzi. Řešení potíží má zvláštní podmínku viditelnosti a odkaz na novinky závisí na režimu. Žádný online version check, updater, záloha nebo issue se zde nespouští. Aktuální centrální název je Stávající uživatel a odkaz na pomoc používá Otázky a kontakt; samotné získání vydání, problémů a údržby se tím nemění. Popisek údržbové karty Aktualizace nyní jmenuje i ciferník vedle serveru, aplikace a widgetu. Cesta /navody/aktualizace a filtr viditelnosti zůstávají stejné; nový popisek neznamená nový updater ani důkaz provedené aktualizace.

**Současný kód** (HEAD webu `8d61f7d`): Karta posledního vydání má nadpis `nadpisSestavy` a části přes `castiTextem`, pod ní pořadí aktualizace; větev bez vydání není. Známé problémy podle převzaté dokumentace (`sadaJednou`) odkazují na `/vydani/zname-problemy`. Údržba má navíc kontrolu serveru, aktualizaci hodinek, výměnu telefonu, zapomenuté heslo, zálohu klíčů, časté otázky a ukončení; stěhování serveru má štítek ověřeno ve zkušebním prostředí. Na revizi `acd4e90` (1. 12. 2026) má pole `udrzba` 17 cílů (na `0930da5` 14): za kontrolou serveru přibyly výpadek proudu a restart, údržba serveru a bezpečnost serveru, tedy stránky z bočního menu „Server běží: kontrola a údržba“ (výpadek a údržbu má i horní menu Stávající uživatel). Na revizi `9a19500` (1. 12. 2026) má soubor 112 řádků a větev bez vydání: dokud nevyšla žádná sestava, ukáže místo karty posledního vydání text `TEXT_BEZ_SESTAVY`.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/stranky.ts`

## Modul `Web-GlucoBite/web2/src/components/Milniky.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `dcaff74586be4d19f81261b0a6910caf08f3102965170808fb8e16b5ac828637`, 32 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-ccd6e292631e74e1"></a>
### `main.milestones`

**ID:** `SYMBOL-ccd6e292631e74e1` · **Umístění:** `Web-GlucoBite/web2/src/components/Milniky.astro:1`

```typescript
main.milestones (own markup, props and build data)
```

Zobrazí pět orientačních milníků od začátku k provozu.

**Vstupy, výsledek, účinky a meze:** Props vodorovne defaultfalse přidává třídu gb-milniky-vodorovne jen při true. Pevné li tvoří Start, server, sestavení aplikace, propojení a zkouška, cíl. Úvod požaduje vodorovnou variantu, `/co-to-je` běžnou (na revizi `10d4cd9a9` běžnou vkládala Je to pro mě); CSS přepne vodorovnou až od 900 px. Neexistuje uložené splnění, výpočet času ani kalkulace ceny, připojení serveru nebo test alarmu. Veřejný repozitář text milníků nezmiňuje; u aplikace uvádí jen, že kód je zdarma (kód GlucoBite je v repozitářích na GitHubu).

**Současný kód** (HEAD webu `8d61f7d`): Přibyl prop `kratce` (výchozí false; úvod ho zapíná) se zaokrouhlenými náklady. Milníky mají ikony. U serveru je jednorázový čas 4–8 hodin a cena: Raspberry Pi 3 B+ jako minimum, doporučené mini PC, nebo pronajatý server (VPS) a doména; plná varianta odkazuje na Kde provozovat server. U aplikace jsou 3–6 hodiny, sestavení na počítači s Windows a odkaz na stránku o ověřování vývojářů Androidu. Štítek odhadu ani dřívější 2–4 hodiny v kódu nejsou. Komponentu vkládají `/` a `/co-to-je`. Jde o redakční text, ne výpočet.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/pages/je-to-pro-me.astro`

**Dokumentovaný stav:** na revizi webu `8d61f7d` (25. 11. 2026) soubor není, odebral ho commit `5c05caa`. Karty jsou vyřazené jednotky s poslední polohou na revizi `10d4cd9a9`.

<a id="symbol-cff2b04d53db678d"></a>
### `main.decision` (vyřazená jednotka)

**ID:** `SYMBOL-cff2b04d53db678d` · **Poslední poloha:** `Web-GlucoBite/web2/src/pages/je-to-pro-me.astro:1` (revize webu `10d4cd9a9`) · **Jméno:** `main.decision`

Stránku commit `5c05caa` (18. 11. 2026) přejmenoval na `/je-to-pro-vas` a commit `a85bfd9` (19. 11. 2026) ji zrušil; obsah je na úvodu (Je to pro vás?) a na `/co-to-je` (`#cesta`, `#naklady`, `#verit`). Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/pages/pomoc.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `efe336a77fd98f02dd62e89b0292e31f82ce23fc3348d12a05b02dcf80989e23`, 100 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-ca963af842f0bd95"></a>
### `main.help`

**ID:** `SYMBOL-ca963af842f0bd95` · **Umístění:** `Web-GlucoBite/web2/src/pages/pomoc.astro:1`

```typescript
main.help (own markup, props and build data)
```

Spojí časté otázky, hlášení chyby, pravidla komunity a kontakt.

**Vstupy, výsledek, účinky a meze:** Metadata /pomoc jsou návrh a viditelný titulek zní Kde hledat pomoc. Místní obsah odkazuje na FAQ, běžné a bezpečnostní hlášení chyby, pravidla komunity a e-mail. Otazky bez omezení uvod vypíše všech čtrnáct odpovědí. Úvod odlišuje pomoc návštěvníkovi od pomoci projektu, pro kterou vede do O projektu. GitHub má při prázdné konfiguraci zástupnou větev. Stránka neodesílá formulář ani nevytváří ticket; text nedokládá hotovou veřejnou komunitu, podporu či právní schválení.

**Současný kód** (HEAD webu `8d61f7d`): Titulek je Kde hledat pomoc, když vám něco nefunguje. Sekce Kde hledat pomoc, bod po bodu: návody, hotové odpovědi, dva pomocníci s AI (pomocník webu a návod pro ChatGPT), fórum s přihlášením přes Google, hlášení chyby a e-mail (`#kontakt`), kam míří i hlášení z aplikace a návodů. Bezpečnostní chybu (zranitelnost) stránka žádá poslat soukromě přes GitHub, záložka Security → Report a vulnerability, a když to nejde, e-mailem. Stavové štítky (zkušební, v přípravě) ani text o verzi aplikace v kódu nejsou. Na revizi `acd4e90` (1. 12. 2026) je za bodem o návodech bod Podle toho, co se děje, s devíti odkazy podle situace, například „Upozornění v noci nepřišlo“, „Server neodpovídá“, „Účet je deaktivovaný“ a „Výpadek proudu“.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Nové symboly mimo zmrazený inventář (HEAD webu `8d61f7d`)

Soubory nemají identitu ve zmrazeném inventáři ani záznam v registrech symbolů; většina přibyla po revizi `10d4cd9a9` (dávka U-26b, 25. 11. 2026). Karty jen popisují kód na HEAD webu `8d61f7d`.

<a id="novy-symbol-web2-src-pages-podporovana-zarizeni-astro"></a>
### Nový symbol mimo zmrazený inventář: `podporovana-zarizeni.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/pages/podporovana-zarizeni.astro:1–130` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `556dfc153d5812f30a4bbba5422ca8bcff60d7b8c4e6dce7ea9466c05637d250`

Stránka `/podporovana-zarizeni` (19. 11. 2026) je podle komentáře jediné místo se seznamem podporovaných zařízení; ostatní stránky sem odkazují. Šest skupin tabulek: telefon (Android 8.0 a novější, jiné značky a levnější Samsung řady A nevyzkoušené, iPhone zatím ne), senzory, inzulin a pera, hodinky (počet modelů Garmin se počítá z převzaté matice `hodinky-garmin.json`), server a počítač na sestavení. Rozbalení `#jine-znacky` vysvětluje spořiče baterie jiných značek, odkazuje na krok Upozornění a běh na pozadí v návodu k aplikaci, na anglické komunitní návody k nastavení baterie po značkách (tabulka značek s odkazy) a na zkoušku alarmu první noc. Dál vkládá `InfoIphone`, `InfoSenzory`, `InfoInzulin` a `InfoNositelne` v rozbaleních `#iphone`, `#vic-senzory`, `#vic-inzulin` a `#vic-nositelne`. Údaje jsou redakční text podle komentáře ověřený 19. 11. 2026, ne zkouška konkrétního telefonu. Na revizi `acd4e90` (1. 12. 2026) řádek Google Pixel uvádí, že Pixel zatím nebyl zkoušený, a odkazuje na výjimku z optimalizace baterie a zkoušku upozornění. Rozbalení `#jine-znacky` jmenuje tipy v aplikaci pro Xiaomi / Redmi / POCO, Samsung, Huawei / Honor, Oppo / Realme / OnePlus a Vivo. Údaj 3–6 hodin platí jen pro první sestavení aplikace; server, propojení a zkouška se počítají zvlášť.

<a id="novy-symbol-web2-src-pages-podporovana-zarizeni-hodinky-astro"></a>
### Nový symbol mimo zmrazený inventář: `podporovana-zarizeni/hodinky.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/pages/podporovana-zarizeni/hodinky.astro:1–119` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `0a525b1f83916642dc610354502e3db78b876f379a25b8c4ed53d63bb215462a`

Stránka o hodinkách Garmin se 19. 11. 2026 přestěhovala z `/hodinky` na `/podporovana-zarizeni/hodinky`. Tabulky skládá z převzaté matice (`data/hodinky.ts`), čísla ani stavy nejsou psané ručně. Kapitoly: hodinky po řadách, na kterých nefungují, novější neověřené modely, jak se to zkoušelo a co dál; jako jediná stránka na HEAD vkládá `VKostce`. Podle komentáře je testováno v simulátoru a na zápěstí jen pár modelů a widget ani ciferník samy neupozorňují.

<a id="novy-symbol-web2-src-pages-pro-rodice-astro"></a>
### Nový symbol mimo zmrazený inventář: `pro-rodice.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/pages/pro-rodice.astro:1–177` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `790a6e4bf801bcfc9930160192cdc830ab7ad3eeeda654fdfb55413876f9931f`

Stránka `/pro-rodice` (20. 11. 2026, stav návrh) žádá rodiče dětí s cukrovkou o podněty k rodičovské verzi. Podle komentáře rodičovská verze neexistuje, stránka nic neslibuje ani neuvádí termín. Kapitoly: Proč zatím ne, Co si zatím myslím a na co se ptám, Každý věk je jiný (ikony dítěte podle věku), Napište, co by aplikace pro rodinu měla umět (připravený e-mail na kontaktní adresu webu nebo fórum) a Co jde už teď (odkaz na návod `/navody/rodice`). Styly `pro-rodice.css`. Na revizi `acd4e90` (1. 12. 2026) je pod úvodem shrnutí Jak je to dnes v kostce. Dítě má na serveru vlastní účet z pozvánky. Správce serveru jeho glykémie v GlucoBite nevidí, dohledové centrum ukazuje jen, jestli tečou data. Upozornění GlucoBite zazní v telefonu dítěte a hodnoty a alarmy dítěte má rodič v aplikaci výrobce senzoru. Přihlášení na účet dítěte i v telefonu rodiče uvádí Co jde už teď jako zatím neověřené.

<a id="novy-symbol-web2-src-pages-ai-modely-astro"></a>
### Nový symbol mimo zmrazený inventář: `ai-modely.astro a sekce/AiModely.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/pages/ai-modely.astro:1–17` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `ccec9377b6a0d34e7ee6980759a3018a14fd428d069cdb2c9a976afab31e54ca`

Stránka `/ai-modely` (19. 11. 2026) vkládá `sekce/AiModely.astro`, podle komentáře jediné hlavní místo webu o vlastních AI modelech GlucoBite. Sekce popisuje tři modely ve vývoji, co blokuje a jak to chceme udělat; v aplikaci zatím žádný model není. Oddíl `#darovani` vysvětluje dobrovolné darování dat (náhled před odesláním, dokumenty k darování v aplikaci) a v položce `#otisk` uvádí otisk SHA-256 klíče příjemce „hlavni“ s datem platnosti 10. 11. 2026; hodnota otisku se tu neopisuje. Tlačítko vede na postup darování v návodu k aplikaci. Bez slibu léčby nebo předpovědi.


## Zachované cíle starších odkazů

<a id="symbol-2bcc74288711773f"></a>
<a id="symbol-b850ce04e96bf636"></a>
<a id="symbol-82f8b96d2b5d20d0"></a>

Tyto události či funkce nejsou součástí nynější implementace. [Současné menu](web2-menu.md) a [navigační kontext](../../technika/web2-navigace.md) popisují platný stav; dřívější těla a důkazy zůstávají v interní historii.
