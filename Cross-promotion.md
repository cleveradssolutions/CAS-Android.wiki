> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).

Cross promotion is an app marketing strategy in which app developers promote one of their titles on another one of their titles. Cross promoting is especially effective for developers with large portfolios of games as a means to move users across titles and use the opportunity to scale each of their apps. This is most commonly used by hyper-casual publishers who have relatively low retention, and use cross promotion to keep users within their app portfolio.

Start your cross promotion campaign with CAS [here](https://cleveradssolutions.com).

Add sdk to the dependencies section of your application:
```gradle
dependencies {
  ...
  implementation "com.cleversolutions.ads:cas-promo:2+"
}
```

### Do not advertise installed apps to the user
[Android 11 changes](https://developer.android.com/about/versions/11/privacy/package-visibility) how apps can query and interact with other apps that the user has installed on a device.  
Using the `<queries>` element, apps can define the set of other packages that they can access. This element helps encourage the principle of least privilege by telling the system which other packages to make visible to your app, and it helps app stores like Google Play assess the privacy and security that your app provides for users.

If your app targets Android 11 or higher, you might need to add the `<queries>` element in your app's manifest file. Within the `<queries>` element, you can specify packages by names of others applications involved in Cross promotion.
```xml
<manifest package="com.example.game">
  <queries>
      <!-- Specific apps you interact with, eg: -->
      <package android:name="com.example.app1" />
      <package android:name="com.example.app2" />
  </queries>
  ...
</manifest>
```

***
> **What’s Next?**  
> 
> - Follow our integration guides and implement our Ad Units:
>   - [Banner Ads](Banner-Ads)
>   - [Interstitial Ads](Interstitial-Ads)
>   - [Rewarded Ads](Rewarded-Ads)
>   - [App Open Ads](App-Open-Ads)
> - [Verify your integration](Verify-Integration)