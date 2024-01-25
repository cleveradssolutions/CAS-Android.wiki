> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

- [Automatic consent flow](#automatic-consent-flow)
  - [Privacy policy URL](#privacy-policy-url)
  - [Overview flow](#overview-flow)
  - [Disable flow](#disable-flow)
- [Manual consent flow](#manual-consent-flow)
- [Custom Consent Logic](#custom-consent-logic)
  - [Consent in GDPR and Other regions](#consent-in-gdpr-and-other-regions)
  - [Multi-State Consumer privacy laws](#multi-state-consumer-privacy-laws)
***

> [!NOTE]  
> If you implement a CMP that is compliant with IAB TCF v2 ([Transparency & Consent Framework](https://iabeurope.eu/tcf-2-0/)) for your user consent flow, the CAS SDK supports sending the TCF v2 consent to networks. In this case, the CAS Consent Flow will not be shown to the user.

> [!WARNING]  
> If you integrate your own CMP flow, make sure the flow completes before you initialize the CAS SDK.

In order for CAS and our ad providers to deliver ads that are more relevant to your users, as a mobile app publisher, you need to collect explicit user consent for use of personal data in the regions covered by GDPR, CCPA, LGPD, PIPEDA.

> [!NOTE]  
> Keep in mind that it’s best to contact qualified legal professionals, if you haven’t done so already, to get more information and be well-prepared for compliance.  
> 
> Read more about:
> - GDPR - [General Data Protection Regulation](https://gdpr-info.eu)
> - CCPA - [The California Consumer Privacy Act](https://theccpa.org)
> - LGPD - [General Personal Data Protection Act](https://lgpd-brazil.info)
> - PIPEDA - [The _Personal Information Protection and Electronic Documents Act](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/)

## Automatic consent flow
The automatic ask for consent from the user introduced in CAS 3.0. To get consent for collecting personal data of your users, we suggest you use a built-in Consent Flow, comes with a pre-made consent form that you can easily present to your users. That means you no longer need to create your own consent window.  

The user will see the consent flow when your app create CAS Manager. When the user completes the flow, the SDK calls your initialization-completion handler.
```kotlin
val builder = CAS.buildManager()
builder.withCompletionListener{ initConfig ->
    // The user completes the flow here
    
    // Consent status can be checked via
    // val consent = CAS.settings.userConsent

    // Initialize other 3rd-party SDKs
} 
```
Don't forget to apply the configuration by calling the `builder.initialize()` function.

> [!IMPORTANT]  
> You must wait until the user finishes the consent flow before you initialize third-party SDKs (such as MMPs or analytics SDKs). For this reason, initialize such SDKs from within your initialization-completion callback. If you were to initialize these third-party SDKs before the user completes the consent flow, these third-party SDKs would not be able to access relevant identifiers and you would suffer a material impact on measurement, reporting, and ad revenue.

### Privacy Policy URL
One requirement of the consent dialog is to provide the user with a link to the Privacy Policy.  
To add a link to the Privacy policy, create CAS Manager `withConsentFlow()`:
```kotlin
builder.withConsentFlow(
    ConsentFlow()
        .withPrivacyPolicy("https://url_to_privacy_policy")
)
```
> [!NOTE]  
> If you don't define a link to your application's policy, the user will follow the link to [Clever Ads Solutions policy](https://cleveradssolutions.com/privacy-policy).

### Overview flow
<img src="https://user-images.githubusercontent.com/22005013/218118535-3df0c988-93ab-435a-83e0-5f737f627a0b.jpg"  width="300" height="330">

> [!NOTE]  
>  Above are screenshots of the built-in CAS Consent Flow; Google User Messaging Platform dialog looks different. 

#### Users will not see the Consent dialog if at least one of following is true
- Users located in regions that are not covered by information protection
- Users who are subject to COPPA restrictions.
- Users who have seen the Google User Messaging Platform form.
- Users for whom consent is defined in the `CAS.settings.setUserConsent()`

### Disable flow
CAS consent flow is enabled by default. You can disable the consent flow by building CAS Manager `withConsentFlow()`:
```kotlin
builder.withConsentFlow(
    ConsentFlow(isEnabled = false)
)
```

## Manual consent flow
To display the consent dialog at any time separately from the initialization of advertising using the following method.
```java
new ConsentFlow()
    .withDismissListener(new ConsentFlow.OnDismissListener() {
        @Override
        public void onConsentFlowDismissed(int status) {
            if (CAS.settings.userConsent == ConsentStatus.ACCEPTED){
                // any actions here
            }
        }
    })
    .withUIContext(activity)
    .show();
```
If you need to perform any actions after the user has made a choice the dialog, place that logic in the `OnDismissListener`.  

## Meta Audience Network Data Processing Options for Users in California
The CAS does not support your handling of CCPA opt-out values for Meta Audience Network, you must work directly with the network to  purposes of your obligations for CCPA compliance.  

To learn how to implement Meta Audience Network’s “Limited Data Use” flag, read the [Additional Meta AudienceNetwork steps](Additional-Meta-AudienceNetwork-steps).

## Custom Consent Logic
The following instructions apply if you are using your own or a third-party party consent mechanism. 

> [!IMPORTANT]  
> If you access Google demand through CAS, it’s critical that you review the [Google CMP requirements](https://support.google.com/adsense/answer/13554116) before you start the integration process.

> [!WARNING]  
> You must set the privacy options before creating the CAS Manager to disable the automatic CAS consent flow and advertising SDKs are initialized respecting the user's consent.

### Consent in GDPR and Other regions
CAS shares these set consent values via adapters to supported mediation partners.  

If the user consents to interest-based advertising, set the user consent `ACCEPTED` flag:
```kotlin
CAS.settings.userConsent = ConsentStatus.ACCEPTED
```
If the user does NOT consent to interest-based advertising, set the user consent `DENIED` flag:
```kotlin
CAS.settings.userConsent = ConsentStatus.DENIED
```
Once you set the consent value, CAS will continue to respect that value for the lifetime of your application or until the user consents to interest-based advertising.

### Multi-State Consumer privacy laws
California and Virginia laws may require you to display a “Do Not Sell or Share My Personal Information” link or provide other options to users located in those states to opt out of interest-based advertising. You must set a flag that indicates whether users in those states opt out of interest-based advertising or the sale or share of personal information for interest-based advertising.

If a user does NOT opt out of interest-based advertising, set the `OPT_IN_SALE` flag: 
```kotlin
CAS.settings.ccpaStatus = CCPAStatus.OPT_IN_SALE
```
If a user does opt out of interest-based advertising, set the `OPT_OUT_SALE` flag:
```kotlin
CAS.settings.ccpaStatus = CCPAStatus.OPT_OUT_SALE
```
You do not need to set this flag for users who are outside California. If you do set this flag for such users, this will not impact how ads are served to them.

***
>  🔗 **Done! What’s Next?**  
>
> - Improve ads targeting with [Targeting options](Targeting-options)