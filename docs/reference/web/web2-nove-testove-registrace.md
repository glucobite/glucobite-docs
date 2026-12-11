# Nové definice kontroly textu, videa a promptu na webu

[Reference implementace](../README.md) · [Technický výklad](../../technika/web2-nove-testove-registrace.md) · [Původní skupina testů](web2-testy.md#symbol-baeb3f50eb8ba8c6)

Tato kapitola popisuje sedm pojmenovaných testových obsluh a čtrnáct jejich vnitřních predikátů podle zdroje přečteného 5. 11. 2026. Celkem jde o 21 fyzických funkcí, které jsou členy jedné existující významové skupiny. Nejde o 21 samostatných produktových funkcí ani 21 nově spuštěných testů. Testové názvy jsou logickými jmény registrací; jejich obsluhy jsou fyzicky anonymní arrow funkce. Vnitřní pozice callbacků jsou ruční logické lokátory uvnitř konkrétní pojmenované registrace, nikoli nově vytvořený AST.

Každý uvedený příklad má stav **NOT_EXECUTED**. Popisuje, co zdrojová aserce vyžaduje, nikoli dnešní výsledek kontroloru. Požadavek testu není odborné stanovisko, doklad nasazení, schválení vlastníkem ani doložený výsledek úplné sady. Historický katalog 23 případů i datovaná evidence původních 55 členů zůstávají samostatnými doklady.

U video fixture a jedné diagnostiky byly celé dva řádky vynechány kvůli pevným URL. Jejich bajty jsou připnuté pouze otiskem v pracovním důkazu. Karta predikátu na řádku 331 (na HEAD webu `8d61f7d` řádek 342) proto uvádí výslovně symbolický operand a přesnou hranici čtení.

**Dokumentovaný stav:** polohy všech 21 karet jsou ověřené na HEAD repozitáře webu `8d61f7d` (25. 11. 2026); těla jsou bajtově shodná se stavem `10d4cd9a9`. Registrace vlastního videa a tykání v promptu se posunuly o 11 a 102 řádků, protože před ně přibyly nové případy; ostatní karty mají polohu beze změny. Nové případy souboru popisuje [reference testů webu 2](web2-testy.md#symbol-baeb3f50eb8ba8c6). Nic se nespouštělo. Žádné médium se neotevřelo.

<a id="symbol-82a0b800125e63d1"></a>

## [regulační označení] i v záporu

**Identita:** `SYMBOL-82a0b800125e63d1` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:105–118`

**Logický název:** `test::kontrola_[regulační označení v identifikátoru]_i_v_zaporu_spadne_2026_11_04`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Sestaví pět syntetických vět: oznamovací zápor, otázku, popis neprovedeného formálního ověření, skloňovaný zápor a velká písmena bez diakritiky. Každou vloží do těla samostatné minimální HTML stránky a vyčká over.

**Výsledek:** Pro každou větu požaduje aspoň jednu diagnostiku, která obsahuje současně text zakázaná formulace a hledanou zakázanou regulační formulaci (přesný řetězec je ve zdroji testu). Netvrdí, že vrácená kolekce obsahuje právě jednu chybu ani že jde o všechny přípustné formulace.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: pro každou z pěti vět předpokládej diagnostiku obsahující oba požadované podřetězce. Příslušné assert.ok by prošlo; prázdný seznam by je nesplnil. Jde o očekávání z definice, ne provedený test.

<a id="symbol-6a92ab5b2a8829b1"></a>

## Oba podřetězce pro [regulační označení]

**Identita:** `SYMBOL-6a92ab5b2a8829b1` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:116–116`

**Logický název:** `test::kontrola_[regulační označení v identifikátoru]_i_v_zaporu_spadne_2026_11_04.callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("zakázaná formulace") && c.includes("[regulační označení]")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Přijme jediný diagnostický řetězec c. Vrací true pouze tehdy, když obsahuje oba přesné podřetězce; druhá podmínka se díky && vyhodnocuje až po splnění první.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_[regulační označení v identifikátoru]_i_v_zaporu_spadne_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = zakázaná formulace: a za ní hledaná regulační formulace (přesný řetězec je ve zdroji testu) → true; c = zakázaná formulace → false.

<a id="symbol-8381f2acc1e1a2d8"></a>

## Výrazy [varovné slovo]

**Identita:** `SYMBOL-8381f2acc1e1a2d8` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:120–126`

**Logický název:** `test::kontrola_slovo_[varovné slovo]`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Pro tři dodané syntetické věty postupně vyvolá over s jednou HTML stránkou. Obsluhu spouští test runner podle pojmenované registrace.

**Výsledek:** Každá iterace musí mít diagnostiku obsahující [varovné slovo]. Tento test sám nevyžaduje jiný společný prefix a nevymezuje celý slovník kontroloru.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: pro větu Hrozí [varovné slovo]. je seznam s diagnostikou obsahující [varovné slovo] očekávaným kladným případem; prázdný seznam je záporný. Kontrolor nebyl vykonán.

<a id="symbol-433c8a0ebe3d1a6a"></a>

## Diagnostika [varovné slovo]

**Identita:** `SYMBOL-433c8a0ebe3d1a6a` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:124–124`

**Logický název:** `test::kontrola_slovo_[varovné slovo].callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("[varovné slovo]")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Přijme diagnostický řetězec a vrátí výsledek hledání přesného podřetězce [varovné slovo]. Neověřuje cestu souboru ani jiný prefix.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_slovo_[varovné slovo]. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = index.html: [varovné slovo] → true; c = jiná chyba → false.

<a id="symbol-a8c9c7c0c222992f"></a>

## Tvrzení o formálním ověření, CE a schválení

**Identita:** `SYMBOL-a8c9c7c0c222992f` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:128–145`

**Logický název:** `test::kontrola_tvrzeni_o_[zakázané slovo v identifikátoru]_ce_a_schvaleni_spadne_2026_11_04` (přesný název je ve zdroji testu). Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Projde devět syntetických vět: o formálním ověření, o jeho negaci, s tvrzením o CE, o klinické validaci či schválení a o schválení institucí. Pro každou sestaví a zkontroluje samostatnou HTML fixture.

**Výsledek:** Vyžaduje libovolnou diagnostiku s podřetězcem zakázaná formulace. Nepožaduje v téže diagnostice konkrétní původní větu, název instituce ani zvláštní typ ověření.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: pro syntetickou větu s tvrzením o CE (přesné znění je ve zdroji testu) je diagnostika zakázaná formulace dostatečná pro tento assert; seznam obsahující jen jiná chyba nestačí. Není to odborné posouzení produktu.

<a id="symbol-c44c836dd731ccb6"></a>

## Společný prefix zakázané formulace

**Identita:** `SYMBOL-c44c836dd731ccb6` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:143–143`

**Logický název:** `test::kontrola_tvrzeni_o_[zakázané slovo v identifikátoru]_ce_a_schvaleni_spadne_2026_11_04.callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("zakázaná formulace")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vrací true při přítomnosti přesného podřetězce zakázaná formulace. Ostatní text diagnostiky je pro tento predikát nerozhodný.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_tvrzeni_o_[zakázané slovo v identifikátoru]_ce_a_schvaleni_spadne_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = zakázaná formulace → true; c = pouze certifikát → false.

<a id="symbol-a5ea0b75e867b221"></a>

## Přípustné technické a záporné věty

**Identita:** `SYMBOL-a5ea0b75e867b221` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:147–164`

**Logický název:** `test::kontrola_https_certifikat_a_poctivy_zapor_jsou_v_poradku_2026_11_04`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Postupně zkontroluje devět syntetických textů: technické certifikáty, certifikační autoritu, odpovědnost za sestavení, záporné tvrzení o klinickém ověření, NFC pokyn, DCO a bezpečnostní upozornění.

**Výsledek:** Každé vrácené chyby porovná přes deepEqual s prázdným polem. Nejde pouze o absenci jedné konkrétní zakázané formulace: jakákoli vrácená položka by tento assert porušila.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: pro Server dostane HTTPS certifikát. je očekávané prázdné pole; i diagnostika jiné nesouvisející chyby by tuto konkrétní aserci porušila. Žádná skutečná služba certifikátů se nepoužila.

<a id="symbol-e3f4e7df21b1431b"></a>

## Textová pravidla v návodech TXT

**Identita:** `SYMBOL-e3f4e7df21b1431b` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:166–176`

**Logický název:** `test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** V jednom syntetickém stromu vytvoří minimální HTML a dva textové návody. První obsahuje dvě odmítané formulace, druhý technický certifikát a odpovědnost za sestavení.

**Výsledek:** Tři predikáty vyžadují obě příslušné diagnostiky s prefixem cesty prvního návodu a současně žádnou diagnostiku s prefixem druhého. Nejde o přesnou rovnost celého seznamu.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: seznam dvou chyb s prefixem cesty prvního návodu a oběma požadovanými výrazy splní tři aserce, pokud nemá položku s prefixem druhého návodu. Ostatní chyby bez těchto prefixů nejsou touto trojicí vyloučeny.

<a id="symbol-d0ad95f62ba4f28e"></a>

## Cesta prvního TXT a [regulační označení]

**Identita:** `SYMBOL-d0ad95f62ba4f28e` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:173–173`

**Logický název:** `test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04.callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.startsWith("navody/aplikace/01-prvni-spusteni.txt") && c.includes("[regulační označení]")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vyžaduje současně přesný prefix cesty prvního textového návodu a podřetězec s hledanou zakázanou regulační formulací (přesný řetězec je ve zdroji testu). startsWith není rovnost celého názvu ani ověření oddělovacího dvojtečkového znaku.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = navody/aplikace/01-prvni-spusteni.txt: a za tím hledaná regulační formulace (přesný řetězec je ve zdroji testu) → true; stejné hlášení s prefixem index.html → false.

<a id="symbol-50bdd3116313d0dc"></a>

## Cesta prvního TXT a [varovné slovo]

**Identita:** `SYMBOL-50bdd3116313d0dc` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:174–174`

**Logický název:** `test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04.callback#2`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.startsWith("navody/aplikace/01-prvni-spusteni.txt") && c.includes("[varovné slovo]")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vyžaduje prefix cesty prvního textového návodu a podřetězec [varovné slovo]. Nejde o kontrolu obsahu druhého návodu.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = navody/aplikace/01-prvni-spusteni.txt: [varovné slovo] → true; diagnostika prvního návodu bez tohoto výrazu → false.

<a id="symbol-70f87ffdbcbd9a69"></a>

## Prefix druhého textového návodu

**Identita:** `SYMBOL-70f87ffdbcbd9a69` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:175–175`

**Logický název:** `test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04.callback#3`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.startsWith("navody/aplikace/02-prehled.txt")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vrací true při daném prefixu cesty druhého návodu. Teprve vnější ! neguje výsledek some a aserce tak požaduje nepřítomnost takové diagnostiky. Samotný callback není negovaný.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_pravidla_textu_plati_i_pro_txt_navody_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = navody/aplikace/02-prehled.txt: jiná chyba → true; index.html: jiná chyba → false. Pro vnější !some je [] kladný případ.

<a id="symbol-b709c6d7a6661415"></a>

## Vlastní video, plakát a přednačítání

**Identita:** `SYMBOL-b709c6d7a6661415` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:332–344`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Nejprve předá přípustnou syntetickou video značku s controls, playsinline, preload none, plakátem a lokálním zdrojem; syntetický strom obsahuje soubor plakátu i videa. Vyžaduje prázdné pole. Pak získá diagnostiky další fixture a postupně prověří šest podřetězců.

**Výsledek:** Šest vnitřních funkcí požaduje diagnostiky chybějícího plakátu, preload none, samovolného zvuku, chybějícího lokálního videosouboru, jednoho vynechaného přesného operandu s URL a vloženého přehrávače. Celý řádek nepřípustné fixture a přesný URL operand zůstávají vynechané. Nedokládá se přehratelnost, oprávnění k médiím ani síťová dostupnost.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: přípustná fixture vyžaduje []; nepřípustná musí pro každou ze šesti podmíněk obsahovat aspoň jednu odpovídající diagnostiku. URL operand je zde symbol D; [D] vyhoví jeho contains podmínce. Žádný mediální soubor se neotevřel.

<a id="symbol-cd369c5a81a36f23"></a>

## Chybějící plakát

**Identita:** `SYMBOL-cd369c5a81a36f23` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:338–338`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("bez plakátu")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vrací boolean přítomnosti přesného podřetězce bez plakátu. Samotný predikát nezkoumá video značku ani soubor.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = video bez plakátu → true; c = jiná chyba → false.

<a id="symbol-f40e74016c0b4872"></a>

## Požadavek preload none

**Identita:** `SYMBOL-f40e74016c0b4872` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:339–339`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#2`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes('preload="none"')
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Hledá přesný diagnostický podřetězec preload="none". To je obsah očekávané chyby, nikoli parsování atributu videa touto funkcí.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c obsahující preload="none" → true; c = preload auto → false.

<a id="symbol-c4e9d1b3d3290500"></a>

## Samovolný zvuk

**Identita:** `SYMBOL-c4e9d1b3d3290500` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:340–340`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#3`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("samo se zvukem")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Hledá přesný podřetězec samo se zvukem v diagnostice; nevydává zvuk a nezjišťuje skutečné přehrávání.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = video se spouští samo se zvukem → true; c = pouze plakát → false.

<a id="symbol-cdf3ebb3861f83b3"></a>

## Chybějící lokální videosoubor

**Identita:** `SYMBOL-cdf3ebb3861f83b3` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:341–341`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#4`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("chybí ve výstupu /video/chybi.mp4")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vyžaduje konkrétní chybovou frázi včetně syntetické cesty chybějícího souboru. Callback soubor sám nečte a nekontroluje všechny možné cesty.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = chybí ve výstupu /video/chybi.mp4 → true; stejná fráze s /video/jiny.mp4 → false.

<a id="symbol-44789024c0dab8a0"></a>

## Vynechaný přesný operand diagnostiky s URL

**Identita:** `SYMBOL-44789024c0dab8a0` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:342–342`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#5`. Fyzická role: nested some predicate.

**Podpis — symbolický, operand nepřečten:**

```javascript
SYMBOLIC: c.includes(OMITTED_DIAGNOSTIC_OPERAND)
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Ověřená struktura je assert.ok, some s parametrem c a includes s doslovným diagnostickým operandem obsahujícím URL. Celý fyzický řádek a hodnota operandu nejsou kopírovány ani významově čteny. Nelze mu připsat přesnější kategorie chyb jen podle sousedních asercí. Logická pozice callback#5 znamená pátý skutečný predikát uvnitř této pojmenované registrace, nikoli výsledek současného AST.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** Označ vynechaný neprázdný operand symbolem D. Pro c = D je includes(D) true; vnější some([]) je false. Jde o symbolický ruční příklad, nikoli rekonstrukci URL.

<a id="symbol-a922841f8e386cb9"></a>

## Vložený přehrávač

**Identita:** `SYMBOL-a922841f8e386cb9` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:343–343`

**Logický název:** `test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30.callback#6`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("vložený přehrávač")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vyžaduje podřetězec vložený přehrávač v některé diagnostice. Funkce sama iframe neparsuje ani neprovádí externí spojení.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_video_ma_plakat_preload_none_a_vlastni_soubory_2026_10_30. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = zakázaný vložený přehrávač → true; c = běžné video → false.

<a id="symbol-39edd7ee350eddf2"></a>

## Tykání uvnitř kopírovatelného promptu

**Identita:** `SYMBOL-39edd7ee350eddf2` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:437–446`

**Logický název:** `test::kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04`. Fyzická role: anonymous async registration callback.

**Podpis:**

```javascript
async () =>
```

**Typový kontrakt:** `Promise<void>` při úspěšném průchodu všemi asercemi; odmítnutí při selhání. Jde o ručně vyložený async kontrakt, ne výstup analyzéru.

**Vstupy a výchozí hodnoty:** Žádné formální parametry. Zachycuje module-level helpery over a stranka a assertion API; testová data vytváří uvnitř těla.

**Postup:** Sestaví tři oddělené syntetické HTML vstupy. Nejprve očekává přípustnost tykání uvnitř div.gb-kopirovatelny s pre/code. Potom prověří tykání mimo blok a jiný zakázaný výraz uvnitř bloku.

**Výsledek:** První seznam musí být přesně prázdný; druhý musí mít diagnostiku tykání, třetí podřetězec nebezpe. Výjimka tedy podle definice není blanket vypnutí pravidel uvnitř celého promptu. Test sám není schválením obsahu skutečného promptu.

**Volání a souvislosti:** Testovací runner node:test podle pojmenované registrace uvedené v logical_registration_name. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Při skutečném spuštění by přes over vznikal syntetický souborový strom a volal se kontrolor s úklidem. V této dokumentační práci nic takového neběželo.

**Čas a souběh:** Postupná await uvnitř obsluhy; žádný vlastní retry/timeout/lock. Souběžnost test runneru nebyla vykonána ani nově posouzena.

**Chyby a omezení:** Nesplněná aserce by ukončila async obsluhu odmítnutím; odmítnutí závislého await se propaguje. Tělo nemá vlastní catch, retry ani dodatečný timeout.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: prázdný seznam pro kopírovatelný prompt, diagnostika tykání pro text mimo blok a diagnostika obsahující nebezpe pro další blok jsou požadovaná trojice. Jediný společný prázdný výsledek pro všechny tři by test nesplnil.

<a id="symbol-f78895ab1f33a9f0"></a>

## Tykání mimo kopírovatelný blok

**Identita:** `SYMBOL-f78895ab1f33a9f0` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:443–443`

**Logický název:** `test::kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04.callback#1`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("tykání")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Vrací výsledek hledání přesného podřetězce tykání v diagnostice druhé fixture. Umístění mimo blok zajišťuje fixture, nikoli tento řetězcový predikát.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = text obsahuje tykání → true; c = jiná chyba → false.

<a id="symbol-30c65d22cdfe0f14"></a>

## Jiné pravidlo uvnitř promptu

**Identita:** `SYMBOL-30c65d22cdfe0f14` · **Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js:445–445`

**Logický název:** `test::kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04.callback#2`. Fyzická role: nested some predicate.

**Podpis:**

```javascript
(c) => c.includes("nebezpe")
```

**Typový kontrakt:** boolean; parametr c: string je ruční vstupní kontrakt, nikoli nově zjištěný statický typ.

**Vstupy a výchozí hodnoty:** Parametr c je podle kontraktu diagnostický string prvku chyby; neobsahuje default ani nullable větev. Typ není ve zdroji JS deklarován.

**Postup:** Hledá zkrácený podřetězec nebezpe. Nevyžaduje celý konkrétní tvar slova a neověřuje zde výskyt tykání.

**Výsledek:** boolean předaný Array.some; some při první true končí. Není to samotný finální výsledek testu.

**Volání a souvislosti:** Array.some v rodičovské registraci test::kontrola_tykani_v_promptu_pro_ai_projde_mimo_nej_spadne_2026_11_04. Datové předpoklady a helpery shrnuje [technická kapitola](../../technika/web2-nove-testove-registrace.md#tok-syntetickych-vstupu).

**Vedlejší účinky:** Callback sám neprovádí I/O ani změnu stavu; čte pouze předaný řetězec.

**Čas a souběh:** Synchronní vyhodnocení jednoho prvku při some, bez vlastního času nebo cache.

**Chyby a omezení:** Callback neověřuje typ c. Vstup bez příslušné řetězcové metody není ošetřen a může vyvolat chybu; podle deklarovaného toku jej poskytuje kontrolor. Nevymýšlí se skutečný chybný caller.

**Příklad / kontrola — NOT_EXECUTED:** c = [varovné slovo] → true; c = [varovné slovo] text → true; c = jiná chyba → false.
