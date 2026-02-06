# Dependencies Reference

## Adding Skip Framework Dependencies

Skip provides its own frameworks that mirror Apple frameworks. Add them in `Package.swift`:

```swift
// Package.swift
let package = Package(
    name: "MyApp",
    dependencies: [
        // Core Skip dependencies
        .package(url: "https://source.skip.tools/skip.git", from: "1.0.0"),
        .package(url: "https://source.skip.tools/skip-ui.git", from: "1.0.0"),
        .package(url: "https://source.skip.tools/skip-foundation.git", from: "1.0.0"),

        // Additional Skip frameworks
        .package(url: "https://source.skip.tools/skip-firebase.git", from: "0.8.0"),
        .package(url: "https://source.skip.tools/skip-kit.git", from: "1.0.0"),
        .package(url: "https://source.skip.tools/skip-web.git", from: "1.0.0"),
        .package(url: "https://source.skip.tools/skip-av.git", from: "1.0.0"),
    ],
    targets: [
        .target(
            name: "MyApp",
            dependencies: [
                "MyAppModel",
                .product(name: "SkipUI", package: "skip-ui"),
                .product(name: "SkipFirebaseAuth", package: "skip-firebase"),
                .product(name: "SkipFirebaseFirestore", package: "skip-firebase"),
            ],
            plugins: [.plugin(name: "skipstone", package: "skip")]
        ),
        .target(
            name: "MyAppModel",
            dependencies: [
                .product(name: "SkipFoundation", package: "skip-foundation"),
                .product(name: "SkipModel", package: "skip-model"),
            ],
            plugins: [.plugin(name: "skipstone", package: "skip")]
        ),
    ]
)
```

## Available Skip Frameworks

| Skip Package | Mirrors | Purpose |
|-------------|---------|---------|
| `skip-ui` | SwiftUI | UI framework |
| `skip-foundation` | Foundation | Core utilities |
| `skip-model` | Observation | Observable state |
| `skip-firebase` | Firebase | Auth, Firestore, Messaging, etc. |
| `skip-kit` | MapKit, WebKit | Maps, web views |
| `skip-av` | AVFoundation | Audio/video playback |
| `skip-web` | WebKit | Web views |
| `skip-sql` | SQLite | Local database |
| `skip-keychain` | Security/Keychain | Secure storage |
| `skip-script` | JavaScriptCore | JS execution |
| `skip-bridge` | — | Swift↔Kotlin bridging (Fuse) |

## Pure SwiftPM Dependencies

Many pure Swift packages work with Skip out of the box. Check compatibility at [swiftpackageindex.com](https://swiftpackageindex.com):

```swift
.package(url: "https://github.com/author/pure-swift-lib.git", from: "1.0.0"),
```

**Compatibility requirements for Skip Lite:**
- Must be pure Swift (no C/Obj-C)
- Must not use unsupported Swift features
- Must not depend on platform-specific frameworks

**For Skip Fuse:** Most SwiftPM packages work since Swift is compiled natively.

## Java/Kotlin Dependencies via skip.yml

Add Android-specific dependencies in your module's `skip.yml`:

```yaml
# Sources/MyModule/Skip/skip.yml
mode: 'transpiled'

# Gradle dependencies for Android
build:
  dependencies:
    - implementation("com.google.android.gms:play-services-auth:20.7.0")
    - implementation("com.squareup.okhttp3:okhttp:4.12.0")
    - implementation("com.google.code.gson:gson:2.10.1")
    - implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    - implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")

  # Add Android plugins
  plugins:
    - id("com.google.gms.google-services")

  # Add buildscript dependencies (for plugins)
  classpath:
    - "com.google.gms:google-services:4.4.0"
```

### Build Block Structure

```yaml
build:
  # Gradle dependencies
  dependencies:
    - implementation("group:artifact:version")
    - api("group:artifact:version")          # Expose to dependents
    - testImplementation("group:artifact:version")

  # Gradle plugins
  plugins:
    - id("plugin.id") version "1.0.0"
    - id("plugin.id")                        # Version from classpath

  # Buildscript classpath
  classpath:
    - "group:artifact:version"

  # Android-specific configurations
  android:
    defaultConfig:
      minSdkVersion: 26

  # Packaging options
  packaging:
    resources:
      excludes:
        - "META-INF/LICENSE.md"
```

## Platform-Conditional Dependencies

Use Swift's platform conditions in Package.swift:

```swift
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            "SkipUI",
            // Conditional dependency
            .target(name: "IOSOnlyModule", condition: .when(platforms: [.iOS, .macOS])),
        ]
    ),
]
```

For Android-only dependencies, use `skip.yml`'s build block (they're inherently Android-only).

## Local Package Dependencies

For development, use local paths instead of URLs:

```swift
// Package.swift
dependencies: [
    // Local development path
    .package(path: "../skip-firebase"),
    .package(path: "../skip-apple-music"),

    // Remote production path
    // .package(url: "https://source.skip.tools/skip-firebase.git", from: "0.8.0"),
]
```

**Important:** When updating any `skip-*` packages, update ALL `skip-*` packages together to the same version. They are versioned in lockstep.

## Version Pinning

Use fixed version numbers for stability:

```swift
// ✅ Preferred: exact version
.package(url: "https://source.skip.tools/skip.git", from: "1.2.3"),

// ⚠️ Acceptable: version range
.package(url: "https://source.skip.tools/skip.git", "1.2.0"..<"2.0.0"),

// ❌ Avoid: branch-based (unstable)
.package(url: "https://source.skip.tools/skip.git", branch: "main"),
```

## Updating Dependencies

```bash
# Update all dependencies
swift package update

# Resolve dependencies
swift package resolve

# Show dependency graph
swift package show-dependencies
```

**Remember:** `Package.swift` updates only affect iOS. Android dependencies in `skip.yml` must also be updated separately.

## Adding a New Integration — Checklist

1. **Add SPM dependency** in `Package.swift` (for iOS + Skip framework)
2. **Add Gradle dependency** in `Sources/Module/Skip/skip.yml` (for Android-specific libs)
3. **Create manager class** following existing patterns
4. **Use conditional imports** (`#if !SKIP` / `#if SKIP` or `#if !os(Android)` / `#if os(Android)`)
5. **Update both platforms** when touching shared models
6. **Test on both platforms** — `skip test` for cross-platform parity

## Dependency Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "No such module" | Missing from Package.swift | Add package dependency and product |
| Gradle sync fails | Wrong dependency version | Check Maven Central for correct version |
| "Duplicate class" | Conflicting transitive deps | Add `packaging.resources.excludes` in skip.yml |
| Build hangs | Large dependency tree | Run `swift package resolve` first |
| Version conflict | Incompatible skip-* versions | Update all skip-* packages to same version |
