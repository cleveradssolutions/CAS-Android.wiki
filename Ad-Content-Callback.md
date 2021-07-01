Through the use of `AdCallback`, you can listen for lifecycle events, such as when an ad is closed or the user leaves the app. 

To register for ad events, set the `listener` property on [CASBannerView](Banner-Ads) to an object for banner or set argument on show ad, that implements the AdCallback interface. Generally, the class that implements banner ads also acts as the listener class, in which case, the `listener` property can be set to `this`. 

```java
class MyActivity implements AdCallback {
  @Override
  void onShown(AdStatusHandler ad){
     // Executed when the ad is begin displayed.
     // AdStatusHandler is information of ad impression.

    if(ad.getPriceAccuracy() == PriceAccuracy.UNDISCLOSED) {
        Log.d(tag,"Begin impression " + ad.getAdType().name() + " ads with undisclosed cost from " + ad.getNetwork());
    } else {
        val accuracy = ad.getPriceAccuracy() == PriceAccuracy.FLOOR ? "a floor" : "an average";
        Log.d(tag, String.format("Begin impression %s ads with %s cost of %.4f CPM from %s.",
            ad.getAdType().name(), accuracy, ad.getCpm(), ad.getNetwork()));
    }
  }

  @Override
  void onShowFailed(String message){
    // Executed when the ad is failed to display.
  }

  @Override
  void onClicked(){
    // Executed when the user clicks on an ad.
  }

  @Override
  void onComplete(){
    // Executed when the Ad is completed.
    // Banner Ad does not use this callback.
  }

  @Override
  void onClosed(){
    // Executed when the ad is closed.
    // The Banner Ad cannot be displayed automatically after this callback for the current view.
    // If you decide to show the Banner Ad on this view then you need refresh view visibility.
  }
}
```

⚠️ Warning. When an error occurs during ad impression, executed the `onShowFailed()` only.  
`onClosed()` in this case will not be executed, since the impression is not considered successful.

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)