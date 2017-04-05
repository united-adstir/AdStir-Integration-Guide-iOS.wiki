## 対応OS
- Android 4.1 以降必須
- iOS 6.0以降必須  (Amazonモバイル広告は、iOS 7.0以降のみ対応)

## Unityプラグインのインポート

Unityプラグインは、営業担当者にUnityを利用している旨をお申し付けいただき、入手してください。

組み込みたいプロジェクトを開いた状態で、入手した`Adstir-DFPVideoAdSDKBundled.unityPackage`をダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases)をダウンロードします。
1. ダウンロードしたプラグインをUnityで開きます。
1. Import Unity Pakageの画面でGoogleMobileAdsの全てのファイルをインポートします。

## Google Play servicesのインポート

PlayServicesResolverを使用して、インポートを行います。

1. File -> BuildSettingsからPlatform -> Androidを選択してSwitch Platformをクリックしてください。
1. Assets -> Google Play Services -> Resolve Client Jarsをクリックしてください。

## AndroidManifestの記載
### Plugins/Android/AndroidManifest.xmlがない場合
`Adstir-AndroidManifest-Full.xml`を`AndroidManifest.xml`にリネームしてください。

### Plugins/Android/AndroidManifest.xmlがある場合
`Adstir-AndroidManifest-Merge.xml`を`AndroidManifest.xml`にマージしてください。

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/games#unity_plugin_api)を参照してください。

### 広告呼び出し例
```cs
using GoogleMobileAds.Api;

InterstitialAd interstitial;

void requestInterstitial() {
　　　　#if UNITY_ANDROID
　　　　　　　　string adUnitId = "INSERT_ANDROID_INTERSTITIAL_AD_UNIT_ID_HERE";
　　　#elif UNITY_IPHONE
　　　　　　　　string adUnitId = "INSERT_IOS_INTERSTITIAL_AD_UNIT_ID_HERE";
　　　　#else
　　　　　　　　string adUnitId = "unexpected_platform";
　　　　#endif
　　　　interstitial = new InterstitialAd(adUnitId);
　　　　AdRequest request = new AdRequest.Builder().Build();
　　　　interstitial.OnAdLoaded += HandledOnAdLoaded;
　　　　interstitial.LoadAd(request);
}

public void HandledOnAdLoaded(object sender, System.EventArgs args) {
　　　　interstitial.Show ();
}
```
