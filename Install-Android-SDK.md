# スタートガイド

このガイドでは、アプリにGeniee 広告 SDK をインストール手順を説明します。

インストール手順:

1. Geniee SDK のダウンロード
2. jarライブラリの配置
3. マニフェストファイルの記述

## Geniee SDK のダウンロード

以下の URL から Geniee iOS SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

## jarライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにファイルを追加します。
  - プロジェクトの libs フォルダに jar ライブラリを追加します。
    - `GNAdSDK-<version_number>.jar`
    - `google-play-services.jar`
  - プロジェクトの values フォルダに `version.xml` を追加します。
  - 追加したjar ライブラリが「Build Path」に入っているかを確認します。
![image](images/add-sdk.png)
![image](images/build-path.png)

## マニフェストファイル（AndroidManifest.xml）の記述

3. 必要なフレームワークを追加します。  
必要なフレームワークが、アプリケーションプロジェクトに追加されていることを確認します。フレームワークを追加するには、プロジェクト設定を開き、［Build Phases］を選択し、［Link Binary With Libraries］を展開して、次のフレームワークを追加します。
    - `UIkit.framework`
    - `AdSupport.framework`
    - `CoreGraphics.framework`
    - `CoreLocation.framework`
    - `CoreTelephony.framework`
    - `libxml2.dylib`
    - `SystemConfiguration.framework`
    - `AVFoundation.framework`
    - `AudioToolbox.framework`
    - `CoreFoundation.framework`
    - `CoreMedia.framework`
    - `QuartzCore.framework`
    - `MessageUI.framework`
    - `Foundation.framework`

4. ネット接続確認ライブラリReachabilityを追加します。
    1. Reachabilityが既にプロジェクト、他ライブラリに含まれている場合、追加必要ない。追加するとコンパイル競合が発生します。
    2. Reachability未利用した場合は、libs下のReachabilityの「`Reachability.h`」と「`Reachability.m`」をプロジェクトに追加します。

5. XML解析ライブラリKissXMLをプロジェクトに追加します。
    1. KissXMLが既にプロジェクト、他ライブラリに含まれている場合、追加必要ない。追加するとコンパイル競合が発生します。
    2. libs下のKissXMLの.hと.mファイルをプロジェクトにインポートします。
    3. libxml2.dylibフレームワークをプロジェクトに追加します。
    4. プロジェクトの「Build Settings」の「Other Linker Flags」に「-lxml2」を追加します。
    5. プロジェクトの「Build Settings」の「Header Search Paths」に「${SDKROOT}/usr/include/libxml2」を追加します。

6. SDKはARC（Automatic Reference Countint）を使用しています。
    1. ARCを使用しないプロジェクトにSDKを追加する場合は、ARCを有効にするためのオプションを適切に設定します。
    2. 設定には、プロジェクトルートでターゲットを選択し、「Build Settings」→「Linking」→「Other Linker Flags」に"-fobjc-arc"を追加します。
