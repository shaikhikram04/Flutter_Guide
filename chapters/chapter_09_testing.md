# Chapter 9: Testing — Confidence in Code

> *"Code without tests is legacy code the moment it's written."*

---

## 9.1 The Testing Pyramid

```
                    ╱╲
                   ╱  ╲
                  ╱ E2E╲           Few, Slow, Expensive
                 ╱ Tests╲          (Integration / E2E)
                ╱────────╲
               ╱  Widget  ╲       Some, Medium Speed
              ╱   Tests    ╲      (Component Testing)
             ╱──────────────╲
            ╱    Unit Tests   ╲   Many, Fast, Cheap
           ╱___________________╲  (Logic Testing)
```

| Type | What it tests | Speed | Dependencies |
|------|--------------|-------|-------------|
| **Unit** | Functions, classes, logic | Milliseconds | None (mocked) |
| **Widget** | Single widget behavior | Seconds | Flutter test framework |
| **Integration** | Full app flows | Minutes | Real device/emulator |

---

## 9.2 Unit Testing

### Setup

```yaml
# pubspec.yaml
dev_dependencies:
  test: ^1.25.0
  mockito: ^5.4.0
  build_runner: ^2.4.0
  bloc_test: ^9.1.0  # For BLoC testing
```

### Basic Tests

```dart
// test/calculator_test.dart
import 'package:test/test.dart';

class Calculator {
  double add(double a, double b) => a + b;
  double divide(double a, double b) {
    if (b == 0) throw ArgumentError('Cannot divide by zero');
    return a / b;
  }
}

void main() {
  late Calculator calculator;
  
  setUp(() {
    calculator = Calculator(); // Fresh instance for each test
  });
  
  group('Calculator', () {
    group('add', () {
      test('should return sum of two positive numbers', () {
        expect(calculator.add(2, 3), equals(5));
      });
      
      test('should handle negative numbers', () {
        expect(calculator.add(-1, -2), equals(-3));
      });
      
      test('should handle decimals', () {
        expect(calculator.add(0.1, 0.2), closeTo(0.3, 0.0001));
      });
    });
    
    group('divide', () {
      test('should return quotient', () {
        expect(calculator.divide(10, 2), equals(5));
      });
      
      test('should throw on divide by zero', () {
        expect(
          () => calculator.divide(10, 0),
          throwsA(isA<ArgumentError>()),
        );
      });
    });
  });
}
```

### Matchers Cheat Sheet

```dart
expect(value, equals(42));
expect(value, isNull);
expect(value, isNotNull);
expect(value, isTrue);
expect(value, isFalse);
expect(value, isA<String>());
expect(list, contains(42));
expect(list, hasLength(3));
expect(list, containsAll([1, 2, 3]));
expect(list, isEmpty);
expect(list, isNotEmpty);
expect(value, greaterThan(5));
expect(value, lessThanOrEqualTo(10));
expect(value, inInclusiveRange(1, 10));
expect(string, startsWith('Hello'));
expect(string, endsWith('World'));
expect(string, matches(RegExp(r'\d+')));
expect(future, completes);
expect(future, throwsA(isA<Exception>()));
expect(map, containsPair('key', 'value'));
```

### Mocking with Mockito

```dart
// 1. Create abstract class or use @GenerateNiceMocks
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

@GenerateNiceMocks([MockSpec<UserRepository>()])
import 'user_service_test.mocks.dart';

// Run: dart run build_runner build

// 2. Use in tests
void main() {
  late MockUserRepository mockRepo;
  late UserService service;
  
  setUp(() {
    mockRepo = MockUserRepository();
    service = UserService(mockRepo);
  });
  
  test('should return user from repository', () async {
    // Arrange
    final expectedUser = User(id: '1', name: 'Ikram');
    when(mockRepo.getUser('1')).thenAnswer((_) async => expectedUser);
    
    // Act
    final result = await service.getUser('1');
    
    // Assert
    expect(result, equals(expectedUser));
    verify(mockRepo.getUser('1')).called(1); // Verify interaction
    verifyNoMoreInteractions(mockRepo);
  });
  
  test('should throw when user not found', () async {
    when(mockRepo.getUser(any)).thenThrow(NotFoundException());
    
    expect(
      () => service.getUser('999'),
      throwsA(isA<NotFoundException>()),
    );
  });
}
```

### Testing Async Code

```dart
test('should emit values from stream', () async {
  final stream = Stream.fromIterable([1, 2, 3]);
  
  // expectLater for async matchers
  await expectLater(
    stream,
    emitsInOrder([1, 2, 3]),
  );
});

test('should complete future within timeout', () async {
  await expectLater(
    fetchData(),
    completes,
  );
}, timeout: Timeout(Duration(seconds: 5)));

// Stream matchers
await expectLater(stream, emits(42));
await expectLater(stream, emitsInOrder([1, 2, 3]));
await expectLater(stream, emitsAnyOf([1, 2, 3]));
await expectLater(stream, emitsError(isA<Exception>()));
await expectLater(stream, emitsDone);
await expectLater(stream, neverEmits(isNegative));
```

---

## 9.3 BLoC Testing

```dart
import 'package:bloc_test/bloc_test.dart';

// bloc_test makes testing BLoCs/Cubits elegant:
void main() {
  group('CounterCubit', () {
    blocTest<CounterCubit, int>(
      'should emit [1] when increment is called',
      build: () => CounterCubit(),
      act: (cubit) => cubit.increment(),
      expect: () => [1],
    );
    
    blocTest<CounterCubit, int>(
      'should emit [1, 2, 3] on three increments',
      build: () => CounterCubit(),
      act: (cubit) {
        cubit.increment();
        cubit.increment();
        cubit.increment();
      },
      expect: () => [1, 2, 3],
    );
    
    blocTest<CounterCubit, int>(
      'should start from seed value',
      build: () => CounterCubit(),
      seed: () => 10,
      act: (cubit) => cubit.increment(),
      expect: () => [11],
    );
  });
  
  group('UserBloc', () {
    late MockUserRepository mockRepo;
    
    setUp(() => mockRepo = MockUserRepository());
    
    blocTest<UserBloc, UserState>(
      'should emit [Loading, Loaded] on successful fetch',
      build: () {
        when(mockRepo.getUser(any)).thenAnswer(
          (_) async => User(id: '1', name: 'Ikram'),
        );
        return UserBloc(repository: mockRepo);
      },
      act: (bloc) => bloc.add(LoadUser('1')),
      expect: () => [
        UserLoading(),
        UserLoaded(User(id: '1', name: 'Ikram')),
      ],
      verify: (_) {
        verify(mockRepo.getUser('1')).called(1);
      },
    );
    
    blocTest<UserBloc, UserState>(
      'should emit [Loading, Error] on failure',
      build: () {
        when(mockRepo.getUser(any)).thenThrow(Exception('Network error'));
        return UserBloc(repository: mockRepo);
      },
      act: (bloc) => bloc.add(LoadUser('1')),
      expect: () => [
        UserLoading(),
        isA<UserError>(),
      ],
    );
  });
}
```

---

## 9.4 Widget Testing

Widget tests run in a test environment with a simulated Flutter engine — no device needed!

### Basic Widget Test

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Counter increments when button pressed', (tester) async {
    // Arrange — Build the widget
    await tester.pumpWidget(
      const MaterialApp(home: CounterPage()),
    );
    
    // Assert initial state
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);
    
    // Act — Tap the button
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump(); // Trigger rebuild
    
    // Assert new state
    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });
}
```

### Finders — Finding Widgets in Tests

```dart
// By text
find.text('Hello');
find.textContaining('Hell');

// By type
find.byType(ElevatedButton);
find.byType(ListTile);

// By icon
find.byIcon(Icons.add);

// By key
find.byKey(Key('submit_button'));
find.byKey(ValueKey('email_field'));

// By widget predicate
find.byWidgetPredicate((widget) => widget is Text && widget.data == 'Hello');

// By descendant
find.descendant(
  of: find.byType(ListTile),
  matching: find.text('Item 1'),
);

// By ancestor
find.ancestor(
  of: find.text('Hello'),
  matching: find.byType(Card),
);

// Find N widgets
expect(find.byType(ListTile), findsNWidgets(5));
expect(find.byType(ListTile), findsAtLeastNWidgets(3));
expect(find.text('Ghost'), findsNothing);
expect(find.text('Title'), findsOneWidget);
expect(find.byType(Divider), findsAny);
```

### Interactions

```dart
// Tap
await tester.tap(find.byType(ElevatedButton));

// Long press
await tester.longPress(find.byType(ListTile));

// Enter text
await tester.enterText(find.byType(TextField), 'Hello World');

// Drag/Scroll
await tester.drag(find.byType(ListView), Offset(0, -500));
await tester.fling(find.byType(ListView), Offset(0, -500), 3000);

// Swipe to dismiss
await tester.drag(find.text('Item'), Offset(500, 0));

// Wait for animations
await tester.pumpAndSettle(); // Pumps until no more frames scheduled

// Wait for specific duration
await tester.pump(Duration(seconds: 1));
```

### Testing with Providers/BLoC

```dart
testWidgets('should display user name', (tester) async {
  final mockBloc = MockUserBloc();
  when(() => mockBloc.state).thenReturn(
    UserLoaded(User(id: '1', name: 'Ikram')),
  );
  
  await tester.pumpWidget(
    MaterialApp(
      home: BlocProvider<UserBloc>.value(
        value: mockBloc,
        child: UserPage(),
      ),
    ),
  );
  
  expect(find.text('Ikram'), findsOneWidget);
});

// With Provider
testWidgets('should display cart count', (tester) async {
  await tester.pumpWidget(
    MaterialApp(
      home: ChangeNotifierProvider<CartNotifier>.value(
        value: CartNotifier()..addItem(Item(name: 'Test')),
        child: CartBadge(),
      ),
    ),
  );
  
  expect(find.text('1'), findsOneWidget);
});
```

### Testing Navigation

```dart
testWidgets('should navigate to detail page on tap', (tester) async {
  await tester.pumpWidget(
    MaterialApp(
      home: HomePage(),
      routes: {
        '/detail': (_) => DetailPage(),
      },
    ),
  );
  
  await tester.tap(find.text('View Details'));
  await tester.pumpAndSettle(); // Wait for navigation animation
  
  expect(find.byType(DetailPage), findsOneWidget);
  expect(find.byType(HomePage), findsNothing);
});
```

---

## 9.5 Golden Tests — Pixel-Perfect Verification

Golden tests compare widget rendering against a saved "golden" image:

```dart
testWidgets('MyWidget matches golden file', (tester) async {
  await tester.pumpWidget(
    MaterialApp(home: MyBeautifulWidget()),
  );
  
  await expectLater(
    find.byType(MyBeautifulWidget),
    matchesGoldenFile('goldens/my_beautiful_widget.png'),
  );
});

// Generate golden files:
// flutter test --update-goldens

// Run golden tests:
// flutter test
```

---

## 9.6 Integration Testing

Tests that run on a real device or emulator:

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  group('End-to-end test', () {
    testWidgets('login flow', (tester) async {
      app.main(); // Start the real app
      await tester.pumpAndSettle();
      
      // Enter email
      await tester.enterText(
        find.byKey(Key('email_field')),
        'test@example.com',
      );
      
      // Enter password
      await tester.enterText(
        find.byKey(Key('password_field')),
        'password123',
      );
      
      // Tap login
      await tester.tap(find.byKey(Key('login_button')));
      await tester.pumpAndSettle();
      
      // Verify we reached the home screen
      expect(find.text('Welcome!'), findsOneWidget);
    });
  });
}
```

```bash
# Run integration tests
flutter test integration_test/app_test.dart

# Run on specific device
flutter test integration_test/ -d <device-id>
```

---

## 9.7 Test Organization Best Practices

```dart
// Use the AAA pattern: Arrange, Act, Assert

test('should format currency correctly', () {
  // Arrange
  final formatter = CurrencyFormatter(locale: 'en_US');
  
  // Act
  final result = formatter.format(1234.56);
  
  // Assert
  expect(result, equals('\$1,234.56'));
});

// Group related tests
group('UserService', () {
  group('getUser', () {
    test('returns user when found', () { ... });
    test('throws when not found', () { ... });
    test('caches result', () { ... });
  });
  
  group('deleteUser', () {
    test('removes from repository', () { ... });
    test('revokes tokens', () { ... });
  });
});

// Use setUp and tearDown
group('DatabaseService', () {
  late Database db;
  
  setUp(() async {
    db = await Database.openInMemory(); // Fresh DB for each test
  });
  
  tearDown(() async {
    await db.close();
  });
  
  setUpAll(() {
    // Runs ONCE before all tests in this group
  });
  
  tearDownAll(() {
    // Runs ONCE after all tests in this group
  });
});
```

---

## 9.8 Code Coverage

```bash
# Generate coverage report
flutter test --coverage

# View coverage (install lcov)
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html

# Or use the Coverage Gutters VS Code extension
```

---

## Chapter 9 — Interview Rapid-Fire 🔥

| # | Question | Key Answer |
|---|----------|-----------|
| 1 | What types of tests exist in Flutter? | Unit, Widget, Integration (+ Golden) |
| 2 | What is `pump()` vs `pumpAndSettle()`? | `pump` = one frame, `pumpAndSettle` = pump until no more scheduled frames |
| 3 | How do you mock dependencies? | Mockito with `@GenerateNiceMocks` + `when().thenReturn()` |
| 4 | What are golden tests? | Pixel-comparison tests against saved reference images |
| 5 | How to test BLoC? | Use `bloc_test` package with `blocTest()` helper |
| 6 | What's the testing pyramid? | Many unit (fast), some widget (medium), few integration (slow) |
| 7 | Why test with `Key`s? | Reliable widget finding in tests; `find.byKey(Key('x'))` |
| 8 | What is `tester.enterText()`? | Simulates typing text into a TextField in widget tests |

---

> **Next Chapter:** Platform Channels — bridging Dart with native Android (Kotlin/Java) and iOS (Swift/Objective-C) code.
