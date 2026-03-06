# Chapter 5: Navigation & Routing — Getting From A to B

> *"Navigation in Flutter went from 'just push and pop' to a whole saga. Let's make sense of it all."*

---

## 5.1 Navigator 1.0 — The Imperative Way

Flutter's original navigation is **imperative** — you tell Flutter exactly what to do, step by step.

### The Stack Metaphor

```
Navigator maintains a STACK of Routes:

    ┌──────────┐
    │ Screen C  │  ← TOP (visible)
    ├──────────┤
    │ Screen B  │
    ├──────────┤
    │ Screen A  │  ← BOTTOM (root)
    └──────────┘

push() → adds to top
pop()  → removes from top
```

### Basic Navigation

```dart
// Push a new route (screen)
Navigator.of(context).push(
  MaterialPageRoute(
    builder: (context) => DetailScreen(item: item),
  ),
);

// Pop back
Navigator.of(context).pop();

// Pop with a result
Navigator.of(context).pop('selected_value');

// Push and get result back
final result = await Navigator.of(context).push<String>(
  MaterialPageRoute(builder: (_) => SelectionScreen()),
);
print(result); // 'selected_value'
```

### Named Routes

```dart
// Define routes
MaterialApp(
  routes: {
    '/': (context) => HomeScreen(),
    '/details': (context) => DetailScreen(),
    '/settings': (context) => SettingsScreen(),
  },
);

// Navigate by name
Navigator.pushNamed(context, '/details');

// With arguments
Navigator.pushNamed(
  context,
  '/details',
  arguments: {'id': 42, 'title': 'Hello'},
);

// Receive arguments
class DetailScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map;
    return Text(args['title']);
  }
}
```

### Navigator Operations Cheat Sheet

```dart
// Push — Add route on top
Navigator.push(context, route);
Navigator.pushNamed(context, '/path');

// Pop — Remove top route
Navigator.pop(context);
Navigator.pop(context, result); // With result

// Replace — Remove current, add new
Navigator.pushReplacement(context, route);
Navigator.pushReplacementNamed(context, '/path');

// Clear stack and push — Remove ALL routes, push new one
Navigator.pushAndRemoveUntil(
  context,
  MaterialPageRoute(builder: (_) => HomeScreen()),
  (route) => false, // Remove all previous routes
);
Navigator.pushNamedAndRemoveUntil(context, '/home', (route) => false);

// Pop until — Pop back to a specific route
Navigator.popUntil(context, ModalRoute.withName('/home'));

// Can pop? — Check if there's something to go back to
Navigator.canPop(context); // Returns bool

// Maybe pop — Pops if possible
Navigator.maybePop(context); // Doesn't pop if it's the last route
```

### Route Generation (Dynamic Routes)

```dart
MaterialApp(
  onGenerateRoute: (RouteSettings settings) {
    switch (settings.name) {
      case '/':
        return MaterialPageRoute(builder: (_) => HomeScreen());
      case '/user':
        final userId = settings.arguments as String;
        return MaterialPageRoute(
          builder: (_) => UserScreen(userId: userId),
        );
      default:
        return MaterialPageRoute(builder: (_) => NotFoundScreen());
    }
  },
);
```

---

## 5.2 Navigator 2.0 — The Declarative Way

Navigator 2.0 was designed for **web URLs**, **deep linking**, and **complex navigation patterns.** But it's also... complex.

### The Key Players

```
Router ← Top-level widget that manages navigation
  │
  ├── RouteInformationParser ← Parses URL → your route state
  │
  ├── RouterDelegate ← Converts your state → list of pages
  │     │
  │     └── Navigator ← Displays the pages as a stack
  │
  └── BackButtonDispatcher ← Handles system back button
```

### Raw Navigator 2.0 Example

```dart
class MyRouterDelegate extends RouterDelegate<MyRoutePath>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<MyRoutePath> {
  
  @override
  final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();
  
  String? _selectedItemId;
  
  @override
  Widget build(BuildContext context) {
    return Navigator(
      key: navigatorKey,
      pages: [
        const MaterialPage(
          key: ValueKey('home'),
          child: HomeScreen(),
        ),
        if (_selectedItemId != null)
          MaterialPage(
            key: ValueKey('item-$_selectedItemId'),
            child: DetailScreen(id: _selectedItemId!),
          ),
      ],
      onPopPage: (route, result) {
        if (!route.didPop(result)) return false;
        _selectedItemId = null;
        notifyListeners();
        return true;
      },
    );
  }
  
  @override
  MyRoutePath get currentConfiguration {
    if (_selectedItemId != null) return MyRoutePath.detail(_selectedItemId!);
    return MyRoutePath.home();
  }
  
  @override
  Future<void> setNewRoutePath(MyRoutePath path) async {
    _selectedItemId = path.itemId;
  }
}
```

**Interview Insight:** Raw Navigator 2.0 is verbose. In practice, everyone uses a package like **go_router**. But understanding the underlying concepts (Router, RouterDelegate, Pages) shows depth.

---

## 5.3 go_router — The Modern Standard

`go_router` is the **officially recommended** routing package for Flutter.

```dart
// Define routes
final router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => HomeScreen(),
      routes: [
        GoRoute(
          path: 'details/:id',
          builder: (context, state) {
            final id = state.pathParameters['id']!;
            return DetailScreen(id: id);
          },
        ),
      ],
    ),
    GoRoute(
      path: '/settings',
      builder: (context, state) => SettingsScreen(),
    ),
  ],
  errorBuilder: (context, state) => NotFoundScreen(),
);

// Use it
MaterialApp.router(
  routerConfig: router,
);

// Navigate
context.go('/details/42');       // Replaces entire stack
context.push('/details/42');     // Pushes on stack
context.pop();                   // Pops from stack
context.goNamed('detail', pathParameters: {'id': '42'});
```

### go_router Features

```dart
// Named routes
GoRoute(
  name: 'detail',
  path: 'details/:id',
  builder: (context, state) => DetailScreen(id: state.pathParameters['id']!),
),

// Query parameters
// URL: /search?q=flutter&page=1
GoRoute(
  path: '/search',
  builder: (context, state) {
    final query = state.uri.queryParameters['q'];
    final page = state.uri.queryParameters['page'];
    return SearchScreen(query: query, page: int.parse(page ?? '1'));
  },
),

// Redirect (authentication guard)
GoRouter(
  redirect: (context, state) {
    final isLoggedIn = authService.isLoggedIn;
    final isLoginRoute = state.matchedLocation == '/login';
    
    if (!isLoggedIn && !isLoginRoute) return '/login';
    if (isLoggedIn && isLoginRoute) return '/';
    return null; // No redirect
  },
  routes: [...],
);

// Shell Route (persistent UI like bottom navigation)
ShellRoute(
  builder: (context, state, child) {
    return ScaffoldWithBottomNav(child: child);
  },
  routes: [
    GoRoute(path: '/home', builder: (_, __) => HomeTab()),
    GoRoute(path: '/search', builder: (_, __) => SearchTab()),
    GoRoute(path: '/profile', builder: (_, __) => ProfileTab()),
  ],
),

// StatefulShellRoute — Preserves state of each tab!
StatefulShellRoute.indexedStack(
  builder: (context, state, navigationShell) {
    return ScaffoldWithNav(navigationShell: navigationShell);
  },
  branches: [
    StatefulShellBranch(routes: [
      GoRoute(path: '/home', builder: (_, __) => HomeTab()),
    ]),
    StatefulShellBranch(routes: [
      GoRoute(path: '/search', builder: (_, __) => SearchTab()),
    ]),
  ],
),
```

---

## 5.4 Route Transitions & Custom Animations

```dart
// Custom page transition
GoRoute(
  path: '/details/:id',
  pageBuilder: (context, state) {
    return CustomTransitionPage(
      key: state.pageKey,
      child: DetailScreen(id: state.pathParameters['id']!),
      transitionsBuilder: (context, animation, secondaryAnimation, child) {
        return SlideTransition(
          position: Tween<Offset>(
            begin: const Offset(1, 0), // Slide from right
            end: Offset.zero,
          ).animate(CurvedAnimation(
            parent: animation,
            curve: Curves.easeInOut,
          )),
          child: child,
        );
      },
    );
  },
),

// Using Navigator 1.0 with custom transitions
Navigator.push(
  context,
  PageRouteBuilder(
    pageBuilder: (_, animation, __) => DetailScreen(),
    transitionsBuilder: (_, animation, __, child) {
      return FadeTransition(opacity: animation, child: child);
    },
    transitionDuration: Duration(milliseconds: 300),
  ),
);
```

### Hero Animations

```dart
// Screen A
Hero(
  tag: 'avatar-${user.id}', // Must be unique!
  child: CircleAvatar(backgroundImage: NetworkImage(user.avatar)),
)

// Screen B
Hero(
  tag: 'avatar-${user.id}', // Same tag!
  child: Image.network(user.avatar, width: 300, height: 300),
)

// Flutter automatically animates the widget between screens! ✨
```

---

## 5.5 Deep Linking

```dart
// Android: android/app/src/main/AndroidManifest.xml
<intent-filter>
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="https" android:host="myapp.com" android:pathPrefix="/details" />
</intent-filter>

// iOS: ios/Runner/Info.plist
// Add associated domains capability

// go_router handles it automatically!
GoRoute(
  path: '/details/:id',
  builder: (context, state) => DetailScreen(id: state.pathParameters['id']!),
)
// Opening https://myapp.com/details/42 → navigates to DetailScreen(id: '42')
```

---

## 5.6 Dialogs, Bottom Sheets & Overlays

```dart
// Dialog
showDialog(
  context: context,
  barrierDismissible: false, // Must tap a button to dismiss
  builder: (context) => AlertDialog(
    title: Text('Confirm'),
    content: Text('Are you sure?'),
    actions: [
      TextButton(onPressed: () => Navigator.pop(context, false), child: Text('No')),
      TextButton(onPressed: () => Navigator.pop(context, true), child: Text('Yes')),
    ],
  ),
);

// Bottom Sheet
showModalBottomSheet(
  context: context,
  isScrollControlled: true, // Full height control
  builder: (context) => DraggableScrollableSheet(
    initialChildSize: 0.5,
    maxChildSize: 0.9,
    minChildSize: 0.25,
    builder: (context, controller) => ListView.builder(
      controller: controller,
      itemCount: 50,
      itemBuilder: (_, i) => ListTile(title: Text('Item $i')),
    ),
  ),
);

// Overlay — floating widgets above everything
final overlay = Overlay.of(context);
final entry = OverlayEntry(
  builder: (context) => Positioned(
    top: 100,
    left: 50,
    child: Material(child: Text('I float above everything!')),
  ),
);
overlay.insert(entry);
// Later: entry.remove();
```

---

## 5.7 WillPopScope / PopScope — Handling Back Button

```dart
// Old way (deprecated in Flutter 3.16+)
WillPopScope(
  onWillPop: () async {
    final shouldLeave = await showConfirmDialog(context);
    return shouldLeave;
  },
  child: Scaffold(...),
)

// New way — PopScope (Flutter 3.16+)
PopScope(
  canPop: false, // Disable default back behavior
  onPopInvokedWithResult: (didPop, result) async {
    if (didPop) return;
    final shouldLeave = await showConfirmDialog(context);
    if (shouldLeave && context.mounted) {
      Navigator.of(context).pop();
    }
  },
  child: Scaffold(...),
)
```

---

## Chapter 5 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | Navigator 1.0 vs 2.0? | 1.0 = imperative (push/pop), 2.0 = declarative (state → pages) |
| 2 | What is go_router? | Official declarative routing package with URL support, deep linking, guards |
| 3 | push vs go in go_router? | `push` adds to stack, `go` replaces entire stack |
| 4 | What is a ShellRoute? | A route wrapper for persistent UI like bottom navigation |
| 5 | How to pass data between screens? | Constructor args (preferred), route params, arguments map |
| 6 | What is onGenerateRoute? | Dynamic route factory — creates routes based on name/args at runtime |
| 7 | How do Hero animations work? | Same `tag` on two widgets across routes → Flutter auto-animates the transition |
| 8 | How to prevent back navigation? | `PopScope` with `canPop: false` and `onPopInvokedWithResult` |

---

> **Next Chapter:** We dive into the async world — **Futures, Streams, Isolates, and Networking.** This is where Dart's event loop becomes your best friend.
