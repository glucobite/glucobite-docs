# Mapa stránek, menu a průvodce webu 2

[Technická příručka](README.md) · [Postup čtenáře](../uzivatel/web2-pruvodce.md) · [Reference navigace](../reference/web/web2-navigace.md) · [Nové menu a skript](../reference/web/web2-menu.md) · [Worker a režim](web2-worker.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a); horní menu, zvýraznění a počty položek menu i patičky doplňuje stav na revizi `0930da5` z téhož dne (dávka U-28c) a na revizi `acd4e90` z 1. 12. 2026. Web se nesestavoval a nasazení se neověřovalo.

Připravovaný web 2 používá čtyři tematické rozbalovací skupiny a samostatné vstupy Domů, Pomoc (`/pomoc`) a Fórum (`/forum`). Dřívější přezkoumaný základ mapy, menu a skriptu popisuje verzi 0.35; pracovní obsah a styly až 0.37 mají [samostatné aktuální doplnění](web2-obsah037.md). Nasazení náhledu či přepnutí veřejné domény nejsou doložené samotným čtením a izolovanými případy. Redakční stav, přístup přes Access, odborné schválení a nasazení jsou různé skutečnosti. Číslování kroků má níže samostatný současný zdrojový doplněk bez nového běhu starších zkoušek.

## Mapa, stav a viditelnost

Následující počty patří přezkoumanému zdrojovému základu 0.35 z 23. 10. 2026, nikoli nové inventuře současného webu: `stranky.ts` vytváří 29 záznamů. Pomocník `s` nastaví cestu, titulek, účel, pole bran a výchozí stav `pripravuji`; poslední rozbalené `navic` může předchozí pole přepsat. Následující smyčka nastaví podle množin HOTOVO/NAVRH čtyři stránky `hotovo`, dvanáct `navrh` a třináct `pripravuji`. Počty nejsou počtem nezávisle převzatých návodů. Na revizi `8d61f7d` má mapa 88 záznamů; hotovo jsou dál jen soukromí, hledání, potvrzení a odhlášení odběru. Na revizi `acd4e90` má 89 záznamů, přibyl návod `/navody/predani` (Nastavuji GlucoBite někomu blízkému) ve stavu návrh.

`viditelna` v náhledu vrací true i pro neznámou cestu. V produkci vyžaduje přesný záznam se stavem hotovo: nyní soukromí, hledání, potvrzení a odhlášení odběru. Na revizi webu `9a19500` (1. 12. 2026) stačí stav, který pustí přepínač `NAVRH_NA_WWW` ve `src/zverejneni.mjs`, tedy hotovo i navrh. V produkci se tak ukazují odkazy na všech 89 stránek mapy (85 navrh, 4 hotovo). Pole bran hned/pravnik/repo sama nevyhodnocuje. Řídí výběr odkazů, nevytváří stránku ani přístupové oprávnění. Skutečný zámek patří [Workeru](web2-worker.md), další obsahové brány [Starlightu](web2-starlight.md).

`najdi` hledá přesnou cestu bez normalizace. `drobecky` skládá její prefixy a titulky z mapy; neznámému prefixu ponechá segment. `Lista` před zvýrazněním odstraní koncovou `.html` a lomítko. Tuto úpravu ostatní volající automaticky nedostávají.

## Skupiny menu a patička

| Vstup | Obsah |
|---|---|
| Domů | Úvodní stránka |
| O aplikaci | Jak funguje a co obnáší, úplný seznam funkcí, podporovaná zařízení, Kolik to stojí (`/co-to-je#naklady`), Na co se spolehnout (`/co-to-je#verit`), Pro rodiče, Pro lékaře, Jak aplikace počítá |
| Nový uživatel | Mapa cesty, pět kroků zprovoznění, Nastavuji to někomu blízkému (`/navody/predani`) a slovníček; na revizi `0930da5` místo předání řešení potíží (na revizi `8d61f7d` i Cesta a cena, `/co-to-je#cesta`) |
| Stávající uživatel | Přehled, návod k aplikaci, vydání, známé problémy, kompatibilita, aktualizace, zálohy a obnova, každý den, řešení potíží, kontrola serveru, výpadek proudu a restart, údržba serveru, darování dat (`/ai-modely#darovani`); tři položky serveru přibyly na revizi `0930da5` |
| O projektu | Příběh, vznik, nápady, podcast, spolupráce, licence, AI modely a darování dat, vývojáři, dokumentace |
| Pomoc | Kde hledat pomoc na `/pomoc`: body pomoci, časté otázky, hlášení chyb, komunita a kontakt |
| Fórum | Fórum na `/forum` a jeho podstránky |

Přezkoumaný katalog MENU ve zdrojovém základu 0.35 z 23. 10. 2026 měl čtyři skupiny s 6/6/8/7 položkami, celkem 27. Na revizi `8d61f7d` má 8/9/10/9 položek, celkem 36; na revizi `0930da5` 8/8/13/9, celkem 38, a na revizi `acd4e90` také 8/8/13/9. Některé href míří na kapitolu jiné stránky. `viditelnaPolozka` pro dostupnost odstraní fragment, nikoli query; původní odkaz zůstane zachovaný. `Lista` vytvoří kopie skupin s dostupnými položkami a prázdné skupiny odstraní. V tehdejším produkčním modelu nezůstává žádná z těchto návrhových skupin ani kontakt. Samostatné logo a Domů mají vlastní šablonové odkazy; filtrování skupin samo nepovoluje jejich cílové stránky.

`skupinaStranky` určuje zvýraznění. Přesné `/pomoc` a `/slovnicek` patří do kontaktu, `/forum` a jeho podstránky do fóra, cesty `/dokumentace/` a přesné `/ai-modely` do O projektu, `/jak-se-pocita` s potomky, podstránky `/podporovana-zarizeni/` a přesné `/navody/rodice` do O aplikaci a přesný návodový rozcestník do Nový uživatel. Jinak vybere první skupinu obsahující odpovídající základní cestu a kapitoly návodu k aplikaci mimo menu přiřadí Stávajícímu uživateli. `/co-to-je` proto zvýrazní O aplikaci; na revizi `8d61f7d` na jeho kapitolu `#cesta` odkazoval také Nový uživatel, na revizi `0930da5` už ne. Kontrolu serveru, výpadek a restart a údržbu serveru zvýrazní na `0930da5` Stávající uživatel. Na revizi `acd4e90` vrací `skupinaStranky` Stávajícího uživatele výslovně, ještě před hledáním v MENU, pro sedm cest: kontrolu serveru, výpadek a restart, aktualizaci, údržbu, bezpečnost a stěhování serveru a řešení potíží. Nejde o historii návštěv ani záznam dokončení.

Desktop vykresluje skupiny jako nativní `details` se společným `name="gb-menu"`; šablona tím žádá otevření jedné skupiny. Mobilní vnější Menu obsahuje jiné vnořené `details`, bez společného name. Aktuální mobilní podskupina začíná otevřená a ostatní lze rozbalovat samostatně. Obě varianty přebírají stejné filtrované položky. Jen desktopový přesný odkaz dostává `aria-current=page`; odkazy s fragmentem tím automaticky neoznačí základní stránku. Hledání může být slot Starlightu nebo vlastní odkaz, GitHub má samostatnou zástupnou větev.

Tento popis patičky a její počty pocházejí z posudku 0.35 z 23. 10. 2026; v úzkém doplnění číslování se znovu nepřezkoumávaly. Patička odvozuje čtyři skupiny z MENU a přidává Kontakt a právní: v náhledu tedy pět sloupců a 30 odkazových položek. Před vykreslením filtruje základy href přes viditelna a zahazuje prázdné sloupce. Současnému produkčnímu modelu zůstane právní sloupec s odkazem na soukromí. Na revizi `8d61f7d` má patička v náhledu pět sloupců a 41 odkazů (na revizi `0930da5` i `acd4e90` 43); pátý sloupec Kontakt a právní vede na Kde hledat pomoc, Fórum, Pravidla fóra, Slovníček a Ochranu osobních údajů. Rok se bere z hodin při sestavení, hotové HTML jej samo nepřepíná.

## Zavírání a přilepení hlavičky

`lista.js` při kliknutí vyhledá otevřené desktopové skupiny a vnější mobilní Menu. Kontejner zavře, pokud kliknutí přišlo mimo něj nebo na odkaz. Bez zásahu do výchozí navigace se tím požádá o zavření po výběru odkazu. Kliknutí na obyčejný obsah uvnitř jej ponechá. Vnitřní mobilní skupiny skript přímo nevyhledává. Na revizi `acd4e90` skript při načtení nastaví tlačítku nabídky návodů Starlightu přístupný název „Kapitoly návodu“, aby ho čtečka obrazovky hlásila tímto jménem.

Escape zavře každý nalezený otevřený kontejner a zkusí zaměřit jeho první summary. Při více současně otevřených prvcích žádá fokus postupně. Ostatní klávesy ignoruje. Skript nevytváří vlastní navigaci šipkami ani past fokusu. Bez skriptu zůstávají prvky nativním HTML; skutečná podpora a fokus konkrétního prohlížeče se v tomto přezkumu neověřovaly.

Vlastní layout má proužek stavu nad hlavičkou; hlavička vloží `Lista prouzek=false`, aby se proužek neopakoval. CSS žádá sticky horní polohu, z-index 90 a scroll-margin-top 76 px pro kotvy. Starlight má vlastní hlavičkový kontext. Deklarace a poloha ve zdroji nejsou měřením skutečného přilepení, zalomení či přístupnosti.

<a id="čtyři-kroky-zprovoznění-a-spodní-průchod"></a>
<a id="ctyri-kroky-zprovozneni-a-spodni-pruchod"></a>
## Kroky zprovoznění a spodní průchod

Ve zdroji `KROKY_NAVODU` je nyní pět kroků: **Vlastní server → Sestavení aplikace → První spuštění → Widget a ciferník na hodinky → Upozornění a zkouška**. `Lista` nejprve filtruje kroky přes `viditelna` a promítne je na přesné cesty. `cisloKroku` vrátí první index nalezené cesty plus jedna nebo `undefined`. `Pruvodce` ve vymezeném vstupním kontextu filtruje tentýž seznam stejným pravidlem. Jde o shodu zdrojového pořadí, nikoli o provedenou instalaci, skutečný render či doložené nasazení.

Při přípravě položek menu je původní `p.krok` pouze příznakem pravdivosti. Jeho číslo se přepíše odvozeným pořadím, nebo `undefined`; při nule či chybějícím příznaku se číslo nepřidělí. Obě varianty menu čtou stejný připravený výsledek. Například hypoteticky viditelné druhý a pátý zdrojový krok dostanou čísla 1 a 2, pokud mají pravdivý příznak a přesnou cestu v tomto seznamu. Starší popis rozdílu pevných čísel menu a průvodce patřil předchozímu zdrojovému stavu.

Viditelnost položky menu odstraňuje fragment před kontrolou stránky, ale hledání čísla porovnává původní přesnou cestu. Viditelný odkaz s fragmentem proto může zůstat bez čísla. Seznam se netřídí ani nededuplikuje; případná duplicitní cesta vezme první index. Chybějící cesta a prázdné pole dávají `undefined`, ne nulu. Kopie skupin a položek jsou mělké, původní `MENU` se nepřepisuje.

Tento doplněk byl vyložen ručně ze současné `Lista.astro` a omezených vstupních kontraktů. Pět individuálních příkladů a čtyři hraniční případy zůstávají `NOT_EXECUTED`. [Přesné karty číslování](../reference/web/web2-menu.md#web2-menu-step-numbering) oddělují nové callbacky od historických ordinalů. Dřívější úspěšné zkoušky se neopakovaly.

Horní ukazatel vzniká jen v příslušném návodu a poloze nahore. Předchozí dílek má třídu hotovo podle nižšího indexu, nikoli uloženého splnění. Web nečte instalaci, účet, cookie ani místní záznam dokončení.

Spodní navigace vede v krocích na následující dostupný krok a z posledního případně na Stávající uživatel. První se vrací na přehled návodů. Samotné `/navody` nabídne první krok a návrat na Co to je. Řada KNIHY obsahuje na revizi `8d61f7d` Co to je, Návody a Stávající uživatel; Pomoc do ní nepatří. Stávající uživatel nemá návrat na Návody. Některé stránky (příprava senzoru, Raspberry Pi, Tailscale, levný start, kde provozovat server) mají v Pruvodce vlastní cíl karty Další. Na revizi `acd4e90` má karta Další za Prvním spuštěním podtitul „Jen máte-li hodinky Garmin. Bez nich rovnou krok 5: Upozornění a zkouška“.

`popis` nyní používá samostatný místní objekt KNIHA s titulkem a podtitulem, nikoli starý seznam menu. Neověřuje však znovu dostupnost rodičů; budoucí částečně schválené kombinace vyžadují konkrétní kontrolu. `vObalu` řídí pouze obalovou třídu.

## Shrnutí, kapitoly a veřejná nastavení

VKostce spojuje shrnutí s volitelnými místními odkazy. Neotevírá automaticky vnořenou kapitolu a používá pevné nadpisové ID, proto má být běžně jednou na stránce. Na revizi `8d61f7d` ji vkládá jen `/podporovana-zarizeni/hodinky`. Pojmy sdílí bubliny a slovníček; jejich dotykový, klávesnicový a čtečkový průchod má samostatný neuzavřený rozsah.

Na HEAD webu `8d61f7d` je `GITHUB_URL` adresa veřejného repozitáře `glucobite/glucobite` a `LICENCE` text zvolených licencí (kód AGPL-3.0-or-later, hodinky GPL-3.0-or-later, návody a snímky CC BY-SA 4.0, popisy rozhraní CC0 1.0, technická dokumentace CC BY-SA 4.0 od revize webu `c17d616` z 8. 12. 2026, dříve CC BY 4.0). `ANALYTIKA_TOKEN` zůstává prázdný, takže měřicí skript se nevkládá.

Označené odkazy menu a patičky mají výjimku z pravidla zákazu cizích fragmentů. [Kontrola sestavení](web2-sestaveni.md) vysvětluje přesný regex, kontrolu souboru a neověřenou existenci cílového ID.

## Ověření

Historický přezkum menu 0.35 z 23. 10. 2026 pokrýval 35 případů navigace, původního skriptu s výslovnými modelovými prvky v paměti a oddělených šablonových tvrzení; dále 14 případů kontroloru odkazů a 20 statických kontrol CSS/markup. Celkem 69 nových případů. Nespouštěl se úplný původní balík 84 testů, Astro build, prohlížeč, telefon ani nasazení. [Přesné důkazy](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023). Nové číslování popsané v současném doplňku tímto starým výsledkem není nově vykonané ani převzaté.

Následný historický doplněk obsahoval 13 zdrojových případů [obsahu 0.37](web2-obsah037.md) pro místní CTA, zachované aliasy a nové stylové kontrakty. Starších 69 případů se neopakovalo. Nové CSS deklarace nejsou další nativní průchod menu nebo computed kaskáda.
