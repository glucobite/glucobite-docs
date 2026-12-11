# Jak diagnostické přihlášení LibreLinkUp navazuje na životnost stránky

Cesta `/debug` se v omezeně přečteném routeru otevře pouze při `kDebugMode`; jinak přesměruje na `/`. Nejde o nový přezkum všech podmínek přihlášení a průvodce.

Diagnostická stránka má vlastní přihlašovací formulář. Uživatel zadá email a heslo, stiskne „Login & Connect“ a stránka vytvoří novou instanci služby. Tento tok se liší vlastnictvím instance a stavem UI od běžné uživatelské cesty. Přesné kontrakty všech 16 jednotek jsou v [referenci](../reference/mobile/debug-librelinkup-a-zivotnost.md); vnitřní komunikace a validace služby jsou popsány [samostatně](../reference/mobile/librelinkup-sluzba.md).

## Otevření stránky a obnova údajů

`initState()` zavolá rodiče a zahájí načtení počtů a `_lluLoadSavedCredentials()`. Na žádný z těchto dvou `Future` nečeká. Obnova přečte nejprve email a potom heslo přes `UserSettingsService`. Teprve po obou čteních posoudí aktuální prázdnost polí. Nenull uložený text vloží pouze do prázdného kontroleru, takže mezitím napsaný text nepřepíše. Null a prázdný řetězec mají odlišný význam: null vede k přeskočení přiřazení, prázdný uložený řetězec je přípustná hodnota.

Obnova sama nepřihlašuje ani nespouští polling. Nemá vlastní `mounted` kontrolu nebo `catch`. Při odchodu během čtení se místně nezabrání pozdějšímu přístupu k již zrušenému kontroleru. Jde o hranici implementace zjištěnou čtením, bez vykonání widgetu či storage.

## Přihlášení, uložení a výběr spojení

1. `_lluLogin()` ořízne oba texty pomocí `trim()`, tedy i heslo. Prázdný výsledek zobrazí výzvu a tok ukončí.
2. Zruší původní službu a přiřadí `LibreLinkUpService()`. Jde o přímý konstruktor, nikoli zde načtenou sdílenou službu z DI. Nasadí posluchač logu a nastaví stav přihlašování.
3. Čeká na `login(email, password)`. Po návratu zkontroluje `mounted`. Výsledek false zobrazí chybu a historii; výjimka nemá v této metodě vlastní záchyt.
4. Při true získá `UserSettingsService` z DI a postupně uloží email a heslo. Tyto dva zápisy netvoří společnou transakci. Selhání druhého nevrací první zápis zpět. Po jejich čekání před dalším `setState` chybí nová kontrola `mounted`.
5. Nastaví „Fetching connections...“, zavolá `fetchConnections()` a po čekání znovu ověří `mounted`. True vede k textu „Connected“, `startPolling()` a registraci posluchače měření. False pouze nastaví „No connections“ s chybou a historií; nevolá zde `logout()`.

Tlačítko login je vypnuté při `_lluService?.isLoggedIn == true`; logout se vykreslí právě při true. Přijatý getter služby znamená přítomnost tokenu, nikoli samostatné potvrzení vybraného pacienta, přijatého nového měření či internetové dostupnosti. Neúspěšné získání spojení tedy samo nevrací UI do odhlášené větve. Metoda navíc stejnou podmínku sama nekontroluje a nemá zvláštní příznak „probíhá přihlášení“.

## Co se zobrazuje z událostí

Posluchač logu přijímá `String entry`, ale jeho obsah přímo nepřiřazuje. Po ověření `mounted` vždy znovu spojí celou `logHistory` právě dostupného pole služby. Toto místo nevolá společný maskovací nástroj. Jde o popis toku, nikoli tvrzení, že konkrétní skutečný log obsahuje citlivé údaje.

Posluchač měření přijímá `GlucoseReading`. Hodnotu formátuje na dvě desetinná místa a doplní doslovné `mmol/L`. Z časového razítka vybere část ISO řetězce pro hodiny, minuty a sekundy. Nevolá `toLocal()`, vlastní bránu stáří, převod podle uživatelské jednotky ani ukládání do databáze. Tyto vlastnosti UI nejsou klinickým posouzením dat ani novým přezkumem validačního algoritmu služby.

## Odhlášení a odchod

`_lluLogout()` nejprve synchronně požádá aktuální službu o logout a potom čeká na smazání uloženého emailu a hesla. Až po úspěšném dokončení a při `mounted` nastaví status odhlášení a historii. Texty v kontrolerech nemaže, službu nepřevádí na null a nevolá zde její `dispose()`. Chyba DI či storage se místně nezachytí.

`dispose()` zruší čtyři textové kontrolery, případnou LLU službu a L2P driver, zahájí odpojení L3 bez čekání na dokončení a zavolá rodiče. Ve stránce není uložený seznam odběrů LLU. Omezeně přečtený službový úklid zastavuje polling a zavírá streamové kontrolery; tato kapitola neprohlašuje všechny asynchronní operace za dokončené při návratu ze stránkového `dispose()`.

## Souběh a hranice závěrů

Každý nový login přepíše `_lluService`. Dřívější pokračování po `await` i callbacky opakovaně čtou toto proměnlivé pole, ne neměnnou místní referenci. Stránka nemá vlastní generační identifikátor, frontu ani společný zámek login/logout. Kontrola `mounted` říká pouze to, zda widget ještě existuje; sama nepotvrzuje shodu účtu či instance služby. Přesný výsledek souběžného síťového nebo storage běhu se bez vykonání netvrdí.

Tento popis vznikl doslovným čtením vlastních metod a omezených callerů dne 5. listopadu 2026. Nebyla spuštěna aplikace, formulář, účet, HTTP, polling, storage, BLE ani test. Vnitřní přihlášení služby, alarmy, běžná CGM cesta a dříve přijaté BLE/NFC algoritmy zůstávají samostatně doloženým kontextem.
