# MainActivity — skutečně vykonané izolované kontroly

[Reference definic](main-activity.md) · [Technika](../../technika/libre-laboratorni-nfc.md) · [Pravidla](../../medicina/libre-laboratorni-pravidla.md)

První běhy 24. října 2026: **43/43 + 44/44 = 87/87**. Níže jsou převzaté neměnné výsledky, nikoli nová spuštění kvůli psaní dokumentace. Hodnoty pocházejí výhradně ze syntetických podkladů nebo veřejných testovacích vektorů.

Z původního souboru byly přesnými offsety převzaté vybrané funkce a fragmenty, nikoli celá Android aktivita. Samostatná fixture připravila RAM objekty a kryptografický provider. V tomto prostředí se nepoužil Android, Health Connect, Flutter messenger, skutečné NFC, účet, klíče vlastníka ani klinická data.

Očekávání AES/CMAC vznikla nezávisle v Python cryptography, CRC přes binascii a matematická očekávání ADC přes Decimal se 40 číslicemi. Shoda je důkazem pouze konkrétních kontrolovaných vztahů. Neprokazuje správný senzorový protokol nebo klinicky platnou kalibraci.

<a id="pure"></a>
## 43 kontrol vybraných původních funkcí

**První vykonání:** `2026-10-24T02:03:48.496124200Z`. **SHA-256 výsledku:** `6e3b96c7695fd214f5e4102eae000bf6a407fa0ca6884fe1c9f88d4a8f9d2db8`.

Devět původních funkcí: tři BLE helpery, příkazový rámec, dvě CRC, strip A5, pomocný aktivační predikát a lokální agingFactor. Kompilace Kotlin/JVM target 17 na lokálním JDK; BC 1.78.1 registrovaný přímo fixture. To nedokládá jeho registraci pomocí Android onCreate.

| Případ | Očekávání | Skutečnost | Tolerance | Výsledek |
|---|---|---|---|---|
| <a id="check-android-main-pure-root-a-full"></a>`CHECK-ANDROID-MAIN-PURE-root-A-full` | `"1f20b1a673c464496f5712650f4dd322"` | `"1f20b1a673c464496f5712650f4dd322"` | `0.0` | prošel |
| <a id="check-android-main-pure-root-a-short-uid"></a>`CHECK-ANDROID-MAIN-PURE-root-A-short-UID` | `"b323b38e9e7ce477dc83f2ac803b014b"` | `"b323b38e9e7ce477dc83f2ac803b014b"` | `0.0` | prošel |
| <a id="check-android-main-pure-root-a-patch-five-fallback"></a>`CHECK-ANDROID-MAIN-PURE-root-A-patch-five-fallback` | `"1f20b1a673c464496f5712650f4dd322"` | `"1f20b1a673c464496f5712650f4dd322"` | `0.0` | prošel |
| <a id="check-android-main-pure-root-b-patch-six"></a>`CHECK-ANDROID-MAIN-PURE-root-B-patch-six` | `"82bcf09ac3c393b7817196ac7b92ec31"` | `"82bcf09ac3c393b7817196ac7b92ec31"` | `0.0` | prošel |
| <a id="check-android-main-pure-root-b-extra-input-bytes"></a>`CHECK-ANDROID-MAIN-PURE-root-B-extra-input-bytes` | `"728c1ab585ada097371220f9faf5a8fe"` | `"728c1ab585ada097371220f9faf5a8fe"` | `0.0` | prošel |
| <a id="check-android-main-pure-root-b-short-uid"></a>`CHECK-ANDROID-MAIN-PURE-root-B-short-UID` | `"b6ba1c9b145711faaa72096b4315c51f"` | `"b6ba1c9b145711faaa72096b4315c51f"` | `0.0` | prošel |
| <a id="check-android-main-pure-ctr-counter-0"></a>`CHECK-ANDROID-MAIN-PURE-CTR-counter-0` | `"73796e7468657469632d766563746f72"` | `"73796e7468657469632d766563746f72"` | `0.0` | prošel |
| <a id="check-android-main-pure-ctr-counter-1"></a>`CHECK-ANDROID-MAIN-PURE-CTR-counter-1` | `"73796e7468657469632d766563746f72"` | `"73796e7468657469632d766563746f72"` | `0.0` | prošel |
| <a id="check-android-main-pure-ctr-counter-65536"></a>`CHECK-ANDROID-MAIN-PURE-CTR-counter-65536` | `"73796e7468657469632d766563746f72"` | `"73796e7468657469632d766563746f72"` | `0.0` | prošel |
| <a id="check-android-main-pure-ctr-counter--1"></a>`CHECK-ANDROID-MAIN-PURE-CTR-counter--1` | `"73796e7468657469632d766563746f72"` | `"73796e7468657469632d766563746f72"` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-msb-empty"></a>`CHECK-ANDROID-MAIN-PURE-CRC-MSB-empty` | `65535` | `65535` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-lsb-input-empty"></a>`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-empty` | `65535` | `65535` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-msb-check-text"></a>`CHECK-ANDROID-MAIN-PURE-CRC-MSB-check-text` | `10673` | `10673` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-lsb-input-check-text"></a>`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-check-text` | `35318` | `35318` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-msb-binary"></a>`CHECK-ANDROID-MAIN-PURE-CRC-MSB-binary` | `46744` | `46744` | `0.0` | prošel |
| <a id="check-android-main-pure-crc-lsb-input-binary"></a>`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-binary` | `37467` | `37467` | `0.0` | prošel |
| <a id="check-android-main-pure-command-low32"></a>`CHECK-ANDROID-MAIN-PURE-command-low32` | `"02a00788776655998877666191"` | `"02a00788776655998877666191"` | `0.0` | prošel |
| <a id="check-android-main-pure-command-custom-mfg"></a>`CHECK-ANDROID-MAIN-PURE-command-custom-mfg` | `"02a82315cd5b07b168de3a5718"` | `"02a82315cd5b07b168de3a5718"` | `0.0` | prošel |
| <a id="check-android-main-pure-cmac-nist-empty"></a>`CHECK-ANDROID-MAIN-PURE-CMAC-NIST-empty` | `"bb1d6929e95937287fa37d129b756746"` | `"bb1d6929e95937287fa37d129b756746"` | `0.0` | prošel |
| <a id="check-android-main-pure-cmac-nist-16"></a>`CHECK-ANDROID-MAIN-PURE-CMAC-NIST-16` | `"070a16b46b4d4144f79bdd9dd04a287c"` | `"070a16b46b4d4144f79bdd9dd04a287c"` | `0.0` | prošel |
| <a id="check-android-main-pure-aging-minute--1"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute--1` | `1.1` | `1.1` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-0"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-0` | `1.1` | `1.1` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-1439"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-1439` | `1.1` | `1.1` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-1440"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-1440` | `1.07` | `1.07` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-2879"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-2879` | `1.07` | `1.07` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-2880"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-2880` | `1.05` | `1.05` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-4319"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-4319` | `1.05` | `1.05` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-4320"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-4320` | `1.03` | `1.03` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-5759"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-5759` | `1.03` | `1.03` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-5760"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-5760` | `1.02` | `1.02` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-7199"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-7199` | `1.02` | `1.02` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-7200"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-7200` | `1.01` | `1.01` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-10079"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-10079` | `1.01` | `1.01` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-10080"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-10080` | `1.005` | `1.005` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-14399"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-14399` | `1.005` | `1.005` | `1e-12` | prošel |
| <a id="check-android-main-pure-aging-minute-14400"></a>`CHECK-ANDROID-MAIN-PURE-aging-minute-14400` | `1.0` | `1.0` | `1e-12` | prošel |
| <a id="check-android-main-pure-activation-empty"></a>`CHECK-ANDROID-MAIN-PURE-activation-empty` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-pure-activation-sixteen-bytes"></a>`CHECK-ANDROID-MAIN-PURE-activation-sixteen-bytes` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-pure-activation-seventeen-zero-flag"></a>`CHECK-ANDROID-MAIN-PURE-activation-seventeen-zero-flag` | `false` | `false` | `0.0` | prošel |
| <a id="check-android-main-pure-activation-nonzero-flag"></a>`CHECK-ANDROID-MAIN-PURE-activation-nonzero-flag` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-pure-activation-leading-padding"></a>`CHECK-ANDROID-MAIN-PURE-activation-leading-padding` | `false` | `false` | `0.0` | prošel |
| <a id="check-android-main-pure-strip-only-padding"></a>`CHECK-ANDROID-MAIN-PURE-strip-only-padding` | `""` | `""` | `0.0` | prošel |
| <a id="check-android-main-pure-strip-no-padding"></a>`CHECK-ANDROID-MAIN-PURE-strip-no-padding` | `"001122"` | `"001122"` | `0.0` | prošel |

<a id="lab"></a>
## 44 kontrol raw výpočtu a řídicích fragmentů

**První vykonání:** `2026-10-24T02:26:37.665387300Z`. **SHA-256 výsledku:** `256fde56f07098a49be9b2fbe6d4d8e3623564545f55f10dabc899fbbe4e10b4`.

Dvanáct původních deklarací/literal fragmentů v explicitním typovaném obalu: datová třída GR, u16le, tři named lambda a sedm řídicích bloků. Nulový čas, gain fallback, buffery, filtry, stabilita a pořadí jsou samostatné kontroly. Jedna vlastnost zahrnuje všech 65 536 u16 časů; eviduje se jako **jeden** případ. Dříve ověřený aging helper je závislost, nikoli znovu započítaný běh 43 případů.

| Případ | Očekávání | Skutečnost | Tolerance | Výsledek |
|---|---|---|---|---|
| <a id="check-android-main-lab-adc-nominal-mgdlraw"></a>`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlRaw` | `184` | `184.0` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-nominal-mgdlfinal"></a>`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlFinal` | `184.0` | `184.0` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-nominal-mmol"></a>`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mmol` | `10.211896859841715` | `10.211896859841715` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-nominal-skin"></a>`CHECK-ANDROID-MAIN-LAB-ADC-nominal-skin` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-lab-adc-temperature-and-aging-mgdlraw"></a>`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlRaw` | `184` | `184.0` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-temperature-and-aging-mgdlfinal"></a>`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlFinal` | `188.6184` | `188.61839999999998` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-temperature-and-aging-mmol"></a>`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mmol` | `10.468215471023743` | `10.468215471023742` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-temperature-and-aging-skin"></a>`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-skin` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-lab-adc-skin-edge-mgdlraw"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlRaw` | `184` | `184.0` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-edge-mgdlfinal"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlFinal` | `195.04` | `195.04000000000002` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-edge-mmol"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mmol` | `10.824610671432218` | `10.82461067143222` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-edge-skin"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-skin` | `false` | `false` | `0.0` | prošel |
| <a id="check-android-main-lab-adc-skin-above-edge-mgdlraw"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlRaw` | `184` | `184.0` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-above-edge-mgdlfinal"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlFinal` | `194.672` | `194.672` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-above-edge-mmol"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mmol` | `10.804186877712535` | `10.804186877712535` | `1e-09` | prošel |
| <a id="check-android-main-lab-adc-skin-above-edge-skin"></a>`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-skin` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-lab-metadata-missing-time"></a>`CHECK-ANDROID-MAIN-LAB-metadata-missing-time` | `0` | `0` | `0.0` | prošel |
| <a id="check-android-main-lab-metadata-missing-gain"></a>`CHECK-ANDROID-MAIN-LAB-metadata-missing-gain` | `920` | `920` | `0.0` | prošel |
| <a id="check-android-main-lab-metadata-custom-gain"></a>`CHECK-ANDROID-MAIN-LAB-metadata-custom-gain` | `1234` | `1234` | `0.0` | prošel |
| <a id="check-android-main-lab-metadata-short-gain-default"></a>`CHECK-ANDROID-MAIN-LAB-metadata-short-gain-default` | `920` | `920` | `0.0` | prošel |
| <a id="check-android-main-lab-missing-buffers-are-zero"></a>`CHECK-ANDROID-MAIN-LAB-missing-buffers-are-zero` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-lab-missing-data-no-skin-output"></a>`CHECK-ANDROID-MAIN-LAB-missing-data-no-skin-output` | `0` | `0` | `0.0` | prošel |
| <a id="check-android-main-lab-zero-time-trend-ring"></a>`CHECK-ANDROID-MAIN-LAB-zero-time-trend-ring` | `[15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0]` | `[15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0]` | `0.0` | prošel |
| <a id="check-android-main-lab-zero-time-history-ring"></a>`CHECK-ANDROID-MAIN-LAB-zero-time-history-ring` | `[0,31,30,29,28,27,26,25,24,23,22,21,20,19,18,17,16,15,14,13,12,11,10,9,8,7,6,5,4,3,2,1]` | `[0,31,30,29,28,27,26,25,24,23,22,21,20,19,18,17,16,15,14,13,12,11,10,9,8,7,6,5,4,3,2,1]` | `0.0` | prošel |
| <a id="check-android-main-lab-all-u16-times-ring-bounds"></a>`CHECK-ANDROID-MAIN-LAB-all-u16-times-ring-bounds` | `true` | `true` | `0.0` | prošel |
| <a id="check-android-main-lab-skin-range-lower-inclusive"></a>`CHECK-ANDROID-MAIN-LAB-skin-range-lower-inclusive` | `1` | `1` | `0.0` | prošel |
| <a id="check-android-main-lab-skin-range-upper-inclusive"></a>`CHECK-ANDROID-MAIN-LAB-skin-range-upper-inclusive` | `1` | `1` | `0.0` | prošel |
| <a id="check-android-main-lab-skin-range-below"></a>`CHECK-ANDROID-MAIN-LAB-skin-range-below` | `0` | `0` | `0.0` | prošel |
| <a id="check-android-main-lab-skin-range-above"></a>`CHECK-ANDROID-MAIN-LAB-skin-range-above` | `0` | `0` | `0.0` | prošel |
| <a id="check-android-main-lab-ambient-32-edge"></a>`CHECK-ANDROID-MAIN-LAB-ambient-32-edge` | `[0,1]` | `[0,1]` | `0.0` | prošel |
| <a id="check-android-main-lab-ambient-15-edge"></a>`CHECK-ANDROID-MAIN-LAB-ambient-15-edge` | `1` | `1` | `0.0` | prošel |
| <a id="check-android-main-lab-ambient-below-15"></a>`CHECK-ANDROID-MAIN-LAB-ambient-below-15` | `0` | `0` | `0.0` | prošel |
| <a id="check-android-main-lab-status-not-skin-validity-filter"></a>`CHECK-ANDROID-MAIN-LAB-status-not-skin-validity-filter` | `1` | `1` | `0.0` | prošel |
| <a id="check-android-main-lab-current-first-skin-can-be-15min-old"></a>`CHECK-ANDROID-MAIN-LAB-current-first-skin-can-be-15min-old` | `15` | `15` | `0.0` | prošel |
| <a id="check-android-main-lab-stability-two-insufficient"></a>`CHECK-ANDROID-MAIN-LAB-stability-two-insufficient` | `"insufficient"` | `"insufficient"` | `0.0` | prošel |
| <a id="check-android-main-lab-stability-three-equal"></a>`CHECK-ANDROID-MAIN-LAB-stability-three-equal` | `"stable"` | `"stable"` | `0.0` | prošel |
| <a id="check-android-main-lab-stability-difference-three-excluded"></a>`CHECK-ANDROID-MAIN-LAB-stability-difference-three-excluded` | `"unstable"` | `"unstable"` | `0.0` | prošel |
| <a id="check-android-main-lab-stability-below-three"></a>`CHECK-ANDROID-MAIN-LAB-stability-below-three` | `"stable"` | `"stable"` | `0.0` | prošel |
| <a id="check-android-main-lab-stability-only-first-five"></a>`CHECK-ANDROID-MAIN-LAB-stability-only-first-five` | `"stable"` | `"stable"` | `0.0` | prošel |
| <a id="check-android-main-lab-history-final-mgdl"></a>`CHECK-ANDROID-MAIN-LAB-history-final-mgdl` | `188.61839999999998` | `188.61839999999998` | `1e-09` | prošel |
| <a id="check-android-main-lab-history-mmol"></a>`CHECK-ANDROID-MAIN-LAB-history-mmol` | `10.468215471023742` | `10.468215471023742` | `1e-09` | prošel |
| <a id="check-android-main-lab-history-last-relative-minutes"></a>`CHECK-ANDROID-MAIN-LAB-history-last-relative-minutes` | `465` | `465` | `0.0` | prošel |
| <a id="check-android-main-lab-history-truncated-slot-null-count"></a>`CHECK-ANDROID-MAIN-LAB-history-truncated-slot-null-count` | `31` | `31` | `0.0` | prošel |
| <a id="check-android-main-lab-trend-truncated-buffer-throws"></a>`CHECK-ANDROID-MAIN-LAB-trend-truncated-buffer-throws` | `true` | `true` | `0.0` | prošel |

## Syntetické vstupy pro byte příklady

Následující data jsou nové syntetické nebo veřejné NIST vstupy, nikoli skutečné UID, klíč nebo senzorová historie. Očekávání byla zapsána před prvním během původních Kotlin helperů.

### `root-A-full`

```json
{
  "name": "root-A-full",
  "method": "root",
  "uid": "0001020304050607",
  "secret": "0102",
  "patch": null,
  "expected": "1f20b1a673c464496f5712650f4dd322"
}
```

### `root-A-short-UID`

```json
{
  "name": "root-A-short-UID",
  "method": "root",
  "uid": "010203",
  "secret": "04",
  "patch": null,
  "expected": "b323b38e9e7ce477dc83f2ac803b014b"
}
```

### `root-A-patch-five-fallback`

```json
{
  "name": "root-A-patch-five-fallback",
  "method": "root",
  "uid": "0001020304050607",
  "secret": "0102",
  "patch": "1112131415",
  "expected": "1f20b1a673c464496f5712650f4dd322"
}
```

### `root-B-patch-six`

```json
{
  "name": "root-B-patch-six",
  "method": "root",
  "uid": "0001020304050607",
  "secret": "0102",
  "patch": "0a0b0c0d0e0f",
  "expected": "82bcf09ac3c393b7817196ac7b92ec31"
}
```

### `root-B-extra-input-bytes`

```json
{
  "name": "root-B-extra-input-bytes",
  "method": "root",
  "uid": "00010203040506070809",
  "secret": "010203",
  "patch": "0a0b0c0d0e0f1011",
  "expected": "728c1ab585ada097371220f9faf5a8fe"
}
```

### `root-B-short-UID`

```json
{
  "name": "root-B-short-UID",
  "method": "root",
  "uid": "010203",
  "secret": "",
  "patch": "0a0b0c0d0e0f",
  "expected": "b6ba1c9b145711faaa72096b4315c51f"
}
```

### `CTR-counter-0`

```json
{
  "name": "CTR-counter-0",
  "method": "ctr",
  "key": "000102030405060708090a0b0c0d0e0f",
  "nonce": "1011121314151617",
  "counter": 0,
  "ciphertext": "fe9fb6b4b53eb8f1bc6b4caf83814507",
  "expected": "73796e7468657469632d766563746f72"
}
```

### `CTR-counter-1`

```json
{
  "name": "CTR-counter-1",
  "method": "ctr",
  "key": "000102030405060708090a0b0c0d0e0f",
  "nonce": "1011121314151617",
  "counter": 1,
  "ciphertext": "6857703ebf04da0ec6e1c3264896a908",
  "expected": "73796e7468657469632d766563746f72"
}
```

### `CTR-counter-65536`

```json
{
  "name": "CTR-counter-65536",
  "method": "ctr",
  "key": "000102030405060708090a0b0c0d0e0f",
  "nonce": "1011121314151617",
  "counter": 65536,
  "ciphertext": "fe9fb6b4b53eb8f1bc6b4caf83814507",
  "expected": "73796e7468657469632d766563746f72"
}
```

### `CTR-counter--1`

```json
{
  "name": "CTR-counter--1",
  "method": "ctr",
  "key": "000102030405060708090a0b0c0d0e0f",
  "nonce": "1011121314151617",
  "counter": -1,
  "ciphertext": "c7db062567a704f24f353749a0f6d7f2",
  "expected": "73796e7468657469632d766563746f72"
}
```

### `CRC-MSB-empty`

```json
{
  "name": "CRC-MSB-empty",
  "method": "crc-msb",
  "data": "",
  "expected": 65535
}
```

### `CRC-LSB-input-empty`

```json
{
  "name": "CRC-LSB-input-empty",
  "method": "crc-lsb",
  "data": "",
  "expected": 65535
}
```

### `CRC-MSB-check-text`

```json
{
  "name": "CRC-MSB-check-text",
  "method": "crc-msb",
  "data": "313233343536373839",
  "expected": 10673
}
```

### `CRC-LSB-input-check-text`

```json
{
  "name": "CRC-LSB-input-check-text",
  "method": "crc-lsb",
  "data": "313233343536373839",
  "expected": 35318
}
```

### `CRC-MSB-binary`

```json
{
  "name": "CRC-MSB-binary",
  "method": "crc-msb",
  "data": "000180ff",
  "expected": 46744
}
```

### `CRC-LSB-input-binary`

```json
{
  "name": "CRC-LSB-input-binary",
  "method": "crc-lsb",
  "data": "000180ff",
  "expected": 37467
}
```

### `command-low32`

```json
{
  "name": "command-low32",
  "method": "command",
  "cmd": 160,
  "timestamp": 1234605616436508552,
  "receiver": 2464388554683811993,
  "mfg": 7,
  "expected": "02a00788776655998877666191"
}
```

### `command-custom-mfg`

```json
{
  "name": "command-custom-mfg",
  "method": "command",
  "cmd": 168,
  "timestamp": 123456789,
  "receiver": 987654321,
  "mfg": 291,
  "expected": "02a82315cd5b07b168de3a5718"
}
```

### `CMAC-NIST-empty`

```json
{
  "name": "CMAC-NIST-empty",
  "method": "cmac",
  "key": "2b7e151628aed2a6abf7158809cf4f3c",
  "phone": "",
  "sensor": "",
  "expected": "bb1d6929e95937287fa37d129b756746",
  "primary": "https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_CMAC.pdf",
  "example": "CMAC-AES128 example1/2"
}
```

### `CMAC-NIST-16`

```json
{
  "name": "CMAC-NIST-16",
  "method": "cmac",
  "key": "2b7e151628aed2a6abf7158809cf4f3c",
  "phone": "6bc1bee22e409f96",
  "sensor": "e93d7e117393172a",
  "expected": "070a16b46b4d4144f79bdd9dd04a287c",
  "primary": "https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_CMAC.pdf",
  "example": "CMAC-AES128 example1/2"
}
```

## Nezávislé ADC příklady

```json
[
  {
    "name": "nominal",
    "temp_raw": 350,
    "raw_adc": 1600,
    "gain": 920,
    "aging": "1.0",
    "expected_raw_mgdl": "184",
    "expected_final_mgdl": "184.000",
    "expected_mmol": "10.21189685984171559867245340822057697217",
    "expected_skin": true
  },
  {
    "name": "temperature-and-aging",
    "temp_raw": 340,
    "raw_adc": 1600,
    "gain": 920,
    "aging": "1.005",
    "expected_raw_mgdl": "184",
    "expected_final_mgdl": "188.61840",
    "expected_mmol": "10.46821547102374266019913198876691345417",
    "expected_skin": true
  },
  {
    "name": "skin-edge",
    "temp_raw": 320,
    "raw_adc": 1600,
    "gain": 920,
    "aging": "1.0",
    "expected_raw_mgdl": "184",
    "expected_final_mgdl": "195.040",
    "expected_mmol": "10.82461067143221853459280061271381159050",
    "expected_skin": false
  },
  {
    "name": "skin-above-edge",
    "temp_raw": 321,
    "raw_adc": 1600,
    "gain": 920,
    "aging": "1.0",
    "expected_raw_mgdl": "184",
    "expected_final_mgdl": "194.6720",
    "expected_mmol": "10.80418687771253510339545570589737043656",
    "expected_skin": true
  }
]
```

Ostatní hraniční případy mají vstup vyjádřený konkrétní hranicí v názvu a příslušné [pravidlové kartě](../../medicina/libre-laboratorni-pravidla.md). Vybrané výsledky nepotvrzují celý transportní handler, lifecycle, zpracování skutečného senzoru, databázový import nebo odborné převzetí.
