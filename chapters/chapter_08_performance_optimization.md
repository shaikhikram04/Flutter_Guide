# Chapter 8: Performance & Optimization — The Art of Smooth

> *"A feature that lags is worse than a feature that doesn't exist. Users don't forgive jank."*

---

## 8.1 The Performance Mindset

Performance optimization follows the **80/20 rule**: 80% of jank comes from 20% of your code. Don't optimize blindly — **measure first, optimize second.**

```
The Optimization Workflow:
1. Build the feature
2. Profile it (DevTools)
3. Identify the bottleneck
4. Fix the bottleneck
5. Re-profile to confirm improvement
6. Repeat

NEVER: "I think this might be slow, let me optimize it preemptively."
ALWAYS: "DevTools shows this rebuild takes 23ms. Let me fix it."
```

---

## 8.2 Build Optimization — Minimize Rebuilds

### The #1 Rule: Push State Down

```dart
// ❌ BAD — Entire screen rebuilds when counter changes
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  int _count = 0;
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My App')),    // Rebuilt unnecessarily!
      body: Column(
        children: [
          ExpensiveWidget(),                     // Rebuilt unnecessarily!
          HeavyList(),                           // Rebuilt unnecessarily!
          Text('$_count'),                       // Only this needed update
          ElevatedButton(
            onPressed: () => setState(() => _count++),
            child: Text('Increment'),
          ),
        ],
      ),
    );
  }
}

// ✅ GOOD — Only the counter widget rebuilds
class MyScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My App')),
      body: Column(
        children: [
          ExpensiveWidget(),
          HeavyList(),
          CounterWidget(),  // State pushed down to here
        ],
      ),
    );
  }
}

class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('$_count'),
        ElevatedButton(
          onPressed: () => setState(() => _count++),
          child: Text('Increment'),
        ),
      ],
    );
  }
}
```

### Use `const` Constructors Aggressively

```dart
// ❌ Every rebuild creates new widget objects
Column(
  children: [
    Text('Hello'),           // New object every build
    Icon(Icons.star),        // New object every build
    SizedBox(height: 16),    // New object every build
  ],
)

// ✅ const widgets are created once and reused
Column(
  children: [
    const Text('Hello'),           // Same object, skipped in diffing
    const Icon(Icons.star),        // Same object, skipped in diffing
    const SizedBox(height: 16),    // Same object, skipped in diffing
  ],
)
```

**How `const` helps performance:**
1. The widget object is canonicalized (single instance in memory)
2. During reconciliation, Flutter checks `identical(oldWidget, newWidget)` — if true, the entire subtree is skipped
3. Zero cost to "rebuild" a const widget — it's literally the same object

### The `child` Parameter Pattern

```dart
// ❌ BAD — AnimatedBuilder rebuilds the child on every tick
AnimatedBuilder(
  animation: _controller,
  builder: (context, _) {
    return Transform.rotate(
      angle: _controller.value * 2 * pi,
      child: ExpensiveWidget(), // Rebuilt 60 times/second! 😱
    );
  },
)

// ✅ GOOD — Use the child parameter
AnimatedBuilder(
  animation: _controller,
  child: ExpensiveWidget(), // Built ONCE, passed through
  builder: (context, child) {
    return Transform.rotate(
      angle: _controller.value * 2 * pi,
      child: child, // Reused, not rebuilt!
    );
  },
)
```

This pattern exists on: `AnimatedBuilder`, `ValueListenableBuilder`, `Consumer`, `BlocBuilder`, and many more.

---

## 8.3 Layout Optimization

### Avoid `IntrinsicHeight` and `IntrinsicWidth`

```dart
// ❌ These cause TWO layout passes (O(2^n) in worst case!)
IntrinsicHeight(
  child: Row(
    children: [
      Container(color: Colors.red, width: 100),
      Container(color: Colors.blue, width: 200),
    ],
  ),
)

// ✅ Use constraints, Expanded, or fixed sizes instead
SizedBox(
  height: 100,
  child: Row(
    children: [
      Container(color: Colors.red, width: 100),
      Container(color: Colors.blue, width: 200),
    ],
  ),
)
```

### Use `SizedBox` over `Container` When Possible

```dart
// ❌ Container is a COMPOSED widget (Padding + Decoration + constraints + etc.)
Container(width: 100, height: 50)

// ✅ SizedBox is a single RenderObject — simpler, faster
SizedBox(width: 100, height: 50)

// ❌ Container for spacing
Container(height: 16)

// ✅ SizedBox for spacing (or const!)
const SizedBox(height: 16)

// Even better for common spacings:
// Create constants:
class AppSpacing {
  static const gap4 = SizedBox(height: 4);
  static const gap8 = SizedBox(height: 8);
  static const gap16 = SizedBox(height: 16);
  static const gap32 = SizedBox(height: 32);
}
```

---

## 8.4 List Optimization

### ListView.builder vs ListView

```dart
// ❌ BAD — Creates ALL 10,000 items immediately
ListView(
  children: List.generate(10000, (i) => ListTile(title: Text('Item $i'))),
)

// ✅ GOOD — Creates items ON DEMAND (only visible ones + buffer)
ListView.builder(
  itemCount: 10000,
  itemBuilder: (context, index) => ListTile(title: Text('Item $index')),
)
```

`ListView.builder` uses a **sliver-based lazy rendering** system. Only items visible on screen (plus a small buffer) are actually built and laid out.

### `itemExtent` — Free Performance

```dart
// ❌ Without itemExtent — Flutter must layout each item to know its height
ListView.builder(
  itemCount: 10000,
  itemBuilder: (_, i) => SizedBox(height: 56, child: ListTile(title: Text('$i'))),
)

// ✅ With itemExtent — Flutter knows heights without layout!
ListView.builder(
  itemCount: 10000,
  itemExtent: 56, // Each item is exactly 56px tall
  itemBuilder: (_, i) => ListTile(title: Text('$i')),
)
// Scrolling to item #5000? Flutter instantly calculates: 5000 * 56 = 280,000px offset
// No need to layout items 0-4999!
```

### Use `const` Widgets in Lists

```dart
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(
      leading: const Icon(Icons.person), // const — one instance for all items!
      title: Text(items[index].name),
      trailing: const Icon(Icons.chevron_right), // const too!
    );
  },
)
```

### `AutomaticKeepAliveClientMixin` — Preserving List Item State

```dart
class _ItemState extends State<Item> with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true; // Keep this item alive when scrolled off-screen
  
  @override
  Widget build(BuildContext context) {
    super.build(context); // Must call super.build!
    return ExpensiveContent();
  }
}
```

---

## 8.5 Image Optimization

```dart
// ❌ Loading a 4000x3000 image for a 100x100 thumbnail
Image.network('https://example.com/huge_photo.jpg')

// ✅ Resize on load — saves memory dramatically
Image.network(
  'https://example.com/huge_photo.jpg',
  cacheWidth: 200,    // Decode at this width
  cacheHeight: 200,   // Maximum decoded size
  // The full image is NOT kept in memory — only the resized version
)

// ✅ Use cached_network_image for disk caching
CachedNetworkImage(
  imageUrl: 'https://example.com/photo.jpg',
  placeholder: (_, __) => CircularProgressIndicator(),
  errorWidget: (_, __, ___) => Icon(Icons.error),
  memCacheWidth: 200,
  memCacheHeight: 200,
)

// Precache images
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  precacheImage(NetworkImage('https://example.com/hero.jpg'), context);
}
```

### Memory Impact of Images

```
A 4000×3000 pixel image at 32 bits/pixel:
4000 × 3000 × 4 bytes = 48 MB in memory! 😱

With cacheWidth: 400, cacheHeight: 300:
400 × 300 × 4 bytes = 480 KB in memory ✅

That's a 100x reduction!
```

---

## 8.6 Animation Performance

### Use `AnimatedFoo` Widgets for Implicit Animations

```dart
// These handle everything automatically — transition smoothly on property change
AnimatedContainer(
  duration: Duration(milliseconds: 300),
  curve: Curves.easeInOut,
  width: _expanded ? 200 : 100,
  height: _expanded ? 200 : 100,
  color: _expanded ? Colors.blue : Colors.red,
)

AnimatedOpacity(duration: Duration(milliseconds: 200), opacity: _visible ? 1.0 : 0.0)
AnimatedPadding(duration: Duration(milliseconds: 200), padding: EdgeInsets.all(_big ? 32 : 8))
AnimatedPositioned(duration: Duration(milliseconds: 300), left: _moved ? 100 : 0)
AnimatedSwitcher(duration: Duration(milliseconds: 300), child: _current) // Widget transitions
```

### For Explicit Animations — Keep It Efficient

```dart
// ✅ GOOD — Only the animated part rebuilds
class _MyState extends State<MyWidget> with SingleTickerProviderStateMixin {
  late final _controller = AnimationController(
    vsync: this,
    duration: Duration(seconds: 1),
  );
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        const Header(),  // Doesn't rebuild during animation
        AnimatedBuilder(
          animation: _controller,
          child: const ExpensiveChild(), // Built once
          builder: (_, child) => Opacity(
            opacity: _controller.value,
            child: child,
          ),
        ),
        const Footer(), // Doesn't rebuild during animation
      ],
    );
  }
  
  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### Avoid Opacity Widget — Use AnimatedOpacity or FadeTransition

```dart
// ❌ Opacity widget triggers saveLayer (expensive!)
Opacity(opacity: 0.5, child: ExpensiveWidget())

// ✅ FadeTransition is more efficient for animations
FadeTransition(opacity: _animation, child: ExpensiveWidget())

// ✅ Or just set color opacity for simple cases
Container(color: Colors.red.withValues(alpha: 0.5))
```

---

## 8.7 DevTools — Your Performance Microscope

### Performance Overlay

```dart
MaterialApp(
  showPerformanceOverlay: true, // Shows GPU/UI thread graphs
  // Green bar = frame rendered in time
  // Red bar = frame took too long (JANK!)
)
```

### Flutter DevTools Features

```
┌─────────────────────────────────────────────────────────────┐
│  FLUTTER DEVTOOLS                                           │
│                                                             │
│  ┌─────────────────────┐  ┌──────────────────────┐         │
│  │  Widget Inspector    │  │  Performance View     │        │
│  │  - Widget tree       │  │  - Frame chart        │        │
│  │  - Properties        │  │  - CPU flame chart    │        │
│  │  - Layout explorer   │  │  - Timeline events    │        │
│  │  - Widget rebuilds   │  │  - Jank detection     │        │
│  └─────────────────────┘  └──────────────────────┘         │
│                                                             │
│  ┌─────────────────────┐  ┌──────────────────────┐         │
│  │  Memory View         │  │  Network View         │        │
│  │  - Heap snapshot     │  │  - HTTP requests      │        │
│  │  - Allocation trace  │  │  - Response times     │        │
│  │  - Memory leaks      │  │  - Request/Response   │        │
│  │  - GC events         │  │    bodies             │        │
│  └─────────────────────┘  └──────────────────────┘         │
│                                                             │
│  ┌─────────────────────┐  ┌──────────────────────┐         │
│  │  CPU Profiler        │  │  Logging View         │        │
│  │  - Flame chart       │  │  - Debug prints       │        │
│  │  - Bottom-up view    │  │  - Framework logs     │        │
│  │  - Call tree         │  │  - Filtered logs      │        │
│  └─────────────────────┘  └──────────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

### Profiling Commands

```bash
# Run in profile mode (for accurate performance data)
flutter run --profile

# Build in release mode
flutter build apk --release
flutter build ios --release

# Analyze APK size
flutter build apk --analyze-size

# Record Skia operations
flutter screenshot --type=skia
flutter run --trace-skia
```

### Track Widget Rebuilds

```dart
// In debug mode, add this to any widget:
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    debugPrint('MyWidget built!'); // See how often it rebuilds
    return Container();
  }
}

// Or use DevTools Widget Inspector > "Track Widget Rebuilds"
// It highlights widgets with the number of rebuilds
```

---

## 8.8 Memory Optimization

### Avoid Memory Leaks

```dart
// Common leak: Not canceling subscriptions
class _MyState extends State<MyWidget> {
  StreamSubscription? _subscription;
  Timer? _timer;
  
  @override
  void initState() {
    super.initState();
    _subscription = myStream.listen((data) {
      if (!mounted) return; // Safety check
      setState(() => _data = data);
    });
    _timer = Timer.periodic(Duration(seconds: 5), (_) => _refresh());
  }
  
  @override
  void dispose() {
    _subscription?.cancel();  // ← CRITICAL!
    _timer?.cancel();         // ← CRITICAL!
    _textController.dispose(); // ← CRITICAL!
    _focusNode.dispose();     // ← CRITICAL!
    _animController.dispose(); // ← CRITICAL!
    super.dispose();
  }
}
```

### Lazy Loading

```dart
// Don't load everything at startup
class AppInitializer {
  // ❌ Loading all data at once
  Future<void> init() async {
    await loadUsers();
    await loadProducts();
    await loadOrders();
    await loadNotifications();
    // App takes 5 seconds to start 😰
  }
  
  // ✅ Load only what's needed for the first screen
  Future<void> init() async {
    await loadUsers(); // Only what's needed for home screen
    // Load rest lazily when needed
  }
}
```

---

## 8.9 App Size Optimization

```dart
// 1. Tree shaking — automatic! Unused code is removed in release builds.

// 2. Deferred loading (lazy imports)
import 'heavy_feature.dart' deferred as heavyFeature;

Future<void> loadFeature() async {
  await heavyFeature.loadLibrary();
  heavyFeature.showFeature();
}

// 3. Use --split-debug-info to reduce release size
// flutter build apk --split-debug-info=debug-info/

// 4. Use --obfuscate for security + slight size reduction
// flutter build apk --obfuscate --split-debug-info=debug-info/

// 5. Remove unused assets from pubspec.yaml
flutter:
  assets:
    - assets/images/  # Don't include unused images!
    
// 6. Compress images — use WebP instead of PNG
// 7. Use font subsetting (enabled by default)
```

---

## 8.10 Performance Anti-Patterns Checklist

| Anti-Pattern | Fix |
|-------------|-----|
| `setState` at top of widget tree | Push state down to smallest affected widget |
| Creating `Future` in `build()` | Create in `initState`, store as field |
| Missing `const` constructors | Add `const` everywhere possible |
| Using `Opacity` widget | Use `FadeTransition` or color alpha |
| `ListView` with all children | Use `ListView.builder` for long lists |
| Full-resolution images | Use `cacheWidth`/`cacheHeight` |
| Not disposing controllers | Always dispose in `dispose()` |
| `IntrinsicHeight`/`IntrinsicWidth` | Use explicit sizes or constraints |
| Unnecessary `Container` | Use `SizedBox`, `DecoratedBox`, `Padding` directly |
| `saveLayer` (clip, opacity) | Minimize clipping; use hardware layers |

---

## Chapter 8 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | How do you find performance issues? | Flutter DevTools — Performance view, Widget rebuilds |
| 2 | How does `const` improve perf? | Canonicalized objects skip reconciliation (identical check) |
| 3 | Why `ListView.builder`? | Lazy rendering — only builds visible items |
| 4 | What is `itemExtent`? | Tells ListView exact item height — enables O(1) scroll offset |
| 5 | How to reduce image memory? | Use `cacheWidth`/`cacheHeight` to decode at display size |
| 6 | What is RepaintBoundary? | Isolates repainting to a specific subtree |
| 7 | Profile mode vs Debug? | Profile has release-like performance with some debug tools |
| 8 | Why avoid Opacity widget? | Triggers `saveLayer` = expensive off-screen buffer |

---

> **Next Chapter:** Testing — because untested code is broken code you just haven't discovered yet.
