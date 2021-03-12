> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Clever Ads Solutions support partial integration of the third party mediation sdk you really need.  
To do this, use any combination of third-party SDK partial dependencies and one of the ads solutions.    
No additional code is required for each partner network.  

|      Integration     |       Banner       |    Interstitial    |      Rewarded      | Privacy Policy |       Home       |
|:----------------:|:------------------:|:------------------:|:------------------:|----------------|:----------------:|
|    [CAS Core](#cas-core)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://cleveradssolutions.com/privacy-policy) | [cleveradssolutions.com](https://cleveradssolutions.com) |
|    [Google Ads](#google-ads)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://policies.google.com/technologies/ads) | [admob.google.com](https://admob.google.com/home) |
|     [Unity Ads](#unity-ads)    | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://unity3d.com/legal/privacy-policy) |     [unity.com](https://unity.com/solutions/unity-ads)    |
|    [IronSource](#ironsource)    | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/) |    [ironsrc.com](https://www.ironsrc.com)   |
|     [AdColony](#adcolony)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.adcolony.com/privacy-policy/) |   [adcolony.com](https://www.adcolony.com)   |
|       [Kidoz](#kidoz)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://kidoz.net/privacy-policy/) |     [kidoz.net](https://kidoz.net)    |
|       [SuperAwesome](#superawesome)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/) |     [superawesome.com](https://www.superawesome.com)    |
|      [Vungle](#vungle)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://vungle.com/privacy/) |    [vungle.com](https://vungle.com)    |
|     [AppLovin](#applovin)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.applovin.com/privacy/) |   [applovin.com](https://www.applovin.com)   |
|     [Start.io](#start-io)     | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.start.io/policy/privacy-policy/) |   [star.io](https://www.start.io)   |
|      [InMobi](#inmobi)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.inmobi.com/privacy-policy/) |    [inmobi.com](https://www.inmobi.com)    |
| [Audience Network](#facebook-audience-network) | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/) |   [facebook.com](https://www.facebook.com/business/marketing/audience-network)   |
|    [Yandex Ads](#yandex-ads)    | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: | [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/) |    [yandex.com](https://yandex.com/dev/mobile-ads/)    |
|       [MoPub](#mopub)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.mopub.com/en/legal/privacy) |     [mopub.com](https://www.mopub.com/)    |
|       [MyTarget](#mytarget)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://legal.my.com/us/mytarget/privacy/) |     [target.my.com](https://target.my.com/)    |
|       [Chartboost](#chartboost)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://answers.chartboost.com/en-us/articles/200780269) |     [chartboost.com](https://www.chartboost.com)    |
|       [Tapjoy](#tapjoy)(beta)      | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.tapjoy.com/legal/players/privacy-policy/) |     [tapjoy.com](https://www.tapjoy.com)    |
|       [MobFox](#mobfox)(beta)      | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [Privacy Policy](https://www.mobfox.com/privacy-policy/) |     [mobfox.com](https://www.mobfox.com)    |
|       [Amazon Ads](#amazon-ads)(beta)      | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [Privacy Policy](https://advertising.amazon.com/legal/privacy-notice) |     [advertising.amazon.com](https://advertising.amazon.com)    |
|       [Verizon Media](#verizon-media)(beta)      | :white_check_mark: | :white_check_mark: | :white_check_mark: | [Privacy Policy](https://www.verizonmedia.com/policies/us/en/verizonmedia/privacy/) |     [verizonmedia.com](https://www.verizonmedia.com/advertising/solutions#/mobile)    |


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
```ruby
implementation 'com.google.android.gms:play-services-ads:19.7.0'
```

### Unity Ads
```ruby
implementation 'com.unity3d.ads:unity-ads:3.6.0'
```

### Iron Source
```ruby
implementation 'com.ironsource.sdk:mediationsdk:7.1.0.2'
```

### AdColony
```ruby
implementation 'com.adcolony:sdk:4.4.1'
```

### Vungle
```ruby
implementation 'com.vungle:publisher-sdk-android:6.9.1'
```

### AppLovin
```ruby
implementation 'com.applovin:applovin-sdk:9.15.1+'
```

### InMobi
```ruby
implementation 'com.inmobi.monetization:inmobi-ads:9.1.1'
```

### Kidoz
```ruby
implementation 'com.kidoz.sdk:KidozSDK:8.9.0'
```

### Chartboost
```ruby
implementation 'com.chartboost:chartboost-sdk:8.2.0'
```

### SuperAwesome
**Works to children audience only**.
```ruby
implementation 'tv.superawesome.sdk.publisher:superawesome:7.2.19+'
```

### Facebook Audience Network
```ruby
implementation 'com.facebook.android:audience-network-sdk:6.2.1'
```

### MoPub
```ruby
implementation 'com.mopub:mopub-sdk-banner:5.15.0+'
implementation 'com.mopub:mopub-sdk-fullscreen:5.15.0+'
```

### Yandex Ads
```ruby
implementation 'com.yandex.android:mobileads:3.2.0'
implementation 'com.yandex.android:mobmetricalib:3.16.2'
```

> :warning: Attention. You should take into account some features of the AppMetrica library during initialization. For more information, see [Features of the AppMetrica library](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-features.html).  

> :warning: Attention. The code in the Application.onCreate() method runs for all processes. If you encounter an initialization error after integrating a third-party library (such as Clever Ads Solutions), make sure that the third-party library is initialized only in the main process. For more information, see [Error descriptions](https://yandex.ru/dev/appmetrica/doc/mobile-sdk-dg/concepts/android-errors.html).

### Start Io
```ruby
implementation 'com.startapp:inapp-sdk:4.8.2+'
```

### MyTarget  
**Works to CIS countries only**.
```ruby
implementation 'com.my.target:mytarget-sdk:5.11.10+'
```

# Third party mediation SDK in Beta
:warning: Next third party mediation SDK in closed beta and available upon invite only. If you would like to be considered for the beta, please contact to Support.  

### Tapjoy
```ruby
repositories {
      maven { url "https://tapjoy.bintray.com/maven" }
}
dependencies {
    implementation 'com.tapjoy:tapjoy-android-sdk:12.7.1@aar'
}
```

### MobFox
```ruby
implementation 'com.github.mobfox:mfx-android-sdk:4.3.2+'
implementation 'com.android.volley:volley:1.1.1'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

### Verizon Media
```ruby
implementation 'com.verizon.ads:android-vas-standard-edition:1.9.0+'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

### Amazon Ads
```ruby
implementation 'com.amazon.android:mobile-ads:6.0.0'

implementation "com.cleversolutions.ads:mediation-teen:$casVersion"
```

***
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.
> - Some partners are not included and you can combine general solution with partners dependencies from [Advanced integration](Advanced-integration).
> - Follow our integration guides and configure our sdk:
>   - [Configuring SDK](Configuring-SDK)
> - [Verify your integration](Verify-Integration)