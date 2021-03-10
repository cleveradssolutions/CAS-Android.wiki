> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Import sdk to scripts:
```java
import com.cleversolutions.ads.*
import com.cleversolutions.ads.android.CAS
```

## Main CAS class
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

## Don’t forget to implement app-ads.txt
For both iOS and Android integrations, we encourage our partners to adopt this file and help us combat ad fraud.  
Read detailed instructions on [how to create and upload your app-ads.txt file](https://github.com/cleveradssolutions/App-ads.txt#cleveradssolutions-app-adstxt).

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)