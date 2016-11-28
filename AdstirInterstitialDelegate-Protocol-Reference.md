全画面インタースティシャル広告のデリゲートです。

# Class Methods
* [[-adstirInterstitialDidLoad:|AdstirInterstitialDelegate-Protocol-Reference#-adstirinterstitialdidload]]
* [[-adstirInterstitial:didFailToLoadWithError:|AdstirInterstitialDelegate-Protocol-Reference#-adstirinterstitial:didfailtoloadwitherror:]]
* [[-adstirInterstitialDidShow:|AdstirInterstitialDelegate-Protocol-Reference#-adstirinterstitialdidshow:]]
* [[-adstirInterstitial:didFailToShowWithError:|AdstirInterstitialDelegate-Protocol-Reference#-adstirinterstitial:didfailtoshowwitherror:]]
* [[-adstirInterstitialDidClose:|AdstirInterstitialDelegate-Protocol-Reference#-adstirinterstitialdidclose:]]


***

## -adstirInterstitialDidLoad:
インタースティシャル広告の準備が完了した際に呼び出されます。

```objc
- (void)adstirInterstitialDidLoad:(AdstirInterstitial *)interstitial;
```

### Parameters
* _interstitial_
    * インタースティシャル広告の準備が完了したインスタンス


***

## -adstirInterstitial:didFailToLoadWithError:
インタースティシャル広告の準備に失敗した際に呼び出されます。

```objc
- (void)adstirInterstitial:(AdstirInterstitial *)interstitial didFailToLoadWithError:(NSError *)error;
```

### Parameters
* _interstitial_
    * インタースティシャル広告の準備に失敗したインスタンス
* _error_
    * エラーメッセージ

***

## -adstirInterstitialDidShow:
インタースティシャル広告が表示された際に呼び出されます。

```objc
- (void)adstirInterstitialDidShow:(AdstirInterstitial *)interstitial;
```

### Parameters
* _Interstitial_
    * インタースティシャル広告を表示したインスタンス

***

## -adstirInterstitial:didFailToShowWithError:
インタースティシャル広告の表示に失敗した際に呼び出されます。

```objc
- (void)adstirInterstitial:(AdstirInterstitial *)interstitial didFailToShowWithError:(NSError *)error;
```

### Parameters
* _interstitial_
    * インタースティシャル広告の表示に失敗したインスタンス

* _error_
    * エラーメッセージ

***

## -adstirInterstitialDidClose:
インタースティシャル広告が閉じられたときに呼び出されます。

```objc
- (void)adstirInterstitialDidClose:(AdstirInterstitial *)interstitial;
```

### Parameters
* _interstitial_
    * インタースティシャル広告が閉じられたインスタンス

***



