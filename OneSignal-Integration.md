Gravitum uses the OneSignal platform for processing a push notification. In order to use Gravitum&#39;s intelligent player retention features, you must integrate the OneSignal SDK with your game.

The overall procedure is detailed here: [https://documentation.onesignal.com/docs/using-onesignal-in-your-unity-sdk-app](https://documentation.onesignal.com/docs/using-onesignal-in-your-unity-sdk-app)

###Install the OneSignal Unity SDK###

See the procedure here: [https://documentation.onesignal.com/docs/installing-the-onesignal-sdk](https://documentation.onesignal.com/docs/installing-the-onesignal-sdk)

* Step 1: Import the plugin as described
* Step 2: Adding code

**DO NOT** Add the Required code as described in the OneSignal docs. Please use the provided &quot;[GravitumOneSignalInit.cs](https://github.com/GravitumLabs/gravitum-unity-sdk/blob/master/GravitumOneSignalInit.cs)&quot; script by attaching it to an object in the first scene of your game.

* Step 3: Android Setup. Follow the instructions especially regarding Google Play Services Libraries

### Android Configuration ###

See the procedure here:[https://documentation.onesignal.com/v2.0/docs/android-generating-a-gcm-push-notification-key](https://documentation.onesignal.com/v2.0/docs/android-generating-a-gcm-push-notification-key)

* Follow Steps 1-4 as described
* Please note the Sender ID &amp; Project Number. We will need this to configure Gravitum as well.

### GravitumOneSignalInit.cs Configuration ###

* Step 1: In the script provided with the Gravitum SDK, please enter the OneSignal app iD and Google Project number (above)

```cs
//OneSignal Init
string appId = &quot;########&quot;;//Insert your OneSignal app ID (from the onesignal dashboard) here. E.g. &quot;79a1aa3c-69a4-444c-9d2a-194d16175848&quot;
string googleProjectNumber = &quot;#######&quot;;// Insert your Google project number(also called SenderID) from the GoogleDeveloper Dashboard / Google Services Zizard here. E.g. &quot;178716085905&quot;
OneSignal.Init(appId, googleProjectNumber, HandleNotification);
```
* Step 2: Atttach the script to any object in the first scene of your game

Please see: ( [https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started)](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started)) for setting up the core Gravitum SDK.