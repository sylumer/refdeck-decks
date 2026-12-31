---
theme: default
version: 1.0
tags: [ios, macos, xcode, plist, reference]
plugins: [com.thoughtasylum.collapse]
---

# Info.plist Keys Reference

## Information Property List

App bundle identity, capabilities, and the privacy usage-description strings for iOS/macOS.

## Core identity

| Key                                  | Type          | Notes                                                                            |
| :----------------------------------- | :------------ | :------------------------------------------------------------------------------- |
| `CFBundleIdentifier`                 | String        | Reverse-DNS bundle id, e.g. `com.thoughtasylum.refdeck` — must be unique per app |
| `CFBundleName`                       | String        | Short internal name                                                              |
| `CFBundleDisplayName`                | String        | Name shown under the icon (can differ from `CFBundleName`)                       |
| `CFBundleVersion`                    | String        | Build number — must increase with every submitted build                          |
| `CFBundleShortVersionString`         | String        | User-facing marketing version, e.g. `2.3.1`                                      |
| `CFBundleExecutable`                 | String        | Name of the bundle's main executable file                                        |
| `CFBundlePackageType`                | String        | `APPL` for applications, `FMWK` for frameworks, `BNDL` for loadable bundles      |
| `CFBundleIconName` / `CFBundleIcons` | String / Dict | App icon asset name / icon set definition                                        |

## App Store & platform

| Key                                | Type   | Notes                                                                                                |
| :--------------------------------- | :----- | :--------------------------------------------------------------------------------------------------- |
| `LSApplicationCategoryType`        | String | Mac App Store category, e.g. `public.app-category.developer-tools`                                   |
| `LSMinimumSystemVersion`           | String | Minimum macOS version (macOS apps)                                                                   |
| `LSRequiresIPhoneOS`               | Bool   | `true` marks an iOS-only bundle (excludes it from Mac App Store as a Mac app)                        |
| `UIRequiredDeviceCapabilities`     | Array  | Hardware features the device must have to install the app, e.g. `arm64`, `camera-flash`, `gyroscope` |
| `UISupportedInterfaceOrientations` | Array  | Allowed orientations, e.g. `UIInterfaceOrientationPortrait`                                          |
| `UILaunchStoryboardName`           | String | Storyboard/launch screen shown while the app starts                                                  |
| `ITSAppUsesNonExemptEncryption`    | Bool   | Declares export-compliance encryption status for App Store submission                                |

## App Transport Security

`NSAppTransportSecurity` is a dictionary controlling whether the app can make insecure (non-HTTPS) network connections.

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>
    <key>NSExceptionDomains</key>
    <dict>
        <key>example.local</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

| Sub-key                              | Type | Notes                                                                         |
| :----------------------------------- | :--- | :---------------------------------------------------------------------------- |
| `NSAllowsArbitraryLoads`             | Bool | Disables ATS entirely (all HTTP allowed) — avoid; App Review scrutinises this |
| `NSExceptionDomains`                 | Dict | Per-domain exceptions instead of a blanket opt-out                            |
| `NSExceptionAllowsInsecureHTTPLoads` | Bool | Allow plain HTTP for one listed domain                                        |
| `NSAllowsLocalNetworking`            | Bool | Allow connections to local/private network hosts without a full exception     |

## Privacy usage descriptions

iOS/macOS refuse to grant access to a protected resource unless the app declares *why* in `Info.plist` — the string is what's shown in the system permission prompt. Missing the relevant key for an API you call is a common App Store rejection reason (and a runtime crash on iOS, not just a rejection).

| Key                                                                | Prompts for                                                   |
|:-------------------------------------------------------------------|:--------------------------------------------------------------|
| `NSCameraUsageDescription`                                         | Camera access                                                 |
| `NSMicrophoneUsageDescription`                                     | Microphone access                                             |
| `NSPhotoLibraryUsageDescription`                                   | Reading the photo library                                     |
| `NSPhotoLibraryAddUsageDescription`                                | Writing to the photo library only                             |
| `NSLocationWhenInUseUsageDescription`                              | Location while the app is in use                              |
| `NSLocationAlwaysAndWhenInUseUsageDescription`                     | Location in the background too                                |
| `NSContactsUsageDescription`                                       | Contacts access                                               |
| `NSCalendarsFullAccessUsageDescription`                            | Reading and writing calendar events (iOS 17 and later)        |
| `NSCalendarsWriteOnlyAccessUsageDescription`                       | Adding calendar events only (iOS 17 and later)                |
| `NSRemindersFullAccessUsageDescription`                            | Reminders access (iOS 17 and later)                           |
| `NSBluetoothAlwaysUsageDescription`                                | Bluetooth access                                              |
| `NSFaceIDUsageDescription`                                         | Face ID for authentication                                    |
| `NSUserTrackingUsageDescription`                                   | Cross-app/website tracking (App Tracking Transparency prompt) |
| `NSLocalNetworkUsageDescription`                                   | Discovering devices on the local network                      |
| `NSSpeechRecognitionUsageDescription`                              | Speech recognition                                            |
| `NSHealthShareUsageDescription` / `NSHealthUpdateUsageDescription` | Reading / writing HealthKit data                              |

{collapse label="Less common but still real: motion, media library, home automation"}
- `NSMotionUsageDescription` — accelerometer/motion data
- `NSAppleMusicUsageDescription` — Apple Music library access
- `NSHomeKitUsageDescription` — HomeKit accessory access
- `NSNearbyInteractionUsageDescription` — Nearby Interaction (U1/UWB) framework
- `NSSiriUsageDescription` — SiriKit integration
- `NSFileProviderDomainUsageDescription` — File Provider domain access

{/collapse}

## Notes

- Every `NS*UsageDescription` key's *value* must be a real, specific sentence — Apple's App Review rejects generic placeholder text like "This app needs your location."
- These keys land in `Info.plist` via a target's **Info** tab in Xcode (or the raw `.plist` source). Build settings are a separate mechanism, even though both belong to the same target.
