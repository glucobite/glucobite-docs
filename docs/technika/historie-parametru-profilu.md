# Historie parametrů profilu a jejich platnost v čase

[Profil a měření](../uzivatel/profil-a-mereni.md) · [Úplná reference](../reference/backend/historie-parametru-profilu.md) · [Platnost vydání](../zmeny/vydani.md)

Historie ukládá pozorované změny nastavení tak, aby bylo možné rozlišit, jaké hodnoty byly v různých obdobích známé. Slouží také jako podklad darování dat. Obsahuje původ a meze znalosti; chybějící staré nastavení se zpětně nedopočítává z nového ICR, ISF ani z dávek.

Jde o implementaci backendu K9 od migrace **0104**, navazující na 0103. Backend **1.47.0** doplnil filtr historie nastavení K-F9-2, který současný zdroj **1.52.0** dál obsahuje; datovaný projektový záznam uvádí nasazení verze 1.47.0 se schématem **0106** dne 25. října 2026 v **15:44**. Přesnou platnost a meze provozního dokladu určuje [společná matice vydání](../zmeny/vydani.md). Tento přezkum neprovedl živý dotaz, migraci nebo SQL nad skutečnými daty.

## Co znamenají jednotlivé časy

| Pole | Co skutečně vyjadřuje |
|---|---|
| `changed_at` | Čas vytvoření pozorované události; zachytávač používá jeden UTC čas pro detekci před flush. Počáteční doplnění používá čas migrace. |
| `valid_from` | Počátek přiřazený pravidlem daného zápisu. Při nezjištěné minulosti zůstává NULL. |
| `known_valid_since` | Od kdy je počáteční stav doložený použitou metadatovou evidencí. Není automaticky přesným začátkem jeho skutečné platnosti. |
| `reason` | Vysvětlení mezery, například nezaznamenaná minulost nebo nenačtená stará hodnota. |

Čas změny v historii není časem podání inzulinu. Nové pozorování nastavení rovněž samo nedokládá, že stejná hodnota platila po celé starší období. Databázový typ s časovým pásmem a přiřazení UTC nepředstavují nové měření správnosti hodin serveru.

## Rozsah záznamu

Profilová historie sleduje přesně jedenáct polí: `icr`, `isf_manual`, `target_low`, `target_high`, `target_postmeal`, `post_meal_threshold`, `carbs_max_g`, `eating_window_start`, `eating_window_end`, `timezone` a `data_source_preferences`. ICR, ruční ISF a cíle jsou zaznamenané nastavení, nikoli nově vypočítaný návrh dávky. DIA a peak mají svůj vlastní starší historický zdroj v nastavení IOB.

Pro `UserAppSettings` platí samostatný explicitní seznam **36 povolených top-level klíčů** `SLEDOVANE_KLICE_NASTAVENI`. Nový i změněný objekt zapisuje do historie pouze jména z této sady, nikoli všechny klíče celého JSON objektu. Profilový seznam jedenácti polí zůstává jinou sadou. Vnořená mapa povoleného klíče je stále jednou celou hodnotou; tento filtr nesanitizuje libovolný citlivý obsah hodnot. [Úplný seznam a datové kontrakty](../reference/backend/historie-parametru-allowlist.md). Původní settings blob se tím nemění a již existující historie se nemaže ani nepřepisuje. Pro obsah darovaného balíčku existuje další samostatný výběr.

Kód stále používá `str(k)[:64]`, ale všech 36 současně povolených jmen má nejvýše 32 znaků, takže tato běžná větev nevytváří kolizi kvůli ořezu. Starší zápisy a oddělený počáteční backfill 0104 se novým filtrem zpětně nemění. Porovnání rozlišuje přítomnost klíče od jeho hodnoty, ale samotné sloupce `old_value` a `new_value` s NULL dále neuchovávají samostatný příznak přítomnosti klíče.

<a id="calc-profile-history-capture"></a>
## CALC-PROFILE-HISTORY-CAPTURE: jak vzniká záznam

Při importu modelu se registruje synchronní `before_flush` listener na třídu `Session`. Kontrola `event.contains` se týká konkrétního funkčního objektu; nejde o obecný důkaz pro libovolné opakované přenačtení modulu. Nové řádky přidané v této události se účastní následného flush. Použití synchronní třídy jako cíle pro asynchronní Session odpovídá obecnému kontraktu [událostí SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html#using-events-with-the-asyncio-extension); možnost přidat objekty před flush popisuje [dokumentace persistence](https://docs.sqlalchemy.org/en/20/orm/session_events.html#before-flush). Projekt připíná SQLAlchemy 2.0.28; jde o ověření rozhraní, nikoli o nový běh konkrétní instalace.

1. Zachytávač vybere nové a změněné instance `UserProfile` a `UserAppSettings`. Jiné typy přeskočí. U objektu bez `user_id` rozdílový helper vrátí prázdný seznam.
2. Z `session.info` vezme štítek zdroje a případného aktéra. Profilové API nastavuje `api_profile`, API nastavení `api_app_settings`. Chybějící nebo nerozpoznaný štítek se zapisuje jako `jine`. Bez explicitního aktéra se použije vlastník.
3. Nový profil zapisuje známé neprázdné hodnoty sledovaných polí; při None zkouší podporovaný deklarovaný serverový default. None a prázdná mapa se v této větvi přeskočí. U nového JSON nastavení projde pouze existující klíče ze sady 36 povolených jmen. Bez načteného starého JSON stejně filtruje nové klíče a připojí důvod nenačtené staré hodnoty.
4. U změny čte ORM historii atributů. Použije první novou a dostupnou první starou hodnotu. Pokud stará hodnota nebyla načtená, uvede NULL a důvod `stara_hodnota_nenactena`; starý stav si nevymýšlí.
5. Známé stejné serializované hodnoty profilu vynechá. U nastavení se známou starou hodnotou vezme průnik sjednocení starých a nových klíčů se sadou 36 povolených jmen a porovná také jejich přítomnost. Nejprve sestaví všechny nové historické objekty a potom je přidává do Session.

`json_hodnota` ponechá základní skaláry, převede Decimal na float, datum/čas na ISO text, tuple na list a mapové klíče na řetězce. Ostatní objekty převádí pomocí str. Není to záruka obecné bezeztrátovosti, konečnosti čísel ani ochrana před libovolně hlubokou strukturou.

Listener ukládá zjištěné řádky do stejné transakční práce jako profil. Sám neprovádí commit ani savepoint. Zachytí chybu své detekce, konstrukce nebo přidávání a bezpečně se pokusí zalogovat jen typ výjimky. Pozdější SQL chyby při skutečném flush tím nejsou univerzálně zachycené. Komentář o neblokujícím chování proto není absolutním příslibem úspěchu každého možného databázového zápisu.

Zápisy provedené přímo SQL nebo bez odpovídající ORM detekce změny tento mechanismus obecně nepokrývá. Ani obsah historie se z titulu jejího názvu nepovažuje za úplnou auditní stopu všech možných zásahů.

<a id="calc-profile-history-backfill"></a>
## CALC-PROFILE-HISTORY-BACKFILL: počáteční doplnění

Migrace 0104 při chybějící tabulce vytvoří sloupce, vlastnické cizí klíče a index. Potom z existujících profilů převezme všech jedenáct sledovaných hodnot, včetně NULL. Z nastavení zpracuje pouze skutečný JSON object a jeho top-level klíče. Každý počáteční řádek nese `stav_pri_zavedeni` a `migrace_0104`.

Vlastní pravidlo datování porovná `updated_at` s `created_at`. Při rovnosti nastaví `valid_from=created_at`. Jinak ponechá počátek NULL, připojí `historie_pred_0104_nezaznamenana` a jako `known_valid_since` uloží `updated_at`. Je to interpretace dostupných časových sloupců; není nezávislým důkazem celého předchozího průběhu hodnot.

Opakovaný počáteční záznam omezuje `NOT EXISTS` podle uživatele, entity, pole a druhu změny. Existující tabulku migrace neporovnává s celým očekávaným schématem; chybějící index se ve větvi už existující tabulky automaticky neopravuje. Vlastní návrat `downgrade` odstraňuje index a tabulku včetně historie. Pozdější upgrade nedokáže obnovit nezaznamenanou minulost.

<a id="calc-profile-history-intervals"></a>
## CALC-PROFILE-HISTORY-INTERVALS: čtení známých hodnot

`parametry_v_case` vybírá jednoho uživatele, pouze entitu profilu a pořadí `changed_at`, potom `id`. Neomezuje období pomocí from/to. Samotný `intervaly_z_radku` očekává již uspořádaný seznam a znovu jej netřídí.

Helper seskupuje pouze sousední řádky se stejným `changed_at`. Z podporovaných profilových polí postupně přebírá `new_value` a vytváří mělkou kopii nynějšího stavu. Jména dosud neviděných polí uvádí v `nezname`. Známá hodnota None je součástí stavu; není zaměněná za dosud neznámé pole.

Počáteční skupina může vytvořit `start=None`, důvod a známý čas. Běžná změna použije `valid_from` nebo svůj `changed_at`. Při smíšených či netříděných vstupech se uplatní doslovné pořadí kódu, bez následného domýšlení správnější chronologie. Dataclass neukládá vlastní konec intervalu, ořez období ani klinický odhad chybějící hodnoty.

## Návaznosti na export a výmaz

Darovací čtečka použije tyto profilové snímky a dále je propojuje s historií DIA/peak. Pokud profilová historie chybí, vytváří vlastní fallback aktuálního profilu s neurčeným počátkem a uvedeným důvodem. Před výstupem do profilové části balíčku vynechává `timezone` a `data_source_preferences`; historii časových pásem zpracovává samostatnou cestou. Tato další pravidla nejsou součástí obecné čtečky `parametry_v_case`.

Vlastnický registr `DataSubjectService` zahrnuje `user_profile_history` do standardního exportu a výmazu účtu. FK vlastníka také deklaruje CASCADE. Tyto mechanismy se popisují podle konkrétního uložení a požadavku; samotné přidání tabulky do registru není nový provedený výmaz nebo ověření obnovy.

## Ručně odvozené příklady

Následující příklady vysvětlují kód a nebyly nově vykonány:

| Vstup nebo situace | Odvozený výsledek |
|---|---|
| Známá stará i nová profilová hodnota je 10 | Rozdílový helper po stejné serializaci nový záznam vynechá. |
| Nová hodnota je 12, stará není načtená | Změnový řádek má starou hodnotu NULL a důvod nenačteného stavu. |
| V nastavení přibude povolený `notif_low_threshold` s hodnotou null | Přítomnost povoleného klíče vyvolá změnu, i když old/new JSON hodnoty samy mohou být NULL. Nepovolený klíč by nový filtr vynechal. |
| Starší neomezený zápis či backfill 0104 zkrátil dvě dlouhá jména na stejné první 64 znaky | Historické field je nerozliší; nový seznam s nejvýše 32 znakovými jmény již tento konkrétní střet nevytváří a staré řádky neopravuje. |
| Historické pole je známé a jeho nová hodnota None | Je ve stavu; nepatří mezi dosud neviděná jména nezname. |
| Seznam čtečky obsahuje jen user_app_settings | Profilový helper vrátí prázdný seznam. |
| Netříděné časy A, B, A | Helper vytvoří tři sousední skupiny, ne jednu sloučenou skupinu A. |
| Počáteční profil má různé created_at a updated_at | Migrace uloží neurčený počátek s důvodem a known_valid_since=updated_at. |
| Mapa před serializací má klíč 1 a později klíč "1" | Převod klíčů na str může dřívější hodnotu přepsat. |
| Vlastní štítek původu není v povoleném seznamu | _radek použije jine. |

[Reference každé definice a datových polí](../reference/backend/historie-parametru-profilu.md) zachovává vstupy, výsledky, účinky a skutečné volající. Nezávislá kontrola a další provozní evidence se vedou odděleně od tohoto zdrojového výkladu.
