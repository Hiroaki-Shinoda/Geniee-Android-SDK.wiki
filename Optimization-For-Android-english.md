## Optimization of Ad Delivery

To be able to maximize revenue from Adzones and to achieve optimal Ad delivery by using location information, etc.

## Use "GeoLocation" Location Information(OPTION)

Version 1.4.0 or later is available.

1. Set Parameter "geoLocationEnable" to "true"  
    ```java
    adView.setGeoLocationEnable(true);
    ```

2. Set "Location information acquisition permission privileges" to Manifest file AndroidManifest.xml  
    - android.permission.ACCESS_COARSE_LOCATION
    - android.permission.ACCESS_FINE_LOCATION
    ```java
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    ```
