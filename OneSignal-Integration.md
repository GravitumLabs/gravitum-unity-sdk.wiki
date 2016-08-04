Gravitum uses the OneSignal platform for processing a push notification. In order to use Gravitum&#39;s intelligent player retention features, you must integrate the OneSignal SDK with your game.

**OneSignal App Setup**

- Please signup for a free OneSignal account if you don&#39;t already have one.
- From the OneSignal Admin panel Add a New App

**One Signal SDK Integration**

The overall procedure is detailed here: [https://documentation.onesignal.com/docs/using-onesignal-in-your-unity-sdk-app](https://documentation.onesignal.com/docs/using-onesignal-in-your-unity-sdk-app)

1. Install the OneSignal Unity SDK

See the procedure here: [https://documentation.onesignal.com/docs/installing-the-onesignal-sdk](https://documentation.onesignal.com/docs/installing-the-onesignal-sdk)

1.
  1. Step 1: Import the plugin as described
  2. Step 2: Adding code
    1. **DO NOT** Add the Required code as described in the OneSignal docs
    2. Please use the provided &quot;GravitumOneSignalInit.cs&quot; script by attaching it to an object in the first scene of your game.
  3. Step 3: Android Setup. Follow the instructions especially regarding Google Play Services Libraries

1. Android Configuration

[https://documentation.onesignal.com/v2.0/docs/android-generating-a-gcm-push-notification-key](https://documentation.onesignal.com/v2.0/docs/android-generating-a-gcm-push-notification-key)

- Follow Steps 1-4 as described
- Please note the Sender ID &amp; Project Number. We will need this to configure Gravitum as well.

1. GravitumOneSignalInit.cs Configuration
  1. In the script provided with the Gravitum SDK, please enter the OneSignal app iD and Google Project number (above)

//OneSignal Init

        string appId = &quot;########&quot;;//Insert your OneSignal app ID (from the onesignal dashboard) here. E.g. &quot;79a1aa3c-69a4-444c-9d2a-194d16175848&quot;

        string googleProjectNumber = &quot;#######&quot;;// Insert your Google project number(also called SenderID) from the GoogleDeveloper Dashboard / Google Services Zizard here. E.g. &quot;178716085905&quot;

  OneSignal.Init(appId, googleProjectNumber, HandleNotification);

1.
  1. Atttach the script to any object in the first scene of your game
2. Please see ( [https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started)](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started)) for setting up the core Gravitum SDK.