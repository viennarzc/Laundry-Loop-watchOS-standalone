# Laundry Loop next-release verification

## Release status — December 30, 2026

- App Store Connect reports version 1.1.0 **Ready for Sale**, with build 15 attached and processing state Valid. Automatic release after approval was selected.
- An independent public storefront lookup was unavailable during this check, so the visible version and territory availability have not been independently verified.
- The user reported that the app runs on their Apple Watch. Full device checks for notification delivery, haptics, widgets, and Siri/Shortcuts remain unverified.

The following sections record the November 12, 2026 development verification and outstanding follow-up; release-preparation details are historical.

## Verified

- The watchOS simulator Debug and Release configurations build with Xcode 27.2's watchOS 27.2 SDK.
- The 40 mm Apple Watch SE 3 simulator passed 20 unit tests, including reminder profiles, app/widget snapshot compatibility, the Overdue boundary, denied authorization, and the permission-prompt race. Eight UI-test executions passed for start, pause/resume, add time, completion actions, profile persistence, and denied-permission guidance.
- A SwiftData store created with the previous model migrated on macOS with its washer/dryer settings, reminder lead, haptics, and recent preset intact; the existing user received Persistent. The existing watch preview also retained its active washer and displayed Persistent.
- The watch app and widget simulator bundles contain privacy manifests declaring the UserDefaults reason CA92.1. Both manifests passed `plutil -lint`. The Release simulator build contains all five App Intents in its extracted metadata.
- A local watchOS device archive succeeded using Xcode because Bitrig does not support that device build destination. Its app and widget contain both privacy manifests and matching app-group entitlements, and `codesign --verify --deep --strict` passed outside the sandbox. The archive uses an Apple Development signing identity; it is not a distribution-signed export.
- The built-in watch simulator displayed the profile selector and the running rectangular Smart Stack widget. The widget model's Completed and Overdue transitions were exercised by unit tests.

## Historical release checklist and outstanding follow-up

- Build 15 superseded the earlier build 14 and is attached to the released 1.1.0 version.
- Verify notification delivery, haptics, authorization changes, and the completed/overdue transitions on an Apple Watch. Verify rectangular, circular, and inline widget families, including transitions while the app is closed.
- Run the five App Intents from supported Siri or Shortcuts entry points and confirm persistence, notifications, and widget updates. Metadata extraction alone does not verify runtime behavior.
- Interview 8–10 users and validate the Standard profile's 15-minute follow-up before treating its timing as research-backed.
- Run release smoke checks and verify TestFlight availability separately if needed.

## App Store Connect snapshot

- On November 12, 2026, the record matching the project's container identifier `me.vnnz.LaundryLoop` showed iOS version 1.0 as **Ready for Sale**, with build 12 attached. Build 12 is expired for TestFlight. This does not verify territory availability or the next candidate.
- A separate record, `me.vnnz.LaundryLoop.watchapp`, showed version 1.0 **Prepare for Submission** and no builds. It is a different bundle identifier; do not treat its status as the status of the matching container record.

The UserDefaults declaration follows [Apple's required-reason API guidance](https://developer.apple.com/documentation/bundleresources/app-privacy-configuration/nsprivacyaccessedapitypes/nsprivacyaccessedapitype).
