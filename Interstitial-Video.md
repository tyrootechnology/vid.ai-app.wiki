### Step 1. Load Interstitial Ads

Publishers need to first load the Video Ads before displaying it. 

Publisher needs to decide where to load the ads based on the users actions/events. 

Example 1- If a publisher wish to display the video ads on home screen of the application. In such cases, a publisher should laod the video ads in application class or main activity or any event that occurs before the loading of home screen.

Example 2:- If a publisher wish to display ads once the user has finished editing a video or an image, in such cases publisher can do loading of ads when the user has just started the editing event.


### Step 2: Initialize Vid.AI SDK and Display Ads

To show Interstitial video ads you need to initialize Vid.AI SDK before display ads. You need to create an instance of `TyrooVidAiSdk` class and implement `TyrooVidAiSdk.TyrooAdListener` in Activity or Fragment. A developer can decide whether he wants to use an `Activity` or `Fragment`.


Here is the example how you can initialize the Vid.ai SDK.

```java
import com.tyroo.tva.sdk.TyrooVidAiSdk;
import com.tyroo.tva.interfaces.TyrooAdListener;


public class MainActivity extends AppCompatActivity implements TyrooAdListener {

     private TyrooVidAiSdk tyrooVidAiSdk;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        initTyrooVidAiSdk();
    }

    private void initTyrooVidAiSdk() {
        try {
            tyrooVidAiSdk = TyrooVidAiSdk.initialize(getApplicationContext(), "PLACEMENT_ID", "PACKAGE_NAME", this);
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

### Step 3: Destroy SDK instance when user exits screen

You need to destroy SDK instance to prevent memory leaks whenever the user exits the ad screen.

```java
@Override
protected void onDestroy() {
        super.onDestroy();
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
