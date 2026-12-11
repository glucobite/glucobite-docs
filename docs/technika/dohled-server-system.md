# Odkud berou Přehled a Systém své údaje

[Technika](README.md) · [Reference serverových funkcí](../reference/dohled/server-system.md) · [Jádro pravidel](dohled-server-jadro.md) · [Přehled](../dohled/prehled.md) · [Systém](../dohled/system.md)

Obě odpovědi vznikají v backendu. Dohled je načte přes chráněné rozhraní a převede na stránky. Přehled shrnuje infrastrukturu a účty; Systém přidává přítok dat a podrobnější doklady. Nejde o dvě grafická zobrazení stejného souhrnu. Vlastník této kapitoly je vývoj backendu a provoz dohledu, aktuální verze jsou v [evidenci vydání](../zmeny/vydani.md).

## Platformní maximum a očekávanost zdroje

Služba nejdříve načte ID aktivních účtů a předá je společnému registru nositelností. Ten určí připojené vlastníky. Pro odpověď se množina převede na `True`, prázdná množina na `False`, neznámý výsledek zůstane `None`. Počty a ID se touto cestou nevracejí. Chyba dotazu nebo volání registru vrátí prázdnou mapu a jednotlivé sondy potom nemají informaci o očekávanosti.

Samotná maxima dat mají jiný rozsah: nejsou omezena na aktivní uživatele. Proto může existovat starý záznam zdroje, který už nikdo aktivní nemá. `configured=False` takový řádek označí `not_configured`, ale stáří a timestamp ponechá jako kontext. Prázdná mapa po chybě registru nepředstavuje potvrzení, že nikdo zdroj nepoužívá.

| Zdroj | Časový podklad | Prahy aging / stale |
|---|---|---|
| Dexcom | Nejvyšší timestamp pouze dexcom_share a dexcom_g7 | více než 15 / 30 minut |
| Libre | Nejvyšší timestamp pouze libre_api, libre2, libre3, libre_ble | více než 15 / 30 minut |
| Garmin | Samostatné časy každé podporované metriky | realtime více než 90 / 180 minut; denní více než 36 / 72 hodin |
| Oura | Nejvyšší created_at denního spánkového záznamu | více než 36 / 72 hodin |
| Health Connect | Nejvyšší created_at denního souhrnu | více než 36 / 72 hodin |

Oura a Health Connect v tomto panelu používají **čas vložení řádku**, nikoli čas měření všech jeho hodnot. Simulátor, ruční CGM a výzkumné importy nejsou součástí živého CGM allowlistu. Žádná z těchto sond se nepřihlašuje ke cloudu nebo k telefonu; čte serverové podklady.

Stav se určí před zaokrouhlením věku na desetinu sekundy. Například 900,04 sekundy se vypíše jako 900,0, ale stav už je `degraded`. Hranici proto nelze kontrolovat zpětně jen ze zaokrouhleného textu. U běžných zdrojů může budoucí timestamp dát záporné stáří; naivní čas bez pásma může selhat při odčítání od UTC a řádek se změní na `unknown`. Garmin má vlastní normalizaci a omezení věku.

## Proč může Garmin hlásit stará data při čerstvém čase

Garmin neposuzuje jen nejnovější řádek. Společný helper sestaví podporované metriky a vybere nejhorší **známý** stav. Metrika, která dosud nepřišla, má `unknown_metric` a do nejhoršího stavu se nezapočítá. Pokud nejsou známé žádné metriky, řádek je `not_instrumented`.

Zobrazené stáří celého řádku přesto pochází z **nejnovější** známé metriky. Syntetický příklad s kroky starými jednu minutu a tepem starým tři dny tedy vrací stáří 60 sekund a stav `stale`. Není to rozpor: první údaj popisuje poslední zaznamenanou aktivitu zdroje, druhý nejhorší známou část. Podrobnosti metrik umožňují zjistit příčinu.

Vedle metrik se připojí provozní čítač odmítnutých vzorků. Jeho chyba pouze změní `rejected` na nedostupné; nezruší úspěšnou sondu metrik. Odmítnuté vzorky samy neurčují stav Garmin řádku. Pokud není zdroj očekáván, `configured=False` přepíše stav na `not_configured` a čerstvost na `unknown`, podrobnosti však zůstanou. Selže-li dříve dotaz na metriky, fallback je `unknown` i s `configured=False`.

## Izolace sond a její meze

Každý zdroj má vlastní `_probe`. Chyba Dexcom dotazu proto může dát pouze jeho řádku `unknown`, zatímco Libre a další zdroje se zpracují dál. Chybový řádek má nedostupné stáří i timestamp a zachovanou očekávanost; Garmin v této větvi nemá podrobné metriky ani čítač.

Ochrana nepokrývá celý modul bez výjimky. Importy modelů a získání mapy očekávanosti jsou před cyklem. V `_wearable_configured` je následné procházení vrácené mapy mimo try. Syntetický nesprávný návrat `None` proto vyvolal výjimku. Také zpracování poškozeného snapshotu plánovače je v Přehledu zachyceno, ale v Systému už leží mimo try. Tyto rozdíly neprokazují chybný provozní vstup; vymezují hranici příslibu „výpadek jedné sondy nezkazí ostatní“.

## Účty a skuteční pacienti

Běžné počty jsou tři SQL součty: všechny účty, aktivní účty a administrátoři. Administrátor se počítá i tehdy, když je neaktivní. Přehled dopočítá neaktivní jako rozdíl všech a aktivních. Chyba kteréhokoli součtu vrátí celou trojici jako neznámou.

Počet skutečných pacientů se získává zvlášť. Ze záznamů aktivních účtů se podle společné funkce vyřadí servisní způsoby vytvoření a výslovně uvedené servisní e-maily. Pouhé administrátorské oprávnění k vyřazení nestačí. E-mail se použije k rozlišení, do odpovědi jde pouze počet.

Dotaz má limit 10 000 řádků **před** vyřazením servisních účtů a nemá vlastní řazení. Při dosažení limitu proto výsledek může být pouze dolní mezí. Není obecně zaručeno, že revize soukromí sepne: prvních 10 000 servisních účtů dává počet pacientů 0, další pacienti mimo výběr by zůstali nezapočteni. To je mez algoritmu a syntetického výběru, nikoli tvrzení o skutečném počtu účtů této instalace.

## Přehled a Systém skládají stav odlišně

Přehled skládá celkový stav pouze z databáze, migrací, plánovaných úloh a úložiště. Nedostupný počet účtů nebo požadovaná revize soukromí jsou samostatné údaje. Je tedy možné mít infrastrukturní `ok` a zároveň privacy `required` nebo `unknown`. Metadata velikosti agregátu Přehledu používají celkový počet všech účtů, zatímco pojistka používá jiný počet skutečných pacientů. Tři příznaky instrumentace readiness, per_user_models a training_queue jsou v současné službě pevně `False`.

Systém k infrastruktuře připojí i stavy ingestů, kromě `not_configured`. Verzi backendu bere z konstanty aplikace, nejnovější APK z nastavení. Z odkazu na aktualizaci předává pouze údaj, zda po odstranění okrajových mezer není prázdný; vlastní adresa se do této projekce nedostane.

Obě obálky mají `source_kind=runtime` a `freshness=fresh` s časem začátku sestavování. To nevynuluje stáří dílčích údajů. Odpověď Systému proto může mít současně celkový `state=stale` a obálkovou `freshness=fresh`: čerstvě sestavená odpověď právě hlásí zastaralý zdroj.

## Kontrola úložiště má vlastní vedlejší účinek

`_storage_state` pouze převádí výsledek poskytovatele: `ok` zůstane `ok`, `error` se změní na `degraded`, jiný stav na `unknown`. Přenáší writable, checked_at, stage a error_type; cestu a text výjimky vynechá.

Poskytovatel `check_upload_dir` však může po vypršení své pětiminutové cache spustit skutečný zápisový test: vytvoření dočasného souboru, zápis a fsync, zpětné čtení, porovnání a smazání. Výsledek také ukládá do paměti a loguje. Označení dohledového API jako čtecího tedy znamená absenci změn pacientských záznamů a ovládání aplikace; neznamená absenci všech souborových zápisů. Podrobnosti obsahuje [reference životního cyklu a úložiště](../reference/backend/zivotni-cyklus.md).

## Co bylo ověřeno

Provedeno 57 kontrol původních funkcí s původním sestavováním SQLAlchemy dotazů nad syntetickými tabulkami. Výsledky SQL, registry a storage provider byly výslovné náhrady; nevzniklo databázové spojení. Dvě čisté funkce rozdělení servisních účtů a výpočet Garmin metrik byly původní. Žádná skutečná konfigurace, účet, záznam pacienta, upload adresář nebo síť nebyly použity. Tím není ověřena výkonnost dotazů, PostgreSQL izolace, dostupnost konkrétního zařízení ani provozní doručení.
