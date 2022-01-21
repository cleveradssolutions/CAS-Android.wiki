> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Load an ad](#load-an-ad)
- [Check the ad availability](#check-the-ad-availability)
- [Show the ad](#show-the-ad)
- [Allow Interstitial ads](#allow-interstitial-ads)
***
 
This guide explains how to integrate rewarded video ads into an Android app.  

## Load an ad
Manual load Rewarded ads.  
By default, the **auto-load ads mode is used** and a load method does not need to be called.  
If you use `LoadingManagerMode.Manual` then please call load before each show ad.  
```java
manager.loadRewardedAd();
```

You can get a callback for the successful loading of the ads:
```java
manager.getOnAdLoadEvent.Add(new AdLoadCallback(){...});
```

## Check the ad availability
You can ask for the ad availability directly by calling the following function:
```java
boolean adLoaded = manager.isAdReady(AdType.Rewarded);
```

## Show the ad
Before displaying a rewarded ad to users, you must present the user with an explicit choice to view rewarded ad content in exchange for a reward. Rewarded ads must always be an opt-in experience.  

The `showRewardedAd()` method requires `Activity` and [AdCallback](Ad-Content-Callback) instances as arguments. 
- `activity` The Activity instance should be the activity from which the rewarded ad is presented.
- `callback` The callback for Rewarded ad events.  
When you show a rewarded ad, you will use an `AdCallback` object to handle reward events `onComplete()`.
```java
manager.showRewardedAd(activity, new AdCallback(){
   @Override
   public void onComplete() {
       // Handle the reward.
       Log.d("TAG", "The user earned the reward.");
   }
   ...
});
```

## Allow Interstitial ads
Sometimes a situation occurs when filling Rewarded ads is not enough, in this case, you can allow the display of Interstitial ads to receiving a reward in any case. This option will compare ad cost and serve regular interstitial ads when rewarded video ads are expected to generate less revenue.  
Interstitial Ads does not require to watch the video to the end, but the `AdCallback.onComplete()` event will be invoked in any case.  
Disabled by default.  
```java
CAS.getSettings().setAllowInterstitialAdsWhenVideoCostAreLower(true);
```

***
> **What’s Next?**  
> 
> - Try another ad format:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [App Open Ads](App-Open-Ads)
> - See the [Privacy section](Privacy-laws) for ensuring your application is compliant with privacy regulations.