## 広告配信の最適化

広告枠の収益を最大化できるように、位置情報等を用いて最適な広告配信を実現します。

## 位置情報 GeoLocation の利用（オプション）

バージョン1.4.0以降のSDKで利用可能です。

1. パラメータ「geoLocationEnable」を「true」に設定します。
    ```java
    adView.setGeoLocationEnable(true);
    ```

2. マニフェストファイル AndroidManifest.xml に位置情報取得パーミッション権限を設定します。
    - android.permission.ACCESS_COARSE_LOCATION
    - android.permission.ACCESS_FINE_LOCATION
    ```java
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    ```
