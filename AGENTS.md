# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This is the public binary-distribution repo for the Tenjin iOS SDK. It holds no SDK source: `TenjinSDK.xcframework` and the release files are built elsewhere by Tenjin's release process and committed here. Customers consume it through CocoaPods (`pod 'TenjinSDK'`, from `TenjinSDK.podspec`), Swift Package Manager (`Package.swift`, also mirrored in `tenjin/tenjin-ios-spm`), and manual download from GitHub Releases. `README.md` is the customer-facing integration guide.

## Commands

- `pod lib lint TenjinSDK.podspec --quick`: validates podspec metadata without building. Use this for podspec edits.
- `pod lib lint TenjinSDK.podspec --allow-warnings`: full validation, which builds a test app. It fails on any Xcode whose minimum iOS deployment target is above `s.platform` ("IPHONEOS_DEPLOYMENT_TARGET is set to 12.0, but the range of supported deployment target versions is ..."). That is a local toolchain limit, not a podspec bug. CI runs the same validation inside `pod trunk push` on `macos-latest`.
- `pod ipc spec TenjinSDK.podspec`: prints the resolved spec as JSON, to check `version` and `source.tag`.
- `swift package dump-package`: validates `Package.swift`. It creates an untracked `.build/` (only `.DS_Store` is gitignored), so delete it afterwards.
- `swift build` and `xcodebuild` on this package are not meaningful: it is binary-only, iOS-only and declares no `platforms:`, and `xcodebuild` reports "Supported platforms ... is empty". To check that the SDK actually works, integrate it in an iOS app and run it on a simulator or device.
- List the public Objective-C API that README samples must match: `grep -hE '^[+-] ?\(' TenjinSDK.h`. Swift-visible API: grep `public` in `TenjinSDK.xcframework/ios-arm64/TenjinSDK.framework/Modules/TenjinSDK.swiftmodule/*.swiftinterface` (this includes internal classes; document only what the README already presents).
- Check that the xcframework matches the SPM mirror for the same release by running this in both checkouts and comparing: `find TenjinSDK.xcframework -type f -print0 | sort -z | xargs -0 shasum | shasum`.

## Where things live

- `TenjinSDK.xcframework/`: release artifact with `ios-arm64` and `ios-arm64_x86_64-simulator` slices, dSYMs, and the shipped privacy manifest `PrivacyInfo.xcprivacy`. Never hand-edit it.
  - `Headers/` is the public API: `TenjinSDK.h`, the `TenjinSDK+<Network>ILRD.h` categories and the generated `TenjinSDK-Swift.h`.
  - `PrivateHeaders/` and the `TenjinSDK.Private` module in `module.modulemap` are internal. Never document or reference them.
- Root `TenjinSDK.h`: the framework's `TenjinSDK.h` with the ILRD category headers appended and the release version on its `Version` comment line. CocoaPods compiles it (`s.source_files = "*.{h,m}"`) and it is attached to each GitHub Release.
- `RELEASE_NOTES.md`: version history, oldest first. New entries are appended at the bottom.
- `SUBSCRIPTIONS_TRACKING.md`: customer guide linked from the README "Subscription Tracking" section. `assets/` holds images referenced by the README.

## Architecture

- **CocoaPods:** `s.source` is this git repo at tag `s.version`. The pod vendors `TenjinSDK.xcframework` and also sets:
  - system frameworks AdSupport, AppTrackingTransparency and StoreKit, with AdServices weak-linked;
  - `s.xcconfig` linker flags, which apply to every pod customer.
- **SPM:** `.binaryTarget(path: "./TenjinSDK.xcframework")` is a local path, so there is no `url` or `checksum` to maintain. SPM resolves a git tag and uses the committed framework. `Package.swift` must stay identical to the one in `tenjin/tenjin-ios-spm`. `swift-tools-version:5.3` is the minimum that supports `binaryTarget`, and raising it raises the minimum Xcode for SPM customers.
- **GitHub Release:** `.github/workflows/release.yml` zips the xcframework and attaches it together with the root `TenjinSDK.h`. The README "Download the latest SDK release" step points here.
- **Version strings:** don't take the SDK version from the framework. `Headers/TenjinSDK.h` carries a placeholder version and the framework `Info.plist`'s `CFBundleShortVersionString` is not the release version. The release version is `s.version`.

## Adding or changing a public API method

API changes are not made here: the SDK is built elsewhere and arrives as a new xcframework in a release PR. What is legitimately edited here: `README.md`, `SUBSCRIPTIONS_TRACKING.md`, `assets/`, podspec metadata (summary, description, homepage) and `.github/`. To document an API that already shipped:

1. Confirm the exact selector or Swift signature in `TenjinSDK.xcframework/*/TenjinSDK.framework/Headers/` (or the `.swiftinterface`). Only document what is in public headers and already presented as customer API. Don't pick up internal-looking classes from `TenjinSDK-Swift.h`.
2. Add or modify the README section with an explicit `<a id="..."></a>` anchor. Add a Table of contents entry using a numbered reference link, and add the matching `[N]: #anchor` definition at the bottom of the README, using the next unused number.
3. Keep the Objective-C and Swift samples consistent with each other. Use `<SDK_KEY>` placeholders, never real keys.
4. If the change touches subscriptions, update `SUBSCRIPTIONS_TRACKING.md` as well.
5. Cross-platform features are documented in `tenjin/tenjin-android-sdk`'s README in parallel (e.g. App-Open Deeplink was documented in both READMEs), so mirror the change there when it applies. The LLM guide linked in the README ("Integrate with an AI assistant") may also need the same change.

## Conventions

- README style: H1 per feature area, HTML anchors, numbered reference-style links, fenced `objectivec`/`swift` blocks, GitHub `> [!NOTE]`/`> [!WARNING]` callouts.
- The README's SPM step points at this repo on purpose; don't change it to `tenjin-ios-spm`.
- Don't hard-code SDK versions in README prose beyond the existing historical notes. Customers get the version from Releases and CocoaPods.

## Gotchas

- **Merges that touch release paths trigger a release.** `release.yml` runs on any push to `master` that touches `TenjinSDK.xcframework/**`, `TenjinSDK.h` or `TenjinSDK.podspec`.
  - With an unchanged version it fails at "Ensure tag does not already exist", which is expected noise for a metadata-only podspec edit.
  - With a new version it tags, publishes a GitHub Release and runs `pod trunk push`. A trunk version cannot be re-pushed, so never bump `s.version` by hand.
- **Release-notes extraction only matches the legacy format.** The `awk` in `release.yml` expects `vX.Y.Z` followed by `----` and `- ` bullets. Newer entries are generated as `## [X.Y.Z](...)` with `*` bullets, so the extracted GitHub Release body is empty. Fix this in the workflow (a `ci:` PR), not by rewriting `RELEASE_NOTES.md`.
- **Generated release-note entries are not hand-edited.** That covers their compare/commit links too. The one exception: a maintainer may correct a wrong entry on an open release PR's branch before it merges.
- **Keep the trunk timeout fallback.** The CocoaPods/Specs lookup after a failed `pod trunk push` handles trunk timing out after the spec was already published. Removing it brings back the failed-duplicate retries.
- **Don't raise `s.platform` to make local lint pass.** It raises the minimum iOS version for every customer and is a release decision.
- **`s.xcconfig` sets both `OTHER_LINKER_FLAGS` and `OTHER_LDFLAGS`.** Xcode only reads `OTHER_LDFLAGS`. Changing either alters every pod customer's link, so it is not a cleanup.
- **The README is integration-critical.** Customers copy its samples verbatim, so every selector must exist in the shipped headers. Some typos already exist in samples (e.g. `TeninSDK` in the Google DMA section). Fix them only in a `docs:` PR scoped to that.

## Testing and verification

- There is no PR CI.
- Docs PRs: check that new anchors and reference links resolve in the GitHub preview and that samples match the headers (see Commands).
- Podspec PRs: `pod lib lint TenjinSDK.podspec --quick`, plus the full lint if your Xcode supports `s.platform`.
- Workflow PRs: dry-run any shell extraction locally against the current files (e.g. run the `awk` against `RELEASE_NOTES.md` for the latest version).
- Real SDK behaviour can only be verified in an app on a simulator or device, using the dashboard's SDK Live / Test Devices tools described in the README.

## Releases and versioning

- Tenjin's release process opens a `chore(release): Release X.Y.Z` PR that updates these files together:
  - `TenjinSDK.xcframework/`
  - `TenjinSDK.podspec` `s.version`
  - the root `TenjinSDK.h` (regenerated whole, including its `Version` line)
  - a new entry at the bottom of `RELEASE_NOTES.md`
- On merge, `release.yml` creates tag `X.Y.Z` (no `v` prefix, matching the podspec `:tag`) and the GitHub Release, then publishes to CocoaPods trunk.
- `tenjin/tenjin-ios-spm` receives the same xcframework in its own release PR.
- Never hand-edit the binary, the version strings or generated release notes.

## Commits and pull requests

- Use Conventional Commits with an imperative, lower-case summary (e.g. `docs: add Google ICM (ODM) setup to README`, `ci: ...`, `chore: ...`). Squash merges append `(#N)`. `chore(release):` is reserved for release PRs.
- Maintainers sometimes append a ticket reference in brackets. It is optional for external contributors.
- No commitlint or git hooks are configured.
- Fill in `.github/pull_request_template.md`, at minimum "Proposed Changes". Leave "Updated podspec version" unchecked: only release PRs change `s.version`.
