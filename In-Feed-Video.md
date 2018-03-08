## Prerequisite for rendering in-feed video ads

In order to display video ads at a certain placement, following methods need to be called. In case you have two placements inside an application where you want to display ads, then the entire set of methods need to be called again with the new placement id.

"In-Feed video" ad format consists of multimedia object with Header and Footer. Header contains title of the ad and footer contains description and call to action of the ad assets.

In-Feed requires minimum `150dp` height and `200dp` width(Without header and footer).

To show video ads with header and footer minimum `220dp` height and `200dp` width is required.

#### Additional Feature and Customization:

| Attribute Name | Description | 
| -------------- | ------------- |
| app:videoAutoPlay     | If set true, specifies that video ads automatically start playing when visible on screen. |
| app:displayHeader     | If you want to show/hide header, set this attribute to true/false. |
| app:displayFooter     | If you want to show/hide footer, set this attribute to true/false. |
| app:headerTextColor   | If you want to change the text color of the header bar, you can set it by using this attribute |
| app:headerTextSize    | You can change the Header text size using the this attribute. |
| app:footerTextColor    | If you want to change the text color of the footer bar, you can set it by using this attribute |
| app:footerTextSize    | If you want to change the text color of the footer bar, you can set it by using this attribute |
| app:showActionButton  | If you want to show/hide action button inside footer bar you can set it to true/false |
| app:tapToFullscreen   | If set true, video always open in full screen mode (applicable in case of videoAutoPlay is set to false) |
| app:textFont | You can also change the Header and Footer text font style using this attribute. To change font you should place the `.ttf` file in assets folder of the app module and pass the name of that `ttf` file into textFont attribute. |
| android:background  | By default AdView widget background color is transparent, so you can set its background color by using standard attribute `background`. |

### Step 1. PreLoad Video Ads
Publishers can pre-load the Video Ads to reduce the load time of the ads. 

Publisher needs to decide where to pre load the ads based on the users actions/events. 

Example 1- If a publisher wish to display the video ads on home screen of the application. In such cases, a publisher should pre-laod the video ads in application class or main activity or any event that occurs before the loading of home screen.

Example 2:- If a publisher wish to display ads once the user has finished editing a video or an image, in such cases publisher can do preloading of ads when the user has just started the editing event.


```Java
private void preloadAds() {
        try {
            tyrooVidAiSdk = new TyrooVidAiSdk(getApplicationContext(), new TyrooVidAiSdk.TyrooSdkListener() {
                @Override
                public void onSuccess(String s, String s1) {
                }
                @Override
                public void onRenderingAds(Boolean aBoolean) {
                }
                @Override
                public void onRenderedAds(Boolean aBoolean, String s) {
                }
                @Override
                public void onDisplayAds(Boolean aBoolean) {
                }
                @Override
                public void onFailure(String s) {
                }
            });

            ttyrooVidAiSdk = new TyrooVidAiSdk(getApplicationContext(), this);
            tyrooVidAiSdk.setPlacementId(placementId); //Your Placement ID as a String
            tyrooVidAiSdk.setDynamicPlacement(true);// Always set as true
            tyrooVidAiSdk.setPackageName(packageName); // Your application package name
            tyrooVidAiSdk.enableCaching(true); //set it true for preload videos file
            tyrooVidAiSdk.validate();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
```

### Step 2. Add AdView to the layout 
The first step toward displaying an In-feed video ad, You need to add `com.tyroo.tva.sdk.AdView` element to your xml layout and later you have to pass the instance of this AdView layout class in `setAdViewLayout(adViewLayout)` method.

```xml
<com.tyroo.tva.sdk.AdView
        android:id="@+id/adView"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:layout_alignParentBottom="true"
        android:visibility="visible"
        app:videoAutoPlay="true"
        app:tapToFullscreen="false"
        app:displayFooter="true"
        app:displayHeader="true"
        app:footerTextColor="@color/tvaColorPrimary"
        app:footerTextSize="13sp"
        app:headerTextColor="@color/tvaColorPrimary"
        app:headerTextSize="15sp"
        app:showActionButton="true"
        app:textFont="roboto.ttf" />
```


### Step 3: Create an instance of AdView

Open your Java Activity file and create an instance of `AdView`


```Java
import com.tyroo.tva.sdk.AdView;

.....

public class MainActivity extends AppCompatActivity implements TyrooVidAiSdk.TyrooSdkListener {

private AdView adView;

.....

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    adView = (AdView) findViewById(R.id.adView);
    initTyrooVidAiSdk();
}
```


### Step 4: Initialize Vid.AI SDK

After creating `AdView` instance, you need to initialize Vid.AI SDK before display ads. You need to create an instance of `TyrooVidAiSdk` class and implement `TyrooVidAiSdk.TyrooSdkListener` in Activity or Fragment. A developer can decide whether he wants to use an `Activity` or `Fragment`.


Here is the example how you can initialize the Vid.ai SDK.

```java
import com.tyroo.tva.sdk.AdView;
import com.tyroo.tva.sdk.TyrooVidAiSdk;


public class MainActivity extends AppCompatActivity implements TyrooVidAiSdk.TyrooSdkListener {

     private AdView adView;
     private TyrooVidAiSdk tyrooVidAiSdk;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        adView = (AdView) findViewById(R.id.adView);
        initTyrooVidAiSdk();
    }

    private void initTyrooVidAiSdk() {
        try {
            tyrooVidAiSdk = new TyrooVidAiSdk(getApplicationContext(), this);
            tyrooVidAiSdk.setPlacementId(placementId); //Your Placement ID as a String
	    tyrooVidAiSdk.setAdViewLayout(adView); //AdView Layout parameter as object
            tyrooVidAiSdk.setDynamicPlacement(true);// Always set as true
            tyrooVidAiSdk.setPackageName(packageName); // Your application package name
            tyrooVidAiSdk.enableCaching(true); //set it true for preload videos file
            tyrooVidAiSdk.validate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
 ```  


```Note: It’s important to use an Application Context instead of Activity context when calling TyrooVidAiSdk Constructor.```

### Step 5: Implement SDK Listener

To be notified of SDK ads lifecycle events, you must implement `TyrooVidAiSdk.TyrooSdkListener`. `TyrooSdkListener` is an interface in the `TyrooVidAiSdk` class that contains five callback methods. These methods will be called by the SDK when a state has changed: after successful SDK integration, after successful or unsuccessful ad render, after successful or unsuccessful ad display and on failure because of any other reason.


You can use these callbacks to know about the success or failure status and  take appropriate actions at your end.For example, in case of failure ( because of no ad response ), you may want to show appropriate messages to the end user.


TyrooSdkListener interface has following callback methods:

```onSuccess(String status, String placementId)```
> Based on the validation of placement id, dynamic placement, package name etc. this method will return true if SDK is successfully initialized. In case of failure it will return false.

```onRenderingAds(Boolean status)```
> This method is called when request for ads is under process.

```onRenderedAds(Boolean status, String placementId)```
> This method is called when request for ads is successfully completed and ads are available to be shown.

```onDisplayAds(Boolean status)```
> This method is called when ads are successfully displayed on user screen.

```onFailure(String errorMsg)```
> This method is called when a request to fetch ads fails. The status message indicating the reason for failure is available as parameters.


### Step 6: Display Ads

To display ads app developer needs to call `displayAds()` method of the `TyrooVidAiSdk` instance. Make sure deveoper has passed adView layout object as a parameter in `setAdViewLayout(adView)` method of the `TyrooVidAISdk` class. The method `displayAds()` should be called after the `onRenderedAds` event has been generated by the SDK with true status.


For example :

```java
@Override
public void onRenderedAds(Boolean status) {
    if (status){
       	tyrooVidAiSdk.displayAds();
    }
}
```

``` Note: It is highly recommended to call `tyrooVidAiSdk.displayAds()` method after `onRenderedAds()` method of the SDK listener with true status. `onRenderedAds()` method signifies that the video ad request has successfully received a response.```


Here is a simple implementation of the listener methods:

```java
@Override
public void onSuccess(String message, String placementId) {
    Log.d("MainActivity", "onSuccess: " + message);
}
@Override
public void onRenderingAds(Boolean status) {
    Log.d("MainActivity", "onRenderingAds: " + Boolean.toString(status));
}
@Override
public void onRenderedAds(Boolean status, String placementId) {
    Log.d("MainActivity", "onRenderedAds: " + Boolean.toString(status));
     //Always call the displayAds method after onRenderedAds success true

     if (status){
       tyrooVidAiSdk.displayAds();
   }
}
@Override
public void onDisplayAds(Boolean status) {
    Log.d("MainActivity", "onDisplayAds: " + Boolean.toString(status))   
}
@Override
public void onFailure(String errorMsg) {
    Log.e("MainActivity", "onFailure: " + errorMsg);
}
```



### Step 7: Destroy SDK instance when user exits screen

You need to destroy SDK instance to prevent memory leaks whenever the user exits the ad screen.

```java
@Override
protected void onDestroy() {
	adView.removeAllViews();
	tyrooVidAiSdk.flush();
	super.onDestroy();
}
```