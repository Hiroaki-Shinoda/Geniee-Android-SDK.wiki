## Debugログ出力

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようお願いします。

## Debugログ出力の設定

- ログ出力フラグを設定します。
    ```java
    adView.setLogPriority(GNAdLogger.INFO);
    ```

- ログ出力フラグの設定一覧

    |  ログ出力フラグ   |  出力レベル  |
    |---------------- |------------|
    GNAdLogger.INFO | 全てログを出力します
    GNAdLogger.WARN | WRANとERRORを出力します
    GNAdLogger.NONE | ログを出力しません
