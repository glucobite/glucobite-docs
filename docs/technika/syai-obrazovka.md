# Syai: detail senzoru a zapínací karta

[Technická příručka](README.md) · [Úplná reference 39 jednotek](../reference/mobile/syai-obrazovka.md) · [Uživatelský návod](../uzivatel/syai.md) · [Fronta a lokální přenos](syai-prijem-a-fronta.md)

Dva vlastní UI moduly mají odlišný životní cyklus. `SensorSyaiPage` načte rodičovský snapshot při otevření a po callbacku zapnutí či vypnutí. `SyaiZapnutiKarta` si uvnitř obnovuje vlastní stav po 20 sekundách. Perioda karty neobnovuje poslední DB hodnotu, frontovou diagnostiku ani nový V-4 řádek rodiče.

## Co detail načítá

`_nacti` nejprve podmíněně čte nejnovější lokální řádek `source=syai_app`. Potom reloaduje SharedPreferences. Otisk čte vždy; čas poslední Syai hodnoty a stav serverového pushe pouze při zapnutém Syai. Frontovou diagnostiku a oba V-4 klíče čte i při vypnutí, protože vypnutí frontu nemaže a dřívější DB problém může zůstat relevantní.

Všechny kroky jsou v jednom `try`. Chyba pozdějšího kroku nezahodí už naplněné lokální proměnné. Po společném `catch`, pokud je widget stále mounted, se částečný snapshot uloží a `_nacteno` se nastaví na `true`.

## Výběr hodnoty a otisku

`vyberHodnotuDetailuSyai` má pořadí načítání → DB → novější čas přijetí v prefs → bez hodnoty. Kladný čas v prefs nečte obsah fronty a není potvrzením zápisu do DB. Rovnost času vybírá DB.

Každý neprázdný otisk je pro účely textu „známý“; není trimován ani kontrolován jako SHA-256. Chybějící otisk se vysvětlí jinak před první hodnotou a po ní. Ani jedna větev není autentizace konkrétního broadcastu.

## V-4 diagnostika zápisu

`vyberDiagnostikuSyai` dostane nullable `dbZapisChybaOdMs`. Jakýkoli non-null vstup přidá `dbZapisSelhava` jako první řádek, ještě před frontovou a push diagnostikou. Funkce nekontroluje kladnost, rozsah ani stáří epochy a počet nepoužívá.

Build převede uložené milisekundy pomocí `DateTime.fromMillisecondsSinceEpoch` a zobrazí lokální den, měsíc, hodinu a minutu. Nevaliduje epochu a nezobrazuje rok ani sekundy. Počet předá jako `_dbZapisChybaPocet ?? 0`. Zobrazená nula proto může znamenat chybějící druhý klíč, nikoli prokázaných nula neúspěšných insertů.

Řádek je pouze obrazem předvoleb. Producent zachová první čas opakovaných chyb a aktualizuje diagnostický počet. Čistě dokončený přenos bez insert chyby oba klíče maže. Předčasné návraty, timeout, vnější výjimka, změna účtu nebo selhání samotných prefs mohou starý stav ponechat.

## Karta zapnutí

Karta zůstala byte-identická. Checkbox je podmínka uvnitř `_zapni`; tlačítko předem neznepřístupní. Zapnutí může zobrazit chybu. Chyba vypnutí se pouze loguje. Po pokusu se zavolá `_nacti` a následně volitelný `onZmena`, i když byla chyba zachycena. Závěrečný callback nemá vlastní mounted kontrolu.

## Důkazní hranice

Revize je čistě statická. Neběžel Flutter, plugin SharedPreferences, Drift, test, zařízení ani render. UI nepotvrzuje, že zápis skutečně selhal, že zobrazený počet odpovídá počtu chybných insertů nebo že konkrétní APK obsahuje tyto bajty.

