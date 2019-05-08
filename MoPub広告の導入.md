## 対応OS
iOS 8.0以降

## SDKの準備
バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

## プロジェクトへのSDKの追加

### v2.13.5以下の場合
 1. `libAdstirAdsMediationAdapter-MoPub.a`、`MoPub.bundle`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
 1. `Copy items if needed`にチェックを入れます。
 1. `Add to targets`欄で、adstir SDKを利用するすべてのターゲットにチェックを入れます。
 1. `Finish`をクリックします。

### v2.14.0以上の場合
 
 1. `libAdstirAdsMediationAdapter-MoPub.a`、`MoPubSDKFramework.framework`を、プロジェクト内の任意の箇所にドラッグ&ドロップします。
 1. `Copy items if needed`にチェックを入れます。
 1. `Add to targets`欄で、adstir SDKを利用するすべてのターゲットにチェックを入れます。
 1. `Finish`をクリックします。
 1. GeneralタブのEmbedded Binariesに`MoPubSDKFramework.framework`を追加します。

 #### シミュレータでMoPubをご利用される場合

 adstir SDKにbundleされているMoPub SDKは [armv7とarm64でビルドされたもの](https://developers.mopub.com/publishers/ios/get-started/#option-4-mopub-sdk-frameworks)がbundleされています。シミュレータを利用される場合は[こちら](https://github.com/mopub/mopub-ios-sdk/releases)からご利用されているadstir SDKにbundleされているMoPubと同じバージョンのmopub-frameworkをダウンロードしていただき、シミュレータ用のMoPubSDKFramework.frameworkに差し替えをお願いします。

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます。
1. 動画広告を組み込むビルドターゲットを選択します。
1. **Build Target**タブを選択します。
1. 画面右側の検索窓に**Other Linker Flags**と入力し、検索します。
1. **Other Linker Flags**欄に、**-ObjC**と設定します。  
MoPub広告を利用するためには、この設定が必須となり、設定がされていない場合は、案件切れ扱いとなってしまいます。
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います。  
もしくは、この設定はプロジェクト単位で設定することも可能です。

## 依存Framework/Libraryの追加
名前|ステータス
----|----
CoreGraphics.framework|Required
MediaPlayer.framework|Required
StoreKit.framework|Required
Webkit.framework|Optional
