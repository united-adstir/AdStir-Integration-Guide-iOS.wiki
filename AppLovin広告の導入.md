## 対応OS

adstir SDK 2.14.4以降をお使いの場合はiOS 10.0以上の端末に配信されます。
adstir SDK 2.14.4未満をお使いの場合はiOS 8.0以上の端末に配信されます。

## SDKの準備

AppLovinのSDKは、VideoAdSDKBundledのパッケージに同梱されております。
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

AppLovinを利用される場合、Podfileに下記の記述を追記します。  
pathについては、配置しているSDKへのパスに適宜変更してください。

```
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/AppLovin', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```

## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加
1. `AppLovin`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`AppLovin`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 依存Framework/Libraryの追加
名前|ステータス
----|----
CoreGraphics.framework|Required
CoreMedia.framework|Required
StoreKit.framework|Required
SystemConfiguration.framework|Required
libz.tbd|Required