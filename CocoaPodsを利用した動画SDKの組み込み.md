AdStirの動画SDKではローカルのpodspecを指定することで、CocoaPodsを利用して組み込むことができます。  
podspecファイルはver.2.7.3以上の動画SDKに同梱されております。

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
  platform :ios, '7.0'
  pod 'AdStir-Ads-SDK-VideoAdSDKBundled/<OPTION>', :path => '<PATH>'
```

* \<PATH>には[SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/CocoaPods%E3%82%92%E5%88%A9%E7%94%A8%E3%81%97%E3%81%9F%E5%8B%95%E7%94%BBSDK%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF#1-sdk%E3%81%AE%E6%BA%96%E5%82%99)で展開したフォルダを指定してください。
* \<OPTION>は下記の表を参考にして指定してください。

|\<OPTION>|説明|
|:---|:---|
|AdColony|AdColonyに関連するライブラリがプロジェクトに組み込まれます|
|AppLovin|AppLovinに関連するライブラリがプロジェクトに組み込まれます|
|Maio|Maioに関連するライブラリがプロジェクトに組み込まれます|
|SmaAD|SmaADに関連するライブラリがプロジェクトに組み込まれます|
|UnityAds|UnityAdsに関連するライブラリがプロジェクトに組み込まれます|
|Vungle|Vungleに関連するライブラリがプロジェクトに組み込まれます<br>このオプションを指定する際はplatformに7.0以上を指定してください|
|All-Incentivized|動画リワード広告に関連する全てのライブラリがプロジェクトに組み込まれます<br>このオプションを指定する際はplatformに7.0以上を指定してください|
|All-Interstitial|フルスクリーン広告に関連する全てのライブラリがプロジェクトに組み込まれます<br>このオプションを指定する際はplatformに7.0以上を指定してください|
|IMobile|i-mobileに関連するライブラリがプロジェクトに組み込まれます<br>[フルスクリーン広告のカスタムネットワーク](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%95%E3%83%AB%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#%E6%A1%88%E4%BB%B6%E5%88%87%E3%82%8C%E6%99%82%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A1%A8%E7%A4%BA%E6%A9%9F%E8%83%BD)にi-mobileを設定した際に指定してください|
|Nend|Nendに関連するライブラリがプロジェクトに組み込まれます<br>[フルスクリーン広告のカスタムネットワーク](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%95%E3%83%AB%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#%E6%A1%88%E4%BB%B6%E5%88%87%E3%82%8C%E6%99%82%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E8%A1%A8%E7%A4%BA%E6%A9%9F%E8%83%BD)にNendを設定した際に指定してください|
|AdMob-MediationAdapter|[AdExchangeインタースティシャル広告](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/AdExchange%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)を使用する際に指定してください|
|All|全てのライブラリがプロジェクトに組み込まれます<br>このオプションを指定する際はplatformに7.0以上を指定してください|

* サンプル(動画リワード広告を使用する場合)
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


