ネイティブ広告のリクエストを行うオブジェクトです。

# Properties
* [[media|AdstirNativeAd-Class-Reference#media]]
* [[spot|AdstirNativeAd-Class-Reference#spot]]
* [[sponsoredText|AdstirNativeAd-Class-Reference#sponsoredtext]]
* [[delegate|AdstirNativeAd-Class-Reference#delegate]]

***

## media
管理画面から取得したメディアIDを設定してください。
```objc
@property (nonatomic, copy) NSString *media;
```

***

## spot
管理画面から取得した枠Noを設定してください。
```objc
@property (nonatomic, assign) NSUInteger spot;
```

***

## sponsoredText
[ネイティブ広告ガイドライン](http://wiki.ad-stir.com/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3)で規定されているスポンサー表記を実装した通りに設定してください。
```objc
@property (nonatomic, copy) NSString *sponsoredText;
```

***

## delegate
ネイティブ広告のレスポンスを受け取るDelegateを設定してください。  
AdstirNativeAdDelegateのメソッドはすべてバックグラウンドスレッドで動作します。  
UIを操作する場合は[performSelectorOnMainThread:withObject:waitUntilDone:](http://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/Reference/Reference.html#//apple_ref/occ/instm/NSObject/performSelectorOnMainThread:withObject:waitUntilDone:)や[dispatch_sync(dispatch_get_main_queue(), ^(void){});](http://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man3/dispatch_get_main_queue.3.html)を利用してください。
```objc
@property (nonatomic, weak) id<AdstirNativeAdDelegate> delegate;
```

***

# Instance

* [[-init|AdstirNativeAd-Class-Reference#-init]]
* [[-getAd|AdstirNativeAd-Class-Reference#-getad]]

***

## -init
初期化を行います。
```objc
- (id)init;
```

***

## -getAd
ネイティブ広告のリクエストを行います。
必ず全ての設定を行ったあとで呼び出してください。
```objc
- (void)getAd;
```

*** 


