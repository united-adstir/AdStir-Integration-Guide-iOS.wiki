## 対応OS 

iOS 6.0 以上

## 初期設定

[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)に従って、設定してください。

### MoPub広告を利用される場合
[[こちら|MoPub広告の導入]]をご覧ください。

## AdMob設定

AdMobに管理画面では以下のように設定します。

* Label : adstir
* Class Name : MediationAdapterAdstirWebview
* Parameter : adstirメディアID,AdStir枠No （例: MEDIA-XXXXX,1）

RTBのみ使用する場合は以下のように設定します。

* Label : adstir RTB(例)
* Class Name : MediationAdapterAdStirRTB
* Parameter : adstirメディアID,AdStir枠No （例: MEDIA-XXXXX,1 ）

ネイティブ広告を使用する場合は以下のように設定します。

* Lavel : adstir_native(例)
* Class Name : AdstirAdsCustomEventNativeAd
* Parameter : adstirメディアID,AdStir枠No （例: MEDIA-XXXXX,1 ）

### ネイティブ広告を使用時の注意

adstirのネイティブ広告レスポンスは`GADNativeAppInstallAdLoaderDelegate`でのみ返されます。
GADAdLoaderを初期化する際に、`adType`パラメータに`kGADAdLoaderAdTypeNativeAppInstall`を含めてください。

## 広告の掲載

AdMobのスタートガイドに従って、導入してください。

[iOS クイック スタート](https://developers.google.com/mobile-ads-sdk/docs/admob/ios/quick-start?hl=ja)
