# Reference vlastních stylových jednotek webu 2

[Reference](../README.md) · [Kaskáda a zobrazení](../../technika/web2-styly.md) · [Čtenářský průvodce](../../uzivatel/web2-pruvodce.md)

16 aktuálních významových karet. Dotčené položky mají přezkum pracovního obsahu označeného v changelogu až 0.37.0; ostatní části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/styles/global.css`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `6f020223ef91c24eb15a37d68f4ff076219e71f6bf99766d2f1788f4d5a436b4`, 1371 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má soubor 1 415 řádků. Prvních 1 371 řádků je beze změny, takže polohy karet platí dál. Za ně přibyla pravidla: do 380 px menší tlačítko Kapitoly a víc místa v liště; do 369 px jen kulaté tlačítko s ikonou bez nápisu a nezalomený nápis menu; velikosti ovládání lišty v px (`.gb-menu summary` 16 px, do 800 px tlačítko Kapitoly 40 px s ikonou vedle nápisu), aby se při písmu 200 % nepřekrývalo; blok `.gb-hledat-doporuceni` nad výsledky hledání, rámeček `.gb-karta-tisk` a `@media print`. Pravidla pro tisk skryjí ovládání webu včetně bubliny pomocníka, tisknou kód černě na bílém a u kódu, obrázků, řádků tabulek a kartičky žádají nedělit je mezi strany. Pro tisk jedné kartičky (třídy `gb-tisk-karta` a `gb-tisk-tato`) slouží skript `public/tisk-karta.js`.

<a id="symbol-de9762ccbf53f97d"></a>
### `style.theme_and_base`

**ID:** `SYMBOL-de9762ccbf53f97d` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.theme_and_base : own CSS rule family */
```

Definuje společné tokeny, rozměrový základ a fokusové pomůcky webu.

**Vstupy, výsledek, účinky, volající a meze:** Rodina zahrnuje vlastní barvy, písmo, obal, border-box a přeskočení na obsah; skutečné použití záleží na layoutu Zaklad či Starlight. V novém rozdílu se její deklarace nemění; celý global.css byl znovu parsován a mimo přesně vyjmenované skupiny změn zůstávají pravidla shodná. Rodina není oprávnění, schválení stránky, audit kontrastu nebo záruka přístupnosti.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-50d6f248be26d0f2"></a>
### `style.navigation`

**ID:** `SYMBOL-50d6f248be26d0f2` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.navigation : own CSS rule family */
```

Sjednotí vzhled položek hlavní navigace a otevřených nabídek.

**Vstupy, výsledek, účinky, volající a meze:** Vlastní gb-navigace má přímo gap 2 px bez starších navrstvených gap 16/20. Položky mají height 40 px, padding 0 11 px, font-weight 500 a line-height 1; aktivní stav přidává barvu a spodní 2 px linku, nikoli tučnější písmo. Šipka desktopového details je nově 6 px útvar z pravého/spodního border 1.6 px, s jinou transformací pro open; přechod a reduced-motion hranice zůstaly. Hledat má 14 px písmo, padding 7 px 12 px a tenký rámeček. Rodina stále vlastní sticky hlavičku, panel 330 px a mobilní rolování. Staré gb-vice a přímé konkurenční selektory byly odstraněny. Jde o deklarace; výsledné šířky/fonty/sticky/fokus vyžadují browser.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-a275af63f8098c71"></a>
### `style.content_frames`

**ID:** `SYMBOL-a275af63f8098c71` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.content_frames : own CSS rule family */
```

Formátuje stavové rámečky, přípravu, verze, drobečky a patičku.

**Vstupy, výsledek, účinky, volající a meze:** Čte třídy DOM vytvořené komponentami. Brány mají vlastní vizuální podobu a nejsou autorizační kontrolou nebo důkazem obsahového schválení. Tato rodina nemá nový vlastní selektor mezi 30 změněnými skupinami; rozložení ostatních sdílených tříd může stále ovlivnit kaskáda. Původní datované důkazy zůstávají, nejde o nové vykreslení všech komponent.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-74e5c2c78a5c3191"></a>
### `style.cards_and_details`

**ID:** `SYMBOL-74e5c2c78a5c3191` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.cards_and_details : own CSS rule family */
```

Uspořádá karty, společná tlačítka a vnořená rozbalení bez duplicitního rámování.

**Vstupy, výsledek, účinky, volající a meze:** Společné gb-tlacitko nově deklaruje min-height 46 px, border 1.5 px, padding 0 20 px a vycentrování; obrysová varianta dědí společné rozměrové pravidlo. Gb-vic uvnitř Info komponent ruší vnitřní levé/pravé odsazení obalu, omezení jeho šířky a skrývá první přímé `h2` v info-dialog-obsah; vnější summary zůstává otázkou. Dřívější karty oblastí s :has a jejich Zobrazit víc/Skrýt se nemění. CSS neléčí chybějící strukturu komponenty; absence deklarace v přesném selektoru není automaticky computed hodnota. Nativní details, :has a dotyk nebyly nově vykonané.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-a38338dbda057cb5"></a>
### `style.release_and_problems`

**ID:** `SYMBOL-a38338dbda057cb5` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.release_and_problems : own CSS rule family */
```

Prezentuje vydání, štítky, problémy a vodorovně posuvné tabulky.

**Vstupy, výsledek, účinky, volající a meze:** Pořadí a závažnost zůstávají odpovědností datových modulů a šablon. Nový rozdíl této rodině nepřidává vlastní deklaraci; kompletní seznam aktuálních 374 pravidel obsahuje přesná umístění. Styl záznam nevydává ani nespravuje problém. Jde o zdrojové posouzení, bez kaskádového nebo vizuálního vykonání.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-0b240720aa629a86"></a>
### `style.guide_summary_terms`

**ID:** `SYMBOL-0b240720aa629a86` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.guide_summary_terms : own CSS rule family */
```

Zobrazí kroky průvodce, místní obsah a vysvětlení pojmů.

**Vstupy, výsledek, účinky, volající a meze:** Zůstávají průvodcovy indexové barvy, skryté názvy, pilulky místních kapitol a hover/focus vysvětlivky. Průvodce neukládá dokončení kroku; VKostce pracuje s předanými kotvami. Změna rozhodovacího obsahu má nyní šest odkazů a zachované staré aliasy, nikoli nový mechanismus přepínání. Vlastní CSS deklarace této rodiny se v 30 skupinách rozdílu nemění; přístupnost a mobilní dotyk vyžadují samostatné ověření.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-28dba6d508da2c36"></a>
### `style.reader_milestones_and_phone`

**ID:** `SYMBOL-28dba6d508da2c36` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.reader_milestones_and_phone : own CSS rule family */
```

Rozloží čtenářské dveře, milníky, krátký příběh a jeho návaznost na úvod.

**Vstupy, výsledek, účinky, volající a meze:** Krátký pribeh už nevynucuje jednosloupcovou mřížku a používá základní rozložení se svislým zarovnáním center; přidaný text má 17 px, line-height 1.6 a max-width 60 ch. Dveře vložené do Sekce mají margin-top 22 px. Ostatní milníky a čtenářské mřížky zachovávají vlastní podmínky a pořadí. Sdílený styl nepočítá cenu ani dobu zprovoznění. Dřívější limit/skrytí popisku hero telefonu při max 600 px zůstává platnou zdrojovou mezí; tato změna jej neopravuje.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).

<a id="symbol-b88dfb68ff981cc7"></a>
### `style.data_flow_diagram`

**ID:** `SYMBOL-b88dfb68ff981cc7` · **Umístění:** `Web-GlucoBite/web2/src/styles/global.css:1`

```text
/* style.data_flow_diagram : own CSS rule family */
```

Rozloží vlastní diagram datových cest a jeho menší variantu.

**Vstupy, výsledek, účinky, volající a meze:** Rodina diagramových krabic/šipek není mezi 30 změněnými skupinami a zachovává předchozí deklarace i přechod do menšího zobrazení. Skutečné protokoly nebo ochranu dat neurčuje směr CSS šipky. Pořadí souborů a další sdílené selektory nadále tvoří kaskádový kontext; skutečný browser ani čtečka se zde nespouštěly.

**Současný kód** (HEAD webu `8d61f7d`): Soubor `global.css` má na HEAD 1 371 řádků (dřív 924). Uvnitř dosavadních pravidel se změnilo: `.gb-uvod-stranky .uvodni` bez omezení šířky, `scroll-margin-top` 76 px u `.gb-oblast` a `.gb-problem` a zrušené společné `[id]`, mobilní bublina pojmu nad tlačítkem pomocníka, `.gb-rozbaleni` s jedním sloupcem `minmax(0, 1fr)`, výška `.gb-menu-panel` podle `100dvh`. Přibyla pravidla odkazu na úplný seznam funkcí, citace fóra a za původní konec skupiny stromu funkcí, AI modelů, úvodu, Je to pro vás a dalších stránek. Které z těchto řádků patří k této rodině, dávka neurčovala; karta je stará deklarace, ne výčet na HEAD.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/styles/starlight.css`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `95d722aaf08abb74fe78b619ecfd6db56ad9b465203d05b88d8a70e84eae4d36`, 232 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-ebdaba60adb176cb"></a>
### `style.starlight_header`

**ID:** `SYMBOL-ebdaba60adb176cb` · **Umístění:** `Web-GlucoBite/web2/src/styles/starlight.css:2`

```css
/* style.starlight_header : own CSS rule family */
```

Sladí základní tokeny Starlightu s barvami a dvouřádkovou hlavičkou.

**Vstupy, výsledek, účinky a meze:** Nastaví navheight 6.5 rem, accentlow/accent/accenthigh a systémové písmo; při max 720 px navheight 8 rem. Upraví padding standardního header.header, společné gb-hlavicka na flexcolumn a gb-lista na flex 1. Neimportuje zivy ani neimplementuje Starlight layout; načítá configcustomCss po global. Zvolená výška není důkaz, že se každá hlavička/zoom/jazyk vejde. Zdrojově posouzené a parsované, bez skutečného Starlight renderu.

**Současný kód** (HEAD webu `8d61f7d`): `--sl-nav-height` je 97 px (proužek 36 px a lišta 61 px; dřív 6,5 rem), při max 720 px dál 8 rem. Přibyla výška mobilního panelu menu pod pevnou hlavičkou Starlightu. Za ř. 15 jsou dál pravidla obsahu návodů a na konci přibyla další (mimo rodinu).

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

## Modul `Web-GlucoBite/web2/src/styles/zivy.css`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `cbe158340f39162354e211e7482116a54c7d4572935a90eeb97375b56cbf3d9b`, 862 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má soubor 869 řádků. Za ř. 547 přibylo sedm řádků šipek posuvného pásu galerie (`.galerie-pas-ovladani`, kulatá tlačítka `.galerie-pas-sipka` 44 px, zobrazená jen do 760 px). Pravidla za tímto místem jsou o 7 řádků níž (polohy karet se nepřepinovaly). Na revizi `59ddbad` (1. 12. 2026) má soubor 935 řádků. Mřížka `.napady` (ř. 753) má mezeru 14 px a sloupce nejméně 300 px. Za výzvou Máte nápad? přibyl blok ř. 760–817: hlasování (`.napady-hlasovani`, `.napady-stav`, pořadí), pevný rámeček darování, velké karty `.napad-velky`, tabulka Lite (do 680 px se řádky skládají pod sebe a každá buňka ukáže nahoře název sloupce z `data-sloupec`), rozbalovací Na co si dát pozor a tlačítko `.hlas-tlacitko`. Vybrané tlačítko má plné pozadí barvy `--zelena` a znak ✓, odesílané je poloprůhledné. Na konec souboru přibyla pravidla ilustrace `.napad-ilustrace` a časové osy Jak to šlo (ř. 929–935).

<a id="symbol-60379676199a1ea6"></a>
### `style.base_hero_and_phone`

**ID:** `SYMBOL-60379676199a1ea6` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:4`

```css
/* style.base_hero_and_phone : own CSS rule family */
```

Dodá převzatý vizuální základ vlastních stránek a úvodního telefonu.

**Vstupy, výsledek, účinky a meze:** Celý soubor je bajtově shodný s kořenovým src/styles/global.css, ale stále vlastní styl. Základ má body 17 px/1.65, systémové písmo, smoothscroll, overflow-x:hidden a viditelný focus; hero přechody a CTA mají vlastní animace. Telefon rozlišuje pevnou ilustraci a obrázek s auto výškou. Pozdější global.css může přepsat rozměry/skrytí. Skrytý overflow není důkaz, že obsah nepřetéká. Zivy načítá customZaklad před global, nikoli configStarlightcustomCss.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-1794ef8de4663704"></a>
### `style.cards_and_compatibility`

**ID:** `SYMBOL-1794ef8de4663704` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:212`

```css
/* style.cards_and_compatibility : own CSS rule family */
```

Formátuje velké/malé dlaždice, přehledy zařízení a rámce omezení.

**Vstupy, výsledek, účinky a meze:** Barevné varianty, štítky a hoverposuny jsou prezentace pevného DOM. Nutné/volitelné mají vlastní značky a hranice, ano/ne/info odlišné barvy, ne skutečnou diagnostiku zařízení. Rámečky dat a co není používají flexmin-width 0/wrap pro text; mřížky se mění podle šířky. Některé starší selektory v kopii nemají v nové šabloně aktivního volajícího. Celý přehled pravidel eviduje AST, skutečný kontrast nebo browserové přetečení neměřené.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-c094e4b1c92fbe18"></a>
### `style.signup_feedback`

**ID:** `SYMBOL-c094e4b1c92fbe18` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:345`

```css
/* style.signup_feedback : own CSS rule family */
```

Formátuje odběrovou kartu, pole, souhlas, honeypot a stavovou odezvu.

**Vstupy, výsledek, účinky a meze:** Pevné třídy mají bílou kartu uvnitř tmavé sekce, inputmin 50 px a CTAmin 56 px, skrytý honeypot mimo okno a disabledopacity. Stav data-druh=ok/chyba určuje barvu, nikoli skutečný výsledek poskytovatele. Na max 480 px snižuje vnitřní okraje; novinky-box popisek cílí jen na první textovou větev, aby neobarvil pole formuláře. Checkbox a pole neprovádějí validaci přes CSS. Bez skutečného vykreslení/formálního ověření přístupnosti.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-769b58bc25d7983b"></a>
### `style.story_development_history`

**ID:** `SYMBOL-769b58bc25d7983b` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:396`

```css
/* style.story_development_history : own CSS rule family */
```

Rozloží osobní příběh, vývojové role a pevnou historii.

**Vstupy, výsledek, účinky a meze:** Mřížka příběhu a kulatá fotka mají menší varianty; role, číselné karty, časová osa a novinky/měsíce jsou prezentační nad statickým textem. Na max 640 px se desktopová čísla skryjí a rozbalovací sada ukáže; max 560 px historie přejde na jeden sloupec. Nečte Git/testy, nedokládá aktuální nasazení a neaktualizuje data v textu. Zahrnuje budoucí nápady a jejich karty, bez aktivace plánované schopnosti. Na revizi `59ddbad` se pravidla nápadů změnila a rozšířila (viz úvod modulu).

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-1411b51a845a364b"></a>
### `style.gallery_and_dialogs`

**ID:** `SYMBOL-1411b51a845a364b` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:471`

```css
/* style.gallery_and_dialogs : own CSS rule family */
```

Uspořádá náhledové obrázky, popisky a vzhled nativních dialogů.

**Vstupy, výsledek, účinky a meze:** Galerie je na širší obrazovce mřížka, max 760 px flex s vodorovným posuvem/snap a kartou 62%. Dialog má průhledný obal, backdrop, limitšířky 92 vw/700 px a výšky, obrázek se škáluje a křížek je absolutní. CSS samo dialog neotevře; posluchače jsou v galerie.js. Escape/focus/body-scroll nativního dialogu nebyly vykonané. Starý info-dialog vzhled v novésekci přepisuje global na obyčejný blok. Bez obrázkového nebo browserového přezkumu.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-4019ee87a45c8aca"></a>
### `style.animations_and_responsive`

**ID:** `SYMBOL-4019ee87a45c8aca` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:416`

```css
/* style.animations_and_responsive : own CSS rule family */
```

Definuje vizuální animace a podmínky pro omezený pohyb a menší šířky.

**Vstupy, výsledek, účinky a meze:** Keyframes zahrnují CTAzáři/šipku, kreslení a pulz grafu, vznášení a záři. Samotná existence keyframes neznamená použití každé z nich. Třídy odhalit/videt navazují na odhaleni.js; reduced-motion vypíná všechny animace/přechody!important a zpřístupní odhalit. Pozdější max 640 pravidla přepisují dřívější ve stejném souboru, max 360 mění některé starší mřížky na jeden sloupec. Jde o CSSkaskádu, nikoli timer ověření v prohlížeči.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).

<a id="symbol-cf9db6e592c2ea9e"></a>
### `style.podcast_meal_and_legacy_menu`

**ID:** `SYMBOL-cf9db6e592c2ea9e` · **Umístění:** `Web-GlucoBite/web2/src/styles/zivy.css:623`

```css
/* style.podcast_meal_and_legacy_menu : own CSS rule family */
```

Formátuje podcast, tři jídelní role a převzaté zbytkové menu.

**Vstupy, výsledek, účinky a meze:** Podcast má na max 860 px jeden sloupec; jídelní tok na max 980 px svislé kroky a otočené šipky. Rozlišení AI/aplikace/člověk je vizuální nad textem, není implementací výpočtu. Kopie obsahuje také starší menu-plovouci max 1080 a printskrytí; nynější vlastní Lista používá jiné gb-menu, takže přítomnost těchto pravidel neprokazuje druhou aktivní nabídku. Pevné CSSnenačítá audio/video nebo poskytovatelovy údaje, bez skutečného browseru.

**Současný kód** (HEAD webu `8d61f7d`): Pravidla rodiny se nezměnila: soubor `zivy.css` je jen doplněný za původní ř. 752 (862 řádků), mimo tuto rodinu.

**Souvislosti:** [Pořadí stylů a vazby](../../technika/web2-styly.md), [navigace a pojmy](../../technika/web2-navigace.md), [úvod a galerie](../../technika/web2-uvod.md), [evidence](../../vyvoj/overeni-dokumentace.md#overeni-web2-styly-20261023).
