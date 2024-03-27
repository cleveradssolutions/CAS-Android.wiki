# 3.6.0
- Added `AdType.AppOpen` value to check AdImpression type for AppOpen Ad.
- Added `CAS.targetingOptions.locationCollectionEnabled` property to collect from the device the latitude and longitude coordinated truncated to the hundredths decimal place. Collect occurs only if your application already has the relevant end-user permissions and if the target audience is not children.
- Deprecated `CASAppOpen.loadAd()` method that accept an orientation input parameter and added new method that don't take an orientation input. The new method determine the orientation at request time, matching the behavior of other full-screen formats. 

## IOS Only
- The minimum supported Xcode version has been increased to 15.1.
- Added support for the Apple Privacy Manifest update to ensure publisher compliance with new App Store submission requirements.
- Make `CAS.settings.trackLocationEnabled` obsolete in favor of `locationCollectionEnabled` in `targetingOptions` for both platforms.

## Unity Only
- Added `CAS.MobileAds.targetingOptions.locationCollectionEnabled` property to collect from the device the latitude and longitude coordinated truncated to the hundredths decimal place. Collect occurs only if your application already has the relevant end-user permissions and if the target audience is not children. And  `Location targeting if allowed` default value for both platforms to settings window.
- Make `CAS.MobileAds.settings.trackLocationEnabled` obsolete in favor of `locationCollectionEnabled` in `targetingOptions` for both platforms.

## Android Adapters
- `com.cleveradssolutions:applovin:12.3.1.0`  
   - Certified with AppLovin - [12.3.1](https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases)  
- `com.cleveradssolutions:chartboost:9.7.0.0`  
   - Certified with Chartboost - [9.7.0](https://developers.chartboost.com/docs/monetization-android-release-notes)  
- `com.cleveradssolutions:google:23.0.0.0`  
   - Certified with Google Mobile Ads - [23.0.0](https://developers.google.com/admob/android/rel-notes)  
   - Removed `MobileAdsInitProvider` from AndroidManifest, CAS will initialize google ads after consent.
   - (Internal) Теперь не нужно отключать авто инит в добавляя meta tag в манифест.
- `com.cleveradssolutions:inmobi:10.6.7.0`  
   - Certified with InMobi - [10.6.7](https://github.com/InMobi/sdk-sample-code-android/blob/master/sdk/ChangeLog.md)  
- `com.cleveradssolutions:ironsource:7.9.0.0`  
   - Certified with IronSource - [7.9.0](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/)  
   - Improve Banner lifecycle with multiple ad sizes usage.
   - (Internal) Изменение размера баннера приоритетнее и текущий размер правильно обновляется при новой загрузке. 
  - (Internal) CAS пытается отключить обновление баннера в IronSource системе
  - (Internal) Исправлена не значительная ошибка во время обновления баннера вызваного из IS Mediation.
- `com.cleveradssolutions:kidoz:9.1.1.0`  
   - Certified with Kidoz - [9.1.1](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/tree/main/Kidoz%20Direct/Android)  
- `com.cleveradssolutions:mintegral:16.6.61.0`  
   - Certified with Mintegral - [16.6.61](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en)  
- `com.cleveradssolutions:mytarget:5.20.1.0`  
   - Certified with MyTarget - [5.20.1](https://target.my.com/help/partners/mob/androidhistory/en)  
   - Removed `MyTargetContentProvider` from AndroidManifest, CAS will initialize google ads after consent.
   - (Internal) Теперь не нужно отключать авто инит в добавляя meta tag в манифест.
- `com.cleveradssolutions:pangle:5.8.1.0`  
   - Certified with Pangle - [5.8.1.0]()  
- `com.cleveradssolutions:unity:4.10.0.0`  
   - Certified with Unity Ads - [4.10.0](https://docs.unity.com/ads/en-us/manual/Changelog)  
- `com.cleveradssolutions:vungle:7.3.0.0`  
   - Certified with Liftoff Monetize - [7.3.0](https://support.vungle.com/hc/en-us/articles/15722228922395-Download-Vungle-SDK-for-Android-Amazon)  
- `com.cleveradssolutions:yandex:26.4.1.0`  
   - Certified with Yandex Mobile Ads - [6.4.1](https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/changelogs/mobileads/CHANGELOG.md)
- `com.cleveradssolutions:hyprmx:6.2.3.1`  
   - Internal improvements.
   - (Internal) Добавлена поддержка CAS Waterfall, без использования IS mediation.

## iOS Adapters
- `pod 'CleverAdsSolutions-SDK/GoogleAds', '3.6.0'`
  - Certified with GoogleAds - [11.2.0](https://developers.google.com/admob/ios/rel-notes?hl=en)
- `pod 'CleverAdsSolutions-SDK/IronSource', '3.6.0'`
  - Certified with IronSource - [7.9.1.0](https://developers.ironsrc.com/ironsource-mobile/ios/sdk-change-log/)
  - Improve Banner lifecycle with multiple ad sizes usage.
  - Fixed an issue with ad content position in adaptive banner size. 
  - (Internal) Изменение размера баннера приоритетнее и текущий размер правильно обновляется при новой загрузке. 
- `pod 'CleverAdsSolutions-SDK/AppLovin', '3.6.0'`
  - Certified with AppLovin - [12.3.1](https://github.com/AppLovin/AppLovin-MAX-SDK-iOS/releases)
- `pod 'CleverAdsSolutions-SDK/UnityAds', '3.6.0'`
  - Certified with UnityAds - [4.10.0](https://docs.unity.com/ads/en-us/manual/Changelog)
- `pod 'CleverAdsSolutions-SDK/Chartboost', '3.6.0'`
  - Certified with Chartboost - [9.7.0](https://docs.chartboost.com/en/monetization/integrate/ios/changelog/)
- `pod 'CleverAdsSolutions-SDK/LiftoffMonetize', '3.6.0'`
  - Certified with LiftoffMonetize - [7.3.0](https://support.vungle.com/hc/en-us/articles/15718672681883)
- `pod 'CleverAdsSolutions-SDK/AudienceNetwork', '3.6.0'`
  - Certified with AudienceNetwork - [6.15.0](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog?locale=en_US)
- `pod 'CleverAdsSolutions-SDK/InMobi', '3.6.0'`
  - Certified with InMobi - [10.7.1](https://support.inmobi.com/monetize/sdk-documentation/ios-guidelines/changelogs)
- `pod 'CleverAdsSolutions-SDK/Mintegral', '3.6.0'`
  - Certified with Mintegral - [7.5.9](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en)
- `pod 'CleverAdsSolutions-SDK/MyTarget', '3.6.0'`
  - Certified with MyTarget - [5.21.1](https://target.my.com/help/partners/mob/ioshistory/en)
- `pod 'CleverAdsSolutions-SDK/YandexAds', '3.6.0'`
  - Certified with YandexAds - [6.4.1](https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md)
- `pod 'CleverAdsSolutions-SDK/SuperAwesome', '3.6.0'`
  - Certified with SuperAwesome - [9.3.3](https://www.kidswebservices.com/docs/awesomeads/sdks/publisher/docs/ios/releases)
- `pod 'CleverAdsSolutions-SDK/Kidoz', '3.6.0'`
  - Certified with Kidoz - [9.1.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/tree/main/Kidoz%20Direct/iOS)
- `pod 'CleverAdsSolutions-SDK/Pangle', '3.6.0'`
  - Certified with Pangle - 5.8.0.8
- `pod 'CleverAdsSolutions-SDK/DTExchange', '3.6.0'`
  - Certified with DTExchange - [8.2.7](https://developer.digitalturbine.com/hc/en-us/articles/360010922578-DT-Exchange-iOS-Changelog)
- `pod 'CleverAdsSolutions-SDK/HyprMX', '3.6.0'`
  - Certified with HyprMX - [6.3.0.1](https://documentation.hyprmx.com/ios-hyprmx-sdk/downloads-change-log/change-log/ios-sdk-change-log)
  - (Internal) Добавлена поддержка CAS Waterfall, без использования IS mediation.

# 3.7.0 RC1
- Added `ConsentFlow.showIfRequired()` method to show the consent form only if it is required and the user has not responded previously.
- Added `ConsentFlow.withDebugGeography(DebugGeography)` option to choice user geography for testing. Note that debug settings only work `withForceTesting` enabled or for `CAS.settings.testDeviceIDs` or auto present with `CAS.ManagerBuilder.withTestAdMode`.
- Added `ConsentFlow.withForceTesting()` option to force testing consent flow respect debug geography settings to enable easier testing. 
- Added `ConsentFlow.Status.NETWORK_ERROR`, with which the form closes if there is an error loading data from the network and will be passed to the listener function.
- Added App-ads.txt validation to Integration Page (Test Ads).

## Fixes
- Fixed the issue with detecting Google UMP when `ConsentFlow.show()` was called before ad initialization. 
- Fixed an issue where the `ConsentFlow` was waiting longer than necessary for an Activity to display.
- Fixed an issue where `ConsentFlow.show()` continued to attempt to display the form despite errors. Now, errors will be passed as the status to the listener function.

## Android Only
- Added `CASInitProvider` implementation of `ContentProvider` to collect valid application context.
- Added alternative `CAS.buildManager().build()` method to align with the builder pattern. Also the `CAS.buildManager().initialize()` method can accept any context input parameter. 
- Removed `com.google.code.gson:gson` dependency from core SDK.
- Removed `com.squareup.okio:okio` dependency from core SDK.
- Removed `androidx.recyclerview:recyclerview` dependency from core SDK.

## Unity Only
- Added support `AdType.AppOpen`. 
- Added `AppOpenAdObject` component.
- Added new static events to `CAS.MobileAds`: `OnApplicationPaused` and `OnApplicationResumed`. It's important to use new events when you want to show AppOpen ads on user returning to the game.  
- Added `ConsentFlowAdObject` component.
- Added option to disable `ConsentFlow` via `ManagerAdObject` component.  
- Added `ConsentFlowAdObject` optional field for `ManagerAdObject` to configure `ConsentFlow` on Ads initialization.  
- Added `ConsentFlow.Status` enum and new event for `ConsentFlow.WithCompletionListener(Action<ConsentFlow.Status>)`.  
- Added `ConsentFlow.DebugGeography` enum and `ConsentFlow.WithDebugGeography()` method to sets debug geography for testing purposes.  
- Added `ShowIfRequired()` method for `ConsentFlow` instance to show the consent form only if it is required and the user has not responded previously.  
- Added `Show()` method for `ConsentFlow` instance with the same functionality as the `CAS.MobileAds.ShowConsentFlow(ConsentFlow)` but easier to use.  
- Made `CAS.MobileAds.ShowConsentFlow()` obsolete in favor of new `ShowIfRequired()` or `Show()` methods for `ConsentFlow` instance.  
- Made `OnAdOpening` events obsolete. Use `OnAdImpression` event to collect `AdMetaData` about the ad impression or `OnAdShown` event if `AdMetaData` is not used.
- [iOS] Added required `AdSupport` and `AppTrackingTransparency` frameworks if `UserTrackingUsageDescription` defined in settings window.
- [Editor] Implemented `ConsentFlow` completion events to testing in editor.

## Internal changes
- [Android] Добавлен мощный механизм отладки релизных сборок. 
  - Активация отладочных логов. 
  - Выбор только необходимых рекламных сетей для отладки. 
  - Открытие TestSuit для CAS или IS медиаций.
- Bidding может получить приоритет для первой загрузкой рекламы, отключив вызов Waterfall. Приоритет определяется для всех Bidding сетей, если хотя бы один AdUnit имеет lvl1 приоритет. Другой способ передачи приоритета Bidding сетям это определение форматов рекламы в новом поле конфигурации `primeBidding` (1с).
- Сохраненные настройки приватности пользователя доступны для чтения до инициализации рекламы.
- Показ ConsentFlow до инициализации рекламы стал намного стабильнее и правильнее работать.
- Google UMP является приоритетной платформой, и если она не настроена на Admob дашборде, то будет показан CAS Consent platform.
- Показ рекламы без интернет соединения исключает все рекламные сети из списка кроме GAM, CrossPromo и LastPage. Раньше исключались лишь некоторые рекламные сети, что могло приводить к черным экранам без возможности закрыть.
 - [Android] Значительно упрощено хранение и выбор текущей Activity.
 - Для сетей без поддержки CTF - consent ответ пользователя определяется по общим CTF Purpose, ранее определялось разрешение Google Ads.
 