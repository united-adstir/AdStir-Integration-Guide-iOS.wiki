バナー広告を呼び出すためのクラスです。

# Properties
* [[intervalTime|AdstirMraidView-Class-Reference#intervaltime]]
* [[delegate|AdstirMraidView-Class-Reference#delegate]]
* [[media|AdstirMraidView-Class-Reference#media]]
* [[spot|AdstirMraidView-Class-Reference#spot]]
* [[autoloadEnabled|AdstirMraidView-Class-Reference#autoloadenabled]]

***

## intervalTime
広告のローテーション時間を設定します。  
デフォルトのローテーション時間は60秒で、最小のローテーション時間は30秒です。  
0を設定するとローテーションは無効になります。
```objc
@property (assign) NSUInteger  intervalTime;
```

***

## delegate
バナー広告のDelegateを設定してください。
AdstirMraidViewDelegateの詳細は[[こちら|AdstirMraidViewDelegate-Protocol-Reference#-adstirmraidviewwillleaveapplication]]をご覧ください。

```objc
@property (weak) id<AdstirMraidViewDelegate> delegate;
```

***


## media
メディアIDを設定します。

```objc
@property (nonatomic, copy, asadnonnull) NSString*  media;
```

***

## spot
枠Noを設定します。

```objc
@property (nonatomic, assign) NSUInteger spot;
```

***

## autoloadEnabled
YESを設定すると、AdstirMraidViewがWindowに追加される際に自動でバナー広告の読み込みが始まります。  
デフォルトではNOが設定されています。

```objc
@property (nonatomic, assign, getter=isAutoloadEnabled) BOOL autoloadEnabled;
```

***

# Class Methods
* [[+setTestModeEnabled:|AdstirMraidView-Class-Reference#settestmodeenabled]]
* [[+testModeEnabled|AdstirMraidView-Class-Reference#testmodeenabled]]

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

* [[-initWithAdSize:media:spot:|AdstirMraidView-Class-Reference#-initwithadsizemediaspot]]
* [[-initWithAdSize:origin:media:spot:|AdstirMraidView-Class-Reference#-initwithadsizeoriginmediaspot]]
* [[-start|AdstirMraidView-Class-Reference#-start]]
* [[-stop|AdstirMraidView-Class-Reference#-stop]]

***

## -initWithAdSize:media:spot:
親ビューの左上を起点として初期化を行います。  
広告サイズについては[[こちら|https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%BA%83%E5%91%8A%E3%82%B5%E3%82%A4%E3%82%BA]]をご覧ください。

```objc
- (instancetype)initWithAdSize:(AdstirAdSize)size media:(NSString *)media spot:(NSUInteger)spot
```

### Parameters
* _size_
    * 広告サイズ
* _media_
    * メディアID
* _spot_
    * スポットID

***

## -initWithAdSize:origin:media:spot:
親ビューに対する位置を指定して初期化を行います。  
広告サイズについては[[こちら|https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%BA%83%E5%91%8A%E3%82%B5%E3%82%A4%E3%82%BA]]をご覧ください。

```objc
- (instancetype)initWithAdSize:(AdstirAdSize)size origin:(CGPoint)origin media:(NSString *)media spot:(NSUInteger)spot
```

### Parameters
* _size_
    * 広告サイズ
* _origin_
    * 親ビューに対する位置
* _media_
    * メディアID
* _spot_
    * スポットID

***

## -start
バナー広告の読み込みを行います。
```objc
- (void)start
```

***

## -stop
バナー広告の読み込みを停止します。
```objc
- (void)stop
```

***