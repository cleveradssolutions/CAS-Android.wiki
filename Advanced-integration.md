> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

1. [CAS Core](#cas-core)
2. Third party partners:  
[Google Ads](#google-ads), [Unity Ads](#unity-ads), [IronSource](#ironsource), [AdColony](#adcolony), [Kidoz](#kidoz), [Vungle](#vungle), [AppLovin](#applovin), [InMobi](#inmobi), [Facebook Audience Network](#facebook-audience-network), [Yandex Ads](#yandex-ads), [SuperAwesome](#superawesome), [MoPub](#mopub), [Start Io](#start-io), [MyTarget](#mytarget)  
3. Third party mediation SDK in Beta:  
[Tapjoy](#tapjoy), [Verizon Media](#verizon-media), [MobFox](#mobfox), [Amazon Ads](#amazon-ads)
***

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

### CAS Core
Integrate one of the solutions: [Optimal Ads solution](Optimal-Ads-solution) or [Families Ads solution](Families-Ads-solution).  
Else add CAS core sdk to the dependencies section of your application:
```ruby
dependencies {
    implementation 'com.cleversolutions.ads:cas-sdk:2+'
    ...
}
```

Then you can add dependencies for each required third party mediation SDK.

### Google Ads
[Home](https://admob.google.com/home) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://policies.google.com/technologies/ads)
```ruby
implementation 'com.google.android.gms:play-services-ads:19.7.0'
```

### Unity Ads
[Home](https://unity.com/solutions/unity-ads) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://unity3d.com/legal/privacy-policy)
```ruby
implementation 'com.unity3d.ads:unity-ads:3.6.0'
```

### Iron Source
[Home](https://www.ironsrc.com) - ~~Banner~~, Interstitial, Rewarded Video [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/)
```ruby
implementation 'com.ironsource.sdk:mediationsdk:7.1.0.2'
```

### AdColony
[Home](https://www.adcolony.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.adcolony.com/privacy-policy/)
```ruby
implementation 'com.adcolony:sdk:4.4.1'
```

### Vungle
[Home](https://vungle.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://vungle.com/privacy/)
```ruby
implementation 'com.vungle:publisher-sdk-android:6.9.1'
```

### AppLovin
[Home](https://www.applovin.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.applovin.com/privacy/)
```ruby
implementation 'com.applovin:applovin-sdk:9.15.1+'
```

### InMobi
[Home](https://www.inmobi.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.inmobi.com/privacy-policy/)
```ruby
implementation 'com.inmobi.monetization:inmobi-ads:9.1.1'
```

### Kidoz
[Home](https://kidoz.net) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://kidoz.net/privacy-policy/)
```ruby
implementation 'com.kidoz.sdk:KidozSDK:8.9.0'
```

### Chartboost
[Home](https://www.chartboost.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://answers.chartboost.com/en-us/articles/200780269)
```ruby
implementation 'com.chartboost:chartboost-sdk:8.2.0'
```

### SuperAwesome
[Home](https://www.superawesome.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/)   
**Works to children audience only**.
```ruby
implementation 'tv.superawesome.sdk.publisher:superawesome:7.2.19+'
```

### Facebook Audience Network
[Home](https://www.facebook.com/business/marketing/audience-network) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/)
```ruby
implementation 'com.facebook.android:audience-network-sdk:6.2.1'
```

### MoPub
[Home](https://www.mopub.com/) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.mopub.com/en/legal/privacy)
```ruby
implementation 'com.mopub:mopub-sdk-banner:5.15.0+'
implementation 'com.mopub:mopub-sdk-fullscreen:5.15.0+'
```

### Yandex Ads
[Home](https://yandex.com/dev/mobile-ads/) - Banner, Interstitial, ~~Rewarded Video~~ - [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/)
```ruby
implementation 'com.yandex.android:mobileads:3.2.0'
implementation 'com.yandex.android:mobmetricalib:3.16.2'
```

> :warning: Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

> :warning: Attention. The code in the Application.onCreate() method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

### Start Io
[Home](https://www.start.io) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.start.io/policy/privacy-policy/)
```ruby
implementation 'com.startapp:inapp-sdk:4.8.2+'
```

### MyTarget
[Home](https://target.my.com/) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://legal.my.com/us/mytarget/privacy/)  
**Works to CIS countries only**.
```ruby
implementation 'com.my.target:mytarget-sdk:5.11.10+'
```

# Third party mediation SDK in Beta
:warning: Next third party mediation SDK in closed beta and available upon invite only. If you would like to be considered for the beta, please contact to Support.  

### Tapjoy
[Home](https://www.tapjoy.com) - ~~Banner~~, Interstitial, Rewarded Video - [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/)
```ruby
implementation 'com.tapjoy:tapjoy-android-sdk:12.7.1@aar'
```

### Verizon Media
[Home](https://www.verizonmedia.com/advertising/solutions#/mobile) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.verizonmedia.com/policies/us/en/verizonmedia/privacy/)
```ruby
implementation 'com.verizon.ads:android-vas-standard-edition:1.9.0+'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

### MobFox
[Home](https://www.mobfox.com) - Banner, Interstitial, Rewarded Video - [Privacy Policy](https://www.mobfox.com/privacy-policy/)
```ruby
implementation 'com.github.mobfox:mfx-android-sdk:4.3.2+'
implementation 'com.android.volley:volley:1.1.1'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

### Amazon Ads
[Home](https://advertising.amazon.com) - Banner, ~~Interstitial, Rewarded Video~~ - [Privacy Policy](https://advertising.amazon.com/legal/privacy-notice)
```ruby
implementation 'com.amazon.android:mobile-ads:6.0.0'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

***
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Some partners are not included and you can combine general solution with partners dependencies from [Advanced integration](Advanced-integration).
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - [Verify your integration](Verify-Integration)