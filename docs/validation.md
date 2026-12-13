# HowLongToBeatSwift: Validation guide

## First checks

Use sanitized fixture responses for empty results, schema change, throttling and cancellation; no live dependency in unit tests.

- Run `swift test` for declared package tests on a compatible toolchain; this does not verify an app target.
- Repository workflows: [swift.yml](../.github/workflows/swift.yml).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
