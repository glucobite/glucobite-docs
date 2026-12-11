# Souhlasy na serveru: text, verze, rozhodnutí a lhůta

[Technická příručka](README.md) · [Matice zpracování](souhlasy.md) · [Uživatelský postup](../uzivatel/souhlasy.md) · [API](../api/souhlasy.md) · [Deník odvolání](denik-odvolani.md)

Server uchovává aktuální rozhodnutí pro každý účel. Dostupnost textu, uložený stav, potřeba nového potvrzení a skutečné pozastavení jsou samostatné hodnoty. Zobrazené `granted` může mít čekající nové znění; `needs_reconsent=true` ještě samo nepřepisuje souhlas na `revoked`. Konkrétní rozhraní a úlohy používají své [brány zpracování](souhlasy.md).

## Šest současných účelů

Kanonický výčet tvoří `care_analytics`, `model_training`, `labs_docs_processing`, `third_party_integrations`, `crash_reports`, `analytics_diagnostics` a `data_donation`. Přehled účtu je vrací v tomto pořadí. Neexistující uživatelský řádek se zobrazí jako `revoked`, ale s prázdnými časy; nejde o historický důkaz skutečně provedeného odvolání.

`report_sharing` v aktuálním enum není. Běžný POST s ním neprojde validací a přímé grant/revoke služby odmítne neznámý účel. Starší komentář, že odvolání této hodnoty není blokované, proto nepopisuje současnou volatelnou cestu. Vydání reportového odkazu má vlastní jednorázové potvrzení a jeho zneplatnění vlastní operaci.

## Tři různé zdroje verze

| Hodnota | Zdroj | Použití |
|---|---|---|
| Verze vydaného textu | Položka nebo globální `version` v consent_texts.json. | Veřejný GET textů a podklady klienta. |
| Aktivní verze | Řádky ConsentVersion v DB, včetně jazyka a otisku. | Serverová kontrola grant a zjištění změněného znění. |
| Udělená verze | UserConsent.consent_version. | Historie aktuálně uloženého rozhodnutí daného účtu. |

Přečtený zdrojový katalog má globální verzi **5**, pouze jazyk `cs` a všech sedm účelů bez vlastního přepsání verze. Skutečná aktivní data ConsentVersion nasazené instance tím nejsou zjištěna; soukromá DB se nečetla. Číslo backendu nebo APK rovněž není verzí textu souhlasu.

`verze_ucelu` vezme kladnou vlastní celočíselnou verzi mimo boolean, jinak globální. Na globální verzi spadne i při neplatné vlastní hodnotě nebo chybějící položce. Samotné číslo verze proto není potvrzením dostupného textu; tu posuzuje jiná funkce.

## Kdy text lze nabídnout

Katalog se čte ze souboru v kořeni backendu. Nečitelný, neplatně kódovaný nebo syntakticky chybný soubor dává odlišný stav od chybějící položky. Pro použitelnou položku musí být přítomen neprázdný textový nadpis, neprázdné tělo, žádný rozpoznaný zástupný úlomek a alespoň **120 znaků ořezaného těla**.

Kontrola hledá jednoduché podřetězce jako `TODO`, `xxx`, `placeholder` či `<<`, bez ohledu na velikost písmen. Diakritiku obecně neodstraňuje. Tyto heuristiky kontrolují tvar a známé výplně; nehodnotí správnost obsahu. Dostatečně dlouhý řetězec bez těchto úlomků tedy není automaticky schválený text.

Fallback jazyka je na úrovni slovníku: neexistující nebo neslovníkový jazyk se nahradí češtinou. Pokud jazykový slovník existuje, ale konkrétní účel chybí, jednotlivý účel se automaticky z češtiny nedoplní. Prázdný jazykový slovník je také existující jazyk. Požadované `locale` a uložené `shown_locale` proto mají různé významy; historické null u druhého údaje není důkaz češtiny.

Veřejný router skládá otisk jako SHA-256 UTF-8 řetězce `(title + "\n\n" + body).strip()`. Ořízne okraje celku, nikoli oba díly zvlášť. Vrací `draft=false` podle současného rozhodnutí produktu. Tento příznak neprokazuje nezávislé právní převzetí. Ověřování položek a verzí soubor načítá opakovaně; textová odpověď není vytvořena z jednoho uzamčeného katalogového snímku.

Kořenový slovník neznamená, že je validní celý vnořený tvar. Například syntetické `locales: []` prošlo základním načtením, ale veřejný handler skončil chybou při práci s jazykovým slovníkem. Aktuální přečtený katalog takový tvar nemá; jde o doloženou hranici chybového zpracování.

## Udělení a kontrola integrity

1. Ověřit, že purpose patří mezi sedm současných účelů.
2. Určit náhradní jazyk a pozitivně ověřit, že text daného účelu existuje. Bez něj se zápis odmítne ještě před ověřováním DB verze.
3. Vybrat aktivní DB verzi: nejvyšší pro přesně požadovaný jazyk, jinak nejvyšší českou, jinak nejvyšší dostupnou.
4. Pokud aktivní řádek existuje, porovnat explicitně poslanou verzi. Hash se porovnává pouze tehdy, jsou-li klientský i DB hash nenulové. Uloženým číslem se stane serverová verze.
5. Vytvořit nebo změnit vlastní řádek, zapsat audit, u tréninku označit potlačení jako nahrazené a commitnout.
6. U tréninku po commitu zapsat deník a potom řádek znovu načíst pro odpověď.

Chybějící klientský hash není ověřená shoda. Pokud aktivní DB verze vůbec není, kompatibilní větev přijme klientovo číslo a neověří hash proti DB. Pydantic povoluje hash délky nejvýše 64, nevyžaduje přesně 64 hex znaků. Úspěšná odpověď proto musí být interpretována podle toho, kterou ověřovací větev server skutečně mohl použít.

Opakované udělení aktualizuje čas, zdroj a audit; nemá idempotency klíč. Samotný grant neobnovuje odpojené integrace. Pokud po commitu selže refresh nebo příprava odpovědi, klient může obdržet chybu i po uložené změně.

## Odvolání a pořadí účinků

Odvolání nevyžaduje znovu dostupný katalogový text. U integrací však bez potvrzení nejprve zjistí aktivní počty. Kladné i záporné (neověřené) počty vyžadují potvrzení dopadu; samé nuly tuto větev nevyvolají. Potvrzený požadavek už tuto vstupní otázku neprovádí znovu jako podmínku, ale vykoná vlastní odpojování.

Následuje změna souhlasu na revoked a audit. Původní granted_at, číslo verze a jazyky se nemažou. Trénink vyvolá potlačení a výmaz evidovaných kopií; diagnostika svůj purge; integrace odpojení podle vlastního seznamu. Poté je commit.

U automatické diagnostiky se ještě provede `after_revoke_committed`, až potom deník odvolání a refresh. Skutečný helper zachytává běžné chyby odpojování i následného commitu a vrací 0; tyto chyby samy cestu k deníku nepřeruší. Audit předchozí fáze úklidu však zachycen není a může se šířit před prvním commitem. Podrobný [výmaz diagnostiky](diagnostika-vymaz.md) rozlišuje obě hranice. Návrat `False` zapisovače deníku tato služba nepovažuje za důvod neúspěchu již uloženého souhlasu. Rozdíly souborového a DB výmazu rozebírá [deník a tréninkové kopie](denik-odvolani.md).

## Kdy je potřeba nové znění

Přehled `get_status` porovnává udělenou verzi s nejvyšší aktivní verzí účelu **napříč jazyky**. Samostatné `needs_reconsent` u účelů mimo integrace preferuje jazyk zobrazeného či požadovaného textu. Tyto cesty proto mohou odpovědět rozdílně: syntetický stav s udělenou českou verzí 2, aktivní českou 2 a anglickou 3 dal v přehledu True a v samostatné metodě False. Nejde o zjištění, že stejné nekonzistentní řádky existují v produkci.

U integrací má potřeba nového rozhodnutí ještě druhý důvod: aktivní sběr při chybějícím nebo odvolaném souhlasu. Samostatná metoda zde deleguje přehled. Uživatelský příznak se zapne jen při přesném True a dostupném textu; neznámý stav nebo chyba doplňkové kontroly jej nezapne. Nejistotu musí provoz sledovat vlastním přehledem.

## Lhůta a pozastavení

Přepínač automatického pozastavení a délka lhůty jsou konfigurace. Výchozí popsaná konfigurace má přepínač vypnutý a 10 dnů; testy konkrétní nasazení nečetly. Pozitivní seznam dovoluje pozastavit pouze trénink, laboratorní zpracování a oba druhy hlášení chyb. Základní péče a integrace jsou z této automatické politiky vyloučeny. To nijak neruší důsledky jejich výslovného odvolání.

Počítá se stáří **vytvoření aktivní verze textu**, nikoli čas prvního přečtení člověkem. Naivní datum je vyloženo jako UTC. Dny jsou celé 24hodinové intervaly s dolním zaokrouhlením:

```text
dny = floor((teď_UTC − datum_verze) / 86 400 sekund)
zbývá = max(0, lhůta − dny)
pozastavit = granted a starší/neznámá verze a dny > lhůta
```

| Stáří při lhůtě 10 dnů | Zbývá | Automaticky pozastaveno touto podmínkou |
|---|---|---|
| 9 dnů | 1 | Ne. |
| 10 dnů | 0 | Ne. |
| 10 dnů a 23 hodin | 0 | Ne. |
| 11 dnů | 0 | Ano, pokud platí ostatní podmínky. |
| Datum nové verze o den v budoucnu | 11 | Ne. |

Různé jazykové řádky stejné nejvyšší verze musí mít pro jednoznačný výklad shodné datum. Výpočet zbývajících dnů ponechá první nalezené datum nejvyšší verze, výpočet zastavení naopak poslední neprázdné. Bez pořadí SQL řádků není obecně zaručena shoda. Kontrola se dvěma různými daty potvrdila rozdíl.

Při chybě výpočtu obálky vracejí nezastavený či neaktivní přehled s logovým varováním. `zapnuto=false` tak v odpovědi nemusí samo dokazovat vypnutou konfiguraci; může jít o její nevyhodnocený stav. Žádná z těchto funkcí nepřepisuje souhlas v DB na revoked.

## Vlastnictví, duplicity a souběh

Všechny účtové operace používají ID autentizovaného uživatele. Repository.get vybírá nejvyšší ID pro dvojici účet/účel. Přehled naproti tomu skládá mapu z neřazeného seznamu. Deklarovaný index user_id/purpose není UNIQUE, a proto nelze z konstrukce služby odvodit absolutní záruku jednoho řádku při souběhu. Čas updated_at není rozhodujícím pořadím get.

Grant/revoke nepoužívají revizní token požadavku ani vlastní zámek zaručující ochranu před souběžným rozhodnutím. Chyba sítě nebo pozdějšího kroku neprokazuje neprovedený commit; klient má po nejasném výsledku načíst aktuální stav. Skutečný souběh a transakční izolace nebyly při tvorbě dokumentace otestované.

## Platnost a ověření

Časová osa dokládá zavedení informací o lhůtě 19. září, rozlišení požadovaného a skutečného jazyka 22. září, přepnutí draft=False 23. září a postcommit dočištění diagnostiky 29. září. Pozdější komentáře se nepoužívají jako náhrada skutečného těla funkce.

Úplná reference pokrývá 57 symbolů v šesti modulech: [katalog](../reference/backend/souhlasy-katalog.md), [služba a repository](../reference/backend/souhlasy-sluzba.md), [lhůta](../reference/backend/souhlasy-lhuta.md) a [router](../reference/backend/souhlasy-router.md). Konečný běh má **96/96 kontrol**. První 95/96 obsahoval nevhodný syntetický text pro délkovou hranu; oprava změnila pouze fixture a první výsledek zůstal zachovaný. Databázové dotazy a vedlejší účinky používaly výslovné náhrady, lhůta pevné hodiny. Neproběhl skutečný HTTP/auth průchod, SQL transakce, změna souhlasu osoby, soukromá konfigurace ani odborné převzetí textu.

[Navazující brány a integrace](souhlasove-brany.md) mají úplných 18 dalších karet a 62 kontrol; přehled vysvětluje, kde dochází ke skutečnému odmítnutí a kde pouze k pozorování.

## Příprava katalogu při spuštění

Zdrojový backend 1.41.0 přidává [kontrolu a podmíněné doplnění textů při startu](../provoz/souhlasy-pri-startu.md). Sdílí porovnávač a upsert s provozními skripty. Tato operace mění katalog verzí, sama žádnému účtu neuděluje souhlas. Provozní kapitola rozlišuje chybějící řádky, jiné rozdíly, výsledek po commitu a hranice automatické opravy.

## Rozšíření přezkumu 25. října 2026

K šesti dřívějším účelům přibylo data_donation. Tělo politikových funkcí zůstalo shodné, jejich vstupní mapy však nyní dovolují pozastavit pět účelů a přehled uvádí sedm položek. Původních 96 kontrol zůstává v původním časovém a zdrojovém rozsahu; nová deklarace a souvislost s darovací bránou jsou doloženy čtením kódu. Nejde o nový běh souhlasů ani potvrzení soukromé konfigurace nebo právní platnosti textu.
