## Debug logs Output

Analysis of SDK introduction trouble by outputting debug logs,  
you can specify cause.  
But, please do not output logs when you release application.

## Setting Debug logs output

- Set logs output flag  
    ```java
    adView.setLogPriority(GNAdLogger.INFO);
    ```

- Set list of log output flag

    |  logs output flag   |  Output level  |
    |---------------- |------------|
    GNAdLogger.INFO | Output All logs
    GNAdLogger.WARN | Output "WRAN" and "ERROR"
    GNAdLogger.NONE | Not Output logs
