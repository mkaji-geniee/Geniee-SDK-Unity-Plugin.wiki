# Plugin Installation Procedure
Geniee Fullscreen Interstitial to Unity DFP Advertisement SDK Describes the Unity Plugin installation procedure.

1. Import Google Mobile Ads Unity plugin into Unity project
1. Import GNSAdSDKDfpUnityPlugin-X.X.X to Unity project
1. Register events for Fullscreen Interstitial advertisement using Plugin API
1. Load Fullscreen Interstitial advertisement
1. Display of Fullscreen Interstitial advertisement
1. About pre-call advertisement
1. Test device ID setting method
1. About Android package name

## 1. Import the Google Mobile Ads Unity plugin into the Unity project
1. Download the Mobile Ads Unity plugin from [https://developers.google.com/admob/unity/start](https://developers.google.com/admob/unity/start).
1. Open the Unity project that incorporates the plugin.
1. Select Assets -> Import Package -> Custom Package from the menu bar.
1. Select the downloaded 'GoogleMobileAdsPlugin.unitypackage` file.
1. Make sure all files' checkboxes are checked and click `Import`.

## 2. Import GNSAdSDKDfpUnityPlugin-X.X.X to Unity project
1. Open the Unity project that incorporates the plugin.
1. Select Assets -> Import Package -> Custom Package from the menu bar.
1. Select the `GNSAdSDKDfpUnityPlugin-X.X.X.unity.package` file in the Dist folder.
1. Make sure that the check box of the following file is checked and click on `Import`.

    * PlayServicesResolver
        * Editor
            * GNDependencies.xml
    * Plugins
        * Android
            * AndroidManifest.xml
            * mainTemplate.gradle

## 3. Using the Plugin API, register events for Fullscreen Interstitial advertisement
The code below is necessary to create a Fullscreen Interstitial advertisement and register an event.
When registering an event, please complete the registration process before loading the Fullscreen Interstitial.

```
using GoogleMobileAds.Api;

...
private InterstitialAd interstitialAd;

interstitialAd = new InterstitialAd("AdUnitId");
interstitialAd.OnAdLoaded += HandleOnAdLoaded;
interstitialAd.OnAdFailedToLoad += HandleOnAdFailedToLoad;
interstitialAd.OnAdOpening += HandleOnAdOpened;
interstitialAd.OnAdClosed += HandleOnAdClosed;
interstitialAd.OnAdLeavingApplication += HandleOnAdLeftApplication;

public void HandleOnAdLoaded(object sender, EventArgs args)
{
    // HandleOnAdLoaded event received
}

public void HandleOnAdFailedToLoad(object sender, AdFailedToLoadEventArgs args)
{
    // HandleOnAdFailedToLoad event received
}

public void HandleOnAdOpened(object sender, EventArgs args)
{
    // HandleOnAdOpened event received
}

public void HandleOnAdClosed(object sender, EventArgs args)
{
    // HandleOnAdClosed event received
}

public void HandleOnAdLeftApplication(object sender, EventArgs args)
{
    // HandleOnAdLeftApplication event received
}


```

`AdFailedToLoadEventArgs` possesses the following properties.

```
public class AdFailedToLoadEventArgs : EventArgs
{
    // Message
    public string Message { get; set; }
}
```

## 4. Load Fullscreen Interstitial advertisement
Below is the code necessary for loading Fullscreen Interstitial ads.

```
using GNSAdSDK.Api;

...
private InterstitialAd interstitialAd;

void LoadInterstitialAd()
{
    string defaultUnitId = "";
#if UNITY_ANDROID
        defaultUnitId = "ここにUnitIdを入れてください";
#elif UNITY_IPHONE
        defaultUnitId = "ここにUnitIdを入れてください";
#endif
    interstitialAd = new InterstitialAd(defaultUnitId);
    AdRequest request = new AdRequest.Builder().Build();
    interstitialAd.LoadAd(request);
}

```

* Loading may take more than a few seconds, please load Fullscreen Interstitial ads early.
* If you want to show another Fullscreen Interstitial after the completion of playback of one Fullscreen Interstitial, you need to load again.

## 5. Display Fullscreen Interstitial advertisement
The code below is necessary for displaying Fullscreen Interstitial advertisement. After loading the Fullscreen Interstitial, you can call `ShowAd ()`.

```
using GNSAdSDK.Api;

...
private InterstitialAd interstitialAd;

void ShowInterstitialAd()
{
    // インタースティシャルが表示出来るか確認
    if (interstitialAd.IsLoaded())
    {
        interstitialAd.Show();
    }
}
```

## 6. About preload for advertisement

Points to note when you want to load the next ad before showing advertisement

Implement `interstitialAd.LoadAd(request);` in the ad close event (HandleOnAdClosed).

## 7. How to set test device ID
* You can enable test ads during development.
* If you click many advertisements without putting it in the test mode, there is a danger that the account will be invalid.
* Please be sure to delete this setting at the time of actual release.

1. To set up such a message first check the console or logcat output.

| OS | Output example |
|---|---|
| Android | request.testDevices = @[ "YOUR_TEST_DEVICE_ID" ]; |
| iOS | I/Ads: Use AdRequest.Builder.addTestDevice("YOUR_TEST_DEVICE_ID") |


2. Add the AddTestDevice method to the Request.

```
AdRequest request = new AdRequest.Builder()
                           .AddTestDevice("YOUR_TEST_DEVICE_ID")
                           .Build();
interstitialAd.LoadAd(request);
```

## 8. About Android package name
Please correct package name in `Assets/Plugins/Android/AndroidManifest.xml` as appropriate.

```
 package="jp.co.geniee.GNSUnitySampleDfpFullscreen Interstitial"
```
