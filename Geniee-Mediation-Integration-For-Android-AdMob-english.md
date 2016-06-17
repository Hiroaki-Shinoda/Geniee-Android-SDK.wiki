## Admob ad delivery via Geniee SDK

By using the AdMob Adapter For Geniee Mediation, you can deliver AdMob ads from Geniee SDK.  
AdMob Adapter For Geniee Mediation introduction of SDK required for the introduction is as follows.

1. Introduction of Geniee SDK for Android  
  [Install Geniee SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

2. Geniee SDK implementation of banner ads  
  [Geniee SDK implementation of banner ads](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Banner-Integration-For-Android)

3. Introduction of AdMob SDK  
  [Install AdMob SDK](https://developers.google.com/mobile-ads-sdk/docs/?hl=ja#play)

## Implementation to deliver Admob advertising via Geniee SDK

1. Create Geniee Ad Source

    You create Ad Source for the AdMob ad delivery at Geniee management screen.  
    Set information of Tag in Ad Source.  
    Input contents of Tag column  

    ```html
    <!--geniee_sdk_tagtype_mediation
    {
        "label":"GNAd-Mediation-Admob",
        "class":"jp.co.geniee.gnadsdk.mediation.GNAdMediationAdmobAdapter",
        "parameter":"YOUR_ADMOB_AD_UNIT_ID"
    }
    geniee_sdk_tagtype_mediation-->
    ```
    - label     : Advertising SDK identification label, can be arbitrarily set. Example: GNAd-Mediation-Admob  
    - class     : `jp.co.geniee.gnadsdk.mediation.GNAdMediationAdmobAdapter`  
    - parameter : It will be information of Admob SDK ad request, and ad unit ID of Admob.  

3. AdActivity declaration of Admob Ads SDK ads

    - Declare "com.google.android.gms.ads.AdActivity" with AndroidManifest.xml.  
    ```java
    <activity android:name="com.google.android.gms.ads.AdActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
    ```

## Specifying devices to receive the test ads (optional)

You can specify devices to receive test ads.  
So that the waste impressions does not occur, this property is used only development stage.  
To verify that the SDK has been incorporated into the appropriate,  
add devices to be tested, and then click test ads that are displayed.  

1. In logcat log, and then output identifier of devices in following manner.  
2. Set outputted DEVICE_IDENTIFIER to "AdmobTestDevice" Key value of GNAdView.requestExtra.  
    ```log
    builder.addTestDevice("5BBF86B841D6ED58B0730E884FA23022") to get test ads on this device.
    ```

    ```java
    Bundle requestExtra = new Bundle();
    requestExtra.putString("AdmobTestDevice", "5BBF86B841D6ED58B0730E884FA23022");
    adView.setRequestExtra(requestExtra);
    ```
