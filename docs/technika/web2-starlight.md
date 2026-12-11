# Obsah Starlightu, rámečky a hledání webu2

[Technická příručka](README.md) · [Návody a hledání pro čtenáře](../uzivatel/web2-navody-a-hledani.md) · [Reference](../reference/web/web2-starlight.md) · [Navigace](web2-navigace.md) · [Sestavení](web2-sestaveni.md) · [Převzetí zdrojů](web2-vydani.md)

Web2 používá dvě šablonové cesty. Vlastní stránky mají layout Zaklad, zatímco návody, výpočetní karty a úvod pro vývojáře patří do kolekce Starlight. Sdílejí navigaci, ale způsob načtení obsahu, titulek a rámečky mají vlastní odpovědnost. Přítomnost šablony nebo atributu kontroly není odborné potvrzení jejího textu.

## Současný obsah a produkční výběr

Na revizi webu `8d61f7d` (25. 11. 2026) je ve zdrojích kolekce 65 Markdown souborů: 58 návodů pod `navody/`, šest stránek `jak-se-pocita/` a úvod `pro-vyvojare/index.md`. Všechny mají stav navrh, žádný pripravuji ani hotovo. Úvod pro vývojáře uvádí, že kód je veřejně na GitHubu ve dvou repozitářích (`glucobite/glucobite` a `glucobite/glucobite-garmin`), a popisuje části projektu se složkami, kudy tečou data, licence, chráněné oblasti a přispívání s podpisem DCO; bezpečnostní chybu odkazuje na stránku Kde hledat pomoc. Dřívější popis čtrnácti souborů s třinácti prázdnými kostrami platí pro přezkum z 23. 10. 2026.

Konfigurace nejprve zavolá a dokončí základní docsLoader. V náhledu položky ponechá. V produkci ze store smaže každou, jejíž data.stav není přesné hotovo. Chyba základního načtení se propaguje; wrapper po ní nevytvoří vlastní úspěšný výsledek. V nynější zdrojové kolekci proto není žádný hotový obsah pro tuto produkční větev. To je stav deklarace, ne nový skutečný produkční build. Na revizi webu `9a19500` (1. 12. 2026) rozhoduje přepínač `NAVRH_NA_WWW` ve `src/zverejneni.mjs`: v produkci zůstává hotovo i navrh a vyřadí se jen pripravuji. Kolekce má 66 souborů ve stavu navrh, v produkci tedy vzniknou všechny.

```mermaid
flowchart TD
  M[Markdown zdroje] --> L[Základní Starlight loader]
  L --> V{Režim produkce?}
  V -->|ne| N[Ponechat načtené položky]
  V -->|ano| H[Ponechat jen stav hotovo]
  N --> S[Starlight šablony]
  H --> S
  S --> T[Titulek, navigace a rámečky]
  T --> I[Statické HTML a hledací index při buildu]
```

Vlastní catch-all stránka je jiný mechanismus: v náhledu vybírá jen nestarlightové cesty ve stavu pripravuji. Současná mapa takovou položku nemá, takže getStaticPaths vrací prázdné pole i v náhledu. Původní generování parametrů kořene a vnořené cesty bylo ověřené na umělé mapě. Produkční větev vrací prázdné pole vždy. Tento fallback není živý HTTP router ani náhrada všech Starlight dokumentů.

## Co vlastní schéma skutečně vyžaduje

| Pole | Vlastní rozšíření schématu | Co z něj neplyne |
|---|---|---|
| ucel | String, povinný | Neprázdný nebo věcně správný obsah; prázdný string projde. |
| stav | pripravuji, navrh nebo hotovo | Nezávislé schválení vlastníkem či odborníkem. |
| brana | Neprázdné pole hodnot hned, pravnik, repo | Uskutečnění příslušné kontroly, přihlášení nebo souhlasu. |
| verze | Volitelný string | Skutečné vydání, nainstalovaná verze nebo úplná kompatibilita. |
| zkontrolovano | Volitelný string | Formát data, identita kontrolora nebo provedená odborná revize. |

V přezkumu se vykonalo původní rozšíření se skutečným Zod/v4 reexportovaným instalovaným Astrem. Základní docsSchema a docsLoader byly pro izolaci nahrazené explicitními recordery. Výsledky tedy dokládají tato vlastní pole a wrapper, nikoli kompletní validaci všech standardních Starlight polí nebo jeho skutečné načtení souborů.

Odborné datum se nesmí automaticky vyplnit datem změny souboru či této kódové kontroly. RamecekVerze při chybějícím údaji výslovně zobrazí zatím žádné vydání a zatím ne; předaný text sám nevaliduje. Prázdný string není undefined a defaultem se nenahradí. Statický kontrolní atribut a skutečně doložené odborné převzetí jsou dvě různé věci.

## Společné adaptéry Starlightu

Hlava vloží standardní Head a vlastní metadata stavu/bran; v náhledu také noindex. Analytický beacon patří pouze do produkce s neprázdným veřejným tokenem. Hlavicka vkládá jen společnou lištu s obyčejným odkazem Hledat na `/hledat` (od 19. 11. 2026). Patička vloží společný spodní krok průvodce; patičku webu vkládá `sl/Ramec.astro`.

Titulek odvodí cestu z route.id odstraněním index. Vždy přidá drobečky, horní průvodce a standardní titulek. Kořen a potomci návodů i výpočtových karet mají rámec verze/kontroly a odkaz Nahlásit chybu v návodu. Jen potomkové výpočetní karty mají také pevný bezpečnostní blok. Není vložen do přehledu Jak se počítá. Návrhový a připravovaný stav přidávají příslušný vysvětlující blok.

BezpecnostniRamecek je nyní provizorní text s výslovnou poznámkou o konečném znění. Šablona jej vkládá nezávisle na Markdown těle, ale tím nedokládá jeho právní či klinické schválení. Pripravuji pouze vypíše účel a brány; brány nejsou oprávnění. Navrh se ukazuje jen mimo produkci. Prázdný ThemeSelect adapter je záměrný: vlastní poskytovatel tématu odkazuje na místní tema.js, který nastaví light a nepřebírá volbu z úložiště.

## Vlastní stránky a metadata

Zaklad skládá ostatní vlastní stránky. Titulek a popis vycházejí ze stranky, kanonická URL se počítá jen při produkci a Astro.site. V náhledu či při neindexovat přidá noindex, do main vloží Pagefind body. Společné menu, drobečky, průvodce a patička používají [dříve popsanou navigaci](web2-navigace.md).

Kanonická větev má i sociální metadata a deklarovaný RSS alternate odkaz /novinky/rss.xml. Samotná deklarace metadat neověřuje dostupnost tohoto cíle; tato kapitola jej nepovažuje za provedený odběr RSS nebo potvrzený živý výstup. Podobně veřejný analytický token a povolená CSP doména nejsou důkaz uskutečněného měření.

## Jak se spouští hledání

Samostatná stránka /hledat vkládá místní Pagefind UI CSS/JS, kontejner hledani a vlastní hledat.js. Je neindexovaná a její hledací obsah nese značku ignore. Při vypnutém JavaScriptu má viditelný noscript text. Vlastní skript zaregistruje DOMContentLoaded a teprve v jeho callbacku zkusí vytvořit PagefindUI.

Pokud knihovna chybí, callback mlčky skončí. Není v něm náhradní chybová obrazovka. Při přítomnosti knihovny jí předá kontejner, zapnuté dílčí výsledky, vypnuté obrázky a český placeholder a zprávu pro nenalezený dotaz. Skutečné hledání, index, načítání fragmentů a celý síťový profil knihovny nejsou touto vlastní krátkou obsluhou implementované ani jejím constructor recorderem potvrzené. Na revizi webu `acd4e90` (1. 12. 2026) skript navíc předává texty počtu výsledků bez skloňování a nad výsledky ukazuje blok Doporučené návody. Ten obsahuje nejvýš tři odkazy na návody podle klíčových slov dotazu z pevného seznamu `DOPORUCENI`, nezávisle na indexu.

Pagefind je zapnutý v sestavovací konfiguraci. Z toho nelze odvodit aktuálnost existujícího indexu ani kvalitu výsledků konkrétního dotazu bez skutečného buildu a čtenářské zkoušky. V tomto přezkumu neproběhly. Téma stránky bylo ověřené jen jako zápis do paměťového datasetu, ne jako prohlížečový CSS výsledek.

## Ověření a dohledatelnost

Šest vlastních funkcí a 14 logických jednotek sedmnácti zdrojů má samostatné reference. Třináct totožně prázdných koster je odůvodněná skupina se seznamem souborů a otisky, nikoli třináct odborně dokončených návodů. Prošlo 31kontrol:28vykonaných nad původním loader wrapperem, skutečným vlastním Zod rozšířením, frontmatterem a vlastními skripty a3statická tvrzení o šablonách/obsahu.

Nevykonaly se skutečné komponenty Default/Search, plný Astro/Starlight render, Pagefind index a dotazy, DOM/CSS engine, čtečka, telefon, síť či nasazení. [Přesný rozsah důkazů](../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).
