> :zap: Before you start  
> Make sure you have correctly [setup the project](Home).
***

Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`cas` or `cas-families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  
> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When you are not using a ready-made solution, you must add a CAS Base (`cas-sdk`) dependency.  

```gradle
  implementation 'com.cleveradssolutions:cas-sdk:3.3.1'
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription) 

All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.
## Certified ad SDKs of Google Designed for Families
The ad SDKs listed below are available for monetization to everyone.  
Also, these SDKs are certified for use in [Designed for Families](Google-Plays-Families-Policy) apps.
```gradle
  implementation 'com.cleveradssolutions:google:22.3.0.1'      // Google Ads | Admob
  implementation 'com.cleveradssolutions:unity:4.9.0.0'        // Unity Ads
  implementation 'com.cleveradssolutions:ironsource:7.5.1.1'   // IronSource
  implementation 'com.cleveradssolutions:adcolony:4.8.0.13'    // AdColony
  implementation 'com.cleveradssolutions:kidoz:8.9.9.1'        // Kidoz
  implementation 'com.cleveradssolutions:superawesome:9.1.0.3' // SuperAwesome
  implementation 'com.cleveradssolutions:vungle:6.12.1.8'      // Vungle
  implementation 'com.cleveradssolutions:inmobi:10.5.8.0'      // InMobi
  implementation 'com.cleveradssolutions:chartboost:9.4.1.2'   // Chartboost
  implementation 'com.cleveradssolutions:fyber:8.2.4.0'        // DT Exchange
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> - The Google AdMob requires [Additional implementations](Additional-Google-AdMob-steps).

## Other ad SDKs 
The ad SDKs listed below are available for monetization to everyone.
```gradle
  implementation 'com.cleveradssolutions:mintegral:16.5.21.0'  // Mintegral
  implementation 'com.cleveradssolutions:applovin:11.11.3.1'   // AppLovin
  implementation 'com.cleveradssolutions:facebook:6.16.0.0'    // Meta Audience Network
  implementation 'com.cleveradssolutions:pangle:5.5.0.4'       // Pangle
  implementation 'com.cleveradssolutions:mytarget:5.17.0.2'    // MyTarget
  implementation 'com.cleveradssolutions:yandex:26.0.1.1'      // Yandex Ads
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> - The Meta Audience Network requires [Additional implementations](Additional-Meta-AudienceNetwork-steps).
> - The Yandex Ads requires [Additional implementations](Additional-Yandex-Mobile-Ads-steps).

## Closed beta ad SDKs

> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> Access to the monetization of the beta ad sources is closed.  
> If you would like to monetize by one of these ad sources, please contact your account manager.

```gradle
  implementation `com.cleveradssolutions:bigo:4.1.2.1`         // Bigo
  implementation `com.cleveradssolutions:hyprmx:6.2.0.0`       // HyprMX
  implementation `com.cleveradssolutions:smaato:22.0.2.1`      // Smaato
```

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> - The HyprMX is focused on the USA and Canada regions only. Your apps must be approved for monetization.
> - The Smaato is support Banner ads only.

***
> 🔗 **Done! What’s Next?**  
>
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.