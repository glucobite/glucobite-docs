# Požadavky, vysvětlení systému a otázky ve webu 2

[Technická příručka](README.md) · [Čtenářský postup](../uzivatel/web2-zacinam-a-faq.md) · [Reference](../reference/web/web2-pruvodni.md) · [Navigace](web2-navigace.md) · [Funkce](web2-funkce.md) · [Obsah Starlightu](web2-starlight.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a). Web se nesestavoval a nasazení se neověřovalo.

Požadavky, cenu a důvěru dnes soustředí Co to je (`/co-to-je`), zařízení Podporovaná zařízení (`/podporovana-zarizeni`) a otázky Kde hledat pomoc (`/pomoc`). Samostatná stránka Je to pro mě (od 18. 11. 2026 s adresou `/je-to-pro-vas`) je od 19. 11. 2026 zrušená; krátké rozhodnutí je na úvodu v části Je to pro vás? Ve 30 vteřinách. Všechny tyto stránky mají v mapě navrh. Tyto stránky nejsou instalátorem, automatickou zkouškou kompatibility nebo potvrzením hotového veřejného návodu. Skutečné sestavení a správu popisuje [provozní příručka](../provoz/README.md) pro doložené vydání.

## Je to pro mě: požadavky a cesta k provozu

Stránka Je to pro mě je zrušená. Kam přešly její části na revizi `8d61f7d`:

| Dřívější část | Kde je dnes |
|---|---|
| Požadavky (nutná a volitelná zařízení) | Úvod, část **Je to pro vás? Ve 30 vteřinách** (hodí se, zatím se nehodí, jen částečně, co to není); podrobně `/podporovana-zarizeni` po skupinách telefon, senzory, inzulin a pera, hodinky, server a počítač na sestavení |
| Rozbalení senzoru, pera nebo pumpy, nositelných zařízení a iPhonu | `/podporovana-zarizeni#vic-senzory`, `#vic-inzulin`, `#vic-nositelne` a `#iphone`; přibylo `#jine-znacky` pro telefony jiných značek |
| Cesta a cena, vlastní server, Zní to složitě | `/co-to-je#cesta` (kotva `#naklady`) s milníky, cenami a časy a s rozbaleními `#vlastni-server` (InfoServer) a `#slozite` |
| Důvěra, odpovědnost, alarmy a výpadky | `/co-to-je#verit` (kotvy `#odpovednost`, `#alarmy`, `#vypadek`) |
| AI modely a darování dat | Samostatná stránka `/ai-modely` |
| Vaše data (VaseData, kotva `#sdileni-dat`) | Bez náhrady; komponenta VaseData zůstává ve zdroji, ale žádná stránka ji nevkládá |
| Kde GlucoBite je teď (tři stavové karty) | Bez náhrady; sekci odebral commit `08d16f1` (web 0.125.0) ještě před zrušením stránky |
| Závěrečné rozhodnutí | Tlačítka **Hodí se mi: kde začít** (`/navody#co-pripravit`) a **Podrobnější odpověď** (`/co-to-je`) na úvodu; novinky v části `#novinky` úvodu |

[Historický popis návrhu 0.37](web2-obsah037.md) dokládá tehdejší aliasy a zdrojové hranice.

Část Je to pro vás? na úvodu je pevný text se značkami ano, ne a částečně. Nezjišťuje připojený hardware; značka vlastního serveru není úspěšná zkouška jeho dosažitelnosti. Nic se neobjednává a nevolá konfigurační API. Komponenta SCimFunguje s řadami nutne/volitelne je ze zdroje odebraná.

Sdílené Milniky ukazují **Start: tady jste → Server → Aplikace → Propojení a zkouška → Cíl: běží** s orientačními časy (server 4–8 hodin, aplikace 3–6 hodin, propojení asi hodina, zkouška upozornění přes den a noc) a cenami. Vkládá je úvod (zkrácená varianta s náklady) a `/co-to-je#cesta`. Neexistuje uložené splnění ani výpočet ceny či času; čísla jsou redakční odhad.

InfoServer rozlišuje malý počítač doma, Raspberry Pi nebo NAS (vyzkoušeno i na Raspberry Pi 3 B+) a pronajatý VPS; není tím doložená podporovaná architektura nebo obnova. InfoIphone na `/podporovana-zarizeni#iphone` nevytváří iOS sestavení. Jeho sazby a distribuční tvrzení nejsou ověřené jako aktuální externí pravidla a nepřebírají se jako instalační instrukce.

Hranice důvěry dnes tvoří sekce `#verit` na `/co-to-je` (GlucoBite je a není, Vy zajistíte, výpadky). CoNeni je odebraná a VaseData žádná stránka nevkládá. Žádný účet, předplatné, souhlas nebo instalace se tím nezakládá.

## Co to je: přehled a hranice zjednodušení

Na revizi `8d61f7d` začíná Co to je úvodem a sekcí **Jak to funguje: kudy tečou data** (`#jak-funguje`) s ilustrací celku a číslovaným seznamem čtyř částí: senzor s oficiální aplikací výrobce, vlastní server, aplikace GlucoBite v telefonu a volitelné hodinky Garmin. Následují tabulka **GlucoBite a oficiální aplikace senzoru** (`#vs-oficialni`), **Z čeho se projekt skládá** (`#z-ceho`) s odkazy na dva veřejné repozitáře, komponenta JidloDavka, Co umí, cena a důvěra. Seznam nezjišťuje síťové zdraví jednotlivých částí.

U Dexcomu a FreeStyle Libre posílá oficiální aplikace hodnoty do cloudu výrobce (Dexcom Share, LibreLinkUp); server je odtud čte nepřetržitě a telefon je u obou čte i sám. Syai cloud nepoužívá: aplikace Syai zapisuje hodnoty do Health Connect v telefonu, GlucoBite si odtud bere jen ty od Syai a server je dostane od telefonu. Hodinky Garmin berou data ze serveru přes Garmin Connect v telefonu. Toto rozlišení je podstatné při výpadku; nelze ze společného obrázku odvozovat identickou cestu všech senzorů. Podrobné chování, stáří, chyby a konfiguraci popisují [senzorové návody](../uzivatel/senzory.md), nikoli samotná šablona.

Zjednodušený obrázek není kompletní protokol synchronizace, vlastnictví účtů, šifrování nebo oprávnění. Ani věta o vlastním serveru neznamená absenci všech vnějších zpracovatelů; výrobní cloud a volitelné AI mají samostatné datové cesty. Příručka je vysvětluje po konkrétní integraci.

Vložená komponenta JidloDavka (sekce `#od-jidla`) ukazuje tři redakční kroky: určení sacharidů (z katalogu, z databáze potravin, ručně nebo odhadem AI), návrh dávky a uložení souvislostí. Rozlišuje roli AI, aplikace a člověka. Sama nic nepočítá ani neukládá. Výčet ICR, ISF, IOB, cíle a historie je text, nikoli implementace vzorce. Pro skutečnou posloupnost potvrzení a zápisů použijte [Jídlo s AI](../uzivatel/jidlo-s-ai.md), [kontrolu odhadu](../uzivatel/kontrola-odhadu-ai.md) a [jídlo a návrh](../uzivatel/jidlo-a-navrh.md).

## Časté otázky: jedna sada a dva výběry

`data/otazky.ts` exportuje na revizi `8d61f7d` pět otázek (nahradí aplikaci senzoru, proč si aplikaci sestavit sami, kde poběží server, cizí přístup k serveru, kdo GlucoBite vyvíjí) s odpovědí a odkazem; první má zvýrazněnou větu v poli `dulezite`. Žádná nemá `uvod=true`. Komponenta Otazky má props `uvod=false`; bez příznaku vrátí celé pole, s ním by vybrala označené otázky. Vkládá ji jen Kde hledat pomoc (`/pomoc#otazky`); úvod otázky nemá. Kontaktní adresu v odpovědi by komponenta vložila jako odkaz mailto. Nevytvářejí se dvě různě udržované kopie odpovědí.

Každý záznam tvoří nativní details/summary, text odpovědi a podmíněný odkaz. Žádný vlastní formulář nebo klientský skript nic neodesílá. Typ Otazka není běhový validátor: nepočítá počet vět, neověřuje aktuální právní podmínky ani stav odborného schválení. Všechny nynější cesty a doslovné cílové kotvy byly dohledané ve vlastních zdrojích; skutečná HTTP dostupnost se tím nezkoušela.

## Společná Sekce a Karty

Sekce vyžaduje titulek a volitelně přijímá id, nadpisek, úvod a tři vzhledové příznaky. Pravdivé id odvodí nadpisové `id-h`; stejnou hodnotu používá aria-labelledby sekce i id nadpisu. Bez ID zůstává vazba undefined. Bílá, tmavá a střed jsou nezávislé příznaky; první dva nejsou technicky vzájemně vyloučené. Jejich výsledný vzhled rozhoduje CSS a nebyl v této sadě vykreslený.

Karty mapují povinné pole. Pravdivá cesta vytvoří odkaz, nepravdivá obyčejný blok; oba mají stejný titulek, text a volitelnou ikonu/štítek. Odkaz nemá vlastní validátor a neoznačuje úspěšné připojení. Texty se vkládají textovými výrazy, nikoli set:html. Karty na revizi `8d61f7d` vkládají úvod a Stávající uživatel (`/pouzivam`).

## Ověření

Změněné stránky, datové jednotky a odkazy mají zdrojový přezkum 0.35.0 a 69 úzce vymezených navigačních, odkazových a stylových případů. Předchozí výsledky nezměněných helperů zůstávají navázané na svůj zdroj a nepřičítají se podruhé. Skutečný Astro build, DOM/CSS engine, rozbalování, telefon, instalace, zkouška alarmů nebo nasazení neproběhly. Návrhová věta není potvrzení licence, ceníku nebo klinického převzetí. [Důkazy a meze přezkumu 0.35.0](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023). Stav na revizi `8d61f7d` popisuje dávka U-27a jen čtením zdroje.
