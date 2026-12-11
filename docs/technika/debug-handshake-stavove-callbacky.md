# Jak šest callbacků mění text průběhu a výsledek handshake

Přijaté metody `_sendL2pAesHandshake` a `_sendL2pA1Handshake` obsahují několik drobných aktualizací UI. Tato kapitola vysvětluje pouze šest původních callbacků, jejichž jednotlivé smlouvy doplňuje [reference](../reference/mobile/debug-handshake-stavove-callbacky.md). Zpracování UID, připojování, kryptografie a celý rodičovský algoritmus zůstávají [samostatným přijatým kontextem](../reference/mobile/mobilni-ochrany-r1-md.md).

## Chybějící připojení a postup

Každá rodina má vlastní blok pro větev, kdy driver neexistuje nebo jeho `isConnected` není true. Vlastní callback neověřuje podmínku znovu; jen připojí text o chybějícím připojení k dosavadnímu logu. Obsahuje pevný časový placeholder, nikoli nové odečtení hodin. Status nemění a nic neposílá. Opakované volání zprávu znovu připojí, bez dedup.

Dva jednovýrazové callbacky nastaví pouze „AES Handshake...“ nebo „A1 Handshake...“ do statuspole. Log nechají nedotčený. Tento text označuje fázi, nikoli úspěšný výsledek. Každá parent metoda poté mimo tento malý callback čeká na svou operaci driveru. Callback sám není `async`, nemá timer, rollback ani naplánovaný další krok.

## Závěrečné promítnutí session a historie

Po svém čekání parent metoda ověří `mounted`; teprve pak vyvolá příslušný závěrečný callback. Ten čte `hasAesSession` z aktuálního pole `_l2pBleDriver!`. AES větev zvolí mezi session a failure textem; A1 větev používá stejnou property, ale odlišný popisek s A1 či informaci o chybějící session. Nejde o samostatně parsovaný bool návrat handshake.

Následně oba závěrečné bloky přepíší celý `_l2pBleLog` spojenou aktuální `logHistory` s newline oddělovačem. Chybový blok předtím appenduje, zatímco tento výsledek nahrazuje. Není zde další maskování logu ani čtení skutečných uložených dat v rámci této práce.

Zelený session text pouze zrcadlí čtenou property. Callback neměří stáří session, nesrovnává identitu pokusu a neověřuje nový kryptografický výsledek. `mounted` chrání životnost widgetu, nikoli identitu driveru proti objektu používanému před čekáním. Null driver v době vlastního `!` čtení nemá lokální ošetření. Blok také není transakce: přiřazení statusu předchází čtení historie a případná pozdější výjimka jej sama nevrátí zpět.

## Typy, identity a bezpečná hranice čtení

Vlastní cíl všech šesti callbacků je `void Function()` pro `State.setState`. Čtyři těla jsou bloková a dvě assignment arrow; návrat přiřazovacího String výrazu se nepoužívá jako samostatný UI výsledek. `Future<void>` a čekání na driver patří rodičům, nikoli těmto šesti tělům. Žádný analyzér ani aplikace se nespouštěly a přesný inferovaný closure typ se neprohlašuje.

Dvě vložené UID-null větve na 469–472 a 501–504 nejsou některou z původních identit podle slepého pořadí. Jejich [samostatný výklad](debug-handshake-chybejici-uid.md) používá ručně pojmenované logické role, které původní šestici neposouvají. Whitelist šesti vlastních těl se nepřekrývá s pevnými patch-info vektory, hinty či jinými chráněnými řádky; ty se do čistopisu nekopírují.

Všech šest příkladů je ruční NOT_EXECUTED očekávání. Žádná BLE/NFC komunikace, kryptografie, zařízení, runtime data, DAO/DB, parser/AST, test, síť nebo Git nebyly použity. Nevzniká nový CALC, změna aplikace nebo další schválení přijatých protokolů.
