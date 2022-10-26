> :zap: Before you start  
> Make sure you have correctly [Privacy Regulations](Privacy-Regulations). 

- [Initialize MediationManager](#initialize-mediationmanager)
- [Ads processing](#ads-processing)
- [Retrieve the Version Number](#retrieve-the-version-number)
- [Targeting options](#targeting-options)
***
## Initialize MediationManager
A `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

```java
import com.cleversolutions.ads.*;
import com.cleversolutions.ads.android.CAS;

class MainApplication extends Application{

  @Override
  protected void onCreate() {
      super.onCreate();
      // Configure AdsSettings before initialize
      MediationManager manager = getAdManager();
  }

  public MediationManager getAdManager(){
    return CAS.buildManager()
       // Set your CAS ID
       .withCasId(BuildConfig.APPLICATION_ID)
       .withCompletionListener(config -> {
          boolean successful = config.getError() == null;
          MediationManager manager = config.getManager();
       })
       // List Ad formats used in app
       .withAdTypes(AdType.Banner, AdType.Interstitial, AdType.Rewarded)
       // Use Test ads or live ads
       .withTestAdMode(isTestBuild)
       .initialize(this);
  }
}
```

> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
> Not following this step will result in noticeable integration issues.

## Ads processing
CAS have functionality to limit the processing of specific `AdType`.  
This can be useful when you need to improve application performance by turning off unused formats.  
Or if you have determined that the user will no longer need to be shown ads, for example after purchase. 

List the `AdTypes` that will be used in your application:
```java
managerBuilder.withAdTypes(AdType.Banner, AdType.Interstitial, AdType.Rewarded);
```
🌟 Your choice helps us configuring mediation in the most effective way for you, depending on the chosen ad formats.  

Also, the state can be changed after initialization using the following methods:
```java
manager.setEnabled(AdType.Interstitial, false);
```
- If processing is inactive then all calls to the selected ad type will fail with error `AdError.CODE_MANAGER_IS_DISABLED`.
- The state will not be saved between sessions.
- ⚠️ Turning off the processing leads to the complete destruction of the ready ads from memory. And reactivation after destruction requires a new load of ads to memory.

## Retrieve the Version Number
To programmatically retrieve the SDK version number at runtime, CAS provides the following method:
```java
String sdkVersion = CAS.getSDKVersion();
```

## Targeting options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

Set user age. Limitation: 1-99 and 0 is 'unknown'
```java
CAS.getTargetingOptions().setAge(12)
```
Set user gender.
```java
CAS.getTargetingOptions().setGender(TargetingOptions.GENDER_MALE)
```
Set the user's current location. Location data is not used to CAS; however, it may be used by third party ad networks.
```java
CAS.getTargetingOptions().setLocation(userLocation)
```
> ⚠ Do not use Location just for advertising. Your app should have a valid use case for it as well.

***
>  🔗 **Done! What’s Next?**  
>
> - Follow the instructions below to Test the integration:
>   - [Enabling test ads](Enabling-test-ads)
>   - [Verify Integration](Verify-Integration)
> - Follow the instructions below to implement Ad Formats:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)