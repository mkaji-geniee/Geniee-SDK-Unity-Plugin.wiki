## GNSAdSDKUnityPlugin-X.X.XをUnityプロジェクトへインポート
1. Pluginを組み込むUnityプロジェクトを開きます。
1. メニューバーの Assets -> Import Package -> Custom Packageの順に選択します。
1. reward側のDistフォルダの`GNSAdSDKUnityPlugin-X.X.X.unitypackage`ファイルを選択します。
1. 以下ファイルのチェックボックスがオンになっていることを確認して、`Import` をクリックします。


    * GNSAdSDK
        * Api
            * RewardVideoAd.cs
            * VideoRewardData.cs
            * VideoRewardFailedData.cs
        * Clients
            * MockClient.cs
            * RewardVideoAdClient.cs
        * Platforms
            * AdClientFactory.cs
            * Android
                * RewardVideoAdClientImpl.cs
                * Utils.cs
            * iOS
                * Externs.cs
                * RewardVideoAdClientImpl.cs
    * PlayServicesResolver
        * Editor
            * GNDependencies.xml
            * Google.IOSResolver_v1.2.64.0.dll
            * Google.JarResolver_v1.2.64.0.dll
            * Google.VersionHandler.dll
            * Google.VersionHandlerImpl_v1.2.64.0.dll
            * play-services-resolver_v1.2.64.0.txt
    * Plugins
        * Android
            * AndroidManifest.xml
            * GNSExtendsUnityPlayerActivity.jar
            * mainTemplate.gradle
        * iOS
            * GNSUInterface.m
            * GNSUObjectCache.h
            * GNSUObjectCache.m
            * GNSURewardVideoAd.h
            * GNSURewardVideoAd.m
            * GNSUTypes.h

