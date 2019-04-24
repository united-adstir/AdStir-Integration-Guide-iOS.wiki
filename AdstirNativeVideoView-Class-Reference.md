ネイティブ動画広告のクラスです。

# Properties

* [[delegate|AdstirNativeVideoView-Class-Reference#delegate]]

## delegate
ネイティブ動画広告のイベントを受け取るDelegateを設定してください。  
Delegateの詳細は[[こちら|AdstirNativeVideoViewDelegate-Protocol-Reference]]をご覧ください。

```objc
@property (nonatomic, weak) id<AdstirNativeVideoViewDelegate> delegate;
```

# Instance Methods

* [[-loadAd:|AdstirNativeVideoView-Class-Reference#-loadAd]]

***

## -loadAd

Viewに動画広告を読み込みます。

```objc
- (void)loadAd:(AdstirNativeVideoAd *)ad;
```

***