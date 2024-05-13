> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

Advanced integration makes it possible to choose any variations of mediation networks.  

> [!NOTE]  
> Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription) 


Choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  
All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.
## Certified ad SDKs of Google Designed for Families
The ad SDKs listed below are available for monetization to everyone.  
Also, these SDKs are certified for use in [Designed for Families](Google-Plays-Families-Policy) apps.

```groovy
cas {  
    adapters {  
        ironSource = true  
        googleAds = true  
        unityAds = true  
        liftoffMonetize = true  
        chartboost = true  
        dtExchange = true  
        inMobi = true  
        kidoz = true  
        superAwesome = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:ironsource:8.0.0.0")   // IronSource
  implementation("com.cleveradssolutions:google:23.0.0.0")      // Google Ads | Admob
  implementation("com.cleveradssolutions:unity:4.11.3.0")       // Unity Ads
  implementation("com.cleveradssolutions:kidoz:9.1.2.0")        // Kidoz
  implementation("com.cleveradssolutions:superawesome:9.3.2.0") // SuperAwesome
  implementation("com.cleveradssolutions:vungle:7.3.2.0")       // LiftoffMonetize
  implementation("com.cleveradssolutions:inmobi:10.6.7.0")      // InMobi
  implementation("com.cleveradssolutions:chartboost:9.7.0.0")   // Chartboost
  implementation("com.cleveradssolutions:fyber:8.2.7.1")        // DT Exchange
```

</details>

> [!NOTE]  
>  - The Google AdMob requires [Additional implementations](Additional-Google-AdMob-steps).
>  - To increase revenue from Google Ads or Unity Ads monetization, you need to include the IronSource adapter.

## Other ad SDKs 
The ad SDKs listed below are available for monetization to everyone.

```groovy
cas {  
    adapters {  
        mintegral = true  
        appLovin = true  
        audienceNetwork = true  
        pangle = true  
        yandexAds = true  
        bigoAds = true  
        myTarget = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:mintegral:16.7.31.0")  // Mintegral
  implementation("com.cleveradssolutions:applovin:12.4.3.0")    // AppLovin
  implementation("com.cleveradssolutions:facebook:6.17.0.0")    // Meta Audience Network
  implementation("com.cleveradssolutions:pangle:5.9.0.4")       // Pangle
  implementation("com.cleveradssolutions:yandex:27.0.1.0")      // Yandex Ads
  implementation("com.cleveradssolutions:bigo:4.7.2.0")         // Bigo
  implementation("com.cleveradssolutions:mytarget:5.20.1.0")    // MyTarget
```

</details>

> [!NOTE]  
> - The Meta Audience Network requires [Additional implementations](Additional-Meta-AudienceNetwork-steps).
> - The Yandex Ads requires [Additional implementations](Additional-Yandex-Mobile-Ads-steps), also do NOT provide monetization in COPPA protected regions.
> - The MyTarget is focused on the CIS region only.

## Closed beta ad SDKs

> [!WARNING]  
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```groovy
cas {  
    adapters {  
        startIO = true  
        madex = true  
        hyprMX = true  
        smaato = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:startio:4.11.5.1")     // StartIO
  implementation("com.cleveradssolutions:madex:1.3.6.0")        // Madex
  implementation("com.cleveradssolutions:hyprmx:6.2.3.1")       // HyprMX
  implementation("com.cleveradssolutions:smaato:22.0.2.1")      // Smaato
```

</details>

> [!NOTE]  
> - The Madex is focused on the CIS region only. Permission to access geolocation is already enabled in the SDK. Read more about [Geolocation data collection](https://madex.gitbook.io/madex-documentation/android-sdk/installing-and-configuring-the-sdk#geolocation-data-collection)
> - The HyprMX is focused on the USA and Canada regions only. Your apps must be approved for monetization.
> - The Smaato is support Banner ads only.

## Cross-promotion
Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.

```groovy
cas {  
    adapters {  
        crossPromo = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:cas-promo:3.7.2")
```

</details>

> [!NOTE]  
> Contact our account manager if you are interested in cross-promotion.

***
> 🔗 **Done! What’s Next?**  
>
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)