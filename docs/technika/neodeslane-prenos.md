# Neodeslané záznamy: sběr, export, import a karanténa

Tato kapitola vysvětluje celý tok implementovaný v `mobile/lib/data/local/neodeslane_prenos.dart`. Je určena i čtenáři, který modul dosud nezná. Přesný seznam symbolů je v [úplné referenci](../reference/mobile/neodeslane-prenos.md).

> Stav důkazu: základ popisuje dřívější statický přezkum. Aktualizace 4. 11. 2026 vychází z celého aktuálního přenosového modulu a vymezených souvislostí DB, účtu a UI; mění pouze doložené jednotky N-4. Neprokazuje instalaci ani runtime výsledek. Aplikace, analyzátor/parser, test, DB/SQL, HTTP, build ani zařízení nebyly spuštěny.

## Co modul řeší

Při změně serveru nebo účtu mohou v telefonu zůstat data, která ještě žádný server neviděl. Modul je umí:

1. sesbírat ze sedmi zdravotních tabulek;
2. uložit do jednoho nebo více přenosných JSON souborů;
3. po zápisu soubor znovu načíst a ověřit jeho základní identitu;
4. připravit náhled importu, rozpoznat shodné klíče a možné duplicity;
5. vložit potvrzené položky do živých tabulek nového účtu jako `pending`;
6. při změně serveru přesunout přenositelné položky do samostatné karantény a nabídnout je prvnímu cílovému účtu.

Modul nepřenáší fotky jídel, úpravy a smazání záznamů již známých starému serveru, ostatní synchronizační operace, telemetrii ani neodeslanou změnu seznamu senzorů. Jejich počty však zachovává pro varování. Neprovádí výpočet dávky, IOB ani přepočet výživy.

## Přenosný kontrakt

Formát má značku `glucobite-neodeslane` a verzi 1. Jedna část smí mít nejvýše 1 MiB a export nejvýše 20 částí. Každý záznam obsahuje:

- `druh`: jeden z `glykemie`, `davky`, `jidla`, `hypo`, `tlak`, `hba1c`, `vaha`;
- `klic`: idempotentní klíč nebo lokální UUID;
- `cas`: UTC ISO 8601;
- `data`: druhově specifická pole.

Hlavička části nese formát, verzi, společné `export_id`, čas vytvoření, číslo části, počet částí, zdrojovou identitu, počty nepřenesených položek, počty podle druhů a vlastní seznam záznamů. Prázdný export stále vytvoří jednu část.

## Sběr ze živých tabulek

`seberNeodeslane` nejprve zavolá převod Syai fronty před přepnutím. Potom načítá:

| Druh | Podmínka přenosu | Klíč |
|---|---|---|
| glykémie | `pending`, bez `server_id`, nesmazaná | `local_uuid` |
| dávka | `pending`, bez `server_id`, nesmazaná | `idempotency_key` |
| jídlo | `pending`, bez `server_id`, nesmazané | `local_uuid` |
| hypo | `pending`, bez `server_id` | klíč vytvořený `SyncService.klicZachrany` |
| tlak | `pending`, bez `server_id` | `idempotency_key` |
| HbA1c | `pending`, bez `server_id` | `idempotency_key` |
| hmotnost | `pending`, bez `server_id` | `idempotency_key` |

U jídla se serverové ID katalogové položky získá buď ze záporného `mealId` změnou znaménka, nebo dohledáním lokálního katalogu. Výsledné záznamy se řadí podle času.

Sběr není jediná databázová transakce: jednotlivá čtení, celkový počet a čtení synchronizační fronty mohou vidět rozdílné okamžiky. Proto je před nevratným uvolněním potřeba znovu ověřit stav.

### Co je nepřenositelné

Počet úprav a smazání vzniká jako kladný rozdíl mezi celkovým počtem daného druhu a právě sesbíranými přenositelnými položkami. Ze synchronizační fronty se nepočítá žádná položka s `entity_type=meal_event`, jejíž `entity_local_uuid` patří přenášenému jídlu. Podmínka v tomto modulu nekontroluje druh operace, takže vyloučení není omezeno jen na `create`; všechny ostatní řádky fronty se počítají jako nepřenositelné. `NeprenesitelneNeodeslane.blokujici` je součet fotek, úprav, operací a složky senzory. Telemetrie je pouze informativní. Senzory se nepřidávají k sedmi přenosným druhům; v hlavičce je pouze informace o jejich nepřenesení.

## Syai před přepnutím

Dvě pomocné funkce převádějí `SyaiPolozka` na běžný přenosný záznam glykémie:

- hodnota zůstává v mmol/L bez zaokrouhlení;
- klíč i `local_uuid` je původní idempotency key;
- zdroj je `syai_app`;
- kalibrace je `false`, serial a raw hodnota jsou `null`.

`zachranaSyaiKExportu` je best-effort: použije předanou složku nebo poslední známou Syai složku a při neznámé cestě či chybě vrátí prázdný seznam. Takové položky patří předchozímu účtu; volající je nesmí vydávat za data aktuální identity.

Samotné zavolání `prevedFrontuSyaiPredPrepnutim` není důkaz absolutně fail-closed záchrany všech bodů. Související aktuální zdroje ukazují reziduální hranu: background push může při HTTP 200/201 posunout push kurzor i pro některé odmítnuté odpovědi jiné než `unknown_source`; převod před přepnutím a počet záchranné fronty vybírají nad maximem push a DB kurzoru. Bod proto nemusí být znovu vybrán, i když DB kopie může existovat z nezávislé foreground cesty. Jde o doložené reziduální riziko, ne o prokázanou ztrátu. Detail vlastní dokumentace Syai, nikoli tento modul.

## Identita zdroje

`ZdrojNeodeslanych` nese adresu serveru a číselné user ID. Z nich odvozuje:

- otisk originu serveru;
- otisk složeného klíče `origin|id`.

`jeStejny` vrací `false`, pokud kterákoli část identity chybí. Import tak považuje neúplný zdroj za cizí a UI může vyžádat kontrolní slovo `MOJE`. JSON hlavička obsahuje i původní serverovou adresu; diagnostika má pracovat jen s otiskem.

## Sestavení exportu

`noveIdExportu` vytvoří 16 náhodných bajtů pomocí `Random.secure` a zapíše je jako 32 hex znaků. `sestavExport`:

1. odhadne režii hlavičky s rezervou 256 bajtů;
2. změří UTF-8 JSON každého záznamu;
3. odmítne jediný záznam, který se s hlavičkou nevejde;
4. rozděluje na části před překročením limitu;
5. odmítne více než 20 částí;
6. finálně zakóduje všechny části a znovu kontroluje skutečnou délku.

Chyby jsou `zaznam_nad_limit` a `prilis_mnoho_casti`. Název souboru používá lokální čas `glucobite-neodeslane-YYYYMMDD-HHMM`; u více částí přidá `-část-z-celkem`.

## Čtení a zpětné ověření

`parsujBalik` rozlišuje:

- `too_large`: více než 1 MiB;
- `empty`: nulová délka;
- `not_json`: neplatné UTF-8 nebo JSON;
- `format`: špatný kořen, značka, verze, export ID, seznam nebo záznam;
- `version`: verze vyšší než podporovaná.

Nižší verze než 1 není výslovně zakázána. Chybějící nebo nečíselná `cast` a `casti` dostanou hodnotu 1; funkce dál nekontroluje jejich rozsah ani vzájemný vztah.

`overTrvalouKopii` načte původní i zpětně přečtené bajty. Porovnává `export_id`, číslo části, počet záznamů a ve stejném pořadí dvojice `druh+klic`. Nejde o bajtovou integritu: neporovnává celý payload, zdroj, počet částí ani hodnoty v `data`.

## Podmínka uvolnění

`stejnyPocet` porovná předexportní a aktuální stav: `blokujici`, fotky, všech sedm druhů a mapu synchronizační fronty. Telemetrii přímo neporovnává. Uvolnění je orchestrace volajícího; tento modul poskytuje porovnání a databázové `zahodNeodeslane` volá až uvnitř karanténního toku.

## Náhled importu

Každý záznam prochází v tomto pořadí:

1. budoucnost více než 5 minut a obranný tvar/rozsah;
2. opakovaný `druh|klic` v souboru nebo přesný záznam v telefonu;
3. možná obsahová duplicita v okně ±5 minut;
4. jinak stav `nova`.

Možná duplicita porovnává hodnotu glykémie s tolerancí 0,05, dávku s 0,001, porci a jednotku jídla, sacharidy nebo množství hypo, oba tlaky, HbA1c nebo hmotnost. Přesná identita je druhově odlišná; hypo nemá UUID a porovnává čas a vybraná pole.

Meze jsou pouze kontrola poškozeného souboru: glykémie 0,5–40 mmol/L; dávka >0 až 100 U; porce >0 až 100000, volitelné sacharidy 0–5000; hypo sacharidy či množství 0–1000; tlak 40–300 / 20–250, volitelný puls 20–300; HbA1c 1–250; hmotnost 1–700. Nejsou to klinická doporučení.

## Provedení importu

`provedImport` běží v jedné databázové transakci. Neplatné položky nevkládá a neoznačuje jako vyřízené. Shodné klíče přeskočí. Možné duplicity se při výchozím `vynechatDuplicity=true` přeskočí a považují za vědomě vyřízené; volající je může vložit nastavením `false`. Těsně před vložením se klíč kontroluje znovu kvůli souběhu.

Nové řádky patří aktuálnímu user ID, mají `sync_status=pending`, původní klíč a původní hodnoty. `created_at_local` se zachová, pokud je čitelný; jinak se použije čas importu. `updated_at_local` je čas importu. Vazby na `meal_event_id`, `bolus_suggestion_id` a katalogové jídlo se zachovají jen při přesné shodě serveru. Na cizím serveru se odpojí. Vložené jídlo navíc vytvoří synchronizační operaci `meal_event/create`.

Výjimka při kterémkoli vložení ukončí transakci; funkce nevrací částečný úspěch.

## Karanténa

**Zdrojový doplněk z 5. listopadu 2026:** samotnou nabídku ponechání, uložení a potvrzeného úklidu po smazání účtu popisuje [samostatná kapitola](uklid-po-smazani-uctu.md). Její výsledek true znamená dokončený pokus o úklid, nikoli důkaz smazání všech místních dat. Dosavadní pravidla karantény a přenosu se tímto nemění.

`nactiKarantenu` načte každý řádek. Nečitelný JSON nezahodí: vytvoří z tabulkového druhu, klíče a času záznam s prázdnými daty, který náhled označí jako neplatný. Pokud jsou vadné i základní tabulkové typy, přetypování může stále vyhodit chybu.

`presunDoKaranteny` používá zdrojový otisk účtu, případně serveru, případně `?`. Přenositelné záznamy vloží v jedné transakci. Potom karanténu znovu načte a pro stejný zdroj ověří každou dvojici `druh|klic`. Teprve poté zavolá uvolnění živých neodeslaných dat, které zahrne i předem oznámené nepřenositelné položky.

Vložení do karantény a následné uvolnění nejsou jedna společná transakce. Chyba uvnitř vkládací transakce ji vrátí zpět a původní živé řádky zůstávají; chyba po jejím commitu, ale před dokončením uvolnění může zanechat karanténní i živou kopii. Zdroj ověřuje před voláním `zahodNeodeslane` přítomnost každé dvojice `druh|klic`, ne však shodu celého payloadu. Úplnou atomickou záruku celé dvoufázové operace ani záruku přesného počtu kopií z tohoto modulu dovodit nelze.

`KarantenaSouhrn.prenositelneUctem` zpřístupní jen řádky ve stavu `ceka` s přesně přiřazeným `cilUcet`. Stav `odmitnuto` se nepřenáší. Nabídku a její opakování řídí UI/DB orchestrace mimo tento soubor.

`prenesZKaranteny` zavolá stejný import a poté smaže vyřízené řádky. Vyřízené identity jsou v `VysledekImportu` vedeny pouze jako textové klíče, zatímco karanténa má identitu `druh|klic`. Pokud by vybrané řádky různých druhů sdílely stejný klíč, jedna vyřízená hodnota může vybrat ke smazání více řádků. To je přesné chování zdroje a omezení identity, nikoli důkaz, že k situaci v praxi došlo.

`skupinyKaranteny` připravuje exportní skupiny podle zdrojového otisku; každá skupina nese zdroj prvního řádku.

## Retry, souběh a chybové hranice

- Sběr je vícečtecí snapshot bez společné transakce.
- Export je čisté sestavení v paměti; trvalý zápis a zpětné čtení zajišťuje volající.
- Náhled je okamžikový, ale import znovu kontroluje klíč uvnitř transakce.
- Obsahová duplicita se uvnitř transakce znovu nepočítá; rozhodnutí vychází z náhledu.
- Karanténní vložení a uvolnění jsou oddělené; ověření mezi nimi brání smazání při chybějící kopii.
- Neplatné karanténní řádky zůstávají; vložené, existující a vědomě vynechané se považují za vyřízené.
- Logy používají počty a otisky, ne plnou serverovou adresu ani zdravotní payload.

<a id="neodeslana-zmena-senzoru"></a>
## Neodeslaná změna senzorů

Senzor zde znamená evidenci nasazení, výměny či úpravy životnosti. Její seznam žije v preferencích, nikoli v sedmi přenosových DB tabulkách. Výpočet dávky a IOB se v tomto modulu tímto pravidlem nemění. [Databázové role N-4](../reference/mobile/mistni-databaze.md#symbol-931519dede66e03b) vlastní kontrolu markeru a seznamu.

PocetNeodeslanych.senzory je v běžném sběru 0 nebo 1, nikoli počet všech sezení nebo změn. Existující marker `sensor_sessions_unsent_v1` a neprázdný obsah `sensor_sessions_v1` zpravidla dají1. Chybějící marker, chybějící nebo prázdný řetězec seznamu a prázdné JSON pole dají0. Poškozený neprázdný seznam nebo jiný JSON typ při markeru dají1. Chyba čtení getString může uniknout z helperu, vnější count větev ji nahradí1. Číslo1 pak může znamenat nejistotu; není to doklad jednoho skutečného senzoru. Helper neověřuje owner a nereloaduje prefs.

Senzorová služba při lokální změně a přítomné API závislosti zapisuje nejprve marker a potom seznam; přijetí serverem může smazat jen stále stejný zachycený marker. Zdejší dvě čtení, zápisy markeru/seznamu a účtový úklid netvoří společnou transakci. Účetní guard zahrne složku do blokujícího součtu, český popis řekne změna senzoru. Kontrola sama nezálohuje žádný seznam.

Sběr předá senzory do nepreneseno. Exportní formát zůstáváverze1; toJson zapisuje pět počtů a starší hlavička bez senzory se načte s nulou. Seznam se nepřenese do souboru ani karantény. Exportní i přesunový dialog ukazují zvláštní vysvětlení. Přesun vyžaduje alespoň jeden přenosný záznam a při nepřenositelných složkách slovo ZAHODIT. Při samotné změně senzoru bez přenosných dat se tímto UI nevytvoří soubor ani nepotvrdí přesun; zbývá dokončit synchronizaci nebo použít vědomé zahození podle příslušného dialogu.

zahodNeodeslane nejprve převede Syai, spočte původní stav a v jedné DB transakci smaže čekající zdravotní/diagnostické řádky a frontu. Teprve po DB commitu samostatně odstraňuje frontové preference včetně senzorového markeru. Samotný seznam senzorů tato metoda nemaže; při skutečném přepnutí jej s ownerem vyčistí AccountSwitchCleanup. Selhání prefs po DB commitu tedy není rollback již smazaných DB řádků. Kontrolní slovo a povolení identity zajišťuje volající, ne metoda mazání.

Počtová shoda před uvolněním není porovnání obsahu: stejný součet může přežít jiná data či jinou změnu senzorů. Mezi kontrolou a mazáním není v tomto toku globální rezervace. Tyto meze neprokazují konkrétní ztrátu či chybu zařízení; omezují tvrzení, která lze z kódu doložit.

## Účet, odeslání a dokončení jednotlivých fází

Přenosový modul používá předané userId a server. UI importu je zachytí před výběrem souboru a náhledem, po potvrzení je předá databázové funkci. Samotné provedImport znovu nečte přihlášenou session a nevyžaduje MOJE; pravidlo vlastní dialog a nadřazená účtová orchestrace. Přesná textová shoda zdrojového a aktuálního serveru řídí zachování serverových vazeb; nejde o samostatné ověření vlastníka vzdáleného záznamu.

Úspěšný lokální import vytvoří pending řádky, ne potvrzení serveru. UI pak spustí SyncService zvlášť unawaited; chyba syncu se loguje a nemění zpětně vrácený počet lokálních vložení. Přenos z karantény má také dvě fáze: commit importu a následné smazání vyřízených ID z karantény. Při chybě druhé fáze mohou vložená data i karanténní kopie zůstat současně. Opakování používá existující deduplikační pravidla; není tím tvrzeno globální exactly-once napříč souběžnými účty.

Karanténa nemá v tomto modulu automatickou časovou expiraci. Živý účetní wipe ji úmyslně nezahrnuje; k odstranění vede explicitní přenos, ověřený export s uvolněním nebo vědomé zahození. Neplatný řádek zůstává k řešení. Toto je jiná karanténa než odložený nečitelný databázový soubor.

## Co patří jinam

Schéma tabulek, implementace `zahodNeodeslane`, UI dialogy, picker souborů, ServerConfig, pět modulů Syai a serverový ingest nejsou vlastnictvím této kapitoly. Zde jsou zmíněny jen tam, kde určují hranici kontraktu volané funkce.

