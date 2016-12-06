## 対応OS

iOS 6.0 以上
(Amazonモバイル広告は、iOS 7.0以降のみ対応)

## プロジェクトへのSDKの追加

以前のバージョンのSDKを利用されている場合は、必ず関連するファイルを全て削除してください。

1. `GoogleMobileAds.framework`、`AdstirAds.framework`、`libAdMobMediationAdapter-AdstirAds.a`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、AdStir SDKを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

### Amazonモバイル広告を利用される場合

1. `AmazonAds.framework`、`libAdstirAdsMediationAdapter-Amazon.a`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、AdStir SDKを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。
1. [[ATSを無効化|App Transport Security(ATS)への対応#ats%E3%81%AE%E7%84%A1%E5%8A%B9%E5%8C%96%E9%9D%9E%E6%8E%A8%E5%A5%A8]]します。

## 依存Framework/Libraryの追加

名前|ステータス
----|----
CoreMotion.framework|Required
GLKit.framework|Required
SafariServices.framework|Optional

iOS 10以降では、CoreMotionをリンクする場合、Info.plistに`Privacy - Motion Usage Description`(`NSMotionUsageDescription`)キーを追加し、使用理由を説明する必要があります。

### Amazonモバイル広告を利用される場合

**Amazonモバイル広告は、Bitcodeに対応しておりませんので、ご注意下さい。**

名前|ステータス
----|----
CoreLocation.framework|Required
EventKit.framework|Required
EventKitUI.framework|Required
JavaScriptCore.framework|Required

`CoreLocation.framework`を追加しても、エンドユーザー様に無断で位置情報を取得することはございません。

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます
1. 動画広告を組み込むビルドターゲットを選択します
1. `Build Target“タブを選択します
1. 画面右側の検索窓に`Other Linker Flags`と入力し、検索します
1. `Other Linker Flags`欄に、`-ObjC`と設定します  
AdStirのSDKを呼び出すためにはこの設定が必須となり、設定がされていない場合は、案件切れ扱いとなってしまいます
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います  
もしくは、この設定はプロジェクト単位で設定することも可能です

### Amazonモバイル広告を利用される場合
Amazonモバイル広告はEventKit.frameworkを使用しているため、Xcode8で作成したアプリを申請する際に`NSCalendarsUsageDescription`キーの記述が必要になります。  
Amazonモバイル広告を利用される場合はInfo.plistに下記の記述をお願いいたします。

```
<key>NSCalendarsUsageDescription</key>
<string>APP would like to schedule events on your calendar.</string>
```

## 広告の設置

### SDKの実装

#### Swift

- ViewController.swift

```swift
import UIKit
import GoogleMobileAds

class ViewController: UIViewController, GADBannerViewDelegate {
    
    var bannerView: DFPBannerView!

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.

        // ここでは、320x50サイズのバナー広告を表示します。
        // サイズについての詳細は、営業担当者からお知らせ致します。
        bannerView = DFPBannerView.init(adSize: kGADAdSizeBanner, origin: CGPointMake(0.0, UIApplication.sharedApplication().statusBarFrame.size.height))
        bannerView.validAdSizes = [NSValueFromGADAdSize(kGADAdSizeBanner)]

        // 実際に配信に使用するAd Unit IDは、営業担当者から別途お知らせ致します。
        // こちらはテスト用のIDになります。
        bannerView.adUnitID = "/34264398/united_adstir_sample_ios_87406"
        bannerView.rootViewController = self

        // デリゲートは必要に応じて実装してください
        // See also: https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/ad-events
        bannerView.delegate = self

        let request : DFPRequest! = DFPRequest.init()

        bannerView.loadRequest(request)

        self.view.addSubview(bannerView)
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

    deinit {
        self.bannerView.delegate = nil
        self.bannerView = nil
    }

    // MARK: -
    // MARK: GADBannerViewDelegate

    func adViewDidReceiveAd(bannerView: GADBannerView!) {
        // 広告取得完了時の動作を実装
    }

    func adView(bannerView: GADBannerView!, didFailToReceiveAdWithError error: GADRequestError!) {
        // 広告取得失敗時の動作を実装
    }
}
```

#### Objective-C

- ViewController.m

```objc
@import GoogleMobileAds;

@interface ViewController () <GADBannerViewDelegate>

@property (nonatomic, strong) DFPBannerView *bannerView;

@end

@implementation ViewController

- (void)viewDidLoad
{
    // ここでは、320x50サイズのバナー広告を表示します。
    // サイズについての詳細は、営業担当者からお知らせ致します。
    DFPBannerView *bannerView = [[DFPBannerView alloc] initWithAdSize:kGADAdSizeBanner origin:CGPointMake(0, UIApplication.sharedApplication.statusBarFrame.size.height)];
    bannerView.validAdSizes = @[NSValueFromGADAdSize(kGADAdSizeBanner)];

    // 実際に配信に使用するAd Unit IDは、営業担当者から別途お知らせ致します。
    // こちらはテスト用のIDになります。
    bannerView.adUnitID = @"/34264398/united_adstir_sample_ios_87406";
    bannerView.rootViewController = self;
    // デリゲートは必要に応じて実装してください
    // See also: https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/ad-events
    bannerView.delegate = self;

    DFPRequest *request = DFPRequest.new;

    [bannerView loadRequest:request];
    [self.view addSubview:bannerView];

    self.bannerView = bannerView;
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

- (void)dealloc {
    self.bannerView.delegate = nil;
    self.bannerView = nil;
}

#pragma mark -
#pragma mark GADBannerViewDelegate

- (void)adViewDidReceiveAd:(GADBannerView *)bannerView {
    // 広告取得完了時の動作を実装
}

- (void)adView:(GADBannerView *)bannerView didFailToReceiveAdWithError:(GADRequestError *)error {
    // 広告取得失敗時の動作を実装
}

@end
```

### 対応している広告サイズ

- バナー広告
  - 320x50
  - 320x100
  - 300x250

## よくある質問
### AppStoreの審査が通りません
古いバージョンの`GoogleMobileAds.framework`をご利用の場合、下記のようなメッセージが来る場合があります。  
担当者から最新のSDKを受け取っていただくか、[こちら](https://firebase.google.com/docs/admob/ios/download?hl=en)から最新のSDKをダウンロードしていただき、`GoogleMobileAds.framework`を差し替えてください。
```
This app attempts to access privacy-sensitive data without a usage description.
The app's Info.plist must contain an NSCalendarsUsageDescription key 
with a string value explaining to the user how the app uses this data. 
```
