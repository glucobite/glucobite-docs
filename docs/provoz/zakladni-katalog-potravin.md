# Základní veřejný katalog: obsah a opakovaný import

[Provoz](README.md) · [Veřejné potravinové API](../api/potraviny-hledani.md) · [Hledání na serveru](../technika/potraviny-server.md) · [Reference importu](../reference/backend/seed-potravin.md)

Vlastník: backend / veřejný katalog. Platnost podle [matice vydání](../zmeny/vydani.md). Ověření: 33 kontrol původního importu a ORM na paměťové SQLite. Skutečný server ani jeho databáze nebyly použity; pravost a aktuálnost jednotlivých nutričních hodnot tím není potvrzena.

## Účel a vstupní místo

Základní import naplní sdílenou tabulku public_foods pevně zadanými potravinami. Jedná se o společný zdroj pro hledání, nikoli o vytvoření osobních jídel nebo zaznamenání jejich konzumace. Kód není samočinným stahovačem aktualizovaných etiket.

Správní POST /api/v1/foods/seed vyžaduje require_admin, předá databázovou session do run_seed a vrátí statistiku. Samotná funkce neověřuje uživatele, takže její oprávnění závisí na volající cestě. Kontrakt a chybové odpovědi jsou v [API příručce](../api/potraviny-hledani.md). Pro tento zásah není v modulu implementovaný přepínač nanečisto.

## Co obsahuje aktuální zdroj

CZ_BASICS má 57 položek a RESTAURANT_CHAINS 26. Celkem jde o 83 položek s odlišnými názvy. Druhý seznam obsahuje také dvě položky bez značky, takže jeho název neznamená 26 záznamů se zdrojem restaurant.

Při importu dostane 59 bezbrandových položek zdroj manual; 24 značkových položek restaurant. Už zadaná confidence se zachová. U značkových položek bez ní se doplní D; u manual bez ní A. Základní seznam přitom některým položkám už výslovně dává B. Jde o pravidla importera, nikoli o nezávislé hodnocení každé potraviny.

Modul uvádí jako obecný původ USDA a veřejné informace restauračních řetězců. U jednotlivých řádků však neukládá přesný identifikátor původního záznamu, datum ověření ani datovanou citaci. Source=manual navíc neaktivuje stejný serverový příznak definice sacharidů jako source=usda. Pro praktickou interpretaci proto nelze automaticky přenést všechny vlastnosti USDA na každý základní řádek.

Výživová pole mají v modelu význam na 100 g: sacharidy, tuk, bílkoviny, vláknina a cukry v g/100 g, energie v kcal/100 g. Referenční porce je samostatně serving_size_g a případný text. Komentář nad restauračním seznamem říká „per serving“, ale importer čísla kopíruje přímo do polí per_100g a nijak je podle porce nepřepočítává. Dokumentace proto popisuje význam, se kterým pracuje aplikace; neslibuje, že byly zdrojové hodnoty každé položky nezávisle potvrzené jako správně normalizované.

U některých nápojů text porce uvádí mililitry, zatímco číselné pole je gramáž. Import neobsahuje hustotu ani převod ml na g. Označení jídla kategorií „Hypo lecba“ je pouze text v katalogu; nevytváří samo léčebný algoritmus, připomínku ani doporučenou dávku sacharidů.

## Pravidla vložení a aktualizace

Pro každou položku se hledá přesný název a přesný zdroj s limitem jeden. Není zde podmínka barcode IS NULL. Shodný řádek tedy může být aktualizován i tehdy, když už nese kód výrobku.

Při shodě se převezmou všechny položky slovníku s hodnotou jinou než None kromě source. Prázdný text a nula se přebírají. None ponechá dřívější hodnotu, takže opakováním nelze tímto mechanismem výslovně smazat starý nullable údaj. updated_at se nastaví na aktuální UTC čas i při shodných výživových číslech.

Nový řádek dostává vyjmenovaná jmenná, výživová a popisná pole. Import mu nepřiřadí barcode, source_id nebo last_fetched_at. U změny názvu v pevném seznamu se stará položka nedohledá jako přejmenovaná: může vzniknout další řádek a starý zůstat.

Po zpracování celého seznamu proběhne jediný commit. Vrácené seeded znamená počet nově připravených položek, updated počet nalezených shod a total jejich součet. Updated neznamená počet skutečně odlišných původních hodnot.

## Co znamená opakovatelný import

Na čisté syntetické databázi vzniklo při prvním běhu 83 řádků. Druhý běh vrátil seeded=0, updated=83 a zachoval jejich ID. Posunul však updated_at. Opakování je tedy schopné zachovat počet řádků při nezměněných identitách, nikoli bez vedlejších účinků.

Metoda neřeší již existující duplicity: vybere a změní jen jednu shodu. Nemá vlastní zámek mezi SELECT a vložením. Aktuální databázová session používá autoflush=False; v izolovaném testu proto dvě nové stejné položky v jediném vstupu vytvořily dva řádky před společným commitem. Současný pevný seznam takovou duplicitu neobsahuje, ale obecný příslib bezpodmínečné idempotence by byl širší než skutečná implementace.

Source defaulty se zapisují přímo do slovníků modulových konstant přes setdefault. Po prvním zavolání proto v témže procesu zůstávají doplněné. Nejde o změnu zdrojového souboru na disku.

## Chyba a návrat

Chyba čtení, chybějící povinný klíč položky, neplatné data nebo neúspěšný commit se propouštějí. Funkce sama neprovádí rollback ani nepřevádí částečný průchod na úspěšnou statistiku. Životnost session a ukončení požadavku jsou odpovědností okolní databázové vrstvy.

Když chyba nastane před commitem, v session mohou už být připravené objekty nebo změny. Zdejší kontrola doložila jejich přítomnost v paměťové session; nezkoušela produkční obnovu ani souběh PostgreSQL. Provozní zásah musí zohlednit, že úspěšné spuštění není důkaz aktuálnosti všech nutričních podkladů.

## Rozsah důkazu

Ověřovala se původní funkce, skutečný model PublicFood a skutečné SELECT/UPDATE/INSERT v SQLAlchemy nad SQLite v paměti. Nejprve byly prověřeny počty a mapování veřejných konstant, poté výslovně syntetické shody, duplicity, nula/null, čas a výjimky. Nastavení autoflush a expire_on_commit odpovídalo přečtenému database.py.

Nebyl použit konfigurační modul aplikace, síť, skutečná databáze ani účet. Ověření neprovádělo aktuální rešerši etiket 83 potravin; tento původ zůstává samostatným dokumentačním omezením. [Uživatelský návod hledání](../uzivatel/hledani-potravin.md) vysvětluje výběr konkrétní položky a přechod na kartu.
