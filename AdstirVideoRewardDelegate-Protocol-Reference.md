動画視聴型インセンティブ広告のデリゲートです。

# Class Methods
* [[-adstirVideoRewardDidLoad:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideorewarddidload]]
* [[-adstirVideoReward:didFailToLoadWithError:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideoreward:didfailtoloadwitherror:]]
* [[-adstirVideoRewardDidStart:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideorewarddidstart:]]
* [[-adstirVideoReward:didFailToPlaybackWithError:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideoreward:didfailtoplaybackwitherror:]]
* [[-adstirVideoRewardDidFinishPlayback:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideorewarddidfinishplayback:]]
* [[-adstirVideoRewardDidComplete:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideorewarddidcomplete:]]
* [[-adstirVideoRewardDidClose:|AdstirVideoRewardDelegete-Protocol-Reference#-adstirvideorewarddidclose:]]
* [[-adstirVideoRewardDidCancel:|AdstirVideoRewardDelegete-Protocol-Reference#adstirvideorewarddidcancel:]]


***

## -adstirVideoRewardDidLoad:
動画の再生準備が完了した際に呼び出されます。

```objc
- (void)adstirVideoRewardDidLoad:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * 再生準備が完了したインスタンス


***

## -adstirVideoReward:didFailToLoadWithError:
動画の再生準備に失敗した際に呼び出されます。

```objc
- (void)adstirVideoReward:(AdstirVideoReward *)videoReward didFailToLoadWithError:(NSError *)error;
```

### Parameters
* _videoReward_
    * 再生準備に失敗したインスタンス
* _error_
    * エラーメッセージ

***

## -adstirVideoRewardDidStart:
動画の再生が開始された際に呼び出されます。

```objc
- (void)adstirVideoRewardDidStart:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * 再生が開始されたインスタンス

***

## -adstirVideoReward:didFailToPlaybackWithError:
動画の再生に失敗した際に呼び出されます。

```objc
- (void)adstirVideoReward:(AdstirVideoReward *)videoReward didFailToPlaybackWithError:(NSError *)error;
```

### Parameters
* _videoReward_
    * 再生に失敗したインスタンス

* _error_
    * エラーメッセージ

***

## -adstirVideoRewardDidFinishPlayback:
動画の再生が完了した際に呼び出されます。

```objc
- (void)adstirVideoRewardDidFinishPlayback:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * 再生が完了したインスタンス

***

## -adstirVideoRewardDidComplete:
リワードが付与された際に呼び出されます。

```objc
- (void)adstirVideoRewardDidComplete:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * リワードが付与したインスタンス

***

## -adstirVideoRewardDidClose:
動画の再生画面が閉じられた際に呼び出されます。

```objc
- (void)adstirVideoRewardDidClose:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * 再生画面が閉じられたインスタンス

***

## -adstirVideoRewardDidCancel:
 動画の再生がキャンセルされた際に呼び出されます。ただし、このイベントには全てのアドネットワークが対応しているわけではありません。

```objc
- (void)adstirVideoRewardDidCancel:(AdstirVideoReward *)videoReward;
```

### Parameters
* _videoReward_
    * 再生がキャンセルされたインスタンス

***


