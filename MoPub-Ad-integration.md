## Supported OS version

iOS 8.0 or later.

## Setup

Before MoPub Ad integration, please contact your account manager or contact from [Contact Form](https://ad-stir.com/contact).

## Add MoPub SDK to project

### v2.13.5 or later
1. Drag & drop `AmazonAds.framework`、`libAdstirAdsMediationAdapter-MoPub.a`、`MoPub.bundle` to project.
1. Check `Copy items if needed`.
1. Select target from `Add to targets` box.
1. Press `Finish`.

### v2.14.0 or higher
1. Drag & drop `AmazonAds.framework`、`libAdstirAdsMediationAdapter-MoPub.a`、`MoPubSDKFramework.framework` to project.
1. Check `Copy items if needed`.
1. Select target from `Add to targets` box.
1. Press `Finish`.
1. Add MoPubSDKFramework.framework to the target's Embedded Binaries section of the General tab.

## Build setting

1. Open project file.
1. Slect target using MoPub ad.
1. Select `Build Target` tab.
1. Enter `Other Linker Flags` to search box.
1. Add `-ObjC` to `Other Linker Flags`.
1. Repeat these process for other target if needed.

## Dependency Framework/Library

Name|Required
----|----
CoreGraphics.framework|Required
CoreLocation.framework|Optional
MediaPlayer.framework|Required
StoreKit.framework|Required
Webkit.framework|Optional

If you add `CoreLocation.framework`, SDK does not send location with out end user permission.
