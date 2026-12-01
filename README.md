### Hi, I'm Nik 👋

Lead mobile engineer with 8 years in **Flutter, React Native and Swift**. I build fintech apps and consumer apps, and contribute to Swift open source.

#### What I work on

- **Fintech**: trading, wallet and white-label banking apps, with real-time data and strong authentication.
- **Consumer apps**: apps in React Native + Expo with custom Swift native modules, and in Flutter.
- **Native iOS**: Pult, a SwiftUI smart-TV remote for 7 brands, with SSDP discovery and a unicast fallback.
- **Swift on Android**: measuring and reducing what Swift and Foundation cost in an Android app.

#### Open source

**Swift on Android**

- [swift-android-examples#56](https://github.com/swiftlang/swift-android-examples/pull/56): test the examples with Swift 6.4 on Ubuntu 26.04
- [swift#94056](https://github.com/swiftlang/swift/pull/94056) ([6.4](https://github.com/swiftlang/swift/pull/94120)): link Dispatch with `-static-stdlib` (APK 17.7 → 13.0 MB)
- [swift#93399](https://github.com/swiftlang/swift/pull/93399): use the shared C++ runtime when cross-compiling the corelibs
- [swift#93743](https://github.com/swiftlang/swift/pull/93743): add `sys/system_properties.h` to the Android module
- [github-workflows#327](https://github.com/swiftlang/github-workflows/pull/327): run every test runner in the Android emulator tests
- [swift#93374](https://github.com/swiftlang/swift/pull/93374): don't link libc++abi statically into the Android runtime
- [swift#94061](https://github.com/swiftlang/swift/pull/94061): build the Runtime module for Android
- [swift-corelibs-libdispatch#977](https://github.com/swiftlang/swift-corelibs-libdispatch/pull/977): handle EPOLLERR like EPOLLHUP on Linux and Android
- [swift-android-native#37](https://github.com/swift-android-sdk/swift-android-native/pull/37): read the main queue eventfd before draining it
- [swift-testing#2041](https://github.com/swiftlang/swift-testing/pull/2041): document how to run tests on an Android emulator

**Foundation**

- [swift-foundation#2427](https://github.com/swiftlang/swift-foundation/pull/2427): add `trimmingCharacters(in:)` and `components(separatedBy:)` to FoundationEssentials
- [swift-corelibs-foundation#5659](https://github.com/swiftlang/swift-corelibs-foundation/pull/5659): fix two tests that fail in GitHub Actions containers
- [swift-foundation#2360](https://github.com/swiftlang/swift-foundation/pull/2360): fix case-insensitive `range(of:)` for "ß" and "ﬁ"

**Less Foundation in packages**

- [Swinject#595](https://github.com/Swinject/Swinject/pull/595): use FoundationEssentials when available
- [Factory#391](https://github.com/hmlongco/Factory/pull/391): use FoundationEssentials on Linux and Android
- [swift-nio-extras#331](https://github.com/apple/swift-nio-extras/pull/331): remove an unused Foundation import from NIOCertificateHelpers
- [swift-metrics#251](https://github.com/apple/swift-metrics/pull/251): use FoundationEssentials in MetricsTestKit

**Other**

- [widgetbook#2042](https://github.com/widgetbook/widgetbook/pull/2042): scroll to the selected node

#### Tools

- [why-foundation](https://github.com/niktishakov/why-foundation): what pulls the full Foundation into a Swift build
- [swift-android-check](https://github.com/niktishakov/swift-android-check): Swift SDK for Android checks on 3 architectures

#### Writing

- [Swift on Android in 2026: I Measured a Hello World](https://medium.com/@nik.tishakov/swift-on-android-in-2026-i-measured-a-hello-world-heres-how-production-ready-it-really-is-d69a66573e48)
- [What's in the 34 MB of ICU data in lib_FoundationICU.so](https://forums.swift.org/t/whats-in-the-34-mb-of-icu-data-in-lib-foundationicu-so-and-what-can-be-removed/90098) (Swift Forums)
- [We shipped the bug inside its own fix](https://medium.com/@nik.tishakov/we-shipped-the-bug-inside-its-own-fix-d7080e78d68f)
- [Why does a Samsung TV reject an AirPlay video with error -11870?](https://medium.com/@nik.tishakov/why-does-a-samsung-tv-reject-an-airplay-video-with-error-11870-6488fca67729)

More on [Medium](https://medium.com/@nik.tishakov) · Connect on [LinkedIn](https://www.linkedin.com/in/niktishakov)
