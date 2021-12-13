- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of Adjust SDK into your application is presented in the official source [here](https://github.com/adjust/android_sdk).

## Track CAS revenue
#### Initialization
We recommend using a global Android [Application](http://developer.android.com/reference/android/app/Application.html) class to initialize the SDK. If you don't have one in your app, follow these steps:

- Create a class that extends the Application.

- Open the `AndroidManifest.xml` file of your app and locate the `<application>` element.

- Add the attribute `android:name` and set it to the name of your new application class.

In our example app, we use an `Application` class named `GlobalApplication. Therefore`, we configure the manifest file as:
```java
<application
   android:name=".GlobalApplication"
   <!-- ... -->
 </application>
```

- In your `Application` class, find or create the `onCreate` method. Add the following code to initialize the `Adjust SDK`:
```java
import com.adjust.sdk.Adjust;
import com.adjust.sdk.AdjustConfig;

public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        //Initialize CAS
        CAS.buildManager().initialize(); 

        //Initialize AdjustSDK
        String appToken = "{YourAppToken}";
        String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
        AdjustConfig config = new AdjustConfig(this, appToken, environment);
        Adjust.onCreate(config);
    }
}
```
Replace `{YourAppToken}` with your app token. You can find this in your Adjust [dashboard](https://www.adjust.com).

Next, you must set the `environment` to either `sandbox` or `production` mode:

```java
String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
String environment = AdjustConfig.ENVIRONMENT_PRODUCTION;
```

> ⚠️ Important: Set the value to `AdjustConfig.ENVIRONMENT_SANDBOX` if (and only if) you or someone else is testing your app. Make sure to set the environment to `AdjustConfig.ENVIRONMENT_PRODUCTION` before you publish the app. Set it back to `AdjustConfig.ENVIRONMENT_SANDBOX `if you start developing and testing it again.

Adjust use this environment to distinguish between real traffic and test traffic from test devices. Keeping the environment updated according to your current status is very important!

#### Track Impression Level Data
Use our [Ad Content Callback](Ad-Content-Callback) for tracking your Impression Level Data.

```java
class MyActivity implements AdCallback {
  MediationManager manager; 
  CASBannerView banner;

  void createBanner() {
      banner = new CASBannerView(this, manager);
      banner.setListener(this);
  }

  void showInterstitial() {
      manager.showInterstitial(MyActivity.this, this);
  }

  void showRewarded() {
      manager.showRewarded(MyActivity.this, this);
  }

  @Override
  void onShown(AdStatusHandler ad) {
     // Executed when the ad is begin displayed.
     // AdStatusHandler is information of ad impression.

     AdjustEvent adjustEvent = new AdjustEvent(ad.getAdType().name());
     adjustEvent.addCallbackParameter("Network", ad.getNetwork());
     
     if(ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         adjustEvent.setRevenue(ad.getCpm(), "USD");
         adjustEvent.addCallbackParameter("PriceAccuracy", ad.getPriceAccuracy() == PriceAccuracy.FLOOR ? "FLOOR" : "BID");
     }
     else { 
         adjustEvent.addCallbackParameter("PriceAccuracy", "UNDISCLOSED");
     }
    
     Adjust.trackEvent(adjustEvent);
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
