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
        
        // Default CAS initialization, link [here](#initialization) for more details
        CAS.buildManager().initialize(); 

        String appToken = "{YourAppToken}";
        String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
        AdjustConfig config = new AdjustConfig(this, appToken, environment);
        Adjust.onCreate(config);
    }
}
```

#### Track Impression Level Data
You can track your Impression Level Data with help of our [Ad Content Callback](Ad-Content-Callback).

```java
class MyActivity implements AdCallback {
  void showInterstitial() {
      CAS.getManager().showInterstitial(MyActivity.this, this);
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
