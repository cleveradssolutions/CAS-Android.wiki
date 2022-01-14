> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

## Solutions
Clever Ads Solutions provide ready-made solutions for you to choose from.
- [An Optimal Ads Solutions](Optimal-Ads-solution) contains a number of stable partner networks that are recommended for use in most applications.
- [A Families Ads Solutions](Families-Ads-solution) designed for applications tagged at a children's audience.  
The solution is fully compatible with apps in the [Google Families Ads Program](), read more below.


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
    <th>Optimal</th>
    <th>Families</th>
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
    <td><a href="https://cleveradssolutions.com/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/cleveradssolutions/CAS-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:cas-sdk:2.6.1'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://admob.google.com/home">Google Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://policies.google.com/technologies/ads">Privacy Policy</a></td>
    <td><a href="https://developers.google.com/admob/android/rel-notes">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:google:20.5.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://unity.com/solutions/unity-ads">Unity Ads</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://unity3d.com/legal/privacy-policy">Privacy Policy</a></td>
    <td><a href="https://github.com/Unity-Technologies/unity-ads-android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:unity:4.0.0.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.ironsrc.com/">IronSource</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:ironsource:7.1.14.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.adcolony.com/">AdColony</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.adcolony.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:adcolony:4.6.5.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://kidoz.net/">Kidoz</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://kidoz.net/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:kidoz:8.9.4.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.superawesome.com/">SuperAwesome</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://sa-mobile-sdk-android.superawesome.tv">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:superawesome:8.1.6.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://vungle.com/">Vungle</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://vungle.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:vungle:6.10.3.3'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.applovin.com/">AppLovin</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.applovin.com/privacy/">Privacy Policy</a></td>
    <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:applovin:11.0.0.0'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.inmobi.com/">InMobi</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.inmobi.com/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://support.inmobi.com/monetize/download-sdk/android-changelogs">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:inmobi:10.0.1.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.facebook.com/business/marketing/audience-network">Facebook AN</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://developers.facebook.com/docs/audience-network/policy/">Privacy Policy</a></td>
    <td><a href="https://developers.facebook.com/docs/audience-network/changelog-android">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:facebook:6.8.0.1'</code>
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
    <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/">Privacy Policy</a></td>
    <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:yandex:4.5.0.1'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://target.my.com/">MyTarget</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://legal.my.com/us/mytarget/privacy/">Privacy Policy</a></td>
    <td><a href="https://target.my.com/help/partners/androidhistory/en">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:mytarget:5.14.4.3'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.mintegral.com/">Mintegral</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.mintegral.com/en/privacy/">Privacy Policy</a></td>
    <td><a href="http://cdn-adn.rayjump.com/cdn-adn/v2/markdown_v2/index.html?file=sdk-m_sdk-android&lang=en">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:mintegral:15.8.1.2'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.pangleglobal.com/">Pangle</a>
    </td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.pangleglobal.com/privacy/enduser-en">Privacy Policy</a></td>
    <td>:heavy_minus_sign:</td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:pangle:4.1.1.8'</code>
    </td>
</tr>
<tr align="center">
    <td rowspan="2">
        <a href="https://www.tapjoy.com/">Tapjoy</a>
    </td>
    <td>:heavy_minus_sign:</td>
    <td>:white_check_mark:</td>
    <td>:white_check_mark:</td>
    <td><a href="https://www.tapjoy.com/legal/players/privacy-policy/">Privacy Policy</a></td>
    <td><a href="https://dev.tapjoy.com/en/android-sdk/Changelog/">Changelog</a></td>
</tr>
<tr>
    <td colspan="5">
        <code>implementation 'com.cleveradssolutions:tapjoy:12.8.1.1'</code>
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

## Yandex Metrica
Yandex Ads requires a Yandex App Metrica in dependencies.

Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

The code in the `Application.onCreate()` method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Follow our integration guides and configure our sdk:
>   - [Initialize Manager](Initialize-SDK)
> - [Verify your integration](Verify-Integration)