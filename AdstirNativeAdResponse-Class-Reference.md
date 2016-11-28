ネイティブ広告のレスポンスオブジェクトです。

# Properties
* [[title|AdstirNativeAdResponse-Class-Reference#title]]
* [[rating|AdstirNativeAdResponse-Class-Reference#rating]]
* [[cta|AdstirNativeAdResponse-Class-Reference#cta]]
* [[loadImageDelegate|AdstirNativeAdResponse-Class-Reference#loadimagedelegate]]
* [[loadSmallImageDelegate|AdstirNativeAdResponse-Class-Reference#loadsmallimagedelegate]]

***

## title
タイトルの文字列を返却します。
```objc
@property (nonatomic, readonly, copy) NSString* title;
```

***

## descriptionText
説明文の文字列を返却します。
```objc
@property (nonatomic, readonly, copy) NSString* descriptionText;
```

***

## rating
レーティングを返却します。
```objc
@property (nonatomic, readonly, assign) float rating;
```

***

## cta
CTAボタンテキストの文字列を返却します。
```objc
@property (nonatomic, readonly, copy) NSString* cta;
```

***


## loadImageDelegate
バナー画像をNSDataで受け取るDelegateを設定してください。  
AdstirLoadImageDeledateのメソッドはすべてバックグラウンドスレッドで動作します。  
UIを操作する場合は[performSelectorOnMainThread:withObject:waitUntilDone:](http://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/Reference/Reference.html#//apple_ref/occ/instm/NSObject/performSelectorOnMainThread:withObject:waitUntilDone:)や[dispatch_sync(dispatch_get_main_queue(), ^(void){});](http://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man3/dispatch_get_main_queue.3.html)を利用してください。
```objc
@property (nonatomic, weak) id<AdstirLoadImageDeledate> loadImageDelegate;
```

***

## loadSmallImageDelegate
アイコン画像をNSDataで受け取るDelegateを設定してください。 AdstirLoadSmallImageDeledateのメソッドはすべてバックグラウンドスレッドで動作します。 
UIを操作する場合は[performSelectorOnMainThread:withObject:waitUntilDone:](http://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/Reference/Reference.html#//apple_ref/occ/instm/NSObject/performSelectorOnMainThread:withObject:waitUntilDone:)や[dispatch_sync(dispatch_get_main_queue(), ^(void){});](http://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man3/dispatch_get_main_queue.3.html)を利用してください。
```objc
@property (nonatomic, weak) id<AdstirLoadSmallImageDeledate> loadSmallImageDelegate;
```

***


# Instance Methods
* [[-bindImageToImageView:|AdstirNativeAdResponse-Class-Reference#-bindimagetoimageview:]]
* [[-bindImageToButton:|AdstirNativeAdResponse-Class-Reference#-bindimagetobutton:]]
* [[-getImageAsByte|AdstirNativeAdResponse-Class-Reference#-getimageasbyte]]
* [[-bindSmallImageToImageView:|AdstirNativeAdResponse-Class-Reference#-bindsmallimagetoimageview:]]
* [[-bindSmallImageToButton:|AdstirNativeAdResponse-Class-Reference#-bindsmallimagetobutton:]]
* [[-getSmallImageAsByte|AdstirNativeAdResponse-Class-Reference#-getsmallimageasbyte]]
* [[-click|AdstirNativeAdResponse-Class-Reference#-click]]
* [[-impression|AdstirNativeAdResponse-Class-Reference#-impression]]

***

## -bindImageToImageView:
バナー画像をUIImageViewに対して設定します。
```objc
- (void)bindImageToImageView:(UIImageView *)imageView;
```
### Parameters
* _imageView_
    * バナー画像を設定するUIImageView

***

## -bindImageToButton:
バナー画像をUIButtonに対して設定します。
```objc
- (void)bindImageToButton:(UIButton *)button;
```
### Parameters
* _button_
    * バナー画像を設定するUIButton

*** 

## -getImageAsByte
バナー画像のNSDataでの取得を要求します。
```objc
- (void)getImageAsByte;
```

***

## -bindSmallImageToImageView:
アイコン画像をUIImageViewに対して設定します。
```objc
- (void)bindSmallImageToImageView:(UIImageView *)imageView;
```
### Parameters
* _imageView_
    * アイコン画像を設定するUIImageView

***

## -bindSmallImageToButton:
アイコン画像をUIButtonに対して設定します。
```objc
- (void)bindSmallImageToButton:(UIButton *)button;
```
#### Parameters
* _button_
    * アイコン画像を設定するUIButton

*** 

## -getSmallImageAsByte
アイコン画像のNSDataでの取得を要求します。
```objc
- (void)getSmallImageAsByte;
```

*** 

## -click
広告がクリックされた際clickメソッドを必ず呼び出してください。
このメソッドが呼び出されると、自動的にランディングページに遷移します。
```objc
- (void)click;
```

***

## -impression
広告の表示回数をカウントします。
このメソッドを呼び出さずにクリックメソッドを呼び出した場合、正常にクリック回数がカウントされない場合があります。
```objc
- (void)impression;
```

***