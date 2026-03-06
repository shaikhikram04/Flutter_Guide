# Chapter 10: Platform Channels & Native Integration

> *"Flutter gives you 95% of what you need. Platform Channels give you the other 5% — where native power lives."*

---

## 10.1 Why Platform Channels?

Flutter is great, but some things require native code:
- Accessing hardware (Bluetooth, NFC, biometrics)
- Using platform-specific APIs (HealthKit, Google Fit)
- Integrating native SDKs
- Accessing platform services (battery level, device info)
- Using native UI components (maps, WebView)

```
┌─────────────────────────────────────────────────────────┐
│                    FLUTTER (Dart)                        │
│                                                         │
│  MethodChannel / EventChannel / BasicMessageChannel     │
│                        │                                │
│                  ┌─────┴─────┐                          │
│                  │  Message   │  Binary Protocol         │
│                  │  Codec     │  (StandardMessageCodec)  │
│                  └─────┬─────┘                          │
│                        │                                │
├────────────────────────┼────────────────────────────────┤
│     ANDROID (Kotlin)   │      iOS (Swift)               │
│                        │                                │
│  MethodChannel handler │   MethodChannel handler        │
│  FlutterPlugin API     │   FlutterPlugin protocol       │
└────────────────────────┴────────────────────────────────┘
```

---

## 10.2 Channel Types

### MethodChannel — Request/Response (Most Common)

Dart calls native → gets a response. Or native calls Dart → gets a response.

```dart
// ── DART SIDE ──
class BatteryService {
  static const _channel = MethodChannel('com.myapp/battery');
  
  Future<int> getBatteryLevel() async {
    try {
      final int level = await _channel.invokeMethod('getBatteryLevel');
      return level;
    } on PlatformException catch (e) {
      throw Exception('Failed to get battery level: ${e.message}');
    }
  }
  
  Future<bool> isCharging() async {
    final bool charging = await _channel.invokeMethod('isCharging');
    return charging;
  }
}
```

```kotlin
// ── ANDROID (Kotlin) ──
class MainActivity : FlutterActivity() {
    private val CHANNEL = "com.myapp/battery"
    
    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    "getBatteryLevel" -> {
                        val batteryLevel = getBatteryLevel()
                        if (batteryLevel != -1) {
                            result.success(batteryLevel)
                        } else {
                            result.error("UNAVAILABLE", "Battery level not available", null)
                        }
                    }
                    "isCharging" -> {
                        result.success(isCharging())
                    }
                    else -> result.notImplemented()
                }
            }
    }
    
    private fun getBatteryLevel(): Int {
        val batteryManager = getSystemService(BATTERY_SERVICE) as BatteryManager
        return batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
    }
}
```

```swift
// ── iOS (Swift) ──
@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
    override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        let controller = window?.rootViewController as! FlutterViewController
        let channel = FlutterMethodChannel(
            name: "com.myapp/battery",
            binaryMessenger: controller.binaryMessenger
        )
        
        channel.setMethodCallHandler { (call, result) in
            switch call.method {
            case "getBatteryLevel":
                let level = self.getBatteryLevel()
                if level == -1 {
                    result(FlutterError(code: "UNAVAILABLE", message: "Not available", details: nil))
                } else {
                    result(level)
                }
            case "isCharging":
                result(self.isCharging())
            default:
                result(FlutterMethodNotImplemented)
            }
        }
        
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }
    
    private func getBatteryLevel() -> Int {
        UIDevice.current.isBatteryMonitoringEnabled = true
        return Int(UIDevice.current.batteryLevel * 100)
    }
}
```

### EventChannel — Continuous Stream of Events

Perfect for sensor data, location updates, connectivity changes.

```dart
// ── DART SIDE ──
class SensorService {
  static const _channel = EventChannel('com.myapp/accelerometer');
  
  Stream<AccelerometerData> get accelerometerStream {
    return _channel.receiveBroadcastStream().map((event) {
      final data = event as Map;
      return AccelerometerData(
        x: data['x'] as double,
        y: data['y'] as double,
        z: data['z'] as double,
      );
    });
  }
}

// Usage in widget:
StreamBuilder<AccelerometerData>(
  stream: SensorService().accelerometerStream,
  builder: (context, snapshot) {
    if (!snapshot.hasData) return CircularProgressIndicator();
    final data = snapshot.data!;
    return Text('X: ${data.x}, Y: ${data.y}, Z: ${data.z}');
  },
)
```

```kotlin
// ── ANDROID (Kotlin) ──
class AccelerometerPlugin : EventChannel.StreamHandler {
    private var sensorManager: SensorManager? = null
    private var sensorListener: SensorEventListener? = null
    
    override fun onListen(arguments: Any?, events: EventChannel.EventSink?) {
        sensorListener = object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent?) {
                event?.let {
                    events?.success(mapOf(
                        "x" to it.values[0],
                        "y" to it.values[1],
                        "z" to it.values[2]
                    ))
                }
            }
            override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
        }
        
        val sensor = sensorManager?.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
        sensorManager?.registerListener(sensorListener, sensor, SensorManager.SENSOR_DELAY_NORMAL)
    }
    
    override fun onCancel(arguments: Any?) {
        sensorManager?.unregisterListener(sensorListener)
    }
}
```

### BasicMessageChannel — Low-Level Binary/String Messages

```dart
// For custom protocols or simple string messages
final channel = BasicMessageChannel<String>(
  'com.myapp/messages',
  StringCodec(),
);

// Send
await channel.send('Hello from Dart!');

// Receive
channel.setMessageHandler((String? message) async {
  print('Received from native: $message');
  return 'Acknowledged';
});
```

---

## 10.3 Data Types Across the Bridge

The `StandardMessageCodec` handles these type conversions:

| Dart | Android (Kotlin/Java) | iOS (Swift) |
|------|----------------------|-------------|
| `null` | `null` | `nil` (NSNull) |
| `bool` | `Boolean` | `NSNumber(booleanLiteral:)` |
| `int` | `Int` / `Long` | `NSNumber(value:)` |
| `double` | `Double` | `NSNumber(value:)` |
| `String` | `String` | `String` |
| `Uint8List` | `byte[]` | `FlutterStandardTypedData` |
| `Int32List` | `int[]` | `FlutterStandardTypedData` |
| `Float64List` | `double[]` | `FlutterStandardTypedData` |
| `List` | `ArrayList` | `NSArray` |
| `Map` | `HashMap` | `NSDictionary` |

**Interview Tip:** You can ONLY pass these serializable types through channels. No custom Dart objects — serialize to Map first!

---

## 10.4 Pigeon — Type-Safe Code Generation

Writing platform channels manually is error-prone. **Pigeon** generates type-safe code for both sides.

```dart
// pigeons/messages.dart
import 'package:pigeon/pigeon.dart';

class SearchRequest {
  String? query;
  int? limit;
}

class SearchReply {
  List<String?>? results;
  String? error;
}

@HostApi() // Dart calls Native
abstract class SearchApi {
  SearchReply search(SearchRequest request);
}

@FlutterApi() // Native calls Dart
abstract class SearchResultsApi {
  void onResultsUpdated(SearchReply reply);
}
```

```bash
# Generate code for all platforms
dart run pigeon --input pigeons/messages.dart
```

This generates:
- Dart classes with proper types
- Kotlin/Java classes for Android
- Swift/Objective-C classes for iOS
- No more string-based method names or manual type casting!

---

## 10.5 Federated Plugins Architecture

For publishing plugins that support multiple platforms:

```
my_plugin/                        # App-facing package
├── my_plugin/                    # Main package (API)
│   └── lib/
│       └── my_plugin.dart
├── my_plugin_platform_interface/ # Platform interface
│   └── lib/
│       └── my_plugin_platform_interface.dart
├── my_plugin_android/            # Android implementation
│   ├── lib/
│   └── android/
├── my_plugin_ios/                # iOS implementation
│   ├── lib/
│   └── ios/
├── my_plugin_web/                # Web implementation
│   └── lib/
└── my_plugin_windows/            # Windows implementation
    └── lib/
```

```dart
// Platform interface — abstract contract
abstract class MyPluginPlatform extends PlatformInterface {
  Future<String> getPlatformVersion();
}

// Android implementation
class MyPluginAndroid extends MyPluginPlatform {
  final methodChannel = MethodChannel('my_plugin_android');
  
  @override
  Future<String> getPlatformVersion() async {
    return await methodChannel.invokeMethod('getPlatformVersion');
  }
}

// App-facing API
class MyPlugin {
  Future<String> getPlatformVersion() {
    return MyPluginPlatform.instance.getPlatformVersion();
  }
}
```

---

## 10.6 Platform Views — Embedding Native UI

When you need to show a native view (maps, WebView, camera preview) inside Flutter:

```dart
// Android — uses AndroidView
Widget build(BuildContext context) {
  return AndroidView(
    viewType: 'native-map-view',
    onPlatformViewCreated: (id) {
      print('Native view created with id: $id');
    },
    creationParams: {'lat': 37.7749, 'lng': -122.4194},
    creationParamsCodec: StandardMessageCodec(),
  );
}

// iOS — uses UiKitView
Widget build(BuildContext context) {
  return UiKitView(
    viewType: 'native-map-view',
    onPlatformViewCreated: (id) => print('Created: $id'),
  );
}
```

### Rendering Modes

```
Hybrid Composition (Default on Android)
├── Native view rendered by Android framework
├── Composited with Flutter UI
├── Best compatibility
└── Slight performance cost

Texture Layer Hybrid Composition
├── Native view rendered to a texture
├── Better performance
├── Some compatibility issues
└── Use when performance matters

// Choose mode:
AndroidView(
  viewType: 'my-view',
  // Default is hybridComposition
)
```

---

## 10.7 FFI — Foreign Function Interface

For calling C/C++ libraries directly from Dart (no platform channel overhead):

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

// Load the native library
final nativeLib = DynamicLibrary.open('libfast_math.so');

// Bind C function: int add(int a, int b)
final add = nativeLib.lookupFunction<
  Int32 Function(Int32, Int32),  // C signature
  int Function(int, int)         // Dart signature
>('add');

// Use it!
print(add(3, 4)); // 7 — Direct C call, no message passing overhead!
```

**When to use FFI vs Platform Channels:**
- **FFI**: Call C/C++ libraries, need high performance, no platform UI needed
- **Platform Channels**: Access platform APIs (Java/Kotlin, Swift), need platform UI components

---

## Chapter 10 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | What are Platform Channels? | Message-passing mechanism between Dart and native (Android/iOS) code |
| 2 | MethodChannel vs EventChannel? | MethodChannel = request/response, EventChannel = continuous stream |
| 3 | What types can cross the bridge? | Primitives, String, List, Map, byte arrays — no custom objects |
| 4 | What is Pigeon? | Code generator for type-safe platform channel communication |
| 5 | What are Platform Views? | Native UI components embedded in Flutter's widget tree |
| 6 | What is FFI? | Direct C/C++ function calls from Dart — no serialization overhead |
| 7 | What is Hybrid Composition? | Rendering mode that composites native views with Flutter UI |
| 8 | How to handle errors in channels? | Use `PlatformException` on Dart side, `result.error()` on native side |

---

> **Next Chapter:** Advanced Topics — Animations, Custom Painters, Slivers, Flavors, and CI/CD. The topics that make interviewers say "Wow."
