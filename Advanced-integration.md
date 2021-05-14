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
<thead><tr>
<th>Mediation</th>
<th>Banner</th>
<th>Interstitial</th>
<th>Rewarded</th>
<th><a href="https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule" target="_blank" rel="noopener noreferrer">COPPA</a></th>
<th>Privacy Policy</th>
<th>Changelog</th>
</tr></thead>
<tbody>
    <tr align="center">
        <td rowspan="2">
            <a href="https://cleveradssolutions.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/cas-sdk?label=CAS%20Core" alt="CAS childrens-online-privacy-protection-rule"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://cleveradssolutions.com/privacy-policy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/cleveradssolutions/CAS-Android/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.cleveradssolutions:cas-sdk:2.1.7"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://admob.google.com/home" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-metadata/v?label=Google%20Ads&metadataUrl=https%3A%2F%2Fmaven.google.com%2Fcom%2Fgoogle%2Fandroid%2Fgms%2Fplay-services-ads%2Fmaven-metadata.xml" alt="Google Ads"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://policies.google.com/technologies/ads" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developers.google.com/admob/android/rel-notes" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.google.android.gms:play-services-ads:20.0.0"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://unity.com/solutions/unity-ads" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-metadata/v?label=Unity%20Ads&metadataUrl=https%3A%2F%2Fjcenter.bintray.com%2Fcom%2Funity3d%2Fads%2Funity-ads%2Fmaven-metadata.xml" alt="Unity Ads"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://unity3d.com/legal/privacy-policy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/Unity-Technologies/unity-ads-android/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.unity3d.ads:unity-ads:3.7.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.ironsrc.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-metadata/v?label=IronSource&metadataUrl=https%3A%2F%2Fdl.bintray.com%2Fironsource-mobile%2Fandroid-sdk%2Fcom%2Fironsource%2Fsdk%2Fmediationsdk%2Fmaven-metadata.xml" alt="IronSource"></a>
        </td>
        <td>:heavy_minus_sign:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developers.ironsrc.com/ironsource-mobile/android/sdk-change-log/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.ironsource.sdk:mediationsdk:7.1.5.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.adcolony.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.adcolony/sdk?label=AdColony" alt="AdColony"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.adcolony.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/AdColony/AdColony-Android-SDK/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.adcolony:sdk:4.5.0"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://kidoz.net/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/bintray/v/kidoz/maven/kidoz-sdk?label=Kidoz" alt="Kidoz"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://kidoz.net/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/Kidoz-SDK/KIDOZ_Android_SDK_Example-Android-Studio/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.kidoz.sdk:KidozSDK:8.9.0"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.superawesome.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/badge/SuperAwesome-7.2.19-blue" alt="SuperAwesome"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.superawesome.com/privacy-hub/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://sa-mobile-sdk-android.superawesome.tv" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "tv.superawesome.sdk.publisher:superawesome:7.2.19"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://vungle.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.vungle/publisher-sdk-android?label=Vungle" alt="Vungle"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://vungle.com/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/Vungle/Android-SDK/blob/master/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.vungle:publisher-sdk-android:6.9.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.applovin.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.applovin/applovin-sdk?label=AppLovin" alt="AppLovin"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.applovin.com/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/AppLovin/AppLovin-MAX-SDK-Android/releases" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.applovin:applovin-sdk:10.1.2"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.inmobi.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/bintray/v/inmobi/maven/inmobi-mediation?label=InMobi" alt="InMobi"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.inmobi.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://support.inmobi.com/monetize/download-sdk/android-changelogs" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.inmobi.monetization:inmobi-ads:9.1.7'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.facebook.com/business/marketing/audience-network" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.facebook.android/audience-network-sdk?label=Audience%20Network" alt="Audience Network"></a>
                <br><a href="#audience-network-bidding">#FAN Bidding</a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://developers.facebook.com/docs/audience-network/policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developers.facebook.com/docs/audience-network/changelog-android" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.facebook.android:audience-network-sdk:6.4.0"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://yandex.com/dev/mobile-ads/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.yandex.android/mobileads?label=Yandex%20Ads" alt="Yandex Ads"></a><br>
                <a href="#yandex-metrica">#Yandex Metrica</a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:heavy_minus_sign:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://yandex.com/legal/mobileads_sdk_agreement/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/yandexmobile/yandex-ads-sdk-android/blob/master/SDK/mobileads/CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.yandex.android:mobileads:4.0.0"</code><br><code>implementation "com.yandex.android:mobmetricalib:3.18.0"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.mopub.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/bintray/v/mopub/mopub-android-sdk/mopub-android-sdk-banner?label=MoPub" alt="MoPub"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:heavy_minus_sign:</td>
        <td><a href="https://www.mopub.com/en/legal/privacy" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developers.mopub.com/publishers/android/changelog/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.mopub:mopub-sdk-banner:5.16.4'</code><br><code>implementation 'com.mopub:mopub-sdk-fullscreen:5.16.4'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://target.my.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.my.target/mytarget-sdk?label=MyTarget" alt="MyTarget"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://legal.my.com/us/mytarget/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://target.my.com/help/partners/androidhistory/en" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.my.target:mytarget-sdk:5.12.2'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.start.io/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/startio?label=Start.Io" alt="Start.Io">
            </a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.start.io/policy/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td>:heavy_minus_sign:</td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.cleveradssolutions:startio:4.8.4.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.chartboost.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/chartboost?label=Chartboost" alt="Chartboost"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://answers.chartboost.com/en-us/articles/200780269" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://answers.chartboost.com/en-us/child_article/android-amazon" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.cleveradssolutions:chartboost:8.2.0.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.fyber.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/fairbid?label=FairBid" alt="FairBid"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.fyber.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developer.fyber.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.cleveradssolutions:fairbid:3.14.1.1'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.tapjoy.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/tapjoy?color=yellow&label=Tapjoy" alt="Tapjoy"></a>
        </td>
        <td>:heavy_minus_sign:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.tapjoy.com/legal/players/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://dev.tapjoy.com/en/android-sdk/Changelog/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation "com.cleveradssolutions:tapjoy:12.8.0.1"</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.fyber.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/fyber?color=orange&label=Fyber" alt="Fyber"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.fyber.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developer.fyber.com/hc/en-us/articles/360010834177-Marketplace-Android-Changelog" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.cleveradssolutions:fyber:7.8.2.1'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.mobfox.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/mobfox?color=orange&label=MobFox" alt="MobFox"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:heavy_minus_sign:</td>
        <td>:heavy_minus_sign:</td>
        <td>:white_check_mark:</td>
        <td><a href="https://www.mobfox.com/privacy-policy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://github.com/mobfox/mfx-android-sdk/releases/" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.cleveradssolutions:mobfox:4.3.2.1'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://advertising.amazon.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/amazonad?color=orange&label=AmazonAd" alt="Amazon Ad"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:heavy_minus_sign:</td>
        <td>:heavy_minus_sign:</td>
        <td>:heavy_minus_sign:</td>
        <td><a href="https://advertising.amazon.com/legal/privacy-notice" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://developer.amazon.com/docs/mobile-ads/mb-release-notes.html" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.cleveradssolutions:amazonad:6.0.0.0'</code></td>
    </tr>
    <tr align="center">
        <td rowspan="2">
            <a href="https://www.verizonmedia.com/advertising/solutions#/mobile" target="_blank" rel="noopener noreferrer">
                <img src="https://img.shields.io/maven-central/v/com.cleveradssolutions/verizonmedia?color=orange&label=Verizon" alt="Verizon Media"></a>
        </td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:white_check_mark:</td>
        <td>:heavy_minus_sign:</td>
        <td><a href="https://www.verizonmedia.com/policies/us/en/verizonmedia/privacy/" target="_blank" rel="noopener noreferrer">Privacy Policy</a></td>
        <td><a href="https://sdk.verizonmedia.com/standard-edition/releasenotes-android.html" target="_blank" rel="noopener noreferrer">Changelog</a></td>
    </tr>
    <tr>
        <td colspan="6"><code>implementation 'com.cleveradssolutions:verizonmedia:1.9.0.0'</code></td>
    </tr>
</tbody></table>

Tags:
![stable](https://img.shields.io/badge/stable-version-blue)
![beta](https://img.shields.io/badge/beta-version-yellow)
![obsolete](https://img.shields.io/badge/obsolete-version-orange)

## Audience Network Bidding
Audience Network to become bidding only in 2021. Read more on [Audience Network blog post](https://www.facebook.com/audiencenetwork/news-and-insights/audience-network-to-become-bidding-only-beginning-with-ios-in-2021/).  
To use the FAN Bidding, you need to add the FairBid dependency to your build gradle.

## Yandex Metrica
Yandex Ads requires a Yandex App Metrica in dependencies.

Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

The code in the `Application.onCreate()` method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

***
> **What’s Next?**  
> 
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Follow our integration guides and configure our sdk:
>   - [Configuring SDK](Configuring-SDK)
> - [Verify your integration](Verify-Integration)