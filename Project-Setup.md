[Advanced integration]: Advanced-integration
[Google Families Ads Program]: Google-Plays-Families-Policy

[CAS Base]: https://cleveradssolutions.com
[casNotes]: https://github.com/cleveradssolutions/CAS-Android/releases
[Google Ads]: https://admob.google.com/home
[amNotes]: https://developers.google.com/admob/android/rel-notes
[Unity Ads]: https://unity.com/solutions/unity-ads
[unNotes]: https://github.com/Unity-Technologies/unity-ads-android/releases
[IronSource]: https://www.ironsrc.com
[isNotes]: https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log
[AdColony]: https://www.adcolony.com
[acNotes]: https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md
[Kidoz]: https://kidoz.net
[kzNotes]: https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md
[SuperAwesome]: https://www.superawesome.com
[saNotes]: https://github.com/SuperAwesomeLTD/sa-mobile-sdk-android/blob/master/CHANGELOG.md
[Vungle]: https://vungle.com
[vunNotes]: https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md
[AppLovin]: https://www.applovin.com
[alNotes]: https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases
[InMobi]: https://www.inmobi.com
[imNotes]: https://github.com/InMobi/sdk-sample-code-android/blob/master/sdk/ChangeLog.md
[Meta AN]: https://www.facebook.com/business/marketing/audience-network
[metaNotes]: https://developers.facebook.com/docs/audience-network/changelog-android
[MyTarget]: https://target.my.com
[mtNotes]: https://target.my.com/help/partners/androidhistory/en
[Mintegral]: https://www.mintegral.com
[minNotes]: http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en
[Pangle]: https://www.pangleglobal.com
[Tapjoy]: https://www.tapjoy.com
[tjNotes]: https://dev.tapjoy.com/en/android-sdk/Changelog/
[Yandex Ads]: https://yandex.com/dev/mobile-ads
[yaNotes]: https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md
[Chartboost]: https://www.chartboost.com
[cbNotes]: https://answers.chartboost.com/en-us/child_article/android-amazon
[DigitalTurbine]: https://www.digitalturbine.com
[dtNotes]: https://developer.digitalturbine.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog


:zap: Prerequisites:
- Android Studio 2021 or higher
- `minSdkVersion` 21 or higher
- `compileSdkVersion` 31 or higher
- Gradle 7.1 or higher

1. [Add Maven repositories](#add-maven-repositories)
2. [Add Ads Solution](#add-ads-solution)
3. [Method Count Reduction](#method-count-reduction)
   - [Enable ProGuard](#enable-proguard)
   - [Enable MultiDEX](#enable-multidex)
***
## Add Maven repositories
Add the following `repositories` block to the root-level `build.gradle` file so that Gradle can download the artifacts of ad networks:
```gradle
allprojects {
  repositories {
     google()
     mavenCentral()
     maven { url = "https://android-sdk.is.com/" } // IronSource
     maven { url = "https://aa-sdk.s3-eu-west-1.amazonaws.com/android_repo" } // SuperAwesome
     maven { url = "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" } // Mintegral
     maven { url = "https://artifact.bytedance.com/repository/pangle" } // Pangle
     maven { url = "https://sdk.tapjoy.com/" } // TapJoy
  }
}
```

## Add Ads Solution
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies.  
Add one of the following `dependencies` of the standard Clever Ads Solution to your app-level `build.gradle` file.
- An **Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
```gradle
implementation 'com.cleveradssolutions:cas:3.0.2'
```
- A **Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program], read more below.
```gradle
implementation 'com.cleveradssolutions:cas-families:3.0.2' 
```
- A **Base SDK** of CleverAdsSolutions only without dependencies on third party adapters. Using only the base SDK, you can add any adapters separately.
```gradle
implementation 'com.cleveradssolutions:cas-sdk:3.0.2' 
```

In the following table, you can see all the ad networks supported by Clever Ads Solutions. And a list of partners that are included in the Optimal and Families Ads solutions.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)   

| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:-----:|
| [CAS Base] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][casNotes] |
| [Google Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][amNotes] |
| [Unity Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][unNotes] |
| [IronSource] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][isNotes] |
| [AdColony] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][acNotes] |
| [Kidoz] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][kzNotes] |
| [SuperAwesome] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :ballot_box_with_check: | [Notes][saNotes] |
| [Vungle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][vunNotes] |
| [InMobi] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | [Notes][imNotes] |
| [AppLovin] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][alNotes] |
| [Meta AN] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][metaNotes] |
| [MyTarget] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][mtNotes] |
| [Mintegral] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][minNotes] |
| [Pangle] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: |
| [Tapjoy] | :heavy_minus_sign: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][tjNotes] |
| [Yandex Ads] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | [Notes][yaNotes] |
| [Chartboost] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][cbNotes] |
| [DigitalTurbine] | :ballot_box_with_check: | :ballot_box_with_check: | :ballot_box_with_check: | :heavy_minus_sign: | :heavy_minus_sign: | [Notes][dtNotes] |

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Please note that some ad networks require you to do Additional integration steps: [Google AdMob](Additional-Google-AdMob-steps), [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps), [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps). 

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Those ad networks that are not included in standard solutions can be added separately, read more about [Advanced integration].  

## Method Count Reduction
Adding CAS SDK to your project includes many third party mediation libraries and may cause the 64K limit on methods that can be packaged in an Android DEX file to be breached.  
Consider the following suggestions to reduce the total number of methods added to your project:

### Enable ProGuard
You can enable [ProGuard to shrink](https://developer.android.com/studio/build/shrink-code.html) your project code. It will discard any unused classes at the time of compilation to make the total method count as small as possible. 
Enable it by setting `minifyEnabled true` in `build.gradle` for the appropriate `buildTypes`, and by providing the rules to keep the classes required by your project.  
Note the CAS SDK and adapters come bundled with the required ProGuard rules in the AARs. Therefore, you do not need to add any additional ProGuard rules to your project.

### Enable MultiDEX 
If you are still above a 65K method count, enabling [MultiDEX](https://developer.android.com/studio/build/multidex) may be the only solution provided by Google. You must only configure your project to MultiDex one time, but it will have an impact on build and app startup time.

Enable the MultiDEX support library to enable building your app correctly.  
1. Open your application `build.gradle` script.
2. Modify the `defaultConfig` to mark your application as multidex enabled:  
```gradle
defaultConfig {
   ...
   multiDexEnabled true
}
```
3. Add the following line to the `dependencies` element. 
```gradle
dependencies {
    implementation 'androidx.multidex:multidex:2.0.1'
    ...
}
```

***
> 🔗 **Done! What’s Next?**  
> 
> - [Link the project](Link-the-project) with CAS service
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.