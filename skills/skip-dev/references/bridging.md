# Bridging Reference

Bridging is primarily used in **Skip Fuse (native) mode** to expose Swift APIs to Kotlin and vice versa. In Skip Lite (transpiled) mode, bridging is usually unnecessary because Swift code is transpiled directly to Kotlin.

## skip.yml Configuration

The `skip.yml` file in each module's `Skip/` directory controls bridging behavior:

```yaml
# Full bridging configuration
mode: 'native'        # Required for bridging
bridging: true         # Enable automatic bridging
options:
  - kotlincompat       # Generate Kotlin-compatible bridging interfaces

# Transpiled mode (no bridging needed)
mode: 'transpiled'
```

### Configuration Options

| Key | Values | Description |
|-----|--------|-------------|
| `mode` | `'native'`, `'transpiled'` | Skip compilation mode |
| `bridging` | `true`, `false` | Enable/disable automatic bridging |
| `options` | `['kotlincompat']` | Additional bridging options |
| `dynamicroot` | list of package names | Packages accessible via AnyDynamicObject |

## Bridge Annotations

### @bridge — Expose to Kotlin
Mark individual functions, properties, or types for bridging:

```swift
// SKIP @bridge
public func calculateTotal(items: [Item]) -> Double {
    items.reduce(0) { $0 + $1.price }
}

// SKIP @bridge
public var currentUser: User? { ... }

// SKIP @bridge
public class PaymentProcessor {
    // SKIP @bridge
    public func processPayment(amount: Double) async throws -> Receipt { ... }
}
```

### @bridgeMembers — Bridge All Members
Bridge all public members of a type at once:

```swift
// SKIP @bridgeMembers
public class UserManager {
    public var currentUser: User?
    public func login(email: String, password: String) async throws { ... }
    public func logout() { ... }
    // All public members are automatically bridged
}
```

### @nobridge — Exclude from Bridging
Prevent specific members from being bridged (useful with `bridging: true` or `@bridgeMembers`):

```swift
// SKIP @bridgeMembers
public class DataService {
    public func fetchData() async throws -> [Item] { ... }  // Bridged

    // SKIP @nobridge
    public func iosOnlyFeature() { ... }  // NOT bridged

    // SKIP @nobridge
    internal func helperMethod() { ... }  // NOT bridged
}
```

## Automatic Bridging (bridging: true)

When `bridging: true` is set in skip.yml, ALL public symbols in the module are automatically bridged:

```yaml
# skip.yml
mode: 'native'
bridging: true
```

This is equivalent to adding `// SKIP @bridge` to every public declaration. Use `// SKIP @nobridge` to exclude specific items.

**Best practice:** Start with `bridging: true` for simplicity. Add `// SKIP @nobridge` to iOS-only APIs.

## kotlincompat Option

The `kotlincompat` option generates more Kotlin-idiomatic bridging interfaces:

```yaml
mode: 'native'
bridging: true
options:
  - kotlincompat
```

Effects:
- Swift `String` bridged as Kotlin `String` (not Swift.String wrapper)
- Swift `Array` bridged as Kotlin `List`
- Swift `Dictionary` bridged as Kotlin `Map`
- Removes some Swift-specific type wrappers for cleaner Kotlin API

## Bridging Type Mapping

| Swift Type | Bridged Kotlin Type | With kotlincompat |
|-----------|-------------------|-------------------|
| `String` | `Swift.String` | `kotlin.String` |
| `Int` | `Swift.Int` | `kotlin.Long` |
| `Double` | `Swift.Double` | `kotlin.Double` |
| `Bool` | `Swift.Bool` | `kotlin.Boolean` |
| `Array<T>` | `Swift.Array<T>` | `kotlin.collections.List<T>` |
| `Dictionary<K,V>` | `Swift.Dictionary<K,V>` | `kotlin.collections.Map<K,V>` |
| `Optional<T>` | `Swift.Optional<T>` | `T?` |
| `Data` | `Swift.Data` | `kotlin.ByteArray` |

## AnyDynamicObject

For calling Kotlin/Java APIs from Swift without pre-defined bridging:

```swift
import SkipBridge

// Call a static method
let clazz = AnyDynamicObject.type("com.example.MyKotlinClass")
let result = clazz.staticMethod("arg1", 42)

// Create an instance
let instance = AnyDynamicObject.type("com.example.MyKotlinClass")("constructorArg")

// Access properties
let name: String = instance.name as! String

// Call instance methods
instance.doWork(param1, param2)

// Chain calls
let uri = AnyDynamicObject.type("android.net.Uri").parse("https://example.com")
```

### dynamicroot for Package-Level Functions

Kotlin package-level functions need `dynamicroot` configuration:

```yaml
# skip.yml
dynamicroot:
  - com.example.utils
```

```swift
// Access package-level function
let utils = AnyDynamicObject.type("com.example.utils")
utils.helperFunction("arg")
```

## Bridging Patterns

### Pattern 1: Shared Interface with Platform Implementation
```swift
// Shared Swift protocol (bridged)
// SKIP @bridge
public protocol StorageService {
    func save(key: String, value: String) async throws
    func load(key: String) async throws -> String?
}

// iOS implementation
#if !os(Android)
class KeychainStorage: StorageService { ... }
#endif

// Android implementation (in Skip/Storage.kt)
// Implements the bridged StorageService interface
```

### Pattern 2: Wrapping Android APIs
```swift
// SKIP @bridge
public class AndroidServices {
    // SKIP @bridge
    public func getDeviceId() -> String {
        #if os(Android)
        let settings = AnyDynamicObject.type("android.provider.Settings.Secure")
        return settings.getString(
            AnyDynamicObject(ProcessInfo.processInfo.androidContext).contentResolver,
            "android_id"
        ) as! String
        #else
        return UIDevice.current.identifierForVendor?.uuidString ?? ""
        #endif
    }
}
```

### Pattern 3: Callback Bridging
```swift
// SKIP @bridge
public class EventEmitter {
    private var listeners: [(String) -> Void] = []

    // SKIP @bridge
    public func addListener(_ callback: @escaping (String) -> Void) {
        listeners.append(callback)
    }

    // SKIP @bridge
    public func emit(event: String) {
        listeners.forEach { $0(event) }
    }
}
```

## Troubleshooting Bridging Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| "Cannot find bridged symbol" | Missing `@bridge` annotation | Add `// SKIP @bridge` or set `bridging: true` |
| Type mismatch in Kotlin | Swift type not mapped | Use `kotlincompat` or manual type conversion |
| Crash on bridge call | Null/nil mismatch | Ensure Optional types match on both sides |
| "Bridging not supported" | Using Lite mode | Bridging is Fuse-only; use `#if SKIP` in Lite |
| Performance issues | Too many bridge calls | Batch operations; minimize cross-language calls |
| Generic types not bridging | Complex generics | Simplify generic signatures or use type erasure |
