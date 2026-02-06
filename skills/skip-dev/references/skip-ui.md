# SkipUI Reference

SkipUI is Skip's reimplementation of SwiftUI for Android using Jetpack Compose. It provides a SwiftUI-compatible API layer that renders natively on Android.

## Supported SwiftUI Components

### Views
| SwiftUI | SkipUI Support | Notes |
|---------|---------------|-------|
| `Text` | ✅ Full | Including modifiers, markdown |
| `Image` | ✅ Full | SF Symbols mapped to Material icons |
| `Button` | ✅ Full | |
| `Label` | ✅ Full | |
| `TextField` | ✅ Full | |
| `SecureField` | ✅ Full | |
| `TextEditor` | ✅ Full | |
| `Toggle` | ✅ Full | |
| `Picker` | ✅ Full | |
| `DatePicker` | ✅ Full | |
| `Slider` | ✅ Full | |
| `Stepper` | ✅ Full | |
| `ProgressView` | ✅ Full | |
| `Link` | ✅ Full | |
| `ShareLink` | ✅ Partial | |
| `Map` | ✅ Via SkipKit | |
| `WebView` | ✅ Via SkipWeb | |
| `VideoPlayer` | ✅ Via SkipAV | |
| `Canvas` | ❌ | Use `ComposeView` alternative |

### Layout
| SwiftUI | SkipUI Support | Notes |
|---------|---------------|-------|
| `VStack` | ✅ Full | |
| `HStack` | ✅ Full | |
| `ZStack` | ✅ Full | |
| `LazyVStack` | ✅ Full | |
| `LazyHStack` | ✅ Full | |
| `LazyVGrid` | ✅ Full | |
| `LazyHGrid` | ✅ Full | |
| `Grid` | ✅ Full | |
| `ScrollView` | ✅ Full | |
| `List` | ✅ Full | |
| `Form` | ✅ Full | |
| `Section` | ✅ Full | |
| `Spacer` | ✅ Full | |
| `Divider` | ✅ Full | |
| `GeometryReader` | ✅ Full | |
| `ViewThatFits` | ✅ Full | |

### Navigation
| SwiftUI | SkipUI Support | Notes |
|---------|---------------|-------|
| `NavigationStack` | ✅ Full | |
| `NavigationSplitView` | ✅ Partial | |
| `NavigationLink` | ✅ Full | |
| `TabView` | ✅ Full | |
| `.sheet()` | ✅ Full | |
| `.fullScreenCover()` | ✅ Full | |
| `.alert()` | ✅ Full | |
| `.confirmationDialog()` | ✅ Full | |
| `.popover()` | ✅ Partial | Shows as dialog on Android |
| `.navigationDestination()` | ✅ Full | |

### Modifiers
| SwiftUI | SkipUI Support | Notes |
|---------|---------------|-------|
| `.frame()` | ✅ Full | |
| `.padding()` | ✅ Full | |
| `.background()` | ✅ Full | |
| `.foregroundStyle()` | ✅ Full | |
| `.font()` | ✅ Full | |
| `.opacity()` | ✅ Full | |
| `.clipShape()` | ✅ Full | |
| `.cornerRadius()` | ✅ Full | |
| `.shadow()` | ✅ Full | |
| `.overlay()` | ✅ Full | |
| `.border()` | ✅ Full | |
| `.rotationEffect()` | ✅ Full | |
| `.scaleEffect()` | ✅ Full | |
| `.offset()` | ✅ Full | |
| `.onTapGesture()` | ✅ Full | |
| `.onLongPressGesture()` | ✅ Full | |
| `.gesture()` | ✅ Partial | Basic gestures work |
| `.animation()` | ✅ Full | |
| `.transition()` | ✅ Partial | |
| `.task()` | ✅ Full | |
| `.onAppear()` | ✅ Full | |
| `.onDisappear()` | ✅ Full | |
| `.environment()` | ✅ Full | |
| `.environmentObject()` | ✅ Full | |
| `.toolbar()` | ✅ Full | |
| `.searchable()` | ✅ Full | |
| `.refreshable()` | ✅ Full | |
| `.swipeActions()` | ✅ Partial | |

## ComposeView Integration

### In Skip Fuse (Native) Mode
Use `ComposeView` to embed Jetpack Compose UI within SwiftUI:

```swift
import SkipFuse

struct MyView: View {
    var body: some View {
        VStack {
            Text("SwiftUI content")

            #if os(Android)
            ComposeView { context in
                // Direct Jetpack Compose code
                androidx.compose.material3.Text("Native Compose!")
            }
            #endif
        }
    }
}
```

### In Skip Lite (Transpiled) Mode
In transpiled mode, `ComposeView` works differently:

```swift
#if SKIP
import androidx.compose.runtime.Composable
import androidx.compose.material3.*

struct MyComposeContent: View {
    @Composable override func ComposeContent(context: ComposeContext) {
        Text("Direct Compose in transpiled mode")
    }
}
#endif
```

## composeModifier

Apply Jetpack Compose modifiers to SwiftUI views:

```swift
Text("Hello")
    #if os(Android)
    .composeModifier { modifier in
        modifier.testTag("greeting_text")
    }
    #endif
```

## Material 3 Customization

SkipUI uses Material 3 on Android. Customize the theme:

```swift
#if os(Android)
// In your App or root view
MaterialTheme(
    colorScheme: MaterialColorScheme(
        primary: Color.blue,
        secondary: Color.green
    )
)
#endif
```

## Images and SF Symbols

SkipUI maps SF Symbols to Material Icons on Android:

```swift
Image(systemName: "heart.fill")  // Maps to Material "favorite" icon
Image(systemName: "gear")        // Maps to Material "settings" icon
```

For custom images:
```swift
// Place in Sources/MyModule/Resources/
Image("my_custom_image", bundle: .module)
```

### AsyncImage
```swift
AsyncImage(url: URL(string: "https://example.com/image.jpg")) { image in
    image.resizable().aspectRatio(contentMode: .fit)
} placeholder: {
    ProgressView()
}
```

## Animation

Basic animations work across platforms:

```swift
struct AnimatedView: View {
    @State private var isExpanded = false

    var body: some View {
        VStack {
            Rectangle()
                .frame(width: isExpanded ? 200 : 100, height: 50)
                .animation(.easeInOut(duration: 0.3), value: isExpanded)

            Button("Toggle") {
                isExpanded.toggle()
            }
        }
    }
}
```

Supported animation types:
- `.easeIn`, `.easeOut`, `.easeInOut`
- `.linear`
- `.spring()`
- `withAnimation { }`

## Navigation Patterns

### NavigationStack with navigationDestination
```swift
struct ContentView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            List(items) { item in
                NavigationLink(value: item) {
                    Text(item.name)
                }
            }
            .navigationDestination(for: Item.self) { item in
                DetailView(item: item)
            }
        }
    }
}
```

### TabView
```swift
TabView {
    HomeView()
        .tabItem {
            Label("Home", systemImage: "house")
        }
    SettingsView()
        .tabItem {
            Label("Settings", systemImage: "gear")
        }
}
```

## Lists and ForEach

```swift
List {
    ForEach(items) { item in
        HStack {
            Text(item.name)
            Spacer()
            Text(item.detail)
        }
    }
    .onDelete(perform: deleteItems)
    .onMove(perform: moveItems)
}
.listStyle(.plain)
```

## Gestures

```swift
// Tap
Text("Tap me")
    .onTapGesture { print("Tapped") }

// Long press
Text("Long press")
    .onLongPressGesture { print("Long pressed") }

// Drag gesture
Rectangle()
    .gesture(
        DragGesture()
            .onChanged { value in offset = value.translation }
            .onEnded { _ in offset = .zero }
    )
```

## State Management

### @Observable (recommended)
```swift
@Observable
class ViewModel {
    var items: [Item] = []
    var isLoading = false

    func loadItems() async { ... }
}

struct MyView: View {
    @State private var viewModel = ViewModel()

    var body: some View {
        List(viewModel.items) { item in
            Text(item.name)
        }
        .task { await viewModel.loadItems() }
    }
}
```

### @ObservableObject (legacy, being migrated)
```swift
class ViewModel: ObservableObject {
    @Published var items: [Item] = []
}

struct MyView: View {
    @StateObject private var viewModel = ViewModel()
    // ...
}
```

### Environment
```swift
// Define
@Observable
class AppSettings {
    var theme: Theme = .light
}

// Inject
ContentView()
    .environment(appSettings)

// Use
struct ChildView: View {
    @Environment(AppSettings.self) private var settings
}
```

## Tips for Cross-Platform UI

1. **Test on both platforms** — UI that looks good on iOS may need adjustment on Android
2. **Use semantic colors** — `.primary`, `.secondary` adapt to both platforms
3. **SF Symbols** — not all symbols have Material equivalents; test on Android
4. **Haptics** — `UIImpactFeedbackGenerator` is iOS-only; guard with `#if !os(Android)`
5. **Safe areas** — handled automatically but may differ; test edge cases
6. **Keyboard avoidance** — works differently on Android; test text input views
7. **Pull to refresh** — use `.refreshable()` which maps to Android's SwipeRefreshLayout
