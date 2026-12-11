# Reference testovacích pomocníků a skupin webu2

[Reference](../README.md) · [Vývojářský kontext](../../vyvoj/testy-web2.md) · [Přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023)

32 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.35.0; nezměněné části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

**Dokumentovaný stav:** moduly `bez-inline.test.js`, `prevzeti.test.js`, `vydani.test.js` a `zname-problemy.test.js` jsou dorovnané na HEAD repozitáře webu `8d61f7d` (25. 11. 2026): otisk, polohy, texty karet, vyřazené jednotky a karty nových symbolů mimo zmrazený inventář. Moduly `produkce-worker.js`, `domeny.test.js`, `nastaveni.test.js`, `odber.test.js` a `zamek.test.js` jsou na `8d61f7d` bajtově shodné se stavem `10d4cd9a9`, ke kterému jsou popsané. Modul `kontrola-dist.test.js` je dorovnaný na `8d61f7d` (25. 11. 2026): otisk, polohy všech 80 identit, texty karet skupiny a helperů, vyřazená registrace, šest karet nových případů a polohy karet [zdrojového dodatku](web2-nove-testove-registrace.md). Testy `bot.test.js` a `forum.test.js` popisuje [samostatná stránka](web2-pomocnik-a-testy-fora.md). Soubory `bocni-menu`, `dokumentace`, `externi-odkazy`, `pojmy`, `rozsah`, `sestav`, `struktura-navodu`, `struktura-webu`, `textovy-navod`, `vsechny-funkce` a `zname-problemy-vzhled` (vše `.test.js`) popisují nové sekce modulů na konci stránky, před katalogem; jejich případy a pomocné definice jsou karty nových symbolů mimo zmrazený inventář. Nic se nespouštělo.

**Vnořené callbacky nových případů:** šipkové funkce uvnitř těl nových případů (predikáty `some`, `filter`, `find` a `map`, zpětná volání cyklů a pomocné funkce definované v případu) nemají samostatné karty ani identity; jejich účinek popisuje karta případu. Zmrazený inventář je vede jako jednotky `…callback#N` jen u případů ze základu 23. 10. 2026 a zdrojového dodatku. Počty na HEAD webu `8d61f7d` (lexikální čtení zdroje, bez spuštění): `bez-inline.test.js` 0 (nový případ bez vnořené funkce); `prevzeti.test.js` 3 (1 v `prevzeti_vs_w2_cesty_existuji_v_repu_aplikace_2026_11_20`, 1 v `prevzeti_vs_w2_pravidla_bez_starych_cest_2026_11_20`, 1 v `prevzeti_zakazane_casti_cesty_ze_slozky_nevezme_2026_10_20`); `vydani.test.js` 25 (19 v `vydani_chybejici_udaj_je_chyba_nikdy_nevime_2026_11_20`, 1 v `vydani_data_v_repu_aplikace_jsou_schema2_2026_11_20`, 5 v `vydani_vyber_dat_nahled_produkce_a_prazdne_vydani_2026_11_20`); `zname-problemy.test.js` 2 (2 v `zname_problemy_json_se_neprebira_zdroj_je_dokumentace_2026_11_20`); `kontrola-dist.test.js` 8 v šesti nových případech; `bocni-menu.test.js` 3; `dokumentace.test.js` 11; `sestav.test.js` 0; `struktura-webu.test.js` 8; `vsechny-funkce.test.js` 10; `zname-problemy-vzhled.test.js` 2; `textovy-navod.test.js` 0; `externi-odkazy.test.js` 0; `pojmy.test.js` 4; `rozsah.test.js` 2; `struktura-navodu.test.js` 1.

## Modul `Web-GlucoBite/web2/test/produkce-worker.js`

<a id="symbol-3a55d35aae08f2f5"></a>
### `fetch`

**ID:** `SYMBOL-3a55d35aae08f2f5` · **Umístění:** `Web-GlucoBite/web2/test/produkce-worker.js:6`

```javascript
(request, env = {}, ctx) =>
```

Předá testový požadavek Workeru s vynuceným produkčním režimem.

**Vstupy, výsledek, účinky a meze:** Parametry request, env default{} a ctx. Vrátí worker.fetch(request,{...env,REZIM:produkce},ctx), takže předané env.REZIM nemá přednost. Nemění původní env objekt; síťové a asset chování závisí na předaných náhradách. Používají testy domén a odběru, zatímco zámek importuje původní Worker přímo. Helper není skutečné produkční nasazení. Jeho původní modul byl již použit v předchozích 43 případech, teď nepřepočtených.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/domeny.test.js`

<a id="symbol-a759fc67b179ed9a"></a>
### `fetch`

**ID:** `SYMBOL-a759fc67b179ed9a` · **Umístění:** `Web-GlucoBite/web2/test/domeny.test.js:15`

```javascript
async (pozadavek) =>
```

Vrátí testovou HTMLodpověď s cestou místo skutečného assetu.

**Vstupy, výsledek, účinky a meze:** Parametr pozadavek použije jen pro new URL(url).pathname, vrací Promise Response200text/html. Nepřipojí se k síti ani nečte statické soubory. Používá objekt ASSETS v doménových případech; neplatná URL může vyhodit. Jde o helper testu, ne důkaz chování skutečného assetbindingu. Předchozí původní modul vykonaný se syntetickými poskytovateli.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-2332432810dfed59"></a>
### `cases.domains`

**ID:** `SYMBOL-2332432810dfed59` · **Umístění:** `Web-GlucoBite/web2/test/domeny.test.js:1`

```javascript
/* cases.domains : behavior group, not another executable function */
```

Shrne sedm původních doménových a hlavičkových případů.

**Vstupy, výsledek, účinky a meze:** Kontrolují jen defaultWorkerexport, odstranění immutablecache u syntetické 404, zachování úspěšné cache,301aliasů i API, CSP/HSTS/nosniff/referrer a noindex/no-store technických stránek. Používají přímý produkce-worker a paměťové assets; ne skutečnéDNS/Cloudflare/browser. Sedm případů již započtených v43workerpřípadech. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/kontrola-dist.test.js`

<a id="symbol-98c2b8d0518ff81a"></a>
### `stranka`

**ID:** `SYMBOL-98c2b8d0518ff81a` · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:9`

```javascript
({ noindex = true, stav = "pripravuji", telo = "<p>Text stránky.</p>" } = {}) =>
```

Vytvoří minimální syntetický HTMLtext pro test výstupní kontroly.

**Vstupy, výsledek, účinky a meze:** Volitelný objekt má noindex=true,stav=pripravuji,telo s pevným textem. Výsledek obsahuje doctype,cs,title,description,metadata stavu a volitelný robotsmeta. Tělo interpoluje přímo, protože jde o řízený testový vstup, ne sanitizer. Používají 23 případy checkeru; nevytváří skutečný Astrobuild a minimum nemusí reprezentovat celou stránku. Původní význam je zdrojově přezkoumaný, předchozí fixtureběh doložený samostatně.

**Současný kód** (HEAD webu `8d61f7d`): definice je na stejné poloze bajtově shodná se stavem `10d4cd9a9`. Používá ho 35 z 35 případů souboru (údaj „23 případy“ výše patří přijatému základu). Nic se nespouštělo.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-0a0a4618c1ba2c2b"></a>
### `vystup`

**ID:** `SYMBOL-0a0a4618c1ba2c2b` · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:16`

```javascript
async function vystup(soubory, robots = "User-agent: *\nDisallow: /\n")
```

Zapíše malý syntetický strom výstupu do nového dočasného adresáře.

**Vstupy, výsledek, účinky a meze:** Vstupy soubory jako relativnícesta→obsah a volitelný robots defaultDisallow. mkdtemp využije tmpdir; vytvoří rodiče a UTF8soubory, vrátí cestu. Předané robots.txt v soubory může přepsat základ. Původní helper nemá vlastní omezení .. nebo úklid při částečném selhání. Dřívější dokumentační vykonání proto mělo TEMP/TMPuvnitřdocs a oddělené bezpečnostní obaly. Nejde o postup pro zápis do skutečného webu; teď znovu nevykonaný.

**Současný kód** (HEAD webu `8d61f7d`): definice je na stejné poloze bajtově shodná se stavem `10d4cd9a9`. Volá ho jen helper `over` (ř. 25). Nic se nespouštělo.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-09f47ecf5675d3f7"></a>
### `over`

**ID:** `SYMBOL-09f47ecf5675d3f7` · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:24`

```javascript
async (soubory, volby = {}, robots) =>
```

Připraví testovací strom, zavolá checker a uklidí původně vytvořenou složku.

**Vstupy, výsledek, účinky a meze:** Vstupy soubory,volby default{} a robots. Awaitvystup a zkontroluj({dist,...volby}), výsledek vrací; finally awaitrm(dist,recursive/force). Volby syntakticky mohou přepsat i dist, testy zde používají řízené volby. Selhání vystup před try nebo rm může změnit výsledek/úklid; není produkční transakce. Předchozí běh 22 případů staršího snímku použil kopii s kontrolou skutečného cíle rm uvnitřdocs, nikoli neomezený původní úklid.

**Současný kód** (HEAD webu `8d61f7d`): definice je na stejné poloze bajtově shodná se stavem `10d4cd9a9`. Volá ho všech 35 případů souboru. Nic se nespouštělo.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-baeb3f50eb8ba8c6"></a>
### `cases.output_checker`

**ID:** `SYMBOL-baeb3f50eb8ba8c6` · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:1`

```javascript
/* cases.output_checker : behavior group, not another executable function */
```

Základ přijatý 23. 10. 2026 shrnoval 23 původních případů výstupní kontroly.

Samostatný zdrojový dodatek z 5. 11. 2026 popisuje [sedm dalších registrací a čtrnáct jejich predikátů](web2-nove-testove-registrace.md). Jde o požadavky definic, nikoli nový běh testů; původní katalog, počty a datované důkazy zůstávají zachované.

**Vstupy, výsledek, účinky a meze:** Přijatý zdrojový základ z posudku 23. 10. 2026 popisoval 23 pojmenovaných původních testů kontroloru a jejich vnitřní funkce; členství bylo dohledatelné v tehdejším AST a katalogu testů. Poslední fragmentový případ má označený i neoznačený odkaz do stejného cizího fragmentu a očekává pouze chybu neoznačeného. Samostatně používané helpery zůstávají individuálními kartami. Celý původní balík ani jeho OS tmpdir/úklid se zde nespouštěly. Čtrnáct tehdejších vlastních fixture případů vykonávalo původní kontrolor, nepředstíralo vykonání těchto původních testovacích funkcí.

**Omezená současná zdrojová návaznost (5. 11. 2026):** Prvních osm původních testových obsluh a sedm jejich vnitřních predikátů na řádcích 29–75 bylo ručně přečteno; jejich regiony přesně odpovídají přijaté archivní kopii. Definice požadují rozlišení náhledu a produkce, noindex, sitemap/robots, chybějící stránky a neznámého režimu. Jde o doložení těchto patnácti definic, nikoli nové spuštění testů nebo výsledek současného kontroloru. Celý zdroj má jiný otisk; ostatní části souboru, původní skupinové počty a starší vykonané výsledky se tím neobnovují.

**Současný kód** (HEAD webu `8d61f7d`, 446 řádků): Soubor má 35 pojmenovaných testů. Z 23 případů přijatého základu zůstává 22; registrace `kontrola_neni_[zakázané slovo v identifikátoru]_je_v_poradku_2026_10_19` chybí od commitu `30edfed` (4. 11. 2026) a její jméno je jen v komentáři ř. 104. Dále sedm registrací [zdrojového dodatku](web2-nove-testove-registrace.md) ze 4. 11. a 30. 10. 2026 (zakázaná formulace i v záporu, zakázané slovo, tvrzení o formálním ověření a schválení, povolený HTTPS certifikát a poctivý zápor, pravidla textu v textových verzích návodů `.txt`, vlastní video a tykání v promptu pro AI) a šest nových případů mimo zmrazený inventář: [kotva bez cíle](#novy-symbol-kontrola-kotva-bez-cile-a-zapis-kotvy-v-textu-spadne-2026-11-17) (17. 11. 2026), čtyři případy pravidla sestavených souborů VS-W7 a [stránky sestav bez nejistých stavů](#novy-symbol-kontrola-vs-w5-stranky-sestav-bez-otazniku-nevime-2026-11-20) VS-W5 (20. 11. 2026). Commity `88d71da` a `e514ef6` změnily vstupy dvou původních případů: v případu `kontrola_stahnout_apk_iframe_2026_10_19` žádá druhý predikát (ř. 185) místo textu se třemi příponami chybu „odkaz na sestavený soubor“; v případu `kontrola_odkaz_do_prazdna_spadne_2026_10_19` (ř. 260) má stránka nově prvek `section` s id `novinky`, takže odkaz `#novinky` má cíl a požadavek přesně jedné chyby pro `/stav` platí dál. Ostatní těla jsou bajtově shodná se stavem `10d4cd9a9`; za ř. 266 se posunula o 11 řádků a za ř. 334 o 102 řádků. Nic se nespouštělo.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-kotva-bez-cile-a-zapis-kotvy-v-textu-spadne-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_kotva_bez_cile_a_zapis_kotvy_v_textu_spadne_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:268–276`

```javascript
async () =>
```

Ověří, že zbytek zápisu kotvy v textu a odkaz na neexistující kotvu jsou chyby kontroly.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 267 (17. 11. 2026, audit struktury P1-2): zápis kotvy ve složených závorkách zůstal viditelný v nadpisu a skoky na skupiny nefungovaly. Vstupem je jedna stránka s nadpisem s id `server-server` a textem `Server {#server}`, s odkazem na `#server`, se zástupným odkazem na `#github` (atribut `data-zastupne`) a s kódem `{#v-kodu}`. Případ žádá přesně dvě chyby v tomto pořadí: zápis kotvy zůstal v textu a odkaz vede na kotvu `#server`, která na stránce není. Zápis uvnitř elementu `code` ani zástupný odkaz tedy chybu nedají. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-vs-w7-odkaz-na-sestaveny-soubor-v-kazdem-atributu-spadne-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_vs_w7_odkaz_na_sestaveny_soubor_v_kazdem_atributu_spadne_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:348–381`

```javascript
async () =>
```

Ověří, že odkaz na sestavený soubor je chyba v kterémkoli atributu s adresou.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 346–347 (VS-W7, 20. 11. 2026, pokyn majitele): žádný odkaz na sestavený soubor v atributu s adresou, v textu odkazu, v textové verzi návodu ani v `_redirects`; dřív kontrola hlídala jen odkaz `a` na tři přípony. Případ projde 25 syntetických těl stránky: odkazy na balíčky aplikace (i s parametrem nebo kotvou), soubory hodinek (i s velkými písmeny přípony), obrazy disků a archivy, spustitelné instalátory a balíčky Javy, `img src`, `srcset`, atributy `data-*`, `action` formuláře, metadata `og:video`, odkazy na přílohy vydání a archivy zdrojů na GitHubu, adresu s tečkou zakódovanou procenty a odkaz, jehož text je název balíčku aplikace. Pro každé tělo žádá aspoň jednu chybu s textem „odkaz na sestavený soubor“ (hlášení začíná dvojitým symbolem zákazu); zpráva testu uvádí tělo, které prošlo. Adresy ve vstupech jsou syntetické. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-vs-w7-atribut-download-jen-u-textove-verze-navodu-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_vs_w7_atribut_download_jen_u_textove_verze_navodu_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:383–390`

```javascript
async () =>
```

Ověří, že atribut `download` smí mít jen odkaz na textovou verzi návodu na webu.

**Vstupy, výsledek, účinky a meze:** Odkaz s atributem `download` na textovou verzi návodu `/navody/aplikace/01-prvni-spusteni.txt`, která ve výstupu existuje, projde bez chyby. Čtyři další těla (obrázek s `download`, cizí adresa souboru `.txt`, `download` bez `href` a `download` s vlastním jménem souboru) musí dát chybu s textem „atribut download“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-vs-w7-cisty-text-obrazky-a-stranka-release-projdou-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_vs_w7_cisty_text_obrazky_a_stranka_release_projdou_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:392–407`

```javascript
async () =>
```

Ověří, že název sestaveného souboru jako text, obrázky a odkaz na stránku vydání projdou.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 393: název souboru, který si člověk sám sestaví, je v návodu jako text v pořádku, odkaz na stránku vydání také. Tělo jedné stránky obsahuje cestu balíčku aplikace a souboru hodinek v elementu `code`, cestu zálohy jako prostý text, odkaz na stránku vydání a na repozitář na GitHubu, obrázek a `srcset` ze složky `/_astro/`, odkaz na kotvu, jejíž jméno končí na `zip`, doménu s koncovkou `.so`, odkazy na instalační soubor a archiv nástrojů třetích stran na cizích adresách a skript a styl ze `/_astro/`. Případ žádá prázdný seznam chyb. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-vs-w7-textova-verze-navodu-a-redirects-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_vs_w7_textova_verze_navodu_a_redirects_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:409–420`

```javascript
async () =>
```

Ověří pravidlo sestavených souborů v textových verzích návodů a v souboru `_redirects`.

**Vstupy, výsledek, účinky a meze:** Výstup má stránku `index.html`, dvě textové verze návodů a soubor `_redirects`. Textová verze `navody/a.txt` s cizí adresou balíčku aplikace musí dát chybu začínající její cestou s textem „sestavený soubor“. Textová verze `navody/b.txt`, která jen jmenuje cestu souboru, který si čtenář sestaví sám, a cestu zálohy, chybu dát nesmí. V `_redirects` (komentář, přesměrování na přílohu vydání a běžné přesměrování) musí být přesně jedna chyba, a to „přesměrování na sestavený soubor“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-vs-w5-stranky-sestav-bez-otazniku-nevime-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_vs_w5_stranky_sestav_bez_otazniku_nevime_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:422–435`

```javascript
async () =>
```

Ověří, že stránky sestav nesmí ukázat symbol otazníku, slovo „nevíme“ ani symbol přesýpacích hodin.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 423 (VS-W5): dřív stránka kompatibility kreslila symbol otazníku u chybějícího `server_min` a text „nevíme“ u neznámé verze. Vstupem je pět stránek: `vydani/kompatibilita.html` se symbolem otazníku v tabulce, `vydani/1.0.0.html` s větou „Stav: nevíme.“, `pouzivam.html` se symbolem přesýpacích hodin, `vydani.html` s běžným textem a `vydani/zname-problemy.html`, která symbol otazníku cituje z převzaté dokumentace. První tři stránky musí dát chybu s textem „stránce sestav“, poslední dvě žádnou chybu. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/nastaveni.test.js`

<a id="symbol-514221af93ddfc41"></a>
### `jsonc`

**ID:** `SYMBOL-514221af93ddfc41` · **Umístění:** `Web-GlucoBite/web2/test/nastaveni.test.js:8`

```javascript
(text) =>
```

Převede zdejší jednoduché JSONCkonfigurace na objekt.

**Vstupy, výsledek, účinky a meze:** Parametr text rozdělí po newline, odfiltruje pouze řádky začínající volitelným whitespace a //, spojí a JSON.parse. Není obecný JSONCparser: inline/blokové komentáře nebo trailingcomma neřeší. JSONchyba se propaguje. Volají první tři konfigurační testy. Pět původních read-onlypřípadů nyní prošlo, bez změny konfigurace nebo aktivace Workeru.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-1d8af00b16605c89"></a>
### `jsonc.callback#1`

**ID:** `SYMBOL-1d8af00b16605c89` · **Umístění:** `Web-GlucoBite/web2/test/nastaveni.test.js:8`

```javascript
(r) =>
```

Odstraní jen celý řádek s úvodním komentářem.

**Vstupy, výsledek, účinky a meze:** Parametr r z text.split vrací !/^whitespace*doubleSlash/.test(r) podle původního regexu. Událost WEB2-TEST-JSONC-FILTER-LINE. Nehledá lomítka uvnitř běžného JSONřetězce ani neodstraňuje komentář za hodnotou. Je součást původního jsonc, nikoli bezpečnostní filtr tajných hodnot. Vykonaný v nové read-onlysadě.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-e06e8e4364904011"></a>
### `cases.configuration`

**ID:** `SYMBOL-e06e8e4364904011` · **Umístění:** `Web-GlucoBite/web2/test/nastaveni.test.js:1`

```javascript
/* cases.configuration : behavior group, not another executable function */
```

Shrne pět nyní vykonaných původních read-onlykonfiguračních případů.

**Vstupy, výsledek, účinky a meze:** Čtou náhledové/produkčníWranglerzdroje, shodu produkce s původním webem, vybraná jména proměnných, mapu Starlight/soubory a regexfrontmatter stav/brana. Nepátrají po tajemstvích ve všech hodnotách, negarantují právní schválení a nejsou skutečné spuštění Workeru nebo odborný obsah 14Markdownzdrojů. Všech 5prošlo nativnímNode, nové kanonické případy se přidají právě jednou. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Současný kód** (HEAD webu `10d4cd9a9`, na `8d61f7d` bajtově beze změny): Případ shody produkce porovnává `ratelimits` bez limitů `BOT_LIMIT` a `FORUM_LIMIT` (W-39, W-40); ostatní čtyři případy se nezměnily. Na revizi `59ddbad` vynechává případ shody i `HLAS_LIMIT` a soubor má 7 případů. `nastaveni_produkce_ma_stejne_funkce_jako_nahled_2026_12_01` porovná limity, `ai`, `main`, datum kompatibility a `d1_databases` produkce s náhledem, zkontroluje tvar ID databáze a ověří, že produkce nemá proměnné zámku Access. `nastaveni_produkce_worker_obslouzi_forum_a_hlasy_s_databazi_2026_12_01` ověří, že produkční Worker s databází vrátí na `GET /api/hlasy` 200 a bez ní 404.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/odber.test.js`

<a id="symbol-b6b0b7d7dac0fa34"></a>
### `pozadavek`

**ID:** `SYMBOL-b6b0b7d7dac0fa34` · **Umístění:** `Web-GlucoBite/web2/test/odber.test.js:26`

```javascript
(telo, { origin = ORIGIN, typ = "application/json", surove = null } = {}) =>
```

Sestaví syntetický POSTRequest pro APIodběru.

**Vstupy, výsledek, účinky a meze:** Parametr telo a volby origin defaultORIGIN,typ defaultapplication/json,surove defaultnull. Pevná URLapi/odber; Origin přidá jen při pravdivosti, body je surove??JSON.stringify(telo). Vytváří nativní Request v paměti, nic neodesílá. Chyba konstrukce se propaguje. Používají případy validace i chybných surových JSON; předchozí 18původníchpřípadů již evidované.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-31198389f438a5ca"></a>
### `falesnaSit`

**ID:** `SYMBOL-31198389f438a5ca` · **Umístění:** `Web-GlucoBite/web2/test/odber.test.js:34`

```javascript
({ turnstile = { success: true, hostname: "glucobite.app", action: "odber_novinek" }, brevo = () => new Response(null, { status: 201 }) } = {}) =>
```

Poskytne paměťový záznam volání a náhradní fetch pro dva poskytovatele.

**Vstupy, výsledek, účinky a meze:** Volitelný objekt turnstile defaultúspěšnýhostname/action a brevo default 201callback. Vrátí {volani,fetchFn}. Každý požadavek zapíše URLtext a původní volby; URLobsahující turnstile dostane JSON 200, všechno ostatní deleguje brevo(). Není síťový klient ani obecný allowlist cíle. Záznam volby neklonuje. Používají odběrové případy, předchozí vykonání bez sítě.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-b050072591899ee2"></a>
### `falesnaSit.callback#1`

**ID:** `SYMBOL-b050072591899ee2` · **Umístění:** `Web-GlucoBite/web2/test/odber.test.js:34`

```javascript
() =>
```

Dodá výchozí simulovaný úspěch rozesílací služby.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací Response s prázdným tělem a statusem 201. Událost WEB2-TEST-BREVO-DEFAULT. Je defaultparametru helperu falesnaSit, nikoli skutečné odeslání e-mailu či potvrzení adresy. Neprovádí síť a žádné soubory nemění.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-42419ecb9475ac33"></a>
### `falesnaSit.fetchFn`

**ID:** `SYMBOL-42419ecb9475ac33` · **Umístění:** `Web-GlucoBite/web2/test/odber.test.js:36`

```javascript
async (url, volby) =>
```

Zaznamená syntetické volání a vrátí odpověď podle jednoduchého rozlišení URL.

**Vstupy, výsledek, účinky a meze:** Parametry url,volby. Do uzavřeného pole přidá {url:String(url),volby}; substringturnstile vrátí ResponseJSON200, jiný cíl vrátí/awaituje brevo(). Událost WEB2-TEST-FAKE-FETCH. Výjimka callbacku se jako async odmítnutí propaguje testovanému kódu. Nepotvrzuje správnost libovolného cíle, TLSnebo externího kontraktu; předchozí RAMdůkaz není živý poskytovatel.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-f897471e66bc0c6a"></a>
### `cases.signup_api`

**ID:** `SYMBOL-f897471e66bc0c6a` · **Umístění:** `Web-GlucoBite/web2/test/odber.test.js:1`

```javascript
/* cases.signup_api : behavior group, not another executable function */
```

Shrne 18 původních případů serverové obsluhy odběru.

**Vstupy, výsledek, účinky a meze:** Témata: syntetickáDOIžádost a hlavičky, přesný vypínač, origin/typ/validace/navícpole, skutečný počet přečtených bajtů, honeypot, ochrannýhostname/action, konfigurace, simulate, duplicate, odmítnutí/limit/jiný402/nejistá síť,429ažádnáopakování, vybraná redakce logu, emailnormalizace a neznáméAPI. Náhrada fetchFn nic neodesílá. Předchozích 18jižzapočtených, ne živý test účtuBrevo/Turnstile. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/prevzeti.test.js`

<a id="symbol-f69e5b2841f75a9f"></a>
### `git`

**ID:** `SYMBOL-f69e5b2841f75a9f` · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:14`

```javascript
(repo, ...a) =>
```

Spustí nativní Git nad testovým repozitářem.

**Vstupy, výsledek, účinky a meze:** Parametry `repo` a zbylé argumenty `a`. `execFileSync` spustí `git` s `-C repo`, `-c gc.auto=0` (přidáno commitem `e514ef6`, 20. 11. 2026), testovacím jménem a e-mailem autora pro daný příkaz a s předanými argumenty; vrátí `Buffer` se standardním výstupem nebo při chybě vyhodí výjimku. Bez interpolace shellu, ale podle argumentů může repozitář měnit. Helper sám neizoluje globální konfiguraci ani hooky a neomezuje repozitář; dřívější dokumentační kopie proto měla kontroly cest, prázdné config, hooks a template a vypnutý podpis. Na HEAD webu `8d61f7d` ho volá i pomocník [`repoDostupne`](#novy-symbol-prevzeti-repodostupne) a nový případ s cestami v repozitáři aplikace, oba nad skutečným repozitářem aplikace jen čtecími příkazy (`rev-parse`, `cat-file -e`). Teď se neprováděl, skutečný projekt se tak nikdy neměnil.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-f10beb4dc0abda93"></a>
### `pripravit`

**ID:** `SYMBOL-f10beb4dc0abda93` · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:17`

```javascript
async function pripravit()
```

Vytvoří syntetický zdrojový repozitář a cílový testovací web pro importer.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, `mkdtemp` v systémovém dočasném adresáři. Na HEAD webu `8d61f7d` (commit `e514ef6`, VS-W2) zapíše šest umělých souborů podle skutečných cest repozitáře aplikace: `releases.json` (konstanta `RELEASES`, schéma 2 a prázdný seznam vydání), `compatibility.json` (schéma 2), `docs/matice-hodinek-garmin.json`, návod `docs/navody/aplikace/01.md`, zakázaný `docs/pravni/x.md` a `zname-problemy.json`. Potom Git `init`, `add`, `commit` a tag `sestava-1.0.0`, zkopíruje skutečná pravidla `prevzeti.json` webu 2 a vrátí `{koren, repo, web}`. Není kopií skutečné historie aplikace. Selhání před návratem nemá vlastní úklid. Volá ho pět z osmi případů modulu. Předchozích 5 případů běželo pouze v omezené kopii s TEMP a cestami Gitu uvnitř dokumentační složky; neomezený originál se teď nepouštěl.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-0584042e27a6834f"></a>
### `cases.importer`

**ID:** `SYMBOL-0584042e27a6834f` · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:1`

```javascript
/* cases.importer : behavior group, not another executable function */
```

Shrne pět původních případů importeru na umělém repozitáři Gitu; tři další případy souboru jsou nové symboly mimo zmrazený inventář.

**Vstupy, výsledek, účinky a meze:** Od commitu `e514ef6` (VS-W2, 20. 11. 2026) vymyšlené repo kopíruje skutečné cesty repozitáře aplikace (komentář ř. 2) a tagy mají tvar `sestava-X.Y.Z`. Původní případy ověřují, že převzetí z tagu `sestava-1.0.0` podle skutečného `prevzeti.json` webu vezme právě `src/data/compatibility.json`, `src/data/hodinky-garmin.json` a `src/data/releases.json`, zapíše manifest s commitem a nepřevezme `zname-problemy.json`; že ruční úprava převzatého souboru vrátí jednu chybu „liší se od tagu sestava-1.0.0“; že neexistující i neplatný tag skončí chybou bez manifestu; že soubor smazaný v novém tagu zmizí i z webu; a že `overPrevzeti` nad skutečným webem 2 nevrátí žádnou chybu. Komentář tohoto případu (ř. 106) už netvrdí, že manifest webu neexistuje (FIND-D3-2170). Těla původních případů se změnila (tagy, soubory, očekávané cesty); identity zůstávají jménům. Nové případy: [složkové pravidlo se zakázanými částmi cesty](#novy-symbol-prevzeti-zakazane-casti-cesty-ze-slozky-nevezme-2026-10-20), [přesná pravidla bez starých cest](#novy-symbol-prevzeti-vs-w2-pravidla-bez-starych-cest-2026-11-20) a [zdroje pravidel v repozitáři aplikace](#novy-symbol-prevzeti-vs-w2-cesty-existuji-v-repu-aplikace-2026-11-20). Předchozí kontrolovaná kopie měla stejná těla případů ve stavu `10d4cd9a9`, ochrany cest, rekurzivního mazání a Gitu a izolované config a hooks. Žádný nový import ani změna Gitu se nespouštěly; pět původních případů je již započteno. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-prevzeti-zakazane-casti-cesty-ze-slozky-nevezme-2026-10-20"></a>
### Nový symbol mimo zmrazený inventář: `prevzeti_zakazane_casti_cesty_ze_slozky_nevezme_2026_10_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:54–70`

```javascript
async () =>
```

Ověří, že pravidlo se složkou vynechá zakázané části cesty.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 55: pravidlo se složkou jako dřív u návodů dokumentace. Po [`pripravit`](#symbol-f10beb4dc0abda93) přepíše `prevzeti.json` testového webu na jediné pravidlo `docs/` → `src/x/` se zakázanými částmi `_interni` a `pravni`, přidá do vymyšleného repozitáře soubor v `docs/_interni/`, vytvoří commit a tag `sestava-1.0.1` a převezme ho. Žádá, aby manifest obsahoval `src/x/navody/aplikace/01.md` a žádnou cestu s `_interni` ani `pravni`. Úklid v `finally`. Jméno nese datum 2026_10_20, ale do souboru ho přidal commit `e514ef6` (20. 11. 2026); nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-prevzeti-vs-w2-pravidla-bez-starych-cest-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `prevzeti_vs_w2_pravidla_bez_starych_cest_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:110–119`

```javascript
async () =>
```

Ověří přesná pravidla `prevzeti.json` webu bez starých cest.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 111: dřívější pravidla čekala návody a karty z `docs-public/` a `zname-problemy.json`, nic z toho nebude. Případ čte skutečné `prevzeti.json` webu 2 a žádá přesně tři povolená pravidla v tomto pořadí: `releases.json` → `src/data/releases.json`, `compatibility.json` → `src/data/compatibility.json` a `docs/matice-hodinek-garmin.json` → `src/data/hodinky-garmin.json`; zakázané části musí obsahovat `_interni`, `pravni`, `tester`, `zaznamy`, `.env`, `.key`, `.pem` a `key.properties`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-prevzeti-repodostupne"></a>
### Nový symbol mimo zmrazený inventář: `repoDostupne` v `prevzeti.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:122–125`

```javascript
(() => { … })()
```

Při načtení modulu zjistí, zda je dostupný repozitář aplikace.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce; hodnota se spočítá jednou při importu modulu. Přes helper [`git`](#symbol-f69e5b2841f75a9f) zjistí, zda `REPO_APLIKACE` je pracovní strom Gitu (`rev-parse --is-inside-work-tree`), a zda v něm existuje složka `backend`; jakákoli chyba vrátí `false`. Komentář ř. 121: bez repozitáře aplikace (CI v Dockeru, GitHub) se případ přeskočí. Hodnota řídí přeskočení případu [`prevzeti_vs_w2_cesty_existuji_v_repu_aplikace_2026_11_20`](#novy-symbol-prevzeti-vs-w2-cesty-existuji-v-repu-aplikace-2026-11-20). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-prevzeti-vs-w2-cesty-existuji-v-repu-aplikace-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `prevzeti_vs_w2_cesty_existuji_v_repu_aplikace_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/prevzeti.test.js:126–132`

```javascript
async () =>
```

Ověří, že zdroje pravidel převzetí v repozitáři aplikace opravdu jsou.

**Vstupy, výsledek, účinky a meze:** Bez dostupného repozitáře aplikace se přeskočí. Jinak pro každé povolené pravidlo skutečného `prevzeti.json` webu 2 odstraní koncové lomítko ze zdroje a žádá, aby `git cat-file -e HEAD:<cesta>` v repozitáři aplikace neskončil chybou. Repozitář jen čte. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/zamek.test.js`

<a id="symbol-fd09e73c232f89ef"></a>
### `b64url`

**ID:** `SYMBOL-fd09e73c232f89ef` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:12`

```javascript
(data) =>
```

Převede testové bajty nebo text na base64url.

**Vstupy, výsledek, účinky a meze:** Parametr data předá Buffer.from a toString(base64url), výsledek text bez běžného paddingu. Nepodporovaný vstup může vyhodit; nešifruje ani neověřuje podpis. Volá podepis a případy změny JWTobsahu/alg. Klíče i tokeny jsou syntetické v paměti, předchozí 18případů nemělo skutečný účetAccess.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-1ee613691cdcdf12"></a>
### `podepis`

**ID:** `SYMBOL-1ee613691cdcdf12` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:18`

```javascript
async (obsah, { hlava = { alg: "RS256", kid: KID, typ: "JWT" }, soukromy = klic.privateKey } = {}) =>
```

Vytvoří skutečně podepsaný syntetický RS256token pro negativní i kladné případy.

**Vstupy, výsledek, účinky a meze:** Parametry obsah,volitelná hlava defaultalgRS256/kidKID/typJWT a soukromy defaulttestprivateKey. JSON/base64url obě části, WebCryptosign nad UTF8h.payload, připojí base64url podpis a vrátí Promise text. Kryptografické chyby propaguje. Používá dva náhodně vytvořené testové klíče v RAM, nikoli privátní přihlašovací klíč nebo živý token. Tento modul byl vykonaný dříve, teď se nové klíče nevytvářely.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-f23b5261c59fac6b"></a>
### `ted`

**ID:** `SYMBOL-f23b5261c59fac6b` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:23`

```javascript
() =>
```

Vrátí aktuální testový čas v celých unixových sekundách.

**Vstupy, výsledek, účinky a meze:** Bez argumentů Math.floor(Date.now()/1000). Jednotka sekundyUTCod epochy; používá skutečný hodinový zdroj procesu, nikoli pevný klinický čas. Volají platnyObsah a expirace. Netestuje synchronizaci hodin Cloudflare; původní podpisové případy se neopakují.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-0a97d0d3d7f22ca3"></a>
### `platnyObsah`

**ID:** `SYMBOL-0a97d0d3d7f22ca3` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:24`

```javascript
() => (
```

Vytvoří výchozí syntetický JWTpayload se správným týmem a publikem.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací aud=[AUD],iss=TYM,exp=ted()+3600,iat=ted() a testemail. Tedy hodinová platnost od hodin testu, ne nastavení platnosti skutečnéhoAccess. Volá mnoho zámkových případů, které pole přepisují. Nečte účet ani tajné údaje a žádný token neposílá mimo paměťový Worker.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-13431f330571ecfc"></a>
### `fetch`

**ID:** `SYMBOL-13431f330571ecfc` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:30`

```javascript
async () =>
```

Vrátí statickou syntetickou HTMLkostru pro testy assetbindingu.

**Vstupy, výsledek, účinky a meze:** Bez využitých argumentů vrací PromiseResponse200text/html. Je metoda env.ASSETS, ne globální síťový fetch. Událost WEB2-TEST-ASSET-SKELETON. Pomáhá rozlišit odmítnutí zámkem od propustného stavu a hlaviček; nečte dist nebo skutečný hosting.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-8b23b5d40a07190a"></a>
### `pozadavek`

**ID:** `SYMBOL-8b23b5d40a07190a` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:32`

```javascript
(token, cesta = "/") =>
```

Sestaví syntetický požadavek na doménu náhledu s případným AccessJWT.

**Vstupy, výsledek, účinky a meze:** Parametry token a cesta default/. Pravdivý token vloží Cf-Access-Jwt-Assertion, jinak nemá hlavičku. Vrací Request v paměti; neprovádí HTTPspojení. Cesta se připojí k pevné testované doméně. Případy volají Worker přímo, nezjišťují skutečný Accessproxy nebo routováníDNS.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-dd52ecddbf7f59c6"></a>
### `certsOdpoved`

**ID:** `SYMBOL-dd52ecddbf7f59c6` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:36`

```javascript
() =>
```

Vrátí výchozí JSONseznam veřejného testového klíče.

**Vstupy, výsledek, účinky a meze:** Bez argumentů Response.json({keys:[verejny]}). Proměnnou testy přepisují pro nedostupné klíče a beforeEach ji obnovuje. Nečte certifikát ze sítě; je řízenou odpovědí pro nahrazený globalfetch. Dřívější modul generoval veřejný JWKjen z RAMtestklíče.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-0b118d41cddf8b5e"></a>
### `callback#1`

**ID:** `SYMBOL-0b118d41cddf8b5e` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:37`

```javascript
async (url) =>
```

Nahradí globální síť při testu zámku kontrolovanou JWKSodpovědí.

**Vstupy, výsledek, účinky a meze:** Parametr url musí podle assert přesně odpovídat TYM/cdn-cgi/access/certs, potom zvýší certsVolani a vrátí certsOdpoved(). Událost WEB2-TEST-JWKS-FETCH. Při jiném cíli vyhodí místo skutečného požadavku. Nahrazuje globalThis.fetch v izolovaném testovém procesu, neobnovuje jej uvnitř tohoto callbacku. Není knihovna určená k importu do produkční aplikace.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-192d6ab4d5218bb7"></a>
### `callback#2`

**ID:** `SYMBOL-192d6ab4d5218bb7` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:42`

```javascript
() =>
```

Obnoví paměť zámku a výchozí odpověď před každým případem.

**Vstupy, výsledek, účinky a meze:** Bez argumentů zavolá _vymazMezipamet, nastaví čítačcertsVolani=0 a nahradí certsOdpoved novým callbackem s veřejným testklíčem. Událost WEB2-TEST-ACCESS-BEFORE-EACH. Nesmaže skutečný cache serveru ani klíče účtu; mění pouze importovanou testovanou instanci. Předchozí nativní testový runner tuto izolaci vykonal, teď nic neresetované.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-3ebbc07f27b52310"></a>
### `callback#2.callback#1`

**ID:** `SYMBOL-3ebbc07f27b52310` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:45`

```javascript
() =>
```

Dodá obnovenou výchozí JWKSodpověď po resetu případu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací Response.json({keys:[verejny]}). Událost WEB2-TEST-JWKS-RESET-RESPONSE. Nahrazuje proměnnou certsOdpoved, nesahá na síť a nevytváří nové RSAklíče. Od původního initialcallbacku se liší jen místem obnovy životního cyklu.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="symbol-9994aa7f72739d80"></a>
### `cases.preview_access`

**ID:** `SYMBOL-9994aa7f72739d80` · **Umístění:** `Web-GlucoBite/web2/test/zamek.test.js:1`

```javascript
/* cases.preview_access : behavior group, not another executable function */
```

Shrne 18 původních případů zámku náhledu.

**Vstupy, výsledek, účinky a meze:** Skutečně podepsané RAMJWTtestují chybějící/neplatný token,podpis/změnuobsahu,exp,aud/iss,alg/kid,tvarhlavičky,konfiguraci/klíče,nepřesnýREZIM,produkční/náhledovouCSP,robots/APIzámek,platnýprůchod/JWKScache,audstring,404 a vypnutýodběr. Modulepřiimportu vytváří 2RSAklíče a přepíše globalfetch; není pasivní produkční knihovna. Předchozích 18jižzapočtených, žádný skutečnýAccess/provider. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/bez-inline.test.js`

<a id="symbol-c514936698d05c6f"></a>
### `cases.bez_inline`

**ID:** `SYMBOL-c514936698d05c6f` · **Umístění:** `Web-GlucoBite/web2/test/bez-inline.test.js:1`

```javascript
/* cases.bez_inline : behavior group, not another executable function */
```

Shrne čtyři původní případy převodu inline kódu do souborů; pátý případ souboru je nový symbol mimo zmrazený inventář.

**Vstupy, výsledek, účinky a meze:** Původní případy ověřují zachování atributů a existujícího `src`, ponechání dat JSON, sdílení stejných deklarací `style` s `!important` a nepřidání odkazu na CSS na stránku bez vlastních stylů. Nový případ [`bez_inline_svetly_vzhled_uz_v_html_2026_11_17`](#novy-symbol-bez-inline-svetly-vzhled-uz-v-html-2026-11-17) žádá světlý vzhled už v elementu `html`. Mapové vstupy jsou syntetické, žádný prohlížeč ani hook Astra. Na HEAD webu `8d61f7d` mají původní případy stejná těla; tři z nich jsou o sedm řádků níž. Čtyři původní případy již prošly v předchozím dokumentačním ověření buildu a nezapočítávají se znovu; nový případ se nespouštěl. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bez-inline-svetly-vzhled-uz-v-html-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `bez_inline_svetly_vzhled_uz_v_html_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bez-inline.test.js:19–23`

```javascript
() =>
```

Ověří, že převod HTML nastaví světlý vzhled už v elementu `html`.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 18 (17. 11. 2026): bez JavaScriptu zůstávaly návody tmavé, protože světlý vzhled nastavoval až skript `/tema.js`. Vstupem je syntetické HTML s `data-theme="dark"` v elementu `html` i v odstavci. Test žádá, aby `prepisHtml` s prázdnými mapami skriptů a stylů vrátil přesně totéž HTML, jen element `html` má `data-theme="light"`; odstavec si hodnotu `dark` ponechá. Neověřuje prohlížeč, skript `/tema.js` ani vzhled sestavených stránek. Nový případ mimo zmrazený inventář (přidal ho commit `88d71da`, 17. 11. 2026), nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/vydani.test.js`

<a id="symbol-b893c8740df5c549"></a>
### `cases.release_format`

**ID:** `SYMBOL-b893c8740df5c549` · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:1`

```javascript
/* cases.release_format : behavior group, not another executable function */
```

Shrne dva původní případy formátu zástupných vydání; oba jsou na HEAD webu `8d61f7d` vyřazené a soubor má šest nových případů a tři nové pomocné definice mimo zmrazený inventář.

**Vstupy, výsledek, účinky a meze:** Původní případy (schéma 1: tři části, pořadí server → aplikace → widget a stav „nevíme“) nahradil commit `e514ef6` (web2 0.137.0, 20. 11. 2026, schéma 2 sestav); jejich identity zůstávají jako vyřazené jednotky. Nové případy importují z `src/data/vydani-schema.mjs` funkce `overSestavy` a `vyberSestavy` a konstanty `PORADI_CASTI` a `DRUHY_KOMPATIBILITY`. Kontrolují pořadí pěti částí sestavy, označená zástupná data ve schématu 2, osmnáct vadných úprav dat, z nichž každá musí být chybou kontroly (chybějící údaj nikdy není stav „nevíme“), výběr dat pro náhled a produkci, převzaté soubory webu a soubory sestav v repozitáři aplikace. Dva případy se podmíněně přeskakují: bez převzatého `src/data/releases.json` a bez dostupného repozitáře aplikace. Repozitář aplikace se čte jen přes `git show HEAD:…`. Dva původní případy již v předchozí sadě 9 souborů, bez nového započtení; nové případy se nespouštěly. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-zastupna"></a>
### Nový symbol mimo zmrazený inventář: `zastupna` ve `vydani.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:14`

```javascript
async () =>
```

Načte zástupná data sestav webu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů. Přečte `src/data/vydani.zastupne.json` z kořene webu 2 (`WEB2`) jako UTF-8 a vrátí výsledek `JSON.parse`; chyba čtení nebo neplatný JSON se předá volajícímu případu. Soubor nemění. Volají ho tři případy modulu (zástupná data, chybějící údaje, výběr dat). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-kopie"></a>
### Nový symbol mimo zmrazený inventář: `kopie` ve `vydani.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:15`

```javascript
(x) =>
```

Vytvoří nezávislou kopii dat přes JSON.

**Vstupy, výsledek, účinky a meze:** Parametr `x`. Vrátí `JSON.parse(JSON.stringify(x))`, tedy kopii bez sdílených odkazů; hodnoty, které JSON nezná, se nezachovají. Případy ji používají, aby úprava jednoho vstupu nezměnila zástupná data pro další úpravy: dvakrát v cyklu případu s chybějícími údaji a jednou pro vadná data v případu výběru. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-schema2-poradi-casti-server-dohled-aplikace-widget-cifernik-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_schema2_poradi_casti_server_dohled_aplikace_widget_cifernik_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:17–20`

```javascript
() =>
```

Ověří pořadí částí sestavy a druhy kompatibility ve schématu 2.

**Vstupy, výsledek, účinky a meze:** Žádá, aby `PORADI_CASTI` z `src/data/vydani-schema.mjs` bylo přesně server, dohled, aplikace, widget, ciferník (`cifernik`) a `DRUHY_KOMPATIBILITY` přesně dohled, aplikace, widget, ciferník. Čte jen exportované konstanty. Nový případ mimo zmrazený inventář (commit `e514ef6`, schéma 2 sestav), nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-zastupna-data-jsou-schema2-a-oznacena-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_zastupna_data_jsou_schema2_a_oznacena_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:22–29`

```javascript
async () =>
```

Ověří, že zástupná data sestav jsou ve schématu 2, označená a projdou kontrolou.

**Vstupy, výsledek, účinky a meze:** Přes [`zastupna`](#novy-symbol-vydani-zastupna) načte zástupná data a žádá značku `zastupne` rovnou `true` (zpráva testu: produkční kontrola taková data nepustí), schéma 2 v částech `releases` i `compatibility`, prázdný seznam chyb z `overSestavy` a u každého vydání tag `sestava-` s číslem verze. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-chybejici-udaj-je-chyba-nikdy-nevime-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_chybejici_udaj_je_chyba_nikdy_nevime_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:31–61`

```javascript
async () =>
```

Ověří, že každý chybějící nebo nepovolený údaj sestavy je chyba kontroly, nikdy stav „nevíme“.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 32 uvádí, že dřívější web kreslil u chybějícího řádku nebo údaje `server_min` stav „nevíme“. Případ projde 18 úprav zástupných dat; každou provede na nezávislých kopiích ([`kopie`](#novy-symbol-vydani-kopie)) a žádá, aby `overSestavy` vrátila aspoň jednu chybu odpovídající očekávanému regulárnímu výrazu. Úpravy: chybějící řádek kompatibility aplikace a ciferníku, prázdný `server_min`, stav `nevime` v kompatibilitě i v popisech stavů, symbol otazníku v textu shrnutí, starší verze bez konkrétního omezení, chybějící část dohled a ciferník, neznámá část, prázdný název, špatný tag, staré pořadí aktualizace, verze bez tvaru X.Y.Z, nejnovější sestava není první, nesouhlasná `sestava`, neznámý štítek a schéma 1. Ověřuje znění chyb kontroly, ne vykreslené stránky. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-vyber-dat-nahled-produkce-a-prazdne-vydani-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_vyber_dat_nahled_produkce_a_prazdne_vydani_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:63–82`

```javascript
async () =>
```

Ověří, která data sestav web použije v náhledu a v produkci.

**Vstupy, výsledek, účinky a meze:** Volá `vyberSestavy`: bez převzatých dat i s prázdným seznamem vydání vrátí náhled zástupná data, produkce skončí chybou (bez skutečných sestav, respektive s prázdným `"vydani": []`); převzatý jen jeden ze dvou souborů je podle komentáře ř. 71 chyba v obou režimech (případ to ověřuje v náhledu); skutečná data podle schématu se použijí i v produkci (první vydání `1.0.1`); vadná data (chybějící řádek kompatibility widgetu) i zástupná data bez značky skončí chybou. Komentář ř. 66 popisuje prázdný seznam vydání jako tehdejší stav repozitáře aplikace. Nový případ mimo zmrazený inventář, nespouštěl se.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Bez převzatých dat i s prázdným seznamem vydání vrací zástupná data jen starý náhled (`produkce: false` bez `jakoWww`). Pro produkci, pro náhled s `jakoWww` i pro obojí případ žádá prázdný stav `{ zastupne: false, prazdne: true, vydani: [], kompatibilita: null }`; chyba produkce bez sestav z případu zmizela. Ostatní kontroly zůstaly. Nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-prevzata-data-webu-odpovidaji-schematu-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_prevzata_data_webu_odpovidaji_schematu_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:84–89`

```javascript
async () =>
```

Ověří převzaté soubory sestav webu, pokud existují.

**Vstupy, výsledek, účinky a meze:** Případ se přeskočí, když `src/data/releases.json` webu 2 neexistuje (důvod přeskočení: soubor zatím není převzatý). Jinak čte `releases.json` a `compatibility.json`: s neprázdným seznamem vydání žádá prázdný seznam chyb z `overSestavy`, jinak aspoň schéma 2. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-repodostupne"></a>
### Nový symbol mimo zmrazený inventář: `repoDostupne` ve `vydani.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:92–95`

```javascript
(() => { … })()
```

Při načtení modulu zjistí, zda je dostupný repozitář aplikace.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce; hodnota se spočítá jednou při importu modulu. Vrátí `true`, jen když v adresáři `REPO_APLIKACE` (dvě úrovně nad webem 2) existuje složka `backend` a `git -C … -c gc.auto=0 rev-parse --is-inside-work-tree` vypíše `true`; jakákoli chyba vrátí `false`. Git by spouštěla jen ke čtení. Hodnota řídí přeskočení případu [`vydani_data_v_repu_aplikace_jsou_schema2_2026_11_20`](#novy-symbol-vydani-data-v-repu-aplikace-jsou-schema2-2026-11-20). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vydani-data-v-repu-aplikace-jsou-schema2-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `vydani_data_v_repu_aplikace_jsou_schema2_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vydani.test.js:96–104`

```javascript
() =>
```

Ověří soubory sestav v repozitáři aplikace (jen čtení).

**Vstupy, výsledek, účinky a meze:** Bez dostupného repozitáře aplikace se přeskočí. Jinak přes vnořenou funkci čte `releases.json` a `compatibility.json` příkazem `git show HEAD:…` v repozitáři aplikace (jen čtení, `gc.auto=0`) a žádá schéma 2 v obou souborech, všechny `DRUHY_KOMPATIBILITY` jako klíče `compatibility.json` a s neprázdným seznamem vydání prázdný seznam chyb z `overSestavy`. Pracovní strom ani historii repozitáře nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/zname-problemy.test.js`

<a id="symbol-007f358b0b7e6d05"></a>
### `cases.known_issue_format`

**ID:** `SYMBOL-007f358b0b7e6d05` · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy.test.js:1`

```javascript
/* cases.known_issue_format : behavior group, not another executable function */
```

Shrne dva původní případy zástupných známých problémů; jeden z nich je na HEAD webu `8d61f7d` vyřazený a nahradil ho nový symbol mimo zmrazený inventář.

**Vstupy, výsledek, účinky a meze:** Původní případ formátu (ř. 11–29, beze změny) čte zástupná data `src/data/zname-problemy.zastupne.json`: schéma 1, jedinečné ID tvaru `ZP-` s číslem, povolenou oblast a stav, povinné texty, datum aktualizace, vazbu stavu opraveno na verzi opravy, číslo hlášení na GitHubu nebo null a značku zástupných dat. Druhý původní případ, který žádal povolený převod `zname-problemy.json` v `prevzeti.json`, na HEAD není (commit `e514ef6`, 20. 11. 2026). Nový případ [`zname_problemy_json_se_neprebira_zdroj_je_dokumentace_2026_11_20`](#novy-symbol-zname-problemy-json-se-neprebira-zdroj-je-dokumentace-2026-11-20) žádá opak: v `prevzeti.json` žádné pravidlo pro známé problémy a v `prevzeti-dokumentace.json` zdroj `ZNAME-PROBLEMY.md`. Úvodní komentář souboru (ř. 1) dál uvádí, že test poslouží i pro převzatý `zname-problemy.json`, což s novým případem nesouhlasí (FIND-D3-3445). Neověřují aktuálnost ani pravdivost samotné vady, podpis manifestu ani libovolná převzatá data. Dva původní případy již v předchozí sadě 9 souborů a nově se nepřičítají; nový případ se nespouštěl. Dohledatelný seznam všech názvů a mapu členů poskytuje pracovní evidence a závěrečný katalog reference.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).


<a id="novy-symbol-zname-problemy-json-se-neprebira-zdroj-je-dokumentace-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `zname_problemy_json_se_neprebira_zdroj_je_dokumentace_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy.test.js:33–38`

```javascript
async () =>
```

Ověří, že web nepřebírá `zname-problemy.json` a známé problémy bere z dokumentace.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 31–32 (VS-W2, 20. 11. 2026): `zname-problemy.json` v repozitáři aplikace nebude a známé problémy jsou jen v `ZNAME-PROBLEMY.md` dokumentace (sada `prevzeti-dokumentace.json`); dřív test chtěl opak. Případ čte `prevzeti.json` webu 2 a žádá, aby žádné povolené pravidlo nemělo ve zdroji text `zname-problemy` (bez ohledu na velikost písmen). Potom čte `prevzeti-dokumentace.json` a žádá povolené pravidlo se zdrojem přesně `ZNAME-PROBLEMY.md`. Obsah známých problémů ani samotné převzetí neověřuje. Nahrazuje vyřazený případ `zname_problemy_prevzeti_je_povolene_2026_10_21`, který žádal opak; staré identitě se nový případ nepřiřazuje. Nový případ mimo zmrazený inventář (commit `e514ef6`), nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/bocni-menu.test.js`

Testy bočního menu podle části webu (komentář ř. 1, 20. 11. 2026). Importují `menuCasti`, `cestaStranky` a `NADPIS_JINDE` ze `src/components/sl/bocni-menu.mjs`. Konstanta `MENU` (ř. 9–20) je syntetické menu se třemi částmi: Návody (tři podskupiny), Jak aplikace počítá a Pro vývojáře se skupinou Dokumentace; poslední dvě jsou sbalené. Případy čtou jen exportované funkce a jeden konfigurační soubor, web nesestavují. Nový modul na této stránce (revize webu `8d61f7d`, 71 řádků, 7 případů); otisk SHA-256 obsahu v LF `d6b04eab74b4e487263364c06a41b224aace59c84dca4d5925d99af581127a45`. Nic se nespouštělo.

<a id="novy-symbol-bocni-menu-odkaz"></a>
### Nový symbol mimo zmrazený inventář: `odkaz` v `bocni-menu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:7`

```javascript
(label, href, isCurrent = false) =>
```

Vytvoří syntetickou položku menu typu odkaz.

**Vstupy, výsledek, účinky a meze:** Parametry `label`, `href` a `isCurrent` (výchozí `false`). Vrátí objekt `{ type: "link", label, href, isCurrent, badge: undefined, attrs: {} }` ve tvaru položky bočního menu Starlight. Nic nemění. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-skupina"></a>
### Nový symbol mimo zmrazený inventář: `skupina` v `bocni-menu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:8`

```javascript
(label, entries, collapsed = false) =>
```

Vytvoří syntetickou skupinu menu.

**Vstupy, výsledek, účinky a meze:** Parametry `label`, `entries` a `collapsed` (výchozí `false`). Vrátí objekt `{ type: "group", label, entries, collapsed, badge: undefined }`. Nic nemění. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-popisky"></a>
### Nový symbol mimo zmrazený inventář: `popisky` v `bocni-menu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:21`

```javascript
(menu) =>
```

Vrátí popisky položek horní úrovně menu.

**Vstupy, výsledek, účinky a meze:** Parametr `menu`. Vrátí pole hodnot `label` v pořadí položek. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-jinde"></a>
### Nový symbol mimo zmrazený inventář: `jinde` v `bocni-menu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:22`

```javascript
(menu) =>
```

Vrátí odkazy skupiny s nadpisem `NADPIS_JINDE`.

**Vstupy, výsledek, účinky a meze:** Parametr `menu`. Najde položku s popiskem `NADPIS_JINDE` a vrátí její položky jako dvojice `[label, href]`. Když skupina chybí, vyhodí výjimku `TypeError` (čtení vlastnosti nedefinované hodnoty), takže případ selže. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-cesta-bez-html-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_cesta_bez_html_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:24–28`

```javascript
() =>
```

Ověří, že `cestaStranky` odstraní příponu `.html` a koncové lomítko.

**Vstupy, výsledek, účinky a meze:** Žádá `/navody/server` pro `/navody/server.html`, `/dokumentace` pro `/dokumentace/` a beze změny `/` pro kořen. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-navody-jen-navody-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_navody_jen_navody_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:30–34`

```javascript
() =>
```

Ověří, že stránka návodu dostane jen menu návodů a odkazy na ostatní části.

**Vstupy, výsledek, účinky a meze:** Pro cestu `/navody/server/mini-pc` žádá horní úroveň přesně ze tří podskupin Návodů a skupiny `NADPIS_JINDE`; ta obsahuje odkazy na Jak aplikace počítá (`/jak-se-pocita`), Pro vývojáře (`/pro-vyvojare`) a Dokumentace (`/dokumentace`). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-dokumentace-jen-vyvojari-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_dokumentace_jen_vyvojari_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:36–43`

```javascript
() =>
```

Ověří menu na stránce dokumentace a to, že se původní menu nemění.

**Vstupy, výsledek, účinky a meze:** Pro `/dokumentace/changelog.html` žádá horní úroveň `Pro vývojáře` a `NADPIS_JINDE`; vlastní část i vnořená skupina Dokumentace jsou otevřené, odkazy jinam vedou na Návody a Jak aplikace počítá. Původní `MENU[2]` zůstává sbalené, funkce tedy vstup nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-jak-se-pocita-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_jak_se_pocita_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:45–49`

```javascript
() =>
```

Ověří menu na stránce Jak aplikace počítá.

**Vstupy, výsledek, účinky a meze:** Pro `/jak-se-pocita` žádá horní úroveň `Jak aplikace počítá` a `NADPIS_JINDE` a otevřenou vlastní část. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-produkce-bez-dokumentace-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_produkce_bez_dokumentace_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:51–56`

```javascript
() =>
```

Ověří menu bez Dokumentace (jako v produkci) a cestu mimo části webu.

**Vstupy, výsledek, účinky a meze:** S menu, kde Pro vývojáře je jen odkaz bez skupiny Dokumentace, žádá pro `/navody` odkazy jinam jen na Jak aplikace počítá a Pro vývojáře. Pro cestu `/neco-jineho` mimo části webu (komentář ř. 54: nemá nastat) žádá vrácení téhož objektu `MENU`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-v-konfiguraci-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_v_konfiguraci_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:58–64`

```javascript
async () =>
```

Ověří, že konfigurace Astra používá vlastní boční menu.

**Vstupy, výsledek, účinky a meze:** Čte `astro.config.mjs` jako text. Žádá náhradu komponenty `Sidebar` souborem `./src/components/sl/BocniMenu.astro`, žádný text „Krok 1: vyberte si“ (připomínka 15 v komentáři ř. 61) a konstantu `MIMO_MENU` se seznamem `["navody/sestaveni"]` (připomínka 18: rozcestník Sestavení v menu není). Soubor nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bocni-menu-otevre-skupinu-s-touto-strankou-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `bocni_menu_otevre_skupinu_s_touto_strankou_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/bocni-menu.test.js:66–71`

```javascript
() =>
```

Ověří, že se otevře skupina, která obsahuje aktuální stránku.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 67: Starlight označí jako aktuální jen první výskyt odkazu, proto se skupina Krok 1 podrobně otevírá podle cesty. Pro `/navody/server.html` žádá skupinu `Krok 1 podrobně: vlastní server` otevřenou, pro `/navody` sbalenou. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/dokumentace.test.js`

Testy převzaté dokumentace na webu (komentář ř. 1–2, 16. 11. 2026): sada převzetí `dokumentace`, adresy stránek, přepis odkazů při vykreslení, seznam vyřazených souborů a hromadná registrace stránek v kontrole výstupu. Importují `prevzit`, `overPrevzeti` a `souborySady` z `scripts/prevzit-dokumentaci.mjs`, `zkontroluj` z `scripts/kontrola-dist.mjs`, `spocitejVyrazene` a `duvodyVyrazeni` ze `scripts/dokumentace-kontrola.mjs` a funkce jádra ze `src/dokumentace/jadro.mjs`. Konstanty: `WEB2` (kořen webu 2), `SOUBORY` (devět syntetických cest exportu), `MAPA` (mapa adres z `sestavMapu`, soubor `docs/uzivatel/vyrazeny.md` vyřazený) a `ZNACKA` (odstavec se značkou původu `data-dokumentace-zdroj` o 40 znacích). Jeden případ vytváří dočasné repozitáře Gitu, dva čtou skutečný web 2 a jeho převzatá data. Nový modul na této stránce (revize webu `8d61f7d`, 232 řádků, 9 případů); otisk SHA-256 obsahu v LF `b889a1ee2afee1beee859b0fb2448d781b839a9c58deb9e74580f1ae1ddbaa02`. Nic se nespouštělo.

<a id="novy-symbol-dokumentace-git"></a>
### Nový symbol mimo zmrazený inventář: `git` v `dokumentace.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:19`

```javascript
(repo, ...a) =>
```

Spustí Git ve zvoleném dočasném repozitáři.

**Vstupy, výsledek, účinky a meze:** Parametry `repo` a zbylé argumenty `a`. `execFileSync` spustí `git -C repo` s testovacím jménem a e-mailem v doméně `example` pro daný příkaz a s předanými argumenty; vrátí `Buffer` se standardním výstupem, chyba vyhodí výjimku. Na rozdíl od helperu `git` v `prevzeti.test.js` nepřidává `-c gc.auto=0`. Bez interpolace shellu; podle argumentů repozitář mění, případ ho volá jen nad dočasným repozitářem. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-sada-prevzeti-ma-vlastni-pravidla-a-manifest-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_sada_prevzeti_ma_vlastni_pravidla_a_manifest_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:27–71`

```javascript
async () =>
```

Ověří převzetí sady `dokumentace` s vlastními pravidly a manifestem a bajtovou shodu.

**Vstupy, výsledek, účinky a meze:** V dočasné složce vytvoří repozitář exportu (README s konci řádků CRLF, stránka deníku, soubor v zakázané složce `pravni`, binární obrázek a soubor mimo povolené cesty), commit a web s pravidly `prevzeti-dokumentace.json` (repozitář `../export`, převody `README.md` a `docs/`, zakázaná část `pravni`) a s původním manifestem `prevzato.json`. Žádá, aby `prevzit({ tag: commit, web, sada: "dokumentace" })` převzalo přesně README, obrázek a deník, zapsalo commit a manifest `prevzato-dokumentace.json` a původní `prevzato.json` nezměnilo. Převzaté soubory musí být bajtově shodné se zdrojem (CRLF i binární data) a `overPrevzeti` nevrátí chybu; po ruční úpravě deníku vrátí přesně jednu chybu „liší se od tagu“. Úklid ve `finally`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-jmena-sady-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_jmena_sady_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:73–77`

```javascript
() =>
```

Ověří jména souborů pravidel a manifestu podle sady.

**Vstupy, výsledek, účinky a meze:** Bez sady žádá `prevzeti.json` a `prevzato.json`, pro sadu `dokumentace` `prevzeti-dokumentace.json` a `prevzato-dokumentace.json`; jméno `../x` musí vyhodit chybu „neplatná sada“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-adresy-stranek-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_adresy_stranek_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:79–101`

```javascript
() =>
```

Ověří adresy stránek dokumentace na webu a vyrobený obsah složek.

**Vstupy, výsledek, účinky a meze:** Žádá adresy `cestaWebu` (README → `/dokumentace`, `docs/README.md` → `/dokumentace/rozcestnik`, README složky → adresa složky, ostatní stránky podle cesty, `CHANGELOG.md` → `/dokumentace/changelog`, `LICENSE-DOCS.md` → `/dokumentace/license-docs`, Známé problémy → `CESTA_ZNAMYCH_PROBLEMU`, obrázek → `null`) a adresu přílohy z `cestaPrilohy`. Dvě stránky na jedné adrese musí vyhodit chybu se slovy „stejnou adresou“. Vyřazený soubor v mapě není; složky bez vlastního rozcestníku (`docs/api`, `docs/api/operace`) dostanou vyrobený obsah a jsou mezi `vsechnyCesty`. Při vyřazeném `docs/README.md` je obsah složky na jeho adrese a odkazy na README vedou tam; odkaz na složku `../api/` vede na její obsah. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-prepis-odkazu-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_prepis_odkazu_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:103–124`

```javascript
() =>
```

Ověří přepis relativních odkazů převzaté stránky na adresy webu.

**Vstupy, výsledek, účinky a meze:** Pro stránku deníku žádá od `prelozOdkaz`: odkazy na README podle úrovně (složka, rozcestník, úvod), odkaz na stránku a na složku (vede na její README); samotná kotva zůstane (`null`), kotva na téže stránce se zkrátí na `#část`, odkaz s kotvou na jinou stránku vede na její začátek (pravidlo webu), jen Známé problémy kotvu podrží. Odkazy ven a `mailto:` zůstanou beze změny, obrázek vede na adresu přílohy a neexistující soubor, vyřazený soubor i cesta mimo export jsou mrtvé (`{ mrtvy: true }`). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-uprava-html-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_uprava_html_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:126–143`

```javascript
() =>
```

Ověří úpravu vykresleného HTML převzaté stránky.

**Vstupy, výsledek, účinky a meze:** Na syntetickém HTML žádá od `upravHtml`: přepsaný odkaz na README, odkaz na vyřazený soubor jako `span` s třídou `gb-dok-bez-odkazu` (jméno souboru nezůstane), odkaz ven beze změny, zástupný obrázek Astra jako `img` s adresou přílohy, popiskem a líným načítáním, odstraněné `script`, `iframe`, `style` a obsluhy událostí, výzvu `[!WARNING]` jako blok s nadpisem „Upozornění“ a odkaz na kotvu titulku převedený na `#_top`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-vykresleni-titulek-z-prvniho-nadpisu-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_vykresleni_titulek_z_prvniho_nadpisu_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:145–154`

```javascript
async () =>
```

Ověří titulek, popis a nadpisy vykreslené stránky.

**Vstupy, výsledek, účinky a meze:** Od `vykresli` žádá titulek z prvního nadpisu bez formátování, tělo bez `h1` (nadpis zobrazuje šablona), popis z prvního odstavce, seznam nadpisů s jediným nadpisem druhé úrovně a přepsaný odkaz na rozcestník. `titulekZMarkdownu` vezme první nadpis bez zpětných apostrofů, bez nadpisu vrátí náhradní text. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-soubor-se-zakazanou-formulaci-se-vyradi-ne-upravi-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_soubor_se_zakazanou_formulaci_se_vyradi_ne_upravi_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:156–165`

```javascript
async () =>
```

Ověří, že soubor se zakázanou formulací se vyřadí s důvodem a neupraví.

**Vstupy, výsledek, účinky a meze:** Běžný text nemá důvod k vyřazení. Komentář ř. 159 (17. 11. 2026, mírnější sada pro dokumentaci): poctivý technický zápor „není zaručeno“ projde. Text se jménem jiného systému, který pravidla webu zakazují, musí dát přesně jeden důvod se jménem pravidla a výřezem textu. Soubor se nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-web-ma-neporuseny-snimek-a-aktualni-seznam-vyrazenych-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_web_ma_neporuseny_snimek_a_aktualni_seznam_vyrazenych_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:167–197`

```javascript
async () =>
```

Ověří skutečný web 2: neporušený snímek dokumentace, aktuální seznam vyřazených a menu.

**Vstupy, výsledek, účinky a meze:** Čte skutečný web 2, ne syntetická data. Žádá, aby `overPrevzeti(WEB2, "dokumentace")` nevrátilo chybu, sada existovala se 40znakovým commitem, commit v `dokumentace-vyrazene.json` byl commit sady a vyřazené soubory odpovídaly výpočtu `spocitejVyrazene`; každý vyřazený soubor je ve snímku a má aspoň jeden důvod. Menu má 5 až 20 položek horní úrovně jen na stránky dokumentace a Známé problémy, mapa obsahuje úvodní stránku i Známé problémy, vyrobené obsahy složek odkazují jen na existující stránky a drobečky stránky deníku jsou Domů, Dokumentace, složka a stránka. Výsledek závisí na převzatých datech v repozitáři webu. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-stranka"></a>
### Nový symbol mimo zmrazený inventář: `stranka` v `dokumentace.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:199–201`

```javascript
(telo = "") =>
```

Vytvoří minimální syntetickou stránku náhledu.

**Vstupy, výsledek, účinky a meze:** Parametr `telo` (výchozí prázdný řetězec). Vrátí HTML s jazykem `cs`, titulkem, popisem, `robots` `noindex, nofollow`, stavem `navrh` a tělem `telo`, vloženým bez escapování (řízený testový vstup). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-over"></a>
### Nový symbol mimo zmrazený inventář: `over` v `dokumentace.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:204–213`

```javascript
async function over(soubory, volby)
```

Zapíše syntetický výstup do dočasného adresáře, zkontroluje ho a uklidí.

**Vstupy, výsledek, účinky a meze:** Parametry `soubory` (relativní cesta → obsah) a `volby`. Vytvoří dočasný adresář s předponou `gb-web2-dok-`, zapíše `robots.txt` se zákazem celého webu a předané soubory, vrátí výsledek `zkontroluj({ dist, ...volby })` a ve `finally` adresář rekurzivně smaže. Je to samostatná kopie helperu `over` z `kontrola-dist.test.js`, ne jeho import. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kontrola-dokumentace-se-registruje-hromadne-z-manifestu-2026-11-16"></a>
### Nový symbol mimo zmrazený inventář: `kontrola_dokumentace_se_registruje_hromadne_z_manifestu_2026_11_16`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/dokumentace.test.js:215–232`

```javascript
async () =>
```

Ověří hromadnou registraci stránek dokumentace v kontrole výstupu.

**Vstupy, výsledek, účinky a meze:** Přes helper [`over`](#novy-symbol-dokumentace-over) volá `zkontroluj` s volbou `dokumentace` (seznam cest manifestu). Stránky se značkou původu projdou; chybějící stránka z manifestu, stránka pod `/dokumentace` mimo manifest a stránka bez značky původu dají chyby; bez manifestu je chybou každá stránka pod `/dokumentace`; zakázané slovo v převzaté stránce dá chybu „zakázaná formulace“, kontrola se tedy pro dokumentaci nevypíná. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/externi-odkazy.test.js`

Testy označení odkazů mimo web (komentář ř. 1, 9. 11. 2026). Soubor existoval už na revizi `10d4cd9a9` beze změny, zmrazený inventář ho nemá. Importují `oznacExterni` ze `src/integrace/externi-odkazy.mjs`; vstupy jsou syntetické řetězce HTML. Nový modul na této stránce (revize webu `8d61f7d`, 25 řádků, 3 případů); otisk SHA-256 obsahu v LF `ced3af61758e5c5ac9c1a23f0769e955a99d219e1b8722e7bb5678d06ee5666d`. Nic se nespouštělo.

<a id="novy-symbol-externi-odkaz-dostane-novy-panel-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `externi_odkaz_dostane_novy_panel_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/externi-odkazy.test.js:6–9`

```javascript
() =>
```

Ověří, že odkaz mimo web dostane nový panel.

**Vstupy, výsledek, účinky a meze:** Odkaz HTTPS na cizí doménu musí `oznacExterni` doplnit o `target="_blank"` a `rel="noopener noreferrer"`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-vlastni-domena-kotva-mailto-beze-zmeny-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `vlastni_domena_kotva_mailto_beze_zmeny_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/externi-odkazy.test.js:11–16`

```javascript
() =>
```

Ověří, že vlastní odkazy zůstanou beze změny.

**Vstupy, výsledek, účinky a meze:** Odkazy na vlastní doménu webu i náhledu, relativní cesta, kotva a `mailto:` se nezmění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-externi-odkaz-existujici-rel-a-target-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `externi_odkaz_existujici_rel_a_target_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/externi-odkazy.test.js:18–25`

```javascript
() =>
```

Ověří doplnění existujícího `rel` a respektování vlastního `target`.

**Vstupy, výsledek, účinky a meze:** K existujícímu `rel` se doplní `noopener noreferrer` a přidá se `target`; odkaz s vlastním `target` se nemění. Doména, která jen začíná jménem vlastní domény, ale patří jinam, se označí jako cizí. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/pojmy.test.js`

Testy slovníku přirovnání a bublinek s pojmy (komentář ř. 1, 9. 11. 2026): `src/data/pojmy-data.mjs` a slovník v dokumentaci repozitáře webu se musí shodovat. Soubor existoval už na revizi `10d4cd9a9` beze změny, zmrazený inventář ho nemá. Importují `POJMY` a `oznacPojmy` ze `src/integrace/pojmy-v-textu.mjs`. Nový modul na této stránce (revize webu `8d61f7d`, 37 řádků, 4 případů); otisk SHA-256 obsahu v LF `31b85df8571d1a47019890a0613d97f008c616b8f6bd0757215f2aa8dfb0c072`. Nic se nespouštělo.

<a id="novy-symbol-prirovnani-shodna-se-slovnikem-v-docs-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `prirovnani_shodna_se_slovnikem_v_docs_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/pojmy.test.js:8–13`

```javascript
async () =>
```

Ověří shodu přirovnání se slovníkem v dokumentaci repozitáře webu.

**Vstupy, výsledek, účinky a meze:** Čte `docs/08-SLOVNIK-PRIROVNANI.md` repozitáře webu. Každý pojem s přirovnáním musí mít v souboru řádek tabulky s pojmem, id v zpětných apostrofech a stejným přirovnáním. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-pojmy-id-unikatni-a-hledat-je-platny-regex-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `pojmy_id_unikatni_a_hledat_je_platny_regex_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/pojmy.test.js:15–18`

```javascript
() =>
```

Ověří jedinečná id pojmů a platné hledací vzory.

**Vstupy, výsledek, účinky a meze:** Id pojmů se neopakují a každý vzor `hledat` jde sestavit jako regulární výraz s příznakem `u`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-bublina-kazdy-vyskyt-a-ne-v-kodu-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `bublina_kazdy_vyskyt_a_ne_v_kodu_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/pojmy.test.js:20–31`

```javascript
() =>
```

Ověří, kde `oznacPojmy` vloží bublinu s pojmem.

**Vstupy, výsledek, účinky a meze:** V syntetickém článku žádá přesně pět bublin: dva výskyty VPS, SSH mimo kód, GitHub jako vlastní pojem a Docker mimo oddíl Pro IT. Bubliny mají jedinečná id, kód a oddíl Pro IT zůstanou beze změny, GitHub se nezamění s Gitem a text mimo obsah článku se nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-delsi-shoda-vyhrava-ssh-klic-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `delsi_shoda_vyhrava_ssh_klic_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/pojmy.test.js:33–37`

```javascript
() =>
```

Ověří, že delší pojem má přednost.

**Vstupy, výsledek, účinky a meze:** Pro větu se „SSH klíč“ žádá bublinu pojmu `ssh-klic`, ne pojmu `ssh`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/rozsah.test.js`

Test odpovědí s rozsahem bajtů pro video (komentář ř. 1, W-27, 30. 10. 2026: kopie kořenového `worker/rozsah.js` musí dělat totéž). Soubor existoval už na revizi `10d4cd9a9` beze změny, zmrazený inventář ho nemá. Importuje `sRozsahem` z `worker/rozsah.js`. Nový modul na této stránce (revize webu `8d61f7d`, 14 řádků, 1 případů); otisk SHA-256 obsahu v LF `1f680f387e019cca9254951ab177af5f7d6e43da52ab3adf6020547748ba574a`. Nic se nespouštělo.

<a id="novy-symbol-rozsah-videa-206-jen-pro-video-2026-10-30"></a>
### Nový symbol mimo zmrazený inventář: `rozsah_videa_206_jen_pro_video_2026_10_30`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/rozsah.test.js:6–14`

```javascript
async () =>
```

Ověří odpověď s rozsahem bajtů jen pro video.

**Vstupy, výsledek, účinky a meze:** Vnořené funkce vytvoří odpověď 200 s 1 000 bajty videa a požadavek s hlavičkou `Range` nebo bez ní (syntetická adresa). Pro `bytes=0-99` na cestě videa žádá stav 206 a `Content-Range` `bytes 0-99/1000`, pro stejný rozsah na `/index.html` stav 200 a bez `Range` na cestě videa hlavičku `Accept-Ranges` `bytes`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/sestav.test.js`

Testy pojistky produkčního sestavení (komentář ř. 1, VS-W1, 20. 11. 2026): produkce se na Cloudflare staví jen z větve `www`. Importují `chybaVetve` a `VETEV_PRODUKCE` ze `scripts/sestav.mjs`; konstanta `WEB2` je kořen webu 2. Tři případy volají jen čistou funkci, čtvrtý spouští skript sestavení jako podproces. Nový modul na této stránce (revize webu `8d61f7d`, 35 řádků, 4 případů); otisk SHA-256 obsahu v LF `58c73c0a04091dabf10af0ea92214f2ccc00e0e955518f691bcf219e7853d697`. Nic se nespouštělo.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Soubor má 61 řádků a 7 případů; importuje navíc `chybaD1` a `KONFIGURACE_PRODUKCE`. Tři nové případy nemají vlastní kartu. `sestav_d1_zastupne_id_nebo_chybejici_databaze_je_chyba_2026_12_01` (ř. 41) volá `chybaD1` na syntetických konfiguracích: zástupné nebo prázdné ID, jiná vazba, chybějící databáze a nečitelný text jsou chyba, ID ve tvaru UUID projde. `sestav_d1_skutecna_konfigurace_se_precte_2026_12_01` (ř. 50) čte skutečný `wrangler.produkce.jsonc` a připouští jen `null`, nebo zprávu o chybějícím ID se jménem databáze, které konfigurace už nepoužívá. `sestav_produkce_na_www_bez_database_id_skonci_pred_buildem_2026_12_01` (ř. 56) spustí skript jako na Cloudflare z větve `www` a žádá kód 2; přeskočí se, když `chybaD1` vrátí `null`. Se současnou konfigurací (ID vyplněné) tedy druhý případ projde bez porovnání zprávy a třetí se přeskočí. Nic se nespouštělo.

<a id="novy-symbol-sestav-vetev-produkce-je-www-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `sestav_vetev_produkce_je_www_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/sestav.test.js:10–12`

```javascript
() =>
```

Ověří, že produkční větev je `www`.

**Vstupy, výsledek, účinky a meze:** Žádá `VETEV_PRODUKCE` rovné `"www"`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-sestav-mimo-cloudflare-nic-neblokuje-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `sestav_mimo_cloudflare_nic_neblokuje_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/sestav.test.js:14–18`

```javascript
() =>
```

Ověří, že mimo Workers Builds pojistka větve mlčí.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 15: lokálně, v GitHub Actions ani v CI v Dockeru proměnné Workers Builds nejsou. `chybaVetve` vrátí `null` pro prázdné prostředí i pro `CI` s větví `main` z GitHub Actions. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-sestav-na-cloudflare-jen-vetev-www-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `sestav_na_cloudflare_jen_vetev_www_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/sestav.test.js:20–27`

```javascript
() =>
```

Ověří zprávy pojistky větve v sestavení na Cloudflare.

**Vstupy, výsledek, účinky a meze:** S `WORKERS_CI` a větví `www` vrátí `chybaVetve` `null`, s větví `main` zprávu „jen z větve „www“, tohle je „main““. Samotné jméno větve Workers Builds (větev nástroje závislostí) dá zprávu s tímto jménem, `WORKERS_CI` bez jména větve zprávu „chybí jméno větve“. Proměnné Cloudflare Pages se posuzují stejně (`main` chyba, `www` bez chyby). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-sestav-produkce-z-main-na-cloudflare-skonci-pred-buildem-2026-11-20"></a>
### Nový symbol mimo zmrazený inventář: `sestav_produkce_z_main_na_cloudflare_skonci_pred_buildem_2026_11_20`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/sestav.test.js:29–35`

```javascript
() =>
```

Ověří, že skript sestavení skončí ještě před buildem, když produkce není z větve `www`.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 30: případ skutečně spouští skript. `spawnSync` spustí Node se `scripts/sestav.mjs produkce` v kořeni webu 2 s prostředím procesu doplněným o `WORKERS_CI` a větev `main` a žádá návratový kód 2 a chybový výstup „produkce se staví jen z větve „www““; `astro build` se podle komentáře vůbec nespustí. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/struktura-navodu.test.js`

Testy struktury návodů pro začátečníky (komentář ř. 1, 9. 11. 2026): hlídají, aby další úpravy strukturu nerozbily. Soubor existoval už na revizi `10d4cd9a9` beze změny, zmrazený inventář ho nemá. Konstanta `KOREN` je složka `src/content/docs/navody/`; případy čtou všechny návody jako text. Nový modul na této stránce (revize webu `8d61f7d`, 42 řádků, 3 případů); otisk SHA-256 obsahu v LF `b7d948a14b55e5cd92c3103be7e594d5cd00abd64c568ac703c41b7ca6b337a7`. Nic se nespouštělo.

<a id="novy-symbol-struktura-navodu-navody"></a>
### Nový symbol mimo zmrazený inventář: `navody` ve `struktura-navodu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-navodu.test.js:7–10`

```javascript
async () =>
```

Načte všechny návody jako text.

**Vstupy, výsledek, účinky a meze:** Bez argumentů. Rekurzivně projde `src/content/docs/navody/`, vybere soubory `.md` a vrátí `Promise` s dvojicemi `[cesta, text]`, kde text má konce řádků LF. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-struktura-navodu-telo"></a>
### Nový symbol mimo zmrazený inventář: `telo` ve `struktura-navodu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-navodu.test.js:11`

```javascript
(md) =>
```

Vrátí tělo návodu bez úvodní hlavičky.

**Vstupy, výsledek, účinky a meze:** Parametr `md`. Odstraní úvodní blok mezi řádky `---` a mezery na začátku. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kazdy-navod-zacina-ramcem-nez-zacnete-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `kazdy_navod_zacina_ramcem_nez_zacnete_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-navodu.test.js:13–17`

```javascript
async () =>
```

Ověří, že každý návod začíná rámečkem „Než začnete“.

**Vstupy, výsledek, účinky a meze:** Tělo každého návodu musí začínat rámečkem upozornění s nadpisem „Než začnete“; zpráva uvádí soubor. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kazdy-krok-s-kodem-ma-radek-kde-2026-11-09"></a>
### Nový symbol mimo zmrazený inventář: `kazdy_krok_s_kodem_ma_radek_kde_2026_11_09`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-navodu.test.js:19–29`

```javascript
async () =>
```

Ověří, že každý krok s kódem má řádek „Kde:“.

**Vstupy, výsledek, účinky a meze:** Jen u návodů serveru a sestavení hodinek (kapitoly aplikace jsou celé v telefonu): za každým řádkem s kódem kroku musí do tří řádků následovat řádek začínající tučným „Kde:“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-pomocnik-ai-za-prvnim-krokem-a-s-varovanim-2026-11-10"></a>
### Nový symbol mimo zmrazený inventář: `pomocnik_ai_za_prvnim_krokem_a_s_varovanim_2026_11_10`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-navodu.test.js:32–42`

```javascript
async () =>
```

Ověří umístění a texty karty pomocníka AI v návodu.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 31 (10. 11. 2026, pokyn majitele): karta už není nahoře, ale za prvním krokem. Pokud návod kartu má, musí obsahovat varování „Do chatu nikdy nevkládejte“ a nadpis „Zasekli jste se“ a být za prvním nadpisem kroku, pokud ho návod má. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/struktura-webu.test.js`

Testy struktury a pojmů webu (komentář ř. 1–5, 18. 11. 2026, audit struktury schválený majitelem): úplný seznam funkcí na vlastní stránce `/co-umi`, Dokumentace v menu pod „Pro vývojáře“, pro Garmin jen „widget“ a dva pomocníci s různými jmény. Čtou zdrojové soubory jako text, sestavený web nepotřebují. Importují `POJMY` ze `src/data/pojmy-data.mjs`. Konstanty: `WEB2` (kořen webu 2) a `TEXTY` (devět kořenů textů, které web vykresluje čtenáři; převzatá dokumentace mezi ně nepatří, komentář ř. 25). Nový modul na této stránce (revize webu `8d61f7d`, 157 řádků, 9 případů); otisk SHA-256 obsahu v LF `7b1b1725787261e31a2bcdf91d2aae75e337ccd95009d1d88919d3e1c48024c6`. Nic se nespouštělo.

<a id="novy-symbol-struktura-webu-cti"></a>
### Nový symbol mimo zmrazený inventář: `cti` ve `struktura-webu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:14`

```javascript
(soubor) =>
```

Přečte zdrojový soubor webu 2 jako text.

**Vstupy, výsledek, účinky a meze:** Parametr `soubor` (cesta od kořene webu 2). Vrátí `Promise` s obsahem v UTF-8; chyba čtení se předá. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-struktura-webu-skupinamenu"></a>
### Nový symbol mimo zmrazený inventář: `skupinaMenu` ve `struktura-webu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:16–22`

```javascript
(mapa, id) =>
```

Vyřízne z textu `stranky.ts` jednu skupinu menu.

**Vstupy, výsledek, účinky a meze:** Parametry `mapa` (text `src/stranky.ts`) a `id`. Vezme text mezi `export const MENU` a `export const KONTAKT_MENU`, najde začátek skupiny `{ id: "<id>"` (chybějící skupina je selhání aserce) a vrátí text do začátku další skupiny nebo do konce pole. Je to čtení textu, ne rozbor TypeScriptu. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-struktura-webu-cestypolozek"></a>
### Nový symbol mimo zmrazený inventář: `cestyPolozek` ve `struktura-webu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:23`

```javascript
(skupina) =>
```

Vrátí cesty a texty položek vyříznuté skupiny menu.

**Vstupy, výsledek, účinky a meze:** Parametr `skupina` (text). Regulárním výrazem najde zápisy `{ cesta: "…", text: "…"` a vrátí pole `{ cesta, text }` v pořadí výskytu. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-struktura-webu-souborytextu"></a>
### Nový symbol mimo zmrazený inventář: `souboryTextu` ve `struktura-webu.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:27–36`

```javascript
async function souboryTextu()
```

Vrátí seznam souborů s texty, které web vykresluje čtenáři.

**Vstupy, výsledek, účinky a meze:** Bez argumentů. Kořen s příponou z `TEXTY` přidá přímo, složky projde rekurzivně a přidá soubory s příponou `astro`, `md`, `mdx`, `ts`, `mjs`, `js` nebo `json` jako cesty s lomítky. Převzatá dokumentace mezi kořeny není. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-co-umi-ma-vlastni-stranku-a-je-v-menu-za-co-to-je-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `co_umi_ma_vlastni_stranku_a_je_v_menu_za_co_to_je_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:38–54`

```javascript
async () =>
```

Ověří stránku `/co-umi` a její místo v menu.

**Vstupy, výsledek, účinky a meze:** V `src/stranky.ts` žádá stránku `/co-umi` s názvem „Co všechno aplikace umí“ a popisem aspoň 30 znaků, její stav v oddílu `NAVRH` a v menu skupiny `aplikace` první dvě položky `/co-to-je` a `/co-umi` s textem sjednoceným s nadpisem (20. 11. 2026). Stránka `co-umi.astro` volá `najdi("/co-umi")`, obsahuje strom funkcí, neopakuje obecná upozornění (komentář ř. 49–50, 19. 11. 2026) a má oddíl s id `kam-dal`; strom funkcí uvádí, že upozornění jsou navíc k alarmům výrobce senzoru. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-co-to-je-ma-jen-prehled-a-tlacitko-na-co-umi-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `co_to_je_ma_jen_prehled_a_tlacitko_na_co_umi_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:56–62`

```javascript
async () =>
```

Ověří, že `/co-to-je` má jen přehled a tlačítko na `/co-umi`.

**Vstupy, výsledek, účinky a meze:** Stránka `co-to-je.astro` nesmí obsahovat strom funkcí ani oddíl `vsechny-funkce`, musí mít tlačítko „Všechny funkce →“ na `/co-umi` a přehled oblastí (`SKUPINY.map`). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zadny-odkaz-na-kotvy-stromu-z-jine-stranky-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `zadny_odkaz_na_kotvy_stromu_z_jine_stranky_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:64–74`

```javascript
async () =>
```

Ověří, že na kotvy stromu funkcí se neodkazuje z jiných stránek.

**Vstupy, výsledek, účinky a meze:** Ve všech souborech ze [`souboryTextu`](#novy-symbol-struktura-webu-souborytextu) nesmí být odkaz s kotvou stromu (`#vsechny-funkce` nebo `#vse-…`) na `/co-umi` ani `/co-to-je`; výjimka je jen odkaz na oblast Upozornění (komentář ř. 68, 19. 11. 2026). Mimo `co-umi.astro` a `StromFunkci.astro` nesmí být ani místní odkaz na tyto kotvy. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dokumentace-je-v-menu-pod-pro-vyvojare-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `dokumentace_je_v_menu_pod_pro_vyvojare_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:76–90`

```javascript
async () =>
```

Ověří umístění Dokumentace v menu pod „Pro vývojáře“.

**Vstupy, výsledek, účinky a meze:** Skupina `stavajici` nesmí mít položku `/dokumentace`, ve skupině `projekt` musí být `/dokumentace` hned za `/pro-vyvojare` a stránky dokumentace zvýrazňují skupinu `projekt` (vzor připouští i `/ai-modely`, nežádá ho). V `astro.config.mjs` je sbalená skupina „Pro vývojáře“ s přehledem a vnořenou skupinou Dokumentace (`MENU_DOKUMENTACE`); šablona stránek dokumentace nepředává vlastní `sidebar` (komentář ř. 88, 18. 11. 2026). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-garmin-jen-widget-zadna-mini-aplikace-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `garmin_jen_widget_zadna_mini_aplikace_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:92–102`

```javascript
async () =>
```

Ověří, že pro Garmin se v textech webu píše jen „widget“.

**Vstupy, výsledek, účinky a meze:** V souborech textů nesmí být mimo řádky komentářů tvar „mini-aplikace“ (i bez spojovníku), zpráva uvádí soubor a řádek. Pojem `widget-hodinky` ve slovníčku má právě jednu větu „Malá aplikace GlucoBite v hodinkách Garmin, otevřete ji z ciferníku.“ Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-slovnicek-upozorneni-glucobite-a-alarm-vyrobce-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `slovnicek_upozorneni_glucobite_a_alarm_vyrobce_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:104–116`

```javascript
async () =>
```

Ověří rozlišení upozornění GlucoBite a alarmu výrobce senzoru.

**Vstupy, výsledek, účinky a meze:** Pojem `upozorneni-glucobite` má název „Upozornění GlucoBite × alarm výrobce senzoru“ a výklad o jedné větě, který odliší zprávu aplikace GlucoBite od výstrahy oficiální aplikace výrobce senzoru. `src/stranky.ts` a `astro.config.mjs` nesmí mít starý název „Alarmy a …“ a žádný soubor textů nesmí psát o „alarmu GlucoBite“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-dva-pomocnici-maji-ruzna-jmena-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `dva_pomocnici_maji_ruzna_jmena_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:118–133`

```javascript
async () =>
```

Ověří, že bublina se jmenuje „Pomocník webu“ a text pro ChatGPT „Návod pro ChatGPT“.

**Vstupy, výsledek, účinky a meze:** V souborech textů nesmí být mimo komentáře starší jména pomocníka; zpráva uvádí soubor a řádek. Oddíl `AiModely.astro` a stránka `pomoc.astro` musí obsahovat obě jména a záhlaví bubliny v `public/pomocnik.js` jméno „Pomocník webu“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-hlavni-styly-webu-jsou-cele-2026-11-19"></a>
### Nový symbol mimo zmrazený inventář: `hlavni_styly_webu_jsou_cele_2026_11_19`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:136–142`

```javascript
async () =>
```

Ověří, že hlavní soubor stylů webu je celý.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 135: 18. 11. 2026 se omylem přepsal celý `global.css` a rozbila se lišta, tlačítka i šířky. Případ žádá `src/styles/global.css` delší než 50 000 znaků se šesti selektory (tlačítko, shrnutí, řádek akcí, rámeček videa, náhled odběru, patička). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-hodinky-jsou-podstranka-podporovanych-zarizeni-2026-11-19"></a>
### Nový symbol mimo zmrazený inventář: `hodinky_jsou_podstranka_podporovanych_zarizeni_2026_11_19`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/struktura-webu.test.js:146–157`

```javascript
async () =>
```

Ověří, že hodinky Garmin jsou podstránka Podporovaných zařízení a stránky webu nemají štítky neveřejného kódu.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 144–145 (19. 11. 2026): hodinky jsou podstránka Podporovaných zařízení a kód je veřejný, takže ve stránkách, komponentách a datech webu nejsou štítky s ikonou odkazu, které dřív odkládaly odkaz na dobu zveřejnění kódu. V `src/stranky.ts` žádá stránku `/podporovana-zarizeni/hodinky` „Které hodinky Garmin fungují“, žádnou starou adresu `/hodinky` a žádnou samostatnou položku hodinek v menu. Ve stránkách, komponentách, datech a `stranky.ts` nesmí být odkaz na starou adresu ani třída `gb-stitek-zverejneni` či text `zatím není veřejn`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/textovy-navod.test.js`

Testy textové verze návodů pro pomocníka AI (komentář ř. 1, 30. 10. 2026). Soubor existoval už na revizi `10d4cd9a9`, zmrazený inventář ho ale nemá; od té revize ho změnily commity `7364d88` (13. 11. 2026), `fabf09b` a `64cfe8d` (19. 11. 2026). Importují `naText` ze `src/integrace/textovy-navod.mjs`; konstanta `hlava` je syntetická hlavička návodu s názvem a adresou. Čtyři případy převádějí Markdown na text, pátý prochází zdrojové soubory webu. Nový modul na této stránce (revize webu `8d61f7d`, 80 řádků, 5 případů); otisk SHA-256 obsahu v LF `1da9f8d7c8799caff32092764cbc893b2bee976b0e41b0a5d04cdcb2cff9585d`. Nic se nespouštělo.

<a id="novy-symbol-textovy-navod-ramecky-kod-kroku-a-vysledek-jako-cisty-text-2026-10-30"></a>
### Nový symbol mimo zmrazený inventář: `textovy_navod_ramecky_kod_kroku_a_vysledek_jako_cisty_text_2026_10_30`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/textovy-navod.test.js:9–21`

```javascript
() =>
```

Ověří převod rámečku, kódu kroku a výsledku na čistý text.

**Vstupy, výsledek, účinky a meze:** Markdown s rámečkem „Než začnete“, nadpisem kroku, kódem kroku v elementu `span` a obrázkem výsledku v bloku `div` musí `naText` převést na citovaný blok s tučným nadpisem, řádek „Kód kroku:“ s kódem v zpětných apostrofech a popis obrázku v závorce; v textu nezůstane `div`, `span`, `code` ani zápis rámečku. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-textovy-navod-aplikace-karty-veta-pro-ai-a-odkazy-celou-adresou-2026-10-31"></a>
### Nový symbol mimo zmrazený inventář: `textovy_navod_aplikace_karty_veta_pro_ai_a_odkazy_celou_adresou_2026_10_31`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/textovy-navod.test.js:23–35`

```javascript
() =>
```

Ověří převod karet kroků a věty pro AI a odkazy s celou adresou.

**Vstupy, výsledek, účinky a meze:** Relativní odkaz na kapitolu musí v textu dostat celou adresu webu z hlavičky, věta pro AI zůstane jako citace a v textu nezůstanou prvky `div`, `button`, `p`, `a` ani text tlačítka „Kopírovat větu“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-textovy-navod-hodinky-bez-html-a-bez-prehravace-2026-10-30"></a>
### Nový symbol mimo zmrazený inventář: `textovy_navod_hodinky_bez_html_a_bez_prehravace_2026_10_30`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/textovy-navod.test.js:37–50`

```javascript
async () =>
```

Ověří textovou verzi skutečného návodu sestavení hodinek.

**Vstupy, výsledek, účinky a meze:** Čte `src/content/docs/navody/sestaveni-hodinek.md`. Text nesmí obsahovat HTML prvky ani řádek rámečku; zdroj ani text nesmí obsahovat symbol přesýpacích hodin. Text obsahuje kódy kroků `K0-SPUSTENI`, `K4-KLIC` a `K11-CIFERNIK`, větu o videu se stejnými kroky a položku „Garmin Connect IQ SDK Manager“. Na revizi `10d4cd9a9` případ žádal štítky stavu jako text; na HEAD komentář ř. 42 uvádí, že 19. 11. 2026 štítky s ikonou odkazu, které čekaly na zveřejnění kódu, ze stránek zmizely, protože kód je veřejný, a komentář ř. 46, že štítek u licence zmizel (datovaný stav 13. 11. 2026). Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-textovy-navod-karty-a-pro-it-bez-html-zastupne-texty-zustanou-2026-11-04"></a>
### Nový symbol mimo zmrazený inventář: `textovy_navod_karty_a_pro_it_bez_html_zastupne_texty_zustanou_2026_11_04`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/textovy-navod.test.js:52–66`

```javascript
() =>
```

Ověří převod karet serveru a oddílu Pro IT a zachování zástupných textů.

**Vstupy, výsledek, účinky a meze:** Karta s odkazem na kotvu, odstavec s cenou a datem, rozbalovací oddíl Pro IT a blok kódu se zástupnou adresou musí být bez HTML prvků: odkaz s emoji a tučným názvem, cena s datem v závorce, tučný nadpis oddílu a zástupná adresa v kódu beze změny. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-web-bez-znacky-neovereno-2026-11-19"></a>
### Nový symbol mimo zmrazený inventář: `web_bez_znacky_neovereno_2026_11_19`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/textovy-navod.test.js:69–80`

```javascript
async () =>
```

Ověří, že zdroje webu neobsahují symbol přesýpacích hodin.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 68 (19. 11. 2026, pokyn majitele): symbol z webu pryč, web se píše jako v den spuštění. Případ projde rekurzivně složky `src/` a `worker/`, čte soubory s příponou `md`, `mdx`, `astro`, `ts`, `mjs`, `js`, `css` a `html` a žádá prázdný seznam souborů se symbolem. Přidaný po revizi `10d4cd9a9`. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/vsechny-funkce.test.js`

Testy úplného seznamu funkcí na `/co-umi` (komentář ř. 1–2: data `src/data/vsechny-funkce.mjs` ověřená proti kódu aplikace; test hlídá tvar dat, zakázané formulace webu a počet typů notifikací). Importují konstanty a funkce `pocetFunkci` a `slovoFunkce` z dat a `ZAKAZANE_FORMULACE` ze `scripts/kontrola-dist.mjs`. Konstanty modulu: `funkce` (všechny funkce s názvem oblasti), `typy` (typy notifikací ze všech skupin) a `texty` (všechny texty seznamu, které se vykreslují). Pojmenované funkce modul nemá. Nový modul na této stránce (revize webu `8d61f7d`, 82 řádků, 6 případů); otisk SHA-256 obsahu v LF `dee300668d7487b298c9f9a4905f4b18e0cf4cfc888c77c38e897818d3b14ae8`. Nic se nespouštělo.

<a id="novy-symbol-kazda-funkce-ma-nazev-a-popis-vetou-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `kazda_funkce_ma_nazev_a_popis_vetou_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:18–30`

```javascript
() =>
```

Ověří tvar každé funkce v seznamu.

**Vstupy, výsledek, účinky a meze:** Funkcí musí být víc než 200. Každá má název aspoň 5 znaků, popis aspoň 30 znaků zakončený znakem konce věty nebo uvozovkou, neprázdné nastavení (pokud ho má) a stav jen prázdný, `nove` nebo `neovereno`. Funkce se stavem `nove` musí mít v poli `od` číslo 1.46.x; pole `od`, pokud je vyplněné, má tvar 1.X.Y. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zadne-duplicity-nazvu-funkci-ani-typu-notifikaci-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `zadne_duplicity_nazvu_funkci_ani_typu_notifikaci_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:32–38`

```javascript
() =>
```

Ověří, že názvy funkcí a typů notifikací ani popisy funkcí se neopakují.

**Vstupy, výsledek, účinky a meze:** Názvy se porovnávají bez ohledu na velikost písmen (česká locale); popisy funkcí musí být všechny různé. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-kategorie-maji-unikatni-kotvy-shrnuti-a-obsah-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `kategorie_maji_unikatni_kotvy_shrnuti_a_obsah_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:40–56`

```javascript
async () =>
```

Ověří kotvy, shrnutí a obsah oblastí seznamu funkcí.

**Vstupy, výsledek, účinky a meze:** Id oblastí a skupin notifikací (`vse-notifikace-…`) jsou jedinečná a mají předponu `vse-` (komentář ř. 43: nesmí se srazit s kotvami stránky). Stránka `co-umi.astro` obsahuje oddíl `vsechny-funkce` a strom funkcí. Každá oblast má shrnutí o 30 až 220 znacích, neprázdné podkategorie s různými názvy a aspoň jednu funkci; `POCET_FUNKCI_CELKEM` je součet funkcí a typů notifikací. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-notifikace-39-typu-v-6-skupinach-s-vychozim-stavem-a-nastavenim-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `notifikace_39_typu_v_6_skupinach_s_vychozim_stavem_a_nastavenim_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:58–67`

```javascript
() =>
```

Ověří počty typů notifikací a kanálů a úplnost jejich popisu.

**Vstupy, výsledek, účinky a meze:** Komentář ř. 59: počet je doložený výčtem v kódu aplikace k 17. 11. 2026, změna počtu znamená nové ověření proti kódu. Žádá 39 typů, 28 kanálů, skupiny o 8, 9, 10, 8, 3 a 1 typu, právě jednu oblast s notifikacemi a u každého typu název, situaci, výchozí stav a nastavení aspoň o 5 znacích. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zadne-zakazane-formulace-ani-cizi-kontakty-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `zadne_zakazane_formulace_ani_cizi_kontakty_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:69–77`

```javascript
() =>
```

Ověří, že texty seznamu funkcí neporušují pravidla textu webu.

**Vstupy, výsledek, účinky a meze:** Každý text seznamu nesmí odpovídat žádnému vzoru `ZAKAZANE_FORMULACE` z kontroly výstupu ani dalším vzorům testu: zakázaný znak a jména jiných systémů, tvary tykání, IP adresa nebo e-mail a značky nevydaných nebo ladicích funkcí. Zpráva cituje začátek textu. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-udaje-o-overeni-a-sklonovani-poctu-2026-11-17"></a>
### Nový symbol mimo zmrazený inventář: `udaje_o_overeni_a_sklonovani_poctu_2026_11_17`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/vsechny-funkce.test.js:79–82`

```javascript
() =>
```

Ověří údaj o ověření seznamu a skloňování slova „funkce“.

**Vstupy, výsledek, účinky a meze:** Žádá `OVERENO` rovné `{ datum: "17. 11. 2026", verze: "1.46.1" }` a tvary `slovoFunkce` pro 1, 2, 4, 5 a 39: funkce, funkce, funkce, funkcí, funkcí. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Modul `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js`

Testy vzhledu Známých problémů (komentář ř. 1–2, 18. 11. 2026): přeskupení do očíslovaných karet nesmí změnit text převzatého souboru; vše přidané má třídu `zp-plus`. Importují `nactiSadu`, `ctiSoubor`, `vykresli` a `ZNAME_PROBLEMY` ze `src/dokumentace/jadro.mjs` a `preskupZnameProblemy`, `druhStavu`, `soucast` a `mnozne` ze `src/dokumentace/zname-problemy.mjs`. Dva případy čtou skutečnou převzatou sadu webu 2 a bez ní se přeskočí, dva pracují se syntetickými vstupy. Nový modul na této stránce (revize webu `8d61f7d`, 101 řádků, 4 případů); otisk SHA-256 obsahu v LF `01788f5ecc0e413ee2ce27714a3d7a8ea0c0f4d0a0ed63bdb98888ac76306d03`. Nic se nespouštělo.

<a id="novy-symbol-zname-problemy-vzhled-text"></a>
### Nový symbol mimo zmrazený inventář: `text` ve `zname-problemy-vzhled.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:12`

```javascript
(html) =>
```

Vrátí text HTML bez značek a bílých znaků.

**Vstupy, výsledek, účinky a meze:** Parametr `html`. Odstraní značky, převede pět běžných entit a smaže všechny bílé znaky; slouží k porovnání textu před a po přeskupení (komentář ř. 11: obaly mění jen mezery mezi bloky). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-bezpridanych"></a>
### Nový symbol mimo zmrazený inventář: `bezPridanych` ve `zname-problemy-vzhled.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:14`

```javascript
(html) =>
```

Odebere z HTML prvky přidané přeskupením.

**Vstupy, výsledek, účinky a meze:** Parametr `html`. Smaže navigaci s třídou `zp-plus` a jednoduché prvky `span` a `a` s touto třídou; složitější přidaný prvek odebrat neumí (případ to hlídá). Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-skutecne"></a>
### Nový symbol mimo zmrazený inventář: `skutecne` ve `zname-problemy-vzhled.test.js`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:16–21`

```javascript
async function skutecne()
```

Načte skutečné Známé problémy převzaté sady webu 2.

**Vstupy, výsledek, účinky a meze:** Bez argumentů. Načte sadu `nactiSadu(WEB2)`; když v mapě stránek není `ZNAME_PROBLEMY`, vrátí `null`. Jinak vrátí `{ md, pred }`: převzatý Markdown a jeho HTML z `vykresli` před přeskupením. Nic nezapisuje. Nová pomocná definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-zachova-text-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `zname_problemy_vzhled_zachova_text_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:23–35`

```javascript
async (t) =>
```

Ověří, že přeskupení nezmění text převzatých Známých problémů.

**Vstupy, výsledek, účinky a meze:** Bez převzatého souboru se přeskočí. Po odebrání přidaných prvků musí být text stejný jako před přeskupením a žádný prvek `zp-plus` nesmí zůstat; počet odkazů a prvků bez odkazu se nezmění a všechny kotvy nadpisů druhé a třetí úrovně zůstanou. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-pocet-karet-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `zname_problemy_vzhled_pocet_karet_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:37–60`

```javascript
async (t) =>
```

Ověří počet karet, oblastí a číslování skutečné stránky.

**Vstupy, výsledek, účinky a meze:** Bez převzatého souboru se přeskočí. Počet karet a `pocet` se rovnají počtu nadpisů třetí úrovně v Markdownu, počet oblastí počtu nadpisů druhé úrovně a součet počtů oblastí počtu problémů. Každá karta má číslo a kotvu `problem-N`, řádek stavu a součásti; žádná není v nouzovém tvaru a obsah oblastí odkazuje jen na existující kotvy. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-blok-mimo-vzor-zustane-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `zname_problemy_vzhled_blok_mimo_vzor_zustane_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:62–82`

```javascript
() =>
```

Ověří, že blok mimo vzor zůstane v kartě doslova.

**Vstupy, výsledek, účinky a meze:** Syntetické HTML má úvod, dvě oblasti, dobrý blok, blok s volným odstavcem, seznam bez štítků, poznámku a závěr. Žádá tři karty se stejným textem, těla bloků mimo vzor doslova v obalu `zp-volne`, u dobrého bloku dvě součásti s emoji (čárka v závorce nedělí) a stav opraveno a závěr až za oblastmi. Stránka bez oblastí a stránka jen s oblastí bez problému se nemění. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

<a id="novy-symbol-zname-problemy-vzhled-soucasti-a-stavy-2026-11-18"></a>
### Nový symbol mimo zmrazený inventář: `zname_problemy_vzhled_soucasti_a_stavy_2026_11_18`

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/test/zname-problemy-vzhled.test.js:84–101`

```javascript
() =>
```

Ověří rozpoznání součástí, stavů a tvar počtu problémů.

**Vstupy, výsledek, účinky a meze:** `soucast` rozpozná aplikaci v telefonu, server, dohledové centrum, hodinky a web z různých zápisů (i s číslem verze); neznámý text vrátí `null`. `druhStavu` rozliší prověřujeme, opraveno, zčásti opraveno a jiný stav. `mnozne` vrátí „1 problém“, „2 problémy“, „4 problémy“, „5 problémů“ a „48 problémů“. Nový případ mimo zmrazený inventář, nespouštěl se.

**Souvislosti:** [Role sad a vedlejší účinky](../../vyvoj/testy-web2.md), [sestavení](../../technika/web2-sestaveni.md), [Worker](../../technika/web2-worker.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-testy-20261023).

## Dohledatelný katalog případů

Jména níže jsou zdrojové identity, ne dodatečné runtimekarty. Datum v názvu není datum zdejšího běhu.

Zmrazený inventář má 84 případů v devíti souborech (83 ze základu z 23. 10. 2026 a jeden ze změny 0.34.0); 4 z nich jsou na HEAD webu `8d61f7d` vyřazené jednotky. Sedm registrací zdrojového dodatku kontroly výstupu popisuje [samostatná stránka](web2-nove-testove-registrace.md). Dalších 72 případů v 16 souborech je mimo zmrazený inventář a do jeho počtů se nepřičítá. Na HEAD má složka `web2/test` 176 pojmenovaných případů v 22 souborech; testy `bot.test.js` a `forum.test.js` (17 případů) jsou v [samostatném katalogu](web2-pomocnik-a-testy-fora.md). Na revizi `acd4e90` (1. 12. 2026) má 184 případů ve 23 souborech. Jediná změna složky je nový soubor `rychle.test.js` s 8 případy pevných odpovědí bubliny, popsaný ve stejném katalogu; nic se nespouštělo. Na revizi `59ddbad` má složka 195 případů ve 24 souborech. Nový soubor `hlasovani.test.js` má 5 případů hlasování o nápadech: `hlasovani_pridat_odebrat_a_nikdy_pod_nulu`, `hlasovani_odmitne_nezname_id_cizi_web_a_bez_databaze`, `hlasovani_neuklada_nic_o_navstevnikovi`, `napady_obsah_id_unikatni_a_iob_jen_podle_velikosti_davky` a `napady_stranka_ma_skript_a_api_v_workeru`. Volají handler s malou náhradou databáze a čtou zdrojové soubory. Do `nastaveni.test.js` přibyly 2 případy (stejné funkce produkce a náhledu; `GET /api/hlasy` v produkci s databází a bez ní). Na revizi `9a19500` je počet stejný (195 případů ve 24 souborech; po `59ddbad` se testy nezměnily). Změny z 1. 12. 2026 v dalších souborech: `kontrola-dist.test.js` má 36 případů, přibyl `kontrola_produkce_navrh_na_www_jako_novy_2026_12_01` a starší případ `kontrola_produkce_odmitne_navrh_a_zastupne_udaje_2026_10_20` volá kontrolu s vypnutým přepínačem (`navrhNaWww: false`). `sestav.test.js` má 7 případů, tři nové hlídají pojistku `chybaD1`. Případ `vydani_vyber_dat_nahled_produkce_a_prazdne_vydani_2026_11_20` ve `vydani.test.js` čeká bez sestavy v produkci prázdný stav místo chyby. `rychle.test.js` má dál 8 případů, jen s dalšími vzorovými otázkami (popis v [katalogu pomocníka](web2-pomocnik-a-testy-fora.md)). Nic se nespouštělo.

### bez-inline.test.js

4 případů zmrazeného inventáře a 1 nový mimo něj; [význam skupiny](#symbol-c514936698d05c6f).

- `bez_inline_skript_do_souboru_se_stejnymi_atributy_2026_10_19`
- [`bez_inline_svetly_vzhled_uz_v_html_2026_11_17`](#novy-symbol-bez-inline-svetly-vzhled-uz-v-html-2026-11-17) — nový symbol mimo zmrazený inventář
- `bez_inline_json_data_zustanou_2026_10_19`
- `bez_inline_style_na_tridu_s_important_2026_10_19`
- `bez_inline_stranka_bez_stylu_nedostane_odkaz_na_css_2026_10_19`

### domeny.test.js

7 případů; [význam skupiny](#symbol-2332432810dfed59).

- `worker_vstupni_soubor_exportuje_jen_default_jinak_runtime_nenastartuje_2026_10_04`
- `chybova_odpoved_assetu_se_nesmi_ulozit_jako_immutable_2026_10_13`
- `domeny_cz_a_www_presmeruji_301_na_glucobite_app_i_s_cestou_2026_10_04`
- `domeny_hlavni_adresa_neni_presmerovana_a_ma_bezpecnostni_hlavicky_2026_10_04`
- `domeny_stranka_potvrzeno_je_noindex_a_no_store_2026_10_04`
- `domeny_stranka_odhlaseno_je_noindex_a_no_store_2026_10_05`
- `domeny_presmerovani_plati_i_pro_API_aby_formular_nebezel_na_ciziho_hostitele_2026_10_04`

### kontrola-dist.test.js

23 případů v přijatém zdrojovém základu z 23. 10. 2026 (jeden z nich je vyřazená jednotka), 7 registrací zdrojového dodatku a 6 nových případů mimo zmrazený inventář; [význam skupiny](#symbol-baeb3f50eb8ba8c6). Na revizi `9a19500` přibyl sedmý nový případ (v seznamu hned za `kontrola_produkce_odmitne_navrh_a_zastupne_udaje_2026_10_20`).

- `kontrola_nahled_kostra_projde_2026_10_19`
- `kontrola_nahled_bez_noindex_spadne_2026_10_19`
- `kontrola_nahled_sitemap_a_robots_2026_10_19`
- `kontrola_nahled_chybejici_stranka_z_mapy_2026_10_19`
- `kontrola_produkce_zakaze_noindex_a_pripravuji_2026_10_19`
- `kontrola_produkce_hotova_stranka_projde_technicke_smi_noindex_2026_10_19`
- `kontrola_produkce_robots_nesmi_zakazat_vse_2026_10_19`
- `kontrola_neznamy_rezim_spadne_2026_10_19`
- `kontrola_kap8_zakazane_sliby_2026_10_19`
- `kontrola_zapor_klinicky_overene_je_v_poradku_2026_10_19`
- `kontrola_neni_[zakázané slovo v identifikátoru]_je_v_poradku_2026_10_19` (přesný název je ve zdroji testu) — historická definice z přijatého říjnového základu, nikoli současný průchod; vyřazená jednotka: registraci odebral commit `30edfed` (4. 11. 2026), jméno zůstává jen v komentáři ř. 104, identita `SYMBOL-cc78a1e9c173645e` zůstává s posledním rozsahem `103–106` ke stavu svého pinu.

**Zdrojové upřesnění obsahových případů (5. 11. 2026):** Dalších patnáct vybraných definic a vnitřních predikátů pro zakázané sliby, zápory klinického ověření, odkazy ke stažení, iframe, bezpečnostní rámečky a inline či cizí skript odpovídá přijaté archivní kopii. U výše uvedeného starého případu o formálním ověření je doložena změna: registrace testu pod jeho původním názvem v současném zdroji chybí (název zůstává v komentáři) a jinak pojmenovaná definice z 4. 11. požaduje odmítnutí i záporné formulace či otázky. Nový případ se nepřiřazuje staré identitě podle pozice. Jde o znění testových požadavků, bez nového spuštění testů, výsledku současného kontroloru nebo obecného odborného závěru o citovaných větách. Historická skupina a její starší výsledky zůstávají datované; další listopadové případy se tím automaticky nepřejímají.
- `kontrola_stahnout_apk_iframe_2026_10_19`
- `kontrola_navody_a_karty_maji_ramecky_2026_10_19`
- `kontrola_inline_kod_a_cizi_skript_2026_10_19`
- `kontrola_interni_soubory_a_formular_2026_10_19`
- `kontrola_produkce_odmitne_navrh_a_zastupne_udaje_2026_10_20`
- `kontrola_produkce_navrh_na_www_jako_novy_2026_12_01` — nový případ mimo zmrazený inventář (revize `9a19500`, ř. 242, bez vlastní karty): s `navrhNaWww: true` projde produkční výstup se stavem navrh a se stránkou dokumentace se značkou původu; stránka pripravuji, zástupný odkaz `#github`, chybějící stránka mapy i chybějící stránka dokumentace jsou dál chyby
- `kontrola_produkce_formular_jako_dnes_2026_10_19`
- `kontrola_odkaz_do_prazdna_spadne_2026_10_19`

**Zdrojová návaznost kontrol integrity výstupu (5. 11. 2026):** Ze zbývajících dvaceti čtyř členů původní sledované skupiny odpovídá dvacet tři regionů přijaté archivní kopii. Patří sem definice pro interní soubory, formuláře a zástupné údaje, části výpočetních karet, hlášení chyby, povolené Pagefind soubory, duplicitní ID a měřicí skript podle režimu. Ve výše uvedeném testu odkazu do prázdna se změnil vstup z `/funkce#iphone` na `/funkce`; požadavek přesně jedné chyby pro chybějící `/stav` zůstal stejný. To nedokládá nové ověření fragmentových odkazů ani současný výsledek checkeru. Rozdělení původně sledovaných členů do tří doložených podmnožin nepředstavuje úplný aktuální inventář tohoto souboru; nové listopadové a další případy vyžadují vlastní posouzení. Žádný z těchto testů se při této zdrojové návaznosti nespouštěl.
- `kontrola_karta_povinne_casti_a_nahlasit_chybu_2026_10_20`
- `kontrola_pagefind_soubory_povolene_2026_10_19`
- `kontrola_duplicitni_id_spadne_2026_10_22`
- `kontrola_mereni_navstevnosti_jen_v_produkci_2026_10_22`
- `kontrola_odkaz_doprostred_jine_stranky_spadne_2026_10_23`

**Registrace zdrojového dodatku** (4. 11. a 30. 10. 2026; na HEAD webu `8d61f7d` těla beze změny, karty na [samostatné stránce](web2-nove-testove-registrace.md)):
- [`kontrola_[zakázaná formulace]_i_v_zaporu_spadne_2026_11_04`](web2-nove-testove-registrace.md#symbol-82a0b800125e63d1)
- [`kontrola_slovo_[zakázané slovo]_spadne_2026_11_04`](web2-nove-testove-registrace.md#symbol-8381f2acc1e1a2d8)
- [`kontrola_tvrzeni_o_[zakázané slovo]_ce_a_schvaleni_spadne_2026_11_04`](web2-nove-testove-registrace.md#symbol-a8c9c7c0c222992f)
- [`kontrola_https_certifikat_a_poctivy_zapor_jsou_v_poradku_2026_11_04`](web2-nove-testove-registrace.md#symbol-a5ea0b75e867b221)
- [`kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04`](web2-nove-testove-registrace.md#symbol-e3f4e7df21b1431b)
- [`kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30`](web2-nove-testove-registrace.md#symbol-b709c6d7a6661415)
- [`kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04`](web2-nove-testove-registrace.md#symbol-39edd7ee350eddf2)

**Nové případy mimo zmrazený inventář** (17. a 20. 11. 2026):
- [`kontrola_kotva_bez_cile_a_zapis_kotvy_v_textu_spadne_2026_11_17`](#novy-symbol-kontrola-kotva-bez-cile-a-zapis-kotvy-v-textu-spadne-2026-11-17) — nový symbol mimo zmrazený inventář
- [`kontrola_vs_w7_odkaz_na_sestaveny_soubor_v_kazdem_atributu_spadne_2026_11_20`](#novy-symbol-kontrola-vs-w7-odkaz-na-sestaveny-soubor-v-kazdem-atributu-spadne-2026-11-20) — nový symbol mimo zmrazený inventář
- [`kontrola_vs_w7_atribut_download_jen_u_textove_verze_navodu_2026_11_20`](#novy-symbol-kontrola-vs-w7-atribut-download-jen-u-textove-verze-navodu-2026-11-20) — nový symbol mimo zmrazený inventář
- [`kontrola_vs_w7_cisty_text_obrazky_a_stranka_release_projdou_2026_11_20`](#novy-symbol-kontrola-vs-w7-cisty-text-obrazky-a-stranka-release-projdou-2026-11-20) — nový symbol mimo zmrazený inventář
- [`kontrola_vs_w7_textova_verze_navodu_a_redirects_2026_11_20`](#novy-symbol-kontrola-vs-w7-textova-verze-navodu-a-redirects-2026-11-20) — nový symbol mimo zmrazený inventář
- [`kontrola_vs_w5_stranky_sestav_bez_otazniku_nevime_2026_11_20`](#novy-symbol-kontrola-vs-w5-stranky-sestav-bez-otazniku-nevime-2026-11-20) — nový symbol mimo zmrazený inventář

### nastaveni.test.js

5 případů; [význam skupiny](#symbol-e06e8e4364904011).

- `nastaveni_worker_nahledu_jen_novy_bez_formulare_a_tajemstvi_2026_10_19`
- `nastaveni_nahled_ma_rezim_nahled_2026_10_19`
- `nastaveni_produkce_odpovida_dnesnimu_webu_formular_stejny_2026_10_19`
- `nastaveni_kazda_stranka_starlight_ma_soubor_a_naopak_2026_10_19`
- `nastaveni_starlight_soubory_maji_stav_a_branu_2026_10_19`

### odber.test.js

18 případů; [význam skupiny](#symbol-f897471e66bc0c6a).

- `odber_platna_zadost_preda_Brevo_DOI_s_pevnou_konfiguraci_2026_10_04`
- `odber_odpoved_ma_bezpecnostni_hlavicky_a_no_store_2026_10_04`
- `odber_vypnuty_vypinacem_nic_nevola_2026_10_04`
- `odber_odmitne_pred_volanim_site_cizi_origin_typ_pole_navic_bez_souhlasu_2026_10_04`
- `odber_limit_skutecne_prectenych_bajtu_i_bez_Content_Length_2026_10_04`
- `odber_past_na_roboty_vrati_stejny_uspech_a_nic_nevola_2026_10_04`
- `odber_turnstile_neuspech_nebo_cizi_hostname_ci_akce_nevola_Brevo_2026_10_04`
- `odber_chybejici_konfigurace_je_fail_closed_2026_10_04`
- `odber_simulace_overi_Turnstile_ale_Brevo_nevola_2026_10_04`
- `odber_duplicitni_kontakt_vrati_stejnou_odpoved_jako_novy_2026_10_04`
- `odber_chyba_Brevo_nebo_vypadek_site_netvrdi_uspech_a_neopakuje_2026_10_04`
- `odber_denni_limit_Brevo_vrati_vlastni_kod_jen_kdyz_je_potvrzeny_2026_10_06`
- `odber_jiny_402_od_Brevo_neni_vycerpany_limit_2026_10_06`
- `odber_timeout_nebo_vypadek_spojeni_je_nejisty_vysledek_a_neopakuje_2026_10_06`
- `odber_limit_pozadavku_vrati_429_a_nic_nevola_2026_10_04`
- `odber_do_logu_nejde_email_ani_token_2026_10_04`
- `normalizace_emailu_nemeni_tecky_ani_plus_2026_10_04`
- `worker_neznama_API_cesta_vrati_404_JSON_a_ne_stranku_2026_10_04`

### prevzeti.test.js

5 případů zmrazeného inventáře a 3 nové mimo něj; [význam skupiny](#symbol-0584042e27a6834f).

- `prevzeti_vezme_jen_povolene_cesty_z_tagu_a_zapise_manifest_2026_10_20`
- [`prevzeti_zakazane_casti_cesty_ze_slozky_nevezme_2026_10_20`](#novy-symbol-prevzeti-zakazane-casti-cesty-ze-slozky-nevezme-2026-10-20) — nový symbol mimo zmrazený inventář
- `prevzeti_rucni_uprava_prevzateho_souboru_neprojde_2026_10_20`
- `prevzeti_neexistujici_tag_spadne_2026_10_20`
- `prevzeti_smazany_soubor_v_novem_tagu_zmizi_i_z_webu_2026_10_20`
- `prevzeti_web_overi_svuj_manifest_2026_10_20`
- [`prevzeti_vs_w2_pravidla_bez_starych_cest_2026_11_20`](#novy-symbol-prevzeti-vs-w2-pravidla-bez-starych-cest-2026-11-20) — nový symbol mimo zmrazený inventář
- [`prevzeti_vs_w2_cesty_existuji_v_repu_aplikace_2026_11_20`](#novy-symbol-prevzeti-vs-w2-cesty-existuji-v-repu-aplikace-2026-11-20) — nový symbol mimo zmrazený inventář

### vydani.test.js

2 případů zmrazeného inventáře (oba vyřazené) a 6 nových mimo něj; [význam skupiny](#symbol-b893c8740df5c549).

- `vydani_format_dat_odpovida_navrhu_2026_10_20` — vyřazená jednotka: na HEAD webu `8d61f7d` test tohoto jména není (commit `e514ef6`, schéma 2 sestav; vyřazen je i jeho vnořený callback `SYMBOL-6ca6bc3ade774690` z ř. 26); identita `SYMBOL-4b3fe71a5d756676` zůstává, poslední poloha `11–32` k revizi `10d4cd9a9`.
- `vydani_zastupna_data_jsou_oznacena_2026_10_20` — vyřazená jednotka: na HEAD webu `8d61f7d` test tohoto jména není (commit `e514ef6`; kontrolu značky zástupných dat převzal nový případ ve schématu 2); identita `SYMBOL-61b93ad9d7360b33` zůstává, poslední poloha `34–38` k revizi `10d4cd9a9`.
- [`vydani_schema2_poradi_casti_server_dohled_aplikace_widget_cifernik_2026_11_20`](#novy-symbol-vydani-schema2-poradi-casti-server-dohled-aplikace-widget-cifernik-2026-11-20) — nový symbol mimo zmrazený inventář
- [`vydani_zastupna_data_jsou_schema2_a_oznacena_2026_11_20`](#novy-symbol-vydani-zastupna-data-jsou-schema2-a-oznacena-2026-11-20) — nový symbol mimo zmrazený inventář
- [`vydani_chybejici_udaj_je_chyba_nikdy_nevime_2026_11_20`](#novy-symbol-vydani-chybejici-udaj-je-chyba-nikdy-nevime-2026-11-20) — nový symbol mimo zmrazený inventář
- [`vydani_vyber_dat_nahled_produkce_a_prazdne_vydani_2026_11_20`](#novy-symbol-vydani-vyber-dat-nahled-produkce-a-prazdne-vydani-2026-11-20) — nový symbol mimo zmrazený inventář
- [`vydani_prevzata_data_webu_odpovidaji_schematu_2026_11_20`](#novy-symbol-vydani-prevzata-data-webu-odpovidaji-schematu-2026-11-20) — nový symbol mimo zmrazený inventář
- [`vydani_data_v_repu_aplikace_jsou_schema2_2026_11_20`](#novy-symbol-vydani-data-v-repu-aplikace-jsou-schema2-2026-11-20) — nový symbol mimo zmrazený inventář

### zamek.test.js

18 případů; [význam skupiny](#symbol-9994aa7f72739d80).

- `zamek_bez_tokenu_403_2026_10_19`
- `zamek_spatny_aud_403_2026_10_19`
- `zamek_spatny_podpis_403_2026_10_19`
- `zamek_zmeneny_obsah_tokenu_403_2026_10_19`
- `zamek_prosly_token_403_2026_10_19`
- `zamek_cizi_tym_iss_403_2026_10_19`
- `zamek_alg_none_a_neznamy_kid_403_2026_10_19`
- `zamek_nesmysl_v_hlavicce_403_2026_10_19`
- `zamek_bez_nastaveni_access_403_2026_10_19`
- `zamek_nedostupne_klice_403_2026_10_19`
- `zamek_bez_rezimu_nebo_s_preklepem_zustava_zamceno_2026_10_19`
- `zamek_produkce_bez_zamku_a_bez_noindex_2026_10_19`
- `zamek_nahled_csp_bez_mereni_navstevnosti_2026_10_22`
- `zamek_robots_a_api_take_za_zamkem_2026_10_19`
- `zamek_platny_token_pusti_s_noindex_a_csp_2026_10_19`
- `zamek_aud_jako_retezec_pusti_2026_10_19`
- `zamek_404_bez_cache_s_noindex_2026_10_19`
- `zamek_odber_v_nahledu_vypnuty_2026_10_19`

### zname-problemy.test.js

2 případů zmrazeného inventáře (jeden vyřazený) a 1 nový mimo něj; [význam skupiny](#symbol-007f358b0b7e6d05).

- `zname_problemy_format_dat_2026_10_21`
- `zname_problemy_prevzeti_je_povolene_2026_10_21` — vyřazená jednotka: na HEAD webu `8d61f7d` test tohoto jména není (commit `e514ef6`, VS-W2: známé problémy se nepřebírají z `zname-problemy.json`; vyřazen je i jeho vnořený callback `SYMBOL-9470d2793d86b8a8` z ř. 33); identita `SYMBOL-3cedd458570b92ca` zůstává, poslední poloha `31–34` k revizi `10d4cd9a9`.
- [`zname_problemy_json_se_neprebira_zdroj_je_dokumentace_2026_11_20`](#novy-symbol-zname-problemy-json-se-neprebira-zdroj-je-dokumentace-2026-11-20) — nový symbol mimo zmrazený inventář

### bocni-menu.test.js

7 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`bocni_menu_cesta_bez_html_2026_11_20`](#novy-symbol-bocni-menu-cesta-bez-html-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_navody_jen_navody_2026_11_20`](#novy-symbol-bocni-menu-navody-jen-navody-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_dokumentace_jen_vyvojari_2026_11_20`](#novy-symbol-bocni-menu-dokumentace-jen-vyvojari-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_jak_se_pocita_2026_11_20`](#novy-symbol-bocni-menu-jak-se-pocita-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_produkce_bez_dokumentace_2026_11_20`](#novy-symbol-bocni-menu-produkce-bez-dokumentace-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_v_konfiguraci_2026_11_20`](#novy-symbol-bocni-menu-v-konfiguraci-2026-11-20) — nový symbol mimo zmrazený inventář
- [`bocni_menu_otevre_skupinu_s_touto_strankou_2026_11_20`](#novy-symbol-bocni-menu-otevre-skupinu-s-touto-strankou-2026-11-20) — nový symbol mimo zmrazený inventář

### dokumentace.test.js

9 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`dokumentace_sada_prevzeti_ma_vlastni_pravidla_a_manifest_2026_11_16`](#novy-symbol-dokumentace-sada-prevzeti-ma-vlastni-pravidla-a-manifest-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_jmena_sady_2026_11_16`](#novy-symbol-dokumentace-jmena-sady-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_adresy_stranek_2026_11_16`](#novy-symbol-dokumentace-adresy-stranek-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_prepis_odkazu_2026_11_16`](#novy-symbol-dokumentace-prepis-odkazu-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_uprava_html_2026_11_16`](#novy-symbol-dokumentace-uprava-html-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_vykresleni_titulek_z_prvniho_nadpisu_2026_11_16`](#novy-symbol-dokumentace-vykresleni-titulek-z-prvniho-nadpisu-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_soubor_se_zakazanou_formulaci_se_vyradi_ne_upravi_2026_11_16`](#novy-symbol-dokumentace-soubor-se-zakazanou-formulaci-se-vyradi-ne-upravi-2026-11-16) — nový symbol mimo zmrazený inventář
- [`dokumentace_web_ma_neporuseny_snimek_a_aktualni_seznam_vyrazenych_2026_11_16`](#novy-symbol-dokumentace-web-ma-neporuseny-snimek-a-aktualni-seznam-vyrazenych-2026-11-16) — nový symbol mimo zmrazený inventář
- [`kontrola_dokumentace_se_registruje_hromadne_z_manifestu_2026_11_16`](#novy-symbol-kontrola-dokumentace-se-registruje-hromadne-z-manifestu-2026-11-16) — nový symbol mimo zmrazený inventář

### externi-odkazy.test.js

3 případů mimo zmrazený inventář (soubor od revize `10d4cd9a9` beze záznamu inventáře).

- [`externi_odkaz_dostane_novy_panel_2026_11_09`](#novy-symbol-externi-odkaz-dostane-novy-panel-2026-11-09) — nový symbol mimo zmrazený inventář
- [`vlastni_domena_kotva_mailto_beze_zmeny_2026_11_09`](#novy-symbol-vlastni-domena-kotva-mailto-beze-zmeny-2026-11-09) — nový symbol mimo zmrazený inventář
- [`externi_odkaz_existujici_rel_a_target_2026_11_09`](#novy-symbol-externi-odkaz-existujici-rel-a-target-2026-11-09) — nový symbol mimo zmrazený inventář

### pojmy.test.js

4 případů mimo zmrazený inventář (soubor od revize `10d4cd9a9` beze záznamu inventáře).

- [`prirovnani_shodna_se_slovnikem_v_docs_2026_11_09`](#novy-symbol-prirovnani-shodna-se-slovnikem-v-docs-2026-11-09) — nový symbol mimo zmrazený inventář
- [`pojmy_id_unikatni_a_hledat_je_platny_regex_2026_11_09`](#novy-symbol-pojmy-id-unikatni-a-hledat-je-platny-regex-2026-11-09) — nový symbol mimo zmrazený inventář
- [`bublina_kazdy_vyskyt_a_ne_v_kodu_2026_11_09`](#novy-symbol-bublina-kazdy-vyskyt-a-ne-v-kodu-2026-11-09) — nový symbol mimo zmrazený inventář
- [`delsi_shoda_vyhrava_ssh_klic_2026_11_09`](#novy-symbol-delsi-shoda-vyhrava-ssh-klic-2026-11-09) — nový symbol mimo zmrazený inventář

### rozsah.test.js

1 případů mimo zmrazený inventář (soubor od revize `10d4cd9a9` beze záznamu inventáře).

- [`rozsah_videa_206_jen_pro_video_2026_10_30`](#novy-symbol-rozsah-videa-206-jen-pro-video-2026-10-30) — nový symbol mimo zmrazený inventář

### sestav.test.js

4 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`sestav_vetev_produkce_je_www_2026_11_20`](#novy-symbol-sestav-vetev-produkce-je-www-2026-11-20) — nový symbol mimo zmrazený inventář
- [`sestav_mimo_cloudflare_nic_neblokuje_2026_11_20`](#novy-symbol-sestav-mimo-cloudflare-nic-neblokuje-2026-11-20) — nový symbol mimo zmrazený inventář
- [`sestav_na_cloudflare_jen_vetev_www_2026_11_20`](#novy-symbol-sestav-na-cloudflare-jen-vetev-www-2026-11-20) — nový symbol mimo zmrazený inventář
- [`sestav_produkce_z_main_na_cloudflare_skonci_pred_buildem_2026_11_20`](#novy-symbol-sestav-produkce-z-main-na-cloudflare-skonci-pred-buildem-2026-11-20) — nový symbol mimo zmrazený inventář
- `sestav_d1_zastupne_id_nebo_chybejici_databaze_je_chyba_2026_12_01` — nový případ (revize `9a19500`; soubor má na této revizi 7 případů, tři nové jsou bez vlastní karty), popsaný v úvodu modulu
- `sestav_d1_skutecna_konfigurace_se_precte_2026_12_01` — nový případ (revize `9a19500`)
- `sestav_produkce_na_www_bez_database_id_skonci_pred_buildem_2026_12_01` — nový případ (revize `9a19500`)

### struktura-navodu.test.js

3 případů mimo zmrazený inventář (soubor od revize `10d4cd9a9` beze záznamu inventáře).

- [`kazdy_navod_zacina_ramcem_nez_zacnete_2026_11_09`](#novy-symbol-kazdy-navod-zacina-ramcem-nez-zacnete-2026-11-09) — nový symbol mimo zmrazený inventář
- [`kazdy_krok_s_kodem_ma_radek_kde_2026_11_09`](#novy-symbol-kazdy-krok-s-kodem-ma-radek-kde-2026-11-09) — nový symbol mimo zmrazený inventář
- [`pomocnik_ai_za_prvnim_krokem_a_s_varovanim_2026_11_10`](#novy-symbol-pomocnik-ai-za-prvnim-krokem-a-s-varovanim-2026-11-10) — nový symbol mimo zmrazený inventář

### struktura-webu.test.js

9 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`co_umi_ma_vlastni_stranku_a_je_v_menu_za_co_to_je_2026_11_18`](#novy-symbol-co-umi-ma-vlastni-stranku-a-je-v-menu-za-co-to-je-2026-11-18) — nový symbol mimo zmrazený inventář
- [`co_to_je_ma_jen_prehled_a_tlacitko_na_co_umi_2026_11_18`](#novy-symbol-co-to-je-ma-jen-prehled-a-tlacitko-na-co-umi-2026-11-18) — nový symbol mimo zmrazený inventář
- [`zadny_odkaz_na_kotvy_stromu_z_jine_stranky_2026_11_18`](#novy-symbol-zadny-odkaz-na-kotvy-stromu-z-jine-stranky-2026-11-18) — nový symbol mimo zmrazený inventář
- [`dokumentace_je_v_menu_pod_pro_vyvojare_2026_11_18`](#novy-symbol-dokumentace-je-v-menu-pod-pro-vyvojare-2026-11-18) — nový symbol mimo zmrazený inventář
- [`garmin_jen_widget_zadna_mini_aplikace_2026_11_18`](#novy-symbol-garmin-jen-widget-zadna-mini-aplikace-2026-11-18) — nový symbol mimo zmrazený inventář
- [`slovnicek_upozorneni_glucobite_a_alarm_vyrobce_2026_11_18`](#novy-symbol-slovnicek-upozorneni-glucobite-a-alarm-vyrobce-2026-11-18) — nový symbol mimo zmrazený inventář
- [`dva_pomocnici_maji_ruzna_jmena_2026_11_18`](#novy-symbol-dva-pomocnici-maji-ruzna-jmena-2026-11-18) — nový symbol mimo zmrazený inventář
- [`hlavni_styly_webu_jsou_cele_2026_11_19`](#novy-symbol-hlavni-styly-webu-jsou-cele-2026-11-19) — nový symbol mimo zmrazený inventář
- [`hodinky_jsou_podstranka_podporovanych_zarizeni_2026_11_19`](#novy-symbol-hodinky-jsou-podstranka-podporovanych-zarizeni-2026-11-19) — nový symbol mimo zmrazený inventář

### textovy-navod.test.js

5 případů mimo zmrazený inventář (soubor od revize `10d4cd9a9` beze záznamu inventáře).

- [`textovy_navod_ramecky_kod_kroku_a_vysledek_jako_cisty_text_2026_10_30`](#novy-symbol-textovy-navod-ramecky-kod-kroku-a-vysledek-jako-cisty-text-2026-10-30) — nový symbol mimo zmrazený inventář
- [`textovy_navod_aplikace_karty_veta_pro_ai_a_odkazy_celou_adresou_2026_10_31`](#novy-symbol-textovy-navod-aplikace-karty-veta-pro-ai-a-odkazy-celou-adresou-2026-10-31) — nový symbol mimo zmrazený inventář
- [`textovy_navod_hodinky_bez_html_a_bez_prehravace_2026_10_30`](#novy-symbol-textovy-navod-hodinky-bez-html-a-bez-prehravace-2026-10-30) — nový symbol mimo zmrazený inventář
- [`textovy_navod_karty_a_pro_it_bez_html_zastupne_texty_zustanou_2026_11_04`](#novy-symbol-textovy-navod-karty-a-pro-it-bez-html-zastupne-texty-zustanou-2026-11-04) — nový symbol mimo zmrazený inventář
- [`web_bez_znacky_neovereno_2026_11_19`](#novy-symbol-web-bez-znacky-neovereno-2026-11-19) — nový symbol mimo zmrazený inventář

### vsechny-funkce.test.js

6 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`kazda_funkce_ma_nazev_a_popis_vetou_2026_11_17`](#novy-symbol-kazda-funkce-ma-nazev-a-popis-vetou-2026-11-17) — nový symbol mimo zmrazený inventář
- [`zadne_duplicity_nazvu_funkci_ani_typu_notifikaci_2026_11_17`](#novy-symbol-zadne-duplicity-nazvu-funkci-ani-typu-notifikaci-2026-11-17) — nový symbol mimo zmrazený inventář
- [`kategorie_maji_unikatni_kotvy_shrnuti_a_obsah_2026_11_17`](#novy-symbol-kategorie-maji-unikatni-kotvy-shrnuti-a-obsah-2026-11-17) — nový symbol mimo zmrazený inventář
- [`notifikace_39_typu_v_6_skupinach_s_vychozim_stavem_a_nastavenim_2026_11_17`](#novy-symbol-notifikace-39-typu-v-6-skupinach-s-vychozim-stavem-a-nastavenim-2026-11-17) — nový symbol mimo zmrazený inventář
- [`zadne_zakazane_formulace_ani_cizi_kontakty_2026_11_17`](#novy-symbol-zadne-zakazane-formulace-ani-cizi-kontakty-2026-11-17) — nový symbol mimo zmrazený inventář
- [`udaje_o_overeni_a_sklonovani_poctu_2026_11_17`](#novy-symbol-udaje-o-overeni-a-sklonovani-poctu-2026-11-17) — nový symbol mimo zmrazený inventář

### zname-problemy-vzhled.test.js

4 případů mimo zmrazený inventář (nový soubor po revizi `10d4cd9a9`).

- [`zname_problemy_vzhled_zachova_text_2026_11_18`](#novy-symbol-zname-problemy-vzhled-zachova-text-2026-11-18) — nový symbol mimo zmrazený inventář
- [`zname_problemy_vzhled_pocet_karet_2026_11_18`](#novy-symbol-zname-problemy-vzhled-pocet-karet-2026-11-18) — nový symbol mimo zmrazený inventář
- [`zname_problemy_vzhled_blok_mimo_vzor_zustane_2026_11_18`](#novy-symbol-zname-problemy-vzhled-blok-mimo-vzor-zustane-2026-11-18) — nový symbol mimo zmrazený inventář
- [`zname_problemy_vzhled_soucasti_a_stavy_2026_11_18`](#novy-symbol-zname-problemy-vzhled-soucasti-a-stavy-2026-11-18) — nový symbol mimo zmrazený inventář
