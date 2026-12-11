# Ruční uložení MAC v diagnostice

[Technický postup a meze](../../technika/debug-rucni-mac.md) · [Místní nastavení](mistni-nastaveni.md) · [Reference](../README.md)

V části diagnostické stránky **Průvodce připojení (nový senzor)** lze ručně zadat řetězec MAC. Následující dvě vlastní obsluhy popisují jen tlačítko **Uložit MAC** a jeho přiřazení stavu. Nejsou úplným průvodcem senzoru, BLE spojením nebo handshakem.

Ruční řádek se vkládá pouze při `_l2pGuideMac == null`. TextField používá `_l2pMacController`; tlačítko má ikonu zaškrtnutí a tooltip **Uložit MAC**. Samotná kontrola hodnotu neověřuje proti zařízení. Konkrétní adresa ani účet se při tomto rozboru nečetly. Všechny příklady jsou `NOT_EXECUTED`.

<a id="symbol-63ba89eb1d9e1b27"></a>
## `_DebugPageState.build.@onPressed:10`

Zdroj: `mobile/lib/presentation/pages/debug/debug_page.dart:1675` až `1679`. Zachovaná inventářová identita; ordinal nebyl nově generován parserem.

```dart
() {
  final mac = _l2pMacController.text.trim().toUpperCase();
  if (mac.length >= 11) { // At least XX:XX:XX:XX
    setState(() => _l2pGuideMac = mac);
    getIt<UserSettingsService>().setLibre2PlusBleAddress(mac);
  }
}
```

**Cílový typ:** `VoidCallback = void Function()`. Jde o kontrakt cílového parametru, nikoli tvrzení nově odvozeného typu analyzérem.

**Účel:** Zpracuje tlačítko Uložit MAC v ruční části diagnostického průvodce Libre2Plus.

**Vstupy a zachycené hodnoty:** Bez parametrů. Čte text z _l2pMacController, zachytí State a getIt. Příslušný řádek se vkládá pouze při _l2pGuideMac == null. Text je vstup uživatele, nikoli v tomto rozboru přečtená skutečná adresa.

**Výstup:** Callback dokončí synchronní obsluhu bez explicitního návratového výsledku; cílový kontrakt IconButton.onPressed je VoidCallback. Nevrací Future zápisu ani potvrzení jeho úspěchu.

**Postup a větve:** Vytvoří final mac pomocí trim().toUpperCase(). Jediná brána je mac.length >= 11. Při splnění nejprve zavolá setState s vnitřním přiřazením a potom `getIt<UserSettingsService>()`.setLibre2PlusBleAddress(mac). Kratší řetězec nemá další větev.

**Vedlejší účinky:** Změní _l2pGuideMac a požádá o překreslení. Poté zahájí asynchronní zápis přes převzatý setter. Při překreslení s nenulovou hodnotou se ruční řádek skryje a samostatné tlačítko Connect může splnit svoji MAC podmínku; tato obsluha sama BLE/NFC nepřipojuje.

**Chyby a meze:** Neověřuje hex znaky, dvojtečky, délku 17 nebo senzor. Pro kratší vstup není vlastní chybová zpráva. Nemá try/catch, await výsledku, rollback ani potvrzovací hlášení zápisu. Změna stavu není důkaz trvalého uložení; chybu lookup či Future zde UI nevyhodnocuje.

**Volající a návaznosti:** IconButton s tooltipem Uložit MAC uvnitř _DebugPageState.build, manualMAC větev 1652–1684. Přímý vnitřní callback je 1676; převzatá závislost je UserSettingsService.setLibre2PlusBleAddress, region 1064–1066.

**Čas a souběh:** Synchronní pořadí: čtení textu, normalizace, délková brána, okamžité přiřazení přes setState/požadavek na redraw, potom neawaitovaný Future. Žádný vlastní busy zámek, timer, retry, rušení nebo generační kontrola. Dokončení storage není svázáno s překreslením.

**Příklad a kontrola — MACSAVE2-01 (`NOT_EXECUTED`):** Hypotetický vstup tvoří mezery kolem jedenácti malých písmen `g`. Po oříznutí a převodu na velká písmena má délku 11, takže délková podmínka propustí i tento nehexadecimální syntetický text. Stav se změní a zápis se zahájí bez čekání na dokončení. Nejde o potvrzení platné MAC ani úspěšného uložení.

<a id="symbol-12c5d687c4b42445"></a>
## `_DebugPageState.build.@onPressed:10.@setState:1`

Zdroj: `mobile/lib/presentation/pages/debug/debug_page.dart:1678` až `1676`. Zachovaná inventářová identita; ordinal nebyl nově generován parserem.

```dart
() => _l2pGuideMac = mac
```

**Cílový typ:** `VoidCallback = void Function()`. Jde o kontrakt cílového parametru, nikoli tvrzení nově odvozeného typu analyzérem.

**Účel:** Přiřadí zachycený normalizovaný text do místního stavu průvodce.

**Vstupy a zachycené hodnoty:** Bez parametrů. Zachytí final lokální String mac vytvořený v nadřazené obsluze a instanci State s nullable polem String? _l2pGuideMac.

**Výstup:** Cílový kontrakt setState je VoidCallback. Výsledek přiřazovacího výrazu není smlouvou o úspěchu uložení a nepoužívá se jako návratová hodnota UI. Přesný inferred typ bez analyzéru netvrdíme.

**Postup a větve:** Jediný výraz _l2pGuideMac = mac. Opět neprovádí trim, délkovou ani formátovou kontrolu; brána byla v nadřazené obsluze.

**Vedlejší účinky:** Pouze přiřazení jednoho pole State. Samotná tato closure nevolá storage, službu nebo BLE. Následné vyhodnocení widgetu může zobrazit nenulový stav a skrýt ruční vstup.

**Chyby a meze:** Nemá vlastní validaci, obsluhu chyby, rollback nebo potvrzení zápisu. Životnost a redraw zajišťuje okolní setState, nikoli samostatný asynchronní mechanismus této closure.

**Volající a návaznosti:** Výhradně setState v onPressed na řádku 1676, pouze po splnění délkové brány >=11. Pozdější volání settings setteru patří rodičovské obsluze, nikoli této closure.

**Čas a souběh:** Synchronní přiřazení uvnitř setState před následným storage voláním rodiče. Bez await, časovače, listeneru nebo vlastního sdíleného zámku.

**Příklad a kontrola — MACSAVE2-02 (`NOT_EXECUTED`):** Hypotetická již zachycená proměnná `mac` vstoupí do této closure. Má se pouze přiřadit do `_l2pGuideMac`; storage setter a BLE spojení se uvnitř této vnitřní closure nevolají.

## Převzatá závislost zápisu

[UserSettingsService.setLibre2PlusBleAddress](mistni-nastaveni.md#symbol-88adb9c585ea600d) má kontrakt `Future<void> setLibre2PlusBleAddress(String bleAddress)`. Současné třířádkové tělo předá řetězec do `await _storage.write(key: _libre2PlusBleAddressKey, value: bleAddress)`. Neobsahuje další normalizaci či validaci. Jeho přesný region se shoduje s přijatým archivním tělem; celý soubor služby má jiný otisk a tímto doplňkem se znovu nepřejímá. Úspěch či neúspěch této Future rodičovský UI callback nečeká ani nezobrazuje.
