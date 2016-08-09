# Integration Testing

### Initialize the Gravitum SDK
Make sure you have followed the procedure in [Getting Started](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started) to initialize the Gravitum SDK.

### Test Game
The Gravitum SDK comes with a test scene under the Plugins > Gravitum > xExamples > Scenes folder. It includes a small script that sends up a dummy event called "sample_event" and a dummy purchase of "coins" on button press.
![Gravitum-ExampleScene.jpg](https://bitbucket.org/repo/ELjg5a/images/1787474264-Gravitum-ExampleScene.jpg)

Build & run this scene as a test game and run it on an android device. If you have initialized the SDK properly above, sample events will be sent to the server on button press.


You will see the following events on the Gravitum Admin Dashboard when you press the "Send Custom Event"

![Gravitum-ExampleSceneEventsOk.jpg](https://bitbucket.org/repo/ELjg5a/images/251753951-Gravitum-ExampleSceneEventsOk.jpg)

Congratulations. You have successfully integrated the Gravitum Analytics SDK. 


### Push Integration ###
Gravitum uses the OneSignal platform to send push messages. Once you are seeing events arriving on the Gravitum admin dashboard, you can proceed to [adding OneSignal](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/OneSignal-Integration) for push messaging.