# Rozpoznání prostřiku: klasifikační pravidlo

[Medicínská příručka](README.md) · [IOB](iob.md) · [Návod per](../uzivatel/inzulin-a-pera.md) · [Technické provedení](../technika/prostriky-pera.md)

ID: CALC-PEN-AUTO-PRIME. Výstup je označení zaznamenaného inzulinu jako prostřiku; neodvozuje se nová dávka. Jde o vlastní projektové pravidlo podle časové posloupnosti pera, volitelně zapínané uživatelem a ve výchozím stavu vypnuté. Projektový záznam rozhodnutí a implementace pochází z29.září2026. Tento původ není klinickou validací citlivosti nebo bezpečnosti klasifikace.

## Vstup a přesné rozhodnutí

Vstupem jsou nesmazané záznamy jednoho fyzického identifikátoru pera se zdrojem `novopen6`: čas, množství U, UUID, dosavadní příznak prostřiku a informace, zda byl řádek skutečně vložen právě proběhlým skenem. Nastavení má limit 0,5–4U po 0,5 a okno1–10min; výchozí hodnoty jsou 2U a5min. Samostatná mapa UUID uchovává uživatelské vrácení.

Označ se záznamem A pouze tehdy, když všechny následující podmínky platí:

1. Automatika je zapnutá, A dosud není prostřik a jeho UUID není ručně vrácené.
2. Množství A je kladné a nepřevyšuje nastavený limit o více než 1e−6U.
3. Existuje nejbližší záznam B s přísně pozdějším časem téhož pera; stejný čas se nepovažuje za následování.
4. B následuje nejpozději na přesné hranici nastaveného okna.
5. A nebo B je nový řádek právě zpracovávaného importu.

Kontroluje se první přísně pozdější záznam, nikoli libovolný pozdější nový záznam. Množství B nemusí být vyšší; pravidlo je dokonce samostatně neomezuje na kladné. Již označený prostřik může sloužit jako B. Z toho plyne možnost označení řetězu A→B→C jako dva prostřiky a jednu poslední dávku.

## Syntetické příklady

| Záznamy stejného pera, limit 2U a okno5min | Výsledek |
|---|---|
| Nové 2U v12:00, nové 8U v12:05 | První se označí; hranice je včetně. |
| Nové 2U v12:00, nové 8U po 12:05 | První se neoznačí. |
| Dva záznamy ve stejném čase a žádný pozdější | Ani jeden se z tohoto důvodu neoznačí. |
| Staré 2U v12:00, nové 8U v12:01 | Starý poslední záznam se může označit až nyní. |
| Staré 2U v12:00, staré 8U v12:01, nové 8U v12:02 | První dvojice nemá nový člen; pozdější nový záznam ji sám nepřeklene. |
| Nové 2U, o minutu později nové 2U, pak nové 8U | Označí se oba první záznamy. |
| Jen poslední nové 2U | Zůstane běžnou dávkou, dokud není doložen pozdější záznam. |

Množství a časy v tabulce jsou testovací vstupy, ne pokyny k aplikaci inzulinu. Pravidlo nepozná, kam inzulin skutečně odešel. Dvě skutečné dávky mohou splnit stejnou časovou a množstevní podmínku; prostřik bez pozdějšího záznamu ji naopak nesplní. V dostupném důkazu není klinická studie měřící míru takových záměn.

## Účinek a meze vrácení

Označený prostřik se vyřadí z navazujícího výběru inzulinových dávek pro IOB. Spotřeba náplně se zachová, protože její evidence zahrnuje odchod inzulinu z pera. Tyto dvě veličiny proto nemusejí odečítat stejné množství.

**Vrátit** mění dávku zpět a pokouší se uložit ochrannou značku. Úspěch změny dávky neprokazuje, že se podařilo značku uložit; její ztráta nebo selhání zápisu může dovolit nové označení. Také série více označení není atomická: po chybě může část změn zůstat. Přesné poruchové větve má [technická karta](../technika/prostriky-pera.md).

## Jak chybně označený prostřik najít a opravit

Automatika může jako prostřik označit i skutečně podanou dávku, když po ní do nastaveného okna následuje další záznam téhož pera. Čas a množství takové dávky v Deníku sedí, ale do aktivního inzulinu (IOB) se nezapočítá. Kontrola počtu dávek, času a množství proto chybné označení neodhalí; rozhoduje štítek prostřiku.

1. Po načtení pera aplikace oznámí, co automaticky označila, například „První záznam (… U, …) označen jako prostřik.“ nebo „Označeno jako prostřik: …“.
2. V **Deníku** mají automaticky označené dávky štítek „prostřik (automaticky)“, ručně označené „prostřik“. Když Deník místo nich ukazuje šedý řádek „… prostřiků skryto“, zapněte pro kontrolu v nastavení přepínač **Zobrazovat prostřik pera**.
3. Porovnejte označené záznamy s tím, co jste skutečně podali.
4. Dávku, která prostřikem nebyla, v **Deníku** dlouze podržte a v otevřené úpravě vypněte přepínač **Prostřik (test průtoku)** (popisek „Vyloučí dávku z IOB i statistik.“). Stejným přepínačem jde naopak ručně označit skutečný prostřik.

Výpočetní ověření zahrnuje původní pravidlo a jeho obálky s řízenými paměťovými úložišti. Potvrzuje popsané větve pro syntetické vstupy, nikoli skutečné podání, klinickou vhodnost zapnutí nebo bezpečnost individuálního limitu.
