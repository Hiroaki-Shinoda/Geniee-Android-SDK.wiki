# Implementation of Interstitial Ads

Interstitial ads, full-screen advertising, such as rich HTML5, start-up of the application, the video of the pre-roll, such as the level reading of the game, will be displayed at the time of screen switching apps.

## Ready for Implementation
Implementation preparation of interstitial ads, from the following Start Guide, you will need to install the Geniee SDK to the project.
[Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## Class and protocol
iOS interstitial ad delivery use the following class.

- GNInterstitial   Asynchronous acquisition interstitial Ads, Class for Display
- GNInterstitialDelegate   Interstitial cycle event processing protocol

## Initialize Interstitial Ads

0. Add `GNAdSDK.framework` to project. [Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

1. Import `GNInterstitial.h`.
    ```objc
    #import <GNAdSDK/GNInterstitial.h>
    ```

2. Apply `GNInterstitialDelegate` protocol.
    ```objc
    @interface MyViewController : UIViewController<GNInterstitialDelegate>
    {
    }
    ```

3. Declare a variable of `GNInterstitial`.
    ```objc
    GNInterstitial *_interstitial;
    ```

4. Initializes an instance of `GNInterstitial`.
    ```objc
    _interstitial = [[GNInterstitial alloc] initWithID:@"YOUR_SSP_APP_ID"];
    ```
YOUR_SSP_APP_ID sets management ID of AdsZone in Geniee.

5. Set delegate of `GNInterstitial`.
Interstitial ads processing cycle event, it will be notified via the delegate. 
You sets instance variables employing `GNInterstitialDelegate` protocol.
    ```objc
    _interstitial.delegate = self;
    ```

6. Set rootViewController of `GNInterstitial`.
    ```objc
    _interstitial.rootViewController = self;
    ```

7. When you release instance of `GNInterstitial`, and set delegate to `nil`.
    ```objc
    - (void)dealloc
    {
        _interstitial.delegate = nil;
    }
    ```

- Example Implementation of MyViewController：
    ```objc
    // MyViewController.h

    #import <GNAdSDK/GNInterstitial.h>

    @interface MyViewController : UIViewController<GNInterstitialDelegate>
    {
       GNInterstitial *_interstitial;
    }
    @end
    ```

    ```objc
    //  MyViewController.m

    @implementation MyViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _interstitial = [[GNInterstitial alloc] initWithID:@"YOUR_SSP_APP_ID"];
        _interstitial.delegate = self;
        _interstitial.rootViewController = self;
    }

    - (void)dealloc
    {
        _interstitial.delegate = nil;
    }
    @end
    ```

## Size of the interstitial ads

It enable to use AdSize of 300x250.


## Interstitial ads load

Load interstitial ad display tags from Ad server.
`GNInterstitial` is preloaded before display, it is recommended that you use at the appropriate time to prepare for the ad has been completed.
- If it success to load, it will be notified by `onReceiveSetting` callback function of delegate.
- If it fail to load, it will be notified by `onFailedToReceiveSetting` callback function of delegate.

    ```objc
    [_interstitial load];
    ```

## Display of interstitial ads

When you are ready to display interstitial ads, you must check whether the ready before displaying.
- In the following example, explain how to display interstitial at the time of the screen transition.

    ```objc
    - (void)showEventFunc
    {
        if (_interstitial.isReady) {
            [_interstitial show:self];
        }
    }
    ```

    - Parameter `self`：Variable of the current screen ViewController

## Background transparency of interstitial ads
- From the management screen, and set the background transparency of the advertisement.
- If you do not become transparent even to set the background transparency, add following code before ad display.
    ```objc
    UIViewController *rootViewController = [UIApplication sharedApplication].delegate.window.rootViewController;
    rootViewController.modalPresentationStyle = UIModalPresentationCurrentContext;
    
    [_interstitial show:self];
    ```

## Update of interstitial ads

Display of new interstitial ad, you will need to display after re-loading ad.

## GNInterstitialDelegate Protocol

- Call back function implementation of `GNInterstitialDelegate`, it will receive advertisement processing cycle events.

    ```objc
    @protocol GNInterstitialDelegate <NSObject>

    @required

    /// It will be sent when reading of advertising data has been completed.
    - (void)onReceiveSetting;

    @optional

    /// It will be sent to when failed to read ad in the cause such as a network error.
    - (void)onFailedToReceiveSetting;

    /// It will be sent immediately after interstitial ad screen is closed.
    - (void)onClose;

    /// From management screen, buttons that were installed in the advertising screen will be tapped.
    /// It will be sent immediately after the interstitial ad screen is closed.
    /// Number of buttons have been tapped, you will be notified by `nButtonIndex` parameters.
    - (void)onButtonClick:(NSUInteger)nButtonIndex;

    @end
    ```

## About using iOS SDK from Swift

You can take advantage of iOS SDK (Objective-C) class from the Swift, is available by writing the import statement of header files in a file called Objective-C bridging header.
- Add `<ProjectName>-Bridging-Header.h` file to project.
- Write Import-Sentence in `<ProjectName>-Bridging-Header.h` file.

    ```objc
    #import <GNAdSDK/GNInterstitial.h>
    ````
- Set file name in the "Build Settings" in project.
In settings, select a target in the project root, and set `<ProjectName>-Bridging-Header.h` to 
「Build Settings」->「Swift Compiler - Code Generattion」->「Objective-C bridging header」.
![image](images/swift-bridging.png)