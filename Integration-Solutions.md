Add the following to your app’s **build.gradle** file inside repositories section:
```gradle
repositories {
      google()
      jcenter()
      maven { url "https://jitpack.io" }
      maven { url "https://dl.bintray.com/cleveradssolutions/CAS-Android" }
      maven { url "https://adcolony.bintray.com/AdColony" }
      maven { url "https://dl.bintray.com/ironsource-mobile/android-sdk" }
      maven { url "https://chartboostmobile.bintray.com/Chartboost" }
      maven { url 'http://dl.bintray.com/gabrielcoman/maven' }
      maven { url "http://dl.bintray.com/superawesome/SuperAwesomeSDK" }
      ...
}
```
***

 
Add one of the following solution to the dependencies section to your application.
 
1. Option. General solution of all certified mediation networks in the [Families Ads program](https://support.google.com/googleplay/android-developer/answer/9283445):  
<details><summary>Google Ads, Unity Ads, IronsSource, AdColony, Kidoz, Vungle, AppLovin, StartApp, InMobi, SuperAwesome</summary>

- Google Ads - [Home](https://admob.google.com/home) - [Privacy Policy](https://policies.google.com/technologies/ads)
- Unity Ads - [Home](https://unity.com/solutions/unity-ads) - [Privacy Policy](https://unity3d.com/legal/privacy-policy)
- IronSource - [Home](https://www.ironsrc.com) - [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/)
- AdColony - [Home](https://www.adcolony.com) - [Privacy Policy](https://www.adcolony.com/privacy-policy/)
- Kidoz - [Home](https://kidoz.net) - [Privacy Policy](https://kidoz.net/privacy-policy/)
- Vungle - [Home](https://vungle.com) - [Privacy Policy](https://vungle.com/privacy/)
- AppLovin - [Home](https://www.applovin.com) - [Privacy Policy](https://www.applovin.com/privacy/)
- :warning: StartApp - [Home](https://www.startapp.com) - [Privacy Policy](https://www.startapp.com/policy/privacy-policy/)
- InMobi - [Home](https://www.inmobi.com) - [Privacy Policy](https://www.inmobi.com/privacy-policy/)
- SuperAwesome - [Home](https://www.superawesome.com) - [Privacy Policy](https://www.superawesome.com/privacy-hub/privacy-policy/)   
</details>

```gradle
dependencies {
    implementation 'com.cleversolutions.ads:cas-sdk-general:1.9.9+' 
}
```

2. Option. General solution of mediation networks that are always recommended to be used:  
<details><summary>Google Ads, Vungle, AdColony, Kidoz, IronsSource, AppLovin, Unity Ads, StartApp, InMobi, Facebook AN, Yandex Ads</summary>

- Google Ads - [Home](https://admob.google.com/home) - [Privacy Policy](https://policies.google.com/technologies/ads)
- Unity Ads - [Home](https://unity.com/solutions/unity-ads) - [Privacy Policy](https://unity3d.com/legal/privacy-policy)
- IronSource - [Home](https://www.ironsrc.com) - [Privacy Policy](https://developers.ironsrc.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/)
- AdColony - [Home](https://www.adcolony.com) - [Privacy Policy](https://www.adcolony.com/privacy-policy/)
- Kidoz - [Home](https://kidoz.net) - [Privacy Policy](https://kidoz.net/privacy-policy/)
- Vungle - [Home](https://vungle.com) - [Privacy Policy](https://vungle.com/privacy/)
- AppLovin - [Home](https://www.applovin.com) - [Privacy Policy](https://www.applovin.com/privacy/)
- StartApp - [Home](https://www.startapp.com) - [Privacy Policy](https://www.startapp.com/policy/privacy-policy/)
- InMobi - [Home](https://www.inmobi.com) - [Privacy Policy](https://www.inmobi.com/privacy-policy/)
- Facebook Audience Network - [Home](https://www.facebook.com/business/marketing/audience-network) - [Privacy Policy](https://developers.facebook.com/docs/audience-network/policy/)
- Yandex Ads - [Home](https://yandex.com/dev/mobile-ads/) - [Privacy Policy](https://yandex.com/legal/mobileads_sdk_agreement/)  
</details>

```gradle
dependencies {
    implementation 'com.cleversolutions.ads:cas-sdk-teen:1.9.9+'
}
```
> Some third party partners are not included and you can combine General solution with partners dependencies from Advanced integration.
