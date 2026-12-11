# Bezpečí, soukromí, kontakt a technické stránky webu 2

[Technická příručka](README.md) · [Čtenářský postup](../uzivatel/web2-kontakt-a-stavy.md) · [Reference](../reference/web/web2-komunikace.md) · [Worker a odběr](web2-worker.md) · [Navigace](web2-navigace.md) · [Průvodní stránky](web2-pruvodni.md)

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026), popsaný čtením zdroje (dávka U-27a). Web se nesestavoval a nasazení se neověřovalo.

Tyto vlastní stránky jsou textová komunikace informačního webu. Co to je (s kapitolou o důvěře), Pomoc a Pro lékaře mají v mapě stav `navrh`. Soukromí, potvrzení a odhlášení jsou označené `hotovo`; 404 má vlastní lokální objekt s tímto stavem. Hodnota hotovo je součást sestavovacích metadat, nikoli doklad právního schválení, klinické kontroly nebo skutečně dokončené operace u poskytovatele.

## Co patří které stránce

| Stránka | Odpovědnost šablony | Co tím nevykoná |
|---|---|---|
| Co to je: Na co se můžete spolehnout a co zůstává na vás (`#verit`) | Pevné body o tom, co GlucoBite je a není a co zajistíte vy, a výpadky serveru a internetu (`#alarmy`, `#vypadek`) | Kontrolu alarmů, souhlasu či všech datových přenosů |
| Pomoc | Typy pomoci, hlášení běžných a bezpečnostních chyb, kontakt | Založení issue, odeslání e-mailu či udělení přístupu |
| Pro lékaře | Krátký přehled účelu, omezení a odkazy k reportu | Výpočet, doporučení dávky nebo autorizaci reportu |
| Soukromí | Text webových zásad a podmíněný odstavec analytiky | Změnu souhlasu, výmaz adresy nebo právní schválení |
| Potvrzeno | Pevný text po očekávaném přesměrování služby odběru | Ověření tokenu nebo potvrzení adresy u poskytovatele |
| Odhlášeno | Pevný text po očekávaném odhlášení | Změnu seznamu adres nebo kontrolu výsledku u poskytovatele |
| 404 | Text nenalezené stránky a návrat na úvod | Volbu HTTP statusu nebo úplné pravidlo fallbacku hostingu |

## Bezpečnostní a datová komunikace

Samostatná stránka Je to pro mě (od 18. 11. 2026 s adresou `/je-to-pro-vas`) je od 19. 11. 2026 zrušená. Její kapitola Můžu tomu věřit přešla do sekce `#verit` na `/co-to-je`; kotva `#odpovednost` je zachovaný span. Sekce má dva sloupce. **GlucoBite je a není**: není náhradou lékaře, neřídí senzor ani pumpu a nedávkuje automaticky, je experimentální aplikace ve vývoji bez klinického ověření, upozornění jsou navíc k alarmům výrobce, Libre a Dexcom se čtou přes neoficiální rozhraní výrobců a Google od roku 2027 zavádí ověřování vývojářů. **Vy zajistíte**: alarmy výrobce zapnuté, běžící server, aktualizace a zálohy a nastavení výpočtu podle domluvy s lékařem. Následuje blok `#alarmy` se spanem `#vypadek` o výpadku serveru nebo internetu; dřívější span `#sdileni-dat` už neexistuje. Text výpadku není měřením skutečného cyklu nebo notifikace; jejich podmínky vysvětlují [upozornění](../uzivatel/upozorneni.md) a [senzory](../uzivatel/senzory.md).

Komponenty CoNeni a SCimFunguje jsou ze zdroje odebrané. VaseData ve zdroji zůstává, ale žádná stránka ji nevkládá; její současný text popisuje [reference](../reference/web/web2-komunikace.md). Žádný z těchto bloků nemá vlastní souhlasový formulář nebo přenos dat.

Redakční věty webu o datech, například na úvodu „Není to společná služba: každý má svůj server a svá data“, nejsou úplný datový kontrakt mobilu a serveru. Konfigurovaná synchronizace, výrobní cloud, volitelné AI, diagnostika a reporty mají konkrétní cesty a příjemce. Tato mez sama není důkaz skryté telemetrie autorovi nebo úniku. Pro skutečné chování platí [přístup a ochrana dat](bezpecnost.md), [souhlasy v telefonu](souhlasy-mobil.md) a jednotlivé integrace. [Historický přezkum textu 0.37](web2-obsah037.md) odděluje tehdejší přesun věty do VaseData od změny přenosového kódu.

## Kontakt a role čtenáře

Kde hledat pomoc (`/pomoc`) vkládá body pomoci, zúžené FAQ a sekce chyby a pravidla. Pomoct je na O projektu. U běžné chyby odkazuje na Nahlásit problém v aplikaci, Nahlásit chybu v návodu a Issues na GitHubu a také na známé problémy. Bezpečnostní chybu (zranitelnost) žádá poslat soukromě přes GitHub, záložka Security → Report a vulnerability, a záložně e-mailem. `GITHUB_URL` je na HEAD webu `8d61f7d` adresa veřejného repozitáře `glucobite/glucobite`.

Pomoct je pevná sekce s kartou darování dat, třemi dalšími příklady spolupráce a mailto s předmětem; kód je podle ní veřejný na GitHubu. Prouzek je společná pevná poznámka s plným a krátkým zněním. Vlastní layout jej vkládá nad přilepenou hlavičku a pro Lista uvnitř vypíná druhou instanci; jiné hlavičkové kontexty mohou použít výchozí vkládání v Lista. Otevření odkazu neposílá zprávu a nezakládá oprávnění ke zdravotním datům.

Pro lékaře shrnuje účel a limity a odkazuje na výpočtovou část a kontakt. Nečte žádný reportový token nebo pacientský záznam. Skutečný report, jeho přístup a odvolání vysvětluje [sdílení reportu](../uzivatel/report-a-sdileni.md); jeho metodika patří do příslušných matematických karet. Převzetí krátkého redakčního úvodu není odborné převzetí celého systému.

## Soukromí webu a odstavec analytiky

Stránka Soukromí má pevný údaj `2026-10-v1`. Rozsah textu je informační web a odběr novinek: e-mail, souhlasové záznamy a doručení/otevření/kliknutí. Není to úplná zásada zpracování dat libovolné vlastní instalace aplikace. Popis práv a poskytovatelů se zde eviduje jako text zdroje; neprováděla se jeho právní validace ani kontrola skutečných účtů těchto služeb.

Odstavec o Cloudflare Web Analytics se v JSX vloží jen při pravdivých PRODUKCE a ANALYTIKA_TOKEN. Nynější vlastní token je prázdný. Podmínka není zapnutí měření, souhlas nebo důkaz jeho uskutečnění; vlastní vložení analytického prvku řeší jiné společné šablony. Stav hotovo v mapě sám nedokládá posouzení návrhu zmíněné v komentáři.

## Pevné následné stránky a 404

Potvrzeno a Odhlášeno mají explicitní neindexovat a používají TextovaStranka. Vlastní zdroj nečte query, nevaliduje token a nevolá API poskytovatele. Při přímé návštěvě se ukáže stejný text. Skutečný stav musí vzniknout před očekávaným přesměrováním u externí služby. Zobrazení stránky proto není samostatným důkazem potvrzení nebo zrušení odběru. Přihlášení řeší [Worker a odběr](web2-worker.md), nikoli tyto šablony.

404 má lokální objekt stranka, jednoduchý text a neindexovat. Šablona sama neurčuje HTTP status ani to, zda ji hosting vrátí pro každou neznámou cestu. Takové chování je nutné doložit pro konkrétní sestavení a hosting. TextovaStranka jen vloží hlavní nadpis a výchozí slot; neposkytuje ověření obchodního nebo bezpečnostního stavu.

## Rozsah přezkumu

Nezměněné komunikační šablony mají zachované zdrojové důkazy. Je to pro mě a Otázky a kontakt dostaly v přezkumu 0.35.0 samostatné logické karty; karta Je to pro mě je dnes vyřazená jednotka a Otázky a kontakt jsou stránka Kde hledat pomoc (`/pomoc`). Tato změna prošla zdrojovým a úzce izolovaným ověřením; nejde o render, HTTP kontrolu, poskytovatelovu operaci, právní nebo klinickou validaci. [Evidence přezkumu 0.35.0](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023). Stav na revizi `8d61f7d` popisuje dávka U-27a jen čtením zdroje.
