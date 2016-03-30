# アプリ内のWebViewに広告を表示させる

WebViewを用いてアプリケーションを構築する場合に、SDKを用いずに広告を表示する方法を説明します。

## 広告IDとLATの取得処理を実装する

以下のような広告IDを取得するクラスを用意します。
値を取得するメソッドにはJavaScriptから呼び出せるようにJavascriptInterfaceアノテーションを付与します。

```
import android.content.Context;
import android.webkit.JavascriptInterface;

import com.google.android.gms.ads.identifier.AdvertisingIdClient;
import com.google.android.gms.common.GooglePlayServicesNotAvailableException;
import com.google.android.gms.common.GooglePlayServicesRepairableException;
import java.io.IOException;

class AdvertisingIdService {

    private Context context;

    public AdvertisingIdService(Context context) {
        this.context = context;
    }

    @JavascriptInterface
    public int getLat() {
        AdvertisingIdClient.Info info = getInfo();
        return info != null && info.isLimitAdTrackingEnabled() ? 1 :0;
    }

    @JavascriptInterface
    public String getAdvertisingId() {
        AdvertisingIdClient.Info info = getInfo();
        return info != null ? info.getId() : "";
    }

    private AdvertisingIdClient.Info getInfo(){
        try {
            return AdvertisingIdClient.getAdvertisingIdInfo(context);
        } catch (IOException |
                GooglePlayServicesNotAvailableException |
                GooglePlayServicesRepairableException e) {
            return null;
        }
    }
}

```

また依存関係には、最新バージョンの**com.google.android.gms:play-servicesを追加**してください。
AdvertisingIdClientを使用する際に必要になります。

## 広告をHTMLに


## 広告と同様にRTBが