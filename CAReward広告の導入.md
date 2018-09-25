## 対応OS

iOS 8.0以降

\* CAReward SDKは2.13.0以降にはバンドルされません。

## SDKの準備

CARewardのSDKは、VideoAdSDKBundledのパッケージに同梱されております。  
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

CARewardを利用される場合、Podfileに下記の記述を追記します。  
pathについては、配置しているSDKへのパスに適宜変更してください。

```
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/CAReward', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```

## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加

1. `CAReward`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`CAReward`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 依存Framework/Libraryの追加

名前|ステータス
----|----
StoreKit.framework|Required
WebKit.framework|Required