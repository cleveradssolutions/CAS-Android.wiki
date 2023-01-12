> :zap: Before you start  
> Make sure you have correctly [setup the project](Project-Setup).
***

Advanced integration makes it possible to choose any variations of mediation networks.  
Feel free not to use ready-made (`cas` or `cas-families`) solutions, and choose which mediated ad networks you want to integrate by copy following `dependencies` to `build.gradle` file.  
> ⚠️ When you are not using a ready-made solution, you must add a CAS Base (`cas-sdk`) dependency.  

> ⚠️ Adapter versions are updated frequently and you should use the latest versions.  
> To receive release updates [![Subscribe](https://img.shields.io/github/watchers/cleveradssolutions/CAS-Android?label=Subscribe&style=social)](https://github.com/cleveradssolutions/CAS-Android/subscription) 

All adapters for supported networks are found in the `com.cleveradssolutions` dependency group, and do not require additional SDK dependencies to be added.
## Certified ad SDKs of Google Designed for Families
```gradle
  implementation 'com.cleveradssolutions:google:21.4.0.1'      // Google Ads | Admob
  implementation 'com.cleveradssolutions:unity:4.5.0.1'        // Unity Ads
  implementation 'com.cleveradssolutions:ironsource:7.2.6.0'   // IronSource
  implementation 'com.cleveradssolutions:adcolony:4.8.0.6'     // AdColony
  implementation 'com.cleveradssolutions:kidoz:8.9.7.2'        // Kidoz
  implementation 'com.cleveradssolutions:vungle:6.12.0.3'      // Vungle
  implementation 'com.cleveradssolutions:applovin:11.6.1.0'    // AppLovin
  implementation 'com.cleveradssolutions:inmobi:10.1.2.0'      // InMobi
```
## Ad networks available only for children's audience
The following networks are also certified Google Designed for Families, and cannot monetize applications that are not included children audience.
```gradle
  implementation 'com.cleveradssolutions:superawesome:8.5.1.1' // SuperAwesome
```

## Not certified ad SDKs of Google Designed for Families
```gradle
  implementation 'com.cleveradssolutions:facebook:6.12.0.1'    // Meta Audience Network
  implementation 'com.cleveradssolutions:mytarget:5.16.3.0'    // MyTarget
  implementation 'com.cleveradssolutions:mintegral:16.3.51.0'  // Mintegral
  implementation 'com.cleveradssolutions:pangle:4.9.0.7'       // Pangle
  implementation 'com.cleveradssolutions:tapjoy:12.11.1.0'     // Tapjoy
  implementation 'com.cleveradssolutions:yandex:5.5.0.1'       // Yandex Ads
```

## Ad Networks in Closed beta
Access to the monetization of the following ad networks is closed. 
These ad networks are being tested and may be available to everyone soon.   
If you would like to work with one of these ad networks, please contact your account manager.
```gradle
  implementation 'com.cleveradssolutions:chartboost:9.1.1.0'   // Chartboost
  implementation 'com.cleveradssolutions:fyber:8.2.1.0'        // Fyber (DT Exchange)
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