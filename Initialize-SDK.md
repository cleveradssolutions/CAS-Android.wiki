> :zap: Before you start  
> Make sure you have correctly [configure SDK](Configuring-SDK).

An `managerID` is a unique ID number assigned to each of your ad placements when they're created in CAS. The manager ID is added to your app's code and used to identify ad requests.  

If you haven't created an CAS account and registered an app yet, now's a great time to do so at [cleveradssolutions.com](https://cleveradssolutions.com). In a real app, it is important that you use your actual CAS manager ID.  

```java
class MainApplication extends Application implements OnInitializationListener{
  MediationManager manager;
  void onCreate() {
      super.onCreate();
      // Configure AdsSettings before initialize
      manager = CAS.buildManager()
                   .withManagerId(own_identifier)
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

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)