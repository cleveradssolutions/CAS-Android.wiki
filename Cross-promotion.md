> :zap: Before you start  
> Make sure you have correctly [setup the project](Project-Setup).
***

Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.

Start your cross promotion campaign with CAS [here](https://cleveradssolutions.com).

Add sdk to the dependencies section of your application:
```gradle
dependencies {
  ...
  implementation "com.cleveradssolutions:cas-promo:3.0.2"
}
```

## Analytics collection
Sets CAS analytics collection is enabled for this app on this device.    
By default it is disabled. This setting is persisted across app sessions.  
```java
CAS.getSettings().setAnalyticsCollectionEnabled(true);
```

if your application uses [Firebase Analytics](https://firebase.google.com/docs/analytics)  then this service will be used by default.
You also have the option to implement a custom analytics event handler:
```java
import android.os.Bundle;
import com.cleversolutions.basement.CASAnalytics;

class CustomCASAnalyticsHandler implements CASAnalytics.Handler {
  
  public static void setAnalyticsHandler(){
     CASAnalytics.setHandler(new CustomCASAnalyticsHandler());
     CAS.getSettings().setAnalyticsCollectionEnabled(true);
  }

  @Override
  public void log(String eventName, Bungle content){
    // TODO: Handle event content
  }
}
```

***
> 🔗 **Done! What’s Next?**  
>
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.