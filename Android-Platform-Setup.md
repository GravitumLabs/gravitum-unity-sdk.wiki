To begin, we'll obtain a Google Server API Key and Google Project Number (or Sender ID). These keys allow Gravitum to use Google Cloud Messaging send push notifications to the user devices.

Let's start with [Google Services Wizard](https://developers.google.com/mobile/add?platform=android&cntapi=gcm). Create the new application or choose the existing one you use for your game project. Gravitum service doesn't use your package name itself, so, you may leave *Android package name* an empty and provide it in future.

![screen5.png](http://gravitum.com/images/github/Android/2546548015-screen5.png)

Provide all the necessary data and press ***Choose and configure services***. It will take some time for a project to be created. 

Next step is to enable *Cloud Messaging* service for your application.
Press ***Enable Google Cloud Messaging*** as shown below

![screen6.png](http://gravitum.com/images/github/Android/3119432576-screen6.png)

If succeeded, the next popup will appear

![screen7.png](http://gravitum.com/images/github/Android/1790297780-screen7.png)

Note down your **Google Server API key** and  **Sender ID** . The Sender ID is also known as the Project Number. You'll need this later in the SDK installation guide.

The **Server API Key** is the Android push token that will be required in the admin section setup of the project.

Let's start the push notifications setup for the [Admin Section](https://admin.gravitum.com) now that you have the Server API Key from the previous GCM section setup. 

 Select Projects in Admin Dashboard

![](http://gravitum.com/images/github/Android/ProjectsDashboard.png)

 Select List in Project sections

![](http://gravitum.com/images/github/Android/ProjectsDashboard2.png)

 Select the Android Icon 

![](http://gravitum.com/images/github/Android/ProjectsDashboard3.png)

 Enter your Android Push Token which you received in the previous GCM Section setup. 

![](http://gravitum.com/images/github/Android/ProjectsDashboard4.png)

Now it's time to dive into Unity, configure all Gravitum Unity SDK settings and start to programming your game-specific logic.

Next Step: [here](https://github.com/GravitumLabs/gravitum-unity-sdk/wiki/Getting-Started). 