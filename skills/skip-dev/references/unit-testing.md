# Unit Testing in Skip

## How Unit Testing Works

Skip projects can run unit tests in two modes:

1. **Swift/XCTest mode** (`swift test`): validates shared Swift logic quickly.
2. **Cross-platform mode** (`skip test`): validates shared logic for both iOS and Android behavior.

In Skip Lite, Android behavior is validated through transpiled Kotlin execution (typically using Robolectric in local Mac workflows). In Skip Fuse, Swift runs natively on Android and tests validate native behavior there.

## Test Execution Model

| Command | What it validates | Typical use |
|--------|--------------------|-------------|
| `swift test` | XCTest behavior in Swift toolchain | Fast local loop for pure logic |
| `skip test` | Cross-platform parity (iOS + Android path) | Main confidence check before merge |
| `skip android test` | Android-focused test execution | Android-specific verification |

### Apps vs Frameworks

- **App projects:** tests live under `Tests/` and are run with XCTest/Skip tooling while Android artifacts are generated via Skip integration.
- **Framework projects:** Android-side build/validation is commonly triggered through test execution. Keep tests runnable on macOS destinations for local cross-platform checks.

## Test Layout and Naming

Use standard SwiftPM/XCTest structure:

```
Tests/
├── MyModuleTests/
│   ├── MyModuleTests.swift
│   └── NetworkServiceTests.swift
└── MyModuleUITests/   # Optional, if you separate categories
```

Guidelines:
- Mirror source module names in test targets.
- Keep one behavior group per test class.
- Prefer descriptive names (`testLoginFailsWithExpiredToken`).
- Keep tests deterministic and isolated (no shared mutable global state).

## Writing Cross-Platform Unit Tests

```swift
import XCTest

final class CalculatorTests: XCTestCase {
    func testAddsTwoNumbers() {
        XCTAssertEqual(Calculator.add(2, 3), 5)
    }

    func testThrowsForOverflow() {
        XCTAssertThrowsError(try Calculator.checkedAdd(.max, 1))
    }
}
```

Best practices:
- Focus unit tests on pure functions and model/state transitions.
- Keep platform APIs outside core logic via small adapters/protocols.
- Assert behavior, not implementation details.

## Platform-Specific Test Guards

Use conditional compilation when behavior differs by platform runtime:

```swift
#if !os(Android)
func testIOSSpecificBehavior() {
    // iOS-only assertion
}
#endif

#if os(Android) || ROBOLECTRIC
func testAndroidOrRobolectricBehavior() {
    // Android-runtime assertion
}
#endif
```

Use this sparingly. Prefer a shared assertion path whenever possible.

## Async and Concurrency Tests

Use XCTest async support for async APIs:

```swift
func testFetchProfile() async throws {
    let client = MockProfileClient()
    let profile = try await client.fetchProfile(id: "u_123")
    XCTAssertEqual(profile.id, "u_123")
}
```

Recommendations:
- Mock network/time dependencies.
- Avoid real sleeps; prefer injected clocks or expectations.
- Keep timeout values tight but realistic in CI.

## Selecting and Running Specific Tests

```bash
# Run all Swift tests
swift test

# Run all cross-platform tests
skip test

# Filter to one XCTest (when supported by your toolchain)
skip test --filter CalculatorTests/testAddsTwoNumbers
```

If filter behavior differs across environments, standardize on your CI command set and document expected invocation in your repo.

## Robolectric in Skip Workflows

Robolectric enables Android-oriented test execution on macOS without requiring an emulator for most unit-level checks.

Use it to:
- Validate Android-side behavior quickly.
- Catch platform differences earlier than device-only testing.
- Keep emulator/device runs for integration and end-to-end scenarios.

When needed, you can still run against a real emulator/device for final Android confirmation.

## Recommended Testing Strategy

1. **Fast loop:** run `swift test` during active coding.
2. **Parity check:** run `skip test` before pushing.
3. **Android confidence:** run `skip android test` or emulator-backed checks for Android-sensitive features.
4. **CI gate:** enforce cross-platform tests on pull requests.

## Common Failures and Fixes

| Symptom | Likely cause | Fix |
|--------|--------------|-----|
| Test passes in `swift test` but fails in `skip test` | Platform-specific behavior leak | Isolate platform code and add shared abstraction |
| Android-only test not running | Missing `os(Android)` / `ROBOLECTRIC` guard | Add correct compile guards for target runtime |
| Flaky async tests | Real time/network dependency | Mock dependencies and remove timing races |
| Test discovery issues | Misnamed test target/class/function | Ensure XCTest naming conventions are followed |
| Cascade of transpilation errors in tests | First Kotlin error obscured | Fix first reported error, then rebuild |

## CI Baseline

Minimal CI flow for dependable unit coverage:

```bash
skip checkup
skip verify
swift test
skip test
```

Optionally add Android emulator/device jobs for release branches when the app relies heavily on Android framework behavior.
