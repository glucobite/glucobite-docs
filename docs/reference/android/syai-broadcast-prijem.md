# Android Syai broadcast receiver — úplná reference pojmenovaných definic

[Reference](../README.md) · [Technický průchod](../../technika/syai-prijem-a-fronta.md) · [Dart fronta a přenos](../mobile/syai-fronta-a-prenos.md)

Úplná reference Android receiveru popisuje příjem broadcastu Syai, kontrolu tvaru, podpisová metadata a zápis do místní fronty. V předchozím APK 1.44.0+58 má receiver patnáct jednotek; v repozitáři (commit `2aef011b2`) a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, sedmnáct, nově `pripisZHealthConnect` a `zpracujData` pro [čtení z Health Connect](syai-health-connect.md). Jednotky jsou doplněny deklaracemi polí a konstant. Chování je ověřené čtením kódu; [stav vydání](../../zmeny/vydani.md) a skutečný průchod telefonem jsou samostatné doklady.

Manifest registruje receiver jako `exported=true` s jedinou akcí Syai a přidává package-visibility dotaz na `com.syai.tag`. To dovoluje příjem z jiné aplikace a čtení informací o nainstalovaném balíčku; nedokazuje původ jednotlivé zprávy.

<a id="symbol-937fcbc2cbd4ba5b"></a>

## `SyaiBroadcastReceiver`

Identita `SYMBOL-937fcbc2cbd4ba5b`.

```kotlin
class SyaiBroadcastReceiver : BroadcastReceiver()
```

Vstupní Android vrstva bez Flutteru, DB a sítě. Companion objekt drží akci, balíček Syai, názvy souborů, mez 200 000 B na díl, paměť 2000 časů, mez 524 288 znakových jednotek `String.length` vstupního `data` a 600 položek zprávy. První mez je bajtová, druhá není bajtová velikost JSON. V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají) companion navíc drží zámek ZAMEK; zápis z broadcastu i z čtenáře Health Connect probíhá vždy pod ním. Přibyl veřejný vstup pripisZHealthConnect a kontrola se přesunula do zpracujData, které vrací počet připsaných položek.

**Účinky a chyby:** zapisuje pouze do `filesDir/syai`; výjimky jednotlivých operací záměrně převádí na tiché ukončení nebo diagnostický čítač. Neověřuje 0,5–40 mmol/L ani budoucí čas. Od APK 1.46.0+60 (u majitele nainstalovaného 12. 11. 2026, stejný soubor je i v APK 1.46.2+62) zapisuje do fronty i vlákno syai-hc, serializace je zámkem ZAMEK.

<a id="symbol-a462f0cd1c593bc3"></a>

## `SyaiBroadcastReceiver.onReceive`

Identita `SYMBOL-a462f0cd1c593bc3`.

```kotlin
override fun onReceive(context: Context, intent: Intent)
```

Odmítne jinou akci a při chybějícím souboru `zapnuto` skončí bez zápisu i bez čítače. Jinak předá zprávu `zpracuj`. V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají) to dělá pod zámkem ZAMEK.

**Účinky a chyby:** celý vstup je v `try/catch Throwable`; selhání receiveru nesmí shodit hostitelskou aplikaci. Běží synchronně na hlavním vlákně; od APK 1.46.0+60 je zámkem serializovaný se zápisem z vlákna syai-hc.

<a id="symbol-31a29c009837e291"></a>

## `SyaiBroadcastReceiver.pripisZHealthConnect`

Identita `SYMBOL-31a29c009837e291`.

```kotlin
fun pripisZHealthConnect(context: Context, data: String): Int
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): druhý vstup přijímače pro čtenáře Health Connect. Bez souboru zapnuto vrátí 0. Jinak pod zámkem ZAMEK zavolá zpracujData(collection = entries, data, odesílatel = com.syai.tag) a vrátí počet připsaných položek.

**Účinky a chyby:** Stejné kontroly a zápis jako u broadcastu: tvar, deduplikace proti pripsano.txt, jeden append do fronty, čítače. Odesílatel je pevný řetězec com.syai.tag; otisk podpisu se doplní z nainstalované aplikace jako u broadcastu. Jakákoli výjimka (např. z appendu) vrátí −1; čtenář pak dávku neoznačí jako předanou. Návrat 0 znamená nic nového, Syai vypnuté nebo vše odmítnuto/duplicitní.

<a id="symbol-f722df3715c170a4"></a>

## `SyaiBroadcastReceiver.zpracuj`

Identita `SYMBOL-f722df3715c170a4`.

```kotlin
private fun zpracuj(context: Context, slozka: File, intent: Intent)
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): jen předá extra collection a data a odesílatele (Android 14+ sentFromPackage, jinak null) do zpracujData. V předchozím APK 1.44.0+58 dělá zpracuj kontrolu tvaru, deduplikaci a zápis samo (dřívější tělo).

**Účinky a chyby:** v repozitáři vlastní účinky nemá, vše dělá zpracujData; výjimku zachytí onReceive.

<a id="symbol-a8a8ea492bbd23c1"></a>

## `SyaiBroadcastReceiver.zpracujData`

Identita `SYMBOL-a8a8ea492bbd23c1`.

```kotlin
private fun zpracujData(context: Context, slozka: File, collection: String?, data: String?, odesilatel: String?): Int
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): vlastní kontrola a zápis zprávy, dříve v těle zpracuj. Kontroluje collection = entries, délku data nejvýš 524 288 znakových jednotek, JSON pole a nejvýš 600 položek. Jednou zjistí otisk podpisu, deduplikuje proti pripsano.txt, skládá úplné řádky a frontu připíše jedním zápisem; paměť deduplikace zapíše až po appendu. Vrací počet připsaných položek.

**Účinky a chyby:** Na konci vždy aktualizuje čítače (i při odmítnutém tvaru). Výjimka z pripisDoFronty se šíří volajícímu: onReceive ji spolkne, pripisZHealthConnect ji převede na −1. Pád mezi appendem a zápisem paměti může dát jen duplicitu. Append používá flush bez fsync.

<a id="symbol-17f8be465b222a9c"></a>

## `SyaiBroadcastReceiver.datePolozky`

Identita `SYMBOL-17f8be465b222a9c`.

```kotlin
private fun datePolozky(polozka: Any?): Long?
```

Vrátí kladné číselné `date` převedené na `Long`; desetinná část se při převodu ořízne. Konečnost `date` se samostatně nekontroluje. Jiný tvar, nečíselná nebo nekladná hodnota vrací `null`.

<a id="symbol-f3d9a630680c1cb9"></a>

## `SyaiBroadcastReceiver.nactiPripsano`

Identita `SYMBOL-f3d9a630680c1cb9`.

```kotlin
private fun nactiPripsano(slozka: File): ArrayList<Long>
```

Načte platná celá čísla z `pripsano.txt` v uloženém pořadí. Chybějící či nečitelný soubor znamená prázdnou paměť a tedy možné opětovné připsání; pozdější Dart deduplikace zůstává pojistkou.

<a id="symbol-df2cdaf288552a53"></a>

## `SyaiBroadcastReceiver.zapisPripsano`

Identita `SYMBOL-df2cdaf288552a53`.

```kotlin
private fun zapisPripsano(slozka: File, pamet: ArrayList<Long>)
```

Zapíše nejvýše posledních 2000 hodnot přes dočasný soubor a přejmenování.

**Účinky a chyby:** selhání ignoruje; paměť ovlivňuje pouze počet duplicit, ne dostupnost už připsaných řádků.

<a id="symbol-b62fedb945b1d211"></a>

## `SyaiBroadcastReceiver.radekFronty`

Identita `SYMBOL-b62fedb945b1d211`.

```kotlin
private fun radekFronty(polozka: Any?, odesilatel: String?, podpis: String?, slozka: File): String?
```

Přijme jen objekt `type=sgv` s číselným `date` a konečným `sgv`. Volitelnou `direction` uloží jen jako text do 32 znaků. Doplní nullable odesílatele/podpis a monotónní `prijato`.

**Hranice:** `sgv` zde není omezeno fyziologickým rozsahem a není převedeno na mmol/L.

<a id="symbol-2a1dcf716c5aa379"></a>

## `SyaiBroadcastReceiver.zjistiOdesilatele`

Identita `SYMBOL-2a1dcf716c5aa379`.

```kotlin
private fun zjistiOdesilatele(): String?
```

Na Androidu 14+ zkusí `sentFromPackage`, jinak vrací `null`. Nedostupnost či výjimka je neznámý údaj, nikoli odmítnutí zprávy.

<a id="symbol-efeb57b78d446463"></a>

## `SyaiBroadcastReceiver.otiskPodpisuSyai`

Identita `SYMBOL-efeb57b78d446463`.

```kotlin
private fun otiskPodpisuSyai(pm: PackageManager): String?
```

Načte podpis nainstalovaného `com.syai.tag`; pro více aktuálních signerů hashe seřadí a spojí čárkou, pro historii vezme poslední certifikát. Starší Android používá deprecated signatures API.

**Hranice:** `null` znamená nedostupnost/neviditelnost/chybu. Jde o podpis nainstalovaného balíčku, ne kryptografické svázání konkrétního Intentu.

<a id="symbol-5315bb5807bd5f95"></a>

## `SyaiBroadcastReceiver.sha256Hex`

Identita `SYMBOL-5315bb5807bd5f95`.

```kotlin
private fun sha256Hex(bajty: ByteArray): String
```

Vrátí SHA-256 jako 64 malých hex znaků. Funkce nemá I/O; selhání algoritmu by zachytil volající otisku.

<a id="symbol-5b4a49023ee7222d"></a>

## `SyaiBroadcastReceiver.dalsiPrijato`

Identita `SYMBOL-5b4a49023ee7222d`.

```kotlin
private fun dalsiPrijato(slozka: File): Long
```

Při prvním volání procesu obnoví poslední kurzor z konce aktuálního, případně nejnovějšího starého dílu. Nová hodnota je `max(systemTime, poslední+1)`.

**Hranice:** monotónnost je odvozena z nalezeného konce fronty a procesové proměnné; poškozený konec může obnovu snížit, idempotence podle času měření však zůstává samostatná.

<a id="symbol-6ba7593ac39bb6b8"></a>

## `SyaiBroadcastReceiver.posledniPrijatoZFronty`

Identita `SYMBOL-6ba7593ac39bb6b8`.

```kotlin
private fun posledniPrijatoZFronty(soubor: File): Long
```

Čte nejvýše posledních 4096 B, prochází neprázdné řádky odzadu a vrátí první čitelné `prijato`; jinak nulu.

**Hranice:** řádek přeříznutý začátkem 4096B okna se může nepodařit parsovat a přeskočí se.

<a id="symbol-338c98063ac35070"></a>

## `SyaiBroadcastReceiver.nejvyssiCisloDilu`

Identita `SYMBOL-338c98063ac35070`.

```kotlin
private fun nejvyssiCisloDilu(slozka: File): Int
```

Najde nejvyšší kladné číslo ve jménech `fronta.<N>.jsonl`. Aktuální `fronta.jsonl`, nečíselné a nesprávné názvy ignoruje; chyba výpisu vrací dosavadní maximum.

<a id="symbol-8c71b10685da0c2a"></a>

## `SyaiBroadcastReceiver.pripisDoFronty`

Identita `SYMBOL-8c71b10685da0c2a`.

```kotlin
private fun pripisDoFronty(slozka: File, text: String)
```

Před appendem otočí aktuální díl, pokud už je větší než 200 000 B, na nové nejvyšší číslo. Pak celý text připíše jedním otevřením streamu a flushne.

**Účinky a chyby:** nepoužívá `fsync` a nekontroluje návratovou hodnotu `renameTo`; při `false` append pokračuje do aktuálního dílu. Pokud cílové jméno už existuje, rotate se také neprovede. Výjimku zachytí až `onReceive`.

<a id="symbol-01ba8a6bd9feedbf"></a>

## `SyaiBroadcastReceiver.zapisCitace`

Identita `SYMBOL-01ba8a6bd9feedbf`.

```kotlin
private fun zapisCitace(slozka: File, prijato: Int, zahozenoTvar: Int, duplicit: Int)
```

Přičte počty přijatých, tvarově odmítnutých a duplicitních položek, počet zpráv a čas poslední zprávy. Poškozený starý JSON nahradí novým počítáním.

**Soukromí a chyby:** neukládá hodnoty ani časy měření; zapisuje přes dočasný soubor a chyby ignoruje.

