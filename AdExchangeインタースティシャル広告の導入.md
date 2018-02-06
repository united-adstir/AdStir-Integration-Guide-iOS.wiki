## 対応OS

iOS 6.1 以上、iOS8.0以降推奨

### SDK 2.10.0以降をご利用で、AdExchangeインタースティシャル広告と動画リワード広告を併用している皆さなへ

SDK 2.10.0以降の動画リワード広告と、AdExcahngeインタースティシャル広告をアプリ内で併用した場合、広告の再生ができない場合がございます。
動画リワード広告とAdExcahngeインタースティシャル広告を併用なさる場合は、[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/DFP%E3%81%AE%E6%9E%A0No%E3%81%AE%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95)より、Ad Unit IDに紐づくadstirの枠Noを同時に初期化をするようにお願いします。

## プロジェクトへのSDKの追加

以前のバージョンのSDKを利用されている場合は、必ず関連するファイルを全て削除してください。

1. `GoogleMobileAds.framework`、`AdstirAds.framework`、`libAdMobMediationAdapter-AdstirAds.a`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、adstir SDKを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

## 提携ネットワークのライブラリの追加

配布パッケージ内にある提携ネットワーク名のディレクトリを、プロジェクト内の任意のドラッグ&ドロップすることで追加ができます。

1. 提携ネットワークのディレクトリを、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、adstir SDKを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 対応提携ネットワークについて

フルスクリーン広告には、下記のネットワークが対応しています。

ネットワーク|ATS|IPv6|Bitcode\*|iOS version|容量\*
---|---|---|---|---|---
AppLovin|○|○|○|iOS 7.0〜|420KB
Vungle|○|○|○|iOS 7.0〜|410KB
i-mobile|○|○|○|iOS 6.1〜|110KB
Maio|○|○|○\*|iOS 6.1〜|180KB
MoPub|○|○|○|iOS 8.0〜|720KB
Nend|○|○|○|iOS 8.1〜|500KB
AdCorsa|○|○|○|iOS 7.0〜|1200KB
Mobvista|○|○|○|iOS 7.0〜|1800KB

\* v2.11.1以降にバンドルされているmaio SDKは、Xcode9未満ではBitcodeはご利用いただけません。Xcode9未満をご利用の方は、営業担当者へご連絡いただくか、[お問い合わせ](https://ja.ad-stir.com/contact "お問い合わせ")ください。

\* SDK 2.9.3ではBitcodeに対応しておりませんので、Bitcodeを用いる場合は別のバージョンをご利用ください。

\* 容量は、提携ネットワークのSDKと、メディエーションアダプタを追加したときに増加する概算容量です。
(Xcode標準設定のarmv7およびarm64アーキテクチャを使用する場合を想定しています。)
Bitcodeが利用可能な場合、端末にダウンロードされるサイズは更に減少します。

## 案件切れ時カスタムネットワーク表示機能

フルスクリーン広告では、提携ネットワークの広告が案件切れした際、カスタムネットワークの広告を自動的に表示する機能がございます。  
現在、この機能は下記の広告ネットワークが対応しております。

- i-mobile  
6月27日にリリースされました、「フルスクリーンAD」にも対応しております。  
i-mobile様の管理画面にて、「フルスクリーン/インステ(800x1200)」のサイズで広告枠を作成してください。  
※ v2.0.23以降のSDKが必要になります。

本機能では、パブリッシャー様での特別な実装は必要無く、プロジェクトに各社様のSDKが組み込まれていれば、自動的に広告が表示されます。  
表示する広告枠の設定は、adstirの管理画面のカスタム設定から行うことが出来ます。  
各社様の管理画面から広告枠をご登録いただき、SDK用パラメータの設定をお願い致します。  
なお、カスタムネットワークを利用する場合には、個別のアドネットワーク様とご契約いただく必要がございます。  

### カスタムネットワーク用アダプタの組み込み方法

1. 配布パッケージ内の対応ネットワーク様の名称のフォルダを、プロジェクトの任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、カスタムネットワークを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### 他社様のSDKの組み込み方法

このステップは、すでに他社様のSDKをご利用の場合には必要ありません。

1. 他社様のSDKを入手し、プロジェクトの任意の箇所にドラッグ&ドロップします。
プロジェクトへ追加が必要なファイルにつきましては、各社のマニュアルをご覧下さい。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、カスタムネットワークを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます
1. 動画広告を組み込むビルドターゲットを選択します
1. **Build Target**タブを選択します
1. 画面右側の検索窓に**Other Linker Flags**と入力し、検索します
1. **Other Linker Flags**欄に、**-ObjC**と設定します  
提携アドネットワークのSDKを呼び出すためには、この設定が必須となり、設定がされていない場合は、案件切れ扱いとなってしまいます
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います  
もしくは、この設定はプロジェクト単位で設定することも可能です

## 依存Framework/Libraryの追加

名前|ステータス
----|----
CoreMotion.framework\*|Required
CoreGraphics.framework|Required
MediaPlayer.framework|Required
MessageUI.framework|Required
Social.framework|Required
StoreKit.framework|Required
libz1.2.5.tbd|Required
WebKit.framework|Optional
ImageIO.framework|Required
libc++.tbd|Required
UIKit.framework|Required
libsqlite3.tbd|Required
CoreLocation.framework\*|Required

\* CoreMotion.frameworkはTapJoyを利用する際に設定してください。 
\* CoreLocation.frameworkはMobvistaを利用する際に設定してください。 

### SDKの実装
#### Swift
ViewController.swift
```swift
// 下記のインポートが必要です
import GoogleMobileAds

class ViewController: UIViewController, GADInterstitialDelegate {
    var interstitial: DFPInterstitial!
    
    override func viewDidLoad() {
        super.viewDidLoad()

        // 実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。
        interstitial = DFPInterstitial(adUnitID: "xxxxxxxxxxxxxxxxxxxxxxxx")
        // デリゲートは必要に応じて実装してください
        // See also: https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/ad-events#gadinterstitialdelegate_implementation
        interstitial.delegate = self
        interstitial.load(DFPRequest())
    }

    // MARK: -
    // MARK: GADInterstitialDelegate
    
    func interstitialDidReceiveAd(_ ad: GADInterstitial!){
        interstitial.present(fromRootViewController: self)
    }
    
    func interstitial(_ ad: GADInterstitial!, didFailToReceiveAdWithError error: GADRequestError!) {}
    
    func interstitialWillPresentScreen(_ ad: GADInterstitial!) {}
    
    func interstitialDidFail(toPresentScreen ad: GADInterstitial!) {}
    
    func interstitialWillDismissScreen(_ ad: GADInterstitial!) {}
    
    func interstitialDidDismissScreen(_ ad: GADInterstitial!) {}
    
    func interstitialWillLeaveApplication(_ ad: GADInterstitial!) {}
}
```

#### Objective-C
ViewController.m
```objc
// 下記のインポートが必要です
@import GoogleMobileAds;

@interface ViewController () <GADInterstitialDelegate>
@property(nonatomic, strong) DFPInterstitial *interstitial;
@end

@implementation ViewController

- (void)viewDidLoad
{
    // 実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。
    self.interstitial = [[DFPInterstitial alloc] initWithAdUnitID:@"xxxxxxxxxxxxxxxxxxxxxxxx"];
    // デリゲートは必要に応じて実装してください
    // See also: https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/ad-events#gadinterstitialdelegate_implementation
    self.interstitial.delegate = self;
    [self.interstitial loadRequest:[DFPRequest request]];
}

// MARK: -
// MARK: GADInterstitialDelegate

- (void)interstitialDidReceiveAd:(GADInterstitial *)ad
{
    [self.interstitial presentFromRootViewController:self];
}

- (void)interstitial:(GADInterstitial *)ad didFailToReceiveAdWithError:(GADRequestError *)error {}

- (void)interstitialWillPresentScreen:(GADInterstitial *)ad {}

- (void)interstitialDidFailToPresentScreen:(GADInterstitial *)ad {}

- (void)interstitialWillDismissScreen:(GADInterstitial *)ad {}

- (void)interstitialDidDismissScreen:(GADInterstitial *)ad {}

- (void)interstitialWillLeaveApplication:(GADInterstitial *)ad {}

@end
```