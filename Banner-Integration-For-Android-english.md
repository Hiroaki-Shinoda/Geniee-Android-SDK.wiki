## Android Implementation of banner ads

Banner ads are placed at the bottom or the top of the application screen.  
It can be deployed as an in-line advertising or icon-based advertising by size setting of AdZone.

## Implementation preparation  
Implementation preparation of banner ads,  
you need to install the GenieeSDK to project, following StartGuide.  
[Start Guide] (https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

## Classes and interfaces
To delivery Android banner ads, you have to use the following class.  
- GNAdView:          Get a banner ad in asynchronous, the class for display  
- GNAdEventListener: Banner advertising cycle event processing interface

## Acquisition and display of banner ads

1. Import `GNAdView`
    ```java
    import jp.co.geniee.gnadsdk.banner.GNAdView;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    import jp.co.geniee.gnadsdk.banner.GNAdSize;
    import jp.co.geniee.gnadsdk.banner.GNTouchType;
    ```

2. Declare the variable of `GNAdView`
    ```java
    GNAdView adView;
    ```

3. Initializes the instance of `GNAdView`  
    - API Initialized
    ```java
    public GNAdView(Context context, GNAdSize adSize, GNTouchType touchType) throws IllegalArgumentException
    ```
    - Example for API Initialized
    ```java
    adView = new GNAdView(
            this,
            GNAdSize.W320H50,
            GNTouchType.TAP_AND_FLICK
    );
    adView.setAppId("YOUR_SSP_APP_ID");
    ```
contextParameter sets the Context of App.  
adSizeParameter sets the size type of advertising.  
touchTypeParameter sets the tab type of advertising.  
YOUR_SSP_APP_ID sets management ID of AdsZones in Geniee.  

4. Add Ads to Screen
    ```java
    final LinearLayout layout = (LinearLayout)findViewById(R.id.layout);
    layout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
    ```

5. When it is displayed the activity screen, load ads, and display ads.
    ```java
    adView.startAdLoop();
    ```
Calling "startAdLoop ()", GNAdView starts to load ads,  
to start automatically rotation display of ads.

6. When the activity screen was hidden, to stop the rotation of display ads.
    ```java
    adView.stopAdLoop();
    ```

9. At the end of activity screen, and then free the resources of `GNAdView`.
    ```java
    adView.clearAdView();
    ```

- Example implementation of GNAdSampleBanner：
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

It can be deployed as icon-based advertising or in-line advertising by the size type setting of AdZone.  
- Banner-based advertising : GNAdSize.W320H50、GNAdSize.W300H250、GNAdSize.W320H100  
- Icon-based advertising   : GNAdSize.W57H57、GNAdSize.W76H76

    |  The definition of GNAdSize  |  The meaning of definition  |
    |------------------------|--------------------------|
    GNAdSize.W320H50 | 320x50
    GNAdSize.W300H250 | 300x250
    GNAdSize.W320H100 | 320x100
    GNAdSize.W57H57 | 57x57
    GNAdSize.W76H76 | 76x76

## Banner rotation (Refresh)

From the management screen, you can set the banner rotation (refresh).  
If you set, automatically refreshed with ads interval specified number of seconds (30 to 120).  
If you want to stop the refresh, it is possible with either the following methods.  
- From the management screen, and disable "Enable banner rotation".  
- Call `stopAdLoop` function.  

    ```java
    @Override
    protected void onPause() {
        super.onPause();
        if(adView != null){
            adView.stopAdLoop();
        }
    }
    ```

## `GNAdEventListener` interface

- Implement Interface function of `GNAdEventListener`, you will receive the advertisement processing cycle events.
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

### Control of screen transition of the landing page

Landing page of the ad, to start an external browser by default.  
CallBack function implementation of `GNAdEventListener`,  
it is possible to start in-app browser with URL of the landing page.  
In addition, by the return value of function, and control that you do not launch an external browser.  
If it returns true, you need to request the application side landingURL.  
- YES → Start external browser.  
- NO  → Don't start external browser.

    ```java
    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        return false;
    }
    ```

### Change of advertising display area and centering

You can do centering change the advertising display area in devices.  
- Example：Centering 320x50 ad. (layout/activity_gnad_sample_banner.xml)

    ```java
    <LinearLayout
        android:id="@+id/AdviewLayout"
        android:layout_width="320dp"
        android:layout_height="50dp"
        android:layout_gravity="center_horizontal"
        android:orientation="vertical">
    </LinearLayout>
    ```


# Implementation to simultaneously acquire multiple AdZones advertising  
Simultaneous acquisition of multiple ads, and implemented in the following mounting method.

- In order to obtain multiple AdZones of advertising at the same time, to initialize the instance by specifying the APPID of multiple AdZones.  
- You can simultaneously acquire up to 10 AdZones of ads.  
- Separate each APPID by a comma, please do not put a space between the APPID.  

    ```java
    multiAdViewRequest = new GNAdViewRequest(this, "APPID1,APPID2,APPID3,...,APPID10");
    ```
- 複数枠同時取得の広告重複除外には、管理画面で各枠の「バナーローテーションを使用するか」のチェックを外してください。

### クラスとインターフェース
Android 複数枠の広告同時取得には、下記クラスを使用します。
- GNAdViewRequest 非同期で複数枠の広告を取得用クラス
- GNAdView 表示する広告クラス
- GNAdViewRequestListener 広告のロード結果を受け取る用インターフェース

### 複数枠の広告の取得

1. `GNAdViewRequest`と`GNAdView`をインポートします。
    ```java
    import jp.co.geniee.gnadsdk.banner.GNAdView;
    import jp.co.geniee.gnadsdk.banner.GNAdViewRequest;
    import jp.co.geniee.gnadsdk.banner.GNAdViewRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    ```

2. `GNAdViewRequestListener`インターフェースを実装します。
    ```java
    public class MultipleBannerSampleActivity extends ListActivity implements GNAdViewRequestListener {
    }
    ```

3. `GNAdViewRequest`の変数を宣言します。
    ```java
    GNAdViewRequest multiAdViewRequest;
    ```

4. `GNAdViewRequest` のインスタンスを初期化します。
    ```java
    multiAdViewRequest = new GNAdViewRequest(this, "APPID1,APPID2,APPID3,...,APPID10");
    ```
    thisパラメータは、アプリのContextを設定します。

5. `GNAdViewRequestListener`のlistenerを設定します。  
複数広告ロードイベントの結果は、listener経由で通知されます。  
`GNAdViewRequestListener`インターフェースを実装したインスタンス変数を設定します。
    ```java
    multiAdViewRequest.setAdListener(this);
    ```

6. 複数広告をロードします。
    ```java
    multiAdViewRequest.loadAds(this);
    ```
    thisパラメータは、アプリのContextを設定します。

7. `GNAdViewRequestListener`インターフェースの実装  
`GNAdViewRequestListener`のコールバック関数実装し、  
広告のロードイベントの結果を受け取ります。
    ```java
    public abstract void onGNAdViewsLoaded(GNAdView[] adViews);
    public abstract void onGNAdViewsFailedToLoad();
    public abstract boolean onShouldStartInternalBrowserWithClick(String landingURL);
    ```
受信した広告`GNAdView`は、配列の`adViews`引数で渡されます。  
複数広告の振り分け処理には、`GNAdView`の`getAppId()`情報で行います。  
配列`adViews`の要素数：  
    - 1個　`GNAdViewRequest` 初期化時、APP_IDを１つ指定した場合
    - 複数個　`GNAdViewRequest` 初期化時、APP_IDを複数指定した場合

- ListActivity の実装例：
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

### 広告のレンダリング

取得した複数広告のレンダリング
- 広告のレンダリングは、広告サイズを指定して行います。

    ```java
    adLayout.addView(adView, LayoutParams.MATCH_PARENT,LayoutParams.MATCH_PARENT);
    adView.showBannerWithSize(width, height);
    adView.startAdLoop();
    ```
- width 広告の幅、管理画面で枠登録際に指定した広告の幅
- height 広告の高さ、管理画面で枠登録際に指定した広告の高さ

広告表示領域を指定して行います。
- 例：広告を300x100の領域でセンタリングします。(layout/ad_item.xml)

    ```java
    <LinearLayout
        android:id="@+id/ad_layout"
        android:layout_width="300dp"
        android:layout_height="100dp"
        android:layout_gravity="center_horizontal"
        android:orientation="vertical">
    </LinearLayout>
    ```

レンダリング実装例
- ArrayAdapter の実装例：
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
            // GNAdView 以外セルの表示処理
        }
        return convertView;
    }
    ```

### 広告のインプレッション報告

インプレッションの発生タイミング
- 広告のレンダリング共に、自動的にインプレッションが発生して報告されます。
- インプレッション報告済みの広告に対して、再度報告ができません。
- 新しい広告表示には、広告を再取得（或いは、リフレッシュ）必要です。

### 広告のクリックトラッキング

- 広告がクリックされた時、広告のランディングページを外部ブラウザで起動します。
- 広告クリックされた回数を自動的にカウントされます。

### ランディングページの画面遷移の制御

広告のランディングページは、デフォルトで外部ブラウザで起動します。  
`GNAdViewRequestListener`のコールバック関数実装し、  
ランディングページのURLを使ってアプリ内ブラウザで起動することが可能です。  
また、関数の戻り値によって、外部ブラウザの起動を制御します。  
true を返した場合、アプリ側landingURL をリクエストする必要があります。  
- false 外部ブラウザを起動します。
- true 外部ブラウザを起動しません。

    ```java
    @Override
    public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
        return false;
    }
    ```

### 複数広告の同時再取得

- 新しい広告表示には、広告を再取得必要です。

    ```java
    multiAdViewRequest.loadAds(this);
    ```
    thisパラメータは、アプリのContextを設定します。

