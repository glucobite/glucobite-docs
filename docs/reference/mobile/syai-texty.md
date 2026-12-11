<a id="syai-textové-stavy--reference-dvou-funkcí"></a>

# Syai textové stavy — reference tří funkcí

[Reference](../README.md) · [Technický průchod](../../technika/syai-nastaveni-a-texty.md) · [Nastavení a záchrana](syai-nastaveni.md)

Modul `syai_texty.dart` poskytuje tři funkce a čtyři přesné české konstanty pro pruh Přehledu a notifikace bez lokalizačního kontextu obrazovky. Funkce, jejich vazby i konstanty jsou vysvětlené níže. Nejde o úplnou sadu lokalizovaných textů Syai. [Platnost a vydání](../../zmeny/vydani.md).

<a id="symbol-bae6cbce27ab5e48"></a>

## jineHodnotyNezSyaiChodi

Zdroj: `mobile/lib/core/services/syai/syai_texty.dart`, řádky 51–67.

```dart
bool jineHodnotyNezSyaiChodi({
  required int? posledniMereniMs,
  required int? syaiPosledniMs,
  required DateTime ted,
})
```

**Účel:** Rozhodne, zda může Přehled použít informativní dovětek, že přicházejí čerstvé hodnoty pravděpodobně z jiného zdroje než Syai.

**Vstupy:** Poslední kladný čas měření použitý Přehledem nebo alarmy, poslední kladný čas Syai a referenční čas `ted`.

**Výsledek:** `true`, jen pokud je celkový čas kladný, při známém kladném Syai čase je ostře novější a zároveň projde kontrolou čerstvosti v okně `SyaiKlice.mlciPo`, tedy 15 minut.

**Postup:** Null nebo nekladný celkový čas vrátí `false`. Je-li kladný Syai čas známý, stejný nebo starší celkový čas také vrátí `false`. Zbývající případ předá `maNedavnaCgmData` s patnáctiminutovým oknem; sdílí proto i jeho toleranci nejvýše pěti minut do budoucnosti.

**Účinky:** Žádné.

**Chyby a meze:** Jde o časovou heuristiku, nikoli ověření identity zdroje. Když Syai čas chybí nebo není kladný, funkce považuje libovolný kladný a čerstvý celkový čas za kandidáta jiného zdroje. Neznámý nebo nečerstvý stav se vyhodnotí konzervativně jako `false`.

**Souvislosti:** `DashboardBloc` ji volá ve větvi bez živého zdroje i ve větvi, kde Syai mlčí vedle jiného živého zdroje, a výsledek předává do `textSyaiNedodava.jineHodnotyChodi`.

**Životní cyklus:** Čistý výpočet nad snapshotem časů. Sama neobnovuje preference, nemění alarmy a neověřuje konkrétní měření.

<a id="symbol-ea8b782834354cf8"></a>

## textSyaiNedodava

Zdroj: `mobile/lib/core/services/syai/syai_texty.dart`, řádky 75–95.

```dart
String? textSyaiNedodava(SyaiStavPripojeni stav, {bool jineHodnotyChodi = false})
```

**Účel:** Vrátí českou zprávu pro nic nepřišlo/mlčí.

**Vstupy:** Stav a volba jiných hodnot.

**Výsledek:** Český text nebo null.

**Postup:** Nejprve zvolí dovětek podle `jineHodnotyChodi`. Switch vrací null pro vypnuto/pripojeno/cekam, návod s cestou sdílení pro nicNeprislo a zprávu o mlčení pro mlci. Sám čas nepočítá.

**Účinky:** Žádné.

**Chyby a meze:** Sama neměří živost a nelokalizuje; background přidává tečku. Pravdivost informativního dovětku závisí na callerovi.

**Souvislosti:** Používá dashboard a background notifikace. Dashboard předává výsledek `jineHodnotyNezSyaiChodi`; background může zachovat výchozí `false`.

**Životní cyklus:** Staticky popsaná jednotka bez vlastního plánovače.

<a id="symbol-2a9e430593736a8b"></a>

## jeSyaiPruhInformativni

Zdroj: `mobile/lib/core/services/syai/syai_texty.dart`, řádky 100–102.

```dart
bool jeSyaiPruhInformativni(String zprava)
```

**Účel:** Klasifikuje zprávu přesnou shodou nebo přesným suffixem.

**Vstupy:** Libovolný text.

**Výsledek:** Bool.

**Postup:** Vrátí rovnost celého řetězce s konstantou varování nebo `endsWith` přesného informativního dovětku. Neodvozuje význam z jiných slov.

**Účinky:** Žádné.

**Chyby a meze:** Změna interpunkce, překladu nebo suffixu mění výsledek; nejde o významový parser ani klinickou klasifikaci.

**Souvislosti:** Používá dashboard page pro vzhled pruhu.

**Životní cyklus:** Čistá klasifikace jednoho sestaveného textu.

## Pole, konstanty a výchozí parametry

### kSyaiCestaSdileni

Typ `String`. Přesný používaný český text:

> Profil → Syai Health Ecosystem → Connect Now with AAPS → povolit sdílení

### kSyaiVarovaniOdesilatel

Typ `String`. Přesný český text v repozitáři od commitu `9b636bf08` (13. 11. 2026; je ve vydaných APK od 1.46.1+61, včetně 1.46.2+62 nainstalovaného 17. 11. 2026); starší APK 1.46.0+60 má v závorce ještě „Nastavení → Senzory → Syai“:

> Vypadá to, že hodnoty CGM nejsou úplně z aplikace Syai — prověřte to prosím (Menu → Senzor → Syai). Hodnoty se dál zobrazují a hlídají alarmy.

### kSyaiVarovaniNadpis

Typ `String`. Přesný používaný český text:

> Syai: prověřte zdroj hodnot

### kSyaiDovetekJineHodnotyChodi

Typ `String`. Přesný používaný český text:

> Ostatní hodnoty CGM zatím chodí a alarmy se počítají z nich

`textSyaiNedodava.jineHodnotyChodi` má výchozí hodnotu `false`. Nový helper tuto volbu pouze doporučuje callerovi; sám text nesestavuje.
