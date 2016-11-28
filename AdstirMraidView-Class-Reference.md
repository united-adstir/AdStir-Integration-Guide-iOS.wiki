バナー広告を呼び出すためのクラスです。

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
* [[-setAutoloadEnabled:|AdstirMraidView-Class-Reference#--setautoloadenabled]]

***

## -initWithAdSize:media:spot:
バナー広告の初期化を行います。  
広告サイズについては[[こちら|]]をご覧ください。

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

## -setAutoloadEnabled:

```objc
- (void)setAutoloadEnabled:(BOOL)autoloadEnabled
```

### Parameters
* _autoloadEnabled_
    * バナー広告の自動ロードの有効/無効


***
