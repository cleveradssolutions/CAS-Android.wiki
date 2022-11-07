> :zap: Before you start  
> Make sure you have correctly [setup project settings](Project-Setup).
***

To link your project with the mediation settings, you need to have a registered account and an application in the CAS system.

> ⭐ **Note:** If you haven't created an CAS account and registered the app yet, now's a great time to do so.
  
In a real app, it is important that you use your actual settings file and AdMob app ID.  
If you just want to experiment or test the SDK, you can skip adding settings resources and use the sample app ID shown below. 

1. Sign In https://cleveradssolutions.com.
2. Select the Applications section on the right panel.
3. Click the plus(**+**) button and follow the instructions on the form. It may take up to 30 minutes to register the app in the CAS system.
4. After the registration completed, click the **Action** button in the row of your application

![image](https://user-images.githubusercontent.com/22005013/151503585-130afafa-b02c-47d4-ae72-ee9bce7855ce.png)  

## Add CAS settings resources
CAS uses a mediation configuration caching system to handle unexpected situations. We recommend that you regularly update settings file to improve the stability of the mediation.
1. Click **Download CAS settings** button.
2. A `cas_settings[settings_id].json` file will be downloaded.
3. Move your config file into the **module (app-level)** `/src/res/raw/` directory of your app.  

### What do you need to know about this config file?
- The CAS config file contains unique, but non-secret identifiers for your project. 
- Please do not change the name of the file. Make sure the config file name is not appended with additional characters, like `(2)`.
- The `[settings_id]` is the internal unique identifier of the resource.  
- If you have multiple CAS manager IDs in your project, you must associate each CAS ID with a registered app in the CAS console so that each app can have its own `cas_settings[settings_id].json` file.

***
> 🔗 **Done! What’s Next?**  
> 
> - Read about [Advanced integration](Advanced-integration) to add more ad networks.
> - Follow additional steps to integrate some ad networks if used:
  >   - [Google AdMob](Additional-Google-AdMob-steps)
  >   - [Meta AudienceNetwork](Additional-Meta-AudienceNetwork-steps)
  >   - [Yandex Mobile Ads](Additional-Yandex-Mobile-Ads-steps)