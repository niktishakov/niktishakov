### Hi, I'm Nik 👋

Lead mobile engineer with 8 years in **Flutter, React Native and Swift**. I build fintech apps and consumer apps, and contribute to Swift open source.

#### What I work on

- **Fintech**: trading, wallet and white-label banking apps, with real-time data and strong authentication.
- **Consumer apps**: apps in React Native + Expo with custom Swift native modules, and in Flutter.
- **Native iOS**: Pult, a SwiftUI smart-TV remote for 7 brands, with SSDP discovery and a unicast fallback.
- **Swift on Android**: measuring and reducing what Swift and Foundation cost in an Android app.

#### Open source

**19 merged pull requests in 13 repositories**: swiftlang/swift, swift-foundation, swift-testing, libdispatch, apple/swift-metrics, apple/swift-nio-extras and more.

Top results:

- **Android app 65.9 → 17.8 MB**: [Factory#391](https://github.com/hmlongco/Factory/pull/391), [Swinject#595](https://github.com/Swinject/Swinject/pull/595) and [swift-metrics#251](https://github.com/apple/swift-metrics/pull/251) no longer pull the full Foundation and ICU on Linux and Android.
- **Main thread CPU 2.7 s → 0.1 s** over 3 s in an Android app: [swift-android-native#37](https://github.com/swift-android-sdk/swift-android-native/pull/37) stops a busy loop on the main queue.
- **APK 17.7 → 13.0 MB** with `--static-swift-stdlib`: [swift#94056](https://github.com/swiftlang/swift/pull/94056) ([6.4](https://github.com/swiftlang/swift/pull/94120)) links Dispatch statically.

<details>
<summary>All merged pull requests</summary>

**Swift on Android**

- [swift#94061](https://github.com/swiftlang/swift/pull/94061): build the Runtime module for Android, so `Backtrace.capture()` works in an app
- [swift#93399](https://github.com/swiftlang/swift/pull/93399): use the shared C++ runtime when cross-compiling the corelibs (`lib_FoundationICU.so` 734 KB smaller)
- [swift#93374](https://github.com/swiftlang/swift/pull/93374): don't link libc++abi statically into the Android runtime (`libswiftCore.so` 234 KB smaller)
- [swift#93743](https://github.com/swiftlang/swift/pull/93743): add `sys/system_properties.h` to the Android module
- [swift-corelibs-libdispatch#977](https://github.com/swiftlang/swift-corelibs-libdispatch/pull/977): handle `EPOLLERR` like `EPOLLHUP` on Linux and Android
- [github-workflows#327](https://github.com/swiftlang/github-workflows/pull/327): run every test runner in the Android emulator tests (swift-collections: 0 → 834 tests run)
- [swift-testing#2041](https://github.com/swiftlang/swift-testing/pull/2041): document how to run tests on an Android emulator
- [swift-android-examples#56](https://github.com/swiftlang/swift-android-examples/pull/56): test the examples with Swift 6.4 on Ubuntu 26.04

**Foundation**

- [swift-foundation#2360](https://github.com/swiftlang/swift-foundation/pull/2360): fix case-insensitive `range(of:)` for "ß" and "ﬁ" (200,000 random searches: 2,350 wrong ranges → 0)
- [swift-foundation#2427](https://github.com/swiftlang/swift-foundation/pull/2427): add `trimmingCharacters(in:)` and `components(separatedBy:)` to FoundationEssentials
- [swift-corelibs-foundation#5659](https://github.com/swiftlang/swift-corelibs-foundation/pull/5659): fix two tests that fail in GitHub Actions containers

**Less Foundation in packages**

- [swift-nio-extras#331](https://github.com/apple/swift-nio-extras/pull/331): remove an unused Foundation import from NIOCertificateHelpers

**Other**

- [widgetbook#2042](https://github.com/widgetbook/widgetbook/pull/2042): scroll to the selected node

</details>

#### Tools

- [why-foundation](https://github.com/niktishakov/why-foundation): what pulls the full Foundation into a Swift build
- [swift-android-check](https://github.com/niktishakov/swift-android-check): Swift SDK for Android checks on 3 architectures

#### Writing

- [Swift on Android in 2026: I Measured a Hello World](https://medium.com/@nik.tishakov/swift-on-android-in-2026-i-measured-a-hello-world-heres-how-production-ready-it-really-is-d69a66573e48)
- [What's in the 34 MB of ICU data in lib_FoundationICU.so](https://forums.swift.org/t/whats-in-the-34-mb-of-icu-data-in-lib-foundationicu-so-and-what-can-be-removed/90098) (Swift Forums)
- [We shipped the bug inside its own fix](https://medium.com/@nik.tishakov/we-shipped-the-bug-inside-its-own-fix-d7080e78d68f)
- [Why does a Samsung TV reject an AirPlay video with error -11870?](https://medium.com/@nik.tishakov/why-does-a-samsung-tv-reject-an-airplay-video-with-error-11870-6488fca67729)

More on [Medium](https://medium.com/@nik.tishakov) · Connect on [LinkedIn](https://www.linkedin.com/in/niktishakov)
