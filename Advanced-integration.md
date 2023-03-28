> :zap: Before you start  
> Make sure you have correctly [setup the project](Project-Setup).
***

Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`cas` or `cas-families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  
> <img alt="Warning" src="https://github.com/cleveradssolutions/.github/blob/main/badge/warning.svg"><br>
> When you are not using a ready-made solution, you must add a CAS Base (`cas-sdk`) dependency.  

> <img alt="Info" src="https://github.com/cleveradssolutions/.github/blob/main/badge/info.svg"><br>
> Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription) 

All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.
## Certified ad SDKs of Google Designed for Families
```gradle
  implementation 'com.cleveradssolutions:google:21.5.0.4'      // Google Ads | Admob
  implementation 'com.cleveradssolutions:unity:4.6.1.1'        // Unity Ads
  implementation 'com.cleveradssolutions:ironsource:7.3.0.1'   // IronSource
  implementation 'com.cleveradssolutions:adcolony:4.8.0.9'     // AdColony
  implementation 'com.cleveradssolutions:kidoz:8.9.7.4'        // Kidoz
  implementation 'com.cleveradssolutions:superawesome:8.5.6.0' // SuperAwesome
  implementation 'com.cleveradssolutions:vungle:6.12.1.3'      // Vungle
  implementation 'com.cleveradssolutions:applovin:11.8.2.1'    // AppLovin
  implementation 'com.cleveradssolutions:inmobi:10.1.2.6'      // InMobi
  implementation 'com.cleveradssolutions:chartboost:9.2.1.0'   // Chartboost
```

## Not certified ad SDKs of Google Designed for Families
```gradle
  implementation 'com.cleveradssolutions:facebook:6.13.7.0'    // Meta Audience Network
  implementation 'com.cleveradssolutions:mytarget:5.16.4.1'    // MyTarget
  implementation 'com.cleveradssolutions:mintegral:16.4.21.0'  // Mintegral
  implementation 'com.cleveradssolutions:pangle:5.0.1.1'       // Pangle
  implementation 'com.cleveradssolutions:tapjoy:12.11.1.2'     // Tapjoy
  implementation 'com.cleveradssolutions:yandex:25.6.0.2'      // Yandex Ads
  implementation 'com.cleveradssolutions:fyber:8.2.2.1'        // Fyber (DT Exchange)
```

***
> 🔗 **Done! What’s Next?**  
>
> - Get started implementation with [Privacy Regulations](Privacy-Regulations)
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)
> - Don’t forget to implement [app-ads.txt](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt)
> - Start your [Cross promotion](Cross-promotion) campaign with Clever Ads Solutions.