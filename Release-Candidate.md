## Features
- Improved Admob priority detection. 
- Improved the stability of bidding algorithms.
- Improved Proguard compatibility. Reduced the SDK size.
- Improved calculation of the Adaptive banner size.
- Added support for Android 12 devices for apps targeting API 31.
- Added `CASBannerView.isAutoloadEnabled` property to enable/disable autoload ads for each banner view.
- Added new `CASBannerView.setAdListener(AdViewListener)` with a more understandable `AdViewListener` interface.
## Changes
- The CAS no longer affects to Facebook Audience network [Data processing options for Users in California](https://developers.facebook.com/docs/marketing-apis/data-processing-options/).  
⚠️ You will need to implement the flag irrespective of the use of mediation.  
```
com.facebook.ads.AdSettings.setDataProcessingOptions()
```
- Mediation partners includes the `com.google.android.gms.permission.AD_ID` permission in the SDK's manifest that is automatically merged into the app manifest by Android build tools. 
  > To learn more about the AD_ID permission declaration, including how to disable it, refer to this [Play Console Help article](https://support.google.com/googleplay/android-developer/answer/6048248).
- Auto refresh of Medium Rectangle banners is available again. The ad will be refreshed when the banner view is hidden from the screen.

## Update Cross promotion
- Improved stability and performance.
- Improved detection of installed applications that have cross-promo SDK version 2.6+ on Android 11+. 
- Added load error "Impression cap" when ad creative has reached its daily cap for user.
- Added option of creative to lock rotation of full-screen ads.
- Added option of creative to disable background for full-screen ads.
- Added option of creative to disable banner for full-screen ads.
## Fixes
- Fixed crash when call show full screen ads immediately after CAS initialization with test ads mode.
- Fixed `java.util.ConcurrentModificationException` when call set Debug or Set Mute immediately after CAS initialize.
## Mediation partners update
- Now all partner networks have a separate `com.cleveradssolutions` adapter and there is no need to define dependencies on the SDK network.
- The composition of the `Optimal` solution has been changed: + Pangle, + TapJoy, + MyTarget, ~~Kidoz~~, ~~FairBid~~
- Removed support for the following networks: FairBid, Start.IO, Smaato, MoPub 

| Network | Version | Dependency | Optimal | Families |
|:-------:|:-------:|-------|:-------:|:-------:|
| Google Ads | [20.5.0](https://developers.google.com/admob/android/rel-notes)  | `com.cleveradssolutions:google:20.5.0` <br> ~~`com.google.android.gms:play-services-ads:20.4.0.0`~~ | :white_check_mark: | :white_check_mark: |
| AdColony | [4.6.5](https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md)  | `com.cleveradssolutions:adcolony:4.6.5.0` <br> ~~`com.adcolony:sdk:4.6.4`~~ | :white_check_mark: | :white_check_mark: |
| AppLovin | [10.3.5](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/)  | `com.cleveradssolutions:applovin:10.3.5.0` <br> ~~`com.applovin:applovin-sdk:10.3.4`~~ | :white_check_mark: | :white_check_mark: |
| IronSource | [7.1.13](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/)  | `com.cleveradssolutions:ironsource:7.1.13.0` <br> ~~`com.ironsource.sdk:mediationsdk:7.1.11`~~ | :white_check_mark: | :white_check_mark: |
| InMobi | [10.0.1](https://support.inmobi.com/monetize/download-sdk/ios-changelogs)  | `com.cleveradssolutions:inmobi:10.0.1.2` <br> ~~`com.inmobi.monetization:inmobi-ads:9.2.1`~~ | :white_check_mark: | :white_check_mark: |
| Vungle | [6.10.3](https://github.com/Vungle/iOS-SDK/blob/master/CHANGELOG.md)  | `com.cleveradssolutions:vungle:6.10.3.2` <br> ~~`com.vungle:publisher-sdk-android:6.10.3`~~ | :white_check_mark: | :white_check_mark: |
| Unity Ads | [4.0.0](https://github.com/Unity-Technologies/unity-ads-ios/releases)  | `com.cleveradssolutions:unity:4.0.0.0` <br> ~~`com.unity3d.ads:unity-ads:3.5.0`~~ | :white_check_mark: | :white_check_mark: |
| MyTarget | [5.14.4](https://target.my.com/help/partners/mob/ioshistory/en)  | `com.cleveradssolutions:mytarget:5.14.4.2` <br> ~~`com.my.target:mytarget-sdk:4.14.2`~~ | :white_check_mark: |  |
| Facebook AN | [6.8.0](https://developers.facebook.com/docs/audience-network/setting-up/platform-setup/ios/changelog)  | `com.cleveradssolutions:facebook:6.8.0.0` <br> ~~`com.facebook.android:audience-network-sdk:6.7.0`~~ <br> ~~`com.applovin.mediation:facebook-adapter:6.6.0.3`~~ | :white_check_mark: |  |
| Mintegral | [15.8.01](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-ios&lang=en) | `com.cleveradssolutions:mintegral:15.8.1.1` | :white_check_mark: |  |
| Pangle | 4.1.1.5  | `com.cleveradssolutions:pangle:4.1.1.7` | :white_check_mark: |  |
| Tapjoy | [12.8.1](https://dev.tapjoy.com/en/ios-sdk/Changelog) | `com.cleveradssolutions:tapjoy:12.8.1.1` | :white_check_mark: |  |
| Kidoz | [8.9.4](https://github.com/Kidoz-SDK/KIDOZ_iOS_SDK_New_Example) | `com.cleveradssolutions:kidoz:8.9.4.2` |  | :white_check_mark: |
| SuperAwesome | [8.1.6](https://github.com/SuperAwesomeLTD/sa-mobile-sdk-ios) | `com.cleveradssolutions:superawesome:8.1.6.2` <br> ~~`tv.superawesome.sdk.publisher:superawesome:8.1.6.2`~~ |  | :white_check_mark: |
| Yandex Ads | [4.5.0](https://github.com/yandexmobile/yandex-ads-sdk-ios/blob/master/changelog/mobileads/CHANGELOG.md)  | `com.cleveradssolutions:yandex:4.5.0.1` <br> ~~`com.yandex.android:mobileads:4.3.0`~~ <br> ~~`com.yandex.android:mobmetricalib:3.20.0`~~ |  |  |
| FairBid | Removed | ~~`com.fyber:fairbid-sdk:3.19.0`~~ |  |  |
| Smaato | Removed | ~~`com.cleveradssolutions:smaato:21.6.3.0`~~ |  |  |
| Start.Io | Removed | ~~`com.cleveradssolutions:startio:4.8.11.0`~~ |  |  |
| MoPub | Removed | ~~`com.mopub:mopub-sdk-banner:5.18.0`~~ <br> ~~`com.mopub:mopub-sdk-fullscreen:5.18.0`~~ |  |  |
