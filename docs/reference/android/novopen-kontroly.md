# Přesné syntetické kontroly vlastní NovoPen session

[Reference session](novopen-session.md) · [Technický výklad](../../technika/novopen-nativni-relace.md) · [Pravidla a hranice](../../medicina/pero-nativni-dekodovani.md)

Nová dokumentační sada **53/53**, první vykonaný výsledek ze dne 2026-10-24T01:20:38.235317700Z. Tabulka uvádí skutečně uložené očekávání, výsledek a toleranci. Názvy identifikují technické případy; nevydávají je za klinické situace.

Původní `NovoPenSession.kt` byl převzat bajtově beze změny. Vykonán v samostatném JVM procesu s explicitním RAM `DataReader`, novými syntetickými APDU a zafixovanými hodinami. Byly použity existující knihovny nvplib-core-jvm 0.2.0, bytonio-core-android 0.0.3 (pouze JVM třídy) a Kotlin standard library. Kompilace měla cílový bytecode JVM17. Žádný Gradle ani sestavení Android aplikace.

Vlastní testovací zápis APDU byl big-endian pomocí ByteBuffer. Některé původní soukromé helpery byly volány reflexí; tento postup ověřuje jejich konkrétní vstupy a výstupy, nikoli dosažitelnost každého stavu celého programu. Nepoužily se zachycené skutečné dávky nebo pacientská historie.

**Otisk původního zdroje:** `3a87a6b70ae6597f4ee32498db2c3773c8bbb93c1374fc8a8e239a4d0741c230`. **Otisk neměnného prvního výsledku:** `e1744f4b81e3b02fdd4d0e95cfab6d91d7e5518243d358f88e3d98d7fdd9f17a`.

| ID | Očekávání | Skutečný výsledek | Absolutní tolerance | Stav |
|---|---|---|---|---|
| <a id="check-native-pen-jvm-valid-flag-constant"></a>`CHECK-NATIVE-PEN-JVM-valid-flag-constant` | `134217728` | `134217728` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-event-choice-constant"></a>`CHECK-NATIVE-PEN-JVM-event-choice-constant` | `257` | `257` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-record-valid"></a>`CHECK-NATIVE-PEN-JVM-record-valid` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-record-extra-flag-invalid"></a>`CHECK-NATIVE-PEN-JVM-record-extra-flag-invalid` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-record-zero-flag-invalid"></a>`CHECK-NATIVE-PEN-JVM-record-zero-flag-invalid` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-record-sentinel-invalid"></a>`CHECK-NATIVE-PEN-JVM-record-sentinel-invalid` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-record-valid-zero"></a>`CHECK-NATIVE-PEN-JVM-record-valid-zero` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-units-zero"></a>`CHECK-NATIVE-PEN-JVM-units-zero` | `0.0` | `0.0` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-units-tenth"></a>`CHECK-NATIVE-PEN-JVM-units-tenth` | `0.1` | `0.1` | `1e-12` | prošlo |
| <a id="check-native-pen-jvm-units-one-and-half"></a>`CHECK-NATIVE-PEN-JVM-units-one-and-half` | `1.5` | `1.5` | `1e-12` | prošlo |
| <a id="check-native-pen-jvm-units-ignore-high-bits"></a>`CHECK-NATIVE-PEN-JVM-units-ignore-high-bits` | `1.5` | `1.5` | `1e-12` | prošlo |
| <a id="check-native-pen-jvm-exponent-good"></a>`CHECK-NATIVE-PEN-JVM-exponent-good` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-exponent-bad-only-diagnostic"></a>`CHECK-NATIVE-PEN-JVM-exponent-bad-only-diagnostic` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-bad-exponent-remains-valid"></a>`CHECK-NATIVE-PEN-JVM-bad-exponent-remains-valid` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-invalid-units-getter-unguarded"></a>`CHECK-NATIVE-PEN-JVM-invalid-units-getter-unguarded` | `6553.5` | `6553.5` | `1e-12` | prošlo |
| <a id="check-native-pen-jvm-watermark-overlap"></a>`CHECK-NATIVE-PEN-JVM-watermark-overlap` | `300000` | `300000` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-unknown-serial"></a>`CHECK-NATIVE-PEN-JVM-watermark-unknown-serial` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-empty-batch"></a>`CHECK-NATIVE-PEN-JVM-watermark-empty-batch` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-above-edge"></a>`CHECK-NATIVE-PEN-JVM-watermark-above-edge` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-on-edge"></a>`CHECK-NATIVE-PEN-JVM-watermark-on-edge` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-below-edge"></a>`CHECK-NATIVE-PEN-JVM-watermark-below-edge` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-any-record"></a>`CHECK-NATIVE-PEN-JVM-watermark-any-record` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-watermark-helper-needs-caller-valid-filter"></a>`CHECK-NATIVE-PEN-JVM-watermark-helper-needs-caller-valid-filter` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-time-60-seconds"></a>`CHECK-NATIVE-PEN-JVM-decoder-time-60-seconds` | `1799999940000` | `1799999940000` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-units"></a>`CHECK-NATIVE-PEN-JVM-decoder-units` | `1.5` | `1.5` | `1e-12` | prošlo |
| <a id="check-native-pen-jvm-decoder-future-not-clamped"></a>`CHECK-NATIVE-PEN-JVM-decoder-future-not-clamped` | `1800000060000` | `1800000060000` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-signed-relative-time"></a>`CHECK-NATIVE-PEN-JVM-decoder-signed-relative-time` | `1799999998000` | `1799999998000` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-keeps-unknown-record"></a>`CHECK-NATIVE-PEN-JVM-decoder-keeps-unknown-record` | `2` | `2` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-keeps-record-order"></a>`CHECK-NATIVE-PEN-JVM-decoder-keeps-record-order` | `[true,false]` | `[true,false]` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-empty-batch"></a>`CHECK-NATIVE-PEN-JVM-decoder-empty-batch` | `0` | `0` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-short-header-null"></a>`CHECK-NATIVE-PEN-JVM-decoder-short-header-null` | `null` | `null` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-wrong-at-null"></a>`CHECK-NATIVE-PEN-JVM-decoder-wrong-at-null` | `null` | `null` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-wrong-choice-null"></a>`CHECK-NATIVE-PEN-JVM-decoder-wrong-choice-null` | `null` | `null` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-wrong-event-null"></a>`CHECK-NATIVE-PEN-JVM-decoder-wrong-event-null` | `null` | `null` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-truncated-record"></a>`CHECK-NATIVE-PEN-JVM-decoder-truncated-record` | `"NovoPenProtocolException"` | `"NovoPenProtocolException"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-negative-count"></a>`CHECK-NATIVE-PEN-JVM-decoder-negative-count` | `"NovoPenProtocolException"` | `"NovoPenProtocolException"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-decoder-declared-lengths-not-validator"></a>`CHECK-NATIVE-PEN-JVM-decoder-declared-lengths-not-validator` | `1` | `1` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-transport-non-ok-payload-stripped"></a>`CHECK-NATIVE-PEN-JVM-transport-non-ok-payload-stripped` | `0` | `0` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-transport-non-ok-counted"></a>`CHECK-NATIVE-PEN-JVM-transport-non-ok-counted` | `1` | `1` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-transport-provider-order"></a>`CHECK-NATIVE-PEN-JVM-transport-provider-order` | `["sent","read","received"]` | `["sent","read","received"]` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-transport-short-response-error"></a>`CHECK-NATIVE-PEN-JVM-transport-short-response-error` | `"NovoPenProtocolException"` | `"NovoPenProtocolException"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-phd-sequence-low-nibble"></a>`CHECK-NATIVE-PEN-JVM-phd-sequence-low-nibble` | `15` | `15` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-phd-two-content-bytes"></a>`CHECK-NATIVE-PEN-JVM-phd-two-content-bytes` | `[18,52]` | `[18,52]` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-phd-shortened-content-not-rejected"></a>`CHECK-NATIVE-PEN-JVM-phd-shortened-content-not-rejected` | `2` | `2` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-phd-short-packet-error"></a>`CHECK-NATIVE-PEN-JVM-phd-short-packet-error` | `"NovoPenProtocolException"` | `"NovoPenProtocolException"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-control-abort-recognized"></a>`CHECK-NATIVE-PEN-JVM-control-abort-recognized` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-control-abort-marker"></a>`CHECK-NATIVE-PEN-JVM-control-abort-marker` | `true` | `true` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-control-abort-reason"></a>`CHECK-NATIVE-PEN-JVM-control-abort-reason` | `"aborted_by_pen"` | `"aborted_by_pen"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-control-unrelated-false"></a>`CHECK-NATIVE-PEN-JVM-control-unrelated-false` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-run-synthetic-short-association-fails"></a>`CHECK-NATIVE-PEN-JVM-run-synthetic-short-association-fails` | `false` | `false` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-run-failure-no-partial-records"></a>`CHECK-NATIVE-PEN-JVM-run-failure-no-partial-records` | `0` | `0` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-run-failure-phase"></a>`CHECK-NATIVE-PEN-JVM-run-failure-phase` | `"ASSOCIATION"` | `"ASSOCIATION"` | `0.0` | prošlo |
| <a id="check-native-pen-jvm-run-no-release-before-associated"></a>`CHECK-NATIVE-PEN-JVM-run-no-release-before-associated` | `false` | `false` | `0.0` | prošlo |

## Co tato sada nepřevzala

Úspěšný celý protokolový přenos a všechny větve RLRQ/RLRE/maxBatches jsou nadále zdrojově popsané. Neproběhl Android plugin, Flutter UI, databázový import, síť, fyzické NFC, změna pera ani klinické převzetí. Případ časného selhání run končí v asociaci a není úspěšným skenem. Starší kontroly importu a služeb se do těchto 53 případů nepřičítají.
