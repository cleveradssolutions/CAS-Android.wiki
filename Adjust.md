- [Integration](#integration) 
  - [Add the SDK to your project](#add-the-sdk-to-your-project)
  - [Add permission to gather Google advertising ID](#add-permission-to-gather-google-advertising-id)
  - [Proguard settings](#proguard-settings)
- [Usage](#usage)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

### Integtration
#### Add the SDK to your project
***
If you are using Maven, add the following to your `build.gradle` file:

```java
implementation 'com.adjust.sdk:adjust-android:4.28.8'
implementation 'com.android.installreferrer:installreferrer:2.2'
```

#### Add permission to gather Google advertising ID
***
If you are targeting Android 12 and above (API level 31), you need to add the `com.google.android.gms.AD_ID` permission to read the device's advertising ID. Add the following line to your `AndroidManifest.xml` to enable the permission.

```java
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

For more information, see [Google's AdvertisingIdClient.Info](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info#public-string-getid) documentation.

#### Proguard settings
***
If you are using Proguard, add these lines to your Proguard file:
```java
-keep class com.adjust.sdk.** { *; }
-keep class com.google.android.gms.common.ConnectionResult {
    int SUCCESS;
}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {
    com.google.android.gms.ads.identifier.AdvertisingIdClient$Info getAdvertisingIdInfo(android.content.Context);
}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {
    java.lang.String getId();
    boolean isLimitAdTrackingEnabled();
}
-keep public class com.android.installreferrer.** { *; }
```
If you are not publishing your app in the Google Play Store, use the following `com.adjust.sdk` package rules:
```java
-keep public class com.adjust.sdk.** { *; }
```

### Usage

#### Initialization
***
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

        String appToken = "{YourAppToken}";
        String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
        AdjustConfig config = new AdjustConfig(this, appToken, environment);
        Adjust.onCreate(config);
    }
}
```

#### Track Impression Level Data
***
You can track your Impression Level Data with help of our [Ad Content Callback](Ad-Content-Callback).

```java
class MyActivity implements AdCallback {
  @Override
  void onShown(AdStatusHandler ad) {
     // Executed when the ad is begin displayed.
     // AdStatusHandler is information of ad impression.

     AdjustEvent adjustEvent = new AdjustEvent(ad.getAdType().name());
     adjustEvent.addCallbackParameter("PriceAccuracy", ad.getPriceAccuracy().ToString());
     adjustEvent.addCallbackParameter("Network", ad.getNetwork());
     
     if(ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         adjustEvent.setRevenue(ad.getCpm(), "USD");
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

For more information [link](https://github.com/adjust/android_sdk) here.