# Jak průvodce zaznamenává životnost senzoru

[Reference všech 34 deklarací](../reference/mobile/pruvodce-zivotnosti-senzoru.md)

Krok s ID `sensor_lifetime` je nepovinný a v registru v2 leží mezi prahy a katalogem léčby. Zděděné showFor jej neschovává. Místo toho BlocBuilder sleduje přesnou změnu `WizardState.sensorType`: prázdný text nebo přesně `none` zobrazí poznámku o pozdějším připojení, ostatní texty stavový formulář. UI podmínka neprovádí trim ani lowercase; skutečný rodinný helper služby má vlastní normalizaci. Nejde o kontrolu fyzicky připojeného senzoru nebo jeho čerstvých dat.

## Výchozí hodnoty a existující záznam

Nový State začne časem DateTime.now, defaultem délky podle služby, loading=true a ostatními flagy false. Tabulka aplikace má pro `libre2` 14 dní, `dexcom` 10 a `syai` 14; konkrétní modely `libre2plus` a `libre3plus` mají 15, `libre3` a `syai_tag` 14 a uvedené Dexcom modely 10. Syai je skutečná volba CgmSourceStep: její callback předá SyaiKlice.typSenzoruPruvodce (`syai`) do WizardCubit.setSensorType, který emituje stav a uloží nastavení. Registrovaný krok životnosti proto dostane tento typ a používá jej přímo pro defaultDurationFor i familyOf/activeForFamily. Neznámý, null nebo prázdný typ má fallback 14. Je to doložený současný zdrojový default, nikoli nově ověřená aktuální specifikace výrobce nebo individuální doporučení. Zjednodušený komentář „Libre 14“ se nerozšiřuje na všechny modely.

`_load` pro známou rodinu volá activeForFamily, jinak getCurrent. Aktivní zde znamená endedAt=null, nikoli dosud neuplynulou životnost. ActiveForFamily nejprve hledá stejnou rodinu, pak kompatibilní session neznámého typu; getCurrent vezme nejnovější aktivní. Nález může být po očekávaném konci nebo bez známého modelu a přesto potlačí nabídku založení dalšího záznamu. Není důkazem aktuálních měření či identity fyzického senzoru. Čtení getAll zachytí chybu jako prázdný seznam, takže nepřítomnost nálezu není nezávislé potvrzení, že žádná session dříve neexistovala.

Bez registrované služby skončí loading, ale Save později tiše skončí bez operace. Při chybě vlastního čtení se loguje a nulový nález vede k formuláři. Načítání nepředstavuje transakci ani celkovou kontrolu úložiště.

## Datum a délka

Tlačítko nabídne datum od now−30 dní do now, kde now je zachycené před čekáním. Zrušení datového dialogu nic nezmění. Po datu následuje časový dialog; jeho zrušení však zachová vybrané datum a použije hodinu/minutu z tehdejšího _startedAt. Oba pozdější kroky mají skutečný mounted guard. Výsledný lokální DateTime se při picked>původnínow omezí na toto starší now, které se po čekání znovu nečte. Třicet dní a omezení budoucnosti jsou technické UI volby, nikoli klinické hranice.

Slider nabízí 1–30 dní s celočíselným krokem. Změna uloží do State v.round; samotný thumb je clampovaný, štítek vychází z raw dní. Save použije aktuální dny a služba má ještě vlastní clampDuration. Výběr data ani slider neukládá session okamžitě. Zobrazené datum používá toLocal a ruční den. měsíc. HH:mm bez roku, zóny a sekund.

## Co potvrzuje Save

`_save` při dostupné službě nastaví busy/failed, potom awaituje `addSensor(startedAt, durationDays, sensorType)`. AddSensor předá do celého _start endActive=false: staré session neukončuje. Vytvoří nové UUID, délku clampuje, source je zde výchozí manual, serial null a supplyDeducted false. Celý _start nejprve lokálně uloží novou sadu a teprve poté zahájí push(force:true) bez await. Samotný krok ani tato lokální cesta neodečítají zásoby.

Po návratu addSensor UI nastaví saved=true a načte nález znovu; catch může nastavit failed, finally uvolní busy pouze při mounted. Není čekání na serverový ACK nebo kontrola skutečného doručení připomínky. Lokální prefs setter ignoruje bool výsledku, owner zápis má vlastní catch; dokončení metody se proto neprohlašuje za univerzální durable receipt. V tomto modulu se nezakládá timer, OS budík ani přímá kontrola notifikací. Text „Uloženo — odpočet běží“ je produktový popisek UI výsledku, ne fyzické potvrzení funkčního senzoru.

Zobrazená existující karta volá endsText(evaluate(existing)) při build. Evaluate počítá očekávaný konec startedAt+Duration(days), tedy absolutní časové bloky, a koncem nepřičítá deklarovanou Dexcom grace konstantu. Jde o kontrakt výpočtu aplikace, nikoli ověření skutečné životnosti výrobku. Vlastní krok nesleduje revision služby ani pravidelný časový timer, takže z jeho jednoho buildu nelze slíbit nepřetržitě aktualizovaný odpočet.

## Životnost a změna zdroje

Při změně sensorType didUpdateWidget pouze znovu nastaví default dní a spustí _load. Nevrací loading na true a nemaže existing, startedAt, saved nebo failed. Není pořadový token, zrušení starého čtení nebo kontrola stejného typu před commitem. Starší pozdě dokončené čtení tak může přepsat výsledek novějšího typu; během čekání může zůstat stará karta nebo formulář. Je to podmíněná mez zdrojového pořadí, nikoli vykonaný incident.

Save má vypnutá UI tlačítka podle busy, ale metoda sama netestuje ifbusy a před zápisem znovu neověřuje absenci existující session. Jeho UI ochrana proti duplicitě vychází z dřívějšího nálezu, nikoli z atomické databázové podmínky. Změna typu přes cubit může nastat během await save; argumenty služby už byly předané, zatímco pozdější saved/load se vztáhnou k aktuálnímu widgetu. Zánik State nevrací dokončený zápis. Tato dokumentace žádný takový souběh nevykonala.

## Stav ověření

Celý vlastní krok a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,prefs,HTTP,SQL,notifikace nebo zařízení. Vlastní hranice UI a hodnoty uložené v kódu nejsou novým ověřením specifikací výrobců ani klinickým potvrzením.
