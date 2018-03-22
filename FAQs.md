### Is SDK available for both iOS and Android ?
No, It is available for Android Only.


### Where can I download the Tyroo Vid.Ai SDK?
To download the Vid.Ai SDK, click one of the following links:
https://github.com/tyrootechnology/vid.ai-app
http://wiki.tyroo.com/index.php/Vid.AI_SDK_Version_1.1.1


### Where can I go for help with integrating the SDK?
You can email us at support@tyroo.com


### How can I test integration is working correctly before release app ?
Before releasing your app to the store, it’s highly important that you test the integration is working properly. Please read through our [guide](https://github.com/tyrootechnology/vid.ai-app) on how you can test your implementation.


### Is there any other gradle dependency required to display ads ?
Yes, to display ads you need to add following dependencies:

 1.Picasso - v2.5.2

 2.Gson - v2.8.2

 3.Okhttp - v3.10.0

 4.Okio - v1.14.0

 5.RecyclerView - v25.3.1



### What permissions does our SDK require ?
Internet and write_external_storage permissions are required.
For example:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```


### What is AdView component?
AdView is XML UI element where you will actually see the ads.


### What is package name ?
Package name required for initialising the SDK is same as the package name of your app(as mentioned in play store).


### How many ad formats are available ?
There are four ad formats available:

1.Interstitial

2.OfferWall

3.InVideoFeed

4.Carousel



### Do I need AdView xml element in case of interstitial Ads? 
No, In case of Interstitial Ads AdView is not required.


### How i can customise the InVideoFeed ad format ?
To customise the InVideoFeed ad format you can follow this link :
https://github.com/tyrootechnology/vid.ai-app/wiki/In-Feed-Video#additional-feature-and-customization 


### For InVideoFeed ad format, Is there any minimum size dimension required?
InVideoFeed format requires minimum 150dp height and 200dp width (Without header and footer).


### Where can I raise my issues and queries ?
You can email us for your queries and issues at support@tyroo.com or can use git issue tracker https://github.com/tyrootechnology/vid.ai-app/issues


### How can I preload the ads?
See the [guidelines](https://github.com/tyrootechnology/vid.ai-app/wiki/In-Feed-Video#step-1-preload-video-ads) for preload ads.


### How can I cache the video ads?
To pre-cache the video ads or files you can set the ```enableCaching(true)``` method of the ```TyrooVidAiSdk``` class at the time of integration.


### What exactly do enableCaching(true/false) method?
When the caching is set true, then the video files will be downloaded and saved in cache directory of the device so that next time videos will be played through cache memory and are displayed quickly. Whereas enableCaching(false) method will not cache the video file and videos will be played directly from the url every time which can result in delayed video play.



### On Android, can I implement ads from non-activity class?
Yes, you can initialise the SDK inside non-activity class if you have application class context.


### When testing live ads, we see “Unable to show ads” error. What does it mean?
In case of NO FILL or EMPTY RESPONSE this error will be displayed.



### When testing live ads, we see “Internal Error-Sorry we are unable to show ads” error. What does it means?
Tyroo Vid.Ai works on VAST, If there is any problem related to VAST/Server response like empty response, Invalid VAST and No ads for particular Geo then this error message will be displayed.



### When testing live ads, we see “Poor or no internet connection” error. What does it means?
To show video ads Tyroo Vid.Ai sdk required minimum 400KB/sec internet speed. If the internet speed is less then minimum requirement then this message will be displayed.


