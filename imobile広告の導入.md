## 対応OS

adstir SDK 2.12.0以降をお使いの場合はiOS 8.0以上の端末に配信されます。
adstir SDK 2.12.0未満をお使いの場合はiOS 6.1以上の端末に配信されます。

## SDKの準備
IMobileのSDKは、VideoAdSDKBundledのパッケージに同梱されております。  
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

IMobileを利用される場合、Podfileに下記の記述を追記します。  
pathについては、配置しているSDKへのパスに適宜変更してください。

```
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/IMobile', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```

## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加
1. `IMobile`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`IMobile`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 依存Framework/Libraryの追加
名前|ステータス
----|----
SystemConfiguration.framework|Required
CoreLocation.framework|Required

## ユーザデータアクセス許可に関する設定
IMobileでは`CoreLocation.framework`を利用していますので、
[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E8%A8%B1%E5%8F%AF%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E8%A8%AD%E5%AE%9A)を参考に設定を行ってください。

