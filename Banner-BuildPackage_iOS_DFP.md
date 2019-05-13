# iOSパッケージビルド手順

下記手順に従って作成してください。

1. xcodeprojの作成
1. アダプタ追加
1. Build Settingsの設定
1. 手動で導入する場合

### 1. xcodeprojの作成

1. メニューバーの File -> Build Settings の順に選択します。
2. Platform の iOS を選択します。
3. PlayServicesResolver->Editor->GNDependenciesに以下を記述してください。　*(cocoapodsを使用しない場合はiosPodsタグ毎削除してださい)
   
	```
	<iosPods>
	
	    <iosPod name="Google-Mobile-Ads-SDK" version="~> 7.0" bitcodeEnabled="true"
	            minTargetSdk="6.0">
	      <sources>
	        <source>https://github.com/CocoaPods/Specs</source>
	      </sources>
	    </iosPod>
	
	    <iosPod name="Geniee-iOS-SDK" />
	
	    <iosPod name="Geniee-DFP-Mediation-Banner-Adapter" />
	
	  </iosPods>
	
	```

4. Bundle Identifierなどを編集していない場合は、 `Player Settings` を押し、必要な設定項目を編集してください。
    * Configuration -> Target SDKで　`Device SDK`　か　`Simulator SDK`　の選択が出来ます。実行環境に応じて切り替えてください。
    * Target minimum iOS Version を`9.0`以上に設定してください。
5. `Build` を押します。

6. (cocoapodsを使用する場合) ```pod update```をxcodeプロジェクトのあるdir内で実行
7. (cocoapodsを使用する場合)xcworkspece側のXcodeプロジェクト側を開きPods/Podsの下にライブラリがダウンロードされてることを確認。

### 2. Target -> Build Settings (All)

#### Enable Modules(C and Objective-C)
YESに設定してください。

### 3.GoogleMobileAdsの競合を解消する
1. xcodeプロジェクトの以下ファイルから```-framework "GoogleMobileAds"```を削除する

* Pods
    * Pods-Unity-iPhone.release.xcconfig
    * Pods-Unity-iPhone.releaseforprofiling
    * Pods-Unity-iPhone.releaseforrunning.xcconfig
    * Pods-Unity-iPhone.debug.xcconfig


#### Cocoapodsでの導入は以上になります。

### 4.手動で導入する（非推奨）
1. 手動導入手順を実施するには、まずバナーの手動導入手順を参照して、手動導入を実施してください。

	[[バナー広告(手動導入マニュアル)|Banner-BuildPackage_not_use_cocoapods_iOS]]

1. https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/GNAdDFPBannerMediationAdapter/Framework/
からGNAdDFPBannerMediationAdapter.frameworkをDL
1. GNAdDFPBannerMediationAdapter.frameworkをFrameworkにドラッグアンドドロップ
1. GeneralのLinked Frameworks and LibrariesにあるGNAdDFPBannerMediationAdapter.frameworkを削除して、Embedded Binariesに追加する
![](images/unity-DFPBannerAdapter-EmbeddedBinaries.png)

