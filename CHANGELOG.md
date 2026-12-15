# [Unreleased]

# [v0.11.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.11.0) - 15 Dec 2026

### Changed

- Updated Stripe iOS to 27.0.0 and Stripe Android to 24.1.0, aligned with Payments 0.87.0 in the example app.
- iOS: Requires Xcode 26.4 or later. `pod install` now enables the `Identity` package trait on the Stripe iOS Swift package, which StripeIdentity requires as of Stripe iOS 27.0.0.
- iOS: Simulator builds must be arm64 only. With the `Identity` trait, StripeIdentity links MediaPipe, which has no x86_64 simulator slice.
- Android: `minSdkVersion` is now 24 (previously 23) and `compileSdkVersion` must be 37 or higher (previously 36).
- Updated the example app to React Native 0.88.2 and refreshed development dependencies, fixing open Dependabot security alerts.

# [v0.10.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.10.0) - 14 Dec 2026

### Added

- Added a test mode toggle to the example app for creating test Verification Sessions with sample document and selfie images

### Fixed

- Aligned the example app's React and React Test Renderer versions to 19.2.3, matching the renderer bundled with React Native 0.84.1 and preventing a crash when starting verification

### Changed

- Resolve Stripe Identity on iOS through Swift Package Manager, including when used without Payments. Requires React Native 0.75+, CocoaPods 1.13+, and `use_frameworks! :linkage => :dynamic`.
- Updated `stripe-ios` to 26.16.0, requiring a Swift 6.1 or later toolchain. Remove `$StripeDisableSPM = true` and reinstall pods when migrating an existing app; see the [iOS setup instructions](./README.md#ios).
- Updated `stripe-android` to 23.25.1
- Raised the minimum iOS deployment target to 15.0 to match `StripeIdentity` 26.16.0
- Raised the example app iOS deployment target to 15.1
- Updated the example app to React Native 0.84.1
- Updated the example app to `stripe-react-native` 0.85.0, aligning both SDKs on Stripe iOS 26.16.0 for apps that use Payments and Identity together.
- Updated `react-native-safe-area-context` to 5.11.1
- Configured the example app to use dynamic frameworks for Stripe's Swift Package Manager integration
- Updated the iOS pod integration for React Native's prebuilt core framework
- Refreshed root and example JS lockfiles to include newer transitive dependency versions

# [v0.9.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.9.0) - 16 Jun 2026

### Changed

- Updated `stripe-ios` to 25.15.0
- Updated `stripe-android` to 23.9.+
- Updated compatibility with `stripe-react-native` [0.66.0](https://github.com/stripe/stripe-react-native/releases/tag/v0.66.0) if your app uses both SDKs
- Refreshed root and example JS lockfiles to include newer transitive dependency versions

# [v0.8.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.8.0) - 30 Apr 2026

### Changed

- Updated `stripe-ios` to 25.12.0
- Updated `stripe-android` to 23.6.+
- Updated compatibility with `stripe-react-native` [0.65.0](https://github.com/stripe/stripe-react-native/releases/tag/v0.65.0) if your app uses both SDKs


# [v0.7.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.7.0) - 21 Apr 2026

### Changed

- Added new example app
- Updated `stripe-ios` to 25.11.0
- Updated `stripe-android` to 23.4.+
- Updated Android Kotlin to 2.2.21 and default Android compile / target SDK to 36
- Updated JavaScript tooling dependencies in the library workspace (`eslint` to `^8`, `@react-native-community/eslint-config` to `^3.2.0`)
- Refreshed root and example JS lockfiles to include newer transitive dependency versions
> Note: This version is compatible with `stripe-react-native` [0.64.0](https://github.com/stripe/stripe-react-native/releases/tag/v0.64.0) if your app uses both SDKs

# [v0.4.1](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.4.1) - 21 Nov 2025

### Changed

- Updated `stripe-ios` to 25.0.0
- Updated `stripe-android` to 22.0.+

> Note: This version is compatible with `stripe-react-native` [0.57.0](https://github.com/stripe/stripe-react-native/releases/tag/v0.57.0) if your app uses both SDKs

# [v0.4.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.4.0) - 17 Jun 2025

### Changed

- Updated `stripe-ios` to 24.24.4
- Updated `stripe-android` to 21.28.+

> Note: This version is compatible with `stripe-react-native` [0.55.0](https://github.com/stripe/stripe-react-native/releases/tag/v0.55.0) if your app uses both SDKs

# [v0.3.8](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.8) - 17 Jun 2025

### Changed

- Updated `stripe-ios` to 24.15.\*

# [v0.3.7](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.7) - 6 May 2025

### Changed

- Updated `stripe-ios` to 24.13.1

# [v0.3.6](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.6) - 6 May 2025

### Changed

- Updated `stripe-ios` to 24.13.0

# [v0.3.5](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.4) - 5 May 2025

### Changed

- Updated `stripe-ios` to 24.12.1
- [Fixed] Fixed an issue where identity verification may fail due to stale model cache.

# [v0.3.4](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.4) - 29 Apr 2025

### Changed

- Updated `stripe-ios` to 24.12.\*

<a name="v0.3.3">

# [v0.3.3](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.3) - 28 Apr 2025

### Changed

- Updated `stripe-ios` to 24.11.\*

<a name="v0.3.2">

# [v0.3.2](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.2) - 25 Apr 2025

### Changed

- Updated `stripe-ios` to 24.10.\*

<a name="v0.3.1">

# [v0.3.1](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.1) - 28 Mar 2025

### Changed

- Updated `stripe-ios` to 24.9.\*

<a name="v0.3.0">

# [v0.3.0](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.3.0) - 24 Mar 2025

### Changed

- Updated `stripe-ios` to 24.8.\*

<a name="v0.2.18"></a>

# [v0.2.18](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.2.18) - 11 Mar 2025

### Changed

- Replaced unreliable boost dependency url

<a name="v0.2.17"></a>

# [v0.2.17](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.2.17) - 10 Mar 2025

### Changed

- Updated `stripe-ios` to 24.7.\*

<a name="v0.2.16"></a>

# [v0.2.16](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.2.16) - 24 Jan 2025

### Changed

- Updated `stripe-ios` to 24.4.\*

<a name="v0.2.14"></a>

# [v0.2.14](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.2.14) - 02 December 2024

### Changed

- Updated `stripe-ios` to 24.1.\*
- Updated `stripe-android` to 20.52.\*

<a name="v0.2.13"></a>

# [v0.2.13](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.2.13) - 19 July 2024

### Changed

- Updated `stripe-ios` to 23.28.\*
- Updated `stripe-android` to 20.48.\*

<a name="v0.1.8"></a>

# [v0.1.8](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.8) - 15 May 2023

### Changed

- Update Android to 20.25.+ and iOS to 23.8.+

[Changes][v0.1.8]

<a name="v0.1.7"></a>

# [v0.1.7](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.7) - 03 May 2023

<!-- Please group the following commits into one of the sections below. -->
<!-- Remove empty sections when done. -->

> Note: This version is compatible with `stripe-react-native` [0.27.1](https://github.com/stripe/stripe-react-native/releases/tag/v0.27.1) if your app uses both SDKs

### New features

- Support test mode in iOS and Android

[Changes][v0.1.7]

<a name="v0.1.6"></a>

# [v0.1.6](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.6) - 27 Apr 2023

[Changes][v0.1.6]

<a name="v0.1.5"></a>

# [v0.1.5](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.5) - 25 Mar 2023

Bump up iOS native SDK version to `~> 23.5.0`

[Changes][v0.1.5]

<a name="v0.1.4"></a>

# [v0.1.4](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.4) - 09 Mar 2023

- Support [ID](https://stripe.com/docs/identity/verification-checks?type=id-number) & [Address](https://stripe.com/docs/identity/verification-checks?type=address) verification.
- Use latest native iOS SDK from version 23.4.2
- Update Android Kotlin version to 1.8.0 and agp to 7.2.2

[Changes][v0.1.4]

<a name="v0.1.2"></a>

# [v0.1.2](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.2) - 13 Jan 2023

Use latest native iOS SDK from version 23.3.0

### Fixes

[96](https://github.com/stripe/stripe-identity-react-native/pull/96) use the latest native iOS

[Changes][v0.1.2]

<a name="v0.1.1"></a>

# [v0.1.1](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.1) - 14 Sep 2022

Fixing an Android bug when StripeIdentityReactNativeModule is registered but not used.

### Fixes

[88](https://https://github.com/stripe/stripe-identity-react-native/pull/88) Null check encapsulated fragment for StripeIdentityReactNativeModule for Android

[Changes][v0.1.1]

<a name="v0.1.0"></a>

# [Initial release stripe-identity-react-native (v0.1.0)](https://github.com/stripe/stripe-identity-react-native/releases/tag/v0.1.0) - 19 Apr 2022

Initial release for version `v0.1.0`

[Changes][v0.1.0]

[v0.1.8]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.7...v0.1.8
[v0.1.7]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.6...v0.1.7
[v0.1.6]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.5...v0.1.6
[v0.1.5]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.4...v0.1.5
[v0.1.4]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.2...v0.1.4
[v0.1.2]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.1...v0.1.2
[v0.1.1]: https://github.com/stripe/stripe-identity-react-native/compare/v0.1.0...v0.1.1
[v0.1.0]: https://github.com/stripe/stripe-identity-react-native/tree/v0.1.0
