# Chapter 11: Advanced Topics — The Showstopper Knowledge

> *"This is the chapter that makes interviewers lean forward in their chair."*

---

## 11.1 Custom Painting — Drawing Like Picasso

`CustomPainter` gives you a raw canvas. You can draw anything.

```dart
class WavePainter extends CustomPainter {
  final double animationValue;
  
  WavePainter(this.animationValue);
  
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.blue
      ..style = PaintingStyle.fill;
    
    final path = Path();
    path.moveTo(0, size.height * 0.7);
    
    // Draw a smooth wave
    for (double i = 0; i <= size.width; i++) {
      path.lineTo(
        i,
        size.height * 0.7 +
            sin((i / size.width * 2 * pi) + (animationValue * 2 * pi)) * 20,
      );
    }
    
    path.lineTo(size.width, size.height);
    path.lineTo(0, size.height);
    path.close();
    
    canvas.drawPath(path, paint);
  }
  
  @override
  bool shouldRepaint(WavePainter oldDelegate) {
    return animationValue != oldDelegate.animationValue;
  }
}

// Usage
CustomPaint(
  painter: WavePainter(animationValue),
  size: Size(double.infinity, 200),
)
```

### Canvas Operations

```dart
@override
void paint(Canvas canvas, Size size) {
  final paint = Paint()
    ..color = Colors.red
    ..strokeWidth = 2.0
    ..style = PaintingStyle.stroke; // or PaintingStyle.fill
  
  // Shapes
  canvas.drawLine(Offset(0, 0), Offset(100, 100), paint);
  canvas.drawRect(Rect.fromLTWH(10, 10, 100, 50), paint);
  canvas.drawRRect(RRect.fromRectAndRadius(rect, Radius.circular(12)), paint);
  canvas.drawCircle(Offset(50, 50), 30, paint);
  canvas.drawOval(Rect.fromLTWH(10, 10, 100, 60), paint);
  canvas.drawArc(rect, startAngle, sweepAngle, useCenter, paint);
  
  // Path (for complex shapes)
  final path = Path()
    ..moveTo(0, 0)
    ..lineTo(100, 0)
    ..quadraticBezierTo(150, 50, 100, 100) // Smooth curve
    ..cubicTo(80, 120, 50, 80, 0, 100)     // Complex curve
    ..close();
  canvas.drawPath(path, paint);
  
  // Text
  final textPainter = TextPainter(
    text: TextSpan(text: 'Hello', style: TextStyle(color: Colors.black, fontSize: 20)),
    textDirection: TextDirection.ltr,
  );
  textPainter.layout();
  textPainter.paint(canvas, Offset(10, 10));
  
  // Transforms
  canvas.save();
  canvas.translate(100, 100);
  canvas.rotate(pi / 4);
  canvas.scale(2.0);
  canvas.drawCircle(Offset.zero, 20, paint);
  canvas.restore();
  
  // Clipping
  canvas.clipRect(Rect.fromLTWH(0, 0, 200, 200));
  canvas.clipRRect(RRect.fromRectAndRadius(rect, Radius.circular(20)));
  canvas.clipPath(path);
}
```

### `shouldRepaint` — Performance Critical!

```dart
@override
bool shouldRepaint(MyPainter oldDelegate) {
  // Return true ONLY if data changed — avoids unnecessary repaints
  return oldDelegate.value != value || oldDelegate.color != color;
}
```

---

## 11.2 Slivers — The Ultimate Scroll Weapon

Slivers are the **building blocks** of scrollable areas. `ListView`, `GridView`, `PageView` — they're all built on slivers.

### Why Slivers?

```dart
// ❌ Can't mix different scroll behaviors easily
Column(
  children: [
    // Want this to scroll away
    Header(),
    // Want this to stick
    TabBar(),
    // Want this to be a grid
    GridView(),
  ],
)

// ✅ Slivers can do ALL of this
CustomScrollView(
  slivers: [
    SliverAppBar(
      expandedHeight: 200,
      floating: true,          // Appears on scroll-up
      pinned: true,            // Stays visible when collapsed
      snap: true,              // Snaps to full/collapsed
      flexibleSpace: FlexibleSpaceBar(
        title: Text('My App'),
        background: Image.network('...', fit: BoxFit.cover),
      ),
    ),
    
    SliverPersistentHeader(
      pinned: true, // Sticks at top when scrolled
      delegate: _StickyTabBarDelegate(
        child: TabBar(tabs: [...]),
      ),
    ),
    
    SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) => ListTile(title: Text('Item $index')),
        childCount: 20,
      ),
    ),
    
    SliverGrid(
      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        mainAxisSpacing: 8,
        crossAxisSpacing: 8,
      ),
      delegate: SliverChildBuilderDelegate(
        (context, index) => Card(child: Center(child: Text('$index'))),
        childCount: 20,
      ),
    ),
    
    SliverToBoxAdapter(
      child: Container(
        height: 100,
        child: Text('Any widget here!'),
      ),
    ),
    
    SliverFillRemaining(
      hasScrollBody: false,
      child: Center(child: Text('End of content')),
    ),
  ],
)
```

### Sliver Types Cheat Sheet

```dart
SliverList              // Scrollable list of children
SliverGrid              // Scrollable grid of children
SliverAppBar            // Collapsing/floating/pinning app bar
SliverPersistentHeader  // Header that can resize and stick
SliverToBoxAdapter      // Wraps any regular widget for use in slivers
SliverFillRemaining     // Fills remaining space
SliverPadding           // Padding between slivers
SliverFillViewport      // Each child fills the viewport
SliverFixedExtentList   // Like SliverList but fixed item height (faster!)
SliverAnimatedList      // Animated insert/remove
SliverAnimatedOpacity   // Animated opacity for slivers
SliverVisibility        // Show/hide slivers
```

### Custom SliverPersistentHeaderDelegate

```dart
class _StickyHeaderDelegate extends SliverPersistentHeaderDelegate {
  final Widget child;
  final double height;
  
  _StickyHeaderDelegate({required this.child, this.height = 60});
  
  @override
  Widget build(context, double shrinkOffset, bool overlapsContent) {
    return SizedBox.expand(child: child);
  }
  
  @override
  double get maxExtent => height;
  
  @override
  double get minExtent => height;
  
  @override
  bool shouldRebuild(covariant _StickyHeaderDelegate oldDelegate) {
    return child != oldDelegate.child || height != oldDelegate.height;
  }
}
```

---

## 11.3 Animations Deep Dive

### The Animation Stack

```
┌──────────────────────────────────────────────────────────┐
│  Level 3: Implicit Animations (Easiest)                  │
│  AnimatedContainer, AnimatedOpacity, AnimatedPadding...   │
│  "Just change a value, Flutter handles the animation"    │
├──────────────────────────────────────────────────────────┤
│  Level 2: Explicit Animations (Medium)                   │
│  AnimationController + Tween + AnimatedBuilder            │
│  "Full control over timing, curves, and values"           │
├──────────────────────────────────────────────────────────┤
│  Level 1: Custom Animations (Advanced)                   │
│  CustomPainter, Canvas, Physics-based, Rive              │
│  "Draw frame-by-frame, simulate physics"                  │
└──────────────────────────────────────────────────────────┘
```

### Explicit Animation — The Full Picture

```dart
class _PulseState extends State<PulseWidget>
    with SingleTickerProviderStateMixin {
  
  late final AnimationController _controller;
  late final Animation<double> _scaleAnimation;
  late final Animation<Color?> _colorAnimation;
  
  @override
  void initState() {
    super.initState();
    
    _controller = AnimationController(
      vsync: this,    // TickerProvider — syncs with screen refresh
      duration: Duration(seconds: 2),
    );
    
    // Tween defines the value range
    _scaleAnimation = Tween<double>(begin: 1.0, end: 1.5).animate(
      CurvedAnimation(parent: _controller, curve: Curves.elasticOut),
    );
    
    _colorAnimation = ColorTween(begin: Colors.blue, end: Colors.red).animate(
      CurvedAnimation(parent: _controller, curve: Curves.easeInOut),
    );
    
    // Control
    _controller.repeat(reverse: true);
    // _controller.forward();
    // _controller.reverse();
    // _controller.animateTo(0.5);
    // _controller.fling();
  }
  
  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      child: const Icon(Icons.favorite, size: 50), // Not rebuilt!
      builder: (context, child) {
        return Transform.scale(
          scale: _scaleAnimation.value,
          child: ColorFiltered(
            colorFilter: ColorFilter.mode(
              _colorAnimation.value!,
              BlendMode.srcIn,
            ),
            child: child,
          ),
        );
      },
    );
  }
  
  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### Staggered Animations

```dart
// Multiple animations with different timings on ONE controller
class _StaggerState extends State<StaggerWidget>
    with SingleTickerProviderStateMixin {
  
  late final AnimationController _controller;
  late final Animation<double> _opacity;
  late final Animation<Offset> _slide;
  late final Animation<double> _scale;
  
  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: Duration(milliseconds: 1500),
      vsync: this,
    );
    
    // Each animation covers a PORTION of the controller's timeline
    _opacity = Tween(begin: 0.0, end: 1.0).animate(
      CurvedAnimation(parent: _controller, curve: Interval(0.0, 0.3)),
    );
    
    _slide = Tween(begin: Offset(0, 0.5), end: Offset.zero).animate(
      CurvedAnimation(parent: _controller, curve: Interval(0.2, 0.6, curve: Curves.easeOut)),
    );
    
    _scale = Tween(begin: 0.5, end: 1.0).animate(
      CurvedAnimation(parent: _controller, curve: Interval(0.4, 1.0, curve: Curves.elasticOut)),
    );
    
    _controller.forward();
  }
  
  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      builder: (_, __) => Opacity(
        opacity: _opacity.value,
        child: SlideTransition(
          position: _slide,
          child: ScaleTransition(
            scale: _scale,
            child: Card(child: Text('Staggered!')),
          ),
        ),
      ),
    );
  }
}
```

### TweenAnimationBuilder — Implicit + Control

```dart
// Like implicit animations but with more control
TweenAnimationBuilder<double>(
  tween: Tween(begin: 0, end: targetValue),
  duration: Duration(milliseconds: 500),
  curve: Curves.easeInOut,
  builder: (context, value, child) {
    return Transform.rotate(
      angle: value * 2 * pi,
      child: child,
    );
  },
  child: Icon(Icons.refresh),
  onEnd: () => print('Animation complete!'),
)
```

---

## 11.4 Flavors / Build Configurations

### Android Flavors

```groovy
// android/app/build.gradle
android {
    flavorDimensions "environment"
    
    productFlavors {
        dev {
            dimension "environment"
            applicationIdSuffix ".dev"
            versionNameSuffix "-dev"
            resValue "string", "app_name", "MyApp DEV"
        }
        staging {
            dimension "environment"
            applicationIdSuffix ".staging"
            versionNameSuffix "-staging"
            resValue "string", "app_name", "MyApp STAGING"
        }
        prod {
            dimension "environment"
            resValue "string", "app_name", "MyApp"
        }
    }
}
```

### Dart-Define Approach (Simpler)

```dart
// In Dart code
class AppConfig {
  static const environment = String.fromEnvironment('ENVIRONMENT', defaultValue: 'dev');
  static const apiBaseUrl = String.fromEnvironment('API_URL');
  
  static bool get isDev => environment == 'dev';
  static bool get isProd => environment == 'prod';
}

// Run with:
// flutter run --dart-define=ENVIRONMENT=dev --dart-define=API_URL=https://dev-api.example.com
// flutter run --dart-define=ENVIRONMENT=prod --dart-define=API_URL=https://api.example.com

// Or use --dart-define-from-file:
// flutter run --dart-define-from-file=config/dev.json
```

```json
// config/dev.json
{
  "ENVIRONMENT": "dev",
  "API_URL": "https://dev-api.example.com",
  "ENABLE_LOGGING": "true"
}
```

---

## 11.5 Localization & Internationalization

```dart
// 1. Add dependencies
// flutter_localizations (part of Flutter SDK)
// intl package

// 2. pubspec.yaml
flutter:
  generate: true

// 3. l10n.yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart

// 4. lib/l10n/app_en.arb
{
  "@@locale": "en",
  "hello": "Hello, {name}!",
  "@hello": {
    "placeholders": {
      "name": { "type": "String" }
    }
  },
  "itemCount": "{count, plural, =0{No items} =1{1 item} other{{count} items}}",
  "@itemCount": {
    "placeholders": {
      "count": { "type": "int" }
    }
  }
}

// 5. lib/l10n/app_ar.arb (Arabic)
{
  "@@locale": "ar",
  "hello": "!مرحبا، {name}",
  "itemCount": "{count, plural, =0{لا عناصر} =1{عنصر واحد} other{{count} عناصر}}"
}

// 6. Usage
Text(AppLocalizations.of(context)!.hello('Ikram'))
Text(AppLocalizations.of(context)!.itemCount(5))
```

---

## 11.6 Theming & Design Systems

```dart
// Custom theme with Material 3
final theme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.blue,
    brightness: Brightness.light,
  ),
  textTheme: TextTheme(
    displayLarge: GoogleFonts.poppins(fontSize: 32, fontWeight: FontWeight.bold),
    bodyLarge: GoogleFonts.inter(fontSize: 16),
    labelLarge: GoogleFonts.inter(fontSize: 14, fontWeight: FontWeight.w600),
  ),
  elevatedButtonTheme: ElevatedButtonThemeData(
    style: ElevatedButton.styleFrom(
      padding: EdgeInsets.symmetric(horizontal: 24, vertical: 12),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
  ),
  cardTheme: CardTheme(
    elevation: 2,
    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
  ),
);

// Theme Extensions — Custom theme properties
@immutable
class AppColors extends ThemeExtension<AppColors> {
  final Color? success;
  final Color? warning;
  final Color? danger;
  
  const AppColors({this.success, this.warning, this.danger});
  
  @override
  AppColors copyWith({Color? success, Color? warning, Color? danger}) {
    return AppColors(
      success: success ?? this.success,
      warning: warning ?? this.warning,
      danger: danger ?? this.danger,
    );
  }
  
  @override
  AppColors lerp(ThemeExtension<AppColors>? other, double t) {
    if (other is! AppColors) return this;
    return AppColors(
      success: Color.lerp(success, other.success, t),
      warning: Color.lerp(warning, other.warning, t),
      danger: Color.lerp(danger, other.danger, t),
    );
  }
}

// Register
ThemeData(
  extensions: [
    AppColors(
      success: Colors.green,
      warning: Colors.orange,
      danger: Colors.red,
    ),
  ],
)

// Use
final appColors = Theme.of(context).extension<AppColors>()!;
Container(color: appColors.success)
```

---

## 11.7 CI/CD for Flutter

### GitHub Actions

```yaml
# .github/workflows/flutter.yml
name: Flutter CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'
      
      - name: Install dependencies
        run: flutter pub get
      
      - name: Analyze
        run: flutter analyze
      
      - name: Run tests
        run: flutter test --coverage
      
      - name: Build APK
        run: flutter build apk --release
      
      - name: Build iOS
        if: runner.os == 'macOS'
        run: flutter build ios --release --no-codesign

  build-android:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
      - run: flutter build appbundle --release
      - uses: actions/upload-artifact@v3
        with:
          name: release-aab
          path: build/app/outputs/bundle/release/app-release.aab
```

### Fastlane Integration

```ruby
# fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Deploy to Google Play Internal Test"
  lane :internal do
    sh "flutter build appbundle --release"
    upload_to_play_store(
      track: 'internal',
      aab: '../build/app/outputs/bundle/release/app-release.aab'
    )
  end
end

platform :ios do
  desc "Deploy to TestFlight"
  lane :beta do
    sh "flutter build ios --release"
    build_app(workspace: "Runner.xcworkspace", scheme: "Runner")
    upload_to_testflight
  end
end
```

---

## 11.8 Method Channels Best Practices

```dart
// Organize platform code with a service pattern
class NativeServices {
  static const _channel = MethodChannel('com.app/services');
  
  // Singleton pattern
  static final NativeServices _instance = NativeServices._();
  factory NativeServices() => _instance;
  NativeServices._() {
    // Handle calls FROM native
    _channel.setMethodCallHandler(_handleNativeCall);
  }
  
  Future<dynamic> _handleNativeCall(MethodCall call) async {
    switch (call.method) {
      case 'onDeepLink':
        _deepLinkController.add(call.arguments as String);
        return null;
      default:
        throw MissingPluginException();
    }
  }
  
  final _deepLinkController = StreamController<String>.broadcast();
  Stream<String> get deepLinks => _deepLinkController.stream;
}
```

---

## Chapter 11 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | What is CustomPainter? | Widget that gives you a raw Canvas to draw shapes, paths, text |
| 2 | What is `shouldRepaint`? | Determines if the CustomPainter needs to redraw — return false if data unchanged |
| 3 | What are Slivers? | Building blocks of scrollable areas; enable complex scroll layouts |
| 4 | SliverAppBar modes? | floating (show on scroll-up), pinned (always visible), snap (snap to full/collapsed) |
| 5 | Implicit vs Explicit animation? | Implicit = auto (AnimatedContainer), Explicit = manual control (AnimationController) |
| 6 | What is `vsync`? | TickerProvider that syncs animation with screen refresh rate |
| 7 | How to support multiple environments? | Flavors (Android/iOS) or `--dart-define` for Dart-level config |
| 8 | What are ThemeExtensions? | Custom theme properties beyond Material's built-in color/text themes |

---

> **Final Chapter:** The **Interview Question Bank** — 100+ questions organized by difficulty with concise answers. Your last-minute revision companion.
