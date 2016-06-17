## Native Ads Integration For Android  
- In the native advertising, SDK is providing advertising content ( parts ), rather than to provide a compleated ad layout.  
- Therefore it is possible to delivery to advertisment in the original design, whatever you want to title, description text, icons etc.  
- Ads SDK processes Ad impressions , Ad clicks of tracking.  

## Preparation Integration
Preparation Integration for Native Ads, please look at [Install Android SDK] below.  
You must install Geniee SDK to project.  
[Install Android SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

## Class and Interface
Android native ad delivery, use the following class.  
- GNNativeAdRequest : Class to Request Native Ad with asynchronous
- GNNativeAd : Class to provide information of Native Ad
- GNNativeAdRequestListener Interface to receive loading event of Native Ad

## Initialize SDK  
Initialize SDK with the global App.

1. Initialize SDK with the global  
    (Ex：Initialization when Application is started.)
    ```java
    import android.app.Application;
    import jp.co.geniee.gnadsdk.common.GNAdSDK;

    public class MyApplication extends Application {
        GNAdSDK gnadsdk = null;
        @Override
        public void onCreate() {
            GNAdSDK gnadsdk = GNAdSDK.getInstatnce(getApplicationContext());
            gnadsdk.init();
        }
    }
    ```

## Getting Native Ads

0. Add SDK to your project. [Install Android SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

1. Import `GNNativeAd`  
    ```java
    import jp.co.geniee.sdk.ads.nativead.GNNativeAd;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequest;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    ```

2. Implement `GNNativeAdRequestListener` interface  
    ```java
    public class NativeAdSampleActivity extends ListActivity implements GNNativeAdRequestListener {
    }
    ```

3. Declare `GNNativeAdRequest` variable  
    ```java
    GNNativeAdRequest nativeAdRequest;
    ```

4. Initialize `GNNativeAdRequest` instance  
  - Initialize API  
    ```
    public GNNativeAdRequest(Context context, String zoneids)
    ```
  - Example for using Initialize API  
    ```
    nativeAdRequest = new GNNativeAdRequest(this, "YOUR_SSP_APP_ID");
    ```  
thisParameter sets Context of App.  
`YOUR_SSP_APP_ID` sets managementID of AdZones in Geniee.  

5. Set Implementation class of `GNNativeAdRequestListener` interface  

Native ad load event, you will be notified by the implementation class via the interface.  
Set the implementation variables of `GNNativeAdRequestListener` interface.  
    ```java
    nativeAdRequest.setAdListener(this);
    ```

6. Load NativeAds  
    ```java
    nativeAdRequest.loadAds(this);
    ```
thisParameter sets Context of App.

7. Implement `GNNativeAdRequestListener` interface  
Implement CallBack function of `GNNativeAdRequestListener` to receive the result of native ad loading event.  
    ```java
    public abstract void onNativeAdsLoaded(GNNativeAd[] nativeAds);
    public abstract void onNativeAdsFailedToLoad();
    public abstract boolean onShouldStartInternalBrowserWithClick(String landingURL);
    ```
Received native ads `GNNativeAd` is return by an array of `nativeAds` arguments.  
Distribution processing of multiple native advertising, done in `GNNativeAd` of` zoneID` information.  
The number of elements in the array `nativeAds` :  
    - one : Select one APP_ID when Initialize `GNNativeAdRequest`  
    - Multiple : Select Multiple APP_ID when Initialize `GNNativeAdRequest`  

- Example for implement ListActivity：
    ```java
    import jp.co.geniee.sdk.ads.nativead.GNNativeAd;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequest;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;

    public class NativeAdSampleActivity extends ListActivity implements GNNativeAdRequestListener {
    GNNativeAdRequest nativeAdRequest;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        nativeAdRequest = new GNNativeAdRequest(this, "YOUR_SSP_APP_ID");
        nativeAdRequest.setAdListener(this);
        //nativeAdRequest.setGeoLocationEnable(true);
        nativeAdRequest.loadAds(this);
    }

    @Override
    public void onNativeAdsLoaded(GNNativeAd[] nativeAds) {
        for(int i=0; i<nativeAds.length; i++) {
            queueAds.enqueue(nativeAds[i]);
        }
    }

    @Override
    public void onNativeAdsFailedToLoad() {
        Log.w("NativeAdSampleActivity","onNativeAdsFailedToLoad");
    }

    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        Log.i("NativeAdSampleActivity","onShouldStartInternalBrowserWithClick : " + landingURL);
        return false;
    }
    ```

## Get Ads in multiple AdZones at the same time  

- In order to get the multiple AdZones of advertising at the same time,  
  you need to initialize the instance by specifying APPID of multiple AdZones.
- It is possible to get maximze 10 Ads at the same time.  
- Separate multiple APP_ID by comma, Do not put SPACE between APP_ID.  

    ```java
    nativeAdRequest = new GNNativeAdRequest(this, "APPID1,APPID2,APPID3,...,APPID10");
    ```

## Rendering Native Ad

You need to render Native Ad based on information of received data.  
- Type of information data, refer definition of `GNNativeAd` class
- If the information data (String type) is not set, it will be `""`
- If the information data (int, double type) is not set, it will be `0`

    |  Information Name       |   Type   |   Content of Information   |
    |-----------------|-------|--------------------------|
    zoneID | String | ID for AdZone in Geniee
    advertiser | String | Name of client
    title | String | Title of feed advertisement
    description | String | description of advertisment
    cta | String | text for "call to action"
    icon_aspectRatio | double | Aspect ratio of icon image
    icon_url | String | URL of icon image
    icon_height | int | heigh of icon image
    icon_width | int | width of icon image
    screenshots_aspectRatio | double | aspect ratio of screenshot
    screenshots_url | String | URL of screenshot image
    screenshots_height | int | heigh of screenshot image
    screenshots_width | int | width of screenshot image
    app_appName | String | Name of App
    app_appid | String | App ID(iOS:number、Android:package)
    app_rating | double | Evaluation of App
    app_storeURL | String | URL of App store
    app_targetAge | String | Target age of App

- Example for Implementation of ListActivity：  
When Setting is information of native ad in dashboard below :
    - title
    - description
    - icon image URL
    ```java
    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        ViewHolder holder;

        Object cell = getItem(position);
        //SDK: Rendering NativeAd content
        if (cell instanceof GNNativeAd) {
            holder.textView.setText(((GNNativeAd)cell).title);
            holder.imageView.setTag(((GNNativeAd)cell).icon_url);
            new ImageGetTask(holder.imageView, ((GNNativeAd)cell).icon_url).execute();
            //SDK: Report impression
            ((GNNativeAd)cell).onTrackingImpression();
        } else {
            // Cell display processing other than GNNativeAd
        }
        return convertView;
    }
    ```

- Example for Implementation of ListActivity Image

    ![image](images/native-ads-sample.png)

## Native ad impressions report

- When the native ad has been rendered, and reports the ad impression.
- For impressions previously reported native advertising, it can not be reported again.
- In the new ad, you will need to re-acquire the native advertising.

    ```java
    nativeAd.onTrackingImpression();
    ```

## Native ad click tracking

- When Native ad is clicked, to start landing page of advertising in external browser.  

    ```java
    nativeAd.onTrackingClick();
    ```

- Example for Implementation of ListActivity：
    ```java
    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        ListView listView = (ListView)parent;
        Object cell = listView.getItemAtPosition(position);
        if (cell instanceof GNNativeAd) {
            //SDK: Report click
            ((GNNativeAd)cell).onTrackingClick();
        }
    }
    ```

## Landing page screen transition control when it is clicked

Landing page of Ads, to start an external browser by default,  
Implement CallBack function of `GNNativeAdRequestListener`,  
With URL of landing page it is possible to start in-app browser.  
In addition, by the return value of function, to control the start-up of an external browser.  
If it returns `true`, you will need to request AppSide `landingURL`.  
- false : Start the false external browser.  
- true  : Do not start the true external browser.  

    ```java
    public boolean onShouldStartInternalBrowserWithClick(String landingURL)
    ```

## Re-acquisition of native advertising

- To view the new ads, you will need to re-acquire Native advertising.

    ```java
    nativeAdRequest.loadAds(this);
    ```