> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

***

The Families solution designed for applications tagged at a children's audience.  

Add solution to the dependencies section of your application:
```gradle
dependencies {
    implementation 'com.cleveradssolutions:cas-families:2.6.1' 
}
```

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)

## Google Families Ads Program
Google is focused on providing a great experience for families on Google Play and wants to help make sure that any ads served to children are appropriate and compliant with our policies. Review google ads and monetization policy in the [Developer Policy Center](https://play.google.com/about/families/ads-monetization/).  

If your app's target audience includes children and serves ads using an ad SDK, you must use one of the ad SDKs below. The following ad SDKs have self-certified that their compliance with Play’s хFamilies Ads Program](https://play.google.com/about/monetization-ads/families-ads-program/) requirements.

> Quote from the [Google Families Ads program page](https://support.google.com/googleplay/android-developer/answer/9283445?hl=en).

## Advertising ID
The [advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en) is a unique, user-resettable ID for advertising, provided by Google Play services.  

With Android 12 many mediation partners are starting to include the `com.google.android.gms.permission.AD_ID` permission in the SDK’s library manifest but Families Policy, require that apps not use the Ad ID.  
You must prevent the permission from getting merged into your app by including the following element in your manifest.
To do this, just add the following line to your app `AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag:
```xml
<manifest>
<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
...
</manifest>
```

## App set ID
Add dependency for [App set ID](https://developer.android.com/training/articles/app-set-id) for use cases such as reporting and fraud prevention instead of the Advertising ID.

You can add App set ID `dependencies` to your application in `build.gradle` script:
```gradle
dependencies {
  implementation 'com.google.android.gms:play-services-tasks:17.2.1'
  implementation 'com.google.android.gms:play-services-appset:16.0.0'
}
```

## The Families Solution includes the following partner networks:
|      Network     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|----------------|:----------------:|
|    Google Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     Unity Ads    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    IronSource    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     AdColony     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       Kidoz      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|      Vungle      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     AppLovin     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|      InMobi      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| SuperAwesome | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |    [superawesome.com](https://www.superawesome.com)    |

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Some partners are not included and you can combine general solution with partners dependencies from [Advanced integration](Advanced-integration).
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)