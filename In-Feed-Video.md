## Prerequisite for rendering In-Feed video ads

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


#### Or programmatically

```Java
rootAd = (LinearLayout) findViewById(R.id.root_ad);
adView = new AdView(this);
adView.setLayoutParams(new LinearLayout.LayoutParams(
            ViewGroup.LayoutParams.MATCH_PARENT, Utils.convertDpToPixel(300, MainActivity.this)));
adView.setEnableFooter(true);
adView.setEnableHeader(true);
adView.setActionButtonEnabled(true);
adView.setHeaderTextColor(ContextCompat.getColor(this, R.color.tvaColorPrimary));
adView.setHeaderTextSize(Utils.convertDpToPixel(15, MainActivity.this));
adView.setFooterTextColor(ContextCompat.getColor(this, R.color.tvaColorPrimary));
adView.setFooterTextSize(Utils.convertDpToPixel(13, MainActivity.this));
adView.setVideoAutoPlay(true);
rootAd.addView(adView);
        
```

### Step 1. Add AdView to the layout 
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

### Step 2: Create an instance of AdView

Open your Java Activity/Fragment class file and create an instance of `AdView`


```Java
import com.tyroo.tva.sdk.AdView;
import com.tyroo.tva.interfaces.TyrooAdListener;
.....

public class MainActivity extends AppCompatActivity implements TyrooAdListener {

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

### Step 3. Load and Display Ads
Publishers need to first load the Video Ads before displaying it. 

Publisher needs to decide where to load the ads based on the users actions/events. 

Example 1- If a publisher wish to display the video ads on home screen of the application. In such cases, a publisher should laod the video ads in application class or main activity or any event that occurs before the loading of home screen.

Example 2:- If a publisher wish to display ads once the user has finished editing a video or an image, in such cases publisher can do loading of ads when the user has just started the editing event.


After creating `AdView` instance, you need to initialize Vid.AI SDK before displaying ads. You need to create an instance of `TyrooVidAiSdk` class and implement `TyrooVidAiSdk.TyrooAdListener` in Activity or Fragment. A developer can decide whether he wants to use an `Activity` or `Fragment`.


Here is an example of how you can initialize the Vid.ai SDK and load ads.

```java
import com.tyroo.tva.sdk.AdView;
import com.tyroo.tva.sdk.ErrorCode;
import com.tyroo.tva.interfaces.TyrooAdListener;
import com.tyroo.tva.sdk.TyrooVidAiSdk;


public class MainActivity extends AppCompatActivity implements TyrooAdListener {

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
            tyrooVidAiSdk = TyrooVidAiSdk.initialize(context, "PLACEMENT_ID", "PACKAGE_NAME", this);
            tyrooVidAiSdk.setAdViewLayout(adView); //AdView Layout parameter as object
            tyrooVidAiSdk.enableCaching(true); //set it true for preload videos file
            tyrooVidAiSdk.loadAds(); //
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onAdLoaded(String placementId) {
        Log.d(TAG, "onAdLoaded: " + placementId);
        if (tyrooVidAiSdk.isAdLoaded()) {
            tyrooVidAiSdk.showAds();
        }
    }

    @Override
    public void onAdDisplayed() {
        Log.d(TAG, "onAdDisplayed");
    }

    @Override
    public void onAdOpened() {
        Log.d(TAG, "onAdOpened");
    }

    @Override
    public void onAdClosed() {
        Log.d(TAG, "onAdClosed");
    }

    @Override
    public void onAdCompleted() {
        Log.d(TAG, "onAdCompleted");
    }

    @Override
    public void onAdClicked() {
        Log.d(TAG, "onAdClicked");
    }

    @Override
    public void onAdLeftApplication() {
        Log.d(TAG, "onAdLeftApplication");
    }

    @Override
    public void onFailure(int errorCode, String errorMsg) {
        Log.e(TAG, "onFailure: " + errorMsg);
        switch (errorCode){
            case ErrorCode.BAD_REQUEST:
                //It may be due to some invalid/Blank value in the api request.
                break;
            case ErrorCode.NETWORK_ERROR:
                //It may be due to slow/no internet connectivity.
                break;
            case ErrorCode.NO_INVENTORY:
                //There is no fill.
                break;
            case ErrorCode.UNKNOWN:
                //In case of any unexpected error or exception.
                break;
            default:

        }
    }
}
 ```  

```Note: It is highly recommended to always call the showAds() method of the sdk after onAdLoaded() callback is invoked. Call showAds() only if isAdLoaded() returns true.```

### Step 4: Destroy SDK instance when user exits screen

You need to destroy SDK instance to prevent memory leaks whenever the user exits the ad screen.

```java
@Override
protected void onDestroy() {
        super.onDestroy();
	adView.removeAllViews();
	tyrooVidAiSdk.flush();
}
```

### TyrooVidAiSdk.TyrooAdListener Method Summary

TyrooAdListener interface has following callback methods:

```onAdLoaded(String placementId)```
> Called when integration success and ads received.

```onAdDisplayed()```
> This method is called when ads are successfully displayed on user screen.

```onAdOpened()```
> This method is Called when an ad opens and start playing on user screen.

```onAdClosed()```
> This method is called when ad disappear from user screen.

```onAdCompleted()```
> This method is called when ad played and successfully completed.

```onAdClicked()```
> Called when a click is recorded for an ad..

```onAdLeftApplication()```
> Called when an ad leaves the application (e.g., to go to the browser).

```onFailure(int errorCode, String errorMsg)```
> This method is called when a request to fetch ads fails. The status message indicating the reason for failure is available as parameters.
