# Převzatá knihovna health a dohledatelnost inventáře

[Vlastní úpravy](health-fork.md) · [Údržba](../../vyvoj/health-fork.md) · [Health Connect](../../uzivatel/health-connect.md)

Vlastník: mobilní a nativní integrace. Platnost: [jediná matice vydání](../../zmeny/vydani.md). Skupinový záznam třetí strany je odůvodněný přesným porovnáním s připnutým oficiálním archivem; neznamená osobní obsahový audit všech převzatých funkcí, klinické schválení ani podporu každé upstream platformy v GlucoBite.

## Původ, verze a licence

Základ: `health` 13.3.1, publikovaný Technical University of Denmark / CARP, [oficiální metadata vydání](https://pub.dev/api/packages/health/versions/13.3.1), [archiv tohoto vydání](https://pub.dev/api/archives/health-13.3.1.tar.gz), [verzovaná stránka balíčku](https://pub.dev/packages/health/versions/13.3.1). Archivový SHA-256 byl ověřen proti metadatům a archiv je neměnně uložen v pracovní evidenci. Přesný technický otisk zůstává v manifestu.

Licence souboru `LICENSE` je MIT, copyright 2020 Technical University of Denmark (DTU). Vyžaduje zachování copyrightu a licenčního oznámení; neposkytuje záruku. Toto doložení původu neurčuje licenci celého GlucoBite. Upstream iOS a Dart části jsou zde nezměněné; skutečná podpora aplikace se určuje samostatně v matici vydání.

## Co bylo porovnáno

Vybraný strom zahrnuje celý vendor `android/`, `ios/`, `lib/` a pět přesných metadatových souborů `pubspec.yaml`, `LICENSE`, `README.md`, `CHANGELOG.md`, `analysis_options.yaml`. Upstream vývojové `example/` a `test/` nejsou součástí tohoto vendoringu ani počtu. Z 38 současných souborů je 32 byte-identických, pět upravených a jeden vlastní nový. Vlastní README/verze/patch jsou navíc místní údržbová metadata.

| Soubor ve vendoringu | Výsledek proti archivu |
|---|---|
| `CHANGELOG.md` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `LICENSE` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `README.md` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `analysis_options.yaml` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/build.gradle` | Změněný; vlastní jednotky popsány individuálně. |
| `android/gradle.properties` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/gradle/wrapper/gradle-wrapper.properties` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/settings.gradle` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/AndroidManifest.xml` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/kotlin/cachet/plugins/health/GlucoBiteSafety.kt` | Vlastní nový soubor, v upstream archivu není. |
| `android/src/main/kotlin/cachet/plugins/health/HealthConstants.kt` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | Změněný; vlastní jednotky popsány individuálně. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | Změněný; vlastní jednotky popsány individuálně. |
| `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | Změněný; vlastní jednotky popsány individuálně. |
| `android/src/main/kotlin/cachet/plugins/health/HealthRecordingFilter.kt` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthConstants.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthDataOperations.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthDataReader.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthDataWriter.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthPlugin.h` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthPlugin.m` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/HealthUtilities.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/Classes/SwiftHealthPlugin.swift` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `ios/health.podspec` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/health.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/health.g.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/health.json.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/functions.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/health_changes.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/health_data_point.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/health_plugin.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/health_value_types.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/heath_data_types.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `lib/src/workout_summary.dart` | Byte-identický upstream; odůvodněná převzatá skupina. |
| `pubspec.yaml` | Změněný; vlastní jednotky popsány individuálně. |

## Jak číst počty

Starší inventář má 383 identit: **13 vlastních** odkazuje do [individuální reference](health-fork.md), **370 převzatých** zůstává v následujícím dohledatelném seznamu. Přesnější aktuální Kotlin projekce má 92 primárních deklarací, z nichž 22 vlastních zahrnuje původních 13 a devět doplněných callbacků; 70 ostatních je textově shodných s upstream deklarací. Tyto dvě projekce se překrývají a nesčítají se. Tři vlastní property jsou sekundární deklarace, nikoli další funkce.

Skupina 370 zahrnuje také nezměněné metody uvnitř tří upravených tříd. Shoda celého nezměněného souboru proto není jediný důvod seskupení: u těchto metod je doložená přesná shoda těla s archivovým protějškem. Ze shody se neodvozuje stejné chování celého okolního scope, který vlastní plugin změnil.

## Zachované identity převzatých jednotek

Každý řádek zachovává staré ID a zdrojový symbol. Významem skupiny je původní knihovní API, serializace, nativní převody, čtení, zápis, mazání a pomocné kontrakty; vlastní GlucoBite změny pod tuto skupinu nespadají. Dostupnost konkrétního API se musí hodnotit u volajícího.

| Stabilní ID | Soubor | Převzatý symbol |
|---|---|---|
| <a id="symbol-4a5a576cec5523c2"></a>`SYMBOL-4a5a576cec5523c2` | `lib/health.g.dart` | `_$HealthDataPointFromJson` |
| <a id="symbol-14cff75a71ff63b9"></a>`SYMBOL-14cff75a71ff63b9` | `lib/health.g.dart` | `_$HealthDataPointToJson` |
| <a id="symbol-1b1d21491ce36119"></a>`SYMBOL-1b1d21491ce36119` | `lib/health.g.dart` | `_$HealthValueFromJson` |
| <a id="symbol-44be44b363c825d5"></a>`SYMBOL-44be44b363c825d5` | `lib/health.g.dart` | `_$HealthValueToJson` |
| <a id="symbol-e5e6a2286dfb0541"></a>`SYMBOL-e5e6a2286dfb0541` | `lib/health.g.dart` | `_$NumericHealthValueFromJson` |
| <a id="symbol-f9f9780df97955bc"></a>`SYMBOL-f9f9780df97955bc` | `lib/health.g.dart` | `_$NumericHealthValueToJson` |
| <a id="symbol-3f949406170677ae"></a>`SYMBOL-3f949406170677ae` | `lib/health.g.dart` | `_$AudiogramHealthValueFromJson` |
| <a id="symbol-7c97334c79838a91"></a>`SYMBOL-7c97334c79838a91` | `lib/health.g.dart` | `_$AudiogramHealthValueFromJson.@map:1` |
| <a id="symbol-69461ae30d09d412"></a>`SYMBOL-69461ae30d09d412` | `lib/health.g.dart` | `_$AudiogramHealthValueFromJson.@map:2` |
| <a id="symbol-d9dcb42ea583b53e"></a>`SYMBOL-d9dcb42ea583b53e` | `lib/health.g.dart` | `_$AudiogramHealthValueFromJson.@map:3` |
| <a id="symbol-0bfb435bc0c6b6c6"></a>`SYMBOL-0bfb435bc0c6b6c6` | `lib/health.g.dart` | `_$AudiogramHealthValueToJson` |
| <a id="symbol-79fb269cd0ece8be"></a>`SYMBOL-79fb269cd0ece8be` | `lib/health.g.dart` | `_$WorkoutHealthValueFromJson` |
| <a id="symbol-5508df893ff634b3"></a>`SYMBOL-5508df893ff634b3` | `lib/health.g.dart` | `_$WorkoutHealthValueToJson` |
| <a id="symbol-72e2e2a14850c3c2"></a>`SYMBOL-72e2e2a14850c3c2` | `lib/health.g.dart` | `_$WorkoutRouteLocationFromJson` |
| <a id="symbol-2e4272de99c1d26a"></a>`SYMBOL-2e4272de99c1d26a` | `lib/health.g.dart` | `_$WorkoutRouteLocationToJson` |
| <a id="symbol-95714b11b765ef4b"></a>`SYMBOL-95714b11b765ef4b` | `lib/health.g.dart` | `_$WorkoutRouteHealthValueFromJson` |
| <a id="symbol-9278d6b64081c3cd"></a>`SYMBOL-9278d6b64081c3cd` | `lib/health.g.dart` | `_$WorkoutRouteHealthValueFromJson.@map:1` |
| <a id="symbol-41ac8f8da4fdfd4d"></a>`SYMBOL-41ac8f8da4fdfd4d` | `lib/health.g.dart` | `_$WorkoutRouteHealthValueToJson` |
| <a id="symbol-c78c4f6823e422a7"></a>`SYMBOL-c78c4f6823e422a7` | `lib/health.g.dart` | `_$WorkoutRouteHealthValueToJson.@map:1` |
| <a id="symbol-589d9d0686813030"></a>`SYMBOL-589d9d0686813030` | `lib/health.g.dart` | `_$ElectrocardiogramHealthValueFromJson` |
| <a id="symbol-127fad5ed7b7d737"></a>`SYMBOL-127fad5ed7b7d737` | `lib/health.g.dart` | `_$ElectrocardiogramHealthValueFromJson.@map:1` |
| <a id="symbol-69d3cb86cdb3a6e8"></a>`SYMBOL-69d3cb86cdb3a6e8` | `lib/health.g.dart` | `_$ElectrocardiogramHealthValueToJson` |
| <a id="symbol-fb0fcdf8e88337a4"></a>`SYMBOL-fb0fcdf8e88337a4` | `lib/health.g.dart` | `_$ElectrocardiogramHealthValueToJson.@map:1` |
| <a id="symbol-5bb080fb12f61c49"></a>`SYMBOL-5bb080fb12f61c49` | `lib/health.g.dart` | `_$ElectrocardiogramVoltageValueFromJson` |
| <a id="symbol-c85b4159d3093fcc"></a>`SYMBOL-c85b4159d3093fcc` | `lib/health.g.dart` | `_$ElectrocardiogramVoltageValueToJson` |
| <a id="symbol-41247e590b8d62bc"></a>`SYMBOL-41247e590b8d62bc` | `lib/health.g.dart` | `_$InsulinDeliveryHealthValueFromJson` |
| <a id="symbol-23055341abc1f284"></a>`SYMBOL-23055341abc1f284` | `lib/health.g.dart` | `_$InsulinDeliveryHealthValueToJson` |
| <a id="symbol-5c319ab2ec54dea0"></a>`SYMBOL-5c319ab2ec54dea0` | `lib/health.g.dart` | `_$NutritionHealthValueFromJson` |
| <a id="symbol-4354080eca388303"></a>`SYMBOL-4354080eca388303` | `lib/health.g.dart` | `_$NutritionHealthValueToJson` |
| <a id="symbol-288ff95153f0ef77"></a>`SYMBOL-288ff95153f0ef77` | `lib/health.g.dart` | `_$ActivityIntensityHealthValueFromJson` |
| <a id="symbol-4a0538b0ef187977"></a>`SYMBOL-4a0538b0ef187977` | `lib/health.g.dart` | `_$ActivityIntensityHealthValueToJson` |
| <a id="symbol-fda40d982185a972"></a>`SYMBOL-fda40d982185a972` | `lib/health.g.dart` | `_$SkinTemperatureHealthValueFromJson` |
| <a id="symbol-0475d64ea769a833"></a>`SYMBOL-0475d64ea769a833` | `lib/health.g.dart` | `_$SkinTemperatureHealthValueToJson` |
| <a id="symbol-250c83e55250f169"></a>`SYMBOL-250c83e55250f169` | `lib/health.g.dart` | `_$MenstruationFlowHealthValueFromJson` |
| <a id="symbol-72d4c7b4522f2f58"></a>`SYMBOL-72d4c7b4522f2f58` | `lib/health.g.dart` | `_$MenstruationFlowHealthValueToJson` |
| <a id="symbol-eff13b3bcc4d18c2"></a>`SYMBOL-eff13b3bcc4d18c2` | `lib/health.g.dart` | `_$WorkoutSummaryFromJson` |
| <a id="symbol-dda19d233614f77c"></a>`SYMBOL-dda19d233614f77c` | `lib/health.g.dart` | `_$WorkoutSummaryToJson` |
| <a id="symbol-dd40a44f99c4c84e"></a>`SYMBOL-dd40a44f99c4c84e` | `lib/health.json.dart` | `_registerFromJsonFunctions` |
| <a id="symbol-ea6afa85314d3139"></a>`SYMBOL-ea6afa85314d3139` | `lib/src/functions.dart` | `HealthException` |
| <a id="symbol-fb7cbc3df620fce8"></a>`SYMBOL-fb7cbc3df620fce8` | `lib/src/functions.dart` | `HealthException.new` |
| <a id="symbol-d9492ec2dde74974"></a>`SYMBOL-d9492ec2dde74974` | `lib/src/functions.dart` | `HealthException.toString` |
| <a id="symbol-fc1c05d06b184d7f"></a>`SYMBOL-fc1c05d06b184d7f` | `lib/src/functions.dart` | `HealthConnectSdkStatus` |
| <a id="symbol-ed11486979465f1a"></a>`SYMBOL-ed11486979465f1a` | `lib/src/functions.dart` | `HealthConnectSdkStatus.new` |
| <a id="symbol-9969ead54820f699"></a>`SYMBOL-9969ead54820f699` | `lib/src/functions.dart` | `HealthConnectSdkStatus.fromNativeValue` |
| <a id="symbol-859f727f5f316626"></a>`SYMBOL-859f727f5f316626` | `lib/src/functions.dart` | `HealthConnectSdkStatus.fromNativeValue.@firstWhere:1` |
| <a id="symbol-796e24f744705eaa"></a>`SYMBOL-796e24f744705eaa` | `lib/src/functions.dart` | `HealthConnectSdkStatus.fromNativeValue.@orElse:1` |
| <a id="symbol-e541e14d56989619"></a>`SYMBOL-e541e14d56989619` | `lib/src/health_changes.dart` | `HealthChangeType` |
| <a id="symbol-c85be74a14e2515d"></a>`SYMBOL-c85be74a14e2515d` | `lib/src/health_changes.dart` | `_healthDataTypeFromName` |
| <a id="symbol-eb94a34a4d02a828"></a>`SYMBOL-eb94a34a4d02a828` | `lib/src/health_changes.dart` | `HealthChange` |
| <a id="symbol-78ad0c40ceeb4f9c"></a>`SYMBOL-78ad0c40ceeb4f9c` | `lib/src/health_changes.dart` | `HealthChange._` |
| <a id="symbol-556466807ba198c0"></a>`SYMBOL-556466807ba198c0` | `lib/src/health_changes.dart` | `HealthChange.fromMethodChannel` |
| <a id="symbol-2207f04c889a52a0"></a>`SYMBOL-2207f04c889a52a0` | `lib/src/health_changes.dart` | `HealthChange.fromMethodChannel.@firstWhere:1` |
| <a id="symbol-21230c9edfc8ae54"></a>`SYMBOL-21230c9edfc8ae54` | `lib/src/health_changes.dart` | `HealthChange.fromMethodChannel.@orElse:1` |
| <a id="symbol-ad2806a48fab0062"></a>`SYMBOL-ad2806a48fab0062` | `lib/src/health_changes.dart` | `HealthChangesResponse` |
| <a id="symbol-ea63beaeda37e8c6"></a>`SYMBOL-ea63beaeda37e8c6` | `lib/src/health_changes.dart` | `HealthChangesResponse.new` |
| <a id="symbol-d18c9775716aa954"></a>`SYMBOL-d18c9775716aa954` | `lib/src/health_changes.dart` | `HealthChangesResponse.upsertedDataPoints` |
| <a id="symbol-1de6728c11f0ec7f"></a>`SYMBOL-1de6728c11f0ec7f` | `lib/src/health_changes.dart` | `HealthChangesResponse.upsertedDataPoints.@where:1` |
| <a id="symbol-fc7fe86f5fab3408"></a>`SYMBOL-fc7fe86f5fab3408` | `lib/src/health_changes.dart` | `HealthChangesResponse.upsertedDataPoints.@map:1` |
| <a id="symbol-a4ba41daabf8535e"></a>`SYMBOL-a4ba41daabf8535e` | `lib/src/health_changes.dart` | `HealthChangesResponse.deletedRecordIds` |
| <a id="symbol-af5137f1462bbf17"></a>`SYMBOL-af5137f1462bbf17` | `lib/src/health_changes.dart` | `HealthChangesResponse.deletedRecordIds.@where:1` |
| <a id="symbol-e3cc9a7bd0320362"></a>`SYMBOL-e3cc9a7bd0320362` | `lib/src/health_changes.dart` | `HealthChangesResponse.deletedRecordIds.@map:1` |
| <a id="symbol-692af2a7e3f87546"></a>`SYMBOL-692af2a7e3f87546` | `lib/src/health_changes.dart` | `HealthChangesResponse.fromMethodChannel` |
| <a id="symbol-7b8386a6a61c0913"></a>`SYMBOL-7b8386a6a61c0913` | `lib/src/health_changes.dart` | `HealthChangesResponse.fromMethodChannel.@map:1` |
| <a id="symbol-bdc6ca73ab42600b"></a>`SYMBOL-bdc6ca73ab42600b` | `lib/src/health_data_point.dart` | `HealthPlatformType` |
| <a id="symbol-431a89d0afe1aade"></a>`SYMBOL-431a89d0afe1aade` | `lib/src/health_data_point.dart` | `HealthDataPoint` |
| <a id="symbol-094bc34e732cec00"></a>`SYMBOL-094bc34e732cec00` | `lib/src/health_data_point.dart` | `HealthDataPoint.typeString` |
| <a id="symbol-55913dbfb730eeeb"></a>`SYMBOL-55913dbfb730eeeb` | `lib/src/health_data_point.dart` | `HealthDataPoint.unitString` |
| <a id="symbol-7555a730552a8d9f"></a>`SYMBOL-7555a730552a8d9f` | `lib/src/health_data_point.dart` | `HealthDataPoint.new` |
| <a id="symbol-58e9c70f8fba2298"></a>`SYMBOL-58e9c70f8fba2298` | `lib/src/health_data_point.dart` | `HealthDataPoint._convertMinutes` |
| <a id="symbol-d83bbc35c4ab5461"></a>`SYMBOL-d83bbc35c4ab5461` | `lib/src/health_data_point.dart` | `HealthDataPoint.fromJson` |
| <a id="symbol-07dc4f57aad5645f"></a>`SYMBOL-07dc4f57aad5645f` | `lib/src/health_data_point.dart` | `HealthDataPoint.toJson` |
| <a id="symbol-70ce3e4865c5c74b"></a>`SYMBOL-70ce3e4865c5c74b` | `lib/src/health_data_point.dart` | `HealthDataPoint.fromHealthDataPoint` |
| <a id="symbol-7acc610ea8bb3471"></a>`SYMBOL-7acc610ea8bb3471` | `lib/src/health_data_point.dart` | `HealthDataPoint.fromHealthDataPoint.@firstWhere:1` |
| <a id="symbol-6e3f9dce3a218930"></a>`SYMBOL-6e3f9dce3a218930` | `lib/src/health_data_point.dart` | `HealthDataPoint.fromHealthDataPoint.@orElse:1` |
| <a id="symbol-32dc5037807324d1"></a>`SYMBOL-32dc5037807324d1` | `lib/src/health_data_point.dart` | `HealthDataPoint.toString` |
| <a id="symbol-ae0f12d1b9f370fe"></a>`SYMBOL-ae0f12d1b9f370fe` | `lib/src/health_data_point.dart` | `HealthDataPoint.==` |
| <a id="symbol-7af93ccd6a86d7d5"></a>`SYMBOL-7af93ccd6a86d7d5` | `lib/src/health_data_point.dart` | `HealthDataPoint.hashCode` |
| <a id="symbol-e89be7c329843388"></a>`SYMBOL-e89be7c329843388` | `lib/src/health_plugin.dart` | `Health` |
| <a id="symbol-a6d31cecc09c30ca"></a>`SYMBOL-a6d31cecc09c30ca` | `lib/src/health_plugin.dart` | `Health.new` |
| <a id="symbol-e1e0a49401182789"></a>`SYMBOL-e1e0a49401182789` | `lib/src/health_plugin.dart` | `Health.healthConnectSdkStatus` |
| <a id="symbol-1ff4bb8830efd952"></a>`SYMBOL-1ff4bb8830efd952` | `lib/src/health_plugin.dart` | `Health.platformType` |
| <a id="symbol-066a9cc916831dc0"></a>`SYMBOL-066a9cc916831dc0` | `lib/src/health_plugin.dart` | `Health.deviceId` |
| <a id="symbol-5a2c4e6cab704d65"></a>`SYMBOL-5a2c4e6cab704d65` | `lib/src/health_plugin.dart` | `Health.configure` |
| <a id="symbol-b4c0c0b9f2f0a232"></a>`SYMBOL-b4c0c0b9f2f0a232` | `lib/src/health_plugin.dart` | `Health.isDataTypeAvailable` |
| <a id="symbol-9722122a13f66026"></a>`SYMBOL-9722122a13f66026` | `lib/src/health_plugin.dart` | `Health._checkIfDataTypeAvailableOnDevice` |
| <a id="symbol-426a76be4ca0c8e1"></a>`SYMBOL-426a76be4ca0c8e1` | `lib/src/health_plugin.dart` | `Health.hasPermissions` |
| <a id="symbol-5dc9f024dc746cd1"></a>`SYMBOL-5dc9f024dc746cd1` | `lib/src/health_plugin.dart` | `Health.hasPermissions.@map:1` |
| <a id="symbol-67511636efcf45ae"></a>`SYMBOL-67511636efcf45ae` | `lib/src/health_plugin.dart` | `Health.hasPermissions.@map:2` |
| <a id="symbol-3dd28e3e22848234"></a>`SYMBOL-3dd28e3e22848234` | `lib/src/health_plugin.dart` | `Health.revokePermissions` |
| <a id="symbol-8bab2e334015df60"></a>`SYMBOL-8bab2e334015df60` | `lib/src/health_plugin.dart` | `Health.getHealthConnectSdkStatus` |
| <a id="symbol-1cee98d31b95a197"></a>`SYMBOL-1cee98d31b95a197` | `lib/src/health_plugin.dart` | `Health.isHealthConnectAvailable` |
| <a id="symbol-9f665eca7bf3b5ef"></a>`SYMBOL-9f665eca7bf3b5ef` | `lib/src/health_plugin.dart` | `Health.installHealthConnect` |
| <a id="symbol-5c103a345eec4e4c"></a>`SYMBOL-5c103a345eec4e4c` | `lib/src/health_plugin.dart` | `Health._checkIfHealthConnectAvailableOnAndroid` |
| <a id="symbol-61e061a5b69af5c6"></a>`SYMBOL-61e061a5b69af5c6` | `lib/src/health_plugin.dart` | `Health.isHealthDataHistoryAvailable` |
| <a id="symbol-2c258f9eacde8607"></a>`SYMBOL-2c258f9eacde8607` | `lib/src/health_plugin.dart` | `Health.isHealthDataHistoryAuthorized` |
| <a id="symbol-47b83aa1ec2b2a4a"></a>`SYMBOL-47b83aa1ec2b2a4a` | `lib/src/health_plugin.dart` | `Health.requestHealthDataHistoryAuthorization` |
| <a id="symbol-8eda099e32b509d8"></a>`SYMBOL-8eda099e32b509d8` | `lib/src/health_plugin.dart` | `Health.isHealthDataInBackgroundAvailable` |
| <a id="symbol-6bb86519c4511913"></a>`SYMBOL-6bb86519c4511913` | `lib/src/health_plugin.dart` | `Health.isHealthDataInBackgroundAuthorized` |
| <a id="symbol-25eb55b77741fa17"></a>`SYMBOL-25eb55b77741fa17` | `lib/src/health_plugin.dart` | `Health.requestHealthDataInBackgroundAuthorization` |
| <a id="symbol-66ee35cb63173856"></a>`SYMBOL-66ee35cb63173856` | `lib/src/health_plugin.dart` | `Health.isSkinTemperatureAvailable` |
| <a id="symbol-f327740f5e013f06"></a>`SYMBOL-f327740f5e013f06` | `lib/src/health_plugin.dart` | `Health.requestAuthorization` |
| <a id="symbol-131803f547a877aa"></a>`SYMBOL-131803f547a877aa` | `lib/src/health_plugin.dart` | `Health.requestAuthorization.@map:1` |
| <a id="symbol-8ec32ab0d3f83e88"></a>`SYMBOL-8ec32ab0d3f83e88` | `lib/src/health_plugin.dart` | `Health.requestAuthorization.@map:2` |
| <a id="symbol-cab47db74e3dd502"></a>`SYMBOL-cab47db74e3dd502` | `lib/src/health_plugin.dart` | `Health._handleBMI` |
| <a id="symbol-b0ae8cd113a56668"></a>`SYMBOL-b0ae8cd113a56668` | `lib/src/health_plugin.dart` | `Health._handleWorkoutRoute` |
| <a id="symbol-f8cb01e5c88e6eed"></a>`SYMBOL-f8cb01e5c88e6eed` | `lib/src/health_plugin.dart` | `Health._normalizeTypesForChanges` |
| <a id="symbol-9f9ff2e2af4d92d0"></a>`SYMBOL-9f9ff2e2af4d92d0` | `lib/src/health_plugin.dart` | `Health._computeAndroidBMI` |
| <a id="symbol-29002251f73bd0c1"></a>`SYMBOL-29002251f73bd0c1` | `lib/src/health_plugin.dart` | `Health.writeHealthData` |
| <a id="symbol-86eb555337aa67d6"></a>`SYMBOL-86eb555337aa67d6` | `lib/src/health_plugin.dart` | `Health.writeActivityIntensity` |
| <a id="symbol-a21b6c9101c1fbc1"></a>`SYMBOL-a21b6c9101c1fbc1` | `lib/src/health_plugin.dart` | `Health.delete` |
| <a id="symbol-ca6b96c6909080d4"></a>`SYMBOL-ca6b96c6909080d4` | `lib/src/health_plugin.dart` | `Health.deleteByUUID` |
| <a id="symbol-a7c2342c0de47ba7"></a>`SYMBOL-a7c2342c0de47ba7` | `lib/src/health_plugin.dart` | `Health.deleteByClientRecordId` |
| <a id="symbol-4fc07ca2d301229d"></a>`SYMBOL-4fc07ca2d301229d` | `lib/src/health_plugin.dart` | `Health.writeBloodPressure` |
| <a id="symbol-fb15fcf99556b711"></a>`SYMBOL-fb15fcf99556b711` | `lib/src/health_plugin.dart` | `Health.writeBloodOxygen` |
| <a id="symbol-66be39de79bbdb46"></a>`SYMBOL-66be39de79bbdb46` | `lib/src/health_plugin.dart` | `Health.writeMeal` |
| <a id="symbol-8708c4fd55166c29"></a>`SYMBOL-8708c4fd55166c29` | `lib/src/health_plugin.dart` | `Health.writeMenstruationFlow` |
| <a id="symbol-a17acd252d1c2756"></a>`SYMBOL-a17acd252d1c2756` | `lib/src/health_plugin.dart` | `Health.writeAudiogram` |
| <a id="symbol-f1b4cf8808c6cea8"></a>`SYMBOL-f1b4cf8808c6cea8` | `lib/src/health_plugin.dart` | `Health.writeInsulinDelivery` |
| <a id="symbol-e864d7faf9a12991"></a>`SYMBOL-e864d7faf9a12991` | `lib/src/health_plugin.dart` | `Health.getHealthDataByUUID` |
| <a id="symbol-87fcb2fccfe87210"></a>`SYMBOL-87fcb2fccfe87210` | `lib/src/health_plugin.dart` | `Health.getHealthDataFromTypes` |
| <a id="symbol-f25d33b723a39e6c"></a>`SYMBOL-f25d33b723a39e6c` | `lib/src/health_plugin.dart` | `Health.getHealthIntervalDataFromTypes` |
| <a id="symbol-9e6ab12fc8d6c572"></a>`SYMBOL-9e6ab12fc8d6c572` | `lib/src/health_plugin.dart` | `Health.getHealthAggregateDataFromTypes` |
| <a id="symbol-f00af16300485201"></a>`SYMBOL-f00af16300485201` | `lib/src/health_plugin.dart` | `Health.getChangesToken` |
| <a id="symbol-2186a8ae6aad3b44"></a>`SYMBOL-2186a8ae6aad3b44` | `lib/src/health_plugin.dart` | `Health.getChangesToken.@map:1` |
| <a id="symbol-34fbdb725a5bfeaa"></a>`SYMBOL-34fbdb725a5bfeaa` | `lib/src/health_plugin.dart` | `Health.getChanges` |
| <a id="symbol-8cf945b521059e31"></a>`SYMBOL-8cf945b521059e31` | `lib/src/health_plugin.dart` | `Health._prepareQuery` |
| <a id="symbol-8c439f5a2e536cb8"></a>`SYMBOL-8c439f5a2e536cb8` | `lib/src/health_plugin.dart` | `Health._prepareIntervalQuery` |
| <a id="symbol-e204f3721ef6c05e"></a>`SYMBOL-e204f3721ef6c05e` | `lib/src/health_plugin.dart` | `Health._prepareAggregateQuery` |
| <a id="symbol-7877329e985381d4"></a>`SYMBOL-7877329e985381d4` | `lib/src/health_plugin.dart` | `Health._dataQuery` |
| <a id="symbol-34e96eedd98fb099"></a>`SYMBOL-34e96eedd98fb099` | `lib/src/health_plugin.dart` | `Health._dataQuery.@map:1` |
| <a id="symbol-895ba038a0dc3033"></a>`SYMBOL-895ba038a0dc3033` | `lib/src/health_plugin.dart` | `Health._dataQueryByUUID` |
| <a id="symbol-6084365b2ff06c46"></a>`SYMBOL-6084365b2ff06c46` | `lib/src/health_plugin.dart` | `Health._dataIntervalQuery` |
| <a id="symbol-af23c6aa46c9328d"></a>`SYMBOL-af23c6aa46c9328d` | `lib/src/health_plugin.dart` | `Health._dataIntervalQuery.@map:1` |
| <a id="symbol-5def4b70875fba69"></a>`SYMBOL-5def4b70875fba69` | `lib/src/health_plugin.dart` | `Health._dataAggregateQuery` |
| <a id="symbol-ec53f284e8cdf372"></a>`SYMBOL-ec53f284e8cdf372` | `lib/src/health_plugin.dart` | `Health._dataAggregateQuery.@map:1` |
| <a id="symbol-422231b3c487dea3"></a>`SYMBOL-422231b3c487dea3` | `lib/src/health_plugin.dart` | `Health._parse` |
| <a id="symbol-42fd50a22569c6df"></a>`SYMBOL-42fd50a22569c6df` | `lib/src/health_plugin.dart` | `Health._parse.@map:1` |
| <a id="symbol-caba2cdef3056da5"></a>`SYMBOL-caba2cdef3056da5` | `lib/src/health_plugin.dart` | `Health.removeDuplicates` |
| <a id="symbol-40ea7562ac695b47"></a>`SYMBOL-40ea7562ac695b47` | `lib/src/health_plugin.dart` | `Health.getTotalStepsInInterval` |
| <a id="symbol-b965eda936ee1726"></a>`SYMBOL-b965eda936ee1726` | `lib/src/health_plugin.dart` | `Health._alignValue` |
| <a id="symbol-573fc614b946b8a2"></a>`SYMBOL-573fc614b946b8a2` | `lib/src/health_plugin.dart` | `Health.writeWorkoutData` |
| <a id="symbol-b1c2bc728a1797b2"></a>`SYMBOL-b1c2bc728a1797b2` | `lib/src/health_plugin.dart` | `Health.startWorkoutRoute` |
| <a id="symbol-4aeaa883a3a34aff"></a>`SYMBOL-4aeaa883a3a34aff` | `lib/src/health_plugin.dart` | `Health.insertWorkoutRouteData` |
| <a id="symbol-f1383ddd2601d6f3"></a>`SYMBOL-f1383ddd2601d6f3` | `lib/src/health_plugin.dart` | `Health.finishWorkoutRoute` |
| <a id="symbol-84195dab08505199"></a>`SYMBOL-84195dab08505199` | `lib/src/health_plugin.dart` | `Health.discardWorkoutRoute` |
| <a id="symbol-2162f46593582e67"></a>`SYMBOL-2162f46593582e67` | `lib/src/health_plugin.dart` | `Health._isOnIOS` |
| <a id="symbol-3d323c8ef865e41d"></a>`SYMBOL-3d323c8ef865e41d` | `lib/src/health_plugin.dart` | `Health._isOnAndroid` |
| <a id="symbol-b0299511a7ffa798"></a>`SYMBOL-b0299511a7ffa798` | `lib/src/health_plugin.dart` | `_serializeWorkoutRouteLocationForNative` |
| <a id="symbol-d64ac2ced2ba1a0b"></a>`SYMBOL-d64ac2ced2ba1a0b` | `lib/src/health_plugin.dart` | `_serializeWorkoutRouteLocationForNative.addIfNotNull` |
| <a id="symbol-f5be1d5175bc96bb"></a>`SYMBOL-f5be1d5175bc96bb` | `lib/src/health_value_types.dart` | `HealthValue` |
| <a id="symbol-f7ee2688b20cdf51"></a>`SYMBOL-f7ee2688b20cdf51` | `lib/src/health_value_types.dart` | `HealthValue.new` |
| <a id="symbol-15cb39ffa60e33b9"></a>`SYMBOL-15cb39ffa60e33b9` | `lib/src/health_value_types.dart` | `HealthValue.fromJsonFunction` |
| <a id="symbol-ff724c9a26e902f2"></a>`SYMBOL-ff724c9a26e902f2` | `lib/src/health_value_types.dart` | `HealthValue.fromJson` |
| <a id="symbol-5f4b05fbef1c0a39"></a>`SYMBOL-5f4b05fbef1c0a39` | `lib/src/health_value_types.dart` | `HealthValue.toJson` |
| <a id="symbol-1144acaa3f58dffe"></a>`SYMBOL-1144acaa3f58dffe` | `lib/src/health_value_types.dart` | `NumericHealthValue` |
| <a id="symbol-4a77f5815870fdd8"></a>`SYMBOL-4a77f5815870fdd8` | `lib/src/health_value_types.dart` | `NumericHealthValue.new` |
| <a id="symbol-e7f10d974005db0b"></a>`SYMBOL-e7f10d974005db0b` | `lib/src/health_value_types.dart` | `NumericHealthValue.fromHealthDataPoint` |
| <a id="symbol-6cfb8df1a753c93a"></a>`SYMBOL-6cfb8df1a753c93a` | `lib/src/health_value_types.dart` | `NumericHealthValue.toString` |
| <a id="symbol-8e14a3bf3ab1aac3"></a>`SYMBOL-8e14a3bf3ab1aac3` | `lib/src/health_value_types.dart` | `NumericHealthValue.fromJsonFunction` |
| <a id="symbol-c4cfc901b990c6ca"></a>`SYMBOL-c4cfc901b990c6ca` | `lib/src/health_value_types.dart` | `NumericHealthValue.fromJson` |
| <a id="symbol-9389c7871f6e13cc"></a>`SYMBOL-9389c7871f6e13cc` | `lib/src/health_value_types.dart` | `NumericHealthValue.toJson` |
| <a id="symbol-57d11a2aa2b6b2d7"></a>`SYMBOL-57d11a2aa2b6b2d7` | `lib/src/health_value_types.dart` | `NumericHealthValue.==` |
| <a id="symbol-e51cb0bd2625c95f"></a>`SYMBOL-e51cb0bd2625c95f` | `lib/src/health_value_types.dart` | `NumericHealthValue.hashCode` |
| <a id="symbol-132a84d654b50d56"></a>`SYMBOL-132a84d654b50d56` | `lib/src/health_value_types.dart` | `AudiogramHealthValue` |
| <a id="symbol-56a5c954a6d40c3b"></a>`SYMBOL-56a5c954a6d40c3b` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.new` |
| <a id="symbol-d1667f545444d003"></a>`SYMBOL-d1667f545444d003` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.fromHealthDataPoint` |
| <a id="symbol-331757b290fc0160"></a>`SYMBOL-331757b290fc0160` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.toString` |
| <a id="symbol-bd656c99433e37ba"></a>`SYMBOL-bd656c99433e37ba` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.fromJsonFunction` |
| <a id="symbol-21812d4f895a4def"></a>`SYMBOL-21812d4f895a4def` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.fromJson` |
| <a id="symbol-689eefa6508f6b6b"></a>`SYMBOL-689eefa6508f6b6b` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.toJson` |
| <a id="symbol-24f9d08760ede937"></a>`SYMBOL-24f9d08760ede937` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.==` |
| <a id="symbol-384b28e306a02427"></a>`SYMBOL-384b28e306a02427` | `lib/src/health_value_types.dart` | `AudiogramHealthValue.hashCode` |
| <a id="symbol-363abdc46fbd596e"></a>`SYMBOL-363abdc46fbd596e` | `lib/src/health_value_types.dart` | `WorkoutHealthValue` |
| <a id="symbol-5a93b7b1f71747d6"></a>`SYMBOL-5a93b7b1f71747d6` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.new` |
| <a id="symbol-f037de9b8f0b2e0b"></a>`SYMBOL-f037de9b8f0b2e0b` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint` |
| <a id="symbol-a015290d3e8dd170"></a>`SYMBOL-a015290d3e8dd170` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint.@firstWhere:1` |
| <a id="symbol-c343a2fc5415c1b8"></a>`SYMBOL-c343a2fc5415c1b8` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint.@orElse:1` |
| <a id="symbol-6efa1623cf6fd459"></a>`SYMBOL-6efa1623cf6fd459` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint.@firstWhere:2` |
| <a id="symbol-5a84822e717b75dd"></a>`SYMBOL-5a84822e717b75dd` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint.@firstWhere:3` |
| <a id="symbol-3b604e84a6797b77"></a>`SYMBOL-3b604e84a6797b77` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromHealthDataPoint.@firstWhere:4` |
| <a id="symbol-87b7df1d66da5d06"></a>`SYMBOL-87b7df1d66da5d06` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromJsonFunction` |
| <a id="symbol-5bc06b2326d040f9"></a>`SYMBOL-5bc06b2326d040f9` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.fromJson` |
| <a id="symbol-7c03702e258d8bc9"></a>`SYMBOL-7c03702e258d8bc9` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.toJson` |
| <a id="symbol-a7800cd1fd5d968b"></a>`SYMBOL-a7800cd1fd5d968b` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.toString` |
| <a id="symbol-e0cd634f3a3326f6"></a>`SYMBOL-e0cd634f3a3326f6` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.==` |
| <a id="symbol-5b3446615f02c256"></a>`SYMBOL-5b3446615f02c256` | `lib/src/health_value_types.dart` | `WorkoutHealthValue.hashCode` |
| <a id="symbol-c18cd9923248b711"></a>`SYMBOL-c18cd9923248b711` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation` |
| <a id="symbol-0ab2ac66b6a29d4c"></a>`SYMBOL-0ab2ac66b6a29d4c` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.new` |
| <a id="symbol-6555b17ff6739206"></a>`SYMBOL-6555b17ff6739206` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.fromHealthDataPoint` |
| <a id="symbol-b58cb0c2f52facc0"></a>`SYMBOL-b58cb0c2f52facc0` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation._timestampFrom` |
| <a id="symbol-7744ff39d9c38a99"></a>`SYMBOL-7744ff39d9c38a99` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation._nullableDouble` |
| <a id="symbol-25793c418bd79cb3"></a>`SYMBOL-25793c418bd79cb3` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.fromJsonFunction` |
| <a id="symbol-b85ba8328c22c2a9"></a>`SYMBOL-b85ba8328c22c2a9` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.fromJson` |
| <a id="symbol-fb9bd8fd554493b3"></a>`SYMBOL-fb9bd8fd554493b3` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.toJson` |
| <a id="symbol-2e930f88c88d3214"></a>`SYMBOL-2e930f88c88d3214` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.==` |
| <a id="symbol-a46ffb4dd0c82f3b"></a>`SYMBOL-a46ffb4dd0c82f3b` | `lib/src/health_value_types.dart` | `WorkoutRouteLocation.hashCode` |
| <a id="symbol-36e3168047284b46"></a>`SYMBOL-36e3168047284b46` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue` |
| <a id="symbol-f6b94586c66e3ec8"></a>`SYMBOL-f6b94586c66e3ec8` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.new` |
| <a id="symbol-153f1686cd746a38"></a>`SYMBOL-153f1686cd746a38` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.fromHealthDataPoint` |
| <a id="symbol-088c94df5008e610"></a>`SYMBOL-088c94df5008e610` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.fromHealthDataPoint.@map:1` |
| <a id="symbol-af42448a3f14467e"></a>`SYMBOL-af42448a3f14467e` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.fromJsonFunction` |
| <a id="symbol-df1df71c6b2cb341"></a>`SYMBOL-df1df71c6b2cb341` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.fromJson` |
| <a id="symbol-e4b552fe68d28997"></a>`SYMBOL-e4b552fe68d28997` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.toJson` |
| <a id="symbol-fd429352ce77cf0d"></a>`SYMBOL-fd429352ce77cf0d` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.toString` |
| <a id="symbol-abfd183fc4262394"></a>`SYMBOL-abfd183fc4262394` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.==` |
| <a id="symbol-4c444df37b663ea0"></a>`SYMBOL-4c444df37b663ea0` | `lib/src/health_value_types.dart` | `WorkoutRouteHealthValue.hashCode` |
| <a id="symbol-8bc159d05e0dcfab"></a>`SYMBOL-8bc159d05e0dcfab` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue` |
| <a id="symbol-4bf8a78da26c0ffc"></a>`SYMBOL-4bf8a78da26c0ffc` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.new` |
| <a id="symbol-950305cf30684f67"></a>`SYMBOL-950305cf30684f67` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.fromJsonFunction` |
| <a id="symbol-b00927f19ef97273"></a>`SYMBOL-b00927f19ef97273` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.fromJson` |
| <a id="symbol-46dc02ad186c866e"></a>`SYMBOL-46dc02ad186c866e` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.toJson` |
| <a id="symbol-61ea265ee1c90c7c"></a>`SYMBOL-61ea265ee1c90c7c` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.fromHealthDataPoint` |
| <a id="symbol-1c1614f3111e2984"></a>`SYMBOL-1c1614f3111e2984` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.fromHealthDataPoint.@map:1` |
| <a id="symbol-9a64291ccde92161"></a>`SYMBOL-9a64291ccde92161` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.fromHealthDataPoint.@firstWhere:1` |
| <a id="symbol-096a66e9849a8d8a"></a>`SYMBOL-096a66e9849a8d8a` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.==` |
| <a id="symbol-d8f9a0e0728e84d1"></a>`SYMBOL-d8f9a0e0728e84d1` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.hashCode` |
| <a id="symbol-7ccc28f0c9429573"></a>`SYMBOL-7ccc28f0c9429573` | `lib/src/health_value_types.dart` | `ElectrocardiogramHealthValue.toString` |
| <a id="symbol-ec459026ca603e5d"></a>`SYMBOL-ec459026ca603e5d` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue` |
| <a id="symbol-06695487b72d80e8"></a>`SYMBOL-06695487b72d80e8` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.new` |
| <a id="symbol-dbc2de355137f7e8"></a>`SYMBOL-dbc2de355137f7e8` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.fromHealthDataPoint` |
| <a id="symbol-a7aec83b2aee6d7e"></a>`SYMBOL-a7aec83b2aee6d7e` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.fromJsonFunction` |
| <a id="symbol-882bf8b544ec635e"></a>`SYMBOL-882bf8b544ec635e` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.fromJson` |
| <a id="symbol-2f33d52c48d57a67"></a>`SYMBOL-2f33d52c48d57a67` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.toJson` |
| <a id="symbol-4c1ff8c453f9cc3c"></a>`SYMBOL-4c1ff8c453f9cc3c` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.==` |
| <a id="symbol-7cd62b68adbbc137"></a>`SYMBOL-7cd62b68adbbc137` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.hashCode` |
| <a id="symbol-c1a4f9965e4f6f15"></a>`SYMBOL-c1a4f9965e4f6f15` | `lib/src/health_value_types.dart` | `ElectrocardiogramVoltageValue.toString` |
| <a id="symbol-3624acb4c06c9d39"></a>`SYMBOL-3624acb4c06c9d39` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue` |
| <a id="symbol-b02baaeb40c374e0"></a>`SYMBOL-b02baaeb40c374e0` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.new` |
| <a id="symbol-698a2128a9235661"></a>`SYMBOL-698a2128a9235661` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.fromHealthDataPoint` |
| <a id="symbol-f88c60b4c100f118"></a>`SYMBOL-f88c60b4c100f118` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.fromJsonFunction` |
| <a id="symbol-54d8d71969795a77"></a>`SYMBOL-54d8d71969795a77` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.fromJson` |
| <a id="symbol-d071cf5724c5e2c8"></a>`SYMBOL-d071cf5724c5e2c8` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.toJson` |
| <a id="symbol-3aab1c25e5cd3980"></a>`SYMBOL-3aab1c25e5cd3980` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.==` |
| <a id="symbol-7dd028b3bebec0e4"></a>`SYMBOL-7dd028b3bebec0e4` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.hashCode` |
| <a id="symbol-d0d086601856d926"></a>`SYMBOL-d0d086601856d926` | `lib/src/health_value_types.dart` | `InsulinDeliveryHealthValue.toString` |
| <a id="symbol-62ad358e7cc0c58a"></a>`SYMBOL-62ad358e7cc0c58a` | `lib/src/health_value_types.dart` | `NutritionHealthValue` |
| <a id="symbol-4cac8e876051a59b"></a>`SYMBOL-4cac8e876051a59b` | `lib/src/health_value_types.dart` | `NutritionHealthValue.new` |
| <a id="symbol-55e131772d0dc2c0"></a>`SYMBOL-55e131772d0dc2c0` | `lib/src/health_value_types.dart` | `NutritionHealthValue.fromJsonFunction` |
| <a id="symbol-d65ce1031c498661"></a>`SYMBOL-d65ce1031c498661` | `lib/src/health_value_types.dart` | `NutritionHealthValue.fromJson` |
| <a id="symbol-2b78d63877ca514d"></a>`SYMBOL-2b78d63877ca514d` | `lib/src/health_value_types.dart` | `NutritionHealthValue.toJson` |
| <a id="symbol-425b73a68159da49"></a>`SYMBOL-425b73a68159da49` | `lib/src/health_value_types.dart` | `NutritionHealthValue.fromHealthDataPoint` |
| <a id="symbol-2c7932fc22d73fd1"></a>`SYMBOL-2c7932fc22d73fd1` | `lib/src/health_value_types.dart` | `NutritionHealthValue.fromHealthDataPoint.@forEach:1` |
| <a id="symbol-a5d83a4ea5a3401f"></a>`SYMBOL-a5d83a4ea5a3401f` | `lib/src/health_value_types.dart` | `NutritionHealthValue.toString` |
| <a id="symbol-db0a6cc814444817"></a>`SYMBOL-db0a6cc814444817` | `lib/src/health_value_types.dart` | `NutritionHealthValue.==` |
| <a id="symbol-c3472cc9b452ddda"></a>`SYMBOL-c3472cc9b452ddda` | `lib/src/health_value_types.dart` | `NutritionHealthValue.hashCode` |
| <a id="symbol-075e589101a29c29"></a>`SYMBOL-075e589101a29c29` | `lib/src/health_value_types.dart` | `ActivityIntensityLevel` |
| <a id="symbol-5f4e0e8889fb06ad"></a>`SYMBOL-5f4e0e8889fb06ad` | `lib/src/health_value_types.dart` | `ActivityIntensityLevel.fromAndroidValue` |
| <a id="symbol-97e236834d5bed2c"></a>`SYMBOL-97e236834d5bed2c` | `lib/src/health_value_types.dart` | `ActivityIntensityLevel.toAndroidValue` |
| <a id="symbol-08e01812f6a09b3c"></a>`SYMBOL-08e01812f6a09b3c` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue` |
| <a id="symbol-fda6bf14ed2ccbe7"></a>`SYMBOL-fda6bf14ed2ccbe7` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.new` |
| <a id="symbol-30304c622ab47870"></a>`SYMBOL-30304c622ab47870` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.fromHealthDataPoint` |
| <a id="symbol-aeb97e0ebedfb4d2"></a>`SYMBOL-aeb97e0ebedfb4d2` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.fromJsonFunction` |
| <a id="symbol-eec38b0f833b8ed5"></a>`SYMBOL-eec38b0f833b8ed5` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.fromJson` |
| <a id="symbol-6e563d7b16a70b45"></a>`SYMBOL-6e563d7b16a70b45` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.toJson` |
| <a id="symbol-373945b628fc2ecb"></a>`SYMBOL-373945b628fc2ecb` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.==` |
| <a id="symbol-d0443f9a996bb9e0"></a>`SYMBOL-d0443f9a996bb9e0` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.hashCode` |
| <a id="symbol-6dabe7414500fee9"></a>`SYMBOL-6dabe7414500fee9` | `lib/src/health_value_types.dart` | `ActivityIntensityHealthValue.toString` |
| <a id="symbol-b5f425b83a37be4a"></a>`SYMBOL-b5f425b83a37be4a` | `lib/src/health_value_types.dart` | `SkinTemperatureMeasurementLocation` |
| <a id="symbol-c26427c7ff14c0ed"></a>`SYMBOL-c26427c7ff14c0ed` | `lib/src/health_value_types.dart` | `SkinTemperatureMeasurementLocation.fromAndroidValue` |
| <a id="symbol-ade7c81168aaaee7"></a>`SYMBOL-ade7c81168aaaee7` | `lib/src/health_value_types.dart` | `SkinTemperatureMeasurementLocation.toAndroidValue` |
| <a id="symbol-82d7496a7cf5097c"></a>`SYMBOL-82d7496a7cf5097c` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue` |
| <a id="symbol-fdb3b59bde929338"></a>`SYMBOL-fdb3b59bde929338` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.new` |
| <a id="symbol-467e270574245055"></a>`SYMBOL-467e270574245055` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.temperature` |
| <a id="symbol-0cc15af6cd962201"></a>`SYMBOL-0cc15af6cd962201` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.fromHealthDataPoint` |
| <a id="symbol-2ff37ac2eb1d5809"></a>`SYMBOL-2ff37ac2eb1d5809` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.fromHealthDataPoint.@firstWhere:1` |
| <a id="symbol-01b5607b92217fd2"></a>`SYMBOL-01b5607b92217fd2` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.fromHealthDataPoint.@orElse:1` |
| <a id="symbol-3a414243a6959623"></a>`SYMBOL-3a414243a6959623` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.fromJsonFunction` |
| <a id="symbol-b3c9fb18573f27cb"></a>`SYMBOL-b3c9fb18573f27cb` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.fromJson` |
| <a id="symbol-e993e328dd29a935"></a>`SYMBOL-e993e328dd29a935` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.toJson` |
| <a id="symbol-9f0d4d09a691065f"></a>`SYMBOL-9f0d4d09a691065f` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.==` |
| <a id="symbol-e8efec9b27282946"></a>`SYMBOL-e8efec9b27282946` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.hashCode` |
| <a id="symbol-ca66e424f88e9abd"></a>`SYMBOL-ca66e424f88e9abd` | `lib/src/health_value_types.dart` | `SkinTemperatureHealthValue.toString` |
| <a id="symbol-071f0f26912d5556"></a>`SYMBOL-071f0f26912d5556` | `lib/src/health_value_types.dart` | `MenstrualFlow` |
| <a id="symbol-dc346c5ec7c7dee8"></a>`SYMBOL-dc346c5ec7c7dee8` | `lib/src/health_value_types.dart` | `MenstrualFlow.fromHealthConnect` |
| <a id="symbol-24d35f2f48331db0"></a>`SYMBOL-24d35f2f48331db0` | `lib/src/health_value_types.dart` | `MenstrualFlow.fromHealthKit` |
| <a id="symbol-3210b0b728c594c4"></a>`SYMBOL-3210b0b728c594c4` | `lib/src/health_value_types.dart` | `MenstrualFlow.toHealthConnect` |
| <a id="symbol-ec91567a60b72c4f"></a>`SYMBOL-ec91567a60b72c4f` | `lib/src/health_value_types.dart` | `RecordingMethod` |
| <a id="symbol-3634d700bd59bbbb"></a>`SYMBOL-3634d700bd59bbbb` | `lib/src/health_value_types.dart` | `RecordingMethod.fromInt` |
| <a id="symbol-358c01e37b5ff812"></a>`SYMBOL-358c01e37b5ff812` | `lib/src/health_value_types.dart` | `RecordingMethod.toInt` |
| <a id="symbol-741d1084a9a40111"></a>`SYMBOL-741d1084a9a40111` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue` |
| <a id="symbol-960a929b59cef1db"></a>`SYMBOL-960a929b59cef1db` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.new` |
| <a id="symbol-8f539db842bcc62b"></a>`SYMBOL-8f539db842bcc62b` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.toString` |
| <a id="symbol-42e7035c049426c5"></a>`SYMBOL-42e7035c049426c5` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.fromHealthDataPoint` |
| <a id="symbol-9605debf0e427bde"></a>`SYMBOL-9605debf0e427bde` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.fromJsonFunction` |
| <a id="symbol-42b5eebc4625a50c"></a>`SYMBOL-42b5eebc4625a50c` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.fromJson` |
| <a id="symbol-902a48357a2e1c87"></a>`SYMBOL-902a48357a2e1c87` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.toJson` |
| <a id="symbol-f4ba9bf585334ab6"></a>`SYMBOL-f4ba9bf585334ab6` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.==` |
| <a id="symbol-b919dfb806afdd31"></a>`SYMBOL-b919dfb806afdd31` | `lib/src/health_value_types.dart` | `MenstruationFlowHealthValue.hashCode` |
| <a id="symbol-c03b08cfa313cd45"></a>`SYMBOL-c03b08cfa313cd45` | `lib/src/heath_data_types.dart` | `HealthDataType` |
| <a id="symbol-734b591155eb2b44"></a>`SYMBOL-734b591155eb2b44` | `lib/src/heath_data_types.dart` | `HealthDataAccess` |
| <a id="symbol-1032dacfdfac20c4"></a>`SYMBOL-1032dacfdfac20c4` | `lib/src/heath_data_types.dart` | `HealthDataUnit` |
| <a id="symbol-ebd9b13833d9a68f"></a>`SYMBOL-ebd9b13833d9a68f` | `lib/src/heath_data_types.dart` | `HealthWorkoutActivityType` |
| <a id="symbol-7ac875bc4a6a47d6"></a>`SYMBOL-7ac875bc4a6a47d6` | `lib/src/heath_data_types.dart` | `MealType` |
| <a id="symbol-97d42e770c213b5e"></a>`SYMBOL-97d42e770c213b5e` | `lib/src/heath_data_types.dart` | `ElectrocardiogramClassification` |
| <a id="symbol-6b4c7e83ffa9dbae"></a>`SYMBOL-6b4c7e83ffa9dbae` | `lib/src/heath_data_types.dart` | `InsulinDeliveryReason` |
| <a id="symbol-8160a53e19cd205c"></a>`SYMBOL-8160a53e19cd205c` | `lib/src/heath_data_types.dart` | `ElectrocardiogramClassificationValue` |
| <a id="symbol-9aa3cdec81d37299"></a>`SYMBOL-9aa3cdec81d37299` | `lib/src/heath_data_types.dart` | `ElectrocardiogramClassificationValue.value` |
| <a id="symbol-b061d29187427bab"></a>`SYMBOL-b061d29187427bab` | `lib/src/workout_summary.dart` | `WorkoutSummary` |
| <a id="symbol-2d3c0da1acc05100"></a>`SYMBOL-2d3c0da1acc05100` | `lib/src/workout_summary.dart` | `WorkoutSummary.new` |
| <a id="symbol-3536428dffce8023"></a>`SYMBOL-3536428dffce8023` | `lib/src/workout_summary.dart` | `WorkoutSummary.fromHealthDataPoint` |
| <a id="symbol-98d219336f35f86a"></a>`SYMBOL-98d219336f35f86a` | `lib/src/workout_summary.dart` | `WorkoutSummary.fromJson` |
| <a id="symbol-1bf8f9f058906d90"></a>`SYMBOL-1bf8f9f058906d90` | `lib/src/workout_summary.dart` | `WorkoutSummary.toJson` |
| <a id="symbol-11a4ce1562bab510"></a>`SYMBOL-11a4ce1562bab510` | `lib/src/workout_summary.dart` | `WorkoutSummary.toString` |
| <a id="symbol-af1e2e36665bb8b3"></a>`SYMBOL-af1e2e36665bb8b3` | `android/src/main/kotlin/cachet/plugins/health/HealthConstants.kt` | `HealthConstants` |
| <a id="symbol-c33a7262c993d690"></a>`SYMBOL-c33a7262c993d690` | `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | `HealthDataChanges` |
| <a id="symbol-c4a993af37d2ee48"></a>`SYMBOL-c4a993af37d2ee48` | `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | `HealthDataChanges.getChangesToken` |
| <a id="symbol-be6ce3ac28b2a88f"></a>`SYMBOL-be6ce3ac28b2a88f` | `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | `HealthDataChanges.getChanges` |
| <a id="symbol-cfdfcb26aa050b51"></a>`SYMBOL-cfdfcb26aa050b51` | `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | `HealthDataChanges.dataTypesForRecord` |
| <a id="symbol-c4701cd1395b864b"></a>`SYMBOL-c4701cd1395b864b` | `android/src/main/kotlin/cachet/plugins/health/HealthDataChanges.kt` | `HealthDataChanges.convertWorkoutRecord` |
| <a id="symbol-263af0a066304d4e"></a>`SYMBOL-263af0a066304d4e` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter` |
| <a id="symbol-a08d3017d4027701"></a>`SYMBOL-a08d3017d4027701` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter.convertRecord` |
| <a id="symbol-388e78148f74ff76"></a>`SYMBOL-388e78148f74ff76` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter.createInstantRecord` |
| <a id="symbol-ffb8e5571e1af33c"></a>`SYMBOL-ffb8e5571e1af33c` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter.createIntervalRecord` |
| <a id="symbol-0d92cf6a3a0d5c64"></a>`SYMBOL-0d92cf6a3a0d5c64` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter.createBaseRecord` |
| <a id="symbol-303973f53bb4c20a"></a>`SYMBOL-303973f53bb4c20a` | `android/src/main/kotlin/cachet/plugins/health/HealthDataConverter.kt` | `HealthDataConverter.convertRecordStage` |
| <a id="symbol-5ade8a8c7ff77afe"></a>`SYMBOL-5ade8a8c7ff77afe` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.getHealthConnectSdkStatus` |
| <a id="symbol-27ad0c2e914405bd"></a>`SYMBOL-27ad0c2e914405bd` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.preparePermissionsList` |
| <a id="symbol-64ce01bc35ef5bc0"></a>`SYMBOL-64ce01bc35ef5bc0` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.deleteData` |
| <a id="symbol-a96ecd9efec8b98f"></a>`SYMBOL-a96ecd9efec8b98f` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.deleteByUUID` |
| <a id="symbol-e4fd5359c932f082"></a>`SYMBOL-e4fd5359c932f082` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.deleteByClientRecordId` |
| <a id="symbol-1d5275a6ff3e3249"></a>`SYMBOL-1d5275a6ff3e3249` | `android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt` | `HealthDataOperations.preparePermissionsListInternal` |
| <a id="symbol-2f627e3f7857c53e"></a>`SYMBOL-2f627e3f7857c53e` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getDataByUUID` |
| <a id="symbol-eb624ed2a3552e58"></a>`SYMBOL-eb624ed2a3552e58` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.handleWorkoutRouteData` |
| <a id="symbol-d8d655567e885297"></a>`SYMBOL-d8d655567e885297` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap` |
| <a id="symbol-9f02d3f1916c40a8"></a>`SYMBOL-9f02d3f1916c40a8` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.buildConsentRequiredRouteMap` |
| <a id="symbol-a30802c8224f7e3a"></a>`SYMBOL-a30802c8224f7e3a` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getAggregateData` |
| <a id="symbol-d8933c52ad458208"></a>`SYMBOL-d8933c52ad458208` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getIntervalData` |
| <a id="symbol-f6d2d7a470bf2ec4"></a>`SYMBOL-f6d2d7a470bf2ec4` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getTotalStepsInInterval` |
| <a id="symbol-aaa10b4c7ce8bfaf"></a>`SYMBOL-aaa10b4c7ce8bfaf` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getAggregatedStepCount` |
| <a id="symbol-a585516bd3e17b4c"></a>`SYMBOL-a585516bd3e17b4c` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.getStepCountFiltered` |
| <a id="symbol-5555ec0c13ff1e52"></a>`SYMBOL-5555ec0c13ff1e52` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.handleWorkoutData` |
| <a id="symbol-ee963682de991c0d"></a>`SYMBOL-ee963682de991c0d` | `android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` | `HealthDataReader.handleSleepData` |
| <a id="symbol-72673124449fa852"></a>`SYMBOL-72673124449fa852` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter` |
| <a id="symbol-6be627f0371950e2"></a>`SYMBOL-6be627f0371950e2` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.buildMetadata` |
| <a id="symbol-1228e942b460f56b"></a>`SYMBOL-1228e942b460f56b` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.startWorkoutRoute` |
| <a id="symbol-218d385eb8c74d1f"></a>`SYMBOL-218d385eb8c74d1f` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.insertWorkoutRouteData` |
| <a id="symbol-469f25092b7b43bf"></a>`SYMBOL-469f25092b7b43bf` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeData` |
| <a id="symbol-f8bbe059d9a555c5"></a>`SYMBOL-f8bbe059d9a555c5` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeActivityIntensity` |
| <a id="symbol-a67bcffe865eafd7"></a>`SYMBOL-a67bcffe865eafd7` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeWorkoutData` |
| <a id="symbol-8251e3be67ce0b04"></a>`SYMBOL-8251e3be67ce0b04` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeBloodPressure` |
| <a id="symbol-9c7d98cc9637e769"></a>`SYMBOL-9c7d98cc9637e769` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeBloodOxygen` |
| <a id="symbol-957f3e9a788882f6"></a>`SYMBOL-957f3e9a788882f6` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeMenstruationFlow` |
| <a id="symbol-78ed69d8cf414391"></a>`SYMBOL-78ed69d8cf414391` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeMeal` |
| <a id="symbol-5d350843ef9162f4"></a>`SYMBOL-5d350843ef9162f4` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.writeMultipleSpeedData` |
| <a id="symbol-5b2b8a1fd2493383"></a>`SYMBOL-5b2b8a1fd2493383` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.createRecord` |
| <a id="symbol-81584a991822acf3"></a>`SYMBOL-81584a991822acf3` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.createSleepRecord` |
| <a id="symbol-25902312479b6dcd"></a>`SYMBOL-25902312479b6dcd` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.finishWorkoutRoute` |
| <a id="symbol-71c6d0c2e0f6a2bd"></a>`SYMBOL-71c6d0c2e0f6a2bd` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.discardWorkoutRoute` |
| <a id="symbol-e5b61febc9b227d5"></a>`SYMBOL-e5b61febc9b227d5` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.parseWorkoutLocations` |
| <a id="symbol-c0145220147acd44"></a>`SYMBOL-c0145220147acd44` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.Any?.toLongOrNull` |
| <a id="symbol-18f1cd9a660ba84d"></a>`SYMBOL-18f1cd9a660ba84d` | `android/src/main/kotlin/cachet/plugins/health/HealthDataWriter.kt` | `HealthDataWriter.Any?.toDoubleOrNull` |
| <a id="symbol-876f7e789384a06e"></a>`SYMBOL-876f7e789384a06e` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onDetachedFromEngine` |
| <a id="symbol-e7237ca19412cd05"></a>`SYMBOL-e7237ca19412cd05` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.success` |
| <a id="symbol-1c7ea3987c7df7b8"></a>`SYMBOL-1c7ea3987c7df7b8` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.notImplemented` |
| <a id="symbol-ffed14b9b485fbb7"></a>`SYMBOL-ffed14b9b485fbb7` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.error` |
| <a id="symbol-4ece9fa00e45d6e3"></a>`SYMBOL-4ece9fa00e45d6e3` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onActivityResult` |
| <a id="symbol-9641af5e44b6ef95"></a>`SYMBOL-9641af5e44b6ef95` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onMethodCall` |
| <a id="symbol-2fdf36b04b12b22e"></a>`SYMBOL-2fdf36b04b12b22e` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onAttachedToActivity` |
| <a id="symbol-352517ab4df03d2b"></a>`SYMBOL-352517ab4df03d2b` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onDetachedFromActivityForConfigChanges` |
| <a id="symbol-a2764dd9ecbdac2e"></a>`SYMBOL-a2764dd9ecbdac2e` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onReattachedToActivityForConfigChanges` |
| <a id="symbol-aef2d2aaf6a4758b"></a>`SYMBOL-aef2d2aaf6a4758b` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onDetachedFromActivity` |
| <a id="symbol-b578f262d52fd4db"></a>`SYMBOL-b578f262d52fd4db` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.checkAvailability` |
| <a id="symbol-cbd12a8f7af225a2"></a>`SYMBOL-cbd12a8f7af225a2` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.initializeHelpers` |
| <a id="symbol-a0819bf980b1f2e9"></a>`SYMBOL-a0819bf980b1f2e9` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.installHealthConnect` |
| <a id="symbol-5f98791e01aa74e1"></a>`SYMBOL-5f98791e01aa74e1` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.onHealthConnectPermissionCallback` |
| <a id="symbol-7c5bda433d21fde6"></a>`SYMBOL-7c5bda433d21fde6` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.requestAuthorization` |
| <a id="symbol-ddbc225d7336ed06"></a>`SYMBOL-ddbc225d7336ed06` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.requestHealthDataHistoryAuthorization` |
| <a id="symbol-031b6acbaddfd005"></a>`SYMBOL-031b6acbaddfd005` | `android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt` | `HealthPlugin.requestHealthDataInBackgroundAuthorization` |
| <a id="symbol-298564de74205b4f"></a>`SYMBOL-298564de74205b4f` | `android/src/main/kotlin/cachet/plugins/health/HealthRecordingFilter.kt` | `HealthRecordingFilter` |
| <a id="symbol-4590dbad294dd092"></a>`SYMBOL-4590dbad294dd092` | `android/src/main/kotlin/cachet/plugins/health/HealthRecordingFilter.kt` | `HealthRecordingFilter.filterRecordsByRecordingMethods` |

## Aktuální nezměněná Kotlin projekce

Těchto 70 záznamů slouží k přesnějšímu důkazu hranice autorství. Nejsou přidány jako 70 nových GlucoBite funkcí a nepřepisují starší raw inventář.

| Soubor | Deklarace | Shoda |
|---|---|---|
| `HealthDataOperations.kt` | `HealthDataOperations.<init>` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.getHealthConnectSdkStatus` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.preparePermissionsList` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteData` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteData.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteByUUID` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteByUUID.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteByClientRecordId` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.deleteByClientRecordId.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataOperations.kt` | `HealthDataOperations.preparePermissionsListInternal` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.<init>` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getData.@upstreamCallback#2` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getData.authorizedTypeMap.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getData.@upstreamCallback#3` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getData.@upstreamCallback#4` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getDataByUUID` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getDataByUUID.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getDataByUUID.@upstreamCallback#2` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getDataByUUID.@upstreamCallback#3` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getDataByUUID.@upstreamCallback#4` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleWorkoutRouteData` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleWorkoutRouteData.filteredSessions.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleWorkoutRouteData.filteredSessions.@upstreamCallback#2` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap.routePoints.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap.routePoints.@upstreamCallback#2` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap.routePoints.@upstreamCallback#3` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap.routePoints.@upstreamCallback#4` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildWorkoutRouteMap.routePoints.@upstreamCallback#5` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.buildConsentRequiredRouteMap` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregateData` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregateData.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregateData.@upstreamCallback#2` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregateData.packageNames.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregateData.@upstreamCallback#3` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getIntervalData` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getTotalStepsInInterval` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregatedStepCount` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getAggregatedStepCount.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getStepCountFiltered` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getStepCountFiltered.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.getStepCountFiltered.totalSteps.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleWorkoutData` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleWorkoutData.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.handleSleepData` | Přesné tělo odpovídá upstream. |
| `HealthDataReader.kt` | `HealthDataReader.Companion` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.<init>` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.Companion` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onDetachedFromEngine` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.success` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.success.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.notImplemented` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.notImplemented.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.error` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.error.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onActivityResult` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onMethodCall` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onAttachedToActivity` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onAttachedToActivity.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onDetachedFromActivityForConfigChanges` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onReattachedToActivityForConfigChanges` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onDetachedFromActivity` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.checkAvailability` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.initializeHelpers` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.installHealthConnect` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.installHealthConnect.@upstreamCallback#1` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.onHealthConnectPermissionCallback` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.requestAuthorization` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.requestHealthDataHistoryAuthorization` | Přesné tělo odpovídá upstream. |
| `HealthPlugin.kt` | `HealthPlugin.requestHealthDataInBackgroundAuthorization` | Přesné tělo odpovídá upstream. |

Doložení byte shody je technická provenience. Zdrojový kód neověřuje klinickou vhodnost ani spolehlivost poskytovatele. V tomto běhu se knihovna neimportovala do aplikace, nepřekládala a nevolal se Health Connect.
