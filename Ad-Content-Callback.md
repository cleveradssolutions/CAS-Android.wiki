
## Subscribe listener to Ad Loading response
```java
manager.getOnAdLoadEvent().add(new AdLoadCallback(){
    @AnyThread
    override void onAdFailedToLoad(AdType type, String error){
        // Callback on AdType failed to load and cant be shown.
    }
    
    @AnyThread
    override void onAdLoaded(AdType type){
        // Callback on AdType loaded and ready to shown.
    }
})
```

## Ad Callback
Through the use of AdCallback, you can listen for lifecycle events, such as when an ad is closed or the user leaves the app. 

To register for ad events, set the `listener` property on CASBannerView to an object for banner or set argument on show ad, that implements the AdCallback protocol. Generally, the class that implements banner ads also acts as the listener class, in which case, the `listener` property can be set to `this`. 

```java
// Executed when the ad is displayed.
// @param ad Information of displayed ad.
void onShown(com.cleversolutions.ads.AdStatusHandler ad);

// Executed when the ad is failed to display.
// The Banner may automatically appear when the Ad is ready again.
// This will trigger the [onShown] callback again.
void onShowFailed(String message);

// Executed when the user clicks on an ad.
void onClicked();

// Executed when the Ad is completed.
// Banner Ad does not use this callback.
void onComplete();

// Executed when the ad is closed.
// The Banner Ad cannot be displayed automatically after this callback for the current view.
// If you decide to show the Banner Ad on this view then you need refresh view visibility.
void onClosed();
```