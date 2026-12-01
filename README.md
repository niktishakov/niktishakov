### Hi, I'm Nik 👋

Lead mobile engineer with 8 years in **Flutter, React Native and Swift**. I build fintech apps and consumer apps, and contribute to Swift open source.

#### What I work on

- **Fintech**: trading, wallet and white-label banking apps, with real-time data and strong authentication.
- **Consumer apps**: apps in React Native + Expo with custom Swift native modules, and in Flutter.
- **Native iOS**: Pult, a SwiftUI smart-TV remote for 7 brands, with SSDP discovery and a unicast fallback.
- **Swift on Android**: measuring and reducing what Swift and Foundation cost in an Android app.

#### Open source

<img alt="Before and after: small app 65.9 → 17.8 MB, small app with static Swift 17.7 → 13.0 MB, main thread CPU 2.7 → 0.1 s" src="assets/results.svg" width="100%">

- **Small Android apps 73% smaller** (65.9 → 17.8 MB). Swift packages like Factory and Swinject loaded the whole Foundation library on Android and Linux. Now they use only its small core, FoundationEssentials.
  [Factory#391](https://github.com/hmlongco/Factory/pull/391) · [Swinject#595](https://github.com/Swinject/Swinject/pull/595) · [swift-metrics#251](https://github.com/apple/swift-metrics/pull/251) · [swift-nio-extras#331](https://github.com/apple/swift-nio-extras/pull/331) · [swift-foundation#2427](https://github.com/swiftlang/swift-foundation/pull/2427)
- **Static Swift works on Android.** Apps without the full Foundation failed to link or load when Swift was built into the app. With the fix, a small app is 27% smaller (17.7 → 13.0 MB). Swift's own libraries also stopped carrying private copies of the C++ runtime.
  [swift#94056](https://github.com/swiftlang/swift/pull/94056) ([6.4](https://github.com/swiftlang/swift/pull/94120)) · [swift#93374](https://github.com/swiftlang/swift/pull/93374) · [swift#93399](https://github.com/swiftlang/swift/pull/93399)
- **96% less CPU on the main thread** (2.7 → 0.1 s in 3 s). After the first main-queue job, swift-android-native kept the main thread of an Android app busy with nothing to do. Now it sleeps until there is work. A similar spin in libdispatch on socket errors is fixed too.
  [swift-android-native#37](https://github.com/swift-android-sdk/swift-android-native/pull/37) · [swift-corelibs-libdispatch#977](https://github.com/swiftlang/swift-corelibs-libdispatch/pull/977)

[All merged pull requests](https://github.com/pulls?q=author%3Aniktishakov+is%3Apr+is%3Amerged+-user%3Aniktishakov)

#### Tools

- [why-foundation](https://github.com/niktishakov/why-foundation): what pulls the full Foundation into a Swift build
- [swift-android-check](https://github.com/niktishakov/swift-android-check): Swift SDK for Android checks on 3 architectures

#### Writing

- [Swift on Android in 2026: I Measured a Hello World](https://medium.com/@nik.tishakov/swift-on-android-in-2026-i-measured-a-hello-world-heres-how-production-ready-it-really-is-d69a66573e48)
- [What's in the 34 MB of ICU data in lib_FoundationICU.so](https://forums.swift.org/t/whats-in-the-34-mb-of-icu-data-in-lib-foundationicu-so-and-what-can-be-removed/90098) (Swift Forums)
- [We shipped the bug inside its own fix](https://medium.com/@nik.tishakov/we-shipped-the-bug-inside-its-own-fix-d7080e78d68f)
- [Why does a Samsung TV reject an AirPlay video with error -11870?](https://medium.com/@nik.tishakov/why-does-a-samsung-tv-reject-an-airplay-video-with-error-11870-6488fca67729)

More on [Medium](https://medium.com/@nik.tishakov) · Connect on [LinkedIn](https://www.linkedin.com/in/niktishakov)
