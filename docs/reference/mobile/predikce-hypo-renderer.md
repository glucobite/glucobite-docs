# Reference textového rendereru lineární predikce hypo

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Reference staticky popisuje datový obal, konstruktor, builder a dva formattery. Současná revize ověřuje formátovací návaznosti; neposuzuje znovu všechny výpočtové větve builderu. Nejde o nový aplikační, SQL ani klinický důkaz.

[Oblast upozornění](../../medicina/alarmy.md) · [Mobilní navazující brány](../../technika/cgm-navazujici-upozorneni.md)

Dokumentuje konkrétní builder objektu a textů, nikoli celý spouštěč nebo doručení. Hranice 2,2, koeficient 0,3 a rozsah 5–40g jsou chováním implementace; tato reference jim nepřidává klinické potvrzení.

**Rozsah:** builder a čtyři individuálně popsané datové/pomocné jednotky. Sedm datových polí a tři konstanty jsou zdůvodněně seskupené u datového obalu. **Ověření:** pouze úplné čtení uvedených těl a statických návazností,0 nových aplikačních/SQL/device/klinických případů. Staré kontroly se zde nepřehrály ani nezapočítaly.

<a id="symbol-302290a80171b862"></a>
### `HypoPredictionAlert.build`

**ID:** `SYMBOL-302290a80171b862` · **Druh:** method · **Zdroj:** `mobile/lib/core/services/hypo_prediction_alert.dart:154–241`

**Signatura builderu:**
```dart
static HypoPredictionAlert? build({required double current, required double ratePerMin, required double hypoThreshold, required double carbsAdviceMaxMmol, double? iob})
```

**Účel:** Sestaví text a prezentační pole lineární hypo predikce,neodesílá oznámení.

**Vstupy:** current mmol/l,ratePerMin mmol/l/min,hypoThreshold mmol/l,carbsAdviceMaxMmol mmol/l;optional iob U pouze do textu.

**Výstup:** HypoPredictionAlert s title/body/raw/shownPrediction/carbsGrams/urgent/suppressReason,nebo null.

**Postup:** Raw=current+30*rate. Pokud !(raw<hypoThreshold),null včetněNaN. Displayable raw>=2,2. Gramům nejprve brání current>carbsAdviceMaxMmol (high_glucose),potom raw<2,2 (unreliable_prediction). Jinak celé zaokrouhlení((threshold−raw)/0,3)clamp 5–40g. Urgent při skrytém odhadu nebo raw<3. Textové větve uvádějí nebo skrývají číslo a gramáž.

**Vedlejší účinky:** Pouze nový objekt/řetězce;žádný plugin,IO,history nebo cooldown zápis.

**Chyby a meze:** Sama nevyžaduje záporný trend,posloupnost poklesů,čerstvost nebo IOB>=1;ty má caller.2,2 je projektová mez rendereru,ne univerzální mez všech senzorů. Koeficient 0,3 a5–40g nemají zde nové klinické potvrzení. Neověřuje všechny finite vstupy.

**Volající:** BackgroundCgmService._bgSyncCGM:builder je před finálními guardy rate<0,falling>=2,alert!=null aIOB null/nebo>=1;vnější cesta má svůj cooldown a výběr série.

**Čas a souběh:** Bez hodin a vnitřního cooldownu;horizont 30min je konstanta rendereru. Současný text používá _f→alarmMmol s jedním místem a čárkou, _f2 toStringAsFixed(2) a nahrazení tečky čárkou. Nemá vlastní locale parametr. Formátovací návaznost je doložena staticky; nevypovídá o skutečném vyhodnocení nebo doručení notifikace.

**Výpočtové kontexty:** `CALC-ALARM`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

<a id="symbol-ae29895b06898f45"></a>
### `HypoPredictionAlert`

**ID:** `SYMBOL-ae29895b06898f45` · **Zdroj:** `mobile/lib/core/services/hypo_prediction_alert.dart:91–249`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `class HypoPredictionAlert`

**Účel:** Nese výsledek sestavení textu předpovědi hypoglykémie.

**Vstupy a předpoklady:** Sedm požadovaných polí konstruktoru; builder má vlastní vstupy a brány.

**Výstup:** Objekt s title, body, rawPrediction, shownPrediction, carbsGrams, urgent, suppressReason.

**Postup:** Třída seskupuje sedm final datových polí, tři statické konstanty a související builder/formattery. title/body jsou text, rawPrediction je surové double pro návaznou diagnostiku, shownPrediction a carbsGrams jsou nullable prezentace, urgent bool, suppressReason nullable důvod. minPlausibleMmol=2.2, urgentBelowMmol=3.0, horizonMinutes=30 jsou programové konstanty; jejich klinická použitelnost není doložena komentářem.

**Vedlejší účinky:** Samotný datový obal neodesílá notifikaci, nečte úložiště a nevytváří cooldown.

**Chyby a meze:** Konstruktor nevynucuje soulad polí, fyziologii, konečnost ani zákaz zobrazení rawPrediction. Tvrzení o správném UI platí jen pro konkrétní builder a jeho volající, nikoli pro libovolný ručně sestavený objekt.

**Souvislosti a skuteční volající:** HypoPredictionAlert.build vytváří objekt; BackgroundCgmService přebírá jeho text a diagnostická pole. Jednoduchá pole/konstanty jsou záměrně popsané společně s datovým obalem, ne jako fiktivní samostatné funkce.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).


<a id="symbol-4f3d21170444408b"></a>
### `HypoPredictionAlert.new`

**ID:** `SYMBOL-4f3d21170444408b` · **Zdroj:** `mobile/lib/core/services/hypo_prediction_alert.dart:92–100`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `const HypoPredictionAlert({required this.title, required this.body, required this.rawPrediction, required this.shownPrediction, required this.carbsGrams, required this.urgent, required this.suppressReason})`

**Účel:** Přiřadí všech sedm prezentačních a diagnostických polí datového objektu.

**Vstupy a předpoklady:** Všechna named pole jsou required, i když shownPrediction, carbsGrams a suppressReason mohou být null.

**Výstup:** Instance HypoPredictionAlert se zadanými hodnotami.

**Postup:** Inicializační formal parametry naplní final pole bez dalšího těla. const umožňuje konstantní vytvoření jen při konstantních argumentech; runtime builder tím nepřestává být runtime.

**Vedlejší účinky:** Vytvoření objektu bez I/O.

**Chyby a meze:** Nemá vlastní validaci vzájemného souladu, automatický přepočet textu ani klinickou kontrolu.

**Souvislosti a skuteční volající:** Statický build předává dopočtená pole a texty; veřejný konstruktor umožňuje i jinému volajícímu předat nekonzistentní kombinaci.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).


<a id="symbol-46a3fbe8e5b7dece"></a>
### `HypoPredictionAlert._f`

**ID:** `SYMBOL-46a3fbe8e5b7dece` · **Zdroj:** `mobile/lib/core/services/hypo_prediction_alert.dart:246–246`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String _f(double v)`

**Účel:** Formátuje jedno desetinné místo pro text tohoto upozornění.

**Vstupy a předpoklady:** double v; žádný BuildContext nebo jazyk.

**Výstup:** String vrácený alarmMmol(v), běžná čísla s jedním místem a čárkou.

**Postup:** Deleguje sdílený alarmMmol; nemá locale větev. Připojení jednotky dělá builder.

**Vedlejší účinky:** Jen řetězec.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Samotná čárka nedokládá platnost predikce ani přijetí notifikace telefonem.

**Souvislosti a skuteční volající:** HypoPredictionAlert.build: předpověď, aktuální glykémie, IOB a mez potlačení gramáže.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).


<a id="symbol-62f5f509ff9bb63d"></a>
### `HypoPredictionAlert._f2`

**ID:** `SYMBOL-62f5f509ff9bb63d` · **Zdroj:** `mobile/lib/core/services/hypo_prediction_alert.dart:248–248`. Statické čtení 29. 10. 2026; současné tělo nebylo spuštěno.

Signatura: `static String _f2(double v)`

**Účel:** Formátuje dvě desetinná místa naměřené rychlosti poklesu pro text upozornění.

**Vstupy a předpoklady:** double v; builder sem předává ratePerMin.abs().

**Výstup:** String z toStringAsFixed(2) s každou tečkou nahrazenou čárkou.

**Postup:** Nejdříve dvě místa, pak replaceAll(tečka,čárka); jednotku mmol/L/min připojí builder. Nemá locale větev.

**Vedlejší účinky:** Jen řetězec.

**Chyby a meze:** Nemění předané číslo, jednotku ani dávku. Nemá vlastní kontrolu konečnosti, fyziologického rozsahu či čerstvosti a nepřevádí mg/dL na mmol/L. Sama nepočítá ani neověřuje rychlost a nekontroluje znaménko vstupu.

**Souvislosti a skuteční volající:** HypoPredictionAlert.build ve slovní větvi nezobrazitelné predikce.

**Čas a souběh:** Synchronní návrat bez hodin, čekání nebo vlastního sdíleného stavu; žádná nová runtime zkouška.

[Číselné zobrazení a příklady](../../technika/zobrazeni-cisel.md) · [Evidence vydání](../../zmeny/vydani.md).

