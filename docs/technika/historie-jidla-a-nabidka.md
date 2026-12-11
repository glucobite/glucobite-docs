# Historie jídla: totožnost výskytů a vysvětlení nabídky

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/historie-jidla.md) · [Backendová reference](../reference/backend/historie-nabidky.md) · [Mobilní reference](../reference/mobile/historie-jidla.md)

Tato část propojuje dva samostatné čtecí mechanismy. `historie_nabidky.py` vysvětluje výběr serverových protokolů pro dokončený návrh. `vyskyty_jidla.dart` vybírá místní události pro prohlížení. Shodné slovo „historie“ neznamená shodnou množinu dat ani totožné identifikátory.

Stav: implementováno v současném zdrojovém stromu, doplňující zobrazení a pouze čtecí operace. Dostupnost nové verze na konkrétním telefonu a serveru je samostatná otázka podle [evidence vydání](../zmeny/vydani.md).

## Serverový doplněk hotového návrhu

Router `POST /api/v1/bolus-calculator/suggest` připojuje `historie_nabidka` až po návrhu a po části „Na pero“. Volá službu pro účet přihlášeného uživatele a `meal_id` požadavku. Nepřepisuje existující pole návrhu. Chybu zachytí, přidá `None`, zapíše varování a pokusí se o rollback právě otevřené transakce; už uložený hlavní návrh tím znovu nepočítá.

Bez kladného `meal_id` služba SQL vůbec neprovádí. Jinak jediným dotazem načte čtyři sloupce vlastních protokolů dané katalogové předlohy: vyhodnoceno, úspěch, sdílení a akce. Použije společnou podmínku nejvyššího ID pro tutéž jídelní událost. Novější neúspěšný protokol vyřadí starší úspěšný. Dotaz nemá vlastní časový ani početní limit a znovu se nepřipojuje k tabulce událostí pro kontrolu smazání; spoléhá na udržovaný stav protokolů.

Pořadí klasifikace:

1. `outcome_evaluated is not True` → `ceka_na_vyhodnoceni`.
2. `success is None` → `nelze_posoudit`.
3. Nepravdivé `success` → `neuspech`.
4. Jinak zvyšuje souhrnný čítač `uspech` a rozdělí řádek dál: pravdivé sdílení → `sdileny_bolus`; bez `davky_k_jidlu` → `bez_vlastni_davky`; jinak `pouzitelna`.

`uspech` je nadřazený čítač posledních tří kategorií. Nelze jej přičíst k nim jako další vzájemně výlučnou kategorii. `davky_k_jidlu` rozpoznává akce `this_meal`; tento klasifikátor neopakuje kompletní validaci dávky a pro starý neúplný JSON může být i seznam `[0]` neprázdným důkazem přítomnosti akce.

## Co návrh skutečně započítal

`zapocteno_v_navrhu` přijímá jen nezáporné Python `int`, nikoli boolean nebo float. `midi_count` považuje za rozhodný, když:

- odpověď obsahuje klíč `midi_suggestion`, i s hodnotou `None`; nebo
- `breakdown.guardrails_applied` obsahuje `G7_insufficient_data` či `G12_meal_dose_vs_history`.

Jinak vrací `None`, protože návrh mohl skončit dříve. Výsledek `None` se nesmí vydávat za nula započtených protokolů.

`sestav_pole` vrací všechny počty a navíc:

| Pole | Pravidlo |
|---|---|
| `min_podani` | Práh předaný routerem, dnes 3 |
| `meal_id_chybi` | `meal_id` chybí nebo je nekladné |
| `zapocteno` | Doložený počet z návrhu nebo `None` |
| `jina_skupina_iob` | Je-li počet známý a menší než 30, `max(0, pouzitelna − zapocteno)`; jinak `None` |
| `nabizi_se` | Známé `zapocteno ≥ min_podani`; při neznámém počtu `None` |

Hranice 30 brání označit protokoly nad maximem historie za jinou skupinu IOB. Ani pod ní nejde o nezávislé SQL přepočítání jednotlivých IOB skupin: jde o rozdíl celkového počtu použitelných protokolů a počtu právě započtených. Název pole se musí číst v kontextu současných filtrů kalkulačky.

## Mobilní parser a vysvětlující text

Odpověď rozlišuje chybějící klíč od klíče s `null` pomocí `json.containsKey`. `HistorieNabidka.fromJson` převádí číselné hodnoty pomocí `toInt`; desetinné číslo tedy zkrátí, číselný text neparsuje. U běžných čítačů dosadí při chybění nulu, u `zapocteno` a jiné skupiny ponechá `null`. Neplatné nebo nekladné minimum nahradí třemi. Nejde o přísnou validaci nezáporných čítačů. Nekonečné hodnoty/NaN při převodu mohou vyvolat chybu; nejsou běžným standardním JSON číslem serverové odpovědi.

`duvodyNenabidnutiHistorie` nejprve řeší chybějící serverové ID. Pokud podrobná mapa neexistuje, používá pro text pevné minimum 3 a odlišuje starší server od dočasně nespočteného pole. Je-li mapa přítomna, řídí se jejím minimem a počtem: neznámý počet nebo dostatek podání znamená bez doplňkového bloku. Jinak skládá hlavičku, nenulové důvody v pevném pořadí a závěrečnou větu o potřebném počtu.

Mobilní typ neukládá serverové `nabizi_se`; pro text používá přímo `zapocteno` a `min_podani`. Vysvětlující blok je vložen ve třech větvích karty, včetně předání polí přes `BolusCalcNoData`. Tento doplněk nenahrazuje hlavní chybovou zprávu návrhu, nerestartuje hodnocení a neobsahuje vlastní ukládací akci.

## Jedno pravidlo pro místní výskyt

`jeVyskytemJidla` pracuje s místním ID předlohy, serverovým ID, ID uloženým v události a názvem snímku. Aplikuje větve v tomto pořadí:

| Vstup | Výsledek |
|---|---|
| Místní ID chybí nebo je ≤0 | False pro všechny události |
| ID události je 0 | False; položka mimo katalog |
| ID události je záporné | Shoda absolutní hodnoty s kladným serverovým ID, bez porovnání názvu |
| ID události je kladné | Musí se rovnat místnímu nebo kladnému serverovému ID a současně se musí shodovat normalizovaný název |

Normalizace názvu je pouze `trim().toLowerCase()`. Neodstraňuje diakritiku ani vnitřní nadbytečné mezery. Kladná stará čísla mohou být místním či serverovým ID; kombinace čísla a názvu je kompatibilní rozlišení, nikoli kryptografická či globálně jednoznačná identita. Pokud má jiná stará položka stejný kolidující identifikátor i název, tyto vstupy ji od správné odlišit nemohou. Přejmenování naopak může platnou kladnou historickou událost skrýt, zatímco záporný serverový odkaz jméno nevyžaduje.

`vyskytyJidla` vytvoří nový filtrovaný seznam a seřadí jej od nejnovějšího `eventTime`. Vstupní seznam nemění. Při shodném čase nepřidává vlastní druhý klíč pořadí. Callbacky filtrace i řazení jsou součástí [reference](../reference/mobile/historie-jidla.md).

Aktuální detail katalogu, kompaktní historie i přehled s listováním používají rozšířené `vyskytyJidlaVcetneNazvu`. Nejprve načtou posledních 500 jídelních událostí obecně. Nepoužívají přímé porovnání serverového ID návrhu s místním ID události. Serverové ID pro `/suggest` zůstává předávané samostatně.

### Doplňková shoda pouze podle názvu

`jeShodaJenPodleNazvu` odmítne ID události 0 a prázdný normalizovaný hledaný název. Jinak porovná `trim().toLowerCase()` obou názvů; nepožaduje shodu čísel ani existenci místního ID. Záporné ID tedy může projít i pouze názvem, pokud neprošlo předchozí větví identity.

`vyskytyJidlaVcetneNazvu` nejprve vynechá přesný `vynechatLocalUuid`. Každou zbývající událost zkusí podle identity, teprve po neúspěchu podle názvu. Vrací `VyskytJidla` s původním řádkem a příznakem `jenPodleNazvu`; řádek do obou skupin současně nevloží. Každou skupinu řadí sestupně podle času a spojí skupinu identity před skupinu názvů. Vstupní kolekci nemění, globální časové řazení přes obě skupiny negarantuje a opakovaný totožný řádek ve vstupu samostatně nededuplikuje.

Kompaktní karta zobrazí první tři řádky a celkový počet nalezených; přehled s listováním uplatní `maxOccurrences`, standardně pět. Limit se aplikuje až po spojení prioritních skupin. Detail katalogu předává stejný příznak vlastní dlaždici. Označení **podle názvu** a vysvětlení oddělují orientační podobnost od identity.

Bez místního ID nyní kompaktní karta DAO načítá a zkouší shodu názvu. Nenajde-li nic a místní položka chybí, ukáže `historieJidlaNedostupna`; s místní položkou použije běžný prázdný stav. Text je v ARB a řídí se jazykem aplikace. Přehled s listováním používá stejnou rozlišovací podmínku. Chyba Future se v těchto větvích bez samostatného zpracování `snap.error` může projevit jako prázdná data; tento text není důkaz úspěšného načtení.

## Ověření a hranice

39 kontrol vykonalo původní backendové helpery, původní SQL na minimálním modelu v RAM SQLite a izolovaný původní `try` blok routerového doplňku. Ten byl vložen do dokumentačního obalu; ostatní tělo handleru ani HTTP stack se při tvorbě dokumentace nespouštěly.

34 kontrol vykonalo nezměněné původní Dart funkce, parser a skutečná těla českých překladových metod. Nahrazen byl pouze nosič řádku Drift a kontejner překladů bez Flutter základu. Součástí je převzetí syntetické mapy vytvořené původním Python klasifikátorem. Nejde o widgetový test, instalaci ani klinické posouzení. Nový běh 53 kontrol zahrnuje celé původní rozšířené pravidlo podle názvu, skupinové řazení a hranice UUID/ID/názvu. Část kontrol stejného ověření se týká jiných textových helperů U3. Rozšířený modul a jeho volající byly znovu přečteny 9. října; dostupnost jednotlivých verzí včetně hlášené instalace 1.26.0 rozlišuje společná evidence vydání.
