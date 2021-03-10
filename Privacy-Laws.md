> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup). 
- [GDPR Managing Consent](#GDPR-Managing-Consent)
- [CCPA Compliance](#CCPA-Compliance)
- [COPPA and EEA Compliance](#COPPA-and-EEA-Compliance)
***

This documentation is provided for compliance with various privacy laws. If you are collecting consent from your users, you can make use of APIs discussed below to inform CAS and all downstream consumers of this information.  

A detailed article on the use of user data can be found in the [Privacy Policy](https://cleveradssolutions.com/privacy-policy).

## GDPR Managing Consent
This documentation is provided for compliance with the European Union's [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679). In order to pass GDPR consent from your users, you should make use of the APIs and methods discussed below to inform CAS and all downstream consumers of this information.  

**Passing Consent** to CAS API, use this functions:  
When the user **provide consent** use:
```java
CAS.getSettings().setUserConsent(ConsentStatus.ACCEPTED);
```
When the user **did not consent** use:
```java
CAS.getSettings().setUserConsent(ConsentStatus.DENIED);
```

## CCPA Compliance
This documentation is provided for compliance with the California Consumer Privacy Act (CCPA). In order to pass CCPA opt-outs from your users, you should make use of the APIs discussed below to inform CAS and all downstream consumers of this information.  

**Passing Opt-outs**
In the Android SDK v1.4, we added privacy methods to our AdsSettings API for additional support in CCPA compliance. To successfully pass us an opt-out signal, the publisher will need to provide CAS a signal to indicate whether CCPA legislation is applicable to the user in addition to the actual consent value.  

When user has **opted-in** to the sale of their data, as defined by the CCPA, and CAS should continue with our standard processing of user information.  
```java
CAS.getSettings().setCcpaStatus(CCPAStatus.OPT_IN_SALE);
```
When user has **opted-out** to the sale of their data use:  
```java
CAS.getSettings().setCcpaStatus(CCPAStatus.OPT_OUT_SALE);
```

##  COPPA and EEA Compliance
This documentation is provided for additional compliance with the [Children’s Online Privacy Protection Act (COPPA)](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/children%27s-privacy). Publishers may designate all inventory within their applications as being child-directed or as COPPA-applicable though our UI. Publishers who have knowledge of specific individuals as being COPPA-applicable should make use of the API discussed below to inform CAS and all downstream consumers of this information.  

You can mark your ad requests to receive treatment for users in the European Economic Area (EEA) under the age of consent. This feature is designed to help facilitate compliance with the General Data Protection Regulation (GDPR). Note that you may have other legal obligations under GDPR. Please review the European Union’s guidance and consult with your own legal counsel. Please remember that CAS tools are designed to facilitate compliance and do not relieve any particular publisher of its obligations under the law.

To indicate that your content treated as child-directed for purposes of COPPA or receive treatment for users in the European Economic Area (EEA) under the age of consent use: 
```java
CAS.getSettings().setTaggedAudience(Audience.CHILDREN);
```
To indicate that your content treated as **not** child-directed use:
```java
CAS.getSettings().setTaggedAudience(Audience.NOT_CHILDREN);
```

> We recommend to set Privacy API before initializing CAS SDK.

### Mediation Extras
Although the GDPR and CCPA settings are used by all media adapters, you have the option to override these values for a specific network.  
The CAS mediation adapters provides the `AdNetwork` constant keys to customize parameters to be sent to networks SDK.  

The following sample code demonstrates how to pass these parameters to the networks adapter:
```java
b = CAS.buildManager(this);
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to Admob.
b.withMediationExtras(AdNetwork.ADMOB_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to Admob.
b.withMediationExtras(AdNetwork.ADMOB_CCPA_OPTED_OUT, "1");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to AppLovin
b.withMediationExtras(AdNetwork.APPLOVIN_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to AppLovin
b.withMediationExtras(AdNetwork.APPLOVIN_CCPA_OPTED_OUT, "1");
// Initialize AppLovin with MAX
b.withMediationExtras(AdNetwork.APPLOVIN_USE_MAX, "1");
```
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
```java
// User GDPR consent "1" is accepted and "0" is rejected to IronSource
b.withMediationExtras(AdNetwork.IRONSOURCE_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to IronSource
b.withMediationExtras(AdNetwork.IRONSOURCE_CCPA_OPTED_OUT, "1");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected
b.withMediationExtras(AdNetwork.UNITYADS_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad
b.withMediationExtras(AdNetwork.UNITYADS_CCPA_OPTED_OUT, "1");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to InMobi
b.withMediationExtras(AdNetwork.APPLOVIN_GDPR_CONSENT, "0");
b.withMediationExtras(AdNetwork.INMOBI_GDPR_IAB, iab_string);
```
```java
// Enables/disables endless impression Cross promo creative when waterfall have no loaded ad.
b.withMediationExtras(AdNetwork.CROSSPROMO_ENDLESS, "1");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to MyTarget
b.withMediationExtras(AdNetwork.MYTARGET_GDPR_CONSENT, "0");
// User CCPA do not sell data "1" and "0" is use data in ad to MyTarget
b.withMediationExtras(AdNetwork.MYTARGET_CCPA_OPTED_OUT, "1");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to Start.Io
b.withMediationExtras(AdNetwork.STARTAPP_GDPR_CONSENT, "0");
```
```java
// User GDPR consent "1" is accepted and "0" is rejected to Yandex Ads
b.withMediationExtras(AdNetwork.YANDEXADS_GDPR_CONSENT, "0");
```

***
> **What’s Next?**  
> 
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)