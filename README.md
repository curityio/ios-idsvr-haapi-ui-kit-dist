# IdsvrHaapiUIKit

[![Quality](https://img.shields.io/badge/quality-production-green)](https://curity.io/resources/code-examples/status/)
[![Availability](https://img.shields.io/badge/availability-binary-blue)](https://curity.io/resources/code-examples/status/)

This distribution provides the iOS Hypermedia Authentication API (HAAPI) UI KIT for the Curity Identity Server. This SDK allows iOS developers to integrate this API into their applications for smarter, simpler login using native UI widgets. It allows for any login method supported by the Curity Identity Server, and strictly follows the principle of REST. The SDK is meant to make the security aspects of consuming this API easier.

For information about the license of this software, refer to [legal.md](legal.md).

## Installation

Swift Package Manager is the recommended installation method. CocoaPods installs from the release tags of this repository.

### Swift Package Manager

Add the package to the dependencies in `Package.swift`, and the product to the target's dependencies:

``` swift
dependencies: [
    .package(url: "https://github.com/curityio/ios-idsvr-haapi-ui-kit-dist", from: "5.8.0")
]
// ... and in the target's dependencies:
.product(name: "IdsvrHaapiUIKit", package: "ios-idsvr-haapi-ui-kit-dist")
```

In an Xcode project, add the package with **File > Add Package Dependencies**, using the rule **Up to Next Major Version** from 5.8.0.

### CocoaPods

Add the pod to the `Podfile`, installed from a release tag of this repository:

``` ruby
platform :ios, '15.0'
use_frameworks!

target '<Your Target Name>' do
    pod 'IdsvrHaapiUIKit', :git => 'https://github.com/curityio/ios-idsvr-haapi-ui-kit-dist.git', :tag => '<version>'
end
```

Replace `<version>` with a release tag from the [tags page](https://github.com/curityio/ios-idsvr-haapi-ui-kit-dist/tags), then run `pod install`. More documentation on using CocoaPods is found [here](https://cocoapods.org).

The CocoaPods trunk stops at 5.8.0, so a pod declared without `:git` never installs a newer release. A tag pins one exact version, and `pod outdated` does not report new releases: update the tag by hand.

## HaapiUI Previewer (experimental)

The HaapiUI Previewer renders themed HAAPI screens and component galleries in Xcode Previews, so you
can iterate on your `Theme.plist` without running a full authentication flow. It ships as Swift
source (the `HaapiUIPreviewer/` folder in this repository) that your own project compiles: your
**Debug** builds get the previewer, and your **Release** builds compile it to an empty module — no
previewer code ever ships in your app. Wrap all previewer usage in `#if DEBUG`.

### Swift Package Manager

Declare **both** products on your app target — the SDK and the previewer:

``` swift
.product(name: "IdsvrHaapiUIKit", package: "ios-idsvr-haapi-ui-kit-dist"),
.product(name: "IdsvrHaapiUIKitPreviewer", package: "ios-idsvr-haapi-ui-kit-dist"),
```

Declaring only `IdsvrHaapiUIKitPreviewer` also works (it depends on the SDK), but declaring both is
the recommended, explicit form.

### CocoaPods

``` ruby
pod 'IdsvrHaapiUIKit', :git => 'https://github.com/curityio/ios-idsvr-haapi-ui-kit-dist.git', :tag => '<version>'
pod 'IdsvrHaapiUIKitPreviewer', :git => 'https://github.com/curityio/ios-idsvr-haapi-ui-kit-dist.git', :tag => '<version>'
```

Declare both pods from the same tag: the previewer pod is pinned to the exact `IdsvrHaapiUIKit`
version it shipped with, and the CocoaPods trunk has no release after 5.8.0. Do **not** scope the pods to
specific build configurations (`:configurations => ['Debug']`) — the previewer is already empty in
Release builds, and configuration scoping can break your Release link.

### Manual integration

Copy the `HaapiUIPreviewer/` folder from this repository into your app target, next to the manually
embedded `IdsvrHaapiUIKit.xcframework`. Always copy the folder from the same release tag as the
framework.

See the developer documentation for the full previewer API (screen previews, component galleries,
WebAuthn variants, flow-container embedding, custom JSON, and diagnostics).
