# Nastavení katalogu léčby hypoglykémie

[Reference všech 53 deklarací](../reference/mobile/nastaveni-katalogu-lecby.md) · [Gramáž a její původ](../medicina/zachranne-sacharidy.md)

Stránka `/rescue-items` upravuje katalog položek pro pozdější záznam léčby. Otevírá ji položka menu a výzva v dialogu léčby. Sama nevkládá záznam o podané léčbě, nemaže historické záznamy a neověřuje klinickou vhodnost produktu. Edukační karta pouze vykresluje existující lokalizační text. Tento technický popis mu nepřidává nové klinické potvrzení.

## Načtení a zobrazený stav

`initState` zahájí `_load` bez čekání. Není-li služba v DI, loading při mounted skončí bez náhradního katalogu. Se službou stránka nejdřív přečte items a suggestions z cache, odblokuje UI a teprve potom čeká na `refresh(force: true)`. Bool výsledek refresh ignoruje. Následně znovu čte cache a obnoví zobrazení. Dvě cache čtení nejsou atomický společný snímek; stránka nemá vlastní catch celého toku.

Návrhy se filtrují jen podle přesné shody `itemKey` s vlastními položkami. Shodný název či gramáž nejsou identitou a vlastní duplicity tato metoda neodstraňuje. Vlastní karta zobrazuje název, případně jednotku, výchozí štítek, gramáž a typ sacharidu. Při chybějící gramáži dostane přednost upozornění na doplnění; jinak se při false `gramsVerified` zobrazí upozornění na ověření. Poznámka vlastní položky se zde nezobrazuje, zatímco neprázdná poznámka návrhu ano. Upozornění není blokací Save.

## Editor, neznámá gramáž a metadata

Jediná explicitně blokující podmínka `_save` je prázdný otrimovaný název. Název má v TextField maxLength 80 a jednotka 20; samotné `_save` znovu délky nekontroluje. Prázdná jednotka se převede na `ks`. Ve vydaném APK 1.41.0+55 se gramy parsují pomocí `double.tryParse` po trimu a nahrazení čárky tečkou; prázdný, neplatný, nulový nebo záporný vstup se změní na null bez vlastní validační chyby. V současném kódu repozitáře (úprava `5ce11cc20`, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) pole ukazuje chybu z `chybaGramuLecbyHypo`, Uložit je při ní vypnuté a `_save` se vrátí; prázdné pole dál znamená neuvedenou gramáž a hodnotu převede `gramyLecbyHypoZTextu` (čárka i tečka). Předvyplněná gramáž je od úpravy `0e3e13f3d` v cs/sk s desetinnou čárkou ([reference](../reference/mobile/nastaveni-katalogu-lecby.md#symbol-eec25e85f4607ded)). Zachová se pouze nenull hodnota větší než nula. Tvrzení komentáře o povinném opsání gramáže proto není přesnou podmínkou ukládání.

Editor nemá explicitní finite kontrolu ani serverový strop 500 g na jednotku. Kladných 501 tak zde neblokuje žádné rozsahové porovnání, zatímco serverové `RescueItemIn` deklaruje `gt=0`, `le=500` a dědí konfiguraci `allow_inf_nan=False`. Jde o doložený rozdíl vstupních smluv, nikoli nově provedený HTTP/validační test nebo důkaz konkrétního incidentu. Pozitivní nefinite hodnota není tímto tělem výslovně hlídaná; tento přezkum nespouštěl Dart parser čísel a nepřisuzuje konkrétnímu textovému literálu runtime výsledek.

`gramsVerified` je jen uživatelský přepínač zachovaný při kladné parsované gramáži; při neznámé hodnotě se vynuluje na false. Nejde o nezávislé měření nebo ověřovací službu. Editor ponechá původní `itemKey`, `sortOrder` a `note`, přestože poznámku nezpřístupňuje k úpravě. Změna názvu identitu položky nemění. Typový chip ignoruje bool onSelected a nastaví příslušný enum. Jméno je jediná explicitní chyba; při psaní se automaticky nemaže.

Zobrazení gramáže používá nula desetinných míst pro přesné celé číslo, jinak jedno místo. Nejde o zaokrouhlení uložené hodnoty ani lokalizovaný číselný parser. Při otevření editoru se však z tohoto zobrazení předvyplní text, takže následné Save bez další úpravy pracuje s předvyplněným textem, nikoli s původním double v plné přesnosti.

## Identita, výchozí položka a mazání

Vlastní návrh dostane klíč `custom_<microsecondsSinceEpoch>`; časový formát není důkaz globální UUID jedinečnosti. První vlastní položka má výchozí příznak. Přijetí návrhu zachová jeho klíč a otevře stejný editor; nejde o automatické uložení nebo ověření návrhu. Po návratu editoru `_edit` nahradí první položku stejného klíče nebo přidá novou. Je-li výsledek výchozí, odznačí ostatní položky s odlišným klíčem. Katalogová služba pak má vlastní normalizaci. Při vadném vstupu s více výchozími klíči není pořadí volby mobilní služby a serveru obecně totožné; tento dříve popsaný kontrakt se zde neprohlašuje za novou chybu.

Delete vyžaduje výslovné potvrzení. Potom stránka odstraní všechny stejné klíče ze svého UI a požádá službu o explicitní delete. Jde o katalogovou položku; historie léčby se touto stránkou nemaže. Zápis celé sady přes save a explicitní delete mají v katalogové službě odlišnou frontu a dirty logiku.

## Perzistence a životnost stránky

`_persist` nejprve zobrazí optimistickou sadu přes setState a až potom awaituje optional službu. Při chybějící službě zůstane jen UI změna. Page nemá rollback, vlastní save busy příznak ani indikátor dirty nebo serverového ACK. Služba navíc některé prefs/síťové chyby řeší uvnitř; úspěšný Future nebo zavřený editor se proto nesmí popsat jako důkaz trvalého či vzdáleného zápisu. Totéž platí pro optimistický delete.

Mounted kontroly pokrývají vybrané kroky načítání a obnovení UI. Po await editoru a potvrzovacího dialogu ale před prvním následným setState nový mounted guard není; `_persist` sám jej také nemá. Zánik stránky během čekání je tedy podmíněnou mezí tohoto těla, nikoli zde potvrzeným produkčním pádem. Na stránce není vlastní generační guard účtu nebo serializace více akcí; konkrétní generační a revizní ochrany zůstávají odpovědností katalogové služby a nepřenášejí se automaticky na všechny page kroky.

## Stav ověření

Vlastník oblasti:mobil a evidence léčby. Celý vlastní modul a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,Flutter test,prefs,SQL,HTTP ani zařízení. Popis souběhu je podmíněný rozbor kódu,nikoli potvrzený provozní incident nebo klinické schválení.

<a id="calc-rescue-catalog-editors"></a>
## Odlišná pravidla plného a rychlého editoru

**ID `CALC-RESCUE-CATALOG-EDITORS`.** Název, název kusu, text gramů, původní identita a metadata; v plném editoru také typ, výchozí a ověřovací přepínač. Gramy jsou na jednu pojmenovanou jednotku.

Oba editory blokují prázdný oříznutý název, prázdnou jednotku mění na ks a ponechají jen parsovanou kladnou gramáž. Plný editor nastaví verified jen při kladné gramáži a zapnutém přepínači. Rychlý nastaví verified pro každou kladnou gramáž; jinak clearGrams odstraní i původní hodnotu. Formát předvyplnění má 0 nebo 1 desetinné místo.

Předvyplněných 4,25 g se může zobrazit jako 4,3 a následné Save tuto hodnotu převzít. Prázdná gramáž rychlého editoru neznamená zachovat původní číslo. Dvě různé implementace sdílejí dokumentační kontrakt, nejsou aliasy ani novými nezávislými algoritmy.

Meze: Místní editory neopakují úplný finite/500 serverový guard. Příznak verified není nezávislé měření a optimistická změna seznamu není serverový ACK. Klinická platnost hodnot se tím neprokazuje.
