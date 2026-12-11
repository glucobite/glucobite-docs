# Bolus: porce, vstupní jistota a vysvětlení omezení

[Rozcestník](../README.md) · [Technická příručka](README.md) · [Reference 19 pomocných definic](../reference/backend/bolus-pomocne.md) · [Matematika celku](../medicina/davka.md)

ID: MOD-BOLUS-POMOCNE. Aktuální stav podle [snímku V1](../zmeny/vydani.md). Tato kapitola popisuje pomocné funkce `backend/services/bolus_calculator_service.py` a jejich konkrétní návaznosti; neprohlašuje dokončený audit všech 4 323 řádků služby. Ověřeno 131 izolovaných případů původních definic se syntetickými daty a původními překlady. [Rozsah důkazu](../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne).

## Co propojují

Katalog uvádí, k jakému množství se vztahují sacharidy a obvyklé dávky. Protokol historického jídla nese tehdejší skutečné množství. Požadavek dnešního návrhu nese nové skutečné množství. Převod na společnou referenci brání tomu, aby se například 150 g vyložilo jako 150 katalogových porcí. [Výpočtová karta porcí](../medicina/porce-a-historie-davky.md) uvádí všechny větve a limity.

`SuggestRequest` je přímo v routeru `backend/routers/bolus_calculator.py`, nikoli v samostatném stejně pojmenovaném schema souboru. Router validuje konečnost a rozsahy vstupů; helpery nejsou náhradou této hranice. Například normalizace historických dávek sama propouští negativní float nebo NaN a `zip` zkrátí nestejně dlouhé seznamy. Přímá syntetická zkouška takového vstupu neprokazuje, že jej umí odeslat běžný klient nebo že je v reálné databázi.

## Čerstvost CGM a změna při potvrzení

| Situace | Výsledek `_is_cgm_stale` |
|---|---|
| `cgm_fresh=false`, i s právě změřeným časem | Stará |
| Čas přesně 15 minut před `now` | Čerstvá |
| Čas starší než 15 minut nebo jakýkoli budoucí čas | Stará, i když klient poslal `true` |
| Bez času, explicitní `cgm_fresh=true` | Čerstvá |
| Bez času i bez rozhodného příznaku | Stará |
| Interní naive timestamp | Interpretuje se jako UTC; API však požaduje aware timestamp |

Funkce nemá cache, sama nevybírá CGM zdroj a nezkoumá kvalitu senzoru. Server počítá stáří ze sekund; mobilní kontrola může mít jinou hranici kvůli celým minutám. [Řízení mobilní kalkulačky](kalkulacka-rizeni.md) je samostatná vrstva.

Při potvrzování `_cgm_materially_changed` kontroluje rozdíl zaokrouhlený na tři desetinná místa. Významná je hodnota větší než 0,5 mmol/l; přesných 0,5 ne. I menší změna je významná, pokud měření přejde přes hranici `<3,9` nebo `<4,5`, v kterémkoli směru. Například 4,499 → 4,500 vyvolá změnu; 6,000 → 6,5004 ji samo nevyvolá. Tato funkce nekontroluje uplynutí platnosti návrhu ani jeho přijetí; to zůstává úkolem volajícího.

## Autorita IOB a rozdíl obou výpočetních cest

Serverový IOB je výchozí. Neviděný podíl se odhaduje jako větší z nesynchronizovaného klientského IOB a kladného rozdílu klient−server. Do 0,5 U včetně platí serverová hodnota. Nad mezí se výpočet označí nejistým a použije větší z obou celkových IOB, nikoli serverový IOB plus odhad neviděného podílu. Počet dávek a poslední čas pouze rozšíří diagnostický důvod. Funkce tímto nezapíše ani nestáhne chybějící dávky.

Příklad: server 2 U, klient 1 U, nesynchronizovaný podíl 1 U. Výsledek helperu je 2 U a nejistá autorita, nikoli 3 U. Jde o popis konkrétního kontraktu, nikoli doporučení dávkování.

| Stav | Návrh k jídlu `suggest_dose` | Samostatná korekce `korekce_dose` |
|---|---|---|
| Stará CGM | Sníží interní jistotu a v helperu vypne korekci podle ISF | Vrátí stav bez čísla ještě před společným helperem |
| Nejistý IOB | Použije vyšší celkový IOB, sníží jistotu a potlačí kladnou korekci | Vrátí stav bez čísla před společným helperem |
| Použitelný vstup | Přičítá jídelní základ | Bez jídelního základu; má vlastní rozhodovací větev nulové/záporné potřeby |

**FIND-D3-600 — rozsah brány čerstvosti:** `korekcni_cast` vypíná při stale korekci `(CGM−cíl)/ISF`, ale samostatný trendový krok není uvnitř helperu touto bránou podmíněný. Při `rising` a rychlosti 0,06 vrací i se stale korekci 0 a trend +0,5 U. Stejně kladný trend zůstává při nejisté autoritě IOB. Navazující [ověření celého těla služby](bolus-navrh-jidla.md) potvrdilo předání a přičtení trendu v původním suggest_dose s RAM SQLite. Stará CGM tedy není vypnutím všech vlivů trendu na serveru. Celý HTTP/telefonní průchod se nevykonával a běžný mobil má vlastní předchozí kontroly.

## Sdílená korekční složka

`korekcni_cast` vrací `correction`, `correction_bez_g9`, `iob_adj`, `trend_adj` a `predicted_cgm_30`. Zároveň může připsat položky do seznamů `guardrails` a `warnings`; jiné zápisy nemá.

1. Při čerstvosti a kladném ISF spočítá korekci na jedno desetinné místo. Nejistý IOB potlačí jen kladnou korekci.
2. Uloží hodnotu před G9. Odečet IOB je záporné celé IOB zaokrouhlené na jedno desetinné místo; informativní rozdělení na přiřazený/volný jej nemění.
3. Slovní pokles `falling`, `fallingFast`, `falling_fast` nebo záporná rychlost aktivují promítnutí o 30 minut, ale pouze při kladné korekci. Nová korekce může jen klesnout, nejníže na 0; záporná korekce se zde nepřepočítává.
4. Samostatný trendový krok vyžaduje přesný řetězec `falling` a rychlost <−0,05, případně `rising` a rychlost >0,05. Dává −0,5 nebo +0,5 U. Alias `fallingFast` může snížit korekci v kroku 3, ale sám neaktivuje −0,5 v kroku 4.
5. Při `falling` a rychlosti <−0,08 přibude další text. Přesné mezní hodnoty ostré testy nepřekračují.

Promítnutí není nezávislý predikční model ani zaručená budoucí glykémie. Chybějící cíl při kladném ISF zde vyvolá TypeError; jeho dostupnost musí zajistit výběr korekčních parametrů. Výpočetní [příklad](../medicina/davka.md) ukazuje mezikroky, bez záměny této složky za finální dávku.

## Událost, příznak a text nejsou totéž

`_record_limit` zapisuje událost s kódem, druhem a dvojicí před/po. Do zápisu zaokrouhlí čísla na desetinu, ale samotnou dávku nemění. `kind=warning` může mít stejné číslo před i po; jde o upozornění. `_build_dose_limited` pak sestaví výstup pro uživatelskou kartu.

| Pole | Přesný význam |
|---|---|
| `limited` | Existuje událost s kódem G1, G2 nebo G_abs; nerozhoduje samotný druh události |
| `adjusted` | Existuje `kind=adjustment` s různými `from_u` a `to_u` |
| `warned` | Poslední warning platí i pro finální dávku nad uvedenou mezí |
| `changed` | Existuje cap nebo skutečná úprava; samotný warning jej nezapne |
| `severity` | Pořadí critical pro cap, warning pro platné upozornění, notice pro úpravu, jinak none |
| `original_dose`, `final_dose` | Předané hodnoty zaokrouhlené na desetinu; mohou být null |
| `events` | Mělká kopie seznamu včetně upozornění, které bylo nakonec potlačené |
| `message` | Spojené cap/warning/adjustment texty nebo null |

Poslední warning se přepočte vůči finální dávce. Při rovnosti s mezí již není aktivní, ale jeho událost zůstane. Historii událostí proto nelze interpretovat jako seznam všech právě platných upozornění. Kód capu může při nesprávně sestaveném vstupním seznamu označit změnu i pro stejná čísla; helper důvěřuje volajícímu, že cap události zapisuje správně.

Pokud zasáhl G2, text capu ani navazující úpravy neodhaluje původní či mezilehlou dávku. Hodnoty však v datovém payloadu zůstávají. Skrývání je pravidlem prezentace, nikoli odstraněním nebo šifrováním údajů. [Karta návrhu](../uzivatel/karta-navrhu.md) vysvětluje vědomé odkrytí spočtené dávky. Bez G2 text capu původní hodnotu uvádí. Úpravy spojují důvody podle prvního výskytu kódu; neověřují, zda jednotlivá čísla tvoří navazující řetěz.

## Lokalizace a kontext parametrů

Obvyklé zprávy používají skutečné katalogy cs/en a společný `Translator`. Chybějící popisek pravidla má fallback na kód, ale zachytává se pouze KeyError. Pevný text pro směsný inzulin má vlastní jednoduchý výběr: prefix cs → čeština, jiný neprázdný jazyk → angličtina. Proto nepodporovaný jazyk fr vede v tomto helperu k angličtině, zatímco obecný překladač volí češtinu.

Dekorátor `_s_iob_parametry` nastavuje ContextVar pro konkrétní asynchronní výpočet. Přenáší konfiguraci uživatelova inzulinu, sám ji nevaliduje. Po návratu i výjimce obnoví předchozí hodnotu; vnoření nepřepíše trvale okolní stav. Není to transakce a nezaručuje konzistenci souběžných databázových čtení.

## Poslední doložená platnost

Současný kód a původní těla v historických revizích dokládají: převod porcí a G12 od 31. července (`c9704846`), samostatnou funkci hlášek úprav nejpozději 3. srpna (`0aa41962`), přesnou nulu od 25. září (`5f01a2c3`), sdílený helper korekce a kontext IOB od 2. října (`32c37349`, `78bd6f74`). Řetěz capů s G2 bez původního čísla je doložen commitem `1fe9d37a` z 2. října 23:01. Komentář uvnitř kódu uvádí 3. října; pro pořadí změn je zde rozhodující čas commitu a jeho tělo. Příručka popisuje pouze výsledný stav, starší pravidla nejsou alternativním návodem.

Navazuje [pořadí omezení a výběr IOB](bolus-omezeni-iob.md), včetně původních SQL dotazů a srovnávací větve B+.
