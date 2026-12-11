# Serverové okno, odesílání CGM a potvrzovací značky

[Technická příručka](README.md) · [Výpočet rychlosti](cgm-rychlost-trendu.md) · [Stav monitorování](stav-monitorovani-na-pozadi.md) · [Reference devíti funkcí](../reference/mobile/cgm-prenos-a-okna.md) · [Vlastní API data](../api/vlastni-data.md)

Pozadí telefonu může glykémie získat přímo z LLU nebo ze serveru. Serverová větev sjednotí mapy pro další výběr; přímá větev LLU může výsledky také odeslat serveru. Tato kapitola vysvětluje časová okna, předávání map a místní značky optimalizace. Neznamená převzetí celého velkého cyklu `_bgSyncCGM` nebo skutečné sítě.

## Co se stahuje ze serveru

`serverReadingsUris` sestaví nejprve GET na `/api/v1/glucose/readings/` s `since = teď v UTC − 20 min`, `newest_first=true` a `limit=200`. Když parser neohlásí žádnou přidanou položku, následuje adresa bez `since` s `limit=3` a `newest_first=true`. Tři záložní body mohou být staré; jejich vrácení není potvrzení aktuálního měření. Limit 200 není důkaz úplnosti libovolně hustého dvacetiminutového okna. Koncové lomítko vstupního `backendUrl` se zde nenormalizuje.

`fetchServerInto` bez adresy serveru vrací `no_server_configured` a bez tokenu `no_backend_token`, aniž by odeslala požadavek. Jinak pro každé URI očekává status 200. Při 401/403 zkusí nejvýše jednu obnovu a opakování této adresy; nový `serverToken` využijí další požadavky téhož kontextu. Jiný status ihned vrací `server_http_N`, výjimka `server_pull_exception`. Dvě prázdné odpovědi skončí `server_no_readings`. Timeout je 15 sekund na dokončení HTTP požadavku, nikoli doložená dostupnost skutečné služby.

## Převod odpovědi a částečné výsledky

Parser očekává objekt JSON se seznamem `items`. Číselnou hodnotu a parsovatelný řetězcový čas převádí na `value` jako číslo a `timestamp` jako ISO čas v UTC; zdroj a `idempotency_key` drží jako řetězce. Bez nich používá `server` a `server_<epochové sekundy>`. Kompatibilní náhradní klíč není jedinečný podle zdroje; současný deklarovaný backend vlastní `idempotency_key` posílá.

Výsledné mapy obsahují jen tyto čtyři údaje. `sensor_serial`, `raw_value` a `is_calibration` se touto funkcí nepřenášejí. Hodnota se tu nezaokrouhluje a nemá vlastní kontrolu fyziologického rozsahu/konečnosti čísla. Přesná interpretace takových polí a další zdrojový výběr jsou odpovědností producenta a následujících adaptérů.

Položky s neplatnou hodnotou či časem se přeskočí. Chybný typ `source` nebo `idempotency_key` však může přejít do širokého catch, zastavit zbytek a vrátit nulu po již přidaných položkách. Výstupní seznam se nevrací do původního stavu. Proto návratový počet 0 není obecná záruka prázdného nebo nezměněného seznamu. Negativní modelová odpověď zde porušuje dnešní typový backendový kontrakt; není vydávaná za pozorovaný běžný serverový výstup.

`pullFromServer` toleruje kód `server_no_readings`, pokud seznam `readings` přesto není prázdný, a může zaznamenat úspěch získání CGM. Ostatní chybový kód vrací `false` i při částečných datech. `fallbackToServer` předem smaže částečnou LLU řadu, nastaví `fromServer` a zachová původní důvod selhání LLU; serverový pokus tím nesmíchá polovinu LLU a serverových dat. Skutečné stáří a alarmové podmínky se řeší později.

<a id="vyber-pro-odeslani"></a>
## CALC-CGM-PUSH-HWM: které body znovu odeslat

**Vlastník:** `selectReadingsToPush` a `_recordPushHighWaterMark`. **Produktový účel:** omezit opakované přenosy a při nejistotě znovu poslat celé dostupné okno. Jde o provozní pravidlo, ne klinický výpočet. Vstupní časy a značky jsou epochové milisekundy / `DateTime`; samotné glykémie se tímto filtrem nepočítají.

| Podmínka | Výběr |
|---|---|
| Prázdná řada | Tentýž prázdný seznam |
| HWM chybí nebo ≤ 0 | Tentýž celý seznam |
| HWM > teď+2 min | Tentýž celý seznam; přesná hranice 2 minuty ještě nevyvolá tento fallback |
| Teď − HWM > 2 h | Tentýž celý seznam; rovnost dvou hodin ještě nevyvolá tento fallback |
| Poslední plný push chybí, je ≤ 0 nebo je alespoň 1 hodinu starý | Tentýž celý seznam |
| Některý timestamp není String nebo jej nelze parsovat | Tentýž celý seznam |
| Ostatní případy | Nový seznam s body přísně novějšími než HWM−15 min |

Poslední větev zachová pořadí i původní objekty. Přesná rovnost s patnáctiminutovým cutoffem se vynechá. Například při HWM 12:00 může projít bod z 11:46, zatímco bod z 11:45 už ne. Samostatná budoucnost značky posledního plného push se nekontroluje; podmínky proto nejsou obecnou zárukou pravidelného hodinového přenosu při změnách hodin nebo pozastaveném běhu.

Návrat původního seznamu při nejistotě dovoluje opětovné odeslání; sám nic nepošle ani nededuplikuje. Příchozí hodnotu a zdroj tento selector neověřuje. Volající odvozuje `fullPush` rovností délek vybrané a celé řady. Alarmový průchod v této větvi cyklu dostává plné `readings` před filtrem odeslání; neznamená to zkoušku všech budoucích datových cest nebo skutečného alarmového doručení.

## Jak se značka zapisuje

`_recordPushHighWaterMark` vyhledá nejnovější parsovatelný čas z předaných bodů, bez kontroly jeho zdroje či budoucnosti. Zapíše jej jen při hodnotě větší než dosavadní HWM, případně výchozí nula. Při `fullPush` zapíše navíc nynější čas plného průchodu, i když nenajde žádný použitelný bod. Jediný catch pohltí chybu; dřívější zápis se nevrací a chyba prvního může přeskočit druhý. Není to atomická souběžná transakce.

Prázdný výběr obejde POST a pouze zaznamená úspěšný průchod odeslání, HWM neposouvá. Neprázdný výběr se pošle jako JSON s polem `readings`. Okolní blok smí po 401/403 jednou obnovit token a opakovat POST. Při neúspěšném statusu vzniká `push_http_N`; při 200/201 nejprve označí úspěch a posune značku, až potom zkusí číst odpověď. Neplatný JSON v úspěšné odpovědi se pohltí a již provedené značky nezmění.

<a id="potvrzeni-polozek"></a>
## Potvrzení položek a současné omezení

**HTTP 201 není potvrzení uložení všech odeslaných bodů.** Serverový kontrakt dovoluje `accepted_count`, `duplicate_count` a `rejected_items` v jedné úspěšné odpovědi, včetně varianty 0 přijatých, 0 duplicit a jedné odmítnuté položky. Pozadí v tomto bloku čte `accepted_count` jen pro diagnostický výpis a `rejected_items` nevyhodnocuje. Přesto značí úspěch a HWM podle nejnovějšího ODESLANÉHO bodu.

Syntetický původní průchod s odpovědí 201 a jednou trvale odmítnutou hodnotou tak zaznamenal úspěch a posunul HWM, aniž byla položka potvrzená jako uložená/duplicitní. Stejný JSON prošel přesnými současnými třídami DTO. Pozdější nové body mohou starší odmítnutý bod posunout mimo patnáctiminutový překryv; hodinová větev plného okna jej může znovu zahrnout. Výsledek tedy není důkaz nevratné ztráty všech dat, ale značka a čas odeslání se nesmějí číst jako položková potvrzenka.

Tento rozpor je evidovaný jako FIND-D3-675. Bez skutečného serveru, databáze nebo telefonu neprokazuje zmeškaný alarm či pacientské poškození. Ve stejném cyklu předchází alarmový průchod tomuto filtru. Aplikace se kvůli dokumentaci neopravovala; nynější omezení je součástí platného popisu.

## Ověření a datový kontext

Devět původních definic, šest konstant a přesný úzký blok na řádcích 4102–4179 vykonal samostatný Dart VM. Celkem 64/64 nových případů prošlo v prvním úplném běhu. HTTP odpovědi, předvolby, obnova tokenu a diagnostické záznamy jsou výslovnými poskytovateli v RAM. Neproběhl skutečný HTTP, Flutter, plná `_bgSyncCGM`, účet, plánovač nebo telefon. Podpůrná validace stejného modelového JSON přes dvě původní Pydantic DTO se nepočítá jako další kanonický případ. [Přesné důkazy](../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).


Důsledek vynechaného kalibračního příznaku při předání do alarmového výběru popisuje [navazující datová cesta](cgm-alarm-adaptery.md#kalibracni-priznak). Schopnost společného selectoru kalibraci vyřadit předpokládá zachování tohoto příznaku.

[Celková orchestrace](cgm-synchronizace-celek.md) propojuje tyto přenosové helpery s alarmy, navazujícími hláškami a dosažitelností závěrečné diagnostiky.

Měření Syai posílá samostatně [`_bgPushSyai`](../reference/mobile/cgm-prenos-a-okna.md#symbol-7972d3670d5558e3) na stejný endpoint, až po alarmech a jen s tokenem, adresou a nezměněným účtem. Nejprve ověří podporu serveru přes [`_bgSyaiServerPodporuje`](../reference/mobile/cgm-prenos-a-okna.md#symbol-e8e04b257b52172a); bez kladné odpovědi kurzor stojí. Kurzor Syai se posune jen po 200/201 bez odmítnutí `unknown_source` a nemění značku Libre pushe. Alarm na tomto odeslání nezávisí. [Syai: kdy se měření mohou posílat na server](syai-server-podpora.md).
