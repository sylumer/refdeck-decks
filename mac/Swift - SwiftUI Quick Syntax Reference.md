---
theme: default
version: 1.0
tags: [swift, swiftui, reference]
---

# Swift / SwiftUI Quick Syntax Reference

Core language syntax plus the SwiftUI view/state vocabulary — the details you look up constantly when switching languages.

## Variables & types

```swift
let constant = 1          // immutable
var variable = 1           // mutable
var typed: Int = 1         // explicit type
var optional: Int? = nil   // optional (may be nil)
var implicitlyUnwrapped: Int! = nil

if let value = optional { /* value is unwrapped Int here */ }
guard let value = optional else { return }
let unwrapped = optional ?? 0   // nil-coalescing default
```

## Collections

```swift
let array: [Int] = [1, 2, 3]
let dict: [String: Int] = ["a": 1, "b": 2]
let set: Set<Int> = [1, 2, 3]

array.map { $0 * 2 }
array.filter { $0 > 1 }
array.reduce(0) { $0 + $1 }
array.first(where: { $0 == 2 })
```

## Functions & closures

```swift
func add(_ a: Int, _ b: Int) -> Int { a + b }
func greet(name: String = "World") -> String { "Hello, \(name)" }

let closure: (Int, Int) -> Int = { a, b in a + b }
array.sorted { $0 < $1 }        // trailing closure syntax
array.sorted(by: <)             // operator as function
```

## Structs, classes & enums

```swift
struct Point {                  // value type — copied on assignment
    var x: Double
    var y: Double
}

class Node {                    // reference type — shared on assignment
    var value: Int
    init(value: Int) { self.value = value }
}

enum Direction {
    case north, south, east, west
}

enum Result<T> {                // enums can carry associated values
    case success(T)
    case failure(Error)
}
```

## Protocols & extensions

```swift
protocol Greetable {
    func greet() -> String
}

extension Point: Greetable {
    func greet() -> String { "Point at \(x), \(y)" }
}

extension Int {                 // extend even built-in types
    var doubled: Int { self * 2 }
}
```

## Control flow

```swift
for item in array { }
for i in 0..<10 { }              // exclusive range
for i in 0...10 { }              // inclusive range

switch direction {
case .north, .south: print("vertical")
case .east, .west: print("horizontal")
}

while condition { }
repeat { } while condition       // do-while equivalent
```

## Error handling

```swift
enum MyError: Error { case somethingWentWrong }

func risky() throws -> Int {
    throw MyError.somethingWentWrong
}

do {
    let result = try risky()
} catch {
    print(error)
}

let result = try? risky()        // converts to Optional, nil on throw
```

## Concurrency (Swift Concurrency / async-await)

```swift
func fetch() async throws -> Data { /* ... */ }

Task {
    let data = try await fetch()
}

actor Counter {                  // actor = reference type with isolated mutable state
    var count = 0
    func increment() { count += 1 }
}
```

---

## SwiftUI

### A minimal view

```swift
struct ContentView: View {
    var body: some View {
        Text("Hello, World!")
            .padding()
    }
}
```

### Property wrappers (state ownership)

| Wrapper              | Use                                                                                      |
| :------------------- | :--------------------------------------------------------------------------------------- |
| `@State`             | View-owned value, or an `@Observable` object the view creates                            |
| `@Binding`           | A read/write reference to state owned by a parent view                                   |
| `@Bindable`          | Makes bindings to the properties of an `@Observable` object                              |
| `@Environment`       | Read an environment value (`\.colorScheme`, `\.dismiss`, ...) or an `@Observable` object |
| `@AppStorage`        | Value backed by `UserDefaults`                                                           |
| `@FocusState`        | Tracks/drives keyboard focus                                                             |
| `@StateObject`       | Older: view-owned reference-type model (`ObservableObject`), created once                |
| `@ObservedObject`    | Older: reference-type model owned elsewhere, passed in                                   |
| `@EnvironmentObject` | Older: reference-type model injected into the view hierarchy via `.environmentObject()`  |
| `@Published`         | Older: marks a property on an `ObservableObject` as change-triggering                    |

### Observable models (current approach)

From iOS 17 / macOS 14, mark a model class `@Observable`. Views then update when a property they read changes.

```swift
@Observable
class CounterModel {
    var count = 0                              // no @Published needed
}

struct CounterView: View {
    @State private var model = CounterModel()  // this view owns it
    var body: some View {
        VStack {
            CounterStepper(model: model)       // pass it down
            CounterLabel()
        }
        .environment(model)                    // or share it with descendants
    }
}

struct CounterStepper: View {
    @Bindable var model: CounterModel          // allows $model.count
    var body: some View {
        Stepper("Count", value: $model.count)
    }
}

struct CounterLabel: View {
    @Environment(CounterModel.self) private var model
    var body: some View {
        Text("Count: \(model.count)")
    }
}
```

### `ObservableObject` models (older approach)

Needed to support versions before iOS 17 / macOS 14.

```swift
class LegacyModel: ObservableObject {
    @Published var count = 0
}

struct LegacyCounterView: View {
    @StateObject private var model = LegacyModel()
    var body: some View {
        Button("Count: \(model.count)") { model.count += 1 }
    }
}
```

### Layout containers

```swift
VStack(alignment: .leading, spacing: 8) { ... }
HStack { ... }
ZStack { ... }
Grid { GridRow { ... } }
ScrollView { ... }
List { ... }
Form { ... }
NavigationStack { ... }
```

### Common modifiers

```swift
.padding(16)
.frame(width: 100, height: 40)
.background(Color.blue)
.foregroundStyle(.white)
.clipShape(.rect(cornerRadius: 8))
.font(.headline)
.opacity(0.5)
.disabled(isLoading)
.onAppear { }
.onChange(of: value) { oldValue, newValue in }
.sheet(isPresented: $showSheet) { SomeView() }
.alert("Title", isPresented: $showAlert) { }
```

### Conditional & dynamic content

```swift
if condition {
    Text("Shown conditionally")
}

ForEach(items, id: \.self) { item in
    Text(item.name)
}
```
