# 手動での導入マニュアル

下記手順に従って作成してください。

1. フレームワーク追加

1. Libraries追加

1. Target > Build Settings設定

1. Target > Build Phases > Link Binary With Libraries設定

### 1. フレームワーク追加
下記リンクから「Geniee-iOS-SDK」をダウンロードしてください。

* [ライブラリダウンロード](https://github.com/geniee-ssp/Geniee-iOS-SDK)

<br/>
フレームワークをプロジェクトにインポートします。
<br/>

下記フレームワークをFrameworksフォルダにドラッグ・アンド・ドロップしてください。

* GNAdSDK.framework

<br/>


### 2. Libraries追加
下記をLibrariesフォルダに追加してください。（Geniee-iOS-SDK-v.X.X.X -> GenieeAdsSDK -> libs の中にあります）

* Reachability.h
* Reachability.m
* KissXML (フォルダごと追加してください。)

### 3. Target > Build Settings設定

#### Other Linker Flags
下記を追加してください。
* -lxml2
* -fobjc-arc
#### Enable Modules(C and Objective-C)
YESに設定してください。

### 4. Target > Build Phases > Link Binary With Libraries設定
下記を追加してください。

* AdSupport.framework
* AudioToolbox.framework
* AVFoundation.framework
* CoreFoundation.framework
* CoreGraphics.framework
* CoreLocation.framework
* CoreMedia.framework
* CoreTelephony.framework
* Foundation.framework
* libxml2.2.tbd
* MessageUI.framework
* QuartzCore.framework
* SystemConfiguration.framework
* UIkit.framework
