## 対応OS

adstir SDK 2.12.0以降をお使いの場合はiOS 8.0以上の端末に配信されます。
adstir SDK 2.12.0未満をお使いの場合はiOS 7.0以上の端末に配信されます。

\* Vungle SDKは2.13.0以降にはバンドルされません。

## SDKの準備

VungleのSDKは、VideoAdSDKBundledのパッケージに同梱されております。
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

Vungleを利用される場合、Podfileに下記の記述を追記します。  
Vungleを利用される場合はplatformに7.0以上を指定必要があります。
pathについては、配置しているSDKへのパスに適宜変更してください。

```
platform :ios, "7.0"
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/Vungle', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```

## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加

1. `Vungle`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`Vungle`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 依存Framework/Libraryの追加

名前|ステータス
----|----
libc++.tbd|Required
libz.tbd|Required