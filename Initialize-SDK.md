> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

- [Initialize MediationManager](#initialize-mediationmanager)
- [Always test with test ads](#always-test-with-test-ads)
- [Subscribe listener to Ad Loading response](#subscribe-listener-to-ad-loading-response)
***

A `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

# Initialize MediationManager
```java
class MainApplication extends Application implements OnInitializationListener{
  MediationManager manager;
  void onCreate() {
      super.onCreate();
      // Configure AdsSettings before initialize
      manager = CAS.buildManager()
                   .withManagerId(BuildConfig.APPLICATION_ID)
                   .withInitListener(this)       // OnInitializationListener implementation
                   .withEnabledAdTypes(AdTypeFlags.Everything)
                   .withTestAdMode(isTestBuild)
                   .initialize(this);            // Application
      );  
  }

  public override void onInitialization(boolean success, @Nullable String error){
    // CAS manager initialization done 
  }
}
```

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

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)