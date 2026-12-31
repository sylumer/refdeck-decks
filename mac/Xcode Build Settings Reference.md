---
theme: default
version: 1.0
tags: [xcode, ios, macos, build, reference]
plugins: [com.thoughtasylum.callout]
---

# Xcode Build Settings Reference

The build settings and `xcodebuild` flags you look up over and over.

## Identity & versioning

| Setting                 | Key                         | Notes                                                                              |
| :---------------------- | :-------------------------- | :--------------------------------------------------------------------------------- |
| Bundle Identifier       | `PRODUCT_BUNDLE_IDENTIFIER` | Reverse-DNS app id, e.g. `com.thoughtasylum.refdeck` — feeds `CFBundleIdentifier`  |
| Marketing Version       | `MARKETING_VERSION`         | User-facing version string — feeds `CFBundleShortVersionString`                    |
| Current Project Version | `CURRENT_PROJECT_VERSION`   | Build number — feeds `CFBundleVersion`                                             |
| Product Name            | `PRODUCT_NAME`              | Output binary/bundle name, defaults to the target name                             |
| Swift Language Version  | `SWIFT_VERSION`             | e.g. `5.0`, `6.0` — which Swift language mode source in this target compiles under |

## Signing

| Setting                   | Key                              | Notes                                                                      |
| :------------------------ | :------------------------------- | :------------------------------------------------------------------------- |
| Code Signing Style        | `CODE_SIGN_STYLE`                | `Automatic` (Xcode manages profiles) or `Manual`                           |
| Code Signing Identity     | `CODE_SIGN_IDENTITY`             | e.g. `Apple Development`, `Apple Distribution`, or `-` for ad hoc/unsigned |
| Development Team          | `DEVELOPMENT_TEAM`               | Your Apple Developer Team ID                                               |
| Provisioning Profile      | `PROVISIONING_PROFILE_SPECIFIER` | Named profile to use under manual signing                                  |
| Code Signing Entitlements | `CODE_SIGN_ENTITLEMENTS`         | Path to the target's `.entitlements` file                                  |

{callout type="warning" title="Don't commit real signing identities"}
A `CODE_SIGN_IDENTITY`/`DEVELOPMENT_TEAM` hardcoded into a checked-in `.xcconfig` locks the project to one machine/account. Keep those in an untracked local `.xcconfig`, or leave signing on `Automatic` for anyone else who clones the project.
{/callout}

## Deployment target & platform

| Setting                 | Key                          | Notes                                                 |
| :---------------------- | :--------------------------- | :---------------------------------------------------- |
| iOS Deployment Target   | `IPHONEOS_DEPLOYMENT_TARGET` | Minimum iOS version supported                         |
| macOS Deployment Target | `MACOSX_DEPLOYMENT_TARGET`   | Minimum macOS version supported                       |
| Base SDK                | `SDKROOT`                    | Which SDK to build against, e.g. `macosx`, `iphoneos` |
| Supported Platforms     | `SUPPORTED_PLATFORMS`        | Platforms this target can build for                   |
| Architectures           | `ARCHS`                      | e.g. `arm64`, `$(ARCHS_STANDARD)`                     |

## Build configurations: Debug vs. Release

Every target builds under one of the project's **configurations** — `Debug` and `Release` exist by default, and custom ones (`Staging`, `Beta`, ...) can be added in the project editor. Each configuration can override any build setting independently.

| Setting                               | Debug default                                         | Release default           |
| :------------------------------------ | :---------------------------------------------------- | :------------------------ |
| `SWIFT_OPTIMIZATION_LEVEL`            | `-Onone` (no optimisation, best debugging)            | `-O` (optimise for speed) |
| `GCC_PREPROCESSOR_DEFINITIONS`        | includes `DEBUG=1`                                    | —                         |
| `SWIFT_ACTIVE_COMPILATION_CONDITIONS` | includes `DEBUG`                                      | —                         |
| `ENABLE_TESTABILITY`                  | `YES`                                                 | `NO`                      |
| `ONLY_ACTIVE_ARCH`                    | `YES` (build only the arch you're running on, faster) | `NO`                      |

Whole-module optimisation is a separate setting, `SWIFT_COMPILATION_MODE = wholemodule` (the default is `singlefile`, shown in Xcode as Incremental).

```swift
#if DEBUG
print("Debug build")
#endif
```

## xcconfig basics

An `.xcconfig` file is plain text: `KEY = value` per line, assigned to a target/project instead of edited in Xcode's UI — the format that lets build settings live in version control and get reviewed like code.

```ini
// Config/Release.xcconfig
SWIFT_VERSION = 5.0
CODE_SIGN_STYLE = Manual
DEVELOPMENT_TEAM = ABCDE12345
OTHER_SWIFT_FLAGS = $(inherited) -DEXTRA_FLAG
```

| Syntax                       | Does                                                                                              |
| :--------------------------- | :------------------------------------------------------------------------------------------------ |
| `KEY = value`                | Set a build setting                                                                               |
| `#include "Other.xcconfig"`  | Pull in another `.xcconfig` (relative path)                                                       |
| `$(inherited)`               | Keep whatever the setting was already set to (from the project or a base config) before appending |
| `// comment`                 | Line comment                                                                                      |
| `KEY[sdk=iphoneos*] = value` | Condition a setting on the SDK, config, or architecture                                           |

Assign an `.xcconfig` to a configuration under the project's Info tab (per target, per configuration) — it layers underneath the per-target settings in the project editor, which win over it.

## Common `xcodebuild` CLI flags

| Flag                          | Does                                                                                     |
| :---------------------------- | :--------------------------------------------------------------------------------------- |
| `-project NAME.xcodeproj`     | Build from a project file                                                                |
| `-workspace NAME.xcworkspace` | Build from a workspace instead (needed once CocoaPods/SwiftPM workspaces are involved)   |
| `-scheme NAME`                | Which scheme to build                                                                    |
| `-configuration NAME`         | `Debug`/`Release`/custom                                                                 |
| `-sdk SDK`                    | e.g. `iphonesimulator`, `macosx`                                                         |
| `-destination "..."`          | Target device/simulator, e.g. `-destination "platform=iOS Simulator,name=iPhone 18 Pro"` |
| `-derivedDataPath PATH`       | Redirect DerivedData output                                                              |
| `build`                       | Build action                                                                             |
| `clean`                       | Clean build artefacts                                                                    |
| `test`                        | Build-for-testing and run tests                                                          |
| `archive`                     | Build an `.xcarchive` for distribution                                                   |
| `-archivePath PATH`           | Where `archive` writes its output                                                        |
| `-showBuildSettings`          | Print the fully resolved build settings and exit                                         |
| `-list`                       | List a project's schemes/targets/configurations                                          |

```bash
xcodebuild -project RefDeck.xcodeproj -scheme RefDeck -configuration Release \
  -destination "generic/platform=macOS" archive -archivePath build/RefDeck.xcarchive
```

## Notes

- `ONLY_ACTIVE_ARCH = YES` in Debug is why a Debug build is fast to iterate on but a Release archive (which flips it to `NO`) takes noticeably longer — it's building every architecture, not just the one you're running.
- Command-line builds inherit whatever `.xcconfig`/project settings are checked in; there's no separate "CLI config" — `-showBuildSettings` is the fastest way to confirm what actually resolved for a given scheme/configuration/destination combination.
