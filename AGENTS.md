# Jotifly — AGENTS.md

## Project state

Brand-new Xcode 26.5 SwiftUI app (created 2026-05-27). Only template scaffold exists — no real features yet.

## Targets & structure

| Target | Type | Framework |
|---|---|---|
| `Jotifly` | App (SwiftUI) | — |
| `JotiflyTests` | Unit tests | `import Testing` (Swift Testing) |
| `JotiflyUITests` | UI tests | `import XCTest` |

Files are **auto-synced** from directories (`PBXFileSystemSynchronizedRootGroup`). Just create a file inside `Jotifly/`, `JotiflyTests/`, or `JotiflyUITests/` — Xcode picks it up automatically. No manual pbxproj editing.

## Build & test

```bash
# Build (default scheme)
xcodebuild -project Jotifly.xcodeproj -scheme Jotifly

# Run unit tests (Swift Testing framework)
xcodebuild test -project Jotifly.xcodeproj -scheme Jotifly -destination 'platform=iOS Simulator,name=iPhone 16 Pro'

# Run UI tests (XCTest)
xcodebuild test -project Jotifly.xcodeproj -scheme Jotifly -destination 'platform=iOS Simulator,name=iPhone 16 Pro' -only-testing:JotiflyUITests
```

## Testing

- **Unit tests** use the Swift Testing framework (`@Test`, `#expect(...)`, not `XCTest`).
- **UI tests** use `XCTest` (`XCTestCase`, `XCUIApplication`).
- Unit tests are hosted in the app (`TEST_HOST` set) — they can import the app module.

## Platform support

Supports iPhone, iPad, Mac Catalyst, and visionOS (device families 1,2,7). Testing destinations should match.

## Project-level Swift settings

- `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` — `@MainActor` is the implicit default.
- `SWIFT_APPROACHABLE_CONCURRENCY = YES` — SE-0412 global-actor inference enabled.
- App Sandbox enabled (macOS); App Groups capability registered.
- No SPM / CocoaPods / external dependencies.
- No CI, no linter config, no README.
