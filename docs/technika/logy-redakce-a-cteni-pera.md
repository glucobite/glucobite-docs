# Jak se rediguje technický text a ukládá čtení pera

[Úplné kontrakty 18 jednotek](../reference/mobile/logy-redakce-a-cteni-pera.md) · [Technická příručka](README.md) · [Kontrakt pera a NFC cesty](pero-kontrakt-a-nfc-cesty.md)

`log_redaction.dart` nahrazuje některé citlivé vzory v textu. `pen_read_log.dart` uchovává souhrn přidání logu čtení pera: odkud čtení přišlo, jak skončilo, délku a vybrané nativní stavy či počty. Kdy se hodnoty maskují, ukládají a exportují, určují konkrétní callerové.

Zdrojový stav byl přečten 5. listopadu 2026. Příklady jsou symbolické a **NOT_EXECUTED**; neběžela aplikace, regex redaktor, hash aplikace, generátor logů, NFC, preferences ani síť. Skutečné logy a identifikátory nebyly čteny. Zde popsaný kód neposkytuje formální ověření soukromí, anonymizaci nebo povolení exportovat libovolný text.

## 1. Tok od pera k exportu

`NovoPen6NfcDriver` přidává souhrn v několika koncových větvích: null výsledek kanálu, úspěch, `PlatformException` a obecná chyba. Při úspěchu předává `serialMask: maskSerial(serial)` a nativní `read_log`, pokud je mapou. Vybrané chybové větve předávají kód či typ chyby a délku v Dart vrstvě. Revize pokrývá pouze tato předání, nikoli znovu celý NFC protokol nebo výpočet dávek.

`DiagnosticsService` později získá `PenReadLog.exportLines()` a každý text před zápisem do diagnostického bufferu předá `_redact`, které deleguje na `redactTechnical`. Uložený souhrn a samotný výstup `exportLines` tedy ještě nejsou redigovaný diagnostický export. `ErrorTelemetry` a `DeviceContext` zase volají `sanitizeForTelemetry` nad vybranými textovými poli. Tento helper sám nedokládá sanitaci všech polí události, její souhlas nebo skutečné odeslání.

## 2. Co znamená otisk série

`maskSerial(String? serial)` vrací pro null a prázdno `sn#—`. Jinak vezme SHA256 z UTF8 předaného řetězce, z jeho lowercase hex podoby prvních osm znaků a přidá `sn#`. Chyba v try vede k `sn#?`. Nepřidává sůl, neprovádí `trim`, case normalization ani validaci formátu série.

Stejné vstupy zůstávají spojitelné a zkrácený otisk není garantovaně jedinečný. Nejde o anonymizaci, tajemství nebo záruku nemožnosti původní sérii odvodit. V tomto běhu se žádný aplikační hash ani skutečná série nepočítala.

<a id="calc-log-redaction-pipeline"></a>

## Pravidlo CALC-LOG-REDACTION-PIPELINE

`redactTechnical` vrátí empty input přímo; jinak postupně zpracuje:

1. Pragma key/rekey, Bearer, JWT-like řetězce, secret key/value a vybrané URL query klíče.
2. E-mailové tvary, série za serial klíčem a tvar rodného čísla.
3. Volnotextové klinické klíče, jednoslovné klinické hodnoty, čísla blízko klinického slova, těsné `bg` a vyjmenované jednotky.
4. Dlouhé souvislé číselné řady.

Pozdější pravidla vidí výsledek předchozích náhrad. Sedm callbacků zachová vybrané skupiny: prefix pragma, jméno klíče, případně klinické slovo a separátor. Ostatní pravidla používají pevný marker. Catch vrací `<redaction-failed>` místo původního textu; není to důkaz úspěšné sanitace každého jiného vstupu. Redaktor není JSON/URL parser, nevolá `maskMac` a nemá obecné vlastní pravidlo pro MAC či IP.

<a id="regexove-deklarace"></a>

### Regexové deklarace

Tyto literály jsou samotný algoritmus, nikoli skutečné tokeny, logy nebo pacientské vzorky. Zde se nevykonávaly. Přesný pattern umožňuje dohledat i hranice, které kratší slovní popis nepokrývá.


**`_rePragmaKey` — Pragma key/rekey.** Ignoruje case; zachová prefix. Hodnota končí podle patternu na whitespace, quote nebo středníku.

```dart
final RegExp _rePragmaKey =
    RegExp(r'''(pragma\s+(?:re)?key\s*=\s*)['"]?[^\s'";]+''',
        caseSensitive: false,);
```

**`_reBearer` — Bearer.** Ignoruje case; jen vyjmenované znaky, bez ověření tokenu.

```dart
final RegExp _reBearer =
    RegExp(r'bearer\s+[A-Za-z0-9._\-]+', caseSensitive: false);
```

**`_reJwt` — JWT-like.** Výchozí case-sensitive: prefix eyJ a alespoň deset vyjmenovaných znaků, bez validace struktury/podpisu.

```dart
final RegExp _reJwt = RegExp(r'eyJ[A-Za-z0-9._\-]{10,}');
```

**`_reSecretKv` — Secret key/value.** Ignoruje case; jen vyjmenované názvy klíčů. Hodnota s mezerami může zanechat suffix.

```dart
final RegExp _reSecretKv = RegExp(
  r'''\b(password|passwd|pwd|pin|token|secret|authorization|api[_-]?key|access[_-]?token|refresh[_-]?token|cipher[_-]?key|encryption[_-]?key|db[_-]?key)\b\s*[:=]\s*['"]?[^\s'",;}&]+''',
  caseSensitive: false,
);
```

**`_reUrlSecret` — URL query.** Ignoruje case; jen vyjmenované query názvy, bez percent-decoding či URL parseru.

```dart
final RegExp _reUrlSecret = RegExp(
  r'([?&](?:password|token|access_token|refresh_token|api_key|auth)=)[^&\s]+',
  caseSensitive: false,
);
```

**`_reEmail` — E-mail.** Ignoruje case; rozpoznává tvar, ne identitu nebo dostupnost adresy.

```dart
final RegExp _reEmail = RegExp(
  r'[A-Za-z0-9._%+\-]+@[A-Za-z0-9.\-]+\.[A-Za-z]{2,}',
  caseSensitive: false,
);
```

**`_reSerialKv` — Serial key/value.** Ignoruje case; hodnota nejméně čtyři alfanumerické/hyphen znaky. Underscore může zůstat mimo match.

```dart
final RegExp _reSerialKv = RegExp(
  r'''\b((?:pen[_ -]?|sensor[_ -]?|device[_ -]?)?serial(?:[_ -]?number)?|seriove[_ -]?cislo)\b\s*[:=]\s*['"]?([A-Za-z0-9][A-Za-z0-9\-]{3,})''',
  caseSensitive: false,
);
```

**`_reBirthNumber` — Rodné číslo-like.** Šest číslic, lomítko s volitelnou mezerou a tři až čtyři číslice; bez kontroly data/checksum.

```dart
final RegExp _reBirthNumber = RegExp(r'\b\d{6}\s*/\s*\d{3,4}\b');
```

**`_reLongDigits` — Dlouhé číslice.** Nejméně devět číslic s konkrétními word/dot hranicemi; ne všechny formátované telefony/ID.

```dart
final RegExp _reLongDigits = RegExp(r'(?<![\w.])\d{9,}(?![\w.])');
```

**`_rePhiKv` — Klinický klíč/hodnota.** Ignoruje case; vyjmenované klíče a jeden vymezený úsek hodnoty, bez klinického výpočtu či ověření.

```dart
final RegExp _rePhiKv = RegExp(
  r'''\b(glucose|glycemia|glykemie|bg|cgm|sgv|mmol|mgdl|carbs|sacharidy|sacharid|insulin|inzulin|bolus|basal|bazal|dose|davka|iob|cob|isf|icr|hba1c|weight|vaha|systolic|diastolic|tlak)\b\s*[:=]\s*['"]?[^\s'",;}\]&]+''',
  caseSensitive: false,
);
```

**`_rePhiFreeTextKv` — Volný text.** Ignoruje case; vezme mezery do stopznaku či hranice dalšího klíče. Názvy name/jméno mohou mít i neklinické použití.

```dart
final RegExp _rePhiFreeTextKv = RegExp(
  r'''\b(note|notes|poznamka|poznámka|comment|komentar|komentář|meal|jidlo|jídlo|food|potravina|name|jmeno|jméno)\b\s*[:=]\s*['"]?'''
  r'''(?:(?!\s+\w+\s*[:=])[^'"\n,;}\]&])*''',
  caseSensitive: false,
);
```

**`_rePhiNear` — Slovo blízko čísla.** Ignoruje case; omezené prefixy a nejvýše dvacet povolených spojovacích znaků bez číslice/newline/dvojtečky/tečky/lomítka.

```dart
final RegExp _rePhiNear = RegExp(
  r'\b(glyk\w*|glucose\w*|cukr\w*|sacharid\w*|carb\w*|davk\w*|bolus\w*|bazal\w*|basal\w*|inzul\w*|insulin\w*|hmotnost\w*|vah\w*|tlak\w*|cgm|sgv|iob|cob|hba1c)([^\d\n:./]{0,20})\d{1,4}([.,]\d{1,2})?\b',
  caseSensitive: false,
);
```

**`_rePhiBg` — Těsné bg.** Ignoruje case; nejvýše jeden vyjmenovaný oddělovač a omezený číselný tvar.

```dart
final RegExp _rePhiBg =
    RegExp(r'\bbg[ _\-=:]?\d{1,3}([.,]\d{1,2})?\b', caseSensitive: false);
```

**`_reGlucoseUnit` — Glukózová jednotka.** Ignoruje case; vyjmenované mmol/mgdl tvary s omezenými číslicemi/desetinami.

```dart
final RegExp _reGlucoseUnit = RegExp(
  r'\b\d{1,3}([.,]\d{1,2})?\s*(mmol\s*/?\s*l|mmol|mg\s*/?\s*dl)\b',
  caseSensitive: false,
);
```

**`_reCarbsUnit` — Sacharidová jednotka.** Ignoruje case; celočíselný tvar následovaný g a prefixem sacharid/carb.

```dart
final RegExp _reCarbsUnit =
    RegExp(r'\b\d{1,4}\s*g\s*(sacharid\w*|carb\w*)', caseSensitive: false);
```

**`_reInsulinUnit` — Inzulinová jednotka.** Výchozí case-sensitive; U/IU se liší od samotného lowercase u. Jen vyjmenované jednotkové tvary.

```dart
final RegExp _reInsulinUnit =
    RegExp(r'\b\d{1,3}([.,]\d{1,2})?\s*(IU|U\b|j\.|jednotek|jednotky)');
```

Text může stále obsahovat nepokrytý údaj. Bare série bez serial klíče může zůstat; krátká obecná čísla se často zachovají, dlouhé řady mohou být nahrazeny. Náhrady nemusejí zachovat platný JSON ani původní oddělovač. Secret callback například převede dvojtečku na `=`.

**Příklady — NOT_EXECUTED:** u symbolického `password='A B'` může zůstat suffix ` B'`, protože secret pattern skončí na mezeře. U `serial=DEVICE_A` se zpracuje prefix `DEVICE`, zatímco `_A` zůstane; v `serial=DEVICE-A` je hyphen součástí povolené hodnoty. Samotné `12 U` a `12 u` se liší pro case-sensitive insulin-unit regex. Jde o vymyšlené algoritmické příklady, nikoli skutečné údaje, dávky nebo pozorovaný incident.

### Délkový limit telemetrie

`sanitizeForTelemetry` nejprve vrátí null pro nullable input, potom rediguje a provede `trim`. Empty po trim vrátí jako null. Až následně porovná `red.length` s `maxLen` a případně zavolá `substring(0, maxLen)`.

Pro neprázdný redigovaný text a nulový limit proto může vrátit prázdný **nenull** řetězec. Záporný limit není validován a může vyhodit chybu rozsahu mimo catch redaktoru. Bounded telemetrický caller doložil například 80/60 a konstanty 600/4000/600/300; DeviceContext používá 16 a konstanty 30/60/60/40. Z funkční meze nelze usoudit, že běžná aplikace skutečně předala záporný limit.

Podle dočteného lokálního primárního Dart API počítá `String.length` UTF16 code units, nikoli bajty, fyzické řádky nebo obecně viditelné znaky. Zkrácení nezajišťuje celistvost markeru, například může uříznout i `<phi>`. Samotný `redactTechnical` délkový limit nemá; aplikuje jej až wrapper.

<a id="calc-pen-read-log-retention"></a>

## Pravidlo CALC-PEN-READ-LOG-RETENTION

### Pole záznamu

`append` vytvoří `at`, `source` a `outcome`. `at` je `toIso8601String()` dodaného `DateTime? now`, nebo aktuálního času, bez vlastní konverze na UTC. Nenull `code`, `serialMask` a `dartDurationMs` přidá jako `code`, `serial`, `dart_ms`. Argument `serialMask` se uloží beze změny: jeho název maskování nevynucuje.

Z nativní mapy se převezmou pouze následující klíče s hodnotou typu `num`, `bool` nebo `String`. Null, mapy a listy se nepřebírají. Je to filtr tvaru, ne obsahu: libovolný povolený `model` typu `String` se zde sám nerediguje.

| Povolený nativní klíč |
| --- |
| `phase` |
| `end_reason` |
| `exchanges` |
| `transceives` |
| `batches` |
| `duration_ms` |
| `valid_count` |
| `unknown_count` |
| `exponent_anomalies` |
| `non_ok_status` |
| `release_sent` |
| `release_confirmed` |
| `released_by_pen` |
| `aborted_by_pen` |
| `rlre_sent` |
| `error_class` |
| `model` |

V tomto seznamu nejsou samostatná pole velikosti dávky nebo času dávky. Přesto obsah povoleného stringu nemusí být automaticky necitlivý. Skutečný success caller již posílá hashový marker série, ale obecný append jej nekontroluje.

### Počet, čas a souběh

Metoda zkopíruje dosavadní `List<String>` z preferences, připojí JSON text a odstraňuje prvek s indexem 0, dokud délka není nejvýše 50. Potom volá `setStringList`. Cap počítá uložené řetězce, nikoli bajty nebo úspěšně dekódované mapy. Nerozhoduje stáří timestampu ani časové řazení; vadný starý JSON může dál zabírat jednu položku.

Append má potlačující catch a vrací `Future<void>`. Místní primární SharedPreferences API poskytuje z `setStringList` hodnotu `Future<bool>`, kterou tato metoda nepoužije. Caller tedy z výsledku nedostává potvrzení zápisu či důvod selhání. Chybí vlastní retry, lock a transakční merge. Mezi načtením seznamu a voláním setStringList zde není await. Přečtený legacy SharedPreferences2.5.5 setter synchronně aktualizuje cache stejného izolátu před návratem platformního Future, takže běžné dvě append ve stejném izolátu tímto postupem samy nedokládají přepsání stejného snapshotu. Vlastní lock ani transakční merge mezi oddělenými či zastaralými cache a platformním úložištěm však třída neposkytuje. Skutečná ztráta dat nebyla pozorována.

Pevný prefs klíč neobsahuje účet/server/pero. Třída sama neprovádí account filter ani mazání při změně účtu; případný jiný úklid aplikace se zde neposuzuje znovu. „Trvalý log“ tak nemá být vykládán jako neztratitelný audit s transakční nebo časovou garancí.

### Čtení a textový výstup

`entries` přečte seznam, zavolá `_decode` a vynechá neúspěšné jednotlivé položky. `_decode` přijme JSON objekt převoditelný na `Map<String, Object?>`; nevyžaduje at/source/outcome a nevaliduje vnořené hodnoty podle protokolového schématu. Neznámé klíče nebo vnitřní listy mohou v přijaté mapě zůstat. Chyba celkového načtení vrací prázdný seznam, nerozlišitelný od skutečného prázdna. Čtení neaplikuje další cap50, sort, účetní filtr nebo redakci.

`formatEntry` začne at/source/outcome, pro null doplní otazník. Pak v přesném pořadí volá lokální kv pro dvacet dvojic:

| Výstupní label | Klíč mapy |
| --- | --- |
| `code` | `code` |
| `model` | `model` |
| `pero` | `serial` |
| `faze` | `phase` |
| `konec` | `end_reason` |
| `ms` | `duration_ms` |
| `dart_ms` | `dart_ms` |
| `vymen` | `exchanges` |
| `apdu` | `transceives` |
| `davek_zaznamu` | `batches` |
| `platne` | `valid_count` |
| `bez_velikosti` | `unknown_count` |
| `exponent_mimo` | `exponent_anomalies` |
| `sw_mimo_9000` | `non_ok_status` |
| `rlrq` | `release_sent` |
| `rlre_od_pera` | `release_confirmed` |
| `pero_ukoncilo` | `released_by_pen` |
| `pero_abrt` | `aborted_by_pen` |
| `nase_rlre` | `rlre_sent` |
| `chyba` | `error_class` |

`kv` přeskočí null a prázdnou textovou interpolaci. Nulu a false nepřeskakuje, whitespace netrimuje. Mutuje pouze lokální `StringBuffer`, ne mapu nebo preferences. Včetně labelu `pero` se předaná hodnota pouze zapíše na text, bez nové redakce či hashe.

`exportLines` vrací jeden prvek `List<String>` na mapu od entries. Nevytváří soubor a nic neuploaduje. Newline uvnitř vstupního textového pole se neescapuje: jeden element nemusí znamenat jeden fyzický řádek. Formátování nemá vlastní catch pro libovolnou chybu převodu na text; další redakci aplikuje až diagnostics caller.

## Hranice tohoto výkladu

Každá jednotka má úplný kontrakt a vlastní příklad v [referenci](../reference/mobile/logy-redakce-a-cteni-pera.md). Přečtené lokální dependency dokládají pouze uvedené API, nikoli skutečně sestavenou či nainstalovanou verzi telefonu. Regexy a tabulky jsou algoritmus, ne obsah skutečných logů.

Nepřejímal se znovu `maskMac`, nativní protokol pera, celý export, souhlas/fronta telemetrie ani serverová redakce. Není doložen konkrétní únik, incident, úspěšný export či odeslání. Zdrojové meze maskování, délky a souběhu vysvětlují vlastní helpery a nemění aplikaci nebo její pravidla ochrany dat.
