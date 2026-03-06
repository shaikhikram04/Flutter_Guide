# Chapter 6: Async Programming, Streams & Networking

> *"Dart is single-threaded. But it can handle thousands of concurrent operations. If that sounds like a paradox — this chapter will clear it up."*

---

## 6.1 The Event Loop — Dart's Heartbeat

Dart runs on a **single thread** with an **event loop**. This is similar to JavaScript's model but with some key differences.

```
┌─────────────────────────────────────────────────────────────┐
│                    DART EVENT LOOP                           │
│                                                             │
│  ┌─────────────────────────────────────────────┐            │
│  │          MICROTASK QUEUE (Priority!)         │            │
│  │  ┌──────┬──────┬──────┬──────┐              │            │
│  │  │  µ1  │  µ2  │  µ3  │  ... │  ← Runs ALL │            │
│  │  └──────┴──────┴──────┴──────┘    before    │            │
│  └─────────────────────────────────  any event─┘            │
│                                                             │
│  ┌─────────────────────────────────────────────┐            │
│  │          EVENT QUEUE (Normal)                │            │
│  │  ┌──────┬──────┬──────┬──────┐              │            │
│  │  │  e1  │  e2  │  e3  │  ... │  ← I/O,     │            │
│  │  └──────┴──────┴──────┴──────┘    Timers,   │            │
│  └─────────────────────────────────  Gestures──┘            │
│                                                             │
│  Loop:                                                      │
│    1. Run ALL microtasks until queue is empty                │
│    2. Pick ONE event from event queue                        │
│    3. Execute it                                             │
│    4. Go to step 1                                          │
└─────────────────────────────────────────────────────────────┘
```

### Why This Matters

```dart
print('1: Start');

Future(() => print('4: Event queue'));

Future.microtask(() => print('3: Microtask'));

print('2: Synchronous end');

// Output:
// 1: Start
// 2: Synchronous end
// 3: Microtask        ← Microtask runs BEFORE events
// 4: Event queue
```

**Interview Question:** *"In what order do these print?"*

```dart
print('A');
scheduleMicrotask(() => print('B'));
Future(() => print('C'));
Future.microtask(() => print('D'));
scheduleMicrotask(() => print('E'));
print('F');

// Answer: A, F, B, D, E, C
// Sync first (A, F), then ALL microtasks (B, D, E), then events (C)
```

---

## 6.2 Futures — Promises of Dart

A `Future<T>` represents a value that will be available *in the future*.

### Creating Futures

```dart
// From a value
Future<int> instant = Future.value(42);

// Delayed
Future<String> delayed = Future.delayed(
  Duration(seconds: 2),
  () => 'Hello after 2 seconds',
);

// From computation
Future<int> computed = Future(() {
  // This runs asynchronously (in the event queue)
  return heavyCalculation();
});

// From async function
Future<User> fetchUser() async {
  final response = await http.get(Uri.parse('https://api.example.com/user'));
  return User.fromJson(jsonDecode(response.body));
}
```

### async / await — Sugar Over Futures

```dart
// Without async/await (callback hell)
fetchUser().then((user) {
  return fetchOrders(user.id).then((orders) {
    return fetchDetails(orders.first.id).then((details) {
      print(details);
    });
  });
}).catchError((e) => print('Error: $e'));

// With async/await (clean and readable)
Future<void> loadData() async {
  try {
    final user = await fetchUser();
    final orders = await fetchOrders(user.id);
    final details = await fetchDetails(orders.first.id);
    print(details);
  } catch (e) {
    print('Error: $e');
  }
}
```

### Parallel Futures

```dart
// ❌ SLOW — Sequential (one after another)
final users = await fetchUsers();     // 2 seconds
final products = await fetchProducts(); // 2 seconds
// Total: 4 seconds!

// ✅ FAST — Parallel (all at once)
final results = await Future.wait([
  fetchUsers(),
  fetchProducts(),
]);
final users = results[0] as List<User>;
final products = results[1] as List<Product>;
// Total: 2 seconds (max of both)!

// Even better with records (Dart 3+)
final (users, products) = await (
  fetchUsers(),
  fetchProducts(),
).wait;
```

### Future Error Handling

```dart
// try/catch with async/await
try {
  final data = await fetchData();
} on SocketException {
  print('No internet');
} on HttpException {
  print('HTTP error');
} on FormatException {
  print('Bad response format');
} catch (e, stackTrace) {
  print('Unknown error: $e');
  print('Stack trace: $stackTrace');
}

// .then/.catchError/.whenComplete
fetchData()
  .then((data) => print(data))
  .catchError((e) => print('Error: $e'))
  .whenComplete(() => print('Done, success or not'));

// Future.wait with eagerError
await Future.wait(
  [fetchA(), fetchB(), fetchC()],
  eagerError: true, // Fail fast — throw as soon as ANY future fails
);
```

---

## 6.3 Streams — The Data Firehose

A `Stream<T>` is like a **pipe** that delivers values over time.

```
Future<T>  = Single value, eventually    (like a package delivery)
Stream<T>  = Multiple values, over time  (like a conveyor belt)
```

### Creating Streams

```dart
// 1. Stream.fromIterable
Stream<int> numbers = Stream.fromIterable([1, 2, 3, 4, 5]);

// 2. Stream.periodic
Stream<int> ticks = Stream.periodic(
  Duration(seconds: 1),
  (count) => count,
).take(10); // First 10 ticks

// 3. async* generator
Stream<int> countUp(int max) async* {
  for (int i = 0; i <= max; i++) {
    await Future.delayed(Duration(milliseconds: 500));
    yield i; // Emit a value
  }
}

// 4. StreamController
final controller = StreamController<String>();
controller.sink.add('Hello');
controller.sink.add('World');
controller.close();

// Listen
controller.stream.listen(
  (data) => print(data),
  onError: (error) => print('Error: $error'),
  onDone: () => print('Stream closed'),
);
```

### Single-Subscription vs Broadcast Streams

```dart
// Single-subscription — ONE listener only
final controller = StreamController<int>();
controller.stream.listen(print);      // ✅ Works
controller.stream.listen(print);      // ❌ Error! Already listened to.

// Broadcast — MULTIPLE listeners
final broadcast = StreamController<int>.broadcast();
broadcast.stream.listen(print);       // ✅ Listener 1
broadcast.stream.listen(print);       // ✅ Listener 2

// Convert single to broadcast
final broadcastStream = controller.stream.asBroadcastStream();
```

### Stream Transformations

```dart
Stream<int> numbers = Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

numbers
  .where((n) => n.isEven)           // Filter: [2, 4, 6, 8, 10]
  .map((n) => n * 10)               // Transform: [20, 40, 60, 80, 100]
  .take(3)                          // Take first 3: [20, 40, 60]
  .listen(print);

// Other useful transformers:
.skip(2)                            // Skip first 2 elements
.distinct()                         // Remove consecutive duplicates
.expand((n) => [n, n * 2])         // Flat map
.handleError((e) => print(e))      // Handle errors inline
.asyncMap((n) => fetchData(n))     // Async transformation
.debounce(Duration(milliseconds: 300)) // rxdart debounce
```

### StreamBuilder — Streams in UI

```dart
StreamBuilder<int>(
  stream: counterStream,
  initialData: 0, // Shown while waiting for first event
  builder: (context, snapshot) {
    if (snapshot.hasError) {
      return Text('Error: ${snapshot.error}');
    }
    
    switch (snapshot.connectionState) {
      case ConnectionState.none:
        return Text('No stream');
      case ConnectionState.waiting:
        return CircularProgressIndicator();
      case ConnectionState.active:
        return Text('Count: ${snapshot.data}');
      case ConnectionState.done:
        return Text('Stream ended at: ${snapshot.data}');
    }
  },
)
```

### FutureBuilder — Futures in UI

```dart
FutureBuilder<User>(
  future: fetchUser(), // ⚠️ DON'T create future inside build()!
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return CircularProgressIndicator();
    }
    if (snapshot.hasError) {
      return Text('Error: ${snapshot.error}');
    }
    if (snapshot.hasData) {
      return Text('Hello, ${snapshot.data!.name}');
    }
    return SizedBox.shrink();
  },
)

// ⚠️ COMMON BUG:
class _MyState extends State<MyWidget> {
  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: fetchUser(), // ❌ Creates new Future on EVERY rebuild!
      builder: (context, snapshot) => ...,
    );
  }
}

// ✅ FIX: Create the future once
class _MyState extends State<MyWidget> {
  late final Future<User> _userFuture;
  
  @override
  void initState() {
    super.initState();
    _userFuture = fetchUser(); // Created once
  }
  
  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: _userFuture, // ✅ Reuses same future
      builder: (context, snapshot) => ...,
    );
  }
}
```

---

## 6.4 Isolates — True Parallelism

When you need REAL parallel execution (CPU-intensive work), use Isolates.

```
Main Isolate                    Worker Isolate
┌──────────────┐               ┌──────────────┐
│  Event Loop  │               │  Event Loop  │
│  UI Thread   │  ←Messages→   │  Background  │
│  60fps       │               │  Heavy work  │
└──────────────┘               └──────────────┘
     ↕                              ↕
  Own Heap                       Own Heap
  (No shared memory!)           (No shared memory!)
```

### Simple Isolate — `Isolate.run()`

```dart
// Dart 2.19+ — Super easy!
Future<List<int>> sortLargeList(List<int> list) async {
  return await Isolate.run(() {
    list.sort(); // Runs on a separate isolate
    return list;
  });
}
```

### `compute()` — Flutter's Helper

```dart
// Flutter's compute() function — runs a function in an isolate
Future<List<Photo>> fetchPhotos() async {
  final response = await http.get(Uri.parse('https://api.example.com/photos'));
  
  // Parse JSON in a separate isolate (don't block UI!)
  return compute(parsePhotos, response.body);
}

// Top-level or static function only!
List<Photo> parsePhotos(String responseBody) {
  final parsed = jsonDecode(responseBody) as List;
  return parsed.map((json) => Photo.fromJson(json)).toList();
}
```

### Advanced: Long-Running Isolates with Ports

```dart
Future<void> startBackgroundWorker() async {
  final receivePort = ReceivePort();
  
  await Isolate.spawn(
    _workerEntryPoint,
    receivePort.sendPort, // Pass the send port to the isolate
  );
  
  // Listen for messages from the isolate
  receivePort.listen((message) {
    if (message is SendPort) {
      // Got the isolate's send port — can now send messages TO it
      message.send('Start processing!');
    } else {
      print('Result from isolate: $message');
    }
  });
}

void _workerEntryPoint(SendPort mainSendPort) {
  final workerReceivePort = ReceivePort();
  mainSendPort.send(workerReceivePort.sendPort); // Send our port back
  
  workerReceivePort.listen((message) {
    // Process the message
    final result = heavyComputation(message);
    mainSendPort.send(result);
  });
}
```

**Interview Question:** *"Can Isolates share memory?"*

**Answer:** No! Each Isolate has its own memory heap. They communicate via **message passing** using `SendPort`/`ReceivePort`. Messages are copied (or transferred for some types like `TransferableTypedData`). This eliminates data races and locks — concurrency without shared mutable state.

---

## 6.5 Networking — HTTP, Dio & Beyond

### http package (official)

```dart
import 'package:http/http.dart' as http;

// GET
final response = await http.get(
  Uri.parse('https://api.example.com/users'),
  headers: {'Authorization': 'Bearer $token'},
);

if (response.statusCode == 200) {
  final users = jsonDecode(response.body);
} else {
  throw Exception('Failed: ${response.statusCode}');
}

// POST
final response = await http.post(
  Uri.parse('https://api.example.com/users'),
  headers: {'Content-Type': 'application/json'},
  body: jsonEncode({'name': 'Ikram', 'email': 'ikram@example.com'}),
);
```

### Dio — The Power Tool

```dart
final dio = Dio(BaseOptions(
  baseUrl: 'https://api.example.com',
  connectTimeout: Duration(seconds: 5),
  receiveTimeout: Duration(seconds: 3),
  headers: {'Accept': 'application/json'},
));

// Interceptors — middleware for requests
dio.interceptors.add(InterceptorsWrapper(
  onRequest: (options, handler) {
    options.headers['Authorization'] = 'Bearer $token';
    print('REQUEST: ${options.method} ${options.path}');
    handler.next(options); // Continue
  },
  onResponse: (response, handler) {
    print('RESPONSE: ${response.statusCode}');
    handler.next(response);
  },
  onError: (error, handler) {
    if (error.response?.statusCode == 401) {
      // Refresh token and retry
      refreshTokenAndRetry(error, handler);
    } else {
      handler.next(error);
    }
  },
));

// GET
final response = await dio.get('/users');

// POST with form data
final formData = FormData.fromMap({
  'name': 'Ikram',
  'avatar': await MultipartFile.fromFile('./photo.jpg'),
});
await dio.post('/upload', data: formData);

// Download with progress
await dio.download(
  'https://example.com/file.zip',
  '/path/to/save/file.zip',
  onReceiveProgress: (received, total) {
    final progress = (received / total * 100).toStringAsFixed(0);
    print('Download: $progress%');
  },
);

// Cancel requests
final cancelToken = CancelToken();
dio.get('/slow-endpoint', cancelToken: cancelToken);
// Later:
cancelToken.cancel('User navigated away');
```

### Retry Logic

```dart
Future<T> retryWithBackoff<T>(
  Future<T> Function() operation, {
  int maxRetries = 3,
}) async {
  int attempt = 0;
  while (true) {
    try {
      return await operation();
    } catch (e) {
      attempt++;
      if (attempt >= maxRetries) rethrow;
      
      // Exponential backoff: 1s, 2s, 4s...
      final delay = Duration(seconds: math.pow(2, attempt - 1).toInt());
      await Future.delayed(delay);
    }
  }
}

// Usage
final users = await retryWithBackoff(() => dio.get('/users'));
```

---

## 6.6 WebSockets — Real-Time Communication

```dart
// Connect
final channel = WebSocketChannel.connect(
  Uri.parse('wss://echo.websocket.events'),
);

// Send
channel.sink.add('Hello, Server!');
channel.sink.add(jsonEncode({'type': 'subscribe', 'topic': 'chat'}));

// Listen
channel.stream.listen(
  (message) => print('Received: $message'),
  onError: (error) => print('Error: $error'),
  onDone: () => print('Connection closed'),
);

// Close
channel.sink.close();
```

---

## 6.7 Connectivity & Offline Support

```dart
// Check connectivity
final connectivity = Connectivity();
final result = await connectivity.checkConnectivity();

if (result.contains(ConnectivityResult.none)) {
  print('No internet');
} else if (result.contains(ConnectivityResult.wifi)) {
  print('Connected via WiFi');
}

// Listen for changes
connectivity.onConnectivityChanged.listen((results) {
  if (results.contains(ConnectivityResult.none)) {
    showOfflineBanner();
  } else {
    hideOfflineBanner();
  }
});
```

---

## Chapter 6 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | Is Dart single-threaded? | Yes, but uses event loop for async and Isolates for parallelism |
| 2 | Microtask vs Event queue? | Microtasks have HIGHER priority — all run before the next event |
| 3 | Future vs Stream? | Future = one value, Stream = multiple values over time |
| 4 | What's `compute()`? | Runs a function on a separate Isolate and returns the result |
| 5 | Can Isolates share memory? | No — they communicate via message passing only |
| 6 | What's the FutureBuilder bug? | Creating future inside build() → new future on every rebuild |
| 7 | Single vs Broadcast stream? | Single = one listener, Broadcast = multiple listeners |
| 8 | Why use Dio over http? | Interceptors, cancel tokens, form data, download progress |

---

> **Next Chapter:** **Architecture Patterns** — Clean Architecture, MVVM, Repository Pattern, and how to structure a Flutter app that doesn't turn into spaghetti.
