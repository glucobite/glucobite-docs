# Oprava a smazání ruční glykémie v historii

[Technická příručka](README.md) · [Přesná rozhraní](../reference/mobile/rucni-glykemie-historie-editor.md) · [Uživatelský postup](../uzivatel/rucni-glykemie-v-deniku.md)

Ruční řádek v historii má nabídku **Upravit hodnotu** a **Smazat**. Obě gesta dlaždice vedou na stejnou nabídku. Její viditelnost, lokální výsledek DAO a přenos na server jsou oddělené skutečnosti. Číslo na dlaždici se formátuje na jedno desetinné místo s pevným mmol/L; barva ikony pochází z tématu a není samostatnou kontrolou glykémie.

## Výběr akce a předání výsledku

`_RecordTile.build` vytváří dlaždici pro `RecordType.manualGlucose` z `item.manualGlucose!`. Předaný callback `onZmeneno` požádá Cubit o načtení dat a zavolá `_spustitSyncNaPozadi`; v těle obě volání neawaituje. To není potvrzení dokončeného reloadu ani serverového zápisu. Ostatní typy záznamů a celý Cubit se zde nově nerevidují.

Samotná dlaždice neschovává nabídku podle `syncStatus` a uvnitř těchto akcí nemá nový source filtr. Aktuální [DAO podmínka upravitelnosti](../reference/mobile/rucni-glykemie-dao-zmeny.md#symbol-a0917edc80c07de4) vyžaduje `manual`, `isCalibration=false` a `isDeleted=false`. Nezahrnuje podmínku serverového ID, synchronizačního stavu, času, vlastníka ani fyziologické platnosti. Tato smlouva je převzatý vymezený kontext, nikoli nové spuštění SQL.

Nabídka vrací pouze lokální token `upravit` nebo `smazat`. Po jejím zavření rodič kontroluje mounted. Null či jiná volba nemění měření. Neregistrované DAO vede v editaci i mazání k časnému návratu bez nové vlastní zprávy. Tlačítka neprovádějí mutaci sama a nabídka nemá vlastní lock ani busy stav.

## Editor a jeho stav

Editor dostane `String puvodni` z formátování dosavadní hodnoty. Vlastní State drží `late final TextEditingController` a `_chyba=false`. Při likvidaci nejprve uvolní controller, potom volá `super.dispose`. Nemá `didUpdateWidget` pro změnu seed textu ani `onChanged`, který by chybu automaticky resetoval při psaní.

Pole má desetinnou klávesnici a suffix mmol/L. Klávesnice není validační algoritmus. Enter i tlačítko **Uložit** vedou na stejnou metodu `_ulozit`, která čte controller. Neplatný běžný vstup nastaví `_chyba=true` a ponechá dialog otevřený. Chyba je podmíněně zobrazená; tlačítko Uložit není v tomto těle při chybě vypínáno. Při platném čísle dialog pouze vrátí `double` přes `Navigator.pop`; DAO se volá až v rodiči. Zrušení vrací null a končí před mutací.

<a id="pravidlo-vstupni-hodnoty"></a>
## Pravidlo vstupní hodnoty editoru

Technické pravidlo `CALC-HISTORY-MANUAL-GLUCOSE-EDIT-VALUE` vlastní funkce `hodnotaRucniGlykemieZTextu`:

1. Ořízne okolní mezery a nahradí všechny čárky tečkami.
2. Zkusí převod `double.tryParse`; prázdný, nečitelný nebo nekonečný/NaN výsledek odmítne.
3. Zaokrouhlí `(v * 10).round() / 10` na jednu desetinu.
4. Teprve zaokrouhlené číslo porovná s uzavřeným rozmezím 1,0–25,0.

Mez tedy patří výsledku po zaokrouhlení. Syntetické `0.96` může skončit jako 1,0 a `25.04` jako 25,0. To jsou neprovedená zdrojová očekávání, nikoli výsledky parserového testu. Desetinná hranice editoru je vlastní softwarová vstupní politika a není léčebným cílem. Odlišná serverová validace ručního PATCH má vlastní smlouvu; přesné backendové kroky jsou [popsány samostatně](rucni-glykemie-server.md).

Pomocník není univerzální funkcí „neplatný text vždy vrátí null“. Kontrola konečnosti se provede před násobením. Velké konečné `v` může mít nekonečné `v*10`; primární deklarace [Dart `round()`](https://api.dart.dev/dart-core/double/round.html) pro nekonečný receiver uvádí `UnsupportedError`. Range kontrola je až potom a vlastní catch/recheck chybí. Tato statická mez je otevřený nález `FIND-HISTORY-MANUAL-GLUCOSE-EDIT-ROUND-OVERFLOW`; skutečný pád ani parserový běh nebyly pozorovány. Místní SDK text není důkazem SDK konkrétního telefonu.

## Místní změna, zpráva a synchronizace

Po návratu čísla a mounted kontrole editace awaituje `dao.upravitRucni(localUuid:reading.localUuid,hodnota:hodnota)`. Nový čas měření tento UI editor nezadává. DAO má vlastní metadata změny. Po await se znovu kontroluje mounted, helper `_snack` se pokusí zobrazit výsledek a při `ok` se zavolá `onZmeneno?.call()`.

Potvrzení smazání ukazuje hodnotu a čas v lokálním pásmu, krátkém datovém formátu a výslovně 24hodinovém čase. Obsahuje lokalizované upozornění o zpětném nepřepočtu dřívějších návrhů; samotný tento text není novou kontrolou kalkulací. Pouze výsledek přesně true a mounted dovolí `dao.smazatRucni(reading.localUuid)`. Zbytek větve používá stejné mounted/zpráva/callback pořadí.

Převzatá DAO smlouva vrací bool podle místně dotčených řádků. Úprava odmítnutého záznamu může zvolit `pending`, ostatní změny `pending_update`. Mazání odmítnutého záznamu může zvolit `synced`, ostatní `deleted`. Není tedy správné vyvozovat jednotný serverový stav z jediného úspěšného dialogu. [Transportní pravidla](../reference/mobile/synchronizacni-sluzba.md) zůstávají samostatná; žádný HTTP požadavek se zde neprovedl.

Zprávy **Hodnota upravena** a **Ruční glykémie smazána** vznikají podle místního bool. Není-li po await kontext připojený, potlačí se zpráva i callback, nikoli již provedená DAO změna. `_snack` navíc používá nullable `ScaffoldMessenger.maybeOf`, takže samotné mounted nezaručuje viditelnou zprávu. Chyby dialogu, parseru, DAO nebo callbacku se v těchto nových metodách obecně nezachytávají.

## Rozsah a historická informace

Současný tok nahrazuje původní čistě informační gesto. Historická metoda `_info` se nepřejmenovává na `_nabidka` ani se na ni nepřevádí stará identita. Její původní review a zdrojová epocha zůstávají v historii; nová nabídka má vlastní deklaraci a karty.

Tento výklad není novou kontrolou celého Deníku, ostatních editorů, datových filtrů, velkých synchronizačních těl, instalovaného APK, DB nebo telefonu. Příklady a UI očekávání jsou NOT_EXECUTED; screenshot ani skutečný widget render nevznikl.
