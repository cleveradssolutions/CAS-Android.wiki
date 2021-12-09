> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

- [Import SDK to scripts](#import-sdk-to-scripts)
- [Initialize MediationManager](#initialize-mediationmanager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
- [CAS class description](#cas-class-description)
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
class MainApplication extends Application implements OnInitializationListener{
  static MediationManager manager;
  void onCreate() {
      super.onCreate();
      // Configure AdsSettings before initialize
      manager = CAS.buildManager()
                   .withManagerId(BuildConfig.APPLICATION_ID)
                   .withInitListener(this) // OnInitializationListener implementation
                   .withAdTypes(AdType.Banner, AdType.Interstitial, AdType.Rewarded)
                   .withTestAdMode(isTestBuild)
                   .initialize(this); // Application
      );  
  }

  public override void onInitialization(boolean success, @Nullable String error){
    // CAS manager initialization done 
  }
}
```

> ⚠️ Do not initialize mediated advertising SDKs (CAS does that for you).  
Not following this step will result in noticeable integration issues.

## Always test with test ads
When building and testing your apps, make sure you use test ads rather than live, production ads. Failure to do so can lead to suspension of your account.

The easiest way to load test ads is to use `.withTestAdMode(true)`

⚠️ Key Point: Make sure you replace these test ad mode to `false` before publishing your app.

## Subscribe listener to Ad Loading response
```java
manager.getOnAdLoadEvent().add(new AdLoadCallback(){
    @AnyThread
    @Override
    public void onAdFailedToLoad(AdType type, String error){
        // Callback on AdType failed to load and cant be shown.
    }
    
    @AnyThread
    @Override
    public void onAdLoaded(AdType type){
        // Callback on AdType loaded and ready to shown.
    }
})
```


## CAS class description
The `CAS` class gives access to all the possibilities of the SDK.  
Singleton instance of `AdsSettings` to configure all mediation managers.
```java
AdsSettings sdkSettings = CAS.getSettings();
```
Singleton instance of `TargetingOptions` to inform SDK of the users details.
```java
TargetingOptions targetingOptions = CAS.getTargetingOptions();
```
Last initialized instance of `MediationManager` stored with strong pointer. May be **null** before calling the `CAS.initialize` function.
> :warning: It is not recommended that you rely on this static method to always return a manager reference.  
> Your application process can be killed and all static fields cleared.  
> Therefore, we recommend storing a non-static reference to the initialized `MediationManager` in your `Application` or `Activity` class and re-initialize if the reference is lost.
```java
MediationManager lastManager = CAS.getManager();
```
The CAS SDK version string.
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