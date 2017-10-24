動画視聴型インセンティブ広告を呼び出すためのクラスです。

# Class Methods
* ~~[[+prepareWithMedia:spots:|AdstirVideoReward-Class-Reference#preparewithmediaspots]]~~ 
* ~~[[+setMediaUserID:|AdstirVideoReward-Class-Reference#setmediauserid]]~~ 
* [[+mediaUserID|AdstirVideoReward-Class-Reference#mediauserid]]
* [[+setTestModeEnabled:|AdstirVideoReward-Class-Reference#settestmodeenabled]]
* [[+testModeEnabled|AdstirVideoReward-Class-Reference#testmodeenabled]]

***

## ~~+prepareWithMedia:spots:~~

(__deprecated__)
広告の初期化を行います。

このメソッドの代わりに[[こちら|AdstirVideoAds-Class-Reference#preparewithmediaspots]]をご利用ください

```objc
+ (void)prepareWithMedia:(NSString *)media spots:(NSArray *)spots
```

### Parameters
* _media_
    * メディアID

* _spots_
    * スポットID

***

## ~~+setMediaUserID:~~ 
(__deprecated__)
メディアユーザIDを設定します。メディアユーザーIDを設定していない場合は、[成果のコールバックURLへの通知](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E3%82%A4%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%86%E3%82%A3%E3%83%96%E4%BB%98%E4%B8%8E%E3%82%92%E3%82%B3%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AFURL%E3%81%B8%E9%80%9A%E7%9F%A5%E3%81%99%E3%82%8B)を行いません。

このメソッドの代わりに[[こちら|AdstirVideoAds-Class-Reference#setmediauserid]]をご利用ください

```objc
+ (void)setMediaUserID:(NSString *)mediaUserID
```

### Parameters
* _mediaUserID_
    * メディアユーザID

***

## +mediaUserID
メディアユーザIDを取得します。
```objc
+ (NSString *)mediaUserID
```

### Returns
* _NSString *_
    * メディアユーザID

***

## +setTestModeEnabled:
テストモードの有効/無効を切り替えます。有効にする場合はYES、無効にする場合はNOを設定してください。デフォルトではテストモードは無効になっています。
```objc
+ (void)setTestModeEnabled:(BOOL)enabled;
```

### Parameters
* _enabled_
    * テストモードの有効/無効

***

## +testModeEnabled
テストモードの有効/無効を取得します。

```objc
+ (BOOL)testModeEnabled
```

### Returns
* _enabled_
    * テストモードの有効/無効

***

# Instance Methods
* [[-initWithMedia:spot:|AdstirVideoReward-Class-Reference#-initwithmediaspot]]
* [[-load|AdstirVideoReward-Class-Reference#-load]]
* [[-canShow|AdstirVideoReward-Class-Reference#-canshow]]
* [[-showFromViewController:|AdstirVideoReward-Class-Reference#-showfromviewcontroller]]

***

## -initWithMedia:spot:  
インスタンスの初期化を行います。[[+prepareWithMedia:spots:|AdstirVideoReward-Class-Reference#preparewithmediaspots]]で初期化したIDと別のIDは使用できません。
```objc
- (instancetype)initWithMedia:(NSString *)media spot:(NSUInteger)spot
```

### Parameters

* _media_
    * メディアID

* _spot_
    * スポットID


### Returns

* _instancetype_
    * 初期化済みのAdstirVideoRewardのインスタンス

***

## -load
広告の読み込みを行います。読み込み完了等の通知が必要な場合は[[AdstirVideoRewardDelegate|AdstirVideoRewardDelegate-Protocol-Reference]]を実装してください。


```objc
-　(void)load
```

***

## -canShow
広告が再生できる場合はYES、できない場合はNOを返します。

```objc
- (BOOL)canShow
```

### Returns

* _BOOL_
    * 再生の可否

***

## -showFromViewController:
広告の再生を行います。再生の開始等の通知が必要な場合は[[AdstirVideoRewardDelegate|AdstirVideoRewardDelegate-Protocol-Reference]]を実装してください。


```objc
- (void)showFromViewController:(UIViewController *)viewController
```

### Parameters

* _viewController_
    * 呼び出し元のViewController

***