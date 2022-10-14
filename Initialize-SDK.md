> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Import SDK to scripts](#import-sdk-to-scripts)
- [Initialize MediationManager](#initialize-mediationmanager)
- [Get the manager](#get-the-manager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
- [Ads processing](#ads-processing)
- [Retrieve the Version Number](#retrieve-the-version-number)
***

## Import SDK to scripts
```java
import com.cleversolutions.ads.*
import com.cleversolutions.ads.android.CAS
```

## Initialize MediationManager
A `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

```java
class MainApplication extends Application{
  static MediationManager manager;

  @Override
  protected void onCreate() {
      super.onCreate();
      // Configure AdsSettings before initialize
      manager = CAS.buildManager()
                   // Set Manager ID
                   .withCasId(BuildConfig.APPLICATION_ID)
                   .withCompletionListener(config -> {
                      boolean successful = config.getError() == null;
                      MediationManager manager = config.getManager();
                   })
                   // Set Ad formats used in app
                   .withAdTypes(AdType.Banner, AdType.Interstitial, AdType.Rewarded)
                   // Set Test ads or live ads
                   .withTestAdMode(isTestBuild)
                   .initialize(this);
      );  
  }
}
```

> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
Not following this step will result in noticeable integration issues.

## Get the manager
Feel free to call initialize again to get the manager when you've lost it:
```java
MediationManager manager = CAS.buildManager().withManagerId(BuildConfig.APPLICATION_ID).initialize(this);
```
Initialization will only occur if it is needed.
> Static property `CAS.manager` can give you the last initialized manager or Null, but we do not recommend the property and it may be removed in future releases. Static memory is not stable enough and can be lost during the transition between activities.

## Always test with test ads
When building and testing your apps, make sure you use test ads rather than live, production ads. 

⚠️ Warning: If you test with live traffic, some networks might flag this as fraudulent activity. You might also experience issues getting filled due to your waterfall configuration or the network’s targeting parameters. We strongly suggest that you test with live ads when you validate the integration.

The easiest way to load test ads is to use `.withTestAdMode(true)`

⚠️ Key Point: Make sure you replace these test ad mode to `false` before publishing your app.

## Subscribe listener to Ad Loading response
```java
manager.getOnAdLoadEvent().add(new AdLoadCallback(){
    @Override
    public void onAdFailedToLoad(AdType type, String error){
        // Callback on AdType failed to load and cant be shown.
    }
    
    @Override
    public void onAdLoaded(AdType type){
        // Callback on AdType loaded and ready to shown.
    }
})
```
> ⚠️ Please for `AdType.Banner` use new [AdViewListener](Banner-Ads#ad-events) instead.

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
- ⚠️ Turning off the processing leads to the complete destruction of the ready ads from memory. And reactivation after destruction requires a new load of ads to memory.
- The state will not be saved between sessions.

## Retrieve the Version Number
To programmatically retrieve the SDK version number at runtime, CAS provides the following method:
```java
String sdkVersion = CAS.getSDKVersion();
```

***
> **What’s Next?**  
> 
> - Check out the [Ad Content Callback](Ad-Content-Callback).
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - See the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.