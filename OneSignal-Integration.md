Gravitum uses the OneSignal platform for processing a push notification. In order to use Gravitum&#39;s intelligent player retention features, you must integrate the OneSignal SDK with your game. To make things easy, we have included [an init script](https://github.com/GravitumLabs/gravitum-unity-sdk/blob/master/GravitumOneSignalInit.cs) that initializes both Gravitum & OneSignal correctly.

### Configure GCM for Android ###
See [OneSignal Android Config Documentation](https://documentation.onesignal.com/v2.0/docs/android-generating-a-gcm-push-notification-key)

* Steps 1-3: Obtain Google Server API Keys and Google Project Number.
If you have been following our steps you should have done this in the [last step](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Android-Platform-Setup). You do not need to do it again. 

* Step 4: Configure GCM Keys on the OneSignal Dashboard

###Install the OneSignal Unity SDK###

See the procedure here: [OneSignal Documentation](https://documentation.onesignal.com/docs/installing-the-onesignal-sdk)

* Step 1: Import the Unity 5 package as described
* Step 2: Adding code(Please use [GravitumOneSignalInit.cs](https://github.com/GravitumLabs/gravitum-unity-sdk/blob/master/GravitumOneSignalInit.cs) instead.

**DO NOT** Add the Required code as described in the OneSignal docs Step 2. Please use the provided &quot;[GravitumOneSignalInit.cs](https://github.com/GravitumLabs/gravitum-unity-sdk/blob/master/GravitumOneSignalInit.cs)&quot; script by attaching it to an object in the first scene of your game.

* Step 3: Android Setup. Follow the instructions especially regarding Google Play Services Libraries

### GravitumOneSignalInit.cs Configuration ###

* Step 1: In the script provided with the Gravitum SDK, please enter the OneSignal app iD and Google Project number / Sender ID (obtained above)

```cs
//OneSignal Init
string appId = "########";//Insert your OneSignal app ID (from the OneSignal dashboard) here. E.g. "79a1aa3c-69a4-444c-9d2a-194d16175848";
string googleProjectNumber = "#######";// Insert your Google project number(also called SenderID) from the GoogleDeveloper Dashboard / Google Services Wizard here. E.g. "178716085905"
OneSignal.Init(appId, googleProjectNumber, HandleNotification);
```
* Step 2: Attach the script to any object in the first scene of your game
* **Note**: You may come across the compile error: "namespace name `OneSignalPush' could not be found.". Fix this by Dragging the Assets > OneSignal folder into the Assets > Plugins directory.  

![MoveOnesignalUnderPlugins.jpg](https://bitbucket.org/repo/ELjg5a/images/2929741769-MoveOnesignalUnderPlugins.jpg)

### Build & Send a Test Push
Build & Run your game on an Android device for testing. Once your game is running on a device go to the OneSignal dashboard to send a test push message.

There are many ways to do this on OneSignal. For testing, you can go to to Users>All Users. Find the device you are using and add it as a test user:

![OneSignal Add Test User](https://bitbucket.org/repo/ELjg5a/images/1734331493-Os-add%20test%20users.jpg)

Compose a new message via New Message. Select the "Send To Test Users" tab and ensure that the test user you created is checked.

![](https://bitbucket.org/repo/ELjg5a/images/4074908363-SendPush2TestUsers.jpg)

If you receive this test push notification on your game you are all setup with the Gravitum SDK with push notifications enabled.

### Integrate Gravitum across your game ###
If you have followed the steps you should have setup the core [Gravitum Analytics SDK](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started) and integrated [Push Notifications](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/OneSignal-Integration). 

You are now ready to start using all the available Gravitum methods (user identifiers, custom events, purchase events) to capture and influence player behaviour.
Please see: [Gravitum - API Reference](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/API-Reference) to setup data capture throughout your game.