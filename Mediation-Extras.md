- Third party partners:  
[Google Ads](#google-ads), [Unity Ads](#unity-ads), [IronSource](#ironsource), [AdColony](#adcolony), [Vungle](#vungle), [AppLovin](#applovin), [InMobi](#inmobi), [Yandex Ads](#yandex-ads), [Start Io](#start-io), [MyTarget](#mytarget)  
- Third party mediation SDK in Beta:  
[Tapjoy](#tapjoy)
***

Although the GDPR and CCPA settings are used by all media adapters, you have the option to override these values for a specific network.  
The CAS mediation adapters provides the `AdNetwork` constant keys to customize parameters to be sent to networks SDK.  

The following sample code demonstrates how to pass these parameters to the networks adapter:
```java
CAS.ManagerBuilder b = CAS.buildManager(this);
```

## Google Ads
User GDPR consent "1" is accepted and "0" is rejected to Admob.  
User CCPA do not sell data "1" and "0" is use data in ad to Admob.
```java
b.withMediationExtras(AdNetwork.ADMOB_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.ADMOB_CCPA_OPTED_OUT, "1");
```

## AppLovin
```java
// User GDPR consent "1" is accepted and "0" is rejected to AppLovin
b.withMediationExtras(AdNetwork.APPLOVIN_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to AppLovin
b.withMediationExtras(AdNetwork.APPLOVIN_CCPA_OPTED_OUT, "1");
// Initialize AppLovin with MAX
b.withMediationExtras(AdNetwork.APPLOVIN_USE_MAX, "1");
```

## AdColony
```java
// User GDPR consent "1" is accepted and "0" is rejected to AdColony
b.withMediationExtras(AdNetwork.ADCOLONY_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to AdColony
b.withMediationExtras(AdNetwork.ADCOLONY_CCPA_OPTED_OUT, "1");
// Used to alert AdColony that multi-window is enabled for your app, 
// allowing us to adjust our interstitial layout as necessary.
b.withMediationExtras(AdNetwork.ADCOLONY_MULTIWINDOW, "1");
// Optionally set the origin store for this app (default: 'google').
b.withMediationExtras(AdNetwork.ADCOLONY_ORIGINSTORE, origin_store);
```

## Vungle
```java
// User GDPR consent "1" is accepted and "0" is rejected to Vungle
b.withMediationExtras(AdNetwork.VUNGLE_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to Vungle
b.withMediationExtras(AdNetwork.VUNGLE_CCPA_OPTED_OUT, "1");
// Set Minimum Disk Space
b.withMediationExtras(AdNetwork.VUNGLE_MINIMUM_SPACE_FOR_INIT, String.valueOf(51L * 1024L * 1024L));
b.withMediationExtras(AdNetwork.VUNGLE_MINIMUM_SPACE_FOR_AD, String.valueOf(50L * 1024L * 1024L));
// Restrict Use of Device ID
b.withMediationExtras(AdNetwork.VUNGLE_ANDROID_ID_OPTED_OUT, "1");
```

## IronSource
User GDPR consent "1" is accepted and "0" is rejected to IronSource.  
User CCPA do not sell data "1" and "0" is use data in ad to IronSource. 
```java
b.withMediationExtras(AdNetwork.IRONSOURCE_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.IRONSOURCE_CCPA_OPTED_OUT, "1");
```

## Unity Ads
User GDPR consent "1" is accepted and "0" is rejected. 
User CCPA do not sell data "1" and "0" is use data in ad. 
```java
b.withMediationExtras(AdNetwork.UNITYADS_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.UNITYADS_CCPA_OPTED_OUT, "1");
```

## InMobi
User GDPR consent "1" is accepted and "0" is rejected to InMobi
```java
b.withMediationExtras(AdNetwork.INMOBI_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.INMOBI_GDPR_IAB, iab_string);
```

## MyTarget
User GDPR consent "1" is accepted and "0" is rejected to MyTarget
```java
b.withMediationExtras(AdNetwork.MYTARGET_GDPR_CONSENT, "0");
```
User CCPA do not sell data "1" and "0" is use data in ad to MyTarget
```java
b.withMediationExtras(AdNetwork.MYTARGET_CCPA_OPTED_OUT, "1");
```

## Start Io
User GDPR consent "1" is accepted and "0" is rejected to Start.Io
```java
b.withMediationExtras(AdNetwork.STARTAPP_GDPR_CONSENT, "0");
```

## Yandex Ads
User GDPR consent "1" is accepted and "0" is rejected to Yandex Ads
```java
b.withMediationExtras(AdNetwork.YANDEXADS_GDPR_CONSENT, "0");
```

## Tapjoy
User GDPR consent "1" is accepted and "0" is rejected to Tapjoy.  
User CCPA do not sell data "1" and "0" is use data in ad to Tapjoy.
```java
b.withMediationExtras(AdNetwork.TAPJOY_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.TAPJOY_CCPA_OPTED_OUT, "0");
```

## Fyber and FairBid
User GDPR consent "1" is accepted and "0" is rejected to Fyber and FairBid.  
User CCPA do not sell data "1" and "0" is use data in ad to Fyber and FairBid.
```java
b.withMediationExtras(AdNetwork.FYBER_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.FYBER_CCPA_OPTED_OUT, "0");
```