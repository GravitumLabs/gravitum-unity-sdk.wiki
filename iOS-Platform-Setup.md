## iOS Platform Setup ##

When your game-specific logic will have be done with configured Gravitum Unity SDK settings ([link to those instructions](https://bitbucket.org/autopushteam/gravitum-unity-sdk/wiki/Getting%20Started)), you can make a build on iOS platform. Reveal project in Xcode. And there are two steps to complete platform setup:

First, you need to fill the corresponding fields in Xcode target settings: signed certificate (Developer ID) and attached to it bundle id.  

![Unity-iPhone_xcodeproj_cert.png](http://gravitum.com/images/github/Unity/453787455-Unity-iPhone_xcodeproj_cert.png)

And second - (in Capabilities) you need to turn on Push Notifications and Remote Notifications at Background Modes

![Unity-iPhone_xcodeproj_settings.png](http://gravitum.com/images/github/Unity/488531233-Unity-iPhone_xcodeproj_settings.png)

That's it! 