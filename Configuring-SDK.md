> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
- [Debug log mode](#debug-log-mode)
- [Test Device IDs](#test-device-ids)
- [Muted Ad sounds](#muted-ad-sounds)
- [Waterfall Loading Mode](#waterfall-loading-mode)
- [Analytics collection](#analytics-collection)
- [Targeting Options](#targeting-options)
***

## Debug log mode
The enabled Debug Mode will display a lot of useful information for debugging about the states of the sdk with tag CAS.   
Disabling Debug Mode may improve application performance.  
Disabled by default.  
```java
CAS.getSettings().setDebugMode(true);
```

## Test Device IDs
Identifiers corresponding to test devices which will always request test ads.  
The test device identifier for the current device is logged to the console when the first ad request is made.  

```java
CAS.getSettings().setTestDeviceIDs(new HashSet<String>(...));
CAS.getSettings().getTestDeviceIDs().add("test-device-id");
```

## Muted Ad sounds
Indicates if the application’s audio is muted. Affects initial mute state for all ads.  
Use this method only if your application has its own volume controls.  
```java
CAS.getSettings().setMutedAdSounds(true);
```

## Waterfall Loading Mode
Managing ad availability is not easy. Keeping a balance between maximum ad availability while minimizing waste (network calls - which may affect user experience and data usage - and calls to mediated networks APIs - which may negatively impact eCPM if their inventory never gets to be shown to a user) can turn out to be harder than expected. In fact, often, it is simply guess work as you cannot predict ahead of time when a user will reach a moment in your application or game where it makes sense to show an Interstitial or offer the possibility to watch a Rewarded ad.

When you try to time your ad requests, this often results in not having a fill when you need it or having wasted fills that are never shown.  
The CAS SDK provides an “auto-request” feature to address this problem.  
By default, CAS SDK starts with auto-request enabled for all managers.  

This means two things:
- When a user finishes watching an ad, CAS immediately tries to replace that ad.
- When a certain placement has trouble obtaining a fill (no traditional mediated network has available inventory and no programmatic demand is bidding within a predetermined amount of time), CAS continues trying to ensure that placement gets a fill by restarting the entire ad request process. This is performed in exponentially increasing time intervals to optimize the chances of getting a fill while minimizing usage of device resources.  

However, you can choose to disable auto-request when you set `Manual` loading mode.

|        Mode        |  Load<sup>[*1](#load-f-1)</sup>  | Impact on App performance | Memory usage |        Actual ads<sup>[*2](#actual-f-2)</sup>       |
|:------------------:|:------:|:-------------------------:|:------------:|:------------------------:|
|   FastestRequests  |  Auto  |         Very high         |     High     |       Most relevant      |
|    FastRequests    |  Auto  |            High           |    Balance   |      High relevance      |
|  Optimal *(Default)*  |  Auto  |          Balance          |    Balance   |          Balance         |
|   HighPerformance  |  Auto  |            Low            |      Low     |       Possible loss      |
| HighestPerformance |  Auto  |          Very low         |      Low     |       Possible loss      |
|       Manual      | Manual<sup>[*3](#manual-f-3)</sup> |          Very low         |      Low     | Depends on the frequency |

```java
CAS.getSettings().setLoadingMode(LoadingManagerMode.Optimal);
```

<b id="load-f-1">^1</b>: Auto control load mediation ads starts immediately after initialization and will prepare displays automatically.  

<b id="actual-f-2">^2</b>: Potential increase in revenue by increasing the frequency of ad requests. At the same time, it greatly affects the performance of the application.  

<b id="manual-f-3">^3</b>: Manual control loading mediation ads requires manual preparation of advertising content for display. Use ad loading methods before trying to show: `MediationManager.loadInterstitial(), MediationManager.loadRewardedVideo(), CASBannerView.loadNextAd()`.  

## Analytics collection
Sets CAS analytics collection is enabled for this app on this device.    
By default it is disabled. This setting is persisted across app sessions.  
> The Analytics collection has no effect on ad revenue.  
```java
CAS.getSettings().setAnalyticsCollectionEnabled(true);
```

if your application uses [Firebase Analytics](https://firebase.google.com/docs/analytics)  then this service will be used by default.
You also have the option to implement a custom analytics event handler:
```java
import android.os.Bundle;
import com.cleversolutions.basement.CASAnalytics;
class CustomCASAnalyticsHandler:CASAnalytics.Handler{
  public override void log(String eventName, Bungle content){
    // TODO: Handle event content
  }
  
  public static void attachHandler(){
     CASAnalytics.setHandler(new CustomCASAnalyticsHandler());
     CAS.getSettings().setAnalyticsCollectionEnabled(true);
  }
}
```

## Targeting Options
You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

```java
// Set user age. Limitation: 1-99 and 0 is 'unknown'
CAS.getTargetingOptions().setAge(12)
// Set user gender
CAS.getTargetingOptions().setGender(TargetingOptions.GENDER_MALE)
// The user's current location.
// Location data is not used to CAS; however, it may be used by third party ad networks.
// Do not use Location just for advertising.
// Your app should have a valid use case for it as well.
CAS.getTargetingOptions().setLocation(userLocation)
```

***
> **What’s Next?**  
>
> - Please see the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.
> - [Initialize SDK](Initialize-SDK)
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)