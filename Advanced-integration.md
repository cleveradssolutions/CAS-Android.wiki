> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

Integrate one of the solutions: [Optimal Ads solution](Optimal-Ads-solution) or [Families Ads solution](Families-Ads-solution).  
Else add CAS core sdk to the dependencies section of your application.  
Then you can add dependencies for each required third party mediation SDK.  

> ⭐ To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription)

<table>
<thead>
<tr>
    <th>Ad Source</th>
    <th>Banner</th>
    <th>Interstitial</th>
    <th>Rewarded</th>
    <th><a href="https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule">COPPA</a></th>
    <th>Privacy Policy</th>
    <th>Changelog</th>
</tr>
</thead>
<tbody>
<tr align="center">
    <td rowspan="2">
        <a href="https://cleveradssolutions.com/">CAS Core</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://cleveradssolutions.com/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/cleveradssolutions/CAS-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:cas-sdk:2.5.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://admob.google.com/home">Google Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://policies.google.com/technologies/ads">Privacy Policy</a></td>
    <td><a href="https://developers.google.com/admob/android/rel-notes">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.google.android.gms:play-services-ads:20.3.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://unity.com/solutions/unity-ads">Unity Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://unity3d.com/legal/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/Unity-Technologies/unity-ads-android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.unity3d.ads:unity-ads:3.7.5'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.ironsrc.com/">IronSource</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.ironsource.sdk:mediationsdk:7.1.10'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.adcolony.com/">AdColony</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.adcolony.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.adcolony:sdk:4.6.3'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://kidoz.net/">Kidoz</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://kidoz.net/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:kidoz:8.9.2.4'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.superawesome.com/">SuperAwesome</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://sa-mobile-sdk-android.superawesome.tv">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        For Kotlin runtime 1.5.0 and newer:<br>
        <code>implementation 'tv.superawesome.sdk.publisher:superawesome:8.1.3'</code><br>
        For Kotlin runtime older than 1.5.0:<br>
        <code>implementation 'tv.superawesome.sdk.publisher:superawesome:7.2.20'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://vungle.com/">Vungle</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://vungle.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.vungle:publisher-sdk-android:6.10.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.applovin.com/">AppLovin</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.applovin.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.applovin:applovin-sdk:10.3.3'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.inmobi.com/">InMobi</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.inmobi.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://support.inmobi.com/monetize/download-sdk/android-changelogs">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.inmobi.monetization:inmobi-ads:9.1.9'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.facebook.com/business/marketing/audience-network">Facebook AN</a>
        <br><a href="#audience-network-bidding">#Bidding</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.facebook.com/docs/audience-network/policy/">Privacy Policy</a></td>
    <td><a href="https://developers.facebook.com/docs/audience-network/changelog-android">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.facebook.android:audience-network-sdk:6.6.0'</code><br>
        <code>implementation 'com.applovin.mediation:facebook-adapter:6.6.0.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://yandex.com/dev/mobile-ads/">Yandex Ads</a><br>
        <a href="#yandex-metrica">#Yandex Metrica</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:heavy_minus_sign:</td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/">Privacy Policy</a></td>
    <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.yandex.android:mobileads:4.3.0'</code><br>
        <code>implementation 'com.yandex.android:mobmetricalib:3.20.1'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mopub.com/">MoPub</a><br>
        <a href="#mopub-warnings">#Warnings</a><br>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:heavy_minus_sign:</td>
    <td><a href="https://www.mopub.com/en/legal/privacy">Privacy Policy</a></td>
    <td><a href="https://developers.mopub.com/publishers/android/changelog/">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.mopub:mopub-sdk-banner:5.18.0'</code><br>
        <code>implementation 'com.mopub:mopub-sdk-fullscreen:5.18.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://target.my.com/">MyTarget</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://legal.my.com/us/mytarget/privacy/">Privacy Policy</a></td>
    <td><a href="https://target.my.com/help/partners/androidhistory/en">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.my.target:mytarget-sdk:5.13.3'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.start.io/">Start.Io</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.start.io/policy/privacy-policy/">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:startio:4.8.11.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.fyber.com/">Fyber FairBid</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.fyber.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developer.fyber.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.fyber:fairbid-sdk:3.18.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mintegral.com/">Mintegral</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.mintegral.com/en/privacy/">Privacy Policy</a></td>
    <td><a href="http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en">Changelog</a></td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:mintegral:15.7.21.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.pangleglobal.com/">Pangle</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.pangleglobal.com/privacy/enduser-en">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:pangle:3.9.0.4'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.smaato.com/">Smaato</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.smaato.com/privacy/">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="6">
        <code>implementation 'com.cleveradssolutions:smaato:21.6.3.0'</code>
    </td>
</tr>
</tbody>
</table>

## Vungle
[WRITE_EXTERNAL_STORAGE permission issue](https://support.vungle.com/hc/en-us/articles/360031895992).  
"WRITE_EXTERNAL_STORAGE" is a permission we recommend to apply for, but it is not required. If there is any conflict with your application, you can choose to remove or modify it.  

Please add the following code in Androidmanifest.xml according to your project requirements:
Remove permission:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" tools:node="remove"/>
```
Modify permission:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="replace"/>
```

## Audience Network Bidding
Audience Network to become bidding only in 2021. Read more on [Audience Network blog post](https://www.facebook.com/audiencenetwork/news-and-insights/audience-network-to-become-bidding-only-beginning-with-ios-in-2021/).  
To use the FAN Bidding, you need to add the FairBid dependency to your build gradle.

## Yandex Metrica
Yandex Ads requires a Yandex App Metrica in dependencies.

Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

The code in the `Application.onCreate()` method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

## MoPub warnings
### MoPub do not comply with COPPA
Publisher may not provide MoPub with data from end users under age 13. Publisher Partners must not register for MoPub’s services using this website if any of their apps are either: (1) directed to children under age 13 (even if children are not the app’s primary audience), or (2) collect information from children that Publisher Partners know are under age 13. Learn more about [MoPub and COPPA](https://developers.mopub.com/publishers/get-started/).

CAS SDK will limit the use of MoPub if it is clearly not specified like `NotChildren` audience.  
Learn more about [COPPA and EEA Compliance](Privacy-Laws#coppa-and-eea-compliance).
### ACCESS_COARSE_LOCATION permission are included in the MoPub SDK internal AndroidManifest
To remove the embedded permission, add the following tag to your top level `AndroidManifest.xml` during integration: 
```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
```
> `ACCESS_COARSE_LOCATION` are only required if you want the device to automatically send the user’s location for targeting.


***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)