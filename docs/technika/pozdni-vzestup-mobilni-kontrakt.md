# Mobilní kontrakt pozdního vzestupu

**Výpočtová identita:** `CALC-SECOND-DOSE-MOBILE-EXPLANATION` — Vysvětlení původu a upozornění přijatého čísla druhé dávky.

[Technika](README.md) · [Výpočet a jeho meze](../medicina/druha-davka.md) · [API katalogu](../api/katalog-a-kategorie.md) · [Reference 39 symbolů](../reference/mobile/pozdni-vzestup-model-klient.md)

Mobil sám tímto modelem pozdní vzestup nedetekuje. Převádí serverovou odpověď na typované hodnoty a sestavuje vysvětlení, která používá detail jídla, karta výsledku a připomínka. Udržuje odděleně ruční vyjádření, původní měření a výsledný sladěný pohled. Přesný snímek a dostupnost komponent uvádí [evidence vydání](../zmeny/vydani.md).

Oba celé moduly — delayed_absorption.dart a delayed_absorption_api_client.dart — mají 39 významových karet a 84 izolovaných kontrol původního kódu. Síť byla nahrazena výslovným paměťovým transportem. Nejde o průchod skutečným účtem, vykreslenou obrazovkou ani o klinickou validaci serverových pravidel.

## Cesta odpovědi

~~~mermaid
flowchart LR
  A[Detail katalogového jídla] --> C[DelayedAbsorptionApiClient]
  B[Připomínka s kontextem porce] --> C
  C --> D[GET nebo PUT serverového jídla]
  D --> E[DelayedAbsorptionInfo.fromJson]
  E --> F[Výsledný stav a oddělené větve]
  F --> G[Obrazovka rozhodne co zobrazit]
  F --> H[SecondDoseExplainer skládá text]
~~~

Detail volá GET se serverovým ID bez údaje o snědeném množství. Připomínka může poslat portions a vlastní timeout; přesný průchod připomínkou je samostatná oblast. Karta návrhu může dostat stejný model jako součást odpovědi kalkulačky přes reexport typů z bolus_calculator_api_client.dart.

Samotný DelayedAbsorptionApiClient nevytváří přihlášení ani offline frontu. Používá dodaný Dio s jeho připojením, autorizací a případnými interceptory. Tvrzení „bez vlastního retry“ se týká tohoto wrapperu; nepopisuje automaticky chování všech vrstev Dio.

## Čtení a změna deklarace

| Operace | Vstup klienta | Účinek wrapperu |
|---|---|---|
| GET /api/v1/meals/{id}/delayed-absorption | Serverové ID, volitelné portions a timeout | Převod odpovědi na model |
| PUT stejné cesty | hasSecondRise, delayMin, acknowledgeMeasurement | Odeslání deklarace, převod nového výsledku |

portions je **snědené množství v katalogové jednotce**, nikoli automaticky již vypočtený násobitel. Například při referenci 80 g znamená portions=40 množství 40 g; server odvodí násobitel 0,5. Klient číslo nepřevádí ani nevaliduje. Registrovaný serverový kontrakt přijímá množství >0 a ≤2000; další podmínky reference řeší server. Bez portions se výstup nesmí vydávat za přepočet na právě snědenou porci.

Volitelný timeout klient nastaví jako sendTimeout a receiveTimeout. Nenastavuje connectTimeout a sám nepředstavuje pevný celkový časový limit operace. Rušení, hlídání generace účtu a případné další čekání musí řešit volající.

PUT vždy odešle všechny tři klíče, včetně null:

~~~json
{
  "has_second_rise": null,
  "delay_min": null,
  "acknowledge_measurement": false
}
~~~

Tento syntetický příklad odvolává ruční vyjádření. false má jiný význam: uživatel výslovně popírá jev. Klient dovolí i kombinaci false a nenull delayMin; sám čas nemaže. Serverová vstupní validace omezuje zadané minuty na 20–300 včetně. Účinek potvrzení měření, přepis zdroje, commit a následnou tvorbu odpovědi rozebírá [API katalogu](../api/katalog-a-kategorie.md). PUT nebere portions a neprochází stejným doplněním TDD jako GET; výsledky proto nemusí mít shodný doplňkový kontext.

Síťová i typová chyba odpovědi se vrací volajícímu. Odpověď s data=null je naopak převedena na prázdný model, tedy detected=false, status=unknown a neznámá čísla. Toto kompatibilní chování není důkaz, že server skutečně vyhodnotil nepřítomnost jevu. Při chybě PUT nelze z klientské výjimky samotné odvodit, že se serverový zápis vůbec neprovedl.

## Význam datového modelu

| Pole modelu | Význam a jednotka | Chybějící údaj |
|---|---|---|
| detected | Výsledná přítomnost jevu po sladění | false |
| frequency | Text četnosti výsledku | null |
| avgSecondDose | Číslo odvozené z měřených druhých dávek, U | null |
| suggestedDelayMin | Výsledný čas v minutách; JSON suggested_notification_delay_min | null |
| source | declared / detected / both | null |
| status | Stav vztahu deklarace a měření | unknown |
| needsUserDecision | Zda server žádá nové vyjádření k rozporu | false |
| declared | Oddělené ruční vyjádření | null |
| measured | Oddělené měření, i když má ruční údaj přednost | null |
| transparency | Počty použitých a chybějících záznamů | Výchozí objekt |
| secondDoseBasis | Důvod vydání nebo skrytí čísla | null |
| avgSecondDosePerPortion | Průměr za jednu katalogovou porci, U | null |
| secondDosePortionMultiplier | Násobitel zadaného množství vůči referenci | null |
| secondDoseMeasuredPortionRange | Dvojice nejmenšího/největšího naměřeného poměru porce | null |
| secondDoseSampleCount | Počet vzorků druhé dávky | 0 |
| secondDoseUsualMax | Serverem dodané osobní maximum, U | null |
| secondDoseAboveUsualMax | Serverové upozornění na překročení maxima | false |
| secondDoseTddAvg | Průměrná denní dávka, U | null |
| secondDoseAboveTdd40 | Serverové upozornění ve vztahu k TDD | false |

Osobní maximum v dnešní serverové implementaci znamená nejvyšší použitou **surovou zaznamenanou druhou dávku**, nikoli maximum normalizované na právě zadanou porci. Mobilní komentář u pole tento význam popisuje nepřesně; rozhodující je [doložený výpočet](../medicina/druha-davka.md).

DeclaredSecondRise má nullable hasSecondRise, delayMin a source. Getter hasDeclaration testuje právě nenull hasSecondRise: false je stále vyjádření; samotný čas bez ano/ne jím není. MeasuredSecondRise má detected=false, nullable čas, dávku a text četnosti. Tyto objekty se při čtení neslučují zpět do výsledných hodnot.

SecondRiseTransparency nese protocolCount, protocolsWithSecondDose, protocolsNeeded, occurrencesNeeded, minProtocols a reason. Výchozí počty jsou 0, minProtocols=3. Jde o náhradní hodnoty modelu při chybějících polích; nepředstavují nový výpočet ani důkaz serverové konfigurace.

## Stav a důvod nejsou totéž

status má známé hodnoty unknown, declared_only, detected_only, agreement, conflict_timing a conflict_presence. isConflict rozpozná pouze poslední dvě. Nezávisí na needsUserDecision: rozpor může být stále zobrazený, i když ho uživatel již viděl a nemá se znovu rozhodovat.

secondDoseBasis popisuje číslo druhé dávky:

| Hodnota | Co s ní dělá vysvětlující helper |
|---|---|
| scaled_to_portion | Vysvětlí přepočet na porci nebo oporu v měřených dávkách |
| scaled_above_usual_max | Stejné hlavní vysvětlení; samostatné varování závisí na příznaku |
| unscaled_no_portion_context | Průměr bez přepočtu na porci |
| unscaled_no_catalog_portion | Chybějící podklad porce |
| unscaled_missing_protocol_portions | Chybějící podklad porce |
| unscaled_error | Nepovedený přepočet |
| hidden_out_of_measured_range | Skrytí, případně uvedení žádaného a naměřeného rozsahu |
| hidden_above_absolute_max | Skrytí pro vysoký přepočtený výsledek |
| hidden_below_minimum | Prakticky nulový přepočet |
| Neznámá hodnota nebo null | Bez vysvětlující věty |

isHidden a isUnscaled přijímají celé prefixy hidden_ a unscaled_. isScaled naopak povoluje pouze dva přesné známé řetězce. Budoucí hidden_future proto klasifikátor rozpozná jako skrytí, ale sentence pro něj zatím nezná text. Volající nesmí spoléhat na to, že každé rozpoznané skrytí nutně dostane větu.

## Jak vzniká vysvětlení čísla

SecondDoseExplainer.sentence dostává basis, počet vzorků, násobitel a rozsah měřených porcí. U obou scaled stavů vypíše pouze původ v naměřených dávkách, pokud násobitel chybí nebo se liší od 1 o méně než 0,005. Jinak vypíše přepočet a násobek. Počet vzorků doplní jen při hodnotě >0.

multiple vypíše přesná celá čísla bez desetinného místa, jiná čísla na jedno místo a přidá ×. O počtu míst rozhodne před zaokrouhlením: 1,04 se zobrazí jako 1,0×. units vypisuje dávky vždy na jedno desetinné místo. Žádná z těchto funkcí nepřepočítává uloženou dávku.

note skládá v tomto pořadí:

1. Hlavní větu podle basis.
2. Větu o osobním maximu, pouze je-li dávka nenull, příznak secondDoseAboveUsualMax=true a maximum nenull.
3. Větu o TDD, pouze je-li dávka nenull, příznak secondDoseAboveTdd40=true a TDD nenull.

Výsledné věty odděluje novým řádkem; bez vět vrátí null. Helper sám nepočítá 40% hranici, neověřuje detected, kladnost dávky nebo logický soulad příznaků. Při nekonzistentně přímo vytvořeném modelu proto může zopakovat serverový příznak i k nesmyslnému číslu. Správnost čísla a volbu jeho zobrazení musí zajistit předchozí vrstvy.

Texty této třídy jsou pevně české. Hlavní věty i obě dodatečné výstrahy nyní vykají; nepřepínají se s AppLocalizations. Skrytí mimo rozsah používá stejnou větu o velké porci i pro dolní stranu rozsahu. Dokumentace tato omezení neinterpretuje jako odborné doporučení.

## Typové kontroly a hranice odolnosti

Chybějící a null top-level pole zpravidla používají výchozí hodnoty. Neznámé klíče model ignoruje. Booleany a celá čísla se ale přímo přetypují: například řetězec „3“ pro dávku nebo desetinné číslo pro minuty vyvolá TypeError. Vnořený objekt nesprávného kontejnerového typu se považuje za nepřítomný; špatný typ uvnitř správné mapy už chybu vyvolá.

_range ověřuje pouze seznam délky 2 se dvěma číselnými prvky a převede je na double. Neověřuje pořadí, kladnost ani konečnost. Obrácená či záporná dvojice proto projde; syntetický přímý vstup s NaN/nekonečnem rovněž, což samo nedokládá jeho přenos standardním JSON. Přímý konstruktor může obejít i kontrolu délky; sentence pak na prázdném nenull rozsahu vyhodí StateError. Tyto hranice dokumentuje FIND-D3-376.

84 kontrol zahrnuje všechna známá basis, neznámé hodnoty, větvení textů, defaults, tri-state deklaraci, typové chyby, rozsahy, pořadí poznámek, cesty a těla GET/PUT, nastavení timeoutů a propagaci chyb. Neověřují nativní oznámení, síťové interceptory, dostupnost backendu ani zdravotní přínos pravidel.

[Celý detail jídla](detail-jidla.md) popisuje konkrétní UI volajícího: výběr zdroje a textu, editaci minut, přímé ukládání a chování při chybě.

[Společná odpověď kalkulačky](kalkulacka-mobilni-kontrakt.md) tento model vkládá jako delayedAbsorption; její další flagy a životnost popisuje samostatný kontrakt.

## Kontrola současných textů

Dne 22. října byl celý model znovu srovnán s přesně doloženým starším zdrojem. Liší se pouze vykáním dvou varovných vět; číselné podmínky, parsery, pořadí note a datová pole se nezměnily. Šest nových kontrol vykonalo původní textové helpery a jejich složení včetně podmínky nenull dávky. Výsledná věta nyní používá „vaše dosavadní druhá dávka“ a „Zvažte sám/sama“. Jde o popis implementovaného textu, nikoli nové medicínské doporučení. Původních 84 kontrol modelu a klienta zůstává samostatným starším dokladem; znovu se nepřičítá.
