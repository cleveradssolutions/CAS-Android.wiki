> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

Advanced integration makes it possible to choose any variations of mediation networks.  

> [!NOTE]  
> You may choose not to integrate ad network adapters separately and skip this page. 
> Instead, integrate only ready-made Clever Ads Solutions.

<details>
<summary>No plugin integration</summary>

Choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  
All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.  
Adapter versions are updated frequently and you should use the latest versions. 

</details>

## Mediation adapters
Just specify `true` for the adapters you want to use and all the necessary dependencies will be included in your application automatically.

```groovy
cas {  
    adapters {  
        casExchange = true
        ironSource = true  
        googleAds = true  
        unityAds = true  
        liftoffMonetize = true  
        chartboost = true  
        dtExchange = true  
        inMobi = true  
        kidoz = true  
        superAwesome = true    
        mintegral = true  
        appLovin = true  
        audienceNetwork = true  
        pangle = true  
        yandexAds = true  
        bigoAds = true  
        startIO = true  
        hyprMX = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:cas-exchange:3.9.8")   // CASExchange
  implementation("com.cleveradssolutions:ironsource:8.6.1.0")   // IronSource
  implementation("com.cleveradssolutions:google:23.6.0.0")      // Google Ads | Admob
  implementation("com.cleveradssolutions:unity:4.13.0.0")       // Unity Ads
  implementation("com.cleveradssolutions:kidoz:9.1.2.0")        // Kidoz
  implementation("com.cleveradssolutions:superawesome:9.4.0.0") // SuperAwesome
  implementation("com.cleveradssolutions:vungle:7.4.2.0")       // LiftoffMonetize
  implementation("com.cleveradssolutions:inmobi:10.8.0.0")      // InMobi
  implementation("com.cleveradssolutions:chartboost:9.8.2.0")   // Chartboost
  implementation("com.cleveradssolutions:fyber:8.3.5.0")        // DT Exchange 
  implementation("com.cleveradssolutions:mintegral:16.9.31.0")  // Mintegral
  implementation("com.cleveradssolutions:applovin:13.0.1.0")    // AppLovin
  implementation("com.cleveradssolutions:facebook:6.18.0.1")    // Meta Audience Network
  implementation("com.cleveradssolutions:pangle:6.4.0.5")       // Pangle
  implementation("com.cleveradssolutions:yandex:27.8.1.0")      // Yandex Ads
  implementation("com.cleveradssolutions:bigo:5.0.2.0")         // Bigo
  implementation("com.cleveradssolutions:startio:5.1.0.0")      // StartIO
  implementation("com.cleveradssolutions:hyprmx:6.4.2.0")       // HyprMX
```

</details>

> [!NOTE]  
>  - The Google AdMob requires [Additional implementations](Additional-Google-AdMob-steps).
>  - To increase revenue from Google Ads or Unity Ads monetization, you need to include the IronSource adapter.
>  - The Meta Audience Network requires [Additional implementations](Additional-Meta-AudienceNetwork-steps).
> - The Yandex Ads requires [Additional implementations](Additional-Yandex-Mobile-Ads-steps), also do NOT provide monetization in COPPA protected regions.
> - The HyprMX is focused on the USA and Canada regions only. Your apps must be approved for monetization.

## Closed beta ad adapters

> [!WARNING]  
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```groovy
cas {  
    adapters {
        ogury = true
        loopMe = true
        madex = true  
        smaato = true  
    }  
}
```

<details>
<summary>No plugin integration</summary>

```groovy
  implementation("com.cleveradssolutions:ogury:5.8.0.0")        // Ogury
  implementation("com.cleveradssolutions:loopme:9.0.9.0")       // LoopMe
  implementation("com.cleveradssolutions:madex:1.6.0.0")        // Madex
  implementation("com.cleveradssolutions:smaato:22.7.1.0")      // Smaato
```

</details>

> [!NOTE]  
> - Please note that you may need to add additional [maven repositories](Home) for your project.
> - The Madex is focused on the CIS region only. Permission to access geolocation is already enabled in the SDK. Read more about [Geolocation data collection](https://madex.gitbook.io/madex-documentation/android-sdk/installing-and-configuring-the-sdk#geolocation-data-collection)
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
  implementation("com.cleveradssolutions:cas-promo:3.9.9")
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