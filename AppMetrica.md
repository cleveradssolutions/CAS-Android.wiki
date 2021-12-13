- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of AppMetrica SDK into your application is presented in the official source [here](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/concepts/android-initialize.html?lang=en).

## Track CAS revenue
### Initialization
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

- In your `Application` class, find or create the `onCreate` method. Add the following code to initialize the `AppMetrica SDK`:
```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        //Initialize CAS
        CAS.buildManager().initialize(); 

        String key = "{Your_API_key}";
        // Creating an extended library configuration.
        YandexMetricaConfig config = YandexMetricaConfig.newConfigBuilder({Your_API_key}).build();
        // Initializing the AppMetrica SDK.
        YandexMetrica.activate(getApplicationContext(), config);
        // Automatic tracking of user activity.
        YandexMetrica.enableActivityAutoTracking(this);
    }
}
```
Replace `{Your_API_key}` with your `API key`. The `API key` is a unique application identifier that is issued in the AppMetrica web interface during [app registration](https://passport.yandex.com/auth?retpath=https%3A%2F%2Fappmetrica.yandex.com%2Fapplication%2Fnew&origin=appmetrica).

### Track Impression Level Data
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

     Map<String, Object> eventParameters = new HashMap<String, Object>();
     eventParameters.put("Network", ad.getNetwork());
     eventParameters.put("AdType", ad.getAdType().name());
     
     if(ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         eventParameters.put("CPM", ad.getCpm());
         eventParameters.put("PriceAccuracy", 
              ad.getPriceAccuracy() == PriceAccuracy.FLOOR ? "FLOOR" : "BID");
     } else { 
         eventParameters.put("PriceAccuracy", "UNDISCLOSED");
     }
    
     YandexMetrica.reportEvent("New impression", eventParameters);
  }
}
```
