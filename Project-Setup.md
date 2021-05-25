1. [Add Maven repositories](#add-maven-repositories)
2. [Migrate to AndroidX](#migrate-to-androidx)
3. [Set Java Version](#set-java-version)
4. [Enable MultiDEX](#enable-multidex)
5. [Manifest Permissions](#manifest-permissions)
6. [Add own settings file](#add-own-settings-file)
7. [Network security configuration](#network-security-configuration)
***

> ⭐ Starting from version 2.1.2 Clever Ads Solution migrated from [Bintray to MavenCentral](https://github.com/cleveradssolutions/CAS-Android/releases/tag/2.1.2). 

## Add Maven repositories
Add the following to your app’s **build.gradle** file inside `repositories` block:
```gradle
repositories {
     google()
     mavenCentral()
     jcenter() // Still used by Kidoz and Unity Ads
     maven { url "https://android-sdk.is.com/" }
     maven { url "https://dl.bintray.com/superawesome/SuperAwesomeSDK" }
     maven { url "https://sdk.tapjoy.com/" }
     maven { url  "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" }
      ...
}
```

#### ⚠️ Please ignore the following Android Studio warning.
> Please remove usages of `jcenter()` Maven repository from your build scripts and migrate your build to other Maven repositories.  
> This repository is deprecated and it will be shut down in the future.  

Some networks did not have time for migrate to alternative maven. Such as Kidoz. We will keep you informed.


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
   multiDexEnabled true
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

## Manifest Permissions
Add the following permissions to your `AndroidManifest.xml` file inside the `<manifest>` tag but outside the `<application>` tag:
```xml
<manifest>
 <uses-permission android:name="android.permission.INTERNET" />
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
 <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
 <application></application>
</manifest>
```
### Optional permissions
`VIBRATE` permission is used for certain ads that vibrate during play. This is a normal level permission, so this permission just needs to be defined in the manifest to enable this ad feature.
```xml
<manifest>
 <uses-permission android:name="android.permission.VIBRATE" />
</manifest>
```
`ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` permissions is not a mandatory permission, however, including it will enable accurate ad targeting.
```xml
<manifest>
 <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
 <!-- OR -->
 <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```
`WRITE_EXTERNAL_STORAGE` permission is used for certain ads that allow the user to save a screenshot to their phone. 
Note that with this permission on devices running Android 6.0 (API 23) or higher, this permission must be requested from the user. 
See [Requesting Permissions](https://developer.android.com/training/permissions/requesting) for more details. 
```xml
<manifest>
 <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```
### Included permissions in SDK
Sometimes permissions are included in the partner SDK’s internal AndroidManifest.  
To remove a specific embedded permission (for example, ACCESS_COARSE_LOCATION), add the following tag to your top level AndroidManifest during integration:
```xml
<manifest>
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="remove"/>
</manifest>
```

## Add own settings file

1. Follow the [link](http://psvpromo.psvgamestudio.com/cas-settings.php) to download a **cas_settings[own_id].json** file and drop into the `src/res/raw/` folder of your project.  

2. (If you use AdMob) Add AdMob App ID to your app's **AndroidManifest.xml** file by adding a `<meta-data>` tag with name `com.google.android.gms.ads.APPLICATION_ID`, as shown below.  
For `android:value` insert AdMob App ID in quotes, as shown below.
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
**Note:** If you haven't created an CAS account and registered an app yet, now's a great time to do so. In a real app, it is important that you use your actual AdMob app ID, not the one listed above. If you're just looking to experiment with the SDK in a Hello World app, though, you can use the sample App ID shown above.

## Network security configuration
Android 9.0 (API 28) blocks cleartext (non-HTTPS) traffic by default, which can prevent ads from serving correctly. Read more about [Network security configuration](https://developer.android.com/training/articles/security-config)  

1. Create `res/xml/network_security_config.xml` file, add `base-config` tag with sets `cleartextTrafficPermitted` attribute to `true`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />
        </trust-anchors>
    </base-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">127.0.0.1</domain>
    </domain-config>
</network-security-config>
```
2. Add the `network_security_config.xml` file to your **AndroidManifest.xml**:
```xml
<manifest>
    <application 
		...
        android:networkSecurityConfig="@xml/network_security_config">
    </application>
</manifest>
```

***
> **What’s Next?**  
> 
> Integrate mediation SDK to the dependencies section of your application:
> - [Optimal Ads solution](Optimal-Ads-solution)
> - [Families Ads solution](Families-Ads-solution)
> - [Cross promotion](Cross-promotion)
> - [Advanced integration](Advanced-integration)