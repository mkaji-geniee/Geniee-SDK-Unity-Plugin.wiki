# サンプル説明

サンプルを使用しての動作確認方法を説明します。

## 1. シーンを開く
1. Assets -> Sample -> Scenes -> MainScene をダブルクリックし、シーンを開いてください。
2. MainSceneの下のCanvasをダブルクリックするとScene編集できます。

![](images/unity-openscene-dfp_interstitial.png)

## 2. Platformの選択

メニューバーのFile -> Build Settings を選択し、Build Settingsを開いてください。

Platform選択項目の`Android`もしくは`iOS`を選択し、`Switch Platform`を押してください。

## 3. 画面サイズの変更

Gameビューの画面サイズをFree Aspectから

### iPhoneの場合

iPhone 5 Tall(9:16) など縦サイズに変えてください。

### Androidの場合

16:10 Portrait(10:16) など縦サイズに変えてください。

## 4. パッケージビルド

下記を参照してください。

※　iOS Deviceでのパッケージビルドを行う際は、デフォルトで設定されているものではなく、オリジナルの`Bundle Identifier`を設定してください。（Build Settings -> Player Settings -> Other Settings -> Identificationにあります。）


  - [[DFP全画面インタースティシャルメディエーション広告(Androidパッケージビルド手順)|FullscreenInterstitial-BuildPackage_Android_DFP]]
  - [[DFP全画面インタースティシャルメディエーション広告(iOSパッケージビルド手順)|FullscreenInterstitial-BuildPackage_iOS_DFP]]

※ iOS用にビルドしたxcodeプロジェクトのサンプルを確認する場合は、営業担当者に連絡をお願いいたします。

## 5. 動作確認

動作を確認する際は、下記環境で確認してください。（※ UnityのGameビュー上では動作確認はできません。）

* Android ・・・ 実機またはエミュレータ
* iOS ・・・ 実機またはシミュレータ

## サンプル画面の説明

#### シーン

* MainScene ・・・　サンプルのメイン画面
* SubScene ・・・ サブ画面。シーンが変わっても全画面インタースティシャルが動作することを確認する画面。

### ボタン

|名前|用途|
|:--|:--|
|Load|全画面インタースティシャルをロードする|
|Show|全画面インタースティシャルを再生する|
|NextScene|SubシーンまたはMainシーンに移動する|

### 操作例

1. UnitIDを入力します
1. `Load`ボタンを押し、インタースティシャルをロードします
1. しばらくすると下のログ表示に`AdLoaded`が表示されます。
1. `Show`ボタンを押し、インタースティシャルを再生します。
1. インタースティシャルが再生し終わったら、コールバックイベントが呼ばれていることをログ表示で確認します。
