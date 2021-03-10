1. [Add Maven repositories](#add-maven-repositories)
2. [Migrate to AndroidX](#migrate-to-androidx)
3. [Set Java Version](#set-java-version)
4. [Enable MultiDEX](#enable-multidex)
5. [Add own settings file](#add-own-settings-file)
***

## Add Maven repositories
Add the following to your app’s **build.gradle** file inside `repositories` block:
```gradle
repositories {
      google()
      jcenter()
      maven { url "https://jitpack.io" }
      maven { url "https://dl.bintray.com/cleveradssolutions/CAS-Android" }
      maven { url "https://adcolony.bintray.com/AdColony" }
      maven { url "https://dl.bintray.com/ironsource-mobile/android-sdk" }
      maven { url "https://chartboostmobile.bintray.com/Chartboost" }
      maven { url 'http://dl.bintray.com/gabrielcoman/maven' }
      maven { url "http://dl.bintray.com/superawesome/SuperAwesomeSDK" }
      ...
}
```

## Migrate to AndroidX 
As of SDK 18.0.0, Google migrated from Android Support Libraries to Jetpack (AndroidX) Libraries. Refer to the [Google Play services release notes](https://developers.google.com/android/guides/releases#june_17_2019) for more information.  

Due to this, we working with the AdMob adapter it’s required that your project migrates from Android Support Libraries to Jetpack Libraries (Android X) if you are using any. Please refer to [Migrating to AndroidX](https://developer.android.com/jetpack/androidx/migrate) for more information.  

In case you can not migrate the project using this tool, you can use the following flags in gradle.properties, to build your project using AndroidX. 
-  android.useAndroidX = true  
-  android.enableJetifier = true  
## Set Java Version
Our SDK requires for correct operation to determine the Java version in Gradle. Add the following line to the android element in your application module’s build script. 
```gradle
android{
    ...
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
}
```

## Enable MultiDEX 
At times, including the CAS SDK may cause the 64K limit on methods that can be packaged in an Android dex file to be breached. This can happen if, for example, your app packs a lot of features for your users and includes substantive code to realize this.  

If this happens, you can use the multidex support library to enable building your app correctly. To do this:  
- Modify the **defaultConfig** to mark your application as multidex enabled:  
```gradle
defaultConfig {
   ...
   multiDexEnabled true // add this to enable multi-dex
}
```
- Add the following line to the dependencies element in your application build script. 
```gradle
dependencies {
    implementation 'androidx.multidex:multidex:2.0.1'
    ...
}
```

> You can read more about MultiDex on the [Android Deleveloper page](https://developer.android.com/studio/build/multidex).

## Add own settings file

1. Follow the [link](http://psvpromo.psvgamestudio.com/cas-settings.php) to download a **cas_settings[own_id].json** file and drop into the `src/res/raw/` folder of your project.  

2. Add your AdMob App ID to your app's AndroidManifest.xml file by adding a <meta-data> tag with name com.google.android.gms.ads.APPLICATION_ID, as shown below.  
  
For android:value insert your own AdMob App ID in quotes, as shown below.
```xml
<manifest>
  <application>
    ...
    <!-- Sample AdMob App ID: ca-app-pub-3940256099942544~3347511713 -->
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
  </application>
</manifest>
```
***

> **What’s Next?**  
> 
> Integrate mediation SDK to the dependencies section to your application:
> - [Optimal Ads solution](Optimal-Ads-solution)
> - [Families Ads solution](Families-Ads-solution)
> - [Cross promotion](Cross-promotion)
> - [Advanced integration](Advanced-integration)