> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Add Maven repositories](#add-maven-repositories)
- [Solutions](#solutions)
- [Google Families Ads Program](#google-families-ads-program)
  - [Advertising ID](#advertising-id)
- [Advanced Integration](#advanced-integration)
- [Additional instructions](#additional-instructions)
  - [AdMob Consent for cookies](#admob-consent-for-cookies)
  - [Meta Audience Network Data Processing Options](#meta-audience-networkdata-processing-options)
  - [AppLovin and MediaPlayer ANRs](#applovin-and-mediaplayer-anrs)
  - [Yandex Metrica](#yandex-metrica)
***
This page shows you how to integrate CAS mediation network adapters in your app.

## Add Maven repositories
Open the project-level `build.gradle`, and add the following `repositories` block:
```gradle
allprojects {
  repositories {
     google()
     mavenCentral()
     maven { url "https://android-sdk.is.com/" } //IronSource
     maven { url "https://aa-sdk.s3-eu-west-1.amazonaws.com/android_repo" } //SuperAwesome
     maven { url "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" } //Mintegral
     maven { url "https://artifact.bytedance.com/repository/pangle" } //Pangle
     maven { url "https://sdk.tapjoy.com/" } //TapJoy
  }
}
```
> ⭐ Starting from version 2.1.2 Clever Ads Solution migrated from [Bintray to MavenCentral](https://github.com/cleveradssolutions/CAS-Android/releases/tag/2.1.2). 

## Solutions
Clever Ads Solutions provide ready-made solutions for you to choose from.  
Such solutions do not require you to add each network adapter separately in dependencies. One dependency per solution is enough.
- **An Optimal Ads Solutions** contains a number of stable partner networks that are recommended for use in most applications.  
⚠️ The Optimal ads solution includes Facebook Audience Network and you should to implement [Facebook Data Processing Options](#facebook-data-processing-options).
```gradle
dependencies {
    implementation 'com.cleveradssolutions:cas:2.7.0' 
}
```
- **A Families Ads Solutions** designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program](#google-families-ads-program), read more below.
```gradle
dependencies {
    implementation 'com.cleveradssolutions:cas-families:2.7.0' 
}
```

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)  

In the table you can see which partners are included in the solutions.
| Network | Banner | Interstitial | Rewarded | Optimal | Families  | Privacy Policy | Notes |
|:-------:|:------:|:------------:|:--------:|:-------:|:---------:|:--------------:|:-----:|
| [CAS Base](https://cleveradssolutions.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://cleveradssolutions.com/privacy-policy) | [Notes](https://github.com/cleveradssolutions/CAS-Android/releases) |
| [Google Ads](https://admob.google.com/home) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://policies.google.com/technologies/ads) | [Notes](https://developers.google.com/admob/android/rel-notes) |
| [Unity Ads](https://unity.com/solutions/unity-ads) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://unity3d.com/legal/privacy-policy) | [Notes](https://github.com/Unity-Technologies/unity-ads-android/releases) |
| [IronSource](https://www.ironsrc.com) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) | [Notes](https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/) |
| [AdColony](https://www.adcolony.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.adcolony.com/privacy-policy/) | [Notes](https://github.com/AdColony/AdColony-Android-SDK/blob/master/link.md) |
| [Kidoz](https://kidoz.net) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://kidoz.net/privacy-policy/) | [Notes](https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/link.md) |
| [SuperAwesome](https://www.superawesome.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | [link](https://www.superawesome.com/privacy-hub/privacy-policy/) | [Notes](https://sa-mobile-sdk-android.superawesome.tv/) |
| [Vungle](https://vungle.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://vungle.com/privacy/) | [Notes](https://github.com/Vungle/Android-SDK/blob/master/link.md) |
| [AppLovin](https://www.applovin.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.applovin.com/privacy/) | [Notes](https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases) |
| [InMobi](https://www.inmobi.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | [link](https://www.inmobi.com/privacy-policy/) | [Notes](https://support.inmobi.com/monetize/download-sdk/android-links) |
| [Meta AN](https://www.facebook.com/business/marketing/audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://developers.facebook.com/docs/audience-network/policy/) | [Notes]() |
| [MyTarget](https://target.my.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://legal.my.com/us/mytarget/privacy/) | [Notes](https://target.my.com/help/partners/androidhistory/en) |
| [Mintegral](https://www.mintegral.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.mintegral.com/en/privacy/) | [Notes](http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en) |
| [Pangle](https://www.pangleglobal.com/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.pangleglobal.com/privacy/enduser-en) | [Notes]() |
| [Tapjoy](https://www.tapjoy.com/) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [link](https://www.tapjoy.com/legal/players/privacy-policy/) | :heavy_minus_sign: |
| [Yandex Ads](https://yandex.com/dev/mobile-ads/) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [link](https://yandex.com/legal/mobileads_sdk_agreement/) | [Notes](https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/link.md) |
| [Chartboost](https://www.chartboost.com) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [link](https://www.cookiebot.com/en/privacy-policy-generator-gdpr/) | [Notes](https://answers.chartboost.com/en-us/child_article/android-amazon) |

## Google Families Ads Program
> 🌟 If your application does not participate in Families Ads program, then you can safely skip steps **Advertising ID** and **App set ID**.  

Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review google ads and monetization policy in the [Developer Policy Center](https://play.google.com/about/families/ads-monetization/).  

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s хFamilies Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the [Google Families Ads program page](https://support.google.com/googleplay/android-developer/answer/9283445?hl=en).

### Advertising ID
The [advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable ID for advertising, provided by Google Play services.  

With Android 12 many mediation partners are starting to include the `com.google.android.gms.permission.AD_ID` permission in the SDK’s library manifest but Families Policy, require that apps not use the Ad ID.  
You must prevent the permission from getting merged into your app by including the following element in your manifest.
To do this, just add the following line to your app `AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag:
```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
</manifest>
```

## Advanced Integration
Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`cas` or `cas-families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  

:zap: Note: When you are not using a ready-made solution, you must add a CAS Base (`cas-sdk`) dependency.  

> ⚠️ Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription) 
```gradle
dependencies {
  implementation 'com.cleveradssolutions:cas-sdk:2.7.0'        // CAS Base
  implementation 'com.cleveradssolutions:google:20.6.0.0'      // Google Ads | Admob
  implementation 'com.cleveradssolutions:unity:4.1.0.0'        // Unity Ads
  implementation 'com.cleveradssolutions:ironsource:7.2.1.1'   // IronSource
  implementation 'com.cleveradssolutions:adcolony:4.7.1.0'     // AdColony
  implementation 'com.cleveradssolutions:kidoz:8.9.5.0'        // Kidoz
  implementation 'com.cleveradssolutions:vungle:6.10.5.1'      // Vungle
  implementation 'com.cleveradssolutions:applovin:11.3.2.0'    // AppLovin
  implementation 'com.cleveradssolutions:inmobi:10.0.5.1'      // InMobi

  // Children Audience only
  implementation 'com.cleveradssolutions:superawesome:8.2.4.1' // SuperAwesome

  // Not certified ad SDKs of Google Designed for Families
  implementation 'com.cleveradssolutions:facebook:6.8.0.3'     // Facebook AN
  implementation 'com.cleveradssolutions:mytarget:5.15.0.2'    // MyTarget
  implementation 'com.cleveradssolutions:mintegral:16.0.31.0'  // Mintegral
  implementation 'com.cleveradssolutions:pangle:4.3.0.6'       // Pangle
  implementation 'com.cleveradssolutions:tapjoy:12.9.1.0'      // Tapjoy
  implementation 'com.cleveradssolutions:yandex:5.0.0.0'       // Yandex Ads

  // In closed beta
  implementation 'com.cleveradssolutions:chartboost:8.4.1.2'   // Chartboost
}
```
> Starting from version [CAS 2.6.1](https://github.com/cleveradssolutions/CAS-Android/releases/tag/2.6.1), all adapters have been migrated to the `com.cleveradssolutions` dependency group and it is no longer necessary to add network SDK dependencies. 
 
# Additional instructions
Some networks require additional steps to comply with policies or to correct known issues.

## AdMob Consent for cookies
If your app has special requirements, you can set the optional SharedPreferences `gad_has_consent_for_cookies`.  
The Google Mobile Ads SDK will enable [limited ads (LTD)](https://support.google.com/admob/answer/10105530) when the `gad_has_consent_for_cookies` preference is set to zero.
```java
SharedPreferences sharedPreferences =
  PreferenceManager.getDefaultSharedPreferences(context);
sharedPreferences.edit().putInt("gad_has_consent_for_cookies", 0).apply();
```

## Meta Audience Network data Processing Options
For information about how to implement Facebook’s Limited Data Use flag in California, visit [Facebook’s developer documentation](https://developers.facebook.com/docs/marketing-apis/data-processing-options).  

If you do not want to enable Limited Data Use (LDU) mode, pass an empty string array:
```java
com.facebook.ads.AdSettings.setDataProcessingOptions( new String[] {} );  
```
To enable LDU for users and specify user geography, call `setDataProcessingOptions` in a form like this:
```java
com.facebook.ads.AdSettings.setDataProcessingOptions( new String[] {"LDU"}, 1, 1000 );
```

### Network security configuration
The Audience Network Android SDK use `127.0.0.1` (localhost) as a caching proxy to cache media files in the SDK. Since Android 9, cleartext traffic (unencrypted HTTP) will be blocked by default, which will affect the functionality of media caching of the SDK and could affect user experience and ads revenue.  
> Read more on [Meta developers documentation](https://developers.facebook.com/docs/audience-network/android-network-security-config/)  

1. Create `res/xml/network_security_config.xml` file, add `domain-config` tag with sets `cleartextTrafficPermitted` attribute to `true`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
</network-security-config>
```
2. Add the `network_security_config.xml` file to your **AndroidManifest.xml**:
```xml
<manifest>
    <application 
		...
        android:networkSecurityConfig="@xml/network_security_config">
    </application>
</manifest>
```

### AppLovin and MediaPlayer ANRs
The default `android.widget.VideoView` is not optimal and may cause an ANR from `android.media.MediaPlayer`.  
AppLovin may use an alternative player to resolve such ANRs.  
Just add a ExoPlayer to `build.gradle` dependencies:  
```gradle
implementation 'com.google.android.exoplayer:exoplayer:2.13.3'
```  

You will also need to disable a `DexingArtifactTransform` in `gradle.properties` to avoid `java.lang.AbstractMethodError` crash from ExoPlayer interface conflict:
```gradle
android.enableDexingArtifactTransform=false
```

### Yandex Metrica
Yandex App Metrics will be added along with Yandex Ads SDK.

Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

The code in the `Application.onCreate()` method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - [Verify your integration](Verify-Integration)
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - See the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.