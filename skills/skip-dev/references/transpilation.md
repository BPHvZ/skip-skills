# Skip Transpilation Reference

## Swift Language Feature Support

This reference covers what Swift features are supported in Skip Lite (transpiled) mode. Skip Fuse (native) mode supports the full Swift language.

### Fully Supported Features
- Classes, structs, enums (with associated values)
- Protocols and protocol conformance
- Generics (basic usage)
- Closures and higher-order functions
- Optionals (Optional<T>, nil coalescing, optional chaining)
- Extensions
- Access control (public, internal, private, fileprivate)
- Properties (stored, computed, lazy, static)
- Subscripts
- Error handling (try/catch/throw)
- String interpolation
- Control flow (if/else, switch, for-in, while, guard)
- Tuples (limited — see notes)
- Property wrappers (common ones like @State, @Binding, @Published)
- Result builders (ViewBuilder)

### Partially Supported Features
| Feature | Notes |
|---------|-------|
| Generics | Basic generic types/functions work. Complex constraints, associated types, and some where clauses may need workarounds |
| Structs | Transpiled as Kotlin data classes. Value semantics approximated but not identical. Use `// SKIP @nocopy` to skip copy semantics |
| Tuples | Named tuple members work. Deeply nested or complex tuple patterns may fail |
| KeyPaths | Basic `\Type.property` works. Complex keypath operations limited |
| Concurrency (async/await) | Basic async/await transpiles to Kotlin coroutines. Actors have limited support. Structured concurrency (TaskGroup) limited |
| Property wrappers | Built-in SwiftUI wrappers work. Custom wrappers may need manual Kotlin equivalents |

### Not Supported in Skip Lite
- C/C++ interop
- Objective-C bridging
- Swift macros (except built-in ones Skip knows about)
- Pointer types (UnsafePointer, etc.)
- Mirror/reflection
- Complex generic constraints with associated types
- Full actor isolation model
- Distributed actors

## Builtin Types Mapping

| Swift Type | Kotlin Equivalent | Notes |
|-----------|-------------------|-------|
| `Int` | `Long` (64-bit) | Skip always uses 64-bit |
| `Int32` | `Int` | |
| `Int64` | `Long` | |
| `Int8` | `Byte` | |
| `Int16` | `Short` | |
| `UInt` | `ULong` | |
| `Float` | `Float` | |
| `Double` | `Double` | |
| `Bool` | `Boolean` | |
| `String` | `String` | Skip's custom String with Swift API |
| `Character` | `Char` | |
| `Array<T>` | `MutableList<T>` | Skip provides Swift Array API |
| `Dictionary<K,V>` | `MutableMap<K,V>` | Skip provides Swift Dictionary API |
| `Set<T>` | `MutableSet<T>` | Skip provides Swift Set API |
| `Optional<T>` | `T?` | Nullable in Kotlin |
| `Data` | `ByteArray` wrapper | Via SkipFoundation |
| `Date` | `java.util.Date` wrapper | Via SkipFoundation |
| `URL` | `java.net.URL` wrapper | Via SkipFoundation |
| `UUID` | `java.util.UUID` wrapper | Via SkipFoundation |

## Numeric Types

Skip uses 64-bit integers by default (`Int` → `Long`). Be aware:
- `Int` in Skip Kotlin is always 64-bit, matching Swift's 64-bit `Int`
- Kotlin's native `Int` is 32-bit — Skip wraps this
- Numeric overflow behavior may differ between platforms
- Floating-point precision is identical (IEEE 754)

## String Handling

Skip provides a custom `String` type in Kotlin that mirrors Swift's String API:
- Index-based access works via Skip's String extensions
- `String.Index` is supported
- Unicode handling matches Swift behavior
- String interpolation transpiles to Kotlin string templates

## Collections

Skip collections in transpiled mode:
- `Array` → Kotlin `MutableList` with Swift API extensions
- `Dictionary` → Kotlin `MutableMap` with Swift API extensions
- `Set` → Kotlin `MutableSet` with Swift API extensions
- Value semantics: Collections are reference types in Kotlin. Skip approximates copy-on-write but it's not identical to Swift.

## Generics

Basic generic types and functions transpile well:

```swift
// ✅ Works
func identity<T>(_ value: T) -> T { value }
class Box<T> { var value: T }

// ⚠️ May need workarounds
func process<T: Comparable & Hashable>(_ items: [T]) -> [T] { ... }

// ❌ Complex constraints may not transpile
func transform<T, U>(_ value: T) -> U where T: Collection, T.Element: Equatable { ... }
```

## Structs and Value Semantics

In Skip Lite, structs transpile to Kotlin data classes:
- Properties are mutable by default in the Kotlin output
- Copy-on-write is approximated but not perfect
- For large structs where copying is expensive, use `// SKIP @nocopy`
- Mutating functions work but the semantics differ slightly

```swift
struct Point {
    var x: Double
    var y: Double

    mutating func translate(dx: Double, dy: Double) {
        x += dx
        y += dy
    }
}
```

## Async/Await and Concurrency

Basic async/await transpiles to Kotlin coroutines:

```swift
// ✅ Works
func fetchData() async throws -> Data {
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}

// ⚠️ Limited support
actor MyActor {
    var state: Int = 0
    func increment() { state += 1 }
}

// ❌ Not supported in Lite
func parallel() async {
    await withTaskGroup(of: Int.self) { group in
        // Complex structured concurrency
    }
}
```

## Error Handling

Swift error handling transpiles to Kotlin exceptions:

```swift
// ✅ Works well
enum MyError: Error {
    case notFound
    case invalid(String)
}

func riskyOperation() throws -> String {
    throw MyError.notFound
}

do {
    let result = try riskyOperation()
} catch MyError.notFound {
    // handle
} catch {
    // handle generic
}
```

## Enums

Enums with raw values and associated values are supported:

```swift
// ✅ Simple enums
enum Direction: String {
    case north, south, east, west
}

// ✅ Associated values
enum Result {
    case success(Data)
    case failure(Error)
}

// ✅ CaseIterable
enum Color: CaseIterable {
    case red, green, blue
}
```

## Protocols

Protocol transpilation:

```swift
// ✅ Basic protocols
protocol Identifiable {
    var id: String { get }
}

// ✅ Protocol with default implementation
extension Identifiable {
    var displayId: String { "ID: \(id)" }
}

// ⚠️ Protocols with associated types — limited
protocol Container {
    associatedtype Item
    func add(_ item: Item)
}
```

## Common Transpilation Patterns

### Providing Platform-Specific Implementations

```swift
func getPlatformName() -> String {
    #if os(Android)
    return "Android"
    #else
    return "iOS"
    #endif
}
```

### Using Skip Comments for Kotlin Customization

```swift
// When the transpiled output needs adjustment:

// SKIP INSERT: @JvmStatic
static func sharedInstance() -> MyClass { ... }

// SKIP REPLACE: override fun toString(): String = "Custom"
var description: String { "Custom" }
```

### Suppressing Transpilation Warnings

```swift
// SKIP NOWARN
let _ = somePatternSkipWarnsAbout
```

## Using Generated Kotlin to Fix Transpilation Issues

Generated Kotlin output is the fastest way to understand why Lite mode failed. Use it as a debugging lens, then apply permanent fixes in Swift.

### Where to Find Generated Kotlin
- **App projects:** `SkipStone/plugins/.../*.kt` (visible from the Xcode project navigator)
- **Framework projects:** `SkipLink/.../*.kt`

Do not edit generated `.kt` files directly; they are regenerated on every build.

### Practical Debug Loop
1. Run a build (`xcodebuild`, Xcode Run, or `skip test`) and copy the **first** Kotlin compiler error.
2. Open the reported `.kt` file and line.
3. Locate the corresponding Swift declaration (same symbol/function/type).
4. Classify the failure:
    - Type/nullability mismatch
    - Unsupported Swift feature
    - Platform API usage in shared code
    - Complex generic/constraint inference failure
5. Apply fix in Swift, then rebuild and confirm that Kotlin error disappears.

### Kotlin Error → Swift Fix Patterns

| Kotlin/Gradle Symptom | Typical Swift Cause | Durable Fix in Swift |
|-----------------------|---------------------|----------------------|
| `Type mismatch` / `Required: X Found: Y` | Ambiguous inference across generics or optionals | Add explicit Swift type annotations; simplify intermediate expressions |
| `Only safe (?.) or non-null asserted (!!.) calls allowed` | Optional handling did not map cleanly | Normalize optional flow in Swift (`guard let`, early return, explicit defaults) |
| `Unresolved reference` for Apple API | iOS-only API leaked into shared path | Wrap with `#if !os(Android)` and provide Android path (`#if os(Android)` or `#if SKIP`) |
| Kotlin syntax around inserted code fails | Malformed `SKIP INSERT` / `SKIP REPLACE` snippet | Validate injected Kotlin syntax and imports; keep snippets minimal and local |
| Large, hard-to-read transpiled expression fails | Complex chained Swift expression | Break Swift expression into named local variables to reduce transpiler complexity |

### Skip Comments for Targeted Recovery
- Use `SKIP INSERT` for tiny Kotlin-only additions (annotations, imports, helper values).
- Use `SKIP REPLACE` when a specific Swift declaration needs explicit Kotlin replacement.
- Use `SKIP DECLARE` for Kotlin declarations required by generated code.
- Use `SKIP NOWARN` only after confirming behavior and compatibility.

### Fast Triage Checklist
- Reproduce with a clean build to avoid stale diagnostics.
- Fix the first error before addressing cascade errors.
- Keep generated Kotlin and Swift side-by-side while iterating.
- Move any experimental Kotlin fix back into Swift/Skip directives.
- Re-run tests (`skip test`) once compilation succeeds.
