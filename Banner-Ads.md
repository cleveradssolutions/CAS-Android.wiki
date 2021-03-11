> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-SDK). 

- [Add to the layout](#add-to-the-layout)
- [Create programmatically](#create-programmatically)
- [Ad Size](#ad-size)
  - [Adaptive Banners](#adaptive-banners)
  - [Smart Banners](#smart-banners)
- [Load Banner Ad](#load-banner-ad)
- [Check Ad Availability](#check-ad-availability)
- [Banner refresh rate](#banner-refresh-rate)
- [Hardware acceleration for video ads](#hardware-acceleration-for-video-ads)
***

Banner ads occupy a spot within an app's layout, either at the top or bottom of the device screen. They stay on screen while users are interacting with the app, and can refresh automatically after a certain period of time. If you're new to mobile advertising, they're a great place to start.  

This guide shows you how to integrate banner ads from CAS into an Android app. Banner ads are displayed in CASBannerView objects from module CleverAdsSolutions, so the first step toward integrating banner ads is to include a CASBannerView in your view hierarchy. This is typically done either with the layout or programmatically.

## Add to the layout 
The first step toward displaying a banner is to place `CASBannerView` in the layout for the Activity or Fragment in which you'd like to display it. The easiest way to do this is to add one to the corresponding XML layout file. Here's an example that shows an activity's `CASBannerView`:  
```xml
# main_activity.xml
...
  <com.cleversolutions.ads.android.CASBannerView 
      xmlns:ads="http://schemas.android.com/apk/res-auto"
      android:id="@+id/bannerView"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      android:gravity="center"
      ads:bannerSize="Standard320x50"/>
...
```
Note the following required attributes:  
`ads:bannerSize` - Set the ad size you'd like to use.  
See the banner size section below for details.  

## Create programmatically
```java
CASBannerView bannerView = new CASBannerView(this, manager);

// Select banner Size
bannerView.setSize(AdSize.Standard320x50);

// Add bannerView to your view hierarchy.
parentView.addView(bannerView);
// OR
activity.addContentView(bannerView, new LayoutParams(...));
```

## Ad Size
| Size in dp (WxH) |      Description     |    Availability    |  AdSize constant |
|:----------------:|:--------------------:|:------------------:|:----------------:|
|      320x50      |    Standard Banner   | Phones and Tablets |      BANNER      |
|      728x90      |    IAB Leaderboard   |       Tablets      |    LEADERBOARD   |
|      300x250     | IAB Medium Rectangle | Phones and Tablets | MEDIUM_RECTANGLE |

### Adaptive Banners
Adaptive banners are the next generation of responsive ads, maximizing performance by optimizing ad size for each device.  
To pick the best ad size, adaptive banners use fixed aspect ratios instead of fixed heights. This results in banner ads that occupy a more consistent portion of the screen across devices and provide opportunities for improved performance. [You can read more in this article.](https://developers.google.com/admob/android/banner/adaptive)

Use the appropriate static methods on the ad size class, such as AdSize.getAdaptiveBanner(context, maxWidthDPI) to get an adaptive AdSize object.
```java
// Get adaptive size in container view group:
adaptiveSize = AdSize.getAdaptiveBanner(viewGroup);
// Get adaptive size in full screen width:
adaptiveSize = AdSize.getAdaptiveBannerInScreen(context);
// Get adaptive size with width parameter:
adaptiveSize = AdSize.getAdaptiveBanner(context, maxWidthDPI);

// After create Apadtive size need call MediationManager:
manager.setBannerSize(adaptiveSize);
// OR same to CASBannerView
bannerView.setSize(adaptiveSize);
```

### Smart Banners
Typically, Smart Banners on phones have a BANNER size. Or on tablets a LEADERBOARD size.

Use the static method getSmartBanner(context) in the AdSize class to get the smart AdSize object.
```java
smartSize = AdSize.getSmartBanner(context);

// After create Smart size need call CASBannerView:
bannerView.setSize(smartSize);
```

## Load Banner Ad 
By default, the auto-load ads mode is used and a load method does not need to be called.  
If you use `LoadingManagerMode.Manual` then please call load after create `CASBannerView` and change banner size.  
Also you can use the load for cancel current impression and load next ad.
```java
bannerView.loadNextAd();
```

You can get a callback for the successful loading of an ad subscribe `MediationManager.`.  
```java
manager.getOnAdLoadEvent.Add(new AdLoadCallbackImpl{...});
```

## Check Ad Availability
You can ask for the ad availability directly by calling the following function:
```java
boolean bannerLoaded = manager.isAdReady(AdType.Banner);
```

## Banner refresh rate
An ad unit’s automatic refresh rate determines how often a new ad request is generated for that ad unit.  
We recommend using 30 seconds (Default) refresh rate.  
You may also set a custom refresh rate of 5-360 seconds.  
This setting is available for change through the web application settings.   

You can specify refresh rate **before** initialization to allow overrides settings by the web interface for a given session.
```java
CAS.getSettings().setBannerRefreshInterval(interval);
manager = CAS.initialize(...);
```
Or **after** initialization to override the web application settings for a given session.
```java
manager = CAS.initialize(..., new OnInitializationListener(){  
    void onInitialization(boolean success, String error){  
        // CAS manager initialization done  
        CAS.getSettings().setBannerRefreshInterval(interval);
    }  
} );
```

## Hardware acceleration for video ads
In order for video ads to show successfully in your banner ad views, [hardware acceleration](https://developer.android.com/guide/topics/graphics/hardware-accel) must be enabled.  

Hardware acceleration is enabled by default, but some apps may choose to disable it. If this applies to your app, we recommend enabling hardware acceleration for Activity classes that use ads.  

If your app does not behave properly with hardware acceleration turned on globally, you can control it for individual activities as well. To enable or disable hardware acceleration, you can use the `android:hardwareAccelerated` attribute for the <[application](https://developer.android.com/guide/topics/manifest/application-element)> and <[activity](https://developer.android.com/guide/topics/manifest/activity-element)> elements in your **AndroidManifest.xml**. The following example enables hardware acceleration for the entire app but disables it for one activity:
```xml
<application android:hardwareAccelerated="true">
    <!-- For activities that use ads, hardwareAcceleration should be true. -->
    <activity android:hardwareAccelerated="true" />
    <!-- For activities that don't use ads, hardwareAcceleration can be false. -->
    <activity android:hardwareAccelerated="false" />
</application>
```
See the [HW acceleration](https://developer.android.com/guide/topics/graphics/hardware-accel) guide for more information about options for controlling hardware acceleration. Note that individual ad views cannot be enabled for hardware acceleration if the Activity is disabled, so the Activity itself must have hardware acceleration enabled.

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)