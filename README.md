
## Install with CocoaPods

For Ozone SDK 3.4.1 and later, install directly from the SDK repository. The
release tag contains both the SDK code and `PrebidMobile.podspec`.

```ruby
platform :ios, '15.0'
use_frameworks!

target 'YourApp' do
  pod 'PrebidMobile',
      :git => 'https://github.com/ozone-project/inapp-sdk-ios-code.git',
      :tag => 'ozone-3.4.1'
end
```

Run `pod install`. If upgrading an app already locked to a previous Prebid
version, use `pod update PrebidMobile` to update that dependency. Continue to use
`import PrebidMobile` in Swift.

The separate `inapp-sdk-ios-podspec` repository ends at 3.0.2. If your existing
Prebid entry uses its `:source` URL, replace that entry with the Git dependency
above. Keep the app's other dependencies in its Podfile.

## Manual framework integration

Contact us for a framework build you can manually import into your project (Universal Binary)

## Changes in this version

- Ported the Ozone changes from the 3.0.2 fork to Prebid Mobile 3.4.1.

## Code changes required compared to v2.2.0

- See the 'Ozoner' app code for code changes
- Specific changes:
```
- change how you set the auction endpoint:
  Old (2.2.0): - Prebid.shared.setCustomPrebidServer(url: AppDelegate.ozoneEndpoint)
  New (3.0.2): - set the server url when you call initializeSDK


- No need for this now: Prebid.shared.prebidServerHost = PrebidHost.Custom

- PBMLocationManager has been renamed to LocationManager

- (Recommendation) Add a function to cater for CLAuthorizationStatus() being deprecated:

  func getLocationStatus() -> CLAuthorizationStatus {

        let locStatus: CLAuthorizationStatus

        if #available(iOS 14.0, *) {
            // iOS 14 and above: use instance property
            locStatus = CLLocationManager().authorizationStatus
        } else {
            // iOS < 14: use class method
            locStatus = CLLocationManager.authorizationStatus()
        }

        return locStatus;
  }


```

## Other changes

- Google-Mobile-Ads-SDK - version 12 was a major update with breaking changes. Fortunately XCode will suggest fixes, and you should accept them; they're basically package & file name changes. Or you can continue to use V11.x
