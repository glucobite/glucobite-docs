# Přehled funkcí a dlaždice připravovaného webu2

[Technická příručka](README.md) · [Čtení přehledu](../uzivatel/web2-prehled-funkci.md) · [Reference](../reference/web/web2-funkce.md) · [Navigace](web2-navigace.md) · [Obsah a hledání](web2-starlight.md) · [Sestavení](web2-sestaveni.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a). Web se nesestavoval a nasazení se neověřovalo.

Část **Co umí** na `/co-to-je` je krátký přehled osmi oblastí: každá karta má ikonu, titulek a jednu ukázkovou větu z místního objektu `UKAZKA` stránky. Karty se nerozbalují a dlaždice, meze ani vysvětlení AI pod nimi nejsou. Pod kartami vede tlačítko **Všechny funkce →** na samostatnou stránku `/co-umi` s úplným seznamem funkcí v jedenácti oblastech (komponenta `StromFunkci`, data `data/vsechny-funkce.mjs`). Zařízení, tedy telefon, senzory, pera, hodinky, server a počítač na sestavení, popisuje jen `/podporovana-zarizeni`. Samostatná stránka Je to pro mě (od 18. 11. 2026 s adresou `/je-to-pro-vas`) je od 19. 11. 2026 zrušená; cena a čas přešly do `/co-to-je#cesta`, důvěra a výpadky do `/co-to-je#verit` a krátké rozhodnutí do části **Je to pro vás? Ve 30 vteřinách** na úvodu. Metadata mají navrh; šablona nepropojuje zařízení, nepřihlašuje účet a není převzetím každého produktového tvrzení pro všechna vydání.

## Odkud přichází obsah

`data/funkce.ts` obsahuje třináct malých dlaždic a mapu `INFO_ODKAZ` s jediným klíčem `dlg-ai` → `/co-to-je#vic-ai`. Karty zařízení `skupinyZarizeni` jsou z ní od 19. 11. 2026 odebrané. `data/skupiny-funkci.ts` přidává tři velké dlaždice a helperem `vyber` z celých šestnácti sestaví osm oblastí `SKUPINY` (titulek, dlaždice, případné `info`, `snimek` a meze `nedela`). Co to je použije najdi pro metadata a ze SKUPINY jen `id` a `titulek` karet; text karty bere z vlastního `UKAZKA`. Dlaždice, meze, `info` ani `snimek` se nikde nevykreslují.

```mermaid
flowchart TD
    M[Malé a velké statické dlaždice] --> G[Výběr a osm SKUPINY]
    G --> P[Pojistka úplnosti a jedinečnosti]
    P --> C[Co to je: osm karet s ukázkou]
    C --> U[Tlačítko Všechny funkce]
    V[Data vsechny-funkce] --> S[Co umí: úplný strom funkcí]
    U --> S
    Z[Skupiny zařízení] --> PZ[Podporovaná zařízení: rozbalení u skupin]
```

| Kotva oblasti | Dlaždic | Pole `info` a dnešní místo vysvětlení | Navazující skutečný postup |
|---|---:|---|---|
| `glykemie` | 1 | `senzory`; `/podporovana-zarizeni#vic-senzory` | [Senzory](../uzivatel/senzory.md) |
| `inzulin` | 1 | `inzulin`; `/podporovana-zarizeni#vic-inzulin` | [Inzulin a pera](../uzivatel/inzulin-a-pera.md) |
| `jidlo` | 3 | `ai`; komponentu InfoAi žádná stránka nevkládá | [Jídlo a návrh](../uzivatel/jidlo-a-navrh.md), [Jídlo s AI](../uzivatel/jidlo-s-ai.md) |
| `navrh-davky` | 1 | Bez pole `info` | [Návrh k jídlu](../uzivatel/jidlo-a-navrh.md) |
| `upozorneni` | 2 | Bez pole `info` | [Upozornění](../uzivatel/upozorneni.md) |
| `hodinky` | 2 | `nositelne`; `/podporovana-zarizeni#vic-nositelne` | [Oura](../uzivatel/oura.md), [Health Connect](../uzivatel/health-connect.md) |
| `statistiky` | 3 | Bez pole `info` | [Statistiky](../uzivatel/statistiky.md), [report](../uzivatel/report-a-sdileni.md) |
| `denik` | 3 | Bez pole `info` | [Deník](../uzivatel/denik.md), [obnova nastavení](../uzivatel/obnova-nastaveni.md) |

## Výběr a pojistka proti ztracené dlaždici

Helper hledá přesný `nadpis`, včetně velikosti písmen a diakritiky. Vrací původní objekt, takže texty se při výběru nekopírují. Neznámý název vyhodí Error hned při načtení modulu; nevznikne prázdná karta. Po sestavení všech skupin porovná počet použitých názvů a jejich Set s počtem všech dlaždic. Současných šestnáct názvů je použito právě jednou.

Přidání nové dlaždice bez zařazení je chyba, nikoli tiché vynechání. Totéž platí pro přejmenování dlaždice bez opravy výběru. Samotný helper opakování názvu dovoluje; úplnost a jedinečnost jsou odpovědností závěrečné pojistky. Tato kontrola se týká redakčních položek, ne správnosti zdravotních výpočtů, podpory konkrétního zařízení nebo platnosti externích podmínek.

## Velké a malé karty

Komponentu Dlazdice na revizi `8d61f7d` žádná stránka nevkládá; popis platí pro její zdroj. Filtruje podle běžné pravdivosti `barva`. Pravdivá barva patří do velké skupiny, nepravdivá do malé; nejde o validátor názvu CSS barvy. Šablona vykreslí nejprve všechny velké a potom všechny malé karty. Pořadí se zachovává uvnitř každé skupiny, nikoli nutně mezi nimi. Pole `dlazdice` je povinné a chybějící vstup nemá výchozí prázdné pole.

Velká karta ukáže ikonu, případný štítek, nadpis a text. Pouze u velké karty s `html` používá `set:html`. Současným zdrojem jsou vlastní statické texty; v této větvi není sanitizer. Nelze z toho odvozovat bezpečné zobrazení libovolného nedůvěryhodného uživatelského vstupu. Malá karta má textový výraz a může přidat odkaz podle `INFO_ODKAZ`; její `html` se neuplatní. Pro neznámý klíč odkazu není vlastní fallback.

## Kotvy a rozbalení

SKUPINY se mapují do článků s ID oblasti (`#glykemie`, `#inzulin` …), titulkem a krátkou ukázkou z UKAZKA. Vnitřní details s volbami Zobrazit víc a Skrýt, placeholder snímku, meze ani vnořené InfoAi stránka nemá. Rozbalování oblastí z návrhu 0.35.0 je historie, kterou dokládá [přezkum 0.35.0](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

INFO_ODKAZ má jediný klíč `dlg-ai`. Jeho cíl `/co-to-je#vic-ai` na revizi `8d61f7d` neexistuje: rozbalení `details#vic-ai` s komponentou InfoAi měla stránka Co to je na revizi `10d4cd9a9`, samotná InfoAi nese kotvu `#info-ai` a žádná stránka ji nevkládá. Odkaz používá jen nevložená komponenta Dlazdice. Pět dřívějších klíčů (senzory, inzulin, nositelné, server, iPhone) mířilo na kapitoly zrušené stránky Je to pro mě a jsou odebrané. Mapa sama existenci cílového ID nekontroluje. Nejde o původní modální okna nebo klientské listenery.

Rozbalení zařízení jsou nativní details na `/podporovana-zarizeni`: u telefonu `#jine-znacky` (výchozí otevřené) a `#iphone`, u senzorů `#vic-senzory`, u per `#vic-inzulin` a u hodinek `#vic-nositelne`. Vlastní server vysvětluje rozbalení `#vlastni-server` v kapitole `/co-to-je#cesta`. Odkaz na fragment není implementace automatického otevření každého uzavřeného detailu; prohlížečový průchod nebyl provedený.

## Texty o zařízeních a AI

InfoSenzory, InfoInzulin, InfoNositelne a InfoIphone na `/podporovana-zarizeni` a InfoServer na `/co-to-je` jsou pevné vysvětlující šablony; InfoAi zůstává ve zdroji, ale žádná stránka ji nevkládá. Rozlišují rozsah zařízení, ruční zápis, volitelné integrace a lidskou kontrolu odhadu. Nezjišťují skutečně propojené zařízení, oprávnění, stáří dat nebo dostupné předplatné. Odkazy `mailto` pouze připravují práci poštovního klientu a nic samy neodesílají.

Produktové věty a komentáře tohoto připravovaného webu se nesmějí stát náhradou výkladu skutečné aplikace. Zejména úplný návrat všech dat na nový telefon, aktuální obchodní podmínky AI a konkrétní verze integrace vyžadují vlastní doklad. Pro aktuální práci slouží [asistent katalogu](../uzivatel/asistent-katalogu.md), [Jídlo s AI](../uzivatel/jidlo-s-ai.md), [kontrola odhadu](../uzivatel/kontrola-odhadu-ai.md) a příslušné senzorové/provozní kapitoly. Převzetí webové šablony není další klinické nebo obchodní ověření těchto vět.

## Záhlaví a připravované snímky

UvodStranky vytváří společný hlavní nadpis a volitelný nadpisek; úvodní odstavec vloží jen při přítomném výchozím slotu. Nemění metadata nebo schválení obsahu. SyntetickySnimek je pouze figure s ikonou a textem, bez obrázku; na revizi `8d61f7d` jej žádná stránka nevkládá. Datové pole `snimek` skupin se nepoužívá. To není důkaz existence osmi aktuálních snímků aplikace.

## Ověření a meze

Původní datové helpery mají zachovanou samostatnou referenci a důkazy ke svým bajtům. Změnu 0.35.0 posuzuje zdrojový přezkum a 69 vymezených navigačních, odkazových a stylových případů. JSX callbacky nejsou vydávané za plný render. Žádný Astro build, skutečné kliknutí, CSS engine, telefon, senzor, AI, poštovní klient či nasazení neproběhly. [Důkazy přezkumu 0.35.0](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023). Stav na revizi `8d61f7d` popisuje dávka U-27a jen čtením zdroje.

[Požadavky, vysvětlení a otázky](web2-pruvodni.md) navazují konkrétními čtenářskými otázkami.
