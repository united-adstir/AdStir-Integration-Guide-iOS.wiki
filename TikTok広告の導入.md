## 対応OS

adstir SDK 2.14.3以降をお使いの場合はiOS 9.0以上の端末に配信されます。
adstir SDK 2.14.3未満をお使いの場合はiOS 8.0以上の端末に配信されます。

## SDKの準備

TikTokのSDKは、VideoAdSDKBundledのパッケージに同梱されております。
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

AdColonyを利用される場合、Podfileに下記の記述を追記します。  
pathについては、配置しているSDKへのパスに適宜変更してください。

```
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/TikTok', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```


## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加

1. `TikTok`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`TikTok`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます。
1. 動画広告を組み込むビルドターゲットを選択します。
1. **Build Target**タブを選択します。
1. 画面右側の検索窓に**Other Linker Flags**と入力し、検索します。
1. **Other Linker Flags**欄に、**-ObjC**を設定します。  
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います。  
もしくは、この設定はプロジェクト単位で設定することも可能です。

### 依存Framework/Libraryの追加

名前|ステータス
----|----
StoreKit.framework|Required
MobileCoreServices.framework|Required
WebKit.framework|Required
MediaPlayer.framework|Required
CoreMotion.framework|Required
CoreLocation.framework|Required
libresolv.9.tbd|Required
libc++.tbd|Required
libz.tbd|Required

## ユーザデータアクセス許可に関する設定

TikTokでは`CoreLocation.framework`, `CoreMotion.framework`を利用していますので、
[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E8%A8%B1%E5%8F%AF%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E8%A8%AD%E5%AE%9A)を参考に設定を行ってください。
