# Flutter Prebid plugin

## Testing and release process

Run adapter unit/widget tests with `flutter test`. The native bridge integration
test runs from `example` with
`flutter test integration_test/plugin_integration_test.dart -d <device-id>`.
CI pins Flutter 3.44.2 for unit, native integration, and E2E jobs while the
adapter's Android Gradle dependencies remain on their current versions.
The iOS CI job applies the upstream Flutter simulator log fix to that pinned
SDK so integration tests can reliably find the Dart VM Service.
Native integration jobs run for PRs by default. During the workflow rollout,
Android `stage` runs on pushes to `test`; after the workflow is available on
`main`, run it manually from Actions with branch `test`. iOS `stage-ios` remains
disabled unless `RUN_IOS_STAGE=true` is set.
Branch rules, CI checks, release candidates, and release tagging are
documented in [docs/ci-cd.md](docs/ci-cd.md).

## Prerequisites
* Flutter version at least `2.10.5`
### Android
* `minSdkVersion` at least `24`
* `compileSdkVersion` at least `33`
### iOS
* `iOS`: 11 or higher

## build.gradle
In your `build.gradle` file's add `maven { url 'https://jitpack.io' }` to the `repositories` block 
inside `allprojects`:
``` build.gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
        // ... other repositories
    }
}
```

## pubspec.yaml
In your `pubspec.yaml` file's dependencies include Prebid plugin for Flutter and run 'flutter pub get' command in the terminal.
```yaml
dependencies:
 setupad_prebid_flutter:
   git:
     url: git@github.com:veonadtech/veon_prebid_flutter.git
     ref: 0.2.0
```

## Adding app ID
After adding plugin to your project, the next step is to add Google Ad Manager app ID to the project.
### Android
Locate your `AndroidManifest.xml` file, then include the `<meta-data>` tag inside the `<application>` tag with your app ID.
```xml
<application>
   <meta-data
       android:name="com.google.android.gms.ads.APPLICATION_ID"
       android:value="ca-app-pub-################~##########"/>
   <!--...-->
</application>
```
### iOS
Open the iOS part of the Flutter app in Xcode.
Open `info.plist`:

Add ```GADApplicationIdentifier```:
Add the key ```GADApplicationIdentifier``` of type String.
In the String value, paste your Google Publisher ID. 
For example: ```<string>ca-app-pub-################~##########</string>```.
Replace ```ca-app-pub-################~##########``` with your actual Google Ad Manager app ID.

Add ```SKAdNetworkItems```:
Add the key ```SKAdNetworkItems``` of type Array.
Inside the array, add multiple items of type `Dictionary`.
Each dictionary item should contain the key `SKAdNetworkIdentifier` of type `String`.
Copy all the `SKAdNetworkIdentifier` values from the provided example and paste them into your `info.plist`.

## SDK initialization
Prebid Mobile initialization is only needed to be done once and it is recommended to initialize it as early as possible in your project.
To initialize it, first include this import in your Dart file:
```dart
import 'package:setupad_prebid_flutter/prebid_mobile.dart';
```

Then, add `initializeSDK()`method.
```dart
const PrebidMobile().initializeSDK(PREBID_HOST, CONFIG_HOST, ACCOUNT_ID, TIMEOUT, PBSDEBUG, EXTERNAL_BROWSER, INIT_LISTENER)
```
* `PREBID_HOST` is a prebid server host with protocol and path. example: `https://prebid.veonadx.com/openrtb2/auction`
* `CONFIG_HOST` is a path to the config file. Example:`https://dcdn.veonadx.com/sdk/uz.beeline.odp/config.json`
* `ACCOUNT_ID` is a placeholder for your Prebid account ID.
*  `TIMEOUT` is a parameter that sets how much time bidders have to submit their bids. It is important to choose a sufficient timeout - if it is too short, there is a chance to get less bids, and if it is too long, it can slow down ad loading and user might wait too long for the ads to appear.
* `PBSDEBUG` is a boolean type parameter, if it is set to `true`, it adds a debug flag ("test": 1) into Prebid auction request, which allows to display only test ads and see full Prebid auction response. If none of this is required, you can set it to false.
* `EXTERNAL_BROSER` is a boolean type parameter, when true, URLs are opened in an external browser. When false, a WebView is used.
* `INIT_LISTENER` this class implements the Veon Prebid SDK initialization callback interface _PrebidSdkListener()

# Ads integration
Currently this plugin supports two ad formats: banners and interstitial ads. When creating ad object, it is necessary to specify what ad type it is. Ad type can be written in lowercase ("banner"), uppercase ("BANNER") or capitalization ("Banner").

The first step in displaying ads is to import ads library:
```dart
import 'package:setupad_prebid_flutter/prebid_ads.dart';
```

## Banner
To display a banner, first you need to create a `PrebidAd` class object and then add it to your widget.
```dart
PrebidAd prebidBanner = const PrebidAd(
  adType: 'banner',
  configId: 'CONFIG_ID',
  adUnitId: 'AD_UNIT_ID',
  width: 300,
  height: 250,
  refreshInterval: 30,
);
//...
@override
  Widget build(BuildContext context) {
    //...
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children:[
            prebidAd, //your banner object added to the widget
            //..
         ],
        ),
      ),
    );
  }
```
`AD_UNIT_ID` and `CONFIG_ID` are placeholders for the ad unit ID and config ID parameters. The minimum refresh interval is 30 seconds, and the maximum is 120 seconds.

----
[Prebid Mobile SDK]: https://docs.prebid.org/prebid-mobile/prebid-mobile.html

----
[Prebid Mobile SDK]: https://docs.prebid.org/prebid-mobile/prebid-mobile.html
