# IOB časová osa, načtenost parametrů a informační upozornění

[Technická příručka](README.md) · [Všech 29 vlastních jednotek](../reference/mobile/iob-casova-osa-a-upozorneni.md) · [Výpočet mobilního IOB](iob-mobil.md) · [Serverová korekční upozornění](korekcni-upozorneni.md) · [Viditelnost a skrytí rad](../reference/mobile/korekcni-upozorneni-box.md)

Zbývající aktivní inzulin, serverová časová osa a informace o vhodnosti podkladů jsou různé vrstvy. Mobilní výpočet IOB má vlastní přijatý algoritmus. Tato kapitola vysvětluje čtyři další soubory: HTTP službu a bod serverové osy, poznámku k aktuálně nenačteným parametrům a lokální přípravu informačních upozornění N1–N3. Ani samotná položka upozornění, načtené parametry nebo úspěšná HTTP odpověď nepotvrzují klinickou správnost výpočtu.

## Serverová osa a její body

`IOBTimelineService.getTimeline(hours: 24)` provede GET `/api/v1/iob/timeline` a předá `hours` bez místní validace. Bounded serverový kontrakt omezuje parametr na 1–168 a řadí vlastní uživatelské body podle času vzestupně; mobilní služba pořadí odpovědi jen zachová. V hledaném `mobile/lib` nebyl nalezen aktivní caller getTimeline mimo jeho deklaraci. Přítomnost DTO a metody proto nedokládá dostupný mobilní graf ani automatickou aktualizaci obrazovky.

Každá položka odpovědi musí projít castem na `Map<String, dynamic>` a factory `IOBPoint.fromJson`. Ta očekává povinný textový `timestamp` a numerický `iob_value`. Čas parsuje a volá `toLocal`, číslo převede na `double`. Volitelné `cgm_value` je numerické nebo `null`, `active_doses` má typ `int?`; například JSON číslo dekódované jako `double` pro active_doses zde není tolerováno převodem. Konstruktor IOBPoint přijímá hotová final pole a sám čas nepřevádí. Factory ani konstruktor nehlídají konečnost, nezápornost, časovou posloupnost či aktuálnost bodu. CGM údaj se tu jednotkově nepřevádí a nemá vlastní kvalifikační flag.

Nulový `iobValue` je jiný údaj než chybějící volitelná CGM nebo počet dávek. Typovaná přítomnost hodnoty není potvrzení její spolehlivosti. Když chybí povinné pole, má jiný typ nebo selže datum, factory chybu propaguje. Celé načtení i materializace všech položek jsou uvnitř jednoho catch služby: chyba jednoho bodu vede k diagnostickému logu a celkovému novému `[]`. Služba nevrací částečně správný seznam ani samostatný chybový stav. Prázdný seznam tedy může znamenat prázdnou odpověď, `null` data nebo selhání.

## Požadavek na přepočet není dokončený výpočet

`triggerRecalculation` pošle POST `/api/v1/iob/recalculate`. Jen neprázdný `newDoseTimestamps` přidá jako `new_dose_timestamps`, každý čas přes `toUtc().toIso8601String()`. Neřadí, nededuplikuje a neodmítá budoucí časy. Prázdný nebo null seznam znamená prázdnou mapu požadavku. `triggerFullRecalculation` analogicky pošle `/api/v1/iob/recalculate-full`; volitelný `fromTimestamp` se převádí na UTC ISO a při null se vynechá. Přesné serverové historické okno patří [přijatému IOB kontraktu](../medicina/iob.md); klientské slovo full není neomezená garance všech bodů historie.

Oba vlastní status callbacky přijímají nenull HTTP kódy 200–299, nejen komentované 200 a 202. Po normálním návratu Dio se čte nullable String `data.status` jen kvůli logu a vrací se `true`. Žádná kontrola `started`, `queued` nebo `already_running` neprobíhá. Chybějící nebo null status se změní na prázdný řetězec a může vést k true; špatný typ statusu nebo jiná chyba uvnitř try vede k logu a false. `true` je průchod žádosti, nikoli důkaz dokončení nebo úspěchu background práce. Třída nevrací job ID, nečeká na nové body a nemá vlastní polling nebo mutex. Komentář o mutexu se nesmí přepsat na klientský zámek, který v těle není.

Po NFC skenu s novými záznamy i po úspěšném vrácení prostřiku skuteční callery spouštějí sync a inkrementální recalc bez čekání na jejich dokončení. Při importu nového pera s novými dávkami caller podobně žádá full bez fromTimestamp. Jejich `.then` návratovou bool hodnotu nevyhodnocuje; onError callback neodhaluje situaci, kterou služba už převedla na false. Není zde zaručeno, že sync skončí před recalc nebo že server v té chvíli uvidí všechny nové dávky. Jde o vymezení zdrojového pořadí, nikoli pozorovaný provozní incident.

HTTP klient je injektované Dio z ApiClient. Vnější klient nese základní adresu, timeouty a interceptory. Služba sama nepřidává účet, serverový generation guard, vlastní cache, retry, timeout nebo rušení při změně účtu. Dokumentace tím neprohlašuje chybu izolace; jen nepřisuzuje této malé třídě ochrany vlastněné jinou vrstvou.

## Poznámka k parametrům IOB

`IobParametryNenacteneNote` je malá textová poznámka. Nasazuje ji karta dávky ve dvou větvích a stránka samostatné korekce. Přes `ValueListenableBuilder<int>` poslouchá čítač `IobCalculator.zmenaParametru`, ale podmínku čte z aktuálního `parametryNactene`. Tento getter znamená `_aktivni != null` v daném isolate. Je to současný stav, ne historické tvrzení, že parametry nebyly nikdy v minulosti načtené.

Načtená platná cache aktivního účtu může stav nastavit; reset při úklidu ho může vrátit na nenačtený. Poznámka tedy není přímá kontrola dostupnosti sítě, stáří CGM nebo čerstvosti posledního HTTP požadavku. Při načtených parametrech vrací `SizedBox.shrink()`. Jinak zobrazí ikonu cloud_off a lokalizovaný text; bez lokalizací má stejnou českou zálohu: „Parametry aktivního inzulinu nejsou načtené ze serveru — počítá se s dřívějšími hodnotami.“

Vzhled používá `DT.warn`, ikonu 14, mezeru 6, text velikosti 12 a horní odsazení 6. Jsou to zdrojové prezentační hodnoty, nikoli měření kontrastu nebo telefonní prohlídka. Widget nemá tlačítko, retry, notifikaci ani timer. Nic neblokuje, nenačítá parametry a nepočítá IOB. Životní cyklus listeneru spravuje Flutter builder, ne ruční odběr této stateless třídy. Parametr key slouží identitě widgetu; const konstrukce nezastaví pozdější rebuild. Výpočet a správa parametrů zůstávají v [samostatné příručce](iob-mobil.md).

## Lokální informační položky N1–N3

`UpozorneniKorekce` nese enum kód, nullable čas jídla a nullable IOB pro text. Kódový getter vrací `N1`, `N2` nebo `N3`, nikoli lokalizovanou radu. Konstruktor sám nevynucuje závislost kódu a polí. Parser z objektu Map přijímá pouze známé uppercase kódy; N1 vyžaduje parseovatelný text `jidlo_v`, N3 numerické `iob_u`. Nepřebírá serverové pole `text`, nekontroluje znovu prahy a neověřuje konečnost IOB. API caller mapuje seznam a přes `whereType` odstraní null výsledky parseru. DateTime rady se zde nepřevádí explicitně na local, na rozdíl od IOBPoint factory.

Rovnost a hash jsou odvozené od kódu, času a IOB hodnoty. Nemají toleranci pro odlišná čísla ani vlastní pravidlo klinické ekvivalence. Hash není trvalý nebo kryptografický identifikátor. `toString` je diagnostická reprezentace a přímo vypíše čas i hodnotu; není maskovaný export ani text rady pro uživatele.

<a id="calc-correction-information-warnings-mobile"></a>
### Mobilní návaznost existujícího pravidla

**`CALC-CORRECTION-INFORMATION-WARNINGS` — mobilní zdrojová vazba.** Nové ID pro již přijaté N1–N3 nevzniká. Tato část doplňuje vlastní Dart producent, nikoli nový přezkum serverového těla nebo vykonaný test shody obou implementací.

`upozorneniKorekce` vyžaduje konečné CGM a cíl a přísně `cgm > korekcniCil`; jinak vrátí prázdno. Pak nezávisle přidá:

| Pořadí | Kód | Doslovná místní podmínka | Doprovodná data |
| --- | --- | --- | --- |
| 1 | `N2` | Konečná rychlost přísně menší než −0.03 mmol/l/min. | Bez potřebného času nebo IOB. |
| 2 | `N1` | Nenull čas jídla a jeho věk 30–180 min včetně, počítaný z mikrosekundového rozdílu. | Původní čas jídla. |
| 3 | `N3` | Konečný předaný IOB nejméně 0.5 U. | IOB pro text zaokrouhlené pomocníkem. |

Podmínky se nevylučují; seznam má 0–3 položky v pořadí N2, N1, N3. Chybějící údaj potlačí danou větev a není známou nulou. Samotná funkce neověřuje čerstvost CGM, kladnou korekční složku, podání bolusu k jídlu nebo UI vypínač. Výstup nemění dávku, IOB, cíl ani alarmy. Přesné prahy a texty jsou implementovaná projektová heuristika; tato zdrojová dokumentace je nevydává za odbornou normu nebo novou radu k léčbě.

`zaokrouhliIobProText` používá `(iob * 10 + 0.5).floorToDouble() / 10`. Jde o textovou hodnotu, nikoli krok pera nebo přepis modelového IOB. Pro běžný kladný vstup N3 například ručně odvozené 1.25 U vede na 1.3 U. Záporné −1.25 ale vede na −1.2, takže to není obecné zaokrouhlení půlek od nuly. Samostatný helper nemá vlastní finite nebo rozsahový guard. Dart `floorToDouble` na rozdíl od celočíselného `floor` nevyhazuje UnsupportedError jen kvůli nefinite hodnotě; vrací ji. Výsledek po aritmetickém overflow není znovu ověřený. Žádná taková situace se zde nevykonávala.

<a id="calc-correction-warning-target"></a>
### Příprava korekčního cíle

**`CALC-CORRECTION-WARNING-TARGET`.** Lokální helper `korekcniCilProUpozorneni` připravuje cíl pro právě popsanou informační funkci. Pokud je profilový cíl nenull a konečný, použije `(profil * 10).roundToDouble() / 10`. Jinak vrátí `(((targetLow + targetHigh) / 2) * 10).roundToDouble() / 10`. Vstupy jsou v projektovém kanonickém mmol/l, helper sám jednotky nepřevádí a hodnotu neukládá.

Toto pravidlo je odlišné od starého [heuristického opravení uložené jednotky](mistni-nastaveni.md), které řeší hodnoty nad 20 jako možné mg/dL. Je také odlišné od vlastního výpočtu dávky a od již připraveného cíle, jejž přijímá pravidlo N1–N3. Nevzniká změna algoritmu aplikace, pouze doplnění dosud nepopsané vlastní přípravné logiky.

Helper nehlídá kladnost profilového cíle ani pořadí, rozsah a konečnost fallback mezí. Finite 0 nebo záporný profil může být vybraný; fallback či násobení může dát nonfinite výsledek. `roundToDouble` používá Dart pravidlo půlek od nuly a nefinite hodnotu propouští. Základní finite bránu má až následný producent upozornění. Tato volba proto sama nepotvrzuje vhodný léčebný cíl.

`posledniJidloDo` pouze vybere maximum z předaných časů, které nejsou po explicitním `now`. Rovnost s now je přípustná; prázdný nebo jen budoucí vstup vrátí null. Helper nezná entity, smazání, účet nebo server; nesmazaná jídla vybírá caller. Vstup neřadí a čas nepřevádí do jiného pásma.

## Skutečný dashboard a serverová cesta

Dashboard před voláním lokálního producentu pustí CGM jen při nenull hodnotě, `!isDataStale` a stáří podle `now.difference(timestamp).inSeconds <= 15 * 60`. Nemá v této bounded podmínce další spodní mez pro budoucí timestamp. Připraví cíl z profilu/rozmezí, vezme rychlost ze stavu, před výběrem posledního času vyřadí `isDeleted` z recentMeals a předá hotový state.iob. Čas `now` dodává caller při build; vlastní utility nemají timer. Z toho nelze odvodit neomezenou úplnost historie, nezávislé potvrzení živosti měření nebo nový výpočet trendu.

Box následně samostatně zohlední nastavení a paměť skrytí. Při skryté IOB kartě má dashboard jiný skutečný placement boxu. Na kartě návrhu se serverová pole zobrazují jinou cestou a kladnou korekční složku kontroluje její caller. [Serverové podmínky](korekcni-upozorneni.md) a [stav skrytých rad](../reference/mobile/korekcni-upozorneni-box.md) mají vlastní přijaté rozsahy; výpočet jejich vstupů není nový důkaz paritního průchodu mobil/server.

## Ručně odvozené příklady a meze ověření

Všechna očekávání jsou **NOT_EXECUTED**:

- Při CGM nad cílem, rychlosti přesně −0.03, jídle před 30 min a IOB 0.5 U vzniknou N1 a N3; N2 potřebuje přísně menší rychlost. Přesně 180 min stále patří do N1.
- Při neznámém cíli lokální producent neukáže žádnou položku. To není tvrzení o známé nulové dávce nebo nepřítomnosti rizika.
- Finite profil 5.2 má přednost před mezemi 4/8; při null profilu fallback dává střed 6.0. Žádná z hodnot zde není léčebným doporučením.
- Jediný vadný bod serverové osy vede k celkovému `[]`; běžné true z recalc žádosti zase neznamená, že je osa přepočtená.
- Reset parametrů na nenačtené může poznámku znovu zobrazit i po dřívějším úspěšném načtení. Skrytí po načtení cache není důkazem aktuálně dostupné sítě.

Každá [individuální karta](../reference/mobile/iob-casova-osa-a-upozorneni.md) má vlastní konkrétní scénář; přípravné pravidlo cíle má i hranice pro null, nefinite a nulový profil. Přezkum je zdrojový. Nebyl spuštěn HTTP požadavek, výpočet IOB, aplikace, test, SQL/DB, zařízení ani render. Historická projektová tvrzení o osobních datech nebo společném fixture ve zdrojovém komentáři nejsou vydávána za nové měření, paritní test či klinické schválení. Chronologie vydání a doklady instalace jsou samostatné důkazy, nikoli otestování každé popsané větve.
