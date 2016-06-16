## Implementation Android BannerAds

Banner ads are placed at bottom or top of application screen.  
Than size setting of AdsZone, it can be deployed as an icon-based advertising or in-line advertising.

## Ready to implement  
It is necessary to install Geniee SDK to project, for ready to implement.  
Please check this following "StartGuide".

[StartGuide](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

## Classes and Interfaces   
Use to deliver Android Banner ads following class.  
- GNAdView   get a banner ads asynchronous, class for display  
- GNAdEventListener   Banner ads cycle event processing interface

## Display and get banner ads

1. Import `GNAdView`  
    ```java
    import jp.co.geniee.gnadsdk.banner.GNAdView;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    import jp.co.geniee.gnadsdk.banner.GNAdSize;
    import jp.co.geniee.gnadsdk.banner.GNTouchType;
    ```

2. Declare `GRIdView` of variable  
    ```java
    GNAdView adView;
    ```

3. Initializes an instance of `GRIdView`  
    - Initialization API  
    ```java
    public GNAdView(Context context, GNAdSize adSize, GNTouchType touchType) throws IllegalArgumentException
    ```
    - Example for initialization API  
    ```java
    adView = new GNAdView(
            this,
            GNAdSize.W320H50,
            GNTouchType.TAP_AND_FLICK
    );
    adView.setAppId("YOUR_SSP_APP_ID");
    ```
context parameter sets the Context of App.  
adSize parameter sets size type of advertising.  
touchType parameter sets tab type of advertising.  
YOUR_SSP_APP_ID sets management ID ad-zone in Geniee.  

4. Add ads to screen  
    ```java
    final LinearLayout layout = (LinearLayout)findViewById(R.id.layout);
    layout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
    ```

5. At the time of display the activity screen, to load the ad, and then displayed.  
    ```java
    adView.startAdLoop();
    ```
When startAdLoop() called, and then GNAdView start to load ads.  
And it automatically starts the rotation display of advertising.

6. When Activity screen is hidden, it stop the rotation display of advertising.  
    ```java
    adView.stopAdLoop();
    ```

9. At the end of activity screen, it allows to use resources of `GNAdView`.  
    ```java
    adView.clearAdView();
    ```

- Example GNAdSampleBanner implementation：
    ```java
import jp.co.geniee.gnadsdk.common.GNAdLogger;
import jp.co.geniee.gnadsdk.banner.GNAdView;
import jp.co.geniee.gnadsdk.banner.GNAdSize;
import jp.co.geniee.gnadsdk.banner.GNTouchType;

public class GNAdSampleBanner extends ActionBarActivity {
    private GNAdView adView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_gnad_sample_banner);

        // Initializes a GNAdView
        adView = new GNAdView(
                this,
                GNAdSize.W320H50,
                GNTouchType.TAP_AND_FLICK
        );
        adView.setAppId("YOUR_SSP_APP_ID");
        //adView.setLogPriority(GNAdLogger.INFO);
        //adView.setGeoLocationEnable(true);
        // Add AdView to view layer
        final LinearLayout layout = (LinearLayout)findViewById(R.id.AdviewLayout);
        layout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
    }

    @Override
    protected void onResume() {
        super.onResume();
        if(adView != null){
            adView.startAdLoop();
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        if(adView != null){
            adView.stopAdLoop();
        }
    }

    @Override
    protected void onDestroy() {
        if (null != adView) {
            adView.clearAdView();
        }
        super.onDestroy();
    }
}
    ```

## Setting the size type of advertisement

You can be deployed as icon-based advertising or in-line advertising by the size type setting of ad inventory.  
- Banner-based advertising : GNAdSize.W320H50、GNAdSize.W300H250、GNAdSize.W320H100
- Icon-based advertising : GNAdSize.W57H57、GNAdSize.W76H76

    |  Definition GNAdSize   |   The meaning of definition   |
    |------------------------|--------------------------|
    GNAdSize.W320H50 | 320x50
    GNAdSize.W300H250 | 300x250
    GNAdSize.W320H100 | 320x100
    GNAdSize.W57H57 | 57x57
    GNAdSize.W76H76 | 76x76

## Banner Ads Rotation (Refresh)

From the management screen, you can set the display interval of banner rotation advertisement.  
If you set, it automatically sees the change in ads interval specified number of seconds (30 to 120).  
If you want to stop the refresh, it is possible with either the following methods.  
 - From management screen, and disable the "Enable banner rotation".  
 - Call the `stopAdLoop` function.

    ```java
    @Override
    protected void onPause() {
        super.onPause();
        if(adView != null){
            adView.stopAdLoop();
        }
    }
    ```

## `GNAdEventListener` Interface

- Implement interface function of `GNAdEventListener`,  
  It will receive the advertisement processing cycle events.

    ```java
public interface GNAdEventListener {

    /**
     * Call when GNAdView loaded ad data and first banner is shown.
     * @param adView
     */
    void onReceiveAd(GNAdView adView);

    /**
     * Call when GNAdView failed to load the ads.
     * @param adView
     */
    void onFaildToReceiveAd(GNAdView adView);

    /**
     * Call when built-in browser is starting.
     * @param adView
     */
    void onStartExternalBrowser(GNAdView adView);

    /**
     * Call when in-app browser is starting.
     * @param adView
     */
    void onStartInternalBrowser(GNAdView adView);

    /**
     * Called when in-app browser is terminating.
     * @param adView
     */
    void onTerminateInternalBrowser(GNAdView adView);

    /**
     * Call before built-in browser starting.
     * @param landingURL
     */
    boolean onShouldStartInternalBrowserWithClick(String landingURL);
}
    ```

### Control of landing page screen transition
  
・Landing page ad is started an external browser by default setting.  
・Implement Callback function of `GNAdEventListener`,  
  it is possible to start in App within browser by using URL of landing page.  
・In addition, it control the start-up of an external browser by return value of the function.  
・If it returns true, you need to request the application side landingURL.  
  - false Start-up an external browser  
  - true  Not start-up an external browser

    ```java
    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        return false;
    }
    ```

### Change and the centering of advertising display area

You can centering, and change the advertising display area in devices.  
- Example：Set Ad of 320x50 in center. (layout/activity_gnad_sample_banner.xml)

    ```java
    <LinearLayout
        android:id="@+id/AdviewLayout"
        android:layout_width="320dp"
        android:layout_height="50dp"
        android:layout_gravity="center_horizontal"
        android:orientation="vertical">
    </LinearLayout>
    ```


# Implementation to get multiple AdZones at the same time  
You implement in the following way, how to get more advertising at the same time.

- In the same time you get multiple AdZones, and initializes instance by specifying the APPID of multiple AdZones.  
- You can simultaneously get 10 AdZones.  
- Separate each APPID by a comma, please do not put a space between the APPID.  

    ```java
    multiAdViewRequest = new GNAdViewRequest(this, "APPID1,APPID2,APPID3,...,APPID10");
    ```
- The duplication of advertising acquired at the same time in multiple AdZones,  
please uncheck "whether to use banner rotation" of each AdZones in management screen.  

### Classes and interfaces  
To at the same time get ads to be delivered to Android multiple AdZones, use the following class.

- GNAdViewRequest   Class to get multiple AdsZones of ads in asynchronous  
- GNAdView   Advertising class that displays  
- GNAdViewRequestListener   Use interface to receive results of advertising load

### Get ads multiple AdsZones have

1. Import `GNAdViewRequest` and `GNAdView`  
    ```java
    import jp.co.geniee.gnadsdk.banner.GNAdView;
    import jp.co.geniee.gnadsdk.banner.GNAdViewRequest;
    import jp.co.geniee.gnadsdk.banner.GNAdViewRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    ```

2. Implement interface of `GNAdViewRequestListener`  
    ```java
    public class MultipleBannerSampleActivity extends ListActivity implements GNAdViewRequestListener {
    }
    ```

3. Declare a variable of `GNAdViewRequest`  
    ```java
    GNAdViewRequest multiAdViewRequest;
    ```

4. Initializes an instance of `GNAdViewRequest`  
    ```java
    multiAdViewRequest = new GNAdViewRequest(this, "APPID1,APPID2,APPID3,...,APPID10");
    ```
    thisParameter sets the Context of App.

5. Set `GNAdViewRequestListener` listener  
The results of multiple ads load event, you will be notified via listener.  
You set a instance variable `GNAdViewRequestListener` interface was implemented.  

    ```java
    multiAdViewRequest.setAdListener(this);
    ```

6. Load multiple ads  
    ```java
    multiAdViewRequest.loadAds(this);
    ```
    thisParameter sets Context of App.

7. Implement `GNAdViewRequestListener` interface  
Implement Callback function of `GNAdViewRequestListener`,  
and it receieve results Ads load event.  
    ```java
    public abstract void onGNAdViewsLoaded(GNAdView[] adViews);
    public abstract void onGNAdViewsFailedToLoad();
    public abstract boolean onShouldStartInternalBrowserWithClick(String landingURL);
    ```

Received advertisement `GNAdView` is passed in ` adViews` argument of array.  
The distribution processing of multiple ads use `getAppId ()` information of `GNAdView`.  
The number of elements in the array `adViews`:  
     - When one `GNAdViewRequest` initialization, if you specify one APP_ID  
     - When multiplex `GNAdViewRequest` initialization, if you specify multiple APP_ID  

- Example for implement ListActivity：
    ```java
import jp.co.geniee.gnadsdk.banner.GNAdView;
import jp.co.geniee.gnadsdk.banner.GNAdViewRequest;
import jp.co.geniee.gnadsdk.banner.GNAdViewRequestListener;
import jp.co.geniee.gnadsdk.common.GNAdLogger;

public class MultipleBannerSampleActivity extends ListActivity implements GNAdViewRequestListener {
    GNAdViewRequest multiAdViewRequest;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        multiAdViewRequest = new GNAdViewRequest(this, "YOUR_SSP_APP_IDS");
        multiAdViewRequest.setAdListener(this);
        //multiAdViewRequest.setGeoLocationEnable(true);
        //multiAdViewRequest.setLogPriority(GNAdLogger.INFO);
        multiAdViewRequest.loadAds(this);
    }

    @Override
    public void onGNAdViewsLoaded(GNAdView[] adViews) {
        for(int i=0; i<adViews.length; i++) {
            queueAds.enqueue(adViews[i]);
        }
    }

    @Override
    public void onGNAdViewsFailedToLoad() {

    }

    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        return false;
    }
}
    ```

### Rendering Ads  

Rendering of got multiple ads  
- Do rendering ads after you specify ad size.

    ```java
    adLayout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
    adView.showBannerWithSize(width, height);
    adView.startAdLoop();
    ```
- Width :Ad's width, advertising of width that you specified when frame registered in the management screen  
- Height advertising of height, height of the ad that you specified when frame registered in the management screen  

Done by specifying the advertising display area.  
- Example: centering in the area of 300x100 ads. (layout/ad_item.xml)

    ```java
    <LinearLayout
        android:id="@+id/ad_layout"
        android:layout_width="300dp"
        android:layout_height="100dp"
        android:layout_gravity="center_horizontal"
        android:orientation="vertical">
    </LinearLayout>
    ```

Rendering implementation  
- Example for ArrayAdapter implementation：
    ```java
    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        ViewHolder holder;
        int type = getItemViewType(position);
        if (convertView == null) {
            holder = new ViewHolder();
            switch (type) {
                case TYPE_AD:
                    convertView = inflater.inflate(R.layout.ad_item, null);
                    holder.adLayout = (LinearLayout)convertView.findViewById(R.id.ad_layout);
                    break;
                case TYPE_ITEM:
                    convertView = inflater.inflate(R.layout.list_item, null);
                    holder.textView = (TextView) convertView.findViewById(R.id.textView);
                    holder.imageView = (ImageView) convertView.findViewById(R.id.imageView);
                    break;
            }
            convertView.setTag(holder);
        } else {
            holder = (ViewHolder) convertView.getTag();
        }

        Object cell = getItem(position);
        // Rendering SDK GNAdView content
        if (cell instanceof GNAdView) {
            holder.adLayout.removeAllViews();
            GNAdView adView = (GNAdView)cell;
            if (adView.getParent() == null) {
                holder.adLayout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
                adView.showBannerWithSize(300, 100);
                adView.startAdLoop();
            }
        } else {
            // Display processing of the cell than GNAdView.
        }
        return convertView;
    }
    ```

### Ad impressions Report

Impression of generation timing  
- The advertising of rendering both, will be reported automatically impression is generated.  
- For impressions already been reported of advertising, it can not be reported again.  
- New advertising display, re-acquire the advertisement (or refresh) is required.  

### Ad click tracking

- When Ad is clicked, to start the landing page of advertising in an external browser.  
- Automatically counts number of times the ad click.  

### Control of the landing page screen transition

Landing page of ad will start by default in external browser.  
When you implement a callback function of `GNAdViewRequestListener`,  
it is possible to start in App within the browser using URL of landing page.  
Also by the return value of the function, to control the start-up of an external browser.  
Landing page of the ad, to start an external browser by default.  

Callback function implementation of `GNAdViewRequestListener`,  
With the URL of the landing page it is possible to start in-app browser.  
In addition, by the return value of the function, to control the start-up of an external browser.  
If it returns true, you need to request application side landingURL.  
- Start the false external browser.  
- Do not start the true external browser.  

    ```java
    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        return false;
    }
    ```

### To re-acquire multiple ads at the same time

- New ad to be displayed, you will need to re-acquire ad.

    ```java
    multiAdViewRequest.loadAds(this);
    ```
    thisParameter sets Context of App.

