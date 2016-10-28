AdStirのSDKは、CocoaPodsを利用した組み込みにも対応しております。

CocoaPodsのインストール方法、使い方は、下記の公式ガイドも併せてご覧下さい。  
http://guides.cocoapods.org/using/using-cocoapods.html

## 1. SDKの準備
1. [SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A#sdk%E3%81%AE%E6%BA%96%E5%82%99)を参考にSDKをダウンロードしてください。
2. 1. でダウンロードした圧縮ファイルを組み込む対象の.xcodeprojファイルがあるディレクトリに展開してください。

## 2. Podfileの作成

プロジェクトにPodfileが存在しない場合は、組み込む対象の.xcodeprojファイルがあるディレクトリに移動し、下記のコマンドでPodfileを作成します。

```bash
$ pod init
```

## 3. Podfileの編集

任意のエディタでPodfileを開き、下記の様にAdStir SDKについての記述を追記します。  
platformの行は、プロジェクトに応じて適宜設定してください。  
※AdStirのSDKは、iOS 6.1以降でのみ動作します。

```
  pod 'AdStir-Ads-SDK-VideoAdSDKBundled/<OPTION>', :path => '<PATH>'
```

* \<PATH>にはSDKの準備で展開したフォルダを指定してください。
* \<OPTION>は下記の表を参考にして指定してください。

|\<OPTION>|機能|
|:---|:---|
|AdColony|AdColonyを使用する際に指定してください|
|AppLovin|AppLovinを使用する際に指定してください|
|Maio|MaioのSDKを使用する際に指定してください|
|SmaAD|SmaADを使用する際に指定してください|
|UnityAds|UnityAdsを使用する際に指定してください|
|Vungle|Vungleを使用する際に指定してください|
|All-Incentivized|動画リワード広告を使用する際に指定してください|
|All-Interstitial|全画面インタースティシャル広告を使用する際に指定してください|
|IMobile|IMobileを使用する際に指定してください|
|Nend|Nendを使用する際に指定してください|
|AdMob-MediationAdapter|AdExchangeインタースティシャル広告を使用する際に指定してください|
|All|全てのSDKを組み込む際に指定してください|

* サンプル
```ruby
# Uncomment the next line to define a global platform for your project
platform :ios, "7.0"
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/All-Incentivized', :path => 'AdstirAdsSdkiOS-2.7.3-VideoAdSDKBundled'

target 'projectname' do
  # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
  # use_frameworks!

  # Pods for projectname

end
```

## 3. SDKのインストール

新規でAdStirのSDKを追加する場合は、下記のコマンドを実行します。

```bash
$ pod install
```

更新または削除をする場合は、下記のコマンドを実行します。

```bash
$ pod update
```

## 4. アプリケーションの開発

新規でPodfileを作成した場合には、同じディレクトリに**プロジェクト名.xcworkspace**というファイルが作成されますので、そのファイルを開いてアプリケーションの開発を行います。  
既存のPodfileに追記した場合は、引き続き同じワークスペースで開発を進めてください。

## 5. ビルド

任意のファイルを開き、

```objc
@import AdstirAds; // Swiftの場合は、セミコロンは必要ありません。
```

と記述し、エラーが発生せずにビルドが成功すれば、組み込みは完了です。  
引き続き、マニュアルを参考に広告の組み込みを行って下さい。
