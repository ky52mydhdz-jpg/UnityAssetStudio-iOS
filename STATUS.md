# STATUS — Unity Asset Studio (iOS)

## Current version
1.0.0 — initial SwiftUI implementation, 29 source files, zero third-party dependencies.

## What shipped this round
- Xcode project (target `UnityAssetStudio`, bundle id `com.zaka.unityassetstudio`,
  iOS 16.0, shared scheme `UnityAssetStudio`).
- Readers: text dump, JSON dump, `ZAKD` container, UnityFS archive.
- Object list with `BaseBoneMale_Mesh` / `BaseBoneFemale_Mesh` pinned and highlighted.
- bindPoses matrix editor (e00…e33), Apply edition, revert, copy.
- Export dump (.txt/.json), import dump (.txt/.json) with merge by object name + pose index.
- Save copy with No compression / LZ4 / LZ4HC / LZMA, for both dumps and archives.

## Verified
- `project.pbxproj`: all 81 object ids resolve, 29 sources in the build phase, groups balanced.
- LZ4 block codec: algorithm validated against a reference decoder — 8 payload shapes ×
  search depth 1 and 48, all round-trip; reference-compressed blocks (default and
  high-compression modes) decode correctly.
- `.zakdump` container layout round-trips for all four compression choices.
- Swift sources: no unbalanced braces/parens/brackets.

## Not verified
- No Swift toolchain and no macOS in the build environment, so the project was **not**
  compiled. First build on Xcode/GitHub Actions is the real compile check.
- No device test: the app has never been run on iOS hardware.

## Known follow-ups
- Add `Assets.xcassets` + app icon (currently absent, builds fine, App Store would reject).
- If dumps carry no `offset=` annotations, binary write-back is skipped by design.
