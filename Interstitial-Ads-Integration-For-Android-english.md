# Implementation of Interstitial Ads

Interstitial ads, full-screen advertising, such as rich HTML5, start-up of the application, the video of the pre-roll,   such as the level reading of the game, will be displayed at the time of screen switching apps.

## Ready for Implementation
Implementation preparation of interstitial ads, from the following Start Guide,  
you will need to install the Geniee SDK to the project.  
[Start Guide](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

## Class and Interface  
Android interstitial ad delivery use the following class.  
- GNInterstitial   Asynchronous acquisition interstitial Ads, Class for Display  
- GNInterstitialListener   Ad load event processing interface  
- GNInterstitialDialogListener   Ad click event processing interface  

## Initialize Interstitial Ads

1. Import `GNInterstitial`
    ```java
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial;
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial.GNInterstitialListener;
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial.GNInterstitialDialogListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    ```

2. Implement `GNInterstitialListener` and `GNInterstitialDialogListener` interface
    ```java
    public class GenieeSampleBanner extends Activity implements GNInterstitialListener, GNInterstitialDialogListener
    {
    }
    ```

3. Declare the variable of `GNInterstitial`
    ```java
    GNInterstitial interstitial = null;
    ```

4. Initializes the instance of `GNInterstitial`
  - API initialized
    ```java
    public GNInterstitial(Context context, int appid)
    ```
  - Example for using of API initialized
    ```java
    interstitial = new GNInterstitial(this, YOUR_SSP_APP_ID);
    ```
thisParameter sets Context of App.  
YOUR_SSP_APP_ID sets management ID of AdsZone in Geniee.

5. Set the implementation class of `GNInterstitialListener` interface  
Interstitial ads load event, you will be notified via the interface implementation class.  
Set `GNInterstitialListener` interface implementation variables.  
    ```java
    interstitial.setListener(this);
    ```

6. Set the implementation class of `GNInterstitialDialogListener` interface  
Interstitial ads load event, you will be notified via the interface implementation class.  
Set `GNInterstitialDialogListener` interface implementation variables. 
    ```java
    interstitial.setDialoglistener(this);
    ```

7. Set default HTML screen. (Optional)  
If you can not connect to the Internet, to display default HTML screen that you set.
    ```java
    String strHtml = "<html>...Your_Default_Html_Content...</html>";
    interstitial.setDefaultHtml(strHtml);
    ```

- Example Implementation of GNAdSampleInterstitial：
    ```java
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial;
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial.GNInterstitialListener;
    import jp.co.geniee.gnadsdk.interstitial.GNInterstitial.GNInterstitialDialogListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;

public class GNAdSampleInterstitial extends ActionBarActivity implements GNInterstitialListener, GNInterstitialDialogListener
{
    private GNInterstitial interstitial = null;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_gnad_sample_interstitial);

        // Initializes a GNInterstitial
        interstitial = new GNInterstitial(this, YOUR_SSP_APP_ID);
        interstitial.setListener(this);
        interstitial.setDialoglistener(this);
        //interstitial.setGeoLocationEnable(true);
        //interstitial.setLogPriority(GNAdLogger.INFO);
    }
}
    ```

## Size of Interstitial Ads

It enable to use AdSize of 300x250.


## Interstitial ads load

Load interstitial ad display tags from Ad server.  
`GNInterstitial` is preloaded before display,  
it is recommended that you use at the appropriate time to prepare for the ad has been completed.  
- If it success to load, it will be notified by GNInterstitialListener`onReceiveSetting()` CallBack function of delegate.  
- If it fail to load, it will be notified by GNInterstitialListener`onFailedToReceiveSetting()` CallBack function of delegate.  

    - API loaded
    ```java
    public void load(Activity activity)
    ```
    - Example for API loaded
    ```java
    interstitial.load(this);
    ```

    - Parameter`this`：Current screen of Activity variable

## Display Interstitial Ads

When you are ready to display interstitial ads, you must check whether the ready before displaying.  
- In the following example, to display the interstitial at the time of screen transition.  
    - API display  
    ```java
    public boolean isReady()
    public boolean show(Activity activity)
    ```
    - Example for using API display  
    ```java
    if(interstitial.isReady()) {
        interstitial.show(this);
    }
    ```

    - Parameter`this`：Current screen of Activity variable

## Update of interstitial ads

新しいインタースティシャル広告の表示には、広告を再度ロードしてから表示する必要があります。

## GNInterstitialListener インターフェース

- `GNInterstitialListener`のコールバック関数実装し、広告ロードイベントを受け取ります。

    ```java
    public static abstract interface GNInterstitialListener
    {
        // 広告データの読み込みが完了した時に送られます。
        public abstract void onReceiveSetting();
        
        // ネットワークエラー等の原因で広告の読み込みに失敗した時に送られます。
        public abstract void onFailedToReceiveSetting();
    }
    ```

## GNInterstitialDialogListener インターフェース

- `GNInterstitialDialogListener`のコールバック関数実装し、広告クリックイベントを受け取ります。

    ```java
    public static abstract interface GNInterstitialDialogListener
    {
        // インタースティシャル広告画面が閉じられる直後に送られます。
        public abstract void onClose();
        
        // 管理画面より、広告画面に設置したボタンがタップされ、
        // インタースティシャル広告画面が閉じられる直後に送られます。
        // タップされたボタンの番号は、`nButtonIndex`パラメータで通知されます。
        public abstract void onButtonClick(int nButtonIndex);
    }
    ```