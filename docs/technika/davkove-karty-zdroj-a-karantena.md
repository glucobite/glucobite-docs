# Kontext dávkové karty: zdroj glykémie a karanténa

[Rozcestník techniky](README.md) · [Úplná individuální reference](../reference/mobile/davkove-karty-zdroj-a-karantena.md) · [Návod k jídlu](../uzivatel/jidlo-a-navrh.md#zdroj-glykemie-a-davky-v-karantene) · [Korekce](../uzivatel/korekce.md#zdroj-glykemie-a-davky-v-karantene)

Karta již dostala glykémii, čas a režim použitého měření od kalkulačky. Nový zdrojový řádek pouze dohledá popisek tohoto měření v místní databázi. Samostatný karanténní řádek upozorní, že IOB nemusí obsahovat vybrané dávky od jiného serveru. Ani jeden widget nepředává novou hodnotu do dávkového výpočtu, dávku neupravuje a nerozhoduje o přenosu karantény. Způsob přijetí a skutečného zápisu dávky zůstává popsaný v navázaných návodech.

## Kde se prvky používají

`_Navrh.build` na stránce Korekce vkládá zdrojový řádek pro `state.cgmTimestamp` a `state.zGlukometru` a karanténní varování vedle stávajícího upozornění pera. `MealInsightCard` má zdrojový řádek v běžném návrhu `_buildReady` a v `_buildNoDataDisclaimer` (řádky 565 a 1706). Karanténu vkládá v obou těchto větvích a dále v `_buildEatCarbs`, `_buildGlukometrKonflikt`, `_buildStaleCgm`, `_buildIobUnsynced` a `_buildNoData` (574, 1713, 2525, 2683, 2800, 2905 a 3001). Neznamená to, že zdrojový řádek je ve všech těchto větvích: jejich přítomnost je různá.

Konkrétní vložení obou IOB upozornění do konfliktu měření je již přijaté jako MD-6 v [mobilních ochranách](mobilni-ochrany-r1-md.md). Zde je individuálně popsán samotný widget; dřívější popis ani jeho kontroly se tu neopakují.

<a id="calc-dose-card-context-gates"></a>
## Rozhodovací podmínky zobrazení

**Karta `CALC-DOSE-CARD-CONTEXT-GATES`.** Jde o vlastní implementační kontrakt zobrazení a časování, nikoli o nový výpočet dávky nebo IOB. Dvojice UI karet `UI-DOSE-CARD-GLUCOSE-SOURCE` a `UI-DOSE-CARD-QUARANTINE-IOB` na něj odkazuje.

| Vstup nebo situace | Skutečný výsledek |
|---|---|
| Karanténní počet `null` / `0` | Řádek skrytý; null je ještě čekání, nula je vrácené číslo |
| Libovolný karanténní počet `< 0` | Neznámý počet, nikoli nula |
| Karanténní počet `> 0` | Žlutý text s počtem a oknem 6 h |
| Karanténní loader po 3 s ještě nic nevrátil | UI přejde na nevíme; pozdější výsledek jej může nahradit |
| `AppDatabase` není registrována | Výchozí karanténní loader vrátí 0; tento zvláštní případ tedy varování neukáže |
| Výjimka karanténního loaderu | -1 a neznámý stav |
| Zdrojové čtení ještě běží | Řádek zatím skrytý; po 3 s nevíme |
| Aktuální zdrojové čtení doběhne později | Výsledek nahradí timeout; odpověď staré generace se odmítne |
| Přesně jedna logická skupina zdroje | Jeden reprezentativní raw kód a odpovídající popisek |
| Žádná skupina nebo chyba DAO | Nevíme; chybějící DAO vrací prázdný seznam |
| Více než jedna skupina | Seřazené názvy a vysvětlení, že původ hodnoty není jednoznačný |
| Známý kód Syai + aktivní flag varování | Výstražná ikona a text o neověřeném odesílateli |
| Chybějící lokalizační kontext | Oba konečné widgety vrátí prázdno, i kdyby měly neznámý stav |

Tři sekundy jsou pouze doba, po kterou může být řádek prázdný. Timer nezruší Future a nemění dostupnost samotného dávkového návrhu. Šest hodin je sdílená softwarová konstanta `kIobWarningWindow` z `pen_unknown_dose_store.dart:32`. Výběr karanténních dávek a jeho přesná hranice jsou vlastnictvím [místní databáze](../reference/mobile/mistni-databaze.md#symbol-168f69a5d310bda1); nejde o klinické potvrzení univerzální doby účinku inzulinu. Widget pouze použije vrácený počet.

Viditelný text „z posledních 6 h“ není přesným vymezením uzavřeného časového intervalu: DB metoda má dolní mez včetně a neobsahuje horní mez nynějšího času. Proto i dávka s budoucím timestampem může zvýšit zobrazený počet. Dotaz sám staré řádky nemaže a nevykonává časový úklid karantény. Přesný výběr typů a nečitelných dat vysvětluje navázaná [funkce příslušnosti k IOB](../reference/mobile/mistni-databaze.md#symbol-69a3f9c8d5095d86); widget tyto filtry znovu neimplementuje.

## Přesné dohledání zdroje

Výchozí lookup volá `GlucoseReadingDao.getByTimeRange(from: casMereni, to: casMereni)`. DAO vylučuje smazané řádky a obě meze porovnává včetně. V tomto widgetu není hledání nejbližšího času, tolerance sekundy ani porovnání číselné hodnoty glykémie. Proto několik řádků ve stejném uloženém čase nemusí jednoznačně určit původ již zobrazeného čísla.

Pro režim glukometru projde pouze `source == manual`; tento filtr sám nevylučuje kalibrační flag. V režimu CGM se vynechá `manual` a všechny kalibrační řádky. Zbývající raw kódy se seřadí abecedně a sloučí podle `CgmSourceRegistry.forSourceValue(kod).id`; neznámý kód je klíčem sám sobě. První kód ve skupině zůstane reprezentantem. Například `libre_api` a `libre_ble` patří ke stejnému registrovému id Libre. Jde o logickou položku registru; algoritmus neověřuje sériové číslo nebo fyzickou totožnost dvou senzorů.

Registr v připnutém zdroji pojmenovává Libre, Dexcom a Syai. Historický kód `juggluco_bridge` stále mapuje na Libre; tato prezentační vazba nedokládá obnovené odesílání zrušeného mostu. Neznámý neprázdný kód, který po seskupení zůstane reprezentantem a je předán textovému řádku, se uvede doslova. Klíče skupin sdílejí jeden prostor: například neznámý raw kód `libre_linkup` se střetne s registrovým id pro `libre_api`; po seřazení zůstane jediná skupina reprezentovaná `libre_api`. Nejde tedy o záruku, že každý neznámý kód dostane vlastní skupinu nebo se vykreslí. `null` nebo prázdný kód vede na nevíme, nikoli na odhad známé značky.

## Přesné české texty

| Stav | Text z české lokalizace |
|---|---|
| Známý senzor | Zdroj glykémie: {zdroj} |
| Glukometr | Zdroj glykémie: ruční měření (glukometr) |
| Neznámý raw kód | Zdroj glykémie: neznámý zdroj ({kod}) |
| Nedohledaný zdroj | Zdroj glykémie: nevíme — hodnotu se v telefonu nepodařilo dohledat |
| Více logických zdrojů | Zdroj glykémie: ve stejném čase víc zdrojů ({zdroje}) — nevíme, ze kterého je hodnota výše |
| Syai s aktivním varováním | Zdroj glykémie: Syai (neověřený odesílatel) |
| Kladný karanténní počet | Z jiného serveru čekají na potvrzení dávky z posledních {hodiny} h ({count}) — IOB je neobsahuje, aktivní inzulin proto může být vyšší. Rozhodněte o nich v Nastavení. |
| Neznámý karanténní počet | Nevíme, zda z jiného serveru nečekají na potvrzení dávky z posledních {hodiny} h (nepodařilo se to přečíst) — aktivní inzulin proto může být vyšší, než ukazuje IOB. |

Dosazované `hodiny` jsou nyní 6; počítanou podmínku dodává DB. Textové komponenty samy neprovádějí export, přenos, přiřazení k účtu ani mazání. Tyto akce mají [samostatný technický průchod](neodeslane-prenos.md).

## Varování Syai a životní cyklus

Textový řádek přijímá explicitní `svitiVarovani`. Je-li null, čte a reloaduje SharedPreferences a použije `SyaiVarovaniStav.svitiVarovani`: Syai musí být zapnuté a uložený stav musí odpovídat varování. Neprovádí nové ověření odesílatele. Při chybě zachová dosavadní `_sviti`, na první cestě false. Přechod z explicitního flagu na null vyvolá nové čtení; samotné null→null nikoli. Nemá listener ani generation guard prefs čtení, takže nelze slibovat okamžitou synchronizaci se všemi změnami nastavení.

Resolver má vlastní čítač dotazů: po změně času nebo režimu měření zahájí nový dotaz a odmítá starší odpovědi. Samotná změna injektovaného loaderu nový dotaz nezahájí. Tato ochrana není kontrolou identity přihlášeného účtu. Karanténní widget načítá jednou při initState a žádný stream ani periodickou obnovu neobsahuje. Zrušení timerů při dispose neruší probíhající Future; následné změny UI hlídá mounted.

## Rozsah důkazů

Oba widgetové soubory byly přečteny celé včetně osmi anonymních call-site rolí. DAO, registr, stav Syai, okno pera, AppDb počet a uvedená místa vložení byly přečteny pouze v konkrétních závislých rozsazích. Žádný běh aplikace, DB, testu nebo zařízení nebyl proveden a tato dokumentace nepřipisuje závislostem nové celkové ověření. [Individuální reference](../reference/mobile/davkove-karty-zdroj-a-karantena.md) rozlišuje každý vstup, default, chybu a životní cyklus.
