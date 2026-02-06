# Cross-Platform Development Reference

## Calling Kotlin/Java APIs

### From #if SKIP Blocks (Lite Mode)
In Skip Lite, `#if SKIP` blocks are directly transpiled to Kotlin. You can call any Kotlin/Java API:

```swift
#if SKIP
import android.content.Context
import android.widget.Toast

func showAndroidToast(message: String) {
    let context = ProcessInfo.processInfo.androidContext
    Toast.makeText(context, message, Toast.LENGTH_SHORT).show()
}
#endif
```

### From #if os(Android) Blocks (Fuse Mode)
In Skip Fuse, `#if os(Android)` blocks run as native Swift compiled for Android. Use AnyDynamicObject to call Kotlin/Java:

```swift
#if os(Android)
import SkipBridge

func showAndroidToast(message: String) {
    let context = AnyDynamicObject(ProcessInfo.processInfo.androidContext)
    let toast = AnyDynamicObject.type("android.widget.Toast")
    toast.makeText(context, message, 0).show()
}
#endif
```

## AnyDynamicObject

`AnyDynamicObject` provides dynamic access to Kotlin/Java APIs from Swift in Fuse mode:

```swift
import SkipBridge

// Access a Java/Kotlin class
let uri = AnyDynamicObject.type("android.net.Uri")
let parsed = uri.parse("https://example.com")

// Access instance methods
let intent = AnyDynamicObject.type("android.content.Intent")
let newIntent = intent(AnyDynamicObject(context), AnyDynamicObject.type("com.example.MyActivity"))

// Access properties
let name: String = someObject.name as! String

// Call methods
someObject.doSomething(arg1, arg2)
```

### dynamicroot Configuration

For accessing package-level Kotlin functions:

```yaml
# skip.yml
dynamicroot:
  - com.example.mypackage
```

## Android Context Access

```swift
// Available in both Fuse and Lite:
let context = ProcessInfo.processInfo.androidContext

// Common uses:
// - Starting activities
// - Accessing system services
// - Getting resources
// - File operations
```

## Kotlin Files in Sources

Place Kotlin files directly in `Sources/<Module>/Skip/` for code that should only exist in the Android build:

```
Sources/
└── MyModule/
    ├── SharedCode.swift      # Transpiled/compiled for both platforms
    ├── Skip/
    │   ├── skip.yml          # Module configuration
    │   ├── CustomView.kt     # Android-only Kotlin code
    │   └── PlatformHelper.kt # Android-only utilities
    └── IOSOnly.swift         # Can use #if !SKIP or #if !os(Android)
```

### Example Kotlin file (Sources/MyModule/Skip/PlatformHelper.kt):
```kotlin
package my.module

import android.content.Context
import android.content.Intent

object PlatformHelper {
    fun openUrl(context: Context, url: String) {
        val intent = Intent(Intent.ACTION_VIEW, android.net.Uri.parse(url))
        context.startActivity(intent)
    }

    fun getDeviceName(): String {
        return android.os.Build.MODEL
    }
}
```

### Calling Kotlin files from Swift:

**In Skip Lite:**
```swift
#if SKIP
PlatformHelper.openUrl(context: ProcessInfo.processInfo.androidContext, url: "https://example.com")
let device = PlatformHelper.getDeviceName()
#endif
```

**In Skip Fuse (via bridging):**
```swift
#if os(Android)
let helper = AnyDynamicObject.type("my.module.PlatformHelper")
helper.openUrl(AnyDynamicObject(ProcessInfo.processInfo.androidContext), "https://example.com")
#endif
```

## Android Studio Integration

### Opening Generated Projects
1. **For apps:** In Xcode → expand `SkipStone/plugins` → find the `settings.gradle.kts` → right-click → Open with External Editor → Android Studio
2. **For frameworks:** Open the `SkipLink/` folder in Android Studio

### Using Android Studio Effectively
- Set breakpoints in generated Kotlin code
- Use Layout Inspector for Compose UI debugging
- Profile with Android Profiler
- Use Logcat for real-time log viewing
- Edit Kotlin files temporarily for experimentation (changes will be overwritten on next build)

### Syncing Changes
- Swift changes → rebuild from Xcode → Android project regenerated
- Kotlin-only files in `Sources/Module/Skip/` are NOT overwritten
- Generated `.kt` files ARE overwritten on every build — don't edit them directly

## Model Integration Patterns

### Shared Model Layer
```swift
// Sources/MyAppModel/DataModel.swift
// Shared between iOS and Android

@Observable
class AppState {
    var user: User?
    var posts: [Post] = []
    var isLoading = false

    func fetchPosts() async throws {
        isLoading = true
        defer { isLoading = false }

        // Use SkipFoundation URLSession — works on both platforms
        let (data, _) = try await URLSession.shared.data(from: postsURL)
        posts = try JSONDecoder().decode([Post].self, from: data)
    }
}
```

### Platform-Specific Services
```swift
// Shared protocol
protocol LocationService {
    func requestPermission() async -> Bool
    func getCurrentLocation() async throws -> (latitude: Double, longitude: Double)
}

// Platform implementations
#if !os(Android)
class IOSLocationService: LocationService {
    // Use CoreLocation
}
#else
class AndroidLocationService: LocationService {
    // Use Android Location APIs
}
#endif

// Factory
func createLocationService() -> LocationService {
    #if !os(Android)
    return IOSLocationService()
    #else
    return AndroidLocationService()
    #endif
}
```

### Firebase Integration Pattern
```swift
import SkipFirebaseFirestore

class DataManager {
    let db = Firestore.firestore()

    func fetchDocument(id: String) async throws -> MyModel {
        let snapshot = try await db.collection("items").document(id).getDocument()
        return try snapshot.data(as: MyModel.self)
    }
}
```

## Resource Handling

### Bundle Resources
Place resources in `Sources/<Module>/Resources/`:

```
Sources/MyModule/Resources/
├── data.json
├── config.plist
└── Images/
    └── logo.png
```

Access with:
```swift
let url = Bundle.module.url(forResource: "data", withExtension: "json")!
let data = try Data(contentsOf: url)
```

### Asset Catalogs (Apps only)
iOS assets in `Darwin/Assets.xcassets/`  
Android resources in `Android/app/src/main/res/`

### Android-Specific Resources
Place in `Sources/<Module>/Skip/Resources/` for Android-only resources, or use the standard Android `res/` directory structure.

## Common Cross-Platform Pitfalls

1. **File paths** — Use `FileManager` APIs, not hardcoded paths. iOS and Android have different filesystem layouts.
2. **UserDefaults** — Works via SkipFoundation on Android (backed by SharedPreferences)
3. **Keychain** — iOS-only. Use platform-conditional code with Android Keystore alternative.
4. **Push notifications** — Use SkipFirebaseMessaging for cross-platform FCM support.
5. **Deep links** — Configure in both Info.plist (iOS) and AndroidManifest.xml (Android).
6. **Permissions** — iOS uses Info.plist descriptions; Android uses AndroidManifest.xml permissions. Handle both.
7. **Background tasks** — Very different models on iOS vs Android. Use platform-specific code.
8. **Biometrics** — iOS uses LocalAuthentication; Android uses BiometricPrompt. Wrap in platform-conditional code.
