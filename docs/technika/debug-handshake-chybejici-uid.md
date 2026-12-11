# Proč diagnostický handshake vyžaduje UID ze skenu

Přijaté rodičovské metody nejprve zjišťují přítomnost připojeného driveru. Potom zavolají přijatý helper pro UID z nynějšího NFC stavu. Dvě [vlastní obsluhy](../reference/mobile/debug-handshake-chybejici-uid.md) patří pouze do větve, v níž helper vrátí `null`. Za touto aktualizací logu rodič bezprostředně vrací řízení. Nemusí tedy dojít k pozdější části handshake.

## Co výzva znamená

Do `_l2pBleLog` se pomocí `+=` připojí obecná výzva, aby uživatel nejprve provedl NFC sken. Zachová předchozí text a obsahuje pevný zástupný čas, nikoli zjištěný čas události. Nezapisuje UID ani skutečný identifikátor senzoru. Protože přijatý helper vrací `null` také při odmítnutém vstupu, sama výzva nerozlišuje chybějící sken od nevyhovujícího UID.

Obsluhy nemění `_l2pBleStatus`. Předchozí status proto nelze vykládat jako nový výsledek této větve. Ani obecná zpráva neprokazuje připojení konkrétního senzoru, provedenou kryptografii nebo správnost protokolu.

## Typy, opakování a životnost

Jde o dva synchronní bloky cílené na `VoidCallback` (`void Function()`) v `State.setState`. Nemají parametry, `async`, `await`, timeout, deduplikaci ani vlastní omezení délky logu. Nadřazené metody vracejí `Future<void>`; to nevytváří z těchto bloků asynchronní operaci. Dvě následné stejné větve připojí dvě výzvy.

Tělo samo nemá `mounted` guard ani `try/catch`. Tímto malým kontraktem se neprokazuje platnost celého životního cyklu obrazovky, generační ochrana nebo úspěšné doručení zprávy uživateli. Nevzniká nový zápis do úložiště, serveru či driveru a žádný sken se z tohoto bloku nespouští.

## Vazba na původní obsluhy

[Šest původních stavových callbacků](debug-handshake-stavove-callbacky.md) má nezměněné role pro nepřipojení, průběh a výsledek. Ručně pojmenovaná UID-null dvojice je doplňuje; neposouvá jejich historické ordinaly. [Rodiče a helper UID](../reference/mobile/mobilni-ochrany-r1-md.md) zůstávají samostatným přijatým kontextem. Celé `State` a `build` tato dvojice neuzavírá.

Oba konkrétní příklady v referenci jsou ruční očekávání `NOT_EXECUTED`. Aplikace, BLE/NFC zařízení, kryptografie, parser/AST, testy a skutečné provozní logy nebyly spuštěny ani čteny.
