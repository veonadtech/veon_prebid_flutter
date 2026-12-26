# CHANGELOG

# 0.7.3
## Changed
* Temporarily run Android stage on pushes to `test` while the manual workflow is being added to `main`; use the manual trigger after that rollout.
* Keep iOS stage disabled by default behind `RUN_IOS_STAGE=true`.
* Pin Flutter 3.44.2 in CI and E2E workflows until the Android Gradle dependencies can be upgraded.
* Backport Flutter's iOS simulator log stream fix in CI to prevent integration tests hanging while waiting for the Dart VM Service.
* Run native Android and iOS PR integration checks by default, with an explicit `SKIP_NATIVE_INTEGRATION=true` override.
* Run the PBS iOS UI test from its dedicated Xcode scheme and verify Lima/Colima downloads with SHA-256.

# 0.7.2
## Added
* Added GitHub Actions CI/CD pipeline

## Android SDK version upgraded to 0.5.4
### Fixed
* Fixed click logic some type of mraid.expand banners

### iOS
* Remove CocoaPods from the example app and use Swift Package Manager.

# 0.7.1
## Android SDK version upgraded to 0.5.3
### Fixed
* Fixed crash after activity not found external browser

# 0.7.0
## Android SDK version upgraded to 0.5.0
### Added
* Handle Prebid Server bid caching failures gracefully
* Expire ads respectively to the seatbid.bid.exp
* Custom targeting for GAM rendering API
* Support OpenRTB 2.6 EIDs in user.eids
* Third-party plugin renderers in adapters
* Multiformat banner ad unit in the rendering and mediation APIs

### Changed
* Next Gen compatibility
* Send ext.prebid.targeting flags as booleans, not strings
* Mute/unmute audio flow for video creative
* Enables video player click
* Auto interstitial dismissal
* Detect connection type through NetworkCapabilities on API 23+
* Read screen size from WindowMetrics on API 30+
* Fix COPPA flag sent as regs.ext.coppa instead of regs.coppa
* Fix banner load callbacks firing before creative attachment
* Fix interstitial controls misplaced after orientation changes
* Exoplayer examples
* Checks nullable bids for next gen custom targeting
* Bump up Yandex SDK ver to 8.6.0

### Fixed
* Fix close button missing on rewarded end card
* Fix CTA button missing in rewarded ads
* Stop installing the removed SDK tools package in CI
* Release the MRAID command queue on interstitial expand()
* Dispatch MRAID JS bridge calls to the main thread
* Fix controls misplaced in rewarded ads
* Bumps version to 3.4.0 by @mdanylov-sigma
* Remove legacy Travis CI setup
* fit the corrective WebView scale inside both axes and retry on layout

## iOS SDK version upgraded to 0.5.3

# 0.6.2
## Changed
* Interstitial container size is now derived from the bid response (`bid.w`/`bid.h`) instead of
* always filling the screen, capped so it never exceeds the display's size

# 0.6.1
### Changed
* Set minheightperc and minwidthperc equal 100% in the Demo app

# 0.6.0
## Android version upgraded to 0.4.2
### Added
* - Ad-request telemetry: GAM and Prebid ad requests now emit a `REQUESTED` (`SdkAdStatus.REQUESTED`)
  log event, complementing the existing post-response events. Prebid auction requests are logged from
  `BidLoader` (banner and interstitial, including auto-refresh; rewarded is excluded); GAM requests are
  logged from the legacy and Next-Gen multi-ad loaders and the GAM banner/interstitial event handlers
* Multi-loader support for the Next-Gen GMA SDK: `MultiBannerLoaderNextGenGAM` and
  `MultiInterstitialAdLoaderNextGenGAM` race Prebid and Google's Next-Gen GMA SDK by the configured
  priority order, mirroring the existing GAM/Prebid multi-loaders

### Fixed
* Update BannerView to log the specific exception message instead of a hardcoded string
* Banner multi-loader now promotes an already-loaded lower-priority SDK when a higher-priority
    one fails after it had loaded (previously the loaded ad could be silently dropped)

### Changed
* Extracted shared, SDK-agnostic base classes for the multi-ad loaders
  (`BaseMultiBannerLoader`, `BaseMultiInterstitialAdLoader` in `api/multiloadercommon`) and unified
  the banner/interstitial multi-loader listeners to remove duplication between the legacy and
  Next-Gen implementations

# 0.5.0
* Android version upgraded to 0.3.2
* Enables video player click for rewarded ads with clickthrough URL
* GAM ad is requested even if the Prebid SDK is not initialized

# 0.4.0
### Changed
* iOS dependencies migrated from CocoaPods to Swift Package Manager (CocoaPods fallback retained for legacy consumers)
* iOS source layout moved from `ios/Classes/` to `ios/setupad_prebid_flutter/Sources/setupad_prebid_flutter/`
* Plugin Swift entry-point renamed to `SetupadPrebidFlutterPlugin` and registered via `@objc` directly
* Flutter SDK constraint raised to `>=3.24.0` (required for Swift Package Manager support)
### Removed
* Objective-C shim (`SetupadPrebidFlutterPlugin.h/.m`) — plugin is now Swift-only on iOS

# 0.3.0
* Android SDK version updated to 0.3.0
* iOS SDK version updated to 0.1.0
* iOS minimum deployment target raised to 13.0
* Google-Mobile-Ads-SDK upgraded to 13.0.0 (iOS)
### Fixed
* Make NativeDataAsset len optional like iOS
* hb_cache_id_local is not added to targetingKeywords if adObject is null
* Fix bar layout params is null
* Fix Adm native wrapper parsing
* Exception during looking for cache
* Fix Unit tests
### Changed
* Send ifa_type for IFA
* Resume refreshing for Mediation banner
* Readable exceptions and useless logs
* ORTB config for ad unit level (Aligns with iOS implementation)
* Reusable rendering API banner (removes the destruction of Prebid WebView when it is detached
  from the screen. So now the Prebid banner can be used in the RecyclerView and can be reused
  many times to show the advertisement faster.)
* minSdkVersion upgraded to 23
* GAM SDK upgraded to 25.1.0

# 0.2.0
## Changed
* Android SDK version updated to 0.2.0
* iOS version updated to 0.0.5
## Added
* Added useExternalBrowser option (allows opening links in an external browser instead of WebView)

# 0.1.2
## Fixed
* Added necessary files for starting unit tests. Changed test of SDK initialization.
*  Set browser-like User-Agent for redirect request

# 0.1.1
## Changed
* Android SDK version updated to 0.1.1
## Fixed
* Race condition on logging bug fixed

# 0.0.9
## Changed
* Second fragment separator in URL fixed

# 0.0.8
## Fixed
* Fixed DeviceIP
## Changed
* Android SDK has been updated to ver 35
* Kotlin ver has been updated to ver 2.1.0
* Java ver has been updated to ver 17
* Prebid Android SDK ver has been updated to 0.0.7.9

# 0.0.7.5.3
## Changed
* Redirect bug fixed
* Interstitial Rendering method bug fixed

## 0.0.7.5.2
# Changed
* import VeonPrebidMobileGAMEventHandlers to PrebidMobileGAMEventHandlers in the iOS

## 0.0.7.5
# Added
* Added  MultiBanner method (waterfall with SDK priority list)

# Changed
* iOS version updated to 0.0.4

## 0.0.7.4
# Fixed
* Fixed bug with SDK Log
* Fixed bug with Guava
* Fixed bug with Listenable Future

## 0.0.7.3
# Added
* Added low/show/hide methods for Banner

# Changed
* The banner/interstitial does not refresh when displayed again if it was previously loaded successfully
* ExoPlayer migrated to Media3
* targetSdkVersion upgraded to 35

## 0.0.7.2
# Added
* Added  MultiInterstitial method (waterfall with SDK priority list)
* Added low/show/hide methods for Interstitial
* Added the config URL to the SDK initialization method to set the SDK priority and manage logging

# Fixed1
* Fixed bug with changing ver com.google.guava:listenablefuture

## 0.0.7.1
# Fixed
* Fixed bug with the ad is not shown in iOS. 

## 0.0.7
# Changed
* The widget sets the banner size only after the ad is loaded
* Android version updated to 0.0.7
* iOS version updated to 0.0.3

# Added
* added time refresh interval for custom banner's method

## 0.0.6
# Changed
* iOS-sdk version updated to 0.0.2

# Fixed
* iOS: fixed incorrect banner displaying. The iOS rendering method was replaced with separate GAM and Prebid methods

## 0.0.5
# Added
* Added callbacks

# Fixed
* fixed bug with time refresh interval
* fixed ios banner is not displayed for gam banner

## 0.0.4
# Changed
* android-sdk version updated to 0.0.5.1
* iOS: added leading-trailing padding for banners

## 0.0.3
# Changed
* android-sdk version updated to 0.0.4

## 0.0.2
# Changed
* compileSdkVersion is updated to 35
* jvmTarget is updated to Java 11
* Gradle is updated to 8.10.2
* Switched to Veon Android SDK v0.0.3.6
* iOS is enabled
* Google-Mobile-Ads-SDK is updated to 12.3.0
* iOS logs improved
* Updated README

# Added
* minPercSize added for interstitial
* added GAM for Interstitial
* video rewarded is added

## 0.0.1
* iOS is disabled


* Initial release
