# Jak funguje samostatný informační web

[Technická příručka](README.md) · [Návod návštěvníka](../uzivatel/informacni-web.md) · [API](../api/web-odber.md) · [Reference JavaScriptu](../reference/web/informacni-web.md)

Web je samostatný projekt uvnitř adresáře Web-GlucoBite s vlastním repozitářem a historií. Astro při sestavení vytvoří statické stránky; Cloudflare Worker vyřizuje vstupní požadavky a jednu dynamickou operaci odběru. Web nemá vlastní kontaktní databázi, spojení s FastAPI aplikace ani přístup k její zdravotní databázi.

## Průchod požadavku

```mermaid
sequenceDiagram
    participant N as Prohlížeč návštěvníka
    participant W as Worker informačního webu
    participant A as Statická aktiva
    participant T as Turnstile
    participant B as Brevo
    N->>W: Otevření stránky
    alt Alternativní doména
      W-->>N: 301 na hlavní doménu
    else Běžná stránka
      W->>A: ASSETS.fetch
      A-->>W: HTML nebo jiné aktivum
      W-->>N: Odpověď s doplněnými hlavičkami
    end
    N->>T: Ověření v prohlížeči
    T-->>N: Dočasný token
    N->>W: POST /api/odber
    W->>W: Vypínač, Origin, limit, JSON, souhlas
    W->>T: Ověřit token, hostname a action
    alt Neúspěšné ověření
      W-->>N: 400 overeni
    else Režim live
      W->>B: Žádost o double opt-in
      B-->>W: Přijetí nebo chyba
      W-->>N: 202, řízená chyba nebo nejistý výsledek
      B-->>N: Samostatný potvrzovací e-mail, pokud je potřeba
    else Simulace
      W-->>N: 202 bez volání Brevo
    end
```

Diagram ukazuje běžné větve. Vyplněná past na roboty vrací 202 ještě před Turnstile a Brevo; přesné pořadí všech odmítnutí uvádí [API kontrakt](../api/web-odber.md). Přechod na /potvrzeno po e-mailovém odkazu není voláním zdravotního serveru.

## Co vzniká při sestavení a co až za běhu

| Vrstva | Vstupy | Výsledek a vlastník stavu |
|---|---|---|
| Astro stránky a komponenty | Zdrojový text, nastaveni.ts, veřejné proměnné sestavení, nalezená aktiva | HTML/CSS/JS v dist. Údaje a podmínky jsou zafixované sestavením. |
| Skripty prohlížeče | DOM a události návštěvníka | Otevřený dialog, viditelné sekce, dočasný token a stav formuláře. Nejsou zdravotním záznamem ani trvalou frontou. |
| Cloudflare Worker | Request, vars, secrets a bindingy | Odpověď, provozní kód výsledku a případný požadavek poskytovateli. |
| Brevo | Žádost, seznam, šablona a vlastní nastavení služby | Kontakt a potvrzovací/odhlašovací průchod mimo tuto kódovou základnu. |
| Turnstile | Prohlížeč a serverové ověření tokenu | Výsledek ochrany proti automatizovaným požadavkům. Nenahrazuje potvrzení vlastníka schránky. |

Změna proměnné Workeru sama znovu nevygeneruje HTML. Stejně tak skrytí formuláře v novém sestavení nemusí vypnout již existující serverové API. Správce musí rozlišovat oba přepínače.

## Stránky a součásti

| Zdroj | Odpovědnost a návaznost |
|---|---|
| src/pages/index.astro | Poskládá hlavní obsah, zařízení, karty schopností, informační dialogy, ukázky, kontakt, novinky a FAQ. Data v polích se převádějí na HTML při sestavení. |
| src/layouts/Zaklad.astro | Přijímá titulek, popis, cestu a volitelné neindexovat=false. Z Astro.site sestaví canonical/OG URL, přidá metadata, globální CSS, obsah slotu a patičku. Chybný základ URL může selhat při sestavení. |
| Lista.astro | Logo a volitelná navigace. Bez kotvy=true ukáže jen logo; s ním vloží horní navigaci a plovoucí Obsah. CSS na úzkém okně ponechá horní odkaz novinek a ukáže Obsah. |
| Telefon.astro | Vezme první nalezený hlavní snímek. Při jeho absenci sestaví výslovně označenou ilustraci se smyšlenými hodnotami; nejde o načtení CGM. |
| Snimek.astro | Podle názvu bez přípony vybere obrázek, případně dostupné místo pro něj. Props určují popis, ikonu, třídu a režim celého snímku; samotná komponenta neověřuje soukromí obsahu. |
| Galerie.astro | Doplní kandidátům nalezená aktiva a odfiltruje chybějící. Zeznam hlavních ukázek řídí viditelnost celé sekce; příklady souvislostí jsou její podčást. Vytváří tlačítka, popisky a dialogy. |
| Pribeh.astro | Při sestavení vybere autorův obrázek nebo náhradu a vloží redakční příběh. Volitelné jméno lékařky vychází z nastaveni.ts. |
| Vyvoj.astro | Renderuje pevná čísla, popis rolí a vysvětlení vývoje. Dvojí seznam čísel slouží pro desktop a rozbalení na mobilu; nejde o dva různě získané zdroje. |
| OdberFormular.astro | Rozhodne podle build přepínače a veřejného klíče, zda vloží formulář a skripty, nebo náhradní kontakt. Připraví výchozí vypnuté tlačítko. |
| Paticka.astro | Kontakt, odkaz na soukromí a rok podle času sestavení. Rok se po nasazení sám nepřepočítává při každé návštěvě. |
| potvrzeno.astro / odhlaseno.astro | Statické závěrečné texty s noindex a návratem. Neobsahují ověření tokenu ani změnu kontaktu. |
| soukromi.astro | Publikovaný text verze souhlasu a ochrany soukromí. Jeho prohlášení nejsou automatickou kontrolou skutečné konfigurace poskytovatelů. |
| 404.astro | Stránka nenalezené cesty s návratem na úvod; dohledání chyby ve zdravotní aplikaci neprovádí. |

Astro generuje statický výstup s trailingSlash=never a build.format=file. Vrstva aktiv má vlastní html_handling=drop-trailing-slash. Nelze z toho odvodit, že každá původní cesta vždy projde stejnou zvláštní větví Workeru: ten porovnává pathname před vrácením aktiv.

## Klientské stavy a přístupnost

Formulář drží token a identifikátor widgetu pouze v paměti stránky. Ověření musí projít i po serverové stránce. Po dokončení odeslání se token vždy vymaže; zadané pole se resetuje při 202. Výsledek se vkládá přes textContent, chybová zpráva má role=alert a ostatní zpráva role=status. Bez nalezeného formuláře se jeho skriptová větev vůbec nespustí.

Galerie i textová vysvětlení používají společný skript a nativní dialog. Vlastní kód připojuje otevření, křížek a zavření při cíli click rovném dialogu. Správu klávesnice, focus a Escape poskytuje prohlížeč; izolovaná zkouška jeho skutečné provedení nenahrazuje.

Odhalování sekcí je postupné vylepšení. Bez JavaScriptu a při omezeném pohybu zůstává obsah viditelný. Observer pracuje jen s prvky původně pod oknem a po zobrazení je přestává sledovat. Dvousekundový časovač zobrazí celý odložený seznam. Pokud prohlížeč časovače pozastaví, dvě sekundy nejsou pevnou provozní zárukou.

Globální CSS má viditelný focus, přeskočení obsahu a pravidla omezeného pohybu. Hlavní výzva pulzuje třikrát, některé dekorativní záře mají opakovanou animaci; reduced-motion je vypne. Nejde o samostatný důkaz úplné přístupnosti.

| Mez šířky | Skutečný účinek současných pravidel |
|---|---|
| Do 1080px | V horní navigaci jsou skryty odkazy mimo Chci novinky a zobrazuje se plovoucí Obsah. |
| Do 760px | Galerie se mění na vodorovný posuvný pás; příběh na jeden sloupec. |
| Do 640px | Kompaktní sazba; menší karty často ve dvou sloupcích, kompatibilita v jednom. Počty vývoje jsou pod rozbalením. Pozdější pravidlo sekcí 46px přepisuje dřívější 64px. |
| Do 480px | Menší vnitřní odsazení formuláře a informačního dialogu. |
| Do 360px | Menší karty, kroky a čísla přecházejí do jednoho sloupce. |

Celý global.css byl přečten v pořadí kaskády; komentář „karty po dvou“ u kompatibility nepřebíjí skutečné grid-template-columns:1fr.

## Hlavičky, cache a vyhledávače

Statická bezpečnostní politika je ve public/_headers a zrcadlí ji STRANKA_HLAVICKY Workeru. Worker doplňuje pouze chybějící hlavičky; již přítomnou politiku nepřepíše. Proto čtení konstant není důkazem přesného výsledku každé živé odpovědi. API odpovědi mají vlastní sadu.

CSP dovoluje skripty a ověření Turnstile z příslušného hostitele, jinak převážně vlastní zdroje. Zakazuje vkládání do rámců, objekty a libovolné inline styly/skripty. Externí skript zapsaný v Astro pomocí is:inline má stále atribut src a žádné vlastní vložené tělo; tento Astro příznak se nesmí zaměnit za skutečný inline JavaScript v HTML.

Úspěšná aktiva /_astro/* mají dlouhou immutable cache. Worker od zdrojové verze 0.18.1 přepíše Cache-Control na no-store u každé vrácené odpovědi aktiv se statusem alespoň 400, bez ohledu na příponu a původní hlavičku. Úspěšné odpovědi a přesměrování mimo zvláštní cesty si vlastní cache zachovají. Pokud ASSETS vyvolá výjimku, žádná Response nevznikne a tento obal ji nepřeloží. Oprava zpětně nevymaže dříve uloženou chybu prohlížeče. Potvrzovací a odhlašovací cesty mají zvláštní no-store/noindex. Robots.txt zakazuje procházení API a těchto koncových stránek; sitemap uvádí úvod a soukromí. Ani robots ani noindex nejsou přístupovým oprávněním.

## Hranice důkazů

31 karet šesti původních runtime JavaScriptových modulů; další čtyři karty nabídky jsou v [současném doplňku](../reference/web/obsah-podcast-jidlo.md). Původní moduly mají samostatnou [referenci](../reference/web/informacni-web.md). Statické komponenty, CSS, konfigurace a sestavovací skripty mají kontrolu zdrojů; v tomto běhu nebyl znovu sestaven skutečný web ani otevřeny jeho zdravotní obrázky. Marketingový popis funkce aplikace se posuzuje proti příslušné technické a medicínské kartě, nikoli jako náhradní doklad její účinnosti.


Doplňující reference: [šablony a kontrola výstupu](../reference/web/sablony-a-kontrola.md), [testy a jejich helpery](../reference/web/testy.md), [provozní skripty](../reference/web/provozni-skripty.md) a [35 skupin konfigurace se souborovou mapou](../reference/web/konfigurace-a-soubory.md).


## Současný obsah a meze důkazů

[Nabídka Obsah, podcast a popis jídla](web-obsah-podcast-jidlo.md) vysvětlují současnou kompozici, všechny nové callbacky, statické novinky, nastavení médií a rozdíly mezi stručnou prezentací a úplným mobilním postupem. Web nemá vlastní AI API ani zdravotní výpočty.

Worker má dřívější původní sadu 25 testů a deset kontrol cache. Současný doplněk obsahuje 23 kontrol původní nabídky a 13 kontrol dat a zdrojových vazeb. Tyto důkazy nenahrazují nové sestavení, vizuální průchod nebo potvrzení přesného živého nasazení.
