# Plugin Installation Procedure
Geniee Video Rewards to Unity DFP Advertisement SDK Describes the Unity Plugin installation procedure.

1. Import Google Mobile Ads Unity plugin into Unity project
1. Import GNSAdSDKDfpUnityPlugin-X.X.X to Unity project
1. Implementation of banner using GoogleMobileAdsSDK for Unity
1. Test device ID setting method
1. About Android package name

## 1. Import the Google Mobile Ads Unity plugin into the Unity project
1. Download the Mobile Ads Unity plugin from [https://developers.google.com/admob/unity/start] (http://developers.google.com/admob/unity/start).
1. Open the Unity project that incorporates the plugin.
1. Select Assets -> Import Package -> Custom Package from the menu bar.
1. Select the downloaded 'GoogleMobileAdsPlugin.unitypackage` file.
1. Make sure all files' checkboxes are checked and click `Import`.

## 2. Import GNSAdSDKDfpUnityPlugin-X.X.X to Unity project
1. Open the Unity project that incorporates the plugin.
1. Select Assets -> Import Package -> Custom Package from the menu bar.
1. Select the `GNSAdSDKDfpUnityPlugin-X.X.X.unity.package` file in the Dist folder on the reward_dfp side.
1. Make sure that the check box of the following file is checked and click on `Import`.


    * PlayServicesResolver
        * Editor
            * GNDependencies.xml
    * Plugins
        * Android
            * AndroidManifest.xml
            * mainTemplate.gradle

## 3. Implementing a banner using GoogleMobileAdsSDK for Unity
If you have the correct entry in `GNDependencies.xml`, you can display GenieeSDK banner just by implementing it using GoogleMobileAds SDK for Unity.
For the installation procedure of banner using GoogleMobileAds SDK for Unity please refer to the following site.
[https://developers.google.com/admob/unity/banner](https://developers.google.com/admob/unity/banner)

## 4. How to set test device ID
* You can enable test ads during development.
* If you click many advertisements without putting it in the test mode, there is a danger that the account will be invalid.
* Please be sure to delete this setting at the time of actual release.

1. To set up such a message first check the console or logcat output.


	| OS | 出力例 |
	|---|---|
	| Android | request.testDevices = @[ "YOUR_TEST_DEVICE_ID" ]; |
	| iOS | I/Ads: Use AdRequest.Builder.addTestDevice("YOUR_TEST_DEVICE_ID") |
	

2. Add the AddTestDevice method to the Request.

	```
	AdRequest request = new AdRequest.Builder()
	                           .AddTestDevice("YOUR_TEST_DEVICE_ID")
	                           .Build();
	rewardBasedVideo.LoadAd(request, defaultUnitId);
	```

## 5. About Android package name
Please correct package name in Assets / Plugins / Android / AndroidManifest.xml as appropriate.

```
 package="jp.co.geniee.GNSUnitySampleDfpBanner"
```
