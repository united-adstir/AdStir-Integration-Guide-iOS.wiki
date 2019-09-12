## 対応OS

iOS 8.0以上

**Google Mobile Ads SDKは7.28.0以上をご利用ください**

### AdExchange動画リワード広告と動画リワード広告、インタースティシャル広告を併用している皆さまへ

[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/DFP%E3%81%AE%E6%9E%A0No%E3%81%AE%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95)より、Ad Unit IDに紐づくadstirの枠Noを
[動画広告の初期化時](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E5%8B%95%E7%94%BB%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#2-%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A%E3%81%AE%E5%88%9D%E6%9C%9F%E5%8C%96%E3%82%92%E8%A1%8C%E3%81%86)に同時に初期化をするようにお願いします。

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携ネットワークについて]]をご覧ください。

# 利用準備

## 初期設定

### adstir SDKを導入する

[[初期設定|初期設定]]をご覧になり、adstir SDKをプロジェクトへ導入してください。
__対応提携ネットワークを導入する場合は[[こちら|対応提携ネットワークについて#各広告ネットワークの導入]]を参考に対応提携ネットワークを導入してください。__

### GoogleMobileAdsを導入する

adstir SDKと、対応提携ネットワークを導入後、以下の手順でGoogleMobileAdsを導入します。

* 手動でSDKを導入していた場合
  1. `GoogleMobileAds.framework`、`libAdMobMediationAdapter-AdstirAds.a`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
  1. `Copy items if needed`にチェックを入れます。
  1. `Add to targets`欄で、adstir SDKを利用するすべてのターゲットにチェックを入れます。
  1. `Finish`をクリックします。

* CocoaPodsを利用して導入していた場合
  * `pod 'AdStir-Ads-SDK-VideoAdSDKBundled/AdMob-MediationAdapter', :path => 'AdstirAdsSdkiOS-x.x.x-VideoAdSDKBundled'` を追加します。

CocoaPodsの例
```
# Uncomment the next line to define a global platform for your project
platform :ios, "8.0"
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/All-Incentivized', :path => 'AdstirAdsSdkiOS-x.x.x-VideoAdSDKBundled'
pod 'AdStir-Ads-SDK-VideoAdSDKBundled/AdMob-MediationAdapter', :path => 'AdstirAdsSdkiOS-x.x.x-VideoAdSDKBundled'
target 'projectname' do
  # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
  # use_frameworks!

  # Pods for projectname

end
```

## SDKの実装例

```objc
// 下記のインポートが必要です
@import GoogleMobileAds;

@interface ViewController () <GADRewardBasedVideoAdDelegate>
@end

@implementation ViewController

- (void)viewDidLoad
{
    // デリゲートは必要に応じて実装してください
    // See also: https://developers.google.com/mobile-ads-sdk/docs/adx/ios/api/reference/Protocols/GADRewardBasedVideoAdDelegate
    [GADRewardBasedVideoAd sharedInstance].delegate = self;
    // 実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。
    [[GADRewardBasedVideoAd sharedInstance] loadRequest:[DFPRequest request]
                                           withAdUnitID:@"xxxxxxxxxxxxxxxxxxxxxxxx"];
}

#pragma mark GADRewardBasedVideoAdDelegate implementation

- (void)rewardBasedVideoAdDidReceiveAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
        [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
    }
}

- (void)rewardBasedVideoAdDidOpen:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

- (void)rewardBasedVideoAdDidStartPlaying:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

- (void)rewardBasedVideoAdDidClose:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd
}

- (void)rewardBasedVideoAdWillLeaveApplication:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}
```

詳細は[googleのドキュメント](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/rewarded-video)をご覧ください。