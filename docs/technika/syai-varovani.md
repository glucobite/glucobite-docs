# Syai varování: heuristika, stav a upozornění

[Technická příručka](README.md) · [Úplná reference](../reference/mobile/syai-varovani.md) · [Syai příjem a fronta](syai-prijem-a-fronta.md)

Platnost: statické čtení aktuálního commitnutého souboru `syai_varovani.dart` a pouze nezbytného kontextu callerů na HEAD `23c6a581…`. Nebyl spuštěn Flutter, import, analyzátor/AST/parser, test, databáze, HTTP, build ani zařízení. Soubor se do revize `b8523e44` nezměnil a je shodný také v revizi `e79978bc`, ze které bylo sestaveno APK **1.41.0+55**. Poslední projektové záznamy dokládají backend **1.52.0** se schématem 0107 od 30. října 2026 ve 20:35, dohled **1.17.11** od 20:36 a majitelem hlášenou instalaci APK **1.41.0+55** ve 20:40. Při hlášené kontrole APK 1.39.0+53 bylo Syai nezapnuté a pozdější hlášení průchod varovnou cestou nedokládají; z instalací proto nelze vyvozovat její vykonání. [Evidence vydání](../zmeny/vydani.md) odděluje tyto události od zdejší statické kontroly.

## Základní bezpečnostní význam

Tato cesta pouze rozhoduje, zda má uživatel vidět informativní varování. Glykémie se při kterémkoli důvodu používá dál v grafu, alarmech, hodinkách i vstupu návrhu dávky. Modul:

- neblokuje a nemaže Syai položku;
- neautentizuje odesílatele broadcastu;
- neověřuje původ senzoru;
- nekontroluje fyziologický rozsah ani klinickou přijatelnost hodnoty;
- nevytváří serverový `quality_flag`.

Tvar, rozsah a budoucí čas řeší souborová fronta před tímto vyhodnocením. Serverová kvalita je samostatná cesta.

## Čtyři důvody

### Odesílatel

Je-li `p.odesilatel` známý, neprázdný a není přesně `com.syai.tag`, přidá se důvod `ciziOdesilatel`. `null` nebo prázdný text nevaruje. Metadata odesílatele jsou dostupná jen v některých Android situacích a sama nejsou kryptografickým důkazem původu Intentu.

Porovnání je přesné a rozlišuje velikost písmen. Modul balíček nevyhledává a neověřuje oprávnění.

### Podpis a viditelnost aplikace

Každá položka nese otisk, který receiver odvodil z nainstalovaného balíčku `com.syai.tag`; nejde o podpis konkrétní zprávy. Chybějící nebo po normalizaci prázdný otisk přidá `appkaSyaiChybi`. Název důvodu zahrnuje i neviditelnost balíčku nebo chybu čtení, takže nedokazuje, že aplikace skutečně není nainstalovaná.

Normalizace odstraní whitespace a dvojtečky, zmenší písmena a zachová čárkami oddělené pořadí. Neověřuje hex tvar ani délku.

### Očekávaný otisk a TOFU

Neprázdný `GB_SYAI_SIGNER_SHA256` z buildu má vždy přednost. Není-li, použije se uložený otisk. Není-li ani ten, první neprázdný podpis dávky se stane dočasným očekáváním a vrátí se jako `otiskKUlozeni`.

To je důvěra při prvním použití, nikoli autentizace. Podvržená první hodnota může založit očekávání. Pozdější odlišný podpis přidá `jinyPodpis`; v jedné dávce tedy může první podpis založit očekávání a druhý vyvolat varování. Položka bez podpisu přidá důvod chybějící aplikace, ale pozdější položka s podpisem může současně založit TOFU hodnotu.

**Upřesnění TOFU:** otisk se může vrátit k uložení i při neprázdné množině důvodů, například současně s `ciziOdesilatel`. Heuristické varování tedy první podpis neblokuje ani samo nezaručuje, že uložený TOFU základ vznikl z nevýstražné dávky.

### Hustý rytmus

Do množiny se spojí callerem dodané nedávné časy a časy nové dávky oříznuté na celé sekundy. Po seřazení varuje libovolné okno tří různých časů, pokud třetí minus první je přísně méně než čtyři minuty.

Heuristika nedokazuje podvržení. Nezkoumá pravidelnost pětiminutového rytmu, časové stáří vůči `teď` ani původ každého bodu. Přesné duplicity množina odstraní; rozdílná milisekundová reprezentace nedávného času může zůstat samostatným bodem, protože pouze nové položky se zde explicitně ořezávají na sekundu.

## Výsledek a souběh důvodů

`SyaiVysledekOvereni` nese množinu všech zjištěných důvodů. `varovani` znamená pouze neprázdnou množinu a `stav` ji mapuje na `ok` nebo `varovani`. Prázdná dávka vrací bezvarovný výsledek, ale background caller `_bgZapisStavSyai` při prázdném `syai.nove` funkci vůbec nevolá; starý uložený stav se proto tímto průchodem nezmění.

## Uložení a stáří

`SyaiVarovaniStav.uloz` provádí až tři postupné zápisy SharedPreferences:

1. nový TOFU otisk, pokud existuje;
2. stav, jen když se změnil;
3. čas notifikace, pokud rozhodnutí říká oznámit.

Operace nejsou transakční. Selhání mezi nimi může ponechat částečný stav a výjimka se propaguje do calleru. `svitiVarovani` navíc požaduje zapnuté Syai; při vypnutí uložené `varovani` pouze není vidět. Tento soubor nemá expiraci varovného stavu ani samostatný čas posledního ověření.

**Upřesnění vypnutí a expirace:** uložený stav nemá expiraci. Vypnutí jej jen skryje; po opětovném zapnutí může staré varování znovu svítit až do nové neprázdné dávky. SharedPreferences zápisy navíc ignorují návratové booleany, takže `false` bez výjimky nemusí přerušit sekvenci.

## Throttling upozornění

Notifikace je dovolena jen při přechodu do `varovani`, nikoli při trvajícím varování. Další podmínka je nejvýše jednou za 24 hodin. Přechod do `ok` nic neoznamuje.

Čas notifikace se uloží ještě před tím, než caller zavolá notifikační API. Když následné odeslání selže, uložený čas může přesto zablokovat další pokus. Čas v budoucnosti vytvoří záporný rozdíl a notifikaci také nepovolí.

**Upřesnění retry:** trvající `varovani` samo blokuje další notifikaci i po 24 hodinách. Časová brána se vyhodnocuje až při pozdějším novém přechodu do varování po mezilehlém jiném stavu. Proto selhání notifikačního API po předchozím zápisu stavu a času nemá automatický 24hodinový retry.

## Vazba na background

`BackgroundCgmService._bgZapisStavSyai` se volá po účetních kontrolách v širší smyčce. Aktualizuje živost, a jen když má `syai.nove`, zavolá `vyhodnotOvereni`. Jako `nedavneDatumyMs` předává časy `syai.proAlarm`, uloží výsledek a při návratu `true` požádá o informativní notifikaci.

Celý caller má `try/catch`; chyba vyhodnocení, preferences nebo notifikace se pouze zapíše do debug logu. To je fail-open vůči hodnotám: alarmový a push tok není tímto varováním odmítnut. Kontrola účtu není uvnitř `syai_varovani.dart`; patří širšímu background calleru.

## Vazba na karty `_varovani`

Karta zapnutí Syai po `prefs.reload()` čte `svitiVarovani` do lokálního `_varovani` a vykreslí žlutý text. Dashboard při stejném stavu vrátí informativní text zdroje. Řádek zdroje glykémie na kartě dávky čte tentýž stav; chyba čtení znamená bez varování a výpočet dávky se nemění.

Tyto UI moduly jsou pouze callery; jejich vlastní symboly se zde nepopisují. Texty a lokalizace spravuje samostatný modul.

## Co varování dokazuje

Doloženo je pouze to, že současná metadata splnila jednu či více přesných podmínek implementace. Varování může upozornit na neobvyklý balíček, nedostupný nebo změněný otisk či husté časy. Nevarovný stav nedokazuje autentický broadcast, pravý senzor, správnou jednotku, klinickou kvalitu ani úspěšné doručení na server.
