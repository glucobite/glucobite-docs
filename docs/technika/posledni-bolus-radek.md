# Poslední bolus pod IOB: zdroj, čas a hranice zobrazení

[Reference všech jednotek](../reference/mobile/posledni-bolus-radek.md) · [Přehled](../uzivatel/prehled.md) · [Korekce](../uzivatel/korekce.md) · [Místní dávky](inzulinove-davky-dao.md)

Řádek **Poslední bolus před …** doplňuje časový kontext k aktivnímu inzulinu. Ukazuje čas nalezeného záznamu rychlého inzulinu v telefonu. Nezobrazuje jeho množství, nepotvrzuje skutečné podání a nepočítá IOB ani další dávku. Klepnutí nemá vlastní akci. Jde o popis současného zdroje; nasazení do konkrétního telefonu se z něj neodvozuje.

## Kde je řádek připojený

| Místo | Podmínka rodiče a umístění |
|---|---|
| Přehled | V `_IobCard` pod číslem IOB, vpravo. Při skrytí IOB mizí s kartou; zvláštní rodič může kartu obnovit při svém varování o neznámé dávce. Samotný řádek toto varování nevyhodnocuje. |
| Návrh k jídlu | V běžném `BolusCalcReady` a také ve větvi `_buildNoDataDisclaimer`, pokud chybí samotný návrh a zdroje MIDI/ICR. Neznamená to zobrazení ve všech stavech bez dat nebo při načítání. |
| Korekce | Ve výsledkovém `_Navrh` pro `BolusCalcReady`; nevkládá se tím do ostatních stavů „nevím“, načítání nebo hypo. |

Neexistuje vlastní přepínač tohoto řádku ani podmínka, že IOB musí být větší než nula. Jeho přítomnost závisí na rodiči a vlastním načtení. `main_scaffold` jej přímo nevkládá. Jednotlivé instance mají vlastní odběr a časovač.

## Odkud přijde poslední čas

`injection.dart` registruje singleton `InsulinDoseDao` nad místní `AppDatabase`. Výchozí řádek z něj odebírá `watchPosledniRychleDavky(limit: 5)`; není to HTTP dotaz na server ani čtení hodinek. Reaktivní dotaz v `mobile/lib/data/local/dao/insulin_dose_dao.dart:849–860` vybere nesmazané řádky bez prostřiku, s přesným typem `rapid`, seřadí je sestupně podle času a vezme nejvýše pět.

Poté `casPoslednihoBolusu` prochází předaný seznam v jeho pořadí. Znovu vyřadí smazané, prostřiky a jiný typ a přeskočí čas po aktuálním `ted`. Vrátí první vyhovující čas; přesná rovnost s `ted` vyhovuje. Vlastní helper seznam netřídí. Dodaný alternativní zdroj proto musí správné pořadí zajistit sám.

Filtr nekontroluje kladnost `amount`, původ, sync status ani farmakologické okno účinku. I existující řádek s množstvím 0 může svým časem vyhovět. Stáří záznamu proto není stejná veličina jako množství zbývajícího IOB. Záznam čekající na synchronizaci může být v telefonu vidět, i když jej server ještě nezná; chybějící místní řádek se zde ze serveru nedohledává.

**Limit pěti řádků se uplatní před vyloučením budoucnosti.** Pět budoucích řádků může vytěsnit šestou, starší platnou dávku. Výsledné „v telefonu není záznam“ pak znamená, že řádek v omezeném vstupu nenašel kandidáta; neprokazuje nepřítomnost dávky v celé místní databázi nebo skutečném životě. Mobilní a serverový výběr mohou mít podobný záměr, ale tato cesta nezaručuje shodu s údajem Garminu.

Dotaz nefiltruje `userId` nebo server a widget nekontroluje generaci účtu. Oddělení místních dat se opírá o vnější životní cyklus aplikace: přečtený kontext `_reconcileAccount` při vyhodnocené změně účtu/serveru volá `wipeAllHealthData`, které maže i tabulku dávek. Tento omezený doklad není provedeným testem přepnutí účtu, důkazem správnosti každé cesty ani zjištěním skutečného úniku. Podrobnosti vlastnictví popisuje [místní DAO](inzulinove-davky-dao.md#vlastnictví-a-identita).

## Jak se čas převádí na text

`ted` je výchozí `DateTime.now`; řádek nepoužívá nastavení pacientského pásma ani nepřevádí čas na kalendářní datum. Počítá rozdíl okamžiků `ted.difference(cas).inSeconds`. U nezáporného stáří se převody na minuty, hodiny a dny zkracují na celé jednotky.

| Stáří | Český text nebo princip |
|---|---|
| 0 až 59 sekund | **Poslední bolus: právě teď** |
| 60 až 3 599 sekund | **Poslední bolus před M min** |
| 3 600 až 86 399 sekund | **Poslední bolus před H h M min**, včetně zbytku 0 min |
| Od 86 400 sekund | **Poslední bolus před … dnem/dny**, počet celých uplynulých 24hodinových úseků |
| Chybějící čas | **Poslední bolus: nevíme — v telefonu není záznam rychlého inzulinu** |

Není zde horní mez stáří. Den znamená uplynulých 24 hodin, nikoli překročení půlnoci; nelze z něj číst absolutní den nebo místní čas podání. Češtinu, angličtinu nebo slovenštinu volí lokalizace aplikace. Nesprávně nastavené či posunuté systémové hodiny mohou ovlivnit zobrazený rozdíl; řádek je sám neopravuje. Z tohoto čtení nelze odvozovat, že pouhá změna názvu nebo offsetu časového pásma nutně změní uplynulé stáří stejných okamžiků. Samotný formatter by budoucí čas zařadil do „právě teď“; běžný caller jej proto nejprve vyloučí výběrovým helperem.

## Načítání, chyba a obnova

| Stav | Co je vidět a co se děje |
|---|---|
| `nacita` | Prázdný `SizedBox`, dokud nepřijde první emise. Bez vlastního timeoutu. |
| `bezDb` | Prázdno, jestliže při přihlášení nebyl registrovaný DAO a nebyl dodaný zdroj. Pozdější registrace sama nový pokus nevyvolá. |
| `data` | Výběr z posledního listu a text. Prázdný list vede na „nevíme“, nikoli na 0 minut. |
| `chyba` | **Poslední bolus: nevíme — záznamy dávek nejde načíst**. Stará data se v této větvi jako platný čas neponechají na obrazovce. |
| Chybějící lokalizace | Prázdno bez ohledu na dávkový stav. |

Získání streamu je v `try`; rozpoznaná chyba se zaloguje a přepne na `chyba`. Samotné `stream.listen` je až za touto hranicí a jeho případná synchronní výjimka není obecně zachycená. Chybová emise také loguje a pro živý State přepne stav; případná pozdější datová emise může znovu zobrazit data. Není zde `onDone`, retry tlačítko ani automatické nové přihlášení po dokončení streamu. Poslední list se uchovává jako reference bez kopie.

Minutový `Timer.periodic` pouze požádá o překreslení, pokud je State připojený a ve stavu `data`. Nespouští SQL nebo synchronizaci a neřeší chybu či nekonečné načítání. Není zarovnaný na hranici uplynulé minuty a neobsahuje vlastní obnovu při návratu aplikace z pozadí. Změna `zdroj` u stejného State odběr nezmění, protože chybí `didUpdateWidget`; aktuální továrna času a styl se čtou při build. `dispose` ruší timer i subscription, na Future zrušení odběru nečeká a jeho chybu samostatně nezachytává.

Výchozí vzhled je drobný text `DT.font(fontSize: 11.5, color: DT.text3)`. Zarovnání a styl mohou zadat rodiče. Žádná z těchto operací nezapisuje dávku, nemění dávkovou matematiku ani alarmy. Všechny hraniční příklady tohoto bloku jsou ruční očekávání **NOT_EXECUTED**; aplikace, DB, telefon a přístupnost nebyly v tomto přezkumu spuštěny.
