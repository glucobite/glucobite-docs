# Reference průvodních stránek webu 2

[Reference](../README.md) · [Požadavky a FAQ](../../technika/web2-pruvodni.md) · [Čtenářský postup](../../uzivatel/web2-zacinam-a-faq.md)

12 aktuálních významových karet. Dotčené položky mají přezkum pracovního obsahu označeného v changelogu až 0.37.0; ostatní části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/Karty.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `626300a67f1a856e9cf7c803d9db6e29876581c9dbe2936a65d6372d16883de7`, 27 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-48370a66ac7dbee4"></a>
### `callback#1`

**ID:** `SYMBOL-48370a66ac7dbee4` · **Umístění:** `Web-GlucoBite/web2/src/components/Karty.astro:8`

```typescript
(k) =>
```

Sestaví jednu obecnou kartu jako odkaz nebo obyčejný blok.

**Vstupy, výsledek, účinky a meze:** Parametr k z povinného pole karty. Pravdivá cesta vytvoří a s href, jinak div; v obou větvích vypíše titulek/text a podmíněnou ikonu/štítek. Událost WEB 2-CARD-RENDER-ITEM. Nemá validátor URL, zdravotní výpočet či vlastní posluchač. Text se vkládá textovými výrazy. Na revizi `8d61f7d` komponentu vkládají úvod (`/`) a uživatelský rozcestník (`/pouzivam`); na revizi `10d4cd9a9` ji vkládala i Je to pro mě. Jde o zdrojově posouzený JSX, nikoli skutečný render nebo potvrzený cíl HTTP.

**Souvislosti:** [Souvislosti průvodních stránek](../../technika/web2-pruvodni.md), [postup čtenáře](../../uzivatel/web2-zacinam-a-faq.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-pruvodni-20261023).

## Modul `Web-GlucoBite/web2/src/components/Otazky.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `e877e6164619e36e0c6cfc7b38aa2d20e537da657f3741f483f3f4ee6e992853`, 18 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-e6de6366a5bdd22d"></a>
### `callback#1`

**ID:** `SYMBOL-e6de6366a5bdd22d` · **Umístění:** `Web-GlucoBite/web2/src/components/Otazky.astro:6`

```typescript
(o) =>
```

Vybere otázku označenou pro zkrácený úvodní seznam.

**Vstupy, výsledek, účinky a meze:** Parametr o z OTAZKY vrací o.uvod, tedy běžnou pravdivost tohoto pole. Událost WEB 2-FAQ-FILTER-HOME. Filter se použije jen pokud props.uvod je pravdivé; jinak seznam odkazuje na původní celé pole. Filtr zachová původní pořadí a objekty, dnes čtyři z jedenácti. Původní frontmatter byl vykonaný s paměťovými props a skutečnými vlastními daty.

**Souvislosti:** [Souvislosti průvodních stránek](../../technika/web2-pruvodni.md), [postup čtenáře](../../uzivatel/web2-zacinam-a-faq.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-pruvodni-20261023).

<a id="symbol-43cd3af19a96ac5e"></a>
### `callback#2`

**ID:** `SYMBOL-43cd3af19a96ac5e` · **Umístění:** `Web-GlucoBite/web2/src/components/Otazky.astro:12`

```typescript
(o) =>
```

Vloží jednu otázku s rozbalitelnou textovou odpovědí.

**Vstupy, výsledek, účinky a meze:** Parametr o z vybraného seznamu se vloží do details/summary a p. Při odkaz přidá první prvek dvojice jako href a druhý jako popisek se šipkou; data nemají vlastní kontrolu skutečného síťového cíle. Událost WEB 2-FAQ-RENDER-ANSWER. Bez formuláře či skriptu, rozbalení je nativní HTML. Nevydává schválení odpovědi ani neodesílá obsah. JSX jen zdrojově ověřené.

**Současný kód** (HEAD webu `8d61f7d`): Otázka s polem `dulezite` dostane třídu `gb-otazka-dulezita` a tučnou první větu. Odpověď se dělí pomocnou funkcí `casti`; mezi části vloží odkaz `mailto` na kontaktní adresu webu. Odkaz s šipkou zůstává.

**Souvislosti:** [Souvislosti průvodních stránek](../../technika/web2-pruvodni.md), [postup čtenáře](../../uzivatel/web2-zacinam-a-faq.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-pruvodni-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/SCimFunguje.astro`

**Dokumentovaný stav:** na revizi webu `8d61f7d` (25. 11. 2026) soubor není, odebral ho commit `fabf09b`. Karty jsou vyřazené jednotky s poslední polohou na revizi `10d4cd9a9`.

<a id="symbol-3c80103a85d0f327"></a>
### `callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-3c80103a85d0f327` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/SCimFunguje.astro:16` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1`

Soubor commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; zařízení jsou jen na `/podporovana-zarizeni`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-69e8c36390cddd93"></a>
### `callback#1.callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-69e8c36390cddd93` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/SCimFunguje.astro:20` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1.callback#1`

Soubor commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; zařízení jsou jen na `/podporovana-zarizeni`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-604930fc24785cf3"></a>
### `callback#1.callback#2` (vyřazená jednotka)

**ID:** `SYMBOL-604930fc24785cf3` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/SCimFunguje.astro:20` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1.callback#2`

Soubor commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; zařízení jsou jen na `/podporovana-zarizeni`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-edf0547915b332dd"></a>
### `callback#1.callback#2.callback#1` (vyřazená jednotka)

**ID:** `SYMBOL-edf0547915b332dd` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/SCimFunguje.astro:24` (revize webu `10d4cd9a9`) · **Jméno:** `callback#1.callback#2.callback#1`

Soubor commit `fabf09b` (19. 11. 2026, úklid duplicit) odebral; zařízení jsou jen na `/podporovana-zarizeni`. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/components/Sekce.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `43ca3a6394b8acc25bba402087e94b51200284ffe110ba671b0440ea16ab1d5f`, 16 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-28782aedfb4aec82"></a>
### `main.section`

**ID:** `SYMBOL-28782aedfb4aec82` · **Umístění:** `Web-GlucoBite/web2/src/components/Sekce.astro:1`

```typescript
main.section (own source logical unit)
```

Vytvoří textovou sekci se společným záhlavím a volitelnou vazbou na nadpis.

**Vstupy, výsledek, účinky a meze:** Props: povinný titulek, volitelné id/nadpisek/uvod a bila/tmava/stred s výchozím false. Pravdivé id vytvoří hId=id-h, jinak undefined; section aria-labelledby a h 2 id používají stejnou hodnotu. Nadpisek a uvod se ukazují při pravdivosti, potom výchozí slot. Příznaky bila a tmava se vzájemně nevylučují; výsledný CSS vzhled tato funkce neověřuje. Používá mnoho vlastních stránek. Původní frontmatter vykonaný, JSX/CSS pouze zdrojově.

**Souvislosti:** [Souvislosti průvodních stránek](../../technika/web2-pruvodni.md), [postup čtenáře](../../uzivatel/web2-zacinam-a-faq.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-pruvodni-20261023).

## Modul `Web-GlucoBite/web2/src/data/otazky.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `af9dac9327482b5138391b21e064d2542baeca63615e3351f2910959e0168182`, 26 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-89d0f11fa4717b39"></a>
### `main.faq_data`

**ID:** `SYMBOL-89d0f11fa4717b39` · **Umístění:** `Web-GlucoBite/web2/src/data/otazky.ts:1`

```typescript
main.faq_data (own source logical unit)
```

Sdílí čtrnáct redakčních odpovědí pro úvod a Otázky a kontakt.

**Vstupy, výsledek, účinky a meze:** Záznamy obsahují otázku, odpověď, volitelný odkaz a příznak úvodu. Dotaz na hlášení chyby nyní odkazuje na `/pomoc` s titulkem Kde hledat pomoc. Cesty zůstávají kanonickými začátky stránek. Výběr pro úvod řídí komponenta Otazky; obsah sám nezakládá hlášení, neposílá e-mail ani neověřuje dostupnost podpory.

**Současný kód** (HEAD webu `8d61f7d`): Rozhraní otázky má volitelné pole `dulezite`. Podle komentáře z 19. 11. 2026 zůstaly jen otázky, které jinde nejsou; cena, čas, iPhone, hotový produkt a data jsou jinde, hlášení chyb na `/pomoc#chyby`. Odkazy na Je to pro mě v datech nejsou.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoServer.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `377b6ccc8c4e307f7848a9924768c8cfcac0f5f20c22622ec118663bfa88dad1`, 38 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-858c607d36e6b3b7"></a>
### `main.server_explanation`

**ID:** `SYMBOL-858c607d36e6b3b7` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoServer.astro:1`

```typescript
main.server_explanation (own source logical unit)
```

Vysvětlí redakčně odpovědnost za vlastní trvale dostupný server.

**Vstupy, výsledek, účinky a meze:** Pevný section info-server/dlg-server-h, bez props nebo nastavovacího formuláře. Začínám jej vloží do vnější kotvy vlastni-server. Text rozlišuje domácí počítač, NAS a Raspberry Pi (na HEAD s poznámkou, že je vyzkoušené i levné Raspberry Pi 3 B+) a pronájem; odkazuje na návody, dostupnost mimo domov a zálohy. Žádné zařízení, architekturu kontejneru, síť ani obnovu netestuje. Cena a vhodnost konkrétního stroje se z něj neodvozují. Jen zdrojový přezkum.

**Současný kód** (HEAD webu `8d61f7d`): Věta, že neexistuje společná služba GlucoBite, z této sekce zmizela; zůstává odkaz na Kde provozovat vlastní GlucoBite server. Sekci vkládá `/co-to-je` v rozbalení `#vlastni-server`.

**Souvislosti:** [Souvislosti průvodních stránek](../../technika/web2-pruvodni.md), [postup čtenáře](../../uzivatel/web2-zacinam-a-faq.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-pruvodni-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoIphone.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `a2b437a4e2090d946dbe7167c9f77bf44398a4b78cef26e973f5dd7697fa2552`, 50 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-526ce1a7b41b36d4"></a>
### `main.iphone_explanation`

**ID:** `SYMBOL-526ce1a7b41b36d4` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoIphone.astro:1`

```typescript
main.iphone_explanation (own source logical unit)
```

Vysvětlí návrhové zaměření projektu na Android a meze iOS.

**Vstupy, výsledek, účinky a meze:** Pevná šablona nevytváří sestavení pro iPhone a nevolá platformní služby. Na revizi `10d4cd9a9` byla vložená jako místní rozbalení na Je to pro mě; aktualizovaný závěr směřuje na /o-projektu místo hluboké cizí kotvy. Obchodní sazby/distribuční podmínky ve zdroji nebyly ověřené jako aktuální externí fakta a nejsou instalačním návodem.

**Současný kód** (HEAD webu `8d61f7d`): Text říká, že si každý aplikaci sestaví a nainstaluje sám podle návodu a zdrojový kód je veřejný na GitHubu; návody jsou psané pro Windows. Komponentu vkládá `/podporovana-zarizeni` v rozbalení `#iphone`.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/JidloDavka.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `cc104910a6bba27775449d21b997614c220b39933cf25fd3ea7f47042a0081c5`, 82 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-d4a7571a2a219519"></a>
### `main.meal_roles`

**ID:** `SYMBOL-d4a7571a2a219519` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/JidloDavka.astro:1`

```typescript
main.meal_roles (own source logical unit)
```

Vysvětlí tři role mezi jídlem, odhadem sacharidů a návrhem dávky.

**Vstupy, výsledek, účinky a meze:** Pevné kroky oddělují AI, výpočet aplikace a lidské potvrzení, samy nic nepočítají/ukládají. Vložená stránka Co to je má místní sekci od-jidla. Jediný odkaz komponenty vede na revizích `10d4cd9a9` i `8d61f7d` na ukázku `/#priklad` na úvodu, na začátek Je to pro mě ani Jak na to neodkazuje; skutečný vzorec a zápis je v aplikaci a jejích příručkách. Není nový doklad klinické vhodnosti.

**Současný kód** (HEAD webu `8d61f7d`): Přibyla cesta jídla z databáze potravin (název nebo čárový kód); štítek Novinka a poznámka o podcastu u AI jsou pryč. Poznámka pro čerstvě diagnostikované (ICR a ISF s diabetologem) zůstává. Komponentu vkládá `/co-to-je`.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).


## Odkazy na vyřazené identifikátory

<a id="symbol-2737306417e0a243"></a>
<a id="symbol-5e1cc1d69a1b11fb"></a>
<a id="symbol-4e6ce49d664b8f35"></a>

Tyto identifikátory už nejsou součástí aktuální implementace. Současné stránky a události mají [novou referenci](web2-struktura.md) a [společný navigační kontext](../../technika/web2-navigace.md). Staré postupy a jejich důkazy zůstávají pouze v interní historii.
