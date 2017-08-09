## 対応OS

iOS 6.0 以上
(Amazonモバイル広告は、iOS 8.0以降のみ対応)
(MoPub広告は、iOS 7.0以降のみ対応)

## プロジェクトへのSDKの追加

以前のバージョンのSDKを利用されている場合は、必ず関連するファイルを全て削除してください。

1. `GoogleMobileAds.framework`、`AdstirAds.framework`、`libAdMobMediationAdapter-AdstirAds.a`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
1. `Copy items if needed`にチェックを入れます。
1. `Add to targets`欄で、AdStir SDKを利用するすべてのターゲットにチェックを入れます。
1. `Finish`をクリックします。

## 依存Framework/Libraryの追加

名前|ステータス
----|----
CoreMotion.framework|Required
GLKit.framework|Required
SafariServices.framework|Optional

iOS 10以降では、CoreMotionをリンクする場合、Info.plistに`Privacy - Motion Usage Description`(`NSMotionUsageDescription`)キーを追加し、使用理由を説明する必要があります。

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます
1. 動画広告を組み込むビルドターゲットを選択します
1. `Build Target“タブを選択します
1. 画面右側の検索窓に`Other Linker Flags`と入力し、検索します
1. `Other Linker Flags`欄に、`-ObjC`と設定します  
AdStirのSDKを呼び出すためにはこの設定が必須となり、設定がされていない場合は、案件切れ扱いとなってしまいます
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います  
もしくは、この設定はプロジェクト単位で設定することも可能です

## Amazonモバイル広告を利用される場合
[[こちら|Amazonモバイル広告の導入]]をご覧ください。

## MoPub広告を利用される場合
[[こちら|MoPub広告の導入]]をご覧ください。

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
        bannerView = DFPBannerView.init(adSize: kGADAdSizeBanner, origin: CGPoint(x:0.0, y:UIApplication.shared.statusBarFrame.size.height))
        bannerView.validAdSizes = [NSValueFromGADAdSize(kGADAdSizeBanner)]
        
        // 実際に配信に使用するAd Unit IDは、営業担当者から別途お知らせ致します。
        // こちらはテスト用のIDになります。
        bannerView.adUnitID = "/34264398/adstir_5358_39604_130929"
        bannerView.rootViewController = self
        
        // デリゲートは必要に応じて実装してください
        // See also: https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/ad-events
        bannerView.delegate = self
        
        let request : DFPRequest! = DFPRequest.init()
        
        bannerView.load(request)
        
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
    
    func adViewDidReceiveAd(_ bannerView: GADBannerView!) {
        // 広告取得完了時の動作を実装
        
        NSLog("Loaded!")
        NSLog("%@", bannerView.adNetworkClassName!)
    }
    
    func adView(_ bannerView: GADBannerView!, didFailToReceiveAdWithError error: GADRequestError!) {
        // 広告取得失敗時の動作を実装
        NSLog("Failed!")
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
    bannerView.adUnitID = @"/34264398/adstir_5358_39604_130929";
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
v2.7.1以前にバンドルされている`GoogleMobileAds.framework`をご利用の場合、下記のようなメッセージが来る場合があります。  
担当者から最新のSDKを受け取っていただくか、[こちら](https://firebase.google.com/docs/admob/ios/download?hl=en)から最新のSDKをダウンロードしていただき、`GoogleMobileAds.framework`を差し替えてください。
```
This app attempts to access privacy-sensitive data without a usage description.
The app's Info.plist must contain an NSCalendarsUsageDescription key 
with a string value explaining to the user how the app uses this data. 
```
