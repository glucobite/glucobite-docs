# Texty pera: ruční ID a chyby NFC — reference definic

[Reference](../README.md) · [Skenovací panel](pen-sken-panel.md) · [Průvodce přidáním pera](pridani-pera-pruvodce.md) · [Správa per](inzulinova-pera-stranka.md) · [Nativní plugin](../android/novopen-plugin.md) · [Návod](../../uzivatel/inzulin-a-pera.md#načíst-dávky-přes-nfc)

`mobile/lib/presentation/utils/pero_texty.dart` převádí dvě technické hodnoty pera na text pro uživatele: interní ID pera přidaného bez načtení přes NFC a kód chyby, se kterým nativní start čtení skončil. Soubor nic neukládá ani nemaže. Nemění dávky, jejich import, jednotky, časy, deduplikaci, výpočet dávky ani alarmy; mění jen to, jaký text se zobrazí.

**Platnost:** současný kód repozitáře, revize `1d4fc0e26` z 31. října 2026, source SHA-256 `3d63c4dfb364e3b96322d281c2336c554e8e53935a2f6dd8a33feb1403684bca`. Soubor se stejným SHA-256 i jeho volající jsou v APK 1.46.0+60 (`2aef011b2`) i v APK 1.46.2+62 (`7b0b6e029`) nainstalovaném 17. 11. 2026; ve starším APK 1.41.0+55 nejsou ([změny run5](../../zmeny/vydani.md#run5-nenasazeno)). Výklad pochází ze statického čtení zdroje; aplikace, telefon ani testy se při dokumentaci nespouštěly. Projektový test [`test/presentation/run5_nal_texty_2026_10_31_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-b9f533d310e5cce2) (skupina N13) je převzatý údaj commitu, nikoli běh dokumentace.

## Obsah

- [`kPredponaRucnihoPera`](#symbol-0c9cbaf581c3d0e8).
- [`jeRucniIdPera`](#symbol-aa30de21822a3023).
- [`zobrazitelneIdPera`](#symbol-0976405aafa86839).
- [`textChybyNfcPera`](#symbol-e7bf6070694e28cf).

## Kde se texty používají

| Místo | Co se zobrazí | Co zůstává beze změny |
|---|---|---|
| [Panel čtení](pen-sken-panel.md#symbol-af59cc59a399ebb8) | Chyba NFC česky; v hlavičce ID pera | Import, neúplné dávky, watermark, náplň, pauza mezi čteními |
| [Průvodce, krok 5](pridani-pera-pruvodce.md#symbol-16072631998095cf) | Chyba NFC česky | Import se zvoleným typem, vznik ID v `_finish` |
| [Seznam a úprava per](inzulinova-pera-stranka.md#symbol-cf9059a7f9c1023f) | „ID: …“ v kartě a „Pen ID: …“ v dialogu | Uložené `penId`, klíče widgetů, připomínek a dávek |

## Kódy nativního startu a jejich text

Kódy vrací [`NovoPenPlugin.startScan`](../android/novopen-plugin.md#symbol-e59f80652e599b95). [Driver](novopen-nfc-driver.md) je převezme jako `errorCode` platformní chyby a vrátí prázdný seznam dávek.

| Kód | Kdy vzniká | Český text |
|---|---|---|
| `NFC_UNAVAILABLE` | Telefon nemá NFC adaptér. | Tento telefon nemá NFC, pero se proto nedá načíst. Pero můžete přidat bez načtení a dávky zapisovat ručně. |
| `NFC_DISABLED` | Adaptér existuje, ale NFC je vypnuté. | NFC je vypnuté. Zapněte ho v Nastavení telefonu (Připojená zařízení → NFC) a zkuste to znovu. |
| `INIT_ERROR` | Výjimka při zapnutí reader mode. | Čtečku NFC se nepodařilo spustit. Zkuste to znovu, případně telefon restartujte. |
| jiný nebo žádný | — | `null`: volající použije své dosavadní texty. |

Anglický a slovenský text mají stejné klíče `run5NfcNedostupne`, `run5NfcVypnute` a `run5NfcNespusteno`. Cesta v nastavení je text aplikace; skutečný název položky se může mezi telefony lišit.

<a id="symbol-0c9cbaf581c3d0e8"></a>
### `kPredponaRucnihoPera`

**ID:** `SYMBOL-0c9cbaf581c3d0e8` · **Druh:** konstanta · **Umístění:** `mobile/lib/presentation/utils/pero_texty.dart:16`.

```dart
const String kPredponaRucnihoPera = 'manual-';
```

Předpona interního ID pera přidaného bez načtení přes NFC.

**Vstupy a výsledek:** Pevná hodnota `manual-`.

**Chyby a meze:** Průvodce vytváří ID vlastním zápisem `manual-${epochMs}` v [`_finish`](pridani-pera-pruvodce.md#symbol-b1d1cffdbbbd760c), nikoli touto konstantou. Shodu obou hodnot drží jen kód.

**Volající:** `jeRucniIdPera`.

<a id="symbol-aa30de21822a3023"></a>
### `jeRucniIdPera`

**ID:** `SYMBOL-aa30de21822a3023` · **Druh:** funkce · **Umístění:** `mobile/lib/presentation/utils/pero_texty.dart:19`.

```dart
bool jeRucniIdPera(String penId)
```

Rozliší ruční ID pera od sériového čísla načteného přes NFC.

**Výsledek:** `true`, když `penId` začíná předponou `manual-` (rozlišuje velikost písmen); prázdné ID dává `false`.

**Chyby a meze:** Test je čistě textový. Jakékoli ID s touto předponou se považuje za ruční.

**Volající:** `zobrazitelneIdPera`.

<a id="symbol-0976405aafa86839"></a>
### `zobrazitelneIdPera`

**ID:** `SYMBOL-0976405aafa86839` · **Druh:** funkce · **Umístění:** `mobile/lib/presentation/utils/pero_texty.dart:23`.

```dart
String zobrazitelneIdPera(AppLocalizations l10n, String penId)
```

Vrátí ID pera pro zobrazení. Samotné ID nemění.

**Výsledek:** Pro ruční ID text **přidáno ručně (bez NFC)** (`run5PeroBezNfc`), jinak `penId` beze změny.

**Vedlejší účinky:** Žádné. Klíče připomínek, dávek, nastavení a widgetů dál používají původní `penId`; při uložení úpravy pera se předává původní hodnota.

**Volající:** hlavička [panelu čtení](pen-sken-panel.md#symbol-c590b6bf41cab293), [karta pera](inzulinova-pera-stranka.md#symbol-ba1fa35e2c722a94) a [pole editoru](inzulinova-pera-stranka.md#symbol-d89534a659444d65).

<a id="symbol-e7bf6070694e28cf"></a>
### `textChybyNfcPera`

**ID:** `SYMBOL-e7bf6070694e28cf` · **Druh:** funkce · **Umístění:** `mobile/lib/presentation/utils/pero_texty.dart:31`.

```dart
String? textChybyNfcPera(
  AppLocalizations l10n,
  String? kod, {
  String? zprava,
})
```

Převede kód chyby nativního startu NFC na radu pro uživatele, nebo vrátí `null`.

**Vstupy:** lokalizace, kód chyby a volitelná zpráva nativní vrstvy.

**Výsledek:** `NFC_UNAVAILABLE` → `run5NfcNedostupne`; `NFC_DISABLED` → `run5NfcVypnute`; `INIT_ERROR` → `run5NfcNedostupne`, pokud zpráva malými písmeny obsahuje „not available“, jinak `run5NfcNespusteno`; jiný kód nebo `null` → `null`.

**Chyby a meze:** Větev `INIT_ERROR` se zprávou „not available“ odpovídá dřívějšímu nativnímu startu. Kotlin i Dart jsou součástí jednoho APK, takže sestavení z této revize ji pro chybějící adaptér nevyvolá; uplatní se jen tehdy, když takový text ponese výjimka při zapnutí reader mode.

**Volající:** chybová větev [panelu čtení](pen-sken-panel.md#symbol-af59cc59a399ebb8) a průvodce ([výsledek driveru](pridani-pera-pruvodce.md#symbol-43a4daa073029501), [platformní výjimka](pridani-pera-pruvodce.md#symbol-953054d80c91f03f)).
