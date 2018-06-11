## 対応OS

adstir SDK 2.12.0以降をお使いの場合はiOS 8.0以上の端末に配信されます。
adstir SDK 2.12.0未満をお使いの場合はiOS 6.1以上の端末に配信されます。

## SDKの準備

MaioのSDKは、VideoAdSDKBundledのパッケージに同梱されております。  
作成された動画枠の`動画SDK (iOS)`より取得いただけます。

\* v2.11.1以降にバンドルされているmaio SDKは、Xcode9未満ではBitcodeはご利用いただけません。Xcode9未満をご利用の方は、営業担当者へご連絡いただくか、[お問い合わせ](https://ja.ad-stir.com/contact "お問い合わせ")ください。

## CocoaPodsを利用して組み込む場合

CocoaPodsでの導入については[こちら](CocoaPodsを利用した動画SDKの組み込み)をご覧ください。

Maioを利用される場合、Podfileに下記の記述を追記します。  
pathについては、配置しているSDKへのパスに適宜変更してください。

```
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/Maio', :path => 'AdstirAdsSdkiOS-X.X.X-VideoAdSDKBundled'
```

## CocoaPodsを利用せず組み込む場合

### プロジェクトへのSDKの追加

1. `Maio`フォルダを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、`Maio`を利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。