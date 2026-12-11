# Darování dat: mapa funkcí a souvislostí

[Hlavní rozcestník](../README.md) · [Uživatelská příručka](../uzivatel/README.md) · [Technická příručka](README.md) · [Provoz](../provoz/README.md) · [Platnost vydání](../zmeny/vydani.md)

Darování vytváří samostatné výzkumné kopie vybraných vlastních dat. Nenahrazuje osobní export účtu a není automaticky zapnuté jen proto, že zdrojový kód tuto funkci obsahuje. Tato mapa propojuje postup člověka s jednotlivými službami a vysvětluje, proč příprava, odeslání, přijetí, import a odvolání znamenají různé výsledky.

## Odkud začít

| Čtenář a cíl | Odpovídající kapitoly |
|---|---|
| Dárce vybírá rozsah, souhlas a další postup | [Úplný průvodce](../uzivatel/darovani-dat.md), [stav, balíčky a dokumenty](../uzivatel/darovani-stav-a-dokumenty.md). |
| Dárce potřebuje porozumět rozhodnutí v průvodci | [Kontakt a cyklus](../uzivatel/darovani-pruvodce.md), jednotlivé volitelné účely a jejich odlišné brány. |
| Správce backendu připravuje a odesílá balíčky | [Exporter](../provoz/darovani-dat-exporter.md), [přenos schránkou](darovani-schrankou.md), [serverový kontrakt](darovani-dat-api-schranky.md). |
| Správce samostatné schránky provozuje příjem | [Provoz schránky](../provoz/prijimaci-schranka.md), [její API](../api/prijimaci-schranka.md), [technický příjem](darovani-prijimaci-schranka.md). |
| Oprávněný výzkumný příjemce vyzvedává a importuje | Vyzvednutí ze schránky a import ve vlastních výzkumných nástrojích, které tato dokumentace nepopisuje; stažení, dešifrování a import jsou různé kroky. |
| Čtenář porovnává odvolání a výmaz účtu | [Vlastní data](vlastni-data.md), [API účtu](../api/vlastni-data.md). |

## Jak části navazují

Telefon načte stav a dokumenty, nabídne souhlasy a uloží vybrané nastavení. Backend podle svých bran vytvoří zašifrovaný balíček a místní evidenci. Teprve samostatný odesílací krok pracuje s přijímací schránkou. Označení místního balíčku jako odeslaného není nové živé ověření jeho obsahu u příjemce; odlišná nabídka stažení může mít omezení konkrétního endpointu.

Schránka ukládá šifrované objekty a má vlastní autentizaci, limity a správní operace. Strukturální přijetí hlavičky samo neověří dešifrovaný obsah. Vyzvedávací CLI pak přenáší objekt do výzkumného prostředí; volba odstranění ze schránky může předcházet pozdějšímu ZIP/schema/DB importu. Proto se úspěch každé fáze posuzuje podle jejího vlastního dokladu.

Odvolání má samostatné místní i přenosové kroky a nevyjadřuje jedinou atomickou transakci všech kopií. Výmaz účtu uklízí jeho registrovaná data a místní soubory, ale jeho úspěch sám nedokládá odstranění všech dříve předaných výzkumných kopií. Přesné výjimky popisují odkazované kapitoly; zdrojově nalezené možnosti selhání se nevydávají za pozorované incidenty.

## Rozsah a význam dat

[Příprava balíčků](darovani-dat-balicky.md) vysvětluje výběr kategorií, časová okna a kurzory. [Formát](darovani-dat-format.md) popisuje manifest, šifrovanou obálku a kompatibilitu. [Údaje o dárci a účely](darovani-udaje-o-darci.md) oddělují trvale zachycené štítky, nově odvozené údaje a volitelné části. Profilový údaj uložený pro běžné použití aplikace se automaticky nerovná souhlasu s jeho výzkumným předáním.

Mobilní [řízení](darovani-dat-mobil-core.md) a [obrazovky s dokumenty](darovani-dat-obrazovky-a-dokumenty.md) mají vlastní chyby, načítání a souběh. Aplikace od RUN10 (13. 11. 2026) dokumenty k darování neoznačuje jako návrh. Backendy do 1.56.6 včetně je vedly ve stavu `draft`, backend 1.56.7 (`7507213ed`), backend 1.56.9, 1.56.10 i nasazený backend 1.56.11 (8. 12. 2026) ve stavu `approved`; podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Texty ani jejich verze se tím nezměnily a aplikace stav nezobrazuje. Samotná dostupnost dokumentu v aplikaci schválení nedokládá; doklad je záznam projektu. Přenos a import neprokazují klinickou vhodnost dat nebo algoritmů.

## Podrobné nově připojené kapitoly

Následující odkazy slouží jako mapa nových rozšíření. Individuální reference obsahují vlastní funkce, datová pole a skutečné návaznosti. Pracovní zdrojové otisky, konkrétní opravy z nezávislé kontroly a neprovedené scénáře mají oddělenou evidenci; tato mapa z nich nevytváří další běhový výsledek.

### Uživatelské postupy

- [Stav darování, balíčky a dokumenty](../uzivatel/darovani-stav-a-dokumenty.md).
- [Zapnutí darování: celý průvodce](../uzivatel/darovani-pruvodce.md).

### Technické souvislosti

- [Darování dat: 55 neprovedených příkladů mobilního core kontraktu](darovani-dat-mobil-core-priklady.md).
- [Darování dat v mobilu: modely, HTTP klient a řízení akcí](darovani-dat-mobil-core.md).
- [Darování dat: serverové rozhraní schránky a dobrovolného kontaktu](darovani-dat-api-schranky.md).
- [Odeslání darovaného balíčku, odvolání a dokumenty](darovani-schrankou.md).
- [Údaje o dárci, věková pásma a samostatný souhlas s cyklem](darovani-udaje-o-darci.md).
- [Stavové obrazovky darování a dokumentový prohlížeč](darovani-dat-obrazovky-a-dokumenty.md).
- [Stav darování a dokumenty: 40 neprovedených příkladů](darovani-dat-obrazovky-priklady.md).
- [Přijímací schránka darovaných dat](darovani-prijimaci-schranka.md).
- [Průvodce darováním, kontakt a samostatný souhlas cyklu](darovani-pruvodce-kontakt-cyklus.md).

### Příjem a provoz

- [Připravit a spravovat přijímací schránku](../provoz/prijimaci-schranka.md).

### API

- [API přijímací schránky](../api/prijimaci-schranka.md).

### Reference implementace

- [Darování dat: aditivní migrace 0106](../reference/backend/darovani-dat-migrace0106.md).
- [Darování dat: pole schránky, kontaktu, domácnosti a pásem](../reference/backend/darovani-dat-schranka-pole.md).
- [Odeslání do schránky a dokumentové podklady: úplná reference](../reference/backend/darovani-schranka-a-dokumenty.md).
- [Údaje o dárci a účely souhlasu: úplná reference](../reference/backend/darovani-udaje-a-ucely.md).
- [Dokumenty k darování a jednoduchý renderer](../reference/mobile/darovani-dat-dokumenty.md).
- [Přijímací Worker: individuální reference](../reference/schranka/worker.md).
- [Přijímací schránka: testy a falešné R2](../reference/schranka/testy-a-falesne-r2.md).
- [Kontakt a samostatný cyklický souhlas: úplná reference](../reference/mobile/darovani-kontakt-a-cyklus.md).

## Stav kontroly

Podklad této mapy tvoří samostatně přezkoumané a nezávisle zkontrolované části současného zdroje. Datované doklady z 25. října 2026 uvádějí nasazený backend 1.47.0 a dohled 1.17.5, sestavené APK 1.36.0+50 a hlášení jeho instalace u majitele; pozdější vydání eviduje [matice vydání](../zmeny/vydani.md). Nasazení samo neuzavírá aktivaci schránky; při daném nasazení je hlášené darování vypnuté a adresa nenastavená. Otevřené podmínky logování adresy a retence odvolání popisuje [provozní příručka](../provoz/darovani-dat-exporter.md). Ručně odvozené scénáře nejsou spuštěné testy; připravený mediální scénář není pořízený snímek. Celá dokumentace V1 má další otevřené oblasti.
