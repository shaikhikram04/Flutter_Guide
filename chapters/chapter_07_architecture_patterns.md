# Chapter 7: Architecture Patterns — Building Apps That Don't Collapse

> *"Any developer can make an app work. A great developer makes an app that KEEPS working as it grows."*

---

## 7.1 Why Architecture Matters

Without architecture, your app becomes this:

```
┌──────────────────────────────────────────┐
│              Big Ball of Mud              │
│                                          │
│  UI code calls API directly              │
│  Business logic lives in widgets         │
│  Database queries in build methods       │
│  Navigation mixed with state             │
│  Tests? What tests?                      │
│                                          │
│  Works for 2 screens.                    │
│  Dies at 20 screens.                     │
└──────────────────────────────────────────┘
```

Architecture gives you:
- **Testability** — each piece can be tested in isolation
- **Maintainability** — change one thing without breaking everything
- **Scalability** — add features without rewriting old ones
- **Team collaboration** — clear boundaries for parallel work

---

## 7.2 The Repository Pattern — Your Data Gateway

The Repository sits between your app and data sources. The app never knows *where* data comes from.

```
┌───────────────┐     ┌────────────────────┐     ┌──────────────┐
│   UI / BLoC   │ ──→ │   Repository       │ ──→ │  Remote API  │
│   (Consumer)  │     │   (Abstraction)    │     │  Local DB    │
│               │ ←── │                    │ ←── │  Cache       │
└───────────────┘     └────────────────────┘     └──────────────┘
```

```dart
// Abstract repository — defines WHAT, not HOW
abstract class UserRepository {
  Future<User> getUser(String id);
  Future<List<User>> getUsers();
  Future<void> saveUser(User user);
  Future<void> deleteUser(String id);
}

// Concrete implementation — defines HOW
class UserRepositoryImpl implements UserRepository {
  final ApiClient _api;
  final UserDao _localDb;
  final CacheManager _cache;
  
  UserRepositoryImpl(this._api, this._localDb, this._cache);
  
  @override
  Future<User> getUser(String id) async {
    // Strategy: Cache → Local DB → API
    final cached = _cache.get<User>('user_$id');
    if (cached != null) return cached;
    
    try {
      final user = await _api.getUser(id);
      _cache.set('user_$id', user);
      _localDb.upsertUser(user);
      return user;
    } catch (e) {
      // Offline fallback
      final local = await _localDb.getUser(id);
      if (local != null) return local;
      rethrow;
    }
  }
  
  @override
  Future<List<User>> getUsers() async {
    try {
      final users = await _api.getUsers();
      await _localDb.upsertUsers(users);
      return users;
    } catch (e) {
      return _localDb.getAllUsers();
    }
  }
  
  // ... other methods
}

// For testing — mock repository
class FakeUserRepository implements UserRepository {
  @override
  Future<User> getUser(String id) async => User(id: id, name: 'Test User');
  // ... easy to test!
}
```

---

## 7.3 Clean Architecture — The Three Layers

Uncle Bob's Clean Architecture, adapted for Flutter:

```
╔══════════════════════════════════════════════════════════════╗
║                                                              ║
║  ┌──────────────────────────────────────────────────────┐    ║
║  │               PRESENTATION LAYER                     │    ║
║  │  Widgets, Pages, BLoC/Cubit, ViewModels             │    ║
║  │  Knows about: Domain                                 │    ║
║  └─────────────────────┬────────────────────────────────┘    ║
║                        │ depends on                          ║
║  ┌─────────────────────▼────────────────────────────────┐    ║
║  │                DOMAIN LAYER (Core)                    │    ║
║  │  Entities, Use Cases, Repository Interfaces           │    ║
║  │  Knows about: NOTHING (pure Dart, no Flutter)         │    ║
║  └─────────────────────┬────────────────────────────────┘    ║
║                        │ depends on                          ║
║  ┌─────────────────────▼────────────────────────────────┐    ║
║  │                  DATA LAYER                           │    ║
║  │  Repository Impl, API clients, Local DB, DTOs         │    ║
║  │  Knows about: Domain                                  │    ║
║  └──────────────────────────────────────────────────────┘    ║
║                                                              ║
║  DEPENDENCY RULE: Dependencies point INWARD only.            ║
║  Domain depends on NOTHING. Data & Presentation depend on    ║
║  Domain.                                                     ║
╚══════════════════════════════════════════════════════════════╝
```

### Folder Structure

```
lib/
├── core/                          # Shared utilities
│   ├── error/
│   │   ├── exceptions.dart        # Custom exceptions
│   │   └── failures.dart          # Failure classes
│   ├── network/
│   │   └── network_info.dart      # Connectivity checker
│   └── usecases/
│       └── usecase.dart           # Base UseCase class
│
├── features/
│   └── user/
│       ├── domain/                # DOMAIN LAYER
│       │   ├── entities/
│       │   │   └── user.dart      # Pure Dart model
│       │   ├── repositories/
│       │   │   └── user_repository.dart  # Abstract repo
│       │   └── usecases/
│       │       ├── get_user.dart
│       │       └── get_users.dart
│       │
│       ├── data/                  # DATA LAYER
│       │   ├── models/
│       │   │   └── user_model.dart  # JSON serialization
│       │   ├── datasources/
│       │   │   ├── user_remote_datasource.dart
│       │   │   └── user_local_datasource.dart
│       │   └── repositories/
│       │       └── user_repository_impl.dart
│       │
│       └── presentation/         # PRESENTATION LAYER
│           ├── bloc/
│           │   ├── user_bloc.dart
│           │   ├── user_event.dart
│           │   └── user_state.dart
│           ├── pages/
│           │   └── user_page.dart
│           └── widgets/
│               └── user_card.dart
│
├── injection_container.dart      # Dependency injection setup
└── main.dart
```

### The Layers in Code

```dart
// ── DOMAIN LAYER ──

// Entity — pure business object
class User {
  final String id;
  final String name;
  final String email;
  
  const User({required this.id, required this.name, required this.email});
}

// Use Case — single business action
class GetUser {
  final UserRepository repository;
  
  GetUser(this.repository);
  
  Future<Either<Failure, User>> call(String userId) {
    return repository.getUser(userId);
  }
}

// Repository interface — contract
abstract class UserRepository {
  Future<Either<Failure, User>> getUser(String id);
}

// ── DATA LAYER ──

// Model — extends entity with serialization
class UserModel extends User {
  const UserModel({
    required super.id,
    required super.name,
    required super.email,
  });
  
  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['id'],
      name: json['name'],
      email: json['email'],
    );
  }
  
  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    'email': email,
  };
}

// Repository implementation
class UserRepositoryImpl implements UserRepository {
  final UserRemoteDataSource remoteDataSource;
  final UserLocalDataSource localDataSource;
  final NetworkInfo networkInfo;
  
  UserRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
    required this.networkInfo,
  });
  
  @override
  Future<Either<Failure, User>> getUser(String id) async {
    if (await networkInfo.isConnected) {
      try {
        final user = await remoteDataSource.getUser(id);
        localDataSource.cacheUser(user);
        return Right(user);
      } on ServerException {
        return Left(ServerFailure());
      }
    } else {
      try {
        final user = await localDataSource.getCachedUser(id);
        return Right(user);
      } on CacheException {
        return Left(CacheFailure());
      }
    }
  }
}

// ── PRESENTATION LAYER ──

// BLoC
class UserBloc extends Bloc<UserEvent, UserState> {
  final GetUser getUser;
  
  UserBloc({required this.getUser}) : super(UserInitial()) {
    on<LoadUser>((event, emit) async {
      emit(UserLoading());
      final result = await getUser(event.userId);
      result.fold(
        (failure) => emit(UserError(failure.message)),
        (user) => emit(UserLoaded(user)),
      );
    });
  }
}
```

### The `Either` Type (from dartz or fpdart)

```dart
// Either<Left, Right> — Left = failure, Right = success
// This replaces try/catch with explicit error handling

Future<Either<Failure, User>> getUser(String id) async {
  try {
    final user = await api.getUser(id);
    return Right(user);      // Success
  } catch (e) {
    return Left(ServerFailure()); // Failure
  }
}

// Using it:
final result = await getUser('123');
result.fold(
  (failure) => showError(failure.message),  // Left path
  (user) => showUser(user),                 // Right path
);
```

---

## 7.4 MVVM (Model-View-ViewModel)

A simpler alternative to Clean Architecture:

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│   View   │ ←── │  ViewModel   │ ──→ │  Model   │
│  (Widget)│     │  (Logic)     │     │  (Data)  │
└──────────┘     └──────────────┘     └──────────┘
      │                                     │
  Observes                              Repository
  ViewModel                             Services
```

```dart
// Model
class Todo {
  final String id;
  final String title;
  final bool completed;
  
  Todo({required this.id, required this.title, this.completed = false});
  
  Todo copyWith({String? title, bool? completed}) {
    return Todo(
      id: id,
      title: title ?? this.title,
      completed: completed ?? this.completed,
    );
  }
}

// ViewModel
class TodoViewModel extends ChangeNotifier {
  final TodoRepository _repository;
  
  List<Todo> _todos = [];
  bool _isLoading = false;
  String? _error;
  
  List<Todo> get todos => List.unmodifiable(_todos);
  bool get isLoading => _isLoading;
  String? get error => _error;
  int get completedCount => _todos.where((t) => t.completed).length;
  
  TodoViewModel(this._repository);
  
  Future<void> loadTodos() async {
    _isLoading = true;
    _error = null;
    notifyListeners();
    
    try {
      _todos = await _repository.getTodos();
    } catch (e) {
      _error = e.toString();
    }
    
    _isLoading = false;
    notifyListeners();
  }
  
  Future<void> toggleTodo(String id) async {
    final index = _todos.indexWhere((t) => t.id == id);
    if (index == -1) return;
    
    _todos[index] = _todos[index].copyWith(
      completed: !_todos[index].completed,
    );
    notifyListeners();
    
    await _repository.updateTodo(_todos[index]);
  }
}

// View
class TodoPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => TodoViewModel(context.read<TodoRepository>())..loadTodos(),
      child: Consumer<TodoViewModel>(
        builder: (context, vm, _) {
          if (vm.isLoading) return CircularProgressIndicator();
          if (vm.error != null) return Text('Error: ${vm.error}');
          
          return ListView.builder(
            itemCount: vm.todos.length,
            itemBuilder: (_, i) => CheckboxListTile(
              title: Text(vm.todos[i].title),
              value: vm.todos[i].completed,
              onChanged: (_) => vm.toggleTodo(vm.todos[i].id),
            ),
          );
        },
      ),
    );
  }
}
```

---

## 7.5 Dependency Injection

DI is how you wire everything together without tight coupling.

### get_it — Service Locator

```dart
final getIt = GetIt.instance;

void setupDependencies() {
  // Singleton — same instance always
  getIt.registerSingleton<ApiClient>(ApiClient());
  
  // Lazy singleton — created on first access
  getIt.registerLazySingleton<UserRepository>(
    () => UserRepositoryImpl(
      remoteDataSource: getIt<UserRemoteDataSource>(),
      localDataSource: getIt<UserLocalDataSource>(),
      networkInfo: getIt<NetworkInfo>(),
    ),
  );
  
  // Factory — new instance every time
  getIt.registerFactory<UserBloc>(
    () => UserBloc(getUser: getIt<GetUser>()),
  );
}

// Usage anywhere in the app:
final repo = getIt<UserRepository>();
final bloc = getIt<UserBloc>();
```

### injectable — Code Generation for DI

```dart
@injectable
class UserRepositoryImpl implements UserRepository {
  final ApiClient api;
  
  UserRepositoryImpl(this.api); // Dependencies auto-resolved!
}

@singleton
class ApiClient {
  // Registered as singleton automatically
}

@module
abstract class RegisterModule {
  @lazySingleton
  Dio get dio => Dio(BaseOptions(baseUrl: 'https://api.example.com'));
}
```

---

## 7.6 Feature-First vs Layer-First Organization

### Layer-First (Traditional)
```
lib/
├── models/
│   ├── user.dart
│   ├── product.dart
│   └── order.dart
├── repositories/
│   ├── user_repository.dart
│   ├── product_repository.dart
│   └── order_repository.dart
├── blocs/
│   ├── user_bloc.dart
│   ├── product_bloc.dart
│   └── order_bloc.dart
└── screens/
    ├── user_screen.dart
    ├── product_screen.dart
    └── order_screen.dart
```

**Problem:** To work on the "user" feature, you jump between 4+ folders.

### Feature-First (Recommended for larger apps)
```
lib/
├── features/
│   ├── auth/
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── products/
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   └── orders/
│       ├── data/
│       ├── domain/
│       └── presentation/
└── core/
    ├── theme/
    ├── network/
    └── utils/
```

**Advantage:** Everything about a feature lives together. Easy to find, modify, and even extract into a separate package.

---

## 7.7 The Freezed Package — Immutable Data Made Easy

```dart
// Without freezed — lots of boilerplate
class User {
  final String name;
  final int age;
  const User({required this.name, required this.age});
  
  User copyWith({String? name, int? age}) =>
    User(name: name ?? this.name, age: age ?? this.age);
  
  @override
  bool operator ==(Object other) =>
    identical(this, other) || other is User && name == other.name && age == other.age;
  
  @override
  int get hashCode => name.hashCode ^ age.hashCode;
  
  @override
  String toString() => 'User(name: $name, age: $age)';
}

// With freezed — one annotation!
@freezed
class User with _$User {
  const factory User({
    required String name,
    required int age,
  }) = _User;
  
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}

// You get: copyWith, ==, hashCode, toString, toJson, fromJson — for FREE!

// Freezed unions (sealed classes on steroids)
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.error(String message) = _Error;
}

// Pattern matching
authState.when(
  initial: () => LoginButton(),
  loading: () => CircularProgressIndicator(),
  authenticated: (user) => Text('Welcome, ${user.name}'),
  error: (msg) => Text('Error: $msg'),
);
```

---

## Chapter 7 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | What is Clean Architecture? | 3 layers (Presentation, Domain, Data) with inward dependency rule |
| 2 | What's the Repository Pattern? | Abstracts data sources behind a single interface |
| 3 | MVVM vs MVC in Flutter? | MVVM is more natural — View observes ViewModel via ChangeNotifier/BLoC |
| 4 | What is Dependency Injection? | Providing dependencies from outside rather than creating them internally |
| 5 | Feature-first vs Layer-first? | Feature-first scales better — related code lives together |
| 6 | What is the `Either` type? | Represents success (Right) or failure (Left) — avoids try/catch |
| 7 | Why use Freezed? | Generates copyWith, ==, hashCode, toString, union types automatically |
| 8 | What is get_it? | A service locator for Dependency Injection in Dart |

---

> **Next Chapter:** We tackle the topic every senior interview asks about — **Performance Optimization.** Making Flutter apps smooth as butter.
